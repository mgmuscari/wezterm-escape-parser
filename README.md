# wezterm-escape-parser — vendored device-heap-safe fork

**Upstream:** <https://github.com/wezterm/wezterm>, crate `wezterm-escape-parser`,
git rev **`b11cd7ae7e7ba96e9ee9121e10954b62fdc5fee1`** (`b11cd7a`) — the rev the
workspace `Cargo.lock` already pins.

This is a **minimal, first-party-maintained fork** of that crate, wired in via a
workspace-root `[patch."https://github.com/wezterm/wezterm"]` so **both** the
host crate (`wezterm-vt-core`) and the firmware build (`thumbv8m.main-none-eabihf`)
consume it. The security audit reviews this diff as first-party code.

## Why a fork (PRP sixel-graphics, Task 0)

The picocalc has a **64 KB heap**. The upstream sixel parser has two
desktop-scale DoS bounds that OOM-abort **before** `Action::Sixel` is emitted
(i.e. upstream of any downstream `SixelLimits`), so they cannot be mitigated
downstream — they must be tightened at the source:

1. **Eager over-reservation.** On a raster-attribute header (`"pan;pad;W;H`),
   `finish_command` computes `size = W*H` and, guarded only by the useless
   `MAX_SIXEL_SIZE = 100_000_000`, calls `self.sixel.data.reserve(size)`. A
   *legitimate* `img2sixel` 320×320 image emits `"1;1;320;320` as its **first**
   command → `reserve(102_400) * size_of::<SixelData>()` (12 B) ≈ **1.23 MB →
   alloc-abort**. A 12-byte hostile header (`\x1bPq"1;1;9999;9999`) reserves
   ~100 M entries. Lowering `MAX_SIXEL_SIZE` alone does NOT fix this, and
   clamping the declared W/H to panel size does NOT either (320*320 still ≈
   1.23 MB) — the clamp must be to the **token budget**.
2. **Unbounded token growth.** `SixelBuilder::push` appends `Data`/`Repeat`/
   `CR`/`NL`/color tokens to `sixel.data` with no length cap; a long DCS body
   grows the `Vec` until the allocator fails. The builder persists in
   `state.sixel: Option<SixelBuilder>` **across** `parse()` calls, so feeding
   smaller byte chunks does not bound accumulation.

## The exact diff vs upstream `b11cd7a`

Every source file is **byte-identical to upstream** except `src/parser/sixel.rs`
(behavioural) and one re-export line in `src/parser/mod.rs` (test visibility).

### `src/parser/sixel.rs`

1. **New token budget + truncation flag.**
   ```rust
   pub const MAX_SIXEL_TOKENS: usize = 2048; // PROVISIONAL — see "Tuning" below
   ```
   `SixelBuilder` gains `pub truncated: bool` (latched when the cap is hit),
   initialised `false` in `new()`.

2. **Bounded `push_token` helper** replaces every `self.sixel.data.push(..)` in
   `push()` and `finish_command()` (7 call sites):
   ```rust
   #[inline]
   fn push_token(&mut self, token: SixelData) {
       if self.sixel.data.len() >= MAX_SIXEL_TOKENS {
           self.truncated = true;
           return;
       }
       self.sixel.data.push(token);
   }
   ```
   This caps `sixel.data` at `MAX_SIXEL_TOKENS` tokens regardless of body
   length or chunking (vector #2).

3. **Clamped reserve** (vector #1): in the raster-attribute branch,
   `self.sixel.data.reserve(size)` → `self.sixel.data.reserve(size.min(MAX_SIXEL_TOKENS))`.
   The declared `pixel_width`/`pixel_height` are left untouched, so
   `Sixel::dimensions()` still reports the true 320×320 extent (AC3/AC7 survive);
   the *rendered* extent is clamped separately by vt-core `SixelLimits` (Task 2).

### `src/parser/mod.rs`

`mod sixel;` → `pub mod sixel;` plus `pub use sixel::MAX_SIXEL_TOKENS;` so
`wezterm-vt-core` host tests can assert against the exact bound. No behaviour
change.

### `Cargo.toml`

Not a source diff: `{ workspace = true }` dependency inheritance is expanded to
the concrete versions the wezterm workspace pins (this crate is no longer inside
that workspace), and the wezterm-internal path deps (`vtparse`,
`wezterm-color-types`, `wezterm-dynamic`, `wezterm-input-types`,
`wezterm-blob-leases`) point back at the same git rev so they unify with the
rest of the dependency graph. An empty `[workspace]` table marks this as its own
workspace root.

## Tuning `MAX_SIXEL_TOKENS` (PRP Task 5)

The committed value **2048** is a provisional placeholder proving the mechanism
(2048 × 12 B ≈ 24.6 KB ≈ 38 % of the 64 KB heap). The final value must be
measured against **free heap under an active SSH session with scrollback
populated** — not idle boot — because the band buffer (~5.7 KB), the SSH/TLS
session buffers, and grid scrollback are all resident when a sixel arrives.
Expect the defensible cap to land **materially below 2048**. Record the measured
worst-case-load free heap and the final constant here when Task 5 lands.

## Residual (for the security audit)

Parser memory is hard-bounded to `MAX_SIXEL_TOKENS × 12 B` + the clamped
reserve — no header or body can OOM the heap. The residual is **fidelity, not
safety**: a high-entropy / low-RLE full-screen image whose token stream exceeds
`MAX_SIXEL_TOKENS` renders **partially** (truncated at the cap, `truncated ==
true`), never crashes. Accepted MVP limitation.

## Re-vendoring / bumping the upstream rev

If the pinned rev is bumped, re-copy `src/` from the new rev, re-apply the three
`src/parser/sixel.rs` edits + the one `src/parser/mod.rs` re-export, update the
rev above, and re-run the Task-0 host REDs (`cargo test -p wezterm-vt-core
sixel_parse_bound`) plus the firmware compile gate.

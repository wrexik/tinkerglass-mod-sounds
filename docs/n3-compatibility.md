# Goggles N3 compatibility check

Static check of `libapp_util.so` downloaded from a Goggles N3. The N3 alpha manifest
lists the two N3 versions supported by tinkerglass, `01.00.0900` and `01.00.1500`;
the static library check below is from `01.00.0900`, only that version was
bench-tested, and `01.00.1500` has passed only the static check. The library alone
does not establish the running firmware version.

- Android NDK `llvm-readelf` identified a 64-bit AArch64 shared object. All four
  symbols used by Sounds are defined in the dynamic symbol table: `buzzer_play`,
  `gs_buzzer_playback`, `BuzzerManager::getInstance()`, and
  `BuzzerManager::playBack(int, int, int)`.
- The library has an `R_AARCH64_JUMP_SLOT` relocation for `gs_buzzer_playback`.
  `llvm-objdump` confirmed that `SoundWithBuzzerPolicy::playBack` calls that
  function through the PLT. This is the call path the volume hook expects.

These checks support the current port's symbol names and call path. The dynamic
symbol table does not establish the C function signatures or which library wins
symbol resolution when the goggles run. Custom Move and Back sounds worked in a
bench test on Goggles N3 firmware `01.00.0900`. Warning-tone audibility still
needs hardware verification. No mod was installed for the static library check.

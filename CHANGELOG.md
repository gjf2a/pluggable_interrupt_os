# **0.5.6 - 2026-12-21 **
  * Updated spin to 0.12.3
  * Removed ghost hunter reference from lib.rs documentation.
# **0.5.5 - 2026-12-21 **
  * Updated README.md to be consistent with updated `pluggable_interrupt_template` repository 
# **0.5.4 - 2026-11-27 **
  * Updated to Rust 2024 edition
  * Removed no-panic, which caused more problems than it solved
  * Suppressed future incompatibility warnings
    * These originate with issues in the core Rust libraries
  * Added `rust-toolchain.toml` to pin nightly version to `nightly-2026-11-25`.
    * We can continue to upgrade this as long as future versions still work.
# **0.5.3 - 2025-3-7 **
  * Updated `pluggable_interrupt_template` documentation.
# **0.5.2 - 2025-3-7 **
  * Errors arose with soft-float. Changing the bootloader version to 0.9.30 
    and adding the line `"rustc-abi": "x86-softfloat"` to `x86_64-blog_os.json`
    seem to have fixed the errors.
# **0.5.1 - 2024-12-30 **
  * No change in functionality.
  * Updated documentation of using the template in README.md.
# **0.5 - 2024-12-20 **
  * Updated x86_64 to 0.15.2
  * Updated pc-keyboard to 0.8.0
  * Updated pic8259 to 0.11.0
  * Updated uart_16550 to 0.3.2
  * Fixed corresponding maintenance errors.
# **0.4**
  * Updated to pic8259 version 0.10
  * Fixed corresponding maintenance errors.
# **0.2**
  * Added `is_drawable()` function to determine whether a given `char` can be rendered in the VGA buffer.
  * Rewrote README.md to describe the [Pluggable Interrupt Template](https://github.com/gjf2a/pluggable_interrupt_template)   
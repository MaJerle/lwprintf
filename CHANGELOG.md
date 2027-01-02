# Changelog

## Develop

- Fix `L` and `t` length modifiers being printed as text, without reading the argument (`%Lf` printed `Lf`)
- Fix `%zd` and `%jd` reading the argument as `int`

## v1.1.1

- Fix precision being ignored for integer types (`%.5d` with `3` printed `3`), and a negative `*` precision being treated as `0`
- Fix width being applied without the default `6` decimals in `%f` and `%e` (`%10f` with `3.5` printed 17 characters)
- Fix exponent when rounding carries into the next power of 10 in `%e` and `%g` (`9.96` with `%.1e` printed `10.0e+00`)
- Fix exponents of `100` and above in `%e` and `%g` (`1e123` printed exponent `e+101`)
- Fix `%a` still using `double` when `LWPRINTF_CFG_SUPPORT_TYPE_FLOAT` is disabled

## v1.1.0

- Rework library CMake with removed INTERFACE type and placed with STATIC
- Rename `struct lwprintf` to `struct lwprintf_s` to not interfere with short names
- Fix the platformio library package description

## v1.0.6

- Add `lwprintf_debug` and `lwprintf_debug_cond` functions
- Add single integral type with maximum parameter width for all shorter types
- Fix `lwsnprintf` return type

## v1.0.5

- Fix building the library with `LWPRINTF_CFG_OS=1` and `LWPRINTF_CFG_OS_MANUAL_PROTECT=0` options

## v1.0.4

- Fix calculation for NULL terminated string and precision with 0 as an input
- Split CMakeLists.txt files between library and executable
- Fix missing break in switch statement
- Add support for manual mutual-exclusion setup in OS mode
- Change license year to 2022
- Update code style with astyle
- Add `.clang-format` draft
- Fix protection functions for when print mode is not used

## v1.0.3

- CMSIS-OS improvements for Kernel aware debuggers

## v1.0.2

- Fixed `float` output when engineering mode is disabled

## v1.0.1

- Fixed compiler error when engineering mode disabled but float enabled
- Properly handled `zero` float inputs

## v1.0.0

- First stable release
- Embedded systems optimized library
- Apply all modifiers except `%a`
- Extensive docs available
- Operating system ready with CMSIS-OS template

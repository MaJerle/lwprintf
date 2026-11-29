# LwPRINTF — Lightweight printf for embedded systems

[![Build & Test](https://github.com/MaJerle/lwprintf/actions/workflows/build-and-test.yml/badge.svg?branch=develop)](https://github.com/MaJerle/lwprintf/actions/workflows/build-and-test.yml)
[![Release](https://img.shields.io/github/v/release/MaJerle/lwprintf)](https://github.com/MaJerle/lwprintf/releases)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/majerle/library/LwPRINTF.svg)](https://registry.platformio.org/libraries/majerle/LwPRINTF)
[![License: MIT](https://img.shields.io/github/license/MaJerle/lwprintf)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-docs.majerle.eu-blue)](https://docs.majerle.eu/projects/lwprintf/)

LwPRINTF is a lightweight stdio manager optimized for embedded systems, written in C11.
It implements `printf`, `vprintf`, `snprintf`, `sprintf` and `vsnprintf` with a small memory footprint, and sends output
through a single user-provided character function, for example to a UART. Multiple independent output instances, thread safety
and extra format specifiers such as binary and hex byte-array output are built in.

**[📖 Documentation](https://docs.majerle.eu/projects/lwprintf/)** · **[Changelog](CHANGELOG.md)** · **[Releases](https://github.com/MaJerle/lwprintf/releases)**

## Features

- Written in C (C11), compatible with `size_t` and `uintmax_t` types for some specifiers
- Implements output functions compatible with `printf`, `vprintf`, `snprintf`, `sprintf` and `vsnprintf`
- Low-memory footprint, suitable for embedded systems
- Reentrant access to all API functions
- Ships with CMSIS-OS, pthread, ThreadX and Win32 system ports
- Requires single output function to be implemented by user for `printf`-like API calls
- Optional functions for operating systems to protect multiple threads printing to the same output stream
- Allows multiple output stream functions (unlike standard `printf` which supports only one) to separate parts of application
- Added additional specifiers vs standard library, including `%k` for hex byte-array output and engineering notation for floats
- Optional config to fully replace standard library `printf`, `sprintf` and other functions with its own implementation
- Release-stripped `lwprintf_debug` and `lwprintf_debug_cond` macros for debug printouts
- User friendly MIT license

## Quick start

```c
#include "lwprintf/lwprintf.h"

/* Called for every character to be printed */
static int
lwprintf_out(int ch, lwprintf_t* lwp) {
    (void)lwp;
    if (ch != '\0') {
        uart_send_char((char)ch); /* Your output function */
    }
    return ch;
}

int
main(void) {
    char buff[32];

    /* Initialize default instance with output function */
    lwprintf_init(lwprintf_out);

    /* Print to the output */
    lwprintf_printf("Text: %d, float: %f\r\n", 10, 3.2f);

    /* Print to a buffer */
    lwprintf_snprintf(buff, sizeof(buff), "Value: 0x%08X", 0x1234U);
    return 0;
}
```

### Multiple output instances

Each instance has its own output function, for example one for a debug UART and one for a log file:

```c
lwprintf_t custom_instance;

lwprintf_init_ex(&custom_instance, custom_out);
lwprintf_printf_ex(&custom_instance, "Custom: %f\r\n", 3.2f);
```

### Additional format specifiers

```c
unsigned char my_array[] = {0x01, 0x02, 0xA4, 0xB5, 0xC6};

lwprintf_printf("%b\r\n", 8U);                                          /* Binary: "1000" */
lwprintf_printf("%5K\r\n", my_array);                                   /* Hex array: "0102A4B5C6" */
lwprintf_printf("% *k\r\n", (int)LWPRINTF_ARRAYSIZE(my_array), my_array); /* Hex array with spaces: "01 02 a4 b5 c6" */
```

See _Format specifier_ in the [documentation](https://docs.majerle.eu/projects/lwprintf/) for the full list.
More examples are in [docs/examples_src](docs/examples_src), [examples](examples) and in the [documentation](https://docs.majerle.eu/projects/lwprintf/).

## Configuration

Supported types (float, long long, byte array, engineering), thread safety and standard-name replacement are configured in the `lwprintf_opts.h` file.
Copy [lwprintf/src/include/lwprintf/lwprintf_opts_template.h](lwprintf/src/include/lwprintf/lwprintf_opts_template.h) to your project, rename it to `lwprintf_opts.h`,
and override the defaults listed in [lwprintf_opt.h](lwprintf/src/include/lwprintf/lwprintf_opt.h).
See _Getting started_ in the [documentation](https://docs.majerle.eu/projects/lwprintf/) for details.

When `LWPRINTF_CFG_OS` is enabled, the library needs a few system functions for mutex handling.
Ready-made implementations for CMSIS-OS, pthreads, ThreadX and Win32 are in [lwprintf/src/system](lwprintf/src/system),
see _Thread safety_ in the [documentation](https://docs.majerle.eu/projects/lwprintf/).

## Add to your project

### CMake

```cmake
set(LWPRINTF_OPTS_FILE ${CMAKE_CURRENT_LIST_DIR}/lwprintf_opts.h) # Optional, default options are used otherwise
set(LWPRINTF_SYS_PORT "cmsis_os")                                 # Optional, one of: cmsis_os, pthread, threadx, win32
add_subdirectory(path/to/lwprintf/lwprintf)
target_link_libraries(${PROJECT_NAME} PRIVATE lwprintf)
```

Optional compiler options and definitions can be set with `LWPRINTF_COMPILE_OPTIONS` and `LWPRINTF_COMPILE_DEFINITIONS`, see [lwprintf/library.cmake](lwprintf/library.cmake).

### Any other build system

1. Copy the `lwprintf` folder to your project
2. Add `lwprintf/src/include` to the include path
3. Add the source files from `lwprintf/src/lwprintf/` to the build, and a system port from `lwprintf/src/system/` when `LWPRINTF_CFG_OS` is enabled
4. Create `lwprintf_opts.h` in a folder on the include path (see [Configuration](#configuration))

### PlatformIO

LwPRINTF is available in the [PlatformIO Registry](https://registry.platformio.org/libraries/majerle/LwPRINTF). Add it to your `platformio.ini`:

```ini
lib_deps =
    majerle/LwPRINTF
```

## Contribute

Fresh contributions are always welcome. Simple instructions to proceed:

1. Fork Github repository
2. Follow [C style & coding rules](https://github.com/MaJerle/c-code-style) and use `clang-format` to format the code
3. Create a pull request to `develop` branch with new features or bug fixes

Alternatively you may:

1. Report a bug
2. Ask for a feature request

## License

LwPRINTF is released under the [MIT license](LICENSE).

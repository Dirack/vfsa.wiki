# 3.0.0 - Developer documentation

Please check out all the functionalities available for developers in this version of the VFSA package.

- [A Framework for debugging the VFSA package with GNU Debugger (GDB)](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#a-framework-for-debugging-the-vfsa-package-with-gnu-debugger-gdb)
- [Scripts and templates for development configuration](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#scripts-and-templates-for-development-configuration)
- [Unit tests directory](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#unit-tests-directory)
- [Package programs](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#package-programs)
- [Package libraries](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#package-libraries)

## A Framework for debugging the VFSA package with GNU Debugger (GDB)

[:arrow_up: Back to top](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#300---developer-documentation)

The 'debug' directory is a framework for debugging the package using GNU Debugger (GDB). You can use the Makefile in this directory
to generate programs versions for debugging sessions with gdb. This Makefile will also generate test files needed by the programs
in 'test_data_cube' directory.

In 'gdb_scripts' directory there are several gdb scripts that can be used as templates to load arguments for the programs in the
start of the debugging session with gdb.

For more details and examples, please read the [README.md](https://github.com/Dirack/vfsa/tree/v3.0.0/debug#debug-directory-for-vfsa-debug-sessions-with-gdb) file available in the debug directory

## Scripts and templates for development configuration

[:arrow_up: Back to top](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#300---developer-documentation)

In the 'infra' directory there is several scripts and templates tha can be used to load development configurations automatically.
This can be done using the '.configure' script available in this directory.

For more details, please read the [README.md](https://github.com/Dirack/vfsa/tree/v3.0.0/infra#infrastructure-directory-for-devops-configurations-and-files) file available in the infra directory

## Unit tests directory

[:arrow_up: Back to top](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#300---developer-documentation)

This version contains several unit tests to increase package's code quality. These tests are available in the 'test' directory.
In this directory there is a Makefile to call all the default tests in the package's test suite. This Makefile uses a variable
TESTS to list the default tests. Not all tests available will be executed, this is done to increase performance since not all
tests are frequently needed.

The pattern adopted is to add a Makefile to each individual test directory in order to keep all tests independent.
The following tests directory are already available

```
.
├── bug # For tests related with some bug
├── libraries # For functions available in the package libraries
├── optimization # For optimization tests
├── search_window # For tests related with the parameters search window
├── test_parameters # For tests related with parameters choose
└── Unity # Unity framework for unit tests in C language
```

For more details of how to execute the unit tests of the package, please read the [README.md](https://github.com/Dirack/vfsa/tree/v3.0.0/test#tests-directory) file available in the test directory

## Package programs

[:arrow_up: Back to top](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#300---developer-documentation)

- [Mnhcrssurf.c (the utilitarian to build non-hyperbolic CRS surfaces)](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev%E2%80%90Mnhcrssurf.c#mnhcrssurfc-the-utilitarian-to-build-non-hyperbolic-crs-surfaces)
- [Mvfsacrsnh.c (vfsa main program)](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev%E2%80%90Mvfsacrsnh.c#mvfsacrsnhc-vfsa-main-program)

## Package libraries

[:arrow_up: Back to top](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev#300---developer-documentation)

- vfsacrsnh_lib:
  - [The vfsacrsnh library](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev%E2%80%90vfsacrsnh_lib.h#vfsacrsnh_libh-the-vfsacrsnh-library) 
  - [vfsacrsnh functions implementation](https://github.com/Dirack/vfsa/wiki/doc%E2%80%903.0.0%E2%80%90dev%E2%80%90vfsacrsnh_lib.c#vfsacrsnh_libc-vfsacrsnh-functions-implementation)
# Testing `F_Front`

There are 2 scripts for `F_Front` tests.

- `check_test_diff.sh` checks `F_Front`
- `compile_all_test.sh` checks `F_Front`, `F_Back`, and a native compiler

## `check_test_diff.sh`

```
$ ./check_test_diff.sh
```

There are no options for this script.

This script executes `F_Front` for each fortran test data.
Those test data are in the following directories:

- `F-FrontEnd/test/testdata`
  - This directory contains test data those are expected to run normally
- `F-FrontEnd/test/failtestdata`
  - This directory contains test data those are expected to fail

The script shows test results and differences of XcodeMLs from the previous execution.

If `F_Front` failed to compile `F-FrontEnd/test/testdata/test.f90` and its outputs don't
differ from the previous execution, the script output seems like:

```
% ./check_test_diff.sh
make: Nothing to be done for 'all'.
Error: ../test/testdata/test.f90 compile error
Error: ../test/testdata/test.f90 should have exit code == 0
[...]
No difference found in XcodeML outputs
To save this result for comparison base, plz execute
$ rm -rf check_result/base; mv check_result/now check_result/base
```

## `compile_all_test.sh`

```
$ ./compile_all_test.sh --help
compile_all_test.sh:
    -v          run verbosely.
    -d          specify test data directory (default: ../../F-FrontEnd/test/testdata).
    -t          transform coarray statement to xmp subroutine call statement
    --help|-?   show this help.
```

This script executes `F_Front`, `F_Back` and `gfortran` as a native fortran
compiler.
It's output is:

```
$ ./compile_all_test.sh
--- failed frontend: test1.f90              # F_Front raises an error
--- failed backend: test2.f90               # F_Back raises an error
--- failed native: test3.f90                # a native compiler raises an error
--- ok(skip_native) : test4.f90             # F_Front and F_Back work well
--- ok : test5.f90                          # F_Front, F_Back, and a native complier work well
--- ok (with_expected_output): test6.f90    # F_Front, F_Back, and a native compiler work well
                                            # and binary outputs the expected text
[...]
```

The script places outputs of execution into the `compile` directory
under the root directory of the working directory.

If test data contains `test.f90`, the script generetes:
- `test.f90.xml` -- `F_Front` output
- `test.f90.dec.f90` -- `F_Back` output
- `test.f90.o` -- the native compiler output
- `test.f90.out` -- error output of `F_Front`, `F_Back`, and the native compiler

`compile_all_test.sh` skips executing the native compiler if it find
`<test data file name>.skip.native`.
And if `compile_all_test.sh` find `<test data file name>.res`,
it compares binary output and the text in the `.res` file.

## MISC

### Change Options for `F_Front`

`check_test_diff.sh` and `compile_all_test.sh` execute `F_Front` like:

```
./F_Front -fintrinsic-xmodules-path <fincludes directory> -fno-xmp-coarray
```

To add additional options to `F_Front` for the whole test data,
set the environment variable `F_FRONT_TEST_OPTS`.

To add options for some test data,
put the options in a file which name is `<test data file name>.options`.

### Use Module in Other File

If your test data uses modules those are defined in other files,
put an underscore (`_`) at the beginning of their file names.

The test scripts compile fortran source codes in the alphabetical order,
so the file which contains the module will be compiled before it is required.

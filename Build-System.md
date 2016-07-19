## External Design
### Objective
Build the omni compiler that supports XcalableMP, OpenACC, and XcalableACC.

### Outline
- To build and install the omni-compiler, a user runs "configure", "make", and "make install".
- To compile and execute test programs, a user runs "make tests" and "make run-tests".
    - To compile and execute large scale test programs which require a long time, a user runs "make large-tests" and "make run-large-tests".

### Options of configure
Please see http://omni-compiler.org/manual.html

## Internal design
### Outline
- This build system also uses "autoconf" which generates configure from configure.in.
- And, the "configure" generates "Makefile" from "Makefile.in".

### How to modify the build system
- "Makefile.in" or "configure.in" is modified if you needed.
- Run "autogen.sh" in top directory, and generate "Makefile" and configure automatically.

### How to add a target system
The build system requires to set the following variables in the "configure.in".
```
# OpenMP
OPENMP_OPT_C="-Kopenmp"
OPENMP_OPT_F=$OPENMP_OPT_C

# CPP_OPT
CPP_OPT="-Cpp"

# XcalableMP
XMPC_DEF="-D_XCALABLEMP"
XMPF_DEF="-D_XCALABLEMP"

# MPI C
AC_CHECK_PROG([MPI_CC], [mpifccpx], [mpifccpx])
MPI_CFLAGS="-Kfast,openmp -Xg -noansi"
MPI_CPPFLAGS="-E -Xg -noansi"
MPI_CLIBS=""

# MPI F
AC_CHECK_PROG([MPI_FC], [mpifrtpx], [mpifrtpx])
MPI_FPPFLAGS="-E"
MPI_FCFLAGS="-Kfast,openmp"
MPI_MODINC="-M"
MPI_FCLIBS=""

# Omni C
OMNI_C2X_FLAGS=""
OMNI_NTV_CFLAGS="-Xg -noansi"
OMNI_LNK_CFLAGS="$OMNI_NTV_CFLAGS $OPENMP_OPT_C"

# Omni F
OMNI_F2X_FLAGS=""
OMNI_NTV_FCFLAGS="-Free"
OMNI_LNK_FCFLAGS="$OMNI_NTV_FCFLAGS $OPENMP_OPT_F"

# Omni Common
OMNI_X2X_FLAGS=""

# ranlib & ar & nm
AC_CHECK_PROG([RANLIB], [ranlibpx], [ranlibpx])
AC_CHECK_PROG([AR], [arpx], [arpx])
ARFLAGS="cru"
AC_CHECK_PROG([NM], [nmpx], [nmpx])
```
There are three kinds of compiler and their options.
- Local compiler (for compiling C_Front and so on)
```
CC, FC, CFLAGS, FCFLAGS, ...
There variables are automatically set, such as gcc.
```
- MPI compiler (for compiling libxmp and so on)  
```
MPI_CC, MPI_FC, MPI_CFLAGS, MPI_FCFLAGS, ...
Note that:
  MPI_CFLAGS needs options for OpenMP and strong optimization (e.g. -O2) and C99.
  MPI_FCFLAGS needs an option for strong optimization (e.g. -O2).
```
- Omni compiler (for using xmpcc and xmpf90 commands)
```
OMNI_XXX_CFLAGS, OMNI_XXX_FCFLAGS, ...
  "XXX" is a phase name.

Prefix "OMNI_" options should set a minimal of option as possible.
OMNI_C_PP, Pre-processor command, needs an option for C99.
OMNI_NTV_CFLAGS needs an option for C99 support.
OMNI_LNK_CFLAGS and OMNI_LNK_FCFLAGS need an option for OpenMP.
```

## Related files
- configure.in in top directory
- Makefile.in in all directory
# External Design
## Objective [#h3c680d8]
* Call processes (frontend, translator, and so on) to compile
* Send options in the command to each processes adequately

## Driver Options
### XMP/C
* Compile Driver Options
   -o <file>       : place the output into <file>.
   -I <dir>          : add the directory dir to the list of directories to be searched for header files.
   -c              : compile and assemble, but do not link.
   -E              : preprocess only; do not compile, assemble or link.
   -v,--verbose    : print processing status.
   --version       : print version.
   -h,--help       : print usage.
   --show-env      : show environment variables.
   --tmp           : output parallel code (__omni_tmp__<file>).
   --dry           : only print processing status (not compile).
   --debug       : save intermediate files in __omni_tmp__.
   --stop-pp       : save intermediate file and stop after preprocess.
   --stop-frontend : save intermediate file and stop after frontend.
   --stop-translator    : save intermediate file and stop after translator.
   --stop-backend  : save intermediate file and stop after backend.
   --stop-compile  : save intermediate file and stop after compile.

* Process Options
  --Wp[option] : Add preprocessor option.
  --Wf[option] : Add frontend option.
  --Wx[option] : Add Xcode translator option.
  --Wb[option] : Add backend option.
  --Wn[option] : Add native compiler option.
  --Wl[option] : Add linker option.

* XcalableMP Options
  -omp,--openmp       : enable OpenMP.
  -xacc,--xcalableacc : enable XcalableACC.
  --scalasca-all      : output results in scalasca format for all directives.
  --scalasca          : output results in scalasca format for selected directives.
  --tlog-all          : output results in tlog format for all directives.
  --tlog              : output results in tlog format for selected directives.

### XMP/Fortran
Options of XMP/Fortran is almost the same as those of XMP/C. But the following options are added.
* Compile Driver Options
   -J <dir>          : specify where to put .mod and .xmod files for compiled modules.
   -cpp              : enable preprocess.

# Internal design
## Outline
The compile driver calls following processes.
1. preprocess
    1.1. replace_pragma (only XMP/C)
    1.2. preprocess by native compiler (e.g. mpicc -E)
2. frontend
3. translator (This process includes Backend)
4. compile (e.g. mpicc -c)
5. link
    5.1. omni_traverse
    5.2. link by native compiler

# Note that, In XMP/Fortran, 
** when input file's name is "*.f90" or "*.f", the preprocess does not run. 
** when input file's name is "*.F90" or "*.F", the preprocess runs. 
** when "-cpp" option is added in xmpf90 command, the preprocess always runs.

# Set parameters [#d9d12fba]
In XMP/C, for example, the command is "xmpcc -I/usr/lib --tmp a.c b.c c.o --Wl-foo -omp lib.a  -o a.out",
1. The compile driver extracts driver options, such as "--tmp", "--Wl-foo", and "-omp".
2. The compile driver classifies other options as follow:
** output_file: a.out
** c_files : a.c, b.c
** archive_files : lib.a
** obj_files : c.o
** other_args : -I/usr/lib

The "c_files" are used in all processes, the "archive_files" and the "obj_files" are used in only link process, and the "other_args" are used in preprocess, compile, and link processes.

In XMP/Fortran, for example, the command is "xmpf90 -I/usr/lib a.f b.F c.f90 d.F90 e.o lib.a -o a.out",
** output_file: a.out
** f_files : a.f b.F c.f90 d.F90
** archive_files : lib.a
** obj_files : e.o
** other_args : -I/usr/lib

The above options are used in the same way as the XMP/C.

# Interface between translator and runtime
None.

# Related files
* Compile Driver
** Driver/bin/xmpcc.in : Template of xmpcc. The build system translates "xmpcc.in" to "xmpcc."
** Driver/bin/xmpf90.in : Template of xmpf90. The build system translates "xmpf90.in" to "xmpf90."
* Library of Compile Driver
** Driver/libexec/xmpcc_lib.sh : Library for xmpcc.
** Driver/libexec/xmpf90_lib.sh : Library for xmpf90.
** Driver/libexec/omni_common_lib.sh : Library for xmpcc and xmpf90.
* Comfiguration File
** Driver/etc/xmpcc.conf.in : Template of configration file for xmpcc. The build system translates "xmpcc.conf.in" to "xmpcc.conf."
** Driver/etc/xmpf90.conf.in : Template of configration file for xmpf90. The build system translates "xmpf90.conf.in" to "xmpf90.conf."
* [[omnitraverse>Specification of omnitraverse]]

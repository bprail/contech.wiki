Contech consists of two main components: instrumentation and analysis.  The instrumentation side relies on LLVM to compile programs that will generate task graphs for later analysis.  The analysis components can use any C++11 enabled compiler (e.g. [gcc 4.7 or later](http://gcc.gnu.org/projects/cxx0x.html)).

After checking out the git repository for Contech, you will need to install LLVM, if you are going to instrument any programs and collect new task graphs.  A limited repository of task graphs is available upon request.  Contech's tools and libraries should all build using the provided Makefile.

LLVM for Contech: (tested with LLVM 3.2, 3.3,[3.4 + OpenMP](http://clang-omp.github.io/), and 3.4)  LLVM 3.2 is the most extensively tested version.  Current work has moved to using LLVM 3.4.

Contech requires that LLVM is built with LTO support - see [LLVM Gold Plugin](http://llvm.org/docs/GoldPlugin.html)

We further note that your build may require setting CC and CXX, to gcc and g++ respectively, before running configure.  Our practice is to create a build subdirectory of the llvm location.  Finally, the git repository contains the Contech pass for LLVM, which will need to be included in the LLVM source.  The simplest procedure is symlink contech/llvm/lib/Transforms/Contech to the $LLVM_SRC/lib/Transforms/Contech and modify $LLVM_SRC/lib/Transforms/Makefile to include Contech.  You may also chose to place the LLVM source in the contech/llvm directory.

`% ls -la llvm-3.4/lib/Transforms/`
`total 52`
`drwxr-sr-x 10 brailing tinker 4096 May 16 21:08 .`
`drwxr-sr-x 19 brailing tinker 4096 Dec 24  2013 ..`
`-rw-r--r--  1 brailing tinker  213 Jan 27  2013 CMakeLists.txt`
`lrwxrwxrwx  1 brailing tinker   57 Feb 21 11:40 Contech -> <full path to CONTECH_HOME>/llvm/lib/Transforms/Contech/`
`...`



Then run configure from the LLVM build subdirectory.  An example configure line follows:
> ../configure --with-binutils-include=/net/tinker/brailing/gcc/binutils-2.22/include/ --prefix=/net/tinker/local --enable-optimized --enable-cxx11
Four flags are passed to configure.
* binutils is necessary for LTO
* Prefix if you install in a non-standard directory
* Optimize the compiler and analysis passes
* CXX11 required to support C++11 features in the LLVM analysis

Three environment variables are used by parts of the Contech framework:
* CONTECH_HOME - Root of Contech respository
* CONTECH_LLVM_HOME - Install location for LLVM (same as prefix provided to LLVM's configure), specifically needed to locate the Contech LLVM pass as part of the wrapper compiler script
* PARSEC_HOME - Directory where the Parsec benchmark is located, required for build_parsec and run_parsec scripts

Some of the sample backends depend on the GraphViz library - http://www.graphviz.org/.

Most testing and usage of the Contech framework has been confined to 64-bit x86 C / C++ programs.

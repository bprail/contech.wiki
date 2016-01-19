Contech consists of two main components: instrumentation and analysis.  The instrumentation side relies on LLVM to compile programs that will generate task graphs for later analysis.  The analysis components can use any C++11 enabled compiler (e.g. [gcc 4.7 or later](http://gcc.gnu.org/projects/cxx0x.html)).

See [[Getting Started Instrumentation]]

After checking out the git repository for Contech, you should build Contech's tools and libraries using the provided Makefile.  If you are going to build the Contech LLVM pass, you will need to run make install from `common/eventLib`, which will also require that $CONTECH_LLVM_HOME is set (see below) and [zlib](http://www.zlib.net) to be installed.  Some backends that generate images depend on the GraphViz library - http://www.graphviz.org/.  The scripts in Contech are written in Python using version 2.7.6.  Some of the backends also have graphing scripts that use the python library, matplotlib.

You will need to install LLVM, if you are going to instrument any programs and collect new task graphs.  A limited repository of task graphs is available upon request.  LLVM for Contech: (tested with LLVM 3.2, 3.3,[3.4 + OpenMP](http://clang-omp.github.io/), and 3.4)  LLVM 3.2 is the most extensively tested version.  Current work has moved to using LLVM 3.4.

Contech requires that LLVM is built with LTO support - see [LLVM Gold Plugin](http://llvm.org/docs/GoldPlugin.html).  To use this support, clang will need to invoke gold instead of ld.

We further note that your build may require setting CC and CXX, to gcc and g++ respectively, before running configure.  Our practice is to create a build subdirectory of the llvm location.  Finally, the git repository contains the Contech pass for LLVM, which will need to be included in the LLVM source.  The simplest procedure is symlink contech/llvm/lib/Transforms/Contech to $LLVM_SRC/lib/Transforms/Contech and modify $LLVM_SRC/lib/Transforms/Makefile to include Contech.  You may also chose to place the LLVM source in the contech/llvm directory.

With the symlink, your lib transforms directory for LLVM may have an entry like the following:

`lrwxrwxrwx  1 brailing tinker   57 Feb 21 11:40 Contech -> <full path to CONTECH_HOME>/llvm/lib/Transforms/Contech/`

The symlink approach will only work if you are using a separate build directory.  Then run configure from the LLVM build subdirectory.  An example configure line follows:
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
* NAS_HOME - Directory where the NAS benchmark is located, required for build_nas and run_nas scripts

Most testing and usage of the Contech framework has been confined to 64-bit x86 C / C++ programs.

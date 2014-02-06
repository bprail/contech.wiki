Contech consists of two main components: instrumentation and analysis.  The instrumentation side relies on LLVM to compile programs that will generate task graphs for later analysis.  The analysis components can use any C++11 enabled compiler.

LLVM for Contech: (tested with LLVM 3.2, 3.3,[3.3 + OpenMP](http://clang-omp.github.io/), and 3.4)  LLVM 3.2 is the most extensively tested version.  There are also known issues when using 3.4.  We recommend using LLVM 3.2 at this time.

Contech requires that LLVM is built with LTO support - see [LLVM Gold Plugin](http://llvm.org/docs/GoldPlugin.html)

We further note that your build may require setting CC and CXX, to gcc and g++ respectively, before running configure.
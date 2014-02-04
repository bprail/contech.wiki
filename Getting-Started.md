Contech consists of two main components: instrumentation and analysis.  The instrumentation side relies on LLVM to compile programs that will generate task graphs for later analysis.  The analysis component can use any C++11 enabled compiler.

LLVM for Contech: (tested with LLVM 3.2, 3.3,[3.3 + OpenMP](http://clang-omp.github.io/), and 3.4)

LTO support - see [LLVM Gold Plugin](http://llvm.org/docs/GoldPlugin.html)

May require setting CC and CXX before running configure.
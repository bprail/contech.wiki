Now that you have built clang and the Contech LLVM pass using [[Getting Started]], these directions will walk through the steps to instrument a program and generate a task graph for use by backend analysis tools.



Build a program using scripts/contech_wrapper.py as the compiler and linker.  Pass all flags as normal.  An instrumented binary will be produced.  Run this binary.  /tmp/contech_fe -> middle/middle.
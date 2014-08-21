This page summarizes the status and maximum input used with each of the PARSEC 3.0 benchmarks.

* Blackscholes - 
* Bodytrack - Change in LLVM 3.3 disabled support for libraries of bitcode files, changed makefile to link with the .o files
* Dedup - Change to encoder.h to include headers for fstat
* facesim - Significant code is placed in a library, would require more work than bodytrack to circumvent.
* Splash2x LU - Change run.sh to use splash2x path, not splash2
* Splash2x Water_nsquared - On simmedium, Contech memory limit is invoked.  Middle layer crashes with bad_alloc.
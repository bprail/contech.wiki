This is a proposed research project.  At this time, Contech has minimal support for Cilk -- cilk_spawn and cilk_sync.

There is a Clang variant with support for Cilk - http://cilkplus.github.io/.  Build and install the compiler.  Then study the IR for common Cilk calls.  Identify the appropriate pieces to hook in to and possible write new instrumentation runtime routines to capture the parallelism.

Also, follow the work on OK from MIT at https://github.com/neboat?tab=repositories.

Petros Eskinder, GT, conducted a study of the support that Contech provides - https://github.com/ElPetros/cilk-benchmarking-suite.
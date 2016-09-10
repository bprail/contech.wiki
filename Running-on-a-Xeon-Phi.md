(Knight's Landing)[https://en.wikipedia.org/wiki/Xeon_Phi] is listed as a (supported architecture)[http://llvm.org/releases/3.9.0/docs/ReleaseNotes.html#changes-to-the-x86-target] for LLVM 3.9.  Is that enough?

Here are the following pieces required of the project:
* Compiling instrumented code
* Launching said code on Xeon Phi
* Allocating and managing buffers on Xeon Phi
* Measuring costs of instrumentation
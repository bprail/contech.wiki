Initial support for only recording events in the Region of Interest (ROI) is based on PARSEC's model of ROI calls (see below).  Contech also requires that an environment variable, CONTECH_ROI_ENABLE is set (i.e., assigned a value).  Without the environment variable, the whole program is recorded.  Only the roi_begin / end calls are required to record events in an ROI.

Initial support tested with PARSEC using `__parsec_bench_begin()`, etc calls.  PARSEC runs ~1% faster and middle layer 5% faster from the reduced events.  Here is the model (based on PARSEC):

* Program start: Record nothing
* Main: Record everything, especially create thread 0
* bench_begin(): disable recording of events, still capture certain types such as create
* roi_begin(): enable all events (i.e., switch from initBuffer to allocate)
* roi_end(): disable all events, except certain types
* bench_end(): disable everything, or ignore?

The runtime provides the implementation of these routines, which are inserted into the code by the programmer.  The routines may also need a special include file for suites that do not define equivalent routines.
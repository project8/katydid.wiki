Known bugs/features/things-to-watch-out-for should be listed here. Please try to keep the list up-to-date as new things are found and existing problems are solved.

# Things to watch out for
* JSON syntax errors in your configuration file will cause Katydid to exit with an error message.  It should specify where the problem is in the json file.
* Signal/slot connection errors will cause Katydid to exit with an error message.  There are three common variations (missing signal, missing slot, and mismatched signatures), and the error message should tell you how to diagnose what is actually wrong.
* If you are using a concurrent queue in multithreaded mode (including any KTDataQueueProcessorTemplate class such as KTMultiSliceClustering), if the queue times out, that processor will stop processing, and its thread will exit.  This is appropriate behavior if processing of an egg file is complete.  If this happens too early, while processing is still going on, it can cause an enormous memory leak, as slices aren't deleted properly and new slices continue to be created.  Try increasing the timeout time to solve this issue.

# Problems while running

* **Segmentation violation originating in FFTW (?)**

    Exact cause unknown, but it's something having to do with FFTW in KTComplexFFTW, when the destructor is called.

    Only occurs in certain configurations, but what part of the configuration is necessary for the problem to occur is unknown.  It may be that it only occurs when multiple instances of KTComplexFFTW are being used (whether this holds true for KTSimpleFFT also is unknown).

    Stack trace:
```
#5  0x000000010bbbed28 in awake ()
#6  0x000000010bbb7889 in fftw_plan_awake ()
#7  0x000000010b133a95 in Katydid::KTComplexFFTW::~KTComplexFFTW (this=0x7fb23a6bc8c0) at .../katydid/Source/FFT/KTComplexFFTW.cc:53
#8  0x000000010b133a38 in Katydid::KTComplexFFTW::~KTComplexFFTW (this=0x7fb23a6bc8c0) at .../katydid/Source/FFT/KTComplexFFTW.cc:53
#9  0x000000010b133abc in non-virtual thunk to Katydid::KTComplexFFTW::~KTComplexFFTW() () at .../katydid/Source/FFT/KTComplexFFTW.cc:58
#10 0x000000010a41b9d3 in Katydid::KTProcessorToolbox::ClearProcessors (this=0x7fff69f4c6c8) at .../katydid/Source/Core/KTProcessorToolbox.cc:352
#11 0x000000010a41b882 in Katydid::KTProcessorToolbox::~KTProcessorToolbox (this=0x7fff69f4c6c8) at .../katydid/Source/Core/KTProcessorToolbox.cc:39
#12 0x000000010a41b855 in Katydid::KTProcessorToolbox::~KTProcessorToolbox (this=0x7fff69f4c6c8) at .../katydid/Source/Core/KTProcessorToolbox.cc:38
#13 0x000000010a3583a0 in main (argc=3, argv=0x7fff69f4c7e0) at .../katydid/Source/Applications/Main/Katydid.cc:51
```
    So far this has not been a problem for getting results, because all writing of output is complete before destructors are called.

# Missing features

* Support is incomplete for different ways of combining threads via KTProcessorToolbox.  Currently, for multi-threaded operation, all *processors* specified in the *run-queue* will be run in parallel, in a single thread group. When there is a use case for something more complicated, the correct implementation can be made.
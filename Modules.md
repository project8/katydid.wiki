Katydid is divided into several modules, each of which builds a shared-object library.  Each module has a general purpose, and the classes that go into each module pertain primarily to that purpose.

Dependencies between the modules are certainly allowed, though care should be taken to ensure that those dependencies go only in one direction (i.e. be careful to avoid circular dependencies!).

The library filenames are libKatydid[ModuleName].so (or .dylib).

The modules in Katydid are:
* **Utility** -- General-use classes that are convenient and typically used throughout Katydid.
* **Core** -- Classes that comprise the various systems within Katydid (e.g. the system of data classes, or the configuration file system).
* **Egg** -- Classes used to read egg files and create events with the basic time-series data.
* **FFT** -- Classes for performing Fast Fourier Transforms.
* **Analysis** -- Higher-level analysis classes that don't otherwise have a module to call home.
* **Output** -- Classes used to output various types of data.  This module depends on all of the other Katydid modules, and no modules (currently) depend on it.
Two sets of executables are built: "Main" and "Validation."  The former includes the programs used for performing actual analyses.  The latter contains small applications used to verify particular parts of Katydid.

To build the Validation applications, you must set the ENABLE_TESTING flag in CMake.

## Main Applications
* **ChannelCorrelator** -- Perform a correlation between channels. Data are written out in a basic ROOT file.
* **ExtractPowerSpectra** -- Perform an FFT of each channel and write out the power spectrum to a basic ROOT file.
* **SimpleElectronHunt** -- The original code to perform the simple electron hunt. Please use SimpleElectronHunt2 instead.
* **SimpleElectronHunt2** -- The improved code to perform the simple electron hunt.  A sliding-window FFT is performed on each event, and clusters of high-power bins going generally up in frequency are identified as electron candidates.  Candidate frequencies are output to a text file.

## Validation Applications
* **TestApplication**
* **TestAxisProperties**
* **TestBasicROOTFilePublisher**
* **TestComplexPolar**
* **TestCorrelator**
* **TestCutableArray**
* **TestCutIterator**
* **TestEggHatching**
* **TestLogger**
* **TestParameterStore**
* **TestSignalsAndSlots**
* **TestSimpleFFT**
* **TestVector**
### Very Basic Getting-Started Notes

These instructions assume that you've compiled and installed Katydid. The installation prefix will be referred to as ${PREFIX}.
* Several example configuration files are included with Katydid; they are installed in the ```${PREFIX}/config ``` directory.
* Start with the configuration file KatydidPSConfig.json. It will extract a single time slice from an egg file, perform a Fourier Transform, and save a plot of the power spectrum to a ROOT file.
* Make a copy of the configuration file in the directory from which you'll run Katydid.
* Customize the input egg file and the output ROOT file. You can use absolute or relative paths (relative paths are relative to the directory in which Katydid is run).
* Run Katydid with the following command:
```
> ${PREFIX}/bin/Katydid -c KatydidPSConfig.json
```
* Open the output ROOT file (e.g. ```> root MyPowerSpectrum.root```). The histogram of the frequency spectrum will be called ```histFSpolar_0_0```.


### Notes about getting started with Katydid
**How did it go for you? Suggestions? Problems? Additions?**

* . . .
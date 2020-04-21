## Command Line Usage

For the help menu: java -jar SIP_HiC.jar -h

SIP run with java 8

More info on the parameters [here](https://github.com/PouletAxel/SIP/wiki/Explanations-of-Parameters)

#### Usage:

* `java -jar SIP_HiC.jar hic <hicFile> <chrSizeFile> <Output> <juicerToolsPath> [options]`
* `java -jar SIP_HiC.jar cool <mcoolFile> <chrSizeFile> <Output> <cooltoolsPath> <coolerPath> [options]`
* `java -jar SIP_HiC.jar processed <Directory with processed data> <chrSizeFile> <Output> [options]`

#### Parameters:

* **chrSizeFile**: path to the chr size file, with the same name of the chr as in the hic file (i.e. chr1 does not match Chr1 or 1).
* **-res**: resolution in bases (default 5000 bases).
* **-mat**: matrix size to use for each chunk of the chromosome (default 2000 bins).
* **-d**: diagonal size in bins, remove the maxima found at this size (eg: a size of 2 at 5000 bases resolution removed all maxima detected &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;at a distance inferior or equal to 10kb) (default 6 bins).
* **-g**: Gaussian filter: smoothing factor to reduce noise during primary maxima detection (default 1.5).
* **-cpu**: Number of CPU used for SIP processing (default 1)
* **-factor**: Multiple resolutions can be specified using: -factor 1: run only for the input res (default)
     * -factor 2: res and res*2.
     * -factor 3: res and res*5.
     * -factor 4: res, res*2 and res*5.
* **-max**: Maximum filter: increases the region of high intensity (default 2).
* **-min**: Minimum filter: removes the isolated high value (default 2).
* **-sat**: % of saturated pixel: enhances the contrast in the image (default 0.01).
* **-t**: Threshold for loops detection (default 2800).
* **-nbZero**: number of zeros: number of pixels equal to zero that are allowed in the 24 pixels surrounding the detected maxima (default 6).
* **-norm**: <NONE/VC/VC_SQRT/KR> only for hic option (default KR).
* **-del**: true or false, whether not to delete tif files used for loop detection (default true).
* **-fdr**: Empirical FDR value for filtering based on random sites (default 0.01).
* **-isDroso**: default false, if true apply extra filter to help detect loops similar to those found in _D. melogaster_ cells.
* **-h, --help** print help

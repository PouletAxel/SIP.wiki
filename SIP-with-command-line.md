## Command Line Usage
For the help menu: java -jar SIP_HiC.jar -h

SIP Version 1 run with java 8

More info on the parameters [here](https://github.com/PouletAxel/SIP/wiki/Explanations-of-Parameters)
#### Usage:
* `java -jar SIP_HiC.jar hic <hicFile> <chrSizeFile> <Output> <juicerToolsPath> [options]`

* `java -jar SIP_HiC.jar processed <Directory with processed data> <chrSizeFile> <Output> [options]`

#### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **chrSizeFile**: path to the chr size file, with the same name of the chr as in the hic file (i.e. chr1 does not match Chr1 or 1).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-res**: resolution in bases (default 5000 bases).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-mat**: matrix size to use for each chunk of the chromosome (default 2000 bins).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-d**: diagonal size in bins, remove the maxima found at this size (eg: a size of 2 at 5000 bases resolution removed all maxima detected &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;at a distance inferior or equal to 10kb) (default 6 bins).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-g**: Gaussian filter: smoothing factor to reduce noise during primary maxima detection (default 1.5).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-cpu**: Number of CPU used for SIP processing (default 1)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-factor**: Multiple resolutions can be specified using: -factor 1: run only for the input res (default)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -factor 2: res and res*2.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -factor 3: res and res*5.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -factor 4: res, res*2 and res*5.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-max**: Maximum filter: increases the region of high intensity (default 2).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-min**: Minimum filter: removes the isolated high value (default 2).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-sat**: % of saturated pixel: enhances the contrast in the image (default 0.01).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-t**: Threshold for loops detection (default 2800).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-nbZero**: number of zeros: number of pixels equal to zero that are allowed in the 24 pixels surrounding the detected maxima (default 6).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-norm**: <NONE/VC/VC_SQRT/KR> only for hic option (default KR).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-del**: true or false, whether not to delete tif files used for loop detection (default true).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-fdr**: Empirical FDR value for filtering based on random sites (default 0.01).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-isDroso**: default false, if true apply extra filter to help detect loops similar to those found in D. melogaster cells.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-isAccurate**: sacrifice speed for increased accuracy (default false).



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **-h, --help** print help

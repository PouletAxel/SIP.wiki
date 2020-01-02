#### hic or processed method:

The program has two options **hic** or **processed**. With the **hic** option, your input will be a juicer derived .hic file. Advice: Run our method with the hic file q30.

_For example: https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined_30.hic_

Note: We recommend downloading the .hic file first to run SIP faster, but a web address to the .hic file can be used. 

Use the **processed** option if you have already run SIP and are optimizing parameters. This avoids the time it takes to dump the observed values from the .hic file. Alternatively, users can create their own processed files with the following format:

_The processed files have this format (tabulated file without header):_

`chr1 chr2 value distance normalized value`

`560000 565000 1499.2633 5.84271154556146`

If generating your own processed files, divide the chromosome into small chunks (10 Mb) with all the chunks in each chromosome placed in a directory with the chromosome name. Each chromosome should have own directory with multiple files corresponding to each chunk. The file name recognized by SIP requires the chromosome name, the start coordinate of the chunk, and the end coordinate of the chunk (eg: 1_5000000_14999999.txt). The program will run for each chromosome specified in the chromosome size file. If you want to run SIP on single chromosome, then only include that chromosome in your size file.

#### -res
Choose the resolution that best suits the data. We recommend **5 kb for high resolution datasets** and **10 kb for others**. You can also choose to call loops at 5, 10, and 25 kb by setting this to 5000 and then setting **- factor 4**. **The resolution chosen must be present in the .hic file**. If your matrix is sparse increase the resolution that will avoid the increase of false positive. And you will obtain more robust result. The resolution have to be in the hic file.

#### -mat
Changing this will alter the sizes of the matrices stored and can affect the computation time and memory.

#### -d
The number of bins around the diagonal to ignore which affects the minimum size of the loop that is called. This should be changed empirically based on the noise at the diagonal in each dataset. Better to ignore the shortest interaction. You can decrease the number you will increase the number of loops detected close the diagonal of the matrices and risk to increase the amount of false positive. 

#### -g
The amount of smoothing applied to help decrease artefacts. We recommend leaving this setting at 2. But if the signal of your HiC map is really nosy you can increase the value of the Gaussian blur to smooth the signal and decrease the false positive detection but that will also decrease the number of loops detected.

#### -cpu
Specifies the number of CPUs used for SIP processing (default 1).

#### -factor
Specifies if loop calling should be performed at multiple resolutions.

#### -max
Increases the value around the pixels of high intensity during image analysis. Increase the max filter
will enlarge the size of the bright spot. Decrease the value will be not really efficiency. It is better to keep
the same value for the min and max filter.

#### -min
Removes isolated high intensity pixels during image analysis. Increase the min filter will
remove more small bright spot in enriched region and can remove some potential loop. Decrease the value
will be not really efficiency. It is better to keep the same value for the min and max filter.

#### -sat
Percentage of saturated pixels in each matrix used to compute the contrast. If the signal of your
HiC data is low and sparse you can increase it. Avoid to increase too much you will detect a lot false positive.

#### -t
The initial threshold at which loops are detected. Increase it and you will obtain fewer loop
really robust, decrease and you will obtain more loops with a lot of potential false positive.

#### -nbZero
Used to filter false positives close to un-mappable regions by examining the number of pixels in the
neighbourhood that are zero. Increase the number of zero allowed around. So loops can be detected in region less enriched.

#### -norm
The normalization scheme to use. We recommend Knight-Ruiz (KR / balanced) from juicer. Must be present
in the .hic file.

#### -del
Whether or not to delete the image files created during loop detection.

#### -fdr
The empirical fdr value to use.

#### -isDroso: 
default false, if true apply specific filter due to the specific enrichment of loops in D. mel. You can used this parameter if you HiC map is similar to drosophila one, with loop characterized less by the decay, so the region enrichment filter are removed if this parameter is true.
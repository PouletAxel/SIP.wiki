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
Choose the resolution that best suits the data. We recommend **5 kb for high resolution datasets** and **10 kb for others**. You can also choose to call loops at 5, 10, and 25 kb by setting this to 5000 and then setting **- factor 4**. The resolution chosen must be present in the .hic file.

#### -mat
Changing this will alter the sizes of the matrices stored and can affect the computation time and memory.

#### -d
The number of bins around the diagonal to ignore which affects the minimum size of the loop that is called. This should be changed empirically based on the noise at the diagonal in each dataset.

#### -g
The amount of smoothing applied to help decrease artifacts. We recommend leaving this setting at 2.

#### -cpu
Specifies the number of CPUs used for SIP processing (default 1).

#### -hichip
Use this option for calling loops in HiChIP data. Caution: loop calling in HiChIP has not been extensively
validated.

#### -factor
Specifies if loop calling should be performed at multiple resolutions.

#### -max
Increases the pixels of high intensity during image analysis.

#### -min
Removes isolated high intensity pixels during image analysis.

#### -sat
Percentage of saturated pixels in each matrix used to compute the contrast.

#### -t
The initial threshold at which loops are detected.

#### -nbZero
Used to filter false positives close to unmappable regions by examining the number of pixels in the
neighborhood that are zero.

#### -norm
The normalization scheme to use. We recommend Knight-Ruiz (KR / balanced) from juicer. Must be present
in the .hic file.

#### -del
Whether or not to delete the image files created during loop detection.

#### -fdr
The empirical fdr value to use.

#### -isDroso: 
default false, if true aplly specific filter due to the specific enrichment of loops in D. mel
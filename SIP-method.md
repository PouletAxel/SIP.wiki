## Dumping Data with juicer tools

**SIP** was developed to analyze the hic experiment based on the .hic file. The first step of SIP is to obtain the raw interaction values for the resolution (bin size) chosen by the user. Many Hi-C maps are stored as juicer .hic files so we utilize juicer tools to retrieve this information for each chromosomal chunk (chunk size depending on the size of the matrix chosen by the user).

Data is dumped at the resolution and with the normalization chosen by the user (normalization options created from juicer are KR/NONE/VC/VC_SQRT). **KR** normalization is preferred. Furthermore, the **Coverage vector (VC)** is also retrieved at the same resolution to filter rows and columns within the matrix with insufficient data.

The genome is analyzed by **sliding windows** depending on the **resolution** and **matrix size** specified by the user. For example, a resolution of 5kb with a matrix size of 2000 (default parameters) covers a 10Mb region. Retrieved data is distance normalized by the formula:

_valueNormalized = 1 + ((value − expected)⁄expected + 1)_ 

and is used to compute the loops score (Figure 1).

## Image Processing methods
## Detection of regional maxima and loop filtering

# SIP Documentation
## Introduction
SIP (Significant Interaction Peak caller) is a tool to identify and analyze loops that appear as high intensity
signal in Hi-C maps (**.hic and .mcool files**). This program is written in java and can be run on Linux, Windows, or MAC systems and
includes either command line options or a graphical user interface.

***

## Installation and Quick Start
1. Download the latest SIP jar file (https://github.com/PouletAxel/SIP/releases) with java 8 available on the
server or computer. Because this is a jar file, MAC users may have to change the default security settings to
enable the download.

1. Download the dependencies which will be used within SIP later:
    1. **juicer toolbox:** A program used to dump the data from the .hic file is available here:(https://github.com/aidenlab/juicer/wiki/Download), (Durand et al., 2016).
    1. **cooler and cooltols:** if you want use SIP with .mcool file you have to install cooler (https://github.com/mirnylab/cooler)  (version >= 0.8.6) and cooltools (https://github.com/mirnylab/cooltools) (version >= 0.3.0) (Abdennur and Mirny, 2020). **But those dependencies are not necessary if you are only running SIP with .hic file.** 
    1. **Chromosome size file:** with each chromosome. The format is each line **tab-delimited** with:

> `chrName   size`


## Command line usage

For the help menu: java -jar SIP_HiC.jar -h

SIP run with java 8

Usage:
* `java -jar SIP.jar hic <hicFile> <chrSizeFile> <Output> <juicerToolsPath> [options]`
* `java -jar SIP.jar cool <mcoolFile> <chrSizeFile> <Output> <cooltoolsPath> <coolerPath> [options]`
* `java -jar SIP.jar processed <Directory with processed data> <chrSizeFile> <Output> [options]`

For more information download documentation ([SIP HiC documentation](https://github.com/PouletAxel/SIP/releases/))

## GUI usage

#### Launch GUI 

To launch the GUI : `java -jar SIP_HiC.jar` without any options. 
Alternately, you should be able to just double-click on the jar file if java file is configured correctly.

For more information download documentation ([SIP HiC documentation](https://github.com/PouletAxel/SIP/releases/))

## Output bedpe file

Each row corresponds to the 15 columns of the output file

**1 chromosome1:** Left anchor chromosome

**2 x1:** Left anchor coordinate start

**3 x2:** Left anchor coordinate end

**4 chromosome2:** Right anchor chromosome

**5 y1:** Right anchor coordinate start

**6 y2:** Right anchor coordinate end

**7 color:** color for the loops display on juicer (black default)

**8 APScoreAvg:** peak analysis score of the loop

**9 ProbabilityofEnrichment:** Poisson Probability Score

**10 RegAPScoreAvg:** regional peak analysis score (taking the Average value of the neighborhood 9 of the loop)

**11 Avg_diffMaxNeihgboor_1:** avg differential between the loops and the 8 forming the first neighborhood

**12 Avg_diffMaxNeihgboor_2:** avg differential between the loops and the 24 forming the first and second neighborhood

**13 avg:** Average value of the neighborhood 9 of the loop

**14 std:** Std value of the neighborhood 9 of the loop

**15 value:** value of the loop

## Citing SIP

If you use SIP or SIPMeta, please cite us.

Rowley MJ, Poulet A, Nichols MH, Bixler BJ, Sanborn AL, Brouhard EA, Hermetz K, Linsenbaum H, Csankovszki G, Lieberman Aiden E, Corces G. Analysis of Hi-C data using SIP effectively identifies loops in organisms from C. elegans to mammals. Genome Research 2020.

## Bibliography

Abdennur, N., Mirny, L.A., 2020. Cooler: scalable storage for Hi-C data and other genomically labeled arrays. Bioinformatics 36, 311–316. https://doi.org/10.1093/bioinformatics/btz540

Durand, N.C., Shamim, M.S., Machol, I., Rao, S.S.P., Huntley, M.H., Lander, E.S., Aiden, E.L., 2016. Juicer Provides a One-Click System for Analyzing Loop-Resolution Hi-C Experiments. Cell Syst. 3, 95–98. https://doi.org/10.1016/j.cels.2016.07.00


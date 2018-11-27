# Peak Calling

## Dependencies
### Command line 
[samtools v1.3.1](https://github.com/samtools/samtools/releases/tag/1.3.1), [MACS2 v.2.1.1.20160309](https://github.com/taoliu/MACS)

### Python 
None

### R  
None

## Introduction
After alignment of the ATAC-seq data (see [here](https://github.com/pwh124/open_chromatin/wiki/Alignment)), peaks of open chromatin were called. In order to do this, .bam alignment files from each cell population replicate were merged into "joint" .bam files so that each cell population was represented by one alignment file. Peaks were then called on the joint files.

The following scripts were run on a server where they could be parallelized. Due to their relatively short length, scripts used were written below instead of stored in a shell script.

### Merging replicates
Depending upon the number of files meant to be merged, the number of input files was changed for this script for each population. The .bam file replicates are entered when running the shell script (_FILE1_, _FILE2_, etc.). The last variable taken from the command line is the prefix that will be placed on the resulting files (_NAME_).

```bash
FILE1=$1
FILE2=$2
FILE3=$3
NAME=$4

$samtools_path/samtools merge -@ 15 ../../../final_mm10_alignments_5-4-18/merged/${NAME}.bam ${FILE1} ${FILE2} ${FILE3}

cd ../../../final_mm10_alignments_5-4-18/merged

$samtools_path/samtools sort -@ 15 -o sorted_${NAME}.bam ${NAME}.bam
$samtools_path/samtools index sorted_${NAME}.bam
```

### Calling peaks
After merging all the replicates together for each cell population, the peaks of open chromatin were called using the [MACS2](https://github.com/taoliu/MACS). The parameters used for MACS are similar to what has been used in recent ATAC-seq papers, for example [Cusanovich, 2018](https://www.ncbi.nlm.nih.gov/pubmed/29539636). 


```shell
TMPDIR=$SCRATCH/tmp

for i in `ls -v sorted*bam`
do
$macs2_path/macs2 callpeak --nomodel \
--shift -100 \
--extsize 200 \
--keep-dup all \
--gsize mm \
-t $i \
-n shift_ext_${i%.bam} \
--outdir ../../called_peaks/merged_peaks_shift-ext_7-3-18
wc -l ../../called_peaks/merged_peaks_shift-ext_7-3-18/shift_ext_${i%.bam}_peaks.xls
done

exit 0
```
### Creating master peak set
In order to compare samples, a master peak set needed to be created. In order to do this, the [bedtools merge command](https://bedtools.readthedocs.io/en/latest/content/tools/merge.html). This merged all peaks that overlapped into a single peak.

```bash
cat *narrowPeak atac_all_cells.narrowPeak
sort -k1,1 -k2,2n atac_all_cells.narrowPeak > sorted_atac_all_cells.bed
bedtools merge -i sorted_atac_all_cells.bed -c 4 -o collapse,count > merged_sorted_atac_all_cells.bed

wc -l *atac*
2128339 atac_all_cells.narrowPeak
2128339 sorted_atac_all_cells.bed
629961 merged_sorted_atac_all_cells.bed
```
 
However, this merged peak set needs to be filtered for blacklisted regions.

### Creating blacklist
```bash
cat JDB_blacklist.mm10.bed mm10_atac-encode_blacklist.bed | sort -k1,1 -k2,2n > combined_mm10_blacklist.bed
bedtools merge -i combined.bed -d 10 > mm10.blacklist.bed
```

### Filtering against blacklist
```bash
bedtools intersect -a merged_sorted_atac_all_cells.bed -b ../../blacklists/mm10.blacklist.bed -v > cleaned_merged_sorted_atac_all_cells.bed
```
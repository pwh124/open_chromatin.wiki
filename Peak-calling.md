# Peak Calling

## Dependencies


After alignment of the ATAC-seq data (see [here](https://github.com/pwh124/open_chromatin/wiki/Alignment)), peaks of open chromatin were called. In order to do this, .bam alignment files from each cell population replicate were merged into "joint" .bam files so that each cell population was represented by one alignment file. Peaks were then called on the joint files.

The following scripts were run on a server where they could be parallelized. Due to their relatively short length, scripts used were written below instead of stored in a shell script.

### Merging replicates
Depending on the number of files meant to be merged, the input

```bash
FILE1=$1
FILE2=$2
FILE3=$3
NAME=$4

$samtools/samtools merge -@ 15 ../../../final_mm10_alignments_5-4-18/${NAME}.bam ${FILE1} ${FILE2} ${FILE3}

cd ../../../final_mm10_alignments_5-4-18/

$samtools/samtools sort -@ 15 -o sorted_${NAME}.bam ${NAME}.bam
$samtools/samtools index sorted_${NAME}.bam
```

### Calling peaks



```shell
TMPDIR=$SCRATCH/tmp

cd merged/

for i in `ls -v sorted*bam`
do
macs2 callpeak --nomodel \
--shift -100 \
--extsize 200 \
--keep-dup all \
--gsize mm \
-t $i \
-n shift_ext_${i%.bam} \
--outdir ../../called_peaks/merged_peaks_shift-ext_7-3-18
done

exit 0
```
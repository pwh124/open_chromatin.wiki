# Peak Calling

### Merging replicates
```bash
FILE1=$1
FILE2=$2
FILE3=$3
NAME=$4

module load samtools

samtools merge -@ 15 ../../../final_mm10_alignments_5-4-18/${NAME}.bam ${FILE1} ${FILE2} ${FILE3}

cd ../../../final_mm10_alignments_5-4-18/

samtools sort -@ 15 -o sorted_${NAME}.bam ${NAME}.bam
samtools index sorted_${NAME}.bam
```

### Calling peaks
```shell
TMPDIR=$HOME/tmp

module load use.own
module load macs2

cd merged/

for i in `ls -v sorted*bam`
do
macs2 callpeak --nomodel \
--shift -100 \
--extsize 200 \
--keep-dup all \
--gsize mm \
-t $i -n shift_ext_${i%.bam} \
--outdir ../../called_peaks/merged_peaks_shift-ext_7-3-18
done

exit 0
```
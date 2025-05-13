# Tutorial: using juncmut to obtain splicing junction associated variant

## Preparation

### System requirements

 - CPU: 8vCPUs
 - Memory: 32GByte RAM
 - Free space: 80GByte

### Pull apptainer images

Use the following command to pull the required apptainer images.

```
mkdir $PWD/image
apptainer pull $PWD/image/sra-tools_3.0.0.sif docker://aokad/sra-toolkit:2.11.0
apptainer pull $PWD/image/star_0.3.0.sif docker://gcatworkflow/star:0.3.0
apptainer pull $PWD/image/juncmut_0.6.1.sif docker://aokad/juncmut:0.6.1
```

### Download reference files

Use the following command to download the reference.

```
mkdir $PWD/reference

wget https://api.gdc.cancer.gov/data/254f697d-310d-4d7d-a27b-27fbf767a834 -O $PWD/reference/GRCh38.d1.vd1.fa.tar.gz
tar -xvf $PWD/reference/GRCh38.d1.vd1.fa.tar.gz -C $PWD/reference/
rm $PWD/reference/GRCh38.d1.vd1.fa.tar.gz
```

Next, create STAR index file. (40 minutes)

```
mkdir $PWD/reference/star-2.7.9a_gencode-45
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_45/gencode.v45.annotation.gtf.gz \
  -P $PWD/reference/star-2.7.9a_gencode-45
gzip -dv $PWD/reference/star-2.7.9a_gencode-45/gencode.v45.annotation.gtf.gz

apptainer exec $PWD/image/star_0.3.0.sif STAR \
--runThreadN 8 \
--runMode genomeGenerate \
--genomeDir $PWD/reference/star-2.7.9a_gencode-45 \
--genomeFastaFiles $PWD/reference/GRCh38.d1.vd1.fa \
--sjdbGTFfile $PWD/reference/star-2.7.9a_gencode-45/gencode.v45.annotation.gtf \
--sjdbOverhang 100
```

### RNA data

The RNA Sequencing data used in the [paper](https://www.nature.com/articles/s41467-024-55185-y) is available through the public sequence repository service (BioProject ID: PRJEB3366):

 - [ERR188236](https://www.ncbi.nlm.nih.gov/sra/ERX162864)

[SRA-toolkit](https://github.com/ncbi/sra-tools) is a set of tools for working with data registered in the SRA.

Use the following command to download sequence data. (30 minutes)

```
mkdir -p $PWD/fastq/ERR188236
apptainer exec $PWD/image/sra-tools_3.0.0.sif fasterq-dump -e 8 -O $PWD/fastq/ERR188236 ERR188236
```

Next, alignment with STAR and sorting with samtools.

```
mkdir -p $PWD/bam/ERR188236/
apptainer shell $PWD/image/star_0.3.0.sif

apptainer> STAR \
 --genomeDir $PWD/reference/star-2.7.9a_gencode-45 \
 --readFilesIn $PWD/fastq/ERR188236/ERR188236_1.fastq $PWD/fastq/ERR188236/ERR188236_2.fastq \
 --outFileNamePrefix $PWD/bam/ERR188236/ERR188236. \
 --outSAMstrandField intronMotif \
 --outSAMunmapped Within \
 --alignMatesGapMax 500000 \
 --alignIntronMax 500000 \
 --alignSJstitchMismatchNmax -1 -1 -1 -1 \
 --outSJfilterDistToOtherSJmin 0 0 0 0 \
 --outSJfilterOverhangMin 12 12 12 12 \
 --outSJfilterCountUniqueMin 1 1 1 1 \
 --outSJfilterCountTotalMin 1 1 1 1 \
 --chimSegmentMin 12 \
 --chimJunctionOverhangMin 12 \
 --outSAMtype BAM Unsorted \
 --runThreadN 6

apptainer> samtools sort -T $PWD/bam/ERR188236/ERR188236.Aligned.sortedByCoord.out \
 -@ 6 -m 3G $PWD/bam/ERR188236/ERR188236.Aligned.out.bam \
 -O bam > $PWD/bam/ERR188236/ERR188236.Aligned.sortedByCoord.out.bam

apptainer> samtools index $PWD/bam/ERR188236/ERR188236.Aligned.sortedByCoord.out.bam
apptainer> exit
```

Remove temporary files.
```
rm -r $PWD/fastq/ERR188236/
rm $PWD/bam/ERR188236/ERR188236.Aligned.out.bam
```

### UCSC genome annotation database

Use the following command to download the UCSC genome annotation database.

```
mkdir -p $PWD/gencode
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_46/gencode.v46.basic.annotation.gtf.gz -P $PWD/gencode
```

### Control panel files

We prepared a control panel that has been created, which you can download by the following command:
```
mkdir -p $PWD/control_panel
wget https://zenodo.org/records/10686502/files/SJ_control_2_4_liftHg38_chr.sort.bed.gz -P $PWD/control_panel/
apptainer exec $PWD/image/juncmut_0.6.1.sif tabix $PWD/control_panel/SJ_control_2_4_liftHg38_chr.sort.bed.gz

wget https://zenodo.org/records/10686502/files/gtex_hg38_r2s8.bed.gz -P $PWD/control_panel/
apptainer exec $PWD/image/juncmut_0.6.1.sif tabix $PWD/control_panel/gtex_hg38_r2s8.bed.gz
```

## detect stage

This step detects the SSCV result. (few minutes)
```
mkdir -p $PWD/output/ERR188236
apptainer exec $PWD/image/juncmut_0.6.1.sif \
  juncmut detect \
    $PWD/bam/ERR188236/ERR188236.SJ.out.tab \
    $PWD/bam/ERR188236/ERR188236.Aligned.sortedByCoord.out.bam \
    $PWD/output/ERR188236/ERR188236.juncmut.txt \
    $PWD/reference/GRCh38.d1.vd1.fa \
    $PWD/gencode/gencode.v46.basic.annotation.gtf.gz \
    --control_file $PWD/control_panel/SJ_control_2_4_liftHg38_chr.sort.bed.gz $PWD/control_panel/gtex_hg38_r2s8.bed.gz \
    --read_num_thres 3 --freq_thres 0.05 --mut_num_thres 2 --mut_freq_thres 0.05

apptainer exec $PWD/image/juncmut_0.6.1.sif \
  juncmut filt_bam \
    $PWD/output/ERR188236/ERR188236.juncmut.txt \
    $PWD/bam/ERR188236/ERR188236.Aligned.sortedByCoord.out.bam \
    $PWD/output/ERR188236/ERR188236.juncmut.filt.bam \
    $PWD/gencode/gencode.v46.basic.annotation.gtf.gz
```

After successful completion, you will be able to find the result file names as `$PWD/output/ERR188236/ERR188236.juncmut.txt`. 

```
$PWD/output/
    ├ ERR188236/
    ├── ERR188236.juncmut.filt.bam
    ├── ERR188236.juncmut.filt.bam.bai
    └── ERR188236.juncmut.txt
```

## sjclass stage

This step classifies the types of splicing consequences. Furthermore, this step predicts the resulting amino acid changes, the generation of premature termination codons (PTCs), and assess the susceptibility to nonsense-mediated decay (NMD).

```
apptainer exec $PWD/image/juncmut_0.6.1.sif \
  juncmut sjclass \
    $PWD/output/ERR188236/ERR188236.juncmut.txt \
    $PWD/output/ERR188236/ERR188236.juncmut.sjclass.txt \
    $PWD/output/ERR188236/ERR188236.juncmut.filt.bam \
    $PWD/bam/ERR188236/ERR188236.SJ.out.tab \
    $PWD/reference/GRCh38.d1.vd1.fa \
    $PWD/gencode/gencode.v46.basic.annotation.gtf.gz
```

After successful execution, you will be able to find the result file names as `$PWD/output/ERR188236/ERR188236.juncmut.sjclass.txt`.

## alu stage

This step overlaps variant coordinates (detected by `juncmut detect`) with genomic regions annotated as part of the SINE family.  
Furthermore, it converts the positions of `juncmut_primary_SS` and `juncmut_secondary_SS` (identified by `juncmut sjclass`) to coordinates on the Alu consensus sequence.

As a preparation step, download the repeat database from UCSC and extract information for the SINE family, then convert it into BED format.
```
mkdir -p $PWD/rmsk
wget http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/rmsk.txt.gz -P $PWD/rmsk
wget https://raw.githubusercontent.com/ncc-gap/juncmut/refs/heads/master/db/code/proc_rmsk.py
python $PWD/proc_rmsk.py $PWD/rmsk/rmsk.txt.gz $PWD/rmsk/rmsk_sine.bed
```

Next, execute the `juncmut alu` command.
```
apptainer exec $PWD/image/juncmut_0.6.1.sif \
  juncmut alu \
    $PWD/output/ERR188236/ERR188236.juncmut.sjclass.txt \
    $PWD/output/ERR188236/ERR188236.juncmut.sjclass.alu.txt \
    $PWD/rmsk/rmsk_sine.bed \
    $PWD/reference/GRCh38.d1.vd1.fa \
    --alu Alu_Funakoshi
```

After successful execution, you will be able to find the result file names as `$PWD/output/ERR188236/ERR188236.juncmut.sjclass.alu.txt`.

## annot and filt stage

This step annotates gene information to the SSCV data obtained above.

```
apptainer exec $PWD/image/juncmut_0.6.1.sif \
  juncmut annot \
    $PWD/output/ERR188236/ERR188236.juncmut.txt \
    $PWD/output/ERR188236/ERR188236.juncmut.annot.txt \
    $PWD/reference/GRCh38.d1.vd1.fa \
    --gnomad s3://gnomad-public-us-east-1/release/3.0/vcf/genomes/gnomad.genomes.r3.0.sites.vcf.bgz
```

After successful execution, you will be able to find the result file names as `$PWD/output/ERR188236/ERR188236.juncmut.annot.txt`.

Next step removes common variants (those whose allele frequencies are greater than 0.01 according to the gnomAD database).

```
apptainer exec $PWD/image/juncmut_0.6.1.sif \
  juncmut filt \
    $PWD/output/ERR188236/ERR188236.juncmut.annot.txt \
    $PWD/output/ERR188236/ERR188236.juncmut.annot.filt.txt
```

After successful execution, you will be able to find the result file names as `$PWD/output/ERR188236/ERR188236.juncmut.annot.filt.txt`.

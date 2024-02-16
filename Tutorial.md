# Tutorial: using juncmut to obtain splicing junction associated variant

## Preparation

### System requirements

 - CPU: 8vCPUs
 - Memory: 32GByte RAM
 - Free space: 300GByte

### Pull singularity images

Use the following command to pull the required singularity images.

```
mkdir $PWD/image
singularity pull $PWD/image/sra-tools_3.0.0.sif docker://aokad/sra-toolkit:2.11.0
singularity pull $PWD/image/star_0.3.0.sif docker://gcatworkflow/star:0.3.0
singularity pull $PWD/image/juncmut_0.5.5.sif docker://aokad/juncmut:0.5.5
```

### Download reference files

Use the following command to download the reference.

```
mkdir $PWD/reference
wget https://storage.googleapis.com/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta -P $PWD/reference/
wget https://storage.googleapis.com/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta.fai -P $PWD/reference/
```

Next, create STAR index file. (40 minutes)

```
mkdir $PWD/reference/star-2.7.9a_gencode-40
wget ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_40/GRCh37_mapping/gencode.v40lift37.annotation.gtf.gz \
  -P $PWD/reference/star-2.7.9a_gencode-40
gzip -dv $PWD/reference/star-2.7.9a_gencode-40/gencode.v40lift37.annotation.gtf.gz

singularity exec $PWD/image/star_0.3.0.sif STAR \
--runThreadN 8 \
--runMode genomeGenerate \
--genomeDir $PWD/reference/star-2.7.9a_gencode-40 \
--genomeFastaFiles $PWD/reference/Homo_sapiens_assembly38.fasta \
--sjdbGTFfile $PWD/reference/star-2.7.9a_gencode-40/gencode.v40lift37.annotation.gtf \
--sjdbOverhang 100
```

### RNA data

The RNA Sequencing data used in the bioRxiv paper is available through the public sequence repository service (BioProject ID: PRJEB3366):

 - [ERR204987](https://www.ncbi.nlm.nih.gov/sra/ERX179669)

[SRA-toolkit](https://github.com/ncbi/sra-tools) is a set of tools for working with data registered in the SRA.

Use the following command to download sequence data. (30 minutes)

```
mkdir -p $PWD/fastq/ERR204987
singularity exec $PWD/image/sra-tools_3.0.0.sif fasterq-dump -e 8 -O $PWD/fastq/ERR204987 ERR204987
```

Next, alignment with STAR and sorting with samtools. (30 minutes)

```
mkdir -p $PWD/bam/ERR204987/
singularity shell $PWD/image/star_0.3.0.sif

Singularity> STAR \
 --genomeDir $PWD/reference/star-2.7.9a_gencode-40 \
 --readFilesIn $PWD/fastq/ERR204987/ERR204987_1.fastq $PWD/fastq/ERR204987/ERR204987_2.fastq \
 --outFileNamePrefix $PWD/bam/ERR204987/ERR204987. \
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

Singularity> samtools sort -T $PWD/bam/ERR204987/ERR204987.Aligned.sortedByCoord.out \
 -@ 6 -m 3G $PWD/bam/ERR204987/ERR204987.Aligned.out.bam -O bam > $PWD/bam/ERR204987/ERR204987.Aligned.sortedByCoord.out.bam

Singularity> samtools index $PWD/bam/ERR204987/ERR204987.Aligned.sortedByCoord.out.bam
Singularity> exit
```

Remove temporary files.
```
rm -r $PWD/fastq/ERR204987/
rm $PWD/bam/ERR204987/ERR204987.Aligned.out.bam
```

### UCSC genome annotation database

Use the following command to download the UCSC genome annotation database.

```
mkdir -p $PWD/gencode
wget http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/wgEncodeGencodeBasicV34_hg38.txt.gz -P $PWD/gencode
```

### Control panel files

We prepared a control panel that has been created, which you can download by the following command:
```
mkdir -p $PWD/control_panel
wget https://zenodo.org/api/files/{uuid}/SJ_control_2_4_liftHg38_chr.sort.bed.gz -P $PWD/control_panel/
singularity exec $PWD/image/juncmut_0.5.5.sif tabix $PWD/control_panel/SJ_control_2_4_liftHg38_chr.sort.bed.gz

wget https://zenodo.org/api/files/{uuid}/gtex_hg38_r2s8.bed.gz -P $PWD/control_panel/
singularity exec $PWD/image/juncmut_0.5.5.sif tabix $PWD/control_panel/gtex_hg38_r2s8.bed.gz
```

## get stage

This step gets the SSCV result. (5 minutes)
```
mkdir -p $PWD/output/ERR204987
singularity exec $PWD/image/juncmut_0.5.5.sif \
  juncmut get \
    -input_file $PWD/bam/ERR204987/ERR204987.SJ.out.tab \
    -rna_bam $PWD/bam/ERR204987/ERR204987.Aligned.sortedByCoord.out.bam \
    -output_file $PWD/output/ERR204987/ERR204987.juncmut.txt \
    -output_bam $PWD/output/ERR204987/ERR204987.juncmut.filt.bam \
    -reference $PWD/reference/Homo_sapiens_assembly38.fasta \
    -control_file $PWD/control_panel/SJ_control_2_4_liftHg38_chr.sort.bed.gz $PWD/control_panel/gtex_hg38_r2s8.bed.gz \
    -genecode_gene_file $PWD/gencode/wgEncodeGencodeBasicV34_hg38.txt.gz \
    -read_num_thres 3 -freq_thres 0.05 -mut_num_thres 2 -mut_freq_thres 0.05
```

After successful completion, you will be able to find the result file names as `$PWD/output/ERR204987/ERR204987.juncmut.txt`. 

```
$PWD/output/
    |- ERR204987/
        |- ERR204987.juncmut.filt.bam
        |- ERR204987.juncmut.filt.bam.bai
        |- ERR204987.juncmut.txt
```

## annot stage

This step annotates gene information to the SSCV data obtained above.

Use the following command to download the gnomAD vcf files. (236GByte)

```
mkdir -p $PWD/gnomad
wget https://hgdownload.soe.ucsc.edu/gbdb/hg38/gnomAD/vcf/gnomad.genomes.r3.0.sites.vcf.gz -P $PWD/gnomad
wget https://hgdownload.soe.ucsc.edu/gbdb/hg38/gnomAD/vcf/gnomad.genomes.r3.0.sites.vcf.gz.tbi -P $PWD/gnomad
```

```
singularity exec $PWD/image/juncmut_v0.5.0.sif \
  juncmut annot \
    -input_file $PWD/output/ERR204987/ERR204987.juncmut.txt \
    -output_file $PWD/output/ERR204987/ERR204987.juncmut.annot.txt \
    -reference $PWD/reference/Homo_sapiens_assembly38.fasta \
    -gnomad $PWD/gnomad/gnomad.genomes.r3.0.sites.vcf.gz

```

After successful execution, you will be able to find the result file names as `$PWD/output/ERR204987/ERR204987.juncmut.annot.txt`.

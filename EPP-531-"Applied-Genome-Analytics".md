# Welcome to the parker_epp531aga wiki!
## [Lecture_1_Introduction to Plant Genomics.pdf]
(https://github.com/snakerat/parker_epp531aga/files/14116981/Lecture_1_Introduction.to.Plant.Genomics.pdf)

[Lecture_2_Introduction to Biological Computing.pdf](https://github.com/snakerat/parker_epp531aga/files/14116985/Lecture_2_Introduction.to.Biological.Computing.pdf)

```
print("code goes here")
```

https://docs.github.com/en/get-started/quickstart/hello-world

# Lab_1
```
##to get help with a command type "man" followed by command (e.g. "man wc")
screen -S Lab_1
mkdir Commandline_Lab
cd ./Commandline_Lab
ls
nano Text_1.txt
##ctrl x-->y
mv Text_1.txt Myfile_1.txt
##open new terminal, scp jpark107@sphinx.ag.utk.edu:/pickett_sphinx....
rm Myfile_1.txt
scp -r ./Data/ jpark107@sphinx.ag.utk.edu:/pickett_sphinx...
ls | wc -l
less mgGenes.txt
cat mgGenes.txt | grep "MG" |wc -l
head mgGenes.txt
tail mgGenes.txt
cat mgGenes.txt | grep "+" | wc -l
cat mgGenes.txt | grep "-" | wc -l
nano mgGenes.txt #edit out the extra "-"
cut -f 1-4 mgGenes.txt | grep "+" > Plus_genes.txt
cut -f 1-4 mgGenes.txt | grep "-" > Neg_genes.txt
cat Plus_genes.txt | grep "MG" | wc -l
head -n 250 mgGenes.txt | tail -n 1
#ctrl a+d
```

# Lab_2
```
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
gunzip TAIR10_chr_all.fas.gz
ls -l
less TAIR10_chr_all.fas
cat TAIR10_chr_all.fas | grep ">" |wc -l
grep ">" TAIR10_chr_all.fas
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz
gunzip Araport11_pep_20220914.gz
less Araport11_pep_20220914
spack list blast
spack load blast-plus
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gunzip zebrafish.1.protein.faa.gz
makeblastdb -in zebrafish.1.protein.faa -dbtype prot
blastp -query ../Data/mgProteome.fasta -db zebrafish.1.protein.faa -out zebravsMG.txt
tail zebravsMG.txt
spack load diamond@2.0.15
diamond makedb --in zebrafish.1.protein.faa -d zebrafish
diamond blastp -q ../Data/mgProteome.fasta -d zebrafish.dmnd -o mgProtvsZebra
```
![image](https://github.com/snakerat/parker_epp531aga/assets/146271517/39db1c31-9b4e-43f3-bf71-0098fa10170d)

# Module 2_Lab 1 Sassafras genome assembly
```
ssh jpark107@sphinx.ag.utk.edu

ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .

ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .

apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version

apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam

samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq

ls
mkdir Hi-C_fastqc
spack load fastqc
fastqc *fastq.gz -o Hi-C_fastqc


##export and view fastqc .html files
##in another window
scp jpark107@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/jesseparker/01_Data/Hi-C_fastqc/salbidum01_1334141_S3HiC_R1_fastqc.html
scp jpark107@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/jesseparker/01_Data/Hi-C_fastqc/salbidum01_1334141_S3HiC_R2_fastqc.html
```
![salbidum2](https://github.com/snakerat/parker_epp531aga/assets/146271517/f349d313-a2f7-4c51-928a-edddbcdaa62b)
![salbidum1](https://github.com/snakerat/parker_epp531aga/assets/146271517/d67c26d0-cc17-4912-bdcd-a699e7ed56e4)
```
##downsample reads to 20%
spack load seqtk
seqtk sample -s100 sassafras_samtools_HiFI_reads.fq 1058313 > sassafras_downsample20x_hifi.fq

ls
nano hifiasm.sh
##paste the following into the nano
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq
##
bash hifiasm.sh
```
![screenshotbashhifi](https://github.com/snakerat/parker_epp531aga/assets/146271517/33da25fe-6aab-4ebe-b86a-083e00607f75)

# Module 2_Lab 2 Hifiasm Assembly / Troubleshooting Assignment
```
#convert hifiasm output to fasta
#closest Sassafras albidum with mitochondrial genome
```
```
bashhifiasm.sh
awk '/^S/{print ">"$2;print $3}' 103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap1.p_ctg.gfa  > 103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap1.p_ctg.fasta
awk '/^S/{print ">"$2;print $3}' 103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap2.p_ctg.gfa  > 103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap2.p_ctg.fasta
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap1.p_ctg.fasta > 103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap1.p_ctg.stats.txt
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap2.p_ctg.fasta > 103x_Sassafras_V1.0_with_Hi-C_0.4_jp.hic.hap2.p_ctg.stats.txt

/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 2 \
-s (0.40 - 0.55) \
--hg-size (1600 - 1700m) \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq \
>& hifiasm_output.txt

##screenshot of stats on 103x hap1 and hap2, 1700m/ 0.5 
```
![screenshot_fasta](https://github.com/snakerat/parker_epp531aga/assets/146271517/c92b7d5d-d583-46d4-804b-2fd88f369b32)
![scfeenshot](https://github.com/snakerat/parker_epp531aga/assets/146271517/e14cd606-61c9-43f1-8804-72c40553a8f3)

# BUSCO Genome Assessment
```
mkdir Busco
cd Busco
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_resultscd

mkdir MT_CP_removal
cd MT_CP_removal
ln -s /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/C_camphora_mito.fasta
ln -s /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/S_albidum_plastome.fasta

spack load minimap2
minimap2 -t 5 -x asm5 S_albidum_plastome.fasta Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta > Sassafras_cp_alignment.paf

cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
spack load /zgeto5t
python3 find_scaffolds_by_paf_coverage.py Sassafras_cp_alignment.paf > Alignment_list.txt
spack load /lot4f7q
python remove_contigs_by_name.py Alignment_list.txt Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta

mv Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta  assembly-CP_filtered.fasta
minimap2 -t 5 -x asm20 C_camphora_mito.fasta  assembly-CP_filtered.fasta > Alignment.paf
python3 find_scaffolds_by_paf_coverage.py Alignment.paf > Alignment_list_mito.txt
python remove_contigs_by_name.py Alignment_list_mito.txt assembly-CP_filtered.fasta

singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i assembly-CP_filtered.fasta.filtered -m genome -l embryophyta -c 5 -o busco_results_filtered
```
![epp531_busco](https://github.com/snakerat/parker_epp531aga/assets/146271517/efd32a9c-dd19-410b-baac-e7014c394247)

# Juicer
```
#create folder structure
mkdir Juicer
cd Juicer/

#Hap 1
mkdir hap1
cd hap1/

mkdir references
cd references/
#link in filtered fasta (removed chloroplast and mitochondria DNA)
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/MT_CP_removal/assembly-CP_filtered.fasta.filtered
spack load /be6uuqp
#index genome
bwa index assembly-CP_filtered.fasta.filtered

mkdir restriction_
sites
cd restriction_sites/
python /pickett_shared/software/juicer-1.6/misc/generate_site_positions.py DpnII sassafrass_hap1.p_ctg ../references/assembly-CP_filtered.fasta.filtered
#output is named "sassafrass_hap1.p_ctg_" + restriction enzyme
awk 'BEGIN{OFS="\t"}{print $1, $NF}' sassafrass_hap1.p_ctg_DpnII.txt > sassafrass_hap1.p_ctg_DpnII.chrom.sizes
cd ..

mkdir fastq
cd fastq
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/salbidum01_1334141_S3HiC_R2.fastq.gz .
cd ..

bash /pickett_shared/software/juicer-1.6/CPU/juicer.sh \
        -g sassafrass_hap1.p_ctg \
        -D /pickett_shared/software/juicer-1.6/CPU/ \
        -t 10 \
        -d /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/Juicer/ \
        -z ./references/assembly-CP_filtered.fasta.filtered \
        -p ./restriction_sites/sassafrass_hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/sassafrass_hap1.p_ctg_DpnII.txt
```
# 3D- DNA
```
mkdir 3D-DNA
cd 3D-DNA

ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/Juicer/aligned/merged_nodups.txt .
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/MT_CP_removal/assembly-CP_filtered.fasta.filtered .

spack load /acgsl7y
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh assembly-CP_filtered.fasta.filtered merged_nodups.txt

bash /pickett_shared/software/3d-dna-201008/finalize/finalize-output-w-stats.sh \
        -c 12 \ #no. of chromosomes
        -s 15000 \ #tiny_thresholds
        -l Your_Assembly \
        assembly-CP_filtered.fasta.filtered.final.cprops \
        assembly-CP_filtered.fasta.filtered.final.asm \
        assembly-CP_filtered.fasta.filtered.final.fasta \
        final \
        >& assembly-CP_filtered.fasta.filtered.3d_dna_final.out
```
# Juicebox
![epp531_juiceboxassembly](https://github.com/snakerat/parker_epp531aga/assets/146271517/a27d4561-1e37-494b-b291-bbee904a864d)
```
#Busco again
mkdir Busco
cd Busco
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/3D-DNA/3D-DNA/assembly-CP_filtered.fasta.filtered.final.fasta 

singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i assembly-CP_filtered.fasta.filtered.final.fasta -m genome -l embryophyta -c 5 -o busco_results2

ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/3D-DNA/3D-DNA/assembly-CP_filtered.fasta.filtered.final.assembly 
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/3D-DNA/3D-DNA/assembly-CP_filtered.fasta.filtered.final.hic
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/3D-DNA/3D-DNA/assembly-CP_filtered.fasta.filtered.final.fasta 
```
# Syri
![ChBrave_chr9-vs-K2_chr9](https://github.com/snakerat/parker_epp531aga/assets/146271517/f748e1de-8078-49a4-bad4-1be6427f41b0)
![epp531_syri1](https://github.com/snakerat/parker_epp531aga/assets/146271517/f7b18d25-b44b-4a1f-9c1d-6d4d315ab0c3)

```
mkdir Syri
cd Syri
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/*.fa .spack load minimap2
minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam
spack load /r67sol
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
## Delete the SAM file to save space
rm hap1-vs-hap2.sam
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
#Install plotsr with conda
conda create -n plotsr
conda activate plotsr
conda install bioconda::plotsr
#Run Plotsr
plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
conda deactivate
```
# Annotation
```
#annotation of red bud genome using RepeatModeler and RepeatMasker
#soft link fasta for redbud
#make new directory for repeat modeler
mkdir repeatmodeler
cd repeatmodeler
mkdir RepeatMasker
cd RepeatMasker
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
#load the right perl
spack load /ajwoixl
#build database

/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
#repeat modeler... "pa -3" = 12 cores(pa x4)
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
#merge all files
cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/repeatmodeler/RepeatMasker > Redbud_totalRepeatLib.fa
#count 
cat Redbud_totalRepeatLib.fa | grep ">" | wc -l
#Mask our genome
/pickett_shared/software/RepeatMasker/RepeatMasker \
-lib Redbud_totalRepeatLib.fa \
-e rmblast \
-pa 3 \
-nolow \
-xsmall \
-gff \
Redbud_Genome_Hap2.fasta \
>& Redbud_1.0.0_RMasker.out

#download NCBI data
/pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/repeatmodeler/RepeatMasker/Redbud_Genome_Hap2.fasta.masked
spack load sratoolkit

for i in $(cat list.txt);
do
    prefetch $i && fasterq-dump $i
done

cat ERR706845_1.fastq ERR706845_2.fastq > ERR706845_merge.fastq
cat SRR1909126.fastq SRR1909127.fastq SRR957672.fastq > gigantea.fastq
gzip gigantea.fastq > single_end_merged.gz

#star
spack load star

STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeFastaFiles Redbud_Genome_Hap2.fasta.masked \
        --runThreadN 3

STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeSAindexNbases 13 \
        --genomeFastaFiles Redbud_Genome_Hap2.fasta.masked \
        --runThreadN 3

STAR \
        --genomeDir Hap1 \
        --readFilesIn single_end_merged.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_ \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \
>& star_hap1.out
```
# Braker
#using Lav's linked data
![epp531_braker](https://github.com/snakerat/parker_epp531aga/assets/146271517/dda9cdf5-ec8c-4dd5-b472-f4ef0f2d6065)
![epp531_braker2](https://github.com/snakerat/parker_epp531aga/assets/146271517/00d9148d-24c0-4f09-a45b-2acdef8e4962)

```
#after linking above files and creating directory, run the following using the masked fasta and the bam file:
singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Genome_Hap2.fasta.masked \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap1 \
--threads 5 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```
homework: check braker.log files to see if there is any error. use braker.aa in output folder to run busco. this is the amino acid file
this will be in the braker_hap1 folder. lab 4? was where we ran busco before, but need to change code to account for amino acid sequences rather than nucleotides
```
/home/jpark107/miniconda3/envs/busco/bin/busco --mode proteins -i braker.aa -o braker_aa_busco -
l embryophyta -c 4



```
![epp531_busco2](https://github.com/snakerat/parker_epp531aga/assets/146271517/52d67f66-52c5-48cb-9a2b-3e4155b7fa39)
```
#entap
mv braker.aa Ccanadensis_protein_hap1.fasta #rename braker output
mkdir entap
cd entap
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/Braker/braker_hap1/Ccanadensis_protein_hap1.fasta #softlink .aa file
#load dependencies
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder
#run entap
/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
--runP \
-i Ccanadensis_protein_hap1.fasta \
--ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
-d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
-t 5
```
```
#how to kill screens:
all screens: pkill screen
```
# annotation, final project
```
find RNA seq data for sassafras or related organisms
write something about sassafras importance, phylogeny?

rna-seq data accession numbers
sassafras albidum:

SRR8298324
ERR2040130

sassafras tzumu:
SRR8298322
SRR10063932
SRR10063934
SRR10063935
SRR10063936
SRR10063937
SRR10063938
SRR10064012
SRR10064013 

for i in $(cat accessions_list.txt);
do
    prefetch $i && fasterq-dump $i
donecat 


cat  ERR2040130_1.fastq ERR2040130_2.fastq > ERR2040130_merge.fastq

cat ERR2040130_1.fastq  SRR8298324_1.fastq > Sassafrasalbidum_rnaseq_1.fastq
cat ERR2040130_2.fastq  SRR8298324_2.fastq > Sassafrasalbidum_rnaseq_2.fastq
gzip Sassafrasalbidum_rnaseq_1.fastq > Sassafrasalbidum_rnaseq_1.fastq.gz
gzip Sassafrasalbidum_rnaseq_2.fastq > Sassafrasalbidum_rnaseq_2.fastq.gz

/pickett_sphinx/projects/EPP531_AGA/jesseparker/final_project/Sassafrasalbidum_rnaseq_1.fastq.gz
/pickett_sphinx/projects/EPP531_AGA/jesseparker/final_project/Sassafrasalbidum_rnaseq_2.fastq.gz

singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i /pickett_sphinx/projects/EPP531_AGA/jesseparker/Final_Data/Sassafras_genome.fasta -m genome -l embryophyta -c 2 -o busco_results
```
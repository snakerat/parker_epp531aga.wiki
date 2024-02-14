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
cut -f 1-4 mgGenes.txt | grep "-" > Plus_genes.txt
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


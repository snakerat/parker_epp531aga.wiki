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
spack load diamond@2.0.15
diamond makedb --in zebrafish.1.protein.faa -d zebrafish
diamond blastp -q ../Data/mgProteome.fasta -d zebrafish.dmnd -o mgProtvsZebra
```
![image](https://github.com/snakerat/parker_epp531aga/assets/146271517/6025b9ce-b43f-4c8c-ac2f-c700709f3767)


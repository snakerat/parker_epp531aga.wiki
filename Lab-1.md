[jpark107@sphinx ~]$ cd /pickett_sphinx/projects/EPP531_AGA/jesseparker/
[jpark107@sphinx jesseparker]$ ls
Commandline_Lab  countingfasta.sh  Data  Exercise_1  Myfile_1.txt
[jpark107@sphinx jesseparker]$ Myfile_1.txt
-bash: Myfile_1.txt: command not found
[jpark107@sphinx jesseparker]$ cat Myfile_1.txt
Welcome to Applied Genome Analytics
[jpark107@sphinx jesseparker]$ ./Commandline_Lab/
-bash: ./Commandline_Lab/: Is a directory
[jpark107@sphinx jesseparker]$ ls
Commandline_Lab  countingfasta.sh  Data  Exercise_1  Myfile_1.txt
[jpark107@sphinx jesseparker]$ ls ./Commandline_Lab/
Text_1.txt
[jpark107@sphinx jesseparker]$ ls
Commandline_Lab  countingfasta.sh  Data  Exercise_1  Myfile_1.txt
[jpark107@sphinx jesseparker]$ ls
Commandline_Lab  countingfasta.sh  Data  Exercise_1  Myfile_1.txt
[jpark107@sphinx jesseparker]$ pwd
/pickett_sphinx/projects/EPP531_AGA/jesseparker
[jpark107@sphinx jesseparker]$ ls
Commandline_Lab  countingfasta.sh  Data  Exercise_1  Myfile_1.txt
[jpark107@sphinx jesseparker]$ cd ./Data
[jpark107@sphinx Data]$ ls
mgGenes.txt  mgGenome.fasta  mgProteome.fasta
[jpark107@sphinx Data]$ ls | wc -l
3
[jpark107@sphinx Data]$ less mgGenes.txt
[jpark107@sphinx Data]$ cat mgGenes.txt | grep "MG" | wc -l
525
[jpark107@sphinx Data]$ head mgGenes.txt
MG_001  686     1828    +       dnaN
MG_002  1828    2760    +
MG_003  2845    4797    +       gyrB
MG_004  4812    7322    +       gyrA
MG_005  7294    8547    +       serS
MG_006  8551    9183    +       tmk
MG_007  9156    9920    +
MG_008  9923    11251   +
MG_009  11251   12039   +
MG_010  12068   12724   +
[jpark107@sphinx Data]$ tail mgGenes.txt
MG_462  566186  567640  -       gltX
MG_463  567627  568406  -
MG_464  568399  569556  -
MG_465  569528  569914  -       rnpA
MG_466  569883  570029  -       rpL34
MG_467  570055  570990  -
MG_468  570994  576345  -
MG_526  576351  577205  -
MG_469  577268  578581  -
MG_470  579224  580033  -
[jpark107@sphinx Data]$ cat mgGenes.txt | grep "+" | wc -l
299
[jpark107@sphinx Data]$ cat ^C
[jpark107@sphinx Data]$ cat mgGenes.txt | grep "-" | wc -l
227
[jpark107@sphinx Data]$ nano mgGenes.txt
[jpark107@sphinx Data]$ nano mgGenes.txt
[jpark107@sphinx Data]$ cat mgGenes.txt | grep "-" | wc -l
227
[jpark107@sphinx Data]$ nano mgGenes.txt
[jpark107@sphinx Data]$ cat mgGenes.txt | grep "-" | wc -l
226
[jpark107@sphinx Data]$ less mgGenes.txt
[jpark107@sphinx Data]$ cut -f 1-4 mgGenes.txt

[jpark107@sphinx Data]$ cut -f 1-4 mgGenes.txt | grep "+" > Plus_genes.txt
[jpark107@sphinx Data]$ cut -f 1-4 mgGenes.txt | grep "-" > Negative_genes.txt
[jpark107@sphinx Data]$ less Negative_genes.txt
[jpark107@sphinx Data]$ cat Negative_genes.txt | grep "MG" | wc -l
226
[jpark107@sphinx Data]$ cat Plus_genes.txt | grep "MG" | wc -l
299
[jpark107@sphinx Data]$ head -n 250 mgGenes.txt | tail -n 1
MG_228  274653  275135  +       dhfR
[jpark107@sphinx Data]$
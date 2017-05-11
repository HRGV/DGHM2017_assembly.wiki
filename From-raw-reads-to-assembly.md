#Lets assemble!

##QUICK START
To get started with you workflow please download the little shell script DGHM2017_raw_reads_to_assembly_QC.sh

The easiest way to do this is to clone this github repository

    git clone https://github.com/HRGV/DGHM2017_assembly.git

please then move to the directory created 

    cd DGHM2017_assembly

if you list the contents of the directory with 'ls' you should see the DGHM2017_raw_reads_to_assembly_QC.sh

to run the script simply type

    sh DGHM2017_raw_reads_to_assembly_QC.sh

#STEP by STEP

##edit the script - it is a text file!

there are various text editing programs available, the most common one is nano. You can open the file in nano to test the different options of your workflow. <http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/> is a neat guide how to get work done in nano

    nano DGHM2017_raw_reads_to_assembly_QC.sh

##run the script
to run a bash script you use the scripting host sh

    sh DGHM2017_raw_reads_to_assembly_QC.sh

if you want to know how long it ran, you can use the time command

    time sh DGHM2017_raw_reads_to_assembly_QC.sh

##commenting
Comments are a very poweful tool to keep track of what you did with your script. Comments can be inserted after a \# character. You can also use the \# to 'comment out' commands you do not want to run e.g. in a test run.

    # this is a comment
    # echo 'Hello world' is not executed
    echo 'Hello Braunschweig' #will be executed and will print Hello Braunschweig to your console

## download the raw data

    for n in 1 2; do wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/DRR076/DRR076717/DRR076717_${n}.fastq.gz; done

This dataset is from a recently published paper on the diversity of Rickettsia japonica accross Japan - <https://academic.oup.com/gbe/article/9/1/124/2830940/Extremely-Low-Genomic-Diversity-of-Rickettsia>

## read trimming

You can trim adapters using bbduk <http://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/>.

To be able to trim we need a reference file for the adapters - the adapters.fa file. You can find the file in the folder /opt/bbmap/resources/ 
In the adapter trimming run we can also get the quality trimming done, here to a minimal phred quality of 2 and also to a minimal length of 50

**You can use only a subset of the reads for any quick test runs. You do this by using the reads= switch with the a reasonable read limit e.g. 100000**

    bbduk.sh ref=/opt/bbmap/resources/adapters.fa interleaved=t ktrim=r trimq=2 qtrim=rl minlength=50 mink=11 hdist=1 in=DRR076717_1.fastq.gz in2=DRR076717_2.fastq.gz out=DRR076717_all_fr_ktrimr_q2.fq.gz overwrite=t reads=10000

ref= defines the adapter reference file  
interleaved=t tells bbXXX tools that the read files are processed as paired end files that are in interleaved format.  
ktrim=r sets the adapter trimming to the right end
trimq=2 sets a minimal quality of 2 for the quality based trimming
qtrim=rl sets the quality trimming to be performed from both sides of the read
minlength=50  set the minimal length of reads to keep to 50bp  
hdist=1 sets the hamming distance to 1
in= and in2= define the read files for read1 and read2  
out= sets the output file for the trimmed reads, we use one output, this will be in interleaved format  
overwrite=t allows bbXXX tools to overwrite files when already present _USE WITH CAUTION_
reads= sets the number of reads to be processed. This is for read pairs, so setting it to 10000 will make it process 10000 reads from read1 and from read2.  

## filter low kmer-count reads

This is **OPTIONAL** but very helpful as it greatly speeds up all steps at no cost of assembly quality if employed properly

This module is run before the assembly to filter reads we do not want to assemble - e.g. a host contamination in lineages grown on eukaryotic cells.

First we could generate a kmer spectrum, this can be done with bbnorm with the hist switch. You could now plot the kmer histogram file on a log/log plot and analyze it, e.g. using R or Calc or Excel. There is also a very handy peaks analysis performed by bbduk with the peaks=.

The peaks file looks like this:

>
#k	31  
#unique_kmers	70860760  
#main_peak	9  
#genome_size	1837296  
#haploid_genome_size	1837296  
#fold_coverage	9  
#haploid_fold_coverage	9  
#ploidy	1  
#percent_repeat	17.983  
#start	center	stop	max	volume  
5	9	23	173970	1506900	  
...  

We have low coverage reads at hands and the genome we are assembling is at a coverave of 9, with its kmer spectral peak reaching down to 5. It is therefore safe to remove all reads that are much lower than this as they will not come from our target genome. We define a _good_ read set by keeping every read at and above coverage 3 with 'highbindepth=3' and 'outhigh=DRR076717_kmerfilt3_fr.fq.gz'.

    bbnorm.sh in=DRR076717_all_fr_ktrimr_q2.fq.gz interleaved=t hist=DRR076717_hist.txt peaks=DRR076717_peaks.txt -Xmx10g lowbindepth=1 highbindepth=3 outhigh=DRR076717_kmerfilt3_fr.fq.gz passes=1

## assemble the reads

We assemble using SPAdes <http://cab.spbu.ru/software/spades/>, a multi-kmer de Bruijn graph assembler with flexible support for illumina data. SPAdes can occupy the whole server, so we take only 6 processors and 14 GB of RAM at max. The maximum kmer to assemble with depends on the read length of your library, 77 or at max 99 would be a good choice for the 150bp libraries we have at hands.

It comes in handy to define the output folder that is defined with -o with a variable that you can later reuse.

    spades.py --12 DRR076717_kmerfilt3_fr.fq.gz -t 6 -m 14 -o DRR076717_kmerfilt3_SP310_default 

-k defines the kmers to use, you have to provide a list separated with commas, we use the default which is 21,33,55,77  
-o sets the output directory
--12 sets the paired end read input that comes as a interleaved file  
-t sets the threads, we use 6  
-m sets the Gigabytes of RAM to use, 14 is a safe setting for our small servers

The output of SPAdes in inside your output folder
   ./DRR076717_kmerfilt3_SP310_default/

The most important files you generated are

scaffolds.fasta - the scaffolded contigs
assembly_graph.fastg - the assembly information you can visualize using Bandage <https://rrwick.github.io/Bandage/>
spades.log - the log of the spades assembly, this e.g. provides information in the insert size distribution, check for errors!

## visualize the assembly
One way to visualize assemblies are GC vs. Coverage plots. To generate the data needed for those you can map your reads using bbmap to the scaffolds.fasta file and ask for a covstats file.

bbmap.sh ref=./DRR076717_kmerfilt3_SP310_default/scaffolds.fasta in=DRR076717_1.fastq.gz in2=DRR076717_2.fastq.gz fast=t covstats=DRR076717_to_DRR076717_kmerfilt3_SP310_default.txt threads=6

you can then upload the covstats file DRR076717_to_DRR076717_kmerfilt3_SP310_default.txt file to <https://kbseah.github.io/gbtlite/>

## quality check the assembly
You can generate a quality report for one or several assemblies with quast at <http://quast.sourceforge.net/quast>. We also have quast installed and it is run with

    quast.py ./DRR076717_kmerfilt3_SP310_default/scaffolds.fasta -f

The -f switch calls genes for you assembly - the distribution of gene counts across different gene length cutoffs is highly informative of the quality of an assembly. 
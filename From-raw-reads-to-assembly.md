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

##STEP by STEP

##edit the script - it is a text file!

there are various text editing programs available, the most common one is nano. You can open a second console to edit in nano while testing the different versions of your script in the other console. <http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/> is a neat guide how to get work done in nano

    nano MYSCRIPT.sh

##run the script
to run a bash script you use the scripting host sh

    sh MYSCRIPT.sh

##comments

comments can be inserted with the \# character. You can also use the \# to 'comment out' commands you do not want to run e.g. in a test run.

    # this is a comment
    # echo 'Hello world' is not executed

## lets be lazy and define some variables
Variables are very handy as they save you typing work and also easily add consistency. You can later on also use variables to make scripts more flexible.

Useful examples for your script could be

    lib=1385_A
    readlimit=10000

If you then want to access your variable you call them with a $ sign in front.

    $lib 
    bbmap reads=$readlimit

If you want to append something to your variable then put the variable in curly brackets ${VARIABLE} to make sure linux knows which variable you are talking about. 

    ${lib}_trimmed_reads.fastq.gz

This is called variable expansion and much more powerful - read on e.g. at <https://en.wikibooks.org/wiki/Bourne_Shell_Scripting/Variable_Expansion>

## trim the reads
You trim adapters from the left then from the right, in two separate runs, using bbduk <http://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/>.

To be able to trim we need a reference file for the adapters - the adapters.fa file. You can find the file in your Marmics lecture folder. For convenience, you can create a softlink in you local folder that points to that file.

    ln -s /bioninf/transfer/Marmics_SPMG2017/data/lecture_5_assembly/adapters.fa . 

**We only use a subset of the reads for the test runs. we do this by using the reads switch with the $readlimit**

    bbduk.sh ref=adapters.fa interleaved=t ktrim=l mink=11 hdist=1 in=./${lib}_all_R1.fq.gz in2=./${lib}_all_R2.fq.gz out=${lib}_all_fr_ktriml.fq.gz overwrite=t reads=$readlimit

ref= defines the adapter reference file  
interleaved=t tells bbXXX tools that the read files are processed as paired end files that are in interleaved format.  
ktrim=l sets the trimming to the left side of the read  
mink=11 sets the minimal size of kmers to search with at the edge of reads  
in= and in2= define the read files for read1 and read2  
out= sets the output file for the trimmed reads, we use one output, this will be in interleaved format  
overwrite=t allows bbXXX tools to overwrite files when already present _USE WITH CAUTION_
reads= sets the number of reads to be processed. This is for read pairs, so setting it to 10000 will make it process 10000 reads from read1 and from read2.  

In the second adapter trimming run we can also get the quality trimming done, here to a minimal phred quality of 2 and we also set a minimal length of 50

    bbduk.sh ref=/opt/extern/bremen/symbiosis/tools_HGV/adapters.fa interleaved=t ktrim=r trimq=2 qtrim=rl minlength=50 mink=11 hdist=1 in=${lib}_all_fr_ktriml.fq.gz out=${lib}_all_fr_ktrimlr_q2.fq.gz overwrite=t

ktrim=r sets the adapter trimming to the right end
trimq=2 sets a minimal quality of 2 for the quality based trimming
qtrim=rl sets the quality trimming to be performed from both sides of the read
minlength=50  set the minimal length of reads to keep to 50bp  
hdist=1 sets the hamming distance to 1



## assemble the reads

We assemble using SPAdes <http://cab.spbu.ru/software/spades/>, a multi-kmer de Bruijn graph assembler with flexible support for illumina data. SPAdes can occupy the whole server, so we take only 10 processors and 256 GB of RAM at max. The maximum kmer to assemble with depends on the read length of your library, 99 would be a good choice for the 150bp libraries, 127 for the 250 bp libraries.

It comes in handy to define the output folder that is defined with -o with a variable that you can later reuse.

    as=${lib}_SP310 #rename for your assembly name of choice
    spades.py -k 21,33,55,77 -o $as --12 ./${lib}_all_fr_ktrimlr_q2.fq.gz -t 10 -m 256 --phred-offset 33  

-k defines the kmers to use, you have to provide a list separated with commas  
-o sets the output directory
--12 sets the paired end reads that come as a interleaved file  
-t sets the threads, we use 10  
-m sets the Gigabytes of RAM to use, 256 is a safe setting for several of you sharing a single server  
--phred-offset sets the quality score encoding to the sanger typical encoding

## **OPTIONAL** kmer spectral analysis

This module is optional and could be run before the assembly to filter reads we do not want to assemble - e.g. the host.
First we need to generate a kmer spectrum, this can be done with bbnorm. 

    bbnorm.sh in=${lib}_all_R1.fq.gz in2=${lib}_all_R2.fq.gz  hist=${lib}_all_khist.txt peaks=${lib}_all_khist_peaks.txt threads=12 passes=1;

You can now plot the kmer histogram file on a log/log plot and analyze it, e.g. using R or Calc or Excel. Compare this to the peaks analysis performed by bbduk.

Then you can remove all reads with kmer counts below a cutoff defined that you can define with highbindepth.

    bbnorm.sh -Xmx64g in=../trimmed/${lib}_all_fr_ktrimlr_q2.fq.gz lowbindepth=10 highbindepth=25 outhigh=${lib}_all_fr_ktrimlr_q2_k31higher25.fq.gz passes=1 threads=24 overwrite=t;


## map the reads to the scaffolds.fasta file generated by spades to get coverage+GC stats for gbtoolsLight

read the bbmap manual and help yourself...


##QUICK START
To get started with you workflow please please create you own folder e.g. with your name in the save folder 

    mkdir ./save/Harald -p

then enter this folder

    cd ./save/Harald

Then download the little shell script DGHM2017_raw_reads_to_assembly_QC.sh

The easiest way to do this is to clone this github repository

    git clone https://github.com/HRGV/DGHM2017_assembly.git

please then move to the directory created 

    cd DGHM2017_assembly

if you list the contents of the directory with 'ls' you should see the DGHM2017_raw_reads_to_assembly_QC.sh

to run the script simply type

    sh DGHM2017_raw_reads_to_assembly_QC.sh

_AFTER THE LECTURE CONTINUE FROM HERE_

when the script is done you can copy all the results to you local computer - e.g. with scp under linux

    scp -r workshop-user@52.59.188.137:/home/workshop-user/save/Harald/ ./Harald/
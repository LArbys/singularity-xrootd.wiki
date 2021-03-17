Welcome to the singularity-xrootd wiki! This wiki will walk through each step of transferring files from Fermilab to tufts and getting them ready to use.

# Summary

These instructions have the specific case of members of the Tufts group in mind when providing example instructions. We use the meitner machine here to build the containers. A similar process will work on any local computer. For assistance on most steps, contact [katie.mason@tufts.edu]. For assistance merging large file sets, contact [Joshua.Mills@tufts.edu].

## pre-reqs

* account on the meitner machine
* account on the Tufts-grid
* a FNAL account
* sudo access to the meitner machine

## Steps

* Pre-stage the data set (FNAL)
* Make the pathlist file (FNAL)
* Setup certificates (FNAL)
* create singularity container with tools for transferring on (meitner)
* Define the setup of files to transfer and transfer them (Tufts)
* Merge the files (Tufts)
* Get the POT of transferred files (FNAL)


# Pre-stage the data set
This step is necessary only if the data set was processed more than a couple weeks before.
At this stage if there are more than 5k files, you will want to break this into seperate data sets, just make sure to transfer each data set piece to the same location on tufts.

* NOTE: Throughout this process, use the same fermi gpvm! 
* Log into the fermi gpvm 
* Create a work directory
      
      cd /uboone/app/users/your-username
      mkdir xferfiles
      cd xferfiles

* Setup uboone code (replace the second line with the newest version of uboonecode)
       
      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      setup uboonecode v08_00_00_40 -q e17:prof
      kinit <fnal-username>
      kx509
      voms-proxy-init -noregen -rfc -voms fermilab:/Fermilab/uboone/Role=Analysis

*first split the data set (optional)
*copy the split script to the working directory of your choice
   
      cp /uboone/data/users/kmason/dllee_bookkeeping_xfer_tools/split.py <workdir>

* edit the script based on size of data set, name, and the output name you want
* run it
  
      python split.py

* next pre-stage (if necessary). If you split, you will need to do this for each part. It is useful to run this command in a screen and send the output to a log as it will take a while.

      samweb prestage-dataset --defname <defname> >prestage_log.txt  


# Make the pathlist file
This step makes a list of all of the files in the data set, the transfer script on tufts will use this as an input.

* Copy the example python script to your work directory

      cp /uboone/data/users/kmason/dllee_bookkeeping_xfer_tools/compile_filelist.py .

* Edit the defname variable in the python script to the files you wish to copy. File definitions can be found here: 
 https://microboone-exp.fnal.gov/at_work/AnalysisTools/    Ask someone in the dl group if you need the username and password.

* Run the script

      python compile_filelist.py

* The output should be a directory that contains a pathlist file and json file for the dataset (this tutorial will use the pathlist)
* Copy the pathlist file to the tufts cluster 
* In a separate window, log into the tufts cluster. 
* Go to the data directory (assuming mcc9 in this example)

       cd /cluster/tufts/wongjiradlab/larbys/data/mcc9

* ls to look at the contents. If a folder already exists that matches the files you want to copy, go into that folder. Otherwise, make a new folder and go into it. (i.e. mcc9_v13_bnbnue_corsika)

* copy your pathlist files from fermilab to this location.

# Get certificates

* Log back into Fermilab, once you are ready to start transferring. This will need to be redone every day, so it will make your life easier to do this only once you are ready to transfer and the above steps are complete.

* Setup uboone code again

      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      setup uboonecode v08_00_00_40 -q e17:prof

* Run the following commands to generate certificates:
    
      setup jobsub_client
      kinit you-username
      kx509
      voms-proxy-init -noregen -rfc -voms fermilab:/fermilab/uboone/Role=Analysis

*copy this output somewhere as you will need it when setting up the container on tufts

# Creating the singularity container 

## Setup singularity on meitner and get the build instructions for the container
This example is meitner, but the same steps should work on your local computer with singularity version 2 (the version used on the tufts grid) installed.

* make a working directory to build a new container. We provide an example below, but you make whatever directory you want. (doesn't have to be in the same directory as the setup script for example.)

       mkdir containers

* go into the directory and clone the github repository that contains the build instructions for the container.

      cd containers
      git clone https://github.com/larbys/singularity-xrootd

* source the setup script
    
      cd singularity-xrootd
      source setup_singularity2.sh

## building the container

The main [readme](https://github.com/larbys/singularity-xrootd) for the repo has the general instructions. We provide instructions here as well specific to the meitner machine and for the Tufts group. 

Note, before actually building the container, we have to download some security files from Fermilab and put them in a folder in the `/tmp` directory. (We have to put the files on `/tmp` in order for the singularity build instructions to be able to find them. 

* make a personal folder on `/tmp`. (We use the value of the `USER` environment variable in the example command below.)

      mkdir /tmp/$USER

* get your login credentials from fermilab. Use your Fermilab account name, marked here as fnal-name.

      kinit fnal-name@FNAL.GOV

* we need the login credentials, because we need to transfer certificates from fermilab. We do that by 

      scp -r fnal-name@uboonegpvm04.fnal.gov:/etc/grid-security /tmp/$USER
      scp fnal-name@uboonegpvm04.fnal.gov:/etc/vomses /tmp/$USER
      scp fnal-name@uboonegpvm04.fnal.gov:/etc/krb5.conf /tmp/$USER/.

* Edit the container build file, `Singularity`, to copy the certificates from your `tmp` directory. Set the `USER` to your username (on meitner). The following line needs to be changed

      export USER=your-username

* finally, build the container. In the example below, `xfer_xrootd.img`, is used as an example, you can use whatever you like. Note that the environment variable, `SINGULARITY_BIN`, was defined by the `setup_singularity2.sh` script.

      sudo -E $SINGULARITY_BIN build xfer_xrootd.img Singularity

* copy xfer_xrootd.img to the directory on the tufts cluster you created previously once it finishes. This may take a few minutes.

# Define the setup of files to transfer and transfer them
* NOTE: fastx node is shutting down, now we need to run an interactive job

*log into tufts  - this allows you to run in a screen for long jobs 
    
      ssh your-username@login.pax.tufts.edu

* create an interactive job (IMPORTANT!)
    
      srun --pty  -p wongjiradlab --mem-per-cpu=4000 --time=24:00:00 bash

* go to the directory you copied the container to.  In that directory run this to start the container:
 
      module load singularity
      singularity shell xfer_xrootd.img
      bash

* go to the data folder

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9

* edit the setup script (example_setup_container_taritree.sh) to use your username and point to your certificates (you can find this info from the output when you created the certificates on fermilab).

* source the setup script
   
      source example_setup_container_taritree.sh

* go into the folder you made for this transfer

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9/<defname>
    
* make a directory for your files to go
     
      mkdir data

* copy the transfer script
 
     cp ../xrootd_xfer.sh
    
* Edit the file xrootd_xfer.sh (or make a new version). In the main function, edit FUSER to your tufts username, and SAMPLE_NAME to be the def name of the sample you are transferring. There are two options for transferring, xrdcp and rsync. Use the rsync line for now as xrdcp doesn't work currently in interactive jobs on the cluster. Alternatively, you can log into the xfer node and use xrdcp, you just have to change the paths of the files you are transferring from /pnfs to /pnfs/fnal.gov/usr

* NOTE: If I split the definition at the start I make multiple copies of the script in the same folder so that I can transfer them simultaneously.

* At this point you should have a data folder, the xfer script(s), and a pathlist(s) for the sample

* Run the python script to transfer files.

      source xrootd_xfer.sh

NOTE: your container is tied to the fermi certificates. You will need to log on to the gpvm everyday to renew. Also, if enough time has passed the certificates will completely expire and you will have to make a new container.

# Merge the files
The method used here depends on the file type
## dlana (or other large files) 
First: Strip the Files
The dlana files are fairly large. Presently they contain most all of the reconstruction trees all put together. However, for the final analyses typically we only need a few specific ntuple style trees, rather than upstream variables. So in order to hadd a sample into one file and keep it a workable size we usually want to strip away unnecessary root trees. We do this using the rootcp function. 

First you need to make sure your tufts environment has ROOT. On Tufts, whether you are on fastx as noted above, or an interactive job, or setting up a grid job, you can get ROOT by opening a container. 
`module load singularity` will load the singularity module. Then `singularity shell --nv /cluster/tufts/wongjiradlab/larbys/larbys-containers/singularity_ubdl_deps_py2_10022019.simg` will start the container. `bash` will then enter a bash shell. 

Now you're inside the container you can get ROOT with: `source /usr/local/root/root-6.16.00/bin/thisroot.sh` Now you're ready to run rootcp. Typically our samples are stored in `/cluster/tufts/wongjiradlab/larbys/data/mcc9/[SAMPLE]/` and the files are then stored in a `data/` folder. I create a `data_stripped/` folder to hold the stripped versions of the same files. Then I write a pair of Tufts Grid job submission scripts, one to submit, and one to describe the job. For example I use:
`/cluster/tufts/wongjiradlab/jmills09/ubdl_gen2/gridscripts/submit_rootcp_script.sh`
`/cluster/tufts/wongjiradlab/jmills09/ubdl_gen2/gridscripts/job_rootcp_script.sh`
The submit script asks for an array of jobs from 0-X where each job performs rootcp on Y files, where X*Y = #Files in SAMPLE. I've found a job can run in about 2 hours and rootcp 200 files, and usually that keeps the size of the job array to a reasonable amount of nodes. 

But for the actual meat of the code that happens in the job_rootcp_script.sh
For each file in [SAMPLE]/data/ I run:
  `rootcp ${INFULLPATHFILE}:*dlana* ${DIRECTORY}_stripped/tmp_${ARRAYID}/${JUSTNAME}_part_dlana.root`
  `rootcp ${INFULLPATHFILE}:*mpid* ${DIRECTORY}_stripped/tmp_${ARRAYID}/${JUSTNAME}_part_mpid.root`
  `rootcp ${INFULLPATHFILE}:*ssnetshowerreco* ${DIRECTORY}_stripped/tmp_${ARRAYID}/${JUSTNAME}_part_ssnetshowerreco.root`
  `rootcp ${INFULLPATHFILE}:*crtveto* ${DIRECTORY}_stripped/tmp_${ARRAYID}/${JUSTNAME}_part_crtveto.root`
Then I had the 4 output files, one for the dlana, mpid, ssnetshowerreco, crtveto trees each.
A simpler example of rootcp, which takes one tree and copies it from infile.root to outfile.root
`rootcp infile.root:TREE_TO_EXTRACT outfile.root`

After that you have a set of files in data_stripped that mirror those in data/ but only with the above 4 analysis trees.

Second Step: Hadd data_stripped/
Next we have to hadd those up with ROOT. If your sample is small enough `hadd sample.root data_stripped/merged*root` will handle this entire step. But if the sample has a lot of files I break it up with another job submission on the tufts cluster:
`/cluster/tufts/wongjiradlab/jmills09/ubdl_gen2/gridscripts/submit_haddjob.sh`
`/cluster/tufts/wongjiradlab/jmills09/ubdl_gen2/gridscripts/job_haddjobs.sh`
This is an array of 16 grid jobs that each grab a 16th of the sample in data_stripped/ and then run hadd on them. After that I hadd those 16 files into one mega file. Note there are 16 grid jobs because I leverage the name scheme of the merged_*root files. They have a hexadecimal string at the end of them, so each job in the array is responsible for hadding merged_dlana_0*root -> merged_dlana_f*root. 

Now you have a hadded sample of stripped dlana files.

## dlfilter files

This is actually a simpler process than for large files, as dlfilter files are fairly small. We have a specialized script to merge and separate dlfilter files. Each file you transfer in this set has separate directories for each of the dl filters. This script has as an output a dlana file for each of the  various dlfilters.

In order to run this, you need a container with root and python. The steps for the container are the same as for merging other file types. You also want to run this in a screen as it will take a few hours if the set is large.

* First you need to make sure your tufts environment has ROOT. On Tufts, whether you are on fastx as noted above, or an interactive job, or setting up a grid job, you can get ROOT by opening a container. 

      module load singularity
      singularity shell --nv /cluster/tufts/wongjiradlab/larbys/larbys-containers/singularity_ubdl_deps_py2_10022019.simg 
      bash
      source /usr/local/root/root-6.16.00/bin/thisroot.sh 

* First copy the script over to your directory and make an input list (temp.list)

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9/<yourdefname>
      scp ../merge_fvv.py
      ls data/*root >temp.list

* Edit the merge script to change the output name you want.

* Run the script
   
      python merge_fvv.py

# Get the POT of the transferred files (on FNAL)

We do this after transfer is complete in case of failures in transfer.

* First on tufts, make a list of all the transferred files without the full tufts path.

* Copy this over to your working directory on FNAL

* Setup FNAL

      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      setup uboonecode v08_00_00_40 -q e17:prof
      kinit <fnal-username>
      kx509
      voms-proxy-init -noregen -rfc -voms fermilab:/Fermilab/uboone/Role=Analysis

* Go to your working directory

* Copy the script over

      cp /uboone/data/users/kmason/POTcounting/get_pot_forNewFilterList.py .

* Run the script 

      python get_pot_forNewFilterList.py <list of transferred files>




       



      


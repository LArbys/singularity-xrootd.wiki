# Setup the container
* NOTE: fastx node is shutting down, now we need to run on xfer

* log into tufts  - this allows you to run in a screen for long jobs 
    
      ssh your-username@xfer.cluster.tufts.edu

* Start a screen  for your transfers. It is good practice to name your screen if you want to have a few at once. If you haven't used screen, this site is a good starting point. https://linuxize.com/post/how-to-use-linux-screen/

      screen -S <screenname>

* go to the directory you copied the container to (/cluster/tufts/wongjiradlab/larbys/data/mcc9/<samplename>).  In that directory run this to start the container:
 
      module load singularity
      singularity shell xfer_xrootd.img
      bash

* go to the general data folder to get the example scripts

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9

* edit the setup script (example_setup_container_taritree.sh) to use your username and point to your certificates (you can find this info from the output when you created the certificates on fermilab).

* source the setup script
   
      source example_setup_container_taritree.sh

* go into the folder you made for this transfer

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9/<defname>

We now split into one of two paths depending on the file type you are transferring. Our most recent files are one of two types, dlfilter and dlana files. If you are working with an older data set, you likely want to follow the dlana file steps. The main difference between the two sets for our purposes is the size. Dlfilter files only contain one tree (FinalVertexVariables) and only events that pass one of our filters. They are therefore relatively small. However, dlana files and most older files contain many more trees and each file is much larger. For most sets you won't need all of the trees, only a select few for the analysis. For dlfilter we will transfer the files as they are, then merge the output later. For dlana, unless you have determined with the rest of the group that whole file is needed, we transfer the file. Then strip out only necessary trees and delete the un-stripped version of the file. This saves a lot of space on the cluster.

# Transferring dlfilter files.
    
* make a directory for your files to go
     
      mkdir data

* copy the transfer script
 
      cp ../xrootd_script_dlfilter.sh .
    
* Edit the file xrootd_script_dlfilter.sh (or make a new version). In the main function, edit FUSER to your tufts username, and SAMPLE_NAME to be the def name of the sample you are transferring. There are two options for transferring, xrdcp and rsync. Use xrdcp for now. Also change the for loop to reflect the number of files in your pathlist

* If using xrdcp option, you  have to change the start of the paths of the files you are transferring from /pnfs to /pnfs/fnal.gov/usr  I use atom and just find and replace the paths.

* NOTE: If I split the definition at the start I make multiple copies of the script in the same folder so that I can transfer them simultaneously.

* At this point you should have a data folder, the xfer script(s), and a pathlist(s) for the sample

* Run the python script to transfer files.

      source xrootd_script_dlfilter.sh

NOTE: your container is tied to the fermi certificates. You will need to log on to the gpvm everyday to renew. Also, if enough time has passed the certificates will completely expire and you will have to make a new container.

# Transferring dlana files.

The first part of the process is the same as for dlfilter. The transfer script here contains an extra step of stripping out only specified trees/dirs in the root files and deletes the original file.
    
* make a directory for your files to go
     
      mkdir data_stripped

* copy the transfer script
 
      cp ../xrootd_script_dlana.sh .
    
* Edit the file xrootd_script_dlana.sh (or make a new version). In the main function, edit FUSER to your tufts username, and SAMPLE_NAME to be the def name of the sample you are transferring. This scripts assumes you split your def into multiple parts, edit this out if necessary. There are two options for transferring, xrdcp and rsync. Use xrdcp for now. Also change the for loop to reflect the number of files in your pathlist.

* We use rootcp to make small files containing an individual object we want to keep, then hadd to combine the single trees in one file. In the example script we keep the dlana dir (contains finalvertexvariables) and the pot summary tree. You can add or remove trees as necessary using the same format. EX:

      rootcp ${SAMPLE_DIR}/data_stripped/tmp${PART}_${LINENUM}/${FILENAME}:*dlana* ${SAMPLE_DIR}/data_stripped/tmp${PART}_${LINENUM}/${CORENAME}_part_dlana.root
      rootcp ${SAMPLE_DIR}/data_stripped/tmp${PART}_${LINENUM}/${FILENAME}:*potsummary* ${SAMPLE_DIR}/data_stripped/tmp${PART}_${LINENUM}/${CORENAME}_part_pot.root
      hadd ${SAMPLE_DIR}/data_stripped/${CORENAME}_stripped.root ${SAMPLE_DIR}/data_stripped/tmp${PART}_${LINENUM}/${CORENAME}_part*root


* If using xrdcp option, you  have to change the start of the paths of the files you are transferring from /pnfs to /pnfs/fnal.gov/usr  I use atom and just find and replace the paths.

* NOTE: If I split the definition at the start I make multiple copies of the script in the same folder so that I can transfer them simultaneously.

* At this point you should have a data_stripped folder, the xfer script(s), and a pathlist(s) for the sample

* Run the python script to transfer files.

      source xrootd_script_dlana.sh

NOTE: your container is tied to the fermi certificates. You will need to log on to the gpvm everyday to renew. Also, if enough time has passed the certificates will completely expire and you will have to make a new container.

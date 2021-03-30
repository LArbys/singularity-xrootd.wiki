# Get the POT of the transferred files

There are two valid methods here depending on what file type you have. 

# DlFilter method

This method relies on finding the parent file info of the transferred files. We do this after transfer is complete in case of failures in transfer.

* First on tufts, make a list of all the successfully transferred files without the full tufts path.

* Copy this over to your working directory on FNAL

* Setup FNAL

      source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
      setup uboonecode v08_00_00_40 -q e17:prof
      kinit <fnal-username>
      kx509
      voms-proxy-init -noregen -rfc -voms fermilab:/Fermilab/uboone/Role=Analysis

* Go to your working directory

* Copy the calculating script over

      cp /uboone/data/users/kmason/POTcounting/get_pot_forNewFilterList.py .

* Run the script 

      python get_pot_forNewFilterList.py <list of transferred files>

* The script may take ~1hr to run for larger sets. It prints out the POT when finished. Look out for duplicate file warnings here!

# DLAna files (using POT summary tree)

Since we have to strip down larger files, the samweb parent information on fnal is not retained. Therefore we rely on the potsummary tree in the files. It is important to keep this tree when stripping down the file. 

* First go into a container containing py3 and root. This is one example:

      cd /cluster/tufts/wongjiradlab/kmason03/ubdl
      source scripts/tufts_start_container_py3.sh
      bash
      source setenv_py3.sh
      source configure.sh

* Now go into your transfer directory and copy in the POT script

      cd /cluster/tufts/wongjiradlab/larbys/data/mcc9/<samplename>
      scp ../sum_pot.py

* Going into a text editor you'll see that the input is a txt list of all the files you transferred. This script will work either over each individual file or on your fina merged file. So in your directory make whichever list you want

      ls data_stripped/*.root >temp.list
      or
      ls <mergedfile> >temp.list

* Then just run the script. It will print out the POT value

      python sum_pot.py
      s

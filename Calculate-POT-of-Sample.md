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

WIKI IN PROGRESS HERE - NEED TO ADD A TEMPLATE SCRIPT + EXPLANATION 

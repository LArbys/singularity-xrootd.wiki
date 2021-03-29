## Make the pathlist file(s)
This step makes a list of all of the files in the data set, the transfer script on tufts will use this as an input.

* Copy the example python script to your work directory

      cp /uboone/data/users/kmason/dllee_bookkeeping_xfer_tools/compile_filelist.py .

* Edit the defname variable in the python script to the files you wish to copy. File definitions can be found here: 
 https://microboone-exp.fnal.gov/at_work/AnalysisTools/    Ask someone in the dl group if you need the username and password.

* Run the script

      python compile_filelist.py

* The output should be a directory that contains a pathlist file and json file for the dataset (this tutorial will use the pathlist)
* Note: When working with a file set that has been broken into parts, it is most efficient to make a pathlist for each part than one giant one. This allows you to transfer in chunks of 5k which makes for easier monitoring.
* Copy the pathlist file to the tufts cluster 
* In a separate window, log into the tufts cluster. 
* Go to the data directory (assuming mcc9 in this example)

       cd /cluster/tufts/wongjiradlab/larbys/data/mcc9

* ls to look at the contents. If a folder already exists that matches the files you want to copy, go into that folder. Otherwise, make a new folder and go into it. (i.e. mcc9_v13_bnbnue_corsika)

* copy your pathlist files from fermilab to this location. To do this, just use scp since they are small. You will need to kinit into fnal.
      
      export KRB5_CONFIG=/cluster/home/<tuftsuser>/krb5.conf #if this doesn't exist copy /cluster/home/kmason03/krb5.conf to your directory
      kinit <fnaluser>@FNAL.GOV

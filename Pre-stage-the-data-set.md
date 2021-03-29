## Pre-stage the data set
This step is necessary only if the data set was processed more than a couple weeks before.
The Fermilab grid stores unused files on tape after a couple of weeks. This stage retrieves them and makes them available to access.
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

* next pre-stage (if necessary). If you split, you will need to do this for each part. It is useful to run this command in a screen and send the output to a log as it will take a while. An easy way to check if the job is complete is to wc the log file in another screen. Each file takes up one line, so it is simple to track. You can also check the fermi website for your uesrname: [https://samweb.fnal.gov:8483/station_monitor/uboone/stations/uboone/projects]

      samweb prestage-dataset --defname <defname> >prestage_log.txt  


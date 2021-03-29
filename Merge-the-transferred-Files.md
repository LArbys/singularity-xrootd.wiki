# Merge the files

The method used here depends on the file type. DLfilter files are not simply merged, but are split up into different filter types at this stage.

# dlana (or other large files) 
First: Strip the Files (if you didn't do so as you transferred)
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

# dlfilter files

This is actually a simpler process than for large files, as dlfilter files are fairly small. We have a specialized script to merge and separate dlfilter files. Each file you transfer in this set has separate directories for each of the dl filters. This script has as an output a dlana file for each of the  various dlfilters.

In order to run this, you need a container with root and python. The steps for the container are the same as for merging other file types. You also want to run this in a screen as it will take a few hours if the set is large.

* First you need to make sure your tufts environment has ROOT. On Tufts, your transfer container has root, but here we use a different container that also has dl tools in case you want to analyze the output on tufts. 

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
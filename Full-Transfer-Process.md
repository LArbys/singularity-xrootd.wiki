Welcome to the singularity-xrootd wiki! This wiki will walk through each step of transferring files from Fermilab to tufts and getting them ready to use.

# Summary

These instructions have the specific case of members of the Tufts group in mind when providing example instructions. We use the meitner machine here to build the containers. A similar process will work on any local computer. For first time users setting up pre-reqs, contact [Taritree.Wongjirad@tufts.edu] for assistance setting up accounts. For assistance on most other steps, contact [katie.mason@tufts.edu]. For assistance specifically merging large file sets, contact [Joshua.Mills@tufts.edu].

## pre-reqs

* account with sudo access on the meitner machine - or other machine with singularity (v 2.7)
* account on the Tufts-grid
* a FNAL account

## Steps
Each step has been given its own page

1. [Pre-stage the data set](https://github.com/LArbys/singularity-xrootd/wiki/Pre-stage-the-data-set) (FNAL)
2. [Make the pathlist file](https://github.com/LArbys/singularity-xrootd/wiki/Make-the-pathlist-file) (FNAL)
3. [Setup certificates](https://github.com/LArbys/singularity-xrootd/wiki/Get-Certificates)  (FNAL)
4. [Create singularity container](https://github.com/LArbys/singularity-xrootd/wiki/Creating-the-Singularity-Container) (meitner)
5. [Setup on Tufts and Transfer Files](https://github.com/LArbys/singularity-xrootd/wiki/Setup-on-Tufts-and-Transfer-Files) (Tufts)
6. [Merge the files](https://github.com/LArbys/singularity-xrootd/wiki/Merge-the-transferred-Files) (Tufts)
7. [Get the POT of transferred files](https://github.com/LArbys/singularity-xrootd/wiki/Calculate-POT-of-Sample) (FNAL)
8. [Data Management](https://github.com/LArbys/singularity-xrootd/wiki/Data-Management) (Tufts)

      a. Remove or decide to preserve individual files

      b. Clean up Transfer directory

      c. Move merged files to SharePoint

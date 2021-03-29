# Data Management 

It is important to keep track of the data we currently store on Tufts for many reasons. We have a storage quota and some file types we work with are large. We also want to make sure to keep track of which files are already available on tufts and whether or not they are up to date. Generally the files you transfer over will fall into one of three categories. 

1. We only need the final merged file. All individual files can be deleted. 

      * Many specialty samples, such as detvar samples with no strange behavior, fall in this.

2. We want to keep the individual files in case of debugging.

      * Move samples to this category if you see strange features in your output files.

3. We are actively working on, or planning to work on the individual files for code development.

      * This category contains our core samples (i.e. real data, bnb_overlay samples, extbnb, etc.). 

      * These should not have to be updated often, but when they are it is important to then remove the old samples to avoid confusion.

When you first transfer, you should already have an idea if the sample will fall into 1/2 or 3. For the case of 1/2:

* When files finish transferring and you have finished merging and POT calculating, make a new folder with a very obvious name. I use:

      mkdir deleteme

* You now move everything into this folder that you don't think you need to keep (i.e copies of scripts, your transfer container, pathlists, and the whole data/data_stripped folder).

* Set an alarm/reminder for yourself to come back here in ~2 weeks. 

* In the meantime, run any checks you feel are necessary to check the samples. (A note from Katie: for my pi0 analysis, I make distributions of variables such as reco shower energy and check the shape compared with my expectations)

* After two weeks, go back to the folder. If your checks found strange behavior move the individual data files back out of the deleteme folder to keep for now. Its better to be safe than sorry here. 2 weeks is an estimate of how long checks might take, but take longer if needed. 

Once you have finished your checks and decided if your sample falls in category 1/2.

1. If you are ready to delete, for now email [tts-research@tufts.edu] to submit folder delete request. Include the full path to deleteme folder. They will take care of it for you.

2. If you are saving the individual data folders, you can still clean up the folder by removing the container files and any script copies you made. 

3. If it is one of the core data sets (type 3), you can also clean up the folder like for type 2 at this point.

# Cloud Storage

sharepoint info goes here




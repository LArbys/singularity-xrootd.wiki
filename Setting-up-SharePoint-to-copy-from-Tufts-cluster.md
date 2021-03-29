# Setting up SharePoint to copy from Tufts cluster

This page goes through the first time setup to be able to directly move the files from the tufts cluster to the Wongjiradlab SharePoint drive. You only need to go through this step once.

Note: (03/29/2021, Katie M.) I have only tested this so far with my machine, windows 64 bit. As we get other members of the group setup we will add directions here for different machines.

* First we download RClone to our local machine: from https://rclone.org/downloads/ click the download button for your machine type

* Go to the downloads folder on your local machine and unzip the downloaded folder

* Open a local terminal (for my windows machine I used powershell)

* Navigate to the downloads folder

* run:
   
      cd users/Download/rclone/
      ./rclone.exe authorize "onedrive"

* This should open a window in your browser with a really long access code. {"access_token":"..."}  Copy the whole thing and paste it somewhere, you will need this later. A text editor would be best, notepad on windows put new lines

* Login to the tufts cluster
  
      ssh <user>@login.pax.tufts.edu

* edit your bashrc

      vim ~/.bashrc 
      # added to last line: 
      alias rclone=/cluster/tufts/rt/tphimm01/rclone-v1.53.1-linux-amd64/rclone
      source ~/.bashrc

* Configure rclone (type the first command, then enter the next lines as prompted) ENTER = hit the enter button.

      rclone config
      n
      WongjiradLab-01
      23
      ENTER
      ENTER
      n
      n
      <paste your access token here>
      1
      0
      y
      y
      q

* That's it, you can now use rclone whenever you want to move files onto sharepoint
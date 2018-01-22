1. Welcome to the hello-world wiki!
* 
Here will be quick access to some spread knowledge I always look for again and again on the internet, like how to Rsync over ssh.

# rsync over SSH
* install rsync if not yet installed:

`sudo apt-get install rsync`
* Copy a **file** from local server to remote one:

`rsync -v -e ssh /home/localuser/testfile.txt remoteuser@X.X.X.X:/home/remoteuser/transfer`

* Copy a **file** from remote server into a local folder:

`rsync -v -e ssh remoteuser@X.X.X.X:/home/remoteuser/transfer/testfile.txt /home/localuser/`

Synchronize local **folder** on remote server:

`rsync -r -a -v -e ssh --delete /home/localuser/testfolder remoteuser@X.X.X.X:/home/remoteuser/testfolder`

Synchronize **folder** from the remote server on the local server:

`rsync -r -a -v -e ssh --delete remoteuser@X.X.X.X:/home/remoteuser/testfolder /home/localuser/testfolder`

Use of "/" at the end of path:
1. If "/" is placed at the end of the source folder, rsync will copy one the content of the folder.
When not using "/" at the end of source folder, rsync will copy the folder itself and the content of the folder.
2. If "/" is placed at the end of the destination folder, rsync will paste the data directly inside the folder.
When not using "/" at the end of destination folder, rsync will create a folder with that name and paste the data inside that folder.

* original source: [kyup](https://kyup.com/tutorials/copy-files-rsync-ssh/)
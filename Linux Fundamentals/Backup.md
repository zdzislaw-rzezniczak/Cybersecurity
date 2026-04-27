sudo apt install rsync -y

Rsync - Backup a local Directory to our Backup-Server  

rsync -av /path/to/mydirectory user@backup_server:/path/to/backup/directory

rsync -avz --backup --backup-dir=/path/to/backup/folder --delete /path/to/mydirectory

Rsync - Restore our Backup  

rsync -av user@remote_host:/path/to/backup/directory /path/to/mydirectory

Secure Transfer of our Backup  

rsync -avz -e ssh /path/to/mydirectory user@backup_server:/path/to/backup/directory

Auto-Synchronization  

ssh-keygen -t rsa -b 2048
ssh-copy-id user@backup_server

Now, we can create our script to automate the rsync backup.

#!/bin/bash
rsync -avz -e ssh /path/to/mydirectory user@backup_server:/path/to/backup/directory 

crontab -e
0 * * * * /path/to/RSYNC_Backup.sh

 


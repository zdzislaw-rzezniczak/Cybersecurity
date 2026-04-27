ls
ls -l display more information about files and directories
ls -la list all hidden files included
cd /dev/s we will get all entries starting with the letter "s"
cd ..
cd shm 
touch <name>
mkdir <name>
mkdir -p Storage/local/user/documents create parent directories automatically.
touch ./Storage/local/user/userinfo.txt
mv
mv info.txt information.txt rename file
tree .
nano notes.txt create and open a new file
cat notes.txt

/etc/shadow
/etc/passwd

vim text editor
which python returns the path to the file or link that should be executed
find <location> <options>
find / -type f -name *.conf -user root -size +20k -newermt 2020-03-03 -exec ls -al {} \; 2>/dev/null

sudo updatedb
locate *.conf works with a local database that contains all information about existing files and folders, faster then find


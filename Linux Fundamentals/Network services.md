OpenSSH 

sudo apt install openssh-server -y
systemctl status ssh
ssh cry0l1t3@10.129.17.122
/etc/ssh/sshd_config -> configuration file

NFS Network FIle System

sudo apt install nfs-kernel-server -y
systemctl status nfs-kernel-server
/etc/exports -> configuration file

rw Gives users and systems read and write permissions to the shared directory.
ro Gives users and systems read-only access to the shared directory.
no_root_squash Prevents the root user on the client from being restricted to the rights of a normal user.
root_squash Restricts the rights of the root user on the client to the rights of a normal user.
sync Synchronizes the transfer of data to ensure that changes are only transferred after they have been saved on the file system.
async Transfers data asynchronously, which makes the transfer faster, but may cause inconsistencies in the file system if changes have not been fully committed.  

Create NFS Share  

mkdir nfs_sharing
echo '/home/cry0l1t3/nfs_sharing hostname(rw,sync,no_root_squash)' >> /etc/exports

Mount NFS Share  

mkdir ~/target_nfs
mount 10.129.12.17:/home/john/dev_scripts ~/target_nfs
tree ~/target_nfs


Web Servers
Apache, Nginx, Lighttpd, and Caddy

sudo apt install apache2 -y
/etc/apache2/apache2.conf _> configuration file


Install Python & Web Server  
sudo apt install python3 -y
python3 -m http.server
python3 -m http.server --directory /home/cry0l1t3/target_files
We can also host our Python web server on a port other than the default port: (default is TCP/8000)
python3 -m http.server 443

VPN

sudo apt install openvpn -y
/etc/openvpn/server.conf
sudo openvpn --config internal.ovpn



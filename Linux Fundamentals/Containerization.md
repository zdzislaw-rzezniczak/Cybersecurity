Docker

Installation script

--------------------------------------------------------------------------------------------
#!/bin/bash

# Preparation
sudo apt update -y
sudo apt install ca-certificates curl gnupg lsb-release -y
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt update -y
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

# Add user htb-student to the Docker group
sudo usermod -aG docker htb-student
echo '[!] You need to log out and log back in for the group changes to take effect.'

# Test Docker installation
docker run hello-world

-----------------------------------------------------------------------------------------------

Install LXC  
sudo apt install lxc -y

Creating an LXC Container  
sudo lxc-create -n linuxcontainer -t ubuntu

lxc-ls List all existing containers 
lxc-stop -n <container> Stop a running container.
lxc-start -n <container> Start a stopped container.
lxc-restart -n <container> Restart a running container.
lxc-config -n <container name> -s storage Manage container storage
lxc-config -n <container name> -s network Manage container network settings
lxc-config -n <container name> -s security Manage container security settings
lxc-attach -n <container> Connect to a container.
lxc-attach -n <container> -f /path/to/share Connect to a container and share a specific directory or file.  


sudo apt install lxc-templates  

sudo lxc-start -n linuxcontainer  
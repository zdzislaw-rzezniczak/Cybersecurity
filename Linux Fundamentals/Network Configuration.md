ifconfig
ip addr

Activate Network Interface  
sudo ifconfig eth0 up
sudo ip link set eth0 up

Assign IP Address to an Interface  
sudo ifconfig eth0 192.168.1.2

Assign a Netmask to an Interface  
sudo ifconfig eth0 netmask 255.255.255.0

Assign the Route to an Interface 
sudo route add default gw 192.168.1.1 eth0

Editing DNS Settings  
sudo vim /etc/resolv.conf

Editing Interfaces  
sudo vim /etc/network/interfaces

Restart Networking Service  
sudo systemctl restart networking

ping 8.8.8.8
traceroute www.inlanefreight.com
netstat -a


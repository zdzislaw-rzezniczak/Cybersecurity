sudo iptables -A INPUT -p tcp -m tcp --dport 80 -j ACCEPT

Block traffic from a specific IP address.
sudo iptables -A INPUT -s 192.168.1.100 -j DROP

Allow traffic from a specific IP address.
sudo iptables -I INPUT -s 192.168.1.100 -j ACCEPT

Block traffic based on protocol.
sudo iptables -A INPUT -p HTTP -j DROP

List all existing rules.
sudo iptables -S


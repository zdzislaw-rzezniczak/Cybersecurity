## Tcpdump Packet Filtering

#### Helpful TCPDump Filters

| **Filter** | **Result** |
| --- | --- |
| host | `host` will filter visible traffic to show anything involving the designated host. Bi-directional |
| src / dest | `src` and `dest` are modifiers. We can use them to designate a source or destination host or port. |
| net | `net` will show us any traffic sourcing from or destined to the network designated. It uses / notation. |
| proto | will filter for a specific protocol type. (ether, TCP, UDP, and ICMP as examples) |
| port | `port` is bi-directional. It will show any traffic with the specified port as the source or destination. |
| portrange | `portrange` allows us to specify a range of ports. (0-1024) |
| less / greater "&lt; &gt;" | `less` and `greater` can be used to look for a packet or protocol option of a specific size. |
| and / && | `and` `&&` can be used to concatenate two different filters together. for example, src host AND port. |
| or  | `or` allows for a match on either of two conditions. It does not have to meet both. It can be tricky. |
| not | `not` is a modifier saying anything but x. For example, not UDP. |

&nbsp;

```
sudo tcpdump -i eth0 host 172.16.146.2
```

```
sudo tcpdump -i eth0 src host 172.16.146.2
```

```
sudo tcpdump -i eth0 tcp src port 80
```

```
sudo tcpdump -i eth0 dest net 172.16.146.0/24
```

```
sudo tcpdump -i eth0 udp
```

```
sudo tcpdump -i eth0 proto 17
```

```
sudo tcpdump -i eth0 tcp port 443
```

```
sudo tcpdump -i eth0 portrange 0-1024
```

```
sudo tcpdump -i eth0 less 64
```

```
sudo tcpdump -i eth0 greater 500
```

```
sudo tcpdump -i eth0 host 192.168.0.1 and port 23
```

```
sudo tcpdump -r sus.pcap icmp or host 172.16.146.1
```

```
sudo tcpdump -r sus.pcap not icmp
```

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;
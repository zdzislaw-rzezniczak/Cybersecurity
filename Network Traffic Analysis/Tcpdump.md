`Tcpdump`

```
which tcpdump
```

#### Check version

```
sudo tcpdump --version
```

```
sudo tcpdump -i eth0
```

#### Disable Name Resolution

```
sudo tcpdump -i eth0 -nn
```

#### Display the Ethernet Header

```
sudo tcpdump -i eth0 -e
```

#### Include ASCII and Hex Output

```
sudo tcpdump -i eth0 -X
```

#### Save our PCAP Output to a File

```
sudo tcpdump -i eth0 -w ~/output.pcap
```

#### Reading Output From a File

```
sudo tcpdump -r ~/output.pcap
```

#### Host Filter

```
sudo tcpdump -i eth0 host 172.16.146.2
```

#### Source/Destination Filter

```
sudo tcpdump -i eth0 src host 172.16.146.2
```

#### Utilizing Source With Port as a Filter

```
sudo tcpdump -i eth0 tcp src port 80
```

#### Using Destination in Combination with the Net Filter

```
sudo tcpdump -i eth0 dest net 172.16.146.0/24
```

#### Protocol Filter - Common Name

```
sudo tcpdump -i eth0 udp
```

#### Protocol Filter - Number

```
sudo tcpdump -i eth0 proto 17
```

#### Port Filter

```
sudo tcpdump -i eth0 tcp port 443
```

#### Port Range Filter

```
sudo tcpdump -i eth0 portrange 0-1024
```

#### Less/Greater Filter

```
sudo tcpdump -i eth0 less 64
```

#### Utilizing Greater

```
sudo tcpdump -i eth0 greater 500
```

#### AND Filter

```
sudo tcpdump -i eth0 host 192.168.0.1 and port 23
```

#### OR Filter

```
sudo tcpdump -r sus.pcap icmp or host 172.16.146.1
```

#### NOT Filter

```
sudo tcpdump -r sus.pcap not icmp
```

#### Piping a Capture to Grep -l flag

```
sudo tcpdump -Ar http.cap -l | grep 'mailto:*'
```

#### Looking for TCP Protocol Flags

This is counting to the 13th byte in the structure and looking at the 2nd bit. If it is set to 1 or ON, the SYN flag is set.

```
tcpdump -i eth0 'tcp[13] &2 != 0'
```

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

#### Basic Capture Options

| **witch Command** | **Result** |
| :---: | --- |
| D   | Will display any interfaces available to capture from. |
| i   | Selects an interface to capture from. ex. -i eth0 |
| n   | Do not convert addresses (i.e., host addresses, port numbers, etc.) to names. |
| e   | Will grab the ethernet header along with upper-layer data. |
| X   | Show Contents of packets in hex and ASCII. |
| XX  | Same as X, but will also specify ethernet headers. (like using Xe) |
| v, vv, vvv | Increase the verbosity of output shown and saved. |
| c   | Grab a specific number of packets, then quit the program. |
| s   | Defines how much of a packet to grab. |
| S   | change relative sequence numbers in the capture display to absolute sequence numbers. (13248765839 instead of 101) |
| q   | Print less protocol information. |
| r file.pcap | Read from a file. |
| w file.pcap | Write into a file |

&nbsp;

&nbsp;
## Input and Output

```bash
read -p "Select your option: " opt # -p input on the same line
```

**[tee](https://man7.org/linux/man-pages/man1/tee.1.html)** utility. It ensures that we see the results we get immediately and that they are stored in the corresponding files

```
netrange=$(whois $ip | grep "NetRange\|CIDR" | tee -a CIDR.txt)
```

```
hosts=$(host $domain | grep "has address" | cut -d" " -f4 | tee discovered_hosts.txt)
```
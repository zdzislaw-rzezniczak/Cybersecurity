## Arguments, Variables, and Arrays

```
./script.sh ARG1 ARG2 ARG3 ... ARG9
```

```bash
chmod +x cidr.sh
```

## Special variables

| **Special Variable** | **Description** |
| --- | --- |
| `$#` | This variable holds the number of arguments passed to the script. |
| `$@` | This variable can be used to retrieve the list of command-line arguments. |
| `$n` | Each command-line argument can be selectively retrieved using its position. For example, the first argument is found at `$1`. |
| `$$` | The process ID of the currently executing process. |
| `$?` | The exit status of the script. This variable is useful to determine a command's success. The value 0 represents successful execution, while 1 is a result of a failure. |

## Arrays

```bash
#!/bin/bash

domains=(www.inlanefreight.com ftp.inlanefreight.com vpn.inlanefreight.com www2.inlanefreight.com)

echo ${domains[0]}
```

&nbsp;
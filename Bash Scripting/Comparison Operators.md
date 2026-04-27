## Comparison Operators

&nbsp;

## String Operators

| **Operator** | **Description** |
| --- | --- |
| `==` | is equal to |
| `!=` | is not equal to |
| `<` | is less than in ASCII alphabetical order |
| `>` | is greater than in ASCII alphabetical order |
| `-z` | if the string is empty (null) |
| `-n` | if the string is not null |

&nbsp;

## Integer Operators

| **Operator** | **Description** |
| --- | --- |
| `-eq` | is equal to |
| `-ne` | is not equal to |
| `-lt` | is less than |
| `-le` | is less than or equal to |
| `-gt` | is greater than |
| `-ge` | is greater than or equal to |

&nbsp;

## File Operators

| **Operator** | **Description** |
| --- | --- |
| `-e` | if the file exist |
| `-f` | tests if it is a file |
| `-d` | tests if it is a directory |
| `-L` | tests if it is if a symbolic link |
| `-N` | checks if the file was modified after it was last read |
| `-O` | if the current user owns the file |
| `-G` | if the file’s group id matches the current user’s |
| `-s` | tests if the file has a size greater than 0 |
| `-r` | tests if the file has read permission |
| `-w` | tests if the file has write permission |
| `-x` | tests if the file has execute permission |

&nbsp;

## Logical Operators

| **Operator** | **Description** |
| --- | --- |
| `!` | logical negotation NOT |
| `&&` | logical AND |
| `\|` | logical OR |

&nbsp;

SOLUTION

```bash
#!/bin/bash

var="8dm7KsjU28B7v621Jls"
value="ERmFRMVZ0U2paTlJYTkxDZz09Cg"

for i in {1..40}
do
        var=$(echo $var | base64)
        
        #<---- If condition here:
        
        if [[ $var =~ $value && ${#var} -gt 113450 ]]
        then
             echo ${var: -20}    
        fi
        
done
```
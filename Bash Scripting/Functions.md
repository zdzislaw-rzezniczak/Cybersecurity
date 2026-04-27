## Functions

&nbsp;

#### Method 1 - Functions

```bash
function name {
    <commands>
}

```

#### Method 2 - Functions

```bash
name() {
    <commands>
}
```

### Parameter Passing

```bash
#!/bin/bash

function print_pars {
    echo $1 $2 $3
}

one="First parameter"
two="Second parameter"
three="Third parameter"

print_pars "$one" "$two" "$three"
```

### Return Values

| **Return Code** | **Description** |
| --- | --- |
| `1` | General errors |
| `2` | Misuse of shell builtins |
| `126` | Command invoked cannot execute |
| `127` | Command not found |
| `128` | Invalid argument to exit |
| `128+n` | Fatal error signal "`n`" |
| `130` | Script terminated by Control-C |
| `255\*` | Exit status out of range |

```bash
#!/bin/bash

function given_args {

        if [ $# -lt 1 ]
        then
                echo -e "Number of arguments: $#"
                return 1
        else
                echo -e "Number of arguments: $#"
                return 0
        fi
}

# No arguments given
given_args
echo -e "Function status code: $?\n"

# One argument given
given_args "argument"
echo -e "Function status code: $?\n"

# Pass the results of the funtion into a variable
content=$(given_args "argument")

echo -e "Content of the variable: \n\t$content"

```

## Debugging

```
bash -x -v CIDR.sh
```

```
bash -x CIDR.sh
```
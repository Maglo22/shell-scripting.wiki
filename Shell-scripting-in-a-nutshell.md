- [Introduction](#introduction)
- [Shebang](#shebang)
- [Variables](#variables)
- [Tests](#tests)
- [If statemens](#if-statements)
- [For loops](#for-loops)
- [Positional parameters](#positional-parameters)
- [User input](#user-input)

# Introduction

- Shell scripts contain a series of commands.
- An interpreter executes commands in the script.
- Anything you can type at the command line, you can put in a script.

Example:
```bash
#!/bin/bash
echo "I have the high ground"
```
Executing:
```shell
$ chmod 755 script.sh
$ ./script.sh
I have the high ground
$
```

# Shebang
What is used to interpret the commands in the script.

Syntax:
`#!/path-to-interpreter`

Examples:
- `#!/bin/csh`
- `#!/bin/ksh`
- `#!/bin/zsh`

If a script does not contain a shebang the commands are executed using your shell.

You can use more than just shells:
```python
#!/usr/bin/python
print "A python script"
```

```shell
$ chmod 755 pyscript.py
$ ./pyscript.py
A python script
$
```

# Variables
- Storage locations that have a name.
- Name-value pairs.
- Syntax: `VARIABLE_NAME="value"`
- Are case sensitive.
- Uppercase by convention.

## Usage

```bash
#!/bin/bash
MY_SHELL="bash"
echo "My shell is $MY_SHELL"
```
Or, to follow the variable with additional data immediately:
```bash
#!/bin/bash
MY_SHELL="bash"
echo "I'm ${MY_SHELL}ing right now."
```

## Assign command output to variable
```bash
#!/bin/bash
SERVER_NAME=$(hostname)
echo "This script is running on ${SERVER_NAME}."
```
Or with older syntax:
```bash
#!/bin/bash
SERVER_NAME=`hostname`
echo "This script is running on ${SERVER_NAME}."
```

# Tests
Syntax:
`[ contidion-to-test-for ]`

Example:
`[ -e /etc/passwd ]` - checks if `/etc/passwd` exists.

## Common tests

### File operators
- `-d FILE` - file is a directory.
- `-e FILE` - file exists.
- `-f FILE` - file exists and is a regular file.
- `-r FILE` - file is readable by you.
- `-s FILE` - file exists and is not empty.
- `-w FILE` - file is writable by you.
- `-x FILE` - file is executable by you.

### String operators
- `-z STRING` - string is empty.
- `-n STRING` - string is not empty.
- `STRING1 = STRING2` - strings are equal.
- `STRING != STRING2` - strings are not equal.

### Arithmetic operators
- `arg1 -eq arg2` - args are equal.
- `arg1 -ne arg2` - args are not equal.
- `arg1 -lt arg2` - arg1 is less than arg2.
- `arg1 -le arg2` - arg1 is less than or equal to arg2.
- `arg1 -gt arg2` - arg1 is greater than arg2.
- `arg1 -ge arg2` - arg1 is greater than or equal to arg2.

# If statements
Syntax:
```bash
if [ condition-is-true ]
then
    command 1
    command 2
    command n
fi
```

## if / else
```bash
if [ condition-is-true ]
then
    command 1
else
    command 2
fi
```

## if / elif / else
```bash
if [ condition-is-true ]
then
    command 1
elif [ condition-is-true ]
then
    command 2
else
    command 3
fi
```
Example:
```bash
#!/bin/bash
MY_SHELL="csh"

if [ "$MY_SHELL" = "bash"]
then
    echo "You seem to like the bash shell."
elif [ "$MY_SHELL" = "csh"]
then
    echo "This is the csh shell."
else
    echo "I dont know what bash is this."
fi
```

# For loops
```bash
for VARIABLE_NAME in ITEM_1 ITEM_N
do
    command 1
    command 2
    command n
done
```
Examples:
```bash
#!/bin/bash
COLORS="red green blue"

for COLOR in $COLORS
do
    echo "COLOR: $COLOR"
done
```

```bash
#!/bin/bash
PICTURES=$(ls *jpg)
DATE=$(date +%F)

for PICTURE in $PICTURES
do
    echo "Renaming ${PICTURE} to ${DATE}-${PICTURE}"
    mv ${PICTURE} ${DATE}-${PICTURE}
done
```

# Positional parameters
Variables that contain the contents of the command line
`$ script.sh param1 param2 param3`

- `$0` - "script.sh".
- `$1` - "param1".
- `$2` - "param2".
- `$3` - "param3".

Example:
```bash
#!/bin/bash
USER=$1 # first parameter is the user

echo "Executing script: $0"
echo "Archiving user: $USER"

# Lock the account
passwd -l $USER

# Create archive of the home directory
tar cf /archives/${USER}.tar.gz /home/${USER}
```
Updated to accept one or more users as parameters:
```bash
#!/bin/bash

echo "Executing script: $0"

for USER in $@ # @ -> access all positional params
do
    echo "Archiving the user: $USER"
    # Lock the account
    passwd -l $USER
	
    # Create archive of the home directory
    tar cf /archives/${USER}.tar.gz /home/${USER}
done
```

# User input
The read command accepts STDIN:
`read -p "PROMPT" VARIABLE`

Example:
```bash
#!/bin/bash

read -p "Enter user name: " USER
echo "Achiving user: $USER"

# Lock the account
passwd -l $USER

# Create archive of the home directory
tar cf /archives/${USER}.tar.gz /home/${USER}
```
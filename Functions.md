# Sections
- [Introduction](#introduction)
- [Positional parameters](#positional-parameters)
- [Variables](#variables)
- [Exit status](#exit-status)

# Introduction
## DRY
Don't repeat yourself. Write once, use many times.
- Reduces script length.
- Single place to edit and troubleshoot.
- Easier to mantain.

## Shell script functions
- Must be defined before use.
- Have parameter support.

```bash
# declare function
function hello() {
	echo "Hello there"
}

# call function
hello
```
Or:
```bash
hello() {
	echo "Hello there"
}

hello
```

### Functions can call other functions
```bash
#!/bin/bash

hello() {
	echo "Hello"
	now
}

now() {
	echo "It's $(date +%r)"
}

hello
```
This will return an error:
```bash
#!/bin/bash

hello() {
	echo "Hello"
	now
}

hello # error - now() is called before being declared

now() {
	echo "It's $(date +%r)"
}
```

# Positional parameters
Functions can accept parameters. The first one is stored in `$1`, the second in `$2`, etc. `$@` contains all of the parameters.

`$0` its always the script itself, not the function name.

Example:
```bash
#!/bin/bash

function hello() {
	echo "Hello $1"
}

hello Jason
```
Output:
```shell
$ Hello Jason
```

With `$@`:
```bash
#!/bin/bash

function hello() {
	for NAME in $@
	do
		echo "Hello @NAME"
	done
}

hello Jason Dan Ryan
```
Output:
```shell
$ Hello Jason
$ Hello Dan
$ Hello Ryan
```

# Variables
By default all variables are __global__. Variables have to be defined before used.

Examples:
```bash
GLOBAL_VAR=1
# GLOABL_VAR is available in the function
my_function
```

```bash
# GLOBAL_VAR is not available in the function
my_function
GLOABL_VAR=1
```

```bash
#!/bin/bash

my_function() {
	GLOBAL_VAR=1
}

# GLOBAL_VAR not available yet
echo $GLOBAL_VAR

my_function

# GLOBAL_VAR is now available
echo $GLOBAL_VAR
```

## Local variables
Can only be accessed within the function. Created using the __local__ keyword.
```bash
local VAR=1
```
Only functions can have local variables.

# Exit status
All functions have an exit status:
- Explicitly
	- `return <RETURN_CODE>`
- Implicitly
	- The exit status of the last command executed in the function.

Just like scripts, valid exit codes range from 0 - 255, where 0 = success. `$?` is still used to get the exit status:
```bash
my_function
echo $?
```
Example:
```bash
function backup_file() {
	if [ -f $1 ]
	then
		local BACK="/tmp/$(basename ${1}).$(date +%F).$$"
		echo "Backing up $1 to ${BACK}"
		cp $1 $BACK
		# return code implicit from the cp command
	else
		# file does not exist
		return 1
	fi
}

backup_file /etc/hosts

if [ $? -eq 0 ]
then
	echo "Backup succeeded"
else
	echo "Backup failed"
	exit 1
fi
```
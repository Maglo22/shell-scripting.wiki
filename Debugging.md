# Sections
- [Introduction](#introduction)
- [`-x`](#-x)
- [`-e`](#-e)
- [`-v`](#-v)
- [Manual debugging](#manual-debugging)
- [DOS v Unix File Types](#dos-v-unix-file-types)

# Introduction
Bash has built-in options to help debugging.

# `-x`
Prints commands as they execute, including substitutions and expansions. Called an x-trace, tracing, or print debugging.

In script:
```bash
#!/bin/bash -x
```
In command line:
```shell
set -x
```
_(Use `set +x` to stop debugging)._

Examples:
### Full Script
```bash
#!/bin/bash -x

TEST_VAR="test"
echo "$TEST_VAR"
```
Output:
```shell
+ TEST_VAR=test
+ echo test
test
```
### Section of script
```bash
#!/bin/bash

TEST_VAR="test"
set -x
echo "$TEST_VAR"
set +x
hostname
```
Output:
```shell
+ echo test
test
+ set +x
linuxsvr
```

# `-e`
Exits on error. Can be combined with other options:
```
# all of these are the same
#!/bin/bash -ex
#!/bin/bash -xe
#!/bin/bash -e -x
#!/bin/bash -x -e
```

Examples:
```bash
#!/bin/bash -e

FILE_NAME="/not/here"
ls $FILE_NAME
echo $FILE_NAME
```
Output:
```shell
ls: cannot access /not/here: No such file or directory
```

Combined:
```bash
#!/bin/bash -ex

FILE_NAME="/not/here"
ls $FILE_NAME
echo $FILE_NAME
```
Output:
```shell
+ FILE_NAME=/not/here
+ ls /not/here
ls: cannot access /not/here: No such file or directory
```

# `-v`
Prints shell input lines as they are read. Can be combined with other options.

Examples:
```bash
#!/bin/bash -v

TEST_VAR="test"
echo "$TEST_VAR"
```
Output:
```shell
#!/bin/bash -v

TEST_VAR="test"
echo "$TEST_VAR"
test
```

Combined:
```bash
#!/bin/bash -vx

TEST_VAR="test"
echo "$TEST_VAR"
```
Output:
```shell
#!/bin/bash -vx

TEST_VAR="test"
+ TEST_VAR=test
echo "$TEST_VAR"
+ echo test
test
```

### More information
```shell
help set | less
```

# Manual debugging
You can create your own debugging code. You can use a special variable `DEBUG`.
```bash
DEBUG=true
DEBUG=false
```

Examples:
```bash
#!/bin/bash

DEBUG=true
$DEBUG && echo "Debug mode ON."

$DEBUG || echo "Debug mode OFF."
```
### `DEBUG="echo"`
Debug on:
```bash
#!/bin/bash
DEBUG="echo"
$DEBUG ls
```
Debug off:
```bash
#!/bin/bash
#DEBUG="echo"
$DEBUG ls
```

### As a function
```bash
#!/bin/bash

debug() {
    echo "Executing: $@"
    $@
}

debug ls
```

## PS4
Controls what is displayed before a line when using `-x`. The default value is `+`.

It can be changed to built-in bash variables:
```bash
# BASH_SOURCE -> name of the script
# LINENO -> line number
PS4='+ $BASH_SOURCE : $LINENO : '
```

Example:
```bash
#!/bin/bash -x

PS4='+ $BASH_SOURCE : $LINENO : '
TEST_VAR="test"
echo "$TEST_VAR"
```
Output:
```shell
+ PS4='+ $BASH_SOURCE : $LINENO : '
+ ./test.sh : 3 : TEST_VAR=test
+ ./test.sh : 4 : echo test
test
```
Printing a function name:
```bash
#!/bin/bash -x

PS4='+ ${BASH_SOURCE}:${LINENO}:${FUNCNAME[0]}() '

debug() {
    echo "Executing: $@"
    $@
}
debug ls
```
Output:
```shell
+ ./test.sh:4:debug(): ls
```

# DOS v Unix File Types
CRLF / Carriage Return, Line Feed.
### `cat -v`
```shell
cat -v script.sh
```
```shell
#!/bin/bash^M
# This file contains carriage returns.^M
echo "Hello."^M
```
### `file`
```shell
file script.sh
```
```shell
script.sh: Bourne-Again shell script, ASCII text executable, with CRLF line terminators
```
Converted with `dos2unix` utility:
```shell
dos2unix script.sh
file script.sh
```
```shell
script.sh: Bourne-Again shell script, ASCII text executable
```
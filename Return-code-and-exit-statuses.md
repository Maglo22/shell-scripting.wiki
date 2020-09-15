# Exit status / Return code

# Sections
- [Introduction](#introduction)
- [Checking the exit status](#checking-the-exit-status)
- [Chain commands](#chain-commands)
- [Exit command](#exit-command)

# Introduction
- Every command returns an exit status.
- Range from 0 - 255.
- 0 = success; other = error condition.
- Use for error checking.
- Use `man` or `info` to get meaning of exit status.

# Checking the exit status
`$?` contains the return code of the previously executed command.

Example:

```bash
#!/bin/bash
# test connectivity to host

HOST="google.com"
ping -c 1 $HOST # send 1 package
RETURN_CODE=$?

[ "$RETURN_CODE" -ne "0" ] && echo "$HOST unreachable."
```

# Chain commands

## `&&` and `||`
Chain commands using logical _AND_ (`&&`) or logical _OR_ (`||`).

### AND (`&&`)
```bash
mkdir /tmp/bak && cp test.txt /tmp/bak
```
Second command only executes if the first one __succeeds__ ( _exit status 0_ ).

### OR (`||`)
```bash
cp test.txt /tmp/bak || cp test.txt /tmp
```
Second command only executes if the first one __fails__.

Example:

```bash
#!/bin/bash
HOST="google.com"
ping -c 1 $HOST || echo "$HOST unreachable."
```

## Semicolon
Separate commands with a semicolon to ensure they all get executed. Does not check previous status.

Example:

```bash
cp test.txt /temp/bak/ ; cp test.txt /tmp
```

# Exit command
Explicitly define the return code.
```bash
exit 0
exit 1
...
exit 255
```
The default value is that of the last command executed.

Example:
```bash
#!/bin/bash
HOST="google.com"
ping -c 1 $HOST

if [ "$?" -ne "0" ]
then
	echo "$HOST unreachable."
	exit 1
fi
exit 0
```
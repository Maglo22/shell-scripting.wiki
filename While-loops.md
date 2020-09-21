# Sections
- [Introduction](#introduction)
- [Reading a file line-by-line](#reading-a-file-line-by-line)
- [Reading output of a command](#reading-output-of-a-command)
- [Exiting a loop](#exiting-a-loop)
- [Skipping to the next iteration](#skipping-to-the-next-iteration)

# Introduction
Repeats commands as long as the given condition is true.

Syntax:
```bash
while [ CONDITION_IS_TRUE ]
do
    command 1
    command 2
    command n
done
```
## Infinite loops
In an infinite loop, the commands inside the loop do not change the condition, or the initial condition is `true`.

```bash
while true
do
    command n
    sleep 1
done
```

Examples:
```bash
INDEX=1
while [ $INDEX -lt 6 ]
do
    echo "Creating project-${INDEX}"
    mkdir /usr/local/project-${INDEX}
    ((INDEX++)) # increment index
done
```

```bash
while [ "$CORRECT" != "y" ]
do
    read -p "Enter your name: " NAME
    read -p "Is ${NAME} correct? (y/n) " CORRECT
done
```

```bash
while ping -c 1 app1 >/dev/null
do
    echo "app1 still up..."
    sleep 5
done

echo "app1 down, continuing"
```

# Reading a file line-by-line
```bash
LINE_NUM=1
while read LINE
do
    echo "${LINE_NUM}: ${LINE}"
    ((LINE_NUM++))
done < /etc/fstab
```

# Reading output of a command
```bash
grep xfs /etc/fstab | while read LINE
do
    echo "xfs: ${LINE}"
done
```
Or:
```bash
FS_NUM=1
grep xfs /etc/fstab | while read FS MP REST
do
    echo "${FS_NUM}: file system: ${FS}"
    echo "${FS_NUM}: mount point: ${MP}"
    ((FS_NUM++))
done
```

# Exiting a loop
Use `break` to exit a loop before it's normal ending (another iteration).

Example:
```bash
#!/bin/bash

# A simple menu
while true
do
    read -p "1: Show disk usage. 2: Show uptime. " CHOICE
    case "$CHOICE" in
    1)
	df -h
	;;
    2)
	uptime
	;;
    *)
	break
	;;
    esac
done
```

# Skipping to the next iteration
Use `continue` to restart at the next iteration before the loop completes.

Example:
```bash
mysql -BNe 'show databases' | while read DB
do
    db-backed-up-recently $DB
    if [ "$?" -eq "0" ]
    then
	continue
    fi
    backup $DB
done
```
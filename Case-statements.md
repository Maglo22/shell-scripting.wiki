An alternative to `if` statements.

A pattern is matched to execute the corresponding commands. Multiple patterns can be matched using pipes.

Syntax:
```bash
case "$VAR" in
    pattern_1)
        # commands
        ;;
    pattern 2)
	# commands
	;;
esac
```

Example:
```bash
#!/bin/bash

case "$1" in
    start|START)
	/usr/bin/sshd
	;;
    stop|STOP)
        kill $(cat /var/run/sshd.pid)
	;;
    *)
	echo "Usage: $0 start|stop" ; exit 1
	;;
esac
```
With user input:
```bash
#!/bin/bash

read -p "Enter y or n: " ANSWER

case "$ANSWER" in
    [yY]|[yY][eE][sS])
	echo "You answered yes."
	;;
    [nN]|[nN][oO])
	echo "You answered no."
	;;
    *)
	echo "Invalid answer."
	;;
esac
```


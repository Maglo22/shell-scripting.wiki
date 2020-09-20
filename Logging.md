# Sections
- [Introduction](#introduction)
- [Syslog](#syslog)
- [Logger](#logging-with-logger)

# Introduction
- Logs are the who, what, when, and why.
- Output may scroll off the screen.
- Script may run unattended.

# Syslog
The syslog standard uses facilities and severities to categorize messages.

### Facilities
- `kern`.
- `user`.
- `mail`.
- `daemon`.
- `auth`.
- `local0`.
- `local7`.

### Severities
- `emerg`.
- `alert`.
- `crit`.
- `err`.
- `warning`.
- `notice`.
- `info`.

Log file locations are configurable:
```shell
/var/log/messages
/var/log/syslog
```

# Logging with logger
Generates syslog messages. By default creates `user.notice` messages.

```bash
# -t -> tag
# -p -> facility.severity
# -i -> PID
logger "Message"
logger -p local0.info "Message"
logger -t myscript -p local0.info "Message"
logger -i -t myscript "Message"
```

Examples:
```shell
$ logger "Message"
Aug 2 01:22:34 linuxsvr jason: Message
```

```shell
$ logger -p local0.info "Message"
Aug 2 01:22:40 linuxsvr jason: Message
```

```shell
$ logger -s -p local0.info "Message"
jason: Message #
```

```shell
$ logger -t myscript -p local0.info "Message"
Aug 2 01:22:45 linuxsvr myscript: Message
```

```shell
$ logger -i -t myscript "Message"
Aug 2 01:22:50 linuxsvr myscript[12986]: Message
```

In a function:
```bash
logit() {
    local LOG_LEVEL=$1
    shift
    MSG=$@
    TIMESTAMP=$(date +"%Y-%m-%d %T")
	
    if [ $LOG_LEVEL = 'ERROR' || $VERBOSE ]
    then
	echo "${TIMESTAMP} ${HOST}
	${PROGRAM_NAME}[${PID}]: ${LOG_LEVEL} ${MSG}"
    fi
}
```
Calling the function:
```bash
logit INFO "Processing data."

fetch-data $HOST || logit ERROR "Could not fetch data from ${HOST}."
```
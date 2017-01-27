## Useful man page
```
man 2 kill
```

## Signal 0
If sig is 0, then no signal is sent, but existence and permission checks are still performed; this can be used to check for the existence of a process ID or process group ID that the caller is permitted to signal.
```bash
APP_ROOT=/home/son/hello_app
PID=$APP_ROOT/tmp/unicorn.pid
CMD="/usr/local/bin/unicorn -D -c $APP_ROOT/config/unicorn.rb"

sig () {
	test -s "$PID" && kill -$1 $(cat $PID)
}

case $action in
start)
	sig 0 && echo >&2 "Already running" && exit 0
	$CMD
	;;
```
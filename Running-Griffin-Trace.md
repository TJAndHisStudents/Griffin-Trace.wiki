# How to Use
1. Tell Griffin what to monitor:  
	```$ echo -n a.out > /sys/kernel/debug/pt_monitor```
1. Run the program:
	```$ /path/to/a.out```
1. Retrieve the log output:
	```$ cp /var/log/pt.log ./pt.log```
1. Reset monitoring to stop Griffin:
	```$ echo -e "\x00" | tee /sys/kernel/debug/pt_monitor```

## API Options

You can decide which events trigger a trace record event. Right now, the Griffin Trace API supports reporting traces on all system calls, forward-edge violations, shadow stack violations, and at the conclusion of the program run.

### General API usage

You'll activate tracing for an event by sending an integer to the a file that corresponds to the given trace event.

You will need to set the API option after defining the program name, but before running the program. Here's an example:

```
# Run the test with forward edge capture
echo -n attack-return.out > /sys/kernel/debug/pt_monitor
echo -n 3 > /sys/kernel/debug/pt_trace_fwd_edge
./attack-return.out
echo -e "\x00" | tee /sys/kernel/debug/pt_monitor
```

### System Call API

Right now, the system call API only supports values between 1 and 3, which means that it will print N buffers before the event and N buffers after, where N is your selected value between the bounds;

```
echo -n 2 > /sys/kernel/debug/pt_trace_syscall
```

### Forward-Edge & Shadow Stack

Right now, the forward-edge and shadow stack APIs only support values between 1 and 6, which means that they will print N buffers before the event, where N is your chosen number.

```
echo -n 3 > /sys/kernel/debug/pt_trace_shadow_stack
echo -n 1 > /sys/kernel/debug/pt_trace_fwd_edge
```


# Reviewing the Trace

To read over the trace, you can run the PT trace tool provided in our Griffin kernel patch. The tool is located in tools/pt/ within the Griffin kernel.

First, you'll need to compile the tool.

```$ make /path/to/griffin/tools/pt/```

Then you can use the tool to produce a legible trace:

```$ /path/to/griffin/tools/pt/pt /path/to/pt.log```

This will produce a fairly large trace depending on the program, so you may want to feed the output into another file.

# Running Griffin Trace Tests

To run the Griffin tests, you'll run the bash scripts that automate the test process. Some programs are not specified exactly by location (gcc, dmesg, sleep), but should work as long as all these programs are accessible to the current user.

## Run the tests

Change your working directory to `./griffin-tests/`, then run the following scripts:

```
sudo bash shadow-stack.sh
sudo bash forward-edge.sh
```

## Annotate the PT output

```
sudo bash annotate-shadow-stack.sh
sudo bash annotate-forward-edge.sh
```

## Reviewing the output

Each test triggers at least one system call. The shadow-stack test causes a shadow stack violation, and the forward-edge test causes a forward edge violation. Depending on which "triggers" are set (which conditions to watch for), different traces will be returned from Griffin Trace.

* [Shadow Stack Example](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Shadow-Stack-Examples)
* [Forward Edge Example](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Forward-Edge-Examples)
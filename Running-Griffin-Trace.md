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

#### A note on API size limitations

As of now, the Griffin API creates buffers that are 4M in size (*). In order to keep up with longer running programs, we limit the total number of allocated buffers to restrict the total size of memory used by the kernel at any given time.

Because the buffers are so large, we only store 6 buffers at once. Therefore, there are limits on how many buffers that can be printed back when an event triggers. These limits are detailed below for each API call.

(*) Griffin stores 2M of PT data per buffer, plus a page size (4096 B), which requires a 4M block of kernel memory to store.

### Process End API

The process end API supports values between 1 and 6, which means that it will print the N leading buffers prior to the process conclusion:

```
echo -n 6 > /sys/kernel/debug/pt_trace_proc_end
```

### System Call API

Right now, the system call API only supports values between 1 and 3, which means that it will print N buffers before the event and N buffers after, where N is your selected value between the bounds:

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

# Running Griffin Trace Unit Tests

To run the Griffin unit tests (*), you can run the bash scripts that automate the test process. Alternatively, you can also load the latest versions of the tests in the code, and run the commands line-by-line. (See `./griffin-tests/shadow-stack.sh` and `./griffin-tests/forward-edge.sh` respectively.)

(*) "Unit test" is a misnomer - we aren't actually generating unit tests, but we're instead providing and testing fully worked examples that can be used to construct your own scripts for your programs.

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
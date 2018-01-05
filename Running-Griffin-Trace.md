# How to Use
1. Tell Griffin what to monitor:  
	```$ echo -n a.out > /sys/kernel/debug/pt_monitor```
1. Run the program:
	```$ /path/to/a.out```
1. Retrieve the log output:
	```$ cp /var/log/pt.log ./pt.log```
1. Reset monitoring to stop Griffin:
	```$ echo -e "\x00" | tee /sys/kernel/debug/pt_monitor```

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

* [Shadow Stack Program Output](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Shadow-Stack-Examples)
* [Forward Edge Output](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Forward-Edge-Examples)
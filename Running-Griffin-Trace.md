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
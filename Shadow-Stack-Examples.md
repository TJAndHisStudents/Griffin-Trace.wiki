# Previous Steps

If you just found your way to this page first, you can view the previous steps before diving into reviewing the Griffin Trace results:

- [Installing Griffin](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Installing-Griffin-Trace)
- [Running Griffin](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Running-Griffin-Trace)

# Collecting Parseable Traces

Change your working directory to `./griffin-tests/`, then run the following commands, or just run the `annotate-shadow-stack.sh` bash script.

```
# Generate the readelf output for shadow stack
readelf --wide -s attack-return.out > ./attack-return-readelf

# Generate the parsed log file from the direct PT output
../tools/pt/pt ./attack-return-syscall.log > ./attack-return-syscall.parsed.log
../tools/pt/pt ./attack-return-shadow-stack.log > ./attack-return-shadow-stack.parsed.log

# Generate annotated griffin traces for shadow stack
python ./griffin-trace-annotator/annotate_griffin_trace.py ./attack-return-syscall.parsed.log ./attack-return-readelf > attack-return-syscall.annotated.log
python ./griffin-trace-annotator/annotate_griffin_trace.py ./attack-return-shadow-stack.parsed.log ./attack-return-readelf > attack-return-shadow-stack.annotated.log
```

# Annotated Traces

When viewing the traces, you'll receive all of the basic blocks in the order that they were executed. These blocks will also note when PLT trampolines and system calls are executed.

Start of trace:

```
process: tgid=1430, cmd=attack-return.out
thread: tgid=1430, pid=1430
xpage: tgid=1430, base=400000, size=1000
xpage: tgid=1430, base=7ffff7ddc000, size=20000
xpage: tgid=1430, base=7ffff7ffa000, size=2000
xpage: tgid=1430, base=7ffff7a33000, size=3a9000
buffer: pid=1430, size=960
  PSB packet found
  block: 7ffff7ddd190
  block: 7ffff7de0750
  [...]
```

Identifying system calls in the trace:

```
  [...]
  block: 7ffff7b0c619
  syscall: 7ffff7b0c620
  block: 7ffff7b0c620
  [...]
```

Program `main` function:

```
  [...]
  block: 7ffff7a54b01
  block: 40055e : main
  block: 400420
  block: 400426
  block: 400400
  block: 7ffff7df02f0
  [...]
```

Calling `trampoline` function from `main`:

```
  [...]
  block: 7ffff7a9eb05
  block: 400578
  block: 400546 : trampoline
  block: 400420
  block: 7ffff7a9e9f0
  [...]
```

# Debugging

If you run into any issues with the Griffin traces, you can check the `dmesg` output for debug information. The expected debug information is provided at [Debugging Griffin Trace](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Debugging-Griffin-Trace).
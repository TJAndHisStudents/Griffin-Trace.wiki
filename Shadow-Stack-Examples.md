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


# System Call Trigger - `dmesg` output

```
[329848.107256] pt: offline: attack-return.out registered
[329848.112988] pt: tracing system calls: 1 -> 1
[329848.117452] pt: tracing system calls: 1 -> 1
[329848.138097] pt:   System call captured. Will print to log.
[329848.143911] pt: Adding buffer for #4, size (40)
[329848.148668] pt: Adding buffer for #5, size (944)
[329848.155557] pt:   Dumping trace from syscall trigger. Called on 4, dumped on 0, width is 1.
[329848.164002] pt: Current buffer is #0, size (40)
[329848.168893] pt: Printing buffer #4 to 0, size (40)
[329848.173929] pt: Printing buffer #5 to 0, size (944)
[329848.178999] pt: Adding buffer for #0, size (40)
[329848.183685] pt: Adding buffer for #1, size (4208)
[329848.191346] pt: [pid:6281] failed: unmatched return: 400546
[329848.224407] pt: offline:  registered
```

# Shadow Stack Trigger - `dmesg` output

```
[329851.224733] pt: offline: attack-return.out registered
[329851.230333] pt: tracing shadow stack CFI violations: 2 -> 2
[329851.256252] pt: Adding buffer for #2, size (40)
[329851.260925] pt: Adding buffer for #3, size (944)
[329851.270639] pt: Adding buffer for #4, size (40)
[329851.275372] pt: Adding buffer for #5, size (4224)
[329851.283123] pt: [pid:6286] failed: unmatched return: 400546
[329851.288866] pt:   Dumping trace from CFI shadow stack trigger.
[329851.294722] pt: Current buffer is #0, size (40)
[329851.299607] pt: Printing buffer #4 to 0, size (40)
[329851.303994] pt: offline:  registered
```

# Forward Edge Trigger - `dmesg` output

```
[329851.308371] pt: Printing buffer #5 to 0, size (4224)
[329854.300266] pt: offline: attack-return.out registered
[329854.305848] pt: tracing fwd edge CFI violations: 2 -> 2
[329854.325921] pt: Adding buffer for #0, size (40)
[329854.330656] pt: Adding buffer for #1, size (944)
[329854.338712] pt: Adding buffer for #2, size (40)
[329854.343408] pt: Adding buffer for #3, size (4224)
[329854.351142] pt: [pid:6291] failed: unmatched return: 400546
[329854.359196] pt: offline:  registered
```
# Previous Steps

If you just found your way to this page first, you can view the previous steps before diving into reviewing the Griffin Trace results:

- [Installing Griffin](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Installing-Griffin-Trace)
- [Running Griffin](https://github.com/TJAndHisStudents/Griffin-Trace/wiki/Running-Griffin-Trace)

# Collecting Parseable Traces

Change your working directory to `./griffin-tests/`, then run the following commands, or just run the `annotate-forward-edge.sh` bash script.

```
# Generate the readelf output for forward edge
readelf --wide -s attack-call.out > ./attack-call-readelf

# Generate the parsed log file from the direct PT output
../tools/pt/pt ./attack-call-syscall.log > ./attack-call-syscall.parsed.log
../tools/pt/pt ./attack-call-fwd-edge.log > ./attack-call-fwd-edge.parsed.log

# Generate annotated griffin traces for forward edge
python ./griffin-trace-annotator/annotate_griffin_trace.py ./attack-call-syscall.parsed.log ./attack-call-readelf > attack-call-syscall.annotated.log
python ./griffin-trace-annotator/annotate_griffin_trace.py ./attack-call-fwd-edge.parsed.log ./attack-call-readelf > attack-call-fwd-edge.annotated.log
```

# Annotated Traces

When viewing the traces, you'll receive all of the basic blocks in the order that they were executed. These blocks will also note when PLT trampolines and system calls are executed.

Start of trace:

```
process: tgid=1473, cmd=attack-call.out
thread: tgid=1473, pid=1473
xpage: tgid=1473, base=400000, size=1000
xpage: tgid=1473, base=7ffff7ddc000, size=20000
xpage: tgid=1473, base=7ffff7ffa000, size=2000
xpage: tgid=1473, base=7ffff7bdb000, size=201000
xpage: tgid=1473, base=7ffff7832000, size=3a9000
buffer: pid=1473, size=752
  PSB packet found
  block: 7ffff7ddd190
  block: 7ffff7de0750
  [...]
```

Identifying system calls in the trace:

```
  [...]
  block: 7ffff790b619
  syscall: 7ffff790b620
  block: 7ffff790b620
  [...]
```

Entering `main`, which calls `invalid` (the illegal function address):

```
  [...]
  block: 7ffff7853b01
  block: 400530 : main
  block: 40051b : invalid
  block: 4003e0
  block: 4003e6
  block: 4003d0
  block: 7ffff7df02f0
  [...]
```

Ending the program:

```
  [...]
  block: 7ffff7deb003
  block: 4004c0 : __do_global_dtors_aux
  block: 4004c9
  block: 400440 : deregister_tm_clones
  block: 400470
  block: 4004d2
  block: 7ffff7deb00a
  block: 7ffff7deb013
  block: 7ffff7deb01f
  block: 4005c4 : _fini
  block: 7ffff7deb028
  [...]
```

# System Call Trigger - `dmesg` output

```
[329899.006887] pt: offline: attack-call.out registered
[329899.012561] pt: tracing system calls: 1 -> 1
[329899.017245] pt: tracing system calls: 1 -> 1
[329899.029466] pt:   System call captured. Will print to log.
[329899.035223] pt: Adding buffer for #4, size (40)
[329899.039929] pt: Adding buffer for #5, size (784)
[329899.047254] pt:   Dumping trace from syscall trigger. Called on 4, dumped on 0, width is 1.
[329899.055721] pt: Current buffer is #0, size (40)
[329899.060635] pt: Printing buffer #4 to 0, size (40)
[329899.065626] pt: Printing buffer #5 to 0, size (784)
[329899.070822] pt:   System call captured. Will print to log.
[329899.076504] pt: Adding buffer for #0, size (40)
[329899.081194] pt: Adding buffer for #1, size (656)
[329899.086849] pt: Adding buffer for #2, size (40)
[329899.091552] pt: Adding buffer for #3, size (7840)
[329899.100194] pt: forward-edge violation: 0 -> 65535 (40051b)
[329899.119556] pt: offline:  registered
```

# Shadow Stack Trigger - `dmesg` output

```
[329902.119664] pt: offline: attack-call.out registered
[329902.125152] pt: tracing shadow stack CFI violations: 2 -> 2
[329902.138969] pt: Adding buffer for #4, size (40)
[329902.143707] pt: Adding buffer for #5, size (768)
[329902.171986] pt: Adding buffer for #0, size (40)
[329902.176720] pt: Adding buffer for #1, size (624)
[329902.182880] pt: Adding buffer for #2, size (40)
[329902.187571] pt: Adding buffer for #3, size (7840)
[329902.196224] pt: forward-edge violation: 0 -> 65535 (40051b)
[329902.205513] pt: offline:  registered
```

# Forward Edge Trigger - `dmesg` output

```
[329905.205371] pt: offline: attack-call.out registered
[329905.211037] pt: tracing fwd edge CFI violations: 2 -> 2
[329905.229170] pt: Adding buffer for #4, size (40)
[329905.233903] pt: Adding buffer for #5, size (768)
[329905.256234] pt: Adding buffer for #0, size (40)
[329905.260874] pt: Adding buffer for #1, size (624)
[329905.266735] pt: Adding buffer for #2, size (40)
[329905.271436] pt: Adding buffer for #3, size (7840)
[329905.280198] pt: forward-edge violation: 0 -> 65535 (40051b)
[329905.286563] pt:   Dumping trace from CFI forward edge trigger.
[329905.292429] pt: Current buffer is #4, size (40)
[329905.297376] pt: Printing buffer #2 to 4, size (40)
[329905.302347] pt: Printing buffer #3 to 4, size (7840)
[329905.305092] pt: offline:  registered
```
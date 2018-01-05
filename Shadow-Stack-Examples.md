# System Call Trigger

Truncated trace:

```
tbd
```

Output from "dmesg":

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

# Shadow Stack Trigger

Truncated trace:

```
tbd
```

Output from "dmesg":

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

# Forward Edge Trigger

Truncated trace:

```
tbd
```

Output from "dmesg":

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

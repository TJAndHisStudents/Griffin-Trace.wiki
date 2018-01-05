# System Call Trigger

Truncated trace:

```
tbd
```

Output from "dmesg":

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

# Shadow Stack Trigger

Truncated trace:

```
tbd
```

Output from "dmesg":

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

# Forward Edge Trigger

Truncated trace:

```
tbd
```

Output from "dmesg":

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

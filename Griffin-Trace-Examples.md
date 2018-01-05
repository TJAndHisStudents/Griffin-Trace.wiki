## Usage

To run the Griffin tests, you'll run the bash scripts that automate the test process. Some programs are not specified exactly by location (gcc, dmesg, sleep), but should work as long as all these programs are accessible to the current user.

# Run the tests

```
sudo bash shadow-stack.sh
sudo bash forward-edge.sh
```

# Annotate the PT output

```
sudo bash annotate-shadow-stack.sh
sudo bash annotate-forward-edge.sh
```

# Reviewing the output

Each test triggers at least one system call. The shadow-stack test causes a shadow stack violation, and the forward-edge test causes a forward edge violation. Depending on which "triggers" are set (which conditions to watch for), different traces will be returned from Griffin Trace.

## Shadow Stack Output
* System Call Trigger
* Shadow Stack Trigger
* Forward Edge Trigger

## Forward Edge Output
* System Call Trigger
* Shadow Stack Trigger
* Forward Edge Trigger

## Basic Command Syntax

Type **gw -h** to see available commands and get started.

Subcommands also accept the **-h** option (eg. **gw read -h**)

## Examples

To read an 80-cylinder disk to SCP format:
```
gw read a.scp
```

To read a 40-cylinder single-sided disk in an 80-cylinder drive to HFE format:
```
gw read --tracks="c=0-39:h=0:step=2" a.hfe
```

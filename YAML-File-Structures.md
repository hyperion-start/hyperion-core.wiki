# YAML File Structures

Currently a launchable system is split in 3 file types: component, group and system.
The idea is to keep those organized with the following directory structure:
```text
.
├── components
│   ├── groups
│   │   ├── Group_0.yaml
│   │   ├── Group_1.yaml
│   │   ├── ...
│   │   └── Group_N.yaml
│   ├── Component_0.yaml
│   ├── Component_1.yaml
│   ├── ...
│   └── Component_N.yaml
└── systems
    ├── Component_0.yaml
    ├── Component_1.yaml
    ├── ...
    └── Component_N.yaml 
```

##  Component.yaml 
```yaml
name: Component name
cmd:
  - start: start shell command
  - check: check shell command
depends:
  - dependency1 (component name) 
  - ...
wait: seconds (optional specification of how long hyperion should wait for the component to start before running a the check)
host: host the component will run on
```
The depends argument is optional, but if provided always has to be a list (even with only one entry).

***ATTENTION***  
> When using tee logging, the stdout and stderr of the program are redirected to the log file, which causes to change the buffering mode of the filedescriptors, thus if buffering is not specified by the executed command, the output will not be buffered by line. This also changes the buffering on the tty (output is shown after the command finished running) which is bad if you want to keep track of a components state by taking a look at the stdout at runtime. I recommend appending ```stdbuf -oL -eL``` in front of your command to work around this behaivor. This command (included in GNU coreutils thus available on almost any linux machine) will force the stout and stderr of the command to be line-buffered  

***ATTENTION***

# Group.yaml
```yaml
name: Group name
components:
  - !include ../Component_0.yaml
...
  - !include ../Component_N.yaml
```

## System.yaml
```yaml
name: Launchable System Name 
groups:
  - !include ../components/groups/Group_0.yaml
...
  - !include ../components/groups/Group_N.yaml
autostart: true
```
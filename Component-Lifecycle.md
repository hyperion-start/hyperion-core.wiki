# Component Lifecycle

tmux will handle launching the components on the target system in windows/panes, but if a component is run on a remote host, tmux needs to be invoked on the remote machine. How is still unclear. Currently I have the following two options in mind:

1) subprocess->ssh->tmux->component
2) libtmux server->ssh->tmux->component

The next question is how the components will be monitored
- Check PIDs?
- Check command
  - Programs writing to /tmp/Hyperion/componentName-PID (launching/running) can be checked with a simple file exists/read file -> TODO: Write macro or guide to write such File
  - rosnode/rosservice checks for ros components
  - sleep for third party programs?
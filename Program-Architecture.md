# Program Architecture

tmux will handle launching the components on the target system in windows/panes, but if a component is run on a remote host, tmux needs to be invoked on the remote machine. How is still unclear. Currently I have the following two options in mind:

1) subprocess->ssh->tmux->component
2) subprocess->tmux->ssh->tmux->component

The next question is how the components will be monitored
- check PIDs?
- Check command
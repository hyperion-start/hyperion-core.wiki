# Component Lifecycle

tmux will handle launching the components on the target system in windows/panes, but if a component is run on a remote host, tmux needs to be invoked on the remote machine. For this purpose a new run mode has been added: the slave mode.

The idea is, that if you have a component configured to be running on a remote host, your local Hyperion instance will connect to the host and invoke Hyperion in slave mode, which will start the component in a window named after the component in a so called "slave-session" and create a logfile in the _/tmp/Hyperion/log_ directory. Monitoring will happen in a similar way over an ssh connection.

The config for a component being run on a remote host will be copied to the _/tmp_ directory of the target machine, making it unnecessary to have the component config on the target machine beforehand (also making it impossible to be out of sync)

The next question is how the components will be monitored
- Check PIDs?
- Check command
  - Programs writing to /tmp/Hyperion/componentName-PID (launching/running) can be checked with a simple file exists/read file -> TODO: Write macro or guide to write such File
  - rosnode/rosservice checks for ros components
  - sleep for third party programs?
Welcome to the Hyperion wiki!

## About this project
> [Vdemo](https://code.cor-lab.org/projects/vdemo) is a program used to easily start complex demos with many components on different machines. Vdemo uses screen and a shared key environment to start the components.

Hyperion is aimed to be an improved version of Vdemo, by picking up the positive aspects and taking care of the negative aspects that come with its usage.


**Negative aspects of Vdemo:**
* xterm is required to be installed on the host running vdemo and on any machine vdemo connects to (meaning any involved party needs to have an xserver installed too)
* It is written in tcl/tk
* Only a single thread is used for the GUI and starting/checking/stopping components, resulting in the GUI freezing, when one of the mentioned processes takes more than a few milliseconds
* No depency checks for running processes

**Positive aspects of Vdemo:**
* It provides a simple way of starting and monitoring programs as components of a demo setup
* Writing new components is easy
* Interchangeability of components in a setup
* Usage of screen ensures non-network reliant components will continue running on a remote host, after connection is lost 

Current TODOs: 

[Choose a programming language](/DavidPL1/Hyperion/issues/1)

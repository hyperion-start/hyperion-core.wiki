Welcome to the Hyperion wiki!

## About this project

Hyperion is aimed to be an improved version of [VDEMO](https://code.cor-lab.org/projects/vdemo).
_Vdemo is a program used to easily start complex demos with many components on different machines. Vdemo uses screen and a shared key environment to start the components._

Negative aspects of Vdemo are:
* xterm is required to be installed on the host running vdemo and on any machine vdemo connects to (meaning any involved party needs to have an xserver installed too)
* It is written in tcl/tk
* Only a single thread is used for the GUI and starting/checking/stopping components, resulting in the GUI freezing, when one of the mentioned processes takes more than a few milliseconds
* No depency checks for running processes

TODO: 
Goals
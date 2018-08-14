## Make it a multi-threaded application

For a performance boost on starting/checking components.

## Copy component structure and component creation from Vdemo

This is a great feature, so why reinvent it?

## Start components in a screen session over ssh

Because this is one of the core-features of Vdemo and just makes sense.

## Dependency tree structure for components

Vdemo uses priority levels to ensure that basic components start before components depending on them get started (assuming the checks are working properly). However, with this approach, adding a new layer of components (by effect a new priority level) can lead to having to change many priority properties of already existing components.

Maybe by using a keyword system for services which components provide and a "requires" property field for components  a dependency tree structure for an executed setup configuration can be computed and take care of an automated startup process.

# Nice to have

## CPU (load) monitoring

This could also be taken into account to prevent systems to reach a to high load on startup. The Pepper robot platform is said to randomly kill off non-system processes on a too high CPU load, which could sabotage the startup process of the demo setup.

## Component creation GUI

A separate program dedicated to the creation of new components can be useful to set the provides and requires properties (requires could even get a choosing drop down).
The low-level process should still trigger the component creation scripts based on the ones Vdemo uses.  

## Validation of setup configs

Showing a dependency graph (which would be a roadmap of the order in which processes will get started) can come in handy for validation. Also a warning if certain dependencies are not available anymore should be displayed.
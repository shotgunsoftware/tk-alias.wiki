The Shotgun engine for Alias contains a standard platform for integrating Shotgun Apps into Alias.
It is lightweight and straight forward and adds a Shotgun menu to the Alias menu.

# Information for App Developers
    
## PySide

The Shotgun engine for Alias uses a PySide installation shipped with the Shotgun Desktop and will activate this whenever this is necessary. 

## Alias Project Management

Whenever the Shotgun engine for Alias starts, it will set the Alias Project to point at a location defined
in the settings for this engine. This means that the Project may also change when a new file
is opened. The details relating to how the Alias project is set based on a file can be 
configured in the configuration file, using the template system.


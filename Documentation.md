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


# Working with tk-alias

The Alias application family (Design, Surface, and AutoStudio) supports a Shotgun integration to fit the needs of all sized automotive design studios.

When Alias opens, a Shotgun menu (the Alias engine) is added to the menu bar.
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunMenu.png)

The Shotgun Menu's Default Apps
Use the Shotgun menu to access a default set of apps.
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunFileOpen.png)

# Shotgun's File Open window

Use the My Tasks and Assets tabs to see all your assigned tasks and browse for assets. To the right, use these tabs to view all files, working or published files associated with what is selected to the left.


When finished, click Open to open the file in the engine's application.

About: Opens the Shotgun About box that lists attributes for third-party libraries used in Shotgun. 

Shotgun Panel: Opens the Shotgun Panel, which is a small and lightweight window for accessing all information stored in Shotgun related to your current project, without ever leaving the application you’re working in. Easily access task information, the activity stream, notes, tasks, versions, and published files from Shotgun. Review versions sent by teammates, reply to notes, create new tasks, and search the Shotgun site. 

Shotgun Workfiles: Contains two options: File Open and File Save. 

#The Shotgun Menu's Other Apps 
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunOtherApps.png)

As mentioned above, once the context of your scene has been set (by opening or saving a scene), more apps appear under the engine, such as:

Snapshot: Opens the Snapshot dialog to create a quick backup of the current scene. Enter a description, click inside the Take a Snapshot area, then click the Create Snapshot button. Once the snapshot is created, a Success! message should appear. Either view your snapshot history or click Close. 

Snapshot dialog
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunSnapshot.png)

*File Save dialog ([tk-multi-workfiles2](https://github.com/shotgunsoftware/tk-multi-workfiles2/wiki/Documentation))*
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunFileSave.png)

*Shotgun's Publish dialog*
Publish: Opens the Publish dialog for publishing the file to Shotgun, which can then be used by artists downstream. For more information, see The Publisher. 
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunPublish.png)



Load: Opens the Content Loader app, along with instructional slides explaining how it works. For more information, see The Loader. 

Shotgun's Loader

Scene Breakdown: Opens the Breakdown dialog, which displays a list of referenced (WREF References) content, along with what in the scene is out-of-date. Select one or more items and click Update Selected to switch and use the latest version of the content. For more information, see Scene Breakdown.

Shotgun's Breakdown dialog

Scene Snapshot: Contains the following apps:

Snapshot: (Same as the Snapshot app mentioned above) Opens the Snapshot dialog to create a quick backup of the current scene. Enter a description, click inside the Take a Snapshot area, then click the Create Snapshot button. Once the snapshot is created, a Success! message should appear. Either view your snapshot history or click Close. 

Snapshot History: Opens the Snapshot History dialog to view a list of all snapshots of the current open file. To return to a previous version, select it, then click Restore. To create a snapshot, click New Snapshot. When finished, click Close. 

Tip: Another way to access the Snapshot History app is to click the View Snapshot History button from the Snapshot dialog.


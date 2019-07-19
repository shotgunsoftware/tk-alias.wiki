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
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunOtherApps.png)


## File Open and Save ([tk-multi-workfiles2](https://github.com/shotgunsoftware/tk-multi-workfiles2/wiki/Documentation))

Use the My Tasks and Assets tabs to see all your assigned tasks and browse for assets. To the right, use these tabs to view all files, working or published files associated with what is selected to the left.
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunFileOpen.png)

![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunFileSave.png)


Shotgun Panel: Opens the Shotgun Panel, which is a small and lightweight window for accessing all information stored in Shotgun related to your current project, without ever leaving the application you’re working in. Easily access task information, the activity stream, notes, tasks, versions, and published files from Shotgun. Review versions sent by teammates, reply to notes, create new tasks, and search the Shotgun site. 




As mentioned above, once the context of your scene has been set (by opening or saving a scene), more apps appear under the engine, such as:

Snapshot: Opens the Snapshot dialog to create a quick backup of the current scene. Enter a description, click inside the Take a Snapshot area, then click the Create Snapshot button. Once the snapshot is created, a Success! message should appear. Either view your snapshot history or click Close. 

## Snapshot ([tk-multi-snapshot](https://github.com/shotgunsoftware/tk-multi-snapshot))
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunSnapshot.png)



## Publish (tk-multi-publish2)
Publish: Opens the Publish dialog for publishing the file to Shotgun, which can then be used by artists downstream. For more information, see The Publisher. 
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunPublish.png)


## Loader ([https://github.com/shotgunsoftware/tk-multi-loader2](tk-multi-loader2))
Load: Opens the Content Loader app, along with instructional slides explaining how it works. For more information, see The Loader. 
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunLoader.png)

## Scene Breakdown
Scene Breakdown: Opens the Breakdown dialog, which displays a list of referenced (WREF References) content, along with what in the scene is out-of-date. Select one or more items and click Update Selected to switch and use the latest version of the content. For more information, see Scene Breakdown.
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunBreakdown.png)


Scene Snapshot: Contains the following apps:

Snapshot: (Same as the Snapshot app mentioned above) Opens the Snapshot dialog to create a quick backup of the current scene. Enter a description, click inside the Take a Snapshot area, then click the Create Snapshot button. Once the snapshot is created, a Success! message should appear. Either view your snapshot history or click Close. 

Snapshot History: Opens the Snapshot History dialog to view a list of all snapshots of the current open file. To return to a previous version, select it, then click Restore. To create a snapshot, click New Snapshot. When finished, click Close. 

Tip: Another way to access the Snapshot History app is to click the View Snapshot History button from the Snapshot dialog.


The Flow Production Tracking (FPTR) engine for Alias contains a standard platform for integrating FPTR Apps into Alias.
It is lightweight and straight forward and adds a Flow Production Tracking menu to the Alias main menu bar.

# Developer Documentation


## Porting to tk-alias v3.x.x from v2.x.x

Starting in tk-alias v3.0.0, the Toolkit Framework for Alias [tk-framework-alias](https://github.com/shotgunsoftware/tk-framework-alias) is required. The framework now manages the Alias Plugin and Alias Python API module files for all the supported Alias versions. Starting in Toolkit configs [v1.6.0](https://github.com/shotgunsoftware/tk-config-default2/blob/e9d2c282d06b6d658a36b3b897fe4aec19e6bc44/env/includes/frameworks.yml#L28-L32), the tk-framework-alias is included.


### Importing the Alias Python API

In v2.x.x the Alias Python API can be accessed directly by importing the `alias_api` module:

```
import alias_api
```

In v3.x.x this is still possible, though it is strongly encouraged to instead access the Alias Python API through the tk-alias engine property [alias_py](https://github.com/shotgunsoftware/tk-alias/blob/d6a699a03dfe9f3bf9e9c9a5eff91240471a8822/engine.py#L174-L182):

```
# Get the Alias engine object
import sgtk
tk_alias_engine = sgtk.platform.current_engine()

# Access the Alias Python API through the engine property `alias_py`
# NOTE: tk-alias engine must be started and initialized for alias_py property to be available
alias_api = tk_alias_engine.alias_py
```

_Note: These instructions assume Alias has been launched from Flow Production Tracking Desktop, which will load the Alias [plugin](https://github.com/shotgunsoftware/tk-framework-alias/tree/develop/dist/Alias) from tk-framework-alias, and tk-alias will then be bootstrapped by the framework. If attempting to bootstrap tk-alias in your custom workflows (without Flow Production Tracking Desktop), refer to how the framework bootstraps the engine [here](https://github.com/shotgunsoftware/tk-framework-alias/blob/develop/python/tk_framework_alias_utils/plugin_bootstrap.py). If attempting to import the Alias Python API module (alias_api.pyd or alias_api_om.pyd) directly, this is not encouraged, and the additional AliasPy modules will not be available. If it is necessary to import the Alias Python API directly, the modules have moved to [tk-framework-alias](https://github.com/shotgunsoftware/tk-framework-alias/tree/develop/dist/Alias)_. You will need to update your `PYTHONPATH` and system path to point to the module's new path.


### Accessing AliasPy utility modules

In v2.x.x the AliasPy utility modules can be accessed directly by importing from the `alias_py` module:

```
import alias_py.utils
import alias_py.dag_node
import alias_py.layer
```

In v3.x.x this is no longer possible. The AliasPy utility modules must be accessed through the Alias engine property `alias_py`:
```
import sgtk
tk_alias_engine = sgtk.platform.current_engine()

alias_api = tk_alias_engine.alias_py

# Previous `alias_py` attributes arenow accessed using `engine.alias_py.py_<attr_name>`
utils_module = alias_api.py_utils
dag_node_module = alias_api.py_dag_node
layer_module = alias_api.py_layer
```


### Update to AlStatusCode enum class

In v2.x.x the Alias Python API status code numerical values can be retrieved by:

```
if int(alias_api.AlStatusCode.Success) == 0:
    print("Success!")
```

In v3.x.x this code must be updated to use the `value` attribute to retrieve the numerical value:

```
if alias_api.AlStatusCode.Success.value == 0:
    print("Success!")

# Or check the status by name now
if alias_api.AlStatusCode.Success.name == "Success":
    print("Success!")
```


# Working with tk-alias

This FPTR integration supports the Alias application family (Concept, Surface, and AutoStudio).

When the FPTR engine for Alias starts, a Flow Production Tracking menu (the Alias engine) is added to the menu bar.
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunOtherApps.png)

### File Open and Save

Use the My Tasks and Assets tabs to see all your assigned tasks and browse for assets. To the right, use these tabs to view all files, working or published files associated with what is selected to the left.

![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunFileOpen.png)

![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunFileSave.png)


### Snapshot
Snapshot: Opens the Snapshot dialog to create a quick backup of the current scene. 
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunSnapshot.png)


### Publish
Publish: Opens the Publish dialog for publishing the file to FPTR, which can then be used by artists downstream. For more information, see [Publishing in Alias](https://github.com/shotgunsoftware/tk-alias/wiki/Publishing). 
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunPublish.png)


### Loader
Loader: Opens the Content Loader app, allowing you to load data into Alias. For more information see [Loading in Alias](https://github.com/shotgunsoftware/tk-alias/wiki/Loading)
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunLoader.png)

### Scene Breakdown
Scene Breakdown: Opens the Breakdown dialog, which displays a list of referenced (WREF References) content, along with what in the scene is out-of-date. Select one or more items and click Update Selected to switch and use the latest version of the content. For more information see [Scene Breakdown in Alias](https://github.com/shotgunsoftware/tk-alias/wiki/Scene-Breakdown)
![](https://help.autodesk.com/cloudhelp/2020/ENU/Alias-Shotgun/images/ShotgunBreakdown.png)
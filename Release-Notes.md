Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v2.0.4

**Fixed Bugs**

- Fixed backwards compatibility for Alias Shotgun Plugin

# v2.0.3

**Fixed Bugs**

- Context lost after loading a file in a newly created file.

- Fix the way we get the translator path for backward compatibility.

- Alias doesn't show thumbnails and won't open in create.

- Add start_version_control publish plugin to Alias engine.

**Improvements**

- Remove old translation plugins.

- Make translation plugin just one.

- Do not use the alias_translator_dir setting anymore.

- Get command line for translations into a single plugin to be used in standalone publish 2 plugin.

- Clean Loader hook for Alias.

- Clean Hook and be sure the basic actions are added in Shotgun Panel (Set Task in Progress, Assign myself to Task).

# v2.0.2

**Improvements:**

- Move the collector logic from tk-config to tk-alias engine
- Create the publish2 plugins for tk-config-basic

**Fixed bugs:**

- Fixed a bug related with context switching when user wanted to save a file outside Shotgun.

# v2.0.1

- Fixed a bug in the menu where snapshot and snapshot history were launching the same app.

- Fixed a bug with the plugin in fresh installations. This was ocurring when a python 2.7.X is not installed on the machine or the PATH environment variable doesn't contain a python executable folder.

# v2.0.0

**Whats New:**

With this major release we have added a new communication framework to improve the overall speed and resiliency between Alias and Shotgun. We have also addressed some cleanup and consistency with the rest of toolkit and fixed some customer bugs.

**Features/Polish:**
* Replaced Alias communication protocol with Shotgun using pybind11 library
* Remove dependency of tk-framework-atf
* Make tk-framework-locking an optional dependency
* Change hooks from tk-multi-breakdown, tk-multi-loader2, tk-multi-snapshot, tk-multi-workfiles2 and tk-multi-shotgunpanel to match existing Shotgun tk-default-config2 hook structure
* Removed the about app and created software_credits files in each app/engine/framework repo
* Cleanup messages in Publish logs while in DEBUG mode
* Add sg_uploaded_movie for each Version created from Alias Publish
* Modified WREF Publish Description in Publish hooks
* Remove "Screening Room..." options in Alias
* Improve Publish Hooks to support when publishing to a permission restricted directory
* Remove "Import into a New Scene" action in tk-multi-loader2
* Linked Task to Notes when publishing annotations and variants from Alias
* Improved popup notification when loading in files from the Loader

**Fixed Bugs:**

* Fixed some bugs related with the locking framework:
    * Unable to save file to Shotgun after publishing 
    * Opening a file in Alias fails if using default file_usage_hook
* Failed to Publish file with external references
* Failed to publish file with variants
* Failed to save file with external references
* Alias Alternatives don't update when updating a reference using the Scene Breakdown app
* Redraw Alias viewport when a "Scene Breakdown Update Selected" completes to show the changes


# v1.0.1
First release of Alias engine.


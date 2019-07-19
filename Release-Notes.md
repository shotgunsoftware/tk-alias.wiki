Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v2.0.0

**Whats New:**

With this major release we have added a new communication framework to improve the overall speed and resiliency between Alias and Shotgun. We have also addressed some cleanup and consistency with the rest of toolkit and fixed some customer bugs.

**Features/Polish:**
* Replaced Alias communication protocol with Shotgun using pybind11 a library very simiilar to boost:
* Remove dependency of tk-framework-atf
* Make tk-framework-locking an optional dependency
* Change hooks from tk-multi-breakdown, tk-multi-loader2, tk-multi-snapshot, tk-multi-workfiles2 and tk-multi-shotgunpanel to match existing Shotgun tk-default-config2 hook structure
* Removed the about app and created software_credits files in each app/engine/framework:
* Cleanup confusing messages in logs in DEBUG mode while using Alias Publish
* Publisher lists one item five times
* Add sg_uploaded_movie for each Version from Publisher via Alias & VRED
* Modified WREF Publish Description in Publish hooks
* Remove "Screening Room..." options in Alias
* Publish Hooks do not work when publishing to permission restricted directory
* Remove "Import into a New Scene" action in tk-multi-loader2 [SHOT-3010]
* Added Task to Shotgun Notes when publishing annotations and variants from Alias

**Fixed Bugs:**

* Fixed some bugs related with the locking framework:
* Unable to save file to Shotgun after publishing 
* Opening a file in Alias fails if using default file_usage_hook
* Failed to Publish file with external references
* Failed to publish file with variants
* Failed to save file with external references
* Alias alternatives don't update when using the Breakdown app
* Redraw Alias viewport when a "Scene Breakdown Update Selected" completes to show the changes



Avoid multiple popups for notification in loader2 [SHOT-2959]
# v1.0.1
First release of Alias engine.


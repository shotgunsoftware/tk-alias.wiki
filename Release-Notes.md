Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v2.0.0
Summary:

Details:
Removed internal dependencies:

Remove dependency of tk-framework-atf
Make tk-framework-locking an optional dependency

Fixed some bugs related with the locking framework:
Unable to save file to Shotgun after publishing 
Opening a file in Alias fails if using default file_usage_hook
Replaced Alias communication protocol with Shotgun using pybind11 a library very simiilar to boost:

We need to implement a new alias engine and alias plugin in order to improve the current communication protocol [SHOT-2763]
Implemented some minor features:

Add menu separators [SHOT-2947]
Change tk-multi-breakdown hooks to Shotgun Default2 structure in Alias and VRED [SHOT-2935]
Remove tk-multi-locking app [SHOT-2829]
Change tk-multi-loader2 hooks to Shotgun Default2 structure in Alias and VRED [SHOT-2934]
Change tk-multi-snapshot hooks to Shotgun Default2 structure in Alias and VRED [SHOT-2933]
Change tk-multi-workfiles2 hooks to Shotgun Default2 structure in Alias and VRED [SHOT-2932]
Change tk-multi-shotgunpanel hooks to Shotgun Default2 structure in Alias and VRED [SHOT-2931]
Removed the about app and created software_credits files in each app/engine/framework:

Remove multiabout app and put the credits in the engines/apps/frameworks [SHOT-3026]
Fixed some issues and made some improvements regarding publishing:

Failed to publish file with external references [SHOT-3033]
Failed to publish file with variants [SHOT-2032]
Failed to save file with external references [SHOT-3027]
Added context task to notes when publishing annotations and variants [SHOT-2978]
Alias Publish in DEBUG mode misleading messages [SHOT-2907]
Publisher lists one item five times [SHOT-2903]
Add sg_uploaded_movie for each Version from Publisher via Alias & VRED [SHOT-2913]
Move tk-alias panel hook to a sub-folder [SHOT-2926]
Modify WREF Publish Description [SHOT-2901]
Remove "Screening Room..." options in Alias [SHOT-2898]
Publish Hooks do not work when publishing to permission restricted directory [SHOT-2737]
Remove the custom action Import into a New Scene from shotgunpanel and loader:

Remove "Import into a New Scene" action in tk-multi-loader2 [SHOT-3010]
Fixed some issues and made some improvements regarding updating the scene:

Redraw Alias viewport when Scene Breakdown Update selected [SHOT-2954]
Alias alternatives don't update when using the Breakdown app [SHOT-2757]
Fixed some issues and made some improvements regarding loading files

Avoid multiple popups for notification in loader2 [SHOT-2959]
# v1.0.1
First release of Alias engine.


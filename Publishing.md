_NOTE: This document will cover the specifics to Alias. For all Publisher related content, see the [official docs](https://developer.shotgunsoftware.com/tk-multi-publish2/)._


# Publish Summary:
Publishing your work in Shotgun enables teams to share their latest files with each other through an organised and automated process.

# Basic Config

The Basic Config is the default Shotgun integrations. There is no setup required to use the Basic config. 
When you want to Publish a file in Alias, select the "Shotgun" menu, "Publish". With the Publish dialog open, you will now see 2 publish options (officially called publish plugins). These options are standard across all Shotgun integrations. Please click on them to see more info. 

## Begin File Versioning
Begin File Versioning adds a version number to the file name

## Publish to Shotgun 
Publish to Shotgun creates a Published File in Shotgun with a reference to this file current path on disc. 

![Alias - Basic Publish Plugins](https://user-images.githubusercontent.com/17154745/80637706-70de4e00-8a2d-11ea-9a2a-79da825864ee.jpg)




# Advanced Config

If you have run the "Advanced Project Setup" or have a default2 config setup with "Pipeline Configurations", you will have more Publish options. 

## Publish to Shotgun
Publish to Shotgun creates a Published File entry in Shotgun with a reference to this file's current path on disc. 

## Publish Translations to Shotgun 
 Publish Translations to Shotgun by selecting a translation format you would also like to create a Published File for. These translated files will be linked in Shotgun with the original Alias file. The translation will use the current Alias settings for that format.

![Alias - Advanced Publish Options](https://user-images.githubusercontent.com/17154745/80640103-f6173200-8a30-11ea-8a57-8cef693ca305.jpg)

## Publishing Locator Annotations
If you use Alias' Locator Annotation tool to create text notes on curves or surfaces, you can use the Shotgun publish plugin **"Publish Annotations to Shotgun"**. Selecting this option will Publish your Alias file along with each Annotation added to Shotgun as a Note, and linked directly to the Published File. This makes it extremely easy to get all of your notes out of Alias and provide a to do list for the modeller to address.
![image](https://user-images.githubusercontent.com/17154745/80832592-ef1c2b00-8bba-11ea-87a0-5649ba9187af.png)
Result in Shotgun:
![image](https://user-images.githubusercontent.com/17154745/80835292-7324e180-8bc0-11ea-8df3-dfb804b34e5b.png)

## Publishing Variant Captures / Bookmarks
If you use Alias' Paint Tools to markup or annotate over your model, you can use the Shotgun publish plugin **"Publish Variants to Shotgun"**. Selecting this option will Publish your Alias file along with each Variant capture (also known as bookmarks) and will publish the image to Shotgun as a Note. This makes it extremely easy to review models inside of Alias and capture all of your notes as individual items for the modelling team to address. 
![image](https://user-images.githubusercontent.com/17154745/80833282-37881880-8bbc-11ea-90ef-06d366c5a7c0.png)
Result in Shotgun:
![image](https://user-images.githubusercontent.com/17154745/80835031-f4c83f80-8bbf-11ea-97d0-5e482e3df952.png)

***

_If you do not see either the Annotations or Variants Publish Plugins, please verify your configuration [here](https://github.com/shotgunsoftware/tk-alias/wiki/Configuration-Updates#add-variants-and--or-annotations-publish-plugins)_
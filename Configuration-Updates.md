Sometimes we add new features to Toolkit Engines, Apps or Frameworks, that need some changes to your configuration before you can use them. If a release contains this kind of feature, this page will give you detailed directions so you can make it work.

> Note: This will not apply to Basic Configs (Zero config) as they are always up to date. Also, if you use an Advanced config without "taking over" or customizing it, you can just start a new advanced configuration and all of the functionality will be available. 


# v2.0.6
**Integrate Alias 2020.2 "Import as Reference" functionality to Alias Loader**

1. Add a template (+ template key) to store the reference files (templates.yml)
    * [templates.yml code reference](https://github.com/shotgunsoftware/tk-config-default2/blob/d9f7f4b5c8aaf8fe5a6d202cc3955624bc7cbeaf/core/templates.yml#L143)

     ![image](https://user-images.githubusercontent.com/17154745/86828393-31516500-c061-11ea-8402-947a49b4c39f.png)

    * [templates.yml Code Reference](https://github.com/shotgunsoftware/tk-config-default2/blob/d9f7f4b5c8aaf8fe5a6d202cc3955624bc7cbeaf/core/templates.yml#L645)

     ![image](https://user-images.githubusercontent.com/17154745/86828265-f8b18b80-c060-11ea-9d61-1efa5fafe594.png)


2. Add this template to the tk-alias configuration (tk-alias.yml settings)
    * [tk-alias.yml settings code reference](https://github.com/shotgunsoftware/tk-config-default2/blob/d9f7f4b5c8aaf8fe5a6d202cc3955624bc7cbeaf/env/includes/settings/tk-alias.yml#L52)

     ![image](https://user-images.githubusercontent.com/17154745/86828513-57770500-c061-11ea-8dd3-4d82048f6c36.png)

3. Modify the tk-multi-loader2 configuration to add the "import_as_reference" action (tk-multi-loader2.yml) settings
    * [tk-multi-loader2 settings code reference](https://github.com/shotgunsoftware/tk-config-default2/blob/d9f7f4b5c8aaf8fe5a6d202cc3955624bc7cbeaf/env/includes/settings/tk-multi-loader2.yml#L320)

     ![image](https://user-images.githubusercontent.com/17154745/86828650-842b1c80-c061-11ea-9d32-3ddc47f96f39.png)

***

## **Add Variants and / or Annotations Publish Plugins**

1. Declare the Publish Plugins in your tk-multi-publish2.yml file in your configuration
    * [tk-multi-publish2 settings code reference](https://github.com/shotgunsoftware/tk-config-default2/blob/a8a1320cc66fb48c0f5c326753bf4d53e1281b01/env/includes/settings/tk-multi-publish2.yml#L526-L531)

     ![image](https://user-images.githubusercontent.com/43424110/87691954-2ed5c600-c759-11ea-9c7e-b6aea5fc8ced.png)
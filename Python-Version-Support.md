# Important

**2023-Feb-13**

With the release of v1.8.0 of ShotGrid Desktop, the Alias Engine will not run by default without customization. Please remain on v1.7.3 of ShotGrid Desktop until this issue is resolved.

***

With the release of v2.1.5 of the Alias ShotGrid toolkit engine, we will stop supporting Python v2.7.x .

Please download v1.7.3 of ShotGrid Desktop to ensure Python 3.7 is used as the default:

https://community.shotgridsoftware.com/t/a-new-version-of-shotgrid-desktop-has-been-released/13877/14

***

## Older Versions

The Alias toolkit engine uses the Python interpreter shipped with Shotgun Desktop, or a _locally installed interpreter (see note.)_

|tk-alias Engine Version | Shotgun Desktop Application Version | Shotgun Desktop Engine Version | Python Interpreter Version |
| ---------------------- | ----------------------------------- | ------------------------------ | -------------------------- |
|  v2.0.5 or older       |  v1.5.8 or older                    |  v2.4.14 or older              | v2.7.x                     |
|  v2.0.6 to v2.1.4      |  v1.6.0 to v1.7.2                   |  v2.5.0 to v2.6.2              | v2.7.x & v3.7.x            |
|  v2.1.5 or newer       |  v1.7.3 or newer                    |  v2.6.3 or newer               | v3.7.x                     |

Tested locally installed Python Interpreters: v3.7.4

***
### Notes

A locally installed interpreter may lead to unexpected behaviour. Please [contact support](https://knowledge.autodesk.com/contact-support) if you would like to use this in your studio environment.
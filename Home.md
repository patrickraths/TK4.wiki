# TK4- (Update 8) running as Docker Container
<img align="right" width="400" src="https://github.com/patrickraths/TK4/assets/43680256/eb6c3c1b-31d5-447f-8421-40d5abfc78a0">
MVS (Multiple Virtual Storage) is the most commonly used Operating System on IBM Mainframe System and has since evolved into z/OS. Version 3.8j of MVS is the last version of MVS that can be run without infringing any license agreements on the [Hercules](https://en.wikipedia.org/wiki/Hercules_(emulator))


kkk
https://wotho.ethz.ch/tk4-/


## Changes to TK4 Update 8
The following changes were applied to the default TK4- Update 8 configuration as available on https://wotho.ethz.ch/tk4-/
- Remove embedded Hercules
- Remove all Windows related startup files
- Remove support to run Hercules in unattended (daemon) mode
- Modifed startup files
- Added support for user defined DASD using docker volume

## Create the TK4- Docker Image

[[Create the TK4 Docker image]]



***



## Running TK4 as container
When running the container, hercules, the mainframe System/370 emulator, will be started, configured to run MVS 3.8j, and an IPL of TK4- is performed. Once MVS has started, it can be accessed using a TN3270 emulator using port 3270. The Hercules console can be access by connecting to <http://localhost:8038> using any web browser.

It is recommended to create separate DASDs (**D**irect **A**ccess **S**torage **D**evice) to store data on MVS that is not part of the standard TK4- configuration. While by default all DASD are stored in the directory /opt/tk4/dasd, user created DASD should be placed in **/opt/tk4/dasd.usr** which is configured as docker volume to allow for persistent storage. 

Details on how to create additional DASD and configure MVS to use them can be found in the section **Customizing TK4-**

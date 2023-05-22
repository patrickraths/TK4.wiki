# TK4- (Update 8) running as Docker Container
<img align="right" width="400" src="https://github.com/patrickraths/TK4/assets/43680256/eb6c3c1b-31d5-447f-8421-40d5abfc78a0">
TK4- is an implementation of IBM's <a href="https://en.wikipedia.org/wiki/MVS">OS/VS2 (MVS)</a> Operating System put together by Juergen Winkelman and available for download <a href="https://wotho.ethz.ch/tk4-">here</a>.<br><br> 

- OS/VS2 (MVS), Program-Number 5752-VS2, Release 3.8j, Service Level approx. 8505, is Public Domain
- [SDL-Herclues-390](https://sdl-hercules-390.github.io/html/) (Hyperion) is [OSI Certified Open Source Software](http://www.opensource.org/) licensed under the terms of the [Q Public Licence](https://sdl-hercules-390.github.io/html/herclic.html).

As the current version of TK4- does not support ARMv8 (AARCH64) and the Hercules version used is rather dated, the purpose of this project is to make TK4- available using an up to date version of Hercules and to provide support, initially for ARMv8, but ultimately supporting multiple platforms. To achieve these goals Docker was chosen as a platform.

### Changes to TK4 Update 8
The following changes were applied to the default TK4- Update 8 configuration as available on https://wotho.ethz.ch/tk4-/
- Remove embedded Hercules
- Remove all Windows related startup files
- Remove support to run Hercules in unattended (daemon) mode
- Modifed startup files
- Added support for user defined DASD using docker volume

## TK4- as container
When running the TK4- container, Hercules, the mainframe System/370 emulator is started and configured to run MVS, and the boot process is initiated (IPL). Once TK4- is up and, it can be accessed using any TN3270 emulator using port 3270. The Hercules console can be accessed using any web browser connecting to <http://localhost:8038>.

To allow for persistent storage of data, the container exposes two volumes:
| Volume | Description |
| :---  | :--- |
| tk4_dasd | The DASD (Direct Access Storage Device) that are part of the TK4- default configuration
| tk4_dasd.usr | User defined DASD

The TK4- container is built on the basis of another container that provides the SDL-Hercules-390 runtime environment. For details regarding SDL-Hercules-390 refer to [this Github repository](https://github.com/patrickraths/SDL-Hercules-390). Details on how to build TK4- as a container using this repository can be found [here](https://github.com/patrickraths/TK4/wiki/Creating-the-TK4--Docker-image).

### Building the TK4- Container



### Running TK4 as container
jhkj [Hercules Console](Hercules Console) jnlkj

[[Hercules Console|Hercules Console]]

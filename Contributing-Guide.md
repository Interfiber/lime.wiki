<h1 align="center">lime contributing guide</h1>
<h4 align="center">The entire guide to contributing, and forking lime.</h4>

|Requirement|Notice|
|-:|:-|
|Accessibility API|lime needs access to the Accessibility API in order to perform macro actions such as pressing keys.|
|Root Privileges|If you wish to build the installer for lime it will require root privileges to run the installer.|
|Command Line Knowledge & C Knowledge|lime is written mostly in C, and isnt easy to build if you don't know how to use the commandline. So keep that in mind. |

## Building Guide
To build lime you will need to install xcode, not just the cli tools but the entire xcode application from the app store. Then make sure to agree to the license agreement. Then clone this repo using the git command from below:
```bash
git clone https://github.com/Interfiber/lime.git
```
This will clone the lime repo onto you're local machine. Then to start the build ```cd``` into the cloned folder, and run the following command:
```bash
mkdir bin && make build
```
If you get an error saying the command is not found make sure that you followed the instructions to install xcode above. Apon the command completion a binary will be compiled into ```bin/lime```. If you are running the executable for the first time it will ask for accessibility permissons, note that you will need to give these permissons to you're terminal application not the lime binary. Giving it to the lime binary will be ineffective.

## Packaging guide
If you wish to build the installer you will need to use [pak](https://github.com/Interfiber/pak), after that is installed you can run the following command in the ```installer``` folder(make sure lime is built first):
```bash
mkdir -p payloads/default/bin
cp ../bin/lime payloads/default/bin/lime
cp ../LICENSE payloads/default/LICENSE.txt
pak build
```
Then the installer should be built into the ```build``` folder.
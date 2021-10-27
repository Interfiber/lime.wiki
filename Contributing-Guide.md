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

## Creating Issues
When creating a issue please fill out the template to the best of you're ability, or the issue will be closed. Issues must be descriptive of what the issue is, dont just be like ```My macro isn't working```. If more info is required it will be requested.

## Creating Pull Requests
When creating pull requests you will need to provide a description of what the added code does. All code must follow the style guide(below), and try to keep 3rd party libraries out of the code IF POSSIBLE. If you're code does require a 3rd party library you are also responsible for editing the build scripts to build the librarys into the executable, and adding the git submodule to the repo. If you're pull request gets merged it may take a few days for it to end up in the built version.

## C Style Guide
All of the code should follow this style guide. Expand this as needed
|Style|Explanation|
|-:|:-|
|Lowercase files names|All file names should be lowercase.|
|Snakcase for varibles, functions, and filenames|All filenames, functions, and varibles should use [Snake Case](https://en.wikipedia.org/wiki/Snake_case)|

## Keeping 3rd party libraries out of the code
3rd party libraries can be helpful when developing programs, but to keep the codebase a small as possible, and to prevent users from running into ```Dylib not found``` errors it can help to keep 3rd party libraries out of the code. But if you need them you can use the guide below

### Header Only
Some libraries(like the ini library lime uses) can be installed with only header files. These are ideal because they can be compiled into the program, and they don't require a file to be present on the system.

### Dynamic Libraries
You'll need to find some way to compile these into the executable, I don't know how.
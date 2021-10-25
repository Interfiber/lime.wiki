<h1 align="center">lime installation</h1>
<h4 align="center">The Lime installation guide</h4>

|Requirement|Notice|
|-:|:-|
|Accessibility API|lime needs access to the Accessibility API in order to perform macro actions such as pressing keys.|
|Root Privileges|In order to install from the package lime the installer will ask for you're password because it installs into /opt/lime|
|Command Line Knowledge|lime isn't a full gui application, and macros are defined via ```ini``` files which need to be ran via the command line which may be confusing if you don't know how to use the command line|

## Build From Source
Building from source IS NOT recommended 

## Install with a pkg
Installing via a package installer is the recommended installation method because it will setup everything you need, and it does not require the xcode build tools installed. To install via the package installer visit the [Releases Page](https://github.com/Interfiber/lime/releases) and find the latest stable version, or install the [Test Release](https://github.com/Interfiber/lime/releases/tag/testversion]. Then download the ```Lime.Installer.pkg```. Once downloaded open the file, and go through the installer(this may require root privileges to install).
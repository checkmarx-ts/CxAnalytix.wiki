# Developer Guide to CxAnalytix

To perform development activities, developers must:

* Clone the CxAnalytix repository
* Install the .Net Core SDK

Developers can use an IDE such as VSCode or Visual Studio 2019 to perform development activities.  Each IDE will provide a method to build the code, but a build script has been provided for performing builds if an IDE build is not desired.


## The Build Script

At the root of the repository is the `build.ps1` Powershell script.  This is an ideal method of building if you are mainly interested in getting it running quickly.  Executing `build.ps1` will place the output artifacts under `.\artifacts`.  If the .Net Core SDK is not installed on the machine, it will attempt to build using Docker.  

Please see the [build script](Development-The-Build-Script) documentation for requirements and advanced build options.


## Installing the .Net Core SDK

### Installing on Windows

It is possible to [download](https://dotnet.microsoft.com/download/dotnet-core/3.1) the installer for the .Net Core SDK, or use [the Chocolatey package manager](https://chocolatey.org/install) to perform the install:

```
choco install dotnetcore-sdk
```

Note: you may need to reboot after the install.

### Installing on Linux

Microsoft provides [detailed documentation](https://docs.microsoft.com/en-us/dotnet/core/install/linux) explaining how to install the .Net Core runtime and SDK on various Linux platforms.





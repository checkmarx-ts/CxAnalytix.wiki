# Installing .Net Core

.Net Core Runtime 2.1 is required to execute CxAnalytix. Install using Chocolately:

`choco install dotnetcore-runtime.install --version=2.1.15`

# Command Line Installation

There is no specific installation for the command line.  Execution of the command line can be performed with the following command:

`dotnet CxAnalytixCLI.dll`

# Windows Service Installation

1. Open Powershell or Windows command prompt as administrator.
2. Execute `sc.exe create CxAnalytix binpath="{folder path}\CxAnalytixService.exe"`

The service can be started or stopped from the service control manager.  The service will execute scans periodically while it is running.

### *Before execution can be successful, you must configure the installed application.*

Click [here](Configure) for configuration documentation.


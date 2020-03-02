# CxAnalytix

## What is it?

CxAnalytix, at the current state, is a background process that crawls Checkmarx SAST, SCA (OSA), and Management & Orchestration APIs to obtain data about vulnerabilities.  The data is then flattened into a JSON format with the intent to be forwarded to a data analytics platform for analysis.  Analysis can be performed on the data alone or in aggregate with other sources of data.

## Plan for Future
The current implementation writes the flattened data as JSON to a file.  The files can be tailed and data forwarded to syslog aggregators such as Splunk or any other platform that can use JSON collections of key/value pairs.  The architecture is such that the flattened data is provided as messages to an output implementation, allowing for future implementations for use-cases such as writing to document databases, message queuing, writing in columnar file formats (Parquet, ORC, etc) for Hadoop, etc.

## Supported Platforms

The application is written using C# .Net Core and is therefore executable on Linux or Windows.  Several methods of execution are provided:

* Command Line - A one-shot execution that can be executed on demand.
* Windows Service - A service that can be installed on Windows to automatically start and run in the background when Windows is started.
* Linux Daemon - A Daemon with a systemd service definition to automatically start and run in the background with Linux is started.

Please see the [Workflow](Workflow) documentation for a description of how the program crawls and collects data.

# Quick Start How-Tos

## HowTo: Get a Running Binary

Currently a running binary is obtained from a build.  At some point in the future, a tarball will be provided containing executable artifacts.

TODO: Document how to build

TODO: Document how to install

HowTo: [Configure](Configure) the installed system.


## HowTo: Start Development

TODO: Document how to build

HowTo: [Configure](Configure) the installed system.

TODO: Document how to use in a development environment


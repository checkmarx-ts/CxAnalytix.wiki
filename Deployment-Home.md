# CxAnalytix Deployment Guide

## CxAnalytix Server Requirements

CxAnalytix is recommended to run on a standalone server or as a Docker container.  It can run on the CxSAST manager as it does not tend to have an extremely CPU intensive workload for most scan volumes.  It is not recommended to run it on the CxSAST manager if it can be avoided.

Basic system specification:

* 4GB RAM
* CPU Cores should be 1 more than the configured number of concurrent scan threads (i.e. *number of threads + 1*)
* At least 1TB of space if storing extraction data for 2 weeks or less if you expect < 100 scans every 2 hours

### MongoDB Sizing

If persisting the extracted data in MongoDB, there is not set guide to sizing.  Several variables should be considered in selection of system sizing.

#### Data Retention

Most deployments intend to persist the vulnerability data in perpetuity (or don't have a plan to purge data).  If this is the case, a MongoDB cluster with the ability to expand storage should be considered.  This storage expansion will likely need to consider sharding configurations that can be done as part of the MongoDB server configuration or via [embedding a shard key directly](Configure-CxMongoOutput) in the stored data.  The [Shard Key Cookbook](ShardKeyCookbook) can assist with choosing an appropriate configuration.


## Network Connections

Please view the [connection diagram documentation](Deployment-Connections) for details about required network connections.

## Operational Considerations

* TODO

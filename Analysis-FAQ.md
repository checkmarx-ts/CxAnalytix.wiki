# Frequently Asked Questions Related to Data Analysis

CxAnalytix outputs data related to vulnerabilities as they are detected and remediated over time.  This means it is technically [time-series data](https://en.wikipedia.org/wiki/Time_series).  Time series data, as a basic definition, is periodically recording values that change over time.  Each recorded value can be referred to as a "sample".

This generally causes some confusion as most people are accustomed to analyzing business data that essentially only records the current state of the business (e.g. "Give me a A/R report showing me a list of customers that have outstanding balances, grouping the past-due amounts in 30/60/90 day buckets.")  Most of this data is organized in a relational form that is selected by understanding the relational linkage between multiple entities.  The pre-requisite for extracting meaning from data organized relationally would be to understand which entities are related.

The CxAnalytix data is generally "flat" output (with a few exceptions); this means there is no knowledge required to understand the relationship between entities.  Each record (or "sample") has all values required for the context of the record without needing to understand any relationships between entities.  The technique for deriving meaning from the data is to understand the filtering criteria needed to reduce the data set to show only the data needed for analysis.  Often this filtering is performed as a pipeline starting with the widest filtering criteria sending data through progressively narrower filtering criteria.

## Understanding Sampling Behavior

Performing analysis on vulnerability data requires a bit of knowledge about the circumstances by which data arrives.  Most time series data is collected from sensors that are emitting samples on a somewhat predictable periodic basis; vulnerability data is not collected in the same manner.

### Sample Collection

The first thing to understand is that scans are not necessarily performed with a predictable cadence.  Why is this?

* Scanning code on commit to a repository would require commits to a repository; developers don't always work on code in a particular repository, and they certainly do not have a regular pattern for committing code.
* Scheduled scans may fail or be delayed by lack of scanning resources.
* Ad-hoc scans may be interleaved between scans scheduled on a regular cadence.
* Code that is not under active development may not get scanned regularly.

### Factors for Changing Results

There are several variables that affect how vulnerabilities can change over time.  The most obvious one is that vulnerabilities appear and disappear based on code changes over time.  If this were the only factor that caused changes in detected vulnerabilities, analysis would be easy. Consider:

* Upgrades to the SAST software can increase the coverage of languages, frameworks, APIs, and even coding techniques.  Vulnerability count trends may reflect the level of scan accuracy that product changes introduce in the upgrade.
* Tuning of the Preset, Exclusions, and/or CxQL query can change what is detected in a scan.
* The submitted code can be changed to affect the scan results.
  * In some integration scenarios, it is possible for developers to submit code to exclude files containing vulnerable code. The issue will appear to have been remediated due to a change in the build process that is not detected by static code analysis.
  * Similarly, it is possible to inadvertently submit code that should not be scanned thus increasing the number of results.
* Errors in the management of the code may cause vulnerabilities that were previously fixed to reappear.
* Incremental scan results will likely differ significantly from full scan results.
  



# FAQs

## How do I identify a unique SAST vulnerability across multiple scans?

This would require the use of the [SAST Vulnerability Details](https://github.com/checkmarx-ts/CxAnalytix/wiki/SPEC#sast-vulnerability-details) records.  The samples in this record set contains the flattened path of each vulnerability and would therefore need to be filtered to reduce the number of samples for analysis.  Filtering the samples where `NodeId` is `1` is usually sufficient to reduce the records for this type of analysis.

Most approaches make the wrong assumption that `SimilarityId` can be used to identify each vulnerability uniquely.  This does not work due to:

* Vulnerability paths for files that are copied to different paths will have the same `SimilarityId`.
* Vulnerability paths for files that are scanned in multiple projects will have the same `SimilarityId`.
* Code that is copy/pasted multiple times in the same file may have the same `SimilarityId`.
* Different vulnerabilities with the same start and end node in the data flow path will have the same `SimilarityId`.

Uniquely identifying a vulnerability depends on the specific definition of unique needed for your particular analysis.  This may seem counterintuitive, but this is because it depends on how the SAST system is being used and what the analysis is trying to achieve.  Generating a compound identifier using multiple data components will allow the vulnerability to be uniquely identified.

To understand the selection of the components to select for the compound identifier better, some explanation of the data elements is required.

### Project Identification

Scans are executed under the context of a SAST project.  It is possible that each project represents a branch of the same code repository, each branch representing a snapshot of the state of different parallel development efforts.  `ProjectId` is a unique value for the concatenation of `TeamName` and `ProjectName` as a path.  (e.g. "/CxServer/US/FinancialServices/ShoppingCart_master").

The SAST server treats vulnerabilities with the same `SimilarityId` as a single vulnerability across all projects in the same team.  Setting a vulnerability with the status of **Not Exploitable** in one project, for example, would result in the vulnerability being marked as **Not Exploitable** if the same file (or a copy of it) were scanned in another project on the same team.

### Vulnerability Classification

Since vulnerabilities may have the same start and end node, `SimilarityId` may appear under multiple vulnerability categories.  The category roughly corresponds to the `QueryName`.  Often, the use of `QueryName` as a component in a compound identifier would be sufficient for unique identification since most queries won't report results for the same `QueryName` that appears in a different `QueryGroup` with the same `SimilarityId`.  This is usually the case given the result path is limited to a single language in all nodes of the data flow path.

It is possible, however, to have language agnostic results (such as TruffleHog) that give the same result for the same `QueryName` under each `QueryGroup`.  Using both the `QueryGroup` and `QueryName` as part of the compound identifier would increase the accuracy of the uniqueness.

One caveat is that `QueryGroup` is mainly a composition of `QueryLanguage` and `QuerySeverity`.  Consider:

* The `QuerySeverity` value can be adjusted via CxAudit.  The `QueryGroup` value will not change to reflect the adjusted `QuerySeverity` value.
* The `ResultSeverity` value defaults to the `QuerySeverity` value but can be adjusted on a per-result basis by users of the system.  This is often done to reflect vulnerability remediation priority.  It may be desirable to reflect the new severity level as a different vulnerability once the severity is adjusted.

### Examples of Unique Identifiers

'ProjectId' - potentially duplicates for projects under same team


'TeamName`- potential duplicates for unrelated projects

## How do I detect when an issue was resolved?

remember that it can reappear
reocurring vulnerabilities

## Why do I see duplicate projects in the Project Information data?


## Why do I see that some projects don't get updated in Project Information data?
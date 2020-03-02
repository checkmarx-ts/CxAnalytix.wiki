### Execution Configuration

An example of the execution configuration element is shown below:


```
  <CxAnalyticsService ConcurrentThreads="2" StateDataStoragePath=".\"
                      ProcessPeriodMinutes="120"
                      OutputFactoryClassPath="CxAnalytics.Out.Log4NetOutput.LoggerOutFactory, Log4NetOutput"
                      SASTScanSummaryRecordName="RECORD_SAST_Scan_Summary"
                      SASTScanDetailRecordName="RECORD_SAST_Scan_Detail"
                      SCAScanSummaryRecordName="RECORD_SCA_Scan_Summary"
                      SCAScanDetailRecordName="RECORD_SCA_Scan_Detail"
                      ProjectInfoRecordName="RECORD_Project_Info"
                      PolicyViolationsRecordName="RECORD_Policy_Violations"
                      />
```

Each attribute can be configured as follows:

| Attribute | Description |
| --- | --- |
|ConcurrentThreads|The number of reports that are processed concurrently.|
|StateDataStoragePath| A path to a folder where the state data that is persisted between each scan is stored.|
|ProcessPeriodMinutes| *Ignored by the CxAnalytixCLI.* The number of minutes the service waits between performing scans for new scan results.|
|OutputFactoryClassPath| Currently only supports the value "CxAnalytics.Out.Log4NetOutput.LoggerOutFactory, Log4NetOutput".  Other values will prevent the program from operating.|
|SASTScanSummaryRecordName|Set to the record name for the SAST Scan Summary record as understood by the Output Factory implementation.  This currently matches the name of a Log4Net logger.|
|SASTScanDetailRecordName|Set to the record name for the SAST Scan Detail record as understood by the Output Factory implementation.  This currently matches the name of a Log4Net logger.|
|SCAScanSummaryRecordName|Set to the record name for the  SCA Scan Summary record as understood by the Output Factory implementation.  This currently matches the name of a Log4Net logger.
|SCAScanDetailRecordName|Set to the record name for the SCA Scan Detail record as understood by the Output Factory implementation.  This currently matches the name of a Log4Net logger.
|ProjectInfoRecordName|Set to the record name for the Project Info record as understood by the Output Factory implementation.  This currently matches the name of a Log4Net logger.
|PolicyViolationsRecordName|Set to the record name for the Policy Violations record as understood by the Output Factory implementation.  This currently matches the name of a Log4Net logger.

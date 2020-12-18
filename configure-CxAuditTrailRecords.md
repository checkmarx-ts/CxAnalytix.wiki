# Audit Trail Record Mapping Configuration

### CxAuditTrailRecords

This *optional* configuration element maps audit records to logger definitions or MongoDB collection names when the [CxDB](CxDB) configuration element is configured to connect to the CxSAST database.

Each of the following *optional* attributes can be set to a string value that names the associated logger or collection:

|Attribute Name|Default Value|
|-|-|
|CxDB.accesscontrol.AuditTrail|RECORD_CxDBaccesscontrolAuditTrail|
|CxActivity.dbo.AuditTrail|RECORD_CxActivitydboAuditTrail|
|CxActivity.dbo.Audit_DataRetention|RECORD_CxActivitydboAuditDataRetention|
|CxActivity.dbo.Audit_Logins|RECORD_CxActivitydboAuditLogins|
|CxActivity.dbo.Audit_Presets|RECORD_CxActivitydboAuditPresets|
|CxActivity.dbo.Audit_Projects|RECORD_CxActivitydboAuditProjects|
|CxActivity.dbo.Audit_Queries|RECORD_CxActivitydboAuditQueries|
|CxActivity.dbo.Audit_QueriesActions|RECORD_CxActivitydboAuditQueriesActions|
|CxActivity.dbo.Audit_Reports|RECORD_CxActivitydboAuditReports|
|CxActivity.dbo.Audit_ScanRequests|RECORD_CxActivitydboAuditScanRequests|
|CxActivity.dbo.Audit_Scans|RECORD_CxActivitydboAuditScans|
|CxActivity.dbo.Audit_Users|RECORD_CxActivitydboAuditUsers|


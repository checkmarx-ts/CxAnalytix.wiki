# Audit Record Suppression Configuration


### CxAuditTrailSupressions
This *optional* configuration element allows for zero or more audit trail record outputs to be suppressed from crawls.  Each attribute is optional and can be set to the boolean values `true` to suppress crawling the corresponding audit record. The default value for each attribute is `false`. 

Attributes:

* CxDB.accesscontrol.AuditTrail
* CxActivity.dbo.AuditTrail
* CxActivity.dbo.Audit_DataRetention
* CxActivity.dbo.Audit_Logins
* CxActivity.dbo.Audit_Presets
* CxActivity.dbo.Audit_Projects
* CxActivity.dbo.Audit_Queries
* CxActivity.dbo.Audit_QueriesActions
* CxActivity.dbo.Audit_Reports
* CxActivity.dbo.Audit_ScanRequests
* CxActivity.dbo.Audit_Scans
* CxActivity.dbo.Audit_Users

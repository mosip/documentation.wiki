## FAQ
### What's there in MOSIP and what's not
|Features|Present in MOSIP?|Comments
|---|---|---|
|UIN Generator|Yes||
|Token Generator|Yes||
|Partner Management|Yes|[APIs](https://github.com/mosip/documentation/wiki/Partner-Management-Service-APIs) available.  Portal to be created by SI|
|Device Management|Yes|Admin portal allows managing registered devices. Device registration API is available. Device vendor to provide Device Management Server which takes care of registering devices and Key rotation|
|SMS Notification|Yes|Interface available.  SMS Gateway/service to be provided by SI|
|Email Notification|Yes|Interface available.  SMS Gateway/service to be provided by SI|
|Audit Trail|Yes||
|Technical Help Desk|No||
|Customer Relationship Management|No||
|Backup/Restore Management|No||
|Manual Adjudication|No|APIs available to retrieve data and approve/reject a packet when a Biometric Duplicate is found|
|Manual Verification|No||
|Analytics|No||
|Authentication OTP|Yes||
|Authentication Biometrics|Yes||
|Knowledge Management System|No||
|Payment Gateway|No||
|Card Production|No||
|Card Management|No| Implementation available for sending cards in queue to print and forward to postal system|
|Fraud Management|No||
|Supporting Document Retrieval|No|Registration processor may be customized for the same|
|Token Management at Registration Center|No||
|Registration of Pre-registered/Appointment|Yes|If MOSIP PreReg module is deployed|
|UIN Retrieval (Lost UIN)|Yes||
|Update of Demographic Information|Yes||
|Update of Biometric data|Yes||
|Grievance Reporting|No||
|Lock UIN against Auth|Yes||
|Transaction History Generator|No|Audit logs, DB records, and Resident Services APIs available|
|Enrollment Status/Update|Yes|[Resident Services APIs](https://github.com/mosip/documentation/wiki/Resident-Service-APIs) available.  Portal to be made by SI|
|Payment Gateway|No||
|Mobile/Table Registration App|No||
|Virus Scanner|No|Integration hooks provided. SI to procure and integrate|
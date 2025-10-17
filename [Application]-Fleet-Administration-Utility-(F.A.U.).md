# Overview
Here you can find some basic technical information on the Fleet Administration Utility (also known as F.A.U. or simply "FAU").

# Environments

| Environment | URL | Host | Database | Application Version |
 --- | --- | --- | --- | ---
| Production | http://fau.trimac.com/ | TTSINETPRD |||
|Test|http://fautst.trimac.com/| TTSINETTST |||
|Dev|http://faudev.trimac.com/| TTSINETDEV |SQLAPPDEV3\APPDEV2..FAU|2.1.0|

## Fleet Administration Utility
### Summary
_The Fleet Administration Utility (referred to as "FAU" moving forward) is used for managing various sections of data of our internal Fleet._

### Detailed Overview
_Below is a list of features FAU offers:_
| Feature | Description | References |
--- | --- | ---
| Unit Allocation |||
| Unit Allocation Import |||
| License Renewal Forms |||
| Managing Fleet and Weight Schedules |||
| Managing Unit Data |||
| Viewing Audit History |||
| Managing Integration Data ||TMT, TMW|
| Managing license information |||
| Creating Units |||
| Next Available Unit Number |||

### TMW Reports/Business Utilities
| Name | Description |
--- | ---
| FAU - Manage Code Values ||
| FAU - Unit Allocation Adjustment ||
| FAU - Unit Query ||

# Troubleshooting

| # | Description | Resolution |
--- | --- | ---
| 1 | Failed to update unit allocation when unit identifier is non-numeric. | This is a known bug internal to the application. You can use the "FAU - Unit Allocation Adjustment" business utility to perform this unit allocation. |

## Reference

### Related
* [[Testing] Fleet Administration Utility (F.A.U.)](%5BTesting%5D-Fleet-Administration-Utility-(F.A.U.))
* [Application] TMW Reports
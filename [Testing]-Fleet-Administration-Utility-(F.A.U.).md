## Summary
_Here you will find instructions on how to complete applications testing for the Fleet Administration Utility application. This application has two levels of testing. **Level 1** testing tests the availability of the application and is used for basic testing after an outage. **Level 2** tests data retrieval and is used for changes that directly affect this application._

For application details, see [Fleet Admin Utility (F.A.U.)](%5BApplication%5D-Fleet-Administration-Utility-(F.A.U.)).

| Environment | URL |
 --- | --- 
| Production | http://fau.trimac.com/ |
|Test|http://fautst.trimac.com/|
|Dev|http://faudev.trimac.com/|



## Prerequisites
* You must be connected to the Trimac VPN or VDI.
* You must have permissions to access the application.
* **DO NOT USE HTTPS WHEN CONNECTING. DOING SO WILL CAUSE THE CONNECTION TO FAIL.**

## Steps
#### Level 1 Testing
1. Access the application using the environment URL specified in the summary of this page.

#### Level 2 Testing
2. Hover over the "Units" tab and select "Equipment Master" from the dropdown.
<img width="758" height="295" alt="image" src="https://github.com/user-attachments/assets/6db81159-a29d-48fd-bfdc-c9c8ff2c9b17" />

3. Wait for the page to finish loading - this can take a few minutes.
4. Once page has loaded, start typing a unit number in the "Unit Number" input box and select one.

<img width="437" height="430" alt="image" src="https://github.com/user-attachments/assets/e81cfd07-2120-431d-a2c5-edd19762b436" />


## Result

| Test Level | Steps | Expected Result |
-- | -- | --
| Level 1 | 1 | Application should load and present you with the home screen. |
| Level 2 | 2 through 4 | Unit data should be loaded from the database and displayed on the screen. |

### Level 2 Expected Result
<img width="80%" height="80%" alt="image" src="https://github.com/user-attachments/assets/3d5954bd-b8be-4b4e-b444-92b55910e261" />

## Common Solutions

1) I launched the application but it is not loading (no server error).
> * Make sure you are connected to the VPN or accessing the application using the VDI.
> * Make sure you are not trying to access the application over an SSL connection (not HTTP_**S**_)
> * Make sure the IIS site and application pool is running on the server.

2) I launched the application, but am presented with a server error.
> * Make sure the IIS site and application pool is running on the server.
> * Make sure the associated database is running for the application.

## References
### Related
* [Application Information for FAU](%5BApplication%5D-Fleet-Administration-Utility-(F.A.U.))

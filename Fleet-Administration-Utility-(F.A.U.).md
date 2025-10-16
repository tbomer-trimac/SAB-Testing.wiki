## Summary
_Here you will find instructions on how to complete applications testing for the Fleet Administration Utility application._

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
1. Access the application using the environment URL specified in the summary of this page.
2. Hover over the "Units" tab and select "Equipment Master" from the dropdown.
<img width="758" height="295" alt="image" src="https://github.com/user-attachments/assets/6db81159-a29d-48fd-bfdc-c9c8ff2c9b17" />

3. Wait for the page to finish loading - this can take a few minutes.
4. Once page has loaded, start typing a unit number in the "Unit Number" input box and select one.

<img width="437" height="430" alt="image" src="https://github.com/user-attachments/assets/e81cfd07-2120-431d-a2c5-edd19762b436" />


## Result

| Test Level | Steps | Expected Result |
-- | -- | --
| Level 1 | Step 1 | Application should load and present you with the home screen. |
| Level 2 | Steps 2 through 4 | Unit data should be loaded from the database and displayed on the screen. |

### Level 2 Expected Result
<img width="80%" height="80%" alt="image" src="https://github.com/user-attachments/assets/3d5954bd-b8be-4b4e-b444-92b55910e261" />

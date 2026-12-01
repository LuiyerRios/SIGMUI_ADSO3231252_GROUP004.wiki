## User History

| HISTORY | DESCRIPTION | RESPONSIBLE |
|--------|------------|-------------|
| [HU-000](#hu-000---landing-page) | Landing page | @samuelsct0108-max |
| [HU-001](#hu-001---user-sign-in) | User sign in | @samuelsct0108-max |
| [HU-002](#hu-002---user-sign-up) | User sign up | @samuelsct0108-max |
| [HU-003](#hu-003---display-of-available-areas) | Display of available areas | @LuiyerRiosB_30 |
| [HU-004](#hu-004---start-parking-time) | Start parking time | @jhoansebastiantapasco9-blip |
| [HU-005](#hu-005---parking-time-extension) | Parking time extension | @jhoansebastiantapasco9-blip |
| [HU-006](#hu-006---verification-by-parking-employee) | Verification by parking employee | @Sebas923  |
| [HU-007](#hu-007---digital-fine-generation) | Digital fine generation | @Michael717-dot |
| [HU-008](#hu-008---municipal-administrative-dashboard) | Municipal administrative dashboard | @Michael717-dot |
| [HU-009](#hu-009---forgot-your-password) | Forgot your password |@JuanVillota03|
| [HU-010](#hu-010---administrative-parking-menu) | Administrative Parking Menu |@JuanVillota03|
| [HU-011](#hu-011---help-option-menu) | Help Option Menu |@LuiyerRiosB_30|
| [HU-012](#hu-012---verify-email) | Verify Email |@LuiyerRiosB_30|
| [HU-013](#hu-013---payment-simulation-history-and-receipts) | Payment simulation, history and receipts | @Sebas923 |
| [HU-014](#hu-014---profile-settings) | Driver profile settings and vehicles | @jhoansebastiantapasco9-blip |
| [HU-015](#hu-015---notifications-inbox) | Notifications inbox | @LuiyerRiosB_30 |
| [HU-016](#hu-016---admin-panel-user-and-vehicle-management) | Admin user and vehicle management | @JuanVillota03 |
| [HU-017](#hu-017---admin-payment-history) | Admin payment history and export | @Sebas923 |
| [HU-018](#hu-018---admin-profile-settings) | Admin profile settings | @Michael717-dot |
| [HU-019](#hu-019---zone-rates-and-rules) | Rates by vehicle type, zone rules and preferential spaces | @LuiyerRiosB_30 |
| [HU-020](#hu-020---staff-registration-and-temporary-users) | Staff registration and temporary users | @LuiyerRiosB_30 |
| [HU-021](#hu-021---account-verification-by-email-sms-or-whatsapp) | Account verification by email, SMS or WhatsApp | @LuiyerRiosB_30 |
| [HU-022](#hu-022---home-page-live-parking-map) | Home page live parking map | @LuiyerRiosB_30 |
| [HU-023](#hu-023---expired-vehicles-and-space-release) | Expired vehicles, space release and automatic fine | @LuiyerRiosB_30 |
---

***

## HU-000 - Landing page

| Field | Specification |
| :--- | :--- |
| **Name** | Public Landing Page |
| **Users History** | HU-000 |
| **Description** | As an unauthenticated visitor or driver, I want to view a public landing page with service details, parking zone availability, and an interactive rate simulator, so that I can understand how Tech Parking works and easily navigate to registration or login. |
| **Acceptance criteria** | • The system must display the public landing page without requiring prior authentication.<br>• The page must provide clear call-to-actions (CTAs) to Sign in (`/login`) and Sign up (`/signup`).<br>• The system must include an interactive parking simulator calculating estimated cost, session end time, and reminder notification alerts based on selected duration.<br>• The page must display simulated real-time blue zone occupancy and availability.<br>• The layout must be fully responsive across mobile, tablet, and desktop devices.<br>• The page must outline key benefits comparing traditional physical parking meters with Tech Parking digital management. |
| **Error Cases** | • **System:** If client-side JavaScript fails to load or is disabled in the browser, the page must still display all core information and functional links semantic and accessible.<br>• **User:** If a user inputs a duration in the simulator exceeding the maximum allowed stay, the system must constrain the value to the maximum limit (24 h).<br>• **System:** If an authenticated user accesses the public landing page (`/` or `/home`), the system should redirect them to their designated dashboard according to their role.<br>• **Network:** If external icons or map graphical assets fail to load, the system must display fallback semantic text without breaking the visual grid layout. |
| **Mockups** | <img width="1440" height="3772" alt="tech-parking-home-desktop" src="https://github.com/user-attachments/assets/9b74a6fc-0522-47a4-bdd3-ccac4500e872" /> |
| **Mockups mobile** |<img width="390" height="4092" alt="tech-parking-home-mobile" src="https://github.com/user-attachments/assets/29a6e1a3-9b92-4cda-a34a-065bc26da2ce" /> |
| **Autor** | @samuelsct0108-max |

## HU-001 - User sign in
|Name|User sign in|
--|--
|Users History| HU-001|
|Description|As a driver, I want to log in with my email and password to access my active parking spots.|
|Acceptance criteria|The system must validate credentials,If they are incorrect, display an error message,Allow password recovery,Keep sessions active during continuous use.
|Error Cases|- User: If the user enters an incorrect password 5 times in a row, the system must lock the account for 15 minutes for security reasons.<br>- User: If the email address entered does not exist in the system when attempting to recover a password, display: “There is no account associated with this email address.”<br>- System: If the authentication service does not respond, display: “Error connecting to the security server. Please try again later.”<br>-System: If the session expires due to inactivity but the user attempts to perform an action, the system should redirect them to the login page with the message: “Your sess
|Mockups| <img width="720" alt="HU-001 sign in desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-001-sign-in-desktop.png" /> |
|Mockups mobile| <img width="300" alt="HU-001 sign in mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-001-sign-in-mobile.png" /> |
|Autor | @samuelsct0108-max|

### Review

|Criterio|Comentario|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Esteemed||
|Small||
|Testable||


***

## HU-002 - User sign up
|Name|User sign up|
--|--
|Users History| HU-002|
|Description|As a driver, I want to register in the system with my basic information so that I can use the blue zone service.
|Acceptance criteria|-The user must enter their full name, email address and password. The phone number is optional.<br>-The email address cannot be empty and must be valid.<br>-The password must be at least 8 characters long and include an uppercase letter and a number.<br>-The password confirmation must match the password.<br>-The user must accept the terms and the data policy.<br>-Duplicate email addresses are not allowed.<br>-The password must be stored encrypted and the user is created as a driver.<br>-The system must send an email verification link (HU-012); the user must verify the email before signing in.|
|Error cases|- User: If the email already exists, the system should prevent registration and display: “An account with this email already exists.”<br>- User: If the password does not meet the requirements, display the missing requirement (for example: “Password must include a number.”).<br>- User: If the passwords do not match, display: “Passwords do not match.”<br>- System: If the email delivery service fails, the account is still created and the system displays: “Your account was created, but we could not send the verification email. Sign in to request a new one.”<br>- System: If the database fails during the process, display: “Error connecting to the server. Please try again later.”|
| Mockups | <img width="720" alt="HU-002 sign up desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-002-sign-up-desktop.png" /> |
|Mockups mobile | <img width="300" alt="HU-002 sign up mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-002-sign-up-mobile.png" />|
|Autor | @samuelsct0108-max|

### Review

|Criterion|Comment|
|------|------------|
|Complete||
|Consistent||
|Negotiable||
|valuable||
|esteemed||
|small||
|Testable||


***


***
## HU-003 - Display of available areas
|Name|Display of available areas|
--|--
|Users History| HU-003
|Description|As a driver, I want to see the available blue zones on a map so I can decide where to park.|
|Acceptance criteria|Display map with defined areas, Indicate estimated occupancy (High, Medium, Low), Allow selection of area to view rates, Update availability in real time.|
|Erros cases|-User: If the user has GPS disabled, the system should display a warning: “To view nearby areas, please enable your location” and center the map on a generic point in the city.<br>-System: If the Maps API fails to load, the system should display a message: “The map could not be loaded. Check your internet connection.”<br>-System: If the real-time availability service fails, the zones should be displayed in gray with the message: “Occupancy information temporarily unavailable.”<br>-System: If the user is in an area without Blue Zone coverage, display a marker or warning: “There are no parking zones enabled at your current location.”|
| **Mockups** | <img width="720" alt="HU-003 find a space desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-003-find-a-space-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-003 find a space mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-003-find-a-space-mobile.png" /> |
|Autor |@LuiyerRiosB_30|

### Review

|Criterion|Comment|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Esteemed||
|Small||
|Testable||


***
## HU-004 - Start parking time
Name|Start parking time
-- | --
|Users History| HU-004
Description | As a driver, I want to start the parking time, enter my license plate number, and select the zone to park legally and safely on the street.
Acceptance Criteria – Success Stories |-The license plate field is mandatory <br> -Mandatory selection of the parking zone <br> -Display the amount to be paid per hour or per day <br> -Allow users to choose how long they want to park: 1, 2, 3, 4, 12 or 24 hours (12 h = 75 % of 24 h) <br>-Calculate the amount automatically <br> -Confirm payment automatically <br> -Generate a payment receipt after completing the above steps users will be able to download their receipt in PDF format
Acceptance Criteria – Error Cases | -If the license plate field is empty, display a message stating that the license plate is mandatory <br> - If no zone is selected, display “You must select a parking zone” <br> -If the payment fails, display: “Payment error, please try again” <br> - Do not allow the user to continue if there are empty mandatory fields|
| **Mockups** | <img width="720" alt="HU-004 start parking desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-004-start-parking-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-004 start parking mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-004-start-parking-mobile.png" /> |
|Autor|@Jhoansebastiantapasco-9-blip|

### Review

|Criterion|Comment|
|------|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estimable||
|Small||
|Testable||


***
## HU-005 - Parking time extension
DETAILED HISTORIES |Parking Time Extension 
|------|------------|
|Users History| HU-005
Description | As a driver, I want to extend the parking time before it expires in order to avoid fines.
Acceptance Criteria – Success Stories |-The system must display the “Extend Time” button if the parking session is active <br> -Allow users to add additional time <br> -Recalculate the additional value automatically <br> - Confirm payment before applying the extension <br> -Update the new expiration time correctly
Acceptance
 Criteria – Error Cases |-The extension button will not be available if the parking has already expired <br> -Zone configuration does not allow extensions <br> -Error calculating the additional value <br> -Failure in rate rules <br> - Error connecting to the rate service.
| **Mockups** | <img width="720" alt="HU-005 extend time desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-005-extend-time-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-005 extend time mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-005-extend-time-mobile.png" /> |
|Autor |@Jhoansebastiantapasco-9-blip| 

### Review

|Criterion|Comment|
|------|------------|
Complete || 
Consistent ||
Negotiable ||
Valuable ||
Estimable || 
Small ||
Testable ||


***

## HU-006 - Verification by parking employee
DETAILED HISTORIES | Verification by parking employee
-- | -- 
|Users History| HU-006
Description | As a parking employee (formerly "traffic officer", migration 008), I want to check a vehicle's license plate to verify if it has an active payment
Acceptance Criteria – Success Stories |-The parking employee will entry the license plate number <br> -Display status: Active / Expired / Not registered <br> -Display start and expiration times
Acceptance Criteria – Error Cases |-Error when entering the license plate manually The license plate contains invalid characters. -Empty field Blank spaces at the beginning or end. <br> -Use of special characters not allowed <br> -Connection error when checking status <br> -Internet connection lost Server timeout <br> -Query service unavailable Backend error 500<br> -Error displaying start and end times Dates are not in a valid format Incorrect time zone End date is earlier than start date Date fields are empty
| **Mockups** | <img width="720" alt="HU-006 verify plate desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-006-verify-plate-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-006 verify plate mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-006-verify-plate-mobile.png" /> |
|Autor|@sebas923|

### Review

|Criterion|Comment|
|------|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estimable||
|Small||
|Testable||



***
## HU-007 - Digital fine generation
DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Digital fine generation
|Users History| HU-007
Description | As a parking employee (formerly "traffic officer"), I want to issue a digital ticket when a vehicle is expired, in order to enforce municipal regulations
Acceptance Criteria – Success Stories | -Only allow fines if status is “Expired” <br> -Generate unique violation number <br> -Record date, time, and location <br> -Save fine in system history
Acceptance Criteria – Error Cases | -Attempt to issue a ticket when the status is not “Expired” The vehicle status is Active The status is Unregistered The status is invalid or unrecognized The status changed while the officer was generating the ticket <br> -Error generating unique violation number Failure in numbering service Number collision (duplicate) Database error. <br> -Concurrency issues (two fines at the same time) <br> -Error saving fine to history Database failure Write error History service unavailable Timeout when persisting information
| **Mockups** | <img width="720" alt="HU-007 digital fine desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-007-digital-fine-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-007 digital fine mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-007-digital-fine-mobile.png" /> |
|Autor |@Michael717-dot|

### Review

|Criterion|Comment|
|------|------------|
Complete ||
Consistent || 
Negotiable || 
Valuable || 
Estimable || 
Small || 
Testable || 



***
## HU-008 - Municipal administrative dashboard
|Name|Municipal administrative dashboard|
--|--
|Users History| HU-008
|Description|As a municipal administrator, I want to see occupancy and revenue statistics by area to evaluate the system's performance.|
|Acceptance criteria|- Allow filtering by date, being able to observe the percentage of occupation of ground, medium and high floor.<br>- Export report in PDF or Excel format.|
|Error Cases|-No data exists for the selected period.<br>-Incomplete data on arrivals/departures.<br>-Performance issues Query too heavy Slow or frozen system.|
| **Mockups** | <img width="720" alt="HU-008 admin dashboard desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-008-admin-dashboard-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-008 admin dashboard mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-008-admin-dashboard-mobile.png" /> |
|Autor |@Michael717-dot|

### Review

|Criterion|Comment|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estemed||
|Small||
|Testable||


***
## HU-009 - Forgot your password
|Name|Forgot your password|
--|--
|Users History| HU-009
|Description|If a user forgets their password, they can access the password recovery option. The system will ask for their registered email address and send a verification link or code. The user will then need to verify their identity and can set a new password to regain access to the platform|
|Acceptance criteria|-The system must allow the user to enter their email address<br> -The system must validate if the email is registered <br> -A recovery link or code must be sent to the email<br> -The user must be able to access the link or enter the code<br> -The system must allow the user to create a new password<br> -The new password must meet security requirements<br> -The system must confirm that the password was successfully changed<br>|
|Error Cases|-The entered email is not registered in the system<br> -The user does not correctly complete the email field<br> -The recovery link has expired<br> -The verification code is incorrect<br> -The new password does not meet the required criteria<br> -Failure in sending the recovery email<br>|
| **Mockups** | <img width="720" alt="HU-009 forgot password desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-009-forgot-password-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-009 forgot password mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-009-forgot-password-mobile.png" /> |
|Autor |@JuanVillota03|

### Review

|Criterion|Comment|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estemed||
|Small||
|Testable||

## HU-010 - Administrative Parking Menu

| Name | Administrative Parking Menu |
|------|-----------------------------|
| Users History | HU-010 |
| Description | As an administrator, I want to access an administrative parking menu so that I can manage parking spaces, users, and system settings efficiently within the platform. |
| Acceptance criteria | - The system must allow access only to users with administrator role<br>- The system must display the administrative menu after login<br>- The menu must include options to manage parking spaces<br>- The menu must include options to manage users<br>- The menu must allow viewing parking status (occupied/available)<br>- The system must allow updating parking information<br>- The system must reflect changes in real time or after refresh<br>- The administrator must be able to navigate easily between options |
| Error Cases | - A non-admin user tries to access the administrative menu<br>- The administrative menu fails to load<br>- The system cannot retrieve parking data<br>- Connection or server error occurs<br>- Unauthorized access attempt detected<br>- Changes cannot be saved due to system failure |
| **Mockups** | <img width="720" alt="HU-010 parking zones desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-010-parking-zones-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-010 parking zones mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-010-parking-zones-mobile.png" /> |
| Author |@JuanVillota03|

### Review

| Criterion | Comment |
|----------|---------|
| Complete |
| Consistent | 
| Negotiable | 
| Valuable |
| Estimated |
| Small |
| Testable |

## HU-011 - Help option menu

| Name | Help option menu |
|------|-----------------------------|
| Users History | HU-011 |
| Description | The user selects and clicks the “Help” option, which redirects them to a page where they can submit a report about any issues they're experiencing; they will then receive a response via the in-app inbox. |
| Acceptance criteria | - The system must display a visible “Help” option/button within the application's navigation or menu.<br>-When the user clicks the “Help” option, the system must redirect them to the Help/Support page.<br>- The Help page must include a form or input area where the user can describe and submit their issue/report.<br>- The Help page must include a form or input area where the user can describe and submit their issue/report.<br>- Once submitted, the system must display a confirmation message indicating that the report was sent successfully.<br>- The submitted report must be stored/processed so support staff can review it. <br>- The user must receive the support response through the in-app inbox/message center.<br>-The user must receive the support response through the in-app inbox/message center. |
| Error Cases | - If the user loses connection while submitting a help request, the system must inform the user that the request could not be sent due to connectivity issues.<br>-If the user attempts to access the inbox but support responses cannot be retrieved, the system must notify the user that messages are currently unavailable.<br>- If the Help page cannot be loaded after clicking the Help option, the system must display an error message indicating that the page is temporarily unavailable.<br>- If the report cannot be submitted due to a system/server error, the system must notify the user that the submission failed and prompt them to try again later<br>- If the user enters invalid data in any required field (e.g., unsupported characters or exceeding text limits), the system must display a validation error and prevent submission.<br>- If the user attempts to submit the help form without completing the required fields, the system must display an error message indicating that all mandatory fields must be filled. |
| **Mockups** | <img width="720" alt="HU-011 help desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-011-help-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-011 help mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-011-help-mobile.png" /> |
| Author |@LuiyerRiosB_30|

### Review

| Criterion | Comment |
|----------|---------|
| Complete |
| Consistent | 
| Negotiable | 
| Valuable |
| Estimated |
| Small |
| Testable |

***

## HU-012 - Verify Email

| Name | Verify Email |
|------|-----------------------------|
| Users History | HU-012 |
| Description | As a newly registered driver, I want to confirm my email address through a link sent to my inbox, so that the system knows the account belongs to me and I can use the blue zone service. |
| Acceptance criteria | - After a successful sign up (HU-002), the system must send an email with a unique verification link to the registered address.<br>- The verification link must expire 24 hours after it is sent.<br>- When the user opens a valid link, the system must mark the email as verified and display: “Your email has been verified. You can now sign in.”<br>- Each link can be used only once.<br>- A user whose email is not verified cannot sign in (HU-001); the login page must display: “Please verify your email before signing in.” together with a “Resend verification email” option.<br>- The user must be able to request a new verification email; requesting a new one invalidates the previous link.<br>- The system must allow at most 3 resend requests per hour for the same account. |
| Error Cases | - User: If the link has expired, display: “This verification link has expired.” and offer to send a new one.<br>- User: If the link was already used, display: “This email has already been verified. You can sign in.”<br>- User: If the link is invalid or has been altered, display: “Invalid verification link.”<br>- User: If the user exceeds the resend limit, display: “Too many requests. Please try again in one hour.”<br>- System: If the email delivery service fails, display: “We could not send the verification email. Please try again later.”<br>- System: If the database is not available while verifying, display: “We were unable to verify your email at this time. Please try again in a few minutes.” |
| **Mockups** | <img width="720" alt="HU-012 verify email desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-012-verify-email-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-012 verify email mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-012-verify-email-mobile.png" /> |
| Author | @LuiyerRiosB_30 |

## HU-013 - Payment simulation, history and receipts

| Field | Details |
| :-- | :-- |
| **Name** | Payment simulation, payment history and receipts |
| **Users History** | HU-013 |
| **Description** | As a driver, I want to see the list of my parking payments and download each receipt so that I can keep track of what I have paid. As a Driver, I want to simulate a parking payment and preview the corresponding practice receipt on a single screen, so that I can review the fee breakdown, understand how parking charges are calculated, and practice the payment process with peace of mind without using real money. |
| **Acceptance criteria** | **Payment history and receipts**<br>- The "Payments" option of the driver menu opens the page `/payments`.<br>- The page lists the payments of the logged-in driver only, newest first: date, plate, zone, time purchased (hours/days), amount and receipt number.<br>- Extensions (HU-005) appear as separate rows linked to their parking session.<br>- The driver can filter the list by date range and by plate.<br>- Each row has a "Download receipt" button that downloads the PDF receipt (same format as HU-004).<br>- The page shows the total paid in the selected period.<br><br>**Payment simulation (before paying)**<br>- Simulation Mode Indicators:The view must display a "Simulated payment" badge in the header and a green informational banner stating: "Simulation · No real money — You are practicing; no charge will be made."   Vehicle, Zone, and Time Details:The Payment details card must display the vehicle license plate (e.g., KJT-482), vehicle model and color (e.g., Mazda 3 · White), and the assigned parking zone/space badge (e.g., Zone B · B14).   The Your time card must highlight the total parked duration (e.g., 2 h) and the base hourly rate in Colombian Pesos (COP/h).   The timeframe card must display both the Start and End dates and times (e.g., 20 oct · 09:12 to 20 oct · 11:12).   Simulation Summary Calculation:The Simulation summary card must show the calculation formula (duration × hourly rate), the Subtotal ($5,000 COP), the Simulated load ($1,000 COP), and the Simulated total ($6,000 COP) alongside a reminder that no real money will be moved.   Simulated Receipt Generation:The right panel must render a Simulated receipt card with a SIMULATED header tag, a unique receipt reference code (e.g., TP-0318), a summary list (Vehicle, Zone · space, Duration, Fee, Total, and Date), and a DETAIL box explaining that the charge does not result in actual account activity.   Banking Validity Disclaimer:Below the receipt card, the system must display the legal disclaimer titled "No valid for banking purposes", clarifying that the receipt is strictly for practice and cannot be used as valid proof of payment.   Simulation Confirmation Action:Clicking the "Confirm simulation" button completes the practice flow without executing any real financial charge or bank transaction. |
| **Error Cases** | - **User:** If the driver has no payments, display: "You have no payments yet."<br>- **User:** If the date range is invalid (start after end), display: "The start date must be before the end date."<br>- **System:** If the payments cannot be loaded, display: "Payment history is temporarily unavailable. Please try again later."<br>- **System:** A driver must not be able to see or download another driver's receipt (403).<br><br>**Payment simulation**<br>- Case 1: No Active Parking Session or Missing Simulation DataScenario: The driver navigates to the payment simulation screen without an active parking session or selected vehicle/zone parameters.Expected Behavior: The system displays an empty-state alert prompting the driver to start or select a parking session first and disables the "Confirm simulation" button.Case 2: Invalid Time Range (End Time Earlier Than or Equal to Start Time)Scenario: The session timestamps contain corrupted or invalid values where duration is 0 h or negative.Expected Behavior: The system halts the fee calculation, shows an error message ("Unable to calculate simulated total: invalid parking duration"), and prevents receipt generation.Case 3: Rate or Zone Configuration MissingScenario: The selected parking zone (e.g., Zone B · B14) does not return a valid hourly rate from the database.   Expected Behavior: The system displays a fallback warning in the summary section ("Hourly rate unavailable for the selected zone") and disables the confirmation action until pricing data is reloaded.Case 4: Expired User SessionScenario: The driver's authentication token expires while reviewing the simulation screen before clicking "Confirm simulation".   Expected Behavior: The system intercepts the request and redirects the user to the login view with a session-expired notification.Case 5: Server or Network Failure Upon ConfirmationScenario: A network timeout or server error (HTTP 500) occurs when the user clicks "Confirm simulation".   Expected Behavior: The system keeps the current simulation data on screen and displays an error notification. |
| **Mockups** | <img width="720" alt="HU-013 payments desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-013-payments-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-013 payments mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-013-payments-mobile.png" /> |
| **Autor** | @Sebas923 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

## HU-014 - Profile Settings

| Field | Description |
| :--- | :--- |
| **Name** | Profile Settings |
| **Users History** | HU-014 |
| **Description** | As a registered user of the smart parking system, I want to access a dedicated Settings section in my profile, featuring a clean layout with the "tech parking" sidebar and full-width profile/security panels, so that I can manage my personal details, account security, notification triggers, and smart parking preferences seamlessly without unwanted secondary panels. |
| **Acceptance criteria** | - **Profile & Account Management:** The user can view and edit basic account information (Full Name, Email Address, Phone Number, Recovery Email) and update their account password by validating the current password.<br>- **Sidebar Navigation:** The system displays the standard "tech parking" blue sidebar containing navigation options (*Manage parking zones*, *Manage Users*, *Payment history*, and *Settings*) along with a *Log out* action at the bottom.<br>- **Interface Layout:** The configuration panels (*Profile Settings* and *Security*) are aligned to the exact same full width, removing auxiliary boxes like "Main Components" or color palettes.<br>- **Notification Preferences:** Toggle Push, SMS, or Email notifications for parking time expiration alerts, check-in/check-out confirmations, and real-time availability alerts.<br>- **Smart Parking Preferences:** Set a Favorite Parking Zone or preferred spot type and toggle Automatic Gate Access / License Plate Recognition (LPR) integration. |
| **Error Cases** | - **User:** If an invalid email or phone number format is entered, display inline validation errors, highlighting affected fields and keeping "Save Changes" disabled.<br>- **User:** If current password is incorrect or new password fails security rules during update, reject change and notify user of the specific rule failed.<br>- **System:** If network connection drops during submission, display a toast or alert: "Network Error: Unable to save changes. Please check your connection and try again," preserving form field inputs. |
| **Mockups** | <img width="720" alt="HU-014 settings desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-014-settings-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-014 settings mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-014-settings-mobile.png" /> |
| **Autor** | @jhoansebastiantapasco9-blip |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

## HU-015 - Notifications inbox

| Field | Details |
| :-- | :-- |
| **Name** | Notifications inbox (support replies and parking alerts) |
| **Users History** | HU-015 |
| **Description** | As a driver, I want to receive in-app messages with the replies to my help reports and alerts about my parking time, so that I don't miss important information. |
| **Acceptance criteria** | - The envelope icon of the top bar opens the inbox at `/inbox` and shows a badge with the number of unread messages.<br>- The inbox lists the messages newest first, with title, date and read/unread state.<br>- The administrator can see the help reports at `/admin/help-reports` and reply to them; the reply is saved in `help_reports.response`.<br>- When an administrator replies to a help report (HU-011), the reply appears in the inbox of the user who sent it.<br>- The driver receives an alert 10 minutes before an active parking session expires.<br>- Opening a message marks it as read and updates the badge.<br>- Each alert about a parking session links to the extension page (HU-005). |
| **Error Cases** | - **User:** If there are no messages, display: "Your inbox is empty."<br>- **System:** If the messages cannot be retrieved, display: "Messages are currently unavailable." (HU-011 error case)<br>- **System:** A user must not be able to open another user's message (403). |
| **Mockups** | <img width="720" alt="HU-015 inbox desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-015-inbox-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-015 inbox mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-015-inbox-mobile.png" /> |
| **Autor** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

## HU-016 - Admin Panel User and Vehicle Management

| Field | Details |
| :-- | :-- |
| **Name** | Admin Panel User and Vehicle Management |
| **Users History** | HU-016 |
| **Description** | As an Administrator, I want to view, edit, and delete user accounts across all roles (Admin, Client, Traffic Agent) as well as manage their associated vehicle details (license plate, vehicle type, description), so that I can effectively maintain system security, manage user access levels, and correct user or vehicle information within the smart parking system. |
| **Acceptance criteria** | <br>- **User Directory & Filtering:** Display a paginated list of all users showing Name, Email, Role, Status, and Linked Vehicles, with search/filter options by Name, Email, Role, or License Plate.<br>- **User Editing & Deletion:** The system must allow editing profile information, changing roles, updating account status (Active/Suspended), and deleting any user account across all roles.<br>- **Vehicle Management (Admin Overrides):** Allow viewing, adding, editing, or deleting vehicles linked to any user (License Plate, Vehicle Type, Make/Model/Color, Description), as well as reassigning vehicles to another user. |
| **Error Cases** | - **User:** If an Admin attempts to delete their own account or the sole active super-admin, the system displays: “Cannot delete the active logged-in administrator account or the last remaining Admin.”<br>- **User:** If an Admin enters an email or license plate that already exists, display: “A user with this email or a vehicle with this license plate already exists.”<br>- **System:** If an Admin attempts to delete a Client with an active session or pending balance, prompt a modal: “This user currently has an active parking session or unpaid balance. Deleting this account will terminate the session. Do you wish to proceed?”<br>- **System:** If no role is selected during user creation/edit, display: “Please select a valid user role (Admin, Client, Traffic Agent).”<br>- **System:** If a network failure occurs during bulk/critical action, display: “Action failed due to a network error. No changes were applied. Please try again.” |
| **Mockups** | <img width="720" alt="HU-016 manage users desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-016-manage-users-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-016 manage users mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-016-manage-users-mobile.png" /> |
| **Autor** | @JuanVillota03|

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

## HU-017 - Admin payment history

| Field | Details |
| :-- | :-- |
| **Name** | Admin payment history and export |
| **Users History** | HU-017 |
| **Description** | As an administrator, I want to see all the payments filtered by date, zone and plate and export them, so that I can audit the revenue of the system. |
| **Acceptance criteria** | - The "Payment history" option of the admin menu opens `/admin/payments` (role `admin` only).<br>- The table shows date, receipt number, plate, driver, zone, type (parking or extension) and amount.<br>- The administrator can filter by date range, zone and plate.<br>- The page shows the total revenue and the number of payments for the applied filters.<br>- The administrator can export the filtered result to Excel and PDF.<br>- Results are paginated (25 rows per page). |
| **Error Cases** | - **User:** If no payments match the filters, display: "No payments found for the selected filters."<br>- **User:** If the date range is invalid, display: "The start date must be before the end date."<br>- **System:** A non-admin user receives the 403 page.<br>- **System:** If the query fails or takes too long, display: "The payment history is temporarily unavailable." |
| **Mockups** | <img width="720" alt="HU-017 payment history desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-017-payment-history-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-017 payment history mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-017-payment-history-mobile.png" /> |
| **Autor** | @Sebas923 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

## HU-018 - Admin Profile Settings

| Name | Administrator Account Settings & System Preferences |
| -- | ----------------------|
| **Users History** | HU-018 |
| **Description** | As a registered administrator of the SIGMUI smart parking system, I want to access a dedicated Settings section to manage my account information, security credentials, and administrative preferences, so that I can maintain my account details and customize my administrative experience within the system. |
| **Acceptance criteria** | - **Profile & Account Management:** The administrator can view and edit their Full Name, Email Address, Phone Number, and Primary Address. The system must allow saving changes or canceling the editing process and validate the information before saving.<br>- **Password & Security:** The administrator can change their password by providing their current password, a new password, and confirmation of the new password. The system must verify the current password and validate the new password according to the established security rules.<br>- **Administrative Preferences:** The administrator can configure available personal interface preferences, such as language, if supported by the system. The administrator can save preferences and restore default settings when that option is available. These preferences must not modify other users' permissions or configurations.<br>- **Notification Preferences:** The administrator can enable or disable available email notifications related to administrative account activity and important system events. Only notification categories supported by the system can be configured.<br>- **Save and Cancel Changes:** The system must provide clear Save Changes and Cancel actions. Successful updates must display a confirmation message. Canceling an edit must discard unsaved changes and restore the previously saved values.<br>- **Access Control:** Only authenticated administrators can access the administrator Settings section. Regular users must not be allowed to access this section or modify administrator account preferences. |
| **Error Cases** | - **User:** If an administrator enters an invalid email address, the system must highlight the affected field, display an inline validation message, and disable Save Changes until the error is corrected.<br>- **User:** If an invalid phone number is entered, the system must display an inline validation message and prevent the invalid information from being saved.<br>- **User:** If the current password is incorrect, the system must reject the password change and display an appropriate error message.<br>- **User:** If the new password does not comply with the established security rules, the system must reject the change and explain the applicable validation requirement.<br>- **User:** If the new password and its confirmation do not match, the system must highlight the corresponding fields and prevent submission.<br>- **System:** If a network failure occurs while saving changes, display: “Network Error: Unable to save changes. Please check your connection and try again.” The form must preserve the entered information so the administrator can retry.<br>- **System:** If a regular user attempts to access the administrator Settings section, the system must deny access and redirect the user to an authorized page or display an appropriate access-denied message.<br>- **System:** If the server cannot process a valid submission, the system must display an appropriate error message and preserve unsaved form information whenever possible. |
| **Mockups** | <img width="720" alt="HU-018 admin settings desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-018-admin-settings-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-018 admin settings mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-018-admin-settings-mobile.png" /> |
| **Autor** | @Michael717-dot|

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

## HU-019 - Zone rates and rules

| Field | Details |
| :-- | :-- |
| **Name** | Rates by vehicle type, zone rules and preferential spaces |
| **Users History** | HU-019 |
| **Description** | As an administrator, I want to configure the rates by vehicle type and, for each zone, which vehicles it accepts, its service hours and extension rules, so that I can adapt the service without changing the code. |
| **Acceptance criteria** | - The "Zone rates" option of the admin menu opens `/admin/zones` (role `admin` only).<br>- **Rates by vehicle type** (COP per hour; per day = 10 × hour): bicycle 500, motorcycle 1,200, car 2,400, SUV 5,000, truck 8,000, van and other 3,400. The administrator can edit them; rates must be positive whole numbers.<br>- **Zones by vehicle class:** each zone accepts general vehicles (car, SUV, truck, van, other), motorcycles only or bicycles only. By default zone B is for motorcycles and zone E for bicycles.<br>- Each zone has opening and closing time and whether extensions are allowed.<br>- **Preferential spaces:** the first 3 spaces of every zone are for people with disabilities, pregnant women or people who need special attention. They are shown in blue with a wheelchair icon, require a confirmation and are never auto-assigned.<br>- Changes apply only to new parking sessions; active sessions keep the rate they paid.<br>- After saving, display: "Zone settings updated successfully." or "Vehicle rate updated successfully."<br>- HU-003 shows the rate and the vehicles allowed per zone; HU-004 and HU-005 charge with the rate of the vehicle type and only allow zones that accept that type. |
| **Error Cases** | - **User:** If a rate is empty, zero, negative or not a number, display: "Rates must be positive numbers."<br>- **User:** If the closing time is before the opening time, display: "The closing time must be after the opening time."<br>- **User:** If a vehicle tries to park in a zone that does not accept its type, display: "Zone B is for motorcycles only." (or the message of that zone).<br>- **User:** If a driver picks a preferential space without confirming, display that the space is reserved and ask for the confirmation.<br>- **User:** If a driver tries to start parking in a closed zone, display: "Zone X is closed right now. Service hours: HH:MM – HH:MM."<br>- **System:** A non-admin user receives the 403 page.<br>- **System:** If the changes cannot be saved, display: "Changes cannot be saved due to system failure." |
| **Mockups** | <img width="720" alt="HU-019 zone rates desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-019-zone-rates-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-019 zone rates mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-019-zone-rates-mobile.png" /> |
| **Autor** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

***

## HU-020 - Staff registration and temporary users

| Field | Details |
| :-- | :-- |
| **Name** | Staff registration and temporary users |
| **Users History** | HU-020 |
| **Description** | As an employee, supervisor or administrator, I want to register drivers at the parking lot, either with a full account or as a temporary user, so that people who arrive in a hurry or only once can park without creating an account themselves. |
| **Acceptance criteria** | - The "Register users" option opens `/staff/register` for the roles employee, supervisor and admin (not for drivers).<br>- **Registered account:** full name, email, mobile number, vehicle type and plate. The driver receives a link (valid 48 hours) by email, SMS or WhatsApp to create their own password; staff never see or set it. Using the link verifies the account.<br>- **Temporary user (only at the parking lot):** plate, vehicle type and mobile number, without email or password. Staff can start the parking right away (zone and time: 1–4 h or 1 day, paid on site) and send the receipt by SMS or WhatsApp.<br>- A temporary account turns off by itself when its parking ends, or 24 hours after it was created if no parking was started.<br>- If the same plate comes back as a temporary user, its previous temporary account is reactivated. If that person later signs up, the plate moves to their new account.<br>- Plates are validated by vehicle type (car ABC123, motorcycle ABC12D or ABC123, bicycle serial).<br>- Roles (migration 008): the transit agent is now **employee**; the **supervisor** has part of the admin permissions; the **admin** is the super admin and can only change basic data of other users (not passwords, emails or documents). |
| **Error Cases** | - **User:** If the email already exists, display: "This email is already linked to an account."<br>- **User:** If the plate belongs to a registered user, display: "This plate belongs to a registered user. They can park from their own account."<br>- **User:** If the plate does not match the vehicle type, display: "License plate format not recognized."<br>- **User:** If the mobile number is not valid, display: "Please enter a valid mobile number (for example 300 123 4567)."<br>- **System:** If the activation link cannot be sent, the account is still created and the message tells staff that the user can use "Forgot your password".<br>- **System:** A driver who opens `/staff/register` receives the 403 page. |
| **Mockups** | <img width="720" alt="HU-020 registered account desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-020-register-account-desktop.png" /> <img width="720" alt="HU-020 temporary user desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-020-register-temporary-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-020 registered account mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-020-register-account-mobile.png" /> <img width="300" alt="HU-020 temporary user mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-020-register-temporary-mobile.png" /> |
| **Figma** | [SIGMUI · Mockups new views](https://www.figma.com/design/TYolD4QtRwyPcZQrQX4fR0) |
| **Autor** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

***

## HU-021 - Account verification by email, SMS or WhatsApp

| Field | Details |
| :-- | :-- |
| **Name** | Account verification by email, SMS or WhatsApp |
| **Users History** | HU-021 |
| **Description** | As a driver who just signed up, I want to choose how I receive my verification (email, SMS or WhatsApp) and be taken straight to verify my account, so that I do not have to go back, sign in and look for the verification. |
| **Acceptance criteria** | - After "Create account" the driver is redirected directly to `/verify-account` (no session is started until the account is verified).<br>- The driver chooses **Email**, **SMS** or **WhatsApp**. For SMS and WhatsApp they confirm or type their mobile number (Colombian numbers are sent with +57).<br>- Email and WhatsApp send a link and a 6-digit code (valid 24 hours). SMS uses Twilio Verify and sends a 6-digit code (valid 10 minutes).<br>- The driver can open the link or type the code on the page; "Use another option" and "Send again" are available.<br>- A driver who tries to sign in without verifying is taken to the same verification page.<br>- Each email belongs to only one account: it is stored in lowercase and compared without case.<br>- Without Twilio keys in `.env`, SMS and WhatsApp run in demo mode and the page shows the code (never in production).<br>- If the account is not verified within 24 hours, the registration is deleted automatically (vehicle and links included) and the email and plate are free again. The page and the email warn about it. |
| **Error Cases** | - **User:** If the code is wrong, display: "The code is not correct. You have N attempts left." After 5 wrong attempts: "Too many wrong attempts. Send a new code."<br>- **User:** If the code expired, display: "This code has expired. Send a new one."<br>- **User:** If more than 3 verifications are requested in one hour, display: "Too many requests. Please try again in one hour."<br>- **System:** If the message cannot be sent, display: "We could not send the SMS message. Please try again later or choose another option." |
| **Mockups** | <img width="720" alt="HU-021 choose channel desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-021-verify-account-desktop.png" /> <img width="720" alt="HU-021 enter code desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-021-verify-code-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-021 choose channel mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-021-verify-account-mobile.png" /> <img width="300" alt="HU-021 enter code mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-021-verify-code-mobile.png" /> |
| **Figma** | [SIGMUI · Mockups new views](https://www.figma.com/design/TYolD4QtRwyPcZQrQX4fR0) |
| **Autor** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

***

## HU-022 - Home page live parking map

| Field | Details |
| :-- | :-- |
| **Name** | Home page live parking map (OpenStreetMap) |
| **Users History** | HU-022 |
| **Description** | As a visitor, I want to see a real map with the parking lots of Pereira and Dosquebradas, choose one and how long I will stay, so that I can go straight to sign up and park there. |
| **Acceptance criteria** | - The home page shows a real OpenStreetMap map (Leaflet) with fictitious parking lots in Pereira and Dosquebradas; each one represents a system zone (A–F).<br>- Each marker shows the real free spaces of its zone; the colour shows plenty (green), filling up (orange), full (red) or closed (grey).<br>- Selecting a parking lot shows its name, address, free spaces, allowed vehicles, rate from and service hours.<br>- The visitor chooses the time (1, 2, 3, 4, 12 or 24 hours) and sees the estimated price.<br>- "Park here" opens Sign up (`/signup?zone=B&hours=2`). After verifying the account and signing in, Start parking opens with that zone and time already selected. "Sign in" keeps the same choice.<br>- The search box finds parking lots by name, address or city. |
| **Error Cases** | - **User:** If the parking lot is full or closed, the "Park here" button is disabled and explains why.<br>- **System:** If the availability cannot be loaded, display: "We could not load the parking lots. Please try again in a moment."<br>- **System:** If the map cannot be loaded, display: "The map could not be loaded. Check your internet connection." |
| **Mockups** | <img width="720" alt="HU-022 home map desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-022-home-map-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-022 home map mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-022-home-map-mobile.png" /> |
| **Figma** | [SIGMUI · Mockups new views](https://www.figma.com/design/TYolD4QtRwyPcZQrQX4fR0) |
| **Autor** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

***

## HU-023 - Expired vehicles and space release

| Field | Details |
| :-- | :-- |
| **Name** | Expired vehicles, space release and automatic fine |
| **Users History** | HU-023 |
| **Description** | As a parking employee, I want a space to stay occupied when the paid time ends until I confirm the vehicle left, and the system to fine and flag for removal a vehicle that stays too long, so that no driver is sent to a space that still has a car and abandoned vehicles are handled. |
| **Acceptance criteria** | - While the paid time is running (including **12-hour** and **24-hour** bookings) nothing applies.<br>- When the paid time ends, the space is **not** released automatically: it stays occupied ("Time expired") on every map, so no other driver is sent there.<br>- **Nobody can release the space or remove the vehicle while the paid hours are running.** After the paid time ends, the **employee** releases it with "Vehicle left · Release" (from "Expired vehicles" `/employee/overdue` or "Verify plate" HU-006), and the **supervisor** or **administrator** can mark it as available from the parking map (HU-010). The list shows plate, space, when the paid time ended, how long it has been expired, state and fine.<br>- **24 h 15 min** after the paid time ended, if the space was not released, the system issues the fine automatically (only if the session had no fine yet) and marks the vehicle as **"Remove vehicle"** so the parking lot can take it out. The driver receives a notice in the inbox.<br>- The same plate cannot start a new parking while it still has an expired session that was not released.<br>- Booking times are **1, 2, 3, 4, 12 and 24 hours** (HU-000, HU-004 and HU-020); the home simulator uses the same hours. **12 hours cost 75 % of 24 hours** for every vehicle type (car $18.000, motorcycle $9.000), and paying by hours never costs more than 24 hours.<br>- Data cleanup (HU-021): unverified accounts are deleted after 24 h (48 h if created by staff) and used or expired links/codes after 24 h. Accounts with parking history and temporary users are kept. |
| **Error Cases** | - **User:** If anyone (employee, supervisor or administrator) tries to release a space that is still within its paid time, display: "This space is within its paid time. It can be released only after the paid time ends."<br>- **User:** If the space was already released, display: "This space was already released."<br>- **User:** If the same plate tries to park again without being released, display: "This vehicle is still in A11 with expired time. A parking employee must confirm it left before a new parking can start."<br>- **System:** If the list cannot be loaded, display: "The list of vehicles with expired time could not be loaded. Please try again."<br>- **System:** A driver who tries to release a space receives the 403 page. |
| **Mockups** | <img width="720" alt="HU-023 expired vehicles desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-023-expired-vehicles-desktop.png" /> <img width="720" alt="HU-023 verify plate desktop" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-023-verify-plate-desktop.png" /> |
| **Mockups mobile** | <img width="300" alt="HU-023 expired vehicles mobile" src="https://raw.githubusercontent.com/wiki/LuiyerRios/SIGMUI_ADSO3231252_GROUP004/images/HU-023-expired-vehicles-mobile.png" /> |
| **Autor** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
| :--- | :--- |
| **Complete** | |
| **Consistent** | |
| **Negotiable** | |
| **Valuable** | |
| **Estimated** | |
| **Small** | |
| **Testable** | |

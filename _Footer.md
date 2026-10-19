# HU-015 - Profile Settings

| Field | Description |
| :--- | :--- |
| **Name** | Profile Settings |
| **Users History** | HU-015 |
| **Description** | As a registered user of the smart parking system, I want to access a dedicated Settings section in my profile, featuring a clean layout with the "tech parking" sidebar and full-width profile/security panels, so that I can manage my personal details, account security, notification triggers, and smart parking preferences seamlessly without unwanted secondary panels. |
| **Acceptance criteria** | - **Profile & Account Management:** The user can view and edit basic account information (Full Name, Email Address, Phone Number, Recovery Email) and update their account password by validating the current password.<br>- **Sidebar Navigation:** The system displays the standard "tech parking" blue sidebar containing navigation options (*Manage parking zones*, *Manage Users*, *Payment history*, and *Settings*) along with a *Log out* action at the bottom.<br>- **Interface Layout:** The configuration panels (*Profile Settings* and *Security*) are aligned to the exact same full width, removing auxiliary boxes like "Main Components" or color palettes.<br>- **Notification Preferences:** Toggle Push, SMS, or Email notifications for parking time expiration alerts, check-in/check-out confirmations, and real-time availability alerts.<br>- **Smart Parking Preferences:** Set a Favorite Parking Zone or preferred spot type and toggle Automatic Gate Access / License Plate Recognition (LPR) integration. |
| **Error Cases** | - **User:** If an invalid email or phone number format is entered, display inline validation errors, highlighting affected fields and keeping "Save Changes" disabled.<br>- **User:** If current password is incorrect or new password fails security rules during update, reject change and notify user of the specific rule failed.<br>- **System:** If network connection drops during submission, display a toast or alert: "Network Error: Unable to save changes. Please check your connection and try again," preserving form field inputs. |
| **Mockups** | *[Insert Desktop Mockup image]* |
| **Mockups mobile** | *[Insert Mobile Mockup image]* |
| **Autor** | @jhoansebastiantapasco9-blip |

---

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
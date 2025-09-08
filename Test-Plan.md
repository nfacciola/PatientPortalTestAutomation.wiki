# OpenEMR Patient Portal Test Plan
- This document outlines the manual test cases for validating the functionality, security, and data integrity of the [OpenEMR Patient Portal demo site.](https://demo.openemr.io/openemr/portal)
The plan covers authentication, role-based security, patient profile integrity, appointments, and HIPAA-style negative security tests.
Each test case includes ID, title, preconditions, steps, and expected result.

***
### 1. Authentication

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC01 | Valid Patient Login | Patient account exists in portal | 1. Navigate to https://demo.openemr.io/openemr/portal<br>2. Enter valid patient username & password<br>3. Click Login | Patient dashboard loads with patient’s name and portal navigation menu
TC02 | Invalid Login | None | 1. Navigate to portal<br>2. Enter invalid username or password<br>3. Click Login | Error message displayed: “Invalid username or password”
TC03 | Logout | Patient is logged in | 1. Click Logout button from portal<br>2. Confirm logout | User is redirected to login page

### 2. Profile

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC04 | Demographics Presence | Patient logged in | 1. Login as patient<br>2. Navigate to Profile / Demographics section | Fields like Name, DOB, Phone, Address are visible and not empty
TC05 | DOB Format | Patient logged in | 1. Login as patient<br>2. Navigate to Profile<br>3. Check Date of Birth field | DOB displayed in YYYY-MM-DD format
TC06 | Phone Format | Patient logged in | 1. Login as patient<br>2. Navigate to Profile<br>3. Check Phone Number field | Phone number formatted as (XXX) XXX-XXXX

### 3. Appointments

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC07 | Request Appointment | Patient logged in | 1. Login as patient<br>2. Go to Appointments<br>3. Select provider/date/time<br>4. Submit request | Confirmation message shown
TC08 | Edit Appointment | Appointment previously requested | 1. Login as patient<br>2. Go to Upcoming Appointment<br>3. Change date/time<br>4. Submit request | Confirmation message shown
TC09 | Cancel Appointment | Appointment exists in upcoming list | 1. Login as patient<br>2. Go to Upcoming Appointments<br>3. Cancel appointment | Appointment is removed from the list


### 4. Messaging

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC10 | Messaging – Send Message | Patient logged in | 1. Login as patient<br>2. Navigate to Messages<br>3. Compose and send message | Count of messages sent increments by 1
TC11 | Messaging – View Messages | Patient has messages | 1. Login as patient<br>2. Navigate to Messages | Inbox displays list of messages


### 5. HIPAA / Negative Security

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC12 | HIPAA Negative – Cross Patient Access | Two demo patients exist | 1. Login as Susan Underwood (pid=2)<br>2. Manually change URL/query string to Phils’s ID (pid=1) | Access denied page is shown
TC13 | HIPAA Negative – Admin Page Access | Patient logged in | 1. Login as patient<br>2. Try accessing staff/admin page (e.g. [/interface/login/login.php](https://demo.openemr.io/openemr/interface/main/tabs/main.php?token_main=ppZSxIKA6mKdq4cDl9HyY5tw9PJepXjxFEv0MHUT)) | redirect to login page [https://demo.openemr.io/openemr/interface/login/login.php?site=default]
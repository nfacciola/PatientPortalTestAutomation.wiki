# OpenEMR Patient Portal Test Plan
- This document outlines the manual test cases for validating the functionality, security, and data integrity of the [OpenEMR Patient Portal demo site.](https://demo.openemr.io/openemr/interface/login/login.php?site=default)
The plan covers authentication, role-based security, patient profile integrity, appointments, and HIPAA-style negative security tests.
Each test case includes ID, title, preconditions, steps, and expected result.

***
### 1. Authentication

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC01 | Valid Patient Login | User has valid patient credentials | 1. Go to login page<br>2. Enter patient username/password<br>3. Click Login | Patient Dashboard loads, “Patient Portal” visible
TC02 | Invalid Login | None | 1. Go to login page<br>2. Enter invalid credentials<br>3. Click Login | Error message “Invalid username or password” shown
TC03 | Logout | User logged in as patient | 1. Click Logout<br>2. Confirm logout | User redirected to login page

### 2. Role Security

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC04 | Patient Role Security | Valid patient account | 1. Login as patient<br>2. View available menu options | Only patient menus visible (no Admin/Practice menus)
TC05 | Admin Role Security | Valid admin account | 1. Login as admin<br>2. View available menu options | Admin menus visible (Administration, Users, etc.)

### 3. Patient Profile

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC06 | Profile Demographics – Presence | Valid patient account | 1. Login as patient<br>2. Navigate to “My Profile”<br>3. Open demographics section | Fields (Name, DOB, Phone, Address) are not empty
TC07 | Profile Demographics – DOB Format | Valid patient account | 1. Login as patient<br>2. Navigate to “My Profile”<br>3. Inspect DOB field | DOB displayed in MM/DD/YYYY format
TC08 | Profile Demographics – Phone Format | Valid patient account | 1. Login as patient<br>2. Navigate to “My Profile”<br>3. Inspect Phone field | Phone displayed as (XXX) XXX-XXXX

### 4. Appointments

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC09 | Book Appointment | Valid patient account | 1. Login as patient<br>2. Go to Appointments<br>3. Select provider/date<br>4. Confirm booking | Success message shown
TC10 | Appointment Appears in List | Appointment booked | 1. Login as patient<br>2. Go to “Upcoming Appointments” | Newly booked appointment visible
TC11 | Cancel Appointment | Appointment booked | 1. Login as patient<br>2. Go to “Upcoming Appointments”<br>3. Cancel appointment | Appointment removed from list

### 5. HIPAA / Negative Security

TC ID | Title | Preconditions | Steps | Expected Result
-- | -- | -- | -- | --
TC12 | HIPAA Negative – Cross Patient Access | Two demo patients exist | 1. Login as Patient A<br>2. Manually change URL to Patient B’s ID | Access denied or redirect to error/login page
TC13 | HIPAA Negative – Admin Page Access | Logged in as patient | 1. Login as patient<br>2. Try accessing /interface/main/tabs/main.php | Permission denied or redirect to login
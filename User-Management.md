# Backend User Management
## SCII/00629/2020 MARK-B MUGO
## Program Flow: User Management in SEED  with Firebase

## User Management Documentation
This documentation outlines the user management processes implemented in the SEED system, covering user registration, login, accessing user profiles, and user logout. The system utilizes an Oracle database as well as a shared backend for both the Android app and the web application.
# 1. User Registration
The user registration process involves the following steps:

The Android app presents a registration form to the user.
The user enters their desired credentials (e.g., email, password) and submits the form.
The app validates the form inputs for correctness (e.g., email format, password strength).
Once the inputs are valid, the app sends a registration request to the shared backend.
The shared backend interacts with the Oracle database to securely store the user's credentials.
The backend responds to the app with a success or failure status.
# 2. User Login
The user login process is as follows:

The app displays a login screen where users enter their credentials.
Upon submission, the app sends a login request to the shared backend.
The shared backend verifies the user's credentials by checking the Oracle database.
If the credentials are valid, the backend generates an authentication token.
The backend responds to the app with the authentication token.
# 3. Access User Profile
To access the user's profile information, the following steps are taken:

The user requests their profile data from the app.
The app sends a profile request to the shared backend.
The shared backend retrieves the user's profile details from the Oracle database.
The backend responds to the app with the user's profile information.
# 4. User Logout
The user logout process is straightforward:

The user initiates the logout process through the app.
The app deletes the locally stored authentication token.
Without a valid authentication token, the user will need to re-authenticate for subsequent actions.


## Data Flow / Sequence Diagram for User Management

![NEW](https://github.com/tuk-seed/seed-api-core/assets/60734562/2dc36f92-b08c-4ccb-9b04-c45f6c64f9c5)

## SCII/00629/2020 MARK-B MUGO
## Program Flow: User Management in SEED  with Firebase

### 1. User Registration:
- The Android app presents a registration form to the user.
- The user enters their desired credentials (e.g., email, password) and submits the form.
- The app validates the form inputs for correctness (e.g., email format, password strength).
- Once the inputs are valid, the app sends a registration request to the Firebase Authentication API.
- Firebase Authentication creates a new user account and securely stores the user's credentials.
- The API response is received by the app, confirming the success or failure of the registration process.

### 2. User Login:
- The app displays a login screen where users enter their credentials.
- On submission, the app sends a login request to the Firebase Authentication API.
- Firebase Authentication verifies the user's credentials and generates an authentication token.
- The API response contains the authentication token, which is received by the app.
- The app stores the authentication token securely for future authenticated requests.
- If the login is successful, the user is granted access to the app's authenticated features.

### 3. User Logout:
- The app provides a logout option in the user interface.
- When the user chooses to log out, the app deletes the locally stored authentication token.
- Without the authentication token, the user is no longer considered authenticated by the app.
- Subsequent requests to the app's authenticated features will require re-authentication.

### 4. Accessing User Profile:
- To display the user's profile information, the app sends a request to the Firebase Authentication API, requesting the user's profile details.

## Data Flow / Sequence Diagram for User Management

```plain text
           +---------------------+
           |    User Registration |
           +---------------------+
                      |
                      v
+---------------------+------------------+
|     Android App     |     User         |
+---------------------+------------------+
           |                      |
           v                      |
 Display registration form       |
           |                      |
           v                      |
   Prompt for registration       |
         details                 |
           |                      |
           v                      |
Send HTTP POST request to        |
    /register with user          |
            details               |
           |                      |
           v                      |
   <- User: Provide registration  |
         details                 |
           |                      |
           v                      |
Firebase Authentication API      |
  Respond with HTTP 201 Created  |
     or HTTP 400 Bad Request      |
           |                      |
           v                      |
                                  
                                  
           +---------------------+
           |     User Login      |
           +---------------------+
                      |
                      v
+---------------------+------------------+
|     Android App     |     User         |
+---------------------+------------------+
           |                      |
           v                      |
   Display login screen          |
           |                      |
           v                      |
  Prompt for login credentials   |
           |                      |
           v                      |
Send HTTP POST request to        |
    /login with user credentials |
           |                      |
           v                      |
   <- User: Provide login         |
        credentials               |
           |                      |
           v                      |
Firebase Authentication API      |
  Respond with HTTP 200 OK       |
  and authentication token       |
   or HTTP 401 Unauthorized      |
           |                      |
           v                      |
                                  
                                  
           +---------------------+
           | Access User Profile |
           +---------------------+
                      |
                      v
+---------------------+------------------+
|     Android App     |     User         |
+---------------------+------------------+
           |                      |
           v                      |
Send HTTP GET request to         |
   /user/profile with            |
    authentication token         |
           |                      |
           v                      |
   <- Firebase Authentication API |
        Respond with HTTP 200 OK  |
       and user profile details   |
           |                      |
           v                      |
                                  
                                  
           +---------------------+
           |     User Logout     |
           +---------------------+
                      |
                      v
+---------------------+------------------+
|     Android App     |     User         |
+---------------------+------------------+
           |                      |
           v                      |
Send HTTP POST request to        |
   /logout with authentication   |
            token                 |
           |                      |
           v                      |
   <- Firebase Authentication API |
    Respond with HTTP 200 OK      |
    and logout success message    |
           |                      |
           v                      |


```



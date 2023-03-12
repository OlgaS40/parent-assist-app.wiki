## Scenarios
1. Registration: User enters valid data.
2. Registration: User enters invalid confirm password.
3. Registration: User enters existing email address.
4. Registration: User register via Facebook.
5. Registration: User register via Google.

## Test Plan

**Scenario 1. Registration: User enters valid data.** <br>

**Precondition**: The system is up and running, and the registration functionality is available and accessible to the user.
|Nr.|Steps| Actions | Test data | Expected result | 
|--|------|---------|:------:|-----------------|
|1.| Open the "Sign up" page| User navigates to the http://localhost:4200/ and clicks on the "Sign up"  button. | - | "Sign up" page is open.|
|2.| Fill in registration form with valid data | User fills in the registration form with username, email address, password, confirm password.| username = ParentAssistAppTest; <br>  email address = testparentassist@gmail.com;<br>  password = testparentassist | Valid data has been entered into the form.|
|3.| Submit the form | User submits the form by clicking on the "Sign up" button. | - | The system is processing data, and no error messages are displayed.|
|4.| Registration and activation information | The following message is displayed: <br> Successful signup; <br> Check email for an activation link. | - | The application sends an email to the user's email address with a confirmation link. |
|5.| Email confirmation link | User navigates to email and checks whether an email message with a confirmation link was received.<br> User clicks on the confirmation link to activate his account. | - | The link is active. <br> When the user clicks on the link, he is redirected to the app page. |
|7.| Successful activation | The application confirms the successful activation of the user's account by displaying a message on the screen.| - | The successful activation page is displayed. |
|8.| Login button | User clicks on the Login button and navigates to the login page. | - | The Login page is open.|


**Scenario 2. Registration: User enters invalid confirm password.**

**Precondition**: The system is up and running, and the registration functionality is available and accessible to the user.
|Nr.|Steps| Actions | Test data | Expected result | 
|--|------|---------|:------:|-----------------|
|1.| Open the "Sign up" page| User navigates to the http://localhost:4200/ and clicks on the "Sign up"  button. | - | "Sign up" page is open. |
|2.| Fill in registration form | User fills in username, email address, password, and confirm password different value from password input. | username = ParentAssistAppTest; <br>  email address = testparentassist@gmail.com;<br>  password = test<br> confirm password = Test | Invalid data has been entered into the form.|
|3.| Submit the form | User submits the form by clicking on the "Sign up" button. | -| System submits the form. Error pop-up message appears.|
|4.| Error pop-up message | The application detects invalid password and clears inputs from password and confirm password fields. <br>A pop-up window appears with an error message about the incorrect field and instructions on how to correct it.| - | Press "Ok" button.|

**Scenario 3. Registration: User enters existing email address.**

**Precondition**: The system is up and running, and the registration functionality is available and accessible to the user.
|Nr.|Steps| Actions | Test data | Expected result | 
|--|------|---------|:------:|-----------------|
|1.| Open the "Sign up" page| User navigates to the http://localhost:4200/ and clicks on the "Sign up" button. | - | "Sign up" page is open. |
|2.| Fill in registration form | User fills in the registration form username, email address that is already registered within the app, password, confirm password.| username = test1; <br>  email address = testparentassist@gmail.com;<br>  password = test1<br> confirm password = test1 | Invalid data has been entered into the form.|
|3.| Submit the form | User submits the form by clicking on the "Sign up" button. | - | System submits the form. Error pop-up message appears. |
|4.| Error pop-up message | The application detects that the email address has already been registered and displays an error message in a pop-up window.| -| Press "Ok" button. |

**Scenario 4. Registration: User register via Facebook.**

**Precondition**: The system is up and running, and the registration functionality is available and accessible to the user.
|Nr.|Steps| Actions | Test data | Expected result | 
|--|------|---------|:------:|-----------------|
|1.| Open the "Sign up" page| User navigates to the http://localhost:4200/ and clicks on the "Sign up" button. | - | "Sign up" page is open. |
|2.| Facebook registration button| User clicks on the "Register with Facebook" button. | - | The application redirects the user to the Facebook login page.|
|3.| Enter Facebook login credentials | User enters his Facebook login credentials (email address/phone number and password) and clicks on the "Login" button. | username = testparentassist; <br> password = test. | User is logged in. |
|4.| Authorize application access | Facebook displays a prompt requesting the user's permission to share his basic profile information with the application.<br> User clicks on the "Allow" button. | - | Redirected back to application.|
|5.| Successful registration | The application confirms the successful registration by displaying a message on the screen. | -| The successful registration page is displayed.|
|6.| Login button | User clicks on the Login button and navigates to the login page. | - | User is redirected to Login page.|

**Scenario 5. Registration: User register via Google.**

**Precondition**: The system is up and running, and the registration functionality is available and accessible to the user.
|Nr.|Steps| Actions | Test data | Expected result | 
|--|------|---------|:------:|-----------------|
|1.| Open the "Sign up" page| User navigates to the http://localhost:4200/ and clicks on the "Sign up" button. | - | "Sign up" page is open. |
|2.| Google registration button | User clicks on the "Register with Google" button. | - | The application redirects the user to the Google login page.|
|3.| Enter Google login credentials | User enters the Google login credentials (email address/phone number and password) and clicks on the "Next" button. | email = testparentassist@gmail.com; <br> password = testPl@nPA!. | User is logged in. |
|4.| Authorize application access | Google displays a prompt requesting the user's permission to share his basic profile information with the application.<br> User clicks on the "Allow" button. | - | Redirected back to application.|
|5.| Successful registration | The application confirms the successful registration by displaying a message on the screen. | -| The successful registration page is displayed.|
|6.| Login button | User clicks on the Login button and navigates to the login page. | - | User is redirected to Login page.|
# Tech Stack
* Android - OS.
* Kotlin - Programming language.
* Jetpack Compose - toolkit for building native UI.
* Hilt - DI Framework
* Retrofit/OkHttp3 - Network communication

# Functionalities and features
* **Login:** via username and password / Google / Facebook.
* **Profile:** create parent and child profile.
* **Today:**  activities plan for today.
* **Plan:**  subjects and activities schedule for the current month, broken down by weeks, including required materials and toys, as well as acquired skills and milestones.
* **Activity:** activity description (developed skills, milestones, necesary materials).
* **Milestones:** child milestones dependending on age.
* **Share with relatives:** share profile with others to keep them up to date on child's activities.
* **Payment:** subscription payment.
# Authentication
In token-based authentication, OkHttp interceptor is used to handle network requests, and Retrofit - to simplify the process of making HTTP requests.  
**[AuthInterceptor.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/api/AuthInterceptor.kt)** - adds the Authorization header with the Bearer token to all requests.   
**[TokenManager.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/utils/TokenManager.kt)**- is responsible for securely storing authentication token on an Android device utilizing the Android Keystore system.

# Network Operations
The communication between mobile app and server involves sending HTTP requests and receiving JSON responses.
The Android app sends HTTP request to the server using **OkHttp** and **Retrofit** networking library.  
Interface [AuthAPI.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/api/AuthAPI.kt) implementes endpoints:
* `/api/auth/signin`  
* `/api/auth/signup`  
* `/api/auth/signout`  

**[NetworkModule.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/di/NetworkModule.kt)** is responsible to build Retrofit instances for making network requests, to intercept and add authentication headers to requests, and to create an implementation of the AuthAPI interface.  

# Network connectivity check
Mobile app responds to the change of wi-fi/mobile networks:
* If wi-fi/mobile network goes off a pop-up appears which makes the app unusable;  
* The pop-up has 2 buttons retry/exit;  
![image](https://user-images.githubusercontent.com/83093037/236154954-069bee8d-373d-4e98-8483-4598548db7a6.png)  
* The pop-up disappears by itself as soon as the internet connection appears;  
![image](https://user-images.githubusercontent.com/83093037/236158358-90b79667-aa1d-4dc8-b31b-339945cd30e6.png)

[NetworkMonitor.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/network/NetworkMonitor.kt) is responsible to monitor the network connection status.  
[MainActivity.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/MainActivity.kt) is responsible for pop-up appearance/disappearance in relation to network status.    

# Caching
 The mobile app is caching following data:
* [Authentication token](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/utils/TokenManager.kt) - EncryptedSharedPreferences class is used to securely store and retrieve the token.
* Images - caching mechanisms SharedPreferences is used for storing previously downloaded images (PNG format) locally on the device.

# Tech/Help support
The app has [PopupMenu.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/ui/main/PopupMenu.kt) which allows the users to submit a bug/question or call:   
![image](https://user-images.githubusercontent.com/83093037/236258182-97045fab-c083-4503-b56d-8fa2faff28a5.png)
* [ContactUsScreen.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/ui/main/ContactUsScreen.kt) - provide form to send an email about a bug/question;  
![image](https://user-images.githubusercontent.com/83093037/236257806-f257bda8-2627-4faf-99ce-d3854607e1d9.png)
* [PopupMenu.kt](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/ui/main/PopupMenu.kt) callIntent - provide contact number which may be called via call intent from android;   
![image](https://user-images.githubusercontent.com/83093037/236257984-1ded2e46-9a15-415d-8570-997d8cee0a36.png)

 

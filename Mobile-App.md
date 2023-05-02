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

# Caching
 The mobile app is caching following data:
* [Authentication token](https://github.com/OlgaS40/parent-assist-app/blob/pa-23-log-in-mobile-app/mobile/app/src/main/java/com/parentapp/mobile/utils/TokenManager.kt) - EncryptedSharedPreferences class is used to securely store and retrieve the token.
* Images - caching mechanisms SharedPreferences is used for storing previously downloaded images (PNG format) locally on the device.
### Authentication
User will signup/login using 3 methods:
1. Providing username and password.
2. via Google.
3. via Facebook.

User Registration and Login by providing a username and password ([Generating JWT](https://www.bezkoder.com/spring-boot-jwt-mysql-spring-security-architecture/)):
![image](https://user-images.githubusercontent.com/83093037/216374115-a78259f5-b8c0-487a-8b30-735052f6081f.png)

User Registration and Login via Google or Facebook([OAuth2](https://www.javainuse.com/spring/spring-boot-oauth-access-token)):
![image](https://user-images.githubusercontent.com/83093037/216377692-eaace6fc-e09d-4207-bda4-87ed2614f890.png)

### Spring Security
Parent assist app will protected by [Spring Security](https://spring.io/guides/gs/securing-web/).
Access to specific endpoints will be restricted based on the user's role.
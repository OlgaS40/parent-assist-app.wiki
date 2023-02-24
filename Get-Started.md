Step-by-step instructions to set up backend application.

### Development Enviroment Setup
The following software must be installed and configured properly for the application to run:
1. Use development tool [IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=windows).
2. App is developed up on Java 17:
    * Download and install [JDK 17](https://www.oracle.com/java/technologies/downloads/#jdk17-windows).
    * Create a new system variable: "JAVA_HOME", value: Java installation directory (ex. "C:\Program Files\Java\<latest version>"). 
    * Update the "Path" system variable with the following entry: "%JAVA_HOME%\bin".
    * Open command prompt (Windows + R) and enter the command `java -version` to validate your settings.
3. App is a Maven project:
    * Download [Maven](https://maven.apache.org/download.cgi). Only the binaries are required, so look for the link to apache-maven-{version}-bin.zip or apache-maven-{version}-bin.tar.gz.
    * Unzip it to your local computer.
    * Create a new system variable: "M2_HOME", value: Maven installation directory (ex. "D:\software\apache-maven-3.8.7").
    * Update the "Path" system variable with the following entry: "%M2_HOME%\bin".
    * To test the Maven installation, run `mvn -v` from the command-line
4. App database is PostgreSQL:
    * Download and install [PostgreSQL v. 15.1](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).
    * Create a new system variable: "POSTGRES_INSTALLDIR",  value: PostgreSQL installation directory (ex. "D:\Software\PostgreSQL_12").
    * Update the "Path" system variable with the following entry: "%POSTGRES_INSTALLDIR%\bin".
    * Optional. Use [DBeaver Community Edition](https://dbeaver.io/download/) to create and access database.
### Run backend application
1. Get source code from [Git repository](https://github.com/OlgaS40/parent-assist-app.git).
2. Clone and open the repository locally: Open command prompt (Windows + R) and enter the command `git clone https://github.com/OlgaS40/parent-assist-app.git` to clone project.
3. Open project via IntelliJ IDEA.
4. Build the project: `mvn clean install`.
5. Run the application: `mvn spring-boot:run`.
If all steps have been completed successfully, the application can be accessed at http://localhost:8080/.

### Run frontend application
1. Run **backend** application (according to steps described above).
2. Run **frontend** application: run `ng serve` in terminal tab in IDEA.
3. Navigate to http://localhost:4200/ in a web browser.
4. It will redirect you to "/home" page.

**N.B.** _If you don't have Node.js and Angular CLI installed on your system, you should:_
1. Install Node.js:
    * Go to the Node.js website: https://nodejs.org/
    * Download the appropriate installer for your operating system.
    * Run the installer and follow the instructions.
2. Install [Angular CLI](https://angular.io/cli):
    * Open a terminal/cmd window.
    * Run `npm install -g @angular/cli`. This command will install the latest version of Angular CLI globally on your system.
Once you have installed Node.js and Angular CLI, you can run frontend app.
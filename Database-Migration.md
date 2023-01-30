The database migration tool **[Liquibase](https://www.liquibase.org/)** is used in the Parrent Assist project.
### Setting Up Liquibase in Spring Boot
1. Add the [Liquibase dependency](https://mvnrepository.com/artifact/org.liquibase/liquibase-core) to project's POM file.   

![image](https://user-images.githubusercontent.com/83093037/215547437-fb773ecc-1094-4d95-95dd-dbebe716ac0e.png)

2. Navigate to src/main/resources/application.properties and add the following properties to run Liquibase migrations existing in Spring Boot application.properties file:  
    `spring.datasource.url=jdbc:postgresql://localhost:5432/dbparrentassisst`  
    `spring.datasource.username=parrent_assist`  
    `spring.datasource.password=***`  
3. Specify the changelog file in the application.properties file as follows:  
    `spring.liquibase.change-log=classpath:db/changelog/changelog.sql`  
Find more details: [Liquibase documentation](https://docs.liquibase.com/tools-integrations/springboot/using-springboot-with-maven.html)
### Versionalize DB changes
I used [Migrating with SQL](https://docs.liquibase.com/workflows/liquibase-community/migrate-with-sql.html) to make changes in the database.
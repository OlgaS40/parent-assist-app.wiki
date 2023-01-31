The database migration tool **[Flyway](https://flywaydb.org/)** is used in the Parrent Assist project.
### Setting Up Flyway in Spring Boot
Follow [these steps](https://medium.com/@tejozarkar/configure-flyway-with-spring-boot-9493aebf336b) to configure Flyway with a Spring Boot application and PostgreSQL:
1. Add the [Flyway dependency](https://mvnrepository.com/artifact/org.flywaydb/flyway-core/9.12.0) to project's POM file.    
`<!-- https://mvnrepository.com/artifact/org.flywaydb/flyway-core -->`  
`<dependency>`  
      `<groupId>org.flywaydb</groupId>`  
      `<artifactId>flyway-core</artifactId>`  
      `<artifactId>flyway-core</artifactId>`  
      `<version>9.12.0</version>`  
  `</dependency>`
2. Add the [Flyway Plugin](https://flywaydb.org/documentation/usage/maven/) in pom.xml.  
3. Navigate to src/main/resources/application.properties and add the following properties to run Flyway migrations existing in Spring Boot application.properties file:  
`spring.datasource.url=jdbc:postgresql://localhost:5432/dbparrentassist`  
`spring.datasource.username=parrent_assist`  
`spring.datasource.password=***`  
`spring.flyway.sql-migration-prefix=V`  
`spring.flyway.repeatable-sql-migration-prefix=R`  
`spring.flyway.sql-migration-separator=__`  
`spring.flyway.sql-migration-suffixes=.sql`  
3. Specify the migration file in the application.properties file as follows:  
    `spring.flyway.locations=classpath:db/migration`  
Find more details: [Flyway documentation](https://documentation.red-gate.com/fd/flyway-documentation-138346877.html)
### Versionalize DB changes
[SQL-based migrations](https://flywaydb.org/documentation/concepts/migrations.html#sql-based-migrations) are used to make changes in the database.
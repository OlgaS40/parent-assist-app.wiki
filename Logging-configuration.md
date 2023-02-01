[Log4j2](https://logging.apache.org/log4j/2.x/) is used to configure the application's logging.  
Steps to [configure](https://howtodoinjava.com/spring-boot2/logging/spring-boot-log4j2-config/):
1. Changed spring-boot-starter-web dependency with Log4j2 Maven Dependency:    
`  <dependency>`  
`    <groupId>org.springframework.boot</groupId>`  
`    <artifactId>spring-boot-starter-web</artifactId>` 
`    <exclusions>`  
`      <exclusion>`  
`        <groupId>org.springframework.boot</groupId>`  
`        <artifactId>spring-boot-starter-logging</artifactId>`  
`      </exclusion>`  
`    </exclusions>`  
`  </dependency>`  
`  <dependency>`  
`    <groupId>org.springframework.boot</groupId>`  
`    <artifactId>spring-boot-starter-log4j2</artifactId>`  
`  </dependency>`  
2. Add `log4j2.properties` with configurations in `src/main/resources` folder.
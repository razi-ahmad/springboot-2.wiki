In Memory Database (data will lost when we restart JVM or when JVM reloads)

Enable h2 console and show sql query by adding the following properties
* spring.jpa.show-sql=true
* spring.h2.console.enabled=true

Create data.sql in src/main/resources. It will automatically executing while on server startup or reload JVM. 

Note: Columns will be created in Alphabetical order in DB except primary Key Id. So insert statement values should be in alphabetical order as displayed in H2 DB.

H2 Console: http://localhost:8080/h2-console 

JDBC URL: jdbc:h2:mem:testdb
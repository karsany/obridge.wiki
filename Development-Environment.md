## Prerequisites

* Maven
* JDK 1.6
* git client

## Install

1. check out the source from git:

         git clone https://github.com/karsany/obridge.git

2. install Oracle JDBC driver. Download the ojdbc6.jar from [Oracle](http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html), then install it to your local maven repository:

         mvn install:install-file -DgroupId=com.oracle -DartifactId=oracle-jdbc -Dversion=11.2.0.3.0 -Dpackaging=jar -Dfile=ojdbc6.jar -DgeneratePom=true

3. for running test cases, create - or have - a user on a database. Example for creating a user with sql commands:

         create user [USERNAME] identified by [PASSWORD];
         grant connect to [USERNAME];
         grant resource to [USERNAME]; 

4. create a copy of the following files without example extension. Set your database connection parameters in the copied files.

  * obridge-generator-test\database_connection.cmd.example
  * obridge-main\src\test\resources\datasource.properties.example
  * obridge-generator-test\src\test\resources\datasource.properties.example

5. install the test packages with 

  * obridge-generator-test\install_database.cmd **RUNNING THIS COMMAND DROPS ALL OBJECT FROM YOUR SCHEMA**

6. compile the program and run the tests with

         mvn package

7. for regenerating obridge classes in obridge-generator-test edit the jdbcUrl in `obridge-generator-test/obridge.xml`, then run `compile_and_generate.cmd`
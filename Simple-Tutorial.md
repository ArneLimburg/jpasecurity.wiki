This Tutorial describes the development of a simple contacts application. It does not represent any best practices on how to write such application. It is just a simple sample to provide an entry point to JPA Security. The code can be found in the module jpasecurity-simple-sample. This tutorial assumes basic knowledge of the Java Persistence API. Maven 2 is used to build this sample so you should have installed Maven 2 before you start.

We want to use Maven 2 to build and run our application. Maven will try to download the needed dependencies from a remote repository. So please ensure you are connected to the internet. We set up our project with the following command:


`
mvn -B archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=net.sf.jpasecurity \
  -DartifactId=jpasecurity-simple-sample
`
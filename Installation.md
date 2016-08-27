* Clone this repository using `git clone`
* Make sure maven is installed. If not then install it using `sudo apt install maven`.
* Build the project using `mvn package` command from the root directory of the package.
* Make sure Tomcat7 is installed on your system. If not then follow [these instructions](https://github.com/prasadtalasila/BITS-Darshini/wiki#installation).
* Start the Tomcat using `sudo service tomcat7 start`.
* Deploy the application using `mvn tomcat7:deploy` or `mvn tomcat7:redeploy`
* The application will be hosted on **localhost:8080/p4toJava/**
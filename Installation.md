# Installing the cryptoManager
At this moment I didn't made a package yet. The installation is done by building the jar file and then running it. 

There are a couple of ways to install the cryptoManager.
* Maven Build JAR and MySQL
* Use Docker

Using Docker is the simplest method, the images will do most of the work for you.

## Maven Build JAR and MySQL
The first method is to use maven to build a JAR file and use a MySQL server. 

### Prerequisites 
It is important to meet the following prerequisites:
* You need to have Java 8 installed (For example: https://linux-tips.com/t/how-to-install-java-8-on-debian-jessie/349)
* You need to have a MySQL server running (somewhere). 

### Configuring MySQL
The first step is to configure MySQL. We need to create a Database and give a new User full privileges to this database. 

Note: The password used in the commands below, are not te most Secure. Please change them to a more secure password. 

Run the following commands:

```
mysql -u root -p
# Log in with the root password
# Now run the following MySQL commands/queries:
# Create the cryptoManager Database
CREATE DATABASE cryptoManager;
# Create a user and grant full access to the cryptoManager database
GRANT ALL PRIVILEGES ON cryptoManager.* To 'cryptoManager'@'%' IDENTIFIED BY 'cryptoManager';
FLUSH PRIVILEGES;
```

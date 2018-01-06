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
* You need to have a MySQL server running (somewhere) (For example: https://www.stewright.me/2014/06/tutorial-install-mysql-server-on-raspberry-pi/)
* You need to have Maven installed (For example: https://www.mkyong.com/maven/how-to-install-maven-in-ubuntu/)
* You need to have Git installed.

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

### Pull the latest version of cryptoManager from Github
Now we can get the cryptoManager source from Github. 

Go to a directory where you want to install the cryptoManager. 

Note: I prefer to do this in the home directory. But any directory will do. If you wish to use another directory, just skip or replace the commands below.

```
cd ~
mkdir java
cd java
```

Now clone the repository into that directory.

```
git clone https://github.com/kolkos/cryptoManager.git
```

### Create a keystore
cryptoManager uses https. This requires a certificate. In this paragraph we will create a self signed certificate to use. 

Now you have to create a keystore (for https to work) source: https://memorynotfound.com/spring-boot-configure-tomcat-ssl-https/

```
cd cryptoManager
cd src/main/resources
keytool -genkey \
-alias tomcat-localhost \
-keyalg RSA \
-keysize 2048 \
-validity 3650 \
-keystore keystore.jks
```

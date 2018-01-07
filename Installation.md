# Installing the cryptoManager
At this moment I didn't made a package yet. The installation is done by building the jar file and then running it. 

There are a couple of ways to install the cryptoManager.
* Maven Build JAR and MySQL [(jump)](https://github.com/kolkos/cryptoManager/wiki/Installation#maven-build-jar-and-mysql)
* Use Docker [(jump)](https://github.com/kolkos/cryptoManager/wiki/Installation#use-docker)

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
# in case you use mariadb:
ALTER DATABASE cryptoManager CHARACTER SET = 'utf8'  COLLATE = 'utf8_bin';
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

Then answer the following questions:

```
Enter keystore password:
# Think of a password and remember it.

Re-enter new password: 
# Enter the same password

What is your first and last name?
  [Unknown]:  
# Fill in your name, or just hit Enter

What is the name of your organizational unit?
  [Unknown]: 
# Think of a name, or just hit Enter

What is the name of your organization?
  [Unknown]:
# Think of a name, or just hit Enter

What is the name of your City or Locality?
  [Unknown]:
# Fill in your city, or just hit Enter

What is the name of your State or Province?
  [Unknown]: 
# Fill in your State or just hit Enter

What is the two-letter country code for this unit?
  [Unknown]: 
# Enter your country code, or just hit enter

Is CN=abc, OU=abc, O=abc, L=abc, ST=abc, C=NL correct?
  [no]:  
# type: yes and hit enter

Enter key password for <tomcat-localhost>
	(RETURN if same as keystore password):  
# Just hit Enter
```

Now we have succesfully created a self signed certificate. Next step is to edit the configuration.

### Change the configuration file
Now that we have created a database and a keystore, we need to change the config file. 

```
# again go to the resources directory
cd src/main/resources
# create a copy of the template config file to edit
cp template.application.yml application.yml
nano application.yml
```

There a few setting we need to change:

```
# =========================
# = spring configuration
# =========================
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/cryptoManager                     <- change the hostname if necessary 
#    url: jdbc:mysql://mysql:3306/cryptoManager
#    url: jdbc:mariadb://localhost:3306/cryptoManager                  <- uncomment this if you use mariadb, comment the first url line in that case
    username: cryptoManager
    password: cryptoManager                                            <- change the password
    testWhileIdle: true
    validationQuery: SELECT 1
  jpa:
    show-sql: false
    hibernate:
      ddl-auto: update
      naming-strategy: org.hibernate.cfg.ImprovedNamingStrategy
    properties:
      hibernate: 
        dialect: org.hibernate.dialect.MySQL5Dialect
  thymeleaf:
    mode: LEGACYHTML5
    cache: false
  queries:
    users-query: select email, password, active from user where email=?
    roles-query: select u.email, r.role from user u inner join user_role ur on(u.user_id=ur.user_id) inner join role r on(ur.role_id=r.role_id) where u.email=?
# ===============================
# = MAIL configurations
# ===============================
  mail:
    default-encoding: UTF-8
    host: smtp.yourhost.com                              <- change to your smtp server
    username: noreply@yourhost.com                       <- change to your smtp user
    password: secret                                     <- change to your smtp password
    port: 587
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
    protocol: smtp
    test-connection: false
# =========================
# = HTTPS Configuration
# =========================
server:
  port: 8443
  ssl:
    enabled: true
    key-alias: tomcat-localhost
    key-password: secret                                <- change to your keystore password
    key-store: classpath:keystore.jks
    key-store-provider: SUN
    key-store-type: JKS
    key-store-password: secret                          <- change to your keystore password
# =========================
# = Custom settings
# =========================
custom:
  mail:
    send:
      from: noreply@yourhost.com                        <- change to your smtp user/mail address
  currency: EUR
```

### Build the JAR file with maven
Now the configuration is correct, we can build a Jar file. 

```
# return to the root of the cryptoManager repo
# for example:
cd ~/java/cryptoManager/
# now run maven install
mvn install
```

This will take a couple of minutes.

### Create a startup script
Starting a JAR file is relatively easy. But to make it more easy, we will create a shell script. 

```
# go to your home directory
cd ~
# create a new file
nano start_cryptoManager.ksh
```

Now paste the following content:

```
#!/bin/sh

# script variables
OUTPUT_LOG=~/cryptoManager.output.log
ERROR_LOG=~/cryptoManager.error.log

JAR_FILE=~/java/cryptoManager/target/cryptoManager-0.1.jar

# start cryptoManager
java -jar $JAR_FILE > $OUTPUT_LOG 2> $ERROR_LOG &
```

Finally add execution privileges

```
chmod +x start_cryptoManager.ksh
```

Now you can start the script with:

```
./start_cryptoManager.ksh
```

You can tail the log file by running:

```
tail -f ~/cryptoManager.output.log
```

## Use docker

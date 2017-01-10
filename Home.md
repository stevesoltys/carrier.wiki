There are a few things you need to do in order to get Carrier up and running. They are documented below.

### 1. Clone the git repository
Clone the repository to your desired location: 
```
$ git clone git@github.com:stevesoltys/carrier.git
```

### 2. Configure the database
Install [PostgreSQL](https://www.postgresql.org/). Once it's running, create a database called `carrier`.

You'll need to change your login credentials to whatever they are configured to be in your PostgreSQL database configuration. You can make these changes in [this file](https://github.com/stevesoltys/carrier/blob/master/src/main/resources/application.properties).

### 3. Configure Tomcat
Install [Apache Tomcat](https://tomcat.apache.org/). You'll need to allow binding to port 25 on startup. A solution for Debian-based distros can be found [here](https://stackoverflow.com/questions/23272666/tomcat7-bind-to-port-80-fails-in-ubuntu-14-04lts?answertab=votes#tab-top).

Another option is binding to another port and using iptables to redirect the traffic:
```
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 25 -j REDIRECT --to-port 2525
```

### 4. Configure the application
Create a configuration directory. This application looks for configuration files in `$HOME/.config/carrier`. For one using Debian and Tomcat 7, this would be `/home/tomcat7/.config/carrier`.

Next, create a keystore within the configuration directory:

```
keytool -genkey -keystore /home/tomcat7/.config/carrier/keystore -keyalg RSA
```

It is necessary to create and link a keystore to this application for TLS support. 

Now we need to create the configuration file: 
```
touch /home/tomcat7/.config/carrier/config.json
```

Take a look at [the configuration guide](https://github.com/stevesoltys/carrier/wiki/Configuration) and edit this file accordingly.

### 5. Configure DKIM
This section is optional, but also **highly recommended** if you plan on using your personal domain name. If you don't have a personal domain name or wish to use your actual IP address, you can skip this section.

Check out the [separate guide](https://github.com/stevesoltys/carrier/wiki/DKIM-Setup) for configuring DKIM. 

### 6. Deploy the server
The final step is to deploy the project to your running Tomcat instance. 
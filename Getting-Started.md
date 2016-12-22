#  Getting Started
There are a few things you need to do in order to get Carrier up and running. They are documented below.

### 1. Clone the git repository
- Clone the repository to your desired location: `git clone git@github.com:stevesoltys/carrier.git`.

### 2. Configure the database
- Install [PostgreSQL](https://www.postgresql.org/).
- Once it's running, create a database called "carrier".
- You'll need to change your login credentials to whatever they are configured to be in your PostgreSQL database configuration. You can make these changes in [this file](https://github.com/stevesoltys/carrier/blob/master/src/main/resources/application.properties).

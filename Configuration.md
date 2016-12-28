By default, Carrier will look for a JSON configuration file in your home directory: ```$HOME/.config/carrier/config.json```. For example, for one using Debian and Tomcat 7, this would be `/home/tomcat7/.config/carrier`.

Here's a working example using [DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) and [STARTTLS](https://en.wikipedia.org/wiki/Opportunistic_TLS):

```json
{
    "server": {
        "localhost": "server.mydomain.com",
        "force_tls": true
    },

    "client": {
        "dkim": true,
        "dkim_selector": "mail",
        "dkim_private_key": "/home/tomcat7/.config/carrier/dkim.der",

        "domain": "mydomain.com",
        "keystore": "/home/tomcat7/.config/carrier/keystore",
        "keystore_password": "1234567"
    },

    "accounts": [
        { "username": "username", "password": "password" }
    ]
}

```
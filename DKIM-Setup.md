[DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) is used to prevent domain spoofing, and will help avoid your mail being marked as spam or even flat out rejected by whichever mail server it is sent to.

To set this up with Carrier, we will need to generate a public and private key that other mail servers can use to verify that the mail coming from our client is actually associated with our domain. Once we generate these two keys, we add the local path of the private key to Carrier's configuration file and put the public key in a DNS record for our domain.

### Create the encryption keys

The first thing you'll need to do is create a standard public and private key pair using [OpenSSL](https://www.openssl.org/):

#### Private key
- `openssl genrsa -out private.pem 1024 -outform PEM`

Since [JavaMail](https://en.wikipedia.org/wiki/JavaMail) will only accept a [DER encoded private key](https://en.wikipedia.org/wiki/X.690#DER_encoding), you'll need to convert it:
- `openssl pkcs8 -topk8 -nocrypt -in private.pem -out private.der -outform der`

You should move the generated key to your Carrier configuration directory:
- `mv private.pem /home/tomcat7/.config/carrier/dkim.pem`

#### Public key
- `openssl rsa -in private.pem -out public.pem -pubout -outform PEM`


### Create the DNS record
The next step is to add a TXT record to the DNS for your domain. For the record name, use `mail._domainkey` where `mail` is the name of your selector. You can name this whatever you want. There is also a [naming style guide](https://www.emailarchitect.net/domainkeys/doc/html/selector.htm).

For the value of this record, paste in this:
```
v=DKIM1;g=*;k=rsa;p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQC5/q1xQrtq5qUKHoFJmqYPxdt1tqDAvoZ7AxwUndV/7O0akdm2PWCE1eWcL20hNwQeZv6PqxYVxQIB3yEqd4HcXf87S42s3paSpmTbQDNawf0OItG1i+zLIFe7NhV4KDyW1PU37op5GwHMRAL1dY57itYWK0Ycj33PTW5K4nY39QIDAQAB;s=email;t=s
```

The value of the generated public key should be placed in the `p` attribute. You can get this value by viewing `public.pem`, which was generated previously, in your favorite text editor.


### Edit the configuration file
This guide assumes you have already gotten to the DKIM step in [the getting started guide](https://github.com/stevesoltys/carrier/wiki#4-configure-the-application).

The final step is to edit the configuration file. You should add the path to the DKIM private key file and the name of the domain selector that you chose. The domain attribute is also required, but that's already necessary just to run this application. Here's an example of the four attributes and their values in the client block:

```json
"client": {
    "dkim": true,
    "dkim_selector": "mail",
    "dkim_private_key": "/home/tomcat7/.config/carrier/dkim.der",

    "domain": "mydomain.com"
}
```

The [configuration guide](https://github.com/stevesoltys/carrier/wiki/Configuration) has more information on where to put these values.

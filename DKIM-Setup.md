[DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) is used to prevent domain spoofing, and will help avoid your mail being marked as spam or even flat out rejected by whichever mail server it is sent to.

To set this up with Carrier, we will need to generate a public and private key that other mail servers can use to verify the mail coming from our client is actually associated with the domain that we say it's from. Once we generate these keys, we associate the key with Carrier on our server and put the public key in a DNS record for our domain.

## Create the encryption keys

The first thing we need to do is create a standard public and private key pair using [OpenSSL](https://www.openssl.org/):

#### Private key
- `openssl genrsa -out private.pem 1024 -outform PEM`

Since [JavaMail](https://en.wikipedia.org/wiki/JavaMail) will only accept a [DER encoded private key](https://en.wikipedia.org/wiki/X.690#DER_encoding), you'll need to convert it:
- `openssl pkcs8 -topk8 -nocrypt -in private.pem -out private.der -outform der`

#### Public key
- `openssl rsa -in private.pem -out public.pem -pubout -outform PEM`

You should move the generated DER file to the Carrier configuration directory. As for the public key, you can leave it as is for now. You'll need it in the next step.

## Create a domain selector
TODO


## Edit the configuration file
This guide assumes you have already gotten to the DKIM step in [the getting started guide](https://github.com/stevesoltys/carrier/wiki#4-configure-the-application).

Edit the configuration file. You should add the DKIM flag, the path of the private key file that you just generated, and the name of the domain selector that you chose. The [configuration guide](https://github.com/stevesoltys/carrier/wiki/Configuration) has more information on where to put these values.


## Add the DNS record
The last step is to add a TXT record to the DNS for your domain.

An example can be seen below:

```
myselector._domainkey IN TXT "v=DKIM1;k=rsa;p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQC80AuLYrnSMTeaNFdad2oKzSkxrfh/XqoorabM7BMwKGggEB8FBo5s1cduW1l4Z5vrQknTZQDLJHzx0CYa9WU5/wqdUuylvPOclKTM46Ln5/xavXXRXyAuqhubu11Vzrrbz5pq2kRQkxCj6SGlitXqCCJKmm/qkVte7tENEsQAvQIDAQAB;"
```
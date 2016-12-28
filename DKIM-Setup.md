[DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) is used to prevent domain spoofing, and will help avoid your mail being marked as spam or even flat out rejected by whichever mail server it is sent to.

To set this up with Carrier, we will need to generate a public and private key that other mail servers can use to verify the mail coming from our client is actually associated with the domain that we say it's from. Once we generate these keys, we associate the key with Carrier on our server and put the public key in a DNS record for our domain.

## Create the encryption keys

The first thing we need to do is create a standard public and private key pair using [OpenSSL](https://www.openssl.org/):

#### 1. Private key
- `openssl genrsa -out private.pem 1024 -outform PEM`

Since [JavaMail](https://en.wikipedia.org/wiki/JavaMail) will only accept a [DER encoded private key](https://en.wikipedia.org/wiki/X.690#DER_encoding), you'll need to convert it:
- `openssl pkcs8 -topk8 -nocrypt -in private.pem -out private.der -outform der`

#### 2. Public key
- `openssl rsa -in private.pem -out public.pem -pubout -outform PEM`


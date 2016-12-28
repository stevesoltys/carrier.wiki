[DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) is used to prevent domain spoofing, and will prevent your mail from being marked as spam or even flat out rejected by whichever mail server it is sent to.

To set this up with Carrier, we will need to generate a public and private key that other mail servers can use to verify the mail coming from our client is actually associated with the domain that we say it's from. Once we generate these keys, we associate the key with Carrier on our server and put the public key in a DNS record for our domain.


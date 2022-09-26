## Why?

Many ESXi servers are accessible over the Internet and use self-signed X.509 certificates for TLS connections. This situation not only leads to annoying warnings in the browser when calling the Web UI, but can also be the reason for serious security problems. Despite the enormous popularity of [Let's Encrypt](https://letsencrypt.org) and ACME, there is no convenient way to automatically request, renew or remove certificates in ESXi.

*No user should get used to ignoring a certificate warning from any browser, even self-signed or local.*
## 1. DNS Set Up
To get started we will need to set up our DNS records. I will be using Cloudflare for my setup but any DNS Name Server will work. 

For reference, I am following the official Mailcow documentation. [Link -->](https://mailcow.github.io/mailcow-dockerized-docs/prerequisite/prerequisite-dns/)

### • DKIM, SPF and DMARC

Add new these all to Cloudflare. 


# Name              Type       Value
@                   IN TXT     "v=spf1 mx a -all"

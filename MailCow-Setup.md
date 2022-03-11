## 1. DNS Set Up
To get started we will need to set up our DNS records. I will be using Cloudflare for my setup but any DNS Name Server will work. 

For reference, I am following the official Mailcow documentation. [Link -->](https://mailcow.github.io/mailcow-dockerized-docs/prerequisite/prerequisite-dns/)
</br >

### **DKIM, SPF, and DMARC**

Add new these all to Cloudflare. 

**DNS Record**
```
# Name              Type       Value
mail                IN A       1.2.3.4 #A Record
autodiscover        IN CNAME   mail.example.org. (your ${MAILCOW_HOSTNAME}) #This is a CNAME
autoconfig          IN CNAME   mail.example.org. (your ${MAILCOW_HOSTNAME}) #This is a CNAME
@                   IN MX 10   mail.example.org. (your ${MAILCOW_HOSTNAME}) #This is a MX record 10 is the priority
```

**SPF Record**
```
# Name      Type       Value
@            IN TXT     "v=spf1 mx a -all"
```

**DKIM Record**
```
# Name              Type       Value
dkim._domainkey     IN TXT     "v=DKIM1; k=rsa; t=s; s=email; p=..."
```
For the DKIM leave p=... blank for the moment we will come back to this once we have Mailcow setup. 

**DMARC Record**
```
# Name              Type       Value
_dmarc              IN TXT     "v=DMARC1; p=reject; rua=mailto:mailauth-reports@example.org"
```
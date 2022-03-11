## 1. DNS Set Up
To get started we will need to set up our DNS records. I will be using Cloudflare for my setup but any DNS Name Server will work. 

For reference, I am following the official Mailcow documentation. [Link -->](https://mailcow.github.io/mailcow-dockerized-docs/prerequisite/prerequisite-dns/)
<br />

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

## 2. Mailcow Install

### Docker Install

```
# Docker
curl -sSL https://get.docker.com/ | CHANNEL=stable sh
systemctl enable docker.service
systemctl start docker.service
```

### Docker Compose Install
```
# Docker compose
curl -L https://github.com/docker/compose/releases/download/$(curl -Ls https://www.servercow.de/docker-compose/latest.php)/docker-compose-$(uname -s)-$(uname -m) > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

You can verify that these both are installed by running `docker -v` and `docker-compose --version`

### Mailcow setup

```
cd /opt
git clone https://github.com/mailcow/mailcow-dockerized
cd mailcow-dockerized
./generate_config.sh
# The process will ask you for your FQDN to automatically configure NGINX.
# Mine is mail.example.com, but yours might be whatever you want
```
This will generate a Mailcow directory and a mailcow.conf file that we will need to make edits to.
Change directories into the mailcow-dockerized `cd mailcow-dockerized/`. We will need to make edits to the mailcow.conf file. `sudo nano mailcow.conf`.

In this file we will need to make some changes to the config. 
Make the following changes. 

• First change the HTTP ports. These ports will interfere with the Nginx port if we don't change them. You can set them to whatever but they cannot interfere with any other ports. I set mine to the following. 
```
HTTP_PORT=280
HTTPS_PORT=2443
```
Once those changes have been made we can build the docker container. To do this run `sudo docker-compose up -d`

This should pull down the containers and get them set up. Look for all greens at the end of the installation. If anything comes back as failed you will need to check the config file for errors and try again. 

If everything is good give the install a few mins to finish its start up and then head to the local ip address of the Mailcow install. `https://<mailcowIP>:<mailcowPORT>`. You should be greted with the Mailcow login. 

Log in with `admin` and `moohoo`


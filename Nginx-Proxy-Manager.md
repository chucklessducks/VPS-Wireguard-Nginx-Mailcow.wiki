* Now we will install Nginx Proxy Manager or NPM. NPM is by far one of the easiest reverse proxies to use. The GUI is nice and there are no config files to mess with. We will also be using NPM to direct HTTPS traffic to our Mailcow server. NPM can also be used to open any service up to the internet. So for example, if you wanted to see your Home Assistant instance from anywhere using your domain name, NPM can direct traffic safely to that. Let's get started. 

## 1. NPM Install
* Install Docker and docker-composer

```
# Docker
sudo curl -sSL https://get.docker.com/ | CHANNEL=stable sh
sudo systemctl enable docker.service
sudo systemctl start docker.service

# Docker compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

* Verify that the packages have been installed with

```
#docker
sudo docker -v

#docker-compose
sudo docker-compose -v

```
* These both should output the versions. If they do not go back and verify the installation. 

* Change directories and create a Nginx directory

``` 

cd /opt

sudo mkdir nginx

```

* Change directories into the nginx directory

```

cd nginx/

```

* Now we need to set up the docker composer file. 
* We can use sudo to create a new file. 

```

sudo nano docker-compose.yml

```

* In this file we need to paste in the following. 

```

version: "3"
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      # These ports are in format <host-port>:<container-port>
      - '80:80' # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81' # Admin Web Port
      # Add any other Stream port you want to expose
      # - '21:21' # FTP
    environment:
      DB_MYSQL_HOST: "db"
      DB_MYSQL_PORT: 3306
      DB_MYSQL_USER: "npm"
      DB_MYSQL_PASSWORD: "npm"
      DB_MYSQL_NAME: "npm"
      # Uncomment this if IPv6 is not enabled on your host
      # DISABLE_IPV6: 'true'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    depends_on:
      - db

  db:
    image: 'jc21/mariadb-aria:latest'
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: 'npm'
      MYSQL_DATABASE: 'npm'
      MYSQL_USER: 'npm'
      MYSQL_PASSWORD: 'npm'
    volumes:
      - ./data/mysql:/var/lib/mysql

```
* This mess of text will set up the nginx composer file. In here there is a bunch of settings. You can either change them or leave them as default. At least you should change the passwords to the database. But hey if you want to take a risk leave them as default. 
* When you are done save and exit the file. `CTRL X then Y`

*Once you are ready run the docker-compose file. 

```

sudo docker-compose up -d

```
* If you get a traceback error, make sure docker is running. `sudo systemctl status docker.service`. 
* This should pull down the docker containers and install the NPM. 
* This might take a while to install. 
* Pay attention at the end of the install you should have no errors and all green dones. If you get an error go back to the composer file and make sure you did it correctly. 

* If NPM installs correctly then navigate to your local IP `http://<LocalIP>:81` You should be greated with the NPM main page. 
<br />

![](https://github.com/chucklessducks/VPS-Wireguard-Nginx-Mailcow/blob/main/images/npm.PNG)
<br />

## 2. NPM Setup
* At the NPM login page log in with the email address `admin@example.com` and password `changeme`.

* Once you have logged in change the default username and password. 

* For Nginx to be usable we need to obtain a SSL certificate. The SSL certificate protects your sites. Before we create a cert we will need to open ports `80` and `443` to NPM. 

* For this we need to go back to our VPS. 
* SSH back into your VPS. 
* Once you are into your VPS we will need to make changes to the IP Tables to allow ports `80` and `443`.
<br />

* Before we start we need to collect some info. 
- [x] We need to know the adapter that our public ip going through. Use `ip a` to see the interntet adapters for you VPS. Look for the adapter that matches you VPS' IP4 address. For and example Vultr public adapter is `enp1s0` or others might be `eth0`. 
- [x] The Wireguard IP adresses for both the VPS and Local server. If you did not change them they should be `10.7.0.1` for the VPS and `10.7.0.2` for the Local server.  
<br />

* Enable IP forwarding. 

* On the VPS open /etc/sysctl.conf `sudo nano /etc/sysctl.conf`

* Find the following command and remove the `#`.
 
``` 
#VPS 
net.ipv4.ip_forward=1

```
* Save and close that file. `CTRL X and then Y`

* Apply the changes

```
#VPS
sudo sysctl -p
sudo sysctl --system

```
* This should output `net.ipv4.ip_forward=1`
<br />

* Now we can start on the IP tables. 

``` 

# VPS

# By default drop traffic
sudo iptables -P FORWARD DROP

# Allow traffic on specified ports
sudo iptables -A FORWARD -i enp1s0 -o wg0 -p tcp --syn --dport 80 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -i enp1s0 -o wg0 -p tcp --syn --dport 443 -m conntrack --ctstate NEW -j ACCEPT

# Allow traffic between wg0 and enp1s0
sudo iptables -A FORWARD -i wg0 -o enp1s0 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -i wg0 -o enp1s0 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Forward traffic from enp1s0 to wg0 on specified ports
sudo iptables -t nat -A PREROUTING -i enp1s0 -p tcp --dport 80 -j DNAT --to-destination 10.7.0.2
sudo iptables -t nat -A PREROUTING -i enp1s0 -p tcp --dport 443 -j DNAT --to-destination 10.7.0.2

# Forward traffic back to enp1s0 from wg0 on specified ports
sudo iptables -t nat -A POSTROUTING -o wg0 -p tcp --dport 80 -d 10.7.0.2 -j SNAT --to-source 10.7.0.1
sudo iptables -t nat -A POSTROUTING -o wg0 -p tcp --dport 443 -d 10.7.0.2 -j SNAT --to-source 10.7.0.1

```

* IP tables do not save on reboot but there is a program we can get to save them for us.

```
# VPS
sudo apt install netfilter-persistent
sudo netfilter-persistent save
sudo systemctl enable netfilter-persistent

```

* Then to configure IP tables 

```
# VPS
sudo apt install iptables-persistent

```

* A box will pop up and just hit yes for both. 

* Now we need to open the physical ports on the VPS. 

```
sudo ufw allow 80
sudo ufw allow 443

sudo ufw enable

```
<br />

* Now with that, the VPS should be routing traffic through to your NPM. To test this take you VPS IP address and put it into a browser `http://<VPS_IP>:80`. If you did it correctly you should see the Nginx welcome screen.

![](https://github.com/chucklessducks/VPS-Wireguard-Nginx-Mailcow/blob/main/images/npm%202.PNG)
<br />

### Troubleshooting - The IP tables need to be correct for your internet adapter and IP. If any of those are wrong the traffic will not be forwarded or received properly. If it is not working double-check everything. 

## 3. SSL Setup

* Before getting an SSL Cert we will need to put our VPS's IP address into an A record in our domain provider DNS Entries. 

``` 
Type     Name              Content
A        Root Domain       VPS Static IP

```

* Going back to our NPM instance click on `SSL Certificates`

* Click on `add SSL Certificate`

* Click on `Let's Encrypt`

* STOP - Read this 

> Ok so this can go two ways. There are two verification methods with Let's Encrypt, DNS lookup or DNS Challenges. 

> I personally have never had any luck with the DNS verification over port 80, but you can try it. 

> I would recommend that you use the DNS challenge. With DNS Challenges you can use wildcards that are easy when it comes to subdomain setup later. > But pick what works for you. I am going to show how to do the DNS Challenge method because it is what I know. 

* In the Domain name enter `*.<yourdomainname>.com, <yourdomainname>.com`

* Doing these two will give you a certificate for both the wildcard and the base domain. So any subdomains you create will have an SSL without having to create one every time. (The best option)

* Click the `Use a DNS Challenge`

* Choose your domain provider from the list. If you domain provider is not on there then idk change domain providers. 

* I will be using Cloudflare. You will need to obtain an API key from the domain provider. You might need to look up how to get an API key for a DNS Challenge from your provider. 

* Here is how to get an API Key in CloudFlare

> Select your domain in CF. 
> On the bottom right there is "Get your API token"
> Click "Create token"
> Create an Edit zone DNS
> Change Specific one to all zone
> Click continue to the summary
> Click create a token
> Copy the API key

* Once you have your API Key paste it into the credential file content location. Agree to the terms and select save. 
* With any luck, it will not fail, and provide your domain with a verified SSL certificate.
* You should now be able to add proxy hosts on your local network and reach them through your subdomains on your domain name. 
* For a better understanding of how this all works here is a good video about subdomains and NPM. [Video](https://youtu.be/P3imFC7GSr0?t=267)
<br />

## [Next Step - Mailcow Setup --->](https://github.com/chucklessducks/VPS-Wireguard-Nginx-Mailcow/wiki/MailCow-Setup)









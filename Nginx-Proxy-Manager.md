* Now we will install Nginx Proxy Manager or NPM. NPM is by far one of the easiest reverse proxies to use. The GUI is nice and there are no config files to mess with. We will also be using NPM to direct HTTPS traffic to our Mailcow server. NPM can also be used to open any service up to the internet. So for example, if you wanted to see your Home Assistant instance from anywhere using your domain name, NPM can direct traffic safely to that. Let's get started. 

## 1. NPM Install
* Install Docker and docker-composer

```
# Docker
curl -sSL https://get.docker.com/ | CHANNEL=stable sh
systemctl enable docker.service
systemctl start docker.service

# Docker compose
curl -L https://github.com/docker/compose/releases/download/$(curl -Ls https://www.servercow.de/docker-compose/latest.php)/docker-compose-$(uname -s)-$(uname -m) > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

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

mkdir nginx

```

* Change directories into the nginx directory

```

cd /nginx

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
* This mess of text will set up the nginx composer file. In here there is a bunch of settings. You can either change them or leave them as default. I would not change them if you don't know what you are doing. The default works great. 
* When you are done save and exit the file. `CTRL X then Y`

*Once you are ready run the docker-compose file. 

```

sudo docker-compose up -d

```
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

* Before we start we need to collect some info. 
* We need to know the adapter that our public ip going through. Use `ip a` to see the interntet adapters for you VPS. Look for the adapter that matches you VPS' IP4 address. For and example Vultr public adapter is `enp1s0` or others might be `eth0`. 
* The Wireguard IP adresses for both the VPS and Local server. If you did not change them they should be `10.7.0.1` for the VPS and `10.7.0.2` for the Local server.  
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
sudo iptables -A FORWARD -i wg0 -o enp1s0 -m conntrack --cstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -i wg0 -o enp1s0 -m conntrack --cstate ESTABLISHED,RELATED -j ACCEPT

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
<br />

* Now with that the VPS should be routing traffic though to your NPM. To test this take you VPS IP address and put it into a browser `http://<VPS_IP>:80`. If you did it correctly you should see the Nginx welcome screen.

![](https://github.com/chucklessducks/VPS-Wireguard-Nginx-Mailcow/blob/main/images/npm%202.PNG)
<br />

## 3. SSL Setup






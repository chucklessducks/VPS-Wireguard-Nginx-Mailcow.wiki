# VPS Overview and Setup
<br />

## 1. Choosing a VPS
* The first item we will need to get setups is a Virtual Private Server or VPS for short.
* Not all VPS are created equal. For our mail server to work we will need certain ports to be open on our VPS. Believe it or not, some VPS providers block certain ports because of "spam". For example, Digital Ocean is great and cheap but they block port 25 for new accounts and that is not good for our mail server. Do your research before purchasing a VPS and make sure it will work for our project.
* For me I am using Vultr. They do not block port 25 (if they do they will unblock it if you ask. Mine was un-blocked already). I have linked my referral link for Vultr that will give you a bit of free money for your VPS. [Vultr.com](https://www.vultr.com/?ref=9047722)
<br />

## 2. VPS Setup
* Make an account with Vultr. 
* Once your account is set up go to the products page and click the plus icon in the corner and click "Deploy New Server". 

![](https://github.com/chucklessducks/VPS-Wireguard-Nginx-Mailcow/blob/main/images/VPS_2.png)

* Pick the following settings. 

| Section | Pick |
| ------------ | ------------ |
| Choose Server | Cloud Compute |
| Server Location | Pick the closet to you|
| Server Type | Ubuntu 20.04 x64 |
| Server Size | $5 25GB SSD |

* Once you have all of the settings selected check your total at the bottom. This combination should be the cheapest solution at around $5 a month.
* Once you are happy with the price select "Deploy Now"

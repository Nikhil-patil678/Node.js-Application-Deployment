# Node.js Appliocation Deployment

> This Project Helps you to deploy a node.js application on Amazon Linux Ec2 Instance .

## Objective : 

*  Deploy the node.js application . 

*  Install required dependencies .

*  Run the appication and make it accessible via public ip .

*  Configure security groups to allow access .

## Prerequisites : 

*  AWS Account  .

*  EC2 instance running on amazon linux .
  
*  SSH access to the Ec2 instance .

## Setup Instructions  : 

### Step 1 : Launch An EC2 Instance

* Go to AWS management console .  

* Click on launch instance . 

* #### Choose : 

   * AMI :  Amazon linux 

![my image](./Images/Screenshot%202025-08-25%20180432.png)

* Instance Type : t2.micro

![my image](./Images/Screenshot%202025-08-25%20180557.png) 

* Key Pair : Create Or Existing One 

![my image](./Images/Screenshot%202025-08-25%20180612.png)

* Security Group : Allow port 
    * HTTP (80)
    
    * SSH (22)

    * Custome TCP (3000) ( For Node app)

![my image](./Images/Screenshot%202025-08-26%20020928.png)

* Click Launch 

![my image](./Images/Screenshot%202025-08-25%20180717.png)

---

### Step 2 : Update packages 

#### bash 
     * sudo yum update

---

### Step 3 : Install node.js & npm 

     * sudo yum install nodejs -y 
    
     * sudo yum install npm -y 

     * node -v

     * npm -v
---
### Step 4 : Setup Project 

     * mkdir nodeapp

     * cd nodeapp

---

### Step 5 : Create Files 

     * vim package.json 

     * vim app.js

* Paste the following code in files : 

    <a href="./package.json">package.json</a>

    <a href="./app.js">app.js</a>

---

### Step 6 : Install Dependiencies

#### bash 
    * sudo npm install package.json

---

### Step 7 : Run The App 

#### bash 
    * sudo npm start app.js 

![my image](./Images/Screenshot%202025-08-26%20003539.png)

* Open in Browser : < server-public-ip > : 3000

![my image](./Images/Screenshot%202025-08-26%20003617.png)

---

### Step 8 : Run The App In Background (pm2)

#### bash 

    * sudo npm install npm -g pm2

    * pm2 start app.js

![my image](./Images/Screenshot%202025-08-26%20004627.png)


### Step 9 : Install Nginx Server 

#### bash 

    * sudo yum install nginx

    * sudo systemctl start nginx

    * sudo systemctl enable nginx

    * sudo systemctl status nginx

---

### Step 10 : Configure Proxy Server 

#### bash 
    *  sudo vim /etc/nginx/nginx.conf

* Add this server block in nginx.conf : 

  <a href="./nginx.conf">nginx.conf</a>

  ---

### Step 11 : Restart Nginx 

 #### bash

    *  sudo systemctl restart nginx

---

### Step 12 : Test The App 

https://< server-public-ip >

![my image](./Images/Screenshot%202025-08-26%20011150.png)

---

## Summary :

> This project shows how to deploy a nodejs application on an Amazon Linux Ec2 Instance , install the required dependencies , run the app , and make it accessible over the internet .  






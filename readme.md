# Node.js Application Deployment 

# Objective

* node.js application deploy.

* Install required dependiencies.

* Run the application and access to public ip.

* Security group to allow access.

# Prerequirements:
* Access to AWS account.

* EC2 instance running on amazon linux.
* SSH access to EC2 instance.
# Setup Instructions :
## step 1: Launch EC2 instance
* Aws account management console.
* Click to launch instance.
* choose :

* Amazon linux
![my image](./images/Screenshot%202025-08-26%20191253.png)
* Key Pair: create a key pair.

![my image](./images/Screenshot%202025-08-26%20191410.png)
* Security Group: Allow port

    * HTTP (80)
    * SSH (22)
     * Custome TCP (3000) (for Node app)

![my image](./images/Screenshot%202025-08-26%20194439.png)
* Launch 

![my image](./images/Screenshot%202025-08-29%20064834.png) 
Step 2: Update packages

bash

 * sudo yum update
 
 Step 3:Install node.js & npm

  * sudo yum install nodejs -y 

 * sudo yum install npm -y 

 * node -v

 * npm -v
 
 Step 4: Setup project

  * mkdir nodeapp

 * cd nodeapp
 
Step 5: Create files

 * vim package.json 

 * vim app.js

 
 * paste the following code in files:
 
 package.json
 
 app.js

 Step 6: Install Dependiencies

 bash
  * sudo npm install package.json

  Step 7: Run The App
  
  bash
  * sudo npm start app.js 
  
  ![my image](./images/Screenshot%202025-08-29%20070930.png)

  * Open in Browser : <  server-public-ip> :3000

  ![my image](./images/Screenshot%202025-08-26%20201242.png)

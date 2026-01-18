# **1. SSH To Server**

ssh root@171.237.176.31

#  **2. Create Directory That Have Repo**

For example, I want my repo is in: `/var/www/myproject/repo`
<br/> 
<br/> 
Let's create: 
```
sudo mkdir -p /var/www/myproject
```
```
sudo chmod -R 755 /var/www/myproject
```
**Notice: change "myproject" = your project name, For instance that my project name "schoolkid" so myproject = schoolkid**

#  **3. Create Bare Repo**
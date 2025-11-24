# Set-Up Steps

* Create VM instance with e2-micro and ubuntu
* Create Firewall rule for port 3306
* Use command sudo apt-get update to update ubuntu server
* Use command sudo apt install mysql-server mysql-client -y (to answer yes to any prompts)
* Command sudo apt install nano, followed by sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf to enter teminal based text editor
* Change both bind-address and mysqlx-bind-address to 0.0.0.0, ctrl + o, ctrl + x
* Use sudo mysql to enter mysql in vm, the enter the command create user 'username'@'%' identified by 'password';
* To grant permissions, enter grant all privileges on *.* to 'username'@'%' with grant option;
* To enter this user on the vm, use command mysql -u username -p, then enter the password you created
* Use username, password and vm IP in the .env file

## Elapsed Time

 Start Time: 12:20
 End Time: 1:15
 Total Time: 55 minutes
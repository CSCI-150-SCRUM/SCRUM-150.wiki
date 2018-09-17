AWS SCRUM Server Info

OS 
- Ubuntu Linux 18.04.01 LTS


Make Connection Key Private
- chmod 400 SCRUM Project SSH Key.pem

SSH Command
- ssh -i "SCRUM Project SSH Key.pem" ubuntu@ec2-18-223-116-85.us-east-2.compute.amazonaws.com


Server IP
18.223.116.85
http://18.223.116.85:80




MySQL
Username: Root
Password: root
Database: SCRUMDB




To Run MySQL
mysql -u root -p


Webfiles go here
/var/www/html/index.html

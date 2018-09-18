<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" type="text/css" media="screen" href="main.css" />
    <script src="main.js"></script>
</head>
<body>
    <head><b>AWS SCRUM Server Info</b></head>

<b>OS</b><br/>
- Ubuntu Linux 18.04.01 LTS


<b>Make Connection Key Private</b><br/>
- chmod 400 SCRUM Project SSH Key.pem

<b>SSH Command</b><br/>
- ssh -i "SCRUM Project SSH Key.pem" ubuntu@ec2-18-223-116-85.us-east-2.compute.amazonaws.com


<b>Server IP</b><br/>
<a href="18.223.116.85">18.223.116.85</a><br/>
<a href="http://18.223.116.85:80">http://18.223.116.85:80</a>




<b>MySQL</b><br/>
<b>Username:</b> Root<br/>
<b>Password:</b> root<br/>
<b>Database:</b> SCRUMDB<br/>




<b>To Run MySQL</b><br/>
mysql -u root -p


div {
    width: 300px;
    border: 25px solid green;
    padding: 25px;
    margin: 25px;
}
<b>Webfiles go here</b><br/>
/var/www/html/index.html

</body>
</html>>
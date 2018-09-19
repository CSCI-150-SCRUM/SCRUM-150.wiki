<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body>
    <h2><b>AWS SCRUM Server Info</b></h2>

<b>OS</b><br/>
- Ubuntu Linux 18.04.01 LTS

<h4>How to connect to Server?</H4>
<li><b>SSH Windows:</b> Putty</li>
<li><b>SSH Mac:</b> Terminal</li>
<ol type="1">
<b>Make Connection Key Private</b>
<ol type="1">
<li>chmod 400 SCRUM Project SSH Key.pem</li>
</ol>

<ol type="1">
<b>SSH Command</b>
<li>ssh -i "SCRUM Project SSH Key.pem" ubuntu@ec2-18-223-116-85.us-east-2.compute.amazonaws.com</li>
</ol>
</ol>


<table>
<b>Server IP Information</b>
<thead>
<td>IP</td>
<td>IP + HTTP Port</td>
<td>IP + DB Port</td>
</thead>
<tr>
<td><a href="18.223.116.85">18.223.116.85</a></td><br/>
<td><a href="http://18.223.116.85:80">http://18.223.116.85:80</a></td>
<td><a href="http://18.223.116.85:3306">http://18.223.116.85:3306</a></td>
</tr>
</table>


<b>MySQL</b><br/>
<ul>
<li><b>IDE:</b>DBeaver</li>
<li><b>Port:</b> 3306</li>
<li><b>Username:</b> Root<br/></li>
<li><b>Password:</b> root<br/></li>
<li><b>Database:</b> SCRUMDB<br/></li>
</ul>


<b>To Run MySQL</b><br/>
<ul>
<li>mysql -u root -p
</ul>

<b>Webfiles go here</b><br/>
<ul>
<li>/var/www/html/index.html
</ul>

<b>How to upload Files to Server?</b>
<ul>
<li>scp someFile someUser@someServer:/somePath/someFile
</ul>

</body>
</html>
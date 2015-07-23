# What is Server BASIC
Server BASIC is an server side BASIC Interpreter. it's inspiration came form a visit the the Computer History Museum in San Jose, where the author was reminded how easy it was to pick up a home computer in the 80's and write some code in BASIC. Server Basic brings the BASIC programming language to the browser and allows anyone to write some code quickly and easily.

# Supported Browsers
Server Basic was developed on Chrome and has also been periodically tested on Firefox. Desktop and mobile platforms have been verified on iPhone only. It does not support IE. 

# Installation
Server BASIC is built on a LAMP stack - Apache 2.0.58, PHP 5.1.4, and MySQL 5.0.22. was the development system. In mySQL create a Database called basic, then import the table structures from basic.sql. Copy the php files to your server and place them under a directory called basic. Edit the file basic\config\global\globalDefs.php and ensure the following is set to match your server config.

define('HOSTNAME', 'localhost'); 
define('DBNAME', 'basic'); 
define('USERNAME', 'root'); 
define('PASSWORD', 'basic99'); 

In the basic root directory an output file is created, <USERNUM>-ouput.php, ensure permissions are set on the server so this file can we written and executed.

# Getting Started
If the system is running you will be presented with the text

`Server BASIC `
`Ready`
`>`







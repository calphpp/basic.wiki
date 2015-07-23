# What is Server BASIC
Server BASIC is an server side BASIC Interpreter. it's inspiration came form a visit the the Computer History Museum in San Jose, where the author was reminded how easy it was to pick up a home computer in the 80's and write some code in BASIC. Server Basic brings the BASIC programming language to the browser and allows anyone to write some code quickly and easily.

# Supported Browsers
Server Basic was developed on Chrome and has also been periodically tested on Firefox. Desktop and mobile platforms have been verified on iPhone only. It does not support IE. 

# Installation
Server BASIC is built on a LAMP stack - Apache 2.0.58, PHP 5.1.4, and MySQL 5.0.22. was the development system. In mySQL create a Database called basic, then import the table structures from basic.sql. Copy the php files to your server and place them under a directory called basic. Edit the file basic\config\global\globalDefs.php and ensure the following is set to match your server config.

`define('HOSTNAME', 'localhost'); `
`define('DBNAME', 'basic');` 
`define('USERNAME', 'root');` 
`define('PASSWORD', 'basic99'); `

In the basic root directory an output file is created, <USERNUM>-ouput.php, ensure permissions are set on the server so this file can we written and executed.

# Getting Started
If the system is running correctly you will be presented with the text:

`Server BASIC `<br \>
`Ready`<br \>
`>`<br \>

Type `HELP` and you will see the available command syntax and descriptions.

# Creating an Account
Before you can write any code you will need to create and account. The following user management commands are available pre-LOGIN:

`USERADD <USERNAME>, <PASSWORD>, <PASSWORD>, <EMAIL>` <BR \>
`LOGIN <USERNAME>, <PASSWORD>`<BR \>

and post-LOGIN:

`CHANGEPW <OLD-PASSWORD>, <NEW-PASSWORD>, <NEW-PASSWORD> ` <BR \>
`LOGOUT`<BR \>

Add a new user using `USERADD`, for eaxmple;

`USERADD basicuser1, basic99, basic99, basicuser1@somemail.com` <BR \>

Then `LOGIN` as follows:

`LOGIN basicuser1, basic99 `<BR \>

If the login credentials are incorrect you will receive the message `Username or Password is invalid`, If they are correct the prompt will be:

`basicuser1 is now logged in` <BR \>
`>` <br \>

# Example Code, execution and saving.

## Simple Print

`10 LET A$ = "TEST"`
`20 PRINT A$`
`30 END`

Typing `RUN` will execute the code, `LIST` will show the code, and `DELETE 10` for example will delete line 10. This code snippet can be saved by entering the follwoing at the prompt:

`SAVE my_first_program`

Typing NEW, deletes the program from memory, DIR lists the files you have created. The file can be re-loaded into memory using the following

`LOAD my_first_program`

## Plot a sine wave

`10 REM -------------------------------------`
`20 REM ********** Sine Wave Test ***********`
`30 REM -------------------------------------`
`40 LET PI = 3.14`
`50 GRAPHBEGIN 300,600`
`51 REM *** Square Box ***`
`60 LET A=0`
`70 LINE A,A,300,A`
`80 LINE 0,0,0,600`
`85 LINE 0,600,300,600`
`86 LINE 300,0,300,600`
`87 REM *** Sine Wave ***`
`90 FOR X = 1 TO 300`
`100 LET Y=250*SIN(2*PI*X/300)`
`110 LINE X,300+Y,X+1,300+Y`
`120 NEXT X`
`150 GRAPHEND `
`160 END `

Typing `RENUMBER` will renumber the lines in increments of 10.




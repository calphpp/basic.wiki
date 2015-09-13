# What is Server BASIC
Server BASIC is a server side BASIC Interpreter. it's inspiration came form a visit the the Computer History Museum in San Jose, where the author was reminded how easy it was to pick up a home computer in the 80's and write some code in BASIC. Server Basic brings the BASIC programming language to the browser and allows anyone to write some code quickly and easily.

www.server-basic.com

# Supported Browsers
Server Basic was developed on Chrome and has also been periodically tested on Firefox. Desktop and mobile platforms have been verified on iPhone only. It does not support IE. 

# Installation
Server BASIC is built on a LAMP stack - Apache 2.0.58, PHP 5.1.4, and MySQL 5.0.22. was the development system. In mySQL create a Database called basic, then import the table structures from basic.sql. Copy the php files to your server and place them under a directory called basic. Edit the file basic\config\global\globalDefs.php and ensure the following is set to match your server config.

`define('HOSTNAME', 'localhost'); ` <br \>
`define('DBNAME', 'basic');` <br \>
`define('USERNAME', 'root');` <br \>
`define('PASSWORD', 'basic99'); `<br \>

To run in debug mode set: `define('DEBUG', '0');` to `define('DEBUG', '1');` <br \>

In the basic root directory an output file is created, `x-ouput.php`, ensure permissions are set on the server so this file can we written and executed.

If you get the message `Warning: mysql_free_result(): .....` in `php.ini` set error reporting as follows:

`error_reporting  =  E_ALL & ~E_NOTICE & ~E_WARNING` <br \>

# Getting Started
If the system is running correctly you will be presented with the text:

`Server BASIC `<br \>
`Ready`<br \>
`>`<br \>

Type `HELP` and you will see the available command syntax and descriptions.

# Creating an Account
Before you can write any code you will need to create an account. The following user management commands are available pre-LOGIN:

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

# Entering Code, Execution and Saving.

Enter code at the `>` prompt - just type the line number, the command and press enter when complete, for example:

`> 1 REM --- This is Line 1 ---`

Typing `RUN` will execute the code, `LIST` will show the code, and `DELETE 10`, for example, will delete line 10. This code snippet can be saved by entering the following at the prompt:

`SAVE my_first_program`

Typing `NEW`, deletes the program from memory, `DIR` lists the files you have created. The file can be re-loaded into memory using the following:

`LOAD my_first_program`

Typing `RENUMBER` will renumber the lines in increments of 10. `RENUMBER 100`, will renumber the lines in increments of 100. 

# Examples

## Simple Print

`10 LET A$ = "TEST"`<br \>
`20 PRINT A$`<br \>
`30 END`<br \>

## Plot a sine wave

`10 REM -------------------------------------`<br \>
`20 REM ********** Sine Wave Test ***********`<br \>
`30 REM -------------------------------------`<br \>
`40 LET PI = 3.14`<br \>
`50 GRAPHBEGIN 300,600`<br \>
`51 REM *** Square Box ***`<br \>
`60 LET A=0`<br \>
`70 LINE A,A,300,A`<br \>
`80 LINE 0,0,0,600`<br \>
`85 LINE 0,600,300,600`<br \>
`86 LINE 300,0,300,600`<br \>
`87 REM *** Sine Wave ***`<br \>
`90 FOR X = 1 TO 300`<br \>
`100 LET Y=250*SIN(2*PI*X/300)`<br \>
`110 LINE X,300+Y,X+1,300+Y`<br \>
`120 NEXT X`<br \>
`150 GRAPHEND `<br \>
`160 END `<br \>
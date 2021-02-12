How to Configure Apache2.
Apache2 is a complex piece of software and with editing files you do need a working knowledge of Apache. To simplify this I would recommend adding a control panel such as Cpanel or Plesk to manage this for you. I use Webmin as there is a free version which will do everything you need it to.

# Required Modules #  
* suexec allows Apache to run as a different user per domain configured 
* fcgid fast cgi runs PHP as CGI
* php(x) x being the php version you have this software was developed using PHP 7 so I would install that 
* mod rewrite 
* browsecap (required for nation flags on window clients)
* php7.x-gmp (required for steam ID lookup) 

# Setup #
This needs some planning as the options here can be confusing, but we will run through it
1) set up mybb on your chosen domain space and ensure everything works as expected.
Option 1 install PHPgsm in the same folder as mybb, this is the simple option and will suit most, but is not so secure as doing a more complex setup.

2) create a new virtual server with the same domain name but running on a different port editing the document root folder to be different to the standard domain.
Example 


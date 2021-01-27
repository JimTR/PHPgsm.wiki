How to Configure Apache2.
Apache2 is a complex piece of software and with editing files you do need a working knowledge of Apache. To simplify this I would recommend adding a control panel such as Cpanel or Plesk to manage this for you. I use Webmin as there is a free version which will do everything you need it to.

# Required Modules #  
* suexec allows Apache to run as a different user per domain configured 
* fcgid fast cgi runs PHP as CGI
* php(x) x being the php version you have this software was developed using PHP 7 so I would install that 
* rewrite 
* browsecap (required for nation flags on window clients)
* php7.x-gmp (required for steam ID lookup) 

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
`# locate server & supply port
# example <VirtualNost 1.1.1.1:6848> 
<VirtualHost <servername/ip>:<port>>
# user & group to run apache as - set to your game server user 
SuexecUserGroup "#1007" "#1005"
# use this to force apache to use https
# example ErrorDocument 400 https://example.com:7862/
# note the https !
ErrorDocument 400 <servername>:<port>/
# set up the folder
DocumentRoot /home/<user>/phpgsm
# if running on a custom port set the phpgsm folder out of your normal public_html folder
# this allows you to run other stuff from the standard documentroot i.e forum software  
# if using ssl set these lines up 
#SSLEngine on
#SSLCertificateFile /path/to/fullchain.pem
#SSLCertificateKeyFile  /path/to/privkey.pem
#SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1

IPCCommTimeout 31
php_admin_value engine Off
# setup folder you want to display from
<Directory "/home/<user>/phpgsm">
Options -Indexes +IncludesNOEXEC +SymLinksIfOwnerMatch +ExecCGI
allow from all
AllowOverride All Options=ExecCGI,Includes,IncludesNOEXEC,Indexes,MultiViews,SymLinksIfOwnerMatch
Require all granted
AddType application/x-httpd-php .php
AddHandler fcgid-script .php
AddHandler fcgid-script .php7.2
FCGIWrapper /home/<user>/fcgi-bin/php7.2.fcgi .php
FCGIWrapper /home/<user>/fcgi-bin/php7.2.fcgi .php7.2
</Directory>
ServerName phpgsm
</VirtualHost>
`  

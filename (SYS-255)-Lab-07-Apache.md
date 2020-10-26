_Worked with Apache for the first time on CentOS, got to know it a bit, as well as how to join linux systems to domains._  
  
Configured web01-Collin to act as an Apache web server.

Mainly learned how to work with Apache and join linux systems to Windows domains, most else was review.  
  
Configs to remember:  
Apache website files found in /var/www/html
Delete the file listed in the initial welcome message (welcome.conf)  
  
firewall-cmd --add-service=http --permanent (also with https)  
firewall-cmd --reload  
firewall-cmd --list-all (to check afterwards)  

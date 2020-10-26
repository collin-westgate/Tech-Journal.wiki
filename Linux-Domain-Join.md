To join Linux systems, in this case a CentOS web server, to Windows active directory domains, use:  

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd  
  
Then this to join directly:  
realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local

And this to test:  
realm list
  
Your linux server should now appear in Active Directory Users and Computers and function in the domain properly.
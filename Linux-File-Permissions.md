
To work with users, groups and file permissions, remember these things:  
  
**To create a user creation and management:**  
useradd (user): add the user  
passwd (user: give them a password   
  
drwxrwxrwx in the first column when using ls -ld, rwx stands for read, write, execute. Each of these are permissions for:  
|&nbsp; | &nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp; |  
| &nbsp;| &nbsp;&nbsp;&nbsp; |  &nbsp;&nbsp;&nbsp;&nbsp;Other (everyone else)  
|&nbsp; | &nbsp;&nbsp;&nbsp;Group  
| File owner  
Directory label, will be - if not directory  


**For group creation and management:**  
groupadd (group): add the group  
usermod -aG (group) (user): add a user to a group   
chgrp (group) (file/directory): change the group of a file or directory  
chmod (owner(u)/group(g)/other(o))(+/-/=)(r/w/x) (file/directory): Change the permissions on a file or directory  

chmod note: Can also use three bits in place of rwx, 100 being r, 010 being w, 001 being x, adding up to permissions such as 0660 meaning -rw-rw--- or 1762 meaning drwxrw--w- 

id: check groups  


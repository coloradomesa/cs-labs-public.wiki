## Windows

### Windows - Home
In Explorer, click on "Computer" (tab near the top), and then "Map Network Drive", for the network resource, type ``\\homefs.ad.coloradomesa.edu\Home\<mavuser>`` -- you can pick any handy (unused) drive letter.

For the login, type ``AD\<mavuser>`` for the user, and your mavpass for the password.

### Windows - Courses
In Explorer, click on "Computer" (tab near the top), and then "Map Network Drive", for the network resource, type ``\\homefs.ad.coloradomesa.edu\courses`` -- you can pick any handy (unused) drive letter.

For the login, type ``AD\<mavuser>`` for the user, and your mavzone password.

## Mac - Home or courses
In Finder, press Command-K then connect to ``smb://homefs.coloradomesa.edu``  from there select the share you are interested in (Home or courses) and then your username and password.

## Linux - Home or courses
In Files, connect to network server address 
server address: smb://homefs.coloradomesa.edu -> connect
- mavzone username
- domainname: AD
- mavzone password
Once logged in you'll see all the folders mapped including home$ for F: drive.


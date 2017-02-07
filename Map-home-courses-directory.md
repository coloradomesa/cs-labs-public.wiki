##Win

### Win - Home
In Explorer, click on "Computer" (tab near the top), and then "Map Network Drive", for the network resource, type ``\\homefs.ad.coloradomesa.edu\Home\<mavuser>`` -- you can pick any handy (unused) drive letter.
```cpp
#include <iostream>
int main() {
    return 0;
}
```
For the login, type "AD\\\<mavuser\>" for the user, and your mavpass for the password.

### Win - Courses
In Explorer, click on "Computer" (tab near the top), and then "Map Network Drive", for the network resource, type "\\\\homefs.ad.coloradomesa.edu\\courses" -- you can pick any handy (unused) drive letter.

For the login, type "AD\\\<mavuser\>" for the user, and your mavpass for the password.

##Mac - Home or courses
In Finder, type Command-K then connect to "smb://homefs.coloradomesa.edu"  from there select the share you are interested in (Home or courses) and then your username and password.


**Guided lab 1:**

![guided lab 1](https://github.com/user-attachments/assets/e5650373-db18-45d0-bbc8-cdd57d6f49ce)
* New to me commands and what they do:
* * _getenforce_ verify the current SELinuxmode
* * _setenforce_ changes the parameter to either permissive or enforcing mode

**Guided lab 2:**

![guided lab #2](https://github.com/user-attachments/assets/34ee37b5-38e9-4089-9721-4ecd9b5e1860)
* New to me commands and what they do:
* * _semanage fcontext -a \ -t httpd_sys_content_t '/custom(/.*)?'_ Defines an SELinux file context rule that sets the context type to httpd_sys_content_t for the /custom directory and all the files under it.

**Guided lab 3:**

![guided lab 3](https://github.com/user-attachments/assets/6f8cc485-55d4-4c82-a8e7-787fbeeaaefb)
* New to me commands and what they do:
** * _systemctl enable --now httpd_ starts apache web service
* * _chmod 711 ~_ makes it so the owner can read, qrite, and execute
* * _getsebool_ sees whether any booleans restrict access for the httpd service through home directories
* * _setsebool -P [directory_name] on_ this turns on a directory you may need

**Guided lab 4:**

![guided lab 4](https://github.com/user-attachments/assets/bd5cfbbf-4c82-4b62-962a-389b7c3377f6)
* New to me commands and what they do:
* * _less_ to show messages of a certain file
* * _sealert -l [insert_string_of_characters]_ this shows you incorrect context label
* * _ausearch -m AVC -ts today_ the ausearch is the content of the file, the -m is the message type, the -ts is the time based option

**Review lab**

![guided lab 5](https://github.com/user-attachments/assets/53a777c1-c46d-49e6-a047-15b2fcdf79b7)

**Review**
- This was easier than I expected but it did make it interesting to learn. I like how the last lab was a review of every other lab that we did in this course and I learned more commands that I was not expecting to learn. I also liked how we did ssh and went to root as that was a little bit of a throwback as I feel like we don't do that in classes as much anymore.
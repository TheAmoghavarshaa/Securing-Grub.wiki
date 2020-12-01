Welcome to the Securing-Grub wiki!

If you are a GNU/Linux user or sysadmin you would have thought of making your system more and more secure, even if you are not, who doesn't want to make their system secure? Now the question is, why do you want to secure your grub? Well, there is a caveat here, when you boot up your Linux machine, if you press **e** on your keyboard  that will take you to edit mode, in turn you'll get into single user mode and you'll be the root user, now you can get lot of information about the system using `cat` command or you can even change the user password! Uff, long story. So without further adieu, let's begin.

# 1. Install gpm.

Before starting, get root access on your system. If you are using debian based systems, type `apt install gpm`. As I'm using my Ubuntu server for the demonstration, I'll use the aforementioned command; `gpm` is a text based utility to select text.

# 2. Create password for your Grub.

You can also create password in plaintext, but, we'll create an encrypted password for better security. Type `grub-mkpasswd-pbkdf2`, it'll ask you to enter a password, confirm the password and it'll create a long string of text, copy the text from `grub` to the end of the string(check the screenshots for visual clarity). Save and exit.

# 3. 40_custom.

Now navigate to /etc/grub.d using `cd /etc/grub.d`, open `40_custom` file. Add the following.
```c
set superusers="Hack" ##You can set any user name
password_pbkdf2 Hack <paste the password string here that you'd created using grub-mkpasswd-pbkdf2>
```
# 4. Update grub.

Now update your grub using `update-grub` and reboot.

When the screen boots up, you'll be prompted with a screen asking for username and password.


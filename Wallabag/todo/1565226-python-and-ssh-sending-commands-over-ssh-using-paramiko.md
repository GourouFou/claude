---
title: "Python and SSH: sending commands over SSH using Paramiko"
url: "https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/"
domain: "daanlenaerts.com"
created_at: "2018-02-13T17:25:58+0100"
updated_at: "2018-02-13T17:25:58+0100"
language: "en-US"
reading_time: 5
wallabag_id: 1565226
status: unread
tags: []
---

# Python and SSH: sending commands over SSH using Paramiko

Source : [daanlenaerts.com](https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/)

- [![Share via Facebook](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/facebook.png?resize=30%2C30&ssl=1)](https://www.facebook.com/sharer/sharer.php?u=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/ "Share via Facebook")
- [![Share via Google](https://i2.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/google.png?resize=30%2C30&ssl=1)](https://plus.google.com/share?url=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/ "Share via Google")
- [![Share via Twitter](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/twitter.png?resize=30%2C30&ssl=1)](http://twitter.com/share?url=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/&text=Interesting+post%3A+Python+and+SSH%3A+sending+commands+over+SSH+using+Paramiko "Share via Twitter")
- [![Share via Pinterest](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/pinterest.png?resize=30%2C30&ssl=1)](javascript:void((function()%7Bvar%20e=document.createElement('script');e.setAttribute('type','text/javascript');e.setAttribute('charset','UTF-8');e.setAttribute('src','//assets.pinterest.com/js/pinmarklet.js?r='+Math.random()*99999999);document.body.appendChild(e)%7D)()); "Share via Pinterest")
- [![Share via Reddit](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/reddit.png?resize=30%2C30&ssl=1)](http://reddit.com/submit?url=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/&title=Python+and+SSH%3A+sending+commands+over+SSH+using+Paramiko "Share via Reddit")

SSH is a remote connection tool commonly used in the Unix world. Wit SSH many things can be achieved, but one of the most important, and most common, use cases for SSH is communicating with a remote server shell from your local system. That’s what SSH stands for, **s**ecure **sh**ell. SSH is encrypted by default, and not difficult to use. Those two make that SSH is widely accepted and used. Mostly for server management.

Python, on the other hand, is an extremely versatile, yet powerful high level programming language which is perfectly suited for server-side applications. So let’s combine the two and create a Python script that can communicate with a remote server over SSH.

In this tutorial I’m only going to cover the basics. Which means connecting to a system over SSH, sending a command and retrieving the result. In following tutorials I’m going to cover more advanced things, like an interactive shell, as well.

Read the next tutorial, [Python and SSH: Paramiko shell, here](http://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/).

First make sure that you have installed Paramiko. You can read more about the installation process [here](http://www.paramiko.org/installing.html). It’s fairly straight-forward, on OS X and Linux at least.

When you’ve installed Paramiko, create a new python file and import *client* from *Paramiko*.

Python

[TABLE]

To make everything more modular, create a new class, called *ssh *and initialize a variables called *client* with *None*.

Python

[TABLE]

Then create an initialization function inside the class we just created.

Python

[TABLE]

The following function should be placed inside the ssh class as well. This function will be used to send commands to the remote machine, after a connection in made.

Python

[TABLE]

The class should look like this:

Python

[TABLE]

You can open a new connection with the following command. Replace the values between, and including, the \< and \> symbols.

Python

[TABLE]

You can send a command like this. Replace \<COMMAND\> with the actual command you want to send.

Python

[TABLE]

Keep in mind that the *channel* that’s used will get closed after you run a command, so multiple commands are executed as if you run them in a different “*shell*“. You might have to send multiple commands at once. For example

Python

[TABLE]

will create a folder called “testfolder” in your home folder, instead in the “~/folder” directory. If you want to create a new directory inside “~/folder” you have to use the following code.

Python

[TABLE]

In the next tutorial about Paramiko I’m going to show you how you can manage the connection and channels yourself, so you can run multiple commands without having to send them all at once. Like having a real shell connection.

Read the next tutorial, [Python and SSH: Paramiko shell, here](http://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/).

- [![Share via Facebook](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/facebook.png?resize=30%2C30&ssl=1)](https://www.facebook.com/sharer/sharer.php?u=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/ "Share via Facebook")
- [![Share via Google](https://i2.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/google.png?resize=30%2C30&ssl=1)](https://plus.google.com/share?url=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/ "Share via Google")
- [![Share via Twitter](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/twitter.png?resize=30%2C30&ssl=1)](http://twitter.com/share?url=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/&text=Interesting+post%3A+Python+and+SSH%3A+sending+commands+over+SSH+using+Paramiko "Share via Twitter")
- [![Share via Pinterest](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/pinterest.png?resize=30%2C30&ssl=1)](javascript:void((function()%7Bvar%20e=document.createElement('script');e.setAttribute('type','text/javascript');e.setAttribute('charset','UTF-8');e.setAttribute('src','//assets.pinterest.com/js/pinmarklet.js?r='+Math.random()*99999999);document.body.appendChild(e)%7D)()); "Share via Pinterest")
- [![Share via Reddit](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/reddit.png?resize=30%2C30&ssl=1)](http://reddit.com/submit?url=https://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/&title=Python+and+SSH%3A+sending+commands+over+SSH+using+Paramiko "Share via Reddit")

### *Related*

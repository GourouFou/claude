---
title: "Python and SSH: Paramiko shell"
url: "https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/"
domain: "daanlenaerts.com"
created_at: "2018-02-13T17:26:01+0100"
updated_at: "2018-02-13T17:26:01+0100"
language: "en-US"
reading_time: 6
wallabag_id: 1565227
status: unread
tags: []
---

# Python and SSH: Paramiko shell

Source : [daanlenaerts.com](https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/)

- [![Share via Facebook](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/facebook.png?resize=30%2C30&ssl=1)](https://www.facebook.com/sharer/sharer.php?u=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/ "Share via Facebook")
- [![Share via Google](https://i2.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/google.png?resize=30%2C30&ssl=1)](https://plus.google.com/share?url=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/ "Share via Google")
- [![Share via Twitter](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/twitter.png?resize=30%2C30&ssl=1)](http://twitter.com/share?url=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/&text=Interesting+post%3A+Python+and+SSH%3A+Paramiko+shell "Share via Twitter")
- [![Share via Pinterest](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/pinterest.png?resize=30%2C30&ssl=1)](javascript:void((function()%7Bvar%20e=document.createElement('script');e.setAttribute('type','text/javascript');e.setAttribute('charset','UTF-8');e.setAttribute('src','//assets.pinterest.com/js/pinmarklet.js?r='+Math.random()*99999999);document.body.appendChild(e)%7D)()); "Share via Pinterest")
- [![Share via Reddit](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/reddit.png?resize=30%2C30&ssl=1)](http://reddit.com/submit?url=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/&title=Python+and+SSH%3A+Paramiko+shell "Share via Reddit")

In my [previous article about Paramiko](http://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/) I promised a follow-up tutorial about Paramiko. A lot of people have requested it, so here it finally is! In this article I’m going to show you how to set up a shell-like connection over SSH with Paramiko and Python 3.

For more information about Paramiko, read the [previous article here](http://daanlenaerts.com/blog/2016/01/02/python-and-ssh-sending-commands-over-ssh-using-paramiko/).  
For more blog posts regarding Python, have a look at [this page](https://daanlenaerts.com/blog/category/software-development/python/).

Before you get started, make sure that you’ve installed the necessary packages. For instructions on how to install Paramiko, have a look at [the Paramiko installation page](http://www.paramiko.org/installing.html). To download Python 3, have a look at the [Python download page](https://www.python.org/downloads/).

When you’ve installed both Python and Paramiko, create a new Python file and import the *paramiko* module. We’re also going to use multi-threading, so import *threading* as well. To quickly exit the application when *exit* is typed, import *sys* too.

paramiko_ssh.py

Python

[TABLE]

The next step would be to create a ssh class we can use later on to set up connections.

paramiko_ssh.py

Python

[TABLE]

The code is pretty self-explanatory. The *\_\_init\_\_ *method is used when creating a new instance of the *ssh* class. The *closeConnection* method is used to close the ssh connection, self-explanatory huh?

The *openShell* method, on the other hand, should be used to invoke the ssh shell with the host and credentials defined on initialization. Lastly the method *sendShell* should be used to send a command to the shell.

As you’ve probably already noticed, the *process* method will output the results from the commands to our local terminal window. The *process* method will run constantly (hence  while True ) in a separate thread to retrieve the output. This is not an ideal approach for every type of output data, or for extremely reliable connections, but it easily shows how the paramiko shell can be used.

The output checking thread is started with the following three lines. Which you can find in the *\_\_init\_\_* method inside the *ssh* class we just defined.

paramiko_ssh.py

Python

[TABLE]

The only thing left is to open the connection and start sending commands to our ssh server. To do so, add the following lines. Make sure to replace *“SSH USERNAME”*, *“SSH PASSWORD”* and *“SSH SERVER ADDRESS”* with your own credentials and server address for the device you want to connect to.

paramiko_ssh.py

Python

[TABLE]

The final code:

paramiko_ssh.py

Python

[TABLE]

- [![Share via Facebook](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/facebook.png?resize=30%2C30&ssl=1)](https://www.facebook.com/sharer/sharer.php?u=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/ "Share via Facebook")
- [![Share via Google](https://i2.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/google.png?resize=30%2C30&ssl=1)](https://plus.google.com/share?url=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/ "Share via Google")
- [![Share via Twitter](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/twitter.png?resize=30%2C30&ssl=1)](http://twitter.com/share?url=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/&text=Interesting+post%3A+Python+and+SSH%3A+Paramiko+shell "Share via Twitter")
- [![Share via Pinterest](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/pinterest.png?resize=30%2C30&ssl=1)](javascript:void((function()%7Bvar%20e=document.createElement('script');e.setAttribute('type','text/javascript');e.setAttribute('charset','UTF-8');e.setAttribute('src','//assets.pinterest.com/js/pinmarklet.js?r='+Math.random()*99999999);document.body.appendChild(e)%7D)()); "Share via Pinterest")
- [![Share via Reddit](https://i1.wp.com/daanlenaerts.com/blog/wp-content/plugins/crafty-social-buttons/buttons/somacro/reddit.png?resize=30%2C30&ssl=1)](http://reddit.com/submit?url=https://daanlenaerts.com/blog/2016/07/01/python-and-ssh-paramiko-shell/&title=Python+and+SSH%3A+Paramiko+shell "Share via Reddit")

### *Related*

---
title: "Using Python to build a web project using jQuery (AJAX) and Flask"
url: "http://www.giantflyingsaucer.com/blog/?p=4310"
domain: "www.giantflyingsaucer.com"
created_at: "2017-05-23T02:17:50+0200"
updated_at: "2017-05-23T02:17:51+0200"
language: ""
reading_time: 3
wallabag_id: 664384
status: unread
tags: []
---

# Using Python to build a web project using jQuery (AJAX) and Flask

Source : [www.giantflyingsaucer.com](http://www.giantflyingsaucer.com/blog/?p=4310)

[![Post to Twitter](https://framabag.org/camo/b47730580d2741ae67de6c5625261ce52ddf6c9c/687474703a2f2f7777772e6769616e74666c79696e677361756365722e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f74776565742d746869732f69636f6e732f656e2f747769747465722f74742d74776974746572362e706e67/)](http://twitter.com/intent/tweet?text=Using+Python+to+build+a+web+project+using+jQuery+%28AJAX%29+and+Flask+http%3A%2F%2Fis.gd%2FJq5eD5 "Post to Twitter")

I’m working on a new project where I need to have a dashboard fetch updates on a regular basis from it’s host server. I decided to use [Flask](http://flask.pocoo.org/) which is a microframework for [Python](http://python.org) based on [Werkzeug](http://werkzeug.pocoo.org/) and [Jinja 2](http://jinja.pocoo.org/) (a template engine). Today I’ll show you a simple project to have a webpage communicate to the server via AJAX using [jQuery](http://jquery.com/).

  

The Flask [documentation has a very simple example](http://flask.pocoo.org/docs/quickstart/) of how you can use Flask:

``` brush:
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello World!"

if __name__ == "__main__":
    app.run()
```

Even if you don’t know Python very well this code shouldn’t be too difficult to understand. One route gets setup which if you hit the endpoint with a browser or cURL you will get the text **Hello World** returned back to you.

I’m going to be using [Virtualenv](http://www.virtualenv.org) for Python. If you don’t have it installed I would recommend you do so. Virtualenv has several good things about it and one of which is it keeps third party modules out of your global Python library so you can focus on a particular version of a library without polluting other Python projects. In a nutshell, Virtualenv creates isolated Python environments on your system. Another benefit is you can do installs without having to resort to **sudo**.

Assuming Virtualenv is installed and working go ahead and create a Virtualenv folder and install Flask. Here are the command line steps I used:

``` brush:
$ virtualenv flaskajax
$ cd flaskajax
$ source bin/activate
$ pip install flask
```

Let’s take that initial code an modify it to serve a webpage and to listen for incoming AJAX requests.

**flaskdemo.py:**

``` brush:
from flask import Flask, jsonify, render_template, request
app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/echo/', methods=['GET'])
def echo():
    ret_data = {"value": request.args.get('echoValue')}
    return jsonify(ret_data)

if __name__ == '__main__':
    app.run(port=8080, debug=True)
```

Create a **templates** folder and add two files to it: **index.html** and **layout.html**

Inside the **layout.html** file add the following code:

``` brush:
```

Flask AJAX Demo {% block content %}{% endblock %}

Inside the **index.html** file add the following code:

``` brush:
{% extends "layout.html" %}
{% block content %}
Enter a value to echo back:
Submit via AJAX
```


    {% endblock %}

**Run the Python code and load the webpage in a browser and then put something in the textbox to see it get echoed back. You may have also noticed that I added **debug=True** in the start-up for the app. This will ensure the latest Python code in **flaskdemo.py** is automatically reloaded when a file change is detected.**

[![](https://framabag.org/camo/af8489686946194a4fc1ddaf8bcb2f5ed474eac8/687474703a2f2f7777772e6769616e74666c79696e677361756365722e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031322f31312f466c61736b416a617844656d6f2e706e67/ "Flask Ajax Demo echo back Hello World")](https://framabag.org/camo/af8489686946194a4fc1ddaf8bcb2f5ed474eac8/687474703a2f2f7777772e6769616e74666c79696e677361756365722e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031322f31312f466c61736b416a617844656d6f2e706e67/)

Now let’s add a little code to ensure that the client is actually sending a **content-type** of **application/json**. You can do this by adding the following:

``` brush:
@app.before_request
def before_request():
    if request.path != '/':
        if request.headers['content-type'].find('application/json'):
            return 'Unsupported Media Type', 415
```

This as you can probably tell will run before the actual dispatch to the **/echo/** handler.

The **flaskdemo.py** should now look like this:

``` brush:
from flask import Flask, jsonify, render_template, request
app = Flask(__name__)

@app.before_request
def before_request():
    if request.path != '/':
        if request.headers['content-type'].find('application/json'):
            return 'Unsupported Media Type', 415

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/echo/', methods=['GET'])
def echo():
    ret_data = {"value": request.args.get('echoValue')}
    return jsonify(ret_data)

if __name__ == '__main__':
    app.run(port=8080, debug=True)
```

So if they are not calling the root entry point we verify that the content-type is JSON, however, you should verify in your application whether or not the incoming payload is actually valid JSON and not trust the **content-type**. If the **content-type** is not set to **application/json** then we return an **HTTP 415** code (unsupported media type).

Modify the **index.html** JavaScript to send a different **content-type**, perhaps something like this:

``` brush:
contentType: "application/xml; charset=utf-8"
```

The **index.html** file should look like this (also includes some error handling to catch the HTTP 415:

``` brush:
{% extends "layout.html" %}
{% block content %}
Enter a value to echo back:
Submit via AJAX
```


    {% endblock %}

**Try out the new code (make sure to refresh the browser so that latest HTML is loaded).**

**[![](https://framabag.org/camo/f87c8abe902f674a165b33ab0ea5ff436a520b79/687474703a2f2f7777772e6769616e74666c79696e677361756365722e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031322f31312f466c61736b416a617844656d6f322e706e67/ "Error message showing that the content-type is unsupported, HTTP 415")](https://framabag.org/camo/f87c8abe902f674a165b33ab0ea5ff436a520b79/687474703a2f2f7777772e6769616e74666c79696e677361756365722e636f6d2f626c6f672f77702d636f6e74656e742f75706c6f6164732f323031322f31312f466c61736b416a617844656d6f322e706e67/)**

**[![Post to Twitter](https://framabag.org/camo/b47730580d2741ae67de6c5625261ce52ddf6c9c/687474703a2f2f7777772e6769616e74666c79696e677361756365722e636f6d2f626c6f672f77702d636f6e74656e742f706c7567696e732f74776565742d746869732f69636f6e732f656e2f747769747465722f74742d74776974746572362e706e67/)](http://twitter.com/intent/tweet?text=Using+Python+to+build+a+web+project+using+jQuery+%28AJAX%29+and+Flask+http%3A%2F%2Fis.gd%2FJq5eD5 "Post to Twitter")**

**This entry was posted in [JavaScript](http://www.giantflyingsaucer.com/blog/?cat=27), [Open Source](http://www.giantflyingsaucer.com/blog/?cat=32), [Python](http://www.giantflyingsaucer.com/blog/?cat=35). Bookmark the [permalink](http://www.giantflyingsaucer.com/blog/?p=4310 "Permalink to Using Python to build a web project using jQuery (AJAX) and Flask").**

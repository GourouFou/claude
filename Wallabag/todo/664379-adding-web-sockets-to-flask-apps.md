---
title: "Adding web sockets to Flask apps"
url: "http://dev.hasenj.org/post/38188152502/adding-web-sockets-to-flask-apps"
domain: "dev.hasenj.org"
created_at: "2017-05-23T02:17:50+0200"
updated_at: "2017-05-23T02:17:50+0200"
language: ""
reading_time: 7
wallabag_id: 664379
status: unread
tags: []
---

# Adding web sockets to Flask apps

Source : [dev.hasenj.org](http://dev.hasenj.org/post/38188152502/adding-web-sockets-to-flask-apps)

This is a walkthrough for integrating push sockets with a Flask app using gevent-socketio

I will try my best to make this tutorial short and sweet and to the point. No fluff. Only the bare minimum. I won’t bother explaining what everything means (partly because even I haven’t completely wrapped my head around all of it)

You will find a git repository with each commit documenting a step in this walkthrough here: [https://bitbucket.org/hasenj/flask-sockets-tutorial](http://t.umblr.com/redirect?z=https%3A%2F%2Fbitbucket.org%2Fhasenj%2Fflask-sockets-tutorial&t=ZjFlMGI0YTY0MTFhNmYyYjdiYjU0Nzg2MzY5MzBjNDNkOWUxZTA1MSxQUjFlaDJ1bA%3D%3D)

That repo is a very simple flask app: a page that receives push messages from the server and displays these messages as they arrive (in real time).

The server will listen for shouts on `/shout?msg=`, and broadcast each shout/msg to all connected clients.

**Note:** I’m not an expert on the subject. I wrote this because I wanted to do a simple thing (send a message over a socket from inside a flask request handler) but the information on the net was scattered and I wanted to just get to the core of it and get the smallest possible example working.

**Note2:** The example here only works with one server instance. If you run multiple instances of the server, it won’t really work as expected. For multiple-server setups, people usually use some kind of a message queue or a redis server to act as a central server that can notify all instances of the app server of what message to send over what socket.

With that cleared out of the way, let’s proceed.

## 1. Setup a basic Flask project

Commit: [https://bitbucket.org/hasenj/flask-sockets-tutorial/commits/eb524632b66a608edbeb01032322b7f8](http://t.umblr.com/redirect?z=https%3A%2F%2Fbitbucket.org%2Fhasenj%2Fflask-sockets-tutorial%2Fcommits%2Feb524632b66a608edbeb01032322b7f8&t=ZTE4OTI2MjJkMzQ2Yjc4ZmJmNzc4NGZjMmFhODc3NWRhMzQ0Y2JmYSxQUjFlaDJ1bA%3D%3D)

This is very simple and there isn’t much to it. If you’ve worked with virtualenv, Flask and jQuery before, everything here should make perfect sense.

Source the venv_init.sh file to initialize your virtual environment and install flask:

     source venv_init.sh

Then run the server with:

    python main.py

The server is now running on [http://localhost:6020](http://t.umblr.com/redirect?z=http%3A%2F%2Flocalhost%3A6020&t=ZGEyZDYzZDg4YTg5MTZkZTRlNDQzNGVjYjA1NmYwNzcxMzk3MDYyYixQUjFlaDJ1bA%3D%3D)

In `main.js`, we have a Javascript function `addMessage` that receives a string and adds it to the screen. This is the function that we will call when we receive messages through the push socket.

Try it! Open the Javascript console on your browser and run:

    addMessage("Hello");

You should see the word “Hello” in big orange-ish color. Try it again, and the new message will appear on top of the “Hello”. The idea being, as the page receives messages, it will stack them on top of each other just like that.

## 2. Add socket.io to the client and server

Commit: [https://bitbucket.org/hasenj/flask-sockets-tutorial/commits/188ea626622dff233452baeae0a09873](http://t.umblr.com/redirect?z=https%3A%2F%2Fbitbucket.org%2Fhasenj%2Fflask-sockets-tutorial%2Fcommits%2F188ea626622dff233452baeae0a09873&t=ODUzZDg1MTkxZjFhMDBjODZiZTA5NjNjNGQyN2NkMzc4NzkzMDlkMyxQUjFlaDJ1bA%3D%3D)

Socket.io is a library that make working with sockets easier.

I grabbed the Javascript client from here:

    curl https://raw.github.com/LearnBoost/socket.io-client/0.9.11/dist/socket.io.min.js &gt; static/socket.io.js

For the server, we’ll use `gevent-socketio`. Install it via pip (while the virtual environment is active!) and don’t forget to add it requirements.txt

    pip install gevent-socketio

We have to switch the server from the built-in flask server to a gevent server. `gevent-socketio` comes with the `SocketIOServer` function that helps glue things together.

    app.debug = True
    port = 6020
    SocketIOServer(('', port), app, resource="socket.io").serve_forever()

However, this will lose the auto reloading. Luckily, werkzeug has a `run_with_reloader` decorator that can help us here:

    @werkzeug.serving.run_with_reloader
    def run_dev_server():
        app.debug = True
        port = 6020
        SocketIOServer(('', port), app, resource="socket.io").serve_forever()

So now our “main” entry just calls run_dev_server:

    if __name__ == "__main__":
        run_dev_server()

Also, and this is *very* important, we have to call `gevent.monkey.patch_all()`

    from gevent import monkey
    # ..
    monkey.patch_all()

I placed it at the top.

## 3. Setting up the socket endpoint on the server

Commit: [https://bitbucket.org/hasenj/flask-sockets-tutorial/commits/192eb79c5ba0e3ead19a59075c38e18b2145e57d](http://t.umblr.com/redirect?z=https%3A%2F%2Fbitbucket.org%2Fhasenj%2Fflask-sockets-tutorial%2Fcommits%2F192eb79c5ba0e3ead19a59075c38e18b2145e57d&t=MzQyOGMxZThiZTBhNWIzM2QwY2MxM2Y2ZWQ2OTY2M2M4YjAyMmI0YSxQUjFlaDJ1bA%3D%3D)

When a client connects to a socket.io enabled server, it will always go to `/socket.io/`. Even though you may never explicitly visit this url on the client side, this is where it goes when you connect to the server using socket.io.

    @app.route('/socket.io/<path:rest>')
    def push_stream(rest):
        try:
            socketio_manage(request.environ, {'/shouts': ShoutsNamespace}, request)
        except:
            app.logger.error("Exception while handling socketio connection",
                         exc_info=True)

Please note that we ignore the `rest` parameter. It’s something that socket.io takes care of.

The function `socketio_manage` takes care of setting up the socket for that connection. The second argument maps “urls” to “namespace classes”.

You can think of the url as a channel, and the namespace class manages sockets in that channel.

Read the docs: [https://gevent-socketio.readthedocs.org/en/latest/namespace.html](http://t.umblr.com/redirect?z=https%3A%2F%2Fgevent-socketio.readthedocs.org%2Fen%2Flatest%2Fnamespace.html&t=YmU5MzZiYTFhNWYzZGU1YWMwMTg3YWI1YTg1YTA1MmFjM2FiNTgyMSxQUjFlaDJ1bA%3D%3D)

The important bit in the following code is that we’re adding each new socket to a list that can be accessed globally (as a class variable) and we add a class method that can broadcast a message to all connected sockets:

    class ShoutsNamespace(BaseNamespace):
        sockets = {}
        def recv_connect(self):
            print "Got a socket connection" # debug
            self.sockets[id(self)] = self
        def disconnect(self, *args, **kwargs):
            print "Got a socket disconnection" # debug
            if id(self) in self.sockets:
                del self.sockets[id(self)]
            super(ShoutsNamespace, self).disconnect(*args, **kwargs)
        # broadcast to all sockets on this channel!
        @classmethod
        def broadcast(self, event, message):
            for ws in self.sockets.values():
                ws.emit(event, message)

The methods `recv_connect` and `disconnect` are called by the socketio framework. We’re overriding them to hook into events so that when a new client is connected, we add its socket to the list, and when it disconnects, we remove its socket from the list.

Note: the method `disconnect` does some necessary work behind the curtains, so it’s important to call the same method on the superclass!

Now we have things setup so that when clients connect to a socket on “/shouts”, we can broadcast something to all of them by calling `ShoutsNamespace.broadcast`

## 4. Connect the client to the server

Commit: [https://bitbucket.org/hasenj/flask-sockets-tutorial/commits/d158b2214120bcfcef41e038e39eeeaeca053771](http://t.umblr.com/redirect?z=https%3A%2F%2Fbitbucket.org%2Fhasenj%2Fflask-sockets-tutorial%2Fcommits%2Fd158b2214120bcfcef41e038e39eeeaeca053771&t=ODcwYTk1NzViZDgxNzQ3NzJjNGU5MTIwOTgzZTFiZmRhNjM5ZDcwNyxQUjFlaDJ1bA%3D%3D)

The client side code is probably the simplest part in all of this. Simply call `io.connect('/shouts');` to get a socket object, then write some event handlers on the socket.

    $(document).ready(function() {
        var socket = io.connect('/shouts');
        socket.on('connect', function() {
            console.log("socket connected");
        });
        socket.on('disconnect', function() {
            console.log("socket disconnected");
        });

        socket.on('message', function(data) {
            console.log("Got message:", data);
            addMessage(data);
        });
    });

The important thing here is the ‘message’ event handler: it calls our function `addMessage`.

In this case, we’re expecting 'data’ (the thing sent over the socket) to be a string. This is not a limitation! It can be a complex nested JSON object. I’m just using strings here to make things simple.

## 5. Broadcast messages from the server to the client

Commit: [https://bitbucket.org/hasenj/flask-sockets-tutorial/commits/9e2e854a46e1a8bc233dc5e879795db40ef00550](http://t.umblr.com/redirect?z=https%3A%2F%2Fbitbucket.org%2Fhasenj%2Fflask-sockets-tutorial%2Fcommits%2F9e2e854a46e1a8bc233dc5e879795db40ef00550&t=OGZhNWEwZTIyNTNlNzRlYjFkNjZkMmRiMDY1MTg3NWYxMTIzMWVhMixQUjFlaDJ1bA%3D%3D)

We’ll create the shout endpoint:

    @app.route("/shout", methods=["GET"])
    def say():
        message = request.args.get('msg', None)
        if message:
            ShoutsNamespace.broadcast('message', message)
            return Response("Message shouted!")
        else:
            return Response("Please specify your message in the 'msg' parameter")

This allows anyone to shout a message via the `/shouts` end point.

Try it yourself! Open [http://localhost:6020/shout?msg=PushIt](http://t.umblr.com/redirect?z=http%3A%2F%2Flocalhost%3A6020%2Fshout%3Fmsg%3DPushIt&t=N2NhZjEyNzk4NTNmMWVjZjU1YmExZTljYmU0Y2NkMmNlYjE0ZmNlNyxQUjFlaDJ1bA%3D%3D) in a new window and watch the main page get updated instantaneously! Open several pages and then shout a message again, and behold as they all updated in real time!

## Summary

In this tutorial we did the following:

- Change the flask app setup to use the SocktIOServer
- Create a simple socketio namespace class that can broadcast a message.
- Connect to the socket from the client side and receive push events.

## Notes

- We barely touched the surface! There’s a lot more! For instance gevent-socketio has [mixins](http://t.umblr.com/redirect?z=https%3A%2F%2Fgevent-socketio.readthedocs.org%2Fen%2Flatest%2Fmixins.html&t=Nzg2OGRlNWRmODVhZDJjOGZmMTFlODQyMjAwNDJiNTA0NDk1MGI5MyxQUjFlaDJ1bA%3D%3D) that can help with broadcasting.

- We used socket.io (a framework) instead of dealing with sockets directly. Socket.io handles events and namespaces, and it also handles automatically reconnecting to the socket server if it gets disconnected.

- It’s all self contained, and we’re using only python! No redis, no message queues server, no node.js! Just python! (talking about the server side here).

- Originally, I tried to make this work with pypy, but unfortunately gevent is not compatible with pypy.

- This setup seems to lose the werkzeug debugger. I tried to re-enable it using wekzeug’s [DebuggedApplication](http://t.umblr.com/redirect?z=http%3A%2F%2Fwerkzeug.pocoo.org%2Fdocs%2Fdebug%2F&t=ZGFkMzA4NTNjNTVjMzY4MTU5NDZlMmQ2YTg1ZjA0MjJhNmM3MDBmMCxQUjFlaDJ1bA%3D%3D) class, but it seemed to breaks sockets. I haven’t figured out why exactly.

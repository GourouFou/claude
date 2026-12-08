---
title: "Arduino Water Usage Sensor Tutorial | plotly"
url: "https://plot.ly/arduino/water-flow-tutorial/"
domain: "plot.ly"
created_at: "2017-05-23T02:17:34+0200"
updated_at: "2017-05-23T02:17:34+0200"
language: ""
reading_time: 2
wallabag_id: 664324
status: unread
tags: []
---

# Arduino Water Usage Sensor Tutorial | plotly

Source : [plot.ly](https://plot.ly/arduino/water-flow-tutorial/)

The choice is yours! You can use an Arduino sketch for this project, or a Node.js script.

## Using the Arduino sketch

Grab your choice of Arduino script here:

Open up `waterflow.ino` and let's go through it. First we initialize a plotly graph. If you're using a wifi shield, remember to change these wireless credentials to your own in the sketch!

``` content-box
plotly graph("username", "api_key", tokens, "filename", nTraces);
```

In the `setup()` function, we're going to initialize the graph. Once it's initialized, we're going to open the stream. `graph.openStream()` opens the plotly stream and `graph.plot()` is where all the data gets piped in. Let's check it out:

``` content-box
graph.init();
graph.openStream();
```

In the `loop()` function, we're going to start streaming our sensor data!

In this example, we are incrementing pulses as water flows through the sensor. Based on time, we can calculate the number of liters used.

``` content-box
void loop () {
    float liters = pulses;
    liters /= 7.5;
    liters /= 60.0;

    graph.plot(millis(), liters, tokens[0]);
    delay(100);
}
```

Your code is now all set up!

## Using the Node.js script

First, you need to [set up your Arduino for Node.js interaction](https://github.com/plotly/workshop/blob/master/arduino/README.md).

Next, download the [waterflow.js script](https://raw.githubusercontent.com/plotly/workshop/master/arduino/waterflow/waterflow.js).

Open `waterflow.js`, and let's go through it! First we create a new plotly object with your credentials:

``` content-box
var plotly = require('plotly')("username", "api_key");
```

The `init_data` object is what we send to plotly when we initialize the graph. We are sending empty arrays to act as containers for our data. You can also choose the maximum number of points to display.

Don't forget to change the `'streamtoken'` to your own!

``` content-box
var init_data = [{
    x : [],
    y : [],
    stream : {
        token : 'streamtoken',
        maxpoints : 5000
    }
}];
```

We're going to use `plotly.plot()` to initialize our graph and `plotly.stream()` to pipe our data.

First we'll set up our board (let johnny-five connect to the Arduino over serial). Once that's successful, we'll initialize the graph.

When our Plotly graph is ready, we'll initialize a stream!

In this example, we'll be reading Digital Pin 2, and each time there is a pulse, we will pass it to `flowSignal(value)`.

This will convert the pulses to liters used. In our `setInterval()` function, we're going to be piping our data to the stream once every second. `flow_stream` will emit data to the Plotly stream we initialized!

Check out the full `waterflow.js` for better error handling practices.

``` content-box
board.on("ready", function() {
    this.pinMode(2, five.Pin.INPUT);
    lastFlowPinState = 0;

    var x = this.digitalRead(2, function(value) {
        flowSignal(value);
        console.log(value);
    });

    setInterval(function() {
        var litres = pulses;
        litres /= 7.5;
        litres /= 60;
        var data = {x:getDateString(), y:litres};
        flow_stream.emit('data', JSON.stringify(data)+'\n');
    }, 1000);

    plotly.plot(data,layout,function (err, msg) {
        console.log(msg);
        var stream = plotly.stream('streamtoken', function (err, res) {
            console.log(res);
        });
        flow_stream.pipe(stream);
    });
});
```

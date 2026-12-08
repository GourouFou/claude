---
title: "The Raspberry Pi Web Server Speed Test"
url: "http://www.jeremymorgan.com/blog/programming/raspberry-pi-web-server-comparison/"
domain: "www.jeremymorgan.com"
created_at: "2017-05-23T02:17:54+0200"
updated_at: "2017-05-23T02:18:07+0200"
language: ""
reading_time: 8
wallabag_id: 664430
status: unread
tags: []
---

# The Raspberry Pi Web Server Speed Test

Source : [www.jeremymorgan.com](http://www.jeremymorgan.com/blog/programming/raspberry-pi-web-server-comparison/)

So last week I showed how to set up a web server on the Raspberry Pi. Many people pointed out that Apache probably isn’t the best option for the Pi. So I decided to do a little speed test to see which server would be the fastest if you were going to build a Raspberry Pi Webserver. This is a good way to compare how each server will run on low powered hardware.

  

### The Test

For the test environment, I setup my Pi on a private network connected only to laptop through a router. There is no other traffic on this network so I knew connection issues wouldn’t play a part in it. I tried to eliminate as many variables as I could including rebooting the pi and letting it cool down between runs.

Another thing to note: these are all **default installations** so we’re testing it right out of the box.

![raspberry-pi-web-server-01.png](https://framabag.org/camo/1b55021049f0c54cd22ab6e4d22ca5535d40a1f7/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30312e706e67/ "Raspberry Pi Web Server Speed Test")

For the test I used [Siege 2.68](http://www.joedog.org/siege-home/) as it is a great tool for this type of testing. For my test I only wanted to focus on static content, such as text and images. I may do a test with PHP in the future but I didn’t want to introduce that variable just yet and stick with what the web server is supposed to do, which is serve content.

  

### Test Content

For this experiment I really wanted to swamp this thing. So I created 4 different pages for tests.

- Small Text Test - html page 177 bytes (small, quick transactions)
- Large Text Test - html page 95,881 bytes (large, long transactions)
- Small Image Test - Small PNG load (849 bytes)
- Large Image Test - Large JPG load (179,000)

I then ran these tests with 200 concurrent connections for two minutes at full blast using the following test:

> siege -b -t2m -c200 192.168.1.100 \[filename\]

I tested the following software:

- Apache
- Nginx
- Monkey HTTP
- Lighttpd

I ran all of them out of the box from the default settings, installed from apt-get, with the exception of [Monkey HTTP](http://monkey-project.com/) which was compiled from source.

Let’s see which server is the fastest!

![raspberry-pi-web-server-02.png](https://framabag.org/camo/3861e3e1018bff3ae85b228221c72a979e6f7cad/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30322e706e67/ "Raspberry Pi Web Server Speed Test")

  

### Small Text Transactions

The first test shows how many transactions took place during our 2 minute test. This is a good indicator of speed because if the server is struggling, it won’t process requests. I ran both 100 concurrent connections and another set of tests at 200.

![raspberry-pi-web-server-04.png](https://framabag.org/camo/d816f05e77b5e358a5d8bccbfa05e94ebf23f4d0/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30342e706e67/ "Raspberry Pi Web Server Speed Test")

  

|          |       |       |
|----------|-------|-------|
| Apache   | 26724 | 26624 |
| Lighttpd | 32963 | 31807 |
| Monkey   | 39423 | 39310 |
| Nginx    | 40391 | 39449 |

As you can see, Monkey and Nginx are pretty much neck and neck, and considerably above Apache. The ones that seem to handle the jump in connections best are Monkey and Apache.

**Winner**: Nginx, but Monkey is very close and seems to scale better.

  

### Large Text Transactions

Here we have a pretty large HTML file full of text, so the numbers change drastically. Here are our results:

![raspberry-pi-web-server-05.png](https://framabag.org/camo/ddca58196531911124571fde19e074728db7977a/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30352e706e67/ "Raspberry Pi Web Server Speed Test")  

|          |      |      |
|----------|------|------|
| Apache   | 698  | 152  |
| Lighttpd | 625  | 563  |
| Monkey   | 2060 | 2007 |
| Nginx    | 3912 | 3886 |

We expect these numbers to be a bit lower but what’s most surprising is the hit that Apache and Lighttpd take. Nginx is the clear winner here, but Monkey at least makes a good effort.

At 152 transactions, it’s clear to see Apache is choking at this point. Some further configuration would change this, but out of the box it really struggles with this test.

**Winner**: Nginx

  

### Small PNG Transfers

This test was created to see how each server would handle very tiny files. For this test we use a tiny PNG file (849 bytes). Here are the results:

![raspberry-pi-web-server-06.png](https://framabag.org/camo/ffa7dff82075a744b8b8bd20ee10632fe408368b/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30362e706e67/ "Raspberry Pi Web Server Speed Test")

  

|          |       |       |
|----------|-------|-------|
| Apache   | 32275 | 32840 |
| Lighttpd | 40838 | 41497 |
| Monkey   | 51130 | 51065 |
| Nginx    | 44461 | 45010 |

Monkey is the clear winner here in both throughput and scalability. The difference between 100 and 200 concurrent connections is next to nothing. What does that tell you about how it’s scaling?

**Winner**: Monkey

  

### Large JPG Transfers

This test uses a large JPG (178k) and these results show a drastic difference when more connections are added.

![raspberry-pi-web-server-07.png](https://framabag.org/camo/25f2de5f2a026fe140dc593ae75dda6c39d126d4/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30372e706e67/ "Raspberry Pi Web Server Speed Test")

  

|          |      |      |
|----------|------|------|
| Apache   | 1467 | 1390 |
| Lighttpd | 1503 | 1357 |
| Monkey   | 1442 | 1338 |
| Nginx    | 1451 | 1396 |

Here we see Apache starting to pull ahead more, but Lighttpd wins the round at 100 concurrent while Nginx ekes out a marginal victory at 200.

**Winner** - Lighttpd @ 100, Nginx @ 200

  

### Availability

This test is a very good indicator of overall performance. If the web server is actively refusing connections it’s a clear sign it’s overloaded.

At 100 concurrent connections, they all do fairly well:

![raspberry-pi-web-server-08.png](https://framabag.org/camo/fb3e367bcada600718334675e5b967a4ba576e96/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30382e706e67/ "Raspberry Pi Web Server Speed Test")

  

|          | small text | large text | small png | large jpg |
|----------|------------|------------|-----------|-----------|
| Apache   | 100        | 100        | 100       | 98.39     |
| Lighttpd | 100        | 100        | 100       | 99.93     |
| Monkey   | 100        | 99.95      | 100       | 99.65     |
| Nginx    | 100        | 100        | 100       | 97.55     |

The values here are percentages available. They all do fairly well though Nginx takes a noticeable drop when handling the large JPG file.

That same test with 200 concurrent connections shows a bit more variance.

![raspberry-pi-web-server-09.png](https://framabag.org/camo/fb31268aea766f15484a535f9a1afaf9b7a111a7/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30392e706e67/ "Raspberry Pi Web Server Speed Test")

  

| small text | large text | small png | large jpg |       |
|------------|------------|-----------|-----------|-------|
| Apache     | 99.98      | 21.53     | 100       | 98.39 |
| Lighttpd   | 99.95      | 100       | 99.93     | 99.41 |
| Monkey     | 99.88      | 98.87     | 99.97     | 98.60 |
| Nginx      | 99.89      | 98.38     | 99.92     | 97.55 |

It’s a little hard to see the differences because Apache takes a nose dive with the large text. This isn’t a fluke, I tried several different runs and Apache refused connections pretty frequently. I suspect a simple config change (more servers) will fix this.

**Winner**: Lighttpd

  

### Data Transferred

As I stated earlier the chances of your site getting 200 connections all at once is pretty rare for most sites and if you were operating at that level you certainly wouldn’t be using a Raspberry Pi as your server. This is merely a hacking exercise to show how these servers handle the load on this smaller hardware.

This test will show how much data was transferred during our testing. These results are pretty interesting:

![raspberry-pi-web-server-10.png](https://framabag.org/camo/b120f38f230cc959dbf022a74547e18ccb2f2d23/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31302e706e67/ "Raspberry Pi Web Server Speed Test")

The winner in the small text arena is pretty close, but in the large text, you see Monkey really takes it away:

![raspberry-pi-web-server-11.png](https://framabag.org/camo/52553edb2fa74a916e546de0777a7215ab207cd8/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31312e706e67/ "Raspberry Pi Web Server Speed Test")

Monkey really shines when it comes to pushing out large amounts of text. Something to keep in mind.

Here we show large JPG transfer data. The small PNG throughput was not picked up by Siege, so we aren’t able to find anything from that.

![raspberry-pi-web-server-12.png](https://framabag.org/camo/46f9c0ba87566e3cc638d79e7ac7e391186ec012/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31322e706e67/ "Raspberry Pi Web Server Speed Test")

This one was a little surprising. At 100 concurrent connections Lighttpd takes it by a long shot, but at 200 concurrent connections Apache really pulls through. The reason this is surprising is because in past tests we’ve seen where Apache chokes, so the fact that it still delivers so much data when it is connected is a good sign.

**Winner**: Monkey for Text, Apache for Images

  

### Response Time: Text

This is a very important test, because it shows how well the server is responding to requests. A slow response time means it’s getting overloaded so this shows how well the servers perform under pressure.

![raspberry-pi-web-server-13.png](https://framabag.org/camo/0ea428f0c9744eae664585ca854d6043fe0540ff/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31332e706e67/ "Raspberry Pi Web Server Speed Test")

Here are results we’ve come to expect at this point. Nginx and Monkey do very well, especially at 100 concurrent users. But even under a heavy load they keep their times low while Apache chokes.

Using some larger text, we confirm what we already know:

![raspberry-pi-web-server-14.png](https://framabag.org/camo/d3a4d2a2a85ce3129a88b3365da96c4f60834c3c/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31342e706e67/ "Raspberry Pi Web Server Speed Test")

Nginx and Monkey both love large amounts of text.

**Winner**: Nginx

  

### Response Time: Small Images

The response time in this test is pretty important because the servers were being bombarded with requests for small images. If this sounds like something that happens a lot, you’d be right. Usually when you’re dealing with large images it’s only a few, but many small image requests are an everyday thing for your site.

![raspberry-pi-web-server-15.png](https://framabag.org/camo/7a94344e6e8735794a8f9e92e51a04f305458579/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31352e706e67/ "Raspberry Pi Web Server Speed Test")

Here we see Monkey once again doing great, and Nginx not far behind. This is consistent with many of our other tests. But how about large images?

![raspberry-pi-web-server-16.png](https://framabag.org/camo/9d6ea5d2fe1c4ff2e9e3de235693b6d433a974a0/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31362e706e67/ "Raspberry Pi Web Server Speed Test")

This is the first time we really see all the servers so close to each other. Clearly they all struggle with fast responses with large images, but in this case lighttpd seems to do the best.

**Winner**: I’m going to say Monkey, because smaller images are more frequently found and it does fairly well with large images anyway.

  

### Concurrency

This test shows how many concurrent users we were actually able to achieve. The results are not surprising:

![raspberry-pi-web-server-17.png](https://framabag.org/camo/58d737b79b97cdf36968d22c3182e60222ac1f27/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31372e706e67/ "Raspberry Pi Web Server Speed Test")

They all seem to handle small amounts of text just fine, but at large amounts, once again Apache chokes.

The same test for images tells a different story:

![raspberry-pi-web-server-18.png](https://framabag.org/camo/8b0d0348c70d0e62132d39e1858b84625ff7afb3/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31382e706e67/ "Raspberry Pi Web Server Speed Test")

Here we see that overall Apache outperforms the others in both small and large images. It would seem that for stability and consistency Apache does well with images.

**Winner**: Apache

  

### Failed Transactions

This is an important metric;we want to know how many times the server failed during our test. Here’s a sample for our large HTML and JPG tests:

![raspberry-pi-web-server-19.png](https://framabag.org/camo/ecb200d42241c58c9c1c6279e2b54d89b08687ef/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d31392e706e67/ "Raspberry Pi Web Server Speed Test")

Ouch. I re-ran this test several times and it always came out like this. Simply put: Apache in it’s default state does not like large chunks of text. The other servers do just fine.

**Winner**: Lighttpd

![raspberry-pi-web-server-03.png](https://framabag.org/camo/3b7846234be658f5511540fcefe0431ed0979b51/68747470733a2f2f7777772e6a6572656d796d6f7267616e2e636f6d2f696d616765732f7261737062657272792d70692d7765622d7365727665722d30332e706e67/ "Raspberry Pi Web Server Speed Test")

  

### Summary

**Winner**: Nginx

Overall I think the fastest and most reliable solution is Nginx. I only say this because it’s more mature than Monkey and has some stability going for it. Monkey however is catching up fast. There seems to be a lot of enthusiasm for the project and as you can see by these tests it does very well especially with text.

In the image arena Apache still seems to dominate. I’m not sure why that is, but it clearly handles this function very well. With some tuning you can make Apache handle text well too, but I still think it’s a product that’s past its prime. If I had to recommend anything it would be Nginx, but soon I may be changing that depending on how Monkey progresses.

I would love to hear your feedback on these tests, and if you’d like to try tests of your own, grab a copy of siege and get going. For the next project like this I will likely be doing some tuning on each of these servers to see what kind of numbers we get then. If you have any ideas, send them my way!

### Update:

The folks at the BarracudaDrive Cloud Server Blog did a similar test and showed their BarracudaDrive product [outperformed all of these servers](http://barracudadrive.com/blog/2013/03/Apache-Nginx-Lighttpd-Monkey-and-BarracudaDrive-Speed-Test). Definitely worth checking out.

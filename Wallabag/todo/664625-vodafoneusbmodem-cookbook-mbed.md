---
title: "VodafoneUSBModem - Cookbook | mbed"
url: "http://mbed.org/cookbook/VodafoneUSBModem"
domain: "mbed.org"
created_at: "2017-05-23T02:18:26+0200"
updated_at: "2017-05-23T02:18:26+0200"
language: ""
reading_time: 4
wallabag_id: 664625
status: unread
tags: []
---

# VodafoneUSBModem - Cookbook | mbed

Source : [mbed.org](http://mbed.org/cookbook/VodafoneUSBModem)

The Vodafone K3770 and K3772-Z modems allow you to connect your mbed to the internet from (almost) any location in the world.

The K3770/K3772-Z modems can be purchased directly from :

Many supermarkets and independent phone stores also sell these modems.

|                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![mbed Vodafone K3770](https://framabag.org/camo/906ffc69e8099c001f1172ef4e012198db58447c/68747470733a2f2f646576656c6f7065722e6d6265642e6f72672f6d656469612f75706c6f6164732f33676d6f62696c652f785f7363616c65645f6d6265645f766f6461666f6e655f6b333737302e6a70672e7061676573706565642e69632e6a5f6655325f534758762e6a7067/ "mbed Vodafone K3770") | ![/media/uploads/chris/vf-schematic.jpg](https://framabag.org/camo/0ea055b0ec58530f0ef71cd5ff46408b5d941c19/68747470733a2f2f646576656c6f7065722e6d6265642e6f72672f6d656469612f75706c6f6164732f63687269732f7876662d736368656d617469632e6a70672e7061676573706565642e69632e4a7055537634594746652e6a7067/ "/media/uploads/chris/vf-schematic.jpg") |

Because of the high current that the USB dongle requires, it is not possible to power it from the Vu pin on the mbed. In the example show, an external linear regulator board has been used to provide a high current regulated 5v supply from a 9v wall adaptor. The parts shown are :

This example application uses the VodafoneUSBModem and the HTTPClient interface, enabling the mbed to fetch a URL over HTTP, and print the contents.

There are various other "hello world" programs that demonstrate SMS, NTP, Socket and Websocket interfaces, as well as management commands (check balance, link status, etc). See "Resources" section below.

You'll notice that this "Hello World" program is a little more complex that others, as we're using the mbed RTOS to manage the memory and processing resources/requirement of the USB Modem driver and the TCP/IP stack.

#### [Import program](https://developer.mbed.org/compiler/#import:/users/donatien/code/VodafoneUSBModemHTTPClientTest/)[](https://developer.mbed.org/users/donatien/code/VodafoneUSBModemHTTPClientTest/docs/tip/main_8cpp_source.html)

``` fragment
00001 #include "mbed.h"
00002 #include "VodafoneUSBModem.h"
00003 #include "HTTPClient.h"
00004 
00005 void test(void const*) 
00006 {
00007     VodafoneUSBModem modem;
00008     HTTPClient http;
00009     char str[512];
00010     
00011     int ret = modem.connect("pp.vodafone.co.uk");
00012     if(ret)
00013     {
00014       printf("Could not connect\n");
00015       return;
00016     }
00017     
00018     
00019     printf("Trying to fetch page...\n");
00020     ret = http.get("http://mbed.org/media/uploads/donatien/hello.txt", str, 128);
00021     if (!ret)
00022     {
00023       printf("Page fetched successfully - read %d characters\n", strlen(str));
00024       printf("Result: %s\n", str);
00025     }
00026     else
00027     {
00028       printf("Error - ret = %d - HTTP return code = %d\n", ret, http.getHTTPResponseCode());
00029     }
00030     
00031     
00032     HTTPMap map;
00033     HTTPText text(str, 512);
00034     map.put("Hello", "World");
00035     map.put("test", "1234");
00036     printf("Trying to post data...\n");
00037     ret = http.post("http://httpbin.org/post", map, &text);
00038     if (!ret)
00039     {
00040       printf("Executed POST successfully - read %d characters\n", strlen(str));
00041       printf("Result: %s\n", str);
00042     }
00043     else
00044     {
00045       printf("Error - ret = %d - HTTP return code = %d\n", ret, http.getHTTPResponseCode());
00046     }
00047     
00048     modem.disconnect();  
00049 
00050     while(1) {
00051     }
00052 }
00053 
00054 
00055 int main()
00056 {
00057   Thread testTask(test, NULL, osPriorityNormal, 1024 * 4);
00058   DigitalOut led(LED1);
00059   while(1)
00060   {
00061     led=!led;
00062     Thread::wait(1000);  
00063   }
00064 
00065   return 0;
00066 }
```

#### [Import library](https://developer.mbed.org/compiler/#import:/users/mbed_official/code/VodafoneUSBModem/;mode:lib)[](http://mbed.org/users/mbed_official/code/VodafoneUSBModem/docs/tip/classVodafoneUSBModem.html)

[TABLE]

## Network APN[¶](https://developer.mbed.org/cookbook/VodafoneUSBModem#network-apn "Permalink to this heading")

To connect to the internet you must establish a PPP connection. You can then use [BSD Sockets](http://mbed.org/users/donatien/notebook/bsd-sockets-api/) or any high-level component ([HTTP Client](http://mbed.org/users/donatien/notebook/http-client/), [NTP Client](http://mbed.org/users/donatien/notebook/ntp-client/)).

To establish this connection, one single function is used:

#### 

``` mbed-code
int ret = modem.connect("pp.vodafone.co.uk");
```

*pp.vodafone.co.uk* is the APN value for a Vodafone Pay as you Go SIM. Change it to the relevant value if your SIM is different:

| SIM Type         | Contract Type | Plan                                | APN               | User | Password |
|------------------|---------------|-------------------------------------|-------------------|------|----------|
| Mobile Broadband | Pay as you go | £5 for 250MB, lasting up to 30 days | smart             | web  | web      |
| Mobile Broadband | Pay as you go | £15 for 2GB, lasting up to 30 days  | ppbundle.internet | web  | web      |
| Mobile Broadband | Pay as you go | £15 for 1GB, lasting up to 90 days  | pp.internet       | web  | web      |
| Mobile Broadband | Pay monthly   | Any                                 | internet          | web  | web      |
| Phone            | Pay as you go | Any                                 | pp.vodafone.co.uk | web  | web      |
| Phone            | Pay monthly   | Any                                 | internet          | web  | web      |

For details please check Vodafone's [dedicated page](http://help.vodafone.co.uk/system/selfservice.controller?CONFIGURATION=1000&LEVEL_ID=1132&PARTITION_ID=1&CMD=VIEW_ARTICLE&LANGUAGE=en&COUNTRY=us&FEATURE_TOP_ID=1131&PARENT_TOPIC_ID=1131&TOPIC_ID=1139&ARTICLE_ID=2655&DISPLAY=SUBTOPICARTICLES&HANDLERMODE=NOJSPAGE).

The variable, "ret", allows you to check whether the connection was successful or not (0 on success, a negative value on error).

Please note that the "connect" command can take a few minutes to complete in worst case scenarios, as it initializes the modem and then waits for network registration.

## Other Examples[¶](https://developer.mbed.org/cookbook/VodafoneUSBModem#other-examples "Permalink to this heading")

Click [here](http://mbed.org/users/donatien/code/NTPClient/dependents) to the programs that are using the [NTPClient](http://mbed.org/users/donatien/code/NTPClient)

Click [here](http://mbed.org/users/samux/code/WebSocketClient/dependents) to the programs that are using the [WebsocketClient](http://mbed.org/users/samux/code/WebSocketClient)

---
title: "IIS 7.5 Detailed Error - 404.0"
url: "http://www.killerloops.net/Article%20Monome.html"
domain: "www.killerloops.net"
created_at: "2017-05-23T02:18:36+0200"
updated_at: "2017-05-23T02:18:36+0200"
language: ""
reading_time: 0
wallabag_id: 664731
status: unread
tags: []
---

# IIS 7.5 Detailed Error - 404.0

Source : [www.killerloops.net](http://www.killerloops.net/Article%20Monome.html)

Error Summary

## HTTP Error 404.0 - Not Found

### The resource you are looking for has been removed, had its name changed, or is temporarily unavailable.

Detailed Error Information

|              |                   |
|--------------|-------------------|
| Module       | IIS Web Core      |
| Notification | MapRequestHandler |
| Handler      | StaticFile        |
| Error Code   | 0x80070002        |

|                                      |                                                   |
|--------------------------------------|---------------------------------------------------|
| Requested URL                        | http://www.killerloops.net:80/Article Monome.html |
| Physical Path                        | c:\inetpub\locked\Article Monome.html             |
| Logon Method                         | Anonymous                                         |
| Logon User                           | Anonymous                                         |
| Failed Request Tracing Log Directory | faultRequestLogPath                               |

Most likely causes:

- The directory or file specified does not exist on the Web server.
- The URL contains a typographical error.
- A custom filter or module, such as URLScan, restricts access to the file.

Things you can try:

- Create the content on the Web server.
- Review the browser URL.
- Create a tracing rule to track failed requests for this HTTP status code and see which module is calling SetStatus. For more information about creating a tracing rule for failed requests, click [here](http://go.microsoft.com/fwlink/?LinkID=66439).

Links and More Information This error means that the file or directory does not exist on the server. Create the file or directory and try the request again.

[View more information »](http://go.microsoft.com/fwlink/?LinkID=62293&IIS70Error=404,0,0x80070002,7601)

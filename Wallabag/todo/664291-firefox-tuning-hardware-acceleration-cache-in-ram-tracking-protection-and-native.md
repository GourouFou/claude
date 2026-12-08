---
title: "Firefox Tuning – Hardware Acceleration, Cache in RAM, Tracking Protection and Native Theme for GNOME 3"
url: "https://tlhp.cf/firefox-tuning/"
domain: "tlhp.cf"
created_at: "2017-05-23T02:17:34+0200"
updated_at: "2017-05-23T02:17:34+0200"
language: ""
reading_time: 2
wallabag_id: 664291
status: unread
tags: []
---

# Firefox Tuning – Hardware Acceleration, Cache in RAM, Tracking Protection and Native Theme for GNOME 3

Source : [tlhp.cf](https://tlhp.cf/firefox-tuning/)

\[embedded content\]

Some days ago I tried to use Chromium browser and was surprised – it’s really fast! But he needs a lot of memory for working with many tabs. If you need more from your Firefox please read this article.

**Hardware acceleration**. This feature is default disabled in many systems and you need to check it. Go to `about:support` under the `Graphics` section and look for `GPU Accelerated Windows`. If you see `GPU Accelerated Windows 0/1 Basic`, `0/2 Basic` – acceleration is disabled, `1/1 OpenGL (OMTC)`, `1/2 OpenGL (OMTC)`, `2/2 OpenGL (OMTC)` – enabled.  

To enable it you need going to `about:config` and setup  
`layers.acceleration.force-enabled = true`  
`layers.offmainthreadcomposition.enabled = true`.

We also need variable `MOZ_USE_OMTC=1` in `/etc/profile.d/firefox.sh` in old versions of Firefox. Restart your system to make effect. If you have some troubles with Firefox after this – please disable hardware acceleration.

**Cache in RAM.** Everytime if you open web page some data writing in your hard drive or SSD. It can be slow, but we can use RAM instead. Go to `about:config` and set:

- `browser.cache.disk.enable = false`
- `browser.cache.memory.enable = true`
- `browser.cache.memory.capacity = 102400`

`browser.cache.memory.capacity` you need to create manually; `102400` – RAM size in KB, you also cat set it to `-1` for automatic cache size selection. In my user case 100-200 MB of cache works nice.

**Tracking protection.** Little example: you visit to website A, website B and open https://google.com. Google maybe know which website you have to visited before. Why? Your web browser have a tons of unique characteristics: User Agent, version, screen size and many others. With js scripts in every website isn’t to hard track you web life.

Firefox have a built-in tracking protection – you need to set up `privacy.trackingprotection.enabled true` in `about:config`. I aslo hightly recommend to use [Privacy Badger](https://www.eff.org/privacybadger) – add-on from the [Electronic Frontier Foundation](https://www.eff.org/).

**Firefox native look in GNOME.** New interface of Firefox – Australis – isn’t an example of superb design in my opinion. But we can fix it.

[![Firefox in GNOME style](https://framabag.org/camo/f1d90f91202ff71f91b415ab7aaf9bda0aff52a5/68747470733a2f2f6769746875622e636f6d2f7061756c636172726f74792f41727469636c65732f7261772f6d61737465722f46697265666f785f74756e696e672f72312e6a7067/)](https://github.com/paulcarroty/Articles/raw/master/Firefox_tuning/1.png)  
Firefox in GNOME style

Looks nice, right? And very useful for GNOME users. We need to install [HTitle](https://addons.mozilla.org/firefox/addon/htitle/) add-on, [GNOME 3 Firefox theme (Adwaita-style)](https://addons.mozilla.org/firefox/addon/adwaita/) and the [GNOME Theme Tweak addon](https://addons.mozilla.org/firefox/addon/gnome-theme-tweak/) for some custom settings:

[![GNOME Theme Tweak settings](https://framabag.org/camo/039c45a89ff6a5b62b92c33514b71b7da6cfc250/68747470733a2f2f6769746875622e636f6d2f7061756c636172726f74792f41727469636c65732f7261772f6d61737465722f46697265666f785f74756e696e672f322e706e67/)](https://framabag.org/camo/039c45a89ff6a5b62b92c33514b71b7da6cfc250/68747470733a2f2f6769746875622e636f6d2f7061756c636172726f74792f41727469636c65732f7261772f6d61737465722f46697265666f785f74756e696e672f322e706e67/)

Great! We get Firefox with new face! Thanks [Fedora Magazine](http://fedoramagazine.org/make-firefox-look-native-fedora/) for the tip. If you know another tips and tricks – feel free to write in comments.

**Tips** from [Galen](https://plus.google.com/u/0/b/103997727183851799640/100742480351098237959/posts): The theme for gnome 3 looks very bad if you use a dark theme. For example the icons are almost invisible. For now I start firefox in this way: `$ GTK_THEME=Adwaita firefox` to force a light theme.  
P.S. You can also modify `firefox.desktop` with something like: `Exec=env GTK_THEME=Adwaita firefox %U`.

Read more: [Top 25 Funny And Interesting Linux/\*nix Terminal Commands](https://tlhp.cf/funny-and-interesting-linux-commands/)

[Developers of Astra Linux violate GPL, Microsoft Fonts License and Debian Trademark](https://tlhp.cf/astra-linux-violate-gpl/)

[GNOME News — Unbelievable News Reader for GNOME](https://tlhp.cf/gnome-news/)

---
title: "How to Set a Custom Logon Screen Background on Windows 7, 8, or 10"
url: "http://www.howtogeek.com/112110/how-to-set-a-custom-logon-screen-background-on-windows-7/"
domain: "www.howtogeek.com"
created_at: "2017-05-23T02:18:22+0200"
updated_at: "2017-05-23T02:18:23+0200"
language: ""
reading_time: 3
wallabag_id: 664484
status: unread
tags: []
---

# How to Set a Custom Logon Screen Background on Windows 7, 8, or 10

Source : [www.howtogeek.com](http://www.howtogeek.com/112110/how-to-set-a-custom-logon-screen-background-on-windows-7/)

![image](https://framabag.org/camo/6d3220f1d633e9cfd40888352e95a9638e16a994/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3635307832353078696d6167653333362e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e725858746242447763302e706e67/ "image")

Windows makes it possible to change the welcome screen that appears when you start your computer without any third-party software, but this setting is well hidden in Windows 7 — although much easier in Windows 8 or 10. You can set any image you like as your background.

If you are using Windows 8 or 10 and want to accomplish the same thing, we’ve got you covered with a tutorial on [changing the lock screen in Windows 8 or 10](http://www.howtogeek.com/134727/how-to-customize-the-lock-screen-on-windows-8/), or you can just keep reading.

### Setting a Custom Logon Background for Windows 8 or 10

![Windows_10](https://framabag.org/camo/c7ea4a406052c0fa824fcdcff7ba818d3189a435/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031352f30322f363530783139317857696e646f77735f3130322d363530783139312e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e31617a416334787279702e706e67/)

Windows 8 and Windows 10 make this process a lot easier — all you have to do is open up the PC Settings and go to Personalization and then Lock Screen. For Windows 8, you’ll need to open up Settings from the Start Screen or from the Charms. For Windows 10, you’ll need to open it from the Start Menu.

The screens look slightly different in Windows 8 than they do in Windows 10, but it’s the same exact thing.

![Windows_10](https://framabag.org/camo/c8b1b0580c1f093994d040936c2381fb99555bd1/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031352f30322f363530783335307857696e646f77735f31302d363530783335302e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e3562614b5238617836422e706e67/)

### Enabling Custom Backgrounds in Windows 7

For Windows 7, this setting is intended for original equipment manufacturers (OEMs) to customize their systems, but there’s nothing stopping you from using it yourself. All you have to do is change a single registry value and put an image file in the correct location.

This feature is disabled by default, so you’ll have to enable it from the Registry Editor. You can also use the Group Policy Editor if you have a Professional version of Windows – scroll down a bit for the Group Policy Editor method.

Launch the Registry Editor by typing regedit into the search box in the Start menu and pressing Enter.

![image](https://framabag.org/camo/9f915d096b817a6ba4044ca6d1393c161d51725b/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3431317831353878696d6167653333372e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e6d5562703274426354682e706e67/ "image")

In the Registry Editor, navigate to the following key:

> HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI\Background

![image](https://framabag.org/camo/a3e4de1511cd2e05276859ae049e4ee34827e78b/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3537377833353578696d6167653333382e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e5066585f524f4d6d4d572e706e67/ "image")

You’ll see an DWORD value named OEMBackground. If you don’t see it, right-click in the right pane, point to the New submenu and create a new DWORD value with this name.

Double-click the OEMBackground value and set its value to 1.

![image](https://framabag.org/camo/0a03cdbe2d32cf1c5a336fb65690f4f6cfb6b0ec/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3537377833353578696d6167653333392e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e384730574a6c363266362e706e67/ "image")

Note that selecting a new theme in the Appearance and Personalization window will “unset” this registry value. Selecting a theme will change the value of the key to the value stored in the theme’s .ini file, which is probably 0 – if you change your theme, you’ll have to perform this registry tweak again.

![image](https://framabag.org/camo/251759d0b1cc295ba8224e4e52562c605c6ed331/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3635307835303078696d6167653334302e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e647233355056456947412e706e67/ "image")

Changing the setting in group policy will allow it to persist even when you change your theme, but the Group Policy Editor is only available in Professional editions of Windows.

If you have access to the Group Policy Editor, launch gpedit.msc from the Start menu.

![image](https://framabag.org/camo/45c58612632cb92c122306addada00d16cd7e94a/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3431317831353878696d6167653334312e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e5a7a4e4654454d3552712e706e67/ "image")

Navigate to the following section in the Group Policy Editor window:

> Computer Configuration\Administrative Templates\System\Logon

![image](https://framabag.org/camo/37983036101f30029600503a6f3f0cb44c5b34c5/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3634397835313178696d6167653334322e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e7963736c7770755530362e706e67/ "image")

You’ll find a setting named “Always use custom login background.” Double-click it and set it to Enabled.

![image](https://framabag.org/camo/3570117a9f7f4437f9379d603513223b671df998/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3635307835393678696d6167653334332e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e416d70443361556c61612e706e67/ "image")

### Setting An Image

Your image file must be less than 256 KB in size. It’s also a good idea to use an image file that matches the resolution of your monitor, so it won’t look stretched.

Windows looks for the custom logon screen background image in the following directory:

> C:\Windows\System32\oobe\info\backgrounds

By default, the info and backgrounds folders don’t exist. Navigate to the C:\Windows\System32\oobe folder and create them yourself by right-clicking inside the folder, pointing to New, and selecting New Folder.

![image](https://framabag.org/camo/d6176395245b63573f06699529b6ed245ef73ac5/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3635307835303078696d6167653334342e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e31524a755a4b75365f572e706e67/ "image")

Copy your desired background image to the backgrounds folder and name it backgroundDefault.jpg.

![image](https://framabag.org/camo/498b3fe267e4d3a601070f8884f3ee110ef2e3ec/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3635307835303078696d6167653334352e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e694953736354474d39522e706e67/ "image")

(I can see the inevitable question coming in the comments, so if you like this wallpaper image, you can [get it here](http://interfacelift.com/wallpaper/details/633/ocean_hope.html).)

The change will take effect immediately – no system reboot required. The first time you log out or lock your screen (try the WinKey-L keyboard shortcut), you’ll see your new background.

![Logon screen](https://framabag.org/camo/2ffa1bd6b7d9e95a134cadfdb397b196964ce46d/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f36353078353230784c6f676f6e2d73637265656e2e6a70672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e5543724e71676a4a49332e6a7067/ "Logon screen")

### Third-Party Tools (for Windows 7 Users)

You don’t have to do this by hand. There are a variety of third-party tools that automate this process for you, like [Windows Logon Background Changer](http://www.howtogeek.com/howto/7751/customize-the-windows-7-logon-screen/), which we’ve covered in the past. Windows Logon Background Changer and other utilities just change this registry value and put the image file in the correct location for you.

![image](https://framabag.org/camo/279ba1aeb338365abd2f54d88bd1f51247ad93e1/687474703a2f2f7777772e686f77746f6765656b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031322f30342f3635307834383878696d6167653334362e706e672e7061676573706565642e67702b6a702b6a772b706a2b6a732b726a2b72702b72772b72692b63702b6d642e69632e707468757346327a41612e6a7067/ "image")

------------------------------------------------------------------------

To get the default logon screen back, just delete the backgroundDefault.jpg file. Windows will use the default background if no custom background image is available.

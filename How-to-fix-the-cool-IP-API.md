**tl;dr: [click](#how-to-enable-the-cool-api)**

# the information is no longer relevant, if geolocation does not work for you, try rummaging around in the vpn settings / allowing insecure content is still an option

# How IP lookup works?
To determine the location of the interlocutor, the extension can use two services: [ip-api.com](http://ip-api.com) (cool) and [ipapi.co](https://ipapi.co) (not cool).

**[ip-api.com](http://ip-api.com) is the best option for us because:**
* it's free for non-commercial use
* allows 45 requests per minute (more than enough)
* provides the most complete information about the IP address 
  - information about the other party's network, such as whether the other party is using a vpn / tor and whether the interlocutor's network is mobile.

**[ipapi.co](https://ipapi.co) is the alternative way:**
* doesn't require any setup and just works
* allows only 1k requests per day (64x less than ip-api)
* can't tell if your interlocutor is using mobile connection

Knowing whether the interlocutor's network is mobile is very important, because a huge number of COM (Chatruletka/ome.tv/Minichat) users are users of mobile applications with 50M+ users.  

If the user uses mobile Internet, then information about the city by his IP is practically useless (and is not displayed by default), while in the case of wired Internet, resolving the city/agglomeration has almost one hundred percent accuracy.

# Why ip-api.com not works by default if it's so great?
ip-api.com has a huge disadvantage - the free plan does not include SSL (https), which browsers require for your security.  

You can learn about the difference between http and https yourself, but the bottom line is that in the modern world of web browsers, if you go to an https page (securely), then scripts from this page cannot use http (unsafe). This is very important for security, because data transmitted over http can be intercepted and read (no encryption).

In our case, there is no point in this level of security, because you already communicate with the interlocutor directly via webrtc, whose ip your Internet provider sees perfectly and the content of the request to the geolocation service does not matter.

The free version of the IP geolocation service we use does not support SSL (https).

To protect your data from hackers, browsers prohibit its extensions from interacting with the Internet via unsecured http.  

Since there is nothing dangerous for you in the IP address of your interlocutor, which the extension sends to a third-party service, I recommend you to fix it manually.

# How to enable the cool api?
The cool API doesn't support https which all modern browsers/some extensions require.  

The cool API is important because it can detect mobile internet IPs which rarely display the correct city.

**You should bypass this problem yourself:**

* Allow insecure content on videochatru.com (2 methods below).
* Disable any vpn (or tweak it if it blocks http requests) and exclude videochatru.com from adblockers (Brave shields etc).  
  * In fact, this is not always necessary, so it makes sense to do step 1 first, and then turn to the step 2 if it didn't work.

**Allow insecure content:**

Method 1:
1. Allow insecure content for this site [in the site settings](https://support.google.com/chrome/answer/114662?Co=Genie.Platform%3DDesktop#zippy=%2cpermissions-that-can-be-changed) ([video](https://www.youtube.com/watch?v=Ch5FB7SRYVc)).  
![image](https://user-images.githubusercontent.com/40423143/169861196-cf54bad5-5f73-4736-b472-8c1702dc0c4e.png)  
![image](https://user-images.githubusercontent.com/40423143/169861449-8cb2890a-aecb-4168-938c-5055f5c489be.png)



Method 2:
1. Open `chrome://flags/#unsafely-treat-insecure-origin-as-secure` in the browser.
2. Add `http://ip-api.com` in the text field.
3. Enable the flag (Default -> Enable).
4. Restart the browser.

P.S. If you are afraid to do it then [read my explanation above](How-to-fix-the-cool-IP-API#how-ip-lookup-works) or stay with the limited (not cool) https api (I don't care).
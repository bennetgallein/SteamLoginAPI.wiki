# Welcome to the SteamLoginAPI wiki!  

`1) Setup`  
`2) Functions`  
`3) Things you can get`  

## 1) Setup  
To use this libary, you simply download the following files:  
`1) Config.php`  
`2) openid.php`  
`3) steamlogin.php`  
`4) userInfo.php`  

In the Config.php you simply set your api-key which can be found here: [Steam API Key](www.steamcommunity.com/dev/apikey)
Edit you domainname, your logoutpage and your loginpage and your done.  

## 2) Functions  
`1) loginbutton`  
`2) logoutbutton`  
  
1) With the function loginbutton("buttontype") you can set your "Sign in trough Steam" Button.  

![small](http://cdn.steamcommunity.com/public/images/signinthroughsteam/sits_small.png) 
   
![large_noborder](http://cdn.steamcommunity.com/public/images/signinthroughsteam/sits_large_noborder.png)  
  
![large_border](http://cdn.steamcommunity.com/public/images/signinthroughsteam/sits_large_border.png)  
  
2) With the function logoutbutton() you can set your logoutbutton. It has the class: "logoutbutton", so you can style it with CSS.  
  
## 3) Things you can get. This is a list of all things you can get out of my SteamAPI.  
  
`$steamprofile['steamid']` The Users SteamID.  
`$steamprofile['communityvisibilitystate']` The Users Profile Visibility State.  
`$steamprofile['profilestate']` The Users Profile State.  
`$steamprofile['personaname']` The Users Steamname.  
`$steamprofile['lastlogoff']` When the users last log off.  
`$steamprofile['profileurl']` The Users Profile URL.  
`$steamprofile['avatar']` The Users Avatar.  
`$steamprofile['avatarmedium']` The Users Avatar in Medium.   
`$steamprofile['avatarfull']` The Users Avatar in Full Resolution.  
`$steamprofile['personastate']` The Users State.  
`$steamprofile['realname']` The Users real name.  
`$steamprofile['primaryclanid']` His primary clan ID.  
`$steamprofile['timecreated']` When the User created his Steam Account.  
`$steamprofile['uptodate']` Profile Stats up to date.  
  
  
  
  
Thanks for using my SteamloginAPI, if you want to support me: [PayPal Donation](https://www.paypal.me/Scorpia)  
Thanks a lot.

(c) Bennet Gallein, 2016
Creative Commons License




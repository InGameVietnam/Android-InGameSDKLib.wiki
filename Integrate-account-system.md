#####1. Operating model 

![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/Picture13_zpsc49xuyu3.png)


#####2. Account Information

<b>URL:</b> https://portal.vgamemobi.com/vgame/sdk/get_user_info<br/>
<b>Method:</b> HTTP/POST<br/>
<b>Parameters:</b><br/>
```access_token:``` String(Access token issued by Ingame)<br/>
```user_id:``` String(The id of user)<br/>
```app_id:``` String(The id of your application issued by Ingame)<br/>
<b>Response Data Type</b>: JSON<br/>
```status```: Integer (Respone state)<br/>
```status = 0```: Query data inaccuracies.<br/>
```status = 1```: Query successful.<br/>
```status = 99```: The system can not query at this time.<br/>
```data```: Object (Data returned)<br/>
```data.username```: String (Username of account)<br/>
```data.user_id```: Integer (UserId of account)<br/>
```data.email```: String (Email of account)<br/>
```data.phone```: String (Phone number of account)<br/>
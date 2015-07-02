#####1. Operating model 

![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/Picture13_zpsc49xuyu3.png)


#####2. 请求地址

<b>URL:</b> https://api.ingamemobi.com/sdk/get_user_info<br/>
<b>调用方式:</b> HTTP/POST<br/>
<b>请求内容:</b><br/>
```access_token:``` String---例如：618ff5e39c3de57add97546d5336d2c<br/>
```user_id:``` String ---例如： ingame007<br/>
```app_id:``` String---商务提供<br/>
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
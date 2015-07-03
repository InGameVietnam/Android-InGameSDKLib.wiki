#####I. 流程图

![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/fullsize_distr.jpg_zps85plq2sw.png)

         
#####II. 特别注意
越南充值机制不可以定额支付， 所以请不要设置商品id， 客户端每一个商品的购买按钮都只是用来调用sdk  make payment.  用户支付完成后sdk会通知游戏服务器结果， 根据游戏服务器的结果amount字段来处理
比如 amount: 50 000   ,  服务器配置 50 000等于 250钻石， 然后根据game order id找到对应的用户角色，增加钻石。
注意2 ， 需要区分越南盾和美金
请求地址：即充值结果通知地址，由游戏合作商提供。游戏接入时，由游戏合作商可在 SDK 客户端设置或开放平台录入，优先取客户端设置的地址。InGameSDK.getInstance().init()设置 建议不同的appid设置不同的回调地址，

<b>调用方式</b>：HTTP/GET

支付方式<br/>
A: 电话卡<br/> 
B: 银行卡<br/>
C: google play内购<br/>

<b>支付通知</b>：
根据各支付方式的用户使用，游戏内将发送不同的通知来开发系统。
开发者的系统没有收到系统的通知或游戏内的系统发送给开发者的系统出现故障。系统会立即对每100秒发送2次，直到成功。游戏服务器在接收成功后需要返回return status = 1

电话支付方式的参数
- ```status```: Integer (状态: 1 – 成功 0 – 失败)
- ```app_id```: String (商务提供的id)
- ```transaction_id```: String (SDK的订单号，可以用来做二次验证)
- ```transaction_type```: CARD (支付方式)
- ```amount```: Float (实际完成的支付金额)
- ```currency```: String (VND, USD)货币种类，需要先判断用户的货币种类
- ```game_order```: String (应用开发者设置的订单号，游戏服务器的订单号，透传，请确保只支付1次)
- ```country_code```: String (VN)
- ```response_time```:  String (Transaction time - 2015-05-26 14:52:38 )
- ```user_id```: Integer (用户的sdk账户id)
- ```username```: String (用户的sdk账户名)
- ```card_code```: String (刮刮卡号)
- ```card_serial```: String (刮刮卡密码)
- ```card_vendor```: String (刮刮卡号供应商: VIETTEL- Viettel mobile card, VINAPHONE – VinaPhone mobile card, MOBIFONE – MobiFone mobile card, FPT - FPT Gate Card, VNPTEPAY – MegaCard)
- ```hash```: String (签名md5)

<b>Notes:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + card_code + card_serial + card_vendor + app_secret);```

银行卡支付参数和google apple参数见：
https://github.com/InGameVietnam/Android-InGameSDKLib/wiki/Integrate-payment-system

应用服务器调用ingame sdk服务器端订单确认接口，验证支付通知的合法性 （必须）


<b>Describe API payment/confirm</b>
<br/>
<b>URL</b>: https://api.ingamemobi.com/sdk/confirm<br/>
<b>Data method</b>: HTTP/POST<br/>
<b>Parameters</b>:<br/>
```transaction_id```: String (The transaction code needs to be verified)<br/>
```app_id```: String<br/>
<b>Response data type</b>: JSON<br/>
    ```status```: Integer (Transaction state: 1 - successful, 0 - fails or not exists, 99 - The system can not query at this time.)<br/>
    ```data```: Object (Transaction info)<br/>
    ```data.transaction_id```: String (Transaction code)<br/>
    ```data.type```: String (Transaction type: CARD, BANK, GOOGLE_PLAY)<br/>
    ```data.amount```: Float (Amount of transaction)<br/>
    ```data.currency```: String (Currency - VND, USD, ...)<br/>
    ```data.game_order```: String (Transaction code is created by Developer)<br/>
    ```data.time```: String (Transaction time)<br/>


   
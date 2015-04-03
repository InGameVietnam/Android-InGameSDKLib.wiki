#####1. Mô hình hoạt động

![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/Picture13_zpsc49xuyu3.png)


#####2. Thông tin tài khoản

<b>Đường dẫn:</b> http://api.ingamemobi.com/sdk/get_user_info?access_token=USER_ACCESS_TOKEN&user_id=USER_ID&app_id=APP_ID<br/>
<b>Giao thức:</b> HTTP/GET<br/>
<b>Danh sách tham số:</b><br/>
```access_token:``` String (Access token được cấp bởi Ingame)<br/>
```user_id:``` String (ID của người dùng)<br/>
```app_id:``` String (ID của ứng dụng được cấp bởi Ingame)<br/>
<b>Định dạng dữ liệu trả về</b>: JSON<br/>
```status```: Integer (trạng thái truy vấn)<br/>
```status = 0```: Dữ liệu truy vấn không chính xác.<br/>
```status = 1```: Truy vấn thành công.<br/>
```status = 99```: Hệ thống không thể truy vấn vào thời điểm này.<br/>
```data```: Object (Chi tiết dữ liệu trả về)<br/>
```data.username```: String (Tên sử dụng của tài khoản trên hệ thống)<br/>
```data.user_id```: Integer (ID của tài khoản trên hệ thống)<br/>
```data.email```: String (Email của tài khoản trên hệ thống)<br/>
```data.phone```: String (Số điện thoại của tài khoản trên hệ thống)<br/>
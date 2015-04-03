#####I. Mô hình hoạt động
<br/>
![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/Capture_zpsqrosvcns.png)
         
#####II. Các hình thức và mệnh giá thanh toán
1. <b>Thẻ cào</b>: Là hình thức thanh toán cho phép tài khoản sử dụng các loại thẻ cào của nhà mạng (Viettel, MobiFone, VinaPhone) hoặc nhà phát hành (Gate, Vcoin, Zing) để thanh toán cho ứng dụng của Nhà phát triển.

   <b> Các mệnh giá (cho tất các các loại thẻ):</b>
    - 10.000 VND<br/>
    - 20.000 VND<br/>
    - 30.000 VND<br/>
    - 50.000 VND<br/>
    - 100.000 VND<br/>
    - 200.000 VND<br/>
    - 300.000 VND<br/>
    - 500.000 VND<br/>
2. <b>Internet Banking</b>: Là hình thức thanh toán cho phép tài khoản sử dụng tài khoản ngân hàng (có đăng ký dịch vụ Internet Banking) để thanh toán cho ứng dụng của Nhà phát triển.
    Các mệnh giá thanh toán phải lớn hơn ```20.000 (VND)``` và nhỏ hơn ```2.000.000 (VND)```.

3. <b>Google Play</b>: Là hình thức thanh toán cho phép tài khoản sử dụng tài khoản trên các kho ứng dụng Google Play để thanh toán cho ứng dụng của nhà phát triển.
    Hình thức thanh toán này chỉ sử dụng trên các ứng dụng được phát hành trên Google Play.
    Các mệnh giá tuân theo quy định của Google Play.

#####III. Thông báo giao dịch tức thời
1. <b>Thông báo giao dịch tức thời (Instant Payment Notification - IPN) là gì?</b>

    Ngay sau khi tài khoản hoàn thành giao dịch, hệ thống Ingame sẽ gửi thông báo giao dịch sang hệ thống của Nhà phát triển.
2. <b>Lựa chọn đường dẫn ```(callback_url)``` để gửi thông báo như thế nào?</b>

    Nếu Nhà phát triển khai báo biến ```callback_url``` trong hàm ```InGameSDK.getInstance().init()``` của InGameSDK, giá trị của biến này sẽ được sử dụng để làm đường dẫn để gửi thông báo. Ngược lại sẽ sử dụng đường dẫn mặc định khi đăng ký ứng dụng trên trang web của Ingame.
	
3. <b>Thông báo được gửi như thế nào?</b>

    Tuỳ theo hình thức thanh toán mà tài khoản sử dụng, hệ thống Ingame sẽ gửi các thông báo khác nhau đến hệ thống của Nhà phát triển.
    Trong trường hợp khi hệ thống của Nhà phát triển không nhận được thông báo của hệ thống Ingame hoặc hệ thống Ingame gởi sang hệ thống Nhà phát triển nhưng không thành công, hệ thống Ingame sẽ ngay lập tức gửi lại thông báo đó 2 lần và nếu vẫn không thành công, hệ thống Ingame sẽ gọi lại 3 lần tiếp theo sau 100 giây.

#####IV. Xác nhận giao dịch
 1/ <b>Tại sao phải xác nhận giao dịch?</b>

Các giao dịch khi hệ thống Ingame gọi sang hệ thống của Nhà phát triển ```(callback_url)``` để thông báo đã được bảo mật 1 phần nhờ việc tính và so sánh giá trị hash.

Trong trường hợp ứng dụng bị lộ thông tin về ```app_secret``` và ```callback_url``` (thông qua dịch ngược mã nguồn hoặc 1 lý do nào đó), việc giả mạo các giao dịch là hoàn toàn có thể xảy ra.

 2/ <b>Mô tả API payment/confirm </b>

<b>Đường dẫn</b>: http://api.ingamemobi.com/sdk/confirm?transaction_id=TRANSACTION_ID&app_id=APP_ID<br/>
<b>Phương thức gửi dữ liệu</b>: HTTP/GET<br/>
<b>Danh sách tham số</b>:<br/>
```transaction_id```: String (Mã giao dịch muốn xác nhận)<br/>
```app_id```: String<br/>
<b>Định dạng dữ liệu trả về</b>: JSON<br/>
    ```status```: Integer (Trạng thái giao dịch: 0 - Truy vấn thành công,
1 - Dữ liệu truy vấn không chính xác, 99 - Hệ thống không thể truy vấn vào thời điểm này.)<br/>
    ```data```: Object (Thông tin giao dịch)<br/>
    ```data.transaction_id```: String (Mã giao dịch)<br/>
    ```data.type```: String (Loại giao dịch: CARD, BANK, GOOGLE_PLAY)<br/>
    ```data.amount```: Float (Giá trị giao dịch)<br/>
    ```data.currency```: String (Đơn vị tiền tệ của giao dịch - VND, USD, ...)<br/>
    ```data.game_order```: String (Mã giao dịch do Nhà phát triển cung cấp)<br/>
    ```data.time```: String (Thời gian giao dịch)<br/>
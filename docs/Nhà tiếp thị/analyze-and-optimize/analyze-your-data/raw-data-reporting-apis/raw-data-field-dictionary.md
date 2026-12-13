---
title: Từ điển trường dữ liệu thô
metadata:
  keywords:
    - raw reports
    - facebook rawdata
    - facebook raw data
    - Developers
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2016-03-10T14:37:44Z'
  edited_at: '2023-11-01T11:40:22Z'
  id: 208387843
  locale: vi
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/vi/articles/208387843
---
> **Khái quát:** Từ điển trường dữ liệu (thông số kỹ thuật dữ liệu thô) mô tả nội dung của trường. Từ điển này nên được sử dụng để giúp bạn hiểu ý nghĩa của các trường, cách trường được định dạng và khi nào trường khả dụng. <Anchor target="_blank" href="/marketers/vi/docs/raw-data-reporting-overview">Báo cáo dữ liệu thô, công cụ và API.</Anchor>

<div id="overview" />

## Từ điển trường dữ liệu thô

Bảng sau đây là một từ điển liệt kê các trường dữ liệu thô khả dụng trong nhiều báo cáo AppsFlyer khác nhau. Bảng này liên tục được cập nhật khi các trường dữ liệu thô được bổ sung thêm vào AppsFlyer.

Các cột trong bảng từ điển là:

* **Nhóm trường:** Nhóm theo logic dựa trên việc sử dụng trường. **Lưu ý**! Các trường trong nhóm doanh thu quảng cáo được hiển thị trong báo cáo dữ liệu thô dưới dạng cột riêng hoặc được nhập như một phần của **giá trị Sự kiện**.
* **Tên Trường**:
  * Tên trường sử dụng trong các báo cáo được cung cấp qua trang Xuất và API Pull.
  * Ký hiệu [n] có nghĩa là có nhiều phiên bản của cùng một trường, sự khác biệt là số phiên bản. Ví dụ: Thông số Phụ [n] có nghĩa là, Thông số Phụ 1, Thông số Phụ 2, ..., Thông số Phụ 5. Phạm vi các giá trị n được ghi là (n=1-5).
* **Tên API:**
  * Tên trường như được hiển thị trong báo cáo Data Locker và API Push.
  * Ký hiệu [n] có nghĩa là có nhiều phiên bản của cùng một trường, sự khác biệt là số phiên bản. Ví dụ: Thông số Phụ [n] có nghĩa là, Thông số Phụ 1, Thông số Phụ 2, ..., Thông số Phụ 5. Phạm vi các giá trị n được ghi là (n=1-5).
* **Nguồn**: Vị trí nguồn ban đầu của nội dung trường, ví dụ:
  * **Đường dẫn**: Đường dẫn phân bổ (Xem <Anchor target="_blank" href="/marketers/vi/docs/about-link-structure-and-parameters">Cấu trúc và thông số đường dẫn phân bổ của AppsFlyer</Anchor>) hoặc bằng API từ SRN nếu thích hợp.
  * **SDK**: Được thu thập qua SDK trong ứng dụng.
  * **AF**: Được tạo bởi AppsFlyer.
  * và nhiều vị trí nguồn khác.
* **Mô tả**
  * Một số trường có ý nghĩa khác tùy thuộc vào ngữ cảnh của sự kiện, chẳng hạn như do kết quả của chiến dịch UA hoặc nhắm mục tiêu lại.
* **Định dạng:** Loại và độ dài trường.
  * **Chuỗi**: Độ dài tối đa của chuỗi. Chúng tôi thường không thực thi các giới hạn độ dài trường khi nhận dữ liệu nhưng về sau dữ liệu có thể bị cắt ngắn. **Không được vượt quá thông số kỹ thuật về độ dài trường.**
  * **Ngày giờ:**
    * Chuỗi có định dạng, `yyyy-mm-dd hh:mm:ss`. Ví dụ: `2019-09-17 00:09:25` Múi giờ được sử dụng để hiển thị dữ liệu tùy thuộc vào công cụ phân phối dữ liệu như sau:
      * Trang dữ liệu xuất: múi giờ do ứng dụng chọn.
      * API Push: các trường thời gian có tùy chọn *selected\_time\_zone* có nghĩa là múi giờ riếng cho ứng dụng khác UTC.
      * API Chính: Mặc định là múi giờ ứng dụng có thể lựa chọn.
      * Hộp khóa dữ liệu: UTC
    * Các trường ngày trong tệp CSV có định dạng năm-tháng-ngày. Khi bạn mở tệp CSV trong Excel, các trường ngày được định dạng bằng cài đặt ngày và giờ của máy tính. Bạn có thể thay đổi định dạng hiển thị trong [Excel](https://support.office.com/en-us/article/format-a-date-the-way-you-want-8e10019e-d5d8-47a1-ba95-db95123d273e#ID0EAACAAA=Windows). Để xem giá trị chưa được định dạng, hãy mở tệp tin bằng trình chỉnh sửa.
    * API Push:
      * Đối với các trường nhãn thời gian theo UTC: định dạng `yyyy-mm-dd hh:mm:ss.sss`. Ví dụ: `2019-09-17 00:09:25.123`
      * Đối với các trường nhãn thời gian trong múi giờ đã chọn: định dạng `yyyy-mm-dd hh:mm:ss.±th:tm`. Ví dụ `2019-01-20 04:51:16.000+0000`.
  * **Enum n char**: Các trường Enum chỉ có thể chứa các giá trị cụ thể. Ví dụ: tiền tệ chi phí có 3 ký tự và chỉ có thể chứa mã tiền tệ như được chỉ định
  * **Enum 5 ký tự boolean:** Giá trị của trường có thể là `TRUE` hoặc `FALSE`

<div id="pba-event::c1d28dd1" />

<div id="device-info::x8471310d" />

<div id="attribution::32f28e6f" />

<div id="xapp" />

<div id="attribution::a543f19e" />

<div id="time::tzcc0001" />

<div id="time::tzc00001" />

<div id="protect360::c64c1afb" />

<div id="protect360::d46f7957" />

<div id="protect360::3b89b7c1" />

<div id="attribution::x9fdff16d" />

<div id="attribution::subp5" />

<div id="attribution::subp4" />

<div id="attribution::ef045054" />

<div id="attribution::b75cae23" />

<div id="device-location::stc00001" />

<div id="attribution::b09cbd8f" />

<div id="attribution::xe9b53459" />

<div id="monetary::rvo00001" />

<div id="monetary::nrusd" />

<div id="monetary::nrvcust" />

<div id="monetary::1248941c" />

<div id="monetary::cf660373" />

<div id="device-info::195c85df" />

<div id="product-line::d5e0225b" />

<div id="product-line" />

<div id="device-info::bbda346b" />

<div id="device-info::3d0f4698" />

<div id="app::1f608704" />

<div id="device-info::ovc00001" />

<div id="attribution::rlw00001" />

<div id="attribution::owu00001" />

<div id="attribution::929e716c" />

<div id="attribution::41d00e54" />

<div id="attribution::80f36786" />

<div id="attribution::x9dd48973" />

<div id="protect360::1e7f166b" />

<div id="event::ife00001" />

<div id="event::isa00001" />

<div id="device-location::xf8003308" />

<div id="attribution::869dd814" />

<div id="attribution::instappdl" />

<div id="attribution::6bcef26e" />

<div id="attribution::fe9e4cb0" />

<div id="device-info::e7bb2cb9" />

<div id="event::evtorder" />

<div id="time" />

<div id="event::55b76d8f" />

<div id="event::556034db" />

<div id="event::origevttime" />

<div id="event::devevttime" />

<div id="event::isattributed" />

<div id="event::isfirstevent" />

<div id="event-2" />

<div id="attribution::18bbe871" />

<div id="attribution::f7713604" />

<div id="attribution::8cea583a" />

<div id="attribution::isintegrated" />

<div id="attribution::engcat" />

<div id="attribution::8aab1f4d" />

<div id="lifetime-value-events" />

<div id="device-location::dmac0001" />

<div id="protect360::detstate" />

<div id="device-info::40b02bb7" />

<div id="monetary::rco00001" />

<div id="monetary" />

<div id="device-location::ccc00001" />

<div id="attribution::x5647f309" />

<div id="attribution::x8733a05b" />

<div id="attribution::x8c179e3b" />

<div id="attribution::942d31ab" />

<div id="attribution::afacec40" />

<div id="attribution::860c6c0d-2" />

<div id="device-location::11aea02f" />

<div id="attribution::civ00001" />

<div id="attribution::cit00001" />

<div id="device-location::ctc00001" />

<div id="attribution::760ee8ed" />

<div id="attribution::x1d1e08b5" />

<div id="attribution::76ae00fe" />

<div id="attribution::d8d5132b" />

<div id="attribution::64d77c36" />

<div id="attribution::x274e74d5" />

<div id="attribution::f8b1a2e" />

<div id="attribution::x75430560" />

<div id="device-info::63466612" />

<div id="device-info::5aed5231" />

<div id="device-info::b482a05" />

<div id="app::avc00001" />

<div id="attribution::b4bcbe76" />

<div id="attribution::fbb2666c" />

<div id="attribution::ba8e1da9" />

<div id="attribution::x9067a60e" />

<div id="iapsubscription::a49872e9" />

<div id="iapsubscription::a56bb9e9" />

<div id="attribution::4c444ee7" />

<div id="attribution::reqloopback" />

<div id="attribution::be9cb893" />

<div id="attribution::929faa8" />

<div id="device-info-advertising-id" />

<div id="attribution::f348c026" />

<div id="attribution::x5209dd66" />

<div id="attribution::9964905a" />

<div id="attribution::x9b2f9ab6" />

<div id="device-info::ce4bb08e" />

<div id="attribution::x5954755967" />

<div id="ad-revenue::e2b62d09" />

<div id="ad-revenue::a77b252f" />

<div id="device-info::e7dfb109" />

<div id="attribution::ce2d519c" />

<div id="xattribution" />

<div id="attribution::b19119e4" />

<div id="attribution::xde448d77" />

<div id="field-dictionary" />

<div id="tip" />

> 👍 **Lời khuyên**
>
> * Để sắp xếp bảng, hãy nhấp vào tên cột.
> * Bạn cũng có thể <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRDdd2FKVQ0eISEwGVYyTeF4JD0rlOLnrepz8Nf1R3Kc6o7AESDwXQLOuSB41xN6wIuhmIFlb5b9Gvp/pub?output=xlsx">tải xuống bảng</Anchor>.
> * Tệp CSV đã tải xuống còn chứa các trường bổ sung ngoài những trường được đề cập ở trên:
>   * **Một phần của lược đồ báo cáo chính của AppsFlyer**:
>     * Phần lớn báo cáo AppsFlyer được tạo từ cùng một lược đồ và chứa các trường giống nhau.
>     * Một số trường có thể bị nhập giá trị null hoặc trống, tùy thuộc vào báo cáo và liệu dữ liệu có được thu thập từ mạng quảng cáo, nhà quảng cáo, nền tảng thiết bị, v.v., hay không.
>     * Khi cấu hình hệ thống BI của bạn, tốt nhất bạn nên cấu hình tất cả các trường lược đồ chính của AppsFlyer, ngay cả khi một báo cáo nhất định luôn trả về chúng dưới dạng giá trị null hoặc trống. Điều này cho phép bạn dễ dàng nhập dữ liệu nếu và khi dữ liệu có sẵn.
>     * Nếu một trường không phải là một phần của lược đồ báo cáo chính của AppsFlyer, thì trường đó chỉ có trong các báo cáo cụ thể. Ví dụ: SKAN báo cáo.
>   * **Phương thức xuất báo cáo**: Cho biết liệu một trường nhất định có khả dụng thông qua API Push, Xuất dữ liệu/API Pull và Data Locker hay không. **Lưu ý**: Ngay cả khi một trường là một phần của lược đồ báo cáo chính của AppsFlyer, thì trường đó có thể không phải là một phần của các báo cáo được tạo xuất theo một phương thức cụ thể. Ví dụ: trường vị trí là một phần của lược đồ AppsFlyer chính, nhưng trường này chỉ hiển thị trong các báo cáo được tạo xuất qua Data Locker, API Pull hoặc trang Xuất dữ liệu; không thông qua API Push.

| Nhóm trường | Tên trường | Tên API | Nguồn | Mô tả | Định dạng |
| --- | --- | --- | --- | --- | --- |
| <span id="attribution"></span>Phân bổ | Quảng cáo | af\_ad | Liên kết | Tên quảng cáo | Chuỗi 100 |
| <span id="skan"></span>SKAN | ID Quảng cáo | {"ad_network"}  <br />{"_ad_id"} | Mạng Quảng cáo | ID Quảng cáo | chuỗi |
| <span id="attribution::de448d77"></span>Phân bổ | ID Quảng cáo | af\_ad\_id | Liên kết | ID Quảng cáo | Chuỗi 24 |
| <span id="skan::2fb2335a"></span>SKAN | Tên quảng cáo | {"ad_network"}  <br />{"_ad_name"} | Mạng Quảng cáo | Tên quảng cáo | chuỗi |
| <span id="skan::70c7a914"></span>SKAN | ID mạng quảng cáo | {"skad_ad"}  <br />{"_network_id"} | iOS | ID của mạng quảng cáo đã được gửi bài đăng lại | chuỗi |
| <span id="skan::5a2fa279"></span>SKAN | Tên mạng quảng cáo | {"ad_network"}  <br />{"_name"} | Mạng Quảng cáo | <ul><li>Tên mạng quảng cáo được mạng quảng cáo báo cáo cho AppsFlyer.</li><li>Nếu trường này trống, thì mạng quảng cáo đã không (không thể) nhập vào trường đó.</li><li>Bạn có thể phân giải tên mạng quảng cáo bằng cách sử dụng skad\_ad\_network\_id. Sử dụng <Anchor target="_blank" href="/marketers/vi/docs/skan-integrated-partners-list#zd-apple-skadnetwork-ids-of-ad-networks">bảng này</Anchor> để phân giải.</li></ul> | chuỗi |
| <span id="skan::39724216"></span>SKAN | ID ứng dụng nguồn mạng quảng cáo | ad\_network\_source\_app\_id | Mạng Quảng cáo | ID ứng dụng của nhà phát hành được mạng quảng cáo báo cáo. Sử dụng để giúp đối chiếu chi phí do mạng quảng cáo báo cáo. Ứng dụng của nhà phát hành cung cấp cơ sở cho dữ liệu này. | chuỗi |
| <span id="skan::11414be7"></span>SKAN | Nhãn thời gian của mạng quảng cáo | {"ad_network"}  <br />{"_timestamp"} | Mạng Quảng cáo | <ul><li>Thời gian mạng quảng cáo nhận được bài đăng lại.</li><li>Trong trường hợp của Google Ads, trường này không được nhập.</li></ul> | Nhãn thời gian |
| <span id="attribution::7ea87d9e"></span>Phân bổ | Vị trí đặt quảng cáo | ad\_placement | Liên kết | Được nhập vào vị trí đặt quảng cáo CTV | Chuỗi 64 |
| <span id="attribution::59547559"></span>Phân bổ | Loại quảng cáo | af\_ad\_type | Liên kết | Ví dụ: biểu ngữ, chân trang | Chuỗi 24 |
| <span id="ad-revenue"></span>Doanh thu Quảng cáo | Đơn vị quảng cáo | ad\_unit | API doanh thu quảng cáo | Tên phân đoạn quảng cáo và doanh thu quảng cáo khi tiến hành thử nghiệm A/B | Chuỗi 1024 |
| <span id="attribution::5209dd66"></span>Phân bổ | Bộ quảng cáo | af\_adset | Liên kết | Tên bộ quảng cáo, xác định một nhóm chứa một hoặc nhiều quảng cáo | Chuỗi 100 |
| <span id="skan::5dca70a1"></span>SKAN | ID Bộ quảng cáo | {"ad_network"}  <br />{"_adset_id"} | Mạng Quảng cáo | ID Bộ quảng cáo | chuỗi |
| <span id="attribution::9b2f9ab6"></span>Phân bổ | ID Bộ quảng cáo | af\_adset\_id | Liên kết | ID bộ quảng cáo, xác định một nhóm chứa một hoặc nhiều quảng cáo | Chuỗi 24 |
| <span id="skan::d952fce5"></span>SKAN | Tên bộ quảng cáo | {"ad_network"}  <br />{"_adset_name"} | Mạng Quảng cáo | Tên bộ quảng cáo | chuỗi |
| <span id="device-info"></span>Thông tin thiết bị | ID quảng cáo cho thiết bị Android | advertising\_id | SDK | <ul><li>ID thiết bị người dùng có thể đặt lại, AKA GAID.</li><li>Đối với CTV, đây là ID CTV, ví dụ như RIDA hoặc VIDA.</li></ul> | Chuỗi 40 |
| <span id="skan::1e316e1d"></span>SKAN | Cờ phân bổ AF | {"af_attribution"}  <br />{"_flag"} | AF | Khi <Anchor target="_blank" href="/marketers/vi/docs/skan-modeled-data#null-conversion-values">cơ chế Nguồn Dữ liệu Tin cậy Duy nhất (SSOT)</Anchor> được bật: Nếu là true, thì lượt cài đặt được phân bổ bởi cả AppsFlyer và SKAN. Nếu là false, lượt cài đặt không được AppsFlyer phân bổ. Nếu skad\_conversion\_value là null, cờ sẽ là true hoặc false (dựa trên chức năng <Anchor target="_blank" href="/marketers/vi/docs/skan-modeled-data#null-conversion-values">lập mô hình</Anchor>). | Boolean |
| <span id="device-info::a9ae30bc"></span>Thông tin thiết bị | Amazon Fire ID | amazon\_aid | SDK | ID quảng cáo người dùng có thể đặt lại trên các thiết bị Amazon. | Chuỗi 100 |
| <span id="skan::85b51b68"></span>SKAN | Sự kiện mơ hồ | {"skad_ambiguous"}  <br />{"_event"} | AF | Nếu là true, đăng lại trên iOS đã được nhận trong 72 giờ đầu tiên sau khi nhà quảng cáo thay đổi cài đặt SKAN trong bảng điều khiển.  <br />Do SKAN sử dụng nhiều bộ đếm thời gian khác nhau, AppsFlyer không thể ánh xạ sự kiện một cách chính xác. | Boolean |
| <span id="device-info::3a055021"></span>Thông tin thiết bị | ID Android | android\_id | SDK | ID thiết bị vĩnh viễn | Chuỗi 20 |
| <span id="app"></span>Ứng dụng | ID ứng dụng | app\_id | SDK | Mã định danh ứng dụng duy nhất trong Appsflyer. Ví dụ:<ul><li>iOS: id123456789</li><li>Android: com.appsflyer.referrersender</li></ul> | iOS: Chuỗi 12  <br />Android: Chuỗi 100 |
| <span id="skan::89c88e44"></span>SKAN | ID ứng dụng | skad\_app\_id | iOS | ID ứng dụng | chuỗi |
| <span id="app::38720e5d"></span>Ứng dụng | Tên ứng dụng | app\_name | SDK | Do nhà quảng cáo thiết lập | Chuỗi 100 |
| <span id="app::5a1697f1"></span>Ứng dụng | Loại ứng dụng | app\_type | Clip ứng dụng | Giá trị: app\_clip, full\_app | chuỗi |
| <span id="app::f992fbe9"></span>Ứng dụng | Phiên bản ứng dụng | app\_version | SDK | Do nhà quảng cáo thiết lập | Tối đa 8 ký tự |
| <span id="device-info::98b3ecc7"></span>Thông tin thiết bị | ID AppsFlyer | appsflyer\_id | SDK | <ul><li>ID duy nhất do SDK tạo ra khi ứng dụng được cài đặt trên thiết bị. ID được sử dụng để phân bổ các sự kiện trong ứng dụng trong luồng LTV, tìm nạp dữ liệu chuyển đổi và liên kết các sự kiện trong ứng dụng.</li><li>ID mới sẽ được tạo nếu ứng dụng bị xóa và cài đặt lại. Việc khôi phục ứng dụng từ bản sao lưu iCloud không được coi là một lượt cài đặt.</li><li>Đối với CTV, trường này được điền với custom\_device\_id (ID thiết bị do nhà quảng cáo quản lý).</li></ul> | iOS: Chuỗi 24  <br />Android: Chuỗi 33 |
| <span id="device-info::dd85d811"></span>Thông tin thiết bị | ATT | att | SDK | <ul><li>ATT, hay còn gọi là att\_status khả dụng trên iOS 14+, và được hệ thống nhập các giá trị từ một trong số các thông số sau: do <Anchor target="_blank" href="https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/">ATTrackingManager</Anchor> trả về, do S2S gửi đi, do AppsFlyer xác định.</li><li><Anchor target="_blank" href="/marketers/vi/docs/att-implications-ios-14-and-deprecation-of-lat">Giá trị</Anchor> ATT là bất kỳ giá trị nào sau đây: not\_determined, restricted, denied, authorized, af\_unknown, af\_authorized, af\_unavailable.</li></ul> | Chuỗi 20 |
| <span id="attribution::46498f6f"></span>Phân bổ | Thời gian chạm được phân bổ | {"attributed_touch"}  <br />{"_time"} | AF | <ul><li>UA: thời gian tương tác mà chúng tôi đã phân bổ.</li><li>Nhắm mục tiêu lại: thời gian tương tác mà chúng tôi đã phân bổ.</li></ul> | Ngày Giờ |
| <span id="attribution::65deebe6"></span>Phân bổ | Kiểu tương tác được phân bổ | {"attributed_touch"}  <br />{"_type"} | AF | <ul><li>UA: Các giá trị có thể có: lượt nhấp, lượt hiển thị, lượt cài đặt sẵn</li><li>Nhắm mục tiêu lại: lượt nhấp, lượt hiển thị</li></ul> | Enum tối đa 10 ký tự |
| <span id="attribution::acbd5bea"></span>Phân bổ | Khung thời gian xem lại phân bổ | {"af_attribution"}  <br />{"_lookback"} | Liên kết | <ul><li>Khoảng thời gian tối đa khi lượt cài đặt có thể được phân bổ cho một quảng cáo cụ thể.</li><li>UA: Đối với phân bổ nhấp chuột, hãy đặt thông số đường dẫn phân bổ af\_click\_lookback.</li><li>Nhắm mục tiêu lại: Đặt trong cài đặt của ứng dụng cho <Anchor target="_blank" href="/marketers/vi/docs/set-up-re-attribution-window#setting-the-re-attribution-window">Xem lại lượt nhấp nhắm mục tiêu lại</Anchor>.</li></ul> | Tối đa 3 ký tự |
| <span id="skan::95b0801d"></span>SKAN | Chữ ký phân bổ | {"skad_attribution"}  <br />{"_signature"} | iOS | Chữ ký được mạng quảng cáo thêm vào các bài đăng lại SKAN | chuỗi |
| <span id="protect360"></span>Protect360 | Lý do bị chặn | blocked\_reason | AF | Protect360: Lý do chặn lượt cài đặt. Ví dụ: install\_hijacking, bot | Chuỗi 100 |
| <span id="protect360::e47c57b1"></span>Protect360 | Quy tắc lý do cho việc bị chặn (không còn được hỗ trợ) | {"blocked_reason"}  <br />{"_rule"} | AF | Ngưng hỗ trợ | Chuỗi 100 |
| <span id="protect360::ecb2f1e5"></span>Protect360 | Giá trị Lý do Bị chặn | {"blocked_reason"}  <br />{"_value"} | AF | Protect360: Thông tin bổ sung về việc chặn. Ví dụ: ID Trang web, (các) tên quy tắc xác thực | Chuỗi 100 |
| <span id="protect360::e5842829"></span>Protect360 | Lý do phụ bị chặn | {"blocked_sub"}  <br />{"_reason"} | AF | Protect360: Lý do phụ cụ thể đối với lượt cài đặt bị chặn. Ví dụ: Lý do: install\_hijacking. Lý do phụ: đánh cắp liên kết giới thiệu, CTIT\_anomalies, validation\_rules | Chuỗi 100 |
| <span id="app::d66d86c7"></span>Ứng dụng | ID gói | bundle\_id | SDK | <ul><li><Anchor target="_blank" href="https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids">iOS: Nhận dạng để khớp với một ứng dụng hoặc một nhóm ứng dụng trên iOS (Xem</Anchor> <Anchor target="_blank" href="https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids">ID gói nhà phát triển Apple</Anchor>)</li><li>Android: ID Ứng dụng</li><li>Lưu ý: Trường này không liên quan đến PBA AppsFlyer.</li></ul> | Chuỗi 100 |
| <span id="skan::ccaf995e"></span>SKAN | Chiến dịch | {"ad_network"}  <br />{"_campaign"}  <br />{"_name"} | Mạng Quảng cáo | Tên chiến dịch được mạng quảng cáo báo cáo cho AppsFlyer | chuỗi |
| <span id="attribution::274e74d5"></span>Phân bổ | Chiến dịch | chiến dịch | Liên kết | Tên chiến dịch | Chuỗi 100 |
| <span id="skan::6f93cee6"></span>SKAN | ID Chiến dịch | {"ad_network"}  <br />{"_campaign_id"} | Mạng Quảng cáo | ID Chiến dịch được mạng quảng cáo báo cáo cho AppsFlyer | chuỗi |
| <span id="attribution::75430560"></span>Phân bổ | ID Chiến dịch | af\_c\_id | Liên kết | ID Chiến dịch | chuỗi |
| <span id="skan::9c8a097a"></span>SKAN | ID Chiến dịch | {"skad_campaign"}  <br />{"_id"} | iOS | ID Chiến dịch được sử dụng để đăng quảng cáo. Phạm vi 0-100 | Số nguyên |
| <span id="attribution::1ce994b8"></span>Phân bổ | Loại chiến dịch | campaign\_type | AF | Nguồn mang đến người dùng:<ul><li>UA</li><li>Tự nhiên</li><li>Nhắm mục tiêu lại</li><li>Không xác định (1)</li></ul>(1) Các sự kiện trong ứng dụng/phiên không được phân bổ cho bất kỳ nguồn truyền thông nào. Hoặc dữ liệu sẽ bị xóa do chính sách quyền riêng tư hoặc yêu cầu GDPR. | chuỗi |
| <span id="device-info::5ba059c9"></span>Thông tin thiết bị | nhà cung cấp dịch vụ | nhà cung cấp dịch vụ | SDK | Tên nhà mạng được cung cấp bởi Android bằng cách sử dụng <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getSimCarrierIdName()">getSimCarrierIdName()</Anchor>. Xem thêm <Anchor target="_blank" href="https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/assets/carrier_list.textpb">ánh xạ nhà mạng</Anchor>. | Chuỗi 50 |
| <span id="skan::5fe116d5"></span>SKAN | Kênh | {"ad_network"}  <br />{"_channel"} | Mạng Quảng cáo | Trường được thêm vào báo cáo nhưng không nhất thiết sẽ được điền | chuỗi |
| <span id="attribution::1d1e08b5"></span>Phân bổ | Kênh | af\_channel | Liên kết | Kênh nguồn truyền thông. Ví dụ: YouTube cho Google, Instagram cho quảng cáo Meta | Enum động. Chuỗi 20 |
| <span id="device-location"></span>Vị trí thiết bị | thành phố | thành phố | AF | Vị trí chi tiết nhất của người dùng dựa trên IP thiết bị. Thông thường, giá trị mang tên thành phố, nhưng nó cũng có thể là quận, thị xã, v.v., vốn mang tính chính xác cao hơn. | Chuỗi 100 |
| <span id="skan::275a8850"></span>SKAN | Giá trị chuyển đổi thô | {"skad_coarse"}  <br />{"_conversion"}  <br />{"_value"} | iOS | <ul><li>Giá trị có thể là thấp, trung bình hoặc cao.</li><li>Đối với SKAN 3, giá trị là null.</li></ul> | chuỗi |
| <span id="attribution::860c6c0d"></span>Phân bổ | Người đóng góp[n] Chiến dịch | contributor[n]  <br />\_campaign  <br />(n=1-3) | AF | Chiến dịch Người đóng góp | Chuỗi 100 |
| <span id="attribution::daff87fa"></span>Phân bổ | Người đóng góp[n] loại so khớp | contributor[n]  <br />\_match\_type  <br />(n=1-3) | AF | Các giá trị có thể có sẽ giống với loại so khớp. | Chuỗi 50 |
| <span id="attribution::78fcf7ca"></span>Phân bổ | Người đóng góp[n] nguồn truyền thông | contributor[n]  <br />\_media\_source  <br />(n=1-3) | AF | Nguồn truyền thông Người đóng góp | Chuỗi 50 |
| <span id="attribution::f1c497c7"></span>Phân bổ | Người đóng góp[n] Đối tác | contributor[n]  <br />\_af\_prt  <br />(n=1-3) | AF | Đại lý hoặc PMD - luôn được chuyển thành chữ thường | Chuỗi 50 |
| <span id="attribution::d7d270cf"></span>Phân bổ | Người đóng góp[n] thời gian tương tác | contributor[n]  <br />\_touch\_time  <br />(n=1-3) | AF | Thời gian tương tác Người đóng góp | Ngày Giờ |
| <span id="attribution::43d06f64"></span>Phân bổ | Người đóng góp[n] Kiểu Tương tác | contributor[n]  <br />\_touch\_type  <br />(n=1-3) | AF | Các giá trị có thể có: lượt nhấp, lượt hiển thị | Enum tối đa 10 ký tự |
| <span id="attribution::40c20c30"></span>Phân bổ | Loại chuyển đổi | conversion\_type | AF | Loại chuyển đổi:<ul><li>Cài đặt</li><li>Lượt cài đặt lại (1)</li><li>Thu hút lại</li><li>Không xác định (2)</li></ul>(1) Nếu conversion\_type= reinstall và campaign\_type=retargeting tương đương với retargeting\_conversion\_type=re-attribution<br /><br />(2) Các sự kiện trong ứng dụng/phiên không được phân bổ cho bất kỳ nguồn truyền thông nào. | chuỗi |
| <span id="skan::41d3b405"></span>SKAN | Giá trị chuyển đổi | {"skad_conversion"}  <br />{"_value"} | iOS | <ul><li>Giá trị chuyển đổi do iOS báo cáo. Phạm vi 0-63.</li><li>Nếu là null thì iOS sẽ không nhập vào trường này</li></ul> | Số nguyên |
| <span id="attribution::8c179e3b"></span>Phân bổ | Đơn vị tiền tệ của chi phí | af\_cost\_currency | Liên kết | <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">Mã tiền tệ gồm 3 chữ cái (USD, EUR) tuân thủ tiêu chuẩn</Anchor> <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">ISO-4217</Anchor>. Mặc định là USD. | Chuỗi 3 ký tự |
| <span id="attribution::8733a05b"></span>Phân bổ | Mô hình Chi phí | af\_cost\_model | Liên kết | Mô hình chi phí được báo cáo trên đường dẫn phân bổ. CPC/CPI/CPM/Khác. Hiện tại, tất cả chi phí được tính theo CPI bất kể giá trị này là gì | Chuỗi 20 |
| <span id="attribution::5647f309"></span>Phân bổ | Giá trị Chi phí | af\_cost\_value | Liên kết | Số tiền của Tiền tệ Chi phí. Cho phép đến 4 chữ số sau dấu thập phân. Ví dụ: 320,5095 | Chuỗi 20 |
| <span id="device-location::4a3ca194"></span>Vị trí thiết bị | Mã quốc gia | country\_code | AF | <ul><li>Mã Quốc gia sử dụng <Anchor target="_blank" href="https://www.iso.org/iso-3166-country-codes.html">ISO 3166 (alpha-2)</Anchor>. Ví dụ: US, CN.</li><li>Mã Vương quốc Anh được triển khai là UK, không phải GB.</li></ul> | Chuỗi Enum 2 |
| <span id="skan::5125d426"></span>SKAN | Sáng tạo | {"ad_network"}  <br />{"_creative"} | Mạng Quảng cáo | <ul><li>Giá trị dựa trên việc làm phong phú dữ liệu nhận được từ mạng quảng cáo.</li><li>Đối với SKAN 3, giá trị là null.</li></ul> | chuỗi |
| <span id="subscription"></span>Đăng ký | CUID | af\_cuids | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>Trong bối cảnh của ARS, thông số này chứa một mảng gồm tất cả các CUID.</li><li>Mảng CUID hiển thị bất kể ID thiết bị. Do đó, cùng một CUID có thể hiển thị cho nhiều ID thiết bị.</li></ul> |  |
| <span id="attribution::36c62977"></span>Phân bổ | Dữ liệu tùy chỉnh | custom\_data | SDK | Dữ liệu được đặt bởi S2S hoặc nhà quảng cáo trong SDK và thường được sử dụng nhất để tích hợp với bên thứ ba, Audiences, v.v. Xem <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">Android</Anchor> và <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">iOS</Anchor> | Chuỗi 1024 |
| <span id="attribution::dc3d05d"></span>Phân bổ | Phương diện tùy chỉnh | <Anchor target="_blank" href="/marketers/vi/docs/customer-user-id-field-cuid">custom  <br />\_dimension</Anchor> | SDK | Dành riêng cho AppsFlyer sử dụng trong tương lai | chuỗi |
| <span id="device-info::8be2aaee"></span>Thông tin thiết bị | Customer user ID | customer  <br />\_user\_id | SDK | ID người dùng ứng dụng duy nhất, được đặt bởi chủ sở hữu ứng dụng. | Chuỗi 100 |
| <span id="device-info::ed856308"></span>Thông tin thiết bị | URL Liên kết sâu | deeplink\_url | SDK | Đường dẫn cho hoạt động nội bộ trong ứng dụng mà người dùng được liên kết sâu. Sử dụng để liên kết sâu và deferred deep linking.  <br />Trường này chứa giá trị af\_dp trên đường dẫn phân bổ | Chuỗi 1024 |
| <span id="protect360::8cb25250"></span>Protect360 | Ngày phát hiện | detection\_date | AF | Ngày phát hiện gian lận hậu phân bổ. | Chuỗi 100 |
| <span id="device-info::1fd8f0c4"></span>Thông tin thiết bị | Danh mục thiết bị | device\_category | SDK | Các giá trị có thể bao gồm: điện thoại, máy tính bảng, khác. | Chuỗi 20 |
| <span id="device-info::dfd9504e"></span>Thông tin thiết bị | Thời gian tải xuống của thiết bị | {"device_download"}  <br />{"_time"} | SDK | Thời gian hoàn tất tải xuống ứng dụng sử dụng đồng hồ <Anchor target="_blank" href="https://developer.android.com/reference/android/content/pm/PackageInfo#firstInstallTime">Android</Anchor>/<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilecreationdate?language=occ">iOS</Anchor> của thiết bị và được chuyển đổi thành giờ UTC. Giá trị luôn hiển thị dưới dạng giờ UTC.  <br />Định dạng: yyyy-mm-dd hh:mm:ss.sss | Ngày Giờ |
| <span id="device-info::4a5568db"></span>Thông tin thiết bị | Loại ID thiết bị | device\_id\_type | SDK | Được điền cho CTV với loại ID nền tảng CTV. Ví dụ: RIDA cho Roku. | Enum 4 |
| <span id="device-info::716c46bf"></span>Thông tin thiết bị | Model Thiết bị | device\_model | SDK | Tên model thương mại của thiết bị. Ví dụ: xiaomi::Redmi hoặc iPhone7 | Chuỗi 100 |
| <span id="device-info::2be6278"></span>Thông tin thiết bị | Loại thiết bị | device\_type | SDK | <ul><li>Tên model thương mại của thiết bị.</li><li>[Bắt đầu từ ngày 2 tháng 2 năm 2022, trường này không còn được điền nữa]</li><li>Thay vì trường này, hãy sử dụng Model thiết bị với cách nhập tương tự.</li><li>Ví dụ:<ul><li>Model thiết bị: xiaomi::Redmi Note 8</li><li>Loại thiết bị: xiaomi-Redmi Note 8</li><li>Model thiết bị: iPhone7</li><li>Loại thiết bị: iPhone 7</li></ul></li></ul> | Chuỗi 100 |
| <span id="skan::accd42a5"></span>SKAN | Đã thắng | skad\_did\_win | iOS | <ul><li>Được sử dụng để phân biệt giữa các chiến dịch <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">đóng góp cho hoặc được phân bổ</Anchor> bằng lượt cài đặt.</li><li>Nếu là true, thì chiến dịch được phân bổ vì đã mang lại lượt cài đặt.</li><li>Nếu là false, chiến dịch được công nhận là góp phần mạng đến lượt cài đặt nhưng chiến dịch này không được đưa vào bất kỳ bảng điều khiển hoặc báo cáo SKAN nào.</li><li>Nếu là null thì iOS sẽ không nhập vào trường này do <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">dùng phiên bản iOS hoặc SKAdNetwork đã cũ</Anchor>.</li></ul> | Boolean |
| <span id="iapsubscription"></span>Đăng ký  <br />IAP | ID Chiết khấu | af\_discount\_id | Trình kết nối SDK giao dịch mua của AppsFlyer | ID ưu đãi được hiển thị cho người dùng trong lần mua đầu tiên. ID chỉ được điền khi có mã giảm giá. |  |
| <span id="subscription::83d8905f"></span>Đăng ký | Loại chiết khấu | af\_discount\_type | Trình kết nối SDK giao dịch mua của AppsFlyer | Loại phiếu giảm giá mà người dùng đã quy đổi. Những giá trị có thể có:<ul><li>IOS:<ul><li>introductory</li><li>subscription</li></ul></li><li>Android:<ul><li>intro price</li><li>one\_time\_code</li><li>vanity\_code</li></ul></li></ul> |  |
| <span id="device-location::e6a26925"></span>Vị trí thiết bị | DMA | dma | AF | Khu vực Thị trường được Chỉ định hoặc các khu vực địa lý. Được xác định bởi <Anchor target="_blank" href="https://www.nielsen.com/us/en/solutions/nielsen-global-connect/">công ty Nielsen</Anchor>. <Anchor target="_blank" href="/marketers/vi/docs/determine-user-location">Xác định vị trí của người dùng</Anchor>. | Chuỗi 10 |
| <span id="iapsubscription::6b5c7f1f"></span>Đăng ký  <br />IAP | Môi trường | af\_environment | Trình kết nối SDK giao dịch mua của AppsFlyer | Môi trường (sản xuất hoặc sandbox) mà người dùng sẽ nhận được dữ liệu. |  |
| <span id="event"></span>Sự kiện | Giờ sự kiện | event\_time | Postback | Thời gian sự kiện làm tròn xuống đến giờ gần nhất | Ngày Giờ |
| <span id="event::13df6252"></span>Sự kiện | Tên của sự kiện | event\_name | AF/SDK | <ul><li>Loại sự kiện phân bổ hoặc tên sự kiện trong ứng dụng do ứng dụng gửi. Các loại sự kiện phân bổ ví dụ: lượt cài đặt, lượt thu hút lại, v.v.</li><li>Trong Data Locker, đối với trường hợp báo cáo nhắm mục tiêu lại, tên sự kiện được đặt như sau: retargeting có nghĩa là thu hút lại, install có nghĩa là phân bổ lại. Đối với báo cáo SKAN, tên sự kiện trong ứng dụng sẽ như được cấu hình trong AppsFlyer.</li><li>Đối với báo cáo SKAN SRN, đây là tên sự kiện trong ứng dụng như được cấu hình trong quảng cáo Meta.</li></ul> | Chuỗi 100 |
| <span id="event::2f7f426"></span>Sự kiện | Doanh thu sự kiện | event\_revenue | SDK | <ul><li>Giá trị doanh thu sử dụng Tiền tệ Doanh thu Sự kiện.</li><li>Các khoản tiền nằm ngoài khoảng  $-10.000- $+10.000 (hoặc tương đương) xuất hiện trong các báo cáo dữ liệu thô nhưng không phải trong báo cáo hợp nhất.</li></ul> | Chuỗi 20 |
| <span id="skan::eb2c0d57"></span>SKAN | Doanh thu sự kiện | event\_revenue | AF | Công thức: [tổng giá trị cho sự kiện cụ thể bằng USD]/[Số lượng sự kiện đã diễn ra trong một ngày cụ thể] | Số thực kiểu float |
| <span id="event::78cfad98"></span>Sự kiện | Tiền tệ doanh thu sự kiện | {"event_revenue"}  <br />{"_currency"} | SDK | Mã tiền tệ doanh thu sự kiện đã báo cáo với SDK. | Chuỗi 20 |
| <span id="event::6b26cc93"></span>Sự kiện | Đơn vị tiền tệ đã chọn của doanh thu sự kiện | {"event_revenue"}  <br />{"_xxx"} |  | <ul><li>Số tiền doanh thu. Tiền tệ sẽ phụ thuộc vào công cụ báo cáo được sử dụng.</li><li>Tiền tệ được ưu tiên hoặc được chọn có nghĩa là loại tiền tệ riêng cho ứng dụng được đặt trong mục cài đặt của ứng dụng.</li><li>Data Locker: luôn là USD</li><li>Trang xuất: loại tiền tệ được chọn</li><li>API Pull có thể lựa chọn: USD hoặc được chọn bằng cách sử dụng &currency=preferred.</li><li>API Push: luôn chứa cả hai trường, USD và tiền tệ được chọn</li></ul> | Chuỗi 20 |
| <span id="event::f6999087"></span>Sự kiện | Doanh thu sự kiện USD | {"event_revenue"}  <br />{"_usd"}* | AF | <ul><li>Số tiền doanh thu. Tiền tệ sẽ phụ thuộc vào công cụ báo cáo được sử dụng.</li><li>Tiền tệ được ưu tiên hoặc được chọn có nghĩa là loại tiền tệ riêng cho ứng dụng được đặt trong mục cài đặt của ứng dụng.</li><li>Data Locker: luôn là USD</li><li>Trang xuất: loại tiền tệ được chọn</li><li>API Pull có thể lựa chọn: USD hoặc được chọn bằng cách sử dụng &currency=preferred.</li><li>API Push: luôn chứa cả hai trường, USD và tiền tệ được chọn</li></ul> | Chuỗi 20 |
| <span id="attribution::eb80c5ea"></span>Phân bổ | Nguồn sự kiện | event\_source | AF | SDK hoặc S2S | Enum tối đa 3 ký tự |
| <span id="event::b3d24688"></span>Sự kiện | Thời gian sự kiện | event\_time | SDK | Thời gian sự kiện xảy ra | Ngày Giờ |
| <span id="event::94d6064c"></span>Sự kiện | Loại sự kiện | event\_type | AF/SDK | Loại sự kiện phân bổ. Các loại sự kiện phân bổ ví dụ: lượt cài đặt, lượt thu hút lại, v.v. | Chuỗi 100 |
| <span id="pba-event"></span>Sự kiện PBA | URL Sự kiện | event\_url | SDK Web | URL của trang web diễn ra sự kiện (bằng URL Gốc trong lượt truy cập trang web) | chuỗi |
| <span id="event::819be544"></span>Sự kiện | Giá trị của sự kiện | event\_value | SDK | Nội dung chi tiết của sự kiện được gửi từ SDK. Lưu ý: Không gửi hơn 1000 ký tự vì chúng có thể bị cắt ngắn. | Chuỗi 1000 |
| <span id="skan::b328108"></span>SKAN | Giá trị của sự kiện | event\_value | S2S | <ul><li>Giá trị mặc định: null</li><li>Chứa một chuỗi đặt bởi các ứng dụng triển khai giải mã tùy chỉnh hoặc sự kiện gửi bởi <Anchor target="_blank" href="/marketers/vi/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor>.</li><li>Các nhà quảng cáo sử dụng giá trị này trong hệ thống của họ. Còn AppsFlyer thì không sử dụng giá trị đó.</li></ul> | Chuỗi (JSON) |
| <span id="skan::15ab0ab2"></span>SKAN | Loại tin cậy | fidelity\_type |  | <ul><li><Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">Phân biệt giữa tùy chọn</Anchor> <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">trình bày quảng cáo</Anchor> ảnh hưởng đến phân bổ. Được biểu thị bằng cách sử dụng các giá trị 0 và 1 như sau:<ul><li>Quảng cáo xem hết (0)</li><li>Quảng cáo do StoreKit hiển thị (1)</li><li>Bỏ qua giá trị trường nếu phiên bản SKAN là phiên bản trước 2.2</li></ul></li></ul> | Số nguyên |
| <span id="skan::3b4ad54f"></span>SKAN | Loại tin cậy | {"skad_fidelity"}  <br />{"_type"} | iOS | <ul><li>Phân biệt giữa các tùy chọn <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">trình bày quảng cáo</Anchor> ảnh hưởng đến việc phân bổ. Được biểu thị bằng cách sử dụng các giá trị 0 và 1 như sau:<ul><li>Quảng cáo xem hết (0)</li><li>Quảng cáo do StoreKit hiển thị (1)</li><li>Bỏ qua giá trị trường nếu phiên bản SKAN là phiên bản trước 2.2. Trường được thêm vào báo cáo nhưng không nhất thiết sẽ được điền</li></ul></li></ul> | Số nguyên |
| <span id="protect360::e2ef1cd4"></span>Protect360 | Lý do gian lận | fraud\_reason | AF | Protect360: Xem lý do cho việc bị chặn. | Chuỗi 100 |
| <span id="protect360::f3bc9fc2"></span>Protect360 | Lý do gian lận phụ | {"fraud_sub"}  <br />{"_reason"} | AF | Protect360: Xem lý do phụ cho việc bị chặn. | Chuỗi 100 |
| <span id="attribution::169162d3"></span>Phân bổ | Liên kết giới thiệu phát Google Play | {"gp_broadcast"}  <br />{"_referrer"} | Cửa hàng Google Play | Google Play Broadcast Referrer | Chuỗi 1024 |
| <span id="attribution::2ad3d84b"></span>Phân bổ | Thời gian nhấp Google Play | gp\_click\_time | Trường Google Play | <ul><li>Thời gian tải trang ứng dụng trong Google Play sau khi nhấp vào quảng cáo.</li><li>Nguồn thời gian: Google API</li><li>Khả dụng từ Android SDK v. 4.8.5.</li><li>Ví dụ: So sánh thời gian install\_time với thời gian gp\_click\_time. Điều này giúp đưa ra một cái nhìn sâu sắc về thời gian từ lúc tải xuống đến lúc một người dùng mở một ứng dụng.</li></ul> | Nhãn thời gian |
| <span id="attribution::d8bdd9fe"></span>Phân bổ | Thời gian bắt đầu cài đặt Google Play | gp\_install\_begin | Cửa hàng Google Play | <ul><li>Thời gian cài đặt bắt đầu</li><li>Nguồn thời gian: Google API</li><li>Có sẵn từ Android SDK V4.8.5</li></ul> | Nhãn thời gian |
| <span id="attribution::67a30c47"></span>Phân bổ | Liên kết giới thiệu Google Play | gp\_referrer | Cửa hàng Google Play | <ul><li>URL giới thiệu của gói được cài đặt.</li><li>Có sẵn từ Android SDK V4.8.5</li></ul> | Chuỗi 1024 |
| <span id="attribution::2191a08e"></span>Phân bổ | Liên kết giới thiệu HTTP | http\_referrer | AF | Xác định địa chỉ trang web được liên kết với URL lượt nhấp AppsFlyer. Bằng cách kiểm tra liên kết giới thiệu, bạn có thể xem yêu cầu được bắt nguồn từ đâu | Chuỗi tối đa 10.000 ký tự |
| <span id="device-info::e0372922"></span>Thông tin thiết bị | idfa | idfa | SDK | ID quảng cáo người dùng có thể đặt lại có thể được tìm thấy trên các thiết bị iOS. Nếu IDFA không có sẵn thì thường được điền bằng Zero. | Tối đa 40 ký tự |
| <span id="device-info::8471310d"></span>Thông tin thiết bị | IDFV | idfv | SDK | ID nhà cung cấp do iOS cung cấp | Tối đa 40 ký tự |
| <span id="device-info::d4bf0a30"></span>Thông tin thiết bị | imei | imei | SDK | ID thiết bị vĩnh viễn | Tối đa 14 ký tự |
| <span id="ad-revenue::5406d519"></span>Doanh thu Quảng cáo | Lượt hiển thị | lượt hiển thị | API doanh thu quảng cáo | Số lần người dùng nhìn thấy quảng cáo | Chuỗi 1024 |
| <span id="attribution::3f60dd27"></span>Phân bổ | Cài đặt App Store | install\_app\_store | SDK | <Anchor target="_blank" href="/marketers/vi/docs/set-up-multi-store-android-attribution">Cửa hàng Android nơi ứng dụng được tải xuống (</Anchor><Anchor target="_blank" href="/marketers/vi/docs/set-up-multi-store-android-attribution">thông tin chi tiết</Anchor>) | Chuỗi 50 |
| <span id="skan::913c6896"></span>SKAN | Ngày cài đặt | install\_date | iOS | Ước tính bởi AppsFlyer dựa trên thời gian đến của bài đăng lại. | Chuỗi thời gian |
| <span id="attribution::15b5bb86"></span>Phân bổ | Thời gian cài đặt | install\_time | Postback | <ul><li>UA: Khởi chạy lần đầu sau khi cài đặt.</li><li>Nhắm mục tiêu lại: Khởi chạy lần đầu sau khi thu hút lại/phân bổ lại</li></ul> | Ngày Giờ |
| <span id="skan::84c4214f"></span>SKAN | Kiểu cài đặt | install\_type | iOS | Lượt cài đặt mới | chuỗi |
| <span id="skan::576274f5"></span>SKAN | Khoảng thời gian | khoảng thời gian | AF | Khoảng thời gian của khung thời gian hoạt động. | Số nguyên |
| <span id="device-location::f8003308"></span>Vị trí thiết bị | IP | ip | AF | <Anchor target="_blank" href="/marketers/vi/docs/determine-user-location">Địa chỉ IP</Anchor> là IPV4 hoặc IPV6. AppsFlyer sử dụng địa chỉ để xác định vị trí của người dùng. Nếu cần, các nhà quảng cáo có thể <Anchor target="_blank" href="/marketers/vi/docs/apply-ip-masking-to-user-data">che địa chỉ IP</Anchor> khỏi các báo cáo và đăng lại. | chuỗi |
| <span id="protect360::d8a27dfc"></span>Protect360 | Là tự nhiên | is\_organic | AF | Cho biết liệu sự kiện trong ứng dụng có được liên kết với một lượt cài đặt tự nhiên hay không. | Chuỗi 100 |
| <span id="attribution::8aef34c8"></span>Phân bổ | Là phân bổ chính | {"is_primary"}  <br />{"_attribution"} | AF | UA: True  <br />  <br />Nhắm mục tiêu lại: Trong khung thời gian thu hút lại, chúng tôi phân bổ cho cả nguồn truyền thông ban đầu (trước khi thu hút lại) và cho nguồn truyền thông thu hút lại. Trong khi sự kiện nằm trong khung thời gian thu hút lại. Nguồn truyền thông ban đầu sẽ là FALSE (không phải phân bổ chính). Nguồn truyền thông thu hút lại sẽ là TRUE. <Anchor target="_blank" href="/marketers/vi/docs/resolve-retargeting-double-attribution">Thông tin chi tiết khác</Anchor> | Enum tối đa 5 ký tự |
| <span id="event::3177f2dd"></span>Sự kiện | Là đã xác thực nhận | {"is_receipt"}  <br />{"_validated"} | AF | true/false/null khi được thực hiện trong SDK, nếu không thì để trống | Enum tối đa 5 ký tự |
| <span id="attribution::e433456e"></span>Phân bổ | Đang nhắm mục tiêu lại | is\_retargeting | Liên kết | <ul><li><Anchor target="_blank" href="/marketers/vi/docs/protect360-raw-data-reports#lý-do-bị-chặn">UA: False</Anchor></li><li><Anchor target="_blank" href="/marketers/vi/docs/protect360-raw-data-reports#lý-do-bị-chặn">Nhắm mục tiêu lại</Anchor>: True đối với lượt chuyển đổi và sự kiện nhắm mục tiêu lại</li></ul> | Enum 5 ký tự boolean |
| <span id="attribution::1fb276b0"></span>Phân bổ | ID từ khóa | keyword\_id | Liên kết | ID từ khóa được mạng quảng cáo trả về. Đây là ID của af\_keyword. | Chuỗi 100 |
| <span id="attribution::dc04765b"></span>Phân bổ | Loại so khớp từ khóa | {"keyword_match"}  <br />{"_type"} | AF | <ul><li>Loại so khớp từ khóa này chỉ được cung cấp bởi Google AdWords.</li><li>Bắt đầu từ ngày 15 tháng 2 năm 2021, trường này sẽ không còn được điền nữa liên quan đến Apple Search Ads.</li></ul> | Chuỗi 100 |
| <span id="attribution::9dd48973"></span>Phân bổ | Từ khóa | af\_keywords | Liên kết | Từ được sử dụng trong phần tìm kiếm trực tuyến của người dùng. Theo báo cáo của mạng quảng cáo | Chuỗi 100 |
| <span id="device-info::5d72ff40"></span>Thông tin thiết bị | ngôn ngữ | ngôn ngữ | SDK | <Anchor target="_blank" href="https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/LanguageandLocaleIDs/LanguageandLocaleIDs.html">Ngôn ngữ (địa phương) được báo cáo bởi thiết bị và được đặt bởi</Anchor> <Anchor target="_blank" href="https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/LanguageandLocaleIDs/LanguageandLocaleIDs.html">HĐH của thiết bị</Anchor>. Thường có dạng ll-DD. Trong đó ll là ngôn ngữ và DD là phương ngữ. Ví dụ: en-ZA có nghĩa là tiếng Anh được sử dụng ở Nam Phi. | Chuỗi 20 |
| <span id="device-info::e79f7a7b"></span>Thông tin thiết bị | Giới hạn theo dõi quảng cáo | is\_lat | SDK | Giới hạn theo dõi quảng cáo (LAT):<ul><li>iOS: Bắt đầu từ iOS 14, LAT không còn được Apple hỗ trợ. Xác định trạng thái quyền riêng tư của người dùng bằng ATT. Trong trường hợp này, bỏ qua is\_lat.<br />Trước phiên bản iOS 14, nếu được đặt thành true, IDFA sẽ không khả dụng và được đặt về 0.</li><li><Anchor target="_blank" href="https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info#public-constructor-summary">Android</Anchor>: Khi đặt thành true, người dùng đã lựa chọn không tham gia quảng cáo dựa trên mối quan tâm. GAID sẽ không thu thập dữ liệu và thay vào đó sẽ hiển thị các số 0.</li></ul> | Enum 5 ký tự boolean |
| <span id="attribution::cecc12c5"></span>Phân bổ | Loại so khớp | match\_type | AF | <Anchor target="_blank" href="/marketers/vi/docs/appsflyer-attribution-model#phương-thức-phân-bổ">Loại phương thức phân bổ</Anchor>. Giá trị có thể có bao gồm:<ul><li>SRN</li><li>id\_matching</li><li>probabilistic</li><li>deeplink</li><li>preinstall</li><li>gp\_referrer (Chuỗi liên kết giới thiệu Google Play)</li><li><Anchor target="_blank" href="/marketers/vi/docs/set-up-multi-store-android-attribution#referrer-implementation-thirdparty-android-app-stores">Liên kết giới thiệu cửa hàng ứng dụng Android của bên thứ ba</Anchor></li></ul> | Chuỗi 50 |
| <span id="skan::ae39e2c4"></span>SKAN | Bộ đếm sự kiện tối đa | {"max_event"}  <br />{"_counter"} | AF | Để xác định số lần người dùng thực hiện một sự kiện trong ứng dụng nhất định, hãy sử dụng công thức: [làm tròn (min\_event\_counter + max\_event\_counter) / 2]. Lưu ý! Bạn phải làm tròn đến số nguyên gần nhất.  <br />Ví dụ:  <br />A. Nếu min = 0 và max = 1 thì trung bình là 0,5; làm tròn lên trả về kết quả là 1.  <br />B. Nếu min = 5 và max = 10 thì trung bình là 7,5; làm tròn lên trả về kết quả là 8. | Số nguyên |
| <span id="skan::11f44c7e"></span>SKAN | Doanh thu tối đa | max\_revenue | AF | Doanh thu luôn được cung cấp trong trường skad\_revenue. Nếu bạn sử dụng SKAN 4 hoặc chế độ Tùy chỉnh, phạm vi bộ chứa được liên kết với sự kiện và được sử dụng để tính skad\_revenue sẽ được mô tả bằng min\_revenue và max\_revenue. | Số thực |
| <span id="skan::61d427e9"></span>SKAN | Thời gian tối đa sau khi cài đặt | {"max_time"}  <br />{"_post_install"} | AF | <ul><li>Trong Chuyển đổi tùy chỉnh: AppsFlyer tính thời gian cài đặt là thời gian đến của bài đăng lại - 36 giờ - trung bình (min\_time\_post\_install + max\_time\_post\_install). Tuy nhiên, nếu CV=0 thì trung bình (min\_time\_post\_install + max\_time\_post\_install) được coi là 0.</li><li>Trong Chuyển đổi giải mã: min\_time\_post\_install ít hơn một giờ so với thời gian được đặt trong max\_time\_post\_install, tương đương với hours\_from\_install do bạn đã đặt trong ánh xạ Chuyển đổi giải mã.</li></ul> | Số nguyên |
| <span id="pba-attribution"></span>Phân bổ PBA | Kênh truyền thông | media\_channel | SDK Web | Kênh truyền thông được phân bổ cho lượt truy cập trang web | chuỗi |
| <span id="attribution::83b91456"></span>Phân bổ | Nguồn truyền thông | media\_source | Liên kết | <Anchor target="_blank" href="/marketers/vi/docs/about-raw-data-identifier-restrictions#hạn-chế-nguồn-truyền-thông">Nguồn truyền thông được phân bổ cho một sự kiện hoặc</Anchor> <Anchor target="_blank" href="/marketers/vi/docs/about-raw-data-identifier-restrictions#hạn-chế-nguồn-truyền-thông">bị hạn chế</Anchor> | Chuỗi 50 |
| <span id="ad-revenue::63a5ea9a"></span>Doanh thu Quảng cáo | Mạng Trung gian | mediation  <br />\_network | API doanh thu quảng cáo | Mạng trung gian về doanh thu quảng cáo báo cáo sự kiện cho AppsFlyer | Chuỗi 1024 |
| <span id="skan::f2af60ce"></span>SKAN | Số sự kiện tối thiểu | {"min_event"}  <br />{"_counter"} | AF | Dùng để tính số lần người dùng thực hiện một sự kiện. Để xác định số lần người dùng thực hiện một sự kiện trong ứng dụng cụ thể, hãy sử dụng công thức: [làm tròn (min\_event\_counter + max\_event\_counter) / 2] . Lưu ý! Bạn phải làm tròn đến số nguyên gần nhất.  <br />Ví dụ:  <br />A. Nếu min = 0 và max = 1 thì trung bình là 0,5; làm tròn lên trả về kết quả là 1.  <br />B. Nếu min = 5 và max = 10 thì trung bình là 7,5; làm tròn lên trả về kết quả là 8. | Số nguyên |
| <span id="skan::224372e8"></span>SKAN | Doanh thu tối thiểu | min\_revenue | AF | Doanh thu luôn được cung cấp trong trường skad\_revenue. Nếu bạn sử dụng SKAN 4 hoặc chế độ Tùy chỉnh, phạm vi bộ chứa được liên kết với sự kiện và được sử dụng để tính skad\_revenue sẽ được mô tả bằng min\_revenue và max\_revenue. | Số thực |
| <span id="skan::2c7e94a3"></span>SKAN | Thời gian tối thiểu sau khi cài đặt | {"min_time"}  <br />{"_post_install"} | AF | <ul><li>Trong Chuyển đổi tùy chỉnh: AppsFlyer tính thời gian cài đặt là thời gian đến của bài đăng lại - 36 giờ - trung bình (min\_time\_post\_install + max\_time\_post\_install). Tuy nhiên, nếu CV=0 thì trung bình (min\_time\_post\_install + max\_time\_post\_install) được coi là 0.</li><li>Trong Chuyển đổi giải mã: min\_time\_post\_install ít hơn một giờ so với thời gian được đặt trong max\_time\_post\_install, tương đương với hours\_from\_install do bạn đã đặt trong ánh xạ Chuyển đổi giải mã.</li></ul> | Số nguyên |
| <span id="ad-revenue::90d3bcb3"></span>Doanh thu Quảng cáo | Mạng Kiếm tiền | monetization  <br />\_network | API doanh thu quảng cáo | Mạng doanh thu quảng cáo gửi quảng cáo | Chuỗi 1024 |
| <span id="iapsubscription::ebbabfd3"></span>Đăng ký  <br />IAP | Doanh thu thuần | af\_net\_revenue | API Doanh thu Thực | Doanh thu thuần được tính dựa trên tất cả các lý do được cân nhắc. Xem af\_net\_revenue\_factors. |  |
| <span id="iapsubscription::d4d47a47"></span>Đăng ký  <br />IAP | Quốc gia doanh thu thuần | {"af_net_revenue"}  <br />{"_country"} | API Doanh thu Thực | <ul><li>Mã quốc gia ISO gồm hai chữ cái áp dụng thuế.</li><li>Ví dụ: GB</li></ul> |  |
| <span id="iapsubscription::398dcab"></span>Đăng ký  <br />IAP | Hệ số doanh thu thuần | {"af_net_revenue"}  <br />{"_factors"} | API Doanh thu Thực | <ul><li>Một mảng trình bày tất cả các lý do được cân nhắc tạo ra số tiền af\_net\_revenue như được báo cáo.</li><li>Giá trị mẫu: store\_commission</li></ul> |  |
| <span id="iapsubscription::45acb981"></span>Đăng ký  <br />IAP | Mã bưu chính doanh thu thuần | {"af_net_revenue"}  <br />{"_postal_code"} | API Doanh thu Thực | <ul><li>Chuỗi gồm chữ cái và/hoặc số</li><li>Ví dụ: L4J8E3</li></ul> |  |
| <span id="iapsubscription::e1bc387a"></span>Đăng ký  <br />IAP | Vùng lãnh thổ doanh thu thuần | {"af_net_revenue"}  <br />{"_subdivision"} | API Doanh thu Thực | <ul><li>Một số quốc gia có thể có tiểu bang/vùng lãnh thổ bổ sung. Điều này được giải quyết theo mã vùng lãnh thổ ISO 3166-2.</li><li>Bao gồm mã quốc gia và mã vùng lãnh thổ.</li><li>Ví dụ: US-CA</li></ul> |  |
| <span id="iapsubscription::9767b912"></span>Đăng ký  <br />IAP | Doanh thu thuần chưa bao gồm thuế | {"af_net_revenue"}  <br />{"_tax_exclusive"} | API Doanh thu Thực | <ul><li>Thông số Boolean, true hoặc false.</li><li>False có nghĩa là thuế đã nằm trong tổng doanh thu.</li><li>True có nghĩa là thuế được thêm vào tổng doanh thu đã nêu. Ví dụ: ở Hoa Kỳ hoặc Canada, nơi giá ghi nhãn không bao gồm thuế bán hàng.</li></ul> |  |
| <span id="iapsubscription::60f8530"></span>Đăng ký  <br />IAP | Tên thuế doanh thu thuần | {"af_net_revenue"}  <br />{"_tax_name"} | API Doanh thu Thực | <ul><li>Tên trong hóa đơn khách hàng mô tả loại thuế cụ thể.</li><li>Ví dụ: Doanh số, thuế GTGT, GST</li></ul> |  |
| <span id="iapsubscription::e9ec3c4c"></span>Đăng ký  <br />IAP | Thuế suất doanh thu thuần | {"af_net_revenue"}  <br />{"_tax_rate"} | API Doanh thu Thực | <ul><li>Con số tính đến 4 chữ số thập phân để thể hiện tỷ lệ thuế thu được.</li><li>Ví dụ: 7,25</li></ul> |  |
| <span id="attribution::7160d53a"></span>Phân bổ | ID tài khoản mạng | network  <br />\_account\_id | Liên kết | ID tài khoản của nhà quảng cáo với mạng quảng cáo | Chuỗi 100 |
| <span id="device-info::4afa15f"></span>Thông tin thiết bị | <Anchor target="_blank" href="/marketers/vi/docs/appsflyer-knowledge-base-glossary#o">OAID</Anchor> | oaid | SDK | ID người dùng có thể đặt lại trên một số thiết bị Android thường thay thế cho GAID | Tối đa 40 ký tự |
| <span id="device-info::44749108"></span>Thông tin thiết bị | người điều hành | người điều hành | SDK | <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getNetworkOperatorName()">Tên của nhà cung cấp dịch vụ di động bắt nguồn từ SIM MCCMNC. Có sẵn nếu người dùng đã đăng ký mạng bằng Android</Anchor> <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getNetworkOperatorName()">getNetworkOperatorName()</Anchor> | Chuỗi 50 |
| <span id="iapsubscription::ddec7a40"></span>Đăng ký  <br />IAP | ID đặt xe | af\_order\_id | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>ID đơn đặt hàng cho giao dịch</li><li>Chỉ dành cho Android</li></ul> |  |
| <span id="iapsubscription::6a1d1d2a"></span>Đăng ký  <br />IAP | ID giao dịch gốc | {"af_original"}  <br />{"_transaction_id"} | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>ID giao dịch ban đầu</li><li>Chỉ dành cho iOS</li></ul> |  |
| <span id="attribution::2e20e418"></span>Phân bổ | URL gốc | original\_url | Liên kết | <ul><li>UA: URL lượt nhấp/hiển thị được sử dụng. Nếu liên kết là Liên kết có gắn Thương hiệu: trường được điền bằng liên kết gắn thương hiệu đó.</li><li>Nhắm mục tiêu lại: chứa một trong các mục sau: Liên kết nhắm mục tiêu lại, dữ liệu liên kết sâu, giá trị trống cho SRN.</li></ul> | Chuỗi 10.000 (URL) |
| <span id="device-info::c9430692"></span>Thông tin thiết bị | Phiên bản hệ điều hành | os\_version | SDK | Phiên bản hệ điều hành của thiết bị | Chuỗi 8 |
| <span id="attribution::9067a60e"></span>Phân bổ | Đối tác | af\_prt | Liên kết | Mã định danh của cơ quan. Đối với SKAN, có thể sẽ không được điền | chuỗi |
| <span id="ad-revenue::88ea46f4"></span>Doanh thu Quảng cáo | Vị trí đặt | vị trí dặt | API doanh thu quảng cáo | Vị trí quảng cáo được hiển thị trong ứng dụng | Chuỗi 1024 |
| <span id="device-info::858b3f6a"></span>Thông tin thiết bị | nền tảng | nền tảng | SDK | Nền tảng thiết bị: iOS, Android hoặc Windows Mobile | Chuỗi Enum 12 |
| <span id="device-location::9d71ef7e"></span>Vị trí thiết bị | Mã bưu chính | postal\_code | AF | Sử dụng địa chỉ IP của thiết bị do SDK báo cáo. Đối với SKAN, bắt đầu từ ngày 30 tháng 8 năm 2021, luôn là null | Chuỗi tối đa 10 ký tự |
| <span id="skan::546f8b91"></span>SKAN | Chỉ mục trình tự đăng lại | {"skad_postback"}  <br />{"_sequence_index"} | iOS | <ul><li>Giá trị thể hiện khung thời gian SKAN, là 0, 1 hoặc 2.</li><li>Đối với SKAN 3, giá trị là 0</li></ul> | Số nguyên |
| <span id="iapsubscription::bb6f0cb2"></span>Đăng ký  <br />IAP | ID sản phẩm | af\_product\_id | Trình kết nối SDK giao dịch mua của AppsFlyer | ID sản phẩm của gói đăng ký |  |
| <span id="iapsubscription::a48bb9e9"></span>Đăng ký  <br />IAP | Ngày mua | {"af_purchase"}  <br />{"_date_ms"} | Trình kết nối SDK giao dịch mua của AppsFlyer | Ngày mua cho sự kiện trong ứng dụng đối với ID sản phẩm được báo cáo |  |
| <span id="iap"></span>IAP | Trạng thái giao dịch mua | af\_purchase\_state | Trình kết nối SDK giao dịch mua của AppsFlyer | Những giá trị có thể có:<ul><li>Purchased</li><li>Canceled</li><li>Pending (Đang chờ xử lý)</li></ul> |  |
| <span id="iapsubscription::4d962f68"></span>Đăng ký  <br />IAP | Token giao dịch mua | {"af_purchase"}  <br />{"_token"} | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>Token cho giao dịch mua</li><li>Chỉ dành cho Android</li></ul> |  |
| <span id="pba"></span>PBA | Thông số truy vấn | query\_params | Liên kết | Thông số truy vấn trên URL chuyển hướng (sau ?)  <br />Ví dụ: [https://www.brandpitt.com/signin?utm\_source=Google  <br />&utm\_term=shoes  <br />&utm\_campaign=cool  <br />&c=summer  <br />&af\_siteid=publisher  <br />&af\_sub1=helloworld  <br />&af\_keyword=shoes](https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes)<br /><br />Nếu URL không có thông số truy vấn, giá trị sẽ là null | chuỗi |
| <span id="iapsubscription::b0119997"></span>Đăng ký  <br />IAP | Lý do | af\_reason | Trình kết nối SDK giao dịch mua của AppsFlyer | Trong các sự kiện liên quan đến hủy bỏ hoặc rời bỏ, lý do khiến người dùng rời bỏ hoặc hủy bỏ. Những giá trị có thể có:<ul><li>iOS:<ul><li>cancel\_intent</li><li>billing\_issue</li><li>declined\_price\_increase</li><li>product\_unavailable</li></ul></li><li>Android:<ul><li>Dịch vụ này không đủ cho tôi sử dụng</li><li>Vấn đề kỹ thuật</li><li>Lý do liên quan đến chi phí</li><li>Tôi tìm thấy một ứng dụng tốt hơn</li><li>Khác</li></ul></li><li>Trong các sự kiện tiếp tục gói đăng ký, lý do người dùng tiếp tục sử dụng gói đăng ký. Những giá trị có thể có: Android: tạm dừng và tiếp tục<br />tắt và bật tự động gia hạn</li><li>Trong các sự kiện liên quan đến hoàn tiền, lý do mà người dùng nhận được tiền hoàn lại. Những giá trị có thể có: iOS: 1: sự cố với ứng dụng của bạn<br />0: lý do khác</li></ul> |  |
| <span id="skan::8e4acd4"></span>SKAN | Tải lại | skad  <br />\_redownload | iOS | Nếu là true, ứng dụng đã được tải xuống lại | Boolean |
| <span id="attribution::15cc3657"></span>Phân bổ | Cửa sổ Tương tác lại | {"af_reengagement"}  <br />{"_window"} | Liên kết | <ul><li>Nhắm mục tiêu lại: Khoảng thời gian trong đó các sự kiện được phân bổ cho một chiến dịch nhắm mục tiêu lại</li><li>Lưu ý: Trường này không được điền vào trong các chiến dịch nhắm mục tiêu lại.</li></ul> | Chuỗi tối đa 3 ký tự |
| <span id="iapsubscription::d5fc1fe4"></span>Đăng ký  <br />IAP | ID giao dịch hoàn tiền | {"af_refunded"}  <br />{"_transaction_ids"} | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>Một mảng gồm tất cả các ID giao dịch được hoàn tiền</li><li>Chỉ dành cho iOS</li></ul> |  |
| <span id="device-location::1720981c"></span>Vị trí thiết bị | Vùng | vùng | AF | Sử dụng địa chỉ IP của thiết bị do SDK báo cáo. Đối với SKAN, được xác định theo country\_code | Chuỗi 100 |
| <span id="protect360::d685b64e"></span>Protect360 | Lý do bị Từ chối | rejected\_reason | AF | Protect360: Có kế hoạch ngừng hỗ trợ. Hiện chứa lý do bị chặn. | Chuỗi 100 |
| <span id="protect360::440536f1"></span>Protect360 | Giá trị lý do bị từ chối | rejected  <br />{"_reason_value"}  <br />Trong Data Locker: validation  <br />{"_reason_value"} | AF | <ul><li>Protect360: Hiển thị người đóng góp hợp lệ (nguồn truyền thông) đối với lượt cài đặt/sự kiện trong ứng dụng hậu phân bổ bị đánh cắp. Được điền bằng người đóng góp[1-3] hoặc tự nhiên.</li><li>Trong Data Locker, giá trị điều này hiển thị dưới dạng validation\_reason\_value.</li></ul> | Chuỗi 100 |
| <span id="attribution::eecda2a2"></span>Phân bổ | Loại lượt chuyển đổi nhắm mục tiêu lại | retargeting  <br />\_conversion\_type | AF | <ul><li>UA : Cài đặt lại</li><li>Nhắm mục tiêu lại: Thu hút lại, Phân bổ lại</li><li>Kế hoạch ngừng hỗ trợ: Trong tương lai trường này sẽ bị ngừng hỗ trợ. Sử dụng conversion\_type và campaign\_type để xác định trường hợp của lượt chuyển đổi.</li></ul> | Enum tối đa 14 ký tự |
| <span id="skan::d831aefd"></span>SKAN | Doanh thu | skad\_revenue | iOS | Số tiền doanh thu sự kiện tính bằng USD. | Số thực kiểu float |
| <span id="app::89931c41"></span>Ứng dụng | Phiên bản SDK | sdk\_version | SDK | Phiên bản AppsFlyer SDK | Chuỗi 8 |
| <span id="ad-revenue::ae2875be"></span>Doanh thu Quảng cáo | Phân đoạn | phân đoạn | API doanh thu quảng cáo | Tên phân đoạn quảng cáo của doanh thu quảng cáo | Chuỗi 1024 |
| <span id="attribution::e9b53459"></span>Phân bổ | ID trang | af\_siteid | Liên kết | ID nhà phát hành | Chuỗi 24 |
| <span id="skan::8c407dd5"></span>SKAN | Khung thời gian đo lường SKAN | measurement  <br />\_window | AF | Thời lượng của khung thời gian hoạt động. Mặc định là 24 giờ. | Số nguyên |
| <span id="skan::a36c9f3c"></span>SKAN | Chế độ SKAN | skad\_mode | AF | Chế độ đo lường chuyển đổi được sử dụng để giải mã đăng lại của iOS. Tùy chọn:<ul><li>custom\_decode</li><li>doanh thu</li><li>sự kiện</li><li>skan4</li><li>custom\_encode</li><li>thu hút</li></ul> | chuỗi |
| <span id="skan::b186321d"></span>SKAN | ID giao dịch SKAN | skad  <br />\_transaction\_id | iOS | ID đăng lại do Apple cung cấp | chuỗi |
| <span id="skan::3f316453"></span>SKAN | Phiên bản SKAN | skad\_version | iOS | Phiên bản SKAN | chuỗi |
| <span id="skan::dac0929a"></span>SKAN | ID ứng dụng nguồn | {"ad_network"}  <br />{"_source_app_id"} (1) | Mạng Quảng cáo | ID ứng dụng của nhà phát hành được báo cáo bởi mạng quảng cáo. Sử dụng để giúp điều hòa chi phí; được báo cáo bởi mạng quảng cáo. Ứng dụng của nhà phát hành cung cấp cơ sở cho dữ liệu này. Trường được thêm vào báo cáo nhưng không nhất thiết sẽ được điền | chuỗi |
| <span id="skan::6d2ea88c"></span>SKAN | ID ứng dụng nguồn | {"skad_source"}  <br />{"_app_id"} | iOS | <ul><li>ID trang web - ứng dụng đăng quảng cáo.</li><li>Trường có được điền hay không phụ thuộc vào ngưỡng quyền riêng tư</li></ul> | chuỗi |
| <span id="skan::3dbc953"></span>SKAN | Miền nguồn | {"skad_source"}  <br />{"_domain"} | iOS | <ul><li>Giá trị thể hiện nguồn quảng cáo trên web có thể phân bổ.</li><li>Đối với SKAN 3, giá trị là null.</li></ul> | chuỗi |
| <span id="skan::19de61ba"></span>SKAN | Mã định danh của nguồn | {"skad_source"}  <br />{"_identifier"} | iOS | <ul><li>Giá trị có thể lên đến 4 chữ số.</li><li>Đối với SKAN 3, giá trị là null.</li></ul> | chuỗi |
| <span id="device-location::6ae9b695"></span>Vị trí thiết bị | Bang | Bang | AF | Sử dụng địa chỉ IP của thiết bị do SDK báo cáo | Chuỗi 100 |
| <span id="iapsubscription::22a14b24"></span>Đăng ký  <br />IAP | Cửa hàng | af\_store | Trình kết nối SDK giao dịch mua của AppsFlyer | Cửa hàng ứng dụng bán sản phẩm của gói đăng ký |  |
| <span id="iapsubscription::bd419a23"></span>Đăng ký  <br />IAP | Hoa hồng cửa hàng | store\_commission | API Doanh thu Thực | <ul><li>Phần trăm hoa hồng đã tính mà cửa hàng nhận được từ sản phẩm đã bán.</li><li>Hiển thị dưới dạng số thập phân.</li><li>Ví dụ: 30</li></ul> |  |
| <span id="attribution::4c11e393"></span>Phân bổ | Trang sản phẩm của cửa hàng | {"store_product"}  <br />{"_page"} | AF | Trang sản phẩm tùy chỉnh trong Apple App Store, nơi người dùng đã được chuyển hướng đến. Có sẵn: phiên bản iOS 15 trở lên | Chuỗi 100 |
| <span id="device-info::2dc09e38"></span>Thông tin thiết bị | Lưu trữ lượt cài đặt lại | store\_reinstall | SDK | <ul><li>Cửa hàng ứng dụng Apple xác định xem người dùng do Apple Search Ads mang đến có được cài đặt lại bằng ID người dùng Apple hay không:</li><li>Người dùng mới: false</li><li>Cài đặt lại bởi người dùng hiện có: true</li></ul> | Enum 5 ký tự boolean |
| <span id="attribution::eaeca85c"></span>Phân bổ | Thông số phụ [n] | af\_sub[n] (n=1-5) | Liên kết | Thông số được nhà quảng cáo nhập trong đường dẫn phân bổ | Chuỗi 100 |
| <span id="attribution::9fdff16d"></span>Phân bổ | ID Trang web phụ | af\_sub\_siteid | Liên kết | ID nhà phát hành phụ | Chuỗi 50 |
| <span id="subscription::9d10090e"></span>Đăng ký | Ngày hết hạn của gói đăng ký | {"af_expires"}  <br />{"_date_ms"} |  | Ngày hết hạn của chu kỳ thanh toán gói đăng ký hiện tại |  |
| <span id="subscription::6f140cd3"></span>Đăng ký | Loại quyền sở hữu gói đăng ký | {"af_subscription"}  <br />{"_ownership_type"} | Trình kết nối SDK giao dịch mua của AppsFlyer | FAMILY\_SHARED có nghĩa là người dùng có quyền truy cập thông qua chia sẻ trong gia đình. PURCHASED có nghĩa là người dùng trả tiền đã thực hiện giao dịch mua. |  |
| <span id="subscription::b4ee3dae"></span>Đăng ký | Loại thời gian gói đăng ký | af\_period\_type | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>Loại gói đăng ký hoặc thời gian dùng thử.</li><li>Những giá trị có thể có: dùng thử, giới thiệu, bình thường</li></ul> |  |
| <span id="skan::c7910cfb"></span>SKAN | Nhãn thời gian | nhãn thời gian | Mạng Quảng cáo | Thời gian AppsFlyer nhận được đăng lại  <br />Đối với Google Ads và quảng cáo Meta, đây là thời gian AppsFlyer nhận dữ liệu tương ứng từ API Google Ads và quảng cáo Meta. | Nhãn thời gian |
| <span id="iapsubscription::4571d5da"></span>Đăng ký  <br />IAP | ID Giao dịch | af\_transaction\_id | Trình kết nối SDK giao dịch mua của AppsFlyer | <ul><li>ID của giao dịch</li><li>Chỉ dành cho iOS</li></ul> |  |
| <span id="device-info::a74b0cd"></span>Thông tin thiết bị | Tác nhân người dùng | user\_agent | Liên kết | Tác nhân người dùng URL/thiết bị | Chuỗi 1024 |
| <span id="device-info::fdb1b524"></span>Thông tin thiết bị | wifi | wifi | SDK | Đặt thành TRUE hoặc FALSE | Enum 5 ký tự boolean |
| <span id="iap::a1f84da0"></span>IAP |  | {"af_cancelation"}  <br />{"_date_ms"} | Trình kết nối SDK giao dịch mua của AppsFlyer | Ngày hủy bỏ |  |
| <span id="skan::d5ea0b47"></span>SKAN |  | did\_win | iOS | <ul><li>Được sử dụng để phân biệt giữa các chiến dịch <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">đóng góp cho hoặc được phân bổ</Anchor> bằng lượt cài đặt.</li><li>Nếu là true, thì chiến dịch được phân bổ vì đã mang lại lượt cài đặt.</li><li>Nếu là false, chiến dịch được công nhận là góp phần mạng đến lượt cài đặt nhưng chiến dịch này không được đưa vào bất kỳ bảng điều khiển hoặc báo cáo SKAN nào.</li><li>Nếu là null thì iOS sẽ không nhập vào trường này do <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">dùng phiên bản iOS hoặc SKAdNetwork đã cũ</Anchor>.</li></ul> | Boolean |
| <span id="skan::ed9e6b7a"></span>SKAN |  | event\_uuid | AF | Một mã định danh ngẫu nhiên duy nhất cho phép các đối tác xác định các bài đăng lại trùng lặp | chuỗi |
| <span id="skan::3cd1002"></span>SKAN |  | source\_app\_id | AF | ID trang web. Ứng dụng đăng quảng cáo. Trường này giống với skad\_source\_app\_id | chuỗi |

<div data-zendesk-anchors="rawdata-fields-dictionary=t%E1%BB%AB-%C4%91i%E1%BB%83n-tr%C6%B0%E1%BB%9Dng-d%E1%BB%AF-li%E1%BB%87u-th%C3%B4 01H8BNKT33BS52JW7VSJW9CZZN=t%E1%BB%AB-%C4%91i%E1%BB%83n-tr%C6%B0%E1%BB%9Dng-d%E1%BB%AF-li%E1%BB%87u-th%C3%B4 01H8BNKT33XGHES55AZXCY1H03=l%E1%BB%9Di-khuy%C3%AAn" />

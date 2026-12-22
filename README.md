# MeowTab – Chính sách quyền riêng tư

_Cập nhật lần cuối: 22/12/2026. Áp dụng cho MeowTab 1.0.0 trở lên. English version below._

MeowTab là tiện ích trình duyệt vẽ một chú mèo hoạt hình nhỏ lên các trang web bạn đang xem.

## MeowTab không làm gì

- Không bán hay chia sẻ dữ liệu người dùng, và không có dữ liệu nào được gửi tới nhà phát triển. Phần ít ỏi được dùng (con trỏ chuột và cú nhấp để mèo cử động, cùng cài đặt của bạn) chỉ nằm trên máy của bạn, như mô tả bên dưới.
- Không gửi gì qua mạng. Không có máy chủ, không phân tích, không quảng cáo, không theo dõi, không có mã của bên thứ ba.
- Không đọc, sao chép hay thay đổi nội dung trang web. Tiện ích chỉ thêm lớp phủ riêng (chú mèo và chiếc hộp carton nếu bạn bật).
- Không ghi lại lịch sử duyệt web.

## Dữ liệu được lưu trên máy của bạn

MeowTab dùng bộ nhớ `storage` của Chrome, chỉ trên máy của bạn, để lưu:

- Cài đặt: bật/tắt, kích thước, tốc độ, đuổi theo chuột, màn xuất hiện, hộp carton, phụ kiện.
- Tên các trang web mà bạn đã tự tắt mèo (ví dụ `example.com`).
- Vị trí chiếc hộp, dưới dạng một số từ 0 đến 1.
- Hai dấu hiệu để màn xuất hiện chỉ chạy một lần mỗi khi mở trình duyệt.

Gỡ tiện ích là các dữ liệu này bị xóa.

## Con trỏ chuột

Vị trí con trỏ và cú nhấp chuột chỉ được dùng tức thời trong bộ nhớ khi trang đang mở, để mèo cử động. Chúng không bao giờ được lưu hay gửi đi.

## Quyền

- **storage**: lưu các cài đặt nêu trên.
- **Truy cập trang web (`http://*/*`, `https://*/*`)**: để vẽ mèo lên trang bạn đang xem. Bạn có thể giới hạn quyền này trong `chrome://extensions`, hoặc tắt mèo trên từng trang trong bảng cài đặt.

## Thay đổi

Nếu chính sách thay đổi, bản mới sẽ được đăng tại đây với ngày cập nhật mới.

## Liên hệ

Có câu hỏi, hãy mở một issue trong kho GitHub chứa trang này (thẻ "Issues").

---

# MeowTab – Privacy Policy

_Last updated: 2026-12-22. Applies to MeowTab 1.0.0 and later._

MeowTab is a browser extension that draws a small animated cat on the web pages you visit.

## What MeowTab does not do

- It does not sell or share any user data, and none of it reaches the developer. The little it uses (mouse pointer and clicks for the animation, and your settings) stays on your computer, as described below.
- It does not send anything over the network. It has no server, no analytics, no ads, no tracking and no third-party code. All images and scripts are inside the extension.
- It does not read, copy or change the content of the pages you visit. It only adds its own overlay (the cat and, if you turn it on, a cardboard box).
- It does not record your browsing history.

## What is stored, and where

MeowTab uses Chrome's `storage` on your own computer only:

| Stored item | Why |
|---|---|
| Your settings (on/off, size, speed, follow, entrance animation, cardboard box on/off, accessory) | So the cat looks and behaves the way you chose |
| Hostnames where you turned the cat off (for example `example.com`) | So the cat stays off on those sites. Only sites you switch off yourself are listed |
| Where the cardboard box stands, as a number from 0 to 1 | So the box stays where you put it |
| Two flags for the entrance animation (played this browser session; just installed) | So the entrance plays only once per browser session |

None of this leaves your computer. Removing the extension deletes it.

## Mouse pointer

The cat reacts to your mouse pointer (it can follow it, and you can pet it). The pointer position and mouse clicks are used only in memory while the page is open, to animate the cat. They are never saved and never sent anywhere.

## Permissions

- **storage**: keeps the settings listed above.
- **Access to websites (`http://*/*`, `https://*/*`)**: needed to draw the cat on ordinary web pages. MeowTab uses this only to add its overlay. You can limit it in `chrome://extensions` → MeowTab → Details → Site access (for example "On specific sites"), or switch the cat off per site in the popup.

## Changes

If this policy changes, the new version will be published with the extension update, with a new date above.

## Contact

Questions: open an issue in the GitHub repository that hosts this page (the "Issues" tab).

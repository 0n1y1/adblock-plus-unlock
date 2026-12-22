# Adblock Plus · Bản cục bộ

Bản Adblock Plus đã chỉnh sửa cho Chrome, kèm các danh sách lọc quảng cáo và quy tắc xử lý thông báo cookie, thành phần gây xao nhãng và phần tóm tắt AI.

**Phiên bản** [`v4.54.0`](https://github.com/coolnguyen/adblock-plus-local/tree/v4.54.0) · [Manifest V3](manifest.json)

## Cài vào Chrome 127 trở lên

1. Chọn **Code → Download ZIP** trên GitHub rồi giải nén. Nếu đã clone repo, dùng luôn thư mục vừa clone.
2. Mở `chrome://extensions`, bật **Chế độ dành cho nhà phát triển** (*Developer mode*).
3. Nhấn **Tải tiện ích đã giải nén** (*Load unpacked*) và chọn thư mục gốc chứa [`manifest.json`](manifest.json) cùng README này.

## Kiểm tra sau khi cài

- Mở một trang web thông thường và bấm biểu tượng **Adblock Plus** để kiểm tra trạng thái lọc cho trang đó.
- Mở **Tùy chọn** của tiện ích để xem danh sách bộ lọc. Thay đổi từng mục rồi tải lại trang để so sánh.
- Nếu bố cục trang bị lỗi, thử tạm tắt lọc cho riêng trang đó. Khi so sánh với AdBlock, hãy thử từng tiện ích riêng để biết bộ lọc nào gây ra thay đổi.

## Cấu trúc và quyền

| Thành phần | Vai trò |
| --- | --- |
| [`background.js`](background.js) | Service worker xử lý tác vụ nền. |
| [`popup.html`](popup.html) và [`options.html`](options.html) | Trạng thái theo trang và cấu hình chung. |
| [`data/rules/abp/`](data/rules/abp/) | Dữ liệu danh sách lọc theo cú pháp ABP. |
| [`data/rules/dnr/`](data/rules/dnr/) | Bộ quy tắc dành cho `declarativeNetRequest` của Chrome. |

Manifest khai báo 61 bộ quy tắc tĩnh, trong đó 3 bộ được đánh dấu bật mặc định. Tiện ích yêu cầu quyền trên mọi URL (`<all_urls>`) để xử lý yêu cầu mạng và nội dung trang. Khi thay đổi cấu hình, số bộ đang hoạt động có thể khác.

## Nguồn gốc

Đây là bản **GPLv3 Free Local Edition** đã đóng gói. Phần đầu của [`COPYING`](COPYING) ghi các chỉnh sửa ngày 07/12/2026 và thông tin bản quyền của eyeo GmbH. Phần tiếp theo chứa toàn văn GNU GPL v3. Repo giữ nguyên thông báo đó cùng các tài nguyên của gói.

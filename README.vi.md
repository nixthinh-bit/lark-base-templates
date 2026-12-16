<h3 align="center">Lark Base Templates</h3>
<p align="center">Bộ mẫu Lark (Feishu) Base bấm vào là nhân bản được, dùng cho việc thật.</p>
<p align="center">
  🇬🇧 <a href="README.md">English</a>&nbsp;&nbsp;·&nbsp;&nbsp;🇻🇳 <b>Tiếng Việt</b>
</p>

---

Bộ sưu tập mẫu Lark Base tôi dựng cho công việc thật: customer success, bán lẻ, sales,
và các mảng khác. Mỗi mẫu là một Base chạy được, copy về tenant của bạn trong hai cú
bấm. Mẫu nào cũng có bản tiếng Anh và tiếng Việt.

## Cách dùng một mẫu

1. Mở link copy theo ngôn ngữ của bạn trong bảng bên dưới.
2. Trong Base, bấm **Thêm (···) → Tạo bản sao** (hoặc **Lưu thành mẫu**).
3. Bản sao nằm trong workspace của bạn. Đổi tên, xoá dữ liệu mẫu, trỏ các automation
   về group của bạn, rồi bắt đầu dùng.

Không cần cài gì. Thư mục của mỗi mẫu có ảnh chụp, từ điển trường, và ghi chú thiết lập
để bạn biết mình đang copy cái gì trước khi bấm.

## Danh sách mẫu

| Mẫu | Chạy việc gì | Copy | Chi tiết |
|---|---|---|---|
| **Customer Success Hub** | Health theo mức độ dùng, tái ký, doanh thu churn / mở rộng, scorecard thương mại, automation sẵn chạy | [🇬🇧 EN](#) · [🇻🇳 VI](#) | [Mở](templates/customer-success-hub) |
| **Customer Onboarding Tracker** _(nháp)_ | Từ kickoff tới go-live: milestone theo playbook, task, vướng mắc, thời gian ra giá trị, bàn giao cho CS | [🇬🇧 EN](#) · [🇻🇳 VI](#) | [Mở](templates/customer-onboarding-tracker) |
| _mẫu tiếp theo_ | ... | ... | ... |

## Thế nào thì được tính là một mẫu ở đây

- Một Base độc lập: có bảng, view, dashboard, automation riêng.
- Chỉ dữ liệu mẫu. Không có dữ liệu khách hàng, tenant, hay doanh thu thật.
- Hai bản đã publish, EN và VI, mỗi bản bật quyền cho phép copy.
- Một thư mục trong `templates/` với đủ hai README và ít nhất một ảnh chụp.

## Thêm một mẫu mới

1. Copy `templates/_TEMPLATE/` sang `templates/<slug>/`.
2. Điền `README.md` và `README.vi.md`. Thêm `cover.png` và các ảnh chụp.
3. Dựng Base, nạp dữ liệu mẫu, rồi publish một bản EN và một bản VI. Trên mỗi bản, bật
   **Cho phép sao chép** trong phần chia sẻ rồi lấy link.
4. Dán cả hai link vào README của thư mục, và thêm một dòng vào bảng trong `README.md`
   và `README.vi.md`.

## Giấy phép

Mẫu: được tự do copy và chỉnh cho việc của bạn. Phần chữ và tài liệu trong repo này:
CC BY 4.0.

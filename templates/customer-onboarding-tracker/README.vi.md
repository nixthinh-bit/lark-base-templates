# Customer Onboarding Tracker

> Trung tâm điều phối onboarding trên Lark Base: mỗi khách mới từ kickoff tới go-live,
> có kế hoạch milestone, người phụ trách task, vướng mắc, thời gian ra giá trị, và bàn
> giao gọn sang Customer Success Hub.

**Trạng thái:** bản nháp · **Ngôn ngữ:** EN, VI
**Hợp với:** đội triển khai, onboarding hoặc CS đưa khách B2B mới vào vận hành theo một
playbook cố định (SaaS, triển khai Lark/Feishu, mọi dự án setup kéo dài nhiều tuần).

## Copy Base này

| Ngôn ngữ | Link |
|---|---|
| 🇬🇧 English | <dán link chia sẻ Lark đã bật "Cho phép sao chép"> |
| 🇻🇳 Tiếng Việt | <dán link chia sẻ Lark đã bật "Cho phép sao chép"> |

Mở link, rồi bấm **Thêm (···) → Tạo bản sao**. Base sẽ nằm trong workspace của bạn.

## Bên trong có gì

- **Bảng:** dự án onboarding (mỗi khách một dòng), milestone playbook (kế hoạch dùng
  lại), milestone dự án (kế hoạch áp cho từng khách), task, vướng mắc và rủi ro, các bên
  liên quan, và buổi đào tạo.
- **View chính:** bảng onboarding theo giai đoạn, milestone trễ, task của tôi, vướng mắc
  đang mở theo mức độ, các go-live trong tháng.
- **Dashboard:** dự án theo giai đoạn và trạng thái, số ngày trung bình tới go-live, tỷ lệ
  milestone đúng hạn, vướng mắc đang mở theo người phụ trách.
- **Automation:** checklist kickoff khi tạo dự án, cảnh báo milestone quá hạn, cảnh báo
  vướng mắc nghiêm trọng, và tin bàn giao go-live cho đội CS. Mỗi cái cần set group đích
  sau khi copy.

## Cách vận hành

1. Tạo một dòng dự án. Chọn playbook (ví dụ *Chuẩn 6 tuần*).
2. Automation kickoff chép các milestone của playbook đó sang **Milestone dự án** và tính
   hạn của từng cái bằng ngày kickoff cộng số ngày lệch của milestone.
3. Người phụ trách làm các task dưới mỗi milestone. Cái gì kẹt thì ghi vào **Vướng mắc**.
4. Công thức **Health** của dự án chuyển đỏ khi có milestone quá hạn hoặc có vướng mắc
   nghiêm trọng đang mở.
5. Đổi **Giai đoạn** sang *Go-live* sẽ ghi ngày go-live, tính số ngày tới go-live, và gửi
   thẻ bàn giao vào group CS kèm account, các bên liên quan và việc còn mở.

## Sau khi copy

1. Xoá dữ liệu mẫu ở tất cả các bảng trừ **Milestone playbook**. Sửa playbook cho khớp
   giai đoạn và số ngày lệch của bạn.
2. Mở từng automation, set group đích hoặc người nhận.
3. Kiểm tra công thức **Go-live mục tiêu**: đang tính theo ngày lịch. Đổi sang ngày làm
   việc nếu playbook của bạn đếm như vậy.
4. Nếu bạn dùng cả Customer Success Hub, dán link account của Hub vào tin của automation
   bàn giao, hoặc nối hai Base bằng một mã account chung.

## Từ điển trường

Xem [fields.md](fields.md).

## Ảnh chụp

![cover](cover.png)

## Lịch sử thay đổi

- 2026-12-16 — bản nháp đầu tiên trong repo này (chưa dựng Base).

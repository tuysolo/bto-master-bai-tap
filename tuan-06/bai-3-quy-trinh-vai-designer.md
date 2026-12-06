# Vai Designer của LessonInk: quy trình một trang

Nhóm ActionTeam BTO · Bài 3 tuần 6 · Người viết: Designer · bản 05/12/2026, chờ nhóm duyệt · Skill nhóm tự viết: [bai-3-action-design-skill](bai-3-action-design-skill/SKILL.md)

## 1. Việc của vai

Làm cho người mới mở LessonInk biết ngay phải bấm vào đâu để biến một tài liệu thành video vẽ tay. Mỗi tuần Designer giao hai thứ:

- **Mockup (bản mẫu bấm thử được) cho việc của tuần sau.** Mỗi màn đủ bốn tình huống: đang tải, chưa có gì, bị lỗi, có dữ liệu. Xem được trên điện thoại.
- **Danh sách chỗ bản code khác mockup**, xếp theo mức gấp.

## 2. Framework: Design Sprint, làm theo 5 bước

Cách làm của Jake Knapp (Google Ventures): thử ý tưởng trên bản mẫu với người dùng thật trước khi viết code. Bản gốc làm 5 ngày liền; nhóm giữ đúng 5 bước và thứ tự, bỏ phần "mỗi bước một ngày". **Lý do chọn:** nhóm 4 người không ngồi cùng nhau 5 ngày được, nhưng sửa trên bản mẫu mất vài phút còn sửa trên code mất vài ngày.

| Bước | Câu hỏi | Nhóm làm gì | Kết quả |
|---|---|---|---|
| 1. Hiểu | Người dùng cần làm gì ở màn này? | Đọc ticket và spec, chỉ ra việc nằm ở đâu trên sơ đồ luồng | Một câu: màn nào, để làm gì |
| 2. Phác | Có những cách bố trí nào? | Phác 2 tới 3 cách bằng khung chữ, kể cả tình huống lỗi | Một trang phác thảo |
| 3. Chốt | Chọn cách nào? | Người quyết xem và chọn một | Cách bố trí đã chọn |
| 4. Dựng mẫu | Trông và bấm ra sao? | Dựng màn vào mockup, đủ bốn tình huống | Mockup bấm thử được |
| 5. Thử | Người dùng thật có làm được không? | 5 người đúng nhóm khách bấm thử, ghi làm được hay không | Ticket ghi ĐẠT hoặc CẦN SỬA |

Hai vai giữ từ bản gốc: **Người quyết là vai Product**, **Người điều phối là vai Designer**.

## 3. Flow khi bắt đầu một việc

```mermaid
flowchart LR
  T["Ticket: màn mới<br/>hoặc màn cần sửa"] --> M["1. Hiểu"] --> S["2. Phác<br/>2-3 cách"] --> D["3. Chốt<br/>Product chọn"] --> P["4. Dựng mẫu"] --> X["5. Thử"]
  X -->|"ĐẠT"| B["Builder viết code"]
  X -.->|"CẦN SỬA"| S
  B --> R["Designer so bản code<br/>với mockup"]
  R -.->|"còn chỗ khác"| B
  R -->|"khớp"| K["Xong"]
```

Nhóm đã đi một vòng cho 5 màn đầu (ticket ACT-30). Còn thiếu: bước 5 mới có Designer tự bấm, chưa có 5 người ngoài nhóm.

## 4. Skill, công cụ và lý do chọn

| Bước | Công cụ | Làm gì cho LessonInk | Vì sao chọn |
|---|---|---|---|
| 1 | `master-user-flow` | Giữ sơ đồ luồng của 5 màn | Skill của lớp, cả nhóm đã có; ra một file mở bằng trình duyệt |
| 2, 4, 5 | `action-design-skill` (nhóm tự viết) | Phác 2 tới 3 cách bố trí, dựng đúng kiểu đã chọn, chấm một màn và ra danh sách chỗ cần sửa | Viết lại từ ý tưởng của frontend-design (Anthropic) và Impeccable; hai bản gốc dành cho mọi sản phẩm, nhóm chỉ giữ phần dùng được và thêm kiểu riêng của LessonInk, không cài bản gốc |
| 4 | `master-clickable-mockup`, một file HTML không framework | Mockup 44 tình huống; gửi link là mở đúng tình huống | Không cần cài gì, Builder và người bấm thử mở được ngay |
| Mọi bước | Linear, repo GitHub riêng của nhóm | Ticket duyệt từng màn; spec, luồng, mockup để một chỗ | Nhóm đang dùng sẵn, không thêm công cụ mới |

## 5. Điểm bàn giao với các vai khác

| Từ → tới | Giao cái gì | Xong khi |
|---|---|---|
| Product → Designer | Ticket ghi màn cần làm và đoạn spec liên quan | Designer nói lại được màn nào, người dùng tới để làm gì |
| Designer → Product | 2 tới 3 cách bố trí kèm cách Designer khuyên | Product chọn một cách, ghi trên ticket |
| Designer → Builder | Mockup đã ghi ĐẠT, link từng tình huống, bảng màn và tình huống | Builder mở được mọi tình huống. **Màn chưa ĐẠT thì Builder chưa viết code** (đã áp dụng ở ACT-30) |
| Builder → Designer | Báo một màn đã viết code xong | Designer trả danh sách chỗ khác mockup xếp theo mức gấp; hết mục gấp thì đóng ticket |
| Designer ↔ Growth | Growth lấy ảnh màn từ mockup để làm nội dung; Growth tìm người đúng nhóm khách cho bước Thử | Có ghi nhận của 5 người bấm thử trên ticket |

Dòng in đậm là điểm nhóm đã làm theo. Các dòng còn lại là đề xuất của Designer, chờ nhóm chốt ở buổi pitch.

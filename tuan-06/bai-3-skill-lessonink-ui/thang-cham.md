# Thang chấm

Mở file này ở bước 4 của việc rà. Ba phần chấm, rồi mức ưu tiên.

## 1. Tải nhận thức (8 mục, đếm số mục trượt)

Người dùng LessonInk là giáo viên, người bán khoá học, người viết hướng dẫn. Họ không rành kỹ thuật.

1. **Một trọng tâm:** làm được việc chính mà không bị thứ khác giành chú ý.
2. **Chia cụm:** thông tin chia thành nhóm, mỗi nhóm không quá 4 mục.
3. **Gom nhóm:** thứ liên quan nằm gần nhau.
4. **Thứ bậc nhìn:** nhìn là biết cái gì quan trọng nhất.
5. **Mỗi lúc một việc:** quyết xong việc này mới tới việc kế.
6. **Ít lựa chọn:** ở mỗi điểm quyết định không quá 4 lựa chọn hiện ra.
7. **Không bắt nhớ:** không phải nhớ thông tin từ màn trước để làm màn này.
8. **Mở dần:** phần phức tạp chỉ hiện khi cần.

Trượt 0 tới 1 mục: tải thấp. 2 tới 3: nên sửa sớm. Từ 4: phải sửa ngay.

## 2. Dễ dùng (10 mục, mỗi mục 0 tới 4, tổng 40)

Mục nào không áp cho màn đang rà thì ghi `không áp dụng` kèm lý do một dòng, và tính lại tổng tối đa.

| # | Mục | Hỏi gì trên LessonInk |
|---|---|---|
| 1 | Thấy được trạng thái hệ thống | Đang đọc tài liệu, đang viết lời, đang dựng tới bước mấy, đã trừ credit chưa: người dùng có biết không |
| 2 | Nói tiếng của người dùng | Chữ trên màn có phải lời người thường dùng không; từ giữ nguyên theo spec: watermark, credit, OTP |
| 3 | Quyền thoát và làm lại | Quay lại sửa lời, huỷ mua, đóng khung nổi, bỏ một câu đã thêm |
| 4 | Nhất quán | Cùng một việc thì cùng một tên, cùng một kiểu nút ở mọi màn |
| 5 | Ngăn lỗi | Hỏi trước khi trừ credit, khoá nút dựng khi chưa đọc hết câu, chặn bấm hai lần |
| 6 | Nhận ra thay vì nhớ | Đoạn nguồn hiện cạnh câu; số credit luôn thấy |
| 7 | Linh hoạt cho người quen | Dán nội dung thay vì tải file; dựng lại không phải đọc lại từ đầu |
| 8 | Gọn | Không có thứ trang trí không giúp gì cho việc đang làm |
| 9 | Giúp gỡ lỗi | Báo lỗi nói rõ sai gì và làm gì tiếp; không trừ credit khi lỗi |
| 10 | Trợ giúp | Gợi ý đúng lúc: tài liệu mẫu, giải thích hai chế độ nội dung |

Thang điểm: 0 không có, người dùng phải đoán · 1 hiếm · 2 có một phần, còn lỗ lớn · 3 tốt, còn sót nhỏ · 4 đầy đủ.

## 3. Kỹ thuật giao diện (4 mảng, mỗi mảng 0 tới 4, tổng 16)

| Mảng | Kiểm gì |
|---|---|
| Dễ tiếp cận | Chữ thường tương phản từ 4,5:1, chữ lớn từ 3:1; dùng được bằng bàn phím, ô đang chọn có viền rõ; nút chỉ có biểu tượng thì có nhãn; ô nhập có nhãn; tôn trọng thiết lập giảm chuyển động |
| Co giãn | Không cuộn ngang cả trang ở 390 px (cuộn do khung chung gây ra thì không trừ điểm màn); vùng bấm trên điện thoại từ 44 px; chữ phóng to không vỡ bố cục; tiêu đề tiếng Việt dài không tràn |
| Đúng hệ thị giác | Màu, chữ, bo góc lấy từ biến chung, không gõ cứng từng chỗ; không có chữ monospace; một phông có đủ dấu tiếng Việt |
| Đúng mockup và spec | Chữ, số, đơn vị, thứ tự bước, trạng thái khớp mockup đã duyệt và spec; không có thứ nằm trong danh sách Không làm |

Thang điểm: 0 hỏng nặng · 1 nhiều lỗi lớn · 2 dùng được, còn gồ ghề · 3 tốt, lỗi nhỏ · 4 gọn gàng, có chủ ý.

## Mức ưu tiên của từng vấn đề

- **P0 Chặn:** người dùng không làm xong việc, hoặc mất tiền sai (trừ credit khi lỗi). Sửa ngay.
- **P1 Lớn:** khó dùng rõ rệt, sai với spec, hoặc không dùng được bằng bàn phím. Sửa trước khi phát hành.
- **P2 Nhỏ:** gây khó chịu, có cách vòng. Sửa ở lượt sau.
- **P3 Đánh bóng:** sửa thì đẹp hơn, không ảnh hưởng thật. Sửa khi còn thời gian.

Phân vân giữa hai mức thì hỏi: người dùng có phải nhắn hỏi hỗ trợ vì chuyện này không. Có thì ít nhất là P1, kể cả khi có cách vòng.

### Ca hay gặp, xếp cùng một mức ở mọi màn

| Ca | Mức |
|---|---|
| Trừ credit hoặc nhận tiền mà người dùng không được thứ đã trả | P0 |
| Xoá hay bỏ thứ không lấy lại được (video, đơn đang chờ tiền) mà không hỏi lại, không hoàn tác | P1 |
| Xoá thứ gõ lại được trong vài giây (một câu lời) mà không hoàn tác | P2 |
| Lời trên màn hứa điều trái spec, hoặc con số, đơn vị trái spec | P1 |
| Chữ khác spec nhưng không đổi nghĩa | P2 |
| Màn không đổi sau việc người dùng vừa làm xong (đăng ký, mua credit, dựng) | P1 |
| Thiếu trạng thái cho một ca spec có nêu | P1 |
| Thiếu trạng thái cho một ca spec chưa nói | P1 nếu dính tới tiền, credit hoặc mất việc đang làm; còn lại P2 |
| Đã bấm Tab thật mà không tới được nút chính hay ô nhập | P1 |
| Chỉ đọc code hoặc đo thấy thiếu quản lý tiêu điểm, chưa bấm Tab thật | P2, ghi "nâng P1 nếu bấm thật không tới được" |
| Cuộn ngang cả trang ở 390 px (đã đo) | P2 |
| Vùng bấm dưới 44 px, email hay tên dài tràn khung | P2 |
| Lỗi của khung chung | cao nhất P2, ghi nhãn "khung chung" |
| Chỉ lộ ra với dữ liệu chèn | cao nhất P2 |
| Chỉ do mockup không có máy chủ | P3 |

Một vấn đề khớp hai dòng thì lấy dòng có mức trần (khung chung, dữ liệu chèn, mockup không có máy chủ).

## Mẫu bảng điểm trong báo cáo

| Phần | Điểm | Phát hiện chính |
|---|---|---|
| Tải nhận thức | trượt ?/8 | |
| Dễ dùng | ?/40 | |
| Kỹ thuật giao diện | ?/16 | |
| Khớp spec và mockup | ? khớp · ? khác · ? chưa có | |

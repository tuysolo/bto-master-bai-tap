# Quy trình làm việc của vai Product – ActionTeam BTO

Người viết: Product
Ngày: 05/12/2026
Trạng thái: bản 1, chờ nhóm duyệt
Cách đọc: TODO là chỗ nhóm cần chốt. "Gợi ý của agent" là đề xuất, chưa phải quyết định.

## 1. Tóm tắt

- Product giữ 3 việc: chọn làm gì và không làm gì, viết phiếu việc đủ rõ để người nhận làm được ngay, kiểm việc xong đã đúng chưa.
- Nhịp 1 tuần: họp thứ Ba, phiếu lên Linear trong 24 giờ sau họp, soát việc mỗi ngày, kiểm và chốt vào thứ Bảy.
- Mọi việc mới đi theo 1 trong 5 đường: ý tưởng, lỗi, quyết định cần nhóm, PR chờ soát, câu hỏi.
- Có 6 mẫu dùng sẵn: phiếu việc 5 phần, biên bản họp, chấm điểm ưu tiên, phiếu chờ quyết, danh sách soát PR, định nghĩa hoàn thành.
- Căn cứ: bài giảng buổi 5 (4 vai trò, chu kỳ 1 tuần trên Linear), buổi 6 bài 1 (việc của người làm Product), buổi 6 bài 3 (không đồng ý nhưng vẫn cam kết), và cách nhóm đang làm từ 24/11.

## 2. Vai Product làm gì, không làm gì

Ví dụ đời thường: Product giống chủ nhà khi xây nhà. Chủ nhà không tự xây, nhưng quyết định xây phòng nào trước, duyệt bản vẽ và nghiệm thu từng phần.

| Product làm | Product không làm |
|---|---|
| Chọn tính năng làm trong chu kỳ, ghi rõ việc không làm | Tự sửa code của Builder |
| Giữ bản đặc tả (spec) mới nhất | Quyết thay vai khác trong mảng của họ: công nghệ của Builder, giao diện của Designer, kênh bán của Growth |
| Ghi biên bản họp, đổi thành phiếu việc | Giao việc bằng lời, không có phiếu |
| Soát PR theo góc nhìn người dùng | Gộp PR khi chưa bấm thử |
| Mở phiếu chờ quyết có hạn giờ, rồi chốt | Để một quyết định treo quá 48 giờ |

Lý do: buổi 6 bài 1 nêu việc của người làm Product là chọn tính năng làm và không làm, chia chu kỳ, viết spec cho kỹ sư. Tách rõ thì không ai làm chồng lên ai.

## 3. Nhịp một tuần

Chu kỳ chạy từ thứ Hai đến Chủ nhật.

| Ngày | Product làm | Đầu ra |
|---|---|---|
| Thứ Hai | Mở chu kỳ mới trên Linear, xếp phiếu theo điểm ưu tiên, gửi nhóm nội dung họp | Danh sách việc dự kiến |
| Thứ Ba 21:30 | Chủ trì họp 30–45 phút, ghi âm buổi họp ra chữ | Bản ghi họp |
| Trong 24 giờ sau họp | Viết biên bản 1 trang, viết phiếu nháp, duyệt rồi đưa lên Linear, gán người và hạn | Phiếu trên Linear |
| Thứ Tư – thứ Sáu | Mỗi sáng xem việc mới, soát PR trong ngày, trả lời câu hỏi trên phiếu | PR đã soát |
| Thứ Bảy | Kiểm theo định nghĩa hoàn thành, bấm thử bản chạy thật, ghi việc dời sang tuần sau | Báo cáo tuần |
| Chủ nhật | Học lớp 20:00, mang câu hỏi của nhóm lên lớp | Câu hỏi cho lớp |

Lý do: buổi 5 chia việc theo chu kỳ 1 tuần trên Linear. Nhóm họp cố định tối thứ Ba từ 24/11. Phiếu lên trong 24 giờ thì Builder có việc làm ngay hôm sau.

## 4. Có việc mới thì đi đường nào

| Việc đến | Đi đường nào | Product làm gì | Hạn |
|---|---|---|---|
| Ý tưởng tính năng | Đưa vào kho chờ (Backlog), nhãn "Chờ quyết" | Chấm điểm ưu tiên (mục 5.3), đưa vào họp | Buổi họp gần nhất |
| Lỗi | Phiếu lỗi | Ghi các bước làm lại lỗi, kết quả mong đợi, kết quả thực tế, ảnh chụp; xếp mức nặng | Lỗi làm người dùng không dùng được: trong ngày |
| Quyết định cần cả nhóm (nhà cung cấp, giá, phạm vi) | Phiếu chờ quyết (mục 5.4) | Ghi 2–3 phương án, đề xuất của Product, hạn bình chọn | 24–48 giờ |
| PR chờ soát | Danh sách soát PR (mục 5.5) | Soát theo thứ tự số PR | Trong ngày |
| Câu hỏi của thành viên | Bình luận ngay trên phiếu | Trả lời; nếu đổi phạm vi thì sửa phiếu | Trong ngày |

Lý do: mỗi loại việc có một đường riêng thì không ai phải đoán, và không việc nào bị rơi.

## 5. Sáu mẫu dùng sẵn

### 5.1 Phiếu việc 5 phần

```
Tiêu đề: [Vai]: [động từ] + [kết quả]
1. Vấn đề:
2. Kết quả mong muốn:
3. Định nghĩa hoàn thành: ... Cách kiểm: ... Đạt khi ...
4. Việc không làm:
5. Cách kiểm:
Hạn: dd/mm · Nhãn vai: Builder / Designer / Growth / Product · Người phụ trách:
```

Ví dụ tiêu đề đúng mẫu, lấy từ phiếu thật của nhóm: "Builder: màn Duyệt lời (lời bên trái, đoạn nguồn bên phải, bắt buộc xác nhận từng câu)".

Lý do: người nhận đọc một lần là làm được. Phần "việc không làm" chặn làm thừa.

### 5.2 Biên bản họp 1 trang

```
Họp ngày dd/mm · Có mặt: ... · Vắng: ...
1. Đã chốt: mỗi dòng một quyết định, kèm lý do
2. Việc mới: ai – làm gì – hạn – mã phiếu
3. Còn mở: câu hỏi chưa chốt, ai trả lời, hạn
4. Rủi ro:
5. Họp sau: ngày, nội dung chính
```

Lý do: biên bản là nguồn để viết phiếu. Tách "đã chốt" và "còn mở" để không ai hiểu nhầm một ý còn bàn là đã chốt.

### 5.3 Chấm điểm ưu tiên (khung RICE)

RICE là khung chấm điểm của công ty phần mềm Intercom. Công thức: Điểm = Số người được lợi × Mức tác động × Độ chắc chắn ÷ Công sức.

| Ô | Cách chấm |
|---|---|
| Số người được lợi | Số người dùng chạm vào tính năng trong 1 tháng |
| Mức tác động | 3 rất lớn, 2 lớn, 1 vừa, 0,5 nhỏ |
| Độ chắc chắn | 100% có số thật, 80% có lời khách, 50% là đoán |
| Công sức | Số ngày làm của cả nhóm |

Ví dụ (số giả định):

| Tính năng | Người | Tác động | Chắc chắn | Ngày | Điểm |
|---|---|---|---|---|---|
| Mua lượt bằng QR, tự cộng lượt | 50 | 3 | 80% | 3 | 40 |
| Nhân bản giọng giáo viên | 10 | 2 | 50% | 8 | 1,25 |

Kết luận ví dụ: làm mua lượt bằng QR trước.

Lý do: so sánh bằng con số thay vì theo cảm giác hay theo người nói to hơn.

### 5.4 Phiếu chờ quyết

```
[Chờ quyết] Câu hỏi:
Phương án A: lợi, hại, giá
Phương án B: lợi, hại, giá
Đề xuất của Product: ... vì ...
Ai bầu: ... · Hạn: hh:mm dd/mm
Kết quả: ... · Ngày chốt: ...
```

Luật chốt: hết hạn thì chốt theo đa số. Hòa thì Product chốt. Người không đồng ý vẫn làm theo, đây là luật "không đồng ý nhưng vẫn cam kết" (disagree and commit) nhắc ở buổi 6. Ý phản đối được ghi vào phiếu để xem lại sau 2 tuần.

Lý do: nhóm đã dùng cách bình chọn có hạn giờ (chọn nhà cung cấp mô hình viết lời, hạn 20:00 ngày 04/12). Mẫu này giữ cách đó thành luật.

### 5.5 Danh sách soát PR cho Product

PR (pull request) là một gói thay đổi code mà Builder gửi lên để người khác xem trước khi gộp vào sản phẩm. Product không cần đọc code, chỉ soát theo góc nhìn người dùng.

1. PR ghi đúng mã phiếu chưa? Có làm đúng "kết quả mong muốn" và không làm "việc không làm" không?
2. Bấm thử bản xem trước: luồng chính chạy hết từ đầu đến cuối không?
3. Mỗi màn có đủ 4 trạng thái: đang tải, trống, lỗi, có dữ liệu không?
4. Chữ tiếng Việt đúng dấu không, kể cả trên video 480p?
5. Có mật khẩu hay khóa bí mật (API key) lộ trong code, ảnh chụp không?
6. Ghi kết quả vào PR: "Đạt", hoặc liệt kê chỗ cần sửa. Gộp theo thứ tự số PR.

Lý do: người viết code không tự soát bài của mình. Product soát góc người dùng; nếu có thêm một người kỹ thuật thì người đó soát code.

### 5.6 Định nghĩa hoàn thành cho một tính năng

- Đạt cả 5 phần của phiếu, có một người khác bấm thử.
- Chạy trên bản thật, không chỉ trên máy người làm.
- Có ghi vào nhật ký thay đổi.
- Nếu tính năng tốn tiền máy (giọng đọc, mô hình viết lời): đã ghi giá vốn mỗi lần chạy.

Lý do: "xong" phải giống nhau trong đầu cả 4 người, nếu không sẽ cãi nhau vào cuối tuần.

## 6. Bộ skill cho từng bước

| Bước | Skill hoặc công cụ | Dùng để |
|---|---|---|
| Ghi họp | Công cụ ghi âm ra chữ của Product | Có bản chữ của buổi họp |
| Biên bản và phiếu nháp | bien-ban-hop-tuan-master | Từ bản ghi ra biên bản và phiếu nháp 5 phần |
| Đầu ngày | lam-gi-tiep | Kéo phiếu mới giao, bình luận gọi tên, PR chờ soát |
| Viết spec | viet-dac-ta-master | Spec theo khung 5 phần |
| Vẽ luồng người dùng | ve-luong-nguoi-dung-master | Sơ đồ luồng theo vai |
| Mẫu bấm được | dung-mau-bam-duoc-master | Mockup đủ trạng thái |
| Việc lớn nhiều bước | bto-sdlc | Ý định, kế hoạch, làm, kiểm, phát hành |
| Học đối thủ | bto-teardown, boc-bang-gia-doi-thu-master | Phân rã sản phẩm, bóc bảng giá |
| Trình bày | trinh-bay-bai-tap-a4 | Bản .md cho nhóm và bản PDF A4 |

Lý do: bước nào cũng có công cụ sẵn thì tuần nào cũng làm được đều tay, kể cả khi bận.

## 7. Năm luật để cả nhóm thống nhất

1. Không có phiếu thì không làm. Lý do: việc giao bằng lời dễ quên và không kiểm được.
2. Phiếu lên Linear trong 24 giờ sau họp. Lý do: Builder có việc ngay hôm sau.
3. Một quyết định treo tối đa 48 giờ, hết hạn thì chốt theo mục 5.4. Lý do: tránh chờ nhau.
4. Người viết không tự soát, PR gộp theo thứ tự số. Lý do: tránh gộp chồng làm hỏng nhau.
5. Muốn đổi phạm vi giữa chu kỳ thì mở phiếu chờ quyết, không sửa thẳng phiếu đang làm. Lý do: ai cũng biết vì sao phạm vi đổi.

## 8. Nhóm cần chốt

- TODO Nhóm có đồng ý 5 luật ở mục 7 không.
- TODO Hạn treo quyết định là 48 giờ hay 24 giờ.
- TODO Builder có muốn thêm một người soát code cho PR không.

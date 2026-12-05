# Phác và dựng một màn

Mở file này khi việc là **phác** (đưa vài cách bố trí để chọn) hoặc **dựng** (vẽ hay sửa màn trong mockup). Việc phác đi bước 1 tới 3 rồi dừng. Việc dựng đi đủ 6 bước.

File kế hoạch là `docs/ke-hoach-thiet-ke/<mã màn>.md`, mã màn lấy đúng như trong `mockup/STATES.md` (ví dụ `library.md`). File đã có thì không ghi đè: thêm một mục mới ở cuối, tiêu đề là ngày và việc đang làm. Mục gần nhất đã có hướng được người quyết chọn, và việc dựng là dựng hướng đó, thì đọc nó và vào thẳng bước 4.

**Sửa nhỏ** (thêm hoặc sửa một trạng thái, không đổi bố cục cả màn): kế hoạch chỉ ghi phần thay đổi, gồm một khung ký tự của trạng thái đó, chữ trên màn, và màu hay cỡ chữ nếu có thêm mới. Một hướng là đủ. Khung lỗi chỉ cần khi có đụng trạng thái lỗi.

### 1. Chốt đề bài

- Làm: ghi bốn ý ở đầu mục kế hoạch và nhắc lại trong chat: màn nào và trạng thái nào; người dùng tới đây để làm gì; phần nào đã cố định; phần nào còn trống. Màn đã có trong mockup thì việc là vẽ thay bản đang có, không vẽ thêm bên cạnh.
- Yêu cầu chỉ nói chung chung ("nhìn chưa ổn"): mở màn hiện tại xem (có trình duyệt thì nhìn bằng mắt), ghi 2 tới 3 chỗ yếu cụ thể kèm nhãn "tự nhận định". Các hướng phác phải trả lời đúng những chỗ yếu này.
- Yêu cầu nhắc một thứ mà trên màn có hơn một ứng viên ("nút bị trùng"): đây là câu hỏi cho Designer. Không ai trả lời thì chọn cách hiểu đổi ít nhất và ghi "giả định".
- Thứ có trong code của màn mà `STATES.md` không ghi: coi là đã cố định, không bỏ, và ghi vào câu hỏi cho Designer.
- Câu hỏi không ai trả lời: chép cả câu hỏi lẫn giả định vào mục "Câu hỏi cho Designer" của kế hoạch.
- Xong khi: bốn ý đã nằm trong file. Đây không phải điểm dừng: làm tiếp bước 2, Designer sửa thì sửa theo.

### 2. Lượt 1: kế hoạch thiết kế

- Làm: viết gọn năm mục.
  - Màu: các màu chính của màn (thường 4 tới 6), có tên và mã, lấy từ biến trong `:root`. Màu trạng thái (lỗi, cảnh báo), màu viền ô đang chọn và màu của hình minh hoạ có sẵn trong mockup thì dùng lại, không tính vào số này. Thêm màu mockup chưa có thì ghi lý do.
  - Chữ: dùng đúng phông mockup đang khai. Ghi các cỡ chữ màn này dùng và mỗi cỡ cho việc gì; cỡ lấy từ CSS của mockup, kể cả phần CSS chung.
  - Bố cục: mỗi hướng một câu mô tả kèm khung vẽ bằng ký tự ở cỡ máy tính, thêm một câu tả cỡ điện thoại, ghi rõ căn trái hay giữa. Màu và chữ dùng chung cho mọi hướng. Việc phác thì đưa 2 tới 3 hướng khác nhau thật: khác về thứ tự nhìn hoặc cách chia vùng, không chỉ khác màu. Việc dựng thì một hướng.
  - Trạng thái: liệt kê đủ đang tải, trống, lỗi, có dữ liệu, cùng trạng thái riêng của màn; mỗi dòng ghi đã có trong mockup hay phải vẽ. Trạng thái lỗi có một khung ký tự dùng chung cho các hướng. Trạng thái thấy cần mà spec và `STATES.md` chưa có thì đề xuất, ghi "gợi ý của agent", không tự dựng.
  - Chữ trên màn: viết chữ thật ngay trong khung, theo luật chữ ở bước 4.
- Xong khi: mỗi hướng có một khung ký tự, phần của mỗi hướng gọn trong khoảng 25 dòng, kế hoạch đã lưu vào file.

### 3. Soát kế hoạch

- Làm: soát ba lượt, ghi kết quả vào cuối mục kế hoạch.
  - **Với spec và kiểu đã chốt:** có lệch màu, phông, kiểu nút không; có thứ nào nằm trong danh sách Không làm không; có hướng nào đòi sản phẩm làm thêm hay làm khác đi không (thêm nút chưa có trong spec, đổi thứ tự sắp). Hướng như vậy: còn ít nhất hai hướng khác không dính thì giữ lại kèm cờ "cần Designer quyết về cách hoạt động"; không thì bỏ và thay hướng khác.
  - **Với chính sản phẩm:** từng phần có phải thứ sẽ ra y hệt cho bất kỳ sản phẩm nào không. Phần nào dính thì đổi cho gắn với việc làm video vẽ tay, hoặc ghi một câu vì sao giữ.
  - **Năm dấu hiệu giao diện máy sinh:**
    1. Nội dung bị cắt thành lưới thẻ giống hệt nhau, mỗi thẻ một bóng mờ. Danh sách hàng có kẻ ngăn trong một khối thì không tính.
    2. Nhãn chữ in hoa nhỏ đặt trên mỗi tiêu đề.
    3. Chữ monospace cho nhãn hay số liệu.
    4. Một con số to kèm nhãn nhỏ và vài số phụ làm phần mở đầu.
    5. Trang trí lặp theo thói quen: đánh số 01, 02, 03 cho thứ không phải trình tự; mũi tên gắn sau chữ trên nút; nhấn một từ trong tiêu đề bằng màu khác.
  Phần nào dính thì sửa thẳng trong kế hoạch và ghi một dòng: đã đổi gì, vì sao.
- Việc phác: nêu hướng mình khuyên và lý do một câu, rồi **dừng ở đây**. Người quyết của nhóm chọn hướng; chỉ dựng khi có việc mới giao dựng hướng đã chọn.
- Xong khi: Designer xem kế hoạch đã soát và nói làm tiếp. **Chưa có câu này thì chưa viết code.**

### 4. Lượt 2: dựng

- Làm: dựng vào `mockup/index.html` theo kế hoạch. Dùng lại biến màu và kiểu nút đã có. Mỗi trạng thái mới có mã `<màn>--<trạng-thái>` và một nút trong bảng Mockup states. Dùng dữ liệu mẫu của mockup, không dùng tên hay email người thật; cần ca mà dữ liệu mẫu chưa có (tên rất dài, video sắp hết hạn) thì thêm dữ liệu mẫu mới.
- Chữ trên màn: nút ghi đúng việc sẽ xảy ra; cùng một việc giữ một tên suốt luồng; báo lỗi nói rõ sai gì và làm gì tiếp, không xin lỗi chung chung; màn trống là lời mời làm việc.
- Xong khi: mọi trạng thái trong kế hoạch mở được bằng bảng Mockup states.

### 5. Tự phê bình bằng mắt

- Làm: mở bằng `mockup/index.html#state=<mã>` từng trạng thái mới hoặc vừa sửa, và mọi trạng thái khác của màn dùng chung đoạn code vừa đổi. Chụp ở 390 px và 1440 px, lưu ở `docs/ke-hoach-thiet-ke/anh-<mã màn>/`, xem lại.
- Cẩn thận ở 390 px: Chrome chạy không giao diện không thu cửa sổ xuống dưới 500 px, ảnh sẽ bị cắt và trông như tràn ngang. Chụp qua một khung nhúng rộng đúng 390 px (file tạm, xong thì xoá), hoặc đo bề rộng nội dung.
- Kiểm sàn chất lượng: không cuộn ngang ở 390 px, ô đang chọn bằng bàn phím có viền rõ, tôn trọng thiết lập giảm chuyển động, chữ đủ tương phản, tiêu đề tiếng Việt dài không tràn, console không có lỗi. Rồi bỏ đi một thứ trang trí không giúp gì cho việc người dùng đang làm.
- Xong khi: có ảnh chụp hai cỡ màn và không còn mục nào của sàn chất lượng bị trượt. Mục nào không kiểm được (ví dụ chỉ chụp được ảnh nên không xem được console) thì ghi "chưa kiểm" trong báo cáo, không ghi là đạt.

### 6. Ghi lại và báo

- Làm: cập nhật `mockup/STATES.md`: thêm trạng thái mới và sửa số trạng thái, ghi "gợi ý của agent" cho tên trạng thái không có trong spec. Chỉ sửa một trạng thái đã có thì sửa mô tả của ô đó nếu mô tả không còn đúng, số trạng thái giữ nguyên. Báo Designer: đã đổi gì, trạng thái nào mới, giả định nào đang dùng, mục nào chưa kiểm, chỗ nào ít chắc nhất.
- Xong khi: số trạng thái trong `mockup/STATES.md` khớp với bảng Mockup states.

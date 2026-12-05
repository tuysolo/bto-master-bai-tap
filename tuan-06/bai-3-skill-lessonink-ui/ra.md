# Rà một màn

Mở file này khi việc là **rà**: chấm một màn của mockup, hoặc so bản code với mockup. Việc rà chỉ đọc và báo cáo, **không sửa file giao diện, không sửa spec**.

So với cái gì: rà **bản code** thì chuẩn là mockup đã duyệt và spec. Rà **chính mockup** thì chuẩn là spec và `mockup/STATES.md`. Spec và mockup lệch nhau thì ghi "khác", nêu cả hai bên, để Designer chốt; không tự phân xử. Spec tự lệch với chính nó cũng vậy: ghi hai đoạn lệch nhau vào câu hỏi cho Designer.

### 1. Xác định màn và bản cần rà

- Làm: hỏi một lần nếu chưa rõ: rà màn nào, và rà mockup hay bản code. Màn phải có trong `mockup/STATES.md` (khớp theo số, tên hoặc mã đều được); không có thì báo lại, không tự thêm màn. Phạm vi một màn gồm các trạng thái của nó trong `STATES.md` và phần khung chung hiện trên màn đó; khung nổi mở từ màn mà có nhóm riêng trong `STATES.md` thì rà riêng, còn màn trông thế nào sau khi khung đó đóng lại thì thuộc màn đang rà. Thứ mở được từ màn mà không có mã trạng thái (tab phụ, ô sửa tại chỗ, biến thể đã đăng nhập) vẫn thuộc phạm vi: rà, tính vào điểm, và ghi ở dòng "Ngoài STATES". Phần dùng chung cho nhiều màn (thanh trên, thanh trái, dải bước, chân trang) là khung chung. Lỗi của khung chung thấy được trên màn này thì ghi vào danh sách kèm nhãn "khung chung", cao nhất là P2, và không tính vào điểm của màn. Không ai trả lời thì ghi "giả định" vào đầu báo cáo và làm tiếp.
- Xong khi: nói lại được trong một câu "rà màn X, bản mockup" hoặc "rà màn X, bản code".

### 2. Nhìn bản đã dựng trước khi chấm

- Làm: mở từng trạng thái bằng `mockup/index.html#state=<mã>`, ở bề rộng 390 px và 1440 px. Có trình duyệt thì chụp ảnh từng trạng thái, lưu ở `docs/ra-soat/anh-<ngày>-<mã màn>/`. Không có thì đọc code và ghi rõ trong báo cáo "chưa xem bằng mắt". Ảnh chụp phần đầu màn là đủ; màn dài thì chụp thêm cả trang cho trạng thái có dữ liệu. Ở 1440 px thu gọn bảng Mockup states trước khi chụp nếu làm được, không thì ghi rõ bảng đó đang chiếm chỗ.
- Cẩn thận ở 390 px: Chrome chạy không giao diện không thu cửa sổ xuống dưới 500 px, ảnh sẽ bị cắt và trông như tràn ngang. Kiểm bằng một khung nhúng rộng đúng 390 px (file khung để cùng thư mục ảnh), hoặc đo bề rộng nội dung, trước khi báo lỗi cuộn ngang.
- Chỉ chụp được ảnh, không bấm được: hành vi của nút thì đọc từ code, hoặc chèn vài dòng script tự bấm vào một bản sao tạm (luật bản sao tạm ở bước 5) rồi chụp kết quả. Script chỉ được bấm và đo, không đổi logic của mockup. Cách này cũng dùng để mở trạng thái con không có mã. Mỗi vấn đề ghi rõ một trong ba nhãn: "thấy bằng mắt", "chạy script trên bản sao tạm", "đọc từ code, chưa bấm thật", kèm dòng code.
- Thứ không kiểm được bằng ảnh (đi bằng bàn phím, phóng chữ, trình đọc màn hình) ghi vào danh sách chưa xem.
- Xong khi: có danh sách trạng thái đã xem được và chưa xem được.

### 3. So với spec và mockup

- Làm: lập bảng ba cột cho màn đó: **khớp**, **khác** (ghi khác ở đâu), **chưa có** (spec hoặc STATES có mà bản dựng thiếu). So cả chữ trên màn, con số, đơn vị.
- Một trạng thái có một chi tiết lệch thì xếp "khác" và ghi kèm phần đã khớp. Cùng một chi tiết lệch lặp ở nhiều trạng thái thì ghi một lần dưới bảng ("lệch chung: …") và không vì nó mà đẩy từng trạng thái sang cột khác. Thứ spec có mà `STATES.md` không có thì thêm một dòng "Ngoài STATES" ở cột chưa có. Thứ mockup có mà `STATES.md` không ghi thì thêm một dòng "Ngoài STATES" ở cột khác.
- Dữ liệu mẫu trái spec (ví dụ số video nhiều hơn mức spec cho phép) là "khác", xếp hạng như lỗi thật vì Builder sẽ viết code theo mockup. Chỉ thứ sinh ra do mockup không có máy chủ (bấm Thử lại luôn ra một kết quả cố định) mới là hành vi của mockup. Lỗi logic trong code của mockup mà người bấm thử nhìn thấy (màn không đổi sau khi đăng ký, lần dựng đứng lại khi rời trang) là lỗi thật, xếp hạng theo bảng trong thang chấm. Spec ghi một thứ mà `STATES.md` chủ động ghi "không áp dụng" thì đưa vào câu hỏi cho Designer, không tính là chưa có.
- Bảng này so phần nhìn thấy và chữ của từng trạng thái. Lỗi hành vi (bấm xong màn không đổi) không đẩy trạng thái sang cột khác; nó nằm ở danh sách vấn đề. Trạng thái spec chỉ có ý mà không nêu tên (đang xuất, xuất lỗi) ghi ở dòng "Ngoài STATES", không tính vào cột chưa có, và xếp mức theo dòng "spec chưa nói".
- Xong khi: mỗi trạng thái của màn trong `mockup/STATES.md` nằm ở đúng một cột. Dòng tổng "khớp · khác · chưa có" chỉ đếm trạng thái; khung chung và các dòng "Ngoài STATES" ghi riêng bên dưới.

### 4. Chấm theo thang

- Làm: mở [thang-cham.md](thang-cham.md), chấm ba phần: tải nhận thức (8 mục), dễ dùng (10 mục, mỗi mục 0 tới 4), kỹ thuật giao diện (4 mảng, mỗi mảng 0 tới 4). LessonInk là công cụ để làm việc: ưu tiên dễ quét, nhất quán, điều khiển quen thuộc; không chấm cao vì trang trí. Chấm trên đường đi chính của màn, các trạng thái khác dùng làm bằng chứng. Đường đi chính là các trạng thái người dùng đi qua khi mọi việc suôn sẻ: thường là trống và có dữ liệu; màn không có trạng thái trống thì từ có dữ liệu trở đi, kể cả các trạng thái riêng nằm trên đường tới kết quả tốt nhất (ví dụ hỏi trước khi trừ credit, đã mở bản không watermark); khung nổi nhiều bước thì mọi bước từ mở khung tới xong (ví dụ chọn gói, chờ tiền, đã cộng credit). Một mục tải nhận thức trượt ở bất kỳ trạng thái nào trên đường đi chính là trượt. Mục "không quá 4" tính cho lựa chọn người dùng phải cân nhắc để đi tiếp; danh sách nội dung để xem (dãy video mẫu, danh sách video) không tính, còn danh sách mà người dùng phải chọn một dòng để đi tiếp (các bản tải, các gói credit) thì tính. Câu hỏi mẫu trong thang thuộc màn khác thì đổi sang việc tương ứng của màn đang rà. Mảng có phần chưa xem thì vẫn chấm trên phần đã xem và ghi rõ phần nào chưa xem.
- Xong khi: mỗi điểm số, mỗi mục đạt hay trượt, có một dòng bằng chứng (trạng thái nào, chỗ nào).

### 5. Thử làm vỡ

- Làm: kiểm bằng nội dung xấu nhất: tiêu đề tiếng Việt có dấu rất dài, tài liệu 20 trang, 0 credit, mất mạng giữa chừng, bấm nút chính hai lần, đóng trang giữa chừng, đơn mua hết hạn. Ca nào không thuộc màn đang rà thì ghi "không thuộc màn này" và thử ca gần nhất có trên màn.
- Mockup có dữ liệu cố định: được chèn dữ liệu xấu vào một **bản sao tạm** ngoài thư mục dự án (không được ghi ra ngoài thì để trong thư mục ảnh của lần rà), xong thì xoá bản sao cùng mọi file phụ sinh ra khi thử (file kết quả đo, thư mục hồ sơ của trình duyệt), chỉ giữ ảnh và file khung 390 px; không xoá được thì liệt kê các file còn sót ở cuối báo cáo; không sửa file gốc. Lỗi chỉ lộ ra với **dữ liệu chèn** thì ghi rõ cách thử và xếp cao nhất là P2. Script chỉ bấm vào nút có sẵn, dùng dữ liệu gốc, thì không phải dữ liệu chèn và không bị chặn ở P2.
- Ca không tạo ra được trong mockup (mất mạng, đóng trang giữa chừng): đọc code xem có đường xử lý không, ghi "đọc từ code"; không có gì để đọc thì ghi "không thử được".
- Xong khi: mỗi ca ghi "chịu được", "vỡ ở đâu", "không thuộc màn này" hoặc "không thử được".

### 6. Viết báo cáo

- Làm: một báo cáo theo đúng thứ tự: giả định (nếu có) · trạng thái đã xem và chưa xem · bảng điểm · tối đa 5 vấn đề lớn nhất · bảng khớp, khác, chưa có · điểm từng phần kèm bằng chứng · kết quả thử làm vỡ · danh sách đầy đủ xếp P0 tới P3 · điều đang làm tốt · câu hỏi cho Designer. Mỗi vấn đề ghi: tên, vị trí (trạng thái, file và dòng nếu có), ảnh hưởng tới người dùng, cách sửa đề xuất. P3 tối đa 5 dòng. Mức của từng vấn đề lấy theo bảng "Ca hay gặp" trong thang chấm trước, không có trong bảng mới tự xếp. Chỗ spec để trống về cách sản phẩm hoạt động (ví dụ xoá có hỏi lại không) thì vẫn xếp hạng theo ảnh hưởng tới người dùng, ghi "spec chưa nói", và đưa cùng nội dung vào câu hỏi cho Designer. Thứ chỉ là hành vi của mockup, không phải của sản phẩm, xếp P3 và ghi rõ như vậy.
- Xong khi: báo cáo lưu ở `docs/ra-soat/<năm-tháng-ngày>-<mã màn>.md` (ví dụ `2026-12-04-create.md`; rà lại cùng ngày thì ghi đè), và trong chat có bảng điểm, các vấn đề lớn nhất cùng đường dẫn file.

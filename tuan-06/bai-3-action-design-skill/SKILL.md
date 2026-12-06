---
name: action-design-skill
description: Làm ba việc giao diện cho vai Designer của LessonInk, gồm phác vài cách bố trí cho một màn, dựng hoặc sửa màn đó trong mockup, và rà một màn đã dựng để ra bảng điểm cùng danh sách chỗ cần sửa. Dùng khi nói "phác vài hướng cho màn", "dựng màn này", "thiết kế màn", "sửa giao diện", "thêm trạng thái cho màn", "giao diện còn AI quá", "rà màn này", "chấm màn", "so bản code với mockup", "danh sách chỗ lệch", "màn này đủ trạng thái chưa", "design this screen", "redesign", "review UI", "audit this screen", "design critique". Không dùng khi dựng cả bộ mockup lần đầu từ spec (dùng master-clickable-mockup), khi vẽ sơ đồ luồng (dùng master-user-flow), hay khi review logic code không thuộc giao diện.
---

# /action-design-skill

Một skill cho mọi việc giao diện của LessonInk sau khi đã có spec và mockup. Đầu vào là tên một màn và một trong ba việc. Đầu ra tuỳ việc: một bản phác để chọn, một màn đã dựng trong mockup, hoặc một báo cáo rà.

## Chọn việc trước, rồi mở đúng một file

| Việc | Khi nào | Mở file | Được sửa gì | Kết thúc bằng |
|---|---|---|---|---|
| **Phác** | Có màn mới hoặc màn cần làm lại, chưa chọn cách bố trí (bước Phác của nhóm) | [phac-dung.md](phac-dung.md), bước 1 tới 3 | Chỉ tạo file kế hoạch | 2 tới 3 cách bố trí ở `docs/ke-hoach-thiet-ke/<mã màn>.md`, chờ người quyết chọn |
| **Dựng** | Đã chọn cách bố trí, hoặc chỉ thêm, sửa một trạng thái (bước Dựng mẫu) | [phac-dung.md](phac-dung.md), đủ 6 bước | `mockup/index.html`, `mockup/STATES.md` | Màn mở được ở mọi trạng thái |
| **Rà** | Trước khi Designer ghi ĐẠT hay CẦN SỬA; sau khi Builder viết code xong một màn (bước Thử) | [ra.md](ra.md) | **Không sửa gì**, chỉ viết báo cáo | Báo cáo ở `docs/ra-soat/` |

Câu yêu cầu có lời của đúng một việc ("cho vài hướng" là phác, "sửa", "thêm" là dựng, "ổn chưa", "xem giúp" là rà) thì làm việc đó. Câu không có lời nào như vậy, hoặc có lời của hai việc, thì hỏi một lần; không ai trả lời thì chọn việc ít đụng chạm nhất còn hợp với câu đó (rà trước phác, phác trước dựng) và ghi "giả định".

## Dùng khi nào

- Spec thêm một màn hoặc một trạng thái, cần vẽ vào mockup.
- Designer hoặc Product góp ý một màn chưa ổn về bố cục, chữ, màu.
- Builder báo một màn đã viết code xong, cần danh sách chỗ khác mockup để ghi ticket.

## Không dùng khi

- Dựng bộ mockup bấm được lần đầu từ spec: dùng `master-clickable-mockup`.
- Vẽ sơ đồ luồng: dùng `master-user-flow`.
- Việc đổi cách sản phẩm hoạt động (thêm bước, đổi luật): sửa spec trước, không sửa giao diện trước.

## Đọc trước (cả ba việc)

1. Bản đặc tả trong repo đang mở (`docs/SPEC.md`, hoặc `Spec-ve-giang-*.md` ở gốc repo; có cả hai thì lấy bản có số phiên bản cao hơn): mục cách hoạt động, mục giao diện, danh sách Không làm, và mọi đoạn có nhắc tên màn đang làm.
2. `mockup/STATES.md`: bảng màn và trạng thái đã chốt. Màn phải có trong bảng này (khớp theo số, tên hoặc mã đều được); không có thì báo lại, không tự thêm màn.
3. `mockup/index.html`: khối biến màu trong `:root` và màn đang làm. Mở một trạng thái bằng `mockup/index.html#state=<màn>--<trạng-thái>`.

## Kiểu đã chốt của LessonInk

Danh sách này và spec là thứ đã cố định, luôn thắng gu riêng của người làm. Hai bên lệch nhau thì spec thắng, và báo Designer để sửa danh sách.

- Nền xám rất nhạt, khối nội dung trắng bo tròn, nút chính đen dạng viên thuốc, nhiều khoảng trống.
- Thanh công cụ bên trái có biểu tượng nét mảnh; việc chính nằm giữa; trang chủ mở ra là tạo video luôn.
- Một phông không chân có đủ dấu tiếng Việt. Không dùng chữ monospace, không dùng chữ viết tay.
- Giữ nguyên các từ: watermark, credit, OTP.
- Hình minh hoạ video theo phong cách bảng trắng vẽ tay, giống đầu ra của sản phẩm.
- Người dùng không rành kỹ thuật: chữ thân thiện, không thuật ngữ.

Chỗ spec và danh sách này để trống về **hình thức** (bố cục, thứ tự nhìn, cỡ chữ) thì được tự chọn và ghi lý do. Chỗ để trống về **cách sản phẩm hoạt động** (sắp theo gì, có hỏi lại khi xoá không, hết hạn thì sao) thì hỏi Designer, tối đa 3 câu một lần; không ai trả lời thì ghi "giả định" và làm tiếp.

## Không làm

- **Việc rà không sửa file giao diện, không sửa spec.** Thấy lỗi thì ghi vào báo cáo, không sửa luôn, kể cả khi sửa rất nhanh.
- Việc dựng không viết code trước khi Designer xem kế hoạch đã soát và nói làm tiếp. Vòng mockup đầu của nhóm phải làm lại gần hết vì dựng thẳng rồi mới nghe góp ý.
- Không đổi kiểu đã chốt khi chưa được yêu cầu. Không thêm màn hay tính năng ngoài spec. Không sửa spec khi Designer chưa đồng ý.
- Không ghi ĐẠT hay CẦN SỬA lên ticket, không đẩy lên repo chung. Việc đó Designer quyết.
- Không báo một lỗi khi chưa kiểm lại ở đúng trạng thái đó. Không chấm điểm cho thứ chưa nhìn thấy; ghi `chưa xem`.
- Không tải thư viện hay phông từ mạng vào mockup; mockup phải mở được khi không có mạng.

## Xong khi

- Phác: có file kế hoạch với 2 tới 3 cách bố trí đã soát, kèm cách mình khuyên. Chưa có dòng code nào.
- Dựng: mọi trạng thái trong kế hoạch mở được, không lỗi trong console, `mockup/STATES.md` khớp mockup.
- Rà: có báo cáo gồm bảng khớp, khác, chưa có; bảng điểm; danh sách xếp P0 tới P3; mọi trạng thái của màn đều được nhắc tới.

## Eval

| Chỉ số | Cách đo | Đích |
|---|---|---|
| Chọn đúng việc | 3 câu phác, 3 câu dựng, 3 câu rà, 3 câu nghe giống nhưng không nên gọi | ≥ 11/12 |
| Rà mà có sửa file | so file giao diện trước và sau một lần rà | 0 thay đổi |
| Xếp mức đều tay | cùng một ca trong bảng "Ca hay gặp" ở hai màn có cùng mức | 100% |
| Rà bắt được chỗ thiếu đã biết | chạy trên bản cũ có lỗi đã biết | 100% |
| Lỗi báo sai | Designer kiểm lại từng dòng P0, P1 | 0 |
| Dấu hiệu giao diện máy sinh còn sót sau khi dựng | Designer soát theo 5 dấu hiệu | 0 |
| Vòng góp ý cho một màn tới khi ĐẠT | đếm | ≤ 2 |

## Sổ feedback

| Ngày | Chuyện gì xảy ra | Đã sửa gì |
|---|---|---|
| 06/12/2026 | Designer đổi tên skill theo tên nhóm | Đổi tên skill từ `lessonink-ui` thành `action-design-skill`; nội dung giữ nguyên |
| 04/12/2026 | Rà cả mockup thật bằng 6 agent mới (7 nhóm, 44 trạng thái, 0 P0, 16 P1; không agent nào sửa file có sẵn). Mức P1 chưa đều tay: cùng lỗi xoá không hỏi lại, hai màn xếp P1, một màn xếp P2. Bốn agent tự chèn script bấm vào bản sao tạm dù skill chưa cho phép | v3.2: bảng "Ca hay gặp" để xếp mức đều tay, cho phép script tự bấm trên bản sao tạm kèm ba nhãn bằng chứng, định nghĩa đường đi chính cho khung nổi và màn không có trạng thái trống, phạm vi cho trạng thái con không có mã và khung chung, quy ước chụp ảnh, lệch chung ghi một lần. Chạy lại màn Video bằng bản này: lỗi xoá video và các ca khác đều dẫn đúng dòng của bảng; còn 6 chỗ phải đoán, đã sửa nốt (đường đi chính gồm trạng thái riêng, danh sách phải chọn, lỗi hành vi không đổi cột, dọn file tạm) |
| 04/12/2026 | Chạy thử skill gộp bằng ba agent mới trên màn Video của tôi: cả ba chọn đúng việc; ca rà không đổi file nào (mã băm trước và sau giống nhau); mỗi ca báo 10 chỗ phải đoán | v3.1: lời nào thuộc việc nào, tên file kế hoạch theo mã màn và không ghi đè, kế hoạch rút gọn cho sửa nhỏ, yêu cầu chung chung thì tự nêu chỗ yếu, bẫy 390 px cho việc dựng, mục chưa kiểm không ghi là đạt, cách xếp hạng khi spec để trống, dữ liệu mẫu trái spec, cách đếm bảng khớp |
| 04/12/2026 | Sản phẩm đổi tên từ Vẽ Giảng sang LessonInk | Đổi tên skill từ `ve-giang-ui` thành `lessonink-ui`; nội dung giữ nguyên |
| 04/12/2026 | Gộp hai skill `ve-giang-ui-design` và `ve-giang-ui-review` thành một, vì nhóm chỉ có một Designer dùng và phần viết brief của skill rà trùng với bước chốt đề bài của skill dựng | v3: một file chính chọn việc, ba file phụ; bỏ việc viết brief riêng |
| 04/12/2026 | Chạy thử hai skill cũ bằng agent mới: phác màn Video của tôi (33 chỗ phải đoán), rà màn Tạo video bản cũ (22 chỗ phải đoán, bắt đủ 2 chỗ thiếu đã biết; ảnh 390 px bị cắt suýt thành lỗi báo sai) | v2: đường đi riêng cho việc phác, chỗ lưu kế hoạch, chuẩn để so khi rà, bẫy 390 px, thứ tự báo cáo |
| 03/12/2026 | Tạo skill. Ý tưởng lấy từ skill frontend-design của Anthropic và bộ skill Impeccable của Paul Bakaus (giấy phép Apache-2.0). Chỉ đọc bản gốc trên GitHub, viết lại bằng lời của nhóm, giữ phần phục vụ LessonInk | v1 |

## Skill này phải tự tốt lên

1. **Eval sau mỗi lần chạy.** Thiếu bước nào thì nêu đề xuất sửa cho Designer; Designer đồng ý mới sửa skill và thêm một dòng Sổ feedback.
2. **Thi thoảng lookup để update.** Kiểu đã chốt đổi khi spec đổi; đọc lại mục giao diện của spec trước khi tin danh sách ở trên.
3. **Có model mạnh hơn thì chạy lại ca thử.** Dòng nào không còn cần thì bỏ.
4. **Không biết thì hỏi người.** Không ai trả lời thì ghi "giả định", không lặng lẽ đoán.

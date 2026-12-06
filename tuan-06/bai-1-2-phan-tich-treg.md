# Bài 1.2 — Phân tích treg.to

Bản có ảnh: `bai-1-2-phan-tich-treg.pdf`. Ảnh đã che thông tin cá nhân.

Sản phẩm của nhóm: LessonInk · Ngày: 04/12/2026
Bản này gom từ lời người làm bài nói trong buổi làm bài, trợ lý AI chỉ rút gọn. Chỗ nào là phỏng đoán có ghi rõ.

## 1. Sản phẩm làm gì (3 câu)

1. treg là một siêu cổng: một tài khoản cho agent gọi được hơn 4.200 công cụ của 141 nhà cung cấp, làm ra cho agent dùng chứ không phải cho người bấm tay.
2. Người dùng hoặc doanh nghiệp nạp tiền trước, agent tiêu theo từng lần gọi (khoảng 0,001 USD một lần với công cụ dữ liệu), treg đứng giữa trả lại cho nhà cung cấp.
3. Agent cần nó vì không phải đăng ký và thử từng nhà cung cấp, và mỗi việc đã được đóng thành quy trình có sẵn giá.

Dự đoán của người làm bài: sau này khi người dùng đủ tin agent, agent sẽ tự đề xuất dịch vụ cần trả tiền, người dùng chỉ duyệt.

## 2. Hai lần chạy thật của người làm bài

| Lần | Ngày giờ | Công cụ | Chi phí | File kết quả |
|---|---|---|---|---|
| 1 | 04/12/2026 00:17 | `anyapi.facebook.ads_search`, từ khoá "video ai", Việt Nam | 0,0011 USD | `bai-1-2-agent-facebook-ads-video-ai.md` |
| 2 | 04/12/2026 00:49 | `tikhub.tiktok.search.videos`, từ khoá "whiteboard" | 0,001 USD | `bai-1-2-agent-tiktok-whiteboard.md` |

Ảnh chụp kết quả có ngày giờ máy (Fri 4 Dec 00:22 và 00:57) nằm trong bản PDF.

## 3. Năm use case và đường dẫn người dùng

| # | Use case | Ảnh | Lời chào của treg | Giá họ nêu |
|---|---|---|---|---|
| 1 | Xem quảng cáo đối thủ đang chạy | Ảnh lần chạy 1 | Trang `/use-cases/ads-a-competitor-is-running-now` | 0,0011 USD/lần (đã trả) |
| 2 | Tìm video theo từ khoá | Ảnh lần chạy 2 | Trang `/use-cases/search-videos-and-channels-by-keyword` | 0,001 USD/lần (đã trả) |
| 3 | Video UGC bằng AI | Bài X và trang treg.to/ugc | "For as low as $0.2/s instead of $50 per video" | "4 finished clips for $2.67" |
| 4 | Follower API | Bài X | "Find leads from your followers" | "Just $0.4 for analysing 1k followers" |
| 5 | REA-marketing | Bài X và trang treg.to/rea-marketing | "Reverse-engineer any brand's marketing, layer by layer" | Không nêu |

Bài X của use case 4 đăng 27/11/2026, 193,5K lượt xem. Bài X của use case 5 đăng 20/11/2026, 278,9K lượt xem.

Ảnh use case 3, 4, 5 nằm trong bản PDF.

**Cả năm use case dẫn người dùng theo cùng một đường:**

- **Miễn phí:** video demo trên X, trang use case có sẵn các bước và giá từng bước, repo mã nguồn mở.
- **Lead:** mọi trang đều có nút "Set up treg". Người dùng đăng ký tài khoản, nhận 1 USD dùng thử, rồi dán một dòng lệnh vào agent. Từ lúc đó agent của họ nối với treg lâu dài. Đây là bước thu lead khôn nhất.
- **Trả phí:** người dùng ra lệnh cho agent chạy một việc, treg trừ tiền theo từng lần gọi vào số dư đã nạp.

## 4. Cách họ định giá

- Trả theo từng lần gọi, không thuê bao tháng, nạp tiền trước. Hợp với người dùng ít hoặc thỉnh thoảng mới dùng, vì không phải trả vài gói thuê bao mà không dùng hết.
- Treg quảng cáo "at the provider's own rate with $0.000 markup".
- Giá từng lần gọi công cụ dữ liệu bằng giá mua thẳng (TikHub 0,001 USD, ScrapeCreators 0,00188 USD). Chỗ khác là tiền bỏ trước: mua thẳng phải nạp tối thiểu 5 USD ở TikHub và mua gói 47 USD ở ScrapeCreators, còn treg cho 1 USD dùng thử.

**Hai chỗ lệch tìm được khi kiểm giá:**

- "0% markup" là so với reAPI (một bên bán lại), không phải hãng gốc.
- "4 finished clips for $2.67" không khớp bảng giá của chính treg. Với 0,267 USD/giây thì 2,67 USD chỉ đủ 10 giây video; bốn clip 10–18 giây tốn khoảng 10,7–19,2 USD (tự tính). Vậy 1 USD dùng thử không đủ làm một clip UGC nào. Trang chào giá rất rẻ để kéo người đăng ký, tiền thật nằm ở bước video.

## 5. Treg kiếm tiền từ đâu (tầng plan)

Treg không công bố. Hai mô hình người làm bài chốt, đều có câu nguyên văn trong tài liệu skill của treg:

1. **Bán lại câu trả lời đã lưu:** "the team's first call on a question costs full price, later hits 10%". Lần hỏi trùng treg lấy từ kho lưu mà vẫn thu 10%. Việc treg không phải trả nhà cung cấp cho lần đó là suy luận, tài liệu không nói thẳng.
2. **Mua gói rồi bán lẻ:** "A few providers that sell only subscriptions carry a per-call rate treg set". Chỉ áp dụng cho một số nhà cung cấp.

## 6. Cái gì khiến người dùng share nó

- **Vòng builder (trang showcase):** treg giới thiệu app của builder kèm tài khoản X của họ. App chạy ở tên miền riêng nhưng gọi công cụ qua treg, nên builder quảng bá app thì lượng gọi của treg tăng theo.
- **Vòng nhà cung cấp (trang rankings):** công cụ được xếp hạng theo số lượt gọi thành công qua treg, nên nhà cung cấp có lý do tự giới thiệu mình có trên treg.
- **Video launch trên X:** Người làm bài biết treg qua video UGC trên X. Video cho thấy sản phẩm đầu ra trước, rồi mới dẫn về trang các bước, nên rào cản kỹ thuật giảm đi.

## 7. Một ý nhóm áp vào LessonInk

Khi LessonInk có nhiều thể loại video cho nhiều nhóm (giáo viên, người làm nội dung, người đào tạo, người làm hướng dẫn dùng công cụ), đóng mỗi nhóm thành một bộ quy trình riêng và mở cổng cho agent của người dùng. Giống treg, người dùng chép một dòng lệnh dán vào agent, mô tả video mình muốn, agent tự thao tác với LessonInk và trả video về ngay trong agent.

Đối chiếu spec v3.1: Phase 1 ghi "không API, cổng agent", còn mục "Sau này" có "API, MCP". Phase 1 đã có mầm của ý này ở mục 4.5 (một câu lệnh mẫu tiếng Việt kèm nút Chép). Ý này thuộc giai đoạn sau MVP.

**Rule giữ lại:** bước thu lead tốt nhất là bước nối sản phẩm vào công cụ người dùng đang dùng hằng ngày (ở treg là dán một dòng lệnh vào agent), vì sau bước đó họ không cần quay lại trang web nữa.

## Nguồn

- Đề bài: bài 1.2 tuần 6 của lớp
- https://treg.to/use-cases · https://treg.to/ugc · https://treg.to/rea-marketing · https://treg.to/follower-analysis
- https://treg.to/showcase · https://treg.to/rankings
- https://github.com/superdesigndev/treg (README và SKILL.md `ugc-talking-head-video`)
- Tài liệu skill treg (mục giá và định tuyến), `treg catalog get` cho giá từng công cụ
- https://tikhub.io/pricing · https://scrapecreators.com

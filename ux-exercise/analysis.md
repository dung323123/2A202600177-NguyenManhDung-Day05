# Bài tập UX: phân tích sản phẩm AI thật

**Thời gian:** 40 phút | **Cá nhân** | **Output:** sketch giấy, nộp cuối bài

---

## Chọn 1 sản phẩm
- Sản phầm: Chatbot NEO của Vietnam Airlines, giúp hỗ trợ khách hàng tìm kiếm thông tin chuyến bay, giá vé
---

## Phần 1 — Khám phá (15 phút)

**Trước khi dùng:** tìm hiểu sản phẩm marketing AI feature này thế nào — website, app store, bài PR. Sản phẩm hứa gì?
- Thuận tiện tra cứu, giải đáp nhanh chóng (24/7) mọi thắc mắc liên quan đến thông tin hành trình, mua vé, thanh toán và
nhiều tính năng khác.

- Khả năng hỗ trợ của NEO: tra cứu thông tin vé máy bay, chuyến bay và hành lý; giải đáp các thông tin mua vé và hành lý

**Rồi dùng thử:** tải app / mở web, thử các tính năng AI. Quan sát kỹ: AI phản ứng thế nào? UI thay đổi gì? Có nút gì xuất hiện / biến mất?
- Ai Phản ứng: Câu trả lời khá cứng nhắc, thường dựa trên rule-based rất nhiều
- UI: Câu trả lời của chatbot hiển thị xấu, gây khó đọc, đặc biệt khi câu trả lời dài. Một số trường hợp sai chính tả

## Phần 2 — Phân tích 4 paths (10 phút)

Dùng framework 4 paths để mổ xẻ sản phẩm:

| Path | Câu hỏi |
|------|---------|
| 1. Khi AI **đúng** | User thấy câu trả lời. Hệ thống vẫn để cảnh báo "Neo có thể sai. hãy kiểm tra thông tin quan trọng" |
| 2. Khi AI **không chắc** | Bot nói rõ không biết. Đưa thông tin hotline để khách hàng tự liên hệ. Nhưng đa số câu hỏi đều đẩy về trường hợp này gây khó chịu |
| 3. Khi AI **sai** | Hiện tại AI chưa sai. Nếu AI không chắc chắn thì đều đẩy về fallback cho CSKH |
| 4. Khi user **mất tin** | Có thông tin hotline để khách hàng tự liên hệ. Có một số nút hiển thị như "Tra cứu thông tin chuyến bay" để khách hàng bấm và tự tìm kiếm thủ công |

**Tự phân tích:**
- Path nào sản phẩm xử lý tốt nhất: Khi AI user mất tin. Khi đó, chatbot sẽ đưa ra lời xin lỗi lịch sự kèm thông tin hotline liên hệ bộ phận CSKH. Ngoài ra, có một số nút menu dẫn tới trang web chính thức để khách hàng tự làm việc thủ công
- Path nào yếu nhất hoặc không tồn tại: Khi AI sai: Chatbot hiện đang rất cứng nhắc, rất nhiều câu hỏi bị dẫn về fallback quá sớm. Vì vậy, hiện tại không có path"AI trả lời sai" do các câu hỏi yêu cầu tìm kiếm thông tin hay suy luận thì chatbot đề fallback về cho người xử lý. Điều này gây khó chịu và tốn thời gian hơn so với khi khách hàng tự làm việc thủ công từ đầu
- Kỳ vọng từ marketing khớp thực tế không: Chatbot chưa có khả năng tra cứu thông tin chuyến bay đúng như kỳ vọng. Ví dụ, khi hỏi một chuyến bay VNA-787 ngày 09/04/2026 và đã có thông tin trên trang web chính thức của hãng nhưng chatbot không tìm được. Ngoài ra, rất nhiều trường hợp chatobt đều fallback về cho CSKH xử lý. Về phần UI, chatbot đang hiển thị câu trả lời dài với format xấu/khó đọc, một số trường hợp thiếu dấu cách, sai chính tả.

## Phần 3 — Sketch "làm tốt hơn" (10 phút)

Chọn **1 path yếu nhất** mà mình tìm được. Sketch trên giấy:

- **As-is** (bên trái): user journey hiện tại → đánh dấu chỗ gãy
- **To-be** (bên phải): user journey đề xuất → vẽ kế bên
- Ghi rõ: thêm gì? Bớt gì? Đổi gì?

Không cần đẹp. Cần rõ.

## Phần 4 — Share + vote (5 phút)

Chia sẻ sketch với nhóm. Mỗi người trình bày ngắn (30 giây). Nhóm vote sketch hay nhất → **bonus điểm**.

---

## Nộp bài

Mỗi người nộp sketch giấy + ghi chú phân tích 4 paths. Đây là **điểm cá nhân**.

**Nice to have:** screenshot màn hình app + annotate (khoanh, ghi chú) chỗ hay / chỗ gãy. Nộp kèm sketch.

---

## Tiêu chí chấm (10 điểm + bonus)

| Tiêu chí | Điểm |
|----------|------|
| Phân tích 4 paths đủ + nhận xét path yếu nhất | 4 |
| Sketch as-is + to-be rõ ràng | 4 |
| Nhận xét gap marketing vs thực tế | 2 |
| **Bonus:** nhóm vote sketch hay nhất | +bonus |

---

*Bài tập UX — Ngày 5 — VinUni A20 — AI Thực Chiến · 2026*

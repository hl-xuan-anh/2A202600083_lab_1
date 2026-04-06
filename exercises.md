# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature = 0.0, câu trả lời rất ổn định, mang tính chính xác cao và gần như giống nhau mỗi lần gọi. Khi tăng lên 0.5 và 1.0, nội dung bắt đầu đa dạng hơn, cách diễn đạt phong phú hơn nhưng vẫn giữ được tính hợp lý. Ở mức 1.5, câu trả lời trở nên sáng tạo hơn nhưng cũng dễ lan man hoặc kém chính xác hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ chọn temperature khoảng 0.2–0.4 vì chatbot hỗ trợ khách hàng cần sự nhất quán, rõ ràng và chính xác. Mức này vẫn cho phép câu trả lời tự nhiên nhưng tránh được sự sáng tạo quá mức gây sai lệch thông tin.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng số token mỗi ngày: 10.000 người × 3 lần gọi × 350 token = 10.500.000 token/ngày
Dựa trên mức giá phổ biến:
GPT-4o: ~5 USD / 1M token
GPT-4o-mini: ~0.15 USD / 1M token
Chi phí mỗi ngày:
GPT-4o: ~52.5 USD
GPT-4o-mini: ~1.575 USD
→ GPT-4o đắt hơn khoảng 33 lần so với GPT-4o-mini.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng trong các tác vụ cần độ chính xác cao và suy luận phức tạp như phân tích tài liệu pháp lý, hỗ trợ ra quyết định kinh doanh hoặc xử lý dữ liệu quan trọng. Ngược lại, GPT-4o-mini phù hợp cho các tác vụ đơn giản như chatbot FAQ, trả lời câu hỏi phổ biến hoặc xử lý khối lượng lớn yêu cầu với chi phí thấp.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming đặc biệt quan trọng trong các ứng dụng cần phản hồi nhanh và tương tác thời gian thực như chatbot, trợ lý ảo hoặc công cụ viết nội dung, vì nó giúp người dùng thấy phản hồi ngay lập tức thay vì phải chờ toàn bộ câu trả lời. Điều này cải thiện đáng kể trải nghiệm người dùng và cảm giác “nhanh”. Ngược lại, non-streaming phù hợp hơn khi cần xử lý hoàn chỉnh trước khi hiển thị, ví dụ như tạo báo cáo, kết quả phân tích hoặc khi nội dung cần được kiểm tra đầy đủ trước khi trả về.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 

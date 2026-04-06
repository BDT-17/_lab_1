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
> Khi temperature thấp, phản hồi thường rõ ràng, chính xác và ít sáng tạo hơn; ở mức 0.0 câu trả lời có xu hướng an toàn và dự đoán được. Khi tăng nhiệt độ lên 0.5–1.0, nội dung trở nên phong phú hơn, sáng tạo hơn và có thể đề cập các chi tiết khác nhau. Ở mức 1.5 phản hồi có tính bất ngờ cao hơn nhưng cũng có thể kém chính xác hoặc hơi lạc đề.

Ví dụ kết quả:
- `temperature=0.0`: “Việt Nam có Vịnh Hạ Long, một di sản thiên nhiên thế giới với hàng nghìn đảo đá vôi.”
- `temperature=1.0`: “Việt Nam là quê hương của bánh mì, cà phê trứng và một di sản văn hóa vừa cổ kính vừa sôi động.”

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ chọn temperature thấp, khoảng 0.0–0.3, vì chatbot hỗ trợ khách hàng cần câu trả lời nhất quán, chính xác và ít sinh ra thông tin sai lệch. Mục tiêu là giúp người dùng nhanh chóng giải quyết vấn đề thay vì tạo ra nội dung quá sáng tạo.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

Ví dụ tính toán:
- Tổng token mỗi ngày = 10.000 * 3 * 350 = 10.500.000 token
- Chi phí GPT-4o = 10.500 * 0.010 = 105 USD
- Chi phí GPT-4o-mini = 10.500 * 0.0006 = 6,3 USD

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Với giá 0.010 USD cho 1000 token và 0.0006 USD cho 1000 token, GPT-4o đắt hơn GPT-4o-mini khoảng 16,7 lần. Nếu giả định đầu ra 350 token mỗi lần, tổng workload là 10.500.000 token, chi phí GPT-4o vào khoảng 105 USD và GPT-4o-mini khoảng 6,3 USD.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o là lựa chọn xứng đáng khi cần chất lượng ngôn ngữ cao, phân tích sâu, nội dung sáng tạo hoặc đáp ứng yêu cầu chuyên môn như viết bài PR, tư vấn pháp lý/ y tế, nơi sai sót có chi phí lớn. GPT-4o-mini phù hợp hơn cho các ứng dụng khối lượng lớn, trò chuyện đơn giản, chatbot nội bộ hoặc xử lý dữ liệu nhanh, khi chi phí thấp và tốc độ quan trọng hơn độ chính xác tuyệt đối.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng đang tương tác thời gian thực, như chat trực tuyến, trợ lý giọng nói hoặc khi kết quả dài và cần hiển thị dần để giảm cảm giác chờ. Non-streaming phù hợp hơn khi xử lý theo lô, kiểm tra dữ liệu hoặc khi chỉ cần kết quả cuối cùng mà không cần phản hồi tức thì, vì cách này đơn giản hơn và dễ quản lý hơn.

Ví dụ:
- Streaming: một trợ lý ảo trả lời câu hỏi trực tiếp và người dùng muốn thấy từng câu chữ xuất hiện ngay lập tức.
- Non-streaming: một hệ thống phân loại email hoặc tổng hợp báo cáo, nơi công việc được thực hiện sau khi input đã nhập xong và chỉ cần đầu ra hoàn chỉnh.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 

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
> *Qua bốn phản hồi có thể thấy khi `temperature` tăng lên thì câu trả lời thường đa dạng hơn về cách diễn đạt và có xu hướng bớt “khuôn mẫu” hơn. Ở mức thấp như `0.0`, phản hồi ổn định và thiên về phương án an toàn; còn ở mức cao hơn, nội dung linh hoạt hơn nhưng cũng dễ thay đổi chi tiết giữa các lần chạy.*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Đối với chatbot hỗ trợ khách hàng, tôi sẽ chọn `temperature` ở khoảng **0.2 đến 0.5**, nghiêng về **0.3**. Lý do là hệ thống cần trả lời nhất quán, rõ ràng và đáng tin cậy hơn là quá sáng tạo.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Do 0.01/0.0006=16.667 nên GPT-4o đắt hơn GPT-4o-mini khoảng 16.7 lần*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Chi phí cao hơn của GPT-4o là xứng đáng trong những trường hợp cần chất lượng phản hồi cao, suy luận tốt hơn, hoặc độ chính xác quan trọng, ví dụ như xử lý tài liệu phức tạp, hỗ trợ các tình huống khách hàng khó, hoặc những tác vụ mà câu trả lời sai có thể gây thiệt hại đáng kể. Ngược lại, GPT-4o-mini là lựa chọn hợp lý hơn cho các tác vụ quy mô lớn nhưng đơn giản hơn như chatbot FAQ, phân loại dữ liệu, tóm tắt ngắn hoặc các bước xử lý nền cần tiết kiệm ngân sách.*


---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming quan trọng nhất khi người dùng đang tương tác trực tiếp và phải chờ phản hồi tương đối dài, chẳng hạn trong chatbot, trợ lý AI, hỗ trợ khách hàng hoặc khi sinh nội dung nhiều đoạn, vì nó làm giảm cảm giác chờ đợi và tạo cảm giác hệ thống phản hồi ngay. Trong khi đó, non-streaming phù hợp hơn khi đầu ra ngắn, khi ứng dụng cần nhận toàn bộ kết quả rồi mới xử lý tiếp, hoặc khi backend muốn lưu, kiểm tra hay hiển thị phản hồi hoàn chỉnh trong một lần, vì cách này đơn giản hơn để quản lý.*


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

1. Nội dung Prompt sau khi tối ưu
Plaintext
Vai trò: Bạn là một Software Architect chuyên nghiệp.
Bối cảnh: Tôi đang xây dựng hệ thống Notification Service để gửi email/SMS cho 1 triệu người dùng khi có khuyến mãi. Nếu gửi đồng bộ sẽ gây nghẽn (Timeout).
Nhiệm vụ: Hãy phân tích giải pháp xử lý bất đồng bộ (Asynchronous) cho bài toán này.
Yêu cầu (Áp dụng kỹ thuật Multiple Options, Trade-offs và What-if):
1. Đề xuất ít nhất 3 phương án kiến trúc khác nhau (ví dụ: Spring @Async, Message Queue như RabbitMQ/Kafka, Event-driven...).
2. Lập bảng so sánh ưu/nhược điểm (Trade-offs) giữa các phương án về: Độ phức tạp, khả năng mở rộng (Scalability), và khả năng đảm bảo không mất tin nhắn (Reliability).
3. Phân tích giả định (What-if Scenario): "Giả sử tại thời điểm cao điểm, hệ thống mail bên thứ ba (SMTP) bị sập hoặc phản hồi rất chậm, kiến trúc của từng phương án sẽ bị ảnh hưởng thế nào và cách xử lý lỗi (Retry/Dead Letter Queue) ra sao?".
Định dạng đầu ra: Trả lời ngắn gọn dưới dạng bảng so sánh và phân tích kiến trúc, chưa cần viết code chi tiết.
2. Bảng so sánh và phân tích giải pháp kiến trúc (Do AI sinh ra)
Tiêu chí	Phương án 1: Spring Boot @Async	Phương án 2: Message Queue (RabbitMQ / Kafka)	Phương án 3: Database Queue (Polling Table)
Bản chất	Xử lý đa luồng (In-memory Thread Pool) trong cùng một ứng dụng.	Đẩy tin nhắn vào hàng đợi trung gian độc lập để Service khác tiêu thụ.	Lưu thông báo vào bảng Notification trong DB, chạy Job quét định kỳ để gửi.
Ưu điểm	Đơn giản nhất, triển khai cực nhanh, không cần cài đặt thêm hạ tầng.	Chịu tải cực tốt, độc lập hoàn toàn, đảm bảo không mất tin nhắn nhờ cơ chế Persistence.	Dễ kiểm soát, tận dụng được hạ tầng DB có sẵn, dễ tra cứu trạng thái gửi.
Nhược điểm	Gây quá tải RAM/CPU nếu lượng hàng đợi quá lớn, mất dữ liệu khi restart server.	Tăng độ phức tạp của hệ thống, tốn chi phí vận hành và quản lý hạ tầng MQ.	Gây thắt nút cổ chai (Bottleneck) cho Database khi lượng bản ghi quá lớn.
What-if Scenario (Khi SMTP sập)	Hệ thống bị sập: Hàng đợi lưu trong bộ nhớ RAM bị tràn, gây lỗi OutOfMemory (OOM) và mất sạch tin nhắn.	Hệ thống an toàn: Tin nhắn giữ nguyên trong Queue, đợi SMTP khôi phục sẽ gửi tiếp. Hỗ trợ cơ chế Retry và đẩy vào Dead Letter Queue (DLQ) để xử lý sau.	Hệ thống an toàn: Bản ghi trong DB chuyển trạng thái FAILED, Job sẽ quét lại để Retry mà không lo mất dữ liệu.
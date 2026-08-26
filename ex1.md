BÀI 1: PHÂN TÍCH & LỰA CHỌN TRANSPORT CHO MCP SERVER

1. Bảng so sánh Stdio vs SSE Transport:
- Kênh truyền vật lý: Stdio dùng OS Pipes (stdin/stdout) giữa tiến trình con-cha; SSE dùng giao thức mạng HTTP/TCP.
- Phạm vi triển khai: Stdio chỉ chạy nội bộ cùng 1 máy (Local Host); SSE chạy phân tán qua mạng (Cloud/Remote/Internet).
- Độ trễ (Latency): Stdio cực thấp (micro-giây, qua RAM); SSE cao hơn (mili-giây, qua network stack/RTT).
- Phức tạp bảo mật: Stdio tối thiểu (dùng quyền OS, không cần Auth/TLS); SSE phức tạp (cần Auth token, CORS, TLS, firewall).

2. Lựa chọn tối ưu cho 3 kịch bản:
- Kịch bản A (Local IDE Tooling): Chọn Stdio. IDE chạy trực tiếp file JAR qua process con, đọc schema local nhanh nhất, không cần mở port mạng.
- Kịch bản B (Cloud Microservices): Chọn SSE. Tổng đài (K8s) và GPS Tracker (Cloud bên thứ 3) nằm khác mạng, bắt buộc dùng HTTP/SSE để truyền dữ liệu và xác thực từ xa.
- Kịch bản C (Local Automated Testing): Chọn Stdio. Ứng dụng Spring Boot và thư mục log đều ở máy local của QA, Stdio xử lý I/O trực tiếp không qua overhead mạng.

3. Rủi ro khi chọn ngược lại:
- Dùng SSE cho A: Dễ xung đột port khi mở nhiều IDE, tốn RAM chạy web server, nguy cơ lộ DB schema qua mạng.
- Dùng Stdio cho B: Không thể kết nối qua 2 cụm máy chủ phân tán nếu không bắc cầu phức tạp; phá vỡ mô hình microservices.
- Dùng SSE cho C: Gây trễ khi chạy hàng nghìn test cases, phức tạp hóa cài đặt môi trường test của QA.
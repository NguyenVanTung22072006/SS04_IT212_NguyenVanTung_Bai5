## Bước 1 – Prompt sinh mã

Đóng vai Java Backend Developer. Viết lớp `FraudDetector` với hàm `detectFraud(List<Transaction> transactions)`. Quy tắc: giao dịch \> 100,000,000 VND → đánh dấu đáng ngờ; hai giao dịch liên tiếp cùng `cardId`, khác địa điểm và cách nhau \< 10 phút → đánh dấu cả hai. Dùng `LocalDateTime`, xử lý `null`, danh sách rỗng, thiếu location. Trả về danh sách giao dịch bị gắn cờ

## Bước 2 – Prompt kiểm chứng hiệu năng

Đóng vai Performance Auditor. Phân tích code `FraudDetector`, tìm điểm nghẽn khi có 10,000 giao dịch. Nếu đang dùng duyệt lồng nhau `O(N²)` hãy tối ưu bằng gom nhóm theo `cardId`, sắp xếp theo thời gian và chỉ so sánh lân cận để đạt khoảng `O(NlogN)`

## Minh chứng log chat

Chat 1  
User: Sinh `FraudDetector`  
AI: Sinh code dùng 2 vòng lặp kiểm tra mọi cặp giao dịch → `O(N²)`

Chat 2  
User: Audit hiệu năng  
AI: Phát hiện bottleneck `O(N²)`, đề xuất `Map<cardId, List<Transaction>> + sort(LocalDateTime)`

Kết quả cuối:  
Thuật toán nhóm theo `cardId`, sắp xếp thời gian và kiểm tra giao dịch liền kề → giảm xuống `O(NlogN)`


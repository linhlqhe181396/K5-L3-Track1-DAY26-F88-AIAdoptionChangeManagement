# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** F88
- **Nhóm trưởng:** Lê Quang Linh

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Lê Quang Linh | 2A202603583 | Nhóm trưởng | Tổng hợp, điều phối và nộp bài |
| 2 | Hà Phan Đại Dương | 2A202604119 | Thành viên | Điều phối, phạm vi và memo |
| 3 | Lê Quân Bảo | 2A202603888 | Thành viên | Chẩn đoán và bằng chứng |
| 4 | Vương Quang Thắng | 2A202603855 | Thành viên | Chỉ số và luật quyết định |

## INDIVIDUAL — Đóng góp của từng thành viên

Thêm một mục cho mỗi người trong bảng, kể cả nhóm trưởng. Ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu. Không cần tạo tệp riêng cho từng người.

### Lê Quang Linh - 2A202603583

- **Công việc đã làm:** Phụ trách điều phối nhóm, tổng hợp các phần theo rubric và chốt phiên bản nộp.
- **Minh chứng:** [TEAM.md](TEAM.md), repository fork của nhóm và commit nộp bài.
- **Điều đã học:** Cần thống nhất đầu ra từng thành viên trước khi ghép dashboard và memo để đảm bảo mạch từ phạm vi, chẩn đoán, can thiệp đến đo lường và quyết định không đứt đoạn.

### Lê Quân Bảo - 2A202603888

- **Công việc đã làm:** Quét năm vùng (sẵn sàng, workflow, con người, tin cậy, đo lường) cho Gemini Notebook trong W1, W2. Gom bằng chứng từ repo (E1 đến E4), chọn hai nguyên nhân gốc A1, A2, ghi giới hạn và cách giải thích khác đã loại. Chọn Readiness Check cho A1 và Chuỗi kiểm soát tin cậy cho A2, chỉ ra mỗi khung đổi thiết kế ở đâu. Thiết kế hai phép đo kiểm nguyên nhân: khảo sát K1 và bộ 12 câu hỏi K2 có đáp án đối chiếu với tài liệu đề.
- **Minh chứng:** Mục "Chẩn đoán" trong [report/dashboard-v2.md](report/dashboard-v2.md): bảng bằng chứng, bảng quét năm vùng, Khối A · Nguyên nhân gốc, lý do chọn framework, phép đo K1, K2.
- **Điều đã học:** Tách triệu chứng khỏi nguyên nhân: "phải đọc tay nhiều tệp" là điều nhìn thấy, còn "công cụ chưa được gắn vào luồng làm bài" mới là thứ can thiệp được. Khi chưa có số đo thì ghi nhận định là giả thuyết và thiết kế phép đo để kiểm, không điền số cho đủ bảng.

### Hà Phan Đại Dương - 2A202604119

- **Công việc đã làm:** Viết phần phạm vi, xác định nhóm người dùng, mục tiêu, trách nhiệm, hai workflow W1 và W2, đơn vị quan sát và cách ghi nhận dữ liệu. Soạn memo theo năm ý yêu cầu, đề xuất quyết định Sửa có điều kiện và ghi rõ những nội dung chưa có bằng chứng hoặc chưa đo. Tạo hai tệp báo cáo theo đúng đường dẫn nộp bài và kiểm tra các liên kết nội bộ.
- **Minh chứng:** Mục Phạm vi trong [report/dashboard-v2.md](report/dashboard-v2.md#phạm-vi) và bản memo ban đầu trong [report/decision-memo.md](report/decision-memo.md).
- **Điều đã học:** Cần xác định rõ đầu vào, đầu ra, người kiểm tra và người nhận bàn giao cho từng workflow. Khi chưa có dữ liệu, tôi phải ghi rõ chưa đo và nêu cách kiểm tra, thay vì kết luận công cụ hiệu quả. Memo cần bám vào bằng chứng và chỉ số trong dashboard; khi dữ liệu thay đổi, quyết định cũng cần được rà soát lại.

### Vương Quang Thắng - 2A202603855

- **Công việc đã làm:** Xây Khối B gồm 5 chỉ số: M1 cấp sản phẩm (tỷ lệ câu trả lời AI đạt kiểm, đo trên đầu ra thô); M2–M5 cấp workflow (thời gian trung vị một ca W1, tỷ lệ ca bị chặn/chuyển thủ công, số sự cố rủi ro, tỷ lệ ca chạy qua notebook chung đúng commit). Mỗi chỉ số có công thức, đơn vị, baseline hoặc kế hoạch đo, target và ngưỡng, nguồn dữ liệu, kỳ đo, owner và hành động khi xấu. Nối A1 → M5, M2, M1 và A2 → M1, M3, M4. Viết luật Dừng/Sửa/Tiếp tục pilot/Mở rộng theo thứ tự ưu tiên M4 > M1 > M3 > M5 > M2, đặt mốc quyết định 30–60–90 và ghép vào dashboard v2.
- **Minh chứng:** Mục "Đo lường và quyết định" trong [report/dashboard-v2.md](report/dashboard-v2.md#đo-lường-và-quyết-định): Khối B, bảng liên kết A# → M#, luật quyết định và bảng mốc.
- **Điều đã học:** Phải tách đầu ra AI thô (M1) khỏi đầu ra sau khi người đã kiểm (M4), vì hai số này dẫn đến hai hành động khác nhau. Chưa đo thì ghi "Chưa đo" kèm người đo và ngày đo, không ghi 0. Ngưỡng phải đặt trước khi đo, và không được đổi ngưỡng để kết quả trông đạt.

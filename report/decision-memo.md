# Memo quyết định

**Quyết định: Sửa.** Nhóm F88 chưa đưa Gemini Notebook vào dùng chính thức cho W1 (tra cứu yêu cầu bài làm). Trước hết nhóm hoàn thiện điều kiện nền: một notebook chung, một bộ nguồn khóa theo commit, người phụ trách và nhật ký ca. Sau đó nhóm đo baseline rồi mới chạy pilot. Đây là **đề xuất có điều kiện**, dựa trên chẩn đoán và kết quả K2. Nhóm chưa có kết quả pilot: các chỉ số M1–M5 đều đang ở trạng thái Chưa đo. Phân tích chi tiết nằm trong [dashboard v2](dashboard-v2.md).

## 1. Triệu chứng và nguyên nhân

**Ai và ở đâu:** thành viên nhóm F88 làm bài Day26, ở hai workflow. W1 là tra cứu yêu cầu bài làm. W2 là kiểm tra tính nhất quán của báo cáo.

**Triệu chứng:** ở W1, người làm phải tự mở và đối chiếu 4–7 tệp đề để gom yêu cầu cho một phần bài.

**Nguyên nhân gốc:**

- **A1 (nguyên nhân chính):** Gemini Notebook chưa được gắn vào luồng làm bài. Nhóm chưa có notebook chung, chưa có bộ nguồn khóa theo phiên bản repo và chưa có người phụ trách. Vì vậy bước tra cứu vẫn là đọc tay.
- **A2 (nguyên nhân phụ, theo dõi tiếp):** chưa có tiêu chí xác minh, người xác minh và nơi ghi lỗi cho câu trả lời của AI. Không biết câu nào đủ tin, nên câu nào cũng phải đọc lại tài liệu gốc.

Nhóm không chọn giả thuyết "thành viên thiếu kỹ năng" vì vùng Con người chưa có dữ liệu. Khảo sát K1 sẽ cho biết có cần xét lại giả thuyết này không.

## 2. Bằng chứng và framework

**Bằng chứng, chốt ở commit `4afa5c0` ngày 12/12/2026:**

- **E1:** repo không có notebook chung nào của nhóm.
- **E2:** cùng một yêu cầu bị chia ra nhiều tệp. Ví dụ, "Khối A" xuất hiện trong 6 tệp đề và "baseline" trong 5 tệp.
- **E3:** chưa có tiêu chí đúng/sai và chưa có nhật ký lỗi.
- **E4:** chưa có baseline nào.

**K2:** nhóm chạy bộ 12 câu hỏi có đáp án đối chiếu trên notebook nạp 11 tệp đề. Kết quả **12/12 câu đạt mức (a)**: trả lời đúng và trích đúng tệp, kể cả 2 câu hỏi về điều đề không có.

Giới hạn của K2: các câu do nhóm tự soạn, phần lớn chỉ tra một ý trong một tệp. Mỗi câu hỏi một lần và chỉ một người chấm.

Theo quy tắc đọc K2 đặt trước khi đo, kết quả này hạ A2 xuống mức theo dõi. Can thiệp vì vậy tập trung vào A1.

**Framework đã thay đổi thiết kế thế nào:**

- **Readiness Check (A1):** mục tiêu đạt, nhưng điều kiện nền và khả năng duy trì chưa đạt. Vì vậy nhóm chỉ thử nhỏ ở W1, chưa mở W2.
- **Chuỗi kiểm soát tin cậy (A2):** khung này buộc nhóm đặt kiểm soát ở ba thời điểm. Trước khi AI xử lý: notebook chỉ chứa 11 tệp đề ở một commit. Khi có đầu ra: chỉ dùng câu có trích dẫn mở ra đúng đoạn nguồn. Sau khi dùng: ghi nhật ký lỗi và đưa câu đã sai vào bộ K2.

## 3. Can thiệp chính

| A# | Thay đổi tại bước nào | Owner | Điều kiện hoàn thành |
|---|---|---|---|
| A1 | W1, bước tra cứu: chuyển từ đọc tay từng tệp sang hỏi notebook chung chứa 11 tệp đề ở commit `4afa5c0`, có yêu cầu trích dẫn | TV1 (nguồn, quyền truy cập); TV3 (quy trình W1) | Notebook có mã commit và owner; ít nhất 10 ca W1 hợp lệ chạy hết quy trình |
| A2 | W1/W2, trước khi bàn giao: mở trích dẫn, so đoạn nguồn và chấm mức (a)/(b)/(c). Câu thiếu trích dẫn hoặc trích sai thì bị chặn và đọc tay. | TV2 (xác minh); TV3 (nhật ký lỗi); TV4 (theo dõi lỗi lặp) | Mọi câu trả lời được dùng đều có mức chấm và người xác minh; mọi lỗi có người xử lý và ngày đóng |

AI chỉ tạo bản nháp có trích dẫn. Người xác minh quyết định câu nào được đưa vào bài. Khi AI trả lời sai hoặc thiếu căn cứ, ca quay về đọc tài liệu gốc và chuyển cho TV2. Nếu sai do phiên bản nguồn, TV1 kiểm lại nguồn. W2 chỉ được thử khi W1 đạt luật Mở rộng.

## 4. Quyết định và căn cứ

Nhóm chọn **Sửa** theo bảng luật quyết định trong Khối B. Khối B có 5 chỉ số:

- **M1, cấp sản phẩm:** tỷ lệ câu trả lời AI đạt kiểm, chấm trên đầu ra thô.
- **M2:** thời gian trung vị của một ca W1.
- **M3:** tỷ lệ ca bị chặn hoặc chuyển thủ công.
- **M4:** số sự cố rủi ro.
- **M5:** tỷ lệ ca W1 chạy qua notebook chung đúng commit.

Hiện M1–M5 đều **Chưa đo** và chưa kỳ nào có đủ 10 ca hợp lệ. Vì vậy theo luật 2, nhóm chưa đủ bằng chứng để Tiếp tục. K2 đạt 12/12 mới là phép đo chẩn đoán trên bộ câu kiểm tra, không thay được M1 đo trên ca thật. Do đó nhóm không dùng K2 để kết luận công cụ hiệu quả hay tiết kiệm thời gian.

Các ngưỡng sau đã được cả nhóm thống nhất ngày 12/12/2026. Chúng sẽ làm đổi quyết định:

- **Dừng ngay:** nạp nguồn ngoài quyền hoặc dữ liệu nhạy cảm (M4 loại ii), dù chỉ 1 lần; hoặc đầu ra sai lọt vào bản đã chốt; hoặc M4 ≥ 2 trong một kỳ; hoặc không còn người QA.
- **Sửa:** M1 < 80%; hoặc M3 > 30%; hoặc M5 < 50% ở mốc 30 hoặc mốc 60; hoặc kỳ có dưới 10 ca hợp lệ.
- **Tiếp tục pilot ở W1:** M4 = 0, M1 ≥ 80%, M3 ≤ 30%, M5 ≥ 50% và có ít nhất 10 ca hợp lệ.
- **Mở rộng sang W2:** chỉ xét ở mốc 60 hoặc mốc 90. Cần đạt luật Tiếp tục trong 2 kỳ liên tiếp, kèm M1 ≥ 90%, M3 ≤ 20%, M5 ≥ 80% và M2 giảm ≥ 30% so với baseline làm tay.

Khi chỉ số trái chiều, nhóm ưu tiên **rủi ro và chất lượng hơn tốc độ**, theo thứ tự M4 > M1 > M3 > M5 > M2. Nếu ca làm nhanh hơn nhưng bị chặn hoặc phải làm lại nhiều hơn, nhóm xử lý theo M1 và M3, tức là Sửa, không mở rộng. Nếu đến mốc 90 chất lượng đạt mà M2 không giảm, nhóm trưởng xét Dừng vì công cụ không tạo giá trị cho W1.

## 5. Việc tiếp theo

| Việc | Người làm | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Chạy khảo sát K1, ghi theo vai trò, không ghi tên | TV2 | 12/12/2026 | Kết quả K1 trong dashboard. Nếu đa số đã có notebook mà vẫn đọc tay, viết lại A1. |
| Tạo notebook chung chứa 11 tệp đề ở commit `4afa5c0`, xác nhận quyền truy cập của từng thành viên | TV1 | 14/12/2026 | Tên notebook có mã commit; danh sách quyền truy cập đã xác nhận |
| Lập bảng "Nhật ký ca W1/W2" với đủ các trường như trong Khối B | TV3, TV4 hỗ trợ | 14/12/2026 | TV4 kiểm bảng có đủ trường để tính M1–M5 |
| Đo baseline M2: ghi 5 ca W1 làm tay | TV3 | 14–18/12/2026 | TV4 tính trung vị ngày 19/12/2026 |
| Chạy kỳ pilot đầu tiên ở W1, chấm mức (a)/(b)/(c) cho từng câu | TV3 vận hành; TV2 xác minh | 14–20/12/2026 | TV4 chốt M1, M3, M4, M5 vào thứ Hai 21/12/2026 và áp luật 1–3 |
| Rà sự cố M4 mỗi tuần | TV2 | Thứ Hai hằng tuần, hoặc ngay khi phát hiện | Nhật ký ca kèm lịch sử commit `report/` |
| Quyết định ở mốc 30 (chưa được Mở rộng) | Nhóm trưởng, TV4 trình số | 13/01/2027 | Luật 1–3 của Khối B. Xem lại các ngưỡng; nếu đổi ngưỡng phải ghi lý do và ngày. |

Quyết định chuyển sang **Tiếp tục pilot** khi một kỳ tuần đạt đủ luật 3. Quyết định chuyển sang **Dừng** ngay khi có sự cố thuộc luật 1.

## Khai báo sử dụng AI

- **Gemini Notebook:** đây là công cụ được đánh giá trong bài, dùng để chạy K2. Nhóm chấm từng câu trả lời bằng cách so với đáp án soạn sẵn từ tài liệu đề và mở từng trích dẫn để kiểm tệp, đoạn nguồn. Nhóm không đưa câu trả lời của notebook vào bài khi chưa đối chiếu.
- **Claude (Claude Code):** dùng để soạn nháp Khối B (chỉ số, liên kết A# → M#, luật quyết định, mốc), soạn lại memo này và rà hồ sơ theo rubric và hướng dẫn nộp. Nhóm giữ cấu trúc chỉ số và luật. Các ngưỡng do cả nhóm duyệt và thống nhất ngày 12/12/2026. Nhóm kiểm lại bằng cách đối chiếu từng mã A#, M#, ngưỡng và ngày giữa memo, dashboard và tài liệu đề. Mọi số trong bài đều do nhóm tự đo (K2) hoặc được ghi Chưa đo. AI không tạo dữ liệu, log hay kết quả pilot nào.

# Dashboard Hành Động v2
## Phạm vi

### 1. Chốt một công cụ, một nhóm người dùng

**Công cụ AI:** Gemini Notebook, trước đây là NotebookLM. Tôi chọn chức năng hỏi đáp và tổng hợp thông tin từ tài liệu nguồn, có trích dẫn để kiểm tra. Công cụ được đề xuất để hỗ trợ đọc đề bài, tra cứu tiêu chí và kiểm tra nội dung báo cáo. [Thông tin chính thức của Google](https://workspace.google.com/intl/en_us/products/gemini-notebook/).

**Nhóm người dùng chính:** Thành viên nhóm F88 phụ trách tổng hợp bài Day26. Tôi đảm nhận việc khóa phạm vi và viết memo quyết định. Việc lựa chọn công cụ là đề xuất của tôi, chưa phải xác nhận cả nhóm đã sử dụng.

**Mục tiêu công việc:** Xác định đúng yêu cầu và hoàn thiện nội dung báo cáo có thể đối chiếu với tài liệu đề bài. Kết quả được bàn giao cho nhóm trưởng để tổng hợp và kiểm tra trước khi nộp.

**Trách nhiệm:** Tôi kiểm tra phần phạm vi và memo. Các thành viên phụ trách chẩn đoán, workflow và đo lường xác nhận nội dung thuộc phần mình. Nhóm trưởng quyết định phiên bản nộp. Tôi chỉ chọn tài liệu có quyền sử dụng và chuyển nội dung chưa có căn cứ về người phụ trách để kiểm tra.

### 2. Chọn 2–4 workflow liên quan

Hai workflow dưới đây được xác định từ yêu cầu bài Day26. Chưa có quan sát thao tác thực tế của các thành viên khi dùng Gemini Notebook.

| Trường | W1 — Tra cứu yêu cầu bài làm | W2 — Kiểm tra tính nhất quán của báo cáo |
|---|---|---|
| Mã và tên | W1 — Tra cứu yêu cầu bài làm. | W2 — Kiểm tra tính nhất quán của báo cáo. |
| Điểm bắt đầu | Tôi nhận nhiệm vụ chuẩn bị phần phạm vi và memo. | Tôi nhận các phần nội dung do thành viên bàn giao. |
| Đầu vào | `README.md`, hướng dẫn trong `docs/`, `RUBRIC.md` và `SUBMISSION.md`. Chỉ dùng tài liệu có quyền sử dụng. | Bản dashboard, memo và tài liệu yêu cầu của đề bài. Chỉ dùng nội dung được phép chia sẻ. |
| Các bước chính hiện tại | Theo yêu cầu của đề: đọc tài liệu; đối chiếu hướng dẫn và rubric; xác định nội dung cần hoàn thành; trao đổi với người phụ trách. Chưa có kết quả thực hiện bằng Gemini Notebook. | Theo yêu cầu của đề: đối chiếu phạm vi, nguyên nhân, can thiệp, chỉ số và quyết định; đánh dấu nội dung thiếu hoặc mâu thuẫn; gửi người phụ trách xác nhận. Chưa có quan sát thực tế với bản báo cáo đầy đủ. |
| Đầu ra và điểm kết thúc | Danh sách yêu cầu cho phần việc của tôi, có vị trí tài liệu để kiểm tra. Hoàn thành khi yêu cầu đã được đối chiếu với đề và rubric, rồi bàn giao cho nhóm trưởng. | Bản tổng hợp các điểm cần sửa. Hoàn thành khi người phụ trách xác nhận nội dung và nhóm trưởng nhận bản đã rà soát. |
| Ngoài phạm vi | Suy đoán yêu cầu không có trong đề; tự tạo bằng chứng về hoạt động của nhóm. | Tự xác nhận số liệu chưa đo; thay người phụ trách phê duyệt chuyên môn; tự nộp bài khi chưa được nhóm trưởng phân công. |

### 3. Viết một triệu chứng quan sát được

Ở bước chuẩn bị phần phạm vi và memo, yêu cầu tôi cần đối chiếu nằm trong nhiều tài liệu: [hướng dẫn khóa phạm vi](../docs/02-khoa-pham-vi.md), [hướng dẫn memo](../docs/06-memo-va-nop-bai.md), [rubric](../RUBRIC.md) và [hướng dẫn nộp](../SUBMISSION.md). Khi bắt đầu soạn phần Người 1, thư mục `report/` chỉ có hướng dẫn, chưa có dashboard và memo để kiểm tra tính nhất quán.

Đây là hiện trạng chuẩn bị bài, chưa phải bằng chứng cho thấy Gemini Notebook hoạt động kém hoặc nhóm chưa hình thành thói quen sử dụng. Tôi chưa có số đo về thời gian tra cứu, số yêu cầu bị bỏ sót hoặc số lần sửa báo cáo. Chưa đủ căn cứ để xác định đây là vấn đề adoption của công cụ.

**Đơn vị quan sát:** Một yêu cầu công việc có đầu vào và đầu ra riêng, thuộc W1 hoặc W2.

**Quy tắc tính:** Các lần hỏi bổ sung hoặc sửa cùng một đầu ra thuộc cùng một ca. Không tính câu hỏi ngoài bài Day26. Với W2, chỉ đưa vào quan sát khi đã có bản nội dung để kiểm tra.

**Cách kiểm tra:** Tôi sẽ ghi thời điểm nhận việc, thời điểm hoàn thành, tài liệu được đối chiếu, lỗi phát hiện và kết quả xác nhận của người phụ trách. Việc ghi nhận bắt đầu từ ca thực tế đầu tiên sau khi nhóm thống nhất phạm vi thử nghiệm. Baseline hiện tại: **Chưa đo**.

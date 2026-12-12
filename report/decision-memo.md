# Memo quyết định

**Sửa — Tôi đề xuất hoàn thiện điều kiện thử nghiệm Gemini Notebook trước khi quyết định sử dụng trong quy trình tổng hợp báo cáo Day26 của nhóm F88. Đây là đề xuất có điều kiện, chưa phải kết luận từ kết quả pilot.**

## 1. Triệu chứng và nguyên nhân

Cần đối chiếu nhiều tài liệu để chuẩn bị phần phạm vi và memo. Khi bắt đầu soạn phần Người 1, repo chưa có dashboard và memo để kiểm tra xuyên suốt. Phạm vi gồm W1 — Tra cứu yêu cầu bài làm và W2 — Kiểm tra tính nhất quán của báo cáo, được mô tả trong [dashboard](dashboard-v2.md).

Chưa có đủ bằng chứng để xác định nguyên nhân gốc hoặc kết luận việc sử dụng công cụ giúp giảm công việc. Tôi sẽ đối chiếu chẩn đoán của Người 2 trước khi chốt nguyên nhân trong memo.

## 2. Bằng chứng và framework

Căn cứ hiện có là tài liệu đề bài và trạng thái nội dung trong repo khi bắt đầu soạn phần Người 1. Các tài liệu này xác định yêu cầu phải đáp ứng, nhưng không chứng minh hiệu quả sử dụng công cụ. Chưa có log sử dụng, phỏng vấn hoặc kết quả đo Gemini Notebook của nhóm.

Đề xuất dùng **Readiness Check** để kiểm tra mục tiêu, nguồn tài liệu và người chịu trách nhiệm xác minh. Kết quả kiểm tra sẽ quyết định có đủ điều kiện thử nghiệm hay cần bổ sung trước. Đây là lựa chọn đề xuất, chưa phải kết quả áp dụng framework.

## 3. Can thiệp chính

Đề xuất thử Gemini Notebook ở W1 để tra cứu yêu cầu từ bộ tài liệu đã chọn. Mỗi câu trả lời được sử dụng phải được tôi đối chiếu với nguồn trước khi đưa vào báo cáo.

Với W2, chỉ thử khi đã có bản dashboard và memo đủ các phần cần đối chiếu. Nội dung thiếu căn cứ hoặc mâu thuẫn được chuyển lại cho thành viên phụ trách. Khi công cụ trả lời sai hoặc không đủ căn cứ, tôi đọc trực tiếp tài liệu và kiểm tra thủ công. Chỉ coi một ca hoàn thành khi đầu ra đã được người phụ trách kiểm tra và bàn giao cho nhóm trưởng.

Can thiệp này là đề xuất ban đầu. Điều chỉnh theo nguyên nhân có bằng chứng trong Khối A trước khi chốt bản nộp.

## 4. Quyết định và căn cứ

Giữ quyết định **Sửa** ở giai đoạn chuẩn bị vì chưa có baseline, kết quả thử nghiệm và ngưỡng đo được nhóm xác nhận. Khối A và Khối B chưa hoàn thiện nên chưa có mã nguyên nhân hoặc chỉ số để làm căn cứ kết luận hiệu quả.

Chỉ chuyển sang **Tiếp tục thử nghiệm** khi đã xác định nguồn được phép dùng, người kiểm tra và cách ghi nhận kết quả. Nếu đầu ra không kiểm chứng được, tôi yêu cầu sửa trước khi sử dụng. Nếu phát hiện tài liệu không được phép chia sẻ, tôi dừng xử lý tài liệu đó bằng công cụ và tiếp tục kiểm tra thủ công.

Tôi sẽ kiểm lại quyết định tại mốc hoàn thiện dashboard v2 theo kế hoạch lab và trước ca thử nghiệm đầu tiên. Chưa có căn cứ để kết luận công cụ tiết kiệm thời gian hoặc đề xuất mở rộng. Khi có kết quả đo, chất lượng và quyền sử dụng dữ liệu được ưu tiên hơn tốc độ xử lý.
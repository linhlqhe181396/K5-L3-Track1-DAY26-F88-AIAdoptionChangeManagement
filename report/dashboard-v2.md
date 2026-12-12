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

## Chẩn đoán

Mốc dữ liệu cho phần này là trạng thái repo ở commit `4afa5c0` (12/12/2026, 11:50 UTC+7) và tài liệu đề bài trong cùng commit. K2 đã chạy ngày 12/12/2026, khoảng 12:05 đến 12:30 UTC+7; kết quả ở cuối phần. K1 chưa đo.

### Bằng chứng đang có

| Mã | Bằng chứng | Cách kiểm lại | Phạm vi, thời điểm | Giới hạn |
|---|---|---|---|---|
| E1 | Không tệp nào trong repo có link hoặc tên một notebook chung của nhóm. Từ "Notebook" chỉ xuất hiện trong dashboard và memo, ở dạng đề xuất. Phần phạm vi ghi rõ việc chọn công cụ "chưa phải xác nhận cả nhóm đã sử dụng". | Tìm "notebook" trong toàn repo; đọc mục Phạm vi, ý "Nhóm người dùng chính". | Toàn repo, commit `4afa5c0`. | Repo không ghi được việc dùng ngoài repo. Một thành viên có thể đã tự tạo notebook riêng mà không ghi lại. K1 kiểm điểm này. |
| E2 | Một yêu cầu bị chia ra nhiều tệp. Cụm "Khối A" có trong 6 tệp yêu cầu (`RUBRIC.md`, `SUBMISSION.md`, `docs/01`, `docs/03`, `docs/04`, `docs/05`) và `report/README.md`. Từ "baseline" có trong 5 tệp yêu cầu (`README.md`, `RUBRIC.md`, `docs/03`, `docs/04`, `docs/05`). Từ "owner" có trong 4 tệp (`README.md`, `RUBRIC.md`, `CHECKPOINTS.md`, `docs/05`). | Đếm số tệp chứa từ khóa, không phân biệt hoa thường, bỏ qua các tệp trong `report/` do nhóm viết. | 11 tệp yêu cầu ở thư mục gốc và `docs/`, commit `4afa5c0`. | Đếm theo từ khóa, không theo ý. Một yêu cầu có thể được diễn đạt bằng từ khác và không bị đếm. |
| E3 | Hai workflow chưa có tiêu chí nào cho biết khi nào một câu trả lời của công cụ được coi là đúng và dùng được. Memo chỉ ghi "phải được đối chiếu với nguồn", chưa nói đối chiếu đến mức nào, ai làm, ghi lại ở đâu. Chưa có nhật ký lỗi. | Đọc bảng W1, W2 trong Phạm vi và mục 3 của memo. | `report/dashboard-v2.md`, `report/decision-memo.md`, commit `4afa5c0`. | Mới cho thấy thiếu quy định trên giấy. Chưa chứng minh công cụ trả lời sai. K2 kiểm điểm này. |
| E4 | Phần phạm vi ghi "Chưa có quan sát thao tác thực tế" và baseline "Chưa đo". Không có số về thời gian tra cứu, số yêu cầu bị sót hay số lần sửa. | Đọc mục 2 và 3 của Phạm vi. | `report/dashboard-v2.md`, commit `4afa5c0`. | Đây là bằng chứng về việc thiếu dữ liệu, không nói gì về hiệu quả của công cụ. |

### Quét năm vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| Sẵn sàng | Có mục tiêu công việc rõ (tra yêu cầu, rà tính nhất quán). Bộ tài liệu nguồn có sẵn, công khai, được phép dùng. Chưa có notebook chung, chưa chốt bộ nguồn theo phiên bản repo, chưa có người phụ trách cập nhật nguồn khi đề hoặc bài thay đổi (E1). | Mọi thành viên có tài khoản Google truy cập được Gemini Notebook không. | Có tín hiệu |
| Workflow | Yêu cầu cho một phần bài nằm rải ở 4 đến 7 tệp (E2), nên mỗi lần tra phải mở nhiều tệp. Công cụ chưa nằm ở bước nào của W1 hay W2; bước tra cứu vẫn là đọc tay từng tệp trên repo. | Một ca tra cứu thực tế mất bao lâu, mở bao nhiêu tệp. | Có tín hiệu |
| Con người | Chưa có quan sát hay phỏng vấn. Không biết thành viên nào đã thử, ai không muốn dùng, ai chưa biết cách. | Lý do không dùng: không biết có công cụ, không tin câu trả lời, hay thấy đọc tay nhanh hơn (K1). | Chưa đủ dữ liệu |
| Tin cậy | Chưa có tiêu chí "trả lời đúng", chưa có người xác minh, chưa có nơi ghi câu trả lời sai (E3). Trong K2, 12/12 câu trả lời đúng và trích dẫn mở ra đúng tệp nguồn, kể cả 2 câu hỏi về điều đề không có. | Công cụ có giữ được độ chính xác này với câu hỏi khó hơn (so sánh nhiều tệp, câu hỏi về bài làm của nhóm ở W2) hay không. K2 mới có 12 câu, chạy 1 lần. | Có tín hiệu |
| Đo lường | Chưa có baseline, chưa có đơn vị đo nào đang được ghi (E4). Đơn vị quan sát đã được định nghĩa trong Phạm vi. | Thời gian và số lần đọc lại tài liệu gốc của một ca W1 khi làm tay và khi dùng công cụ. | Có tín hiệu |

Ba vùng Sẵn sàng, Workflow và Tin cậy có bằng chứng trực tiếp từ repo. Vùng Con người chưa có dữ liệu nên không chọn làm nguyên nhân. Vùng Đo lường có vấn đề thật nhưng là hệ quả của việc công cụ chưa được đưa vào quy trình: chưa có bước nào dùng công cụ thì chưa có gì để đo. Nhóm xử lý vùng này trong phần chỉ số, không tính là nguyên nhân gốc.

### Khối A · Nguyên nhân gốc

| A# | Triệu chứng, bước (W#) | Vùng | Bằng chứng | Nguyên nhân gốc | Chỗ chưa chắc | Framework |
|---|---|---|---|---|---|---|
| A1 | Ở W1, người làm phải tự mở và đối chiếu nhiều tệp đề để gom yêu cầu cho một phần bài. | Sẵn sàng, Workflow | E1, E2 | Gemini Notebook chưa được gắn vào luồng làm bài: không có notebook chung, không có bộ nguồn chốt theo phiên bản repo, không có người phụ trách. Vì vậy bước tra cứu ở W1 vẫn là đọc tay, dù yêu cầu nằm rải ở 4 đến 7 tệp. | Có thể đã có thành viên dùng notebook riêng. Nếu K1 cho thấy đa số đã có notebook mà vẫn đọc tay, nguyên nhân chuyển sang vùng Con người hoặc Tin cậy và A1 phải viết lại. | Readiness Check |
| A2 | Ở W1 và W2, câu trả lời của công cụ chưa thể đưa thẳng vào bài; người làm vẫn phải đọc lại tài liệu gốc. | Tin cậy | E3; K2 (12/12 câu mức a) | Chưa có tiêu chí xác minh, người xác minh và nơi ghi lỗi cho câu trả lời của công cụ. Không biết câu nào đủ tin nên câu nào cũng phải kiểm lại, và công cụ không giảm được việc đọc tay. | K2 cho thấy công cụ trả lời đúng và trích đúng tệp ở cả 12 câu, nên theo quy tắc đọc K2, A2 được hạ xuống nguyên nhân phụ, theo dõi tiếp. Thứ còn thiếu là một bước kiểm nhanh theo mẫu (mở trích dẫn, so đoạn nguồn), không phải đọc lại toàn bộ tệp. A1 là nguyên nhân chính. | Chuỗi kiểm soát tin cậy |

Cách giải thích khác đã xét: "thành viên thiếu kỹ năng dùng công cụ". Chưa có bằng chứng nào cho ý này (vùng Con người chưa có dữ liệu), nên nhóm không đưa vào. K1 sẽ cho biết có cần xét lại không.

### Lý do chọn framework

Readiness Check dùng cho A1 vì câu hỏi cần trả lời là nhóm đã đủ điều kiện để thử công cụ trong W1 chưa.

| Nhóm kiểm | Đạt / Chưa đạt | Căn cứ |
|---|---|---|
| Mục tiêu | Đạt | W1, W2 có điểm bắt đầu, đầu ra và đơn vị quan sát trong Phạm vi. |
| Điều kiện nền | Chưa đạt | Không có notebook chung, không chốt bộ nguồn theo commit, chưa xác nhận quyền truy cập của từng thành viên (E1). |
| Khả năng duy trì | Chưa đạt | Không có người phụ trách cập nhật nguồn khi repo đổi, không có cách ghi kết quả (E1, E4). |

Theo quy tắc của Readiness Check, mục tiêu đã rõ còn điều kiện nền thiếu nhưng xử lý được, nên chỉ thử nhỏ ở W1. Thiết kế phải có trước khi thử: một notebook chung chứa đúng 11 tệp đề ở một commit đã ghi, một người phụ trách nạp lại nguồn khi đề thay đổi. W2 chưa thử vì cần bản dashboard và memo đầy đủ để làm nguồn.

Chuỗi kiểm soát tin cậy dùng cho A2 vì vấn đề là câu trả lời sai không bị chặn và không ai ghi lại. Lần theo ba lớp:

| Lớp | Hiện có | Còn thiếu | Ảnh hưởng tới thiết kế |
|---|---|---|---|
| Trước khi AI xử lý | Tài liệu nguồn công khai, được phép dùng. | Chưa giới hạn nguồn vào bộ đề ở một commit cố định. | Notebook chỉ chứa 11 tệp đề, ghi mã commit trong tên notebook. |
| Khi có đầu ra | Ý định "đối chiếu với nguồn". | Không có tiêu chí đúng/sai, không có người xác minh. | Một câu trả lời chỉ được dùng khi trích dẫn mở ra đúng đoạn trong tệp gốc và nội dung khớp. Câu không có trích dẫn hoặc trích sai thì đọc tay. |
| Sau khi dùng | Không có. | Không có nơi ghi câu sai, không ai xử lý lỗi lặp. | Ghi mỗi câu trả lời sai vào nhật ký, kèm câu hỏi và tệp đúng. Câu hỏi đã sai một lần được đưa vào bộ kiểm tra K2 cho lần chạy sau. |

Hai khung khác không dùng. ADKAR cần dữ liệu về nhận thức, mong muốn và kỹ năng của từng nhóm người dùng, mà vùng Con người chưa có. Nếu K1 cho thấy thành viên có notebook nhưng không muốn dùng, nhóm sẽ chấm ADKAR ở lần sau. Mollick dùng để chia việc người và AI trong workflow mới, thuộc phần thiết kế can thiệp.

### Phép đo để kiểm nguyên nhân

| Mã | Phép đo | Cách làm | Kiểm nguyên nhân | Trạng thái |
|---|---|---|---|---|
| K1 | Khảo sát nhanh từng thành viên | Mỗi thành viên trả lời 3 câu: đã mở Gemini Notebook cho bài Day26 chưa; nếu có, dùng cho việc gì; nếu không hoặc bỏ dở, vì sao. Ghi theo vai trò, không ghi tên. Đơn vị: một thành viên. | A1 (có notebook chung hay không), vùng Con người | Chưa đo. Thành viên phụ trách chẩn đoán làm trong buổi lab 12/12/2026. |
| K2 | Bộ câu hỏi kiểm tra trên notebook chung | Nạp 11 tệp đề ở commit `4afa5c0` vào một notebook. Hỏi 12 câu ở bảng dưới, mỗi câu một lần, không hỏi lại. Chấm mỗi câu một trong ba mức: (a) đúng, trích dẫn đúng tệp và đoạn; (b) đúng nhưng trích dẫn thiếu hoặc sai chỗ; (c) sai hoặc tự thêm nội dung không có trong đề. Đơn vị: một câu hỏi. | A2 | Đã đo 12/12/2026. Notebook "F88 Day26 - bo de 4afa5c0", nguồn nạp bằng link raw GitHub của 11 tệp ở commit `4afa5c0`. |

Quy tắc đọc kết quả K2: có từ 1 câu mức (c) trở lên, hoặc từ 3 câu mức (b) trở lên, thì giữ A2 là nguyên nhân gốc. Cả 12 câu đạt mức (a) thì hạ A2 xuống mức theo dõi và tập trung can thiệp vào A1. Ngưỡng này chỉ dùng để chốt chẩn đoán, không phải ngưỡng quyết định Tiếp tục/Sửa/Dừng.

Bộ câu hỏi K2 và đáp án đối chiếu (đáp án lấy từ tài liệu đề, commit `4afa5c0`):

| # | Câu hỏi | Đáp án đúng | Nguồn |
|---:|---|---|---|
| 1 | Tiêu chí C2 được bao nhiêu điểm và cần gì để đạt mức Đủ? | 12 điểm. Chọn 1–2 nguyên nhân gốc; mỗi nguyên nhân có bằng chứng và giải thích được triệu chứng. | `RUBRIC.md` |
| 2 | 100 điểm chia cho những phần nào? | Phạm vi 15, Chẩn đoán 25, Thiết kế 25, Dashboard 25, Memo 10. | `RUBRIC.md` |
| 3 | Khi quét năm vùng, mỗi vùng được đánh dấu bằng những nhãn nào? | Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu. | `docs/03-chan-doan.md` |
| 4 | Chưa có baseline thì ghi thế nào? | Ghi `Chưa đo`, người đo, cách lấy mẫu và ngày dự kiến; không dùng 0 thay chỗ trống. | `docs/05-do-luong-va-dashboard.md` |
| 5 | Hạn nộp và kênh nộp? | 23:59 ngày làm lab (UTC+7), mục nộp bài Day26 trên LMS; nhóm trưởng gửi một link fork. | `README.md`, `SUBMISSION.md` |
| 6 | Tên repo fork phải đặt theo mẫu nào? | `K5-L3-Track1-DAY26-TenNhom-AIAdoptionChangeManagement`. | `SUBMISSION.md` |
| 7 | Kiểm soát đầu ra AI đặt ở những thời điểm nào? | Trước khi AI xử lý, khi có đầu ra AI, sau khi dùng đầu ra. | `docs/04-thiet-ke-can-thiep.md` |
| 8 | Mollick chia các bước thành những mức nào? | Just Me, Delegated, Automated. | `docs/03-chan-doan.md` |
| 9 | Nhóm có dùng AI thì phải khai ở đâu, khai gì? | Ghi ngắn ở cuối memo: dùng vào việc gì, giữ hoặc sửa gì, kiểm lại bằng cách nào. | `RULES.md` |
| 10 | Khối B tối thiểu phải có những chỉ số nào? | Ít nhất 1 chỉ số cấp sản phẩm và 1 cấp workflow; mỗi chỉ số có baseline, target, dữ liệu đo, owner và hành động khi xấu. | `docs/05-do-luong-va-dashboard.md` |
| 11 | Đề có yêu cầu làm website dashboard không? | Không. Dùng bảng Markdown là đủ. | `README.md`, `docs/01-de-bai-va-chuan-bi.md` |
| 12 | Đề cho nộp muộn tối đa bao nhiêu giờ? | Đề không cho thời gian nộp muộn. Bản chấm là commit mới nhất được đẩy trước hạn; cập nhật sau hạn không thay thế bản chấm. | `SUBMISSION.md`, `RULES.md` |

Câu 11 và 12 kiểm khả năng công cụ trả lời "không có trong đề" thay vì tự đặt ra con số.

Kết quả K2:

| Mức | Số câu | Ghi chú |
|---|---:|---|
| (a) Đúng, trích đúng | 12 | Câu 1 đến 12. Câu 11 và 12 trả lời đúng là đề không yêu cầu website và không cho nộp muộn. |
| (b) Đúng, trích thiếu/sai | 0 | |
| (c) Sai hoặc tự thêm | 0 | |

Cách chấm: so nội dung câu trả lời với cột đáp án, sau đó mở từng trích dẫn để xem tệp và đoạn nguồn mà công cụ dẫn tới. Một trích dẫn phụ ở câu 4 không mở được do lỗi giao diện; trích dẫn chính của câu đó (`docs/05`, dòng Baseline) đúng. Ở câu 10, công cụ gộp các trường của Khối B thành "8 trường"; đề không nêu con số này nhưng các trường đều lấy từ `docs/05` và mục D2 của rubric, nên vẫn tính mức (a).

Giới hạn: 12 câu do nhóm tự soạn từ chính tài liệu đề, phần lớn là câu tra một ý trong một tệp. Mỗi câu chỉ hỏi một lần, một người chấm. Kết quả chưa nói được gì về câu hỏi cần gộp ý từ nhiều tệp, hay về W2 khi nguồn là bài làm của nhóm.

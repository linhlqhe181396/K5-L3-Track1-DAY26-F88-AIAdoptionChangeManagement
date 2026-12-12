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

## Thiết kế can thiệp

### Nối nguyên nhân với thay đổi

| Mã | Nguyên nhân cần xử lý | Thay đổi chính tại bước nào | Người thực hiện và owner | Điều kiện hoàn thành | Chỉ số TV4 tiếp nhận |
|---|---|---|---|---|---|
| A1 | Gemini Notebook chưa được gắn vào luồng làm bài; chưa có notebook chung, bộ nguồn theo commit và người vận hành. | **W1 · Từ bước tra cứu thủ công sang bước tra cứu có nguồn:** TV1 khóa một bộ 11 tệp đề ở commit `4afa5c0`; TV3 tạo notebook chung, chuyển câu hỏi gắn nhãn yêu cầu và ghi nhận baseline; TV3 tiếp tục dùng cách cũ nếu thiếu điều kiện nền. | TV1 là owner phạm vi và nguồn; TV3 là owner quy trình W1/W2; TV2 xác nhận nguyên nhân và kết quả QA; nhóm trưởng phê duyệt mở rộng. | Notebook chỉ chứa tài liệu được phép dùng; có mã commit, owner cập nhật nguồn, và ít nhất một ca chuẩn đã chạy hết quy trình không phải chỉ chạy thử câu hỏi rời rạc. | M5, M2, M1 (xem Khối B). |
| A2 | Chưa có tiêu chí xác minh, người xác minh và nơi ghi lỗi cho đầu ra AI. | **W1/W2 · Trước khi chuyển đầu ra sang người phụ trách:** bắt buộc mở trích dẫn và đối chiếu đoạn nguồn; chỉ đầu ra đã xác minh mới được đưa vào dashboard/memo. TV2 là người xác minh chuyên môn; TV3 ghi lỗi và theo dõi các câu đã sai. | TV2 xác nhận chất lượng và trích dẫn; TV3 ghi nhận, chuyển ca ngoài phạm vi cho TV1/TV2; TV4 ghi chỉ số và xử lý mẫu số nếu có. | Không còn đầu ra "nghe hợp lý nhưng không truy về được nguồn"; mọi lỗi có câu hỏi, nguồn đúng, người xử lý và thời điểm xử lý. | M1, M3, M4 (xem Khối B). |

Các ý “đào tạo thêm” và “tối ưu AI” không được tính là can thiệp chính. Chúng chỉ được xem là hỗ trợ sau khi đã có notebook, nguồn theo commit, owner và quy tắc xác minh.

### AS-IS / TO-BE

| W# | Cùng tình huống | AS-IS · trước can thiệp | TO-BE · sau can thiệp | Người và AI; điểm chuyển |
|---|---|---|---|---|
| W1 · Tra cứu yêu cầu bài làm | Thành viên nhận một yêu cầu công việc và cần liệt kê tiêu chí, điểm, tệp nguồn. | TV3 mở nhiều tệp theo cách thủ công, đối chiếu và ghi câu hỏi/đầu ra. Không có notebook chung hoặc quy tắc xác minh; phiếu hoàn thành khi thấy tài liệu cần dùng. | TV1 giữ bộ nguồn cố định ở commit `4afa5c0`. TV3 đặt câu hỏi vào notebook, yêu cầu trích dẫn. Notebook làm **nháp và đề xuất trả lời**. TV2 đối chiếu đoạn nguồn, từ chối câu không có trích dẫn hoặc trích sai. TV3 ghi đầu ra đã xác minh và bàn giao cho TV1/nhóm trưởng. | **Just Me:** TV1 khóa nguồn; TV2 chốt bằng chứng; nhóm trưởng quyết định mở rộng. **Delegated:** AI tạo nháp có trích dẫn; TV2/TV3 xác minh. Kết thúc khi yêu cầu đã có câu trả lời, nguồn đúng và tên người xác minh. |
| W2 · Kiểm tra tính nhất quán của báo cáo | TV1/TV3 nhận bản dashboard hoặc memo và cần đối chiếu phạm vi, nguyên nhân, can thiệp, chỉ số, quyết định. | Thành viên tự đọc nhiều phần và gửi ý cần sửa qua từng người. Không có bước kiểm máy, không có mẫu câu hỏi chung, không xác định ai chốt mâu thuẫn. | Chỉ chạy sau khi TV1/TV2 đã có bản dashboard/memo để kiểm. TV3 nạp bản nội dung vào notebook cùng bộ nguồn; AI tạo danh sách điểm cần đối chiếu. TV2 kiểm từng điểm, TV1 xác nhận phạm vi/triệu chứng/memo, TV3 ghi điểm sửa và owner từng mục. Nhóm trưởng nhận bản đã rà soát. | **Just Me:** thành viên chủ trì phần chuyên môn xác nhận đúng/sai. **Delegated:** AI soát khả năng mâu thuẫn và gợi ý câu hỏi. AI không thay thế việc người phê duyệt. Kết thúc khi mọi điểm chưa chắc có người nhận và bản dashboard/memo nhất quán. |

### Quy tắc ca và bàn giao

| Loại ca | Hành động ở đầu | Điều kiện chuyển bàn giao | Người nhận và thời hạn | Đường lui |
|---|---|---|---|---|
| Ca chuẩn | TV1 xác nhận có phạm vi và bộ nguồn đúng phiên bản; TV3 chạy W1 hoặc W2. | Đầu ra AI có trích dẫn đúng, không mâu thuẫn với nguồn, nội dung thuộc phạm vi. | TV2 xác minh trong cùng ca làm việc hoặc không quá 1 ngày làm việc; TV3 ghi kết quả và bàn giao cho người nhận chính. | Nếu trích dẫn không mở được, TV3 đọc tài liệu gốc. Nếu vẫn không chắc, chuyển TV2, không dùng câu AI làm kết luận. |
| Thiếu dữ liệu hoặc nguồn chưa được phép dùng | TV1 kiểm quyền/phiên bản; TV3 không hỏi suy đoán về yêu cầu chưa có trong nguồn. | Không đủ dữ liệu để xác minh, hoặc nguồn ngoài bộ đề không được phép chia sẻ. | TV1 quyết định có bổ sung nguồn trong vòng 1 ngày làm việc; TV2 xác nhận chuyên môn nếu là bối cảnh bài làm. | Dùng cách làm thủ công; đánh dấu `Chưa đo`/`Chưa chắc`; không tạo số hoặc kết luận thay bằng 0/điều đã đoán. |
| AI trả sai hoặc trả lời hợp lý nhưng không căn cứ | TV2 hoặc người nhận phát hiện sai/trích sai; TV3 dừng dùng đầu ra đó. | Thể hiện sai cốt lõi, trích dẫn sai, bỏ nguồn đối chứng hoặc mở rộng yêu cầu ngoài đề. | TV3 ghi lỗi, chuyển TV2 xử lý/người phụ trách sửa; TV1 kiểm nguồn nếu sai do phiên bản. | Hệ thống quay về đọc tài liệu gốc; TV3 loại câu đã sai khỏi nguồn trả lời và TV4 theo dõi lỗi lặp. Nếu sai có rủi ro an toàn/phạm vi hoặc lặp lại, TV4 đề xuất tạm dừng pilot cho TV2/nhóm trưởng quyết định. |

### Kiểm soát trước – trong – sau AI

| Thời điểm | Kiểm soát cần có | Người chịu trách nhiệm | Dấu hiệu theo dõi và xử lý |
|---|---|---|---|
| Trước khi AI xử lý | Chỉ dùng notebook chứa tài liệu đã được phép; ghi mã commit, phiên bản và owner cập nhật. Chặn câu hỏi yêu cầu dữ liệu ngoài phạm vi, dữ liệu nhạy cảm hoặc nguồn chưa khóa. | TV1 khóa phạm vi và nguồn; TV3 kiểm notebook trước ca. | Thiếu nguồn hoặc sai phiên bản thì không chạy AI; TV1 bổ sung hoặc TV3 dùng tài liệu gốc. |
| Khi có đầu ra AI | AI chỉ được dùng để tạo nháp. Mỗi yêu cầu phải có trích dẫn mở được. Người xác minh mở đoạn nguồn, kiểm đúng nội dung và đánh dấu `Đạt`/`Chưa đạt`/`Ngoài phạm vi`. | TV2 xác minh chuyên môn; TV3 thực hiện quy trình kiểm và ghi log. | Trích thiếu/sai hoặc không có căn cứ là bị chặn. Không có câu được coi là đạt chỉ vì nội dung nghe hợp lý. |
| Sau khi dùng đầu ra | QA theo mẫu 12 câu cho chẩn đoán và mẫu 10% ca W1/W2 trong pilot. Ghi câu hỏi, đầu ra, nguồn đúng, mức lỗi, người xử lý và ngày đóng. | TV4 xây và theo dõi mẫu; TV2 đóng lỗi chuyên môn; TV3 đưa lỗi lặp vào quy trình sửa. | Nếu một lỗi chuyên môn lặp hai lần cùng loại, khóa luồng tạo đầu ra liên quan và quay về thủ công đến khi TV2 xác nhận sửa. Bảo toàn log tối thiểu, không lưu dữ liệu nhạy cảm. |

### Lộ trình 30–60–90 ngày

| Chặng | Việc phải hoàn thành | Owner và người hỗ trợ | Dữ liệu cần xem | Điều kiện qua mốc | Việc làm nếu không qua |
|---|---|---|---|---|---|
| Ngày 0–30 | Khóa bộ nguồn và notebook theo commit; xác nhận quyền truy cập; chốt quy tắc ca W1; đo baseline thực tế; chạy tối thiểu một ca chuẩn W1 và một ca thiếu dữ liệu. Cập nhật mẫu M1/M2 để TV4 hoàn thiện Khối B. | TV1 owner nguồn/phạm vi; TV3 owner thiết kế pilot; TV2 QA và xác minh nguyên nhân; TV4 owner đo lường. | K1 (sử dụng/không dùng), số ca, thời gian bắt đầu/kết thúc, lỗi trích dẫn, số đầu ra đúng sau người kiểm. | Notebook có nguồn đúng và người vận hành; ít nhất 10 ca W1 hợp lệ; M1/M2 có baseline, công thức và owner; không có ca sử dụng nguồn ngoài quyền. | Tiếp tục thử trong phạm vi W1; sửa nguồn/quyền/tiêu chí; chốt Dừng nếu không thể xác nhận nguồn được phép hoặc không có người kiểm tra. Không mở rộng W2. |
| Ngày 31–60 | Chạy pilot có đối chiếu trước/sau; thử ca AI sai nghe hợp lý; kiểm chất lượng đầu ra và hành vi theo luồng mới; hỗ trợ tại chỗ; ghi lỗi lặp. Chốt kết quả theo mẫu mà TV4 đặt trong Khối B. | TV3 điều phối ca; TV2 đóng QA và ngoại lệ; TV4 thu mẫu và đánh giá mốc; TV1 xử lý nguồn. | M1 đạt chuẩn, M2 phản ánh hiệu suất, tỷ lệ làm lại/ngoại lệ, K1, nhật ký lỗi và nguyên nhân chặn. | Không vượt ngưỡng rủi ro/chất lượng do TV4; nguồn và owner vẫn ổn; người dùng tuân theo tiêu chí xác minh; lỗi lặp đã có đường xử lý. | Thu hẹp về W1 hoặc quay về thủ công khi chất lượng/rủi ro xấu; sửa luồng trong 7 ngày và đo lại. Dừng nếu sai có nguy cơ nội dung sai cốt lõi lặp lại hoặc không còn người QA. |
| Ngày 61–90 | Đối chiếu chất lượng, năng suất và rủi ro với mục tiêu; chốt người vận hành; quyết định duy trì W1, thử W2 hay dừng. Nếu mở W2, chỉ chạy sau khi dashboard/memo đủ phần chuyên môn để kiểm. | Nhóm trưởng ra quyết định; TV1 sở hữu nguồn; TV2 chịu chất lượng; TV3 vận hành luồng; TV4 báo cáo mốc và đề xuất luật. | So sánh trước/sau đủ cùng quy tắc ca; K1, M1/M2/M3, lỗi phát sinh, số ca ngoại lệ và tần suất cập nhật nguồn. | Chỉ mở rộng khi chất lượng và rủi ro đạt trong ít nhất hai kỳ đo liên tiếp, có đủ người QA/owner, và mở rộng không làm vi phạm quyền dữ liệu. | Giữ pilot ở quy mô nhỏ và sửa; không mở W2 nếu W1 chưa ổn; dừng nếu chất lượng hoặc rủi ro vướng ngưỡng chặn dù tốc độ tốt. |

**Liên kết dự kiến cho TV4:** A1 cần ít nhất M1 và M2; A2 cần M1 và M3 phụ trợ. Khối B ở mục [Đo lường và quyết định](#đo-lường-và-quyết-định) đã hoàn thiện các mã này và bổ sung M4 (rủi ro), M5 (hành vi); liên kết chính thức xem bảng "Khối A · Tổng hợp và liên kết A# → M#".

## Đo lường và quyết định

**Trạng thái dữ liệu ngày 12/12/2026:** nhóm mới có một số tự đo: kết quả K2 (12/12 câu đạt mức a). Đây là phép đo để kiểm chẩn đoán, chạy trên bộ 12 câu nhóm tự soạn, không phải ca W1 thật. Mọi chỉ số pilot dưới đây đều đang ở trạng thái **Chưa đo**. Các ngưỡng là mục tiêu đặt trước khi đo, không phải kết quả đã xảy ra. Dashboard không dùng số liệu tham khảo hay số giả lập nào.

**Định nghĩa dùng chung cho mọi chỉ số:**

- **Ca hợp lệ:** một yêu cầu công việc thuộc W1 (hoặc W2 khi đã mở), theo đơn vị quan sát ở mục Phạm vi. Hỏi thêm hoặc sửa cùng một đầu ra vẫn tính là cùng ca. Không tính câu hỏi ngoài bài Day26 và câu hỏi chạy thử rời rạc.
- **Câu trả lời được kiểm:** một câu trả lời của notebook mà người làm định dùng trong ca, được TV2 hoặc TV3 chấm theo thang (a)/(b)/(c) của K2.
- **Ngày 0** = 14/12/2026. Mốc 30 = 13/01/2027, mốc 60 = 12/02/2027, mốc 90 = 14/03/2027. Kỳ đo thường lệ là **mỗi tuần**, TV4 chốt số vào thứ Hai.
- **Nguồn dữ liệu chung:** bảng "Nhật ký ca W1/W2" do TV3 ghi. Các trường: mã ca, W#, người làm (ghi vai trò, không ghi tên), thời điểm nhận, thời điểm người nhận chấp nhận, mã commit của notebook, có dùng notebook chung không, danh sách câu hỏi kèm mức (a)/(b)/(c), câu bị chặn, ca chuyển thủ công, người xác minh, bị trả lại hay không, mô tả lỗi. Không ghi dữ liệu cá nhân hay dữ liệu nhạy cảm vào nhật ký.
- **Cỡ mẫu tối thiểu:** dưới 10 ca hợp lệ (hoặc dưới 20 câu được kiểm với M1) thì kỳ đó ghi "Chưa đủ dữ liệu". Không tính tỷ lệ và không dùng để ra quyết định Tiếp tục. Mẫu số bằng 0 không được ghi là 0%.

### Khối B · Chỉ số

| M# | Cấp, tầng | Tên chỉ số | Công thức | Đơn vị, chiều tốt | Baseline hoặc kế hoạch đo | Target và ngưỡng | Nguồn dữ liệu | Kỳ đo | Owner | Hành động khi xấu |
|---|---|---|---|---|---|---|---|---|---|---|
| M1 | **Sản phẩm** · chất lượng/tin cậy | Tỷ lệ câu trả lời AI đạt kiểm | Số câu mức (a) ÷ tổng số câu được kiểm trong kỳ. Tính trên **đầu ra AI thô** trước khi người sửa. Đếm riêng số câu mức (c). | %, cao hơn là tốt | **Tham khảo do nhóm tự đo:** K2 đạt 12/12 = 100% trên bộ câu kiểm tra, 12/12/2026. **Baseline pilot: Chưa đo.** TV2 chấm từ ca W1 đầu tiên của tuần 14–20/12/2026. | Target ≥ 90% và không có câu (c) lặp lại. Vùng theo dõi: 80–90%. **Xấu:** < 80%, hoặc từ 2 câu (c) cùng loại trở lên trong một kỳ. | Nhật ký ca: cột câu hỏi và mức (a)/(b)/(c) | Hằng tuần; tổng hợp ở mốc 30/60/90 | TV4 đo; TV2 chịu trách nhiệm chất lượng | TV2 xem từng câu (b)/(c) và xếp loại lỗi theo nguồn, câu hỏi hoặc công cụ. TV1 kiểm commit nguồn. Loại câu hỏi đã sai được chuyển về đọc tay và thêm vào bộ K2. Nếu lỗi cùng loại lặp lại, khóa loại câu đó cho tới khi TV2 xác nhận đã sửa. |
| M2 | **Workflow** · năng suất | Thời gian trung vị của một ca W1 | Trung vị (thời điểm người nhận chấp nhận − thời điểm nhận việc) của các ca W1 hợp lệ trong kỳ. Ca bị trả lại thì cộng thời gian sửa vào chính ca đó. So với baseline thủ công theo cùng định nghĩa ca. | Phút/ca, thấp hơn là tốt | **Chưa đo.** TV3 ghi 5 ca W1 làm tay, không dùng notebook, trong 14–18/12/2026. TV4 tính trung vị ngày 19/12/2026. | Target: giảm ≥ 30% so với baseline thủ công ở mốc 60. **Xấu:** không giảm hoặc tăng sau 2 kỳ liên tiếp có ≥ 10 ca. M2 chỉ được xét khi M1 và M4 đạt. | Nhật ký ca: hai cột thời điểm | Hằng tuần | TV4 đo; TV3 chịu trách nhiệm quy trình | TV3 tìm bước tốn thời gian: hỏi lại, chờ xác minh hay mở trích dẫn. Rút mẫu câu hỏi và gom xác minh theo lô. Nếu sau 7 ngày vẫn không giảm, thu hẹp về loại yêu cầu mà notebook làm nhanh hơn; các loại khác làm tay. |
| M3 | **Workflow** · chất lượng | Tỷ lệ ca bị chặn hoặc chuyển thủ công | Số ca có ≥ 1 câu trả lời bị chặn (thiếu trích dẫn, trích sai, không có căn cứ) hoặc phải quay về đọc tay ÷ số ca W1 hợp lệ trong kỳ | %, thấp hơn là tốt | **Chưa đo.** Trước can thiệp chưa có bước AI nên không có baseline thủ công. Kỳ đầu pilot (14–20/12/2026) được dùng làm baseline, TV3 ghi. | Target ≤ 20%. Vùng theo dõi: 20–30%. **Xấu:** > 30%. | Nhật ký ca: cột bị chặn, chuyển thủ công | Hằng tuần | TV4 đo; TV3 xử lý | TV3 phân loại lý do chặn. Nếu do nguồn thiếu hoặc sai phiên bản, TV1 nạp lại nguồn. Nếu do câu hỏi ngoài phạm vi, sửa mẫu câu hỏi. Nếu do công cụ, TV2 đánh giá có giữ loại yêu cầu đó trong pilot không. |
| M4 | **Workflow** · rủi ro (chỉ số chặn) | Số sự cố rủi ro | Đếm trong kỳ: (i) đầu ra AI chưa xác minh hoặc sai được đưa vào dashboard/memo, phát hiện ở W2, khi TV2 rà hoặc khi nhóm trưởng kiểm; (ii) ca nạp nguồn ngoài quyền dùng hoặc có dữ liệu nhạy cảm | Số sự cố, đếm tuyệt đối; 0 là tốt | **Chưa đo.** TV2 rà nhật ký và bản dashboard/memo mỗi tuần từ 14/12/2026. | Target = 0. **Xấu:** từ 1 sự cố trở lên. Loại (ii), hoặc loại (i) lọt vào bản nộp, kích hoạt luật Dừng. | Nhật ký ca kèm lịch sử commit của `report/` | Hằng tuần, và ghi ngay khi phát hiện | TV2; nhóm trưởng quyết định | Gỡ nội dung sai khỏi bài ngay. TV3 tạm dừng luồng AI cho loại yêu cầu liên quan và quay về làm tay. TV1 gỡ nguồn không được phép khỏi notebook. TV4 báo nhóm trưởng trong ngày. |
| M5 | **Workflow** · hành vi | Tỷ lệ ca W1 chạy qua notebook chung đúng commit | Số ca W1 dùng notebook chung có mã commit khớp bộ nguồn đã khóa ÷ tổng số ca W1 hợp lệ trong kỳ | %, cao hơn là tốt | **Chưa đo theo ca.** E1 cho thấy trước 12/12/2026 chưa có notebook chung. TV2 làm K1 trong buổi lab 12/12/2026; TV3 ghi theo ca từ 14/12/2026. | Target ≥ 80% ở mốc 60. **Xấu:** < 50% ở mốc 30 hoặc mốc 60. | Nhật ký ca: cột "có dùng notebook chung", mã commit; kết quả K1 | Hằng tuần | TV4 đo; TV1 (nguồn) và TV3 (quy trình) xử lý | TV3 hỏi người không dùng xem vì sao, theo 3 câu của K1. Nếu do không truy cập được, TV1 cấp quyền. Nếu do không tin câu trả lời, xem lại M1 và vùng Tin cậy. Nếu thành viên có notebook mà vẫn đọc tay, viết lại A1 theo giới hạn đã ghi ở Khối A. |

M1 đo **đầu ra AI thô**. M4 đo **đầu ra sau khi người đã kiểm**. Nếu M1 thấp mà M4 vẫn bằng 0, người kiểm đang chặn được lỗi nhưng công cụ chưa giảm được công sức. Nếu M4 lớn hơn 0, khâu kiểm đã thủng. Hai trường hợp này dẫn đến hai hành động khác nhau.

Không dùng lượt mở notebook làm chỉ số. M5 chỉ đếm những ca chạy đúng quy trình (notebook chung, đúng commit), không đếm số lần mở.

### Khối A · Tổng hợp và liên kết A# → M#

| A# | Triệu chứng, W# | Nguyên nhân gốc (tóm tắt) | Framework | Can thiệp, owner | Dấu hiệu hoàn thành | Chỉ số liên kết | Chỉ số đổi tốt cho biết gì |
|---|---|---|---|---|---|---|---|
| A1 | W1: phải mở 4–7 tệp đề để gom yêu cầu cho một phần bài (E1, E2) | Notebook chưa được gắn vào luồng làm bài: không có notebook chung, không có bộ nguồn theo commit, không có người phụ trách | Readiness Check | Notebook chung chứa 11 tệp đề ở commit `4afa5c0`. TV1 làm owner nguồn, TV3 làm owner quy trình W1. | Notebook có mã commit và owner; ít nhất 10 ca W1 hợp lệ đã chạy hết quy trình | **M5** (chính), **M2**, M1 | M5 tăng: điều kiện nền đã có và công cụ thực sự nằm trong W1. M2 giảm khi M1 vẫn đạt: tra cứu nhanh hơn mà không đánh đổi chất lượng. |
| A2 | W1/W2: câu trả lời AI chưa đưa thẳng vào bài được, người làm vẫn đọc lại tài liệu gốc (E3; K2) | Chưa có tiêu chí xác minh, người xác minh và nơi ghi lỗi | Chuỗi kiểm soát tin cậy | Bắt buộc mở trích dẫn và so đoạn nguồn. TV2 xác minh, TV3 ghi nhật ký lỗi, TV4 theo dõi lỗi lặp. | Mọi câu trả lời được dùng đều có mức chấm và người xác minh; mọi lỗi có người xử lý và ngày đóng | **M1** (chính), **M3**, **M4** | M1 cao và M3 thấp: phần lớn câu trả lời chỉ cần kiểm nhanh theo mẫu, không phải đọc lại cả tệp. M4 = 0: khâu kiểm chặn được lỗi trước khi lỗi vào bài. |

Kiểm liên kết: mọi mã M1 đến M5 nhắc trong dashboard đều có dòng trong Khối B. Mỗi dòng A có ít nhất một chỉ số cấp sản phẩm (M1) và một chỉ số cấp workflow (M2, M3, M4 hoặc M5).

### Luật quyết định Tiếp tục / Sửa / Dừng

Mỗi kỳ, xét luật **theo thứ tự từ trên xuống**. Luật đầu tiên khớp sẽ quyết định, không xét tiếp các luật bên dưới.

| Thứ tự | Quyết định | Điều kiện kích hoạt | Kỳ đo, thời điểm | Hành động | Người thực hiện | Kiểm lại |
|---:|---|---|---|---|---|---|
| 1 | **Dừng** | Có một trong các điều sau: M4 loại (ii), tức nạp nguồn ngoài quyền hoặc dữ liệu nhạy cảm, dù chỉ 1 lần; M4 loại (i) lọt vào bản đã nộp hoặc bản đã chốt; M4 ≥ 2 trong cùng một kỳ; M1 có câu (c) cùng loại lặp lại sau khi TV2 đã xác nhận sửa; không còn người QA (TV2 hoặc người thay được chỉ định) | Ngay khi phát hiện, không chờ hết kỳ | Dừng toàn bộ luồng AI, W1 và W2 quay về làm tay. Gỡ nội dung và nguồn có vấn đề. Ghi sự cố vào nhật ký. | TV4 đề xuất; nhóm trưởng quyết định trong 1 ngày làm việc; TV1 và TV2 khắc phục | Chỉ mở lại khi TV2 xác nhận nguyên nhân đã xử lý và bộ K2 mở rộng (có thêm các câu đã sai) đạt 100% mức (a). Nhóm trưởng duyệt lại sau tối thiểu 7 ngày. |
| 2 | **Sửa** | Có một trong các điều sau: M1 < 80%, hoặc ≥ 2 câu (c) cùng loại trong kỳ; M3 > 30%; M4 = 1 loại (i) nhưng phát hiện trước khi chốt; M5 < 50% ở mốc 30 hoặc mốc 60; M2 không giảm sau 2 kỳ có ≥ 10 ca; kỳ có dưới 10 ca hợp lệ (chưa đủ bằng chứng) | Chốt tuần (thứ Hai) và ở mốc 30/60/90 | Giữ pilot ở W1, không mở rộng. Làm đúng "Hành động khi xấu" của chỉ số kích hoạt. Kỳ thiếu dữ liệu thì đo tiếp và không tuyên bố kết quả. | Owner của chỉ số kích hoạt; TV4 theo dõi | Đo lại trong 7 ngày sau khi sửa. Nếu chỉ số đó xấu 3 kỳ liên tiếp, nhóm trưởng xét Dừng. |
| 3 | **Tiếp tục pilot** (chỉ W1) | Cả năm điều: M4 = 0; M1 ≥ 80% và không có câu (c) lặp; M3 ≤ 30%; M5 ≥ 50%; ≥ 10 ca hợp lệ trong kỳ. Nếu M1 trong 80–90% hoặc M3 trong 20–30%, ghi "theo dõi" và TV2 xem lỗi trong tuần. | Chốt tuần | Giữ quy trình hiện tại ở W1. Chưa mở W2. | TV3 vận hành; TV4 báo cáo | Kỳ đo tuần sau |
| 4 | **Mở rộng** (thử W2) | Đạt luật 3 trong 2 kỳ liên tiếp, và thêm: M1 ≥ 90%; M3 ≤ 20%; M5 ≥ 80%; M2 giảm ≥ 30% so với baseline thủ công; đủ người QA cho W2; đã có bản dashboard/memo đủ để làm nguồn | Chỉ xét ở mốc 60 hoặc mốc 90 | Mở W2 ở quy mô nhỏ: 5 ca đầu do TV2 kiểm 100%. W1 tiếp tục đo như cũ. | Nhóm trưởng quyết định; TV4 trình số liệu | Áp lại luật 1–3 cho W2 ngay từ kỳ đầu, đo tách riêng khỏi W1 |

**Ưu tiên khi chỉ số trái chiều:** M4 (rủi ro) > M1 (chất lượng đầu ra) > M3 (bị chặn) > M5 (hành vi) > M2 (tốc độ).

- M2 tốt mà M1 hoặc M4 xấu thì xử lý theo M1 và M4 (Sửa hoặc Dừng). Không dùng thời gian tiết kiệm được để bù cho chất lượng hay rủi ro.
- M5 cao mà M1 thấp: dùng nhiều không có nghĩa là đúng, nên quyết định là Sửa.
- M1, M3, M4 đạt nhưng M2 không giảm: vẫn Tiếp tục pilot nhưng không mở rộng. Nếu đến mốc 90 M2 vẫn không giảm, công cụ không tạo giá trị cho W1; nhóm trưởng xét Dừng, dù chất lượng đạt.

### Mốc quyết định

| Mốc | Thời điểm | Dữ liệu dùng | Quyết định được phép | Người chốt |
|---|---|---|---|---|
| Hiện tại | 12/12/2026 (bản nộp lab) | Chỉ có K2 (12/12 mức a, phép đo chẩn đoán) và E1–E4. M1–M5 chưa đo. | **Sửa**: hoàn thiện điều kiện nền cho A1 (notebook chung, owner, nhật ký ca) và đo baseline M2. Đây là đề xuất có điều kiện, không phải kết quả pilot. Khớp với memo. | Nhóm trưởng, theo đề xuất của TV4 |
| Baseline | 19/12/2026 | 5 ca thủ công (M2), kỳ pilot đầu tiên (M1, M3, M5), K1 | Chỉ ghi baseline, chưa ra quyết định Tiếp tục | TV4 |
| Mốc 30 | 13/01/2027 | M1–M5 của các kỳ tuần, ≥ 10 ca W1 hợp lệ | Dừng / Sửa / Tiếp tục pilot (luật 1–3). Chưa được Mở rộng. | Nhóm trưởng; TV4 trình số |
| Mốc 60 | 12/02/2027 | Như trên, kèm so sánh trước/sau M2 theo cùng định nghĩa ca | Luật 1–4. Mở rộng chỉ khi đạt đủ luật 4. | Nhóm trưởng |
| Mốc 90 | 14/03/2027 | Toàn bộ kỳ đo, nhật ký lỗi, số lần cập nhật nguồn | Duy trì W1, mở hoặc giữ W2, hoặc Dừng. Áp nhánh "M2 không giảm ở mốc 90". | Nhóm trưởng |

**Giới hạn của phần đo lường:** các ngưỡng 80%, 90%, 30% và cỡ mẫu 10 ca do TV4 đề xuất cho một pilot nhỏ. Cả nhóm đã thống nhất các ngưỡng này ngày 12/12/2026, nhưng chúng chưa được kiểm bằng dữ liệu thật. TV4 sẽ xem lại ngưỡng ở mốc 30. Mọi thay đổi ngưỡng phải ghi lý do và ngày thay đổi, và không được đổi ngưỡng để kết quả trông đạt. Pilot chỉ có một nhóm người dùng và số ca ít, nên kết quả không dùng để suy ra cho nhóm khác.

# **Lab ngày 17 · Chặng 4 — Tổng hợp insight và nộp bài · 15 phút**

**Mục tiêu:** gom lại những gì nhóm vừa nghe được, xem các cuộc phỏng vấn ủng hộ hay bác bỏ giả thuyết của nhóm, và mỗi người rút ra mình học được gì.

## **1\. Gom insight (7 phút)**

Mỗi thành viên mở Interview Record của mình, đọc to 1–2 chi tiết đắt nhất: nguyên văn một câu người dùng nói, hoặc một việc họ đã thực sự làm. Cả nhóm điền chung một bảng:

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm: ủng hộ / bác bỏ / chưa rõ |
| :---- | :---- | :---- | :---- |
| Nguyễn Hoàng Huy (P01) | *“Nếu nộp sai form thì không được chấm, dẫn đến kết quả không tốt và hầu như là 0 điểm.”* Ở bài LP 1, P01 đặt sai tên repo, phải gửi đơn xin chương trình tạo lại repo. Trước khi bấm submit, P01 hỏi các bạn xung quanh và nhờ AI kiểm tra cấu trúc nộp bài. | Sự không chắc của P01 nằm ở **format và cấu trúc nộp bài**, không nằm ở nội dung so với rubric. Nguyên nhân là hướng dẫn trên LMS và README lệch nhau. Hậu quả rất nặng (0 điểm), dù mỗi lần kiểm tra chỉ mất 2–3 phút. | **Bác bỏ** với P01: có pain thật, nhưng là một pain khác Pain A. |
| Vũ Gia Linh (P02) | *“Mình vẫn chưa thực sự chắc về chất lượng code và báo cáo cá nhân.”* · *“Nếu sửa prompt thì mình phải chạy lại file test, mà quá trình đó mất khoảng 40–50 phút. Vì vậy mình quyết định giữ nguyên kết quả hiện tại.”* P02 kiểm tra sau mỗi checkpoint bằng agent và bằng tay, tổng cộng khoảng 2 tiếng cho một lab. | P02 hiểu đề. Workaround giải quyết được chuyện thiếu file và sai tên file, nhưng không cho biết bài đã “đủ tốt” chưa. P02 biết lỗi trước hạn mà vẫn không sửa, vì **phát hiện quá muộn**. | **Chưa rõ:** barrier A1 có thật, nhưng mắt xích “biết lỗi → sửa” bị đứt vì thời gian, và chưa có điểm thật để xác nhận hậu quả. |
| Nguyễn Huy Tấn (P03) | *“Bạn ấy sẽ nói là tầm tạm hoặc cũng được đại loại thế, nhưng mà tại vì bạn ấy cũng chưa làm xong nên là cũng không có chắc.”* · *“Bài giữa kỳ thì được 6 điểm, bị trừ phần ví dụ chưa gắn với lý thuyết.”* P03 hỏi bạn mất 30–40 phút rồi nộp luôn. Ở một bài tiếng Anh khác, P03 phát hiện thiếu kết luận trước hạn nên thêm vào ngay. | P03 hiểu đề. Lấn cấn xuất hiện **sau khi viết xong**. Workaround (hỏi bạn) không đáng tin. P03 bị trừ điểm **đúng chỗ đã nghi ngờ**, tình huống lặp 2–3 lần mỗi kỳ, và khi biết lỗi kịp thì sửa. | **Ủng hộ** Pain A. |

Tách rõ hai cột giữa: cột “nói hoặc làm” chỉ ghi điều đã xảy ra, cột “hiểu” mới là suy đoán của nhóm.

## **2\. Đối chiếu với giả thuyết (5 phút)**

Cả nhóm trả lời nhanh bốn câu:

* Tình huống, hành vi hay cách xoay xở tạm nào lặp lại ở 2 người trở lên?  
* Giả thuyết nào (kể cả cách giải thích cạnh tranh ở Chặng 1\) có bằng chứng ủng hộ? Giả thuyết nào bị bác bỏ, hoặc không ai nhắc tới?  
* Có điều gì bất ngờ, nằm ngoài giả thuyết ban đầu của nhóm không?  
* Điều gì vẫn chỉ là giả định, cần hỏi thêm hoặc thử ở ngày 19?

Rồi viết **Insight Summary** của nhóm:

* Insight 1–3: mỗi insight một câu, kèm ít nhất một bằng chứng nguyên văn từ bảng trên.  
* Giả thuyết của nhóm: được ủng hộ / bị bác bỏ / chưa đủ bằng chứng, kèm lý do một dòng.  
* Ẩn số còn lại: điều nhóm chưa biết và muốn kiểm tiếp.

### Trả lời bốn câu

* **Điều lặp lại ở 2 người trở lên:**
  * *Hỏi bạn cùng lớp* trước khi nộp: P01, P03.
  * *Dùng AI hoặc agent* để kiểm tra bài: P01, P02.
  * *Lo thiếu file, sai tên, sai format nộp bài*: P01, P02.
  * *Hiểu đề nhưng không chắc chất lượng nội dung đã đủ tốt chưa*: P02, P03.
* **Giả thuyết có bằng chứng và giả thuyết bị bác bỏ:**
  * **Pain A** (không tự hình dung được bài “đạt”, không ai phản hồi kịp) có bằng chứng rõ ở P03 và một phần ở P02.
  * **Pain B** (hiểu sai đề ngay từ đầu) **không ai nhắc tới**: P02 và P03 đều nói rõ là hiểu đề.
  * Chỉ có một biến thể của B xuất hiện ở P01: *hướng dẫn nộp bài* (không phải đề bài) không nhất quán.
* **Điều bất ngờ:**
  * Format và cấu trúc nộp bài là nguồn lo có hậu quả nặng nhất (0 điểm, phải làm đơn xin nộp lại).
  * AI đã là workaround quen thuộc, và nó xử lý tốt phần format.
  * Có người biết lỗi trước hạn mà vẫn chọn không sửa vì không đủ thời gian.
  * Chi phí tự kiểm tra có thể lên tới khoảng 2 tiếng cho một lab.
* **Điều vẫn chỉ là giả định, cần kiểm ở ngày 19:**
  * Nếu phản hồi đến *sớm hơn*, học viên có thật sự sửa bài không?
  * Pain về format phổ biến tới mức nào?
  * P02 thực tế bị trừ điểm ở đâu?
  * Bài luận của một môn học và bài lab có cùng pattern không?

### Insight Summary

* **Insight 1:** học viên hiểu đề, nhưng không biết bài mình đã “đủ tốt” theo kỳ vọng chưa. Các cách tự xoay xở hiện tại (hỏi bạn, dùng AI) không trả lời được câu hỏi này.
  * P03: *“Bạn ấy sẽ nói là tầm tạm hoặc cũng được… nhưng mà tại vì bạn ấy cũng chưa làm xong nên là cũng không có chắc.”*
  * P02: *“Mình vẫn chưa thực sự chắc về chất lượng code và báo cáo cá nhân.”*
* **Insight 2:** biết lỗi chỉ có ích nếu còn đủ thời gian để sửa. Phát hiện lỗi sát hạn thì học viên chấp nhận giữ nguyên bài.
  * P02: *“Nếu sửa prompt thì mình phải chạy lại file test, mà quá trình đó mất khoảng 40–50 phút. Vì vậy mình quyết định giữ nguyên.”*
  * Ngược lại, P03 khi phát hiện thiếu kết luận còn kịp thì “thêm vào ngay rồi mới nộp”.
* **Insight 3:** có một pain khác ngoài giả thuyết và hậu quả nặng hơn: nộp sai format hoặc cấu trúc vì hướng dẫn nộp bài không nhất quán.
  * P01: *“Nếu nộp sai form thì không được chấm, dẫn đến kết quả không tốt và hầu như là 0 điểm.”*
  * P02 cũng kiểm tra “còn thiếu file nào không, tên file đã đúng chưa”.
* **Giả thuyết của nhóm (Pain A): chưa đủ bằng chứng.**
  * Pain A được ủng hộ rõ ở 1/3 người (P03) và một phần ở 1/3 người (P02).
  * 1/3 người còn lại (P01) cho thấy pain nằm ở chỗ khác.
  * Mắt xích “biết lỗi → sửa” chỉ đúng khi còn thời gian.
  * Mới có 3 cuộc phỏng vấn, nên nhóm không kết luận là đã validated.
* **Ẩn số còn lại:**
  * (1) Phản hồi đến sớm hơn có làm học viên sửa bài thật không, hay barrier chính là quỹ thời gian?
  * (2) Pain về format và hướng dẫn nộp bài phổ biến tới mức nào, có nên tách thành một problem hypothesis riêng không?
  * (3) Pattern “bị trừ điểm đúng chỗ đã nghi ngờ” có lặp lại với học viên làm lab, không chỉ với bài luận?

## **3\. Reflect (3 phút, mỗi người)**

* 1\. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết? ………………………………….  
* 2\. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu? ………………………………….  
* 3\. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì? ………………………………….

### Nguyễn Hoàng Huy — 2A202603410 (phỏng vấn P01)

1. **Điều mới:** điều P01 lo nhất không phải nội dung có đạt rubric không, mà là nộp có đúng format không. Hậu quả của việc này lại nặng nhất (0 điểm). Giả thuyết của nhóm đã bỏ sót hẳn khâu nộp bài.
2. **Câu hỏi hiệu quả và chỗ chưa tốt:**
   * Câu “kể lại từ lúc nhận đề đến lúc bấm nộp, bạn lấn cấn ở đoạn nào” giúp P01 kể ra ví dụ bài LP 1.
   * Mình chưa neo vào *một* lần gần nhất, nên P01 kể phần lớn theo kiểu “thường thì”.
   * Mình bỏ lỡ tín hiệu ở bài LP 1: chưa hỏi việc tạo lại repo mất bao lâu, ảnh hưởng thế nào.
   * Mình kết thúc sớm, chưa hỏi câu “đã có lần biết lỗi trước hạn chưa”.
3. **Nếu phỏng vấn lại:** hỏi recruitment check trước. Hỏi “lần gần nhất là bài nào, hôm nào?”. Hỏi thêm liệu P01 có từng lo về *nội dung* bài không, để tách rõ pain về format với Pain A.

### Vũ Gia Linh — 2A202603677 (phỏng vấn P02)

1. **Điều mới:** AI đã giải quyết khá tốt phần thiếu file và sai tên file. Điều P02 còn thiếu là biết chất lượng bài đã đủ chưa, và biết điều đó *đủ sớm*. P02 biết lỗi mà vẫn không sửa vì không còn thời gian để chạy lại test.
2. **Câu hỏi hiệu quả và chỗ chưa tốt:**
   * Câu “bạn mất khoảng bao lâu cho toàn bộ việc kiểm tra” cho ra con số 2 tiếng.
   * Câu “lần gần nhất bạn biết bài mình có lỗi trước khi hết hạn” mở ra được câu chuyện P02 quyết định giữ nguyên bài.
   * Mình đã dẫn dắt ở câu “có phải bạn không chắc về đề… hay lo về chất lượng” vì đưa sẵn hai lựa chọn.
   * Câu “nếu được làm lại” là câu giả định.
   * Mình bỏ lỡ chỗ P02 nói “output còn khá rộng”: chưa hỏi P02 phát hiện ra điều đó bằng cách nào và lúc mấy giờ.
3. **Nếu phỏng vấn lại:** hỏi mở “lúc đó bạn lo điều gì nhất?” thay cho câu hai lựa chọn. Đào sâu thời điểm và cách P02 phát hiện lỗi. Hẹn hỏi lại P02 khi có điểm thật để xác nhận hậu quả.

### Nguyễn Huy Tấn — 2A202603925 (phỏng vấn P03)

1. **Điều mới:** P03 bị trừ điểm đúng ở chỗ đã nghi ngờ từ trước khi nộp, và tình huống này lặp lại 2–3 lần mỗi kỳ. Hỏi bạn cùng lớp không giúp được gì, vì chính bạn đó cũng chưa chắc. Đây là bằng chứng rõ nhất cho Pain A.
2. **Câu hỏi hiệu quả và chỗ chưa tốt:**
   * Hai câu “lần gần nhất…” và “lần gần nhất trước bài giữa kỳ là khi nào” giúp có được câu chuyện cụ thể và thấy được pattern.
   * Câu “bạn có hiểu yêu cầu đề không” là câu hỏi có/không, dễ dẫn dắt.
   * Mình chưa hỏi P03 có rubric không và có dùng rubric để tự kiểm tra không.
3. **Nếu phỏng vấn lại:** hỏi về rubric và bài mẫu. Hỏi P03 đã làm gì sau khi nhận 6 điểm. Chọn thêm một học viên làm bài lab để so với bối cảnh bài luận.

Ba lỗi hay gặp:

* coi lời khen hay câu “mình sẽ dùng” là bằng chứng;  
* viết insight không kèm câu nói hay hành vi nào;  
* kết luận “đã validated” sau ba cuộc phỏng vấn.

## **Repo nhóm cần nộp**

Cả nhóm nộp chung **một** repo. Tên repo: **K5-Track1-Day17-TênNhóm**, viết không dấu, không cách. Ví dụ: K5-Track1-Day17-SaoMai.

Cấu trúc tối thiểu:

* TEAM.md: tên nhóm và danh sách thành viên, mỗi người một dòng gồm họ tên và mã học viên.  
* README.md  
* interview/MãHọcViên-notes.md: Interview Record của lượt người đó làm interviewer. Mỗi thành viên một file.  
* interview/MãHọcViên-recording.m4a (hoặc .mp3 / .mp4). Nếu bản ghi nằm trên Drive hoặc nền tảng gọi trực tuyến, thay bằng interview/MãHọcViên-recording-link.md.  
* interview/MãHọcViên-transcript.md (hoặc .txt): transcript của bản ghi đó, giữ nguyên lời của cả hai bên. Có thể dùng công cụ chuyển giọng nói thành chữ, nhưng không tóm tắt hay sửa ý.

Link phải mở được với giảng viên/TA và không để chế độ công khai.

Mẫu TEAM.md của nhóm SaoMai:

| Họ tên | Mã học viên |
| :---- | :---- |
| Nguyễn Văn An | 2501234 |
| … | … |

## **Nội dung README.md**

* 1\. Case đã chọn: một trong 6 case, hoặc use case làn mở (danh sách thành viên ở TEAM.md).  
* 2\. Problem Hypothesis Brief: kết quả Chặng 1 của nhóm.  
* 3\. Conversation Guide: bản nhóm đã dùng để phỏng vấn.  
* 4\. Insight Summary: bảng gom insight, 1–3 insight kèm bằng chứng nguyên văn, giả thuyết được ủng hộ / bị bác bỏ / chưa rõ, ẩn số còn lại.  
* 5\. Reflection: mỗi thành viên ba câu ở Chặng 4, ghi họ tên và mã học viên ở đầu phần của mình.  
* 6\. AI Support Log: AI đã giúp gì, ai dùng, có điểm nào sai/hời hợt và nhóm đã tự sửa thế nào.

## **Bốn gate đánh giá**

| Gate | Đạt khi | Dấu hiệu chưa đạt |
| :---- | :---- | :---- |
| 1\. Problem Framing | Đi đủ chuỗi Solution → Evidence; giả thuyết cụ thể và có thể bị bác bỏ | Pain chứa tên feature; actor hoặc situation chung chung |
| 2\. Interview Design | Big 3 nối với điều cần học; guide hỏi quá khứ và không làm lộ solution | Hỏi “bạn có muốn/dùng không”; câu hỏi không gắn với hypothesis |
| 3\. Interview Practice | Có bản ghi được consent; interviewer follow câu chuyện và đào hành vi | Đọc bảng hỏi máy móc; nói nhiều; pitch solution |
| 4\. Synthesis & Reflection | Insight có bằng chứng nguyên văn; nói rõ giả thuyết được ủng hộ, bị bác bỏ hay chưa rõ; reflection chỉ ra điều cụ thể | Insight không có bằng chứng; coi lời khen là bằng chứng; kết luận “validated”; reflection chung chung |

## **Kiểm tra trước khi nộp**

**Mục tiêu**

* Repo đúng tên K5-Track1-Day17-TênNhóm.  
* TEAM.md đủ họ tên và mã học viên của cả nhóm.  
* README.md đủ sáu phần.  
* Mỗi thành viên có một file interview/MãHọcViên-notes.md của chính lượt mình làm interviewer.  
* Bản ghi hoặc recording link mở được với giảng viên/TA.  
* Mỗi bản ghi có file transcript đi kèm.  
* Người được phỏng vấn đã đồng ý cho ghi lại.  
* Insight Summary có bằng chứng nguyên văn, và ghi rõ giả thuyết được ủng hộ, bị bác bỏ hay chưa rõ.

**HOÀN TẤT — Repo nhóm** · Bài hoàn tất khi repo cho thấy được ba việc: nhóm đã reverse solution thành giả thuyết như thế nào, từng thành viên đã thực hành problem interview ra sao, và nhóm rút ra insight gì: giả thuyết đứng vững hay đổ ở đâu.

**Nộp bài:** mỗi thành viên đều dán link repo nhóm vào bài **Lab Submission** ngay sau bài này. Link có dạng https\://github.com/ten-github/K5-Track1-Day17-SaoMai

**Hạn nộp:** 23:59 ngày 1/12.  

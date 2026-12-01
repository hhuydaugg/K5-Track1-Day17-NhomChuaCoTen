# **Lab ngày 17 · Chặng 1 — Đặt giả thuyết · 60 phút**

**Mục tiêu:** mở lại toàn bộ logic đang bị nén trong solution directive và biến nó thành một giả thuyết đủ cụ thể để evidence có thể làm thay đổi.

Nhóm đi theo chuỗi:

**Solution → Change → Actor → Situation & Job → Pain → Evidence**

Trong 15 phút đầu, mỗi thành viên tự suy luận và chưa dùng AI. Sau đó nhóm so sánh các nhánh, giữ lại những cách giải thích khác nhau và cùng đi tiếp. Mọi nội dung trong chặng này đều là **hypothesis**, chưa phải fact về user.

Các câu hỏi dưới đây là câu hỏi gợi mở. Nhóm không cần trả lời từng câu. Ở mỗi lớp, chọn những câu giúp làm rõ điểm nhóm còn chưa thống nhất.

## **1\. Solution — Gỡ solution khỏi hình thức cụ thể**

**Case đã chọn:** “**AI Tutor: Chấm nhanh bài nộp”**

Ghi lại directive nguyên văn, sau đó diễn đạt lại dưới dạng một capability trung tính.

**Câu hỏi dẫn dắt:**

* Câu nào trong directive đang mô tả giao diện, tên feature hoặc công nghệ?  
* Nếu bỏ tên nút, màn hình và AI action, khả năng cần tạo ra là gì?  
* Nhóm có đang mặc định cách triển khai được giao là cách duy nhất không?  
* Capability có thể được mô tả mà không dùng tên feature không?

**Solution directive:**

Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm **“Nộp bài”**, AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: 1\. Chấm sơ bộ theo từng tiêu chí của rubric. 2\. Đánh dấu những chỗ chưa đạt ngay trong bài. 3\. Gợi ý cách sửa cho từng chỗ. 4\. Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm. 

**Phân tích directive:**

* Phần mô tả giao diện, tên feature hoặc công nghệ: “AI Tutor ở cột bên cạnh”, nút “Nộp bài”, “AI Tutor chấm sơ bộ”, “đánh dấu ngay trong bài”, “chọn sửa rồi nộp lại”.
* Bỏ những phần đó đi thì còn lại: học viên nhận được **phản hồi theo tiêu chí đánh giá** về bài làm **trước khi bài được chấm chính thức**, và có **cơ hội cải thiện** bài làm.
* Directive đang ngầm mặc định ba điều: phản hồi phải đến **ngay lúc nộp**, phải do **AI** tạo ra và phải **gắn vào từng chỗ** trong bài. Cả ba đều chỉ là một cách triển khai, chưa phải điều bắt buộc.

**Capability trung tính:**

Học viên biết sớm bài làm của mình đang đạt hay chưa đạt từng tiêu chí đánh giá, chưa đạt ở đâu và có thể cải thiện thế nào. Nhờ đó học viên có thể chủ động sửa bài trước khi nhận kết quả chấm chính thức.

## **2\. Change — Làm lộ chuỗi thay đổi được kỳ vọng**

Đừng nhảy thẳng từ feature tới outcome. Viết các mắt xích mà team đang ngầm tin sẽ xảy ra.

**Câu hỏi dẫn dắt:**

* User sẽ biết hoặc làm được điều gì khác?  
* Hành vi nào phải thay đổi để outcome xảy ra?  
* Trạng thái hoặc kết quả nào được kỳ vọng thay đổi?  
* Đâu là output team tạo ra, đâu là outcome team chỉ có thể ảnh hưởng?  
* Nếu user không thay đổi hành vi, solution còn tạo được outcome không?

**Solution → Học viên nhận được phản hồi theo tiêu chí ngay sau khi nộp → Học viên hiểu bài mình chưa đạt ở đâu và chủ động sửa, nộp lại → Outcome: bài nộp cuối đạt nhiều tiêu chí hơn và học viên nắm được yêu cầu của bài**

**Các thay đổi được kỳ vọng:**

* 1\. **Hiểu biết:** học viên biết bài mình chưa đạt tiêu chí nào và vì sao ngay sau khi nộp, thay vì phải chờ TA chấm xong (thường mất nhiều ngày, lúc đó đã qua hạn sửa).  
* 2\. **Hành vi:** học viên thực sự đọc phản hồi, sửa bài và nộp lại. Họ không giữ nguyên bản đầu, cũng không chỉ xem điểm rồi bỏ qua.  
* 3\. **Kết quả:** bài nộp cuối đạt nhiều tiêu chí rubric hơn. TA tốn ít thời gian hơn cho các lỗi cơ bản lặp lại và tập trung nhận xét những vấn đề sâu hơn.

**Output và outcome:**

* **Output (team tạo ra được):** điểm sơ bộ theo tiêu chí, các chỗ được đánh dấu, gợi ý sửa, tuỳ chọn nộp lại.
* **Outcome (team chỉ ảnh hưởng được):** học viên sửa bài, bài cuối tốt hơn, học viên tiến bộ, TA đỡ tải.

**Nếu user không thay đổi hành vi:** học viên bỏ qua phản hồi hoặc luôn giữ bản đã nộp thì solution chỉ tạo thêm một điểm số sơ bộ, không tạo ra outcome nào. Ngoài ra còn rủi ro học viên **sửa máy móc theo gợi ý**: điểm tăng nhưng việc học không tăng, và outcome “học viên nắm được yêu cầu” vẫn không xảy ra.

## **3\. Actor — Xác định các nhóm người có liên quan**

Một solution có thể liên quan đến **nhiều nhóm user hoặc stakeholder khác nhau**. Người trực tiếp sử dụng feature chưa chắc là người đang gặp pain chính, phải thay đổi hành vi hoặc chịu hậu quả.

**Ví dụ với push notification “tài xế đã đến” trong app gọi xe:** hành khách là người nhận thông báo; tài xế là người phải báo “đã đến” đúng lúc; hãng xe là bên chịu hậu quả khi hai bên không tìm thấy nhau và chuyến bị huỷ. Cả ba đều là actor liên quan nhưng có job, pain và lợi ích khác nhau. Người nhận thông báo chưa chắc là người chịu pain chính.

**Câu hỏi dẫn dắt:**

* Ai trực tiếp sử dụng solution?  
* Ai trực tiếp trải nghiệm pain?  
* Ai phải thay đổi hành vi để outcome xảy ra?  
* Ai chịu hậu quả nếu problem không được giải quyết?  
* Ai hưởng lợi gián tiếp?  
* Người nhận feature có chắc là người sở hữu pain chính không?

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :---- | :---- | :---- | :---- |
| **Học viên** | Làm bài, nộp bài, chờ kết quả | Không chắc mình làm đúng yêu cầu, lo lắng, chờ feedback lâu, mất điểm vì hiểu sai đề, phải làm lại | Biết sớm chỗ thiếu, sửa kịp, tự tin hơn |
| **TA** | Chấm bài theo rubric, viết feedback, trả lời thắc mắc | Khối lượng chấm lớn, phải viết đi viết lại feedback cho cùng một lỗi cơ bản, bị hỏi lại nhiều lần | Bài đến tay đã bớt lỗi hiển nhiên, tập trung feedback sâu hơn |
| **Giảng viên** | Ra đề, viết rubric, theo dõi kết quả lớp | Đề hoặc rubric mơ hồ khiến nhiều học viên hiểu sai, kết quả lớp thấp | Thấy tiêu chí nào hay bị hiểu sai để sửa đề hoặc rubric |
| **Đơn vị đào tạo** | Vận hành khoá học | Tỉ lệ hoàn thành và mức hài lòng thấp, chi phí TA cao | Giữ chân học viên, giảm chi phí chấm |

**Actor nhóm chọn để điều tra trước:** Học viên đã nộp bài mà không chắc mình làm đúng yêu cầu.

**Vì sao chọn nhánh này thay vì actor khác:** học viên vừa là người trực tiếp dùng solution vừa là người *phải* thay đổi hành vi (sửa và nộp lại) để có outcome. Đây cũng là nhóm khớp với tiêu chí phỏng vấn của case. TA được giữ làm nhánh thứ hai: nếu evidence cho thấy học viên không thật sự đau, có thể pain chính nằm ở phía TA (tải chấm).

## **4\. Situation & Job — User đang cố làm gì trong tình huống nào?**

Chọn một khoảnh khắc cụ thể mà actor có thể đã trải qua. Mô tả hoàn cảnh và việc họ đang cố hoàn thành, chưa kết luận pain nằm ở đâu. Job phải còn tồn tại ngay cả khi bỏ AI và feature khỏi bối cảnh.

**Câu hỏi dẫn dắt:**

* Tình huống bắt đầu khi chuyện gì xảy ra?  
* Lúc đó user đang cố hoàn thành việc gì?  
* Vì sao việc đó quan trọng với họ?  
* Hiện tại họ đang thực hiện việc đó như thế nào?  
* Họ bắt đầu gặp vướng mắc ở điểm nào?

**Tình huống bắt đầu:** học viên làm xong bài, thường là sát deadline, đọc lại và có cảm giác "không biết thế này đã đúng ý thầy cô chưa".  
 → **User muốn hoàn thành việc gì:** nộp một bài đạt yêu cầu ngay lần đầu, không mất điểm vì hiểu sai đề.  
 → **Hiện tại họ làm như thế nào:** đọc lại đề, có thể liếc qua rubric (nếu biết là có rubric), hỏi bạn hoặc nhóm chat lớp, so với bài mẫu (nếu có), nhắn hỏi TA, nhờ ChatGPT xem thử, hoặc chấp nhận nộp luôn rồi chờ.  
 → **Điểm bắt đầu gặp vướng mắc:** không tự hình dung được một bài "đạt" trông như thế nào theo từng tiêu chí, và không có ai phản hồi kịp trước hạn nộp.

**Mô tả Situation & Job:**

Khi **\[tình huống/trigger\]**, **\[actor\]** đang cố **\[việc cần hoàn thành\]** bằng cách **\[cách họ đang làm hiện tại\]**.

> Khi làm xong bài tập và sắp đến hạn nộp mà không chắc mình hiểu đúng yêu cầu, học viên đang cố nộp được một bài đạt yêu cầu ngay lần đầu bằng cách đọc lại đề, hỏi bạn hoặc nhóm chat, hoặc tự đối chiếu với rubric nếu có để ý tới.

**JTBD Hypothesis:**

Khi **\[situation\]**, tôi muốn **\[progress\]**, để có thể **\[desired outcome\]**.

> Khi tôi sắp nộp bài mà không chắc mình làm đúng yêu cầu, tôi muốn biết bài mình còn thiếu gì so với điều giảng viên kỳ vọng trong lúc vẫn còn kịp sửa, để có thể nộp bài đạt yêu cầu mà không bị mất điểm oan hay phải làm lại.

## **5\. Pain — Viết các cách giải thích cạnh tranh**

Pain là barrier cản actor hoàn thành job và consequence đi kèm; không phải sự vắng mặt của feature.

**Câu hỏi dẫn dắt:**

* Barrier cụ thể nào đang cản actor hoàn thành job?  
* Actor thiếu thông tin, kỹ năng, thời gian hay sự hỗ trợ?  
* Họ có nhận ra mình đang gặp pain không?  
* Nếu không xử lý, hậu quả thực tế là gì?  
* Actor có thể sống chung với sự bất tiện này không?  
* Có cách giải thích nào khác cho cùng hành vi?  
* Pain có còn tồn tại nếu solution directive biến mất khỏi đầu nhóm không?

**Pain Hypothesis A — barrier ở khâu tự kiểm tra *sau khi làm*:**

Khi **\[situation\]**, **\[actor\]** gặp khó khăn trong việc **\[job\]** vì **\[barrier\]**, dẫn đến **\[consequence\]**.

Khi làm xong bài tập và sắp đến hạn nộp mà không chắc mình làm đúng yêu cầu, học viên gặp khó khăn trong việc nộp được một bài đạt yêu cầu ngay lần đầu vì không tự hình dung được một bài "đạt" trông như thế nào theo từng tiêu chí, và không có ai phản hồi kịp trước hạn nộp (rubric trừu tượng hoặc không để ý tới, không có bài mẫu, TA/bạn trả lời chậm hoặc không chắc đúng), dẫn đến nộp bài trong trạng thái không chắc chắn và bị trừ điểm vì những lỗi lẽ ra sửa được nếu biết sớm.

**Pain Hypothesis B — cách giải thích cạnh tranh — barrier ở khâu hiểu đề *trước khi làm*:**

Khi **\[situation\]**, **\[actor\]** gặp khó khăn trong việc **\[job\]** vì **\[barrier\]**, dẫn đến **\[consequence\]**.

Khi bắt đầu đọc đề và lên hướng làm bài, học viên gặp khó khăn trong việc hiểu đúng đề bài thực sự yêu cầu gì vì đề bài và rubric mơ hồ, dùng thuật ngữ học viên chưa nắm, hoặc không nói rõ mức nào là "đạt", dẫn đến làm sai hướng ngay từ đầu; đến lúc nhận ra thì phải làm lại phần lớn và không kịp trước deadline.  
Vì sao B cạnh tranh với A: nếu B đúng, việc chỉ ra lỗi lúc bấm nộp là quá muộn — pain nằm ở đầu quá trình, và nguyên nhân gốc có thể thuộc về cách ra đề/viết rubric (giảng viên), không phải thiếu công cụ kiểm tra của học viên.

**Giả thuyết nhóm chọn để điều tra trước:** A

**Lý do chọn:**

* Người phù hợp để phỏng vấn ("trong 7 ngày gần đây đã nộp một bài mà không chắc mình làm đúng yêu cầu") khớp trực tiếp với tình huống của A → dễ tìm người và dễ có câu chuyện cụ thể.  
* A là giả định ngầm mạnh nhất của solution directive → kiểm tra A trước là kiểm tra trực tiếp nền móng của directive.  
* Không bỏ B: Conversation Guide sẽ có câu phân biệt A/B — *"Bạn bắt đầu thấy không chắc từ lúc nào?"* Nếu sự không chắc xuất hiện ngay khi đọc đề → nghiêng về B; nếu xuất hiện sau khi làm xong → nghiêng về A.

## **6\. Evidence — Xác định điều cần tìm trước khi viết câu hỏi**

Evidence phải đến từ sự kiện, hành vi, workaround và hậu quả đã xảy ra; một problem statement nghe hợp lý chưa phải evidence.

**Câu hỏi dẫn dắt:**

* User có kể được một sự kiện gần đây với trình tự cụ thể không?  
* Trong sự kiện đó, họ thực sự đã làm gì?  
* Họ đã dùng workaround nào và bỏ ra bao nhiêu công sức?  
* Tình huống có lặp lại không?  
* Hậu quả quan sát được là gì?  
* Họ đã chủ động tìm cách xử lý chưa?  
* Điều gì cho thấy pain không đủ quan trọng?  
* Evidence nào sẽ khiến nhóm sửa hoặc bác bỏ hypothesis?

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| :---- | :---- | :---- |
| Situation có thật | Kể được một lần cụ thể trong 1–2 tuần gần đây: nhớ tên bài, deadline, phần nào mình không chắc. | Chỉ nói chung chung ("thường thì…", "chắc là…"), không nhớ được lần cụ thể nào; hoặc thường tự tin khi nộp. |
| Pain có ý nghĩa | Bài có tính điểm/ảnh hưởng kết quả; sự lo lắng thể hiện bằng hành động (thức khuya rà lại, sửa nhiều lần, hỏi nhiều người). | Bài không quan trọng, "nộp cho xong"; không quan tâm điểm; không chắc nhưng không làm gì và không bận tâm. |
| Workaround tồn tại | Đã chủ động làm gì đó: hỏi TA/bạn, so với bài mẫu, đọc lại rubric từng dòng, dán bài vào ChatGPT… kèm thời gian/công sức bỏ ra. | Không có workaround nào — chỉ nộp luôn; hoặc workaround hiện tại (hỏi bạn, ChatGPT) đã đủ tốt và nhanh. |
| Consequence tồn tại | Bị trừ điểm / phải nộp lại vì hiểu sai hoặc thiếu yêu cầu; feedback của TA chỉ ra đúng chỗ họ từng nghi ngờ. | Điểm vẫn ổn dù không chắc; "không chắc" chỉ là cảm giác, không dẫn tới hậu quả quan sát được. |
| Pattern có lặp | Xảy ra ở nhiều bài/nhiều môn; kể được ≥ 2 lần. | Chỉ xảy ra một lần với một đề đặc biệt mơ hồ (→ nghiêng về B hoặc lỗi của đề, không phải pattern của học viên). |

## **Chốt Problem Hypothesis và park solution**

**Problem Hypothesis nhóm mang sang Chặng 2:**

Khi học viên làm xong bài, sắp đến hạn nộp mà không chắc mình làm đúng yêu cầu, họ không có cách nào biết kịp bài mình còn thiếu gì so với kỳ vọng của giảng viên ở từng tiêu chí. Nguyên nhân là rubric trừu tượng hoặc không được dùng để tự kiểm tra, không có bài mẫu, và không ai phản hồi kịp trước hạn nộp. Hệ quả là học viên nộp bài trong trạng thái không chắc chắn và bị trừ điểm vì những lỗi lẽ ra sửa được nếu biết sớm. *(Pain Hypothesis A; B được giữ làm giả thuyết cạnh tranh.)*

**Điều gì phải đúng để giả thuyết đứng vững:**

* **Situation có thật và lặp lại:** học viên kể được ít nhất một lần cụ thể trong 1–2 tuần gần đây (nhớ tên bài, deadline, phần không chắc), và tình huống xảy ra ở từ 2 bài trở lên.
* **Sự không chắc xuất hiện *sau khi làm xong*, không phải ngay lúc đọc đề.** Đây là điểm phân biệt A với B.
* **Workaround hiện tại không đủ:** học viên đã chủ động hỏi TA hoặc bạn, đọc lại rubric, dùng ChatGPT…, nhưng các cách này chậm, không đáng tin, hoặc không chỉ ra được đang thiếu ở tiêu chí nào.
* **Consequence quan sát được:** học viên bị trừ điểm hoặc phải nộp lại, và feedback của TA chỉ ra đúng chỗ họ từng nghi ngờ.
* **Nếu biết sớm, học viên sẽ sửa:** họ còn thời gian và động lực để sửa trước hạn. Nếu không, mắt xích "hiểu lỗi → sửa → nộp lại" ở Mục 2 bị đứt.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**

* Sự không chắc bắt đầu ngay khi đọc đề và học viên làm sai hướng từ đầu → chuyển sang **Pain B**. Khi đó gốc vấn đề nằm ở cách ra đề hoặc viết rubric (giảng viên), không nằm ở khâu tự kiểm tra.
* Học viên chỉ nói chung chung, không kể được lần cụ thể nào, hoặc thường tự tin khi nộp → situation không có thật.
* Có "không chắc" nhưng điểm vẫn ổn, không có hậu quả gì → pain không đủ lớn để đáng giải quyết.
* Workaround hiện tại (hỏi bạn, ChatGPT) đã đủ nhanh và tốt → pain đã được xử lý.
* Học viên biết mình sai nhưng vẫn không sửa vì hết thời gian hoặc không quan tâm điểm → barrier là thời gian/động lực, không phải thiếu thông tin.
* Chỉ xảy ra với một đề đặc biệt mơ hồ → lỗi của đề, không phải pattern của học viên.
* Học viên không thật sự đau nhưng TA có pain rõ về tải chấm → chuyển actor sang **TA** (nhánh thứ hai ở Mục 3).

**Solution Parking Lot:** brainstorm ít nhất năm hướng, trong đó có ít nhất một hướng không sử dụng AI.

| Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :---- | :---- |
| 1\. Checklist tự kiểm tra theo rubric, học viên tự đánh dấu trước khi nộp | Không sử dụng AI |
| 2\. Công bố rubric kèm bài mẫu đạt / chưa đạt cho từng tiêu chí | Không sử dụng AI |
| 3\. Peer review: học viên chấm chéo bản nháp của nhau theo rubric trước hạn nộp | Không sử dụng AI |
| 4\. Vòng nộp nháp có cam kết TA phản hồi trong 24h, hoặc office hour trước hạn nộp | Không sử dụng AI |
| 5\. AI kiểm tra các lỗi cơ bản (thiếu phần, sai format, lệch đề) trước khi nộp, không chấm điểm | AI |
| 6\. AI soạn sẵn nhận xét theo rubric để TA duyệt và gửi, giúp rút ngắn thời gian chấm | AI |
| 7\. Chatbot giải thích đề bài và rubric khi học viên hỏi trong lúc làm bài | AI |

**CHECKPOINT 1 — Problem Hypothesis** · Nhóm qua checkpoint khi lần theo được đủ chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence; có hai cách giải thích cạnh tranh; và nói rõ điều gì có thể làm giả thuyết được chọn trở nên sai.  

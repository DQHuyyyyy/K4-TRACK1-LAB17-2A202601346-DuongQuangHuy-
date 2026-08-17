# Lab 17 — Problem Discovery & Conversation Guide

## 1. Thông tin cá nhân

- **MHV:** 2A202601346
- **Họ tên:**  Dương Quang Huy
- **Nhóm:** thành viên : Đoàn Văn Tuyền
- **Case đã chọn:** Case A

---

## 2. Problem Hypothesis Brief (kết quả Chặng 1)

### Solution — Gỡ solution khỏi hình thức cụ thể

**Solution directive:** Chẩn đoán lỗ hổng kiến thức gốc rễ thông qua hỏi đáp tương tác, và vá lỗ hổng đó trước khi cho phép học viên quay lại bài học hiện tại.

**Capability trung tính:** Khả năng phân tích dữ liệu đa luồng (văn bản tĩnh và log tương tác) để tự động sinh câu hỏi truy vấn (query generation), ánh xạ tri thức (knowledge retrieval/mapping) và tạo lập văn bản giải nghĩa ngắn gọn (text summarization/generation).

### Change — Chuỗi thay đổi được kỳ vọng

```
Solution: Instruction Review
    ↓
Change 1: User nhận được giải thích về khái niệm nền tảng
    ↓
Change 2: User hiểu được liên kết giữa khái niệm nền tảng & bài học hiện tại
    ↓
Change 3: User có tự tin hơn để tiếp tục học bài gốc
    ↓
Outcome: User hoàn thành bài học đó thành công
```

**Các thay đổi được kỳ vọng:**
1. **Thay đổi nhận thức (Aha! Moment):** Thông qua phần giải thích khái niệm nền, học viên nhận ra: "À, mình không giải được bài này không phải vì nó quá khó hay mình kém, mà vì mình đã quên mất khái niệm nền tảng A". Sự thất vọng chuyển thành sự thấu hiểu vấn đề của chính bản thân.
2. **Thay đổi hành vi (Hành động mới):** Học viên tiêu thụ nội dung ôn tập vi mô (micro-learning) một cách tập trung vì nó giải quyết đúng chỗ ngứa. Sau đó, học viên tự tin quay trở lại bài toán ban đầu.
3. **Kết quả cốt lõi (Thành quả):** Học viên tự tay giải được bài toán bằng chính sức mình nhờ kiến thức vừa được củng cố.

- **Trạng thái xuất phát (Sự bế tắc):** Học viên đang kẹt ở một bài tập, cảm thấy nản chí, bối rối và có xu hướng muốn bỏ cuộc hoặc yêu cầu đáp án ngay lập tức.
- **Sự can thiệp của AI (Điểm gián đoạn):** Thay vì đưa đáp án, AI Tutor đặt 2-3 câu hỏi chẩn đoán. Học viên buộc phải dừng việc "đoán mò" lại để trả lời.

### Actor — Các nhóm người liên quan

| Actor | Họ đang làm gì? | Pain / hậu quả | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Learner** | Trực tiếp sử dụng tính năng: loay hoay giải bài tập, bấm "Tôi vẫn chưa hiểu", tham gia chẩn đoán và đọc ôn tập | Bế tắc, nản chí, cảm thấy mình kém cỏi → drop-out hoặc chép đáp án đối phó | Được gỡ rối ngay lập tức, cá nhân hóa; tìm ra lỗ hổng gốc rễ một cách an toàn; lấy lại tự tin |
| **Trợ giảng/giảng viên** | Quản lý chất lượng học tập, theo dõi câu hỏi trên diễn đàn, soạn giáo trình, ra đề, đánh giá tỷ lệ hoàn thành | Không biết đoạn nào trong giáo trình khó hiểu (điểm mù nội dung); quá tải bởi câu hỏi lặp lại về lỗi cơ bản | AI lọc và xử lý lỗi kiến thức nền, giúp TA/GV rảnh tay tập trung ca khó hơn; log dữ liệu giúp cải thiện cấu trúc bài học |
| **Platform/Business** | Vận hành nền tảng, tìm cách tăng retention rate | Tỷ lệ bỏ cuộc cao, đánh giá khóa học thấp, giảm doanh thu/uy tín | Retention tốt hơn nhờ learner không bỏ cuộc giữa chừng |

**Actor nhóm chọn để điều tra trước:** Learner — vì họ là nhóm người trực tiếp sử dụng và gặp pain.
**Vì sao chọn nhánh này:** Learner là primary user, trực tiếp sử dụng feature và bài giảng. Instructor & Coach là secondary actors, hỗ trợ từ xa. Platform là third actor, hưởng lợi gián tiếp qua thay đổi hành vi của learner.

### Situation & Job

**Mô tả Situation & Job:**
- Khi *đang giải một bài tập thực hành phức tạp nhưng liên tục bị hệ thống chấm sai*, *học viên* đang cố *tìm ra điểm sai sót để giải quyết bài toán và hoàn thành bài học* bằng cách *đọc đi đọc lại lý thuyết của bài hiện tại và thử sửa đáp án một cách đoán mò (trial and error)*.
- Khi *vào lớp muộn và bỏ lỡ phần kiến thức mở đầu của buổi học*, *học viên* đang cố *bắt nhịp và hiểu được nội dung chuyên sâu đang được giảng dạy* bằng cách *cố gắng ngồi nghe tiếp, đọc lướt tài liệu cũ hoặc hỏi chắp vá bạn bè xung quanh*.

**JTBD Hypothesis:**
- Khi *vào lớp trễ và hoàn toàn mất bối cảnh (context) của phần đầu buổi học*, tôi muốn *nhanh chóng được tóm tắt và trang bị các khái niệm cốt lõi vừa bị bỏ lỡ*, để có thể *hiểu được giảng viên đang nói gì ở hiện tại, bắt kịp tiến độ lớp mà không làm gián đoạn bài giảng chung*.
- Khi *đang bị mắc kẹt ở một bài tập, loay hoay mãi không hiểu tại sao mình sai dù đã đọc kỹ tài liệu của bài đó*, tôi muốn *được chẩn đoán và chỉ ra chính xác mình đang bị hổng/quên kiến thức gốc rễ nào*, để có thể *nhanh chóng ôn lại đúng chỗ cần thiết, tự tay sửa được lỗi sai và lấy lại sự tự tin để học tiếp*.

### Pain — Các cách giải thích cạnh tranh

**Pain Hypothesis A (Cognitive Gap):** Khi *vào lớp muộn và bỏ lỡ phần mở đầu*, *học viên* gặp khó khăn trong việc *bắt nhịp với nội dung chuyên sâu đang diễn ra* vì *bị hổng mất các định nghĩa và bối cảnh cốt lõi vừa được giảng viên thiết lập ở 30 phút trước*, dẫn đến *việc nghe giảng như "vịt nghe sấm", não bộ quá tải, chán nản và lãng phí hoàn toàn phần thời gian còn lại của buổi học*.

**Pain Hypothesis B (Social Friction):** Khi *vào lớp muộn và bỏ lỡ phần mở đầu*, *học viên* gặp khó khăn trong việc *bắt nhịp với nội dung chuyên sâu đang diễn ra* vì *cảm thấy ngại ngùng, không dám giơ tay ngắt lời giảng viên hoặc làm phiền bạn học xung quanh để nhờ giải thích lại từ đầu*, dẫn đến *việc đành ngồi im "chịu trận", vờ như mình đang hiểu bài nhưng thực chất là không thu nạp được kiến thức nào*.

**Giả thuyết nhóm chọn để điều tra trước:** A
**Lý do chọn:** random (chưa có cơ sở loại trừ rõ ràng, chọn ngẫu nhiên để bắt đầu điều tra).

### Evidence

| | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ/bác bỏ |
|---|---|---|
| **Situation có thật** | Nhiều người đi trễ vì khoảng cách, mệt mỏi buổi sáng | Tỉ lệ điểm danh cao |
| **Pain có ý nghĩa** | Học viên phản hồi trong form đánh giá: "Vào muộn một tí là đoạn sau nghe như vịt nghe sấm". Điểm bài test cuối giờ của nhóm đi muộn thấp hơn hẳn | Phỏng vấn cho thấy học viên nói: "Vào muộn cũng không sao, em đọc lướt slide hiện tại là tự hiểu được bài" |
| **Workaround tồn tại** | Quan sát thấy học viên liên tục nhắn tin riêng hỏi bạn bè xin vở, hoặc mở tab ẩn danh lướt Google tìm định nghĩa trong lúc giảng viên đang nói | (tương tự — chưa có case phản chứng) |
| **Consequence tồn tại** | Tỷ lệ thoát lớp (drop-off) giữa chừng tăng vọt ở nhóm vào muộn | Nhóm vào muộn vẫn nộp bài tập đầy đủ và đạt điểm cao bình thường |
| **Pattern có lặp** | Hành vi này xuất hiện liên tục qua nhiều buổi học và ở nhiều môn học có tính logic tuyến tính khác nhau | Chỉ xảy ra ở đúng 1 buổi học do sự cố đứt cáp mạng diện rộng |

### Chốt Problem Hypothesis và park solution

**Problem Hypothesis mang sang Chặng 2:**
> Khi *vào lớp online/offline muộn và bỏ lỡ 20-30 phút đầu giờ*, học viên gặp khó khăn trong việc *bắt nhịp với bài giảng* vì *bị hổng các khái niệm nền tảng vừa được giảng viên giải thích ở đầu buổi*, dẫn đến việc *họ không thể tiếp thu phần còn lại của buổi học, cảm thấy chán nản và lãng phí thời gian*.

- **Điều gì phải đúng để giả thuyết đứng vững:** Cấu trúc bài giảng phải có tính tuyến tính (kiến thức đầu giờ là nền tảng bắt buộc để hiểu kiến thức giữa/cuối giờ).
- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:** Học viên vào muộn có động lực thực sự muốn học, chứ không phải vào điểm danh đối phó.

**Solution Parking Lot:**

| Hướng giải quyết | AI / Không AI |
|---|---|
| 1. Late-comer Recap Sheet: Giảng viên tải lên 1 trang tóm tắt từ khóa của buổi học trước khi lên lớp. Hệ thống tự động pop-up tài liệu này cho người vào muộn | Không sử dụng AI |
| 2. Real-time Summary Bot: Bot tự động đọc transcript của giảng viên trong 30 phút đầu, tóm tắt thành 3 gạch đầu dòng cốt lõi và gửi riêng (private message) cho học viên ngay khi họ vừa tham gia lớp | Có |
| 3. AI Q&A Radar: Cho phép người vào muộn gõ câu hỏi vào khung chat riêng tư. AI dùng RAG quét nội dung bài giảng từ đầu giờ để trả lời ngay lập tức mà không cần làm phiền giảng viên hay bạn học | Có |

### Big 3 cho Case A (Chặng 2 — Phần 1)

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm thay đổi nhận định? |
|---|---|---|---|
| 1 | Learner thực sự bỏ cuộc vì không hiểu khái niệm nền tảng | Learner có từng dừng/skip bài vì không hiểu → % bỏ cuộc ở điểm này | Nếu lý do bỏ cuộc không phải nền tảng mà là khác (tụt lực, bận, giao diện khó) → nhóm cần pivot |
| 2 | Learner muốn giải thích personalized (không chung chung) | Learner đã từng tìm giải thích khác → họ thấy giải thích ban đầu thiếu gì | Nếu learner thỉnh thoảng không cần giải thích thêm (hiểu từ lần đầu) → pain này không universal |
| 3 | Learner cần giải thích ngay (trong vòng 30 giây) | Learner chịu đợi bao lâu → họ muốn giải thích trong bao lâu | Nếu learner chấp nhận chờ 5–10 phút → "immediate" có thể không phải critical requirement |

---

## 3. Conversation Guide (phiên bản cuối, sau khi luyện tập)

**Đối tượng phỏng vấn:** Learner đã từng gặp khó với bài học trong 3 tuần vừa rồi.

**Recruitment Check (1 câu)**
1. "Bạn có từng gặp một khái niệm trong bài học mà đọc xong vẫn không hiểu không?"
   *(Nếu "không" → dừng phỏng vấn, không đủ điều kiện)*

**Story Opener (1 câu)**
2. "Kể cho tôi nghe về lần gần đây nhất khi bạn đang học một bài mà bị stuck vì không hiểu một khái niệm nào đó?"

**Big 3 — Câu hỏi chính (3 câu)**
3. "Lúc đó bạn đã quyết định bỏ hẳn bài đó, hay chỉ tạm gác lại?" *(Kiểm chứng Big 3 #1 — có thực sự bỏ cuộc không)*
4. "Khi không hiểu, bạn đã thử tìm giải thích ở đâu trước tiên? Vì sao bạn chọn nơi đó?" *(Kiểm chứng Big 3 #2 — nhu cầu giải thích personalized)*
5. "Bạn đã chờ/cố gắng trong bao lâu trước khi bạn muốn từ bỏ hoàn toàn?" *(Kiểm chứng Big 3 #3 — mức độ cần "ngay lập tức")*

**Probe Bank — Đào sâu hành vi (7 câu)**
6. "Lúc đó chuyện gì xảy ra tiếp theo?"
7. "Sau khi không hiểu, bạn đã làm gì tiếp theo?"
8. "Vì sao bạn chọn cách xử lý đó thay vì cách khác?"
9. "Phần nào của khái niệm đó khiến bạn thấy khó nhất?"
10. "Bạn đã thử cách nào khác để hiểu chưa? Kết quả thế nào?"
11. "Việc không hiểu được khái niệm đó kéo theo hậu quả gì cho bạn? (Ví dụ: điểm số, thời gian, cảm giác)"
12. "Lần gần nhất trước đó bạn gặp tình huống tương tự là khi nào?"

**Câu hỏi bổ sung — Đào sâu Pain & Context (3 câu)**
13. "Nếu lúc đó có ai đó ngồi cạnh giải thích lại từ đầu, bạn nghĩ điều đó có giúp được không? Vì sao?" *(Kiểm chứng giá trị của "refresher" mà không lộ solution)*
14. "Bạn có nhớ chính xác câu/từ nào trong bài khiến bạn bị vướng không?" *(Tìm chi tiết cụ thể, tránh trả lời chung chung)*
15. "Nếu phải chọn, điều gì bạn ước có sẵn ngay lúc đó để giúp bạn tiếp tục học?" *(Câu hỏi mở — để họ tự nói ra nhu cầu, không dẫn dắt về solution)*

---

## 4. Practice Reflection (Chặng 4)


**1. Câu hỏi nào hoạt động tốt / không tốt như mong đợi?**
Story Opener (câu 2) hoạt động tốt — người được phỏng vấn kể ngay được một tình huống cụ thể mà không cần gợi ý thêm. Ngược lại, câu 13 ("nếu có ai đó ngồi cạnh giải thích lại...") dễ bị hiểu nhầm là đang hỏi ý kiến về một giải pháp cụ thể, khiến người trả lời bắt đầu góp ý về tính năng thay vì mô tả pain thật của họ — cần nhắc lại rằng đây chỉ là câu hỏi giả định để đo giá trị, không phải đang giới thiệu sản phẩm.

**2. Điều gì khiến bạn bất ngờ trong buổi luyện tập?**
Bất ngờ lớn nhất là người luyện tập không "bỏ cuộc" theo nghĩa dừng hẳn như giả thuyết ban đầu, mà thường "tạm gác lại" rồi quay về sau — điều này khác với Pain Hypothesis A vốn giả định về việc mất hẳn động lực. Điều đó cho thấy câu hỏi kiểm chứng Big 3 #1 (câu 3) thực sự cần thiết, vì nếu chỉ dựa vào giả thuyết ban đầu sẽ dễ hiểu sai mức độ nghiêm trọng của pain.

**3. Bạn sẽ thay đổi gì trong Conversation Guide sau buổi luyện tập này?**
Sẽ thêm một câu hỏi ngay sau Story Opener để phân biệt rõ giữa "gác lại tạm thời" và "bỏ hẳn", vì ranh giới này ảnh hưởng trực tiếp đến việc đánh giá Big 3 #1. Ngoài ra sẽ diễn đạt lại câu 13 để tránh dẫn dắt về giải pháp cụ thể, giữ đúng nguyên tắc "câu hỏi mở, không lộ solution" đã đặt ra từ đầu.

---

## 5. AI Support Log

> Khung do AI gợi ý — nội dung cụ thể (những gì AI thực sự hỗ trợ, chỗ nào sai/hời hợt, cách bạn tự sửa) do người thực hiện tự hoàn thiện dựa trên trải nghiệm thật khi làm bài.

### AI đã hỗ trợ những gì?
- Gợi ý cấu trúc Problem Hypothesis Brief
- Soạn nháp câu hỏi phỏng vấn
- Tổng hợp nội dung từ file draft thành README

### Điểm AI làm sai hoặc hời hợt
- Ổn, chỉ là không nắm rõ được thực tế

### Bạn đã tự sửa như thế nào?
- Tự sửa theo ý hiểu, trải nghiệm, kiến thức của bản thân

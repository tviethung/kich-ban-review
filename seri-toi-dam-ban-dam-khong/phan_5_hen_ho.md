# Tôi dám!Bạn dám không? — PHẦN 5 · Hẹn Hò – Hò hẹn

> Chuyển 1:1 từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri_Tôi dám, bạn dám không\Phần 5. Hẹn Hò - Hò hẹn.docx` (sinh bằng `_gen_tu_docx.py`, không biên tập nội dung). Sơ đồ vẽ đúng cấu trúc bản gốc: mỗi tập 4 shot chung → chọn A/B/C → 3 shot nhánh, các nhánh hội tụ ở tập kế và chỉ mang trạng thái (history, L/Q/R, ngân sách…). Tập 13–15 của seri.

**Thể loại:** Hài hước đời thường • Tương tác • Động viên • Không phán xét · live-action 9:16 (đề xuất của bản gốc)

**Cơ chế:** 3 tập × (4 shot chung 22s → chọn A/B/C → 3 shot nhánh 18s) ≈ 40s/tập · A = Lên tiếng (L), B = Quan sát (Q), C = Ranh giới / chuẩn bị (R) · không có lựa chọn thắng/thua

### Sơ đồ phân nhánh PHẦN 5 · Hẹn Hò – Hò hẹn
```mermaid
flowchart TD
    S01["S01 · Tập 13 · Ai sẽ nhắn tin trước?"]
    S01 --> C1{"LỰA CHỌN 1: Bạn dám không?"}
    C1 -->|"1A · Chủ động nhắn tin rủ đối phương đi uống…"| S01_A["S01_A · Nhánh 1A"]
    C1 -->|"1B · Tiếp tục chờ đối phương nhắn trước."| S01_B["S01_B · Nhánh 1B"]
    C1 -->|"1C · Gửi một câu hỏi tự nhiên để bắt đầu cuộ…"| S01_C["S01_C · Nhánh 1C"]
    S02["S02 · Tập 14 · Buổi hẹn không như tưởng tượng"]
    S01_A --> S02
    S01_B --> S02
    S01_C --> S02
    S02 --> C2{"LỰA CHỌN 2: Bạn dám không?"}
    C2 -->|"2A · Chủ động chuyển chủ đề sang sở thích ch…"| S02_A["S02_A · Nhánh 2A"]
    C2 -->|"2B · Tiếp tục lắng nghe cho hết buổi hẹn."| S02_B["S02_B · Nhánh 2B"]
    C2 -->|"2C · Lịch sự kết thúc buổi hẹn sớm."| S02_C["S02_C · Nhánh 2C"]
    S03["S03 · Tập 15 · Từ chối lời tỏ tình"]
    S02_A --> S03
    S02_B --> S03
    S02_C --> S03
    S03 --> C3{"LỰA CHỌN 3: Bạn dám không?"}
    C3 -->|"3A · Thành thật từ chối một cách nhẹ nhàng."| S03_A["S03_A · Nhánh 3A"]
    C3 -->|"3B · Xin thêm thời gian để suy nghĩ."| S03_B["S03_B · Nhánh 3B"]
    C3 -->|"3C · Nói rõ mong muốn chỉ duy trì tình bạn,…"| S03_C["S03_C · Nhánh 3C"]
    END_P5(["KẾT PHẦN 5 · Recap phần"])
    S03_A --> END_P5
    S03_B --> END_P5
    S03_C --> END_P5
```

### Tuyến nhân vật

02 / HỒ SƠ NHÂN VẬT

AN • Nguyễn Mai An

Ngoại hình và đặc điểm cơ thể  Nữ, 22 tuổi, 162 cm; sinh viên năm cuối, thực tập thiết kế bán thời gian. Dáng người trung bình hơi nhỏ, vai xuôi, khuôn mặt oval, má tròn nhẹ, mắt nâu đen hình hạnh nhân, lông mày ngang mềm, mũi nhỏ sống thấp, môi hồng tự nhiên. Da trung bình sáng tông ấm; tóc đen nâu ngang vai, ngôi lệch trái 6:4, một lọn kẹp sau tai trái. Nốt ruồi nhỏ dưới mắt phải. Không đổi đặc điểm giữa các phần.

Tính cách, động cơ, biểu cảm và giọng  Hay quan sát, hài hước trong đầu, ngại làm phiền; không yếu đuối. Muốn giữ hòa khí nhưng cũng cần ngân sách và thời gian. Khi ngại, chạm ngón cái vào ngón trỏ, nhìn xuống một nhịp rồi nhìn lại; giọng nữ Bắc nhẹ, rõ, tốc độ vừa. VO nói tự nhiên như kể chuyện với bạn, miệng khép khi VO.

Trang phục khóa theo phần  AN-M: áo thun kem, cardigan xanh sage, jean xanh nhạt ống đứng, sneaker trắng, túi vải be vai trái. AN-W: sơ mi xanh nhạt, quần âu than, loafer đen, túi tote đen. AN-S: áo thun trắng, sơ mi khoác xanh denim, quần đen, balô xám. AN-F: áo len mỏng màu gạch, quần jean sẫm, sneaker trắng, túi đeo chéo nâu. Kẹp tóc đen và điện thoại màu xanh xám cố định. AN-D0 (5.1): áo thun cotton hồng bụi, quần dài mặc nhà kem, dép vải; AN-D1 (5.2): blouse kem cổ vuông kín, cardigan hồng đất, quần âu nâu nhạt, giày bệt kem, túi nâu P27; AN-D2 (5.3): sơ mi xanh sage, quần jean xanh đậm, sneaker trắng, P27. AN-O (6.1–6.3): áo thun trắng ngà, sơ mi khoác xanh dương nhạt, quần jean xanh vừa, sneaker trắng, túi canvas be P41. Tất cả giữ kẹp tóc đen, nốt ruồi dưới mắt phải, tóc ngôi trái 6:4 và điện thoại P13.

Bộ reference cần tạo

Ảnh full body chính diện, 3/4 trái, 3/4 phải, profile và sau lưng; close-up mặt trung tính, vui nhẹ, ngại, tập trung, ngạc nhiên, mệt. Tạo turnaround đồng nhất chiều cao và tỉ lệ. Mỗi bộ trang phục có full body riêng; giữ mặt, nốt ruồi, ngôi tóc, chiều dài tóc và ốp điện thoại.

Biểu cảm và chuyển động

Trung tính: môi khép, mắt nhìn người đối diện. Ngại: hạ mắt 0,5 giây, ngón cái chạm ngón trỏ, thở ra. Quyết định: nâng cằm nhẹ, nhìn thẳng, nói rõ. Hài: một nhịp nhìn đạo cụ, không trợn mắt quá mức. Không dùng diễn xuất giật gân hoặc khóc vô cớ.

Quy tắc nhận diện

An là cùng một người qua cả sáu phần; học và làm bán thời gian ở các ngày khác nhau. Khi thoại NPC, An không mấp máy môi. Khi đọc VO, chỉ có phản ứng mắt/tay. Không đổi tuổi, vóc dáng, màu da, khuôn mặt hoặc các chi tiết bất biến qua shot.

02 / HỒ SƠ NHÂN VẬT

Đi hẹn hò

HU • Trần Quang Huy

Ngoại hình và trang phục  Nam, 24 tuổi, 175 cm; thân cân đối, vai vừa, mặt chữ điền mềm, da vàng ấm, mắt nâu mí lót, mũi thẳng, tóc đen ngắn rẽ 7:3, không râu. Áo sơ mi xanh olive nhạt, áo thun trắng trong, quần kaki nâu, sneaker kem; đồng hồ P34 tay trái.

Tính cách / động cơ / diễn xuất  Bạn quen qua lớp kỹ năng; thích nói về dự án nhiếp ảnh, hồi hộp nên kể dài, không cố tình lấn át. Giọng Bắc trẻ hơi nhanh; lúc nghe đặt hai tay trên bàn, nhìn An. Muốn hiểu người đối diện, chưa mặc định quan hệ yêu đương.

Continuity  5.1 chỉ hiện tên/chat giả lập; 5.2 Huy ngồi phải, giữ nguyên trang phục, chỉ uống ly bên phải. Cuộc hẹn 5.2 đã có từ trước, không phụ thuộc việc gửi thêm tin ở 5.1.

NA • Lê Hoài Nam

Ngoại hình và trang phục  Nam, 23 tuổi, 172 cm; dáng gầy, vai hẹp, mặt oval dài, da sáng vừa, mắt nâu, tóc đen mái rủ tự nhiên, không kính/râu. Áo khoác denim xanh nhạt, áo thun xám, quần đen, giày vải trắng.

Tính cách / động cơ / diễn xuất  Bạn quen từ câu lạc bộ, thích An nhưng muốn lời đáp thật. Nói nhỏ, ngừng một nhịp khi hồi hộp, tay giữ giấy gói hoa. Tôn trọng câu trả lời; có thể buồn và cần khoảng cách, không gây áp lực.

Continuity  5.3 khác Huy; đứng phải ghế đá, không chạm An nếu chưa được đồng ý. Hoa giữ trong tay Nam nếu An không nhận.

TR • Trâm

Ngoại hình và trang phục  Nữ, 24 tuổi, 158 cm, dáng nhỏ, mặt tròn, da trung bình ấm, tóc đen búi gọn, mắt đen, không kính. Áo polo kem, tạp dề nâu đậm, quần đen, giày đen.

Tính cách / động cơ / diễn xuất  Nhân viên quán cà phê, làm việc nhanh nhưng nói nhẹ, tôn trọng không gian riêng. Chủ yếu xuất hiện hậu cảnh, không bình luận chuyện hẹn hò.

Continuity  5.2 ở quầy sau phải; phục vụ đúng hai ly, không tự thêm món.

Reference: full body trước, 3/4, sau lưng; cận mặt trung tính, cười nhẹ, bối rối; giữ tỷ lệ cơ thể và chi tiết nhận diện.

### S01 · Tập 13 / C5.1 • Ai sẽ nhắn tin trước?

Thiết lập  BG-D01 | AN / HU (chat) | P13, P29, P30

Mục tiêu / xung đột  Muốn mở lời với Huy mà không biến tin nhắn thành bài thi. Hai người đã có lịch cà phê thứ Bảy; An muốn trò chuyện thêm.

Manh mối / bất ngờ  Tin nhắn không phải lời cam kết; lịch hẹn vẫn tồn tại dù chọn chờ. Hài bằng sticker tưởng tượng đám cưới rồi chia tay, không tạo cảnh thật.

Cảnh chung • 22 giây

C5.1-S01  |  5s  WS | An ngồi mép giường, đèn bàn sáng; điện thoại trên tay phải, đồng hồ UI 20:30. Foley quạt nhẹ.

C5.1-S02  |  6s  ECU | Chat Huy; An gõ “Cuối tuần…” rồi xóa, ngón tay dừng trên nút gửi.

C5.1-S03  |  6s  CU | An nhìn trần. VO: “Chưa nhắn mà trong đầu đã cưới rồi chia tay.” Overlay nhẫn và giấy chia tay kiểu doodle, không đổi nhân vật.

C5.1-S04  |  5s  MCU | An nhìn lại lịch cà phê đã xác nhận, hít nhẹ. VO: “Một tin nhắn thôi mà.” Freeze UI.

UI: “Bạn dám không?” — giữ khung, tắt VO; hiện đủ 3 phương án, không giới hạn thời gian.

**[LỰA CHỌN 1 · Ai sẽ nhắn tin trước?]**

* **1A** · Chủ động nhắn tin rủ đối phương đi uống cà phê.
* **1B** · Tiếp tục chờ đối phương nhắn trước.
* **1C** · Gửi một câu hỏi tự nhiên để bắt đầu cuộc trò chuyện.

Chuyển cảnh: C5.2. Lưu history, trạng thái và lựa chọn.


### S01_A · Nhánh 1A — Chủ động nhắn tin rủ đối phương đi uống cà phê.

A  |  Chủ động nhắn tin rủ đối phương đi uống cà phê.

C5.1-A1  |  7s  ECU | An gõ: “Hôm nào rảnh mình uống cà phê thêm nhé?” rồi gửi.

C5.1-A2  |  6s  CU | Chat phản hồi: “Được, thứ Bảy gặp rồi tính nha.” An mỉm cười.

C5.1-A3  |  5s  MS | An đặt điện thoại lên giường, VO: “Ủa, không cần viết luận văn.”

Hậu quả / về sau  Có thêm lời mời, chưa chốt buổi thứ hai; An đã nói mong muốn nhưng phải chấp nhận khả năng đối phương bận.

Lời động viên UI  Bạn có thể mở lời mà không cần biết trước câu trả lời. [Lên tiếng]


### S01_B · Nhánh 1B — Tiếp tục chờ đối phương nhắn trước.

B  |  Tiếp tục chờ đối phương nhắn trước.

C5.1-B1  |  7s  CU | An xóa bản nháp, khóa màn hình.

C5.1-B2  |  6s  MS | An mở sách đọc, điện thoại im lặng trên giường.

C5.1-B3  |  5s  ECU | Lịch thứ Bảy vẫn còn. VO: “Để hôm khác cũng được.”

Hậu quả / về sau  Không tạo thêm áp lực, nhưng không biết đối phương nghĩ gì; cuộc hẹn cũ vẫn giữ nguyên.

Lời động viên UI  Chưa muốn nhắn cũng là một lựa chọn có ý thức. [Quan sát]


### S01_C · Nhánh 1C — Gửi một câu hỏi tự nhiên để bắt đầu cuộc trò chuyện.

C  |  Gửi một câu hỏi tự nhiên để bắt đầu cuộc trò chuyện.

C5.1-C1  |  7s  ECU | An gõ: “Huy hay chụp ảnh bằng máy gì vậy?” rồi gửi.

C5.1-C2  |  6s  CU | Chat trả lời: “Máy cũ thôi, thứ Bảy mình kể.” An cười nhẹ.

C5.1-C3  |  5s  MS | An lưu chủ đề nhiếp ảnh vào ghi chú; VO: “Bắt đầu bằng một câu thôi.”

Hậu quả / về sau  Có chủ đề chung, ít áp lực hơn; chưa bộc lộ trực tiếp ý muốn hẹn thêm.

Lời động viên UI  Bạn có thể bắt đầu bằng điều khiến mình thấy tự nhiên. [Ranh giới / chuẩn bị]


### S02 · Tập 14 / C5.2 • Buổi hẹn không như tưởng tượng

Thiết lập  BG-D02 | AN / HU / TR | P13, P27, P31, P32, P34, P35

Mục tiêu / xung đột  An muốn có một cuộc trò chuyện hai chiều. Huy kể dự án ảnh liên tục, không nhận ra An chưa có lượt nói.

Manh mối / bất ngờ  Huy không cố ý; ly đá tan là đồng hồ hài. Overlay tóc bạc trong tưởng tượng, không biến tóc thật.

Cảnh chung • 22 giây

C5.2-S01  |  5s  WS | An trái, Huy phải ở bàn tròn; Trâm qua nền. Hai ly đúng vị trí, ánh chiều từ trái.

C5.2-S02  |  6s  MS | Huy: “Rồi mình đổi ống kính, chỉnh màu, xong lại…” An gật nhẹ, môi khép.

C5.2-S03  |  6s  ECU | Đá trong ly An tan, đồng hồ Huy chỉ 15:25; âm thanh tích tắc phóng đại.

C5.2-S04  |  5s  CU | An nhìn ly. VO: “Chắc tới lúc tóc bạc mình mới được kể.” Overlay nét tóc bạc trên khung, trả về thực tế rồi dừng.

UI: “Bạn dám không?” — giữ khung, tắt VO; hiện đủ 3 phương án, không giới hạn thời gian.

**[LỰA CHỌN 2 · Buổi hẹn không như tưởng tượng]**

* **2A** · Chủ động chuyển chủ đề sang sở thích chung.
* **2B** · Tiếp tục lắng nghe cho hết buổi hẹn.
* **2C** · Lịch sự kết thúc buổi hẹn sớm.

Chuyển cảnh: C5.3. Lưu history, trạng thái và lựa chọn.


### S02_A · Nhánh 2A — Chủ động chuyển chủ đề sang sở thích chung.

A  |  Chủ động chuyển chủ đề sang sở thích chung.

C5.2-A1  |  7s  MCU | An: “Mình cũng thích ảnh. Hay mình kể về chỗ mình muốn chụp nhé?”

C5.2-A2  |  6s  2S | Huy dừng tay: “Ừ, nãy giờ mình nói nhiều quá. Bạn kể đi.”

C5.2-A3  |  5s  MS | An kể ngắn, Huy lắng nghe; VO: “Cuối cùng micro đã được chuyền.”

Hậu quả / về sau  Cuộc trò chuyện cân bằng hơn; phải chủ động ngắt lời một cách lịch sự. An có thêm dữ kiện về sự tương hợp.

Lời động viên UI  Nhu cầu được lắng nghe cũng đáng được nói ra. [Lên tiếng]


### S02_B · Nhánh 2B — Tiếp tục lắng nghe cho hết buổi hẹn.

B  |  Tiếp tục lắng nghe cho hết buổi hẹn.

C5.2-B1  |  7s  MS | An gật, nhấp latte; Huy kể nốt dự án, môi An khép.

C5.2-B2  |  6s  ECU | Hóa đơn đến; An thanh toán 55.000đ phần mình.

C5.2-B3  |  5s  WS | Hai người chào ở cửa. VO: “Mình biết rất nhiều về ống kính. Về mình thì… chưa.”

Hậu quả / về sau  Buổi hẹn kết thúc êm, nhưng An chưa chia sẻ nhiều; có thể cân nhắc có muốn gặp lại hay không.

Lời động viên UI  Bạn có thể quan sát cảm giác của mình rồi quyết định sau. [Quan sát]


### S02_C · Nhánh 2C — Lịch sự kết thúc buổi hẹn sớm.

C  |  Lịch sự kết thúc buổi hẹn sớm.

C5.2-C1  |  7s  MCU | An: “Hôm nay mình hơi mệt, mình xin phép về sớm nhé.”

C5.2-C2  |  6s  MS | Huy: “Ừ, bạn về nghỉ nhé.” An thanh toán phần mình, cầm túi.

C5.2-C3  |  5s  WS | An rời cửa trái. VO: “Kết thúc sớm không cần một lý do hoành tráng.”

Hậu quả / về sau  Giữ năng lượng, mất cơ hội tìm hiểu thêm trong buổi này; không có nghĩa phải hẹn lại.

Lời động viên UI  Bạn có quyền kết thúc một buổi gặp khi cần. [Ranh giới / chuẩn bị]


### S03 · Tập 15 / C5.3 • Từ chối lời tỏ tình

Thiết lập  BG-D03 | AN / NA | P13, P27, P33

Mục tiêu / xung đột  Nam bày tỏ tình cảm; An không có cảm xúc tương tự. Mục tiêu là phản hồi chân thành và không tạo kỳ vọng sai.

Manh mối / bất ngờ  Nam có thể buồn mà vẫn tôn trọng An; không liên hệ kết quả buổi hẹn Huy với tình cảm Nam.

Cảnh chung • 22 giây

C5.3-S01  |  5s  WS | An và Nam đứng cách nhau cạnh ghế; đường đi mở về trái, nắng chiều dịu.

C5.3-S02  |  6s  ECU | Nam giữ bó cúc, ngón tay hơi siết giấy; không đưa sát mặt An.

C5.3-S03  |  6s  MS | Nam: “Mình thích bạn. Bạn có muốn tìm hiểu mình không?” An lắng nghe.

C5.3-S04  |  5s  CU | An thở nhẹ. VO: “Mình không thể bật tình cảm như bật Wi-Fi.” Dừng UI.

UI: “Bạn dám không?” — giữ khung, tắt VO; hiện đủ 3 phương án, không giới hạn thời gian.

**[LỰA CHỌN 3 · Từ chối lời tỏ tình]**

* **3A** · Thành thật từ chối một cách nhẹ nhàng.
* **3B** · Xin thêm thời gian để suy nghĩ.
* **3C** · Nói rõ mong muốn chỉ duy trì tình bạn, nếu cả hai đều thoải mái.

Kết phần 5: recap, tiếp Phần 6 hoặc chọn tập khác.


### S03_A · Nhánh 3A — Thành thật từ chối một cách nhẹ nhàng.

A  |  Thành thật từ chối một cách nhẹ nhàng.

C5.3-A1  |  7s  MCU | An: “Cảm ơn bạn, nhưng mình không có cảm xúc theo hướng đó.”

C5.3-A2  |  6s  MS | Nam buồn nhẹ, hạ bó hoa: “Ừ, cảm ơn bạn đã nói thật.”

C5.3-A3  |  5s  WS | Hai người chào, An rời trái; Nam giữ hoa.

Hậu quả / về sau  Rõ ràng ngay, Nam có thể cần thời gian; tránh tạo hy vọng sai và giữ sự tôn trọng.

Lời động viên UI  Thành thật không đồng nghĩa với lạnh lùng. [Lên tiếng]


### S03_B · Nhánh 3B — Xin thêm thời gian để suy nghĩ.

B  |  Xin thêm thời gian để suy nghĩ.

C5.3-B1  |  7s  MCU | An: “Mình cần thêm thời gian, nhưng bạn đừng chờ như một lời hứa nhé.”

C5.3-B2  |  6s  MS | Nam: “Được, khi nào sẵn sàng thì nói.” Anh giữ bó hoa.

C5.3-B3  |  5s  CU | An ghi nhắc phản hồi trong hai ngày, VO: “Mình cần nói rõ, không để người ta chờ mãi.”

Hậu quả / về sau  Giảm áp lực tức thì, còn cuộc nói chuyện chưa hoàn tất. Lưu việc cần phản hồi rõ ràng, không mặc định Nam chờ vô hạn.

Lời động viên UI  Bạn được phép xin thời gian, miễn không biến nó thành lời hứa mơ hồ. [Quan sát]


### S03_C · Nhánh 3C — Nói rõ mong muốn chỉ duy trì tình bạn, nếu cả hai đều thoải mái.

C  |  Nói rõ mong muốn chỉ duy trì tình bạn, nếu cả hai đều thoải mái.

C5.3-C1  |  7s  MCU | An: “Mình chỉ muốn làm bạn, nếu bạn cũng thấy thoải mái.”

C5.3-C2  |  6s  MS | Nam: “Mình cần một chút thời gian đã.” An gật, không tiến gần.

C5.3-C3  |  5s  WS | An: “Ừ, mình tôn trọng.” Hai người rời theo hai hướng, Nam giữ hoa.

Hậu quả / về sau  Giữ khả năng làm bạn nhưng không ép Nam duy trì kết nối; cả hai có thể cần khoảng cách.

Lời động viên UI  Ranh giới của bạn và của người khác đều quan trọng. [Ranh giới / chuẩn bị]

### KẾT CỤC PHẦN 5

#### END_P5 · KẾT PHẦN 5 – Recap phần *(recap UI, không gán thắng/thua)*

Kết phần 5: recap, tiếp Phần 6 hoặc chọn tập khác.

06 / CONTINUITY • KẾT PHẦN

Nối cảnh và lượt chơi mẫu

5.1 A gửi lời mời bổ sung, B không gửi, C hỏi sở thích. Lịch gặp Huy thứ Bảy cố định từ trước; không tự tạo tin nhắn đã gửi ở B. 5.2 A trò chuyện hai chiều, B kết buổi bình thường, C rời sớm; không mặc định có buổi hẹn tiếp theo. 5.3 A/C từ chối, B ghi nhắc phản hồi trong hai ngày; Nam không phải Huy. Không ghép ảnh hai NPC hoặc thay tóc/áo An giữa shot.

Lượt chơi mẫu

Tôi chọn 5.1C → 5.2A → 5.3C. Tôi hỏi về máy ảnh, chủ động chuyển chủ đề trong buổi hẹn, nói với Nam rằng chỉ muốn làm bạn và tôn trọng khoảng cách của Nam. L=1, R=2. Chưa giả định Huy trở thành người yêu.

Kết từng tập / kết phần

Recap UI hiển thị hành động đã chọn, một lợi ích và một đánh đổi. Không đánh giá A/B/C là thắng/thua. Hành động tự nhập trả kết quả văn bản nếu không có clip phù hợp. Tập độc lập chỉ tính dữ liệu đã chơi.

Sản xuất: đã viết toàn bộ lựa chọn cố định và shot list; chưa tạo ảnh reference, video AI, prompt riêng hoặc engine tương tác.

---

## PHỤ LỤC SẢN XUẤT (bản gốc)

FILE 05 / PHẦN 5 • HỒ SƠ SẢN XUẤT

TÔI DÁM  
BẠN DÁM KHÔNG?

PHẦN 05 • ĐI HẸN HÒ

3 tập phim ngắn • 9 nhánh lựa chọn • 39 shot cơ sở

Danh mục tập phim

Tập 13 / C5.1 • Ai sẽ nhắn tin trước? | 13 shot

Tập 14 / C5.2 • Buổi hẹn không như tưởng tượng | 13 shot

Tập 15 / C5.3 • Từ chối lời tỏ tình | 13 shot

Cách phát hành

4 shot chung (22 giây) → 3 nút chọn → 3 shot nhánh (18 giây) → recap hoặc tập kế. 40 giây/tập, 2 phút/phần, chưa tính UI. Từng tập xem độc lập được; không cần quay 27 tuyến đầy đủ.

Trạng thái mặc định

An đã hẹn cà phê với Huy từ trước; chưa gửi tin mới. Nam là bạn khác, không liên quan lịch hẹn.

Sáng tác bổ sung theo hai chủ đề đã duyệt; giữ nguyên nhận diện và quy chuẩn từ Master Bible.

01 / CẤU TRÚC

Thiết kế tương tác và sản xuất

Trình tự: 1.1 → 1.2 → 1.3 → 2.1 → 2.2 → 2.3 → 3.1 → 3.2 → 3.3 → 4.1 → 4.2 → 4.3 → 5.1 → 5.2 → 5.3 → 6.1 → 6.2 → 6.3 → tổng kết. Mỗi tình huống có 4 shot mở chung, 3 nút A/B/C, mỗi nhánh có 3 shot riêng và một thông điệp. Không lặp 3^18 tuyến phim đầy đủ: các nhánh hội tụ ở tình huống kế tiếp, mang trạng thái theo. Người chơi có thể chơi từng phần riêng hoặc toàn bộ series.

Quy tắc trạng thái

Lưu history[scene] = A/B/C hoặc hành động tự nhập, số lần lên tiếng (L), quan sát/chọn im lặng (Q), giữ ranh giới hoặc chuẩn bị (R), ngân sách chợ, đồ đã mua, việc đã nhận và thời hạn, cách chia bài nhóm, quán ăn và chi phí, giờ về, chat Huy, trạng thái cuộc hẹn, phản hồi Nam, kiểu bữa trưa, ảnh và vé rạp. A/B/C không phải thứ hạng. “+1 điểm dám” ở 1.1A giữ từ bản gốc, dùng như dấu mốc riêng, không trừ điểm người chọn B. Các nhánh khác lưu dấu mốc tương ứng, không xếp hạng người chơi.

Mỗi phần kết bằng một recap UI gồm ba hành động đã chọn, một lợi ích và một đánh đổi; cho xem lại cảnh nếu muốn. Hành động tự nhập được kiểm tra tính hợp lý trong bối cảnh, ghi lại trạng thái và trả kết quả bằng lời thoại/VO văn bản; dùng clip gần nhất nếu khớp, nếu không thì dùng khung giữ trung tính + chữ. Không tuyên bố có video riêng cho mọi hành động tự do.

Quy chuẩn hình ảnh và âm thanh

Đề xuất live-action điện ảnh hiện đại, dọc 9:16, 1080 × 1920, 24fps, màu trung thực, độ tương phản vừa, nét mặt tự nhiên. WS = toàn cảnh; MS = trung cảnh; MCU = cận vừa; CU = cận; ECU = đặc tả; 2S = hai người. Trục 180° khóa theo từng set. Lời thoại tiếng Việt; VO nội tâm không làm môi chuyển động. Thoại chỉ một người mỗi shot trừ đối đáp rõ; chèn chữ/menu/UI bằng hậu kỳ. Nhạc nhẹ, âm thanh môi trường và khoảng lặng; không dùng tiếng cười chế giễu.

Thời lượng dự kiến

Shot chung 5/6/6/5 giây; mỗi nhánh 7/6/5 giây. 18 cảnh × 40 giây + 12 giây kết = 12 phút 12 giây/lượt, chưa tính chọn và recap. Tổng footage cơ sở 240 shot = 23 phút 24 giây (234 shot tình huống + 6 shot kết). Biến thể 4.2–4.3 có thể thêm 52 shot; tổng 292 nếu quay lại toàn bộ biến thể, chưa tính retake. Overlay tưởng tượng ghép trong shot, không tính clip riêng. Thoại dài có thể nới hoặc tách khi thu âm.

Mỗi đoạn clip: giữ người, tóc, trang phục, tỷ lệ, vị trí tay và đạo cụ; không tự đổi hướng ánh sáng, sinh chữ, tăng số đồ vật hoặc thay đổi khuôn mặt.

03 / HỒ SƠ BỐI CẢNH

Phần 05 • ĐI HẸN HÒ

BG-D01 • Phòng ngủ An

20:30 thứ Tư, phòng 3,5 × 4 m, trần 2,7 m; tường kem #EEE4D6, sàn gỗ sáng, giường 1,2 × 2 m bên trái, bàn 100 × 55 cm cạnh cửa sổ phải, rèm trắng, đèn bàn chụp vải Ø18 cm. An ngồi mép giường trái, điện thoại trước ngực, cửa phòng xa phải. Đèn 3000K từ phải, cửa sổ xanh tối nhẹ; máy 35 mm từ chân giường, giữ màn hình đúng hướng. Tạo plate trống cho chat và montage kết.

BG-D02 • Quán cà phê

15:00 thứ Bảy; phòng 7 × 5 m, cửa kính bên trái, tường kem/hồng đất, sàn gạch be, bàn tròn gỗ Ø65 cm cao 74 cm ở giữa, hai ghế lưng cong. An trái, Huy phải, lối ra sau trái, quầy Trâm hậu cảnh phải. Ánh cửa sổ ấm 4500K, đèn treo mờ; máy đặt phía lối đi, không đảo trục. Ly An trái, ly Huy phải, đá tan dần; ảo tưởng tóc bạc chỉ là graphic hậu kỳ trên cùng shot.

BG-D03 • Công viên

17:00 Chủ nhật; lối lát đá rộng 2,2 m, ghế gỗ 150 × 45 cm sát bồn cây bên phải, hàng cây xanh, đèn thấp, lối mở về trái. An đứng trái cạnh ghế, Nam phải cách 1,2 m; không có người vây quanh. Nắng chiều xuyên lá từ trái, bóng mềm, tông sage/kem. Máy 35 mm nhìn ngang chếch 15°; giữ vị trí bó hoa, hướng rời và khoảng cách cá nhân.

Tạo master wide nền trống, bản blocking, cận vật liệu, plate chữ/UI. Giữ hướng nguồn sáng và trục 180°; không tạo chữ bằng video AI.

04 / DANH MỤC ĐẠO CỤ

Phần 05 • Asset sử dụng

P29 • UI chat hẹn hò  Dùng P13, màn 6,1 inch; khung chat tên Huy, nền trắng kem, bong bóng xanh nhạt, giờ 20:30; bản nháp/gửi/không gửi/hỏi sở thích; chữ và thông báo thêm hậu kỳ. Không dùng số thật.

P30 • Đèn bàn và giường  Đèn chụp vải kem Ø18 × 25 cm, chân gỗ; ga kem, gối hồng 45 × 65 cm; bật xuyên 5.1, không thay vị trí.

P31 • Bộ hai ly cà phê  Hai ly thủy tinh Ø7 × 13 cm, An latte đá nâu sữa bên trái, Huy cà phê đen phải, ống hút giấy be; đá đầy/đá tan 1/3/nước uống dở, không hồi phục.

P32 • Menu cà phê  Bìa giấy kraft A5, chữ nâu, 2 trang, latte 55.000đ và cà phê đen 40.000đ; bản đóng/mở; chỉ chèn chữ hậu kỳ.

P33 • Bó hoa nhỏ  5 bông cúc trắng nhụy vàng, dài 28 cm, giấy kraft gấp, dây ruy băng sage 1 cm; Nam giữ, không trao mặc định; bản nguyên/đặt cạnh ghế nếu hai người đồng ý.

P34 • Đồng hồ Huy  Mặt tròn bạc Ø38 mm, dây da nâu 18 mm, kim đen; tay trái Huy, giờ 15:00–15:30, không đổi tay.

P35 • Hóa đơn cà phê  Giấy nhiệt 8 × 12 cm, latte 55.000đ, cà phê đen 40.000đ; An thanh toán phần mình, không hiển thị tài khoản; bản trên bàn/đã thu.

P13 và P27 giữ đúng bản gốc; P29/P37/P42 là lớp UI, không phải điện thoại mới. Reference: chính diện, 3/4, mặt sau, đặc tả chất liệu và trạng thái; nền trắng hoặc trong suốt.

### Ghi chú lệch chuẩn

* Chuyển 1:1, không thêm cờ, kết hay lời thoại. Dòng tiêu đề trang `05 / KỊCH BẢN • PHẦN 5` lặp lại ở đầu mỗi tập được bỏ; phần mở đầu, cấu trúc, bối cảnh, đạo cụ chuyển xuống phụ lục này.
* Các lựa chọn A/B/C hội tụ ở tập kế (đúng thiết kế bản gốc), nên công cụ kiểm tra có thể báo chúng là lựa chọn "chỉ mang trạng thái".
* Nhãn nút trong sơ đồ (Nhánh 1A…, Kiểm tra L/Q/R) là nhãn trang duyệt đặt; mã tập, shot, thoại giữ nguyên.

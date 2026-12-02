# Tôi dám!Bạn dám không? — PHẦN 3 · Đi học

> Chuyển 1:1 từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri_Tôi dám, bạn dám không\Phần 3. Đi học.docx` (sinh bằng `_gen_tu_docx.py`, không biên tập nội dung). Sơ đồ vẽ đúng cấu trúc bản gốc: mỗi tập 4 shot chung → chọn A/B/C → 3 shot nhánh, các nhánh hội tụ ở tập kế và chỉ mang trạng thái (history, L/Q/R, ngân sách…). Tập 07–09 của seri.

**Thể loại:** Hài hước đời thường • Tương tác • Động viên • Không phán xét · live-action 9:16 (đề xuất của bản gốc)

**Cơ chế:** 3 tập × (4 shot chung 22s → chọn A/B/C → 3 shot nhánh 18s) ≈ 40s/tập · A = Lên tiếng (L), B = Quan sát (Q), C = Ranh giới / chuẩn bị (R) · không có lựa chọn thắng/thua

### Sơ đồ phân nhánh PHẦN 3 · Đi học
```mermaid
flowchart TD
    S01["S01 · Tập 07 · Không hiểu bài nhưng ngại hỏi"]
    S01 --> C1{"LỰA CHỌN 1: Bạn dám không?"}
    C1 -->|"1A · Giơ tay hỏi lịch sự."| S01_A["S01_A · Nhánh 1A"]
    C1 -->|"1B · Im lặng, về nhà tự tìm hiểu."| S01_B["S01_B · Nhánh 1B"]
    C1 -->|"1C · Hỏi bạn bên cạnh trước, rồi mới quyết đ…"| S01_C["S01_C · Nhánh 1C"]
    S02["S02 · Tập 08 · Làm việc nhóm bị đùn đẩy"]
    S01_A --> S02
    S01_B --> S02
    S01_C --> S02
    S02 --> C2{"LỰA CHỌN 2: Bạn dám không?"}
    C2 -->|"2A · Nói trực tiếp trong nhóm: “Mình chia lạ…"| S02_A["S02_A · Nhánh 2A"]
    C2 -->|"2B · Làm hết để cho xong."| S02_B["S02_B · Nhánh 2B"]
    C2 -->|"2C · Nhắn riêng cho người đó trước, rồi mới…"| S02_C["S02_C · Nhánh 2C"]
    S03["S03 · Tập 09 · Muốn phát biểu nhưng sợ sai"]
    S02_A --> S03
    S02_B --> S03
    S02_C --> S03
    S03 --> C3{"LỰA CHỌN 3: Bạn dám không?"}
    C3 -->|"3A · Giơ tay và nói ngắn gọn ý của mình."| S03_A["S03_A · Nhánh 3A"]
    C3 -->|"3B · Im lặng."| S03_B["S03_B · Nhánh 3B"]
    C3 -->|"3C · Viết ý kiến ra giấy/chat trước, rồi mới…"| S03_C["S03_C · Nhánh 3C"]
    END_P3(["KẾT PHẦN 3 · Recap phần"])
    S03_A --> END_P3
    S03_B --> END_P3
    S03_C --> END_P3
```

### Tuyến nhân vật

02 / HỒ SƠ NHÂN VẬT

AN • Nguyễn Mai An

**Ngoại hình và đặc điểm cơ thể**  Nữ, 22 tuổi, 162 cm; sinh viên năm cuối, thực tập thiết kế bán thời gian. Dáng người trung bình hơi nhỏ, vai xuôi, khuôn mặt oval, má tròn nhẹ, mắt nâu đen hình hạnh nhân, lông mày ngang mềm, mũi nhỏ sống thấp, môi hồng tự nhiên. Da trung bình sáng tông ấm; tóc đen nâu ngang vai, ngôi lệch trái 6:4, một lọn kẹp sau tai trái. Nốt ruồi nhỏ dưới mắt phải. Không đổi đặc điểm giữa các phần.

**Tính cách, động cơ, biểu cảm và giọng**  Hay quan sát, hài hước trong đầu, ngại làm phiền; không yếu đuối. Muốn giữ hòa khí nhưng cũng cần ngân sách và thời gian. Khi ngại, chạm ngón cái vào ngón trỏ, nhìn xuống một nhịp rồi nhìn lại; giọng nữ Bắc nhẹ, rõ, tốc độ vừa. VO nói tự nhiên như kể chuyện với bạn, miệng khép khi VO.

**Trang phục khóa theo phần**  AN-M: áo thun kem, cardigan xanh sage, jean xanh nhạt ống đứng, sneaker trắng, túi vải be vai trái. AN-W: sơ mi xanh nhạt, quần âu than, loafer đen, túi tote đen. AN-S: áo thun trắng, sơ mi khoác xanh denim, quần đen, balô xám. AN-F: áo len mỏng màu gạch, quần jean sẫm, sneaker trắng, túi đeo chéo nâu. Kẹp tóc đen và điện thoại màu xanh xám cố định.

Bộ reference cần tạo

Ảnh full body chính diện, 3/4 trái, 3/4 phải, profile và sau lưng; close-up mặt trung tính, vui nhẹ, ngại, tập trung, ngạc nhiên, mệt. Tạo turnaround đồng nhất chiều cao và tỉ lệ. Mỗi bộ trang phục có full body riêng; giữ mặt, nốt ruồi, ngôi tóc, chiều dài tóc và ốp điện thoại.

Biểu cảm và chuyển động

Trung tính: môi khép, mắt nhìn người đối diện. Ngại: hạ mắt 0,5 giây, ngón cái chạm ngón trỏ, thở ra. Quyết định: nâng cằm nhẹ, nhìn thẳng, nói rõ. Hài: một nhịp nhìn đạo cụ, không trợn mắt quá mức. Không dùng diễn xuất giật gân hoặc khóc vô cớ.

Quy tắc nhận diện

An là cùng một người qua cả bốn phần; học và làm bán thời gian ở các ngày khác nhau. Khi thoại NPC, An không mấp máy môi. Khi đọc VO, chỉ có phản ứng mắt/tay. Không đổi tuổi, vóc dáng, màu da, khuôn mặt hoặc các chi tiết bất biến qua shot.

02 / HỒ SƠ NHÂN VẬT

Đi học

TH • Cô Thư

**Ngoại hình**  Nữ, 39 tuổi, 164 cm, dáng thẳng, mặt oval dài, tóc đen bob ngang cằm, kính gọng nâu, da ấm. Blazer be, áo trắng, quần đen, giày thấp.

**Tính cách / động cơ / diễn xuất**  Giảng viên thiết kế, yêu cầu sinh viên giải thích lý do thay vì trả lời tuyệt đối. Giọng rõ và chậm; dùng tay phải chỉ bảng, ít gesturing thừa.

**Continuity**  S01: đứng phải bảng, không che slide; giữ trang phục xuyên hai tiết.

LI • Linh

**Ngoại hình**  Nữ, 22 tuổi, 160 cm, dáng tròn khỏe, mặt tròn, mắt to, tóc nâu đen buộc nửa đầu, mái thưa.

**Tính cách / động cơ / diễn xuất**  Bạn thân An; tinh ý, đôi khi cũng ngại, hỗ trợ bạn không nói thay. Giọng nữ sáng, hay nghiêng đầu khi nghe.

**Continuity**  S: áo hoodie lavender mỏng, quần jean đen, balô kem. F: áo sơ mi vàng bơ, quần jeans xanh, túi vải nhỏ.

KH • Khoa

**Ngoại hình**  Nam, 22 tuổi, 178 cm, dáng cao gầy, mặt hơi dài, tóc đen mái rủ, da trung bình, kính không có.

**Tính cách / động cơ / diễn xuất**  Bạn cùng lớp; năng động, hơi thiếu tổ chức, hay chọn cách nhanh nhất. Có thể nhận sai khi được chỉ rõ. Giọng nam trẻ, nhịp nhanh; hay vuốt gáy khi bối rối.

**Continuity**  S: áo thun xanh than, sơ mi caro xám khoác ngoài, quần kaki. F: áo thun navy, quần be, sneaker xám.

Reference cho mỗi NPC: full body chính diện, 3/4 và sau lưng; cận mặt trung tính, cười nhẹ, bối rối và phản hồi bình thường. Giữ trang phục đã mô tả.

### S01 · Tập 07 / C3.1 • Không hiểu bài nhưng ngại hỏi

**Thiết lập**  BG-S01 | An / Cô Thư / Linh / Khoa | NPC: Cô Thư, Linh | P16, P17, P18

**Mục tiêu / xung đột**  Hiểu nguyên tắc tương phản thị giác. Cả lớp im lặng sau bài giảng; An không hiểu ví dụ.

**Manh mối / bất ngờ**  Linh cũng đang ghi dấu hỏi, không chỉ mình An chưa hiểu.

Cảnh chung • 22 giây

**C3.1-S01  |  5s**  WS | Lớp học, cô Thư ở bảng; An bàn hai bên trái, Linh cạnh phải.

**C3.1-S02  |  6s**  CU | Bảng có hai khối màu tương phản; cô Thư: “Các em hiểu phần này chưa?”

**C3.1-S03  |  6s**  ECU | Vở An có dấu hỏi cạnh ghi chú. VO: “Cả lớp im lặng. Kiến thức của mình cũng vậy.”

**C3.1-S04  |  5s**  MCU | An nhìn cô rồi nhìn Linh, tay chưa giơ. Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 1 · Không hiểu bài nhưng ngại hỏi]**

* **1A** · Giơ tay hỏi lịch sự.
* **1B** · Im lặng, về nhà tự tìm hiểu.
* **1C** · Hỏi bạn bên cạnh trước, rồi mới quyết định hỏi thầy/cô.

Chuyển cảnh: C3.2. Lưu mã 3.1A/B/C, giữ trạng thái phát sinh.


### S01_A · Nhánh 1A — Giơ tay hỏi lịch sự.

A  |  Giơ tay hỏi lịch sự.

**C3.1-A1  |  7s**  MS | An giơ tay: “Cô ơi, cô giải thích thêm vì sao khối này nổi hơn được không ạ?”

**C3.1-A2  |  6s**  MCU | Cô Thư: “Được chứ.” Chỉ hai khối, giải thích độ sáng và tương phản.

**C3.1-A3  |  5s**  CU | An ghi lại; Linh gật đầu. VO: “Hóa ra mình hỏi hộ cả một hàng ghế.”

**Hậu quả / về sau**  Được giải thích trực tiếp; lớp có thêm ví dụ. An thấy hỏi bài có thể giúp cả người khác.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S01_B · Nhánh 1B — Im lặng, về nhà tự tìm hiểu.

B  |  Im lặng, về nhà tự tìm hiểu.

**C3.1-B1  |  7s**  CU | An hạ tay, đánh dấu hỏi vào vở.

**C3.1-B2  |  6s**  MS | Cô Thư chuyển slide. An chụp hoặc ghi tên tài liệu.

**C3.1-B3  |  5s**  CU | An viết “xem lại 20 phút tối nay”. VO: “Bài tập phụ do mình tự giao.”

**Hậu quả / về sau**  Không bị chú ý; cần chủ động tự học sau giờ. Nếu vẫn chưa hiểu, An có thể hỏi sau; không đồng nhất im lặng với thất bại.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S01_C · Nhánh 1C — Hỏi bạn bên cạnh trước, rồi mới quyết định hỏi thầy/cô.

C  |  Hỏi bạn bên cạnh trước, rồi mới quyết định hỏi thầy/cô.

**C3.1-C1  |  7s**  2S | An thì thầm với Linh: “Cậu hiểu đoạn tương phản chưa?”

**C3.1-C2  |  6s**  MCU | Linh: “Tớ cũng chưa rõ. Hỏi cô đi.”

**C3.1-C3  |  5s**  MS | An giơ tay hỏi; cô Thư đáp ngắn và chỉ bảng, cả hai ghi lại.

**Hậu quả / về sau**  Có hỗ trợ từ bạn, rồi nhận giải thích trực tiếp. An có thể dùng bước chuẩn bị nhỏ để dễ lên tiếng.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S02 · Tập 08 / C3.2 • Làm việc nhóm bị đùn đẩy

**Thiết lập**  BG-S02 | An / Cô Thư / Linh / Khoa | NPC: Linh, Khoa | P17, P19, P20

**Mục tiêu / xung đột**  Chốt phân công bài thuyết trình trước hạn nộp. Khoa bỏ trống hai mục và nói An làm hộ; hạn nộp cuối tuần.

**Manh mối / bất ngờ**  Khoa chưa mở được tệp do thiếu quyền, nhưng cũng chưa báo nhóm.

Cảnh chung • 22 giây

**C3.2-S01  |  5s**  WS | Ba sinh viên quanh bàn nhóm; An ngồi trái, Linh giữa, Khoa phải.

**C3.2-S02  |  6s**  CU | Bảng phân công hai mục của Khoa chưa xong, tệp báo thiếu quyền.

**C3.2-S03  |  6s**  MS | Khoa: “An làm luôn hai slide này hộ mình nhé?” Linh nhìn An.

**C3.2-S04  |  5s**  CU | An nhìn phần mình đã hoàn tất. VO: “Nhóm ba người, nhưng con trỏ đang về một hướng.” Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 2 · Làm việc nhóm bị đùn đẩy]**

* **2A** · Nói trực tiếp trong nhóm: “Mình chia lại việc cho đều nhé.”
* **2B** · Làm hết để cho xong.
* **2C** · Nhắn riêng cho người đó trước, rồi mới đưa ra nhóm.

Chuyển cảnh: C3.3. Lưu mã 3.2A/B/C, giữ trạng thái phát sinh.


### S02_A · Nhánh 2A — Nói trực tiếp trong nhóm: “Mình chia lại việc cho đều nhé.”

A  |  Nói trực tiếp trong nhóm: “Mình chia lại việc cho đều nhé.”

**C3.2-A1  |  7s**  MCU | An nói đúng câu, mở bảng phân công.

**C3.2-A2  |  6s**  2S | Khoa: “Mình chưa mở được file.” Linh cấp quyền; Khoa nhận lại hai mục.

**C3.2-A3  |  5s**  CU | An ghi tên người phụ trách và hạn; cả nhóm gật.

**Hậu quả / về sau**  Phân công rõ; vấn đề truy cập được xử lý. Nhóm có trách nhiệm theo dõi, An không phải làm thay mặc định.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S02_B · Nhánh 2B — Làm hết để cho xong.

B  |  Làm hết để cho xong.

**C3.2-B1  |  7s**  MS | An: “Thôi, gửi ý cho mình, mình làm.” Khoa gật.

**C3.2-B2  |  6s**  CU | An thêm hai mục vào danh sách của mình; Linh đề nghị rà lỗi.

**C3.2-B3  |  5s**  MCU | An thở ra, ghi thời gian bổ sung. VO: “Chức danh mới: phòng ban một người.”

**Hậu quả / về sau**  Bài có thể xong nhanh theo ý An, nhưng khối lượng tăng. Cần nói rõ đóng góp với nhóm, tránh việc làm thay trở thành thói quen.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S02_C · Nhánh 2C — Nhắn riêng cho người đó trước, rồi mới đưa ra nhóm.

C  |  Nhắn riêng cho người đó trước, rồi mới đưa ra nhóm.

**C3.2-C1  |  7s**  ECU | An nhắn Khoa: “Cậu đang vướng gì? Hai mục này cậu làm được không?”

**C3.2-C2  |  6s**  MCU | Khoa chỉ lỗi quyền truy cập, An nhờ Linh cấp quyền.

**C3.2-C3  |  5s**  MS | An nói với nhóm: “Khoa làm hai mục này, mình rà phần trình bày nhé.”

**Hậu quả / về sau**  Giải quyết riêng rồi chốt công khai; giảm áp lực đối đầu. An học cách tách nguyên nhân khỏi trách nhiệm và vẫn bảo vệ phần việc.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S03 · Tập 09 / C3.3 • Muốn phát biểu nhưng sợ sai

**Thiết lập**  BG-S01 | An / Cô Thư / Linh / Khoa | NPC: Cô Thư, Linh | P16, P17, P18

**Mục tiêu / xung đột**  Chia sẻ ý tưởng bố cục một cách phù hợp với mình. Cô Thư hỏi cách cải thiện poster; An có ý tưởng nhưng sợ sai.

**Manh mối / bất ngờ**  Cô Thư muốn nhiều giả thuyết, không đòi một câu đúng duy nhất.

Cảnh chung • 22 giây

**C3.3-S01  |  5s**  WS | Cô Thư chiếu poster giả định, cả lớp nhìn lên.

**C3.3-S02  |  6s**  MS | Cô Thư: “Nếu sửa poster này, các em sẽ đổi gì trước?”

**C3.3-S03  |  6s**  ECU | An phác một mũi tên, muốn tăng khoảng trắng. VO: “Ý tưởng đã đến. Người phát ngôn đang nghỉ phép.”

**C3.3-S04  |  5s**  MCU | An nhìn cô; Linh hơi nghiêng đầu khích lệ. Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 3 · Muốn phát biểu nhưng sợ sai]**

* **3A** · Giơ tay và nói ngắn gọn ý của mình.
* **3B** · Im lặng.
* **3C** · Viết ý kiến ra giấy/chat trước, rồi mới quyết định nói.

Kết phần 3: lưu mã 3.3A/B/C và trạng thái. Hiện recap phần; khi chơi nối tiếp, chuyển C4.1; khi chơi độc lập, hiện nút chơi lại / chọn phần khác.


### S03_A · Nhánh 3A — Giơ tay và nói ngắn gọn ý của mình.

A  |  Giơ tay và nói ngắn gọn ý của mình.

**C3.3-A1  |  7s**  MS | An giơ tay: “Em sẽ tăng khoảng trắng quanh tiêu đề để dễ đọc hơn ạ.”

**C3.3-A2  |  6s**  MCU | Cô Thư: “Ý hay. Còn phải kiểm tra khi thu nhỏ nữa.”

**C3.3-A3  |  5s**  CU | An ghi “thử kích thước nhỏ”. VO: “Không hoàn hảo vẫn được gọi là ý tưởng.”

**Hậu quả / về sau**  Nhận phản hồi xây dựng và một điểm cần thử thêm. An biết có thể phát biểu dưới dạng đề xuất, không cần chắc chắn tuyệt đối.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S03_B · Nhánh 3B — Im lặng.

B  |  Im lặng.

**C3.3-B1  |  7s**  CU | An giữ tay trên vở, không giơ.

**C3.3-B2  |  6s**  WS | Một bạn khác trả lời về màu sắc; cô Thư tiếp tục bài.

**C3.3-B3  |  5s**  CU | An giữ bản phác, viết “thử sau”. VO: “Ý tưởng chưa ra sân, vẫn còn trong đội.”

**Hậu quả / về sau**  Không chia sẻ ngay, nhưng vẫn giữ được ý tưởng. An có thể dùng bản phác trong bài thực hành hoặc hỏi riêng sau.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S03_C · Nhánh 3C — Viết ý kiến ra giấy/chat trước, rồi mới quyết định nói.

C  |  Viết ý kiến ra giấy/chat trước, rồi mới quyết định nói.

**C3.3-C1  |  7s**  ECU | An viết một câu: “Tăng khoảng trắng quanh tiêu đề.”

**C3.3-C2  |  6s**  2S | An đưa Linh xem, Linh gật: “Ngắn gọn đấy.”

**C3.3-C3  |  5s**  MS | An đọc câu đã viết; cô Thư đáp: “Em thử so sánh hai bản nhé.”

**Hậu quả / về sau**  Có thời gian chuẩn bị và được phản hồi. An có thêm một chiến thuật phát biểu vừa sức.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]

### KẾT CỤC PHẦN 3

#### END_P3 · KẾT PHẦN 3 – Recap phần *(recap UI, không gán thắng/thua)*

Kết phần 3: lưu mã 3.3A/B/C và trạng thái. Hiện recap phần; khi chơi nối tiếp, chuyển C4.1; khi chơi độc lập, hiện nút chơi lại / chọn phần khác.

06 / CONTINUITY • KẾT PHẦN

Nối cảnh và kiểm tra trạng thái

3.1A/C nhận giải thích; B lưu câu hỏi tự học. 3.2A/C cấp quyền và giữ hai mục Khoa; B An nhận làm, Linh rà. 3.3A/C đã phát biểu; B giữ bản phác. Phần đi chơi có thể nhắc một câu về việc chuẩn bị ý tưởng nếu phù hợp, không bắt NPC biết hành động họ không chứng kiến.

Kết từng tập / kết phần

Khi phát hành tập riêng, sử dụng lời động viên UI đã có ở nhánh được chọn, sau đó hiện nút chơi lại hoặc tập kế. Sau tập thứ ba, recap hiển thị ba lựa chọn thực tế, một lợi ích và một đánh đổi từ các hậu quả đã viết. Không cần quay thêm clip cho recap UI; không gán thắng/thua.

Lượt chơi mẫu của phần

3.1C → 3.2A → 3.3B: Hỏi bạn, chia lại việc nhóm, giữ bản phác.

Giữ nguyên các shot, thoại, asset và hệ thống trạng thái của master. Hình reference và prompt tạo ảnh/video riêng cho từng shot chưa được tạo.

---

## PHỤ LỤC SẢN XUẤT (bản gốc)

FILE 03 / PHẦN 3 • HỒ SƠ SẢN XUẤT

TÔI DÁM  
BẠN DÁM KHÔNG?

PHẦN 03 • ĐI HỌC

3 tập phim ngắn • 9 nhánh lựa chọn • 39 shot cơ sở

Danh mục tập phim

Tập 07  /  C3.1 • Không hiểu bài nhưng ngại hỏi  |  13 shot

Tập 08  /  C3.2 • Làm việc nhóm bị đùn đẩy  |  13 shot

Tập 09  /  C3.3 • Muốn phát biểu nhưng sợ sai  |  13 shot

Cách phát hành

Mỗi tập: 4 shot chung (22 giây) → người chơi chọn A/B/C → 3 shot nhánh (18 giây) → recap hoặc tập tiếp theo. Một lượt khoảng 40 giây/tập, 2 phút/phần, chưa tính thời gian chọn và recap UI.

Cách vào phần độc lập

09:00 thứ Ba; chưa hiểu bài, chưa phân lại việc nhóm, chưa phát biểu.

Nếu chơi nối tiếp, giữ history đã lưu. Nếu bắt đầu phần này độc lập, khởi tạo trạng thái như trên và chỉ tính recap theo các tình huống đã chơi. Khi xem riêng tập giữa phần, chọn biến thể hợp lệ từ trạng thái cảnh trước; không giả định người chơi đã chọn một nhánh cụ thể.

Nguồn: bản kịch bản mở rộng 28 trang. Tách nguyên nội dung cảnh và các hồ sơ liên quan; bổ sung quy tắc phát hành độc lập. Mã nhân vật, BG, P và C giữ nguyên để dùng chung asset.

01 / CẤU TRÚC

Thiết kế tương tác và sản xuất

Trình tự: 1.1 → 1.2 → 1.3 → 2.1 → 2.2 → 2.3 → 3.1 → 3.2 → 3.3 → 4.1 → 4.2 → 4.3 → tổng kết. Mỗi tình huống có 4 shot mở chung, 3 nút A/B/C, mỗi nhánh có 3 shot riêng và một thông điệp. Không lặp 3^12 tuyến phim đầy đủ: các nhánh hội tụ ở tình huống kế tiếp, mang trạng thái theo. Người chơi có thể chơi từng phần riêng hoặc toàn bộ series.

Quy tắc trạng thái

Lưu history[scene] = A/B/C hoặc hành động tự nhập, số lần lên tiếng (L), quan sát/chọn im lặng (Q), giữ ranh giới hoặc chuẩn bị (R), ngân sách chợ, đồ đã mua, việc đã nhận và thời hạn, cách chia bài nhóm, quán ăn và chi phí, giờ về. A/B/C không phải thứ hạng. “+1 điểm dám” ở 1.1A giữ từ bản gốc, dùng như dấu mốc riêng, không trừ điểm người chọn B. Các nhánh khác lưu dấu mốc tương ứng, không xếp hạng người chơi.

Mỗi phần kết bằng một recap UI gồm ba hành động đã chọn, một lợi ích và một đánh đổi; cho xem lại cảnh nếu muốn. Hành động tự nhập được kiểm tra tính hợp lý trong bối cảnh, ghi lại trạng thái và trả kết quả bằng lời thoại/VO văn bản; dùng clip gần nhất nếu khớp, nếu không thì dùng khung giữ trung tính + chữ. Không tuyên bố có video riêng cho mọi hành động tự do.

Quy chuẩn hình ảnh và âm thanh

Đề xuất live-action điện ảnh hiện đại, dọc 9:16, 1080 × 1920, 24fps, màu trung thực, độ tương phản vừa, nét mặt tự nhiên. WS = toàn cảnh; MS = trung cảnh; MCU = cận vừa; CU = cận; ECU = đặc tả; 2S = hai người. Trục 180° khóa theo từng set. Lời thoại tiếng Việt; VO nội tâm không làm môi chuyển động. Thoại chỉ một người mỗi shot trừ đối đáp rõ; chèn chữ/menu/UI bằng hậu kỳ. Nhạc nhẹ, âm thanh môi trường và khoảng lặng; không dùng tiếng cười chế giễu.

Thời lượng dự kiến

Shot chung 5/6/6/5 giây; mỗi nhánh 7/6/5 giây, cộng 40 giây/lượt cảnh. 12 cảnh × 40 giây + 12 giây kết = 8 phút 12 giây/lượt, chưa kể thời gian chọn. Toàn bộ 162 shot cơ sở: 15 phút 48 giây. 4.2–4.3 cần bản nền/đạo cụ A/B/C theo 4.1; nếu dựng lại toàn bộ hai cảnh cho cả ba địa điểm, tối đa thêm 52 shot, tổng 214 shot (chưa tính retake). Mỗi shot thoại dài được nới hoặc tách nếu thu âm thực tế cần.

Mỗi đoạn clip: giữ người, tóc, trang phục, tỷ lệ, vị trí tay và đạo cụ; không tự đổi hướng ánh sáng, sinh chữ, tăng số đồ vật hoặc thay đổi khuôn mặt.

03 / HỒ SƠ BỐI CẢNH

Phần 03 • ĐI HỌC

**Thời gian & địa điểm**  Thứ Ba, 09:00–11:00 · Trường đại học, lớp truyền thông thị giác

**Tiền đề**  An muốn hiểu bài và hoàn thành bài nhóm, dù ngại bị chú ý.

BG-S01 • Phòng học

Phòng 8 × 7 m, 4 dãy bàn gỗ sáng, tường kem, bảng trắng 3 × 1,2 m phía trước, máy chiếu treo cao, cửa sổ trái, rèm xám nhạt. An bàn thứ hai trái, Linh ngay bên phải, cô Thư trước bảng lệch phải. Ánh sáng 09:00/11:00 dịu, slide không nhấp nháy; học sinh nền là sinh viên trưởng thành.

BG-S02 • Bàn làm việc nhóm

Khu tự học cạnh lớp, bàn chữ nhật 160 × 80 cm cao 74 cm, ghế gỗ lưng xanh, ổ cắm dưới bàn, cửa sổ trái. An ngồi trái, Linh giữa phía xa, Khoa phải; laptop xoay giữa để cả ba thấy. Ánh sáng 10:00 trung tính, hậu cảnh kệ sách thấp. Không đổi vị trí qua nhánh.

Bộ asset nền

Mỗi mã BG tạo master wide không nhân vật, bản wide có blocking, cận mặt quầy/bàn từ trục đã khóa và plate trống cho chữ. Tạo background-only trước, sau đó ghép reference người và đạo cụ. Khóa kích thước tương đối, phối cảnh và nguồn sáng; không tự thêm biển hiệu, cửa hoặc vật cản.

04 / DANH MỤC ĐẠO CỤ

Đi học

**P16 • Bảng và slide**  Bảng trắng 3 × 1,2 m; slide 1 hai khối màu chênh độ sáng, slide 2 poster giả định có tiêu đề sát viền; không tự thay chữ.

**P17 • Vở và bút**  Vở B5 bìa vàng kem, giấy kẻ chấm, bút bi xanh 14 cm; dấu hỏi, phác mũi tên, câu tăng khoảng trắng; giữ trang đúng cảnh.

**P18 • Máy chiếu / điều khiển**  Máy chiếu trắng 30 × 22 cm, remote đen 11 cm; cô Thư cầm khi đổi slide; ánh sáng không che khuôn mặt.

**P19 • Laptop nhóm**  Laptop bạc 14 inch, màn hình mở 110°, bảng phân công 3 cột, 2 mục Khoa; trạng thái thiếu quyền/được cấp quyền/An nhận thay.

**P20 • Phiếu phân công**  A4 ngang 3 cột tên, phần việc, hạn; bút dạ xanh; cập nhật hai dòng Khoa tùy nhánh, không biến mất mục đã xong.

Bộ reference: nền trắng/trong suốt, 3/4 và chính diện, đặc tả bề mặt, các trạng thái sử dụng liệt kê trên. Đối chiếu kích thước với bàn tay nhân vật; vật cầm ở đúng tay qua các shot.

### Ghi chú lệch chuẩn

* Chuyển 1:1, không thêm cờ, kết hay lời thoại. Dòng tiêu đề trang `05 / KỊCH BẢN • PHẦN 3` lặp lại ở đầu mỗi tập được bỏ; phần mở đầu, cấu trúc, bối cảnh, đạo cụ chuyển xuống phụ lục này.
* Các lựa chọn A/B/C hội tụ ở tập kế (đúng thiết kế bản gốc), nên công cụ kiểm tra có thể báo chúng là lựa chọn "chỉ mang trạng thái".
* Nhãn nút trong sơ đồ (Nhánh 1A…, Kiểm tra L/Q/R) là nhãn trang duyệt đặt; mã tập, shot, thoại giữ nguyên.

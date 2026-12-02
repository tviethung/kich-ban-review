# Tôi dám!Bạn dám không? — PHẦN 1 · Đi chợ – Không ai có thể ép giá

> Chuyển 1:1 từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri_Tôi dám, bạn dám không\Phần 1. Đi chợ - Không ai có thể ép giá.docx` (sinh bằng `_gen_tu_docx.py`, không biên tập nội dung). Sơ đồ vẽ đúng cấu trúc bản gốc: mỗi tập 4 shot chung → chọn A/B/C → 3 shot nhánh, các nhánh hội tụ ở tập kế và chỉ mang trạng thái (history, L/Q/R, ngân sách…). Tập 01–03 của seri.

**Thể loại:** Hài hước đời thường • Tương tác • Động viên • Không phán xét · live-action 9:16 (đề xuất của bản gốc)

**Cơ chế:** 3 tập × (4 shot chung 22s → chọn A/B/C → 3 shot nhánh 18s) ≈ 40s/tập · A = Lên tiếng (L), B = Quan sát (Q), C = Ranh giới / chuẩn bị (R) · không có lựa chọn thắng/thua

### Sơ đồ phân nhánh PHẦN 1 · Đi chợ – Không ai có thể ép giá
```mermaid
flowchart TD
    S01["S01 · Tập 01 · Trả giá"]
    S01 --> C1{"LỰA CHỌN 1: Bạn dám không?"}
    C1 -->|"1A · Mỉm cười hỏi nhẹ: “Cô ơi, giảm được chú…"| S01_A["S01_A · Nhánh 1A"]
    C1 -->|"1B · Im lặng đưa tiền đúng giá cho xong."| S01_B["S01_B · Nhánh 1B"]
    C1 -->|"1C · Trả giá rõ ràng và sẵn sàng bỏ đi nếu k…"| S01_C["S01_C · Nhánh 1C"]
    S02["S02 · Tập 02 · Hàng không tươi"]
    S01_A --> S02
    S01_B --> S02
    S01_C --> S02
    S02 --> C2{"LỰA CHỌN 2: Bạn dám không?"}
    C2 -->|"2A · Lịch sự nói: “Cô ơi, cái này hơi héo, c…"| S02_A["S02_A · Nhánh 2A"]
    C2 -->|"2B · Thôi kệ, mua luôn."| S02_B["S02_B · Nhánh 2B"]
    C2 -->|"2C · Đặt xuống và chuyển sang sạp khác."| S02_C["S02_C · Nhánh 2C"]
    S03["S03 · Tập 03 · Bị dòm ngó / bị đẩy hàng"]
    S02_A --> S03
    S02_B --> S03
    S02_C --> S03
    S03 --> C3{"LỰA CHỌN 3: Bạn dám không?"}
    C3 -->|"3A · Cười và nói rõ: “Em xem thêm đã ạ.”"| S03_A["S03_A · Nhánh 3A"]
    C3 -->|"3B · Cầm đồ và trả tiền cho xong."| S03_B["S03_B · Nhánh 3B"]
    C3 -->|"3C · Lịch sự nhưng dứt khoát: “Em không cần,…"| S03_C["S03_C · Nhánh 3C"]
    END_P1(["KẾT PHẦN 1 · Recap phần"])
    S03_A --> END_P1
    S03_B --> END_P1
    S03_C --> END_P1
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

Đi chợ

HA • Cô Hạnh

**Ngoại hình**  Nữ, 49 tuổi, 155 cm, thân chắc, da nâu ấm, mặt tròn, đuôi mắt có nếp cười, tóc đen pha bạc búi thấp, vài sợi ở thái dương. Áo hoa xanh chàm, tạp dề nâu, quần đen, dép nhựa nâu.

**Tính cách / động cơ / diễn xuất**  Bán rau nhanh nhẹn, trọng lượng và giá phải rõ; có thể giảm nếu còn lãi. Không phải người xấu. Giọng Bắc vang, nhịp nhanh; tay thuận phải cầm cân, tay trái giữ bó rau.

**Continuity**  M01: đứng sau quầy; không đeo trang sức ngoài vòng nhựa sẫm.

LA • Cô Lan

**Ngoại hình**  Nữ, 45 tuổi, 158 cm, dáng đầy vừa, mặt trái xoan rộng, mắt mí lót, tóc đen buộc thấp, má hơi đỏ. Áo dài tay đỏ mận, tạp dề xanh rêu, quần nâu đen, dép đen.

**Tính cách / động cơ / diễn xuất**  Nói nhiều, chủ động mời hàng, muốn bán hết nhưng không ép bằng đe dọa; sẵn sàng đổi quả nếu phát hiện lỗi. Giọng Bắc thân mật, nói liên tục, bàn tay luôn có động tác xếp hàng.

**Continuity**  M02–M03: cùng tóc, áo và tạp dề; sạp liền hai khu cà chua/nấm.

BI • Bác Bình

**Ngoại hình**  Nam, 56 tuổi, 168 cm, người gầy vừa, tóc muối tiêu cắt ngắn, mặt dài, kính chữ nhật mảnh, ria mờ. Áo polo xám xanh, quần kaki be, dép quai hậu.

**Tính cách / động cơ / diễn xuất**  Đang vội vì việc gia đình, không phán xét An. Hay lục ví, thở nhẹ; giọng trầm, ít lời.

**Continuity**  M01: đứng sau An khoảng 0,8 m, dịch tới khi An rời quầy.

Reference cho mỗi NPC: full body chính diện, 3/4 và sau lưng; cận mặt trung tính, cười nhẹ, bối rối và phản hồi bình thường. Giữ trang phục đã mô tả.

### S01 · Tập 01 / C1.1 • Trả giá

**Thiết lập**  BG-M01 | An / Cô Hạnh / Cô Lan / Bác Bình | NPC: Cô Hạnh, bác Bình | P01, P02, P03, P04

**Mục tiêu / xung đột**  Mua một bó cải và vẫn giữ ngân sách. Cô Hạnh báo 25.000đ; An dự tính 20.000đ, người sau đang chờ.

**Manh mối / bất ngờ**  Bác Bình chỉ sốt ruột vì đang tìm tiền lẻ, không phải vì An.

Cảnh chung • 22 giây

**C1.1-S01  |  5s**  WS | An đứng bên trái sạp, cô Hạnh bên phải. Bác Bình sau lưng An lục ví. Tiếng chợ lao xao.

**C1.1-S02  |  6s**  CU | Cô Hạnh đặt bó cải lên cân: “Hai lăm nghìn cháu nhé.”

**C1.1-S03  |  6s**  ECU | An mở ví, nhìn tờ 20.000đ rồi tờ 5.000đ. VO: “Ngân sách vừa có một cú ngã nhẹ.”

**C1.1-S04  |  5s**  MCU | Cô Hạnh chờ, An nhìn lên rồi liếc hàng người. Dừng hình ở ánh mắt; hiện ba lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 1 · Trả giá]**

* **1A** · Mỉm cười hỏi nhẹ: “Cô ơi, giảm được chút không ạ?”
* **1B** · Im lặng đưa tiền đúng giá cho xong.
* **1C** · Trả giá rõ ràng và sẵn sàng bỏ đi nếu không được.

Chuyển cảnh: C1.2. Lưu mã 1.1A/B/C, giữ trạng thái phát sinh.


### S01_A · Nhánh 1A — Mỉm cười hỏi nhẹ: “Cô ơi, giảm được chút không ạ?”

A  |  Mỉm cười hỏi nhẹ: “Cô ơi, giảm được chút không ạ?”

**C1.1-A1  |  7s**  MCU | An mỉm cười, giữ bó cải thấp ngang eo: “Cô ơi, giảm được chút không ạ?”

**C1.1-A2  |  6s**  CU | Cô Hạnh gật: “Thôi, hai hai nghìn, lấy giúp cô nhé.”

**C1.1-A3  |  5s**  MS | An trao 22.000đ, nhận túi rau. VO: “Hóa ra hỏi một câu không cần diễn văn.”

**Hậu quả / về sau**  Tiết kiệm 3.000đ; bác Bình vẫn chờ bình thường. An có trải nghiệm hỏi giá an toàn; lần sau có thể dùng lại câu này.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S01_B · Nhánh 1B — Im lặng đưa tiền đúng giá cho xong.

B  |  Im lặng đưa tiền đúng giá cho xong.

**C1.1-B1  |  7s**  CU | An đếm 25.000đ, đưa hai tay: “Dạ, cháu gửi cô.”

**C1.1-B2  |  6s**  MS | Cô Hạnh nhận tiền, đưa túi rau: “Cảm ơn cháu.” Bác Bình tiến lên.

**C1.1-B3  |  5s**  CU | An nhìn ví khi bước đi. VO: “Mua cả rau lẫn một chút tiếc.”

**Hậu quả / về sau**  Giao dịch nhanh, không phải đối thoại thêm; trả đủ 25.000đ. An nhận ra mình có thể ưu tiên tốc độ hoặc thử hỏi vào lần sau.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S01_C · Nhánh 1C — Trả giá rõ ràng và sẵn sàng bỏ đi nếu không được.

C  |  Trả giá rõ ràng và sẵn sàng bỏ đi nếu không được.

**C1.1-C1  |  7s**  MCU | An đặt bó rau xuống nhẹ: “Cháu có hai mươi nghìn cho bó này. Cô bán được không ạ?”

**C1.1-C2  |  6s**  CU | Cô Hạnh lắc đầu: “Giá đó cô chưa bán được cháu ạ.”

**C1.1-C3  |  5s**  MS | An: “Dạ, cháu xem thêm.” Rời sạp với ví chưa mở; bác Bình nhường lối.

**Hậu quả / về sau**  Chưa mua bó cải, mất thêm thời gian tìm sạp khác. An biết một lời từ chối giá không nhất thiết biến thành mâu thuẫn.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S02 · Tập 02 / C1.2 • Hàng không tươi

**Thiết lập**  BG-M02 | An / Cô Hạnh / Cô Lan / Bác Bình | NPC: Cô Lan | P01, P05, P06

**Mục tiêu / xung đột**  Chọn cà chua đạt tiêu chuẩn trước khi thanh toán. Một quả trong túi 20.000đ có vết dập; cô Lan đang chờ.

**Manh mối / bất ngờ**  Cô Lan bận xếp hàng mới nên chưa nhìn thấy quả dập.

Cảnh chung • 22 giây

**C1.2-S01  |  5s**  WS | An đến sạp trái cây; cô Lan mở túi, ba quả cà chua ở trong.

**C1.2-S02  |  6s**  CU | Cô Lan: “Túi này hai mươi, hàng sáng nay đấy.”

**C1.2-S03  |  6s**  ECU | An xoay quả cà chua, phát hiện một vùng mềm dập. VO: “Cà chua phiên bản trải nghiệm va chạm.”

**C1.2-S04  |  5s**  MCU | An nhìn túi, rồi nhìn cô Lan. Cô giơ tay chuẩn bị nhận tiền; dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 2 · Hàng không tươi]**

* **2A** · Lịch sự nói: “Cô ơi, cái này hơi héo, cô đổi giúp em được không?”
* **2B** · Thôi kệ, mua luôn.
* **2C** · Đặt xuống và chuyển sang sạp khác.

Chuyển cảnh: C1.3. Lưu mã 1.2A/B/C, giữ trạng thái phát sinh.


### S02_A · Nhánh 2A — Lịch sự nói: “Cô ơi, cái này hơi héo, cô đổi giúp em được không?”

A  |  Lịch sự nói: “Cô ơi, cái này hơi héo, cô đổi giúp em được không?”

**C1.2-A1  |  7s**  MCU | An chỉ quả dập: “Cô ơi, quả này hơi héo, cô đổi giúp em được không?”

**C1.2-A2  |  6s**  CU | Cô Lan kiểm tra: “Ừ, cô không để ý. Đổi quả này nhé.”

**C1.2-A3  |  5s**  MS | An xem quả mới, trả 20.000đ, nhận túi. VO: “Đổi một quả, không đổi cả quan hệ xã hội.”

**Hậu quả / về sau**  Nhận túi cà chua tốt hơn, cùng giá. An có thể kiểm tra chất lượng trước khi mua mà không cần cáo buộc người bán.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S02_B · Nhánh 2B — Thôi kệ, mua luôn.

B  |  Thôi kệ, mua luôn.

**C1.2-B1  |  7s**  CU | An bỏ quả dập lại vào túi, trả 20.000đ.

**C1.2-B2  |  6s**  MS | Cô Lan thắt túi: “Cháu cầm cẩn thận nhé.”

**C1.2-B3  |  5s**  CU | An nhìn túi khi đi. VO: “Tối nay quả này được ưu tiên vào nồi.”

**Hậu quả / về sau**  Mua nhanh; sẽ cần cắt bỏ phần dập nếu còn dùng được. An nhận diện tiêu chuẩn riêng, có thể chọn kỹ hơn vào lần tới.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S02_C · Nhánh 2C — Đặt xuống và chuyển sang sạp khác.

C  |  Đặt xuống và chuyển sang sạp khác.

**C1.2-C1  |  7s**  CU | An đặt túi lại trên mặt sạp, không làm đổ quả.

**C1.2-C2  |  6s**  MCU | An: “Dạ, cháu xem thêm ạ.” Cô Lan: “Ừ cháu.”

**C1.2-C3  |  5s**  MS | An bước sang quầy kế bên, tay chưa có túi cà chua.

**Hậu quả / về sau**  Chưa chi 20.000đ; cần thêm thời gian chọn hàng. An biết có thể rời giao dịch một cách lịch sự trước khi thanh toán.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S03 · Tập 03 / C1.3 • Bị dòm ngó / bị đẩy hàng

**Thiết lập**  BG-M03 | An / Cô Hạnh / Cô Lan / Bác Bình | NPC: Cô Lan | P01, P07, P08

**Mục tiêu / xung đột**  Quyết định có mua một túi nấm ngoài danh sách hay không. Cô Lan đưa túi nấm 30.000đ vào tay An; An không định mua.

**Manh mối / bất ngờ**  Lời mời liên tục là thói quen bán hàng; cô Lan vẫn chấp nhận lời từ chối.

Cảnh chung • 22 giây

**C1.3-S01  |  5s**  WS | An ở mép lối chợ, cô Lan bên sạp nấm, chìa túi ra.

**C1.3-S02  |  6s**  MS | Cô Lan: “Lấy thêm túi nấm đi, tối nấu ngon lắm!” An đỡ túi theo phản xạ.

**C1.3-S03  |  6s**  CU | An nhìn danh sách chỉ có rau và cà chua. VO: “Danh sách: hai món. Tay: tự tuyển nhân sự thứ ba.”

**C1.3-S04  |  5s**  MCU | Cô Lan chờ thanh toán; An vẫn cầm túi chưa mua. Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 3 · Bị dòm ngó / bị đẩy hàng]**

* **3A** · Cười và nói rõ: “Em xem thêm đã ạ.”
* **3B** · Cầm đồ và trả tiền cho xong.
* **3C** · Lịch sự nhưng dứt khoát: “Em không cần, cảm ơn cô.” rồi bước đi.

Kết phần 1: lưu mã 1.3A/B/C và trạng thái. Hiện recap phần; khi chơi nối tiếp, chuyển C2.1; khi chơi độc lập, hiện nút chơi lại / chọn phần khác.


### S03_A · Nhánh 3A — Cười và nói rõ: “Em xem thêm đã ạ.”

A  |  Cười và nói rõ: “Em xem thêm đã ạ.”

**C1.3-A1  |  7s**  MCU | An: “Em xem thêm đã ạ.”

**C1.3-A2  |  6s**  CU | An đưa túi về phía sạp, cô Lan nhận lại: “Ừ, xem đi cháu.”

**C1.3-A3  |  5s**  MS | An tiếp tục nhìn hàng, không phải thanh toán.

**Hậu quả / về sau**  Có thêm thời gian quyết định, không mua ngoài kế hoạch lúc này. An có thể trì hoãn quyết định thay vì trả lời dưới áp lực.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S03_B · Nhánh 3B — Cầm đồ và trả tiền cho xong.

B  |  Cầm đồ và trả tiền cho xong.

**C1.3-B1  |  7s**  CU | An lấy 30.000đ từ ví, cô Lan nhận tiền.

**C1.3-B2  |  6s**  MS | Cô Lan gói nấm; An nhận với nụ cười nhẹ.

**C1.3-B3  |  5s**  CU | An cập nhật danh sách. VO: “Nấm đã gia nhập đội hình không qua phỏng vấn.”

**Hậu quả / về sau**  Có thêm nấm nhưng chi vượt dự định 30.000đ. An có thể sửa thực đơn hoặc rút kinh nghiệm về ngân sách, không cần tự trách.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S03_C · Nhánh 3C — Lịch sự nhưng dứt khoát: “Em không cần, cảm ơn cô.” rồi bước đi.

C  |  Lịch sự nhưng dứt khoát: “Em không cần, cảm ơn cô.” rồi bước đi.

**C1.3-C1  |  7s**  MCU | An: “Em không cần, cảm ơn cô.”

**C1.3-C2  |  6s**  CU | An trả túi nấm; cô Lan đặt lên khay: “Ừ, hôm khác nhé.”

**C1.3-C3  |  5s**  WS | An rời lối chợ, thả lỏng vai. VO: “Một chữ không. Chợ vẫn họp.”

**Hậu quả / về sau**  Không mua thêm, giữ ngân sách. An có thêm một mẫu từ chối ngắn gọn và tôn trọng.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]

### KẾT CỤC PHẦN 1

#### END_P1 · KẾT PHẦN 1 – Recap phần *(recap UI, không gán thắng/thua)*

Kết phần 1: lưu mã 1.3A/B/C và trạng thái. Hiện recap phần; khi chơi nối tiếp, chuyển C2.1; khi chơi độc lập, hiện nút chơi lại / chọn phần khác.

06 / CONTINUITY • KẾT PHẦN

Nối cảnh và kiểm tra trạng thái

Chợ: 1.1A mua cải 22.000đ, B mua 25.000đ, C chưa mua. 1.2A/B trả 20.000đ, C chưa mua. 1.3B mua thêm nấm 30.000đ; A/C không mua. Ngân sách còn = 100.000đ trừ số đã chi. Cảnh sau dùng túi đúng số món; không tự thêm món chưa mua. Nếu rời sạp, có thể để kết phần là danh sách còn thiếu, không tự cho rằng đã mua.

Kết từng tập / kết phần

Khi phát hành tập riêng, sử dụng lời động viên UI đã có ở nhánh được chọn, sau đó hiện nút chơi lại hoặc tập kế. Sau tập thứ ba, recap hiển thị ba lựa chọn thực tế, một lợi ích và một đánh đổi từ các hậu quả đã viết. Không cần quay thêm clip cho recap UI; không gán thắng/thua.

Lượt chơi mẫu của phần

1.1A → 1.2B → 1.3C: Mua rau 22.000đ, cà chua 20.000đ, từ chối nấm, còn 58.000đ.

Giữ nguyên các shot, thoại, asset và hệ thống trạng thái của master. Hình reference và prompt tạo ảnh/video riêng cho từng shot chưa được tạo.

---

## PHỤ LỤC SẢN XUẤT (bản gốc)

FILE 01 / PHẦN 1 • HỒ SƠ SẢN XUẤT

TÔI DÁM  
BẠN DÁM KHÔNG?

PHẦN 01 • ĐI CHỢ

3 tập phim ngắn • 9 nhánh lựa chọn • 39 shot cơ sở

Danh mục tập phim

Tập 01  /  C1.1 • Trả giá  |  13 shot

Tập 02  /  C1.2 • Hàng không tươi  |  13 shot

Tập 03  /  C1.3 • Bị dòm ngó / bị đẩy hàng  |  13 shot

Cách phát hành

Mỗi tập: 4 shot chung (22 giây) → người chơi chọn A/B/C → 3 shot nhánh (18 giây) → recap hoặc tập tiếp theo. Một lượt khoảng 40 giây/tập, 2 phút/phần, chưa tính thời gian chọn và recap UI.

Cách vào phần độc lập

Ngân sách 100.000đ; ví chưa chi; danh sách rau và cà chua; túi chưa có hàng.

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

Phần 01 • ĐI CHỢ

**Thời gian & địa điểm**  Sáng thứ Bảy, 07:30–08:00 · Chợ khu dân cư, Hà Nội giả định

**Tiền đề**  An mua rau cho bữa tối với ngân sách 100.000đ.

BG-M01 • Sạp rau

Quầy 2,4 × 0,9 m cao 0,82 m, mặt gỗ cũ nâu, khay nhựa xanh, cải xanh ở giữa, cân bên phải, tiền lẻ sau quầy. Mái bạt xanh bạc màu cao 2,5 m; lối đi trước rộng 1,8 m. Ánh sáng ban mai ấm từ trái khung, bóng mềm; nền người qua lại mờ. An trái trước quầy, Hạnh phải sau quầy, Bình sau An. Máy nhìn ngang hơi chếch 15° từ lối đi, không đảo trục.

BG-M02 • Sạp cà chua

Quầy nối tiếp cách sạp rau 5 m; bàn 2 × 0,8 m, mặt inox xước nhẹ, sọt cà chua đỏ bên trái, túi mẫu ở giữa, thùng hàng mới phía sau. Bạt kem che nắng, bảng giá viết tay. An phía trái, Lan phía phải, quả dập trong tay An ở vùng sáng. Giữ hướng nắng và màu nền như M01.

BG-M03 • Khu nấm / lối ra

Đầu phải cùng sạp Lan, khay tre 40 × 30 cm đựng túi nấm, lối thoát mở phía trái sau An. Quầy cao 0,85 m, cạnh được bo. Bạt kem tiếp nối M02; người đi qua ở hậu cảnh không nhìn thẳng máy. An có khoảng lùi 1 m; Lan không nắm tay hoặc chặn đường.

Bộ asset nền

Mỗi mã BG tạo master wide không nhân vật, bản wide có blocking, cận mặt quầy/bàn từ trục đã khóa và plate trống cho chữ. Tạo background-only trước, sau đó ghép reference người và đạo cụ. Khóa kích thước tương đối, phối cảnh và nguồn sáng; không tự thêm biển hiệu, cửa hoặc vật cản.

04 / DANH MỤC ĐẠO CỤ

Đi chợ

**P01 • Ví + tiền**  Ví gập màu nâu caramel 11 × 8 cm, da lì, đường chỉ nâu; tờ tiền giả lập 20.000đ, 5.000đ, 2.000đ và tiền khác, đúng số trên nhánh; mở/hé/đóng. Không để tiền biến mất giữa shot.

**P02 • Bó cải**  Bó cải xanh dài 28 cm, 6–8 lá, gốc trắng nhạt, dây thun be; nguyên trên sạp, đặt cân, trao cho An; không đổi kích thước.

**P03 • Cân chợ**  Cân mặt số xanh lá, đĩa inox Ø24 cm, thân cao 20 cm; mặt số hướng ra lối đi; kim dịch khi đặt rau.

**P04 • Túi rau**  Túi nylon trong mờ 28 × 36 cm, hai quai, rau thấy qua túi; trạng thái rỗng/đựng cải; nhánh C chưa có.

**P05 • Cà chua**  Ba quả đỏ Ø6 cm, một quả có vết dập nâu đỏ 1,5 cm; bản thay mới nguyên, bản dập không tự lành.

**P06 • Túi cà chua**  Túi trong 20 × 25 cm, đáy chứa ba quả; bản mở/đóng; trao sau khi trả tiền.

**P07 • Túi nấm**  Túi trong 22 × 28 cm, nấm sò màu be 200 g, miệng gập, nhãn giá 30.000đ dựng hậu kỳ; bản trên khay/trong tay/đã mua.

**P08 • Danh sách chợ**  Giấy 8 × 12 cm, chữ viết tay “rau, cà chua”, ngân sách 100.000đ; thêm nấm chỉ nhánh B 1.3.

Bộ reference: nền trắng/trong suốt, 3/4 và chính diện, đặc tả bề mặt, các trạng thái sử dụng liệt kê trên. Đối chiếu kích thước với bàn tay nhân vật; vật cầm ở đúng tay qua các shot.

### Ghi chú lệch chuẩn

* Chuyển 1:1, không thêm cờ, kết hay lời thoại. Dòng tiêu đề trang `05 / KỊCH BẢN • PHẦN 1` lặp lại ở đầu mỗi tập được bỏ; phần mở đầu, cấu trúc, bối cảnh, đạo cụ chuyển xuống phụ lục này.
* Các lựa chọn A/B/C hội tụ ở tập kế (đúng thiết kế bản gốc), nên công cụ kiểm tra có thể báo chúng là lựa chọn "chỉ mang trạng thái".
* Nhãn nút trong sơ đồ (Nhánh 1A…, Kiểm tra L/Q/R) là nhãn trang duyệt đặt; mã tập, shot, thoại giữ nguyên.

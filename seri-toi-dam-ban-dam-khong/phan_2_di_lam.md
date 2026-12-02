# Tôi dám!Bạn dám không? — PHẦN 2 · Đi làm – Rắn chúa cũng phải chịu thua

> Chuyển 1:1 từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri_Tôi dám, bạn dám không\Phần 2. Đi làm - Rắn chúa cũng phải chịu thua.docx` (sinh bằng `_gen_tu_docx.py`, không biên tập nội dung). Sơ đồ vẽ đúng cấu trúc bản gốc: mỗi tập 4 shot chung → chọn A/B/C → 3 shot nhánh, các nhánh hội tụ ở tập kế và chỉ mang trạng thái (history, L/Q/R, ngân sách…). Tập 04–06 của seri.

**Thể loại:** Hài hước đời thường • Tương tác • Động viên • Không phán xét · live-action 9:16 (đề xuất của bản gốc)

**Cơ chế:** 3 tập × (4 shot chung 22s → chọn A/B/C → 3 shot nhánh 18s) ≈ 40s/tập · A = Lên tiếng (L), B = Quan sát (Q), C = Ranh giới / chuẩn bị (R) · không có lựa chọn thắng/thua

### Sơ đồ phân nhánh PHẦN 2 · Đi làm – Rắn chúa cũng phải chịu thua
```mermaid
flowchart TD
    S01["S01 · Tập 04 · Sếp giao việc lúc gần hết giờ"]
    S01 --> C1{"LỰA CHỌN 1: Bạn dám không?"}
    C1 -->|"1A · Hỏi rõ deadline và việc đang dở."| S01_A["S01_A · Nhánh 1A"]
    C1 -->|"1B · Gật đầu nhận ngay."| S01_B["S01_B · Nhánh 1B"]
    C1 -->|"1C · Đề xuất sáng mai làm."| S01_C["S01_C · Nhánh 1C"]
    S02["S02 · Tập 05 · Đồng nghiệp nhờ việc ngoài phạm vi"]
    S01_A --> S02
    S01_B --> S02
    S01_C --> S02
    S02 --> C2{"LỰA CHỌN 2: Bạn dám không?"}
    C2 -->|"2A · “Xin lỗi, hôm nay mình đang full việc.…"| S02_A["S02_A · Nhánh 2A"]
    C2 -->|"2B · Nhận lời để tránh ngại."| S02_B["S02_B · Nhánh 2B"]
    C2 -->|"2C · “Việc này không thuộc phần mình. Mình x…"| S02_C["S02_C · Nhánh 2C"]
    S03["S03 · Tập 06 · Muốn về đúng giờ nhưng bị kéo lại"]
    S02_A --> S03
    S02_B --> S03
    S02_C --> S03
    S03 --> C3{"LỰA CHỌN 3: Bạn dám không?"}
    C3 -->|"3A · “Hôm nay mình xin phép về trước. Lần sa…"| S03_A["S03_A · Nhánh 3A"]
    C3 -->|"3B · Ở lại dù không muốn."| S03_B["S03_B · Nhánh 3B"]
    C3 -->|"3C · “Mình về trước, việc này mai đầu giờ mì…"| S03_C["S03_C · Nhánh 3C"]
    END_P2(["KẾT PHẦN 2 · Recap phần"])
    S03_A --> END_P2
    S03_B --> END_P2
    S03_C --> END_P2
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

Đi làm

DU • Anh Dũng

**Ngoại hình**  Nam, 34 tuổi, 176 cm, vai vừa, mặt chữ điền mềm, tóc đen side-part, kính gọng đen nhỏ, da sáng vừa. Sơ mi trắng ngà xắn tay, quần âu navy, giày nâu.

**Tính cách / động cơ / diễn xuất**  Quản lý thiết kế, chú trọng kết quả, hay nói “nhanh thôi” vì quen việc; không biết lịch riêng của An. Giọng nam Bắc rõ, dứt khoát nhưng biết nghe.

**Continuity**  W01: cầm brief tay trái; đứng bên phải bàn An; không thay áo giữa các cảnh.

VY • Vy

**Ngoại hình**  Nữ, 25 tuổi, 159 cm, dáng mảnh, mặt trái tim, tóc đen dài qua vai buộc đuôi ngựa, mắt một mí nhẹ, kính tròn bạc. Áo blouse xanh ngọc, quần be, giày bệt.

**Tính cách / động cơ / diễn xuất**  Đồng nghiệp thiện ý nhưng hay nhờ khi deadline gấp. Khi biết ranh giới sẽ tìm tài nguyên khác. Giọng nữ nhanh, hay gật và giơ ngón cái.

**Continuity**  W01–02: ngồi bàn đối diện An; điện thoại ốp tím nhạt.

MI • Minh

**Ngoại hình**  Nam, 26 tuổi, 173 cm, vai rộng vừa, mặt tròn, tóc đen hơi xoăn, không râu. Polo xanh navy, quần xám, giày trắng; áo khoác mỏng xám trên tay lúc tan ca.

**Tính cách / động cơ / diễn xuất**  Hòa đồng, thích rủ mọi người đi uống nước, không coi lời từ chối là xúc phạm. Giọng vui, cười bằng mắt.

**Continuity**  W02: đứng cạnh lối ra, không chặn cửa.

Reference cho mỗi NPC: full body chính diện, 3/4 và sau lưng; cận mặt trung tính, cười nhẹ, bối rối và phản hồi bình thường. Giữ trang phục đã mô tả.

### S01 · Tập 04 / C2.1 • Sếp giao việc lúc gần hết giờ

**Thiết lập**  BG-W01 | An / Anh Dũng / Vy / Minh | NPC: Anh Dũng | P09, P10, P11, P12

**Mục tiêu / xung đột**  Xác định thời hạn và giữ cam kết công việc hiện tại. 16:50, sếp giao chỉnh bộ 12 banner “nhanh thôi”, An còn một bản thiết kế.

**Manh mối / bất ngờ**  File tưởng gấp nhưng hạn nộp là 10:00 sáng mai.

Cảnh chung • 22 giây

**C2.1-S01  |  5s**  WS | Văn phòng, ánh chiều; An bên trái bàn, Dũng đứng phải. Màn hình có bản thiết kế đang làm.

**C2.1-S02  |  6s**  ECU | Đồng hồ 16:50, lịch An ghi 18:00 việc cá nhân.

**C2.1-S03  |  6s**  MS | Dũng đặt tập brief: “Em làm giúp anh cái này trước khi về nhé, nhanh thôi.”

**C2.1-S04  |  5s**  CU | An mở brief 12 dòng. VO: “Nhanh thôi. Một đơn vị thời gian chưa được khoa học xác nhận.” Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 1 · Sếp giao việc lúc gần hết giờ]**

* **1A** · Hỏi rõ deadline và việc đang dở.
* **1B** · Gật đầu nhận ngay.
* **1C** · Đề xuất sáng mai làm.

Chuyển cảnh: C2.2. Lưu mã 2.1A/B/C, giữ trạng thái phát sinh.


### S01_A · Nhánh 1A — Hỏi rõ deadline và việc đang dở.

A  |  Hỏi rõ deadline và việc đang dở.

**C2.1-A1  |  7s**  MCU | An: “Anh ơi, việc này deadline chính xác là khi nào ạ? Em đang dở việc khác.”

**C2.1-A2  |  6s**  MS | Dũng nhìn lịch: “Mai mười giờ. Em gửi bản đang làm trước, banner mai xử lý.”

**C2.1-A3  |  5s**  CU | An ghi 10:00 ngày mai, tiếp tục bản cũ.

**Hậu quả / về sau**  Hai bên thống nhất ưu tiên; chưa nhận thêm hạn tối nay. Dũng biết cần nêu deadline; An có căn cứ khi sắp lịch.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S01_B · Nhánh 1B — Gật đầu nhận ngay.

B  |  Gật đầu nhận ngay.

**C2.1-B1  |  7s**  MS | An: “Dạ, em làm ạ.” Dũng đặt brief rồi đi.

**C2.1-B2  |  6s**  CU | An mở 12 banner, thở dài nhẹ, lịch cũ vẫn chưa xong.

**C2.1-B3  |  5s**  MCU | An nhắn báo tiến độ bản cũ. VO: “Một ngày có 24 giờ, sếp tặng thêm 12 banner.”

**Hậu quả / về sau**  Nhận thêm việc, cần phân bổ thời gian hoặc xin ưu tiên lại. An thấy cái giá của việc nhận chưa rõ hạn; vẫn có thể trao đổi lại.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S01_C · Nhánh 1C — Đề xuất sáng mai làm.

C  |  Đề xuất sáng mai làm.

**C2.1-C1  |  7s**  MCU | An: “Anh ơi, hôm nay em đã sắp xếp về đúng giờ. Mai đầu giờ em làm ngay được không ạ?”

**C2.1-C2  |  6s**  MS | Dũng: “Được, mai trước mười giờ nhé. Gửi anh tiến độ bản cũ trước.”

**C2.1-C3  |  5s**  CU | An xác nhận lịch 08:30–10:00, khép brief.

**Hậu quả / về sau**  Giữ lịch cá nhân, chốt deadline mới. An chịu trách nhiệm thực hiện cam kết ngày mai; sếp thấy kế hoạch rõ.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S02 · Tập 05 / C2.2 • Đồng nghiệp nhờ việc ngoài phạm vi

**Thiết lập**  BG-W01 | An / Anh Dũng / Vy / Minh | NPC: Vy | P10, P13, P14

**Mục tiêu / xung đột**  Xử lý lời nhờ xuất 20 ảnh mà không quên công việc của mình. 17:10, Vy nhắn việc cần sáng mai; An còn việc đã cam kết.

**Manh mối / bất ngờ**  Vy chưa biết thư mục xuất ảnh đã có mẫu tự động.

Cảnh chung • 22 giây

**C2.2-S01  |  5s**  WS | An ở bàn, Vy ở bàn đối diện; cả hai đang dùng máy.

**C2.2-S02  |  6s**  ECU | Điện thoại rung: “Làm giúp mình chút việc này với, mai cần gấp.” Tệp 20 ảnh.

**C2.2-S03  |  6s**  CU | An nhìn bảng nhiệm vụ chưa hoàn thành. VO: “Chút việc có hai mươi anh em.”

**C2.2-S04  |  5s**  MCU | An đặt tay trên bàn phím, chưa gửi phản hồi. Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 2 · Đồng nghiệp nhờ việc ngoài phạm vi]**

* **2A** · “Xin lỗi, hôm nay mình đang full việc. Mai mình hỗ trợ được không?”
* **2B** · Nhận lời để tránh ngại.
* **2C** · “Việc này không thuộc phần mình. Mình xin phép không nhận nhé.”

Chuyển cảnh: C2.3. Lưu mã 2.2A/B/C, giữ trạng thái phát sinh.


### S02_A · Nhánh 2A — “Xin lỗi, hôm nay mình đang full việc. Mai mình hỗ trợ được không?”

A  |  “Xin lỗi, hôm nay mình đang full việc. Mai mình hỗ trợ được không?”

**C2.2-A1  |  7s**  ECU | An gõ đúng tin nhắn, gửi đi.

**C2.2-A2  |  6s**  MCU | Vy đọc, nhắn: “Mai cũng được. Bạn gửi mình mẫu xuất ảnh trước nhé?”

**C2.2-A3  |  5s**  CU | An gửi đường dẫn mẫu, đánh dấu hỗ trợ ngày mai.

**Hậu quả / về sau**  Giữ thời gian hiện tại, vẫn giúp Vy bằng tài nguyên sẵn có. Vy có thể tự làm một phần; An cần giữ lời hẹn nếu đã xác nhận.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S02_B · Nhánh 2B — Nhận lời để tránh ngại.

B  |  Nhận lời để tránh ngại.

**C2.2-B1  |  7s**  ECU | An nhắn: “Ừ, gửi mình nhé.”

**C2.2-B2  |  6s**  MS | Vy vui vẻ giơ ngón cái; An mở thêm thư mục ảnh.

**C2.2-B3  |  5s**  CU | An nhìn hai thanh tiến độ. VO: “Máy tính có đa nhiệm. Mình thì đang thương lượng.”

**Hậu quả / về sau**  Vy được hỗ trợ; An phải dành thêm thời gian, có nguy cơ dồn việc. An có thể báo lại năng lực nếu không kịp thay vì ôm việc đến cuối.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S02_C · Nhánh 2C — “Việc này không thuộc phần mình. Mình xin phép không nhận nhé.”

C  |  “Việc này không thuộc phần mình. Mình xin phép không nhận nhé.”

**C2.2-C1  |  7s**  ECU | An gửi tin nhắn trên, không thêm lời trách móc.

**C2.2-C2  |  6s**  MCU | Vy hơi khựng, rồi đáp: “Ừ, để mình hỏi Minh.”

**C2.2-C3  |  5s**  CU | An gửi tên thư mục mẫu nếu tiện, quay lại việc cũ.

**Hậu quả / về sau**  Không nhận thêm; Vy tự tìm phương án. Có thể cần trao đổi về phân công, nhưng không mặc định tình bạn xấu đi.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S03 · Tập 06 / C2.3 • Muốn về đúng giờ nhưng bị kéo lại

**Thiết lập**  BG-W02 | An / Anh Dũng / Vy / Minh | NPC: Minh, Vy | P09, P12, P15

**Mục tiêu / xung đột**  Ra về đúng kế hoạch hoặc chủ động chọn ở lại. 17:30, Minh rủ uống nước, Vy muốn rà thêm việc.

**Manh mối / bất ngờ**  Minh chỉ định rủ cho vui, không coi lời từ chối là thiếu hòa đồng.

Cảnh chung • 22 giây

**C2.3-S01  |  5s**  WS | An đứng cạnh bàn gần cửa; Minh cầm áo khoác, Vy ngồi bên phải.

**C2.3-S02  |  6s**  ECU | Đồng hồ 17:30, An đeo túi; ghi chú tiến độ còn tùy nhánh trước.

**C2.3-S03  |  6s**  MS | Minh: “Đi uống gì đi!” Vy: “Hay rà nốt cái này?”

**C2.3-S04  |  5s**  CU | An nhìn cửa rồi nhìn hai người. VO: “Cửa ra ngay kia, sao giống vòng phỏng vấn cuối vậy?” Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 3 · Muốn về đúng giờ nhưng bị kéo lại]**

* **3A** · “Hôm nay mình xin phép về trước. Lần sau nhé!”
* **3B** · Ở lại dù không muốn.
* **3C** · “Mình về trước, việc này mai đầu giờ mình làm luôn.”

Kết phần 2: lưu mã 2.3A/B/C và trạng thái. Hiện recap phần; khi chơi nối tiếp, chuyển C3.1; khi chơi độc lập, hiện nút chơi lại / chọn phần khác.


### S03_A · Nhánh 3A — “Hôm nay mình xin phép về trước. Lần sau nhé!”

A  |  “Hôm nay mình xin phép về trước. Lần sau nhé!”

**C2.3-A1  |  7s**  MCU | An cười, nói đúng lời lựa chọn.

**C2.3-A2  |  6s**  MS | Minh: “Ok, hôm khác.” An gửi tiến độ các việc đã nhận trước khi đi.

**C2.3-A3  |  5s**  WS | An ra cửa, vẫy tay.

**Hậu quả / về sau**  Giữ lịch riêng; bàn giao những việc đã cam kết. Bạn bè biết An có lịch cá nhân, vẫn có cơ hội đi cùng lần sau.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S03_B · Nhánh 3B — Ở lại dù không muốn.

B  |  Ở lại dù không muốn.

**C2.3-B1  |  7s**  MS | An đặt túi xuống: “Ừ, mình ở thêm một lúc.”

**C2.3-B2  |  6s**  CU | An mở máy, cùng Vy rà một hạng mục; Minh cất lời mời đi uống.

**C2.3-B3  |  5s**  MCU | An nhìn lịch cá nhân, nhắn dời hẹn nếu cần. VO: “Lịch của mình vừa bị kéo giãn.”

**Hậu quả / về sau**  Ở thêm, có thể hỗ trợ nhóm nhưng lịch cá nhân thay đổi. An nhận thấy mình cần cân nhắc thời gian trước khi đồng ý lần tới.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S03_C · Nhánh 3C — “Mình về trước, việc này mai đầu giờ mình làm luôn.”

C  |  “Mình về trước, việc này mai đầu giờ mình làm luôn.”

**C2.3-C1  |  7s**  MCU | An nói đúng lời lựa chọn, chỉ vào lịch bàn giao.

**C2.3-C2  |  6s**  MS | Vy: “Ừ, mình ghi lại chỗ cần rà.” Minh: “Mai gặp.”

**C2.3-C3  |  5s**  CU | An gửi ghi chú và giờ xử lý, đeo túi đi.

**Hậu quả / về sau**  Rời đúng giờ, có cam kết cụ thể cho phần việc đã thống nhất. An cần hoàn thành việc đúng giờ hẹn; nhóm có thông tin để phối hợp.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]

### KẾT CỤC PHẦN 2

#### END_P2 · KẾT PHẦN 2 – Recap phần *(recap UI, không gán thắng/thua)*

Kết phần 2: lưu mã 2.3A/B/C và trạng thái. Hiện recap phần; khi chơi nối tiếp, chuyển C3.1; khi chơi độc lập, hiện nút chơi lại / chọn phần khác.

06 / CONTINUITY • KẾT PHẦN

Nối cảnh và kiểm tra trạng thái

Văn phòng: 2.1A/C lưu hạn 10:00 hôm sau; 2.1B ghi nhận chưa rõ hạn và có thêm việc. 2.2A ghi hẹn hỗ trợ ngày mai, B ghi nhận 20 ảnh, C không nhận. 2.3A/C gửi tiến độ thật của việc đã nhận, không đánh dấu xong khi chưa xong; B chỉ làm thêm một hạng mục, không mặc định hoàn thành toàn bộ. Lịch cá nhân có thể dời nếu B.

Kết từng tập / kết phần

Khi phát hành tập riêng, sử dụng lời động viên UI đã có ở nhánh được chọn, sau đó hiện nút chơi lại hoặc tập kế. Sau tập thứ ba, recap hiển thị ba lựa chọn thực tế, một lợi ích và một đánh đổi từ các hậu quả đã viết. Không cần quay thêm clip cho recap UI; không gán thắng/thua.

Lượt chơi mẫu của phần

2.1A → 2.2C → 2.3B: Hỏi hạn banner, từ chối việc ngoài phạm vi, ở lại rà một hạng mục.

Giữ nguyên các shot, thoại, asset và hệ thống trạng thái của master. Hình reference và prompt tạo ảnh/video riêng cho từng shot chưa được tạo.

---

## PHỤ LỤC SẢN XUẤT (bản gốc)

FILE 02 / PHẦN 2 • HỒ SƠ SẢN XUẤT

TÔI DÁM  
BẠN DÁM KHÔNG?

PHẦN 02 • ĐI LÀM

3 tập phim ngắn • 9 nhánh lựa chọn • 39 shot cơ sở

Danh mục tập phim

Tập 04  /  C2.1 • Sếp giao việc lúc gần hết giờ  |  13 shot

Tập 05  /  C2.2 • Đồng nghiệp nhờ việc ngoài phạm vi  |  13 shot

Tập 06  /  C2.3 • Muốn về đúng giờ nhưng bị kéo lại  |  13 shot

Cách phát hành

Mỗi tập: 4 shot chung (22 giây) → người chơi chọn A/B/C → 3 shot nhánh (18 giây) → recap hoặc tập tiếp theo. Một lượt khoảng 40 giây/tập, 2 phút/phần, chưa tính thời gian chọn và recap UI.

Cách vào phần độc lập

16:50 thứ Hai; việc đang dở chưa hoàn tất, chưa nhận brief mới hoặc 20 ảnh; có lịch cá nhân lúc 18:00.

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

Phần 02 • ĐI LÀM

**Thời gian & địa điểm**  Thứ Hai, 16:50–17:30 · Văn phòng công ty truyền thông nhỏ

**Tiền đề**  An là thực tập sinh thiết kế, đã có lịch cá nhân sau giờ làm.

BG-W01 • Văn phòng

Phòng 8 × 6 m, trần 2,9 m, sàn vinyl xám, tường trắng ấm; cửa sổ lớn trái, đèn LED trần trung tính. Bàn An 120 × 60 cm ở tiền cảnh trái; màn hình quay chéo 25° về máy, bàn Vy đối diện phải, cửa phòng Dũng cuối phải. Đồng hồ trên tường phải; bảng việc trên màn hình. Ánh chiều 16:50–17:10 từ trái, ánh đèn bổ sung. Không dùng logo công ty thật.

BG-W02 • Khu bàn gần cửa

Cùng văn phòng W01, camera dịch về hành lang gần cửa kính ở hậu cảnh trái. Bàn An tiền cảnh trái, ghế Vy phải, Minh đứng giữa phải; hành lang rộng 1,3 m, không vật cản. Ánh sáng 17:30 giảm nắng nhẹ, LED giữ màu. Cửa mở về phía hành lang, An rời về trái khung.

Bộ asset nền

Mỗi mã BG tạo master wide không nhân vật, bản wide có blocking, cận mặt quầy/bàn từ trục đã khóa và plate trống cho chữ. Tạo background-only trước, sau đó ghép reference người và đạo cụ. Khóa kích thước tương đối, phối cảnh và nguồn sáng; không tự thêm biển hiệu, cửa hoặc vật cản.

04 / DANH MỤC ĐẠO CỤ

Đi làm

**P09 • Đồng hồ văn phòng**  Đồng hồ tròn Ø28 cm viền trắng, số đen; các bản kim 16:50, 17:10, 17:30. Mặt kính không phản chiếu máy.

**P10 • Máy tính An**  Màn hình 24 inch viền đen, bàn phím xám, chuột đen; UI thiết kế trung tính, file bản cũ và banner; text chèn hậu kỳ.

**P11 • Brief 12 banner**  Tập A4 trắng 2 tờ, kẹp đen 19 mm, 12 dòng số thứ tự và ô yêu cầu, không logo; đóng/mở/đặt bàn.

**P12 • Lịch cá nhân**  Sổ A6 xanh nhạt, trang thứ Hai; 18:00 việc cá nhân, dòng lịch 10:00 mai, ghi chú bàn giao; biến thể theo lựa chọn.

**P13 • Điện thoại An**  Điện thoại 15 × 7 cm, ốp xanh xám lì, camera kép góc trái; màn hình chat, máy tính, giờ, QR giả; không thông tin cá nhân thật.

**P14 • Thư mục ảnh / mẫu**  UI thư mục 20 ảnh thumbnail giả, trạng thái mở/đang xuất/xong; mẫu xuất ảnh chỉ hiện khi nhánh A/C đề cập.

**P15 • Túi và áo khoác**  Tote An đen 32 × 36 cm, quai dài, áo khoác Minh xám gấp; An đeo/đặt lại đúng nhánh 2.3.

Bộ reference: nền trắng/trong suốt, 3/4 và chính diện, đặc tả bề mặt, các trạng thái sử dụng liệt kê trên. Đối chiếu kích thước với bàn tay nhân vật; vật cầm ở đúng tay qua các shot.

### Ghi chú lệch chuẩn

* Chuyển 1:1, không thêm cờ, kết hay lời thoại. Dòng tiêu đề trang `05 / KỊCH BẢN • PHẦN 2` lặp lại ở đầu mỗi tập được bỏ; phần mở đầu, cấu trúc, bối cảnh, đạo cụ chuyển xuống phụ lục này.
* Các lựa chọn A/B/C hội tụ ở tập kế (đúng thiết kế bản gốc), nên công cụ kiểm tra có thể báo chúng là lựa chọn "chỉ mang trạng thái".
* Nhãn nút trong sơ đồ (Nhánh 1A…, Kiểm tra L/Q/R) là nhãn trang duyệt đặt; mã tập, shot, thoại giữ nguyên.

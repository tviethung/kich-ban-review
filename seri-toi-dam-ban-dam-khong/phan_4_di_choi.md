# Tôi dám!Bạn dám không? — PHẦN 4 · Đi chơi – Thảnh thơi vô cùng

> Chuyển 1:1 từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri_Tôi dám, bạn dám không\Phần 4. Đi chơi - Thảnh thơi vô cùng.docx` (sinh bằng `_gen_tu_docx.py`, không biên tập nội dung). Sơ đồ vẽ đúng cấu trúc bản gốc: mỗi tập 4 shot chung → chọn A/B/C → 3 shot nhánh, các nhánh hội tụ ở tập kế và chỉ mang trạng thái (history, L/Q/R, ngân sách…). Tập 10–12 của seri.

**Thể loại:** Hài hước đời thường • Tương tác • Động viên • Không phán xét · live-action 9:16 (đề xuất của bản gốc)

**Cơ chế:** 3 tập × (4 shot chung 22s → chọn A/B/C → 3 shot nhánh 18s) ≈ 40s/tập · A = Lên tiếng (L), B = Quan sát (Q), C = Ranh giới / chuẩn bị (R) · không có lựa chọn thắng/thua

### Sơ đồ phân nhánh PHẦN 4 · Đi chơi – Thảnh thơi vô cùng
```mermaid
flowchart TD
    S01["S01 · Tập 10 · Cả nhóm chọn quán bạn không thích"]
    S01 --> C1{"LỰA CHỌN 1: Bạn dám không?"}
    C1 -->|"1A · “Mình hơi không hợp quán đó, mình đề xu…"| S01_A["S01_A · Nhánh 1A"]
    C1 -->|"1B · Đi theo cho vui."| S01_B["S01_B · Nhánh 1B"]
    C1 -->|"1C · Đề xuất phương án trung gian hoặc đi mu…"| S01_C["S01_C · Nhánh 1C"]
    S02["S02 · Tập 11 · Tới lúc chia tiền"]
    S01_A --> S02
    S01_B --> S02
    S01_C --> S02
    S02 --> C2{"LỰA CHỌN 2: Bạn dám không?"}
    C2 -->|"2A · “Hay mình chia theo phần mỗi người gọi?”"| S02_A["S02_A · Nhánh 2A"]
    C2 -->|"2B · Im lặng trả theo chia đều."| S02_B["S02_B · Nhánh 2B"]
    C2 -->|"2C · Nói rõ ràng hơn về sự công bằng."| S02_C["S02_C · Nhánh 2C"]
    S03["S03 · Tập 12 · Muốn về sớm nhưng ngại"]
    S02_A --> S03
    S02_B --> S03
    S02_C --> S03
    S03 --> C3{"LỰA CHỌN 3: Bạn dám không?"}
    C3 -->|"3A · “Mình hơi mệt, xin phép về trước nhé.”"| S03_A["S03_A · Nhánh 3A"]
    C3 -->|"3B · Ở lại đến khi mọi người tan."| S03_B["S03_B · Nhánh 3B"]
    C3 -->|"3C · “Mình về trước, lần sau mình bù.”"| S03_C["S03_C · Nhánh 3C"]
    S03_A --> KQ
    S03_B --> KQ
    S03_C --> KQ
    KQ{"Kiểm tra: nhóm L/Q/R nhiều nhất trong history"}
    KQ -->|"nhiều L nhất"| END_E01(["E01 · Tôi đã thử lên tiếng"])
    KQ -->|"nhiều Q nhất"| END_E02(["E02 · Tôi đã nhận ra mình cần gì"])
    KQ -->|"nhiều R nhất"| END_E03(["E03 · Tôi đã chọn nhịp độ của mình"])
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

Đi chơi

LI • Linh

**Ngoại hình**  Nữ, 22 tuổi, 160 cm, dáng tròn khỏe, mặt tròn, mắt to, tóc nâu đen buộc nửa đầu, mái thưa.

**Tính cách / động cơ / diễn xuất**  Bạn thân An; tinh ý, đôi khi cũng ngại, hỗ trợ bạn không nói thay. Giọng nữ sáng, hay nghiêng đầu khi nghe.

**Continuity**  S: áo hoodie lavender mỏng, quần jean đen, balô kem. F: áo sơ mi vàng bơ, quần jeans xanh, túi vải nhỏ.

KH • Khoa

**Ngoại hình**  Nam, 22 tuổi, 178 cm, dáng cao gầy, mặt hơi dài, tóc đen mái rủ, da trung bình, kính không có.

**Tính cách / động cơ / diễn xuất**  Bạn cùng lớp; năng động, hơi thiếu tổ chức, hay chọn cách nhanh nhất. Có thể nhận sai khi được chỉ rõ. Giọng nam trẻ, nhịp nhanh; hay vuốt gáy khi bối rối.

**Continuity**  S: áo thun xanh than, sơ mi caro xám khoác ngoài, quần kaki. F: áo thun navy, quần be, sneaker xám.

PH • Phương

**Ngoại hình**  Nữ, 23 tuổi, 167 cm, dáng cao cân đối, mặt góc cạnh mềm, tóc đen dài ngang lưng buộc thấp, mắt nâu, môi sắc tự nhiên.

**Tính cách / động cơ / diễn xuất**  Bạn đi chơi, thẳng tính nhưng quan tâm; muốn ăn nhẹ, sẵn lòng giúp cộng hóa đơn. Giọng bình tĩnh, mỉm cười nhẹ, không cười nhạo.

**Continuity**  F: áo sơ mi xanh rêu, quần trắng ngà, túi chéo đen, giày vải be.

Reference cho mỗi NPC: full body chính diện, 3/4 và sau lưng; cận mặt trung tính, cười nhẹ, bối rối và phản hồi bình thường. Giữ trang phục đã mô tả.

### S01 · Tập 10 / C4.1 • Cả nhóm chọn quán bạn không thích

**Thiết lập**  BG-F01 | An / Linh / Khoa / Phương | NPC: Linh, Khoa, Phương | P21, P22, P23

**Mục tiêu / xung đột**  Thống nhất địa điểm phù hợp ngân sách và khẩu vị. Nhóm chọn quán nướng dự kiến 250.000đ/người; An muốn ăn nhẹ khoảng 150.000đ.

**Manh mối / bất ngờ**  Phương cũng muốn ăn nhẹ nhưng chưa nói.

Cảnh chung • 22 giây

**C4.1-S01  |  5s**  WS | Bốn bạn đứng ngoài phố; quán nướng sau lưng Khoa, quán bún ở phía trái xa.

**C4.1-S02  |  6s**  ECU | Điện thoại hiện thực đơn quán nướng, mức dự kiến 250.000đ/người.

**C4.1-S03  |  6s**  MS | Khoa: “Chốt quán này nha?” Linh gật, Phương nhìn thực đơn.

**C4.1-S04  |  5s**  CU | An nhìn mục ngân sách 150.000đ. VO: “Ví đang biểu quyết bằng hình thức im lặng.” Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 1 · Cả nhóm chọn quán bạn không thích]**

* **1A** · “Mình hơi không hợp quán đó, mình đề xuất chỗ khác được không?”
* **1B** · Đi theo cho vui.
* **1C** · Đề xuất phương án trung gian hoặc đi muộn hơn.

Chuyển cảnh: C4.2. Lưu mã 4.1A/B/C, giữ trạng thái phát sinh.


### S01_A · Nhánh 1A — “Mình hơi không hợp quán đó, mình đề xuất chỗ khác được không?”

A  |  “Mình hơi không hợp quán đó, mình đề xuất chỗ khác được không?”

**C4.1-A1  |  7s**  MCU | An nói câu lựa chọn, chỉ quán bún.

**C4.1-A2  |  6s**  MS | Phương: “Tớ cũng muốn ăn nhẹ.” Khoa: “Vậy qua quán bún đi, tiện nói chuyện.”

**C4.1-A3  |  5s**  WS | Nhóm đi về quán bún, menu mức thấp hơn.

**Hậu quả / về sau**  Cả nhóm đồng thuận quán bún; bữa ăn phù hợp ngân sách hơn. An biết sở thích của mình có thể trùng với người khác.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S01_B · Nhánh 1B — Đi theo cho vui.

B  |  Đi theo cho vui.

**C4.1-B1  |  7s**  MS | An: “Ừ, vào thôi.” Khoa mở cửa.

**C4.1-B2  |  6s**  CU | An chọn món riêng vừa túi tiền nếu có; nhìn các món chung nhóm gọi.

**C4.1-B3  |  5s**  MCU | An ngồi cùng bạn. VO: “Hôm nay chọn vui, nhớ kiểm tra ví trước khi gọi.”

**Hậu quả / về sau**  Vẫn tham gia; giá và món có thể ít phù hợp hơn. An có thể thỏa thuận cách tính món chung, nói trước ngân sách lần sau.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S01_C · Nhánh 1C — Đề xuất phương án trung gian hoặc đi muộn hơn.

C  |  Đề xuất phương án trung gian hoặc đi muộn hơn.

**C4.1-C1  |  7s**  MCU | An: “Hay mọi người ăn nướng, mình ăn nhẹ trước rồi qua ngồi cùng một lát?”

**C4.1-C2  |  6s**  MS | Linh: “Được, nhắn khi tới nhé.” Khoa đồng ý giữ ghế nếu quán cho phép.

**C4.1-C3  |  5s**  WS | An đi mua món nhẹ, nhắn nhóm giờ gặp lại.

**Hậu quả / về sau**  An giữ ngân sách; bỏ lỡ một phần thời gian ăn cùng bạn. Nhóm có cách tham gia linh hoạt mà không ép tất cả giống nhau.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S02 · Tập 11 / C4.2 • Tới lúc chia tiền

**Thiết lập**  BG-F02 | An / Linh / Khoa / Phương | NPC: Linh, Khoa, Phương | P21, P24, P25, P26

**Mục tiêu / xung đột**  Thống nhất cách chia hóa đơn không gây căng thẳng. Hóa đơn có món riêng khác giá; Khoa đề xuất chia đều.

**Manh mối / bất ngờ**  Khoa tưởng các phần gần bằng nhau, chưa nhìn chi tiết.

Cảnh chung • 22 giây

**C4.2-S01  |  5s**  WS | Bốn người quanh bàn; An bên trái, Khoa đối diện, Linh và Phương hai bên.

**C4.2-S02  |  6s**  ECU | Hóa đơn chi tiết món riêng và món chung. Dùng bản prop phù hợp lựa chọn 4.1.

**C4.2-S03  |  6s**  MS | Khoa: “Chia đều cho nhanh nhé?” An nhìn dòng món riêng của mình.

**C4.2-S04  |  5s**  CU | An mở máy tính. VO: “Chia đều là phép toán. Chia công bằng còn cần dữ kiện.” Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 2 · Tới lúc chia tiền]**

* **2A** · “Hay mình chia theo phần mỗi người gọi?”
* **2B** · Im lặng trả theo chia đều.
* **2C** · Nói rõ ràng hơn về sự công bằng.

Chuyển cảnh: C4.3. Lưu mã 4.2A/B/C, giữ trạng thái phát sinh.


### S02_A · Nhánh 2A — “Hay mình chia theo phần mỗi người gọi?”

A  |  “Hay mình chia theo phần mỗi người gọi?”

**C4.2-A1  |  7s**  MCU | An nói đúng câu, chỉ các dòng món riêng.

**C4.2-A2  |  6s**  2S | Khoa: “À, được. Món chung chia bốn, món riêng ai gọi người đó trả.”

**C4.2-A3  |  5s**  ECU | An nhập số tiền đúng hóa đơn nhánh và thanh toán.

**Hậu quả / về sau**  Chia theo món, thống nhất phần chung; tốn thêm chút thời gian. Nhóm có thể dùng cách tính minh bạch ở lần sau.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S02_B · Nhánh 2B — Im lặng trả theo chia đều.

B  |  Im lặng trả theo chia đều.

**C4.2-B1  |  7s**  MS | An gật đầu, Khoa chia tổng cho bốn.

**C4.2-B2  |  6s**  ECU | An chuyển đúng mức chia đều của hóa đơn tương ứng.

**C4.2-B3  |  5s**  CU | An lưu hóa đơn. VO: “Hôm nay mình ưu tiên nhanh. Lần sau có thể bàn trước.”

**Hậu quả / về sau**  Xong nhanh, An trả nhiều hơn phần mình dùng theo ví dụ thiết kế. An nhận ra cần thỏa thuận ngân sách trước nếu điều đó quan trọng.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S02_C · Nhánh 2C — Nói rõ ràng hơn về sự công bằng.

C  |  Nói rõ ràng hơn về sự công bằng.

**C4.2-C1  |  7s**  MCU | An: “Mình gọi ít hơn, chia đều thì phần mình cao hơn. Mình muốn trả đúng món và phần chung nhé.”

**C4.2-C2  |  6s**  MS | Khoa xem lại: “Ừ, mình tính theo món.” Phương hỗ trợ cộng.

**C4.2-C3  |  5s**  ECU | Nhóm đối chiếu đủ tổng, An chuyển khoản phần của mình.

**Hậu quả / về sau**  Giải thích lý do, đôi bên hiểu nhau; mất thêm thời gian đối chiếu. Nhóm biết ranh giới tiền bạc của An, không cần gán ai là người xấu.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]


### S03 · Tập 12 / C4.3 • Muốn về sớm nhưng ngại

**Thiết lập**  BG-F03 | An / Linh / Khoa / Phương | NPC: Linh, Khoa, Phương | P21, P27, P28

**Mục tiêu / xung đột**  Chọn cách rời buổi chơi phù hợp với sức lực. 21:00, nhóm muốn sang quán nước; An đã mệt.

**Manh mối / bất ngờ**  Linh cũng phải dậy sớm, lời từ chối có thể mở đường cho bạn nói nhu cầu.

Cảnh chung • 22 giây

**C4.3-S01  |  5s**  WS | Nhóm đứng trước quán, đèn phố lên; An đứng gần lối ra.

**C4.3-S02  |  6s**  ECU | Điện thoại 21:00, An nhìn thông báo báo thức sáng mai.

**C4.3-S03  |  6s**  MS | Khoa: “Đi tăng hai không?” Phương cười, Linh chờ.

**C4.3-S04  |  5s**  CU | An xoa nhẹ vai, VO: “Pin điện thoại còn 12%. Pin giao tiếp thì không hiện số.” Dừng lựa chọn.

UI: “Bạn dám không?” — Hiện 3 lựa chọn dưới đây; giữ hình, tắt VO, không giới hạn thời gian chọn.

**[LỰA CHỌN 3 · Muốn về sớm nhưng ngại]**

* **3A** · “Mình hơi mệt, xin phép về trước nhé.”
* **3B** · Ở lại đến khi mọi người tan.
* **3C** · “Mình về trước, lần sau mình bù.”

Kết phần 4: lưu mã 4.3A/B/C và trạng thái. Hiện recap phần; chuyển E01 / E02 / E03 theo lịch sử; nếu chơi độc lập, chỉ tính các tình huống đã chơi.


### S03_A · Nhánh 3A — “Mình hơi mệt, xin phép về trước nhé.”

A  |  “Mình hơi mệt, xin phép về trước nhé.”

**C4.3-A1  |  7s**  MCU | An nói đúng câu, mỉm cười.

**C4.3-A2  |  6s**  MS | Linh: “Ừ, tớ cũng về sớm. Về tới nhà nhắn nhé.” Khoa vẫy tay.

**C4.3-A3  |  5s**  WS | An đi về phía điểm đón xe, nhắn kế hoạch về an toàn.

**Hậu quả / về sau**  Được nghỉ sớm; không tham gia tăng hai. An có thể chia sẻ nhu cầu mà vẫn giữ tình bạn.

**Lời động viên UI**  Bạn vừa thử nói điều mình cần. Một bước nhỏ cũng đáng ghi nhận. [Lên tiếng]


### S03_B · Nhánh 3B — Ở lại đến khi mọi người tan.

B  |  Ở lại đến khi mọi người tan.

**C4.3-B1  |  7s**  MS | An: “Ừ, đi thêm một lúc.” Cả nhóm đi về quán nước.

**C4.3-B2  |  6s**  CU | An gọi nước, ngồi nghỉ; ánh đồng hồ chuyển 22:00.

**C4.3-B3  |  5s**  WS | Nhóm chào nhau. VO: “Hôm nay mình chọn thêm thời gian với bạn, giờ chọn nghỉ.”

**Hậu quả / về sau**  Có thêm thời gian chung, nhưng về muộn và mệt hơn. An có thể lên giới hạn giờ về cho lần tới; không cần tự trách.

**Lời động viên UI**  Bạn đã chọn cách phù hợp lúc đó. Nếu muốn, lần sau vẫn còn cơ hội thử khác. [Quan sát]


### S03_C · Nhánh 3C — “Mình về trước, lần sau mình bù.”

C  |  “Mình về trước, lần sau mình bù.”

**C4.3-C1  |  7s**  MCU | An nói câu lựa chọn: “Mình về trước, lần sau mình bù.”

**C4.3-C2  |  6s**  MS | Phương: “Không cần bù đâu, nghỉ đi. Hẹn hôm khác.”

**C4.3-C3  |  5s**  CU | An lưu lời hẹn tùy lịch, vẫy tay và rời đi. VO: “Tình bạn không phải bảng chấm công.”

**Hậu quả / về sau**  Về sớm, thể hiện mong muốn gặp lại; không tạo món nợ. An hiểu có thể giữ kết nối mà không phải đánh đổi sự nghỉ ngơi.

**Lời động viên UI**  Bạn có quyền chọn cách và nhịp độ phù hợp với mình. [Ranh giới]

### KẾT CỤC PHẦN 4

Kết phần 4: lưu mã 4.3A/B/C và trạng thái. Hiện recap phần; chuyển E01 / E02 / E03 theo lịch sử; nếu chơi độc lập, chỉ tính các tình huống đã chơi.

06 / CONTINUITY • KẾT PHẦN

Nối cảnh và kiểm tra trạng thái

4.1A chuyển tới quán bún; B ở quán nướng; C An ăn riêng và gặp lại nhóm tại quán tráng miệng. 4.2 chỉ chia hóa đơn của bữa/quán có An tham gia, không tính bữa nướng của nhánh C. Giá minh họa dưới đây là dữ liệu hư cấu cho đạo cụ, đơn vị nghìn đồng. Hóa đơn chung chia bốn, món riêng do từng người trả.

| Quán theo 4.1 | Món riêng An/Linh/Khoa/Phương | Món chung | Tổng / chia đều | An theo món |
|---|---|---|---|---|
| A • Bún | 80 / 120 / 100 / 100 | 40 | 440 / 110 | 90 |
| B • Nướng | 120 / 240 / 200 / 200 | 160 | 920 / 230 | 160 |
| C • Tráng miệng | 40 / 80 / 60 / 60 | 40 | 280 / 70 | 50 |

4.2A/C thanh toán phần theo món; B theo chia đều. 4.3A/C về 21:00, B về 22:00. Khóa biến thể set F02/F03, hóa đơn, màn máy tính, số tiền trên UI và hướng rời quán theo nhánh 4.1. Nếu chọn replay, reset trạng thái của cảnh được chơi lại và các cảnh sau, không cộng điểm hai lần.

Kết từng tập / kết phần

Khi phát hành tập riêng, sử dụng lời động viên UI đã có ở nhánh được chọn, sau đó hiện nút chơi lại hoặc tập kế. Sau tập thứ ba, recap hiển thị ba lựa chọn thực tế, một lợi ích và một đánh đổi từ các hậu quả đã viết. Không cần quay thêm clip cho recap UI; không gán thắng/thua.

Lượt chơi mẫu của phần

4.1C → 4.2A → 4.3C: Ăn riêng rồi gặp bạn ở quán tráng miệng, trả 50.000đ tại quán, về 21:00.

Giữ nguyên các shot, thoại, asset và hệ thống trạng thái của master. Hình reference và prompt tạo ảnh/video riêng cho từng shot chưa được tạo.

07 / KẾT THÚC

Tổng kết hành trình • 3 biến thể

Đếm số lần L/Q/R trong history. Chọn recap theo nhóm xuất hiện nhiều nhất; nếu bằng nhau ưu tiên nhóm của lựa chọn cuối trong số nhóm bằng điểm. Các nhóm chỉ mô tả cách ứng xử, không đo giá trị hoặc sự mạnh mẽ của người chơi. Dùng nền phòng An trung tính (góc bàn nhỏ cạnh cửa sổ, tường kem, đèn vàng dịu) hoặc plate montage từ footage đã quay, không bắt buộc phát sinh set mới; phương án sản xuất cơ sở dùng montage.

#### END_E01 · E01 – Tôi đã thử lên tiếng *(tổng kết theo history, không thắng/thua)*

**E01-01  |  6s**  Montage 6s: cận tay hỏi giá, tin nhắn hỏi hạn, giơ tay, hoặc chia tiền; chỉ lấy clip L thực sự đã chọn.

**E01-02  |  6s**  MCU 6s: An mỉm cười nhìn máy. VO: “Mình không cần nói thật hay. Mình chỉ cần nói điều mình muốn.”

#### END_E02 · E02 – Tôi đã nhận ra mình cần gì *(tổng kết theo history, không thắng/thua)*

**E02-01  |  6s**  Montage 6s: ví, ghi chú, bản phác hoặc đồng hồ từ clip Q đã chọn; không dựng như thất bại.

**E02-02  |  6s**  MCU 6s: An thả lỏng, VO: “Có lúc mình chọn im lặng. Giờ mình hiểu mình hơn một chút.”

#### END_E03 · E03 – Tôi đã chọn nhịp độ của mình *(tổng kết theo history, không thắng/thua)*

**E03-01  |  6s**  Montage 6s: đặt đồ xuống, ghi lịch, nhắn riêng, hoặc rời quán từ clip R đã chọn.

**E03-02  |  6s**  MCU 6s: An gật nhẹ. VO: “Mình có quyền từ chối, chuẩn bị và thử lại khi sẵn sàng.”

#### Màn hình cuối dùng chung & lượt chơi mẫu

Màn hình cuối dùng chung: “Tôi dám một lần nhỏ hôm nay. Còn bạn, bạn dám không?” Kèm nhật ký 12 tình huống, lựa chọn chơi lại hoặc chọn phần khác. Không có nhãn thắng/thua. Nếu chỉ chơi phần 4, nhật ký hiển thị 3 tình huống đã chơi.

Lượt chơi mẫu • nhập vai An

Tôi chọn 1.1A → 1.2B → 1.3C → 2.1A → 2.2C → 2.3B → 3.1C → 3.2A → 3.3B → 4.1C → 4.2A → 4.3C. Tôi trả 22.000đ cho rau, 20.000đ cho cà chua, từ chối nấm, còn 58.000đ. Tôi hỏi hạn banner, từ chối việc ngoài phạm vi nhưng ở lại rà một hạng mục; học bằng cách hỏi bạn, chia lại việc nhóm, giữ bản phác. Tôi ăn riêng rồi gặp bạn ở quán tráng miệng, trả 50.000đ phần mình tại quán, sau đó về lúc 21:00. Tổng L=4, Q=3, R=5 → E03. Chi phí món ăn riêng trước khi gặp lại không xác định, không tự tính thêm.

Sản xuất: bản này có lời thoại, hành động và shot ID; chưa tạo hình reference thực tế, clip, prompt tiếng Anh riêng cho mỗi shot hoặc engine tương tác.

---

## PHỤ LỤC SẢN XUẤT (bản gốc)

FILE 04 / PHẦN 4 • HỒ SƠ SẢN XUẤT

TÔI DÁM  
BẠN DÁM KHÔNG?

PHẦN 04 • ĐI CHƠI

3 tập phim ngắn • 9 nhánh lựa chọn • 39 shot cơ sở + 6 shot kết thúc series

Danh mục tập phim

Tập 10  /  C4.1 • Cả nhóm chọn quán bạn không thích  |  13 shot

Tập 11  /  C4.2 • Tới lúc chia tiền  |  13 shot

Tập 12  /  C4.3 • Muốn về sớm nhưng ngại  |  13 shot

Cách phát hành

Mỗi tập: 4 shot chung (22 giây) → người chơi chọn A/B/C → 3 shot nhánh (18 giây) → recap hoặc tập tiếp theo. Một lượt khoảng 40 giây/tập, 2 phút/phần, chưa tính thời gian chọn và recap UI. Tổng kết series thêm 12 giây/lượt.

Cách vào phần độc lập

18:30 thứ Sáu; chưa chọn quán; bốn bạn có mặt; chưa thanh toán; giờ về chưa xác định.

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

Phần 04 • ĐI CHƠI

**Thời gian & địa điểm**  Tối thứ Sáu, 18:30–21:00 · Phố ẩm thực và quán ăn

**Tiền đề**  An muốn vui cùng bạn bè trong ngân sách và sức lực của mình.

BG-F01 • Phố ẩm thực

Vỉa hè rộng 2,5 m, mặt tiền quán nướng gỗ tối, kính và đèn vàng bên phải, quán bún tường kem biển xanh ở xa trái. An trái, Linh gần giữa, Khoa phải, Phương sau phải. 18:30 trời xanh chạng vạng, đèn biển ấm; người đi bộ nền mờ. Biển hiệu hư cấu, không thấy giao thông nguy hiểm.

BG-F02 • Bàn ăn / ba biến thể

Bàn gỗ 120 × 75 cm, ghế đệm nâu, An trái, Khoa đối diện, Linh và Phương hai đầu. A: quán bún, tường kem, đèn trắng ấm, bát sứ. B: quán nướng, gỗ tối, hút khói trên bàn, ánh vàng, vỉ nướng nguội lúc tính tiền. C: nhóm gặp lại ở quán tráng miệng, tường xanh xám, ly thủy tinh; An không trả phần bữa nướng trước đó. Khóa bố cục ghế và camera; thay nền/đồ ăn/hóa đơn cùng nhau.

BG-F03 • Lối ra quán / quán nước

Ngoài quán, vỉa hè 2,5 m, cửa kính phía phải, đèn vàng sau lưng; điểm đón xe bên trái, tách khỏi lòng đường. An gần lối ra, ba bạn bên phải. Lúc 21:00 trời tối, đèn đường trắng ấm; nhánh ở lại có insert quán nước (bàn tròn 70 cm, đèn hổ phách) rồi trở lại cửa lúc 22:00. Nền tương ứng quán F02, không nhảy sai địa điểm.

Bộ asset nền

Mỗi mã BG tạo master wide không nhân vật, bản wide có blocking, cận mặt quầy/bàn từ trục đã khóa và plate trống cho chữ. Tạo background-only trước, sau đó ghép reference người và đạo cụ. Khóa kích thước tương đối, phối cảnh và nguồn sáng; không tự thêm biển hiệu, cửa hoặc vật cản.

04 / DANH MỤC ĐẠO CỤ

Đi chơi

**P21 • Điện thoại đi chơi**  Chính P13, thêm màn hình nhóm, menu, máy tính, thông báo giờ; UI thay theo cảnh, không đổi ốp.

**P22 • Menu quán nướng**  Menu giả lập 20 × 28 cm màu nâu, hình món nướng, dự kiến 250.000đ/người; bản điện thoại và bản giấy cùng dữ liệu.

**P23 • Menu quán bún**  Bảng/menu xanh kem, món riêng 70–120 nghìn, đồ uống 20–30 nghìn; đủ dễ đọc khi chèn text hậu kỳ.

**P24 • Hóa đơn**  Giấy nhiệt trắng 8 × 15 cm, góc hơi cong, dòng riêng theo từng người và dòng món chung. 3 biến thể A/B/C theo bảng số liệu. Không lộ tài khoản.

**P25 • Bộ bàn ăn**  A: bát sứ trắng Ø18 cm, đũa gỗ, ly nước; B: đĩa gốm đen Ø22 cm, vỉ nướng đã tắt; C: ly tráng miệng, đĩa nhỏ. Số món ăn dở giữ khớp.

**P26 • Màn thanh toán**  QR hư cấu trên tấm mica 10 × 15 cm; màn xác nhận giả lập hiện số tiền theo nhánh; không thực hiện chuyển khoản thật.

**P27 • Túi đeo chéo**  Túi da nâu lì 22 × 16 × 6 cm, khóa nam châm, dây qua vai phải An; luôn theo người khi về.

**P28 • Ly nước tăng hai**  Ly thủy tinh Ø7 × 13 cm, trà đá vàng nhạt, ống hút giấy, khăn giấy trắng; chỉ xuất hiện nhánh 4.3B, giảm lượng nước theo thời gian.

Bộ reference: nền trắng/trong suốt, 3/4 và chính diện, đặc tả bề mặt, các trạng thái sử dụng liệt kê trên. Đối chiếu kích thước với bàn tay nhân vật; vật cầm ở đúng tay qua các shot.

**P13 • Điện thoại An**  Điện thoại 15 × 7 cm, ốp xanh xám lì, camera kép góc trái; màn hình chat, máy tính, giờ, QR giả; không thông tin cá nhân thật.

### Ghi chú lệch chuẩn

* Chuyển 1:1, không thêm cờ, kết hay lời thoại. Dòng tiêu đề trang `05 / KỊCH BẢN • PHẦN 4` lặp lại ở đầu mỗi tập được bỏ; phần mở đầu, cấu trúc, bối cảnh, đạo cụ chuyển xuống phụ lục này.
* Các lựa chọn A/B/C hội tụ ở tập kế (đúng thiết kế bản gốc), nên công cụ kiểm tra có thể báo chúng là lựa chọn "chỉ mang trạng thái".
* Nhãn nút trong sơ đồ (Nhánh 1A…, Kiểm tra L/Q/R) là nhãn trang duyệt đặt; mã tập, shot, thoại giữ nguyên.

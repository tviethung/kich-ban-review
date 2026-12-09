# KỊCH BẢN PHÂN NHÁNH — VƯƠNG MIỆN TRONG BÓNG TỐI

> Chuyển 1:1 từ `C:\Users\Administrator\phanh.kich ban fmv\VƯƠNG MIỆN TRONG BÓNG TỐI (FMV GAME.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: VƯƠNG MIỆN TRONG BÓNG TỐI (FMV GAME)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật phương Tây (Kael, Elena, Seraphina) |
| Thể loại · cơ chế | Tâm lý, Hành động, Ngầm chiến, Tương tác lựa chọn · POV góc nhìn thứ nhất của Kael; 3 cảnh chính + 3 kết cục, mỗi cảnh 3 lựa chọn tương tác |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Hầm rượu ngầm – 23:30 (S01) · B: Phòng làm việc riêng – 01:15 (S02) · C: Bến cảng đêm – 22:40 (S03) |
| Nhân vật | `kael` Kael (POV, 34t, thủ lĩnh gia tộc Vespera; tóc vuốt ngược, sẹo mảnh ở đuôi lông mày trái, sơ mi đen, áo khoác da/vest đen, nhẫn bạc đen) · `elena` Elena (31t, phu nhân gia tộc / cố vấn ngầm; tóc đen dài búi thấp, đầm đen tuyền hoặc đỏ đô, găng tay da mảnh) · `seraphina` Seraphina (25t, người liên lạc; tóc bob nâu khói/bạch kim, đầm lụa xẻ tà xanh rêu hoặc trench coat dài tối màu) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_NGAI_VANG_BAT_BAI` · `END_VIEN_DAN_CUOI_CUNG` · `END_BONG_TOI_NUOT_CHUNG` (bản gốc không có ID, ID đặt theo tên; lựa chọn 3 dẫn thẳng tới từng kết) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Hầm rượu ngầm 23:30, Seraphina đưa thẻ nhớ"] --> C1{"LỰA CHỌN 1: 5 giây"}
    C1 -->|"1A · Giữ cảnh giác, từ chối"| S02["S02 · Phòng làm việc riêng 01:15, Elena bước vào"]
    C1 -->|"1B · Cầm thẻ nhớ để kiểm tra"| S02
    C1 -->|"1C · Chặn cổ tay, hỏi ai cử cô tới"| S02
    S02 --> C2{"LỰA CHỌN 2: 6 giây"}
    C2 -->|"2A · Đặt niềm tin vào Elena"| S03["S03 · Bến cảng đêm 22:40, hai phe đối mặt"]
    C2 -->|"2B · Giữ kín kế hoạch riêng"| S03
    C2 -->|"2C · Thử phản ứng của Elena"| S03
    S03 --> C3{"LỰA CHỌN 3: 6 giây"}
    C3 -->|"3A · Ra hiệu Elena siết vòng vây"| E_1(["ENDING 1 · Ngai Vàng Bất Bại"])
    C3 -->|"3B · Rút súng lao về phía Seraphina"| E_2(["ENDING 2 · Viên Đạn Cuối Cùng"])
    C3 -->|"3C · Bước lên, chấp nhận thỏa thuận"| E_3(["ENDING 3 · Bóng Tối Nuốt Chửng"])
```

### Mở đầu / Tóm tắt

Bản gốc không có đoạn tóm tắt (bản gốc chưa ghi). Thông tin mở đầu của bản gốc:

**Thể loại:** Tâm lý, Hành động, Ngầm chiến, Tương tác lựa chọn

**Góc quay chủ đạo:** POV (Góc nhìn thứ nhất của nhân vật Kael – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Cấu trúc:** 3 Cảnh chính + 3 Kết cục (Mỗi cảnh gồm 3 lựa chọn tương tác và 3–4 shot quay liền mạch)

### Tuyến nhân vật

Góc quay chủ đạo: POV (Góc nhìn thứ nhất của nhân vật Kael – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Tạo hình nhân vật & bối cảnh**

**Kael** (POV – 34t – Thủ lĩnh gia tộc Vespera): Tóc vuốt ngược gọn gàng, vết sẹo mảnh mờ ở đuôi lông mày trái. Mặc áo sơ mi đen mở 2 nút trên, áo khoác da/vest đen tối giản, đeo nhẫn bạc đen trên ngón trỏ.

**Elena** (31t – Phu nhân gia tộc / Cố vấn ngầm): Tóc đen dài búi thấp gọn gàng, trang điểm tông trầm/rượu vang, ánh mắt sắc sảo điềm tĩnh. Mặc đầm dạ hội/đầm ôm màu đen tuyền hoặc đỏ đô, găng tay da mảnh.

**Seraphina** (25t – Người liên lạc): Tóc bob màu nâu khói/bạch kim uốn nhẹ, vẻ ngoài quyến rũ mềm mỏng nhưng ánh mắt luôn dò xét. Mặc đầm lụa xẻ tà màu xanh rêu hoặc khoác trench coat dài tối màu.

### S01 · Hầm rượu ngầm — 23:30 (bản gốc chưa ghi thời lượng)

**Bối cảnh:** Hầm rượu dưới lòng đất, tường gạch đá tối màu, dãy kệ rượu vang cổ điển, ánh đèn vàng hắt xuống từ trần thấp. Tiếng nhạc jazz trầm và tiếng bước chân vang nhẹ.

**Shot 1 (Wide / Slow Push-in):** Máy ngang tầm mắt đẩy chậm từ lối vào hầm rượu qua kệ vang tối màu, dừng lại trước bàn rượu.

**Shot 2 (Medium Shot – POV):** Seraphina bước từ vùng sáng mờ vào khung hình trung cảnh, đặt ly vang đỏ xuống bàn, khẽ nghiêng người và nhìn thẳng vào ống kính với nụ cười nửa miệng.

**SERAPHINA:** *(Giọng êm ái, thấp hẳn)* Đêm nay các gia tộc đối thủ đều đang chờ tin từ anh, Kael. Chỉ cần anh ký vào bản chuyển giao tuyến cảng này... người đàn bà ngồi trên ngai vàng bên cạnh anh chưa chắc đã giữ được vị trí đó đến sáng mai đâu.

**Shot 3 (Medium Close-up / Slow Push-in):** Máy đẩy chậm tới gần khi Seraphina tiến thêm nửa bước, khẽ chạm nhẹ cổ tay áo Kael và kẹp một chiếc thẻ nhớ giữa hai ngón tay đưa ra trước khung hình.

**SERAPHINA:** Bằng chứng phản bội của gia tộc bên vợ anh... em đã chuẩn bị sẵn. Nhưng đổi lại, em muốn một chỗ đứng thật sự.

**Shot 4 (Close-up – Seraphina):** Cận mặt giữ biểu cảm dò xét và im lặng trong 1.5 giây trước khi hiện lựa chọn, sau đó nối thẳng sang phản ứng tương ứng.

**[LỰA CHỌN 1 – 5 GIÂY]**

* **1A** · Giữ thái độ cảnh giác, từ chối: "Tôi không bao giờ làm ăn bằng cách bán đứng người nhà trước mặt kẻ thứ ba."
  * (Seraphina khựng lại, cười nhạt: "Vậy hãy xem anh giữ được lòng trung thành đến bao giờ." -> Chuyển cảnh)
* **1B** · Cầm lấy thẻ nhớ để kiểm tra: "Đưa đây. Tôi muốn xem cô nói thật hay đang dựng chuyện."
  * (Seraphina mỉm cười trao thẻ nhớ, ngón tay cố tình chạm nhẹ lòng bàn tay bạn -> Chuyển cảnh)
* **1C** · Chặn cổ tay cô ta, áp sát dò xét: "Ai cử cô tới đây, Seraphina?"
  * (Seraphina hơi nhíu mày rồi bật cười nhẹ: "Một người rất hiểu anh... và rất muốn thấy anh sụp đổ." -> Chuyển cảnh)

→ S02.

### S02 · Phòng làm việc riêng — 01:15 (bản gốc chưa ghi thời lượng)

**Bối cảnh:** Phòng làm việc riêng tầng trên, rèm cửa kéo kín, đèn bàn chiếu sáng một góc, trên bàn có khẩu súng ngắn đặt cạnh tập hồ sơ mật. Tiếng đồng hồ quả lắc tích tắc hòa cùng tiếng mưa trên mái kính.

**Shot 1 (Medium Shot – POV):** Máy tĩnh ở vị trí ngồi sau bàn làm việc; cửa mở nhẹ, Elena bước vào khung hình trung cảnh với ly nước, ánh mắt lướt nhanh qua mặt bàn rồi dừng lại ở người chơi.

**Shot 2 (Medium Close-up / Slow Push-in):** Máy đẩy chậm nhẹ nhàng khi Elena bước tới mép bàn, đối diện trực tiếp ống kính.

**ELENA:** *(Giọng bình tĩnh, lạnh lẽo nhưng không run)* Seraphina vừa rời khỏi khu vực phía nam. Cô ta mang theo thứ mà ai cũng muốn có... nhưng lại quên rằng trong thế giới này, mọi món quà đều có giá của nó. Anh định tin cô ta, hay tin người đã cùng anh dọn sạch đống tro tàn năm xưa?

**Shot 3 (Close-up – Elena):** Cận mặt giữ khung hình ổn định vài giây chờ lựa chọn, rồi cắt sang biểu cảm gật đầu hoặc mỉm cười ẩn ý tùy theo câu trả lời.

**[LỰA CHỌN 2 – 6 GIÂY]**

* **2A** · Đặt niềm tin vào Elena: "Em là người duy nhất ở lại sau mọi cuộc thanh trừng. Anh tin em."
  * (Elena khẽ gật đầu, ánh mắt dịu đi một thoáng trước khi siết chặt ly nước -> Chuyển cảnh)
* **2B** · Giữ kín kế hoạch riêng: "Có những chuyện anh phải tự giải quyết, em đừng can thiệp sâu."
  * (Elena im lặng nhìn bạn vài giây, đặt ly nước xuống bàn rồi lặng lẽ quay đi -> Chuyển cảnh)
* **2C** · Thử phản ứng của Elena: "Nếu anh nói anh đang cân nhắc lời đề nghị của cô ta thì sao?"
  * (Elena nhếch môi cười lạnh: "Vậy đêm nay chúng ta sẽ biết ai mới là người nắm giữ quân bài cuối cùng." -> Chuyển cảnh)

→ S03.

### S03 · Bến cảng đêm — 22:40 (bản gốc chưa ghi thời lượng)

**Bối cảnh:** Bến cảng vắng người về đêm, container xếp chồng cao, đèn pha chiếu sáng từng vệt trắng xanh trên mặt nước đen sẫm. Tiếng sóng vỗ, gió biển, tiếng bước chân dồn dập và tiếng lên đạn vang lên trong đêm.

**Shot 1 (Wide / Tracking):** Máy bám theo bước chân Kael tiến ra khu container, đèn pha quét ngang qua màn đêm và làn sương mỏng.

**Shot 2 (Pan – Medium Wide):** Máy lia ngang từ bục container nơi Seraphina đứng cùng nhóm tay súng lạ mặt sang phía đối diện nơi Elena xuất hiện cùng lực lượng tinh nhuệ của gia tộc.

**SERAPHINA:** *(Cười lớn, giọng vang vọng qua tiếng gió)* Thấy chưa, Kael? Ván cờ này không có chỗ cho sự do dự đâu! Chọn một bên đi trước khi quá muộn!

**Shot 3 (Medium Close-up / Dynamic Push):** Máy đẩy nhanh hơn một nhịp về phía Seraphina khi ánh đèn pha rọi thẳng vào khung hình, đẩy cao trào trước thời gian đếm ngược.

**Shot 4 (Cut on Action):** Cắt ngay khoảnh khắc hành động theo lựa chọn của người chơi để nối mượt sang từng kết cục.

**[LỰA CHỌN 3 – 6 GIÂY]**

* **3A** · Giơ tay ra hiệu cho Elena siết vòng vây, hạ gục kẻ phản bội -> ENDING 1
* **3B** · Rút súng lao thẳng về phía Seraphina để đoạt lại dữ liệu -> ENDING 2
* **3C** · Bước lên phía trước, chấp nhận thỏa thuận đảo chiều thế trận -> ENDING 3

### CÁC KẾT CỤC

#### END_NGAI_VANG_BAT_BAI · ENDING 1 – Ngai Vàng Bất Bại *(loại: Good / Power Ending)*

*Điều kiện:* LỰA CHỌN 3 → 3A.

**Bối cảnh & Tạo hình:** Sảnh chính dinh thự lúc bình minh lên, ánh nắng xuyên qua khung cửa kính lớn, bàn dài bày sẵn bữa sáng yên tĩnh. Kael mặc sơ mi đen mở khuy cổ; Elena mặc đầm lụa đen thanh lịch ngồi đối diện, nâng ly cà phê nhìn thẳng vào ống kính.

**Shot 1 (Wide / Slow Push-in):** Ánh nắng mai tràn ngập sảnh dinh thự, máy tiến chậm lại bàn ăn sáng yên bình.

**Shot 2 (Medium Close-up – Elena):** Elena đặt ly cà phê xuống bàn, mỉm cười nhẹ đầy kiêu hãnh.

**ELENA:** *(Giọng trầm ấm)* Trong bóng tối, người sống sót không phải kẻ mạnh nhất... mà là người biết ai xứng đáng đứng sau lưng mình. Chào buổi sáng, thưa ngài Thủ lĩnh.

#### END_VIEN_DAN_CUOI_CUNG · ENDING 2 – Viên Đạn Cuối Cùng *(loại: Tragic Ending)*

*Điều kiện:* LỰA CHỌN 3 → 3B.

**Bối cảnh & Tạo hình:** Bến cảng chìm trong làn sương lạnh và ánh đèn nhấp nháy đỏ xanh từ xa. Kael dựa lưng vào thùng container, áo khoác dính vết sẫm màu; ở phía xa, Elena đứng lặng lẽ nhìn lại.

**Shot 1 (Low Angle / Tilted):** Khung hình nghiêng nhẹ sát mặt đất khi Kael khuỵu xuống bên thùng container, hơi thở nặng nhọc.

**Shot 2 (Long Shot – Elena):** Góc nhìn mờ dần hướng về bóng dáng Elena đứng bất động giữa làn sương trước khi màn hình tối hẳn.

**SERAPHINA (VOICEOVER):** Anh luôn muốn nắm tất cả trong tay... nhưng quên mất rằng có những thứ càng siết chặt càng dễ vỡ.

#### END_BONG_TOI_NUOT_CHUNG · ENDING 3 – Bóng Tối Nuốt Chửng *(loại: Twist / Dark Ending)*

*Điều kiện:* LỰA CHỌN 3 → 3C.

**Bối cảnh & Tạo hình:** Phòng họp kín trong tòa nhà chọc trời về đêm, ánh đèn neon xanh tím hắt lên bản đồ quyền lực; trên bàn là biểu tượng gia tộc đặt cạnh bản hợp đồng mới. Seraphina khoác áo choàng đen sang trọng ngồi ở ghế chủ tọa; Kael đứng cạnh cửa kính nhìn ra thành phố.

**Shot 1 (Pan – Medium Wide):** Máy lia từ khung cửa kính thành phố về phía chiếc bàn họp lớn nơi Seraphina đang ngồi.

**Shot 2 (Close-up – Seraphina):** Seraphina đan hai tay vào nhau trên bàn, nhìn thẳng vào ống kính với nụ cười lạnh lùng.

**SERAPHINA:** Không ai thực sự làm chủ bóng tối cả, Kael. Chúng ta chỉ đang thay phiên nhau giữ lấy nó thôi.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Hai lựa chọn đầu hội tụ và không đổi gì:** 1A/1B/1C → `S02`, 2A/2B/2C → `S03`; cảnh sau dùng một bản shot/thoại duy nhất, không có cờ, nên các lựa chọn này chỉ đổi câu phản ứng ngay sau lựa chọn (cosmetic). Ví dụ: 1B nhận thẻ nhớ nhưng `S02`/`S03` không nhắc lại; lời Elena ở `S02` giống nhau dù chọn 1A, 1B hay 1C.
* **Lựa chọn 3 dẫn thẳng tới kết cục:** 3A → ENDING 1, 3B → ENDING 2, 3C → ENDING 3 đúng như bản gốc, nên sơ đồ không có nút "Kiểm tra" xám. Không kết cục nào phụ thuộc vào lựa chọn 1 và 2.
* **ID kết cục:** bản gốc chỉ ghi "ENDING n: TÊN", không có ID `END_*`; ID `END_NGAI_VANG_BAT_BAI` / `END_VIEN_DAN_CUOI_CUNG` / `END_BONG_TOI_NUOT_CHUNG` đặt theo tên. Tên hiển thị phục hồi chữ thường có dấu từ chữ in hoa của bản gốc. Loại kết lấy từ ngoặc đơn của bản gốc.
* **Chi tiết xuất hiện không có chuẩn bị:** ở `S03` Seraphina cùng "nhóm tay súng lạ mặt" và Elena cùng "lực lượng tinh nhuệ" xuất hiện mà không có cảnh dẫn; khẩu súng ngắn ở `S02` được đặt trên bàn nhưng không được dùng/nhắc lại (3B "rút súng" không nối với nó); Elena đã được Kael tin/giấu/thử ở `S02` nhưng `S03` không phản ánh; ở `S03` "thời gian đếm ngược" nhắc trong Shot 3 không có trong cảnh.
* **Mốc giờ:** 23:30 (S01) → 01:15 (S02) → 22:40 (S03): mốc `S03` sớm hơn `S02`; bản gốc không nói có phải ngày hôm sau. `S02` Elena nói "Seraphina vừa rời khỏi khu vực phía nam" đúng cả khi 1A (từ chối) lẫn 1B (nhận thẻ nhớ).
* **Câu thoại chỉ đúng trên một tuyến:** `S01` Seraphina nói "người đàn bà ngồi trên ngai vàng bên cạnh anh" (ám chỉ Elena) và "gia tộc bên vợ anh" — Elena được giới thiệu là "Phu nhân gia tộc"; bản gốc không nói rõ Elena là vợ Kael. ENDING 2 có lời Seraphina (VOICEOVER) dù cảnh chỉ có Kael và Elena; ENDING 2 không hiện rõ cảnh trúng đạn (chỉ "áo khoác dính vết sẫm màu").
* **Mở đầu / Tóm tắt:** bản gốc không có tóm tắt hay twist riêng; mục này chỉ chép thể loại, góc quay và cấu trúc từ đầu bản gốc.
* **Ánh sáng & màu sắc:** bản gốc không tách mục riêng, nằm trong dòng "Bối cảnh"; giữ nguyên, không thêm.
* **Thời lượng:** bản gốc không ghi thời lượng cảnh hay số giây từng shot; chỉ có thời gian chọn (5/6/6 giây) và "im lặng trong 1.5 giây" ở `S01` Shot 4. Giữ nguyên như bản gốc.
* **Cấu trúc theo bản gốc:** S01 có 4 shot, S02 có 3 shot, S03 có 4 shot ("3–4 shot"); mỗi cảnh có 3 lựa chọn (A–C).

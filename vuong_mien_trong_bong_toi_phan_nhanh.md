# KỊCH BẢN PHÂN NHÁNH — VƯƠNG MIỆN TRONG BÓNG TỐI (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `vuong_mien_trong_bong_toi.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Thành phố cảng châu Âu (đề xuất; bản gốc chưa ghi) · tiền EUR · tên nhân vật phương Tây (Kael, Elena, Seraphina) |
| Thể loại · cơ chế | Tâm lý, Hành động, Ngầm chiến, Tương tác lựa chọn · POV góc nhìn thứ nhất của Kael; Kael phải chọn tin người vợ hay tin kẻ mang bằng chứng; cái giá của lựa chọn là có biết thẻ nhớ là đồ giả và Elena có kịp vào vị trí hay không — và chính lựa chọn đó là bài thử Elena đặt ra cho anh |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Hầm rượu ngầm (S01, S02_A, S02_C) · B: Phòng làm việc riêng (S02_B, S03, S04_A, S04_B, S04_C) · C: Bến cảng đêm (S05, S06_A–S06_C, END_VIEN_DAN_CUOI_CUNG) · Ngoại lệ của kết theo bản gốc: sảnh dinh thự (END_NGAI_VANG_BAT_BAI), phòng họp tòa nhà chọc trời (END_BONG_TOI_NUOT_CHUNG) |
| Nhân vật | `kael` Kael (POV, 34t, thủ lĩnh gia tộc Vespera; tóc vuốt ngược, sẹo mảnh ở đuôi lông mày trái, sơ mi đen, áo khoác da/vest đen, nhẫn bạc đen) · `elena` Elena (31t, vợ Kael, phu nhân gia tộc / cố vấn ngầm; tóc đen dài búi thấp, đầm đen tuyền hoặc đỏ đô, găng tay da mảnh có khuy bạc hình vương miện) · `seraphina` Seraphina (25t, người liên lạc; tóc bob nâu khói/bạch kim, đầm lụa xẻ tà xanh rêu hoặc trench coat dài tối màu, mặt dây chuyền bạc hình vương miện) |
| Cờ | `da_kiem_the_nho=true` · **ĐÃ KIỂM THẺ NHỚ**: Kael đã mở thẻ nhớ của Seraphina, biết bằng chứng là đồ giả của nhà Draven và biết sáu vị trí tay súng ở Bến số 7 — đặt ở 1B, đọc ở 3A (khóa) và ở biến thể `S04_A`, `S05`, `S06_B`, `S06_C` — gợi ý khóa: "Anh chưa từng mở thẻ nhớ của Seraphina" / "You never checked Seraphina's memory card" <br> `elena_nam_ke_hoach=true` · **ELENA NẮM KẾ HOẠCH**: Kael tin Elena, đưa cô sơ đồ Bến số 7; người của Elena vào vị trí chờ hiệu tay của anh và Kael đeo tai nghe nối với cô — đặt ở 2A, đọc ở 3A (khóa) và ở biến thể `S05`, `S06_B`, `S06_C`, hai kết Bad — gợi ý khóa: "Elena chưa nắm kế hoạch của anh" / "Elena isn't in on your plan" |
| Cờ là gì? | ĐÃ KIỂM THẺ NHỚ = Kael biết "bằng chứng phản bội" là giả và biết sáu tay súng nhà Draven đứng ở đâu. ELENA NẮM KẾ HOẠCH = Elena biết giờ, nơi và chờ hiệu tay của Kael, có tai nghe nối thẳng với anh. Siết vòng vây không đổ máu cần cả hai: biết kẻ địch đứng đâu và có người đứng sau lưng để ra tay |
| Kết cục | `END_NGAI_VANG_BAT_BAI` (True, cần cả hai cờ, chọn 3A — giữ ngai, mất tuyến cảng) · `END_VIEN_DAN_CUOI_CUNG` (Bad, chọn 3B — mất mạng, Seraphina bị nhà Draven bắt làm con tin) · `END_BONG_TOI_NUOT_CHUNG` (Bad, chọn 3C — mất ghế và mất vợ) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Hầm rượu ngầm 23:30, Seraphina đưa thẻ nhớ và bản chuyển giao tuyến cảng"] --> C1{"LỰA CHỌN 1: nhận thẻ nhớ không?"}
    C1 -->|"1A · Giữ cảnh giác, từ chối"| S02_A["S02_A · A: Seraphina cất thẻ nhớ vào dây chuyền, để lại một câu thử"]
    C1 -->|"1B · Cầm thẻ nhớ để kiểm tra (đặt cờ ĐÃ KIỂM THẺ NHỚ)"| S02_B["S02_B · B: Phòng làm việc 00:40, thẻ nhớ là đồ giả của nhà Draven"]
    C1 -->|"1C · Chặn cổ tay, hỏi ai cử cô tới"| S02_C["S02_C · A: Thẻ nhớ rơi vào ly vang, dây chuyền vương miện lộ ra"]
    S02_A --> S03["S03 · B: Phòng làm việc 01:15, Elena bước vào, khuy găng hình vương miện"]
    S02_B --> S03
    S02_C --> S03
    S03 --> C2{"LỰA CHỌN 2: tin Elena không?"}
    C2 -->|"2A · Đặt niềm tin vào Elena (đặt cờ ELENA NẮM KẾ HOẠCH)"| S04_A["S04_A · B: Elena đánh dấu sơ đồ Bến số 7, trao tai nghe"]
    C2 -->|"2B · Giữ kín kế hoạch riêng"| S04_B["S04_B · B: Elena lặng lẽ đi, giành quyền chỉ huy đội tinh nhuệ"]
    C2 -->|"2C · Thử phản ứng của Elena"| S04_C["S04_C · B: Elena biết giờ hẹn, úp khung ảnh cưới"]
    S04_A --> S05["S05 · C: Bến số 7 lúc 22:40 tối hôm sau, sáu chấm laser trên ngực Kael"]
    S04_B --> S05
    S04_C --> S05
    S05 --> C3{"LỰA CHỌN 3: chọn một bên?"}
    C3 -->|"3A · Ra hiệu Elena siết vòng vây (cần cờ ĐÃ KIỂM THẺ NHỚ: đi 1B; và cờ ELENA NẮM KẾ HOẠCH: đi 2A)"| S06_A["S06_A · C: Vòng vây khép, dây chuyền về tay Elena, Kael ký mất tuyến cảng"]
    C3 -->|"3B · Rút súng lao về phía Seraphina"| S06_B["S06_B · C: Phát súng từ nóc container, Seraphina bị lôi đi làm con tin"]
    C3 -->|"3C · Bước lên, chấp nhận thỏa thuận"| S06_C["S06_C · C: Kael ký, Seraphina mang chữ ký sang phía Elena"]
    S06_A -->|"Bình minh ở dinh thự, tuyến cảng đã sang tên"| END_NGAI_VANG_BAT_BAI(["ENDING 1 · Ngai Vàng Bất Bại"])
    S06_B -->|"Màn hình tối dần bên container"| END_VIEN_DAN_CUOI_CUNG(["ENDING 2 · Viên Đạn Cuối Cùng"])
    S06_C -->|"Chiếc ghế chủ tọa đổi chủ"| END_BONG_TOI_NUOT_CHUNG(["ENDING 3 · Bóng Tối Nuốt Chửng"])
```

### Mở đầu / Tóm tắt

**Thể loại:** Tâm lý, Hành động, Ngầm chiến, Tương tác lựa chọn

**Góc quay chủ đạo:** POV (Góc nhìn thứ nhất của nhân vật Kael – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Cấu trúc:** 3 lựa chọn trên mỗi đường chơi (LỰA CHỌN 1–3), 15 hậu kỳ (12 cảnh + 3 kết), 3 kết cục; mỗi đường đi qua 7 cảnh. Mỗi phương án của LỰA CHỌN 1 và 2 dẫn tới một cảnh riêng; mỗi phương án của LỰA CHỌN 3 đều mất một thứ cụ thể.

Đêm 23:30, trong hầm rượu của gia tộc Vespera, Seraphina mang tới một tập bản chuyển giao tuyến cảng và một chiếc thẻ nhớ chứa "bằng chứng phản bội" của gia tộc bên vợ Kael. Cô hẹn chữ ký vào 22:40 tối hôm sau ở Bến số 7. Giữa hai đêm, Kael phải quyết định có mở thẻ nhớ ra xem không, và có đặt cược vào người vợ — Elena, cố vấn ngầm của gia tộc — hay không.

**Twist cốt lõi:** Seraphina là người của Elena, cài vào nhà Draven — gia tộc đối thủ lớn nhất. Nhà Draven làm thẻ nhớ giả và thuê Seraphina mang tới dụ Kael ký; Seraphina giấu thêm vào thẻ sơ đồ sáu tay súng thuê của nhà Draven (băng tay xám) — món quà thật dành cho Kael, chỉ lộ ra nếu anh chịu mở thẻ. Elena dùng chính lời đề nghị ấy làm bài thử chồng mình: anh có bán vợ không, và anh có nhìn kỹ món quà không. Người chơi tưởng Seraphina là kẻ phản bội và Elena là người vợ bị động (thậm chí nghi Elena bắt tay Seraphina chống Kael ở `S04_C`); ở kết True, cả hai niềm tin đều bị đảo ngược. Bản chuyển giao ở trang cuối chuyển luôn ghế chủ tọa cho người cầm văn bản: ai ký là tự trao ngai — mà người cầm văn bản là người của Elena. Mọi kết đều để lại vết của twist: hai vương miện bạc nằm cạnh nhau (True, Bad 3), hoặc khuy găng vương miện của Elena sát tấm ảnh mặt dây chuyền mà nhà Draven gửi tới (Bad 2).

### Tuyến nhân vật

Góc quay chủ đạo: POV (Góc nhìn thứ nhất của nhân vật Kael – diễn viên đối diện nhìn thẳng vào ống kính/người chơi). Kael chỉ xuất hiện bằng tay/giọng ngoài khung trong các cảnh POV; thoại của Kael ghi `**KAEL:**`.

**Tạo hình nhân vật & bối cảnh**

**Kael** (POV – 34t – Thủ lĩnh gia tộc Vespera): Tóc vuốt ngược gọn gàng, vết sẹo mảnh mờ ở đuôi lông mày trái. Mặc áo sơ mi đen mở 2 nút trên, áo khoác da/vest đen tối giản, đeo nhẫn bạc đen trên ngón trỏ.

**Elena** (31t – Phu nhân gia tộc / Cố vấn ngầm): Tóc đen dài búi thấp gọn gàng, trang điểm tông trầm/rượu vang, ánh mắt sắc sảo điềm tĩnh. Mặc đầm dạ hội/đầm ôm màu đen tuyền hoặc đỏ đô, găng tay da mảnh. Là vợ Kael (khung ảnh cưới trên bàn làm việc ở `S03`). Khuy găng tay bằng bạc hình vương miện — cùng mẫu với mặt dây chuyền của Seraphina (manh mối).

**Seraphina** (25t – Người liên lạc): Tóc bob màu nâu khói/bạch kim uốn nhẹ, vẻ ngoài quyến rũ mềm mỏng nhưng ánh mắt luôn dò xét. Mặc đầm lụa xẻ tà màu xanh rêu hoặc khoác trench coat dài tối màu. Đeo mặt dây chuyền bạc hình vương miện, nơi cô giữ dữ liệu gốc.

**Nhà Draven (không lên hình bằng mặt):** gia tộc đối thủ thuê Seraphina; tay súng thuê đeo băng tay xám, không có tên, không thoại.

### S01 · Hầm rượu ngầm — 23:30 (≈35s)

**Bối cảnh:** Hầm rượu dưới lòng đất, tường gạch đá tối màu, dãy kệ rượu vang cổ điển, ánh đèn vàng hắt xuống từ trần thấp. Tiếng nhạc jazz trầm và tiếng bước chân vang nhẹ. Trên bàn rượu đặt sẵn tập bản chuyển giao tuyến cảng, trang đầu in dòng "Ký nhận tại Bến số 7 – 22:40 tối mai".

**Shot 1 (6s · Wide / Slow Push-in):** Máy ngang tầm mắt đẩy chậm từ lối vào hầm rượu qua kệ vang tối màu, dừng lại trước bàn rượu.

**Shot 2 (7s · Medium Shot – POV):** Seraphina bước từ vùng sáng mờ vào khung hình trung cảnh, đặt ly vang đỏ xuống bàn, khẽ nghiêng người và nhìn thẳng vào ống kính với nụ cười nửa miệng. Bàn tay cô đặt lên tập bản chuyển giao; mặt dây chuyền bạc hình vương miện lấp lánh trên cổ.

**SERAPHINA:** *(Giọng êm ái, thấp hẳn)* Đêm nay các gia tộc đối thủ đều đang chờ tin từ anh, Kael.

**Shot 3 (8s · Medium Close-up – Seraphina):** Nối liền chuyển động nghiêng người; Seraphina gõ ngón tay lên tập bản chuyển giao.

**SERAPHINA:** Chỉ cần anh ký vào bản chuyển giao tuyến cảng này... người đàn bà ngồi trên ngai vàng bên cạnh anh chưa chắc đã giữ được vị trí đó đến sáng mai đâu.

**Shot 4 (7s · Medium Close-up / Slow Push-in):** Máy đẩy chậm tới gần khi Seraphina tiến thêm nửa bước, khẽ chạm nhẹ cổ tay áo Kael và kẹp một chiếc thẻ nhớ giữa hai ngón tay đưa ra trước khung hình.

**SERAPHINA:** Bằng chứng phản bội của gia tộc bên vợ anh... em đã chuẩn bị sẵn.

**Shot 5 (7s · Close-up – Seraphina):** Cận mặt giữ biểu cảm dò xét và im lặng trong 1.5 giây trước khi hiện lựa chọn, sau đó nối thẳng sang phản ứng tương ứng.

**SERAPHINA:** Nhưng đổi lại, em muốn một chỗ đứng thật sự.

**[LỰA CHỌN 1 – 5 GIÂY]**

* **1A** · Giữ thái độ cảnh giác, từ chối: "Tôi không bao giờ làm ăn bằng cách bán đứng người nhà trước mặt kẻ thứ ba." → `S02_A`
  * (Seraphina khựng lại, cười nhạt: "Vậy hãy xem anh giữ được lòng trung thành đến bao giờ." -> Chuyển cảnh)
* **1B** · Cầm lấy thẻ nhớ để kiểm tra: "Đưa đây. Tôi muốn xem cô nói thật hay đang dựng chuyện." → `S02_B` (đặt cờ ĐÃ KIỂM THẺ NHỚ)
  * (Seraphina mỉm cười trao thẻ nhớ, ngón tay cố tình chạm nhẹ lòng bàn tay bạn -> Chuyển cảnh)
* **1C** · Chặn cổ tay cô ta, áp sát dò xét: "Ai cử cô tới đây, Seraphina?" → `S02_C`
  * (Seraphina hơi nhíu mày rồi bật cười nhẹ: "Một người rất hiểu anh... và rất muốn thấy anh sụp đổ." -> Chuyển cảnh)

### S02_A · Hầm rượu ngầm — 23:35, Seraphina thu lại thẻ nhớ (≈35s)

**Bối cảnh:** Cùng bàn rượu trong hầm; ly vang đỏ còn nửa, tập bản chuyển giao nằm cạnh. Tiếng jazz nhỏ dần.

**Shot 1 (6s · Medium Shot – POV):** Seraphina lùi nửa bước, kéo lại cổ tay áo, thu chiếc thẻ nhớ đang kẹp giữa hai ngón tay về lòng bàn tay.

**Shot 2 (7s · Insert):** Cô mở mặt dây chuyền bạc hình vương miện, cài thẻ nhớ vào trong, bấm khép lại.

**SERAPHINA:** Em giữ nó giúp anh. Đến lúc anh muốn xem thì có lẽ đã quá muộn.

**Shot 3 (7s · Medium Close-up):** Cô cuộn tập bản chuyển giao kẹp dưới cánh tay, gõ ngón tay lên dòng "Bến số 7 – 22:40 tối mai", nhìn thẳng vào ống kính.

**SERAPHINA:** Tối mai. Mang theo chữ ký của anh... hoặc mang theo người của anh.

**Shot 4 (7s · Wide – POV):** Seraphina đi ngược qua dãy kệ vang, dừng ở mép vùng sáng, quay nửa người lại.

**SERAPHINA:** Câu trả lời vừa rồi... sẽ có người rất muốn được nghe.

**Shot 5 (8s · POV):** Cô tan vào vùng tối. Máy giữ trên bàn rượu trống, tay Kael đặt lên mặt bàn nơi tập bản chuyển giao vừa nằm; tiếng jazz tắt. Cắt.

→ `S03`.

### S02_C · Hầm rượu ngầm — 23:35, cổ tay bị khóa (≈35s)

**Bối cảnh:** Cùng bàn rượu trong hầm; tay Kael vẫn khóa cổ tay Seraphina trên mặt bàn, sát ly vang đỏ còn nửa. Tiếng jazz vẫn chơi, đèn vàng rọi thẳng xuống hai bàn tay.

**Shot 1 (7s · POV):** Tay Kael ghì cổ tay Seraphina xuống mặt bàn; chiếc thẻ nhớ vẫn kẹp giữa hai ngón tay cô, lơ lửng ngay trên miệng ly vang.

**SERAPHINA:** Siết nữa đi, Kael. Thứ gì anh siết chặt, anh chỉ giữ lại được mảnh vỡ.

**Shot 2 (6s · Insert):** Hai ngón tay cô hé ra; thẻ nhớ rơi vào ly vang đỏ, chìm xuống đáy.

**Shot 3 (7s · Close-up – dây chuyền):** Cô giật tay ra; mặt dây chuyền bạc hình vương miện văng lên, xoay một vòng dưới đèn vàng ngay trước ống kính — năm răng vương miện khắc rõ từng nét.

**SERAPHINA:** Bản gốc nằm ở đây. Muốn xem thì 22:40 tối mai, tự tới Bến số 7 mà lấy.

**Shot 4 (7s · Medium Close-up):** Seraphina xoa vết đỏ trên cổ tay, cuộn tập bản chuyển giao kẹp dưới cánh tay, nhìn thẳng ống kính.

**SERAPHINA:** Lần sau muốn biết ai đứng sau em... anh nhìn kỹ người đứng sau anh.

**Shot 5 (7s · Insert – POV):** Seraphina đi khuất; tay Kael vớt chiếc thẻ nhớ khỏi ly vang — ướt sũng, rượu đỏ rỉ ra từ khe cắm; anh đặt nó xuống mặt bàn như một vật đã chết. Cắt.

→ `S03`.

### S02_B · Phòng làm việc riêng — 00:40, mở thẻ nhớ (≈35s)

**Bối cảnh:** Phòng làm việc riêng tầng trên, rèm kéo kín, đèn bàn chiếu một góc; khẩu súng ngắn đặt cạnh tập hồ sơ mật, máy tính xách tay mở. Đồng hồ quả lắc tích tắc, mưa trên mái kính. Seraphina đã rời hầm rượu, mang theo tập bản chuyển giao.

**Shot 1 (7s · POV):** Tay Kael cắm thẻ nhớ vào máy tính; màn hình hiện thư mục "GIA TỘC BÊN VỢ – SAO KÊ".

**Shot 2 (7s · Insert màn hình):** Những bản sao kê chuyển khoản đóng dấu gia tộc bên vợ; con trỏ mở thuộc tính tệp: "Tạo: 2 ngày trước, 21:04 · Máy: DRAVEN-03 · Bản sao 2/2".

**Shot 3 (7s · Insert màn hình):** Một thư mục ẩn tên "BEN7": sơ đồ Bến số 7, sáu chấm đỏ quanh bục container, ghi chú "băng tay xám".

**KAEL:** Bằng chứng mới làm hai ngày trước, trên máy nhà Draven.

**Shot 4 (7s · POV):** Kael phóng to sơ đồ, ngón tay dừng trên sáu chấm đỏ.

**KAEL:** Kẻ làm giả cẩu thả thật. Để lại cả chỗ người của mình sẽ đứng.

**Shot 5 (7s · POV):** Kael rút thẻ, cất vào túi áo trong, gập máy tính; đồng hồ quả lắc chỉ 00:40.

**KAEL:** Bản sao thứ hai. Bản gốc vẫn nằm trong tay cô ta.

→ `S03`.

### S03 · Phòng làm việc riêng — 01:15, Elena bước vào (≈35s)

**Bối cảnh:** Phòng làm việc riêng tầng trên, rèm cửa kéo kín, đèn bàn chiếu sáng một góc, trên bàn có khẩu súng ngắn đặt cạnh tập hồ sơ mật. Tiếng đồng hồ quả lắc tích tắc hòa cùng tiếng mưa trên mái kính. Góc bàn có khung ảnh cưới của Kael và Elena.

**Shot 1 (7s · Medium Shot – POV):** Máy tĩnh ở vị trí ngồi sau bàn làm việc; cửa mở nhẹ, Elena bước vào khung hình trung cảnh với ly nước, ánh mắt lướt nhanh qua mặt bàn rồi dừng lại ở người chơi.

**Shot 2 (6s · Insert – găng tay Elena):** Bàn tay đeo găng da xoay nhẹ ly nước; khuy bạc ở cổ găng hình vương miện năm răng bắt ánh đèn bàn một nhịp.

**Shot 3 (7s · Medium Close-up / Slow Push-in):** Máy đẩy chậm nhẹ nhàng khi Elena bước tới mép bàn, đối diện trực tiếp ống kính.

**ELENA:** *(Giọng bình tĩnh, lạnh lẽo nhưng không run)* Seraphina vừa rời khỏi khu vực phía nam. Cô ta mang theo thứ mà ai cũng muốn có...

**Shot 4 (7s · Medium Close-up – Elena):** Nối liền cú đẩy máy; Elena dừng ở mép bàn, đặt ly nước xuống cạnh khẩu súng.

**ELENA:** nhưng lại quên rằng trong thế giới này, mọi món quà đều có giá của nó.

**Shot 5 (8s · Close-up – Elena):** Cận mặt giữ khung hình ổn định vài giây chờ lựa chọn, rồi cắt sang biểu cảm gật đầu hoặc mỉm cười ẩn ý tùy theo câu trả lời.

**ELENA:** Anh định tin cô ta, hay tin người đã cùng anh dọn sạch đống tro tàn năm xưa?

**[LỰA CHỌN 2 – 6 GIÂY]**

* **2A** · Đặt niềm tin vào Elena: "Em là người duy nhất ở lại sau mọi cuộc thanh trừng. Anh tin em." → `S04_A` (đặt cờ ELENA NẮM KẾ HOẠCH)
  * (Elena khẽ gật đầu, ánh mắt dịu đi một thoáng trước khi siết chặt ly nước -> Chuyển cảnh)
* **2B** · Giữ kín kế hoạch riêng: "Có những chuyện anh phải tự giải quyết, em đừng can thiệp sâu." → `S04_B`
  * (Elena im lặng nhìn bạn vài giây, đặt ly nước xuống bàn rồi lặng lẽ quay đi -> Chuyển cảnh)
* **2C** · Thử phản ứng của Elena: "Nếu anh nói anh đang cân nhắc lời đề nghị của cô ta thì sao?" → `S04_C`
  * (Elena nhếch môi cười lạnh: "Vậy đêm nay chúng ta sẽ biết ai mới là người nắm giữ quân bài cuối cùng." -> Chuyển cảnh)

### S04_A · Phòng làm việc riêng — 01:20, Elena nắm kế hoạch (≈35s)

**Bối cảnh:** Cùng phòng làm việc; tập hồ sơ mật mở ra trên bàn, bên trong là sơ đồ Bến số 7. Đèn bàn rọi thẳng vào tờ sơ đồ.

**Shot 1 (7s · POV):** Tay Kael trải sơ đồ Bến số 7 ra giữa bàn, gõ lên bục container.

**KAEL:** 22:40 tối nay — hơn hai mươi mốt tiếng nữa. Cô ta đòi chữ ký ở đây.

**Shot 2 (7s · Insert):** Ngón tay đeo găng da của Elena vạch một đường sau dãy container phía đông.

**ELENA:** Người của em sẽ nằm sau dãy này. Không ai bước ra khi chưa thấy tay anh giơ lên.

**Shot 3 (7s · Medium Close-up – Elena):** Elena lấy một chiếc tai nghe nhỏ từ hộp trang sức trên bàn, đặt vào lòng bàn tay Kael, nhìn thẳng ống kính.

**ELENA:** Tai nghe này nối thẳng với em. Anh nói, em nghe. Anh im lặng, em cũng nghe.

**Shot 4 (7s · POV):** Kael gài tai nghe vào túi áo ngực, cầm khẩu súng ngắn trên bàn giắt vào áo khoác. Nếu đã mở thẻ ở 1B, tay anh gõ lên sáu chấm đỏ trên màn hình máy tính còn mở; Elena chỉ liếc qua, không hỏi anh lấy sơ đồ từ đâu.

**KAEL:** *(chỉ khi đi 1B)* Họ có sáu người. Tới bến, anh đọc vị trí cho em.

**Shot 5 (7s · Close-up – Elena):** Elena khẽ mỉm cười, tay đặt lên công tắc đèn bàn.

**ELENA:** Vừa rồi anh đã chọn em. Ở bến cảng, đừng để em phải đoán.

**Shot 6 (4s · Insert):** Đèn bàn tắt; khuôn mặt cô chìm vào bóng tối. Cắt.

→ `S05`.

### S04_B · Phòng làm việc riêng — 01:20, Elena giành quyền chỉ huy (≈35s)

**Bối cảnh:** Cùng phòng làm việc; ly nước Elena để lại trên bàn, cánh cửa khép hờ ra hành lang tối.

**Shot 1 (7s · POV):** Tiếng gót giày Elena xa dần ngoài hành lang; Kael cầm khẩu súng ngắn trên bàn, kiểm tra băng đạn.

**Shot 2 (7s · Medium Shot – qua khe cửa):** Ngoài hành lang, Elena đứng quay lưng, áp điện thoại lên tai, giọng thấp.

**ELENA:** Đội tinh nhuệ không nhận lệnh của ngài ấy nữa. Từ giờ tới 22:40 tối nay, chỉ nhận lệnh của tôi.

**Shot 3 (7s · Close-up – Elena):** Elena quay lại, bắt gặp ánh nhìn qua khe cửa, không giấu.

**ELENA:** Anh giữ kế hoạch của anh. Em giữ người của em.

**Shot 4 (7s · POV):** Kael giắt khẩu súng vào áo khoác; trên màn hình điện thoại của anh, tin nhắn từ đội trưởng đội tinh nhuệ: "Đã nhận lệnh phu nhân."

**Shot 5 (7s · Insert):** Ly nước còn đọng trên bàn cạnh khung ảnh cưới; đồng hồ quả lắc chỉ 01:20. Cắt.

→ `S05`.

### S04_C · Phòng làm việc riêng — 01:20, phép thử ngược của Elena (≈40s)

**Bối cảnh:** Cùng phòng làm việc; Elena vẫn đứng ở mép bàn, ly nước trong tay; khung ảnh cưới dựng ở góc bàn.

**Shot 1 (7s · Medium Close-up – Elena):** Elena đặt ly nước xuống, đầu ngón tay đeo găng chạm vào khẩu súng ngắn trên bàn.

**Shot 2 (7s · Insert):** Cô đẩy khẩu súng trượt qua mặt bàn, dừng ngay trước ống kính.

**ELENA:** Nếu anh định ký, nhớ mang theo cái này.

**Shot 3 (7s · Medium Close-up – Elena):** Elena chống hai tay lên mép bàn.

**ELENA:** 22:40 tối nay, Bến số 7. Người của cô ta sẽ không để anh ra về tay trắng đâu.

**Shot 4 (6s · POV):** Tay Kael khựng lại trên báng súng.

**KAEL:** Anh chưa hề nói với em giờ hẹn.

**Shot 5 (7s · Close-up – Elena):** Elena nghiêng người sát ống kính, nụ cười lạnh không đổi.

**ELENA:** Anh cũng chưa hề hỏi em biết những gì. Em sẽ có mặt ở đó, dù anh có muốn hay không.

**Shot 6 (6s · Insert → POV):** Bàn tay đeo găng úp khung ảnh cưới xuống mặt bàn; Elena quay đi. Tay Kael cầm khẩu súng, giắt vào áo khoác. Cắt.

→ `S05`.

### S05 · Bến cảng đêm — 22:40 tối hôm sau, bị dồn (≈38s)

**Bối cảnh:** Bến cảng vắng người về đêm (Bến số 7, đúng giờ hẹn trên bản chuyển giao), container xếp chồng cao, đèn pha chiếu sáng từng vệt trắng xanh trên mặt nước đen sẫm. Tiếng sóng vỗ, gió biển, tiếng bước chân dồn dập và tiếng lên đạn vang lên trong đêm. Khẩu súng ngắn giắt trong áo khoác Kael trên mọi tuyến. Người của Elena có mặt trên mọi tuyến (2A: theo kế hoạch, chờ hiệu tay của Kael; 2B: đội tinh nhuệ chỉ nhận lệnh Elena; 2C: Elena tự tới như đã nói). Kael chỉ biết sáu tay súng đứng đâu nếu đã mở thẻ (1B).

**Shot 1 (7s · Wide / Tracking):** Máy bám theo bước chân Kael tiến ra khu container, đèn pha quét ngang qua màn đêm và làn sương mỏng. Nếu đi 2A, tai nghe Elena trao đã nằm trong tai Kael; giọng cô rè lên.

**ELENA:** *(qua tai nghe, chỉ khi đi 2A)* Em ở sau dãy phía đông. Tay anh chưa giơ, không ai bước ra.

**Shot 2 (8s · Pan – Medium Wide):** Máy lia ngang từ bục container nơi Seraphina đứng cùng nhóm tay súng lạ mặt sang phía đối diện nơi Elena xuất hiện cùng lực lượng tinh nhuệ của gia tộc. Tay súng bên Seraphina đeo băng tay xám; Seraphina giơ tập bản chuyển giao, mặt dây chuyền bạc trên cổ, và liếc sang Elena đúng một nhịp trước khi nhìn lại ống kính.

**Shot 3 (6s · POV – nhìn xuống ngực):** Sáu chấm laser đỏ lần lượt trượt lên ngực áo Kael; tiếng lên đạn dồn từ nóc container. Nếu đã mở thẻ ở 1B, mắt Kael lướt đúng sáu điểm trên sơ đồ đêm qua, khớp từng chấm; nếu không, laser đến từ bóng tối, anh không biết nòng nào ở đâu.

**Shot 4 (7s · Medium Shot – Seraphina):** Seraphina dang tay giữa luồng đèn pha.

**SERAPHINA:** *(Cười lớn, giọng vang vọng qua tiếng gió)* Thấy chưa, Kael? Ván cờ này không có chỗ cho sự do dự đâu! Chọn một bên đi trước khi quá muộn!

**Shot 5 (6s · Medium Close-up / Dynamic Push):** Máy đẩy nhanh hơn một nhịp về phía Seraphina khi ánh đèn pha rọi thẳng vào khung hình, đẩy cao trào trước khi hiện lựa chọn.

**SERAPHINA:** Sáu khẩu súng, một cây bút. Chọn thứ sẽ nói thay anh.

**Shot 6 (4s · Cut on Action):** Cắt ngay khoảnh khắc hành động theo lựa chọn của người chơi để nối mượt sang từng kết cục.

**[LỰA CHỌN 3 – 6 GIÂY]** *(ghi chú sản xuất: mỗi phương án đều mất một thứ cụ thể; không hiện trên màn hình)*

* **3A** · Giơ tay ra hiệu cho Elena siết vòng vây, hạ gục kẻ phản bội → `S06_A` *(mất: tuyến cảng — Kael phải ký sang tên Seraphina — và thế người nắm bài trước Elena; cần cờ ĐÃ KIỂM THẺ NHỚ: đi 1B; và cờ ELENA NẮM KẾ HOẠCH: đi 2A; locked: "Anh chưa mở thẻ nhớ để biết kẻ địch đứng đâu, hoặc Elena chưa nắm kế hoạch" / "You never opened the memory card to see where the gunmen stand, or Elena isn't in on the plan")*
* **3B** · Rút súng lao thẳng về phía Seraphina để đoạt lại dữ liệu → `S06_B` *(mất: mạng sống — và Seraphina, bị nhà Draven lôi đi làm con tin cùng bản gốc)*
* **3C** · Bước lên phía trước, chấp nhận thỏa thuận đảo chiều thế trận → `S06_C` *(mất: ghế chủ tọa và Elena)*

### S06_A · Bến cảng đêm — Lật bài: người của ai (≈40s)

**Bối cảnh:** Bục container dưới đèn pha; sau dãy container phía đông là người của Elena đã nằm chờ. Kael đeo tai nghe Elena trao ở `S04_A`, thẻ nhớ trong túi áo trong. Seraphina vẫn cầm tập bản chuyển giao.

**Shot 1 (6s · POV):** Tay Kael giơ cao trong luồng đèn pha.

**KAEL:** *(vào tai nghe)* Hai trên bục, bốn sau dãy container xanh. Băng tay xám.

**Shot 2 (7s · Wide):** Đèn của người Elena bật dọc nóc container, rọi đúng sáu vị trí; sáu tay súng băng tay xám buông súng, quỳ xuống; sáu chấm laser tắt khỏi ngực Kael.

**Shot 3 (7s · Medium Shot – Elena & Seraphina):** Elena bước lên bục. Seraphina không chạy: cô tháo mặt dây chuyền bạc, đặt vào lòng bàn tay đeo găng của Elena — vương miện trên dây chuyền nằm sát khuy bạc vương miện trên găng, giống hệt nhau.

**SERAPHINA:** Sơ đồ trong thẻ là quà của em, Kael. Phu nhân chỉ muốn biết anh có mở nó ra không.

**Shot 4 (7s · Close-up – Elena):** Elena nhìn thẳng vào ống kính.

**ELENA:** Cô ấy nói đúng: người ngồi trên ngai chưa chắc giữ được nó đến sáng. Đêm qua, người đặt cược chiếc ghế đó là em.

**Shot 5 (8s · Insert → Close-up – Elena):** Elena rút tập bản chuyển giao khỏi tay Seraphina, xé phăng trang cuối có dòng "kèm quyền chủ tọa", rồi đặt tập giấy còn lại cùng cây bút lên nắp container trước mặt Kael.

**ELENA:** Ghế là của anh. Tuyến cảng là giá cho chỗ đứng của cô ấy. Ký đi.

**Shot 6 (7s · POV – trả giá):** Tay Kael ký; dưới chữ ký, ô người nhận ghi "Seraphina". Elena khép tay, cất dây chuyền chứa bản gốc vào túi áo của mình chứ không trao cho Kael.

→ `END_NGAI_VANG_BAT_BAI`.

### S06_B · Bến cảng đêm — Phát súng từ nóc container (≈39s)

**Bối cảnh:** Khoảng trống giữa hai phe dưới đèn pha; người của Elena ở quá xa, chưa có hiệu lệnh nào.

**Shot 1 (6s · POV / Handheld):** Kael rút khẩu súng ngắn mang từ phòng làm việc, lao qua vệt đèn pha về phía bục container.

**Shot 2 (7s · Medium Shot – Seraphina):** Seraphina không lùi, tay chạm lên mặt dây chuyền bạc.

**SERAPHINA:** Anh lao vào vì dữ liệu, Kael. Chưa bao giờ nhìn ra em đứng về phía ai.

**Shot 3 (6s · Wide):** Trên nóc container sau lưng cô, một tay súng băng tay xám nâng nòng; bên kia bến, Elena vẫn đứng yên, tay buông thõng — anh lao lên một mình, không gọi cô. Nếu đã mở thẻ ở 1B, mắt Kael bắt đúng chấm đỏ anh từng thấy trên sơ đồ: biết nó ở đó, vẫn không giơ tay gọi ai.

**ELENA:** *(qua tai nghe, chỉ khi đi 2A)* Tay anh đâu, Kael?

**Shot 4 (6s · POV / Tilted):** Tiếng súng; khung hình giật mạnh, chao nghiêng về phía thùng container; tay Kael ôm lấy vạt áo khoác đang thấm vết sẫm.

**Shot 5 (8s · Close-up – Seraphina):** Seraphina cúi xuống sát ống kính, môi mấp máy; tiếng gió nuốt mất lời — câu nói của cô vang lại ở kết.

**Shot 6 (6s · Wide):** Đèn của người Elena bật dọc nóc container, vòng vây bắt đầu khép. Hai tay súng băng tay xám túm lấy Seraphina làm lá chắn, nòng súng dí sau lưng cô, lôi lùi vào làn sương; bên kia bến, Elena giơ tay giữ người của mình lại: bắn lúc này là bắn vào Seraphina.

→ `END_VIEN_DAN_CUOI_CUNG`.

### S06_C · Bến cảng đêm — Chữ ký trên nắp container (≈36s)

**Bối cảnh:** Bục container; tập bản chuyển giao đặt trên nắp thùng, cây bút máy bên cạnh.

**Shot 1 (6s · POV):** Kael bước ra giữa vệt đèn pha, lên bục; Seraphina chìa tập bản chuyển giao và cây bút.

**SERAPHINA:** *(chỉ khi đi 1B)* Anh biết thẻ là đồ giả mà vẫn cầm bút?

**Shot 2 (6s · Insert):** Tay Kael ký lên trang cuối; dưới chữ ký, dòng chữ nhỏ: "kèm quyền chủ tọa gia tộc Vespera". Nếu đi 2A, tai nghe vẫn mở: tiếng ngòi bút sột soạt đi thẳng vào tai Elena bên kia bến.

**Shot 3 (7s · Close-up – Seraphina):** Seraphina gập tập giấy, nhìn thẳng vào ống kính.

**SERAPHINA:** Anh nên đọc trang cuối, Kael. Tuyến cảng là của em — cùng chiếc ghế đi kèm nó.

**Shot 4 (7s · Wide):** Seraphina không trao tập giấy cho sáu tay súng băng tay xám đang chờ; cô đi thẳng qua họ, băng qua bến sang phía Elena. Đèn của người Elena bật dọc nóc container; sáu tay súng hạ nòng, lùi vào bóng tối. Kael đứng lại một mình giữa hai vệt đèn.

**Shot 5 (8s · Insert → Close-up, ống kính dài):** Đứng cạnh Elena, Seraphina bật mở mặt dây chuyền bạc rồi bấm khép, đưa lên môi; Elena quay lưng về phía Kael.

**SERAPHINA:** Phu nhân chỉ muốn biết anh có bán bà ấy không. Giờ thì cả ba ta đều biết.

→ `END_BONG_TOI_NUOT_CHUNG`.

### CÁC KẾT CỤC

#### END_NGAI_VANG_BAT_BAI · ENDING 1 – Ngai Vàng Bất Bại *(True)*

*Cách đạt:* `S05` → chọn 3A, cần cờ ĐÃ KIỂM THẺ NHỚ (đi 1B) và cờ ELENA NẮM KẾ HOẠCH (đi 2A) → `S06_A`. Loại theo bản gốc: Good / Power Ending. Twist lộ trọn: Seraphina là người của Elena, đêm qua là bài thử. Cái giá: tuyến cảng đã sang tên Seraphina, bản gốc nằm trên cổ Elena — Kael giữ ngai, nhưng từ sáng nay biết ai mới là người chia bài. *Gợi ý chơi lại:* ở LỰA CHỌN 1 chọn 1B, ở LỰA CHỌN 2 chọn 2A.

**Bối cảnh & Tạo hình:** Sảnh chính dinh thự lúc bình minh lên, ánh nắng xuyên qua khung cửa kính lớn, bàn dài bày sẵn bữa sáng yên tĩnh. Kael mặc sơ mi đen mở khuy cổ; Elena mặc đầm lụa đen thanh lịch ngồi đối diện, nâng ly cà phê nhìn thẳng vào ống kính. Cạnh giỏ bánh là bản chuyển giao tuyến cảng Kael ký đêm qua, đã mất trang cuối.

**Shot 1 (7s · Wide / Slow Push-in):** Ánh nắng mai tràn ngập sảnh dinh thự, máy tiến chậm lại bàn ăn sáng yên bình.

**Shot 2 (8s · Medium Close-up – Elena):** Elena đặt ly cà phê xuống bàn, mỉm cười nhẹ đầy kiêu hãnh.

**ELENA:** *(Giọng trầm ấm)* Trong bóng tối, người sống sót không phải kẻ mạnh nhất... mà là người biết ai xứng đáng đứng sau lưng mình.

**Shot 3 (6s · Close-up – Elena):** Cô hơi nghiêng đầu.

**ELENA:** Chào buổi sáng, thưa ngài Thủ lĩnh.

**Shot 4 (7s · Insert → Close-up):** Ngón tay đeo găng gõ lên ô người nhận "Seraphina" trên bản chuyển giao, rồi đẩy tập giấy sang phía Kael.

**ELENA:** Một tuyến cảng, đổi lấy người dám đứng giữa sáu khẩu súng vì anh. Rẻ đấy.

**Shot 5 (8s · Insert → Close-up):** Elena lấy mặt dây chuyền bạc hình vương miện chứa bản gốc ra, đeo lên cổ mình, khóa cài khép lại sát khuy găng cùng mẫu, rồi nhìn thẳng ống kính.

**ELENA:** Lần sau có ai mang quà tới, anh cứ mở ra. Biết đâu lại là quà của em.

#### END_VIEN_DAN_CUOI_CUNG · ENDING 2 – Viên Đạn Cuối Cùng *(Bad)*

*Cách đạt:* `S05` → chọn 3B (mở với mọi tổ hợp cờ) → `S06_B`. Loại theo bản gốc: Tragic Ending. Elena đứng yên vì Kael lao lên một mình, không gọi cô. Tông: tang thương — Elena tới bên anh khi đã muộn (khác kết 3 lạnh lùng: sống mà mất hết). Cái giá: mạng sống, và Seraphina — nhà Draven lôi cô đi làm con tin cùng bản gốc trong dây chuyền; vết twist ở shot cuối (khuy găng vương miện của Elena sát ảnh mặt dây chuyền vương miện). *Gợi ý chơi lại:* đừng lao lên một mình; mở thẻ nhớ ở 1B để biết tay súng đứng đâu.

**Bối cảnh & Tạo hình:** Bến cảng chìm trong làn sương lạnh và ánh đèn nhấp nháy đỏ xanh từ xa. Kael dựa lưng vào thùng container, áo khoác dính vết sẫm màu; ở phía xa, Elena đứng lặng lẽ nhìn lại. Sau tiếng súng, người của Elena khép kín bến; tay súng nhà Draven tháo chạy, lôi Seraphina theo làm con tin.

**Shot 1 (6s · Insert – mặt đất):** Khẩu súng ngắn tuột khỏi tay Kael, rơi xuống vũng nước loang ánh đèn pha; chưa một viên nào kịp bắn ra.

**Shot 2 (7s · Low Angle / Tilted):** Khung hình nghiêng nhẹ sát mặt đất khi Kael khuỵu xuống bên thùng container, hơi thở nặng nhọc.

**Shot 3 (8s · Long Shot – Elena):** Góc nhìn mờ dần hướng về bóng dáng Elena đứng bất động giữa làn sương trước khi màn hình tối hẳn.

**SERAPHINA (VOICEOVER):** Anh luôn muốn nắm tất cả trong tay... nhưng quên mất rằng có những thứ càng siết chặt càng dễ vỡ.

**Shot 4 (8s · Màn hình đen – chỉ có tiếng):** Tiếng gót giày chạy trên nền bê tông ướt, tiếng vải đầm quỳ xuống vũng nước sát ống kính; hơi thở Elena lần đầu run.

**ELENA:** *(Thì thầm sát tai, giọng vỡ)* Em ở ngay đây, Kael. Chỉ cần anh gọi em một tiếng.

**ELENA:** *(chỉ khi đi 2A)* Tai nghe vẫn mở. Em nghe anh chạy... chỉ không nghe anh gọi.

**Shot 5 (6s · Insert):** Một vệt đèn pha quét qua bóng tối: điện thoại trong bàn tay đeo găng của Elena sáng lên — tấm ảnh mặt dây chuyền vương miện của Seraphina đặt trên nền vải xám, không kèm chữ; khuy bạc vương miện trên cổ găng nằm sát màn hình. Đèn tắt hẳn.

#### END_BONG_TOI_NUOT_CHUNG · ENDING 3 – Bóng Tối Nuốt Chửng *(Bad)*

*Cách đạt:* `S05` → chọn 3C (mở với mọi tổ hợp cờ) → `S06_C`. Loại theo bản gốc: Twist / Dark Ending. Kael tự tay trao ngai; bài thử của Elena bị trượt. Cái giá: ghế chủ tọa và người vợ — Elena đứng sau chiếc ghế mới, không còn đứng sau lưng anh. *Gợi ý chơi lại:* đi 1B và 2A để đủ cờ, rồi từ `S05` chọn 3A.

**Bối cảnh & Tạo hình:** Phòng họp kín trong tòa nhà chọc trời về đêm, ánh đèn neon xanh tím hắt lên bản đồ quyền lực; trên bàn là biểu tượng gia tộc đặt cạnh bản hợp đồng mới. Seraphina khoác áo choàng đen sang trọng ngồi ở ghế chủ tọa; Kael đứng cạnh cửa kính nhìn ra thành phố.

**Shot 1 (7s · Pan – Medium Wide):** Máy lia từ khung cửa kính thành phố về phía chiếc bàn họp lớn nơi Seraphina đang ngồi.

**Shot 2 (8s · Close-up – Seraphina):** Seraphina đan hai tay vào nhau trên bàn, nhìn thẳng vào ống kính với nụ cười lạnh lùng.

**SERAPHINA:** Không ai thực sự làm chủ bóng tối cả, Kael. Chúng ta chỉ đang thay phiên nhau giữ lấy nó thôi.

**Shot 3 (7s · Medium Shot):** Cửa phòng họp mở; Elena bước vào, đứng sau ghế chủ tọa, đặt bàn tay đeo găng lên vai Seraphina — khuy bạc vương miện nằm sát mặt dây chuyền vương miện trên cổ cô.

**ELENA:** *(chỉ khi đi 2A)* Lúc anh ký, tai nghe vẫn mở. Em nghe rõ từng nét.

**Shot 4 (8s · Close-up – Elena):** Elena nhìn thẳng vào ống kính, không cười.

**ELENA:** Anh đặt bút để hạ em xuống. Trang cuối chỉ đổi tên người bị hạ.

**Shot 5 (5s · Insert):** Bàn tay Seraphina xoay biểu tượng gia tộc trên bàn về phía Elena. Trong ô kính, bóng Kael đứng một mình. Cắt đen.

---

### Ghi chú lệch chuẩn

**(a) Thay đổi so với bản gốc:**

* Thêm 2 cờ: `da_kiem_the_nho` (đặt ở 1B, cảnh `S02_B` cho thấy Kael mở thẻ) và `elena_nam_ke_hoach` (đặt ở 2A, cảnh `S04_A` cho thấy Elena đánh dấu sơ đồ và trao tai nghe). Theo yêu cầu, cờ chỉ đến từ LỰA CHỌN 1 (có kiểm thẻ của Seraphina không) và LỰA CHỌN 2 (có tin Elena không). Cờ chỉ xóa ở `S01`.
* Tách nhánh LỰA CHỌN 1: 1A → `S02_A` (Seraphina cất thẻ vào dây chuyền, để lại câu thử), 1B → `S02_B` (mở thẻ), 1C → `S02_C` (thẻ rơi vào ly vang, dây chuyền lộ ra). Thêm 3 cảnh.
* Tách nhánh LỰA CHỌN 2: 2A → `S04_A`, 2B → `S04_B`, 2C → `S04_C`, cùng hội tụ về `S05`. Thêm 3 cảnh.
* `S03` bản gốc (bến cảng) đổi mã thành `S05`, `S02` bản gốc đổi mã thành `S03`; số và mã lựa chọn giữ nguyên (LỰA CHỌN 1–3, 1A–3C).
* LỰA CHỌN 3: 3A khóa bằng cả hai cờ; 3B, 3C luôn mở. Giữ đúng 3 kết của bản gốc (xem "Rút gọn 3 kết (theo yêu cầu)").
* Thêm 3 cảnh `S06_A`–`S06_C` (bản gốc: Shot 4 "Cut on Action" nối thẳng sang kết) để mỗi lựa chọn có nhịp lật bài và trả giá nhìn thấy được.
* **Twist:** Seraphina là người của Elena cài vào nhà Draven; sơ đồ sáu tay súng trong thẻ là quà Seraphina gài cho Kael; cả đêm là bài thử của Elena. Đảo ngược hai niềm tin: Seraphina (kẻ phản bội → đồng minh của vợ anh) và Elena (người vợ bị động → người đặt bàn cờ). Đảo luôn ý nghĩa lựa chọn: 2A "Anh tin em" chính là câu trả lời bài thử cần; 1B "kiểm tra" chính là thứ món quà chờ. Lộ trọn ở `S06_A` + `END_NGAI_VANG_BAT_BAI`, chỉ khi người chơi tự nhặt đủ hai cờ; lộ phần lớn ở `S06_C` + `END_BONG_TOI_NUOT_CHUNG` (Bad), để lại hình ảnh ở `END_VIEN_DAN_CUOI_CUNG` (khuy găng vương miện của Elena sát ảnh mặt dây chuyền vương miện). Không thêm nhân vật.
* **Manh mối gài (S01–S03, có trên mọi tuyến):** (1) hình ảnh — mặt dây chuyền bạc hình vương miện của Seraphina (`S01` Shot 2) trùng mẫu khuy găng bạc vương miện năm răng của Elena (`S03` Shot 2); (2) câu nghe vô hại — Elena biết chính xác "Seraphina vừa rời khỏi khu vực phía nam" (`S03`, thoại gốc) vì Seraphina báo cho cô; (3) "em muốn một chỗ đứng thật sự" (`S01`, thoại gốc) = chỗ Elena hứa, trả bằng tuyến cảng ở `S06_A`; (4) "người đàn bà ngồi trên ngai vàng... chưa chắc đã giữ được vị trí đó đến sáng mai" (`S01`, thoại gốc) = Elena đặt cược ghế của mình vào bài thử. Manh mối theo tuyến: 1A — "Câu trả lời vừa rồi... sẽ có người rất muốn được nghe" (`S02_A`); 1B — Kael tự nói "Kẻ làm giả cẩu thả thật. Để lại cả chỗ người của mình sẽ đứng" (`S02_B`); 1C — cận cảnh vương miện năm răng trên dây chuyền ngay trước khi gặp khuy găng ở `S03`, và "anh nhìn kỹ người đứng sau anh" (`S02_C`); 2B/2C — Elena biết giờ hẹn 22:40 dù Kael chưa nói (`S04_B`, `S04_C`); `S05` Shot 2 — Seraphina liếc sang Elena một nhịp (mọi tuyến).
* **Cao trào 3 nhịp:** bị dồn = `S05` (sáu chấm laser trên ngực Kael, "Sáu khẩu súng, một cây bút") → lật bài = nửa đầu `S06_x` (3A: sáu vị trí bị rọi, dây chuyền trùng khuy găng; 3B: "Chưa bao giờ nhìn ra em đứng về phía ai"; 3C: trang cuối trao ghế chủ tọa, Seraphina đi sang phía Elena) → trả giá = shot cuối `S06_x` + kết. **Lựa chọn cuối đều mất một thứ cụ thể:** 3A mất tuyến cảng (Kael ký sang tên Seraphina) và bản gốc (về cổ Elena); 3B mất mạng và mất Seraphina (bị nhà Draven lôi đi làm con tin cùng bản gốc); 3C mất ghế chủ tọa và mất Elena.
* **Hậu vị của kết:** True — thắng nhưng hiểu ra mình được thử và đã trả bằng tuyến cảng ("Biết đâu lại là quà của em"); Bad 2 — tang thương: chết trong tầm với của vợ, cô tới khi đã muộn ("Chỉ cần anh gọi em một tiếng"); Bad 3 — lạnh: sống, tự tay hạ mình ("Trang cuối chỉ đổi tên người bị hạ").
* Đặt trước khi dùng: tập bản chuyển giao + dòng "Bến số 7 – 22:40 tối mai" (`S01`), mặt dây chuyền bạc (`S01`, `S02_A`, `S02_C`), khuy găng vương miện (`S03`), thư mục giả và sơ đồ sáu tay súng băng tay xám (`S02_B`), tai nghe nối với Elena (`S04_A`), khẩu súng ngắn giắt vào áo khoác (`S04_A`/`S04_B`/`S04_C`), khung ảnh cưới (`S03`, úp xuống ở `S04_C`), trang cuối "kèm quyền chủ tọa" (`S06_C` thấy, `S06_A` bị xé).
* **Shot ngắn:** mọi shot ≤ 8 giây, ghi số giây trong ngoặc; các shot gốc giữ mô tả, chỉ thêm số giây; thoại dài chia theo câu sang shot liền kề (S01 lời Seraphina; S03 lời Elena; END_1 lời Elena). **Không có ngoại lệ > 8s.** Các shot dưới 6s là cú cắt/insert chốt cảnh: `S05` Shot 6 (4s · Cut on Action, giữ như bản gốc), `S04_A` Shot 6 (4s, đèn tắt), `END_BONG_TOI_NUOT_CHUNG` Shot 5 (5s).
* Gán nhãn kết: bản gốc Good/Power → *(True)*, Tragic → *(Bad)*, Twist/Dark → *(Bad)*; loại gốc ghi trong dòng *Cách đạt*. "Nhà Draven" là tên gia tộc, tay súng không tên, không thoại.

**Sửa logic và nâng twist (vòng kiểm tra):**

* `S06_A` Shot 4: Elena không còn nhắc câu "một người rất hiểu anh" (chỉ nghe ở 1C, mà `S06_A` cần 1B); đổi sang vọng câu `S01` mọi tuyến đều nghe: "người ngồi trên ngai chưa chắc giữ được nó đến sáng... người đặt cược chiếc ghế đó là em".
* `S06_B` Shot 3 + `END_VIEN_DAN_CUOI_CUNG` Cách đạt + mục (g): bỏ "chờ hiệu tay không bao giờ tới" (hiệu tay chỉ thỏa thuận ở 2A); nay Elena đứng yên vì Kael lao lên một mình, không gọi cô — đúng mọi tuyến.
* `S06_B` Shot 2: "Anh chỉ nhìn dữ liệu" sai trên tuyến 1A/1C (chưa từng mở thẻ) → "Anh lao vào vì dữ liệu, Kael. Chưa bao giờ nhìn ra em đứng về phía ai" — đúng mọi tuyến, để lại vết twist ở kết Bad.
* `END_NGAI_VANG_BAT_BAI` Shot 4: Elena không trả dây chuyền mà đeo lên cổ mình (sát khuy găng cùng mẫu) — cái giá của 3A không bị xóa ở kết, "thưa ngài Thủ lĩnh" thành câu mỉa.
* `S02_A` Shot 1/5: thẻ nhớ đang kẹp trên tay Seraphina (`S01` Shot 4), không nằm trên bàn; tay Kael đặt nơi tập bản chuyển giao vừa nằm.
* `S02_B` Shot 2/5: thêm "Bản sao 2/2" vào thuộc tính tệp để câu "Bản gốc vẫn nằm trong tay cô ta" có căn cứ (tuyến 1B không thấy cảnh cất thẻ vào dây chuyền).
* `S05` Shot 2: thêm manh mối mọi tuyến — Seraphina liếc sang Elena đúng một nhịp ngay trước khi ép chọn.

**Nâng cấp vòng 2 (logic + hay hơn):**

| Mã | Trước | Sau | Hệ quả riêng |
|---|---|---|---|
| 1A | `S02_A` (dùng chung với 1C) | `S02_A` | Seraphina giữ thẻ trong dây chuyền; câu thử "sẽ có người rất muốn được nghe" |
| 1B | `S02_B` | `S02_B` (không đổi, đặt cờ ĐÃ KIỂM THẺ NHỚ) | Biết thẻ giả + sáu vị trí tay súng |
| 1C | `S02_A` | **`S02_C` (cảnh mới)** | Cái giá: thẻ nhớ rơi vào ly vang, hỏng — không thể kiểm thẻ nữa; đổi lại thấy cận cảnh vương miện năm răng + "nhìn kỹ người đứng sau anh" |
| 2A | `S04_A` | `S04_A` (đặt cờ ELENA NẮM KẾ HOẠCH) | Tai nghe, người nằm sau dãy container phía đông |
| 2B | `S04_B` (Elena cho người bám Seraphina) | `S04_B` (viết lại) | Cái giá: Kael mất quyền chỉ huy đội tinh nhuệ — "chỉ nhận lệnh của tôi" |
| 2C | `S04_C` (Elena đẩy súng) | `S04_C` (viết lại) | Elena đọc đúng giờ hẹn Kael chưa nói (nghi ngờ đổ sang Elena), úp khung ảnh cưới |
| 3A–3C | đích như cũ | đích như cũ | Mỗi phương án mất một thứ cụ thể (xem a) |
| Kết | id và tên giữ nguyên | id và tên giữ nguyên | Không đổi mã lựa chọn, không đổi id kết, không đổi cờ |

* **(1) Mỗi lựa chọn một cảnh riêng:** 1A/1B/1C → `S02_A`/`S02_B`/`S02_C`; 2A/2B/2C → ba cảnh khác hẳn về hệ quả (đồng minh / mất quyền chỉ huy / rạn nứt + nghi ngờ). Kiểm bằng code: mỗi phương án của LỰA CHỌN 1–3 trỏ tới một nút khác nhau.
* **(2) Hai kết Bad dày lên:** `END_VIEN_DAN_CUOI_CUNG` thêm Shot 1 (súng rơi, chưa bắn viên nào), Shot 4 (màn đen, Elena tới sát tai: "Anh chưa một lần quay lại tìm em"), Shot 5 (khuy găng vương miện sát ảnh mặt dây chuyền — vết twist); câu VO gốc nay có tiền đề ở `S02_C` ("Thứ gì anh siết chặt, anh chỉ giữ lại được mảnh vỡ"). `END_BONG_TOI_NUOT_CHUNG` thêm Elena bước vào đứng sau ghế chủ tọa, câu chốt "Trang cuối chỉ đổi tên người bị hạ", insert biểu tượng gia tộc xoay về phía Elena. `S06_C` viết lại: Seraphina mang chữ ký sang phía Elena (trước kia tay súng Draven chĩa vào Elena, mâu thuẫn với việc Seraphina là người của Elena).
* **(3) Cái giá cụ thể:** 3A — `S06_A` Shot 5–6 Elena xé trang "kèm quyền chủ tọa", Kael ký tuyến cảng sang tên Seraphina (trả "chỗ đứng thật sự" ở `S01`); kết True thêm Shot 4 "Một tuyến cảng, đổi lấy người dám đứng giữa sáu khẩu súng vì anh. Rẻ đấy." 3B mất mạng và mất Seraphina (`S06_B` Shot 6 + ảnh dây chuyền ở kết), 3C mất ghế và mất Elena.
* **(4) Giờ giấc:** sau nửa đêm không còn "tối mai": `S04_A` "22:40 tối nay — hơn hai mươi mốt tiếng nữa", `S04_B`/`S04_C` "22:40 tối nay"; `S05` ghi "22:40 tối hôm sau"; `S04_A` câu chốt đổi thành "Vừa rồi anh đã chọn em. Ở bến cảng, đừng để em phải đoán" để không lẫn "đêm nay/tối nay". `S02_B` thuộc tính tệp ghi "2 ngày trước".
* **(5) Thoại sắc hơn ở S05–S06 và câu chốt kết:** `S05` "Sáu khẩu súng, một cây bút. Chọn thứ sẽ nói thay anh."; `S06_A` "Ghế là của anh. Tuyến cảng là giá cho chỗ đứng của cô ấy. Ký đi." Thoại gốc 1:1 giữ nguyên (kiểm bằng code; câu `S03` duy nhất "không khớp" là câu gốc đã chia đôi sang Shot 3/4 từ vòng trước).
* **Duyệt logic từng đường:** thẻ nhớ — 1A trong dây chuyền, 1B túi áo Kael (bản sao 2/2), 1C hỏng trong ly vang; 3A cần 1B nên Kael luôn có thẻ. Tai nghe chỉ có ở 2A, chỉ dùng ở 3A. Súng: trên bàn `S03`, Kael giắt ở cả 3 cảnh `S04_x`, dùng ở 3B. Elena có mặt ở bến trên mọi tuyến (lý do riêng từng tuyến, xem g). Elena biết giờ hẹn ở 2B/2C dù Kael chưa nói = Seraphina báo (twist). Lời Elena ở các kết đúng với mọi tổ hợp cờ dẫn tới: "Anh chưa một lần quay lại tìm em" đúng cả khi có tai nghe (2A) vì 3B là lao lên một mình; "Anh đặt bút để hạ em xuống" đúng mọi tuyến vì ký = nhận lời Seraphina ở `S01`. Bỏ dòng "Bám theo Seraphina" cũ (không còn cảnh nào dựa vào).
* **Mô phỏng bằng code (mọi đường × tổ hợp cờ):** 19 đường hợp lệ; ở LỰA CHỌN 3 luôn ≥ 2 phương án mở; (0,0), (1,0), (0,1) → 3B, 3C; (1,1) → 3A, 3B, 3C; True chỉ đạt ở (1,1); cả 3 kết đều đạt được.

**Rút gọn 3 kết (theo yêu cầu):**

* Người dùng: "cho 2-3 kết thôi cũng được" → giữ đúng 3 kết gốc của tác giả: `END_NGAI_VANG_BAT_BAI` (True, 3A, cần cả hai cờ), `END_VIEN_DAN_CUOI_CUNG` (Bad, 3B, luôn mở), `END_BONG_TOI_NUOT_CHUNG` (Bad, 3C, luôn mở). Ba hậu vị khác hẳn: thắng nhưng bị thử / chết một mình / tự tay trao ngai.
* Bỏ phương án 3D, cảnh `S06_D` (gọi tên nhà Draven) và kết `END_LA_BAI_CHUA_LAT` (Bittersweet, do bản phân nhánh thêm). Bỏ luôn câu Elena tự nhận "Seraphina là người của em" ở kết đó — câu lộ nửa twist trước kết True.
* Dồn phần hay nhất sang 3B: `S06_B` thêm Shot 6 — nhà Draven túm Seraphina làm lá chắn, Elena giữ người lại vì bắn là bắn vào cô (lấy từ `S06_D` Shot 3–4); `END_VIEN_DAN_CUOI_CUNG` Bối cảnh ghi Seraphina bị lôi đi làm con tin, Shot 5 thay bằng tấm ảnh mặt dây chuyền trên nền vải xám (lấy từ kết đã bỏ) sát khuy găng vương miện — vẫn là vết twist bằng hình. Cái giá 3B nay là mạng sống và Seraphina; Elena đứng bất động có thêm lý do đúng mọi tuyến.
* Gợi ý thẻ nhớ chưa mở dồn vào nhãn khóa 3A: "Anh chưa mở thẻ nhớ để biết kẻ địch đứng đâu, hoặc Elena chưa nắm kế hoạch" (không lộ twist).
* Cập nhật: thẻ tập (bối cảnh, cờ, kết cục), mermaid (bỏ cạnh 3D và nút `S06_D`/`END_LA_BAI_CHUA_LAT`), Cấu trúc, Twist, danh sách LỰA CHỌN 3, gợi ý chơi lại của `END_BONG_TOI_NUOT_CHUNG`, bảng (b)–(e). Hậu kỳ 17 → 15. Không đụng `S02_C`, giờ 22:40, giá tuyến cảng ở 3A và các manh mối.

**Hoàn thiện lần cuối:**

* Kiểm bằng script (`cache/scratch/vm_final.py`): 19 đường × 4 tổ hợp cờ; mọi nút đạt được, không ngõ cụt; LỰA CHỌN 3 luôn ≥ 2 phương án mở; True chỉ ở (1B, 2A, 3A) — 1 đường, cố ý (mỗi cờ chỉ một mã đặt, nới thêm mã đặt sẽ làm 1C/2C mất nghĩa); 9 đường mỗi kết Bad.
* Thoại 1:1: 4 câu gốc chia sang shot liền nhau (`S01` ×2, `S03` 3 mảnh, `END_NGAI_VANG_BAT_BAI`) — script nối lại đúng từng chữ bản gốc; không thiếu câu nào.
* Cờ ELENA NẮM KẾ HOẠCH đứng riêng nay đổi nội dung: `S05` Shot 1 giọng Elena qua tai nghe ("Tay anh chưa giơ, không ai bước ra"); `S06_B` Shot 3 "Tay anh đâu, Kael?"; `S06_C` Shot 2 tiếng ngòi bút đi vào tai Elena; `END_VIEN_DAN_CUOI_CUNG` Shot 4 "Em nghe anh chạy... chỉ không nghe anh gọi"; `END_BONG_TOI_NUOT_CHUNG` Shot 3 "Em nghe rõ từng nét". Tai nghe trả giá ở mọi kết.
* Cờ ĐÃ KIỂM THẺ NHỚ đứng riêng nay đổi nội dung: `S05` Shot 3 Kael khớp sáu chấm laser với sơ đồ; `S06_B` Shot 3 biết tay súng ở đâu mà vẫn không gọi ai; `S06_C` Shot 1 Seraphina: "Anh biết thẻ là đồ giả mà vẫn cầm bút?".
* `S04_A` Shot 4 (đi 1B + 2A): Kael báo "Họ có sáu người. Tới bến, anh đọc vị trí cho em" — lấp lỗ "vì sao không nói với Elena", nối thẳng tới lời gọi vị trí ở `S06_A` Shot 1; thêm manh mối: Elena không hỏi sơ đồ từ đâu ra.
* Hai kết Bad tách tông: `END_VIEN_DAN_CUOI_CUNG` Shot 4 (7s → 8s) bỏ câu trách "Anh chưa một lần quay lại tìm em", thay bằng Elena quỳ xuống, giọng vỡ: "Em ở ngay đây, Kael. Chỉ cần anh gọi em một tiếng." (tang thương); `END_BONG_TOI_NUOT_CHUNG` giữ lạnh ("Trang cuối chỉ đổi tên người bị hạ"). Không thêm kết Bittersweet (giữ 3 kết của tác giả).
* Không đổi id nút, cạnh, cờ, mã lựa chọn, id kết; vẫn 15 hậu kỳ.

**(b) Bảng cờ:**

| Cờ | Đặt ở | Cảnh cho thấy | Đọc ở |
|---|---|---|---|
| `da_kiem_the_nho` · ĐÃ KIỂM THẺ NHỚ | 1B | `S02_B` | 3A (khóa); biến thể `S04_A` Shot 4, `S05` Shot 3, `S06_B` Shot 3, `S06_C` Shot 1 |
| `elena_nam_ke_hoach` · ELENA NẮM KẾ HOẠCH | 2A | `S04_A` | 3A (khóa); biến thể `S05` Shot 1, `S06_B` Shot 3, `S06_C` Shot 2, `END_VIEN_DAN_CUOI_CUNG` Shot 4, `END_BONG_TOI_NUOT_CHUNG` Shot 3 |

| ĐÃ KIỂM THẺ NHỚ | ELENA NẮM KẾ HOẠCH | Kết đạt được |
|---|---|---|
| 0 | 0 | `END_VIEN_DAN_CUOI_CUNG`, `END_BONG_TOI_NUOT_CHUNG` |
| 1 | 0 | `END_VIEN_DAN_CUOI_CUNG`, `END_BONG_TOI_NUOT_CHUNG` |
| 0 | 1 | `END_VIEN_DAN_CUOI_CUNG`, `END_BONG_TOI_NUOT_CHUNG` |
| 1 | 1 | cả 3 kết, gồm `END_NGAI_VANG_BAT_BAI` |

**(c) Phương án mở ở LỰA CHỌN 3 theo tổ hợp cờ:** (0,0) → 3B, 3C · (1,0) → 3B, 3C · (0,1) → 3B, 3C · (1,1) → 3A, 3B, 3C. Mọi tổ hợp có ≥ 2 phương án mở. Cả 4 tổ hợp đều đạt được (1B hoặc 1A/1C × 2A hoặc 2B/2C).

**(d) Thời lượng theo đường (cộng số giây các shot, chưa tính thời gian chọn; tính bằng code):** mọi đường đi qua 7 cảnh. 19 đường hợp lệ: ngắn nhất 246s, trung vị 252s, dài nhất 260s (cộng 17s thời gian chọn 5+6+6). **Hậu kỳ:** 12 cảnh `S..` + 3 kết = 15 hậu kỳ (≤ 20).

**(e) Lựa chọn yếu nhất:** 1B hoặc 2A khi đi một mình — mỗi cờ đứng riêng vẫn không mở thêm phương án nào ở LỰA CHỌN 3 (True cần đủ hai nửa: biết kẻ địch và tin người đứng sau), nhưng nay đổi lời thoại/hình ở `S05`, `S06_B`, `S06_C` và hai kết Bad (xem bảng b).

**(f) Giữ nguyên văn:** toàn bộ thoại và nội dung lựa chọn của bản gốc (S01, phòng làm việc, bến cảng, 3 kết), các dòng Bối cảnh, mô tả shot và Tạo hình nhân vật. Chỉ thêm câu vào dòng Bối cảnh/Shot (bản chuyển giao, dây chuyền, khuy găng, khung ảnh cưới, băng tay xám, chấm laser). Thoại dài của Seraphina (`S01`) và Elena (`S03`, `END_NGAI_VANG_BAT_BAI`) được chia theo câu sang các shot liền nhau, không đổi chữ. Một sửa câu: `S05` Shot 5 "đẩy cao trào trước thời gian đếm ngược" → "trước khi hiện lựa chọn" (quy tắc cấm đồng hồ đếm ngược; thời gian chọn 5/6/6 giây vẫn giữ). Nhãn sơ đồ 1A–3C giữ đúng nhãn ngắn của bản 1:1, chỉ thêm phần ghi cờ.

**(g) Lỗ hổng của bản 1:1 và cách sửa:**

* *Lựa chọn 1–2 hội tụ, không đổi gì:* nay mỗi lựa chọn rẽ sang cảnh riêng và 1B/2A đặt cờ đọc ở LỰA CHỌN 3.
* *Lựa chọn 3 không phụ thuộc gì:* 3A cần cả hai cờ.
* *Elena có phải vợ Kael:* có — Seraphina nói "gia tộc bên vợ anh", khung ảnh cưới ở `S03`, ghi rõ ở Tuyến nhân vật.
* *Nhóm tay súng lạ mặt là ai:* sáu tay súng thuê của nhà Draven, đeo băng tay xám; lộ ra trong thẻ nhớ (`S02_B`) và bị rọi đúng chỗ ở `S06_A`. Seraphina được nhà Draven thuê nhưng là người của Elena (twist).
* *Lực lượng của Elena ở bến cảng:* 2A — theo kế hoạch, chờ hiệu tay (`S04_A`); 2B — đội tinh nhuệ chỉ nhận lệnh Elena (`S04_B`); 2C — cô tự tuyên bố sẽ có mặt (`S04_C`). Đúng trên mọi tuyến vào `S05`.
* *Mốc giờ 23:30 → 01:15 → 22:40:* bến cảng là 22:40 **tối hôm sau** (cùng ngày lịch với 01:15–01:20). Nói trước nửa đêm (`S01`, `S02_A`, `S02_C`, 23:30–23:35) dùng "tối mai"; nói sau nửa đêm (`S04_A`/`S04_B`/`S04_C`, 01:20) dùng "22:40 tối nay", `S04_A` nói rõ "hơn hai mươi mốt tiếng nữa". Câu 2C gốc "đêm nay" (01:15) khớp với cách gọi này.
* *"Seraphina vừa rời khỏi khu vực phía nam... mang theo thứ ai cũng muốn có":* đúng trên mọi tuyến — cô mang tập bản chuyển giao và dây chuyền chứa dữ liệu gốc; trên tuyến 1B Kael chỉ giữ một bản sao. Elena biết vì Seraphina báo cho cô (manh mối).
* *Khẩu súng ở `S02` không được dùng:* Kael giắt nó vào áo khoác ở cuối `S04_A`/`S04_B`/`S04_C`, rút ra ở 3B (`S06_B`).
* *"Đoạt lại dữ liệu" (3B) không rõ dữ liệu nào:* dữ liệu gốc trong mặt dây chuyền của Seraphina.
* *ENDING 2 không có cảnh trúng đạn, có giọng Seraphina dù cô không trong cảnh:* `S06_B` cho thấy tay súng băng tay xám bắn và Seraphina cúi sát ống kính nói câu bị gió nuốt; VOICEOVER ở kết là câu đó vang lại. Elena "đứng lặng lẽ" vì Kael lao lên một mình, không gọi cô (đúng cả khi không đi 2A).
* *Twist ENDING 3 không có chuẩn bị:* `S06_C` cho thấy dòng chữ nhỏ "kèm quyền chủ tọa gia tộc Vespera" dưới chữ ký.
* *Đếm ngược ở bến cảng:* bỏ (xem f).

**Chưa chắc / điểm lệch:** 3B và 3C mở với mọi tổ hợp cờ (chỉ 3A khóa bằng cờ; hai cờ còn đổi nội dung bằng biến thể). Mỗi cờ chỉ có một mã đặt (1B, 2A) theo yêu cầu, nên kết True cần đúng tổ hợp 1B + 2A + 3A; hệ quả riêng của 1A/1C/2B/2C chỉ sống trong cảnh của chúng, không đổi kết (giới hạn 2 cờ). Thị trường/tiền tệ là đề xuất.

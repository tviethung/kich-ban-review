# KỊCH BẢN PHÂN NHÁNH — VƯƠNG MIỆN TRONG BÓNG TỐI (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `vuong_mien_trong_bong_toi.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Thành phố cảng châu Âu (đề xuất; bản gốc chưa ghi) · tiền EUR · tên nhân vật phương Tây (Kael, Elena, Seraphina) |
| Thể loại · cơ chế | Tâm lý, Hành động, Ngầm chiến, Tương tác lựa chọn · POV góc nhìn thứ nhất của Kael; Kael phải chọn tin người vợ hay tin kẻ mang bằng chứng; cái giá của lựa chọn là có biết thẻ nhớ là đồ giả và Elena có kịp vào vị trí hay không — và chính lựa chọn đó là bài thử Elena đặt ra cho anh |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Hầm rượu ngầm (S01, S02_A) · B: Phòng làm việc riêng (S02_B, S03, S04_A, S04_B, S04_C, END_LA_BAI_CHUA_LAT) · C: Bến cảng đêm (S05, S06_A–S06_D, END_VIEN_DAN_CUOI_CUNG) · Ngoại lệ của kết theo bản gốc: sảnh dinh thự (END_NGAI_VANG_BAT_BAI), phòng họp tòa nhà chọc trời (END_BONG_TOI_NUOT_CHUNG) |
| Nhân vật | `kael` Kael (POV, 34t, thủ lĩnh gia tộc Vespera; tóc vuốt ngược, sẹo mảnh ở đuôi lông mày trái, sơ mi đen, áo khoác da/vest đen, nhẫn bạc đen) · `elena` Elena (31t, vợ Kael, phu nhân gia tộc / cố vấn ngầm; tóc đen dài búi thấp, đầm đen tuyền hoặc đỏ đô, găng tay da mảnh có khuy bạc hình vương miện) · `seraphina` Seraphina (25t, người liên lạc; tóc bob nâu khói/bạch kim, đầm lụa xẻ tà xanh rêu hoặc trench coat dài tối màu, mặt dây chuyền bạc hình vương miện) |
| Cờ | `da_kiem_the_nho=true` · **ĐÃ KIỂM THẺ NHỚ**: Kael đã mở thẻ nhớ của Seraphina, biết bằng chứng là đồ giả của nhà Draven và biết sáu vị trí tay súng ở Bến số 7 — đặt ở 1B, đọc ở 3A và 3D — gợi ý khóa: "Anh chưa từng mở thẻ nhớ của Seraphina" / "You never checked Seraphina's memory card" <br> `elena_nam_ke_hoach=true` · **ELENA NẮM KẾ HOẠCH**: Kael tin Elena, đưa cô sơ đồ Bến số 7; người của Elena vào vị trí chờ hiệu tay của anh và Kael đeo tai nghe nối với cô — đặt ở 2A, đọc ở 3A — gợi ý khóa: "Elena chưa nắm kế hoạch của anh" / "Elena isn't in on your plan" |
| Cờ là gì? | ĐÃ KIỂM THẺ NHỚ = Kael biết "bằng chứng phản bội" là giả và biết sáu tay súng nhà Draven đứng ở đâu. ELENA NẮM KẾ HOẠCH = Elena biết giờ, nơi và chờ hiệu tay của Kael, có tai nghe nối thẳng với anh. Siết vòng vây không đổ máu cần cả hai: biết kẻ địch đứng đâu và có người đứng sau lưng để ra tay |
| Kết cục | `END_NGAI_VANG_BAT_BAI` (True, cần cả hai cờ, chọn 3A) · `END_LA_BAI_CHUA_LAT` (Bittersweet, cần cờ ĐÃ KIỂM THẺ NHỚ, chọn 3D) · `END_VIEN_DAN_CUOI_CUNG` (Bad, chọn 3B) · `END_BONG_TOI_NUOT_CHUNG` (Bad, chọn 3C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Hầm rượu ngầm 23:30, Seraphina đưa thẻ nhớ và bản chuyển giao tuyến cảng"] --> C1{"LỰA CHỌN 1: nhận thẻ nhớ không?"}
    C1 -->|"1A · Giữ cảnh giác, từ chối"| S02_A["S02_A · A: Seraphina cất thẻ nhớ vào dây chuyền, hẹn Bến số 7 tối mai"]
    C1 -->|"1B · Cầm thẻ nhớ để kiểm tra (đặt cờ ĐÃ KIỂM THẺ NHỚ)"| S02_B["S02_B · B: Phòng làm việc 00:40, thẻ nhớ là đồ giả của nhà Draven"]
    C1 -->|"1C · Chặn cổ tay, hỏi ai cử cô tới"| S02_A
    S02_A --> S03["S03 · B: Phòng làm việc 01:15, Elena bước vào, khuy găng hình vương miện"]
    S02_B --> S03
    S03 --> C2{"LỰA CHỌN 2: tin Elena không?"}
    C2 -->|"2A · Đặt niềm tin vào Elena (đặt cờ ELENA NẮM KẾ HOẠCH)"| S04_A["S04_A · B: Elena đánh dấu sơ đồ Bến số 7, trao tai nghe"]
    C2 -->|"2B · Giữ kín kế hoạch riêng"| S04_B["S04_B · B: Elena lặng lẽ đi, ra lệnh bám theo Seraphina"]
    C2 -->|"2C · Thử phản ứng của Elena"| S04_C["S04_C · B: Elena đẩy khẩu súng ngắn về phía Kael"]
    S04_A --> S05["S05 · C: Bến cảng đêm hôm sau 22:40, sáu chấm laser trên ngực Kael"]
    S04_B --> S05
    S04_C --> S05
    S05 --> C3{"LỰA CHỌN 3: chọn một bên?"}
    C3 -->|"3A · Ra hiệu Elena siết vòng vây (cần cờ ĐÃ KIỂM THẺ NHỚ: đi 1B; và cờ ELENA NẮM KẾ HOẠCH: đi 2A)"| S06_A["S06_A · C: Vòng vây khép lại, Seraphina trao dây chuyền cho Elena"]
    C3 -->|"3B · Rút súng lao về phía Seraphina"| S06_B["S06_B · C: Phát súng từ nóc container"]
    C3 -->|"3C · Bước lên, chấp nhận thỏa thuận"| S06_C["S06_C · C: Kael ký bản chuyển giao, Seraphina mở dây chuyền"]
    C3 -->|"3D · Giơ thẻ nhớ, gọi tên nhà Draven (cần cờ ĐÃ KIỂM THẺ NHỚ: đi 1B)"| S06_D["S06_D · C: Tay súng nhà Draven rút lui, Seraphina lẩn vào sương"]
    S06_A -->|"Bình minh ở dinh thự"| END_NGAI_VANG_BAT_BAI(["ENDING 1 · Ngai Vàng Bất Bại"])
    S06_B -->|"Màn hình tối dần bên container"| END_VIEN_DAN_CUOI_CUNG(["ENDING 2 · Viên Đạn Cuối Cùng"])
    S06_C -->|"Chiếc ghế chủ tọa đổi chủ"| END_BONG_TOI_NUOT_CHUNG(["ENDING 3 · Bóng Tối Nuốt Chửng"])
    S06_D -->|"Rạng sáng ở phòng làm việc"| END_LA_BAI_CHUA_LAT(["ENDING 4 · Lá Bài Chưa Lật"])
```

### Mở đầu / Tóm tắt

**Thể loại:** Tâm lý, Hành động, Ngầm chiến, Tương tác lựa chọn

**Góc quay chủ đạo:** POV (Góc nhìn thứ nhất của nhân vật Kael – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Cấu trúc:** 3 lựa chọn trên mỗi đường chơi (LỰA CHỌN 1–3), 16 cảnh sản xuất, 4 kết cục; mỗi đường đi qua 7 cảnh.

Đêm 23:30, trong hầm rượu của gia tộc Vespera, Seraphina mang tới một tập bản chuyển giao tuyến cảng và một chiếc thẻ nhớ chứa "bằng chứng phản bội" của gia tộc bên vợ Kael. Cô hẹn chữ ký vào 22:40 tối hôm sau ở Bến số 7. Giữa hai đêm, Kael phải quyết định có mở thẻ nhớ ra xem không, và có đặt cược vào người vợ — Elena, cố vấn ngầm của gia tộc — hay không.

**Twist cốt lõi:** Seraphina là người của Elena, cài vào nhà Draven — gia tộc đối thủ lớn nhất. Nhà Draven làm thẻ nhớ giả và thuê Seraphina mang tới dụ Kael ký; Seraphina giấu thêm vào thẻ sơ đồ sáu tay súng thuê của nhà Draven (băng tay xám) — món quà thật dành cho Kael, chỉ lộ ra nếu anh chịu mở thẻ. Elena dùng chính lời đề nghị ấy làm bài thử chồng mình: anh có bán vợ không, và anh có nhìn kỹ món quà không. Người chơi tưởng Seraphina là kẻ phản bội và Elena là người vợ bị động; ở kết True, cả hai niềm tin đều bị đảo ngược. Bản chuyển giao ở trang cuối chuyển luôn ghế chủ tọa: ai ký là tự trao ngai.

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
* **1C** · Chặn cổ tay cô ta, áp sát dò xét: "Ai cử cô tới đây, Seraphina?" → `S02_A`
  * (Seraphina hơi nhíu mày rồi bật cười nhẹ: "Một người rất hiểu anh... và rất muốn thấy anh sụp đổ." -> Chuyển cảnh)

### S02_A · Hầm rượu ngầm — 23:35, Seraphina thu lại thẻ nhớ (≈35s)

**Bối cảnh:** Cùng bàn rượu trong hầm; ly vang đỏ còn nửa, tập bản chuyển giao nằm cạnh. Tiếng jazz nhỏ dần.

**Shot 1 (6s · Medium Shot – POV):** Seraphina lùi nửa bước, kéo lại cổ tay áo, thu chiếc thẻ nhớ đang kẹp giữa hai ngón tay về lòng bàn tay.

**Shot 2 (7s · Insert):** Cô mở mặt dây chuyền bạc hình vương miện, cài thẻ nhớ vào trong, bấm khép lại.

**SERAPHINA:** Em giữ nó giúp anh. Đến lúc anh muốn xem thì có lẽ đã quá muộn.

**Shot 3 (7s · Medium Close-up):** Cô cuộn tập bản chuyển giao kẹp dưới cánh tay, gõ ngón tay lên dòng "Bến số 7 – 22:40 tối mai", nhìn thẳng vào ống kính.

**SERAPHINA:** Tối mai. Mang theo chữ ký của anh... hoặc mang theo người của anh.

**Shot 4 (7s · Wide – POV):** Seraphina đi ngược qua dãy kệ vang, tan vào vùng tối.

**Shot 5 (8s · POV):** Máy giữ trên bàn rượu trống, tay Kael đặt lên mặt bàn nơi tập bản chuyển giao vừa nằm; tiếng jazz tắt. Cắt.

→ `S03`.

### S02_B · Phòng làm việc riêng — 00:40, mở thẻ nhớ (≈35s)

**Bối cảnh:** Phòng làm việc riêng tầng trên, rèm kéo kín, đèn bàn chiếu một góc; khẩu súng ngắn đặt cạnh tập hồ sơ mật, máy tính xách tay mở. Đồng hồ quả lắc tích tắc, mưa trên mái kính. Seraphina đã rời hầm rượu, mang theo tập bản chuyển giao.

**Shot 1 (7s · POV):** Tay Kael cắm thẻ nhớ vào máy tính; màn hình hiện thư mục "GIA TỘC BÊN VỢ – SAO KÊ".

**Shot 2 (7s · Insert màn hình):** Những bản sao kê chuyển khoản đóng dấu gia tộc bên vợ; con trỏ mở thuộc tính tệp: "Tạo: hôm kia 21:04 · Máy: DRAVEN-03 · Bản sao 2/2".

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

**Shot 2 (6s · Insert – găng tay Elena):** Bàn tay đeo găng da xoay nhẹ ly nước; khuy bạc ở cổ găng hình vương miện bắt ánh đèn bàn một nhịp.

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

**KAEL:** Tối mai, 22:40, cô ta đòi chữ ký ở đây.

**Shot 2 (7s · Insert):** Ngón tay đeo găng da của Elena vạch một đường sau dãy container phía đông.

**ELENA:** Người của em sẽ nằm sau dãy này. Không ai bước ra khi chưa thấy tay anh giơ lên.

**Shot 3 (7s · Medium Close-up – Elena):** Elena lấy một chiếc tai nghe nhỏ từ hộp trang sức trên bàn, đặt vào lòng bàn tay Kael, nhìn thẳng ống kính.

**ELENA:** Tai nghe này nối thẳng với em. Anh nói, em nghe.

**Shot 4 (7s · POV):** Kael gài tai nghe vào túi áo ngực, cầm khẩu súng ngắn trên bàn giắt vào áo khoác.

**Shot 5 (7s · Close-up – Elena):** Elena khẽ mỉm cười, tắt đèn bàn; khuôn mặt cô chìm vào bóng tối. Cắt.

→ `S05`.

### S04_B · Phòng làm việc riêng — 01:20, Elena tự hành động (≈35s)

**Bối cảnh:** Cùng phòng làm việc; ly nước Elena để lại trên bàn, cánh cửa khép hờ ra hành lang tối.

**Shot 1 (7s · POV):** Tiếng gót giày Elena xa dần ngoài hành lang; Kael cầm khẩu súng ngắn trên bàn, kiểm tra băng đạn.

**Shot 2 (7s · Medium Shot – qua khe cửa):** Ngoài hành lang, Elena đứng quay lưng, áp điện thoại lên tai, giọng thấp.

**ELENA:** Bám theo Seraphina. Tối mai, canh mọi lối vào bến cảng.

**Shot 3 (7s · Close-up – Elena):** Elena quay lại, bắt gặp ánh nhìn qua khe cửa, không giấu.

**ELENA:** Anh tự giải quyết. Em chỉ đảm bảo anh còn đường về.

**Shot 4 (7s · POV):** Kael giắt khẩu súng vào áo khoác.

**Shot 5 (7s · Insert):** Ly nước còn đọng trên bàn; đồng hồ quả lắc điểm một tiếng. Cắt.

→ `S05`.

### S04_C · Phòng làm việc riêng — 01:20, phép thử của Elena (≈35s)

**Bối cảnh:** Cùng phòng làm việc; Elena vẫn đứng ở mép bàn, ly nước trong tay.

**Shot 1 (7s · Medium Close-up – Elena):** Elena đặt ly nước xuống, đầu ngón tay đeo găng chạm vào khẩu súng ngắn trên bàn.

**Shot 2 (7s · Insert):** Cô đẩy khẩu súng trượt qua mặt bàn, dừng ngay trước ống kính.

**ELENA:** Nếu anh định ký, nhớ mang theo cái này.

**Shot 3 (7s · Medium Close-up – Elena):** Elena chống hai tay lên mép bàn.

**ELENA:** Người của cô ta sẽ không để anh ra về tay trắng đâu.

**Shot 4 (7s · Close-up – Elena):** Elena nghiêng người sát ống kính, nụ cười lạnh không đổi.

**ELENA:** Em sẽ có mặt ở đó, dù anh có muốn hay không.

**Shot 5 (7s · POV):** Elena quay đi; tay Kael cầm khẩu súng, giắt vào áo khoác. Cắt.

→ `S05`.

### S05 · Bến cảng đêm — 22:40 đêm hôm sau, bị dồn (≈38s)

**Bối cảnh:** Bến cảng vắng người về đêm (Bến số 7, đúng giờ hẹn trên bản chuyển giao), container xếp chồng cao, đèn pha chiếu sáng từng vệt trắng xanh trên mặt nước đen sẫm. Tiếng sóng vỗ, gió biển, tiếng bước chân dồn dập và tiếng lên đạn vang lên trong đêm. Khẩu súng ngắn giắt trong áo khoác Kael trên mọi tuyến. Người của Elena có mặt trên mọi tuyến (theo kế hoạch, hoặc nhờ tai mắt bám theo Seraphina).

**Shot 1 (7s · Wide / Tracking):** Máy bám theo bước chân Kael tiến ra khu container, đèn pha quét ngang qua màn đêm và làn sương mỏng.

**Shot 2 (8s · Pan – Medium Wide):** Máy lia ngang từ bục container nơi Seraphina đứng cùng nhóm tay súng lạ mặt sang phía đối diện nơi Elena xuất hiện cùng lực lượng tinh nhuệ của gia tộc. Tay súng bên Seraphina đeo băng tay xám; Seraphina giơ tập bản chuyển giao, mặt dây chuyền bạc trên cổ, và liếc sang Elena đúng một nhịp trước khi nhìn lại ống kính.

**Shot 3 (6s · POV – nhìn xuống ngực):** Sáu chấm laser đỏ lần lượt trượt lên ngực áo Kael; tiếng lên đạn dồn từ nóc container.

**Shot 4 (7s · Medium Shot – Seraphina):** Seraphina dang tay giữa luồng đèn pha.

**SERAPHINA:** *(Cười lớn, giọng vang vọng qua tiếng gió)* Thấy chưa, Kael? Ván cờ này không có chỗ cho sự do dự đâu! Chọn một bên đi trước khi quá muộn!

**Shot 5 (6s · Medium Close-up / Dynamic Push):** Máy đẩy nhanh hơn một nhịp về phía Seraphina khi ánh đèn pha rọi thẳng vào khung hình, đẩy cao trào trước khi hiện lựa chọn.

**Shot 6 (4s · Cut on Action):** Cắt ngay khoảnh khắc hành động theo lựa chọn của người chơi để nối mượt sang từng kết cục.

**[LỰA CHỌN 3 – 6 GIÂY]** *(mỗi phương án đều mất một thứ)*

* **3A** · Giơ tay ra hiệu cho Elena siết vòng vây, hạ gục kẻ phản bội → `S06_A` *(mất: quyền một mình kết thúc ván cờ; cần cờ ĐÃ KIỂM THẺ NHỚ: đi 1B; và cờ ELENA NẮM KẾ HOẠCH: đi 2A; locked: "Anh chưa biết kẻ địch đứng đâu, hoặc Elena chưa nắm kế hoạch" / "You don't know where the gunmen stand, or Elena isn't in on the plan")*
* **3B** · Rút súng lao thẳng về phía Seraphina để đoạt lại dữ liệu → `S06_B` *(mất: mạng sống)*
* **3C** · Bước lên phía trước, chấp nhận thỏa thuận đảo chiều thế trận → `S06_C` *(mất: ngai vàng)*
* **3D** · Giơ thẻ nhớ dưới đèn pha, gọi tên nhà Draven trước mặt hai phe → `S06_D` *(mất: Seraphina, bản gốc và thế bí mật; cần cờ ĐÃ KIỂM THẺ NHỚ: đi 1B; locked: "Anh chưa từng mở thẻ nhớ của Seraphina" / "You never checked Seraphina's memory card")*

### S06_A · Bến cảng đêm — Lật bài: người của ai (≈40s)

**Bối cảnh:** Bục container dưới đèn pha; sau dãy container phía đông là người của Elena đã nằm chờ. Kael đeo tai nghe Elena trao ở `S04_A`, thẻ nhớ trong túi áo trong.

**Shot 1 (6s · POV):** Tay Kael giơ cao trong luồng đèn pha.

**KAEL:** *(vào tai nghe)* Hai trên bục, bốn sau dãy container xanh. Băng tay xám.

**Shot 2 (7s · Wide):** Đèn của người Elena bật dọc nóc container, rọi đúng sáu vị trí; sáu tay súng băng tay xám buông súng, quỳ xuống; sáu chấm laser tắt khỏi ngực Kael.

**Shot 3 (7s · Medium Shot – Elena & Seraphina):** Elena bước lên bục. Seraphina không chạy: cô tháo mặt dây chuyền bạc, đặt vào lòng bàn tay đeo găng của Elena — vương miện trên dây chuyền nằm sát khuy bạc vương miện trên găng, giống hệt nhau.

**SERAPHINA:** Sơ đồ trong thẻ là quà của em, Kael. Phu nhân chỉ muốn biết anh có mở nó ra không.

**Shot 4 (7s · Close-up – Elena):** Elena nhìn thẳng vào ống kính.

**ELENA:** Cô ấy nói đúng: người ngồi trên ngai chưa chắc giữ được nó đến sáng. Đêm qua, người đặt cược chiếc ghế đó là em.

**Shot 5 (7s · Close-up – Elena):** Máy giữ nguyên, ánh đèn pha lướt qua mặt cô.

**ELENA:** Nếu đêm qua anh bán em cho cô ta, chính em sẽ muốn thấy anh sụp đổ.

**Shot 6 (6s · POV – trả giá):** Elena khép tay, cất dây chuyền chứa bản gốc vào túi áo của mình chứ không trao cho Kael; bàn tay Kael từ từ hạ xuống.

→ `END_NGAI_VANG_BAT_BAI`.

### S06_B · Bến cảng đêm — Phát súng từ nóc container (≈33s)

**Bối cảnh:** Khoảng trống giữa hai phe dưới đèn pha; người của Elena ở quá xa, chưa có hiệu lệnh nào.

**Shot 1 (6s · POV / Handheld):** Kael rút khẩu súng ngắn mang từ phòng làm việc, lao qua vệt đèn pha về phía bục container.

**Shot 2 (7s · Medium Shot – Seraphina):** Seraphina không lùi, tay chạm lên mặt dây chuyền bạc.

**SERAPHINA:** Anh lao vào vì dữ liệu, Kael. Chưa bao giờ nhìn ra em đứng về phía ai.

**Shot 3 (6s · Wide):** Trên nóc container sau lưng cô, một tay súng băng tay xám nâng nòng; bên kia bến, Elena vẫn đứng yên, tay buông thõng — anh lao lên một mình, không gọi cô.

**Shot 4 (6s · POV / Tilted):** Tiếng súng; khung hình giật mạnh, chao nghiêng về phía thùng container; tay Kael ôm lấy vạt áo khoác đang thấm vết sẫm.

**Shot 5 (8s · Close-up – Seraphina):** Seraphina cúi xuống sát ống kính, môi mấp máy; tiếng gió nuốt mất lời — câu nói của cô vang lại ở kết.

→ `END_VIEN_DAN_CUOI_CUNG`.

### S06_C · Bến cảng đêm — Chữ ký trên nắp container (≈34s)

**Bối cảnh:** Bục container; tập bản chuyển giao đặt trên nắp thùng, cây bút máy bên cạnh.

**Shot 1 (6s · POV):** Kael bước ra giữa vệt đèn pha, lên bục; Seraphina chìa tập bản chuyển giao và cây bút.

**Shot 2 (6s · Insert):** Tay Kael ký lên trang cuối; dưới chữ ký, dòng chữ nhỏ: "kèm quyền chủ tọa gia tộc Vespera".

**Shot 3 (7s · Wide):** Tay súng băng tay xám quay nòng về phía Elena; Elena hạ tay, người của cô lùi dần vào bóng tối.

**Shot 4 (7s · Close-up – Seraphina):** Seraphina gập tập giấy, nhìn thẳng vào ống kính.

**SERAPHINA:** Anh nên đọc trang cuối, Kael. Tuyến cảng là của em — cùng chiếc ghế đi kèm nó.

**Shot 5 (8s · Insert → Close-up):** Cô bật mở mặt dây chuyền bạc rồi bấm khép, đưa lên môi.

**SERAPHINA:** Phu nhân chỉ muốn biết anh có bán bà ấy không. Giờ thì cả ba ta đều biết.

→ `END_BONG_TOI_NUOT_CHUNG`.

### S06_D · Bến cảng đêm — Gọi tên nhà Draven (≈34s)

**Bối cảnh:** Bục container dưới đèn pha; thẻ nhớ Kael mở ở `S02_B` nằm trong túi áo trong.

**Shot 1 (6s · POV):** Kael giơ thẻ nhớ lên giữa luồng đèn pha.

**KAEL:** Hồ sơ trong thẻ này làm trên máy nhà Draven hai ngày trước.

**Shot 2 (7s · POV):** Kael xoay thẻ về phía bục container.

**KAEL:** Sáu người trên bục kia là người nhà Draven.

**Shot 3 (7s · Wide):** Sáu tay súng băng tay xám nhìn nhau; bị gọi tên trước hai phe là chiến tranh công khai, họ hạ nòng, rút dần ra sau container.

**Shot 4 (7s · Medium Shot – Seraphina):** Seraphina đứng một mình trên bục, liếc qua bến về phía Elena — một cái gật đầu rất khẽ — rồi cuộn tập bản chuyển giao chưa ký.

**Shot 5 (7s · Close-up – Seraphina):** Cô chạm tay lên mặt dây chuyền bạc, mỉm cười vào ống kính rồi lùi vào làn sương.

**SERAPHINA:** Anh lật được một lá, Kael. Lá còn lại vẫn nằm ở đây.

→ `END_LA_BAI_CHUA_LAT`.

### CÁC KẾT CỤC

#### END_NGAI_VANG_BAT_BAI · ENDING 1 – Ngai Vàng Bất Bại *(True)*

*Cách đạt:* `S05` → chọn 3A, cần cờ ĐÃ KIỂM THẺ NHỚ (đi 1B) và cờ ELENA NẮM KẾ HOẠCH (đi 2A) → `S06_A`. Loại theo bản gốc: Good / Power Ending. Twist lộ trọn: Seraphina là người của Elena, đêm qua là bài thử. *Gợi ý chơi lại:* ở LỰA CHỌN 1 chọn 1B, ở LỰA CHỌN 2 chọn 2A.

**Bối cảnh & Tạo hình:** Sảnh chính dinh thự lúc bình minh lên, ánh nắng xuyên qua khung cửa kính lớn, bàn dài bày sẵn bữa sáng yên tĩnh. Kael mặc sơ mi đen mở khuy cổ; Elena mặc đầm lụa đen thanh lịch ngồi đối diện, nâng ly cà phê nhìn thẳng vào ống kính.

**Shot 1 (7s · Wide / Slow Push-in):** Ánh nắng mai tràn ngập sảnh dinh thự, máy tiến chậm lại bàn ăn sáng yên bình.

**Shot 2 (8s · Medium Close-up – Elena):** Elena đặt ly cà phê xuống bàn, mỉm cười nhẹ đầy kiêu hãnh.

**ELENA:** *(Giọng trầm ấm)* Trong bóng tối, người sống sót không phải kẻ mạnh nhất... mà là người biết ai xứng đáng đứng sau lưng mình.

**Shot 3 (6s · Close-up – Elena):** Cô hơi nghiêng đầu.

**ELENA:** Chào buổi sáng, thưa ngài Thủ lĩnh.

**Shot 4 (8s · Insert → Close-up):** Elena lấy mặt dây chuyền bạc hình vương miện chứa bản gốc ra, đeo lên cổ mình, khóa cài khép lại sát khuy găng cùng mẫu, rồi nhìn thẳng ống kính.

**ELENA:** Lần sau có ai mang quà tới, anh cứ mở ra. Biết đâu lại là quà của em.

#### END_LA_BAI_CHUA_LAT · ENDING 4 – Lá Bài Chưa Lật *(Bittersweet)*

*Cách đạt:* `S05` → chọn 3D, cần cờ ĐÃ KIỂM THẺ NHỚ (đi 1B), mở với cả hai giá trị của cờ ELENA NẮM KẾ HOẠCH → `S06_D`. Kael giữ bến cảng không tốn một viên đạn, nhưng Seraphina mang bản gốc biến mất, nhà Draven biết Vespera đã nhìn thấy gì, và twist chỉ được gợi chứ không lộ. *Gợi ý chơi lại:* chọn thêm 2A để có người siết vòng vây, rồi chọn 3A.

**Bối cảnh & Tạo hình:** Phòng làm việc riêng lúc rạng sáng, rèm hé một khe, mưa đã tạnh. Elena mặc đầm đen tuyền, găng da; trên bàn là khẩu súng ngắn và chiếc thẻ nhớ Kael đặt xuống khi về từ bến cảng.

**Shot 1 (6s · Medium Shot – POV):** Elena bước tới bàn, nhặt chiếc thẻ nhớ cạnh khẩu súng ngắn, xoay nó dưới ánh sáng sớm rồi đặt lại.

**Shot 2 (7s · Close-up – Elena):** Elena nhìn thẳng vào ống kính, ánh nắng sớm cắt ngang gương mặt.

**ELENA:** Anh giữ được bến cảng mà không tốn một viên đạn.

**Shot 3 (7s · Close-up – Elena):** Máy giữ nguyên.

**ELENA:** Nhưng giờ nhà Draven biết anh đã nhìn thấy những gì.

**Shot 4 (8s · Insert → Close-up):** Ngón tay cô xoay khuy bạc vương miện trên cổ găng, nụ cười rất mỏng.

**ELENA:** Người thắng mà lật hết bài... chỉ là người thua chậm hơn.

#### END_VIEN_DAN_CUOI_CUNG · ENDING 2 – Viên Đạn Cuối Cùng *(Bad)*

*Cách đạt:* `S05` → chọn 3B (mở với mọi tổ hợp cờ) → `S06_B`. Loại theo bản gốc: Tragic Ending. Elena đứng yên vì Kael lao lên một mình, không gọi cô. *Gợi ý chơi lại:* đừng lao lên một mình; mở thẻ nhớ ở 1B để biết tay súng đứng đâu.

**Bối cảnh & Tạo hình:** Bến cảng chìm trong làn sương lạnh và ánh đèn nhấp nháy đỏ xanh từ xa. Kael dựa lưng vào thùng container, áo khoác dính vết sẫm màu; ở phía xa, Elena đứng lặng lẽ nhìn lại.

**Shot 1 (7s · Low Angle / Tilted):** Khung hình nghiêng nhẹ sát mặt đất khi Kael khuỵu xuống bên thùng container, hơi thở nặng nhọc.

**Shot 2 (8s · Long Shot – Elena):** Góc nhìn mờ dần hướng về bóng dáng Elena đứng bất động giữa làn sương trước khi màn hình tối hẳn.

**SERAPHINA (VOICEOVER):** Anh luôn muốn nắm tất cả trong tay... nhưng quên mất rằng có những thứ càng siết chặt càng dễ vỡ.

#### END_BONG_TOI_NUOT_CHUNG · ENDING 3 – Bóng Tối Nuốt Chửng *(Bad)*

*Cách đạt:* `S05` → chọn 3C (mở với mọi tổ hợp cờ) → `S06_C`. Loại theo bản gốc: Twist / Dark Ending. Kael tự tay trao ngai; bài thử của Elena bị trượt. *Gợi ý chơi lại:* từ `S05`, chọn 3A hoặc 3D khi đã đủ cờ.

**Bối cảnh & Tạo hình:** Phòng họp kín trong tòa nhà chọc trời về đêm, ánh đèn neon xanh tím hắt lên bản đồ quyền lực; trên bàn là biểu tượng gia tộc đặt cạnh bản hợp đồng mới. Seraphina khoác áo choàng đen sang trọng ngồi ở ghế chủ tọa; Kael đứng cạnh cửa kính nhìn ra thành phố.

**Shot 1 (7s · Pan – Medium Wide):** Máy lia từ khung cửa kính thành phố về phía chiếc bàn họp lớn nơi Seraphina đang ngồi.

**Shot 2 (8s · Close-up – Seraphina):** Seraphina đan hai tay vào nhau trên bàn, nhìn thẳng vào ống kính với nụ cười lạnh lùng.

**SERAPHINA:** Không ai thực sự làm chủ bóng tối cả, Kael. Chúng ta chỉ đang thay phiên nhau giữ lấy nó thôi.

---

### Ghi chú lệch chuẩn

**(a) Thay đổi so với bản gốc:**

* Thêm 2 cờ: `da_kiem_the_nho` (đặt ở 1B, cảnh `S02_B` cho thấy Kael mở thẻ) và `elena_nam_ke_hoach` (đặt ở 2A, cảnh `S04_A` cho thấy Elena đánh dấu sơ đồ và trao tai nghe). Theo yêu cầu, cờ chỉ đến từ LỰA CHỌN 1 (có kiểm thẻ của Seraphina không) và LỰA CHỌN 2 (có tin Elena không). Cờ chỉ xóa ở `S01`.
* Tách nhánh LỰA CHỌN 1: 1A/1C → `S02_A` (Seraphina cất thẻ vào dây chuyền, hẹn giờ), 1B → `S02_B` (mở thẻ). Thêm 2 cảnh.
* Tách nhánh LỰA CHỌN 2: 2A → `S04_A`, 2B → `S04_B`, 2C → `S04_C`, cùng hội tụ về `S05`. Thêm 3 cảnh.
* `S03` bản gốc (bến cảng) đổi mã thành `S05`, `S02` bản gốc đổi mã thành `S03`; số và mã lựa chọn giữ nguyên (LỰA CHỌN 1–3, 1A–3C).
* LỰA CHỌN 3: 3A khóa bằng cả hai cờ; thêm 3D (khóa bằng cờ ĐÃ KIỂM THẺ NHỚ) dẫn tới kết mới `END_LA_BAI_CHUA_LAT` (Bittersweet) để cờ thẻ nhớ có giá trị riêng khi Kael không tin Elena.
* Thêm 4 cảnh `S06_A`–`S06_D` (bản gốc: Shot 4 "Cut on Action" nối thẳng sang kết) để mỗi lựa chọn có nhịp lật bài và trả giá nhìn thấy được.
* **Twist:** Seraphina là người của Elena cài vào nhà Draven; sơ đồ sáu tay súng trong thẻ là quà Seraphina gài cho Kael; cả đêm là bài thử của Elena. Đảo ngược hai niềm tin: Seraphina (kẻ phản bội → đồng minh của vợ anh) và Elena (người vợ bị động → người đặt bàn cờ). Đảo luôn ý nghĩa lựa chọn: 2A "Anh tin em" chính là câu trả lời bài thử cần; 1B "kiểm tra" chính là thứ món quà chờ. Lộ trọn ở `S06_A` + `END_NGAI_VANG_BAT_BAI`, chỉ khi người chơi tự nhặt đủ hai cờ; lộ một nửa ở `S06_C` (Bad), chỉ gợi ở `S06_D`/`END_LA_BAI_CHUA_LAT`. Không thêm nhân vật.
* **Manh mối gài (S01–S03, có trên mọi tuyến):** (1) hình ảnh — mặt dây chuyền bạc hình vương miện của Seraphina (`S01` Shot 2) trùng mẫu khuy găng bạc của Elena (`S03` Shot 2); (2) câu nghe vô hại — Elena biết chính xác "Seraphina vừa rời khỏi khu vực phía nam" (`S03`, thoại gốc) vì Seraphina báo cho cô; (3) "em muốn một chỗ đứng thật sự" (`S01`, thoại gốc) = chỗ Elena hứa; (4) "người đàn bà ngồi trên ngai vàng... chưa chắc đã giữ được vị trí đó đến sáng mai" (`S01`, thoại gốc) = Elena đặt cược ghế của mình vào bài thử. Manh mối theo tuyến: 1B — Kael tự nói "Kẻ làm giả cẩu thả thật. Để lại cả chỗ người của mình sẽ đứng" (`S02_B`); 1C — "Một người rất hiểu anh... và rất muốn thấy anh sụp đổ" (Elena vọng lại ở `S06_A` Shot 5); `S05` Shot 2 — Seraphina liếc sang Elena một nhịp (mọi tuyến); 1A/1C — "hoặc mang theo người của anh" (`S02_A`); 2B — Elena ra lệnh "Bám theo Seraphina" (`S04_B`, thật ra là che chắn).
* **Cao trào 3 nhịp ở 2 cảnh cuối trước kết:** bị dồn = `S05` (sáu chấm laser trên ngực Kael, Seraphina ép chọn) → lật bài = nửa đầu `S06_x` (3A: sáu vị trí bị rọi, dây chuyền trùng khuy găng; 3B: Seraphina "Chưa bao giờ nhìn người cầm nó"; 3C: trang cuối trao ghế chủ tọa; 3D: gọi tên nhà Draven) → trả giá = shot cuối `S06_x`. **Lựa chọn cuối đều mất một thứ:** 3A mất quyền một mình kết thúc ván cờ (Elena giữ bản gốc, sáng hôm sau đeo nó lên cổ mình); 3B mất mạng; 3C mất ngai vàng; 3D mất Seraphina, bản gốc và thế bí mật trước nhà Draven.
* **Hậu vị của kết:** True — twist lộ trọn, thắng nhưng hiểu ra mình được thử ("Biết đâu lại là quà của em"); Bittersweet — giữ bến cảng nhưng lộ bài ("Người thắng mà lật hết bài... chỉ là người thua chậm hơn"); Bad 2 — trả giá bằng mạng (VO gốc); Bad 3 — bị lật ngược, mất ngai (thoại gốc).
* Đặt trước khi dùng: tập bản chuyển giao + dòng "Bến số 7 – 22:40 tối mai" (`S01`), mặt dây chuyền bạc (`S01`, `S02_A`, `S02_B`), khuy găng vương miện (`S03`), thư mục giả và sơ đồ sáu tay súng băng tay xám (`S02_B`), tai nghe nối với Elena (`S04_A`), khẩu súng ngắn giắt vào áo khoác (`S04_A`/`S04_B`/`S04_C`), khung ảnh cưới (`S03`).
* **Shot ngắn:** mọi shot 6–8 giây, ghi số giây trong ngoặc; các shot gốc giữ mô tả, chỉ thêm số giây; thoại dài chia theo câu sang shot liền kề (S01 lời Seraphina; S03 lời Elena; END_1 lời Elena). **Không có ngoại lệ > 8s.** Duy nhất `S05` Shot 6 (4s · Cut on Action) ngắn hơn 6s, vì là cú cắt hành động nối sang lựa chọn (giữ như bản gốc).
* Gán nhãn kết: bản gốc Good/Power → *(True)*, Tragic → *(Bad)*, Twist/Dark → *(Bad)*; loại gốc ghi trong dòng *Cách đạt*. "Nhà Draven" là tên gia tộc, tay súng không tên, không thoại.

**Sửa logic và nâng twist (vòng kiểm tra):**

* `S06_A` Shot 4: Elena không còn nhắc câu "một người rất hiểu anh" (chỉ nghe ở 1C, mà `S06_A` cần 1B); đổi sang vọng câu `S01` mọi tuyến đều nghe: "người ngồi trên ngai chưa chắc giữ được nó đến sáng... người đặt cược chiếc ghế đó là em".
* `S06_B` Shot 3 + `END_VIEN_DAN_CUOI_CUNG` Cách đạt + mục (g): bỏ "chờ hiệu tay không bao giờ tới" (hiệu tay chỉ thỏa thuận ở 2A); nay Elena đứng yên vì Kael lao lên một mình, không gọi cô — đúng mọi tuyến.
* `S06_B` Shot 2: "Anh chỉ nhìn dữ liệu" sai trên tuyến 1A/1C (chưa từng mở thẻ) → "Anh lao vào vì dữ liệu, Kael. Chưa bao giờ nhìn ra em đứng về phía ai" — đúng mọi tuyến, để lại vết twist ở kết Bad.
* `END_NGAI_VANG_BAT_BAI` Shot 4: Elena không trả dây chuyền mà đeo lên cổ mình (sát khuy găng cùng mẫu) — cái giá của 3A không bị xóa ở kết, "thưa ngài Thủ lĩnh" thành câu mỉa.
* `END_LA_BAI_CHUA_LAT` Bối cảnh + Shot 1: thẻ nhớ ở trong túi Kael (`S06_D`), nên nay là thẻ Kael đặt xuống khi về, Elena nhặt lên xem — sửa đường đi của đạo cụ.
* `S02_A` Shot 1/5: thẻ nhớ đang kẹp trên tay Seraphina (`S01` Shot 4), không nằm trên bàn; tay Kael đặt nơi tập bản chuyển giao vừa nằm.
* `S02_B` Shot 2/5: thêm "Bản sao 2/2" vào thuộc tính tệp để câu "Bản gốc vẫn nằm trong tay cô ta" có căn cứ (tuyến 1B không thấy cảnh cất thẻ vào dây chuyền).
* `S05` Shot 2: thêm manh mối mọi tuyến — Seraphina liếc sang Elena đúng một nhịp ngay trước khi ép chọn.

**(b) Bảng cờ:**

| Cờ | Đặt ở | Cảnh cho thấy | Đọc ở |
|---|---|---|---|
| `da_kiem_the_nho` · ĐÃ KIỂM THẺ NHỚ | 1B | `S02_B` | 3A, 3D |
| `elena_nam_ke_hoach` · ELENA NẮM KẾ HOẠCH | 2A | `S04_A` | 3A |

| ĐÃ KIỂM THẺ NHỚ | ELENA NẮM KẾ HOẠCH | Kết đạt được |
|---|---|---|
| 0 | 0 | `END_VIEN_DAN_CUOI_CUNG`, `END_BONG_TOI_NUOT_CHUNG` |
| 1 | 0 | `END_LA_BAI_CHUA_LAT`, `END_VIEN_DAN_CUOI_CUNG`, `END_BONG_TOI_NUOT_CHUNG` |
| 0 | 1 | `END_VIEN_DAN_CUOI_CUNG`, `END_BONG_TOI_NUOT_CHUNG` |
| 1 | 1 | cả 4 kết, gồm `END_NGAI_VANG_BAT_BAI` |

**(c) Phương án mở ở LỰA CHỌN 3 theo tổ hợp cờ:** (0,0) → 3B, 3C · (1,0) → 3B, 3C, 3D · (0,1) → 3B, 3C · (1,1) → 3A, 3B, 3C, 3D. Mọi tổ hợp có ≥ 2 phương án mở. Cả 4 tổ hợp đều đạt được (1B hoặc 1A/1C × 2A hoặc 2B/2C).

**(d) Thời lượng theo đường (cộng số giây các shot, chưa tính thời gian chọn):** mọi đường đi qua 7 cảnh. ngắn nhất ≈ 226s, trung vị ≈ 227s, dài nhất ≈ 247s (16 đường hợp lệ; cộng 17s thời gian chọn 5+6+6). **Hậu kỳ:** 12 cảnh `S..` + 4 kết = 16 hậu kỳ (≤ 20).

**(e) Lựa chọn yếu nhất:** 2B và 2C — cùng không đặt cờ, khác nhau chỉ ở thái độ Elena (`S04_B` tự đi bám Seraphina, `S04_C` đẩy khẩu súng cho Kael); 1A và 1C cũng dùng chung `S02_A`.

**(f) Giữ nguyên văn:** toàn bộ thoại và nội dung lựa chọn của bản gốc (S01, phòng làm việc, bến cảng, 3 kết), các dòng Bối cảnh, mô tả shot và Tạo hình nhân vật. Chỉ thêm câu vào dòng Bối cảnh/Shot (bản chuyển giao, dây chuyền, khuy găng, khung ảnh cưới, băng tay xám, chấm laser). Thoại dài của Seraphina (`S01`) và Elena (`S03`, `END_NGAI_VANG_BAT_BAI`) được chia theo câu sang các shot liền nhau, không đổi chữ. Một sửa câu: `S05` Shot 5 "đẩy cao trào trước thời gian đếm ngược" → "trước khi hiện lựa chọn" (quy tắc cấm đồng hồ đếm ngược; thời gian chọn 5/6/6 giây vẫn giữ). Nhãn sơ đồ 1A–3C giữ đúng nhãn ngắn của bản 1:1, chỉ thêm phần ghi cờ.

**(g) Lỗ hổng của bản 1:1 và cách sửa:**

* *Lựa chọn 1–2 hội tụ, không đổi gì:* nay mỗi lựa chọn rẽ sang cảnh riêng và 1B/2A đặt cờ đọc ở LỰA CHỌN 3.
* *Lựa chọn 3 không phụ thuộc gì:* 3A cần cả hai cờ, 3D cần cờ thẻ nhớ.
* *Elena có phải vợ Kael:* có — Seraphina nói "gia tộc bên vợ anh", khung ảnh cưới ở `S03`, ghi rõ ở Tuyến nhân vật.
* *Nhóm tay súng lạ mặt là ai:* sáu tay súng thuê của nhà Draven, đeo băng tay xám; lộ ra trong thẻ nhớ (`S02_B`) và bị gọi tên ở `S06_D`. Seraphina được nhà Draven thuê nhưng là người của Elena (twist).
* *Lực lượng của Elena ở bến cảng:* 2A — theo kế hoạch (`S04_A`); 2B — tai mắt bám theo Seraphina (`S04_B`); 2C — cô tự tuyên bố sẽ có mặt (`S04_C`). Đúng trên mọi tuyến vào `S05`.
* *Mốc giờ 23:30 → 01:15 → 22:40:* bến cảng là 22:40 **đêm hôm sau**, giờ hẹn in trên bản chuyển giao ngay ở `S01`; `S02_B` 00:40 nằm giữa. Câu 2C "đêm nay" nói lúc 01:15 hiểu là đêm sắp tới.
* *"Seraphina vừa rời khỏi khu vực phía nam... mang theo thứ ai cũng muốn có":* đúng trên mọi tuyến — cô mang tập bản chuyển giao và dây chuyền chứa dữ liệu gốc; trên tuyến 1B Kael chỉ giữ một bản sao. Elena biết vì Seraphina báo cho cô (manh mối).
* *Khẩu súng ở `S02` không được dùng:* Kael giắt nó vào áo khoác ở cuối `S04_A`/`S04_B`/`S04_C`, rút ra ở 3B (`S06_B`).
* *"Đoạt lại dữ liệu" (3B) không rõ dữ liệu nào:* dữ liệu gốc trong mặt dây chuyền của Seraphina.
* *ENDING 2 không có cảnh trúng đạn, có giọng Seraphina dù cô không trong cảnh:* `S06_B` cho thấy tay súng băng tay xám bắn và Seraphina cúi sát ống kính nói câu bị gió nuốt; VOICEOVER ở kết là câu đó vang lại. Elena "đứng lặng lẽ" vì Kael lao lên một mình, không gọi cô (đúng cả khi không đi 2A).
* *Twist ENDING 3 không có chuẩn bị:* `S06_C` cho thấy dòng chữ nhỏ "kèm quyền chủ tọa gia tộc Vespera" dưới chữ ký.
* *Đếm ngược ở bến cảng:* bỏ (xem f).

**Chưa chắc / điểm lệch:** 3B và 3C mở với mọi tổ hợp cờ (chỉ 3A, 3D đọc cờ). Mỗi cờ chỉ có một mã đặt (1B, 2A) theo yêu cầu, nên kết True cần đúng tổ hợp 1B + 2A + 3A. Thị trường/tiền tệ là đề xuất.

# KỊCH BẢN PHÂN NHÁNH — ĐÈN LỒNG TÀN TRONG ĐÊM LỆNH (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `den_long_tan_trong_dem_lenh.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Cổ trang Đông Á hư cấu (phủ đệ triều đình), tên nhân vật tiếng Việt · tiền lượng bạc (không xuất hiện trong truyện; bản gốc chưa ghi thị trường) |
| Thể loại · cơ chế | Cổ trang – Sinh tử cách biệt – Yêu sâu đậm & hy sinh/bảo toàn – Twist người giữ lệnh bài · Trước canh năm, sắc lệnh buộc người có tên khắc trên lệnh bài uống chén độc; Lục Diên lén sửa tên trên lệnh bài từ Vân Khê sang mình để giữ mạng cho cô, còn Vân Khê chọn thu chứng cứ nào trước khi trời sáng và quyết định bỏ chạy, ở lại cùng chết hay đứng ra vạch mặt kẻ dựng ván cờ |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Hành lang điện cổ lúc nửa đêm (cột gỗ, đèn lồng, bàn nhỏ đặt mật thư, ngọc bội, lệnh bài và chén; dùng cho S01–S03, S04_B) · B: Bậc thềm hành lang / sân phủ / cửa hông lúc rạng sáng (S04_A, S04_C, S05, S06_A, S06_B, S07_TRUE, S07_BS, S07_BAD) |
| Nhân vật | `van_khe` Vân Khê (cổ phục ngọc bích/trắng ngà, áo choàng lụa sẫm, trâm cài đơn giản) · `luc_dien` Lục Diên (võ quan/thị vệ, đen – xám khói thêu chỉ bạc) · `han_do_doc` Hàn Đô Đốc (kẻ ra lệnh / cấp trên; áo bào tím sẫm thêu kim tuyến, mũ quan; lộ diện ở S04_A, S05, S06_B, S07_TRUE, S07_BAD; được nhắc tên từ S02_C) · quan ngự sử tuần sát (vai phụ không tên, xuất hiện ở S07_TRUE, S07_BAD và giọng đọc án ở S07_BS) |
| Cờ | `dau_an_la=true` · **DẤU ẤN LẠ** · đặt ở 1B, đọc ở 4A và 5A · gợi ý khóa: "Em chưa phát hiện dấu ấn lạ trên mật thư" / "You have not found the foreign seal on the letter" · `giu_the_bai=true` · **THẺ BÀI** · đặt ở 2A, đọc ở 4A và 5A · gợi ý khóa: "Em chưa cầm theo thẻ bài đã bị tráo" / "You are not carrying the swapped token" |
| Cờ là gì? | **DẤU ẤN LẠ**: Vân Khê đã nhận ra con dấu mực đỏ ngả nâu lệch trên mật thư — dấu riêng của phủ Hàn Đô Đốc. **THẺ BÀI**: chiếc lệnh bài đã bị sửa tên, mặt sau còn số hiệu của phủ Hàn; Vân Khê đang cầm nó trong tay. Có cả hai thì mới đủ chứng cứ để vạch mặt kẻ ra lệnh trước quan ngự sử |
| Kết cục | `END_BINH_MINH_CUNG_SONG` (True, cần cả hai cờ, chọn 4A hoặc 5A) · `END_SONG_TIEP_VIET_SU_THAT` (Bittersweet, chọn 4B hoặc 5C) · `END_SINH_TU_KHONG_ROI` (Bad / bi tráng, chọn 4C hoặc 5B) |

**Mở đầu / Tóm tắt:** Tại hành lang điện cổ phủ sương đêm, Vân Khê — người hầu cận thân tín — và vị thị vệ lạnh lùng nhưng thâm tình Lục Diên đứng trước giờ thi hành sắc lệnh liên quan tới một mật thư hoàng tộc bị đánh tráo: canh năm, người có tên khắc trên lệnh bài phải uống chén độc, và quan ngự sử sẽ đến chứng kiến. Lục Diên lặng lẽ đứng ra nhận phần nặng nhất để giữ mạng cho Vân Khê, còn Vân Khê quyết không trốn chạy mà tìm cách lật lại hồ sơ trước khi rạng sáng điểm.

**Twist cốt lõi:** Kẻ đứng sau việc tráo mật thư không phải Vân Khê cũng không phải Lục Diên — chính Hàn Đô Đốc, người ra lệnh trực tiếp, đã dựng ván cờ sinh tử để ép Lục Diên giao nộp ngọc bội ấn tín; hơn thế, Lục Diên đã lén sửa tên trên lệnh bài từ đêm trước để nếu một trong hai người phải gục ngã thì người còn lại vẫn sống và mang theo sự thật đi tiếp.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Hành lang điện cổ nửa đêm: sắc lệnh hạ · Lục Diên nhận hết tội"] --> C1{"LỰA CHỌN 1: Giữ tay hay dò mật thư?"}
    C1 -->|"1A · Giữ chặt tay Lục Diên và đòi cùng gánh"| S2A["S02_A · A: Vân Khê cầm ngọc bội · ánh mắt anh chùng xuống thương xót"]
    C1 -->|"1B · Dò tìm kẽ hở trong mật thư (đặt cờ DẤU ẤN LẠ: thấy con dấu lệch trên thư)"| S2B["S02_B · A: Vân Khê chỉ ra dấu ấn lạ · Lục Diên khựng lại"]
    S2A --> S2C
    S2B --> S2C
    S2C["S02_C · A: thị vệ tuần đêm · Lục Diên hẹn trình ngọc bội canh năm"] --> S3
    S3["S03 · A · Bàn mật thư: lệnh bài đã bị tráo từ trước · Lục Diên sắp đặt đường lui"] --> C2{"LỰA CHỌN 2: Phá sắp đặt hay ở bên anh?"}
    C2 -->|"2A · Cầm thẻ bài ra bậc thềm tự đối diện kẻ ra lệnh (đặt cờ THẺ BÀI: đang cầm lệnh bài tráo)"| S4A["S04_A · B: bậc thềm rạng sáng · Hàn Đô Đốc nhận ra thẻ bài trong tay Vân Khê"]
    C2 -->|"2B · Ở bên Lục Diên, hỏi rõ ai cài bẫy"| S4B["S04_B · A: Lục Diên nói ra tên kẻ ra lệnh · lệnh bài về lại đai lưng anh"]
    S4A --> S4C
    S4B --> S4C
    S4C["S04_C · B: thị nô bưng chén qua sân · ánh đuốc ngự sử ngoài cổng"] --> S5
    S5["S05 · B · TWIST: Hàn Đô Đốc dựng ván cờ · Lục Diên đổi phần độc, lệnh bài"] --> C3{"LỰA CHỌN 3: Sống tiếp hay ở lại?"}
    C3 -->|"3A · Nhận chứng cứ, sống để phơi bày sự thật"| S6A["S06_A · B: cửa hông sân phủ · ngọc bội thông hành · trống canh bốn"]
    C3 -->|"3B · Nắm tay Lục Diên, không rời ranh giới sinh tử"| S6B["S06_B · B: bậc thềm · lính của Hàn bưng chén độc tới"]
    S6A --> C4{"LỰA CHỌN 4: Trước canh năm, Vân Khê làm gì?"}
    S6B --> C5{"LỰA CHỌN 5: Trước canh năm, Vân Khê làm gì?"}
    C4 -->|"4A · Quay lại sân, giơ thẻ bài và mật thư tố Hàn trước ngự sử (cần cờ DẤU ẤN LẠ: đi 1B và cờ THẺ BÀI: đi 2A)"| L1
    C4 -->|"4B · Theo kế của Lục Diên, rời phủ bằng cửa hông mang chứng cứ đi"| L2
    C4 -->|"4C · Bỏ lại chứng cứ, quay về nắm tay Lục Diên"| L3
    C5 -->|"5A · Giơ thẻ bài và mật thư tố Hàn trước ngự sử (cần cờ DẤU ẤN LẠ: đi 1B và cờ THẺ BÀI: đi 2A)"| L1
    C5 -->|"5B · Cùng Lục Diên nhận án, giữ trọn lời thề"| L3
    C5 -->|"5C · Nuốt nước mắt buông tay, nhận chứng cứ rồi rời đi"| L2
    L1["S07_TRUE · B: sân phủ · giơ thẻ bài và mật thư trước ngự sử"] --> E1(["ENDING 1 · Bình Minh Cùng Sống"])
    L2["S07_BS · B: cửa hông · Vân Khê bước qua ngưỡng cửa"] --> E2(["ENDING 2 · Sống Tiếp Viết Sự Thật"])
    L3["S07_BAD · B: sân phủ · hai người cùng đứng trước chén độc"] --> E3(["ENDING 3 · Sinh Tử Không Rời"])
```

### Tuyến nhân vật

* **Vân Khê:** Cổ phục thanh nhã tông ngọc bích/trắng ngà pha áo choàng lụa sẫm màu, trâm cài tóc đơn giản, ánh mắt ban đầu lo âu, run rẩy trước sắc lệnh sinh tử nhưng ánh nhìn hướng về Lục Diên luôn chứa đầy sự gắn bó và quyết tâm; khi sự thật vỡ òa, ánh mắt cô bừng lên sự xót xa lẫn kiên định.

* **Lục Diên:** Cổ phục võ quan/thị vệ sắc đen – xám khói thêu chỉ bạc trầm, đai lưng da/kim loại sẫm, dáng đứng thẳng tắp, trầm mặc và uy nghiêm, ánh nhìn khi hướng về Vân Khê luôn dịu xuống đầy trân trọng dù biết ranh giới sinh tử đang đến gần.

* **Hàn Đô Đốc:** Áo bào tím sẫm thêu kim tuyến, mũ quan, dáng đi chậm rãi, giọng khàn ôn tồn; nụ cười luôn dừng ở khóe môi, không lên tới mắt.

---

### S01 · Hành lang điện cổ lúc nửa đêm — Sắc lệnh và lằn ranh sinh tử

**Bối cảnh & neo không gian:** Hành lang gỗ cổ kiểu cung đình/phủ đệ có cột son/gỗ sẫm màu, đèn lồng giấy vàng ấm treo dọc hành lang, bàn nhỏ đặt mật thư, ngọc bội, một chiếc lệnh bài (thẻ bài) bằng đồng và một chén sứ đậy nắp; cửa gỗ lớn mở ra sân phủ đẫm sương đêm.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng trầm hòa sắc sương đêm xanh lạnh ngoài sân phủ; tông đen cổ phục – vàng đèn lồng – xanh sương tạo không khí trang nghiêm, bi tráng và căng thẳng.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Sương đêm phủ kín sân điện; Vân Khê đứng gần bàn nhỏ trên hành lang, Lục Diên đứng cạnh cột gỗ đối diện với thần thái trầm mặc.

**Shot 2 · Trung cảnh:** Ánh đèn lồng lay nhẹ trong gió đêm; Vân Khê nắm chặt tay áo lụa, ánh mắt nhìn Lục Diên đầy lo sợ cho số phận cả hai. Nơi chân cột, tiếng mõ canh ba vang xa.

**Shot 3 · Cận cảnh:** Chiếc ngọc bội, mật thư và lệnh bài đặt trên bàn gỗ nhỏ — vật chứng gắn liền với sắc lệnh: canh năm, người có tên khắc trên lệnh bài uống chén độc trước mặt quan ngự sử.

**Shot 4 · Cận mặt & thoại:**

**Vân Khê (giọng run nhẹ nhưng kiên định):** "Lệnh bài đã hạ... chàng định để bản thân gánh hết tội danh này sao?"

**Lục Diên:** "Chỉ cần nàng được bình yên bước qua rạng sáng, ta có ngã xuống cũng không hối tiếc."

**[LỰA CHỌN 1: Giữ tay hay dò mật thư?]**

* **1A** · Giữ chặt tay Lục Diên và đòi cùng gánh: Vân Khê bước tới cầm lấy ngọc bội trên bàn, không chấp nhận để Lục Diên tự nhận phần chết về mình → `S02_A`

* **1B** · Dò tìm kẽ hở trong mật thư: Vân Khê mở lại mật thư trên bàn, bình tĩnh tìm dấu vết của kẻ đã tráo đổi nội dung → `S02_B` (đặt cờ `dau_an_la`)

### S02_A · Giữ chặt tay — Hành lang điện cổ

**Bối cảnh & neo không gian:** Vẫn tại hành lang điện cổ, Vân Khê đứng sát bên Lục Diên, một tay giữ cổ tay anh, tay kia nắm ngọc bội.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng ấm hắt bóng hai người chồng lên cột gỗ.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Vân Khê giữ chặt tay Lục Diên, không buông; ngọc bội trong tay cô còn hơi ấm từ đai lưng anh, nơi anh giấu nó suốt ba ngày trước khi đặt lên bàn đêm nay.

**Shot 2 · Cận cảnh:** Ánh mắt anh chùng xuống vì thương xót khi thấy cô cố chấp giữ lấy ranh giới sinh tử.

**Shot 3 · Cận mặt & thoại:**

**Vân Khê:** "Chàng đã giấu ngọc bội này ba ngày nay, không cho ai thấy. Vì sao?"

**Lục Diên:** "Vì có người muốn nó hơn muốn mạng ta."

### S02_B · Dò mật thư — Hành lang điện cổ

**Bối cảnh & neo không gian:** Vẫn tại hành lang điện cổ, bàn nhỏ với mật thư mở ra dưới ánh đèn lồng; Lục Diên đứng sau vai cô.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng rọi nghiêng làm nổi những vệt mực trên giấy.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Vân Khê mở lại mật thư, bình tĩnh dò từng dòng.

**Shot 2 · Cận cảnh:** Nét bút trong thư giống hệt nét bút của Lục Diên, nhưng góc dưới có một con dấu mực đỏ ngả nâu đóng lệch, không phải dấu của đơn vị anh.

**Shot 3 · Cận mặt & thoại:**

**Vân Khê:** "Con dấu này không phải dấu của chàng. Ai đã đóng nó?"

Lục Diên khựng lại khi nhận ra cô đã chạm tới phần sự thật anh giấu kín; anh không trả lời, chỉ nhìn ra sân phủ.

### S02_C · Thị vệ tuần đêm — Hành lang điện cổ (cảnh chung)

**Bối cảnh & neo không gian:** Hành lang điện cổ, đèn lồng lay trong gió; từ ngoài sân phủ, một thị vệ mang đèn tuần đêm bước lên bậc; Lục Diên đứng chắn trước bàn nhỏ để che ngọc bội và mật thư; Vân Khê đứng sau anh.

**Ánh sáng & màu sắc:** Đèn lồng vàng trầm, sương đêm xanh lạnh ngoài sân; bóng người tuần dài hắt lên cột gỗ.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thị vệ tuần đêm dừng ở bậc thềm, ánh đèn quét nhẹ qua mặt Lục Diên.

**Shot 2 · Cận cảnh:** Vân Khê kéo vạt áo choàng phủ lên mật thư; ngọc bội đã nằm gọn trong lòng bàn tay Lục Diên.

**Shot 3 · Cận mặt & thoại:**

**Thị vệ tuần đêm:** "Hàn Đô Đốc dặn: canh ba rồi, ai giữ ngọc bội hay lệnh bài phải trình ngay."

**Lục Diên:** "Báo với Đô Đốc, đến canh năm ta sẽ trình."

Thị vệ cúi đầu lui đi, tiếng giáp xa dần ngoài sân.

### S03 · Bên bàn mật thư giữa sương đêm — Khi sự thật về tráo đổi lộ diện

**Bối cảnh & neo không gian:** Giữ nguyên bàn nhỏ đặt mật thư, ngọc bội, lệnh bài đồng và chén sứ đậy nắp; cột gỗ sẫm màu, đèn lồng vàng ấm và sân phủ sương đêm phía sau.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng ấm chiếu rõ sự đối đầu giữa lòng trung thành, tình cảm sâu đậm và sắc lệnh lạnh lẽo.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Lục Diên bước tới gần bàn nhỏ, che chắn cho Vân Khê khi ánh đèn tuần tra lướt qua ngoài sân.

**Shot 2 · Cận cảnh:** Vân Khê lật mặt chiếc lệnh bài: tên khắc là Lục Diên, nét khắc mới và bóng hơn nét xung quanh; phía dưới vết mài còn lờ mờ tên cô, và số hiệu của phủ Hàn vẫn nằm nguyên ở mặt sau.

**Shot 3 · Trung cảnh:** Lục Diên khẽ nhắm mắt một nhịp, ánh nhìn dành cho Vân Khê vừa dịu dàng vừa chất chứa nỗi đau của kẻ đã sắp đặt đường lui cho người yêu.

**Shot 4 · Cận mặt & thoại:**

**Vân Khê:** "Chàng đã tráo thẻ bài từ trước... để người phải nhận phần nguy hiểm là chàng sao?"

**Lục Diên:** "Ta chỉ làm điều duy nhất khiến ta có thể yên lòng khi nhìn nàng sống tiếp."

Tiếng trống canh bốn vang ngoài sân phủ; chỉ còn một canh.

**[LỰA CHỌN 2: Phá sắp đặt hay ở bên anh?]**

* **2A** · Phá vỡ sắp đặt của Lục Diên: Vân Khê cầm lấy thẻ bài, bước ra bậc thềm sân phủ để tự mình đối diện kẻ ra lệnh → `S04_A` (đặt cờ `giu_the_bai`)

* **2B** · Giữ trọn lời hứa bên Lục Diên: Vân Khê đứng sát bên anh, hỏi rõ ai mới là người đã cài bẫy hai người vào ván cờ này → `S04_B`

### S04_A · Một mình ra bậc thềm — Bậc thềm hành lang, rạng sáng

**Bối cảnh & neo không gian:** Bậc thềm gỗ đá của hành lang điện cổ nhìn ra sân phủ rộng khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh sương sớm và cửa điện mở hé phía sau; giữa sân, một người áo tím sẫm đứng quay lưng.

**Ánh sáng & màu sắc:** Ánh rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, bóng người áo tím đổ dài trên nền đá.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Vân Khê bước ra bậc thềm một mình, siết chặt chiếc lệnh bài trong lòng bàn tay; Lục Diên chưa kịp theo.

**Shot 2 · Cận cảnh:** Người áo tím quay lại: Hàn Đô Đốc, ánh nhìn dừng ngay vào tay cô, nụ cười không chạm tới mắt.

**Shot 3 · Cận mặt & thoại:**

**Hàn Đô Đốc:** "Lệnh bài của nàng vốn không nằm ở tay ai khác. Ai đã đổi nó?"

**Vân Khê:** "Nó khắc số hiệu của phủ ngài. Ngài rõ hơn tôi."

### S04_B · Lời khai bên hành lang — Hành lang điện cổ

**Bối cảnh & neo không gian:** Vẫn tại hành lang điện cổ, hai người đứng sát bên bàn nhỏ; lệnh bài đồng nằm giữa mật thư và ngọc bội trên bàn.

**Ánh sáng & màu sắc:** Ánh đèn lồng lay yếu hơn vì gió sớm, những chiếc đèn đầu hành lang đã tắt dần.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Vân Khê đứng sát Lục Diên, hỏi rõ ai đã dựng ván cờ này.

**Shot 2 · Cận cảnh:** Lục Diên cầm lệnh bài đặt vào lòng bàn tay cô, khép các ngón tay cô lại một nhịp; rồi nhẹ nhàng lấy lại, cài vào đai lưng vì Hàn Đô Đốc sẽ đòi nó.

**Shot 3 · Cận mặt & thoại:**

**Lục Diên:** "Hàn Đô Đốc. Ông ta cần ngọc bội ấn tín của ta để mở kho quân phù. Ta không giao, nên ông ta dựng ra mật thư giả, bắt người ta yêu phải chịu án."

**Vân Khê:** "Vậy thì để thiếp đứng cạnh chàng, đến cùng."

Hai người bước ra bậc thềm khi ngoài sân tiếng bước chân đã tới gần.

### S04_C · Chén sứ qua sân — Bậc thềm hành lang, sau tiếng trống canh bốn (cảnh chung)

**Bối cảnh & neo không gian:** Bậc thềm hành lang nhìn ra sân phủ; Vân Khê và Lục Diên đứng sát nhau (ở đường 2A, Lục Diên vừa bước vội ra bên cô, Hàn Đô Đốc lùi về giữa sân), mật thư gấp trong tay áo Vân Khê; một thị nô bưng khay chén sứ đậy nắp đi ngang sân về phía hành lang; xa xa cổng phủ có ánh đuốc của đoàn ngự sử.

**Ánh sáng & màu sắc:** Sương sớm xanh bạc, ánh đuốc cam xa xa; đèn lồng hành lang đang lụi dần.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thị nô bưng khay, bước chậm giữa hai hàng thị vệ; nắp chén khẽ gõ vào khay theo nhịp chân.

**Shot 2 · Cận cảnh:** Vân Khê nhìn khay rồi nhìn Lục Diên, tay siết chặt hơn quanh mật thư trong tay áo.

**Shot 3 · Cận mặt & thoại:**

**Vân Khê:** "Còn bao lâu nữa?"

**Lục Diên:** "Đến khi ánh đuốc ngoài cổng vào tới sân."

### S05 · TWIST KẺ RA LỆNH & RANH GIỚI SINH TỬ — Bậc thềm hành lang nhìn ra sân phủ lúc rạng sáng

**Bối cảnh & neo không gian:** Bậc thềm gỗ đá của hành lang điện cổ nhìn ra sân phủ rộng khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh sương sớm và cửa điện mở hé phía sau; Hàn Đô Đốc đứng giữa sân với hai thị vệ; một thị nô bưng khay có chén sứ đậy nắp; lệnh bài nằm trong tay Vân Khê nếu cô đã đi 2A, còn không thì ở đai lưng Lục Diên.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm bật lên cú bẻ lái khi kẻ chủ mưu lộ diện và lằn ranh sống – chết được phơi bày.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Vân Khê và Lục Diên đứng trên bậc thềm khi sắc lệnh cuối cùng vang lên giữa sân phủ mờ sương: Hàn Đô Đốc đọc to, giọng ôn tồn.

**Shot 2 · Cận cảnh:** Lục Diên nói rõ chính Hàn Đô Đốc dựng màn tráo thư để thâu tóm quyền lực, còn anh đã đổi tên trên lệnh bài để giữ mạng cho Vân Khê; nếu đã dò mật thư ở 1B, cô nhận ra con dấu lệch trên thư trùng với dấu trên sắc lệnh Hàn đang đọc, còn không thì cô chỉ có lời anh.

**Shot 3 · Cận mặt & thoại:**

**Vân Khê (giọng nghẹn ngào, xót xa):** "Hóa ra tất cả chỉ là một ván cờ... mà chàng lấy tính mạng mình làm quân thí để đổi lấy bình yên cho thiếp!"

**Lục Diên (giọng trầm ấm, kiên định):** "Sống tiếp cho tốt, Vân Khê... phần còn lại của đêm nay, cứ để ta gánh."

**Shot 4 · Lia máy ngang:** Lục Diên bước lên một nhịp chắn trước gió sớm, ánh mắt nhìn Vân Khê đầy yêu thương trước khi ranh giới sinh tử khép lại. Chân trời đã ửng sáng; quan ngự sử sắp tới.

**[LỰA CHỌN 3: Sống tiếp hay ở lại?]**

* **3A** · Chọn giữ mạng sống và mang sự thật đi tiếp: Vân Khê nuốt nước mắt, nhận lấy chứng cứ và lời gửi gắm của Lục Diên để sống sót phơi bày sự thật → `S06_A`

* **3B** · Không chịu tách rời dù nghịch cảnh: Vân Khê bước sát lại nắm chặt tay Lục Diên, thà cùng đứng ở ranh giới sinh tử chứ không rời xa người thương → `S06_B`

### S06_A · Cửa hông sân phủ — Bậc thềm hành lang, sát canh năm

**Bối cảnh & neo không gian:** Cửa hông bằng gỗ nhỏ ở góc sân phủ, dưới mái hiên tối; xa xa phía sau, ánh đèn lồng cuối cùng sắp tắt.

**Ánh sáng & màu sắc:** Ánh sáng xanh bạc mỏng manh, hơi thở thành khói trắng trong lạnh sớm.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Lúc Hàn Đô Đốc quay ra cổng nghênh ngự sử, Lục Diên dẫn Vân Khê tới cửa hông, đặt ngọc bội vào tay cô làm lệnh thông hành, kèm một gói nhỏ bọc vải chứa chứng cứ anh đã giữ.

**Shot 2 · Cận cảnh:** Tay cô run khi nắm ngọc bội còn ấm. Tiếng trống canh bốn đã tắt từ lâu, chỉ còn nhịp thở chờ canh năm.

**Shot 3 · Cận mặt & thoại:**

**Lục Diên:** "Đi qua cánh cửa này là nàng sống. Đừng ngoái đầu."

Vân Khê đứng bất động, tay cầm ngọc bội, chân chưa nhấc.

**[LỰA CHỌN 4: Trước canh năm, Vân Khê làm gì?]**

* **4A** · Quay lại sân, giơ thẻ bài và mật thư tố Hàn Đô Đốc trước quan ngự sử (cần cờ DẤU ẤN LẠ: đi 1B và cờ THẺ BÀI: đi 2A) → `S07_TRUE`
  * locked: "Chưa đủ chứng cứ để tố Hàn Đô Đốc: cần cả dấu ấn lạ trên mật thư lẫn thẻ bài đã tráo."

* **4B** · Theo kế của Lục Diên, rời phủ bằng cửa hông mang chứng cứ đi → `S07_BS`

* **4C** · Bỏ lại chứng cứ, quay về nắm tay Lục Diên → `S07_BAD`

### S06_B · Chén độc trên bậc thềm — Bậc thềm hành lang, sát canh năm

**Bối cảnh & neo không gian:** Bậc thềm gỗ đá nhìn ra sân phủ, hai người đứng sát nhau; thị nô bưng khay chén sứ đậy nắp lên từng bậc, Hàn Đô Đốc theo sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh bạc nhạt dần thành vàng nhạt của trời hửng; đèn lồng đầu hành lang đã tàn.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thị nô đặt khay trước Lục Diên, mở nắp: hơi nóng bốc lên từ chén độc. Hàn Đô Đốc mỉm cười đứng sau, hỏi ngọc bội.

**Shot 2 · Cận cảnh:** Tay Vân Khê trong tay Lục Diên không buông; khay chén sứ dừng ngay trước ngực anh.

**Shot 3 · Cận mặt & thoại:**

**Hàn Đô Đốc:** "Giao ngọc bội ra, chén này sẽ không phải uống."

**Lục Diên:** "Đã nói không giao thì không giao."

Quan ngự sử đã bước vào cổng phủ, đám thị vệ lặng người tránh đường.

**[LỰA CHỌN 5: Trước canh năm, Vân Khê làm gì?]**

* **5A** · Giơ thẻ bài và mật thư tố Hàn Đô Đốc trước quan ngự sử (cần cờ DẤU ẤN LẠ: đi 1B và cờ THẺ BÀI: đi 2A) → `S07_TRUE`
  * locked: "Chưa đủ chứng cứ để tố Hàn Đô Đốc: cần cả dấu ấn lạ trên mật thư lẫn thẻ bài đã tráo."

* **5B** · Cùng Lục Diên nhận án, giữ trọn lời thề → `S07_BAD`

* **5C** · Nuốt nước mắt buông tay, nhận chứng cứ rồi rời đi → `S07_BS`

### S07_TRUE · Phơi bày trước ngự sử — Sân phủ lúc rạng sáng

**Bối cảnh & neo không gian:** Sân phủ rộng khi ánh đuốc của đoàn ngự sử đã vào tới giữa sân; Hàn Đô Đốc đứng cạnh thị nô bưng chén; Vân Khê đứng trước ngự sử, tay giơ lệnh bài và mật thư; Lục Diên đứng bên bậc thềm giữa hai thị vệ (ở đường 4A, anh vừa chạy theo cô ra sân).

**Ánh sáng & màu sắc:** Ánh bình minh chiếu từ mái hiên xuống nền đá, ánh đuốc nhạt dần; tông xanh bạc – vàng nhạt.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Vân Khê bước thẳng giữa sân, giơ mật thư có con dấu lệch và lệnh bài có số hiệu phủ Hàn.

**Shot 2 · Cận cảnh:** Ngự sử so con dấu trên mật thư với con dấu trong tay áo Hàn Đô Đốc: hai dấu khớp nhau.

**Shot 3 · Cận mặt & thoại:**

**Vân Khê:** "Lệnh bài này khắc số hiệu phủ ngài, mật thư mang dấu của ngài. Người phải uống chén này là ai?"

**Quan ngự sử:** "Áp giải Hàn Đô Đốc. Chén độc, đổ đi."

### S07_BS · Đi qua cánh cửa — Cửa hông sân phủ, rạng sáng

**Bối cảnh & neo không gian:** Dù từ cửa hông (4B) hay từ bậc thềm (5C, khi Lục Diên vừa dúi ngọc bội và gói chứng cứ vào tay cô rồi đẩy cô về phía cửa hông lúc thị vệ tránh đường cho ngự sử), Vân Khê đang cầm ngọc bội và gói chứng cứ. Cửa hông bằng gỗ nhỏ ở góc sân phủ dưới mái hiên tối; phía sau xa xa là bậc thềm với bóng Lục Diên đang bước ra sân.

**Ánh sáng & màu sắc:** Ánh sáng xanh bạc mỏng, hơi thở thành khói trắng; tiếng trống canh năm vang ở xa.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Vân Khê đặt tay lên cánh cửa, nghe tiếng ngự sử đọc án ngoài sân.

**Shot 2 · Cận cảnh:** Cô nhấc chân qua ngưỡng cửa, ngọc bội siết trong tay; nước mắt rơi xuống nền đá.

**Shot 3 · Cận mặt & thoại:**

**Lời dẫn (VO):** "Chàng bảo tôi đừng ngoái đầu. Tôi chỉ ngoái đúng một lần."

Trên bậc thềm, Lục Diên nhìn theo bóng cô, rồi quay lại nhận án.

### S07_BAD · Án chén độc — Sân phủ lúc canh năm

**Bối cảnh & neo không gian:** Sân phủ khi đoàn ngự sử đã vào; Vân Khê và Lục Diên đứng sát nhau trước khay chén sứ đậy nắp; Hàn Đô Đốc đứng ở một bên với nụ cười lạnh.

**Ánh sáng & màu sắc:** Ánh rạng đông lạnh, nắp chén hắt một đốm sáng nhỏ lên mặt Lục Diên.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Ngự sử đọc án, thị nô mở nắp chén; hơi nóng bốc lên trong gió sớm.

**Shot 2 · Cận cảnh:** Hai bàn tay vẫn đan vào nhau, ngón cái Vân Khê khẽ vuốt lên mu bàn tay anh.

**Shot 3 · Cận mặt & thoại:**

**Quan ngự sử:** "Người có tên khắc trên lệnh bài, uống."

**Vân Khê:** "Thiếp uống cùng chàng."

### CÁC KẾT CỤC

#### END_BINH_MINH_CUNG_SONG · ENDING 1 – Bình Minh Cùng Sống *(True)*
Qua `S07_TRUE`, đến từ 4A hoặc 5A, cần cả `dau_an_la` (1B) và `giu_the_bai` (2A). Vân Khê giơ thẻ bài khắc số hiệu phủ Hàn và mật thư mang con dấu lệch ngay trước mặt quan ngự sử vừa bước vào sân. Hàn Đô Đốc bị áp giải; chén độc bị đổ xuống nền đá. Lục Diên được minh oan, vì ngự sử thấy chính anh đã giữ nguyên chứng cứ.

**Vân Khê:** "Thiếp nói sẽ sống để sự thật được phơi bày. Không ngờ lại được phơi bày cùng chàng."

**Lục Diên:** "Có nàng đứng đó, sao ta nỡ gục."

**Lời dẫn (VO / Dòng kết):** "Có những đêm tưởng chừng không qua nổi, chỉ cần hai người cùng không chịu buông, trời vẫn sẽ sáng."

*Chơi lại:* từ `S01` chọn 1B rồi 2A để đủ hai cờ; hoặc thử 4B/5C/4C/5B để xem hai kết còn lại.

#### END_SONG_TIEP_VIET_SU_THAT · ENDING 2 – Sống Tiếp Viết Sự Thật *(Bittersweet)*
Qua `S07_BS`, đến từ 4B hoặc 5C, với bất kỳ tổ hợp cờ nào. Vân Khê rời phủ bằng cửa hông mang chứng cứ và ngọc bội; phía sau lưng cô, Lục Diên bước ra sân nhận án một mình. Cô sống, và bắt đầu hành trình đưa sự thật lên kinh dưới ánh sáng.

**Vân Khê:** "Thiếp sẽ sống... để từng lời chàng từng giữ kín được phơi bày dưới ánh sáng."

**Lục Diên:** "Vậy là ta đã không chọn sai."

**Lời dẫn (VO / Dòng kết):** "Có những sự cách biệt không xóa nhòa được tình yêu, mà biến nỗi đau thành ngọn lửa giữ cho người ở lại đủ mạnh mẽ để bước tiếp."

*Chơi lại:* từ `S05`, chọn lại LỰA CHỌN 3 rồi LỰA CHỌN 4 hoặc 5; hoặc từ `S01` để gom đủ cờ rồi chọn 4A/5A.

#### END_SINH_TU_KHONG_ROI · ENDING 3 – Sinh Tử Không Rời *(Bad, bi tráng)*
Qua `S07_BAD`, đến từ 4C hoặc 5B, với bất kỳ tổ hợp cờ nào. Vân Khê chọn ở lại, không dùng chứng cứ và không rời nửa bước; hai người cùng nhận án trước mặt quan ngự sử, trong khi Hàn Đô Đốc thu lấy ngọc bội và mật thư giả giữ nguyên là sự thật. Lời thề được giữ trọn đến hơi thở cuối cùng.

**Vân Khê:** "Nếu ranh giới này không thể bước qua... thì thiếp chọn ở lại cùng chàng."

**Lục Diên:** "Một đời này, có nàng đi cùng cũng đã đủ."

**Lời dẫn (VO / Dòng kết):** "Giữa ranh giới sinh tử của chốn cung đình lạnh lẽo, họ chọn giữ trọn lời thề đến hơi thở cuối cùng."

*Chơi lại:* từ `S06_A`/`S06_B`, hoặc từ `S05` chọn lại LỰA CHỌN 3.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Chọn 1 và 2 giờ đổi cảnh thật: 1A/1B → `S02_A`/`S02_B` (giữ tay đòi gánh cùng, hay dò mật thư thấy dấu ấn lạ); 2A/2B → `S04_A`/`S04_B` (một mình cầm thẻ bài ra bậc thềm đối mặt Hàn, hay ở bên Lục Diên nghe tên kẻ chủ mưu). Chọn 3 → `S06_A`/`S06_B`.
* Thêm 2 cờ: `dau_an_la` (1B) và `giu_the_bai` (2A), đọc ở 4A/5A để mở nút tố Hàn Đô Đốc trước quan ngự sử; nút khóa hiện kèm lý do.
* Thêm lựa chọn 4 và 5 (cuối từng nhánh S06); thêm kết `END_BINH_MINH_CUNG_SONG` (True), gán loại cho hai kết gốc (Sống Tiếp Viết Sự Thật = Bittersweet, Sinh Tử Không Rời = Bad bi tráng). Bản gốc quyết kết bằng 3A/3B; nay kết quyết ở LỰA CHỌN 4/5, nên mỗi kết gốc đều có hai đường tới.
* Làm rõ vật gài mà bản gốc nhập nhằng ("thẻ bài/độc dược", "chén/thẻ bài", "phần độc/lệnh bài"): thành 4 vật riêng — mật thư (con dấu lệch của phủ Hàn), ngọc bội ấn tín (Hàn cần để mở kho quân phù), lệnh bài (người có tên khắc trên lệnh bài uống chén độc; Lục Diên đã sửa tên trên lệnh bài thành tên mình), chén sứ đậy nắp. Quy tắc "canh năm, người có tên khắc trên lệnh bài uống độc trước ngự sử" được nói ở `S01`; tên cũ bị mài đi để lại dấu ở `S03`.
* Kẻ ra lệnh có hình và tên: Hàn Đô Đốc (xuất hiện ở S04_A, S05, S06_B), trả lời vì sao ngọc bội/chứng cứ trung thành bị đòi; quan ngự sử là vai phụ không tên.
* Số phận Lục Diên (bản gốc chưa ghi): chết ở kết Bittersweet (nhận án một mình), cả hai cùng chết ở kết Bad, cả hai sống ở kết True.
* Cách ra bậc thềm ở S02→S03: mô tả rõ (tiếng trống canh bốn, 2A một mình cầm thẻ bài, 2B hai người ra khi bước chân tới gần). Giữ nguyên lời thoại gốc ở S01, S03, S05 và các kết.
* Sửa lỗi chữ trong bản gốc: "phủ phủ sương đêm" thành "đẫm sương đêm"; câu "vàng nhạt nhạt nhòa" của S04 không còn dùng.
* Bỏ phần "Prompt AI" gốc. Mỗi khung ≤ 2 nhân vật có tên; S05 có 3 người có tên trong cùng cảnh nhưng dựng luân phiên.

**Sửa logic (vòng kiểm tra)**
* Thẻ tập: sửa danh sách bối cảnh B (thiếu `S04_C`, `S06_A`, `S07_*`), vai Hàn Đô Đốc (lộ diện cả ở `S07_TRUE`/`S07_BAD`, được nhắc từ `S02_C`) và ngự sử (không chỉ ở kết 1).
* `S02_A`: ngọc bội "còn ấm từ đai lưng" nhưng đã nằm trên bàn từ `S01` → thêm anh giấu ba ngày rồi mới đặt lên bàn; `S02_C`: ngọc bội "rơi vào tay" bỏ vì đường 1B cô không cầm.
* `S04_C`: thêm cầu nối cho đường 2A (Lục Diên bước ra bên cô, Hàn lùi về giữa sân) và mật thư trong tay áo Vân Khê, để 4A/5A có vật mà giơ; đổi "sát canh bốn" thành "sau tiếng trống canh bốn" (trống đã điểm cuối `S03`); `S06_A` bỏ "trống canh bốn dứt" lặp.
* `S05` shot 2: không còn tự cho Vân Khê thấy dấu ấn lạ ở mọi đường (làm vô hiệu cờ `dau_an_la`); chỉ đường 1B mới nhận ra con dấu; thêm vị trí lệnh bài theo cờ `giu_the_bai`.
* `S06_A`: thêm Hàn quay ra cổng nghênh ngự sử để Lục Diên đưa Vân Khê tới cửa hông.
* `S07_BS`: thêm cầu nối đường 5C (ngọc bội và chứng cứ được trao trên bậc thềm) vì kết này nhận từ cả 4B lẫn 5C.
* `S07_TRUE`: Lục Diên có mặt trong cảnh (kết 1 có thoại của anh). `S07_BAD`: "Người giữ lệnh bài" → "Người có tên khắc trên lệnh bài" (đường 2A lệnh bài ở tay Vân Khê nhưng tên khắc là Lục Diên).
* Chưa sửa: 4C và 5B cùng dẫn tới `END_SINH_TU_KHONG_ROI` (lựa chọn gần giống nhau, giữ vì mỗi nút nằm ở nhánh S06 khác nhau).
* Thêm 5 cảnh mới (tổng 14 cảnh + 3 kết = 17): `S02_C` (thị vệ tuần đêm báo tên Hàn Đô Đốc từ sớm, để S04_A không nhảy vai), `S04_C` (chén sứ qua sân, ánh đuốc ngự sử, bắc cầu tới S05), và 3 cảnh dẫn vào kết `S07_TRUE`, `S07_BS`, `S07_BAD`. Nút 4/5 nay trỏ vào S07, rồi mới tới kết.

**Thời lượng ước tính** (mỗi cảnh ~28–35s, kết ~20–30s; mọi đường đều qua 10 cảnh trước kết; tổng 14 cảnh + 3 kết = 17):
* Ngắn nhất: ~290s (10 cảnh đi qua, ~28s/cảnh, kết ~20s)
* Trung vị: ~320s
* Dài nhất: ~370s (kết ~30s)

**Lựa chọn yếu nhất:** LỰA CHỌN 3 (3A/3B): hai nhánh chỉ khác cảnh S06 và cùng dẫn tới đủ ba kết; 4C/5B giống nhau về kết cục nên người chơi dễ coi là một.

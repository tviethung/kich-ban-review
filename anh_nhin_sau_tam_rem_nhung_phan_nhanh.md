# KỊCH BẢN PHÂN NHÁNH — ÁNH NHÌN SAU TẤM RÈM NHUNG (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `anh_nhin_sau_tam_rem_nhung.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Điền trang bên đồi nho, miền Toscana, Ý · tiền EUR · tên nhân vật châu Âu (Clara, Julian, Marco) |
| Thể loại · cơ chế | Tổng tài châu Âu – Tình cảm sâu nặng & bí mật – Ghen tuông, ép sát & bẻ lái · Clara muốn giữ khoảng cách với người đã bỏ đi không lời từ biệt; Julian phải để cô tự nhìn thấy sự thật chứ không thể ép. Cái giá: mở lòng quá sớm thì Clara sợ bị bỏ rơi lần nữa, đóng lòng thì cả hai mất đi cơ hội thứ hai |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Xưởng phục chế tranh bên cửa sổ lớn, có tấm rèm nhung xanh thẫm ở góc phòng (S01, S02_A, S02_A2, S02_B, S02_B2, S02_B3, S04_C, S07_C) · B: Ban công đá nhìn ra thung lũng lúc hoàng hôn (S03, S04_A, S04_B) · C: Hiên vườn / sân lát đá cạnh cửa kính xưởng và cổng vườn, chạng vạng (S05, S06_A, S06_B) |
| Nhân vật | `clara` Clara (nhà phục chế tranh, váy lụa ngà, tóc búi lỏng) · `julian` Julian (tổng tài tập đoàn nghệ thuật, vest tối/sơ mi mở cổ, đồng hồ kim loại) · `marco` Marco (quản lý phòng tranh ở thị trấn, xuất hiện thoáng qua ở S01 qua tin nhắn, S02_B ở cửa, S05 và S06_B ở cổng vườn) |
| Cờ | `thay_sau_rem=true` (**THẤY SAU TẤM RÈM**): đặt ở 2A hoặc 3A; đọc ở 4C và ô Kiểm tra cuối truyện — gợi ý khóa: "Cô chưa từng nhìn thấy chỗ anh đứng; cô chưa biết mình sắp mở ra điều gì" / "She has not yet seen where he stood" · `tin_julian=true` (**TIN JULIAN**): đặt ở 4A hoặc 5A; đọc ở ô Kiểm tra cuối truyện |
| Cờ là gì? | **THẤY SAU TẤM RÈM** = Clara đã tận mắt thấy ngách sau tấm rèm nhung: chiếc ghế nhìn ra bàn làm việc của cô và xấp biên lai mua lại các phòng tranh. **TIN JULIAN** = Clara chủ động chạm tay anh (4A) hoặc mời anh ở lại thay vì tiễn anh đi (5A). Có cả hai thì mới là "hội ngộ"; thiếu một vẫn là "được tha thứ"; không có cờ nào thì tấm rèm khép lại |
| Kết cục | `END_HOI_NGO_GIUA_NANG_CHIEU` (True, đủ 2 cờ) · `END_BI_MAT_DUOC_THA_THU` (Bittersweet, đúng 1 cờ) · `END_TAM_REM_KHEP_LAI` (Bad, không có cờ nào) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Xưởng phục chế · chiều muộn · Julian bước vào, nhìn tấm rèm nhung"] --> C1{"LỰA CHỌN 1: Đối diện anh bằng cách nào?"}
    C1 -->|"1A · Bình thản chuyên nghiệp, yêu cầu Julian rời xưởng"| S2A["S02_A · Julian dừng lại trước tấm rèm nhung"]
    C1 -->|"1B · Quay lại đối diện, chất vấn lý do anh xuất hiện"| S2B["S02_B · Đối diện bên giá vẽ · Marco gõ cửa kính"]
    S2A --> C2{"LỰA CHỌN 2: Clara làm gì với tấm rèm?"}
    S2B --> C3{"LỰA CHỌN 3: Clara hỏi hay né?"}
    C2 -->|"2A · Giật tấm rèm nhung ra, nhìn ngách phía sau (đặt cờ THẤY SAU TẤM RÈM)"| S2A2["S02_A2 · Ngách sau tấm rèm · chiếc ghế nhìn ra bàn làm việc"]
    S2A2 --> S3
    C2 -->|"2B · Quay lưng, để tấm rèm khép, bảo anh ra ngoài"| S3
    C3 -->|"3A · Hỏi thẳng lý do anh biến mất, Julian kéo rèm cho cô xem (đặt cờ THẤY SAU TẤM RÈM)"| S2B2["S02_B2 · Đối diện bên giá vẽ · Julian kéo tấm rèm nhung"]
    S2B2 --> S3
    C3 -->|"3B · Chuyển sang hợp đồng phục chế, nhắc Marco đang đợi"| S2B3["S02_B3 · Bên giá vẽ · hợp đồng phục chế che bối rối"]
    S2B3 --> S3
    S3["S03 · Twist bức họa và sự thật · ban công đá hoàng hôn"] --> C4{"LỰA CHỌN 4: Clara đáp lại anh thế nào?"}
    C4 -->|"4A · Chạm nhẹ tay lên tay Julian (đặt cờ TIN JULIAN)"| S4A["S04_A · Ban công · bàn tay chạm nhau"]
    C4 -->|"4B · Thừa nhận còn yêu nhưng cần thời gian"| S4B["S04_B · Ban công · lời hẹn chưa tròn"]
    C4 -->|"4C · Cùng quay lại xưởng mở tấm rèm, hoàn tất bức tranh (cần cờ THẤY SAU TẤM RÈM: đi 2A hoặc 3A)"| S4C["S04_C · Xưởng · hai người cùng mở tấm rèm"]
    S4A --> S5["S05 · Ánh sáng dịu trên hiên vườn · chạng vạng ấm áp"]
    S4B --> S5
    S4C --> S5
    S5 --> C5{"LỰA CHỌN 5: Cuối buổi chạng vạng, em giữ anh lại hay tiễn anh?"}
    C5 -->|"5A · Đẩy ly thứ hai về phía Julian, mời anh ở lại (đặt cờ TIN JULIAN)"| S6A["S06_A · Hiên vườn · ly thứ hai"]
    C5 -->|"5B · Cảm ơn anh, hẹn gặp lại khi cô sẵn sàng"| S6B["S06_B · Cổng vườn · tiễn anh ra cổng"]
    S6A --> K{"Kiểm tra: đủ mấy cờ?"}
    S6B --> K
    K -->|"Đủ 2 cờ: thấy rèm (2A hoặc 3A) và tin Julian (4A hoặc 5A)"| E1(["ENDING 1 · Hội Ngộ Giữa Nắng Chiều"])
    K -->|"Đúng 1 cờ"| E2(["ENDING 2 · Bí Mật Được Tha Thứ"])
    K -->|"Không có cờ nào"| S7C["S07_C · Xưởng đêm · chiếc hộp gỗ"]
    S7C --> E3(["ENDING 3 · Tấm Rèm Khép Lại"])
```

### Tuyến nhân vật
* **Clara:** váy sơ mi/váy lụa màu ngà hoặc xanh ô liu nhạt, tóc búi lỏng, ánh mắt nhạy cảm nhưng tự tôn cao.
* **Julian:** vest tối màu/sơ mi mở cúc cổ phong cách châu Âu hiện đại, đồng hồ kim loại, thần thái sắc sảo, ánh nhìn nóng bỏng xen lẫn day dứt.
* **Marco:** quản lý phòng tranh ở thị trấn, áo len mỏng, cười dễ gần; xuất hiện thoáng qua, không có thoại dài.

---

**Mở đầu / Tóm tắt:** Tại một điền trang cổ ở miền nam châu Âu, nhà phục chế tranh cổ Clara vô tình chạm mặt Julian — vị tổng tài tập đoàn nghệ thuật lạnh lùng, người từng biến mất khỏi cuộc đời cô ngay sau một mùa hè rực rỡ mà không lời từ biệt. Khi Julian phát hiện bức tranh vô giá mà cô đang phục chế chính là bức họa chân dung duy nhất anh từng vẽ cho cô, sự kiềm chế của anh sụp đổ.

**Twist cốt lõi:** Julian không bỏ rơi Clara vì danh vọng — gia đình anh đã ép anh rời đi bằng cách đe dọa đóng băng quỹ cứu trợ y tế cho mẹ Clara; suốt những năm qua anh âm thầm trả viện phí, mua lại mọi phòng trưng bày từng nhận việc của cô, và mỗi tháng đều ghé xưởng để đứng sau tấm rèm nhung nhìn cô làm việc — vì chưa đủ can đảm bước ra.

### S01 · Xưởng phục chế tranh bên cửa sổ lớn — Chiều muộn nắng vàng (40s)
**Bối cảnh & neo không gian:** Xưởng phục chế có cửa sổ kính cao nhìn ra vườn nho/đồi châu Âu, giá vẽ đặt bức tranh cổ lớn, bàn gỗ bày cọ/bảng màu và tách cà phê, cửa gỗ dẫn ra hành lang phía sau. Ở góc phòng có tấm rèm nhung xanh thẫm che một ngách nhỏ — chủ điền trang dặn không ai được mở.

**Ánh sáng & màu sắc:** Ánh nắng chiều muộn vàng cam chiếu xiên qua khung cửa kính lên giá vẽ; tông ngà – xanh ô liu – vàng nắng – nâu gỗ tạo cảm giác lãng mạn sâu lắng nhưng đầy bất an.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Ánh chiều vàng phủ lên xưởng phục chế; Clara chăm chú lau bụi trên bức tranh cổ đặt trên giá vẽ. Điện thoại cạnh bàn sáng lên: "Marco · Tối nay tám giờ nhé?"

**Shot 2 (11s · Trung cảnh):** Cửa gỗ phía sau mở ra; Julian bước vào, tay cầm một chiếc hồ sơ lưu trữ màu nâu, bước chân khựng lại khi nhận ra gương mặt trên bức tranh và người đang đứng trước nó. Ánh mắt anh lướt nhanh qua tấm rèm nhung xanh thẫm ở góc phòng rồi quay lại.

**Shot 3 (10s · Cận cảnh):** Bàn tay cầm cọ của Clara khựng giữa không trung khi cảm nhận được ánh nhìn quen thuộc phía sau.

**Shot 4 (11s · Cận mặt & thoại):**

**Julian:** "Đã lâu không gặp, Clara. Em vẫn giữ thói quen làm việc tới tận lúc mặt trời lặn à?"

**Clara:** "Có những chuyện nên khép lại ở quá khứ, Julian. Nhất là khi người bước đi đã chọn không ngoảnh lại."

**[LỰA CHỌN 1: Đối diện anh bằng cách nào?]**
* **1A** · Giữ vẻ bình thản chuyên nghiệp, yêu cầu Julian rời khỏi xưởng → `S02_A`
* **1B** · Quay lại đối diện trực tiếp, chất vấn lý do anh xuất hiện ở đây → `S02_B`

### S02_A · Julian dừng lại trước tấm rèm nhung — Vẫn trong xưởng phục chế (40s)
**Bối cảnh & neo không gian:** Cửa gỗ phía sau xưởng, giá vẽ, và tấm rèm nhung xanh thẫm ở góc phòng; Julian đứng ngay cạnh rèm.

**Ánh sáng & màu sắc:** Ánh nắng đỏ vàng xiên thấp, tấm rèm nhung hút ánh sáng thành một mảng xanh đen sâu.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Julian gật đầu, bước về phía cửa; khi đi ngang tấm rèm, bàn tay anh lướt nhẹ qua nếp nhung rồi dừng lại.

**Shot 2 (11s · Cận mặt & thoại):** **Julian:** "Anh sẽ đi. Nhưng em có bao giờ tự hỏi vì sao chủ điền trang dặn không ai được mở tấm rèm này không?"

**Shot 3 (10s · Cận cảnh):** Clara siết cán cọ; cô nhìn tấm rèm, rồi nhìn bàn tay anh vẫn giữ nguyên nếp nhung.

**Shot 4 (10s · Cận mặt & thoại):** **Clara:** "Chuyện đó không liên quan gì tới em."  — **Julian** (nhẹ giọng): "Có liên quan, Clara. Chỉ là anh chưa đủ can đảm nói."

**[LỰA CHỌN 2: Clara làm gì với tấm rèm?]**
* **2A** · Giật tấm rèm nhung ra: sau rèm là ngách nhỏ với chiếc ghế nhìn qua khe rèm ra đúng bàn làm việc của cô, ly cà phê nguội và xấp biên lai mua lại các phòng tranh → `S02_A2` (đặt cờ `thay_sau_rem`)
* **2B** · Quay lưng, để tấm rèm khép nguyên, bảo anh ra ngoài; Julian chỉ xin năm phút ngoài ban công → `S03`

### S02_A2 · Ngách sau tấm rèm nhung — Chiếc ghế nhìn ra bàn làm việc (40s)
**Bối cảnh & neo không gian:** Góc xưởng, tấm rèm nhung xanh thẫm vừa bị kéo mở: ngách nhỏ hẹp bên trong có một chiếc ghế gỗ, khe rèm nhìn thẳng ra bàn làm việc của Clara, một ly cà phê nguội và xấp biên lai buộc dây.

**Ánh sáng & màu sắc:** Ánh nắng chiều lách qua khe rèm thành một vệt vàng dài trên ghế; ngách còn lại chìm trong xanh đen.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Clara giật mạnh tấm rèm; bụi nhung bay lên trong nắng; Julian đứng yên, không ngăn.

**Shot 2 (11s · Cận cảnh):** Chiếc ghế đặt đúng hướng bàn làm việc của cô; cạnh ghế, ly cà phê nguội và một cuốn sổ ghi ngày: mỗi tháng một dòng.

**Shot 3 (10s · Cận cảnh):** Clara lật xấp biên lai: các giấy tờ mua lại những phòng tranh từng nhận việc của cô, ký tên Julian.

**Shot 4 (10s · Cận mặt & thoại):** **Clara** (giọng khẽ): "Anh đứng ở đây... bao nhiêu lần rồi?" — **Julian:** "Cho anh năm phút ngoài ban công, Clara. Anh sẽ kể hết."

→ `S03`

### S02_B · Đối diện bên giá vẽ — Marco gõ cửa kính (40s)
**Bối cảnh & neo không gian:** Giữ nguyên giá vẽ bức tranh, bàn gỗ bày cọ/bảng màu, cửa sổ nắng chiều bên cạnh và tấm rèm nhung ở góc phòng.

**Ánh sáng & màu sắc:** Ánh nắng chiều tà đỏ vàng hắt ngang gương mặt hai nhân vật, làm nổi bật sự căng thẳng và lực hút cảm xúc khó che giấu.

**Shot & góc quay:**

**Shot 1 (10s · Trung cảnh):** Julian bước tới sát bàn làm việc, ánh mắt lướt qua nét bút phục chế rồi dừng lại ở đôi mắt Clara.

**Shot 2 (10s · Cận cảnh):** Bàn tay Julian chống nhẹ lên mép bàn gỗ ngay sát chỗ Clara đứng; ngoài cửa kính, **Marco** gõ nhẹ rồi ló đầu vào: "Clara, tối nay vẫn ăn tối chứ?" Ánh mắt Julian lạnh đi một nhịp, Marco vội rút lui.

**Shot 3 (10s · Cận mặt & thoại):** **Julian:** "Em nghĩ anh muốn rời đi sao? Nếu có thể chọn lại, anh đã không bao giờ buông tay em."

**Shot 4 (10s · Cận mặt & thoại):** **Clara** (giọng run nhẹ vì tức giận pha xúc động cũ): "Lời giải thích muộn màng nghe hay lắm. Nhưng lúc em cần anh nhất, anh ở đâu?"

**[LỰA CHỌN 3: Clara hỏi hay né?]**
* **3A** · Hỏi thẳng về lý do anh biến mất sau mùa hè năm đó; Julian không đáp, chỉ kéo tấm rèm nhung để cô tự nhìn ngách phía sau: chiếc ghế, ly cà phê nguội và xấp biên lai → `S02_B2` (đặt cờ `thay_sau_rem`)
* **3B** · Chuyển sang hợp đồng phục chế để che sự bối rối, nhắc rằng Marco đang đợi ở thị trấn → `S02_B3`

### S02_B2 · Đối diện bên giá vẽ — Julian kéo tấm rèm nhung (40s)
**Bối cảnh & neo không gian:** Vẫn tại giá vẽ; Julian bước tới góc phòng, nắm mép tấm rèm nhung xanh thẫm; ngách phía sau có chiếc ghế, ly cà phê nguội và xấp biên lai.

**Ánh sáng & màu sắc:** Ánh nắng đỏ vàng cuối ngày xiên vào ngách vừa mở, ánh lên mép ghế gỗ cũ.

**Shot & góc quay:**

**Shot 1 (9s · Cận cảnh):** Julian im lặng thay cho câu trả lời, kéo tấm rèm sang một bên.

**Shot 2 (11s · Trung cảnh):** Clara nhìn chiếc ghế, rồi nhìn theo hướng ghế: bàn làm việc của chính mình, giá vẽ có bức chân dung.

**Shot 3 (10s · Cận mặt & thoại):** **Julian:** "Mỗi tháng anh ghé một lần. Anh không đủ can đảm bước ra." — **Clara:** "Anh có biết em đã khóc ở bàn này bao nhiêu lần không?"

**Shot 4 (10s · Cận cảnh):** Julian đặt xấp biên lai lên bàn: "Đi với anh ra ban công. Anh cần em nghe nốt phần còn lại."

→ `S03`

### S02_B3 · Đối diện bên giá vẽ — Hợp đồng để che bối rối (40s)
**Bối cảnh & neo không gian:** Vẫn tại giá vẽ; tấm hợp đồng phục chế nằm trên bàn gỗ, điện thoại của Clara sáng tên Marco.

**Ánh sáng & màu sắc:** Nắng chiều hắt ngang, gương mặt Julian chìm nửa trong bóng giá vẽ; tông vàng đỏ – nâu gỗ.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Clara rút hợp đồng phục chế từ ngăn kéo, đặt lên bàn như một bức tường giấy giữa hai người.

**Shot 2 (11s · Cận mặt & thoại):** **Clara:** "Nếu anh muốn bàn về bức tranh thì bàn theo hợp đồng. Còn nếu không, Marco đang đợi em ở thị trấn."

**Shot 3 (10s · Cận mặt):** Julian siết mép bàn, ánh mắt lướt qua tấm rèm nhung ở góc phòng rồi quay lại; anh không phản bác.

**Shot 4 (10s · Trung cảnh):** **Julian** (chậm rãi, nén giọng): "Năm phút, ngoài ban công. Xong anh ký bất cứ điều khoản nào em muốn."

→ `S03`

### S03 · TWIST BỨC HỌA & SỰ THẬT — Ban công đá nhìn ra thung lũng lúc hoàng hôn (40s)
**Bối cảnh & neo không gian:** Ban công đá có lan can sắt mảnh nhìn ra thung lũng ánh hoàng hôn tím hồng – cam nhạt, cửa kính mở ra xưởng phía sau. Julian vẫn cầm chiếc hồ sơ lưu trữ mang từ xưởng ra.

**Ánh sáng & màu sắc:** Ánh hoàng hôn chuyển sắc ấm – tím dịu, tạo khoảng lặng sâu lắng khi bí mật được mở ra.

**Shot & góc quay:**

**Shot 1 (10s · Trung cảnh):** Julian đưa Clara ra ban công, mở hồ sơ cho thấy hóa đơn viện phí của mẹ cô đã được thanh toán suốt nhiều năm dưới một cái tên ẩn danh.

**Shot 2 (10s · Cận cảnh):** Gương mặt Clara thoáng sững sờ, hàng mi khẽ rung khi nhận ra người cô từng oán trách chính là người âm thầm giữ mạng sống cho mẹ mình.

**Shot 3 (10s · Cận mặt & thoại):**

**Julian:** "Anh không đủ quyền lực để chống lại gia đình ngay lúc đó, nhưng anh đủ khả năng giữ an toàn cho em. Mọi phòng tranh từng nhận việc của em đều đã đổi chủ. Người chủ đó là anh."

**Clara:** "Anh... anh đã giấu chuyện này bao lâu rồi?"

**Julian:** "Từ ngày anh rời đi. Mỗi tháng đều vậy — anh ghé xưởng, chỉ đứng ở nơi em không nhìn thấy."

**Shot 4 (10s · Lia máy ngang):** Julian nhẹ nhàng đặt tay lên lan can sát tay Clara, ánh mắt tràn đầy mong đợi.

**[LỰA CHỌN 4: Clara đáp lại anh thế nào?]**
* **4A** · Chạm nhẹ tay lên tay Julian, để sự dịu dàng thay lời xin lỗi → `S04_A` (đặt cờ `tin_julian`)
* **4B** · Giữ nhịp thở sâu, thừa nhận mình vẫn còn yêu anh nhưng cần thời gian → `S04_B`
* **4C** · Cùng Julian quay lại xưởng, mở tấm rèm và hoàn tất bức tranh dang dở (cần cờ THẤY SAU TẤM RÈM: đi 2A hoặc 3A) → `S04_C` — *locked: cô chưa từng nhìn thấy chỗ anh đứng; cô chưa biết mình sắp mở ra điều gì*

### S04_A · Ban công đá — Bàn tay chạm nhau (40s)
**Bối cảnh & neo không gian:** Vẫn trên ban công đá, hoàng hôn đã chuyển sang tím sẫm, đèn xưởng sáng sau cửa kính.

**Ánh sáng & màu sắc:** Ánh tím hồng cuối ngày hòa với đèn vàng từ trong xưởng, tay hai người sáng lên giữa lan can.

**Shot & góc quay:**

**Shot 1 (10s · Cận cảnh):** Ngón tay Clara chạm nhẹ lên mu bàn tay Julian; anh không dám cử động, như sợ làm cô rụt lại.

**Shot 2 (10s · Cận mặt & thoại):** **Julian:** "Anh không xin em tha thứ ngay. Anh chỉ xin em đừng rút tay."

**Shot 3 (10s · Cận mặt & thoại):** **Clara:** "Anh đã giữ tay em suốt những năm đó mà em không hề biết."

**Shot 4 (10s · Trung cảnh):** Julian khẽ nghiêng đầu, lần đầu mỉm cười không phòng bị; cả hai rời ban công đi xuống hiên vườn.

→ `S05`

### S04_B · Ban công đá — Lời hẹn chưa tròn (40s)
**Bối cảnh & neo không gian:** Vẫn trên ban công đá, thung lũng đã ngả tím sẫm, lan can sắt mảnh giữa hai người.

**Ánh sáng & màu sắc:** Ánh hoàng hôn dịu, nửa gương mặt Clara ngược sáng.

**Shot & góc quay:**

**Shot 1 (10s · Cận mặt & thoại):** **Clara** (giữ nhịp thở sâu): "Em vẫn còn yêu anh, Julian. Nhưng em cần thời gian để học lại cách tin."

**Shot 2 (10s · Cận mặt):** Julian nhắm mắt một giây, như vừa nhận được một món quà không dám nhận trọn.

**Shot 3 (10s · Cận mặt & thoại):** **Julian:** "Bao lâu cũng được. Anh quen đứng ngoài rồi." — **Clara:** "Vậy thì đừng đứng ngoài tầm mắt em nữa."

**Shot 4 (10s · Trung cảnh):** Cả hai quay vào, cùng xuống hiên vườn, giữ một khoảng cách vừa đủ ấm.

→ `S05`

### S04_C · Xưởng phục chế — Hai người cùng mở tấm rèm (40s)
**Bối cảnh & neo không gian:** Quay lại xưởng khi nắng gần tắt; tấm rèm nhung, giá vẽ với bức chân dung còn một nét hoàn thiện cuối, đèn xưởng bật vàng.

**Ánh sáng & màu sắc:** Ánh hoàng hôn cuối cùng tràn vào ngách sau tấm rèm lần đầu tiên sau nhiều năm; tông xanh ô liu – vàng nắng.

**Shot & góc quay:**

**Shot 1 (10s · Trung cảnh):** Clara và Julian bước vào xưởng; Clara đặt tay lên nếp nhung và kéo mở hẳn tấm rèm.

**Shot 2 (10s · Cận cảnh):** Clara ngồi vào chiếc ghế sau rèm, nhìn qua khe ra bàn làm việc của chính mình: cô thấy bức chân dung từ đúng góc Julian đã nhìn suốt nhiều năm.

**Shot 3 (10s · Cận mặt & thoại):** **Clara:** "Từ chỗ này, em trông như đang làm việc với cả thế giới." — **Julian:** "Anh chỉ thấy em, Clara."

**Shot 4 (10s · Trung cảnh):** Julian đưa cọ; Clara chấm nét sáng cuối cùng vào đôi mắt trong bức chân dung. Cả hai đứng nhìn bức tranh hoàn thiện, rồi cùng bước ra hiên.

→ `S05`

### S05 · Ánh sáng dịu trên hiên vườn — Chạng vạng ấm áp (40s)
**Bối cảnh & neo không gian:** Khoảng sân lát đá cạnh cửa kính xưởng khi đèn ngoài sân bật sáng dịu, bàn nhỏ đặt hai ly đồ uống, khung cảnh thung lũng hoàng hôn phía sau; cổng vườn ở phía xa.

**Ánh sáng & màu sắc:** Ánh đèn sân vàng ấm hòa với sắc chiều muộn dịu nhẹ, khép lại cuộc hội ngộ đầy sóng gió bằng sự ấm áp.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Hai ly đồ uống đặt trên bàn nhỏ cạnh cửa kính sáng đèn; Clara và Julian đứng cạnh nhau nhìn ra thung lũng.

**Shot 2 (10s · Trung cảnh):** Clara mỉm cười nhẹ, không còn vẻ phòng bị gay gắt như lúc đầu.

**Shot 3 (10s · Cận cảnh):** Ánh mắt Julian dõi theo Clara đầy trân trọng và dịu dàng; ở cổng vườn xa xa, Marco — người đã nhắn hẹn ăn tối — đến đón sớm, nhìn họ một thoáng rồi lặng lẽ lùi ra sau hàng rào, chưa bỏ đi.

**Shot 4 (10s · Toàn cảnh chậm):** Khung hình giữ ổn định trong không khí yên bình; chỉ còn hai ly đồ uống và khoảng trống bên cạnh.

**[LỰA CHỌN 5: Cuối buổi chạng vạng, em giữ anh lại hay tiễn anh?]**
* **5A** · Đẩy ly thứ hai về phía Julian, mời anh ở lại thêm một tối → `S06_A` (đặt cờ `tin_julian`)
* **5B** · Cảm ơn anh, hẹn gặp lại khi cô sẵn sàng → `S06_B`

### S06_A · Hiên vườn — Ly thứ hai (40s)
**Bối cảnh & neo không gian:** Vẫn sân lát đá cạnh cửa kính xưởng; Clara đẩy ly thứ hai về phía Julian, đèn sân vàng ấm.

**Ánh sáng & màu sắc:** Vàng đèn sân và tím chiều hòa, hai ly đồ uống sáng lên cạnh nhau.

**Shot & góc quay:**

**Shot 1 (10s · Cận cảnh):** Ly thứ hai trượt trên mặt bàn đá, dừng cạnh tay Julian.

**Shot 2 (10s · Cận mặt & thoại):** **Clara:** "Ở lại uống với em một ly. Em không hứa gì hơn."

**Shot 3 (10s · Cận mặt):** Julian nhìn ly, nhìn cô; lần đầu tối nay đôi vai anh thả lỏng.

**Shot 4 (10s · Toàn cảnh):** Hai người ngồi xuống, giữa họ chỉ còn một khoảng bàn nhỏ; trong xưởng, đèn vẫn sáng; ngoài cổng vườn, bóng Marco lặng lẽ khuất đi.

→ `K`

### S06_B · Cổng vườn — Tiễn anh ra cổng (40s)
**Bối cảnh & neo không gian:** Lối đá dẫn tới cổng vườn, hàng rào cây thấp và đèn lồng nhỏ; Marco đứng ở cổng.

**Ánh sáng & màu sắc:** Chạng vạng ngả xanh, đèn lồng vàng nhạt ở cổng.

**Shot & góc quay:**

**Shot 1 (10s · Trung cảnh):** Clara đi cạnh Julian dọc lối đá, giữ khoảng cách nửa bước.

**Shot 2 (10s · Cận mặt & thoại):** **Clara:** "Cảm ơn anh vì tất cả. Hẹn gặp lại khi em sẵn sàng." — **Julian:** "Anh sẽ đợi, ở nơi em nhìn thấy."

**Shot 3 (10s · Trung cảnh):** Ở cổng, Marco gật đầu chào Julian, rồi quay sang Clara: "Tối nay anh vẫn đợi được." Clara mỉm cười, lắc đầu nhẹ.

**Shot 4 (10s · Toàn cảnh chậm):** Julian bước ra cổng, bóng anh dần xa trên con đường đồi; Clara đứng yên nhìn theo.

→ `K`

### S07_C · Xưởng đêm — Chiếc hộp gỗ (40s)
**Bối cảnh & neo không gian:** Xưởng phục chế về đêm, đèn bàn vàng nhỏ; bức chân dung gần hoàn tất đặt trên giá, chiếc hộp gỗ mở sẵn trên bàn, tấm rèm nhung ở góc phòng vẫn khép.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng cô độc, nền xưởng xanh đen; tông ngà – xanh thẫm.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Clara đứng một mình trước bức chân dung, chấm nét cuối cùng vào đôi mắt trong tranh.

**Shot 2 (10s · Cận cảnh):** Cô đặt bức tranh vào chiếc hộp gỗ, đậy nắp thật chậm.

**Shot 3 (10s · Cận mặt & thoại):** **Clara** (tự nhủ): "Trả về cho chủ nhân của nó."

**Shot 4 (10s · Trung cảnh):** Clara đi ngang qua tấm rèm nhung, bàn tay dừng lại một nhịp trên nếp vải rồi buông xuống, tắt đèn.

→ `END_TAM_REM_KHEP_LAI`

### CÁC KẾT CỤC

#### END_HOI_NGO_GIUA_NANG_CHIEU · ENDING 1 – Hội Ngộ Giữa Nắng Chiều *(True)*
**Điều kiện:** có cả hai cờ `thay_sau_rem` (2A hoặc 3A) và `tin_julian` (4A hoặc 5A).
Hiểu lầm khép lại, cả hai cho nhau cơ hội bắt đầu lại từ sự thấu hiểu. Hôm sau, Clara kéo tấm rèm nhung mở hẳn, ánh nắng tràn vào ngách nơi anh từng đứng một mình; ở góc đó có thêm một chiếc ghế thứ hai.
*Chơi lại:* từ LỰA CHỌN 2 hoặc 3 chọn phương án mở rèm (2A / 3A), rồi 5A ở LỰA CHỌN 5.

#### END_BI_MAT_DUOC_THA_THU · ENDING 2 – Bí Mật Được Tha Thứ *(Bittersweet)*
**Điều kiện:** có đúng một trong hai cờ (đã thấy sau tấm rèm nhưng chưa tin Julian, hoặc đã tin Julian nhưng chưa mở rèm).
Lời thú nhận muộn màng mở ra một chương mới. Clara chọn không trừng phạt anh vì bí mật đó; họ chưa trở lại như xưa, nhưng cánh cửa xưởng không còn khép chặt.
*Chơi lại:* từ LỰA CHỌN 2 hoặc 3 để mở rèm, và 4A hoặc 5A để đủ 2 cờ.

#### END_TAM_REM_KHEP_LAI · ENDING 3 – Tấm Rèm Khép Lại *(Bad)*
**Điều kiện:** không có cờ nào (đã chọn 2B hoặc 3B, rồi 4B và 5B).
Clara hoàn tất bức chân dung một mình và gửi trả anh trong một chiếc hộp gỗ. Tấm rèm nhung vẫn khép; người đứng sau nó từ nay chỉ còn là một cái tên trong tập hồ sơ.
*Chơi lại:* từ LỰA CHỌN 2 hoặc 3 chọn mở rèm (2A / 3A).

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Đặt 2 cờ `thay_sau_rem` (2A, 3A) và `tin_julian` (4A, 5A), đọc ở 4C và ô Kiểm tra cuối; ba kết cục được gán điều kiện rõ (đủ 2 cờ / đúng 1 cờ / không cờ nào).
* Cho **tấm rèm nhung** xuất hiện từ S01 và trở thành chìa khóa của truyện (ngách nơi Julian đứng nhìn Clara) — sửa lỗi "tên truyện không khớp nội dung".
* Tách lựa chọn 1 gốc thành hai cảnh khác nhau (`S02_A` tấm rèm, `S02_B` đối diện bên giá vẽ); thêm lựa chọn 2 và 3 thật sự đổi cờ.
* Gộp 1C gốc (nhắc người đàn ông khác) vào 3B và cho Marco có mặt: tin nhắn ở S01, gõ cửa kính ở S02_B, và ở cổng vườn S05 — nhân vật "Người quản lý phòng tranh/Khách mời" nay đúng là Marco.
* Đưa việc Julian mua lại phòng trưng bày vào lời thoại S03 (twist cốt lõi trước đây bị thiếu) và biên lai trong ngách sau rèm.
* Lựa chọn 3 gốc (3A chạm tay / 3B còn yêu cần thời gian / 3C quay lại xưởng) thành LỰA CHỌN 4, mỗi phương án một cảnh `S04_A/B/C` khác nhau; 4C quay lại xưởng được khóa bằng cờ `thay_sau_rem` — sửa lỗi "3C quay lại xưởng nhưng S04 ở sân ngoài" bằng cách cho `S04_C` diễn ra ở xưởng rồi cả hai ra hiên vườn.
* Thêm LỰA CHỌN 5 ở hiên vườn (mời ở lại / tiễn) để cờ `tin_julian` có thêm nơi đặt; thêm kết `END_TAM_REM_KHEP_LAI` (Bad).
* Thêm cảnh hệ quả cho từng nhánh rẽ: `S02_A2` (2A: ngách sau rèm), `S02_B2` (3A: Julian kéo rèm), `S02_B3` (3B: hợp đồng che bối rối); thêm `S06_A` (5A: ly thứ hai) và `S06_B` (5B: tiễn ra cổng, Marco) để hai lựa chọn cuối có cảnh riêng; thêm `S07_C` (xưởng đêm, chiếc hộp gỗ) làm cảnh dẫn vào `END_TAM_REM_KHEP_LAI`.
* Bỏ khối "Prompt AI"; mỗi cảnh ≈ 40s thay vì 25s. Marco chỉ có thoại ngắn.

**Sửa logic (vòng kiểm tra)**
* `S01`: Julian cầm sẵn hồ sơ lưu trữ (trước đây `S03` mở hồ sơ mà không rõ lấy từ đâu); `S03` ghi lại "vẫn cầm hồ sơ mang từ xưởng ra".
* `S05`: Marco được giới thiệu là người đã nhắn hẹn ăn tối, đến đón sớm và đứng lại sau hàng rào (khớp `S06_B`, và người chơi đường 1A chưa từng thấy Marco vẫn hiểu anh là ai); `S06_A` thêm bóng Marco rời đi để không treo nhân vật.
* `S07_C`: bức chân dung "gần hoàn tất" (trước ghi "đã hoàn tất" nhưng shot 1 còn chấm nét cuối); hộp gỗ có sẵn trên bàn.
* `END_TAM_REM_KHEP_LAI`: bỏ "tên trên biên lai" (đường Bad không có cờ `thay_sau_rem` nên chưa từng thấy biên lai) → "tên trong tập hồ sơ".
* `END_HOI_NGO_GIUA_NANG_CHIEU`: bỏ "ánh đèn hiên tràn vào ngách" (rèm ở xưởng, hai người đang ở hiên) → "hôm sau … ánh nắng tràn vào ngách"; `END_BI_MAT_DUOC_THA_THU`: bỏ "cửa kính xưởng không còn bị khóa" (chưa có chi tiết khóa nào).
* Thẻ tập: thêm `S06_B` vào danh sách cảnh Marco xuất hiện.

**Thời lượng ước tính** (cảnh ≈ 40s, kết ≈ 22s): ngắn nhất ≈ 262s (2B: S01, S02_A, S03, S04_x, S05, S06_x + kết, không phải Bad) · trung vị ≈ 302s (thêm một cảnh hệ quả ở S02 hoặc cảnh S07_C) · dài nhất ≈ 342s (đường Bad qua 3B: S01, S02_B, S02_B3, S03, S04_x, S05, S06_B, S07_C).

**Số liệu:** 14 cảnh (S01, S02_A, S02_A2, S02_B, S02_B2, S02_B3, S03, S04_A, S04_B, S04_C, S05, S06_A, S06_B, S07_C) + 3 kết cục = **17** (không tính ô kiểm tra); 5 lựa chọn (mỗi đường 4 lựa chọn), 2 cờ.

**Lựa chọn yếu nhất:** LỰA CHỌN 5 — nếu người chơi đã đặt `tin_julian` ở 4A thì 5A là thừa; 4B và 4C không đặt cờ nên chỉ đổi cảnh.

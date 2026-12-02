# KỊCH BẢN PHÂN NHÁNH — ÁNH NHÌN SAU TẤM RÈM NHUNG

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Ánh Nhìn Sau Tấm Rèm Nhung (Tổng tà.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật châu Âu (Clara, Julian) |
| Thể loại · cơ chế | Tổng tài châu Âu – Tình cảm sâu nặng & bí mật – Ghen tuông, ép sát & bẻ lái · nhà phục chế tranh cổ Clara chạm mặt tổng tài Julian — người từng biến mất khỏi cuộc đời cô không lời từ biệt; bức tranh vô giá cô đang phục chế là bức chân dung duy nhất anh từng vẽ cho cô; Julian bị gia đình ép rời đi và âm thầm giữ cho Clara công việc, an toàn và viện phí của mẹ cô |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Xưởng phục chế tranh bên cửa sổ lớn, chiều muộn (S01, S02) · B: Ban công đá nhìn ra thung lũng lúc hoàng hôn (S03) · C: Hiên vườn / sân lát đá cạnh cửa kính xưởng, chạng vạng (S04) |
| Nhân vật | Clara (nhà phục chế tranh) · Julian (tổng tài tập đoàn nghệ thuật) · Người quản lý phòng tranh/Khách mời (xuất hiện thoáng qua) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_HOI_NGO_GIUA_NANG_CHIEU` · `END_BI_MAT_DUOC_THA_THU` (bản gốc chưa ghi loại và điều kiện dẫn tới từng kết) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Xưởng phục chế · chiều muộn · Julian bước vào, nhận ra bức tranh"] --> C1{"LỰA CHỌN 1 · cuối S01"}
    C1 -->|"1A · Bình thản, yêu cầu Julian rời xưởng"| S2["S02 · Đối diện bên giá vẽ · Julian áp sát bàn làm việc"]
    C1 -->|"1B · Quay lại, chất vấn lý do anh xuất hiện"| S2
    C1 -->|"1C · Đặt cọ xuống, nhắc người đàn ông khác"| S2
    S2 --> C2{"LỰA CHỌN 2 · cuối S02"}
    C2 -->|"2A · Đẩy nhẹ vai Julian để tạo khoảng cách"| S3["S03 · Twist bức họa và sự thật · ban công đá hoàng hôn"]
    C2 -->|"2B · Hỏi thẳng lý do anh biến mất"| S3
    C2 -->|"2C · Chuyển sang hợp đồng phục chế bức tranh"| S3
    S3 --> C3{"LỰA CHỌN 3 · cuối S03"}
    C3 -->|"3A · Chạm nhẹ tay lên tay Julian"| S4["S04 · Ánh sáng dịu trên hiên vườn · chạng vạng ấm áp"]
    C3 -->|"3B · Thừa nhận còn yêu nhưng cần thời gian"| S4
    C3 -->|"3C · Cùng Julian quay lại hoàn tất bức tranh"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"bản gốc chưa ghi · kết 1"| E_A(["ENDING 1 · Hội Ngộ Giữa Nắng Chiều"])
    K -->|"bản gốc chưa ghi · kết 2"| E_B(["ENDING 2 · Bí Mật Được Tha Thứ"])
    style K fill:#eee,stroke:#999
```

### Tuyến nhân vật
* **Clara:** váy sơ mi/váy lụa màu ngà hoặc xanh ô liu nhạt, tóc búi lỏng, ánh mắt nhạy cảm nhưng tự tôn cao.
* **Julian:** vest tối màu/sơ mi mở cúc cổ phong cách châu Âu hiện đại, đồng hồ kim loại, thần thái sắc sảo, ánh nhìn nóng bỏng xen lẫn day dứt.
* **Người quản lý phòng tranh/Khách mời:** xuất hiện thoáng qua.

---

Ánh Nhìn Sau Tấm Rèm Nhung (Tổng tài châu Âu – Tình cảm sâu nặng & bí mật – Ghen tuông, ép sát & bẻ lái)

**Mở đầu / Tóm tắt:** tại một khu nghỉ dưỡng/điền trang cổ ở miền nam châu Âu, nhà phục chế tranh cổ — Clara — vô tình chạm mặt Julian — vị tổng tài tập đoàn nghệ thuật lạnh lùng, người từng biến mất khỏi cuộc đời cô ngay sau một mùa hè rực rỡ mà không lời từ biệt. Khi Julian phát hiện bức tranh vô giá mà cô đang phục chế chính là bức họa chân dung duy nhất anh từng vẽ cho cô, sự kiềm chế của anh lập tức sụp đổ.

**Twist cốt lõi:** Julian không hề bỏ rơi Clara vì danh vọng — chính gia đình anh đã ép anh rời đi bằng cách đe dọa đóng băng toàn bộ quỹ cứu trợ y tế cho mẹ của Clara, và suốt những năm qua anh âm thầm mua lại mọi phòng trưng bày có liên quan để giữ cho Clara có công việc và sự an toàn tuyệt đối.

### S01 · Xưởng phục chế tranh bên cửa sổ lớn — Chiều muộn nắng vàng (25s)
**Bối cảnh & neo không gian:** Xưởng phục chế có cửa sổ kính cao nhìn ra vườn nho/đồi châu Âu, giá vẽ đặt bức tranh cổ lớn, bàn gỗ bày cọ/bảng màu và tách cà phê, cửa gỗ dẫn ra hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh nắng chiều muộn vàng cam chiếu xiên qua khung cửa kính lên giá vẽ; tông ngà – xanh ô liu – vàng nắng – nâu gỗ tạo cảm giác lãng mạn sâu lắng nhưng đầy bất an.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Ánh chiều vàng phủ lên xưởng phục chế; Clara đang chăm chú lau bụi trên bức tranh cổ đặt trên giá vẽ.

**Shot 2 (7s · Trung cảnh):** Cửa gỗ phía sau mở ra; Julian bước vào, bước chân khựng lại khi nhận ra gương mặt trên bức tranh và người đang đứng trước nó.

**Shot 3 (6s · Cận cảnh):** Bàn tay cầm cọ của Clara khựng giữa không trung khi cảm nhận được ánh nhìn quen thuộc phía sau.

**Shot 4 (6s · Cận mặt & thoại):**

**Julian:** "Đã lâu không gặp, Clara. Em vẫn giữ thói quen làm việc tới tận lúc mặt trời lặn à?"

**Clara:** "Có những chuyện nên khép lại ở quá khứ, Julian. Nhất là khi người bước đi đã chọn không ngoảnh lại."

**[LỰA CHỌN 1]**
* **1A** · Giữ vẻ bình thản chuyên nghiệp, yêu cầu Julian rời khỏi xưởng → `S02`.
* **1B** · Quay lại đối diện trực tiếp, chất vấn lý do anh xuất hiện ở đây → `S02`.
* **1C** · Đặt cọ xuống bàn, cố tình nhắc tới người đàn ông khác đang đợi mình ở thị trấn → `S02`.

### S02 · Đối diện bên giá vẽ — Vẫn trong xưởng phục chế (25s)
**Bối cảnh & neo không gian:** Giữ nguyên giá vẽ bức tranh, bàn gỗ bày cọ/bảng màu và cửa sổ nắng chiều bên cạnh.

**Ánh sáng & màu sắc:** Ánh nắng chiều tà đỏ vàng hắt ngang gương mặt hai nhân vật, làm nổi bật sự căng thẳng và lực hút cảm xúc khó che giấu.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Julian bước tới sát bàn làm việc, ánh mắt lướt qua nét bút phục chế rồi dừng lại ở đôi mắt Clara.

**Shot 2 (6s · Cận cảnh):** Bàn tay Julian chống nhẹ lên mép bàn gỗ ngay sát chỗ Clara đứng, tạo cảm giác áp sát nhưng vẫn chừng mực.

**Shot 3 (6s · Trung cảnh):** Clara hơi ngẩng cằm, giọng run nhẹ vì tức giận pha lẫn xúc động cũ.

**Shot 4 (6s · Cận mặt & thoại):**

**Julian:** "Em nghĩ anh muốn rời đi sao? Nếu có thể chọn lại, anh đã không bao giờ buông tay em."

**Clara:** "Lời giải thích muộn màng nghe hay lắm. Nhưng lúc em cần anh nhất, anh ở đâu?"

**[LỰA CHỌN 2]**
* **2A** · Đẩy nhẹ vai Julian để tạo khoảng cách, không cho anh chạm vào lòng mình → `S03`.
* **2B** · Hỏi thẳng về lý do anh biến mất sau mùa hè năm đó → `S03`.
* **2C** · Chuyển chủ đề sang hợp đồng phục chế bức tranh để che giấu sự bối rối → `S03`.

### S03 · TWIST BỨC HỌA & SỰ THẬT — Ban công đá nhìn ra thung lũng lúc hoàng hôn (25s)
**Bối cảnh & neo không gian:** Ban công đá có lan can sắt mảnh nhìn ra thung lũng ánh hoàng hôn tím hồng – cam nhạt, cửa kính mở ra xưởng phía sau.

**Ánh sáng & màu sắc:** Ánh hoàng hôn chuyển sắc ấm – tím dịu, tạo khoảng lặng sâu lắng khi bí mật được mở ra.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Julian đưa Clara ra ban công, mở tấm ảnh/hồ sơ lưu trữ cho thấy hóa đơn viện phí của mẹ cô đã được thanh toán suốt nhiều năm dưới một cái tên ẩn danh.

**Shot 2 (7s · Cận cảnh):** Gương mặt Clara thoáng sững sờ, hàng mi khẽ rung khi nhận ra người cô từng oán trách chính là người âm thầm giữ mạng sống cho mẹ mình.

**Shot 3 (6s · Cận mặt & thoại):**

**Julian:** "Anh không đủ quyền lực để chống lại gia đình ngay lúc đó, nhưng anh đủ khả năng giữ an toàn cho em."

**Clara:** "Anh... anh đã giấu chuyện này bao lâu rồi?"

**Julian:** "Từ ngày anh rời đi. Mỗi tháng đều vậy."

**Shot 4 (6s · Lia máy ngang):** Julian nhẹ nhàng đặt tay lên lan can sát tay Clara, ánh mắt tràn đầy mong đợi.

**[LỰA CHỌN 3]**
* **3A** · Chạm nhẹ tay lên tay Julian, để sự dịu dàng thay lời xin lỗi → `S04`.
* **3B** · Giữ nhịp thở sâu, thừa nhận mình vẫn còn yêu anh nhưng cần thời gian → `S04`.
* **3C** · Cùng Julian quay lại xưởng để hoàn tất bức tranh dang dở → `S04`.

### S04 · Ánh sáng dịu trên hiên vườn — Chạng vạng ấm áp (25s)
**Bối cảnh & neo không gian:** Khoảng sân lát đá cạnh cửa kính xưởng khi đèn ngoài sân bật sáng dịu, bàn nhỏ đặt hai ly đồ uống và khung cảnh thung lũng hoàng hôn phía sau.

**Ánh sáng & màu sắc:** Ánh đèn sân vàng ấm hòa với sắc chiều muộn dịu nhẹ, khép lại cuộc hội ngộ đầy sóng gió bằng sự ấm áp.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Hai ly đồ uống đặt trên bàn nhỏ cạnh cửa kính sáng đèn; Clara và Julian đứng cạnh nhau nhìn ra thung lũng.

**Shot 2 (6s · Trung cảnh):** Clara mỉm cười nhẹ, không còn vẻ phòng bị gay gắt như lúc đầu.

**Shot 3 (6s · Cận cảnh):** Ánh mắt Julian dõi theo Clara đầy trân trọng và dịu dàng.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong không khí yên bình.

→ kết cục: `END_HOI_NGO_GIUA_NANG_CHIEU` / `END_BI_MAT_DUOC_THA_THU` (bản gốc chưa ghi điều kiện dẫn tới từng kết).

### CÁC KẾT CỤC

#### END_HOI_NGO_GIUA_NANG_CHIEU · ENDING 1 – Hội Ngộ Giữa Nắng Chiều *(loại: bản gốc chưa ghi)*
Hiểu lầm khép lại, cả hai cho nhau cơ hội bắt đầu lại từ sự thấu hiểu.

#### END_BI_MAT_DUOC_THA_THU · ENDING 2 – Bí Mật Được Tha Thứ *(loại: bản gốc chưa ghi)*
Lời thú nhận muộn màng mở ra một chương mới trọn vẹn hơn cho cả hai.

---

### Ghi chú lệch chuẩn
* **Cả 3 lựa chọn đều hội tụ:** mọi phương án của lựa chọn 1, 2, 3 dẫn tới cùng một cảnh tiếp theo, bản gốc không ghi khác biệt nào giữa các nhánh (checker sẽ báo FAKE/reconverging). Bản gốc không có cờ.
* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê `END_HOI_NGO_GIUA_NANG_CHIEU` / `END_BI_MAT_DUOC_THA_THU` sau S04, không nói lựa chọn nào dẫn tới kết nào, nên sơ đồ đi qua ô "Kiểm tra: bản gốc chưa ghi điều kiện". Bản gốc cũng không ghi loại kết và không có câu gợi ý chơi lại.
* **Tên kết** lấy theo mã `END_` của bản gốc, thêm dấu; bản gốc không ghi tên hiển thị.
* **Lựa chọn không có tiêu đề câu hỏi** trong bản gốc, nên ghi là `LỰA CHỌN n`.
* **Tên truyện không khớp nội dung:** "Tấm Rèm Nhung" không xuất hiện ở bất kỳ cảnh nào (bối cảnh là xưởng phục chế, ban công, hiên vườn).
* **Bối cảnh S03 → S04:** S03 ở ban công đá, S04 ở sân lát đá cạnh cửa kính xưởng; lựa chọn 3C ("quay lại xưởng") không khớp rõ với việc S04 diễn ra ở sân ngoài.
* **Chi tiết gài chưa trả:** "người đàn ông khác đang đợi ở thị trấn" (1C) không được nhắc lại; "Người quản lý phòng tranh/Khách mời" nằm trong danh sách nhân vật nhưng không xuất hiện ở cảnh nào; việc Julian mua lại các phòng trưng bày (twist cốt lõi) không xuất hiện trong cảnh S03, chỉ nhắc về hóa đơn viện phí.
* **Thời lượng:** 4 cảnh × 25s = 100s mỗi đường, chưa có cảnh kết riêng; ngắn hơn gợi ý (đường ngắn nhất ≥ 180s, trung vị ~300s).

### Prompt AI (Kịch bản 36)

Anchor: Southern European hillside art restoration studio and stone balcony from golden late afternoon to warm twilight, tall glass windows overlooking vineyard hills, easel with large vintage painting, wooden table with brushes and coffee cup, wrought-iron balcony railing, warm golden afternoon sun shifting to soft amber-violet twilight, ivory-olive green-warm gold palette, passionate European executive romance FMV style, consistent characters: sensitive poised woman in ivory silk blouse with loose updo, charismatic European CEO in tailored dark suit with open collar and metal watch.

S01: Wide shot of sunlit restoration studio in late afternoon as woman cleans vintage painting on easel, medium shot of CEO stepping through door freezing upon seeing painting and her, close-up of brush hand pausing mid-air.

S02: Medium shot of CEO stepping close to worktable gazing intensely at woman, close-up of CEO's hand resting near edge of table creating close tension, tight emotional dialogue.

S03: Medium shot on stone balcony at twilight as CEO shows medical payment records, close-up of woman's stunned emotional realization with teary eyes, gentle lateral pan as CEO places hand near hers on railing.

S04: Wide shot on stone patio beside lit studio window at dusk with two drinks on small table, medium shot of woman smiling softly beside CEO, close-up of tender devoted gaze, slow pullback.

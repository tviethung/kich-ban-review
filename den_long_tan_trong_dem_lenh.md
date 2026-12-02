# KỊCH BẢN PHÂN NHÁNH — ĐÈN LỒNG TÀN TRONG ĐÊM LỆNH

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Đèn Lồng Tàn Trong Đêm Lệnh (Cổ tra.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · cổ trang, tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Cổ trang – Sinh tử cách biệt – Yêu sâu đậm & hy sinh/bảo toàn – Twist người giữ lệnh bài · 2 lựa chọn/cảnh · Trước giờ thi hành sắc lệnh vì mật thư bị đánh tráo, Lục Diên nhận phần nặng nhất để giữ mạng cho Vân Khê; Vân Khê quyết không trốn chạy mà lật lại hồ sơ trước khi rạng sáng |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Hành lang điện cổ lúc nửa đêm (cột gỗ, đèn lồng, bàn nhỏ đặt mật thư và ngọc bội; dùng cho S01–S02) · B: Bậc thềm hành lang nhìn ra sân phủ lúc rạng sáng (S03–S04) |
| Nhân vật | `van_khe` Vân Khê (cổ phục ngọc bích/trắng ngà, áo choàng lụa sẫm, trâm cài đơn giản) · `luc_dien` Lục Diên (võ quan/thị vệ, đen – xám khói thêu chỉ bạc) · kẻ ra lệnh / cấp trên (không có tạo hình riêng trong bản gốc) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_SONG_TIEP_VIET_SU_THAT` (chọn 3A) · `END_SINH_TU_KHONG_ROI` (chọn 3B) · bản gốc chưa ghi loại |

**Mở đầu / Tóm tắt:** Tại hành lang điện cổ phủ sương đêm, nữ quan/người hầu cận Vân Khê và vị tướng quân/thị vệ lạnh lùng nhưng thâm tình Lục Diên đứng trước giờ thi hành lệnh trừng phạt liên quan đến một mật thư hoàng tộc bị đánh tráo. Khi án tử đã cận kề người được cho là đứng đầu liên đới, Lục Diên lặng lẽ đứng ra nhận phần trách nhiệm nặng nhất để giữ mạng cho Vân Khê, còn Vân Khê lại quyết không trốn chạy mà tìm cách lật lại hồ sơ trước khi rạng sáng điểm.

**Twist cốt lõi:** Kẻ đứng sau việc tráo mật thư không phải Vân Khê cũng không phải Lục Diên — chính người cấp trên/người ra lệnh trực tiếp đã dựng lên ván cờ sinh tử để ép Lục Diên giao nộp ngọc bội/chứng cứ trung thành; hơn thế nữa, Lục Diên đã lén tráo đổi thẻ bài/độc dược ngay từ đêm trước để nếu một trong hai người phải gục ngã, người còn lại vẫn sống sót và mang theo sự thật đi tiếp.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Hành lang điện cổ nửa đêm: sắc lệnh hạ · Lục Diên nhận hết tội"] --> C1{"LỰA CHỌN 1: Giữ tay hay dò mật thư?"}
    C1 -->|"1A · Giữ chặt tay Lục Diên và đòi cùng gánh"| S2A["S02_A · A: Vân Khê đứng sát Lục Diên · ánh mắt anh chùng xuống thương xót"]
    C1 -->|"1B · Dò tìm kẽ hở trong mật thư"| S2B["S02_B · A: Vân Khê chỉ ra nét bút lạ · Lục Diên khựng lại"]
    S2A --> S2
    S2B --> S2
    S2["S02 · A · Bàn mật thư: dấu vết tráo thẻ bài · Lục Diên đã sắp đặt đường lui"] --> C2{"LỰA CHỌN 2: Phá sắp đặt hay ở bên anh?"}
    C2 -->|"2A · Cầm thẻ bài ra bậc thềm tự đối diện kẻ ra lệnh"| S3A["S03_A · B: bậc thềm rạng sáng · sự thật về kẻ đứng sau vỡ òa"]
    C2 -->|"2B · Ở bên Lục Diên, hỏi rõ ai cài bẫy"| S3B["S03_B · B: bậc thềm rạng sáng · kẻ ra lệnh lộ diện"]
    S3A --> S3
    S3B --> S3
    S3["S03 · B · TWIST: kẻ ra lệnh dựng ván cờ · Lục Diên đổi phần độc/lệnh bài"] --> C3{"LỰA CHỌN 3: Sống tiếp hay ở lại?"}
    C3 -->|"3A · Nhận chứng cứ, sống để phơi bày sự thật"| S4A["S04_A · B: nắng đầu ngày · Vân Khê kiên định đẫm nỗi nhớ"]
    C3 -->|"3B · Nắm tay Lục Diên, không rời ranh giới sinh tử"| S4B["S04_B · B: nắng đầu ngày · hai người đứng cạnh nhau"]
    S4A --> E1(["ENDING 1 · Sống Tiếp Viết Sự Thật"])
    S4B --> E2(["ENDING 2 · Sinh Tử Không Rời"])
```

### Tuyến nhân vật

* **Vân Khê:** Cổ phục thanh nhã tông ngọc bích/trắng ngà pha áo choàng lụa sẫm màu, trâm cài tóc đơn giản, ánh mắt ban đầu lo âu, run rẩy trước sắc lệnh sinh tử nhưng ánh nhìn hướng về Lục Diên luôn chứa đầy sự gắn bó và quyết tâm; khi sự thật vỡ òa, ánh mắt cô bừng lên sự xót xa lẫn kiên định.

* **Lục Diên:** Cổ phục võ quan/thị vệ sắc đen – xám khói thêu chỉ bạc trầm, đai lưng da/kim loại sẫm, dáng đứng thẳng tắp, trầm mặc và uy nghiêm, ánh nhìn khi hướng về Vân Khê luôn dịu xuống đầy trân trọng dù biết ranh giới sinh tử đang đến gần.

---

### S01 · Hành lang điện cổ lúc nửa đêm — Sắc lệnh và lằn ranh sinh tử (25s)

**Bối cảnh & neo không gian:** Hành lang gỗ cổ kiểu cung đình/phủ đệ có cột son/gỗ sẫm màu, đèn lồng giấy vàng ấm treo dọc hành lang, bàn nhỏ đặt mật thư và chiếc chén/ngọc bội, cửa gỗ lớn mở ra sân phủ phủ sương đêm.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng trầm hòa sắc sương đêm xanh lạnh ngoài sân phủ; tông đen cổ phục – vàng đèn lồng – xanh sương tạo không khí trang nghiêm, bi tráng và căng thẳng.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Sương đêm phủ kín sân điện; Vân Khê đứng gần bàn nhỏ trên hành lang, Lục Diên đứng cạnh cột gỗ đối diện với thần thái trầm mặc.

**Shot 2 (7s · Trung cảnh):** Ánh đèn lồng lay nhẹ trong gió đêm; Vân Khê nắm chặt tay áo lụa, ánh mắt nhìn Lục Diên đầy lo sợ cho số phận cả hai.

**Shot 3 (6s · Cận cảnh):** Chiếc ngọc bội/mật thư đặt trên bàn gỗ nhỏ — vật chứng gắn liền với sắc lệnh đang đếm ngược thời gian.

**Shot 4 (6s · Cận mặt & thoại):**

**Vân Khê (giọng run nhẹ nhưng kiên định):** "Lệnh bài đã hạ... chàng định để bản thân gánh hết tội danh này sao?"

**Lục Diên:** "Chỉ cần nàng được bình yên bước qua rạng sáng, ta có ngã xuống cũng không hối tiếc."

**[LỰA CHỌN 1 — rẽ nhánh sang S02]**

* **1A** · Nhánh Giữ Chặt Tay Lục Diên & Đòi Cùng Gánh: Vân Khê bước tới cầm lấy ngọc bội trên bàn, không chấp nhận để Lục Diên tự nhận phần chết về mình. → `S02_A`

* **1B** · Nhánh Dò Tìm Kẽ Hở Trong Mật Thư: Vân Khê mở lại mật thư trên bàn, bình tĩnh tìm dấu vết của kẻ đã tráo đổi nội dung. → `S02_B`

### S02_A · Biến thể S02 theo 1A — Nhánh Giữ Chặt Tay Lục Diên & Đòi Cùng Gánh

**Trạng thái & cách ghép clip:** Kiên cường, không cam chịu buông tay người mình thương trước nghịch cảnh.

**Cảnh tiếp theo (S02_A):** Vẫn tại hành lang điện cổ, Vân Khê đứng sát bên Lục Diên; ánh mắt anh chùng xuống vì thương xót khi thấy cô cố chấp giữ lấy ranh giới sinh tử.

### S02_B · Biến thể S02 theo 1B — Nhánh Dò Tìm Kẽ Hở Trong Mật Thư

**Trạng thái & cách ghép clip:** Tỉnh táo giữa cơn nguy cấp, tìm đường sống thay vì tuyệt vọng.

**Cảnh tiếp theo (S02_B):** Vẫn tại hành lang điện cổ, Vân Khê chỉ ra nét bút/dấu ấn lạ trên mật thư; Lục Diên khựng lại khi nhận ra cô đã chạm tới phần sự thật anh giấu kín.

### S02 · Bên bàn mật thư giữa sương đêm — Khi sự thật về tráo đổi lộ diện (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn nhỏ đặt mật thư và chiếc ngọc bội, cột gỗ sẫm màu, đèn lồng vàng ấm và sân phủ sương đêm phía sau.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng ấm chiếu rõ sự đối đầu giữa lòng trung thành, tình cảm sâu đậm và sắc lệnh lạnh lẽo.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Lục Diên bước tới gần bàn nhỏ, che chắn cho Vân Khê khi ánh sáng tuần tra/đèn sảnh lướt qua ngoài sân.

**Shot 2 (6s · Cận cảnh):** Vân Khê phát hiện dấu vết tráo đổi trên mật thư và chiếc chén/thẻ bài đặt cạnh ngọc bội.

**Shot 3 (6s · Trung cảnh):** Lục Diên khẽ nhắm mắt một nhịp, ánh nhìn dành cho Vân Khê vừa dịu dàng vừa chất chứa nỗi đau của kẻ đã sắp đặt đường lui cho người yêu.

**Shot 4 (6s · Cận mặt & thoại):**

**Vân Khê:** "Chàng đã tráo đổi thẻ bài từ trước... để người phải nhận phần nguy hiểm là chàng sao?"

**Lục Diên:** "Ta chỉ làm điều duy nhất khiến ta có thể yên lòng khi nhìn nàng sống tiếp."

**[LỰA CHỌN 2 — rẽ nhánh sang S03]**

* **2A** · Nhánh Phá Vỡ Sắp Đặt Của Lục Diên: Vân Khê cầm lấy thẻ bài/chứng cứ bước ra phía bậc thềm sân phủ để tự mình đối diện kẻ ra lệnh. → `S03_A`

* **2B** · Nhánh Giữ Trọn Lời Hứa Bên Lục Diên: Vân Khê đứng sát bên Lục Diên, hỏi rõ ai mới là người đã cài bẫy hai người vào ván cờ này. → `S03_B`

### S03_A · Biến thể S03 theo 2A — Nhánh Phá Vỡ Sắp Đặt Của Lục Diên

**Trạng thái & cách ghép clip:** Chủ động giành lại thế chủ động, không để Lục Diên hy sinh một mình.

**Cảnh tiếp theo (S03_A):** Ra bậc thềm hành lang nhìn ra sân phủ lúc rạng sáng; sự thật về kẻ đứng sau tráo mật thư vỡ òa, đẩy cảm xúc lên đỉnh điểm.

### S03_B · Biến thể S03 theo 2B — Nhánh Giữ Trọn Lời Hứa Bên Lục Diên

**Trạng thái & cách ghép clip:** Đồng lòng đối mặt sự thật, làm rõ kẻ chủ mưu trước khi rạng sáng tới.

**Cảnh tiếp theo (S03_B):** Ra bậc thềm hành lang nhìn ra sân phủ lúc rạng sáng; cú twist về người ra lệnh lộ diện, khiến ranh giới sinh tử giữa hai người trở nên mong manh hơn bao giờ hết.

### S03 · TWIST KẺ RA LỆNH & RANH GIỚI SINH TỬ — Bậc thềm hành lang nhìn ra sân phủ lúc rạng sáng (25s)

**Bối cảnh & neo không gian:** Bậc thềm gỗ đá của hành lang điện cổ nhìn ra sân phủ rộng khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh sương sớm và cửa điện mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm bật lên cú bẻ lái khi kẻ chủ mưu lộ diện và lằn ranh sống – chết được phơi bày.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Vân Khê và Lục Diên bước ra bậc thềm hành lang khi sắc lệnh cuối cùng vang lên giữa sân phủ mờ sương.

**Shot 2 (7s · Cận cảnh):** Dấu ấn trên mật thư cho thấy chính kẻ ra lệnh ban đầu mới là người đã dựng màn kịch tráo thư để thâu tóm quyền lực, còn Lục Diên đã đổi phần độc/lệnh bài để giữ mạng cho Vân Khê.

**Shot 3 (6s · Cận mặt & thoại):**

**Vân Khê (giọng nghẹn ngào, xót xa):** "Hóa ra tất cả chỉ là một ván cờ... mà chàng lấy tính mạng mình làm quân thí để đổi lấy bình yên cho thiếp!"

**Lục Diên (giọng trầm ấm, kiên định):** "Sống tiếp cho tốt, Vân Khê... phần còn lại của đêm nay, cứ để ta gánh."

**Shot 4 (6s · Lia máy ngang):** Lục Diên bước lên một nhịp chắn trước gió sớm, ánh mắt nhìn Vân Khê đầy yêu thương trước khi ranh giới sinh tử khép lại.

**[LỰA CHỌN 3 — rẽ nhánh sang S04]**

* **3A** · Nhánh Chọn Giữ Mạng Sống & Mang Sự Thật Đi Tiếp: Vân Khê nuốt nước mắt, nhận lấy chứng cứ và lời gửi gắm của Lục Diên để sống sót phơi bày sự thật. → `S04_A`

* **3B** · Nhánh Không Chịu Tách Rời Dù Nghịch Cảnh: Vân Khê bước sát lại nắm chặt tay Lục Diên, thà cùng đứng ở ranh giới sinh tử chứ không rời xa người thương. → `S04_B`

### S04_A · Biến thể S04 theo 3A — Nhánh Chọn Giữ Mạng Sống & Mang Sự Thật Đi Tiếp

**Trạng thái & cách ghép clip:** Đau đớn tột cùng nhưng giữ trọn lời hứa với người đã bảo vệ mình.

**Cảnh tiếp theo (S04_A):** Sân phủ hành lang khi ánh nắng đầu ngày ló dạng; Vân Khê đứng lặng nhìn về phía trước với ánh mắt kiên định nhưng đẫm nỗi nhớ → Dẫn tới END_SONG_TIEP_VIET_SU_THAT.

### S04_B · Biến thể S04 theo 3B — Nhánh Không Chịu Tách Rời Dù Nghịch Cảnh

**Trạng thái & cách ghép clip:** Tình cảm vượt trên cả sự sinh tồn, tạo nên dư âm bi tráng khó phai.

**Cảnh tiếp theo (S04_B):** Sân phủ hành lang khi ánh nắng đầu ngày ló dạng; Vân Khê và Lục Diên đứng cạnh nhau trước ánh bình minh lạnh lẽo → Dẫn tới END_SINH_TU_KHONG_ROI.

### S04 · Ánh sáng đầu ngày trên sân phủ — Khi ranh giới sinh tử khép lại (25s)

**Bối cảnh & neo không gian:** Bậc thềm và hành lang điện cổ nhìn ra sân phủ khi sương đêm tan dần dưới ánh sáng đầu ngày dịu lạnh, đèn lồng tắt dần và cột gỗ gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh bạc hòa sắc vàng nhạt nhạt nhòa, mang sắc thái bi tráng, sâu lắng.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh sáng đầu ngày rọi xuống bậc thềm hành lang; không gian tĩnh lặng và trầm mặc sau đêm dài.

**Shot 2 (6s · Trung cảnh):** Dáng đứng và nhịp thở lặng lẽ của nhân vật trên bậc thềm nhìn ra sân phủ.

**Shot 3 (6s · Cận cảnh):** Ánh mắt sâu thẳm, đượm nỗi niềm nhưng vững vàng khép lại cảnh phim.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong ánh sáng buổi sớm.

### CÁC KẾT CỤC

#### END_SONG_TIEP_VIET_SU_THAT · ENDING 1 – Sống Tiếp Viết Sự Thật *(bản gốc chưa ghi loại)*
**Thoại kết:**

**Vân Khê:** "Thiếp sẽ sống... để từng lời chàng từng giữ kín được phơi bày dưới ánh sáng."

**Lục Diên:** "Vậy là ta đã không chọn sai."

**Lời dẫn (VO / Dòng kết):** "Có những sự cách biệt không xóa nhòa được tình yêu, mà biến nỗi đau thành ngọn lửa giữ cho người ở lại đủ mạnh mẽ để bước tiếp."

#### END_SINH_TU_KHONG_ROI · ENDING 2 – Sinh Tử Không Rời *(bản gốc chưa ghi loại)*
**Thoại kết:**

**Vân Khê:** "Nếu ranh giới này không thể bước qua... thì thiếp chọn ở lại cùng chàng."

**Lục Diên:** "Một đời này, có nàng đi cùng cũng đã đủ."

**Lời dẫn (VO / Dòng kết):** "Giữa ranh giới sinh tử của chốn cung đình lạnh lẽo, họ chọn giữ trọn lời thề đến hơi thở cuối cùng."

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Lựa chọn 1 và 2 hội tụ:** 1A/1B chỉ đổi biến thể mở đầu S02 (`S02_A`/`S02_B`), 2A/2B chỉ đổi biến thể mở đầu S03; cả hai đều quay về cùng S02/S03. Bản gốc không có cờ, nên chưa có lựa chọn nào đổi kết.
* **Kết chỉ phụ thuộc lựa chọn 3:** 3A → `END_SONG_TIEP_VIET_SU_THAT`, 3B → `END_SINH_TU_KHONG_ROI` (bản gốc có ghi rõ). Bản gốc chưa ghi loại kết (True/Bad/…).
* **S04 dùng chung:** bản gốc chỉ viết một bộ shot S04; `S04_A`/`S04_B` khác nhau ở mô tả "Cảnh tiếp theo" và lời kết, chưa có shot riêng.
* **Kẻ ra lệnh chưa có hình:** twist nói chính cấp trên/người ra lệnh dựng ván cờ nhưng bản gốc không có nhân vật, tạo hình hay shot cho người này (chỉ "sắc lệnh vang lên" và "dấu ấn trên mật thư"); phần tiêu đề nhắc "người giữ lệnh bài" nhưng không có cảnh nào kể rõ.
* **Chi tiết gài chưa trả:** "thẻ bài/độc dược" không rõ là vật nào (bản gốc ghi "thẻ bài/độc dược", "chén/thẻ bài", "phần độc/lệnh bài"); vì sao ngọc bội/chứng cứ trung thành bị đòi; Lục Diên ở kết 1 sống hay chết (có thoại kết nhưng 3A nói "gánh phần còn lại của đêm nay") chưa ghi.
* **Chuyển cảnh S02 → S03:** 2A (bước ra bậc thềm) và 2B (đứng sát bên, hỏi rõ) đều sang cùng cảnh rạng sáng; bản gốc chưa ghi khác biệt ngoài lời mô tả.
* **Lỗi chữ trong bản gốc giữ nguyên:** "phủ phủ sương đêm" (S01), "vàng nhạt nhạt nhòa" (S04).
* **Thời lượng:** 4 cảnh × 25s ≈ 100s (+ kết); dưới gợi ý ≥ 180s. Chưa có kết chết sớm.
* **Prompt AI** của bản gốc được giữ ở cuối trang.

### Prompt AI (bản gốc, giữ nguyên)

**Anchor:** Ancient East Asian palace courtyard corridor and stone steps from misty midnight to pale early morning light, dark wooden pillars, glowing warm amber paper lanterns, low wooden table with royal scroll and jade pendant, misty courtyard outside, warm lantern gold against cool misty blue-grey and pale dawn light, dark brocade-jade-lantern gold palette, tragic historical FMV style, consistent characters: poised devoted woman in pale jade-ivory traditional robe with dark silk cloak and simple hairpin shifting from anxious devotion to sorrowful resolve, stoic loyal guard in dark charcoal-black traditional attire with subtle silver embroidery and warm restrained gaze.

**S01:** Wide shot of misty midnight palace corridor with woman near low table and dark-robed guard standing by wooden pillar, medium shot as woman clutches silk sleeve in quiet anxiety while guard stands calmly.

**S02:** Medium shot beside low table as woman spots altered scroll mark and jade pendant while guard watches with tender sorrow, close-up of her eyes faltering as hidden sacrifice dawns.

**S03:** Medium shot on palace courtyard steps at dawn as lantern light meets pale morning mist and hidden truth is revealed, close-up of tearful sorrowful gaze and stoic devotion, lateral pan along steps.

**S04:** Wide shot along palace corridor steps in pale early morning light overlooking misty courtyard, medium shot of quiet stoic posture, close-up of deep poignant eyes, slow pullback.

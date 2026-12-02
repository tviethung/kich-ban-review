# KỊCH BẢN PHÂN NHÁNH — ĐÊM ĐẤU GIÁ MA PHÁP Ở HỌC VIỆN VESPERA

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Đêm Đấu Giá Ma Pháp Ở Học Viện Vesp….txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · bối cảnh học viện phép thuật châu Âu, tên Béatrice / Adrian |
| Thể loại · cơ chế | Học viện phép thuật châu Âu – Hai phe đối địch & ghen tuông ngầm – Twist người cài bẫy – 2 lựa chọn/cảnh · Tại học viện phép thuật Vespera nơi hai dòng truyền thừa đối lập cùng tranh giành quyền kiểm soát thư viện cổ, nữ học viên — Béatrice — bị đẩy vào ván cược công khai trước mặt Adrian — thủ lĩnh phe đối địch lạnh lùng, kiêu ngạo nhưng luôn để mắt tới cô một cách đầy chiếm hữu. Khi nguồn ma lực của Béatrice đột ngột suy yếu ngay trước vòng thử thách, ai cũng nghĩ cô sắp thất bại và bị tước quyền thừa kế. |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Sảnh đấu phép thuật lúc nửa đêm (S01, S02) · B: Hành lang kính vòm lúc rạng sáng (S03) · C: Hành lang đá ánh sáng đầu ngày (S04) |
| Nhân vật | Béatrice (nữ học viên; đồng phục học viện cách tân, vest/corset nhung đỏ sẫm hoặc đen huyền, nhẫn đá thạch anh sẫm) · Adrian (thủ lĩnh phe đối địch; sơ mi tối màu, măng-tô dạ đen, khuy cài bạc khắc biểu tượng học viện) · Người bạn đồng minh thân thiết nhất của Béatrice (kẻ cài bẫy, chỉ lộ ở S03) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_DOI_THU_HOA_NGUOI_THUONG` (chọn 3A) · `END_LIEN_MINH_THUONG_DINH` (chọn 3B) — bản gốc chưa ghi loại (True/Bad/…) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · nửa đêm: Béatrice trong vòng ma trận, ma lực suy yếu · Adrian: nên rút lui trước khi thành trò cười"] --> C1{"LỰA CHỌN 1"}
    C1 -->|"1A · Khiêu khích và quyến rũ đánh lạc hướng"| S2A["S02_A · A: Khoảng cách thu hẹp · ghen tuông ngầm của Adrian lộ rõ"]
    C1 -->|"1B · Tính toán, phản đòn lạnh lùng"| S2B["S02_B · A: Adrian nhận ra ma lực bị tác động từ bên ngoài và nhập cuộc"]
    S2A --> S2["S02 · A: Sát mép vòng ma trận · Adrian giữ cổ tay Béatrice, tiếp sức cho cổ vật"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2"}
    C2 -->|"2A · Thuận theo dòng năng lượng của Adrian"| S3A["S03_A · B: Hành lang kính vòm rạng sáng · kẻ cài bẫy bị vạch trần · Béatrice đối diện Adrian"]
    C2 -->|"2B · Vạch mặt kẻ cài bẫy ngay tức khắc"| S3B["S03_B · B: Sự thật về người bạn đồng minh được làm rõ · Adrian bước theo cô"]
    S3A --> S3["S03 · B: Hành lang kính vòm · dấu bùa triệt lực tan biến · Ta không làm vì lòng tốt"]
    S3B --> S3
    S3 --> C3{"LỰA CHỌN 3"}
    C3 -->|"3A · Đáp lại sự chiếm hữu bằng rung động"| S4A["S04_A · C: Hành lang đá ngập ánh sáng đầu ngày · hai người đứng cạnh nhau bên khung cửa"]
    C3 -->|"3B · Giữ thế chủ động song hành"| S4B["S04_B · C: Hành lang đá ngập ánh sáng đầu ngày · hai người cùng bước đi dưới nắng sớm"]
    S4A --> E_A(["ENDING 1 · Đối Thủ Hóa Người Thương"])
    S4B --> E_B(["ENDING 2 · Liên Minh Thượng Đỉnh"])
```

---

### Tuyến nhân vật
* **Béatrice:** đồng phục học viện phép thuật châu Âu cách tân dự đêm hội — áo sơ mi trắng cổ cao, áo vest/corset nhung đỏ sẫm hoặc đen huyền, chân váy xếp ly tối màu, vòng tay/nhẫn đá thạch anh sẫm; ánh mắt sắc bén, vừa kiêu hãnh vừa có nét quyến rũ khó lường khi muốn đánh lạc hướng đối thủ.
* **Adrian:** sơ mi tối màu cài cúc gọn gàng khoác áo vest/măng-tô dạ đen cổ điển, khuy cài bạc khắc biểu tượng học viện, thần thái lạnh lùng, ngạo nghễ nhưng ánh nhìn luôn dõi theo từng chuyển động của Béatrice với sự chiếm hữu khó giấu.

**Twist cốt lõi:** Chính người bạn đồng minh thân thiết nhất của Béatrice mới là kẻ âm thầm dùng bùa triệt lực để làm suy yếu cô nhằm chiếm lấy cổ vật; còn Adrian — kẻ bề ngoài tỏ ra châm chọc và ghen tuông ngầm khi thấy Béatrice thân thiết với người khác — đã lặng lẽ dồn năng lượng của chính mình tiếp sức cho cô ngay từ khoảnh khắc cô bước lên bục đấu.

---

### S01 · Sảnh đấu phép thuật lúc nửa đêm — Bục đá & vòng ma trận (25s)
**Bối cảnh & neo không gian:** Sảnh đá cổ điển của học viện phép thuật có cột vòm cao, vòng ma trận khắc chìm phát sáng tím xanh trên sàn ở trung tâm, bàn/bục đặt cổ vật phát sáng nhẹ ở phía trước, cửa sổ kính vòm nhìn ra màn sương đêm và cửa lớn phía sau.

**Ánh sáng & màu sắc:** Ánh sáng tím xanh ma thuật từ vòng ma trận hòa với đèn treo vàng trầm; tông đỏ sẫm – đen nhung – tím xanh tạo không khí sang trọng, bí ẩn và đầy tính khiêu khích.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Sảnh đấu nửa đêm căng thẳng; Béatrice đứng ở trung tâm vòng ma trận, Adrian đứng khoanh tay gần cột đá quan sát cô với ánh mắt sắc lạnh.

Shot 2 (7s · Trung cảnh): Khi Béatrice cố dồn ma lực, tia sáng trên tay cô chập chờn yếu đi; Adrian khẽ nhíu mày, ánh nhìn lộ rõ sự bất mãn lẫn quan tâm ngầm.

Shot 3 (6s · Cận cảnh): Chiếc nhẫn/vòng đá trên tay Béatrice lóe lên tia sáng yếu ớt rồi khựng lại, trong khi Adrian bước lên một nhịp tiến sát mép vòng ma trận.

Shot 4 (6s · Cận mặt & thoại):

**Adrian:** "Nếu ma lực của cô đã cạn, tốt nhất nên rút lui trước khi trở thành trò cười cho cả sảnh đường."

**Béatrice:** "Còn quá sớm để anh mừng. Đôi khi... người khiến anh bận tâm nhất mới là người giữ quân bài cuối."

**[LỰA CHỌN 1]** *(bản gốc: "Lựa chọn & luồng rẽ nhánh sang S02")*
* **1A** · Nhánh Khiêu Khích & Quyến Rũ Đánh Lạc Hướng: Béatrice không lùi bước mà tiến sát mép vòng ma trận, hạ giọng đầy mê hoặc và khiêu khích để kéo Adrian vào thế đối đầu tâm lý. → `S02_A`
  * Trạng thái & cách ghép clip: Béatrice dùng sự tự tin quyến rũ để che giấu việc ma lực đang bị kìm hãm, buộc Adrian lộ ra phản ứng thật.
* **1B** · Nhánh Tính Toán & Phản Đòn Lạnh Lùng: Béatrice giữ gương mặt điềm tĩnh, tung ra lời lẽ sắc bén chỉ thẳng sự can thiệp của kẻ đứng sau vòng ma trận. → `S02_B`
  * Trạng thái & cách ghép clip: Béatrice giữ thế chủ động lạnh lùng, hướng mũi nhọn nghi ngờ ra ngoài vòng đấu.

### S02_A · Cảnh tiếp theo của 1A — Vẫn tại sảnh đấu
Vẫn tại sảnh đấu, khoảng cách giữa Béatrice và Adrian thu hẹp; ánh mắt ghen tuông ngầm và sự giằng xé của Adrian lộ rõ khi cô đứng quá gần anh.

→ `S02`.

### S02_B · Cảnh tiếp theo của 1B — Vẫn tại sảnh đấu
Vẫn tại sảnh đấu, không khí căng như dây đàn; Adrian khẽ nheo mắt nhận ra ma lực của cô bị tác động từ bên ngoài và quyết định nhập cuộc.

→ `S02`.

### S02 · Sát mép vòng ma trận — Khi sự ghen tuông ngầm lộ diện (25s)
**Bối cảnh & neo không gian:** Giữ nguyên vòng ma trận tím xanh trên sàn đá, bục đặt cổ vật, cột vòm cao, cửa sổ kính vòm sương đêm và cửa lớn phía sau.

**Ánh sáng & màu sắc:** Ánh sáng tím xanh hòa sắc vàng đèn sảnh chiếu rõ sự đối đầu đầy lực hút giữa Béatrice và Adrian.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Béatrice đứng sát phía trước Adrian, ánh mắt chạm nhau thẳng thắn; khi cô khẽ nghiêng người, biểu cảm của Adrian trở nên căng cứng và chiếm hữu hơn.

Shot 2 (6s · Cận cảnh): Bàn tay Adrian đưa ra bất ngờ giữ lấy cổ tay Béatrice, truyền vào một luồng sáng dịu giúp cổ vật trên bục phản ứng trở lại.

Shot 3 (6s · Trung cảnh): Béatrice khẽ mỉm cười khi cảm nhận nguồn năng lượng lạ nhưng quen thuộc đang chảy qua tay mình, nhận ra Adrian đã âm thầm tiếp sức.

Shot 4 (6s · Cận mặt & thoại):

**Adrian:** "Đừng dùng ánh mắt đó với người khác... đặc biệt là khi cô còn chưa tự bảo vệ nổi mình."

**Béatrice:** "Anh đang ghen vì ánh nhìn của tôi, hay đang lo tôi sẽ thắng ván cược này?"

**[LỰA CHỌN 2]** *(bản gốc: "Lựa chọn & luồng rẽ nhánh sang S03")*
* **2A** · Nhánh Thuận Theo Dòng Năng Lượng Của Adrian: Béatrice giữ nguyên tay trong tay Adrian, khẽ cười đầy ẩn ý và để anh dẫn dắt luồng sức mạnh bật sáng cổ vật. → `S03_A`
  * Trạng thái & cách ghép clip: Sự ăn ý ngầm bùng nổ, biến thế yếu thành đòn phản công choáng ngợp.
* **2B** · Nhánh Vạch Mặt Kẻ Cài Bẫy Ngay Tức Khắc: Béatrice mượn luồng năng lượng vừa được tiếp thêm để lật ngược tình thế, chỉ thẳng kẻ đã gài bùa triệt lực. → `S03_B`
  * Trạng thái & cách ghép clip: Dứt khoát, sắc sảo, bẻ gãy âm mưu của kẻ phản bội ngay trước mặt tất cả.

### S03_A · Cảnh tiếp theo của 2A — Hành lang kính vòm lúc rạng sáng
Ra hành lang kính vòm lúc rạng sáng; sau khi cổ vật bừng sáng và kẻ cài bẫy bị vạch trần, Béatrice đối diện Adrian với sự ngỡ ngàng lẫn rung động.

→ `S03`.

### S03_B · Cảnh tiếp theo của 2B — Hành lang kính vòm lúc rạng sáng
Ra hành lang kính vòm lúc rạng sáng; sự thật về người bạn đồng minh cài bẫy được làm rõ, Adrian bước theo cô với ánh nhìn trầm lắng hơn.

→ `S03`.

### S03 · TWIST NGƯỜI CÀI BẪY & SỰ TIẾP SỨC NGẦM — Hành lang kính vòm lúc rạng sáng (25s)
**Bối cảnh & neo không gian:** Hành lang kính vòm cổ điển bên ngoài sảnh đấu nhìn ra màn sương mờ khi trời hửng sáng, đèn hành lang vàng nhạt chiếu dọc lối đi và cửa lớn sảnh đấu mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm, làm rõ bước ngoặt khi âm mưu bị phơi bày và tình cảm hai người đổi chiều.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Béatrice bước ra hành lang kính vòm; Adrian đi theo sau khi cổ vật hoàn tất phép thử và kẻ cài bẫy bị lộ diện.

Shot 2 (7s · Cận cảnh): Dấu ấn bùa triệt lực tan biến trên tay Béatrice, để lộ bằng chứng cho thấy người bạn đồng minh từng tỏ ra thân thiết mới là kẻ đứng sau hãm hại cô.

Shot 3 (6s · Cận mặt & thoại):

**Béatrice:** "Hóa ra người cười bên cạnh tôi suốt thời gian qua mới là kẻ muốn tôi gục ngã... còn anh lại là người âm thầm giữ tôi đứng vững."

**Adrian:** "Ta không làm vì lòng tốt. Chỉ là... thứ của Vespera này, không tới lượt kẻ khác chạm vào."

Shot 4 (6s · Lia máy ngang): Adrian đứng sát bên Béatrice bên ô cửa kính vòm, ánh mắt trầm xuống đầy cuốn hút.

**[LỰA CHỌN 3]** *(bản gốc: "Lựa chọn & luồng rẽ nhánh sang S04")*
* **3A** · Nhánh Đáp Lại Sự Chiếm Hữu Bằng Rung Động: Béatrice khẽ bước tới gần Adrian hơn, nụ cười sắc sảo nhường chỗ cho sự dịu dàng và thừa nhận tình cảm thật. → `S04_A`
  * Trạng thái & cách ghép clip: Từ thế đối đầu sang sự đồng điệu và rung động rõ rệt.
* **3B** · Nhánh Giữ Thế Chủ Động Song Hành: Béatrice gật đầu thừa nhận sự giúp đỡ của Adrian nhưng giữ phong thái kiêu hãnh ngang hàng để cùng anh bước tiếp. → `S04_B`
  * Trạng thái & cách ghép clip: Bản lĩnh, tự chủ và gắn kết trên nền tảng tôn trọng – cuốn hút lẫn nhau.

### S04_A · Cảnh tiếp theo của 3A — Hành lang đá ngập ánh sáng đầu ngày
Hành lang đá ngập ánh sáng đầu ngày, Béatrice và Adrian đứng cạnh nhau bình yên bên khung cửa → Dẫn tới `END_DOI_THU_HOA_NGUOI_THUONG`.

*(Nội dung hình/shot của cảnh dùng chung với `S04` bên dưới.)*

### S04_B · Cảnh tiếp theo của 3B — Hành lang đá ngập ánh sáng đầu ngày
Hành lang đá ngập ánh sáng đầu ngày, hai người cùng bước đi vững vàng dưới nắng sớm → Dẫn tới `END_LIEN_MINH_THUONG_DINH`.

*(Nội dung hình/shot của cảnh dùng chung với `S04` bên dưới.)*

### S04 · Ánh sáng đầu ngày trên hành lang đá — Khi sương đêm tan hết (25s)
**Bối cảnh & neo không gian:** Hành lang đá cổ châu Âu nhìn ra khuôn viên học viện và màn sương tan dần dưới ánh sáng đầu ngày, lan can và ô cửa vòm gọn gàng.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt dịu dàng thay thế sắc tím xanh u ám của đêm đấu phép.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Ánh sáng đầu ngày rọi xuống hành lang đá; Béatrice và Adrian cùng đứng bên khung cửa vòm, thần thái nhẹ nhõm và cuốn hút.

Shot 2 (6s · Trung cảnh): Hai người trao nhau ánh nhìn trầm tĩnh, khoảng cách gần gũi nhưng đầy ăn ý.

Shot 3 (6s · Cận cảnh): Ánh mắt tự tin và nụ cười nhẹ của Béatrice khép lại cảnh phim.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định trong ánh sáng buổi sớm.

---

### CÁC KẾT CỤC

#### END_DOI_THU_HOA_NGUOI_THUONG · ENDING 1 – Đối Thủ Hóa Người Thương *(bản gốc chưa ghi loại · chọn 3A · KB 47)*
**Thoại kết:** **Béatrice:** "Anh che giấu sự quan tâm kỹ đến thế... nhưng lại để lộ hết qua từng bước chắn trước mặt em." — **Adrian:** "Đừng biến điều đó thành thói quen... nếu em không định ở lại."

**Lời dẫn (VO / Dòng kết):** "Từ đối đầu trên vòng ma trận đến sự gắn kết lặng lẽ khi bình minh lên, ranh giới giữa địch và thương chưa bao giờ mong manh đến thế."

#### END_LIEN_MINH_THUONG_DINH · ENDING 2 – Liên Minh Thượng Đỉnh *(bản gốc chưa ghi loại · chọn 3B · KB 47)*
**Thoại kết:** **Béatrice:** "Ván cược này em thắng... nhưng phần thú vị nhất mới vừa bắt đầu."

**Lời dẫn (VO / Dòng kết):** "Giữa những âm mưu của học viện, họ chọn đứng cạnh nhau như hai thế lực không ai có thể khuất phục."

**Prompt AI (Anchor + S01–S04)** *(giữ nguyên từ bản gốc)*

**Anchor:** European gothic stone magic academy duel hall and arched glass corridor overlooking misty grounds from midnight to early dawn, glowing violet-blue magical floor circle, pedestal with ancient relic, tall arched windows, warm amber lanterns against cool violet-blue magic and pale morning light, deep crimson-black velvet-violet-amber palette, dramatic rival-romance FMV style, consistent characters: alluring sharp-eyed European magic student in dark velvet-trimmed uniform with white shirt and dark stone ring, proud brooding rival magic leader in dark tailored coat and high-collared shirt with subtle possessive gaze.

**S01:** Wide shot of gothic magic duel hall at midnight with glowing violet-blue floor circle, student standing at center while rival watches by stone pillar, close-up of stone ring flickering weakly as rival steps closer.

**S02:** Medium shot beside glowing floor circle as rival holds student's wrist channeling soft light into relic while possessive gaze lingers, close-up of subtle knowing smile as power surges back.

**S03:** Medium shot in misty arched glass corridor at dawn as duel hall door opens and rival reveals hidden truth, close-up of student's realization and quiet intrigue, lateral pan beside arched window.

**S04:** Wide shot of gothic stone corridor in soft morning sunlight overlooking clearing mist with student and rival standing peacefully together, medium shot of close composed exchange, close-up of confident gentle smile, slow pullback.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Lựa chọn 1 và 2 hội tụ:** 1A/1B → `S02` (qua `S02_A`/`S02_B`), 2A/2B → `S03` (qua `S03_A`/`S03_B`); bản gốc không có cờ nên chỉ đổi lời dẫn nhập cảnh (checker báo FAKE/hội tụ). Chỉ lựa chọn 3 phân kết.
* **Ánh xạ kết cục có ghi rõ** (3A → `END_DOI_THU_HOA_NGUOI_THUONG`, 3B → `END_LIEN_MINH_THUONG_DINH`); vẽ đúng theo bản gốc, không có hình thoi điều kiện.
* **Cấu trúc `S04`:** bản gốc có `S04_A`/`S04_B` dẫn thẳng tới hai kết, còn `S04` là phần shot dùng chung; trên sơ đồ chỉ vẽ `S04_A`/`S04_B` (nội dung `S04` không có nút riêng).
* **Chưa ghi loại kết cục** (True/Bad/Bittersweet…); tên hiển thị suy từ mã `END_*`. Chỉ có 2 kết, cả hai đều tích cực (không có kết thất bại).
* **"(KB 47)"** ở hai kết cục: bản gốc không giải thích; giữ nguyên.
* **Tên người bạn đồng minh cài bẫy** không được nêu; nhân vật này chưa xuất hiện trên hình ở S01–S03 (lời thoại/Shot chỉ nhắc đến).
* **Chi tiết chưa trả:** "ván cược công khai", "thư viện cổ/quyền thừa kế" và "vòng thử thách" không có hệ quả cụ thể; 2B ("chỉ thẳng kẻ đã gài bùa") và 2A đều dẫn cùng một cảnh S03 vạch trần kẻ cài bẫy.
* **Số nhân vật có tên trên hình:** chỉ 2 (Béatrice, Adrian); kẻ cài bẫy không có tạo hình trong bản gốc.

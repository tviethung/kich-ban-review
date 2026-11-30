# KỊCH BẢN PHÂN NHÁNH — MINUS SEVENTY: ÂM BẢY MƯƠI ĐỘ NGOÀI CỬA HẦM

> Bản kịch bản game `GM26` (`kich-ban-game/26_minus_seventy`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *MINUS SEVENTY*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Sinh tồn vùng cực, phản bội gia đình, truy tìm kẻ rút nhiên liệu · Mỹ · Alaska · Sinh tồn trong bão tuyết âm bảy mươi độ

**Cơ chế:** kịch bản game GM26 · 11 cảnh, 4 kết cục, 10 lựa chọn · 2 cờ: `gauge_drop_read`, `dead_name_logged` · 1 lượt chơi 205–430s (trung vị 313s)

**Cấu trúc:** Giao quyền mở van nhiệt cho gia đình từng đuổi cô đi, hay kiểm tra đồng hồ áp suất trước khi mở cửa hầm chính?

> Giữa siêu bão tuyết âm bảy mươi độ ở Alaska, kỹ sư Kira Voss giữ hầm địa nhiệt do cha để lại. Gia đình từng đuổi cô ra đi nay đập cửa xin vào rồi ép cô ký giấy giao quyền van nhiệt, nhưng đồng hồ áp suất báo có kẻ đã lén rút nhiên liệu từ trước.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `gauge_drop_read` | Cần kiểm tra đồng hồ áp suất ở van nhiệt trước |
| `dead_name_logged` | Cần đối chiếu sổ cư dân của hầm trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Tiếng đập cửa lúc âm bảy mươi độ"]
    S01 --> C1{"LỰA CHỌN 1: Tiếng đập cửa lúc âm bảy mươi độ"}
    C1 -->|"1A · Kiểm tra đồng hồ áp suất trên cụm van (đặt cờ GAUGE_DROP_READ)"| S01_INSPECT
    C1 -->|"1B · Nhắc lại chuyện họ đuổi cô ba năm trước"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Bốn mươi lít bị rút đêm qua"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Bốn mươi lít bị rút đêm qua"}
    C2 -->|"2A · Mở sổ cư dân xem mã thẻ rút nhiên liệu (đặt cờ DEAD_NAME_LOGGED)"| S01_CLUE_HUB
    C2 -->|"2B · Lùi khỏi cụm ống khi Marah lên tiếng"| S01_PRESSURE
    S01_TAUNT["S01_TAUNT · Chùm chìa khóa cũ"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Chùm chìa khóa cũ"}
    C3 -->|"3A · Soi kỹ đồng hồ áp suất trên van chính (đặt cờ GAUGE_DROP_READ)"| S01_INSPECT
    C3 -->|"3B · Nghe Marah van xin cho lũ trẻ đang đợi ngoài kia"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Cái tên đã chết từ ngày đầu bão"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Cái tên đã chết từ ngày đầu bão"}
    C4 -->|"4A · Vào buồng lõi, vạch mặt kẻ trộm trước mọi người (cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    C4 -->|"4B · Cho họ vào sưởi trước, giữ kín manh mối"| S03
    S01_PRESSURE["S01_PRESSURE · Đợt gió âm tám mươi độ"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Đợt gió âm tám mươi độ"}
    C5 -->|"5A · Mở cửa buồng lõi cho họ vào ngay"| S03
    C5 -->|"5B · Bỏ ra hai phút đọc đồng hồ áp suất (đặt cờ GAUGE_DROP_READ)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Bốn mươi lít mỗi đêm"]
    S02_BRINK --> C6{"LỰA CHỌN 6: Bốn mươi lít mỗi đêm"}
    C6 -->|"6A · Nghe Marah nói về phần khẩu phần trên xe (cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)"| S02
    C6 -->|"6B · Bật ngay sổ cư dân lên màn hình buồng lõi (cần cờ DEAD_NAME_LOGGED: đi 2A)"| S04_BROADCAST
    S03["S03 · Chủ mới của buồng lõi"]
    S03 --> S03_TERMS
    S02["S02 · Hộp lương khô còn nguyên"]
    S02 --> C7{"LỰA CHỌN 7: Hộp lương khô còn nguyên"}
    C7 -->|"7A · Phát nhật ký thẻ cư dân lên màn hình buồng lõi (cần cờ DEAD_NAME_LOGGED: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · Buộc Garrett tự mang các phuy dầu trả lại hầm (cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    C7 -->|"7C · Cấp một phuy nhiên liệu rồi đuổi Garrett đi"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Thẻ cư dân của người đã khuất"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Thẻ cư dân của người đã khuất"}
    C8 -->|"8A · Đợi Calder đưa bằng chứng về chiếc thẻ bị mất"| S06_BOSS_SHOWDOWN
    C8 -->|"8B · Không nghe thêm, khóa bồn nhiệt và đuổi Garrett"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Mã khóa dự phòng"]
    S03_TERMS --> C9{"LỰA CHỌN 9: Mã khóa dự phòng"}
    C9 -->|"9A · Ký bàn giao mã van để giữ yên trong hầm (khi CHƯA có cờ GAUGE_DROP_READ (1A / 3A / 5B))"| END_KARMA
    C9 -->|"9B · Chỉ thẳng mặt đồng hồ tụt bốn mươi lít (cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Tín hiệu định vị trong thẻ"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Tín hiệu định vị trong thẻ"}
    C10 -->|"10A · Bắt giam Garrett, mở van nhiệt theo luật của Kira"| END_TRUE_SUPREME
    C10 -->|"10B · Bắt hắn tự vác từng phuy dầu trả vào hầm (cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    END_REDEEM(["REDEMPTION ENDING · Mười hai phuy dầu trả lại"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Cửa hầm khóa chặt"])
    END_KARMA(["BAD ENDING (KARMA) · Van nhiệt đóng băng"])
    END_TRUE_SUPREME(["TRUE ENDING · Luật của người giữ lửa"])
```

### Tuyến nhân vật
* **Kira:** Kỹ sư địa nhiệt giữ hầm trú ẩn ở Alaska / Nữ chính
* **Calder:** Đội trưởng cứu hộ vùng cực giữ sổ cư dân trạm Bắc
* **Garrett:** Anh rể tham lam lén rút nhiên liệu bằng thẻ người chết
* **Marah:** Chị gái sắc lạnh của Kira, âm thầm nhịn ăn cứu lũ trẻ

**Chủ đề:** Lòng thương hại không có kỷ luật sẽ làm đóng băng cả người cứu lẫn người được cứu

---

### S01 · Tiếng đập cửa lúc âm bảy mươi độ · 33s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Kira vừa cho gia đình vào buồng đệm tránh bão thì anh rể Garrett đã đẩy giấy chuyển quyền van nhiệt ra ép cô ký. Đội trưởng cứu hộ Calder giữ chốt cửa trong, nhắc rằng hầm này mang tên Kira.

**S01_A** (5s) — Kira khép môi, nhìn qua ô kính tròn phủ sương của cửa hầm, mắt không chớp.

**KIRA (VO):** "Ngoài kia âm bảy mươi độ. Gia đình từng đuổi tôi đi đang van xin trước cửa hầm."

**S01_B** (9s) — Garrett phủi tuyết trên áo, đẩy bìa kẹp giấy chuyển quyền lên thùng thép. Cận dòng chữ trên tờ chuyển quyền điều khiển van nhiệt.

**GARRETT:** "Người một nhà cả, Kira. Ký tờ chuyển quyền đi để anh chia nhiệt cho công bằng."

**S01_C** (10s) — Kira khép môi, ngón tay chặn mép bìa kẹp giấy trên thùng thép.

**KIRA (VO):** "Mới tránh gió được năm phút, anh ta đã đòi chiếc van cha tôi để lại."

**S01_D** (9s) — Calder đứng chắn trước cửa trong, bước tới cạnh đường ống. Kira đặt tay lên vô lăng van nhiệt đỏ cạnh vách thép.

**CALDER:** "Luật cứu hộ rất rõ. Kira giữ bằng sáng chế van đó. Không ai được chạm vào nếu cô ấy chưa cho phép."

**[LỰA CHỌN 1]**
* **1A (Kiểm tra đồng hồ áp suất trên cụm van)** → `S01_INSPECT` *(đặt cờ GAUGE_DROP_READ)*
* **1B (Nhắc lại chuyện họ đuổi cô ba năm trước)** → `S01_TAUNT`

### S01_INSPECT · Bốn mươi lít bị rút đêm qua · 39s

*Soi đồng hồ nhiệt: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Mặc Garrett giục mở cửa lõi, Kira soi đồng hồ áp suất trên đường ống phụ và phát hiện bốn mươi lít nhiên liệu đã bị rút trộm từ họng ngoài.

**S01_INSPECT_A** (8s) — Máy lướt dọc cụm ống phủ sương tới tay Kira đang xoay đèn soi van.

**S01_INSPECT_B** (10s) — Garrett hà hơi vào hai bàn tay, mắt liếc về phía đồng hồ.

**GARRETT:** "Em nhìn ống nước làm gì? Tay bọn anh tê cứng rồi, Kira. Mở cửa trong ngay đi."

**S01_INSPECT_C** (9s) — Cận mặt đồng hồ áp suất bằng đồng báo mức tụt bốn mươi lít. Kira khép môi, chậm rãi ngẩng lên nhìn về phía Garrett.

**KIRA (VO):** "Kim đồng hồ áp suất tụt bốn mươi lít. Có kẻ đã rút trộm đường ống phụ trước khi gõ cửa."

**S01_INSPECT_D** (12s) — Calder tháo chiếc chìa khóa đồng khỏi dây đai áo cứu hộ.

**CALDER:** "Rút nhiên liệu từ họng ngoài sẽ lưu mã thẻ trong sổ cư dân. Cô muốn tôi mở trạm nhật ký không?"

**[LỰA CHỌN 2]**
* **2A (Mở sổ cư dân xem mã thẻ rút nhiên liệu)** → `S01_CLUE_HUB` *(đặt cờ DEAD_NAME_LOGGED)*
* **2B (Lùi khỏi cụm ống khi Marah lên tiếng)** → `S01_PRESSURE`

### S01_TAUNT · Chùm chìa khóa cũ · 40s

*Nhắc chuyện bị đuổi: Từ `S01`*

> Kira ném chùm chìa khóa ngôi nhà cũ ở Fairbanks xuống sàn thép. Garrett nhặt lên, lạnh lùng nói nếu không có phụ tùng trên xe hắn thì cửa hầm của cô cũng chẳng trụ nổi qua tuần.

**S01_TAUNT_A** (9s) — Kira tháo chiếc chìa khóa nhà cũ khỏi móc sắt ở thắt lưng. Chiếc chìa khóa trượt dài trên sàn lưới thép phủ sương.

**S01_TAUNT_B** (10s) — Kira đứng thẳng trước cửa trong, giọng trầm và đều.

**KIRA:** "Anh đổi khóa đuổi tôi ở Fairbanks. Giờ anh lại đòi chìa khóa lò nhiệt của cha tôi sao?"

**S01_TAUNT_C** (11s) — Garrett dùng mũi ủng gạt chiếc chìa khóa, khoanh tay nhìn Kira. Garrett gõ ngón tay lên tờ chuyển quyền van nhiệt.

**GARRETT:** "Vậy thì đuổi bọn anh đi. Lúc gioăng cửa ngoài hỏng, đừng mở miệng xin phụ tùng của anh."

**S01_TAUNT_D** (10s) — Kira khép môi, mắt chuyển sang vô lăng van nhiệt đỏ trên vách.

**KIRA (VO):** "Giận dữ không sưởi ấm được căn phòng. Trước khi cho ai vào, tôi sẽ kiểm tra đồng hồ lò nhiệt."

**[LỰA CHỌN 3]**
* **3A (Soi kỹ đồng hồ áp suất trên van chính)** → `S01_INSPECT` *(đặt cờ GAUGE_DROP_READ)*
* **3B (Nghe Marah van xin cho lũ trẻ đang đợi ngoài kia)** → `S01_PRESSURE`

### S01_CLUE_HUB · Cái tên đã chết từ ngày đầu bão · 37s

*Tra sổ cư dân: Từ `S01_INSPECT`*

> Kira mở trạm sổ cư dân và thấy mười hai lần rút nhiên liệu đều quẹt bằng thẻ của Cole Vance, người đã thiệt mạng ở Fairbanks từ ngày đầu bão tuyết.

**S01_CLUE_HUB_A** (10s) — Kira khép môi, ngón tay dò từng dòng trên màn hình sổ cư dân. Cận dòng nhật ký hiện tên Cole Vance trên màn hình trạm.

**KIRA (VO):** "Mười hai lần rút nhiên liệu ở họng phụ. Lần nào cũng quẹt thẻ cư dân của Cole Vance."

**S01_CLUE_HUB_B** (7s) — Garrett vội kéo khóa túi ngực áo lông, bước lùi nửa bước.

**S01_CLUE_HUB_C** (9s) — Garrett vươn tay định gạt công tắc trạm sổ cư dân.

**GARRETT:** "Bão làm loạn cảm biến của em rồi. Hôm thứ Ba cả sườn núi mất điện. Tắt cái máy đó đi."

**S01_CLUE_HUB_D** (11s) — Qua vai Calder, anh chặn tay Garrett trước trạm sổ cư dân, nhìn Kira.

**CALDER:** "Cole Vance mất từ ngày đầu ở Fairbanks. Có kẻ đã lấy cắp thẻ của anh ta trên xe sơ tán."

**[LỰA CHỌN 4]**
* **4A (Vào buồng lõi, vạch mặt kẻ trộm trước mọi người)** → `S02_BRINK` *(cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra đồng hồ áp suất ở van nhiệt trước
* **4B (Cho họ vào sưởi trước, giữ kín manh mối)** → `S03`

### S01_PRESSURE · Đợt gió âm tám mươi độ · 40s

*Sức ép từ chị gái: Từ `S01_INSPECT`, `S01_TAUNT`*

> Chị gái Marah bước lên với đôi găng đẫm tuyết, cảnh báo tâm bão sẽ hạ thêm mười độ lúc nửa đêm và lũ trẻ trên xe trượt không chịu nổi nữa.

**S01_PRESSURE_A** (7s) — Marah bước ra dưới ánh đèn lồng sắt, tuyết bám trắng mũ áo.

**S01_PRESSURE_B** (10s) — Marah ôm chặt hai cánh tay, giọng khàn đặc vì gió lạnh.

**MARAH:** "Nửa đêm xuống âm tám mươi độ rồi. Lũ trẻ ngoài kia không chờ em tính sổ cũ được đâu."

**S01_PRESSURE_C** (11s) — Kira khép môi, nhìn lớp hoa tuyết lan nhanh trên mặt kính cửa hầm.

**KIRA (VO):** "Chị ấy luôn biết câu nào cứa sâu nhất. Đưa lũ trẻ ra, rồi biến tôi thành kẻ nhẫn tâm."

**S01_PRESSURE_D** (12s) — Marah đặt bìa kẹp giấy cạnh vô lăng van nhiệt đỏ.

**MARAH:** "Ký tờ giấy của Garrett hay kiểm tra đống ống của em thì làm đi. Quyết định trước khi tay bọn chị đông cứng."

**[LỰA CHỌN 5]**
* **5A (Mở cửa buồng lõi cho họ vào ngay)** → `S03`
* **5B (Bỏ ra hai phút đọc đồng hồ áp suất)** → `S01_INSPECT` *(đặt cờ GAUGE_DROP_READ)*

### S02_BRINK · Bốn mươi lít mỗi đêm · 35s

*Chỉ mặt đồng hồ nhiệt: Từ `S01_CLUE_HUB`, `S03_TERMS`*

> Kira bước tới cụm van chính, công bố bốn mươi lít nhiên liệu đã bị rút trộm từ họng phụ. Garrett cười nhạo bảo cô bịa số liệu, nhưng Marah bất ngờ đứng dậy tháo đôi găng tay.

**S02_BRINK_A** (6s) — Máy theo Kira bước qua bàn khẩu phần tới đồng hồ áp suất, mọi người ngoái nhìn.

**S02_BRINK_B** (11s) — Kira đặt tay lên đồng hồ áp suất, giọng vang rõ khắp buồng lõi.

**KIRA:** "Bốn mươi lít bị rút khỏi họng phụ trước khi các người gõ cửa. Có kẻ ở đây mang phuy rỗng tới hút trộm."

**S02_BRINK_C** (12s) — Garrett dang tay quay sang đám người tị nạn, cười gằn.

**GARRETT:** "Cô ta bịa số liệu để bỏ đói máu mủ của mình! Nhìn xem, cô ta muốn đuổi chúng ta ra tuyết đấy."

**S02_BRINK_D** (6s) — Marah đứng dậy ở bàn thép, chậm rãi tháo đôi găng len khỏi bàn tay tím tái.

**[LỰA CHỌN 6]**
* **6A (Nghe Marah nói về phần khẩu phần trên xe)** → `S02` *(cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra đồng hồ áp suất ở van nhiệt trước
* **6B (Bật ngay sổ cư dân lên màn hình buồng lõi)** → `S04_BROADCAST` *(cần cờ DEAD_NAME_LOGGED: đi 2A)* · khi bị khóa: Cần đối chiếu sổ cư dân của hầm trước

### S03 · Chủ mới của buồng lõi · 33s

*Đã mở cửa buồng lõi: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Kira mở cửa cho đoàn người vào buồng lõi ấm áp. Vừa ấm người, Garrett đã chiếm ngay bàn chia khẩu phần cạnh đường ống đồng và ra giọng chủ hầm.

**S03_A** (6s) — Toàn cảnh buồng lõi ấm áp, Kira đi bên trái cạnh Calder bên phải giữa những người tị nạn.

**S03_B** (10s) — Cận hộp khẩu phần thiếc đặt trên mặt bàn thép cạnh ống đồng. Kira khép môi, dừng lại cạnh vách bê tông, vai căng cứng.

**KIRA (VO):** "Anh ta ngồi ngay chiếc ghế sát cụm ống nhiệt. Chỗ cha tôi vẫn dành cho ca trực đêm."

**S03_C** (12s) — Garrett tựa lưng vào bàn khẩu phần, nâng ca nước nóng trước mặt mọi người.

**GARRETT:** "Dưới này thiếu gì hơi ấm. Để anh nắm lịch trực, sẽ chẳng ai phải chịu lạnh vì tính khí của Kira nữa."

**S03_D** (5s) — Bàn tay Kira siết chặt chiếc cờ lê đồng đeo bên hông.

*Nghe xem Garrett định đặt điều kiện gì tiếp → `S03_TERMS`*

### S02 · Hộp lương khô còn nguyên · 35s

*Marah mở lời: Từ `S02_BRINK`*

> Marah đặt hộp khẩu phần bốn ngày còn nguyên niêm phong lên bàn thép: chị đã nhịn ăn suốt chặng bão để nhường cho lũ trẻ, trong khi áo Garrett lại nồng mùi dầu hỏa.

**S02_A** (10s) — Marah bước tới bàn thép, đặt bốn hộp lương khô còn nguyên khóa thiếc xuống.

**MARAH:** "Tôi nhường khẩu phần bốn ngày của mình cho lũ trẻ. Sao cổ tay áo anh lại nồng mùi dầu thế?"

**S02_B** (6s) — Garrett khựng lại, vô thức kéo tay áo lông che cổ tay.

**S02_C** (9s) — Kira khép môi nhìn đôi tay sưng đỏ của Marah, chị cô khẽ cụp mắt.

**KIRA (VO):** "Tay chị ấy tê cóng vì lũ trẻ đã đeo găng của chị. Vậy mà tôi suýt đóng cửa trước mặt chị."

**S02_D** (10s) — Calder mở nắp bảo vệ trạm sổ cư dân trên tường, nhường chỗ cho Kira.

**CALDER:** "Trạm nhật ký nối với màn hình tường đấy, Kira. Chiếu mã thẻ lên, hoặc tự cô phân xử đi."

**[LỰA CHỌN 7]**
* **7A (Phát nhật ký thẻ cư dân lên màn hình buồng lõi)** → `S04_BROADCAST` *(cần cờ DEAD_NAME_LOGGED: đi 2A)* · khi bị khóa: Cần đối chiếu sổ cư dân của hầm trước
* **7B (Buộc Garrett tự mang các phuy dầu trả lại hầm)** → `END_REDEEM` *(cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra đồng hồ áp suất ở van nhiệt trước
* **7C (Cấp một phuy nhiên liệu rồi đuổi Garrett đi)** → `END_BITTERSWEET`

### S04_BROADCAST · Thẻ cư dân của người đã khuất · 35s

*Chiếu sổ cư dân: Từ `S02_BRINK`, `S02`*

> Kira kích hoạt trạm sổ cư dân, phát thẳng danh sách mười hai lần rút nhiên liệu dưới tên Cole Vance lên màn hình và loa buồng lõi. Bị dồn vào chân tường, Garrett chỉ tay đổ vấy cho Calder.

**S04_BROADCAST_A** (8s) — Kira gạt công tắc đỏ trên trạm sổ cư dân. Màn hình nhật ký trên tường sáng rực, cả buồng lõi ngoái nhìn. Cận danh sách mười hai lần rút nhiên liệu mang tên Cole Vance trên màn hình.

**S04_BROADCAST_B** (11s) — Kira đứng cạnh màn hình trạm nhật ký, chỉ thẳng vào túi áo ngực của Garrett.

**KIRA:** "Mười hai lần rút nhiên liệu lưu dưới thẻ Cole Vance. Người đã chết ở Fairbanks từ ngày đầu bão."

**S04_BROADCAST_C** (9s) — Garrett chỉ thẳng vào Calder, trán rịn mồ hôi dưới ánh đèn vàng.

**GARRETT:** "Hỏi đội trưởng của cô xem tôi lấy thẻ đó ở đâu! Calder đã đổi nó lấy nửa số dầu đấy!"

**S04_BROADCAST_D** (7s) — Calder không nao núng, mở khóa túi ngực lấy thiết bị định vị cứu hộ.

**[LỰA CHỌN 8]**
* **8A (Đợi Calder đưa bằng chứng về chiếc thẻ bị mất)** → `S06_BOSS_SHOWDOWN`
* **8B (Không nghe thêm, khóa bồn nhiệt và đuổi Garrett)** → `END_BITTERSWEET`

### S03_TERMS · Mã khóa dự phòng · 33s

*Sau khi vào buồng lõi: Từ `S03`*

> Cạnh bàn khẩu phần, Garrett ép Kira ký nốt dòng bàn giao mã khóa van chính để hắn toàn quyền phân phối nhiên liệu cho xe ngoài cửa.

**S03_TERMS_A** (9s) — Garrett chìa bìa kẹp giấy chuyển quyền ra, chắn lối tới van chính.

**GARRETT:** "Viết mã khóa van chính vào dòng cuối đi. Đêm nay chỉ một người được nắm quyền nhiên liệu thôi."

**S03_TERMS_B** (8s) — Kira khép môi, nhìn thẳng vào mắt Garrett ở cự ly gần.

**KIRA (VO):** "Anh ta không xin hơi ấm. Anh ta đang đòi chìa khóa bồn nhiên liệu."

**S03_TERMS_C** (10s) — Marah ngồi dựa vách ống, kéo chặt vạt áo khoác quanh vai, giọng mệt mỏi.

**MARAH:** "Cứ ký tờ giấy đó đi, Kira. Nhìn bọn chị xem, đêm nay không chịu nổi thêm trận cãi vã nào nữa đâu."

**S03_TERMS_D** (6s) — Bìa kẹp giấy nằm giữa Kira và Garrett, tay Kira chưa chạm bút.

**[LỰA CHỌN 9]**
* **9A (Ký bàn giao mã van để giữ yên trong hầm)** → `END_KARMA` *(khi CHƯA có cờ GAUGE_DROP_READ (1A / 3A / 5B))*
* **9B (Chỉ thẳng mặt đồng hồ tụt bốn mươi lít)** → `S02_BRINK` *(cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra đồng hồ áp suất ở van nhiệt trước

### S06_BOSS_SHOWDOWN · Tín hiệu định vị trong thẻ · 40s

*Đối chất chiếc thẻ: Từ `S04_BROADCAST`*

> Calder mở máy dò cứu hộ: chiếc thẻ của Cole Vance có gắn chip định vị, và chính nhờ nó anh mới lần ra xe bồn giấu sau sườn núi của Garrett. Anh thừa nhận đã đợi Garrett quẹt thẻ tại hầm Kira để bắt tận tay.

**S06_BOSS_SHOWDOWN_A** (11s) — Calder giơ máy định vị nhấp nháy đèn đỏ, nhìn thẳng vào Kira.

**CALDER:** "Chiếc thẻ đó có gắn định vị. Tôi lần theo xe dầu của hắn tới đây để cô tận mắt chứng kiến, Kira."

**S06_BOSS_SHOWDOWN_B** (12s) — Kira khép môi, nhìn Calder không chớp mắt, hàm hơi siết lại.

**KIRA (VO):** "Anh ấy dùng hầm của tôi làm mồi nhử kẻ trộm. Ít nhất anh cũng canh cửa cho tôi."

**S06_BOSS_SHOWDOWN_C** (10s) — Garrett khuỵu một gối bên bàn thép, giọng run lên vì hoảng sợ.

**GARRETT:** "Đừng nhốt anh vào thùng giam ngoài xe! Mấy phuy dầu ở sau sườn núi, em lấy hết đi!"

**S06_BOSS_SHOWDOWN_D** (7s) — Kira đặt hai bàn tay lên vô lăng van nhiệt đỏ, chuẩn bị xoay.

**[LỰA CHỌN 10]**
* **10A (Bắt giam Garrett, mở van nhiệt theo luật của Kira)** → `END_TRUE_SUPREME`
* **10B (Bắt hắn tự vác từng phuy dầu trả vào hầm)** → `END_REDEEM` *(cần cờ GAUGE_DROP_READ: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra đồng hồ áp suất ở van nhiệt trước

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Mười hai phuy dầu trả lại *(Redemption)*

Trước mặt cả hầm, Garrett thừa nhận đã lấy thẻ người chết để rút dầu và ký bàn giao toàn bộ mười hai phuy nhiên liệu trên xe. Marah ngồi xuống cạnh Kira bên bàn khẩu phần khi hơi ấm bắt đầu ổn định.

**END_REDEEM_A** (10s) — Garrett cúi đầu ký giấy bàn giao phuy dầu trên bìa kẹp, áo bết tuyết.

**GARRETT:** "Tôi đã dùng thẻ của Vance ở họng phụ. Cả mười hai phuy dầu trên xe tải đều trả lại cho em."

**END_REDEEM_B** (8s) — Marah dùng cổ tay đẩy ca nước nóng qua mặt bàn thép cho Kira.

**MARAH:** "Anh ta sẽ xúc xỉ lò tới mùa xuân. Ngồi xuống đi, Kira, uống chút nước nóng đã."

**END_REDEEM_C** (12s) — Kira khép môi, đặt một tay lên vô lăng van nhiệt đỏ đang ấm dần.

**KIRA (VO):** "Bắt kẻ trộm đi xúc lò chưa hẳn là công lý trọn vẹn. Nhưng dầu đã về lại bồn, và chị gái tôi đã ấm."

*Sau kết cục: Quay lại lúc Marah đặt hộp khẩu phần lên bàn → `S02` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Cửa hầm khóa chặt *(Bittersweet)*

Kira giữ lại Marah cùng lũ trẻ nhưng gạch bỏ tờ chuyển quyền và đẩy Garrett ra xe với một phuy dầu duy nhất. Hầm của cô an toàn, nhưng Garrett vẫn ung dung lái chiếc xe chở đầy dầu ăn cắp đi tìm trạm kế tiếp.

**END_BITTERSWEET_A** (7s) — Kira gạch chéo lên tờ chuyển quyền van nhiệt trên bìa kẹp.

**END_BITTERSWEET_B** (8s) — Calder bên trái trả lại bìa kẹp giấy cho Kira bên phải cạnh cửa thép.

**CALDER:** "Chị cô đã an toàn ở trong. Nhưng không lần theo xe của hắn thì hôm nay Garrett vẫn nhởn nhơ."

**END_BITTERSWEET_C** (11s) — Kira khép môi đứng bên trái nhìn màn hình giám sát, phía xa bên phải Garrett bước lên xe trong tuyết.

**KIRA (VO):** "Hầm của tôi vẫn ấm. Ngoài đường cao tốc, Garrett vẫn giữ mười hai phuy dầu của tôi."

*Sau kết cục: Quay lại: chiếu nhật ký thẻ cư dân lên màn hình → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Van nhiệt đóng băng *(Karma)*

Kira ký giấy giao mã van nhiệt mà không kiểm tra đồng hồ áp suất. Trong đêm, Garrett rút cạn bồn địa nhiệt rồi lái xe biến mất, để lại cả căn hầm phủ băng trắng xóa lúc bình minh.

**END_KARMA_A** (5s) — Cận ngón tay Kira viết dãy mã số van chính lên tờ chuyển quyền.

**END_KARMA_B** (9s) — Garrett kẹp bìa giấy chuyển quyền vào nách, quay lưng bước ra cửa hầm.

**GARRETT:** "Khôn ngoan đấy. Bồn nhiên liệu giờ là của anh, xe anh rời đi Anchorage lúc bình minh."

**END_KARMA_C** (13s) — Kira khép môi, ngồi co ro cạnh vô lăng van nhiệt đỏ đã phủ đầy băng giá.

**KIRA (VO):** "Tới bình minh thì van nhiệt đóng băng cứng. Sự thật nằm ngay trên đồng hồ áp suất. Tôi phải quay lại đọc nó."

*Sau kết cục: Quay lại kiểm tra đồng hồ áp suất → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Luật của người giữ lửa *(True)*

Garrett bị còng giải ra thùng giam xe cứu hộ và toàn bộ số dầu giấu sau núi được bơm trả lại. Kira xoay mở van nhiệt địa nhiệt sưởi ấm cả hầm, rồi đặt luật ca trực cho chính Calder.

**END_TRUE_SUPREME_A** (7s) — Kira xoay mở hết cỡ vô lăng van nhiệt đỏ, hơi ấm tỏa nhẹ quanh ống đồng.

**END_TRUE_SUPREME_B** (9s) — Kira phủi tay bên trái khung hình, ngước nhìn Calder bên phải.

**KIRA:** "Ai ở lại đều phải trực lò nhiệt. Tính cả đội trưởng cứu hộ dám dùng hầm của tôi làm mồi nhử."

**END_TRUE_SUPREME_C** (12s) — Calder bên trái đưa sổ trực cho Kira bên phải, cô khẽ mỉm cười dưới ánh đèn ấm.

**CALDER:** "Xếp cho tôi ca nửa đêm đi, cô Voss. Tôi sẽ đọc đồng hồ áp suất mỗi giờ và báo cáo tận tay cô."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

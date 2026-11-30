# KỊCH BẢN PHÂN NHÁNH — REBORN ON READING DAY: SỐNG LẠI NGÀY ĐỌC DI CHÚC Ở OKLAHOMA

> Bản kịch bản game `GM28` (`kich-ban-game/28_reborn_on_reading_day`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *REBORN ON READING DAY*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Trùng sinh niên đại 1982, tranh chấp di sản, lật kèo mạch dầu · Mỹ · Oklahoma 1982 · Trùng sinh ngày đọc di chúc và mạch dầu

**Cơ chế:** kịch bản game GM28 · 11 cảnh, 5 kết cục, 11 lựa chọn · 2 cờ: `seam_2800_found`, `witness_blank_found` · 1 lượt chơi 156–491s (trung vị 326s)

**Cấu trúc:** Sadie có buộc được Lyle tự lộ bài trước giờ trưa không, và có dám tin chú Harlan mà kiếp trước cô đã oán hận?

> Mở mắt sống lại đúng ngày đọc di chúc năm 1982 tại trang trại Oklahoma, Sadie Boone (24 tuổi) lại bị đẩy cho mảnh đất khu Chín chỉ có cái giếng cạn. Kiếp trước cô khóc nhận tiền lẻ rồi nhìn anh họ Lyle hút hàng triệu đô dầu thô dưới tầng đá vôi; kiếp này cô biết trước giờ xe mua đất Tulsa tới nên chỉ cần câu giờ tới 11 giờ 40.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `seam_2800_found` | Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước |
| `witness_blank_found` | Cần kiểm tra sổ lưu công chứng của hạt trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Sống lại ngày đọc di chúc"]
    S01 --> C1{"LỰA CHỌN 1: Sống lại ngày đọc di chúc"}
    C1 -->|"1A · Bẻ niêm phong, đọc những gì ông nội để lại (đặt cờ SEAM_2800_FOUND)"| S01_INSPECT
    C1 -->|"1B · Gạt xấp tiền khỏi bàn trước mặt Lyle"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Mạch dầu ở độ sâu 2.800 feet"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Mạch dầu ở độ sâu 2.800 feet"}
    C2 -->|"2A · Đòi luật sư đưa cuốn sổ công chứng của hạt (đặt cờ WITNESS_BLANK_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Bỏ sổ, ra giếng đập bản đồ khảo sát ngay (cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    S01_TAUNT["S01_TAUNT · Năm trăm đô tiền lẻ"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Năm trăm đô tiền lẻ"}
    C3 -->|"3A · Bẻ niêm phong, đọc ngay (đặt cờ SEAM_2800_FOUND)"| S01_INSPECT
    C3 -->|"3B · Hỏi bà bác Verna về khoản thuế đến hạn"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Giằng co cuốn sổ"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Giằng co cuốn sổ"}
    C4 -->|"4A · Ra giếng, đập bản đồ khảo sát trước mặt đội khoan (cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C4 -->|"4B · Ra giếng trước, giữ kín bài, chưa vội lộ"| S03
    S02_BRINK["S02_BRINK · Lệnh khoan xuống tầng đá vôi"]
    S02_BRINK --> C5{"LỰA CHỌN 5: Lệnh khoan xuống tầng đá vôi"}
    C5 -->|"5A · Để chú Harlan đặt giấy tờ lên bàn (cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02
    C5 -->|"5B · Vạch trần Lyle: đưa mẫu dầu và sổ ra trước đội khoan (cần cờ WITNESS_BLANK_FOUND: đi 2A)"| S04_BROADCAST
    C5 -->|"5C · Bán khu Chín cho Tulsa ngay, khỏi liều khoan"| END_BITTERSWEET
    S01_PRESSURE["S01_PRESSURE · Sức ép của bà bác"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Sức ép của bà bác"}
    C6 -->|"6A · Giật tay khỏi Verna, bước thẳng ra giếng"| S03
    C6 -->|"6B · Quay lại bàn: mở hồ sơ thừa kế trước khi đi (đặt cờ SEAM_2800_FOUND)"| S01_INSPECT
    S03["S03 · Vòng vây ở bãi giếng khu Chín"]
    S03 --> C7{"LỰA CHỌN 7: Vòng vây ở bãi giếng khu Chín"}
    C7 -->|"7A · Buông tay: ký cho xong (khi CHƯA có cờ SEAM_2800_FOUND (1A / 3A / 6B))"| END_KARMA
    C7 -->|"7B · Giằng tay lại, đập bản đồ khảo sát lên bàn (cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C7 -->|"7C · Chịu thêm mười phút, bán đất cho Tulsa"| END_BITTERSWEET
    S02["S02 · Biên lai thuế và tấm séc"]
    S02 --> C8{"LỰA CHỌN 8: Biên lai thuế và tấm séc"}
    C8 -->|"8A · Đưa mẫu dầu và sổ công chứng ra, dứt điểm Lyle (cần cờ WITNESS_BLANK_FOUND: đi 2A)"| S04_BROADCAST
    C8 -->|"8B · Kéo phanh, ép Lyle hủy thế chấp trước mặt mẹ hắn (cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C8 -->|"8C · Nhận séc 400.000 đô của Tulsa, rời hạt"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Giọt dầu trong ly nước"]
    S04_BROADCAST --> C9{"LỰA CHỌN 9: Giọt dầu trong ly nước"}
    C9 -->|"9A · Quay sang chú Harlan, chờ ông nói"| S05_SCUFFLE
    C9 -->|"9B · Nhận séc của Tulsa rồi đi, bỏ mặc mọi chuyện"| END_BITTERSWEET
    S05_SCUFFLE["S05_SCUFFLE · Mẹ hỏi, con trai gục"]
    S05_SCUFFLE --> C10{"LỰA CHỌN 10: Mẹ hỏi, con trai gục"}
    C10 -->|"10A · Giữ Lyle lại, nghe Harlan nói hết"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Không ai chạm vào khớp nối này, kể cả chú"| END_ALONE
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Mảnh vải đỏ trên dây cáp"]
    S06_BOSS_SHOWDOWN --> C11{"LỰA CHỌN 11: Mảnh vải đỏ trên dây cáp"}
    C11 -->|"11A · Ném giấy của Lyle, giáng búa mở khớp nối"| END_TRUE_SUPREME
    C11 -->|"11B · Kéo cần phanh giữ giếng, buộc Lyle hủy thế chấp giàn (cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    END_BITTERSWEET(["BITTERSWEET ENDING · Thuê bề mặt, rời khỏi hạt"])
    END_KARMA(["BAD ENDING (KARMA) · Lặp lại kiếp trước"])
    END_REDEEM(["REDEMPTION ENDING · Hủy khoản thế chấp giàn"])
    END_ALONE(["SPECIAL ENDING · Thắng một mình"])
    END_TRUE_SUPREME(["TRUE ENDING · Vàng đen phun trào"])
```

### Tuyến nhân vật
* **Sadie:** Cháu gái sống lại ngày đọc di chúc năm 1982 / Nữ chính
* **Harlan:** Người chú cộc cằn âm thầm đóng thuế giữ đất cho Sadie
* **Lyle:** Anh họ tham lam gài bẫy cướp quyền khoáng sản khu Chín
* **Verna:** Bà bác thực dụng, mẹ của Lyle, ép Sadie ký giấy từ bỏ quyền

**Chủ đề:** Mảnh đất kẻ tham chê bỏ lại chính là nơi chôn giấu gia sản thật sự

---

### S01 · Sống lại ngày đọc di chúc · 34s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Cục chặn giấy bằng đồng đập xuống xấp tiền đè tay Sadie, Lyle ngoài khung bảo cô ký; cô thoáng thấy kiếp trước (Lyle đẩy cô vào hàng rào, cột dầu phun phía sau) rồi mở bừng mắt đúng buổi đọc di chúc năm 1982. Lyle ép ký giấy từ bỏ quyền khoáng sản khu Chín; chú Harlan nhấc tay hắn ra và đặt hồ sơ thừa kế còn nguyên niêm phong trước mặt cô.

**S01_A** (6s) — Cận cục chặn giấy bằng đồng hình mũi khoan đập xuống xấp tiền, ghim mu bàn tay một cô gái xuống mặt bàn gỗ sồi. Thoáng kiếp trước, màu xỉn: Lyle áo kem đẩy Sadie dúi vào hàng rào kẽm gai, cột dầu đen phun xa xa sau lưng họ. Sadie khép môi, mở bừng mắt nhìn tờ lịch để bàn năm 1982 rồi ngước thẳng qua bàn gỗ sồi.

**SADIE (VO):** "'Ký đi', hắn bảo. Tôi đã chết trong nghèo túng. Rồi tỉnh dậy đúng ngày đọc di chúc."

**S01_B** (10s) — Lyle chống tay xuống bàn gỗ sồi, cúi người đè lên Sadie; tay cô đã bị xấp tiền và cục chặn giấy bằng đồng ghim chặt cạnh giấy từ bỏ quyền; họ hàng áo tang và ông luật sư trọc đầu im lặng nhìn. Cận giấy từ bỏ quyền khoáng sản khu Chín với cây bút máy gác ngang dòng ký.

**LYLE:** "Ông nội để lại khu Chín cho em. Toàn bụi đỏ thôi. Ký ngay giấy từ bỏ quyền này, lấy năm trăm đô tiền mặt."

**S01_C** (8s) — Sadie khép môi, bàn tay bị đè dưới xấp tiền và cục chặn giấy bằng đồng run lên rồi giữ thẳng. Bà bác Verna, mẹ của Lyle, ngồi cuối hàng họ hàng, hai tay đặt trên chiếc ví da thêu có góc tờ giấy ngân hàng nhô ra khỏi khóa, chùm chìa khóa trang trại bằng đồng lủng lẳng ở thắt lưng, nhếch một nụ cười mím nhìn Sadie; Lyle đứng mờ phía sau, cười toe hết cỡ.

**SADIE (VO):** "Kiếp trước, tôi đã ký. Mẹ Lyle mỉm cười. Năm tám mươi ba, giàn của ông nội phun dầu, về tay Lyle."

**S01_D** (10s) — Chú Harlan từ cửa sổ mành gỗ sải bước tới, kẹp cổ tay Lyle nhấc bàn tay hắn khỏi tay Sadie; họ hàng im bặt. Harlan đặt hồ sơ thừa kế có dấu niêm đỏ trước mặt Sadie; cô nhìn ông lạnh lùng, chưa tha thứ.

**HARLAN:** "Đừng ký tờ giấy vụn của nó, Sadie. Ông nội thuê một nhà địa chất khảo sát mảnh đất này. Đọc xem ông để lại gì."

**[LỰA CHỌN 1]**
* **1A (Bẻ niêm phong, đọc những gì ông nội để lại)** → `S01_INSPECT` *(đặt cờ SEAM_2800_FOUND)*
* **1B (Gạt xấp tiền khỏi bàn trước mặt Lyle)** → `S01_TAUNT`

### S01_INSPECT · Mạch dầu ở độ sâu 2.800 feet · 45s

*Kiểm tra hồ sơ thừa kế: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Sadie bẻ niêm phong hồ sơ thừa kế: một lọ mẫu dầu thô lăn ra cạnh bản đồ khảo sát. Giếng cũ dừng ở 2.400 feet, ngay trên vỉa dầu 2.800 feet. Cô biết xe Tulsa Land tới lúc 11 giờ 40, nên chỉ cần câu giờ, không ký gì; Harlan chất vấn Lyle về bản bổ sung di chúc ghi tên ông làm nhân chứng.

**S01_INSPECT_A** (6s) — Máy trượt dọc mép bàn gỗ sồi tới tay Sadie đang bẻ dấu sáp đỏ và mở nắp sau hồ sơ thừa kế. Cận dấu sáp đỏ nứt ra; một lọ thủy tinh nhỏ đựng dầu thô đen lăn ra cạnh tờ bản đồ gấp.

**S01_INSPECT_B** (9s) — Lyle gõ dồn ngón tay lên mép bàn gỗ sồi, mắt không rời Sadie. Lyle giơ cổ tay lên liếc đồng hồ vàng, hàm siết lại sốt ruột.

**LYLE:** "Toàn số liệu giếng cạn, Sadie. Thợ khoan bỏ cuộc ở hai nghìn bốn trăm feet rồi. Ký trước trưa đi."

**S01_INSPECT_C** (7s) — Cận tờ bản đồ khảo sát địa chất đóng dấu vỉa dầu dưới nắp đá vôi ở 2.800 feet. Sadie khép môi, từ từ ngước mắt khỏi tờ bản đồ nhìn thẳng về phía Lyle.

**SADIE (VO):** "Sâu hơn chỗ họ bỏ cuộc bốn trăm feet, dưới tầng đá vôi, là dầu."

**S01_INSPECT_D** (8s) — Sadie khép môi, mắt nheo lại như đang đếm từng phút, hàm siết chặt. Cận bàn tay Sadie đặt phẳng cạnh cây bút máy trên mặt bàn gỗ sồi mà không cầm lên.

**SADIE (VO):** "Tulsa Land tới lúc mười một giờ bốn mươi với tấm séc. Tôi chỉ cần câu giờ tới tiếng chuông trưa."

**S01_INSPECT_E** (6s) — Harlan khoanh tay trước ngực, mắt nheo lại nhìn Lyle.

**HARLAN:** "Giếng cạn hả, Lyle? Vậy sao bản đồ lại gấp trong hồ sơ thừa kế của ông nội?"

**S01_INSPECT_F** (9s) — Harlan chồm người qua bàn gỗ sồi, ngón tay chai sạn gõ lên một tờ giấy đánh máy, mắt xám thép dán vào Lyle. Những ngón tay đang gõ dồn của Lyle khựng lại trên mép bàn, hàm hắn siết cứng.

**HARLAN:** "Sao bản bổ sung di chúc mới của cháu lại ghi tên chú làm nhân chứng? Chú chưa từng ký gì cả."

**[LỰA CHỌN 2]**
* **2A (Đòi luật sư đưa cuốn sổ công chứng của hạt)** → `S01_CLUE_HUB` *(đặt cờ WITNESS_BLANK_FOUND)*
* **2B (Bỏ sổ, ra giếng đập bản đồ khảo sát ngay)** → `S02_BRINK` *(cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước

### S01_TAUNT · Năm trăm đô tiền lẻ · 34s

*Gạt tiền khỏi bàn: Từ `S01`*

> Sadie gạt xấp tiền khỏi mép bàn cho rơi xuống sàn rồi đoán trước câu Lyle sắp nói; hắn khựng lại, nhặt một tờ bạc rơi, lau ngón tay dính dầu vào đó rồi búng vào ống nhổ đồng và dọa thuế đất đến hạn lúc trưa.

**S01_TAUNT_A** (8s) — Sadie gạt phăng xấp tiền mặt khỏi mặt bàn gỗ sồi. Cận những tờ tiền giấy rơi tản mát trên sàn gỗ thông bên cạnh mũi ủng da.

**S01_TAUNT_B** (9s) — Sadie đứng thẳng sau bàn gỗ sồi, hai tay chống mép bàn, nói trước câu Lyle sắp nói bằng giọng bình tĩnh.

**SADIE:** "Giờ anh sẽ bảo: 'Nhặt lên đi, nhiều hơn số tiền bố em từng cầm.' Tôi đoán đúng chứ?"

**S01_TAUNT_C** (10s) — Lyle khựng nửa bước vì bị nói trúng, rồi cười gượng quá to, nhặt một tờ bạc rơi và lau ngón tay dính dầu vào đó. Từ góc thấp: Lyle búng tờ bạc vào chiếc ống nhổ đồng ở tiền cảnh, gương mặt hắn nhếch mép cười ở phía sau.

**LYLE:** "Đoán mò may trúng thôi. Thuế đất tồn đọng đến hạn lúc trưa. Cứ ôm đống đất đó là phá sản ngay hôm nay."

**S01_TAUNT_D** (7s) — Sadie khép môi, thở chậm lại và nhìn xuống hồ sơ thừa kế còn nguyên dấu đỏ.

**SADIE (VO):** "Đáp trả được thật đã. Nhưng tôi vẫn chưa mở hồ sơ thừa kế trên bàn."

**[LỰA CHỌN 3]**
* **3A (Bẻ niêm phong, đọc ngay)** → `S01_INSPECT` *(đặt cờ SEAM_2800_FOUND)*
* **3B (Hỏi bà bác Verna về khoản thuế đến hạn)** → `S01_PRESSURE`

### S01_CLUE_HUB · Giằng co cuốn sổ · 39s

*Mở sổ công chứng: Từ `S01_INSPECT`*

> Sadie lấy cuốn sổ công chứng của hạt từ cặp luật sư và thấy bản bổ sung di chúc của Lyle cần hai nhân chứng nhưng dòng thứ hai bỏ trống, nên hắn mới cần chữ ký của cô. Lyle nhào qua bàn giằng sổ; Harlan vặn cổ tay hắn và nói dòng đó là chỗ ông phải ký mà ông chưa từng ký.

**S01_CLUE_HUB_A** (6s) — Sadie khép môi, lấy cuốn sổ công chứng của hạt từ cặp da của luật sư, ngón tay chạy dọc trang giấy than. Cận bản bổ sung kẹp vào trang giấy than: tiêu đề 'RIG TO LYLE BOONE' và dòng nhân chứng đầu đã ký.

**SADIE (VO):** "Bản bổ sung di chúc của Lyle giao giàn cho hắn. Cần hai nhân chứng."

**S01_CLUE_HUB_B** (7s) — Cận dòng nhân chứng thứ hai còn bỏ trống trên trang giấy than, đầu ngón tay Sadie gõ nhẹ lên chỗ trống.

**SADIE (VO):** "Dòng nhân chứng thứ hai còn trống. Thiếu chữ ký đó, hắn buộc phải có chữ ký từ bỏ của tôi."

**S01_CLUE_HUB_C** (6s) — Quai hàm Lyle cứng lại, mồ hôi rịn ở tóc mai. Tay Lyle giật thẳng ve cổ áo bạc, các ngón tay run khẽ.

**S01_CLUE_HUB_D** (8s) — Lyle nhào qua mặt bàn định giật cuốn sổ công chứng. Sadie bên trái và Lyle bên phải giằng co cuốn sổ công chứng trên mặt bàn, cả hai gương mặt đều trong khung.

**LYLE:** "Chỉ là sơ suất của thư ký! Gập sổ lại đi em, em làm cả nhà mất mặt đấy."

**S01_CLUE_HUB_E** (12s) — Qua vai Harlan ở bên trái khung hình, ông vặn cổ tay Lyle bên phải khỏi cuốn sổ rồi đẩy sổ ra mép khung, về phía Sadie. Harlan bên trái siết cổ tay Lyle bên phải bằng bàn tay chai sạn, gân nổi lên, Lyle nhăn mặt vì đau.

**HARLAN:** "Dòng nhân chứng thứ hai là chỗ chú phải ký, Lyle. Chú chưa từng ký. Mang sổ đi, Sadie. Thư ký hạt đang chờ ở giếng."

**[LỰA CHỌN 4]**
* **4A (Ra giếng, đập bản đồ khảo sát trước mặt đội khoan)** → `S02_BRINK` *(cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước
* **4B (Ra giếng trước, giữ kín bài, chưa vội lộ)** → `S03`

### S02_BRINK · Lệnh khoan xuống tầng đá vôi · 47s

*Trưng bản đồ khảo sát: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S03`*

> Sadie đập bản đồ khảo sát lên bàn gỗ và ra lệnh hạ mũi khoan tới 2.800 feet. Lyle chắn trước giàn, nói cái giàn là của hắn và thợ hàn sẽ hàn chết khớp nối. Một chiếc Cadillac đỏ đô phanh trong bụi đỏ ở cổng, đại diện Tulsa Land bước xuống, chiếc Lincoln đen đỗ nối đuôi, và Sadie nói đúng giờ xe tới. Trước đó mảnh vải đỏ buộc trên dây cáp khoan đã run nhích lên gần vạch sơn đỏ ở chân giàn (Harlan cảnh báo: chạm vạch là vỡ ống giếng) và tấm bảng phấn ghi 2650 feet: Lyle đã lén khoan sâu hơn chỗ ông nói là bỏ cuộc.

**S02_BRINK_A** (6s) — Máy theo Sadie bước qua đám thợ khoan và một thư ký hạt áo vest xám cầm con dấu cao su tới bàn gỗ, tay cầm bản đồ khảo sát; gã thợ hàn tạp dề da đứng cầm mỏ hàn chưa châm cạnh khớp nối đầu giếng; chiếc xe bán tải xanh bạc màu của Harlan đỗ ở cổng phía sau.

**S02_BRINK_B** (8s) — Sadie đập tờ bản đồ khảo sát phẳng xuống bàn gỗ trước mặt đội khoan. Cận mảnh vải đỏ buộc trên dây cáp khoan, cạnh vạch sơn đỏ trên chân giàn: dây cáp rung bần bật, mảnh vải nhích lên một chút khi dưới lòng đất vang tiếng rền.

**SADIE:** "Hai nghìn tám trăm feet. Dưới nắp đá vôi đó. Hạ mũi khoan!"

**S02_BRINK_C** (9s) — Lyle bước lên chắn trước giàn khoan, dang tay ra hiệu cho đám thợ dừng lại. Năm gã thợ đứng sững cạnh giàn khoan, mũ bảo hộ quay cả về phía Lyle; một người là thợ hàn mặc tạp dề da, mỏ hàn chưa châm cầm lủng lẳng cạnh khớp nối đầu giếng; người thợ cả đặt găng lên cần phanh, chưa quyết định.

**LYLE:** "Khoan bằng tiền đâu? Thuế đất đến hạn rồi, và thợ hàn của anh sẽ hàn chết cái khớp nối đó!"

**S02_BRINK_D** (7s) — Cận tấm bảng phấn trên chân giàn ghi 2650 FT; bàn tay đeo găng của người thợ cả nắm cần phanh sát bên. Nụ cười của Lyle cứng lại, mắt dán vào người thợ cả ngoài khung.

**SADIE (VO):** "Bảng ghi hai nghìn sáu trăm năm mươi. Lyle thề họ đã bỏ cuộc ở hai nghìn bốn trăm."

**S02_BRINK_E** (8s) — Harlan đứng cạnh giàn, mắt xám thép ngước lên mảnh vải đỏ buộc trên dây cáp, nói khẽ một lời cảnh báo; vạch sơn đỏ ngang chân giàn phía sau ông.

**HARLAN:** "Nhìn mảnh vải đỏ trên dây cáp kia. Chạm vạch sơn đỏ là vỡ ống giếng."

**S02_BRINK_F** (9s) — Sadie quay đầu về phía cổng khi tiếng động cơ và tiếng lốp nghiến bụi vọng tới, nói một câu ngắn về giờ xe tới, bình tĩnh như người đã biết trước. Chiếc Cadillac đỏ đô phanh trong đám bụi đỏ ở cổng, ngọn tháp chuông nhà thờ trắng nhỏ xíu xa xa phía chân trời; một đại diện Tulsa Land áo vest cầm cặp da bước xuống; ngay sau đó một chiếc Lincoln đen cũng đỗ nối đuôi. Nụ cười của Lyle nở hết cỡ khi thấy xe tới, rồi tụt xuống còn một đường mím gượng khi người của Tulsa đi lướt qua bàn tay hắn đưa ra mà không bắt.

**SADIE:** "Mười một giờ bốn mươi. Đúng giờ rồi, Lyle."

**[LỰA CHỌN 5]**
* **5A (Để chú Harlan đặt giấy tờ lên bàn)** → `S02` *(cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước
* **5B (Vạch trần Lyle: đưa mẫu dầu và sổ ra trước đội khoan)** → `S04_BROADCAST` *(cần cờ WITNESS_BLANK_FOUND: đi 2A)* · khi bị khóa: Cần kiểm tra sổ lưu công chứng của hạt trước
* **5C (Bán khu Chín cho Tulsa ngay, khỏi liều khoan)** → `END_BITTERSWEET`

### S01_PRESSURE · Sức ép của bà bác · 35s

*Bà bác Verna đứng ra ép: Từ `S01_TAUNT`*

> Bác Verna rời hàng họ hàng, báo thư ký hạt đang chờ ở cổng và dọa khoản thuế đất tồn đọng mười nghìn đô. Điện thoại Tulsa Land reo, Sadie ép chặt ống nghe không cho bác nhấc máy; Verna quấn dây điện thoại quanh cổ tay cô kéo về phía tờ giấy trên bàn, cô giật ra.

**S01_PRESSURE_A** (6s) — Bác Verna đứng dậy khỏi cuối hàng họ hàng, ra đóng cửa gỗ phòng khách rồi bước tới bàn; họ hàng tách ra nhường lối.

**S01_PRESSURE_B** (9s) — Verna gõ ngón tay lên chiếc ví da thêu trên cánh tay, góc tờ giấy ngân hàng nhô ra khỏi khóa ví, nhìn Sadie lạnh tanh.

**VERNA:** "Đến trưa, Sadie. Thư ký hạt đang ở cổng. Thuế đất tồn đọng của mảnh đất đó là mười nghìn đô."

**S01_PRESSURE_C** (8s) — Cận chiếc điện thoại quay số đen trên bàn, chuông rung lên giữa hồi reo. Sadie bên trái ép chặt bàn tay lên ống nghe trong khi Verna bên phải với tới; cả hai gương mặt đều trong khung.

**SADIE (VO):** "Tulsa Land gọi hỏi tôi đã ký chưa. Kiếp trước tôi nhấc máy và đáp: đã ký."

**S01_PRESSURE_D** (12s) — Verna quấn dây điện thoại xoắn hai vòng quanh cổ tay Sadie rồi giật cô về phía giấy từ bỏ quyền trên bàn. Sadie giật cổ tay khỏi dây điện thoại, bím tóc văng theo, mắt cứng lại.

**VERNA:** "Ký giấy từ bỏ quyền của con trai bác trước trưa, hoặc đối mặt thư ký hạt ở giếng. Không ai cứu cháu đâu."

**[LỰA CHỌN 6]**
* **6A (Giật tay khỏi Verna, bước thẳng ra giếng)** → `S03`
* **6B (Quay lại bàn: mở hồ sơ thừa kế trước khi đi)** → `S01_INSPECT` *(đặt cờ SEAM_2800_FOUND)*

### S03 · Vòng vây ở bãi giếng khu Chín · 51s

*Ra bãi giếng khu Chín: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Ngoài bãi giếng khu Chín, Lyle đã khóa cổng bằng ổ khóa mới và thuê một thợ hàn cầm mỏ hàn đứng cạnh khớp nối đầu giếng; Harlan lặng lẽ cắt xích bằng kìm cộng lực. Lyle dọa hàn chết khớp nối nếu Sadie không ký; xa xa, chuông nhà thờ điểm nửa giờ: 11 giờ 30. Đội thợ khép vòng quanh bàn khảo sát, Harlan chen vai vào giữa, hai gã thợ đẩy bàn ép sát hông Sadie. Cô chỉ cần câu giờ mười phút: buông tay ký, giằng ra đập bản đồ khảo sát lên bàn, hoặc chịu tới lúc xe Tulsa đến và bán đất cho họ.

**S03_A** (6s) — Toàn cảnh cổng và bãi giếng khu Chín: Sadie bên trái cùng chú Harlan bên phải tới trước cổng xích khóa, giàn khoan phía sau; thợ quay đầu nhìn. Bên chân giàn, một thợ hàn kéo kính che mặt xuống, mỏ hàn xì ngọn lửa xanh cạnh khớp nối đầu giếng.

**S03_B** (9s) — Cận ổ khóa đồng mới tinh trên dây xích cổng rào; hai bàn tay chai sạn trong tay áo khoác vải bố siết lưỡi kìm cộng lực cắn vào mắt xích bên cạnh. Sadie khép môi, dừng chân cạnh chiếc bàn gỗ của đội khảo sát, gió kéo bím tóc cô.

**SADIE (VO):** "Hồi đó không có ổ khóa. Hắn đâu cần. Tôi đã ký rồi."

**S03_C** (11s) — Lyle tựa người vào chân giàn khoan sắt, vỗ nhẹ lên khớp nối đầu giếng trước mặt năm gã thợ. Cận ngọn lửa xanh của mỏ hàn chĩa vào khớp nối sắt có tai ở đầu giếng.

**LYLE:** "Chào mừng tới phần thừa kế của em. Anh biết em sẽ cứng đầu. Nên ký đi, không thì thợ của anh hàn chết cái khớp nối đó."

**S03_D** (8s) — Lyle gõ ngón tay lên mặt kính đồng hồ vàng trên cổ tay, mắt liếc về phía Sadie. Từ góc thấp: Sadie khép môi đứng cạnh ống sắt miệng giếng, mũi ủng da của cô chạm chân ống ở tiền cảnh.

**SADIE (VO):** "Mười một giờ rưỡi. Mười phút nữa Tulsa tới. Tôi chỉ cần câu giờ."

**S03_E** (10s) — Qua vai một gã thợ, Harlan chen vai vào giữa vòng vây đang khép quanh bàn khảo sát, nơi Lyle ấn giấy từ bỏ quyền xuống bàn chống gió. Harlan đứng sát bên Sadie, hàm siết, mắt dán vào tờ giấy.

**HARLAN:** "Mực của cháu mà chạm tờ giấy đó, Sadie, là cháu mất mảnh đất này mãi mãi."

**S03_F** (7s) — Hai gã thợ đẩy mạnh bàn khảo sát ép sát hông Sadie bên trái; Lyle bên phải chọc ngón tay xuống dòng ký của giấy từ bỏ quyền; cả hai gương mặt đều trong khung. Sadie chôn ủng xuống đất, ép bàn tay phẳng lên mặt bàn không chịu trượt về phía dòng ký, nghiến chặt răng.

**[LỰA CHỌN 7]**
* **7A (Buông tay: ký cho xong)** → `END_KARMA` *(khi CHƯA có cờ SEAM_2800_FOUND (1A / 3A / 6B))*
* **7B (Giằng tay lại, đập bản đồ khảo sát lên bàn)** → `S02_BRINK` *(cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước
* **7C (Chịu thêm mười phút, bán đất cho Tulsa)** → `END_BITTERSWEET`

### S02 · Biên lai thuế và tấm séc · 31s

*Chú Harlan lên tiếng: Từ `S02_BRINK`*

> Đại diện Tulsa Land giơ tấm séc 400.000 đô, nụ cười của Lyle tắt dần. Harlan đập xấp biên lai năm năm thuế lên bàn và đặt cạnh đó tờ thế chấp giàn của ngân hàng: khoản nợ duy nhất là của Lyle, trên giàn của ông nội; đại diện Tulsa đặt ra hợp đồng thuê bề mặt.

**S02_A** (8s) — Cận tấm séc xanh nhạt của Tulsa Land ghi 400.000 đô trong tay đại diện Tulsa. Nụ cười của Lyle tắt dần khi nhìn tấm séc, mồ hôi rịn ở tóc mai.

**SADIE (VO):** "Bốn trăm nghìn đô cho mảnh đất bụi đỏ. Kiếp trước Tulsa chỉ trả tôi mười hai nghìn."

**S02_B** (5s) — Đại diện Tulsa cất tấm séc vào cặp rồi đặt tờ hợp đồng thuê bề mặt mỏng lên bàn khảo sát.

**S02_C** (10s) — Harlan đập xấp biên lai thuế có dấu đỏ xuống bàn khảo sát ngay trước mặt đại diện Tulsa. Cận bàn tay thư ký hạt đặt bản sao hồ sơ thế chấp giàn của ngân hàng, có dấu đỏ, cạnh xấp biên lai thuế.

**HARLAN:** "Thuế đóng đủ năm năm liền. Khoản thế chấp duy nhất ở đây là của Lyle, trên giàn của ông nội."

**S02_D** (8s) — Sadie bên trái khép môi nhìn chú Harlan bên phải, ông khẽ gật đầu với cô.

**SADIE (VO):** "Tôi oán chú bao năm vì mảnh đất cằn này. Biên lai cho thấy chú vẫn luôn đóng thuế."

**[LỰA CHỌN 8]**
* **8A (Đưa mẫu dầu và sổ công chứng ra, dứt điểm Lyle)** → `S04_BROADCAST` *(cần cờ WITNESS_BLANK_FOUND: đi 2A)* · khi bị khóa: Cần kiểm tra sổ lưu công chứng của hạt trước
* **8B (Kéo phanh, ép Lyle hủy thế chấp trước mặt mẹ hắn)** → `END_REDEEM` *(cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước
* **8C (Nhận séc 400.000 đô của Tulsa, rời hạt)** → `END_BITTERSWEET`

### S04_BROADCAST · Giọt dầu trong ly nước · 46s

*Vạch trần trước đội khoan: Từ `S02_BRINK`, `S02`*

> Trước thư ký hạt, người của Tulsa và cả đội khoan, Sadie nhỏ một giọt dầu từ lọ mẫu vào ly nước: màng dầu loang ra, Sadie châm diêm cho màng dầu cháy xanh, Lyle vội úp tay dập lửa, còn người thợ cả lặng lẽ nhả cần phanh cho cáp khoan chạy xuống. Cô giơ cuốn sổ công chứng lên, thư ký hạt đóng dấu VOID vì bản bổ sung chỉ có một nhân chứng, trong khi người của Tulsa vẫn dán mắt vào bàn tay Lyle; Sadie buông câu mỉa Cười đi, Lyle và nụ cười của hắn sụp dần. Lyle đổ vấy cho Harlan: ba năm ông giấu bản đồ rồi hôm nay mới đặt hồ sơ thừa kế trước mặt cô. Harlan không chối, và Sadie lùi một bước khỏi ông.

**S04_BROADCAST_A** (9s) — Sadie khép môi, rút nút bần rồi nghiêng lọ mẫu dầu thô trên một ly nước trong đặt trên bàn khảo sát. Cận giọt dầu đen chạm mặt nước trong ly, loang thành màng cầu vồng; que diêm đang cháy chạm vào màng dầu và một ngọn lửa xanh nhỏ lướt qua mặt nước. Bàn tay Lyle chộp úp lên miệng ly dập ngọn lửa xanh trước khi ai kịp hỏi, mặt hắn căng lên vì hoảng. Cận bàn tay đeo găng của người thợ cả nhả cần phanh sắt dài cho cáp khoan chạy xuống, không ai để ý.

**S04_BROADCAST_B** (10s) — Sadie bên trái giơ cuốn sổ công chứng đang mở về phía viên thư ký hạt áo vest xám cầm con dấu cao su; bên phải, một người của Tulsa nhìn chằm chằm bàn tay Lyle vẫn úp trên ly nước. Cận trang giấy than đã bị đóng dấu đỏ VOID ngang dòng nhân chứng thứ hai còn trống, mực còn ướt.

**SADIE:** "Đây là dầu từ độ sâu hai nghìn tám trăm feet, và nó cháy được. Bản bổ sung của anh chỉ có một nhân chứng. Nó vô hiệu."

**S04_BROADCAST_E** (6s) — Sadie nhìn thẳng Lyle ngoài khung bằng ánh mắt lạnh và nói câu mỉa mai thật khẽ. Nụ cười tự tin của Lyle sụp xuống từng nấc, khóe miệng giật giật, mồ hôi chảy dọc tóc mai.

**SADIE:** "Cười đi, Lyle. Anh sắp hết cười nổi rồi."

**S04_BROADCAST_C** (12s) — Harlan bên trái đứng im, Lyle bên phải thọc ngón tay vào ngực ông, mồ hôi chảy dọc thái dương. Gương mặt Lyle đỏ bừng, mồ hôi ròng ròng, nụ cười méo mó chỉ còn nhếch một bên, mắt đảo giữa đám đông và Sadie.

**LYLE:** "Chú Harlan dàn dựng vụ này! Ba năm ông ta giấu bản đồ, hôm nay mới đặt hồ sơ thừa kế trước mặt em. Hỏi ông ta vì sao đi, Sadie!"

**S04_BROADCAST_D** (9s) — Harlan không chối, nhìn thẳng vào Sadie dưới bóng tháp khoan. Sadie khép môi, rút tay khỏi cuốn sổ và lùi nửa bước, nhìn chú Harlan nghi ngờ: chính ông đã đặt hồ sơ thừa kế trước mặt cô sáng nay, và giấu bản đồ ba năm.

**HARLAN:** "Phải, Sadie. Ba năm chú giấu tấm bản đồ đó. Hỏi chú vì sao."

**[LỰA CHỌN 9]**
* **9A (Quay sang chú Harlan, chờ ông nói)** → `S05_SCUFFLE`
* **9B (Nhận séc của Tulsa rồi đi, bỏ mặc mọi chuyện)** → `END_BITTERSWEET`

### S05_SCUFFLE · Mẹ hỏi, con trai gục · 39s

*Chờ chú Harlan nói: Từ `S04_BROADCAST`*

> Sadie quay sang chú Harlan chờ ông trả lời thì cửa chiếc Lincoln sập mạnh: bác Verna bước tới chất vấn con trai Lyle rốt cuộc biết gì về dầu, vì người của Tulsa cầm sẵn bốn trăm nghìn đang dán mắt vào tay hắn. Lyle chết lặng rồi lao về phía gã thợ hàn và khớp nối đầu giếng (Sadie đã đoán trước hắn sẽ hàn chết khớp nối, nên tay cô nắm sẵn ở đó); Harlan quật hắn xuống đất đỏ, blazer kem lem đất. Lyle quỳ bám lấy mẹ, nhận đã đem giàn đi thế chấp rồi dọa Sadie rằng ngân hàng sẽ lấy nhà của mẹ nếu cô không ký, nhưng bà đứng khoanh tay không đỡ.

**S05_SCUFFLE_A** (5s) — Sadie khép môi, nhìn thẳng chú Harlan, chờ ông trả lời; hàm cô siết lại. Cửa chiếc Lincoln đen đỗ sau chiếc Cadillac ở cổng sập mạnh; bác Verna áo vàng mù tạt bước xuống bụi đỏ, đám thợ quay đầu nhìn.

**S05_SCUFFLE_B** (9s) — Verna áo vàng mù tạt băng qua bụi đỏ từ chiếc Lincoln đen đi thẳng tới Lyle giữa đám thợ đang quay đầu nhìn. Verna đứng đối diện con trai, giọng thấp, mắt xanh nhạt không chớp.

**VERNA:** "Lyle. Người của Tulsa đang cầm bốn trăm nghìn, và hắn đang nhìn tay con. Nói đi, con trai."

**S05_SCUFFLE_C** (7s) — Lyle cứng người nhìn mẹ ngoài khung, nụ cười tập dượt biến mất, mắt đảo. Lyle liếc về khớp nối đầu giếng nơi gã thợ hàn đứng cầm mỏ hàn chưa châm, rồi lao tới, ủng đà điểu đạp dồn trên đất đỏ. Bàn tay Lyle đập xuống khớp nối thì thấy tay Sadie đã nắm sẵn ở đó; cô nhìn thẳng vào hắn.

**SADIE (VO):** "Hắn sẽ hàn chết cái khớp nối đó. Lần này, tôi đã nắm sẵn nó rồi."

**S05_SCUFFLE_D** (8s) — Harlan quật Lyle xuống đất đỏ, bụi nổ lên, đám thợ tản ra. Gương mặt Lyle áp xuống đất đỏ, bụi bám đầy sườn mặt. Harlan siết nắm tay vào cổ áo blazer kem của Lyle, vải kem lem đất đỏ; cả hai gương mặt đều trong khung.

**S05_SCUFFLE_E** (10s) — Lyle quỳ trong bụi, blazer kem lem đỏ, nụ cười đã tắt hẳn, ngước nhìn mẹ; Verna đứng sau khoanh tay không đỡ. Sadie khép môi, nhìn xuống Lyle, bàn tay đặt lên khớp nối sắt có tai sau lưng.

**LYLE:** "Mẹ ơi, con đem giàn đi thế chấp là vì cả nhà! Sadie, làm ơn ký đi, không thì ngân hàng lấy nhà của mẹ đấy!"

**[LỰA CHỌN 10]**
* **10A (Giữ Lyle lại, nghe Harlan nói hết)** → `S06_BOSS_SHOWDOWN`
* **10B (Không ai chạm vào khớp nối này, kể cả chú)** → `END_ALONE`

### S06_BOSS_SHOWDOWN · Mảnh vải đỏ trên dây cáp · 39s

*Đối chất tại miệng giếng: Từ `S05_SCUFFLE`*

> Mũi khoan đã chạm vỉa nên mặt đất rung dưới chân, mảnh vải đỏ buộc trên dây cáp leo dần tới vạch sơn đỏ ở chân giàn. Harlan nói ông giấu bản đồ vì ngày Lyle đánh hơi ra dầu, Sadie sẽ bị gạch tên khỏi di chúc, rồi đặt chiếc búa tạ vào tay cô và nói cô chỉ có hai cách: giáng búa mở khớp nối cho dầu phun, hoặc kéo cần phanh giữ giếng. Lyle thoát khỏi thợ lao tới khớp nối; Harlan ghì cổ tay hắn, Sadie giật giấy từ bỏ quyền nhăn nhúm khỏi nắm tay hắn.

**S06_BOSS_SHOWDOWN_A** (11s) — Harlan bên trái đặt bàn tay chai sạn lên tay Sadie bên phải trên khớp nối đầu giếng đang rung dưới chân họ. Cận mảnh vải đỏ buộc trên dây cáp khoan leo dần lên vạch sơn đỏ trên chân giàn, dây cáp căng rít.

**HARLAN:** "Ông nội tìm ra dầu. Chú giấu bản đồ. Ngày Lyle đánh hơi ra dầu, cháu sẽ bị gạch khỏi di chúc."

**S06_BOSS_SHOWDOWN_B** (8s) — Cận tấm bảng phấn trên chân giàn giờ ghi 2800 FT: mũi khoan đã chạm vỉa dầu; ở tiền cảnh, bàn tay Sadie đặt trên khớp nối đang rung bần bật. Sadie khép môi, ngước mắt nhìn chú Harlan, nét mặt cứng dịu đi khi cô hiểu ông đã giữ cánh cửa cho mình. Cận mảnh vải đỏ trên dây cáp nhích từng nấc tới sát mép vạch sơn đỏ.

**SADIE (VO):** "Chú không bán đứng tôi. Chú đã giữ cánh cửa đóng lại để bảo vệ tôi."

**S06_BOSS_SHOWDOWN_C** (11s) — Harlan bên trái đặt chiếc búa tạ cán ngắn bằng sắt nặng vào tay Sadie bên phải khi mặt đất rung. Lyle bị hai gã thợ giữ chặt hai tay, mắt liếc về ngọn tháp chuông nhà thờ xa ngoài đồng, mồ hôi chảy dọc tóc mai.

**HARLAN:** "Mảnh vải chạm vạch đỏ là vỡ ống giếng. Đập khớp nối, giếng phun. Kéo cần phanh, giếng chờ. Chọn đi, Sadie."

**S06_BOSS_SHOWDOWN_D** (9s) — Lyle giằng khỏi hai gã thợ và lao tới khớp nối đầu giếng, nắm đấm siết giấy từ bỏ quyền nhăn nhúm. Harlan chặn đường và ghì cổ tay Lyle; phía sau họ, mảnh vải đỏ trên dây cáp run sát vạch sơn đỏ. Sadie tựa búa tạ vào khớp nối rồi giật tờ giấy từ bỏ quyền nhăn nhúm khỏi nắm tay Lyle, cánh tay hắn bị Harlan giữ cứng.

**[LỰA CHỌN 11]**
* **11A (Ném giấy của Lyle, giáng búa mở khớp nối)** → `END_TRUE_SUPREME`
* **11B (Kéo cần phanh giữ giếng, buộc Lyle hủy thế chấp giàn)** → `END_REDEEM` *(cần cờ SEAM_2800_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm bản đồ khảo sát tầng đá vôi 2.800 feet trong hồ sơ thừa kế trước

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Thuê bề mặt, rời khỏi hạt *(Bittersweet)*

Đại diện Tulsa đặt tấm séc 400.000 đô và hợp đồng thuê bề mặt lên bàn; Sadie ký hợp đồng thuê bề mặt, nhận séc rồi rời đi. Kiếp trước Tulsa chỉ trả cô 12.000 đô; kiếp này cô thoát cảnh nghèo, nhưng quay lưng bỏ lại cả mạch dầu lẫn chú Harlan đứng một mình ở cổng.

**END_BITTERSWEET_A** (9s) — Chiếc Cadillac đỏ đô đỗ ở cổng, cửa xe mở; đại diện Tulsa áo vest xách cặp da băng qua bãi đất đỏ về phía bàn khảo sát, đám thợ dãn ra nhường lối. Đại diện Tulsa áo vest đặt tấm séc xanh nhạt và tờ hợp đồng thuê bề mặt lên bàn khảo sát, quay mặt giấy về phía máy; chú Harlan bên cạnh ký làm chứng vào hợp đồng.

**END_BITTERSWEET_B** (8s) — Harlan bên trái trao tấm séc xanh nhạt của Tulsa cho Sadie bên phải đang đeo túi vải lên vai.

**HARLAN:** "Bốn trăm nghìn của Tulsa cho hợp đồng thuê bề mặt. Đủ để cháu bắt đầu lại, Sadie."

**END_BITTERSWEET_C** (13s) — Sadie khép môi, vai đeo túi vải, bước một mình trên con đường đất đỏ rời bãi khoan. Chú Harlan đứng một mình ở cổng bãi giếng, hai tay buông thõng, không vẫy tay, bụi bay qua người.

**SADIE (VO):** "Bốn trăm nghìn đô. Kiếp trước chỉ có mười hai nghìn. Dưới đó có dầu, nhưng giờ tôi không tin nổi ai. Tôi không dám chết nghèo thêm lần nữa."

*Sau kết cục: Quay lại: để bác Verna chất vấn Lyle → `S05_SCUFFLE` · [⏪ Tìm lại bằng chứng còn thiếu] Về cuốn sổ công chứng → `S01_CLUE_HUB` · [⏪ Quay lại ngày đọc di chúc] Mở hồ sơ trước → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Lặp lại kiếp trước *(Karma)*

Sadie buông tay ký giấy từ bỏ quyền khoáng sản mà không đọc hồ sơ thừa kế. Lyle nhận tấm séc 400.000 đô của Tulsa; không lâu sau mũi khoan của hắn chạm vỉa dầu, còn Sadie đứng ngoài hàng rào nhìn kiếp trước lặp lại y hệt.

**END_KARMA_A** (5s) — Cận bàn tay trong cổ tay áo chambray xanh dùng bút máy ký tên Sadie Boone lên giấy từ bỏ quyền khoáng sản khu Chín.

**END_KARMA_B** (9s) — Lyle bên phải một tay cầm giấy từ bỏ quyền đã ký, tay kia nhận tấm séc xanh nhạt từ đại diện Tulsa áo vest bên trái, cười đắc thắng.

**LYLE:** "Hân hạnh làm ăn với em, em họ ạ. Giấy từ bỏ của em đã vào sổ hạt. Bốn trăm nghìn của Tulsa giờ là của anh."

**END_KARMA_C** (14s) — Sadie khép môi, đứng một mình ngoài cổng rào kẽm gai nhìn hồ sơ thừa kế chưa từng mở. Từ sau hàng rào kẽm gai: xa xa cột dầu đen phun vọt lên tháp khoan, Lyle áo kem cười giữa đám thợ, Sadie nhỏ bé ở tiền cảnh.

**SADIE (VO):** "Tôi biết rõ nó kết thúc ra sao, vậy mà nỗi sợ vẫn ký thay tôi. Lần sau, tôi sẽ bóc dấu niêm phong trước khi cầm bút."

*Sau kết cục: Quay lại ngày đọc di chúc: mở hồ sơ thừa kế trước → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Hủy khoản thế chấp giàn *(Redemption)*

Sadie kéo giật cần phanh giữ giếng: dây cáp chùng xuống, mảnh vải đỏ tụt khỏi vạch sơn; trên bàn khảo sát là bản đồ và lọ mẫu dầu. Cô giơ lọ dầu về phía người của Tulsa và đòi Lyle hủy thế chấp, nếu không người của Tulsa sẽ nhận lọ dầu và mẹ hắn sẽ nghe vì sao hắn gọi giếng là cạn; Verna bước tới từ chiếc Lincoln, rút tờ thế chấp từ ví đặt trước mặt con. Người của Tulsa đã nghe hết và bà Verna vừa từ chiếc Lincoln bước tới đứng sau lưng con, nên Lyle cúi đầu thừa nhận đã nói dối về giếng cạn và ký hủy khoản thế chấp giàn của ông nội. Bà Verna thừa nhận chưa từng mở tờ thế chấp ngân hàng gửi bà, rồi tháo chùm chìa khóa trang trại trao cho Sadie; đại diện Tulsa cất tấm séc 400.000 đô mang về, còn dầu cứ nằm chờ dưới đất.

**END_REDEEM_A** (9s) — Sadie hai tay kéo giật cần phanh sắt dài của giàn khoan về phía mình; dây cáp khoan chùng xuống, tiếng rền dưới chân dịu đi. Cận mảnh vải đỏ buộc trên dây cáp tụt dần xuống khỏi vạch sơn đỏ trên chân giàn, dây cáp hết rung. Cận mặt bàn khảo sát: tờ bản đồ khảo sát gấp và lọ mẫu dầu thô đậy nút bần nằm cạnh nhau.

**END_REDEEM_B** (11s) — Sadie đưa lọ mẫu dầu thô đậy nút bần về phía người của Tulsa ngoài khung, mắt không rời Lyle, nói chậm và rõ. Verna áo vàng mù tạt rời chiếc Lincoln đen đỗ ở cổng, tới bàn khảo sát, rút tờ thế chấp ngân hàng gấp đôi từ chiếc ví da thêu đặt xuống trước mặt Lyle, môi mím chặt.

**SADIE:** "Hủy thế chấp đi, Lyle, không thì người của Tulsa nhận lọ dầu này. Mẹ anh sẽ nghe vì sao."

**END_REDEEM_C** (12s) — Lyle bên trái cúi đầu bên bàn khảo sát trước tờ thế chấp ngân hàng; bà Verna đứng sau hắn một bước, mím môi, chiếc Lincoln đen đỗ ở cổng sau lưng họ. Bàn tay run của Lyle ký tờ hủy thế chấp của ngân hàng trên bàn khảo sát, đầu cúi thấp.

**LYLE:** "Người của Tulsa nghe hết rồi, mẹ cũng đứng ngay sau lưng anh. Chưa từng có cái giếng cạn nào. Anh sẽ hủy thế chấp."

**END_REDEEM_D** (9s) — Bác Verna tháo chùm chìa khóa trang trại bằng đồng khỏi thắt lưng, đặt lên bàn gỗ trước mặt Sadie cạnh tờ thế chấp ngân hàng, mắt nhìn tờ giấy; chiếc Lincoln đen đỗ ở cổng sau lưng bà.

**VERNA:** "Bác nuôi ra một đứa nói dối. Tờ thế chấp đó bác chưa từng mở ra đọc. Cầm chìa khóa đi, Sadie."

**END_REDEEM_E** (10s) — Đại diện Tulsa gấp tấm séc xanh nhạt cất lại vào cặp da bên chiếc Cadillac đỏ đô, lắc đầu, ra về tay không. Sadie khép môi, đặt bàn tay lên hồ sơ thừa kế trên mặt bàn gỗ.

**SADIE (VO):** "Lyle ký. Dây cáp lặng đi. Tulsa ra về. Dầu cứ chờ đấy."

*Sau kết cục: [⏪ Về lúc ép Lyle] Chọn lại cách ép hắn → `S04_BROADCAST` · Chơi lại từ đầu → `S01`*

#### END_ALONE · SPECIAL ENDING – Thắng một mình *(Kết phụ)*

Sadie nhớ rằng kiếp trước cô đã hận Harlan, giật búa tạ khỏi tay ông. Harlan im lặng đội mũ rời đi. Cô một mình giáng búa vào khớp nối khi mảnh vải đỏ đã vượt vạch sơn, ống giếng xì một tia dầu mảnh rồi dầu phun, nhưng không có ai đứng bên cạnh và cô không bao giờ biết vì sao ông giấu tấm bản đồ.

**END_ALONE_A** (7s) — Sadie giật chiếc búa tạ cán ngắn bằng sắt nặng khỏi tay Harlan, mắt cứng lại. Harlan đội chiếc mũ cao bồi nỉ nâu, lặng lẽ đi qua đám thợ về phía chiếc xe bán tải xanh bạc màu, không ngoái lại.

**END_ALONE_B** (8s) — Cận Sadie một mình giáng búa vào tai khớp nối đầu giếng, tay run; sau lưng cô mảnh vải đỏ trên dây cáp đã vượt vạch sơn đỏ và một tia dầu mảnh xì ra từ mối nối ống giếng. Cột dầu đen phun vọt lên tháp khoan; Lyle và Verna đứng ngoài hàng rào nhìn vào.

**END_ALONE_C** (10s) — Sadie lấm dầu đen đứng ở tiền cảnh, khép môi, nhìn sang khoảng trống bên cạnh nơi không còn ai; xa xa chiếc xe bán tải của Harlan khuất dần sau đám bụi đỏ.

**SADIE (VO):** "Tôi có dầu. Vì sao chú giấu tấm bản đồ ấy, tôi sẽ không bao giờ biết. Có thể tôi đã nghĩ sai."

*Sau kết cục: [⏪ Về lúc đập bản đồ] Lần này nghe chú nói hết → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Vàng đen phun trào *(True)*

Sadie giáng búa tạ xuống tai khớp nối: khớp nối bật ra, cột dầu thô phun vọt lên đỉnh tháp, và tờ giấy từ bỏ quyền của Lyle rơi xuống đất đỏ ngập dầu. Chuông nhà thờ gióng mười hai tiếng, dầu bắn đen blazer kem và chiếc đồng hồ của Lyle. Bác Verna buông tay con trai và quay lưng. Harlan nói bốn trăm nghìn của Tulsa chỉ bằng một tuần dầu; đại diện Tulsa buông rơi tấm séc 400.000 đô. Sadie trả lại búa tạ, Harlan đặt tay lên vai cô; tờ lịch để bàn hiện tháng Mười năm 1987 cạnh cần bơm xa xa, rồi trang sổ công chứng nằm trên đất: dấu VOID đã khô, và tên Harlan bị ai đó ký đè lên sau khi đóng dấu.

**END_TRUE_SUPREME_A** (6s) — Sadie vung chiếc búa tạ cán ngắn đập xuống tai khớp nối đầu giếng; khớp nối xoay bật ra và cột dầu thô đen phun vọt lên tháp khoan. Sadie xòe bàn tay trái: tờ giấy từ bỏ quyền nhăn nhúm rơi xuống đất đỏ và bị dầu đen bắn thấm loang ngay.

**END_TRUE_SUPREME_B** (9s) — Sadie ở tiền cảnh cạnh khớp nối, nói thẳng với Lyle ngoài khung; cột dầu đen phun vọt lên tháp khoan phía sau, đám thợ reo hò. Cận cổ tay trái Lyle: mặt kính và mặt số đồng hồ vàng phủ đen dầu thô nên không còn thấy kim, dầu nhỏ giọt từ dây đeo xuống đất đỏ; phía trên là gương mặt sững sờ không còn một chút nụ cười, ngọn tháp chuông xa mờ phía sau. Chuông gióng mười hai tiếng.

**SADIE:** "Anh bảo trưa, Lyle. Trưa đây. Không nhân chứng, không bản bổ sung. Khu Chín là của tôi."

**END_TRUE_SUPREME_C** (6s) — Lyle đứng sững bên phải, blazer kem bị dầu đen bắn loang lổ từ vai xuống vạt áo; Verna bên trái buông cánh tay hắn và quay đi, váy mù tạt lấm dầu đen, tờ thế chấp giàn của ngân hàng tuột khỏi tay bác, đen kịt dầu, rơi xuống đất đỏ.

**END_TRUE_SUPREME_D** (9s) — Harlan bên trái đứng cạnh Sadie bên phải dưới mưa dầu đen, nói trong tiếng reo hò của đám thợ phía sau. Đại diện Tulsa há hốc nhìn cột dầu, tấm séc xanh nhạt tuột khỏi tay rơi dần xuống đất đỏ, dầu đen bắn lấm vest.

**HARLAN:** "Hai nghìn thùng mỗi ngày, Sadie. Bốn trăm nghìn của Tulsa chỉ bằng một tuần dầu."

**END_TRUE_SUPREME_E** (13s) — Sadie bên trái, khép môi, trao lại búa tạ cho Harlan bên phải; ông nhận lấy rồi đặt bàn tay chai sạn lên vai cô, cả hai ngước nhìn cột dầu. Cận tờ lịch để bàn trên chân gỗ nhỏ đặt trên bàn khảo sát, trang in 'OCTOBER 1987'; xa phía sau, một cần bơm dầu nhấp nhô mờ trên đồng cỏ. Cận trang giấy than của sổ công chứng nằm trên đất: dấu đỏ VOID đã khô trên dòng nhân chứng thứ hai, tên Harlan Boone nguệch ngoạc đè lên trên dấu bằng nét chữ nghiêng lạ.

**SADIE (VO):** "Tôi từng chết trong nghèo túng. Chú Harlan vẫn bên tôi. Giếng vẫn bơm. Nhưng có người đã ký thay chú Harlan. Sau khi đóng dấu."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

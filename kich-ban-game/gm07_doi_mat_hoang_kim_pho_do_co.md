# KỊCH BẢN PHÂN NHÁNH — ĐÔI MẮT HOÀNG KIM PHỐ ĐỒ CỔ: BÌNH SỨ VĨNH LẠC ẨN TRONG VỎ BÙN

> Bản kịch bản game `GM07` (`kich-ban-game/07_doi_mat_hoang_kim_pho_do_co`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE GOLDEN EYE OF ANTIQUE STREET: MING VASE IN CLAY*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Giám định cổ vật (Antique Appraisal), Đấu nhãn lực phân biệt thật-giả, Đập vỏ thạch cao lộ Quốc bảo (Treasure Reveal FMV) · Á Đông Hào Môn · Giám Định Cổ Vật & Đào Bảo (Antique Treasure Appraisal)

**Cơ chế:** kịch bản game GM07 · 11 cảnh, 5 kết cục, 8 lựa chọn · 2 cờ: `porcelain_scanned`, `resin_graft_found` · 1 lượt chơi 182–382s (trung vị 313s)

**Cấu trúc:** Dùng kính lúp soi bọt khí men sứ và bóc lớp bùn thạch cao bọc ngoài chiếc bình phế phẩm để lộ Quốc bảo Vĩnh Lạc 200 triệu tệ?

> Tại Đại hội Đấu Bảo Lưu Ly Xưởng (Bắc Kinh), truyền nhân giám định cổ vật Thẩm Uyển (Shen Wan) phải thắng cuộc thi 'Nhất Chân Nhất Giả' để giữ lại tấm biển hiệu trăm năm Thẩm Thị Cổ Trai trước gã chuyên gia giả mạo Lục Thần (Lu Chen). Lục Thần đã lén đổi chiếc bình giả được làm cũ bằng axit lên bệ nhung chính và vứt chiếc bình thật đã bị bọc kín bùn thạch cao vào sọt đồ phế thải góc sảnh!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `porcelain_scanned` | Bạn chưa mua chiếc bình bùn và quét XRF |
| `resin_graft_found` | Bạn chưa phát hiện keo nhựa thông dưới chân bình của Lục Thần |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Chiếc Bình Sứ Trên Bệ Vàng Bốc Mùi Axit & Món Đồ Phế Thải Nặng Khác T…"]
    S01 --> C1{"LỰA CHỌN 1: Chiếc Bình Sứ Trên Bệ Vàng Bốc…"}
    C1 -->|"1A · [Mua lại chiếc bình bọc bùn với giá 100 tệ & Quét Quang phổ 🔍] Thu hồi chiếc bì… (đặt cờ PORCELAIN_SCANNED)"| S01_INSPECT
    C1 -->|"1B · [Vạch mặt bình giả trực tiếp] Tố cáo ngay chiếc bình trên bệ vàng là đồ giả ngâ…"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC NHÃN LỰC 🔍] Bỏ 100 Tệ Mua Đứt Chiếc Bình Bọc Bùn & Bật Máy Quét…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Bỏ 100 Tệ Mua Đứt Chiếc Bình Bọ…"}
    C2 -->|"2A · [Soi vết sơn sửa bằng nhựa thông trên bình của Lục Thần 🔍] Chuẩn bị dung dịch c… (đặt cờ RESIN_GRAFT_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · [Bước lên Bục Đấu Bảo 💎] Ôm chiếc bình bọc bùn bước ra đối đầu với Lục Thần"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Lục Thần & Tô Mỹ Chế Nhạo Thẩm Uyển 'Ôm Cục Bùn Ra T…"]
    S01_TAUNT --> S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · [PHÁT HIỆN KỸ THUẬT 'TÂN TIẾP CỔ' 🔍] Đáy Thật Thân Giả Dán Bằng Keo N…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Đáy Thật Thân Giả Dán Bằng Keo…"}
    C3 -->|"3A · [Bước chuyển kịch tính ⚡] [THỬ THÁCH BỨC TRANH CỔ 📜] Soi Đèn Ngược Sáng Tìm Lớp…"| S01_SCROLL_TEST
    C3 -->|"3B · [Hội tụ Bàn Đấu Bảo 💎] Để Lục Thần và Tô Mỹ cười nhạo chiếc bình bọc bùn trước…"| S01_TAUNT
    S01_PRESSURE["S01_PRESSURE · [BIỂN HIỆU TRĂM NĂM 🏮] Lục Thần Hóa Ra Là Học Trò Cũ Của Cha & Lý Do…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Lục Thần Hóa Ra Là Học Trò Cũ C…"}
    C4 -->|"4A · [Gài bẫy ký khế ước 'Giả 1 Đền 10' 🩸] Bắt Lục Thần ký cam kết nếu bình của hắn…"| S03
    C4 -->|"4B · [Đập vỡ lớp vỏ bùn lộ Quốc Bảo ngay 💎] Dùng búa ngọc gõ vỡ lớp thạch cao trước… (cần cờ PORCELAIN_SCANNED: đi 1A)"| S02
    S01_SCROLL_TEST["S01_SCROLL_TEST · [THỬ THÁCH BỨC TRANH CỔ 📜] Soi Đèn Ngược Sáng Tìm Lớp Giấy Tuyên Thàn…"]
    S01_SCROLL_TEST --> S01_TAUNT
    S03["S03 · Ký Cam Kết 'Đồ Giả Đền Gấp Mười' — Khóa Chặt Đường Lui Của Kẻ Gian"]
    S03 --> C5{"LỰA CHỌN 5: Ký Cam Kết 'Đồ Giả Đền Gấp Mười…"}
    C5 -->|"5A · [Bước chuyển kịch tính ⚡] [ĐỊNH HUYỆT BÚA NGỌC 🔨] Xác Định Đường Gân Thạch Cao…"| S03_JADE_HAMMER_PREP
    C5 -->|"5B · [Gõ búa ngọc bóc vỏ bùn lộ Bình Sứ Vĩnh Lạc 💎] Đập vỡ lớp thạch cao xám trước m… (cần cờ PORCELAIN_SCANNED: đi 1A)"| S02
    S02["S02 · [NÚT HỘI TỤ 2 💎] Búa Ngọc Gõ Rơi Lớp Bùn Xám — Quốc Bảo Thanh Hoa Vĩn…"]
    S02 --> S02_THE_BUYER
    S03_JADE_HAMMER_PREP["S03_JADE_HAMMER_PREP · [ĐỊNH HUYỆT BÚA NGỌC 🔨] Xác Định Đường Gân Thạch Cao Để Gõ Vỡ Vỏ Bùn…"]
    S03_JADE_HAMMER_PREP --> C6{"LỰA CHỌN 6: Xác Định Đường Gân Thạch Cao Để…"}
    C6 -->|"6A · [Gõ búa ngọc bóc vỏ bùn lộ Bình Sứ Vĩnh Lạc 💎] Đập vỡ lớp thạch cao xám trước m… (cần cờ PORCELAIN_SCANNED: đi 1A)"| S02
    C6 -->|"6B · [Dội trà sôi làm rụng đáy chiếc bình giả của Lục Thần 🔥] Vạch trần thủ thuật dá… (cần cờ PORCELAIN_SCANNED: đi 1A)"| END_REDEEM
    C6 -->|"6C · [Ngần ngại chưa dám đập vỏ bùn ⛓️] Sợ làm vỡ bình bên trong nên chần chừ (khi CHƯA có cờ PORCELAIN_SCANNED (1A))"| END_KARMA
    S02_THE_BUYER["S02_THE_BUYER · [CHÉN TRÀ TRÊN TAY 🍵] Tô Mỹ Quỳ Xin & Ấm Trà Sôi Có Thể Hủy Luôn Đời…"]
    S02_THE_BUYER --> C7{"LỰA CHỌN 7: Tô Mỹ Quỳ Xin & Ấm Trà Sôi Có T…"}
    C7 -->|"7A · [Dội trà sôi làm rụng đáy bình giả của Lục Thần & Chiếu phổ Tia X 💎] Bóc trần m… (cần cờ RESIN_GRAFT_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · [Chỉ nhận giải Nhất Đấu Bảo ⚡] Nhận cúp vô địch mà chưa buộc Lục Thần đền gấp 1…"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Một Chén Trà Sôi Làm Bình Giả Rụng Đáy & Tô Mỹ Hối H…"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Một Chén Trà Sôi Làm Bình Giả R…"}
    C8 -->|"8A · [KẾT CỤC 1 — ĐỆ NHẤT ĐÔI MẮT HOÀNG KIM KINH THÀNH 👑] Nhận ấn Chưởng Nhãn Hội Cổ…"| END_TRUE_SUPREME
    C8 -->|"8B · [Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🏛️ KẾT CỤC 5 (PALACE MUSEUM HONOR): Hiến…"| END_TRUE_MUSEUM
    END_REDEEM(["REDEMPTION ENDING · Lột Trần Mối Ghép Keo Nhựa Thông Trên Bình Của Lục Thần Trước (- Nối…"])
    END_KARMA(["BAD ENDING (KARMA) · Chưa Mua Đứt Chiếc Bình Bọc Bùn Nên Bị Tô Mỹ Giật Lại & Thức Tỉnh (-…"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Thắng Nhờ Bình Thật Nhưng Chưa Làm Rụng Đáy Bình Giả Của Lục Thần (-…"])
    END_TRUE_SUPREME(["TRUE ENDING · Thẩm Thị Cổ Trai Vang Danh Thiên Hạ & Quốc Bảo 200 Triệu Tệ"])
    END_TRUE_MUSEUM(["SPECIAL ENDING · Hiến Tặng Triển Lãm Cố Cung & Khắc Tên Gia Tộc Họ Thẩm"])
```

### Tuyến nhân vật
* **Shen Wan:** Nữ Truyền Nhân Giám Định Cổ Vật Đôi Mắt Hoàng Kim / Nữ chính
* **Lu Chen:** Gã Đại Sư Giả Mạo Chuyên Làm Đồ Cổ Giả Bằng Hóa Chất
* **Su Mei:** Ả trợ lý đánh tráo chiếc bình thật vào giỏ đồ phế thải
* **President Qin:** Viện Trưởng Bảo Tàng Cố Cung & Chủ Khảo Đại Hội Đấu Bảo

**Chủ đề:** Lớp bùn đất thế gian có thể che mờ mắt kẻ phàm phu, nhưng không thể giấu được ánh men sứ sáu trăm năm trước đôi mắt chân truyền

---

### S01 · Chiếc Bình Sứ Trên Bệ Vàng Bốc Mùi Axit & Món Đồ Phế Thải Nặng Khác Thường · 32s

*🎬 HỒI I — MỞ MÀN: Đại hội Đấu Bảo Lưu Ly Xưởng · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Giữa sảnh đấu bảo, Lục Thần và Tô Mỹ ép Thẩm Uyển nhận định chiếc bình trên bệ vàng là đồ thật nhà Minh hoặc phải giao nộp biển hiệu Thẩm Thị Cổ Trai. Khi đưa kính lúp 60x lại gần, Thẩm Uyển phát hiện chiếc bình trên bệ là hàng giả ngâm axit flohydric, còn chiếc bình bọc bùn đất xám xịt bị vứt trong giỏ phế phẩm dưới chân bàn lại lộ ra một vệt men xanh Tô Ma Ly cực hiếm!

**S01_A** (5s) — Toàn cảnh sảnh Đấu Bảo Lưu Ly Xưởng: chiếc bình sứ đặt trên bệ lụa vàng giữa vòng vây các nhà sưu tầm. Cắt Hard Cut trung cảnh cận: Thẩm Uyển (môi khép) đeo găng trắng, đưa kính lúp cán ngọc 60x soi sát vào lớp men chiếc bình trên bệ.

**DẪN CHUYỆN - SHEN WAN (VO):** "Đồ giả trên bệ vàng. Báu vật trong sọt rác."

**S01_B** (10s) — Lục Thần (SCREEN-LEFT) phe phẩy quạt giấy bên cạnh Tô Mỹ (SCREEN-RIGHT) đang cầm khế ước 'SHEN ANTIQUE HALL DEED'. Cắt Hard Cut cận cảnh Lục Thần cười ngạo mạn ép Thẩm Uyển kết luận.

**LU CHEN (CƯỜI KHẨY):** "Hết giờ rồi Thẩm Uyển! Mau thừa nhận cô không đủ trình thẩm định bảo vật nhà Minh này và giao nộp tấm biển hiệu gia tộc ra đây!"

**S01_C** (11s) — Thẩm Uyển (môi khép) cúi nhìn sọt đồ phế thải dưới chân bàn của Tô Mỹ: một chiếc bình bọc bùn xám xấu xí đang nằm nghiêng. Cắt Hard Cut cực cận: qua một khe nứt nhỏ trên lớp vỏ bùn thạch cao, sắc xanh lam trầm mặc của quặng Tô Ma Ly triều Vĩnh Lạc ánh lên!

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Khoan đã—ẩn dưới lớp vỏ bùn thạch cao trong giỏ phế thải kia chính là sắc xanh Tô Ma Ly chân chính của triều Vĩnh Lạc!"

**S01_D** (6s) — Chiếc kính lúp cán ngọc của Thẩm Uyển (môi khép) rời khỏi bệ vàng, chậm rãi hướng về giỏ đồ phế thải dưới chân bàn.

**[LỰA CHỌN 1]**
* **1A ([Mua lại chiếc bình bọc bùn với giá 100 tệ & Quét Quang phổ 🔍] Thu hồi chiếc bình trong giỏ rác & bật máy quét Tia X (`porcelain_scanned=true`))** → `S01_INSPECT` *(đặt cờ PORCELAIN_SCANNED)*
* **1B ([Vạch mặt bình giả trực tiếp] Tố cáo ngay chiếc bình trên bệ vàng là đồ giả ngâm axit)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC NHÃN LỰC 🔍] Bỏ 100 Tệ Mua Đứt Chiếc Bình Bọc Bùn & Bật Máy Quét Huỳnh Quang Tia X! · 33s

*🔍 HỒI II.A: Từ `S01`*

> Thẩm Uyển giả vờ thích chiếc bình bọc bùn trong giỏ phế thải và trả cho Tô Mỹ 100 tệ kèm giấy bán đứt 'đồ bỏ đi không khiếu nại'. Ngay khi cầm chiếc bình về bàn mình, Thẩm Uyển dùng chiếc búa ngọc gõ nhẹ vào đáy bình: tiếng ngân trong trẻo như chuông đồng vang lên và máy quét Tia X xác nhận niên đại năm 1415!

**S01_INSPECT_A** (12s) — Thẩm Uyển (môi khép) đặt tờ 100 tệ vào tay Tô Mỹ để mua đứt chiếc bình bọc bùn trong giỏ phế phẩm trước nụ cười khinh thường của ả. Cắt Hard Cut cận cảnh (Góc 2): Thẩm Uyển dùng đầu búa ngọc gõ nhẹ vào thành bình tạo ra âm thanh ngân vang như chuông khánh.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Bán đứt cho tôi với giá một trăm tệ như đồ phế thải—nhưng âm ngân chuông khánh và quang phổ Tia X đã xác nhận đây là tuyệt tác Vĩnh Lạc năm 1415!"

**S01_INSPECT_A2** (6s) — Màn hình máy quét quang phổ Tia X hiện rõ dòng chữ xanh 'COBALT ORE: 1415 AD AUTHENTIC'.

**S01_INSPECT_B** (10s) — Tô Mỹ búng tờ một trăm tệ, ký vội vào tờ giấy bán đứt.

**SU MEI (CƯỜI, ĐẾM TỜ TIỀN):** "Một trăm tệ cho đồ rác, không hoàn lại. Nhà họ Thẩm đúng là mù thật rồi, cô Thẩm."

**S01_INSPECT_C** (5s) — Búa ngọc gõ rất nhẹ vào đáy bình, một làn bụi xám rơi xuống trong tiếng ngân như chuông đồng.

**[LỰA CHỌN 2]**
* **2A ([Soi vết sơn sửa bằng nhựa thông trên bình của Lục Thần 🔍] Chuẩn bị dung dịch cồn tẩy lộ vết ghép đáy trên chiếc bình giả)** → `S01_CLUE_HUB` *(đặt cờ RESIN_GRAFT_FOUND)*
* **2B ([Bước lên Bục Đấu Bảo 💎] Ôm chiếc bình bọc bùn bước ra đối đầu với Lục Thần)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Lục Thần & Tô Mỹ Chế Nhạo Thẩm Uyển 'Ôm Cục Bùn Ra Thi Đấu Bảo' · 32s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`, `S01_SCROLL_TEST`*

> Thấy Thẩm Uyển đặt chiếc bình bọc bùn xám xịt nhặt từ sọt rác lên bàn đấu bảo đối diện chiếc bình bóng loáng của mình, Lục Thần và Tô Mỹ cười nghiêng ngả trước mặt hàng trăm khách quý.

**S01_TAUNT_A** (12s) — Tô Mỹ cười lớn gọi cả sảnh nhìn và chỉ vào chiếc bình bọc bùn của Thẩm Uyển. Cắt Hard Cut cận cảnh Tô Mỹ cười chanh chua.

**SU MEI (CƯỜI LỚN):** "Mọi người nhìn xem kìa! Thẩm Uyển vừa nhặt cái bình đất bọc bùn từ trong sọt rác của tôi ra để thi Đấu Bảo đấy!"

**S01_TAUNT_B** (11s) — Lục Thần chắp tay sau lưng đứng bên chiếc bình trên bệ vàng của hắn. Cắt Hard Cut cận cảnh Lục Thần lớn tiếng tuyên bố.

**LU CHEN (NGẠO MẠN):** "Đem một cục bùn đất ra đấu với bảo vật nhà Minh của ta ư?! Đôi mắt Hoàng Kim của nhà họ Thẩm chính thức mù thật rồi!"

**S01_TAUNT_C** (9s) — Toàn cảnh bàn đấu bảo: chiếc bình bọc bùn xám xịt đối diện chiếc bình bóng loáng trên bệ vàng, giữa hàng trăm ánh mắt.

*[Tiếp tục ▶] Lục Thần treo tấm biển lên → `S01_PRESSURE`*

### S01_CLUE_HUB · [PHÁT HIỆN KỸ THUẬT 'TÂN TIẾP CỔ' 🔍] Đáy Thật Thân Giả Dán Bằng Keo Nhựa Thông Trên Bình Của Lục Thần · 32s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Thẩm Uyển nhận ra Lục Thần đã dùng mảnh đáy vỡ của một chiếc bát cổ thật dán ghép vào phần thân bình mới nung bằng keo nhựa thông — chỉ cần nhỏ nước sôi hoặc cồn cao độ là mối ghép sẽ tự rời ra!

**S01_CLUE_HUB_A** (12s) — Thẩm Uyển (môi khép) nhìn kỹ vòng chân đế chiếc bình của Lục Thần. Cắt Hard Cut cực cận đường keo nhựa thông mỏng dính nối giữa mảnh đáy cũ và thân bình mới.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Hắn đã dùng thủ thuật 'tân tiếp cổ' gắn mảnh đáy cũ vào thân bình mới bằng keo nhựa thông. Chỉ cần một chén trà sôi dội lên là chiếc bình giả sẽ tự rụng đáy!"

**S01_CLUE_HUB_B** (8s) — Dưới kính lúp, đường keo nhựa thông màu hổ phách lộ ra quanh chân bình của Lục Thần.

**S01_CLUE_HUB_C** (12s) — Lục Thần nghiêng người qua vai Thẩm Uyển, che chiếc bình khỏi tầm nhìn của cô.

**LU CHEN (MỈM CƯỜI, SÁT TAI CÔ):** "Nhìn kỹ thế, cô Thẩm? Cha cô cũng từng nhìn kỹ như vậy. Có cứu được ông ấy đâu."

**[LỰA CHỌN 3]**
* **3A ([Bước chuyển kịch tính ⚡] [THỬ THÁCH BỨC TRANH CỔ 📜] Soi Đèn Ngược Sáng Tìm Lớp Giấy Tuyên Thành Ẩn Trong Tranh Giả)** → `S01_SCROLL_TEST`
* **3B ([Hội tụ Bàn Đấu Bảo 💎] Để Lục Thần và Tô Mỹ cười nhạo chiếc bình bọc bùn trước khi đập vỏ)** → `S01_TAUNT`

### S01_PRESSURE · [BIỂN HIỆU TRĂM NĂM 🏮] Lục Thần Hóa Ra Là Học Trò Cũ Của Cha & Lý Do Hắn Hận Nhà Họ Thẩm · 37s

*🏮 HỒI II.C: Từ `S01_TAUNT`*

> Lục Thần treo tấm biển Thẩm Thị Cổ Trai lên ngay cạnh bàn đấu như chiến lợi phẩm. Hắn tiết lộ từng là học trò của cha cô và bị đuổi khỏi tiệm vì xuất thân thấp kém, dù có đôi mắt giỏi nhất phố. Thẩm Uyển lần đầu tự hỏi gia tộc mình có thật sự trong sạch như cô vẫn tin.

**S01_PRESSURE_A** (7s) — Tấm biển gỗ Thẩm Thị Cổ Trai được kéo lên treo cạnh sân khấu, đong đưa nhẹ giữa hội trường.

**S01_PRESSURE_B** (12s) — Lục Thần đặt tay lên tấm biển như chạm vào vết thương cũ. Cận cảnh vết sẹo bỏng cũ trên cổ tay hắn.

**LU CHEN (KHÔNG CÒN CƯỜI):** "Tôi quét tiệm cha cô chín năm. Đôi mắt giỏi nhất con phố này. Ông ấy đuổi tôi vì cái họ của tôi."

**S01_PRESSURE_C** (10s) — Thẩm Uyển (môi khép) ngẩng nhìn tên gia tộc trên tấm biển, lần đầu không thấy nó sáng như xưa.

**DẪN CHUYỆN - SHEN WAN (VO):** "Hắn nói dối. Chắc chắn là vậy. Thế sao tôi lại nhớ vết sẹo đó?"

**S01_PRESSURE_D** (8s) — Máy theo Thẩm Uyển đi ngang dưới tấm biển đang đong đưa về lại bàn đấu, tay vẫn siết chiếc kính lúp.

**[LỰA CHỌN 4]**
* **4A ([Gài bẫy ký khế ước 'Giả 1 Đền 10' 🩸] Bắt Lục Thần ký cam kết nếu bình của hắn là đồ giả thì mất toàn bộ gia sản)** → `S03`
* **4B ([Đập vỡ lớp vỏ bùn lộ Quốc Bảo ngay 💎] Dùng búa ngọc gõ vỡ lớp thạch cao trước mặt Viện trưởng Tần)** → `S02` *(cần cờ PORCELAIN_SCANNED: đi 1A)* · khi bị khóa: Bạn chưa mua chiếc bình bùn và quét XRF

### S01_SCROLL_TEST · [THỬ THÁCH BỨC TRANH CỔ 📜] Soi Đèn Ngược Sáng Tìm Lớp Giấy Tuyên Thành Ẩn Trong Tranh Giả · 32s

*📜 HỒI II.A3: Từ `S01_CLUE_HUB`*

> Trước khi bước vào món sứ quyết định, Thẩm Uyển dùng đèn chiếu ngược xuyên qua bức họa sơn thủy của Lục Thần, vạch trần con dấu chu sa mới in bằng mực công nghiệp chưa kịp thấm sợi giấy.

**S01_SCROLL_TEST_A** (8s) — Thẩm Uyển (môi khép) đưa ngọn đèn soi phía sau bức tranh lụa. Cắt Hard Cut cực cận: lớp mực in công nghiệp nổi váng trên bề mặt thay vì thấm sâu vào thớ giấy cổ. Cắt Hard Cut góc 3: ánh mắt tinh anh của Thẩm Uyển nắm trọn 2 điểm dẫn trước.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Chu sa cổ thấm sâu vào từng thớ giấy dâu qua hàng thế kỷ—còn con dấu giả của hắn chỉ nổi bồng bềnh trên bề mặt!"

**S01_SCROLL_TEST_B** (7s) — Máy trượt ngang khi ánh đèn xuyên qua bức họa, sợi giấy dâu hiện lên như mạch máu.

**S01_SCROLL_TEST_C** (11s) — Thẩm Uyển giữ đèn phía sau bức tranh để cả hàng khách quý cùng nhìn.

**SHEN WAN (ĐỀU GIỌNG, NÓI VỚI MỌI NGƯỜI):** "Sáu trăm năm thì mực phải chìm vào giấy. Con dấu này còn chưa học bơi."

**S01_SCROLL_TEST_D** (6s) — Khóe miệng Lục Thần cứng lại, tay vẫn giữ nguyên trên thành ghế.

*[Tiến vào Hiệp Quyết Định: Bình Sứ Vĩnh Lạc 💎] Đối mặt Lục Thần tại bàn Đấu Bảo trung tâm → `S01_TAUNT`*

### S03 · Ký Cam Kết 'Đồ Giả Đền Gấp Mười' — Khóa Chặt Đường Lui Của Kẻ Gian · 30s

*🩸 HỒI III: Từ `S01_PRESSURE`*

> Thẩm Uyển đẩy bản khế ước quy tắc Lưu Ly Xưởng ra: 'Ai mang đồ giả lên bàn Đấu Bảo phải đền gấp 10 lần và vĩnh viễn rời khỏi ngành đồ cổ'. Lục Thần cười lớn ấn dấu tay đỏ chót lên khế ước đúng lúc Viện trưởng Bảo tàng Cố Cung Tần bước vào!

**S03_A** (8s) — Thẩm Uyển (môi khép) trải tấm khế ước lụa đỏ 'SHEN ANTIQUE HALL DEED' ra bàn. Cắt Hard Cut cực cận: Lục Thần đóng thẳng con dấu cá nhân của hắn lên điều khoản đền gấp 10 lần. Cắt Hard Cut góc 3: Viện trưởng Bảo tàng Cố Cung Tần bước vào giữa đại sảnh.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Hắn đóng dấu vào bản cam kết đền gấp mười lần không chút do dự—đúng lúc Viện trưởng Bảo tàng Cố Cung Tần bước vào chấm giải!"

**S03_B** (12s) — Lục Thần ấn ngón cái đỏ chót lên khế ước, giơ lên cho mọi người cùng thấy.

**LU CHEN (ẤN DẤU ĐẦY PHÔ TRƯƠNG):** "Gấp mười hả, cô Thẩm? Hai mươi đi. Để tổ tiên cô xem cô trả tiền."

**S03_C** (10s) — Viện trưởng Tần chống gậy bước vào, đám đông tự rẽ sang hai bên, tiếng xì xào tắt dần.

**[LỰA CHỌN 5]**
* **5A ([Bước chuyển kịch tính ⚡] [ĐỊNH HUYỆT BÚA NGỌC 🔨] Xác Định Đường Gân Thạch Cao Để Gõ Vỡ Vỏ Bùn Mà Không Trầy Men Sứ)** → `S03_JADE_HAMMER_PREP`
* **5B ([Gõ búa ngọc bóc vỏ bùn lộ Bình Sứ Vĩnh Lạc 💎] Đập vỡ lớp thạch cao xám trước mắt Viện trưởng Tần)** → `S02` *(cần cờ PORCELAIN_SCANNED: đi 1A)* · khi bị khóa: Bạn chưa mua chiếc bình bùn và quét XRF

### S02 · [NÚT HỘI TỤ 2 💎] Búa Ngọc Gõ Rơi Lớp Bùn Xám — Quốc Bảo Thanh Hoa Vĩnh Lạc Tỏa Sáng Rực Rỡ! · 36s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S01_PRESSURE`, `S03`, `S03_JADE_HAMMER_PREP`*

> Trước toàn bộ giới sưu tầm và Viện trưởng Tần, Thẩm Uyển nâng chiếc búa ngọc gõ đúng 3 nhịp vào huyệt kết nối của lớp bùn thạch cao: từng mảng vỏ bùn xám tách rời rơi xuống bàn, để lộ ra chiếc *Bình Sứ Thanh Hoa Mai Bình Triều Minh Vĩnh Lạc* trắng trong như ngọc với họa tiết rồng mây xanh Tô Ma Ly tuyệt mỹ trị giá 200 triệu tệ!

**S02_A** (12s) — Thẩm Uyển (môi khép, thần thái định tĩnh) cầm chiếc búa ngọc gõ nhẹ nhàng nhưng chuẩn xác vào điểm giữa chiếc bình bọc bùn. Cắt Hard Cut cực cận (Góc 2): lớp vỏ bùn thạch cao nứt toác làm đôi, bong tróc rơi xuống mặt bàn gỗ trắc.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Gõ rơi lớp áo bùn đất bên ngoài, và hãy chiêm ngưỡng chiếc Mai Bình Thanh Hoa Ngự Dụng của Hoàng đế Vĩnh Lạc—nguyên vẹn suốt sáu trăm năm qua!"

**S02_A2** (7s) — Dưới ánh đèn chiếu, chiếc Bình Sứ Thanh Hoa Vĩnh Lạc hiện ra hoàn mỹ với sắc xanh Tô Ma Ly sâu thẳm và dòng lạc khoản 'MING YONGLE IMPERIAL'.

**S02_A3** (6s) — Viện trưởng Tần bước vội lên đeo kính lúp ngắm nhìn trong sự chấn động tột độ, còn Lục Thần và Tô Mỹ chết điếng!

**S02_B** (11s) — Viện trưởng Tần nâng kính lúp soi kỹ họa tiết hoa văn và đáy bình của Thẩm Uyển. Cắt Hard Cut cận cảnh Viện trưởng Tần xúc động tuyên bố giá trị chiếc bình.

**PRESIDENT QIN (KINH NGẠC):** "Đúng là quặng xanh Tô Ma Ly có đốm rỉ sắt tự nhiên! Chiếc bình ngự dụng Vĩnh Lạc này trị giá ít nhất hai trăm triệu nhân dân tệ!"

*[Tiếp tục ▶] Tô Mỹ lao tới → `S02_THE_BUYER`*

### S03_JADE_HAMMER_PREP · [ĐỊNH HUYỆT BÚA NGỌC 🔨] Xác Định Đường Gân Thạch Cao Để Gõ Vỡ Vỏ Bùn Mà Không Trầy Men Sứ · 33s

*🔨 HỒI III.B: Từ `S03`*

> Lục Thần thách Thẩm Uyển gõ vỡ lớp thạch cao cứng như đá mà không làm vỡ nát chiếc bình bên trong. Thẩm Uyển áp tai nghe độ rỗng giữa lớp bùn và lớp men sứ để tìm đúng 'huyệt thoát lực'!

**S03_JADE_HAMMER_PREP_A** (12s) — Thẩm Uyển (môi khép) gõ nhẹ đầu búa ngọc dọc theo thân bình bọc bùn để nghe độ vang. Cắt Hard Cut cực cận: điểm rỗng 2mm giữa lớp vỏ thạch cao và lớp men sứ cổ được xác định chính xác.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Khoảng rỗng hai mi-li-mét nằm ngay đường gân vai bình—chỉ một nhát búa chuẩn xác sẽ bóc tách lớp vỏ bùn mà không chạm tới một hạt men!"

**S03_JADE_HAMMER_PREP_A2** (6s) — Lục Thần và Tô Mỹ nín thở cầu mong Thẩm Uyển gõ mạnh làm vỡ chiếc bình.

**S03_JADE_HAMMER_PREP_B** (10s) — Lục Thần đưa chiếc búa ngọc về phía cô, cán hướng ra trước, nụ cười nhẹ.

**LU CHEN (KHẼ KHIÊU KHÍCH):** "Gõ sai một nhát, cái bình bùn của cô chỉ còn là mảnh vụn. Vẫn chắc chứ?"

**S03_JADE_HAMMER_PREP_C** (5s) — Thẩm Uyển (môi khép) áp tai vào lớp bùn, nhắm mắt, chỉ còn tiếng gõ rất khẽ của ngón tay.

**[LỰA CHỌN 6]**
* **6A ([Gõ búa ngọc bóc vỏ bùn lộ Bình Sứ Vĩnh Lạc 💎] Đập vỡ lớp thạch cao xám trước mắt Viện trưởng Tần)** → `S02` *(cần cờ PORCELAIN_SCANNED: đi 1A)* · khi bị khóa: Bạn chưa mua chiếc bình bùn và quét XRF
* **6B ([Dội trà sôi làm rụng đáy chiếc bình giả của Lục Thần 🔥] Vạch trần thủ thuật dán keo nhựa thông ngay lập tức)** → `END_REDEEM` *(cần cờ PORCELAIN_SCANNED: đi 1A)* · khi bị khóa: Bạn chưa mua chiếc bình bùn và quét XRF
* **6C ([Ngần ngại chưa dám đập vỏ bùn ⛓️] Sợ làm vỡ bình bên trong nên chần chừ)** → `END_KARMA` *(khi CHƯA có cờ PORCELAIN_SCANNED (1A))*

### S02_THE_BUYER · [CHÉN TRÀ TRÊN TAY 🍵] Tô Mỹ Quỳ Xin & Ấm Trà Sôi Có Thể Hủy Luôn Đời Người Vô Danh · 31s

*🍵 HỒI IV.B: Từ `S02`*

> Bình thật đã lộ diện, Thẩm Uyển thắng. Tô Mỹ bò tới xin cô dừng lại: dội trà làm rụng đáy bình giả nghĩa là cả xưởng thợ nghèo làm thuê cho Lục Thần sẽ mất việc và ra tòa. Thẩm Uyển phải chọn lật mặt đến cùng hay nhận giải rồi dừng ở đây.

**S02_THE_BUYER_A** (8s) — Hơi nước bốc lên từ vòi ấm đồng đang sôi, đặt ngay cạnh chân chiếc bình giả.

**S02_THE_BUYER_B** (12s) — Tô Mỹ quỳ bên mép bàn, trang điểm đã nhòe, tay bám vào chân bàn.

**SU MEI (QUỲ GỐI, RUN RẨY):** "Bốn mươi thợ lò đã nung chiếc bình đó. Họ không hề biết. Lật nó ra là tất cả phải ra tòa."

**S02_THE_BUYER_C** (11s) — Tay Thẩm Uyển (môi khép) đặt trên quai ấm đồng, không nhấc lên. Toàn cảnh hội trường nín thở chờ đợi.

**DẪN CHUYỆN - SHEN WAN (VO):** "Tôi đã thắng rồi. Rót thêm một lần nữa, tôi sẽ thành đúng thứ hắn nói về cha tôi."

**[LỰA CHỌN 7]**
* **7A ([Dội trà sôi làm rụng đáy bình giả của Lục Thần & Chiếu phổ Tia X 💎] Bóc trần màn tráo cổ vật của Lục Thần & Tô Mỹ (`porcelain_scanned=true`))** → `S04_BROADCAST` *(cần cờ RESIN_GRAFT_FOUND: đi 2A)* · khi bị khóa: Bạn chưa phát hiện keo nhựa thông dưới chân bình của Lục Thần
* **7B ([Chỉ nhận giải Nhất Đấu Bảo ⚡] Nhận cúp vô địch mà chưa buộc Lục Thần đền gấp 10 lần theo khế ước)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Một Chén Trà Sôi Làm Bình Giả Rụng Đáy & Tô Mỹ Hối Hận Vì Bán Quốc Bảo Giá 100 Tệ! · 32s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_THE_BUYER`*

> Thẩm Uyển rót một ấm trà sôi dội thẳng lên chân đế chiếc bình của Lục Thần kèm kết quả quét Tia X trên màn hình lớn: lớp keo nhựa thông tan chảy làm chiếc bình của Lục Thần rụng rời phần đáy ngay trên bệ vàng! Biết chính tay mình đã bọc bùn chiếc bình thật rồi lại bán cho Thẩm Uyển lấy 100 tệ, Lục Thần tức đến mức ngất xỉu!

**S04_BROADCAST_A** (12s) — Thẩm Uyển (môi khép) nghiêng ấm tử sa dội dòng nước trà sôi 100°C quanh chân đế chiếc bình của Lục Thần. Cắt Hard Cut cực cận (Góc 2): lớp keo nhựa thông sủi bọt tan chảy, làm phần thân bình mới nung tách rời đổ gục xuống bệ vàng!

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Một chén trà sôi làm tan chảy keo nhựa thông chỉ trong năm giây! Và cảm ơn cô nhé Tô Mỹ, vì đã bán đứt quốc bảo hai trăm triệu tệ cho tôi với giá đúng một trăm tệ!"

**S04_BROADCAST_A2** (8s) — Lục Thần điên tiết quay sang trách mắng Tô Mỹ vì đã bán chiếc bình 200 triệu tệ lấy đúng tờ 100 tệ!

**S04_BROADCAST_B** (12s) — Viện trưởng Tần giận dữ đập bàn tuyên bố trục xuất Lục Thần khỏi giới cổ ngoạn. Cắt Hard Cut cận cảnh ban tổ chức thu giữ toàn bộ tài sản thế chấp của Lục Thần giao cho Thẩm Uyển.

**PRESIDENT QIN (THỊNH NỘ):** "Dám mang đồ giả ngâm axit và dán keo lên đấu trường Lưu Ly Xưởng! Lục Thần, ngươi bị trục xuất vĩnh viễn và toàn bộ cửa hiệu phải bồi thường cho Thẩm Uyển!"

**[LỰA CHỌN 8]**
* **8A ([KẾT CỤC 1 — ĐỆ NHẤT ĐÔI MẮT HOÀNG KIM KINH THÀNH 👑] Nhận ấn Chưởng Nhãn Hội Cổ Vật & Treo cao biển vàng Thẩm Thị Cổ Trai)** → `END_TRUE_SUPREME`
* **8B ([Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🏛️ KẾT CỤC 5 (PALACE MUSEUM HONOR): Hiến Tặng Triển Lãm Cố Cung & Khắc Tên Gia Tộc Họ Thẩm)** → `END_TRUE_MUSEUM`

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Lột Trần Mối Ghép Keo Nhựa Thông Trên Bình Của Lục Thần Trước (-> Nối Tiếp S02) *(Redemption)*

Thẩm Uyển dùng khăn tẩm cồn lau nhẹ quanh chân đế chiếc bình của Lục Thần khiến mùi nhựa thông nồng nặc bốc lên và đáy bình bong rời ngay tại chỗ!

**END_REDEEM_Z** (10s) — Thẩm Uyển giơ chiếc khăn tẩm cồn lên trước mặt Lục Thần.

**SHEN WAN (GIƠ CHIẾC KHĂN LÊN):** "Nếu chiếc bình này sáu trăm tuổi, thưa Lục đại sư, thì cồn chẳng làm gì được nó."

**END_REDEEM_A** (12s) — Thẩm Uyển quệt khăn cồn quanh đáy bình của Lục Thần. Cắt Hard Cut cực cận phần đáy tách rời khỏi thân bình mới.

**SHEN WAN (ĐIỀM TĨNH):** "Đáy cũ dán vào thân mới bằng keo nhựa thông—'bảo vật nhà Minh' của anh vừa tự rụng làm hai mảnh rồi kìa Lục Thần!"

*Sau kết cục: [⚡ Nối tiếp Màn Đập Vỏ Bùn Lộ Quốc Bảo Vĩnh Lạc] Chuyển sang S02 → `S02` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Chưa Mua Đứt Chiếc Bình Bọc Bùn Nên Bị Tô Mỹ Giật Lại & Thức Tỉnh (-> Tua Về S01_INSPECT) *(Karma)*

Vì chưa trả tiền mua đứt chiếc bình bọc bùn từ đầu, ngay khi thấy vết men xanh lộ ra, Lục Thần lập tức nhận vơ đó là đồ của hắn! Thẩm Uyển bừng tỉnh quay lại 5 phút trước để bỏ 100 tệ mua đứt chiếc bình có giấy biên nhận trước!

**END_KARMA_Z** (6s) — Tô Mỹ giật lại chiếc bình ngay khi vệt men xanh lộ ra, Lục Thần bước tới ôm lấy và gọi đó là của mình.

**END_KARMA_A** (12s) — Lục Thần vội vã giật lại chiếc bình bọc bùn khi chưa có giấy mua bán. Cắt Hard Cut đôi mắt sắc bén của Thẩm Uyển khi quay ngược về 5 phút trước.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Quy tắc bất di bất dịch ở phố đồ cổ là phải trả tiền mua đứt trước khi mở bảo vật! Quay lại năm phút trước—đưa cho Tô Mỹ một trăm tệ mua đứt ngay!"

*Sau kết cục: [⏪ Thức tỉnh 5 phút trước — Trả 100 tệ mua đứt chiếc bình bọc bùn] Quay về S01_INSPECT → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Thắng Nhờ Bình Thật Nhưng Chưa Làm Rụng Đáy Bình Giả Của Lục Thần (-> Tua Lại) *(Bittersweet)*

Chiếc bình Vĩnh Lạc của Thẩm Uyển giành giải Nhất, nhưng Lục Thần vẫn ôm chiếc bình giả của hắn rút lui an toàn. Hãy tua lại để dội trà sôi làm rụng đáy bình giả của hắn trước công chúng!

**END_BITTERSWEET_Z** (8s) — Lục Thần ôm chiếc bình giả đi xuyên qua đám đông, vẫn gật đầu chào khách quý.

**LU CHEN (THÍCH THÚ, BỎ ĐI):** "Chúc mừng cục bùn của cô, cô Thẩm. Mai các cửa hiệu của tôi vẫn mở như thường."

**END_BITTERSWEET_A** (12s) — Thẩm Uyển (môi khép) cầm ấm trà sôi nhìn theo Lục Thần đang vội vã cất chiếc bình giả. Cắt Hard Cut ánh mắt quyết đoán mời người chơi tua lại.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Đừng để một kẻ làm đồ giả giữ lại thanh danh lừa đảo! Hãy tua lại và dội trà sôi bóc trần chiếc bình ghép đáy của hắn ngay!"

*Sau kết cục: [⏪ Tua lại dội Trà sôi làm rụng đáy bình giả của Lục Thần] Chuyển sang S04_BROADCAST → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Thẩm Thị Cổ Trai Vang Danh Thiên Hạ & Quốc Bảo 200 Triệu Tệ *(True)*

Viện trưởng Bảo tàng Cố Cung Tần đích thân trao Ấn Ngọc Chưởng Nhãn cho Thẩm Uyển trước tấm biển hiệu vàng Thẩm Thị Cổ Trai uy nghi giữa phố Lưu Ly Xưởng.

**END_TRUE_SUPREME_Z** (10s) — Viện trưởng Tần hai tay trao Ấn Ngọc Chưởng Nhãn trước biển hiệu Thẩm Thị Cổ Trai.

**PRESIDENT QIN (KHẼ CÚI ĐẦU):** "Cha cô đáng được ấn này từ hai mươi năm trước. Xin thứ lỗi vì chúng tôi đến muộn."

**END_TRUE_SUPREME_A** (12s) — Viện trưởng Tần trang trọng trao Ấn Ngọc Chưởng Nhãn cho Thẩm Uyển. Cắt Hard Cut góc thấp tôn vinh Thẩm Uyển đứng bên chiếc Bình Sứ Thanh Hoa Vĩnh Lạc rực rỡ.

**PRESIDENT QIN (KÍNH TRỌNG):** "Với đôi mắt nhìn xuyên lớp bùn đất thấu suốt sáu trăm năm lịch sử, Thẩm Thị Cổ Trai xứng danh đệ nhất kinh thành!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Trải nghiệm lại Đại hội Đấu Bảo từ Hồi I → `S01`*

#### END_TRUE_MUSEUM · SPECIAL ENDING – Hiến Tặng Triển Lãm Cố Cung & Khắc Tên Gia Tộc Họ Thẩm *(Kết phụ)*

Thẩm Uyển đưa chiếc Bình Sứ Thanh Hoa Vĩnh Lạc vào trưng bày tại Điện Bảo Hòa (Bảo tàng Cố Cung) mang tên 'Bộ Sưu Tập Thẩm Thị Cổ Trai', đưa danh tiếng gia tộc lên đỉnh cao quốc gia.

**END_TRUE_MUSEUM_Z** (6s) — Máy trôi qua Điện Bảo Hòa vắng lặng tới tủ kính đơn độc, nơi chiếc bình Vĩnh Lạc đứng dưới ánh đèn dịu.

**END_TRUE_MUSEUM_A** (12s) — Chiếc bình sứ Vĩnh Lạc tỏa sáng trong tủ kính chống đạn tại Bảo tàng Cố Cung. Cắt Hard Cut cận cảnh Thẩm Uyển mỉm cười tự hào bên tấm bảng vinh danh gia tộc họ Thẩm.

**DẪN CHUYỆN - THẨM UYỂN (VO):** "Quốc bảo thuộc về lịch sử dân tộc—và thanh danh Thẩm gia sẽ đời đời gắn liền với bảo vật này!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

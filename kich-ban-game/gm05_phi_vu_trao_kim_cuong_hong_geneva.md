# KỊCH BẢN PHÂN NHÁNH — ĐÊM ĐẤU GIÁ NGẦM GENEVA: MÀN TRÁO VIÊN KIM CƯƠNG HỒNG 80 TRIỆU ĐÔ

> Bản kịch bản game `GM05` (`kich-ban-game/05_phi_vu_trao_kim_cuong_hong_geneva`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE GENEVA PINK-DIAMOND HEIST GAMBIT*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Đấu trí Siêu trộm (Heist & Con-Artist), Giải mã bệ cân Laser 0.01g, Đấu giá tâm lý 80 triệu USD (High-Society Heist FMV) · Âu-Mỹ · Siêu Trộm Đấu Giá Ngầm (Geneva Diamond Heist & Mind-Game)

**Cơ chế:** kịch bản game GM05 · 11 cảnh, 5 kết cục, 7 lựa chọn · 2 cờ: `diamond_swapped`, `forgery_documented` · 1 lượt chơi 185–386s (trung vị 290.5s)

**Cấu trúc:** Dùng đồng hồ cơ cân bằng cảm biến trọng lượng 0.01 gram để thu hồi viên Kim Cương Hồng của gia tộc và dụ trùm buôn lậu bỏ 80 triệu USD mua lại viên đá giả?

> Tại hầm đấu giá tại Geneva, chuyên gia bảo mật kim hoàn Audrey Moreau thâm nhập để lấy lại viên 'Kim Cương Hồng Bình Minh' (Dawn Pink Diamond 24.5 carat) từng bị trùm buôn lậu Viktor Krane cướp khỏi xưởng kim hoàn của gia đình cô. Viktor đã gài sẵn một viên đá giả trên bệ cân cảm biến laser 4.90 gram để bẫy Audrey — nhưng Audrey không chỉ tráo lấy lại viên kim cương thật trong két sắt của hắn mà còn khiến chính Viktor hào hứng vung 80 triệu USD đấu giá mua lại viên đá giả của chính mình!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `diamond_swapped` | Bạn chưa tráo viên kim cương khỏi túi Viktor |
| `forgery_documented` | Bạn chưa thu bằng chứng chứng thư giả của Natasha |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Cái Bẫy Cảm Biến 4.90 Gram Dưới Bệ Kính & Phiên Đấu Giá 80 Triệu Đô M…"]
    S01 --> C1{"LỰA CHỌN 1: Cái Bẫy Cảm Biến 4.90 Gram Dưới…"}
    C1 -->|"1A · [Móc túi tráo đá & Cân bằng laser 4.900g 🔍] Giả vờ cụng ly để tráo viên đá thật… (đặt cờ DIAMOND_SWAPPED)"| S01_INSPECT
    C1 -->|"1B · [Đấu giá tâm lý trực diện] Bước thẳng vào bàn đấu giá nâng giá ép Viktor lộ bài"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC SIÊU TRỘM 🔍] Cú Va Chạm Ly Sâm-Panh 0.3 Giây: Thu Hồi Kim Cương…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Cú Va Chạm Ly Sâm-Panh 0.3 Giây…"}
    C2 -->|"2A · [Kiểm tra chứng thư GIA giả của Natasha 🔍] Thu thập bằng chứng Natasha làm giả… (đặt cờ FORGERY_DOCUMENTED)"| S01_CLUE_HUB
    C2 -->|"2B · [Bước vào Sàn Đấu Giá 💎] Giơ bảng đẩy giá lên 75 triệu USD để kích Viktor cắn c…"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Màn Đấu Giá Tâm Lý Nghẹt Thở: Đẩy Giá Lên 75 Triệu Đ…"]
    S01_TAUNT --> S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · [GIÁM ĐỊNH CHỨNG THƯ 🔍] Phát Hiện Natasha Dùng Bút Thử Nhiệt Đã Bị Ch…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Phát Hiện Natasha Dùng Bút Thử…"}
    C3 -->|"3A · [Bước chuyển kịch tính ⚡] [GIẢI MÃ LƯỚI LASER 🔴] Phun Sương Nước Hoa Phản Quang…"| S01_LASER_BYPASS
    C3 -->|"3B · [Hội tụ Sàn Đấu Giá 💎] Bắt đầu màn đấu giá tâm lý đẩy Viktor lên mức 80 triệu U…"| S01_TAUNT
    S01_PRESSURE["S01_PRESSURE · [ÁP LỰC SÀN ĐẤU GIÁ 💼] Viktor Đưa Ảnh Xưởng Kim Hoàn Của Cha & Natash…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Viktor Đưa Ảnh Xưởng Kim Hoàn C…"}
    C4 -->|"4A · [Cú nhử 80 Triệu Đô rồi buông bảng 🩸] Hô giá 79 triệu rồi đột ngột nhường Vikto…"| S03
    C4 -->|"4B · [Yêu cầu Kiểm định Nhiệt & Laser ngay tại bệ 💎] Đề nghị Chủ tịch Laurent dùng b… (cần cờ DIAMOND_SWAPPED: đi 1A)"| S02
    S01_LASER_BYPASS["S01_LASER_BYPASS · [GIẢI MÃ LƯỚI LASER 🔴] Phun Sương Nước Hoa Phản Quang & Hiệu Chỉnh Cả…"]
    S01_LASER_BYPASS --> S01_TAUNT
    S03["S03 · Cú Gõ Búa 80 Triệu Đô La — Viktor Tự Ký Lệnh Chuyển Khoản Mua Viên Đá…"]
    S03 --> S03_THE_DOOR
    S02["S02 · [NÚT HỘI TỤ 2 💎] Bút Thử Nhiệt Báo Đỏ Trên Viên Đá Của Viktor & Ánh L…"]
    S02 --> S02_LAURENT_OFFER
    S03_THE_DOOR["S03_THE_DOOR · [CÁNH CỬA BẾP 🚪] Kim Cương Đã Trong Tay: Rời Đi Ngay Hay Ở Lại Lật Mặ…"]
    S03_THE_DOOR --> C5{"LỰA CHỌN 5: Kim Cương Đã Trong Tay: Rời Đi…"}
    C5 -->|"5A · [Màn Kiểm Định Kim Cương Thật / Giả 💎] Bước lên bục giơ viên Kim Cương Hồng thậ… (cần cờ DIAMOND_SWAPPED: đi 1A)"| S02
    C5 -->|"5B · [Đập vỡ viên đá Spinel giả trên bệ 🔥] Dùng búa ngà gõ vỡ đôi viên đá thủy tinh… (cần cờ DIAMOND_SWAPPED: đi 1A)"| END_REDEEM
    C5 -->|"5C · [Rời đi sớm trước khi kiểm định ⛓️] Bước ra cửa khi chưa vạch mặt đường dây buô… (khi CHƯA có cờ DIAMOND_SWAPPED (1A))"| END_KARMA
    S02_LAURENT_OFFER["S02_LAURENT_OFFER · [LỜI ĐỀ NGHỊ KÍN 🤝] Laurent Xin Giữ Kín Vụ Bê Bối Để Cứu Sàn Đấu Giá…"]
    S02_LAURENT_OFFER --> C6{"LỰA CHỌN 6: Laurent Xin Giữ Kín Vụ Bê Bối Đ…"}
    C6 -->|"6A · [Trình chiếu Hồ sơ Vụ cướp 10 năm trước & Phong tỏa 80 triệu USD 💎] Phát bằng c… (cần cờ FORGERY_DOCUMENTED: đi 2A)"| S04_BROADCAST
    C6 -->|"6B · [Chỉ cầm viên kim cương rời đi ⚡] Lấy lại viên kim cương mà chưa tịch thu khoản…"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Tịch Thu Cả Kim Cương Lẫn 80 Triệu Đô Bồi Thường & C…"]
    S04_BROADCAST --> C7{"LỰA CHỌN 7: Tịch Thu Cả Kim Cương Lẫn 80 Tr…"}
    C7 -->|"7A · [KẾT CỤC 1 — NỮ HOÀNG KIM HOÀN GENEVA 👑] Đăng quang Chủ tịch Hội đồng Kim hoàn…"| END_TRUE_SUPREME
    C7 -->|"7B · [Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🦢 KẾT CỤC 5 (SOVEREIGN HEIST ESCAPE): Biế…"| END_TRUE_ESCAPE
    END_REDEEM(["REDEMPTION ENDING · Gõ Búa Vỡ Đôi Viên Đá Giả Ngay Trên Bệ Kiểm Định (- Nối Tiếp S02)"])
    END_KARMA(["BAD ENDING (KARMA) · Chạm Trúng Bẫy Laser Khi Chưa Tráo Đá & Thức Tỉnh (- Tua Về S01_INSPE…"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Lấy Lại Kim Cương Nhưng Chưa Tịch Thu 80 Triệu Đô Của Viktor (- Tua L…"])
    END_TRUE_SUPREME(["TRUE ENDING · Báu Vật Trở Về Chủ Cũ & Viktor Trắng Tay Trong Tù"])
    END_TRUE_ESCAPE(["SPECIAL ENDING · Biến Mất Trên Du Thuyền Hồ Geneva Cùng Kim Cương Hồng"])
```

### Tuyến nhân vật
* **Audrey:** Nữ Chuyên Gia Bảo Mật Kim Hoàn & Siêu Trộm Quý Cô / Nữ chính
* **Viktor:** Ông Trùm Buôn Lậu Đá Quý Ngầm Geneva
* **Natasha:** Nữ giám định viên biến chất làm giả giấy chứng nhận GIA cho Viktor
* **Director Laurent:** Chủ Tịch Sàn Đấu Giá Thụy Sĩ kiêm Đặc Phái Viên Di Sản Quốc Tế

**Chủ đề:** Đỉnh cao của nghệ thuật thu hồi báu vật là khiến kẻ cướp tự nguyện trả tám mươi triệu đô cho chiếc bẫy do chính hắn giăng ra

---

### S01 · Cái Bẫy Cảm Biến 4.90 Gram Dưới Bệ Kính & Phiên Đấu Giá 80 Triệu Đô Mở Màn · 32s

*🎬 HỒI I — MỞ MÀN: Hầm đấu giá ngầm Geneva · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Trong 5 phút xem mẫu trước giờ gõ búa, Viktor và Natasha cố tình mời Audrey lại gần bệ kính trưng bày viên Kim Cương Hồng: chúng đã đặt viên đá Spinel giả trên bệ cân laser 4.900g để chờ Audrey chạm vào là còi báo động hú vang, còn viên Kim Cương Hồng thật được Viktor cất trong hộp nhung trong túi áo vest của hắn!

**S01_A** (5s) — Toàn cảnh hầm đấu giá Geneva: viên đá hồng lấp lánh nằm giữa lồng tia laser đỏ rực. Cắt Hard Cut trung cảnh cận: Audrey (môi khép) đưa kính lúp kim hoàn lên mắt, nhận ra ngay độ khúc xạ đơn của viên đá Spinel giả trên bệ.

**DẪN CHUYỆN - AUDREY (VO):** "Tám mươi triệu đô. Và viên kim cương đang trưng bày là đồ giả."

**S01_B** (11s) — Viktor (SCREEN-LEFT) và Natasha (SCREEN-RIGHT) nâng ly sâm-panh nhìn Audrey đầy khiêu khích. Cắt Hard Cut cận cảnh Viktor vỗ nhẹ lên túi áo ngực nơi cất hộp kim cương thật.

**VIKTOR (CƯỜI KHẨY):** "Đang ngắm viên kim cương của người cha quá cố đấy à tiểu thư Moreau? Hãy giơ biển trả giá đi—hoặc thử chạm vào cái bệ đó xem chuyện gì xảy ra!"

**S01_C** (10s) — Audrey (môi khép) nhìn phần cộm nhỏ trên túi áo ngực của Viktor khi hắn cười.

**DẪN CHUYỆN - AUDREY (VO):** "Viên Dawn Pink thật nằm trong túi áo ngực hắn. Hắn muốn tôi chạm vào lồng kính."

**S01_D** (6s) — Đầu ngón tay Audrey dừng cách bệ kính một đốt tay, dưới tia sáng laser mảnh gần như vô hình.

**[LỰA CHỌN 1]**
* **1A ([Móc túi tráo đá & Cân bằng laser 4.900g 🔍] Giả vờ cụng ly để tráo viên đá thật từ túi Viktor lên bệ kiểm định (`diamond_swapped=true`))** → `S01_INSPECT` *(đặt cờ DIAMOND_SWAPPED)*
* **1B ([Đấu giá tâm lý trực diện] Bước thẳng vào bàn đấu giá nâng giá ép Viktor lộ bài)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC SIÊU TRỘM 🔍] Cú Va Chạm Ly Sâm-Panh 0.3 Giây: Thu Hồi Kim Cương Thật & Đổi Viên Đá Giả Vào Túi Viktor! · 35s

*🔍 HỒI II.A: Từ `S01`*

> Chỉ bằng một cú nghiêng người chạm ly sâm-panh với Viktor trong 0.3 giây, những ngón tay điêu luyện của Audrey đã rút êm hộp nhung trong túi áo ngực Viktor, lấy viên 'MOREAU DAWN 24.5CT' thật ra và đặt viên đá Spinel giả (cùng trọng lượng 4.900g đã gắn chip phản quang) vào lại túi áo Viktor!

**S01_INSPECT_A** (12s) — Audrey (môi khép) mỉm cười nâng ly sâm-panh chạm nhẹ vào ly của Viktor khiến hắn mất tập trung trong tích tắc. Cắt Hard Cut cực cận (Góc 2): bàn tay đeo găng lụa của Audrey lướt nhẹ rút chiếc hộp nhung từ túi ngực Viktor, tráo viên đá giả vào và thu hồi viên Kim Cương Hồng thật!

**DẪN CHUYỆN - AUDREY (VO):** "Không phẩy ba giây trong một cú chạm ly sâm-panh—viên Kim Cương Hồng thật đã trở về tay tôi, còn túi áo của Viktor giờ chỉ đựng viên đá giả!"

**S01_INSPECT_A2** (6s) — Dưới kính lúp của Audrey, dòng chữ khắc viền cạnh 'MOREAU DAWN 24.5CT' tỏa sáng rực rỡ.

**S01_INSPECT_B** (10s) — Audrey bật chế độ tự động chiếu kính hiển vi kiểm định lên màn hình lớn ngay khi búa đấu giá gõ xuống. Cắt Hard Cut nụ cười sắc sảo của Audrey khi chuẩn bị đẩy Viktor vào bẫy nâng giá 80 triệu USD.

**DẪN CHUYỆN - AUDREY (VO):** "Giờ thì hãy khiến Viktor tự móc hầu bao trả tám mươi triệu đô để mua lại cục thủy tinh vô giá trị của chính hắn!"

**S01_INSPECT_D** (7s) — Viktor vỗ nhẹ túi áo ngực, hài lòng, hoàn toàn không biết thứ bên trong đã đổi.

**[LỰA CHỌN 2]**
* **2A ([Kiểm tra chứng thư GIA giả của Natasha 🔍] Thu thập bằng chứng Natasha làm giả mã số kiểm định đá quý)** → `S01_CLUE_HUB` *(đặt cờ FORGERY_DOCUMENTED)*
* **2B ([Bước vào Sàn Đấu Giá 💎] Giơ bảng đẩy giá lên 75 triệu USD để kích Viktor cắn câu)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Màn Đấu Giá Tâm Lý Nghẹt Thở: Đẩy Giá Lên 75 Triệu Đô! · 34s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`, `S01_LASER_BYPASS`*

> Để rửa tiền và phô trương thanh thế (vì nghĩ tiền đấu giá sẽ chảy về lại tài khoản vỏ bọc của mình và viên đá thật vẫn nằm trong túi áo), Viktor liên tục giơ biển đè giá Audrey từ 50 triệu lên 75 triệu USD!

**S01_TAUNT_A** (9s) — Viktor ngạo nghễ giơ cao tấm bảng vàng số 01 giữa phòng đấu giá. Cắt Hard Cut lên bảng điện tử nhảy lên con số '$75,000,000'.

**VIKTOR (NGẠO NGHỄ):** "Bảy mươi lăm triệu đô la! Cô không đủ tiền đấu giá thắng tôi để chuộc lại báu vật gia tộc đâu Audrey!"

**S01_TAUNT_B** (8s) — Natasha ghé sát vai Viktor cười đắc ý. Cắt Hard Cut cận cảnh Natasha nhắc Viktor chốt mức giá 80 triệu USD.

**NATASHA (THÌ THẦM):** "Đẩy lên tám mươi triệu luôn đi Viktor! Đằng nào viên kim cương thật chẳng đang nằm gọn trong túi áo anh rồi!"

**S01_TAUNT_C** (10s) — Audrey (môi khép) hạ tấm biển xuống một chút, vừa đủ để Viktor tưởng cô đang đuối sức.

**DẪN CHUYỆN - AUDREY (VO):** "Hắn tưởng đang đấu giá với tôi. Hắn chỉ đang đấu giá với chính mình."

**S01_TAUNT_D** (7s) — Toàn cảnh phòng đấu giá im phắc, hàng trăm tấm biển đã hạ xuống, chỉ còn hai người trong cuộc.

*[Tiếp tục ▶] Giờ giải lao → `S01_PRESSURE`*

### S01_CLUE_HUB · [GIÁM ĐỊNH CHỨNG THƯ 🔍] Phát Hiện Natasha Dùng Bút Thử Nhiệt Đã Bị Chỉnh Lệch Để Lừa Khách Mua · 32s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Audrey phát hiện chiếc bút thử kim cương của Natasha trên bàn giám định đã bị gắn mạch giả để luôn kêu 'BÍP' xanh dù chạm vào thủy tinh hay đá Spinel.

**S01_CLUE_HUB_A** (12s) — Audrey (môi khép) lặng lẽ đổi chiếc bút thử nhiệt gian lận của Natasha bằng chiếc bút thử nhiệt chuẩn Thụy Sĩ của mình. Cắt Hard Cut cực cận chiếc bút thử thật nằm sẵn trên khay nhung của Chủ tịch Laurent.

**DẪN CHUYỆN - AUDREY (VO):** "Natasha đã độ lại bút thử nhiệt để chạm vào thủy tinh cũng báo đèn xanh. Hãy đổi chiếc bút chuẩn Thụy Sĩ vào khay kiểm định cuối cùng!"

**S01_CLUE_HUB_B** (8s) — Vết hàn thiếc li ti lộ ra khi nắp bút thử nhiệt bật mở trên bàn giám định.

**S01_CLUE_HUB_C** (12s) — Natasha đóng nắp bút lại ngay trước mặt Audrey, mắt vẫn nhìn xuống bàn.

**NATASHA (KHẼ, KHÔNG NGẨNG LÊN):** "Tôi đã ký bốn mươi tờ chứng thư như thế. Hãy hỏi xem hắn giữ gì dưới tên con gái tôi."

**[LỰA CHỌN 3]**
* **3A ([Bước chuyển kịch tính ⚡] [GIẢI MÃ LƯỚI LASER 🔴] Phun Sương Nước Hoa Phản Quang & Hiệu Chỉnh Cảm Biến 4.900g)** → `S01_LASER_BYPASS`
* **3B ([Hội tụ Sàn Đấu Giá 💎] Bắt đầu màn đấu giá tâm lý đẩy Viktor lên mức 80 triệu USD)** → `S01_TAUNT`

### S01_PRESSURE · [ÁP LỰC SÀN ĐẤU GIÁ 💼] Viktor Đưa Ảnh Xưởng Kim Hoàn Của Cha & Natasha Lén Báo Lối Thoát · 36s

*💼 HỒI II.C: Từ `S01_TAUNT`*

> Trong giờ giải lao, Viktor đặt trước mặt Audrey tấm ảnh xưởng kim hoàn cháy rụi của cha cô: hắn muốn cô biết hắn đã biết cô là ai. Ngay sau đó Natasha, kẻ làm giả chứng thư cho Viktor, lén cảnh báo lối ra phía tây đã có người canh. Lần đầu Audrey nghi rằng Natasha không hoàn toàn thuộc về hắn.

**S01_PRESSURE_A** (9s) — Viktor đặt một tấm ảnh lên quầy bar, đẩy nhẹ về phía Audrey. Cận cảnh tấm ảnh: biển hiệu xưởng Moreau cháy đen một nửa.

**VIKTOR (LỊCH SỰ):** "Cha cô cũng từng van xin, cô Moreau. Tối nay rời đi, thì mộ ông ấy vẫn được yên."

**S01_PRESSURE_B** (6s) — Audrey (môi khép) nhìn tấm ảnh rất lâu, không chạm vào, chỉ có mạch máu ở cổ đập nhanh hơn.

**S01_PRESSURE_C** (11s) — Natasha với lấy ly rượu qua vai Audrey, môi gần như không cử động.

**NATASHA (LƯỚT QUA SAU LƯNG):** "Cửa phía tây có hai người canh. Đi qua bếp. Tôi chưa nói gì cả."

**S01_PRESSURE_D** (10s) — Audrey (môi khép) nhìn theo Natasha quay lại bên Viktor và cười như chưa có gì.

**DẪN CHUYỆN - AUDREY (VO):** "Chuyên gia thẩm định của chính Viktor, vậy mà cô ta vừa liều mạng vì một người lạ. Tại sao?"

**[LỰA CHỌN 4]**
* **4A ([Cú nhử 80 Triệu Đô rồi buông bảng 🩸] Hô giá 79 triệu rồi đột ngột nhường Viktor chốt búa ở mức 80 triệu USD không hủy ngang)** → `S03`
* **4B ([Yêu cầu Kiểm định Nhiệt & Laser ngay tại bệ 💎] Đề nghị Chủ tịch Laurent dùng bút thử nhiệt kiểm tra viên đá trước toàn sảnh)** → `S02` *(cần cờ DIAMOND_SWAPPED: đi 1A)* · khi bị khóa: Bạn chưa tráo viên kim cương khỏi túi Viktor

### S01_LASER_BYPASS · [GIẢI MÃ LƯỚI LASER 🔴] Phun Sương Nước Hoa Phản Quang & Hiệu Chỉnh Cảm Biến 4.900g · 30s

*🔴 HỒI II.A3: Từ `S01_CLUE_HUB`*

> Audrey xịt nhẹ một làn sương nước hoa chứa hạt nhũ bạc siêu mịn làm hiện rõ 12 tia laser hồng ngoại đan chéo quanh bệ kính, đồng thời khóa mã tần số để Viktor không thể kích hoạt cửa sập từ xa.

**S01_LASER_BYPASS_A** (8s) — Audrey (môi khép) bóp nhẹ lọ nước hoa bỏ túi tạo làn sương mỏng phủ qua bệ kính. Cắt Hard Cut cực cận: 12 tia laser đỏ hiện lên rõ mồn một trong làn sương bạc. Cắt Hard Cut góc 3: đôi mắt xanh ngọc của Audrey đọc vị hoàn toàn sơ đồ bảo mật của Viktor.

**DẪN CHUYỆN - AUDREY (VO):** "Chỉ một làn sương nước hoa nhũ bạc đã làm lộ diện cả mười hai tia laser hồng ngoại—hầm ngầm của Viktor không còn bí mật nào nữa!"

**S01_LASER_BYPASS_B** (10s) — Máy trôi chậm quanh bệ kính: làn sương bạc lơ lửng làm mười hai tia đỏ hiện dần thành một chiếc lồng trong không khí.

**S01_LASER_BYPASS_C** (12s) — Audrey (môi khép) nghiêng đầu đọc thứ tự các tia, môi mím lại.

**DẪN CHUYỆN - AUDREY (VO):** "Cha tôi đã vẽ đúng lưới này. Viktor mua hầm mà không buồn đổi ổ khóa của ông."

*[Bước vào Sàn Đấu Giá 80 Triệu Đô 💎] Dẫn dụ Viktor tự nâng giá mua lại viên đá giả → `S01_TAUNT`*

### S03 · Cú Gõ Búa 80 Triệu Đô La — Viktor Tự Ký Lệnh Chuyển Khoản Mua Viên Đá Giả! · 33s

*🩸 HỒI III: Từ `S01_PRESSURE`*

> Khi Viktor vừa hét giá 80.000.000 USD để dằn mặt Audrey, Audrey mỉm cười hạ biển xuống: 'Tôi nhường ngài!'. Chủ tịch Laurent gõ búa cái 'CỐP' và buộc Viktor ký lệnh phong tỏa 80 triệu USD vào quỹ bảo chứng sàn đấu giá Thụy Sĩ!

**S03_A** (12s) — Audrey (môi khép) mỉm cười duyên dáng hạ tấm biển đấu giá xuống bàn nhung. Cắt Hard Cut cận cảnh Chủ tịch Laurent gõ mạnh chiếc búa ngà chốt phiên đấu giá ở mức 80 triệu USD.

**DẪN CHUYỆN - AUDREY (VO):** "Chốt giá tám mươi triệu đô la! Và bởi vì tài khoản người bán ẩn danh của hắn vừa bị Interpol đóng băng năm phút trước, toàn bộ số tiền đó đã khóa chặt vào quỹ bồi hoàn!"

**S03_A2** (5s) — Viktor ký vào biên lai 'IRREVOCABLE BID $80,000,000' nộp vào quỹ ủy thác sàn Geneva.

**S03_B** (9s) — Chủ tịch Laurent giơ búa trên bục đấu giá, nhìn lướt khắp phòng lần cuối.

**DIRECTOR LAURENT (GIƠ BÚA):** "Tám mươi triệu, lần cuối. Giá này không thể hủy, thưa ông Krane. Ông hiểu chứ?"

**S03_C** (7s) — Viktor mỉm cười đúng lúc tiếng búa rơi, tay vẫn đặt hờ trên túi áo ngực.

*[Tiếp tục ▶] Cánh cửa bếp đang hé mở → `S03_THE_DOOR`*

### S02 · [NÚT HỘI TỤ 2 💎] Bút Thử Nhiệt Báo Đỏ Trên Viên Đá Của Viktor & Ánh Lửa Xanh Của Kim Cương Thật! · 36s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S01_PRESSURE`, `S03_THE_DOOR`*

> Chủ tịch Laurent đặt bút thử dẫn nhiệt Thụy Sĩ lên viên đá trên bệ và cả viên đá Viktor vội móc từ túi áo ngực ra: cả hai đều hú còi ĐỎ (Đá giả Spinel)! Đúng lúc đó, Audrey bước lên đặt viên 'MOREAU DAWN 24.5CT' thật dưới kính hiển vi: bút thử sáng rực màu xanh ngọc và mã khắc laser gia tộc Moreau hiện lên trên màn hình lớn!

**S02_A** (12s) — Chủ tịch Laurent chạm đầu bút thử nhiệt vào viên đá trên bệ: đèn báo ĐỎ RỰC kèm tiếng bíp báo đá giả! Cắt Hard Cut góc 2: Viktor hoảng hốt mở hộp nhung trong túi áo ngực ra thử — cũng là một viên đá giả báo đèn đỏ!

**DẪN CHUYỆN - AUDREY (VO):** "Cả hai viên đá của Viktor đều báo đèn đỏ là đá Spinel nhân tạo—trong khi viên Kim Cương Hồng Bình Minh thật mang mã laser của cha tôi đang tỏa sáng ngay tại đây!"

**S02_A2** (7s) — Audrey (môi khép) bước lên đặt viên Kim Cương Hồng thật lên khay kiểm định.

**S02_A3** (5s) — Bút thử sáng rực màu xanh Cyan và mã laser 'MOREAU DAWN 24.5CT' của gia đình Audrey hiện rõ trên màn hình.

**S02_B** (12s) — Chủ tịch Laurent tháo kính lúp đơn, giận dữ nhìn Viktor và Natasha. Cắt Hard Cut cận cảnh Chủ tịch Laurent tuyên bố Viktor đã mang hàng giả lên sàn đấu giá và tự mua lại với giá 80 triệu USD.

**DIRECTOR LAURENT (THỊNH NỘ):** "Viktor Krane! Ông dám đặt một viên đá nhân tạo giả mạo lên sàn đấu giá Geneva—và vừa tự bỏ ra tám mươi triệu đô để mua lại món đồ giả của chính mình!"

*[Tiếp tục ▶] Laurent mời Audrey vào phòng riêng → `S02_LAURENT_OFFER`*

### S03_THE_DOOR · [CÁNH CỬA BẾP 🚪] Kim Cương Đã Trong Tay: Rời Đi Ngay Hay Ở Lại Lật Mặt Viktor · 32s

*🚪 HỒI III.B: Từ `S03`*

> Búa đã gõ và cánh cửa bếp cách Audrey chỉ mười bước. Rời đi ngay là an toàn. Ở lại là đặt cược tất cả vào màn đối chất trước mặt cả phòng.

**S03_THE_DOOR_A** (10s) — Máy theo Audrey đi dọc hành lang dịch vụ về phía cánh cửa bếp đang hé, tiếng ồn phòng đấu giá nhỏ dần.

**S03_THE_DOOR_B** (12s) — Bàn tay Audrey siết chặt bên hông, các khớp ngón trắng bệch, run nhẹ. Audrey (môi khép) dừng lại cách cửa một bước.

**DẪN CHUYỆN - AUDREY (VO):** "Mười bước nữa là tôi biến mất. Chẳng ai trách tôi cả. Vậy sao tôi còn đứng đây?"

**S03_THE_DOOR_C** (10s) — Trên màn hình hành lang, Viktor nâng ly trước đám đông, giọng vang qua loa.

**VIKTOR (QUA LOA PHÒNG ĐẤU GIÁ):** "Nâng ly vì nhà Moreau, cuối cùng đã tuyệt tự. Và vì kẻ sẽ chôn đứa con gái cuối cùng."

**[LỰA CHỌN 5]**
* **5A ([Màn Kiểm Định Kim Cương Thật / Giả 💎] Bước lên bục giơ viên Kim Cương Hồng thật khi Viktor rút viên đá trong túi ra)** → `S02` *(cần cờ DIAMOND_SWAPPED: đi 1A)* · khi bị khóa: Bạn chưa tráo viên kim cương khỏi túi Viktor
* **5B ([Đập vỡ viên đá Spinel giả trên bệ 🔥] Dùng búa ngà gõ vỡ đôi viên đá thủy tinh trên bệ trước mặt Viktor)** → `END_REDEEM` *(cần cờ DIAMOND_SWAPPED: đi 1A)* · khi bị khóa: Bạn chưa tráo viên kim cương khỏi túi Viktor
* **5C ([Rời đi sớm trước khi kiểm định ⛓️] Bước ra cửa khi chưa vạch mặt đường dây buôn lậu của Viktor)** → `END_KARMA` *(khi CHƯA có cờ DIAMOND_SWAPPED (1A))*

### S02_LAURENT_OFFER · [LỜI ĐỀ NGHỊ KÍN 🤝] Laurent Xin Giữ Kín Vụ Bê Bối Để Cứu Sàn Đấu Giá Ba Trăm Năm · 32s

*🤝 HỒI IV.B: Từ `S02`*

> Trong phòng riêng, Chủ tịch Laurent thừa nhận sàn đấu giá đã nhận tiền của Viktor nhiều năm mà không hỏi. Ông xin Audrey nhận lại viên kim cương và giữ kín mọi chuyện để cứu ba trăm năm danh tiếng và hai trăm nhân viên. Audrey phải chọn: công khai toàn bộ hay nhận phần của mình rồi dừng lại.

**S02_LAURENT_OFFER_A** (9s) — Laurent đứng một mình trong phòng riêng, phía sau là hàng chân dung các đời chủ sàn đấu giá.

**S02_LAURENT_OFFER_B** (11s) — Laurent không dám nhìn thẳng Audrey, tay xoay chiếc nhẫn chủ tịch.

**DIRECTOR LAURENT (XẤU HỔ):** "Chúng tôi nhận tiền hắn nhiều năm mà không hỏi. Hãy nhận viên đá. Để sàn này được sống."

**S02_LAURENT_OFFER_C** (12s) — Audrey (môi khép) nhìn dọc hàng chân dung trên tường. Cận cảnh bàn tay cô đặt lên tập hồ sơ Interpol còn chưa gửi.

**DẪN CHUYỆN - AUDREY (VO):** "Hai trăm công việc đổi lấy tên của một gia đình. Giá như cha còn đây để nói cho tôi biết."

**[LỰA CHỌN 6]**
* **6A ([Trình chiếu Hồ sơ Vụ cướp 10 năm trước & Phong tỏa 80 triệu USD 💎] Phát bằng chứng Viktor cướp xưởng kim hoàn Moreau lên màn hình)** → `S04_BROADCAST` *(cần cờ FORGERY_DOCUMENTED: đi 2A)* · khi bị khóa: Bạn chưa thu bằng chứng chứng thư giả của Natasha
* **6B ([Chỉ cầm viên kim cương rời đi ⚡] Lấy lại viên kim cương mà chưa tịch thu khoản tiền 80 triệu USD của Viktor)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Tịch Thu Cả Kim Cương Lẫn 80 Triệu Đô Bồi Thường & Còng Tay Ông Trùm! · 32s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_LAURENT_OFFER`*

> Theo quy tắc bảo chứng của sàn đấu giá Geneva, khoản tiền 80 triệu USD mà Viktor vừa ký chuyển khoản bị tịch thu toàn bộ để bồi thường cho gia tộc Moreau vì hành vi buôn lậu cổ vật bị đánh cắp, trong khi cảnh sát Thụy Sĩ ập vào bắt giữ cả Viktor và Natasha!

**S04_BROADCAST_A** (12s) — Màn hình lớn hiển thị lệnh tịch thu 80.000.000 USD chuyển thẳng vào tài khoản bồi hoàn của Nhà kim hoàn Moreau. Cắt Hard Cut cận cảnh Viktor và Natasha bị cảnh sát quốc tế còng tay giải đi.

**DẪN CHUYỆN - AUDREY (VO):** "Tôi vừa lấy lại được viên kim cương của gia đình, MÀ Viktor còn vừa tài trợ tám mươi triệu đô la cho nhà kim hoàn mới của chúng tôi!"

**S04_BROADCAST_A2** (8s) — Audrey cài viên Kim Cương Hồng Bình Minh lên chiếc vòng cổ bạch kim trên cổ mình.

**S04_BROADCAST_B** (12s) — Natasha bị còng tay nhưng chỉ nhìn Audrey, môi run nhẹ.

**NATASHA (KHI CÒNG KHÓA LẠI):** "Hồ sơ về con gái tôi nằm trong két ở Lausanne. Làm ơn. Cô biết mã mà."

**[LỰA CHỌN 7]**
* **7A ([KẾT CỤC 1 — NỮ HOÀNG KIM HOÀN GENEVA 👑] Đăng quang Chủ tịch Hội đồng Kim hoàn Moreau với cả báu vật lẫn 80 triệu USD)** → `END_TRUE_SUPREME`
* **7B ([Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🦢 KẾT CỤC 5 (SOVEREIGN HEIST ESCAPE): Biến Mất Trên Du Thuyền Hồ Geneva Cùng Kim Cương Hồng)** → `END_TRUE_ESCAPE`

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Gõ Búa Vỡ Đôi Viên Đá Giả Ngay Trên Bệ Kiểm Định (-> Nối Tiếp S02) *(Redemption)*

Vì kim cương thật có độ cứng 10/10 trên thang Mohs còn đá Spinel giả rất giòn, Audrey cầm chiếc búa kiểm định gõ nhẹ một phát làm viên đá trên bệ của Viktor vỡ làm đôi trước sự sững sờ của cả khán phòng!

**END_REDEEM_Z** (10s) — Audrey nhấc chiếc búa kiểm định lên phía trên viên đá giữa cả khán phòng.

**AUDREY (NÓI VỚI CẢ PHÒNG):** "Kim cương thật chịu được búa này. Xem thử ông đã trả tiền cho thứ gì nhé?"

**END_REDEEM_A** (12s) — Audrey cầm chiếc búa kiểm định gõ dứt khoát lên viên đá đặt trên bệ của Viktor. Cắt Hard Cut cực cận: viên đá Spinel giả nứt toác làm đôi như thủy tinh.

**AUDREY (CƯỜI LẠNH):** "Kim cương thật không bao giờ vỡ dưới chiếc búa kiểm định nhỏ này đâu Viktor—chúc mừng ngài vừa mua mảnh thủy tinh vỡ giá tám mươi triệu đô!"

*Sau kết cục: [⚡ Nối tiếp Màn Trình Diện Kim Cương Hồng Thật] Chuyển sang S02 → `S02` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Chạm Trúng Bẫy Laser Khi Chưa Tráo Đá & Thức Tỉnh (-> Tua Về S01_INSPECT) *(Karma)*

Vì chưa kịp tráo viên kim cương thật trong túi Viktor và đổi bút thử nhiệt, Viktor ôm viên kim cương thật rút lui an toàn. Audrey bừng tỉnh quay ngược về lúc cụng ly sâm-panh 5 phút trước để ra tay tráo đá!

**END_KARMA_Z** (7s) — Viktor ung dung rời phòng đấu giá, hộp nhung trong tay, Audrey đứng lại sau hàng rào an ninh.

**END_KARMA_A** (11s) — Lưới laser đỏ vẫn sáng đều khi Viktor cười đắc thắng bước ra cửa. Cắt Hard Cut đôi mắt sắc bén của Audrey khi thời gian quay lại khoảnh khắc nâng ly sâm-panh.

**DẪN CHUYỆN - AUDREY (VO):** "Đừng bao giờ đấu giá với kẻ mà mình chưa móc túi! Quay lại năm phút trước—cụng ly và tráo viên kim cương ngay!"

*Sau kết cục: [⏪ Thức tỉnh 5 phút trước — Cụng ly tráo Kim Cương Hồng ngay] Quay về S01_INSPECT → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Lấy Lại Kim Cương Nhưng Chưa Tịch Thu 80 Triệu Đô Của Viktor (-> Tua Lại) *(Bittersweet)*

Audrey lấy lại được viên kim cương, nhưng Viktor kịp hủy lệnh chuyển khoản 80 triệu USD nếu chưa kích hoạt hồ sơ Interpol. Hãy tua lại để tịch thu luôn 80 triệu USD của hắn!

**END_BITTERSWEET_Z** (8s) — Viktor ngồi băng sau xe đang chạy, nói vào điện thoại, nụ cười chưa tắt.

**VIKTOR (QUA ĐIỆN THOẠI, BÌNH THẢN):** "Hủy lệnh chuyển đi. Cô ta có viên đá của cô ta. Tôi vẫn còn tám mươi triệu của tôi."

**END_BITTERSWEET_A** (12s) — Audrey (môi khép) nhìn bảng lệnh chuyển khoản 80 triệu USD của Viktor. Cắt Hard Cut ánh mắt tinh quái mời người chơi bấm nút Tua lại.

**DẪN CHUYỆN - AUDREY (VO):** "Sao lại để Viktor giữ lại tám mươi triệu đô dễ dàng thế? Hãy tua lại và kích hoạt lệnh tịch thu bồi hoàn ngay!"

*Sau kết cục: [⏪ Tua lại tịch thu luôn 80 Triệu USD của Viktor] Chuyển sang S04_BROADCAST → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Báu Vật Trở Về Chủ Cũ & Viktor Trắng Tay Trong Tù *(True)*

Chủ tịch Laurent trao lại giấy chứng nhận chủ quyền vĩnh viễn viên Kim Cương Hồng Bình Minh cùng séc bồi hoàn 80 triệu USD cho Audrey Moreau giữa tiếng vỗ tay vang dội tại Geneva.

**END_TRUE_SUPREME_Z** (10s) — Laurent đặt hộp nhung và tấm séc vào tay Audrey giữa tiếng vỗ tay.

**DIRECTOR LAURENT (TRANG TRỌNG):** "Viên Dawn Pink trở về nhà Moreau, cùng tám mươi triệu tiền bồi hoàn."

**END_TRUE_SUPREME_A** (12s) — Chủ tịch Laurent cúi đầu kính cẩn trao chứng nhận Di sản Kim hoàn cho Audrey. Cắt Hard Cut cực cận viên Kim Cương Hồng 24.5 carat lấp lánh rực rỡ trên cổ Audrey.

**DIRECTOR LAURENT (THÁN PHỤC):** "Màn thu hồi di sản bị đánh cắp ngoạn mục nhất mà Geneva từng chứng kiến, thưa tiểu thư Moreau!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Trải nghiệm lại phi vụ từ Hồi I → `S01`*

#### END_TRUE_ESCAPE · SPECIAL ENDING – Biến Mất Trên Du Thuyền Hồ Geneva Cùng Kim Cương Hồng *(Kết phụ)*

Sau khi để lại hồ sơ tội trạng của Viktor cho Interpol và thu hồi viên Kim Cương Hồng Bình Minh 24.5 carat, Audrey bước lên chiếc cano gỗ Riva cổ điển lướt đi giữa màn đêm Hồ Geneva trong bộ đầm nhung đen kiêu hãnh.

**END_TRUE_ESCAPE_Z** (7s) — Chiếc cano gỗ Riva đợi sẵn ở bến tối, Audrey bước xuống bậc đá trong bộ đầm nhung đen, không ngoái lại.

**END_TRUE_ESCAPE_A** (11s) — Giữa mặt hồ Geneva phản chiếu ánh đèn thành phố: Audrey đứng trên mũi cano gió thổi tung tà váy. Cắt Hard Cut cận cảnh viên Kim Cương Hồng Bình Minh tỏa sáng rực rỡ trên tay cô. Cắt Hard Cut góc 3: nụ cười bí ẩn và kiêu kỳ của nữ siêu trộm kim hoàn.

**DẪN CHUYỆN - AUDREY (VO):** "Viên Kim Cương Hồng Bình Minh đã trở về với huyết mạch Moreau—và màn đêm Geneva thuộc về tôi!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

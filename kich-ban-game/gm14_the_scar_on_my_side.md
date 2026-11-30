# KỊCH BẢN PHÂN NHÁNH — THE SCAR ON MY SIDE: VẾT SẸO BÊN HÔNG VÀ QUẢ THẬN BỊ ĐÁNH TRÁO TÊN

> Bản kịch bản game `GM14` (`kich-ban-game/14_the_scar_on_my_side`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE SCAR ON MY SIDE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Phản bội hôn nhân, ly hôn, lật hồ sơ y khoa · Mỹ · Philadelphia · Phản bội hôn nhân và đánh tráo ân nhân hiến thận

**Cơ chế:** kịch bản game GM14 · 15 cảnh, 6 kết cục, 15 lựa chọn · 2 cờ: `name_swap_found`, `surgeon_bribe_found` · 1 lượt chơi 159–529s (trung vị 363s)

**Cấu trúc:** Đeo dải tay 'GUEST ONLY' để yên chuyện, hay bóc niêm phong hồ sơ 409 và chỉ ra vết sẹo thật nằm bên nào?

> Tại Philadelphia, chồng của Tara Vale (32 tuổi) đòi ly hôn cô để cưới em gái cô là Camille, vì tin Camille đã hiến thận cứu mạng anh. Người thật sự mang vết sẹo hiến thận bên hông trái chính là Tara.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `name_swap_found` | Cần mở hồ sơ hiến thận để thấy vết sửa tên trước |
| `surgeon_bribe_found` | Cần tìm sao kê chuyển tiền cho bác sĩ Cross trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ly mừng bằng quả thận của tôi"]
    S01 --> C1{"LỰA CHỌN 1: Ly mừng bằng quả thận của tôi"}
    C1 -->|"1A · Xé dải niêm phong đỏ trên hồ sơ 409 (đặt cờ NAME_SWAP_FOUND)"| S01_INSPECT
    C1 -->|"1B · Cho họ thấy vết sẹo bên hông mình"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Cái tên bị sửa sau ca mổ"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Cái tên bị sửa sau ca mổ"}
    C2 -->|"2A · Nhận máy tính bảng Evelyn chìa ra: ai trả tiền bác sĩ Cross? (đặt cờ SURGEON_BRIBE_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Hỏi Evelyn: sáu giờ thì chuyện gì xảy ra?"| S01_CLOCK
    S01_TAUNT["S01_TAUNT · Vết sẹo bên eo trái"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Vết sẹo bên eo trái"}
    C3 -->|"3A · Xé dải niêm phong đỏ trên hồ sơ 409 (đặt cờ NAME_SWAP_FOUND)"| S01_INSPECT
    C3 -->|"3B · Giữ im lặng, chờ người phụ nữ sau tấm kính lên tiếng"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Khoản chuyển cho bác sĩ Cross"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Khoản chuyển cho bác sĩ Cross"}
    C4 -->|"4A · Mang hồ sơ 409 vào sảnh khi tiệc đang đông (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| S02_BRINK
    C4 -->|"4B · Rời phòng hồ sơ, vào sảnh xem họ định làm gì"| S03
    S01_CLOCK["S01_CLOCK · Bốn mươi tám phút"]
    S01_CLOCK --> C5{"LỰA CHỌN 5: Bốn mươi tám phút"}
    C5 -->|"5A · Nhận máy tính bảng của Evelyn: ai trả tiền bác sĩ Cross? (đặt cờ SURGEON_BRIBE_FOUND)"| S01_CLUE_HUB
    C5 -->|"5B · Rời phòng hồ sơ với hồ sơ 409, chưa ký thỏa thuận, và đi dự tiệc"| S03
    S01_PRESSURE["S01_PRESSURE · Giờ khóa kho lưu trữ"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Giờ khóa kho lưu trữ"}
    C6 -->|"6A · Rời phòng hồ sơ với hồ sơ 409, chưa ký thỏa thuận, và đi dự tiệc"| S03
    C6 -->|"6B · Giật hồ sơ mở ra trước sáu giờ (đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))"| S01_INSPECT
    S02_BRINK["S02_BRINK · Ai mới là người nằm trên bàn mổ"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Ai mới là người nằm trên bàn mổ"}
    C7 -->|"7A · Để Evelyn lên tiếng (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| S02
    C7 -->|"7B · Nhờ Evelyn kiểm tra bên sẹo của từng người hiến (cần cờ SURGEON_BRIBE_FOUND: đi 2A hoặc 5A)"| S04_BROADCAST
    C7 -->|"7C · Đưa Julian một lối thoát: gạch điều khoản im lặng rồi thôi"| END_BITTERSWEET
    S03["S03 · Tiệc vinh danh ân nhân"]
    S03 --> C8{"LỰA CHỌN 8: Tiệc vinh danh ân nhân"}
    C8 -->|"8A · Ngồi yên, xem họ định làm gì tiếp"| S03_UNVEIL
    C8 -->|"8B · Lẻn ra sau tấm rèm và xé niêm phong hồ sơ 409 (đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))"| S03_TEAR
    C8 -->|"8C · Mang hồ sơ 409 lên bục ngay bây giờ (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| S02_BRINK
    S02["S02 · Tờ tiếp nhận có dấu vân tay"]
    S02 --> C9{"LỰA CHỌN 9: Tờ tiếp nhận có dấu vân tay"}
    C9 -->|"9A · Nhờ Evelyn mời từng người hiến nói bên có sẹo (cần cờ SURGEON_BRIBE_FOUND: đi 2A hoặc 5A)"| S04_BROADCAST
    C9 -->|"9B · Bảo Camille tự gỡ huy hiệu và nói ra (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| END_REDEEM
    C9 -->|"9C · Cùng Julian rời sảnh trước khi Camille kịp mở miệng"| S05_HALLWAY
    S04_BROADCAST["S04_BROADCAST · Vết sẹo nằm bên nào?"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Vết sẹo nằm bên nào?"}
    C10 -->|"10A · Ra ngoài cùng Julian và nói chuyện với anh ấy"| S05_HALLWAY
    C10 -->|"10B · Cho Julian nhìn vết sẹo thêm một lần, rồi đòi anh gạch điều khoản im lặng"| END_BITTERSWEET
    S03_UNVEIL["S03_UNVEIL · Cắt băng trên tên của chính mình"]
    S03_UNVEIL --> C11{"LỰA CHỌN 11: Cắt băng trên tên của chính mình"}
    C11 -->|"11A · Đặt kéo xuống, để Camille dẫn ra sau rèm"| S03_TERMS
    C11 -->|"11B · Đặt kéo xuống, lẻn ra sau rèm và xé niêm phong hồ sơ 409 (đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))"| S03_TEAR
    C11 -->|"11C · Đặt kéo xuống, mang hồ sơ 409 lên micro (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| S02_BRINK
    S03_TEAR["S03_TEAR · Niêm phong bật ra sau tấm rèm"]
    S03_TEAR --> C12{"LỰA CHỌN 12: Niêm phong bật ra sau tấm rèm"}
    C12 -->|"12A · Mang hồ sơ 409 lên micro (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| S02_BRINK
    C12 -->|"12B · Cầm hồ sơ đã mở đi tìm Julian, bắt anh gạch điều khoản im lặng"| END_BITTERSWEET
    S05_HALLWAY["S05_HALLWAY · Cánh cửa phục vụ"]
    S05_HALLWAY --> C13{"LỰA CHỌN 13: Cánh cửa phục vụ"}
    C13 -->|"13A · Cùng anh ấy quay lại phòng tiệc"| S06_BOSS_SHOWDOWN
    C13 -->|"13B · Trả áo cho anh ấy, đòi anh gạch điều khoản im lặng trước"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Dải tay của khách mời"]
    S03_TERMS --> C14{"LỰA CHỌN 14: Dải tay của khách mời"}
    C14 -->|"14A · Đeo dải tay 'GUEST ONLY' cho yên chuyện (khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))"| END_KARMA
    C14 -->|"14B · Xé niêm phong hồ sơ 409 ngay sau rèm (đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))"| S03_TEAR
    C14 -->|"14C · Mang hồ sơ 409 lên micro (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| S02_BRINK
    C14 -->|"14D · Vẫn đeo dải tay, giấu hồ sơ vào áo khoác vắt tay (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| END_GUEST_BAND
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Bàn tay lạnh và chiếc vòng vàng"]
    S06_BOSS_SHOWDOWN --> C15{"LỰA CHỌN 15: Bàn tay lạnh và chiếc vòng vàng"}
    C15 -->|"15A · Gật đầu với Evelyn: để huy hiệu trở về đúng chủ"| END_TRUE_SUPREME
    C15 -->|"15B · Giơ tay: để Camille tự gỡ huy hiệu (cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)"| END_REDEEM
    C15 -->|"15C · Nắm tay Julian và cùng bước ra"| END_SECOND_CHANCE
    END_BITTERSWEET(["BITTERSWEET ENDING · Gạch điều khoản im lặng và đi xa"])
    END_REDEEM(["REDEMPTION ENDING · Chiếc huy hiệu đặt xuống bục"])
    END_KARMA(["SPECIAL ENDING · Anh chạm vào bên trái khi đã quá muộn"])
    END_GUEST_BAND(["SPECIAL ENDING · Hồ sơ giấu trong áo khoác"])
    END_TRUE_SUPREME(["TRUE ENDING · Huy hiệu về đúng ngực"])
    END_SECOND_CHANCE(["SPECIAL ENDING · Đếm từng mũi chỉ"])
```

### Tuyến nhân vật
* **Tara:** Người vợ thật sự đã hiến thận / Nữ chính
* **Julian:** Người chồng được cứu mạng nhưng nhận nhầm ân nhân
* **Camille:** Em gái của Tara, kẻ mua chuộc bác sĩ để cướp công hiến thận
* **Evelyn:** Y tá trưởng khoa ghép tạng, người âm thầm giữ tờ tiếp nhận gốc cho Tara

**Chủ đề:** Sự hy sinh thật sự không cần mượn tên ai: tên có thể bị sửa, nhưng vết sẹo trên cơ thể người hiến thì không

---

### S01 · Ly mừng bằng quả thận của tôi · 33s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Lúc tiệc vinh danh ân nhân đang đông dần, Julian cài huy hiệu người hiến lên váy Camille rồi đẩy thỏa thuận ly hôn kèm điều khoản im lặng cho Tara ký. Camille đặt tay lên bìa hồ sơ hiến thận số 409 và rỉ tai Tara: ký điều khoản im lặng thì tối nay không ai nhắc tới hồ sơ này, chị vẫn được vỗ tay.

**S01_A** (6s) — Cận chiếc huy hiệu quả thận mạ vàng kêu tách khi ngón tay Julian cài khóa lên ngực váy champagne của Camille. Julian chỉnh lại ngực váy bên cạnh chiếc huy hiệu vừa cài; Camille mỉm cười tự mãn, sau vách kính hai nhân viên áo xanh bệnh viện dừng lại nhìn. Tara khép môi, lòng bàn tay trái ép lên eo trái, cổ tay có vòng vàng mảnh.

**TARA (VO):** "Anh ấy sắp cưới em gái tôi. Bằng quả thận của tôi."

**S01_B** (8s) — Julian đẩy bản thỏa thuận ly hôn và cây bút qua mặt bàn thép, mắt dán vào điện thoại, không nhìn Tara; sau vách kính, y tá trưởng Evelyn ôm tập hồ sơ đứng nhìn. Tay Julian đặt trên eo trái Camille; ngón tay Camille nhấc tay anh ra và đặt cao lên lưng, nụ cười vẫn nguyên.

**JULIAN:** "Ký đi, Tara. Camille đã cho anh một quả thận. Anh sẽ cưới cô ấy."

**S01_C** (9s) — Tara khép môi, áo khoác lạc đà vắt trên tay trái, đầu ngón tay dừng trên điều khoản im lặng.

**TARA (VO):** "Tôi ký 'ẩn danh' để anh ấy khỏi nợ tôi. Mười bốn tháng tôi im lặng. Camille điền tên mình vào chỗ trống."

**S01_D** (10s) — Camille đặt các ngón tay lên bìa hồ sơ còn niêm phong ở mép bàn rồi cúi sát tai Tara, một ngón tay gõ lên ô điều khoản đỏ. Tara khép môi, lòng bàn tay trái ép lên eo trái, mắt không chớp; giọng thì thầm của Camille vẫn vang bên tai cô.

**CAMILLE:** "Ký điều khoản im lặng đi, chị. Tiệc tối nay không ai nhắc hồ sơ 409, chị vẫn được vỗ tay."

**[LỰA CHỌN 1]**
* **1A (Xé dải niêm phong đỏ trên hồ sơ 409)** → `S01_INSPECT` *(đặt cờ NAME_SWAP_FOUND)*
* **1B (Cho họ thấy vết sẹo bên hông mình)** → `S01_TAUNT`

### S01_INSPECT · Cái tên bị sửa sau ca mổ · 32s

*Bóc niêm phong hồ sơ hiến thận: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Tara bóc dải niêm phong hồ sơ 409 dù Camille đập tay chặn lại. Sơ đồ phẫu thuật ghi vết mổ ở eo trái, còn tên người hiến bị sửa bốn giờ sau ca mổ, người duyệt là bác sĩ Cross. Evelyn chìa máy tính bảng lưu trữ ra: giấy chỉ cho thấy chỗ sửa, máy mới cho thấy ai đã trả tiền; bà dặn cầm trước sáu giờ.

**S01_INSPECT_A** (7s) — Máy lướt dọc mép bàn thép tới ngón cái Tara đang ấn lên dải niêm phong đỏ của hồ sơ. Cận dải niêm phong đỏ bật ra dưới móng tay cái của Tara.

**S01_INSPECT_B** (10s) — Qua vai Tara, Camille bước tới sát bàn, nụ cười cứng lại khi thấy dải niêm phong bật ra. Camille đập hồ sơ đóng lại; Tara đã cầm sẵn một trang trong tay.

**CAMILLE:** "Chị bóc niêm phong rồi à? Hài lòng chưa? Julian vừa mới đỡ đau. Chị muốn hại anh ấy sao?"

**S01_INSPECT_C** (8s) — Cận trang sơ đồ cơ thể trong hồ sơ: đường đỏ ba inch vẽ ở eo trái. Cận dòng giờ ghi đè tên người hiến, bên dưới có chữ 'Authorized: Dr. Cross', một đầu ngón tay dừng dưới đó. Tara khép môi, chậm rãi ngước mắt nhìn Camille.

**TARA (VO):** "Hông trái, ba inch. Tên bị sửa bốn giờ sau ca mổ. Phê duyệt: bác sĩ Cross."

**S01_INSPECT_D** (7s) — Y tá trưởng Evelyn đứng cạnh tủ hồ sơ, hai tay chìa chiếc máy tính bảng lưu trữ màn hình tối về phía Tara, giọng bình thản.

**EVELYN:** "Cô Mercer. Giấy chỉ thấy chỗ sửa. Máy này thấy ai đã trả. Cầm trước sáu giờ."

**[LỰA CHỌN 2]**
* **2A (Nhận máy tính bảng Evelyn chìa ra: ai trả tiền bác sĩ Cross?)** → `S01_CLUE_HUB` *(đặt cờ SURGEON_BRIBE_FOUND)*
* **2B (Hỏi Evelyn: sáu giờ thì chuyện gì xảy ra?)** → `S01_CLOCK`

### S01_TAUNT · Vết sẹo bên eo trái · 34s

*Cho xem vết sẹo: Từ `S01`*

> Tara kéo nhẹ đai lụa để lộ đường sẹo mảnh đã lành ở eo trái; Julian liếc xuống một nhịp rồi quay sang Camille. Camille giật đai che sẹo lại và bảo đó chỉ là vết mổ u nang thời đại học.

**S01_TAUNT_A** (7s) — Ngón tay Tara tháo nút đai lụa xanh ở eo trái. Cận đường sẹo mảnh đã lành ở eo trái, tay trái đeo vòng vàng kéo mép lụa xanh sang bên. Mắt xám của Julian rơi xuống vết sẹo một nhịp rồi lảng sang Camille.

**S01_TAUNT_B** (8s) — Tara để đai lụa lỏng, mở ở eo trái, nhìn thẳng vào Julian, giọng không hề cao lên.

**TARA:** "Hỏi cô dâu của anh vì sao vết sẹo cứu mạng anh lại nằm trên hông tôi, Julian."

**S01_TAUNT_C** (11s) — Qua vai Tara, Camille bước lên một bước, khoanh tay bình thản. Camille giật đai lụa phủ kín lại vết sẹo; Tara nín thở.

**CAMILLE:** "Hồi đại học chị mổ u nang mà, Tara. Đừng dựng chuyện nữa, ký thỏa thuận ly hôn đi."

**S01_TAUNT_D** (8s) — Tara khép môi, nhìn sang bìa hồ sơ hiến thận còn niêm phong trên bàn.

**TARA (VO):** "Anh ấy nhìn vết sẹo của tôi đúng một giây. Rồi quay sang nhìn cô ta."

**[LỰA CHỌN 3]**
* **3A (Xé dải niêm phong đỏ trên hồ sơ 409)** → `S01_INSPECT` *(đặt cờ NAME_SWAP_FOUND)*
* **3B (Giữ im lặng, chờ người phụ nữ sau tấm kính lên tiếng)** → `S01_PRESSURE`

### S01_CLUE_HUB · Khoản chuyển cho bác sĩ Cross · 35s

*Tra nhật ký bác sĩ mổ: Từ `S01_INSPECT`, `S01_CLOCK`*

> Trên máy tính bảng lưu trữ, Tara thấy khoản chuyển 150.000 đô từ Camille cho bác sĩ Cross ngay đêm cô còn mê man. Camille lao vào giằng máy, Julian kẹp trúng vết mổ bên eo trái của Tara khiến cô nhăn mặt, còn Evelyn nói bà đã nộp báo cáo từ trưa mà không ai trả lời; sáu giờ kho khóa, tiệc đã đông, nên bà sẽ tự đọc danh sách người hiến.

**S01_CLUE_HUB_A** (9s) — Tara khép môi, ngón tay kéo danh sách chuyển khoản trên máy tính bảng lưu trữ. Cận dòng chuyển khoản cho bác sĩ Cross trên màn hình máy tính bảng; ngay dưới có một dòng mờ hơn 'PENDING - CASE 410', ngón tay Tara lướt qua mà không dừng.

**TARA (VO):** "150.000 đô từ Camille gửi bác sĩ Cross. Chuyển lúc tôi còn chưa tỉnh thuốc mê."

**S01_CLUE_HUB_B** (7s) — Camille tắt hẳn nụ cười, bàn tay bám chặt mép bàn thép. Camille lao qua bàn thép giằng máy tính bảng; Tara ghì nó vào ngực. Julian vừa bước vào qua cửa kính; tay anh kẹp eo trái Tara để lôi cô lùi lại, Tara nhăn mặt vì đau.

**S01_CLUE_HUB_C** (7s) — Camille, một tay vẫn vươn ra, rít khẽ với Tara qua mặt bàn thép.

**CAMILLE:** "Em trả tiền phòng riêng cho Julian! Đặt xuống trước khi chị tự làm mình mất mặt."

**S01_CLUE_HUB_D** (12s) — Qua vai Evelyn, bà đẩy máy tính bảng lại gần Tara và nói khẽ, cánh cửa kính phòng hồ sơ khép sau lưng Tara. Cận đồng hồ treo tường bệnh viện, kim giây đỏ nhích dần về phía giờ khóa.

**EVELYN:** "Tôi báo cáo từ trưa, không ai trả lời. Sáu giờ kho khóa. Tiệc đã đông rồi. Tôi sẽ tự đọc danh sách người hiến."

**[LỰA CHỌN 4]**
* **4A (Mang hồ sơ 409 vào sảnh khi tiệc đang đông)** → `S02_BRINK` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước
* **4B (Rời phòng hồ sơ, vào sảnh xem họ định làm gì)** → `S03`

### S01_CLOCK · Bốn mươi tám phút · 15s

*Hỏi Evelyn về giờ khóa: Từ `S01_INSPECT`*

> Tara hỏi Evelyn còn bao lâu trước khi hồ sơ bị khóa. Evelyn đẩy máy tính bảng lưu trữ qua mặt bàn thép: đồng hồ trên tường chỉ năm giờ mười hai, còn bốn mươi tám phút, tới sáu giờ bà vẫn mở được kho. Tara cầm máy tính bảng: tới sáu giờ cô vẫn còn kịp chứng minh quả thận là của mình.

**S01_CLOCK_A** (9s) — Evelyn đẩy máy tính bảng lưu trữ qua mặt bàn thép tới tay Tara, vừa nói vừa nhìn thẳng vào cô. Cận đồng hồ treo tường bệnh viện: kim chỉ năm giờ mười hai phút, kim giây đỏ nhích từng nấc.

**EVELYN:** "Còn bốn mươi tám phút. Tới sáu giờ kho này còn là của tôi."

**S01_CLOCK_B** (6s) — Tara khép môi, kéo máy tính bảng về phía mình, nhìn xuống màn hình tối.

**TARA (VO):** "Tới sáu giờ, tôi vẫn còn chứng minh được quả thận đó là của tôi."

**[LỰA CHỌN 5]**
* **5A (Nhận máy tính bảng của Evelyn: ai trả tiền bác sĩ Cross?)** → `S01_CLUE_HUB` *(đặt cờ SURGEON_BRIBE_FOUND)*
* **5B (Rời phòng hồ sơ với hồ sơ 409, chưa ký thỏa thuận, và đi dự tiệc)** → `S03`

### S01_PRESSURE · Giờ khóa kho lưu trữ · 30s

*Sức ép giờ niêm phong: Từ `S01_TAUNT`*

> Julian đưa Camille tới cửa kính rồi quay lại kéo khuỷu tay Tara, nhưng Evelyn đứng chặn cửa và báo kho lưu trữ khóa lúc sáu giờ; Bà kẹp máy tính bảng lưu trữ dưới tay còn lại. Bà đẩy hồ sơ 409 lại gần Tara rồi đặt tay lên bìa.

**S01_PRESSURE_A** (7s) — Julian dẫn Camille tới cửa kính, tay đặt sau lưng cô ta; Camille dừng ở khung cửa, một tay vịn cánh cửa, ngoái nhìn lại căn phòng. Julian quay lại nắm khuỷu tay Tara để đưa cô ra; Tara giằng ra được.

**S01_PRESSURE_B** (9s) — Evelyn bước vào giữa Julian và cửa kính, một tay giữ chặt cánh cửa, tay kia kẹp máy tính bảng lưu trữ màu xám đậm dưới nách, vừa nói vừa giữ vẻ bình thản. Cận bàn tay Evelyn giữ chặt cánh cửa kính, các đốt ngón tay trắng bệch.

**EVELYN:** "Cô Mercer, kho lưu trữ khóa lúc sáu giờ. Sau tối nay chỉ thẩm phán mới mở lại được."

**S01_PRESSURE_C** (8s) — Tara khép môi, mắt dán lên bìa hồ sơ niêm phong đỏ trên bàn thép.

**TARA (VO):** "Hai năm làm vợ, giờ tôi chỉ có tới sáu giờ để chứng minh mình mới là người hiến."

**S01_PRESSURE_D** (6s) — Evelyn đẩy hồ sơ 409 qua bàn tới tay Tara, đặt lòng bàn tay lên bìa một giây như lời hứa thầm.

**[LỰA CHỌN 6]**
* **6A (Rời phòng hồ sơ với hồ sơ 409, chưa ký thỏa thuận, và đi dự tiệc)** → `S03`
* **6B (Giật hồ sơ mở ra trước sáu giờ)** → `S01_INSPECT` *(đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))*

### S02_BRINK · Ai mới là người nằm trên bàn mổ · 33s

*Đọc hồ sơ trên bục: Từ `S01_CLUE_HUB`, `S03`, `S03_UNVEIL`, `S03_TERMS`, `S03_TEAR`*

> Tara bước lên bục đọc to hồ sơ 409: người hiến thật là cô, còn bác sĩ Cross đã ký phần sửa tên. Camille giật hồ sơ khỏi tay cô và vò một trang, rồi gọi Evelyn làm chứng; Evelyn từ từ đứng dậy khỏi bàn hội đồng bệnh viện.

**S02_BRINK_A** (7s) — Máy theo sau vai Tara khi cô sải bước qua cánh cửa sảnh vào ánh đèn chùm rồi đi qua các bàn tiệc tới chiếc bục dưới biểu ngữ 'TONIGHT WE HONOR OUR LIVING DONOR'; hồ sơ trong tay cô, giá tấm bảng đồng đứng bên bục, khách đồng loạt ngoái nhìn. Cận tấm bảng đồng khắc 'LIVING DONOR - CAMILLE VALE' bên bục, ánh đèn chùm lướt qua mặt chữ.

**S02_BRINK_B** (11s) — Tara giơ hồ sơ trước micro, ngón cái gạt nốt phần dải niêm phong đỏ còn dính, giọng điềm tĩnh và rõ. Cận trang sơ đồ cơ thể đặt trên bục dưới ánh đèn chùm, đường đỏ nằm ở eo trái.

**TARA:** "Đây là hồ sơ 409, người hiến sống của tối nay. Người hiến thật là tôi. Bác sĩ Cross đã ký sửa tên."

**S02_BRINK_C** (9s) — Camille sải bước lên bục giật hồ sơ khỏi tay Tara, vừa hét vừa vung tay về phía các bàn đầu tìm người bênh vực; váy champagne có khe hở nhỏ ở eo trái. Nắm tay Camille vò nhàu một góc trang giấy, các đốt ngón tay trắng bệch; môi cô mím chặt.

**CAMILLE:** "Đồ giả! Chị ta in nó vì bị Julian bỏ! Evelyn, nói cho họ biết bà đã xử lý hồ sơ của ai!"

**S02_BRINK_D** (6s) — Evelyn từ từ đứng dậy ở bàn hội đồng bệnh viện, tiếng cười của Camille tắt hẳn; phía sau mờ nhòe Julian ngồi ở bàn tròn, tay cầm ly.

**[LỰA CHỌN 7]**
* **7A (Để Evelyn lên tiếng)** → `S02` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước
* **7B (Nhờ Evelyn kiểm tra bên sẹo của từng người hiến)** → `S04_BROADCAST` *(cần cờ SURGEON_BRIBE_FOUND: đi 2A hoặc 5A)* · khi bị khóa: Cần tìm sao kê chuyển tiền cho bác sĩ Cross trước
* **7C (Đưa Julian một lối thoát: gạch điều khoản im lặng rồi thôi)** → `END_BITTERSWEET`

### S03 · Tiệc vinh danh ân nhân · 30s

*Tới sảnh tiệc Rittenhouse: Từ `S01_CLOCK`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Tại sảnh tiệc Rittenhouse, Tara bị xếp ngồi ở bàn góc khuất cạnh cửa phục vụ. Trên bục phát biểu, Camille đeo huy hiệu người hiến, nâng ly nhận tràng pháo tay như người cứu mạng Julian.

**S03_A** (6s) — Toàn cảnh sảnh tiệc đông khách, biểu ngữ 'TONIGHT WE HONOR OUR LIVING DONOR' treo trên bục, một tấm bảng đồng phủ vải trắng đặt trên giá bên cạnh. Một nữ tiếp tân áo đen dẫn Tara, áo khoác lạc đà vắt trên tay trái và tập hồ sơ kẹp dưới tay phải, về phía cửa phục vụ có tấm rèm nhung treo bên cạnh, trong khi Julian đi thẳng tới bàn chủ tiệc.

**S03_B** (9s) — Cận ly nước ở bàn góc khuất trên khăn trải trắng, mặt nước khẽ rung. Tara khép môi, ngồi xuống chiếc ghế lẻ, lưng giữ thẳng, tập hồ sơ đặt trên đầu gối.

**TARA (VO):** "Họ xếp chỗ tôi cạnh cửa phục vụ. Chỗ của cô ta dưới đèn chùm, ngay cạnh chồng tôi."

**S03_C** (7s) — Camille đứng ở bục phát biểu, huy hiệu vàng lấp lánh trên ngực, nâng ly hướng về góc bàn của Tara trong tiếng vỗ tay.

**CAMILLE:** "Nâng ly vì Julian và cơ hội thứ hai. Cảm ơn chị Tara đã để chúng em được lành."

**S03_D** (8s) — Bàn tay Tara khẽ ấn lên đai lụa xanh ở eo trái.

**[LỰA CHỌN 8]**
* **8A (Ngồi yên, xem họ định làm gì tiếp)** → `S03_UNVEIL`
* **8B (Lẻn ra sau tấm rèm và xé niêm phong hồ sơ 409)** → `S03_TEAR` *(đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))*
* **8C (Mang hồ sơ 409 lên bục ngay bây giờ)** → `S02_BRINK` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước

### S02 · Tờ tiếp nhận có dấu vân tay · 37s

*Evelyn lên tiếng: Từ `S02_BRINK`*

> Evelyn đặt tờ tiếp nhận trước mổ có dấu vân tay thật của Tara lên bục và gọi đúng tên 'Tara Vale': bà đã giấu bản gốc khỏi máy hủy giấy suốt mười bốn tháng để chờ có người làm chứng. Camille vươn tay giật tờ giấy, Julian kẹp cổ tay cô ta.

**S02_A** (6s) — Evelyn bước lên bục, đặt tờ tiếp nhận gốc dưới ánh đèn.

**EVELYN:** "Người hiến: Tara Vale, phòng 312. Dấu vân tay của cô ấy, in trước mổ."

**S02_B** (8s) — Evelyn đặt lòng bàn tay cạnh tờ tiếp nhận trên bục, giọng đều và chắc. Cận tiêu đề tờ tiếp nhận và dấu vân tay mực đen, ngón tay Evelyn đặt cạnh đó.

**EVELYN:** "Bác sĩ Cross ra lệnh hủy tờ này. Nó nằm trong két của tôi mười bốn tháng."

**S02_C** (6s) — Julian đông cứng, ly rượu nghiêng đi trong bàn tay, mắt rơi xuống cổ tay Tara ngoài khung hình. Bàn tay Camille trượt dọc bục gỗ về phía tờ tiếp nhận.

**S02_D** (8s) — Tara khép môi nhìn Evelyn, bà khẽ gật đầu một cái.

**TARA (VO):** "Suốt bấy lâu bà ấy giữ tờ giấy của tôi an toàn. Bà ấy chỉ chờ có người đứng cạnh tôi."

**S02_E** (9s) — Camille bên phải khung hình giật tờ tiếp nhận khỏi bục bằng cả hai tay; Julian bên trái khung hình kẹp chặt cổ tay cô và nói. Julian trải phẳng tờ tiếp nhận lên bục, lòng bàn tay đè lên, mắt nhìn Camille.

**JULIAN:** "Buông tờ giấy ra, Camille. Tối nay ở đây không ai được xé gì cả."

**[LỰA CHỌN 9]**
* **9A (Nhờ Evelyn mời từng người hiến nói bên có sẹo)** → `S04_BROADCAST` *(cần cờ SURGEON_BRIBE_FOUND: đi 2A hoặc 5A)* · khi bị khóa: Cần tìm sao kê chuyển tiền cho bác sĩ Cross trước
* **9B (Bảo Camille tự gỡ huy hiệu và nói ra)** → `END_REDEEM` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước
* **9C (Cùng Julian rời sảnh trước khi Camille kịp mở miệng)** → `S05_HALLWAY`

### S04_BROADCAST · Vết sẹo nằm bên nào? · 44s

*Lễ vinh danh người hiến: Từ `S02_BRINK`, `S02`*

> Ở góc bảng vinh danh, Evelyn nói mọi người hiến sống đều được xác minh ở bục này: nói vết sẹo bên nào rồi cho xem. Camille nói bên trái nhưng không chịu vén váy; Tara tự kéo đai lụa để lộ vết sẹo bên trái giữa ánh đèn máy ảnh. Camille viện cớ đã laser xóa; Evelyn vạch ra rằng Camille lúc nói tiền phòng riêng, lúc nói tiền laser, còn 150.000 đô trả bác sĩ Cross chỉ mua một thứ: tên Tara.

**S04_BROADCAST_A** (11s) — Evelyn đứng ở micro cạnh giá bảng đồng, đọc từ tấm thẻ danh sách người hiến, giọng bình thản; sau lưng bà mờ nhòe một bảng gỗ tối có các dải nhãn trắng; đèn máy ảnh sáng ở mép khung. Tara bên trái khung hình và Camille bên phải khung hình đứng cạnh nhau trước máy ảnh, khoảng mười hai khách quay sang xem.

**EVELYN:** "Mọi người hiến sống trên Bảng Vinh Danh đều được xác minh ở đây. Nói vết sẹo bên nào, rồi cho xem. Camille trước."

**S04_BROADCAST_B** (9s) — Camille ấn bàn tay lên khe hở nhỏ ở eo trái của váy, mỉm cười quá rộng, nhất quyết không vén váy lên. Mắt Julian rơi xuống bàn tay Camille đang che eo trái rồi ngước về phía Tara, vết nhăn giữa hai chân mày sâu thêm.

**CAMILLE:** "Bên trái, tất nhiên rồi. Em không vén váy cho máy ảnh chụp đâu."

**S04_BROADCAST_C** (8s) — Tara tự kéo đai lụa xanh của mình sang một bên ở eo trái, chậm rãi, mắt nhìn thẳng khách; Camille không dám vén váy. Cận đường sẹo ba inch ở eo trái dưới ánh đèn máy ảnh trắng xóa, bàn tay trái đeo vòng vàng giữ mép đai lụa. Khoảng mười hai khách ở các bàn tròn há miệng, giơ điện thoại về phía góc bảng vinh danh khi đèn nổ.

**TARA:** "Bên trái. Ba inch. Đã lành mười bốn tháng. Của tôi."

**S04_BROADCAST_D** (7s) — Camille cười gắt, bàn tay trượt khỏi eo trái, giọng vút lên. Tara khép môi, đứng yên, đai lụa còn lệch khỏi eo trái.

**CAMILLE:** "Em đã đi laser xóa nó rồi! Hỏi bác sĩ Cross đi!"

**S04_BROADCAST_E** (9s) — Evelyn nhìn thẳng Camille, tay cầm tấm thẻ danh sách người hiến. Julian đặt ly xuống bàn không uống, mắt không rời Camille.

**EVELYN:** "Lúc thì phòng riêng, lúc thì laser. Khoản tiền đó chỉ mua một thứ, cô Camille: tên chị cô."

**[LỰA CHỌN 10]**
* **10A (Ra ngoài cùng Julian và nói chuyện với anh ấy)** → `S05_HALLWAY`
* **10B (Cho Julian nhìn vết sẹo thêm một lần, rồi đòi anh gạch điều khoản im lặng)** → `END_BITTERSWEET`

### S03_UNVEIL · Cắt băng trên tên của chính mình · 29s

*Xem lễ cắt băng: Từ `S03`*

> Camille ép chiếc kéo nghi lễ vào tay Tara và bảo Tara giúp mở tấm bảng đồng; Julian gật đầu đồng ý. Tara cắt ruy băng, tấm bảng 'LIVING DONOR - CAMILLE VALE' hiện ra và hai trăm khách vỗ tay.

**S03_UNVEIL_A** (7s) — Toàn cảnh tấm bảng đồng phủ vải buộc ruy băng vàng bên bục, khách tụ lại quanh. Camille nhận cây kéo nghi lễ từ nữ tiếp tân rồi băng qua sảnh tới bàn của Tara. Camille ép cây kéo vào lòng bàn tay Tara và bẻ các ngón tay cô khép lại quanh nó.

**S03_UNVEIL_B** (9s) — Camille mỉm cười bóng bẩy, mắt liếc về phía Julian. Qua vai Tara, mắt Julian ở bục rơi xuống eo Tara trước, rồi anh gật muộn nửa nhịp: cứ làm đi.

**CAMILLE:** "Giúp em mở tấm bảng đi, chị. Chị giỏi giữ đồ cho em lắm."

**S03_UNVEIL_C** (8s) — Cận lưỡi kéo khép lại trên ruy băng vàng. Cận tấm bảng đồng vừa được mở ra, khắc tên Camille.

**TARA (VO):** "Chính tay tôi cắt băng. Quả thận của tôi, mang tên cô ta. Hai trăm người vỗ tay."

**S03_UNVEIL_D** (5s) — Nắm tay Tara trắng bệch quanh cây kéo; phía sau mờ nhòe, một người đàn ông mặc tuxedo hôn lên thái dương người phụ nữ váy champagne và khách vỗ tay.

**[LỰA CHỌN 11]**
* **11A (Đặt kéo xuống, để Camille dẫn ra sau rèm)** → `S03_TERMS`
* **11B (Đặt kéo xuống, lẻn ra sau rèm và xé niêm phong hồ sơ 409)** → `S03_TEAR` *(đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))*
* **11C (Đặt kéo xuống, mang hồ sơ 409 lên micro)** → `S02_BRINK` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước

### S03_TEAR · Niêm phong bật ra sau tấm rèm · 31s

*Xé niêm phong hồ sơ 409 ngay sau rèm: Từ `S03`, `S03_UNVEIL`, `S03_TERMS`*

> Tara bật dải niêm phong đỏ của hồ sơ 409 ngay sau rèm nhung, mặc Camille vừa theo vào. Sơ đồ ghi vết mổ ở eo trái, còn tên người hiến bị sửa sau ca mổ, người duyệt là bác sĩ Cross. Camille rít khẽ rằng đó chỉ là u nang; Tara kẹp hồ sơ dưới tay và đẩy rèm bước ra bục.

**S03_TEAR_A** (7s) — Ngón cái Tara bật dải niêm phong đỏ của hồ sơ 409 ngay sau rèm nhung; Camille vừa theo vào sau rèm, khựng lại. Bìa hồ sơ bật mở trong tay Tara, dải niêm phong đỏ tuột lủng lẳng; cô cúi nhìn trang đầu.

**S03_TEAR_B** (8s) — Cận trang sơ đồ cơ thể trong hồ sơ: đường đỏ ba inch vẽ ở eo trái. Cận dòng giờ ghi đè tên người hiến, bên dưới có chữ 'Authorized: Dr. Cross'.

**TARA (VO):** "Hồ sơ 409 đã mở. Hông trái, ba inch. Tên bị sửa sau ca mổ. Phê duyệt: bác sĩ Cross."

**S03_TEAR_C** (10s) — Camille rít khẽ, giọng gấp, một tay chìa ra định gập hồ sơ lại, nụ cười mỏng đi. Tara khép môi, kéo hồ sơ đang mở sát vào ngực, mắt không rời Camille.

**CAMILLE:** "Đóng lại đi, chị Tara. Một tờ giấy thì ai tin, khi cả sảnh đang vỗ tay."

**S03_TEAR_D** (6s) — Tara kẹp hồ sơ đã mở dưới tay, gạt rèm nhung bước về phía bục sáng đèn.

**[LỰA CHỌN 12]**
* **12A (Mang hồ sơ 409 lên micro)** → `S02_BRINK` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước
* **12B (Cầm hồ sơ đã mở đi tìm Julian, bắt anh gạch điều khoản im lặng)** → `END_BITTERSWEET`

### S05_HALLWAY · Cánh cửa phục vụ · 32s

*Hỏi Julian sau lễ vinh danh: Từ `S02`, `S04_BROADCAST`*

> Julian đưa Tara ra khỏi ống kính điện thoại, khoác tuxedo lên vai cô. Tara nói cô hiến thận ẩn danh vì anh từng thề không nợ ai; hồi ức cho thấy cô đứng ngoài phòng anh, còn Camille nắm tay anh. Julian thừa nhận anh chưa từng hỏi dưới đai lụa có gì, rồi đặt tay lên vết sẹo Tara tự mở ra.

**S05_HALLWAY_A** (6s) — Julian lấy vai đẩy cửa phục vụ đưa Tara ra, khách quay nhìn phía sau. Julian bên trái khung hình choàng áo tuxedo lên vai Tara bên phải khung hình; tay anh đặt lên bả vai trái cô.

**S05_HALLWAY_B** (9s) — Tara dùng hai ngón tay nhấc đai lụa ở eo trái, nhìn thẳng Julian. Julian cúi nhìn xuống, quai hàm siết chặt.

**TARA:** "Anh từng thề không nợ ai. Nên tôi hiến thận mà không để lại tên."

**S05_HALLWAY_C** (8s) — Hồi ức nhòe sắc: Tara mặc áo bệnh nhân đứng ngoài cửa kính phòng hồi sức của Julian, bàn tay có vòng vàng mảnh áp lên kính, chiếc vòng chạm vào mặt kính nghe một tiếng tách khẽ. Hồi ức: tay Camille phủ lên tay Julian trên tấm chăn trắng, môi Julian mấp máy 'cảm ơn' với cô ta. Hồi ức: Tara quay đi khỏi cửa kính, bàn tay còn lại ép vào eo trái.

**TARA (VO):** "Đêm đầu tôi chạm trán anh rồi bỏ đi. Ngày thứ tư, Camille nắm tay anh. Anh cảm ơn cô ta."

**S05_HALLWAY_D** (9s) — Đai lụa đã mở, Tara xoay nghiêng để eo trái hướng về máy; đầu ngón tay Julian đặt nhẹ lên vết sẹo ở eo trái cô. Mắt Julian đỏ hoe, anh không rời mắt khỏi cô.

**JULIAN:** "Mười bốn tháng ngủ hai phòng. Anh chưa từng hỏi bên dưới đai lụa đó có gì, Tara."

**[LỰA CHỌN 13]**
* **13A (Cùng anh ấy quay lại phòng tiệc)** → `S06_BOSS_SHOWDOWN`
* **13B (Trả áo cho anh ấy, đòi anh gạch điều khoản im lặng trước)** → `END_BITTERSWEET`

### S03_TERMS · Dải tay của khách mời · 31s

*Sau lễ cắt băng: Từ `S03_UNVEIL`*

> Sau rèm nhung, Camille chặn Tara và kẹp cổ tay cô, chìa dải tay giấy 'GUEST ONLY': đeo vào thì xe đưa cô về và không ai hỏi tới bên hông cô nữa. Julian đứng quay lưng ngoài khe rèm, không hề nhìn vào.

**S03_TERMS_A** (10s) — Camille dồn Tara vào sau rèm nhung, một tay cầm dải tay đỏ, chắn lối quay lại các bàn tiệc; Tara vắt áo khoác lạc đà trên tay trái, kẹp tập hồ sơ dưới tay phải. Camille kẹp chặt cổ tay Tara, ngón tay hằn lên vòng vàng mảnh.

**CAMILLE:** "Đeo dải tay này vào đi, chị. Rồi xe đưa chị về, và không ai hỏi tới bên hông chị nữa."

**S03_TERMS_B** (8s) — Tara khép môi, nhìn thẳng vào ánh mắt sốt ruột của Camille, không để lộ gì.

**TARA (VO):** "Khách mời thì không có hồ sơ người hiến. Đeo thứ đó vào là tôi tự xóa mình."

**S03_TERMS_C** (7s) — Qua khe rèm nhung, Julian ở bục quay lưng cười nói với khách, không một lần ngoái về phía rèm.

**S03_TERMS_D** (6s) — Dải tay 'GUEST ONLY' nằm giữa hai chị em, tay Tara dừng cách miếng keo của dải tay đúng một đốt ngón.

**[LỰA CHỌN 14]**
* **14A (Đeo dải tay 'GUEST ONLY' cho yên chuyện)** → `END_KARMA` *(khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))*
* **14B (Xé niêm phong hồ sơ 409 ngay sau rèm)** → `S03_TEAR` *(đặt cờ NAME_SWAP_FOUND · khi CHƯA có cờ NAME_SWAP_FOUND (1A / 3A / 6B / 8B / 11B / 14B))*
* **14C (Mang hồ sơ 409 lên micro)** → `S02_BRINK` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước
* **14D (Vẫn đeo dải tay, giấu hồ sơ vào áo khoác vắt tay)** → `END_GUEST_BAND` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước

### S06_BOSS_SHOWDOWN · Bàn tay lạnh và chiếc vòng vàng · 74s

*Quay lại phòng tiệc: Từ `S05_HALLWAY`*

> Julian nhắm mắt nhớ lại bàn tay lạnh và tiếng vòng gõ lên thành giường, rồi bảo cả hai đặt tay lên trán anh: tay Camille không làm vết nhăn giữa hai chân mày giãn ra, chiếc vòng của Tara gõ lên thái dương thì có. Anh mở mắt, nói với Camille rằng cô chưa bao giờ cho anh chạm hông trái, và nắm cổ tay Tara. Camille chối rằng anh bị thuốc mê làm lẫn; Tara giơ cổ tay có vòng và nói vàng thì mua được, sẹo thì không. Camille quát lên về tràng pháo tay. Julian đặt lòng bàn tay lên da trần ở khe hở bên hông trái váy Camille và nói ở đó không có gì cả, rồi lùi lại đứng cạnh Tara; Evelyn ở đầu bàn hội đồng giơ máy tính bảng hiện chữ ARCHIVE LOCKED và nói kho lưu trữ đã khóa lúc sáu giờ, từ giờ không ai sửa được hồ sơ 409 nữa.

**S06_BOSS_SHOWDOWN_A** (7s) — Julian và Tara quay lại sảnh qua cửa phục vụ, khách tách ra nhường đường; Tara đã trả áo, Julian mặc lại tuxedo, Tara chỉ còn váy xanh. Julian khựng bước, chậm rãi nhắm mắt, vết nhăn giữa hai chân mày sâu thêm. Hồi ức nhòe sắc: Julian nằm trên gối trắng, mắt nhắm, một bàn tay lạnh đeo vòng vàng mảnh đặt lên trán anh, chiếc vòng chạm vào thành giường kim loại cạnh đầu anh, kêu tách khẽ.

**S06_BOSS_SHOWDOWN_H** (7s) — Julian nhắm mắt, ngẩng mặt về phía hai người, nói thật khẽ. Camille bên trái khung hình và Tara bên phải khung hình cùng đưa tay về phía Julian ngoài khung hình; Camille chậm hơn nửa nhịp.

**JULIAN:** "Cả hai người. Đặt tay lên trán anh."

**S06_BOSS_SHOWDOWN_I** (6s) — Bàn tay Camille, móng sơn hồng bóng, đặt phẳng lên trán Julian từ mép trái khung hình; vết nhăn giữa hai chân mày anh vẫn sâu, anh không nhận ra gì. Cổ tay trái Tara đeo vòng vàng mảnh vào từ mép phải khung hình, chiếc vòng gõ khẽ lên thái dương Julian; vết nhăn giữa hai chân mày anh giãn ra.

**S06_BOSS_SHOWDOWN_B** (10s) — Julian mở mắt, quay về phía Camille, giọng nhỏ và đều. Bàn tay Julian khép quanh cổ tay trái của Tara, chiếc vòng vàng mảnh trượt trong kẽ ngón tay anh.

**JULIAN:** "Bàn tay lạnh. Tiếng vòng gõ lên thành giường. Camille, em chưa bao giờ cho anh chạm hông trái."

**S06_BOSS_SHOWDOWN_C** (8s) — Camille lùi sát bục gỗ, hất cằm, mắt đảo về phía cửa. Cảnh từ đầu tới hông: bàn tay Camille bấu chặt lên eo trái của váy.

**CAMILLE:** "Anh bị thuốc mê làm lẫn thôi, Julian! Ai cũng đeo vàng được! Anh có nhớ gì đâu!"

**S06_BOSS_SHOWDOWN_D** (7s) — Tara giơ cổ tay trái có vòng vàng mảnh lên ngang ngực, ngay cạnh mặt, giọng bình thản, mắt nhìn Camille. Mắt xám của Julian chuyển từ Camille sang cổ tay có vòng của Tara, vết nhăn giữa hai chân mày giãn ra.

**TARA:** "Vàng thì ai cũng mua được, Camille. Vết sẹo thì không."

**S06_BOSS_SHOWDOWN_E** (8s) — Camille quát lên, bàn tay nắm chặt huy hiệu vàng trên ngực váy, lớp trang điểm nhòe đi.

**CAMILLE:** "Chị lúc nào cũng là chị ngoan. Có ai vỗ tay cho em đâu? Huy hiệu đó em giành được!"

**S06_BOSS_SHOWDOWN_F** (7s) — Julian đặt lòng bàn tay phẳng lên da trần ở khe hở bên hông trái váy Camille; lần này Camille cứng đờ, không nhấc tay anh ra; anh nói khẽ, mắt nhìn cô. Camille đứng đờ, nụ cười biến mất, mắt không rời anh; huy hiệu vàng vẫn cài trên váy.

**JULIAN:** "Ở đó không có gì cả, Camille."

**S06_BOSS_SHOWDOWN_J** (5s) — Julian rụt tay lại, lùi một bước sang đứng cạnh Tara, hạ mắt, không nhìn Camille nữa.

**S06_BOSS_SHOWDOWN_G** (9s) — Evelyn đứng ở đầu bàn hội đồng bệnh viện giữa sáu thành viên đang ngồi, một tay cầm máy tính bảng lưu trữ, giơ một ngón tay còn lại: chờ, rồi nói đều giọng. Cận màn hình máy tính bảng lưu trữ trong tay Evelyn hiện chữ khóa, kèm giờ sáu giờ chiều.

**EVELYN:** "Kho đã khóa lúc sáu giờ. Giờ không ai sửa được hồ sơ 409 nữa. Không phải Cross. Không phải cô."

**[LỰA CHỌN 15]**
* **15A (Gật đầu với Evelyn: để huy hiệu trở về đúng chủ)** → `END_TRUE_SUPREME`
* **15B (Giơ tay: để Camille tự gỡ huy hiệu)** → `END_REDEEM` *(cần cờ NAME_SWAP_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B hoặc 14B)* · khi bị khóa: Cần mở hồ sơ hiến thận để thấy vết sửa tên trước
* **15C (Nắm tay Julian và cùng bước ra)** → `END_SECOND_CHANCE`

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Gạch điều khoản im lặng và đi xa *(Bittersweet)*

Julian nhìn dòng 'Authorized: Dr. Cross' trên trang hồ sơ, gạch bỏ điều khoản cấm nhắc ca mổ và giao căn nhà cho Tara. Cô đi ra, nghe sau cánh cửa Julian bảo Camille 'Cho anh xem hông trái của em' rồi im bặt, và vẫn bước tiếp, không quay lại.

**END_BITTERSWEET_A** (7s) — Julian lấy bản thỏa thuận từ túi áo trong ra; mắt anh dừng ở dòng 'Authorized: Dr. Cross' trên trang hồ sơ đang mở, rồi bút máy gạch điều khoản cấm nhắc ca mổ, chữ VOID viết ngang ô.

**END_BITTERSWEET_B** (8s) — Julian bên trái khung hình đưa Tara bên phải khung hình bản thỏa thuận đã gạch bỏ; cô đã vắt áo khoác lạc đà trên tay trái.

**JULIAN:** "Anh chưa chứng minh được gì. Nhà là của em, và anh không đòi em im lặng nữa."

**END_BITTERSWEET_C** (11s) — Tara khép môi bước đi trong hành lang phục vụ tối, áo khoác lạc đà vắt trên tay trái. Tara ép lòng bàn tay trái giữ chiếc áo khoác lạc đà gấp phẳng vào eo trái, che vết sẹo. Cánh cửa phục vụ khép lại trên vệt sáng đèn chùm và bóng mờ Julian đang đối diện Camille.

**TARA (VO):** "Tôi nghe Julian bảo Camille: 'Cho anh xem hông trái.' Rồi im bặt. Tôi vẫn bước tiếp."

*Sau kết cục: [⏪ Quay lại] Về phòng hồ sơ, đọc lại chỗ tên bị sửa → `S01_INSPECT` · [⏪ Quay lại] Tìm ai đã trả tiền bác sĩ Cross → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Chiếc huy hiệu đặt xuống bục *(Redemption)*

Tara bảo Camille tự đặt huy hiệu xuống, không ai giật khỏi tay cô ta. Camille tự gỡ huy hiệu đặt lên bục, quay lưng và thú nhận đã trả tiền bác sĩ Cross để lấy tên Tara, cô không có vết sẹo nào. Evelyn kéo ghế hàng đầu cho Tara và hứa sổ đăng ký bệnh viện mang tên thật của cô.

**END_REDEEM_A** (8s) — Tara giơ một lòng bàn tay mở về phía Camille, bình tĩnh và dứt khoát, giọng khẽ. Ngón tay Camille run rẩy trên khóa huy hiệu vàng ở ngực váy, môi mím chặt.

**TARA:** "Tự đặt xuống đi, Camille. Sẽ không ai giật nó khỏi tay em."

**END_REDEEM_B** (10s) — Camille không còn cười, gỡ huy hiệu vàng khỏi váy bằng những ngón tay run và đặt lên bục gỗ, nửa người quay đi. Bàn tay Camille áp lên eo trái của váy rồi trượt ra, vai chùng xuống.

**CAMILLE:** "Cầm lấy đi, Evelyn. Em trả tiền bác sĩ Cross để lấy tên chị Tara. Em không có sẹo. Chưa bao giờ."

**END_REDEEM_C** (8s) — Evelyn tự tay kéo chiếc ghế danh dự ở bàn đầu cho Tara.

**EVELYN:** "Sáng mai sổ đăng ký sẽ ghi đúng tên cô: Tara Vale. Mời cô ngồi hàng ghế đầu."

**END_REDEEM_D** (10s) — Tara khép môi, nhận lại hồ sơ hiến thận nhàu một góc từ tay Evelyn, đặt lên bàn đầu và ngồi vào chiếc ghế được mời. Julian đứng ở bục, hạ mắt xuống; Tara ngồi ở bàn đầu liếc anh một lần rồi quay đi. Tara đặt lòng bàn tay lên lớp lụa trên vết sẹo ở eo trái.

**TARA (VO):** "Chưa phải công lý trọn vẹn. Nhưng em gái đã thú nhận, bệnh viện trả lại tên cho vết sẹo này."

*Sau kết cục: [⏪ Quay lại] Tới tiệc vinh danh, chọn lại → `S03` · Chơi lại từ đầu → `S01`*

#### END_KARMA · SPECIAL ENDING – Anh chạm vào bên trái khi đã quá muộn *(Kết phụ)*

Tara dán dải 'GUEST ONLY' lên tay mình. Camille cảm ơn và nói khách mời không có hồ sơ, rồi quay lại khoác tay Julian. Tara đứng ở cửa phục vụ, nhận ra Camille không cần cô là người hiến, chỉ cần không ai nhìn vào hông cô; xuyên kính, Julian khiêu vũ với Camille và tay anh khựng lại ở eo trái cô ta.

**END_KARMA_A** (6s) — Cận dải tay giấy đỏ 'GUEST ONLY' dán kín quanh cổ tay, chiếc vòng vàng mảnh bị đẩy lên cẳng tay. Cận tấm bảng đồng 'LIVING DONOR - CAMILLE VALE' sáng lên dưới đèn chùm.

**END_KARMA_B** (10s) — Camille miết dải tay đỏ phẳng xuống cổ tay Tara, mỉm cười ngọt ngào. Camille quay lại bàn chủ tiệc và luồn tay qua khuỷu tay Julian.

**CAMILLE:** "Cảm ơn chị. Khách mời thì không có hồ sơ, và vết sẹo không giấy tờ chỉ là cái u nang."

**END_KARMA_C** (12s) — Tara đứng ở cửa phục vụ, mưa chảy dài sau kính, quay lại nhìn vào sảnh. Lòng bàn tay trái Tara ép chiếc áo khoác gấp vào eo trái, che vết sẹo; dải tay GUEST ONLY đỏ đã dán kín quanh cổ tay. Xuyên kính cửa, Julian và Camille khiêu vũ dưới đèn chùm; tay Julian trượt tới eo trái Camille rồi khựng lại, Camille nâng tay anh lên cao.

**TARA (VO):** "Người hiến thật đâu cần gắn mác khách lên tôi. Camille chỉ cần không ai nhìn vào hông tôi."

*Sau kết cục: Quay lại phòng hồ sơ và xé niêm phong → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_GUEST_BAND · SPECIAL ENDING – Hồ sơ giấu trong áo khoác *(Kết phụ)*

Tara đeo dải 'GUEST ONLY' dù hồ sơ 409 đã mở trong tay, rồi nhét hồ sơ vào chiếc áo khoác lạc đà gấp trên cẳng tay. Evelyn đứng ở cửa phục vụ: khách mời thì được về, người hiến thì được lên tiếng, micro vẫn còn bật. Xuyên cửa kính, Julian và Camille cụng ly; Tara nhìn dải tay và phải chọn thứ nào sẽ lên tiếng.

**END_GUEST_BAND_A** (6s) — Cận dải tay giấy đỏ 'GUEST ONLY' dán kín quanh cổ tay trái, chiếc vòng vàng mảnh bị đẩy lên cẳng tay. Tara khép môi, nhét hồ sơ 409 đã mở vào lớp áo khoác lạc đà gấp trên tay trái; dải tay đỏ đã dán kín.

**END_GUEST_BAND_B** (9s) — Evelyn đứng ở ngưỡng cửa phục vụ, một tay giữ cánh cửa mở, nhìn thẳng Tara, giọng bình thản. Tara khép môi, nhìn xuống dải tay đỏ trên cổ tay mình, quai hàm siết lại.

**EVELYN:** "Khách mời thì được về, cô Mercer. Người hiến thì được lên tiếng. Micro vẫn còn bật."

**END_GUEST_BAND_C** (11s) — Xuyên kính cửa phục vụ, Julian và Camille cụng ly dưới đèn chùm, khách vỗ tay sau lưng họ. Tara đứng ở cửa phục vụ, áo khoác lạc đà gấp trên tay trái, nâng cổ tay nhìn dải tay đỏ, ngón cái chạm mép keo.

**TARA (VO):** "Bằng chứng trong áo khoác, dải tay trên cổ tay. Thứ nào sẽ lên tiếng?"

*Sau kết cục: Tháo dải tay, quay lại bục với hồ sơ 409 → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Huy hiệu về đúng ngực *(True)*

Evelyn báo bác sĩ Cross đã bị đình chỉ và bảo chính Julian, người đã cài huy hiệu người hiến lên váy Camille, gỡ nó ra; Evelyn cài nó lên áo Tara với một tiếng tách khẽ; Camille rời bàn một mình. Tara bảo Julian giữ lấy quả thận nhưng đừng coi nó là món nợ trả được. Julian đứng chờ lặng lẽ ở cửa; Tara bước qua, chiếc vòng vàng gõ khẽ vào khuy tay áo anh. Evelyn trao Tara thiệp mời khắc tên thật lên bảng vinh danh vào thứ Sáu rồi chặn cô lại ở ngưỡng cửa: hồ sơ 409 không phải tờ duy nhất Cross đã ký, dòng CASE 410 trên bảng danh sách mang cùng vết sửa tên.

**END_TRUE_SUPREME_A** (9s) — Julian tự tay mở khóa huy hiệu vàng khỏi ngực váy Camille (chỉ thấy phần ngực váy, không thấy mặt cô) rồi đặt vào lòng bàn tay mở của Evelyn, Evelyn nói khi bàn tay bà chờ sẵn. Evelyn cài chính chiếc huy hiệu đó lên ngực váy Tara với một tiếng tách khẽ.

**EVELYN:** "Bác sĩ Cross bị đình chỉ từ một giờ trước. Julian, chính anh cài nó. Giờ gỡ ra đi."

**END_TRUE_SUPREME_B** (10s) — Tara bên trái khung hình, Julian bên phải khung hình, huy hiệu vàng trên ngực Tara; cô nói không chớp mắt. Xa phía sau, Camille một mình rời bàn đầu, váy không còn huy hiệu. Cận bàn tay trái đeo vòng vàng vuốt đai lụa xanh phủ kín lại vết sẹo ở eo trái.

**TARA:** "Giữ quả thận đi, Julian. Nhưng đừng coi nó là món nợ có thể trả hết."

**END_TRUE_SUPREME_C** (11s) — Julian đứng chờ lặng lẽ ở cửa sảnh bên trái khung hình khi Tara bên phải khung hình, huy hiệu vàng trên ngực váy, lần đầu mỉm cười, bước qua trước anh; chiếc vòng vàng của cô gõ khẽ vào khuy tay áo bạc của anh, anh khựng lại lắng nghe. Evelyn trao cho Tara tấm thiệp kem khắc tên thật của cô; phía sau, tấm bảng tên Camille đã được phủ vải trắng lại.

**JULIAN:** "Anh đã hỏi quá muộn. Giờ anh hỏi: em cần anh làm gì? Anh sẽ chờ."

**END_TRUE_SUPREME_D** (10s) — Evelyn bên trái khung hình giữ nhẹ tay áo Tara bên phải khung hình ngay ngưỡng cửa sảnh và nói khẽ; Tara vẫn cầm tấm thiệp kem, huy hiệu vàng trên ngực; sau lưng họ là bảng gỗ tối của danh sách người hiến. Cận bảng danh sách người hiến sau lưng họ: dòng 'CASE 410 - AUTHORIZED: DR. CROSS' có tên bị ghi đè bằng nét mực đen đậm hơn.

**EVELYN:** "Thứ Sáu tên cô lên Bảng Vinh Danh. Nhưng hồ sơ 409 không phải tờ duy nhất ông ta ký."

*Sau kết cục: [⏪ Quay lại] Về bục phát biểu, chọn lại → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_SECOND_CHANCE · SPECIAL ENDING – Đếm từng mũi chỉ *(Kết phụ)*

Julian chìa tay chờ phép; Tara gật đầu, dẫn tay anh đặt lên vết sẹo qua lớp lụa, bảo huy hiệu, vụ ly hôn và bác sĩ Cross đều có thể đợi, còn anh hãy đếm từng mũi chỉ trước khi nói chuyện cơ hội thứ hai. Julian hứa sẽ đếm cả đời, rồi hai người cùng bước ra qua cửa phục vụ, bỏ lại Camille đứng chết trân ở bục.

**END_SECOND_CHANCE_A** (6s) — Julian bên trái khung hình chìa tay chờ phép; Tara bên phải khung hình, xoay nghiêng để eo trái hướng về máy, gật đầu rồi dẫn tay anh đặt phẳng lên lớp lụa ở eo trái, vết sẹo vẫn được che. Cận lòng bàn tay Julian nằm trên lớp lụa xanh phủ vết sẹo ở eo trái, cổ tay áo sơ mi vào từ mép trái khung.

**END_SECOND_CHANCE_B** (5s) — Tara nhìn thẳng Julian, nở nụ cười nhỏ đầu tiên.

**TARA:** "Huy hiệu, vụ ly hôn, bác sĩ Cross: tất cả đều có thể đợi."

**END_SECOND_CHANCE_C** (8s) — Tara giữ bàn tay Julian trên eo trái của mình, nói khẽ, mắt nhìn anh. Cận những ngón tay Tara phủ lên các đốt ngón tay Julian trên lớp lụa xanh ở eo trái.

**TARA:** "Đếm từng mũi chỉ đi, Julian. Chỉ khi đó ta mới nói chuyện về cơ hội thứ hai."

**END_SECOND_CHANCE_D** (10s) — Julian mắt ướt, trả lời khẽ. Toàn cảnh Tara và Julian cùng bước ra qua cửa phục vụ khi tiếng ồn sảnh tiệc xa dần; xa phía sau, một người phụ nữ váy champagne đứng chết trân ở bục, vẫn cài huy hiệu vàng.

**JULIAN:** "Anh sẽ đếm chúng cả đời."

*Sau kết cục: [⏪ Quay lại] Về bục phát biểu, chọn lại → `S02_BRINK` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

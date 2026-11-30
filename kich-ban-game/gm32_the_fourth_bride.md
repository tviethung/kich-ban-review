# KỊCH BẢN PHÂN NHÁNH — THE FOURTH BRIDE: BA CHIẾC NHẪN, CÔ LÀ CÔ DÂU THỨ TƯ CỦA NGÀI DON

> Bản kịch bản game `GM32` (`kich-ban-game/32_the_fourth_bride`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE FOURTH BRIDE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Mafia Ý-Mỹ, cô dâu thế thân, sinh tồn một tuần và lật kèo kẻ giật dây máy xèng · Mỹ · Staten Island · Gia tộc mafia Ý-Mỹ và cô dâu thứ tư

**Cơ chế:** kịch bản game GM32 · 10 cảnh, 4 kết cục, 10 lựa chọn · 2 cờ: `fortuna_gear_found`, `green_cloth_found` · 1 lượt chơi 181–480s (trung vị 342s)

**Cấu trúc:** Ba cô dâu trước chưa ai sống quá một tháng: cô phục vụ Nina có sống nổi ba mươi ngày và vạch mặt kẻ thật sự đã giết họ không?

> Nina Costa (25 tuổi), cô phục vụ quán ăn ở Staten Island, bị lôi xuống tầng hầm nhà Marchetti đúng lúc cỗ máy xèng Fortuna dừng trên ba chiếc nhẫn vàng: cô là cô dâu thứ tư của ngài Don Dante, thay cô em gái kế vừa bỏ trốn để gán khoản nợ của bố dượng. Ba cô dâu trước chưa ai sống quá một tháng, người ta đồn Dante giết họ; Nina đặt cược thẳng vào mặt Dante: nếu tới ngày thứ ba mươi cô còn thở thì nợ của bố dượng coi như chết; bảy ngày tới buổi ban phước nhẫn đầu tiên là thời gian cô có để tìm ra kẻ nào thật sự chọn và giết các cô dâu.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `fortuna_gear_found` | Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước |
| `green_cloth_found` | Cần có tấm khăn nhung xanh của Sal trong tay trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ba chiếc nhẫn: cô dâu thứ tư"]
    S01 --> C1{"LỰA CHỌN 1: Ba chiếc nhẫn: cô dâu thứ tư"}
    C1 -->|"1A · Ba chiếc nhẫn dừng quá đẹp: làm rơi cây kẹp tóc, cúi xuống xem dưới khay xu (đặt cờ FORTUNA_GEAR_FOUND)"| S01_INSPECT
    C1 -->|"1B · Giật cần gạt, tự tay kéo thêm một lần nữa"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Ngăn kéo dưới khay xu"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Ngăn kéo dưới khay xu"}
    C2 -->|"2A · Theo bà Carmela vào góc thay đồ sau quầy bar (đặt cờ GREEN_CLOTH_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Nhận khăn len của bà Carmela, im lặng, chờ tới Chủ nhật"| S03
    S01_TAUNT["S01_TAUNT · Kéo cần gạt lần nữa"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Kéo cần gạt lần nữa"}
    C3 -->|"3A · Cúi xuống khay xu: tìm xem cỗ máy có mánh gì (đặt cờ FORTUNA_GEAR_FOUND)"| S01_INSPECT
    C3 -->|"3B · Thử tháo chiếc nhẫn khỏi ngón tay"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Tấm khăn nhung của Sal"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Tấm khăn nhung của Sal"}
    C4 -->|"4A · Ngồi vào bàn ăn tối Chủ nhật, giấu tấm khăn, giữ im lặng"| S03
    C4 -->|"4B · Chờ tới Chủ nhật, xin Dante năm phút riêng trước buổi ban phước (cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    S03["S03 · Bữa tối Chủ nhật"]
    S03 --> C5{"LỰA CHỌN 5: Bữa tối Chủ nhật"}
    C5 -->|"5A · Đưa tay cho Sal ban phước như mọi cô dâu trước (khi CHƯA có cờ FORTUNA_GEAR_FOUND (1A / 3A / 6B))"| END_KARMA
    C5 -->|"5B · Tháo nhẫn đặt lên đĩa đồng, đứng dậy bước ra khỏi bàn đêm nay"| END_BITTERSWEET
    C5 -->|"5C · Xin Dante năm phút riêng trước khi đưa tay (cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C5 -->|"5D · Đặt chiếc nhẫn lên đĩa đồng và thách Sal ban phước ngay trên ngọn nến (cần cờ GREEN_CLOTH_FOUND: đi 2A)"| S04_BROADCAST
    S01_PRESSURE["S01_PRESSURE · Chiếc nhẫn không được tháo"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Chiếc nhẫn không được tháo"}
    C6 -->|"6A · Để bà Carmela dẫn đi, sống một tuần tới bữa tối Chủ nhật"| S03
    C6 -->|"6B · Khoan, quay lại cúi xuống nhìn kỹ khay xu của cỗ máy (đặt cờ FORTUNA_GEAR_FOUND · khi CHƯA có cờ FORTUNA_GEAR_FOUND (1A / 3A / 6B))"| S01_INSPECT
    S02_BRINK["S02_BRINK · Năm phút trong phòng làm việc"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Năm phút trong phòng làm việc"}
    C7 -->|"7A · Quay lại bàn ăn cùng Dante, để anh ấy đặt bánh răng lên khăn trải bàn (cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02
    C7 -->|"7B · Quay lại bàn một mình, mang theo tấm khăn xanh của Sal (cần cờ GREEN_CLOTH_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Nhận lời Dante: lên chuyến phà đêm nay, Dante giữ lời cược"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Ngọn lửa xanh"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Ngọn lửa xanh"}
    C8 -->|"8A · Đẩy chiếc nhẫn sang cho Dante, để anh tự quyết"| S06_BOSS_SHOWDOWN
    C8 -->|"8B · Xin Dante đừng đổ máu: tước chìa khóa của Sal rồi cho hắn đi (cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    S02["S02 · Bánh răng trên khăn trải bàn"]
    S02 --> C9{"LỰA CHỌN 9: Bánh răng trên khăn trải bàn"}
    C9 -->|"9A · Đòi thử chiếc nhẫn bằng lửa, trước mặt cả họ (cần cờ GREEN_CLOTH_FOUND: đi 2A)"| S04_BROADCAST
    C9 -->|"9B · Xin Dante đóng cỗ máy Fortuna và đốt hết giấy nợ ngay tối nay, không đổ máu (cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C9 -->|"9C · Nhận chuyến phà đêm nay, bỏ lại cái bàn này"| END_BITTERSWEET
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Chiếc nhẫn trên ngón tay Sal"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Chiếc nhẫn trên ngón tay Sal"}
    C10 -->|"10A · Giao Sal cho ba bà mẹ đang đứng ngoài cổng"| END_TRUE_SUPREME
    C10 -->|"10B · Bước vào giữa Dante và Sal đang bị ghim tay: lấy chìa khóa của hắn rồi đuổi hắn… (cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    END_KARMA(["BAD ENDING (KARMA) · Đưa tay cho Sal"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Chuyến phà đêm"])
    END_REDEEM(["REDEMPTION ENDING · Rút điện Fortuna"])
    END_TRUE_SUPREME(["TRUE ENDING · Fortuna chìm xuống cảng"])
```

### Tuyến nhân vật
* **Nina:** Cô phục vụ quán ăn bị cỗ máy chọn làm cô dâu thứ tư / Nữ chính
* **Dante:** Ngài Don nhà Marchetti, bị đồn đã giết ba đời vợ / Trùm mafia
* **Sal:** Cố vấn trưởng hiền lành, người ban phước nhẫn và giật dây cỗ máy Fortuna / Kẻ giấu mặt
* **Carmela:** Bà quản gia già đã nuôi Dante lớn, người duy nhất nấu cho Nina ăn / Đồng minh

**Chủ đề:** Cỗ máy không chọn ai cả; kẻ cầm chìa khóa của nó mới là kẻ chọn người chết

---

### S01 · Ba chiếc nhẫn: cô dâu thứ tư · 58s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Cô phục vụ Nina bị hai gã vest đen giữ chặt khi ba cuộn máy xèng Fortuna đập khựng trên ba chiếc nhẫn vàng và một đồng xu bakelite đen khắc tên NINA rơi xuống khay: bác Sal cười hiền bảo cô may mắn, cô là cô dâu thứ tư của Don Marchetti. Trên kệ quầy bar là ba khung ảnh các cô dâu trước mặc voan; không ai sống quá một tháng. Sal nói bốn mươi người cha đã trả nợ cho nhà này bằng con gái, con gái của bố dượng cô đã bỏ trốn nên cô ở lại; ngài Don Dante đứng lặng ở cửa thép rồi bước ra chào cô là bà Marchetti, kèm một lời đe dọa nhẹ. Nina đặt cược thẳng vào mặt Dante: nếu tới ngày thứ ba mươi cô còn thở thì nợ của bố dượng coi như chết. Dante nhận cược và búng đồng xu bakelite khắc DANTE vào khay, nằm cạnh đồng xu của cô. Sal đeo chiếc nhẫn gia tộc vào ngón tay cô, sợi dây chìa khóa đồng đung đưa nơi cổ áo hắn.

**S01_A** (8s) — Nina bên trái bị hai tay áo vest đen giữ chặt, môi mím lại; bác Sal bên phải mỉm cười hiền, bàn tay đeo nhẫn bạc đập cần gạt xuống; ba cuộn máy chớp vàng. Cận một đồng xu bakelite đen khắc tên NINA rơi vào khay xu đồng của Fortuna, lăn tròn rồi nằm yên dưới ánh đèn vàng chớp.

**SAL:** "Cháu may mắn quá. Ba chiếc nhẫn. Cô dâu thứ tư của Don Marchetti."

**S01_B** (6s) — Cận ba khung ảnh nhỏ các cô gái trẻ mặc voan cưới xếp thành hàng trên kệ gỗ tối sau quầy bar, trước mỗi khung có một ngọn nến cầu nguyện nhỏ chập chờn. Sáu gã vest đen dọc tường cùng quay đầu một lượt nhìn về phía cỗ máy; không ai nói gì. Nina khép môi, ánh vàng nhấp nháy của ba chiếc nhẫn phản chiếu trong mắt cô.

**NINA (VO):** "Cỗ máy Fortuna đã chọn ba cô dâu. Ba đám tang, không ai sống quá một tháng."

**S01_C** (9s) — Bác Sal bên phải nói nhỏ, mỉm cười hiền; Nina bên trái vẫn bị hai gã vest đen giữ chặt, cuốn sổ order rơi khỏi tay. Toàn cảnh căn hầm: Nina nhỏ bé giữa sàn, hai tay bị hai gã vest đen giữ chặt, sáu gã nữa dọc tường; xa phía sau, Dante đứng bất động trong cửa thép.

**SAL:** "Bốn mươi người cha đã gán con gái trả nợ nhà này. Con riêng của bố dượng cháu bỏ trốn. Còn cháu ở lại."

**S01_D** (8s) — Dante rời cửa thép, bước chậm qua bàn nỉ xanh về phía Nina, áo vest đen mở cổ không cà vạt; mắt anh không nhìn cô mà nhìn cỗ máy. Quai hàm Dante siết lại, mắt anh dán vào ba chiếc nhẫn vàng sáng trên cuộn máy ngoài khung.

**DANTE:** "Chào mừng về nhà, bà Marchetti. Cố đừng chết ở đây."

**S01_E** (9s) — Nina ngẩng cao cằm, nói thẳng vào mặt Dante giữa căn hầm, hai cánh tay vẫn bị giữ; các gã vest đen im lặng. Dante nhìn Nina rất lâu rồi liếc về cỗ máy; khóe miệng anh không động.

**NINA:** "Ba mươi ngày. Qua ngày thứ ba mươi mà tôi còn thở, món nợ của bố dượng coi như xóa sạch."

**S01_F** (8s) — Dante bước tới bên cỗ máy, nói thấp và lạnh; ngón cái anh búng một đồng xu bakelite đen khắc chữ DANTE vào khay xu. Cận hai đồng xu bakelite đen nằm sát nhau trong khay xu đồng: NINA và DANTE.

**DANTE:** "Ba cô dâu. Chẳng ai sống qua ngày ba mươi. Giỏi thì chứng minh tôi sai đi."

**S01_G** (10s) — Bác Sal bên phải lồng chiếc nhẫn vàng vào ngón áp út tay trái của Nina bên trái, mỉm cười hiền; sợi dây chìa khóa đồng đung đưa nơi cổ áo bác. Cận chiếc nhẫn vàng nặng vừa khít ngón áp út của Nina, mặt nhẫn khắc vương miện nhỏ.

**SAL:** "Cô dâu nào cũng đeo nhẫn nhà Marchetti. Mỗi Chủ nhật bác đều ban phước lên chiếc nhẫn. Đừng bao giờ tháo ra."

**[LỰA CHỌN 1]**
* **1A (Ba chiếc nhẫn dừng quá đẹp: làm rơi cây kẹp tóc, cúi xuống xem dưới khay xu)** → `S01_INSPECT` *(đặt cờ FORTUNA_GEAR_FOUND)*
* **1B (Giật cần gạt, tự tay kéo thêm một lần nữa)** → `S01_TAUNT`

### S01_INSPECT · Ngăn kéo dưới khay xu · 43s

*Cúi xuống khay xu: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Nina buông cây kẹp tóc bạc xuống khay xu đồng; nó lăn qua một khe hẹp dưới mép khay. Cô thò tay vào và kéo ra một ngăn kéo đồng nông giấu bên dưới: trong đó có một cây giũa, một hàng bánh răng dự phòng nguyên răng và một bánh răng đồng nhỏ bị mài phẳng hết răng, chỉ chừa lại ba răng, bụi đồng còn sáng: có kẻ thay bánh răng trước mỗi cô dâu. Cô giấu nó vào tạp dề ngay khi bác Sal bước tới hỏi cô làm rơi gì; bà Carmela cắt ngang bằng chiếc khăn len.

**S01_INSPECT_A** (7s) — Nina quỳ một gối sát cỗ máy, để cây kẹp tóc bạc tuột khỏi tay xuống khay xu đồng. Cận cây kẹp bạc lăn trên khay đồng rồi rơi vào một khe hẹp dưới mép trước của khay với một tiếng cạch nhỏ.

**NINA (VO):** "Làm rơi cây kẹp. Câu lấy năm giây quỳ xuống sàn. Xem hắn giở trò gì."

**S01_INSPECT_B** (8s) — Cận ngăn kéo đồng nông trượt ra dưới khay xu: cây kẹp tóc, cây giũa thép, hàng bánh răng nguyên răng và một bánh răng bị mài chỉ còn ba răng. Nina khép môi, nhấc bánh răng mài cụt ra khỏi ngăn kéo và siết nó trong nắm tay, mắt liếc lên căn phòng.

**S01_INSPECT_C** (9s) — Qua vai Nina bên trái khung, nắm tay giấu bánh răng áp sát tạp dề: bác Sal bên phải đứng nhìn xuống, vẫn mỉm cười hiền, nói nhẹ như dỗ trẻ.

**SAL:** "Làm rơi gì à, cháu? Cẩn thận. Cỗ máy Fortuna biết cắn đấy."

**S01_INSPECT_D** (8s) — Nina khép môi, nhét bánh răng đồng vào túi tạp dề trắng rồi đứng lên, mắt không rời cỗ máy.

**NINA (VO):** "Mấy chiếc bánh răng dự phòng. Một cây giũa. Mỗi cô dâu một bánh răng mới. Có kẻ đã cố tình chọn họ."

**S01_INSPECT_E** (11s) — Bà Carmela đưa chiếc khăn len đen ra phía Nina ngoài khung, ánh mắt mệt mỏi và dịu dàng.

**CARMELA:** "Lại đây, con. Để bà thay cái tạp dề đó ra, khoác cho con thứ gì ấm."

**[LỰA CHỌN 2]**
* **2A (Theo bà Carmela vào góc thay đồ sau quầy bar)** → `S01_CLUE_HUB` *(đặt cờ GREEN_CLOTH_FOUND)*
* **2B (Nhận khăn len của bà Carmela, im lặng, chờ tới Chủ nhật)** → `S03`

### S01_TAUNT · Kéo cần gạt lần nữa · 37s

*Tự kéo cần gạt: Từ `S01`*

> Nina giằng hai tay khỏi hai gã giữ cô, chộp cần gạt kéo lại; ba cuộn lại dừng đúng trên ba chiếc nhẫn vàng. Bác Sal bật cười bảo Fortuna không bao giờ nói dối, cả phòng thì thầm đọc tên nó, còn Dante nhìn chằm chằm vào cuộn máy. Nina biết không ai may mắn hai lần liền một cách thành thật.

**S01_TAUNT_A** (7s) — Nina giằng cả hai cánh tay khỏi hai gã vest đen, sải một bước tới cỗ máy; bốn gã dọc tường quay đầu nhìn. Nina khép môi, hai bàn tay siết núm cần gạt đen, các đốt tay trắng bệch.

**S01_TAUNT_B** (6s) — Nina dồn cả sức kéo cần gạt xuống, các cuộn phía sau bắt đầu quay mờ.

**NINA:** "Lại lần nữa. Tôi tự kéo."

**S01_TAUNT_C** (7s) — Cận ba cuộn máy rung lách cách rồi lại khựng trên ba chiếc nhẫn vàng, đèn chớp. Sáu gã vest đen dọc tường thì thầm và làm dấu thánh; Nina đứng chết lặng trước cỗ máy.

**S01_TAUNT_D** (9s) — Bác Sal bật cười ấm áp, dang hai tay như ban phước cho cả căn hầm. Dante đứng cạnh cỗ máy, hai đồng xu đen đã nằm sẵn trong khay, không cười, mắt anh chăm chăm vào ba chiếc nhẫn trên cuộn máy.

**SAL:** "Fortuna không bao giờ nói dối, cháu à. Đã được may mắn chọn thì không ai cãi được."

**S01_TAUNT_E** (8s) — Nina khép môi, chầm chậm lùi một bước, mắt dán vào cỗ máy đang nhấp nháy.

**NINA (VO):** "Hai lần liên tiếp đều ra ba chiếc nhẫn. Không ai hên tới mức đó. Chẳng phải may mắn tự nhiên đâu."

**[LỰA CHỌN 3]**
* **3A (Cúi xuống khay xu: tìm xem cỗ máy có mánh gì)** → `S01_INSPECT` *(đặt cờ FORTUNA_GEAR_FOUND)*
* **3B (Thử tháo chiếc nhẫn khỏi ngón tay)** → `S01_PRESSURE`

### S01_CLUE_HUB · Tấm khăn nhung của Sal · 44s

*Vào góc thay đồ: Từ `S01_INSPECT`*

> Trong góc thay đồ sau quầy bar, Nina nhặt tấm khăn nhung của Sal bỏ quên cạnh hộp nhẫn rỗng: thêu chữ S.G. bằng chỉ vàng và loang một vệt sáp xanh ngọc. Bà Carmela thì thầm đó là verderame, thuốc độc diệt nấm vườn nho, cháy xanh như mắt quỷ, và Sal dùng nó đánh bóng chiếc nhẫn; hắn còn đeo chìa khóa két sắt trên cổ. Theo di chúc của Don cũ, ngày thứ ba mươi vợ của Don nhận chìa khóa đó. Giữa lời thì thầm, bóng một bàn tay đeo nhẫn bạc lướt qua tấm gương sau rèm và hai người cứng đờ.

**S01_CLUE_HUB_A** (8s) — Nina khép môi, nhấc tấm khăn nhung ngà từ chiếc ghế đẩu cạnh hộp nhẫn đen rỗng trong góc thay đồ có rèm. Cận tấm khăn: chữ S.G. thêu chỉ vàng ở góc, một vệt sáp xanh ngọc đậm ở giữa.

**NINA (VO):** "Người hiền lành nhất căn hầm này lại bỏ quên bí mật sau quầy bar."

**S01_CLUE_HUB_B** (7s) — Nina giơ tấm khăn lên ngang ngực, hạ giọng hỏi. Bà Carmela liếc nhanh về tấm rèm, bàn tay siết lấy cây thánh giá nhỏ.

**NINA:** "Bà Carmela, sao khăn của bác Sal lại nhuộm xanh thế?"

**S01_CLUE_HUB_C** (10s) — Bà Carmela nghiêng người sát Nina, thì thầm, mắt dán vào tấm rèm không chớp. Nina khép môi, nhìn xuống vệt xanh trên tấm khăn, mắt nheo lại.

**CARMELA:** "Verderame, thuốc độc diệt nấm vườn nho. Ném vào lửa là cháy xanh như mắt quỷ."

**S01_CLUE_HUB_D** (12s) — Bà Carmela thì thầm sát tai Nina, bàn tay run run chạm lên cổ áo mình như chỉ chỗ sợi dây, mắt không rời tấm rèm. Bà Carmela bên trái và Nina bên phải cứng người, môi khép chặt; trong gương sau rèm, bóng một bàn tay đeo nhẫn bạc lướt qua, tấm rèm nhung khẽ động.

**CARMELA:** "Sal dùng tấm khăn đó lau nhẫn, cổ lại đeo chìa khóa két sắt. Tới ngày thứ ba mươi, chiếc chìa sẽ thuộc về con."

**S01_CLUE_HUB_E** (7s) — Nina khép môi, nhét tấm khăn nhung xanh vào túi tạp dề, cạnh bánh răng đồng.

**NINA (VO):** "Giấu tấm khăn. Đếm từng ngày. Sống cho tới ngày thứ ba mươi."

**[LỰA CHỌN 4]**
* **4A (Ngồi vào bàn ăn tối Chủ nhật, giấu tấm khăn, giữ im lặng)** → `S03`
* **4B (Chờ tới Chủ nhật, xin Dante năm phút riêng trước buổi ban phước)** → `S02_BRINK` *(cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước

### S03 · Bữa tối Chủ nhật · 44s

*Bữa tối Chủ nhật: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Bảy ngày sau, Nina ngồi vào bàn ăn dài nhà Marchetti, vẫn chỉ ăn món bà Carmela nấu. Ngoài cửa kính, ba người phụ nữ áo đen đứng ở cổng sắt ôm ảnh các cô gái, như mọi Chủ nhật. Bác Sal trượt một ly rượu vang về phía Nina; Dante với tay lấy ly và uống cạn, mắt không rời Sal. Rồi Sal đứng lên với đĩa đồng và khăn ăn trắng, đòi cô đưa tay cho buổi ban phước đầu tiên; Dante nhắc cô đã sống tới Chủ nhật, nói truyền thống bảo cô đưa tay và nói thêm rằng anh đang nhìn Sal.

**S03_A** (9s) — Toàn cảnh bàn ăn dài trải khăn trắng: họ hàng áo đen hai bên, Dante ở đầu bàn, Nina váy đen ngồi bên trái anh, ngọn nến trắng cháy giữa bàn. Qua cửa kính cao dính mưa: ba người phụ nữ lớn tuổi áo khoác đen đứng bất động ngoài cổng sắt, mỗi người ôm một khung ảnh cô gái trẻ mặc voan cưới.

**NINA (VO):** "Bảy ngày bình an. Tôi chỉ ăn đồ bà Carmela nấu. Tối nay là lễ ban phước đầu tiên."

**S03_B** (6s) — Cận bàn tay đeo nhẫn bạc của Sal trượt một ly rượu vang đỏ qua khăn lanh trắng về phía Nina ngoài khung. Dante với tay lấy ly rượu, uống cạn, đặt ly rỗng xuống khăn lanh; mắt anh không rời Sal ngoài khung.

**S03_C** (10s) — Bác Sal đứng lên, một tay cầm đĩa đồng, tay kia vắt khăn ăn trắng, mỉm cười nhìn Nina; nụ cười hơi cứng khi liếc ly rượu rỗng. Cận bàn tay trái Nina đặt trên khăn trải bàn trắng, chiếc nhẫn vàng nặng trên ngón áp út, các ngón run nhẹ.

**SAL:** "Lễ ban phước Chủ nhật, cháu à. Làm dâu nhà Marchetti ai cũng phải nhận. Đưa tay đây cho bác."

**S03_D** (8s) — Dante ở đầu bàn, mắt chạm vào cái đĩa đồng trong tay Sal nửa nhịp rồi quay sang Nina; giọng anh phẳng lì.

**DANTE:** "Cô sống tới Chủ nhật rồi. Truyền thống bảo đưa tay cho Sal. Tôi đang nhìn đấy, Sal."

**S03_E** (11s) — Nina khép môi, mắt đảo giữa bàn tay mình và nụ cười của Sal, ngọn nến soi lên má cô. Cả bàn họ hàng áo đen im lặng nhìn về phía cô, ngọn nến trắng giữa bàn rung nhẹ.

**NINA (VO):** "Ba cô dâu trước tôi đều đã chìa bàn tay này ra. Mẹ của họ giờ vẫn đứng đợi ngoài cổng."

**[LỰA CHỌN 5]**
* **5A (Đưa tay cho Sal ban phước như mọi cô dâu trước)** → `END_KARMA` *(khi CHƯA có cờ FORTUNA_GEAR_FOUND (1A / 3A / 6B))*
* **5B (Tháo nhẫn đặt lên đĩa đồng, đứng dậy bước ra khỏi bàn đêm nay)** → `END_BITTERSWEET`
* **5C (Xin Dante năm phút riêng trước khi đưa tay)** → `S02_BRINK` *(cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước
* **5D (Đặt chiếc nhẫn lên đĩa đồng và thách Sal ban phước ngay trên ngọn nến)** → `S04_BROADCAST` *(cần cờ GREEN_CLOTH_FOUND: đi 2A)* · khi bị khóa: Cần có tấm khăn nhung xanh của Sal trong tay trước

### S01_PRESSURE · Chiếc nhẫn không được tháo · 34s

*Thử tháo nhẫn: Từ `S01_TAUNT`*

> Nina vặn chiếc nhẫn qua khớp ngón tay, da đỏ rát; hai gã vest đen bước sát lại. Bác Sal dịu giọng cảnh báo: tháo nhẫn là từ chối Fortuna, và nợ của bố dượng cô đến hạn phải trả trước sáng. Bà Carmela đứng chắn giữa, bảo Chủ nhật còn cả tuần; tối nay con bé phải ăn. Nina nhẩm đếm bảy ngày tới buổi ban phước đầu tiên.

**S01_PRESSURE_A** (7s) — Nina khép môi, vặn chiếc nhẫn vàng qua khớp ngón áp út, da quanh khớp đỏ rát. Hai gã vest đen bước sát lại hai bên Nina, chặn đường quay ra cửa thép.

**S01_PRESSURE_B** (10s) — Bác Sal chắp hai tay sau lưng, giọng dịu như đang dỗ dành, mắt không còn cười. Bàn tay Nina cứng lại trên chiếc nhẫn, ngón tay buông thõng.

**SAL:** "Tháo ra là cháu khước từ Fortuna. Khi đó món nợ của bố dượng cháu sẽ bị xiết ngay trước sáng mai."

**S01_PRESSURE_C** (8s) — Bà Carmela bên trái bước chắn giữa Sal bên phải và Nina ngoài khung, khăn len trên tay, hất cằm lên.

**CARMELA:** "Đủ rồi, Sal. Con bé đang run. Chủ nhật còn cả tuần nữa. Tối nay cho nó ăn đã."

**S01_PRESSURE_D** (9s) — Nina khép môi, chiếc khăn len đen phủ lên vai, chiếc nhẫn vàng lấp lánh trên ngón áp út đang nắm lại.

**NINA (VO):** "Bảy ngày nữa mới tới lễ ban phước đầu tiên. Tôi tự nhủ phải sống trọn từng ngày."

**[LỰA CHỌN 6]**
* **6A (Để bà Carmela dẫn đi, sống một tuần tới bữa tối Chủ nhật)** → `S03`
* **6B (Khoan, quay lại cúi xuống nhìn kỹ khay xu của cỗ máy)** → `S01_INSPECT` *(đặt cờ FORTUNA_GEAR_FOUND · khi CHƯA có cờ FORTUNA_GEAR_FOUND (1A / 3A / 6B))*

### S02_BRINK · Năm phút trong phòng làm việc · 41s

*Xin Dante năm phút riêng: Từ `S01_CLUE_HUB`, `S03`*

> Chủ nhật, tám giờ kém mười, Nina kéo Dante vào phòng làm việc cạnh phòng ăn và đặt bánh răng đồng bị mài cụt lên bàn gỗ: chỉ còn ba răng, đúng ba chiếc nhẫn, và cô nói có kẻ thay bánh răng này vào trước mỗi đám cưới. Dante thừa nhận ba cô gái đều mất trong vòng một tháng sau một buổi ban phước Chủ nhật, các bà mẹ của họ vẫn đứng ngoài cổng nhà anh mỗi tuần, còn anh đổ cho lời nguyền. Anh không giết người vì nghi ngờ: anh đòi bằng chứng, hoặc đưa cô lên chuyến phà đêm nay; dù cô chọn đường nào anh cũng giữ lời cược và nợ của bố dượng xóa sạch.

**S02_BRINK_A** (8s) — Máy bám theo Nina bên trái và Dante bên phải sải bước từ phòng ăn sáng đèn tới cánh cửa gỗ sồi tối của phòng làm việc. Dante xoay chốt khóa đồng trên cánh cửa sau lưng rồi quay lại phòng; đèn bàn chụp xanh thắp lên chiếc bàn gỗ óc chó trống.

**NINA (VO):** "Tám giờ kém mười. Tôi xin Dante năm phút. Anh ta cho đúng ba phút."

**S02_BRINK_B** (10s) — Nina giơ bánh răng đồng nhỏ giữa ngón cái và ngón trỏ dưới ánh đèn xanh, nói thẳng vào mặt Dante, mắt không chớp.

**NINA:** "Mài còn ba răng. Có kẻ thay nó vào trước mỗi đám cưới. Cỗ máy Fortuna không chọn cô dâu cho anh."

**S02_BRINK_C** (11s) — Dante cầm bánh răng đồng lên, xoay nó chậm trong những ngón tay, giọng khàn đi.

**DANTE:** "Ba cô gái, đều chết chưa đầy một tháng sau lễ ban phước Chủ nhật. Mẹ họ vẫn đứng ngoài cổng nhà tôi, còn tôi lại tin vào lời nguyền."

**S02_BRINK_D** (12s) — Qua vai Nina bên trái khung, Dante bên phải nhìn thẳng vào cô, giọng thấp và rõ. Nina khép môi, mắt nhìn xuống bánh răng trên bàn rồi ngước lên.

**DANTE:** "Tôi không giết người chỉ vì nghi ngờ, Nina. Mang bằng chứng tới đây, hoặc lên chuyến phà đêm nay. Dù thế nào, tôi cũng giữ đúng giao kèo."

**[LỰA CHỌN 7]**
* **7A (Quay lại bàn ăn cùng Dante, để anh ấy đặt bánh răng lên khăn trải bàn)** → `S02` *(cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước
* **7B (Quay lại bàn một mình, mang theo tấm khăn xanh của Sal)** → `S04_BROADCAST` *(cần cờ GREEN_CLOTH_FOUND: đi 2A)* · khi bị khóa: Cần có tấm khăn nhung xanh của Sal trong tay trước
* **7C (Nhận lời Dante: lên chuyến phà đêm nay, Dante giữ lời cược)** → `END_BITTERSWEET`

### S04_BROADCAST · Ngọn lửa xanh · 44s

*Đòi thử nhẫn bằng lửa: Từ `S03`, `S02_BRINK`, `S02`*

> Nina tháo nhẫn đặt lên đĩa đồng; khi bàn tay đeo nhẫn bạc của Sal đưa tới, cô đập bàn tay xuống đè lên chiếc nhẫn làm dao nĩa nảy lên. Cô đòi Sal ban phước ngay trên ngọn nến rồi kẹp nhẫn bằng cặp kẹp đường bạc dài đưa vào lửa: ngọn lửa bùng lên màu xanh ngọc, khói xanh cuộn lên và cả họ lùi lại; riêng Dante ngồi bất động ở đầu bàn, mắt dán vào ngọn lửa, tay siết lấy khăn ăn, ly rượu trước mặt anh đã cạn. Sal gào đó là trò xiếc và đổ cho bà Carmela; Nina quăng tấm khăn thêu S.G. lên bàn.

**S04_BROADCAST_A** (6s) — Nina bên trái tháo chiếc nhẫn vàng khỏi ngón tay và đặt lên đĩa đồng trên khăn trải bàn, trong lúc bàn tay đeo nhẫn bạc của Sal bên phải đưa qua bàn tới đĩa. Bàn tay Nina đập xuống đè lên chiếc nhẫn trên đĩa đồng, dao nĩa nảy lên, ly rượu đầy ở đầu bàn rung; bàn tay Sal khựng lại trên cổ tay cô.

**S04_BROADCAST_B** (9s) — Nina vẫn đè tay lên chiếc nhẫn, nhìn thẳng Sal, giọng đều và lạnh. Nụ cười hiền của bác Sal cứng lại, tròng kính phản chiếu ngọn nến.

**NINA:** "Ban phước đi, bác Sal. Ngay trên ngọn nến này, trước mặt mọi người."

**S04_BROADCAST_C** (8s) — Nina khép môi, kẹp chiếc nhẫn vàng bằng cặp kẹp đường bạc dài và hạ nó xuống ngọn lửa cây nến trắng. Cận chiếc nhẫn trong cặp kẹp bạc đưa vào ngọn nến: ngọn lửa bùng lên màu xanh ngọc, một dải khói xanh mỏng cuộn lên. Họ hàng áo đen giật lùi khỏi bàn, mặt nhuộm ánh xanh ngọc; riêng Dante ngồi yên bên ly rượu đã cạn mà mắt không rời ngọn lửa xanh. Cận bàn tay Dante trên khăn lanh từ từ khép lại quanh một chiếc khăn ăn trắng.

**S04_BROADCAST_D** (11s) — Bác Sal bật đứng dậy, chiếc khăn ăn rơi xuống sàn, giọng gằn lên lần đầu tiên. Bà Carmela tái mặt, bàn tay run run nắm cây thánh giá vàng.

**SAL:** "Trò bịp! Bà Carmela lau mọi chiếc nhẫn trong nhà này. Hỏi bà ta xem ai đã đụng vào nhẫn!"

**S04_BROADCAST_E** (10s) — Nina bên trái đứng thẳng nói, Sal bên phải run lên vì giận; tấm khăn nhung ngà bị quăng xuống khăn lanh giữa họ, sau lưng còn vệt khói xanh. Cận tấm khăn nhung ngà nằm trên khăn lanh trắng cạnh đĩa đồng: chữ S.G. thêu vàng ở góc, vệt xanh ngọc ở giữa.

**NINA:** "Bà Carmela chưa từng chạm vào chiếc nhẫn này. Chính bác mới là người chạm. Chiếc khăn của bác, chữ viết tắt của bác, những ngày Chủ nhật của bác, Sal."

**[LỰA CHỌN 8]**
* **8A (Đẩy chiếc nhẫn sang cho Dante, để anh tự quyết)** → `S06_BOSS_SHOWDOWN`
* **8B (Xin Dante đừng đổ máu: tước chìa khóa của Sal rồi cho hắn đi)** → `END_REDEEM` *(cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước

### S02 · Bánh răng trên khăn trải bàn · 41s

*Dante hỏi Sal trước cả họ: Từ `S02_BRINK`*

> Dante đặt bánh răng đồng bị mài cụt lên khăn trải bàn trắng trước cả họ và hỏi ai đã mài răng của nó. Sal điềm tĩnh bảo bánh răng cũ thì mòn rồi chỉ vào bà Carmela, người lau bụi cỗ máy suốt ba mươi năm. Bà Carmela run rẩy thề trên mẹ của Dante. Không có bằng chứng, một bánh răng chỉ là một bánh răng.

**S02_A** (6s) — Dante đặt bánh răng đồng bị mài cụt lên khăn trải bàn trắng cạnh đĩa đồng và ngọn nến; họ hàng áo đen nghiêng người nhìn.

**S02_B** (9s) — Dante nói chậm và lạnh, bàn tay đặt cạnh bánh răng trên bàn. Bác Sal vẫn mỉm cười hiền, không một thớ cơ nào trên mặt run.

**DANTE:** "Sal. Bánh răng này nằm trong ngăn kéo của Fortuna. Ai đã mài nó?"

**S02_C** (10s) — Bác Sal dang hai tay, giọng buồn như thể tiếc cho bà quản gia. Bà Carmela đang cầm bình nước, hai gã vest đen bước sát sau lưng, vai giật lên, mặt tái đi.

**SAL:** "Bánh răng cũ thì mòn thôi, thưa ngài. Ngày nào bà Carmela chẳng lau bụi cỗ máy đó. Ngài hỏi bà ta mà xem."

**S02_D** (7s) — Bà Carmela đặt bình nước xuống, hai tay run run chắp trước ngực, hai gã vest đen đứng sau lưng; nước mắt chảy mà giọng vẫn thẳng.

**CARMELA:** "Ba mươi năm nay tôi chỉ lau bụi thôi, thưa ngài. Tôi xin lấy vong linh mẹ ngài ra thề."

**S02_E** (9s) — Nina khép môi, mắt đen không rời bàn tay đeo nhẫn bạc của Sal đặt trên bàn.

**NINA (VO):** "Hắn cười như người đã thắng. Bánh răng thì thay được. Tôi cần thứ hắn không thay được."

**[LỰA CHỌN 9]**
* **9A (Đòi thử chiếc nhẫn bằng lửa, trước mặt cả họ)** → `S04_BROADCAST` *(cần cờ GREEN_CLOTH_FOUND: đi 2A)* · khi bị khóa: Cần có tấm khăn nhung xanh của Sal trong tay trước
* **9B (Xin Dante đóng cỗ máy Fortuna và đốt hết giấy nợ ngay tối nay, không đổ máu)** → `END_REDEEM` *(cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước
* **9C (Nhận chuyến phà đêm nay, bỏ lại cái bàn này)** → `END_BITTERSWEET`

### S06_BOSS_SHOWDOWN · Chiếc nhẫn trên ngón tay Sal · 50s

*Dante bắt Sal đeo nhẫn: Từ `S04_BROADCAST`*

> Dante nói anh đã uống ly rượu của Sal để xem mặt hắn, rồi cầm chiếc nhẫn bằng khăn ăn và bảo Sal tự ban phước cho mình: hai gã của Dante ghim bàn tay Sal xuống khăn trải bàn, mũi nhẫn chạm vào đầu ngón tay hắn. Sal hét lên rằng phải mất ba Chủ nhật; Nina hỏi ba Chủ nhật để làm gì, vì chưa ai nói tới độc mà sao hắn biết nó mất bao lâu, rồi nói ngày thứ ba mươi vợ của Don nhận chìa khóa két sắt gia tộc. Sal gầm lên rằng két rỗng từ lúc cha Dante mất, vùng khỏi hai gã lao ra cửa kính; ngoài cổng là ba người phụ nữ áo đen.

**S06_BOSS_SHOWDOWN_A** (9s) — Dante bên trái đứng ở đầu bàn, giữ chiếc nhẫn trong khăn ăn trắng; Sal bên phải ngồi cứng đờ trên ghế, hai gã vest đen đứng ngay sau lưng ghế hắn. Cận bàn tay phải đeo nhẫn bạc của Sal bị hai cẳng tay áo đen ghim phẳng xuống khăn lanh, các ngón xòe ra và run.

**DANTE:** "Khăn của ông. Ngọn lửa xanh của ông. Giờ tự ban phước cho mình đi. Đeo vào."

**S06_BOSS_SHOWDOWN_B** (7s) — Cận chiếc nhẫn vàng trong khăn ăn chạm vào đầu ngón áp út đang run của Sal trên khăn lanh; lớp phủ xanh mỏng lộ ra ở mặt trong. Mồ hôi chảy dọc thái dương Sal, cặp kính tuột xuống sống mũi, mắt dán vào chiếc nhẫn ngoài khung. Nina khép môi, mắt đen không chớp, ngọn nến phản chiếu trong đồng tử.

**S06_BOSS_SHOWDOWN_C** (6s) — Sal đang gào thì cắn môi im bặt giữa chừng, mắt giãn ra khi nhận ra mình vừa nói gì.

**SAL:** "Cất nó đi! Phải mất ba Chủ nhật thì nó mới--"

**S06_BOSS_SHOWDOWN_D** (11s) — Nina nói rất khẽ, mắt không rời Sal, má còn ánh sáng xanh của ngọn lửa trước. Cả bàn họ hàng và Dante im phăng phắc nhìn về phía Sal.

**NINA:** "Ba Chủ nhật để làm gì, bác Sal? Có ai nói tới độc đâu. Sao bác biết nó mất bao lâu?"

**S06_BOSS_SHOWDOWN_E** (8s) — Nina bên trái nói tiếp, Dante bên phải từ từ quay mặt về phía Sal, gương mặt đóng băng.

**NINA:** "Ngày thứ ba mươi, vợ của Don nhận chìa khóa két sắt. Bác không thể để ai sống tới ngày đó."

**S06_BOSS_SHOWDOWN_F** (9s) — Sal gào lên, mặt đỏ gay, hai tay vẫn bị ghim. Sal giằng khỏi hai gã, lao về phía cửa kính cao; hai gã túm vạt áo kéo hắn lại; ngoài kính, ba người phụ nữ áo đen đứng bất động ở cổng sắt trong mưa.

**SAL:** "Tiền mặt hết từ lâu rồi! Trong két giờ chỉ toàn giấy nợ thôi!"

**[LỰA CHỌN 10]**
* **10A (Giao Sal cho ba bà mẹ đang đứng ngoài cổng)** → `END_TRUE_SUPREME`
* **10B (Bước vào giữa Dante và Sal đang bị ghim tay: lấy chìa khóa của hắn rồi đuổi hắn đi)** → `END_REDEEM` *(cần cờ FORTUNA_GEAR_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần tìm ra bánh răng mài cụt giấu trong ngăn kéo dưới khay xu của Fortuna trước

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · BAD ENDING (KARMA) – Đưa tay cho Sal *(Karma)*

Nina tháo nhẫn đặt lên đĩa đồng rồi đưa bàn tay trần cho Sal ban phước như ba cô dâu trước; hắn rút tấm khăn nhung xanh lau mặt trong chiếc nhẫn rồi đeo lại. Ngày thứ hai mươi sáu, một đường xanh ngọc loang quanh ngón tay cô. Ngày thứ hai mươi chín cô không nhấc nổi chiếc nĩa; Dante quỳ cạnh ghế gọi cô tỉnh lại. Dưới tầng hầm, bàn tay đeo nhẫn bạc của Sal kéo cần gạt lần nữa và một đồng xu bakelite đen mới rơi xuống khay.

**END_KARMA_A** (7s) — Nina bên trái đặt nhẫn lên đĩa trong tay Sal rồi đưa bàn tay trần ra, khép môi; Sal bên phải nắm lấy bằng hai tay, hai gã vest đen đứng sau ghế cô. Cận tấm khăn nhung có vệt xanh lau mặt trong chiếc nhẫn vàng giữ trong những ngón tay đeo nhẫn bạc của Sal trên đĩa đồng; một lớp sáp xanh bóng loáng đọng lại.

**END_KARMA_B** (10s) — Cận ngón áp út nhợt nhạt có một đường xanh ngọc mảnh in vào da bên dưới chiếc nhẫn vàng nặng. Nina trong váy đen ngồi ở cuối bàn ăn dài thắp nến, mặt xanh xao hõm má, tay run quanh ly nước.

**NINA (VO):** "Ngày thứ hai mươi sáu. Một vệt xanh siết quanh ngón tay tôi. Lễ ban phước Chủ nhật của Sal chính là từng lớp thuốc độc mới. Vậy mà tôi lại nghi cho chiếc nhẫn vàng."

**END_KARMA_C** (9s) — Dante quỳ cạnh ghế của Nina, nắm bàn tay lạnh của cô, giọng vỡ ra lần đầu tiên. Cận bàn tay Nina trượt khỏi tay anh, ngón áp út có đường xanh ngọc quanh chiếc nhẫn vàng.

**DANTE:** "Nina. Tỉnh lại. Nhìn tôi đây. Làm ơn."

**END_KARMA_D** (13s) — Biệt thự tối đèn nhìn từ ngoài vườn mưa: chỉ một ô cửa sổ tầng hai còn sáng. Cận bàn tay đeo nhẫn bạc kéo cần gạt; ba cuộn khựng lại trên ba chiếc nhẫn vàng và một đồng xu bakelite đen mang tên MARIA rơi xuống khay.

**NINA (VO):** "Ba cô gái đã đưa tay cho Sal. Tôi là người thứ tư. Lẽ ra tôi phải nhìn cỗ máy."

*Sau kết cục: [⏪ Quay lại] Về tầng hầm: nhìn kỹ cỗ máy trước khi đưa tay → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Chuyến phà đêm *(Bittersweet)*

Nina tháo nhẫn đặt lên đĩa đồng cạnh tờ giấy xóa nợ Dante vừa ký. Anh nói cô bỏ đi mà còn sống và anh giữ lời cược: nợ của bố dượng xóa, chuyến phà đêm rời bến sau mười phút, và cô đừng quay lại. Cô sống sót, nhưng cỗ máy Fortuna vẫn quay: một đồng xu bakelite đen mới rơi xuống khay mang tên một cô gái khác.

**END_BITTERSWEET_A** (6s) — Nina bên trái tháo chiếc nhẫn vàng khỏi ngón tay, đặt lên đĩa đồng trên khăn lanh trắng; Dante bên phải giữ cây bút máy phía trên tờ giấy xóa nợ chưa ký đặt bên cạnh. Cận tờ giấy xóa nợ có con dấu sáp đen và chữ ký đen đậm của Dante.

**END_BITTERSWEET_B** (10s) — Dante nói đều đều, mắt không rời cô, giọng thấp hơn mọi lần.

**DANTE:** "Cô rời khỏi bàn của hắn mà vẫn sống. Lên chuyến phà đêm đi. Món nợ của bố dượng cô xóa sạch rồi."

**END_BITTERSWEET_C** (9s) — Nina trong váy đen một mình bước trên bến gỗ ướt về phía chiếc phà sáng đèn, dây neo đã được tháo, mưa rơi, cô không ngoái lại. Bác Sal đứng sau ô cửa kính nhìn theo chiếc phà, mỉm cười hiền như chưa có chuyện gì.

**NINA (VO):** "Tôi giữ được mạng. Cỗ máy Fortuna vẫn quay. Nhưng cô gái tiếp theo sẽ không may mắn như tôi đâu."

**END_BITTERSWEET_D** (11s) — Cận ba cuộn máy Fortuna khựng lại lần nữa trên ba chiếc nhẫn vàng, đèn chớp. Cận một đồng xu bakelite đen khắc tên MARIA rơi xuống khay xu đồng, lăn và nằm yên.

*Sau kết cục: [⏪ Quay lại] Về tầng hầm, nhìn kỹ cỗ máy Fortuna → `S01_INSPECT` · [⏪ Quay lại] Về tấm khăn xanh trong góc thay đồ → `S01_CLUE_HUB` · [⏪ Quay lại] Về bàn ăn: thử chiếc nhẫn bằng lửa → `S04_BROADCAST` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Rút điện Fortuna *(Redemption)*

Dante nói anh không chứng minh được vụ giết người nhưng giấy nợ nằm trong két và Sal đeo chìa khóa; hai người của anh đứng sát sau ghế Sal nên hắn trao chìa khóa đồng, Dante đặt nó lên đĩa đồng, rồi đưa xấp giấy xóa nợ của bốn mươi gia đình lấy từ két vào ngọn nến ban phước: giấy cháy, các cô con gái nhà nợ được tự do. Sal đứng đó với cổ trống không, bị hai người của Dante đưa ra bến mà không ai đụng đến hắn; ba người mẹ vẫn đứng chờ ngoài cổng và hắn phải đi ngang qua họ. Ở tầng hầm, Dante giật phăng dây điện của cỗ máy Fortuna khỏi ổ tường: đèn và các cuộn tắt hẳn.

**END_REDEEM_A** (11s) — Dante đứng ở đầu bàn dài, hai tay chống lên khăn lanh, giọng không lớn mà cả phòng nín thở. Sal chậm rãi nâng sợi dây có chiếc chìa khóa đồng qua đầu, hai gã vest đen đứng sát sau ghế, mắt trống rỗng sau cặp kính.

**DANTE:** "Máu không đưa họ về được. Giấy nợ chất đầy cái két đó, và ông đeo chìa khóa. Đặt xuống đây, Sal."

**END_REDEEM_B** (7s) — Cận chiếc chìa khóa đồng nhỏ rơi nhẹ xuống đĩa đồng trên khăn lanh trắng. Dante, dây chìa khóa còn quấn quanh cổ tay, cầm xấp giấy nợ lấy từ két, cột ruy băng đen, đưa góc giấy vào ngọn nến cho tới khi bén lửa. Cả họ hàng áo đen đứng cả dậy, im lặng nhìn xấp giấy cháy sáng ở giữa bàn.

**END_REDEEM_C** (6s) — Bà Carmela đứng sau bàn, nước mắt chảy dài trên những nếp nhăn quanh khóe mắt, bàn tay chắp lại.

**CARMELA:** "Bốn mươi gia đình, thưa ngài. Bốn mươi cô con gái, được tự do từ đêm nay."

**END_REDEEM_D** (9s) — Nina khép môi, nhìn theo ngoài khung, ánh lửa nến mờ dần trong mắt cô. Hai người đàn ông áo vest đen dẫn Sal, vai rũ xuống, đi dọc hành lang tối về phía cửa kính cao dẫn ra cổng sắt mà không ai chạm vào hắn.

**NINA (VO):** "Tôi xin đừng đổ máu. Ba người mẹ vẫn đứng chờ ở cổng, và hắn phải đi ngang qua họ."

**END_REDEEM_E** (11s) — Cận bàn tay giật phăng sợi dây điện đen của cỗ máy khỏi ổ tường; đèn vàng và ba cuộn tắt ngấm. Trong phòng ăn trống yên tĩnh: chiếc nhẫn vàng nằm trên đĩa đồng, Dante bên phải úp một chiếc nắp đồng lên nó trong lúc Nina bên trái đứng nhìn.

*Sau kết cục: [⏪ Quay lại] Về góc thay đồ sau quầy bar, tìm tấm khăn xanh của Sal trước khi đòi chìa khóa → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Fortuna chìm xuống cảng *(True)*

Bình minh, Dante cho người đưa ba bà mẹ của ba cô dâu đã chết từ cổng sắt vào, rồi mở cửa thép tầng hầm ra bến gỗ phía sau: họ đứng chờ, mỗi người ôm một khung ảnh. Dante bảo Sal tự đi ra với họ, không còi hú, không còng tay. Nina thả chiếc nhẫn vào khay xu rồi cỗ máy Fortuna bị đẩy khỏi bến xuống nước đen. Dante choàng áo khoác lên vai cô và quay mặt cô đi; trong túi áo, Nina tìm thấy hai đồng xu bakelite đen: NINA và DANTE, và nhớ ra nợ của bố dượng đã chết ngay đêm đó, và Dante đã cược cả tên mình vào ba mươi ngày của cô.

**END_TRUE_SUPREME_A** (7s) — Bình minh xám: Dante đẩy cửa thép của tầng hầm mở ra bến gỗ; người của anh đã đưa ba người phụ nữ áo đen từ cổng sắt vào, họ đứng chờ trên ván bến. Cận ba khung ảnh cô gái trẻ mặc voan cưới trong tay găng đen của ba người phụ nữ.

**END_TRUE_SUPREME_B** (10s) — Dante đứng ở cửa thép, ánh sáng xám sau lưng, giọng không một chút giận dữ. Cận chiếc chìa khóa đồng nhỏ tuột khỏi những ngón tay run của Sal xuống ván bến.

**DANTE:** "Ba bà mẹ đang đợi trên bến tàu của tôi đấy, Sal. Tự bước ra gặp họ đi. Một mình. Ngay bây giờ."

**END_TRUE_SUPREME_C** (7s) — Sal bước một mình ra bến gỗ, đi chậm dần rồi đứng lại cách ba người phụ nữ vài bước. Ba người phụ nữ áo đen cùng bước lên một bước, khép thành nửa vòng tròn, mắt không chớp. Dante bên trái nhẹ nhàng xoay vai Nina bên phải quay khỏi bến; áo khoác đen của anh đã choàng trên vai cô.

**END_TRUE_SUPREME_D** (9s) — Cận bàn tay trần của Nina mở ra phía trên khay xu đồng của cỗ máy đang nghiêng trên xe đẩy ở mép bến, để chiếc nhẫn vàng rơi khỏi lòng bàn tay vào khay. Hai gã của Dante đẩy cỗ máy Fortuna tắt đèn tới mép bến; nó nghiêng khỏi khung hình, chỉ còn cột bọt trắng bắn lên từ nước đen bên dưới.

**NINA (VO):** "Không còi hú. Không còng tay. Cảng nuốt cỗ máy Fortuna, còn các bà mẹ lo phần còn lại."

**END_TRUE_SUPREME_E** (11s) — Nina khoác áo khoác đen của Dante trong ánh bình minh, khép môi, rút hai đồng xu bakelite đen nhỏ ra khỏi túi áo, mắt mở to. Cận hai đồng xu bakelite đen khắc chữ NINA và DANTE nằm cạnh nhau trong lòng bàn tay.

**NINA (VO):** "Món nợ của bố dượng tôi coi như xóa từ đêm đó. Trong túi áo anh có hai đồng xu: NINA và DANTE. Anh đã đặt chính tên mình cược cho ba mươi ngày của tôi."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

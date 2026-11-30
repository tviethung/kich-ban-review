# KỊCH BẢN PHÂN NHÁNH — CELL BLOCK NINE: BỮA SÁNG ĐẦU TIÊN Ở KHU CHÍN VÀ CHUYẾN XE THỨ SÁU

> Bản kịch bản game `GM33` (`kich-ban-game/33_cell_block_nine`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *CELL BLOCK NINE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Nhà tù nữ, gài tội, điều tra mực dò vết, lột xác giữa căng tin · Mỹ · Nhà tù nữ bang Texas · Gài tội, đường dây thuốc và chuyến xe thứ Sáu

**Cơ chế:** kịch bản game GM33 · 10 cảnh, 7 kết cục, 10 lựa chọn · 2 cờ: `foil_date_found`, `uv_trail_found` · 1 lượt chơi 152–511s (trung vị 305.5s)

**Cấu trúc:** Quỳ trước bà trùm căng tin để sống qua hôm nay, hay lần ra dấu vết của vỉ thuốc rơi dưới chân trước khi chuyến xe thứ Sáu chôn cô ở Khu Z?

> Dana Reyes, 33 tuổi, từng là dược sĩ trưởng của bệnh viện St. Anne's, ngồi tù 7 năm vì tội trộm fentanyl mà cô không làm. Bữa sáng đầu tiên ở Khu Chín, Roz Kincaid, bà trùm căng tin, đạp bật khay của cô và dọa chuyến xe thứ Sáu sẽ đưa cô sang Khu Z, nơi chưa ai quay về. Một vỉ thuốc xanh viền vàng tuột khỏi túi áo Roz và trượt tới mũi giày Dana: đóng gói ngày 3 tháng 11, sau ngày cô bị bắt, và có mực dò vết chính cô từng thiết kế. Cô có tới một giờ rưỡi, lúc Noelle, bạn thân và đồng nghiệp y tá của cô, tới thăm, để vạch trần kẻ gài tội trước khi bị chuyển đi.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `foil_date_found` | Cần đọc ngày đóng gói trên vỉ thuốc rơi dưới chân trước |
| `uv_trail_found` | Cần cùng bà Pearl lần theo vết tím ở cửa kho trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Chiếc khay bị đạp bật"]
    S01 --> C1{"LỰA CHỌN 1: Chiếc khay bị đạp bật"}
    C1 -->|"1A · Đè giày lên vỉ thuốc, chờ không ai nhìn thì nhặt (đặt cờ FOIL_DATE_FOUND)"| S01_INSPECT
    C1 -->|"1B · Vẫn không quỳ, chịu bất cứ trò gì Roz bày ra"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Ngày đóng gói sau ngày bị bắt"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Ngày đóng gói sau ngày bị bắt"}
    C2 -->|"2A · Đi theo bà Pearl tới cửa kho sau bếp (đặt cờ UV_TRAIL_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Ra bàn Roz lúc ăn trưa, vỉ thuốc giấu trong tất"| S03
    S01_TAUNT["S01_TAUNT · Bốn mươi bước với khay cháo nóng"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Bốn mươi bước với khay cháo nóng"}
    C3 -->|"3A · Nắm chặt vỉ thuốc, lẻn ra sau cột bê tông để đọc (đặt cờ FOIL_DATE_FOUND)"| S01_INSPECT
    C3 -->|"3B · Bỏ vỉ thuốc lại, để đàn em Roz lôi vào khu rửa bát"| S01_PRESSURE
    C3 -->|"3C · Đi tới bàn Roz, cháo còn nhỏ giọt trên người"| S03
    S01_CLUE_HUB["S01_CLUE_HUB · Chiếc áo len ở cửa kho"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Chiếc áo len ở cửa kho"}
    C4 -->|"4A · Giấu áo len và vỉ thuốc, chờ giờ điểm danh buổi trưa (cần cờ FOIL_DATE_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02
    C4 -->|"4B · Áo len giấu trong áo tù, vỉ thuốc trong tất: ra bàn Roz lúc ăn trưa"| S03
    S03["S03 · Bàn xử án giờ ăn trưa"]
    S03 --> C5{"LỰA CHỌN 5: Bàn xử án giờ ăn trưa"}
    C5 -->|"5A · Cầm bút, ký đơn tự nguyện chuyển Khu Z (khi CHƯA có cờ FOIL_DATE_FOUND (1A / 3A / 6B))"| END_KARMA
    C5 -->|"5B · Tát thẳng vào mặt Roz"| END_SOLITARY
    C5 -->|"5C · Đẩy tờ đơn lại, ra cửa sổ phát cơm chỗ bà Pearl (cần cờ FOIL_DATE_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02
    S01_PRESSURE["S01_PRESSURE · Hơi nước khu rửa bát"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Hơi nước khu rửa bát"}
    C6 -->|"6A · Đi thẳng ra bàn của Roz, ngẩng cao đầu"| S03
    C6 -->|"6B · Lẻn ra cửa sau, quay lại chân ghế băng lấy vỉ thuốc (đặt cờ FOIL_DATE_FOUND)"| S01_INSPECT
    S02["S02 · Sáu năm im lặng"]
    S02 --> C7{"LỰA CHỌN 7: Sáu năm im lặng"}
    C7 -->|"7A · Trả áo len lại bàn Roz lúc điểm danh (cần cờ UV_TRAIL_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · Mượn đèn bà Pearl, soi tay Roz trước giờ điểm danh (cần cờ FOIL_DATE_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C7 -->|"7C · Đưa vỉ thuốc cho Đại úy ở cửa, cúi đầu im lặng"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Cái tát tím giờ điểm danh"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Cái tát tím giờ điểm danh"}
    C8 -->|"8A · Lao theo tên trung sĩ vào khu rửa bát"| S05_SCUFFLE
    C8 -->|"8B · Đưa vỉ thuốc cho Đại úy, xin sang Khu An Toàn"| END_ANNEX_LATE
    S05_SCUFFLE["S05_SCUFFLE · Nước tẩy trong khu rửa bát"]
    S05_SCUFFLE --> C9{"LỰA CHỌN 9: Nước tẩy trong khu rửa bát"}
    C9 -->|"9A · Theo Đại úy tới phòng thăm gặp lúc một rưỡi"| S06_BOSS_SHOWDOWN
    C9 -->|"9B · Đưa vỉ thuốc cho Đại úy, xin chuyển sang Khu An Toàn"| END_ANNEX_LATE
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Tắt đèn trong phòng thăm gặp"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Tắt đèn trong phòng thăm gặp"}
    C10 -->|"10A · Mở cửa cho Đại úy bước vào"| END_TRUE_SUPREME
    C10 -->|"10B · Bật đèn lên. Để Noelle đi, đổi lấy lời thề vì Pia"| END_LILY
    END_KARMA(["BAD ENDING (KARMA) · Chữ ký trên chuyến xe"])
    END_SOLITARY(["SPECIAL ENDING · Cái tát đầu tiên"])
    END_REDEEM(["REDEMPTION ENDING · Bàn tay của bà trùm"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Khu An Toàn, sự thật chưa xong"])
    END_ANNEX_LATE(["BITTERSWEET ENDING · Roz sáng tay, tên tôi vẫn trên xe"])
    END_TRUE_SUPREME(["TRUE ENDING · Dấu tay không rửa được"])
    END_LILY(["SPECIAL ENDING · Lời thề vì Pia"])
```

### Tuyến nhân vật
* **Dana:** Dược sĩ trưởng bị gài tội trộm thuốc, tù nhân mới ở Khu Chín / Nữ chính
* **Roz:** Bà trùm căng tin Khu Chín, đứng đầu đường dây thuốc và tiền cống nạp
* **Pearl:** Bà tù chung thân cầm đèn UV ở cửa sổ phát cơm, im lặng sáu năm
* **Noelle:** Bạn thân và đồng nghiệp y tá của Dana, đang nuôi con cô, người đứng sau vụ gài tội

**Chủ đề:** Người bị cho là yếu nhất lại là người duy nhất đọc được dấu vết của chính cái bẫy

---

### S01 · Chiếc khay bị đạp bật · 54s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Bữa sáng đầu tiên của Dana ở Khu Chín: Roz đạp bật khay của cô giữa căng tin và dọa chuyến xe thứ Sáu sẽ đưa cô sang Khu Z, nơi chưa ai về, vỗ tờ đơn hồng Khu Z vào xương quai xanh cô và dọa lúc một giờ chiều trung sĩ sẽ tìm thấy một món quà gài trong giường cô. Dana đáp thành tiếng: hôm nay thì không. Khi Roz móc ngón cái vào vest, một vỉ thuốc xanh viền vàng tuột khỏi túi mà bà ta không hay, trượt tới mũi giày Dana. Loa gọi tên cô: một giờ rưỡi có người thăm, Noelle, bạn thân và đồng nghiệp y tá của cô.

**S01_A** (8s) — Mũi ủng đen hất bật chiếc khay thép khỏi hai tay Dana, cháo yến mạch xám văng tung tóe; Roz cúi sát phía trên, chỉ lộ nửa dưới mặt với răng cửa vàng lóe lên, nói câu đe dọa thật thấp và phẳng ngay khi khay bay lên. Dana giật lùi, hai tay trống không vấy cháo yến mạch, môi khép, mắt mở to nhìn lên Roz ngoài khung.

**ROZ:** "Quỳ xuống, gà mới. Không thì chuyến xe thứ Sáu chở mày đi. Khu Z chưa ai về."

**S01_B** (7s) — Toàn cảnh căng tin giờ ăn sáng: Dana đứng một mình giữa lối đi, khay lật úp dưới chân; Roz đứng sát trước mặt, sáu đàn em xòe ra sau lưng bà ta, còn tên trung sĩ bụng phệ dựa tường phía xa, ngước nhìn ống nước trên trần. Dana đứng im, hai tay trống mở ra hai bên, nhìn xuống chiếc khay lật úp và đống cháo đổ trên sàn.

**DANA (VO):** "Thứ Năm, bảy giờ sáng. Ngày đầu tiên của án bảy năm tù vì lô fentanyl tôi chưa từng đụng tới."

**S01_C** (11s) — Roz tiến sát ngực vào ngực Dana, rút một tờ đơn hồng khỏi vest vỗ vào xương quai xanh cô rồi nhét lại, nói thấp và cứng; Dana ngẩng cằm, chân đóng xuống sàn. Dana khép môi, quai hàm cứng lại, đứng thẳng lưng nhìn lên Roz ngoài khung; hai đầu gối cô thẳng đơ, giày vải trắng bám chặt sàn.

**ROZ:** "Thứ Năm là luật của tao. Khay cơm. Tiền bảo kê. Và cả mày. Quỳ xuống, không thì một giờ chiều gã trung sĩ sẽ moi ra 'món quà' gài dưới nệm mày đấy."

**S01_G** (5s) — Dana ngẩng cằm, mắt nhìn thẳng lên Roz ngoài khung, nói thấp và phẳng.

**DANA:** "Hôm nay thì không, Roz."

**S01_D** (6s) — Quai hàm Roz siết lại trước câu của Dana, rồi bà ta móc ngón cái vào vest và quay nửa người đi; một vỉ thuốc nhôm sáu viên tuột khỏi túi vest mà bà ta không hay. Sát mặt sàn: vỉ thuốc nhôm sáu viên trượt qua vũng cháo và dừng sát mũi giày vải trắng của Dana.

**S01_E** (7s) — Cận tờ đơn hồng thò nửa ra khỏi túi vest xanh sẫm của Roz, hai ngón tay dày vỗ nhẹ lên nó một lần. Dana nhích mũi giày đè lên vỉ thuốc, mắt vẫn nhìn lên Roz; sau cửa sổ phát cơm, bà lão đeo kính dừng cái muôi trên nồi, nhìn xuống sàn.

**DANA (VO):** "Roz cất sẵn một tờ đơn hồng chuyển Khu Z trong vest. Một chữ ký là tôi biến mất."

**S01_F** (10s) — Cận chiếc loa kim loại móp treo cao trên tường block be, màng loa rung lên khi một giọng loa phẳng đọc số tù và người đến thăm vang xuống căng tin. Dana khép môi, ngẩng đầu về phía tiếng loa, một tia hy vọng lướt qua mặt cô giữa tiếng cười của đám đàn em Roz.

**DANA (VO):** "Phạm nhân 4471. Khách thăm lúc một rưỡi: Noelle, cô bạn y tá ở St. Anne's, mẹ đỡ đầu của Pia, đang giữ quyền nuôi con bé."

**[LỰA CHỌN 1]**
* **1A (Đè giày lên vỉ thuốc, chờ không ai nhìn thì nhặt)** → `S01_INSPECT` *(đặt cờ FOIL_DATE_FOUND)*
* **1B (Vẫn không quỳ, chịu bất cứ trò gì Roz bày ra)** → `S01_TAUNT`

### S01_INSPECT · Ngày đóng gói sau ngày bị bắt · 40s

*Đọc vỉ thuốc: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Dana lẻn ra sau cột bê tông cuối căng tin, cầm vỉ thuốc qua ống tay áo cam để đọc: bệnh viện St. Anne's, đóng gói ngày 3 tháng 11, lô 77, mép niêm phong ánh vàng. Cô bị bắt ngày 2 tháng 10, và chính cô chọn loại nhôm có mực dò vết vô hình này cho lô thử nghiệm, và chỉ cô cùng Noelle từng ký nhận lô đó. Kẻ trộm chưa hề dừng tay, còn Roz đang bắt cả bọn đàn em bò dưới sàn tìm hàng rơi; bà Pearl hất đổ xô nước lau nhà chặn đường chúng.

**S01_INSPECT_A** (6s) — Máy lướt theo Dana lùi ra sau cột bê tông cuối căng tin, khuất tầm mắt bàn Roz, bàn tay bọc trong ống tay áo cam nắm chặt vỉ thuốc. Cận vỉ nhôm đặt phẳng dưới đèn huỳnh quang: dòng chữ in đen 'PKD NOV 03  LOT 77', mép niêm phong ánh vàng nhạt.

**S01_INSPECT_B** (8s) — Dana khép môi, nhẩm ngày trên đầu ngón tay, lông mày dần nhíu lại. Cận dòng PKD NOV 03 dưới ngón cái đang run, bọc trong ống tay áo cam.

**DANA (VO):** "Vỉ thuốc viền vàng của St. Anne's. Đóng gói ngày 3 tháng 11. Tôi bị nhốt từ ngày 2 tháng 10. Kẻ đó chưa dừng lại."

**S01_INSPECT_C** (11s) — Dana miết ngón cái, bọc trong ống tay áo cam, lên mép niêm phong ánh vàng của vỉ thuốc, mắt nheo lại nhận ra. Hồi tưởng xám màu: Dana một mình trong áo blouse trắng ở bàn bào chế bệnh viện, nạp cuộn nhôm viền vàng vào máy hàn vỉ, bình tĩnh và chính xác.

**DANA (VO):** "Mép niêm phong ánh vàng. Lô thử nghiệm của tôi, mực dò vết dính lên da cả tuần. Chỉ hai người ký nhận lô này: tôi và Noelle."

**S01_INSPECT_D** (7s) — Roz đập bàn thép, chỉ xuống sàn; sáu đàn em quỳ xuống bò giữa các dãy ghế băng, dò từng tấc bê tông. Dana khép môi, nhét vỉ thuốc, vẫn cầm qua ống tay áo, vào lớp bo chun của chiếc tất trắng dưới ống quần, mắt liếc về phía đám người đang bò.

**ROZ:** "Có đứa làm rơi hàng! Kiểm tra mặt sàn ngay!"

**S01_INSPECT_E** (8s) — Bà Pearl đẩy xô lau nhà vàng vào lối đám đàn em đang bò rồi hất đổ; một đợt nước xám quét qua dưới bàn tay và đầu gối chúng. Sau cặp kính tròn dán băng, đôi mắt nhạt của bà Pearl chạm mắt Dana qua căng tin rồi hất cằm một cái thật nhỏ về phía cánh cửa thép sau bếp.

**[LỰA CHỌN 2]**
* **2A (Đi theo bà Pearl tới cửa kho sau bếp)** → `S01_CLUE_HUB` *(đặt cờ UV_TRAIL_FOUND)*
* **2B (Ra bàn Roz lúc ăn trưa, vỉ thuốc giấu trong tất)** → `S03`

### S01_TAUNT · Bốn mươi bước với khay cháo nóng · 40s

*Không chịu quỳ: Từ `S01`*

> Dana không quỳ. Roz đổi trò: bắt cô bưng khay cháo nóng đầy ắp qua bốn mươi bước giữa các bàn thép, làm đổ một giọt là phải hứng hết. Đám đàn em thò ủng ra ngáng đường nhưng đôi tay từng bưng khay ống thuốc lúc ba giờ sáng của Dana không run. Roz tự tay dốc cả khay lên người cô rồi ra lệnh quỳ xuống lau; trong lúc quỳ, vỉ thuốc nhôm bị ủng đàn em đá trượt vào chân ghế băng cạnh bàn Roz; bàn tay Dana, trong ống tay áo, dừng ngay bên cạnh nó.

**S01_TAUNT_A** (11s) — Roz khoanh tay trước ngực, cười chậm rãi để lộ chiếc răng vàng, ra lệnh. Dana nhận khay thép đầy ắp cháo yến mạch bốc khói từ khay đỡ, hai cổ tay vững, môi khép.

**ROZ:** "Không chịu quỳ hả? Bưng bữa sáng cho tao. Bốn mươi bước. Đổ một giọt là mày hứng hết."

**S01_TAUNT_B** (8s) — Máy theo Dana bước dọc lối đi giữa các bàn thép, khay đầy ngang ngực; mấy chục người trong căng tin quay đầu nhìn. Cận chiếc ủng đen thò ra từ dưới ghế băng ngáng lối và hất vỉ thuốc nhôm trượt dọc bê tông tới chân ghế băng cạnh bàn Roz; đôi giày vải trắng của Dana bước vòng qua gọn gàng. Mắt Dana vững vàng phía trên mép khay; cháo rung sát miệng khay nhưng không đổ.

**S01_TAUNT_C** (7s) — Dana giữa lối đi, nói thấp và vững, khay nằm ngang tuyệt đối trên hai tay.

**DANA:** "Mười năm bưng ống thuốc lúc ba giờ sáng. Bốn mươi bước có là gì."

**S01_TAUNT_D** (8s) — Roz bên phải tự tay nghiêng cả khay cháo nóng đổ ròng xuống ngực áo cam của Dana bên trái; Dana nhắm mắt, quai hàm khóa cứng. Dana quỳ lau cháo trên sàn bằng chiếc giẻ xám cạnh chân ghế băng; bàn tay còn lại, ống tay áo trùm kín ngón, đặt sát bên vỉ thuốc nhôm kẹt vào chân ghế, chưa chạm vào, mắt cúi xuống.

**ROZ:** "Nhìn kìa. Con ma mới hậu đậu quá nhỉ. Quỳ xuống mà lau sạch đi."

**S01_TAUNT_E** (6s) — Cận bàn tay trong ống tay áo cam xòe ngón lơ lửng trên vỉ thuốc viền vàng áp sát chân ghế băng, chưa chạm.

**DANA (VO):** "Rốt cuộc tôi vẫn phải quỳ. Và ngay chân ghế băng: vỉ thuốc viền vàng."

**[LỰA CHỌN 3]**
* **3A (Nắm chặt vỉ thuốc, lẻn ra sau cột bê tông để đọc)** → `S01_INSPECT` *(đặt cờ FOIL_DATE_FOUND)*
* **3B (Bỏ vỉ thuốc lại, để đàn em Roz lôi vào khu rửa bát)** → `S01_PRESSURE`
* **3C (Đi tới bàn Roz, cháo còn nhỏ giọt trên người)** → `S03`

### S01_CLUE_HUB · Chiếc áo len ở cửa kho · 57s

*Truy dấu vết tím ở cửa kho: Từ `S01_INSPECT`*

> Sau cửa kho, bà Pearl bật đèn UV kiểm tra dấu suất ăn: ô tem trên cổ tay Dana sáng tím, mép vàng của vỉ thuốc để lại vệt tím trên cổ tay áo cam bọc ngoài tay cô, còn ngón tay trần của cô vẫn tối. Sổ bà Pearl ghi: bưu kiện thứ Năm đi qua cửa này. Trong xe giặt có hộp bưu kiện đề REYES 4471 dán sao hồng của Pia, và một chiếc áo len xanh bạc hà, gấu áo gỡ ra chỉ có một dấu bàn tay tím lớn, cổ áo khâu một mác vải trắng. Chùm chìa khóa leng keng ngoài hành lang: bà Pearl tắt đèn, Dana chui xuống xe giặt dưới đống vải khi tên trung sĩ dừng ở cửa kho; chùm chìa khóa của gã lọt vào khung với vệt tím mờ trên mép chìa, còn bà Pearl đứng chắn ngưỡng cửa cho tới khi gã bỏ đi. Dana đọc tấm thiệp của Noelle, bạn thân và đồng nghiệp của cô, rồi nhớ ngày 30 tháng 9 Noelle mượn thẻ nhân viên của cô. Cô nhận ra đây chính là món quà Roz hứa gài vào giường cô lúc một giờ chiều, và quyết định trả nó lại bàn Roz lúc điểm danh.

**S01_CLUE_HUB_A** (7s) — Bà Pearl bật đèn UV trong bóng tối cửa kho: chùm sáng tím quét qua hai gương mặt, và ô tem dấu suất ăn nhỏ ở cổ tay trong của Dana sáng lên một hình vuông tím. Cận bàn tay Dana trong ống tay áo cam dưới chùm tím: mép vàng của vỉ thuốc bừng sáng tím, vệt tím loang trên cổ tay áo cam bọc ngoài bàn tay, còn đầu ngón tay trần của cô vẫn tối.

**S01_CLUE_HUB_B** (9s) — Cận trang sổ lò xo với dòng chữ bút chì in hoa: PARCELS: THURSDAY. Dana bên trái và bà Pearl bên phải bên chiếc xe giặt xám chất đầy vải và hộp các tông; bà Pearl chỉ một ngón tay quặp vào xe, mắt Dana nhìn theo.

**DANA (VO):** "Mực dò vết phát sáng và bám chặt vào mọi thứ nó chạm phải. Sổ bà Pearl ghi: bưu kiện, thứ Năm, qua cửa kho này."

**S01_CLUE_HUB_C** (8s) — Bà Pearl nhấc từ đống vải ra một hộp bưu kiện nâu nhỏ dán ngôi sao hồng tròn trên nắp; Dana đọc nhãn địa chỉ; ở mép xe, một bàn tay đàn ông to đeo nhẫn vàng vừa rụt đi, cắt ngang cổ tay, không thấy mặt. Ngón tay Dana, bọc trong ống tay áo cam, gỡ đường chỉ gấu chiếc áo len xanh bạc hà dưới chùm tím; gấu áo trống trơn, chỉ còn một dấu bàn tay tím lớn in trên lớp lót. Cận cổ áo len lộn trái dưới chùm tím: một mác vải trắng khâu chỉ xanh, hai chữ bị nếp vải che mất, cạnh đó một vệt tím nhòe.

**S01_CLUE_HUB_F** (5s) — Bà Pearl bên phải bóp tắt công tắc đèn UV bằng ngón cái và nhét cây đèn xuống dưới tạp dề; Dana bên trái đứng khựng bên xe giặt, cả hai quay đầu về phía hành lang nơi một chùm chìa khóa lớn đang leng keng. Cận một chùm chìa khóa thép lớn đung đưa vào khung ở mép dưới ngưỡng cửa kho, leng keng.

**S01_CLUE_HUB_G** (7s) — Dana chui xuống đống vải xám trong xe giặt, chỉ còn đôi mắt thấp thoáng qua khe vải, nín thở. Bà Pearl bên trái đứng chắn khe cửa, lau chậm hai tay xuống tạp dề; tên trung sĩ bụng phệ bên phải dừng ủng ngoài ngưỡng cửa, chùm chìa khóa thép trong nắm tay hắn, hai chiếc chìa sáng tím mờ nơi một vệt tím mỏng rò ra từ dưới tạp dề bà. Mắt Dana qua khe vải, nhìn theo đôi ủng quay đi rồi xa dần, một đốm tím nhỏ mờ dần trong con ngươi.

**DANA (VO):** "Chìa khóa. Chùm chìa khóa đó cũng sáng."

**S01_CLUE_HUB_D** (12s) — Cận tấm thiệp trắng gấp đôi, nét chữ xanh nghiêng tròn: FOR MOMMY LOVE PIA XO N. Hồi tưởng xám màu: bàn tay sơn móng, ống tay áo khoác tím nhạt, nhấc chiếc thẻ nhân viên bệnh viện trên dây đeo xanh khỏi mặt quầy thép; không thấy mặt.

**DANA (VO):** "Hình dán ngôi sao của con gái tôi. Nét chữ Noelle trên tấm thiệp. Ngày 30 tháng 9, Noelle mượn thẻ nhân viên của tôi. Đúng đêm lô fentanyl biến mất."

**S01_CLUE_HUB_E** (9s) — Dana ngồi thụp ở cửa kho, kẹp chiếc áo len gấp dưới nách và kéo chiếc tất trắng lên che vỉ thuốc đã giấu sẵn ở cổ chân, mắt cứng lại, mặt khuất nửa trong bóng tối. Bà Pearl áp một ngón tay lên môi rồi gõ vào chiếc đồng hồ lồng lưới trên cửa kho: thời gian đang cạn.

**DANA (VO):** "Gửi REYES 4471. Chính là 'món quà' định gài vào giường tôi lúc một giờ chiều. Tôi sẽ trả nó về bàn Roz lúc điểm danh."

**[LỰA CHỌN 4]**
* **4A (Giấu áo len và vỉ thuốc, chờ giờ điểm danh buổi trưa)** → `S02` *(cần cờ FOIL_DATE_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc ngày đóng gói trên vỉ thuốc rơi dưới chân trước
* **4B (Áo len giấu trong áo tù, vỉ thuốc trong tất: ra bàn Roz lúc ăn trưa)** → `S03`

### S03 · Bàn xử án giờ ăn trưa · 35s

*Ra bàn xử của Roz: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_TAUNT`, `S01_PRESSURE`*

> 11 giờ 40, giờ ăn trưa. Roz ngồi trên chiếc đệm xốp ăn cắp ở bàn tròn cạnh cửa sổ chấn song, đàn em và tên trung sĩ vây quanh. Bà ta trượt qua mặt bàn thép tờ đơn hồng tự nguyện chuyển sang Khu Z, tờ bà ta đã vỗ vào ngực Dana lúc bữa sáng. Ký thì không ai động vào Dana nữa; không ký thì một giờ chiều trung sĩ tìm thấy món quà trong giường cô. Dana đứng trước tờ đơn, bàn tay run trên dòng ký.

**S03_A** (6s) — Toàn cảnh giờ ăn trưa: Roz bên phải ngồi như ngai trên đệm xốp ăn cắp ở bàn thép tròn cạnh cửa sổ chấn song, sáu đàn em quanh bà ta; Dana bên trái bước vào vòng trống; tên trung sĩ dựa tường cạnh khay đỡ phía sau. Cận chiếc đồng hồ lồng lưới trên tường: kim giờ gần sát số 12, kim phút chỉ số 8 (11 giờ 40).

**S03_B** (12s) — Dana bên trái đứng, Roz bên phải trượt tờ đơn màu hồng qua mặt bàn thép về phía cô, giọng phẳng và bình tĩnh, hơi nghiêng má về phía cô như chờ bị tát. Cận tờ đơn hồng trên mặt thép: dòng ký còn trống ở cuối, cây bút bi đặt ngang.

**ROZ:** "Ký đi, không ai đụng tới mày. Sáng nay có đứa đánh rơi hàng. Không ký thì một giờ chiều trung sĩ tìm thấy đồ gài dưới giường đấy."

**S03_C** (10s) — Dana khép môi nhìn tờ đơn, cằm run một nhịp rồi cô giữ cho thẳng lại.

**DANA (VO):** "Ký thì tôi bị đày sang Khu Z: cấm thăm nuôi, cấm kháng cáo. Không ký thì món đồ gài dưới giường sẽ bồi thêm cho tôi mười năm tù."

**S03_D** (7s) — Bàn tay Dana lơ lửng trên dòng ký của tờ đơn hồng, đầu bút run; mặt cô đủ trong khung, môi khép. Ngón cái tên trung sĩ bấm cây bút bi lách cách liên hồi, chùm chìa khóa thép ở thắt lưng khẽ leng keng.

**[LỰA CHỌN 5]**
* **5A (Cầm bút, ký đơn tự nguyện chuyển Khu Z)** → `END_KARMA` *(khi CHƯA có cờ FOIL_DATE_FOUND (1A / 3A / 6B))*
* **5B (Tát thẳng vào mặt Roz)** → `END_SOLITARY`
* **5C (Đẩy tờ đơn lại, ra cửa sổ phát cơm chỗ bà Pearl)** → `S02` *(cần cờ FOIL_DATE_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc ngày đóng gói trên vỉ thuốc rơi dưới chân trước

### S01_PRESSURE · Hơi nước khu rửa bát · 39s

*Roz kéo vào khu rửa bát: Từ `S01_TAUNT`*

> Hai đàn em lôi Dana vào khu rửa bát đầy hơi nước, tên trung sĩ bụng phệ đứng ngoài cửa nhìn trần nhà. Roz ép tay Dana tới gần vòi xịt hơi nóng và nói thẳng: hàng, bưu kiện và cả cô đều của bà ta; một giờ chiều trung sĩ khám giường cô và sẽ tìm thấy một món quà, thứ Sáu cô lên xe. Dana chỉ nói đúng một câu: chị làm rơi đồ rồi; Roz liếc xuống túi vest trống rồi ép mạnh hơn. Dana nhận ra phải có kẻ bên ngoài trả tiền cho tất cả.

**S01_PRESSURE_A** (6s) — Hai đàn em áo cam kéo Dana bằng hai khuỷu tay qua cánh cửa thép xoay vào khu rửa bát đầy hơi nước, gót giày cô trượt trên gạch ướt. Tên trung sĩ bụng phệ áo kaki dựa khung cửa, chùm chìa khóa thép lủng lẳng ở thắt lưng, ngước nhìn ống nước trên trần như không nghe thấy gì.

**S01_PRESSURE_B** (11s) — Trong hơi nước: Dana bên trái tựa vào bồn thép, Roz bên phải đè cẳng tay ngang xương quai xanh cô, nói thấp và sát. Mặt Dana ướt hơi nước, môi khép, mắt nhìn Roz ngoài khung không chớp.

**ROZ:** "Thuốc men, bưu kiện, tất cả qua tay tao. Một giờ chiều, trung sĩ sẽ lục ra 'quà' trong giường mày."

**S01_PRESSURE_E** (6s) — Dana bị ghì vào bồn thép, mắt ngang tầm Roz, nói thấp và đều; Roz bên phải liếc xuống túi vest trống rồi quay lại, quai hàm cứng lại, tay dày ép vòi hơi mạnh hơn.

**DANA:** "Chị làm rơi đồ rồi, Roz."

**S01_PRESSURE_C** (7s) — Cận đầu vòi xịt rít lên hơi nước nóng cạnh bồn thép. Roz bên phải ép cổ tay Dana bên trái tới gần luồng hơi rít của vòi xịt; cánh tay Dana cứng đơ, mặt không nao núng; cả hai gương mặt đều trong khung.

**S01_PRESSURE_D** (9s) — Dana đứng một mình bên bồn thép sau khi đám đàn em đi khỏi, xoa cổ tay đỏ ửng, môi khép, nhìn hơi nước bốc lên.

**DANA (VO):** "Một 'món quà' gài sẵn dưới giường. Một gã trung sĩ làm ngơ. Có kẻ bên ngoài đã chi tiền dàn xếp tất cả."

**[LỰA CHỌN 6]**
* **6A (Đi thẳng ra bàn của Roz, ngẩng cao đầu)** → `S03`
* **6B (Lẻn ra cửa sau, quay lại chân ghế băng lấy vỉ thuốc)** → `S01_INSPECT` *(đặt cờ FOIL_DATE_FOUND)*

### S02 · Sáu năm im lặng · 43s

*Bà Pearl lên tiếng: Từ `S01_CLUE_HUB`, `S03`*

> 11 giờ 55, năm phút trước giờ điểm danh trưa, Đại úy áo trắng đứng ở cửa căng tin. Ở cửa sổ phát cơm, bà Pearl đóng dấu suất ăn lên cổ tay Dana rồi liếc xuống chiếc tất giấu vỉ thuốc. Dana nhớ lại: Khu Z là không thăm, không thư, không kháng cáo, và ngay cả luật sư của cô cũng không biết về chuyến xe thứ Sáu; Đại úy có thể chuyển cô sang Khu An Toàn, nơi vẫn có thăm nuôi và thư. Lần đầu tiên sau sáu năm, bà lên tiếng: từ tháng Mười, thứ Năm nào tay đàn em Roz cũng sáng lên dưới đèn của bà mà chẳng ai hỏi. Dana giải thích mực dò vết cô thiết kế và cô chưa từng chạm vỉ thuốc bằng tay trần; bà Pearl hẹn: lúc điểm danh, hai tay úp phẳng lên mặt thép, đèn là của bà.

**S02_A** (9s) — Căng tin dồn vào hàng điểm danh buổi trưa: nữ tù áo cam xếp sau các bàn thép; ở cửa xa, Đại úy tóc muối tiêu áo sơ mi trắng cầm bìa kẹp giấy đứng nhìn. Ở cửa sổ phát cơm bằng thép không gỉ, bà Pearl bên phải đóng dấu cao su nhỏ lên mặt trong cổ tay Dana bên trái, rồi mắt bà hạ xuống chiếc tất của Dana và ở lại đó.

**DANA (VO):** "Mười một giờ năm lăm. Năm phút nữa điểm danh. Ngay cả luật sư của tôi cũng không biết có chuyến xe thứ Sáu."

**S02_B** (11s) — Sau cặp kính tròn dán băng, đôi môi bà Pearl hé ra như bản lề gỉ lần đầu sau sáu năm, giọng thấp và khàn.

**PEARL:** "Bà đóng dấu cổ tay sáu năm. Từ tháng Mười, thứ Năm nào tay đàn em Roz cũng sáng. Chẳng ai nhìn. Cháu là người đầu tiên."

**S02_C** (10s) — Dana bên trái nói nhanh và khẽ qua mặt quầy thép; bà Pearl bên phải lắng nghe, dây xám cuộn quanh các ngón tay. Cận cây đèn UV đen cuộn dây xám kẹp vào mặt quầy thép, tấm nhãn nhỏ trên cán ghi MEAL PASS CHECK.

**DANA:** "Mực dò vết. Cháu thiết kế ra nó. Chạm tay trần là dính cả tuần. Cháu chưa từng chạm vỉ thuốc đó bằng tay trần."

**S02_D** (7s) — Bà Pearl giơ cây đèn UV đen lên ngang ngực, sát bib tạp dề, mắt nhạt nhìn Dana, nói khẽ.

**PEARL:** "Điểm danh lúc trưa. Hai tay úp phẳng lên mặt thép. Đèn là của bà."

**S02_E** (6s) — Bàn tay tên trung sĩ đặt trên hộp cầu dao xám trên tường cạnh Đại úy, một ngón tay đặt lên cần gạt đen điều khiển đèn giờ điểm danh; chùm chìa khóa thép lớn lủng lẳng ở thắt lưng hắn. Đại úy tóc muối tiêu ở cửa căng tin xem đồng hồ đeo tay bằng thép, kim giây nhích về số 12; trên khung cửa cạnh ông, một tấm biển nhỏ in chữ ANNEX.

**DANA (VO):** "Khu An Toàn của Đại úy vẫn cho thăm nuôi và nhận thư. Khu Z thì chẳng giữ lại gì."

**[LỰA CHỌN 7]**
* **7A (Trả áo len lại bàn Roz lúc điểm danh)** → `S04_BROADCAST` *(cần cờ UV_TRAIL_FOUND: đi 2A)* · khi bị khóa: Cần cùng bà Pearl lần theo vết tím ở cửa kho trước
* **7B (Mượn đèn bà Pearl, soi tay Roz trước giờ điểm danh)** → `END_REDEEM` *(cần cờ FOIL_DATE_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc ngày đóng gói trên vỉ thuốc rơi dưới chân trước
* **7C (Đưa vỉ thuốc cho Đại úy ở cửa, cúi đầu im lặng)** → `END_BITTERSWEET`

### S04_BROADCAST · Cái tát tím giờ điểm danh · 49s

*Giờ điểm danh trưa: Từ `S02`*

> Đúng 12 giờ trung sĩ gạt cầu dao, nửa số đèn huỳnh quang tắt và mọi người đứng sau bàn thép, hai lòng bàn tay úp phẳng cho giờ điểm danh. Dana đặt chiếc áo len xanh bạc hà lên bàn Roz, úp hai lòng bàn tay trần bên cạnh. Dana gọi Roz là con la tải hàng, không phải bà trùm. Roz giáng một cái tát vào má trái Dana ngay trước mắt Đại úy. Đèn UV của bà Pearl bật lên: năm ngón tay và cả lòng bàn tay tím rực hằn trên má Dana, lòng bàn tay Roz sáng tím. Bà Pearl quét chùm tím qua hai tay trần của Dana: vẫn tối, và bà nói đúng một chữ: Sạch. Rồi cả hàng bàn tay đàn em và chùm chìa khóa của tên trung sĩ cũng sáng. Đại úy giơ tay, hai quản giáo đóng sập cả hai cửa căng tin. Dana vén tay áo, buộc tóc đuôi ngựa, nói tay cô tối còn tay Roz sáng, và tên trung sĩ chộp chiếc áo len chạy vào khu rửa bát.

**S04_BROADCAST_A** (9s) — Nửa số đèn huỳnh quang tắt dần thành đợt; ở hàng bàn gần, người đứng sau các bàn thép, hai lòng bàn tay úp phẳng lên mặt thép; Đại úy đi chậm dọc lối đi xa; Dana bước ra khỏi hàng ở tiền cảnh. Dana bên trái trải chiếc áo len xanh bạc hà lên mặt thép trước mặt Roz bên phải; Roz ngồi ở bàn tròn, hai lòng bàn tay úp phẳng cho giờ điểm danh, ngước nhìn lên.

**S04_BROADCAST_B** (11s) — Dana nói thấp và vững, tóc đen xõa quanh mặt, mắt nhìn ngang tầm Roz ngoài khung. Mắt Roz nheo lại, cơ quai hàm giật, răng vàng cắn vào môi dưới.

**DANA:** "Chị không phải bà trùm đâu, Roz. Chị chỉ là con chốt thí vận chuyển hàng. Kẻ đóng gói lô này đang biến chị thành bia đỡ đạn đấy."

**S04_BROADCAST_C** (8s) — Roz bên phải vung bàn tay phải mở ra tát vào má trái Dana bên trái; đầu Dana văng sang một bên, tóc đen tung lên; cả hai gương mặt đều trong khung, bóng áo trắng của Đại úy nhỏ mờ phía xa. Má trái Dana quay về phía máy trong căng tin tối: chùm tím của đèn UV bật lên từ phía dưới khung, hiện năm ngón tay và cả lòng bàn tay tím rực hằn trên da, quai hàm cô nghiến lại. Roz trừng trừng nhìn lòng bàn tay phải của mình, từng đầu ngón tay và cả lòng bàn tay sáng tím dưới chùm đèn, nửa mặt bà ta nhuốm tím.

**S04_BROADCAST_F** (5s) — Bà Pearl bên phải quét chùm tím qua hai bàn tay trần của Dana úp phẳng trên mặt thép ở tiền cảnh, nói đúng một chữ bằng giọng khàn.

**PEARL:** "Sạch."

**S04_BROADCAST_D** (7s) — Chùm tím quét dọc hàng bàn thép: các bàn tay úp phẳng của đàn em Roz sáng tím dọc cả hàng, trong khi tay mọi người khác vẫn tối; bà Pearl ở mép khung cầm đèn UV đang bật. Cận chùm chìa khóa thép ở thắt lưng tên trung sĩ sáng tím trong căng tin tối: từng chiếc chìa đều có dấu ngón tay cái tím rực. Đại úy tóc muối tiêu quay đầu chậm rãi về phía các bàn tay sáng tím, mặt ông nhuốm tím từ phía dưới, miệng mím thành một đường phẳng lạnh, rồi giơ một tay: hai quản giáo sau lưng ông đóng sập cả hai cánh cửa.

**S04_BROADCAST_E** (9s) — Dana xắn cao ống tay áo cam qua khuỷu và siết chặt dây buộc mái tóc đuôi ngựa cao, má vẫn in dấu tay tím, nói với Đại úy mờ bên cạnh bằng giọng vững và đều. Tên trung sĩ chộp chiếc áo len xanh bạc hà khỏi bàn Roz bằng hai tay rồi lao về cánh cửa xoay khu rửa bát, ghế đổ lăn lóc khi đầu Đại úy quay theo.

**DANA:** "Thưa Đại úy, tay tôi tối om, còn tay chị ta phát sáng. Hãy kiểm tra chùm chìa khóa của gã kia. Kiểm tra cả cổ áo len nữa."

**[LỰA CHỌN 8]**
* **8A (Lao theo tên trung sĩ vào khu rửa bát)** → `S05_SCUFFLE`
* **8B (Đưa vỉ thuốc cho Đại úy, xin sang Khu An Toàn)** → `END_ANNEX_LATE`

### S05_SCUFFLE · Nước tẩy trong khu rửa bát · 43s

*Truy đuổi vào khu rửa bát: Từ `S04_BROADCAST`*

> Trong hơi nước khu rửa bát, tên trung sĩ nhúng chiếc áo len xuống bồn thép và đổ nước tẩy lên để xóa vệt tím. Dana lao vào thì Roz chặn ngay ở cửa, bàn tay sáng tím giơ lên. Bà Pearl đẩy chiếc xe khay thép nặng qua cánh cửa xoay: bánh xe đâm vào chân tên trung sĩ, hắn ngã giữa bọt xà phòng, còn chiếc áo len trượt trên gạch ướt tới mũi giày Dana, giống hệt vỉ thuốc lúc bữa sáng. Dana vắt chiếc áo len và thấy trong cổ áo một mác giặt vải trắng thêu chỉ xanh chữ N.L. mà nước tẩy không phá được; cô cạy nó ra. Roz ngồi một mình ở bàn tròn, cọ lòng bàn tay vào vest mà ánh tím vẫn không tắt; Đại úy khóa mọi cửa trước mặt Roz nhưng cố ý chừa lại cửa phòng thăm: ông muốn xem ai bước vào lúc một rưỡi.

**S05_SCUFFLE_A** (7s) — Trong hơi nước khu rửa bát, tên trung sĩ ở bồn thép ba ngăn ấn chiếc áo len xanh bạc hà xuống nước bọt và dốc can nước tẩy trắng lên đó, hơi nước cuộn qua người hắn. Cận chiếc áo len xanh bạc hà chìm dưới nước tẩy sủi bọt trong bồn thép, nước xà phòng ngấm qua đường gấu áo đã gỡ chỉ.

**S05_SCUFFLE_B** (9s) — Dana bên trái lao vào ngưỡng cửa khu rửa bát, Roz bên phải bước chặn đường, giơ ngang một cánh tay chắn khung cửa. Roz mím môi, quai hàm cứng lại, bàn tay trần chùi đến ửng đỏ run nhẹ ở mép khung.

**ROZ:** "Không đứa nào ra khỏi khu của tao, gà mới."

**S05_SCUFFLE_C** (8s) — Bà Pearl sau cửa sổ chuyển khay dùng cả hai tay xô chiếc xe khay thép chất đầy khay ra qua cánh cửa xoay, bím tóc trắng vung theo, cặp kính dán băng lóe sáng. Cận bánh xe thép nặng đâm vào ủng tên trung sĩ, hai chân hắn khuỵu xuống trong nước xà phòng, chùm chìa khóa văng khỏi thắt lưng trượt trên gạch ướt. Dana vồ lấy chiếc áo len ướt sũng khi nó trượt trên gạch ướt tới mũi giày cô; mặt cô đủ trong khung, môi khép.

**S05_SCUFFLE_D** (9s) — Dana vắt chiếc áo len ướt, hơi nước ướt tóc đuôi ngựa của cô, rồi nhìn qua màn hơi về phía bà Pearl, môi khép. Cận cổ chiếc áo len ướt lộn trái: mác giặt vải trắng thêu chỉ xanh chữ N.L. còn nguyên dù ngấm nước tẩy, móng tay cái của Dana cạy mác ra.

**DANA (VO):** "Sáng là vỉ thuốc. Trưa là chiếc áo len. Nước tẩy xóa được vết bẩn. Không xóa được tên."

**S05_SCUFFLE_E** (10s) — Roz ngồi một mình ở bàn tròn dưới ánh đèn huỳnh quang, cọ mạnh lòng bàn tay trần đến đỏ rát vào chiếc vest bọc trần; mấy cái ghế đàn em sau lưng bà ta trống không. Dana và Đại úy tóc muối tiêu ở cửa căng tin; ông mở cửa, gật đầu về phía hành lang dẫn tới phòng thăm gặp, xe lau nhà vàng của bà Pearl lăn qua cửa, bánh xe lùa chùm chìa khóa trung sĩ trượt trên sàn tới ủng ông.

**DANA (VO):** "Ông khóa mọi cửa trước mặt Roz. Ông chừa lại một cửa cho buổi thăm lúc một rưỡi. Ông muốn xem ai bước vào."

**[LỰA CHỌN 9]**
* **9A (Theo Đại úy tới phòng thăm gặp lúc một rưỡi)** → `S06_BOSS_SHOWDOWN`
* **9B (Đưa vỉ thuốc cho Đại úy, xin chuyển sang Khu An Toàn)** → `END_ANNEX_LATE`

### S06_BOSS_SHOWDOWN · Tắt đèn trong phòng thăm gặp · 71s

*Phòng thăm gặp một rưỡi: Từ `S05_SCUFFLE`*

> Phòng thăm gặp tiếp xúc không cửa sổ, một bàn thép bắt vít, vạch đỏ trên sàn. Noelle, bạn thân của Dana, trượt qua bàn bức tranh sáp màu của Pia và tờ giấy giám hộ, xin Dana ký giao quyền giám hộ Pia cho cô và hứa thứ Sáu sẽ không đau. Dana đặt vỉ thuốc lô 77, kẹp trong khăn giấy chứ không chạm tay trần, lên bức tranh; Noelle không hề chạm vào vỉ thuốc, chỉ đẩy bức tranh trả lại và nhìn đi chỗ khác. Noelle gạt đi: chỉ là giấy nhôm. Dana đặt bẫy: mình chưa nói với ai về thứ Sáu, ai nói với cậu? Noelle lỡ miệng: luật sư của cậu nói với mình. Dana đáp luật sư của cô chưa từng biết, đặt lên bức tranh mác tên thêu chữ N.L. cạy từ cổ chiếc áo len gài ở giường cô, nhắc ngày 30 tháng 9 Noelle mượn thẻ của cô rồi gọi bà Pearl tắt đèn. Bà Pearl gạt công tắc, phòng chìm vào bóng tối, chùm tím của đèn UV nở ra: mười đầu ngón tay và hai lòng bàn tay Noelle sáng tím dù trong phòng cô chưa chạm vào vỉ thuốc, bức tranh của Pia đầy dấu ngón tay.

**S06_BOSS_SHOWDOWN_A** (7s) — Dana ngồi ở bàn thép bắt vít trong phòng thăm gặp không cửa sổ, vạch đỏ sơn trên sàn giữa hai chiếc ghế; một quản giáo đứng ở cửa, ô kính nhỏ trên cánh cửa phía sau ông. Ở góc xa, bà Pearl đẩy xô lau nhà dọc tường cạnh bảng công tắc xám, dây xám lòi ra từ túi tạp dề, mắt không rời khỏi cửa.

**DANA (VO):** "Bà Pearl lau phòng này sau bữa trưa. Chẳng ai để ý người đàn bà cầm cây lau nhà."

**S06_BOSS_SHOWDOWN_B** (9s) — Dana bên trái, Noelle bên phải trong áo khoác tím nhạt trượt qua mặt bàn thép bức tranh sáp màu của con bé và tờ đồng ý giám hộ trắng về phía Dana, giọng mềm và gấp. Mắt nâu xanh của Noelle long lanh nước, môi run, gương mặt chân thành và mở ra.

**NOELLE:** "Ký giao quyền giám hộ Pia cho mình đi, Dana, chuyến thứ Sáu sẽ êm thấm thôi. Mình xin cậu. Vì con bé Pia."

**S06_BOSS_SHOWDOWN_C** (8s) — Dana bên trái đặt vỉ thuốc nhôm, kẹp trong một tờ khăn giấy gấp để ngón tay không chạm vào, lên bức tranh của Pia; Noelle bên phải dùng gốc bàn tay đẩy bức tranh trả về phía Dana, không hề chạm vào vỉ thuốc, mắt trượt đi chỗ khác. Noelle mím môi, mắt rời khỏi mặt bàn, nuốt khan một cái cứng đờ.

**DANA:** "Lô bảy mươi bảy. Đóng gói một tháng sau khi mình bị bắt. Tay ai?"

**S06_BOSS_SHOWDOWN_D** (9s) — Noelle gượng nụ cười kiên nhẫn, lau chậm lòng bàn tay xuống mặt trước chiếc áo khoác tím nhạt, nói dịu dàng. Dana khép môi, mắt phẳng lặng nhìn bàn tay đang lau của Noelle.

**NOELLE:** "Chỉ là giấy nhôm thôi, Dana. Ở tù làm cậu nhìn đâu cũng thấy ma. Ký đi."

**S06_BOSS_SHOWDOWN_E** (8s) — Dana nói thấp và chuẩn xác, cằm ngẩng, mắt không rời Noelle ngoài khung. Nụ cười của Noelle cứng lại, cô chớp mắt một lần, mắt liếc xuống mặt bàn rồi trở lại.

**DANA:** "Thứ Sáu, Noelle. Không ai biết chuyện thứ Sáu. Ai nói với cậu?"

**S06_BOSS_SHOWDOWN_F** (5s) — Noelle đáp quá nhanh, nụ cười kiên nhẫn căng ra, ngón tay đẩy tờ giấy trắng thêm một phân.

**NOELLE:** "Luật sư của cậu nói với mình là thứ Sáu. Giờ ký đi."

**S06_BOSS_SHOWDOWN_G** (4s) — Dana nói thấp và chuẩn xác, mắt không rời Noelle ngoài khung, quai hàm cứng lại.

**DANA:** "Luật sư của mình chưa từng biết về thứ Sáu."

**S06_BOSS_SHOWDOWN_J** (6s) — Dana bên trái đặt mác giặt vải trắng thêu chữ N.L. lên bức tranh của Pia trước mặt Noelle bên phải, nói thấp và chuẩn xác; Noelle nhìn chằm chằm vào nó.

**DANA:** "N.L. Tên viết tắt của cậu, Noelle, thêu ngay trên gói đồ định gài vào giường mình."

**S06_BOSS_SHOWDOWN_I** (7s) — Dana nói thấp và chuẩn xác, mắt không rời Noelle ngoài khung, quai hàm cứng lại. Bà Pearl gạt công tắc xám: đèn huỳnh quang tắt dần thành đợt, căn phòng không cửa sổ chìm vào bóng tối; bóng bà đứng ở công tắc, chùm tím nở ra từ cây đèn UV trong tay bà.

**DANA:** "Ngày 30 tháng 9. Thẻ của mình. Bà Pearl, tắt đèn."

**S06_BOSS_SHOWDOWN_H** (8s) — Cận hai bàn tay trong cổ tay áo khoác tím nhạt úp phẳng trên mặt thép: từng đầu ngón tay và cả hai lòng bàn tay sáng tím rực. Cận bức tranh sáp màu của Pia phủ kín dấu ngón tay và vệt tím nhòe, ba hình người nắm tay nhau dưới mặt trời vàng. Mặt Noelle nhuốm tím một nửa, nhìn hai bàn tay mình, thở dốc, cọ mạnh lòng bàn tay vào vạt áo khoác và để lại những vệt tím.

**DANA (VO):** "Tôi chưa từng chạm vào vỉ thuốc bằng tay trần. Cô ta cũng không chạm ở đây. Đôi tay phát sáng kia đã đụng vào từ trước rồi."

**[LỰA CHỌN 10]**
* **10A (Mở cửa cho Đại úy bước vào)** → `END_TRUE_SUPREME`
* **10B (Bật đèn lên. Để Noelle đi, đổi lấy lời thề vì Pia)** → `END_LILY`

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · BAD ENDING (KARMA) – Chữ ký trên chuyến xe *(Karma)*

Dana ký đơn tự nguyện chuyển Khu Z mà chưa từng nhặt hay đọc vỉ thuốc rơi dưới chân mình. Roz giơ tờ đơn lên cho đàn em xem. Sáng thứ Sáu, chuyến xe trắng đỗ ngoài sân với cửa mở và Dana lên xe, bỏ lại mọi manh mối ở Khu Chín.

**END_KARMA_A** (5s) — Cận bàn tay trong cổ tay áo cam dùng bút bi xanh ký tên Dana Reyes lên dòng ký của tờ đơn chuyển Khu Z màu hồng.

**END_KARMA_B** (7s) — Roz trên đệm xốp nhón hai ngón nhấc tờ đơn hồng đã ký khỏi mặt bàn, giơ cho đàn em xem, cười toe; tên trung sĩ ở hậu cảnh nhấc bản sao than của tờ đơn.

**ROZ:** "Khôn đấy, gà mới. Sáu giờ sáng mai. Ngủ ngon nhé, Dana."

**END_KARMA_C** (11s) — Qua ô cửa sổ chấn song căng tin lúc rạng sáng xám: chiếc xe chở tù trắng đỗ trong sân với cửa mở, hàng áo cam bước lên xe. Mặt Dana sau lưới cửa sổ xe, môi khép, ánh bình minh trên má.

**DANA (VO):** "Thứ Sáu chuyến xe tới. Lời giải rơi ngay dưới chân mà tôi không đọc. Lần sau, tôi đọc trước khi ký."

*Sau kết cục: Quay lại sáng thứ Năm: nhặt vỉ thuốc trước khi quá muộn → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_SOLITARY · SPECIAL ENDING – Cái tát đầu tiên *(Kết phụ)*

Dana tát Roz trước. Cả bọn đàn em và tên trung sĩ xô tới, hắn rút dùi cui. Cô bị kéo vào buồng biệt giam tối, mười ngày trong lỗ rồi lên xe. Roz chỉ cần cô ra tay trước; cái tát duy nhất có giá trị là cái tát của chính bà ta.

**END_SOLITARY_A** (7s) — Dana bên trái tát vào má Roz bên phải, đầu Roz quay đi theo cú tát; cả hai gương mặt đều trong khung. Sáu đàn em và tên trung sĩ xô tới cùng lúc, hắn rút dùi cui đen khỏi thắt lưng, Dana đứng đơ giữa lối đi, bàn tay còn giơ lên.

**END_SOLITARY_B** (8s) — Cánh cửa thép nặng đóng lại trước một buồng biệt giam tối hẹp, vệt sáng hành lang hẹp dần rồi tắt hẳn. Dana ngồi trên giường bê tông trơ trụi trong bóng tối, đầu gối co lên, bàn tay còn rát áp vào ngực, một khe sáng hẹp trên đôi mắt.

**END_SOLITARY_C** (12s) — Mặt Dana trong khe sáng hẹp, môi khép, mắt mở. Cận bức tường bê tông với mười vạch đếm ngày khắc thành một hàng.

**DANA (VO):** "Roz chỉ chờ tôi động thủ trước. Tôi đã mắc bẫy. Mười ngày biệt giam, rồi thẳng lên xe. Cuối cùng kẻ tung đòn quyết định lại là chị ta."

*Sau kết cục: Quay lại sáng thứ Năm: nhặt vỉ thuốc, đừng động tay → `S01_INSPECT` · [⏪] Quay lại bàn Roz: đẩy tờ đơn lại thay vì tát, ra chỗ bà Pearl → `S02` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Bàn tay của bà trùm *(Redemption)*

Dana mượn đèn của bà Pearl, kéo Roz vào góc khuất cạnh chỗ trả khay và để chùm tím rọi lên lòng bàn tay bà ta: Roz nhìn bàn tay sáng của chính mình và hiểu rằng chính bà mới là người bị đẩy lên xe. Roz xé tờ đơn chuyển Khu Z màu hồng trong vest, kể kẻ gửi hàng là một cô y tá bên ngoài, qua tay trung sĩ. Roz không biết tên cô ta; Dana thì biết: Noelle. Dana vuốt tóc thành đuôi ngựa ngoài cửa phòng thăm: một rưỡi sắp tới.

**END_REDEEM_A** (11s) — Trong góc tối cạnh chỗ trả khay: Dana bên trái nói thấp và đều, Roz bên phải; một chùm tím từ đèn UV đang bật ngoài khung rọi lên lòng bàn tay bà ta. Roz nhìn xuống lòng bàn tay phải mở ra của mình, sáng tím tới cổ tay dưới chùm đèn UV, những ngón tay dày run nhẹ; mặt bà ta đủ trong khung.

**DANA:** "Nhìn tay chị đi, Roz. Trưa nay Đại úy sẽ soi thấy nó. Ai phải lên xe? Chị đấy. Không phải kẻ đứng ngoài đóng gói."

**END_REDEEM_B** (10s) — Roz nói phẳng và thấp, ánh tím của đèn UV vẫn loang một bên mặt, răng vàng bắt sáng. Dana khép môi, quai hàm siết lại ở hai chữ y tá.

**ROZ:** "Lệnh lục soát giường hủy rồi. Quên món đồ gài đi. Trung sĩ thề đó là hàng sạch. Do một cô y tá bên ngoài tuồn vào."

**END_REDEEM_C** (8s) — Một giọt nước mắt đọng trên má Roz khi hai nắm tay dày của bà ta giữ rời hai nửa vừa xé của tờ đơn chuyển Khu Z màu hồng trước mặt Dana; chỉ có hai nửa rách, không có tờ nguyên vẹn nào khác.

**DANA (VO):** "Tờ đơn chị ta giữ để chôn tôi rơi xuống chân thành hai mảnh."

**END_REDEEM_D** (11s) — Toàn cảnh bàn tròn của Roz: bà ta đẩy chiếc đệm xốp ăn cắp khỏi ghế, sáu đàn em đứng lùi một bước và không ai ngồi xuống. Ngoài cánh cửa thép có ô kính lưới nhỏ của phòng thăm gặp, Dana xắn cao tay áo, siết lại dây buộc mái tóc đuôi ngựa cao bằng một tay; ba đàn em của Roz đứng canh dọc tường hành lang phía sau cô.

**DANA (VO):** "Roz không bao giờ biết tên kẻ gửi hàng. Tôi thì biết rồi. Noelle. Một rưỡi sắp tới."

*Sau kết cục: [⏪] Quay lại cửa sổ phát cơm: mang áo len ra bàn Roz lúc điểm danh → `S04_BROADCAST` · [⏪ Tìm bằng chứng còn thiếu] Về cửa kho gặp Pearl → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Khu An Toàn, sự thật chưa xong *(Bittersweet)*

Dana đặt vỉ thuốc vào lòng bàn tay đeo găng của Đại úy ở cửa căng tin, xin giữ tên cô ra khỏi vụ này. Ông cho vỉ vào túi chứng cứ ghi tạm PENDING và chuyển cô sang Khu An Toàn: vẫn cho thăm nuôi và nhận thư, khác Khu Z. Cô sống, nhưng đường dây bưu kiện vẫn chưa bị chạm tới và Noelle vẫn đang nuôi con cô.

**END_BITTERSWEET_A** (7s) — Ở cửa căng tin, Dana đặt vỉ thuốc nhôm vào lòng bàn tay đeo găng trắng của Đại úy tóc muối tiêu, gương mặt ông khó đoán. Cận bàn tay đeo găng đặt vỉ thuốc vào túi chứng cứ nhựa trong suốt có dải niêm phong đỏ ghi EVIDENCE và một nhãn giấy viết tay PENDING.

**END_BITTERSWEET_B** (8s) — Dana nói khẽ, mắt cúi xuống, giọng mỏng đi.

**DANA:** "Xin giữ tên tôi ra khỏi vụ này. Tôi có một đứa con. Tôi chỉ muốn sống."

**END_BITTERSWEET_C** (10s) — Hành lang sáng và yên với những cánh cửa nhỏ có ô kính: Dana áo cam xách túi lưới đồ dùng đi sau một quản giáo, hành lang trống và im. Mặt Dana qua ô cửa kính hẹp của cánh cửa phòng, môi khép, mắt xa xăm.

**DANA (VO):** "Họ chuyển tôi sang Khu An Toàn. Ở đó vẫn có thăm nuôi và thư, không như Khu Z. Ngoài kia vẫn có người đóng gói hàng thứ Năm."

*Sau kết cục: [⏪] Quay lại cửa căng tin: trả áo len cho Roz lúc điểm danh thay vì đưa vỉ thuốc → `S04_BROADCAST` · [⏪ Tìm bằng chứng còn thiếu] Về cửa kho gặp Pearl → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_ANNEX_LATE · BITTERSWEET ENDING – Roz sáng tay, tên tôi vẫn trên xe *(Bittersweet)*

Giữa căng tin tối, Dana đặt vỉ thuốc vào lòng bàn tay đeo găng của Đại úy; Roz ngồi một mình, hai bàn tay vẫn sáng tím, chùm chìa khóa của trung sĩ cũng sáng. Dana nói thẳng: Roz sáng tay, chìa khóa trung sĩ sáng, nhưng tên cô vẫn nằm trên chuyến xe thứ Sáu, và cô xin chuyển sang Khu An Toàn. Ông ghi vỉ thuốc vào túi chứng cứ PENDING và chấp thuận. Cô sống, Roz và trung sĩ sẽ phải trả lời, nhưng kẻ đóng gói bên ngoài chưa ai chạm tới.

**END_ANNEX_LATE_A** (7s) — Ngoài cửa hành lang cạnh căng tin tối, Dana bên trái đặt vỉ thuốc nhôm vào lòng bàn tay đeo găng trắng của Đại úy tóc muối tiêu; qua ô kính cửa căng tin, Roz bên phải ngồi một mình ở bàn tròn dưới ánh đèn huỳnh quang, cọ mạnh lòng bàn tay trần đỏ rát vào vest. Cận bàn tay đeo găng đặt vỉ thuốc vào túi chứng cứ nhựa trong suốt có dải niêm phong đỏ ghi EVIDENCE và một nhãn giấy viết tay PENDING.

**END_ANNEX_LATE_B** (8s) — Dana nói chậm và rõ, mắt ngang tầm Đại úy ngoài khung, mặt hắt ánh đèn hành lang trắng.

**DANA:** "Tay Roz phát sáng. Chùm chìa khóa của gã cũng sáng. Tên tôi vẫn nằm trong danh sách chuyến xe thứ Sáu. Chuyển tôi đi, Đại úy."

**END_ANNEX_LATE_C** (10s) — Toàn cảnh sân đêm qua ô cửa sổ chấn song của một phòng nhỏ khu An Toàn: chiếc xe chở tù trắng đỗ dưới đèn pha, cửa xe đóng kín. Đêm xuống ở căng tin: Roz ngồi một mình ở bàn tròn dưới một bóng đèn huỳnh quang mờ, nhìn lòng bàn tay trần đỏ rát úp trên mặt thép, dãy ghế đàn em trống không.

**DANA (VO):** "Khu An Toàn giữ tôi khỏi chuyến xe thứ Sáu. Roz và tên trung sĩ sẽ phải trả giá, còn kẻ đóng gói bên ngoài vẫn ung dung bên Pia."

*Sau kết cục: [⏪ Quay lại] Về cửa kho cùng bà Pearl để tới phòng thăm gặp → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Dấu tay không rửa được *(True)*

Cửa mở, ánh sáng trắng hành lang cắt ngang căn phòng tím; Đại úy đứng ở ngưỡng cửa, chiếc găng bọc vỉ thuốc vào túi chứng cứ trong suốt. Noelle ngồi cứng trên ghế, hai bàn tay sáng tím mở trên mặt bàn, vệt tím chạy từ bàn tới tay nắm cửa. Không còng tay: dấu tím trên mọi thứ cô chạm vào đã thay lời. Noelle không nhìn Dana mà nhìn tờ giấy trắng trên bàn, hỏi khẽ: Ai sẽ nói với Pia đây? Dana đáp: con bé vẽ ba người nắm tay nhau, cậu chỉ muốn có hai. Dana lật bức tranh của Pia: mặt sau có một bộ dấu tay tím lớn hơn nhiều và một vệt hình chiếc nhẫn không thuộc về Noelle.

**END_TRUE_SUPREME_A** (10s) — Cánh cửa mở, ánh sáng trắng hành lang chỉ cắt qua mép cửa vào căn phòng tối sáng ánh tím từ đèn UV của bà Pearl: Đại úy tóc muối tiêu đứng ở ngưỡng cửa, Noelle bên phải cứng đơ trên ghế, hai bàn tay sáng tím mở trên mặt bàn, Dana bên trái đứng sau bàn. Cận tay nắm cửa thép với dấu ngón tay tím sáng dưới chùm đèn UV của bà Pearl, bàn tay đeo găng của Đại úy với tới từ ánh sáng hành lang. Cận bàn tay đeo găng niêm phong vỉ thuốc vào túi chứng cứ nhựa trong suốt có dải niêm phong đỏ in chữ EVIDENCE. Cận bàn tay đeo găng của Đại úy giơ túi chứng cứ niêm phong đựng mác áo 'N.L.' và chùm chìa khóa sáng tím dưới chùm đèn UV của bà Pearl.

**END_TRUE_SUPREME_B** (6s) — Dưới chùm sáng tím từ đèn UV của bà Pearl với vệt sáng hành lang chỉ chạm một bên gò má, Noelle để hai bàn tay sáng tím trên đùi, nước mắt chảy dài, mắt dán vào tờ giấy trắng trên bàn chứ không nhìn Dana, nói khẽ.

**NOELLE:** "Ai sẽ nói với Pia đây?"

**END_TRUE_SUPREME_C** (7s) — Dana quai hàm cứng lại, mắt ướt, nói chậm và dứt khoát.

**DANA:** "Con bé vẽ ba người nắm tay nhau, Noelle. Cậu chỉ muốn có hai."

**END_TRUE_SUPREME_D** (6s) — Toàn cảnh phòng thăm gặp: Noelle ngồi một mình trên ghế ở bàn thép trong chùm đèn UV của bà Pearl, hai bàn tay sáng úp phẳng trên mặt bàn, vệt dấu tay tím chạy từ bàn tới cửa; không ai chạm vào cô.

**DANA (VO):** "Chuyến xe ngày mai sẽ rời đi mà không có tôi."

**END_TRUE_SUPREME_E** (11s) — Cận mặt sau bức tranh của Pia lật lên dưới chùm tím: cạnh những dấu ngón tay nhỏ là một bộ dấu ngón tay tím lớn hơn nhiều và một vệt tím hình chiếc nhẫn, không khớp với tay Noelle. Dana nhìn xuống bức tranh trong tay mình, mắt mở to dần.

**DANA (VO):** "Những dấu tay này quá lớn để là của Noelle, lại còn có vệt nhẫn. Tay ai đã cầm bức tranh của Pia? Đêm nay ai đang ru con bé ngủ?"

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_LILY · SPECIAL ENDING – Lời thề vì Pia *(Kết phụ)*

Đèn huỳnh quang bật lại. Dana không mở cửa cho Đại úy mà ra điều kiện: Noelle phải đưa Pia tới thăm mỗi thứ Năm và không bao giờ gửi bưu kiện nữa. Noelle gật một lần, lau hai bàn tay lên áo khoác và để lại hai vệt tím, rồi bỏ lại bức tranh trên bàn. Dana ngồi một mình với bức tranh. Thứ Năm tuần sau, một hộp bưu kiện không dán hình sao vẫn đến cửa kho.

**END_LILY_A** (10s) — Đèn huỳnh quang nhấp nháy sáng lại: Dana bên trái đứng nói cứng và thấp, Noelle bên phải ngồi, hai tay giấu trong ống tay áo khoác. Noelle gật đầu một lần, môi mím, hai bàn tay trần run nhẹ dưới ánh đèn huỳnh quang trước khi cô rụt vào cổ tay áo khoác.

**DANA:** "Giấu tay cậu đi. Mỗi thứ Năm đưa Pia tới thăm mình. Đừng bao giờ gửi bưu kiện nữa. Không bao giờ."

**END_LILY_B** (6s) — Noelle ở cửa cọ liên tục hai lòng bàn tay tưởng như sạch sẽ xuống vạt áo khoác tím nhạt dưới ánh đèn huỳnh quang, liếc lại một lần nhìn bức tranh bỏ trên bàn.

**END_LILY_C** (12s) — Dana ngồi một mình ở bàn thép, hai tay đặt trên bức tranh của Pia, môi khép, mắt đỏ. Cận hộp các tông nâu trơn, nhãn trắng trống, không có hình dán nào, nằm trên xe giặt xám ở cửa kho.

**DANA (VO):** "Tôi đã tha cho bạn mình. Tự nhủ tất cả là vì Pia. Thứ Năm tuần sau, một gói bưu kiện vẫn lọt qua cửa kho. Không còn hình dán. Cũng không còn Noelle."

*Sau kết cục: Quay lại giờ điểm danh, chọn cách khác → `S04_BROADCAST` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

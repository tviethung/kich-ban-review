# KỊCH BẢN PHÂN NHÁNH — THE LAST SUIT: BỘ LỄ PHỤC CUỐI CÙNG TRƯỚC ĐÊM ĐÍNH HÔN

> Bản kịch bản game `GM13` (`kich-ban-game/13_the_last_suit`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE LAST SUIT*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Tình cấm kỵ, điều tra đường may, vạch trần lừa đảo hôn nhân · Anh · London · Tình cấm kỵ và lễ phục đính hôn

**Cơ chế:** kịch bản game GM13 · 13 cảnh, 5 kết cục, 13 lựa chọn · 2 cờ: `lining_deed_found`, `prior_marriages_found` · 1 lượt chơi 163–450s (trung vị 300s)

**Cấu trúc:** Khâu kín lớp lót và ký làm chứng cho một lời nói dối, hay tháo đường chỉ ra để cứu người đàn ông cô không được phép yêu?

> Tại tiệm may Savile Row ở London, thợ may Lily Hart (28 tuổi) hoàn thiện bộ lễ phục đính hôn cho ông Gerald Ashworth (48 tuổi), người cha góa của bạn thân cô. Vị hôn thê Celia dặn khâu kín túi ngực áo và bảo đó là mặt dây chuyền của người vợ quá cố; nhưng mặt dây chuyền không biết sột soạt. Bên trong là tờ chuyển nhượng toàn bộ gia sản, chỉ thiếu một người làm chứng, và Celia đã chọn Lily, đúng như cô ta từng chọn hai người thợ may khác ở Bath và Surrey.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `lining_deed_found` | Cần tháo chỉ lót áo để xem tờ giấy bên trong trước |
| `prior_marriages_found` | Cần tra hồ sơ hai tờ chuyển nhượng trước đây của Celia trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Mặt dây chuyền không sột soạt"]
    S01 --> C1{"LỰA CHỌN 1: Mặt dây chuyền không sột soạt"}
    C1 -->|"1A · Tháo chỉ lược, mở túi ngực áo ra xem (đặt cờ LINING_DEED_FOUND)"| S01_INSPECT
    C1 -->|"1B · Đẩy giấy xác nhận trả lại bàn của Celia"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Tờ giấy trong túi nhung"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Tờ giấy trong túi nhung"}
    C2 -->|"2A · Tra tên Halloran & Wray xem còn tờ nào trước đây (đặt cờ PRIOR_MARRIAGES_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Đưa tờ giấy cho Poppy xem"| S01_PRESSURE_DEED
    S01_TAUNT["S01_TAUNT · Sợi thước dây như dây xích"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Sợi thước dây như dây xích"}
    C3 -->|"3A · Tháo chỉ lược, mở túi ngực áo ra xem (đặt cờ LINING_DEED_FOUND)"| S01_INSPECT
    C3 -->|"3B · Quay sang Poppy vừa đứng dậy khỏi ghế cửa sổ"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Hai người chồng, hai thợ may"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Hai người chồng, hai thợ may"}
    C4 -->|"4A · Mang áo tới Mayfair, đối mặt Celia (cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)"| S02_BRINK
    C4 -->|"4B · Đưa tờ chuyển nhượng cho Gerald, để ông tự quyết"| END_BITTERSWEET
    S01_PRESSURE_DEED["S01_PRESSURE_DEED · Cất tờ giấy đi"]
    S01_PRESSURE_DEED --> C5{"LỰA CHỌN 5: Cất tờ giấy đi"}
    C5 -->|"5A · Tra tên Halloran & Wray xem còn tờ nào trước đây (đặt cờ PRIOR_MARRIAGES_FOUND)"| S01_CLUE_HUB
    C5 -->|"5B · Mặc lời Poppy, mang chiếc áo mở sẵn tới Mayfair (cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)"| S02_BRINK
    S01_PRESSURE["S01_PRESSURE · Lời cảnh cáo của bạn thân"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Lời cảnh cáo của bạn thân"}
    C6 -->|"6A · Khâu kín túi ngực, mang áo tới Mayfair"| S03
    C6 -->|"6B · Tháo chỉ lót áo ngay trước mắt Poppy (đặt cờ LINING_DEED_FOUND · khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))"| S01_INSPECT
    S02_BRINK["S02_BRINK · Mặt trái của lớp lụa"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Mặt trái của lớp lụa"}
    C7 -->|"7A · Để Poppy lên tiếng trước mọi người (cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)"| S02
    C7 -->|"7B · Chứng minh: Bath, Surrey và sợi chỉ trên vòng tay cô ta (cần cờ PRIOR_MARRIAGES_FOUND: đi 2A hoặc 5A)"| S04_BROADCAST
    C7 -->|"7C · Giao tờ chuyển nhượng cho Gerald, để ông tự quyết"| END_BITTERSWEET
    S03["S03 · Người thợ may đứng sát tường"]
    S03 --> C8{"LỰA CHỌN 8: Người thợ may đứng sát tường"}
    C8 -->|"8A · Nín lặng, xem Celia định làm gì tiếp"| S03_TERMS
    C8 -->|"8B · Lẻn theo Gerald tới góc gửi áo sau tấm rèm (đặt cờ LINING_DEED_FOUND · khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))"| S03_COAT
    S02["S02 · Mặt dây chuyền thật"]
    S02 --> C9{"LỰA CHỌN 9: Mặt dây chuyền thật"}
    C9 -->|"9A · Phơi bày cả mẫu hình: Bath, Surrey và sợi chỉ (cần cờ PRIOR_MARRIAGES_FOUND: đi 2A hoặc 5A)"| S04_BROADCAST
    C9 -->|"9B · Đưa Celia cây bút để ký hủy tờ chuyển nhượng (cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)"| END_REDEEM
    C9 -->|"9C · Để Gerald chấm dứt trong yên lặng rồi về tiệm"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Sợi chỉ trên cổ tay"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Sợi chỉ trên cổ tay"}
    C10 -->|"10A · Hỏi thẳng Gerald: cô ta nói có đúng không?"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Dừng ở đây, để Gerald chấm dứt trong yên lặng"| END_BITTERSWEET_S04
    S03_TERMS["S03_TERMS · Cây bút ở bàn phụ"]
    S03_TERMS --> C11{"LỰA CHỌN 11: Cây bút ở bàn phụ"}
    C11 -->|"11A · Im lặng ký để giữ tiệm may (khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))"| END_KARMA
    C11 -->|"11B · Gọi Gerald lại, tự mở áo ra xem (đặt cờ LINING_DEED_FOUND · khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))"| S03_COAT
    S03_COAT["S03_COAT · Sau tấm rèm nhung"]
    S03_COAT --> C12{"LỰA CHỌN 12: Sau tấm rèm nhung"}
    C12 -->|"12A · Theo Gerald ra phòng tiệc, phơi bày trước mọi người (cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)"| S02_BRINK
    C12 -->|"12B · Để Gerald chấm dứt trong yên lặng, không ầm ĩ"| END_BITTERSWEET
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Thẩm định viên đá"]
    S06_BOSS_SHOWDOWN --> C13{"LỰA CHỌN 13: Thẩm định viên đá"}
    C13 -->|"13A · Đặt một viên đá vào lòng bàn tay Celia và bảo cô ta đo hai lần"| END_TRUE_SUPREME
    C13 -->|"13B · Đưa Celia cây bút để ký hủy tờ chuyển nhượng (cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)"| END_REDEEM
    END_BITTERSWEET(["BITTERSWEET ENDING · Giữ tiệm, thả Celia"])
    END_REDEEM(["REDEMPTION ENDING · Chữ ký dưới đèn chùm"])
    END_BITTERSWEET_S04(["BITTERSWEET ENDING · Không hậu quả, không lời xin lỗi"])
    END_KARMA(["BAD ENDING (KARMA) · Đường chỉ khâu mù"])
    END_TRUE_SUPREME(["TRUE ENDING · Chiếc khăn của Celia"])
```

### Tuyến nhân vật
* **Lily:** Thợ may lễ phục ở Savile Row / Nữ chính
* **Gerald:** Người cha góa của bạn thân, chủ nhà xuất bản Ashworth
* **Celia:** Vị hôn thê nhắm vào quyền sang tên nhà xuất bản
* **Poppy:** Bạn thân của Lily, con gái ông Gerald, tưởng ích kỷ nhưng âm thầm bảo vệ cha

**Chủ đề:** Đừng ký tên vào điều mình chưa đọc, và đừng khâu kín sự thật để giữ yên vẻ ngoài

---

### S01 · Mặt dây chuyền không sột soạt · 46s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Celia nhét một chiếc túi nhung căng cứng vào lót ngực áo vest của ông Gerald, bảo đó là mặt dây chuyền của người vợ quá cố, ép Lily khâu kín trước bảy giờ vì chẳng ai lục ngực chú rể, kèm giấy xác nhận làm chứng phải ký. Lily nhận ra giấy mới sột soạt như vậy, còn Poppy, bạn thân đã một tháng không nói chuyện với cô, ngồi im ở ghế cửa sổ cuối tiệm, quay lưng một nửa.

**S01_A** (7s) — Cận bàn tay móng đỏ thẫm nhét chiếc túi nhung đen căng cứng vào lót ngực áo vest xanh đậm; vòng kim cương ở cổ tay móc một vòng chỉ lụa xanh. Lily khép môi, ấn ngón cái lên chiếc túi nhung qua lớp lót; một cạnh giấy cứng bật lại dưới ngón tay. Celia mỉm cười mím môi, gõ hai lần móng tay đỏ lên túi ngực áo rồi ngước nhìn Lily.

**LILY (VO):** "Cô ta bảo đó là mặt dây chuyền của vợ quá cố ông ấy. Mặt dây chuyền đâu có sột soạt."

**S01_B** (11s) — Celia bên trái nghiêng người, nói khẽ và đẩy giấy xác nhận đóng dấu qua mặt bàn về phía Lily bên phải; Lily chắp tay đứng yên, không cầm. Cận dòng chữ đóng dấu trên giấy xác nhận, cạnh một chiếc đê đồng.

**CELIA:** "Chẳng ai lục ngực chú rể. Khâu kín trước bảy giờ, cưng, ký giấy làm chứng này. Không thì mất hợp đồng thuê."

**S01_C** (11s) — Ông Gerald đứng trên bục thử đồ, chỉnh khuy măng sét bạc, bóng ông lặp lại trong tấm gương ba cánh; ở đầu bàn cắt có chiếc máy tính bảng tắt màn dựa vào cuộn vải, trên kệ là dãy sách bìa vải. Lily khép môi, nhìn ông Gerald quá lâu một nhịp rồi cúi mắt xuống tấm vải.

**LILY (VO):** "Gerald. Nhà xuất bản, chủ nhà thuê tiệm của tôi, bố bạn thân tôi. Tối nay ông đính hôn với Celia, mà tôi đã may cho ông bộ lễ phục đẹp nhất."

**S01_D** (10s) — Ông Gerald bước xuống khỏi bục, tới bàn cắt, đặt hai ngón tay lên đường may vai áo vest. Celia mím môi, móng đỏ khựng lại trên vòng tay kim cương khi nghe ông nói.

**GERALD:** "Khi em khâu xong đường chỉ cuối cùng, Lily, tôi sẽ chẳng còn cớ nào để gõ cửa tiệm em nữa."

**S01_E** (7s) — Celia bên trái nghe điện thoại cạnh cửa sổ mưa; ông Gerald bên phải kéo tấm rèm thử đồ lại sau lưng để thay quần. Ở đầu kia tiệm, Poppy ngồi trên ghế cửa sổ, lưng quay một nửa, chiếc ví cầm tay đặt trên đầu gối, chiếc ô đen nhỏ nước dựng bên cạnh, mưa chảy sau lớp kính.

**LILY (VO):** "Poppy ngồi lặng ở cửa sổ. Mười năm là bạn thân, một tháng nay không nói với tôi một lời."

**[LỰA CHỌN 1]**
* **1A (Tháo chỉ lược, mở túi ngực áo ra xem)** → `S01_INSPECT` *(đặt cờ LINING_DEED_FOUND)*
* **1B (Đẩy giấy xác nhận trả lại bàn của Celia)** → `S01_TAUNT`

### S01_INSPECT · Tờ giấy trong túi nhung · 46s

*Tháo chỉ lót áo: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Lily tháo chỉ lược ở lót ngực, mở túi nhung và rút ra tờ chuyển nhượng do văn phòng Halloran & Wray soạn: chữ ký của Gerald đã có, dòng làm chứng còn trống, đúng chỗ giấy xác nhận làm chứng của Celia muốn Lily ký. Một vòng chỉ lụa xanh của Lily bị kéo bung ở miệng túi, và nó đang mắc trên vòng tay Celia. Ông Gerald bước ra khỏi rèm thử đồ, sững người; Poppy đã đứng ở đầu kia bàn cắt, mắt dán vào tờ giấy.

**S01_INSPECT_A** (7s) — Lily khép môi, luồn dao tháo chỉ dưới các mũi chỉ lược trắng ở lót ngực áo vest. Cận hai ngón tay rút tờ giấy pháp lý gấp dày khỏi túi nhung đen; lớp lụa lót nhăn lại ở miệng túi, một vòng chỉ xanh bị kéo bung.

**S01_INSPECT_B** (7s) — Celia nhét điện thoại vào ví dạ tiệc, nụ cười mỏng đi, gõ hai lần móng tay đỏ lên vòng kim cương khi nhìn về phía bàn cắt.

**CELIA:** "Cẩn thận đấy, Lily. Tôi hay nói: đo hai lần. Còn tôi, tôi chỉ cắt một lần."

**S01_INSPECT_C** (8s) — Cận tờ chuyển nhượng mở ra dưới dấu sáp đỏ: dòng ký trên đã có chữ ký mực xanh, dòng làm chứng bên dưới còn trống. Lily khép môi, từ từ ngước mắt khỏi tờ giấy lên nhìn Celia bên cửa sổ.

**LILY (VO):** "Tờ chuyển nhượng của Halloran & Wray: nhà xuất bản và căn nhà của Gerald sang tay Celia. Dòng làm chứng: trống."

**S01_INSPECT_D** (9s) — Cận giấy xác nhận làm chứng đóng dấu đặt cạnh tờ chuyển nhượng: ô làm chứng trống của giấy xác nhận nằm ngay dưới dòng làm chứng trống của tờ chuyển nhượng. Cận cổ tay Celia bên cửa sổ: vòng kim cương mắc một vòng chỉ lụa xanh nhỏ trên một chấu đá.

**LILY (VO):** "Giấy xác nhận kia là để điền vào dòng đó, bằng tên tôi. Còn sợi chỉ lụa của tôi, mắc trên vòng tay cô ta."

**S01_INSPECT_E** (10s) — Ông Gerald bước ra khỏi rèm thử đồ, sững lại khi nhìn tờ giấy, các đốt ngón tay trắng bệch trên mép bàn cắt.

**GERALD:** "Cô ấy bảo trong túi đó là mặt dây chuyền của người vợ quá cố của tôi. Sao cô ấy lại giấu một tờ chuyển nhượng trong áo tôi?"

**S01_INSPECT_F** (5s) — Ở đầu kia bàn cắt, Poppy đã đứng sẵn, chiếc ô đen móc trên tay, mắt cô rơi xuống tờ giấy trong tay Lily.

**[LỰA CHỌN 2]**
* **2A (Tra tên Halloran & Wray xem còn tờ nào trước đây)** → `S01_CLUE_HUB` *(đặt cờ PRIOR_MARRIAGES_FOUND)*
* **2B (Đưa tờ giấy cho Poppy xem)** → `S01_PRESSURE_DEED`

### S01_TAUNT · Sợi thước dây như dây xích · 31s

*Từ chối ký xác nhận: Từ `S01`*

> Lily đẩy trả giấy xác nhận và nói mình không ký thứ chưa đọc. Celia móc ngón tay đỏ vào thước dây trên cổ Lily, kéo căng như dây xích, và nói cô ta đang quản lý tài sản nhà Ashworth nên tiền thuê tiệm nằm trong tay mình. Poppy đứng dậy khỏi ghế cửa sổ cuối tiệm, tay cầm chiếc ô đen.

**S01_TAUNT_A** (7s) — Celia bên trái, Lily bên phải dùng hai ngón tay đẩy giấy xác nhận trở lại cho tới khi chạm bàn tay móng đỏ của Celia. Celia hạ điện thoại khỏi tai, nụ cười dần phẳng lại.

**S01_TAUNT_B** (6s) — Lily đứng thẳng sau bàn cắt, hai lòng bàn tay đặt phẳng trên tấm len, giọng điềm tĩnh.

**LILY:** "Tôi không ký thứ mình chưa đọc, cô Fenwick."

**S01_TAUNT_C** (10s) — Celia bên trái móc một ngón tay đỏ vào thước dây vàng ở cổ Lily bên phải và kéo căng như dây xích; Lily ngẩng cằm, cả hai gương mặt đều trong khung. Lily khép môi, đứng im khi thước dây lỏng ra ở cổ, mắt nhìn thẳng.

**CELIA:** "Liệu hồn, cưng. Giờ tôi quản lý tài sản nhà Gerald, nên tiền thuê tiệm là của tôi."

**S01_TAUNT_D** (8s) — Lily khép môi, thở ra thật chậm, nhìn xuống chiếc áo vest còn nguyên đường chỉ lược trên bàn. Ở đầu kia tiệm, Poppy đứng dậy khỏi ghế cửa sổ, một tay cầm chiếc ô đen, mắt nhìn thẳng vào Lily.

**LILY (VO):** "Từ chối thật hả giận. Nhưng thứ cô ta giấu trong túi áo vẫn còn khâu kín ở đó."

**[LỰA CHỌN 3]**
* **3A (Tháo chỉ lược, mở túi ngực áo ra xem)** → `S01_INSPECT` *(đặt cờ LINING_DEED_FOUND)*
* **3B (Quay sang Poppy vừa đứng dậy khỏi ghế cửa sổ)** → `S01_PRESSURE`

### S01_CLUE_HUB · Hai người chồng, hai thợ may · 35s

*Tra hồ sơ chuyển nhượng: Từ `S01_INSPECT`, `S01_PRESSURE_DEED`*

> Lily tra tên văn phòng luật Halloran & Wray trên máy tính bảng và thấy hai tờ chuyển nhượng cùng mẫu ở Bath năm 2019 và Surrey năm 2022; cả hai đều do thợ may riêng của chú rể làm chứng, và cả hai tiệm may sau đó đóng cửa. Celia lao tới giật máy; ông Gerald giữ cổ tay cô ta lại và bảo Lily mang áo tới Mayfair, hoặc đưa tờ chuyển nhượng cho ông tự quyết.

**S01_CLUE_HUB_A** (10s) — Lily khép môi, vuốt danh sách hồ sơ trên máy tính bảng, ánh màn hình hắt lên mặt cô. Cận màn hình máy tính bảng hiện hai dòng chuyển nhượng, Bath và Surrey, mỗi dòng kết thúc bằng cột người làm chứng là thợ may và cột tình trạng là đã đóng cửa.

**LILY (VO):** "Halloran & Wray soạn tờ này. Bath, 2019. Surrey, 2022. Cả hai đều do thợ may của chú rể làm chứng. Cả hai tiệm may đóng cửa."

**S01_CLUE_HUB_B** (7s) — Nụ cười của Celia tắt hẳn, các ngón tay siết chặt khóa túi dạ tiệc.

**LILY (VO):** "Thợ may có mặt ở mọi buổi thử đồ. Ai cũng tin thợ may nói: tôi thấy ông ấy ký."

**S01_CLUE_HUB_C** (10s) — Celia nhào qua bàn cắt, bàn tay móng đỏ chộp về phía chiếc máy tính bảng. Ông Gerald bên trái chộp cổ tay Celia bên phải bằng một cái nắm chắc, bình thản; cả hai gương mặt đều trong khung.

**CELIA:** "Thỏa thuận ly hôn riêng tư thôi. Đưa máy tính bảng đây, Lily, kẻo tôi cho quẳng cô ra đường."

**S01_CLUE_HUB_D** (8s) — Ông Gerald vẫn giữ cổ tay Celia, mắt không rời Lily ngoài khung, giọng khẽ mà chắc.

**GERALD:** "Mang chiếc áo tới, Lily. Sáu mươi vị khách đang chờ. Để Celia giải thích."

**[LỰA CHỌN 4]**
* **4A (Mang áo tới Mayfair, đối mặt Celia)** → `S02_BRINK` *(cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)* · khi bị khóa: Cần tháo chỉ lót áo để xem tờ giấy bên trong trước
* **4B (Đưa tờ chuyển nhượng cho Gerald, để ông tự quyết)** → `END_BITTERSWEET`

### S01_PRESSURE_DEED · Cất tờ giấy đi · 30s

*Poppy thấy tờ giấy: Từ `S01_INSPECT`*

> Poppy đi vòng từ đầu kia bàn cắt tới bên Lily trong khi ông Gerald đứng quay lưng bên cửa sổ mưa, chết lặng. Cô nhìn tờ chuyển nhượng, nói khẽ bảo Lily cất nó lại và khâu kín đi, vì dù nó làm bố cô mất gì thì tiệm của Lily còn mất nhiều hơn. Rồi lần đầu tiên sau một tháng, cô nhìn thẳng vào mắt Lily.

**S01_PRESSURE_DEED_A** (6s) — Poppy bước sát bên Lily, mắt dán vào tờ giấy trong tay cô; xa hơn, ông Gerald đứng quay lưng bên cửa sổ mưa, một tay đưa lên che miệng.

**S01_PRESSURE_DEED_B** (8s) — Poppy nói thật khẽ, mắt dán vào tờ giấy chứ không nhìn Lily, môi gần như không động.

**POPPY:** "Cất tờ giấy đó lại, Lily. Nó khiến bố tớ mất gì thì tiệm của cậu cũng mất nhiều hơn."

**S01_PRESSURE_DEED_C** (9s) — Lily khép môi, siết tờ chuyển nhượng gấp trong tay, nhìn Poppy mà không hiểu.

**LILY (VO):** "Cô ấy đã đọc từng chữ mà vẫn bảo tôi cất nó đi. Mười năm quen nhau, vậy mà tôi không đọc nổi cô ấy."

**S01_PRESSURE_DEED_D** (7s) — Poppy bên trái đặt lòng bàn tay lên tờ giấy trong tay Lily bên phải, ấn nó trở lại về phía lớp lót; lần đầu tiên cô ngước mắt gặp mắt Lily; cả hai gương mặt đều trong khung.

**[LỰA CHỌN 5]**
* **5A (Tra tên Halloran & Wray xem còn tờ nào trước đây)** → `S01_CLUE_HUB` *(đặt cờ PRIOR_MARRIAGES_FOUND)*
* **5B (Mặc lời Poppy, mang chiếc áo mở sẵn tới Mayfair)** → `S02_BRINK` *(cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)* · khi bị khóa: Cần tháo chỉ lót áo để xem tờ giấy bên trong trước

### S01_PRESSURE · Lời cảnh cáo của bạn thân · 34s

*Sức ép từ Poppy: Từ `S01_TAUNT`*

> Poppy, bạn thân mười năm của Lily và là con gái ông Gerald, đứng ở đầu kia bàn cắt, mắt dán vào kệ vải, nói thật khẽ nhưng gắt: khâu xong áo, tránh xa bố cô. Khi đặt cuộn chỉ lụa lên áo, cô lén siết cổ tay Lily dưới mép bàn trong đúng một nhịp.

**S01_PRESSURE_A** (6s) — Poppy đi qua sàn gỗ sồi từ ghế cửa sổ, chiếc ô đen để lại vệt nước, dừng ở đầu kia bàn cắt, lưng quay ra cửa sổ mưa, mắt nhìn kệ vải chứ không nhìn Lily.

**S01_PRESSURE_B** (11s) — Poppy nói gắt mà khẽ, mắt dán vào kệ vải, chỉ liếc một lần về phía cửa sổ sau lưng Lily. Cận bàn tay Poppy siết cán gỗ cong của chiếc ô đen, các đốt ngón tay trắng bệch.

**POPPY:** "May xong áo trước bảy giờ và tránh xa bố tớ ra, Lily. Cậu là thợ may của ông ấy, không phải cứu tinh."

**S01_PRESSURE_C** (8s) — Lily khép môi, bàn tay cầm kéo đồng khẽ siết lại trên mặt bàn, không nói gì.

**LILY (VO):** "Mười năm chia sẻ mọi bí mật. Giờ cô ấy nói với tôi như thể tôi nhòm ngó gia sản nhà cô ấy."

**S01_PRESSURE_D** (9s) — Poppy bên trái đặt cuộn chỉ lụa xám lên chiếc áo vest cạnh Lily bên phải, vẫn không nhìn cô; cả hai gương mặt đều trong khung. Poppy nghiêng người qua góc bàn; dưới mép bàn, các ngón tay cô siết cổ tay Lily trong một nhịp rồi buông, trong khi gương mặt vẫn lạnh và quay đi.

**POPPY:** "Khâu kín lớp lót rồi giao áo tối nay, không thì đừng gọi tớ là bạn nữa."

**[LỰA CHỌN 6]**
* **6A (Khâu kín túi ngực, mang áo tới Mayfair)** → `S03`
* **6B (Tháo chỉ lót áo ngay trước mắt Poppy)** → `S01_INSPECT` *(đặt cờ LINING_DEED_FOUND · khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))*

### S02_BRINK · Mặt trái của lớp lụa · 34s

*Mở lớp lót trước khách: Từ `S01_CLUE_HUB`, `S01_PRESSURE_DEED`, `S03_COAT`*

> Lily băng qua phòng tiệc với chiếc áo vest vắt trên tay, lên bục, banh lớp lót và giơ tờ chuyển nhượng rút từ túi nhung cho mọi người xem. Celia cười lớn bảo đó là giấy giả của một cô thợ may ghen tuông, quẳng chiếc khăn choàng lên tay Lily như gọi cô gái giữ áo rồi gọi Poppy làm chứng; Lily không đỡ, khăn trượt xuống bục. Poppy đặt ly xuống và đứng dậy.

**S02_BRINK_A** (7s) — Máy theo bước Lily đi giữa các bàn tiệc lên bục, áo vest vắt trên tay, chiếc kéo đồng treo trên dải ruy băng ở thắt lưng; khách khứa ngoái nhìn theo.

**S02_BRINK_B** (10s) — Lily ở bục micro, một tay banh rộng lớp lót áo vest, tay kia giơ cao tờ chuyển nhượng gấp. Ông Gerald đứng bất động cạnh bục, nhìn chằm chằm tờ chuyển nhượng.

**LILY:** "Giấu trong lót áo Gerald. Không phải mặt dây chuyền, cô Fenwick. Là tờ chuyển nhượng nhà xuất bản, căn nhà."

**S02_BRINK_C** (11s) — Celia bên trái bật cười với khách, rồi ở những chữ cuối quẳng khăn choàng lụa ngà viền lông lên tay Lily mà không nhìn, như gọi cô gái giữ áo; Lily bên phải ôm áo vest và tờ chuyển nhượng, không đỡ; cả hai gương mặt đều trong khung. Celia nhìn Lily với nụ cười lạnh, bàn tay trái đeo nhẫn kim cương cắt vuông giơ lên trong khung khi chiếc khăn choàng trượt khỏi tay áo Lily xuống mặt bục phủ khăn trắng.

**CELIA:** "Giả mạo! Thợ may ghen tuông, hận chuyện thuê tiệm. Poppy, bảo họ cô ta nói dối. Cầm giúp tôi khăn choàng, ngoan nào."

**S02_BRINK_D** (6s) — Poppy đặt ly xuống và đứng dậy khỏi bàn đầu, một tay khép lại trên chiếc ví cầm tay nhỏ, gương mặt lạnh băng.

**[LỰA CHỌN 7]**
* **7A (Để Poppy lên tiếng trước mọi người)** → `S02` *(cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)* · khi bị khóa: Cần tháo chỉ lót áo để xem tờ giấy bên trong trước
* **7B (Chứng minh: Bath, Surrey và sợi chỉ trên vòng tay cô ta)** → `S04_BROADCAST` *(cần cờ PRIOR_MARRIAGES_FOUND: đi 2A hoặc 5A)* · khi bị khóa: Cần tra hồ sơ hai tờ chuyển nhượng trước đây của Celia trước
* **7C (Giao tờ chuyển nhượng cho Gerald, để ông tự quyết)** → `END_BITTERSWEET`

### S03 · Người thợ may đứng sát tường · 29s

*Giao áo tới tiệc: Từ `S01_PRESSURE`*

> Lily mang áo vest tới phòng tiệc Mayfair, treo lên giá áo cạnh tường rồi đứng lùi lại. Giữa sáu mươi vị khách, Celia nâng ly cảm ơn cô như một người làm công rồi vắt chiếc khăn choàng dạ hội của mình lên tay Lily mà không nhìn, như đưa cho cô gái giữ áo; Lily không khép tay, chiếc khăn trượt xuống mặt bục phủ khăn trắng. Túi ngực áo vẫn khâu kín. Ông Gerald nghiêng đầu ra hiệu về góc gửi áo sau tấm rèm nhung rồi lách đi.

**S03_A** (6s) — Toàn cảnh phòng tiệc Mayfair rực sáng: Lily đứng dựa tường gỗ cạnh giá áo treo chiếc áo vest trong túi vải, ông Gerald chờ bên bục nâng ly dưới đèn chùm.

**S03_B** (8s) — Ông Gerald bên bục chậm rãi quay đầu qua đám đông cho tới khi tìm thấy Lily ở bức tường xa, gương mặt tĩnh lặng. Lily khép môi, các ngón tay khẽ cuộn quanh chiếc thước dây trên cổ khi nhìn lại ông qua căn phòng.

**LILY (VO):** "Túi áo khâu kín như được dặn. Celia hay nói: đo hai lần, cắt một lần. Tôi đo ông ấy cho người khác."

**S03_C** (10s) — Celia ở bục phát biểu, nâng ly về phía Lily với vẻ bề trên trong khi khách xung quanh quay lại mỉm cười. Celia bên trái vắt chiếc khăn choàng lụa ngà viền lông lên cánh tay Lily mà không nhìn, như gọi cô gái giữ áo; nhẫn kim cương cắt vuông trên tay trái cô ta lộ rõ. Lily bên phải đứng im, khăn trượt xuống mặt bục.

**CELIA:** "Nâng ly mừng cô thợ may bé nhỏ, luôn đúng giờ. Lily, cầm giúp khăn choàng của tôi, ngoan nào."

**S03_D** (5s) — Ông Gerald nhìn Lily qua phòng tiệc, nghiêng đầu một chút về phía tấm rèm nhung của góc gửi áo rồi lách qua đám khách.

**[LỰA CHỌN 8]**
* **8A (Nín lặng, xem Celia định làm gì tiếp)** → `S03_TERMS`
* **8B (Lẻn theo Gerald tới góc gửi áo sau tấm rèm)** → `S03_COAT` *(đặt cờ LINING_DEED_FOUND · khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))*

### S02 · Mặt dây chuyền thật · 38s

*Poppy lên tiếng: Từ `S02_BRINK`*

> Poppy từ chối nói dối cho Celia và giơ chiếc mặt dây chuyền thật của mẹ cô, vẫn nằm trong ví cô cả tuần nay, trước khi Celia kịp bảo là đã đặt nó trong áo. Cô nói mình chưa biết trong túi áo có gì, chỉ biết đó không phải mẹ cô, và cô đã cố tình lạnh nhạt với Lily để Celia buông tha tiệm của bạn. Ông Gerald bước tới đứng ngang hàng Lily.

**S02_A** (9s) — Poppy bước lên bục, mở chiếc ví nhỏ và nhấc mặt dây chuyền vàng lên bằng sợi dây, giữa phòng tiệc im phăng phắc. Cận chiếc mặt dây chuyền vàng đung đưa trên các ngón tay Poppy.

**POPPY:** "Tôi không nói dối đâu, Celia. Mặt dây chuyền của mẹ tôi nằm trong ví suốt cả tuần."

**S02_B** (5s) — Celia cứng người, máu rút khỏi má, nụ cười tắt ngấm.

**S02_C** (8s) — Poppy nhìn thẳng vào Celia, giọng run mà không lùi.

**POPPY:** "Tới hôm nay tôi mới biết trong túi áo đó có gì. Tôi chỉ biết nó không phải mẹ tôi."

**S02_D** (7s) — Lily khép môi nhìn Poppy, Poppy khẽ gật đầu với bạn thân.

**LILY (VO):** "Một tháng im lặng. Cô ấy tự biến mình thành kẻ xấu để Celia buông tha tôi."

**S02_E** (9s) — Ông Gerald rời bục, bước tới đứng sát vai Lily, nhìn Lily chứ không nhìn Celia.

**GERALD:** "Em làm gì tiếp theo, Lily, tôi cũng đứng ngay cạnh em. Không lùi lại một bước nào."

**[LỰA CHỌN 9]**
* **9A (Phơi bày cả mẫu hình: Bath, Surrey và sợi chỉ)** → `S04_BROADCAST` *(cần cờ PRIOR_MARRIAGES_FOUND: đi 2A hoặc 5A)* · khi bị khóa: Cần tra hồ sơ hai tờ chuyển nhượng trước đây của Celia trước
* **9B (Đưa Celia cây bút để ký hủy tờ chuyển nhượng)** → `END_REDEEM` *(cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)* · khi bị khóa: Cần tháo chỉ lót áo để xem tờ giấy bên trong trước
* **9C (Để Gerald chấm dứt trong yên lặng rồi về tiệm)** → `END_BITTERSWEET`

### S04_BROADCAST · Sợi chỉ trên cổ tay · 51s

*Chứng minh bằng sợi chỉ: Từ `S02_BRINK`, `S02`*

> Lily nói về hai tờ chuyển nhượng ở Bath và Surrey, rồi chìa chiếc áo vest cho Celia; Celia lùi lại, không chịu chạm vào. Lily nắm cổ tay cô ta xoay dưới đèn chùm: móc vòng tay kim cương vẫn vướng vòng chỉ lụa xanh, khớp với chỗ lót áo bị kéo bung ở miệng túi. Celia quay sang công kích chuyện ông Gerald phải lòng bạn thân của con gái mình. Ông Gerald không né tránh; Poppy bước lên cạnh Lily và giơ mặt dây chuyền thật trước mắt Celia.

**S04_BROADCAST_A** (7s) — Lily bên trái chìa chiếc áo vest bằng hai vai áo về phía Celia bên phải; Celia lùi một bước, hai tay giơ lên tránh xa, cằm ngẩng cao. Celia giơ hai lòng bàn tay ra, từ chối chạm vào chiếc áo, ánh mắt cứng lại. Lily khép môi, từ từ hạ mắt xuống cổ tay Celia.

**S04_BROADCAST_B** (11s) — Lily đứng ở bục micro, nhìn thẳng về phía Celia, giọng rõ từng chữ. Cả phòng tiệc quay đầu từ Lily sang Celia, tiếng xì xào dâng lên giữa các bàn tiệc.

**LILY:** "Bath. Surrey. Cùng văn phòng luật, cùng dòng làm chứng, đều do thợ may chú rể ký. Tôi được định làm người thứ ba."

**S04_BROADCAST_C** (8s) — Lily bên trái nắm cổ tay Celia bên phải và xoay ngửa dưới ánh đèn chùm; Celia mím chặt môi; cả hai gương mặt đều trong khung. Cận cổ tay trong ống tay áo satin sâm panh: vòng tay kim cương vẫn móc một vòng chỉ lụa xanh ở một chấu đá. Cận miệng túi lót áo vest: lớp lụa nhăn lại đúng chỗ một vòng chỉ bị kéo bung, cùng màu xanh với vòng chỉ trên vòng tay.

**S04_BROADCAST_D** (7s) — Lily bình tĩnh, giọng thấp, một tay vẫn nâng cổ tay Celia ngoài khung.

**LILY:** "Sợi chỉ lụa xanh của tôi, mắc trên vòng tay cô. Chính cô đã nhét cái túi đó vào."

**S04_BROADCAST_E** (10s) — Celia chỉ thẳng tay về phía ông Gerald, giọng lạc đi giữa phòng tiệc. Mắt Poppy chuyển từ Celia sang bố rồi sang Lily, môi hé, không nói gì.

**CELIA:** "Một sợi chỉ! Còn Gerald thì sao? Ba bộ vest trong sáu tháng, chỉ để ngắm bạn thân của con gái!"

**S04_BROADCAST_F** (8s) — Ông Gerald không né tránh, mắt chuyển chậm sang Lily. Poppy bước lên cạnh Lily, giơ chiếc mặt dây chuyền vàng thật của mẹ ra trước mắt Celia, không nói một lời; cằm cô vững.

**[LỰA CHỌN 10]**
* **10A (Hỏi thẳng Gerald: cô ta nói có đúng không?)** → `S06_BOSS_SHOWDOWN`
* **10B (Dừng ở đây, để Gerald chấm dứt trong yên lặng)** → `END_BITTERSWEET_S04`

### S03_TERMS · Cây bút ở bàn phụ · 33s

*Sau lời nâng ly: Từ `S03`*

> Ở bàn phụ cạnh bục, Celia chắn đường Lily, chìa bút và giấy xác nhận làm chứng: chỉ cần ký xác nhận đã chứng kiến ông Gerald ký thỏa thuận hôn nhân thì tiền thuê tiệm mười năm được trả đủ. Lily chưa từng thấy ông ký gì. Poppy đi ngang, khẽ dặn cô còn dám nhìn bố mình vào ngày mai không.

**S03_TERMS_A** (10s) — Celia bước vào lối đi của Lily ở bàn phụ cạnh bục, chìa cây bút máy cùng giấy xác nhận đóng dấu. Cận ô làm chứng còn trống trên giấy xác nhận, ngòi bút vàng lơ lửng phía trên.

**CELIA:** "Ký ở đây, Lily. Cô chứng kiến Gerald ký thỏa thuận. Chỉ thủ tục. Mười năm tiền thuê, tôi trả."

**S03_TERMS_B** (9s) — Lily khép môi, nhìn thẳng vào mắt Celia ở khoảng cách rất gần mà không chớp mắt.

**LILY (VO):** "Tôi chưa từng thấy ông ấy ký gì cả. Cô ta không mua một bộ vest. Cô ta mua tên của tôi."

**S03_TERMS_C** (8s) — Poppy cầm ly của chính mình đi ngang bàn phụ, dừng nửa bước và nói khẽ mà không ngoái đầu.

**POPPY:** "Dù tối nay cậu ký gì, Lily, hãy chắc là ngày mai cậu còn dám nhìn thẳng vào mắt bố tớ."

**S03_TERMS_D** (6s) — Lily bên trái và Celia bên phải đối diện qua bàn phụ, cây bút máy lơ lửng trên giấy xác nhận; bàn tay kia của Celia đè một bản hợp đồng thuê tiệm gấp đôi xuống mặt bàn; cả hai gương mặt đều trong khung.

**[LỰA CHỌN 11]**
* **11A (Im lặng ký để giữ tiệm may)** → `END_KARMA` *(khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))*
* **11B (Gọi Gerald lại, tự mở áo ra xem)** → `S03_COAT` *(đặt cờ LINING_DEED_FOUND · khi CHƯA có cờ LINING_DEED_FOUND (1A / 3A / 6B / 8B / 11B))*

### S03_COAT · Sau tấm rèm nhung · 37s

*Theo Gerald tới góc gửi áo: Từ `S03`, `S03_TERMS`*

> Trong góc gửi áo vắng sau tấm rèm nhung, ông Gerald đặt chiếc áo xuống quầy và nhờ Lily mở lớp lót để ông thấy thứ Celia đã đặt trên ngực mình. Lily rút ra tờ chuyển nhượng; ông Gerald nhận ra chữ ký của chính mình trong xấp giấy hôn nhân mà Celia từng lật từng trang cho ông ký, trang chín ông chưa từng đọc.

**S03_COAT_A** (6s) — Ông Gerald bên trái kéo kín tấm rèm nhung sau lưng Lily bên phải, đặt chiếc áo vest trong túi vải lên quầy vắng; không còn ai quanh đó.

**S03_COAT_B** (11s) — Ông Gerald nhìn thẳng Lily trong góc gửi áo vắng, giọng trầm và rõ. Cận bàn tay ông Gerald ấn phẳng lên ngực chiếc áo gi-lê xanh đậm, đúng chỗ trái tim.

**GERALD:** "Celia bảo túi này giữ mặt dây chuyền của vợ quá cố. Mở ra đi, Lily. Tôi muốn thấy thứ nằm trên ngực mình."

**S03_COAT_C** (12s) — Lily khép môi, luồn dao tháo chỉ dưới các mũi chỉ lược trắng ở lót ngực áo trên quầy. Cận tờ chuyển nhượng được rút ra khỏi túi nhung, một vòng chỉ lụa xanh bị kéo bung nhăn ở miệng túi lót.

**LILY (VO):** "Không phải mặt dây chuyền. Tờ chuyển nhượng Halloran & Wray: nhà xuất bản và căn nhà của Gerald sang tay Celia. Dòng làm chứng trống. Lụa xanh của tôi mắc trên vòng tay cô ta."

**S03_COAT_D** (8s) — Ông Gerald nhìn chằm chằm chữ ký của chính mình trên tờ chuyển nhượng, quai hàm siết lại.

**GERALD:** "Một xấp giấy tờ hôn nhân, tháng trước. Celia lật từng trang cho tôi ký. Trang chín tôi chưa từng đọc."

**[LỰA CHỌN 12]**
* **12A (Theo Gerald ra phòng tiệc, phơi bày trước mọi người)** → `S02_BRINK` *(cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)* · khi bị khóa: Cần tháo chỉ lót áo để xem tờ giấy bên trong trước
* **12B (Để Gerald chấm dứt trong yên lặng, không ầm ĩ)** → `END_BITTERSWEET`

### S06_BOSS_SHOWDOWN · Thẩm định viên đá · 50s

*Đối diện tình cảm thật: Từ `S04_BROADCAST`*

> Ông Gerald công khai thừa nhận ông đặt may ba bộ lễ phục chỉ để có cớ đến tiệm gặp Lily, trước mặt cả Poppy. Rồi ông quay sang Celia và nắm cổ tay cô ta. Celia giằng, hét bảo buông ra; ông Gerald mở khóa và nhấc chiếc vòng khỏi cổ tay cô ta. Lily dùng mũi kéo bẩy một chấu: viên đá bật ra, rơi xuống mặt bục đá cẩm thạch, mẻ một mảnh trắng nhỏ, xỉn như thủy tinh. Celia lao tới giật lại vòng; nó đứt tung trong tay cô ta, đá văng giữa giày khách. Ông Gerald nhặt một viên: thủy tinh. Lily hiểu vì sao Celia cần một người thợ may chịu ký tên.

**S06_BOSS_SHOWDOWN_A** (10s) — Ông Gerald nhìn thẳng Lily giữa phòng tiệc, giọng trầm và rõ. Poppy ở bàn đầu hé môi, các ngón tay siết chặt chiếc ví cầm tay khi nghe bố nói.

**GERALD:** "Cô ta nói đúng. Tôi không cần ba bộ vest, Lily. Tôi chỉ cần mỗi tuần một giờ trong tiệm em."

**S06_BOSS_SHOWDOWN_B** (8s) — Lily khép môi, ôm chiếc áo vest vào ngực, mắt không rời ông Gerald ngoài khung. Poppy nhìn bố rồi nhìn Lily, môi mím, mắt ươn ướt, một tay đưa lên che nửa miệng. Ông Gerald đứng yên, mắt không rời Lily, như người đã chờ rất lâu và sẵn sàng chờ thêm; rồi ông quay sang Celia, bàn tay khép lại quanh cổ tay cô ta.

**LILY (VO):** "Mỗi vòng đo tôi lấy, mỗi đường kim tôi ghim, ông ấy đều chờ tôi ngước mắt lên khỏi tấm vải."

**S06_BOSS_SHOWDOWN_C** (9s) — Celia ngẩng cằm, giật cổ tay đeo vòng kim cương khỏi bàn tay ông Gerald ngoài khung, mặt giận dữ. Ông Gerald bên trái giữ chắc cổ tay Celia bên phải trong lòng bàn tay, ngón cái tìm khóa vòng; Celia xoay mặt đi, vẫn giằng; cả hai gương mặt đều trong khung.

**CELIA:** "Bỏ tay khỏi vòng của bà nội tôi! Sợi chỉ chẳng chứng minh gì! Buông tôi ra, Gerald!"

**S06_BOSS_SHOWDOWN_D** (5s) — Ông Gerald bên trái mở khóa và nhấc chiếc vòng kim cương khỏi cổ tay Celia đang giằng, đặt vào lòng bàn tay; mắt Celia bên phải bắt đầu dao động; cả hai gương mặt đều trong khung. Cận mũi kéo đồng của Lily (cặp treo ở thắt lưng) bẩy một chấu của chiếc vòng trong lòng bàn tay; viên đá rơi xuống mặt đá cẩm thạch trắng, mẻ một mảnh nhỏ, xỉn không một tia sáng.

**S06_BOSS_SHOWDOWN_D2** (4s) — Celia bên phải giật chiếc vòng khỏi lòng bàn tay ông Gerald bên trái; nó đứt tung trong nắm tay cô ta, những viên đá trong suốt văng lăn giữa giày khách đang lùi; cả hai gương mặt đều trong khung.

**S06_BOSS_SHOWDOWN_E** (6s) — Ông Gerald giơ một viên đá giữa ngón cái và ngón trỏ lên dưới đèn chùm: viên đá vẫn xỉn, không một tia lửa; mắt ông chuyển sang Celia.

**GERALD:** "Thủy tinh. Cô bảo chúng là của bà nội cô để lại."

**S06_BOSS_SHOWDOWN_F** (8s) — Cận một viên đá xỉn nằm trong lòng bàn tay mở, không một tia lửa. Celia nhìn xuống cổ tay trần của mình rồi những viên đá quanh chân, môi hé, không còn lời nào. Cả phòng tiệc lùi lại, mở một vòng sàn gỗ trống quanh Lily và Celia giữa những viên đá xỉn.

**LILY (VO):** "Cạn túi, đeo toàn thủy tinh. Cô ta cần chữ ký của một người thợ may. Thợ may thì dễ bị dọa."

**[LỰA CHỌN 13]**
* **13A (Đặt một viên đá vào lòng bàn tay Celia và bảo cô ta đo hai lần)** → `END_TRUE_SUPREME`
* **13B (Đưa Celia cây bút để ký hủy tờ chuyển nhượng)** → `END_REDEEM` *(cần cờ LINING_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 8B hoặc 11B)* · khi bị khóa: Cần tháo chỉ lót áo để xem tờ giấy bên trong trước

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Giữ tiệm, thả Celia *(Bittersweet)*

Lily ấn tờ chuyển nhượng vào tay ông Gerald. Ông hủy lễ đính hôn, gạch bỏ giấy xác nhận làm chứng và thanh toán tiền thuê tiệm Savile Row. Poppy nhìn Lily rồi nhìn bố, hiểu cái giá của sự yên lặng. Lily giữ được tiệm và ông Gerald giữ được thể diện, nhưng không ai tố cáo Celia, và cô ta đã mỉm cười với một người góa vợ khác giữa những vị khách còn nán lại.

**END_BITTERSWEET_A** (8s) — Phòng tiệc Mayfair một giờ sau: ông Gerald bước lên bục với tờ chuyển nhượng gấp trong một tay và cây bút máy trong tay kia, Lily đứng sát bên; vài vị khách im lặng chờ dưới đèn chùm. Cận các ngón tay Lily khép bàn tay ông Gerald quanh tờ chuyển nhượng ông đã cầm, cạnh chiếc khuy măng sét bạc. Ông Gerald gạch một đường mực chéo đậm lên giấy xác nhận đóng dấu bằng bút máy.

**LILY (VO):** "Mayfair, một giờ sau."

**END_BITTERSWEET_B** (10s) — Ông Gerald bên trái đưa giấy xác nhận đã gạch cho Lily bên phải, cô ôm chiếc áo vest gấp trên cánh tay, chuẩn bị ra về. Lily khép môi, nhìn xuống giấy xác nhận đã gạch trong tay, hiểu cái giá của sự yên lặng.

**GERALD:** "Đính hôn hủy rồi. Tiền thuê của em đã trả đủ. Nhưng không ai tố cáo, cô ta sẽ làm lại."

**END_BITTERSWEET_C** (6s) — Poppy nhìn Lily rồi nhìn bố, môi mím lại, như người vừa hiểu cái giá của sự yên lặng.

**END_BITTERSWEET_D** (12s) — Lily khép môi bước ra cửa phòng tiệc, phía xa sau lưng cô Celia đang nâng ly với một quý ông lớn tuổi. Celia đứng một mình bên bàn buffet gần cửa, tay cầm ly sâm panh mới, mỉm cười ấm áp với một quý ông góa vợ tóc bạc ngoài khung; hai vị khách gần đó xì xào về lễ đính hôn đã hủy rồi dời đi.

**LILY (VO):** "Tiệm may của tôi trụ vững, và Gerald giữ được thể diện. Sau lưng tôi, Celia đã mỉm cười với một người góa vợ khác. Lần tới, tôi sẽ đi đến cùng."

*Sau kết cục: Chơi lại từ đầu → `S01` · [⏪ Tìm bằng chứng còn thiếu] Tra hồ sơ Halloran & Wray → `S01_CLUE_HUB`*

#### END_REDEEM · REDEMPTION ENDING – Chữ ký dưới đèn chùm *(Redemption)*

Ông Gerald đặt tay lên tờ chuyển nhượng và bảo Celia hủy nó đi, nếu không ông sẽ đọc to từng trang ông đã ký. Celia nhận cây bút Lily đưa, ký giấy hủy tờ chuyển nhượng trước mặt cả gia đình nhà Ashworth và hứa rời London trong đêm. Ông Gerald xé đôi tờ chuyển nhượng. Poppy kéo ghế mời Lily ngồi bàn chính cùng hai cha con, nhưng ở cuối phòng, một người đàn ông tóc bạc mặc áo khoác đen lặng lẽ theo dõi bàn chính rồi bước ra mưa.

**END_REDEEM_A** (6s) — Ông Gerald đặt lòng bàn tay phẳng lên tờ chuyển nhượng, mắt nhìn thẳng Celia ngoài khung; sau lưng ông, cả phòng đã im bặt, mọi ánh mắt đổ về phía cô ta.

**GERALD:** "Hủy nó đi, Celia, không thì tôi đọc to từng trang tôi đã ký."

**END_REDEEM_B** (10s) — Celia bên trái, tái nhợt và không còn nụ cười, cúi xuống ký tờ hủy bỏ; Lily bên phải giữ phẳng tờ giấy; tay và cổ tay hai người nằm dưới mép khung hình. Cận dòng ký trên tờ hủy bỏ khi ngòi bút hoàn tất chữ ký bằng mực xanh; chỉ thấy ngòi bút và hai đầu ngón tay.

**CELIA:** "Được. Tôi sẽ hủy nó. Đưa tôi cây bút, tối nay tôi rời London."

**END_REDEEM_C** (6s) — Ông Gerald nắm hai đầu tờ chuyển nhượng bằng hai tay, quai hàm siết lại, chuẩn bị kéo làm đôi. Cận hai nửa tờ chuyển nhượng nằm tách rời trên mặt bục phủ khăn trắng.

**END_REDEEM_D** (8s) — Poppy tự tay kéo chiếc ghế ở bàn chính ra và ngước nhìn Lily, ấm áp, cởi mở.

**POPPY:** "Tớ lạnh nhạt với cậu để cô ta tha cho tiệm của cậu thôi. Tối nay ngồi cùng bố con tớ nhé, Lily."

**END_REDEEM_E** (11s) — Lily khép môi, vắt chiếc áo vest đã may xong lên lưng ghế rồi ngồi xuống bàn chính. Ở cánh cửa đôi cuối phòng, một người đàn ông tóc bạc mặc áo khoác đen, tay cầm cặp tài liệu da, nhìn bàn chính một nhịp dài rồi quay ra ngoài mưa.

**LILY (VO):** "Celia giữ lời, rời London. Còn Halloran & Wray, tôi chợt nhận ra, chưa hề rời đi."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET_S04 · BITTERSWEET ENDING – Không hậu quả, không lời xin lỗi *(Bittersweet)*

Cả phòng đã nghe Bath, Surrey và sợi chỉ trên vòng tay. Khách lùi lại, bỏ trống một vòng sàn quanh Celia tái nhợt; ông Gerald hủy lễ đính hôn trước mặt mọi người và trả tiền thuê tiệm mười năm cho Lily. Không ai bị trừng phạt, không có lời xin lỗi: Celia chỉ cần tìm một căn phòng chưa biết chuyện.

**END_BITTERSWEET_S04_A** (7s) — Khách lùi lại, bỏ trống một vòng sàn gỗ quanh Celia đang đứng tái nhợt ở bục; cô với lấy ly sâm panh mà không ai chạm ly với cô.

**END_BITTERSWEET_S04_B** (10s) — Ông Gerald nhìn thẳng Celia, giọng trầm, không to tiếng. Celia môi mím chặt, mặt tái, bàn tay siết vòng kim cương nhưng không đáp.

**GERALD:** "Đính hôn kết thúc rồi, Celia. Ai ở đây cũng nghe lý do. Tiền thuê của Lily đã trả mười năm."

**END_BITTERSWEET_S04_C** (11s) — Celia một mình đi dọc giữa hai hàng khách giữ khoảng cách, cằm ngẩng, không ai chào. Lily khép môi nhìn theo, tay vẫn ôm chiếc áo vest vào ngực.

**LILY (VO):** "Không ai trừng phạt cô ta, không ai xin lỗi. Cả phòng đã biết, nhưng Celia chỉ cần tìm một căn phòng chưa biết. Lần tới, tôi báo trước căn phòng kế tiếp."

*Sau kết cục: Quay lại, hỏi thẳng Gerald → `S06_BOSS_SHOWDOWN` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Đường chỉ khâu mù *(Karma)*

Lily im lặng ký làm chứng. Celia lập tức thò hai ngón tay vào lớp lót chiếc áo vest, rút tờ chuyển nhượng ra khỏi túi nhung rồi kẹp giấy xác nhận đã ký vào dòng làm chứng của nó. Sáng hôm sau toàn bộ nhà xuất bản và dinh thự Ashworth sang tên Celia, ông Gerald ôm thùng sách rời khỏi căn nhà của chính mình, Poppy quay lưng với Lily ở cửa khi bố đi qua, còn Lily nhớ mình đã nghe giấy sột soạt trước khi ký.

**END_KARMA_A** (5s) — Cận ngòi bút máy hoàn tất chữ ký làm chứng trong ô trống của giấy xác nhận.

**END_KARMA_B** (11s) — Celia đến giá áo, lấy chiếc kéo nhỏ mạ vàng trong ví cắt chỉ lược khâu kín lớp lót, rồi thò hai ngón tay đỏ rút túi nhung cùng tờ chuyển nhượng gấp ra. Cận móng đỏ của Celia kẹp giấy xác nhận đã ký vào tờ chuyển nhượng: ô làm chứng của giấy xác nhận, nay có chữ ký của Lily, nằm sát ngay dưới dòng làm chứng của tờ chuyển nhượng.

**CELIA:** "Đường may tuyệt lắm, cưng. Có người làm chứng, nhà xuất bản và căn nhà là của tôi. Bảo vệ giúp Gerald dọn đồ."

**END_KARMA_C** (12s) — Phòng tiệc tối đèn: ông Gerald ôm thùng sách các tông đi giữa hai người đàn ông áo đen; ở cửa xa, Poppy quay lưng lại với căn phòng khi bố cô đi qua, không nhìn theo. Lily khép môi, đứng một mình, nhìn chiếc áo vest trên giá với túi ngực đã trống, miệng túi há ra.

**LILY (VO):** "Tôi đã thề không ký thứ mình chưa đọc. Vậy mà tôi vẫn ký, và Gerald mất sạch. Tôi không dám nhìn thẳng mắt ông. Lần sau, tôi sẽ tháo lớp lót ra trước."

*Sau kết cục: Quay lại tháo chỉ lót áo kiểm tra → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Chiếc khăn của Celia *(True)*

Lily đặt một viên đá thủy tinh vào lòng bàn tay Celia, khép các ngón tay cô ta lại: "Đo hai lần, cô Fenwick." Ông Gerald tháo chiếc nhẫn đính hôn kim cương cắt vuông khỏi tay Celia, đặt lên chiếc khăn choàng lụa mà cô ta từng quẳng cho Lily như gọi cô gái giữ áo, rồi chìa lại cho cô ta. Sáu mươi vị khách lần lượt đặt ly xuống, quay lưng; Celia quỳ trên sàn gỗ nhặt từng viên đá thủy tinh của chính mình mà không ai cúi xuống giúp, chiếc khăn và chiếc nhẫn bị bỏ lại trên bục. Poppy nói vì sao cô lạnh nhạt cả tháng, rồi đặt mặt dây chuyền thật của mẹ vào tay Lily. Ông Gerald trả tiền thuê tiệm mười năm, kéo thêm một chiếc ghế sát bàn cắt, nửa tờ chuyển nhượng bị xé nằm trong thùng rác. Sáng hôm sau chuông tiệm lại reo: Poppy dẫn theo hai người thợ may, mang những trang giấy của các thợ may đi trước.

**END_TRUE_SUPREME_A** (7s) — Lily bên trái đặt một viên đá thủy tinh xỉn vào lòng bàn tay Celia bên phải rồi khép các ngón tay cô ta lại; cổ tay Celia trần; cả hai gương mặt đều trong khung. Cận bàn tay đàn ông tháo chiếc nhẫn kim cương cắt vuông khỏi ngón áp út trái của một người phụ nữ và đặt lên nếp chiếc khăn choàng lụa gấp trên bục.

**LILY:** "Đo hai lần, cô Fenwick."

**END_TRUE_SUPREME_B** (9s) — Ông Gerald bên trái chìa chiếc khăn choàng gấp, nhẫn nằm trên nếp khăn, về phía Celia bên phải; cô ta đứng cứng đờ, cổ tay trần buông bên người. Gương mặt Celia căng và lạnh, môi mím chặt, không còn nụ cười, mắt nhìn chiếc nhẫn trên khăn.

**GERALD:** "Cô chìa khăn cho Lily như đưa cho cô gái giữ áo. Nhận lại đi, Celia."

**END_TRUE_SUPREME_C** (7s) — Khách bên các bàn tiệc phủ khăn trắng lần lượt hạ ly xuống và đặt lên bàn, từng người một. Từ sau bục: khách lần lượt quay lưng, khép lại thành một bức tường lưng quay đi. Giữa những tấm lưng quay đi, Celia quỳ trên sàn gỗ nhặt từng viên đá thủy tinh, cổ tay trần; không ai nhìn, không ai giúp; chiếc khăn có nhẫn nằm lại trên bục phía sau.

**END_TRUE_SUPREME_D** (11s) — Poppy bên trái đặt chiếc mặt dây chuyền vàng nhỏ vào lòng bàn tay mở của Lily bên phải; mắt Poppy sáng long lanh; cả hai gương mặt đều trong khung. Lily khép các ngón tay quanh mặt dây chuyền, khép môi, mắt ươn ướt.

**POPPY:** "Tớ lạnh nhạt để cô ta tha tiệm cho cậu. Mặt dây chuyền của mẹ tớ đây. Khâu lên ngực bố tớ nhé, Lily."

**END_TRUE_SUPREME_E** (10s) — Cận bàn tay ông Gerald kéo một chiếc ghế gỗ thứ hai sát bàn cắt trong ánh sáng sáng mưa; trên bàn có biên lai tiền thuê đã đóng dấu trả đủ, trong thùng rác là hai nửa tờ chuyển nhượng bị xé. Lily khép môi, xỏ kim khâu mặt dây chuyền vàng vào lớp lót ngực chiếc áo vest trên bàn cắt trong ánh sáng sáng mưa.

**LILY (VO):** "Tôi tưởng đó là đường may cuối cùng. Gerald trả tiền thuê tiệm mười năm cho tôi, rồi kéo thêm một chiếc ghế."

**END_TRUE_SUPREME_F** (11s) — Cửa tiệm mở ra ngoài mưa: Poppy đứng ở ngưỡng cửa, sau lưng cô là một người đàn ông lớn tuổi và một người phụ nữ tóc muối tiêu, mỗi người đeo một chiếc thước dây vàng quanh cổ và ôm một cặp hồ sơ da cũ sát ngực.

**LILY (VO):** "Poppy đã tìm họ từ sau đám tang. Rồi chuông cửa tiệm reo, và họ mang theo những trang giấy của các thợ may khác."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

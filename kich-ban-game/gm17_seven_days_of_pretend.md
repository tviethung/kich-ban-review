# KỊCH BẢN PHÂN NHÁNH — SEVEN DAYS OF PRETEND: BẢY NGÀY ĐÓNG KỊCH TRƯỚC ỐNG KÍNH

> Bản kịch bản game `GM17` (`kich-ban-game/17_seven_days_of_pretend`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *SEVEN DAYS OF PRETEND*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Tình cấm kỵ, hợp đồng hẹn hò giả, hậu trường truyền hình trực tiếp · Mỹ · Los Angeles · Hợp đồng hẹn hò giả và sóng truyền hình trực tiếp

**Cơ chế:** kịch bản game GM17 · 13 cảnh, 6 kết cục, 13 lựa chọn · 2 cờ: `wire_history_read`, `recording_found` · 1 lượt chơi 190–431s (trung vị 313.5s)

**Cấu trúc:** Hợp đồng bạn trai giả cứu được sóng sáng mai, hay chính là cái bẫy Rhys giăng sẵn để lật tẩy cô trên truyền hình trực tiếp?

> Trước giờ lên sóng buổi sáng ở Los Angeles, MC truyền hình Tessa Monroe bị tung tin bêu xấu và nhận thông báo đình chỉ theo điều khoản đạo đức. Quản lý Rhys đưa cô bản hợp đồng thuê vệ sĩ Dorian Kane đóng bạn trai bảy ngày giá 50.000 đô để cứu sóng, nhưng đó chính là cái bẫy: hợp đồng giả là bằng chứng cô nói dối khán giả, và anh ta đã bán ghế của cô cho đài Apex. Dorian chỉ có điều khoản bốn: tay chỉ được nắm khi đèn báo ghi hình còn đỏ.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `wire_history_read` | Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước |
| `recording_found` | Cần nghe bản ghi số bốn của bộ thu âm cài áo trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Hợp đồng bảy ngày"]
    S01 --> C1{"LỰA CHỌN 1: Hợp đồng bảy ngày"}
    C1 -->|"1A · Lật nắp sau hồ sơ, xem thứ Dorian vừa gõ vào (đặt cờ WIRE_HISTORY_READ)"| S01_INSPECT
    C1 -->|"1B · Đẩy thông báo đình chỉ trả lại Rhys"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Lịch sử chuyển khoản"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Lịch sử chuyển khoản"}
    C2 -->|"2A · Bật bộ thu âm cài áo từ buổi tổng duyệt, nghe bản ghi số bốn (đặt cờ RECORDING_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Quay ra khi nghe tiếng đồng nghiệp Blair bước vào"| S01_PRESSURE
    S01_TAUNT["S01_TAUNT · Thông báo đình chỉ"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Thông báo đình chỉ"}
    C3 -->|"3A · Lật nắp sau hồ sơ, xem thứ Dorian vừa gõ vào (đặt cờ WIRE_HISTORY_READ)"| S01_INSPECT
    C3 -->|"3B · Chờ xem đồng nghiệp Blair mang tin gì từ nhà đài"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Đoạn thu âm bản ghi số bốn"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Đoạn thu âm bản ghi số bốn"}
    C4 -->|"4A · Ký hợp đồng, ra trường quay, giơ bằng chứng ngay (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| S02_BRINK
    C4 -->|"4B · Ký hợp đồng, đóng cặp đôi hoàn hảo để chờ thời cơ"| S03
    S01_PRESSURE["S01_PRESSURE · Sáu tiếng trước giờ lên sóng"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Sáu tiếng trước giờ lên sóng"}
    C5 -->|"5A · Ký hợp đồng bảy ngày ngay để giữ ghế"| S03
    C5 -->|"5B · Mở nắp sau hồ sơ ra đọc kỹ trước khi ký (đặt cờ WIRE_HISTORY_READ · khi CHƯA có cờ WIRE_HISTORY_READ (1A / 3A / 5B / 7B))"| S01_INSPECT_B
    C5 -->|"5C · Chờ Blair ra ngoài, bật bộ thu âm cài áo nghe bản ghi số bốn (đặt cờ RECORDING_FOUND · cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| S01_CLUE_HUB
    S02_BRINK["S02_BRINK · Biên nhận mười hai ngàn đô"]
    S02_BRINK --> C6{"LỰA CHỌN 6: Biên nhận mười hai ngàn đô"}
    C6 -->|"6A · Nghe Blair nói vì sao cô ấy đứng dậy (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| S02
    C6 -->|"6B · Ôm Rhys ngay dưới đèn đỏ, gài bộ thu âm vào túi áo anh ta (cần cờ RECORDING_FOUND: đi 2A hoặc 5C hoặc 8A)"| S04_BROADCAST
    C6 -->|"6C · Dồn Rhys trước mặt luật sư nhà đài: bắt anh ta đọc to dòng chuyển khoản trên só… (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B · khi CHƯA có cờ RECORDING_FOUND (2A / 5C / 8A))"| END_REDEEM
    S03["S03 · Đôi tình nhân trước ống kính"]
    S03 --> C7{"LỰA CHỌN 7: Đôi tình nhân trước ống kính"}
    C7 -->|"7A · Giữ nụ cười tới giờ nghỉ quảng cáo"| S03_TERMS
    C7 -->|"7B · Nghiêng sang Dorian, hỏi nhỏ qua nụ cười: sao anh gõ vào bìa hồ sơ? (đặt cờ WIRE_HISTORY_READ · khi CHƯA có cờ WIRE_HISTORY_READ (1A / 3A / 5B / 7B))"| S03_WHISPER
    C7 -->|"7C · Bước ra giữa trường quay, giơ biên nhận trước máy quay ngay khi đèn đỏ bật (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| S02_BRINK
    S01_INSPECT_B["S01_INSPECT_B · Biên nhận dưới mắt Blair"]
    S01_INSPECT_B --> C8{"LỰA CHỌN 8: Biên nhận dưới mắt Blair"}
    C8 -->|"8A · Chờ Blair ra ngoài, bật bộ thu âm cài áo nghe bản ghi số bốn (đặt cờ RECORDING_FOUND)"| S01_CLUE_HUB
    C8 -->|"8B · Ký hợp đồng bảy ngày ngay để giữ ghế"| S03
    S02["S02 · Người gửi bằng chứng nặc danh"]
    S02 --> C9{"LỰA CHỌN 9: Người gửi bằng chứng nặc danh"}
    C9 -->|"9A · Bước tới ôm Rhys dưới đèn đỏ, gài bộ thu âm vào túi áo anh ta (cần cờ RECORDING_FOUND: đi 2A hoặc 5C hoặc 8A)"| S04_BROADCAST
    C9 -->|"9B · Bắt Rhys đọc to lời thú nhận trên sóng, với Blair và luật sư nhà đài đang nhìn (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B · khi CHƯA có cờ RECORDING_FOUND (2A / 5C / 8A))"| END_REDEEM
    C9 -->|"9C · Gật đầu, lặng lẽ từ chức để trang sáu nằm yên và đổi lấy tờ hủy đình chỉ"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Cái ôm dưới đèn đỏ"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Cái ôm dưới đèn đỏ"}
    C10 -->|"10A · Thách Rhys đọc bản hợp đồng bảy ngày cho cả nước nghe"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Dùng lúc cả nước vừa nghe anh ta: bắt Rhys đọc to dòng chuyển khoản trước luật… (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| END_REDEEM
    S03_TERMS["S03_TERMS · Tai nghe của Rhys"]
    S03_TERMS --> C11{"LỰA CHỌN 11: Tai nghe của Rhys"}
    C11 -->|"11A · Đeo tai nghe của Rhys để kịp lên sóng (khi CHƯA có cờ WIRE_HISTORY_READ (1A / 3A / 5B / 7B))"| END_KARMA
    C11 -->|"11B · Giơ biên nhận chuyển khoản của Rhys trước máy quay (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| S02_BRINK
    C11 -->|"11C · Gỡ micro cài áo, bỏ đi trước khi đèn đỏ bật"| END_WALKOUT
    S03_WHISPER["S03_WHISPER · Lời thì thầm dưới đèn"]
    S03_WHISPER --> C12{"LỰA CHỌN 12: Lời thì thầm dưới đèn"}
    C12 -->|"12A · Giơ biên nhận chuyển khoản trước ống kính ngay khi đèn đỏ bật (cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)"| S02_BRINK
    C12 -->|"12B · Giữ nụ cười tới giờ nghỉ quảng cáo"| S03_TERMS
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Tấm séc chưa từng rút"]
    S06_BOSS_SHOWDOWN --> C13{"LỰA CHỌN 13: Tấm séc chưa từng rút"}
    C13 -->|"13A · Tự kể hết sự thật với khán giả, kể cả phần của mình"| END_TRUE_SUPREME
    C13 -->|"13B · Nói dối thêm lần cuối: anh ấy là bạn trai thật của tôi"| END_PRETEND
    END_REDEEM(["REDEMPTION ENDING · Lời thú nhận trước máy quay"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Giữ sạch tên, mất ghế"])
    END_KARMA(["BAD ENDING (KARMA) · Đọc lời kẻ khác trên sóng"])
    END_WALKOUT(["SPECIAL ENDING · Chiếc ghế trống"])
    END_TRUE_SUPREME(["TRUE ENDING · Bảy ngày nói thật"])
    END_PRETEND(["SPECIAL ENDING · Vở kịch ăn khách"])
```

### Tuyến nhân vật
* **Tessa:** MC truyền hình bị tung tin giả / Nữ chính
* **Dorian:** Vệ sĩ được thuê đóng bạn trai bảy ngày, chưa rút tấm séc nào
* **Rhys:** Quản lý lâu năm bán ghế của Tessa cho đài đối thủ, giăng bẫy hợp đồng giả
* **Blair:** Đồng nghiệp dẫn chung tưởng ganh ghét nhưng âm thầm gửi bằng chứng và giới thiệu Dorian

**Chủ đề:** Trước ống kính ai cũng có thể diễn, chỉ người không nhận tiền mới ở lại thật lòng

---

### S01 · Hợp đồng bảy ngày · 37s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Rhys đập thông báo đình chỉ lên bản hợp đồng bạn trai bảy ngày: ký, hoặc tám giờ sáng mai Tessa mất ghế MC. Anh ta giới thiệu vệ sĩ Dorian và đọc điều khoản bốn: chỉ được chạm vào nhau khi đèn đỏ máy quay còn sáng. Dorian chỉ nói một câu, bảo cô đọc trang sau của bìa hồ sơ vì có người đã trả tiền cho tin đồn, và nụ cười của Rhys đứng lại.

**S01_A** (7s) — Rhys đập bàn tay xuống tờ thông báo đình chỉ có dấu đỏ, kéo nó đè lên bìa hợp đồng bảy ngày, người rướn về phía Tessa ngoài khung. Tessa khép môi, nhìn xuống chiếc điện thoại nằm cạnh tờ thông báo; màn hình hiện tiêu đề tin đồn về cô.

**RHYS:** "Ký thuê bạn trai đi. Tám giờ sáng mai em thành tin giật gân."

**S01_B** (11s) — Tessa khép môi, nhìn xuống bìa hồ sơ hợp đồng trước mặt, không đưa tay chạm vào. Cận cây bút đen lăn chậm tới tấm séc ghim trên hợp đồng rồi dừng lại sát nó.

**TESSA (VO):** "Một tấm ảnh ghép, chương trình của tôi lâm nguy. Cách của quản lý tôi: thuê một người đàn ông yêu tôi trước ống kính. Bảy ngày. Năm mươi ngàn đô."

**S01_C** (10s) — Rhys bên trái giơ tay giới thiệu Dorian bên phải đang đứng cạnh tường kính, quay nửa lưng nhìn xuống thành phố. Dorian quay khỏi cửa kính, mắt xám thép lướt tới bìa hồ sơ trên đảo bếp, không cười.

**RHYS:** "Dorian là vệ sĩ giỏi nhất anh tìm được. Điều khoản bốn: chỉ được chạm vào nhau khi đèn đỏ máy quay còn sáng."

**S01_D** (9s) — Dorian đứng bên đảo bếp, gõ hai lần bằng hai ngón tay lên nắp sau bìa hồ sơ, nói khẽ. Nụ cười của Rhys đứng lại, mắt liếc từ bìa hồ sơ sang Dorian, cơ hàm giật nhẹ.

**DORIAN:** "Cô Monroe, đọc trang sau đi. Có người đã trả tiền cho tin đồn đó."

**[LỰA CHỌN 1]**
* **1A (Lật nắp sau hồ sơ, xem thứ Dorian vừa gõ vào)** → `S01_INSPECT` *(đặt cờ WIRE_HISTORY_READ)*
* **1B (Đẩy thông báo đình chỉ trả lại Rhys)** → `S01_TAUNT`

### S01_INSPECT · Lịch sử chuyển khoản · 31s

*Kiểm tra bìa hợp đồng: Từ `S01`, `S01_TAUNT`*

> Tessa nhấc nắp sau bìa hồ sơ và thấy biên nhận chuyển khoản 12.000 đô cho trang tin đồn, rút từ công ty riêng R. Ames LLC của Rhys. Rhys gạt đi là hồ sơ thẩm tra; Dorian nói có người ở nhà đài gửi cho anh bản sao kê này. Tessa gấp nhỏ tờ biên nhận, nhét vào túi trong áo blazer.

**S01_INSPECT_A** (6s) — Máy lướt dọc mép đảo đá tới tay Tessa vừa nhấc nắp sau bìa hợp đồng, một tờ sao kê gấp trượt ra.

**S01_INSPECT_B** (7s) — Rhys bước tới quầy, ấn bàn tay phẳng lên bìa hồ sơ, giọng bắt đầu gấp gáp.

**RHYS:** "Đó chỉ là hồ sơ thẩm tra an ninh thôi, Tessa. Đừng phí cả đêm đọc mã ngân hàng."

**S01_INSPECT_C** (8s) — Cận dòng chuyển khoản mang tên công ty của Rhys, một đầu ngón tay đặt dưới dòng chữ. Tessa khép môi, gấp nhỏ tờ biên nhận rồi nhét vào túi trong của áo blazer đỏ khi Rhys quay đi.

**TESSA (VO):** "Mười hai ngàn đô cho trang tin đồn, chuyển từ R. Ames LLC. Công ty bình phong của chính quản lý tôi."

**S01_INSPECT_D** (10s) — Dorian tựa vai vào quầy bếp, giọng trầm và đều, nhìn thẳng Rhys. Bàn tay Rhys ấn nắp sau bìa hồ sơ đóng lại, nụ cười vẫn dán trên mặt.

**DORIAN:** "Tối nay có người ở nhà đài gửi cho tôi bản sao kê ngân hàng đó. Quản lý của cô đã trả tiền cho vụ bôi nhọ."

**[LỰA CHỌN 2]**
* **2A (Bật bộ thu âm cài áo từ buổi tổng duyệt, nghe bản ghi số bốn)** → `S01_CLUE_HUB` *(đặt cờ RECORDING_FOUND)*
* **2B (Quay ra khi nghe tiếng đồng nghiệp Blair bước vào)** → `S01_PRESSURE`

### S01_TAUNT · Thông báo đình chỉ · 34s

*Đẩy trả thông báo: Từ `S01`*

> Tessa đập tay lên tờ thông báo đình chỉ, trách Rhys đem vệ sĩ đến thay vì bảo vệ cô. Rhys điềm nhiên đáp rằng nhà tài trợ không quan tâm thật giả, cô lên sóng một mình là điều khoản đạo đức xóa sổ cô. Tessa nhìn bìa hồ sơ Dorian đã gõ vào mà vẫn chưa mở.

**S01_TAUNT_A** (7s) — Tessa đập bàn tay xuống tờ thông báo đình chỉ trên mặt đá. Tờ thông báo trượt tới sát mép bàn đá.

**S01_TAUNT_B** (10s) — Tessa đứng thẳng trước đảo bếp, giọng đanh và rõ. Rhys im lặng, ngón cái ghim góc tờ thông báo đình chỉ xuống mặt đá, nụ cười vẫn dán trên mặt.

**TESSA:** "Rhys, năm năm tôi gánh công ty cho anh. Mới một tấm ảnh ghép mà anh đã đưa vệ sĩ tới cho tôi à?"

**S01_TAUNT_C** (9s) — Rhys vuốt lại ve áo vest, chỉ xuống tờ thông báo đình chỉ. Rhys gõ ngón tay lên dòng chấm dứt hợp đồng.

**RHYS:** "Nhà tài trợ không quan tâm thật giả, Tessa. Em lên trường quay một mình là điều khoản đạo đức chôn vùi em."

**S01_TAUNT_D** (8s) — Tessa khép môi, nhìn xuống bìa hồ sơ hợp đồng vẫn đang đóng bên cạnh tay mình.

**TESSA (VO):** "Cãi nhau hả giận thật. Nhưng Dorian đã gõ vào bìa hồ sơ đó, mà tôi vẫn chưa mở nó."

**[LỰA CHỌN 3]**
* **3A (Lật nắp sau hồ sơ, xem thứ Dorian vừa gõ vào)** → `S01_INSPECT` *(đặt cờ WIRE_HISTORY_READ)*
* **3B (Chờ xem đồng nghiệp Blair mang tin gì từ nhà đài)** → `S01_PRESSURE`

### S01_CLUE_HUB · Đoạn thu âm bản ghi số bốn · 39s

*Kiểm tra bộ thu âm: Từ `S01_INSPECT`, `S01_PRESSURE`, `S01_INSPECT_B`*

> Tessa tua bộ thu âm cài áo tới đoạn cuối bản ghi số bốn và nghe qua một bên tai nghe: Rhys gọi cho đài Apex sau buổi tổng duyệt, bán ghế của cô và lấy gấp đôi tiền. Rhys thấy cô nghe, lao tới giật máy và nói đó chỉ là đồ giả; Dorian chặn lại. Tessa kẹp bộ thu âm vào sau lưng áo blazer, hiểu rằng chỉ tiếng nói thì chưa đủ, cô cần sân khấu của chính anh ta.

**S01_CLUE_HUB_A** (8s) — Tessa đứng bên đảo bếp, ngón cái bấm nút phát trên bộ thu âm cài áo trong lòng bàn tay. Cận màn hình bộ thu âm: sóng âm nhảy tới những giây cuối của bản ghi số bốn.

**TESSA (VO):** "Bộ thu âm dự phòng của tôi vẫn ghi sau buổi tổng duyệt. Bản ghi số bốn. Tôi tua tới đoạn cuối."

**S01_CLUE_HUB_B** (9s) — Tessa khép môi, một bên tai cắm tai nghe nhỏ, màn hình bộ thu âm sáng trong lòng bàn tay, mắt nheo lại khi nghe. Rhys bên kia đảo bếp hạ điện thoại xuống, mắt liếc chiếc tai nghe trong tai Tessa, hàm siết lại.

**TESSA (VO):** "Rhys gọi điện cho đài Apex sau buổi tổng duyệt. Ghế của tôi, bị bán. Họ trả anh ta gấp đôi."

**S01_CLUE_HUB_C** (7s) — Rhys vươn người qua đảo bếp, tay chìa ra định giật bộ thu âm.

**RHYS:** "Thứ trong bộ thu âm đó là đồ giả. Giờ ai cũng làm giả được giọng nói. Đưa đây!"

**S01_CLUE_HUB_D** (8s) — Qua vai Dorian bên trái, anh bước chắn giữa Rhys bên phải và bộ thu âm, một tay đặt phẳng lên mặt quầy. Tessa nấp sau vai Dorian, trượt bộ thu âm ra sau lưng và kẹp vào cạp áo blazer đỏ.

**DORIAN:** "Bộ thu âm của cô ấy, cô ấy quyết. Anh mà chạm vào, Rhys, là tôi hết đóng kịch."

**S01_CLUE_HUB_E** (7s) — Tessa khép môi, mũi bút lơ lửng trên dòng chữ ký của bản hợp đồng bảy ngày.

**TESSA (VO):** "Bằng chứng trong căn bếp chỉ là tin đồn. Bằng chứng trên sóng mới là bản án."

**[LỰA CHỌN 4]**
* **4A (Ký hợp đồng, ra trường quay, giơ bằng chứng ngay)** → `S02_BRINK` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước
* **4B (Ký hợp đồng, đóng cặp đôi hoàn hảo để chờ thời cơ)** → `S03`

### S01_PRESSURE · Sáu tiếng trước giờ lên sóng · 33s

*Sức ép từ nhà đài: Từ `S01_INSPECT`, `S01_TAUNT`*

> Đồng nghiệp dẫn chung Blair Sutton bước vào, báo nhà đài đã gọi cô trang điểm lúc năm giờ sáng để thế chỗ nếu Tessa không giải quyết xong bê bối. Blair đẩy tờ lịch gọi trang điểm đè lên bản hợp đồng bảy ngày và nhắc: ký gì cũng phải biết ai đang trả tiền, đừng bước vào trường quay mà mù tịt.

**S01_PRESSURE_A** (6s) — Blair bước qua hành lang kính căn hộ, cả phòng lặng đi.

**S01_PRESSURE_B** (10s) — Blair đặt túi xách lên ghế quầy bar, nhìn thẳng Tessa. Cận ngón tay Blair đẩy tờ lịch gọi trang điểm 5:00 sáng đè lên mép bìa hồ sơ trên đảo bếp.

**BLAIR:** "Tổ sản xuất đã gọi tôi trang điểm lúc năm giờ. Nếu ghế của cô trống, Tessa, tôi sẽ ngồi vào."

**S01_PRESSURE_C** (8s) — Tessa khép môi, nhìn Blair dưới ánh đèn vàng của căn hộ.

**TESSA (VO):** "Hai mùa phát sóng Blair chờ tôi sẩy chân. Giờ nhà đài trao luôn đồng hồ bấm giờ cho cô ta."

**S01_PRESSURE_D** (9s) — Blair đẩy bản hợp đồng bảy ngày sát về phía tay Tessa. Cận mép bìa hồ sơ trượt tới chạm đầu ngón tay Tessa trên mặt đá.

**BLAIR:** "Ký gì thì cũng phải biết ai đang trả tiền. Đừng bước vào trường quay mà mù tịt."

**[LỰA CHỌN 5]**
* **5A (Ký hợp đồng bảy ngày ngay để giữ ghế)** → `S03`
* **5B (Mở nắp sau hồ sơ ra đọc kỹ trước khi ký)** → `S01_INSPECT_B` *(đặt cờ WIRE_HISTORY_READ · khi CHƯA có cờ WIRE_HISTORY_READ (1A / 3A / 5B / 7B))*
* **5C (Chờ Blair ra ngoài, bật bộ thu âm cài áo nghe bản ghi số bốn)** → `S01_CLUE_HUB` *(đặt cờ RECORDING_FOUND · cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước

### S02_BRINK · Biên nhận mười hai ngàn đô · 44s

*Đưa biên nhận ra trường quay: Từ `S01_CLUE_HUB`, `S03`, `S03_WHISPER`, `S03_TERMS`*

> Đã ký hợp đồng để được lên sóng, Tessa bước ra giữa trường quay; đèn báo bật đỏ, Dorian nắm tay cô một nhịp rồi buông ngay khi đèn tắt. Cô giơ tờ biên nhận chuyển khoản từ công ty của Rhys trước máy quay số một. Rhys bảo đó là phí dập tin, gọi Blair ngắt nguồn và lao tới úp bàn tay lên ống kính; sau kính phòng điều khiển, một luật sư nhà đài mặc vest xám đứng im nhìn. Dorian gỡ tay Rhys ra. Blair rời bàn đồng dẫn, đặt tay lên cần gạt bàn trộn số ba: Rhys từng bán đứng cô, và không ai cắt được nguồn phát trừ cô.

**S02_BRINK_A** (8s) — Thoáng nhớ lại: cây bút vừa nhấc khỏi dòng ký, tên Tessa Monroe còn ướt mực trên trang hợp đồng, dưới ngón cái cô. Máy theo Tessa bước ra giữa trường quay, tay cầm tờ biên nhận gấp; Dorian đi sau một bước, ê-kíp quay đầu nhìn.

**TESSA (VO):** "Tôi ký vào lời nói dối của anh ta để được lên sóng. Giờ tôi dùng chính nó chống lại anh ta."

**S02_BRINK_B** (7s) — Dorian bên trái nắm lấy tay Tessa bên phải ngay khi đèn báo máy quay bật đỏ, nói rất khẽ, cả hai giữ nụ cười sân khấu. Cận hai bàn tay: đèn báo tắt, Dorian buông tay ngay, bàn tay Tessa còn lơ lửng giữa không trung.

**DORIAN:** "Đèn đỏ rồi. Nắm tay đi."

**S02_BRINK_C** (10s) — Tessa giơ tờ biên nhận chuyển khoản thẳng trước ống kính máy quay chính. Cận đèn báo ghi hình trên máy quay số một bật đỏ rực, đèn ON AIR phía sau đã sáng.

**TESSA:** "R. Ames LLC đã chuyển mười hai ngàn đô cho trang mạng bôi nhọ tôi. Giải thích đi, Rhys. Ngay trên sóng."

**S02_BRINK_D** (9s) — Rhys cười gượng, vẫy hai tay về phía kính phòng điều khiển; trên bàn dẫn cạnh anh ta có bảng tên đồng BLAIR SUTTON, CO-HOST; sau kính, luật sư nhà đài mặc vest xám cầm xấp giấy luật đứng im. Rhys sải tới máy quay số một, úp bàn tay xòe kín lên ống kính, các ngón tay xòe rộng.

**RHYS:** "Thưa luật sư, đó là phí dập tin! Blair, ngắt máy quay số một!"

**S02_BRINK_E** (10s) — Blair đứng dậy khỏi ghế đồng dẫn, bước tới bàn trộn số ba, đặt tay lên cần gạt chính, nói thẳng về phía Rhys. Dorian bên trái siết cổ tay Rhys bên phải, gỡ bàn tay anh ta khỏi ống kính máy quay.

**BLAIR:** "Rhys đã bán đứng tôi một lần. Bàn trộn số ba nhận mọi micro trên trường quay. Không ai cắt được nó, trừ tôi."

**[LỰA CHỌN 6]**
* **6A (Nghe Blair nói vì sao cô ấy đứng dậy)** → `S02` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước
* **6B (Ôm Rhys ngay dưới đèn đỏ, gài bộ thu âm vào túi áo anh ta)** → `S04_BROADCAST` *(cần cờ RECORDING_FOUND: đi 2A hoặc 5C hoặc 8A)* · khi bị khóa: Cần nghe bản ghi số bốn của bộ thu âm cài áo trước
* **6C (Dồn Rhys trước mặt luật sư nhà đài: bắt anh ta đọc to dòng chuyển khoản trên sóng)** → `END_REDEEM` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B · khi CHƯA có cờ RECORDING_FOUND (2A / 5C / 8A))* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước

### S03 · Đôi tình nhân trước ống kính · 31s

*Đã ký hợp đồng bảy ngày: Từ `S01_CLUE_HUB`, `S01_PRESSURE`, `S01_INSPECT_B`*

> Tessa ký bản hợp đồng bảy ngày. Sáng hôm sau cô và Dorian bước vào trường quay như một cặp đôi thật. Đèn báo ghi hình bật đỏ, bàn tay Dorian giữ lấy tay cô vừa đủ ấm. Anh nhắc lại điều khoản bốn: chỉ được chạm vào nhau khi đèn đỏ còn sáng. Rhys đứng cạnh đường ray máy quay, nhắc cô cười, mắt không rời hai người.

**S03_A** (7s) — Cận ngòi bút ký tên Tessa Monroe lên dòng chữ ký của bản hợp đồng bảy ngày. Sáng hôm sau, Tessa và Dorian bước vào trường quay sáng rực đèn, ê-kíp quay đầu nhìn.

**S03_B** (8s) — Cận đèn báo ghi hình trên thân máy quay chuyển sang đỏ rực. Tessa khép môi, ngồi thẳng trên ghế phỏng vấn khi Dorian đặt tay lên mu bàn tay cô.

**TESSA (VO):** "Đèn đỏ vừa sáng, tay anh ấy đã tìm lấy tay tôi. Ấm. Vững. Năm mươi ngàn đô."

**S03_C** (7s) — Rhys đứng cạnh đường ray máy quay, khoanh tay ra hiệu về phía ống kính.

**RHYS:** "Giữ nụ cười cho máy quay số hai đi, đôi uyên ương. Nhà tài trợ đang nhìn từng giây."

**S03_D** (9s) — Ngón cái của Dorian khẽ giữ mu bàn tay Tessa, môi anh gần như không động. Tessa hít một hơi chậm, ánh đỏ của đèn báo phản chiếu trong mắt.

**DORIAN:** "Điều khoản bốn: chỉ được chạm vào nhau khi đèn đỏ còn sáng. Thở đi, cô Monroe."

**[LỰA CHỌN 7]**
* **7A (Giữ nụ cười tới giờ nghỉ quảng cáo)** → `S03_TERMS`
* **7B (Nghiêng sang Dorian, hỏi nhỏ qua nụ cười: sao anh gõ vào bìa hồ sơ?)** → `S03_WHISPER` *(đặt cờ WIRE_HISTORY_READ · khi CHƯA có cờ WIRE_HISTORY_READ (1A / 3A / 5B / 7B))*
* **7C (Bước ra giữa trường quay, giơ biên nhận trước máy quay ngay khi đèn đỏ bật)** → `S02_BRINK` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước

### S01_INSPECT_B · Biên nhận dưới mắt Blair · 24s

*Mở nắp sau khi Blair đã ở trong phòng: Từ `S01_PRESSURE`*

> Blair vẫn đứng cạnh ghế quầy bar khi Tessa nhấc nắp sau bìa hồ sơ và thấy biên nhận chuyển khoản 12.000 đô cho trang tin đồn, rút từ công ty riêng R. Ames LLC của Rhys. Dorian nói tối nay có người ở nhà đài gửi cho anh bản sao kê này; Blair không nói gì và nhìn đi chỗ khác. Tessa gấp nhỏ tờ biên nhận, nhét vào túi trong áo blazer.

**S01_INSPECT_B_A** (6s) — Tessa nhấc nắp sau bìa hợp đồng trên đảo bếp, một tờ sao kê gấp trượt ra; Blair đứng cạnh ghế quầy bar, mắt không rời bàn tay cô.

**S01_INSPECT_B_B** (8s) — Cận dòng chuyển khoản mang tên công ty của Rhys, một đầu ngón tay đặt dưới dòng chữ. Tessa khép môi, gấp nhỏ tờ biên nhận rồi nhét vào túi trong của áo blazer đỏ khi Blair quay mặt đi.

**TESSA (VO):** "Mười hai ngàn đô cho trang tin đồn, từ R. Ames LLC. Công ty bình phong của Rhys. Blair nhìn tôi đọc."

**S01_INSPECT_B_C** (10s) — Dorian tựa vai vào quầy bếp, giọng trầm và đều, nhìn thẳng ra phía cửa. Blair khoanh tay cạnh ghế quầy bar, mắt lảng đi chỗ khác, miệng mím lại.

**DORIAN:** "Tối nay có người ở nhà đài gửi cho tôi bản sao kê ngân hàng đó. Quản lý của cô đã trả tiền cho vụ bôi nhọ."

**[LỰA CHỌN 8]**
* **8A (Chờ Blair ra ngoài, bật bộ thu âm cài áo nghe bản ghi số bốn)** → `S01_CLUE_HUB` *(đặt cờ RECORDING_FOUND)*
* **8B (Ký hợp đồng bảy ngày ngay để giữ ghế)** → `S03`

### S02 · Người gửi bằng chứng nặc danh · 34s

*Blair bước ra làm chứng: Từ `S02_BRINK`*

> Blair đặt bản sao kê ngân hàng gốc xuống bàn dẫn và nhận chính cô lấy nó, gửi cho vệ sĩ Dorian, vì hai năm trước Rhys đã bán đứng cô. Cô cũng là người giới thiệu Dorian cho Rhys thuê. Rhys, ngón cái đè lên trang sáu có chữ ký của Tessa, hạ giọng hứa giữ trang đó trong hồ sơ và hủy thông báo đình chỉ nếu Tessa lặng lẽ từ chức; Dorian bước chắn giữa hai người.

**S02_A** (10s) — Blair bước tới cạnh bàn phỏng vấn, đặt bản sao kê ngân hàng xuống dưới ánh đèn. Dorian nhìn sang Blair, gật đầu một nhịp rất nhỏ.

**BLAIR:** "Hai năm trước anh hại tôi, Rhys. Chính tôi đã lấy bản sao kê đó. Và tôi là người giới thiệu Dorian."

**S02_B** (8s) — Rhys bỏ nụ cười, ngón cái đè lên trang sáu có chữ ký của Tessa trong bìa hợp đồng, tay kia giữ thấp tờ thông báo đình chỉ gấp đôi, giọng hạ xuống.

**RHYS:** "Em lặng lẽ từ chức thì trang sáu nằm yên trong hồ sơ. Anh hủy thông báo. Gật đầu đi."

**S02_C** (9s) — Tessa khép môi nhìn Blair, người đồng nghiệp gật đầu đáp lại. Blair nhìn Rhys lạnh lùng, hàm cứng lại, tay còn giữ cần gạt ở mép khung hình.

**TESSA (VO):** "Blair đã đợi hai năm để có bằng chứng. Giờ cô ấy trao nó cho tôi."

**S02_D** (7s) — Dorian bên trái bước chắn giữa Rhys bên phải và Tessa, lưng quay về phía cô, mắt ngang tầm mắt Rhys. Tessa nhìn tờ thông báo đình chỉ trong tay Rhys rồi ngước lên nhìn thẳng ống kính.

**[LỰA CHỌN 9]**
* **9A (Bước tới ôm Rhys dưới đèn đỏ, gài bộ thu âm vào túi áo anh ta)** → `S04_BROADCAST` *(cần cờ RECORDING_FOUND: đi 2A hoặc 5C hoặc 8A)* · khi bị khóa: Cần nghe bản ghi số bốn của bộ thu âm cài áo trước
* **9B (Bắt Rhys đọc to lời thú nhận trên sóng, với Blair và luật sư nhà đài đang nhìn)** → `END_REDEEM` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B · khi CHƯA có cờ RECORDING_FOUND (2A / 5C / 8A))* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước
* **9C (Gật đầu, lặng lẽ từ chức để trang sáu nằm yên và đổi lấy tờ hủy đình chỉ)** → `END_BITTERSWEET`

### S04_BROADCAST · Cái ôm dưới đèn đỏ · 35s

*Ôm Rhys dưới đèn đỏ: Từ `S02_BRINK`, `S02`*

> Tessa bước tới ôm Rhys ngay dưới đèn báo đỏ của máy quay số một, thì thầm điều khoản bốn và trượt bộ thu âm không dây vào túi ngực áo vest của anh ta; bộ thu nối thẳng sang bàn trộn số ba, nơi Blair đang giữ cần gạt. Rhys không dám đẩy cô ra trước ống kính, tưởng chỉ mình cô nghe nên thì thầm khoe kế hoạch: bạn trai giả, lật tẩy trực tiếp, điều khoản đạo đức, ghế về tay đài Apex. Đèn ON AIR bật đỏ, cả ê-kíp quay đầu lại. Rhys giật bộ thu ném xuống sàn và hét đó là đồ giả bằng AI; Blair không hạ cần gạt. Tessa nói vừa rồi là phát trực tiếp.

**S04_BROADCAST_A** (8s) — Tessa bước tới ôm Rhys ngay dưới đèn báo đỏ của máy quay số một, cằm đặt bên vai anh ta, thì thầm vào tai; Rhys cứng đờ trong nụ cười sân khấu. Cận bộ thu âm đã nằm hờ trong túi ngực áo vest của Rhys, hai đầu ngón tay Tessa đặt trên mép, màn hình sáng.

**TESSA:** "Điều khoản bốn, Rhys. Chỉ được chạm vào nhau khi đèn đỏ còn sáng."

**S04_BROADCAST_B** (10s) — Rhys vẫn bị ôm, nụ cười sân khấu đông cứng, nghiêng miệng sát tai Tessa thì thầm, mắt đắc ý, đèn báo đỏ sáng sau lưng hai người. Loa trần rè lên tiếng thì thầm của Rhys, đèn ON AIR trên kính phòng điều khiển vẫn sáng đỏ; cả ê-kíp quay đầu về phía cái ôm.

**RHYS:** "Dễ thương đấy, Tessa. Cười đi. Bạn trai chỉ là mồi. Điều khoản đạo đức xong, ghế của em về tay đài Apex."

**S04_BROADCAST_C** (8s) — Rhys đẩy Tessa ra, giật bộ thu âm khỏi túi áo và ném xuống sàn trường quay, nụ cười sân khấu vỡ ra. Blair đứng ở bàn trộn số ba, một tay giữ cần gạt chính không nhúc nhích, khẽ lắc đầu một lần.

**RHYS:** "Tắt đi! Đồ giả bằng AI! Có kẻ giả giọng tôi!"

**S04_BROADCAST_D** (9s) — Tessa đứng thẳng dưới đèn báo đỏ, mắt ngang tầm mắt Rhys, giọng đều và lạnh. Dorian không nao núng, bước vào vùng sáng chính và nhìn Tessa.

**TESSA:** "Vừa rồi là phát trực tiếp, Rhys. Bộ thu âm của tôi nằm trong túi anh. Giọng thì làm giả được, lệnh chuyển khoản thì không."

**[LỰA CHỌN 10]**
* **10A (Thách Rhys đọc bản hợp đồng bảy ngày cho cả nước nghe)** → `S06_BOSS_SHOWDOWN`
* **10B (Dùng lúc cả nước vừa nghe anh ta: bắt Rhys đọc to dòng chuyển khoản trước luật sư nhà đài)** → `END_REDEEM` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước

### S03_TERMS · Tai nghe của Rhys · 30s

*Giờ nghỉ quảng cáo: Từ `S03`, `S03_WHISPER`*

> Trong ba mươi giây nghỉ quảng cáo, Rhys chìa một chiếc tai nghe nhắc lời: đeo vào, đọc theo từng chữ anh nói thì bê bối chết. Tessa biết như vậy là để giọng anh ta nằm trong đầu mình ngay trên sóng. Dorian đứng sau máy quay, chạm hai ngón tay lên tai mình và lắc đầu; quản lý sàn gập dần các ngón tay đếm ngược.

**S03_TERMS_A** (9s) — Rhys bên trái chìa chiếc tai nghe nhắc lời trong lòng bàn tay về phía Tessa bên phải, tay kia đặt lên vai cô, đẩy cô về phía ghế dẫn. Cận chiếc tai nghe trong suốt nằm trong lòng bàn tay Rhys.

**RHYS:** "Còn ba mươi giây, Tessa. Đeo tai nghe này, đọc theo từng chữ anh nói, bê bối sẽ chết."

**S03_TERMS_B** (8s) — Tessa khép môi, nhìn chằm chằm chiếc tai nghe nhắc lời.

**TESSA (VO):** "Giọng anh ta nằm trong đầu tôi. Miệng tôi đọc lời anh ta. Trực tiếp, trước cả nước."

**S03_TERMS_C** (7s) — Dorian đứng sau máy quay số một, chạm hai ngón tay lên tai mình rồi chậm rãi lắc đầu, mắt nhìn Tessa. Cận bàn tay quản lý sàn gập dần ngón tay: ba, hai, một.

**S03_TERMS_D** (6s) — Các ngón tay Tessa lơ lửng ngay trên chiếc tai nghe trong lòng bàn tay Rhys.

**[LỰA CHỌN 11]**
* **11A (Đeo tai nghe của Rhys để kịp lên sóng)** → `END_KARMA` *(khi CHƯA có cờ WIRE_HISTORY_READ (1A / 3A / 5B / 7B))*
* **11B (Giơ biên nhận chuyển khoản của Rhys trước máy quay)** → `S02_BRINK` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước
* **11C (Gỡ micro cài áo, bỏ đi trước khi đèn đỏ bật)** → `END_WALKOUT`

### S03_WHISPER · Lời thì thầm dưới đèn · 28s

*Hỏi nhỏ Dorian: Từ `S03`*

> Trong ba mươi giây chờ đèn báo, Tessa hỏi Dorian qua nụ cười vì sao anh gõ vào bìa hồ sơ. Anh vờ chỉnh cổ áo blazer cho cô và nhét một bản sao biên nhận chuyển khoản vào túi trong: 12.000 đô từ R. Ames LLC. Rhys ở cạnh đường ray nhìn hai người thì thầm.

**S03_WHISPER_A** (7s) — Tessa nghiêng người về phía Dorian, giữ nụ cười sân khấu, nói gần như không mở miệng.

**TESSA:** "Anh gõ vào bìa hồ sơ là có lý do. Cứ cười mà trả lời."

**S03_WHISPER_B** (8s) — Dorian vờ chỉnh ve áo blazer cho Tessa, tờ biên nhận gấp nhỏ trượt vào túi trong của cô.

**DORIAN:** "Nắp sau, dòng thứ ba. R. Ames LLC. Giữ một bản trong túi áo, đừng để trong túi xách."

**S03_WHISPER_C** (7s) — Cận tờ biên nhận gấp nhỏ, dòng R. AMES LLC dưới móng tay Tessa, giấu thấp cạnh hông ngoài tầm máy quay.

**TESSA (VO):** "Mười hai ngàn đô. R. Ames LLC. Tên quản lý tôi nằm ngay dòng người gửi."

**S03_WHISPER_D** (6s) — Rhys đứng cạnh đường ray máy quay, mắt nheo lại nhìn hai người, tay vuốt ve áo.

**[LỰA CHỌN 12]**
* **12A (Giơ biên nhận chuyển khoản trước ống kính ngay khi đèn đỏ bật)** → `S02_BRINK` *(cần cờ WIRE_HISTORY_READ: đi 1A hoặc 3A hoặc 5B hoặc 7B)* · khi bị khóa: Cần đọc lịch sử chuyển khoản trong bìa hồ sơ trước
* **12B (Giữ nụ cười tới giờ nghỉ quảng cáo)** → `S03_TERMS`

### S06_BOSS_SHOWDOWN · Tấm séc chưa từng rút · 31s

*Đối chất bản hợp đồng: Từ `S04_BROADCAST`*

> Rhys chộp bìa hợp đồng, lật từng trang trước máy quay số hai: trang một năm mươi ngàn đô, trang sáu chữ ký của Tessa. Cái ghim bật ra, tấm séc rơi xuống sàn dưới đèn: ngân hàng R. Ames LLC, trả cho Dorian Kane, mặt sau không có chữ ký rút tiền. Rhys đã tự trả tiền cho người đàn ông anh ta đang tố cáo. Tessa đứng giữa hai người, trước đèn đỏ máy quay số một, phải quyết định nói gì với khán giả.

**S06_BOSS_SHOWDOWN_A** (9s) — Rhys chộp bìa hợp đồng bảy ngày khỏi bàn, lật từng trang cho máy quay số hai thấy. Cận cái ghim kim loại đã bật mở ở góc hợp đồng, tấm séc treo lủng lẳng bằng một góc.

**RHYS:** "Trang một: năm mươi ngàn đô. Trang sáu: chữ ký của cô ta. Người hùng của cô ta chỉ là đồ thuê!"

**S06_BOSS_SHOWDOWN_B** (8s) — Cận tấm séc nằm ngửa trên sàn trường quay tối, dưới một vệt đèn chính: trả Dorian Kane, năm mươi ngàn đô. Tessa khép môi, nhìn xuống tấm séc ngoài khung, ánh đỏ của đèn báo phủ lên má.

**TESSA (VO):** "R. Ames LLC trả tiền cho vụ bôi nhọ lẫn người bạn trai được thuê. Rhys không ngờ có ai mở hồ sơ ra."

**S06_BOSS_SHOWDOWN_C** (6s) — Dorian bên trái cầm mép tấm séc, lật mặt sau trống trơn về phía Rhys bên phải.

**DORIAN:** "Tôi chưa từng rút nó. Tôi nhận việc này để theo dõi anh."

**S06_BOSS_SHOWDOWN_D** (8s) — Tessa bên trái khép môi, vừa giật được bìa hợp đồng mở khỏi tay Rhys, đối diện anh ta bên phải với hai bàn tay trống còn giơ nửa chừng. Dorian đứng yên, cầm tấm séc thấp bên người, mắt xám thép nhìn Tessa.

**[LỰA CHỌN 13]**
* **13A (Tự kể hết sự thật với khán giả, kể cả phần của mình)** → `END_TRUE_SUPREME`
* **13B (Nói dối thêm lần cuối: anh ấy là bạn trai thật của tôi)** → `END_PRETEND`

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Lời thú nhận trước máy quay *(Redemption)*

Tessa giơ biên nhận trước máy quay số một; Blair đặt tay lên cần gạt bàn trộn số ba, nguồn phát đã mở. Rhys ngẩng nhìn kính phòng điều khiển: luật sư nhà đài nhấc điện thoại lên tai và lắc đầu, ra hiệu nhà đài bỏ rơi anh ta. Rhys đọc lời thú nhận và ký giao lại công ty đại diện. Blair kéo ghế cho Tessa ngồi lại: còn hai mươi phút sóng trực tiếp phải làm cho xong. Tessa mỉm cười thêm hai mươi phút như không có gì xảy ra; Dorian đứng đợi cạnh màn hình, ngoài giờ làm việc.

**END_REDEEM_A** (9s) — Tessa bên trái giơ tờ biên nhận hướng về ống kính máy quay số một; Blair bên phải đặt một tay lên cần gạt chính bàn trộn số ba, đèn báo đỏ sáng giữa hai người. Rhys ngẩng nhìn kính phòng điều khiển; sau kính, luật sư nhà đài mặc vest xám nhấc điện thoại lên tai và lắc đầu một lần, Rhys tái mặt.

**TESSA:** "Đọc đi, Rhys. Micro của Blair đang mở."

**END_REDEEM_B** (11s) — Rhys đứng cứng nhắc trước máy quay số một, tay cầm tờ thông báo đình chỉ bên hông, đọc thẳng vào ống kính. Cận bàn tay Rhys trong ống tay áo lanh ký tên lên tờ giấy giao lại công ty trên bàn dẫn.

**RHYS:** "Được, tôi đọc. Chính tôi đã chuyển mười hai ngàn đô. Tôi ký giao lại công ty đại diện. Tessa Monroe trong sạch."

**END_REDEEM_C** (8s) — Blair kéo ghế dẫn chính ra cho Tessa và đẩy tập kịch bản buổi sáng qua bàn.

**BLAIR:** "Ngồi xuống đi, Tessa. Còn hai mươi phút sóng trực tiếp, và ghế của cô vẫn còn ấm."

**END_REDEEM_D** (13s) — Tessa khép môi, đẩy bìa hợp đồng bảy ngày sang một bên trên bàn dẫn rồi ngồi vào ghế. Dorian khoanh tay đứng cạnh màn hình trường quay, nhìn Tessa chứ không nhìn ống kính.

**TESSA (VO):** "Rhys mất công ty đại diện. Blair trả lại chương trình cho tôi. Tôi mỉm cười thêm hai mươi phút nữa. Dorian đứng đợi cạnh màn hình, ngoài giờ làm việc."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Giữ sạch tên, mất ghế *(Bittersweet)*

Đèn ON AIR tắt. Rhys ký chữ hủy bỏ ngang tờ thông báo đình chỉ và giữ trang sáu trong hồ sơ để đổi lấy sự im lặng. Hồ sơ của Tessa sạch, nhưng bảng tên của cô bị nhân viên sân khấu gỡ khỏi bàn dẫn bỏ vào thùng giấy, và Rhys ở lại đón một gương mặt dẫn mới ngồi vào ghế của cô.

**END_BITTERSWEET_A** (7s) — Đèn ON AIR trên kính phòng điều khiển tắt, trường quay hạ xuống một nấc sáng. Rhys ký chữ VOID bằng bút bạc ngang tờ thông báo đình chỉ.

**END_BITTERSWEET_B** (9s) — Dorian đưa tờ thông báo đã hủy cho Tessa khi cô khoác túi chuẩn bị rời trường quay.

**DORIAN:** "Rhys đã hủy thông báo. Trang sáu nằm yên trong hồ sơ của anh ta. Cô lặng lẽ từ chức, và hồ sơ của cô vẫn sạch."

**END_BITTERSWEET_C** (12s) — Nhân viên sân khấu trượt bảng tên của Tessa khỏi bàn dẫn vào một thùng giấy, chiếc ghế cong bên cạnh trống. Phía xa Rhys cười nói với một người dẫn mới đang ngồi vào chiếc ghế cong; Tessa nhỏ bé ở tiền cảnh bước ra cửa.

**TESSA (VO):** "Tôi giữ được tên mình và mất chiếc ghế. Rhys ở lại lấy lòng người dẫn mới. Lần sau, tôi sẽ không dừng lại nửa chừng."

*Sau kết cục: [⏪ Quay lại] Về lúc ôm Rhys dưới đèn đỏ, gài bộ thu âm vào túi anh ta → `S04_BROADCAST` · [⏪ Quay lại tìm đoạn ghi âm] Về bộ thu âm cài áo bản ghi số bốn → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Đọc lời kẻ khác trên sóng *(Karma)*

Tessa đeo tai nghe của Rhys. Giọng anh ta dặn từng chữ, cô đọc lại trên sóng: thuê bạn trai giả, nói dối khán giả. Sau kính phòng điều khiển Rhys đứng mỉm cười, một tay chỉ huy chậm theo từng chữ. Anh ta tuyên bố điều khoản đạo đức đã kích hoạt, con dấu MORALS CLAUSE TERMINATION giáng xuống. Tessa ngồi một mình trong trường quay tối với bìa hợp đồng chưa từng lật trang sau.

**END_KARMA_A** (9s) — Tessa ấn chiếc tai nghe vào tai, mắt dán vào ống kính có đèn báo đỏ, môi khép chặt. Cận ngón tay của Rhys nhét nút tai nghe đen nhỏ vào tai Tessa, sợi dây trong suốt quấn xuống cổ áo; Tessa không né.

**RHYS (VO):** "Nói đúng từng chữ anh bảo, Tessa. Cười lên. Lên sóng sau ba, hai, một."

**END_KARMA_B** (10s) — Tessa nhìn thẳng ống kính, giọng đều đều như đọc thuộc lời, mắt vô hồn. Qua kính phòng điều khiển, Rhys đứng mỉm cười, một ngón tay giơ lên vẽ nhịp chậm theo từng chữ cô nói.

**TESSA:** "Tôi đã thuê một người bạn trai để cứu tỷ suất người xem. Tôi đã nói dối tất cả các bạn."

**END_KARMA_C** (9s) — Rhys mỉm cười nhìn vào ống kính trong phòng điều khiển, giọng bình thản như đọc bản tin. Cận con dấu cao su đỏ giáng xuống tờ thông báo: MORALS CLAUSE TERMINATION.

**RHYS:** "Điều khoản đạo đức đấy, thưa quý vị. Tessa Monroe vừa tự thú trực tiếp. Ghế của cô ấy đã trống."

**END_KARMA_D** (12s) — Tessa khép môi, ngồi một mình trên trường quay đã tắt đèn, nhìn bìa hợp đồng bảy ngày nằm trên bàn. Cận nắp sau bìa hồ sơ vẫn đóng kín dưới ánh đèn sân khấu cuối cùng.

**TESSA (VO):** "Anh ta viết lời thú tội của tôi và tôi đọc nó. Bằng chứng chống lại anh ta nằm ở trang sau của bìa hồ sơ. Tôi chưa từng lật nó."

*Sau kết cục: Quay lại và mở nắp sau bìa hợp đồng bảy ngày → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_WALKOUT · SPECIAL ENDING – Chiếc ghế trống *(Kết phụ)*

Tessa gỡ micro cài áo, đặt lên ghế phỏng vấn và bước ra khỏi trường quay khi quản lý sàn vừa gập xuống ngón tay cuối cùng. Đèn đỏ bật; Blair ngồi vào ghế của cô và mở đầu chương trình. Rhys mỉm cười vì anh ta không cần cô ký, chỉ cần cô biến mất. Dorian đứng ở cửa hậu, xách túi của cô, chờ.

**END_WALKOUT_A** (7s) — Tessa gỡ micro cài áo khỏi ve áo blazer đỏ và đặt nó lên ghế phỏng vấn cong. Máy theo sau lưng Tessa bước ra khỏi trường quay, ê-kíp đứng nhìn, đèn báo đỏ bật sau lưng cô.

**END_WALKOUT_B** (9s) — Blair ngồi vào chiếc ghế dẫn chính, nhìn thẳng ống kính, giọng nghề nghiệp, vai hơi cứng. Sau kính phòng điều khiển, Rhys mỉm cười rất khẽ, mắt nhìn trường quay.

**BLAIR:** "Chào buổi sáng, Los Angeles. Tôi là Blair Sutton, hôm nay dẫn thay cho Tessa Monroe."

**END_WALKOUT_C** (12s) — Tessa khép môi, đi một mình qua hành lang tối sau trường quay, tiếng chương trình vọng lại phía sau. Dorian đứng ở cửa hậu, túi xách của Tessa trên vai, giữ cánh cửa mở và không nói gì.

**TESSA (VO):** "Tôi giữ được lòng tự trọng và mất chiếc ghế. Rhys chưa bao giờ cần phải thắng. Anh ta chỉ cần tôi biến mất."

*Sau kết cục: Quay lại: lật nắp sau hồ sơ trước khi quyết định → `S01_INSPECT` · Quay lại: bước ra giữa trường quay với biên nhận → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Bảy ngày nói thật *(True)*

Tessa nói thẳng trước máy quay số một: Rhys mua cho cô một người bạn trai và cô đã ký nhận; lời nói dối đó là của cô, còn người đàn ông ấy thì không bán. Nhà đài cắt quan hệ với công ty của Rhys, anh ta đứng một mình giữa vệt sáng, ê-kíp đi vòng qua, đèn ON AIR tắt trên đầu. Blair đưa Tessa thông báo mới: đình chỉ bảy ngày. Tessa chỉ đốt trang chữ ký (trang sáu) trong gạt tàn thủy tinh, phần còn lại của hồ sơ giữ làm bằng chứng, rồi hỏi Dorian điều khoản bốn; đèn báo máy quay số ba vẫn đỏ trong trường quay tối, và sau kính phòng điều khiển, Rhys giơ điện thoại lên quay họ.

**END_TRUE_SUPREME_A** (11s) — Tessa đứng thẳng trước máy quay số một, đèn báo đỏ sáng, một tay cầm bìa hợp đồng bảy ngày, nói thẳng vào ống kính. Dorian nghe cô nói, hàm siết lại, không nhúc nhích.

**TESSA:** "Rhys đã mua cho tôi một người bạn trai và tôi đã ký. Lời nói dối đó là của tôi. Còn anh ấy thì chưa từng được bán."

**END_TRUE_SUPREME_B** (10s) — Blair đưa cho Tessa tờ thông báo mới: dòng MORALS CLAUSE TERMINATION bị gạch ngang, đóng dấu xanh SUSPENDED 7 DAYS. Rhys bước một mình rời vệt sáng chính về phía cầu thang phòng điều khiển, hai tay trống không; ê-kíp đi vòng qua anh ta không ai nhìn; đèn ON AIR tắt trên đầu.

**BLAIR:** "Nhà đài đã cắt quan hệ với công ty của Rhys. Cô bị đình chỉ bảy ngày. Nói thật tốn một tuần."

**END_TRUE_SUPREME_C** (5s) — Cận góc trang chữ ký rời (trang sáu) chạm ngọn lửa bật lửa phía trên gạt tàn thủy tinh, mép giấy đen lại và cuộn tròn; phần còn lại của hồ sơ nằm yên bên cạnh.

**END_TRUE_SUPREME_D** (10s) — Tessa nhìn lên, bên cạnh cô trang chữ ký cuối cùng đang cháy tàn trong gạt tàn thủy tinh, hỏi về ngọn đèn đỏ. Tessa xòe bàn tay ngửa về phía Dorian, chờ.

**TESSA:** "Trang đó là lời nói dối của tôi. Phần còn lại là bằng chứng. Điều khoản bốn, Dorian: đèn đỏ còn sáng không?"

**END_TRUE_SUPREME_E** (9s) — Dorian không nắm tay cô; mắt anh lướt qua vai cô tới góc tối của trường quay vắng. Cận đèn báo ghi hình của máy quay số ba sáng đỏ trong trường quay tối.

**DORIAN:** "Đèn đang sáng. Máy quay số ba chưa hề tắt. Có người vẫn đang quay chúng ta."

**END_TRUE_SUPREME_F** (7s) — Trường quay tối om, chỉ còn đèn báo máy quay số ba sáng đỏ; Tessa và Dorian đứng nhỏ bé cạnh bàn dẫn. Sau kính phòng điều khiển tối, Rhys giơ điện thoại lên về phía trường quay; ánh màn hình điện thoại hắt lên mặt anh ta, anh ta mỉm cười.

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_PRETEND · SPECIAL ENDING – Vở kịch ăn khách *(Kết phụ)*

Tessa giơ bàn tay đang nắm tay Dorian trước ống kính và gọi anh là bạn trai thật. Nhà đài đóng dấu WAIVED lên thông báo và gia hạn chương trình. Rhys ra về mỉm cười, vẫn giữ bản hợp đồng gốc dưới nách. Khi đèn báo tắt, Dorian đặt tấm séc chưa rút lên bàn dẫn cạnh micro rồi bước ra, Tessa ngồi lại giữa tràng vỗ tay.

**END_PRETEND_A** (10s) — Tessa đặt bìa hợp đồng xuống bàn dẫn, nhìn thẳng ống kính và giơ bàn tay đang nắm tay Dorian lên cao; Dorian đứng sát bên, mặt không biểu cảm. Cận hai bàn tay đan vào nhau, đèn báo đỏ hắt lên mu bàn tay.

**TESSA:** "Rhys nói dối. Dorian không phải người thuê. Anh ấy là bạn trai tôi. Nhìn bàn tay anh ấy trong tay tôi đi."

**END_PRETEND_B** (9s) — Rhys nhấc bìa hợp đồng bảy ngày khỏi bàn dẫn nơi Tessa vừa đặt xuống, kẹp dưới nách, mỉm cười bình thản bước ra giữa tràng vỗ tay. Cận con dấu xanh WAIVED đóng đè lên dòng MORALS CLAUSE TERMINATION, bên dưới in dòng chương trình được gia hạn cả mùa.

**RHYS:** "Bảy ngày thành cả một mùa phát sóng. Chúc mừng em. Anh sẽ giữ bản hợp đồng thật cẩn thận."

**END_PRETEND_C** (7s) — Dorian bên trái đặt tấm séc chưa rút lên bàn dẫn cạnh micro của Tessa bên phải, rút tay lại ngay khi đèn báo tắt. Dorian đi qua cửa trường quay giữa ê-kíp đang vỗ tay quanh Tessa, không ngoái lại.

**END_PRETEND_D** (12s) — Tessa khép môi, ngồi lại một mình sau bàn dẫn giữa tràng vỗ tay, tấm séc nằm cạnh micro. Trường quay vẫn sáng rực, ê-kíp vẫn vỗ tay; cánh cửa phía xa trống không.

**TESSA (VO):** "Tôi giữ được chiếc ghế. Tôi giữ được lời nói dối. Người đàn ông duy nhất chưa từng nhận một đồng đã bước ra, và tôi để anh ấy đi."

*Sau kết cục: [⏪ Quay lại] Về lúc giơ biên nhận trước máy quay, chọn cách khác → `S02_BRINK` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

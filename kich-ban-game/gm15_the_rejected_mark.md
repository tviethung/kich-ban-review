# KỊCH BẢN PHÂN NHÁNH — THE REJECTED MARK: DẤU ẤN BỊ TỪ CHỐI GIỮA ĐÊM TRĂNG MÁU

> Bản kịch bản game `GM15` (`kich-ban-game/15_the_rejected_mark`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE REJECTED MARK*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Siêu nhiên người sói, phản bội nghi lễ, thức tỉnh huyết thống · Mỹ · Tây Bắc Thái Bình Dương · Người sói và dấu ấn huyết thống

**Cơ chế:** kịch bản game GM15 · 11 cảnh, 4 kết cục, 11 lựa chọn · 2 cờ: `silver_chalice_tested`, `bloodline_page_found` · 1 lượt chơi 213–448s (trung vị 327s)

**Cấu trúc:** Uống cạn chén nghi lễ để chịu trục xuất, hay thử bạc trong chén trước khi dấu ấn thức tỉnh?

> Trong lễ kết đôi giữa rừng Tây Bắc nước Mỹ, Alpha Damon từ chối Lyra (26 tuổi) vì cô không hóa sói được. Khi kiểm tra chiếc chén đá nghi lễ cô đã uống suốt mười năm, Lyra phát hiện lớp bạc ngầm dùng để khóa dòng máu Thủ lĩnh Tối cao của mẹ mình.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `silver_chalice_tested` | Cần thử bạc trong chén nghi lễ trước |
| `bloodline_page_found` | Cần tìm sổ huyết thống của bầy trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Dấu ấn bị từ chối"]
    S01 --> C1{"LỰA CHỌN 1: Dấu ấn bị từ chối"}
    C1 -->|"1A · Nhúng que thử vào chén nghi lễ (đặt cờ SILVER_CHALICE_TESTED)"| S01_INSPECT
    C1 -->|"1B · Ném trả dây đính ước cho Damon"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Cặn bạc mười năm"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Cặn bạc mười năm"}
    C2 -->|"2A · Đòi mở sổ huyết thống của bầy ngay (đặt cờ BLOODLINE_PAGE_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Tìm người đã rót chén nghi lễ suốt mười năm"| S01_PRESSURE
    S01_TAUNT["S01_TAUNT · Sợi dây đính ước"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Sợi dây đính ước"}
    C3 -->|"3A · Kiểm tra chiếc chén đá trên đài tế (đặt cờ SILVER_CHALICE_TESTED)"| S01_INSPECT
    C3 -->|"3B · Xin các trưởng lão thêm thời gian"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Trang sổ bị cắt"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Trang sổ bị cắt"}
    C4 -->|"4A · Vào đại sảnh, ép Damon đối chất (cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    C4 -->|"4B · Tạm vào đại sảnh nghe phán quyết trước"| S03
    S01_PRESSURE["S01_PRESSURE · Trước lúc trăng lên đỉnh"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Trước lúc trăng lên đỉnh"}
    C5 -->|"5A · Vào đại sảnh chấp nhận phán quyết"| S03
    C5 -->|"5B · Quay lại đài tế xem kỹ chiếc chén (đặt cờ SILVER_CHALICE_TESTED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Bạc trong chén đá"]
    S02_BRINK --> C6{"LỰA CHỌN 6: Bạc trong chén đá"}
    C6 -->|"6A · Chờ bà Maren lên tiếng (cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02
    C6 -->|"6B · Không chờ ai, mở ngay sổ huyết thống (cần cờ BLOODLINE_PAGE_FOUND: đi 2A)"| S04_BROADCAST
    S03["S03 · Chiếc ghế cuối sảnh"]
    S03 --> C7{"LỰA CHỌN 7: Chiếc ghế cuối sảnh"}
    C7 -->|"7A · Lặng lẽ nghe điều kiện trục xuất"| S03_TERMS
    C7 -->|"7B · Cắt lời Damon, giơ que thử bạc lên (cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    S02["S02 · Chén độc pha loãng"]
    S02 --> C8{"LỰA CHỌN 8: Chén độc pha loãng"}
    C8 -->|"8A · Đặt sổ huyết thống lên bục đồng (cần cờ BLOODLINE_PAGE_FOUND: đi 2A)"| S04_BROADCAST
    C8 -->|"8B · Cho Damon một cơ hội tự thú (cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    C8 -->|"8C · Rời lãnh thổ cùng Ronan trong yên bình"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Con dấu Thủ lĩnh Tối cao"]
    S04_BROADCAST --> C9{"LỰA CHỌN 9: Con dấu Thủ lĩnh Tối cao"}
    C9 -->|"9A · Hỏi Ronan: anh đã ký hiệp ước đó sao?"| S06_BOSS_SHOWDOWN
    C9 -->|"9B · Dừng ở đây, hủy lệnh trục xuất rồi đi"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Dấu tay cuối cùng"]
    S03_TERMS --> C10{"LỰA CHỌN 10: Dấu tay cuối cùng"}
    C10 -->|"10A · Điểm chỉ và uống cạn cho yên chuyện (khi CHƯA có cờ SILVER_CHALICE_TESTED (1A / 3A / 5B))"| END_KARMA
    C10 -->|"10B · Giơ que thử bạc ra trước cả bầy (cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Lời thề phương Bắc"]
    S06_BOSS_SHOWDOWN --> C11{"LỰA CHỌN 11: Lời thề phương Bắc"}
    C11 -->|"11A · Đập vỡ chén độc, đánh thức dấu ấn Alpha"| END_TRUE_SUPREME
    C11 -->|"11B · Buộc Damon tự thú và nộp lại huy hiệu (cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    END_REDEEM(["REDEMPTION ENDING · Trả lại huy hiệu"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Rời rừng sương"])
    END_KARMA(["BAD ENDING (KARMA) · Chén rượu khóa máu"])
    END_TRUE_SUPREME(["TRUE ENDING · Dấu ấn cháy sáng"])
```

### Tuyến nhân vật
* **Lyra:** Con gái cố thủ lĩnh bị từ chối dấu ấn / Nữ chính
* **Ronan:** Alpha giám hộ phương Bắc, người giữ luật cổ của bầy
* **Damon:** Alpha đương nhiệm từ chối Lyra tại đài tế kết đôi
* **Maren:** Bà lão thảo dược pha chế chén nghi lễ, âm thầm cứu mạng Lyra

**Chủ đề:** Thứ kẻ phản bội gọi là bất lực thực chất là chiếc khóa hắn tự rèn vì sợ người thừa kế thật sự

---

### S01 · Dấu ấn bị từ chối · 36s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Giữa lễ kết đôi dưới trăng, Alpha Damon tuyên bố Lyra không xứng mang dấu ấn vì không hóa sói được và ép cô điểm chỉ vào cuộn lệnh trục xuất. Ronan bước ra, đặt que thử bạc bên cạnh chén đá nghi lễ.

**S01_A** (5s) — Cận cuộn lệnh trục xuất bị một bàn tay đeo găng da đẩy mạnh qua mặt đài tế về phía máy, dấu sáp sói đỏ choán khung. Lyra khép môi, nhìn thẳng qua đài tế đá giữa màn sương lạnh; dấu ấn trăng lưỡi liềm bạc trên cổ trái mờ xỉn, dây đính ước trên cổ tay.

**LYRA (VO):** "Mười năm uống chén họ rót. Đêm nay anh ta gọi tôi là kẻ không xứng."

**S01_B** (10s) — Damon lạnh lùng đẩy cuộn lệnh trục xuất qua mặt bàn đá. Cận dấu sáp đỏ đóng trên cuộn lệnh trục xuất.

**DAMON:** "Hai mươi sáu mùa đông mà vẫn chưa hóa sói. Điểm chỉ vào cuộn lệnh trục xuất đi, Lyra. Chúng ta xong rồi."

**S01_C** (11s) — Lyra khép môi, đầu ngón tay dừng trên miệng chén đá nghi lễ.

**LYRA (VO):** "Cổ họng tôi bỏng rát mỗi lần uống từ chiếc chén đó. Đêm nay mùi kim loại không thể lầm được."

**S01_D** (10s) — Ronan bước ra từ bóng thông, đi thẳng tới đài tế đá. Ronan đặt que thử bạc xuống trước mặt Lyra.

**RONAN:** "Theo luật phương Bắc, người bị buộc tội được kiểm tra chén trước khi bị trục xuất. Dùng que thử đi, Lyra."

**[LỰA CHỌN 1]**
* **1A (Nhúng que thử vào chén nghi lễ)** → `S01_INSPECT` *(đặt cờ SILVER_CHALICE_TESTED)*
* **1B (Ném trả dây đính ước cho Damon)** → `S01_TAUNT`

### S01_INSPECT · Cặn bạc mười năm · 39s

*Thử bạc trong chén: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Mặc cho Damon giục giã, Lyra chạm que thử bạc vào cặn rượu dưới đáy chén nghi lễ. Que thử hóa đen kịt, vạch trần thứ bạc keo đã khóa dòng máu của cô suốt mười năm.

**S01_INSPECT_A** (8s) — Máy lướt dọc mép đá tới tay Lyra đang nghiêng chiếc chén nghi lễ.

**S01_INSPECT_B** (10s) — Damon khoanh tay cạnh chậu lửa, hàm siết chặt đầy sốt ruột. Lyra khép môi, không ngẩng lên, tiếp tục nghiêng chén về phía ánh đuốc.

**DAMON:** "Chỉ là rượu núi và nhựa thông thôi. Đừng câu giờ kiếm lòng thương nữa, ký vào cuộn lệnh đi, Lyra."

**S01_INSPECT_C** (9s) — Cận que thử bạc chuyển màu đen nhánh trong giọt cặn đáy chén. Lyra khép môi, chậm rãi ngước mắt nhìn về phía Ronan.

**LYRA (VO):** "Que đồng hóa đen kịt ngay khi chạm vào. Là bạc hòa tan, ngấm vào thớ đá xốp suốt mười năm."

**S01_INSPECT_D** (12s) — Ronan khẽ gật đầu, bàn tay đặt lên đai sắt bên hông. Lyra khép môi, siết que thử đã hóa đen trong lòng bàn tay.

**RONAN:** "Bạc không giết sói thường. Nó chỉ giam hãm dòng máu Alpha. Có kẻ sợ dòng máu thật của cô."

**[LỰA CHỌN 2]**
* **2A (Đòi mở sổ huyết thống của bầy ngay)** → `S01_CLUE_HUB` *(đặt cờ BLOODLINE_PAGE_FOUND)*
* **2B (Tìm người đã rót chén nghi lễ suốt mười năm)** → `S01_PRESSURE`

### S01_TAUNT · Sợi dây đính ước · 40s

*Trả dây đính ước: Từ `S01`*

> Lyra tháo sợi dây da đính ước ném lên bàn đá. Damon nhặt lên bỏ túi, lạnh lùng nhắc rằng không có sự bảo hộ của bầy thì cô không sống nổi qua mùa đông.

**S01_TAUNT_A** (9s) — Lyra giật sợi dây da đính ước khỏi cổ tay, để lại vệt hằn trắng nhợt. Sợi dây đính ước đập xuống mặt bàn đá rồi trượt dừng lại.

**S01_TAUNT_B** (10s) — Lyra đứng thẳng trước đài tế, một bàn tay đặt lên đá, giọng không run. Damon khép môi, nhếch mép lạnh lùng, không nhúc nhích.

**LYRA:** "Giữ lấy dây và dấu ấn của anh. Tôi thà chạy đơn độc giữa tuyết còn hơn quỳ dưới chân anh."

**S01_TAUNT_C** (11s) — Damon nhặt sợi dây bỏ vào túi áo, vẻ mặt bình thản. Damon gõ ngón tay lên cuộn lệnh trục xuất trên bàn.

**DAMON:** "Kẻ bị ruồng bỏ mà mạnh miệng ghê. Không có bầy, cô không qua nổi mùa đông ngoài biên giới."

**S01_TAUNT_D** (10s) — Lyra khép môi, thở ra chậm rãi và nhìn xuống chiếc chén đá nghi lễ còn nằm trên bàn.

**LYRA (VO):** "Chỉ còn hai giờ nữa là nửa đêm. Lòng kiêu hãnh nhói trong ngực, nhưng chẳng giải quyết được gì."

**[LỰA CHỌN 3]**
* **3A (Kiểm tra chiếc chén đá trên đài tế)** → `S01_INSPECT` *(đặt cờ SILVER_CHALICE_TESTED)*
* **3B (Xin các trưởng lão thêm thời gian)** → `S01_PRESSURE`

### S01_CLUE_HUB · Trang sổ bị cắt · 40s

*Mở sổ huyết thống: Từ `S01_INSPECT`*

> Lyra mở cuốn sổ huyết thống cổ của bầy Silverpine và phát hiện trang viết về mẹ cô đã bị cắt sát gáy, chỉ còn sót lại con dấu Thủ lĩnh Tối cao.

**S01_CLUE_HUB_A** (11s) — Lyra khép môi, ngón tay lướt dọc mép giấy bị cắt trong sổ huyết thống. Cận ấn vàng Thủ lĩnh Tối cao khắc chữ cổ còn sót ở mép sổ.

**LYRA (VO):** "Trang viết về mẹ tôi đã bị cắt khỏi gáy sổ. Dưới lớp sáp chỉ còn dòng chữ: Thủ lĩnh Tối cao."

**S01_CLUE_HUB_B** (7s) — Damon biến sắc, bàn tay vô thức nắm chặt huy hiệu sói bạc ở cổ áo.

**S01_CLUE_HUB_C** (10s) — Damon vươn tay qua đài tế đòi giật cuốn sổ huyết thống, giọng gằn xuống. Lyra khép môi, đặt cả bàn tay giữ cuốn sổ mở, không nhường.

**DAMON:** "Mê tín cũ của hội đồng thôi. Gập sổ lại đi, đừng bôi nhọ người mẹ đã khuất trước mặt các trưởng lão."

**S01_CLUE_HUB_D** (12s) — Qua vai Ronan, anh bước chắn giữa đài tế và Lyra khi cô khép sổ lại. Damon khép môi, rụt tay về khỏi đài tế, hàm nghiến lại.

**RONAN:** "Giữ lấy cuốn sổ. Đêm nay toàn bộ hội đồng họp trong đại sảnh. Hãy để họ tự đọc tên bà ấy."

**[LỰA CHỌN 4]**
* **4A (Vào đại sảnh, ép Damon đối chất)** → `S02_BRINK` *(cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần thử bạc trong chén nghi lễ trước
* **4B (Tạm vào đại sảnh nghe phán quyết trước)** → `S03`

### S01_PRESSURE · Trước lúc trăng lên đỉnh · 40s

*Sức ép từ trưởng lão: Từ `S01_INSPECT`, `S01_TAUNT`*

> Bà lão thảo dược Maren bước ra từ màn sương, báo rằng khi trăng máu lên đỉnh lúc nửa đêm mà nghi lễ chưa xong thì đội canh sẽ trục xuất Lyra ngay lập tức.

**S01_PRESSURE_A** (7s) — Maren bước từ màn sương rừng tới đài tế đá, cả khoảng sân im lặng.

**S01_PRESSURE_B** (10s) — Maren đặt tay lên túi thuốc bằng xương bên hông, không nhìn Damon. Lyra khép môi, liếc lên vầng trăng đỏ qua tán thông.

**MAREN:** "Trăng máu lên đỉnh lúc nửa đêm. Tới lúc đó chưa xong nghi lễ, đội canh sẽ trục xuất con."

**S01_PRESSURE_C** (12s) — Lyra khép môi, nhìn ngọn lửa đuốc nghiêng đi trong gió đêm.

**LYRA (VO):** "Bà ấy đã rót chén nghi lễ cho tôi từ năm mười sáu tuổi. Giờ bà tới để đếm những phút cuối cùng của tôi."

**S01_PRESSURE_D** (11s) — Maren đẩy chiếc chén đá nghi lễ nhích lại gần tay Lyra. Cận chiếc chén đá nằm sát bàn tay Lyra trên mặt đá ướt.

**MAREN:** "Nhận cuộn lệnh trục xuất, hoặc chứng minh thứ nằm trong chén kia. Đừng phí chút ánh trăng còn lại."

**[LỰA CHỌN 5]**
* **5A (Vào đại sảnh chấp nhận phán quyết)** → `S03`
* **5B (Quay lại đài tế xem kỹ chiếc chén)** → `S01_INSPECT` *(đặt cờ SILVER_CHALICE_TESTED)*

### S02_BRINK · Bạc trong chén đá · 36s

*Đưa que thử bạc: Từ `S01_CLUE_HUB`, `S03`, `S03_TERMS`*

> Lyra bước lên bục đồng, giơ cao que thử đã hóa đen. Damon bật cười lớn, đổ hết tội pha bạc lên đầu bà lão thảo dược Maren.

**S02_BRINK_A** (6s) — Máy theo Lyra bước qua các dãy bàn lên đài đá, que thử bạc trong tay.

**S02_BRINK_B** (11s) — Lyra giơ que thử bạc đen kịt tại bục đồng, giọng vang và đều. Bốn trưởng lão ngồi gần nhất quay sang nhìn nhau, im lặng bất an.

**LYRA:** "Suốt mười năm, chén kết đôi của tôi bị tẩm bạc. Sói trong tôi còn sống. Có kẻ ở đây đã nhốt nó lại."

**S02_BRINK_C** (12s) — Damon cười lớn, nhìn quanh bàn trưởng lão tìm sự đồng tình. Lyra khép môi, vẫn giơ cao que thử đen, không chớp mắt.

**DAMON:** "Ngụy biện cho dòng máu yếu! Nếu chén có bạc, thì là Maren, người rót chén, pha vào chứ không phải tôi!"

**S02_BRINK_D** (7s) — Maren từ từ đứng dậy ở bàn trưởng lão, tiếng cười của Damon tắt hẳn. Tiếng cười của Damon tắt ngấm, anh ta quay phắt về phía bàn trưởng lão. Toàn cảnh cả đại sảnh im phăng phắc, mọi ánh mắt dồn về bà Maren.

**[LỰA CHỌN 6]**
* **6A (Chờ bà Maren lên tiếng)** → `S02` *(cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần thử bạc trong chén nghi lễ trước
* **6B (Không chờ ai, mở ngay sổ huyết thống)** → `S04_BROADCAST` *(cần cờ BLOODLINE_PAGE_FOUND: đi 2A)* · khi bị khóa: Cần tìm sổ huyết thống của bầy trước

### S03 · Chiếc ghế cuối sảnh · 34s

*Bước vào đại sảnh: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Trong đại sảnh gỗ tuyết tùng, ghế của Lyra ở bàn cao đã bị dẹp bỏ. Damon đứng trên đài đá, nâng chén đá nghi lễ bắt cô uống chén tiễn biệt trước mặt cả bầy.

**S03_A** (6s) — Toàn cảnh đại sảnh chật kín người, Lyra bước dọc lối đi bên cạnh Ronan.

**S03_B** (11s) — Cận chiếc ghế gỗ thông trống trơn đặt cạnh cửa đại sảnh. Lyra khép môi, dừng lại cạnh chiếc ghế dài, lưng thẳng tắp.

**LYRA (VO):** "Chỗ ngồi của tôi ở bàn cao đã bị dọn mất. Họ kê sẵn một chiếc ghế gỗ dài ngay sát cửa ra vào."

**S03_C** (12s) — Damon đứng ở bục đồng trên đài đá, giơ cao chén đá nghi lễ về phía Lyra. Lyra khép môi, ngẩng mặt nhìn thẳng lên đài đá, không bước tới.

**DAMON:** "Đêm nay Silverpine loại bỏ kẻ vô dụng để giữ dòng máu hùng mạnh. Uống chén tiễn biệt đi, Lyra."

**S03_D** (5s) — Bàn tay Lyra siết chặt mép áo choàng dạ.

**[LỰA CHỌN 7]**
* **7A (Lặng lẽ nghe điều kiện trục xuất)** → `S03_TERMS`
* **7B (Cắt lời Damon, giơ que thử bạc lên)** → `S02_BRINK` *(cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần thử bạc trong chén nghi lễ trước

### S02 · Chén độc pha loãng · 39s

*Maren lên tiếng: Từ `S02_BRINK`*

> Maren đặt các lọ mẫu thuốc lên bục: bà kể mười mùa đông trước Damon ra lệnh bỏ liều độc chết người, nhưng bà đã pha loãng bằng thanh lương trà để giữ mạng cho Lyra.

**S02_A** (11s) — Maren bước lên bục đồng, đặt hàng lọ thủy tinh nhỏ đựng mẫu thuốc lên mặt gỗ. Lyra khép môi, chậm rãi quay sang Maren, mắt mở lớn.

**MAREN:** "Mười năm trước, Damon sai tôi đầu độc con bé. Tôi pha loãng bằng thanh lương trà để con bé sống."

**S02_B** (7s) — Damon chết lặng, bàn tay cứng đờ trên lan can đá. Lyra khép môi, nhìn thẳng Damon không chớp mắt. Các dãy bàn hội đồng đồng loạt quay sang nhìn Damon.

**S02_C** (10s) — Lyra khép môi nhìn Maren, bà lão khẽ gật đầu một cái.

**LYRA (VO):** "Tôi từng oán hận người phụ nữ rót chén rượu đắng đó. Hóa ra bà là lý do duy nhất tôi còn thở đến hôm nay."

**S02_D** (11s) — Ronan lùi khỏi bục đồng, nhường trọn đài đá cho Lyra quyết định. Lyra khép môi, đứng một mình trên đài đá, hít một hơi sâu.

**RONAN:** "Đêm nay chất bạc đang tan khỏi máu cô, Lyra. Đòi lại ngôi vị, dàn xếp, hay tự do ra đi."

**[LỰA CHỌN 8]**
* **8A (Đặt sổ huyết thống lên bục đồng)** → `S04_BROADCAST` *(cần cờ BLOODLINE_PAGE_FOUND: đi 2A)* · khi bị khóa: Cần tìm sổ huyết thống của bầy trước
* **8B (Cho Damon một cơ hội tự thú)** → `END_REDEEM` *(cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần thử bạc trong chén nghi lễ trước
* **8C (Rời lãnh thổ cùng Ronan trong yên bình)** → `END_BITTERSWEET`

### S04_BROADCAST · Con dấu Thủ lĩnh Tối cao · 35s

*Công bố sổ huyết thống: Từ `S02_BRINK`, `S02`*

> Lyra mở cuốn sổ huyết thống trên bục đồng cho các trưởng lão tận mắt thấy con dấu Thủ lĩnh Tối cao của mẹ cô. Damon hoảng loạn quay sang tố Ronan mang sổ tới chỉ để thôn tính bầy Silverpine.

**S04_BROADCAST_A** (8s) — Lyra mở rộng cuốn sổ huyết thống trên bục đồng. Các trưởng lão đồng loạt đứng dậy tiến sát lại quanh bục đồng để nhìn cuốn sổ. Cận ấn vàng Thủ lĩnh Tối cao khắc chữ cổ cạnh tên mẹ của Lyra.

**S04_BROADCAST_B** (11s) — Lyra đứng cạnh cuốn sổ huyết thống mở rộng, chỉ thẳng về phía Damon. Damon khép môi, lùi nửa bước, mắt dán vào cuốn sổ.

**LYRA:** "Mẹ tôi là Thủ lĩnh Tối cao. Cha anh chỉ là nhiếp chính, Damon, và anh đầu độc tôi để cướp ngôi của bà."

**S04_BROADCAST_C** (9s) — Damon chỉ tay sang Ronan, gượng cười nhưng trán đã lấm tấm mồ hôi. Lyra khép môi, quay sang nhìn Ronan, chờ một câu trả lời.

**DAMON:** "Chính Ronan đã ký hiệp ước nhiếp chính! Anh ta mang cuốn sổ tới chỉ để thôn tính Silverpine qua tay cô!"

**S04_BROADCAST_D** (7s) — Ronan không biện hộ, ánh mắt xám thép chuyển từ cuốn sổ sang Lyra.

**[LỰA CHỌN 9]**
* **9A (Hỏi Ronan: anh đã ký hiệp ước đó sao?)** → `S06_BOSS_SHOWDOWN`
* **9B (Dừng ở đây, hủy lệnh trục xuất rồi đi)** → `END_BITTERSWEET`

### S03_TERMS · Dấu tay cuối cùng · 39s

*Sau lời tuyên bố: Từ `S03`*

> Dưới chân đài đá, Damon chặn đường Lyra, ép cô điểm chỉ vào cuộn lệnh trục xuất và uống cạn chén rượu tiễn biệt để vĩnh viễn từ bỏ quyền thừa kế.

**S03_TERMS_A** (10s) — Damon chìa cuộn lệnh trục xuất và hộp mực đỏ, chắn lối lên đài đá. Lyra khép môi, nhìn hộp mực đỏ chìa ra trước mặt.

**DAMON:** "Điểm chỉ một lần lên cuộn lệnh trục xuất và uống ngụm cuối cùng. Rồi cô bước khỏi Silverpine mãi mãi."

**S03_TERMS_B** (11s) — Lyra khép môi, nhìn thẳng Damon từ bên kia bậc đài, không chớp mắt.

**LYRA (VO):** "Anh ta muốn tôi uống và điểm chỉ trước nửa đêm. Tay anh ta trên cuộn lệnh nôn nóng quá mức."

**S03_TERMS_C** (12s) — Maren đi ngang bàn hội đồng, dừng lại nửa bước mà không quay đầu. Damon khép môi, liếc theo Maren với ánh mắt cảnh cáo.

**MAREN:** "Đêm nay đưa gì lên môi, con phải biết rõ trong chén đá có gì."

**S03_TERMS_D** (6s) — Cuộn giấy trục xuất nằm giữa hai người, tay Lyra dừng lại cách một tấc.

**[LỰA CHỌN 10]**
* **10A (Điểm chỉ và uống cạn cho yên chuyện)** → `END_KARMA` *(khi CHƯA có cờ SILVER_CHALICE_TESTED (1A / 3A / 5B))*
* **10B (Giơ que thử bạc ra trước cả bầy)** → `S02_BRINK` *(cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần thử bạc trong chén nghi lễ trước

### S06_BOSS_SHOWDOWN · Lời thề phương Bắc · 40s

*Đối chất hiệp ước: Từ `S04_BROADCAST`*

> Ronan thừa nhận đã ký hiệp ước để kìm Damon, rồi giữ cuốn sổ suốt mười năm. Damon tuyệt vọng van xin giữ lại tước hiệu khi Lyra nâng chiếc chén đá lên.

**S06_BOSS_SHOWDOWN_A** (11s) — Ronan nhìn thẳng vào Lyra, lần đầu tiên không giấu vẻ chân thành trong mắt. Damon khép môi, mặt tái đi, tay bấu lan can đá.

**RONAN:** "Tôi ký để xích hắn lại, rồi giữ cuốn sổ này mười mùa đông. Phương Bắc chỉ phục tùng cô."

**S06_BOSS_SHOWDOWN_B** (10s) — Lyra khép môi, mắt không rời Ronan, hàm giữ vững.

**LYRA (VO):** "Đến mùa đông này anh ấy mới nghi ngờ chiếc chén. Anh chờ có bằng chứng, rồi trao tận tay tôi quyền định đoạt."

**S06_BOSS_SHOWDOWN_C** (11s) — Damon mất sạch vẻ ngạo mạn, giọng lạc đi khi lùi sát lan can. Lyra khép môi, nhìn Damon không chút dao động.

**DAMON:** "Lyra, khoan đã. Ta lớn lên cùng nhau ở đây mà. Để tôi giữ tước hiệu, tôi sẽ nhường nửa lãnh thổ."

**S06_BOSS_SHOWDOWN_D** (8s) — Lyra nâng chiếc chén đá nghi lễ bằng hai tay trên bậc đài đá, quyết định số phận của nó. Damon nín thở, mắt dán chặt vào chiếc chén trong tay Lyra. Góc thấp: Lyra giơ cao chiếc chén đá lên quá đầu trên bậc đài.

**[LỰA CHỌN 11]**
* **11A (Đập vỡ chén độc, đánh thức dấu ấn Alpha)** → `END_TRUE_SUPREME`
* **11B (Buộc Damon tự thú và nộp lại huy hiệu)** → `END_REDEEM` *(cần cờ SILVER_CHALICE_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần thử bạc trong chén nghi lễ trước

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Trả lại huy hiệu *(Redemption)*

Damon tự thú trước hội đồng trưởng lão và tháo huy hiệu sói bạc đặt lên cuộn lệnh. Maren kéo chiếc ghế đầu bàn cho Lyra ngồi xuống.

**END_REDEEM_A** (10s) — Damon đứng ở bục đồng, không còn vẻ kiêu ngạo, cổ áo đã trống, đặt huy hiệu sói bạc lên cuộn lệnh. Sáu trưởng lão đứng dậy khỏi bàn sồi, im lặng nhìn Damon.

**DAMON:** "Tôi đã ra lệnh bỏ bạc vào chén cô ấy suốt mười năm. Đêm nay tôi xin nộp lại huy hiệu cho hội đồng."

**END_REDEEM_B** (9s) — Maren tự tay kéo chiếc ghế gỗ sồi chạm khắc ở đầu bàn hội đồng cho Lyra.

**MAREN:** "Cuối cùng chất độc cũng đã rời khỏi đại sảnh này. Ngồi vào ghế của mẹ con ở bàn hội đồng đi, Lyra."

**END_REDEEM_C** (11s) — Lyra khép môi, đặt chiếc chén đá nghi lễ lên bàn gỗ sồi và ngồi vào chiếc ghế được mời.

**LYRA (VO):** "Lời thú tội không trả lại mười mùa đông bị cướp, nhưng chén đã sạch và ghế là của tôi."

*Sau kết cục: Quay lại lúc bà Maren lên tiếng → `S02` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Rời rừng sương *(Bittersweet)*

Ronan gạch bỏ cuộn lệnh trục xuất và đưa Lyra rời khỏi lãnh thổ Silverpine. Dòng máu của cô được tự do, nhưng sau lưng cô, Damon vẫn giữ ghế thủ lĩnh và nâng cốc cười.

**END_BITTERSWEET_A** (7s) — Ronan vạch mũi dao sắt gạch nát dấu sáp trên cuộn lệnh trục xuất.

**END_BITTERSWEET_B** (10s) — Ronan cài khóa sắt áo choàng cho Lyra bên cánh cửa mở. Lyra khép môi, thở ra chậm, nhẹ nhõm xen tiếc nuối.

**RONAN:** "Danh dự cô đã được rửa sạch và đèo phương Bắc đã mở. Cô sẽ không phải uống thuốc độc của họ nữa."

**END_BITTERSWEET_C** (11s) — Damon ở tiền cảnh vẫn nâng cốc cười giữa các trưởng lão; xa phía cửa, Lyra khép môi đứng trước màn sương đêm.

**LYRA (VO):** "Sói trong tôi thức giấc nơi rừng Bắc, nhưng Damon vẫn cai trị Silverpine. Lần sau, tôi sẽ phơi bày tất cả."

*Sau kết cục: Quay lại công bố sổ huyết thống → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về trang sổ bị cắt → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Chén rượu khóa máu *(Karma)*

Lyra điểm chỉ và uống cạn chén rượu tiễn biệt mà chưa từng thử bạc trong chén. Liều bạc cuối cùng dập tắt vĩnh viễn dòng máu sói trong người cô trước khi cô bị giải ra khỏi biên giới.

**END_KARMA_A** (5s) — Cận dấu ngón tay mực đỏ in đậm lên cuối cuộn lệnh trục xuất.

**END_KARMA_B** (8s) — Damon cuộn cuộn lệnh trục xuất đã điểm chỉ, cất vào áo rồi lạnh lùng quay lưng. Lyra khép môi, cúi mặt, không nhìn theo Damon.

**DAMON:** "Cạn ngụm cuối đó, bạc sẽ khóa chặt máu cô ta mãi mãi. Áp giải cô ta qua biên giới."

**END_KARMA_C** (11s) — Lyra khép môi, hạ chiếc chén đá đã uống cạn, dấu ấn trăng lưỡi liềm trên cổ mờ dần sang xám. Lyra khép môi, ngồi một mình trên ghế dài giữa đại sảnh trống vắng, nhìn chằm chằm chiếc chén đá nghi lễ.

**LYRA (VO):** "Dấu ấn trên cổ tôi nguội lạnh rồi mờ hẳn. Sự thật nằm trong chiếc chén đó. Tôi phải quay lại kiểm tra nó."

*Sau kết cục: Quay lại thử bạc trong chén nghi lễ → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Dấu ấn cháy sáng *(True)*

Lyra đập vỡ chiếc chén đá nhiễm bạc. Dấu ấn hình trăng lưỡi liềm trên cổ cô bừng sáng ánh vàng kim cùng đôi mắt hổ phách rực lửa; Ronan và toàn bộ bầy Silverpine đồng loạt quỳ xuống.

**END_TRUE_SUPREME_A** (8s) — Lyra ném chiếc chén đá nghi lễ vỡ tan trên sàn đá. Cận các mảnh chén đá văng tung tóe trên sàn đá. Damon giật mình lùi lại, mảnh vỡ dưới chân.

**END_TRUE_SUPREME_B** (9s) — Ronan đứng nhìn khi Lyra đứng thẳng trên đống mảnh chén vỡ, quay về phía anh; dấu ấn trăng lưỡi liềm trên cổ cô bừng sáng ánh vàng, đôi mắt ánh sắc hổ phách. Mười hai thành viên bầy đứng bật dậy khỏi bàn sồi, nhìn lên đài đá.

**LYRA:** "Không còn nhiếp chính nữa. Hãy nhìn cổ tôi. Ai mới là chủ Silverpine?"

**END_TRUE_SUPREME_C** (11s) — Ronan quỳ một gối trước mặt Lyra, ngước nhìn cô. Toàn bộ bầy quỳ xuống khắp đại sảnh, Ronan quỳ trước Lyra.

**RONAN:** "Thủ lĩnh Tối cao đã trỗi dậy. Bầy của anh thuộc về em, Lyra, bất cứ khi nào em chọn sánh bước cùng anh."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

# KỊCH BẢN PHÂN NHÁNH — MY ENEMY'S ASSISTANT: TRỢ LÝ CỦA KẺ THÙ

> Bản kịch bản game `GM18` (`kich-ban-game/18_my_enemys_assistant`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *MY ENEMY'S ASSISTANT*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Tình cấm kỵ nơi công sở, đấu trí hội đồng quản trị, căng thẳng chậm rãi · Mỹ · Manhattan · Trợ lý của kẻ thù và ổ khóa bỏ ngỏ

**Cơ chế:** kịch bản game GM18 · 11 cảnh, 5 kết cục, 11 lựa chọn · 2 cờ: `forged_buyout_found`, `vp_forgery_proved` · 1 lượt chơi 91–469s (trung vị 320s)

**Cấu trúc:** Tung ngay chiếc USB để lật đổ vị CEO bạn căm ghét, hay mở hồ sơ mật trước giờ họp hội đồng?

> Ava Lane làm trợ lý riêng cho CEO Owen Kessler sáu tháng để tìm bằng chứng anh ta hủy hoại cha cô. Mười phút trước cuộc bỏ phiếu hội đồng, Owen bỏ ngỏ chiếc USB mật còn Richard Hayes, người bạn thân của cha cô, giục cô ký đơn bãi nhiệm. Hai người đàn ông cùng nhắm vào chữ ký của cô: một người giả chữ ký cha cô, người kia để ngỏ chiếc USB cho cô tự đọc.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `forged_buyout_found` | Cần mở USB đọc hồ sơ nhà Lane trước |
| `vp_forgery_proved` | Cần kiểm tra mã công chứng khẩn trên máy tính bảng kiểm toán trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Mười phút trước giờ bỏ phiếu"]
    S01 --> C1{"LỰA CHỌN 1: Mười phút trước giờ bỏ phiếu"}
    C1 -->|"1A · Cắm USB, mở hồ sơ nhà Lane trước (đặt cờ FORGED_BUYOUT_FOUND)"| S01_INSPECT
    C1 -->|"1B · Đập thẻ nhân viên xuống bàn, đối chất Owen"| S01_TAUNT
    C1 -->|"1C · Gửi nguyên chiếc USB cho nhà báo, không mở"| END_LEAK
    S01_INSPECT["S01_INSPECT · Ngày ký sau cơn đột quỵ"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Ngày ký sau cơn đột quỵ"}
    C2 -->|"2A · Kiểm tra mã công chứng khẩn R-409 trên máy tính bảng kiểm toán (đặt cờ VP_FORGERY_PROVED)"| S01_CLUE_HUB
    C2 -->|"2B · Bỏ qua thiết bị, mang hai trang giấy lên phòng họp ngay (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02_BRINK
    S01_TAUNT["S01_TAUNT · Chiếc thẻ cài lại"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Chiếc thẻ cài lại"}
    C3 -->|"3A · Cầm lấy chiếc USB và mở hồ sơ ra (đặt cờ FORGED_BUYOUT_FOUND)"| S01_INSPECT
    C3 -->|"3B · Mời cố vấn pháp lý của CEO vào nghe tin từ viện St. Luke"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Mã ghi đè R-409 lúc hai giờ mười bốn"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Mã ghi đè R-409 lúc hai giờ mườ…"}
    C4 -->|"4A · Mang hai trang giấy in thẳng lên phòng họp (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02_BRINK
    C4 -->|"4B · Đi tìm Paige, cố vấn của Owen, để cô ấy nói trước hội đồng (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02
    S02_BRINK["S02_BRINK · Hai trang giấy trên bàn họp"]
    S02_BRINK --> C5{"LỰA CHỌN 5: Hai trang giấy trên bàn họp"}
    C5 -->|"5A · Chờ cố vấn pháp lý của Owen công bố hồ sơ quỹ ủy thác (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02
    C5 -->|"5B · Nhặt giấy lên, áp vào vách kính cho cả hội đồng xem (cần cờ VP_FORGERY_PROVED: đi 2A)"| S04_BROADCAST
    C5 -->|"5C · Để lại hai trang giấy cho cố vấn của Owen rồi rời khỏi tòa nhà"| END_BITTERSWEET
    S01_PRESSURE["S01_PRESSURE · Tin từ viện St. Luke"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Tin từ viện St. Luke"}
    C6 -->|"6A · Lên thẳng phòng họp ngay bây giờ"| S03
    C6 -->|"6B · Dành năm phút đọc chiếc USB trước (đặt cờ FORGED_BUYOUT_FOUND · khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))"| S01_INSPECT
    S02["S02 · Ba mươi sáu kỳ viện phí"]
    S02 --> C7{"LỰA CHỌN 7: Ba mươi sáu kỳ viện phí"}
    C7 -->|"7A · Áp hai trang giấy lên vách kính, nêu tên mã công chứng khẩn R-409 (cần cờ VP_FORGERY_PROVED: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · Cho Richard đường lui: ký trả cổ phần ngay đêm nay (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| END_REDEEM
    C7 -->|"7C · Lặng lẽ rời đi, để lại hai trang giấy cho Paige"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Hai trang giấy, một chữ ký"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Hai trang giấy, một chữ ký"}
    C8 -->|"8A · Hỏi thẳng Owen: anh biết từ bao giờ?"| S06_BOSS_SHOWDOWN
    C8 -->|"8B · Cho Richard đường lui: ký trả cổ phần ngay đêm nay (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| END_REDEEM
    S03["S03 · Phòng họp tầng 49"]
    S03 --> C9{"LỰA CHỌN 9: Phòng họp tầng 49"}
    C9 -->|"9A · Tiến lại gần Richard, nghe ông ta nói riêng"| S03_TERMS
    C9 -->|"9B · Xin phép ra ngoài, quay lại đọc chiếc USB (đặt cờ FORGED_BUYOUT_FOUND · khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))"| S01_INSPECT
    C9 -->|"9C · Đặt hai trang giấy in lên bàn họp (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02_BRINK
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Một ổ khóa bỏ ngỏ, một ổ khóa chốt chặt"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Một ổ khóa bỏ ngỏ, một ổ khóa c…"}
    C10 -->|"10A · Trượt tờ đơn chưa ký sang cho Paige, để hội đồng bỏ phiếu phế Richard"| END_TRUE_SUPREME
    C10 -->|"10B · Bắt Richard ký trả cổ phần ngay tại bàn (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| END_REDEEM
    S03_TERMS["S03_TERMS · Cây bút của Richard"]
    S03_TERMS --> C11{"LỰA CHỌN 11: Cây bút của Richard"}
    C11 -->|"11A · Làm chứng cho đơn và giao USB cho Richard (khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))"| END_KARMA
    C11 -->|"11B · Từ chối, quay lại đọc chiếc USB (đặt cờ FORGED_BUYOUT_FOUND · khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))"| S01_INSPECT
    C11 -->|"11C · Đặt hai trang giấy in lên bàn họp (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02_BRINK
    C11 -->|"11D · Đứng dậy, mời Paige nói trước hội đồng (cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02
    END_LEAK(["SPECIAL ENDING · Bấm gửi trước khi đọc"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Chưa ai phán quyết, Richard còn ngồi đó"])
    END_REDEEM(["REDEMPTION ENDING · Cổ phần về nhà, USB ở lại trong túi"])
    END_TRUE_SUPREME(["TRUE ENDING · Bảy chiếc ghế quay đi"])
    END_KARMA(["BAD ENDING (KARMA) · Tiếp tay cho kẻ cướp"])
```

### Tuyến nhân vật
* **Ava:** Trợ lý điều hành của CEO / Nữ chính tìm bằng chứng cho cha
* **Owen:** CEO Kessler Capital, người Ava ngỡ đã bức cha cô phá sản
* **Richard:** Phó chủ tịch Kessler Capital, bạn cũ của cha Ava và kẻ giả chữ ký
* **Paige:** Trưởng ban Pháp chế kiêm Quản lý Quỹ tín thác của Owen

**Chủ đề:** Kẻ thù bạn nhìn thấy mỗi ngày đôi khi là người duy nhất giữ cho bạn không sụp đổ

---

### S01 · Mười phút trước giờ bỏ phiếu · 54s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Chiếc USB bạc nằm cạnh ghế CEO bỏ trống: Ava biết Owen chưa từng quên ổ khóa, vậy mà hôm nay anh bỏ ngỏ. Một bàn tay đập tờ đơn bãi nhiệm xuống bên cạnh; Richard bảo cô làm chứng, vì mười phút nữa Owen Kessler hết đời. Ông ta đòi thêm chiếc USB và hứa lo tiền phòng bệnh cho cha cô. Owen bước vào, đẩy USB tới tay cô và bảo cô đọc trước khi ký, vì thứ gì anh đưa ra Richard cũng gọi là giả.

**S01_A** (6s) — Cận chiếc USB bạc nằm trên mặt bàn đá cạnh tấm biển đồng khắc 'O. KESSLER, CEO'; chiếc ghế CEO bỏ trống mờ phía sau. Cận bàn tay tay áo sọc, khuy măng sét vàng, đập tờ đơn ủy quyền bãi nhiệm xuống mặt bàn ngay cạnh chiếc USB. Cận Ava khép môi, vai giật nhẹ vì tiếng đập, mắt ngước lên nhìn Richard ngoài khung.

**AVA (VO):** "Owen chưa bao giờ quên ổ khóa. Hôm nay anh ta bỏ ngỏ một cái."

**S01_B** (9s) — Richard chống một bàn tay lên tờ đơn bãi nhiệm, cây bút máy vàng đặt chéo trên đó, chồm tới nói thấp và gắt; tay áo sọc và khuy măng sét vàng vào khung. Ava khép môi, mắt trượt từ tờ đơn xuống chiếc USB bạc dưới đầu ngón tay mình, mưa chảy dọc kính phía sau.

**RICHARD:** "Làm chứng đi, cháu. Mười phút nữa là bỏ phiếu, Owen Kessler hết đời."

**S01_C** (8s) — Cận chiếc USB bạc nằm cạnh tờ đơn; một đầu ngón tay đặt lên nó khi mưa chảy dọc ô kính phía sau. Ava đứng sau bàn, thẻ nhân viên bạc cài ở cạp váy; một bên là tờ đơn bãi nhiệm, bên kia là chiếc USB bạc; cô không nhúc nhích.

**AVA (VO):** "Bảy giờ kém mười. Richard Hayes đã đưa tôi vào làm việc này. Giờ ông ta muốn tên tôi."

**S01_D** (11s) — Richard chồm qua góc bàn, gõ đầu ngón tay lên ô chữ ký người làm chứng còn trống của tờ đơn. Ava khép môi, bàn tay nằm phẳng trên bàn, không chạm vào cây bút.

**RICHARD:** "Owen quên khóa kho lưu trữ rồi, cháu. Làm chứng cho đơn này, đưa chú chiếc USB, chú sẽ lo tiền phòng bệnh cho cha cháu."

**S01_E** (9s) — Ava khép môi, hai đầu ngón tay đè nhẹ lên chiếc USB bạc, nhìn xuống nó. Owen bước qua cửa kính văn phòng, không thèm nhìn Richard, đi thẳng về phía bàn làm việc.

**AVA (VO):** "Anh ta trả lương cho tôi. Tôi nhận việc này để hủy diệt anh ta. Cha tôi đang nằm viện ở St. Luke."

**S01_F** (11s) — Owen đẩy chiếc USB bạc sát tay Ava rồi hạ tay khỏi mép bàn, nói thấp giọng. Bàn tay Ava khép lại quanh chiếc USB, mắt cô ngước lên nhìn Owen ngoài khung.

**OWEN:** "Cô săn tìm hồ sơ nhà Lane từ tháng Tư. Mở nó ra trước khi ký. Nếu chính tôi nói ra, sẽ không ai tin."

**[LỰA CHỌN 1]**
* **1A (Cắm USB, mở hồ sơ nhà Lane trước)** → `S01_INSPECT` *(đặt cờ FORGED_BUYOUT_FOUND)*
* **1B (Đập thẻ nhân viên xuống bàn, đối chất Owen)** → `S01_TAUNT`
* **1C (Gửi nguyên chiếc USB cho nhà báo, không mở)** → `END_LEAK`

### S01_INSPECT · Ngày ký sau cơn đột quỵ · 42s

*Mở USB đọc hồ sơ: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`, `S03`, `S03_TERMS`*

> Ava cắm USB và in hai trang: hợp đồng thâu tóm 2023 và trang tín dụng 2019. Richard bảo cô đừng đọc. Cô thấy hợp đồng ký ngày 14 tháng Ba, năm ngày sau khi cha cô đột quỵ, kèm mã công chứng R-409. Owen đặt máy tính bảng kiểm toán xuống cạnh tay cô, chỉ mã R-409 và nói cổ phần nhà Lane đã chuyển sang một công ty vỏ. Ava tự suy ra chủ của nó cần một nhân chứng không ai nghi ngờ: một người ghét Owen, một người như cô.

**S01_INSPECT_A** (8s) — Máy lướt dọc mép bàn đá tới Ava đang cắm USB vào cổng máy tính xách tay đen mỏng; bên cạnh, khay máy in nhả giấy. Cận màn hình máy tính: danh sách tệp ngắn, một tệp mờ tên FOR AVA nằm cuối danh sách; con trỏ lướt qua nó. Cận hai trang giấy vừa in nằm cạnh nhau trên khay: hợp đồng thâu tóm 2023 và trang tín dụng 2019, cả hai đều có chữ ký Garrick Lane.

**S01_INSPECT_B** (7s) — Richard đứng gần cửa, liếc đồng hồ, chỉnh khuy măng sét, giọng bắt đầu gắt.

**RICHARD:** "Đừng đọc cái đó, cháu. Chỉ là chỗ cha cháu ký nhượng cổ phần thôi. Ký đi."

**S01_INSPECT_C** (10s) — Cận dòng ngày ký và chữ ký Garrick Lane trên trang hợp đồng thâu tóm, mã công chứng R-409 in ngay bên dưới. Ava khép môi, chậm rãi ngước mắt khỏi trang giấy để nhìn Owen.

**AVA (VO):** "Ký tên Garrick Lane, ngày mười bốn tháng Ba. Cha tôi đột quỵ hôm mùng chín. Ông còn không cầm nổi cái thìa, nói gì đến ký."

**S01_INSPECT_D** (9s) — Owen đặt một máy tính bảng kiểm toán màu đen, màn hình tối, xuống cạnh tay Ava, tựa nhẹ vào mép bàn, giữ giọng thấp. Cận đầu ngón tay Ava dừng dưới dòng mã công chứng R-409 in dưới chữ ký trên trang hợp đồng.

**OWEN:** "Nhìn dưới chữ ký. Mã bốn-không-chín. Cổ phần của cha cô đã chuyển sang một công ty vỏ."

**S01_INSPECT_E** (8s) — Ava khép môi, chậm rãi kéo chiếc máy tính bảng kiểm toán tối màn hình về phía mình trên mặt bàn đá. Ava khép môi, các ngón tay ấn phẳng lên trang hợp đồng cạnh chiếc máy tính bảng, mắt dán vào mã R-409.

**AVA (VO):** "Chủ công ty vỏ đó cần một nhân chứng không ai nghi ngờ. Một người ghét Owen. Một người như tôi."

**[LỰA CHỌN 2]**
* **2A (Kiểm tra mã công chứng khẩn R-409 trên máy tính bảng kiểm toán)** → `S01_CLUE_HUB` *(đặt cờ VP_FORGERY_PROVED)*
* **2B (Bỏ qua thiết bị, mang hai trang giấy lên phòng họp ngay)** → `S02_BRINK` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước

### S01_TAUNT · Chiếc thẻ cài lại · 35s

*Đối chất Owen: Từ `S01`*

> Ava tháo thẻ trợ lý, đập xuống bàn và buộc tội Owen. Anh không gọi bảo vệ: anh cài lại thẻ vào cạp váy cô bằng hai ngón tay rồi bảo cô đọc chiếc USB trước khi quyết định nên hận ai.

**S01_TAUNT_A** (8s) — Ava tháo chiếc thẻ nhân viên khỏi cạp váy. Cận chiếc thẻ từ trượt dài trên mặt bàn đá, va vào chân chiếc USB rồi dừng lại.

**S01_TAUNT_B** (9s) — Ava chống hai nắm tay lên mặt bàn đá, khớp ngón trắng bệch, nói rành mạch từng chữ.

**AVA:** "Sáu tháng pha cà phê cho anh trong khi cha tôi nằm viện vì anh. Tôi hết chịu rồi."

**S01_TAUNT_C** (10s) — Owen nhặt thẻ lên, bước tới và cài lại nó vào cạp váy Ava bằng hai ngón tay, không chạm vào da cô. Ava khép môi, quai hàm cô siết lại khi nhìn xuống chiếc thẻ vừa được cài trở lại.

**OWEN:** "Bỏ việc thì dễ, cô Lane. Đọc chiếc USB trước. Rồi quyết định xem nên hận ai."

**S01_TAUNT_D** (8s) — Ava khép môi, nhìn chiếc USB bạc vẫn nằm nguyên trên bàn.

**AVA (VO):** "Anh ta không gọi bảo vệ. Không cao giọng. Chỉ cài lại thẻ cho tôi."

**[LỰA CHỌN 3]**
* **3A (Cầm lấy chiếc USB và mở hồ sơ ra)** → `S01_INSPECT` *(đặt cờ FORGED_BUYOUT_FOUND)*
* **3B (Mời cố vấn pháp lý của CEO vào nghe tin từ viện St. Luke)** → `S01_PRESSURE`

### S01_CLUE_HUB · Mã ghi đè R-409 lúc hai giờ mười bốn · 36s

*Đối chiếu nhật ký công chứng: Từ `S01_INSPECT`*

> Ava đọc nhật ký trên máy tính bảng kiểm toán: mã công chứng khẩn R-409 do R. Hayes dùng lúc 2 giờ 14 sáng, chủ của công ty vỏ giữ cổ phần nhà Lane, khi cha cô nằm phòng hồi sức. Richard mất vẻ hiền hậu, vu cho cha cô nợ cờ bạc và lao tới giật thiết bị; Owen chặn tay lại và bảo Ava mang nó lên phòng họp.

**S01_CLUE_HUB_A** (11s) — Ava khép môi, ngón tay dừng trước dòng nhật ký trên máy tính bảng kiểm toán. Cận dòng nhật ký hổ phách ghi tên R. Hayes sáng lên trên máy tính bảng kiểm toán.

**AVA (VO):** "Mã bốn-không-chín. R. Hayes ghi lúc hai giờ mười bốn sáng, khi cha tôi nằm phòng hồi sức ở St. Luke. Richard là chủ công ty vỏ đó."

**S01_CLUE_HUB_B** (6s) — Vẻ hiền hậu trên mặt Richard biến mất, bàn tay ông ta siết chặt nắm cửa.

**S01_CLUE_HUB_C** (10s) — Richard sải bước tới bàn, vươn tay giật máy tính bảng kiểm toán khỏi tay Ava. Bàn tay Owen ấn phẳng lên máy tính bảng kiểm toán, chặn Richard lại; Owen nhìn thẳng vào Richard.

**RICHARD:** "Cha cháu nợ cờ bạc, Ava. Xóa nhật ký đó đi trước khi cháu kéo tên ông ấy xuống bùn."

**S01_CLUE_HUB_D** (9s) — Qua vai Owen, anh bước chắn giữa Richard và Ava, đặt tay lên mép bàn cạnh cô.

**OWEN:** "Đừng chạm vào bàn của cô ấy, Richard. Ava, mang máy tính bảng lên lầu. Paige Lennox giữ quỹ đang trả tiền phòng cho cha cô."

**[LỰA CHỌN 4]**
* **4A (Mang hai trang giấy in thẳng lên phòng họp)** → `S02_BRINK` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước
* **4B (Đi tìm Paige, cố vấn của Owen, để cô ấy nói trước hội đồng)** → `S02` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước

### S02_BRINK · Hai trang giấy trên bàn họp · 32s

*Đặt trang giấy in lên bàn họp: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S03`, `S03_TERMS`*

> Ava đặt trang hợp đồng 2023 lên giữa bàn họp: cha cô đột quỵ hôm mùng chín tháng Ba mà trang này ghi ông ký ngày mười bốn. Richard cười khẩy bảo cô là con gái Garrick Lane đang nuôi hận và Owen đã trả tiền để cô câu giờ, rồi gạt trang giấy khỏi bàn cho rơi xuống chân cô; Paige chậm rãi đứng dậy, tháo kính.

**S02_BRINK_A** (6s) — Máy theo Ava đi dọc bàn họp gỗ gụ, hai trang giấy in trong tay, tiến lên đầu bàn trước ánh mắt các thành viên hội đồng.

**S02_BRINK_B** (10s) — Ava đặt trang hợp đồng thâu tóm xuống mặt bàn gỗ gụ, giọng đanh và rõ. Cận dòng ngày ký và chữ ký Garrick Lane trên trang hợp đồng nằm giữa bàn họp.

**AVA:** "Cha tôi đột quỵ hôm mùng chín tháng Ba. Trang này ghi ngày mười bốn. Ai đã cầm bút thay ông?"

**S02_BRINK_C** (9s) — Richard cười khẩy, quay sang những thành viên hội đồng ngồi gần nhất để tìm sự đồng tình. Richard dùng mu bàn tay gạt trang hợp đồng khỏi mặt bàn; nó lượn xuống sàn dưới chân Ava, cô đứng yên nhìn theo.

**RICHARD:** "Cô ta là con gái Garrick Lane, đang nuôi hận, thưa các vị. Owen và luật sư của hắn đã mua chuộc cô ta."

**S02_BRINK_D** (7s) — Paige chậm rãi đứng dậy ở giữa bàn họp, tháo chiếc kính titan xuống; trước ghế cô là tấm thẻ tên đồng nhỏ ghi P. LENNOX, COUNSEL.

**[LỰA CHỌN 5]**
* **5A (Chờ cố vấn pháp lý của Owen công bố hồ sơ quỹ ủy thác)** → `S02` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước
* **5B (Nhặt giấy lên, áp vào vách kính cho cả hội đồng xem)** → `S04_BROADCAST` *(cần cờ VP_FORGERY_PROVED: đi 2A)* · khi bị khóa: Cần kiểm tra mã công chứng khẩn trên máy tính bảng kiểm toán trước
* **5C (Để lại hai trang giấy cho cố vấn của Owen rồi rời khỏi tòa nhà)** → `END_BITTERSWEET`

### S01_PRESSURE · Tin từ viện St. Luke · 33s

*Sức ép trước giờ họp: Từ `S01_TAUNT`*

> Trưởng ban Pháp chế Paige Lennox bước vào, báo hội đồng đã ngồi đủ trên lầu và viện St. Luke vừa gọi: khoản thanh toán cho phòng của cha Ava tháng này chưa tới. Paige nhắc lại lời Owen nhờ chuyển: đọc chiếc USB trước giờ bỏ phiếu.

**S01_PRESSURE_A** (6s) — Paige đẩy cửa kính bước vào, cả căn phòng lập tức lặng đi.

**S01_PRESSURE_B** (10s) — Paige chỉnh lại gọng kính titan, nhìn thẳng về phía Ava.

**PAIGE:** "Bảy thành viên hội đồng đã ngồi trên lầu. Và viện St. Luke vừa gọi: khoản thanh toán của cha cô tháng này chưa tới."

**S01_PRESSURE_C** (9s) — Ava khép môi, ánh đèn bàn bằng đồng hắt lên gương mặt căng thẳng.

**AVA (VO):** "Richard đã thề sẽ lo tiền phòng bệnh cho cha tôi. Lỡ một kỳ là thứ Sáu ông bị chuyển xuống phòng chung."

**S01_PRESSURE_D** (8s) — Paige đặt cây bút bạc nằm song song với chiếc USB trên mặt bàn.

**PAIGE:** "Ngài Kessler nhờ tôi nói đúng một lần. Hãy đọc thứ trong chiếc USB đó trước khi bỏ phiếu."

**[LỰA CHỌN 6]**
* **6A (Lên thẳng phòng họp ngay bây giờ)** → `S03`
* **6B (Dành năm phút đọc chiếc USB trước)** → `S01_INSPECT` *(đặt cờ FORGED_BUYOUT_FOUND · khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))*

### S02 · Ba mươi sáu kỳ viện phí · 42s

*Paige công bố biên lai: Từ `S01_CLUE_HUB`, `S03_TERMS`, `S02_BRINK`*

> Paige xòe xấp lệnh chuyển tiền trên bàn họp: quỹ ủy thác của Owen đã chuyển cho viện St. Luke mười hai ngàn đô mỗi tháng suốt ba mươi sáu tháng, và sáng nay một lệnh chặn do R. Hayes ủy quyền đã dừng khoản chuyển. Richard cứng đờ. Owen nói cha Ava từng cảnh báo anh có kẻ trong công ty muốn chiếm công ty của ông, và anh đã không nghe.

**S02_A** (10s) — Paige bước tới giữa bàn, quét lòng bàn tay làm xấp lệnh chuyển tiền xanh nhạt xòe ra như bộ bài trên mặt gỗ gụ.

**PAIGE:** "Tôi là Paige Lennox, cố vấn pháp lý của ngài Kessler. Quỹ ủy thác của ngài đã chuyển cho viện St. Luke mười hai ngàn đô mỗi tháng, suốt ba mươi sáu tháng."

**S02_B** (9s) — Paige nhấc một tờ lệnh chuyển tiền có dấu đỏ lên ngang tầm mắt, nhìn thẳng vào Richard. Cận dấu đỏ hình chữ nhật đóng chặn ngang tờ lệnh chuyển tiền.

**PAIGE:** "Sáng nay lúc sáu giờ, một lệnh giữ đã chặn khoản chuyển tiền. Người ủy quyền là chính Richard Hayes."

**S02_C** (6s) — Richard khựng lại ở đầu bàn, bàn tay đang chỉnh khuy măng sét cứng đờ.

**S02_D** (8s) — Ava khép môi quay sang nhìn Owen, còn anh chỉ lặng lẽ nhìn xuống mặt bàn.

**AVA (VO):** "Ba năm tôi biết ơn Richard vì căn phòng đó. Người trả tiền lại chính là người tôi căm ghét."

**S02_E** (9s) — Owen đứng dậy cạnh ghế chủ tọa, buông tay khỏi lưng ghế, nhường khoảng trống bên vách kính cho Ava.

**OWEN:** "Một tuần trước cơn đột quỵ, cha cô cảnh báo có kẻ trong công ty tôi muốn chiếm công ty của ông. Tôi đã không nghe."

**[LỰA CHỌN 7]**
* **7A (Áp hai trang giấy lên vách kính, nêu tên mã công chứng khẩn R-409)** → `S04_BROADCAST` *(cần cờ VP_FORGERY_PROVED: đi 2A)* · khi bị khóa: Cần kiểm tra mã công chứng khẩn trên máy tính bảng kiểm toán trước
* **7B (Cho Richard đường lui: ký trả cổ phần ngay đêm nay)** → `END_REDEEM` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước
* **7C (Lặng lẽ rời đi, để lại hai trang giấy cho Paige)** → `END_BITTERSWEET`

### S04_BROADCAST · Hai trang giấy, một chữ ký · 41s

*Áp hai trang giấy lên vách kính: Từ `S02_BRINK`, `S02`*

> Ava áp trang tín dụng 2019 lên vách kính phòng họp, đặt ngón tay dưới nét ngang chữ T của chữ ký Garrick Lane, rồi đặt trang hợp đồng 2023 đè lên: dưới ánh chiều mưa, hai nét ngang trùng khít, và khi cô trượt trang trên đi một phân thì chúng tách thành đường kép rồi khớp lại chính xác. Cô nói không ai ký hai lần giống hệt nhau và đẩy máy tính bảng kiểm toán dọc bàn để các thành viên hội đồng đọc mã công chứng khẩn R-409 của Richard. Richard đập bàn làm tấm biển R. HAYES nảy lên, gào rằng chính ông ta đưa cô vào ghế đó và đã tin cô.

**S04_BROADCAST_A** (14s) — Cận chữ ký Garrick Lane trên trang tín dụng 2019 áp vào mặt kính mưa, một đầu ngón tay đặt ngay dưới nét ngang đậm của chữ T. Cận hai bàn tay Ava đặt trang hợp đồng 2023 đè khít lên trang 2019 trên mặt kính; hai chữ ký chồng nhau sáng xuyên qua hai lớp giấy trong ánh chiều mưa. Cận hai nét ngang chữ T: ngón cái Ava trượt trang trên đi một phân, hai nét tách thành đường kép rồi khớp lại chính xác.

**S04_BROADCAST_B** (10s) — Ava quay khỏi vách kính, giơ hai trang giấy chồng lên trước ngực, nhìn thẳng về phía đầu bàn. Cận bàn tay Ava đẩy máy tính bảng kiểm toán trượt dọc mặt bàn gỗ gụ, dòng nhật ký hổ phách quay về phía các thành viên hội đồng.

**AVA:** "Không ai ký hai lần giống hệt nhau. Có kẻ đã đồ lại chữ ký của cha tôi. Mã bốn-không-chín là của Richard."

**S04_BROADCAST_C** (9s) — Richard đập bàn tay xuống mặt bàn gỗ gụ làm tấm biển đồng R. HAYES nảy lên, chỉ thẳng vào Ava, mồ hôi lấm tấm dọc thái dương. Ava khép môi, đứng yên nhìn thẳng vào ông ta, không lùi nửa bước.

**RICHARD:** "Chính chú đưa cháu vào ghế đó, Ava! Chú đã tin cháu! Đừng quay lưng với chú!"

**S04_BROADCAST_D** (8s) — Ava khép môi, hạ hai trang giấy xuống, mắt cô không còn sợ hãi. Owen không nói gì với hội đồng, chỉ đứng yên nhìn thẳng vào mắt Ava.

**AVA (VO):** "Nhân chứng. Không phải người nhà. Ông ta chưa bao giờ coi tôi là gì ngoài một chữ ký."

**[LỰA CHỌN 8]**
* **8A (Hỏi thẳng Owen: anh biết từ bao giờ?)** → `S06_BOSS_SHOWDOWN`
* **8B (Cho Richard đường lui: ký trả cổ phần ngay đêm nay)** → `END_REDEEM` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước

### S03 · Phòng họp tầng 49 · 31s

*Bước vào phòng họp hội đồng: Từ `S01_PRESSURE`*

> Tại phòng họp tầng 49, Ava đứng sau ghế CEO của Owen, bên cạnh tấm biển đồng R. HAYES trên bàn. Richard đứng dậy xin hội đồng xem một việc khẩn trước ngân sách: cô Lane sẽ làm chứng cho đơn ủy quyền bãi nhiệm. Phía sau, Paige ngồi xuống cuối bàn, đặt một tập hồ sơ đen ngay ngắn trước mặt.

**S03_A** (6s) — Toàn cảnh phòng họp gỗ gụ, Ava đi bên trái phía sau Owen bên phải giữa bảy thành viên hội đồng.

**S03_B** (9s) — Cận tấm biển đồng khắc tên R. HAYES trên mặt bàn gỗ gụ cạnh ly nước. Ava khép môi, đứng thẳng lưng phía sau ghế da của Owen.

**AVA (VO):** "Một trợ lý giỏi đứng sau ghế. Tối nay bảy cánh tay giơ lên sẽ quyết định ai ngồi vào đó."

**S03_C** (10s) — Richard đứng ở đầu bàn họp, hướng ánh mắt của các thành viên hội đồng về phía Ava.

**RICHARD:** "Trước khi bàn ngân sách, hội đồng có một việc khẩn. Cô Lane sẽ làm chứng cho đơn ủy quyền bãi nhiệm."

**S03_D** (6s) — Ngón tay Ava siết nhẹ mép cặp hồ sơ trước ngực. Phía sau, Paige ngồi xuống ghế cuối bàn họp, đặt một tập hồ sơ đen ngay ngắn trước mặt và khép hai tay lên trên.

**[LỰA CHỌN 9]**
* **9A (Tiến lại gần Richard, nghe ông ta nói riêng)** → `S03_TERMS`
* **9B (Xin phép ra ngoài, quay lại đọc chiếc USB)** → `S01_INSPECT` *(đặt cờ FORGED_BUYOUT_FOUND · khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))*
* **9C (Đặt hai trang giấy in lên bàn họp)** → `S02_BRINK` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước

### S06_BOSS_SHOWDOWN · Một ổ khóa bỏ ngỏ, một ổ khóa chốt chặt · 50s

*Đối chất Owen: Từ `S04_BROADCAST`*

> Ava hỏi Owen có biết từ trước không. Anh nhận đã biết mười một tháng và bỏ ngỏ chiếc USB cho cô vì mọi thứ anh đưa ra đều bị gạt đi, rồi xin lỗi. Richard sải tới đầu bàn, trượt tờ đơn bãi nhiệm cùng cây bút vàng tới tay Ava, rút điện thoại bấm số gọi viện St. Luke và đặt giữa bàn bật loa ngoài, dọa nếu cô không ký thì đêm nay cha cô bị chuyển khỏi phòng bệnh. Tổng đài St. Luke trả lời trên loa: quyền của Richard với tiền phòng của cha Ava đã bị thu hồi lúc sáu giờ năm mươi hai, từ giờ cô Lennox là người ký thanh toán. Owen bảo ông ta gọi tiếp đi.

**S06_BOSS_SHOWDOWN_A** (8s) — Ava đứng sát Owen bên bàn họp gỗ gụ, nói thấp và đều. Owen đứng yên chịu đựng, vết sẹo bên hàm trái căng lên, ánh mắt không né tránh.

**AVA:** "Anh biết từ bao giờ? Sáu tháng qua, và tôi đã hận anh."

**S06_BOSS_SHOWDOWN_B** (9s) — Owen đứng thẳng bên bàn họp gỗ gụ, hai tay buông thõng, nói thẳng, không che giấu gì.

**OWEN:** "Mười một tháng rồi. Tôi đưa gì ra họ cũng gạt đi. Nên tôi để ngỏ chiếc USB cho cô. Tôi xin lỗi."

**S06_BOSS_SHOWDOWN_C** (8s) — Richard sải bước dọc bàn họp tới đầu bàn, trượt tờ đơn bãi nhiệm có cây bút vàng nằm vắt ngang dọc mặt gỗ gụ tới tay Ava. Cận bàn tay Richard rút điện thoại đen khỏi túi áo vest và bấm một dãy số. Cận chiếc điện thoại đặt giữa mặt bàn gỗ gụ, màn hình gọi đi hiện tên tổng đài St. Luke, biểu tượng loa ngoài sáng lên.

**S06_BOSS_SHOWDOWN_D** (10s) — Richard chống một bàn tay xuống mặt bàn cạnh chiếc điện thoại đang đổ chuông, mồ hôi chảy dọc thái dương, giọng thì thào đe dọa. Hai tay Ava giữ tờ đơn ủy quyền bãi nhiệm Richard vừa trượt tới, cầm ở hai mép, ô chứng kiến còn trống.

**RICHARD:** "Ký đi, Ava, không thì đêm nay cha cháu bị chuyển khỏi phòng bệnh. Nghe đi. Nó đang đổ chuông."

**S06_BOSS_SHOWDOWN_E** (9s) — Cận màn hình điện thoại: cuộc gọi đã được nhấc máy, đồng hồ cuộc gọi bắt đầu chạy, biểu tượng loa nhấp nháy theo giọng nói. Richard đứng chết lặng, khuôn mặt tái dần, miệng khép, bàn tay trên mặt bàn từ từ co lại.

**TỔNG ĐÀI ST. LUKE (LOA NGOÀI):** "Ông Hayes, quyền của ông với tiền phòng của ông Lane đã bị thu hồi lúc sáu giờ năm mươi hai. Từ giờ cô Lennox là người ký thanh toán."

**S06_BOSS_SHOWDOWN_F** (6s) — Owen đứng cạnh Ava, giọng bình thản, mắt nhìn thẳng về phía Richard ngoài khung.

**OWEN:** "Gọi tiếp đi, Richard."

**[LỰA CHỌN 10]**
* **10A (Trượt tờ đơn chưa ký sang cho Paige, để hội đồng bỏ phiếu phế Richard)** → `END_TRUE_SUPREME`
* **10B (Bắt Richard ký trả cổ phần ngay tại bàn)** → `END_REDEEM` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước

### S03_TERMS · Cây bút của Richard · 34s

*Sau lời mở màn của Richard: Từ `S03`*

> Bên vách kính phòng họp, Richard chìa bút và tờ đơn, đòi cô làm chứng và giao USB, nói phòng của cha cô sẽ vẫn được trả đủ và ngầm dọa nếu cô từ chối. Tay ông ta run trên cây bút. Paige cảnh báo tên cô trên đơn sẽ kéo theo mọi lời dối phía trên.

**S03_TERMS_A** (10s) — Richard chìa cây bút cùng tờ đơn ủy quyền bãi nhiệm, thân người chắn lối quay lại bàn họp.

**RICHARD:** "Làm chứng cho đơn, đưa chú chiếc USB. Phòng của cha cháu vẫn được trả đủ. Cháu từ chối, chú không dám hứa."

**S03_TERMS_B** (8s) — Ava khép môi, nhìn thẳng vào bàn tay đang cầm bút của Richard.

**AVA (VO):** "Hai mươi năm là bạn thân của cha tôi. Vậy mà tay ông ta đang run trên cây bút."

**S03_TERMS_C** (9s) — Paige đi ngang vách kính, dừng lại nửa nhịp, không ngoảnh đầu.

**PAIGE:** "Khi tên cô nằm trên đơn đó, cô Lane, cô phải gánh mọi lời dối viết phía trên."

**S03_TERMS_D** (7s) — Cây bút và tờ đơn nằm giữa hai người, tay Ava dừng cách đó một khoảng.

**[LỰA CHỌN 11]**
* **11A (Làm chứng cho đơn và giao USB cho Richard)** → `END_KARMA` *(khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))*
* **11B (Từ chối, quay lại đọc chiếc USB)** → `S01_INSPECT` *(đặt cờ FORGED_BUYOUT_FOUND · khi CHƯA có cờ FORGED_BUYOUT_FOUND (1A / 3A / 6B / 9B / 11B))*
* **11C (Đặt hai trang giấy in lên bàn họp)** → `S02_BRINK` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước
* **11D (Đứng dậy, mời Paige nói trước hội đồng)** → `S02` *(cần cờ FORGED_BUYOUT_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở USB đọc hồ sơ nhà Lane trước

---

### HỆ THỐNG KẾT CỤC

#### END_LEAK · SPECIAL ENDING – Bấm gửi trước khi đọc *(Kết phụ)*

Ava bấm gửi toàn bộ chiếc USB cho một tòa soạn mà không đọc một tệp. Cô đẩy cửa bước vào phòng họp đúng lúc bảy chiếc điện thoại cùng sáng lên, Owen cúi nhìn màn hình, quai hàm siết lại. Richard đứng dậy bình thản cảm ơn Ava: hồ sơ trong USB ghi công ty của Owen thâu tóm công ty cha cô, tên ông ta không có trong đó, tên Owen thì có. Ava đứng một mình trong hành lang kính; viện St. Luke gọi báo khoản tiền phòng của cha cô bị trả lại.

**END_LEAK_A** (6s) — Cận ngón tay Ava bấm phím Enter trên chiếc máy tính đen mỏng, chiếc USB bạc cắm bên cạnh cổng. Cận màn hình máy tính: một dải xanh lá nhỏ hiện chữ SENT, dòng người nhận ghi TO: NEWS DESK, chiếc USB bạc vẫn cắm ở mép máy. Ava khép môi, gương mặt lờ mờ ánh sáng máy tính, ghế lăn lùi khi cô đứng dậy đi ra cửa, mưa chảy dọc kính sau lưng.

**END_LEAK_B** (9s) — Toàn cảnh bàn họp: bảy chiếc điện thoại trên mặt bàn gỗ gụ sáng lên nối tiếp nhau, các thành viên hội đồng cúi xuống nhìn. Owen cúi nhìn điện thoại trước mặt, quai hàm siết lại, vết sẹo bên hàm trái nổi lên. Ava đẩy cánh cửa gỗ gụ của phòng họp bước vào, điện thoại trong tay cô cũng rung lên, các thành viên hội đồng lần lượt ngẩng lên nhìn.

**END_LEAK_C** (12s) — Richard chậm rãi đứng dậy, không liếc điện thoại trước mặt, khẽ cười nhìn Ava. Ava khép môi, đứng cứng đờ, nhìn lại ông ta không chớp mắt.

**RICHARD:** "Cảm ơn cháu, Ava. Hồ sơ ghi công ty của Owen thâu tóm công ty cha cháu. Tên chú không có trong đó. Tên Owen thì có."

**END_LEAK_D** (10s) — Ava đứng một mình trong hành lang kính mưa, khép môi, điện thoại rung trong tay, ngón cái lơ lửng trên màn hình.

**AVA (VO):** "Tôi muốn Owen biến mất. Tôi vừa tự tay đưa dao cho Richard. Rồi viện St. Luke gọi: khoản tiền phòng của cha tôi bị trả lại."

*Sau kết cục: Quay lại trước khi bấm gửi: đọc chiếc USB → `S01_INSPECT` · Quay lại trước khi bấm gửi: đối chất Owen → `S01_TAUNT`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Chưa ai phán quyết, Richard còn ngồi đó *(Bittersweet)*

Ava để lại hai trang giấy cho Paige rồi rời phòng họp trước khi hội đồng kịp bỏ phiếu. Owen hoãn cuộc bỏ phiếu cho tới khi luật sư đọc hai trang đó và bảo đảm chi phí chăm sóc cha Ava trọn đời. Sau vách kính Richard vẫn ngồi ghế phó chủ tịch; chiếc USB còn trong tay Ava khi cửa thang máy khép lại và Owen đứng lặng ở cuối hành lang nhìn theo, không giữ cô lại.

**END_BITTERSWEET_A** (7s) — Paige khép tập hồ sơ đen lên hai trang giấy Ava vừa để lại rồi đẩy nó vào giữa bàn họp gỗ gụ.

**END_BITTERSWEET_B** (9s) — Owen bên trái nói thấp với Ava bên phải, cô đã vắt áo khoác trên tay; giữa bàn là tập hồ sơ đen.

**OWEN:** "Tôi hoãn cuộc bỏ phiếu cho đến khi luật sư đọc hai trang đó. Chi phí chăm sóc cha cô đã lo trọn đời. Về nhà đi, Ava."

**END_BITTERSWEET_C** (11s) — Ava khép môi bước ra hành lang; sau vách kính Richard vẫn ngồi ở đầu bàn, quai hàm siết lại, các thành viên hội đồng xì xào quanh ông ta. Từ trong thang máy nhìn ra qua khe cửa đang khép: Ava ở tiền cảnh nhìn từ sau vai, chiếc USB bạc trong lòng bàn tay; Owen là bóng nhỏ đứng ở cuối hành lang kính, nhìn theo.

**AVA (VO):** "Cha tôi đã an toàn, và Owen không giữ tôi lại. Hội đồng chưa quyết gì cả. Richard vẫn giữ ghế. Tôi đã đi trước khi biết ai thắng."

*Sau kết cục: Quay lại, áp hai trang giấy lên vách kính → `S04_BROADCAST` · [⏪ Quay lại kiểm tra mã công chứng khẩn R-409] Về máy tính bảng kiểm toán → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Cổ phần về nhà, USB ở lại trong túi *(Redemption)*

Ava đưa điều kiện: Richard ký chuyển cổ phần về quỹ của cha cô ngay tối nay, lặng lẽ, nếu không hai trang giấy sẽ tới tay một thẩm phán. Richard nhận đã giả chữ ký Garrick và ký trả tất cả, từ chức. Paige tự công chứng tại chỗ, có người làm chứng. Ava bỏ chiếc USB vào túi, và Richard nhìn theo nó.

**END_REDEEM_A** (11s) — Ava bên trái đẩy giấy hoàn trả cổ phần và cây bút máy qua mặt bàn gỗ gụ về phía Richard ngồi cúi đầu bên phải. Bàn tay Richard run run khép quanh cây bút máy, đầu ông ta cúi thấp.

**AVA:** "Năm ngày sau cơn đột quỵ, có kẻ đã ký thay ông ấy. Ký trả cổ phần tối nay, không thì một thẩm phán sẽ đọc hai trang này."

**END_REDEEM_B** (9s) — Richard ngồi cúi đầu bên bàn họp, ký giấy hoàn trả đặt đè lên trang hợp đồng năm 2023.

**RICHARD:** "Tôi đã giả chữ ký của Garrick. Tôi ký trả lại tất cả và từ chức ngay tối nay."

**END_REDEEM_C** (8s) — Paige đóng dấu công chứng lên giấy hoàn trả rồi đẩy nó về phía ghế của Ava.

**PAIGE:** "Tôi sẽ tự công chứng tại chỗ, Richard. Theo cách cũ. Có người làm chứng, không dùng mã."

**END_REDEEM_D** (10s) — Ava khép môi bỏ chiếc USB bạc vào túi áo khoác, Owen đứng bên kia bàn nhìn cô như nhìn một người ngang hàng. Richard ngẩng đầu, ánh mắt dõi theo cái túi nơi chiếc USB vừa biến mất.

**AVA (VO):** "Không còng tay. Không lên mặt báo. Công ty của cha tôi trở về nhà. Còn chiếc USB, tôi giữ trong túi."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Bảy chiếc ghế quay đi *(True)*

Ava trượt tờ đơn bãi nhiệm còn trống ô chứng kiến sang cho Paige. Bảy thành viên hội đồng cùng giơ tay, bảy chiếc ghế đồng loạt quay lưng lại với Richard, Paige đẩy tấm biển R. HAYES ra giữa bàn; Richard một mình ở đầu bàn, cây bút vàng ông ta trượt đi lăn khỏi mặt bàn. Khi phòng họp vắng, Ava đặt thẻ nhân viên xuống bàn và nghỉ việc; Owen nói giờ anh có thể nhờ chứ không ra lệnh nữa, và trong USB có một tệp mang tên cô mà anh chưa từng mở.

**END_TRUE_SUPREME_A** (11s) — Ava đẩy tờ đơn ủy quyền chưa ký, ô chứng kiến còn trống, qua mặt bàn gỗ gụ về phía Paige; Paige chặn nó lại bằng hai ngón tay. Toàn cảnh bảy thành viên hội đồng cùng giơ tay, bảy chiếc ghế da đồng loạt xoay lưng lại với đầu bàn; Paige ở tiền cảnh đẩy tấm biển đồng ra giữa bàn. Richard ngồi một mình ở đầu bàn, quai hàm siết chặt; cây bút máy vàng ông ta đã trượt đi lăn khỏi mép bàn ở tiền cảnh.

**END_TRUE_SUPREME_B** (9s) — Ava bên trái đặt thẻ nhân viên xuống mặt bàn gỗ gụ rồi ngước nhìn Owen bên phải trong phòng họp đã vắng. Khóe môi Owen nhích lên lần đầu tiên khi anh nhìn Ava.

**AVA:** "Tên cha tôi đã sạch. Có hiệu lực ngay lập tức, thưa anh Kessler, tôi nghỉ việc."

**END_TRUE_SUPREME_C** (8s) — Ava khép môi, nâng chiếc USB bạc ngang tầm mắt; sau lưng cô vách kính phòng họp phản chiếu ánh chiều mưa.

**AVA (VO):** "Anh ta chưa bao giờ quên ổ khóa. Một cái anh để ngỏ cho tôi. Một cái anh khóa chặt trước mặt Richard."

**END_TRUE_SUPREME_D** (11s) — Owen xoay vai về phía Ava bên ô kính mưa, giọng thấp. Cận chiếc USB bạc nằm trong lòng bàn tay Ava, đèn nhỏ nhấp nháy một lần.

**OWEN:** "Giờ anh có thể nhờ em thay vì ra lệnh. Trong chiếc USB có một tệp mang tên em. Anh chưa từng mở."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Tiếp tay cho kẻ cướp *(Karma)*

Ava ký làm chứng và giao USB mà không kiểm tra. Richard bỏ chiếc USB vào túi, tuyên bố Owen bị đình chỉ và mình làm Quyền CEO, rồi một nhân viên bảo vệ tháo thẻ của Ava khỏi cạp váy. Owen bị dẫn qua hành lang kính, nhìn cô một giây rồi im lặng bước tiếp.

**END_KARMA_A** (6s) — Cận ngón tay Ava ký tên mình vào ô chứng kiến ở cuối tờ đơn ủy quyền bãi nhiệm.

**END_KARMA_B** (10s) — Richard đút chiếc USB bạc vào túi áo vest, lạnh lùng quay lưng lại với Ava. Ava đứng cứng đờ khi một nhân viên bảo vệ áo vest tối tháo thẻ nhân viên khỏi cạp váy cô.

**RICHARD:** "Khi Owen bị đình chỉ, hội đồng bầu tôi làm Quyền CEO. Bảo vệ sẽ tiễn cô ra cửa, Ava. Cô bị sa thải."

**END_KARMA_C** (12s) — Owen bị hai nhân viên bảo vệ dẫn dọc hành lang kính; anh nhìn Ava một giây rồi bước tiếp, cô đứng một mình ngoài vách kính. Ava khép môi, đứng một mình ngoài vách kính phòng họp, tay cầm bản sao tờ đơn bãi nhiệm.

**AVA (VO):** "Tôi dâng cả công ty cho Richard mà không mở một tệp nào. Owen đi ngang qua tôi, không nói gì. Lẽ ra tôi phải đọc chiếc USB."

*Sau kết cục: Quay lại mở chiếc USB ra kiểm tra → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

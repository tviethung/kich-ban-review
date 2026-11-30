# KỊCH BẢN PHÂN NHÁNH — DIVORCE IN A CAKE BOX: ĐƠN LY HÔN TRONG HỘP BÁNH KỶ NIỆM

> Bản kịch bản game `GM20` (`kich-ban-game/20_divorce_in_a_cake_box`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *DIVORCE IN A CAKE BOX*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Phản bội kỷ niệm cưới, ly hôn, lật thế cờ cổ đông · Mỹ · Dallas · Kỷ niệm cưới và cuộc đảo chính cổ đông

**Cơ chế:** kịch bản game GM20 · 13 cảnh, 4 kết cục, 13 lựa chọn · 2 cờ: `share_ledger_read`, `cayman_wires_found` · 1 lượt chơi 171–490s (trung vị 311s)

**Cấu trúc:** Ký tờ từ bỏ để rút lui êm đẹp, hay mở hộp bánh và lật cả phòng họp cổ đông?

> Kỷ niệm bảy năm ngày cưới tại Dallas, chồng Ingrid Whitman dẫn người tình tới bàn tiệc. Cô đẩy sang hộp bánh kem có tờ đơn ly hôn đã ký, rồi lật ra mình nắm 52% cổ phần biểu quyết, trong khi Declan và Tamsin chuyển lậu 1,8 triệu đô ra đảo Cayman.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `share_ledger_read` | Cần kiểm tra sổ cổ đông gốc trước |
| `cayman_wires_found` | Cần mở bìa hồ sơ đỏ của Tamsin trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Món tráng miệng kỷ niệm bảy năm"]
    S01 --> C1{"LỰA CHỌN 1: Món tráng miệng kỷ niệm bảy năm"}
    C1 -->|"1A · Mở cuốn sổ cổ đông trong túi (đặt cờ SHARE_LEDGER_READ)"| S01_INSPECT
    C1 -->|"1B · Đẩy tờ từ bỏ sang trước mặt Tamsin"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Năm mươi hai phần trăm"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Năm mươi hai phần trăm"}
    C2 -->|"2A · Dùng quyền cổ đông đòi xem bìa hồ sơ đỏ của Tamsin (đặt cờ CAYMAN_WIRES_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Cầm sổ cổ đông thẳng tới phòng họp sáng mai"| S03
    S01_TAUNT["S01_TAUNT · Chiếc thẻ từ phòng góc"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Chiếc thẻ từ phòng góc"}
    C3 -->|"3A · Lấy sổ cổ đông trong túi ra đối chiếu (đặt cờ SHARE_LEDGER_READ)"| S01_INSPECT
    C3 -->|"3B · Đón mẹ chồng Lorraine vừa bước vào phòng ăn"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Sáu lệnh chuyển tiền Cayman"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Sáu lệnh chuyển tiền Cayman"}
    C4 -->|"4A · Mang hộp bánh và hồ sơ vào phòng họp, đề nghị bãi nhiệm (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| S02_BRINK
    C4 -->|"4B · Vào phòng họp trước, xem Declan ra tay thế nào"| S03
    S03["S03 · Chiếc ghế gấp ở cuối bàn"]
    S03 --> C5{"LỰA CHỌN 5: Chiếc ghế gấp ở cuối bàn"}
    C5 -->|"5A · Nghe điều kiện Declan đưa ra trước hội đồng"| S03_TERMS
    C5 -->|"5B · Mở túi, lấy cuốn sổ cổ đông chưa từng đọc (đặt cờ SHARE_LEDGER_READ · khi CHƯA có cờ SHARE_LEDGER_READ (1A / 3A / 5B / 6B))"| S03_BAG
    C5 -->|"5C · Đặt cuốn sổ cổ đông lên bàn họp ngay (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| S02_BRINK
    S01_PRESSURE["S01_PRESSURE · Cây bút của bà Lorraine"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Cây bút của bà Lorraine"}
    C6 -->|"6A · Xách hộp bánh tới phòng họp sáng mai"| S03
    C6 -->|"6B · Mở sổ cổ đông ra kiểm tra ngay tại bàn (đặt cờ SHARE_LEDGER_READ)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Quyền cổ đông kiểm soát"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Quyền cổ đông kiểm soát"}
    C7 -->|"7A · Nghe bà Lorraine quyết định bỏ phiếu cho ai (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| S02
    C7 -->|"7B · Mở hộp bánh, bày sáu lệnh Cayman ra bàn (cần cờ CAYMAN_WIRES_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Nhận chín triệu đô, giao sổ cổ đông cho bà Lorraine rồi rời đi"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Chữ ký trên nắp hộp bánh"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Chữ ký trên nắp hộp bánh"}
    C8 -->|"8A · Ký tờ từ bỏ cho xong rồi rời phòng (khi CHƯA có cờ SHARE_LEDGER_READ (1A / 3A / 5B / 6B))"| END_KARMA
    C8 -->|"8B · Đặt cuốn sổ cổ đông lên bàn họp (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| S02_BRINK
    C8 -->|"8C · Nhận chín triệu đô của bà Lorraine rồi ra đi"| END_BITTERSWEET
    S03_BAG["S03_BAG · Cuốn sổ dưới mép bàn"]
    S03_BAG --> C9{"LỰA CHỌN 9: Cuốn sổ dưới mép bàn"}
    C9 -->|"9A · Đặt cuốn sổ lên bàn họp (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| S02_BRINK
    C9 -->|"9B · Để Declan nói hết điều kiện trước"| S03_TERMS
    S02["S02 · Lá phiếu của người mẹ chồng"]
    S02 --> C10{"LỰA CHỌN 10: Lá phiếu của người mẹ chồng"}
    C10 -->|"10A · Cho Declan một cơ hội nhận lỗi trước chín giờ"| S02_VOTE
    C10 -->|"10B · Nhận chín triệu đô, giao sổ cổ đông cho bà Lorraine rồi rời đi"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Món bánh có hóa đơn bên dưới"]
    S04_BROADCAST --> C11{"LỰA CHỌN 11: Món bánh có hóa đơn bên dưới"}
    C11 -->|"11A · Đưa nghị quyết bãi nhiệm Declan ngay"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Ép Declan nhận lỗi và ký hoàn trả ngay tại bàn (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| END_REDEEM
    S02_VOTE["S02_VOTE · Hai phút trước chín giờ"]
    S02_VOTE --> C12{"LỰA CHỌN 12: Hai phút trước chín giờ"}
    C12 -->|"12A · Đẩy bản cam kết hoàn trả cho Declan, ép anh ta ký (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| END_REDEEM
    C12 -->|"12B · Mở hộp bánh, bày sáu lệnh Cayman ra bàn để chứng minh (cần cờ CAYMAN_WIRES_FOUND: đi 2A)"| S04_BROADCAST
    C12 -->|"12C · Nhận chín triệu đô, giao sổ cổ đông cho bà Lorraine rồi rời đi (khi CHƯA có cờ CAYMAN_WIRES_FOUND (2A))"| END_BITTERSWEET
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Chiếc ghim cổ áo"]
    S06_BOSS_SHOWDOWN --> C13{"LỰA CHỌN 13: Chiếc ghim cổ áo"}
    C13 -->|"13A · Thả nhẫn cưới vào hộp bánh, trao hộp lại cho Declan"| END_TRUE_SUPREME
    C13 -->|"13B · Buộc Declan ký hoàn trả ngay trên nắp hộp bánh (cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)"| END_REDEEM
    END_BITTERSWEET(["BITTERSWEET ENDING · Chín triệu đô và sự yên ổn"])
    END_KARMA(["BAD ENDING (KARMA) · Ký trước khi mở sổ"])
    END_REDEEM(["REDEMPTION ENDING · Chữ ký trên nắp hộp"])
    END_TRUE_SUPREME(["TRUE ENDING · Hộp bánh trao lại"])
```

### Tuyến nhân vật
* **Ingrid:** Đồng sáng lập chuỗi cà phê Whitman Roasters / Nữ chính
* **Declan:** Người chồng bội bạc giữ ghế Tổng giám đốc
* **Tamsin:** Người tình của Declan kiêm giám đốc thu mua
* **Lorraine:** Mẹ chồng nghiêm khắc, chủ tịch hội đồng và cổ đông sáng lập nhà Whitman

**Chủ đề:** Kẻ không bao giờ đọc kỹ giấy tờ sẽ thua người chịu ngồi đọc

---

### S01 · Món tráng miệng kỷ niệm bảy năm · 34s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Kỷ niệm bảy năm ngày cưới, Declan dẫn người tình Tamsin tới bàn ăn. Ingrid đẩy sang hộp bánh: bên trong có ngọn nến đang cháy và tờ đơn ly hôn đã ký. Declan bật cười rồi bảo cô tự ăn món tráng miệng của mình, sau đó đặt lên bàn tờ từ bỏ quyền biểu quyết: ký đi thì anh ta tiếp tục biểu quyết thay cổ phần của cô suốt mười năm.

**S01_A** (7s) — Declan lật nắp hộp bánh bằng một tay, ngọn nến nghiêng theo gió nắp; góc tờ đơn đã ký lộ cạnh chiếc bánh, nụ cười tự mãn còn nguyên. Ingrid nhìn thẳng Declan qua ngọn nến, môi khép chặt, một bên mắt sáng lên vì ánh lửa.

**DECLAN:** "Em nướng cho anh một tờ ly hôn à?"

**S01_B** (6s) — Declan đứng hình, nụ cười tự mãn tắt giữa chừng; Tamsin khựng ly rượu trước môi. Cận tờ đơn ly hôn đã ký cạnh chân chiếc bánh hai tầng, chiếc nơ satin kem buông ở mép hộp; một bàn tay móng đỏ khựng lại trên chân ly rượu ở mép khung hình. Cận bàn tay móng đỏ của Tamsin ấn lên bìa hồ sơ đỏ đóng kín, chiếc token đồng nằm cạnh ly rượu.

**INGRID (VO):** "Anh ta dẫn nhân tình tới bữa tối kỷ niệm. Tôi mang món tráng miệng."

**S01_C** (5s) — Declan nhếch mép, búng ngón tay lên nắp hộp rồi ngả người ra ghế; Tamsin che miệng cười khẩy.

**DECLAN:** "Dễ thương đấy. Tự ăn món tráng miệng của em đi, Ingrid."

**S01_D** (6s) — Ingrid nhìn thẳng Declan qua ánh nến, giọng đều; nhẫn cưới vàng trên tay trái đặt trên khăn bàn; gáy cuốn sổ cổ đông lộ trong túi da bên cạnh.

**INGRID:** "Món của tôi còn có nơ. Món của anh thì kèm theo một cô nhân tình."

**S01_E** (10s) — Declan rút tờ từ bỏ từ trong áo vest, đặt phẳng lên khăn trải bàn cạnh cây bút bạc. Cận tờ từ bỏ: con dấu viền đỏ, điều khoản bốn gạch chân đỏ, ô ký bỏ trống và cây bút bạc gác ngang.

**DECLAN:** "Một cây bút và tờ từ bỏ quyền biểu quyết này. Ký tối nay, anh tiếp tục biểu quyết thay cổ phần của em suốt mười năm."

**[LỰA CHỌN 1]**
* **1A (Mở cuốn sổ cổ đông trong túi)** → `S01_INSPECT` *(đặt cờ SHARE_LEDGER_READ)*
* **1B (Đẩy tờ từ bỏ sang trước mặt Tamsin)** → `S01_TAUNT`

### S01_INSPECT · Năm mươi hai phần trăm · 38s

*Mở sổ cổ đông: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Ingrid mở cuốn sổ cổ đông gốc: xưởng rang của bố cô góp vốn vòng đầu nên 52% cổ phần biểu quyết đứng tên riêng cô. Tamsin vội kéo bìa hồ sơ đỏ giấu dưới ví. Declan nhắc rằng cô chưa từng biểu quyết lần nào và sáng mai hội đồng của mẹ anh ta sẽ lấy ghế của cô.

**S01_INSPECT_A** (8s) — Máy lướt dọc mép bàn tới tay Ingrid đang rút cuốn sổ cổ đông bọc da từ túi xách đặt lên khăn trải bàn.

**S01_INSPECT_B** (10s) — Tamsin xoay ly rượu, tay kia lén kéo bìa hồ sơ đỏ vào dưới chiếc ví cầm tay khi mắt Ingrid lướt qua. Ingrid đặt hai ngón tay lên cuốn sổ, ánh mắt dõi theo bìa hồ sơ đỏ vừa biến mất.

**TAMSIN:** "Mang sổ cũ tới bữa tối làm gì, Ingrid? Declan là tổng giám đốc. Nhận khoản trợ cấp rồi đi đi."

**S01_INSPECT_C** (9s) — Cận dòng ghi 52% cổ phần của Ingrid trong sổ cổ đông. Ingrid ngước mắt khỏi trang sổ nhìn thẳng vào Declan.

**INGRID (VO):** "Xưởng rang của bố tôi góp vốn vòng đầu cho Whitman. Năm mươi hai phần trăm biểu quyết đứng tên riêng tôi."

**S01_INSPECT_D** (11s) — Declan chạm vào ghim cổ áo bạc, giọng cứng lại khi nhìn cuốn sổ. Ingrid kéo cuốn sổ cổ đông về phía mình, hàm siết chặt.

**DECLAN:** "Em chưa từng dùng số cổ phần đó bỏ phiếu, Ingrid. Giờ bắt đầu để làm gì? Chín giờ sáng mai, hội đồng của mẹ anh sẽ lấy ghế của em."

**[LỰA CHỌN 2]**
* **2A (Dùng quyền cổ đông đòi xem bìa hồ sơ đỏ của Tamsin)** → `S01_CLUE_HUB` *(đặt cờ CAYMAN_WIRES_FOUND)*
* **2B (Cầm sổ cổ đông thẳng tới phòng họp sáng mai)** → `S03`

### S01_TAUNT · Chiếc thẻ từ phòng góc · 37s

*Đẩy tờ từ bỏ sang Tamsin: Từ `S01`*

> Ingrid đẩy tờ từ bỏ sang tận đĩa của Tamsin và bảo cô ta đọc điều khoản. Tamsin búng thẻ từ phòng làm việc góc của Ingrid lướt qua khăn trải bàn, nói Declan đã giao phòng đó cho mình. Ingrid không nhận chiếc thẻ, chỉ dùng một ngón tay đẩy nó trả lại.

**S01_TAUNT_A** (8s) — Ingrid đẩy tờ từ bỏ trượt qua khăn trải bàn bằng hai ngón tay, tới sát đĩa phía bên kia. Cận tờ từ bỏ dừng sát mép đĩa sứ trắng cạnh chiếc nĩa.

**S01_TAUNT_B** (10s) — Ingrid đứng dậy, hai lòng bàn tay chống lên khăn trải bàn, nhìn thẳng Tamsin. Tamsin liếc xuống tờ giấy, nụ cười chùng đi nửa nhịp.

**INGRID:** "Đọc to điều khoản bốn đi, Tamsin. Người đàn ông cần chữ ký của một người vợ thì rồi cũng sẽ cần chữ ký của cô."

**S01_TAUNT_C** (11s) — Tamsin búng chiếc thẻ từ trắng lướt qua khăn trải bàn tới sát ly rượu của Ingrid. Cận chiếc thẻ từ trắng dừng sát chân ly rượu vang.

**TAMSIN:** "Trưa nay Declan đã đưa tôi thẻ từ phòng làm việc góc của chị. Nên ký đi khi khoản trợ cấp còn hậu hĩnh."

**S01_TAUNT_D** (8s) — Ingrid dùng một đầu ngón tay đẩy chiếc thẻ từ trắng ngược lại phía Tamsin rồi nhìn sang Declan, nét mặt bình thản.

**INGRID (VO):** "Anh ta cần một màn ầm ĩ làm cớ đuổi tôi trước sáng mai. Tôi sẽ mang giấy tờ tới thay vì cãi vã."

**[LỰA CHỌN 3]**
* **3A (Lấy sổ cổ đông trong túi ra đối chiếu)** → `S01_INSPECT` *(đặt cờ SHARE_LEDGER_READ)*
* **3B (Đón mẹ chồng Lorraine vừa bước vào phòng ăn)** → `S01_PRESSURE`

### S01_CLUE_HUB · Sáu lệnh chuyển tiền Cayman · 37s

*Đòi xem hồ sơ thu mua: Từ `S01_INSPECT`*

> Ingrid viện quyền kiểm tra hồ sơ của cổ đông và giữ chặt bìa hồ sơ đỏ trong khi Tamsin giằng lại. Trong đó là sáu lệnh chuyển tổng cộng 1,8 triệu đô ra đảo Cayman, cùng một dòng thứ bảy màu xám ghi HẸN GIỜ 09:00; sáu lệnh đã đi bằng mã của chiếc thiết bị mã (token) bằng đồng, và ai cầm nó lúc chín giờ sáng mai thì lệnh thứ bảy đi. Tamsin nhận mình là trưởng thu mua và nói đó là tiền đặt cọc cho nông dân; Declan ngồi cứng đờ, không bênh cô ta.

**S01_CLUE_HUB_A** (9s) — Ingrid ấn bàn tay phẳng lên bìa hồ sơ đỏ; móng đỏ của Tamsin kéo mép bên kia. Cận hai bàn tay giằng góc bìa hồ sơ đỏ, chiếc token đồng trượt về mép bàn.

**INGRID:** "Mọi cổ đông đều có quyền kiểm tra hồ sơ công ty. Tôi nắm năm mươi hai phần trăm. Giờ mở ra, Tamsin."

**S01_CLUE_HUB_B** (8s) — Tamsin buông tay; Ingrid lật bìa hồ sơ đỏ, ngón tay chạy xuống một cột số. Cận trang chuyển tiền: sáu dòng đậm, tổng 1,8 triệu đô đóng dấu đảo Cayman và dòng thứ bảy màu xám ghi HẸN GIỜ 09:00, chữ đen trên thanh vàng nổi, ô số tiền để trống.

**S01_CLUE_HUB_C** (9s) — Tamsin chồm qua bàn định giật lại bìa hồ sơ đỏ, giọng rít lên. Declan ngồi cứng đờ, mắt dán vào bìa hồ sơ đỏ mà không bênh Tamsin.

**TAMSIN:** "Tôi là trưởng thu mua, đây là tiền đặt cọc cho nông dân! Declan, bảo vợ anh trả lại ngay!"

**S01_CLUE_HUB_D** (11s) — Qua vai Declan, Ingrid gõ ngón tay lên dòng thứ bảy màu xám, rồi cho chiếc token đồng vào bìa hồ sơ đỏ và cầm cả hai lên. Mặt Tamsin tái đi, các ngón tay bấu chặt mép bàn.

**INGRID:** "Nông dân đâu gửi tiền ở đảo Cayman. Sáu lệnh đã đi bằng mã của thiết bị mã ngân hàng này. Ai cầm nó lúc chín giờ thì tiền đi."

**[LỰA CHỌN 4]**
* **4A (Mang hộp bánh và hồ sơ vào phòng họp, đề nghị bãi nhiệm)** → `S02_BRINK` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước
* **4B (Vào phòng họp trước, xem Declan ra tay thế nào)** → `S03`

### S03 · Chiếc ghế gấp ở cuối bàn · 35s

*Tới phòng họp sáng hôm sau: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Sáng hôm sau, Ingrid bước vào phòng họp hội đồng với hộp bánh trên tay: ghế da của cô đã bị dời, thay bằng một chiếc ghế gấp ở cuối bàn, còn Tamsin ngồi vào ghế cũ của cô. Declan tuyên bố hôm nay Ingrid rút lui và Tamsin tiếp quản vận hành. Dưới bàn, tay Ingrid đặt trên khóa túi có cuốn sổ cổ đông.

**S03_A** (9s) — Toàn cảnh phòng họp gỗ hồng mộc: Ingrid ôm hộp bánh có ngọn nến đã cháy lụi bước vào, bốn thành viên hội đồng và bà Lorraine mặc tweed kem đã ngồi quanh bàn. Đầu bàn chỉ có một chiếc ghế gấp kim loại trơ trọi; đồng hồ tường đồng sau lưng chỉ vài phút trước chín giờ. Tamsin ngồi vào ghế da cũ của Ingrid, thẻ từ trắng treo ngực, một tay đặt cạnh tấm bảng tên đồng úp mặt xuống bàn.

**S03_B** (9s) — Cận hộp bánh mở nắp, ngọn nến đã cháy lụi, đặt trên mặt bàn gỗ hồng mộc cuối bàn, sát khung ghế gấp bằng kim loại. Ingrid bung chiếc ghế gấp ra, ngồi xuống, lưng thẳng, mắt nhìn về ghế chủ tọa.

**INGRID (VO):** "Declan lấy ghế của tôi trước khi đụng tới cổ phần. Mẹ anh ta, bà Lorraine, chỉ ngồi nhìn."

**S03_C** (10s) — Declan ngồi ở đầu bàn, hai tay đan vào nhau, nói với các thành viên hội đồng. Bốn thành viên hội đồng cúi xuống bút và giấy, không ai nhìn Ingrid.

**DECLAN:** "Trước khi bắt đầu kỳ họp quý, hôm nay Ingrid rút lui. Tamsin, trưởng bộ phận thu mua, tiếp quản toàn bộ vận hành."

**S03_D** (7s) — Tay Ingrid đặt trên khóa túi, sống cuốn sổ cổ đông lộ ra qua miệng túi. Cận gáy cuốn sổ cổ đông trong miệng túi, một tấm nhãn dập vàng ghi 52%.

**[LỰA CHỌN 5]**
* **5A (Nghe điều kiện Declan đưa ra trước hội đồng)** → `S03_TERMS`
* **5B (Mở túi, lấy cuốn sổ cổ đông chưa từng đọc)** → `S03_BAG` *(đặt cờ SHARE_LEDGER_READ · khi CHƯA có cờ SHARE_LEDGER_READ (1A / 3A / 5B / 6B))*
* **5C (Đặt cuốn sổ cổ đông lên bàn họp ngay)** → `S02_BRINK` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước

### S01_PRESSURE · Cây bút của bà Lorraine · 35s

*Bà Lorraine xuất hiện: Từ `S01_TAUNT`*

> Bà Lorraine, mẹ chồng của Ingrid, bước vào phòng ăn riêng vì Declan đã gọi bà tới. Bà cảnh cáo Ingrid không được làm bê bối trước giờ họp chín giờ sáng, rồi đặt cây bút máy vàng ngay giữa tờ từ bỏ và hộp bánh, nhìn Ingrid mà không nói bà đứng về phía ai.

**S01_PRESSURE_A** (7s) — Bà Lorraine đẩy cửa bước vào phòng ăn riêng, cả bàn im lặng.

**S01_PRESSURE_B** (10s) — Bà Lorraine cài lại cúc áo khoác tweed, mắt xám thép nhìn thẳng Ingrid. Ingrid không chớp mắt, vai thẳng, ánh nến run trên gương mặt.

**LORRAINE:** "Declan đã gọi cho tôi. Nó bảo cô sẽ làm ầm lên. Không phải ở bàn ăn của con trai tôi, Ingrid."

**S01_PRESSURE_C** (8s) — Ingrid đứng thẳng cạnh bàn ăn dưới ánh đèn vàng, mưa chảy dài sau lưng.

**INGRID (VO):** "Bảy năm tôi nuốt tự ái vì thanh danh nhà bà ấy. Tối nay bà vẫn muốn tôi im lặng."

**S01_PRESSURE_D** (10s) — Bà Lorraine đặt cây bút máy vàng đúng giữa tờ từ bỏ và hộp bánh, mắt vẫn nhìn Ingrid. Cận cây bút vàng nằm giữa tờ từ bỏ và ngọn nến đang cháy.

**LORRAINE:** "Thứ gì cô đang giữ, hãy mang tới phòng họp lúc chín giờ. Đừng mang ra nhà hàng, Ingrid."

**[LỰA CHỌN 6]**
* **6A (Xách hộp bánh tới phòng họp sáng mai)** → `S03`
* **6B (Mở sổ cổ đông ra kiểm tra ngay tại bàn)** → `S01_INSPECT` *(đặt cờ SHARE_LEDGER_READ)*

### S02_BRINK · Quyền cổ đông kiểm soát · 36s

*Đặt sổ cổ đông lên bàn họp: Từ `S01_CLUE_HUB`, `S03`, `S03_BAG`, `S03_TERMS`*

> Ingrid đi dọc bàn họp, qua chiếc ghế gấp để sẵn ở cuối bàn, lên đầu bàn, đặt cuốn sổ cổ đông gốc xuống giữa bàn và đá chiếc ghế gấp ra khỏi bàn và tuyên bố cô nắm 52% cổ phần biểu quyết, không nhường ghế mà đề nghị bãi nhiệm tổng giám đốc. Declan cười khẩy, nói muốn bãi nhiệm tổng giám đốc cần hai phần ba nên 52% chưa đủ, vì 20% của mẹ anh ta là của anh ta. Bà Lorraine trượt lệnh mua cổ phần chín triệu đô ra cạnh cây bút máy, bật nắp bút và đề nghị mua cổ phần của Ingrid, còn Declan nhếch môi chắc thắng.

**S02_BRINK_A** (7s) — Máy theo Ingrid cầm cuốn sổ cổ đông đi dọc bàn họp, qua chiếc ghế gấp kim loại để sẵn ở cuối bàn dành cho cô, lên đầu bàn; các thành viên hội đồng ngoái nhìn, bà Lorraine ngồi giữa bàn.

**S02_BRINK_B** (11s) — Ingrid đặt cuốn sổ cổ đông mở rộng ngay giữa bàn họp, lòng bàn tay áp lên trang giấy, một chân đá chiếc ghế gấp ra khỏi bàn. Bốn thành viên hội đồng nghiêng người về phía cuốn sổ mở giữa bàn.

**INGRID:** "Năm mươi hai phần trăm cổ phần biểu quyết, từ xưởng rang của bố tôi. Tôi giữ ghế, và tôi đề nghị bãi nhiệm tổng giám đốc."

**S02_BRINK_C** (10s) — Declan cười khẩy, quay sang bà Lorraine chờ bà lên tiếng bênh vực. Bà Lorraine ngồi bất động, mắt nhìn con trai không để lộ điều gì.

**DECLAN:** "Sổ bám bụi à? Bãi nhiệm tổng giám đốc cần hai phần ba. Năm mươi hai chưa đủ, mà hai mươi phần trăm của mẹ là của anh."

**S02_BRINK_D** (8s) — Bà Lorraine nói với Ingrid, một tay trượt tờ lệnh mua cổ phần màu kem tới cạnh cây bút vàng, ngón cái bật nắp bút. Declan nhếch môi rộng hơn, tin rằng mẹ anh ta sắp mua đứt cô.

**LORRAINE:** "Bán cổ phần cho tôi đi, Ingrid. Chín triệu đô, hoặc cô cứ ra giá."

**[LỰA CHỌN 7]**
* **7A (Nghe bà Lorraine quyết định bỏ phiếu cho ai)** → `S02` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước
* **7B (Mở hộp bánh, bày sáu lệnh Cayman ra bàn)** → `S04_BROADCAST` *(cần cờ CAYMAN_WIRES_FOUND: đi 2A)* · khi bị khóa: Cần mở bìa hồ sơ đỏ của Tamsin trước
* **7C (Nhận chín triệu đô, giao sổ cổ đông cho bà Lorraine rồi rời đi)** → `END_BITTERSWEET`

### S03_TERMS · Chữ ký trên nắp hộp bánh · 35s

*Declan ép ký tờ từ bỏ: Từ `S03`, `S03_BAG`*

> Declan đi xuống cuối bàn, đóng nắp hộp bánh lên mẩu nến đã tắt và đặt tờ từ bỏ lên đó để ép Ingrid ký ngay trên hộp. Điều khoản bốn trao cho anh ta quyền biểu quyết cổ phần của cô mười năm. Bà Lorraine đề nghị mua cổ phần của Ingrid với giá chín triệu đô, còn Declan mỉm cười vì tin mẹ đứng về phía mình.

**S03_TERMS_A** (11s) — Declan đứng cạnh ghế gấp của Ingrid, đóng nắp hộp bánh lên mẩu nến đã tắt rồi đặt tờ từ bỏ lên nắp. Cận tờ từ bỏ nằm trên nắp hộp bánh đóng kín, sợi nơ kem buông bên cạnh.

**DECLAN:** "Em bắt đầu chuyện này trong một hộp bánh. Chúng ta kết thúc nó trên chính hộp bánh đó. Ký tờ từ bỏ lên nắp hộp đi, Ingrid."

**S03_TERMS_B** (8s) — Ingrid nhìn xuống tờ từ bỏ đặt trên nắp hộp, mạch đập rõ ở cổ.

**INGRID (VO):** "Điều khoản bốn cho anh ta quyền biểu quyết của tôi mười năm. Chỉ thiếu chữ ký."

**S03_TERMS_C** (10s) — Bà Lorraine ngồi giữa bàn, nhìn riêng Ingrid, giọng đều như đọc số liệu; tờ lệnh mua cổ phần màu kem nằm cạnh cây bút vàng. Declan mỉm cười mãn nguyện nhìn mẹ, tin bà đứng về phía mình.

**LORRAINE:** "Hoặc nhận đề nghị của tôi: chín triệu đô mua cổ phần của cô, chuyển khoản ngay hôm nay. Declan ở lại. Cô ra đi giàu có."

**S03_TERMS_D** (6s) — Tay Ingrid dừng trên cây bút bạc đặt cạnh tờ từ bỏ, Declan đứng chắn phía sau.

**[LỰA CHỌN 8]**
* **8A (Ký tờ từ bỏ cho xong rồi rời phòng)** → `END_KARMA` *(khi CHƯA có cờ SHARE_LEDGER_READ (1A / 3A / 5B / 6B))*
* **8B (Đặt cuốn sổ cổ đông lên bàn họp)** → `S02_BRINK` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước
* **8C (Nhận chín triệu đô của bà Lorraine rồi ra đi)** → `END_BITTERSWEET`

### S03_BAG · Cuốn sổ dưới mép bàn · 34s

*Mở túi dưới bàn họp: Từ `S03`*

> Dưới mép bàn họp, Ingrid lần đầu mở lại cuốn sổ cổ đông cô mang theo nhưng chưa từng đọc: tên cô đứng cạnh con số 52%, bên lề có dấu tích bút chì của bố. Bà Lorraine nhìn xuống đùi Ingrid và nhắc rằng thứ cô giữ không thể biểu quyết từ dưới bàn. Ingrid nâng cuốn sổ lên khỏi mép bàn.

**S03_BAG_A** (8s) — Dưới mép bàn gỗ hồng mộc, tay Ingrid mở khóa túi và nâng cuốn sổ cổ đông bọc da lên đầu gối. Cận trang sổ: tên Ingrid cạnh số 52%, bên lề có một dấu tích bút chì nét đàn ông.

**S03_BAG_B** (9s) — Ingrid đặt ngón cái lên dấu bút chì của bố, mắt ươn ướt nhưng không rơi nước mắt.

**INGRID (VO):** "Đêm qua tôi gói cuốn sổ của bố mà không dám mở. Dấu bút chì của bố vẫn còn bên cạnh tên tôi."

**S03_BAG_C** (10s) — Bà Lorraine hạ mắt xám thép xuống đùi Ingrid rồi nhìn lên, các đầu ngón tay chụm vào nhau. Declan và Tamsin liếc nhau, nụ cười tự mãn như chưa nghe ra ẩn ý của bà.

**LORRAINE:** "Thứ nằm trên đùi cô không biểu quyết được từ dưới bàn đâu."

**S03_BAG_D** (7s) — Hai tay Ingrid nâng cuốn sổ lên khỏi mép bàn, cằm ngẩng dần lên.

**[LỰA CHỌN 9]**
* **9A (Đặt cuốn sổ lên bàn họp)** → `S02_BRINK` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước
* **9B (Để Declan nói hết điều kiện trước)** → `S03_TERMS`

### S02 · Lá phiếu của người mẹ chồng · 35s

*Bà Lorraine bỏ phiếu: Từ `S02_BRINK`*

> Bà Lorraine đứng dậy, kéo chiếc ghế chủ tọa có Declan ngồi lùi ra khỏi bàn và nói bà đã đóng băng quyền biểu quyết của Declan từ tháng trước, ngày anh ta rút tiền công ty để trả cho căn hộ của Tamsin. Bà cộng 20% cổ phần của mình vào 52% của Ingrid thành 72%, đủ hai phần ba để bãi nhiệm, mời cô đưa kiến nghị, đồng thời nhắc rằng đề nghị mua cổ phần chín triệu đô của bà vẫn còn.

**S02_A** (11s) — Bà Lorraine đứng sau ghế chủ tọa, hai tay nắm lưng ghế và từ từ kéo lùi cả ghế lẫn Declan ra khỏi bàn. Ingrid chậm rãi quay sang bà Lorraine, mắt mở lớn hơn một chút.

**LORRAINE:** "Mẹ đã đóng băng quyền biểu quyết của con từ tháng trước, Declan. Đúng ngày con rút tiền công ty để trả cho căn hộ của Tamsin."

**S02_B** (6s) — Declan xoay người trên chiếc ghế bị kéo lùi, các khớp tay trắng bệch trên tay vịn.

**S02_C** (8s) — Ingrid nhìn lệnh mua cổ phần chín triệu vẫn nằm trước mặt bà Lorraine; bà nhìn lại, không gật đầu cũng không mỉm cười.

**INGRID (VO):** "Chín triệu của bà vẫn nằm trên bàn. Bà Lorraine muốn cổ phần của tôi, hay câu trả lời của tôi?"

**S02_D** (10s) — Bà Lorraine giơ tay về khoảng trống ở đầu bàn, nơi ghế của Declan vừa bị kéo đi. Ingrid nhìn khoảng trống ở đầu bàn rồi chậm rãi ngẩng cằm.

**LORRAINE:** "Cộng hai mươi của tôi là bảy mươi hai phần trăm. Ingrid, đưa kiến nghị đi. Cô muốn đi thì chín triệu của tôi vẫn còn."

**[LỰA CHỌN 10]**
* **10A (Cho Declan một cơ hội nhận lỗi trước chín giờ)** → `S02_VOTE`
* **10B (Nhận chín triệu đô, giao sổ cổ đông cho bà Lorraine rồi rời đi)** → `END_BITTERSWEET`

### S04_BROADCAST · Món bánh có hóa đơn bên dưới · 50s

*Mở hộp bánh, dọn hồ sơ Cayman: Từ `S02_BRINK`, `S02_VOTE`*

> Ingrid mở nắp hộp bánh hai tầng và đẩy từng đĩa bánh dọc bàn họp tới các thành viên hội đồng; dưới mỗi đĩa là một trang lệnh chuyển tiền đóng dấu đỏ ra đảo Cayman. Cô nhắc Declan rằng anh ta đã bảo cô tự ăn món tráng miệng của mình, bảo anh ta nhấc đĩa lên, và báo lệnh thứ bảy sẽ đi lúc chín giờ. Declan nói anh ta chưa từng đụng tới lệnh chuyển nào; Ingrid lật chiếc thiết bị mã bằng đồng (token) ra, mặt sau dán nhãn giấy in tên anh ta. Tamsin bật dậy, giật thẻ từ khỏi dây đeo cổ ném xuống bàn và hét rằng chính anh ta đã đưa nó cho cô ta; bà Lorraine lẳng lặng đậy nắp bút vàng.

**S04_BROADCAST_A** (12s) — Ingrid đứng cuối bàn đẩy một đĩa bánh trắng dọc mặt bàn tới các thành viên hội đồng, góc trang lệnh đỏ lộ dưới đĩa; các đĩa còn lại đã bày sẵn dọc bàn. Cận bàn tay một thành viên nhấc đĩa bánh lên, dưới đĩa là trang lệnh chuyển tiền đóng dấu đỏ. Bốn thành viên hội đồng mỗi người cầm một trang giấy, cùng ngẩng lên nhìn về đầu bàn.

**S04_BROADCAST_B** (11s) — Ingrid đứng cuối bàn, cầm cái xẻng bánh bạc chỉ xuống chiếc đĩa đặt trước mặt Declan ở đầu bàn. Declan nhìn xuống đĩa bánh trước mặt, mép trang giấy đóng dấu đỏ lộ ra dưới đĩa, cây nĩa còn nguyên.

**INGRID:** "Anh bảo tôi tự ăn món tráng miệng của mình, Declan. Giờ nhấc đĩa của anh lên. Sáu lệnh chuyển. Lệnh thứ bảy sẽ đi lúc chín giờ."

**S04_BROADCAST_C** (8s) — Declan đứng dậy, cài lại cúc áo vest, giọng trơn tru như đã tập sẵn. Tamsin nhìn Declan lạnh băng, các ngón tay siết lấy quai ví.

**DECLAN:** "Thu mua là bộ phận của Tamsin. Tôi chưa từng đụng tới lệnh nào."

**S04_BROADCAST_D** (11s) — Ingrid rút chiếc token đồng ra khỏi bìa hồ sơ đỏ, lật rồi giơ sát mặt: mặt sau dán nhãn giấy in D. WHITMAN. Nụ cười của Declan đông cứng, mắt dán vào chiếc token.

**INGRID:** "Thiết bị mã này duyệt cả sáu lệnh, tiền công ty, một triệu tám trăm nghìn đô. Vậy sao mặt sau lại khắc tên anh?"

**S04_BROADCAST_E** (8s) — Tamsin đẩy ghế bật dậy, giật chiếc thẻ từ trắng khỏi dây đeo cổ ném xuống bàn trước mặt Declan rồi chỉ thẳng vào anh ta. Bà Lorraine lẳng lặng đậy nắp cây bút máy vàng, báo hiệu bà đã chọn phe.

**TAMSIN:** "Vì chính anh đưa nó cho em! Anh bảo đó là quỹ riêng của hai đứa mình!"

**[LỰA CHỌN 11]**
* **11A (Đưa nghị quyết bãi nhiệm Declan ngay)** → `S06_BOSS_SHOWDOWN`
* **11B (Ép Declan nhận lỗi và ký hoàn trả ngay tại bàn)** → `END_REDEEM` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước

### S02_VOTE · Hai phút trước chín giờ · 28s

*Cho Declan một cơ hội nhận lỗi: Từ `S02`*

> Đồng hồ tường chỉ tám giờ năm mươi tám. Ingrid chưa đưa kiến nghị; cô cho Declan một cơ hội: nhận số tiền đã lấy của công ty và hoàn trả, nếu không kiến nghị bãi nhiệm sẽ được đưa ra trước chín giờ. Bốn thành viên hội đồng cầm bút lơ lửng. Declan thách cô chứng minh và hỏi mẹ có bênh người ngoài hơn con ruột không; bà Lorraine đập tờ lệnh mua cổ phần chín triệu xuống bàn ngay trước mặt anh ta, cây bút vàng mở nắp bên cạnh: bà nắm cả hai cửa; Declan cụp mắt.

**S02_VOTE_A** (11s) — Ingrid đứng ở đầu bàn, một tay cầm tờ kiến nghị gấp đôi, mắt không rời Declan. Declan nghiến hàm, liếc cây bút vàng mở nắp của mẹ rồi liếc đồng hồ tường.

**INGRID:** "Nhận số tiền anh đã lấy và hoàn trả đi, Declan. Nếu không, tôi đưa kiến nghị bãi nhiệm trước khi đồng hồ điểm chín giờ."

**S02_VOTE_B** (7s) — Toàn cảnh bàn họp: bốn thành viên hội đồng cầm bút lơ lửng trên giấy, đồng hồ tường đồng phía sau chỉ tám giờ năm mươi tám.

**S02_VOTE_C** (10s) — Declan đứng bật dậy, hai bàn tay ấn xuống mặt bàn, quay sang nhìn mẹ. Bà Lorraine ở trái khung đập tờ lệnh mua cổ phần chín triệu xuống mặt bàn trước mặt Declan, cây bút vàng mở nắp bên cạnh; Declan ở phải khung mất nụ cười, cụp mắt.

**DECLAN:** "Chứng minh đi. Tôi chưa lấy một xu nào. Mẹ, mẹ bênh cô ta hơn con ruột sao?"

**[LỰA CHỌN 12]**
* **12A (Đẩy bản cam kết hoàn trả cho Declan, ép anh ta ký)** → `END_REDEEM` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước
* **12B (Mở hộp bánh, bày sáu lệnh Cayman ra bàn để chứng minh)** → `S04_BROADCAST` *(cần cờ CAYMAN_WIRES_FOUND: đi 2A)* · khi bị khóa: Cần mở bìa hồ sơ đỏ của Tamsin trước
* **12C (Nhận chín triệu đô, giao sổ cổ đông cho bà Lorraine rồi rời đi)** → `END_BITTERSWEET` *(khi CHƯA có cờ CAYMAN_WIRES_FOUND (2A))*

### S06_BOSS_SHOWDOWN · Chiếc ghim cổ áo · 48s

*Biểu quyết bãi nhiệm Declan: Từ `S04_BROADCAST`*

> Declan dọa rằng bãi nhiệm anh ta thì mọi hợp đồng nông trại sẽ chết, vì chỉ có chữ ký anh ta. Ingrid và Declan cùng nắm lưng ghế chủ tọa; Ingrid nói hợp đồng nào cũng ghi nhân danh công ty. Bà Lorraine tháo chiếc ghim bạc khỏi cổ áo Declan và thả vào hộp bánh, nói hai mươi phần trăm của bà đồng ý, đủ hai phần ba để bãi nhiệm. Các thành viên hội đồng lần lượt giơ tay chuẩn y kết quả bỏ phiếu của cổ đông lúc đồng hồ chỉ đúng chín giờ. Ingrid giơ chiếc token đồng: ô hiển thị bật sáng 9:00:00, ai cầm nó lúc này thì lệnh thứ bảy đi, và cô buông nó xuống lớp kem trong hộp bánh để không ai gửi được lệnh thứ bảy.

**S06_BOSS_SHOWDOWN_A** (11s) — Declan đứng ở đầu bàn, một tay nắm lưng ghế da, tay kia đưa lên ghim cổ áo bạc. Các thành viên hội đồng nhìn nhau, vài người lưỡng lự đặt bút xuống.

**DECLAN:** "Bãi nhiệm tôi đi, thứ Hai là mọi hợp đồng với nông trại cà phê chết hết. Họ chỉ nghe chữ ký của tôi."

**S06_BOSS_SHOWDOWN_B** (9s) — Declan bên trái và Ingrid bên phải cùng nắm lưng ghế chủ tọa, đứng đối mặt nhau qua chiếc ghế. Bàn tay Declan tuột dần khỏi lưng ghế.

**INGRID:** "Hợp đồng nào cũng ghi: nhân danh Whitman Roasters. Anh ký hết mà chưa đọc cái nào, Declan."

**S06_BOSS_SHOWDOWN_C** (11s) — Bà Lorraine đưa tay tháo chiếc ghim bạc khỏi cổ áo Declan, anh ta đứng chết lặng. Cận bàn tay bà Lorraine thả chiếc ghim bạc rơi xuống tờ đơn ly hôn trong hộp bánh.

**LORRAINE:** "Bố con đeo ghim này từ hồi nhà mình chỉ có hai lò rang. Con lại đeo nó lúc ăn cắp của nhà. Hai mươi phần trăm của mẹ nói: đồng ý."

**S06_BOSS_SHOWDOWN_D** (8s) — Toàn cảnh bàn họp: các thành viên lần lượt giơ tay phải, đồng hồ tường phía sau chỉ đúng chín giờ. Cận cổ áo trắng trơ trọi của Declan, tay anh ta đưa lên chạm vào chỗ ghim vừa mất.

**S06_BOSS_SHOWDOWN_E** (9s) — Ingrid giữ chiếc token đồng phẳng trong lòng bàn tay; ô hiển thị nhỏ bật sáng đỏ hiện 9:00:00 khi đồng hồ tường điểm chín giờ. Cận bàn tay Ingrid buông chiếc token úp xuống lớp kem trong hộp bánh, ô hiển thị tối ngay.

**INGRID:** "Ai cầm nó lúc chín giờ thì tiền đi. Tôi sẽ cầm cái bánh."

**[LỰA CHỌN 13]**
* **13A (Thả nhẫn cưới vào hộp bánh, trao hộp lại cho Declan)** → `END_TRUE_SUPREME`
* **13B (Buộc Declan ký hoàn trả ngay trên nắp hộp bánh)** → `END_REDEEM` *(cần cờ SHARE_LEDGER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B)* · khi bị khóa: Cần kiểm tra sổ cổ đông gốc trước

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Chín triệu đô và sự yên ổn *(Bittersweet)*

Bà Lorraine ký lệnh mua đứt cổ phần của Ingrid với giá chín triệu đô và đơn ly hôn được nộp. Ingrid đẩy cuốn sổ cổ đông của bố sang cho bà Lorraine để đổi lấy bản xác nhận chuyển khoản, rồi bước dọc hành lang kính ra khỏi công ty; qua vách kính, nhân viên dọn bê hộp bánh ra khỏi bàn họp.

**END_BITTERSWEET_A** (7s) — Bà Lorraine ký lệnh mua lại toàn bộ cổ phần của Ingrid bằng cây bút máy vàng.

**END_BITTERSWEET_B** (10s) — Bà Lorraine bên trái đặt tay lên cuốn sổ cổ đông Ingrid đẩy sang, rồi trao bản xác nhận chuyển khoản cho cô bên phải. Ingrid thở ra chậm, nhẹ nhõm xen tiếc nuối, không cười.

**LORRAINE:** "Tiền đã chuyển xong: chín triệu đô, và đơn ly hôn đã được nộp. Cuốn sổ ở lại. Cô đi lặng lẽ thôi, Ingrid."

**END_BITTERSWEET_C** (12s) — Ingrid bước dọc hành lang kính; sau vách kính, các thành viên hội đồng vẫn ngồi quanh bàn họp. Qua vách kính, một nhân viên dọn bê hộp bánh trắng ra khỏi bàn họp, mẩu nến cháy lụi vẫn cắm trong bánh.

**INGRID (VO):** "Tôi mang theo tiền và sự yên ổn. Cuốn sổ và công ty bố tôi đã rót vốn ở lại sau tấm kính kia."

*Sau kết cục: Quay lại: bày sáu lệnh Cayman ra bàn → `S04_BROADCAST` · [⏪ Tìm lại bằng chứng] Về bìa hồ sơ đỏ của Tamsin → `S01_CLUE_HUB` · Quay lại đọc cuốn sổ cổ đông gốc → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Ký trước khi mở sổ *(Karma)*

Ingrid ký tờ từ bỏ ngay trên nắp hộp bánh. Declan nhét tờ giấy vào áo vest, kéo hộp bánh về phía mình và cảm ơn món bánh; Tamsin rút mẩu nến cháy dở khỏi chiếc bánh. Ingrid chỉ còn lại sợi nơ và vệt kem trên bàn, rồi nhận ra cuốn sổ giữ 52% cổ phần, thứ duy nhất cản được anh ta, vẫn nằm trong chiếc túi trên đùi cô.

**END_KARMA_A** (6s) — Cận ngòi bút ký tên lên tờ từ bỏ đặt trên nắp hộp bánh.

**END_KARMA_B** (10s) — Declan nhét tờ từ bỏ đã ký vào áo vest, bật nắp hộp bánh kéo về phía mình; Tamsin rút mẩu nến cháy dở khỏi bánh. Ingrid mỉm cười mong manh, hàm siết chặt khi bản thỏa thuận đã ký biến mất vào áo vest.

**DECLAN:** "Gọn gàng, đơn giản. Bảo vệ sẽ gửi đồ cá nhân cho em, Ingrid. Và cảm ơn món bánh nhé."

**END_KARMA_C** (12s) — Ingrid ngồi một mình ở cuối bàn họp đã vắng, trên mặt bàn chỉ còn sợi nơ, vệt kem và mẩu nến cháy dở. Cận bàn tay Ingrid khép khóa túi, sống cuốn sổ cổ đông vẫn nằm nguyên bên trong.

**INGRID (VO):** "Bảy năm trời, và tôi ký trước khi kịp mở cuốn sổ duy nhất cản được anh ta. Năm mươi hai phần trăm nằm ngay trong túi trên đùi tôi."

*Sau kết cục: Quay lại kiểm tra sổ cổ đông gốc → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Chữ ký trên nắp hộp *(Redemption)*

Declan ký bản cam kết hoàn trả trên chính nắp hộp bánh và nhận mình đã lấy tiền công ty; bà Lorraine nói anh ta hoàn trả rồi rời đi lặng lẽ. Bà Lorraine kéo ghế chủ tọa mời Ingrid ngồi; Declan hạ mình xuống chiếc ghế gấp cuối bàn cạnh hộp bánh. Anh ta khỏi phải hầu tòa nhưng phải trả nợ bằng mười năm lương.

**END_REDEEM_A** (10s) — Declan đứng cúi mình ở cuối bàn, ký bản cam kết hoàn trả đặt trên nắp hộp bánh đóng kín. Ingrid khoanh tay nhìn Declan ký, vẻ mặt dè chừng chứ không đắc thắng.

**DECLAN:** "Tôi đã lấy tiền của công ty, Ingrid. Tôi sẽ hoàn trả từng đồng."

**END_REDEEM_B** (11s) — Bà Lorraine tự tay kéo chiếc ghế chủ tọa đầu bàn cho Ingrid. Declan hạ mình xuống chiếc ghế gấp ở cuối bàn cạnh hộp bánh, vai chùng xuống, mắt nhìn sàn.

**LORRAINE:** "Nó hoàn trả hết và rời đi lặng lẽ. Như vậy tên tuổi gia đình không phải ra trước tòa. Ngồi vào ghế chủ tọa đi, Ingrid."

**END_REDEEM_C** (12s) — Ingrid ngồi vào ghế chủ tọa và đặt cuốn sổ cổ đông ngay ngắn trước mặt. Toàn cảnh bàn họp: Ingrid ở ghế chủ tọa đầu xa, Declan nhỏ bé trên ghế gấp ở cuối bàn gần máy.

**INGRID (VO):** "Anh ta khỏi phải hầu tòa, nhưng không thoát khoản nợ. Lương mười năm của anh ta sẽ bồi hoàn cho công ty mà bố tôi đã rót vốn."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Hộp bánh trao lại *(True)*

Chiếc token chìm trong lớp kem nên lệnh thứ bảy không bao giờ nhận được mã: điện thoại của bà Lorraine báo WIRE 7 DECLINED, Declan chết lặng nhìn màn hình với cổ áo trơ trọi, Tamsin đổ gục xuống ghế. Ingrid tháo nhẫn cưới thả vào hộp bánh cạnh chiếc ghim bạc rồi trao cả hộp cho Declan. Anh ta xách hộp đi dọc hành lang kính trước mắt nhân viên. Ingrid ngồi vào ghế chủ tọa; một hộp bánh buộc nơ đen xuất hiện trước mặt cô, bà Lorraine quay đi và đậy nắp bút; tấm thẻ treo ở nút nơ in chữ vàng: YOUR TURN, INGRID.

**END_TRUE_SUPREME_A** (8s) — Cận chiếc điện thoại trong tay bà Lorraine: ứng dụng ngân hàng báo chữ đỏ WIRE 7 DECLINED, đồng hồ tường mờ phía sau vừa qua chín giờ. Declan nhìn chằm chằm màn hình, cổ áo trơ trọi không ghim; Tamsin đổ gục xuống ghế bên cạnh, cả hai chết lặng.

**END_TRUE_SUPREME_B** (11s) — Ingrid xoay nhẫn cưới khỏi ngón áp út rồi thả xuống tờ đơn ly hôn trong hộp bánh, cạnh chiếc ghim bạc. Ingrid bên trái đưa hộp bánh có đơn ly hôn, ghim và nhẫn cho Declan bên phải, anh ta đón lấy bằng hai tay, cổ áo trơ trọi.

**INGRID:** "Cầm lấy hộp bánh đi, Declan. Chiếc nhẫn nằm trong đó. Bảy năm, và đây là tất cả những gì tôi trả lại."

**END_TRUE_SUPREME_C** (10s) — Qua vách kính phòng họp: Declan xách hộp bánh đi một mình dọc hành lang kính, nhân viên đứng dậy nhìn theo. Ingrid ngồi vào ghế chủ tọa, cuốn sổ cổ đông khép lại trước mặt, bà Lorraine đứng sau vai cô.

**INGRID (VO):** "Anh ta tưởng tờ đơn ly hôn nghĩa là tôi phải ra đi. Nó chỉ có nghĩa là tôi thôi chia sẻ thứ mà bố tôi đã rót vốn."

**END_TRUE_SUPREME_D** (13s) — Một nhân viên chuyển phát áo xám đặt xuống bàn trước mặt Ingrid một hộp bánh trắng buộc nơ đen, tấm thẻ giấy treo ở nút thắt úp mặt viết xuống. Ingrid ngước khỏi chiếc hộp nơ đen, bà Lorraine quay mặt đi và đậy nắp bút. Cận tấm thẻ giấy ở nút nơ đen, nhãn in chữ vàng: YOUR TURN, INGRID.

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

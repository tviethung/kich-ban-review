# KỊCH BẢN PHÂN NHÁNH — THE BOY WHO KNOCKED ON THE BOARDROOM: CẬU BÉ GÕ CỬA PHÒNG HỌP TỔNG TÀI

> Bản kịch bản game `GM16` (`kich-ban-game/16_the_boy_who_knocked`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE BOY WHO KNOCKED ON THE BOARDROOM*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Em bé thiên tài, nhận cha, điều tra dữ liệu phòng họp · Mỹ · Seattle · Cậu bé năm tuổi gõ cửa phòng họp

**Cơ chế:** kịch bản game GM16 · 11 cảnh, 5 kết cục, 11 lựa chọn · 2 cờ: `barcode_mismatch_found`, `bribe_transfers_found` · 1 lượt chơi 144–443s (trung vị 286.5s)

**Cấu trúc:** Giao laptop của con trai cho Celeste để yên thân, hay nhấn Enter cho chiếc máy in đồ chơi của cậu bé phơi bày tờ ADN giả và mười bốn lệnh chuyển tiền?

> Hope Carter, nhân viên vệ sinh bị Celeste xô ngã và đuổi việc giữa sảnh công ty công nghệ Ashford Cloud ở Seattle, vẫn đeo sau thẻ lao công tấm thẻ kỹ sư dữ liệu cũ mà chưa ai thu hồi. Con trai năm tuổi Theo ôm laptop gõ ba tiếng lên cửa kính phòng họp, nói với CEO Adrian rằng cô trợ lý đang ăn cắp của anh, và chiếc máy in nhiệt hồng trong cặp cậu bé sắp in ra sự thật.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `barcode_mismatch_found` | Cần để Theo mở nhật ký xét nghiệm trên laptop trước |
| `bribe_transfers_found` | Cần lần ra dòng tiền mua chuộc phòng xét nghiệm của Celeste trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ba tiếng gõ cửa kính"]
    S01 --> C1{"LỰA CHỌN 1: Ba tiếng gõ cửa kính"}
    C1 -->|"1A · Để Theo mở nhật ký xét nghiệm trên laptop (đặt cờ BARCODE_MISMATCH_FOUND)"| S01_INSPECT
    C1 -->|"1B · Đối mặt Celeste: đòi cô ta xin lỗi vì đã xô và đuổi cô"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Mã mẫu 4409"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Mã mẫu 4409"}
    C2 -->|"2A · Lần theo tài khoản đã trả tiền cho vụ tráo mẫu (đặt cờ BRIBE_TRANSFERS_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Vào phòng họp ngay"| S03
    S01_TAUNT["S01_TAUNT · Cánh cửa đèn đỏ"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Cánh cửa đèn đỏ"}
    C3 -->|"3A · Để Theo mở nhật ký xét nghiệm trên laptop (đặt cờ BARCODE_MISMATCH_FOUND)"| S01_INSPECT
    C3 -->|"3B · Tiến về phía cửa kính phòng họp"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Mười bốn lệnh chuyển tiền"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Mười bốn lệnh chuyển tiền"}
    C4 -->|"4A · Bước thẳng lên bục, đặt dải nhật ký trước hội đồng (cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C4 -->|"4B · Bước vào, nghe Celeste nói trước"| S03
    S03["S03 · Cô lao công bên tường"]
    S03 --> C5{"LỰA CHỌN 5: Cô lao công bên tường"}
    C5 -->|"5A · Ngồi yên xem Celeste định bày trò gì"| S03_TERMS
    C5 -->|"5B · Đứng dậy ngay, đặt dải nhật ký trước hội đồng (cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C5 -->|"5C · Nắm tay Theo, để tập hồ sơ cho Adrian rồi rời phòng họp"| END_BITTERSWEET
    S01_PRESSURE["S01_PRESSURE · Mười phút trước biểu quyết"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Mười phút trước biểu quyết"}
    C6 -->|"6A · Vào phòng họp ngay trước giờ biểu quyết"| S03
    C6 -->|"6B · Để Theo mở nhật ký xét nghiệm trên laptop trước (đặt cờ BARCODE_MISMATCH_FOUND · khi CHƯA có cờ BARCODE_MISMATCH_FOUND (1A / 3A / 6B))"| S01_INSPECT
    S02_BRINK["S02_BRINK · Mã mẫu 4409 trước hội đồng"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Mã mẫu 4409 trước hội đồng"}
    C7 -->|"7A · Để Adrian nói về mẹ anh ấy (cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02
    C7 -->|"7B · Không chờ nữa: nhấn Enter, in mười bốn lệnh chuyển tiền (cần cờ BRIBE_TRANSFERS_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Để tập hồ sơ lại cho Adrian rồi đưa Theo về"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Chiếc túi bằng chứng"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Chiếc túi bằng chứng"}
    C8 -->|"8A · Đưa laptop cho Celeste để cảnh sát không nghe thấy tên Theo (khi CHƯA có cờ BARCODE_MISMATCH_FOUND (1A / 3A / 6B))"| END_KARMA
    C8 -->|"8B · Cầm dải nhật ký đứng dậy, bước lên bục (cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C8 -->|"8C · Từ chối, để tập hồ sơ cho Adrian rồi dắt Theo ra ngoài"| END_BITTERSWEET
    S02["S02 · Học phí âm thầm"]
    S02 --> C9{"LỰA CHỌN 9: Học phí âm thầm"}
    C9 -->|"9A · Nhấn Enter: in toàn bộ lệnh chuyển tiền cho hội đồng (cần cờ BRIBE_TRANSFERS_FOUND: đi 2A)"| S04_BROADCAST
    C9 -->|"9B · Cho Celeste một cơ hội tự thú trước hội đồng (cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C9 -->|"9C · Để tập hồ sơ lại cho Adrian rồi đưa Theo về"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Cuộn giấy dài mười bốn lệnh"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Cuộn giấy dài mười bốn lệnh"}
    C10 -->|"10A · Hỏi thẳng Adrian: anh có ký lệnh đuổi tôi không?"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Dừng ở đây: để tập hồ sơ lại bên cạnh cuộn giấy rồi đưa Theo về"| END_BITTERSWEET_TAPE
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Tấm thẻ còn hiệu lực"]
    S06_BOSS_SHOWDOWN --> C11{"LỰA CHỌN 11: Tấm thẻ còn hiệu lực"}
    C11 -->|"11A · Để Theo bóc tem niêm phong tập hồ sơ thật"| END_TRUE_SUPREME
    C11 -->|"11B · Cho Celeste một cơ hội tự thú trước toàn hội đồng (cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    END_BITTERSWEET(["BITTERSWEET ENDING · Tem niêm phong còn nguyên"])
    END_KARMA(["BAD ENDING (KARMA) · Ba tiếng gõ không ai mở"])
    END_REDEEM(["REDEMPTION ENDING · Tấm thẻ vàng trên bàn"])
    END_BITTERSWEET_TAPE(["BITTERSWEET ENDING · Cuộn giấy đã nói đủ"])
    END_TRUE_SUPREME(["TRUE ENDING · Chín mươi chín phẩy chín"])
```

### Tuyến nhân vật
* **Hope:** Cựu kỹ sư dữ liệu, nay là nhân viên vệ sinh, mẹ của Theo / Nữ chính
* **Adrian:** CEO Ashford Cloud tại Seattle, người cha chưa từng gặp của Theo
* **Celeste:** Trợ lý điều hành kiêm vị hôn thê của Adrian, kẻ làm giả phiếu ADN và rút ruột quỹ công ty
* **Theo:** Cậu bé năm tuổi thông minh, con trai của Hope và Adrian

**Chủ đề:** Sự thật không nằm ở tờ giấy đóng dấu sẵn mà ở dòng nhật ký không ai xóa nổi; và có những cánh cửa chỉ mở khi có người dám gõ

---

### S01 · Ba tiếng gõ cửa kính · 48s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Celeste quăng thẻ nhân viên vệ sinh của Hope trượt trên sàn đá, rồi ghim tờ phiếu ADN loại trừ xuống trước mặt cô. Theo, ba lô nhỏ trên vai, gõ ba tiếng lên cửa kính phòng họp rồi nói với Adrian rằng cô ta xô mẹ cậu và đã ăn cắp của anh mười bốn lần. Celeste bảo mọi người kệ thằng bé; Theo nhặt tờ phiếu giả nhét vào tay mẹ. Adrian bước ra cùng tập hồ sơ niêm phong mẹ anh để lại trước khi bay đi, kèm tờ ghi chú: mở cùng Hope Carter.

**S01_A** (5s) — Celeste nhếch mép lạnh lùng, quăng chiếc thẻ vệ sinh trong bao nhựa; thẻ trượt xoay trên sàn đá ướt và dừng sát chân cửa kính phòng họp. Theo đeo ba lô nhỏ, ôm chiếc laptop bạc đang gập, gõ ba tiếng bằng một đốt ngón tay lên cửa kính phòng họp rồi quay mặt nhìn thẳng vào ống kính; đèn đầu đọc thẻ cạnh cửa sáng đỏ.

**S01_B** (6s) — Theo đeo ba lô nhỏ, ôm chiếc laptop bạc đang gập, mím môi một nhịp rồi nói thẳng vào ống kính bằng giọng đều của trẻ con; đèn đầu đọc thẻ sau vai cậu vẫn đỏ.

**THEO:** "Chú ơi, cô ấy xô mẹ cháu. Và cô ấy đã ăn cắp của chú mười bốn lần."

**S01_C** (10s) — Celeste đứng trên người Hope, dùng đầu móng tay ghim tờ phiếu ADN xuống sàn đá ướt; chiếc nhẫn kim cương lóe sáng, thẻ vàng trên ngực; Hope quỳ một chân cạnh chiếc xô lau nhà đổ nghiêng. Hope khép môi, ngước mắt khỏi tờ phiếu nhìn thẳng vào Celeste, không né tránh.

**CELESTE:** "Kệ thằng bé. Đọc lại đi, Hope. Không phẩy không phần trăm. Thằng bé đó không phải con Adrian, và cô bị đuổi việc."

**S01_D** (11s) — Cận bàn tay nhỏ của Theo đặt chiếc thẻ vệ sinh vào lòng bàn tay Hope; sau thẻ vệ sinh lộ ra góc một tấm thẻ cũ màu kem. Hope khép môi choàng lại dây đeo thẻ lên cổ; Theo, vừa nhặt tờ phiếu giả từ sàn đá ướt, nhét nó vào bàn tay còn lại của mẹ; cả hai nhìn về cửa kính phòng họp.

**HOPE (VO):** "Cô ta đưa tôi tờ giấy đó trước cửa phòng mổ, cái đêm Adrian lên bàn mổ. Giờ tôi chỉ có cây lau nhà và tấm thẻ chưa dám quẹt."

**S01_E** (10s) — Adrian bước ra khỏi cửa kính phòng họp với tập hồ sơ niêm phong dưới tay, khựng lại giữa bước khi nhìn thấy Hope ngoài khung hình. Adrian đặt tập hồ sơ niêm phong lên quầy lễ tân trước mặt Hope, tờ ghi chú vàng quay về phía cô.

**ADRIAN:** "Hope? Mẹ tôi để lại cái này trước khi bà bay đi. Tờ ghi chú viết: hãy mở nó cùng Hope Carter."

**S01_F** (6s) — Adrian cúi xuống ngang tầm mắt Theo; hai đôi mắt nâu giống hệt nhau nhìn nhau, Theo nói rất bình tĩnh.

**THEO:** "Bằng chứng nằm trong laptop của cháu. Chú muốn xem không?"

**[LỰA CHỌN 1]**
* **1A (Để Theo mở nhật ký xét nghiệm trên laptop)** → `S01_INSPECT` *(đặt cờ BARCODE_MISMATCH_FOUND)*
* **1B (Đối mặt Celeste: đòi cô ta xin lỗi vì đã xô và đuổi cô)** → `S01_TAUNT`

### S01_INSPECT · Mã mẫu 4409 · 32s

*Kiểm tra nhật ký phòng lab: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Theo mở laptop trên quầy lễ tân: dòng đăng nhập của Hope vẫn chưa bị thu hồi, và chiếc máy in nhiệt hồng nhả ra một dải giấy cho thấy mã mẫu 4409 của Adrian bị tráo lúc 11 giờ 56 phút đêm, hai phút trước khi phiếu kết quả được in. Celeste kéo tay áo Adrian, nhắc ba giờ là biểu quyết bổ nhiệm cô ta, đồng hồ trên tường chỉ 2:55 chiều, rồi đến lễ đính hôn; Adrian đứng yên và hỏi ai đã trả tiền cho vụ tráo mẫu.

**S01_INSPECT_A** (7s) — Máy lướt dọc quầy đá tới Theo đang lôi chiếc máy in nhiệt màu hồng ra khỏi ba lô và mở laptop bạc cạnh nó; Hope đứng sát bên vai cậu. Cận màn hình laptop bạc: một dòng đăng nhập hiện ACCESS H. CARTER SENIOR DATA ENGINEER NEVER REVOKED, con trỏ nhấp nháy ở cuối dòng. Cận chiếc máy in hồng kêu lách tách nhả ra một dải giấy nhiệt ngắn, dòng chữ BARCODE 4409 hiện rõ.

**S01_INSPECT_B** (9s) — Celeste kéo ống tay áo Adrian về phía cửa phòng họp, chiếc nhẫn đính hôn lóe sáng trên tay cô ta, nhưng anh đứng yên nhìn xuống quầy, đồng hồ điện tử trên tường phía sau chỉ 2:55 chiều. Adrian không nhúc nhích, mắt vẫn dán vào dải giấy nhiệt trên quầy, hàm siết lại.

**CELESTE:** "Adrian, ba giờ là biểu quyết bổ nhiệm tôi. Rồi đến lễ đính hôn của chúng ta. Vào trong đi."

**S01_INSPECT_C** (10s) — Cận dải giấy nhiệt nằm trên mặt quầy dưới đầu ngón tay Hope, dòng mã mẫu 4409 và giờ tráo hiện rõ. Hope khép môi, từ từ ngước mắt khỏi dải giấy nhìn về phía Adrian.

**HOPE (VO):** "Chẳng ai thu hồi tài khoản của tôi. Mẫu bị tráo lúc mười một giờ năm mươi sáu đêm đó, hai phút trước khi tờ kết quả được in."

**S01_INSPECT_D** (6s) — Adrian chống một tay lên mặt quầy đá, giọng trầm hẳn xuống.

**ADRIAN:** "Vậy ai đã trả tiền cho nó? Vụ tráo mẫu đó tốn không ít tiền."

**[LỰA CHỌN 2]**
* **2A (Lần theo tài khoản đã trả tiền cho vụ tráo mẫu)** → `S01_CLUE_HUB` *(đặt cờ BRIBE_TRANSFERS_FOUND)*
* **2B (Vào phòng họp ngay)** → `S03`

### S01_TAUNT · Cánh cửa đèn đỏ · 32s

*Đòi lời xin lỗi: Từ `S01`*

> Hope đòi Celeste xin lỗi. Celeste quẹt thẻ điều hành vàng, đèn đầu đọc xanh, cửa mở; cô ta chặn cánh cửa bằng gót giày còn thẻ vệ sinh của Hope chỉ làm đèn đỏ lên, tấm thẻ kỹ sư cũ màu kem giấu phía sau vẫn úp mặt vào lòng bàn tay cô, chưa dám quẹt. Celeste chế giễu rằng thẻ của Hope không mở nổi cánh cửa này.

**S01_TAUNT_A** (7s) — Celeste quẹt thẻ điều hành vàng lên đầu đọc: đèn xanh sáng, cửa kính mở; cô ta chặn cánh cửa bằng gót giày, đứng chắn lối Hope. Hope áp thẻ vệ sinh lên đầu đọc, tấm thẻ cũ màu kem giấu phía sau úp mặt vào lòng bàn tay cô: đèn đỏ lên, cánh cửa vẫn bị chặn.

**S01_TAUNT_B** (8s) — Hope đứng thẳng, một tay đặt lên mặt kính cửa, giọng điềm tĩnh không hề run. Celeste nhếch một nụ cười mỏng, dây đeo thẻ vàng đung đưa trước ngực.

**HOPE:** "Đẩy tôi thêm lần nữa là tôi kiện. Xin lỗi con trai tôi đi."

**S01_TAUNT_C** (9s) — Celeste giơ thẻ vàng lên cạnh mặt, nụ cười lạnh, cánh cửa kính bị gót giày chặn mở sau lưng. Hope khép môi, các ngón tay siết chặt tấm thẻ vệ sinh trong lòng bàn tay.

**CELESTE:** "Xin lỗi một lao công ư? Thẻ của cô còn không mở nổi cánh cửa này, Hope."

**S01_TAUNT_D** (8s) — Hope khép môi, nhìn xuống tấm thẻ vệ sinh trong lòng bàn tay, ngón cái lướt qua góc tấm thẻ cũ màu kem ló ra sau nó.

**HOPE (VO):** "Nếu tấm thẻ cũ đó đã chết, tôi chỉ còn là người lau sàn."

**[LỰA CHỌN 3]**
* **3A (Để Theo mở nhật ký xét nghiệm trên laptop)** → `S01_INSPECT` *(đặt cờ BARCODE_MISMATCH_FOUND)*
* **3B (Tiến về phía cửa kính phòng họp)** → `S01_PRESSURE`

### S01_CLUE_HUB · Mười bốn lệnh chuyển tiền · 35s

*Truy nguồn tiền: Từ `S01_INSPECT`*

> Hope mở bảng đối chiếu: mã định tuyến mua chuộc phòng lab chính là mã cô từng báo cáo năm năm trước, của công ty ma Celeste dùng để rút quỹ nghiên cứu của Adrian. Theo thì thầm rằng mười bốn lệnh đã nằm trong hàng đợi in. Celeste với tay đóng laptop, Theo khẽ kéo nó về; Adrian đặt tay giữ nắp mở.

**S01_CLUE_HUB_A** (9s) — Hope khép môi, kéo danh sách lệnh chuyển tiền trên màn hình laptop bằng một ngón tay đều đặn. Cận các dòng chuyển tiền mang tên Celeste trên màn hình laptop.

**HOPE (VO):** "Cùng mã định tuyến tôi từng báo cáo năm năm trước, đúng tuần cô ta chôn tôi. Quỹ nghiên cứu của chính anh bị rút cạn."

**S01_CLUE_HUB_B** (7s) — Theo ghé sát tai mẹ thì thầm; chiếc máy in hồng nằm cạnh laptop với cuộn giấy đầy; Hope khẽ gật.

**THEO:** "Mẹ ơi, cả mười bốn lệnh đã nằm trong hàng đợi in. Khi nào sẵn sàng thì mẹ nhấn Enter."

**S01_CLUE_HUB_C** (9s) — Celeste vươn tay qua quầy định gập laptop, Theo bình thản kéo nó lùi một gang tay; các ngón móng hồng của cô ta chộp vào khoảng không. Cận các ngón tay móng hồng khép lại trên khoảng không, ngay trên mép laptop vừa bị kéo đi.

**CELESTE:** "Đó là phí duy trì nhà cung cấp. Gập cái laptop đó lại ngay, Hope, không thì bảo vệ sẽ lấy nó."

**S01_CLUE_HUB_D** (10s) — Qua vai Celeste bên phải: Adrian nhìn thẳng ống kính, đặt bàn tay phẳng lên nắp laptop đang mở, chặn Celeste, miệng cô ta khép chặt. Adrian mở rộng cánh cửa kính phòng họp, nghiêng người nhường lối cho Hope và Theo.

**ADRIAN:** "Để nó mở, Celeste. Mang nó vào trong đi, Hope. Mọi người đang chờ."

**[LỰA CHỌN 4]**
* **4A (Bước thẳng lên bục, đặt dải nhật ký trước hội đồng)** → `S02_BRINK` *(cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần để Theo mở nhật ký xét nghiệm trên laptop trước
* **4B (Bước vào, nghe Celeste nói trước)** → `S03`

### S03 · Cô lao công bên tường · 30s

*Vào phòng họp: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Trong phòng họp tầng thượng, Hope ngồi cạnh con ở dãy ghế sát tường dưới ánh mắt các thành viên hội đồng. Đồng hồ trên tường chỉ 3:02 chiều. Celeste đứng ở bục, xin hội đồng biểu quyết bổ nhiệm mình làm quyền COO và gọi Hope là cô lao công lạc vào với chiếc laptop ăn cắp. Theo gõ ba tiếng khẽ lên tay vịn ghế gỗ.

**S03_A** (6s) — Toàn cảnh phòng họp đông thành viên hội đồng, đồng hồ điện tử trên tường chỉ 3:02 chiều: Hope và Theo nắm tay nhau đi dọc bàn gỗ óc chó, tập hồ sơ niêm phong kẹp bên hông cô.

**S03_B** (8s) — Theo ngồi yên lành trên ghế da cạnh mẹ ở dãy ghế sát tường, hai tay đặt lên laptop gập. Adrian ngồi ở đầu bàn họp, liếc nhìn cậu bé một lần rồi dời mắt đi, bàn tay siết lại trên mặt bàn.

**HOPE (VO):** "Con trai tôi ngồi ngay ngắn trong áo len xanh đậm, lặng lẽ nhìn người đàn ông có đôi mắt giống hệt."

**S03_C** (10s) — Celeste đứng ở bục phát biểu trước các thành viên hội đồng, một tay vẫy nhẹ về phía bức tường như phủi bụi. Theo ngồi im, đôi mắt nâu dõi theo Celeste không chớp.

**CELESTE:** "Thưa hội đồng, trước khi biểu quyết bổ nhiệm tôi, có một chiếc laptop ăn cắp trong phòng này. Xin bỏ qua cô lao công."

**S03_D** (6s) — Cận đốt ngón tay nhỏ của Theo gõ ba tiếng khẽ lên tay vịn gỗ óc chó, bàn tay Hope nhẹ nhàng phủ lên.

**[LỰA CHỌN 5]**
* **5A (Ngồi yên xem Celeste định bày trò gì)** → `S03_TERMS`
* **5B (Đứng dậy ngay, đặt dải nhật ký trước hội đồng)** → `S02_BRINK` *(cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần để Theo mở nhật ký xét nghiệm trên laptop trước
* **5C (Nắm tay Theo, để tập hồ sơ cho Adrian rồi rời phòng họp)** → `END_BITTERSWEET`

### S01_PRESSURE · Mười phút trước biểu quyết · 28s

*Sức ép trước giờ họp: Từ `S01_TAUNT`*

> Celeste giơ hai ngón tay gọi hai bảo vệ từ khu thang máy. Adrian bước ra chắn trước họ và nói họ là khách của anh. Đồng hồ trên tường chỉ 2:50 chiều; Celeste báo mười phút nữa là biểu quyết, sau đó bảo vệ quyết định ai được ở lại tòa nhà. Theo nhắc mẹ rằng chỉ có hai bảo vệ và bảo vệ thì quẹt thẻ cả ngày.

**S01_PRESSURE_A** (7s) — Celeste đứng chắn trước cửa kính phòng họp, giơ hai ngón tay; hai bảo vệ mặc đồng phục tách khỏi khu thang máy bước qua sảnh. Cận chiếc đồng hồ điện tử treo trên tường phía trên cửa kính phòng họp: các chữ số trắng lớn chỉ 2:50 chiều.

**S01_PRESSURE_B** (5s) — Adrian bước vào khung hình, vai anh chắn ngang trước người bảo vệ dẫn đầu; Celeste đứng cạnh, môi mím chặt.

**ADRIAN:** "Lùi lại. Họ là khách của tôi."

**S01_PRESSURE_C** (9s) — Celeste hạ giọng cảnh cáo Hope, bàn tay siết chặt dây đeo thẻ vàng, mắt liếc về phía hai bảo vệ.

**CELESTE:** "Mười phút nữa là biểu quyết, Hope. Sau đó bảo vệ quyết định ai được ở lại tòa nhà này."

**S01_PRESSURE_D** (7s) — Theo ôm laptop, đôi mắt nâu nhìn qua sảnh về phía hai bảo vệ, giọng nói rất bình thản.

**THEO:** "Mẹ ơi, chỉ có hai bảo vệ thôi. Bảo vệ quẹt thẻ cả ngày mà."

**[LỰA CHỌN 6]**
* **6A (Vào phòng họp ngay trước giờ biểu quyết)** → `S03`
* **6B (Để Theo mở nhật ký xét nghiệm trên laptop trước)** → `S01_INSPECT` *(đặt cờ BARCODE_MISMATCH_FOUND · khi CHƯA có cờ BARCODE_MISMATCH_FOUND (1A / 3A / 6B))*

### S02_BRINK · Mã mẫu 4409 trước hội đồng · 33s

*Công bố mã mẫu 4409: Từ `S01_CLUE_HUB`, `S03`, `S03_TERMS`*

> Hope bước lên bục lúc 3:05 chiều, giơ dải giấy nhiệt và nói mã 4409 là mẫu máu của Adrian, bị tráo hai phút trước khi tờ kết quả được in. Celeste bật cười, đổ vấy rằng mẹ Adrian mới là người đặt xét nghiệm đó năm xưa. Hope đặt tập hồ sơ niêm phong xuống trước mặt Adrian; anh nhấc nó lên.

**S02_BRINK_A** (7s) — Máy theo Hope cầm dải giấy nhiệt giữa hai ngón tay bước dọc bàn họp lên bục, các thành viên hội đồng quay đầu theo; đồng hồ điện tử trên tường phía trên bục chỉ 3:05 chiều.

**S02_BRINK_B** (11s) — Hope giơ dải giấy nhiệt cạnh micro, giọng rõ từng chữ. Adrian ngồi ở đầu bàn họp, nhìn Hope không chớp mắt, bàn tay trên mặt bàn nắm lại.

**HOPE:** "Mã 4409 là mẫu máu của Adrian. Nó bị tráo lúc mười một giờ năm mươi sáu, hai phút trước khi tờ này được in."

**S02_BRINK_C** (9s) — Celeste cười lớn, quay sang các thành viên hội đồng tìm sự đồng tình.

**CELESTE:** "Hỏi mẹ của Adrian xem ai đặt làm xét nghiệm đó! Bà ấy chưa bao giờ muốn một cô lao công trong gia đình này!"

**S02_BRINK_D** (6s) — Hope đặt tập hồ sơ niêm phong xuống bàn trước mặt Adrian; anh nhấc nó lên và đứng dậy, tiếng cười của Celeste tắt ngấm.

**[LỰA CHỌN 7]**
* **7A (Để Adrian nói về mẹ anh ấy)** → `S02` *(cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần để Theo mở nhật ký xét nghiệm trên laptop trước
* **7B (Không chờ nữa: nhấn Enter, in mười bốn lệnh chuyển tiền)** → `S04_BROADCAST` *(cần cờ BRIBE_TRANSFERS_FOUND: đi 2A)* · khi bị khóa: Cần lần ra dòng tiền mua chuộc phòng xét nghiệm của Celeste trước
* **7C (Để tập hồ sơ lại cho Adrian rồi đưa Theo về)** → `END_BITTERSWEET`

### S03_TERMS · Chiếc túi bằng chứng · 32s

*Sau lời mỉa mai: Từ `S03`*

> Celeste bước xuống, mở sẵn một túi bằng chứng trong suốt và đòi Hope bỏ laptop của Theo vào đó để cảnh sát không bao giờ nghe thấy tên Theo. Theo đặt tay lên nắp máy và xin mẹ đừng đưa. Adrian khuyên Hope đừng giao ra thứ không lấy lại được.

**S03_TERMS_A** (9s) — Celeste đứng trước Hope, hai tay mở rộng miệng một chiếc túi nhựa trong suốt có khóa kéo bên trên bàn gỗ óc chó; một bảo vệ đứng sau vai cô ta. Cận bàn tay Hope đặt phẳng trên nắp laptop gập, bàn tay nhỏ của Theo chồng lên trên.

**CELESTE:** "Túi bằng chứng đây, Hope. Bỏ laptop vào trong, và cảnh sát sẽ không bao giờ nghe thấy tên Theo."

**S03_TERMS_B** (6s) — Theo đặt một bàn tay nhỏ lên nắp chiếc laptop bạc đang gập trên bàn, ngước nhìn mẹ, giọng nhỏ nhưng rõ.

**THEO:** "Mẹ ơi, đừng đưa laptop của con cho cô ấy."

**S03_TERMS_C** (10s) — Adrian đứng ở đầu bàn, hai tay đặt trên lưng ghế, mắt dừng ở Hope chờ đợi. Cận chiếc túi bằng chứng trong suốt được hai bàn tay móng hồng giữ mở miệng, chờ.

**ADRIAN:** "Đừng giao ra thứ cô không lấy lại được, Hope. Hỏi tôi điều cô muốn hỏi đi."

**S03_TERMS_D** (7s) — Bàn tay Hope lơ lửng trên nắp laptop, run lên một nhịp rồi đứng yên.

**[LỰA CHỌN 8]**
* **8A (Đưa laptop cho Celeste để cảnh sát không nghe thấy tên Theo)** → `END_KARMA` *(khi CHƯA có cờ BARCODE_MISMATCH_FOUND (1A / 3A / 6B))*
* **8B (Cầm dải nhật ký đứng dậy, bước lên bục)** → `S02_BRINK` *(cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần để Theo mở nhật ký xét nghiệm trên laptop trước
* **8C (Từ chối, để tập hồ sơ cho Adrian rồi dắt Theo ra ngoài)** → `END_BITTERSWEET`

### S02 · Học phí âm thầm · 34s

*Mẹ của Adrian: Từ `S02_BRINK`*

> Adrian đặt xấp biên lai học phí buộc dây thun cạnh tập hồ sơ: mẹ anh không đặt xét nghiệm đó mà đã âm thầm đóng tiền nhà trẻ và học phí cho Theo từ khi cậu bé một tuổi. Rồi anh nói bà ngờ tờ kết quả bị làm giả nên bí mật làm xét nghiệm lần hai, và kết quả nằm trong tập hồ sơ. Celeste đứng sững.

**S02_A** (9s) — Adrian đặt xấp biên lai học phí buộc dây thun lên bục, cạnh tập hồ sơ niêm phong.

**ADRIAN:** "Mẹ tôi không đặt xét nghiệm đó, Celeste. Từ khi Theo một tuổi, bà đã âm thầm đóng tiền nhà trẻ và học phí."

**S02_B** (6s) — Celeste sững người, bàn tay đang vịn lưng ghế cứng đờ, sắc mặt nhạt dần.

**S02_C** (10s) — Hope khép môi nhìn xuống xấp biên lai học phí, Adrian khẽ gật đầu với cô.

**HOPE (VO):** "Tôi sợ người mẹ nghiêm khắc của anh ấy suốt năm năm. Suốt thời gian đó bà lặng lẽ lo cho con trai tôi đi học."

**S02_D** (9s) — Adrian đặt một bàn tay lên tập hồ sơ niêm phong trên bục, rồi kéo chiếc ghế da cạnh bục hạ thấp cho vừa tầm Theo.

**ADRIAN:** "Mẹ tôi ngờ tờ kết quả bị làm giả. Bà bí mật làm xét nghiệm lần hai. Kết quả nằm trong tập hồ sơ đó."

**[LỰA CHỌN 9]**
* **9A (Nhấn Enter: in toàn bộ lệnh chuyển tiền cho hội đồng)** → `S04_BROADCAST` *(cần cờ BRIBE_TRANSFERS_FOUND: đi 2A)* · khi bị khóa: Cần lần ra dòng tiền mua chuộc phòng xét nghiệm của Celeste trước
* **9B (Cho Celeste một cơ hội tự thú trước hội đồng)** → `END_REDEEM` *(cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần để Theo mở nhật ký xét nghiệm trên laptop trước
* **9C (Để tập hồ sơ lại cho Adrian rồi đưa Theo về)** → `END_BITTERSWEET`

### S04_BROADCAST · Cuộn giấy dài mười bốn lệnh · 37s

*In lệnh chuyển tiền: Từ `S02_BRINK`, `S02`*

> Hope nhấn Enter: chiếc máy in hồng của Theo nhả ra cuộn giấy nhiệt chữ in thật to, tuôn khỏi mép bàn gỗ óc chó rồi lăn dài trên sàn tới mũi giày cao gót của Celeste. Celeste cúi chộp đầu cuộn giấy, Adrian đặt giày lên chặn lại; cô ta quay ra đổ rằng chính Adrian đã ký đuổi việc Hope. Hope giơ đoạn giấy lên: mười bốn khoản từ tài khoản của Celeste, khoản đầu tiên mua một mẫu máu.

**S04_BROADCAST_A** (8s) — Hope ấn Enter trên laptop, màn hình hiện hàng đợi mười bốn dòng; Theo đẩy chiếc máy in hồng ra giữa bàn gỗ óc chó. Cận chiếc máy in hồng kêu lách tách, cuộn giấy trắng chữ đen khổng lồ tuôn ra khỏi khe.

**S04_BROADCAST_B** (7s) — Cuộn giấy tuôn khỏi mép bàn, lăn dài trên sàn tới mũi giày cao gót kem của Celeste; tám thành viên hội đồng nghiêng người nhìn; đồng hồ điện tử trên tường chỉ 3:09 chiều.

**S04_BROADCAST_C** (6s) — Theo ngồi sau mép bàn gỗ óc chó cạnh chiếc máy in hồng, nói bằng giọng đều đều của một đứa trẻ nói sự thật.

**THEO:** "Cháu in chữ thật to, để người lớn đọc được."

**S04_BROADCAST_D** (7s) — Celeste cúi xuống chộp đầu cuộn giấy trên sàn; chiếc giày da đen của Adrian đạp phẳng lên cuộn giấy, ghim nó xuống. Celeste đứng thẳng dậy, chỉ ngón tay móng hồng về phía Adrian, hàm nghiến chặt.

**CELESTE:** "Ai cũng in được biên lai! Chính Adrian đã ký đuổi cô ta!"

**S04_BROADCAST_E** (9s) — Hope đứng cạnh bàn, giơ một đoạn cuộn giấy dài lên ngang ngực, nói bằng giọng lạnh và đều. Adrian không nhìn Celeste, ánh mắt anh hướng thẳng về phía Hope, chiếc giày vẫn đạp trên cuộn giấy.

**HOPE:** "Mười bốn khoản từ tài khoản của cô, Celeste. Khoản đầu tiên chính là mua một mẫu máu."

**[LỰA CHỌN 10]**
* **10A (Hỏi thẳng Adrian: anh có ký lệnh đuổi tôi không?)** → `S06_BOSS_SHOWDOWN`
* **10B (Dừng ở đây: để tập hồ sơ lại bên cạnh cuộn giấy rồi đưa Theo về)** → `END_BITTERSWEET_TAPE`

### S06_BOSS_SHOWDOWN · Tấm thẻ còn hiệu lực · 53s

*Đối chất trực diện: Từ `S04_BROADCAST`*

> Hope hỏi thẳng Adrian có ký lệnh đuổi cô không. Celeste gọi hai bảo vệ vào phòng họp rồi giật dây đeo thẻ khỏi cổ Hope; dây đứt tại khóa, bao thẻ trượt trên sàn gỗ, tấm thẻ kỹ sư cũ màu kem lộ ra. Theo nhặt nó, nhờ một bảo vệ quẹt giúp; người bảo vệ ngần ngừ, Hope nhận lấy tấm thẻ và tự quẹt lần đầu sau năm năm: đầu đọc thẻ sáng đèn xanh, hiện 'H. CARTER ACTIVE'. Adrian nói không có lệnh sa thải nào được nộp và anh chưa ký đuổi cô. Hope kể mình đã đứng ngoài phòng mổ đêm đó; Adrian đáp lúc 11 giờ 58, khi tờ kết quả được in, anh đang được gây mê và không hề biết cô đã đến.

**S06_BOSS_SHOWDOWN_A** (5s) — Hope đứng thẳng bên đầu bàn gỗ óc chó, nhìn thẳng về phía Adrian ngoài khung hình và hỏi bằng giọng khàn nhưng vững, mắt không chớp.

**HOPE:** "Adrian, anh có ký lệnh đuổi tôi không?"

**S06_BOSS_SHOWDOWN_B** (6s) — Celeste giơ tay chỉ về phía Hope; hai bảo vệ mặc đồng phục bước vào qua cửa kính và đi thẳng tới chỗ cô, các thành viên hội đồng im bặt. Celeste bên trái giật dây đeo thẻ xanh đậm khỏi cổ Hope bên phải cho đến khi dây đứt tại khóa; Hope không nao núng.

**S06_BOSS_SHOWDOWN_C** (5s) — Cận bao nhựa đựng thẻ trượt trên sàn gỗ bóng; tấm thẻ kỹ sư cũ màu kem tuột ra nửa chừng, ngửa mặt lên.

**S06_BOSS_SHOWDOWN_D** (7s) — Theo đứng trước một bảo vệ cao lớn, hai tay giơ tấm thẻ kỹ sư màu kem vừa nhặt từ sàn lên cho ông ta; ông cúi xuống nhìn cậu bé rồi ngần ngừ liếc về phía Hope. Hope khép môi đưa bàn tay run run nhận lấy tấm thẻ kỹ sư màu kem từ đôi tay nhỏ của Theo; người bảo vệ hạ tay xuống bên cạnh họ.

**THEO:** "Chú bảo vệ ơi, chú quẹt giúp cháu tấm thẻ này nhé."

**S06_BOSS_SHOWDOWN_E** (6s) — Cận các ngón tay run run của Hope áp tấm thẻ màu kem lên đầu đọc cạnh cửa kính: đèn xanh sáng, màn hình nhỏ hiện H. CARTER ACTIVE. Hai bảo vệ khựng lại, hạ tay xuống; Hope đứng yên với hai tay trống, bàn tay Celeste đang giơ lên cứng đơ giữa không trung.

**HOPE (VO):** "Năm năm. Lần đầu tiên tôi dám quẹt."

**S06_BOSS_SHOWDOWN_F** (9s) — Adrian nhìn thẳng vào Celeste, giọng trầm và chậm, sau lưng anh đèn xanh của đầu đọc vẫn sáng. Celeste vẫn nắm dây đeo thẻ bị giật đứt, bàn tay hạ xuống chậm chạp, mặt nhạt đi.

**ADRIAN:** "Thẻ của cô ấy vẫn còn hiệu lực. Chưa có lệnh sa thải nào được nộp, Celeste. Tôi chưa ký cái nào cả."

**S06_BOSS_SHOWDOWN_G** (8s) — Hope cầm tờ phiếu ADN giả trước ngực, giọng khàn nhưng vững.

**HOPE:** "Tôi đã đứng ngoài phòng mổ đêm đó, Adrian. Cô ta đưa tôi tờ giấy này ngay trước cửa."

**S06_BOSS_SHOWDOWN_H** (7s) — Adrian quay nghiêng, vết sẹo mờ dọc hàm trái hiện rõ dưới ánh đèn phòng họp; anh nói chậm, như đang trả giá cho từng chữ.

**ADRIAN:** "Mười một giờ năm mươi tám, lúc nó in ra, tôi đang bị gây mê. Tôi không hề biết cô đã đến."

**[LỰA CHỌN 11]**
* **11A (Để Theo bóc tem niêm phong tập hồ sơ thật)** → `END_TRUE_SUPREME`
* **11B (Cho Celeste một cơ hội tự thú trước toàn hội đồng)** → `END_REDEEM` *(cần cờ BARCODE_MISMATCH_FOUND: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần để Theo mở nhật ký xét nghiệm trên laptop trước

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Tem niêm phong còn nguyên *(Bittersweet)*

Hope đẩy tập hồ sơ còn nguyên tem niêm phong sang phía Adrian và dặn anh chỉ mở khi chỉ còn anh với con trai. Adrian nói mẹ anh ghi là mở cùng cô và anh sẽ đợi. Hope dắt Theo ra sảnh; Theo gõ một tiếng lên cửa kính, Adrian áp lòng bàn tay vào mặt kính phía bên kia, và vẫn không mở cửa. Chiếc laptop Theo bỏ lại trên bàn vẫn sáng dòng đăng nhập chưa bị thu hồi của Hope.

**END_BITTERSWEET_A** (7s) — Tập hồ sơ niêm phong nằm trên bàn gỗ óc chó giữa hai người; Hope đẩy nó sang phía Adrian bằng hai ngón tay, tờ ghi chú vàng ngửa lên; anh nhìn nó rồi nhìn cô. Cận ngón cái của Adrian đặt lên tem niêm phong đỏ, tờ ghi chú OPEN WITH HOPE CARTER nằm ngay dưới.

**END_BITTERSWEET_B** (9s) — Hope nói thấp và rõ, rút tay khỏi tập hồ sơ, Theo đứng sát bên chân cô.

**HOPE:** "Hãy mở nó khi chỉ còn anh và thằng bé, Adrian. Đừng mở vì hội đồng. Cũng đừng mở vì tôi."

**END_BITTERSWEET_C** (6s) — Adrian đứng yên cạnh bàn, một bàn tay đè trên tập hồ sơ, mắt không rời cô.

**ADRIAN:** "Mẹ tôi ghi là mở cùng cô. Tôi sẽ đợi."

**END_BITTERSWEET_D** (12s) — Nhìn từ sảnh qua cửa kính: Adrian đứng trong phòng họp áp một lòng bàn tay lên mặt kính; Theo ở ngoài gõ một tiếng bằng một đốt ngón tay. Hope dắt Theo đi ngang sảnh đá ướt, hai tay Theo trống không; Theo ngoái đầu nhìn lại qua vai. Cận chiếc laptop bạc của Theo bị bỏ lại, mở trên bàn gỗ óc chó, màn hình vẫn sáng xanh một dòng đăng nhập, con trỏ nhấp nháy.

**HOPE (VO):** "Theo gõ một tiếng. Lòng bàn tay Adrian áp lên kính; cánh cửa vẫn đóng. Chiếc laptop vẫn sáng."

*Sau kết cục: Quay lại: nhấn Enter trên máy in của Theo → `S04_BROADCAST` · [⏪ In nốt bằng chứng] Quay lại: nhấn Enter, để máy in của Theo in mười bốn khoản → `S04_BROADCAST` · Quay lại: để Theo mở laptop trước → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Ba tiếng gõ không ai mở *(Karma)*

Hope bỏ laptop của Theo vào túi bằng chứng; Celeste kéo khóa, nhét túi vào cặp da. Theo nói đó là của con. Hope dắt con ra sảnh, cậu bé gõ ba tiếng lên cửa kính mà bên trong Adrian vẫn cúi đầu, không ai mở. Hope nhớ rằng bằng chứng nằm ngay trong chiếc laptop đó suốt buổi mà cô chưa hề mở ra.

**END_KARMA_A** (6s) — Hope hạ chiếc laptop bạc đang gập vào chiếc túi bằng chứng trong suốt do Celeste mở sẵn; bàn tay nhỏ của Theo trượt khỏi nắp máy. Cận chiếc móng tay hồng kéo khóa túi nhựa trong suốt đóng kín lên chiếc laptop bạc.

**END_KARMA_B** (5s) — Theo đứng bên bàn, hai tay trống trơn, nhìn chiếc túi trong suốt trong tay Celeste ngoài khung hình.

**THEO:** "Mẹ ơi, đó là của con mà."

**END_KARMA_C** (7s) — Celeste bỏ chiếc túi bằng chứng vào cặp da đen và bấm khóa, mỉm cười lạnh lùng.

**CELESTE:** "Khôn đấy. Tên Theo sẽ không bị nhắc tới. Bảo vệ sẽ tiễn cô ra thang máy."

**END_KARMA_D** (12s) — Nhìn từ sảnh qua cửa kính đóng: Theo gõ ba tiếng bằng một đốt ngón tay; bên trong Adrian ngồi cúi đầu bên bàn họp. Hope khép môi quỳ xuống ngang tầm Theo, đặt trán mình lên trán con. Cận nắp chiếc laptop bạc vẫn đóng kín trong túi nhựa trong suốt trên chiếc cặp da của Celeste.

**HOPE (VO):** "Tôi chưa hề mở chiếc laptop chứa bằng chứng. Theo gõ ba tiếng. Cánh cửa vẫn đóng."

*Sau kết cục: Quay lại kiểm tra dữ liệu trên laptop của Theo → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Tấm thẻ vàng trên bàn *(Redemption)*

Hai bảo vệ lặng lẽ đứng chắn cửa phòng họp, hội đồng nhìn Celeste không chớp mắt. Cô ta tháo dây đeo, đặt thẻ điều hành vàng rồi cả chiếc nhẫn đính hôn lên bàn gỗ óc chó cạnh dải giấy mã 4409, thừa nhận đã trả tiền cho kỹ thuật viên tráo mẫu và tự đóng dấu phiếu giả, rồi xin từ chức. Adrian mời Hope ngồi đọc nhật ký cùng anh. Theo hỏi vì sao cô ta được đi; Adrian ngồi xuống ngang tầm mắt Theo, nhờ cậu giúp anh mở tập hồ sơ niêm phong khi cả hai sẵn sàng. Hope tự nhủ một lời tự thú không xóa được năm năm, nhưng cô vẫn ngồi lại.

**END_REDEEM_A** (6s) — Hai bảo vệ đứng chắn cửa kính phòng họp, tay chắp trước người; Celeste đứng cứng ở bục cạnh tập hồ sơ niêm phong và dải mã mẫu, hội đồng nhìn cô ta. Cận ngón cái Celeste run run chạm vào mép tấm thẻ điều hành vàng trên ngực, cô ta nhìn xuống rồi nắm lấy dây đeo.

**END_REDEEM_B** (10s) — Celeste đứng trước micro, nhấc dây đeo thẻ vàng qua đầu, đặt tấm thẻ điều hành lên bàn gỗ óc chó rồi tháo nhẫn đính hôn đặt cạnh nó, không dám ngẩng nhìn ai. Cận dải giấy nhiệt mã mẫu 4409 nằm trên bàn gỗ óc chó cạnh tấm thẻ điều hành vàng vừa đặt xuống.

**CELESTE:** "Tôi đã trả tiền cho kỹ thuật viên phòng lab để tráo mã mẫu 4409. Chính tôi đóng dấu tờ phiếu đó. Tối nay tôi từ chức."

**END_REDEEM_C** (8s) — Adrian tự tay kéo chiếc ghế da cạnh đầu bàn họp mời Hope.

**ADRIAN:** "Tôi đã tin một tờ giấy giả suốt năm năm. Mời ngồi, Hope. Giúp tôi đọc những nhật ký này."

**END_REDEEM_D** (5s) — Theo ngồi trên ghế da, hai tay ôm chiếc laptop, nhìn về phía cửa kính nơi Celeste đang rời đi ngoài khung hình.

**THEO:** "Mẹ ơi, sao cô ấy được đi vậy?"

**END_REDEEM_E** (8s) — Adrian ngồi xổm xuống ngang tầm mắt Theo, đưa một bàn tay về phía tập hồ sơ niêm phong còn nguyên tem đỏ trên bàn; Theo nhìn anh rồi gật khẽ.

**ADRIAN:** "Cô ấy sẽ phải trả giá, Theo. Cháu giúp chú mở tập hồ sơ đó nhé? Chú chưa biết làm thế nào."

**END_REDEEM_F** (12s) — Hope khép môi kéo ghế ngồi xuống cạnh Theo, đặt bàn tay lên mái tóc xoăn của con. Cận tấm thẻ điều hành vàng nằm lại trên mặt bàn gỗ óc chó bên cạnh tấm thẻ kỹ sư cũ màu kem của Hope.

**HOPE (VO):** "Một lời tự thú không xóa được năm năm. Nhưng tôi vẫn ngồi lại."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET_TAPE · BITTERSWEET ENDING – Cuộn giấy đã nói đủ *(Bittersweet)*

Hope không hỏi Adrian thêm. Cô đẩy tập hồ sơ còn nguyên tem niêm phong sang phía anh, cạnh cuộn giấy mười bốn khoản đang bị giày anh giẫm lên, nói rằng cuộn giấy đã nói đủ và phần còn lại là của anh. Hai bảo vệ đưa Celeste ra cửa sau; Hope dắt Theo ra sảnh. Theo dừng lại gõ một tiếng lên kính. Trong phòng họp, Adrian bước khỏi cuộn giấy, ngồi xuống nhặt nó lên bằng cả hai tay và bắt đầu đọc; cánh cửa vẫn đóng.

**END_BITTERSWEET_TAPE_A** (7s) — Hope đẩy tập hồ sơ niêm phong trên bàn gỗ óc chó sang phía Adrian, cạnh đoạn cuộn giấy dài; giày da của anh vẫn đạp lên đầu cuộn giấy trên sàn. Hai bảo vệ đứng hai bên Celeste; cô ta nhìn xuống cuộn giấy dưới giày Adrian, bàn tay buông khỏi tấm thẻ vàng trên ngực.

**END_BITTERSWEET_TAPE_B** (8s) — Hope nói thấp và rõ, rút tay khỏi tập hồ sơ, Theo đứng sát bên chân cô.

**HOPE:** "Cuộn giấy đã nói đủ rồi. Phần còn lại là của anh, Adrian. Khi nào sẵn sàng thì mở nó ra."

**END_BITTERSWEET_TAPE_C** (12s) — Hope dắt Theo đi ngang sảnh đá ướt; Theo dừng lại, gõ một tiếng bằng một đốt ngón tay lên cửa kính phòng họp rồi ngoái nhìn. Cận chiếc giày da đen nhấc khỏi đầu cuộn giấy nhiệt dài; chữ in lớn hiện ra trên sàn gỗ. Qua cửa kính: Adrian ngồi xổm trong phòng họp, nhặt đầu cuộn giấy lên bằng cả hai tay, ngẩng đầu về phía tiếng gõ khẽ.

**HOPE (VO):** "Theo gõ một tiếng. Sau lớp kính, Adrian bước khỏi cuộn giấy, ngồi xuống, và bắt đầu đọc."

*Sau kết cục: Quay lại: hỏi thẳng Adrian có ký lệnh đuổi cô không → `S06_BOSS_SHOWDOWN` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Chín mươi chín phẩy chín *(True)*

Theo bóc tem niêm phong đỏ khỏi tập hồ sơ, trang kết quả thật hiện 99,99%. Adrian xin lỗi con vì đến muộn năm năm; Theo đáp rằng bố đến muộn nhưng con đã gõ cửa trước. Adrian rút đề cử quyền COO của cô ta trong cuộc biểu quyết lúc ba giờ, tám thành viên hội đồng giơ tay cách chức Celeste. Anh khóa thẻ vàng của cô ta nên đèn đầu đọc chỉ sáng đỏ; Hope áp thẻ kỹ sư, cửa mở cho Celeste ra ngoài rồi khép lại, cô ta gõ ba tiếng lên kính mà không ai quay đầu. Adrian ngước nhìn đồng hồ chỉ 3:14 chiều; máy in của Theo nhả thêm một dải giấy chữ thật to: lệnh chuyển tiền thứ mười lăm hẹn lúc 3 giờ 15, và vẫn còn kẻ giữ tài khoản của Celeste.

**END_TRUE_SUPREME_A** (7s) — Cận ngón tay nhỏ của Theo bóc tem niêm phong đỏ khỏi nắp tập hồ sơ thành một dải cong, bàn tay lớn của Adrian giữ tập hồ sơ. Cận trang kết quả thật vừa lộ ra trong tập hồ sơ mở, con số 99,99% hiện rõ.

**END_TRUE_SUPREME_B** (8s) — Adrian cầm trang kết quả thật trong tập hồ sơ vừa mở, giọng khản đặc. Theo ngước nhìn Adrian, đôi mắt nâu giống hệt mắt anh.

**ADRIAN:** "Chín mươi chín phẩy chín chín. Bố xin lỗi, Theo. Muộn năm năm rồi."

**END_TRUE_SUPREME_C** (5s) — Theo nói rất nghiêm túc, rồi khẽ cười một bên môi.

**THEO:** "Bố đến muộn đấy. Nhưng con gõ cửa trước mà."

**END_TRUE_SUPREME_D** (8s) — Adrian đứng ở đầu bàn họp, đặt một bàn tay lên tập hồ sơ đã mở, nói chậm và dứt khoát. Tám thành viên hội đồng lần lượt giơ tay biểu quyết dọc bàn gỗ óc chó; Celeste đứng cạnh bục, hai tay buông thõng, chiếc nhẫn đính hôn kim cương nằm lại trên bục cạnh micro.

**ADRIAN:** "Đề cử của cô ta bị rút lại. Celeste Rowan bị đuổi khỏi công ty."

**END_TRUE_SUPREME_E** (7s) — Celeste áp thẻ vàng lên đầu đọc cạnh cửa kính: đèn đỏ sáng, cô ta thử lần nữa vẫn đỏ; bên cạnh, Adrian hạ điện thoại xuống, vừa khóa thẻ của cô ta. Hope áp tấm thẻ kỹ sư màu kem lên đầu đọc: đèn xanh sáng, cửa mở; Celeste đi ra khỏi phòng họp mà không nhìn cô. Cánh cửa kính khép lại sau lưng Celeste, tiếng khóa từ vang lên; cô ta đứng một mình ngoài sảnh.

**END_TRUE_SUPREME_F** (12s) — Nhìn từ trong phòng họp qua cửa kính đóng: Celeste một mình ngoài sảnh gõ ba tiếng bằng một đốt ngón tay; phía trước mờ là lưng các thành viên hội đồng không ai quay lại. Adrian ngồi ôm Theo trên đầu gối, Theo úp mặt vào vai bố; mắt Adrian ngước lên chiếc đồng hồ điện tử trên tường chỉ 3:14 chiều. Cận chiếc máy in hồng trên bàn gỗ óc chó lách tách thêm một lần, nhả ra dải giấy ngắn chữ thật to: TRANSFER 15, hẹn 3:15 PM.

**HOPE (VO):** "Không ai quay đầu. Máy in in thêm một dòng: khoản thứ mười lăm, hẹn lúc ba giờ mười lăm. Vẫn còn kẻ giữ tài khoản của Celeste."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

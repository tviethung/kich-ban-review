# KỊCH BẢN PHÂN NHÁNH — THE TIDE KING'S BRIDE: TÂN NƯƠNG CỦA VUA BIỂN

> Bản kịch bản game `GM23` (`kich-ban-game/23_the_tide_kings_bride`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE TIDE KING'S BRIDE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Kỳ ảo biển cả Anh quốc, khế ước tân nương, giải mã cổ vật · Anh · Cornwall · Làng chài và Vua Biển

**Cơ chế:** kịch bản game GM23 · 14 cảnh, 5 kết cục, 14 lựa chọn · 2 cờ: `trident_crest_decoded`, `pearl_manifest_found` · 1 lượt chơi 167–481s (trung vị 324.5s)

**Cấu trúc:** Điểm chỉ vào khế ước để cứu thuyền của mẹ, hay cạo lớp muối trên mảnh đinh ba trước khi chuông triều điểm nửa đêm?

> Đêm triều rút xuân phân ở làng chài Porthkerris xứ Cornwall, thợ lặn trục vớt Wren Morveth (25 tuổi) bị trưởng làng Silas buộc đá vào cổ chân để dâng làm tân nương cho Vua Biển Caelan trước khi chuông triều điểm nửa đêm. Mảnh đinh ba đồng gãy mẹ cô để lại không phải sắt vụn: dưới lớp muối là ấn tích Nhà Morveth, và nó khớp với chiếc cột đồng xanh mà cả làng vẫn dùng để trói các cô dâu. Dưới cột ấy là đường dây buôn ngọc trai đen của Silas, và mười hai người phụ nữ mà ông ta tưởng đã chìm.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `trident_crest_decoded` | Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước |
| `pearl_manifest_found` | Cần mở rương ngọc trai lậu của Silas trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Dây đá ở cổ chân"]
    S01 --> C1{"LỰA CHỌN 1: Dây đá ở cổ chân"}
    C1 -->|"1A · Cạo lớp muối trên mảnh đinh ba đồng (đặt cờ TRIDENT_CREST_DECODED)"| S01_INSPECT
    C1 -->|"1B · Giật dây đá khỏi chân, quăng lên bàn"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Ấn tích Nhà Morveth"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Ấn tích Nhà Morveth"}
    C2 -->|"2A · Ấn chuôi đinh ba vào ổ khóa rương của Silas (đặt cờ PEARL_MANIFEST_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Theo Caelan xuống đại sảnh bazan"| S03
    S01_TAUNT["S01_TAUNT · Sợi dây buộc đá"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Sợi dây buộc đá"}
    C3 -->|"3A · Cầm mảnh đinh ba lên soi dưới đèn (đặt cờ TRIDENT_CREST_DECODED)"| S01_INSPECT
    C3 -->|"3B · Để bà giữ chuông bước vào nói"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Rương ngọc trai đen"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Rương ngọc trai đen"}
    C4 -->|"4A · Xuống đại sảnh, giơ ấn tích trước cả làng (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C4 -->|"4B · Theo Caelan xuống đại sảnh khi triều rút"| S03
    S03["S03 · Đại sảnh khi triều rút"]
    S03 --> C5{"LỰA CHỌN 5: Đại sảnh khi triều rút"}
    C5 -->|"5A · Giữ im lặng, nghe Silas đưa điều kiện cuối"| S03_TERMS
    C5 -->|"5B · Quỳ xuống cạo lớp muối trên cột đồng xanh (đặt cờ TRIDENT_CREST_DECODED · khi CHƯA có cờ TRIDENT_CREST_DECODED (1A / 3A / 5B / 6B / 8B))"| S03_SALT
    C5 -->|"5C · Giơ ấn tích Nhà Morveth trước cả làng (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    S01_PRESSURE["S01_PRESSURE · Tiếng chuông nửa đêm"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Tiếng chuông nửa đêm"}
    C6 -->|"6A · Bước xuống đại sảnh bazan ngay"| S03
    C6 -->|"6B · Dành một khắc cạo muối đọc mảnh đồng (đặt cờ TRIDENT_CREST_DECODED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Huyết thống Người Thừa Kế"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Huyết thống Người Thừa Kế"}
    C7 -->|"7A · Nghe sự thật về vịnh (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02
    C7 -->|"7B · Mở rương ngọc trai trước chuông triều ngay (cần cờ PEARL_MANIFEST_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Lùi bước: để Caelan xóa nợ rồi rời cảng Porthkerris"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Dấu tay phải tự nguyện"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Dấu tay phải tự nguyện"}
    C8 -->|"8A · Điểm chỉ ngay, trước khi nửa đêm lấy mất thuyền của mẹ (khi CHƯA có cờ TRIDENT_CREST_DECODED (1A / 3A / 5B / 6B / 8B))"| END_KARMA
    C8 -->|"8B · Câu giờ: quỳ cạo muối trên cột đồng xanh (đặt cờ TRIDENT_CREST_DECODED · khi CHƯA có cờ TRIDENT_CREST_DECODED (1A / 3A / 5B / 6B / 8B))"| S03_SALT
    C8 -->|"8C · Giơ ấn tích Nhà Morveth trước cả đại sảnh (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C8 -->|"8D · Điểm chỉ, giấu mảnh đinh ba sau thắt lưng (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_UNDERTOW
    S03_SALT["S03_SALT · Nửa còn lại của cây đinh ba"]
    S03_SALT --> C9{"LỰA CHỌN 9: Nửa còn lại của cây đinh ba"}
    C9 -->|"9A · Giơ ấn tích Nhà Morveth trước cả làng (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C9 -->|"9B · Đối mặt Silas khi ông ta chìa khế ước lần nữa"| S03_TERMS_RETURN
    S02["S02 · Lời dối hai mươi năm"]
    S02 --> C10{"LỰA CHỌN 10: Lời dối hai mươi năm"}
    C10 -->|"10A · Mở rương ngọc trai trước chuông triều (cần cờ PEARL_MANIFEST_FOUND: đi 2A)"| S04_BROADCAST
    C10 -->|"10B · Cho Silas lối thoát: thú tội và giao nộp kho bến (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_REDEEM
    C10 -->|"10C · Để Caelan xóa nợ rồi rời cảng Porthkerris"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Ngọc trai ngân theo chuông"]
    S04_BROADCAST --> C11{"LỰA CHỌN 11: Ngọc trai ngân theo chuông"}
    C11 -->|"11A · Giơ mũi đinh ba, đòi đại sảnh phán xét"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Bỏ mặc vòng đèn: để Caelan xóa nợ, đưa thuyền rời cảng trước nửa đêm"| S04_WALKAWAY
    S03_TERMS_RETURN["S03_TERMS_RETURN · Khế ước vẫn chờ"]
    S03_TERMS_RETURN --> C12{"LỰA CHỌN 12: Khế ước vẫn chờ"}
    C12 -->|"12A · Giơ ấn tích Nhà Morveth trước cả đại sảnh (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C12 -->|"12B · Điểm chỉ, giấu mảnh đinh ba sau thắt lưng (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_UNDERTOW
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Một hơi thở dưới hố triều"]
    S06_BOSS_SHOWDOWN --> C13{"LỰA CHỌN 13: Một hơi thở dưới hố triều"}
    C13 -->|"13A · Thò tay xuống hố triều lấy mũi đinh ba, để Caelan giữ"| END_TRUE_SUPREME
    C13 -->|"13B · Chìa tay cứu Silas trước, mặc mảnh đinh ba chìm (cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_REDEEM
    S04_WALKAWAY["S04_WALKAWAY · Vòng đèn không có lời gọi tên"]
    S04_WALKAWAY --> C14{"LỰA CHỌN 14: Vòng đèn không có lời gọi tên"}
    C14 -->|"14A · Rời cảng cùng Caelan, để mặc Silas"| END_BITTERSWEET
    C14 -->|"14B · Quay lại: gọi tên Silas, đòi đại sảnh phán xét"| S06_BOSS_SHOWDOWN
    END_BITTERSWEET(["BITTERSWEET ENDING · Căng buồm lúc bình minh"])
    END_KARMA(["BAD ENDING (KARMA) · Dòng cuối của khế ước"])
    END_UNDERTOW(["SPECIAL ENDING · Cô dâu giấu mũi đinh ba"])
    END_REDEEM(["REDEMPTION ENDING · Cái cột không đầu"])
    END_TRUE_SUPREME(["TRUE ENDING · Chuông triều nhận cây đinh ba"])
```

### Tuyến nhân vật
* **Wren:** Thợ lặn trục vớt xứ Cornwall bị chọn làm tân nương / Nữ chính
* **Caelan:** Vua Biển của Cung Biển, người giữ lời hứa với mẹ Wren
* **Silas:** Trưởng làng kiêm Quản cảng Porthkerris, kẻ dựng lễ hiến tế để buôn ngọc trai
* **Morwenna:** Bà giữ chuông triều cảng Porthkerris, người đánh chuông nửa đêm

**Chủ đề:** Biển khơi không đòi máu người vô tội; chính lòng tham trên bờ mới dựng nên thần tích hiến tế

---

### S01 · Dây đá ở cổ chân · 41s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Trong hầm đá cửa triều Porthkerris, Silas giật chặt nút dây buộc tảng đá vào cổ chân Wren và nói biển không nhận cô dâu nổi trên mặt nước. Ông ta đẩy khế ước thuế bão, ghi nợ phải trả cho Vua Biển và do chính Silas thu, cùng hộp mực về phía cô, đòi một dấu tay tự nguyện cho Vua Biển. Wren gọi ông ta là trưởng làng và nhắc ông tự tay ghi sổ nợ bốn trăm đồng vàng. Caelan bước lên từ vòm đá, tự nhận là Vua Biển, nói mình chưa từng đòi sợi dây nào và hứa xóa nợ nếu cô xuống Cung Biển một tháng, rồi đặt mảnh đinh ba đồng gãy xuống bàn trước mặt Wren.

**S01_A0** (4s) — Cận hai bàn tay chai sạn giật chặt nút dây gai quanh cổ chân đi ủng; đầu kia dây nối vào một tảng đá granite chạm trổ. Wren khép môi, nhìn xuống cổ chân bị trói, hàm siết lại, mắt không chớp khi tảng đá nện xuống bậc đá ướt ngoài khung.

**S01_A** (8s) — Silas quỳ một gối bên trái khung, vừa siết nút dây quanh cổ chân vừa nói, ngước nhìn Wren đứng thẳng bên phải, túi lặn trên vai. Cận tảng đá granite nằm nặng trên bậc đá ướt, sợi dây gai căng thẳng tới cổ chân Wren.

**SILAS:** "Đứng yên, cô bé. Biển không nhận cô dâu nổi trên mặt nước."

**S01_B** (10s) — Silas đẩy tờ khế ước da dê qua mặt bàn gỗ sồi, đặt hộp mực đồng lên trên. Cận khế ước: dấu sáp đỏ, dòng nợ 400 đồng vàng, dòng 'OWED TO THE SEA KING - COLLECTED BY S. PORTH', ô dấu tay trống và dòng chữ nhỏ chi chít cuối trang.

**SILAS:** "Ấn ngón cái vào đây. Cô dâu tự nguyện cho Vua Biển, và cơn bão sẽ tha cho Porthkerris."

**S01_C** (8s) — Wren nói thấp mà rành rọt, nhìn thẳng Silas ngoài khung, một đốt ngón tay đặt cạnh hộp mực nhưng không chạm vào mực.

**WREN:** "Bốn trăm đồng vàng, không thì đội thu nợ chiếm thuyền mẹ tôi, trưởng làng. Chính ông ghi sổ nợ đó."

**S01_D** (11s) — Caelan bước lên khô ráo từ vòm đá cửa triều, tay cầm mảnh đinh ba đồng gãy; Silas đứng chết trân bên bàn. Caelan, nhẫn ấn bạc tròn trên tay phải, đặt mảnh đinh ba đồng xuống bàn trước mặt Wren; ở cuối bàn có chiếc rương đồng khóa kín.

**CAELAN:** "Tôi là Vua Biển, Silas. Tôi chưa từng đòi dây nào. Xuống biển một tháng, nợ sẽ được xóa."

**[LỰA CHỌN 1]**
* **1A (Cạo lớp muối trên mảnh đinh ba đồng)** → `S01_INSPECT` *(đặt cờ TRIDENT_CREST_DECODED)*
* **1B (Giật dây đá khỏi chân, quăng lên bàn)** → `S01_TAUNT`

### S01_INSPECT · Ấn tích Nhà Morveth · 34s

*Soi mảnh đinh ba: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Wren dùng dao lặn cạo lớp muối trên chuôi mảnh đinh ba: ba ngọn sóng và dòng chữ Nhà Morveth hiện ra, đúng hệt dấu mực trên cổ tay cô. Silas chộp cổ tay cô giật khỏi mảnh đồng và khựng lại khi thấy dấu đó. Cô nhận ra ổ khóa chiếc rương của ông ta cũng khắc ba ngọn sóng ấy. Caelan nói anh đã giữ mảnh đồng này hai mươi năm cho mẹ cô, còn phần cán của nó vẫn đứng trong đại sảnh của anh.

**S01_INSPECT_A** (6s) — Máy lướt dọc mép bàn gỗ tới tay Wren đang xoay mảnh đinh ba đồng dưới đèn bão, mũi dao lặn kề vào lớp muối. Cận mũi dao cạo muối khỏi chuôi đồng; vảy muối rơi xuống, lộ ra ba ngọn sóng khắc và dòng chữ 'HOUSE MORVETH - TIDE HEIR'.

**S01_INSPECT_B** (9s) — Silas chồm qua bàn chộp cổ tay Wren, giật tay cô khỏi mảnh đinh ba; sau lưng ông ta là chiếc rương đồng khóa kín ở cuối bàn. Ngón cái Silas đè lên cổ tay Wren, che lấp dấu ba ngọn sóng; ông ta khựng lại, mặt tái đi, mắt dán vào dấu mực.

**SILAS:** "Bỏ đống đồng phế đó xuống, Wren! Chỉ là sắt mục thôi. Điểm chỉ vào khế ước ngay, trước nửa đêm."

**S01_INSPECT_C** (9s) — Wren siết mảnh đinh ba đã cạo sạch muối, ngẩng nhìn thẳng Silas và nói rành rọt; sau lưng ông ta là chiếc rương đồng khóa kín. Cận mặt khóa đồng của chiếc rương cuối bàn: ba ngọn sóng khắc quanh lỗ khóa hình chuôi đinh ba.

**WREN:** "Ba ngọn sóng. Nhà Morveth. Ổ khóa rương của ông cũng khắc ba ngọn sóng ấy, Silas."

**S01_INSPECT_D** (10s) — Caelan khẽ nghiêng đầu, hai tay đặt yên trên lưng ghế gỗ sồi. Wren khép môi, ngước mắt khỏi mảnh đồng nhìn Caelan, bàn tay kia che lên dấu ba ngọn sóng trên cổ tay.

**CAELAN:** "Tôi giữ mảnh đồng đó hai mươi năm cho mẹ cô. Phần cán của nó vẫn đứng trong đại sảnh của tôi."

**[LỰA CHỌN 2]**
* **2A (Ấn chuôi đinh ba vào ổ khóa rương của Silas)** → `S01_CLUE_HUB` *(đặt cờ PEARL_MANIFEST_FOUND)*
* **2B (Theo Caelan xuống đại sảnh bazan)** → `S03`

### S01_TAUNT · Sợi dây buộc đá · 29s

*Ném trả dây đá: Từ `S01`*

> Wren giật nút dây khỏi cổ chân và ném tảng đá lên bàn, bảo Silas buộc nó vào ủng của chính ông ta. Silas quỳ xuống thắt lại nút dây chặt hơn, nhắc nửa đêm đội thu nợ sẽ chiếm con thuyền của mẹ cô.

**S01_TAUNT_A** (6s) — Wren giật tung nút dây gai khỏi cổ ủng, để lại vết hằn trên da. Tảng đá granite buộc dây đập mạnh xuống mặt bàn gỗ sồi.

**S01_TAUNT_B** (8s) — Wren chống một tay lên mặt bàn, nói rành rọt, không cao giọng.

**WREN:** "Giữ lấy tảng đá của ông đi, Silas. Buộc nó vào ủng của chính ông, rồi xem ông nổi được bao lâu."

**S01_TAUNT_C** (9s) — Silas quỳ một gối, chộp cổ chân Wren giật lên và thắt lại nút dây bằng hai nhịp kéo, mắt không rời cô. Ngón tay Silas gõ hai nhịp lên khế ước nợ thuế bão cạnh hộp mực.

**SILAS:** "Bốn trăm đồng vàng. Nửa đêm đội thu nợ sẽ chiếm thuyền của cô. Tháo dây hay không cũng vậy."

**S01_TAUNT_D** (6s) — Wren khép môi, thở ra rồi nhìn mảnh đinh ba đồng vẫn nằm trên bàn, sợi dây vừa thắt lại siết trên cổ chân.

**[LỰA CHỌN 3]**
* **3A (Cầm mảnh đinh ba lên soi dưới đèn)** → `S01_INSPECT` *(đặt cờ TRIDENT_CREST_DECODED)*
* **3B (Để bà giữ chuông bước vào nói)** → `S01_PRESSURE`

### S01_CLUE_HUB · Rương ngọc trai đen · 35s

*Mở rương bằng ấn tích: Từ `S01_INSPECT`*

> Wren ấn chuôi đồng vào ổ khóa ba ngọn sóng, nắp rương bật mở: ngọc trai đen hoàng gia và tấm bảng đá khắc mười hai dòng ngày tháng, mười hai ngày tháng. Silas tái mặt, ép tay lên lớp lót áo khoác nặng trĩu rồi lao tới sập nắp rương. Wren nhớ lời mẹ: ngọc trai hoàng gia ngân theo chuông triều. Caelan bảo cô mang rương xuống đại sảnh.

**S01_CLUE_HUB_A** (8s) — Wren khép môi, ấn chuôi đồng khắc ấn tích vào ổ khóa rương và xoay một phần tư vòng. Cận nắp rương bật lên: khay nhung đầy ngọc trai đen cạnh tấm bảng đá khắc các ngày và dòng 'BLACK PEARL CARGO - LONDON'.

**S01_CLUE_HUB_C** (9s) — Silas chồm qua bàn sập nắp rương xuống; Wren rụt ngón tay lại vừa kịp. Silas tái mặt, vơ mấy viên ngọc từ khay nhét vào áo khoác cùng tờ khế ước gấp lại, rồi cài khuy đồng trên cùng.

**SILAS:** "Đó là việc của cảng. Đóng nắp lại trước khi cô hại mọi con thuyền trong vịnh."

**S01_CLUE_HUB_D** (10s) — Cận tấm bảng đá khắc mười hai dòng ngắn cạnh những viên ngọc đen trên nhung. Wren khép môi, giơ một viên ngọc đen lên sát tai; viên ngọc rung khẽ theo tiếng chuông cảng vọng xa.

**WREN (VO):** "Mười hai ngày trên bảng đá. Ngọc đen gửi sang London. Ngọc hoàng gia ngân theo chuông."

**S01_CLUE_HUB_E** (8s) — Qua vai Caelan, anh nhìn thẳng Wren khi cô rút chuôi đồng khỏi ổ khóa rương và giắt sau thắt lưng.

**CAELAN:** "Mang chiếc rương đó xuống dưới. Chuông nửa đêm điểm là cổng biển mở, và nước triều trở về."

**[LỰA CHỌN 4]**
* **4A (Xuống đại sảnh, giơ ấn tích trước cả làng)** → `S02_BRINK` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước
* **4B (Theo Caelan xuống đại sảnh khi triều rút)** → `S03`

### S03 · Đại sảnh khi triều rút · 31s

*Bước xuống đại sảnh bazan: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Khi triều xuân phân rút cạn, Wren bước xuống đại sảnh bazan lộ thiên cùng Caelan giữa dân chài cầm đèn bão; tảng đá vẫn buộc ở cổ chân cô. Giữa bệ đá có một cột đồng xanh gãy ngọn cạnh chiếc chuông triều lớn, và bia tân nương đã đục sẵn tên cô. Silas giơ đèn tuyên bố cô là cô dâu của cảng năm nay.

**S03_A** (7s) — Đại sảnh bazan lúc triều rút: Wren và Caelan bước giữa dân chài cầm đèn, ngư dân vác tảng đá và rương theo sau; giữa bệ đá có cột đồng xanh, chuông triều và rãnh đen ánh xanh.

**S03_B** (8s) — Cận mặt đá bazan đen có những vết đục mới còn trắng, cạnh chiếc chuông đồng. Wren khép môi, đứng thẳng lưng trước bệ đá.

**WREN (VO):** "Tên tôi đã được đục sẵn vào bia tân nương. Họ quyết định xong từ trước khi tôi kịp trả lời."

**S03_C** (9s) — Silas đứng trên bậc đá cao, giơ đèn bão về phía Wren trước mặt dân chài. Dân chài đồng loạt giơ đèn bão lên đáp lời, ánh vàng chạy dọc hàng cột bazan.

**SILAS:** "Hãy nhìn tân nương của cảng ta! Cô ấy xuống Cung Biển, để Porthkerris ra khơi yên ổn thêm một năm."

**S03_D** (7s) — Cận các ngón tay Wren khép chặt quanh mảnh đinh ba đồng gãy giắt sau đai da bên hông.

**[LỰA CHỌN 5]**
* **5A (Giữ im lặng, nghe Silas đưa điều kiện cuối)** → `S03_TERMS`
* **5B (Quỳ xuống cạo lớp muối trên cột đồng xanh)** → `S03_SALT` *(đặt cờ TRIDENT_CREST_DECODED · khi CHƯA có cờ TRIDENT_CREST_DECODED (1A / 3A / 5B / 6B / 8B))*
* **5C (Giơ ấn tích Nhà Morveth trước cả làng)** → `S02_BRINK` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước

### S01_PRESSURE · Tiếng chuông nửa đêm · 24s

*Sức ép từ bà giữ chuông: Từ `S01_TAUNT`*

> Bà giữ chuông Morwenna bước vào hầm đá, báo nửa đêm bà sẽ đánh chuông triều và sau đó đội thu nợ chiếm thuyền của Wren. Bà đẩy mảnh đinh ba đồng về phía cô và khuyên cô đọc mảnh đồng trước khi đọc khế ước; Wren cầm mảnh đồng lên, giắt ra sau thắt lưng.

**S01_PRESSURE_A** (6s) — Morwenna đẩy cánh cửa gỗ nặng bước vào, cả căn hầm lặng đi.

**S01_PRESSURE_B** (10s) — Morwenna chỉnh lại ghim áo choàng bằng đồng, chưa nhìn về phía Wren. Morwenna ngước đôi mắt hổ phách nhìn thẳng vào Wren, không chớp.

**MORWENNA:** "Nửa đêm tôi đánh chuông triều. Rồi đội thu nợ chiếm thuyền của cô. Tôi không bán lòng thương hại."

**S01_PRESSURE_D** (8s) — Morwenna đẩy nhẹ mảnh đinh ba đồng thêm một tấc về phía tay Wren. Wren khép môi, nhấc mảnh đinh ba đồng khỏi mặt bàn và giắt nó ra sau đai da bên hông.

**MORWENNA:** "Đọc mảnh đồng trước khi đọc khế ước."

**[LỰA CHỌN 6]**
* **6A (Bước xuống đại sảnh bazan ngay)** → `S03`
* **6B (Dành một khắc cạo muối đọc mảnh đồng)** → `S01_INSPECT` *(đặt cờ TRIDENT_CREST_DECODED)*

### S02_BRINK · Huyết thống Người Thừa Kế · 35s

*Giơ ấn tích Nhà Morveth: Từ `S01_CLUE_HUB`, `S03`, `S03_SALT`, `S03_TERMS`, `S03_TERMS_RETURN`*

> Wren cầm cao mảnh đinh ba, bước giữa dân chài tới chuông triều và cột đồng xanh, tuyên bố huyết thống Nhà Morveth và đòi quyền phán xét của đại sảnh. Dân chài lặng đi; Silas cố giật mảnh đồng khỏi tay cô nhưng hụt, rồi ra hiệu cho hai người đánh cá tiến tới; Morwenna, bà giữ chuông, đập móc sắt vào khung chuông một tiếng khô, chưa phải tiếng chuông nửa đêm, nói bà giữ chiếc chuông này và sẽ đánh nó sớm nếu ông ta tiến thêm, và họ khựng lại.

**S02_BRINK_A** (7s) — Máy theo Wren giơ cao mảnh đinh ba đã cạo muối qua dân chài tới chuông triều và cột đồng xanh; ngư dân vác đá và rương theo sau, nước mỏng loang tới rãnh đen. Cận đỉnh gãy lởm chởm của cột đồng xanh, ba ngọn sóng khắc mờ dưới lớp muối; chuông triều ngân khẽ, vết gãy rung một nhịp.

**S02_BRINK_B** (10s) — Wren giơ cao mảnh đinh ba đồng cạnh chiếc chuông lớn, sau lưng là chiếc ghế đá giám sát thấp dưới chân bệ, giọng vang rõ. Dân chài hạ thấp đèn bão, nhìn trân trân vào mảnh đồng, xì xào.

**WREN:** "Nhà Morveth, huyết thống Người Thừa Kế. Nhân danh ấn tích này, tôi đòi đại sảnh phán xét đêm nay."

**S02_BRINK_C** (9s) — Silas cười lớn, quay sang đám chủ thuyền tìm sự hưởng ứng. Silas bên trái vồ lấy mảnh đồng trong nắm tay Wren bên phải; cô giật nó ra khỏi tầm với của ông ta.

**SILAS:** "Đồng vụn! Vua Biển cần một cô dâu, không cần chuyện cổ tích cũ của dân chài!"

**S02_BRINK_D** (9s) — Morwenna đập móc sắt vào khung chuông, một tiếng khô vang lên mà chuông không ngân; sau vai bà là bảng đá xám chép 'SILAS PORTH, ALDERMAN'; bà nhìn thẳng Silas ngoài khung. Hai người đánh cá cầm đèn bão khựng lại giữa bước tiến về phía Wren, Silas đứng sau lưng họ nghiến hàm, nụ cười đã tắt.

**MORWENNA:** "Tôi giữ chiếc chuông này, Silas. Tiến thêm một bước, đêm nay tôi sẽ đánh nó sớm."

**[LỰA CHỌN 7]**
* **7A (Nghe sự thật về vịnh)** → `S02` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước
* **7B (Mở rương ngọc trai trước chuông triều ngay)** → `S04_BROADCAST` *(cần cờ PEARL_MANIFEST_FOUND: đi 2A)* · khi bị khóa: Cần mở rương ngọc trai lậu của Silas trước
* **7C (Lùi bước: để Caelan xóa nợ rồi rời cảng Porthkerris)** → `END_BITTERSWEET`

### S03_TERMS · Dấu tay phải tự nguyện · 25s

*Sau lời tuyên bố: Từ `S03`*

> Silas chắn lối lên bậc đá, chìa khế ước và hộp mực, đòi dấu tay tự nguyện của Wren. Ông ta nắm cổ tay cô kéo về phía hộp mực rồi buông, vì không thể ấn thay trước mắt cả đại sảnh. Morwenna bảo cô xem ai thu khế ước trước khi quyết định ký. Nước biển đầu tiên bắt đầu rỉ vào sàn bazan.

**S03_TERMS_A** (10s) — Silas chìa khế ước và hộp mực, thân hình chắn lối lên bậc đá. Silas bên trái chộp cổ tay Wren bên phải kéo về phía hộp mực, rồi bất ngờ buông ra, giơ hai lòng bàn tay lên.

**SILAS:** "Chính tay cô, và phải tự nguyện. Tôi không thể ấn thay cô, không phải trước mắt cả đại sảnh."

**S03_TERMS_B** (8s) — Morwenna đứng cạnh chiếc chuông triều lớn, dừng lại nửa nhịp mà không ngoảnh đầu.

**MORWENNA:** "Xem ai thu khế ước đó, Wren. Rồi hãy quyết định mình ký vào gì."

**S03_TERMS_C** (7s) — Tờ khế ước nằm giữa hai người; ngón cái Wren dừng cách hộp mực một tấc. Cận một lớp nước biển mỏng loang qua nền bazan ướt về phía mũi ủng của Wren: con nước đầu tiên đã vào sảnh.

**[LỰA CHỌN 8]**
* **8A (Điểm chỉ ngay, trước khi nửa đêm lấy mất thuyền của mẹ)** → `END_KARMA` *(khi CHƯA có cờ TRIDENT_CREST_DECODED (1A / 3A / 5B / 6B / 8B))*
* **8B (Câu giờ: quỳ cạo muối trên cột đồng xanh)** → `S03_SALT` *(đặt cờ TRIDENT_CREST_DECODED · khi CHƯA có cờ TRIDENT_CREST_DECODED (1A / 3A / 5B / 6B / 8B))*
* **8C (Giơ ấn tích Nhà Morveth trước cả đại sảnh)** → `S02_BRINK` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước
* **8D (Điểm chỉ, giấu mảnh đinh ba sau thắt lưng)** → `END_UNDERTOW` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc ấn tích Nhà Morveth trước

### S03_SALT · Nửa còn lại của cây đinh ba · 31s

*Cạo muối cột đồng xanh: Từ `S03`, `S03_TERMS`*

> Wren quỳ cạo lớp muối trên cột đồng xanh giữa bệ đá rồi cạo nốt chuôi mảnh đinh ba: cả hai đều khắc ba ngọn sóng và đầu gãy của chúng khớp nhau. Cô nói to điều mình thấy: hai nửa của cùng một cây đinh ba. Silas lao tới ngăn, Caelan đặt bàn tay lên ngực ông ta và bảo để cô đọc.

**S03_SALT_A** (7s) — Wren khép môi, quỳ bên bệ đá, dùng dao lặn cạo lớp muối trắng khỏi cột đồng xanh; ba ngọn sóng khắc dần lộ ra. Cận mũi dao cạo nốt lớp muối cuối cùng khỏi chuôi mảnh đinh ba, ba ngọn sóng khắc sáng lên cùng dòng chữ 'HOUSE MORVETH - TIDE HEIR'.

**S03_SALT_B** (9s) — Silas sải bước từ bậc đá cao xuống, đèn bão lắc dữ dội trong tay, dân chài tản ra nhường lối. Caelan bên trái đặt một bàn tay lên ngực Silas bên phải, chặn ông ta đứng khựng lại.

**SILAS:** "Tránh xa cái cột đó ra, Wren! Nó đã giữ các tân nương của cảng này hai trăm năm!"

**S03_SALT_C** (5s) — Caelan bình thản nhìn Silas, bàn tay vẫn giơ lên giữa hai người.

**CAELAN:** "Để cô ấy đọc, trưởng làng."

**S03_SALT_D** (10s) — Wren quỳ giữ mảnh đinh ba đã cạo muối trong hai tay, mắt chuyển từ chuôi gãy của nó lên đỉnh gãy của cột và nói thành tiếng. Cận phần chuôi gãy lởm chởm của mảnh đinh ba đặt cạnh đầu cột gãy: hai mép vỡ ăn khớp nhau.

**WREN:** "Ba ngọn sóng trên cột, ba ngọn sóng trên mảnh đồng. Nhà Morveth, hai nửa của cùng một cây đinh ba."

**[LỰA CHỌN 9]**
* **9A (Giơ ấn tích Nhà Morveth trước cả làng)** → `S02_BRINK` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước
* **9B (Đối mặt Silas khi ông ta chìa khế ước lần nữa)** → `S03_TERMS_RETURN`

### S02 · Lời dối hai mươi năm · 41s

*Morwenna lên tiếng: Từ `S02_BRINK`*

> Morwenna nói chiếc chuông triều chưa từng ngân vì một tân nương nào. Caelan nói Silas đã ném mười hai người phụ nữ xuống biển, anh vớt được mười một người còn sống, còn mẹ Wren là người thứ mười hai, anh đến muộn. Wren hiểu bàn tay Silas đã ấn mẹ cô xuống khi biển đưa tay đỡ; Caelan nói chỉ huyết thống Morveth mới được phán xét đất liền. Dân chài lần lượt hạ đèn, Morwenna buông dây chuông: Silas đứng một mình, hết đường lui.

**S02_A** (7s) — Morwenna đứng cạnh chiếc chuông triều lớn, một tay đặt lên dây chuông mòn bóng, nói với cả đại sảnh.

**MORWENNA:** "Hai mươi năm tôi giữ chiếc chuông này. Nó chưa từng ngân lên vì một tân nương nào."

**S02_B** (6s) — Silas chết sửng trên bậc đá, ngọn lửa trong chiếc đèn bão run lên trong tay.

**S02_C** (10s) — Caelan nhìn thẳng vào Wren, lần đầu bỏ vẻ lạnh lùng của bậc quân vương. Wren khép môi, mắt long lanh nhưng không để nước mắt rơi.

**CAELAN:** "Mười hai phụ nữ bị ném xuống biển. Tôi cứu mười một. Mẹ cô là người thứ mười hai. Tôi đến muộn."

**S02_D** (6s) — Wren nói thấp, nhìn thẳng Silas ngoài khung, mắt long lanh, bàn tay siết lại bên hông.

**WREN:** "Biển đã đưa tay đỡ mẹ tôi. Bàn tay Silas đã ấn bà xuống."

**S02_E** (5s) — Caelan lùi nửa bước khỏi bệ chuông, nhường hẳn bệ đá cho Wren.

**CAELAN:** "Chỉ huyết thống Morveth mới được phán xét đất liền. Tôi thì không."

**S02_F** (7s) — Dân chài lần lượt hạ đèn bão xuống và lùi lại, vòng sáng thu hẹp; Silas đứng một mình trên bậc đá cao, ngọn đèn run trong tay. Morwenna buông dây chuông, sợi dây mòn bóng rơi chùng rồi bà khoanh tay, nhìn thẳng Silas.

**[LỰA CHỌN 10]**
* **10A (Mở rương ngọc trai trước chuông triều)** → `S04_BROADCAST` *(cần cờ PEARL_MANIFEST_FOUND: đi 2A)* · khi bị khóa: Cần mở rương ngọc trai lậu của Silas trước
* **10B (Cho Silas lối thoát: thú tội và giao nộp kho bến)** → `END_REDEEM` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước
* **10C (Để Caelan xóa nợ rồi rời cảng Porthkerris)** → `END_BITTERSWEET`

### S04_BROADCAST · Ngọc trai ngân theo chuông · 49s

*Công khai rương ngọc trai lậu: Từ `S02_BRINK`, `S02`*

> Wren đặt rương ngọc trai mở nắp trước chuông triều rồi gõ mũi đinh ba vào miệng chuông: ngọc trai hoàng gia trong rương rung lên. Cô bảo Silas mở áo khoác; hàng loạt viên ngọc đen lăn ra từ gấu áo ông ta, ông ta quỳ xuống chộp theo trước mắt cả làng rồi gào rằng ngọc trên rạn muốn bán thì bán, cắn thử một viên để chứng minh: viên ngọc ngân lên, vỡ vụn trong miệng và làm rách môi ông ta. Vòng đèn bão khép lại quanh Silas. Trước đó Wren đã nói thẳng động cơ: cô dâu nào cũng giữ cổng biển đóng, và lúc ấy thuyền của Silas vét rạn của Vua bán ngọc sang London.

**S04_BROADCAST_A** (8s) — Wren đặt rương đồng mở nắp xuống bậc đá trước chiếc chuông triều, dân chài dồn lại xem. Wren khép môi, gõ một mũi đinh ba đồng vào miệng chuông; chuông ngân lên một nốt trầm. Cận khay nhung: những viên ngọc đen rung bần bật, va vào nhau theo nốt chuông.

**S04_BROADCAST_A2** (10s) — Wren giơ cao tấm bảng đá khắc mười hai dòng bên chiếc rương mở, nhìn thẳng Silas đang đứng cứng bên phải khung. Cận tấm bảng đá mười hai vạch cạnh hàng ngọc đen, mỗi vạch có một viên ngọc xếp bên dưới.

**WREN:** "Cô dâu nào cũng giữ cổng biển đóng. Lúc ấy thuyền ông vét rạn của Vua bán sang London."

**S04_BROADCAST_B** (7s) — Qua vai Wren, cô cầm mảnh đinh ba hạ thấp bên hông, nhìn thẳng Silas đang đứng cứng, tay ép lên hàng khuy.

**WREN:** "Ngọc trai hoàng gia sẽ đáp lại chuông hoàng gia. Mở áo khoác ra, Silas."

**S04_BROADCAST_C** (8s) — Nắm tay Silas rung lên và nóng rực; ông ta giật mình làm rơi một viên ngọc đen, gấu áo khoác giật khẽ có tiếng lách cách trong lớp lót, mồ hôi chảy. Cận những viên ngọc đen lăn ra từ gấu áo, rơi lách cách xuống nền bazan ướt, ngày một nhiều. Silas quỳ rạp xuống nền đá ướt, chộp theo từng viên ngọc lăn đi giữa ánh đèn bão và những ánh mắt dân chài.

**S04_BROADCAST_D** (9s) — Silas quỳ trên đất, một nắm ngọc đen trong tay, nước bọt bắn ra khi gào lên với dân chài. Silas cắn một viên ngọc đen để chứng minh là ngọc của mình; viên ngọc ngân lên rồi vỡ vụn thành bột đen trong kẽ răng, máu rỉ xuống môi ông ta.

**SILAS:** "Của tôi! Ngọc trên rạn này, tôi muốn bán thì bán!"

**S04_BROADCAST_E** (7s) — Dân chài lặng lẽ khép vòng đèn bão quanh Silas đang quỳ bên đống ngọc; Caelan đứng một mình bên cột đồng xanh, ánh mắt tìm Wren.

**[LỰA CHỌN 11]**
* **11A (Giơ mũi đinh ba, đòi đại sảnh phán xét)** → `S06_BOSS_SHOWDOWN`
* **11B (Bỏ mặc vòng đèn: để Caelan xóa nợ, đưa thuyền rời cảng trước nửa đêm)** → `S04_WALKAWAY`

### S03_TERMS_RETURN · Khế ước vẫn chờ · 14s

*Silas chìa khế ước lần nữa: Từ `S03_SALT`*

> Wren vừa cạo xong cột đồng xanh thì Silas chìa khế ước và hộp mực ra lần nữa, miệng gượng cười, tay không còn vững. Một lớp nước biển mỏng đã loang tới chân bậc đá. Cô nhận ra: người ta không run vì một mảnh sắt vụn.

**S03_TERMS_RETURN_A** (8s) — Silas chìa khế ước và hộp mực lần nữa với nụ cười gượng, tay không còn vững; Wren nửa quay về phía ông ta, sau lưng là cột đồng xanh còn vệt cạo sáng.

**SILAS:** "Mấy nét xước đẹp đấy. Nửa đêm chuông vẫn điểm, và khế ước vẫn cần dấu tay của cô."

**S03_TERMS_RETURN_B** (6s) — Wren nói thấp, nhìn xuống bàn tay run run của Silas đang cầm khế ước, ánh đèn bão hắt lên mặt cô.

**WREN:** "Ông thu nợ của biển rồi bỏ túi, Silas. Tay ông đang run."

**[LỰA CHỌN 12]**
* **12A (Giơ ấn tích Nhà Morveth trước cả đại sảnh)** → `S02_BRINK` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước
* **12B (Điểm chỉ, giấu mảnh đinh ba sau thắt lưng)** → `END_UNDERTOW` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc ấn tích Nhà Morveth trước

### S06_BOSS_SHOWDOWN · Một hơi thở dưới hố triều · 61s

*Đòi đại sảnh phán xét: Từ `S04_BROADCAST`, `S04_WALKAWAY`*

> Wren giơ mũi đinh ba lên đòi phán xét; Silas giật nó khỏi tay cô và ném xuống hố triều đen đúng lúc Morwenna điểm tiếng chuông nửa đêm; cổng biển gầm lên, nước triều ập vào đại sảnh. Caelan nói hố triều chỉ trả lại cho tay họ Morveth, vớt nó lên thì cột đồng sẽ đáp lời, còn anh sẽ giữ cô. Anh gỡ nút dây của Silas khỏi cổ chân cô rồi móc tay vào thắt lưng cô. Silas trượt chân tới mép hố triều, bám vào cột đồng xanh và kêu cứu: Wren chỉ còn một hơi thở để chọn.

**S06_BOSS_SHOWDOWN_A0** (7s) — Cận đỉnh gãy lởm chởm của cột đồng xanh với ba ngọn sóng khắc mờ lấp lánh qua lớp muối mỏng; chuông triều ngân khẽ, vết gãy rung một nhịp. Wren đứng cạnh cột đồng xanh giơ cao mũi đinh ba đồng, mép gãy của nó hướng xuống đúng đỉnh gãy của cột.

**S06_BOSS_SHOWDOWN_A** (8s) — Wren giơ cao mũi đinh ba đồng; Silas chồm tới giật phăng nó khỏi tay cô. Silas ném mũi đinh ba qua vai vào hố triều đen cạnh bệ đá; dân chài đứng khựng lại sau lưng ông ta. Cận mũi đinh ba lật vòng trong làn nước đen phát sáng xanh lam rồi chìm dần.

**S06_BOSS_SHOWDOWN_A2** (7s) — Morwenna giật dây chuông; tiếng chuông triều đầu tiên của nửa đêm ngân lên trầm nặng, chiếc chuông rung bần bật. Cổng biển gầm lên; một lớp nước biển ập qua nền bazan, dân chài lùi lại.

**S06_BOSS_SHOWDOWN_B** (11s) — Caelan bên trái bước tới bên Wren ở mép hố triều, đưa hai bàn tay mở ra về phía cô; nước xoáy quanh ủng hai người. Wren khép môi, nhìn từ hố triều phát sáng sang Caelan, ánh xanh lam chập chờn trên mặt cô.

**CAELAN:** "Hố triều chỉ trả lại cho bàn tay họ Morveth. Vớt nó lên, cột đồng sẽ đáp lời. Tôi sẽ giữ cô."

**S06_BOSS_SHOWDOWN_C** (7s) — Caelan quỳ xuống, đầu ngón tay anh gỡ từng vòng nút dây gai của Silas khỏi cổ chân Wren; sợi dây rơi chùng xuống nền ướt, tảng đá granite nằm lại ở đầu kia. Wren quỳ sát mép hố triều, Caelan hai tay móc chặt vào thắt lưng da sau lưng cô để giữ.

**S06_BOSS_SHOWDOWN_D** (8s) — Nước biển ập qua đại sảnh bazan, dân chài bỏ chạy lên bậc cao; Silas trượt chân, văng về phía mép hố triều. Cận hai bàn tay Silas bấu chặt cột đồng xanh, nước đen cuộn quanh ủng, mặt méo xệch vì sợ. Caelan chống hai ủng thật rộng trước sức nước, hàm nghiến chặt, mắt liếc từ Silas sang Wren.

**S06_BOSS_SHOWDOWN_E** (5s) — Silas bám cột đồng xanh, há miệng gào về phía Wren ngoài khung, nước đen cuộn quanh thắt lưng.

**SILAS:** "Wren! Biển đang kéo tôi đi! Kéo tôi lên!"

**S06_BOSS_SHOWDOWN_F** (8s) — Wren khép môi, hít một hơi thật sâu qua mũi, mắt khóa vào hố triều phát sáng; nước xoáy tới đầu gối cô.

**WREN (VO):** "Một hơi thở. Mảnh đồng chứng minh tất cả, hay kẻ đã buộc đá vào chân tôi."

**[LỰA CHỌN 13]**
* **13A (Thò tay xuống hố triều lấy mũi đinh ba, để Caelan giữ)** → `END_TRUE_SUPREME`
* **13B (Chìa tay cứu Silas trước, mặc mảnh đinh ba chìm)** → `END_REDEEM` *(cần cờ TRIDENT_CREST_DECODED: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần cạo lớp muối và đọc ấn tích trên mảnh đinh ba trước

### S04_WALKAWAY · Vòng đèn không có lời gọi tên · 16s

*Bỏ mặc vòng đèn: Từ `S04_BROADCAST`*

> Wren quay nghiêng khỏi vòng đèn bão: cô im lặng thì không ai giữ nổi Silas. Dân chài hạ đèn từng ngọn, Silas đứng dậy giữa đống ngọc, cài lại khuy áo khoác và nhìn theo cô. Wren có thể bước ra khỏi cảng với Caelan, hoặc quay lại gọi tên ông ta.

**S04_WALKAWAY_A** (9s) — Wren khoác túi lặn, quay nghiêng khỏi vòng đèn, mặt ba phần tư hướng máy, mắt không nhìn Silas. Dân chài hạ đèn bão từng ngọn xuống, Silas rời vòng đèn giữa đống ngọc vương vãi, Caelan đứng riêng nhìn theo Wren.

**WREN:** "Tôi im lặng thì không ai giữ được hắn. Tôi xong rồi."

**S04_WALKAWAY_B** (7s) — Silas, vệt máu mảnh trên môi rách, đứng dậy chậm rãi giữa những ngọn đèn đã hạ, cài lại khuy đồng trên cùng của chiếc áo khoác than, mắt nhìn theo Wren ngoài khung.

**[LỰA CHỌN 14]**
* **14A (Rời cảng cùng Caelan, để mặc Silas)** → `END_BITTERSWEET`
* **14B (Quay lại: gọi tên Silas, đòi đại sảnh phán xét)** → `S06_BOSS_SHOWDOWN`

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Căng buồm lúc bình minh *(Bittersweet)*

Wren đặt mảnh đinh ba của mẹ vào tay Caelan để rời đi nhẹ gánh. Caelan đóng ấn bạc xóa nợ lên khế ước và không đòi một tháng nào đổi lại. Wren giữ được con thuyền và rời Cornwall, nhưng cô bỏ lại Caelan một mình bên chiếc cột không đầu, và phía sau Silas vẫn bình yên, đã bắt đầu đo áo tân nương cho mùa xuân tới.

**END_BITTERSWEET_A** (6s) — Wren khép môi đặt mảnh đinh ba đồng đã cạo muối vào đôi bàn tay mở của Caelan; anh khép ngón tay lại quanh nó, không nói một lời.

**END_BITTERSWEET_B** (9s) — Caelan đóng ấn bạc tròn xóa nợ lên tờ khế ước da dê. Caelan bên trái trao tờ khế ước đã xóa nợ cho Wren bên phải; cô đã khoác túi đồ nghề lên vai.

**CAELAN:** "Khoản nợ đã được xóa, và tôi không đòi một tháng nào đổi lại. Thuận buồm xuôi gió, Wren."

**END_BITTERSWEET_C** (7s) — Caelan đứng một mình bên chiếc cột đồng xanh không đầu, hai tay nâng mảnh đinh ba; vài người dân chài ở hàng cột xa quay đèn bỏ đi.

**END_BITTERSWEET_D** (10s) — Wren khép môi, đeo túi đồ nghề, bước lên bậc đá ra cảng. Xa phía dưới, Silas mỉm cười giơ chiếc áo lanh kem lễ tế áp lên vai một cô gái vá lưới trong khăn choàng tối, ba người đánh cá đứng xem.

**WREN (VO):** "Thuyền của mẹ vẫn neo yên trong cảng. Sau lưng tôi, Silas đã bắt đầu đo áo cho cô dâu mùa xuân tới."

*Sau kết cục: Chơi lại từ đầu → `S01` · [⏪ Tìm lại bằng chứng còn thiếu] Về rương ngọc trai lậu → `S01_CLUE_HUB`*

#### END_KARMA · BAD ENDING (KARMA) – Dòng cuối của khế ước *(Karma)*

Wren điểm chỉ ngay trước khi nửa đêm lấy mất thuyền của mẹ, khi chưa cạo muối mảnh đinh ba. Silas cất khế ước, đọc to dòng chữ nhỏ cuối trang: nợ của cô dâu ở lại với thuyền; rồi giật mảnh đồng khỏi thắt lưng cô và ném nó qua vòm cổng biển. Caelan nói dấu tay là một lời thề mà anh không gỡ được trước mùa xuân. Cô đứng nhìn gợn sóng nơi mảnh đồng của mẹ chìm xuống: mất bằng chứng, đội thu nợ vẫn lấy thuyền lúc bình minh, và là cô dâu cho tới mùa xuân.

**END_KARMA_A** (6s) — Cận ngón cái in mực đỏ lên ô dấu tay của khế ước nợ thuế bão; ngay bên dưới là dòng chữ nhỏ chi chít chưa ai đọc. Silas gấp tờ khế ước đã điểm chỉ nhét vào áo khoác, nụ cười đắc thắng.

**END_KARMA_B** (9s) — Silas ngoảnh nhìn Wren, giọng ngọt như đường. Silas giật mảnh đinh ba đồng khỏi thắt lưng Wren rồi ném nó qua vòm cổng biển.

**SILAS:** "Dòng cuối, cô bé: nợ của cô dâu ở lại với thuyền. Cảm ơn vì mảnh đồng."

**END_KARMA_C** (7s) — Caelan đứng cứng bên vòm cổng biển, hai nắm tay siết chặt, vết sẹo bạc ở thái dương ánh lên trong đèn.

**CAELAN:** "Dấu tay là một lời thề, Wren. Tôi không thể gỡ nó trước mùa xuân."

**END_KARMA_D** (10s) — Wren khép môi đứng bên vòm cổng biển, nhìn gợn sóng loang rộng nơi có thứ gì vừa chìm; ánh xanh lam đầu tiên của con nước hắt lên mặt cô.

**WREN (VO):** "Tôi điểm chỉ vì thuyền của mẹ. Dòng cuối lấy mất mảnh đồng, và đội thu nợ vẫn lấy nốt thuyền."

*Sau kết cục: ⏪ Quay lại cạo lớp muối trên mảnh đinh ba → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_UNDERTOW · SPECIAL ENDING – Cô dâu giấu mũi đinh ba *(Kết phụ)*

Wren điểm chỉ vào khế ước nhưng giấu mảnh đinh ba sau thắt lưng. Silas tưởng đã mua được một cô dâu; Caelan nói dấu tay của cô đã giết lời hứa xóa nợ của anh, nhưng cô vẫn không phải tù nhân mà là Người Thừa Kế, và anh cho cô một tháng dưới biển để hiểu đại sảnh trước khi phán xét. Đội thu nợ sẽ lấy con thuyền của mẹ cô vào bình minh. Hai người bước ra cổng biển khi nước triều trở lại.

**END_UNDERTOW_A** (7s) — Cận ngón cái Wren ấn xuống ô dấu tay, in một dấu mực đỏ lên khế ước. Wren khép môi, tay kia kéo vạt áo bodice xanh thẫm phủ lên mảnh đinh ba đồng giắt sau thắt lưng, mắt lạnh như đá.

**END_UNDERTOW_B** (8s) — Silas cuộn tờ khế ước đã điểm chỉ, mỉm cười như vừa mua được cả bến cảng.

**SILAS:** "Cuối cùng cũng tự nguyện. Sắp nửa đêm rồi, cô bé. Hãy cư xử cho phải phép với vua của cô."

**END_UNDERTOW_C** (10s) — Caelan cúi đầu nói thấp, chỉ đủ cho Wren nghe, ánh mắt không rời cô. Wren khép môi, không ngoảnh lại nhìn Silas, mắt hướng về cổng biển phía trước.

**CAELAN:** "Lời hứa của tôi chết dưới dấu tay cô. Hãy xuống biển một tháng, Người Thừa Kế. Học đại sảnh trước."

**END_UNDERTOW_D** (11s) — Wren bên trái và Caelan bên phải sánh bước xuống cổng biển khi con nước xanh lam đầu tiên tràn quanh ủng; dân chài đứng lặng trên bậc đá phía sau. Cận mảnh đinh ba đồng giắt sau thắt lưng da, ánh xanh lam nhấp nháy dọc các ngạnh khi nước triều liếm tới gần.

**WREN (VO):** "Silas tưởng đã mua được một cô dâu. Ông ta không hề thấy mảnh đồng theo tôi ra đi sau thắt lưng."

*Sau kết cục: Quay lại: giơ ấn tích Nhà Morveth trước cả làng → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Cái cột không đầu *(Redemption)*

Wren chìa tay kéo Silas đứng dậy. Ông ta thú nhận đã nói dối về các cô dâu trước dân chài và trao chùm chìa khóa kho bến cho Morwenna và gạch khoản nợ của Wren khỏi sổ, hứa ra trước tòa đại hình. Morwenna nói cảng cần một người giám sát biết đọc trước khi ký và mời Wren ngồi vào ghế giám sát. Wren không ghép lại cây đinh ba đêm đó: cái cột đồng xanh vẫn không có đầu.

**END_REDEEM_A** (7s) — Wren bên trái chìa bàn tay mở ra cho Silas đang quỳ gục bên phải trên nền bazan ướt; ông ta nhìn trân trân vào bàn tay ấy. Wren nắm tay kéo Silas đứng dậy cạnh chuông đồng, dân chài đứng nhìn lặng lẽ.

**END_REDEEM_B** (10s) — Silas đứng cúi đầu cạnh chuông đồng, bàn tay run rẩy chìa chùm chìa khóa sắt nặng về phía Morwenna ngoài khung, dân chài đứng nhìn.

**SILAS:** "Tôi nói dối về các cô dâu. Lần nào cũng vậy. Chìa khóa kho bến về tay Morwenna, nợ Wren bị gạch."

**END_REDEEM_C** (9s) — Morwenna cầm chùm chìa khóa, đưa tay mời Wren ngồi vào ghế đá giám sát cạnh bệ chuông.

**MORWENNA:** "Lần đầu ông nói một lời sạch sẽ trên bờ biển này. Cảng cần một người giám sát biết đọc trước khi ký."

**END_REDEEM_D** (11s) — Wren khép môi, đặt lòng bàn tay lên đỉnh gãy của cột đồng xanh, trên đó không có mũi đinh ba nào. Dân chài lặng lẽ cầm đèn đi lên bậc đá rời đại sảnh, cột đồng xanh và chuông triều im lìm phía sau.

**WREN (VO):** "Cột vẫn không có đầu. Đinh ba phán xét thì không tha. Porthkerris phải tự học điều đó."

*Sau kết cục: [⏪ Tìm lại bằng chứng còn thiếu] Về rương ngọc trai lậu → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Chuông triều nhận cây đinh ba *(True)*

Wren thọc tay tới vai xuống hố triều, vớt lên mũi đinh ba và ấn khít vào đầu gãy của cột đồng xanh: hai nửa khớp nhau, ấn ba ngọn sóng hằn đỏ lên lòng bàn tay cô. Chuông triều tự ngân, con nước chậm lại rồi dừng sát chân bậc đá và rút đi, những viên ngọc cuối cùng chìm xuống đáy hố. Dân chài buộc chính sợi dây đá vào cổ chân Silas để ông ta tự kéo nó ra khỏi đại sảnh, Morwenna lau dòng phấn SILAS PORTH, ALDERMAN khỏi bảng đá của chuông. Cổng biển mở: mười một người phụ nữ cầm đèn đi lên; người thứ mười hai là mẹ Wren, không lên được. Nửa đêm ở bến, dân chài chặn đội thu nợ, khế ước tan trong nước rút và con thuyền của mẹ còn nguyên. Wren mang ngọn đèn thứ mười hai thay mẹ; ngoài cửa cảng một chiếc tàu buồm London tắt đèn, rồi một ngọn đèn nhỏ ở đuôi tàu bật lại, hướng về phía cô.

**END_TRUE_SUPREME_A** (8s) — Wren quỳ ở mép hố triều, cánh tay thọc sâu tới vai vào làn nước phát sáng, bím tóc ướt rũ xuống mặt nước; Caelan bám chặt thắt lưng cô từ phía sau. Wren bật ngược lên thở dốc, tay giơ cao mũi đinh ba đồng ướt sũng; Caelan kéo cô lùi lại bằng thắt lưng. Cận mũi đinh ba đồng ấn khít lên đỉnh cột đồng xanh gãy; hai mép vỡ ăn khớp với một tiếng ngân, ấn ba ngọn sóng đỏ rực hằn lên lòng bàn tay Wren.

**END_TRUE_SUPREME_B** (7s) — Chuông triều tự ngân; nước khựng sát chân bậc đá rồi rút ra cổng biển; Wren cầm cây đinh ba nguyên vẹn, Silas ướt sũng ngồi sụp dưới chân cột, tờ khế ước gấp trượt khỏi áo. Cận mặt nước hố triều phát sáng lặng dần, vài viên ngọc đen cuối cùng chìm chậm xuống đáy.

**END_TRUE_SUPREME_C** (9s) — Wren đứng trước bệ đá, quần áo ướt sũng, nhìn thẳng Silas đang đứng cứng, nhỏ nước giữa hai người đánh cá. Hai người đánh cá thắt dây đá quanh cổ chân Silas ở chân bậc thang; dân chài đứng hai bên cầm đèn thành lối đi.

**WREN:** "Ông buộc đá vào chân tôi, Silas. Giờ tự kéo nó ra khỏi đại sảnh này."

**END_TRUE_SUPREME_D** (7s) — Silas khom lưng kéo tảng đá granite lê qua đại sảnh về phía cổng ngoài, dân chài đứng hai bên cầm đèn, nước triều rút đằng sau ông ta. Morwenna lấy ngón cái bôi sạch dòng phấn 'SILAS PORTH, ALDERMAN' khỏi tấm bảng đá treo ở khung chuông, không nói một lời.

**END_TRUE_SUPREME_E** (10s) — Caelan bên trái khép bàn tay anh lên lòng bàn tay Wren bên phải, nơi ấn ba ngọn sóng còn đỏ rực. Từ vòm cổng biển vừa mở, một hàng phụ nữ áo lanh kem cứng muối, tóc ướt, cầm đèn vàng đi lên bậc đá chậm rãi.

**CAELAN:** "Mười một người chờ con nước này. Mẹ cô, người thứ mười hai, không lên được. Tôi không đòi tháng nào."

**END_TRUE_SUPREME_F** (7s) — Từ vòm cổng biển nhìn xuống kè lúc nửa đêm: hàng dân chài cầm đèn chặn ba người thu nợ cầm đèn lồng đỏ; sau lưng họ, thuyền gỗ nhỏ của mẹ Wren neo yên. Cận tờ khế ước nợ thuế đã rơi khỏi áo Silas, trôi trong nước rút; dấu sáp đỏ bong ra, mực đen loang thành sợi, ô dấu tay vẫn trống.

**WREN (VO):** "Con nước giữ lại khế ước. Sáng ra, đội thu nợ chỉ thấy thuyền của mẹ, không còn sổ nợ."

**END_TRUE_SUPREME_G** (12s) — Wren áo lanh ướt sũng, giơ cao ngọn đèn vàng bằng bàn tay có ấn ba ngọn sóng đỏ; mắt nhìn ra cổng biển, môi khép. Từ vòm cổng biển nhìn ra cửa cảng tối: tàu buồm hai cột thân đen đậu ngoài kè, đèn trên tàu tắt; rồi một đèn nhỏ ở đuôi tàu bật lại, hướng về đại sảnh.

**WREN (VO):** "Tôi mang ngọn đèn thứ mười hai thay mẹ. Ngoài cảng, tàu buồm London tắt đèn. Một ngọn đèn bật lại."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

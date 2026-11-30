# KỊCH BẢN PHÂN NHÁNH — GREAT-GRANDMA IS BACK: BÀ CỐ TRỞ LẠI Ở TUỔI HAI MƯƠI

> Bản kịch bản game `GM24` (`kich-ban-game/24_great_grandma_is_back`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *GREAT-GRANDMA IS BACK*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Hài sảng văn, gia tộc nuôi ngựa Texas, bà cố trẻ lại chấn chỉnh con cháu · Mỹ · Texas · Bà cố tuổi 20 chặn vụ bán đàn ngựa gốc và trang trại của chính mình

**Cơ chế:** kịch bản game GM24 · 12 cảnh, 5 kết cục, 12 lựa chọn · 2 cờ: `bible_register_read`, `true_seal_found` · 1 lượt chơi 189–453s (trung vị 319s)

**Cấu trúc:** Hôm qua bà chết ở tuổi chín mươi, hôm nay bà hai mươi và thằng chắt đang giẫm ủng lên thiệp tang của bà để bán trang trại lúc năm giờ. Ai sẽ tin cô gái này là bà cố?

> Bà Ruth Crockett, người dựng nên trang trại nuôi ngựa Texas năm 1956, qua đời hôm qua ở tuổi 90 rồi tỉnh dậy trong thân xác hai mươi tuổi, đúng lúc thằng chắt Boyd giẫm ủng lên thiệp tang của bà, úp chân dung bà vào tường và đóng dấu cao su giả lên văn bản bán trang trại lúc năm giờ. Điều lệ bà viết năm 1956 chỉ có một câu: chỉ dấu đồng của bà mới chốt được một vụ bán đất, hoặc phá được nó; mực không có giá trị gì.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `bible_register_read` | Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước |
| `true_seal_found` | Cần tìm con dấu đồng năm 1956 sau bức chân dung trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ghế của bà cố"]
    S01 --> C1{"LỰA CHỌN 1: Ghế của bà cố"}
    C1 -->|"1A · Mở Kinh Thánh gia đình, đọc trang sổ dòng họ (đặt cờ BIBLE_REGISTER_READ)"| S01_INSPECT
    C1 -->|"1B · Quát biệt danh lúc sáu tuổi của Boyd"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Dấu đồng, không bao giờ mực"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Dấu đồng, không bao giờ mực"}
    C2 -->|"2A · Lật tấm lót sau chân dung, lấy con dấu đồng thật (đặt cờ TRUE_SEAL_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Chưa lật tranh: theo Colt, anh ôm cuốn Kinh Thánh xuống sảnh"| S03
    S01_TAUNT["S01_TAUNT · Biệt danh lúc sáu tuổi"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Biệt danh lúc sáu tuổi"}
    C3 -->|"3A · Mở Kinh Thánh gia đình trên bàn (đặt cờ BIBLE_REGISTER_READ)"| S01_INSPECT
    C3 -->|"3B · Ngoảnh ra cửa khi một bà tóc bạc bước vào"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Con dấu sau bức họa"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Con dấu sau bức họa"}
    C4 -->|"4A · Xuống sảnh, vạch mặt Boyd trước đám khách (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C4 -->|"4B · Giấu con dấu vào túi, xuống xem mặt khách mua trước, Colt ôm cuốn Kinh Thánh th…"| S03
    S03["S03 · Chiếc móc đồng trống trơn"]
    S03 --> C5{"LỰA CHỌN 5: Chiếc móc đồng trống trơn"}
    C5 -->|"5A · Bước tới bàn ký, xem Boyd bày trò gì"| S03_TERMS
    C5 -->|"5B · Giật cuốn Kinh Thánh trên bàn, lật ngay trang sổ dòng họ (đặt cờ BIBLE_REGISTER_READ · khi CHƯA có cờ BIBLE_REGISTER_READ (1A / 3A / 5B / 6B / 8B))"| S03_PAGE
    C5 -->|"5C · Mở Kinh Thánh trên bàn, đọc to điều lệ cho cả sảnh nghe (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    S01_PRESSURE["S01_PRESSURE · Gia quy lúc năm giờ"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Gia quy lúc năm giờ"}
    C6 -->|"6A · Theo họ xuống sảnh luôn"| S03
    C6 -->|"6B · Chặn tay lên cuốn Kinh Thánh, đọc trước khi họ mang đi (đặt cờ BIBLE_REGISTER_READ)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Điều lệ của người sáng lập"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Điều lệ của người sáng lập"}
    C7 -->|"7A · Xem xấp hóa đơn Colt vừa đập xuống bàn (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02
    C7 -->|"7B · Dập ngay con dấu đồng 1956 xuống bàn (cần cờ TRUE_SEAL_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Thỏa hiệp: Martha gạch đàn ngựa gốc, Boyd giữ ghế và bán phần còn lại"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Dòng lăn tay làm chứng"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Dòng lăn tay làm chứng"}
    C8 -->|"8A · Lăn tay thề, nhận mười ngàn đô tiền xe (khi CHƯA có cờ BIBLE_REGISTER_READ (1A / 3A / 5B / 6B / 8B))"| END_KARMA
    C8 -->|"8B · Mở cuốn Kinh Thánh trên bàn, tìm điều lệ trước khi thề (đặt cờ BIBLE_REGISTER_READ · khi CHƯA có cờ BIBLE_REGISTER_READ (1A / 3A / 5B / 6B / 8B))"| S03_PAGE
    C8 -->|"8C · Đọc to trang sổ dòng họ trong Kinh Thánh (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C8 -->|"8D · Thỏa thuận: nhờ Martha gạch Đàn ngựa gốc theo điều lệ, để Boyd bán phần còn lại"| END_BITTERSWEET
    S03_PAGE["S03_PAGE · Giằng co cuốn Kinh Thánh"]
    S03_PAGE --> C9{"LỰA CHỌN 9: Giằng co cuốn Kinh Thánh"}
    C9 -->|"9A · Đọc to điều lệ cho cả sảnh nghe (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| S02_BRINK
    C9 -->|"9B · Thỏa thuận: nhờ Martha gạch Đàn ngựa gốc khỏi văn bản, để phần còn lại"| END_BITTERSWEET
    S02["S02 · Bốn mươi con ngựa"]
    S02 --> C10{"LỰA CHỌN 10: Bốn mươi con ngựa"}
    C10 -->|"10A · Dập con dấu đồng 1956 lên tờ giấy sạch trước mặt khách (cần cờ TRUE_SEAL_FOUND: đi 2A)"| S04_BROADCAST
    C10 -->|"10B · Rút con dấu cao su còn ướt khỏi túi Boyd, ép hắn nhận lỗi trước cả họ rồi giao… (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_REDEEM
    C10 -->|"10C · Thỏa hiệp: giữ đàn ngựa gốc, để Boyd giữ ghế và bán phần còn lại"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Mực đỏ chảy loang"]
    S04_BROADCAST --> C11{"LỰA CHỌN 11: Mực đỏ chảy loang"}
    C11 -->|"11A · Chờ Colt mang chân dung xuống, cho cả sảnh thấy mặt người sáng lập"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Bằng chứng đã rõ: ép Boyd nhận lỗi rồi giao hắn cho Colt (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_REDEEM
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Gương mặt trên bức chân dung"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Gương mặt trên bức chân dung"}
    C12 -->|"12A · Ngồi ghế sáng lập, bắt Boyd úp mặt vào tường"| END_TRUE_SUPREME
    C12 -->|"12B · Đưa Boyd đôi găng làm chuồng: sáu giờ sáng ở chuồng ngựa (cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)"| END_REDEEM
    C12 -->|"12C · Tước hết cổ phần, tên và chỗ ngồi của Boyd"| END_EMPTY_CHAIR
    END_BITTERSWEET(["BITTERSWEET ENDING · Giữ được đàn ngựa, mất cái ghế"])
    END_KARMA(["BAD ENDING (KARMA) · Bị đuổi khỏi chính trang trại"])
    END_REDEEM(["REDEMPTION ENDING · Đôi găng làm chuồng"])
    END_TRUE_SUPREME(["TRUE ENDING · Mặt úp vào tường"])
    END_EMPTY_CHAIR(["SPECIAL ENDING · Chiếc ghế quá rộng"])
```

### Tuyến nhân vật
* **Ruth:** Bà cố 90 tuổi trong thân xác 20 tuổi / Nữ chính
* **Colt:** Đứa chắt mang tiếng phá gia nhưng âm thầm nuôi đàn ngựa gốc
* **Boyd:** Đứa chắt làm chủ tịch tạm quyền, kẻ đóng dấu cao su giả để bán đất
* **Martha:** Cháu dâu trưởng giữ quỹ tín thác dòng họ, coi trọng quy củ gia tộc

**Chủ đề:** Người đổ mồ hôi dựng cơ nghiệp mới biết con dấu thật cất ở đâu, và ai xứng ngồi vào ghế

---

### S01 · Ghế của bà cố · 45s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Bà Ruth tỉnh dậy trong thân xác hai mươi tuổi, thấy thằng chắt Boyd ngả lưng trên ghế của bà, gót ủng giẫm lên chính tấm thiệp tang của bà, chân dung bà úp vào tường. Boyd đóng dấu cao su đỏ lên văn bản bán trang trại mười tám triệu đô lúc năm giờ rồi gọi bảo vệ. Ruth nói ra một bí mật chỉ bà biết về con ngựa cái Dolly và Colt chuyển phe.

**S01_A** (8s) — Từ góc thấp: gót ủng nghiến tấm thiệp tang viền đen xuống mặt bàn gỗ trong lúc bàn tay Ruth giật nó ra; gương mặt cô ở khung trên, nốt ruồi nhỏ dưới gò má trái, môi mấp máy. Nụ cười nhếch của Boyd đông cứng trên chiếc ghế sồi chạm khắc, môi khép.

**RUTH:** "Boyd, bà thay tã cho mày đấy. Giờ đứng dậy khỏi ghế của bà."

**S01_B** (9s) — Boyd, kẹp cà vạt đầu bò vàng đung đưa, đóng mạnh con dấu cao su đỏ bóng ướt xuống văn bản bán trang trại rồi nhét nó vào túi áo vest; cạnh khuỷu tay hắn có một xấp thiệp tang viền đen. Ruth đứng trước bàn, hai tay chống mặt gỗ cạnh cuốn Kinh Thánh bìa da dày đang đóng, không nao núng nhìn Boyd.

**BOYD:** "Bảo vệ! Đuổi cô ta ra. Bà cố còn chưa chôn mà năm giờ tôi bán trang trại này."

**S01_C** (7s) — Ruth khép môi, nhét tấm thiệp tang vào túi áo sơ mi rồi chạm khớp ngón tay lên khung chân dung mạ vàng đang úp mặt vào vách gỗ.

**RUTH (VO):** "Hôm qua ta chết lúc chín mươi tuổi. Hôm nay ta hai mươi, còn thằng chắt úp chân dung ta vào tường."

**S01_D** (6s) — Colt tựa vai vào kệ sách cạnh cửa sổ, khoanh tay, nhướng mày dò xét Ruth; đôi găng da nứt nẻ thò ra từ túi áo khoác của anh.

**COLT:** "Bình tĩnh, cô gái. Bảo vệ sắp tới rồi. Trừ khi cô biết điều chỉ người nhà mới biết."

**S01_E** (9s) — Ruth hạ giọng, nhìn thẳng vào Colt, nói từng chữ chậm rãi. Mặt Colt tái đi, chiếc mũ phớt tuột khỏi tay.

**RUTH:** "Cái chuông của ngựa Dolly, treo trên xà nhà kho phía đông. Con giấu nó lúc chín tuổi và chưa kể ai."

**S01_F** (6s) — Colt cầm mũ trước ngực, chiếc chuông ngựa cũ lủng lẳng ở thắt lưng, bước chắn giữa Ruth và Boyd, giọng thấp xuống.

**COLT:** "Không ai còn sống biết chuyện đó. Cháu vẫn giữ cái chuông ấy, thưa bà. Bà cần cháu làm gì?"

**[LỰA CHỌN 1]**
* **1A (Mở Kinh Thánh gia đình, đọc trang sổ dòng họ)** → `S01_INSPECT` *(đặt cờ BIBLE_REGISTER_READ)*
* **1B (Quát biệt danh lúc sáu tuổi của Boyd)** → `S01_TAUNT`

### S01_INSPECT · Dấu đồng, không bao giờ mực · 41s

*Đọc Kinh Thánh: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Ruth lật đúng trang sổ dòng họ năm 1956 bằng nét chữ của chính bà: chỉ dấu đồng của bà mới chốt hay phá được một vụ bán đất, mực không có giá trị gì. Đàn ngựa gốc cấm bán khi còn ngựa cái mang thai, đồng cỏ phía bắc phải đóng, và con dấu đồng nằm sau chân dung. Boyd sập cuốn sách lại, Colt nhận ra nét chữ.

**S01_INSPECT_A** (6s) — Máy lướt dọc mặt bàn tới tay Ruth đang mở trang sổ dòng họ trong Kinh Thánh. Cận ô ghi chú viết tay bên lề trang sổ, ngón tay lần theo nét mực nâu đã phai.

**S01_INSPECT_B** (8s) — Ruth bên trái giữ cuốn Kinh Thánh đang mở, Boyd bên phải vỗ bàn tay xuống trang sách, sập nó lại lên ngón tay cô; Ruth không chớp mắt.

**BOYD:** "Đồ cổ bỏ đi! Như bức chân dung bà già kia: úp mặt vào tường là đúng chỗ."

**S01_INSPECT_C** (10s) — Ruth khép môi, từ từ ngước mắt khỏi trang sổ nhìn về góc phòng. Chân dung khung vàng dựa úp mặt vào vách gỗ ở góc phòng cạnh cửa sổ, tấm lót gỗ tuyết tùng sau lưng nó lấp lánh bụi trong vệt nắng.

**RUTH (VO):** "Điều lệ của ta: chỉ dấu đồng mới chốt được một vụ bán đất, hoặc phá được nó. Mực không có giá trị gì. Con dấu của ta nằm sau chân dung ta."

**S01_INSPECT_D** (9s) — Colt cầm mũ trong tay, cúi đọc trang sổ trên bàn, mắt sáng lên kinh ngạc.

**COLT:** "Nét chữ của bà đây. Đàn ngựa gốc phải ở lại khi còn ngựa cái mang thai. Đồng cỏ phía bắc phải đóng. Chưa ai biết vì sao."

**S01_INSPECT_E** (8s) — Ruth khép môi, cau mày nhìn dòng chữ của chính mình, ngón tay dừng lại giữa trang giấy.

**RUTH (VO):** "Nét chữ của chính ta, vậy mà bảy mươi năm sau ta không nhớ vì sao mình đóng đồng cỏ ấy."

**[LỰA CHỌN 2]**
* **2A (Lật tấm lót sau chân dung, lấy con dấu đồng thật)** → `S01_CLUE_HUB` *(đặt cờ TRUE_SEAL_FOUND)*
* **2B (Chưa lật tranh: theo Colt, anh ôm cuốn Kinh Thánh xuống sảnh)** → `S03`

### S01_TAUNT · Biệt danh lúc sáu tuổi · 31s

*Quát thẳng mặt Boyd: Từ `S01`*

> Ruth bóc mẽ thói quen cắn kẹp cà vạt và chuyện tè dầm lên yên ngựa năm sáu tuổi của Boyd, gọi hắn là Đậu Nhỏ. Hắn tái mặt nhưng vẫn vỗ ngực rằng tên hắn nằm trên văn bản. Ruth hiểu lời nói không cản được vụ bán đất, cô cần bằng chứng.

**S01_TAUNT_A** (6s) — Ruth bước tới, búng ngón tay cái vào chiếc kẹp cà vạt hình đầu bò của Boyd. Cận vết răng cắn móp ở đầu sừng chiếc kẹp cà vạt bằng vàng.

**S01_TAUNT_B** (9s) — Ruth chống nạnh đứng trước bàn gỗ, cuốn Kinh Thánh bìa da dày nằm đóng cạnh khuỷu tay, quát thẳng mặt như bà cố dạy cháu.

**RUTH:** "Nói dối là lại cắn kẹp cà vạt hả Đậu Nhỏ? Năm sáu tuổi mày còn tè dầm lên yên ngựa của bà!"

**S01_TAUNT_C** (8s) — Boyd đập tay xuống bàn, mặt tái đi vì bị gọi trúng biệt danh. Boyd giơ tờ văn bản chuyển nhượng trang trại lên trước mặt.

**BOYD:** "Ai kể cô nghe vậy? Tên tôi nằm trên văn bản này, không phải tên cô!"

**S01_TAUNT_D** (8s) — Ruth khép môi, thở hắt ra rồi nhìn bức chân dung khung mạ vàng dựa úp mặt vào vách gỗ ở góc phòng.

**RUTH (VO):** "Mắng thằng nhóc thì sướng miệng đấy, nhưng lời nói không cản được vụ bán đất. Ta cần bằng chứng."

**[LỰA CHỌN 3]**
* **3A (Mở Kinh Thánh gia đình trên bàn)** → `S01_INSPECT` *(đặt cờ BIBLE_REGISTER_READ)*
* **3B (Ngoảnh ra cửa khi một bà tóc bạc bước vào)** → `S01_PRESSURE`

### S01_CLUE_HUB · Con dấu sau bức họa · 43s

*Lật lưng bức chân dung: Từ `S01_INSPECT`*

> Ruth lật tấm lót gỗ tuyết tùng sau chân dung, rút ra con dấu dập nổi bằng đồng năm 1956. Boyd lùi lại, bàn tay vô thức ép lên túi áo nơi giấu con dấu cao su. Ruth hỏi trong túi hắn có gì, hắn gượng cười đáp thịt bò khô rồi lao tới giật con dấu đồng. Colt chắn hắn lại: điều lệ ghi dấu đồng, mười năm trước chẳng có chuyện đổi dấu.

**S01_CLUE_HUB_A** (8s) — Ruth khép môi, rút con dấu dập nổi bằng đồng từ hốc gỗ sau khung tranh. Cận mặt khắc chữ năm 1956 trên con dấu đồng dưới nắng chiều.

**RUTH (VO):** "Bảy mươi năm nằm trong tấm lót gỗ tuyết tùng, con dấu đồng của ta vẫn nặng đầm tay."

**S01_CLUE_HUB_B** (6s) — Boyd lùi một bước, bàn tay ép chặt lên túi áo vest nơi có vật cứng nhô lên, mồ hôi rịn ở chân tóc.

**S01_CLUE_HUB_C** (9s) — Ruth giữ chặt con dấu đồng trong tay, nheo mắt nhìn xuống túi áo vest của Boyd. Mắt Boyd liếc xuống túi áo rồi vội ngẩng lên, quai hàm co giật.

**RUTH:** "Mày che túi ngay khi bà nhấc con dấu lên, Đậu Nhỏ. Trong đó có gì?"

**S01_CLUE_HUB_D** (5s) — Boyd vỗ bồm bộp lên túi áo vest, cười gượng quá to.

**BOYD:** "Thịt bò khô. Lo bữa trưa của cô đi."

**S01_CLUE_HUB_E** (7s) — Boyd lao tới định giật con dấu đồng, quai hàm nghiến chặt hoảng loạn.

**BOYD:** "Bỏ cục chặn giấy bằng đồng đó xuống! Hội đồng đổi sang dấu cao su từ mười năm trước rồi!"

**S01_CLUE_HUB_F** (8s) — Qua vai Colt bên trái, anh giơ cánh tay cứng đẩy chặn ngực Boyd, Ruth bên phải ôm chặt con dấu đồng.

**COLT:** "Mười năm trước hả anh họ? Điều lệ của bà cố ghi dấu đồng. Lùi ra. Thưa bà, mình xuống sảnh thôi."

**[LỰA CHỌN 4]**
* **4A (Xuống sảnh, vạch mặt Boyd trước đám khách)** → `S02_BRINK` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước
* **4B (Giấu con dấu vào túi, xuống xem mặt khách mua trước, Colt ôm cuốn Kinh Thánh theo sau)** → `S03`

### S03 · Chiếc móc đồng trống trơn · 31s

*Xuống sảnh: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Tại sảnh Founders' Hall, chiếc móc đồng treo chân dung người sáng lập trên lò sưởi đã bỏ trống, chỉ còn vệt bụi hình khung. Martha đứng cạnh bàn ký, cuốn Kinh Thánh nằm cạnh hộp mực. Boyd trải bản đồ đồng cỏ trước năm thương gia, tuyên bố đàn ngựa gốc bán lúc năm giờ và giới thiệu Ruth như cô em họ nhà quê; một ông già râu trắng cứ nheo mắt nhìn cô.

**S03_A** (8s) — Toàn cảnh sảnh đá vôi đông khách mua ngựa, Ruth đi bên trái cạnh Colt bên phải về phía bàn ký có hộp mực, cây bút và cuốn Kinh Thánh gia đình vừa được mang từ phòng làm việc xuống. Martha đứng cạnh bàn ký, một tay đặt lên cuốn Kinh Thánh đóng kín, ánh mắt thép lướt qua Ruth như qua một người lạ.

**RUTH (VO):** "Martha Mae. Chính ta dạy nó sổ sách, vậy mà giờ nó nhìn xuyên qua ta."

**S03_B** (9s) — Cận chiếc móc đồng trống trơn trên bệ lò sưởi đá vôi, vệt bụi hình khung tranh bên dưới; bên cạnh là sợi dây thòng lọng da thô treo trên chốt sắt. Ruth khép môi, khoanh tay trước ngực, nhìn về bàn ký kết.

**RUTH (VO):** "Nó gỡ chân dung của ta khỏi lò sưởi đá vôi, để trơ cái móc đồng. Đồ Đậu Nhỏ bất hiếu."

**S03_C** (9s) — Boyd trải bản đồ đồng cỏ lên bàn dài, một mảnh ghi ĐỒNG CỎ PHÍA BẮC ĐÓNG, cười nói với nhóm thương gia. Một ông già thương gia râu trắng, mũ Stetson xám, nheo mắt nhìn Ruth, ngón cái xoa vành da sờn quanh mũ như thể nhận ra điều gì.

**BOYD:** "Thưa quý vị, đàn ngựa gốc sẽ bán lúc năm giờ. Và đây là cô em họ ở Lubbock."

**S03_D** (5s) — Cận chiếc đồng hồ đồng trên bệ lò sưởi đá vôi, kim chỉ bốn giờ hai mươi phút, kim giây chạy. Ruth dậm gót ủng xuống sàn đá, hai bàn tay nắm chặt.

**[LỰA CHỌN 5]**
* **5A (Bước tới bàn ký, xem Boyd bày trò gì)** → `S03_TERMS`
* **5B (Giật cuốn Kinh Thánh trên bàn, lật ngay trang sổ dòng họ)** → `S03_PAGE` *(đặt cờ BIBLE_REGISTER_READ · khi CHƯA có cờ BIBLE_REGISTER_READ (1A / 3A / 5B / 6B / 8B))*
* **5C (Mở Kinh Thánh trên bàn, đọc to điều lệ cho cả sảnh nghe)** → `S02_BRINK` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước

### S01_PRESSURE · Gia quy lúc năm giờ · 31s

*Sức ép từ cháu dâu trưởng: Từ `S01_TAUNT`*

> Bà cháu dâu trưởng Martha bước vào, báo đúng năm giờ bên mua ký và nhân chứng thề trên cuốn Kinh Thánh sẽ mang xuống sảnh. Theo gia quy, điều lệ của người sáng lập đứng trên mọi chủ tịch, nên Martha đòi Ruth đưa ra một trang của nó trước năm giờ.

**S01_PRESSURE_A** (6s) — Martha đẩy cửa gỗ bước vào, dáng đi thẳng tắp, mắt dừng ở cuốn Kinh Thánh bìa da dày đang đóng trên bàn, cả phòng lập tức im lặng.

**S01_PRESSURE_B** (8s) — Martha bật nắp đồng hồ bỏ túi, kim chỉ bốn giờ hai phút, giọng đanh thép.

**MARTHA:** "Năm giờ là giờ ký. Nhân chứng sẽ thề trên cuốn Kinh Thánh này, nên tôi mang nó xuống sảnh."

**S01_PRESSURE_C** (7s) — Ruth khép môi, nheo mắt nhìn chiếc đồng hồ bỏ túi trong tay người đàn bà bạc đầu.

**RUTH (VO):** "Một người đã chết chỉ có một tiếng để chứng minh mình còn sống."

**S01_PRESSURE_D** (10s) — Martha đặt bàn tay lên khung mạ vàng của bức chân dung dựa úp mặt vào vách gỗ ở góc phòng.

**MARTHA:** "Gia quy nhà Crockett, cô gái: điều lệ của người sáng lập đứng trên mọi chủ tịch. Bà Ruth dạy tôi vậy. Trước năm giờ, đưa tôi xem một trang điều lệ ấy."

**[LỰA CHỌN 6]**
* **6A (Theo họ xuống sảnh luôn)** → `S03`
* **6B (Chặn tay lên cuốn Kinh Thánh, đọc trước khi họ mang đi)** → `S01_INSPECT` *(đặt cờ BIBLE_REGISTER_READ)*

### S02_BRINK · Điều lệ của người sáng lập · 33s

*Đọc sổ dòng họ: Từ `S01_CLUE_HUB`, `S03`, `S03_PAGE`, `S03_TERMS`*

> Ruth mang cuốn Kinh Thánh mở sẵn trang dòng họ năm 1956 lên đầu bàn ký, đọc to điều lệ: không dấu đồng thì không bán, mực không có giá trị gì, và đàn ngựa gốc phải ở lại khi còn ngựa cái mang thai. Boyd cười nhạo rằng đàn ngựa là cái hố tiền, ngân hàng sắp siết nợ và Colt đã nướng sạch quỹ vào bài bạc. Colt tiến lên đập xấp hóa đơn thức ăn và thú y lên bàn.

**S02_BRINK_A** (7s) — Máy theo Ruth bước thẳng lên đầu bàn gỗ dài, giơ cuốn Kinh Thánh mở trang dòng họ trong khi năm thương gia, trong đó có ông già râu trắng đội mũ Stetson xám, và Martha tóc bạc quay lại nhìn.

**RUTH (VO):** "Martha Mae giờ giữ quỹ tín thác và con dấu hội đồng. Chỉ lá phiếu của nó mới có sức nặng lúc năm giờ."

**S02_BRINK_B** (10s) — Ruth đặt mạnh cuốn Kinh Thánh mở trang dòng họ xuống giữa bàn ký.

**RUTH:** "Điều lệ người sáng lập: không dấu đồng, không bán đất! Mực không có giá trị gì! Và đàn ngựa gốc phải ở lại!"

**S02_BRINK_C** (9s) — Boyd bật cười lớn, chỉ tay về phía Colt để lấy lòng đám khách mua.

**BOYD:** "Tôi cần số tiền đó ngay! Ngân hàng sắp siết nợ, mà thằng Colt còn nướng quỹ của nó vào bài bạc!"

**S02_BRINK_D** (7s) — Colt tiến lên một bước, đặt mạnh xấp hóa đơn thức ăn và thú y của đàn ngựa lên bàn gỗ rồi nói thẳng vào mặt Boyd; cốc thiếc nước trên bàn nảy lên.

**COLT:** "Bốn mươi con, ba năm tiền cám và tiền thú y. Tờ nào cũng trả từ quỹ của tôi."

**[LỰA CHỌN 7]**
* **7A (Xem xấp hóa đơn Colt vừa đập xuống bàn)** → `S02` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước
* **7B (Dập ngay con dấu đồng 1956 xuống bàn)** → `S04_BROADCAST` *(cần cờ TRUE_SEAL_FOUND: đi 2A)* · khi bị khóa: Cần tìm con dấu đồng năm 1956 sau bức chân dung trước
* **7C (Thỏa hiệp: Martha gạch đàn ngựa gốc, Boyd giữ ghế và bán phần còn lại)** → `END_BITTERSWEET`

### S03_TERMS · Dòng lăn tay làm chứng · 34s

*Tại bàn ký kết: Từ `S03`*

> Boyd đẩy hộp mực và văn bản chuyển nhượng về phía Ruth, bảo cô lăn tay vào mục nhân chứng để đổi lấy mười ngàn đô tiền xe khách. Ruth nghiến răng: mười ngàn đô để nhìn nó bán đàn ngựa gốc. Martha hỏi thẳng: nhân chứng thề trên Kinh Thánh, cô thề xác nhận văn bản hay phản đối nó? Ruth lơ lửng bàn tay trên tờ giấy.

**S03_TERMS_A** (8s) — Boyd đẩy hộp mực lăn tay và văn bản bán trang trại về phía Ruth.

**BOYD:** "Lăn tay vào dòng nhân chứng đi nhóc, tôi chuyển cho mười ngàn đô mua vé xe khách."

**S03_TERMS_B** (10s) — Ruth khép môi, nhìn chằm chằm Boyd không chớp mắt.

**RUTH (VO):** "Mười ngàn đô để đứng nhìn nó bán Đàn ngựa gốc, dòng ngựa giống của ta, cùng cả đất tổ. Máu ta sôi lên rồi."

**S03_TERMS_C** (10s) — Martha đứng cạnh bàn ký, một bàn tay đặt lên bìa cuốn Kinh Thánh đóng kín, ánh mắt thép.

**MARTHA:** "Nhân chứng thề trên Kinh Thánh, cô gái. Cô thề xác nhận văn bản này, hay cô phản đối nó?"

**S03_TERMS_D** (6s) — Bàn tay Ruth lơ lửng phía trên tờ văn bản bán trang trại, chưa chạm xuống.

**[LỰA CHỌN 8]**
* **8A (Lăn tay thề, nhận mười ngàn đô tiền xe)** → `END_KARMA` *(khi CHƯA có cờ BIBLE_REGISTER_READ (1A / 3A / 5B / 6B / 8B))*
* **8B (Mở cuốn Kinh Thánh trên bàn, tìm điều lệ trước khi thề)** → `S03_PAGE` *(đặt cờ BIBLE_REGISTER_READ · khi CHƯA có cờ BIBLE_REGISTER_READ (1A / 3A / 5B / 6B / 8B))*
* **8C (Đọc to trang sổ dòng họ trong Kinh Thánh)** → `S02_BRINK` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước
* **8D (Thỏa thuận: nhờ Martha gạch Đàn ngựa gốc theo điều lệ, để Boyd bán phần còn lại)** → `END_BITTERSWEET`

### S03_PAGE · Giằng co cuốn Kinh Thánh · 35s

*Giật cuốn Kinh Thánh trên bàn: Từ `S03`, `S03_TERMS`*

> Ruth giật cuốn Kinh Thánh trên bàn ký và lật ra trang sổ dòng họ; Boyd chộp lấy gáy sách giằng co trước mặt các thương gia. Cô nhận ra nét chữ của chính mình: dấu đồng, không bao giờ mực. Colt đọc thêm hai dòng: không bán đàn ngựa gốc khi còn ngựa cái mang thai, đồng cỏ phía bắc phải đóng.

**S03_PAGE_A** (9s) — Ruth bên trái và Boyd bên phải cùng nắm gáy cuốn Kinh Thánh trên bàn ký, giằng co, cả hai gương mặt đều trong khung. Ruth chôn ủng xuống sàn, bím tóc văng theo, không buông cuốn sách.

**BOYD:** "Đưa cuốn sách đây, đồ ăn cắp! Lời thề là của người nhà, không phải của kẻ chiếm nhà!"

**S03_PAGE_B** (9s) — Ruth nắm chặt gáy sách, mắt nhìn thẳng vào Boyd ngoài khung. Boyd giật mình rút tay, mặt tái đi khi nghe cái tên Đậu Nhỏ.

**RUTH:** "Bỏ tay ra, Đậu Nhỏ. Đây là nét chữ của bà, và nó ghi: dấu đồng, không bao giờ mực."

**S03_PAGE_C** (9s) — Colt cúi qua vai Ruth đọc to dòng chữ viết tay trên trang sổ, giọng chắc nịch.

**COLT:** "Đàn ngựa gốc không được bán khi còn ngựa cái mang thai. Đồng cỏ phía bắc phải đóng. Chính nét chữ của bà."

**S03_PAGE_D** (8s) — Ruth khép môi, đọc dòng chữ của chính mình, mắt hoe nóng.

**RUTH (VO):** "Con dấu của ta nằm sau chân dung ta, ở phòng làm việc. Lúc này ta chỉ có lời nói."

**[LỰA CHỌN 9]**
* **9A (Đọc to điều lệ cho cả sảnh nghe)** → `S02_BRINK` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước
* **9B (Thỏa thuận: nhờ Martha gạch Đàn ngựa gốc khỏi văn bản, để phần còn lại)** → `END_BITTERSWEET`

### S02 · Bốn mươi con ngựa · 34s

*Hóa đơn của Colt: Từ `S02_BRINK`*

> Colt kể: anh để cả họ gọi mình là đứa đánh bạc để Boyd không dòm ngó đàn ngựa gốc, còn quỹ của anh trả tiền cám và thú y nuôi đủ bốn mươi con suốt ba năm, và có hai con ngựa cái đang mang thai. Cốc nước thiếc trên bàn gợn sóng theo từng nhịp vó ngựa ngoài sân. Martha chốt: hai ngựa cái đang mang thai nên đàn được giữ, phần còn lại bán được hay không do con dấu đồng.

**S02_A** (9s) — Colt chỉnh xấp hóa đơn dính cám cho ngay ngắn rồi đẩy nó về phía đám khách mua; cốc nước thiếc cạnh đó gợn sóng theo nhịp vó ngựa ngoài sân.

**COLT:** "Bài bạc chỉ là vỏ bọc, để Boyd khỏi dòm ngó đàn ngựa. Mà có hai con ngựa cái đang mang thai."

**S02_B** (6s) — Boyd cứng họng nhìn xấp hóa đơn dính cám, bàn tay đang cầm bút khựng lại trên mặt bàn.

**S02_C** (9s) — Ruth khép môi, vỗ mạnh lên vai áo bụi bặm của Colt như bà cố khen chắt.

**RUTH (VO):** "Cả họ gọi nó là thằng phá gia, hóa ra nó là đứa duy nhất nhà Crockett nuôi những con ngựa cái đầu tiên của ta."

**S02_D** (10s) — Martha gạt hộp mực đỏ của Boyd sang một bên, nhìn thẳng vào Ruth.

**MARTHA:** "Có hai ngựa cái đang mang thai, nên đàn ngựa ở lại. Phần còn lại bán được hay không là do con dấu đồng của người sáng lập. Đưa tôi xem."

**[LỰA CHỌN 10]**
* **10A (Dập con dấu đồng 1956 lên tờ giấy sạch trước mặt khách)** → `S04_BROADCAST` *(cần cờ TRUE_SEAL_FOUND: đi 2A)* · khi bị khóa: Cần tìm con dấu đồng năm 1956 sau bức chân dung trước
* **10B (Rút con dấu cao su còn ướt khỏi túi Boyd, ép hắn nhận lỗi trước cả họ rồi giao hắn cho Colt)** → `END_REDEEM` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước
* **10C (Thỏa hiệp: giữ đàn ngựa gốc, để Boyd giữ ghế và bán phần còn lại)** → `END_BITTERSWEET`

### S04_BROADCAST · Mực đỏ chảy loang · 32s

*Dập con dấu đồng: Từ `S02_BRINK`, `S02`*

> Ruth dập con dấu đồng năm 1956 lên một tờ giấy sạch; ông thương gia già râu trắng lần ngón tay qua ngôi sao nổi, rồi rút từ vành mũ ra tờ giấy bán ngựa ố vàng năm 1956 có đúng ngôi sao đó. Ruth thò tay vào túi áo vest của Boyd rút ra con dấu cao su còn bóng mực, nhúng ngón cái vào cốc nước thiếc rồi miết lên vết dấu đỏ trên văn bản: mực chảy thành vệt hồng. Dấu hội đồng nằm trong két, dấu của hắn nằm trong túi và dính nước là chảy mực. Boyd đánh trả bằng một tấm thiệp tang thứ hai rút từ xấp trong túi, gọi cô là kẻ lừa đảo đọc cáo phó. Ruth sai Colt lên lầu mang chân dung xuống.

**S04_BROADCAST_A** (9s) — Ruth khép môi, đặt con dấu đồng lên một tờ giấy sạch trên bàn rồi kéo mạnh cần gạt dài bằng cả hai tay; sau lưng cô chiếc đồng hồ lò sưởi chỉ bốn giờ năm mươi bảy. Cận ngôi sao nổi sắc nét in trên tờ giấy sạch, con dấu đồng nằm ngay bên cạnh. Một ngón tay thô của ông thương gia già râu trắng lần qua ngôi sao nổi trên tờ giấy; đôi lông mày bạc của ông nhướng lên. Cận bàn tay thô kẹp tờ giấy bán ngựa ố vàng năm 1956 rút từ vành mũ, đặt cạnh ngôi sao nổi: cùng một ngôi sao.

**RUTH (VO):** "Cùng một ngôi sao với tờ bán ngựa năm 1956 của ta. Bốn mươi con, bán cho ba của ông già đó."

**S04_BROADCAST_B** (10s) — Ruth bên trái hai ngón tay luồn vào túi áo vest của Boyd bên phải, rút ra con dấu cao su đỏ còn bóng ướt trong lúc hắn đang ba hoa. Ruth nhúng ngón cái vào cốc nước thiếc rồi miết lên vết dấu đỏ trên văn bản: mực chảy loang thành một vệt hồng.

**RUTH:** "Martha, dấu hội đồng nằm trong két của cháu. Dấu của nó nằm trong túi nó, mà dính nước là chảy mực."

**S04_BROADCAST_C** (8s) — Boyd rút thêm một tấm thiệp tang viền đen từ xấp trong túi áo, thọc về phía đám thương gia, mặt đỏ gay. Martha nheo đôi mắt xám thép nhìn tấm thiệp, chiếc ghim móng ngựa vàng trên ve áo lóe sáng.

**BOYD:** "Đồ lừa đảo! Bà cố mới mất hôm qua, con nhỏ này đọc cáo phó rồi giả danh!"

**S04_BROADCAST_D** (5s) — Ruth bên trái ấn bàn tay lên ngực Colt bên phải ra hiệu, Colt gật một cái rồi lao về phía cửa vòm.

**RUTH:** "Colt, lên lầu đi. Mang bức chân dung của bà xuống đây."

**[LỰA CHỌN 11]**
* **11A (Chờ Colt mang chân dung xuống, cho cả sảnh thấy mặt người sáng lập)** → `S06_BOSS_SHOWDOWN`
* **11B (Bằng chứng đã rõ: ép Boyd nhận lỗi rồi giao hắn cho Colt)** → `END_REDEEM` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước

### S06_BOSS_SHOWDOWN · Gương mặt trên bức chân dung · 48s

*Đối chất quyền thừa kế: Từ `S04_BROADCAST`*

> Martha, người giữ quỹ tín thác, hỏi cô gái là ai: bà Ruth đã mất. Cửa vòm bật mở, Colt vác bức chân dung xuống, lật mặt tranh ra: cô gái trong tranh có cùng gương mặt, cùng nốt ruồi dưới gò má trái với Ruth (nốt ruồi người xem đã thấy từ giây đầu tiên). Ruth kể chuyện cô dâu Martha ký thiếu chữ trong sổ khách ngày cưới; Martha rưng rưng nhận bà. Boyd giật con dấu đồng bỏ chạy, Ruth giật sợi dây thòng lọng trên chốt sắt quăng trúng chân hắn.

**S06_BOSS_SHOWDOWN_A** (10s) — Martha bước chen vào giữa Ruth và Boyd, mắt xám thép không chớp, giọng thấp và lạnh. Cả sảnh đứng im: thương gia, họ hàng, Boyd cầm tấm thiệp tang thứ hai, và Ruth đứng một mình trước bàn ký.

**MARTHA:** "Người giữ quỹ tín thác quyết định ai ngồi ghế sáng lập. Bà Ruth Crockett đã mất. Cô là ai?"

**S06_BOSS_SHOWDOWN_B** (9s) — Cánh cửa vòm sân trong bật tung, Colt thở dốc vác bức chân dung khung vàng đồ sộ trên vai, mặt tranh áp vào lưng anh; cả sảnh quay đầu lại. Colt dựng bức chân dung lên rồi lật mặt tranh ra phía trước trong một cú xoay: cô gái đội mũ cao bồi bên con ngựa cái trong tranh với nốt ruồi nhỏ dưới gò má trái. Cận nốt ruồi nhỏ dưới gò má trái của Ruth, đúng nốt ruồi người xem đã thấy ở giây đầu tiên. Ruth bước tới đứng sát bên bức chân dung: cùng gương mặt, cùng đôi mắt nâu xanh, cùng nốt ruồi dưới gò má trái, hai khuôn mặt cạnh nhau trong một khung.

**S06_BOSS_SHOWDOWN_C** (5s) — Nụ cười nhếch mép của Boyd tắt dần, tấm thiệp tang thứ hai rủ xuống trong tay, mắt đảo giữa gương mặt trong tranh và gương mặt Ruth.

**S06_BOSS_SHOWDOWN_D** (11s) — Ruth nói nhỏ và chậm, nhìn thẳng vào Martha ngoài khung, giọng dịu đi lần đầu tiên. Bàn tay Martha đưa lên chiếc ghim móng ngựa vàng trên ve áo, mắt xám thép nhòe nước.

**RUTH:** "Martha Mae, ngày cưới của cháu. Cháu run quá, ký sổ khách thiếu đuôi thành “Martha Mae Crock”. Bà thêm nốt chữ “ett” cho đủ họ Crockett."

**S06_BOSS_SHOWDOWN_E** (5s) — Martha bên trái nắm lấy hai bàn tay Ruth bên phải trong cả hai tay mình, mắt rưng rưng.

**MARTHA:** "Chỉ bà Ruth mới biết chuyện đó. Chào mừng bà về nhà."

**S06_BOSS_SHOWDOWN_F** (8s) — Boyd chộp con dấu đồng nặng trên bàn rồi lao về phía cửa vòm đúng lúc đồng hồ lò sưởi bắt đầu điểm năm giờ, đám thương gia dạt ra. Từ góc thấp: Ruth giật sợi dây thòng lọng da thô khỏi chốt sắt bên lò sưởi và vung vòng dây trên đầu, bím tóc văng theo. Vòng dây siết vào cổ chân Boyd, hắn trượt sấp mặt trên nền đá vôi; con dấu đồng văng khỏi tay, trượt tới chạm giày của Martha.

**[LỰA CHỌN 12]**
* **12A (Ngồi ghế sáng lập, bắt Boyd úp mặt vào tường)** → `END_TRUE_SUPREME`
* **12B (Đưa Boyd đôi găng làm chuồng: sáu giờ sáng ở chuồng ngựa)** → `END_REDEEM` *(cần cờ BIBLE_REGISTER_READ: đi 1A hoặc 3A hoặc 5B hoặc 6B hoặc 8B)* · khi bị khóa: Cần đọc sổ dòng họ trong Kinh Thánh gia đình trước
* **12C (Tước hết cổ phần, tên và chỗ ngồi của Boyd)** → `END_EMPTY_CHAIR`

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Giữ được đàn ngựa, mất cái ghế *(Bittersweet)*

Martha gạch bỏ phần Đàn ngựa gốc khỏi văn bản theo điều lệ cấm bán Đàn ngựa gốc khi còn ngựa cái mang thai. Boyd giữ ghế chủ tịch, vui vẻ bán phần còn lại. Chiếc móc đồng trên lò sưởi vẫn trống, và Ruth, tay cầm tấm thiệp tang của chính mình, biết thứ Bảy này mình sẽ phải ngồi hàng cuối xem họ chôn mình. Rạng sáng, lưỡi xe ủi của bên mua ủi qua hàng rào, làm đổ biển ĐỒNG CỎ PHÍA BẮC ĐÓNG.

**END_BITTERSWEET_A** (10s) — Martha gạch một đường mực đen dày ngang phần Đàn ngựa gốc trên văn bản bán trang trại. Boyd gật đầu tự mãn với năm thương gia, hắn coi phần bị gạch là đồ bỏ đi.

**MARTHA:** "Điều lệ cấm bán Đàn ngựa gốc khi còn ngựa cái mang thai. Phần đó phải gạch khỏi văn bản này."

**END_BITTERSWEET_B** (6s) — Boyd chỉnh lại kẹp cà vạt đầu bò, nhếch mép cười với Ruth như người vừa thắng.

**BOYD:** "Đám tang thứ Bảy mười giờ, cô em họ. Hàng cuối. Nhớ mặc đồ đen."

**END_BITTERSWEET_C** (7s) — Colt bên trái đưa văn bản đã gạch sửa cho Ruth bên phải, ngón cái móc chiếc chuông ngựa cũ của Dolly rồi ấn vào lòng bàn tay cô.

**COLT:** "Mình giữ được đàn ngựa rồi, bà. Đàn ngựa cái an toàn, dù Boyd vẫn giữ ghế chủ tịch."

**END_BITTERSWEET_D** (12s) — Ruth khép môi đứng ở cửa vòm, trên lò sưởi chiếc móc đồng vẫn trống trơn; phía xa Boyd vẫn bắt tay nhóm thương gia. Ruth khép môi nhìn xuống tấm thiệp tang viền đen có gương mặt bà cụ tóc bạc trong tay mình.

**RUTH (VO):** "Ta giữ được đàn ngựa cái đầu tiên. Boyd giữ ghế của ta, còn thứ Bảy ta sẽ ngồi hàng cuối nhìn họ chôn mình."

**END_BITTERSWEET_E** (4s) — Rạng sáng, lưỡi xe ủi vàng ủi qua hàng rào gỗ; biển ĐỒNG CỎ PHÍA BẮC ĐÓNG đổ nghiêng dưới lưỡi ủi trong sương. Ruth đứng ở hiên nhà tổ lúc rạng sáng, môi khép, nghiêng đầu nghe tiếng động cơ diesel từ xa.

*Sau kết cục: Quay lại: dập con dấu đồng 1956 trước mặt khách → `S04_BROADCAST` · [⏪ Tìm lại con dấu đồng] Về phòng làm việc, lật lưng chân dung → `S01_CLUE_HUB` · Quay lại phòng làm việc: mở Kinh Thánh gia đình → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Bị đuổi khỏi chính trang trại *(Karma)*

Ruth lăn tay thề xác nhận mà chưa tìm bằng chứng. Boyd dùng ngay dấu tay đó làm chứng cho hợp đồng bán đứt, gọi bảo vệ tiễn cô ra khỏi cổng. Cô đứng một mình giữa sảnh vắng, tay cầm tấm thiệp tang của chính mình, nhìn qua cửa vòm chiếc xe ủi vàng nổ máy ngoài sân. Rạng sáng, lưỡi xe ủi ủi đổ biển ĐỒNG CỎ PHÍA BẮC ĐÓNG.

**END_KARMA_A** (5s) — Cận dấu lăn tay mực đen in lên dòng nhân chứng của văn bản bán trang trại.

**END_KARMA_B** (9s) — Boyd kẹp tờ văn bản bán trang trại đã có dấu tay vào cặp da, phất tay gọi bảo vệ. Hai bảo vệ kẹp hai khuỷu tay Ruth lôi cô ra cửa vòm, ủng cô kéo lê trên nền đá.

**BOYD:** "Cảm ơn nhóc. Một dòng nhân chứng còn mạnh hơn luật sư. Bảo vệ, tiễn cô ta ra cổng ngay."

**END_KARMA_C** (12s) — Ruth khép môi đứng sững ở ngưỡng cửa vòm khi hai bảo vệ buông tay, tay nắm tấm thiệp tang viền đen, ngoái nhìn chiếc móc đồng trống trơn trên lò sưởi. Ruth nhỏ bé đứng quay lưng ở ngưỡng cửa vòm, phía ngoài sân một chiếc xe ủi vàng nổ máy đậu cạnh cổng.

**RUTH (VO):** "Bị đuổi khỏi chính trang trại của mình, túi còn thiệp tang của chính mình. Ta ấn tay vào mực mà chưa hỏi Kinh Thánh viết gì."

**END_KARMA_D** (4s) — Rạng sáng, lưỡi xe ủi vàng ủi qua hàng rào gỗ; biển ĐỒNG CỎ PHÍA BẮC ĐÓNG đổ nghiêng dưới lưỡi ủi trong sương. Ruth đứng ngoài cổng chắn gia súc lúc rạng sáng, môi khép, nhìn vào trang trại với tấm thiệp tang trong tay.

*Sau kết cục: Quay lại đọc Kinh Thánh gia đình → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Đôi găng làm chuồng *(Redemption)*

Ruth giơ con dấu cao su còn ướt mực và hỏi ai đã đóng dấu tờ văn bản. Boyd tháo kẹp cà vạt đầu bò đặt lên văn bản, thừa nhận tự đóng dấu, hội đồng chưa hề thấy nó, đàn ngựa không hề lỗ và hắn chỉ muốn có tiền trước. Ruth đưa hắn đôi găng da nứt nẻ nhỏ hơn cỡ tay hắn: sáu giờ sáng có mặt ở chuồng ngựa làm dưới quyền Colt. Martha, vừa nghe Boyd thú nhận, đẩy sổ quỹ tín thác và cây bút sang cho Ruth, ngày mai quỹ sẽ bỏ phiếu về chiếc ghế. Colt đặt chiếc chuông ngựa cũ của Dolly lên bệ cửa vòm. Rạng sáng, Boyd đứng đeo găng nhỏ bên hàng rào, biển ĐỒNG CỎ PHÍA BẮC ĐÓNG vẫn nguyên.

**END_REDEEM_A** (7s) — Ruth giơ con dấu cao su đỏ còn ướt giữa hai ngón tay, túi áo vest rỗng của Boyd há miệng ở mép khung, mắt cứng rắn, môi mấp máy.

**RUTH:** "Nói đi, Đậu Nhỏ. Dấu hội đồng nằm trong két của Martha. Cái này là dấu của ai?"

**END_REDEEM_B** (11s) — Boyd, bị đám khách nhìn chằm chằm dồn vào chân tường, tháo chiếc kẹp cà vạt đầu bò bằng vàng đặt lên tờ văn bản bán trang trại, mắt nhìn xuống. Martha nhìn Boyd bằng ánh mắt phẳng lặng, không thương hại.

**BOYD:** "Tôi tự đóng dấu. Hội đồng chưa hề thấy nó. Đàn ngựa không hề lỗ. Tôi chỉ muốn có tiền trước."

**END_REDEEM_C** (9s) — Ruth chìa đôi găng da nứt nẻ cũ của Colt về phía Boyd ngoài khung. Bàn tay trắng mềm của Boyd run run luồn vào chiếc găng da cứng nhỏ hơn cỡ tay, bên cạnh bàn tay chai sạn của Colt.

**RUTH:** "Sáu giờ sáng mai ở chuồng ngựa, Đậu Nhỏ. Colt chỉ huy đội làm chuồng. Đeo cái này vào."

**END_REDEEM_D** (10s) — Martha bên trái dùng hai ngón tay đẩy sổ quỹ tín thác bìa da và một cây bút máy qua mặt bàn gỗ về phía Ruth bên phải.

**MARTHA:** "Điều lệ đứng trên cái ghế, và Boyd vừa thú nhận. Dù cô là ai, tối nay hãy đọc sổ quỹ. Ngày mai chúng ta bỏ phiếu về cái ghế."

**END_REDEEM_E** (9s) — Ruth khép môi, mở sổ quỹ tín thác bìa da trên bàn ký và ngồi xuống đọc. Colt bước vào từ cửa vòm, mũ cầm trên tay, đặt chiếc chuông ngựa cũ của Dolly lên bệ đá cửa vòm rồi khoanh tay nhìn Boyd vật lộn với chiếc găng thứ hai, không nói lời nào.

**RUTH (VO):** "Vài vết chai tay sẽ dạy nó nhiều hơn kiện tụng. Ngày mai họ bỏ phiếu, còn tối nay ta đọc sổ quỹ."

**END_REDEEM_F** (4s) — Rạng sáng, biển gỗ ĐỒNG CỎ PHÍA BẮC ĐÓNG vẫn nguyên trên hàng rào; ngoài kia bóng một chiếc xe ủi vàng đậu im trong sương. Boyd đeo đôi găng nhỏ hơn cỡ tay đứng bên hàng rào lúc rạng sáng, môi khép, nhìn về phía đồng cỏ phía bắc.

*Sau kết cục: Quay lại: về sảnh lúc Boyd trải bản đồ trước đám khách → `S03` · Quay lại phòng làm việc: lật tấm lót sau chân dung lấy con dấu đồng → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Mặt úp vào tường *(True)*

Ruth nhặt con dấu đồng bên giày Martha, ép ngôi sao nổi vào ô FOUNDER VETO của văn bản bán đất, tránh xa con dấu cao su đỏ; năm thương gia lần lượt gập hồ sơ lại. Cô bắt Boyd, người vừa trượt sấp mặt, tự vác chiếc ghế sồi sáng lập từ phòng làm việc xuống sảnh; Colt treo lại chân dung lên móc đồng. Ruth ngồi vào ghế đầu bàn, bắt Boyd úp mặt vào tường như hắn đã úp chân dung của bà, và giữ cả họ lại tới bữa tối. Lật cuốn Kinh Thánh, cô thấy một dòng mực còn ướt bằng chính nét chữ của mình mà cô chưa từng viết. Rạng sáng, biển ĐỒNG CỎ PHÍA BẮC ĐÓNG vẫn đứng nguyên, bóng một chiếc xe ủi nằm im ngoài hàng rào.

**END_TRUE_SUPREME_A** (7s) — Ruth nhặt con dấu đồng bên giày Martha, đặt nó lên ô FOUNDER VETO ở góc dưới văn bản (không phải lên con dấu đỏ) rồi kéo mạnh cần gạt xuống. Cận ngôi sao nổi sắc nét vừa dập vào ô FOUNDER VETO, con dấu cao su đỏ phía trên vẫn nguyên.

**END_TRUE_SUPREME_B** (8s) — Ruth bên trái chỉ tay ra cửa vòm, Boyd bên phải lấm bụi, chống tay gượng dậy từ nền đá. Quai hàm Boyd nghiến chặt, mắt nhìn xuống sàn đá.

**RUTH:** "Boyd. Lên lầu, vào phòng làm việc mang ghế của bà xuống đây. Tự vác lấy."

**END_TRUE_SUPREME_C** (8s) — Boyd lảo đảo vác chiếc ghế sồi chạm khắc nặng trĩu qua cửa vòm; cả họ lặng lẽ nhìn, các thương gia gập hồ sơ lại. Colt đứng trên bậc thang treo bức chân dung lên chiếc móc đồng trên lò sưởi, gương mặt cô gái trẻ quay ra sảnh, chiếc chuông ngựa cũ của Dolly treo lủng lẳng ở góc khung tranh, rung lên một tiếng. Ruth ngồi xuống chiếc ghế sồi ở đầu bàn, hai tay đặt lên tay vịn chạm khắc.

**END_TRUE_SUPREME_D** (11s) — Ruth ngồi ở đầu bàn, giơ một ngón tay chỉ về góc tường đá, dưới bức chân dung vừa treo lại. Boyd đứng úp mặt vào tường đá vôi, mũi cách mặt đá một gang tay, hai tay buông thõng.

**RUTH:** "Úp mặt vào tường, Đậu Nhỏ, như mày đã úp chân dung của bà. Những người khác ngồi xuống. Chưa ăn tối cấm ai về."

**END_TRUE_SUPREME_E** (10s) — Ruth khép môi, lật một trang cuốn Kinh Thánh bên khuỷu tay thì khựng lại. Cận một dòng chữ mới bằng mực đen còn ướt bóng, nét chữ của Ruth, dưới ô ghi chú đã phai.

**RUTH (VO):** "Nét chữ của ta: 'Đừng đào đồng cỏ phía bắc.' Mà ta chưa hề viết dòng này."

**END_TRUE_SUPREME_F** (4s) — Rạng sáng, biển gỗ ĐỒNG CỎ PHÍA BẮC ĐÓNG vẫn đứng nguyên trên hàng rào; ngoài kia bóng một chiếc xe ủi vàng nằm im trong sương. Ruth đứng trên hiên nhà tổ lúc rạng sáng, môi khép, nhìn xa về phía hàng rào.

*Sau kết cục: Quay lại: mở lại cuộc cãi điều lệ trước đám khách → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_EMPTY_CHAIR · SPECIAL ENDING – Chiếc ghế quá rộng *(Kết phụ)*

Ruth ra lệnh tước hết cổ phần, tên trên cửa và cả đôi ủng của Boyd. Boyd đi ra cửa vòm bằng chân tất, đôi ủng bị bỏ lại trên nền đá. Colt nói bà dựng cơ nghiệp bảy mươi năm, hôm nay bà thành Boyd rồi, đội mũ rời đi. Martha đặt cuốn Kinh Thánh xuống bàn và đi theo. Ruth ngồi một mình ở đầu chiếc bàn dài trống trơn, bức chân dung của chính mình vẫn dựa dưới móc đồng vì chẳng còn ai để treo lại. Rạng sáng, biển ĐỒNG CỎ PHÍA BẮC ĐÓNG vẫn đứng nguyên nhưng một chiếc xe ủi không ai gọi đã đậu sau hàng rào.

**END_EMPTY_CHAIR_A** (8s) — Ruth ngồi ở đầu bàn, giọng sắc lạnh, hai bàn tay ghì chặt tay vịn ghế sồi lưng cao.

**RUTH:** "Tước hết. Mọi cổ phần, tên nó trên cửa, cả đôi ủng trên chân nó."

**END_EMPTY_CHAIR_B** (9s) — Boyd đi ra cửa vòm bằng chân tất, đôi ủng da bỏ lại ngay ngắn trên nền đá sau lưng hắn, thương gia lần lượt đứng dậy rời đi. Colt tháo chiếc chuông ngựa cũ của Dolly khỏi thắt lưng, đặt lên bàn dài trước ghế của Ruth, đội lại mũ phớt rồi quay lưng bước ra cửa vòm, không ngoái đầu. Martha đặt cuốn Kinh Thánh bìa da xuống mặt bàn dài rồi quay đi theo họ.

**END_EMPTY_CHAIR_C** (7s) — Colt đứng ở cửa vòm, nói không ngoảnh lại, giọng buồn và thấp.

**COLT:** "Bà dựng cơ nghiệp này bảy mươi năm. Hôm nay bà thành Boyd rồi."

**END_EMPTY_CHAIR_D** (12s) — Ruth ngồi một mình ở đầu chiếc bàn dài trống trơn, bức chân dung trẻ trung của chính cô dựa dưới móc đồng chưa ai treo lại, lửa lò sưởi hắt bóng lên đá vôi.

**RUTH (VO):** "Ta thắng hết cổ phần, hết ghế. Mà chẳng còn ai để treo mặt ta lên lại."

**END_EMPTY_CHAIR_E** (4s) — Rạng sáng, biển gỗ ĐỒNG CỎ PHÍA BẮC ĐÓNG vẫn nguyên trên hàng rào; ngoài kia bóng một chiếc xe ủi vàng đậu im trong sương, không ai ngồi trên đó. Ruth đứng một mình bên cửa sổ sảnh lúc rạng sáng, môi khép, nhìn ra hàng rào xa, tay nắm khung cửa.

*Sau kết cục: Quay lại: đứng trước đám khách, chưa gọi chân dung → `S02_BRINK` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

# KỊCH BẢN PHÂN NHÁNH — THE CRACKED CRUCIBLE: CHIẾC NỒI GIẢ KIM NỨT VÀ THÁNH TÍCH BỊ PHONG ẤN

> Bản kịch bản game `GM27` (`kich-ban-game/27_the_cracked_crucible`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE CRACKED CRUCIBLE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Giả kim học viện, điều tra di vật, lật tẩy giả mạo · Anh · Học viện Giả kim Glassford · Thánh tích bị phong ấn và sổ kiểm định lò luyện

**Cơ chế:** kịch bản game GM27 · 11 cảnh, 4 kết cục, 10 lựa chọn · 2 cờ: `crucible_seal_tested`, `foundry_ledger_found` · 1 lượt chơi 209–437s (trung vị 320s)

**Cấu trúc:** Ký lệnh tịch thu để xóa nợ chín trăm mẻ dược nổ, hay nhỏ thuốc thử tìm lý do chiếc nồi sắt nứt nuốt sạch ma lực?

> Sau chín trăm mẻ dược phát nổ, học viên 22 tuổi Wynn Ashby bị xóa tên khỏi Học viện Giả kim Glassford và bị ép nộp lại chiếc nồi sắt nứt để trừ nợ. Một giọt thuốc thử làm tan lớp chì đen trong vành nồi, hé lộ con dấu thánh tích của người sáng lập mà Viện trưởng Thane đã tráo đổi chín năm trước.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `crucible_seal_tested` | Cần nhỏ thuốc thử lên vành nồi nứt trước |
| `foundry_ledger_found` | Cần tra sổ kiểm định lò luyện trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Mẻ dược thứ chín trăm"]
    S01 --> C1{"LỰA CHỌN 1: Mẻ dược thứ chín trăm"}
    C1 -->|"1A · Nhỏ thuốc thử lên vết nứt của nồi (đặt cờ CRUCIBLE_SEAL_TESTED)"| S01_INSPECT
    C1 -->|"1B · Ném thẻ học viên xuống bàn của Thane"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Con dấu dưới lớp chì"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Con dấu dưới lớp chì"}
    C2 -->|"2A · Mở sổ kiểm định lò luyện tìm số hiệu nồi (đặt cờ FOUNDRY_LEDGER_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Lùi lại khi Clara đẩy xe phế phẩm tới"| S01_PRESSURE
    S01_TAUNT["S01_TAUNT · Chiếc thẻ đồng"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Chiếc thẻ đồng"}
    C3 -->|"3A · Cầm lọ thuốc thử kiểm tra chiếc nồi (đặt cờ CRUCIBLE_SEAL_TESTED)"| S01_INSPECT
    C3 -->|"3B · Đòi thêm thời gian trước khi chuông lò điểm"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Sổ kiểm định lò luyện"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Sổ kiểm định lò luyện"}
    C4 -->|"4A · Mang nồi và sổ thẳng lên đại sảnh (cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    C4 -->|"4B · Giấu sổ dưới tạp dề, nghe tuyên bố trước"| S03
    S01_PRESSURE["S01_PRESSURE · Chuông lò lúc năm giờ"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Chuông lò lúc năm giờ"}
    C5 -->|"5A · Lên đại sảnh nhận phán quyết trục xuất"| S03
    C5 -->|"5B · Dùng phút cuối nhỏ thuốc thử vào nồi (đặt cờ CRUCIBLE_SEAL_TESTED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Dấu ấn người sáng lập"]
    S02_BRINK --> C6{"LỰA CHỌN 6: Dấu ấn người sáng lập"}
    C6 -->|"6A · Nghe lời khai của Clara trước hội đồng (cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02
    C6 -->|"6B · Mở ngay sổ kiểm định lò luyện trên bàn đá (cần cờ FOUNDRY_LEDGER_FOUND: đi 2A)"| S04_BROADCAST
    S03["S03 · Bảng tên bị cạo"]
    S03 --> S03_TERMS
    S02["S02 · Chín chiếc thẻ lò nung"]
    S02 --> C7{"LỰA CHỌN 7: Chín chiếc thẻ lò nung"}
    C7 -->|"7A · Đặt sổ kiểm định lò luyện lên bàn đá (cần cờ FOUNDRY_LEDGER_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · Buộc Thane tự ký trả lại danh hiệu (cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    C7 -->|"7C · Nhận giấy xóa nợ rồi rời khỏi học viện"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Mực gốc dưới thuốc thử"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Mực gốc dưới thuốc thử"}
    C8 -->|"8A · Hỏi thẳng Gideon vì sao ông giữ im lặng"| S06_BOSS_SHOWDOWN
    C8 -->|"8B · Đóng sổ lại, lấy giấy xóa nợ rồi đi"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Tờ lệnh tịch thu"]
    S03_TERMS --> C9{"LỰA CHỌN 9: Tờ lệnh tịch thu"}
    C9 -->|"9A · Ký lệnh tịch thu và để lại chiếc nồi (khi CHƯA có cờ CRUCIBLE_SEAL_TESTED (1A / 3A / 5B))"| END_KARMA
    C9 -->|"9B · Chỉ ra dấu khắc vàng bên trong vành nồi (cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Ngọn lửa kiểm định"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Ngọn lửa kiểm định"}
    C10 -->|"10A · Đánh thức chiếc nồi và tước ấn của Thane"| END_TRUE_SUPREME
    C10 -->|"10B · Bắt Thane tự thú và đền bù trước hội đồng (cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    END_REDEEM(["REDEMPTION ENDING · Trả lại dây ấn"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Sạch nợ rời đi"])
    END_KARMA(["BAD ENDING (KARMA) · Nộp nồi mà không thử"])
    END_TRUE_SUPREME(["TRUE ENDING · Thánh tích thức tỉnh"])
```

### Tuyến nhân vật
* **Wynn:** Học viên giả kim 22 tuổi bị xóa tên / Nữ chính
* **Gideon:** Chưởng ấn Kiểm định của Hội đồng Giả kim, người giám sát sổ lò luyện
* **Thane:** Viện trưởng Học viện Glassford, kẻ đã tráo nồi thánh tích chín năm trước
* **Clara:** Học viên đứng đầu xưởng luyện, tưởng chèn ép Wynn nhưng âm thầm giữ chiếc nồi khỏi lò nấu chảy

**Chủ đề:** Thứ bị kẻ cầm quyền gọi là phế phẩm đôi khi là vật duy nhất chúng không thể điều khiển

---

### S01 · Mẻ dược thứ chín trăm · 33s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Sau chín trăm mẻ dược phát nổ, Viện trưởng Thane xóa tên Wynn khỏi sổ học viện và ép cô ký lệnh tịch thu chiếc nồi sắt nứt để trừ nợ. Chưởng ấn Gideon đặt xuống một lọ thuốc thử theo luật kiểm định cuối cùng.

**S01_A** (5s) — Wynn khép môi, đứng sau bàn đá phủ muội than, ánh mắt nhìn thẳng không chớp.

**WYNN (VO):** "Chín trăm mẻ dược thất bại. Hôm nay Học viện xóa tên tôi."

**S01_B** (9s) — Thane đẩy tờ lệnh tịch thu qua mặt bàn đá về phía Wynn. Cận con dấu sáp đỏ ghi khoản nợ chín trăm đồng crown trên tờ lệnh tịch thu.

**THANE:** "Chín trăm vụ nổ rồi, Ashby. Ký lệnh tịch thu, để cái nồi đó lại, nợ của cô sẽ được xóa."

**S01_C** (10s) — Wynn khép môi, đầu ngón tay dừng trên đường nứt mảnh của chiếc nồi sắt.

**WYNN (VO):** "Cân từng hạt. Đếm từng giây. Mẻ dược nào cũng chết ngay khi chạm vào vành sắt đó."

**S01_D** (9s) — Gideon bước từ giá chưng cất bằng đồng lại gần bàn đá, không nhìn Thane. Gideon đặt lọ thuốc thử cạnh chiếc nồi sắt trước mặt Wynn.

**GIDEON:** "Luật học viện cho học viên bị trục xuất một lần kiểm định cuối trước khi nồi bị đưa vào lò nấu chảy."

**[LỰA CHỌN 1]**
* **1A (Nhỏ thuốc thử lên vết nứt của nồi)** → `S01_INSPECT` *(đặt cờ CRUCIBLE_SEAL_TESTED)*
* **1B (Ném thẻ học viên xuống bàn của Thane)** → `S01_TAUNT`

### S01_INSPECT · Con dấu dưới lớp chì · 40s

*Thử thuốc lên vành nồi: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Khi Thane giục nộp nồi, Wynn nhỏ thuốc thử lên vết nứt. Vết nứt hút cạn giọt thuốc và làm tan lớp chì đen, lộ ra dấu khắc vàng của chiếc nồi sáng lập.

**S01_INSPECT_A** (8s) — Máy lướt dọc mép bàn đá tới tay Wynn đang nhỏ một giọt thuốc thử lên vành nồi.

**S01_INSPECT_B** (11s) — Thane mở đồng hồ quả quýt, giọng gắt lên nhưng mắt vẫn dán vào chiếc nồi.

**THANE:** "Chỉ là nồi gang nứt thôi, Chưởng ấn Locke. Đừng chiều cô ta nữa, tống nó xuống máng xỉ đi."

**S01_INSPECT_C** (10s) — Cận lớp chì đen tan ra, để lộ dòng chữ khắc vàng bên trong vành nồi. Wynn khép môi, từ từ ngước mắt khỏi vành nồi nhìn sang Gideon.

**WYNN (VO):** "Vết nứt không hề rỉ nước. Nó uống trọn giọt thuốc, làm tan lớp chì che con dấu vàng."

**S01_INSPECT_D** (11s) — Gideon hạ kính lúp đồng xuống, ngón tay giữ chặt dây xích.

**GIDEON:** "Ấn hút ma lực. Dược của cô chưa từng hỏng, Ashby. Có kẻ đã trám chì lên nồi của người sáng lập."

**[LỰA CHỌN 2]**
* **2A (Mở sổ kiểm định lò luyện tìm số hiệu nồi)** → `S01_CLUE_HUB` *(đặt cờ FOUNDRY_LEDGER_FOUND)*
* **2B (Lùi lại khi Clara đẩy xe phế phẩm tới)** → `S01_PRESSURE`

### S01_TAUNT · Chiếc thẻ đồng · 40s

*Ném trả thẻ học viên: Từ `S01`*

> Wynn giật thẻ học viên ném xuống bàn. Thane bình thản gạt đi và nhắc rằng nếu không ký lệnh tịch thu, khoản nợ chín trăm đồng crown sẽ theo cô ra khỏi cổng.

**S01_TAUNT_A** (9s) — Wynn giật chiếc thẻ học viên bằng đồng khỏi cổ áo tạp dề. Chiếc thẻ đồng đập xuống mặt bàn đá rồi trượt dừng lại.

**S01_TAUNT_B** (10s) — Wynn chống hai tay lên mép bàn đá, nói rõ từng chữ.

**WYNN:** "Giữ lấy thẻ của ông. Tôi pha mọi công thức đúng từng chữ. Chính cái xưởng này mới mục nát."

**S01_TAUNT_C** (11s) — Thane gạt chiếc thẻ đồng sang một bên, vẻ mặt không chút vội vã. Thane gõ ngón tay đeo găng lên tờ lệnh tịch thu.

**THANE:** "Vậy cứ ngẩng cao đầu mà đi. Không ký tờ lệnh này, khoản nợ chín trăm đồng crown sẽ theo cô tới cùng."

**S01_TAUNT_D** (10s) — Wynn khép môi, thở ra chậm rãi và nhìn xuống chiếc nồi sắt cạnh lọ thuốc thử.

**WYNN (VO):** "Chuông lò sắp điểm đến nơi rồi. Tự ái không trả nổi khoản nợ chín trăm đồng crown."

**[LỰA CHỌN 3]**
* **3A (Cầm lọ thuốc thử kiểm tra chiếc nồi)** → `S01_INSPECT` *(đặt cờ CRUCIBLE_SEAL_TESTED)*
* **3B (Đòi thêm thời gian trước khi chuông lò điểm)** → `S01_PRESSURE`

### S01_CLUE_HUB · Sổ kiểm định lò luyện · 38s

*Tra sổ kiểm định: Từ `S01_INSPECT`*

> Wynn mở sổ kiểm định lò luyện đóng bìa đồng và phát hiện chín năm trước Thane đã ghi chiếc nồi số một là vỡ nát để tráo nó vào kho phế phẩm.

**S01_CLUE_HUB_A** (10s) — Wynn khép môi, ngón tay dò theo dòng sổ kiểm định đóng bìa đồng. Cận dòng ghi chép số hiệu nồi bị gạch sửa dưới chữ ký của Thane.

**WYNN (VO):** "Chín năm trước, chiếc nồi số một được ghi là đã vỡ. Chính Viện trưởng ký lệnh tráo đổi."

**S01_CLUE_HUB_B** (7s) — Thane đanh mặt lại, bước ngang chắn giữa bàn đá và cánh cửa gỗ.

**S01_CLUE_HUB_C** (10s) — Thane vươn tay qua bàn định đóng sập cuốn sổ kiểm định.

**THANE:** "Sổ phế phẩm lò luyện là tài sản của Viện trưởng. Đóng lại trước khi ta gọi giám thị lột tạp dề của cô."

**S01_CLUE_HUB_D** (11s) — Qua vai Gideon, ông đặt tay giữ cuốn sổ kiểm định và đẩy sang cho Wynn.

**GIDEON:** "Mang cuốn sổ lên lầu đi, Ashby. Toàn bộ Hội đồng đang họp. Hãy để họ tận mắt đọc chữ ký của ông ta."

**[LỰA CHỌN 4]**
* **4A (Mang nồi và sổ thẳng lên đại sảnh)** → `S02_BRINK` *(cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần nhỏ thuốc thử lên vành nồi nứt trước
* **4B (Giấu sổ dưới tạp dề, nghe tuyên bố trước)** → `S03`

### S01_PRESSURE · Chuông lò lúc năm giờ · 40s

*Sức ép trước giờ nấu chảy: Từ `S01_INSPECT`, `S01_TAUNT`*

> Clara bước vào xưởng, lạnh lùng báo xe chở phế phẩm đã chờ ở cầu thang: đúng năm giờ, mọi chiếc nồi vô chủ sẽ bị ném vào lò nấu chảy.

**S01_PRESSURE_A** (7s) — Clara đẩy cánh cửa gỗ bước vào xưởng, cả căn phòng lập tức im lặng.

**S01_PRESSURE_B** (10s) — Clara chỉnh lại cổ tay áo đính cúc bạc, không nhìn thẳng vào Wynn.

**CLARA:** "Xe chở phế phẩm đang chờ bên ngoài. Đúng năm giờ, mọi chiếc nồi vô chủ sẽ bị ném vào lò nấu xỉ."

**S01_PRESSURE_C** (12s) — Wynn khép môi, nhìn ánh than đỏ phản chiếu trên chiếc kẹp sắt cạnh lò.

**WYNN (VO):** "Clara Vane. Ba năm đứng đầu xưởng luyện, và là người đầu tiên tới xem tôi bị tống cổ."

**S01_PRESSURE_D** (11s) — Clara đặt cây bút sắt nằm ngang lên tờ lệnh tịch thu.

**CLARA:** "Ký lệnh của Viện trưởng hoặc thử nồi ngay đi, Bàn Tro. Đừng đứng đó làm kẻ tử đạo nữa."

**[LỰA CHỌN 5]**
* **5A (Lên đại sảnh nhận phán quyết trục xuất)** → `S03`
* **5B (Dùng phút cuối nhỏ thuốc thử vào nồi)** → `S01_INSPECT` *(đặt cờ CRUCIBLE_SEAL_TESTED)*

### S02_BRINK · Dấu ấn người sáng lập · 33s

*Chỉ ra dấu khắc vàng: Từ `S01_CLUE_HUB`, `S03_TERMS`*

> Wynn bưng chiếc nồi sắt lên bàn đá trung tâm, nghiêng vành nồi dưới ánh đèn cho cả hội đồng thấy dấu khắc vàng. Thane cười gằn vu cho cô tự khắc giả, nhưng Clara đã bước ra giữa lối đi.

**S02_BRINK_A** (6s) — Máy theo Wynn bưng chiếc nồi sắt tiến lên bàn đá trung tâm, các bậc thầy nghiêng người nhìn.

**S02_BRINK_B** (10s) — Wynn nghiêng vành nồi dưới ánh đèn dầu cho cả đại sảnh thấy dòng chữ khắc vàng.

**WYNN:** "Nhìn vào bên trong vành nồi đi. Chì hàn đè lên chữ vàng. Đây là chiếc nồi số một của người sáng lập."

**S02_BRINK_C** (11s) — Thane vung tay về phía cửa lò, liếc quanh tìm sự đồng tình của các bậc thầy.

**THANE:** "Cô ta tự khắc dấu giả để trốn nợ! Giám thị, quăng thứ phế phẩm đó vào lò nung!"

**S02_BRINK_D** (6s) — Clara bước hẳn ra lối đi lát đá, tiếng quát của Thane lập tức tắt hẳn.

**[LỰA CHỌN 6]**
* **6A (Nghe lời khai của Clara trước hội đồng)** → `S02` *(cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần nhỏ thuốc thử lên vành nồi nứt trước
* **6B (Mở ngay sổ kiểm định lò luyện trên bàn đá)** → `S04_BROADCAST` *(cần cờ FOUNDRY_LEDGER_FOUND: đi 2A)* · khi bị khóa: Cần tra sổ kiểm định lò luyện trước

### S03 · Bảng tên bị cạo · 34s

*Lên đại sảnh hội đồng: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Tại đại sảnh hội đồng, bảng tên bằng đồng ở bàn số bảy đã bị đục bỏ. Thane giơ thước sắt tuyên bố xóa tên Wynn trước các bậc thầy giả kim.

**S03_A** (6s) — Toàn cảnh đại sảnh hội đồng, Wynn bước vào bên cạnh Gideon giữa các dãy ghế gỗ.

**S03_B** (11s) — Cận cuộn danh sách học viên bằng giấy da trên bàn đá với một đường gạch mực đen ngang tên Wynn. Wynn khép môi, đứng thẳng lưng trước bàn đá trung tâm.

**WYNN (VO):** "Đại sảnh hội đồng chìm vào im lặng. Ba mùa đông bên bàn luyện, bị xóa sạch chỉ bằng một nét gạch sổ."

**S03_C** (12s) — Thane đứng cạnh chậu lửa đồng giữa đại sảnh, giơ cao cây thước sắt của viện trưởng.

**THANE:** "Chín trăm lần thất bại làm ô danh Học viện. Xóa tên Wynn Ashby khỏi sổ và dọn sạch bàn của cô ta."

**S03_D** (5s) — Bàn tay Wynn siết chặt mép tạp dề da bên hông.

*Giữ im lặng xem Thane đòi điều kiện gì → `S03_TERMS`*

### S02 · Chín chiếc thẻ lò nung · 37s

*Clara lên tiếng: Từ `S02_BRINK`*

> Clara thả chín chiếc thẻ đồng cháy sém lên bàn đá: suốt ba năm, học kỳ nào Thane cũng ra lệnh nấu chảy nồi bàn số bảy, và chính Clara đã tráo thẻ để giữ chiếc nồi ở lại chỗ Wynn.

**S02_A** (10s) — Clara bước tới bàn đá, thả xâu chín chiếc thẻ đồng cháy sém xuống trước mặt hội đồng.

**CLARA:** "Chín học kỳ ông ra lệnh nấu chảy nồi bàn số bảy, Viện trưởng. Chín lần tôi đã tráo thẻ lò nung."

**S02_B** (6s) — Bàn tay Thane khựng cứng trên sợi xích vàng trước ngực, sắc mặt tái đi.

**S02_C** (10s) — Wynn khép môi nhìn Clara bên phải khung hình, Clara khẽ gật đầu đáp lại.

**WYNN (VO):** "Cô ấy gọi tôi là Bàn Tro để tôi không bao giờ đổi nồi. Cô ấy đã mượn tay tôi để giữ nó."

**S02_D** (11s) — Gideon lùi lại một bước khỏi chậu lửa đồng, nhường toàn bộ bàn đá cho Wynn.

**GIDEON:** "Bàn kiểm định thuộc về cô, Ashby. Chứng minh vụ tráo nồi, nhận bồi thường, hoặc tự do rời đi."

**[LỰA CHỌN 7]**
* **7A (Đặt sổ kiểm định lò luyện lên bàn đá)** → `S04_BROADCAST` *(cần cờ FOUNDRY_LEDGER_FOUND: đi 2A)* · khi bị khóa: Cần tra sổ kiểm định lò luyện trước
* **7B (Buộc Thane tự ký trả lại danh hiệu)** → `END_REDEEM` *(cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần nhỏ thuốc thử lên vành nồi nứt trước
* **7C (Nhận giấy xóa nợ rồi rời khỏi học viện)** → `END_BITTERSWEET`

### S04_BROADCAST · Mực gốc dưới thuốc thử · 36s

*Mở sổ kiểm định: Từ `S02_BRINK`, `S02`*

> Wynn mở sổ kiểm định lò luyện trên bàn đá và quét thuốc thử làm hiện lên số hiệu gốc của chiếc nồi dưới chữ ký của Thane. Bị dồn vào chân tường, Thane chỉ tay đổ vấy rằng Gideon cũng đóng dấu duyệt trang sổ đó.

**S04_BROADCAST_A** (8s) — Wynn mở cuốn sổ kiểm định lò luyện đặt phẳng trên bàn đá trung tâm. Mười bậc thầy trong hội đồng rời ghế gỗ, vây quanh bàn đá nhìn xuống trang sổ. Cận nét mực gốc hiện rõ dưới lớp thuốc thử ngay bên cạnh chữ ký của Thane.

**S04_BROADCAST_B** (10s) — Wynn đặt một tay cạnh cuốn sổ kiểm định đang mở, tay kia chỉ thẳng về phía Thane.

**WYNN:** "Chín năm trước ông ghi chiếc nồi số một đã hủy, Viện trưởng, rồi giấu nó vào đống đồ học viên."

**S04_BROADCAST_C** (11s) — Thane chỉ thẳng tay về phía Gideon, mồ hôi rịn trên trán dưới ánh đèn dầu.

**THANE:** "Chính Locke cũng ký kỳ kiểm định đó! Và sao ông ta lại để một kẻ thất bại giữ thánh tích? Hỏi ông ta đi!"

**S04_BROADCAST_D** (7s) — Gideon không đáp lời Thane, chỉ quay từ cuốn sổ sang nhìn thẳng vào Wynn.

**[LỰA CHỌN 8]**
* **8A (Hỏi thẳng Gideon vì sao ông giữ im lặng)** → `S06_BOSS_SHOWDOWN`
* **8B (Đóng sổ lại, lấy giấy xóa nợ rồi đi)** → `END_BITTERSWEET`

### S03_TERMS · Tờ lệnh tịch thu · 36s

*Sau lời tuyên bố: Từ `S03`*

> Bên cạnh bàn kiểm định, Thane đưa tờ lệnh tịch thu và ép Wynn ký nộp lại chiếc nồi sắt ngay tại chỗ. Clara đi ngang qua và nhắc cô nhìn kỹ thứ mình sắp buông tay.

**S03_TERMS_A** (10s) — Thane chìa tờ lệnh tịch thu và cây bút sắt ngay cạnh bàn đá, chắn lối đi.

**THANE:** "Một chữ ký lên lệnh tịch thu thôi, Ashby. Bỏ cái nồi vào giỏ phế phẩm rồi bước ra sạch nợ."

**S03_TERMS_B** (9s) — Wynn khép môi, đứng cách một sải tay nhìn thẳng vào Thane mà chưa chạm tới cây bút.

**WYNN (VO):** "Một chữ ký xóa sạch khoản nợ nổ lò, cùng ba mùa đông tôi gắn bó với bàn luyện."

**S03_TERMS_C** (11s) — Clara đi ngang qua cột đá, dừng lại nửa bước mà không ngoảnh đầu.

**CLARA:** "Nhìn kỹ thứ mình sắp nộp đi, Ashby. Cửa lò nấu chảy mà đóng lại thì không lấy ra được đâu."

**S03_TERMS_D** (6s) — Cây bút sắt nằm giữa Wynn và Thane trên tờ lệnh tịch thu, tay Wynn dừng lại.

**[LỰA CHỌN 9]**
* **9A (Ký lệnh tịch thu và để lại chiếc nồi)** → `END_KARMA` *(khi CHƯA có cờ CRUCIBLE_SEAL_TESTED (1A / 3A / 5B))*
* **9B (Chỉ ra dấu khắc vàng bên trong vành nồi)** → `S02_BRINK` *(cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần nhỏ thuốc thử lên vành nồi nứt trước

### S06_BOSS_SHOWDOWN · Ngọn lửa kiểm định · 40s

*Đối chất con dấu kiểm định: Từ `S04_BROADCAST`*

> Gideon cho biết Thane đã làm giả con dấu của ông; vì không có lệnh khám của viện trưởng để thu hồi chiếc nồi, ông đã âm thầm giữ Wynn ở lại bàn số bảy. Giờ Wynn đặt chiếc nồi lên chậu lửa kiểm định trước toàn hội đồng.

**S06_BOSS_SHOWDOWN_A** (11s) — Gideon tháo chiếc kính lúp đồng đặt lên bàn đá, nhìn thẳng vào Wynn.

**GIDEON:** "Ông ta làm giả con dấu của tôi. Không có lệnh viện trưởng tôi không thể thu hồi nồi, nên tôi đã giữ bàn của cô."

**S06_BOSS_SHOWDOWN_B** (10s) — Wynn khép môi, đứng vững trước chậu lửa đồng, ánh mắt không dao động.

**WYNN (VO):** "Chín trăm vụ nổ làm chai đôi tay tôi, trong khi hai người ở đại sảnh này âm thầm giữ chiếc bàn ấy."

**S06_BOSS_SHOWDOWN_C** (12s) — Thane lùi sát vào lan can gỗ, giọng hạ thấp và run rẩy.

**THANE:** "Ashby, khoan đã. Ta có thể chia ghế sáng lập với cô. Đừng đánh thức chiếc nồi đó trước mặt Hội đồng."

**S06_BOSS_SHOWDOWN_D** (7s) — Wynn đặt chiếc nồi sắt có vết nứt lên trên ngọn lửa của chậu đồng trung tâm.

**[LỰA CHỌN 10]**
* **10A (Đánh thức chiếc nồi và tước ấn của Thane)** → `END_TRUE_SUPREME`
* **10B (Bắt Thane tự thú và đền bù trước hội đồng)** → `END_REDEEM` *(cần cờ CRUCIBLE_SEAL_TESTED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần nhỏ thuốc thử lên vành nồi nứt trước

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Trả lại dây ấn *(Redemption)*

Thane thừa nhận đã trám chì lên chiếc nồi sáng lập và tự tháo dây ấn từ chức để tránh án hình sự. Clara kéo ghế hàng đầu mời Wynn ngồi lại cùng kiểm tra sổ sách chín năm qua.

**END_REDEEM_A** (10s) — Thane tháo sợi xích vàng của viện trưởng đặt lên tờ lệnh tịch thu trên bàn đá.

**THANE:** "Tôi đã phong ấn nồi sáng lập và bắt cô ấy gánh nợ các vụ nổ. Tối nay tôi xin từ chức Viện trưởng."

**END_REDEEM_B** (9s) — Clara tự tay kéo chiếc ghế gỗ hàng đầu ra bên cạnh bàn kiểm định.

**CLARA:** "Tôi cũng giữ cả sổ lò nung đây. Ngồi đi, Wynn. Chúng ta có chín năm sổ sách sai lệch cần sửa lại."

**END_REDEEM_C** (11s) — Wynn khép môi, đặt chiếc nồi sắt lên mặt bàn hàng đầu và ngồi xuống.

**WYNN (VO):** "Ông ta thoát được nhà giam, nhưng không thoát được nỗi nhục. Còn chiếc nồi sáng lập sẽ ở lại trên bàn của tôi."

*Sau kết cục: Quay lại lúc Clara đưa thẻ lò nung → `S02` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Sạch nợ rời đi *(Bittersweet)*

Gideon đóng dấu xóa sạch khoản nợ chín trăm đồng crown cho Wynn. Cô giữ được tự do và bước ra khỏi học viện, nhưng phía sau lưng cô, Thane vẫn đeo dây ấn viện trưởng.

**END_BITTERSWEET_A** (7s) — Gideon đóng con dấu đồng hủy toàn bộ khoản nợ trên tờ lệnh tịch thu.

**END_BITTERSWEET_B** (10s) — Gideon bên trái trao tờ lệnh đã đóng dấu cho Wynn bên phải khi cô đã khoác túi vải lên vai.

**GIDEON:** "Nợ của cô đã hủy và tên cô đã sạch, Ashby. Cô không cần phải rời khỏi Học viện đâu."

**END_BITTERSWEET_C** (12s) — Wynn khép môi đi ra cửa lớn bên trái, phía xa bên phải Thane vẫn đứng giữa các bậc thầy.

**WYNN (VO):** "Tôi bước ra tự do. Sau lưng tôi, Thane vẫn đeo dây ấn viện trưởng, và vật thế thân tiếp theo của ông ta đã chờ sẵn."

*Sau kết cục: Quay lại: mở sổ kiểm định trước hội đồng → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Nộp nồi mà không thử *(Karma)*

Wynn ký tờ lệnh tịch thu để được xóa nợ. Thane lập tức ôm lấy chiếc nồi sắt như báu vật rồi đuổi cô khỏi học viện trước khi trời tối.

**END_KARMA_A** (5s) — Cận ngòi bút sắt ký tên Wynn Ashby lên cuối tờ lệnh tịch thu.

**END_KARMA_B** (9s) — Thane nhấc chiếc nồi sắt khỏi bàn đá, ôm chặt dưới cánh tay rồi quay lưng bước đi.

**THANE:** "Giải tán, Ashby. Chiếc nồi giờ là tài sản của Học viện, và cổng sẽ khóa sau lưng cô lúc hoàng hôn."

**END_KARMA_C** (13s) — Wynn khép môi, đứng một mình giữa đại sảnh đã vắng, nhìn xuống tờ lệnh tịch thu trên bàn đá.

**WYNN (VO):** "Ông ta chưa từng đưa chiếc nồi đó vào lò nấu chảy. Có thứ gì đó ẩn dưới lớp muội than. Tôi phải quay lại thử nó."

*Sau kết cục: Quay lại nhỏ thuốc thử kiểm tra nồi → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Thánh tích thức tỉnh *(True)*

Wynn đổ thuốc thử vào chiếc nồi trên lửa. Lớp chì đen nứt toác và bong ra, để lộ ánh sáng xanh vàng rực rỡ của chiếc nồi sáng lập. Thane bị tước dây ấn viện trưởng, còn Clara mời Wynn mang chiếc nồi lên bàn số một.

**END_TRUE_SUPREME_A** (7s) — Lớp vỏ chì đen nứt toác khỏi đường nối trên thân nồi, ánh lửa xanh vàng bừng sáng từ lòng nồi.

**END_TRUE_SUPREME_B** (10s) — Wynn đứng bên trái ngẩng nhìn Gideon bên phải cạnh chậu lửa đang tỏa sáng.

**WYNN:** "Mẻ thứ chín trăm lẻ một. Chiếc nồi đã thức tỉnh, Chưởng ấn Locke, và tên tôi ở lại bàn số bảy."

**END_TRUE_SUPREME_C** (11s) — Clara bên trái khẽ mỉm cười, Wynn bên phải mỉm cười đáp lại lần đầu tiên giữa đại sảnh.

**CLARA:** "Bàn số một trống rồi đó, Ashby. Sáng mai mang cái nồi xấu xí của cô lên hàng đầu đi."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

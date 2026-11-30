# KỊCH BẢN PHÂN NHÁNH — TAKE OFF THE DRESS: CỞI VÁY CƯỚI RA, HÔM NAY CÔ KHÔNG PHẢI CÔ DÂU

> Bản kịch bản game `GM21` (`kich-ban-game/21_take_off_the_dress`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *TAKE OFF THE DRESS*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Phản bội đám cưới, danh tính ẩn danh, thu nợ nhà nguyện · Mỹ · Charleston · Phản bội lễ cưới và thu hồi tác quyền

**Cơ chế:** kịch bản game GM21 · 14 cảnh, 5 kết cục, 14 lựa chọn · 2 cờ: `original_sampler_checked`, `atelier_invoices_found` · 1 lượt chơi 214–473s (trung vị 335.5s)

**Cấu trúc:** Nhường chiếc váy cưới rồi lặng lẽ ngồi hàng ghế cuối, hay lật đường may chứng minh chính bạn là chủ nhân của nó?

> Một giờ trước lễ cưới ở Charleston, bà Patricia Thorne lột chiếc váy cưới khỏi người Quinn Penrose để mặc cho Clara, cô gái được nhà Thorne giám hộ. Bà không biết Quinn chính là nhà thiết kế ẩn danh của xưởng H. Hale, người đã làm ra chiếc váy này và đang giữ sổ nợ 180.000 đô của nhà Thorne.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `original_sampler_checked` | Cần cho họ thấy mảnh thêu tên mình trong lót váy trước |
| `atelier_invoices_found` | Cần có sổ nợ với ba tấm séc bị trả về trong tay trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Đổi cô dâu trước giờ cử hành"]
    S01 --> C1{"LỰA CHỌN 1: Đổi cô dâu trước giờ cử hành"}
    C1 -->|"1A · Cho họ thấy tên mình thêu trong lót váy (đặt cờ ORIGINAL_SAMPLER_CHECKED)"| S01_INSPECT
    C1 -->|"1B · Đòi Tobias nhìn thẳng mắt mình mà nói"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Mũi kim của H. Hale"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Mũi kim của H. Hale"}
    C2 -->|"2A · Đập cuốn sổ nợ xuống bàn trước mặt Tobias (đặt cờ ATELIER_INVOICES_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Đứng chắn giá váy, rồi đi theo chiếc váy ra nhà nguyện"| S03
    S01_TAUNT["S01_TAUNT · Đóa mộc lan cài tóc"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Đóa mộc lan cài tóc"}
    C3 -->|"3A · Mở lớp lót váy cho họ thấy tên mình (đặt cờ ORIGINAL_SAMPLER_CHECKED)"| S01_INSPECT
    C3 -->|"3B · Đứng chắn trước giá treo váy cưới"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Khoản nợ một trăm tám mươi nghìn"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Khoản nợ một trăm tám mươi nghìn"}
    C4 -->|"4A · Theo chiếc váy ra lễ đài và đòi lại nó (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02_BRINK
    C4 -->|"4B · Để họ khiêng váy ra lễ đài, chờ thời cơ vạch mặt"| S03
    S03["S03 · Hàng ghế cuối"]
    S03 --> C5{"LỰA CHỌN 5: Hàng ghế cuối"}
    C5 -->|"5A · Đi theo Tobias ra sau cột lễ đài"| S03_VESTRY
    C5 -->|"5B · Ngồi lại hàng ghế cuối, nghe Patricia nói"| S03_TERMS
    S01_PRESSURE["S01_PRESSURE · Tiếng chuông mười một giờ"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Tiếng chuông mười một giờ"}
    C6 -->|"6A · Lùi lại để họ đưa váy ra lễ đài"| S03
    C6 -->|"6B · Khoan đã, lật lớp lót thân áo lên xem (đặt cờ ORIGINAL_SAMPLER_CHECKED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Chủ nhân thật sự của chiếc váy"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Chủ nhân thật sự của chiếc váy"}
    C7 -->|"7A · Để Clara nói hết trước cả nhà nguyện (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02
    C7 -->|"7B · Giật sợi chỉ lược đỏ trước mặt các chấp sự (cần cờ ATELIER_INVOICES_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Đứng lại bên lan can khi người dẫn chỗ kéo tới (khi CHƯA có cờ ATELIER_INVOICES_FOUND (2A))"| S02_STAND
    S03_VESTRY["S03_VESTRY · Sau cột lễ đài"]
    S03_VESTRY --> C8{"LỰA CHỌN 8: Sau cột lễ đài"}
    C8 -->|"8A · Ký giấy từ bỏ vì anh ấy xin (khi CHƯA có cờ ORIGINAL_SAMPLER_CHECKED (1A / 3A / 6B / 9D))"| END_KARMA
    C8 -->|"8B · Rút tay ra, quay lại đối mặt Patricia"| S03_TERMS
    C8 -->|"8C · Bỏ Tobias lại, một mình bước lên lễ đài (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02_BRINK
    S03_TERMS["S03_TERMS · Đê may, kéo và chữ ký"]
    S03_TERMS --> C9{"LỰA CHỌN 9: Đê may, kéo và chữ ký"}
    C9 -->|"9A · Ký giấy, trao đê may và kéo, lùi về ghế cuối (khi CHƯA có cờ ORIGINAL_SAMPLER_CHECKED (1A / 3A / 6B / 9D))"| END_KARMA
    C9 -->|"9B · Bước lên lễ đài, lật lót váy cho cả nhà nguyện thấy (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02_BRINK
    C9 -->|"9C · Gật đầu để Clara lên tiếng trước (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02
    C9 -->|"9D · Gập nếp lót váy ngay khi Patricia còn cầm bút (đặt cờ ORIGINAL_SAMPLER_CHECKED · khi CHƯA có cờ ORIGINAL_SAMPLER_CHECKED (1A / 3A / 6B / 9D))"| S03_LINING
    S02["S02 · Cô dâu gán nợ"]
    S02 --> C10{"LỰA CHỌN 10: Cô dâu gán nợ"}
    C10 -->|"10A · Giật sợi chỉ lược đỏ trước mặt các chấp sự (cần cờ ATELIER_INVOICES_FOUND: đi 2A)"| S04_BROADCAST
    C10 -->|"10B · Bắt Tobias nói thật trước nhà nguyện (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| END_REDEEM
    C10 -->|"10C · Nhận ngân phiếu trắng của Tobias, mang váy rời Charleston"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Sợi chỉ lược đỏ"]
    S04_BROADCAST --> C11{"LỰA CHỌN 11: Sợi chỉ lược đỏ"}
    C11 -->|"11A · Rút kéo ra: giữ váy hay cứu Clara"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Giơ cuống séc lên, chờ Tobias lên tiếng (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| END_REDEEM
    S02_STAND["S02_STAND · Đứng lại bên lan can"]
    S02_STAND --> C12{"LỰA CHỌN 12: Đứng lại bên lan can"}
    C12 -->|"12A · Gạt ngân phiếu đi, để Clara lên tiếng (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02
    C12 -->|"12B · Nhận ngân phiếu trắng của Tobias, mang váy rời Charleston"| END_BITTERSWEET
    S03_LINING["S03_LINING · Nếp lót dưới ngòi bút"]
    S03_LINING --> C13{"LỰA CHỌN 13: Nếp lót dưới ngòi bút"}
    C13 -->|"13A · Mang nếp lót đang mở lên lễ đài cho mọi hàng ghế thấy (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02_BRINK
    C13 -->|"13B · Gật đầu để Clara lên tiếng trước (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| S02
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Lưỡi kéo trên đường may"]
    S06_BOSS_SHOWDOWN --> C14{"LỰA CHỌN 14: Lưỡi kéo trên đường may"}
    C14 -->|"14A · Cắt thân áo, mất tài sản bảo đảm 180.000 đô để cứu Clara"| END_TRUE_SUPREME
    C14 -->|"14B · Hạ kéo xuống, đánh cược Tobias tự gỡ chỉ và nhận nợ (cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)"| END_REDEEM
    C14 -->|"14C · Gỡ chỉ cho Clara, mặc váy, để bảo vệ giật mất sổ nợ và bằng chứng"| END_BRIDE_RECLAIMED
    END_KARMA(["SPECIAL ENDING · Ngồi nhìn từ ghế cuối"])
    END_REDEEM(["REDEMPTION ENDING · Giữ nguyên đường kim"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Thu tiền rồi rời Charleston"])
    END_TRUE_SUPREME(["TRUE ENDING · Cắt chỉ giải thoát Clara"])
    END_BRIDE_RECLAIMED(["SPECIAL ENDING · Cô dâu bước ra"])
```

### Tuyến nhân vật
* **Quinn:** Nhà thiết kế váy cưới ẩn danh H. Hale / Nữ chính
* **Tobias:** Chú rể nhà Thorne, đồng lõa đổi cô dâu trước giờ cử hành
* **Patricia:** Bà chủ nhà Thorne, ép Quinn nhường váy cưới để gán nợ
* **Clara:** Cô gái được nhà Thorne giám hộ, bị ép làm cô dâu thay thế để cứu gia đình

**Chủ đề:** Thứ bạn tự tay khâu từng mũi kim không ai có quyền bắt bạn nhường lại

---

### S01 · Đổi cô dâu trước giờ cử hành · 44s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Một giờ trước lễ cưới, Patricia cắt nhãn H. HALE ở cổ chiếc váy Quinn đang mặc rồi lột nó khỏi người cô. Tobias đứng sau bà, tay đặt lên tờ giấy từ bỏ chiếc váy kèm 5.000 đô, nói quỹ của Clara sẽ trả khoản thế chấp cho các chấp sự khi cô ấy cưới; Patricia treo váy lên giá đồng, bảo cắt nhãn để các chấp sự khỏi hỏi ai may váy, và bắt nới eo cho Clara, người được bà giám hộ.

**S01_A** (8s) — Patricia bên trái cắt nhãn thêu chữ H. HALE vàng ở cổ váy Quinn đang mặc; Quinn bên phải đứng cứng đờ, trâm mộc lan trắng cài búi tóc thấp. Patricia bên trái nhón nhãn đã cắt giữa hai ngón; Quinn bên phải trong váy áp bàn tay lên đường may eo bên trong, mắt nhìn ra cửa.

**PATRICIA:** "Cởi chiếc váy ra đi cưng. Hôm nay cô không phải cô dâu."

**S01_E** (4s) — Tobias đứng cạnh bàn trang điểm sau vai Patricia, một tay đặt phẳng lên tờ giấy từ bỏ, mắt nhìn sàn nhà chứ không nhìn Quinn. Quinn trong váy cưới nhìn Tobias, môi khép, cằm ngẩng.

**S01_B** (9s) — Quinn khép môi, trong váy lụa kem bước ra từ mép bình phong khi Patricia treo chiếc váy cưới lên giá đồng. Quinn khép môi, nhặt nhãn H. Hale từ sàn và nhét vào túi dụng cụ da, cán đen của cây kéo bạc lộ ở miệng túi.

**QUINN (VO):** "Ba năm, Tobias không biết ai may chiếc váy đó. Tôi đã khâu tên mình vào bên trong."

**S01_C** (12s) — Tobias đặt giấy từ bỏ váy cưới lên bàn trang điểm. Cận mặt giấy từ bỏ: số tiền năm nghìn đô và dòng chữ từ bỏ mọi quyền với chiếc váy.

**TOBIAS:** "Quỹ của Clara trả nợ thế chấp cho chấp sự khi cô ấy cưới. Ký giấy, nhận năm nghìn."

**S01_D** (11s) — Patricia bên trái nắm khuỷu tay Clara dẫn lại gần giá đồng, Clara bên phải cúi mặt. Patricia chạm vào tay áo ren của chiếc váy cưới trên giá đồng.

**PATRICIA:** "Tôi cắt nhãn để chấp sự khỏi hỏi ai may váy. Nới eo cho Clara, người tôi giám hộ."

**[LỰA CHỌN 1]**
* **1A (Cho họ thấy tên mình thêu trong lót váy)** → `S01_INSPECT` *(đặt cờ ORIGINAL_SAMPLER_CHECKED)*
* **1B (Đòi Tobias nhìn thẳng mắt mình mà nói)** → `S01_TAUNT`

### S01_INSPECT · Mũi kim của H. Hale · 44s

*Lật đường lót váy: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Quinn lật nếp lụa ẩn bên trong eo váy, lộ mảnh thêu tay mang tên thật của cô. Patricia tóm cổ tay cô, rồi chối rằng một cái tên khâu trong lớp lót chẳng chứng minh được gì; Tobias đứng đó không hề ngạc nhiên.

**S01_INSPECT_A** (8s) — Quinn khép môi, máy lướt từ sợi chỉ lược đỏ ở eo lên hàng lỗ kim trống ở cổ váy nơi nhãn bị cắt, rồi tới tay cô gập lớp lót ở eo váy xuống. Cận mảnh lụa thêu tên nghề Quinn Hale ở mặt trong đường lót.

**QUINN (VO):** "Chỉ lược đỏ là chưa xong. Váy là tài sản bảo đảm đến khi nhà Thorne trả 180.000 đô."

**S01_INSPECT_B** (9s) — Patricia bên trái tóm cổ tay Quinn bên phải, kéo tay cô ra khỏi đường may. Patricia thoáng liếc chữ thêu vàng, tay lỏng một nhịp rồi siết lại.

**PATRICIA:** "Đừng kéo chỉ! Xưởng Savannah mất tám tháng mới làm xong chiếc váy này cho nhà tôi."

**S01_INSPECT_C** (10s) — Quinn khép môi, gỡ từng ngón tay Patricia khỏi cổ tay mình. Quinn khép môi, mắt dán vào Patricia.

**QUINN (VO):** "Savannah chỉ là địa chỉ thư. Hale là họ mẹ tôi, không phải họ tôi dùng ở đây."

**S01_INSPECT_D** (8s) — Quinn đặt tay lên túi dụng cụ da cạnh ghế; cán đen của kéo bạc và gáy sổ da đỏ sẫm lộ ở miệng túi.

**QUINN:** "Bà chưa từng gặp H. Hale, Patricia. H. Hale ấy đã ngồi ở bàn ăn nhà bà suốt ba năm."

**S01_INSPECT_E** (9s) — Patricia chỉnh khóa vòng ngọc trai, lấy lại vẻ tự chủ. Tobias không hề ngạc nhiên, mắt cụp xuống.

**PATRICIA:** "Ai cũng khâu được một cái tên vào lớp lót qua đêm, Quinn. Chẳng chứng minh được gì."

**[LỰA CHỌN 2]**
* **2A (Đập cuốn sổ nợ xuống bàn trước mặt Tobias)** → `S01_CLUE_HUB` *(đặt cờ ATELIER_INVOICES_FOUND)*
* **2B (Đứng chắn giá váy, rồi đi theo chiếc váy ra nhà nguyện)** → `S03`

### S01_TAUNT · Đóa mộc lan cài tóc · 34s

*Chất vấn Tobias: Từ `S01`*

> Bị ép nới váy cho Clara, Quinn quỳ ghim gấu váy trước hai vị khách đứng ở cửa, kim đâm vào đầu ngón tay. Cô rút đóa mộc lan khỏi tóc đặt xuống bàn; Tobias chỉ nhặt hoa lên rồi đặt xuống, và thừa nhận các chấp sự giữ khoản thế chấp đang ngồi ngoài kia nên anh buộc phải cưới Clara.

**S01_TAUNT_A** (7s) — Quinn quỳ ghim gấu váy cho vừa chiều cao Clara trước hai vị khách đứng ở cửa; Clara đứng bất động, mắt nhìn xuống. Cận mũi ghim đâm vào đầu ngón tay Quinn, một chấm đỏ nhỏ trên ren trắng.

**S01_TAUNT_B** (9s) — Quinn đứng dậy, rút trâm mộc lan trắng khỏi búi tóc, đặt xuống mặt bàn trang điểm khi nói với Tobias.

**QUINN:** "Anh từng nói cưới em trong nhà kho cũng được. Giờ anh còn không dám nhìn em."

**S01_TAUNT_C** (11s) — Tobias nhìn xuống sàn, chỉnh lại cổ tay áo. Ngón tay Tobias nhặt đóa mộc lan lên rồi đặt xuống mà không nhìn.

**TOBIAS:** "Chấp sự giữ thế chấp đang ngồi ngoài. Anh cần một đám cưới cứu được căn nhà."

**S01_TAUNT_D** (7s) — Quinn khép môi, cài lại trâm mộc lan vào búi tóc thấp rồi quay sang nhìn chiếc váy trên giá đồng.

**QUINN (VO):** "Đóa mộc lan đó là món quà đầu tiên của anh ấy. Nó bền hơn lời hứa của anh ấy."

**[LỰA CHỌN 3]**
* **3A (Mở lớp lót váy cho họ thấy tên mình)** → `S01_INSPECT` *(đặt cờ ORIGINAL_SAMPLER_CHECKED)*
* **3B (Đứng chắn trước giá treo váy cưới)** → `S01_PRESSURE`

### S01_CLUE_HUB · Khoản nợ một trăm tám mươi nghìn · 33s

*Mở sổ nợ: Từ `S01_INSPECT`*

> Quinn mở sổ nợ gốc của xưởng H. Hale: hai cuống séc của công ty tàu biển nhà Thorne ký T. Thorne, cuống thứ ba gập dưới ghim, tất cả đều bị trả về, nợ 180.000 đô quá hạn. Tobias tái mặt rồi chồm tay đòi khép sổ lại.

**S01_CLUE_HUB_A** (8s) — Quinn khép môi, mở sổ nợ bọc da trên mặt bàn. Cận con dấu quá hạn đỏ thẫm; hai cuống séc ký T. Thorne, cuống thứ ba gập dưới ghim.

**QUINN (VO):** "Ba tấm séc bị trả về của Thorne Shipping. Một trăm tám mươi nghìn đô còn nợ quá hạn."

**S01_CLUE_HUB_B** (6s) — Tobias tái mặt khi nhìn thấy cuống séc bị trả về. Tobias chồm tay đến sổ; tay Quinn đập phẳng lên bìa, ghim cổ tay anh.

**S01_CLUE_HUB_C** (10s) — Tobias hạ giọng, liếc ra cửa và nhìn cuốn sổ nợ đang mở.

**TOBIAS:** "Mẹ bảo tiền cọc đã đủ. Cất sổ đi trước khi các chấp sự giữ khoản thế chấp bước vào."

**S01_CLUE_HUB_D** (9s) — Quinn khép sổ nợ ngay trước tay Tobias.

**QUINN:** "Cọc mười phần trăm chỉ mua bản vẽ, Tobias. Chưa trả đủ, mọi sợi chỉ là của tôi."

**[LỰA CHỌN 4]**
* **4A (Theo chiếc váy ra lễ đài và đòi lại nó)** → `S02_BRINK` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **4B (Để họ khiêng váy ra lễ đài, chờ thời cơ vạch mặt)** → `S03`

### S03 · Hàng ghế cuối · 34s

*Ra gian nhà nguyện: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Chiếc váy cưới trên giá đồng đã được đặt cạnh lan can lễ đài để làm lễ ban phước lúc trưa. Patricia tháo dải lụa ngà thêu chữ Q của Quinn ở ghế đầu, chỉ cô xuống hàng ghế cuối và bảo cô ngồi chỗ bà nhìn thấy; người gõ chuông kéo dây; trên bậc lễ đài bà khâu hàng chỉ đen dày xuyên lớp ren eo thân áo váy vào đai eo váy xanh của Clara, nói thẳng: không cưới thì không có quỹ, con không rời váy trước trưa. Tobias ra hiệu từ sau một chiếc cột gỗ.

**S03_A** (5s) — Toàn cảnh nhà nguyện đông khách, Quinn đi bên trái, Patricia chỉ về hàng ghế cuối bên phải. Khách ngồi quay đầu thì thầm sau bàn tay.

**S03_B** (9s) — Cận dải lụa trắng ngà thêu chữ Q vàng ở một đầu rơi xuống mặt ghế gỗ gụ. Quinn khép môi, quai túi dụng cụ da vắt trên vai, dừng lại cạnh hàng ghế cuối.

**QUINN (VO):** "Dải lụa ngà của tôi vẫn buộc ở hàng ghế đầu. Patricia tháo nó ra mà không chớp mắt."

**S03_C** (7s) — Patricia đứng gần lan can lễ đài, hạ giọng nói với Quinn, khách phía sau đang ngồi.

**PATRICIA:** "Trưa nay váy được ban phước, rồi Clara mặc. Ngồi chỗ tôi nhìn thấy cô."

**S03_D** (4s) — Quinn nhìn dọc lối đi về phía chiếc váy cưới trên giá đồng; ở mép khung, bàn tay Tobias vẫy từ sau cột gỗ.

**S03_E** (9s) — Patricia bên trái khâu chỉ đen dày xuyên đường ren eo thân áo váy và đai eo váy xanh của Clara, nói khẽ; Clara bên phải đứng cứng đờ, mắt nhìn xuống. Cận bàn tay kéo căng chỉ đen xuyên đường ren eo thân áo váy và đai eo váy xanh, một hàng mũi chỉ đen đã chạy ngang.

**PATRICIA:** "Đứng yên, Clara. Không cưới là không có quỹ. Con không rời váy này trước trưa."

**[LỰA CHỌN 5]**
* **5A (Đi theo Tobias ra sau cột lễ đài)** → `S03_VESTRY`
* **5B (Ngồi lại hàng ghế cuối, nghe Patricia nói)** → `S03_TERMS`

### S01_PRESSURE · Tiếng chuông mười một giờ · 36s

*Chắn trước giá váy: Từ `S01_TAUNT`*

> Chuông nhà nguyện điểm mười một giờ. Patricia mở rộng cửa cho hai bảo vệ vào, bóp chặt bắp tay Clara, rồi một bảo vệ siết khuỷu tay Quinn. Bà ra điều kiện: tự đi ra lối vườn hoặc bị bảo vệ mời ra.

**S01_PRESSURE_A** (7s) — Patricia đứng bên trái mở rộng cửa, hai bảo vệ không tên bước vào ngưỡng cửa, Clara đứng bên phải trong bóng hành lang. Tay Patricia bóp chặt bắp tay Clara, Clara co người lại.

**S01_PRESSURE_B** (10s) — Patricia chạm khóa vòng ngọc trai, giọng lạnh.

**PATRICIA:** "Chuông mười một giờ đang điểm rồi. Tự đi ra lối vườn, hoặc bảo vệ sẽ mời cô ra."

**S01_PRESSURE_C** (9s) — Quinn khép môi, đứng chắn giữa giá váy và hai bảo vệ, một tay đặt lên thanh đồng của giá, lắng nghe tiếng chuông.

**QUINN (VO):** "Hai trăm khách đang chờ ngoài kia. Không bằng chứng, tôi chỉ là cô dâu bị bỏ rơi."

**S01_PRESSURE_D** (10s) — Patricia cầm giấy từ bỏ váy cưới chìa ra cạnh giá đồng. Bàn tay bảo vệ siết khuỷu tay Quinn, mắt cô vẫn dán vào chiếc váy.

**PATRICIA:** "Ký giấy từ bỏ rồi cầm năm nghìn đô đi, Quinn, để chúng tôi đẩy váy ra lễ đài."

**[LỰA CHỌN 6]**
* **6A (Lùi lại để họ đưa váy ra lễ đài)** → `S03`
* **6B (Khoan đã, lật lớp lót thân áo lên xem)** → `S01_INSPECT` *(đặt cờ ORIGINAL_SAMPLER_CHECKED)*

### S02_BRINK · Chủ nhân thật sự của chiếc váy · 40s

*Lật mảnh thêu gốc: Từ `S01_CLUE_HUB`, `S03_VESTRY`, `S03_TERMS`, `S03_LINING`*

> Quinn bước lên lễ đài với túi dụng cụ trên vai, lật lớp lót eo váy cho cả hàng ghế đầu thấy mảnh thêu tên mình. Patricia gọi nhân viên dẫn chỗ cản mà Tobias không nhúc nhích. Clara nói Patricia đã khâu đai eo váy cô vào lớp ren thân áo váy cưới và sẽ đuổi bà ngoại cô nếu cô bỏ đi, rồi bước ra chặn Tobias.

**S02_BRINK_A** (6s) — Máy theo Quinn, túi dụng cụ da trên vai, bước dọc lối giữa qua hàng ghế đầu của gia đình, dải lụa ngà thêu chữ Q vàng nằm lỏng trên băng ghế, tới giá váy đã đẩy sẵn đến lan can lễ đài; khách hai bên quay lại. Bàn tay người dẫn chỗ không tên nắm khuỷu tay cô; cô hất ra mà không dừng bước.

**S02_BRINK_B** (10s) — Quinn lật đường lót thân áo váy tại lễ đài, giơ rõ mảnh lụa thêu gốc. Cận dòng chữ vàng DESIGNED BY QUINN HALE.

**QUINN:** "Nhìn vào đường may eo đi. Mảnh lụa đó thêu tên tôi. Tôi chính là Maison H. Hale."

**S02_BRINK_C** (5s) — Một bà khách ôm chuỗi ngọc, một chấp sự đứng dậy khỏi ghế đầu.

**S02_BRINK_D** (9s) — Patricia bước vội tới lan can, giọng cao vút trước mặt khách. Tobias đứng yên, không gọi ai.

**PATRICIA:** "Cô lén khâu nhãn vào váy nhà tôi! Tobias, gọi người dẫn chỗ, mau lên!"

**S02_BRINK_E** (10s) — Clara giơ tay lên chặn, nhìn thẳng về phía Tobias. Clara bên trái bước chắn giữa giá váy và Tobias bên phải, tay giơ lên; đai eo váy xanh của cô khâu vào đường ren eo thân áo váy cưới.

**CLARA:** "Tobias, nhìn đi. Patricia khâu em vào váy này. Bà ấy sẽ đuổi bà em nếu em bỏ đi."

**[LỰA CHỌN 7]**
* **7A (Để Clara nói hết trước cả nhà nguyện)** → `S02` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **7B (Giật sợi chỉ lược đỏ trước mặt các chấp sự)** → `S04_BROADCAST` *(cần cờ ATELIER_INVOICES_FOUND: đi 2A)* · khi bị khóa: Cần có sổ nợ với ba tấm séc bị trả về trong tay trước
* **7C (Đứng lại bên lan can khi người dẫn chỗ kéo tới)** → `S02_STAND` *(khi CHƯA có cờ ATELIER_INVOICES_FOUND (2A))*

### S03_VESTRY · Sau cột lễ đài · 34s

*Đi theo Tobias: Từ `S03`*

> Sau chiếc cột gỗ gụ, Tobias nắm cổ tay Quinn, xin cô cùng bỏ đi để để các chấp sự giữ căn nhà. Quinn bảo anh nói đủ to cho mẹ nghe; nghe tiếng giày Patricia, anh buông tay cô như bị bỏng, quay sang xin cô ký giấy từ bỏ và để lại chiếc nhẫn đê may bạc cùng kéo. Clara đứng ở bậc thềm, lặng lẽ chứng kiến.

**S03_VESTRY_A** (6s) — Máy bám theo Tobias nắm cổ tay Quinn kéo cô ra sau cột gỗ, khuất tầm mắt khách. Đóa mộc lan trắng ở ve áo Tobias rung theo nhịp thở.

**S03_VESTRY_B** (10s) — Tobias cúi sát, mắt xanh nhạt nhìn thẳng Quinn. Mặt Quinn dịu lại, chiếc nhẫn đê may bạc chạm cổ tay áo anh.

**TOBIAS:** "Anh không thể cưới Clara. Đi cùng anh ngay bây giờ, để các chấp sự giữ căn nhà."

**S03_VESTRY_C** (8s) — Quinn nhìn thẳng vào mắt Tobias, giọng đều.

**QUINN:** "Vậy thì nói đủ to để mẹ anh nghe thấy."

**S03_VESTRY_D** (10s) — Tobias bên trái vừa buông tay Quinn, giật tay lại như bị bỏng rồi lùi một bước; Clara bên phải đứng sát giá váy trong chiếc váy xanh, im lặng nhìn. Quinn xoay đê may bạc, ánh mắt cứng lại.

**TOBIAS:** "Làm ơn. Ký giấy từ bỏ, để lại đê may bạc và kéo, Quinn. Chỉ một việc này vì anh."

**[LỰA CHỌN 8]**
* **8A (Ký giấy từ bỏ vì anh ấy xin)** → `END_KARMA` *(khi CHƯA có cờ ORIGINAL_SAMPLER_CHECKED (1A / 3A / 6B / 9D))*
* **8B (Rút tay ra, quay lại đối mặt Patricia)** → `S03_TERMS`
* **8C (Bỏ Tobias lại, một mình bước lên lễ đài)** → `S02_BRINK` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước

### S03_TERMS · Đê may, kéo và chữ ký · 35s

*Sau khi xuống ghế cuối: Từ `S03`, `S03_VESTRY`*

> Ở lối đi bên hông nhà nguyện, Patricia ép Quinn ký giấy từ bỏ và giao lại đê may cùng cây kéo để cô không gỡ được mũi chỉ nào, vì không muốn ầm ĩ trước hai trăm khách. Clara đứng bất động sát giá váy, đai eo váy xanh của cô bị khâu chỉ đen vào đường ren eo thân áo; cô cảnh báo Quinn rồi bị Patricia siết cổ tay. Ai chưa lật lớp lót vẫn còn một lối: gập nếp lót ngay khi Patricia còn cầm bút.

**S03_TERMS_A** (12s) — Patricia chìa bút máy và giấy từ bỏ ở lối đi bên hông, chặn bậc thềm. Ngón tay Patricia gập bàn tay Quinn quanh cây bút.

**PATRICIA:** "Ký đi. Đê may và kéo ở lại với tôi, cô khỏi gỡ chỉ. Đừng ầm ĩ trước hai trăm khách."

**S03_TERMS_B** (8s) — Quinn khép môi, nhìn từ cây bút xuống đê may trên ngón tay mình.

**QUINN (VO):** "Đê may, kéo, chữ ký. Sổ nợ ghi họ nợ 180.000 đô; tài sản bảo đảm sẽ thành của họ."

**S03_TERMS_C** (9s) — Clara đứng sát giá váy trên bậc thềm lễ đài, đai eo váy xanh của cô khâu vào đường ren eo thân áo, liếc sợ hãi về phía Patricia rồi nói rất khẽ. Patricia siết cổ tay Clara, Clara im bặt.

**CLARA:** "Đừng ký giấy từ bỏ đó. Chị không nợ nhà này sự im lặng hay chiếc váy kia."

**S03_TERMS_D** (6s) — Giấy từ bỏ nằm giữa Quinn bên trái và Patricia bên phải, tay Quinn xoay đê may mà chưa đưa ra.

**[LỰA CHỌN 9]**
* **9A (Ký giấy, trao đê may và kéo, lùi về ghế cuối)** → `END_KARMA` *(khi CHƯA có cờ ORIGINAL_SAMPLER_CHECKED (1A / 3A / 6B / 9D))*
* **9B (Bước lên lễ đài, lật lót váy cho cả nhà nguyện thấy)** → `S02_BRINK` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **9C (Gật đầu để Clara lên tiếng trước)** → `S02` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **9D (Gập nếp lót váy ngay khi Patricia còn cầm bút)** → `S03_LINING` *(đặt cờ ORIGINAL_SAMPLER_CHECKED · khi CHƯA có cờ ORIGINAL_SAMPLER_CHECKED (1A / 3A / 6B / 9D))*

### S02 · Cô dâu gán nợ · 28s

*Clara lên tiếng: Từ `S03_TERMS`, `S03_LINING`, `S02_BRINK`, `S02_STAND`*

> Clara tháo nhẫn đặt lên lan can, tiết lộ Patricia dọa đuổi bà ngoại ruột của cô khỏi nhà nếu cô không chịu làm cô dâu hôm nay, và đã khâu đai eo váy cô vào lớp ren thân áo váy cưới để cô không bỏ đi. Tobias lùi lại, chìa tờ ngân phiếu bồi thường ra cho Quinn, còn Patricia nửa đứng dậy thì bị một chấp sự giữ tay áo. Clara bảo Quinn lấy lại chiếc váy.

**S02_A** (11s) — Clara quay về phía khách, tháo nhẫn đặt lên lan can gỗ gụ. Cận bàn tay Clara áp lên hàng chỉ đen dày khâu đai eo váy xanh của cô vào đường ren eo thân áo váy cưới trên giá.

**CLARA:** "Em không muốn chú rể của chị! Bà ta dọa đuổi bà em nếu em không làm cô dâu hôm nay."

**S02_B** (10s) — Tobias lùi nửa bước, không dám nhìn hàng ghế chấp sự, rồi rút tờ ngân phiếu xanh nhạt gập đôi chìa về phía Quinn bằng bàn tay run, giọng thì thào. Patricia nửa đứng dậy ở hàng ghế đầu, miệng há ra, bàn tay một chấp sự không tên đặt lên tay áo giữ bà lại.

**TOBIAS:** "Đây là ngân phiếu trắng, Quinn. Ghi con số nào cũng được, chấp sự không hay biết."

**S02_D** (7s) — Clara ngẩng cằm đứng sát giá đồng, đai eo váy xanh khâu vào đường ren eo thân áo, mắt nhìn thẳng Quinn.

**CLARA:** "Lấy lại đi, Quinn. Nó chưa bao giờ là váy của em. Em không chịu bị khâu vào nó nữa."

**[LỰA CHỌN 10]**
* **10A (Giật sợi chỉ lược đỏ trước mặt các chấp sự)** → `S04_BROADCAST` *(cần cờ ATELIER_INVOICES_FOUND: đi 2A)* · khi bị khóa: Cần có sổ nợ với ba tấm séc bị trả về trong tay trước
* **10B (Bắt Tobias nói thật trước nhà nguyện)** → `END_REDEEM` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **10C (Nhận ngân phiếu trắng của Tobias, mang váy rời Charleston)** → `END_BITTERSWEET`

### S04_BROADCAST · Sợi chỉ lược đỏ · 34s

*Giật chỉ lược đỏ: Từ `S02_BRINK`, `S02`*

> Quinn giật sợi chỉ lược đỏ ở eo váy: lớp ren ngoài rã khỏi thân áo váy trước mặt các chấp sự, vì váy chưa trả tiền thì chưa hoàn thiện; Tobias lập tức chìa tờ ngân phiếu để dàn xếp. Patricia đổ lỗi cho Tobias về mấy tấm séc, nhưng cuống séc thứ ba Quinn rút ra mang chữ ký P. Thorne.

**S04_BROADCAST_A** (7s) — Tay Quinn kéo sợi chỉ lược đỏ dọc đường may eo, sợi chỉ căng lên rồi bật ra. Các mảnh ren ngoài trượt khỏi thân áo váy trên giá đồng, các chấp sự đứng dậy khỏi ghế đầu.

**S04_BROADCAST_B** (11s) — Quinn đứng cạnh giá váy, tay cầm đầu sợi chỉ đỏ, lớp ren buông thõng sau lưng. Tobias tái mặt, tay phải đẩy tờ ngân phiếu xanh nhạt gập đôi dọc lan can về phía Quinn.

**QUINN:** "Nhà bà chưa trả tiền lớp ren này. Chưa trả là chưa xong. Trả đi, tôi khâu lại."

**S04_BROADCAST_C** (9s) — Patricia chỉ thẳng tay vào Tobias, mặt đỏ bừng. Ngón tay Quinn rút cuống séc thứ ba khỏi ghim của cuốn sổ kẹp dưới tay.

**PATRICIA:** "Tobias ký mấy tấm séc đó, không phải tôi! Hỏi nó xem tiền cọc đã đi đâu!"

**S04_BROADCAST_D** (7s) — Quinn giơ cuống séc thứ ba lên ngang mặt, chữ ký mực xanh P. Thorne hiện rõ giữa hai ngón tay cô. Patricia tái mặt bên trái, Tobias bên phải nhìn mẹ, một chấp sự đứng dậy phía sau.

**QUINN:** "Vậy chữ ký này của ai, Patricia?"

**[LỰA CHỌN 11]**
* **11A (Rút kéo ra: giữ váy hay cứu Clara)** → `S06_BOSS_SHOWDOWN`
* **11B (Giơ cuống séc lên, chờ Tobias lên tiếng)** → `END_REDEEM` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước

### S02_STAND · Đứng lại bên lan can · 15s

*Giữ vị trí ở lan can: Từ `S02_BRINK`*

> Người dẫn chỗ do Patricia gọi tới nắm khuỷu tay Quinn; cô hất ra và đứng yên bên lan can khi một chấp sự đứng dậy. Tobias lách tới, đẩy tờ ngân phiếu xanh nhạt gập đôi dọc lan can rồi hạ giọng bảo cô nói con số.

**S02_STAND_A** (6s) — Bàn tay người dẫn chỗ không tên trượt khỏi khuỷu tay Quinn khi một chấp sự không tên đứng dậy ở hàng ghế đầu; Quinn bên trái vẫn đứng yên bên lan can. Tobias đẩy tờ ngân phiếu xanh nhạt gập đôi dọc lan can về phía ống kính, chữ ký còn trống ở nếp gập.

**S02_STAND_B** (9s) — Tobias hạ giọng nói sát lan can, mắt liếc ra hàng ghế chấp sự.

**TOBIAS:** "Em nói con số đi, Quinn. Cầm ngân phiếu và váy, lặng lẽ ra đi."

**[LỰA CHỌN 12]**
* **12A (Gạt ngân phiếu đi, để Clara lên tiếng)** → `S02` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **12B (Nhận ngân phiếu trắng của Tobias, mang váy rời Charleston)** → `END_BITTERSWEET`

### S03_LINING · Nếp lót dưới ngòi bút · 13s

*Gập nếp lót: Từ `S03_TERMS`*

> Patricia còn đang chìa bút thì Quinn gập nếp lót ở eo váy xuống: mảnh lụa thêu chữ vàng DESIGNED BY QUINN HALE lộ ra giữa lối đi. Tay Patricia khựng lại trên cây bút; Quinn không nói gì, để lớp lót tự lên tiếng, còn khách trong các hàng ghế chưa ai nhìn thấy.

**S03_LINING_A** (6s) — Ngón cái Quinn gập nếp lót ở eo váy xuống, mảnh lụa thêu chữ vàng lộ ra; khuôn mặt cô vẫn trong khung. Tay Patricia khựng lại giữa chừng trên cây bút máy, mắt bà dán vào mảnh lụa ngoài khung hình.

**S03_LINING_B** (7s) — Quinn khép môi đứng cạnh giá váy ở lối bên hông, một tay giữ nếp lót gập, mảnh lụa thêu vàng lộ ra sau ngón tay; khách ngồi trong các hàng ghế vẫn nhìn về lễ đài, chưa ai nhìn sang.

**QUINN (VO):** "Ở đây không ai biết tôi họ Hale. Tôi để lớp lót lên tiếng."

**[LỰA CHỌN 13]**
* **13A (Mang nếp lót đang mở lên lễ đài cho mọi hàng ghế thấy)** → `S02_BRINK` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **13B (Gật đầu để Clara lên tiếng trước)** → `S02` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước

### S06_BOSS_SHOWDOWN · Lưỡi kéo trên đường may · 39s

*Rút kéo thợ may: Từ `S04_BROADCAST`*

> Quinn rút cây kéo bạc khắc H. HALE khỏi túi dụng cụ, cuốn sổ nợ kẹp dưới nách. Tobias nhận mình đã ký hai tấm séc và thú nhận biết cô là H. Hale từ tháng Ba, từ lần séc đầu bị trả về. Patricia đã khâu đai eo váy Clara thẳng vào lớp ren thân áo bằng chỉ đen, sát người cô: không thể cắt chỉ mà không đụng Clara, chỉ có nhát kéo xuyên thân áo là cứu cô ngay, nhưng nó hủy đường may, tức tài sản bảo đảm 180.000 đô của Quinn. Patricia đe dọa, hai bảo vệ bước lên lối giữa. Cắt: Clara tự do ngay nhưng Quinn mất váy. Hạ kéo: giữ được váy nhưng đánh cược vào Tobias khi bảo vệ đang tiến lại. Tự gỡ chỉ và mặc váy: gỡ chỉ mất mười phút mà bảo vệ chỉ cho cô mười giây, nên họ giật mất cuốn sổ nợ khỏi nách cô, váy mang sẹo chỉ vội, và cuống séc P. Thorne cũng bị xé.

**S06_BOSS_SHOWDOWN_A** (5s) — Tay Quinn rút cây kéo bạc khắc H. HALE ra khỏi túi dụng cụ da. Quinn nâng kéo lên ngang ngực, đê may bạc kẹp ở quai kéo, cuốn sổ nợ đóng kín kẹp dưới tay kia, khách hít vào.

**S06_BOSS_SHOWDOWN_B** (10s) — Tobias bấu chặt lan can lễ đài, mồ hôi lấm tấm trên trán. Quinn khép môi, mắt không chớp, nghe lời thú nhận.

**TOBIAS:** "Anh ký hai tấm. Anh biết em là H. Hale từ tháng Ba, lần séc đầu bị trả về."

**S06_BOSS_SHOWDOWN_C** (9s) — Quinn khép môi, ngón cái miết dọc đường may eo của thân áo váy, đai eo váy xanh của Clara khâu sát vào đó. Cận hàng chỉ đen dày xuyên lớp ren ở đường may eo và đai eo váy xanh ép sát, ngón tay miết dọc hàng mũi chỉ.

**QUINN (VO):** "Patricia khâu Clara thẳng vào ren, sát người. Chỉ thân áo mới chịu được lưỡi kéo."

**S06_BOSS_SHOWDOWN_D** (8s) — Patricia lao tới một bước ở bậc lễ đài, giọng khàn đi. Khách và chấp sự đứng cả dậy; hai bảo vệ không tên bước dọc lối giữa lên lễ đài.

**PATRICIA:** "Cô mà dám cắt chiếc váy đó, thì không tiệm may nào thuê cô nữa!"

**S06_BOSS_SHOWDOWN_E** (7s) — Hai lưỡi kéo bạc mở sẵn áp sát đường may eo của thân áo váy. Bàn tay Clara phủ lên tay Quinn trên cán kéo. Một bảo vệ không tên bước lên bậc thứ ba của lễ đài, bàn tay đeo găng vươn tới lan can; sau lưng anh dây chuông đồng đang đung đưa.

**QUINN (VO):** "Gỡ chỉ mất mười phút. Bảo vệ chỉ cho tôi mười giây."

**[LỰA CHỌN 14]**
* **14A (Cắt thân áo, mất tài sản bảo đảm 180.000 đô để cứu Clara)** → `END_TRUE_SUPREME`
* **14B (Hạ kéo xuống, đánh cược Tobias tự gỡ chỉ và nhận nợ)** → `END_REDEEM` *(cần cờ ORIGINAL_SAMPLER_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 9D)* · khi bị khóa: Cần cho họ thấy mảnh thêu tên mình trong lót váy trước
* **14C (Gỡ chỉ cho Clara, mặc váy, để bảo vệ giật mất sổ nợ và bằng chứng)** → `END_BRIDE_RECLAIMED`

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · SPECIAL ENDING – Ngồi nhìn từ ghế cuối *(Kết phụ)*

Quinn ký tên Quinn Penrose lên giấy từ bỏ và đặt đê may cùng cây kéo vào tay Patricia; Tobias quay mặt đi. Patricia khựng ngón cái trên chữ H. HALE khắc ở lưỡi kéo rồi vẫn nhét nó dưới nách. Quinn ngồi một mình ở hàng ghế cuối, nhìn Clara mặc chiếc váy do chính mình làm ra đứng cạnh Tobias, mảnh thêu trong lót váy chưa ai thấy.

**END_KARMA_A** (7s) — Cận ngòi bút máy ký tên Quinn Penrose lên giấy từ bỏ váy cưới. Quinn đặt đê may bạc và cây kéo vào lòng bàn tay mở của Patricia. Cận ngón cái Patricia trượt dọc lưỡi kéo rồi khựng lại ở chữ H. HALE khắc trên lưỡi.

**END_KARMA_B** (11s) — Patricia cất tờ giấy từ bỏ đã ký vào ví cầm tay, đê may nằm trong lòng bàn tay kia, rồi quay lưng. Tobias quay mặt đi, hàm siết lại khi tiếng bút cào trên giấy.

**PATRICIA:** "Năm nghìn đủ mua váy, đồ nghề và sự im lặng của cô, cưng. Cứ ngồi hàng ghế cuối đi."

**END_KARMA_C** (14s) — Quinn khép môi, ngồi một mình ở hàng ghế cuối nhìn dọc lối đi về phía lễ đài, hai tay trần đặt trong lòng, không đeo đê may. Clara trong váy cưới ren đứng cạnh Tobias ở lễ đài, ngoái nhìn về hàng ghế cuối; giá đồng bên lan can trống.

**QUINN (VO):** "Từ ghế cuối, tôi nhìn váy mình lên lễ đài. Patricia đọc chữ trên lưỡi kéo rồi im."

*Sau kết cục: Quay lại, cho họ thấy tên mình trong lót váy → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Giữ nguyên đường kim *(Redemption)*

Tobias công khai nhận khoản nợ trước các chấp sự và hủy lễ cưới, tự tay gỡ những mũi chỉ đen khâu đai eo váy Clara vào váy rồi may lại nhãn H. Hale lên váy bằng những mũi kim vụng. Quinn giữ chiếc váy làm tài sản bảo đảm và đặt hạn thứ Hai: trả đợt đầu, không thì chấp sự sẽ đọc sổ nợ; Patricia ngồi cứng đờ ở hàng ghế đầu giữa vòng vây các chấp sự.

**END_REDEEM_A** (11s) — Tobias đứng trên bậc lễ đài, đặt tay lên lan can nói trước các chấp sự. Tobias bên trái vụng về gỡ từng mũi chỉ đen khâu đai eo váy xanh của Clara bên phải vào đường ren eo váy; đường may ren của thân áo để nguyên.

**TOBIAS:** "Clara dũng cảm hơn tôi. Váy này của Quinn. Hủy lễ đi, tôi sẽ trả nợ cô ấy."

**END_REDEEM_B** (10s) — Clara đứng cạnh hàng ghế đầu, thở phào nhìn Quinn. Patricia ngồi cứng đờ ở hàng ghế đầu, hai chấp sự không tên đứng sát hai bên, ví cầm tay đặt trên đùi.

**CLARA:** "Một lời thật của Tobias là đủ. Có chấp sự nhìn, Patricia không dám đụng bà em."

**END_REDEEM_C** (7s) — Tobias vụng về luồn kim may nhãn H. Hale lên thân áo váy, Quinn khép môi đứng bên phải nhìn. Quinn khép môi, vuốt phẳng đuôi váy ren trên giá đồng, nhãn H. Hale đã được may lại trên thân áo.

**QUINN (VO):** "Nhà Thorne giữ thể diện, tôi giữ váy làm tài sản bảo đảm."

**END_REDEEM_D** (10s) — Quinn khép môi, kẹp cuốn sổ nợ đóng kín dưới cánh tay, hai ngón tay gõ lên bìa da. Patricia và Tobias ngồi tách nhau ở hàng ghế đầu, bốn chấp sự không tên đứng thành vòng quanh, không ai mỉm cười.

**QUINN (VO):** "Thứ Hai trả đợt đầu. Không thì chấp sự sẽ đọc sổ nợ của tôi."

*Sau kết cục: Quay lại phòng chờ, cho họ thấy tên mình trong lớp lót → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Thu tiền rồi rời Charleston *(Bittersweet)*

Tobias ký ngân phiếu để Quinn im lặng ra đi. Tờ ngân phiếu mua cho cô mười phút: Quinn gỡ từng mũi chỉ đen khâu đai eo váy Clara vào lớp ren thân áo, vác váy rời Charleston, nhưng để Clara lại với bàn tay Patricia đẩy cô về phía lễ đài.

**END_BITTERSWEET_A** (7s) — Tobias ký tờ ngân phiếu bồi thường đặt trên lan can lễ đài. Tay Patricia đặt lên vai Clara, giữ cô đứng yên cạnh giá váy.

**END_BITTERSWEET_B** (9s) — Tobias bên trái đưa tờ ngân phiếu cho Quinn bên phải cạnh chiếc váy cưới trên giá. Mũi kéo của Quinn gỡ từng mũi chỉ đen dày khâu đai eo váy xanh của Clara vào đường ren eo váy; Clara đứng cứng đờ.

**TOBIAS:** "Mang váy của em và tờ ngân phiếu bồi thường đi, Quinn. Đừng quay lại Charleston nữa."

**END_BITTERSWEET_C** (13s) — Quinn khép môi, tay vắt chiếc váy, bước ra cửa bên trái; phía xa Clara trong váy xanh bị một bàn tay đàn bà đẩy về phía lễ đài. Clara đứng giữa lối đi, váy xanh, ngoái nhìn Quinn.

**QUINN (VO):** "Mười phút gỡ chỉ, tôi mang váy và tiền đi; Clara vẫn lên lễ đài cứu mái nhà bà."

*Sau kết cục: Quay lại gian nhà nguyện, về hàng ghế cuối → `S03` · [⏪ Quay lại] Về sổ nợ 180.000 đô → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Cắt chỉ giải thoát Clara *(True)*

Quinn cắt thân áo váy sáu trăm giờ thêu của mình, bỏ luôn tài sản bảo đảm 180.000 đô, để cắt đứt hàng chỉ đen khâu Clara vào thân áo. Hai nửa chiếc váy rơi khỏi giá đồng, Patricia sụp xuống hàng ghế đầu giữa các chấp sự và cầu cứu Tobias trong vô vọng. Quinn mang nhãn H. Hale trong tay, cùng Clara rời nhà nguyện; trong ví Patricia, điện thoại rung lên báo thông báo cuối của ngân hàng về công ty tàu biển nhà Thorne.

**END_TRUE_SUPREME_A** (7s) — Kéo bạc của Quinn cắt xuyên đường ren eo thân áo váy và hàng chỉ đen sát đai eo váy xanh của Clara; Clara đứng yên quay lưng. Cận mép ren bị cắt và các sợi chỉ đen rơi xuống. Hai nửa chiếc váy trượt khỏi giá đồng; Patricia sụp xuống ghế đầu, các chấp sự đứng quanh bà.

**END_TRUE_SUPREME_B** (9s) — Quinn bên trái khép lưỡi kéo, Clara bên phải bước ra khỏi thân áo váy, tay đặt lên cánh tay cô. Quinn lấy nhãn H. Hale từ túi dụng cụ, gập vào lòng bàn tay.

**QUINN:** "Chưa trả là chưa xong, Patricia. Tôi tự cắt tài sản bảo đảm của mình. Clara quý hơn."

**END_TRUE_SUPREME_C** (5s) — Patricia ngồi sụp ở hàng ghế đầu, hai tay siết chặt ví cầm tay, hai chấp sự không tên đứng sát hai bên, mặt căng cứng, mắt đảo về phía lễ đài.

**PATRICIA:** "Tobias... nói với họ đây chỉ là nhầm lẫn."

**END_TRUE_SUPREME_D** (12s) — Clara bên trái và Quinn bên phải sánh bước ra cửa nhà nguyện ngập nắng, Quinn cầm nhãn H. Hale trong tay, tay kia buộc lại dải lụa ngà vào đầu hàng ghế đầu. Cửa nhà nguyện mở ra nắng; Clara đi trước bên trái, Quinn bên phải ngoái nhìn bóng một chú rể đứng một mình ở lễ đài.

**CLARA:** "Không cô dâu, không quỹ. Bà em đi cùng chúng ta. Để họ giải thích với chấp sự."

**END_TRUE_SUPREME_E** (5s) — Cận chiếc ví cầm tay của Patricia mở miệng trên băng ghế gụ, điện thoại trong ví rung và sáng màn hình: logo Harbor Bank lớn, dòng chữ FINAL NOTICE.

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BRIDE_RECLAIMED · SPECIAL ENDING – Cô dâu bước ra *(Kết phụ)*

Quinn dùng mũi kéo gỡ những mũi chỉ đen khâu đai eo váy Clara vào váy, khâu vội đường may ren của thân áo rồi bước ra lễ đài trong chính chiếc váy của mình. Mười giây đó có giá: bảo vệ kẹp cổ tay cô, giật cuốn sổ nợ khỏi nách và xé đôi cuống séc P. Thorne, bằng chứng duy nhất; rồi khách đứng dậy chặn họ lại. Cô rơi trâm mộc lan dưới giày Tobias khi đi ngang anh không nhìn, khoác tay Clara ra cửa và bỏ anh một mình ở lễ đài, trâm nằm dưới chân anh; Patricia ngồi sững ở hàng ghế đầu.

**END_BRIDE_RECLAIMED_A** (7s) — Mũi kéo của Quinn nhấc từng mũi chỉ đen dày khâu đai eo váy xanh của Clara vào đường ren eo váy; Clara bước tự do khỏi giá váy. Cận kim và chỉ đen khâu vội đường may eo thân áo váy bằng những mũi to thô. Quinn bước ra từ sau cột gỗ gụ trong chiếc váy ren, hàng chỉ đen vội khép đường may eo; giá đồng phía sau trống, Patricia ngồi sững ở hàng ghế đầu.

**END_BRIDE_RECLAIMED_A2** (4s) — Một bảo vệ không tên kẹp cổ tay Quinn khi cô bước đi trong váy ren, cây kéo bạc khắc chữ vẫn trong tay kia. Cận nắm tay bảo vệ giật cuốn sổ nợ đóng kín khỏi nách Quinn và xé đôi cuống séc P. Thorne; khách đứng dậy nhòe sau lưng.

**END_BRIDE_RECLAIMED_B** (9s) — Tobias bên phải đứng sững; Quinn bên trái đi ngang anh, không nhìn, rút trâm mộc lan khỏi búi tóc, thả rơi dưới giày anh mà không dừng bước. Tobias cúi mắt, Clara mỉm cười mờ phía sau anh.

**QUINN:** "Đặt may riêng là cắt cho đúng một người. Nó chưa bao giờ vừa Clara."

**END_BRIDE_RECLAIMED_C** (8s) — Quinn khép môi, trong váy ren, khoác tay Clara váy xanh đi lối giữa, dải lụa ngà thêu chữ Q đã buộc lại ở đầu hàng ghế đầu.

**QUINN (VO):** "Mười giây đó, tôi mất sổ nợ, bằng chứng và để lại vết sẹo trên tác phẩm."

**END_BRIDE_RECLAIMED_D** (10s) — Cửa nhà nguyện mở ra nắng; Tobias một mình ở lễ đài, trâm mộc lan trắng của Quinn nằm dưới chân anh.

**QUINN (VO):** "Tôi lấy lại váy, tên mình và Clara. Khoản nợ giờ chỉ còn là lời tôi."

*Sau kết cục: Quay lại lan can, cho cả nhà nguyện thấy mảnh thêu trong lớp lót → `S02_BRINK` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

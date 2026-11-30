# KỊCH BẢN PHÂN NHÁNH — THE FAKE HEIR: VẾT BỚT VẼ NGƯỢC TRONG BUỔI ĐỌC DI CHÚC

> Bản kịch bản game `GM25` (`kich-ban-game/25_the_fake_heir`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE FAKE HEIR*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Em bé gia tộc, tranh chấp di chúc, vết bớt giả, người thừa kế thật · Mỹ · Connecticut · Hai đứa trẻ, một vết bớt và bản di chúc bị tráo

**Cơ chế:** kịch bản game GM25 · 12 cảnh, 5 kết cục, 12 lựa chọn · 2 cờ: `birthmark_photo_checked`, `counsel_log_found` · 1 lượt chơi 157–489s (trung vị 346.5s)

**Cấu trúc:** Nhận năm mươi nghìn đô để con gái bị xóa khỏi cơ ngơi bốn mươi triệu, hay chứng minh vết bớt kia chỉ là hình phản chiếu trước khi hội đồng ký lúc mười giờ rưỡi?

> Sáng nay ở Connecticut, bà mẹ kế Cora vẽ một vết bớt giả lên cổ tay cậu bé mồ côi Leo, sáu tuổi, rồi đưa cậu ra làm cháu thừa kế của gia tộc Ravenel trước hội đồng tín thác. Người mẹ đơn thân Jenna Rowe cùng con gái Millie, mang vết bớt thật ở cổ tay trái, có đến mười giờ rưỡi để chứng minh cái bóng kia chỉ là hình in ngược. Nhưng để lật Cora, cô phải làm điều khó hơn: không để đứa trẻ bị Cora lợi dụng phải trả giá thay.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `birthmark_photo_checked` | Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước |
| `counsel_log_found` | Cần tìm phiếu thay luật sư lúc 8 giờ sáng trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Hai đứa trẻ, một vết bớt"]
    S01 --> C1{"LỰA CHỌN 1: Hai đứa trẻ, một vết bớt"}
    C1 -->|"1A · Nhìn bức ảnh khung bạc trên kệ (đặt cờ BIRTHMARK_PHOTO_CHECKED)"| S01_INSPECT
    C1 -->|"1B · Đẩy trả tờ giấy và đối chất Cora"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Bản in bị lật ngược"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Bản in bị lật ngược"}
    C2 -->|"2A · Tìm xem ai đã thay luật sư của ông Edmund (đặt cờ COUNSEL_LOG_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Mang bức ảnh đi ngay, trước mười giờ rưỡi"| S03
    S01_TAUNT["S01_TAUNT · Tờ giấy năm mươi nghìn đô"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Tờ giấy năm mươi nghìn đô"}
    C3 -->|"3A · Xem kỹ bức ảnh phòng trẻ trên kệ (đặt cờ BIRTHMARK_PHOTO_CHECKED)"| S01_INSPECT
    C3 -->|"3B · Chắn lối ra cửa văn phòng của Cora"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Phiếu thay luật sư lúc tám giờ sáng"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Phiếu thay luật sư lúc tám giờ…"}
    C4 -->|"4A · Mang ảnh, phiếu và di chúc thẳng tới chỗ hội đồng (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02_BRINK
    C4 -->|"4B · Đưa Millie tới chỗ hội đồng trước"| S03
    S03["S03 · Chiếc ghế ở bàn đọc di chúc"]
    S03 --> C5{"LỰA CHỌN 5: Chiếc ghế ở bàn đọc di chúc"}
    C5 -->|"5A · Bước tới bàn gỗ sồi trước khi buổi đọc bắt đầu"| S03_TERMS
    C5 -->|"5B · Đặt bức ảnh phòng trẻ lên bàn ngay lúc này (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02_BRINK
    C5 -->|"5C · Nhận năm mươi nghìn đô và rời đi trước giờ đọc (khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))"| END_KARMA
    S01_PRESSURE["S01_PRESSURE · Mười giờ rưỡi hội đồng ký"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Mười giờ rưỡi hội đồng ký"}
    C6 -->|"6A · Bước thẳng vào biệt thự trước giờ hội đồng ký"| S03
    C6 -->|"6B · Dành năm phút nhìn kỹ bức ảnh trên kệ (đặt cờ BIRTHMARK_PHOTO_CHECKED · khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))"| S01_INSPECT
    S02_BRINK["S02_BRINK · Hai bức ảnh, hai cổ tay"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Hai bức ảnh, hai cổ tay"}
    C7 -->|"7A · Dắt Leo ra bên cửa sổ, hỏi nhỏ cậu bé (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02
    C7 -->|"7B · Trao phiếu thay luật sư lúc tám giờ cho chủ tịch hội đồng (cần cờ COUNSEL_LOG_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Cho Cora nói trước, để Leo khỏi phải nói (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| END_REDEEM
    S03_TERMS["S03_TERMS · Chữ ký cuối cùng trước giờ đọc"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Chữ ký cuối cùng trước giờ đọc"}
    C8 -->|"8A · Nhận séc và ký giấy từ bỏ quyền thừa kế (khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))"| END_KARMA
    C8 -->|"8B · Xin chủ tịch hội đồng mười phút để lấy bức ảnh (đặt cờ BIRTHMARK_PHOTO_CHECKED · khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))"| S03_RECESS
    C8 -->|"8C · Đặt bức ảnh phòng trẻ lên bàn gỗ sồi (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02_BRINK
    C8 -->|"8D · Bỏ tờ giấy, dắt Leo ra bên cửa sổ (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02
    S02["S02 · Lời thì thầm bên cửa sổ"]
    S02 --> C9{"LỰA CHỌN 9: Lời thì thầm bên cửa sổ"}
    C9 -->|"9A · Đưa phiếu thay luật sư cho chủ tịch: trách nhiệm thuộc về người lớn (cần cờ COUNSEL_LOG_FOUND: đi 2A)"| S04_BROADCAST
    C9 -->|"9B · Cho Cora nói trước, để Leo khỏi phải nói (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| END_REDEEM
    C9 -->|"9C · Rút yêu cầu, nhận năm mươi nghìn đô, để Leo ở lại với Cora"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Hình phản chiếu, không phải bản sao"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Hình phản chiếu, không phải bản…"}
    C10 -->|"10A · Mở niêm phong bản di chúc thật của ông Edmund"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Cho Cora nói trước, không đọc di chúc (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| END_REDEEM
    S03_RECESS["S03_RECESS · Mười phút của chủ tịch"]
    S03_RECESS --> C11{"LỰA CHỌN 11: Mười phút của chủ tịch"}
    C11 -->|"11A · Đặt bức ảnh phòng trẻ lên bàn gỗ sồi (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02_BRINK
    C11 -->|"11B · Dắt Leo ra bên cửa sổ, hỏi nhỏ cậu bé (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| S02
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Câu 'Không ạ' của cậu bé"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Câu 'Không ạ' của cậu bé"}
    C12 -->|"12A · Dùng điều khoản chín: rút bút khỏi tay Cora, đứng ra giám hộ Leo"| END_TRUE_SUPREME
    C12 -->|"12B · Để Cora ký rút yêu cầu và lập quỹ cho Leo (cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)"| END_REDEEM
    C12 -->|"12C · Hủy toàn bộ hồ sơ mang tên Cora, không ngoại lệ"| END_HOLLOW
    END_KARMA(["BAD ENDING (KARMA) · Cánh cổng đóng lại"])
    END_REDEEM(["REDEMPTION ENDING · Biên bản rút lại"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Tấm séc và cậu bé ở lại"])
    END_TRUE_SUPREME(["TRUE ENDING · Hai đứa trẻ dưới một mái nhà"])
    END_HOLLOW(["SPECIAL ENDING · Ngôi nhà sạch, chiếc ghế trống"])
```

### Tuyến nhân vật
* **Jenna:** Mẹ đơn thân của người thừa kế thật / Nữ chính
* **Cora:** Bà mẹ kế dựng người thừa kế giả để nắm cả cơ ngơi
* **Millie:** Bé gái sáu tuổi có vết bớt gia tộc thật ở cổ tay trái
* **Leo:** Bé trai sáu tuổi ở mái ấm Greenhill bị đưa ra làm người thừa kế giả
* **Chairman:** Chủ tịch hội đồng tín thác, người phán xử cuối cùng

**Chủ đề:** Trẻ thơ không phải quân cờ của người lớn, và một mái nhà thật sự đủ chỗ cho cả hai đứa trẻ

---

### S01 · Hai đứa trẻ, một vết bớt · 37s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Cận cảnh một cây bút vẽ cơ thể đang vẽ vết lưỡi liềm lên cổ tay một đứa trẻ ngồi trên ghế da trong phòng sau của văn phòng luật. Cora kéo tay áo che vết bớt thật của Millie rồi đẩy tờ giấy năm mươi nghìn đô cùng cây bút của người chồng quá cố Edmund cho Jenna, bắt ký trước mười giờ rưỡi; một ngón tay sơn bóng của bà gõ lên mu bàn tay Leo khi cậu gãi vệt mực. Bé Leo, cậu bé mồ côi, hỏi liệu mình có khỏi phải về mái ấm Greenhill nếu ngoan; Cora hứa bánh kếp, nói Leo là người bà giám hộ và ai nuôi người thừa kế thì cầm cả cơ ngơi. Trên kệ phía sau bàn, bức ảnh khung bạc năm 1996 lọt vào mắt Jenna.

**S01_A** (7s) — Cận cây bút vẽ cơ thể màu nâu đang vẽ vệt lưỡi liềm lên cổ tay nhỏ của một đứa trẻ ngồi trên ghế da; mực còn ướt, không thấy mặt đứa trẻ. Millie ngồi bên bàn gỗ, tay áo len vàng xắn cao, vết bớt nâu hình lưỡi liềm thật hiện rõ trên cổ tay trái; bàn tay Jenna đặt trên vai con. Hai ngón tay Cora kéo tay áo len của Millie xuống phủ kín vết bớt, mắt xám lạnh nhìn thẳng Jenna.

**JENNA (VO):** "Bốn mươi triệu đô. Hai đứa trẻ sáu tuổi. Một vết bớt thật. Cora vừa vẽ ra cái còn lại."

**S01_B** (10s) — Cora đẩy tờ giấy từ bỏ quyền thừa kế qua mặt bàn gỗ, cây bút máy đen gác trên mép giấy. Ngón cái Leo gãi nhẹ vệt mực nâu trên cổ tay phải, mực lem một chút; một ngón tay sơn bóng gõ hai cái lên mu bàn tay cậu và ngón cái cậu dừng lại.

**CORA:** "Năm mươi nghìn đô, Jenna. Ký bằng cây bút của Edmund, chồng tôi, trước mười giờ rưỡi, và Millie chưa từng là người nhà."

**S01_C** (8s) — Bé Leo ngồi trong ghế da, tay áo phải của áo khoác xanh xắn cao để lộ vệt lưỡi liềm nâu trên cổ tay; cậu ngước mắt xanh tròn nhìn Cora đầy hy vọng, môi mấp máy hỏi.

**LEO:** "Thưa bà, nếu cháu ngoan, bà sẽ làm mẹ cháu được không? Đừng đưa cháu về lại mái ấm Greenhill nhé."

**S01_D** (12s) — Cora đặt bàn tay lên lưng ghế da của Leo, nở nụ cười mỏng nhìn Jenna; Leo ngồi yên, hai tay đặt trong lòng. Qua vai Jenna, bức ảnh phòng trẻ khung bạc có tấm biển đồng nhỏ đứng trên kệ gỗ phía sau bàn; mắt Jenna liếc về phía nó.

**CORA:** "Ngồi yên đi, Leo, xong việc sẽ có bánh kếp. Thằng bé do tôi giám hộ, Jenna. Ai nuôi người thừa kế thì cầm cả cơ ngơi này."

**[LỰA CHỌN 1]**
* **1A (Nhìn bức ảnh khung bạc trên kệ)** → `S01_INSPECT` *(đặt cờ BIRTHMARK_PHOTO_CHECKED)*
* **1B (Đẩy trả tờ giấy và đối chất Cora)** → `S01_TAUNT`

### S01_INSPECT · Bản in bị lật ngược · 33s

*So ảnh phòng trẻ: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Jenna nhấc bức ảnh phòng trẻ năm 1996 trong khung bạc khỏi kệ và thấy trong cặp hồ sơ của Cora một bản in cùng bức ảnh nhưng bị lật ngược: vết bớt và con thỏ bông đổi chỗ cho nhau. Cora định giật cặp, bản in tuột ra và Jenna kịp chộp lấy. Vết lưỡi liềm vẽ trên cổ tay phải của Leo là hình phản chiếu của vết bớt thật, không phải bản sao. Jenna hỏi luật sư của ông Edmund đâu mà để lọt một bản in lật; Cora siết chặt cặp hồ sơ và im lặng.

**S01_INSPECT_A** (7s) — Máy lướt dọc kệ gỗ tới chỗ Jenna nhấc khung ảnh bạc có tấm biển đồng khỏi mặt kệ. Cận cặp hồ sơ da đen đang mở trên bàn của Cora: một tấm ảnh in bóng không khung nằm cạnh cây bút vẽ màu nâu.

**S01_INSPECT_B** (9s) — Cora vội sập cặp hồ sơ lại, tấm ảnh in tuột ra mặt bàn; Jenna chộp góc ảnh bằng hai ngón tay trước khi tay Cora đè xuống.

**CORA:** "Đặt khung ảnh xuống, Jenna. Một tấm ảnh em bé không thắng nổi một công chứng viên."

**S01_INSPECT_C** (8s) — Cận hai tấm ảnh cạnh nhau: ở khung bạc, cổ tay có vết bớt nằm bên phải khung hình và con thỏ bông nằm bên trái; ở bản in của Cora, hai thứ đổi chỗ cho nhau. Jenna khép môi, nhìn sang cổ tay phải của bé Leo, nơi vệt lưỡi liềm nâu hiện rõ ở cuối tay áo xắn cao.

**JENNA (VO):** "Cùng một em bé, cùng một cổ tay, nhưng một bản in bị lật ngược. Bà Cora không chép vết bớt, mà chép hình phản chiếu của nó."

**S01_INSPECT_D** (9s) — Jenna giữ khung ảnh bạc và tấm ảnh in lật ngược ngang ngực, nhìn thẳng vào Cora. Cora đè bàn tay lên cặp hồ sơ da đen đã sập lại, quai hàm siết chặt; bà không trả lời.

**JENNA:** "Luật sư của ông Edmund chỉ cần một giây là nhận ra bản in bị lật. Ông ấy đâu rồi, Cora?"

**[LỰA CHỌN 2]**
* **2A (Tìm xem ai đã thay luật sư của ông Edmund)** → `S01_CLUE_HUB` *(đặt cờ COUNSEL_LOG_FOUND)*
* **2B (Mang bức ảnh đi ngay, trước mười giờ rưỡi)** → `S03`

### S01_TAUNT · Tờ giấy năm mươi nghìn đô · 33s

*Từ chối tiền đền bù: Từ `S01`*

> Jenna đẩy trả tờ giấy từ bỏ quyền thừa kế: cha của Millie lớn lên trong ngôi nhà đó. Cora đáp lạnh lùng: cứ đòi xét nghiệm DNA đi, phòng xét nghiệm mất một tuần còn hội đồng ký trong một giờ nữa. Jenna hiểu bà ta chọn đúng buổi sáng mà không phòng xét nghiệm nào kịp trả lời; cô cần bằng chứng nằm ngay trong văn phòng này.

**S01_TAUNT_A** (7s) — Jenna đẩy trả tờ giấy từ bỏ quyền thừa kế về phía Cora. Cận dòng chữ ký còn bỏ trống trên tờ giấy từ bỏ quyền thừa kế.

**S01_TAUNT_B** (8s) — Jenna đứng thẳng trước bàn làm việc, một bàn tay đặt chắc trên vai Millie.

**JENNA:** "Cha con bé lớn lên trong biệt thự Ravenel, Cora. Anh ấy đã mất. Con gái tôi không phải món hàng."

**S01_TAUNT_C** (10s) — Cora tựa lưng vào ghế da, hai bàn tay đan nhẹ. Cora gõ ngón tay lên mép tờ giấy từ bỏ quyền thừa kế.

**CORA:** "Cứ đòi xét nghiệm DNA đi, Jenna. Phòng xét nghiệm mất một tuần. Hội đồng ký trong một giờ nữa."

**S01_TAUNT_D** (8s) — Jenna khép môi, liếc nhìn bức ảnh đóng khung bạc đặt trên kệ gỗ.

**JENNA (VO):** "Bà ta chọn đúng buổi sáng mà phòng xét nghiệm không kịp trả lời. Bằng chứng phải nằm đâu đó trong văn phòng này."

**[LỰA CHỌN 3]**
* **3A (Xem kỹ bức ảnh phòng trẻ trên kệ)** → `S01_INSPECT` *(đặt cờ BIRTHMARK_PHOTO_CHECKED)*
* **3B (Chắn lối ra cửa văn phòng của Cora)** → `S01_PRESSURE`

### S01_CLUE_HUB · Phiếu thay luật sư lúc tám giờ sáng · 40s

*Kiểm tra phiếu thay luật sư: Từ `S01_INSPECT`*

> Trên chiếc cọc đồng ở bàn thư ký, Jenna đọc hai tờ giấy than: tám giờ Cora cho luật sư của ông Edmund nghỉ, tám giờ hai mươi vết bớt của Leo được một công chứng viên của bà chứng nhận trong phòng sau. Cora lao tới gạt các tờ phiếu, Jenna ấn chặt chúng xuống bàn. Bản di chúc thật nằm trong khay chuyển phát; xe chuyển phát sẽ cất nó vào két trước mười giờ rưỡi, trước giờ hội đồng ký, nên Jenna lấy bản di chúc mang theo.

**S01_CLUE_HUB_A** (8s) — Jenna khép môi, nhấc hai tờ giấy than khỏi chiếc cọc đồng trên bàn thư ký và đọc: tờ hồng đóng dấu đổi luật sư lúc tám giờ nằm trên tờ vàng lúc tám giờ hai mươi. Cận hai tờ giấy than trên cọc đồng: dấu đổi luật sư lúc tám giờ trên tờ hồng, một dòng viết tay ngắn trên tờ vàng bên dưới.

**JENNA (VO):** "Tám giờ, luật sư của ông Edmund bị sa thải. Tám giờ hai mươi, vết bớt của một cậu bé được chứng nhận trong phòng sau."

**S01_CLUE_HUB_B** (7s) — Cora bên trái gạt bàn tay qua cọc đồng định kéo các tờ phiếu đi, Jenna bên phải ấn chặt chúng xuống mặt bàn thư ký bằng lòng bàn tay. Quai hàm Cora siết lại, mắt xám lạnh nhìn xuống các tờ phiếu không thể kéo đi.

**S01_CLUE_HUB_C** (9s) — Cora lùi khỏi bàn thư ký, chỉnh lại chiếc ghim cài áo lá vàng trên ve áo, cằm hất cao.

**CORA:** "Luật sư của ông Edmund có xung đột lợi ích. Luật sư mới và công chứng viên của tôi thì không."

**S01_CLUE_HUB_D** (11s) — Jenna nhấc cuốn di chúc thật bọc da, dải niêm phong sáp đỏ còn nguyên, khỏi khay chuyển phát dây thép và kẹp nó dưới tay. Gương mặt Cora cứng lại, mắt xám lạnh liếc xuống thứ Jenna vừa lấy.

**JENNA:** "Xe chuyển phát sẽ cất bản di chúc này vào két trước khi hội đồng ký lúc mười giờ rưỡi, họ sẽ không bao giờ được đọc nó. Tôi tự mang nó đi."

**S01_CLUE_HUB_E** (5s) — Cora chìa tay về phía cuốn di chúc kẹp dưới tay Jenna, Jenna xoay vai mang nó ra xa tầm với; các ngón tay Cora chụp vào khoảng không.

**CORA:** "Đặt bản di chúc về chỗ cũ, Jenna. Nó thuộc về cơ ngơi này."

**[LỰA CHỌN 4]**
* **4A (Mang ảnh, phiếu và di chúc thẳng tới chỗ hội đồng)** → `S02_BRINK` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **4B (Đưa Millie tới chỗ hội đồng trước)** → `S03`

### S03 · Chiếc ghế ở bàn đọc di chúc · 29s

*Vào phòng đọc di chúc: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Tại phòng khách biệt thự Ravenel, chiếc ghế của ông Edmund đã đặt sẵn đệm nhung cho Leo. Cora xếp cậu bé ngồi đầu bàn gỗ sồi cạnh bản sao di chúc, tay áo phải xắn cao để lộ vết mực, trước mặt hội đồng tín thác; mẹ con Jenna đứng gần cửa kiểu Pháp.

**S03_A** (6s) — Toàn cảnh phòng khách biệt thự Ravenel, Jenna nắm tay Millie đứng gần cửa kiểu Pháp phía sau hàng ghế hội đồng tín thác.

**S03_B** (8s) — Cận chiếc đệm nhung màu mận đặt trên ghế bành gỗ sồi chạm khắc ở đầu bàn, bản sao di chúc đóng kẹp nhựa nằm cạnh. Jenna khép môi, đứng thẳng cạnh khung cửa nhìn về phía bàn họp.

**JENNA (VO):** "Chiếc ghế của ông Edmund đã đặt sẵn đệm nhung, dành cho một cậu bé không phải máu mủ của ông."

**S03_C** (9s) — Cora đứng sau chiếc ghế bành ở đầu bàn gỗ sồi, đặt tay lên lưng ghế nơi bé Leo đang ngồi trên đệm nhung; tay áo phải của cậu xắn cao để lộ vết lưỡi liềm nâu.

**CORA:** "Thưa chủ tịch, thưa hội đồng, tôi là vợ góa của ông Edmund và xin xác nhận: theo di chúc, biệt thự Ravenel thuộc về cháu nội Leo."

**S03_D** (6s) — Millie nhìn sang Leo đầy tò mò, còn Leo ngồi rất yên, cổ tay phải đặt trên tay ghế.

**[LỰA CHỌN 5]**
* **5A (Bước tới bàn gỗ sồi trước khi buổi đọc bắt đầu)** → `S03_TERMS`
* **5B (Đặt bức ảnh phòng trẻ lên bàn ngay lúc này)** → `S02_BRINK` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **5C (Nhận năm mươi nghìn đô và rời đi trước giờ đọc)** → `END_KARMA` *(khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))*

### S01_PRESSURE · Mười giờ rưỡi hội đồng ký · 30s

*Sức ép trước giờ đọc: Từ `S01_TAUNT`*

> Jenna đặt tay lên tay nắm cửa chặn đường; Cora phủ bàn tay lên tay cô và định kéo cửa dẫn Leo ra ngoài, nhưng Jenna giữ cánh cửa không hé thêm. Bà báo hội đồng tín thác sẽ ký lúc mười giờ rưỡi và sau đó không tòa nào mở lại hồ sơ, rồi gấp tờ giấy nhét vào túi áo khoác của Jenna: đến mười giờ rưỡi, con gái cô là người xa lạ.

**S01_PRESSURE_A** (6s) — Jenna đặt bàn tay lên tay nắm cửa đồng chặn đường, bàn tay Cora phủ lên tay cô để đẩy cửa ra. Cora kéo cửa phòng luật sư hé một gang tay, Leo đứng sát bà ngoái nhìn Millie, một tay áo xanh navy giữ cánh cửa không mở thêm; đồng hồ đồng treo trên cửa.

**S01_PRESSURE_B** (9s) — Cora giữ tay nắm cửa bằng đồng, nhìn thẳng vào Jenna.

**CORA:** "Hội đồng tín thác ký lúc mười giờ rưỡi. Sau đó không tòa nào ở Connecticut mở lại hồ sơ."

**S01_PRESSURE_C** (8s) — Jenna khép môi, nhìn kim đồng hồ trên tường nhích dần.

**JENNA (VO):** "Kim đồng hồ đang nhích dần về mười giờ rưỡi, và bà Cora tính chắc rằng tôi sẽ hoảng loạn."

**S01_PRESSURE_D** (7s) — Cora gấp tờ giấy làm đôi, nhét vào túi ngực áo khoác của Jenna và vỗ hai cái; Jenna nhìn xuống tờ giấy.

**CORA:** "Cầm lấy đi, Jenna. Rồi con gái cô là người dưng với nhà này."

**[LỰA CHỌN 6]**
* **6A (Bước thẳng vào biệt thự trước giờ hội đồng ký)** → `S03`
* **6B (Dành năm phút nhìn kỹ bức ảnh trên kệ)** → `S01_INSPECT` *(đặt cờ BIRTHMARK_PHOTO_CHECKED · khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))*

### S02_BRINK · Hai bức ảnh, hai cổ tay · 47s

*Đưa bức ảnh năm 1996: Từ `S01_CLUE_HUB`, `S03`, `S03_TERMS`, `S03_RECESS`*

> Jenna xắn tay áo Millie, đặt bức ảnh năm 1996 trong khung bạc cạnh bản in lật ngược của Cora lên bàn gỗ sồi trước hội đồng: vết bớt và con thỏ bông đổi chỗ. Cora cười nhạt rằng phim âm bản hay bị lật và thách ai chứng minh vết bớt của Millie không phải đồ vẽ; Jenna đẩy bản in sang cho chủ tịch, hỏi vì sao con thỏ chỉ đổi tay trong bản in của Cora và nói mực thì lau được còn vết của con bé thì không. Chủ tịch bảo Leo xắn tay áo lên cho ông xem; bé Leo vội kéo tay áo xuống che vết mực.

**S02_BRINK_A** (7s) — Máy theo Jenna và Millie bước tới bàn gỗ sồi; Jenna xắn tay áo len vàng của Millie lên khuỷu rồi đặt bức ảnh khung bạc xuống trước mặt hội đồng. Jenna đặt tấm ảnh in lật ngược cạnh khung ảnh bạc trên mặt bàn: hai em bé quay hai hướng ngược nhau.

**S02_BRINK_B** (10s) — Jenna chỉ vào bức ảnh khung bạc trong khi Millie giơ cổ tay trái xắn tay áo, vết bớt nâu hiện rõ. Cận bức ảnh khung bạc: cổ tay có vết bớt lưỡi liềm nằm bên phải khung hình, con thỏ bông nằm trong bàn tay bên trái, tấm biển đồng nhỏ bên dưới chỉ khắc hình chiếc lá.

**JENNA:** "Bức ảnh năm 1996 của ông Edmund. Mọi người thừa kế nhà Ravenel đều có vết lưỡi liềm ở cổ tay trái, giống hệt Millie."

**S02_BRINK_C** (8s) — Cora phẩy tay, quay sang các thành viên hội đồng tín thác và liếc Millie đầy ngờ vực.

**CORA:** "Phim âm bản bị lật suốt ấy mà. Mà ai bảo vết bớt của con bé nhà cô không phải đồ vẽ?"

**S02_BRINK_D** (11s) — Jenna đẩy tấm ảnh in lật ngược trên mặt bàn về phía chủ tịch tóc bạc, ông cúi xuống nhìn; mắt cô nhìn Cora không chớp. Cận tấm ảnh in lật ngược trên bàn gỗ sồi, đầu ngón tay của chủ tịch ghim chặt một góc ảnh.

**JENNA:** "Ông chủ tịch hãy hỏi bà ấy vì sao con thỏ chỉ đổi tay trong bản in. Mực thì lau được, Cora. Vết của con bé thì không."

**S02_BRINK_F** (5s) — Chủ tịch nghiêng người qua bàn gỗ sồi, giơ một ngón tay về phía Leo ngoài khung hình và nói điềm tĩnh.

**CHỦ TỊCH:** "Cháu xắn tay áo lên cho ông xem nào."

**S02_BRINK_E** (6s) — Bé Leo vội kéo tay áo khoác xanh xuống che vệt mực trên cổ tay, mắt xanh tròn liếc về phía Cora. Bàn tay Cora siết lên lưng ghế của Leo, các khớp ngón tay trắng bệch.

**[LỰA CHỌN 7]**
* **7A (Dắt Leo ra bên cửa sổ, hỏi nhỏ cậu bé)** → `S02` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **7B (Trao phiếu thay luật sư lúc tám giờ cho chủ tịch hội đồng)** → `S04_BROADCAST` *(cần cờ COUNSEL_LOG_FOUND: đi 2A)* · khi bị khóa: Cần tìm phiếu thay luật sư lúc 8 giờ sáng trước
* **7C (Cho Cora nói trước, để Leo khỏi phải nói)** → `END_REDEEM` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước

### S03_TERMS · Chữ ký cuối cùng trước giờ đọc · 30s

*Trước lúc mở niêm phong: Từ `S03`*

> Ngay trước khi hội đồng ký, Cora chắn ngang bàn gỗ sồi và ép Jenna ký tờ giấy từ bỏ quyền thừa kế, trong khi bé Leo ngước lên hỏi bao giờ mình được ăn bánh kếp như bà đã hứa.

**S03_TERMS_A** (9s) — Cora đưa tờ giấy từ bỏ quyền thừa kế và cây bút máy đen ra trước mặt Jenna, bước chắn giữa Jenna và bàn gỗ sồi.

**CORA:** "Ký tờ giấy từ bỏ bằng cây bút của ông Edmund đi, Jenna. Tôi sẽ đưa séc cho cô ngoài bậc thềm."

**S03_TERMS_B** (7s) — Jenna khép môi, nhìn thẳng vào mắt Cora không lùi bước.

**JENNA (VO):** "Bà ta muốn có chữ ký của tôi trước khi bất kỳ ai nhìn kỹ hai đứa trẻ."

**S03_TERMS_C** (8s) — Bé Leo lễ phép ngước nhìn lên từ chiếc ghế bành, hai tay đặt ngay ngắn trên đùi.

**LEO:** "Bà ơi, sắp xong chưa ạ? Bà nói đọc xong là mình được ăn bánh kếp mà."

**S03_TERMS_D** (6s) — Tờ giấy từ bỏ quyền thừa kế nằm giữa hai người, tay Jenna dừng lại chưa chạm bút.

**[LỰA CHỌN 8]**
* **8A (Nhận séc và ký giấy từ bỏ quyền thừa kế)** → `END_KARMA` *(khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))*
* **8B (Xin chủ tịch hội đồng mười phút để lấy bức ảnh)** → `S03_RECESS` *(đặt cờ BIRTHMARK_PHOTO_CHECKED · khi CHƯA có cờ BIRTHMARK_PHOTO_CHECKED (1A / 3A / 6B / 8B))*
* **8C (Đặt bức ảnh phòng trẻ lên bàn gỗ sồi)** → `S02_BRINK` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **8D (Bỏ tờ giấy, dắt Leo ra bên cửa sổ)** → `S02` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước

### S02 · Lời thì thầm bên cửa sổ · 31s

*Bé Leo nói thật: Từ `S03_TERMS`, `S03_RECESS`, `S02_BRINK`*

> Jenna dắt Leo rời chiếc ghế bành ở đầu bàn ra ghế dài cửa sổ rồi quỳ xuống cạnh cậu. Cậu bé thì thầm rằng bà Cora vẽ vết bớt trong phòng sau và bảo cậu ngồi yên thì sẽ có mẹ thật. Cora bước tới, cúi sát ghế dài dọa tối nay đưa cậu về mái ấm Greenhill. Jenna hiểu: lật Cora bằng lời của đứa trẻ thì đứa trẻ sẽ là người trả giá, nên cô cần một cách để sự thật che chở cho cậu.

**S02_A** (7s) — Máy theo Jenna dắt tay Leo đi từ chiếc ghế bành ở đầu bàn tới ghế dài cửa sổ phía xa, vừa đi vừa nói khẽ, hội đồng tín thác xì xào phía sau họ.

**JENNA:** "Ra khỏi bàn với cô đã, Leo, cháu ơi. Ai đã vẽ cái đó lên cổ tay cháu?"

**S02_B** (9s) — Bé Leo đẩy tay áo lên cho Jenna xem; vệt lưỡi liềm nâu trên cổ tay đã lem một mép, giọng cậu nhỏ và thật thà.

**LEO:** "Bà ấy vẽ trong phòng sau. Bà ấy bảo cháu ngồi yên thì sẽ có mẹ thật."

**S02_C** (8s) — Cora sải bước qua phòng khách về phía ghế dài cửa sổ, hội đồng tín thác xì xào phía sau lưng bà. Cora cúi sát ghế dài cửa sổ, một bàn tay đặt phẳng lên lưng ghế phía trên đầu Leo, mặt bà ghé gần tai cậu; Leo nhìn xuống đôi bàn tay mình.

**CORA:** "Con nói thêm một lời nữa, Leo, là tối nay mái ấm Greenhill đưa con về ngay."

**S02_D** (7s) — Jenna khép môi, đứng lên chậm rãi, ánh mắt chuyển từ Cora sang hai đứa trẻ. Millie nắm tay Leo, xích sang một bên nhường chỗ cho cậu trên ghế dài cửa sổ.

**JENNA (VO):** "Vạch trần Cora thì cậu bé trả giá. Im lặng thì Millie trả giá."

**[LỰA CHỌN 9]**
* **9A (Đưa phiếu thay luật sư cho chủ tịch: trách nhiệm thuộc về người lớn)** → `S04_BROADCAST` *(cần cờ COUNSEL_LOG_FOUND: đi 2A)* · khi bị khóa: Cần tìm phiếu thay luật sư lúc 8 giờ sáng trước
* **9B (Cho Cora nói trước, để Leo khỏi phải nói)** → `END_REDEEM` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **9C (Rút yêu cầu, nhận năm mươi nghìn đô, để Leo ở lại với Cora)** → `END_BITTERSWEET`

### S04_BROADCAST · Hình phản chiếu, không phải bản sao · 73s

*Hai đứa trẻ đối diện: Từ `S02_BRINK`, `S02`*

> Jenna đặt hai tờ giấy than vào tay chủ tịch hội đồng: công chứng viên của Cora đã chứng nhận vết bớt của Leo trong phòng sau lúc tám giờ hai mươi. Cora chỉ vào cổ tay Leo, bảo hội đồng tự nhìn. Jenna hứa với Leo rằng hôm nay không ai đưa cậu đi đâu, nhúng khăn ăn vào ly nước, đưa ra và xin cho Millie đứng đối diện cậu; chủ tịch giơ tay chặn Cora định cắt lời. Đồng hồ lò sưởi chỉ gần mười giờ rưỡi. Hai cổ tay giơ lên ngang nhau: cùng một vết lưỡi liềm nhưng soi gương nhau, Cora vẽ thứ bà thấy trong gương chứ không phải một vết bớt. Leo tự lau vết mực bằng khăn ướt, khăn lem nâu. Cora chộp chiếc khăn bẩn, rít lên bảo Millie tự chà thử; Millie chà cổ tay mình, vết bớt vẫn nguyên, và Cora tái mặt.

**S04_BROADCAST_A** (7s) — Jenna đi tới bàn gỗ sồi, đặt hai tờ giấy than hồng và vàng vào tay chủ tịch hội đồng tóc bạc; ông cúi xuống đọc. Cận tờ phiếu hồng đóng dấu đổi luật sư lúc tám giờ sáng, tờ vàng lúc tám giờ hai mươi nằm bên dưới.

**S04_BROADCAST_B** (9s) — Jenna đứng ở đầu bàn gỗ sồi cạnh hai tờ giấy than, đối diện Cora; hội đồng nghiêng người nghe.

**JENNA:** "Công chứng viên của bà ta chứng nhận vết bớt của Leo trong phòng sau lúc tám giờ hai mươi. Chưa ai nhìn nó dưới ánh sáng ban ngày."

**S04_BROADCAST_C** (8s) — Cora giơ tay chỉ vào cổ tay phải của Leo trước hội đồng tín thác, trong khi Leo đứng cạnh bà tự giơ tay áo lên cho họ thấy vệt mực. Ngón trỏ Cora chĩa vào cổ tay Leo, vệt lưỡi liềm nâu lem ở một mép; cả hai gương mặt đều trong khung.

**CORA:** "Chỉ là ghi chú của công chứng viên! Các vị tự nhìn cổ tay thằng bé đi!"

**S04_BROADCAST_D** (10s) — Jenna quỳ ở đầu bàn gỗ sồi, nhúng chiếc khăn ăn trắng vào ly nước rồi chìa ra bằng hai ngón tay về phía hai đứa trẻ ngay ngoài khung hình, giọng nhẹ nhàng. Cora hít vào định cắt lời, nhưng bàn tay chủ tịch tóc bạc giơ lên chặn bà lại; quai hàm bà siết chặt.

**JENNA:** "Leo, hôm nay không ai đưa cháu đi đâu hết. Đứng đối diện Millie nhé. Còn nếu cháu muốn thì lau nó đi."

**S04_BROADCAST_E** (5s) — Cận chiếc đồng hồ đồng trên lò sưởi đá cẩm thạch, kim phút chỉ thiếu một chút là tới nửa giờ. Mắt xám lạnh của Cora liếc từ chiếc đồng hồ sang hai đứa trẻ, quai hàm siết lại.

**S04_BROADCAST_F** (7s) — Millie bên trái và Leo bên phải đứng đối diện nhau bên bàn gỗ sồi, mỗi đứa giơ một cổ tay mang vết lên ngang nhau giữa hai người. Cận hai cổ tay nhỏ giơ ngang nhau: vết bớt thật ở bên trái khung hình, vệt mực nâu ở bên phải khung hình, hai nét lưỡi liềm soi gương nhau.

**JENNA (VO):** "Cora vẽ thứ mà gương cho bà ta thấy."

**S04_BROADCAST_G** (6s) — Leo áp khăn ăn trắng ẩm lên cổ tay phải và lau, nét mặt nghiêm túc. Cận chiếc khăn ăn trắng vừa nhấc khỏi cổ tay nhỏ, một vệt nâu loang rộng giữa khăn.

**S04_BROADCAST_H** (8s) — Leo giơ chiếc khăn lem nâu lên cạnh cổ tay phải giờ đã sạch, giọng nhỏ và thật thà. Gương mặt Cora tái đi, bàn tay bà giơ lên chạm chiếc ghim cài áo lá vàng.

**LEO:** "Thấy chưa ạ? Lau nước là ra hết."

**S04_BROADCAST_I** (5s) — Cora chộp chiếc khăn lem nâu từ bàn tay nhỏ của Leo rồi chìa mạnh nó về phía Millie ngoài khung hình, quai hàm siết chặt, giọng rít lên.

**CORA:** "Vậy thì để con bé kia tự chà đi!"

**S04_BROADCAST_J** (8s) — Millie nhận chiếc khăn lem nâu từ một bàn tay người lớn chìa ra, lật sang góc sạch rồi chà mạnh lên cổ tay trái của mình; vết bớt nâu vẫn nguyên, giọng cô bé thản nhiên. Cận cổ tay trái nhỏ của Millie: vết bớt nâu vẫn nguyên vẹn, góc khăn trắng rút ra không dính màu.

**MILLIE:** "Của cháu thì không bao giờ ra đâu, thưa ông chủ tịch. Tắm cũng không trôi đâu."

**[LỰA CHỌN 10]**
* **10A (Mở niêm phong bản di chúc thật của ông Edmund)** → `S06_BOSS_SHOWDOWN`
* **10B (Cho Cora nói trước, không đọc di chúc)** → `END_REDEEM` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước

### S03_RECESS · Mười phút của chủ tịch · 20s

*Xin chủ tịch mười phút: Từ `S03_TERMS`*

> Jenna xin chủ tịch hội đồng mười phút. Ông xem chiếc đồng hồ quả quýt bạc rồi gật đầu một lần. Jenna chạy ngược về văn phòng luật: Cora bỏ quên cặp hồ sơ mở trên bàn, bản in lật ngược tuột ra cạnh bức ảnh khung bạc. Cùng một em bé, cùng một vết lưỡi liềm, nhưng sai cổ tay: Cora đã in một hình phản chiếu.

**S03_RECESS_A** (6s) — Trong phòng khách biệt thự, chủ tịch tóc bạc mở nắp chiếc đồng hồ quả quýt bạc, liếc nhìn rồi gật đầu một lần với Jenna đang xin mười phút. Máy theo Jenna chạy vội qua sân sỏi vắng về phía cổng sắt, tà áo khoác bay phía sau.

**S03_RECESS_B** (8s) — Jenna nhấc khung ảnh bạc khỏi kệ gỗ trong văn phòng vắng người. Cận cặp hồ sơ da đen của Cora bị bỏ lại mở trên bàn: tấm ảnh in bóng tuột ra cạnh cây bút vẽ màu nâu.

**JENNA (VO):** "Mười phút. Văn phòng chỉ cách đây năm phút, và bức ảnh của ông Edmund vẫn nằm trên kệ đó."

**S03_RECESS_C** (6s) — Cận hai tấm ảnh cạnh nhau: ở khung bạc, cổ tay có vết bớt nằm bên phải khung hình và con thỏ bông nằm bên trái; ở bản in của Cora, hai thứ đổi chỗ cho nhau.

**JENNA (VO):** "Cùng một em bé. Cùng một vết lưỡi liềm. Sai cổ tay. Cora đã in một hình phản chiếu."

**[LỰA CHỌN 11]**
* **11A (Đặt bức ảnh phòng trẻ lên bàn gỗ sồi)** → `S02_BRINK` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **11B (Dắt Leo ra bên cửa sổ, hỏi nhỏ cậu bé)** → `S02` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước

### S06_BOSS_SHOWDOWN · Câu "Không ạ" của cậu bé · 51s

*Đọc di chúc thật: Từ `S04_BROADCAST`*

> Cùng đường, Cora quỳ xuống ngang tầm mắt Leo, nhắc rằng bà là người giám hộ của cậu và ép cậu nói Jenna bắt cậu lau nó, nếu không tối nay mái ấm Greenhill sẽ đón cậu đi. Leo ngẩng cằm đáp: mẹ thật sẽ không bắt cháu nói dối. Mười giờ rưỡi đã qua mà bút của hội đồng chưa kịp nhúc nhích; chủ tịch mở niêm phong bản di chúc thật, Jenna đọc điều khoản bảy: biệt thự thuộc về con của người con trai ông, và bàn ăn của ông có chỗ cho mọi đứa trẻ nằm dưới quyền giám hộ của ngôi nhà. Điều khoản chín: cây bút của ông Edmund chỉ ký thay cho ngôi nhà khi người cầm nó còn trung thực với bọn trẻ.

**S06_BOSS_SHOWDOWN_A** (10s) — Cora quỳ xuống ngang tầm mắt Leo, hai bàn tay đặt trên đầu gối mình, mặt ghé sát mặt cậu; Leo đứng vững, mắt xanh tròn nhìn thẳng bà. Millie bước sát lại bên Leo, luồn bàn tay nhỏ của mình vào tay cậu, mắt nâu nhìn thẳng Cora.

**CORA:** "Bà là người giám hộ của con, Leo. Nói với họ là cô Jenna bắt con lau, không thì tối nay mái ấm Greenhill đón con đi."

**S06_BOSS_SHOWDOWN_B** (7s) — Bé Leo ngẩng cằm, mắt xanh tròn nhìn thẳng, nói đều đều với Cora ngoài khung; cổ tay phải sạch trơn buông bên người.

**LEO:** "Không ạ. Mẹ thật sẽ không bắt cháu nói dối."

**S06_BOSS_SHOWDOWN_F** (6s) — Cận chiếc đồng hồ đồng trên lò sưởi: kim phút chạm vạch nửa giờ; hai cây bút đóng nắp nằm yên trên tấm lót xanh phía trước.

**JENNA (VO):** "Mười giờ rưỡi đã qua. Bút của hội đồng chưa kịp nhúc nhích."

**S06_BOSS_SHOWDOWN_C** (8s) — Hai bàn tay Cora rời khỏi đầu gối; bà chậm rãi đứng thẳng lên, không nói gì. Cận dải niêm phong sáp đỏ trên bản di chúc thật được nhấc khỏi bìa da. Cận trang giấy da kem của bản di chúc thật mở phẳng trên bàn gỗ sồi, tiêu đề điều khoản bảy hiện rõ.

**S06_BOSS_SHOWDOWN_D** (11s) — Jenna cầm cuốn di chúc thật đang mở, đọc rõ từng chữ trước hội đồng tín thác. Jenna khép môi, nhìn về phía hai đứa trẻ đứng cạnh nhau bên bàn.

**JENNA:** "Điều khoản bảy. Căn nhà thuộc về con của con trai ông ấy. Bàn ăn của ông luôn có chỗ cho mọi đứa trẻ nằm dưới quyền giám hộ của ngôi nhà này."

**S06_BOSS_SHOWDOWN_E** (9s) — Bàn tay Cora khép chặt quanh cây bút máy đen nằm trên tấm lót bàn xanh, các ngón tay run lên. Jenna cầm tờ giấy từ bỏ quyền thừa kế bằng hai tay, chuẩn bị quyết định.

**JENNA (VO):** "Điều khoản chín. Cây bút của ông Edmund chỉ ký thay cho ngôi nhà này khi người cầm nó còn trung thực với bọn trẻ."

**[LỰA CHỌN 12]**
* **12A (Dùng điều khoản chín: rút bút khỏi tay Cora, đứng ra giám hộ Leo)** → `END_TRUE_SUPREME`
* **12B (Để Cora ký rút yêu cầu và lập quỹ cho Leo)** → `END_REDEEM` *(cần cờ BIRTHMARK_PHOTO_CHECKED: đi 1A hoặc 3A hoặc 6B hoặc 8B)* · khi bị khóa: Cần đối chiếu bức ảnh phòng trẻ năm 1996 với bản in của Cora trước
* **12C (Hủy toàn bộ hồ sơ mang tên Cora, không ngoại lệ)** → `END_HOLLOW`

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · BAD ENDING (KARMA) – Cánh cổng đóng lại *(Karma)*

Jenna ký vào tờ giấy từ bỏ quyền thừa kế mà chưa đối chiếu bức ảnh cũ. Cora gấp tờ giấy cất đi; cổng biệt thự Ravenel khóa lại sau lưng mẹ con Jenna. Qua cửa kính, Leo ngồi trên chiếc ghế của ông Edmund, tay áo xắn cao, và bản di chúc giả chính thức có hiệu lực.

**END_KARMA_A** (5s) — Cận nét bút ký của Jenna trên tờ giấy từ bỏ quyền thừa kế.

**END_KARMA_B** (9s) — Cora gấp tờ giấy đã ký cho vào túi áo vest dạ rồi quay lưng bước đi.

**CORA:** "Một lựa chọn biết điều đấy. Đây là séc của cô. Buổi đọc di chúc kết thúc tại đây, và cổng biệt thự sẽ khóa sau lưng cô."

**END_KARMA_C** (14s) — Jenna khép môi, nắm tay Millie đứng ngoài cổng sắt đã khóa, ngoái nhìn về phía biệt thự. Qua tấm kính cửa kiểu Pháp, Leo ngồi trên đệm nhung ở đầu bàn, tay áo xắn cao, bàn tay Cora đặt trên lưng ghế.

**JENNA (VO):** "Cánh cổng sắt đã khóa sau lưng mẹ con tôi. Qua tấm kính, Leo ngồi trên ghế của ông Edmund. Tôi còn chưa kịp nhìn kỹ bức ảnh đó. Tôi phải quay lại."

*Sau kết cục: Quay lại kiểm tra bức ảnh phòng trẻ → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Biên bản rút lại *(Redemption)*

Chủ tịch hỏi thẳng Cora ai đã vẽ vết trên cổ tay Leo, nếu không ông sẽ hỏi cậu bé. Cora gạt đi bằng một nét nguệch ngoạc của trẻ con; Jenna đặt cây bút dạ cạnh bản in lật trên bàn: bút vẫn còn trong cặp của bà. Cora tự ký biên bản thừa nhận bà vẽ vết bớt lên tay Leo và ghi tên Millie là người thừa kế thật, đặt cây bút của ông Edmund xuống trang giấy và đóng quỹ cho Leo trước hội đồng. Không ai bị bắt; bà chỉ được giữ căn nhà nhỏ ở cổng dưới sự giám sát, nhìn hai đứa trẻ chơi trên bãi cỏ từ ô cửa sổ.

**END_REDEEM_A** (10s) — Chủ tịch ngồi ở bàn gỗ sồi, bản in lật ngược đặt trước mặt, mắt nhìn thẳng Cora ngoài khung hình và nói dứt khoát. Cora nuốt khan, mắt xám lạnh lướt qua hàng thành viên hội đồng im lặng, không ai nhìn bà.

**CHỦ TỊCH:** "Bà Ravenel, hội đồng đang chờ. Hãy nói ai đã vẽ vết đó, không thì tôi sẽ hỏi thằng bé."

**END_REDEEM_B** (6s) — Cora gượng một nụ cười mỏng với chủ tịch ngoài khung hình, bàn tay siết mép bàn gỗ sồi.

**CORA:** "Chỉ là nét nguệch ngoạc của trẻ con, thưa ông chủ tịch. Nó mới sáu tuổi, sang thu là quên."

**END_REDEEM_C** (7s) — Jenna đặt cây bút dạ nâu cạnh bản in lật ngược trên bàn gỗ sồi trước mặt Cora, mắt nhìn thẳng, không chớp.

**JENNA:** "Thằng bé sẽ không quên. Cây bút dạ vẫn còn trong cặp của bà. Nói đi."

**END_REDEEM_D** (11s) — Cora đứng trước bàn gỗ sồi, ký biên bản rút yêu cầu thừa kế trước hội đồng, giọng đều và không còn kiêu ngạo. Cora đặt cây bút máy đen của ông Edmund nằm ngang trang biên bản đã ký, bàn tay run rẩy rút ra.

**CORA:** "Chính tôi đã vẽ vết bớt lên cổ tay thằng bé. Hãy ghi nhận Millie Rowe là người thừa kế thật của ông Edmund."

**END_REDEEM_E** (10s) — Jenna đứng đối diện Cora qua bàn gỗ sồi; Cora khẽ gật đầu chấp thuận, hai tay buông thõng.

**JENNA:** "Bà sẽ lập quỹ để Leo không bao giờ phải về lại mái ấm Greenhill, và bà chỉ được giữ căn nhà nhỏ ở cổng, không hơn."

**END_REDEEM_F** (11s) — Từ bãi cỏ nhìn lại: Cora đứng một mình sau ô cửa sổ căn nhà nhỏ ở cổng, hai tay trống không buông bên người, nhìn ra ngoài. Millie và Leo chia nhau một đĩa táo trên bãi cỏ thu ngập nắng.

**JENNA (VO):** "Cora giữ căn nhà nhỏ ở cổng, còn cây bút thì không. Leo giữ một chỗ ở bàn ăn, và không ai đưa cậu bé đi nữa."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Tấm séc và cậu bé ở lại *(Bittersweet)*

Jenna rút yêu cầu: cô ký tờ giấy từ bỏ bằng cây bút Cora chìa ra để đổi lấy năm mươi nghìn đô cho tương lai của Millie. Không còn đơn kiện thì hội đồng không còn gì để xét, Cora giữ biệt thự và giữ luôn cả Leo. Khi xe lăn bánh, qua cửa kính, Jenna thấy Cora cầm bút dạ kề sát cổ tay Leo, sắp tô lại vết lưỡi liềm lem; cô nhận tấm séc và sẽ không tha thứ cho mình.

**END_BITTERSWEET_A** (7s) — Jenna ký tên lên dòng cuối của tờ giấy từ bỏ quyền thừa kế bằng cây bút máy đen mà Cora chìa ra.

**END_BITTERSWEET_B** (10s) — Cora bên trái đẩy tấm séc kem nhỏ qua bàn về phía Jenna bên phải, tờ giấy đã ký nằm trong tay kia của bà; Jenna cài kín áo khoác, chìa tay về phía Millie ngoài khung hình. Leo nhìn theo Millie đang rời đi, tay còn nắm chặt vạt áo khoác xanh.

**CORA:** "Khôn ngoan đấy. Không đơn kiện thì không có phiên xét. Séc rút được từ thứ Sáu, còn Leo ở lại ngay đây với tôi."

**END_BITTERSWEET_C** (13s) — Jenna khép môi, nắm tay Millie bước ra cửa lớn trong khi phòng khách lùi lại phía sau. Qua tấm kính, bàn tay Cora cầm bút dạ nâu kề sát vết lưỡi liềm lem trên cổ tay phải Leo, đầu bút chưa chạm da, trong khi cậu nhìn chiếc xe rời đi.

**JENNA (VO):** "Tương lai của Millie đã được lo xong. Tương lai của Leo thì chưa. Tôi nhận tấm séc, và sẽ không bao giờ tha thứ cho mình."

*Sau kết cục: Quay lại: trao phiếu thay luật sư cho chủ tịch hội đồng → `S04_BROADCAST` · [⏪ Tìm lại bằng chứng] Về phiếu thay luật sư tám giờ → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Hai đứa trẻ dưới một mái nhà *(True)*

Chủ tịch hội đồng tuyên điều khoản bảy đã rõ, biệt thự thuộc về Millie Rowe; ông trượt tờ giấy từ bỏ chưa ký trở về chỗ ngồi của Cora rồi rút cây bút của ông Edmund khỏi tay bà theo điều khoản chín. Jenna ký giấy giám hộ cho Leo bằng chính cây bút đó, tên Cora bị gỡ khỏi giấy, còn Cora ngồi ở cuối bàn, trước tấm lót trống, nhìn hội đồng đứng dậy ra về. Leo hỏi liệu nếu ngoan cậu có được một người mẹ; Jenna đáp cậu không cần ngoan, và bánh kếp sắp nguội. Ngoài cổng mở, một chiếc va li nhỏ màu đỏ đứng một mình trên bậc thềm.

**END_TRUE_SUPREME_A** (8s) — Chủ tịch hội đồng trượt tờ giấy từ bỏ chưa ký về chỗ ngồi của Cora, dòng chữ ký vẫn bỏ trống, rồi tuyên bố bằng giọng điềm tĩnh. Bàn tay mặc tay áo than rút cây bút máy vàng khỏi các ngón tay Cora và đặt nó lên tấm lót xanh; các ngón tay Cora mở ra, trống rỗng.

**CHỦ TỊCH:** "Điều khoản bảy đã quá rõ. Biệt thự Ravenel thuộc về Millie Rowe."

**END_TRUE_SUPREME_B** (10s) — Cận ngòi bút máy đen của ông Edmund lướt ký lên dòng cuối của trang giấy giám hộ màu kem. Cora ngồi ở cuối bàn gỗ sồi, hai tay đặt trên tấm lót trống nơi cây bút từng nằm, trong khi hội đồng đứng dậy rời bàn, không ai nhìn bà.

**JENNA (VO):** "Thứ duy nhất tôi ký hôm đó là giấy giám hộ cho Leo, bằng chính cây bút của ông Edmund. Tên Cora đã bị gỡ khỏi đó."

**END_TRUE_SUPREME_C** (6s) — Leo ngồi trên ghế dài cửa sổ ngập nắng, ngước nhìn Jenna đang quỳ ngang tầm mắt cậu; cổ tay phải của cậu sạch trơn đặt trên đầu gối.

**LEO:** "Cô ơi... nếu cháu ngoan, cô sẽ làm mẹ cháu chứ?"

**END_TRUE_SUPREME_D** (10s) — Jenna quỳ ngang tầm mắt Leo, mỉm cười dịu dàng, giọng ấm và chậm. Millie vỗ vào chiếc đệm ghế dài cửa sổ nhường chỗ cho Leo; Leo trèo lên ngồi cạnh bạn.

**JENNA:** "Con không cần phải ngoan đâu, Leo. Con chỉ cần ở lại đây. Bánh kếp sắp nguội rồi."

**END_TRUE_SUPREME_E** (12s) — Jenna khép môi, nhìn về phía cánh cửa kiểu Pháp mở rộng, hai đứa trẻ nhòe nét trên ghế dài phía sau cô. Cổng sắt đã mở; trên bậc thềm trước cửa biệt thự, một chiếc va li nhỏ màu đỏ cũ đứng một mình, có nhãn giấy buộc ở quai.

**JENNA (VO):** "Điều khoản bảy. Và có người vừa tìm tới cửa."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_HOLLOW · SPECIAL ENDING – Ngôi nhà sạch, chiếc ghế trống *(Kết phụ)*

Jenna chọn hủy toàn bộ hồ sơ mang tên Cora, không ngoại lệ. Chủ tịch tuyên quyền giám hộ của Cora bị hủy và đóng dấu VOID đỏ lên hồ sơ của Leo, vì nó cũng nằm dưới tên Cora; không còn người giám hộ thì điều khoản bảy không còn chỗ nào cho cậu. Nhân viên mái ấm Greenhill đến đón Leo ngay trong ngày, dù sáng nay Jenna vừa hứa với cậu rằng không ai đưa cậu đi đâu. Millie đưa tay ra không kịp, rồi ngồi một mình trên ghế cửa sổ với hai quả táo. Jenna thắng cả cơ ngơi nhưng người nói thật duy nhất trong căn nhà bị đưa đi.

**END_HOLLOW_A** (8s) — Chủ tịch giơ chiếc dấu cao su đỏ lên trên hồ sơ giám hộ của Leo, nét mặt nghiêm nghị, giọng đều. Cận chiếc dấu cao su đỏ nhấc khỏi bìa hồ sơ giám hộ: chữ VOID đỏ hằn chéo lên tấm ảnh chân dung cậu bé tàn nhang kẹp ở bìa.

**CHỦ TỊCH:** "Quyền giám hộ của Cora bị hủy. Hôm nay nhà nước sẽ xếp chỗ cho cậu bé."

**END_HOLLOW_B** (7s) — Một nhân viên mái ấm Greenhill áo khoác xám nắm tay Leo dẫn ra cửa kiểu Pháp; cậu bé ngoái đầu nhìn lại. Bàn tay nhỏ của Millie đưa ra, các ngón tay chỉ chạm vào khoảng không nơi bàn tay Leo vừa rời khỏi.

**JENNA (VO):** "Tôi đã nói không ngoại lệ. Tôi quên mất cậu bé cũng là một ngoại lệ."

**END_HOLLOW_C** (7s) — Millie ngước nhìn mẹ, một giọt nước mắt trên má, hỏi bằng giọng nhỏ.

**MILLIE:** "Mẹ ơi, sao Leo phải đi? Bạn ấy là bạn của con mà."

**END_HOLLOW_D** (14s) — Millie ngồi một mình trên ghế dài cửa sổ, hai bàn tay nhỏ cầm hai quả táo đỏ; chỗ bên cạnh trống. Jenna đứng ở cửa kiểu Pháp trong căn phòng đã vắng, nhìn một chiếc xe nhỏ khuất dần sau cổng sắt.

**JENNA (VO):** "Tôi đã hứa với cậu bé hôm nay không ai đưa cậu đi đâu. Tôi thắng cả ngôi nhà, vậy mà cậu vẫn bị đưa đi."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

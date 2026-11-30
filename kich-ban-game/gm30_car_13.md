# KỊCH BẢN PHÂN NHÁNH — CAR 13: CHIẾC MŨ BẢO HIỂM TRONG THÙNG RÁC VÀ HỘP ĐEN XE SỐ 13

> Bản kịch bản game `GM30` (`kich-ban-game/30_car_13`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *CAR 13*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Thể thao tốc độ, điều tra kỹ thuật, giành lại vị trí xuất phát · Mỹ · Indianapolis · Đua xe công thức và dữ liệu hộp đen

**Cơ chế:** kịch bản game GM30 · 11 cảnh, 4 kết cục, 10 lựa chọn · 2 cờ: `telemetry_checked`, `brake_fluid_tested` · 1 lượt chơi 214–446s (trung vị 328s)

**Cấu trúc:** Ký giấy nhường xe số 13 sau lời chế giễu cân nặng, hay mở dữ liệu telemetry và mẫu dầu phanh trước giờ khóa vạch xuất phát?

> Trước giờ phân hạng tại Indianapolis, tay đua 25 tuổi Kate Novak bị ném mũ bảo hiểm vào thùng rác và bị chế nhạo cân nặng để ép nhường xe số 13 cho con cưng nhà tài trợ. Nhưng bản telemetry trong mũ và mẫu dầu phanh lại chỉ ra chiếc xe đã bị can thiệp.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `telemetry_checked` | Cần kiểm tra bản telemetry trong mũ bảo hiểm trước |
| `brake_fluid_tested` | Cần xét nghiệm mẫu dầu phanh xe số 13 trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Chiếc mũ trong thùng rác"]
    S01 --> C1{"LỰA CHỌN 1: Chiếc mũ trong thùng rác"}
    C1 -->|"1A · Mở mũ bảo hiểm kiểm tra bản telemetry (đặt cờ TELEMETRY_CHECKED)"| S01_INSPECT
    C1 -->|"1B · Đẩy trả tờ giấy truất suất vào mặt Troy"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Dữ liệu lúc 02:14"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Dữ liệu lúc 02:14"}
    C2 -->|"2A · Rút mẫu dầu phanh xe số 13 xét nghiệm ngay (đặt cờ BRAKE_FLUID_TESTED)"| S01_CLUE_HUB
    C2 -->|"2B · Nghe kỹ sư trưởng Mira Voss nói tại khoang"| S01_PRESSURE
    S01_TAUNT["S01_TAUNT · Đôi găng tay"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Đôi găng tay"}
    C3 -->|"3A · Mở mũ bảo hiểm kiểm tra bản in (đặt cờ TELEMETRY_CHECKED)"| S01_INSPECT
    C3 -->|"3B · Gặp kỹ sư trưởng Mira xin giữ suất đua"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Mẫu dầu phanh"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Mẫu dầu phanh"}
    C4 -->|"4A · Ra vạch xuất phát chất vấn trước tổ trọng tài (cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    C4 -->|"4B · Cầm thẻ dự bị ra pit wall chờ thời cơ"| S03
    S01_PRESSURE["S01_PRESSURE · Mốc năm giờ"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Mốc năm giờ"}
    C5 -->|"5A · Rời garage, ra khu pit wall chờ"| S03
    C5 -->|"5B · Đòi mười phút kiểm tra dữ liệu trong mũ (đặt cờ TELEMETRY_CHECKED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Bản in trước vạch xuất phát"]
    S02_BRINK --> C6{"LỰA CHỌN 6: Bản in trước vạch xuất phát"}
    C6 -->|"6A · Xem thứ Mira vừa mang ra vạch xuất phát (cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)"| S02
    C6 -->|"6B · Cắm thẳng máy phân tích dầu phanh lên tháp (cần cờ BRAKE_FLUID_TESTED: đi 2A)"| S04_BROADCAST
    S03["S03 · Ngoài hàng rào pit"]
    S03 --> S03_TERMS
    S02["S02 · Thẻ nhớ hộp đen"]
    S02 --> C7{"LỰA CHỌN 7: Thẻ nhớ hộp đen"}
    C7 -->|"7A · Truyền kết quả xét nghiệm dầu phanh lên tháp (cần cờ BRAKE_FLUID_TESTED: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · Cho Troy một cơ hội tự nộp thẻ tay đua (cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    C7 -->|"7C · Nhận hồ sơ sạch, xóa lệnh phạt rồi rời giải"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Báo động trên tháp điểm"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Báo động trên tháp điểm"}
    C8 -->|"8A · Hỏi thẳng Cole vì sao anh nộp tiền bảo lãnh"| S06_BOSS_SHOWDOWN
    C8 -->|"8B · Lấy lại hồ sơ sạch và rời giải ngay"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Chiếc xe dự bị"]
    S03_TERMS --> C9{"LỰA CHỌN 9: Chiếc xe dự bị"}
    C9 -->|"9A · Ký nhận chiếc xe dự bị chưa kiểm tra (khi CHƯA có cờ TELEMETRY_CHECKED (1A / 3A / 5B))"| END_KARMA
    C9 -->|"9B · Đưa bản telemetry bị chỉnh sửa cho trọng tài (cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)"| S02_BRINK
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Khoản bảo lãnh"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Khoản bảo lãnh"}
    C10 -->|"10A · Xé đơn truất suất, đội mũ vào chạy chính"| END_TRUE_SUPREME
    C10 -->|"10B · Buộc Troy ký biên bản nhận tội trước trọng tài (cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)"| END_REDEEM
    END_REDEEM(["REDEMPTION ENDING · Tự thú trên đường pit"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Sạch tên nhưng rời đường đua"])
    END_KARMA(["BAD ENDING (KARMA) · Cờ đen ở vòng khởi động"])
    END_TRUE_SUPREME(["TRUE ENDING · Đội lại mũ số 13"])
```

### Tuyến nhân vật
* **Kate:** Tay đua xe số 13 bị loại trước giải / Nữ chính
* **Cole:** Giám đốc chiến thuật đường đua, người giữ suất đăng ký cho Kate
* **Troy:** Tay đua nhà tài trợ cướp xe số 13 và pha dầu phanh
* **Mira:** Kỹ sư trưởng đội đua, tưởng phản bội nhưng giữ lại bản dữ liệu gốc

**Chủ đề:** Đồng hồ bấm giờ và dữ liệu hộp đen không biết nói dối

---

### S01 · Chiếc mũ trong thùng rác · 36s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Mũ bảo hiểm của Kate bị ném vào thùng rác trước ống kính khu paddock. Troy đổ lỗi phanh nóng cho cân nặng của cô để ép ký nhường xe số 13, còn Cole nhặt chiếc mũ đặt lại lên bàn.

**S01_A** (5s) — Kate khép môi, nhìn chằm chằm về phía thùng rác thép cạnh xe số 13.

**KATE (VO):** "Họ ném mũ bảo hiểm của tôi vào thùng rác trước mọi ống kính paddock."

**S01_B** (10s) — Troy cười khẩy, đẩy tờ giấy truất suất đua qua mặt bàn thép. Cận con dấu đỏ truất suất đua xe số 13 trên tờ đơn.

**TROY:** "Thừa ba ký so với chuẩn, Novak. Cô làm cháy phanh rồi. Ký giấy nhường suất để tay đua thật sự cầm lái số 13."

**S01_C** (11s) — Kate khép môi, đầu ngón tay dừng trên mép tờ đơn, không hề run.

**KATE (VO):** "Tôi đưa xe số 13 lên hàng đầu suốt mùa giải. Ba ký chưa bao giờ làm sôi dầu phanh."

**S01_D** (10s) — Cole nhấc chiếc mũ bảo hiểm đỏ thẫm khỏi thùng rác thép, bước về bàn. Cole đặt chiếc mũ bảo hiểm số 13 xuống trước mặt Kate.

**COLE:** "Trọng tài khóa danh sách xuất phát lúc năm giờ. Trong mũ của cô vẫn kẹp bản in telemetry sáng nay."

**[LỰA CHỌN 1]**
* **1A (Mở mũ bảo hiểm kiểm tra bản telemetry)** → `S01_INSPECT` *(đặt cờ TELEMETRY_CHECKED)*
* **1B (Đẩy trả tờ giấy truất suất vào mặt Troy)** → `S01_TAUNT`

### S01_INSPECT · Dữ liệu lúc 02:14 · 40s

*Kiểm tra telemetry: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Mặc Troy giục ký, Kate rút bản in telemetry trong mũ bảo hiểm và phát hiện thông số vòng chạy của cô đã bị cộng thêm 0,8 giây lúc rạng sáng.

**S01_INSPECT_A** (8s) — Máy lướt dọc mép bàn thép tới Kate đang mở lớp lót trong mũ bảo hiểm.

**S01_INSPECT_B** (11s) — Troy dựa vào tủ đồ nghề đỏ, gõ mặt đồng hồ đeo tay vẻ sốt ruột.

**TROY:** "Chẳng ai đọc dữ liệu thô đâu, Kate. Bảng giờ đã loại cô rồi. Ký giấy rồi dọn đồ đi."

**S01_INSPECT_C** (10s) — Cận dòng nhật ký vòng chạy bị sửa trên bản in telemetry. Kate khép môi, chậm rãi ngước mắt khỏi trang giấy nhìn về phía Cole.

**KATE (VO):** "Hai giờ mười bốn phút sáng nay. Ai đó đã cộng tay tám phần mười giây vào nhật ký của tôi. Vòng chạy thật của tôi nhanh hơn Troy."

**S01_INSPECT_D** (11s) — Cole đứng cạnh kích nâng xe, ánh mắt thoáng nét tán thưởng.

**COLE:** "Phần lớn tay đua đều thu dọn đồ đạc sau khi bị loại. Cô là người đầu tiên kiểm tra lại mốc giờ."

**[LỰA CHỌN 2]**
* **2A (Rút mẫu dầu phanh xe số 13 xét nghiệm ngay)** → `S01_CLUE_HUB` *(đặt cờ BRAKE_FLUID_TESTED)*
* **2B (Nghe kỹ sư trưởng Mira Voss nói tại khoang)** → `S01_PRESSURE`

### S01_TAUNT · Đôi găng tay · 40s

*Đáp trả Troy: Từ `S01`*

> Kate tháo găng tay đập xuống bàn. Troy thản nhiên chỉ vào tờ đơn: nhà tài trợ của hắn trả tiền động cơ, nên cô có giận dữ cũng mất chỗ ngồi.

**S01_TAUNT_A** (9s) — Kate tháo đôi găng tay đua, cổ tay còn hằn vết dây đai. Đôi găng tay đập mạnh xuống mặt bàn thép.

**S01_TAUNT_B** (10s) — Kate đứng thẳng trước bàn thép, một tay chống lên mặt bàn, giọng đanh gọn.

**KATE:** "Anh không theo kịp tốc độ vào cua của tôi dưới trời mưa, nên nhà tài trợ của bố anh mới mua đứt ghế lái của tôi."

**S01_TAUNT_C** (11s) — Troy khoanh tay tựa vào lốp trước xe số 13, vẻ mặt bình thản. Troy gõ ngón tay lên tờ giấy truất suất đua.

**TROY:** "Vậy thì bước ra khỏi garage đi. Nhà tài trợ sở hữu khung gầm này. Tên cô bị gạch khỏi xe rồi."

**S01_TAUNT_D** (10s) — Kate khép môi, thở ra chậm rãi rồi nhìn sang chiếc mũ bảo hiểm số 13 trên bàn.

**KATE (VO):** "Còn ba mươi phút tới giờ khóa sổ. Đáp trả hắn nghe hả giận thật, nhưng chẳng lấy lại được buồng lái."

**[LỰA CHỌN 3]**
* **3A (Mở mũ bảo hiểm kiểm tra bản in)** → `S01_INSPECT` *(đặt cờ TELEMETRY_CHECKED)*
* **3B (Gặp kỹ sư trưởng Mira xin giữ suất đua)** → `S01_PRESSURE`

### S01_CLUE_HUB · Mẫu dầu phanh · 40s

*Xét nghiệm dầu phanh: Từ `S01_INSPECT`*

> Kate đưa mẫu dầu phanh từ cụm phanh xe số 13 vào máy phân tích tại garage và phát hiện dung môi sôi thấp đã bị pha vào ngay trước vòng chạy đánh giá.

**S01_CLUE_HUB_A** (11s) — Kate khép môi, đọc chỉ số hóa chất trên màn hình máy phân tích. Cận dòng cảnh báo dầu phanh bị pha loãng trên màn hình máy phân tích.

**KATE (VO):** "Xe số 13, cụm phanh trước của tôi. Dung môi sôi thấp đã bị pha vào dầu phanh mười phút trước lượt chạy."

**S01_CLUE_HUB_B** (7s) — Nụ cười của Troy tắt hẳn, anh ta đưa tay kéo khóa cổ áo đua.

**S01_CLUE_HUB_C** (10s) — Troy vươn tay qua bàn định giật máy phân tích, giọng hạ thấp.

**TROY:** "Đó là dung dịch súc rửa còn sót từ buổi tập thứ Ba. Rút cái máy đó ra trước khi tự biến mình thành trò cười."

**S01_CLUE_HUB_D** (12s) — Cole đặt dây cáp truyền dữ liệu cạnh tay Kate, nói nhỏ.

**COLE:** "Lưu kết quả lại. Hai mươi phút nữa trọng tài đi kiểm tra vạch xuất phát. Cô quyết định thứ gì sẽ hiện lên tháp điểm."

**[LỰA CHỌN 4]**
* **4A (Ra vạch xuất phát chất vấn trước tổ trọng tài)** → `S02_BRINK` *(cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra bản telemetry trong mũ bảo hiểm trước
* **4B (Cầm thẻ dự bị ra pit wall chờ thời cơ)** → `S03`

### S01_PRESSURE · Mốc năm giờ · 40s

*Sức ép từ kỹ sư trưởng: Từ `S01_INSPECT`, `S01_TAUNT`*

> Kỹ sư trưởng Mira bước vào, thông báo tổ trọng tài sẽ khóa danh sách lúc năm giờ và đội đua sẽ bị phạt mười bậc xuất phát nếu chưa chốt tay đua.

**S01_PRESSURE_A** (7s) — Mira cầm bảng kẹp kim loại bước vào khoang garage, cả phòng lặng đi.

**S01_PRESSURE_B** (10s) — Mira bấm dừng đồng hồ trên tay, không nhìn lên Kate.

**MIRA:** "Trọng tài khóa vạch xuất phát lúc năm giờ. Chưa ký giấy bàn giao sẽ khiến đội bị phạt lùi mười bậc, Novak."

**S01_PRESSURE_C** (12s) — Kate khép môi, nhìn đồng hồ điện tử trên tường garage nhảy sang phút mới.

**KATE (VO):** "Hai mùa đông tôi cùng bà lắp ráp chiếc xe số 13, vậy mà bà lại tới đòi ghế lái của tôi cho hắn."

**S01_PRESSURE_D** (11s) — Mira đặt cây bút thép cạnh chiếc mũ bảo hiểm số 13.

**MIRA:** "Rời khoang kỹ thuật hoặc chứng minh vì sao tên cô đáng giữ trên khung xe đó. Đừng phí mấy phút còn lại."

**[LỰA CHỌN 5]**
* **5A (Rời garage, ra khu pit wall chờ)** → `S03`
* **5B (Đòi mười phút kiểm tra dữ liệu trong mũ)** → `S01_INSPECT` *(đặt cờ TELEMETRY_CHECKED)*

### S02_BRINK · Bản in trước vạch xuất phát · 33s

*Đưa bản telemetry: Từ `S01_CLUE_HUB`, `S03_TERMS`*

> Kate bước tới bàn điều hành đường pit, giơ bản in telemetry đã bị sửa lúc 02:14 sáng. Troy cười lớn bảo tờ giấy là đồ giả và khẳng định chính Mira đã gạch tên cô.

**S02_BRINK_A** (6s) — Máy theo Kate cầm bản in telemetry bước dọc vạch xuất phát, các kỹ thuật viên quay đầu nhìn.

**S02_BRINK_B** (10s) — Kate giơ bản in telemetry trước bàn điều hành khu kỹ thuật, giọng đanh rõ.

**KATE:** "Hai giờ mười bốn phút sáng nay. Có kẻ đã cộng tám phần mười giây vào nhật ký của tôi. Thành tích thật của tôi giành vị trí dẫn đầu."

**S02_BRINK_C** (11s) — Troy cười lớn, liếc quanh nhóm kỹ thuật viên gần nhất để tìm người hùa theo.

**TROY:** "Cô ta tự in tờ giấy đó! Chính bà Mira đã loại cô ta sáng nay. Ai đó đưa cô ta khỏi mặt đường đua đi."

**S02_BRINK_D** (6s) — Mira bước khỏi xe kỹ thuật tiến thẳng lên, tiếng cười của Troy tắt hẳn.

**[LỰA CHỌN 6]**
* **6A (Xem thứ Mira vừa mang ra vạch xuất phát)** → `S02` *(cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra bản telemetry trong mũ bảo hiểm trước
* **6B (Cắm thẳng máy phân tích dầu phanh lên tháp)** → `S04_BROADCAST` *(cần cờ BRAKE_FLUID_TESTED: đi 2A)* · khi bị khóa: Cần xét nghiệm mẫu dầu phanh xe số 13 trước

### S03 · Ngoài hàng rào pit · 34s

*Ra vạch xuất phát: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Tại vạch xuất phát, tên của Kate trên bảng pit đã bị dán đè. Cô đứng sau vạch vàng cạnh Cole trong khi Troy tựa vào buồng lái xe số 13 cười cợt trước ống kính.

**S03_A** (6s) — Toàn cảnh vạch xuất phát đông đúc, Kate bước dọc pit wall cạnh Cole.

**S03_B** (11s) — Cận bảng tên trên tường chắn pit đã bị dán băng keo trắng. Kate khép môi, đứng thẳng lưng sau vạch vàng khu kỹ thuật.

**KATE (VO):** "Họ đã dán sẵn tên hắn đè lên tên tôi trên bảng điều hành. Lớp keo vẫn còn mới."

**S03_C** (12s) — Troy đứng cạnh buồng lái xe số 13, giơ chai nước về phía Kate giữa đám đông kỹ thuật viên.

**TROY:** "Xem ai ra đứng nhìn từ hàng rào kìa. Vẫy chào máy quay đi, Novak. Xe số 13 vừa vặn với tôi lắm."

**S03_D** (5s) — Bàn tay Kate siết chặt thanh chắn thép lạnh ngắt trên tường pit.

*Đứng yên nghe Troy đưa ra điều kiện → `S03_TERMS`*

### S02 · Thẻ nhớ hộp đen · 38s

*Mira lên tiếng: Từ `S02_BRINK`*

> Mira đặt thẻ nhớ hộp đen nguyên bản của xe số 13 lên bàn điều hành: bà đã rút bản gốc cất đi trước khi máy chủ bị sửa lúc rạng sáng. Kate nhìn người thầy cũ bằng ánh mắt hoàn toàn khác.

**S02_A** (12s) — Mira bước tới bàn điều hành, đặt thẻ nhớ hộp đen bọc kim loại xuống.

**MIRA:** "Thẻ hộp đen gốc từ xe số 13. Cậu nghĩ ai đã rút nó ra trước khi cậu xóa máy chủ hả, Troy?"

**S02_B** (6s) — Troy chết sững cạnh buồng lái, bàn tay trượt khỏi thanh bảo vệ.

**S02_C** (9s) — Kate khép môi nhìn Mira, người kỹ sư trưởng khẽ gật đầu.

**KATE (VO):** "Tôi cứ ngỡ bà đã bán chỗ ngồi của mình. Hóa ra bà rút thẻ nhớ để giữ lại vòng chạy cho tôi."

**S02_D** (11s) — Cole lùi khỏi bàn điều hành, đưa bộ tai nghe chỉ huy đường đua cho Kate.

**COLE:** "Xe số 13 đã tiếp đủ nhiên liệu và hợp lệ, Kate. Đua với hắn, tố cáo hắn hay rời đi, tôi đều đứng về phía cô."

**[LỰA CHỌN 7]**
* **7A (Truyền kết quả xét nghiệm dầu phanh lên tháp)** → `S04_BROADCAST` *(cần cờ BRAKE_FLUID_TESTED: đi 2A)* · khi bị khóa: Cần xét nghiệm mẫu dầu phanh xe số 13 trước
* **7B (Cho Troy một cơ hội tự nộp thẻ tay đua)** → `END_REDEEM` *(cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra bản telemetry trong mũ bảo hiểm trước
* **7C (Nhận hồ sơ sạch, xóa lệnh phạt rồi rời giải)** → `END_BITTERSWEET`

### S04_BROADCAST · Báo động trên tháp điểm · 36s

*Công bố mẫu dầu phanh: Từ `S02_BRINK`, `S02`*

> Kết quả dầu phanh bị pha dung môi cùng lịch sử quẹt thẻ của Troy hiện lên bảng điện tử cổng xuất phát. Bị dồn vào chân tường, Troy tố ngược rằng chính Cole đã bỏ tiền túi giữ hợp đồng trói Kate.

**S04_BROADCAST_A** (8s) — Kate cắm đầu cáp từ máy phân tích dầu phanh vào bàn điều hành. Bảng điện tử trên cổng xuất phát sáng lên, cả khu kỹ thuật đồng loạt ngước nhìn. Cận cảnh báo dầu phanh bị pha loãng cùng mã thẻ của Troy Keller.

**S04_BROADCAST_B** (11s) — Kate đứng cạnh máy phân tích trên tường pit, chỉ thẳng về phía Troy.

**KATE:** "Dung môi trong bầu phanh chính của tôi, quẹt bằng thẻ của anh mười phút trước lượt chạy. Giờ đổ lỗi cho cân nặng nữa đi."

**S04_BROADCAST_C** (10s) — Troy lùi sát tường pit, chỉ tay sang Cole, mồ hôi lấm tấm trên trán.

**TROY:** "Chính Cole đã ký giấy miễn trừ! Còn tiền bảo lãnh suất đua của cô? Anh ta tự bỏ tiền túi đấy. Hỏi xem anh ta muốn đổi lấy gì."

**S04_BROADCAST_D** (7s) — Cole không đáp trả Troy, ánh mắt chỉ dừng lại ở Kate.

**[LỰA CHỌN 8]**
* **8A (Hỏi thẳng Cole vì sao anh nộp tiền bảo lãnh)** → `S06_BOSS_SHOWDOWN`
* **8B (Lấy lại hồ sơ sạch và rời giải ngay)** → `END_BITTERSWEET`

### S03_TERMS · Chiếc xe dự bị · 39s

*Tại tường chắn pit: Từ `S03`*

> Qua tường chắn pit, Troy chìa tờ đơn truất suất: nếu Kate ký nhường xe số 13 chính thức, hắn sẽ cho cô chạy chiếc xe dự bị chưa căn chỉnh ở cuối đoàn.

**S03_TERMS_A** (10s) — Troy chìa bút và tờ giấy truất suất đua qua tường chắn pit.

**TROY:** "Ký giấy nhường suất rồi lấy chiếc khung dự bị ở cuối hàng đi. Ít ra cô còn được xuất phát."

**S03_TERMS_B** (11s) — Kate khép môi, nhìn thẳng vào vẻ đắc ý của Troy bên kia tường.

**KATE (VO):** "Một chiếc xe dự bị chưa căn chỉnh với bộ lốp nguội ngắt. Hắn muốn tôi bị phất cờ đen loại ngay vòng đầu."

**S03_TERMS_C** (12s) — Mira đi ngang xe kỹ thuật, dừng lại nửa bước mà không quay đầu.

**MIRA:** "Dù hôm nay cô bước lên chiếc xe nào, Novak, hãy chắc rằng mình đã đọc kỹ hồ sơ của nó."

**S03_TERMS_D** (6s) — Tờ giấy truất suất nằm giữa hai người trên thành tường, tay Kate dừng cách cây bút một khoảng.

**[LỰA CHỌN 9]**
* **9A (Ký nhận chiếc xe dự bị chưa kiểm tra)** → `END_KARMA` *(khi CHƯA có cờ TELEMETRY_CHECKED (1A / 3A / 5B))*
* **9B (Đưa bản telemetry bị chỉnh sửa cho trọng tài)** → `S02_BRINK` *(cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra bản telemetry trong mũ bảo hiểm trước

### S06_BOSS_SHOWDOWN · Khoản bảo lãnh · 40s

*Đối chất với Cole: Từ `S04_BROADCAST`*

> Cole thừa nhận anh đã thế chấp bằng chiến thuật viên của mình để giữ tên Kate trên đăng ký xe số 13, vì chỉ tay đua chính mới có quyền yêu cầu niêm phong kiểm định. Troy hoảng loạn van xin cô đừng nộp mẫu dầu cho trọng tài.

**S06_BOSS_SHOWDOWN_A** (12s) — Cole nhìn thẳng vào Kate, lần đầu tiên không giấu vẻ lo lắng suốt buổi chiều.

**COLE:** "Tôi đã đặt cược bằng chiến thuật viên của mình để giữ xe số 13 đứng tên cô. Chỉ tay đua chính mới có quyền đòi kiểm định hộp đen."

**S06_BOSS_SHOWDOWN_B** (10s) — Kate khép môi, mắt không rời Cole bên tường chắn pit.

**KATE (VO):** "Anh ấy đã đánh cược cả sự nghiệp vào thành tích vòng chạy của tôi trước cả khi tôi biết chiếc xe bị phá."

**S06_BOSS_SHOWDOWN_C** (11s) — Troy mất sạch vẻ ngạo mạn, giọng run rẩy khi trọng tài tiến lại gần.

**TROY:** "Kate, khoan đã. Tôi sẽ đền toàn bộ tiền phạt nhà tài trợ. Đừng để trọng tài cấm thi đấu tôi suốt đời."

**S06_BOSS_SHOWDOWN_D** (7s) — Kate đặt hai tay lên chiếc mũ bảo hiểm số 13 cạnh buồng lái, đưa ra quyết định cuối.

**[LỰA CHỌN 10]**
* **10A (Xé đơn truất suất, đội mũ vào chạy chính)** → `END_TRUE_SUPREME`
* **10B (Buộc Troy ký biên bản nhận tội trước trọng tài)** → `END_REDEEM` *(cần cờ TELEMETRY_CHECKED: đi 1A hoặc 3A hoặc 5B)* · khi bị khóa: Cần kiểm tra bản telemetry trong mũ bảo hiểm trước

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Tự thú trên đường pit *(Redemption)*

Troy ký biên bản thừa nhận đã can thiệp dữ liệu và rút lui khỏi mùa giải. Mira trao lại tai nghe chỉ huy cho Kate sau khi đội kỹ thuật đã thay sạch dầu phanh xe số 13.

**END_REDEEM_A** (10s) — Troy đứng trước bàn điều hành, không còn cười, tay run rẩy ký mặt sau tờ đơn.

**TROY:** "Tôi đã can thiệp nhật ký vòng chạy và dầu phanh. Tôi xin rút tên khỏi toàn bộ mùa giải năm nay."

**END_REDEEM_B** (9s) — Mira nhấc bộ tai nghe liên lạc khỏi bàn điều hành và đưa tận tay cho Kate.

**MIRA:** "Đội kỹ thuật đã súc rửa đường ống phanh hai lần rồi. Kéo khóa áo đua lên đi, Novak. Xe đang chờ cô."

**END_REDEEM_C** (11s) — Kate khép môi, đặt tay lên chiếc mũ bảo hiểm số 13 trên thân xe.

**KATE (VO):** "Án treo giò một mùa giải vẫn còn nhẹ so với những gì hắn làm. Dù sao thì xe số 13 đã được rửa sạch phanh, hợp lệ và chờ tôi trên vạch xuất phát."

*Sau kết cục: Quay lại lúc Mira đưa thẻ hộp đen → `S02` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Sạch tên nhưng rời đường đua *(Bittersweet)*

Cole hủy tờ đơn truất suất và giữ sạch hồ sơ cho Kate. Cô cầm mũ bảo hiểm rời Indianapolis, nhưng phía sau lưng, Troy vẫn thoát án phạt và leo lên một chiếc xe khác.

**END_BITTERSWEET_A** (7s) — Cole viết chữ VOID đậm ngang tờ giấy truất suất đua.

**END_BITTERSWEET_B** (9s) — Cole trao lại chiếc mũ bảo hiểm số 13 cho Kate ở lối ra đường pit.

**COLE:** "Bằng đua của em đã sạch và tiền bảo lãnh cũng xong. Em nhất định phải rời đi trước khi cờ xanh phất sao?"

**END_BITTERSWEET_C** (13s) — Kate khép môi bước ra cổng, phía xa Troy đang cười nói cạnh một buồng lái khác.

**KATE (VO):** "Tôi giữ được hồ sơ sạch. Sau lưng tôi, Troy đã cài dây an toàn trên một chiếc xe khác. Lần tới, tôi sẽ phơi bày tới dòng cuối cùng."

*Sau kết cục: Quay lại truyền kết quả dầu phanh lên tháp → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Cờ đen ở vòng khởi động *(Karma)*

Kate ký giấy và lên chạy khi chưa kiểm tra kỹ thuật. Áp suất phanh tụt ngay vòng làm nóng khiến trọng tài phất cờ đen loại cô, còn Troy ung dung chiếm trọn xe số 13.

**END_KARMA_A** (5s) — Cận chữ ký thật của Kate viết lên dòng cuối tờ giấy truất suất đua.

**END_KARMA_B** (9s) — Troy gấp tờ đơn đã ký bỏ vào túi áo đua rồi quay lưng cười.

**TROY:** "Bị phất cờ đen ngay vòng khởi động trên chiếc xe dự bị chưa căn chỉnh. Giờ thì cô văng khỏi danh sách rồi, Novak."

**END_KARMA_C** (14s) — Kate khép môi, ngồi một mình trên tường chắn pit trống trải, nhìn chiếc mũ bảo hiểm số 13.

**KATE (VO):** "Bị loại trước cả khúc cua số hai chỉ vì tôi chưa kiểm tra xe. Sự thật nằm ngay trong chiếc mũ bảo hiểm. Tôi phải quay lại tìm nó."

*Sau kết cục: Quay lại kiểm tra dữ liệu trong mũ → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Đội lại mũ số 13 *(True)*

Trọng tài thu hồi giấy phép của Troy. Kate xé đôi tờ giấy truất suất, đội lại chiếc mũ bảo hiểm số 13 và xuất phát ở vị trí dẫn đầu với Cole giữ kênh bộ đàm.

**END_TRUE_SUPREME_A** (7s) — Kate xé đôi tờ giấy truất suất đua ngay trên mũi xe số 13.

**END_TRUE_SUPREME_B** (9s) — Kate đội chiếc mũ bảo hiểm đỏ thẫm lên đầu, quay sang nhìn Cole.

**KATE:** "Hôm nay Troy mất bằng đua. Giữ kênh bộ đàm mở nhé, Cole. Em nợ anh một chiếc cúp."

**END_TRUE_SUPREME_C** (11s) — Cole chạm nhẹ lên vành mũ của Kate khi đèn xanh xuất phát bật sáng.

**COLE:** "Vị trí xuất phát đầu là của em, Novak. Đưa xe số 13 cán đích đầu tiên đi, bữa tối nay anh mời."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

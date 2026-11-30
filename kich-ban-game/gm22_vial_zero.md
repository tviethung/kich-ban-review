# KỊCH BẢN PHÂN NHÁNH — VIAL ZERO: ỐNG MÁU SỐ KHÔNG VÀ BẢN KHẾ ƯỚC ĐÊM

> Bản kịch bản game `GM22` (`kich-ban-game/22_vial_zero`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *VIAL ZERO*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Huyết tộc đô thị, bí ẩn y sinh, đối đầu hội đồng · Mỹ · New Orleans · Huyết tộc và hợp đồng máu hiếm

**Cơ chế:** kịch bản game GM22 · 12 cảnh, 6 kết cục, 12 lựa chọn · 2 cờ: `lysis_assay_run`, `toxicity_logs_found` · 1 lượt chơi 131–488s (trung vị 308s)

**Cấu trúc:** Ký khế ước hiến một ống máu mỗi đêm để giữ phòng khám, hay xét nghiệm Vial Zero rồi bắt chính chủ tịch uống liều của hắn?

> Bác sĩ huyết học Elena Marsh ở New Orleans có nhóm máu Rh-null hiếm gặp. Chủ tịch hội đồng đêm Cassian đóng nhẫn lên ống máu đầu tiên của cô và ép cô ký khế ước hiến một ống mỗi đêm, nếu không nửa đêm phòng khám của cô bị niêm phong. Cassian nói mười hai người trong hội đồng sống nhờ máu cô. Khi chạy xét nghiệm, Elena thấy chính liều gấp đôi do hắn rót đang rút cạn tủy các trưởng lão, còn chiếc cốc thứ mười hai của hắn chưa từng có một giọt.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `lysis_assay_run` | Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước |
| `toxicity_logs_found` | Cần mở nhật ký độc tính của hội đồng trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ống máu mỗi đêm"]
    S01 --> C1{"LỰA CHỌN 1: Ống máu mỗi đêm"}
    C1 -->|"1A · Chạy xét nghiệm phân giải trên ống Vial Zero (đặt cờ LYSIS_ASSAY_RUN)"| S01_INSPECT
    C1 -->|"1B · Gạt khế ước khỏi bàn, từ chối thẳng"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Phản ứng phân giải tế bào"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Phản ứng phân giải tế bào"}
    C2 -->|"2A · Truy cập trạm lưu trữ xem hồ sơ bệnh án hội đồng (đặt cờ TOXICITY_LOGS_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Mang phiếu phân giải xuống đại sảnh hội đồng"| S03
    S01_TAUNT["S01_TAUNT · Khế ước rơi xuống sàn"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Khế ước rơi xuống sàn"}
    C3 -->|"3A · Đặt ống Vial Zero vào máy phân tích (đặt cờ LYSIS_ASSAY_RUN)"| S01_INSPECT
    C3 -->|"3B · Nhìn ra cửa kính: ai đang bước tới?"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Nhật ký độc tính bị giấu"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Nhật ký độc tính bị giấu"}
    C4 -->|"4A · Tới đại sảnh, vạch mặt Cassian bằng phiếu xét nghiệm (cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C4 -->|"4B · Giữ kín nhật ký, vào đại sảnh nghe điều kiện của họ trước"| S03
    S03["S03 · Mười hai chiếc cốc"]
    S03 --> C5{"LỰA CHỌN 5: Mười hai chiếc cốc"}
    C5 -->|"5A · Ngồi im, nghe Cassian đưa ra điều kiện"| S03_TERMS
    C5 -->|"5B · Đặt phiếu xét nghiệm phân giải lên bàn ngay (cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C5 -->|"5C · Đứng dậy giữa chừng, cầm Vial Zero bước ra cửa"| END_RUNAWAY
    S01_PRESSURE["S01_PRESSURE · Niêm phong lúc nửa đêm"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Niêm phong lúc nửa đêm"}
    C6 -->|"6A · Xuống đại sảnh nghe điều kiện của hội đồng"| S03
    C6 -->|"6B · Dùng giờ cuối chạy máy xét nghiệm máu (đặt cờ LYSIS_ASSAY_RUN)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Bốn mươi hai phần trăm phân giải"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Bốn mươi hai phần trăm phân giải"}
    C7 -->|"7A · Xem Ysolde đặt thứ gì lên bàn hội đồng (cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)"| S02
    C7 -->|"7B · Mở khóa nhật ký độc tính bằng vân tay trên xe đẩy y tế (cần cờ TOXICITY_LOGS_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Để Corin đóng dấu hủy khế ước, rời đại sảnh"| END_BITTERSWEET
    S03_TERMS["S03_TERMS · Giọt sáp trên ô chữ ký"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Giọt sáp trên ô chữ ký"}
    C8 -->|"8A · Ký điều khoản cuối, giao hết quyền giám sát (khi CHƯA có cờ LYSIS_ASSAY_RUN (1A / 3A / 6B))"| END_KARMA
    C8 -->|"8B · Đặt phiếu phân giải tế bào lên bàn hội đồng (cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C8 -->|"8C · Gạt khế ước, cầm Vial Zero bước thẳng ra cửa"| END_RUNAWAY
    S02["S02 · Những chiếc cốc bị pha loãng"]
    S02 --> C9{"LỰA CHỌN 9: Những chiếc cốc bị pha loãng"}
    C9 -->|"9A · Mở khóa nhật ký độc tính bằng vân tay trên xe đẩy y tế (cần cờ TOXICITY_LOGS_FOUND: đi 2A)"| S04_BROADCAST
    C9 -->|"9B · Ép Cassian tự thú nhận trước hội đồng (cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C9 -->|"9C · Để Corin hủy khế ước, rời đại sảnh"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Cạn cốc đi, Chủ tịch"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Cạn cốc đi, Chủ tịch"}
    C10 -->|"10A · Chạy tới đỡ trưởng lão đang chao đảo"| S05_COLLAPSE
    C10 -->|"10B · Nhận lời Corin: hủy khế ước để cô được đi, nhưng bỏ mặc trưởng lão đang chao đảo"| END_BITTERSWEET
    S05_COLLAPSE["S05_COLLAPSE · Trưởng lão đầu tiên gục"]
    S05_COLLAPSE --> C11{"LỰA CHỌN 11: Trưởng lão đầu tiên gục"}
    C11 -->|"11A · Giữ ống Vial Zero trong tay, tự pha thuốc giải"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Đặt ống Vial Zero vào tay Corin"| END_HANDOVER
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Từ đen sang vàng"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Từ đen sang vàng"}
    C12 -->|"12A · Rót thuốc giải cho sáu trưởng lão đang suy tủy, để hội đồng bỏ phiếu"| END_TRUE_SUPREME
    C12 -->|"12B · Giữ năm cốc còn lại cho tới khi Cassian thú nhận trước hội đồng (cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    END_RUNAWAY(["SPECIAL ENDING · Mang ống đi, bỏ lại phòng khám"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Sạch hồ sơ, mất phòng khám"])
    END_KARMA(["BAD ENDING (KARMA) · Nguồn máu vĩnh viễn"])
    END_REDEEM(["REDEMPTION ENDING · Mười một chiếc cốc trượt về phía hắn"])
    END_HANDOVER(["SPECIAL ENDING · Khế ước đổi chủ"])
    END_TRUE_SUPREME(["TRUE ENDING · Mười một chiếc cốc úp xuống"])
```

### Tuyến nhân vật
* **Elena:** Bác sĩ huyết học có nhóm máu hiếm / Nữ chính
* **Corin:** Chấp sự kiêm nhà hóa sinh của hội đồng, giữ bí mật thuốc giải
* **Cassian:** Chủ tịch hội đồng ép Elena ký khế ước hiến máu
* **Ysolde:** Đội trưởng an ninh canh cửa, âm thầm pha loãng liều máu để giữ mạng Elena

**Chủ đề:** Liều lượng quyết định độc hay thuốc: thứ kẻ săn mồi đòi hỏi để trường sinh lại là thứ hạ gục họ

---

### S01 · Ống máu mỗi đêm · 36s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Tại phòng xét nghiệm huyết học New Orleans, chủ tịch Cassian đóng nhẫn bạc lên nắp ống Vial Zero và ép bác sĩ Elena Marsh ký khế ước hiến một ống máu mỗi đêm: nửa đêm quỹ tín thác sẽ niêm phong phòng khám của cô. Chấp sự Corin đặt ống mẫu máu đầu tiên vào tay cô và bảo cô xét nghiệm trước khi ký.

**S01_A** (8s) — Cassian cúi qua bàn thép: bàn tay đeo găng và nhẫn bạc ấn sáp đỏ lên nắp ống Vial Zero sắc nét ở tiền cảnh; gương mặt hắn ở hậu cảnh, mắt hổ phách nhìn Elena ngoài khung, môi sắp mở lời. Cận nắp sáp đỏ vừa đóng dấu, ngón tay đeo găng nhấc nhẫn bạc khỏi mặt sáp; ở mép khung, một bàn tay nhợt nhạt cầm bút lơ lửng trên tờ giấy, chưa ký.

**CASSIAN:** "Ký đi, bác sĩ Marsh. Mười hai người chúng tôi sống nhờ máu cô."

**S01_B** (10s) — Cassian đẩy bản khế ước hiến máu qua mặt bàn thép bằng hai ngón tay đeo găng. Cận con dấu sáp đỏ trên trang đầu bản khế ước và ô chữ ký còn trống.

**CASSIAN:** "Nửa đêm quỹ tín thác niêm phong phòng khám của cô để trừ nợ. Ký đi, nếu không ba mươi bệnh nhân của cô mất điều trị."

**S01_C** (8s) — Elena khép môi, đầu ngón tay dừng trên mép bản khế ước hiến máu. Cận đầu bút lơ lửng trên ô chữ ký trống của bản khế ước, bàn tay run nhẹ.

**ELENA (VO):** "Rh-null. Chỉ có bốn mươi bảy người như tôi trong danh sách. Mười một trưởng lão và chủ tịch muốn từng giọt máu tôi."

**S01_D** (10s) — Corin rời giá máy ly tâm, nơi một ống đong cao đựng chất lỏng đen đục đứng phía sau anh, bước tới bàn thép mà không nhìn Cassian. Corin ấn ống Vial Zero vừa bị đóng nhẫn vào lòng bàn tay Elena và khép ngón tay cô lại; cô nhét nắm tay vào túi áo blouse.

**CORIN:** "Vial Zero là mẫu máu đầu tiên của cô. Mọi thứ họ uống đều từ nó mà ra. Hãy xét nghiệm trước khi ký."

**[LỰA CHỌN 1]**
* **1A (Chạy xét nghiệm phân giải trên ống Vial Zero)** → `S01_INSPECT` *(đặt cờ LYSIS_ASSAY_RUN)*
* **1B (Gạt khế ước khỏi bàn, từ chối thẳng)** → `S01_TAUNT`

### S01_INSPECT · Phản ứng phân giải tế bào · 31s

*Chạy xét nghiệm mẫu máu: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Cassian ép bàn tay xuống nắp máy phân tích nhưng Elena vẫn chạy phiếu xét nghiệm phân giải tế bào: ở liều gấp đôi, bốn mươi hai phần trăm tế bào bị phân giải: một liều là thuốc, liều gấp đôi là độc. Cô cất ống Vial Zero vào túi áo blouse. Corin nói anh có thể đảo ngược nó, nhưng chỉ khi có enzyme từ máu cô, và ai giữ thuốc giải sẽ làm chủ bàn hội đồng.

**S01_INSPECT_B** (9s) — Cassian ép lòng bàn tay đeo găng xuống nắp máy phân tích nơi Elena vừa đặt ống Vial Zero, giọng vẫn bình thản. Cận ngón tay đeo găng và chiếc nhẫn bạc gõ rỗng, đều như kim đồng hồ, lên nắp kim loại của máy phân tích.

**CASSIAN:** "Các trưởng lão không trả tiền để cô chẩn đoán họ, Elena. Bỏ mẫu lại và ký đi."

**S01_INSPECT_C** (10s) — Cận dòng kết quả phân giải tế bào trên phiếu xét nghiệm huyết học. Elena khép môi, ngước mắt khỏi tờ phiếu nhìn về phía Corin, tay kia lấy ống Vial Zero khỏi khay máy nhét vào túi áo blouse.

**ELENA (VO):** "Ở liều gấp đôi, tế bào bị phân giải bốn mươi hai phần trăm. Một liều là thuốc. Liều gấp đôi làm tan tủy họ."

**S01_INSPECT_D** (12s) — Corin tựa tay lên giá kim loại cạnh ống đong cao đựng chất lỏng đen đục, giọng trầm và tĩnh. Cận chất lỏng đen đục trong ống đong xoáy chậm, vạch chia độ phản chiếu ánh đèn xanh phòng lab.

**CORIN:** "Mỗi liều gấp đôi đều giết họ nhanh hơn. Tôi đảo ngược được, nhưng cần enzyme của cô. Ai giữ thuốc giải làm chủ bàn hội đồng."

**[LỰA CHỌN 2]**
* **2A (Truy cập trạm lưu trữ xem hồ sơ bệnh án hội đồng)** → `S01_CLUE_HUB` *(đặt cờ TOXICITY_LOGS_FOUND)*
* **2B (Mang phiếu phân giải xuống đại sảnh hội đồng)** → `S03`

### S01_TAUNT · Khế ước rơi xuống sàn · 37s

*Từ chối thẳng: Từ `S01`*

> Elena gạt phăng bản khế ước khỏi mép bàn thép. Cassian cúi nhặt nó lên khỏi sàn, nhắc rằng đúng nửa đêm quỹ tín thác sẽ thu hồi phòng khám và ba mươi bệnh nhân mất phác đồ.

**S01_TAUNT_A** (8s) — Elena hất mu bàn tay gạt bản khế ước khỏi mép bàn thép. Cận bản khế ước nằm úp trên sàn gạch trắng, cạnh mũi giày da đen bóng.

**S01_TAUNT_B** (10s) — Elena đứng thẳng, hai tay chống lên mép bàn thép. Cận hai bàn tay phụ nữ ép phẳng lên mặt bàn thép, đốt ngón tay trắng bệch dần.

**ELENA:** "Cứ lấy cửa, lấy máy ly tâm đi. Tôi là bác sĩ, Cassian, không phải vật nuôi lấy máu theo lịch mỗi đêm."

**S01_TAUNT_C** (11s) — Cassian hạ người xuống thật mượt, nhặt bản khế ước khỏi sàn bằng hai ngón tay đeo găng rồi đứng dậy, phủi sạch nó. Cassian gõ nhẫn bạc hai lần lên bản khế ước hiến máu.

**CASSIAN:** "Cứng cỏi đấy. Nửa đêm quỹ tín thác thu hồi phòng khám, ba mươi bệnh nhân mất phác đồ. Tự trọng của cô, cái giá của họ."

**S01_TAUNT_D** (8s) — Elena khép môi, kéo ống Vial Zero lên nửa chừng khỏi túi áo blouse và nhìn xuống nó. Cận ống Vial Zero nhô nửa khỏi túi áo blouse, máu đỏ sẫm bắt ánh đèn xanh.

**ELENA (VO):** "Còn một giờ là niêm phong. Phản kháng thật nhẹ lòng, nhưng chẳng mua thêm một phút nào."

**[LỰA CHỌN 3]**
* **3A (Đặt ống Vial Zero vào máy phân tích)** → `S01_INSPECT` *(đặt cờ LYSIS_ASSAY_RUN)*
* **3B (Nhìn ra cửa kính: ai đang bước tới?)** → `S01_PRESSURE`

### S01_CLUE_HUB · Nhật ký độc tính bị giấu · 32s

*Mở trạm lưu trữ y tế: Từ `S01_INSPECT`*

> Elena mở trạm lưu trữ y tế và thấy sáu trưởng lão đã suy tủy, mọi cảnh báo đều do Cassian tắt, và riêng tên hắn được ghi miễn liều. Hắn định đóng trạm. Corin khóa nhật ký vào xe đẩy y tế ở đại sảnh, chỉ dấu vân tay của Elena mới mở được.

**S01_CLUE_HUB_A** (11s) — Elena khép môi, ngón tay kéo bảng nhật ký độc tính trên trạm lưu trữ y tế. Cận sáu hàng cảnh báo đỏ sẫm trên màn hình, và ở tận đáy chỉ một hàng xanh lục lẻ loi.

**ELENA (VO):** "Sáu trưởng lão suy tủy. Sáu ghế trống sẽ về tay hắn. Mọi cảnh báo đều do Cassian tắt. Chỉ riêng tên hắn ghi: miễn liều."

**S01_CLUE_HUB_C** (10s) — Cassian bước tới định tắt màn hình trạm lưu trữ, ngón cái xoay chiếc nhẫn bạc khiến mặt nhẫn xê dịch, giọng đanh lại. Cận ngón tay đeo găng dừng cách phím Esc đúng một phân, bàn phím cơ ánh đèn xanh.

**CASSIAN:** "Đó là hồ sơ mật của hội đồng. Đóng trạm lại trước khi cô tự biến mình thành người có thể bỏ đi."

**S01_CLUE_HUB_D** (11s) — Qua vai Corin, anh nâng ngón tay cái của Elena lên máy đọc sinh trắc cạnh trạm lưu trữ để khóa nhật ký theo vân tay cô. Cận ngón tay cái của Elena ép lên máy đọc sinh trắc, vòng sáng khép quanh vân tay.

**CORIN:** "Tôi đã khóa nhật ký vào xe đẩy y tế ở đại sảnh. Chỉ dấu vân tay của cô mới mở được. Tối nay hội đồng họp."

**[LỰA CHỌN 4]**
* **4A (Tới đại sảnh, vạch mặt Cassian bằng phiếu xét nghiệm)** → `S02_BRINK` *(cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước
* **4B (Giữ kín nhật ký, vào đại sảnh nghe điều kiện của họ trước)** → `S03`

### S03 · Mười hai chiếc cốc · 33s

*Bước vào đại sảnh hội đồng: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Elena bước vào đại sảnh dinh thự Khu Phố Pháp trước khi đặt bút ký. Dọc bàn gỗ gụ dài, mười một chiếc cốc bạc ám cặn máu khô; ở ghế chủ tịch, chiếc cốc thứ mười hai sáng bóng và trống rỗng. Cassian nâng chính chiếc cốc khô ấy chúc mừng bác sĩ Marsh.

**S03_A** (6s) — Toàn cảnh đại sảnh dưới đèn chùm sắt rèn: Elena bước dọc bàn gỗ gụ qua hàng trưởng lão, mỗi người một chiếc cốc bạc đầy máu; ở ghế đầu bàn, một chiếc cốc sáng bóng trống rỗng.

**S03_B** (11s) — Cận chiếc cốc bạc sáng bóng, khô ráo ở ghế đầu bàn, ánh nến phản trên vành cốc. Elena khép môi, kéo ghế nhung đỏ ngồi xuống, lưng giữ thẳng.

**ELENA (VO):** "Mười một chiếc cốc đựng máu tôi, viền cốc đóng cặn đỏ khô. Chiếc thứ mười hai, sạch bong."

**S03_C** (10s) — Cassian đứng đầu bàn gỗ gụ, giơ chiếc cốc bạc khô ráo của mình lên chúc rượu; các trưởng lão nâng cốc đầy máu đáp lại. Cận chiếc cốc sáng bóng khô ráo chạm vành cốc đầy máu trong cú chúc rượu.

**CASSIAN:** "Thưa các trưởng lão, tối nay bác sĩ Marsh gia nhập bàn hội đồng. Mười hai người chúng ta sống nhờ máu cô ấy."

**S03_D** (6s) — Dưới gầm bàn, bàn tay Elena siết chặt ống Vial Zero qua lớp túi áo blouse, tay kia bám vào gờ gỗ gụ chạm khắc.

**[LỰA CHỌN 5]**
* **5A (Ngồi im, nghe Cassian đưa ra điều kiện)** → `S03_TERMS`
* **5B (Đặt phiếu xét nghiệm phân giải lên bàn ngay)** → `S02_BRINK` *(cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước
* **5C (Đứng dậy giữa chừng, cầm Vial Zero bước ra cửa)** → `END_RUNAWAY`

### S01_PRESSURE · Niêm phong lúc nửa đêm · 36s

*Sức ép từ đội trưởng an ninh: Từ `S01_TAUNT`*

> Đội trưởng an ninh Ysolde Duquesne bước vào, báo đội niêm phong đang đứng dưới sảnh: nửa đêm họ khóa tầng này, rạng sáng bằng hành nghề của Elena bị đình chỉ. Bà gõ hai lần lên khung cửa kính, như một lời nhắn lặng lẽ.

**S01_PRESSURE_A** (6s) — Ysolde đẩy cửa kính bước vào phòng xét nghiệm, bước chân dứt khoát.

**S01_PRESSURE_B** (10s) — Ysolde chỉnh lại khuy đồng nơi cổ tay áo khoác, giọng phẳng lặng. Cận bàn tay phụ nữ, cổ tay áo khuy đồng, ngón cái gạt nút bộ đàm đen bên hông.

**YSOLDE:** "Đội niêm phong đang ở dưới sảnh, bác sĩ Marsh. Nửa đêm họ khóa tầng này. Rạng sáng, đến lượt bằng hành nghề của cô."

**S01_PRESSURE_C** (9s) — Elena khép môi, nhìn chốt khóa đồng tự xoay sau lớp kính cửa hành lang. Cận chiếc đồng hồ đồng treo tường phòng xét nghiệm: kim chỉ mười một giờ năm phút.

**ELENA (VO):** "Bà ta canh cửa cho họ. Ngay cả ổ khóa trong tòa nhà của tôi cũng nghe lệnh họ."

**S01_PRESSURE_D** (11s) — Ysolde đi ngang cửa kính, nói thấp, cổ tay áo khuy đồng lướt qua tiền cảnh. Cận đốt ngón tay gõ hai lần lên khung cửa kính, khuy đồng cổ tay áo ở tiền cảnh.

**YSOLDE:** "Đừng phí giờ cuối đứng yên. Có người ở bàn hội đồng đã biết trong ống đó có gì."

**[LỰA CHỌN 6]**
* **6A (Xuống đại sảnh nghe điều kiện của hội đồng)** → `S03`
* **6B (Dùng giờ cuối chạy máy xét nghiệm máu)** → `S01_INSPECT` *(đặt cờ LYSIS_ASSAY_RUN)*

### S02_BRINK · Bốn mươi hai phần trăm phân giải · 38s

*Công bố kết quả phân giải tế bào: Từ `S01_CLUE_HUB`, `S03`, `S03_TERMS`*

> Elena sải bước dọc bàn gỗ gụ, trải phiếu xét nghiệm phân giải tế bào trước các trưởng lão; vị trưởng lão già nhất run tay quanh chiếc cốc đầy. Cassian cười nhạt, gọi phiếu là bịa đặt và ra lệnh đội an ninh áp giải cô xuống hầm. Ysolde rời cánh cửa đôi, bước thẳng tới bàn. Corin đặt khế ước và con dấu đồng trước mặt Elena: chỉ cần cô gật đầu, anh hủy.

**S02_BRINK_A** (6s) — Máy theo Elena bước dọc bàn gỗ gụ, tay cầm phiếu xét nghiệm, qua hàng cốc bạc đầy máu và chiếc cốc khô sáng ở ghế chủ tịch; vị trưởng lão tóc bạc già nhất run bần bật; xa xa, Ysolde đứng ở cánh cửa đôi, bộ đàm đen kề miệng.

**ELENA (VO):** "Mười một cốc đựng máu tôi. Cốc của hắn, sạch bong."

**S02_BRINK_B** (11s) — Elena đặt mạnh phiếu xét nghiệm huyết học xuống giữa bàn hội đồng, giọng rõ từng chữ. Cận đầu ngón tay Elena dừng dưới dòng 42% CELL LYSIS đóng dấu đỏ trên phiếu xét nghiệm.

**ELENA:** "Ở liều gấp đôi, tế bào bị phân giải bốn mươi hai phần trăm. Khi ấy máu Rh-null của tôi không nuôi các vị mà làm tan tủy."

**S02_BRINK_C** (9s) — Cassian phất tay ra hiệu về phía cánh cửa đôi, vẻ mặt lạnh băng trước các trưởng lão. Cận bàn tay Ysolde hạ bộ đàm đen khỏi miệng, khuy đồng cổ tay áo bắt sáng.

**CASSIAN:** "Biểu đồ giả. Đội trưởng Duquesne, trưởng an ninh của tôi, đưa bác sĩ Marsh xuống buồng giam."

**S02_BRINK_D** (7s) — Ysolde rời cánh cửa đôi, đi thẳng tới bàn hội đồng thay vì bắt Elena. Cận chiếc đồng hồ đồng trên tường đại sảnh: kim chỉ mười một giờ năm mươi hai phút.

**S02_BRINK_E** (5s) — Corin đặt bản khế ước cùng con dấu đồng nặng lên mặt bàn trước Elena, mắt nhìn thẳng cô.

**CORIN:** "Chỉ cần cô gật đầu, tôi hủy khế ước ngay."

**[LỰA CHỌN 7]**
* **7A (Xem Ysolde đặt thứ gì lên bàn hội đồng)** → `S02` *(cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước
* **7B (Mở khóa nhật ký độc tính bằng vân tay trên xe đẩy y tế)** → `S04_BROADCAST` *(cần cờ TOXICITY_LOGS_FOUND: đi 2A)* · khi bị khóa: Cần mở nhật ký độc tính của hội đồng trước
* **7C (Để Corin đóng dấu hủy khế ước, rời đại sảnh)** → `END_BITTERSWEET`

### S03_TERMS · Giọt sáp trên ô chữ ký · 36s

*Sau nghi thức ra mắt: Từ `S03`*

> Ở hành lang vòm cạnh đại sảnh, Cassian chặn lối, nghiêng que sáp đỏ cho một giọt rơi xuống ô chữ ký của khế ước và chỉ điều khoản cuối: toàn bộ quyền giám sát phòng lab chuyển cho hắn. Ysolde đi ngang, dừng nửa nhịp và nhắc Elena hãy hỏi ai quyết định liều rót vào mỗi cốc.

**S03_TERMS_A** (11s) — Cassian giữ que sáp đỏ trên ô chữ ký của bản khế ước, nhẫn bạc sẵn trên tay kia, vai chắn ngang lối về đại sảnh. Cận giọt sáp đỏ rơi xuống ô chữ ký trống của bản khế ước.

**CASSIAN:** "Còn một điều khoản cuối, Elena. Toàn bộ quyền giám sát phòng lab chuyển sang tôi. Đóng dấu sáp lên nó ngay đêm nay."

**S03_TERMS_B** (9s) — Elena nhìn thẳng vào mắt Cassian ở khoảng cách rất gần, nói thấp và đều. Cận bàn tay đeo găng và nhẫn bạc siết mép bản khế ước.

**ELENA:** "Anh không chỉ muốn máu tôi, Cassian. Anh muốn tôi mù tịt trước mọi chuyện về sau."

**S03_TERMS_C** (10s) — Ysolde bước chậm qua vòm cửa đá, dừng nửa nhịp mà không ngoảnh lại. Cận cổ tay áo khuy đồng của Ysolde lướt qua chiếc cốc đầy máu trên mặt bàn gỗ gụ.

**YSOLDE:** "Trước khi giao nốt bàn xét nghiệm, bác sĩ Marsh, hãy hỏi ai quyết định mỗi cốc rót bao nhiêu."

**S03_TERMS_D** (6s) — Giọt sáp đỏ nguội dần thành một mảng sẫm trên ô chữ ký, giữa Elena bên trái và bàn tay đeo nhẫn của Cassian bên phải; cả hai gương mặt đều trong khung. Cận chiếc đồng hồ đồng treo trên tường vòm: kim chỉ mười một giờ bốn mươi.

**[LỰA CHỌN 8]**
* **8A (Ký điều khoản cuối, giao hết quyền giám sát)** → `END_KARMA` *(khi CHƯA có cờ LYSIS_ASSAY_RUN (1A / 3A / 6B))*
* **8B (Đặt phiếu phân giải tế bào lên bàn hội đồng)** → `S02_BRINK` *(cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước
* **8C (Gạt khế ước, cầm Vial Zero bước thẳng ra cửa)** → `END_RUNAWAY`

### S02 · Những chiếc cốc bị pha loãng · 39s

*Đội trưởng Ysolde lên tiếng: Từ `S02_BRINK`*

> Ysolde nghiêng bình nước muối vào một chiếc cốc: Cassian ra lệnh rót mọi cốc gấp đôi liều từ mẫu đầu tiên của Elena, còn bà lặng lẽ pha loãng từng cốc để các trưởng lão không gục ngay và hội đồng không đem chôn Elena. Corin giữ tay trên con dấu đồng bên bản khế ước: bắt Cassian trả lời, hoặc anh hủy khế ước.

**S02_A** (12s) — Ysolde đứng cạnh hàng cốc bạc, nghiêng bình thủy tinh cổ bạc đựng nước muối trong suốt để một dòng nước chảy vào chiếc cốc đầy máu, các trưởng lão nhìn chằm chằm. Cận dòng nước muối trong suốt chảy vào cốc bạc, màu máu loãng dần từ đỏ sẫm sang hồng nhạt.

**YSOLDE:** "Cassian ra lệnh rót mọi cốc gấp đôi liều. Tôi pha nước muối vào từng cốc, nhưng chỉ làm chậm thôi. Họ mà gục, hội đồng sẽ đem chôn cô."

**S02_B** (6s) — Cassian khựng người, hàm khóa chặt, mắt hổ phách trượt khỏi Ysolde. Cận bàn tay đeo găng siết thành ghế chạm khắc, các đốt ngón trắng bệch dưới lớp da găng, chiếc nhẫn bạc ép vào gỗ.

**S02_C** (10s) — Elena khép môi, nhìn sang Ysolde đứng bên phải khung. Ysolde gật đầu một nhịp, mắt xanh thép bình thản.

**ELENA (VO):** "Tôi cứ ngỡ bà ấy là chó giữ cửa của hắn. Hóa ra bà ấy lặng lẽ pha loãng từng cốc cho tôi."

**S02_D** (11s) — Corin đặt hai ngón tay lên con dấu đồng nằm cạnh bản khế ước trên mặt bàn gỗ gụ, nhìn Elena, giọng thấp. Cận hai ngón tay đặt trên con dấu đồng nặng nằm cạnh bản khế ước, nhịp gõ chậm.

**CORIN:** "Họ đang nghe rồi, Elena. Bắt hắn trả lời. Con dấu vẫn ở đây nếu cô muốn thoát."

**[LỰA CHỌN 9]**
* **9A (Mở khóa nhật ký độc tính bằng vân tay trên xe đẩy y tế)** → `S04_BROADCAST` *(cần cờ TOXICITY_LOGS_FOUND: đi 2A)* · khi bị khóa: Cần mở nhật ký độc tính của hội đồng trước
* **9B (Ép Cassian tự thú nhận trước hội đồng)** → `END_REDEEM` *(cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước
* **9C (Để Corin hủy khế ước, rời đại sảnh)** → `END_BITTERSWEET`

### S04_BROADCAST · Cạn cốc đi, Chủ tịch · 39s

*Mở nhật ký độc tính trước hội đồng: Từ `S02_BRINK`, `S02`*

> Elena áp ngón tay lên máy đọc sinh trắc ở xe đẩy y tế: sáu hàng cảnh báo đỏ kèm cột DOSE x2.0 và một hàng xanh duy nhất, EXEMPT, miễn liều của Cassian. Cô bưng cốc đầy máu của một trưởng lão trượt dọc bàn tới tay hắn: mọi cốc đều gấp đôi liều, hãy uống cốc anh đã rót. Cassian hất cốc đi, vu cho Corin lén điều chế thuốc giải. Corin đặt ống đong chất lỏng đen lên xe đẩy y tế, không chối; vị trưởng lão già nhất chao đảo.

**S04_BROADCAST_A** (8s) — Elena ấn ngón tay cái lên máy đọc sinh trắc của trạm lưu trữ y tế trên xe đẩy. Màn hình trạm lưu trữ bừng sáng: sáu hàng cảnh báo đỏ, cột DOSE x2.0 cạnh từng hàng và, tận đáy, hàng xanh lục lẻ loi của Cassian ghi EXEMPT. Elena nhấc chiếc cốc bạc đầy máu từ trước mặt một trưởng lão đang run, bưng dọc bàn tới ghế đầu bàn nơi chiếc cốc sạch khô đứng.

**S04_BROADCAST_B** (12s) — Elena bên trái trượt chiếc cốc bạc đầy máu dọc mặt bàn gỗ bóng, cho tới khi nó dừng sát bàn tay đeo găng của Cassian bên phải. Cận bàn tay đeo găng và nhẫn bạc áp phẳng trên mặt gỗ, cách chiếc cốc đầy một gang tay, không chạm.

**ELENA:** "Mọi cốc đều rót liều gấp đôi. Sáu trưởng lão đang gục, sáu ghế trống cho anh lấp, thưa Chủ tịch. Uống chính cốc anh đã rót đi."

**S04_BROADCAST_C** (11s) — Bàn tay đeo găng của Cassian khựng lại, không dám chạm vào chiếc cốc, rồi hất văng nó sang bên; hàm cứng lại, mắt hổ phách rực lên. Cận chiếc cốc bạc xoay tròn trên mặt gỗ bóng, một vệt máu đỏ sẫm bắn tung tóe lên mặt bàn gỗ gụ.

**CASSIAN:** "Tôi không uống máu của một con nợ! Hỏi Corin xem ai đang lén điều chế thuốc giải sau lưng các vị!"

**S04_BROADCAST_D** (8s) — Corin từ cuối đại sảnh bước ra, đặt ống đong cao đựng chất lỏng đen đục lên xe đẩy y tế cạnh trạm lưu trữ, nhìn thẳng Elena mà không biện hộ. Cận chiếc đồng hồ đồng trên tường đại sảnh: kim chỉ mười một giờ năm mươi tám phút. Vị trưởng lão tóc bạc già nhất chao đảo trên ghế, bàn tay trượt khỏi mép bàn khi những người quanh ông nghiêng người lùi lại.

**[LỰA CHỌN 10]**
* **10A (Chạy tới đỡ trưởng lão đang chao đảo)** → `S05_COLLAPSE`
* **10B (Nhận lời Corin: hủy khế ước để cô được đi, nhưng bỏ mặc trưởng lão đang chao đảo)** → `END_BITTERSWEET`

### S05_COLLAPSE · Trưởng lão đầu tiên gục · 34s

*Chạy tới đỡ trưởng lão: Từ `S04_BROADCAST`*

> Vị trưởng lão già nhất ngã khỏi ghế, mạch đen bò dần lên cổ tay ông. Cassian lật ngược sự thật: máu của Elena đang giết ông ấy, bắt cô lại. Elena quỳ cạnh ông: không phải máu tôi, mà là liều gấp đôi của hắn. Corin chìa tay: cần từng giọt Vial Zero; cô tự pha, hoặc đưa nó cho anh.

**S05_COLLAPSE_A** (8s) — Vị trưởng lão tóc bạc già nhất đổ khỏi ghế xuống sàn, chiếc cốc bạc của ông văng lăn đi; các trưởng lão bật lùi khỏi bàn. Cận cổ tay già nua dưới cổ tay áo sơ mi trắng, những mạch đen bò dần lên da về phía khuỷu tay.

**S05_COLLAPSE_B** (7s) — Cassian vung cánh tay chỉ thẳng về phía Elena ngoài khung, vài trưởng lão cạnh hắn đã đứng dậy.

**CASSIAN:** "Nhìn đi! Máu của cô ta đang giết ông ấy! Bắt người hiến máu lại!"

**S05_COLLAPSE_C** (9s) — Elena quỳ xuống cạnh trưởng lão đang nằm, hai ngón tay đặt lên mạch cổ ông, vòng trưởng lão lùi ra xung quanh. Elena ngẩng mặt, cằm nâng lên, mắt cứng lại.

**ELENA:** "Không phải máu tôi. Là liều gấp đôi của hắn. Corin, thuốc giải. Ngay!"

**S05_COLLAPSE_D** (10s) — Corin bên trái giữ vững ống đong chất lỏng đen đục, tay kia chìa lòng bàn tay về phía ống Vial Zero trong tay Elena bên phải. Cận chiếc đồng hồ đồng: kim chỉ mười một giờ năm mươi chín phút, kim giây run từng nhịp.

**CORIN:** "Cần từng giọt Vial Zero. Cô tự pha, hoặc đưa nó cho tôi. Quyết đi."

**[LỰA CHỌN 11]**
* **11A (Giữ ống Vial Zero trong tay, tự pha thuốc giải)** → `S06_BOSS_SHOWDOWN`
* **11B (Đặt ống Vial Zero vào tay Corin)** → `END_HANDOVER`

### S06_BOSS_SHOWDOWN · Từ đen sang vàng · 40s

*Tự tay pha thuốc giải: Từ `S05_COLLAPSE`*

> Elena bóc niêm sáp, rót Vial Zero vào ống đong: chất lỏng đen trong dần thành màu hổ phách và trưởng lão uống cốc thuốc giải đầu tiên. Corin báo chỉ đủ một mẻ, sáu cốc, mai họ lại cần máu cô. Cassian dọa không ai trong nhà này để cô bước ra; Ysolde chắn giữa hắn và Elena. Mạch đen rút dần khỏi cổ tay ông cụ.

**S06_BOSS_SHOWDOWN_A** (8s) — Elena bóc niêm sáp đỏ khỏi nắp ống Vial Zero ngay trên miệng ống đong chất lỏng đen đục, hai bàn tay vững. Cận máu đỏ sẫm chảy dọc thành ống đong, chất lỏng đen đục sáng dần thành màu hổ phách từ đáy lên. Elena rót chất lỏng vàng hổ phách từ ống đong vào chiếc cốc đầu tiên trong hàng sáu cốc bạc nhỏ xếp trên xe đẩy y tế, tay áo vững, không dính giọt máu nào.

**S06_BOSS_SHOWDOWN_B** (12s) — Corin chống hai bàn tay phẳng lên xe đẩy y tế, nhìn thứ chất lỏng vàng, giọng trầm. Cận sáu chiếc cốc bạc nhỏ đựng thuốc giải vàng hổ phách xếp thành hàng trên xe đẩy y tế.

**CORIN:** "Hết sạch rồi. Một mẻ, sáu cốc. Ở đại sảnh này, úp cốc là bỏ phiếu. Ngày mai họ lại cần máu cô."

**S06_BOSS_SHOWDOWN_C** (12s) — Cassian giơ tay đeo nhẫn bạc về phía cánh cửa đôi ra lệnh, hàm cứng lại. Ysolde bên trái bước chắn giữa Cassian bên phải và xe đẩy y tế, chân đứng vững, lòng bàn tay đưa phẳng ra trước ngực hắn mà không chạm.

**CASSIAN:** "Cho ông ta một giọt thôi, bác sĩ, và không ai trong nhà này sẽ để cô bước ra khỏi cửa đâu."

**S06_BOSS_SHOWDOWN_D** (8s) — Elena kề chiếc cốc bạc đầy chất lỏng vàng hổ phách vào môi ông cụ đang run, các trưởng lão chồm tới nhìn. Cận cổ tay xanh xao của ông cụ: những mạch đen rút dần xuống da rồi nhạt hẳn.

**[LỰA CHỌN 12]**
* **12A (Rót thuốc giải cho sáu trưởng lão đang suy tủy, để hội đồng bỏ phiếu)** → `END_TRUE_SUPREME`
* **12B (Giữ năm cốc còn lại cho tới khi Cassian thú nhận trước hội đồng)** → `END_REDEEM` *(cần cờ LYSIS_ASSAY_RUN: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần chạy xét nghiệm phân giải tế bào trên ống Vial Zero trước

---

### HỆ THỐNG KẾT CỤC

#### END_RUNAWAY · SPECIAL ENDING – Mang ống đi, bỏ lại phòng khám *(Kết phụ)*

Elena gạt khế ước, cầm Vial Zero bước thẳng qua đại sảnh. Ysolde kéo cửa cho cô đi và nói bà cản được người bám theo, không cản được niêm phong. Nửa đêm đội niêm phong dán băng lên cửa phòng khám; phòng khám tắt đèn trong khi cô đứng ngoài mưa, chiếc ống vẫn trong tay.

**END_RUNAWAY_A** (9s) — Elena bước thẳng dọc đại sảnh về phía cánh cửa đôi, tay ép chặt túi áo blouse; các trưởng lão ngồi im, Cassian ở đầu bàn từ từ đứng dậy. Ysolde kéo một cánh cửa đôi nặng mở ra rồi bước sang bên, ánh sáng mưa tràn qua gương mặt bà.

**END_RUNAWAY_B** (10s) — Ysolde đứng nơi cửa mở, nói nhanh và thấp. Cận bàn tay Ysolde, cổ tay áo khuy đồng, giữ tay nắm sắt nặng của cánh cửa, ánh mưa phản trên sắt.

**YSOLDE:** "Đi đi. Cửa này tôi canh. Tôi không cản được lệnh niêm phong, nhưng cản được người bám theo."

**END_RUNAWAY_C** (12s) — Elena đứng ở cửa phòng xét nghiệm kính khi đồng hồ đồng trên cửa điểm nửa đêm; ba nhân viên niêm phong áo đen cuốn băng đỏ ngang cánh cửa và khóa lại; cô ép tay lên túi áo. Elena khép môi đứng ngoài mưa trước lớp kính tối của phòng xét nghiệm, ép ống Vial Zero vào ngực.

**ELENA (VO):** "Tôi mang theo ống máu duy nhất quan trọng. Nửa đêm phòng khám tắt đèn sau lưng tôi. Tôi thề sẽ quay lại."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Sạch hồ sơ, mất phòng khám *(Bittersweet)*

Corin đóng dấu hủy lên khế ước và xóa hồ sơ nhóm máu của Elena khỏi mọi máy chủ. Cô giữ được mạng, nhưng nửa đêm quỹ tín thác niêm phong phòng khám của cô, ba mươi bệnh nhân mất phác đồ, còn Cassian vẫn ngồi ghế chủ tịch.

**END_BITTERSWEET_A** (7s) — Corin đóng dấu hủy đỏ sẫm lên bản khế ước hiến máu.

**END_BITTERSWEET_B** (10s) — Corin trao lại bản khế ước đã hủy cho Elena đang khoác túi hồ sơ. Cận bản khế ước đã hủy với chữ VOID đỏ chéo trang, nằm trong bàn tay Elena.

**CORIN:** "Hồ sơ của cô đã bị xóa khỏi mọi máy chủ. Mang nghiên cứu của cô đi trước khi họ phong tỏa thành phố."

**END_BITTERSWEET_C** (11s) — Elena khép môi bước ra cửa lớn, phía xa Cassian vẫn đứng cười nói cùng các trưởng lão. Cận bàn tay già nua run rẩy trên mép bàn gỗ gụ cạnh chiếc cốc bạc, cổ tay áo sơ mi trắng sạch.

**ELENA (VO):** "Tôi giữ được mạng. Bàn tay ông cụ già nhất vẫn còn run khi tôi bước ra. Cassian vẫn ngồi nguyên ghế chủ tịch."

**END_BITTERSWEET_D** (12s) — Cận chiếc đồng hồ đồng: hai kim chập thẳng đứng ở mười hai giờ đúng. Elena đứng bên kia con đường ướt mưa nhìn phòng xét nghiệm kính của mình tắt từng dãy đèn xanh sau dải băng niêm phong đỏ.

**ELENA (VO):** "Nửa đêm điểm. Quỹ tín thác niêm phong phòng khám của tôi. Ba mươi bệnh nhân mất phác đồ điều trị."

*Sau kết cục: Quay lại: về phòng lab, chạy lại xét nghiệm Vial Zero rồi chọn hướng khác → `S01_INSPECT` · [⏪ Tìm lại bằng chứng còn thiếu] Về trạm lưu trữ nhật ký độc tính → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Nguồn máu vĩnh viễn *(Karma)*

Elena đặt bút ký bản khế ước hiến máu mà chưa từng chạy máy phân tích. Cassian khóa phòng máy phân tích của cô, và cô trở thành nguồn cung cấp máu vĩnh viễn, ống Vial Zero vẫn nằm chưa mở trong tay cô.

**END_KARMA_A** (5s) — Cận chữ ký thật của Elena trên ô cuối bản khế ước hiến máu, cạnh một mảng sáp đỏ.

**END_KARMA_B** (10s) — Cassian nói, bản khế ước đã ký trong tay đeo găng, mắt hổ phách lạnh lùng. Cận bàn tay đeo găng gấp bản khế ước đã ký, chữ ký mực đen còn thấy, nhét vào áo trong.

**CASSIAN:** "Nguồn cung trọn đời, đã ký, có người làm chứng. Đội trưởng, khóa phòng máy của cô ta. Người hiến máu không cần máy."

**END_KARMA_C** (12s) — Elena khép môi, ngồi một mình ở bàn gỗ gụ dài giữa những chiếc ghế trống, nhìn chằm chằm ống Vial Zero chưa từng được xét nghiệm trong lòng bàn tay. Ysolde xoay chiếc chìa đồng trong cửa phòng máy phân tích của phòng khám; các màn hình xanh bên trong tắt dần.

**ELENA (VO):** "Tôi đã ký mà chưa xét nghiệm một giọt nào. Vial Zero vẫn chưa mở trong tay tôi. Ngày mai nó là ống đầu trong mười nghìn ống."

*Sau kết cục: Quay lại: giật lại ống Vial Zero, chạy xét nghiệm trước khi ký → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Mười một chiếc cốc trượt về phía hắn *(Redemption)*

Elena bắt Cassian nói trước hội đồng. Các trưởng lão lặng lẽ trượt từng chiếc cốc của mình về phía hắn; hắn tự tay đóng dấu hủy lên khế ước của chính mình, thừa nhận đã tăng liều gấp đôi, biết rõ hậu quả, và từ nhiệm. Ysolde kéo ghế đầu bàn mời bác sĩ Marsh ngồi vào vị trí giám sát độc lập; đồng hồ đã qua nửa đêm và cửa phòng khám không có băng niêm phong. Một lời thú nhận không chữa được ai: việc cứu chữa mới chỉ bắt đầu.

**END_REDEEM_A** (5s) — Elena úp lòng bàn tay lên miệng chiếc cốc bạc trước mặt, mắt nhìn thẳng về phía Cassian ngoài khung, giọng thấp và đều.

**ELENA:** "Nói trước hội đồng đi. Từng lời một."

**END_REDEEM_B** (10s) — Cassian cúi đầu bên bàn dài, tay đeo găng run run ấn con dấu đồng hủy lên chính bản khế ước của mình; chiếc nhẫn bạc nằm cạnh đó. Dọc bàn gỗ gụ, các trưởng lão lần lượt trượt chiếc cốc bạc đầy máu của mình ra xa, cho tới khi tất cả dồn lại trước mặt Cassian.

**CASSIAN:** "Tôi đã tăng mọi liều lên gấp đôi và biết rõ nó sẽ làm gì. Tôi từ nhiệm ghế chủ tịch."

**END_REDEEM_C** (9s) — Ysolde đích thân kéo chiếc ghế chủ tịch ở đầu bàn gỗ gụ cho Elena. Cận chiếc đồng hồ đồng trên tường đại sảnh: kim vừa qua mười hai giờ; ngoài cửa không có băng niêm phong nào.

**YSOLDE:** "Đội an ninh giờ nghe lệnh cô, bác sĩ Marsh. Các trưởng lão đã lên tiếng. Mời cô ngồi vào ghế đầu bàn."

**END_REDEEM_D** (11s) — Elena khép môi, ngồi xuống ghế đầu bàn, phía sau cô các trưởng lão xám tái bám lấy mép bàn. Cận chất lỏng vàng hổ phách rót từ ống đong cao vào chiếc cốc bạc nhỏ.

**ELENA (VO):** "Thú nhận không cứu được ai. Tôi và Corin pha thuốc giải ngay khi hắn dứt lời. Phòng khám vẫn mở. Việc thật mới bắt đầu."

*Sau kết cục: Quay lại: về bàn hội đồng, quyết định lại cách mở màn → `S03` · Chơi lại từ đầu → `S01`*

#### END_HANDOVER · SPECIAL ENDING – Khế ước đổi chủ *(Kết phụ)*

Elena đặt Vial Zero vào tay Corin. Anh pha thuốc giải, cứu vị trưởng lão và giữ trọn lời hứa, rồi ngồi vào ghế đầu bàn: ai giữ thuốc giải sẽ làm chủ bàn hội đồng. Anh trượt một bản khế ước nhẹ tay hơn cho Elena, mỗi tháng một ống. Khế ước chỉ đổi chủ, cô vẫn là ống máu.

**END_HANDOVER_A** (9s) — Corin bên trái nhận ống Vial Zero từ bàn tay mở của Elena bên phải, bóc niêm sáp đỏ ngay trên miệng ống đong chất lỏng đen đục. Corin quỳ cạnh vị trưởng lão tóc bạc đang nằm trên sàn, kề chiếc cốc bạc đầy chất lỏng vàng hổ phách vào môi ông; các trưởng lão im lặng nhìn.

**END_HANDOVER_B** (10s) — Corin bên trái ngồi trên ghế đầu bàn, trượt bản khế ước hiến máu qua mặt gỗ tới Elena bên phải; ô chữ ký vẫn để trống. Cận bản khế ước trượt tới đầu ngón tay Elena, ô chữ ký vẫn trống cạnh một cây bút mở nắp.

**CORIN:** "Ai giữ thuốc giải làm chủ bàn hội đồng, Elena. Phòng khám của cô vẫn mở. Mỗi tháng một ống."

**END_HANDOVER_C** (11s) — Elena khép môi, nhìn xuống bản khế ước trước mặt, cây bút trong tay vẫn chưa hạ xuống. Cận chiếc cốc bạc lật nghiêng dưới chân ghế đầu bàn, một vệt máu đỏ sẫm trên sàn.

**ELENA (VO):** "Anh ấy cứu họ, ngồi vào ghế của Cassian, giữ đúng lời. Khế ước chỉ đổi chủ. Tôi vẫn là cái ống máu."

*Sau kết cục: Quay lại: về bàn hội đồng với phiếu phân giải, và lúc trưởng lão gục thì giữ chặt ống Vial Zero → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Mười một chiếc cốc úp xuống *(True)*

Elena rót thuốc giải cho sáu trưởng lão đang suy tủy; sắc máu trở lại mặt họ. Rồi từng trưởng lão úp chiếc cốc máu của mình xuống mặt gỗ: ghế chủ tịch bị bỏ trống. Cassian tháo nhẫn bạc thả vào chiếc cốc khô của mình; mặt nhẫn bật mở, lộ khoang rỗng chứa máu đen khô và chữ khắc RH-NULL. Elena tuyên bố không còn khế ước, không còn lấy máu mỗi đêm. Đồng hồ qua nửa đêm; Ysolde báo đội niêm phong của quỹ tín thác đã rút, phòng khám của Elena vẫn mở, cửa kính không một dải băng. Cassian rời đi tay không; chiếc nhẫn rỗng để lại một câu hỏi: máu trong đó không nằm trong danh sách bốn mươi bảy người mang Rh-null: của ai?

**END_TRUE_SUPREME_A** (8s) — Sáu trưởng lão dọc bàn gỗ gụ lần lượt hạ chiếc cốc bạc nhỏ đựng thuốc giải vàng hổ phách khỏi môi, sắc máu trở lại mặt họ; Ysolde đứng ở tiền cảnh cạnh cánh cửa đôi. Nhìn dọc cả bàn gỗ gụ: mười một chiếc cốc bạc đựng máu lần lượt bị úp ngược, máu đỏ sẫm loang về phía ghế đầu bàn bỏ trống; đếm được đủ mười một chiếc trên một hàng.

**END_TRUE_SUPREME_B** (9s) — Ysolde đứng nơi cánh cửa đôi, nhìn dọc đại sảnh về phía ghế đầu bàn, giọng bình thản. Cận bàn tay đeo găng đen thả chiếc nhẫn bạc vào chiếc cốc khô sạch ở ghế đầu bàn; mặt nhẫn bật mở, lộ khoang rỗng có vệt máu đen khô và chữ khắc RH-NULL.

**YSOLDE:** "Cốc nào cũng đã úp xuống, Cassian. Hội đồng đã bỏ phiếu. Ghế chủ tịch giờ bỏ trống."

**END_TRUE_SUPREME_C** (11s) — Elena bên trái đứng đối diện dãy trưởng lão, Corin sát vai cô bên phải; cô đặt ống Vial Zero rỗng xuống khay bạc và nói với cả hội đồng. Cận chiếc đồng hồ đồng trên tường đại sảnh: kim vừa qua mười hai giờ, ngoài cửa không có ai tới dán niêm phong.

**ELENA:** "Không khế ước. Không lấy máu mỗi đêm. Hội đồng đưa hồ sơ bệnh án trước, tôi mới hiến máu."

**END_TRUE_SUPREME_D** (9s) — Ysolde hạ bộ đàm khỏi môi, nhìn thẳng về phía Elena ngoài khung, giọng nhẹ đi lần đầu. Cửa kính phòng xét nghiệm của Elena trong ánh bình minh xám: đèn xanh vẫn sáng, không có dải băng niêm phong nào trên kính, con phố ướt vắng người.

**YSOLDE:** "Đội niêm phong của quỹ tín thác đã rút lúc nửa đêm. Phòng khám của cô vẫn mở, bác sĩ Marsh."

**END_TRUE_SUPREME_E** (8s) — Corin nghiêng đầu chờ đợi, Elena khẽ mỉm cười khi ánh bình minh đầu tiên chiếu qua khung cửa cao.

**CORIN:** "Phòng xét nghiệm là của cô, Elena. Luật mới cũng vậy. Ở lại và cùng tôi viết nên chúng."

**END_TRUE_SUPREME_F** (12s) — Cassian đi một mình qua cánh cửa đôi vào hành lang xám lạnh buổi sớm, bàn tay đeo găng đen trống trơn; Ysolde giữ cửa nhưng không ngăn. Cận chiếc nhẫn bạc mở nắp nằm trong chiếc cốc khô ở ghế chủ tịch bỏ trống: khoang rỗng, vệt máu đen khô, chữ RH-NULL.

**ELENA (VO):** "Bốn mươi bảy người trong danh sách. Tôi là một. Máu trong nhẫn hắn không có tên trong danh sách ấy. Của ai?"

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

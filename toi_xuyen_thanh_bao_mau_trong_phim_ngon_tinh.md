# KỊCH BẢN PHÂN NHÁNH — TÔI XUYÊN THÀNH BẢO MẪU TRONG PHIM NGÔN TÌNH

> Bản hậu kỳ sản xuất (17 hậu kỳ, 95 shot), sinh từ `C:/Users/dan-ryu/kich_ban_ai_ma/Tôi xuyên không thành bảo mẫu trong phim ngôn tình!!!/_md/build_hau_ky.py` — sửa ở script đó rồi chạy lại, không sửa tay file này. Nguồn: `toi xuyen khong thanh bao mau trong phim ngon tinh.docx`. Bản đầy đủ: `Bao_Mau_Xuyen_Khong_1_Video_17_Hau_Ky_Toi_Uu.docx`. Mỗi cảnh trên sơ đồ = 1 hậu kỳ (HK); trang giữ shot list vì kịch bản đã ở mức sản xuất.

| Thẻ tập | |
|---|---|
| Thị trường | Á Đông (tên Trung–Việt, biệt thự tổng tài) · chưa chốt bản tiếng Anh |
| Thể loại · cơ chế | Hài – xuyên không – parody ngôn tình tổng tài · Gen Z xuyên thành bảo mẫu, hệ thống ép “khiến tổng tài phải lòng”; mỗi lựa chọn là một cách giữ ranh giới: chuyên nghiệp, nói thẳng hay ưu tiên bé |
| Chế độ trạng thái | `free`, không cờ: cây 3×3, mỗi kết đi đúng 1 đường (khi lên game cần 1–2 cờ, xem ghi chú) |
| Bối cảnh chính | B01: Phòng bảo mẫu, tầng trệt · B02: Bếp biệt thự · B03: Phòng bé, tầng hai · B04: Phòng làm việc Dạ Thần · B05: Phòng khách tầng trệt · B06: Lớp kỹ năng bảo mẫu |
| Nhân vật | N01 Lâm An Nhiên / người chơi · N02 Cố Dạ Thần · N03 Cố Tinh Thần · N04 Tạ Thanh Thanh · N05 Hệ thống (chỉ giọng + UI) |
| Cờ | Chưa có. Thay cờ bằng luật nối cảnh: khung cuối HK02/HK04/HK09/HK14 là khung đầu của cả ba nhánh sau |
| Kết cục | `END_BAO_MAU_XUAT_SAC` (Ending, Bảo mẫu xuất sắc) · `END_VAN_DINH_PLOT` (Bittersweet, Vẫn dính plot) · `END_LAT_KICH_BAN` (True, Lật kịch bản) · `END_TONG_TAI_CHUA_LANH` (Ending, Tổng tài bị chữa lành) · `END_NGHI_VIEC_THANH_CONG` (Ending, Nghỉ việc thành công) · `END_HE_THONG_SUP_DO` (True, Hệ thống sụp đổ) · `END_GIA_DINH_KIEU_LA` (Ending, Gia đình ba người kiểu lạ) · `END_BAO_VE_BE` (True, Bảo vệ bé đến cùng) · `END_NGHI_VIEC_VI_BE` (Bittersweet, Nghỉ việc vì bé) |
| Nhịp | Hook 4s (ngón tay chạm má) · lựa chọn đầu giây 43 · 1 lượt 2:05–2:31 · shot TB 5.4s |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Tỉnh dậy trong phim tổng tài"] --> S02["S02 · Hợp đồng hay định mệnh?"]
    S02 --> C1{"LỰA CHỌN 1: Tổng tài vừa giao việc – làm gì?"}
    C1 -->|"1A · Nhận việc, hỏi rõ lịch của bé"| S03_A["S03_A · Ngày đầu chuyên nghiệp"]
    C1 -->|"1B · Nói thẳng: Tình cảm xin miễn"| S03_B["S03_B · Phũ tổng tài"]
    C1 -->|"1C · Bỏ qua tổng tài, chơi với bé"| S03_C["S03_C · Mẹ thứ hai? Không, bảo mẫu!"]
    S03_A --> S04_A["S04_A · Ánh mắt tổng tài"]
    S04_A --> C2{"LỰA CHỌN 2: Ánh mắt lâu hơn thường lệ – đáp sao?"}
    C2 -->|"2A · Chỉ nói chuyện công việc"| END_VAN_DINH_PLOT(["BITTERSWEET ENDING · Vẫn dính plot"])
    C2 -->|"2B · Hỏi vì sao bảo mẫu cũ bị đuổi"| END_LAT_KICH_BAN(["TRUE ENDING · Lật kịch bản"])
    C2 -->|"2C · Đề nghị ký phụ lục chỉ công việc"| END_BAO_MAU_XUAT_SAC(["ENDING · Bảo mẫu xuất sắc"])
    S03_B --> S04_B["S04_B · Đãi ngộ hay điểm thiện cảm?"]
    S04_B --> C3{"LỰA CHỌN 3: Hệ thống ép xin lỗi rồi tỏ tình – làm gì?"}
    C3 -->|"3A · Nhắc hợp đồng mỗi khi anh lại gần"| END_TONG_TAI_CHUA_LANH(["ENDING · Tổng tài bị chữa lành"])
    C3 -->|"3B · Đòi rõ chế độ, thưởng, ngày nghỉ"| END_NGHI_VIEC_THANH_CONG(["ENDING · Nghỉ việc thành công"])
    C3 -->|"3C · Xin lỗi vì nói liều"| END_HE_THONG_SUP_DO(["TRUE ENDING · Hệ thống sụp đổ"])
    S03_C --> S04_C["S04_C · Bạch nguyệt quang đến thăm"]
    S04_C --> C4{"LỰA CHỌN 4: Thanh Thanh tới đúng giờ ngủ – xử sao?"}
    C4 -->|"4A · Lịch sự, ưu tiên giờ ngủ của bé"| END_GIA_DINH_KIEU_LA(["ENDING · Gia đình ba người kiểu lạ"])
    C4 -->|"4B · Để bé tự chọn, quan sát Thanh Thanh"| END_BAO_VE_BE(["TRUE ENDING · Bảo vệ bé đến cùng"])
    C4 -->|"4C · Đá đểu: Bé tới giờ ngủ rồi, chị nhé"| END_NGHI_VIEC_VI_BE(["BITTERSWEET ENDING · Nghỉ việc vì bé"])
```

### Tuyến nhân vật
* **N01 · Lâm An Nhiên / người chơi** — Giọng nữ trẻ, âm trung, VO nhanh, nói trực tiếp lịch sự mà phũ. Thực tế, quan sát tốt, yêu trẻ, sợ drama; nhướng mày, nhìn lịch/hợp đồng để né ánh mắt mập mờ. Khi VO nội tâm: khép miệng, diễn bằng mắt. *Bí mật:* Xuyên không; chỉ cô nghe và thấy hệ thống.
* **N02 · Cố Dạ Thần** — Giọng nam trầm, câu ngắn. Nghiện việc (99+ thông báo, chưa từng đọc truyện cho con), vụng với con; học lắng nghe và tôn trọng ranh giới. Tai đỏ nhẹ khi bị phũ. *Bí mật:* Tin lời Thanh Thanh nên đã đuổi bảo mẫu cũ mà không xem camera.
* **N03 · Cố Tinh Thần** — Giọng trẻ 4 tuổi, câu ngắn. Thông minh, sợ người thân biến mất vì bảo mẫu cũ bị đuổi. Không làm trọng tài tình cảm; không cảnh khóc kéo dài. *Bí mật:* Nghe lỏm được việc cô Thanh Thanh mách bố về bảo mẫu cũ.
* **N04 · Tạ Thanh Thanh** — Giọng nữ nhẹ, ngọt, hay nói “chị chỉ muốn tốt cho bé”; cười dù mắt lạnh. Không bạo lực. *Bí mật:* Báo sai bảo mẫu cũ “bỏ ca” để đẩy người đó đi, muốn chiếm vị trí phu nhân nhà Cố.
* **N05 · Hệ thống (chỉ giọng + UI)** — Giọng tổng hợp trung tính, hơi máy móc. Ép tuyến tình cảm; mỗi kết có 1 dòng UI chốt số phận của nó. *Bí mật:* Là “kịch bản gốc” của bộ ngôn tình; không điều khiển được người khác.

**Sự thật ẩn (không chiếu trực tiếp):**
* Thanh Thanh báo bảo mẫu cũ “bỏ ca 14:00” trong khi camera hành lang cùng giờ thấy người đó đang dắt bé; Dạ Thần tin lời mà không xem camera. Bé nghe lỏm nên biết “cô Thanh Thanh mách” (HK01).
* “Kế hoạch cưới” trong điện thoại tổng tài là đám cưới của thư ký (HK09); không liên quan Nhiên.
* Hệ thống là “kịch bản gốc” của bộ ngôn tình. Nó chỉ nói và hiện UI, không điều khiển được ai; mỗi kết có một dòng UI chốt số phận của nó.

### S01 · HK01 · Tỉnh dậy trong phim tổng tài (0:19)
**Mục tiêu:** Nhận ra thân phận mới; biết bảo mẫu cũ bị đuổi vì lời mách của Thanh Thanh. · **Mở từ:** B01 · Ngày 1 – 7:00 · N01:A0, N03:B0

**HK01.S01 · Hook – ngón tay chạm má** (4s · B01 · ECU → CU · N01:A0, N03:B0) — Ngón tay bé chạm nhẹ má Nhiên đang nằm; cô bật mở mắt, tóc rối.

**TINH THẦN:** Cô là bảo mẫu mới à?

*Hậu kỳ:* Tiếng chăn sột soạt.

**HK01.S02 · Lịch treo tường** (6s · B01 · MCU · N01:A0, N03:B0) — Nhiên ngồi bật dậy trên giường, nhìn lịch treo tường “Ngày đầu nhận việc – Bảo mẫu nhà Cố”, rồi nhìn bé đứng cạnh bàn đầu giường.

**TINH THẦN:** Cô Thanh Thanh mách, bố đuổi cô cũ rồi.

*Hậu kỳ:* Chữ trên lịch ghép hậu kỳ.

**HK01.S03 · Tổng tài ở ngưỡng cửa** (5s · B01 · MS · N02:D0) — Hai tiếng gõ; Dạ Thần mở cửa bên phải khung, đứng ở ngưỡng, chưa bước vào.

*Nhịp nối:* Người vào: Dạ Thần mở cửa và xuất hiện ở ngưỡng.

**DẠ THẦN:** Lâm An Nhiên? Từ hôm nay cô chăm con tôi.

*Hậu kỳ:* Tiếng gõ, tiếng bản lề.

**HK01.S04 · Phản ứng** (4s · B01 · CU · N01:A0) — Nhiên (vẫn ngồi trên giường) nhìn từ cửa sang bé, mím môi; miệng khép.

**NHIÊN (VO):** Tổng tài, tiểu bảo bối… Tôi xuyên phim rồi?

*Hậu kỳ:* Chime hệ thống rất nhẹ.

→ `S02`. **Kết ở:** B01 · Ngày 1 – 7:00 · N01:A0, N02:D0, N03:B0

### S02 · HK02 · Hợp đồng hay định mệnh? (0:24)
**Mục tiêu:** Nhận luật nhà và nhiệm vụ của hệ thống; chọn cách ứng xử. · **Mở từ:** B01 · Ngày 1 – 7:00 · N01:A0, N02:D0, N03:B0

**HK02.S01 · Luật nhà** (6s · B01 · MS · N01:A0, N02:D0) — Dạ Thần bước từ ngưỡng cửa vào, đặt hợp đồng và lịch chăm bé lên bàn đầu giường; Nhiên đứng dậy khỏi giường, đứng cạnh bàn.

*Nhịp nối:* Dạ Thần đi từ ngưỡng cửa vào giữa phòng; Nhiên từ ngồi sang đứng.

**DẠ THẦN:** Lương cuối tháng. Không tự ý đón khách, kể cả cô Thanh Thanh.

*Hậu kỳ:* Tiếng giấy đặt xuống.

**HK02.S02 · Camera khu chung** (4s · B01 · MCU · N02:D0) — Dạ Thần hất cằm về phía hành lang ngoài cửa.

**DẠ THẦN:** Camera chỉ ở phòng khách và hành lang.

*Hậu kỳ:* —

**HK02.S03 · Đọc hợp đồng** (5s · B01 · CU · N01:A0) — Tay Nhiên lật hợp đồng, dừng ở mục bảo hiểm; mặt cô phía trên khung.

**NHIÊN (VO):** Có bảo hiểm không mới quan trọng.

*Hậu kỳ:* Nhạc pizzicato.

**HK02.S04 · Nhiệm vụ hệ thống** (4s · B01 · CU · N03:B0) — Bé ôm gấu đứng cạnh giường, ngước nhìn cô; icon hệ thống nổi góc khung, không che mặt.

**HỆ THỐNG (VO):** Nhiệm vụ: khiến tổng tài phải lòng.

*Hậu kỳ:* Âm báo điện tử, UI ghép hậu kỳ.

**HK02.S05 · Khung chọn** (5s · B01 · MCU · N01:A0) — Nhiên đứng cạnh bàn đầu giường, tay đặt trên hợp đồng, liếc hai cha con ngoài khung; miệng khép.

**NHIÊN (VO):** Tôi đi làm chứ có đi casting đâu.

*Hậu kỳ:* Giữ khung cuối 2–3s cho UI chọn. Khung cuối = khung đầu của HK03, HK08, HK13: Nhiên đứng cạnh bàn, Dạ Thần giữa phòng, bé cạnh giường ôm gấu.

**[LỰA CHỌN 1 — Tổng tài vừa giao việc – làm gì?]** (hiện trên khung cuối, không đếm ngược)
* **1A (Nhận việc, hỏi rõ lịch của bé)** → `S03_A`: uy tín +; dễ được để ý
* **1B (Nói thẳng: “Tình cảm xin miễn”)** → `S03_B`: ranh giới +; bị đánh dấu “khác biệt”
* **1C (Bỏ qua tổng tài, chơi với bé)** → `S03_C`: gắn bó +; khó rút lui

### S03_A · HK03 · Ngày đầu chuyên nghiệp (0:28)
**Mục tiêu:** Làm tốt việc, giữ khoảng cách. · **Mở từ:** B01 · Ngày 1 – 7:00 · N01:A0, N02:D0, N03:B0

**HK03.S01 · Hỏi lịch ngay** (6s · B01 · MCU · N01:A0, N02:D0) — Nhiên cầm clipboard lịch từ bàn lên, hỏi ngay tại chỗ; Dạ Thần gật.

**NHIÊN:** Bé dị ứng gì? Cho tôi số khẩn cấp.

*Hậu kỳ:* Bút sột soạt.

**HK03.S02 · Vào ca** (5s · B02 · MS · N01:A1, N02:D1) — Caption “8:00”. Nhiên vừa buộc tóc đuôi ngựa vừa thắt tạp dề bước vào bếp từ cửa phải; Dạ Thần mặc vest đi ngang ra cửa.

*Nhịp nối:* B01 → B02; Nhiên A0 → A1 (buộc tóc, thắt tạp dề trong khung); Dạ Thần D0 → D1 (khoác vest đi làm).

**DẠ THẦN:** Tôi về muộn. Có gì gọi số này.

*Hậu kỳ:* Caption ghép hậu kỳ.

**HK03.S03 · Pha sữa** (4s · B02 · CU · N01:A1) — Nhiên khuấy sữa trong cốc, đối chiếu giờ trên lịch; miệng khép.

**NHIÊN (VO):** Công việc rõ ràng. Không cần yêu đương.

*Hậu kỳ:* Tiếng thìa.

**HK03.S04 · Xếp hình** (6s · B05 · MS · N01:A1, N03:B1) — Caption “Buổi chiều”. Ở góc chơi phòng khách, bé xếp khối sai; cô chỉ hình mẫu, bé tự lắp và cười.

*Nhịp nối:* B02 → B05 (caption); bé đã mặc đồ ban ngày B1.

**TINH THẦN:** Cô giỏi hơn bố!

*Hậu kỳ:* Tiếng gỗ cạch.

**HK03.S05 · Đọc truyện tối** (7s · B03 · MCU · N01:A1, N03:B0) — Caption “20:30”. Bé đã thay đồ ngủ, ngồi trên đùi Nhiên ở ghế đọc sách, gấu trên đùi; cô đọc, bé dụi mắt rồi ngủ.

*Nhịp nối:* B05 → B03 (caption); bé B1 → B0 (đã thay đồ ngủ).

**NHIÊN:** Hết truyện là đi ngủ nhé.

*Hậu kỳ:* Lật trang, đèn mây ấm.

→ `S04_A`. **Kết ở:** B03 · Ngày 1 – tối · N01:A1, N03:B0

### S04_A · HK04 · Ánh mắt tổng tài (0:24)
**Mục tiêu:** Đối phó dấu hiệu tình cảm đầu tiên. · **Mở từ:** B03 · Ngày 1 – tối · N01:A1, N03:B0

**HK04.S01 · Bé ngủ trên đùi** (4s · B03 · MS · N01:A1, N03:B0) — Nhiên khép sách, bé ngủ trên đùi; tiếng cửa phòng hé phía đối diện, cô ngẩng lên.

*Hậu kỳ:* Tiếng cửa nhẹ.

**HK04.S02 · Tổng tài về muộn** (5s · B03 · MS · N02:D1) — Dạ Thần (vest, cổ áo nới) đứng ở ngưỡng cửa, khựng lại một giây nhìn con.

*Nhịp nối:* Người vào: Dạ Thần đẩy cửa, dừng ở ngưỡng.

*Hậu kỳ:* Nhạc ngôn tình chớm lên (hậu kỳ).

**HK04.S03 · Đặt bé lên giường** (6s · B03 · MCU · N01:A1, N03:B0) — Nhiên đỡ bé lên giường, chỉnh chăn, đặt gấu cạnh gối.

**NHIÊN:** Bé vừa ngủ. Tôi đặt bé lên giường rồi ra ngoài.

*Hậu kỳ:* Nói thì thầm.

**HK04.S04 · Ánh mắt** (4s · B03 · CU · N02:D1) — Dạ Thần nhìn cô lâu hơn thường lệ, gật.

**DẠ THẦN:** Ừ. Cô làm tốt lắm.

*Hậu kỳ:* Một nốt piano; UI “Thiện cảm +10” ghép hậu kỳ.

**HK04.S05 · Khung chọn** (5s · B03 · CU · N01:A1) — Nhiên đứng cạnh giường, siết clipboard lịch trước ngực, đưa mắt về phía cửa; miệng khép.

**NHIÊN (VO):** Đừng nhìn kiểu đó. Tôi không phải nữ chính.

*Hậu kỳ:* Record scratch nhẹ. Khung cuối = khung đầu HK05/06/07: Nhiên cạnh giường, Dạ Thần ở ngưỡng cửa, bé ngủ.

**[LỰA CHỌN 2 — Ánh mắt lâu hơn thường lệ – đáp sao?]** (hiện trên khung cuối, không đếm ngược)
* **2A (Chỉ nói chuyện công việc)** → `END_VAN_DINH_PLOT`: giữ ranh giới, có thể phải rời bé
* **2B (Hỏi vì sao bảo mẫu cũ bị đuổi)** → `END_LAT_KICH_BAN`: có manh mối, phải đối chất
* **2C (Đề nghị ký phụ lục “chỉ công việc”)** → `END_BAO_MAU_XUAT_SAC`: quyền lợi rõ, gắn bó dài

### S03_B · HK08 · Phũ tổng tài (0:26)
**Mục tiêu:** Tuyên bố ranh giới ngay ngày đầu. · **Mở từ:** B01 · Ngày 1 – 7:00 · N01:A0, N02:D0, N03:B0

**HK08.S01 · Nói thẳng** (7s · B01 · MCU · N01:A0) — Nhiên đứng cạnh bàn đầu giường, nhìn thẳng sang Dạ Thần ngoài khung, giọng lịch sự.

**NHIÊN:** Tôi chỉ chăm bé. Chuyện tình cảm xin miễn. Có phụ cấp không anh?

*Hậu kỳ:* Nhạc ngôn tình tắt ngang.

**HK08.S02 · Tổng tài sững** (4s · B01 · CU · N02:D0) — Dạ Thần sững lại, tai đỏ nhẹ.

*Hậu kỳ:* Một nhịp im 0,5s.

**HK08.S03 · Bé vỗ tay** (5s · B01 · CU · N03:B0) — Bé vỗ tay hai cái, ôm lại gấu.

**TINH THẦN:** Cô nói hay!

*Hậu kỳ:* Vỗ tay nhỏ.

**HK08.S04 · Tổng tài rút** (6s · B01 · MCU · N02:D0) — Dạ Thần chỉnh cổ tay áo, lùi ra cửa phải và đi khuất.

**DẠ THẦN:** Tôi sẽ xem lại chế độ. Tám giờ, gặp ở bếp.

*Hậu kỳ:* Tiếng cửa.

**HK08.S05 · Bị đánh dấu** (4s · B01 · CU · N01:A0) — Nhiên thở ra; UI “Bạn bị đánh dấu: khác biệt” nhấp nháy.

**HỆ THỐNG (VO):** Cảnh báo: bạn đã gây ấn tượng.

*Hậu kỳ:* UI ghép hậu kỳ.

→ `S04_B`. **Kết ở:** B01 · Ngày 1 – 7:00 · N01:A0, N03:B0

### S04_B · HK09 · Đãi ngộ hay điểm thiện cảm? (0:31)
**Mục tiêu:** Đàm phán quyền lợi trong khi hệ thống ép xin lỗi rồi tỏ tình. · **Mở từ:** B01 · Ngày 1 – 7:00 · N01:A0, N03:B0

**HK09.S01 · Dắt bé đi** (5s · B01 · MS · N01:A0, N03:B0) — Nhiên nắm tay bé dắt ra cửa phải.

**NHIÊN:** Đi thay đồ rồi ăn sáng nào.

*Hậu kỳ:* —

**HK09.S02 · Bữa sáng** (6s · B02 · MS · N01:A1, N03:B1) — Caption “8:00”. Nhiên (tạp dề, đuôi ngựa) đặt cốc sữa trước bé ngồi ghế cao đầu bàn đảo.

*Nhịp nối:* B01 → B02 (caption); Nhiên A0 → A1; bé B0 → B1 (đã thay đồ).

**TINH THẦN:** Bố chưa đọc truyện cho con bao giờ.

*Hậu kỳ:* Tiếng thìa.

**HK09.S03 · 99+ thông báo** (5s · B02 · CU · insert, không người) — Insert: điện thoại Dạ Thần để ngửa trên bàn đảo sáng lên: 99+, banner “Thư ký: File ‘Kế hoạch cưới’ đã cập nhật”.

**NHIÊN (VO):** Kế hoạch cưới? Của ai cũng được, đừng là tôi.

*Hậu kỳ:* Rung điện thoại; chữ ghép hậu kỳ.

**HK09.S04 · Tổng tài vào bếp** (6s · B02 · MS · N01:A1, N02:D0) — Dạ Thần bước vào từ cửa phải, úp điện thoại, đẩy lịch nghỉ còn trống sang cô.

*Nhịp nối:* Người vào: Dạ Thần đến đúng hẹn tám giờ.

**DẠ THẦN:** Thư ký tôi sắp cưới. Cô muốn đổi điều gì?

*Hậu kỳ:* Tiếng giấy.

**HK09.S05 · Hệ thống ép** (5s · B02 · CU · N01:A1) — Nhiên cầm cốc sữa; UI thiện cảm nhấp nháy.

**HỆ THỐNG (VO):** Mục tiêu đang chú ý. Xin lỗi đi, rồi tỏ tình.

*Hậu kỳ:* Chime điện tử.

**HK09.S06 · Khung chọn** (4s · B02 · MCU · N01:A1) — Cô nhướng mày, gõ ngón tay lên hợp đồng; miệng khép.

**NHIÊN (VO):** Điểm đó đổi được ngày nghỉ không?

*Hậu kỳ:* Khung cuối = khung đầu HK10/11/12: Nhiên và Dạ Thần hai bên bàn đảo, bé ở ghế cao.

**[LỰA CHỌN 3 — Hệ thống ép xin lỗi rồi tỏ tình – làm gì?]** (hiện trên khung cuối, không đếm ngược)
* **3A (Nhắc hợp đồng mỗi khi anh lại gần)** → `END_TONG_TAI_CHUA_LANH`: ranh giới rõ, tình cảm vẫn nảy
* **3B (Đòi rõ chế độ, thưởng, ngày nghỉ)** → `END_NGHI_VIEC_THANH_CONG`: đảm bảo tiền, phải làm đủ 6 tháng
* **3C (Xin lỗi vì nói liều)** → `END_HE_THONG_SUP_DO`: tránh mất việc, hệ thống ép mạnh hơn

### S03_C · HK13 · Mẹ thứ hai? Không, bảo mẫu! (0:32)
**Mục tiêu:** Ưu tiên bé, không nhận vai mẹ. · **Mở từ:** B01 · Ngày 1 – 7:00 · N01:A0, N02:D0, N03:B0

**HK13.S01 · Ngồi xuống với bé** (5s · B01 · MS · N01:A0, N03:B0) — Nhiên quay lưng lại phía Dạ Thần, ngồi xuống sàn ngang tầm bé.

**NHIÊN:** Con thích chơi gì? Cho cô xem với.

*Hậu kỳ:* Nhạc nhẹ.

**HK13.S02 · Bị bỏ qua** (4s · B01 · CU · N02:D0) — Dạ Thần đứng giữa phòng, câu dặn dở dang, khép miệng, rời ra cửa.

*Hậu kỳ:* Một nhịp im.

**HK13.S03 · Mẹ thứ hai** (5s · B01 · CU · N03:B0) — Bé chìa gấu tai vá, cười toe.

**TINH THẦN:** Cô làm mẹ thứ hai của con nhé?

*Hậu kỳ:* Nốt hài.

**HK13.S04 · Không, bảo mẫu** (6s · B01 · MCU · N01:A0) — Nhiên suýt sặc, rồi cười dịu.

**NHIÊN:** Cô là cô An Nhiên, bảo mẫu của con thôi nhé.

*Hậu kỳ:* Nhạc ấm.

**HK13.S05 · Chơi đến tối** (7s · B03 · MS · N01:A1, N03:B0) — Caption “19:00”. Sau bữa tối, trên thảm phòng bé, Nhiên (tạp dề, đuôi ngựa) xếp khối với bé (đã mặc đồ ngủ).

*Nhịp nối:* B01 → B03, nhảy tới tối bằng caption; Nhiên A0 → A1 (vào ca).

*Hậu kỳ:* Tiếng khối gỗ.

**HK13.S06 · Tổng tài ở cửa** (5s · B03 · MS · N02:D1) — Dạ Thần (vest, vừa đi làm về) dừng ở cửa phòng nhìn vào.

*Nhịp nối:* Người vào: Dạ Thần vừa đi làm về, D1.

**DẠ THẦN:** Nó hiếm khi thân với người mới.

*Hậu kỳ:* —

→ `S04_C`. **Kết ở:** B03 · Ngày 1 – 19:00 · N01:A1, N02:D1, N03:B0

### S04_C · HK14 · Bạch nguyệt quang đến thăm (0:31)
**Mục tiêu:** Giữ giờ ngủ của bé khi Thanh Thanh tới. · **Mở từ:** B03 · Ngày 1 – 19:00 · N01:A1, N02:D1, N03:B0

**HK14.S01 · Chuông cửa** (5s · B03 · MS · N01:A1, N03:B0) — Caption “19:30”. Nhiên cất khối vào hộp; tiếng chuông cửa dưới nhà; bé (đồ ngủ) ngẩng lên.

**TINH THẦN:** Ai đến thế?

*Hậu kỳ:* Chuông cửa.

**HK14.S02 · Nữ phụ vào** (6s · B05 · MS · N04:T0) — Thanh Thanh bước vào cửa chính, đặt hộp quà lên bàn trà, cười dịu.

*Nhịp nối:* B03 → B05; người vào: Thanh Thanh.

**THANH THANH:** Tinh Thần ơi, cô Thanh Thanh mang quà cho con này.

*Hậu kỳ:* Tiếng hộp đặt xuống.

**HK14.S03 · Bé chọn cô** (5s · B05 · MCU · N01:A1, N03:B0) — Nhiên và bé vừa xuống cầu thang; bé ôm gấu chạy vượt qua hộp quà, nép vào Nhiên; cô đỡ vai bé.

*Nhịp nối:* Người vào: Nhiên và bé từ cầu thang xuống phòng khách.

**TINH THẦN:** Con muốn cô An Nhiên đọc truyện.

*Hậu kỳ:* Bước chân nhỏ.

**HK14.S04 · Mặt tối một giây** (4s · B05 · CU · N04:T0) — Thanh Thanh thoáng sa sầm rồi cười lại.

**THANH THANH:** Chị chỉ muốn tốt cho bé thôi.

*Hậu kỳ:* Nhạc drama 1 nhịp.

**HK14.S05 · Tổng tài rời phòng** (5s · B05 · MS · N02:D1) — Điện thoại Dạ Thần rung; anh liếc màn hình, đi về phía phòng làm việc.

*Nhịp nối:* B03 → B05: Dạ Thần đã xuống phòng khách cùng mọi người, giờ rời đi.

**DẠ THẦN:** Cuộc gọi công ty. Hai người cứ tự nhiên.

*Hậu kỳ:* Rung điện thoại.

**HK14.S06 · Khung chọn** (6s · B05 · MCU · N01:A1) — Nhiên liếc đồng hồ treo tường và lịch ngủ; miệng khép.

**NHIÊN (VO):** Nữ phụ xuất hiện đúng giờ ngủ. Còn mười phút.

*Hậu kỳ:* Khung cuối = khung đầu HK15/16/17: Nhiên giữa sofa và bàn trà, bé nép bên cô, Thanh Thanh cạnh hộp quà; Dạ Thần đã ở B04.

**[LỰA CHỌN 4 — Thanh Thanh tới đúng giờ ngủ – xử sao?]** (hiện trên khung cuối, không đếm ngược)
* **4A (Lịch sự, ưu tiên giờ ngủ của bé)** → `END_GIA_DINH_KIEU_LA`: gia đình tin cậy, gắn bó dài
* **4B (Để bé tự chọn, quan sát Thanh Thanh)** → `END_BAO_VE_BE`: thấy thao túng, phải chứng minh
* **4C (Đá đểu: “Bé tới giờ ngủ rồi, chị nhé”)** → `END_NGHI_VIEC_VI_BE`: giảm drama, lộ sự lệ thuộc của bé

### HỆ THỐNG KẾT CỤC

#### END_BAO_MAU_XUAT_SAC · ENDING 1 – Bảo mẫu xuất sắc *(Ending Ending — Thắng thực tế)*
HK07 · 0:32 · Mở từ: B03 · Ngày 1 – tối · N01:A1, N02:D1, N03:B0 · Dòng UI chốt: “Nhiệm vụ tình cảm: không tiến triển. Lương: tăng” · Hệ quả: Bảo mẫu lương cao, có bảo hiểm; phải giữ quy trình nghiêm. · Chơi lại từ lựa chọn gần nhất.

**HK07.S01 · Đề nghị phụ lục** (6s · B03 · MCU · N01:A1, N02:D1) — Nhiên bước ra cửa, nói nhỏ; Dạ Thần nhướng mày.

**NHIÊN:** Mai anh ký giúp phụ lục: không có gì ngoài công việc.

*Hậu kỳ:* Thì thầm.

**HK07.S02 · Ký phụ lục** (4s · B04 · CU · N02:D1) — Caption “Sáng hôm sau”. CU tay Dạ Thần ký phụ lục ghim đỏ; mặt anh phía trên khung.

*Nhịp nối:* B03 → B04 (caption).

**NHIÊN (NGOÀI KHUNG):** Ca làm, ngày nghỉ, bảo hiểm. Thế là đủ.

*Hậu kỳ:* Tiếng bút.

**HK07.S03 · Nữ phụ diễn** (5s · B05 · MCU · N04:T0) — Caption “Ba tuần sau”. Thanh Thanh đứng cạnh sofa, giọng lo lắng, nhìn về phía Dạ Thần ngoài khung.

*Nhịp nối:* B04 → B05 (caption); người vào: Thanh Thanh đến chơi.

**THANH THANH:** Anh Dạ Thần, em sợ trưa nay bé bị bỏ mặc.

*Hậu kỳ:* Nhạc drama giả (hậu kỳ).

**HK07.S04 · Lịch và camera** (7s · B05 · MS · N01:A1, N02:D1) — Nhiên đưa clipboard lịch và laptop mở camera phòng khách 12:00 (bé ngủ trưa trên sofa, cô ngồi cạnh) cho Dạ Thần.

**NHIÊN:** Đây là ca của tôi. Camera phòng khách có giờ, anh xem là rõ.

*Hậu kỳ:* Âm báo xác nhận.

**HK07.S05 · Nữ phụ khựng** (4s · B05 · CU · N04:T0) — Thanh Thanh khựng, nụ cười đông cứng, lùi một bước rồi quay ra cửa chính.

*Hậu kỳ:* UI: “Nữ phụ: diễn thất bại”.

**HK07.S06 · Gia hạn** (6s · B04 · CU · N01:A1) — Caption “Cuối tháng”. Nhiên cầm hợp đồng gia hạn bìa be, chỉ vào dòng tăng lương.

*Nhịp nối:* B05 → B04 (caption).

**NHIÊN:** Tăng lương, bảo hiểm đầy đủ. Chốt đơn!

*Hậu kỳ:* Bé cười ngoài khung. UI: “Nhiệm vụ tình cảm: không tiến triển. Lương: tăng”.

#### END_VAN_DINH_PLOT · ENDING 2 – Vẫn dính plot *(Bittersweet Ending — Buồn mà tự chủ)*
HK05 · 0:36 · Mở từ: B03 · Ngày 1 – tối · N01:A1, N02:D1, N03:B0 · Dòng UI chốt: “Tuyến tình cảm: tạm hoãn vô thời hạn” · Hệ quả: Tự chủ, mở lớp; mất công việc và mất ngày ở cạnh bé. · Chơi lại từ lựa chọn gần nhất.

**HK05.S01 · Chỉ nói việc** (5s · B03 · MCU · N01:A1, N02:D1) — Nhiên bước ra cửa, dừng cạnh Dạ Thần, nói nhỏ để bé không thức; anh lùi nhường lối.

**NHIÊN:** Mai bảy giờ tôi bàn giao lịch. Chúc anh ngủ ngon.

*Hậu kỳ:* Thì thầm.

**HK05.S02 · Kịch bản tự chạy** (6s · B02 · MS · N01:A1, N02:D0) — Caption “Ba tuần sau”. Nhiên rửa cốc; Dạ Thần đứng cách hai bước, đặt cà phê cạnh cô; cô chỉ vào lịch.

*Nhịp nối:* B03 → B02, nhảy thời gian bằng caption; Dạ Thần mặc đồ ở nhà D0.

**HỆ THỐNG (VO):** Tuyến tình cảm tự kích hoạt. Không thể hủy.

*Hậu kỳ:* UI đỏ ghép hậu kỳ.

**HK05.S03 · Lời thú nhận** (7s · B04 · MCU · N01:A1, N02:D1) — Caption “Một tối”. Dạ Thần khép hồ sơ, nhìn cô ngồi đối diện bàn.

*Nhịp nối:* B02 → B04 (caption); Dạ Thần D1 vừa đi làm về.

**DẠ THẦN:** Tôi mong cô ở đây, không chỉ vì công việc.

*Hậu kỳ:* Nhạc tình cảm rất nhẹ (hậu kỳ).

**HK05.S04 · Đơn nghỉ** (6s · B04 · CU · N01:A1) — Nhiên đặt đơn nghỉ lên bàn, giọng bình tĩnh.

**NHIÊN:** Vậy tôi xin nghỉ sau khi bàn giao. Tôi không muốn lẫn hai chuyện.

*Hậu kỳ:* Tiếng giấy.

**HK05.S05 · Chia tay bé** (7s · B05 · MS · N01:A2, N03:B1) — Caption “Ngày bàn giao”. Nhiên mặc cardigan, cúi ngang tầm mắt bé; bé ôm gấu, rơm rớm nhưng gật.

*Nhịp nối:* B04 → B05 (caption); Nhiên A1 → A2 (đã hết ca cuối).

**NHIÊN:** Cô vẫn thương con. Bố đồng ý cho cô ghé thăm.

*Hậu kỳ:* Không kéo dài cảnh khóc.

**HK05.S06 · Lớp học** (5s · B06 · MS · N01:A2) — Caption “Vài tháng sau”. Nhiên đứng trước bảng “Kỹ năng sống cho bảo mẫu ngôn tình”, cầm sổ.

*Nhịp nối:* B05 → B06 (caption).

**NHIÊN:** Bài một: đừng để nhạc nền làm lệch hợp đồng.

*Hậu kỳ:* Tiếng cười lớp ngoài khung. UI mờ: “Tuyến tình cảm: tạm hoãn vô thời hạn”.

#### END_LAT_KICH_BAN · ENDING 3 – Lật kịch bản *(True Ending — Công lý)*
HK06 · 0:30 · Mở từ: B03 · Ngày 1 – tối · N01:A1, N02:D1, N03:B0 · Dòng UI chốt: “Nữ phụ: bị loại khỏi kịch bản” · Hệ quả: Bảo mẫu cũ được minh oan; Nhiên thành quản gia, trách nhiệm gấp đôi. · Chơi lại từ lựa chọn gần nhất.

**HK06.S01 · Câu hỏi ở cửa** (6s · B03 · MCU · N01:A1, N02:D1) — Nhiên bước ra cửa, hỏi nhỏ để bé không thức.

**NHIÊN:** Cô bảo mẫu cũ bị đuổi vì sao? Tôi cần biết quy trình.

*Hậu kỳ:* Thì thầm.

**HK06.S02 · Lời mách** (5s · B03 · CU · N02:D1) — Dạ Thần ngập ngừng, nhìn vào phòng con.

**DẠ THẦN:** Thanh Thanh báo cô ấy bỏ ca. Mai cô xem hồ sơ.

*Hậu kỳ:* —

**HK06.S03 · Hai mốc giờ** (6s · B04 · CU · insert, không người) — Caption “Sáng hôm sau”. Insert hồ sơ “Báo bỏ ca 14:00” cạnh laptop: camera hành lang 14:00 thấy bảo mẫu cũ đang dắt bé.

*Nhịp nối:* B03 → B04 (caption).

**NHIÊN (VO):** Báo bỏ ca lúc hai giờ. Camera lúc hai giờ: cô ấy đang dắt bé.

*Hậu kỳ:* Chữ và mốc giờ ghép hậu kỳ; không flashback.

**HK06.S04 · Đối chất** (7s · B04 · MS · N02:D1, N04:T0) — Thanh Thanh bước vào từ cửa phải, đứng trước bàn; Dạ Thần xoay laptop về phía cô; cô cụp mắt, tắt nụ cười.

*Nhịp nối:* Người vào: Thanh Thanh được gọi tới, đi vào từ cửa phải.

**DẠ THẦN:** Tôi sẽ đính chính cho cô ấy. Cô không được can thiệp nhân sự nữa.

*Hậu kỳ:* Nhạc dừng.

**HK06.S05 · Đề bạt** (6s · B04 · MCU · N01:A1, N02:D1) — Caption “Một tuần sau”. Dạ Thần đưa đề nghị quản gia; Nhiên nhìn dòng lương gấp đôi.

*Nhịp nối:* Nhảy thời gian bằng caption; Thanh Thanh đã rời đi.

**NHIÊN:** Gấp đôi lương, nhưng ghi rõ phạm vi quản lý.

*Hậu kỳ:* Chime vui. UI: “Nữ phụ: bị loại khỏi kịch bản”.

#### END_TONG_TAI_CHUA_LANH · ENDING 4 – Tổng tài bị chữa lành *(Ending Ending — Lãng mạn thực tế)*
HK10 · 0:34 · Mở từ: B02 · Ngày 1 – 8:00 · N01:A1, N02:D0, N03:B1 · Dòng UI chốt: “Tuyến tình cảm: do người chơi tự mở” · Hệ quả: Thỏa thuận công việc độc lập với tình cảm; hẹn hò tự nguyện sau khi thôi việc. · Chơi lại từ lựa chọn gần nhất.

**HK10.S01 · Một mét** (6s · B02 · MCU · N01:A1, N02:D0) — Dạ Thần nghiêng người lại gần định nói; Nhiên đẩy hợp đồng chắn giữa hai người.

**NHIÊN:** Anh ơi, giờ làm việc. Điều ba: cách một mét.

*Hậu kỳ:* Tiếng trượt giấy.

**HK10.S02 · Bị phạt** (4s · B02 · CU · N02:D0) — Dạ Thần lùi đúng một bước, tai đỏ.

**TINH THẦN (NGOÀI KHUNG):** Bố bị phạt!

*Hậu kỳ:* Bé cười ngoài khung.

**HK10.S03 · Lời thật lòng** (6s · B04 · MS · N01:A1, N02:D1) — Caption “Vài tháng sau”. Dạ Thần đứng cách cô cả mặt bàn, điện thoại úp, nói thật.

*Nhịp nối:* B02 → B04 (caption); Dạ Thần D1.

**DẠ THẦN:** Tôi thích cô. Cô có quyền từ chối.

*Hậu kỳ:* Piano ngắn.

**HK10.S04 · Chuyện công việc** (7s · B04 · CU · N01:A1) — Nhiên khoanh hai dòng trên phụ lục đề xuất, cười khẽ.

**NHIÊN:** Tăng năm mươi phần trăm, nghỉ một ngày mỗi tuần. Đó là chuyện công việc.

*Hậu kỳ:* Nhạc hài.

**HK10.S05 · Bố đọc truyện** (6s · B05 · MS · N02:D2, N03:B1) — Caption “Sau bàn giao”. Dạ Thần (sơ mi xám) tự đọc truyện cho bé trên sofa; điện thoại úp trên bàn trà.

*Nhịp nối:* B04 → B05 (caption); Dạ Thần D2, bé B1; Nhiên đã nghỉ việc.

**TINH THẦN:** Bố đọc hay hơn rồi!

*Hậu kỳ:* Caption phụ: “Bảo mẫu mới đã nhận ca theo hợp đồng”.

**HK10.S06 · Cà phê** (5s · B05 · MCU · N01:A2) — Nhiên (cardigan) đứng ở cửa chính, cầm hai cốc cà phê mang đi.

*Nhịp nối:* Người vào: Nhiên đến cửa chính.

**NHIÊN:** Một buổi cà phê thôi nhé. Lần này không có hợp đồng.

*Hậu kỳ:* Nhạc ấm, không hôn. UI: “Tuyến tình cảm: do người chơi tự mở”.

#### END_NGHI_VIEC_THANH_CONG · ENDING 5 – Nghỉ việc thành công *(Ending Ending — Hòa bình)*
HK11 · 0:28 · Mở từ: B02 · Ngày 1 – 8:00 · N01:A1, N02:D0, N03:B1 · Dòng UI chốt: “Nhiệm vụ: thất bại. Người chơi: hài lòng” · Hệ quả: Có thưởng, tự do, vẫn thăm bé theo thỏa thuận. · Chơi lại từ lựa chọn gần nhất.

**HK11.S01 · Đòi chế độ** (6s · B02 · MCU · N01:A1, N02:D0) — Nhiên đánh dấu ô trên lịch nghỉ, đẩy lại sang anh.

**NHIÊN:** Tôi làm đủ sáu tháng, có thưởng, nghỉ đúng lịch.

*Hậu kỳ:* Bút đánh dấu.

**HK11.S02 · Đồng ý** (4s · B02 · CU · N02:D0) — CU tay Dạ Thần ký vào lịch; mặt anh phía trên khung.

**DẠ THẦN:** Được. Ghi vào phụ lục.

*Hậu kỳ:* Tiếng bút.

**HK11.S03 · Sáu tháng sau** (5s · B01 · CU · N01:A1) — Caption “Sáu tháng sau”. CU tay Nhiên cầm điện thoại: “Đã nhận lương + thưởng 6 tháng”.

*Nhịp nối:* B02 → B01 (caption).

**NHIÊN (VO):** Lương đủ. Nhiệm vụ của tôi hoàn thành.

*Hậu kỳ:* Chime chuyển khoản; chữ ghép hậu kỳ.

**HK11.S04 · Bàn giao** (7s · B05 · MS · N01:A2, N02:D2) — Nhiên (cardigan, vali dựng cạnh cửa chính) trao sổ bàn giao; Dạ Thần nhận, gật.

*Nhịp nối:* B01 → B05; Nhiên A1 → A2 (ngày cuối); Dạ Thần D2.

**DẠ THẦN:** Cảm ơn cô. Khi nào rảnh, cứ ghé thăm bé.

*Hậu kỳ:* Nhạc nhẹ.

**HK11.S05 · Cuối tuần sau** (6s · B05 · MCU · N01:A2, N03:B1) — Caption “Cuối tuần sau”. Bé chạy ra cửa chính, giơ gấu lên đón cô.

*Nhịp nối:* Nhảy thời gian bằng caption.

**TINH THẦN:** Cô An Nhiên lại tới rồi!

*Hậu kỳ:* Tiếng cười bé. UI: “Nhiệm vụ: thất bại. Người chơi: hài lòng”.

#### END_HE_THONG_SUP_DO · ENDING 6 – Hệ thống sụp đổ *(True Ending — Phá game)*
HK12 · 0:28 · Mở từ: B02 · Ngày 1 – 8:00 · N01:A1, N02:D0, N03:B1 · Dòng UI chốt: “Hệ thống: đã gỡ cài đặt” · Hệ quả: Mất trợ giúp hệ thống; sống như bảo mẫu bình thường, không đường tắt về thế giới cũ. · Chơi lại từ lựa chọn gần nhất.

**HK12.S01 · Xin lỗi** (6s · B02 · MCU · N01:A1, N02:D0) — Nhiên cúi nhẹ trước Dạ Thần bên kia bàn đảo.

**NHIÊN:** Xin lỗi, tôi nói liều quá. Nhưng ranh giới của tôi không đổi.

*Hậu kỳ:* Nhạc ngắt.

**HK12.S02 · Tổng tài đi làm** (4s · B02 · CU · N02:D0) — Dạ Thần gật, cầm điện thoại đang rung, đi ra cửa phải.

**DẠ THẦN:** Không sao. Cứ làm việc.

*Hậu kỳ:* Rung điện thoại.

**HK12.S03 · Ép tỏ tình** (6s · B02 · CU · N01:A1) — UI đỏ phủ khung; Nhiên đang khuấy sữa.

**HỆ THỐNG (VO):** Xin lỗi xong rồi, tỏ tình ngay! Nếu không, nhiệm vụ thất bại.

*Hậu kỳ:* Bíp ngắn.

**HK12.S04 · Phá game** (5s · B02 · CU · N01:A1) — Cô lắc đầu, nhìn cốc sữa; UI nhiễu, vỡ, tắt.

**NHIÊN (VO):** Tao không chơi game của mày. Tao đang pha sữa.

*Hậu kỳ:* Glitch tắt dần.

**HK12.S05 · Hôm sau** (7s · B05 · MS · N01:A1, N03:B1) — Caption “Hôm sau”. Cô ngồi bệt xếp khối gỗ cùng bé ở góc chơi; không còn UI.

*Nhịp nối:* B02 → B05 (caption).

**TINH THẦN:** Cô ơi, mình chơi nữa!

*Hậu kỳ:* Card cuối: “Hệ thống: đã gỡ cài đặt”.

#### END_GIA_DINH_KIEU_LA · ENDING 7 – Gia đình ba người kiểu lạ *(Ending Ending — Ấm áp)*
HK15 · 0:28 · Mở từ: B05 · Ngày 1 – 19:30 · N01:A1, N03:B0, N04:T0 · Dòng UI chốt: “Phần thưởng thay thế: hợp đồng dài hạn” · Hệ quả: Bé có môi trường ổn định; Nhiên đổi tự do thời gian lấy sự gắn bó. · Chơi lại từ lựa chọn gần nhất.

**HK15.S01 · Lịch sự** (6s · B05 · MCU · N01:A1, N04:T0) — Nhiên mỉm cười với Thanh Thanh, chỉ lịch ngủ.

**NHIÊN:** Cảm ơn chị. Bé tới giờ ngủ. Lần sau chị hẹn trước nhé.

*Hậu kỳ:* Nhạc nhẹ.

**HK15.S02 · Nữ phụ về** (4s · B05 · MS · N04:T0) — Thanh Thanh cầm túi rời qua cửa chính, quay đầu nhìn lại một lần.

*Hậu kỳ:* Cửa khép.

**HK15.S03 · Bố xếp hình** (7s · B05 · MS · N02:D2, N03:B1) — Caption “Vài tuần sau”. Dạ Thần (sơ mi xám) ngồi bệt xếp khối cạnh bé ở góc chơi.

*Nhịp nối:* Nhảy thời gian bằng caption; Dạ Thần D2, bé B1.

**NHIÊN (NGOÀI KHUNG):** Anh cứ để bé tự lắp. Đúng rồi!

*Hậu kỳ:* Tiếng cười.

**HK15.S04 · Đề nghị gia hạn** (6s · B04 · MCU · N01:A1, N02:D2) — Buổi tối, Dạ Thần đẩy hợp đồng gia hạn bìa be qua bàn.

*Nhịp nối:* B05 → B04.

**DẠ THẦN:** Cô có muốn ký dài hạn hơn không? Bé rất tin cô.

*Hậu kỳ:* Tiếng giấy.

**HK15.S05 · Ghi rõ quyền lợi** (5s · B04 · CU · N01:A1) — Nhiên đọc, khoanh mục quyền lợi, cười.

**NHIÊN:** Được. Nhưng ghi rõ quyền lợi nhé.

*Hậu kỳ:* UI: “Nhiệm vụ tình cảm: không hoàn thành. Phần thưởng thay thế: hợp đồng dài hạn”.

#### END_BAO_VE_BE · ENDING 8 – Bảo vệ bé đến cùng *(True Ending — Bảo vệ)*
HK16 · 0:39 · Mở từ: B05 · Ngày 1 – 19:30 · N01:A1, N03:B0, N04:T0 · Dòng UI chốt: “Nữ phụ: rời khỏi kịch bản” · Hệ quả: Giữ việc, bảo vệ bé; chấp nhận trách nhiệm báo cáo. · Chơi lại từ lựa chọn gần nhất.

**HK16.S01 · Cho bé chọn** (6s · B05 · MCU · N01:A1, N03:B0) — Nhiên quỳ ngang tầm bé, giơ một cuốn sách và một khối gỗ.

**NHIÊN:** Con chọn đi: đọc sách hay xếp hình?

*Hậu kỳ:* —

**HK16.S02 · Đi lấy sữa** (4s · B05 · MS · N01:A1) — Nhiên đứng dậy đi về lối sang bếp bên phải.

**NHIÊN:** Cô lấy sữa, một phút thôi.

*Hậu kỳ:* Bước chân xa dần.

**HK16.S03 · Lời thì thầm** (6s · B05 · MCU · N03:B0, N04:T0) — Thanh Thanh cúi xuống thì thầm vào tai bé; góc trên khung là camera dome đèn đỏ.

**THANH THANH:** Cô An Nhiên sắp bỏ con đi rồi đấy.

*Hậu kỳ:* Nhạc căng ngắn.

**HK16.S04 · Bé sợ** (5s · B05 · CU · N03:B0) — Bé ôm chặt gấu, môi run, nhìn về phía bếp.

*Hậu kỳ:* Tiếng bước chân quay lại.

**HK16.S05 · Trấn an** (7s · B05 · MCU · N01:A1, N03:B0) — Nhiên đặt cốc sữa xuống, ngồi ngang tầm mắt bé, không hỏi dồn.

*Nhịp nối:* Người vào: Nhiên quay lại từ bếp.

**NHIÊN:** Cô vẫn làm việc ở đây. Có gì thay đổi, cô sẽ báo con trước.

*Hậu kỳ:* Nhạc ấm.

**HK16.S06 · Xem camera** (5s · B04 · CU · N02:D1) — Caption “21:00”. Dạ Thần trước laptop: camera phòng khách 19:41, phụ đề “Cô An Nhiên sắp bỏ con đi rồi đấy”.

*Nhịp nối:* B05 → B04 (caption); bé đã ngủ.

**NHIÊN (NGOÀI KHUNG):** Bé không nên bị kéo vào chuyện người lớn.

*Hậu kỳ:* Click; chữ ghép hậu kỳ.

**HK16.S07 · Giới hạn thăm** (6s · B05 · MS · N02:D1, N04:T0) — Caption “Hôm sau”. Dạ Thần chặn Thanh Thanh ở cửa chính; cô quay đi.

*Nhịp nối:* B04 → B05 (caption); người vào: Thanh Thanh đến lần nữa.

**DẠ THẦN:** Từ nay, mọi lượt thăm bé phải được tôi đồng ý.

*Hậu kỳ:* Cửa khép. UI: “Nữ phụ: rời khỏi kịch bản”.

#### END_NGHI_VIEC_VI_BE · ENDING 9 – Nghỉ việc vì bé *(Bittersweet Ending — Buồn mà trưởng thành)*
HK17 · 0:45 · Mở từ: B05 · Ngày 1 – 19:30 · N01:A1, N03:B0, N04:T0 · Dòng UI chốt: “Bảo mẫu: hoàn thành hợp đồng” · Hệ quả: Buồn vì rời bé; giữ tự chủ và kết nối qua cha bé. · Chơi lại từ lựa chọn gần nhất.

**HK17.S01 · Đá đểu** (6s · B05 · MCU · N01:A1, N04:T0) — Nhiên cười tươi, chỉ đồng hồ treo tường.

**NHIÊN:** Chị ghé đúng giờ ngủ. Drama để mai, bé ngủ trước nhé.

*Hậu kỳ:* Nhạc hài dịu.

**HK17.S02 · Nữ phụ về** (4s · B05 · CU · N04:T0) — Thanh Thanh cứng mặt, cầm túi quay ra cửa chính.

*Hậu kỳ:* Cửa khép.

**HK17.S03 · Bé gọi mẹ** (6s · B03 · MS · N01:A1, N03:B0) — Caption “21:00”. Bé nằm trên giường níu tay áo Nhiên, không cho cô về phòng.

*Nhịp nối:* B05 → B03 (caption).

**TINH THẦN:** Mẹ đừng về phòng. Mẹ ngủ với con.

*Hậu kỳ:* Đèn mây ấm.

**HK17.S04 · Chữ “mẹ”** (5s · B03 · CU · N01:A1) — Nhiên khựng lại; miệng khép.

**NHIÊN (VO):** Bé gọi mình là mẹ. Càng ở lâu, càng khó rời.

*Hậu kỳ:* —

**HK17.S05 · Xếp vali** (7s · B01 · CU · N01:A2) — Caption “Ba tuần sau”. Nhiên (cardigan) xếp sổ tay “Gửi Tinh Thần” vào vali, nhìn ghi chú “Không drama, chỉ lương” trên tủ.

*Nhịp nối:* B03 → B01 (caption); Nhiên A1 → A2 (ngày cuối).

**NHIÊN (VO):** Rời đi tử tế cũng là một phần công việc.

*Hậu kỳ:* Tiếng khóa vali.

**HK17.S06 · Trao sổ** (6s · B05 · MS · N01:A2, N02:D2) — Ở cửa chính, Nhiên trao sổ tay cho Dạ Thần; bé đứng sau bố, ngoài khung.

*Nhịp nối:* B01 → B05, kéo vali ra cửa chính; Dạ Thần D2.

**NHIÊN:** Anh giữ sổ giúp bé. Khi bé muốn gặp, anh nhắn tôi.

*Hậu kỳ:* Nhạc dịu.

**HK17.S07 · Lời cảm ơn đầu tiên** (5s · B05 · MCU · N02:D2) — Dạ Thần nói lời cảm ơn đầu tiên.

**DẠ THẦN:** Lương tháng cuối đã chuyển. Cảm ơn cô, An Nhiên.

*Hậu kỳ:* —

**HK17.S08 · Ra cửa** (6s · B05 · MS · N01:A2) — Nhiên kéo vali qua cửa chính, quay lại vẫy tay.

**TINH THẦN (NGOÀI KHUNG):** Cô An Nhiên nhớ nhắn con nhé!

*Hậu kỳ:* Tiếng bánh vali. UI: “Nhiệm vụ: thất bại. Bảo mẫu: hoàn thành hợp đồng”.

---

### Ghi chú lệch chuẩn
* NỐI CẢNH (yêu cầu mới): mọi HK mở đúng trạng thái cuối HK trước (địa điểm, giờ, trang phục, ai có mặt); 4 khung chọn HK02/HK04/HK09/HK14 được khóa làm khung đầu của các nhánh. Script tự kiểm từng cạnh (mục 06b).
* Mỗi HK hệ quả mở bằng chính hành động vừa chọn, tại chỗ vừa chọn (HK03, HK05–07, HK10–12, HK15–17); nhảy thời gian/địa điểm chỉ sau đó, có caption + hành động nối.
* Thanh Thanh và camera khu chung được giới thiệu ở đoạn chung (HK01.S02, HK02.S01–S02) nên tuyến 1A/1B không còn gặp nhân vật/bằng chứng lạ.
* HK03: bỏ “bé B1 dụi mắt ban ngày”; đọc truyện chuyển sang 20:30, bé mặc đồ ngủ, nối thẳng vào HK04. Dạ Thần “về muộn” như bản gốc. Khối gỗ chơi ở góc phòng khách đúng bảng bối cảnh.
* HK04: bỏ hợp đồng trong phòng bé lúc tối, thay bằng clipboard lịch Nhiên luôn cầm.
* HK09: bỏ “người giám sát” không tên; bé ăn sáng trong khung. Thêm 99+ / “Kế hoạch cưới” của bản gốc (không đọc trộm: điện thoại tự sáng) và trả lời ngay (thư ký sắp cưới). Gài điểm yếu “chưa đọc truyện cho con” để HK10 trả.
* 3C giữ nhãn gốc “Xin lỗi vì nói liều”; sửa nhân quả: hệ thống đòi “xin lỗi rồi tỏ tình”, cô xin lỗi về cách nói nhưng từ chối tỏ tình → hệ thống sụp.
* 4C giữ nhãn gốc “đá đểu” của bản nguồn; thêm nhịp bé gọi cô là “mẹ” (HK17.S03) làm lý do nghỉ.
* Sửa sau review bản game (GM92): HK13 chơi khối chuyển sang 19:00 sau bữa tối (bé đã mặc đồ ngủ, Dạ Thần vừa đi làm về) để chuông cửa 19:30 – Thanh Thanh vào – bé mặc đồ ngủ nối liền, không đổi đồ giữa chừng; HK14 có nhịp Nhiên và bé xuống cầu thang; HK15 Nhiên không tự mời Thanh Thanh (trái luật nhà HK02) mà bảo hẹn trước với Dạ Thần.
* HK14: Dạ Thần nghe điện thoại rời phòng trước khi Thanh Thanh ra tay; bé mặc đồ ngủ sau bữa tối và giữ B0 ở đầu HK15/16/17.
* HK16: bằng chứng là camera khu chung có thu âm (có biển báo), Thanh Thanh thì thầm lúc Nhiên đi lấy sữa; bỏ “tin nhắn” không rõ nguồn.
* HK07: tách phụ lục ranh giới (P04b, ghim đỏ) và hợp đồng gia hạn (P04c, bìa be) khỏi hợp đồng gốc P04.
* HK10: “chữa lành” có hình – Dạ Thần tự đọc truyện cho con, điện thoại úp; có câu cho biết bảo mẫu mới nhận ca.
* Mỗi kết có 1 dòng UI chốt hệ thống. Bình sữa đổi thành cốc có ống hút (bé 4 tuổi), giữ motif “đang pha sữa”.
* Bỏ đoạn biến trạng thái (uy_tin, ranh_gioi…) vì không lựa chọn nào đọc; cây 3×3 không cờ.
* Bỏ khóa “mỗi HK đúng 4 shot”: shot nối và tách shot/ngược để ≤ 2 nhân vật có tên mỗi khung, nên 5–8 shot/HK. Vẫn 17 HK, 9 kết.
* Nhãn TRUE / BITTERSWEET của các kết do người biên tập gán để tô màu sơ đồ (TRUE = kết “phá kịch bản” của mỗi tuyến); bản gốc không phân loại.
* Không có cờ: mỗi kết đạt bằng đúng 1 đường. Khi đưa sang game (`free`) có thể thêm cờ `biet_su_that` (đặt ở 2B, đọc ở 4B) và `da_noi_thang` (đặt ở 1B, đọc ở 2A) để nhánh sau tham chiếu.
* Một lượt chơi 2:05–2:31 (dưới mức gợi ý 5 phút) vì giới hạn 17 hậu kỳ; lựa chọn đầu ở giây 43 (gợi ý 25–40s) vì đoạn chung phải giới thiệu Thanh Thanh và camera.

---

## PHỤ LỤC SẢN XUẤT

### PL1 · Nhân vật
| ID | Tạo hình (mọi biến thể) | Giọng / diễn xuất |
|---|---|---|
| N01 Lâm An Nhiên / người chơi | 24 tuổi, 1m63, thân hình mảnh cân đối, da sáng, mặt oval hơi tròn, mắt nâu to, mũi nhỏ, môi hồng nhạt; tóc nâu đen ngang lưng, mái thưa. A0: áo thun kem, quần âu xám, tóc xõa hơi rối (HK01, HK02, HK03.S01, HK08, HK09.S01, HK13.S01–S04). A1: cùng bộ + tóc đuôi ngựa cao + tạp dề xanh xám P01 (từ lúc vào ca, mọi HK còn lại khi đang làm việc). A2: cardigan be, quần xám, không tạp dề, tóc buộc thấp (ngoài giờ/đã nghỉ: HK05.S05–S06, HK10.S06, HK11.S04–S05, HK17.S05–S08). | Giọng nữ trẻ, âm trung, VO nhanh, nói trực tiếp lịch sự mà phũ. Thực tế, quan sát tốt, yêu trẻ, sợ drama; nhướng mày, nhìn lịch/hợp đồng để né ánh mắt mập mờ. Khi VO nội tâm: khép miệng, diễn bằng mắt. |
| N02 Cố Dạ Thần | 32 tuổi, 1m88, vai rộng, mặt góc cạnh hàm rõ, mắt nâu sẫm sâu, mày thẳng, tóc đen ngắn chải lệch. D0: sơ mi đen ở nhà, quần âu đen, đồng hồ thép (buổi sáng ngày 1). D1: suit đen, sơ mi đen không cà vạt (đi làm/về muộn). D2: sơ mi xám đậm, quần tối (ở nhà, sau khi đã thay đổi – các kết HK10, HK11, HK15, HK17). | Giọng nam trầm, câu ngắn. Nghiện việc (99+ thông báo, chưa từng đọc truyện cho con), vụng với con; học lắng nghe và tôn trọng ranh giới. Tai đỏ nhẹ khi bị phũ. |
| N03 Cố Tinh Thần | Bé trai 4 tuổi, cao ~1m02, mặt trứng, má tròn, mắt nâu đen to giống bố, tóc đen mềm mái lệch. B0: đồ ngủ xanh nhạt họa tiết gấu, tất trắng (sáng sớm và sau bữa tối). B1: áo thun vàng kem, quần yếm xanh nhạt, giày vải (ban ngày). Luôn ôm gấu P03. | Giọng trẻ 4 tuổi, câu ngắn. Thông minh, sợ người thân biến mất vì bảo mẫu cũ bị đuổi. Không làm trọng tài tình cảm; không cảnh khóc kéo dài. |
| N04 Tạ Thanh Thanh | 27 tuổi, 1m67, dáng thanh mảnh, mặt trái xoan, mắt nâu dài, tóc đen thẳng ngang lưng, son hồng đất. T0: váy trắng ngà qua gối, cardigan trắng mỏng, hoa tai ngọc nhỏ, túi kem (mọi cảnh). | Giọng nữ nhẹ, ngọt, hay nói “chị chỉ muốn tốt cho bé”; cười dù mắt lạnh. Không bạo lực. |
| N05 Hệ thống (chỉ giọng + UI) | Không thân xác, không dựng mẫu mặt. UI overlay xanh lam, lỗi màu đỏ, ghép hậu kỳ. | Giọng tổng hợp trung tính, hơi máy móc. Ép tuyến tình cảm; mỗi kết có 1 dòng UI chốt số phận của nó. |

Vai phụ không tên: học viên lớp kỹ năng (HK05, ngoài khung, chỉ tiếng cười) · bảo mẫu cũ (chỉ trên màn hình camera HK06, không lộ mặt rõ).

### PL2 · Bối cảnh
| Mã | Bối cảnh | Bố cục cố định |
|---|---|---|
| B01 | Phòng bảo mẫu, tầng trệt | 3 × 3,5 m, tường trắng kem, sàn gỗ sồi nhạt. Giường đơn sát tường trái; bàn nhỏ bên phải đầu giường (hợp đồng + lịch đặt ở đây từ HK02); lịch treo tường trên bàn ghi “Ngày đầu nhận việc – Bảo mẫu nhà Cố” (ghép hậu kỳ). Cửa ở tường phải, đối diện cửa sổ hẹp; tủ trắng cuối giường dán ghi chú “Không drama, chỉ lương”. KHÔNG có ghế. Sáng hắt trái. Không camera. |
| B02 | Bếp biệt thự | 5 × 4 m, bàn đảo đá trắng vân xám giữa phòng, ghế cao trẻ em ở đầu bàn đảo phía trái, bồn rửa tường sau trái, tủ lạnh đen bên phải. Cửa vào ở bên phải khung. Ánh ngày trung tính. |
| B03 | Phòng bé, tầng hai | 4,5 × 4 m, tường kem, thảm tròn xanh pastel, kệ sách thấp bên trái, giường trẻ sát tường phải, ghế đọc sách cạnh giường, đèn ngủ hình mây. Cửa ở tường đối diện giường. Tối: đèn ấm. Không camera. |
| B04 | Phòng làm việc Dạ Thần | 4 × 5 m, bàn gỗ óc chó đen, ghế da đen, hai ghế khách đối diện, kệ hồ sơ tường sau, vách kính lớn bên trái, cửa vào bên phải. Laptop P07 trên bàn. Ánh lạnh + đèn bàn ấm. |
| B05 | Phòng khách tầng trệt | 6 × 5 m, sofa xám chữ L sát tường trái, bàn trà tròn đá trắng, thảm kem, góc chơi khối gỗ bên phải, cửa chính cuối khung, cầu thang phía sau, đồng hồ treo tường cạnh cầu thang. Camera dome P07 ở góc trần gần cửa chính. Lối sang bếp ở bên phải. Giữ trục cửa – sofa. |
| B06 | Lớp kỹ năng bảo mẫu | Phòng học 4 × 5 m, bảng trắng phía sau ghi “Kỹ năng sống cho bảo mẫu ngôn tình” (ghép hậu kỳ), bàn giáo viên gỗ nhạt. Chỉ quay Nhiên; học viên ngoài khung, tiếng cười nhẹ. Chỉ dùng ở HK05. |

### PL3 · Đạo cụ (mọi chữ trên đạo cụ ghép hậu kỳ)
| Mã | Đạo cụ | Thiết kế / trạng thái |
|---|---|---|
| P01 | Tạp dề | Canvas xanh xám lì, hai túi vuông, dài tới giữa đùi. Chỉ đi cùng A1. |
| P02 | Cốc sữa của bé | Cốc nhựa xanh nhạt 250 ml có nắp và ống hút, vạch trắng; “đang pha sữa” = khuấy sữa trong cốc (thay bình sữa: bé đã 4 tuổi). |
| P03 | Gấu bông | Cao 25 cm, lông nâu be, mắt thêu đen, tai TRÁI có ba đường chỉ vá màu kem; không đổi tai vá giữa các shot. |
| P04 | Hợp đồng lao động | A4 3–4 trang, bìa kẹp xanh navy; mục lương, bảo hiểm, giờ làm. HK02 đặt trên bàn đầu giường B01. |
| P04b | Phụ lục ranh giới | 1 trang A4, kẹp ghim đỏ, tiêu đề “Phụ lục: chỉ quan hệ công việc” (ghép hậu kỳ). Chỉ HK07. |
| P04c | Hợp đồng gia hạn | A4, bìa kẹp màu be (khác P04), tiêu đề “Gia hạn hợp đồng” (ghép hậu kỳ). HK07, HK15. |
| P05 | Lịch chăm bé | Bảng A4 trên clipboard gỗ, dòng ăn/chơi/ngủ/bàn giao, bút xanh. Nhiên cầm theo khi làm ca. |
| P06 | Khối gỗ và sách | Khối gỗ bo cạnh 4–6 cm xanh/vàng/đỏ, cất ở góc chơi B05 và một hộp ở kệ B03; sách bìa cứng 20 × 20 cm hình thú. |
| P07 | Camera khu chung + laptop | Camera dome trắng ở B05 và hành lang (thu hình + thu âm khu chung, có biển báo, ghép hậu kỳ). Laptop xám 14 inch ở B04 xem trích xuất có mốc giờ. Không quay phòng ngủ. |
| P08 | Hồ sơ sự cố | Bìa navy “Bàn giao ca”; dòng “Báo bỏ ca 14:00 – người báo: T. Thanh Thanh” (ghép hậu kỳ). Chỉ HK06. |
| P09 | Điện thoại Dạ Thần | Đen 6,5 inch, ốp nhám; 99+ thông báo; banner “Thư ký: File ‘Kế hoạch cưới’ đã cập nhật” (ghép hậu kỳ, HK09). |
| P10 | Đơn nghỉ, sổ bàn giao, sổ tay | Đơn nghỉ A4 (HK05); sổ bàn giao bìa xám (HK11); sổ tay A5 bìa be trang đầu “Gửi Tinh Thần” (HK17). |
| P11 | Giao diện hệ thống | Overlay xanh lam, chữ sans-serif, icon thiện cảm; lỗi đỏ rồi tắt. Chỉ ghép hậu kỳ. |
| P12 | Quà của Thanh Thanh | Hộp 22 × 18 × 10 cm, giấy trắng ngà, nơ hồng nhạt, đặt giữa bàn trà B05. |
| P13 | Vali | Vali kéo xám be 45 cm, tay kéo đen. HK11, HK17. |
| P14 | Điện thoại Nhiên | Ốp trong, viền hồng nhạt; màn hình “Đã nhận lương + thưởng” không số tài khoản (ghép hậu kỳ). HK11. |

### PL4 · Âm hậu kỳ
* Video khóa không nhạc. Hậu kỳ thêm: chime/bíp/glitch hệ thống, nhạc ngôn tình chớm lên rồi tắt ngang (record scratch), pizzicato, piano 1 nốt, chuông cửa (HK14), rung điện thoại, tiếng vali, tiếng cười lớp ngoài khung (HK05), giọng hệ thống tổng hợp.

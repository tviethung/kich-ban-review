# KỊCH BẢN PHÂN NHÁNH — GENZ THAM GIA THỊ TRƯỜNG LAO ĐỘNG - KHÔNG NGẠI CHI

> Tên cũ: Gen Z đi làm: và muốn nghỉ việc ngay.

> Bản hậu kỳ nhịp nhanh đã duyệt (13 hậu kỳ, 145 shot). Nguồn: `C:/Users/dan-ryu/kich_ban_ai_ma/Toi_Gen_Z_Va_Toi_Di_Lam/toi gen z và toi di lam.docx` + bản mở rộng `_md/02_cot_truyen.src.md`. Bản đầy đủ: `Gen_Z_Di_Lam_1_Video_13_Hau_Ky_Nhip_Nhanh.docx`. Mỗi cảnh trên sơ đồ = 1 hậu kỳ (HK); trang này giữ shot list vì kịch bản đã ở mức sản xuất.

| Thẻ tập | |
|---|---|
| Thị trường | Việt Nam, văn phòng công ty ở thành phố lớn · tiền VND · tên Việt (chưa chốt bản tiếng Anh) |
| Thể loại · cơ chế | Hài đời thường – workplace comedy – tâm lý Gen Z · Vy muốn 17:30 về; mỗi cách đáp lại câu "nhanh thôi" của sếp quyết định giờ về, phiếu đánh giá thử việc và ai thành đồng minh |
| Chế độ trạng thái | `free`, không cờ: cây 3×3, mỗi kết đi đúng 1 đường (chưa có cờ – khi lên game cần 1–3 cờ, xem ghi chú) |
| Bối cảnh chính | A: văn phòng open-space · B: phòng họp nhỏ · C: pantry · D: vỉa hè trước tòa nhà · ngoại lệ: khu sinh thái (HK07), phòng trọ của Vy (hook, HK12, HK13) |
| Nhân vật | N01 Vy (nhân vật chính – người chơi) · N02 Anh Quảng (trưởng phòng) · N03 Chị Mai (8 năm kinh nghiệm) · N04 Anh Khoa (cùng team) · N05 Em Thảo (thực tập sinh) · N06 Anh Bảo (phòng bên) |
| Cờ | Chưa có (cây không hội tụ). Quy luật xuyên tuyến thay cờ: cái 👍 23:07, 2 lượt "nhanh thôi" (9:00 và 16:00), phiếu đánh giá kẹt trong máy in hết giấy |
| Kết cục | `END_HON_LOAN` (Bittersweet, Hoàn thành trong hỗn loạn) · `END_BIET_HOI` (True, Học được cách hỏi) · `END_TEAM_BUILDING` (Bittersweet, Bị kéo vào team building) · `END_TON_TRONG` (True, Được tôn trọng hơn) · `END_MANG_TIENG` (Bad, Bị mang tiếng) · `END_DONG_MINH` (True, Tìm được đồng minh) · `END_SINH_TON` (Bittersweet, Né thành công một phần) · `END_BI_CHU_Y` (Bad, Bị chú ý tiêu cực) · `END_QUYET_DINH` (Bittersweet, Quyết định lớn) |
| Nhịp | Hook 4s (👍 lúc 23:07) · lựa chọn đầu giây 37 · 1 lượt 1:54–2:12 · shot TB 4,6s |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Đã nhận việc trong lúc ngủ"] --> C1{"LỰA CHỌN 1: Sếp vỗ vai 8:49 – làm gì?"}
    C1 -->|"1A · Cười, gật đầu, đi theo sếp ngay"| S02_A["S02_A · Nhanh thôi, khoảng 1 tiếng"]
    C1 -->|"1B · Hỏi trước: Việc gì ạ? Em đang dở báo cáo tuần"| S02_B["S02_B · Mai là thứ Bảy anh ạ"]
    C1 -->|"1C · Giả vờ không nghe, gõ phím tiếp"| S02_C["S02_C · Ê!"]
    S02_A["S02_A · Nhanh thôi, khoảng 1 tiếng"] --> C2{"LỰA CHỌN 2: Nhận slide – làm thế nào?"}
    C2 -->|"2A · Nhận việc, về chỗ, tắt thông báo group"| END_HON_LOAN(["ENDING · Hoàn thành trong hỗn loạn"])
    C2 -->|"2B · Hỏi rõ: mấy trang, mẫu nào, mấy giờ"| END_BIET_HOI(["TRUE ENDING · Học được cách hỏi"])
    C2 -->|"2C · Sáng em đang deadline khác. Chiều được không?"| END_TEAM_BUILDING(["ENDING · Bị kéo vào team building"])
    S02_B["S02_B · Mai là thứ Bảy anh ạ"] --> C3{"LỰA CHỌN 3: Sếp nhượng bộ – nói tiếp gì?"}
    C3 -->|"3A · Đồng ý, nhưng xin anh Khoa hỗ trợ"| END_DONG_MINH(["TRUE ENDING · Tìm được đồng minh"])
    C3 -->|"3B · Xin deadline rõ hơn để sắp xếp"| END_TON_TRONG(["TRUE ENDING · Được tôn trọng hơn"])
    C3 -->|"3C · Cảm ơn, nói thêm mình đang overload"| END_MANG_TIENG(["BAD ENDING · Bị mang tiếng"])
    S02_C["S02_C · Ê!"] --> C4{"LỰA CHỌN 4: Bị bắt quả tang – gỡ thế nào?"}
    C4 -->|"4A · Xin lỗi anh, em đang tập trung, rồi đi"| END_BI_CHU_Y(["BAD ENDING · Bị chú ý tiêu cực"])
    C4 -->|"4B · Vẫn cố hỏi việc gì trước khi nhận"| END_QUYET_DINH(["ENDING · Quyết định lớn"])
    C4 -->|"4C · Nhận việc, lén nhờ Khoa và Thảo"| END_SINH_TON(["ENDING · Né thành công một phần"])
```

### Tuyến nhân vật
* **N01 · Vy (nhân vật chính – người chơi)** — Ngoài lịch sự, trong đầu complain bằng meme. Giọng nội tâm khô, deadpan. Ghét xung đột nhưng không chịu bị bắt nạt. Mục tiêu: 17:30 về, không bị gọi tên, không đi team building. *Bí mật:* Ngày đi làm thứ 17. Laptop là đồ của Linh (người mới đã nghỉ). Tối qua 23:07 vô tình thả 👍 nhận việc trong group lúc đang ngủ.
* **N02 · Anh Quảng (trưởng phòng)** — Giao việc thì cười, deadline thì mặt lạnh. Câu cửa miệng: "Nhanh thôi", "cơ hội để thể hiện". Không ác, chỉ thiếu đồng cảm. *Bí mật:* 15 năm trước là nhân viên mới gật đầu ngay; mặt sau đồng hồ khắc "Nhân viên của năm – 0 ngày nghỉ phép". 17h hôm nay phải nộp phiếu đánh giá thử việc của Vy; phòng mất người mới lần 3 sẽ bị sáp nhập.
* **N03 · Chị Mai (8 năm kinh nghiệm)** — Nói nhiều, thích tin độc quyền, hay nói "trẻ giờ mong manh quá". *Bí mật:* Bán bảo hiểm "An Tâm Tuổi Trẻ" ngoài giờ vì 8 năm chưa lên chức. Admin nhóm "Hội Ăn Trưa 🍜" (không có sếp). Giữ chìa tủ giấy in. Thật ra ghen tị vì chưa bao giờ dám hỏi sếp.
* **N04 · Anh Khoa (cùng team)** — Trầm, giỏi, bị động. Hay bị sếp gọi khi có việc nặng. *Bí mật:* 4 năm làm slide số liệu quý, sếp trình bày, chưa ai ghi tên anh. Chính anh vẽ ria mép lên poster "Teamwork makes the dream work".
* **N05 · Em Thảo (thực tập sinh)** — Nhiệt tình quá mức, hỏi liên tục. Gọi Vy là "chị". *Bí mật:* Hỏi nhiều vì thật sự để ý; câu hỏi thứ 12 của em là "cheat code" ở kết Né thành công một phần.
* **N06 · Anh Bảo (phòng bên)** — Chuyên rủ team building, sinh nhật, nhậu gắn kết. Cực kỳ sợ bị từ chối. *Bí mật:* Phải nộp danh sách team building thứ Bảy đủ 24/24 trước 17:00, thiếu 1 người là HR cắt kinh phí. Năm ngoái thiếu 2, anh ăn lẩu với ban tổ chức.

**Sự thật ẩn (không chiếu trực tiếp):**
* 15 năm trước Quảng là nhân viên mới, cũng bị vỗ vai "nhanh thôi" ở ngày thứ 17 và gật ngay; giải "Nhân viên của năm – 0 ngày nghỉ phép" là chiếc đồng hồ anh đeo.
* Linh (5 tháng trước) và Hùng (2 tháng trước) nghỉ trong thử việc. Phòng mất người mới lần 3 sẽ bị sáp nhập; 17h hôm nay Quảng phải nộp phiếu đánh giá thử việc của Vy.
* Tối qua 23:04 Ban Giám đốc nhắn dời họp; 23:07 Vy ngủ say, chạm nhầm 👍.
* Mọi nhánh cùng một việc: slide số liệu quý cho khách 14:00; số liệu nằm sẵn trong báo cáo tuần chưa lưu của Vy. Ai hỏi kỹ thì "một công đôi việc".
* "Nhanh thôi" có hai lượt: 9:00 và 16:00. Câu trả lời lúc 16:00 quyết định giờ về.
* Máy in hết giấy từ 8:40, chìa tủ giấy ở chị Mai. Ai nạp giấy gần 17:30 sẽ thấy tờ đầu: phiếu đánh giá của Vy, câu nhận xét đổi theo nhánh.
* Cốc trà sữa là thanh máu (HUD). Giờ về là "điểm" của ngày, in trên thẻ kết.

### S01 · HK01 · Đã nhận việc trong lúc ngủ (0:37)
**Mục tiêu:** Hook trong 4 giây đầu, giới thiệu cả phòng bằng 1 câu/người, đưa người chơi tới cú vỗ vai 8:49. · **Nguy cơ:** Vy chưa ngồi nóng ghế đã bị gọi vào phòng họp; cái 👍 lúc 23:07 là quả bom chưa nổ.

**S01 · 23:07** (4s · L06 đêm · ECU tĩnh · N: —) — Màn hình điện thoại sáng trong phòng tối. Tin Ban Giám đốc 23:04, bốn dòng "ok ạ" bật liên tiếp. Ngón tay ngái ngủ vuốt thông báo, chạm nhầm: 👍 bật lên. Màn hình tắt.

*Hậu kỳ:* Chữ ghép: "Khách dời họp lên 14:00 mai. Cần slide số liệu quý." Thẻ chữ trắng: "23:07 – Bạn vừa nhận việc. Bạn đang ngủ." Tiếng ting dồn dập.

**S02 · 8:47 – Thanh máu 100%** (5s · L01 sáng · ECU · N: N01 (tay)) — Tay Vy đặt cốc trà sữa đầy, đá còn kêu, nhét một bên AirPods.

**VY (VO NỘI TÂM):** Ngày đi làm thứ mười bảy. Mục tiêu: năm rưỡi về.

*Hậu kỳ:* HUD "TINH THẦN 100%" + đồng hồ 8:47. Hard cut từ màn hình tắt.

**S03 · Để sau** (3s · L01 sáng · MS · N: N01) — Laptop khởi động ì ạch; popup "Khôi phục 3 file Excel chưa lưu?" – Vy bấm "Để sau". Góc máy: sticker "Don't touch my laptop" bong mép.

**VY (VO NỘI TÂM):** Để sau. Như mọi thứ trong đời.

*Hậu kỳ:* Quạt laptop rít. Chữ popup ghép hậu kỳ.

**S04 · Bảo hiểm cho người hay mệt** (4s · L01 sáng · MS · N: N03,N01) — Chị Mai đi ngang, đặt tờ rơi cạnh laptop, tay kia cầm trà đá.

**MAI:** Bảo hiểm cho người hay mệt. Trẻ giờ mệt sớm.

*Hậu kỳ:* Tiếng đá lắc trong ly.

**S05 · Máy in hết giấy** (5s · L01 sáng · MS · N: N05) — Thảo bấm nút máy in liên tục, quay lại hỏi cả phòng.

**THẢO:** Máy in hết giấy! Ai giữ chìa ạ?

**MAI (OS):** Chị. Lát chị mở.

*Hậu kỳ:* Thẻ chữ nhỏ: "(Cả ngày chị không mở.)"

**S06 · Thiếu đúng một người** (4s · L01 sáng · MCU · N: N06,N01) — Anh Bảo tựa lên vách ngăn, giơ điện thoại về phía Vy. Vy đẩy AirPods vào sâu hơn.

**BẢO:** Team building thứ Bảy! Thiếu đúng một người thôi.

*Hậu kỳ:* Chữ trên điện thoại: "23/24".

**S07 · Giấy nhớ trên bàn sếp** (3s · L01 sáng · CU lia ngắn · N: N02 (tay)) — Giấy nhớ dán viền màn hình Quảng: "17h: nộp HR ĐG thử việc". Đồng hồ to lóe dưới đèn trắng khi tay anh rời bàn.

*Hậu kỳ:* Cài cắm, không thoại. Chữ giấy nhớ ghép hậu kỳ.

**S08 · Ê, em** (5s · L01 sáng · MCU từ sau vai Vy · N: N02,N01) — Quảng xuất hiện sau lưng, vỗ vai Vy qua AirPods, cười.

**QUẢNG:** Ê, em vào phòng họp chút. Có việc gấp.

*Hậu kỳ:* Tiếng vỗ vai to bất thường (sound design).

**S09 · Lại bắt đầu rồi** (4s · L01 sáng · ECU mắt · N: N01) — Mắt Vy liếc góc màn hình: 8:49. Miệng khép.

**VY (VO NỘI TÂM):** Lại bắt đầu rồi.

*Hậu kỳ:* Freeze nhẹ 2–3s khung cuối, hiện D1.

**[LỰA CHỌN 1 — Sếp vỗ vai 8:49 – làm gì?]** (hiện trên khung cuối, không đếm ngược)
* **1A (Cười, gật đầu, đi theo sếp ngay)** → `S02_A`: An toàn; dễ thành người luôn nhận việc.
* **1B (Hỏi trước: "Việc gì ạ? Em đang dở báo cáo tuần")** → `S02_B`: Giữ ranh giới nhẹ; không khí hơi căng.
* **1C (Giả vờ không nghe, gõ phím tiếp)** → `S02_C`: Có thể né việc; dễ mang tiếng thiếu chủ động.

### S02_A · HK02 · "Nhanh thôi, khoảng 1 tiếng" (0:26)
**Mục tiêu:** Gật đầu ngay, nhận việc. · **Nguy cơ:** "1 tiếng" thật ra là cả buổi sáng; sếp mặc định Vy đã đọc tin 23:04.

**S10 · Ghế kêu cót** (3s · L01 sáng · MS · N: N01,N03) — Vy bật dậy nhanh, ghế xoay kêu "cót" vang phòng. Mai lắc đầu nhìn theo.

*Hậu kỳ:* SFX ghế; Khoa ở nền thở dài.

**S11 · Slide số liệu quý** (5s · L02 sáng · MS · N: N02,N01) — TV báo "No HDMI signal". Quảng ngồi đầu bàn, chỉ ghế cho Vy.

**QUẢNG:** Khách họp hai giờ. Em làm slide số liệu quý nhé.

*Hậu kỳ:* Chữ TV ghép hậu kỳ.

**S12 · Khoảng 1 tiếng** (4s · L02 sáng · MCU · N: N02) — Quảng cười rất thoải mái, giơ một ngón tay.

**QUẢNG:** Nhanh thôi, khoảng một tiếng là xong.

*Hậu kỳ:* Zoom punch-in nhẹ ở chữ "nhanh thôi" (cắt cứng, không zoom số).

**S13 · Em thấy rồi mà** (5s · L02 sáng · CU · N: N02,N01) — Quảng giơ điện thoại, cuộn lên tin 23:04. Vy gật – dù chưa đọc.

**QUẢNG:** Group báo từ tối qua. Em thấy rồi mà?

*Hậu kỳ:* Vy gật đầu nhỏ, miệng khép.

**S14 · Người trẻ cần được rèn** (6s · L02 sáng · MCU · N: N02,N01) — Quảng vỗ vai Vy lần hai.

**QUẢNG:** Cơ hội thể hiện. Người trẻ cần được rèn.

**VY (VO NỘI TÂM):** Rèn kiểu này thành dao luôn.

**S15 · 80%** (3s · L02 sáng · ECU · N: —) — Cốc trà sữa trên bàn họp, đá tan một nửa.

*Hậu kỳ:* HUD "TINH THẦN 80%". Freeze 2–3s, hiện D2.

**[LỰA CHỌN 2 — Nhận slide – làm thế nào?]** (hiện trên khung cuối, không đếm ngược)
* **2A (Nhận việc, về chỗ, tắt thông báo group)** → `END_HON_LOAN`: Yên tĩnh, nhưng lỡ cả tin tốt lẫn tin xấu.
* **2B (Hỏi rõ: mấy trang, mẫu nào, mấy giờ)** → `END_BIET_HOI`: Sếp bất ngờ; việc được chia nhỏ.
* **2C ("Sáng em đang deadline khác. Chiều được không?")** → `END_TEAM_BUILDING`: Từ chối khéo; lời khen lọt tai anh Bảo.

### S02_B · HK03 · "Mai là thứ Bảy anh ạ" (0:27)
**Mục tiêu:** Hỏi trước khi nhận – giữ ranh giới nhẹ. · **Nguy cơ:** Cả phòng nghe thấy câu hỏi; sếp bị bắt bài về deadline.

**S16 · Câu hỏi giữa phòng** (5s · L01 sáng · MCU · N: N01,N02) — Vy tháo AirPods, quay ghế lại. Tiếng bàn phím cả phòng dừng nửa giây.

**VY:** Việc gì ạ anh? Em đang dở báo cáo tuần.

*Hậu kỳ:* Cắt âm nền đột ngột rồi trả lại.

**S17 · Khoa sau TV** (4s · L02 sáng · MS · N: N02,N04) — Khoa ngồi xổm sau TV gỡ dây HDMI. Quảng đẩy điện thoại có tin 23:04 qua bàn.

**QUẢNG:** Khách hai giờ. Slide số liệu quý.

*Hậu kỳ:* Khoa ở mép khung trái, không nhìn lên.

**S18 · Để mai cũng được** (6s · L02 sáng · MCU · N: N02) — Quảng gãi đầu, cố tỏ ra dễ tính.

**QUẢNG:** Ưu tiên cái của anh. Cái tuần để mai cũng được.

**S19 · Thứ Bảy** (3s · L02 sáng · CU · N: N01) — Vy nói rất lịch sự, mặt không cảm xúc.

**VY:** Mai là thứ Bảy anh ạ.

*Hậu kỳ:* Một beat im lặng 0,5s trước câu.

**S20 · …Thứ Hai** (5s · L02 sáng · MCU · N: N02,N04) — Quảng nhìn đồng hồ to, rồi lịch trên tường. Sau TV, Khoa phì cười rồi giả ho.

**QUẢNG:** …Thứ Hai.

*Hậu kỳ:* SFX ho giả.

**S21 · 85%** (4s · L02 sáng · ECU · N: —) — Cốc trà sữa còn gần đầy.

**VY (VO NỘI TÂM):** Ranh giới: đã đặt. Giờ phải giữ.

*Hậu kỳ:* HUD "TINH THẦN 85%". Freeze, hiện D3.

**[LỰA CHỌN 3 — Sếp nhượng bộ – nói tiếp gì?]** (hiện trên khung cuối, không đếm ngược)
* **3A (Đồng ý, nhưng xin anh Khoa hỗ trợ)** → `END_DONG_MINH`: Tìm được đồng minh.
* **3B (Xin deadline rõ hơn để sắp xếp)** → `END_TON_TRONG`: Được tôn trọng hơn.
* **3C (Cảm ơn, nói thêm mình đang overload)** → `END_MANG_TIENG`: Bị nghe lỏm, mang tiếng.

### S02_C · HK04 · "Ê!" (0:22)
**Mục tiêu:** Giả vờ không nghe, né việc. · **Nguy cơ:** Màn kịch tai nghe bị lộ trước cả phòng.

**S22 · aaaaaaa** (3s · L01 sáng · ECU màn hình · N: N01 (tay)) — Mười ngón gõ phím rất "tập trung": thật ra đang gõ "aaaaaaa" vào ô tìm kiếm Chrome.

*Hậu kỳ:* Chữ ghép hậu kỳ. Nhạc nền nín.

**S23 · Ê!** (4s · L01 sáng · MS · N: N02,N01) — Quảng đứng sau lưng Vy, gọi to. Cả phòng đóng băng.

**QUẢNG:** Ê!

*Hậu kỳ:* Cắt mọi âm nền ngay sau chữ "Ê".

**S24 · Vào phòng họp** (5s · L01 sáng · MCU · N: N01,N02) — Vy tháo một bên AirPods. Quảng nhìn nửa giây.

**VY:** Dạ anh?

**QUẢNG:** Vào phòng họp.

**S25 · Như thấy rắn** (3s · L01 sáng · MS · N: N06,N03) — Bảo lùi khỏi vách ngăn như vừa thấy rắn; Mai khuấy trà đá chậm lại.

*Hậu kỳ:* Không thoại, nhịp hài.

**S26 · Một sao** (4s · L01 sáng · OTS qua vai Quảng · N: N02,N01) — Qua vai Quảng: màn hình laptop vẫn "aaaaaaa".

**VY (VO NỘI TÂM):** Màn kịch tai nghe: một sao.

*Hậu kỳ:* Sticker đánh giá ⭐ ghép hậu kỳ.

**S27 · 90% nhưng tan nhanh** (3s · L01 sáng · ECU · N: —) — Cốc gần đầy nhưng đá tan chảy nước quanh đáy.

*Hậu kỳ:* HUD "TINH THẦN 90%↓". Freeze, hiện D4.

**[LỰA CHỌN 4 — Bị bắt quả tang – gỡ thế nào?]** (hiện trên khung cuối, không đếm ngược)
* **4A ("Xin lỗi anh, em đang tập trung", rồi đi)** → `END_BI_CHU_Y`: Bị ghi nhớ thái độ chậm.
* **4B (Vẫn cố hỏi việc gì trước khi nhận)** → `END_QUYET_DINH`: Lộ cái 👍 lúc 23:07.
* **4C (Nhận việc, lén nhờ Khoa và Thảo)** → `END_SINH_TON`: Ván sinh tồn, né được một phần.

### HỆ THỐNG KẾT CỤC

#### END_HON_LOAN · ENDING 1 – Hoàn thành trong hỗn loạn *(Bittersweet Ending — Mệt, cười chua)*
HK05 · 1:02 · Giờ về: **19:02** · Quảng/phiếu đánh giá: "Tốt." – về cùng giờ với Vy · Lớp sự thật: Quảng là Vy của 15 năm sau nếu cứ gật đầu; đồng hồ "0 ngày nghỉ phép". · Chơi lại từ lựa chọn gần nhất.

**S28 · Một hòn đảo** (4s · L01 sáng · CU · N: N01) — Vy ấn AirPods, chọn "Tắt thông báo – 8 tiếng".

**VY (VO NỘI TÂM):** Hôm nay mình là một hòn đảo.

*Hậu kỳ:* Menu ghép hậu kỳ. HUD 80%.

**S29 · 11:30 – tin không ai đọc** (3s · L01 trưa · ECU · N: —) — Góc màn hình: tab group chat có chấm đỏ tắt tiếng.

*Hậu kỳ:* Chữ ghép (chỉ khán giả thấy): Khoa 11:30 "Mẫu slide quý trước ở folder Chung nha em."

**S30 · 13:50 màn hình xanh** (5s · L01 trưa · MS · N: N01) — Laptop đứng hình, quạt rít như sắp cất cánh, màn hình xanh. Vy hai tay ôm đầu.

*Hậu kỳ:* SFX quạt; popup "Đã khôi phục 2/3 file" chèn 1s.

**S31 · Gõ bằng trí nhớ** (4s · L01 trưa · CU tay · N: N01) — Mười ngón gõ như đánh piano, đồng hồ 13:58.

**VY (VO NỘI TÂM):** Nhớ đi, não ơi.

*Hậu kỳ:* Cắt nhanh 3 nhịp trong shot ở hậu kỳ.

**S32 · 14:00 No HDMI** (6s · L02 chiều · MS · N: N02,N01 + 2 khách) — TV báo "No HDMI signal". Vy bê laptop xoay về phía 2 khách, đứng bấm chuyển trang; Quảng thuyết trình.

**QUẢNG:** Như các anh chị thấy, quý này…

*Hậu kỳ:* 2 khách quần chúng, không thoại, mặc vest đen.

**S33 · Tốt** (4s · L02 chiều · MCU · N: N02,N01) — Họp xong, Quảng quay sang Vy.

**QUẢNG:** Tốt.

**VY (VO NỘI TÂM):** Một chữ. Cho năm tiếng.

**S34 · 16:00 nhanh thôi – lượt hai** (6s · L01 chiều · OTS · N: N02,N01) — Quảng vỗ vai Vy qua AirPods. Vy mở miệng, rồi gật.

**QUẢNG:** Khách hỏi thêm bảng so sánh cùng kỳ. Em làm luôn nhé, nhanh thôi.

**S35 · 18:40** (4s · L01 tối · WS · N: N01,N02 (xa)) — Đèn tắt nửa phòng, chỉ còn bàn Vy và bàn Quảng sáng. Cốc trà sữa cạn.

*Hậu kỳ:* HUD "TINH THẦN 0%".

**S36 · 19:02 – Vợ gọi** (6s · L04 đêm · MS · N: N01,N02) — Vy đứng trạm xe buýt. Quảng ra sau ba phút, sơ mi nhàu, nghe điện thoại tên "Vợ". Hai người gật nhau ngượng ngùng.

**QUẢNG:** Anh về liền… Ừ, lại việc gấp.

**S37 · 0 ngày nghỉ phép** (4s · L04 đêm · ECU · N: N02 (tay)) — Quảng tháo đồng hồ xoa cổ tay; mặt sau lóe dưới đèn đường.

*Hậu kỳ:* Chữ khắc ghép hậu kỳ: "Nhân viên của năm – 0 ngày nghỉ phép".

**S38 · 47 tin nhắn** (5s · L04 đêm · MCU · N: N01) — Vy bật lại thông báo: 47 tin ùa về, có tin Khoa 11:30; bình chọn team building đã chốt 23/24, không có tên mình.

**VY:** Ít ra cũng thoát một kèo.

*Hậu kỳ:* Nói khẽ.

**S39 · OUT OF OFFICE** (6s · L04 đêm · MS · N: N01) — Vy kéo vạt sơ mi, lộ chữ "OUT OF OFFICE" trên áo thun. Xe buýt tới.

**PODCAST (OS):** Bước một: ngừng gật đầu trước khi nghe hết câu.

*Hậu kỳ:* Giọng podcast qua tai nghe, lọc EQ.

**S40 · Trừ việc về nhà** (5s · L04 đêm · CU · N: N01) — Vy bước lên xe, nhìn lại tòa nhà còn hai ô đèn sáng.

**VY (VO):** Tôi làm xong mọi việc. Trừ việc về nhà.

*Hậu kỳ:* Thẻ kết: "KẾT – HOÀN THÀNH TRONG HỖN LOẠN · GIỜ VỀ: 19:02" + "Chơi lại từ lựa chọn gần nhất".

#### END_BIET_HOI · ENDING 2 – Học được cách hỏi *(True Ending — Vui, level up)*
HK06 · 1:02 · Giờ về: **17:45** · Quảng/phiếu đánh giá: "Biết hỏi đúng câu. Nên giữ." · Lớp sự thật: Sếp cũng chưa đọc kỹ việc mình giao; slide là của Khoa. · Chơi lại từ lựa chọn gần nhất.

**S41 · Ba câu hỏi** (6s · L02 sáng · MCU · N: N01,N02) — Vy hỏi liền một mạch, ghế xoay kêu cót két.

**VY:** Anh cần mấy trang? Có mẫu không? Deadline chính xác mấy giờ ạ?

**S42 · Lần đầu đọc kỹ** (5s · L02 sáng · CU · N: N02) — Quảng lần đầu đọc kỹ tin 23:04, rồi khựng lại như nghe chính mình.

**QUẢNG:** Bốn số, bốn trang. Mẫu thì… quý trước là Khoa làm.

**S43 · Một công đôi việc** (6s · L02 sáng · MCU · N: N02,N01) — Hai người nhìn nhau qua bàn.

**QUẢNG:** Một rưỡi gửi anh.

**VY:** Số có sẵn trong báo cáo tuần ạ.

**S44 · Hỏi kỹ ghê** (4s · L02 sáng · CU · N: N02) — Quảng nhìn Vy lâu hơn bình thường.

**QUẢNG:** Em hỏi kỹ ghê.

**S45 · Ctrl+S x3** (3s · L01 sáng · ECU · N: N01 (tay)) — Ba lần Ctrl+S, ba hộp thoại "Đã lưu".

*Hậu kỳ:* SFX "phù" x3 như thở phào.

**S46 · Ngón cái qua vách** (4s · L01 sáng · MS · N: N04,N01) — Khoa giơ ngón cái qua vách ngăn; file mẫu hiện trên màn Vy. Cốc trà sữa còn nhiều.

*Hậu kỳ:* Chữ ghép: "Slide_Quy_FINAL_final2.pptx". HUD 60% – "giờ này mà còn 60%".

**S47 · Mang đủ đồ** (5s · L02 chiều · MS · N: N05,N02) — 14:00. TV "No HDMI signal". Thảo lao vào, rút đầu chuyển từ túi tote, cắm – màn hình lên.

**THẢO:** Em hỏi nhiều nhưng em mang đủ đồ ạ!

**S48 · Ghi tên Khoa** (4s · L02 chiều · MS · N: N02,N04) — Quảng nói trước mặt khách; Khoa cuối phòng chớp mắt liên tục.

**QUẢNG:** Số liệu này em Vy với Khoa chuẩn bị.

**S49 · 16:00 hỏi ngược** (6s · L01 chiều · OTS · N: N02,N01) — Quảng vỗ vai. Vy tháo một bên tai nghe.

**QUẢNG:** Bảng so sánh cùng kỳ nhé, nhanh thôi.

**VY:** Mấy trang, mẫu nào, mấy giờ ạ?

**S50 · …Thứ Hai. Mười giờ** (4s · L01 chiều · MCU · N: N02) — Quảng mở miệng, ngậm lại, rồi bật cười.

**QUẢNG:** …Thứ Hai. Mười giờ.

**S51 · Không xin lỗi** (5s · L01 chiều · MS · N: N03,N01) — 17:30. Mai nhìn Vy từ đầu tới chân rồi đưa chìa tủ giấy.

**MAI:** Đứa đầu tiên xin chìa mà không xin lỗi.

**S52 · Tờ đầu tiên** (4s · L01 chiều · CU · N: N01) — Vy nạp giấy. Máy in nhả tờ đầu tiên: không phải báo cáo của cô.

*Hậu kỳ:* Chữ ghép: "Phiếu đánh giá giữa kỳ thử việc – Vy" / "Nhận xét: Biết hỏi đúng câu. Nên giữ."

**S53 · 17:45** (6s · L01 chiều · MS · N: N01) — Vy úp tờ phiếu lên bàn Quảng, gập laptop, đi.

**VY (VO):** "Nhanh thôi" không phải mốc giờ. Là câu chưa ai hỏi.

*Hậu kỳ:* Thẻ kết: "KẾT – HỌC ĐƯỢC CÁCH HỎI · GIỜ VỀ: 17:45" + gợi ý chơi lại.

#### END_TEAM_BUILDING · ENDING 3 – Bị kéo vào team building *(Bittersweet Ending — Vui, ướt)*
HK07 · 1:09 · Giờ về: **17:40 + thứ Bảy** · Quảng/phiếu đánh giá: Khen "thái độ tốt" trước mặt Bảo · Lớp sự thật: Quota 24/24 của Bảo là thật; lời khen có giá. · Chơi lại từ lựa chọn gần nhất.

**S54 · Chiều được không** (7s · L02 sáng · MCU · N: N01,N02) — Vy nói nhẹ nhàng. Quảng nhìn hai giây rồi gật.

**VY:** Sáng em đang deadline khác. Chiều được không ạ?

**QUẢNG:** Ờ. Ba giờ gửi anh.

**S55 · Thái độ tốt** (5s · L01 sáng · MS · N: N02,N06) — Ra khỏi phòng họp, Quảng gặp Bảo, nói vừa đủ to. Mắt Bảo sáng rỡ.

**QUẢNG:** Em mới này thái độ tốt lắm. Biết sắp xếp.

*Hậu kỳ:* Vy ở nền mờ phía sau.

**S56 · Gan ghê** (4s · L03 sáng · MS · N: N03,N01) — 10:15. Vy pha cà phê, lâng lâng. Mai khui hộp bánh.

**MAI:** Dám "chiều được không" với sếp hả? Gan ghê.

*Hậu kỳ:* HUD 70%.

**S57 · Người thái độ tốt** (6s · L03 sáng · MCU · N: N06,N01) — Bảo xuất hiện, dí màn hình 23/24 vào mặt Vy.

**BẢO:** Sếp khen em thái độ tốt. Thái độ tốt thì phải đi team building!

**S58 · Một lượt nói không** (5s · L03 sáng · CU · N: N01) — Vy cứng người, cốc cà phê dừng giữa chừng.

**VY (VO NỘI TÂM):** Một ngày một lượt nói không. Mình xài cho sếp rồi.

**S59 · Ăn lẩu với ban tổ chức** (7s · L03 sáng · MCU · N: N06) — Bảo hạ giọng, thật lòng, trông như cún bị bỏ ở trạm xăng.

**BẢO:** Thiếu một người là HR cắt kinh phí. Năm ngoái anh ăn lẩu với ban tổ chức.

**S60 · 24/24** (3s · L03 sáng · ECU · N: N01 (tay)) — Ngón tay Vy bấm "Có".

*Hậu kỳ:* Chữ ghép: "24/24 ✅". Âm "ting" chiến thắng.

**S61 · Ôm chầm** (4s · L03 sáng · MS · N: N06,N01) — Bảo ôm chầm Vy, cà phê đổ lên sneaker trắng.

*Hậu kỳ:* SFX nước đổ. Cắt thẳng sang mưa.

**S62 · Thứ Bảy** (5s · L05 mưa · WS · N: N06 + 6 đồng nghiệp quần chúng) — Mưa to. Băng rôn rũ một nửa. Bảo áo mưa dán vào người, cầm loa.

**BẢO:** Trò tiếp theo: kéo co gắn kết!

*Hậu kỳ:* Quần chúng mặc áo mưa xanh dương, không ai mặc màu của nhân vật chính.

**S63 · Bảo hiểm du lịch** (4s · L05 mưa · MS · N: N02,N03) — Quảng áo mưa cánh dơi chỉ đạo; Mai dưới lều chìa tờ rơi.

**MAI:** Bảo hiểm du lịch, mua hôm nay hiệu lực liền!

**S64 · Gửi tôi lúc 10:15** (5s · L05 mưa · MS · N: N01) — Vy giữa bãi bùn, không AirPods, tay cầm chai nước suối thay trà sữa.

**VY (VO NỘI TÂM):** Gửi tôi lúc 10:15 thứ Sáu: mày giỏi lắm.

*Hậu kỳ:* HUD "TINH THẦN: 💧".

**S65 · Năm nay đủ người** (4s · L05 mưa · MCU · N: N06,N01) — Kéo co xong, Bảo ướt sũng chạy tới nói nhỏ.

**BẢO:** Cảm ơn em nha. Năm nay đủ người.

**S66 · Bạt sập** (3s · L05 mưa · MS · N: N06,N01) — Mái bạt phía trên võng nước, đổ ụp xuống đầu cả hai.

*Hậu kỳ:* SFX nước ào. Cắt ngay khi nước chạm đầu.

**S67 · Không ăn lẩu một mình** (7s · L05 mưa · CU · N: N01) — Vy ướt từ đầu tới chân, bật cười bất lực.

**VY (VO):** Tôi nguyền rủa cái gật đầu. Nhưng năm nay anh Bảo không ăn lẩu một mình.

*Hậu kỳ:* Thẻ kết: "KẾT – BỊ KÉO VÀO TEAM BUILDING · GIỜ VỀ: 17:40 thứ Sáu… và cả thứ Bảy" + gợi ý chơi lại.

#### END_TON_TRONG · ENDING 4 – Được tôn trọng hơn *(True Ending — Ấm)*
HK08 · 0:56 · Giờ về: **17:31** · Quảng/phiếu đánh giá: Tự nói ra deadline · Lớp sự thật: "Trẻ giờ mong manh" của chị Mai là ghen tị. · Chơi lại từ lựa chọn gần nhất.

**S68 · Deadline rõ hơn** (5s · L02 sáng · MCU · N: N01,N02) — Vy nói nhẹ, tay đặt lên sổ.

**VY:** Anh cho em deadline rõ hơn để em sắp xếp ạ?

**S69 · Một giờ chiều** (4s · L02 sáng · CU · N: N02) — Quảng suy nghĩ thật sự.

**QUẢNG:** …Một giờ chiều. Để anh xem lại.

**S70 · 13:00 – slide quý** (3s · L01 sáng · ECU · N: N01 (tay)) — Vy dán giấy nhớ lên viền laptop, sát sticker "Don't touch my laptop".

*Hậu kỳ:* Chữ giấy nhớ ghép hậu kỳ: "13:00 – slide quý".

**S71 · Xong chưa em** (5s · L01 trưa · OTS · N: N02,N01) — 11:00. Quảng đi ngang. Vy chỉ vào tờ giấy nhớ. Quảng gật, đi tiếp.

**QUẢNG:** Xong chưa em?

**VY:** Một giờ anh ạ.

**S72 · Được hả?** (3s · L01 trưa · CU · N: N01) — Vy nhìn theo lưng sếp.

**VY (VO NỘI TÂM):** Ủa? Được hả?

*Hậu kỳ:* HUD 85%.

**S73 · TV lên hình** (4s · L02 chiều · MS · N: N05) — 14:00. Thảo cắm đầu chuyển, TV lên hình ngay.

*Hậu kỳ:* SFX "tèn".

**S74 · Sếp tự nói deadline** (6s · L01 chiều · OTS · N: N02,N01) — 16:00. Quảng vỗ vai – nhưng câu đầu tiên đã có deadline.

**QUẢNG:** Bảng so sánh cùng kỳ, deadline thứ Hai mười giờ nhé.

*Hậu kỳ:* Vy nhìn sếp như nhìn cún vừa học trò mới.

**S75 · Sao em nói được vậy** (5s · L03 chiều · MS · N: N03,N01) — 17:20. Vy rửa cốc. Mai khuấy trà rất lâu, không nhìn Vy.

**MAI:** Sao em nói chuyện với sếp được vậy?

**S76 · Hỏi giờ** (6s · L03 chiều · MCU · N: N01,N03) — Vy trả lời thật. Mai cười gượng.

**VY:** Em hỏi thôi chị. Hỏi giờ.

**MAI:** Tám năm chị chưa hỏi lần nào.

**S77 · Đừng kể ai** (4s · L03 chiều · CU · N: N03,N01) — Mai dúi cái bánh vào tay Vy.

**MAI:** Đừng kể ai chị hỏi nha.

**S78 · Size L full topping** (5s · L04 chiều vàng · MS · N: N01 + người bán quần chúng) — 17:31. Xe trà sữa bên kia đường.

**VY:** Một ly size L, full topping. Hôm nay em có deadline rõ.

*Hậu kỳ:* Người bán ngơ ngác, không thoại.

**S79 · Nâng cúp** (6s · L04 chiều vàng · MS góc thấp · N: N01) — Vy giơ ly size L trước tòa nhà như nâng cúp.

**VY (VO):** Ranh giới không cần hét. Chỉ cần tờ giấy nhớ và một con số.

*Hậu kỳ:* HUD 100% – lần đầu đầy vào cuối ngày. Thẻ kết: "KẾT – ĐƯỢC TÔN TRỌNG HƠN · GIỜ VỀ: 17:31".

#### END_MANG_TIENG · ENDING 5 – Bị mang tiếng *(Bad Ending — Bittersweet)*
HK09 · 1:00 · Giờ về: **Chưa về** · Quảng/phiếu đánh giá: "Thái độ: hơi khó bảo." · Lớp sự thật: Linh và Hùng đã nghỉ; Vy là người thứ ba mở file nghỉ việc. · Chơi lại từ lựa chọn gần nhất.

**S80 · Overload nhẹ** (6s · L02 sáng · MCU · N: N01,N02) — Vy cười cảm ơn, rồi nói thêm.

**VY:** Dạ em cảm ơn anh. Mà dạo này em hơi overload nhẹ ạ.

**S81 · Mới 17 ngày** (4s · L02 sáng · CU · N: N02) — Quảng nhíu mày.

**QUẢNG:** Overload… quá tải? Mới mười bảy ngày mà?

**S82 · Mai ở cửa** (5s · L02 sáng · MS · N: N03) — Cửa phòng họp mở, Mai bưng trà đá, khựng lại – nghe trọn. Đặt ly xuống, đi ra.

*Hậu kỳ:* Không thoại. Tiếng ly chạm bàn rõ.

**S83 · Ừ** (3s · L02 sáng · MCU · N: N02) — Giọng Quảng lạnh đi một độ.

**QUẢNG:** Ừ. Thôi em làm đi.

**S84 · Hội Ăn Trưa** (5s · L03 trưa · CU · N: N01) — 12:05. Vy hâm cơm, điện thoại rung.

*Hậu kỳ:* Chữ ghép: Mai: "Nhỏ mới hơi khó bảo ha 😅" → 3s sau "Chị Mai đã thu hồi một tin nhắn". HUD 40%.

**S85 · Ăn bánh không** (6s · L03 trưa · MS · N: N03,N01) — Mai đứng ở máy pha cà phê cách 2 mét. Lò vi sóng kêu "ting". Mai cười rất tự nhiên.

**MAI:** Ăn bánh không em?

**S86 · Bánh ngon** (4s · L03 trưa · CU · N: N01) — Vy cắn bánh.

**VY (VO NỘI TÂM):** Bánh ngon. Đó mới là phần tệ nhất.

**S87 · Không vỗ vai** (3s · L01 chiều · ECU · N: —) — Tin Quảng 15:10 không có câu chào.

*Hậu kỳ:* Chữ ghép: "Làm thêm cái này." + thẻ: "16:00 – Sếp không vỗ vai. Đáng sợ hơn."

**S88 · Phiếu đánh giá… ơ** (5s · L01 chiều · MS · N: N05) — 17:29. Thảo cuối cùng xin được chìa, nạp giấy; máy nhả tờ đầu, em đọc to theo thói quen.

**THẢO:** Phiếu đánh giá thử việc… ơ.

*Hậu kỳ:* Thảo đưa tờ giấy cho Vy rồi lủi đi.

**S89 · Hơi khó bảo** (4s · L01 chiều · ECU · N: —) — Ô nhận xét trên phiếu.

*Hậu kỳ:* Chữ ghép: "Làm được việc. Thái độ: hơi khó bảo."

**S90 · Người thứ ba** (5s · L01 chiều · CU · N: N01) — Vy mở ổ chung, gõ "nghỉ việc", mở "Mau_Don_Xin_Nghi_Viec.docx".

*Hậu kỳ:* Chữ ghép lịch sử phiên bản: "Hùng – 2 tháng trước" / "Linh – 5 tháng trước".

**S91 · Sticker của Linh** (3s · L01 chiều · ECU · N: —) — Sticker "Don't touch my laptop" bong mép, keo ngả vàng.

*Hậu kỳ:* Không thoại – Vy hiểu ai đã dán.

**S92 · 17:34** (7s · L01 chiều · OTS · N: N02,N01) — Quảng đi ngang, dừng sau lưng, thấy file và tờ phiếu. Anh mở miệng định nói, rồi đi tiếp.

**VY (VO):** Tôi chưa gõ chữ nào. Nhưng tôi là người thứ ba mở file này năm nay.

*Hậu kỳ:* Thẻ kết: "KẾT – BỊ MANG TIẾNG · GIỜ VỀ: chưa về" + gợi ý chơi lại.

#### END_DONG_MINH · ENDING 6 – Tìm được đồng minh *(True Ending — Ấm)*
HK10 · 0:59 · Giờ về: **17:30** · Quảng/phiếu đánh giá: Lùi lại cho Khoa trình bày · Lớp sự thật: Slide 4 năm là của Khoa; Khoa vẽ ria mép. · Chơi lại từ lựa chọn gần nhất.

**S93 · Xin Khoa** (5s · L02 sáng · MCU · N: N01,N02) — Vy gật nhận việc rồi nói thêm.

**VY:** Em làm ạ. Nhưng cho em xin anh Khoa hỗ trợ được không?

**S94 · Khoa đang ôm việc** (4s · L02 sáng · CU · N: N02) — Quảng ngần ngừ.

**QUẢNG:** Khoa đang ôm việc rồi. Còn cái TV…

**S95 · Em làm cùng được** (5s · L02 sáng · MS · N: N04) — Khoa đứng dậy sau TV, tay còn cầm cuộn dây HDMI.

**KHOA:** Em làm cùng được ạ.

**S96 · Lần đầu** (3s · L02 sáng · CU · N: N02) — Quảng nhìn Khoa như lần đầu nghe Khoa tự nhận việc.

*Hậu kỳ:* Không thoại. Đúng là lần đầu thật.

**S97 · Bốn năm nay** (6s · L01 sáng · MCU · N: N04,N01) — Ra khỏi phòng họp, Khoa nói khẽ, gửi file.

**KHOA:** Mẫu quý trước anh làm. Bốn năm nay đều anh làm.

*Hậu kỳ:* Chữ ghép: "Slide_Quy_FINAL_final2.pptx".

**S98 · Hai màn hình** (4s · L01 sáng · MS · N: N01,N04) — 9:40. Hai màn hình cạnh nhau, một người gõ số, một người kéo biểu đồ. Cốc trà sữa đứng cạnh cốc cà phê đen của Khoa.

*Hậu kỳ:* HUD 75%.

**S99 · Ai vẽ ria** (3s · L01 trưa · MS · N: N01,N04) — 12:10. Hai người ăn trưa tại bàn, dưới poster ria mép. Vy chỉ lên.

**VY:** Anh biết ai vẽ không?

**S100 · Lần thứ một trăm** (6s · L01 trưa · CU · N: N04) — Khoa liếc cây bút dạ đen trên túi áo.

**KHOA:** Năm thứ hai. Hôm anh "ok ạ" lần thứ một trăm.

**S101 · Anh Khoa trình bày** (5s · L02 chiều · MS · N: N02,N01) — 14:00. TV lên hình ngay (Khoa sửa từ sáng). Quảng định mở lời; Vy nói trước.

**VY:** Phần này anh Khoa làm, anh Khoa trình bày luôn nha anh?

**S102 · Ba phút không vấp** (4s · L02 chiều · MS · N: N04 + 2 khách) — Khoa đứng trình bày; hai khách gật, hỏi lại đều hỏi Khoa.

**KHOA:** Quý này doanh thu tăng mười hai phần trăm.

*Hậu kỳ:* Quảng lùi ra ngoài khung.

**S103 · Ghi vào group** (5s · L01 chiều · OTS · N: N04,N02) — 16:00. Quảng giơ tay định vỗ vai Vy; Khoa xoay ghế ra chặn trước.

**KHOA:** Anh giao gì cứ ghi vào group, tụi em chia.

**S104 · Thứ Hai** (3s · L01 chiều · ECU · N: —) — Quảng hạ tay, gõ vào group.

*Hậu kỳ:* Chữ ghép: "Bảng so sánh cùng kỳ – thứ Hai."

**S105 · Cùng team** (6s · L01 chiều (cửa thang máy) · MS · N: N01,N04) — 17:30. Hai người đứng chờ thang máy, không ai nói gì. Im lặng dễ chịu.

**VY (VO):** Văn phòng cũng không đến nỗi… nếu có người cùng team.

*Hậu kỳ:* Thẻ kết: "KẾT – TÌM ĐƯỢC ĐỒNG MINH · GIỜ VỀ: 17:30" + gợi ý chơi lại.

#### END_SINH_TON · ENDING 7 – Né thành công một phần *(Bittersweet Ending — Vui, sinh tồn)*
HK11 · 1:00 · Giờ về: **18:00** · Quảng/phiếu đánh giá: "Ừ." · Lớp sự thật: Thảo hỏi nhiều vì để ý; người im lặng nhất cứu nhiều nhất. · Chơi lại từ lựa chọn gần nhất.

**S106 · Dạ** (5s · L02 sáng · MCU · N: N02,N01) — Quảng giao việc, không vỗ vai. Vy trả lời đúng một chữ.

**QUẢNG:** Slide số liệu quý, khách hai giờ. Một rưỡi gửi anh.

**VY:** Dạ.

**S107 · Nhiệm vụ: sống sót** (3s · L01 sáng · ECU · N: —) — Cốc trà sữa trên bàn.

*Hậu kỳ:* Khung game ghép hậu kỳ: thanh máu = cốc, đếm ngược 13:30, "NHIỆM VỤ: SỐNG SÓT".

**S108 · Đừng nói anh gửi** (4s · L01 sáng · CU · N: N01) — 9:20. Vy nhắn riêng Khoa. File tới ngay.

*Hậu kỳ:* Chữ ghép: Khoa: "Đừng nói anh gửi." + "🔓 MỞ KHÓA: Mẫu slide".

**S109 · Mua chuộc bằng bánh** (5s · L03 sáng · MS · N: N01,N05) — 10:00. Vy dúi cho Thảo cái bánh (của chị Mai), nhờ gõ số liệu.

**THẢO:** Dạ! Mà số lấy ở đâu ạ? Mà sao…

*Hậu kỳ:* Đếm câu hỏi ghép hậu kỳ: 1, 2, 3… 11.

**S110 · Câu hỏi thứ 12** (6s · L03 sáng · MCU · N: N05) — Thảo nghiêng đầu.

**THẢO:** Sao mình không lấy luôn số trong báo cáo tuần ạ? Em thấy trùng mà?

*Hậu kỳ:* Bộ đếm nhảy "12".

**S111 · Cheat code** (4s · L03 sáng · CU · N: N01) — Vy đứng hình.

**VY (VO NỘI TÂM):** Thực tập sinh này là cheat code.

*Hậu kỳ:* "🔓 MỞ KHÓA: Một công đôi việc".

**S112 · Học hỏi ạ** (5s · L01 trưa · MS · N: N03,N01) — 11:30. Mai liếc hai đứa.

**MAI:** Rủ nhau làm gì đó?

**VY:** Dạ học hỏi ạ.

*Hậu kỳ:* Thẻ "NÉ THÀNH CÔNG".

**S113 · Đã lưu** (4s · L01 trưa · CU · N: N01) — 13:20. Laptop đứng hình. Vy bình thản: cả ba file đã lưu, 10 giây là khởi động lại xong.

*Hậu kỳ:* HUD 30%.

**S114 · TV lên** (3s · L02 chiều · MS · N: N05) — 14:00. Thảo cắm đầu chuyển, TV lên hình.

**S115 · Ừ.** (4s · L01 chiều · MCU · N: N02) — 14:45. Quảng đi ngang bàn Vy.

**QUẢNG:** Ừ.

*Hậu kỳ:* Không khen, không chê.

**S116 · Thấy trước qua màn hình** (7s · L01 chiều · MS · N: N01,N02) — 16:00. Vy thấy Quảng từ xa qua phản chiếu màn hình, tháo tai nghe trước khi bị vỗ vai.

**QUẢNG:** Bảng so sánh cùng kỳ…

**VY:** Thứ Hai được không anh? Chiều em đối chiếu số với anh Khoa.

**S117 · Thông đồng** (4s · L01 chiều · MS · N: N04,N02) — Quảng nhìn sang Khoa; Khoa gật như đã bàn trước.

**QUẢNG:** …Thứ Hai.

**S118 · Rank C+** (6s · L01 tối · MS · N: N01) — 18:00. Vy gập laptop, đeo AirPods, đứng dậy.

**VY (VO):** Không ai khen. Không ai chê. Ở văn phòng, đó là chiến thắng.

*Hậu kỳ:* Thẻ game: "STAGE CLEAR – Rank: C+" + chữ nhỏ "(30 phút soạn tin cảm ơn Thảo)". Thẻ kết: "KẾT – NÉ THÀNH CÔNG MỘT PHẦN · GIỜ VỀ: 18:00".

#### END_BI_CHU_Y · ENDING 8 – Bị chú ý tiêu cực *(Bad Ending — Buồn nhẹ, tự nhận thức)*
HK12 · 0:55 · Giờ về: **17:30** · Quảng/phiếu đánh giá: "Phản hồi chậm. Cần rèn thêm." · Lớp sự thật: Né không xóa việc, chỉ dời sang tuần sau, nhân đôi. · Chơi lại từ lựa chọn gần nhất.

**S119 · Em đang tập trung** (5s · L01 sáng · MCU · N: N01,N02) — Vy nhét vội AirPods vào túi. Mặt Quảng như vừa ghi nhớ một con số.

**VY:** Xin lỗi anh, em đang tập trung.

**S120 · Giọng đều** (4s · L02 sáng · CU · N: N02) — Quảng giao việc, liếc đồng hồ.

**QUẢNG:** Slide quý. Một rưỡi.

**S121 · Trả lời sau 7 phút** (3s · L01 trưa · ECU · N: —) — 11:50. Tin Quảng "Xong chưa?".

*Hậu kỳ:* Chữ ghép: "Đã xem 11:50 · trả lời 11:57".

**S122 · Trễ 5 phút** (4s · L01 trưa · CU · N: N02) — Quảng nhìn đồng hồ khi file tới.

*Hậu kỳ:* Thẻ: "13:35 – trễ 5 phút".

**S123 · Cả phòng chờ** (6s · L02 chiều · MS · N: N02,N01 + 2 khách) — 14:00. TV "No HDMI signal". Không ai gọi Thảo. Cả phòng chờ Vy xoay laptop.

**QUẢNG (KHẼ):** Lần sau chuẩn bị trước nhé.

**S124 · Cần rèn thêm** (4s · L01 chiều · ECU · N: —) — 16:50. Màn hình máy Quảng (khán giả thấy, Vy không).

*Hậu kỳ:* Chữ ghép: "Phản hồi chậm. Hay đeo tai nghe. Cần rèn thêm." → bấm In → "Máy in hết giấy. Lệnh đang chờ."

**S125 · 17:30 đúng giờ** (3s · L01 chiều · MS · N: N01) — Vy về đúng giờ.

*Hậu kỳ:* Thẻ: "Chiến thắng duy nhất của ngày."

**S126 · Tuần sau** (5s · L01 sáng · MCU · N: N02,N01) — Quảng đặt tập hồ sơ lên bàn Vy.

**QUẢNG:** Em làm thêm cái này để rèn nhé.

*Hậu kỳ:* Thẻ chạy nhanh: "Thứ Hai" → "Thứ Ba: 'Cái này cũng rèn được.'" → "Thứ Tư: 'Ngồi họp cùng anh cho quen.'"

**S127 · Thứ Năm** (3s · L01 sáng · CU · N: N02) — Quảng vỗ vai.

**QUẢNG:** Nhanh thôi.

*Hậu kỳ:* Thẻ: "Thứ Năm".

**S128 · 23:10 thứ Sáu** (5s · L06 đêm · MS · N: N01) — Đèn bàn. Cốc trà sữa chỉ còn đá tan. Điện thoại rung; Vy không mở.

*Hậu kỳ:* HUD 5%.

**S129 · Journal** (4s · L06 đêm · ECU tay · N: N01 (tay)) — Vy viết từng chữ, rồi thêm một dòng nhỏ hơn bên dưới.

*Hậu kỳ:* Chữ ghép: "Ngày hôm đó mình nên gật đầu ngay." / "…Hoặc nên hỏi. Né thì không được gì cả."

**S130 · Gạch** (3s · L06 đêm · ECU tay · N: N01 (tay)) — Vy gạch chữ "gật đầu". Không gạch dòng thứ hai.

**S131 · Đáp án sai** (6s · L06 đêm · CU · N: N01) — Vy tựa ghế, nhìn trần.

**VY (VO):** Tôi chưa biết đáp án đúng. Nhưng đáp án sai là giả vờ không nghe.

*Hậu kỳ:* Thẻ kết: "KẾT – BỊ CHÚ Ý TIÊU CỰC · GIỜ VỀ: 17:30 (việc theo về)" + gợi ý chơi lại.

#### END_QUYET_DINH · ENDING 9 – Quyết định lớn *(Bittersweet Ending — Bittersweet, mở)*
HK13 · 1:07 · Giờ về: **Ngày 27** · Quảng/phiếu đánh giá: Hiểu ra khi bị vỗ vai bằng chính câu của mình · Lớp sự thật: Cái 👍 23:07; Vy là người mới thứ ba. · Chơi lại từ lựa chọn gần nhất.

**S132 · Vẫn hỏi** (5s · L01 sáng · MCU · N: N01,N02) — Vy vẫn ngồi, một bên AirPods còn trong tai.

**VY:** Dạ việc gì ạ anh? Em đang dở báo cáo tuần…

**S133 · Em ok rồi mà** (6s · L01 sáng · CU · N: N02) — Quảng giơ điện thoại trước cả open-space.

**QUẢNG:** Em "ok" trong group từ tối qua rồi mà.

**S134 · 👍 23:07** (4s · L01 sáng · ECU · N: —) — Màn hình: hàng "ok ạ", cuối cùng là 👍 tên Vy.

*Hậu kỳ:* Callback đúng khung S01. Chữ ghép: "Vy · 👍 · 23:07".

**S135 · Nhận việc trong lúc ngủ** (3s · L01 sáng · CU · N: N01) — Vy nhìn trân trân.

**VY (VO NỘI TÂM):** Mình đã nhận việc… trong lúc ngủ.

**S136 · Rồi quen** (6s · L02 sáng · MCU · N: N02) — Cửa phòng họp đóng, Quảng dịu giọng.

**QUẢNG:** Anh cũng "ok" lúc 23:05. Ở đây ai cũng "ok". Rồi quen.

**S137 · Mười lăm năm** (5s · L02 sáng · CU · N: N01,N02) — Vy hỏi; Quảng liếc đồng hồ to, nói như kể thành tích.

**VY:** Anh quen bao lâu rồi ạ?

**QUẢNG:** Mười lăm năm.

*Hậu kỳ:* Vy nghe như nghe một bản án.

**S138 · Rời nhóm?** (4s · L01 chiều · ECU tay · N: N01 (tay)) — 17:30. Ngón tay Vy dừng trên nút "Rời nhóm". Không bấm.

*Hậu kỳ:* Thẻ: "Chưa."

**S139 · Chuỗi đêm** (5s · L06 đêm · ECU · N: —) — Màn hình khóa sáng lúc gần nửa đêm, ba lần liền. Điện thoại bị úp xuống.

*Hậu kỳ:* Chữ ghép: "Ngày 18 · 23:12: Mai họp sớm nha." / "Ngày 24 · 23:40: Em làm giúp anh cái này trước khi về nhé, nhanh thôi." – không còn 👍.

**S140 · CV tab 16** (4s · L03 trưa · CU · N: N01) — Ngày 26, 12:15. Vy sửa CV giờ nghỉ trưa.

*Hậu kỳ:* Chữ ghép: "Kỹ năng: Đọc group chat lúc nửa đêm" → xóa → "Kỹ năng: Biết hỏi deadline."

**S141 · Suỵt** (5s · L03 trưa · MS · N: N05,N01) — Thảo ghé lấy nước, liếc màn hình. Vy đặt ngón tay lên môi.

**THẢO:** Chị làm CV ạ? Sao lại làm CV ạ?

**VY:** Suỵt.

*Hậu kỳ:* Lần đầu Thảo không hỏi thêm.

**S142 · Cà phê đen** (4s · L03 trưa · MS · N: N04,N01) — Khoa lặng lẽ đặt cốc cà phê đen cạnh laptop Vy, rồi đi.

*Hậu kỳ:* Một cái gật đầu không cần 👍.

**S143 · Ngày 27 – 8:47** (5s · L01 sáng · MS · N: N01) — Vy cất AirPods vào hộp, đóng nắp; vắt sơ mi lên ghế – áo thun "OUT OF OFFICE".

*Hậu kỳ:* Cùng khung S02, cốc trà sữa đầy.

**S144 · Có việc gấp** (6s · L01 sáng · OTS · N: N01,N02) — Vy đi tới bàn Quảng, vỗ nhẹ vai anh.

**VY:** Anh ơi, vào phòng họp chút được không ạ? Có việc gấp.

*Hậu kỳ:* Lật vai: cùng câu thoại của S08.

**S145 · 8:49** (5s · L01 sáng · CU · N: N02) — Quảng nhìn hộp AirPods đóng trong tay Vy, liếc đồng hồ: 8:49. Mặt anh hiểu. Cắt đen.

**VY (VO):** Lần này tôi không giả vờ đeo tai nghe.

*Hậu kỳ:* Thẻ kết: "KẾT – QUYẾT ĐỊNH LỚN · GIỜ VỀ: giờ của tôi" + gợi ý chơi lại.

---

### Ghi chú lệch chuẩn
* Đặt tên nhân vật chính là Vy (nữ, 23 tuổi) vì phim quay ngôi thứ 3, nhân vật phải có mặt trên hình; lựa chọn vẫn là hành động của người chơi. Cần duyệt tên/giới tính.
* Gộp mỗi kết thúc (bản mở rộng cũ chia 2 phần, ví dụ KT1A-1/KT1A-2) thành 1 hậu kỳ, vì giữa hai phần không có lựa chọn. Còn 13 HK (giới hạn ≤ 20, dư 7).
* Bỏ đoạn lùi 90 giây giới thiệu cả phòng ở C0; mỗi đồng nghiệp còn 1 shot, 1 câu. Hook mở bằng cái 👍 23:07 (4 giây đầu).
* Cắt các câu thoại dài của bản mở rộng xuống ≤ 2,6 từ/giây; mọi chữ trên màn hình/giấy ghép hậu kỳ (không để model gen chữ).
* Kết team building (HK07): bỏ Thảo và Khoa ở cảnh team building (tối đa 2 nhân vật có tên/khung); giữ Quảng áo mưa và Mai bán bảo hiểm du lịch trong 1 shot.
* Kết đồng minh (HK10): bữa trưa dời từ pantry về bàn làm việc để poster ria mép (ở L01) nằm trong khung.
* Giữ nguyên 3 lựa chọn mỗi nút và 9 kết thúc của bản gốc; nối lựa chọn → kết thúc theo nghĩa câu như bản mở rộng.
* Nhãn TRUE / BAD / Bittersweet của 9 kết do người biên tập gán để tô màu sơ đồ; bản gốc không phân loại.
* Không có cờ: mỗi kết đạt được bằng đúng 1 đường. Khi đưa sang game (`free`) có thể thêm cờ `hoi_ky` (đặt ở 1B, 2B) và `co_dong_minh` (đặt ở 3A, 4C) để nhánh sau tham chiếu.
* Một lượt chơi ~2 phút (dưới mức gợi ý 5 phút) vì người dùng yêu cầu nhịp nhanh, ≤ 20 hậu kỳ.

---

## PHỤ LỤC SẢN XUẤT

### PL1 · Nhân vật
| ID | Tạo hình | Giọng / diễn xuất |
|---|---|---|
| N01 Vy (nhân vật chính – người chơi) | 23 tuổi, 1,60 m, gầy; da hơi thiếu ngủ, quầng thâm nhẹ; tóc đen ngang vai buộc đuôi ngựa thấp, rối. Sơ mi trắng oversize theo quy định, bên trong áo thun xám chữ đen "OUT OF OFFICE"; quần âu đen, sneaker trắng; vòng cao su đen cổ tay trái; AirPods trắng. | Ngoài lịch sự, trong đầu complain bằng meme. Giọng nội tâm khô, deadpan. Ghét xung đột nhưng không chịu bị bắt nạt. Mục tiêu: 17:30 về, không bị gọi tên, không đi team building. |
| N02 Anh Quảng (trưởng phòng) | 38 tuổi, 1,70 m, hơi béo, tóc thưa trán; sơ mi xanh nhạt, cà vạt navy lệch trái; đồng hồ to mặt bạc dây kim loại cổ tay trái. | Giao việc thì cười, deadline thì mặt lạnh. Câu cửa miệng: "Nhanh thôi", "cơ hội để thể hiện". Không ác, chỉ thiếu đồng cảm. |
| N03 Chị Mai (8 năm kinh nghiệm) | 34 tuổi, tóc uốn nâu búi cao, kính gọng đỏ, cardigan be; luôn cầm ly trà đá nhựa, nách kẹp hộp bánh. | Nói nhiều, thích tin độc quyền, hay nói "trẻ giờ mong manh quá". |
| N04 Anh Khoa (cùng team) | 30 tuổi, gầy cao, tóc ngắn gọn, kính gọng đen mảnh, sơ mi kẻ xám; bút dạ đen cắm túi áo. | Trầm, giỏi, bị động. Hay bị sếp gọi khi có việc nặng. |
| N05 Em Thảo (thực tập sinh) | 21 tuổi, mái thưa, kẹp tóc vàng, áo polo công ty xanh lá, thẻ đeo "INTERN"; túi tote đựng đủ thứ (có đầu chuyển HDMI). | Nhiệt tình quá mức, hỏi liên tục. Gọi Vy là "chị". |
| N06 Anh Bảo (phòng bên) | 29 tuổi, áo polo cam, tóc vuốt dựng, luôn giơ điện thoại. | Chuyên rủ team building, sinh nhật, nhậu gắn kết. Cực kỳ sợ bị từ chối. |

Vai phụ không tên: 2 khách vest đen (HK05, HK06, HK10, HK12, không thoại) · người bán trà sữa (HK08, không thoại) · 6 đồng nghiệp áo mưa xanh dương (HK07, không thoại) · giọng podcast ngoài khung (HK05).

### PL2 · Bối cảnh
| Mã | Bối cảnh | Bố cục cố định |
|---|---|---|
| L01 | Văn phòng open-space | Bàn trắng nối dãy, vách ngăn xám thấp, đèn trắng lạnh, cây cảnh giả. Bàn Vy giữa phòng; bàn Khoa bên trái Vy (screen-left), poster ria mép trên tường sau Khoa; Mai ngồi đối diện. Máy in + tủ giấy khóa ở góc trái. Bàn Quảng cuối phòng, sát vách kính phòng họp. Cửa thang máy cuối hành lang bên phải. |
| L02 | Phòng họp nhỏ | Bàn dài gỗ, 6 ghế xoay đen kêu cót két, TV treo đầu bàn báo "No HDMI signal", vách kính mờ nhìn ra L01, lịch giấy trên tường. |
| L03 | Pantry | Máy pha cà phê, lò vi sóng, tủ lạnh nhỏ, hộp bánh, cửa sổ nhỏ. Nơi duy nhất thở được và nơi thị phi. |
| L04 | Vỉa hè trước tòa nhà | Cửa kính sảnh, trạm xe buýt, xe trà sữa bên kia đường. Hai biến thể: chiều vàng (HK08) và đêm đèn đường (HK05). |
| L05 | Khu du lịch sinh thái (mưa) | Bãi cỏ bùn, lều bạt xanh, băng rôn "Gắn kết – Bứt phá – Vươn xa" rũ một nửa. Chỉ HK07. |
| L06 | Phòng trọ của Vy | Giường đơn, bàn học nhỏ, đèn bàn vàng, cửa sổ đêm. Dùng cho shot 23:07 mở đầu và HK12, HK13. |

### PL3 · Đạo cụ (mọi chữ trên đạo cụ ghép hậu kỳ)
| Mã | Đạo cụ | Thiết kế / trạng thái |
|---|---|---|
| P01 | Laptop công ty | Máy cũ, chạy chậm, sticker "Don't touch my laptop" bong mép (của Linh). Luôn 15 tab Chrome, popup "Khôi phục 3 file Excel chưa lưu?". |
| P02 | AirPods | Vũ khí phòng thân số 1. Đeo vào = "đừng nói chuyện với tôi". Sếp vẫn vỗ vai. |
| P03 | Cốc trà sữa = thanh máu | Ly nhựa trong, ống hút to. HUD "Tinh thần %" ghép hậu kỳ mỗi lần cận cốc. Cạn cốc = cạn tinh thần. |
| P04 | Điện thoại / group chat | Group "Phòng KD – Công việc 💼". Mọi chữ trên màn hình ghép hậu kỳ, không gen chữ. |
| P05 | Đồng hồ to của Quảng | Mặt bạc, dây kim loại; mặt sau khắc "Nhân viên của năm – 0 ngày nghỉ phép". |
| P06 | Máy in + phiếu đánh giá | Máy in hết giấy từ 8:40. Lệnh in đầu hàng đợi (16:50) là "Phiếu đánh giá giữa kỳ thử việc" của Vy; câu nhận xét đổi theo nhánh. |
| P07 | Poster ria mép | "Teamwork makes the dream work" trên tường sau bàn Khoa, bị vẽ ria mép bằng bút dạ đen. |
| P08 | Giấy nhớ | Vàng. Trên màn hình Quảng: "17h: nộp HR ĐG thử việc". Ở HK08, Vy dán: "13:00 – slide quý". |
| P09 | TV phòng họp | Luôn báo "No HDMI signal". Ai cắm được dây là một dấu hiệu nhánh. |
| P10 | Áo thun OUT OF OFFICE | Lộ ra ở HK05 và HK13. |
| P11 | Tờ rơi bảo hiểm | "An Tâm Tuổi Trẻ" của chị Mai. |
| P12 | Journal | Sổ bìa đen của Vy (chỉ 3B). |
| P13 | Chìa khóa tủ giấy | Chìa nhỏ có móc nhựa hồng, chị Mai giữ. |

### PL4 · Âm hậu kỳ
* Video khóa không nhạc. Hậu kỳ thêm: ting group chat, ghế xoay cót két, quạt laptop rít, cú vỗ vai phóng đại, "phù" khi Ctrl+S, mưa và bạt sập (HK07), giọng podcast lọc EQ (HK05).

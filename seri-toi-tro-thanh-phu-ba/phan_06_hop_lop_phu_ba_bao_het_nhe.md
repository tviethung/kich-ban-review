# Nếu tôi trở thành phú bà — TẬP 06 · Họp lớp: phú bà bao hết nhé?

> Sinh tự động từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri tôi trở thành phú bà/_nguon/build_phu_ba.py` (cùng nguồn với `06_Tap_06.docx`). Sửa trong `_nguon/tap06.py` rồi chạy lại, không sửa tay file này. Mỗi cảnh là một hậu kỳ; shot list đầy đủ nằm trong từng cảnh.

**Thể loại:** Sitcom tương tác đời thường · live-action 9:16 · cinematic storyteller

**Cơ chế:** 2 điểm chọn × 3 lựa chọn (mỗi lựa chọn +1 vào một trục Kỹ tính / Phóng khoáng / Gần gũi), các nhánh hội tụ ở H1/H2 · kết mùa theo trục cao nhất cả mùa · 15 cảnh (hậu kỳ) / 58 shot / 2 điểm chọn / 6 nhánh / 9 tổ hợp / 3 kết mùa / 466s footage. Một lượt chơi: ngắn nhất 284s, trung vị 284s, dài nhất 284s (chưa tính thời gian chờ chọn); lựa chọn đầu tiên ở giây 42.

**Nối từ tập trước:** Chữ “Tối thứ Sáu”. NG (đầm tím nhạt) vừa đặt túi vải P20 xuống ghế quán, khớp động tác hạ cốc ở khung cuối E05-C13.

### Sơ đồ phân nhánh TẬP 06 · Họp lớp: phú bà bao hết nhé?
```mermaid
flowchart TD
    S01["S01 · C01 · Nhà tài trợ đến rồi"] --> S02["S02 · C02 · Con số trên phiếu"]
    S02 --> CH1{"LỰA CHỌN 1: Ai trả set 6 người?"}
    CH1 -->|"1A · Bữa này mình mời cả bàn · Phóng khoáng +1"| S03["S03 · C03 · Mời cả bàn"]
    S03 --> S06["S06 · C06 · Chuyện muốn nhờ riêng"]
    CH1 -->|"1B · Chia đều như mọi lần · Kỹ tính +1"| S04["S04 · C04 · Chia đều như mọi lần"]
    S04 --> S06
    CH1 -->|"1C · Mình mời tráng miệng, còn lại chia · Gần gũi +1"| S05["S05 · C05 · Mời món ngọt thôi"]
    S05 --> S06
    S06 --> S07["S07 · C07 · Cho mình vay"]
    S07 --> CH2{"LỰA CHỌN 2: Trí hỏi vay tiền?"}
    CH2 -->|"2A · Từ chối nhẹ nhàng nhưng rõ ràng · Kỹ tính +1"| S08["S08 · C08 · Từ chối nhẹ nhàng"]
    S08 --> S11["S11 · C11 · My đến muộn"]
    CH2 -->|"2B · Hỏi rõ Trí đang gặp chuyện gì · Gần gũi +1"| S09["S09 · C09 · Hỏi rõ trước đã"]
    S09 --> S11
    CH2 -->|"2C · Đồng ý, bạn bè mà · Phóng khoáng +1"| S10["S10 · C10 · Đồng ý cho vay"]
    S10 --> S11
    S11 --> S12["S12 · C12 · Mở túi quà"]
    S12 --> CHK{"Kiểm tra: trục cao nhất cả mùa"}
    CHK -->|"Kỹ tính cao nhất"| END_KY_TINH(["ENDING · Phú bà Kỹ tính"])
    CHK -->|"Phóng khoáng cao nhất"| END_PHONG_KHOANG(["ENDING · Phú bà Phóng khoáng"])
    CHK -->|"Gần gũi cao nhất"| END_GAN_GUI(["ENDING · Phú bà Gần gũi"])
```

### Tuyến nhân vật

**NG • Đỗ Bảo Ngọc** — Nữ, 25 tuổi, 163 cm, dáng người cân đối hơi nhỏ, vai mềm, da sáng trung tính, mặt oval, má tròn nhẹ, mắt nâu hạnh nhân, mũi nhỏ, môi hồng tự nhiên; tóc đen dài qua vai 8 cm, ngôi lệch trái, buộc thấp, một nốt ruồi nhỏ dưới mắt trái. Giọng nữ trung sáng, nói nhanh khi phấn khích, dừng nửa nhịp trước câu chốt; tiết kiệm, thông minh, biết lắng nghe. Muốn làm chủ tiền chứ không bị tiền làm chủ. Bí mật hài: vẫn lưu mọi mã giảm giá. Sau thủ tục thừa kế là chủ sở hữu kiêm Chủ tịch công ty TNHH Sơn Lâm. Đồng hồ dây nâu tay trái, không đổi nốt ruồi, tóc hay tỷ lệ mặt.

**TR • Hoàng Quốc Trí** — Nam, 25 tuổi, 175 cm, thân hình trung bình, da ngăm sáng, mặt tròn, tóc đen hơi xoăn, mắt nâu, không râu. Bạn học cũ, thích nói đùa, hơi vô tư, đôi khi kỳ vọng quá mức; không phải phản diện. Giọng nhanh, thân mật. Đang có khó khăn tài chính riêng, chưa kể rõ (để ngỏ sang mùa 2).

**MY • Bùi Khánh My** — Nữ, 25 tuổi, 160 cm, dáng nhỏ, da sáng ấm, mặt tròn, mắt nâu to, tóc nâu đen ngang vai, mái thưa, khuyên bạc nhỏ. Bạn thân cũ, tinh tế, biết đổi chủ đề khi ngượng. Giọng nữ ấm, hoạt bát. Muốn giữ tình bạn không phụ thuộc địa vị; âm thầm chuẩn bị quà kỷ niệm họp lớp nên đến muộn (tập 06).

**Trang phục khóa:** NG: đầm midi tím nhạt, áo khoác trắng, tóc buộc thấp, túi vải P20. TR: polo xanh dương. MY: blouse vàng kem, tóc ngang vai.

**BG08** — Quán ăn họp lớp 6 × 7 m, bàn dài gỗ 1,8 m, ghế gỗ, đèn dây vàng, cây giả phía sau; NG ngồi trái, TR ngồi phải, ghế giữa để trống chờ MY. Bạn cùng lớp khác (quần chúng không tên) ngồi ở đầu bàn xa, mờ hậu cảnh. C01–C10 chỉ NG + TR; C11–C15 chỉ NG + MY.

**H1 (cuối C03/C04/C05 = đầu C06):** Phiếu set P21 đã gấp lại, nằm giữa bàn; chuyện ai trả gì đã chốt (thanh toán cuối buổi, ngoài phim); NG ngồi thẳng, hai tay đặt trên bàn; TR kéo ghế sát lại phía NG.

**H2 (cuối C08/C09/C10 = đầu C11):** TR đã ra ngoài nghe điện thoại, rời khung; ghế TR trống, ly của TR còn trên bàn; NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp; ghế giữa vẫn trống.

**Kết mùa:** Sau C12, chọn 1 trong 3 kết theo tổng điểm 12 lựa chọn cả mùa: trục cao nhất thắng (Kỹ tính → C13, Phóng khoáng → C14, Gần gũi → C15); hòa thì ưu tiên Gần gũi > Phóng khoáng > Kỹ tính.

### S01 · C01 — Nhà tài trợ đến rồi

**Đầu cảnh** (nối từ tập trước): BG08. NG đứng cạnh ghế bên trái, túi vải vừa đặt xuống ghế; TR ngồi bên phải, phiếu set P21 dưới tay TR; ghế giữa trống.

* **Shot 1 · Hook · 4s · WS** · Trong khung: NG + TR. WS, quán họp lớp BG08: NG đứng cạnh ghế bên trái, vừa đặt túi vải P20 xuống ghế; TR bật dậy khỏi ghế bên phải, giơ cao điện thoại có ảnh sảnh biệt thự (overlay hậu kỳ), hú to. Đầu bàn xa vài bạn cũ (quần chúng không tên, mờ, không thoại) quay lại cười.
  **Thoại/VO:** (không thoại) · **Âm:** Ghế rít, đám bạn xa rộ cười.
* **Shot 2 · Hội thoại · 9s · MS → CU** · Trong khung: NG + TR. Góc 1 (MS, 0–6s): TR vẫn đứng, cười lớn, chồm qua bàn đẩy phiếu set P21 về phía NG và nói. Góc 2 (CU, 6–9s): NG vẫn đứng cạnh ghế, cười gượng, mắt liếc xuống con số trên phiếu.
  **Thoại/VO:** TR: “Ảnh sảnh nhà bà nổ nhóm lớp rồi! Nhà tài trợ đây!” · **Âm:** Cười nhẹ, ambience quán.
* **Shot 3 · Phản ứng · 5s · MS** · Trong khung: NG + TR. NG nhấc túi vải P20 khỏi ghế, móc lên lưng ghế rồi ngồi xuống bên trái; TR ngồi lại bên phải, vẫn cười toe. Phiếu set nằm giữa bàn trước mặt NG; ghế giữa trống.
  **Thoại/VO:** (không thoại) · **Âm:** Ghế kéo, ly chạm bàn.

**Cuối cảnh:** NG ngồi trái, TR ngồi lại bên phải; phiếu set nằm giữa bàn trước mặt NG; ghế giữa trống.

### S02 · C02 — Con số trên phiếu

**Đầu cảnh** (= cuối C01): NG ngồi trái, TR ngồi lại bên phải; phiếu set nằm giữa bàn trước mặt NG; ghế giữa trống.

* **Shot 1 · Phản ứng · 7s · CU** · Trong khung: NG. CU phiếu set, overlay hậu kỳ “SET 6 NGƯỜI — 3.600.000 đ” (correct spelling); ngón tay NG lướt theo từng chữ số. NG khép miệng khi VO, diễn bằng mắt.
  **Thoại/VO:** NG VO: “Ba triệu sáu. Một trăm hai mươi bữa cơm tấm.” · **Âm:** Ly muỗng lách cách ở đầu bàn xa.
* **Shot 2 · Hội thoại · 9s · CU → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–5s): NG ngẩng lên khỏi phiếu, nhìn bạn, miệng khép (VO). Góc 2 (MCU, 5–9s): TR cười tươi chờ đợi, hai ngón tay gõ nhịp lên bàn.
  **Thoại/VO:** NG VO: “Tình bạn vô giá. Set sáu người thì có giá.” · **Âm:** Sting.
* **Shot 3 · Phản ứng · 8s · MCU** · Trong khung: NG + TR. NG đặt tay lên phiếu, mắt nhìn TR; TR nghiêng đầu chờ; bạn cũ xa mờ hậu cảnh nâng ly. Giữ hình, nhạc chờ nhẹ.
  **Thoại/VO:** (không thoại) · **Âm:** Đèn dây rè nhẹ, nhạc chờ.

**Cuối cảnh:** Khung chờ chọn 1: tay NG đặt trên phiếu set, mắt nhìn TR.

**[LỰA CHỌN 1: Ai trả set 6 người?]**

* **1A · Bữa này mình mời cả bàn** → S03 (Phóng khoáng +1)
* **1B · Chia đều như mọi lần** → S04 (Kỹ tính +1)
* **1C · Mình mời tráng miệng, còn lại chia** → S05 (Gần gũi +1)

### S03 · C03 — Mời cả bàn

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: tay NG đặt trên phiếu set, mắt nhìn TR.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: NG + TR. Góc 1 (MS, 0–6s): NG nhấc tay khỏi phiếu, hít một hơi, cười và nói với TR. Góc 2 (CU, 6–10s): TR khựng một nhịp, mắt tròn, rồi reo nhỏ, giơ ngón cái.
  **Thoại/VO:** NG: “Bữa này mình mời. Lần sau lại chia nhé.”
TR: “Nhà tài trợ nói là làm nha!” · **Âm:** Bạn cùng bàn xa vỗ tay.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG lén lấy điện thoại P01 dưới mép bàn, tìm mã giảm giá của quán: overlay hậu kỳ “Giảm 10% — hết hạn hôm qua” (correct spelling). NG mím môi, úp điện thoại xuống đùi.
  **Thoại/VO:** (không thoại) · **Âm:** Màn hình chạm tạch, tạch.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–2s): tay NG gấp đôi phiếu set. Góc 2 (MS, 2–5s): NG đặt phiếu đã gấp giữa bàn, vuốt nếp; TR giơ ngón cái cười toe. Góc 3 (MCU, 5–7s): TR bắt đầu kéo ghế về phía NG.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy gấp, ghế rít.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG + TR. TR kéo ghế sát lại phía NG; NG ngồi thẳng, hai tay đặt trên bàn, liếc ghế đang áp sát, miệng khép (VO). Phiếu set đã gấp nằm giữa bàn; bạn cũ xa mờ hậu cảnh.
  **Thoại/VO:** NG VO: “Hào phóng một lần thì được. Thành thông lệ thì không.” · **Âm:** Ghế kẹt, tiếng ồn quán.

**Cuối cảnh:** Phiếu set P21 đã gấp lại, nằm giữa bàn; chuyện ai trả gì đã chốt (thanh toán cuối buổi, ngoài phim); NG ngồi thẳng, hai tay đặt trên bàn; TR kéo ghế sát lại phía NG.

**Hệ quả:** Phóng khoáng +1. Chi một lần cho cả bàn; không mặc định bao các buổi sau.

### S04 · C04 — Chia đều như mọi lần

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: tay NG đặt trên phiếu set, mắt nhìn TR.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: NG + TR. Góc 1 (MS, 0–6s): NG nhấc tay khỏi phiếu, lấy điện thoại P01 ra, mở ứng dụng chia tiền, xoay màn hình về phía TR và nói. Góc 2 (CU, 6–10s): màn hình overlay hậu kỳ “600.000 đ/người” (correct spelling); TR cười trừ, gãi gáy.
  **Thoại/VO:** NG: “Chia như mọi lần nhé. Mình vẫn là Ngọc.”
TR: “Ờ thì… nhà tài trợ nghỉ việc rồi hả?” · **Âm:** Bíp nhẹ.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: NG. CU điện thoại: NG chạm “Gửi yêu cầu”, năm dấu tích hiện lần lượt; hậu cảnh các bạn cũ (không tên, mờ) giật mình nhìn điện thoại của mình.
  **Thoại/VO:** (không thoại) · **Âm:** Ping ping ping liên tục.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–2s): NG úp điện thoại P01 xuống đùi, tay kia gấp đôi phiếu set. Góc 2 (MS, 2–5s): NG đặt phiếu đã gấp giữa bàn, vuốt nếp; TR gật gù. Góc 3 (MCU, 5–7s): TR bắt đầu kéo ghế về phía NG.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy gấp, ghế rít.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG + TR. TR kéo ghế sát lại phía NG, hơi hụt hẫng; NG ngồi thẳng, hai tay đặt trên bàn, miệng khép (VO). Phiếu set đã gấp nằm giữa bàn.
  **Thoại/VO:** NG VO: “Chia đều thì không ai nợ ai. Nhưng có người sẽ nhớ.” · **Âm:** Ghế kẹt, tiếng ồn quán.

**Cuối cảnh:** Phiếu set P21 đã gấp lại, nằm giữa bàn; chuyện ai trả gì đã chốt (thanh toán cuối buổi, ngoài phim); NG ngồi thẳng, hai tay đặt trên bàn; TR kéo ghế sát lại phía NG.

**Hệ quả:** Kỹ tính +1. Giữ ranh giới; người kỳ vọng có thể hụt hẫng.

### S05 · C05 — Mời món ngọt thôi

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: tay NG đặt trên phiếu set, mắt nhìn TR.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: NG + TR. Góc 1 (MS, 0–6s): NG chỉ dòng “Tráng miệng” (correct spelling) trên phiếu và nói. Góc 2 (CU, 6–10s): TR gật gù, vỗ tay nhẹ.
  **Thoại/VO:** NG: “Mình mời món ngọt, còn lại chia nhé.”
TR: “Tráng miệng thôi mà nghe sang hẳn!” · **Âm:** Nhạc vui.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG lướt ngón trỏ dọc dòng tráng miệng rồi xuống các dòng còn lại, môi mấp máy nhẩm tính; ở đầu bàn xa, các bạn cũ (không tên, mờ) gõ muỗng vào ly mừng rỡ.
  **Thoại/VO:** (không thoại) · **Âm:** Muỗng gõ ly leng keng.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–2s): tay NG gấp đôi phiếu set. Góc 2 (MS, 2–5s): NG đặt phiếu đã gấp giữa bàn, vuốt nếp; TR vỗ tay. Góc 3 (MCU, 5–7s): TR bắt đầu kéo ghế về phía NG.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy gấp, ghế rít.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG + TR. TR kéo ghế sát lại phía NG; NG ngồi thẳng, hai tay đặt trên bàn, miệng khép (VO). Phiếu set đã gấp nằm giữa bàn.
  **Thoại/VO:** NG VO: “Mời đúng một món, đủ để vui, chưa đủ để quen.” · **Âm:** Ghế kẹt, tiếng ồn quán.

**Cuối cảnh:** Phiếu set P21 đã gấp lại, nằm giữa bàn; chuyện ai trả gì đã chốt (thanh toán cuối buổi, ngoài phim); NG ngồi thẳng, hai tay đặt trên bàn; TR kéo ghế sát lại phía NG.

**Hệ quả:** Gần gũi +1. Chi trong giới hạn; không khí gần gũi.

### S06 · C06 — Chuyện muốn nhờ riêng

**Đầu cảnh** (= cuối C03/C04/C05 = H1): Phiếu set P21 đã gấp lại, nằm giữa bàn; chuyện ai trả gì đã chốt (thanh toán cuối buổi, ngoài phim); NG ngồi thẳng, hai tay đặt trên bàn; TR kéo ghế sát lại phía NG.

* **Shot 1 · Thiết lập · 8s · WS** · Trong khung: NG + TR. Máy trượt chậm từ đầu bàn xa (bạn cũ không tên, mờ, đang rôm rả) về cặp NG–TR dưới đèn dây vàng; phiếu set đã gấp nằm giữa bàn, ghế giữa trống, TR đã kéo ghế gần NG hơn lúc đầu.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience quán, ly muỗng.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: TR. TR cười phụ họa chậm nửa nhịp theo tiếng cười đầu bàn xa, rồi xoay ly nước P23 trong tay, đá lách cách; nụ cười tắt dần.
  **Thoại/VO:** (không thoại) · **Âm:** Đá lách cách, tiếng cười xa nhỏ dần.
* **Shot 3 · Hội thoại · 11s · MS → CU** · Trong khung: NG + TR. Góc 1 (MS, 0–7s): TR nghiêng người sát về phía NG, liếc ra đầu bàn xa rồi hạ giọng. Góc 2 (CU, 7–11s): NG nhướng mày, hơi lùi người.
  **Thoại/VO:** TR: “À, mình có chuyện muốn nhờ riêng chút.”
NG: “Riêng là riêng cỡ nào?” · **Âm:** Nhạc giảm.
* **Shot 4 · Hội thoại · 8s · MCU** · Trong khung: NG. NG gõ nhẹ ngón tay lên mặt bàn, mắt nhìn TR, miệng khép (VO).
  **Thoại/VO:** NG VO: “Chuyện gì phải nói nhỏ thì thường tốn kém.” · **Âm:** Tiếng ồn quán lùi xa.
* **Shot 5 · Phản ứng · 7s · MCU** · Trong khung: NG + TR. TR hai tay đan trên bàn, mắt nhìn xuống, ngón cái xoay vòng; NG quay hẳn người sang TR, nhìn chờ.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc giảm, hơi thở.

**Cuối cảnh:** TR hai tay đan trên bàn, mắt nhìn xuống; NG quay hẳn sang TR.

### S07 · C07 — Cho mình vay

**Đầu cảnh** (= cuối C06): TR hai tay đan trên bàn, mắt nhìn xuống; NG quay hẳn sang TR.

* **Shot 1 · Phản ứng · 7s · CU** · Trong khung: TR. CU TR: hai tay đan, TR nuốt khan, liếc ly nước rồi lại nhìn xuống bàn, không dám ngẩng.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc chờ, đá tan trong ly.
* **Shot 2 · Hội thoại · 10s · MCU → CU** · Trong khung: NG + TR. Góc 1 (MCU, 0–6s): TR nói nhỏ, không nhìn thẳng NG. Góc 2 (CU, 6–10s): NG chớp mắt một lần, miệng khép (VO), nhìn TR.
  **Thoại/VO:** TR: “Cho mình vay một khoản được không?”
NG VO: “Phiếu set còn có con số. Câu này thì chưa.” · **Âm:** Nhạc chờ.
* **Shot 3 · Phản ứng · 6s · MCU** · Trong khung: NG + TR. Đầu bàn xa chợt rộ tiếng cười như ở nơi khác; NG và TR đều im, ngón tay NG ngừng gõ.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng cười xa, im lặng.
* **Shot 4 · Thiết lập · 10s · MS** · Trong khung: NG + TR. Máy lùi chậm; NG ngồi thẳng, hai tay đặt trên bàn, nhìn TR bình tĩnh; TR ngẩng lên chờ. Ghế giữa trống, phiếu set đã gấp giữa bàn.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc chờ.

**Cuối cảnh:** Khung chờ chọn 2: NG ngồi thẳng, hai tay đặt trên bàn, nhìn TR bình tĩnh; TR chờ.

**[LỰA CHỌN 2: Trí hỏi vay tiền?]**

* **2A · Từ chối nhẹ nhàng nhưng rõ ràng** → S08 (Kỹ tính +1)
* **2B · Hỏi rõ Trí đang gặp chuyện gì** → S09 (Gần gũi +1)
* **2C · Đồng ý, bạn bè mà** → S10 (Phóng khoáng +1)

### S08 · C08 — Từ chối nhẹ nhàng

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG ngồi thẳng, hai tay đặt trên bàn, nhìn TR bình tĩnh; TR chờ.

* **Shot 1 · Hội thoại · 10s · MCU → CU** · Trong khung: NG + TR. Góc 1 (MCU, 0–6s): NG lắc đầu nhẹ, nhìn thẳng TR và nói. Góc 2 (CU, 6–10s): TR gật đầu, gượng cười.
  **Thoại/VO:** NG: “Mình không cho vay được, thông cảm nhé.”
TR: “Ừ… hiểu mà. Mình hỏi thử thôi.” · **Âm:** Nhạc chờ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: TR + NG. TR giữ nụ cười cứng, mắt liếc xuống ly rồi lại ngẩng nhìn NG; NG vẫn giữ ánh nhìn, không né.
  **Thoại/VO:** (không thoại) · **Âm:** Đá lách cách.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–2s): điện thoại trong túi TR rung rồi reo. Góc 2 (MS, 2–5s): TR giật mình, rút điện thoại, ra hiệu xin phép với NG. Góc 3 (MCU, 5–7s): TR đứng dậy, ghế rít, bước ra ngoài khỏi khung bên phải; NG nhìn theo.
  **Thoại/VO:** (không thoại) · **Âm:** Chuông điện thoại.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG. NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp, miệng khép (VO); ghế TR trống, ly của TR còn trên bàn; ghế giữa vẫn trống.
  **Thoại/VO:** NG VO: “Nói không mất ba giây. Phần ngượng thì tính riêng.” · **Âm:** Đá tan, tiếng ồn quán.

**Cuối cảnh:** TR đã ra ngoài nghe điện thoại, rời khung; ghế TR trống, ly của TR còn trên bàn; NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp; ghế giữa vẫn trống.

**Hệ quả:** Kỹ tính +1. Giữ ranh giới; có thể hơi ngượng.

### S09 · C09 — Hỏi rõ trước đã

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG ngồi thẳng, hai tay đặt trên bàn, nhìn TR bình tĩnh; TR chờ.

* **Shot 1 · Hội thoại · 10s · MCU → CU** · Trong khung: NG + TR. Góc 1 (MCU, 0–6s): NG nghiêng người lắng nghe và hỏi. Góc 2 (CU, 6–10s): TR hít vào định kể, mắt vẫn tránh NG.
  **Thoại/VO:** NG: “Có chuyện gì vậy? Kể mình nghe trước đã.”
TR: “Thật ra là… chuyện hơi dài, mình—” · **Âm:** Nhạc chờ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: TR + NG. TR mở miệng tìm chữ, cắn môi, xoay ngón cái; NG chờ trong im lặng, không thúc.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng cười xa, đá tan.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–2s): điện thoại TR reo giữa chừng câu. Góc 2 (MS, 2–5s): TR giơ một ngón tay ra hiệu “lát nói”, mặt đầy tiếc. Góc 3 (MCU, 5–7s): TR đứng dậy, ra ngoài khỏi khung bên phải; NG gật đầu nhìn theo.
  **Thoại/VO:** (không thoại) · **Âm:** Chuông điện thoại.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG. NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp, miệng khép (VO); ghế TR trống, ly của TR còn trên bàn; ghế giữa vẫn trống.
  **Thoại/VO:** NG VO: “Chuyện chưa kể thì chưa biết giá. Chỉ biết là có giá.” · **Âm:** Đá tan, tiếng ồn quán.

**Cuối cảnh:** TR đã ra ngoài nghe điện thoại, rời khung; ghế TR trống, ly của TR còn trên bàn; NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp; ghế giữa vẫn trống.

**Hệ quả:** Gần gũi +1. Chưa có cam kết chuyển tiền; chuyện của TR để ngỏ.

### S10 · C10 — Đồng ý cho vay

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG ngồi thẳng, hai tay đặt trên bàn, nhìn TR bình tĩnh; TR chờ.

* **Shot 1 · Hội thoại · 10s · MCU → CU** · Trong khung: NG + TR. Góc 1 (MCU, 0–6s): NG gật đầu ngay và nói. Góc 2 (CU, 6–10s): TR mừng rỡ, hai tay nắm tay NG lắc lắc.
  **Thoại/VO:** NG: “Được. Mai gửi mình giấy hẹn trả nhé.”
TR: “Cảm ơn bà! Mình nhớ ơn cả đời!” · **Âm:** Nhạc chờ.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: NG + TR. CU hai bàn tay: TR siết tay NG; NG nhìn xuống bàn tay mình, ngón tay hơi cứng, chớp mắt một lần.
  **Thoại/VO:** (không thoại) · **Âm:** Hơi thở, ly chạm bàn.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + TR. Góc 1 (CU, 0–2s): điện thoại TR reo giữa lúc đang nắm tay. Góc 2 (MS, 2–5s): TR buông tay NG, ra hiệu xin phép. Góc 3 (MCU, 5–7s): TR đứng dậy, ra ngoài khỏi khung bên phải; NG rút tay về bàn.
  **Thoại/VO:** (không thoại) · **Âm:** Chuông điện thoại.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG. NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp, miệng khép (VO); ghế TR trống, ly của TR còn trên bàn; ghế giữa vẫn trống.
  **Thoại/VO:** NG VO: “Bạn bè mà. Chỉ là mình chưa hỏi bao nhiêu.” · **Âm:** Đá tan, tiếng ồn quán.

**Cuối cảnh:** TR đã ra ngoài nghe điện thoại, rời khung; ghế TR trống, ly của TR còn trên bàn; NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp; ghế giữa vẫn trống.

**Hệ quả:** Phóng khoáng +1. Chưa chuyển tiền trên hình; số tiền và giấy hẹn chưa rõ.

### S11 · C11 — My đến muộn

**Đầu cảnh** (= cuối C08/C09/C10 = H2): TR đã ra ngoài nghe điện thoại, rời khung; ghế TR trống, ly của TR còn trên bàn; NG ngồi một mình, hai tay đặt cạnh phiếu set đã gấp; ghế giữa vẫn trống.

* **Shot 1 · Thiết lập · 8s · WS** · Trong khung: NG. Máy trượt chậm quanh bàn dài: NG ngồi một mình, hai tay cạnh phiếu set đã gấp; ghế TR trống với ly còn trên bàn; ghế giữa trống; đầu bàn xa bạn cũ (không tên, mờ) vẫn rôm rả.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience quán.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: NG. NG xoay ly nước, liếc đồng hồ dây nâu tay trái rồi nhìn ra cửa quán; chuông gió leng keng ngoài khung.
  **Thoại/VO:** (không thoại) · **Âm:** Chuông gió, đá tan.
* **Shot 3 · Hành động · 7s · WS → MS → MCU** · Trong khung: NG + MY. Góc 1 (WS, 0–2s): MY ôm túi quà kraft P22 (nơ xanh) chạy vào từ trái khung. Góc 2 (MS, 2–5s): MY lách qua sau ghế NG, thở hổn hển, đặt túi quà lên bàn. Góc 3 (MCU, 5–7s): MY kéo ghế giữa ra.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân, giấy sột soạt.
* **Shot 4 · Hội thoại · 11s · MS → CU** · Trong khung: NG + MY. Góc 1 (MS, 0–6s): MY ngồi xuống ghế giữa, thở dốc và nói. Góc 2 (CU, 6–11s): NG nhìn túi quà rồi nhìn MY, ngạc nhiên và hỏi lại.
  **Thoại/VO:** MY: “Xin lỗi tới muộn! Quà kỷ niệm lớp đây!”
NG: “Ủa, hôm nay có quà thật hả?” · **Âm:** Giấy sột soạt.
* **Shot 5 · Phản ứng · 8s · MCU** · Trong khung: NG + MY. MY ngồi cạnh NG, hai tay đẩy túi quà về phía NG, mắt long lanh vẻ bí mật; NG nhìn túi rồi nhìn MY.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy kraft sột soạt.

**Cuối cảnh:** MY ngồi cạnh NG, đẩy túi quà về phía NG.

### S12 · C12 — Mở túi quà

**Đầu cảnh** (= cuối C11): MY ngồi cạnh NG, đẩy túi quà về phía NG.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG + MY. NG hai tay nâng túi quà, lắc nhẹ cạnh tai, không nghe tiếng gì; MY bịt miệng nín cười.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.
* **Shot 2 · Hội thoại · 10s · MS → MCU** · Trong khung: NG + MY. Góc 1 (MS, 0–6s): MY thúc giục; NG gỡ nơ xanh, cuộn gọn rồi nhét vào túi áo khoác trắng. Góc 2 (MCU, 6–10s): NG hé miệng túi nhìn vào, mắt sáng lên; không lộ món đồ nhỏ bên trong.
  **Thoại/VO:** MY: “Mở đi, không có hóa đơn đâu!” · **Âm:** Giấy sột soạt.
* **Shot 3 · Phản ứng · 7s · CU** · Trong khung: NG. CU NG: ánh đèn dây vàng trong mắt, cười không giấu được; ngón tay khẽ chạm món đồ trong túi (không lộ).
  **Thoại/VO:** (không thoại) · **Âm:** Sting nhẹ.
* **Shot 4 · Hội thoại · 9s · MCU → CU** · Trong khung: NG + MY. Góc 1 (MCU, 0–5s): NG nói với MY. Góc 2 (CU, 5–9s): MY nhìn NG đầy ý cười.
  **Thoại/VO:** NG: “Quà miễn phí vẫn làm mình vui nhất.”
MY: “Biết bà mê đồ không dán tem giá.” · **Âm:** Sting.
* **Shot 5 · Phản ứng · 6s · MCU** · Trong khung: NG + MY. NG ôm túi quà vào lòng, quay sang MY; MY cười.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience quán, tiếng cười khẽ.

**Cuối cảnh:** NG ôm túi quà vào lòng, quay sang MY; MY cười.

### KẾT CỤC MÙA 01

#### END_KY_TINH · ENDING – Phú bà Kỹ tính *(kết mùa, theo trục cao nhất)*

**Đầu cảnh** (= cuối C12): NG ôm túi quà vào lòng, quay sang MY; MY cười.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG + MY. NG ôm túi quà, mắt lướt qua bàn: ghế TR trống, ly TR đá đã tan, phiếu set gấp giữa bàn; NG hít một nhịp, MY nhìn theo ánh mắt NG.
  **Thoại/VO:** (không thoại) · **Âm:** Đá tan, ambience quán.
* **Shot 2 · Hội thoại · 8s · MS → CU** · Trong khung: NG + MY. Góc 1 (MS, 0–5s): NG đặt túi quà xuống bàn, mở điện thoại P01 tạo nhóm “QUỸ LỚP” (correct spelling, overlay hậu kỳ) và nói. Góc 2 (CU, 5–8s): NG đưa màn hình cho MY xem; MY bật cười, gật đầu.
  **Thoại/VO:** NG: “Lập quỹ lớp đi. Ai cũng góp, mình giữ sổ.”
MY: “Bà thủ quỹ trời sinh!” · **Âm:** Ting.
* **Shot 3 · Kết · 13s · MCU → MS** · Trong khung: NG + MY. Góc 1 (MCU, 0–6s): ngón tay MY chạm màn hình điện thoại NG đang cầm, thêm thành viên vào nhóm; NG miệng khép (VO), mắt cười. Góc 2 (MS, 6–13s): NG và MY chụm đầu nhìn điện thoại; ghế TR trống phía sau. Overlay hậu kỳ “Phú bà Kỹ tính” + móc mùa 2.
  **Thoại/VO:** NG VO: “Sổ sách rõ ràng, để tình bạn khỏi phải đòi nhau.” · **Âm:** Ting, nhạc kết.

**Cuối cảnh:** Khung kết mùa: NG và MY chụm đầu nhìn điện thoại; ghế TR trống phía sau. Overlay “Phú bà Kỹ tính” + móc mùa 2.

#### END_PHONG_KHOANG · ENDING – Phú bà Phóng khoáng *(kết mùa, theo trục cao nhất)*

**Đầu cảnh** (= cuối C12): NG ôm túi quà vào lòng, quay sang MY; MY cười.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG + MY. NG ôm túi quà, mắt lướt qua bàn: ghế TR trống, ly TR đá đã tan; NG mỉm cười thoải mái, MY nhìn theo.
  **Thoại/VO:** (không thoại) · **Âm:** Đá tan, ambience quán.
* **Shot 2 · Hội thoại · 8s · MS → CU** · Trong khung: NG + MY. Góc 1 (MS, 0–5s): NG đặt túi quà xuống, nâng ly nước P23 của mình và nói. Góc 2 (CU, 5–8s): MY nhướng mày bật cười, cầm ly lên.
  **Thoại/VO:** NG: “Họp lớp sau ở nhà mình. Đèn ai nấy tắt!”
MY: “Tắt đèn nhé, nhớ đó!” · **Âm:** Ly nhấc lên.
* **Shot 3 · Kết · 13s · MCU → MS** · Trong khung: NG + MY. Góc 1 (MCU, 0–6s): hai ly chạm nhau, nước sóng sánh, NG miệng khép (VO), mắt cười. Góc 2 (MS, 6–13s): hai ly vẫn chạm nhau giữa NG và MY, nước lắng lại; ghế TR trống phía sau. Overlay hậu kỳ “Phú bà Phóng khoáng” + móc mùa 2.
  **Thoại/VO:** NG VO: “Mời cả nhà thì mời, nhưng công tắc đèn là của tôi.” · **Âm:** Ly chạm, nhạc kết.

**Cuối cảnh:** Khung kết mùa: hai ly chạm nhau giữa NG và MY; ghế TR trống phía sau. Overlay “Phú bà Phóng khoáng” + móc mùa 2.

#### END_GAN_GUI · ENDING – Phú bà Gần gũi *(kết mùa, theo trục cao nhất)*

**Đầu cảnh** (= cuối C12): NG ôm túi quà vào lòng, quay sang MY; MY cười.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG + MY. NG ôm túi quà, nhìn ghế TR trống và ly TR đá đã tan; MY nghiêng đầu nhìn NG.
  **Thoại/VO:** (không thoại) · **Âm:** Đá tan, ambience quán.
* **Shot 2 · Hội thoại · 8s · MS → CU** · Trong khung: NG + MY. Góc 1 (MS, 0–5s): NG đặt túi quà xuống, choàng vai MY và nói. Góc 2 (CU, 5–8s): MY ngả đầu vào vai NG, cười.
  **Thoại/VO:** NG: “Giàu thì giàu, tụi mình vẫn là tụi mình.”
MY: “Biết rồi, Ngọc của tụi mình.” · **Âm:** Nhạc ấm.
* **Shot 3 · Kết · 13s · MCU → MS** · Trong khung: NG + MY. Góc 1 (MCU, 0–6s): NG miệng khép (VO), mắt nhìn sang ghế trống của TR. Góc 2 (MS, 6–13s): NG choàng vai MY, cùng nhìn ghế trống của TR; ghế TR trống phía sau. Overlay hậu kỳ “Phú bà Gần gũi” + móc mùa 2.
  **Thoại/VO:** NG VO: “Còn một ghế trống. Lần sau, tôi sẽ hỏi cho tới nơi.” · **Âm:** Nhạc kết ấm.

**Cuối cảnh:** Khung kết mùa: NG choàng vai MY, cùng nhìn ghế trống của TR; ghế TR trống phía sau. Overlay “Phú bà Gần gũi” + móc mùa 2.

**Móc nối:** Mùa 2: Trí thật sự cần tiền để làm gì? Ngọc đi du lịch, đi spa, thuê người giúp việc, thử làm từ thiện, và tìm hiểu chuyện của Trí.

---

## PHỤ LỤC SẢN XUẤT

### Đạo cụ

* **P21 • Phiếu đặt set** — Giấy kem kẹp bìa gỗ, overlay “SET 6 NGƯỜI — 3.600.000 đ”, kèm vài dòng món nhỏ trong đó có dòng “Tráng miệng” (correct spelling); giữa bàn từ C01, gấp lại ở H1 và nằm nguyên đến hết tập.
* **P22 • Túi quà họp lớp** — Giấy kraft 15 × 20 cm, nơ xanh; MY mang tới ở C11; món đồ bên trong không lộ.
* **P23 • Ly nước** — 3 ly thủy tinh, nước 2/3, đặt trước chỗ NG, TR và ghế giữa; dùng ở C06, C11, C14.
* **P01 • Điện thoại** — Vỏ xanh bạc hà 15 × 7,2 cm, xước nhẹ; mọi chữ trên màn hình là overlay hậu kỳ, không tạo shot riêng. Dùng lại toàn mùa.
* **P20 • Túi vải canvas** — Màu kem 38 × 40 cm, quai dài, hơi sờn; NG mang suốt mùa; khoác vai trái khi đi, móc lưng ghế hoặc đặt trên ghế khi ngồi.

### Ghi chú lệch chuẩn

* Mọi lựa chọn đều hội tụ (H1/H2); giá trị của lựa chọn nằm ở 3 bộ đếm trục, được đọc ở chữ tóm tắt cuối tập và ở 3 kết mùa (tập 06). Công cụ kiểm tra có thể báo `FAKE?` cho các lựa chọn hội tụ: đó là thông tin, không phải lỗi.
* Nhãn kết (Kỹ tính / Phóng khoáng / Gần gũi) do người viết đặt, không có kết True/Bad.

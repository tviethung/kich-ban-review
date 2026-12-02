# Nếu tôi trở thành phú bà — TẬP 05 · Làm sếp nhưng vẫn săn voucher

> Sinh tự động từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri tôi trở thành phú bà/_nguon/build_phu_ba.py` (cùng nguồn với `05_Tap_05.docx`). Sửa trong `_nguon/tap05.py` rồi chạy lại, không sửa tay file này. Mỗi cảnh là một hậu kỳ; shot list đầy đủ nằm trong từng cảnh.

**Thể loại:** Sitcom tương tác đời thường · live-action 9:16 · cinematic storyteller

**Cơ chế:** 2 điểm chọn × 3 lựa chọn (mỗi lựa chọn +1 vào một trục Kỹ tính / Phóng khoáng / Gần gũi), các nhánh hội tụ ở H1/H2 · 13 cảnh (hậu kỳ) / 52 shot / 2 điểm chọn / 6 nhánh / 9 tổ hợp / 415s footage. Một lượt chơi: ngắn nhất 287s, trung vị 287s, dài nhất 287s (chưa tính thời gian chờ chọn); lựa chọn đầu tiên ở giây 42.

**Nối từ tập trước:** Chữ “Sáng thứ Hai”. NG (vest pastel) ngồi đầu bàn họp BG07, nhìn thẳng camera nửa giây, khớp ánh nhìn camera ở khung cuối E04-C13.

### Sơ đồ phân nhánh TẬP 05 · Làm sếp nhưng vẫn săn voucher
```mermaid
flowchart TD
    S01["S01 · C01 · Hồ sơ chín mươi triệu"] --> S02["S02 · C02 · Máy pha có ra lợi nhuận?"]
    S02 --> CH1{"LỰA CHỌN 1: Máy cà phê 90 triệu?"}
    CH1 -->|"1A · Hỏi nhà cung cấp có mã giảm không · Kỹ tính +1"| S03["S03 · C03 · Hỏi mã giảm giá"]
    S03 --> S06["S06 · C06 · Khảo sát mười hai phiếu"]
    CH1 -->|"1B · Duyệt về nguyên tắc, chọn loại ngon nhất · Phóng khoáng +1"| S04["S04 · C04 · Duyệt nguyên tắc"]
    S04 --> S06
    CH1 -->|"1C · Hỏi anh Quân thường uống cà phê gì · Gần gũi +1"| S05["S05 · C05 · Anh Quân uống gì?"]
    S05 --> S06
    S06 --> S07["S07 · C07 · Mua máy hay niềm vui"]
    S07 --> CH2{"LỰA CHỌN 2: Mua máy hay mua niềm vui?"}
    CH2 -->|"2A · Ưu tiên cà phê ngon, dùng bền · Phóng khoáng +1"| S08["S08 · C08 · Ưu tiên ngon bền"]
    S08 --> S11["S11 · C11 · Quân ra khỏi phòng"]
    CH2 -->|"2B · Đợi đủ 80 người trả lời rồi quyết · Gần gũi +1"| S09["S09 · C09 · Đợi đủ tám mươi"]
    S09 --> S11
    CH2 -->|"2C · Thử một tầng trước, ổn thì mở rộng · Kỹ tính +1"| S10["S10 · C10 · Thử một tầng"]
    S10 --> S11
    S11 --> S12["S12 · C12 · Mã mười hai nghìn"]
    S12 --> END_TAP05(["KẾT TẬP 05 · Duyệt thương vụ"])
```

### Tuyến nhân vật

**NG • Đỗ Bảo Ngọc** — Nữ, 25 tuổi, 163 cm, dáng người cân đối hơi nhỏ, vai mềm, da sáng trung tính, mặt oval, má tròn nhẹ, mắt nâu hạnh nhân, mũi nhỏ, môi hồng tự nhiên; tóc đen dài qua vai 8 cm, ngôi lệch trái, buộc thấp, một nốt ruồi nhỏ dưới mắt trái. Giọng nữ trung sáng, nói nhanh khi phấn khích, dừng nửa nhịp trước câu chốt; tiết kiệm, thông minh, biết lắng nghe. Muốn làm chủ tiền chứ không bị tiền làm chủ. Bí mật hài: vẫn lưu mọi mã giảm giá. Sau thủ tục thừa kế là chủ sở hữu kiêm Chủ tịch công ty TNHH Sơn Lâm. Đồng hồ dây nâu tay trái, không đổi nốt ruồi, tóc hay tỷ lệ mặt.

**QU • Đặng Minh Quân** — Nam, 40 tuổi, 176 cm, thân hình vừa, da trung tính, mặt góc cạnh, tóc đen ngắn rẽ trái, kính đen gọng mảnh. Quản lý công ty TNHH Sơn Lâm, nghiêm túc, ban đầu chưa quen cách hỏi của Ngọc. Giọng nam rõ, tốc độ vừa. Muốn ngân sách được phê duyệt đúng quy trình; thích cà phê pha phin (lộ ra ở tập 05).

**TH • Lê Đức Thành** — Nam, 29 tuổi, 180 cm, thân hình gọn, vai thẳng, da ngăm nhẹ, mặt dài, mắt nâu, lông mày thẳng, tóc đen ngắn rẽ phải, không râu. Trợ lý riêng của ông Lâm Bảo Sơn, được giữ lại theo di chúc; chuyên nghiệp, quan sát sắc bén, phản ứng hài bằng ánh mắt và khoảng dừng. Giọng nam trung trầm. Muốn có môi trường làm việc ổn định; bí mật: cũng mê săn sale, có một kệ mì riêng trong kho (lộ ra ở tập 04). Đồng hồ kim loại tay trái, luôn lịch sự.

**Trang phục khóa:** NG: vest xanh pastel, áo trắng, quần đồng bộ, tóc buộc thấp. QU: vest xám than, kính gọng đen. TH: sơ mi trắng (chỉ là giọng ngoài hình ở C12–C13).

**BG07** — Phòng họp công ty TNHH Sơn Lâm, 6 × 9 m, bàn gỗ 3 × 1,2 m, ghế xám, màn hình sau QU, kính mờ trái, cửa phải. Ánh sáng 4500K; NG ngồi đầu bàn phía trái khung, QU phía phải. Trong khung chỉ NG + QU.

**H1 (cuối C03/C04/C05 = đầu C06):** NG đặt bút nằm ngang trên hồ sơ (chưa ký), gập hồ sơ P17; QU xoay laptop P18, bấm mở slide khảo sát lên màn hình sau lưng.

**H2 (cuối C08/C09/C10 = đầu C11):** QU gập laptop, ôm hồ sơ đứng dậy; NG vẫn ngồi đầu bàn, cốc giấy P19 trước mặt, điện thoại úp bên phải.

### S01 · C01 — Hồ sơ chín mươi triệu

**Đầu cảnh** (nối từ tập trước): BG07. NG ngồi đầu bàn phía trái khung, nhìn thẳng camera; QU ngồi phải, hồ sơ P17 dưới tay QU.

* **Shot 1 · Hook · 5s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–2s): BG07, NG ngồi đầu bàn phía trái khung, nhìn thẳng camera nửa giây rồi quay sang QU ngồi phải. Góc 2 (CU, 2–5s): bàn tay QU đặt hồ sơ P17 bìa xanh navy lên mặt bàn và bắt đầu đẩy; QU nói không đổi nét mặt.
  **Thoại/VO:** QU: “Chín mươi triệu, cô duyệt giúp em.” · **Âm:** Tiếng giấy trượt, điều hòa.
* **Shot 2 · Thiết lập · 8s · WS** · Trong khung: NG + QU. Một góc WS, máy đẩy vào rất chậm: hồ sơ P17 trượt hết mặt bàn gỗ rồi dừng trước mặt NG; QU rụt tay về đặt lên laptop P18; cốc giấy P19 và điện thoại P01 úp ở bên phải NG. NG khép miệng (VO), diễn bằng ánh mắt, đồng hồ dây nâu tay trái đặt cạnh hồ sơ; bút bi đen nằm cạnh hồ sơ.
  **Thoại/VO:** NG VO: “Hôm nay mình là người duyệt chi.” · **Âm:** Giấy trượt rồi dừng, tiếng quạt điều hòa.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + QU. Một góc MS giữ nguyên trục: NG lật bìa hồ sơ sang trang giá, overlay “90.000.000 đ” (correct spelling); mắt NG mở to nửa phần. QU ngồi phải, tay vẫn đặt trên laptop P18, mặt nghiêm túc đợi. Cốc giấy P19 và điện thoại úp ở bên phải NG.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy lật, nhịp dừng.

**Cuối cảnh:** Hồ sơ dừng trước mặt NG, mở ở trang giá, bút bi đen nằm cạnh hồ sơ; QU ngồi phải, tay đặt trên laptop P18; cốc giấy P19 và điện thoại úp ở bên phải NG.

### S02 · C02 — Máy pha có ra lợi nhuận?

**Đầu cảnh** (= cuối C01): Hồ sơ dừng trước mặt NG, mở ở trang giá, bút bi đen nằm cạnh hồ sơ; QU ngồi phải, tay đặt trên laptop P18; cốc giấy P19 và điện thoại úp ở bên phải NG.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): QU chồm nhẹ chỉ vào dòng giá trong hồ sơ P17, giảng giải. Góc 2 (CU, 5–9s): NG nhìn dòng giá, ngón trỏ tay trái gõ lên mép bàn như đang đếm; NG khép miệng (VO), diễn bằng ánh mắt.
  **Thoại/VO:** QU: “Máy nhập khẩu, bảo hành năm năm.” NG VO: “Chín mươi triệu. Hơn hai nghìn bữa cơm trưa.” · **Âm:** Ngón tay gõ gỗ theo nhịp đếm.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. Một góc MCU: tay phải NG trượt về phía điện thoại úp bên phải theo thói quen, chạm mép điện thoại rồi khựng, rút về; tay phải cầm bút bi đen cạnh hồ sơ lên. Mặt NG vẫn tỉnh bơ.
  **Thoại/VO:** (không thoại) · **Âm:** Nhựa chạm gỗ, một nhịp dừng.
* **Shot 3 · Hội thoại · 8s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–4s): NG hỏi; QU chớp mắt, mở miệng định trả lời rồi thôi, đẩy kính. Góc 2 (CU, 4–8s): ngòi bút NG dừng ngay trên dòng ký, chưa chạm giấy; QU mờ hậu cảnh bên phải.
  **Thoại/VO:** NG: “Máy pha cà phê có pha ra lợi nhuận không?” · **Âm:** Sting hài.

**Cuối cảnh:** Khung chờ chọn 1: ngòi bút NG dừng trên dòng ký, chưa chạm giấy.

**[LỰA CHỌN 1: Máy cà phê 90 triệu?]**

* **1A · Hỏi nhà cung cấp có mã giảm không** → S03 (Kỹ tính +1)
* **1B · Duyệt về nguyên tắc, chọn loại ngon nhất** → S04 (Phóng khoáng +1)
* **1C · Hỏi anh Quân thường uống cà phê gì** → S05 (Gần gũi +1)

### S03 · C03 — Hỏi mã giảm giá

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: ngòi bút NG dừng trên dòng ký, chưa chạm giấy.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): bút NG còn lơ lửng trên dòng ký; NG nghiêng người về QU hỏi nhỏ. Góc 2 (CU, 5–9s): QU lịch sự bối rối, đẩy kính, không biết trả lời thế nào.
  **Thoại/VO:** NG: “Anh Quân, đơn lớn thế này… nhà cung cấp có mã giảm không?” QU: “Dạ… mã giảm giá ạ?” · **Âm:** Điều hòa, tiếng ho khẽ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. Một góc MCU: NG liếc điện thoại úp bên phải, ngón cái đã nhích tới mép máy rồi rút về; NG tự nhắc mình, hít một hơi, ngồi thẳng lại.
  **Thoại/VO:** (không thoại) · **Âm:** Nhựa chạm gỗ, hơi thở.
* **Shot 3 · Hội thoại · 10s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–6s): NG đổi giọng nghiêm túc, tay cầm bút gõ nhẹ lên hồ sơ. Góc 2 (CU, 6–10s): QU gật đầu, gõ ghi chú vào laptop P18.
  **Thoại/VO:** NG: “Có mã… à, so giá ba nhà cung cấp nhé.” QU: “Dạ, em gửi báo giá ba nhà trong hôm nay.” · **Âm:** Bàn phím.
* **Shot 4 · Hành động · 7s · CU → MS → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): bút NG rời dòng ký, chưa ký. Góc 2 (MS, 2–5s): NG gập hồ sơ P17 lại, đặt bút nằm ngang trên bìa. Góc 3 (MS, 5–7s): QU xoay laptop P18, bấm; màn hình sau lưng QU bật slide “Khảo sát: 12/80 người đã trả lời” (correct spelling).
  **Thoại/VO:** (không thoại) · **Âm:** Giấy gập, bút chạm bìa, click.

**Cuối cảnh:** NG đặt bút nằm ngang trên hồ sơ (chưa ký), gập hồ sơ P17; QU xoay laptop P18, bấm mở slide khảo sát lên màn hình sau lưng.

**Hệ quả:** Kỹ tính +1. Chậm phê duyệt.

### S04 · C04 — Duyệt nguyên tắc

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: ngòi bút NG dừng trên dòng ký, chưa chạm giấy.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): bút NG vẫn lơ lửng trên dòng ký; NG hỏi QU. Góc 2 (CU, 5–9s): QU trả lời, tự tin.
  **Thoại/VO:** NG: “Máy này dùng được mấy năm?” QU: “Dạ, khoảng mười năm nếu bảo dưỡng đúng.” · **Âm:** Điều hòa.
* **Shot 2 · Phản ứng · 5s · CU** · Trong khung: NG. Một góc CU: mắt NG nhìn lên trần, môi mấp máy nhẩm tính, ngón tay gõ nhịp lên mép bàn; rồi thở ra, gật rất nhẹ.
  **Thoại/VO:** (không thoại) · **Âm:** Ngón tay gõ gỗ theo nhịp đếm.
* **Shot 3 · Hội thoại · 10s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–6s): NG gật đầu dứt khoát nhưng bút vẫn không chạm giấy; QU cười nhẹ. Góc 2 (CU, 6–10s): mặt NG im, mắt dõi dòng giá; NG khép miệng (VO).
  **Thoại/VO:** NG: “Duyệt nguyên tắc. Chọn loại ngon nhất, nộp đủ hồ sơ.” NG VO: “Mười năm, mỗi ngày hai mươi lăm nghìn.” · **Âm:** Bút chạm bàn.
* **Shot 4 · Hành động · 8s · CU → MS → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): QU cười nhẹ, ghi chú vào laptop P18. Góc 2 (MS, 2–5s): NG gập hồ sơ P17 lại, đặt bút nằm ngang trên bìa, chưa ký. Góc 3 (MS, 5–8s): QU xoay laptop P18, bấm; màn hình sau lưng QU bật slide “Khảo sát: 12/80 người đã trả lời” (correct spelling).
  **Thoại/VO:** (không thoại) · **Âm:** Giấy gập, bút chạm bìa, click.

**Cuối cảnh:** NG đặt bút nằm ngang trên hồ sơ (chưa ký), gập hồ sơ P17; QU xoay laptop P18, bấm mở slide khảo sát lên màn hình sau lưng.

**Hệ quả:** Phóng khoáng +1. Tăng tốc chuẩn bị; chưa cam kết chi.

### S05 · C05 — Anh Quân uống gì?

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: ngòi bút NG dừng trên dòng ký, chưa chạm giấy.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): NG nhấc ngòi bút khỏi dòng ký, quay hẳn người về QU, hỏi tự nhiên. Góc 2 (CU, 5–9s): QU sững, lịch sự bối rối, nhìn xuống laptop P18 như bị hỏi bài.
  **Thoại/VO:** NG: “Trước khi ký… Anh Quân uống gì?” QU: “Dạ… uống gì ạ?” · **Âm:** Điều hòa.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: QU. Một góc CU QU: mắt QU đảo sang cốc giấy kraft của NG rồi trở lại, đang cân nhắc có nên thật thà với sếp mới; đẩy kính.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng nuốt khẽ, nhịp dừng.
* **Shot 3 · Hội thoại · 10s · CU → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–4s): QU nói nhỏ, hơi ngượng. Góc 2 (MS, 4–10s): NG bật cười, ngả người ra ghế, bút đặt hờ lên hồ sơ.
  **Thoại/VO:** QU: “Em… cà phê phin ạ.” NG: “Vậy là anh chưa chắc cần cái máy này nhỉ?” · **Âm:** Tiếng cười nhẹ.
* **Shot 4 · Hành động · 7s · CU → MS → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): QU cười thoải mái, bả vai hạ xuống. Góc 2 (MS, 2–5s): NG gập hồ sơ P17 lại, đặt bút nằm ngang trên bìa, chưa ký. Góc 3 (MS, 5–7s): QU xoay laptop P18, bấm; màn hình sau lưng QU bật slide “Khảo sát: 12/80 người đã trả lời” (correct spelling).
  **Thoại/VO:** (không thoại) · **Âm:** Giấy gập, bút chạm bìa, click.

**Cuối cảnh:** NG đặt bút nằm ngang trên hồ sơ (chưa ký), gập hồ sơ P17; QU xoay laptop P18, bấm mở slide khảo sát lên màn hình sau lưng.

**Hệ quả:** Gần gũi +1. Lộ sở thích cà phê phin của QU; QU thoải mái hơn với sếp mới.

### S06 · C06 — Khảo sát mười hai phiếu

**Đầu cảnh** (= cuối C03/C04/C05 = H1): NG đặt bút nằm ngang trên hồ sơ (chưa ký), gập hồ sơ P17; QU xoay laptop P18, bấm mở slide khảo sát lên màn hình sau lưng.

* **Shot 1 · Thiết lập · 8s · WS** · Trong khung: NG + QU. Một góc WS, máy đẩy chậm từ NG sang màn hình sau lưng QU: slide “Khảo sát: 12/80 người đã trả lời” (correct spelling) với hai cột kết quả; hồ sơ P17 gập, bút nằm ngang trên bìa; cốc giấy P19 và điện thoại úp bên phải NG.
  **Thoại/VO:** (không thoại) · **Âm:** Điều hòa, click nhẹ.
* **Shot 2 · Hội thoại · 11s · MS → CU** · Trong khung: QU + NG. Góc 1 (MS, 0–6s): QU quay ghế nửa vòng, chỉ vào hai cột “Cần ngon” và “Cần nhanh” (correct spelling) trên slide. Góc 2 (CU, 6–11s): NG nhìn con số, môi nhẩm tính.
  **Thoại/VO:** QU: “Em khảo sát nhanh trong phòng, mới mười hai người trả lời.” NG: “Mười hai trên tám mươi. Mới mười lăm phần trăm.” · **Âm:** Click.
* **Shot 3 · Phản ứng · 6s · CU** · Trong khung: NG. Một góc CU: mắt NG chạy qua hai cột; ngón tay chạm lên bìa hồ sơ gập, nhíu mày nhẹ rồi giãn ra.
  **Thoại/VO:** (không thoại) · **Âm:** Ngón tay gõ bìa giấy.
* **Shot 4 · Hội thoại · 9s · MS → CU** · Trong khung: QU + NG. Góc 1 (MS, 0–5s): QU đọc một dòng ý kiến trên slide, giữ mặt nghiêm. Góc 2 (CU, 5–9s): NG khép miệng (VO), môi cong một bên.
  **Thoại/VO:** QU: “Có người ghi: cà phê đừng nhạt hơn lịch họp.” NG VO: “Mười hai khẩu vị, một ngân sách.” · **Âm:** Tiếng cười kìm nén.
* **Shot 5 · Phản ứng · 7s · MCU** · Trong khung: NG. Một góc MCU: NG nhìn slide, rồi hạ mắt xuống cốc giấy kraft P19 của mình trên bàn bên phải.
  **Thoại/VO:** (không thoại) · **Âm:** Điều hòa, ly giấy chạm bàn.

**Cuối cảnh:** NG nhìn slide rồi nhìn xuống cốc giấy kraft của mình.

### S07 · C07 — Mua máy hay niềm vui

**Đầu cảnh** (= cuối C06): NG nhìn slide rồi nhìn xuống cốc giấy kraft của mình.

* **Shot 1 · Phản ứng · 6s · CU** · Trong khung: NG. Một góc CU: NG nhấc cốc giấy kraft P19 khỏi bàn, xoay chậm một vòng trong tay, nhìn nắp đen rồi vết ngón tay in trên thành cốc.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy kraft sột soạt.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: QU + NG. Góc 1 (MS, 0–6s): QU nói một cách tỉnh táo, tay chỉ về hướng pantry ngoài khung. Góc 2 (CU, 6–10s): NG khép miệng (VO), ánh mắt tính nhẩm.
  **Thoại/VO:** QU: “Máy cũ hỏng ba lần, mỗi lần sửa bốn trăm nghìn.” NG VO: “Một triệu hai. Ba mươi bốn bữa trưa.” · **Âm:** Điều hòa.
* **Shot 3 · Phản ứng · 7s · MCU** · Trong khung: NG. Một góc MCU: NG im, ngón cái xoay vòng quanh miệng cốc, nụ cười nửa miệng nhưng mắt vẫn tính toán.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng ngón tay lướt trên giấy kraft.
* **Shot 4 · Hội thoại · 11s · MCU → CU** · Trong khung: NG. Góc 1 (MCU, 0–6s): NG xoay cốc giấy trong tay, cười nhẹ, nhìn sang QU (ngoài khung phải). Góc 2 (CU, 6–11s): NG hai tay ôm cốc giấy, mắt nhìn sang QU (ngoài khung phải), chờ.
  **Thoại/VO:** NG: “Vậy mua máy, hay mua niềm vui đây?” · **Âm:** Nhạc chờ.

**Cuối cảnh:** Khung chờ chọn 2: NG hai tay ôm cốc giấy, mắt nhìn sang QU (ngoài khung phải).

**[LỰA CHỌN 2: Mua máy hay mua niềm vui?]**

* **2A · Ưu tiên cà phê ngon, dùng bền** → S08 (Phóng khoáng +1)
* **2B · Đợi đủ 80 người trả lời rồi quyết** → S09 (Gần gũi +1)
* **2C · Thử một tầng trước, ổn thì mở rộng** → S10 (Kỹ tính +1)

### S08 · C08 — Ưu tiên ngon bền

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG hai tay ôm cốc giấy, mắt nhìn sang QU (ngoài khung phải).

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): NG đặt cốc xuống, nhặt bút trên bìa hồ sơ, chỉ bút vào tiêu chí trên màn hình sau QU. Góc 2 (CU, 5–9s): QU ghi lại vào laptop P18.
  **Thoại/VO:** NG: “Ưu tiên ngon, dễ vệ sinh, dùng bền.” QU: “Dạ. Em ghi ba tiêu chí.” · **Âm:** Bút ghi, bàn phím.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: NG. Một góc CU: NG đặt bút nằm cạnh cốc, ngón tay gõ nhẹ mép cốc, mắt dõi nhanh một con số trong đầu.
  **Thoại/VO:** (không thoại) · **Âm:** Gõ nhẹ lên giấy kraft.
* **Shot 3 · Hội thoại · 9s · MS → CU** · Trong khung: QU + NG. Góc 1 (MS, 0–5s): QU nói, tay vẫn trên bàn phím. Góc 2 (CU, 5–9s): NG gật, cười tỉnh bơ.
  **Thoại/VO:** QU: “Loại ngon thường đắt hơn, cô nhớ cho.” NG: “Nhớ. Uống hằng ngày, đắt một lần thôi.” · **Âm:** Điều hòa.
* **Shot 4 · Hành động · 8s · CU → MS → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): QU gập laptop P18. Góc 2 (MS, 2–5s): QU kéo hồ sơ P17 gập khỏi mặt bàn trước NG; NG kéo cốc P19 về ngay trước mặt, bút nằm cạnh cốc. Góc 3 (MS, 5–8s): QU ôm hồ sơ đứng dậy; laptop gập còn trên bàn, điện thoại úp bên phải NG.
  **Thoại/VO:** (không thoại) · **Âm:** Ghế kéo, giấy ma sát.

**Cuối cảnh:** QU gập laptop, ôm hồ sơ đứng dậy; NG vẫn ngồi đầu bàn, cốc giấy P19 trước mặt, điện thoại úp bên phải.

**Hệ quả:** Phóng khoáng +1. Tăng hài lòng dự kiến; có thể tốn hơn.

### S09 · C09 — Đợi đủ tám mươi

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG hai tay ôm cốc giấy, mắt nhìn sang QU (ngoài khung phải).

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): NG đặt cốc xuống, hướng bàn tay về con số 12/80 trên slide sau QU. Góc 2 (CU, 5–9s): QU gật đầu, ghi chú vào laptop P18.
  **Thoại/VO:** NG: “Đợi đủ tám mươi người rồi mình quyết.” QU: “Dạ, em gia hạn khảo sát thêm một tuần.” · **Âm:** Bàn phím.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: QU. Một góc CU QU: QU nhẹ nhõm, gật chậm, ghi chú; lần đầu mắt QU dịu lại vì được nghe ý kiến nhân viên.
  **Thoại/VO:** (không thoại) · **Âm:** Bàn phím.
* **Shot 3 · Hội thoại · 9s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): NG nhặt bút trên bìa hồ sơ, vẫy nhẹ như dặn dò. Góc 2 (CU, 5–9s): QU ghi lời dặn.
  **Thoại/VO:** NG: “Nhắc nhẹ thôi nhé, đừng kiểu hạn chót.” QU: “Dạ. Em nhắc bằng một tin nhắn thân thiện.” · **Âm:** Bút ghi.
* **Shot 4 · Hành động · 8s · CU → MS → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): QU gập laptop P18. Góc 2 (MS, 2–5s): QU kéo hồ sơ P17 gập khỏi mặt bàn trước NG; NG kéo cốc P19 về ngay trước mặt, bút nằm cạnh cốc. Góc 3 (MS, 5–8s): QU ôm hồ sơ đứng dậy; laptop gập còn trên bàn, điện thoại úp bên phải NG.
  **Thoại/VO:** (không thoại) · **Âm:** Ghế kéo, giấy ma sát.

**Cuối cảnh:** QU gập laptop, ôm hồ sơ đứng dậy; NG vẫn ngồi đầu bàn, cốc giấy P19 trước mặt, điện thoại úp bên phải.

**Hệ quả:** Gần gũi +1. Tăng gắn kết; cần thêm thời gian khảo sát.

### S10 · C10 — Thử một tầng

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG hai tay ôm cốc giấy, mắt nhìn sang QU (ngoài khung phải).

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + QU. Góc 1 (MS, 0–5s): NG đặt cốc xuống, nói dứt khoát. Góc 2 (CU, 5–8s): QU ngẩng lên khỏi laptop P18, hỏi lại.
  **Thoại/VO:** NG: “Thử một tầng trước, hiệu quả rồi mở rộng.” QU: “Tầng nào ạ?” · **Âm:** Điều hòa.
* **Shot 2 · Hành động · 6s · CU → CU → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): NG nhặt bút trên bìa hồ sơ, kéo một tờ giấy nháp nhỏ ra. Góc 2 (CU, 2–4s): NG viết “Thử: tầng 3, 1 tháng” (correct spelling, no gibberish text) lên giấy nháp. Góc 3 (MS, 4–6s): NG đưa tờ giấy sang QU.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng bút.
* **Shot 3 · Hội thoại · 10s · MS → CU** · Trong khung: QU + NG. Góc 1 (MS, 0–6s): QU nhận giấy, đọc, gật. Góc 2 (CU, 6–10s): NG khép miệng (VO), bút xoay nhẹ giữa các ngón.
  **Thoại/VO:** QU: “Tầng ba hai mươi người, đủ để thử.” NG VO: “Thử sai một tầng, rẻ hơn sai cả tòa nhà.” · **Âm:** Giấy sột soạt.
* **Shot 4 · Hành động · 8s · CU → MS → MS** · Trong khung: NG + QU. Góc 1 (CU, 0–2s): QU gập laptop P18, tay kia giữ giấy nháp. Góc 2 (MS, 2–5s): QU kéo hồ sơ P17 gập khỏi mặt bàn trước NG, kẹp giấy nháp vào trong; NG kéo cốc P19 về ngay trước mặt, bút nằm cạnh cốc. Góc 3 (MS, 5–8s): QU ôm hồ sơ đứng dậy; laptop gập còn trên bàn, điện thoại úp bên phải NG.
  **Thoại/VO:** (không thoại) · **Âm:** Ghế kéo, giấy ma sát.

**Cuối cảnh:** QU gập laptop, ôm hồ sơ đứng dậy; NG vẫn ngồi đầu bàn, cốc giấy P19 trước mặt, điện thoại úp bên phải.

**Hệ quả:** Kỹ tính +1. Giới hạn số người dùng ban đầu.

### S11 · C11 — Quân ra khỏi phòng

**Đầu cảnh** (= cuối C08/C09/C10 = H2): QU gập laptop, ôm hồ sơ đứng dậy; NG vẫn ngồi đầu bàn, cốc giấy P19 trước mặt, điện thoại úp bên phải.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: QU + NG. Góc 1 (MS, 0–6s): QU đứng cạnh bàn, ôm hồ sơ, cúi nhẹ chào. Góc 2 (CU, 6–10s): NG ngồi đầu bàn, nhìn lên trả lời.
  **Thoại/VO:** QU: “Em cập nhật phương án để cô duyệt.” NG: “Cảm ơn anh. Không cần gấp, cần đúng.” · **Âm:** Điều hòa.
* **Shot 2 · Hành động · 6s · MS → CU → MS** · Trong khung: QU + NG. Góc 1 (MS, 0–2s): QU với lấy nốt laptop gập ở mép bàn, kẹp cùng hồ sơ. Góc 2 (CU, 2–4s): NG gật. Góc 3 (MS, 4–6s): QU quay người về phía cửa phải.
  **Thoại/VO:** (không thoại) · **Âm:** Laptop nhấc khỏi bàn.
* **Shot 3 · Thiết lập · 8s · WS** · Trong khung: QU + NG. Một góc WS, máy đẩy chậm: QU đi về cửa phải, ra khỏi khung, cửa khép; NG còn lại một mình ở đầu bàn dài trong phòng họp vắng.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân, cửa khép.
* **Shot 4 · Phản ứng · 7s · MCU** · Trong khung: NG. Một góc MCU: NG ngồi im, nhìn cửa, liếc quanh phòng trống; tay phải đặt lên điện thoại úp bên phải, chưa lật.
  **Thoại/VO:** (không thoại) · **Âm:** Quạt điều hòa, im lặng.
* **Shot 5 · Hội thoại · 9s · MCU → CU** · Trong khung: NG. Góc 1 (MCU, 0–4s): NG lật điện thoại lên, màn hình sáng. Góc 2 (CU, 4–9s): NG cầm điện thoại sáng trong tay, khép miệng (VO), mắt cười.
  **Thoại/VO:** NG VO: “Làm sếp phải tỉnh táo cả ngày. Trừ lúc không ai nhìn.” · **Âm:** Điện thoại lật, ting nhẹ.

**Cuối cảnh:** NG một mình ở đầu bàn, điện thoại sáng trên tay.

### S12 · C12 — Mã mười hai nghìn

**Đầu cảnh** (= cuối C11): NG một mình ở đầu bàn, điện thoại sáng trên tay.

* **Shot 1 · Thiết lập · 8s · MCU** · Trong khung: NG. Một góc MCU, máy đẩy chậm từ mặt NG xuống màn hình điện thoại: mã “-12.000đ” đếm ngược 00:40 → 00:33 (overlay hậu kỳ), giống mã đã lỡ ở tập 01, lần này còn nhiều thời gian.
  **Thoại/VO:** (không thoại) · **Âm:** Ting, tiếng đếm ngược nhỏ.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: NG. Một góc CU: NG nhìn chăm chú, đồng hồ overlay 00:32 → 00:27, ngón cái lơ lửng trên nút “Lưu mã” (overlay hậu kỳ).
  **Thoại/VO:** (không thoại) · **Âm:** Nín thở.
* **Shot 3 · Hội thoại · 10s · CU → MCU** · Trong khung: NG. Góc 1 (CU, 0–5s): màn hình điện thoại, đồng hồ overlay 00:26 → 00:21; NG khép miệng (VO). Góc 2 (MCU, 5–10s): NG hơi nghiêng đầu, mắt dõi màn hình.
  **Thoại/VO:** NG VO: “Mười hai nghìn không đổi được thế giới. Nhưng đổi được một bữa sáng.” · **Âm:** Tiếng đếm ngược.
* **Shot 4 · Hội thoại · 9s · CU → CU** · Trong khung: NG. Góc 1 (CU, 0–4s): màn hình điện thoại đồng hồ overlay 00:15 → 00:11; NG vẫn nhìn màn hình, TH nói ngoài hình từ phía cửa. Góc 2 (CU, 4–9s): NG không ngẩng lên, chỉ giơ một ngón tay ra hiệu chờ.
  **Thoại/VO:** TH (ngoài hình): “Cô chủ đang duyệt gì vậy?” NG: “Chờ tôi một giây.” · **Âm:** Ting.
* **Shot 5 · Phản ứng · 5s · CU** · Trong khung: NG. Một góc CU: ngón cái NG bấm nút “Lưu mã” khi đồng hồ overlay còn 00:06; overlay “Đã lưu” (correct spelling).
  **Thoại/VO:** (không thoại) · **Âm:** Ting xác nhận.

**Cuối cảnh:** Ngón cái NG bấm nút “Lưu mã”; overlay “Đã lưu”.

### KẾT CỤC TẬP 05

#### END_TAP05 · KẾT TẬP 05 – Duyệt thương vụ *(kết tập, nối sang tập sau)*

**Đầu cảnh** (= cuối C12): Ngón cái NG bấm nút “Lưu mã”; overlay “Đã lưu”.

* **Shot 1 · Phản ứng · 6s · CU** · Trong khung: NG. Một góc CU: màn hình “Đã lưu” (overlay); NG ngẩng lên chậm, mặt đổi sang nghiêm nghị như vừa ký hợp đồng lớn.
  **Thoại/VO:** (không thoại) · **Âm:** Điều hòa.
* **Shot 2 · Hội thoại · 9s · MCU → MCU** · Trong khung: NG. Góc 1 (MCU, 0–5s): NG giơ điện thoại về phía cửa (TH ngoài khung phải), mặt nghiêm nghị. Góc 2 (MCU, 5–9s): NG giữ nguyên tư thế, mắt không chớp, lắng nghe TH ngoài hình.
  **Thoại/VO:** NG: “Một thương vụ tiết kiệm mười hai nghìn. Duyệt!” TH (ngoài hình): “Dạ… em ghi vào biên bản nhé?” · **Âm:** Sting hài.
* **Shot 3 · Kết · 13s · MCU → MS → MCU** · Trong khung: NG. Góc 1 (MCU, 0–4s): NG hạ tay, đặt điện thoại xuống bàn. Góc 2 (MS, 4–9s): NG nâng cốc giấy P19, uống một ngụm, mắt nhắm nhẹ hài lòng; khép miệng (VO). Góc 3 (MCU, 9–13s): NG hạ cốc xuống bàn, mãn nguyện.
  **Thoại/VO:** NG VO: “Làm sếp, hóa ra là biết chỗ nào cần tiêu, chỗ nào cần lưu.” · **Âm:** Điện thoại đặt xuống bàn, hạ cốc giấy.

**Cuối cảnh:** Khung kết tập: NG đặt điện thoại xuống, nâng cốc giấy uống một ngụm rồi hạ cốc, mãn nguyện.

**Móc nối:** Tập 06 mở bằng NG đặt túi vải xuống ghế quán, khớp động tác hạ cốc ở khung cuối C13.

---

## PHỤ LỤC SẢN XUẤT

### Đạo cụ

* **P17 • Hồ sơ đề xuất** — Bìa xanh navy A4, 3 trang, trang giá “90.000.000 đ” overlay; mở ở C01–C02, gập từ H1.
* **P18 • Laptop** — 14 inch bạc; màn hình bảng so sánh giá giả lập.
* **P19 • Cốc cà phê giấy** — 350 ml, màu kraft, nắp đen; ở bên phải NG từ C01 đến C07, kéo về trước mặt NG từ H2; NG uống ở khung cuối C13.
* **Slide khảo sát** — Chiếu trên màn hình sau QU từ H1: “Khảo sát: 12/80 người đã trả lời” (correct spelling).
* **P01 • Điện thoại** — Vỏ xanh bạc hà 15 × 7,2 cm, xước nhẹ; mọi chữ trên màn hình là overlay hậu kỳ, không tạo shot riêng. Dùng lại toàn mùa.

### Ghi chú lệch chuẩn

* Mọi lựa chọn đều hội tụ (H1/H2); giá trị của lựa chọn nằm ở 3 bộ đếm trục, được đọc ở chữ tóm tắt cuối tập và ở 3 kết mùa (tập 06). Công cụ kiểm tra có thể báo `FAKE?` cho các lựa chọn hội tụ: đó là thông tin, không phải lỗi.
* Nhãn kết (Kỹ tính / Phóng khoáng / Gần gũi) do người viết đặt, không có kết True/Bad.

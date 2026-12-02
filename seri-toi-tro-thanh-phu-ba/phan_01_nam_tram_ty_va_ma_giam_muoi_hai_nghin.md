# Nếu tôi trở thành phú bà — TẬP 01 · Năm trăm tỷ và mã giảm mười hai nghìn

> Sinh tự động từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri tôi trở thành phú bà/_nguon/build_phu_ba.py` (cùng nguồn với `01_Tap_01.docx`). Sửa trong `_nguon/tap01.py` rồi chạy lại, không sửa tay file này. Mỗi cảnh là một hậu kỳ; shot list đầy đủ nằm trong từng cảnh.

**Thể loại:** Sitcom tương tác đời thường · live-action 9:16 · cinematic storyteller

**Cơ chế:** 2 điểm chọn × 3 lựa chọn (mỗi lựa chọn +1 vào một trục Kỹ tính / Phóng khoáng / Gần gũi), các nhánh hội tụ ở H1/H2 · 13 cảnh (hậu kỳ) / 51 shot / 2 điểm chọn / 6 nhánh / 9 tổ hợp / 403s footage. Một lượt chơi: ngắn nhất 279s, trung vị 280s, dài nhất 282s (chưa tính thời gian chờ chọn); lựa chọn đầu tiên ở giây 43.

**Nối từ tập trước:** Mở mùa, không có tập trước. Khung đầu E01-C01 là khung mở của cả chuỗi.

### Sơ đồ phân nhánh TẬP 01 · Năm trăm tỷ và mã giảm mười hai nghìn
```mermaid
flowchart TD
    S01["S01 · C01 · Mã giảm còn mười giây"] --> S02["S02 · C02 · Người thừa kế"]
    S02 --> CH1{"LỰA CHỌN 1: Phản ứng đầu tiên?"}
    CH1 -->|"1A · Hỏi ngay: biệt thự tốn bao tiền điện? · Kỹ tính +1"| S03["S03 · C03 · Hỏi tiền điện"]
    S03 --> S06["S06 · C06 · Ba tuần sau, sảnh lớn"]
    CH1 -->|"1B · Ăn mừng trước, giấy tờ tính sau · Phóng khoáng +1"| S04["S04 · C04 · Ăn mừng sớm"]
    S04 --> S06
    CH1 -->|"1C · Hỏi về ông cụ trước khi hỏi về tiền · Gần gũi +1"| S05["S05 · C05 · Hỏi về ông cụ"]
    S05 --> S06
    S06 --> S07["S07 · C07 · Tối nay dùng gì?"]
    S07 --> CH2{"LỰA CHỌN 2: Ăn mừng thế nào?"}
    CH2 -->|"2A · Ăn mừng bằng bữa tối sang · Phóng khoáng +1"| S08["S08 · C08 · Chọn món sang"]
    S08 --> S11["S11 · C11 · Đếm bóng đèn"]
    CH2 -->|"2B · Rủ Thành tối nay nấu mì ăn cùng · Gần gũi +1"| S09["S09 · C09 · Rủ nấu mì"]
    S09 --> S11
    CH2 -->|"2C · Đặt hạn mức tự thưởng trước đã · Kỹ tính +1"| S10["S10 · C10 · Ngân sách vui chơi"]
    S10 --> S11
    S11 --> S12["S12 · C12 · Một trăm hai mươi bóng"]
    S12 --> END_TAP01(["KẾT TẬP 01 · Tắt điện nhé"])
```

### Tuyến nhân vật

**NG • Đỗ Bảo Ngọc** — Nữ, 25 tuổi, 163 cm, dáng người cân đối hơi nhỏ, vai mềm, da sáng trung tính, mặt oval, má tròn nhẹ, mắt nâu hạnh nhân, mũi nhỏ, môi hồng tự nhiên; tóc đen dài qua vai 8 cm, ngôi lệch trái, buộc thấp, một nốt ruồi nhỏ dưới mắt trái. Giọng nữ trung sáng, nói nhanh khi phấn khích, dừng nửa nhịp trước câu chốt; tiết kiệm, thông minh, biết lắng nghe. Muốn làm chủ tiền chứ không bị tiền làm chủ. Bí mật hài: vẫn lưu mọi mã giảm giá. Sau thủ tục thừa kế là chủ sở hữu kiêm Chủ tịch công ty TNHH Sơn Lâm. Đồng hồ dây nâu tay trái, không đổi nốt ruồi, tóc hay tỷ lệ mặt.

**KH • Phạm Minh Khôi** — Nam, 38 tuổi, 178 cm, vai vừa, dáng thẳng, da trung tính, mặt chữ nhật, mắt nâu, tóc đen rẽ 7/3, kính chữ nhật bạc, cằm sạch. Luật sư thừa kế, điềm đạm, nói chuẩn xác, không hứa hẹn khi thiếu giấy tờ. Giọng nam trầm vừa, chậm. Muốn quy trình minh bạch; thích uống cà phê hòa tan nhưng giấu sau phong thái nghiêm túc.

**TH • Lê Đức Thành** — Nam, 29 tuổi, 180 cm, thân hình gọn, vai thẳng, da ngăm nhẹ, mặt dài, mắt nâu, lông mày thẳng, tóc đen ngắn rẽ phải, không râu. Trợ lý riêng của ông Lâm Bảo Sơn, được giữ lại theo di chúc; chuyên nghiệp, quan sát sắc bén, phản ứng hài bằng ánh mắt và khoảng dừng. Giọng nam trung trầm. Muốn có môi trường làm việc ổn định; bí mật: cũng mê săn sale, có một kệ mì riêng trong kho (lộ ra ở tập 04). Đồng hồ kim loại tay trái, luôn lịch sự.

**Trang phục khóa:** NG: áo thun kem, quần jeans xanh nhạt, dép quai nâu, tóc buộc thấp, túi vải P20 (giữ nguyên cả tập, kể cả sau chữ “3 tuần sau”). KH: vest xanh than. TH: sơ mi trắng, quần xám.

**BG01** — Phòng trọ 3,6 × 4,5 m. Tường trắng ngà, bàn gỗ nhỏ cạnh cửa sổ bên trái, giường sát tường phải, kệ nhựa phía sau, cửa ra vào bên phải khung. Ánh sáng ngày trung tính, bóng mềm; NG ngồi trái, KH đứng phải. Chỉ NG + KH.

**BG02** — Sảnh biệt thự số 9, 8 × 10 m, đá kem, cửa kính cao bên trái khung, công tắc tường cạnh cửa, ghế băng xanh rêu, 120 bóng đèn trần vàng nhạt; TH đứng bên phải cửa. Chỉ NG + TH.

**H1 (cuối C03/C04/C05 = đầu C06):** NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.

**H2 (cuối C08/C09/C10 = đầu C11):** NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.

### S01 · C01 — Mã giảm còn mười giây

**Đầu cảnh** (nối từ tập trước): BG01, ánh sáng ngày. NG ngồi ở bàn gỗ bên trái khung, hai tay cầm điện thoại P01 ngang ngực; màn hình hiện mã “-12.000đ” và đồng hồ đếm 00:10. Túi vải P20 treo trên lưng ghế, gói mì P03 lộ ở miệng túi.

* **Shot 1 · Hook · 5s · MCU** · Trong khung: NG. Mở đúng khung đầu: BG01, ánh sáng ngày. NG ngồi ở bàn gỗ bên trái, hai tay cầm điện thoại P01 ngang ngực, túi vải P20 treo lưng ghế phía sau, gói mì P03 lộ ở miệng túi. Máy đẩy nhẹ vào mặt NG: màn hình (overlay hậu kỳ) hiện mã “-12.000đ” và đồng hồ 00:10 nhấp nháy; ngón cái treo trên nút “Lưu mã”, NG nín thở, mắt dán màn hình.
  **Thoại/VO:** (không thoại) · **Âm:** Tích tắc đếm ngược, nhạc dồn.
* **Shot 2 · Hội thoại · 8s · CU → MS** · Trong khung: NG. Góc 1 (CU, 0–5s): đồng hồ overlay 00:10 → 00:06; chuông cửa reo, NG nói to mà không ngẩng đầu, mắt vẫn dán màn hình. Góc 2 (MS, 5–8s): NG chỉ quay đầu sang phải khung về phía cửa, ngón cái vẫn không rời màn hình.
  **Thoại/VO:** NG: “Mã còn mười giây! Cửa mở đấy ạ!” · **Âm:** Chuông cửa, tích tắc đếm ngược.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + KH. Đồng hồ overlay 00:05 → 00:02. NG vẫn ngồi, đầu quay sang phải, điện thoại trong tay, mắt liếc cửa rồi liếc màn hình. Cửa mở: ở mép phải khung KH vừa bước vào, chỉ thấy vạt vest xanh than và hồ sơ P02 đang đóng trong tay anh (chưa thấy mặt). Khung cuối: NG vẫn ngồi, đầu quay sang phải, điện thoại trong tay. Ở mép phải khung KH vừa bước vào: thấy vạt vest xanh than và hồ sơ P02 đang đóng trong tay anh.
  **Thoại/VO:** (không thoại) · **Âm:** Cửa mở, bước chân, tích tắc.

**Cuối cảnh:** NG vẫn ngồi, đầu quay sang phải, điện thoại trong tay. Ở mép phải khung KH vừa bước vào: thấy vạt vest xanh than và hồ sơ P02 đang đóng trong tay anh.

### S02 · C02 — Người thừa kế

**Đầu cảnh** (= cuối C01): NG vẫn ngồi, đầu quay sang phải, điện thoại trong tay. Ở mép phải khung KH vừa bước vào: thấy vạt vest xanh than và hồ sơ P02 đang đóng trong tay anh.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + KH. Mở đúng khung cuối C01. Góc 1 (MS, 0–4s): KH bước hai bước từ mép phải khung tới sát bàn, dừng bên phải, hồ sơ P02 vẫn đóng trong tay; NG ngồi nguyên. Góc 2 (CU, 4–8s): NG một tay giữ điện thoại, tay kia giơ một ngón trỏ về phía KH, mắt không rời màn hình (đồng hồ overlay 00:02), ngón cái treo trên “Lưu mã”.
  **Thoại/VO:** KH: “Cô Đỗ Bảo Ngọc phải không ạ?” NG: “Anh cho em hai giây!” · **Âm:** Bước chân, tích tắc.
* **Shot 2 · Phản ứng · 5s · CU** · Trong khung: NG. CU điện thoại trong tay NG: đồng hồ overlay 00:01 → 00:00, ngón cái bấm “Lưu mã” chậm một nhịp; điện thoại rung, overlay “Mã đã hết hạn” (correct spelling). Ngón cái NG khựng lại. NG thở ra, úp điện thoại xuống mặt bàn gỗ.
  **Thoại/VO:** (không thoại) · **Âm:** Ting hết mã, nhạc ngắt, điện thoại gõ nhẹ lên bàn.
* **Shot 3 · Hội thoại · 11s · MS → MCU** · Trong khung: NG + KH. Mở khung điện thoại úp trên bàn. Góc 1 (MS, 0–6s): KH đặt hồ sơ P02 cạnh điện thoại úp và mở bìa: trang đầu có ảnh chân dung ông Lâm Bảo Sơn, chìa khóa P04 (thẻ ghi “BIỆT THỰ SỐ 9”, correct spelling) nằm trên bìa; NG ngồi bất động. Góc 2 (MCU, 6–11s): overlay hậu kỳ “Tài sản thừa kế: 500 tỷ đồng (vốn công ty, biệt thự, tiền gửi)” (correct spelling); NG mắt nhìn ảnh ông cụ, tay trái trượt chậm lên mép hồ sơ; KH đứng bên phải bàn, hai tay chắp trước bụng. Khung cuối: Khung chờ chọn 1: NG ngồi trái, tay trái đặt trên mép hồ sơ đang mở, mắt nhìn ảnh ông cụ; KH đứng phải cạnh bàn, hai tay chắp trước bụng. Chìa khóa P04 trên bìa hồ sơ, điện thoại úp cạnh hồ sơ.
  **Thoại/VO:** KH: “Theo di chúc ông Lâm Bảo Sơn, cô là người thừa kế.” · **Âm:** Tiếng giấy, nhạc ngắt hẳn.

**Cuối cảnh:** Khung chờ chọn 1: NG ngồi trái, tay trái đặt trên mép hồ sơ đang mở, mắt nhìn ảnh ông cụ; KH đứng phải cạnh bàn, hai tay chắp trước bụng. Chìa khóa P04 trên bìa hồ sơ, điện thoại úp cạnh hồ sơ.

**[LỰA CHỌN 1: Phản ứng đầu tiên?]**

* **1A · Hỏi ngay: biệt thự tốn bao tiền điện?** → S03 (Kỹ tính +1)
* **1B · Ăn mừng trước, giấy tờ tính sau** → S04 (Phóng khoáng +1)
* **1C · Hỏi về ông cụ trước khi hỏi về tiền** → S05 (Gần gũi +1)

### S03 · C03 — Hỏi tiền điện

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG ngồi trái, tay trái đặt trên mép hồ sơ đang mở, mắt nhìn ảnh ông cụ; KH đứng phải cạnh bàn, hai tay chắp trước bụng. Chìa khóa P04 trên bìa hồ sơ, điện thoại úp cạnh hồ sơ.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + KH. Mở đúng khung chờ chọn 1. Góc 1 (MS, 0–6s): NG nhấc chìa khóa P04 khỏi bìa hồ sơ, giơ ngang mắt, nhìn qua vòng móc da như đang đọc bảng giá, hỏi rất nghiêm túc. Góc 2 (CU, 6–9s): KH khựng lại, đẩy gọng kính bằng ngón giữa.
  **Thoại/VO:** NG: “Nhà này một tháng hết bao nhiêu tiền điện ạ?” · **Âm:** Một tiếng chuông hài.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: KH. Mở từ khung KH vừa đẩy gọng kính. KH lật một trang cuối hồ sơ P02, ngón tay lướt theo hàng số; lông mày nhích đúng một chút rồi trở lại điềm tĩnh. Anh đọc xong, khẽ hít vào.
  **Thoại/VO:** (không thoại) · **Âm:** Lật giấy, nhịp dừng.
* **Shot 3 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + KH. Góc 1 (MS, 0–3s): KH gập hồ sơ P02, ôm trước ngực, bước về phía cửa bên phải khung. Góc 2 (CU, 3–5s): tay NG kéo túi vải P20 khỏi lưng ghế, nhét điện thoại P01 đang úp trên bàn vào túi, quàng túi lên vai trái; gói mì P03 lộ ở miệng túi, chìa khóa P04 vẫn trong tay phải. Góc 3 (MS, 5–7s): NG đứng dậy, ghế kêu; KH đã đứng sát cửa. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Mười hai nghìn một suất cơm. Tiền điện nhà này bằng mấy suất?” · **Âm:** Ghế kéo, sột soạt vải.
* **Shot 4 · Hội thoại · 8s · MS** · Trong khung: NG + KH. Mở khung NG vừa đứng dậy. NG bước về phía cửa, mắt vẫn còn nghĩ tới con số; KH ở cửa nghiêng người nhường lối và nói. Khung cuối: NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.
  **Thoại/VO:** KH: “Số chính xác, xong thủ tục ba tuần tôi gửi cô ạ.” · **Âm:** Dép lê trên sàn.

**Cuối cảnh:** NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.

**Hệ quả:** Kỹ tính +1. Ghi nhận NG lo chi phí vận hành từ ngày đầu (trả ở tập 04).

### S04 · C04 — Ăn mừng sớm

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG ngồi trái, tay trái đặt trên mép hồ sơ đang mở, mắt nhìn ảnh ông cụ; KH đứng phải cạnh bàn, hai tay chắp trước bụng. Chìa khóa P04 trên bìa hồ sơ, điện thoại úp cạnh hồ sơ.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + KH. Mở đúng khung chờ chọn 1. Góc 1 (MS, 0–5s): NG bật dậy, ôm hồ sơ P02 vào ngực (chìa khóa P04 trượt khỏi bìa, rơi xuống mặt bàn cạnh điện thoại úp), xoay nửa vòng, nói to. Góc 2 (CU, 5–8s): KH giơ một bàn tay ra hiệu bình tĩnh, giọng đều.
  **Thoại/VO:** NG: “Năm trăm tỷ! Tối nay ăn lẩu!” KH: “Sau thủ tục ạ.” · **Âm:** Chìa khóa cạch trên bàn, nhạc vui bị ngắt.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG + KH. NG vẫn ôm hồ sơ, xoay thêm một vòng nhỏ, cười toe; gặp ánh nhìn kiên nhẫn của KH thì khựng lại giữa vòng, nụ cười xẹp từ từ. KH đứng yên, đẩy gọng kính.
  **Thoại/VO:** (không thoại) · **Âm:** Dép trượt trên sàn.
* **Shot 3 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + KH. Góc 1 (MS, 0–3s): KH nhẹ nhàng rút hồ sơ khỏi tay NG, gập lại, ôm trước ngực. Góc 2 (CU, 3–5s): tay KH nhặt chìa khóa P04 trên mặt bàn đặt vào lòng bàn tay phải NG; tay trái NG nhét điện thoại P01 vào túi vải P20 rồi quàng lên vai trái, gói mì P03 lộ ở miệng túi. Góc 3 (MS, 5–7s): NG đã đứng, quay người về phía cửa; KH bước về phía cửa bên phải khung. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Nồi lẩu tối nay… không biết có mã giảm không.” · **Âm:** Giấy sột soạt.
* **Shot 4 · Hội thoại · 9s · MS** · Trong khung: NG + KH. Mở khung NG vừa quay về phía cửa. NG bước về cửa, mắt còn mơ màng nồi lẩu, nuốt nước bọt; KH đã đứng sát cửa, nghiêng người nhường lối và nói. Khung cuối: NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.
  **Thoại/VO:** KH: “Thủ tục khoảng ba tuần, cô cứ thong thả.” · **Âm:** Bước chân.

**Cuối cảnh:** NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.

**Hệ quả:** Phóng khoáng +1. Ăn mừng sớm; thủ tục vẫn mất 3 tuần như mọi nhánh.

### S05 · C05 — Hỏi về ông cụ

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG ngồi trái, tay trái đặt trên mép hồ sơ đang mở, mắt nhìn ảnh ông cụ; KH đứng phải cạnh bàn, hai tay chắp trước bụng. Chìa khóa P04 trên bìa hồ sơ, điện thoại úp cạnh hồ sơ.

* **Shot 1 · Hội thoại · 10s · CU → MS** · Trong khung: NG + KH. Mở đúng khung chờ chọn 1. Góc 1 (CU, 0–5s): đầu ngón tay trái NG chạm nhẹ lên ảnh ông Lâm Bảo Sơn trong hồ sơ, rồi NG ngẩng lên hỏi. Góc 2 (MS, 5–10s): KH nhìn ảnh, gật đầu chậm, nói nhỏ.
  **Thoại/VO:** NG: “Ông cụ này… hay ngồi ở căng tin bệnh viện, đúng không ạ?” KH: “Ông nhắc cô nhiều lắm.” · **Âm:** Lật giấy, nhạc nhẹ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG + KH. NG ngón cái vuốt phẳng mép ảnh bị cong, mắt long lanh, mỉm cười rất khẽ. KH đứng im lặng bên phải, không nói thêm.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng quạt trần xa, piano nhẹ.
* **Shot 3 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + KH. Góc 1 (MS, 0–3s): KH nhấc chìa khóa P04 khỏi bìa hồ sơ, đặt vào lòng bàn tay phải NG. Góc 2 (CU, 3–5s): KH gập hồ sơ P02, ôm trước ngực; NG nhét điện thoại P01 vào túi vải P20 rồi quàng lên vai trái, gói mì P03 lộ ở miệng túi. Góc 3 (MS, 5–7s): NG đứng dậy; KH bước về phía cửa bên phải khung. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Mình chỉ ông cách lưu mã thôi mà.” · **Âm:** Sột soạt vải, tiếng kim loại khẽ.
* **Shot 4 · Hội thoại · 8s · MS → MS** · Trong khung: NG + KH. Góc 1 (MS, 0–5s): NG vừa bước về phía cửa vừa quay sang KH, hỏi. Góc 2 (MS, 5–8s): KH đã đứng sát cửa, nghiêng người nhường lối, gật đầu. Khung cuối: NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.
  **Thoại/VO:** NG: “Anh Khôi, hôm nào kể em nghe thêm nhé?” KH: “Ba tuần nữa, tôi kể.” · **Âm:** Dép lê, nhạc nhẹ.

**Cuối cảnh:** NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.

**Hệ quả:** Gần gũi +1. Luật sư ghi nhận cô hỏi về người đã khuất trước khi hỏi về tiền.

### S06 · C06 — Ba tuần sau, sảnh lớn

**Đầu cảnh** (= cuối C03/C04/C05 = H1): NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối.

* **Shot 1 · Phản ứng · 6s · MS** · Trong khung: NG + KH. Mở đúng khung H1 ở BG01: NG đã đứng dậy, chìa khóa P04 trong tay phải, túi vải P20 khoác vai trái (gói mì P03 lộ ở miệng túi), bước về phía cửa bên phải khung; KH đứng sát cửa, hồ sơ P02 đã gập ôm trước ngực, nghiêng người nhường lối. NG bước qua mặt KH, KH gật đầu chào; NG đi ra khỏi khung bên phải, chìa khóa P04 đung đưa trong tay phải. Còn lại cửa trống, KH đứng yên ôm hồ sơ. Overlay hậu kỳ “3 tuần sau” (correct spelling).
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng dép xa dần, cánh cửa.
* **Shot 2 · Thiết lập · 9s · WS** · Trong khung: NG + TH. Cắt khớp hành động sang BG02: cùng hướng bước trái → phải, cùng tay phải cầm chìa khóa, trang phục giữ nguyên. NG dùng tay trái đẩy cửa kính cao bên trái khung, bước vào sảnh; máy lùi chậm và ngửa lên trần: dãy 120 bóng đèn vàng nhạt đang sáng. TH đứng bên phải cửa, máy tính bảng cầm sát hông, cúi chào. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Ông cụ căng tin năm ấy… để lại cho mình cả cái sảnh này.” · **Âm:** Vang sảnh, tiếng dép.
* **Shot 3 · Phản ứng · 7s · MCU** · Trong khung: NG + TH. NG ngửa cổ, mắt đi theo dãy đèn, miệng hé; ngón trỏ tay phải (kẹp chìa khóa) khẽ nhúc nhích như đang đếm. TH đã đứng thẳng, giữ nụ cười lịch sự, không nói.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh, ánh đèn rè khẽ.
* **Shot 4 · Hội thoại · 10s · MS → MCU** · Trong khung: NG + TH. Góc 1 (MS, 0–6s): NG đi thêm vài bước vào giữa sảnh, xoay nhìn quanh và nói. Góc 2 (MCU, 6–10s): TH trả lời rất nghiêm, không đổi nét mặt.
  **Thoại/VO:** NG: “Sảnh này bằng năm phòng trọ của tôi.” TH: “Dạ, vẫn chưa tính hành lang ạ.” · **Âm:** Vang sảnh.
* **Shot 5 · Phản ứng · 8s · MS** · Trong khung: NG + TH. NG dừng giữa sảnh, mở túi vải bỏ chìa khóa P04 vào, gói mì P03 vẫn lộ ở miệng túi. TH tiến lên đứng bên phải NG cách 1 m, tay cầm máy tính bảng. Khung cuối: NG dừng giữa sảnh, bỏ chìa khóa vào túi vải; TH tiến lên đứng bên phải NG cách 1 m, tay cầm máy tính bảng.
  **Thoại/VO:** (không thoại) · **Âm:** Chìa khóa leng keng trong túi, bước chân TH.

**Cuối cảnh:** NG dừng giữa sảnh, bỏ chìa khóa vào túi vải; TH tiến lên đứng bên phải NG cách 1 m, tay cầm máy tính bảng.

### S07 · C07 — Tối nay dùng gì?

**Đầu cảnh** (= cuối C06): NG dừng giữa sảnh, bỏ chìa khóa vào túi vải; TH tiến lên đứng bên phải NG cách 1 m, tay cầm máy tính bảng.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + TH. Mở đúng khung cuối C06. Góc 1 (MS, 0–6s): TH bước nửa bước, xoay màn hình máy tính bảng về phía NG: thực đơn tối (tên món sang là overlay hậu kỳ), TH nói. Góc 2 (CU, 6–9s): NG nhìn thực đơn, ngón tay phải cạ nhẹ cằm, chớp mắt chậm.
  **Thoại/VO:** TH: “Tôi là Thành, trợ lý ông Sơn. Tối nay cô dùng gì?” · **Âm:** Tiếng chạm màn hình, nhạc chờ.
* **Shot 2 · Hành động · 7s · MS → CU → MCU** · Trong khung: NG + TH. Góc 1 (MS, 0–3s): NG lục túi vải bằng tay phải, tay kia giữ miệng túi, vừa lục vừa nói. Góc 2 (CU, 3–5s): bàn tay NG lôi ra gói mì P03 thay vì điện thoại. Góc 3 (MCU, 5–7s): NG tiện tay đưa gói mì sang; TH đỡ bằng tay trái, tay phải vẫn giữ máy tính bảng.
  **Thoại/VO:** NG: “Chờ tôi chút, điện thoại đâu rồi nhỉ?” · **Âm:** Sột soạt túi vải.
* **Shot 3 · Phản ứng · 6s · MCU** · Trong khung: NG + TH. TH ôm gói mì P03 bằng tay trái, nhìn gói mì rồi nhìn NG, không hỏi gì, vẻ mặt lịch sự pha bối rối. Phía trái khung, NG đã tìm thấy điện thoại P01 và cầm bằng tay trái.
  **Thoại/VO:** (không thoại) · **Âm:** Bao mì sột soạt.
* **Shot 4 · Thiết lập · 10s · MS** · Trong khung: NG + TH. Máy đẩy chậm vào hai người. NG cúi nhìn thực đơn, ngón cái phải trượt xuống cuối danh sách rồi chững lại; TH đứng chờ, mắt nhìn thẳng. NG khép miệng khi VO. Khung cuối: Khung chờ chọn 2: NG cầm điện thoại P01 tay trái, mắt nhìn thực đơn; TH đứng phải, tay phải cầm máy tính bảng, tay trái ôm gói mì P03 chưa mở.
  **Thoại/VO:** NG VO: “Một bữa ở đây chắc bằng cả tuần đi chợ của mình.” · **Âm:** Nhạc chờ lựa chọn.

**Cuối cảnh:** Khung chờ chọn 2: NG cầm điện thoại P01 tay trái, mắt nhìn thực đơn; TH đứng phải, tay phải cầm máy tính bảng, tay trái ôm gói mì P03 chưa mở.

**[LỰA CHỌN 2: Ăn mừng thế nào?]**

* **2A · Ăn mừng bằng bữa tối sang** → S08 (Phóng khoáng +1)
* **2B · Rủ Thành tối nay nấu mì ăn cùng** → S09 (Gần gũi +1)
* **2C · Đặt hạn mức tự thưởng trước đã** → S10 (Kỹ tính +1)

### S08 · C08 — Chọn món sang

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG cầm điện thoại P01 tay trái, mắt nhìn thực đơn; TH đứng phải, tay phải cầm máy tính bảng, tay trái ôm gói mì P03 chưa mở.

* **Shot 1 · Hội thoại · 9s · MS → MCU** · Trong khung: NG + TH. Mở đúng khung chờ chọn 2. Góc 1 (MS, 0–4s): NG nghiêng người nhìn máy tính bảng trong tay TH, ngón trỏ phải lướt qua vài món, mắt nheo như đang nhân chia. Góc 2 (MCU, 4–9s): ngón trỏ chạm vào một món, NG ngẩng lên nói.
  **Thoại/VO:** NG: “Món này. Sang, nhưng không bỏ thừa nhé.” · **Âm:** Tiếng chạm màn hình.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: TH. TH nhìn món vừa chọn (overlay hậu kỳ), ngón cái phải gõ xác nhận trên máy tính bảng đang cầm, nhướn một bên mày rất nhẹ, không bình luận.
  **Thoại/VO:** (không thoại) · **Âm:** Ting xác nhận.
* **Shot 3 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + TH. Góc 1 (MS, 0–3s): TH kẹp máy tính bảng vào nách, tay trái vẫn ôm gói mì P03. Góc 2 (CU, 3–5s): tay phải TH luồn vào túi quần rút điều khiển đèn P14. Góc 3 (MS, 5–7s): TH đứng thẳng, điều khiển trong tay phải; NG hạ mắt khỏi máy tính bảng và bắt đầu ngẩng lên.
  **Thoại/VO:** (không thoại) · **Âm:** Sột soạt vải quần, nhựa lạch cạch.
* **Shot 4 · Thiết lập · 8s · MS** · Trong khung: NG + TH. Máy lùi chậm. NG ngẩng nhìn dãy đèn trần đang sáng, điện thoại P01 trong tay trái; TH đứng bên phải. NG khép miệng khi VO. Khung cuối: NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.
  **Thoại/VO:** NG VO: “Một bữa sang, mười bữa mì. Cân bằng.” · **Âm:** Ambience sảnh.

**Cuối cảnh:** NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.

**Hệ quả:** Phóng khoáng +1. Bữa tối đến sau C13, không xuất hiện trong cảnh chung.

### S09 · C09 — Rủ nấu mì

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG cầm điện thoại P01 tay trái, mắt nhìn thực đơn; TH đứng phải, tay phải cầm máy tính bảng, tay trái ôm gói mì P03 chưa mở.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: NG + TH. Mở đúng khung chờ chọn 2. Góc 1 (MS, 0–5s): NG chỉ vào gói mì P03 trong tay TH và nói. Góc 2 (CU, 5–10s): TH nhìn gói mì, ngạc nhiên rồi hỏi lại rất khẽ, như sợ nghe nhầm.
  **Thoại/VO:** NG: “Gói này nấu được hai tô. Anh ăn cùng không?” TH: “Dạ, tôi được ăn cùng thật ạ?” · **Âm:** Bao mì sột soạt.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG + TH. TH cúi nhìn gói mì, nụ cười nhỏ nở dần, gật đầu chậm, siết nhẹ gói mì vào ngực. NG ở trái khung gật đầu đáp lại, cười hiền.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh, tiếng thở nhẹ.
* **Shot 3 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + TH. Góc 1 (MS, 0–3s): TH kẹp máy tính bảng vào nách, tay trái vẫn ôm gói mì P03. Góc 2 (CU, 3–5s): tay phải TH rút điều khiển đèn P14 từ túi quần. Góc 3 (MS, 5–7s): TH đứng thẳng, điều khiển trong tay phải; NG ngẩng lên khỏi gói mì. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Ăn một mình trong căn nhà này, mình chưa quen.” · **Âm:** Nhựa lạch cạch.
* **Shot 4 · Phản ứng · 8s · MS** · Trong khung: NG + TH. NG ngẩng nhìn dãy đèn trần đang sáng, điện thoại P01 trong tay trái; TH đứng bên phải, mắt cũng nhìn theo. Khung cuối: NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh.

**Cuối cảnh:** NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.

**Hệ quả:** Gần gũi +1. TH đồng ý (có quyền từ chối); mì nấu sau C13 nên gói mì vẫn chưa mở.

### S10 · C10 — Ngân sách vui chơi

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG cầm điện thoại P01 tay trái, mắt nhìn thực đơn; TH đứng phải, tay phải cầm máy tính bảng, tay trái ôm gói mì P03 chưa mở.

* **Shot 1 · Hội thoại · 9s · MCU → CU** · Trong khung: NG. Mở đúng khung chờ chọn 2. Góc 1 (MCU, 0–5s): NG tay trái cầm điện thoại P01, tay phải gõ, nói. Góc 2 (CU, 5–9s): màn hình overlay “Tự thưởng: 500.000đ/tuần” (correct spelling), ngón cái bấm lưu rồi khóa màn hình.
  **Thoại/VO:** NG: “Giàu cũng phải có ngân sách vui chơi.” · **Âm:** Ting nhẹ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: TH. TH nhìn NG gõ điện thoại, lịch sự nhưng hơi bối rối, khẽ gật đầu như tán thành. Máy tính bảng vẫn ở tay phải, gói mì P03 ở tay trái.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh.
* **Shot 3 · Hành động · 8s · MS → CU → MS** · Trong khung: NG + TH. Góc 1 (MS, 0–3s): NG khóa màn hình, điện thoại P01 vẫn trong tay trái; TH kẹp máy tính bảng vào nách. Góc 2 (CU, 3–6s): tay phải TH rút điều khiển đèn P14 từ túi quần. Góc 3 (MS, 6–8s): TH đứng thẳng, điều khiển trong tay phải; NG bắt đầu ngẩng lên. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Năm trăm nghìn… bằng bốn mươi mốt suất cơm mười hai nghìn.” · **Âm:** Nhựa lạch cạch.
* **Shot 4 · Thiết lập · 9s · MS** · Trong khung: NG + TH. Máy lùi chậm. NG ngẩng nhìn dãy đèn trần đang sáng; TH đứng bên phải, điều khiển trong tay. Khung cuối: NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh.

**Cuối cảnh:** NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.

**Hệ quả:** Kỹ tính +1. Giảm linh hoạt tự thưởng.

### S11 · C11 — Đếm bóng đèn

**Đầu cảnh** (= cuối C08/C09/C10 = H2): NG đứng giữa sảnh, điện thoại P01 trong tay trái, ngẩng nhìn dãy đèn trần đang bật sáng hết; TH đứng bên phải NG, máy tính bảng kẹp nách, tay trái ôm gói mì P03 chưa mở, tay phải cầm điều khiển đèn P14.

* **Shot 1 · Thiết lập · 9s · WS** · Trong khung: NG + TH. Mở đúng H2. Máy ngửa dần theo ánh nhìn NG lên trần: dãy 120 bóng đèn vàng nhạt. NG giơ ngón trỏ phải lên, bắt đầu đếm không thành tiếng; TH đứng yên bên phải, điều khiển trong tay phải. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Phòng trọ mình có đúng một bóng đèn.” · **Âm:** Ambience sảnh.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: NG + TH. Góc 1 (MS, 0–6s): NG xoay người chậm, ngón trỏ chỉ từng bóng, đếm to. Góc 2 (CU, 6–10s): TH nhìn theo ngón tay NG, khóe môi giật nhẹ, giữ điều khiển yên.
  **Thoại/VO:** NG: “Một, hai, ba, bốn, năm… ủa, tới đâu rồi?” · **Âm:** Ambience sảnh.
* **Shot 3 · Phản ứng · 7s · MCU** · Trong khung: TH. TH giữ điều khiển P14 ngang hông, không nhấn nút, mắt dõi ngón tay NG đang quay một vòng; anh biết đáp án nhưng không ngắt lời.
  **Thoại/VO:** (không thoại) · **Âm:** Bước dép NG vòng quanh.
* **Shot 4 · Hội thoại · 12s · MS → MCU** · Trong khung: NG + TH. Góc 1 (MS, 0–7s): NG xoay hết vòng, dừng lại, quay sang TH, hỏi rất nghiêm. Góc 2 (MCU, 7–12s): TH hít nhẹ, giơ điều khiển lên ngang ngực, chuẩn bị trả lời. Khung cuối: NG dừng xoay, quay sang TH; TH giơ điều khiển lên ngang ngực, chuẩn bị trả lời.
  **Thoại/VO:** NG: “Nhà mình có bao nhiêu bóng đèn?” · **Âm:** Ambience sảnh.

**Cuối cảnh:** NG dừng xoay, quay sang TH; TH giơ điều khiển lên ngang ngực, chuẩn bị trả lời.

### S12 · C12 — Một trăm hai mươi bóng

**Đầu cảnh** (= cuối C11): NG dừng xoay, quay sang TH; TH giơ điều khiển lên ngang ngực, chuẩn bị trả lời.

* **Shot 1 · Hội thoại · 8s · MCU** · Trong khung: NG + TH. Two-shot, NG tiền cảnh trái. Mở đúng khung cuối C11: TH giơ điều khiển lên ngang ngực và trả lời gọn, mặt không đổi.
  **Thoại/VO:** TH: “Dạ, một trăm hai mươi bóng.” · **Âm:** Nhạc dừng.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG từ từ quay nhìn dãy đèn kéo dài tới cuối sảnh, mặt nghiêm như đang tính nhẩm, môi mím lại; nhịp dừng.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh, tiếng đèn rè khẽ.
* **Shot 3 · Hội thoại · 10s · MS → MCU** · Trong khung: NG + TH. Góc 1 (MS, 0–5s): NG quay lại phía TH, hỏi. Góc 2 (MCU, 5–10s): TH nhìn dãy đèn, đáp thật thà, lịch sự pha chút bối rối.
  **Thoại/VO:** NG: “Bật hết một tối thì tốn bao nhiêu?” TH: “Dạ, tôi chưa dám tính ạ.” · **Âm:** Ambience sảnh.
* **Shot 4 · Hành động · 6s · MS → CU → MS** · Trong khung: NG + TH. Góc 1 (MS, 0–2s): NG gật đầu dứt khoát, bước hai bước sang trái. Góc 2 (CU, 2–4s): bàn tay phải NG giơ lên chạm công tắc tường cạnh cửa. Góc 3 (MS, 4–6s): TH theo sau nửa bước, vẫn ôm gói mì và cầm điều khiển.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân, kim loại nhẹ.
* **Shot 5 · Thiết lập · 9s · MS** · Trong khung: NG + TH. Máy đẩy chậm. NG đứng cạnh cửa, tay phải đặt lên công tắc tường, nhìn dãy đèn; TH đứng sau nửa bước. NG khép miệng khi VO. Khung cuối: NG đứng cạnh cửa, tay phải đặt lên công tắc tường; TH theo sau nửa bước, vẫn ôm gói mì và cầm điều khiển.
  **Thoại/VO:** NG VO: “Đẹp thì đẹp. Nhưng mỗi bóng đèn sáng là một con số đang chạy.” · **Âm:** Ambience sảnh.

**Cuối cảnh:** NG đứng cạnh cửa, tay phải đặt lên công tắc tường; TH theo sau nửa bước, vẫn ôm gói mì và cầm điều khiển.

### KẾT CỤC TẬP 01

#### END_TAP01 · KẾT TẬP 01 – Tắt điện nhé *(kết tập, nối sang tập sau)*

**Đầu cảnh** (= cuối C12): NG đứng cạnh cửa, tay phải đặt lên công tắc tường; TH theo sau nửa bước, vẫn ôm gói mì và cầm điều khiển.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG + TH. Mở đúng khung cuối C12. NG ngón cái đặt trên cần công tắc, nhìn dãy đèn rực rỡ; mắt quyết đoán. TH sau nửa bước nhìn bàn tay NG, hơi lo.
  **Thoại/VO:** (không thoại) · **Âm:** Ambience sảnh, hơi thở.
* **Shot 2 · Hội thoại · 9s · MS → CU** · Trong khung: NG. Góc 1 (MS, 0–6s): NG quay mặt về phía sảnh, tay phải đặt trên công tắc, nói to. Góc 2 (CU, 6–9s): ngón cái NG gạt công tắc xuống.
  **Thoại/VO:** NG: “Từ mai, ai ra khỏi phòng nhớ tắt điện!” · **Âm:** Cạch.
* **Shot 3 · Kết · 12s · WS → MS → MS** · Trong khung: NG + TH. Góc 1 (WS, 0–4s): dãy đèn trang trí tắt từng hàng từ cuối sảnh về phía cửa, đèn lối đi vẫn sáng, sảnh tối một nửa. Góc 2 (MS, 4–8s): TH đứng sững, ôm chặt gói mì, điều khiển trong tay, nói nhỏ. Góc 3 (MS, 8–12s): NG vẫn đặt tay trên công tắc, quay đầu nhìn TH; TH ôm gói mì. Khung cuối: Khung kết tập: sảnh tối một nửa; NG vẫn đặt tay trên công tắc, quay đầu nhìn TH; TH ôm gói mì.
  **Thoại/VO:** TH: “Dạ, tôi nhớ rồi ạ.” · **Âm:** Sting hài, ambience sảnh tối.

**Cuối cảnh:** Khung kết tập: sảnh tối một nửa; NG vẫn đặt tay trên công tắc, quay đầu nhìn TH; TH ôm gói mì.

**Móc nối:** Tập 02 mở bằng bàn tay NG đặt lên tay nắm cửa kính boutique, khớp với bàn tay đặt trên công tắc ở khung cuối C13.

---

## PHỤ LỤC SẢN XUẤT

### Đạo cụ

* **P01 • Điện thoại** — Vỏ xanh bạc hà 15 × 7,2 cm, xước nhẹ. C01: mã “-12.000đ” + đồng hồ 00:10; C02: “Mã đã hết hạn”; C10: “Tự thưởng: 500.000đ/tuần”. Chữ là overlay hậu kỳ. Dùng lại toàn mùa.
* **P02 • Hồ sơ thừa kế** — Bìa da nâu A4, giấy ngà, kẹp đồng, dấu nổi hư cấu; trang đầu có ảnh chân dung ông Lâm Bảo Sơn (cụ ông 80 tuổi, tóc bạc trắng, sơ mi kẻ ô cũ, cười hiền). Đóng trong tay KH ở C01, mở từ C02 đến giữa C03/C04/C05, gập lại ở H1; còn trong tay KH ở shot 1 của C06, không xuất hiện từ shot 2.
* **P03 • Gói mì** — Bao đỏ cam 12 × 16 cm, không thương hiệu, nguyên gói. Lộ ở miệng túi vải C01–C06; từ C07 TH ôm trong tay trái đến hết tập, không mở.
* **P04 • Chìa khóa biệt thự** — Kim loại bạc dài 7 cm, móc da đen, thẻ ghi “BIỆT THỰ SỐ 9” (correct spelling). Trên bìa hồ sơ ở C02; trong tay phải NG từ H1 đến cuối C06 thì bỏ vào túi vải.
* **P14 • Điều khiển đèn** — 12 × 4 cm, nhựa trắng, 6 nút xám, không logo. Trong tay phải TH từ H2 đến hết tập; dùng lại ở tập 04.
* **P20 • Túi vải canvas** — Màu kem 38 × 40 cm, quai dài, hơi sờn; NG mang suốt mùa; khoác vai trái khi đi, móc lưng ghế hoặc đặt trên ghế khi ngồi.

### Ghi chú lệch chuẩn

* Mọi lựa chọn đều hội tụ (H1/H2); giá trị của lựa chọn nằm ở 3 bộ đếm trục, được đọc ở chữ tóm tắt cuối tập và ở 3 kết mùa (tập 06). Công cụ kiểm tra có thể báo `FAKE?` cho các lựa chọn hội tụ: đó là thông tin, không phải lỗi.
* Nhãn kết (Kỹ tính / Phóng khoáng / Gần gũi) do người viết đặt, không có kết True/Bad.

# Nếu tôi trở thành phú bà — TẬP 03 · Fine dining hay ăn thử miễn phí?

> Sinh tự động từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri tôi trở thành phú bà/_nguon/build_phu_ba.py` (cùng nguồn với `03_Tap_03.docx`). Sửa trong `_nguon/tap03.py` rồi chạy lại, không sửa tay file này. Mỗi cảnh là một hậu kỳ; shot list đầy đủ nằm trong từng cảnh.

**Thể loại:** Sitcom tương tác đời thường · live-action 9:16 · cinematic storyteller

**Cơ chế:** 2 điểm chọn × 3 lựa chọn (mỗi lựa chọn +1 vào một trục Kỹ tính / Phóng khoáng / Gần gũi), các nhánh hội tụ ở H1/H2 · 13 cảnh (hậu kỳ) / 51 shot / 2 điểm chọn / 6 nhánh / 9 tổ hợp / 404s footage. Một lượt chơi: ngắn nhất 277s, trung vị 279s, dài nhất 280s (chưa tính thời gian chờ chọn); lựa chọn đầu tiên ở giây 42.

**Nối từ tập trước:** Chữ “Tối thứ Bảy tuần sau”. NG (trang phục mới) vừa ngồi xuống ghế nhung, tay trái kéo túi vải P20 từ vai xuống, móc vào lưng ghế (khớp động tác giữ quai túi vải ở khung cuối E02-C13). TH đang đi gửi xe, ngoài hình.

### Sơ đồ phân nhánh TẬP 03 · Fine dining hay ăn thử miễn phí?
```mermaid
flowchart TD
    S01["S01 · C01 · Đĩa khai vị tí hon"] --> S02["S02 · C02 · Món chính hay ảnh đại diện"]
    S02 --> CH1{"LỰA CHỌN 1: Món khai vị tí hon?"}
    CH1 -->|"1A · Gọi thêm một món chính hợp khẩu vị · Phóng khoáng +1"| S03["S03 · C03 · Gọi thêm một món"]
    S03 --> S06["S06 · C06 · Món chính và giỏ bánh"]
    CH1 -->|"1B · Hỏi món này có bản cỡ lớn không · Kỹ tính +1"| S04["S04 · C04 · Hỏi bản cỡ lớn"]
    S04 --> S06
    CH1 -->|"1C · Ăn đúng thực đơn, gửi lời khen bếp · Gần gũi +1"| S05["S05 · C05 · Gửi lời khen bếp"]
    S05 --> S06
    S06 --> S07["S07 · C07 · Đếm lát bánh mì"]
    S07 --> CH2{"LỰA CHỌN 2: Giỏ bánh mì?"}
    CH2 -->|"2A · Hỏi bánh tiếp thêm có miễn phí không · Kỹ tính +1"| S08["S08 · C08 · Bánh tiếp thêm miễn phí"]
    S08 --> S11["S11 · C11 · Thành hỏi về món chính"]
    CH2 -->|"2B · Gọi một ly vang cho đúng điệu · Phóng khoáng +1"| S09["S09 · C09 · Gọi ly vang đỏ"]
    S09 --> S11
    CH2 -->|"2C · Nhắn Thành gửi xe xong vào ăn cùng · Gần gũi +1"| S10["S10 · C10 · Mời Thành ăn cùng"]
    S10 --> S11
    S11 --> S12["S12 · C12 · No thì chưa chắc"]
    S12 --> END_TAP03(["KẾT TẬP 03 · Đừng bỏ phí bánh"])
```

### Tuyến nhân vật

**NG • Đỗ Bảo Ngọc** — Nữ, 25 tuổi, 163 cm, dáng người cân đối hơi nhỏ, vai mềm, da sáng trung tính, mặt oval, má tròn nhẹ, mắt nâu hạnh nhân, mũi nhỏ, môi hồng tự nhiên; tóc đen dài qua vai 8 cm, ngôi lệch trái, buộc thấp, một nốt ruồi nhỏ dưới mắt trái. Giọng nữ trung sáng, nói nhanh khi phấn khích, dừng nửa nhịp trước câu chốt; tiết kiệm, thông minh, biết lắng nghe. Muốn làm chủ tiền chứ không bị tiền làm chủ. Bí mật hài: vẫn lưu mọi mã giảm giá. Sau thủ tục thừa kế là chủ sở hữu kiêm Chủ tịch công ty TNHH Sơn Lâm. Đồng hồ dây nâu tay trái, không đổi nốt ruồi, tóc hay tỷ lệ mặt.

**MN • Vũ Minh Nam** — Nam, 24 tuổi, 174 cm, dáng mảnh, da nâu sáng, mặt oval, tóc đen ngắn vuốt gọn, mắt nâu, không râu. Nhân viên phục vụ, bình tĩnh, kiên nhẫn, nói ngắn gọn; muốn khách hiểu thực đơn và dịch vụ. Giọng trung sáng. Đang học thêm nghiệp vụ nhà hàng.

**TH • Lê Đức Thành** — Nam, 29 tuổi, 180 cm, thân hình gọn, vai thẳng, da ngăm nhẹ, mặt dài, mắt nâu, lông mày thẳng, tóc đen ngắn rẽ phải, không râu. Trợ lý riêng của ông Lâm Bảo Sơn, được giữ lại theo di chúc; chuyên nghiệp, quan sát sắc bén, phản ứng hài bằng ánh mắt và khoảng dừng. Giọng nam trung trầm. Muốn có môi trường làm việc ổn định; bí mật: cũng mê săn sale, có một kệ mì riêng trong kho (lộ ra ở tập 04). Đồng hồ kim loại tay trái, luôn lịch sự.

**Trang phục khóa:** NG: váy midi xanh rêu, áo khoác kem, giày bệt đen, túi vải P20. TH: sơ mi trắng, áo gile xám. MN: sơ mi trắng, tạp dề đen, tóc gọn.

**BG04** — Nhà hàng 7 × 9 m, bàn tròn gỗ tối 90 cm, khăn trắng, ghế nhung xanh, đèn thả vàng 3000K, kính mờ sau lưng. NG ngồi trái; ghế đối diện bên phải để trống cho TH; MN vào từ phải. C01–C10 chỉ NG + MN; C11–C13 chỉ NG + TH. Giữ trục qua bàn.

**H1 (cuối C03/C04/C05 = đầu C06):** Đĩa khai vị P09 đã trống, chỉ còn nét sốt đỏ; NG đặt nĩa xuống cạnh đĩa, lau miệng bằng khăn; MN đứng bên phải bàn, kẹp menu, xoay người về phía bếp.

**H2 (cuối C08/C09/C10 = đầu C11):** MN đã rời khung về phía bếp; giỏ bánh P11 đủ 3 lát giữa bàn; đĩa cá P09 chưa động; điện thoại NG úp cạnh ly nước; TH vừa bước vào từ phải khung, ngồi xuống ghế đối diện NG.

### S01 · C01 — Đĩa khai vị tí hon

**Đầu cảnh** (nối từ tập trước): BG04. NG ngồi ghế nhung bên trái, túi vải vừa móc vào lưng ghế, hai tay đặt trên khăn bàn; ghế đối diện trống; MN bưng đĩa tiến vào từ phải khung.

* **Shot 1 · Hook · 5s · WS → CU** · Trong khung: NG + MN. Góc 1 (WS, 0–3s): BG04, NG ngồi ghế nhung bên trái, túi vải P20 móc lưng ghế, hai tay đặt trên khăn bàn; ghế đối diện trống, ly nước P12 ở góc bàn phía NG. MN bưng đĩa khai vị P09 bằng hai tay, menu P10 kẹp dưới nách trái, tiến vào từ phải khung rồi đặt đĩa giữa bàn trước mặt NG. Góc 2 (CU, 3–5s): đĩa Ø28 cm rộng mênh mông, giữa đĩa chỉ một miếng bé bằng hai ngón tay, một nét sốt đỏ, một lá xanh; NG khựng lại.
  **Thoại/VO:** (không thoại) · **Âm:** Đĩa sứ chạm khăn bàn, một nhịp lặng.
* **Shot 2 · Hội thoại · 8s · MCU** · Trong khung: NG. NG nghiêng đầu sang trái, nhìn quanh mép đĩa rồi nhìn ra phía sau đĩa như chờ phần còn lại được bưng ra; tay phải với lấy nĩa nằm bên phải đĩa. Miệng NG khép, diễn bằng ánh mắt (lời dẫn).
  **Thoại/VO:** NG VO: “Đĩa này chắc có món ở phía sau.” · **Âm:** Khăn bàn sột soạt.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + MN. MN cúi chào nhẹ, lùi nửa bước và đứng bên phải bàn, menu P10 kẹp trong tay; NG cúi sát đĩa như soi, nĩa cầm tay phải, ly nước P12 bên cạnh.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân lùi, vải tạp dề sột soạt.

**Cuối cảnh:** MN đứng bên phải bàn, menu P10 kẹp trong tay; NG cúi sát đĩa, nĩa cầm tay phải.

### S02 · C02 — Món chính hay ảnh đại diện

**Đầu cảnh** (= cuối C01): MN đứng bên phải bàn, menu P10 kẹp trong tay; NG cúi sát đĩa, nĩa cầm tay phải.

* **Shot 1 · Phản ứng · 6s · CU** · Trong khung: NG. Cận đĩa khai vị: NG đặt ngón trỏ trái cạnh miếng ăn để so kích cỡ, miếng ăn ngắn hơn một đốt ngón tay; nĩa tay phải vẫn giữ. Ánh mắt NG chậm rãi liếc lên MN (ngoài khung phải).
  **Thoại/VO:** (không thoại) · **Âm:** Móng tay chạm sứ khẽ; sting hài.
* **Shot 2 · Hội thoại · 9s · CU → MS** · Trong khung: NG + MN. Góc 1 (CU, 0–5s): NG ngước lên, vẻ mặt nghiêm túc như hỏi một thủ tục. Góc 2 (MS, 5–9s): MN đứng bên phải bàn, menu P10 trong tay, giữ nụ cười lịch sự, không đáp, hơi cúi đầu; NG chờ.
  **Thoại/VO:** NG: “Đây là món chính hay ảnh đại diện?” · **Âm:** Một nhịp im lịch sự.
* **Shot 3 · Hội thoại · 8s · MS** · Trong khung: NG + MN. NG nhìn đĩa, miệng khép, lướt mắt từ miếng ăn ra khoảng sứ trắng trống xung quanh (lời dẫn); nĩa lơ lửng trên miếng khai vị. MN đứng bên phải bàn, menu trên tay, mỉm cười chờ.
  **Thoại/VO:** NG VO: “Một giọt sốt này chắc có hóa đơn riêng.” · **Âm:** Ly nước leng keng khẽ.

**Cuối cảnh:** Khung chờ chọn 1: nĩa NG lơ lửng trên miếng khai vị; MN đứng phải bàn, menu trên tay, mỉm cười chờ.

**[LỰA CHỌN 1: Món khai vị tí hon?]**

* **1A · Gọi thêm một món chính hợp khẩu vị** → S03 (Phóng khoáng +1)
* **1B · Hỏi món này có bản cỡ lớn không** → S04 (Kỹ tính +1)
* **1C · Ăn đúng thực đơn, gửi lời khen bếp** → S05 (Gần gũi +1)

### S03 · C03 — Gọi thêm một món

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: nĩa NG lơ lửng trên miếng khai vị; MN đứng phải bàn, menu trên tay, mỉm cười chờ.

* **Shot 1 · Hội thoại · 9s · MS → MCU** · Trong khung: NG + MN. Góc 1 (MS, 0–4s): giữ nguyên khung chờ chọn: nĩa NG lơ lửng, MN bước nửa bước tới, mở menu P10 chìa về phía NG. Góc 2 (MCU, 4–9s): NG tay phải vẫn cầm nĩa, tay trái (đồng hồ dây nâu) chỉ một dòng trong menu; mặt quyết đoán nhưng hơi lo. Giá trên menu là overlay hậu kỳ.
  **Thoại/VO:** NG: “Cho tôi thêm món này nhé.” · **Âm:** Giấy menu lật nhẹ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: MN. MN gập menu kẹp dưới nách trái, rút sổ order nhỏ không logo và bút từ túi tạp dề, ghi; nét mặt chuyên nghiệp, gật nhẹ. Overlay hậu kỳ ở góc khung: “Chi dự kiến +1 món” (correct spelling).
  **Thoại/VO:** (không thoại) · **Âm:** Bút ghi sột soạt.
* **Shot 3 · Hành động · 7s · CU → MCU → CU** · Trong khung: NG. Góc 1 (CU, 0–2s): nĩa xắn trọn miếng khai vị. Góc 2 (MCU, 2–5s): NG đưa miếng vào miệng, nhai nghiêm túc rồi gật đầu như duyệt hồ sơ. Góc 3 (CU, 5–7s): nĩa chạm đĩa trống, chỉ còn một nét sốt đỏ.
  **Thoại/VO:** (không thoại) · **Âm:** Nĩa chạm sứ, nhạc nhẹ.
* **Shot 4 · Hội thoại · 8s · MS** · Trong khung: NG + MN. MN cất bút và sổ vào túi tạp dề, kẹp menu P10 dưới nách, xoay người về phía bếp. NG đặt nĩa cạnh đĩa khai vị đã trống, lau miệng bằng khăn; miệng khép khi lời dẫn vang lên.
  **Thoại/VO:** NG VO: “Thêm một món. Sổ tiết kiệm sẽ phải nói chuyện với tôi sau.” · **Âm:** Khăn vải lau nhẹ.

**Cuối cảnh:** Đĩa khai vị P09 đã trống, chỉ còn nét sốt đỏ; NG đặt nĩa xuống cạnh đĩa, lau miệng bằng khăn; MN đứng bên phải bàn, kẹp menu, xoay người về phía bếp.

**Hệ quả:** Phóng khoáng +1. Tăng chi dự kiến; món gọi thêm ra sau C13.

### S04 · C04 — Hỏi bản cỡ lớn

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: nĩa NG lơ lửng trên miếng khai vị; MN đứng phải bàn, menu trên tay, mỉm cười chờ.

* **Shot 1 · Hội thoại · 10s · MCU → MCU** · Trong khung: NG + MN. Góc 1 (MCU, 0–5s): nĩa NG lơ lửng; tay trái NG giơ ngón cái và ngón trỏ đo một khoảng nhỏ xíu, hỏi nghiêm túc như hỏi thông số kỹ thuật. Góc 2 (MCU, 5–10s): MN giữ nét mặt chuyên nghiệp, lắc đầu nhẹ, trả lời.
  **Thoại/VO:** NG: “Món này có bản cỡ lớn không em?” MN: “Dạ, đây là bản đầy đủ ạ.” · **Âm:** Một nhịp im.
* **Shot 2 · Phản ứng · 5s · MCU** · Trong khung: NG. NG hạ tay xuống, gật chậm hai lần, mắt dán vào miếng khai vị, không nói gì.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc nhà hàng xa, một nhịp im.
* **Shot 3 · Hành động · 8s · CU → MCU → CU** · Trong khung: NG. Góc 1 (CU, 0–3s): NG dùng cạnh nĩa chia miếng khai vị thành hai nửa đều. Góc 2 (MCU, 3–6s): xiên cả hai nửa lên cùng một nĩa, đưa vào miệng, nhai kỹ. Góc 3 (CU, 6–8s): đĩa trống, chỉ còn một nét sốt đỏ.
  **Thoại/VO:** (không thoại) · **Âm:** Nĩa gõ nhẹ vào sứ.
* **Shot 4 · Hội thoại · 9s · MS** · Trong khung: NG + MN. NG đặt nĩa cạnh đĩa trống, lau miệng bằng khăn, khép miệng khi lời dẫn vang lên. MN kẹp menu P10, xoay người về phía bếp.
  **Thoại/VO:** NG VO: “Đầy đủ. Từ ‘đầy’ ở đây có vẻ mang nghĩa bóng.” · **Âm:** Khăn vải lau nhẹ.

**Cuối cảnh:** Đĩa khai vị P09 đã trống, chỉ còn nét sốt đỏ; NG đặt nĩa xuống cạnh đĩa, lau miệng bằng khăn; MN đứng bên phải bàn, kẹp menu, xoay người về phía bếp.

**Hệ quả:** Kỹ tính +1. Không gọi thêm; có thể chưa no.

### S05 · C05 — Gửi lời khen bếp

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: nĩa NG lơ lửng trên miếng khai vị; MN đứng phải bàn, menu trên tay, mỉm cười chờ.

* **Shot 1 · Phản ứng · 8s · CU** · Trong khung: NG. NG đưa miếng khai vị vào miệng, nhắm mắt nhai chậm như đang nếm rượu, khẽ gật đầu; MN đứng ngoài khung bên phải.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc nhẹ.
* **Shot 2 · Hội thoại · 11s · MCU → MCU** · Trong khung: NG + MN. Góc 1 (MCU, 0–6s): NG mở mắt, mỉm cười ấm áp, nói với MN. Góc 2 (MCU, 6–11s): MN cúi đầu cảm ơn, mắt sáng lên vì được khen.
  **Thoại/VO:** NG: “Tôi thử đúng thực đơn hôm nay. Nhờ em gửi lời khen bếp nhé.” MN: “Bếp sẽ rất vui ạ.” · **Âm:** Nhạc nhẹ.
* **Shot 3 · Hội thoại · 12s · CU → MS** · Trong khung: NG + MN. Góc 1 (CU, 0–5s): NG lau miệng bằng khăn, khép miệng khi lời dẫn vang lên. Góc 2 (MS, 5–12s): NG đặt nĩa cạnh đĩa đã trống; MN kẹp menu P10, gật đầu cười rồi xoay người về phía bếp.
  **Thoại/VO:** NG VO: “Ngon thật. Chỉ tiếc món hết trước khi lời khen kịp dứt.” · **Âm:** Khăn vải lau nhẹ.

**Cuối cảnh:** Đĩa khai vị P09 đã trống, chỉ còn nét sốt đỏ; NG đặt nĩa xuống cạnh đĩa, lau miệng bằng khăn; MN đứng bên phải bàn, kẹp menu, xoay người về phía bếp.

**Hệ quả:** Gần gũi +1. Trải nghiệm đúng thực đơn; có thể chưa no.

### S06 · C06 — Món chính và giỏ bánh

**Đầu cảnh** (= cuối C03/C04/C05 = H1): Đĩa khai vị P09 đã trống, chỉ còn nét sốt đỏ; NG đặt nĩa xuống cạnh đĩa, lau miệng bằng khăn; MN đứng bên phải bàn, kẹp menu, xoay người về phía bếp.

* **Shot 1 · Phản ứng · 6s · MS** · Trong khung: NG + MN. MN xoay hướng bếp bước nửa bước, dừng, quay lại nhấc đĩa khai vị trống bằng tay phải (menu P10 vẫn kẹp nách trái) rồi bước ra khỏi khung về phía bếp. Nĩa của NG nằm yên cạnh vị trí đĩa; NG gật cảm ơn.
  **Thoại/VO:** (không thoại) · **Âm:** Đĩa sứ nhấc lên, bước chân xa dần.
* **Shot 2 · Thiết lập · 8s · WS** · Trong khung: NG. Máy trượt chậm từ đèn thả vàng xuống bàn: NG ngồi một mình trước khăn trắng và ly nước P12; ghế đối diện trống; hậu cảnh vài khách không tên, mờ, không thoại. NG chỉnh nĩa thẳng hàng mép khăn, miệng khép (lời dẫn).
  **Thoại/VO:** NG VO: “Nhà hàng sang có luật: càng chờ lâu, món càng đáng giá.” · **Âm:** Tiếng dao nĩa xa, nhạc nhẹ.
* **Shot 3 · Hội thoại · 10s · MS → CU** · Trong khung: NG + MN. Góc 1 (MS, 0–6s): MN từ phải bước vào, tay phải đặt đĩa món chính P09 (miếng cá 4 cm giữa đĩa) trước NG, tay trái đặt giỏ bánh mì P11 (3 lát, khăn kem) giữa bàn, menu P10 kẹp nách trái; MN nói. Góc 2 (CU, 6–10s): mắt NG dõi theo miếng cá nhỏ xíu giữa đĩa Ø28 cm.
  **Thoại/VO:** MN: “Món chính và bánh mì dùng kèm ạ.” · **Âm:** Mây đan chạm bàn.
* **Shot 4 · Phản ứng · 7s · CU** · Trong khung: NG. NG nhìn đĩa cá, rồi nhìn giỏ bánh, mắt sáng lên đầy hy vọng như vừa thấy lối thoát.
  **Thoại/VO:** (không thoại) · **Âm:** Khăn kem sột soạt.
* **Shot 5 · Phản ứng · 8s · MS** · Trong khung: NG + MN. MN cúi nhẹ rồi lùi một bước, đứng bên phải bàn; NG nghiêng người về phía giỏ bánh, mắt dán vào ba lát bánh.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân lùi, nhạc nhẹ.

**Cuối cảnh:** MN lùi một bước, đứng bên phải bàn; NG nghiêng người về phía giỏ bánh.

### S07 · C07 — Đếm lát bánh mì

**Đầu cảnh** (= cuối C06): MN lùi một bước, đứng bên phải bàn; NG nghiêng người về phía giỏ bánh.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG. NG nghiêng sát giỏ, tay trái vén một góc khăn kem, tay phải đặt cạnh đĩa; mắt đảo qua từng lát bánh, môi mấp máy đếm thầm: một, hai, ba.
  **Thoại/VO:** (không thoại) · **Âm:** Khăn kem sột soạt.
* **Shot 2 · Hội thoại · 9s · MCU → CU** · Trong khung: NG. Góc 1 (MCU, 0–6s): NG nhìn giỏ như phát hiện kho báu, miệng khép (lời dẫn). Góc 2 (CU, 6–9s): ngón trỏ NG lơ lửng chỉ lần lượt từng lát để đếm nhịp, không chạm, không nhấc lát nào; ba lát nguyên vẹn.
  **Thoại/VO:** NG VO: “Cuối cùng cũng có thứ nhìn ra số lượng.” · **Âm:** Nhạc chờ.
* **Shot 3 · Hội thoại · 10s · MS → MCU** · Trong khung: NG + MN. Góc 1 (MS, 0–5s): MN ở mép phải bàn, menu P10 vẫn kẹp nách trái, tay phải đặt lên tay trái, nói lịch sự. Góc 2 (MCU, 5–10s): NG ngẩng lên mỉm cười, trả lời; MN lùi ra mép phải khung.
  **Thoại/VO:** MN: “Cô cần gì thêm cứ gọi em ạ.” NG: “Cảm ơn em, tôi cần suy nghĩ một chút.” · **Âm:** Nhạc chờ.
* **Shot 4 · Phản ứng · 8s · MCU** · Trong khung: NG. NG quay lại nhìn giỏ bánh 3 lát giữa bàn, hai tay đặt hai bên đĩa cá; MN đứng ngoài mép phải khung chờ (chỉ thấy vai áo). Máy push-in rất chậm; giữ khung này làm khung chờ chọn.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc chờ.

**Cuối cảnh:** Khung chờ chọn 2: NG nhìn giỏ bánh 3 lát giữa bàn, hai tay đặt hai bên đĩa; MN đứng ngoài mép phải khung chờ.

**[LỰA CHỌN 2: Giỏ bánh mì?]**

* **2A · Hỏi bánh tiếp thêm có miễn phí không** → S08 (Kỹ tính +1)
* **2B · Gọi một ly vang cho đúng điệu** → S09 (Phóng khoáng +1)
* **2C · Nhắn Thành gửi xe xong vào ăn cùng** → S10 (Gần gũi +1)

### S08 · C08 — Bánh tiếp thêm miễn phí

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG nhìn giỏ bánh 3 lát giữa bàn, hai tay đặt hai bên đĩa; MN đứng ngoài mép phải khung chờ.

* **Shot 1 · Hội thoại · 10s · MCU → MCU** · Trong khung: NG + MN. Góc 1 (MCU, 0–5s): NG giơ ngón trỏ phải chỉ vào giỏ bánh, hỏi như đang kiểm toán. Góc 2 (MCU, 5–10s): MN vào lại khung từ mép phải, gật đầu xác nhận quy định của quán.
  **Thoại/VO:** NG: “Bánh này tiếp thêm có tính tiền không?” MN: “Dạ, miễn phí ạ.” · **Âm:** Nhạc nhẹ.
* **Shot 2 · Phản ứng · 5s · MS** · Trong khung: NG + MN. MN cúi chào, lùi nửa bước rồi quay người đi về phía bếp, ra khỏi khung bên phải; NG nhìn theo cho đến khi chỉ còn mình cô trong khung.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân xa dần.
* **Shot 3 · Hội thoại · 9s · CU → MCU** · Trong khung: NG. Góc 1 (CU, 0–4s): NG lấy điện thoại P01 từ túi áo khoác bằng tay phải, mở ghi chú; overlay hậu kỳ trên màn hình: “Bánh tiếp thêm: miễn phí” (correct spelling). Góc 2 (MCU, 4–9s): NG gật, miệng khép (lời dẫn), úp điện thoại xuống cạnh ly nước P12; giỏ bánh vẫn đủ 3 lát, cô không lấy thêm.
  **Thoại/VO:** NG VO: “Miễn phí là mã giảm giá lớn nhất tôi từng được tặng.” · **Âm:** Điện thoại úp xuống bàn.
* **Shot 4 · Phản ứng · 8s · MS** · Trong khung: NG + TH. TH (sơ mi trắng, gile xám) bước vào từ phải khung, kéo ghế đối diện NG rồi ngồi xuống; NG ngẩng lên, gật chào. Trên bàn: giỏ bánh P11 đủ 3 lát giữa bàn, đĩa cá P09 chưa động, điện thoại NG úp cạnh ly nước; MN không còn trong khung.
  **Thoại/VO:** (không thoại) · **Âm:** Chân ghế kéo nhẹ, nhạc nhẹ.

**Cuối cảnh:** MN đã rời khung về phía bếp; giỏ bánh P11 đủ 3 lát giữa bàn; đĩa cá P09 chưa động; điện thoại NG úp cạnh ly nước; TH vừa bước vào từ phải khung, ngồi xuống ghế đối diện NG.

**Hệ quả:** Kỹ tính +1. Biết bánh được tiếp miễn phí; không tự lấy thêm trong cảnh.

### S09 · C09 — Gọi ly vang đỏ

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG nhìn giỏ bánh 3 lát giữa bàn, hai tay đặt hai bên đĩa; MN đứng ngoài mép phải khung chờ.

* **Shot 1 · Hội thoại · 8s · MCU → MS** · Trong khung: NG + MN. Góc 1 (MCU, 0–5s): NG ngẩng lên, giơ tay trái (đồng hồ dây nâu) gọi nhẹ, tự tin. Góc 2 (MS, 5–8s): MN từ mép phải bước vào, gật đầu, rút bút và sổ order nhỏ không logo từ túi tạp dề.
  **Thoại/VO:** NG: “Cho tôi một ly vang đỏ cho đúng điệu.” · **Âm:** Nhạc nhẹ.
* **Shot 2 · Phản ứng · 6s · MS** · Trong khung: NG + MN. MN ghi vào sổ, cúi chào, quay lui về phía bếp rồi ra khỏi khung bên phải; NG ngả nhẹ lưng ghế, vẻ hài lòng với chính mình.
  **Thoại/VO:** (không thoại) · **Âm:** Bút ghi, bước chân xa dần.
* **Shot 3 · Hội thoại · 10s · CU → MCU** · Trong khung: NG. Góc 1 (CU, 0–5s): NG lấy điện thoại P01 từ túi áo khoác, mở ứng dụng mã giảm giá; overlay hậu kỳ: “Mã giảm đồ uống: hết hạn hôm qua” (correct spelling). Góc 2 (MCU, 5–10s): NG thở ra, miệng khép (lời dẫn), úp điện thoại xuống cạnh ly nước P12; giỏ bánh đủ 3 lát giữa bàn.
  **Thoại/VO:** NG VO: “Một ly vang, bốn bữa cơm. Đúng điệu thì phải trả phí.” · **Âm:** Điện thoại úp xuống bàn.
* **Shot 4 · Phản ứng · 8s · MS** · Trong khung: NG + TH. TH (sơ mi trắng, gile xám) bước vào từ phải khung, kéo ghế đối diện NG rồi ngồi xuống; NG ngẩng lên, nháy mắt như chưa có chuyện gì. Trên bàn: giỏ bánh P11 đủ 3 lát giữa bàn, đĩa cá P09 chưa động, điện thoại NG úp cạnh ly nước; MN không còn trong khung.
  **Thoại/VO:** (không thoại) · **Âm:** Chân ghế kéo nhẹ, nhạc nhẹ.

**Cuối cảnh:** MN đã rời khung về phía bếp; giỏ bánh P11 đủ 3 lát giữa bàn; đĩa cá P09 chưa động; điện thoại NG úp cạnh ly nước; TH vừa bước vào từ phải khung, ngồi xuống ghế đối diện NG.

**Hệ quả:** Phóng khoáng +1. Ly vang mang ra sau C13, không xuất hiện trong cảnh chung.

### S10 · C10 — Mời Thành ăn cùng

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG nhìn giỏ bánh 3 lát giữa bàn, hai tay đặt hai bên đĩa; MN đứng ngoài mép phải khung chờ.

* **Shot 1 · Hội thoại · 10s · MCU → MS** · Trong khung: NG + MN. Góc 1 (MCU, 0–5s): NG liếc ghế đối diện đang trống rồi nói với MN (ngoài khung phải). Góc 2 (MS, 5–10s): MN bối rối nhưng lịch sự, mỉm cười nhìn chiếc ghế trống; NG tay phải lấy điện thoại P01 từ túi áo khoác.
  **Thoại/VO:** NG: “Ăn một mình sang quá, phí cả cái bàn.” · **Âm:** Nhạc nhẹ.
* **Shot 2 · Hành động · 7s · CU → MCU → CU** · Trong khung: NG. Góc 1 (CU, 0–2s): ngón cái gõ, overlay hậu kỳ “Mời anh vào ăn” (correct spelling) rồi xóa. Góc 2 (MCU, 2–4s): NG mím môi nghĩ, rồi gật. Góc 3 (CU, 4–7s): overlay “Gửi xe xong vào ăn với tôi” (correct spelling), ngón cái bấm gửi.
  **Thoại/VO:** (không thoại) · **Âm:** Gõ phím, ting gửi tin.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + MN. NG úp điện thoại xuống cạnh ly nước P12; MN cúi chào, quay lui về phía bếp rồi ra khỏi khung bên phải.
  **Thoại/VO:** (không thoại) · **Âm:** Điện thoại úp xuống bàn, bước chân xa dần.
* **Shot 4 · Phản ứng · 8s · MS** · Trong khung: NG + TH. Vài giây sau TH (sơ mi trắng, gile xám) bước vào từ phải khung, kéo ghế đối diện NG rồi ngồi xuống; NG mỉm cười đón như người nhà. Trên bàn: giỏ bánh P11 đủ 3 lát giữa bàn, đĩa cá P09 chưa động, điện thoại NG úp cạnh ly nước; MN không còn trong khung.
  **Thoại/VO:** (không thoại) · **Âm:** Chân ghế kéo nhẹ, nhạc nhẹ.

**Cuối cảnh:** MN đã rời khung về phía bếp; giỏ bánh P11 đủ 3 lát giữa bàn; đĩa cá P09 chưa động; điện thoại NG úp cạnh ly nước; TH vừa bước vào từ phải khung, ngồi xuống ghế đối diện NG.

**Hệ quả:** Gần gũi +1. TH được mời ăn cùng như người nhà.

### S11 · C11 — Thành hỏi về món chính

**Đầu cảnh** (= cuối C08/C09/C10 = H2): MN đã rời khung về phía bếp; giỏ bánh P11 đủ 3 lát giữa bàn; đĩa cá P09 chưa động; điện thoại NG úp cạnh ly nước; TH vừa bước vào từ phải khung, ngồi xuống ghế đối diện NG.

* **Shot 1 · Phản ứng · 6s · MS** · Trong khung: NG + TH. TH vừa ngồi xuống ghế đối diện, chỉnh vạt gile; NG xoay đĩa cá P09 nửa vòng bằng hai đầu ngón tay, nghiêng đầu ngắm như giám khảo. Giỏ bánh đủ 3 lát giữa bàn, điện thoại NG úp cạnh ly nước.
  **Thoại/VO:** (không thoại) · **Âm:** Sứ xoay nhẹ trên khăn bàn.
* **Shot 2 · Phản ứng · 5s · CU** · Trong khung: TH. TH: mắt đi từ miếng cá 4 cm giữa đĩa sang giỏ bánh rồi sang NG; khóe miệng giữ nghiêm, một nhịp dừng.
  **Thoại/VO:** (không thoại) · **Âm:** Nhạc tạm ngắt.
* **Shot 3 · Hội thoại · 12s · MCU → MCU** · Trong khung: TH + NG. Góc 1 (MCU, 0–5s): TH hỏi thận trọng, giọng lịch sự. Góc 2 (MCU, 5–12s): NG ngắm đĩa với vẻ chuyên gia, nghiêm túc đáp.
  **Thoại/VO:** TH: “Cô chủ thấy món ăn thế nào?” NG: “Thanh lịch. Là cách nói lịch sự của từ ‘nhỏ’.” · **Âm:** Nhạc tạm ngắt.
* **Shot 4 · Phản ứng · 7s · MCU** · Trong khung: TH. TH cố nín cười: ngoảnh nhìn đèn thả, rồi liếc giỏ bánh, nuốt khan khi tưởng không ai thấy. Giỏ vẫn đủ 3 lát.
  **Thoại/VO:** (không thoại) · **Âm:** Hơi thở nén, nhạc nhà hàng xa.
* **Shot 5 · Hành động · 8s · MS → CU** · Trong khung: NG + TH. Góc 1 (MS, 0–4s): NG cầm nĩa lên, TH nhìn theo. Góc 2 (CU, 4–8s): nĩa xắn một góc miếng cá, lơ lửng trên đĩa; NG khép miệng (lời dẫn).
  **Thoại/VO:** NG VO: “Tám bữa cơm một miếng cá. Tôi sẽ nhai cho đủ tám bữa.” · **Âm:** Nĩa chạm sứ.

**Cuối cảnh:** NG cầm nĩa lên, xắn một góc miếng cá.

### S12 · C12 — No thì chưa chắc

**Đầu cảnh** (= cuối C11): NG cầm nĩa lên, xắn một góc miếng cá.

* **Shot 1 · Phản ứng · 6s · CU** · Trong khung: NG. NG đưa nĩa cá vào miệng, nhắm mắt nhai chậm, gật gù, khóe môi cười tự tin. Trên đĩa còn khoảng ba phần tư miếng cá.
  **Thoại/VO:** (không thoại) · **Âm:** Nhai khẽ.
* **Shot 2 · Hội thoại · 10s · MCU → MCU** · Trong khung: NG + TH. Góc 1 (MCU, 0–6s): NG mở mắt, cười tự tin, nói như một nhà phê bình. Góc 2 (MCU, 6–10s): TH cố giữ mặt nghiêm, gật đầu.
  **Thoại/VO:** NG: “Ngon hay không phải thử. No thì chưa chắc.” TH: “Tôi cũng nghĩ vậy, cô chủ.” · **Âm:** Sting.
* **Shot 3 · Phản ứng · 7s · CU** · Trong khung: NG. NG dùng nĩa dịch phần cá còn lại ra chính giữa đĩa cho cân đối, rồi ngắm thành quả như đĩa vẫn còn đầy.
  **Thoại/VO:** (không thoại) · **Âm:** Nĩa gõ nhẹ vào sứ.
* **Shot 4 · Hội thoại · 9s · MCU** · Trong khung: NG. NG ngả nhẹ lưng ghế, mắt lướt quanh những bàn mờ hậu cảnh, miệng khép (lời dẫn).
  **Thoại/VO:** NG VO: “Ở đây người ta bán không gian. Món ăn chỉ là tiền thuê chỗ.” · **Âm:** Nhạc nhà hàng xa.
* **Shot 5 · Phản ứng · 6s · MS** · Trong khung: NG + TH. NG đặt nĩa xuống cạnh đĩa; ánh mắt chuyển sang giỏ bánh 3 lát giữa bàn rồi sang TH; TH ngẩng lên bắt gặp ánh mắt, hơi cứng người.
  **Thoại/VO:** (không thoại) · **Âm:** Nĩa đặt xuống khẽ.

**Cuối cảnh:** NG đặt nĩa xuống, ánh mắt chuyển sang giỏ bánh rồi sang TH.

### KẾT CỤC TẬP 03

#### END_TAP03 · KẾT TẬP 03 – Đừng bỏ phí bánh *(kết tập, nối sang tập sau)*

**Đầu cảnh** (= cuối C12): NG đặt nĩa xuống, ánh mắt chuyển sang giỏ bánh rồi sang TH.

* **Shot 1 · Hội thoại · 8s · MS → MCU** · Trong khung: NG + TH. Góc 1 (MS, 0–5s): NG dùng hai ngón tay đẩy nhẹ giỏ bánh P11 về phía TH, nói với giọng ân cần. Góc 2 (MCU, 5–8s): TH nhìn giỏ, ngập ngừng, rồi nhìn NG.
  **Thoại/VO:** NG: “Anh nhớ ăn bánh. Đừng bỏ phí!” · **Âm:** Mây đan trượt trên khăn.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: TH. Cận bàn tay TH: ngón tay lơ lửng qua ba lát bánh, chọn một lát, nhấc lên; giỏ còn hai lát.
  **Thoại/VO:** (không thoại) · **Âm:** Khăn kem khẽ động.
* **Shot 3 · Kết · 12s · MS** · Trong khung: NG + TH. TH cắn lát bánh, tiếng giòn rụm; giỏ P11 còn 2 lát; NG gật gù hài lòng, hai tay đan trước người trên bàn, miệng khép (lời dẫn). Giữ khung cuối hai giây.
  **Thoại/VO:** NG VO: “Tối nay tôi học được một điều: nhỏ cũng có cái giá của nó.” · **Âm:** Bánh giòn, nhạc chốt.

**Cuối cảnh:** Khung kết tập: TH cắn lát bánh; giỏ còn 2 lát; NG gật gù hài lòng, hai tay đan trước người trên bàn.

**Móc nối:** Tập 04 mở bằng hai tay NG cầm tờ hóa đơn điện, khớp với tư thế hai tay đan trước người ở khung cuối C13.

---

## PHỤ LỤC SẢN XUẤT

### Đạo cụ

* **P09 • Đĩa sứ Ø28 cm** — Ba trạng thái, mỗi trạng thái một ảnh tham chiếu: (1) khai vị — một miếng nhỏ, sốt đỏ một nét, lá xanh (C01–C02); (2) trống, còn nét sốt (H1); (3) món chính — miếng cá 4 cm giữa đĩa (từ C06; C12 NG ăn một nĩa, cá còn ba phần tư).
* **P10 • Menu** — Bìa xanh rêu 20 × 30 cm, chữ không đọc được, giá chèn overlay; MN cầm.
* **P11 • Giỏ bánh mì** — Mây đan Ø20 cm, khăn kem, 3 lát bánh; đặt giữa bàn ở C06, đủ 3 lát đến C13 thì TH lấy 1 lát.
* **P12 • Ly nước** — Thủy tinh trong 250 ml, nước ngang 2/3, không đổi mức suốt tập.
* **P01 • Điện thoại** — Vỏ xanh bạc hà 15 × 7,2 cm, xước nhẹ; mọi chữ trên màn hình là overlay hậu kỳ, không tạo shot riêng. Dùng lại toàn mùa.
* **P20 • Túi vải canvas** — Màu kem 38 × 40 cm, quai dài, hơi sờn; NG mang suốt mùa; khoác vai trái khi đi, móc lưng ghế hoặc đặt trên ghế khi ngồi.

### Ghi chú lệch chuẩn

* Mọi lựa chọn đều hội tụ (H1/H2); giá trị của lựa chọn nằm ở 3 bộ đếm trục, được đọc ở chữ tóm tắt cuối tập và ở 3 kết mùa (tập 06). Công cụ kiểm tra có thể báo `FAKE?` cho các lựa chọn hội tụ: đó là thông tin, không phải lỗi.
* Nhãn kết (Kỹ tính / Phóng khoáng / Gần gũi) do người viết đặt, không có kết True/Bad.

# Nếu tôi trở thành phú bà — TẬP 04 · Biệt thự 20 phòng, ngủ một phòng

> Sinh tự động từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri tôi trở thành phú bà/_nguon/build_phu_ba.py` (cùng nguồn với `04_Tap_04.docx`). Sửa trong `_nguon/tap04.py` rồi chạy lại, không sửa tay file này. Mỗi cảnh là một hậu kỳ; shot list đầy đủ nằm trong từng cảnh.

**Thể loại:** Sitcom tương tác đời thường · live-action 9:16 · cinematic storyteller

**Cơ chế:** 2 điểm chọn × 3 lựa chọn (mỗi lựa chọn +1 vào một trục Kỹ tính / Phóng khoáng / Gần gũi), các nhánh hội tụ ở H1/H2 · 13 cảnh (hậu kỳ) / 55 shot / 2 điểm chọn / 6 nhánh / 9 tổ hợp / 421s footage. Một lượt chơi: ngắn nhất 284s, trung vị 286s, dài nhất 289s (chưa tính thời gian chờ chọn); lựa chọn đầu tiên ở giây 42.

**Nối từ tập trước:** Chữ “Ngày 1 tháng sau”. NG (đồ mặc nhà) ngồi sofa kem BG05, hai tay vừa rút hóa đơn điện P13 khỏi phong bì, khớp tư thế hai tay đan trước người ở khung cuối E03-C13.

### Sơ đồ phân nhánh TẬP 04 · Biệt thự 20 phòng, ngủ một phòng
```mermaid
flowchart TD
    S01["S01 · C01 · Hóa đơn mười tám triệu"] --> S02["S02 · C02 · Ai đang ăn điện?"]
    S02 --> CH1{"LỰA CHỌN 1: Hóa đơn 18 triệu?"}
    CH1 -->|"1A · Đo điện từng khu, kể cả tủ lạnh · Kỹ tính +1"| S03["S03 · C03 · Đo điện từng khu"]
    S03 --> S06["S06 · C06 · Bảng điều khiển chế độ tự động"]
    CH1 -->|"1B · Giữ tiện nghi, coi như học phí làm giàu · Phóng khoáng +1"| S04["S04 · C04 · Học phí làm giàu"]
    S04 --> S06
    CH1 -->|"1C · Hỏi anh Hải ca đêm có đủ đèn không · Gần gũi +1"| S05["S05 · C05 · Hỏi anh Hải ca đêm"]
    S05 --> S06
    S06 --> S07["S07 · C07 · Nhớ cả tháng tắt đèn"]
    S07 --> CH2{"LỰA CHỌN 2: Đèn trong nhà?"}
    CH2 -->|"2A · Bật chế độ tự động toàn nhà · Phóng khoáng +1"| S08["S08 · C08 · Bật tự động toàn nhà"]
    S08 --> S11["S11 · C11 · Phòng thứ hai mươi"]
    CH2 -->|"2B · Dán giấy nhắc tắt đèn khắp nhà · Kỹ tính +1"| S09["S09 · C09 · Giấy nhắc tắt đèn"]
    S09 --> S11
    CH2 -->|"2C · Giao anh Hải quyết theo sổ kỹ thuật · Gần gũi +1"| S10["S10 · C10 · Giao anh Hải quyết"]
    S10 --> S11
    S11 --> S12["S12 · C12 · Tủ đông chạy cả tháng"]
    S12 --> END_TAP04(["KẾT TẬP 04 · Kho chiến lược"])
```

### Tuyến nhân vật

**NG • Đỗ Bảo Ngọc** — Nữ, 25 tuổi, 163 cm, dáng người cân đối hơi nhỏ, vai mềm, da sáng trung tính, mặt oval, má tròn nhẹ, mắt nâu hạnh nhân, mũi nhỏ, môi hồng tự nhiên; tóc đen dài qua vai 8 cm, ngôi lệch trái, buộc thấp, một nốt ruồi nhỏ dưới mắt trái. Giọng nữ trung sáng, nói nhanh khi phấn khích, dừng nửa nhịp trước câu chốt; tiết kiệm, thông minh, biết lắng nghe. Muốn làm chủ tiền chứ không bị tiền làm chủ. Bí mật hài: vẫn lưu mọi mã giảm giá. Sau thủ tục thừa kế là chủ sở hữu kiêm Chủ tịch công ty TNHH Sơn Lâm. Đồng hồ dây nâu tay trái, không đổi nốt ruồi, tóc hay tỷ lệ mặt.

**HA • Nguyễn Hữu Hải** — Nam, 42 tuổi, 170 cm, dáng chắc, da ngăm, mặt vuông, tóc ngắn điểm bạc ở thái dương, mắt nâu, không râu. Kỹ thuật viên vận hành biệt thự từ thời ông Sơn; thực tế, ưu tiên an toàn, nói thẳng nhưng nhã nhặn. Giọng nam trầm, hơi khàn. Muốn hệ thống chạy ổn định; luôn giữ sổ ghi lỗi kỹ thuật riêng (P24, dùng ở tập 04).

**TH • Lê Đức Thành** — Nam, 29 tuổi, 180 cm, thân hình gọn, vai thẳng, da ngăm nhẹ, mặt dài, mắt nâu, lông mày thẳng, tóc đen ngắn rẽ phải, không râu. Trợ lý riêng của ông Lâm Bảo Sơn, được giữ lại theo di chúc; chuyên nghiệp, quan sát sắc bén, phản ứng hài bằng ánh mắt và khoảng dừng. Giọng nam trung trầm. Muốn có môi trường làm việc ổn định; bí mật: cũng mê săn sale, có một kệ mì riêng trong kho (lộ ra ở tập 04). Đồng hồ kim loại tay trái, luôn lịch sự.

**Trang phục khóa:** NG: bộ mặc nhà cotton hồng đất, dép nâu. HA: đồng phục kỹ thuật xanh navy, giày đen. TH: sơ mi trắng xắn tay.

**BG05** — Phòng sinh hoạt biệt thự 7 × 8 m, sofa kem trái, bàn gỗ giữa, cửa ra hành lang bên phải, cửa kính hậu cảnh. Ánh sáng chiều dịu. Chỉ NG + HA.

**BG06** — Hành lang 2,2 × 12 m, đèn âm trần, đèn an toàn sát chân tường luôn bật, cửa phòng hai bên, bảng điều khiển P15 và công tắc đèn trang trí trên tường, cầu thang ở cuối bên trái; cánh cửa cuối hành lang dán nhãn “KHO” (correct spelling). C06–C10 chỉ NG + HA; C11–C13 chỉ NG + TH.

**H1 (cuối C03/C04/C05 = đầu C06):** NG đặt hóa đơn P13 lại trên bàn, cầm điều khiển đèn P14, đứng dậy đi theo HA; HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.

**H2 (cuối C08/C09/C10 = đầu C11):** HA đã rời khung, đi về phía cầu thang cuối hành lang bên trái; NG đứng một mình cạnh công tắc đèn trang trí trên tường hành lang, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung.

### S01 · C01 — Hóa đơn mười tám triệu

**Đầu cảnh** (nối từ tập trước): BG05, ánh sáng chiều. NG ngồi sofa kem bên trái, hai tay cầm hóa đơn P13 vừa rút khỏi phong bì; điều khiển đèn P14 nằm trên bàn.

* **Shot 1 · Hook · 5s · CU** · Trong khung: NG. NG nhấc hóa đơn P13 sát mặt, overlay hậu kỳ “18.400.000 đ”, mắt mở to, hai tay hơi run làm giấy rung.
  **Thoại/VO:** NG: “Mười tám triệu… tiền điện hay tiền thuê nhà?” · **Âm:** Giấy rung.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG hạ hóa đơn xuống ngang mặt, ngón tay chạy dọc các dòng, môi mấp máy tính nhẩm; overlay hậu kỳ nhỏ “≈ 600 bữa cơm” hiện cạnh con số; NG ngừng tay, chớp mắt một nhịp.
  **Thoại/VO:** (không thoại) · **Âm:** Ngón tay gõ giấy.
* **Shot 3 · Thiết lập · 8s · MS** · Trong khung: NG + HA. Máy lùi chậm từ NG ra khung BG05: NG ngồi sofa kem bên trái, hạ hóa đơn xuống ngang ngực, quay đầu sang phải; điều khiển đèn P14 vẫn nằm trên bàn. HA (máy đo P16 cầm tay, sổ P24 kẹp nách) bước vào khung từ phải, dừng cạnh bàn.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân.

**Cuối cảnh:** NG hạ hóa đơn xuống ngang ngực, quay đầu sang phải; HA (máy đo P16 cầm tay, sổ P24 kẹp nách) bước vào khung từ phải, dừng cạnh bàn.

### S02 · C02 — Ai đang ăn điện?

**Đầu cảnh** (= cuối C01): NG hạ hóa đơn xuống ngang ngực, quay đầu sang phải; HA (máy đo P16 cầm tay, sổ P24 kẹp nách) bước vào khung từ phải, dừng cạnh bàn.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–5s): NG ngồi sofa chìa hóa đơn về phía HA, ngón tay gõ lên con số. Góc 2 (CU, 5–9s): HA nhìn con số, giữ máy đo ngang ngực, giải thích từ tốn.
  **Thoại/VO:** NG: “In nhầm số không rồi hả?” HA: “Hồ bơi, điều hòa, đèn trang trí chạy cùng lúc ạ.” · **Âm:** Ambience.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG tay trái vẫn giữ hóa đơn; cô ngước lên đèn trần, rồi nhìn sang cửa kính hậu cảnh, nhẩm đếm từng thứ trên đầu ngón tay phải; đếm xong cô nhìn lại bàn tay mình như nhìn một bản hóa đơn khác.
  **Thoại/VO:** (không thoại) · **Âm:** Chuông gió xa.
* **Shot 3 · Hội thoại · 8s · MS** · Trong khung: NG + HA. NG khép miệng, diễn bằng mắt; cô giơ hóa đơn chỉ con số lần nữa. HA đứng phải cạnh bàn, máy đo cầm ngang ngực; điều khiển P14 vẫn trên bàn. Khung giữ nhẹ chờ lựa chọn.
  **Thoại/VO:** NG VO: “Hai mươi phòng, mình ngủ đúng một phòng.” · **Âm:** Ambience.

**Cuối cảnh:** Khung chờ chọn 1: NG ngồi sofa, giơ hóa đơn chỉ con số; HA đứng phải cạnh bàn, máy đo cầm ngang ngực; điều khiển P14 trên bàn.

**[LỰA CHỌN 1: Hóa đơn 18 triệu?]**

* **1A · Đo điện từng khu, kể cả tủ lạnh** → S03 (Kỹ tính +1)
* **1B · Giữ tiện nghi, coi như học phí làm giàu** → S04 (Phóng khoáng +1)
* **1C · Hỏi anh Hải ca đêm có đủ đèn không** → S05 (Gần gũi +1)

### S03 · C03 — Đo điện từng khu

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG ngồi sofa, giơ hóa đơn chỉ con số; HA đứng phải cạnh bàn, máy đo cầm ngang ngực; điều khiển P14 trên bàn.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–6s): NG chỉ từng mục trên hóa đơn: hồ bơi, điều hòa, đèn trang trí, rồi gõ ngón tay xuống dòng cuối. Góc 2 (CU, 6–10s): HA gài máy đo vào thắt lưng, rút sổ P24 mở ra, ngập ngừng khi nghe tới tủ lạnh.
  **Thoại/VO:** NG: “Đo từng khu nhé. Tủ lạnh cũng đo.” HA: “Tủ lạnh cũng đo ạ?” · **Âm:** Bút mở nắp.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: HA. HA ghi vào sổ, bút dừng giữa dòng, anh nhíu mày rồi gật đầu chậm; gập sổ lại, kẹp vào nách.
  **Thoại/VO:** (không thoại) · **Âm:** Bút ghi.
* **Shot 3 · Hành động · 7s · CU → MS → MCU** · Trong khung: NG + HA. Góc 1 (CU, 0–2s): tay NG đặt hóa đơn P13 xuống bàn. Góc 2 (MS, 2–5s): NG với lấy điều khiển P14 trên bàn. Góc 3 (MCU, 5–7s): NG đứng dậy khỏi sofa, HA xoay người sẵn về phía cửa hành lang.
  **Thoại/VO:** (không thoại) · **Âm:** Sofa lún.
* **Shot 4 · Thiết lập · 9s · MS** · Trong khung: NG + HA. Máy đi ngang theo hai người: hóa đơn P13 nằm trên bàn ở rìa trái khung; NG cầm điều khiển P14 bước theo HA, HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.
  **Thoại/VO:** NG: “Tủ lạnh nhà này ăn điện bằng mấy tô phở nhỉ?” · **Âm:** Bước chân.

**Cuối cảnh:** NG đặt hóa đơn P13 lại trên bàn, cầm điều khiển đèn P14, đứng dậy đi theo HA; HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.

**Hệ quả:** Kỹ tính +1. Cần thời gian đo; chưa cam kết giảm hóa đơn.

### S04 · C04 — Học phí làm giàu

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG ngồi sofa, giơ hóa đơn chỉ con số; HA đứng phải cạnh bàn, máy đo cầm ngang ngực; điều khiển P14 trên bàn.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–5s): NG thở ra một hơi dài, ngả lưng sofa, phẩy tay nhẹ. Góc 2 (CU, 5–9s): HA gài máy đo vào thắt lưng, kẹp sổ nách, gật đầu lịch sự.
  **Thoại/VO:** NG: “Thôi, coi như học phí làm giàu.” HA: “Giữ hồ bơi thì điện vẫn cao ạ.” · **Âm:** Nhạc nhẹ.
* **Shot 2 · Phản ứng · 7s · MCU** · Trong khung: NG. NG vuốt tờ hóa đơn P13 cho phẳng, ngón tay cứ trượt lại con số như muốn xóa đi, rồi bỏ cuộc; liếc cái điều khiển trên bàn.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.
* **Shot 3 · Hành động · 8s · CU → MS → MCU** · Trong khung: NG + HA. Góc 1 (CU, 0–2s): NG đặt hóa đơn xuống bàn, vỗ nhẹ lên nó. Góc 2 (MS, 2–5s): tay NG nhấc điều khiển P14. Góc 3 (MCU, 5–8s): NG đứng dậy khỏi sofa, HA gật đầu quay về phía cửa hành lang.
  **Thoại/VO:** (không thoại) · **Âm:** Sofa lún.
* **Shot 4 · Thiết lập · 7s · MS** · Trong khung: NG + HA. Máy đi ngang theo hai người: hóa đơn P13 nằm trên bàn ở rìa trái khung; NG cầm điều khiển P14 bước theo HA, HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân.

**Cuối cảnh:** NG đặt hóa đơn P13 lại trên bàn, cầm điều khiển đèn P14, đứng dậy đi theo HA; HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.

**Hệ quả:** Phóng khoáng +1. Giữ tiện nghi; chi phí vẫn cao.

### S05 · C05 — Hỏi anh Hải ca đêm

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG ngồi sofa, giơ hóa đơn chỉ con số; HA đứng phải cạnh bàn, máy đo cầm ngang ngực; điều khiển P14 trên bàn.

* **Shot 1 · Hội thoại · 10s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–5s): NG ngồi sofa, nghiêng người hỏi HA, hóa đơn P13 đặt hờ trên đầu gối. Góc 2 (CU, 5–10s): HA bất ngờ, gài máy đo vào thắt lưng, mỉm cười.
  **Thoại/VO:** NG: “Ca đêm anh đủ đèn làm việc chứ?” HA: “Đèn an toàn luôn bật ạ.” · **Âm:** Ambience.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: HA. HA khựng lại, siết nhẹ cuốn sổ P24 kẹp nách; anh gãi sau gáy, mỉm cười như chưa ai từng hỏi anh câu đó.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng thở.
* **Shot 3 · Hành động · 8s · CU → MS → MCU** · Trong khung: NG + HA. Góc 1 (CU, 0–2s): NG đặt hóa đơn P13 lên bàn. Góc 2 (MS, 2–5s): NG cầm điều khiển P14; HA đưa tay chỉ về phía hành lang. Góc 3 (MCU, 5–8s): NG đứng dậy khỏi sofa.
  **Thoại/VO:** (không thoại) · **Âm:** Sofa lún.
* **Shot 4 · Thiết lập · 9s · MS** · Trong khung: NG + HA. Máy đi ngang theo hai người: hóa đơn P13 nằm trên bàn ở rìa trái khung; NG cầm điều khiển P14 bước theo HA, HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.
  **Thoại/VO:** NG: “Đêm nay anh ăn gì chưa?” · **Âm:** Bước chân.

**Cuối cảnh:** NG đặt hóa đơn P13 lại trên bàn, cầm điều khiển đèn P14, đứng dậy đi theo HA; HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.

**Hệ quả:** Gần gũi +1. HA tin chủ mới hơn; an toàn được ưu tiên trước tiết kiệm.

### S06 · C06 — Bảng điều khiển chế độ tự động

**Đầu cảnh** (= cuối C03/C04/C05 = H1): NG đặt hóa đơn P13 lại trên bàn, cầm điều khiển đèn P14, đứng dậy đi theo HA; HA đi trước về phía cửa hành lang bên phải khung; cả hai bước trái → phải.

* **Shot 1 · Thiết lập · 8s · WS** · Trong khung: NG + HA. Cắt khớp hành động sang hành lang BG06, cùng hướng bước trái → phải; máy lùi dọc hành lang dài 12 m: đèn an toàn sát chân tường sáng, cửa phòng hai bên, cánh cửa “KHO” (correct spelling) nhỏ xíu ở cuối. NG cầm điều khiển P14 bước theo HA.
  **Thoại/VO:** (không thoại) · **Âm:** Vang hành lang.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–6s): HA dừng trước bảng điều khiển P15, chỉ biểu tượng “AUTO” (overlay hậu kỳ). Góc 2 (CU, 6–10s): NG nhìn bảng, ngón tay gõ vào điều khiển P14.
  **Thoại/VO:** HA: “Đèn có chế độ tự động, cô chưa biết ạ?” NG: “Tự động là… không cần đi tắt đèn?” · **Âm:** Vang hành lang.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + HA. NG bấm bừa điều khiển P14, đèn trang trí hành lang nháy tắt rồi bật; HA nhìn đèn nháy, giữ nét mặt lịch sự nhưng bối rối.
  **Thoại/VO:** (không thoại) · **Âm:** Tách tách.
* **Shot 4 · Hội thoại · 8s · MS** · Trong khung: HA + NG. HA đứng cạnh bảng P15, giải thích bình thản; NG nghe, mắt vẫn dán vào bảng.
  **Thoại/VO:** HA: “Từ hôm cô về, chưa ai đụng vào bảng này.” · **Âm:** Vang hành lang.
* **Shot 5 · Phản ứng · 7s · MCU** · Trong khung: NG. NG dừng trước bảng, nhìn điều khiển trong tay rồi nhìn bảng.
  **Thoại/VO:** (không thoại) · **Âm:** Hum nhẹ của bảng.

**Cuối cảnh:** NG dừng trước bảng, nhìn điều khiển trong tay rồi nhìn bảng.

### S07 · C07 — Nhớ cả tháng tắt đèn

**Đầu cảnh** (= cuối C06): NG dừng trước bảng, nhìn điều khiển trong tay rồi nhìn bảng.

* **Shot 1 · Hội thoại · 9s · MCU** · Trong khung: NG. NG nhìn điều khiển rồi nhìn bảng; ánh mắt liếc xuống đôi dép nâu như nhớ lại từng lượt đi bộ tắt đèn các phòng. NG khép miệng khi VO, diễn bằng mắt.
  **Thoại/VO:** NG VO: “Mình đã đi tắt đèn bằng chân suốt cả tháng.” · **Âm:** Nhạc chờ.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: HA + NG. Góc 1 (MS, 0–6s): HA ở mép phải khung, giải thích. Góc 2 (CU, 6–10s): NG ngước lên, nghiêng đầu.
  **Thoại/VO:** HA: “Cô cài giờ một lần, đèn tự lo phần còn lại ạ.” NG: “Đèn tự lo? Vậy tôi lo gì?” · **Âm:** Hum nhẹ của bảng.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + HA. NG nghiêng người nhìn công tắc đèn trang trí trên tường cạnh bảng, đưa ngón tay chạm rồi rụt lại; HA gài máy đo P16 vào thắt lưng, đặt tay cạnh bảng.
  **Thoại/VO:** (không thoại) · **Âm:** Nhịp thở.
* **Shot 4 · Hội thoại · 8s · MS** · Trong khung: NG + HA. NG giơ điều khiển ngang ngực, ngón cái treo trên nút, nhìn HA; HA đứng phải, tay đặt cạnh bảng điều khiển, sổ P24 kẹp nách; khung giữ nhẹ chờ lựa chọn. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Mỗi nút bấm xuống đều thêm một dòng vào hóa đơn.” · **Âm:** Nhạc chờ.

**Cuối cảnh:** Khung chờ chọn 2: NG giơ điều khiển ngang ngực, ngón cái treo trên nút; HA đứng phải, tay đặt cạnh bảng điều khiển, sổ P24 kẹp nách.

**[LỰA CHỌN 2: Đèn trong nhà?]**

* **2A · Bật chế độ tự động toàn nhà** → S08 (Phóng khoáng +1)
* **2B · Dán giấy nhắc tắt đèn khắp nhà** → S09 (Kỹ tính +1)
* **2C · Giao anh Hải quyết theo sổ kỹ thuật** → S10 (Gần gũi +1)

### S08 · C08 — Bật tự động toàn nhà

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG giơ điều khiển ngang ngực, ngón cái treo trên nút; HA đứng phải, tay đặt cạnh bảng điều khiển, sổ P24 kẹp nách.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–5s): NG giơ điều khiển lên, gật dứt khoát. Góc 2 (CU, 5–9s): HA quay sang bảng P15, ngón tay đặt lên màn hình.
  **Thoại/VO:** NG: “Bật tự động toàn nhà giúp tôi.” HA: “Có sẵn rồi, không tốn lắp đặt ạ.” · **Âm:** Bíp.
* **Shot 2 · Hành động · 7s · CU → MS → WS** · Trong khung: HA. Góc 1 (CU, 0–2s): ngón tay HA bấm cài đặt trên bảng P15. Góc 2 (MS, 2–5s): HA bấm tiếp, màn hình sáng biểu tượng “AUTO” (overlay hậu kỳ). Góc 3 (WS, 5–7s): hành lang, đèn trang trí ở các khu trống tắt dần từng cửa.
  **Thoại/VO:** (không thoại) · **Âm:** Bíp bíp.
* **Shot 3 · Phản ứng · 6s · MCU** · Trong khung: NG. NG nhìn đèn tắt dần, tay không cầm điều khiển vô thức đưa lên định bấm công tắc tường rồi khựng lại, hạ xuống; cô bặm môi giấu cười.
  **Thoại/VO:** (không thoại) · **Âm:** Tách tách xa.
* **Shot 4 · Hội thoại · 8s · MS → WS** · Trong khung: NG + HA. Góc 1 (MS, 0–3s): HA gật đầu chào NG. Góc 2 (WS, 3–8s): HA đi về phía cầu thang cuối hành lang bên trái, ra khỏi khung; NG một mình bước tới cạnh công tắc đèn trang trí, điều khiển P14 trong tay.
  **Thoại/VO:** HA: “Cô cần thì cứ gọi tôi ạ.” · **Âm:** Bước chân xa.
* **Shot 5 · Phản ứng · 5s · WS** · Trong khung: NG + TH. Hành lang BG06: NG đứng một mình cạnh công tắc đèn trang trí, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung; HA đã khuất ở cầu thang cuối hành lang bên trái.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân xa.

**Cuối cảnh:** HA đã rời khung, đi về phía cầu thang cuối hành lang bên trái; NG đứng một mình cạnh công tắc đèn trang trí trên tường hành lang, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung.

**Hệ quả:** Phóng khoáng +1. Tiện lợi; hệ thống có sẵn nên không tốn lắp đặt.

### S09 · C09 — Giấy nhắc tắt đèn

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG giơ điều khiển ngang ngực, ngón cái treo trên nút; HA đứng phải, tay đặt cạnh bảng điều khiển, sổ P24 kẹp nách.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG. NG tay trái vẫn cầm điều khiển P14, tay phải rút tờ giấy kem gấp tư từ túi áo mặc nhà, mở ra, vuốt phẳng bằng cạnh bàn tay; chữ viết tay “RA KHỎI PHÒNG NHỚ TẮT ĐÈN” (correct spelling, no gibberish text).
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–6s): NG đưa tờ giấy cho HA. Góc 2 (CU, 6–10s): HA cầm tờ giấy đọc dòng chữ “RA KHỎI PHÒNG NHỚ TẮT ĐÈN” (correct spelling, no gibberish text), gật đầu.
  **Thoại/VO:** NG: “Nhắc nhẹ thôi, không phạt ai nhé.” HA: “Dán ở đâu cũng được ạ?” · **Âm:** Giấy.
* **Shot 3 · Phản ứng · 5s · MS** · Trong khung: HA + NG. HA liếc dọc hành lang đếm cửa phòng hai bên, rồi nhìn lại tờ giấy duy nhất trong tay; NG tỉnh bơ nhìn đi chỗ khác.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.
* **Shot 4 · Hội thoại · 8s · MS → WS** · Trong khung: NG + HA. Góc 1 (MS, 0–3s): HA cầm tờ giấy, chào NG. Góc 2 (WS, 3–8s): HA đi về phía cầu thang cuối hành lang bên trái, ra khỏi khung; NG một mình bước tới cạnh công tắc đèn trang trí, điều khiển P14 trong tay.
  **Thoại/VO:** HA: “Tôi xin phép xuống tầng dưới ạ.” · **Âm:** Bước chân xa.
* **Shot 5 · Phản ứng · 5s · WS** · Trong khung: NG + TH. Hành lang BG06: NG đứng một mình cạnh công tắc đèn trang trí, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung; HA đã khuất ở cầu thang cuối hành lang bên trái.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân xa.

**Cuối cảnh:** HA đã rời khung, đi về phía cầu thang cuối hành lang bên trái; NG đứng một mình cạnh công tắc đèn trang trí trên tường hành lang, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung.

**Hệ quả:** Kỹ tính +1. Không phạt nhân viên; hiệu quả phụ thuộc thói quen.

### S10 · C10 — Giao anh Hải quyết

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: NG giơ điều khiển ngang ngực, ngón cái treo trên nút; HA đứng phải, tay đặt cạnh bảng điều khiển, sổ P24 kẹp nách.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + HA. Góc 1 (MS, 0–5s): NG chỉ cuốn sổ P24 HA kẹp nách. Góc 2 (CU, 5–9s): HA bất ngờ, rút sổ mở ra, ngón tay lướt qua vài dòng ghi lỗi chữ nhỏ gạch chân.
  **Thoại/VO:** NG: “Anh có sổ theo dõi, anh quyết giúp tôi nhé.” HA: “Tôi ghi lỗi đèn từ lâu rồi ạ.” · **Âm:** Lật sổ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG nghiêng đầu đọc ngược trang sổ chi chít chữ nhỏ, nheo mắt rồi nhướn mày vì chữ HA nhỏ hơn cả con số trên hóa đơn.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.
* **Shot 3 · Hành động · 8s · CU → MS → MCU** · Trong khung: NG + HA. Góc 1 (CU, 0–2s): HA lật trang. Góc 2 (MS, 2–5s): HA chỉ ba dòng ghi lỗi, NG gật. Góc 3 (MCU, 5–8s): HA gập sổ, kẹp lại nách; NG gật như giao xong việc.
  **Thoại/VO:** (không thoại) · **Âm:** Lật sổ.
* **Shot 4 · Hội thoại · 9s · MS → WS** · Trong khung: NG + HA. Góc 1 (MS, 0–3s): HA gật đầu chào NG. Góc 2 (WS, 3–9s): HA đi về phía cầu thang cuối hành lang bên trái, ra khỏi khung; NG một mình bước tới cạnh công tắc đèn trang trí, điều khiển P14 trong tay.
  **Thoại/VO:** HA: “Tôi sẽ báo cô sau ạ.” · **Âm:** Bước chân xa.
* **Shot 5 · Phản ứng · 5s · WS** · Trong khung: NG + TH. Hành lang BG06: NG đứng một mình cạnh công tắc đèn trang trí, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung; HA đã khuất ở cầu thang cuối hành lang bên trái.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân xa.

**Cuối cảnh:** HA đã rời khung, đi về phía cầu thang cuối hành lang bên trái; NG đứng một mình cạnh công tắc đèn trang trí trên tường hành lang, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung.

**Hệ quả:** Gần gũi +1. Sổ ghi lỗi riêng của HA được dùng đến; HA được tin giao việc.

### S11 · C11 — Phòng thứ hai mươi

**Đầu cảnh** (= cuối C08/C09/C10 = H2): HA đã rời khung, đi về phía cầu thang cuối hành lang bên trái; NG đứng một mình cạnh công tắc đèn trang trí trên tường hành lang, điều khiển P14 trong tay; TH bước vào từ đầu hành lang bên phải khung.

* **Shot 1 · Thiết lập · 8s · WS** · Trong khung: NG + TH. Hành lang BG06, máy đẩy chậm: NG đứng một mình cạnh công tắc đèn trang trí, tay giữ điều khiển P14; HA đã khuất ở cầu thang cuối hành lang bên trái; TH bước vào từ đầu hành lang bên phải khung, đi về phía NG.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: TH + NG. Góc 1 (MS, 0–6s): TH dừng cạnh NG, đứng nghiêm. Góc 2 (CU, 6–10s): NG quay sang TH, nhướn mày.
  **Thoại/VO:** TH: “Cô chủ, còn một phòng chưa kiểm tra.” NG: “Mười chín phòng tôi đếm rồi mà?” · **Âm:** Vang hành lang.
* **Shot 3 · Phản ứng · 6s · MCU** · Trong khung: NG. NG nhẩm đếm cửa hai bên hành lang bằng ngón tay, nhíu mày vì thiếu một; TH đứng sau lưng, mắt hơi tránh.
  **Thoại/VO:** (không thoại) · **Âm:** Nhịp thở.
* **Shot 4 · Hội thoại · 10s · MS → CU** · Trong khung: TH + NG. Góc 1 (MS, 0–5s): TH đứng nghiêm, tay đưa ra phía sau lưng. Góc 2 (CU, 5–10s): NG nhìn theo hướng TH nhìn, tay vẫn đặt trên công tắc.
  **Thoại/VO:** TH: “Cánh cửa cuối hành lang ạ, nhãn KHO.” NG: “Thì ra phòng thứ hai mươi là cái kho.” · **Âm:** Vang hành lang.
* **Shot 5 · Phản ứng · 6s · MS** · Trong khung: NG + TH. TH chỉ tay về cánh cửa “KHO” (correct spelling) cách NG vài bước, đang hé một khe; NG nhìn theo, tay đặt hờ lên công tắc.
  **Thoại/VO:** (không thoại) · **Âm:** Ro ro rất khẽ.

**Cuối cảnh:** TH chỉ tay về cánh cửa “KHO” cách NG vài bước, đang hé một khe; NG nhìn theo, tay đặt hờ lên công tắc.

### S12 · C12 — Tủ đông chạy cả tháng

**Đầu cảnh** (= cuối C11): TH chỉ tay về cánh cửa “KHO” cách NG vài bước, đang hé một khe; NG nhìn theo, tay đặt hờ lên công tắc.

* **Shot 1 · Phản ứng · 6s · MS** · Trong khung: NG + TH. Qua khe cánh cửa “KHO” hé mở hắt ra ánh sáng lạnh xanh: thấy mép tủ đông trắng và một kệ mì gói xếp thẳng hàng, có tiếng ro ro đều; NG nghiêng đầu nghe, tay vẫn đặt hờ trên công tắc; TH nhìn trần nhà.
  **Thoại/VO:** (không thoại) · **Âm:** Ro ro đều.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: TH + NG. Góc 1 (MS, 0–6s): TH nói, mắt vẫn nhìn trần. Góc 2 (CU, 6–10s): NG nhướn mày nhìn TH.
  **Thoại/VO:** TH: “Phòng chứa đồ săn sale của cô. Tủ đông chạy cả tháng.” NG: “Tủ đông… chạy… cả tháng?” · **Âm:** Nhạc ngắt.
* **Shot 3 · Hội thoại · 8s · MCU** · Trong khung: NG. NG nhìn TH rồi nhìn cánh cửa, như vừa tìm ra thủ phạm hóa đơn. NG khép miệng khi VO.
  **Thoại/VO:** NG VO: “Thủ phạm không nằm trong bảng điều khiển.” · **Âm:** Ro ro đều.
* **Shot 4 · Hội thoại · 9s · MS → CU** · Trong khung: TH + NG. Góc 1 (MS, 0–5s): TH nghiêng người hỏi, tay chỉ vào khe cửa kho. Góc 2 (CU, 5–9s): NG giữ tay trên công tắc, mím môi cân nhắc.
  **Thoại/VO:** TH: “Cô muốn tôi rút phích cắm không ạ?” · **Âm:** Ro ro đều.
* **Shot 5 · Phản ứng · 5s · MCU** · Trong khung: NG. NG giữ tay trên công tắc, từ từ quay mặt về phía camera.
  **Thoại/VO:** (không thoại) · **Âm:** Ro ro khẽ.

**Cuối cảnh:** NG giữ tay trên công tắc, từ từ quay mặt về phía camera.

### KẾT CỤC TẬP 04

#### END_TAP04 · KẾT TẬP 04 – Kho chiến lược *(kết tập, nối sang tập sau)*

**Đầu cảnh** (= cuối C12): NG giữ tay trên công tắc, từ từ quay mặt về phía camera.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + TH. Góc 1 (MS, 0–6s): NG nhìn thẳng camera, mặt nghiêm túc, tay giữ công tắc; nói xong liếc TH. Góc 2 (CU, 6–9s): TH khựng, ho nhẹ.
  **Thoại/VO:** NG: “Phòng đó là kho chiến lược, ngoại lệ! Kệ mì của anh cũng thế.” · **Âm:** Sting hài.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: TH. TH quay mặt đi, tai ửng đỏ dần.
  **Thoại/VO:** (không thoại) · **Âm:** Ho nhẹ.
* **Shot 3 · Kết · 12s · MS** · Trong khung: NG + TH. Khung kết tập, máy đẩy vào rất nhẹ: NG vẫn giữ tay trên công tắc, nhìn camera, khép miệng khi VO; TH quay mặt đi, tai đỏ. Đèn an toàn sáng.
  **Thoại/VO:** NG VO: “Ai trong nhà này cũng có một cái kho riêng.” · **Âm:** Ro ro khẽ.

**Cuối cảnh:** Khung kết tập: NG vẫn giữ tay trên công tắc, nhìn camera; TH quay mặt đi, tai đỏ. Đèn an toàn sáng.

**Móc nối:** Tập 05 mở bằng NG nhìn thẳng camera nửa giây rồi quay sang QU, khớp ánh nhìn camera ở khung cuối C13.

---

## PHỤ LỤC SẢN XUẤT

### Đạo cụ

* **P13 • Hóa đơn điện** — A4 trắng, “18.400.000 đ” overlay, kẹp xanh; trong tay NG C01–C02, nằm trên bàn BG05 từ H1, không mang ra hành lang.
* **P14 • Điều khiển đèn** — Như tập 01; nằm trên bàn ở C01–C02, trong tay NG từ H1 đến hết tập.
* **P15 • Bảng điều khiển** — Khung xám 20 × 14 cm, màn hình tối, biểu tượng “AUTO” chèn hậu kỳ.
* **P16 • Máy đo điện** — Thiết bị cầm tay màu cam 17 × 7 cm, dây đen cuộn gọn; HA không thao tác điện trực tiếp.
* **P24 • Sổ kỹ thuật của HA** — Sổ bìa cứng xanh navy A5, mép giấy sờn; HA kẹp nách suốt C01–C10.
* **P01 • Điện thoại** — Vỏ xanh bạc hà 15 × 7,2 cm, xước nhẹ; mọi chữ trên màn hình là overlay hậu kỳ, không tạo shot riêng. Dùng lại toàn mùa.

### Ghi chú lệch chuẩn

* Mọi lựa chọn đều hội tụ (H1/H2); giá trị của lựa chọn nằm ở 3 bộ đếm trục, được đọc ở chữ tóm tắt cuối tập và ở 3 kết mùa (tập 06). Công cụ kiểm tra có thể báo `FAKE?` cho các lựa chọn hội tụ: đó là thông tin, không phải lỗi.
* Nhãn kết (Kỹ tính / Phóng khoáng / Gần gũi) do người viết đặt, không có kết True/Bad.

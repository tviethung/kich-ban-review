# Nếu tôi trở thành phú bà — TẬP 02 · Túi 180 triệu và chiếc túi giấy

> Sinh tự động từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri tôi trở thành phú bà/_nguon/build_phu_ba.py` (cùng nguồn với `02_Tap_02.docx`). Sửa trong `_nguon/tap02.py` rồi chạy lại, không sửa tay file này. Mỗi cảnh là một hậu kỳ; shot list đầy đủ nằm trong từng cảnh.

**Thể loại:** Sitcom tương tác đời thường · live-action 9:16 · cinematic storyteller

**Cơ chế:** 2 điểm chọn × 3 lựa chọn (mỗi lựa chọn +1 vào một trục Kỹ tính / Phóng khoáng / Gần gũi), các nhánh hội tụ ở H1/H2 · 13 cảnh (hậu kỳ) / 55 shot / 2 điểm chọn / 6 nhánh / 9 tổ hợp / 411s footage. Một lượt chơi: ngắn nhất 281s, trung vị 281s, dài nhất 283s (chưa tính thời gian chờ chọn); lựa chọn đầu tiên ở giây 43.

**Nối từ tập trước:** Chữ “Thứ Bảy, 10 ngày sau”. Bàn tay NG đặt lên tay nắm cửa kính boutique, khớp với bàn tay đặt trên công tắc ở khung cuối E01-C13.

### Sơ đồ phân nhánh TẬP 02 · Túi 180 triệu và chiếc túi giấy
```mermaid
flowchart TD
    S01["S01 · C01 · Bước vào boutique"] --> S02["S02 · C02 · Con số trên thẻ giá"]
    S02 --> CH1{"LỰA CHỌN 1: Túi 180 triệu?"}
    CH1 -->|"1A · Mua luôn, tiền mình mình tiêu · Phóng khoáng +1"| S03["S03 · C03 · Mua luôn, giao về nhà"]
    S03 --> S06["S06 · C06 · Chiếc túi giấy của Ly"]
    CH1 -->|"1B · Hỏi túi này có mã giảm không · Kỹ tính +1"| S04["S04 · C04 · Hỏi mã giảm giá"]
    S04 --> S06
    CH1 -->|"1C · Hỏi Ly thật lòng thích mẫu nào · Gần gũi +1"| S05["S05 · C05 · Hỏi Ly thích mẫu nào"]
    S05 --> S06
    S06 --> S07["S07 · C07 · Túi giấy đựng gì?"]
    S07 --> CH2{"LỰA CHỌN 2: Chuyện túi giấy?"}
    CH2 -->|"2A · Xin thêm một túi giấy mẫu · Kỹ tính +1"| S08["S08 · C08 · Xin túi giấy mẫu"]
    S08 --> S11["S11 · C11 · Túi giấy hay túi da?"]
    CH2 -->|"2B · Hỏi Ly về bộ sưu tập túi giấy · Gần gũi +1"| S09["S09 · C09 · Khoe bộ sưu tập túi giấy"]
    S09 --> S11
    CH2 -->|"2C · Hỏi dịch vụ chăm túi cho khách thành viên · Phóng khoáng +1"| S10["S10 · C10 · Hỏi chăm túi thành viên"]
    S10 --> S11
    S11 --> S12["S12 · C12 · Túi giấy đựng cả thế giới"]
    S12 --> END_TAP02(["KẾT TẬP 02 · Gửi xe có miễn phí không?"])
```

### Tuyến nhân vật

**NG • Đỗ Bảo Ngọc** — Nữ, 25 tuổi, 163 cm, dáng người cân đối hơi nhỏ, vai mềm, da sáng trung tính, mặt oval, má tròn nhẹ, mắt nâu hạnh nhân, mũi nhỏ, môi hồng tự nhiên; tóc đen dài qua vai 8 cm, ngôi lệch trái, buộc thấp, một nốt ruồi nhỏ dưới mắt trái. Giọng nữ trung sáng, nói nhanh khi phấn khích, dừng nửa nhịp trước câu chốt; tiết kiệm, thông minh, biết lắng nghe. Muốn làm chủ tiền chứ không bị tiền làm chủ. Bí mật hài: vẫn lưu mọi mã giảm giá. Sau thủ tục thừa kế là chủ sở hữu kiêm Chủ tịch công ty TNHH Sơn Lâm. Đồng hồ dây nâu tay trái, không đổi nốt ruồi, tóc hay tỷ lệ mặt.

**TH • Lê Đức Thành** — Nam, 29 tuổi, 180 cm, thân hình gọn, vai thẳng, da ngăm nhẹ, mặt dài, mắt nâu, lông mày thẳng, tóc đen ngắn rẽ phải, không râu. Trợ lý riêng của ông Lâm Bảo Sơn, được giữ lại theo di chúc; chuyên nghiệp, quan sát sắc bén, phản ứng hài bằng ánh mắt và khoảng dừng. Giọng nam trung trầm. Muốn có môi trường làm việc ổn định; bí mật: cũng mê săn sale, có một kệ mì riêng trong kho (lộ ra ở tập 04). Đồng hồ kim loại tay trái, luôn lịch sự.

**LY • Trần Ngọc Ly** — Nữ, 27 tuổi, 166 cm, dáng thanh, da sáng ấm, mặt trái tim, mắt dài nâu, tóc đen búi thấp, khuyên tai tròn nhỏ vàng mờ. Nhân viên boutique, tự tin, không ép mua, phản ứng lịch sự trước câu hỏi kỳ lạ. Giọng nữ nhẹ rõ. Muốn khách hài lòng; sưu tầm hơn 200 mẫu túi giấy đẹp (dùng ở tập 02).

**Trang phục khóa:** NG: blazer kem, áo lụa xanh nhạt, quần đen ống suông, giày bệt, túi vải P20 vai trái. TH: sơ mi trắng, quần xám. LY: vest đen, khăn cổ be, tóc búi.

**BG03** — Boutique 6 × 8 m, tường kem, gỗ óc chó, tủ kính sát tường sau, quầy thấp giữa, cửa kính bên phải khung, sofa chờ cạnh cửa (ngoài khung quầy), rèm phòng sau bên phải quầy. Ánh sáng ấm 3300K, không logo. NG trái quầy, LY phải quầy. C02–C10 chỉ NG + LY (shot cuối C08–C10: NG + TH); C01, C11–C13 chỉ NG + TH.

**H1 (cuối C03/C04/C05 = đầu C06):** NG đứng trái quầy, hai tay đặt trên mặt quầy; túi da P05 nằm giữa quầy cạnh thẻ giá P08; trên quầy không có máy thanh toán; LY đứng phải quầy, đang cúi xuống mở ngăn dưới quầy.

**H2 (cuối C08/C09/C10 = đầu C11):** LY đã đi vào phòng sau qua rèm bên phải và rời khung; NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06 đang đứng trên quầy; túi da P05 vẫn giữa quầy; TH vừa từ sofa chờ bước tới, dừng sau vai trái NG.

### S01 · C01 — Bước vào boutique

**Đầu cảnh** (nối từ tập trước): BG03, ánh sáng ấm. NG đứng ngoài cửa kính bên phải khung, tay phải đặt trên tay nắm cửa; TH đứng sau vai phải NG một bước.

* **Shot 1 · Hook · 5s · MS** · Trong khung: NG + TH. NG đứng ngoài cửa kính, tay phải trên tay nắm, hít một hơi rồi đẩy cửa; chuông reo. TH đứng sau vai phải NG một bước, liếc túi vải canvas sờn của NG, rồi liếc cánh cửa boutique sang trọng, nhướn mày rất khẽ. NG ngẩng cao đầu, khép miệng khi VO.
  **Thoại/VO:** NG VO: “Hôm nay mình mua không nhìn giá.” · **Âm:** Chuông cửa.
* **Shot 2 · Thiết lập · 8s · WS** · Trong khung: NG + TH. Máy lướt chậm theo NG vào phòng: NG bước vào, chỉnh vạt blazer, mắt quét tủ kính sát tường dưới ánh đèn ấm; TH theo vào, rẽ sang sofa chờ cạnh cửa rồi ngồi xuống. NG đi thẳng tới quầy thấp giữa phòng, dừng trước quầy bên trái; trên quầy là túi da caramel và thẻ giá úp.
  **Thoại/VO:** (không thoại) · **Âm:** Chuông cửa khẽ ngân, bước chân êm trên sàn gỗ.
* **Shot 3 · Phản ứng · 7s · MCU** · Trong khung: NG. NG đặt hai tay lên mặt quầy, nhìn túi da P05 và thẻ giá P08 đang úp cạnh nó; ngón tay phải gõ hai nhịp lên mặt quầy rồi dừng, hít thở chậm. TH ngồi ở sofa cạnh cửa, ngoài khung quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Hai tiếng gõ ngón tay, điều hòa khẽ.

**Cuối cảnh:** NG đứng trái quầy thấp, hai tay đặt trên mặt quầy; TH đã ngồi ở sofa cạnh cửa, ngoài khung quầy. Trên quầy có túi da P05 và thẻ giá P08 đang úp.

### S02 · C02 — Con số trên thẻ giá

**Đầu cảnh** (= cuối C01): NG đứng trái quầy thấp, hai tay đặt trên mặt quầy; TH đã ngồi ở sofa cạnh cửa, ngoài khung quầy. Trên quầy có túi da P05 và thẻ giá P08 đang úp.

* **Shot 1 · Thiết lập · 6s · MS** · Trong khung: NG + LY. Mở đúng khung cuối C01. Rèm phòng sau bên phải quầy khẽ lay; LY bước ra, cúi chào nhẹ rồi đứng phải quầy, bàn tay mở ra giới thiệu túi da. NG vẫn hai tay trên mặt quầy.
  **Thoại/VO:** LY: “Chào chị, mẫu này mới về hôm qua ạ.” · **Âm:** Rèm lay, bước chân nhẹ.
* **Shot 2 · Hội thoại · 9s · CU → MCU** · Trong khung: NG + LY. Góc 1 (CU, 0–3s): ngón tay LY lật thẻ giá P08 lên; overlay hậu kỳ “180.000.000 đ”. Góc 2 (MCU, 3–9s): LY nói giá, mắt nhìn thẳng NG, nụ cười lịch sự không đổi; vai NG ở rìa khung.
  **Thoại/VO:** LY: “Dạ, một trăm tám mươi triệu ạ.” · **Âm:** Thẻ giá lật khẽ.
* **Shot 3 · Hội thoại · 8s · CU → MS** · Trong khung: NG + LY. Góc 1 (CU, 0–5s): NG nhìn con số, mím môi; overlay hậu kỳ nhẩm “= 6.000 bữa cơm 30.000đ”, mắt đảo như đang bấm máy tính; NG khép miệng khi VO. Góc 2 (MS, 5–8s): máy lùi ra, NG mắt dán vào thẻ giá, LY đứng phải quầy tay vẫn đặt cạnh thẻ giá, túi da P05 giữa quầy.
  **Thoại/VO:** NG VO: “Sáu nghìn bữa cơm. Ba bữa một ngày, ăn mất năm rưỡi.” · **Âm:** Sting tính nhẩm.

**Cuối cảnh:** Khung chờ chọn 1: NG đứng trái quầy, mắt dán vào thẻ giá; LY đứng phải quầy, tay vẫn đặt cạnh thẻ giá; túi da giữa quầy.

**[LỰA CHỌN 1: Túi 180 triệu?]**

* **1A · Mua luôn, tiền mình mình tiêu** → S03 (Phóng khoáng +1)
* **1B · Hỏi túi này có mã giảm không** → S04 (Kỹ tính +1)
* **1C · Hỏi Ly thật lòng thích mẫu nào** → S05 (Gần gũi +1)

### S03 · C03 — Mua luôn, giao về nhà

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG đứng trái quầy, mắt dán vào thẻ giá; LY đứng phải quầy, tay vẫn đặt cạnh thẻ giá; túi da giữa quầy.

* **Shot 1 · Hội thoại · 9s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–5s): NG ngẩng khỏi thẻ giá, nhấc túi da P05 bằng quai, đung đưa thử độ cong; LY đứng phải quầy, hai tay chắp, chờ. Góc 2 (CU, 5–9s): ngón tay NG vuốt khóa kim loại vàng mờ, NG gật đầu rất khẽ.
  **Thoại/VO:** NG: “Cho tôi thử quai một chút.” · **Âm:** Khóa kim loại lách cách.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: NG. NG đặt túi da xuống lại giữa quầy cạnh thẻ giá, ngón tay đặt lên thẻ giá; khóe mắt giật nhẹ khi nhìn số không; overlay hậu kỳ “6.000 bữa cơm” mờ nhanh; NG hít sâu, vai thả lỏng, gật đầu dứt khoát.
  **Thoại/VO:** (không thoại) · **Âm:** Nhịp tim chậm, sting nhẹ.
* **Shot 3 · Hội thoại · 10s · MS → MCU** · Trong khung: NG + LY. Góc 1 (MS, 0–6s): NG nói; LY cúi xuống ngăn dưới quầy rút máy thanh toán P07, đặt lên quầy trước NG; NG chạm thẻ vào máy, màn hình overlay hậu kỳ “Thành công”. Góc 2 (MCU, 6–10s): LY cúi đầu nhẹ, nói.
  **Thoại/VO:** NG: “Đúng nhu cầu. Tôi lấy chiếc này, giao về nhà nhé.” LY: “Dạ, em gửi chị hàng mới nguyên hộp ạ.” · **Âm:** Bíp thanh toán.
* **Shot 4 · Hành động · 8s · MS → CU → MS** · Trong khung: NG + LY. Góc 1 (MS, 0–3s): NG cất thẻ vào túi trong blazer; túi da mẫu vẫn nằm giữa quầy; LY rút từ ngăn dưới quầy hộp giao hàng P38 đã buộc ruy băng. Góc 2 (CU, 3–6s): nhãn trên nắp hộp “GIAO VỀ NHÀ — ĐỖ BẢO NGỌC” (correct spelling); ngón tay NG chạm khẽ lên nhãn, mắt vừa tự hào vừa xót. Góc 3 (MS, 6–8s): LY cúi xuống mở ngăn dưới quầy, đặt hộp P38 và máy thanh toán vào ngăn; NG đặt hai tay lên mặt quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Ruy băng sột soạt, ngăn kéo mở, hộp đặt xuống êm.

**Cuối cảnh:** NG đứng trái quầy, hai tay đặt trên mặt quầy; túi da P05 nằm giữa quầy cạnh thẻ giá P08; trên quầy không có máy thanh toán; LY đứng phải quầy, đang cúi xuống mở ngăn dưới quầy.

**Hệ quả:** Phóng khoáng +1. Giảm ngân sách; hàng mới nguyên hộp giao về nhà (thấy nhãn tên NG trên hộp), chiếc trên quầy là mẫu trưng bày.

### S04 · C04 — Hỏi mã giảm giá

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG đứng trái quầy, mắt dán vào thẻ giá; LY đứng phải quầy, tay vẫn đặt cạnh thẻ giá; túi da giữa quầy.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–5s): NG ngẩng khỏi thẻ giá, nghiêng người sát quầy, rút điện thoại P01 từ túi blazer, mở màn hình rất nghiêm túc như sắp ký hợp đồng; LY đứng phải quầy. Góc 2 (CU, 5–8s): màn hình P01, overlay hậu kỳ “Mã giảm giá (214)”, ngón cái lướt nhanh.
  **Thoại/VO:** NG: “Mẫu này có mã giảm không em?” · **Âm:** Ngón cái lướt màn hình.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: LY. LY khựng nửa nhịp, nụ cười lịch sự giữ nguyên; mắt liếc thẻ giá rồi lên NG; ngón tay cạnh thẻ giá co khẽ.
  **Thoại/VO:** (không thoại) · **Âm:** Một nhịp im, điều hòa khẽ.
* **Shot 3 · Hội thoại · 10s · MCU → MS** · Trong khung: LY + NG. Góc 1 (MCU, 0–4s): LY mỉm cười, lắc đầu nhẹ. Góc 2 (MS, 4–10s): NG gật gù như vừa ghi nhận một số liệu, khóa màn hình, cất điện thoại vào túi blazer.
  **Thoại/VO:** LY: “Dạ, không có ạ.” NG: “Ghi nhận. Cảm ơn em.” · **Âm:** Sting nhẹ.
* **Shot 4 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + LY. Góc 1 (MS, 0–3s): NG chống hai tay lên quầy, hỏi tiếp. Góc 2 (CU, 3–5s): LY mắt sáng lên, gật. Góc 3 (MS, 5–7s): LY cúi xuống mở ngăn dưới quầy để tìm mẫu khác; NG hai tay trên mặt quầy chờ.
  **Thoại/VO:** NG: “Vậy mẫu nào bền mà rẻ hơn?” · **Âm:** Ngăn kéo trượt.

**Cuối cảnh:** NG đứng trái quầy, hai tay đặt trên mặt quầy; túi da P05 nằm giữa quầy cạnh thẻ giá P08; trên quầy không có máy thanh toán; LY đứng phải quầy, đang cúi xuống mở ngăn dưới quầy.

**Hệ quả:** Kỹ tính +1. Không mua, không đặt giữ hàng.

### S05 · C05 — Hỏi Ly thích mẫu nào

**Đầu cảnh** (= cuối C02): Khung chờ chọn 1: NG đứng trái quầy, mắt dán vào thẻ giá; LY đứng phải quầy, tay vẫn đặt cạnh thẻ giá; túi da giữa quầy.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–5s): NG liếc nhanh về phía cửa (nơi TH ngồi, ngoài khung), nghiêng sát quầy, hạ giọng hỏi riêng LY. Góc 2 (CU, 5–8s): LY ngạc nhiên, mắt tròn, đảo mắt quanh phòng.
  **Thoại/VO:** NG: “Em thật lòng thích mẫu nào nhất?” · **Âm:** Tiếng thì thầm, điều hòa khẽ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: LY. LY liếc quanh phòng, cười bẽn lẽn, hai tay xoắn nhẹ đầu khăn cổ be, má ửng hồng.
  **Thoại/VO:** (không thoại) · **Âm:** Vải khăn sột soạt.
* **Shot 3 · Hội thoại · 10s · MCU → MS** · Trong khung: LY + NG. Góc 1 (MCU, 0–6s): LY nói, dừng nửa nhịp ở dấu ba chấm. Góc 2 (MS, 6–10s): NG nhướn mày thích thú, không phán xét; LY ngượng liếc xuống ngăn dưới quầy.
  **Thoại/VO:** LY: “Em thích… cái túi giấy đựng nó.” · **Âm:** Nhịp im, tiếng cười khẽ.
* **Shot 4 · Hành động · 7s · CU → MS → MS** · Trong khung: NG + LY. Góc 1 (CU, 0–2s): ngón tay LY chỉ xuống ngăn dưới quầy. Góc 2 (MS, 2–5s): NG gật chậm, đặt hai tay lên mặt quầy. Góc 3 (MS, 5–7s): LY cúi xuống kéo mở ngăn dưới quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Ngăn kéo trượt khẽ.

**Cuối cảnh:** NG đứng trái quầy, hai tay đặt trên mặt quầy; túi da P05 nằm giữa quầy cạnh thẻ giá P08; trên quầy không có máy thanh toán; LY đứng phải quầy, đang cúi xuống mở ngăn dưới quầy.

**Hệ quả:** Gần gũi +1. Không mua; LY mở lòng về sở thích túi giấy.

### S06 · C06 — Chiếc túi giấy của Ly

**Đầu cảnh** (= cuối C03/C04/C05 = H1): NG đứng trái quầy, hai tay đặt trên mặt quầy; túi da P05 nằm giữa quầy cạnh thẻ giá P08; trên quầy không có máy thanh toán; LY đứng phải quầy, đang cúi xuống mở ngăn dưới quầy.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: LY. Mở đúng H1. LY tay thò vào ngăn dưới quầy, lấy ra chiếc túi giấy kem P06 rỗng, hai tay nâng nó như báu vật; mắt sáng lên.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.
* **Shot 2 · Hội thoại · 10s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–6s): LY dựng túi giấy P06 lên quầy cạnh túi da, hai tay vuốt nếp; NG đứng trái quầy nghiêng đầu nhìn. Góc 2 (CU, 6–10s): đầu ngón tay LY miết theo nếp gấp của quai dây nâu.
  **Thoại/VO:** LY: “Mẫu túi giấy mới. Em sưu tầm loại này đấy.” · **Âm:** Giấy sột soạt.
* **Shot 3 · Phản ứng · 7s · MCU** · Trong khung: NG. NG nhìn túi giấy, sang túi da, rồi lại túi giấy; mắt đi qua lại hai lần như so hai bảng báo giá, chớp một lần.
  **Thoại/VO:** (không thoại) · **Âm:** Im lặng, một tiếng chớp mắt khẽ.
* **Shot 4 · Hội thoại · 9s · MS → MCU** · Trong khung: NG + LY. Góc 1 (MS, 0–4s): NG nghiêng sát túi giấy, hỏi. Góc 2 (MCU, 4–9s): LY trả lời tự hào, tay đặt lên quai túi.
  **Thoại/VO:** NG: “Giấy gì mà dày vậy em?” LY: “Giấy kem định lượng cao, em chọn từng cuộn đấy ạ.” · **Âm:** Ngón tay gõ lên thành túi.
* **Shot 5 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + LY. Góc 1 (MS, 0–2s): NG cúi sát hơn. Góc 2 (CU, 2–5s): mắt NG sát nếp giấy kem, hơi thở làm quai dây nâu lay nhẹ. Góc 3 (MS, 5–7s): NG dừng cúi sát túi giấy đứng giữa quầy cạnh túi da; LY đứng phải mỉm cười tự hào.
  **Thoại/VO:** (không thoại) · **Âm:** Hơi thở khẽ, quai lay.

**Cuối cảnh:** Túi giấy đứng giữa quầy, giữa NG và LY; NG cúi sát nhìn.

### S07 · C07 — Túi giấy đựng gì?

**Đầu cảnh** (= cuối C06): Túi giấy đứng giữa quầy, giữa NG và LY; NG cúi sát nhìn.

* **Shot 1 · Thiết lập · 7s · MCU** · Trong khung: NG + LY. Máy trượt chậm quanh quầy: NG vẫn cúi sát, đưa ngón tay chạm đáy túi giấy, bóp thử độ dày thành túi giữa hai ngón; LY ở mép phải khung.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy kêu khe khẽ.
* **Shot 2 · Hội thoại · 10s · CU → MCU** · Trong khung: NG + LY. Góc 1 (CU, 0–4s): bàn tay NG luồn vào trong miệng túi, ấn lên đáy. Góc 2 (MCU, 4–10s): mắt NG sáng lên, cằm nâng nhẹ; NG khép miệng khi VO; LY ở mép phải khung.
  **Thoại/VO:** NG VO: “Cái này đựng đồ ăn sáng chắc bền.” · **Âm:** Giấy kêu, ngón tay gõ đáy túi.
* **Shot 3 · Phản ứng · 6s · MS** · Trong khung: NG + LY. NG ngắm túi giấy như vừa tìm ra kho báu, khóe môi cong lên; LY ở mép phải khung nhìn NG, khóe miệng nhếch lên, chưa nói.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy khẽ động.
* **Shot 4 · Hành động · 8s · MS → CU → MS** · Trong khung: NG + LY. Góc 1 (MS, 0–3s): NG rút tay khỏi miệng túi, vuốt thẳng quai. Góc 2 (CU, 3–6s): hai ngón NG kẹp quai dây nâu nhấc nhẹ khỏi quầy rồi đặt lại. Góc 3 (MS, 6–8s): túi giấy đứng yên trên quầy, hai ngón NG vẫn kẹp quai; LY đứng phải quầy mỉm cười chờ.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy khẽ động.

**Cuối cảnh:** Khung chờ chọn 2: hai ngón tay NG kẹp quai túi giấy đang đứng trên quầy; LY đứng phải mỉm cười chờ.

**[LỰA CHỌN 2: Chuyện túi giấy?]**

* **2A · Xin thêm một túi giấy mẫu** → S08 (Kỹ tính +1)
* **2B · Hỏi Ly về bộ sưu tập túi giấy** → S09 (Gần gũi +1)
* **2C · Hỏi dịch vụ chăm túi cho khách thành viên** → S10 (Phóng khoáng +1)

### S08 · C08 — Xin túi giấy mẫu

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: hai ngón tay NG kẹp quai túi giấy đang đứng trên quầy; LY đứng phải mỉm cười chờ.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–5s): NG buông quai, chỉ ngón trỏ vào túi giấy, hỏi. Góc 2 (CU, 5–8s): NG chớp mắt, lông mày nhướn mong đợi.
  **Thoại/VO:** NG: “Túi giấy mẫu xin thêm được không em?” · **Âm:** Ngón tay gõ nhẹ lên quầy.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: LY. LY cúi rút từ ngăn dưới quầy cuốn sổ chính sách P36 bìa nâu, lật trang; ngón trỏ chạy dọc dòng, môi mấp máy đọc thầm.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt, lật trang.
* **Shot 3 · Hội thoại · 8s · MCU → MS** · Trong khung: LY + NG. Góc 1 (MCU, 0–4s): LY ngẩng lên, gật đầu, nói. Góc 2 (MS, 4–8s): NG gật hài lòng; từ phòng sau vọng tiếng gọi (ngoài hình), LY quay đầu về phía rèm.
  **Thoại/VO:** LY: “Dạ được ạ, sổ ghi mỗi khách một túi. Em gửi chị sau nhé.” · **Âm:** Tiếng gọi ngoài hình từ phòng sau.
* **Shot 4 · Hành động · 6s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–3s): LY ôm sổ chính sách, cúi chào NG rồi quay về phía rèm bên phải. Góc 2 (CU, 3–6s): tay LY vén rèm, bóng LY khuất sau rèm, rèm lay rồi khép lại; LY rời khung.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân, rèm vải sột soạt.
* **Shot 5 · Phản ứng · 5s · MS** · Trong khung: NG + TH. NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06; từ mép phải TH rời sofa bước vào khung, dừng sau vai trái NG; NG chưa quay đầu. Túi da P05 vẫn giữa quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân êm, rèm lặng.

**Cuối cảnh:** LY đã đi vào phòng sau qua rèm bên phải và rời khung; NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06 đang đứng trên quầy; túi da P05 vẫn giữa quầy; TH vừa từ sofa chờ bước tới, dừng sau vai trái NG.

**Hệ quả:** Kỹ tính +1. Túi tặng gửi kèm sau, không cầm trên hình.

### S09 · C09 — Khoe bộ sưu tập túi giấy

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: hai ngón tay NG kẹp quai túi giấy đang đứng trên quầy; LY đứng phải mỉm cười chờ.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–5s): NG buông quai, nghiêng đầu hỏi; LY mỉm cười rút điện thoại P37 từ túi vest. Góc 2 (CU, 5–8s): ngón cái LY mở khóa màn hình.
  **Thoại/VO:** NG: “Bộ sưu tập này em sưu tầm từ bao giờ?” · **Âm:** Điện thoại mở khóa.
* **Shot 2 · Phản ứng · 6s · CU** · Trong khung: LY. Màn hình điện thoại P37: lưới ảnh một tủ kính xếp đầy túi giấy đủ màu theo hàng; overlay hậu kỳ “200+”; ngón cái lướt, ảnh nối ảnh.
  **Thoại/VO:** (không thoại) · **Âm:** Ngón cái lướt màn hình.
* **Shot 3 · Hội thoại · 8s · MCU → MCU** · Trong khung: LY + NG. Góc 1 (MCU, 0–4s): LY tươi cười, mắt sáng, nói. Góc 2 (MCU, 4–8s): NG tròn mắt, rướn người xem màn hình, trầm trồ.
  **Thoại/VO:** LY: “Em có hơn hai trăm cái ạ!” NG: “Hôm nào cho chị xem!” · **Âm:** Tiếng cười khẽ.
* **Shot 4 · Hành động · 6s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–3s): từ phòng sau vọng tiếng gọi (ngoài hình), LY giật mình cất điện thoại vào túi vest, cúi chào NG. Góc 2 (CU, 3–6s): tay LY vén rèm bên phải, bóng LY khuất sau rèm, rèm khép lại; LY rời khung.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng gọi ngoài hình, rèm sột soạt.
* **Shot 5 · Phản ứng · 5s · MS** · Trong khung: NG + TH. NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06; từ mép phải TH rời sofa bước vào khung, dừng sau vai trái NG; NG chưa quay đầu. Túi da P05 vẫn giữa quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân êm, rèm lặng.

**Cuối cảnh:** LY đã đi vào phòng sau qua rèm bên phải và rời khung; NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06 đang đứng trên quầy; túi da P05 vẫn giữa quầy; TH vừa từ sofa chờ bước tới, dừng sau vai trái NG.

**Hệ quả:** Gần gũi +1. LY thêm thiện cảm; không nhận quà.

### S10 · C10 — Hỏi chăm túi thành viên

**Đầu cảnh** (= cuối C07): Khung chờ chọn 2: hai ngón tay NG kẹp quai túi giấy đang đứng trên quầy; LY đứng phải mỉm cười chờ.

* **Shot 1 · Hội thoại · 8s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–5s): NG buông quai, nghiêng người, hỏi giọng như hỏi thủ tục. Góc 2 (CU, 5–8s): LY mỉm cười, gật đầu như đang tra cứu.
  **Thoại/VO:** NG: “Khách thành viên có chăm túi miễn phí không?” · **Âm:** Ngón tay gõ lên quầy.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: LY. LY cúi mở ngăn dưới quầy, rút tờ thông tin P35 gập đôi, mở ra, hai tay đặt lên quầy xoay chiều chữ về phía NG.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy mở, tiếng sột soạt.
* **Shot 3 · Hội thoại · 8s · CU → MCU** · Trong khung: NG + LY. Góc 1 (CU, 0–4s): ngón trỏ NG chạm vào một dòng trên tờ thông tin; overlay hậu kỳ “Chăm túi miễn phí”. Góc 2 (MCU, 4–8s): LY gật đầu xác nhận.
  **Thoại/VO:** LY: “Dạ có ạ.” · **Âm:** Ting nhẹ.
* **Shot 4 · Hành động · 6s · MS → CU** · Trong khung: NG + LY. Góc 1 (MS, 0–3s): NG gật gù hài lòng, rút tay; từ phòng sau vọng tiếng gọi (ngoài hình), LY gập tờ thông tin, cầm theo, cúi chào. Góc 2 (CU, 3–6s): tay LY vén rèm bên phải, bóng LY khuất sau rèm, rèm khép lại; LY rời khung.
  **Thoại/VO:** (không thoại) · **Âm:** Tiếng gọi ngoài hình, rèm sột soạt.
* **Shot 5 · Phản ứng · 5s · MS** · Trong khung: NG + TH. NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06; từ mép phải TH rời sofa bước vào khung, dừng sau vai trái NG; NG chưa quay đầu. Túi da P05 vẫn giữa quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân êm, rèm lặng.

**Cuối cảnh:** LY đã đi vào phòng sau qua rèm bên phải và rời khung; NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06 đang đứng trên quầy; túi da P05 vẫn giữa quầy; TH vừa từ sofa chờ bước tới, dừng sau vai trái NG.

**Hệ quả:** Phóng khoáng +1. Ghi nhận quyền lợi khách thành viên; hợp lệ dù đã mua hay chưa.

### S11 · C11 — Túi giấy hay túi da?

**Đầu cảnh** (= cuối C08/C09/C10 = H2): LY đã đi vào phòng sau qua rèm bên phải và rời khung; NG đứng trái quầy một mình, tay phải đặt cạnh túi giấy P06 đang đứng trên quầy; túi da P05 vẫn giữa quầy; TH vừa từ sofa chờ bước tới, dừng sau vai trái NG.

* **Shot 1 · Phản ứng · 7s · MS** · Trong khung: NG + TH. Mở đúng H2. Two-shot: NG đứng trái quầy, tay phải cạnh túi giấy; TH sau vai trái NG, ngó qua vai nhìn xuống quầy: ánh mắt TH đi từ túi giấy sang túi da caramel rồi lại túi giấy, một bên chân mày nhướn từ từ. NG chưa quay đầu.
  **Thoại/VO:** (không thoại) · **Âm:** Điều hòa khẽ, một nhịp im.
* **Shot 2 · Hội thoại · 9s · MCU → MCU** · Trong khung: TH + NG. Góc 1 (MCU, 0–5s): TH nghiêng đầu lịch sự, hỏi. Góc 2 (MCU, 5–9s): NG quay nửa đầu, nhìn túi giấy rồi túi da, mặt nghiêm như cân nhắc hồ sơ.
  **Thoại/VO:** TH: “Cô chủ thích túi giấy hơn túi da à?” · **Âm:** Im một nhịp.
* **Shot 3 · Hội thoại · 8s · CU** · Trong khung: NG. NG khép miệng khi VO; mắt đảo giữa hai túi ngoài khung, môi mím, một nụ cười nén nơi khóe miệng.
  **Thoại/VO:** NG VO: “Một bên giá niêm yết. Một bên giá trị sử dụng.” · **Âm:** Sting nhẹ.
* **Shot 4 · Hội thoại · 10s · MS → MCU** · Trong khung: TH + NG. Góc 1 (MS, 0–6s): TH nói, giọng điềm đạm, tay chắp trước người. Góc 2 (MCU, 6–10s): NG vẫn nhìn túi giấy, không ngoảnh lại, nói chắc nịch.
  **Thoại/VO:** TH: “Tôi chỉ hỏi để còn biết đường ghi sổ.” NG: “Ghi đi. Mục: nghiên cứu thị trường.” · **Âm:** Im một nhịp.
* **Shot 5 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + TH. Góc 1 (MS, 0–2s): NG quay hẳn sang TH. Góc 2 (CU, 2–5s): hai tay NG nhấc túi giấy P06 khỏi quầy bằng hai quai. Góc 3 (MS, 5–7s): NG giữ túi giấy giữa hai người; TH nhìn túi.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt.

**Cuối cảnh:** NG quay sang TH, nhấc túi giấy lên bằng hai quai, giữ giữa hai người.

### S12 · C12 — Túi giấy đựng cả thế giới

**Đầu cảnh** (= cuối C11): NG quay sang TH, nhấc túi giấy lên bằng hai quai, giữ giữa hai người.

* **Shot 1 · Phản ứng · 6s · MCU** · Trong khung: NG + TH. NG chuyển cả hai quai sang tay trái giữ túi giấy, tay phải gang ngón cái–ngón út đo khoảng cách giữa hai quai dây nâu, mắt nheo nghiêm túc như đo hợp đồng; TH đứng cạnh, nhìn bàn tay NG.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy khẽ động.
* **Shot 2 · Hội thoại · 10s · MCU → MCU** · Trong khung: NG + TH. Góc 1 (MCU, 0–6s): NG đo gang tay xong, ngẩng lên, nói nghiêm túc. Góc 2 (MCU, 6–10s): TH nghe, nhướn mày, môi nén cười.
  **Thoại/VO:** NG: “Túi da đựng ví. Túi giấy đựng cả thế giới.” · **Âm:** Sting hài.
* **Shot 3 · Hành động · 7s · MS → CU → MS** · Trong khung: NG + TH. Góc 1 (MS, 0–2s): NG nâng túi giấy lên trước ngực. Góc 2 (CU, 2–5s): NG đặt túi giấy về đúng chỗ cũ trên quầy cạnh túi da, hai tay chỉnh quai thẳng, vuốt nếp. Góc 3 (MS, 5–7s): NG lùi nửa bước ngắm hai túi sóng đôi.
  **Thoại/VO:** (không thoại) · **Âm:** Giấy sột soạt, túi chạm mặt quầy.
* **Shot 4 · Hội thoại · 9s · MS → MCU** · Trong khung: TH + NG. Góc 1 (MS, 0–4s): TH, mắt nhìn túi da, hỏi. Góc 2 (MCU, 4–9s): NG trả lời tỉnh bơ, ngón tay chỉ nhẹ vào túi da.
  **Thoại/VO:** TH: “Còn túi da thì sao, cô chủ?” NG: “Nó còn phải chứng minh công dụng đã.” · **Âm:** Một nhịp im.
* **Shot 5 · Hành động · 6s · MS → MCU** · Trong khung: NG + TH. Góc 1 (MS, 0–3s): NG xoay người về phía cửa kính bên phải, chỉnh quai túi vải trên vai trái. Góc 2 (MCU, 3–6s): TH lùi nửa bước nhường lối, hai tay chắp trước người; túi giấy đứng lại trên quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân, vải sột soạt.

**Cuối cảnh:** Túi giấy đứng lại trên quầy; NG xoay người về phía cửa kính bên phải; TH lùi nửa bước nhường lối.

### KẾT CỤC TẬP 02

#### END_TAP02 · KẾT TẬP 02 – Gửi xe có miễn phí không? *(kết tập, nối sang tập sau)*

**Đầu cảnh** (= cuối C12): Túi giấy đứng lại trên quầy; NG xoay người về phía cửa kính bên phải; TH lùi nửa bước nhường lối.

* **Shot 1 · Thiết lập · 7s · WS** · Trong khung: NG + TH. Máy lùi chậm: NG bước dọc quầy về phía cửa kính bên phải; TH theo sau nửa bước rồi chậm lại, ngoái nhìn túi giấy trên quầy. Túi giấy và túi da vẫn trên quầy.
  **Thoại/VO:** (không thoại) · **Âm:** Bước chân êm trên sàn gỗ.
* **Shot 2 · Phản ứng · 6s · MCU** · Trong khung: TH. TH nhìn túi giấy, mím môi, khẽ thở ra rất nhẹ, rồi quay đi bước theo NG.
  **Thoại/VO:** (không thoại) · **Âm:** Hơi thở khẽ, bước chân.
* **Shot 3 · Kết · 12s · MS → WS** · Trong khung: NG + TH. Góc 1 (MS, 0–7s): NG tay phải đẩy cửa kính, chuông reo, ngoái lại nói với TH. Góc 2 (WS, 7–12s): máy từ phía quầy nhìn ra cửa; hai túi trên quầy ở tiền cảnh; NG bước ra ngoài, tay trái giữ quai túi vải; TH nửa người ở ngưỡng cửa.
  **Thoại/VO:** NG: “Nhớ hỏi gửi xe có miễn phí không!” · **Âm:** Chuông cửa.

**Cuối cảnh:** Khung kết tập: NG đẩy cửa kính bước ra, tay trái giữ quai túi vải; TH nửa người ở ngưỡng cửa; túi giấy và túi da vẫn trên quầy.

**Móc nối:** Tập 03 mở bằng NG ngồi xuống ghế nhung, tay trái kéo túi vải từ vai xuống, khớp động tác giữ quai túi vải ở khung cuối C13.

---

## PHỤ LỤC SẢN XUẤT

### Đạo cụ

* **P05 • Túi xách cao cấp** — 28 × 21 × 12 cm, da màu caramel, khóa kim loại vàng mờ, quai cong; là MẪU TRƯNG BÀY, luôn nằm giữa quầy ở mọi nhánh. Nhánh mua (C03): hàng mới nguyên hộp P38 giao về nhà, không ai cầm túi trong cảnh chung.
* **P38 • Hộp giao hàng** — Hộp giấy cứng màu kem 34 × 26 × 16 cm, nắp liền, dây ruy băng nâu, không logo; nhãn trắng in “GIAO VỀ NHÀ — ĐỖ BẢO NGỌC” (correct spelling, no gibberish text). Chỉ có ở C03: LY rút từ ngăn dưới quầy, cho NG xem, rồi cất lại vào ngăn trước H1.
* **P06 • Túi giấy** — 38 × 30 × 15 cm, giấy kem dày, quai dây nâu; mẫu trưng bày rỗng thuộc bộ sưu tập của LY. Đứng trên quầy từ C06 đến hết tập, không ai mang đi.
* **P07 • Máy thanh toán** — 18 × 8 cm đen mờ, màn hình chèn hậu kỳ; chỉ xuất hiện trong C03, cất xuống ngăn quầy trước H1.
* **P08 • Thẻ giá** — Giấy ngà 5 × 8 cm, “180.000.000 đ” (overlay), dây nâu; úp ở C01, lật ở C02.
* **P35 • Tờ thông tin dịch vụ** — Giấy trắng A5 gập đôi, 21 × 14,8 cm, không logo; mọi chữ trên tờ là overlay hậu kỳ. Chỉ có ở C10: LY rút từ ngăn dưới quầy, đặt lên quầy, rồi gập lại cầm theo vào phòng sau.
* **P36 • Sổ chính sách** — Bìa nâu trơn 15 × 21 cm, không logo; chỉ có ở C08: LY rút từ ngăn dưới quầy, lật xem, rồi ôm theo vào phòng sau.
* **P37 • Điện thoại của LY** — Vỏ đen mờ 14 × 7 cm, không logo; chỉ có ở C09: LY rút từ túi vest, mọi chữ trên màn hình là overlay hậu kỳ; cất lại túi vest trước khi vào phòng sau.
* **P01 • Điện thoại** — Vỏ xanh bạc hà 15 × 7,2 cm, xước nhẹ; mọi chữ trên màn hình là overlay hậu kỳ, không tạo shot riêng. Dùng lại toàn mùa.
* **P20 • Túi vải canvas** — Màu kem 38 × 40 cm, quai dài, hơi sờn; NG mang suốt mùa; khoác vai trái khi đi, móc lưng ghế hoặc đặt trên ghế khi ngồi.

### Ghi chú lệch chuẩn

* Mọi lựa chọn đều hội tụ (H1/H2); giá trị của lựa chọn nằm ở 3 bộ đếm trục, được đọc ở chữ tóm tắt cuối tập và ở 3 kết mùa (tập 06). Công cụ kiểm tra có thể báo `FAKE?` cho các lựa chọn hội tụ: đó là thông tin, không phải lỗi.
* Nhãn kết (Kỹ tính / Phóng khoáng / Gần gũi) do người viết đặt, không có kết True/Bad.

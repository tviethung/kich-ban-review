# KỊCH BẢN PHÂN NHÁNH — BẢN GIAO HƯỞNG SAU CƠN MƯA (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `ban_giao_huong_sau_con_mua.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | TP. Hồ Chí Minh (đề xuất; bản gốc chưa ghi) · tên nhân vật Việt (Trần Minh, Lâm Hạ, Bạch Trà) |
| Thể loại · cơ chế | Tâm lý, Đô thị, Ngôn tình, Đấu trí, Tương tác lựa chọn · Góc quay chủ đạo POV (người chơi là Trần Minh; diễn viên đối diện nhìn thẳng vào ống kính) · Cách Trần Minh đối xử với Bạch Trà (lựa chọn 1) và với Lâm Hạ (lựa chọn 2–3) quyết định anh có bằng chứng gì và vợ còn tin anh không; hai thứ đó quyết định ván cuối ở sảnh tiệc |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Văn phòng Chủ tịch — 21:45, đêm mưa (S01, S02_A, S02_B, S02_C) · B: Căn hộ penthouse — 23:10 (S03, S04_A, S04_B, S04_C) · C: Khách sạn tối hôm sau — sảnh tiệc, phòng nghỉ, phòng họp (S05_A, S05_B, S06, S07_A, S07_C) · Kết cục: ban công nhà vườn / văn phòng đêm / phòng họp đêm muộn |
| Nhân vật | `tran_minh` Trần Minh (POV, 32t, Chủ tịch; chỉ có giọng và đôi tay trong khung) · `lam_ha` Lâm Hạ (30t, người vợ, nhà thiết kế; luôn có quyển sổ phác thảo) · `bach_tra` Bạch Trà (24t, thư ký mới; là người giữ chiếc khóa dữ liệu của Chủ tịch hằng ngày) |
| Cờ | `nam_bang_chung=true` · **CÓ ĐOẠN QUAY ĐÊM MƯA**: Trần Minh lưu trong điện thoại một đoạn quay Bạch Trà đêm mưa (1A: camera văn phòng lúc cô ngã vào anh; 1C: qua vách kính, cô ấn vân tay hỏng mấy lần lên máy tính bảng) — lúc lưu, anh tưởng chỉ để phòng tin đồn — đặt ở 1A hoặc 1C, đọc ở 6A (một mình đủ mở kết True qua phòng họp) — gợi ý khóa: "Anh không giữ lại đoạn quay nào từ đêm mưa" / "You kept no footage from the rainy night" <br> `ha_van_tin=true` · **LÂM HẠ VẪN TIN ANH**: Lâm Hạ đã nghe anh nói thật và cho anh xem tin nhắn lạ lúc 21:46 — đặt ở 2A hoặc 3A, đọc ở 4A (một mình đủ mở kết True qua phòng nghỉ) — gợi ý khóa: "Lâm Hạ chưa đủ tin để đi cùng anh" / "Lam Ha doesn't trust you enough to go with you" |
| Cờ là gì? | CÓ ĐOẠN QUAY ĐÊM MƯA = anh đã lưu một đoạn quay Bạch Trà đêm mưa; lúc đó nó trông như bằng chứng chống tin đồn ngoại tình, chỉ sau cú lật bài mới thành bằng chứng chép trộm dữ liệu. LÂM HẠ VẪN TIN ANH = vợ còn đứng về phía anh và đã đưa anh xem tin nhắn lạ cũng gửi lúc 21:46. Bằng chứng nằm ở hai chiếc điện thoại: ảnh 21:46 trong máy vợ (chỉ dùng được ở phòng nghỉ, khi vợ còn tin mà đi cùng anh) và đoạn quay trong máy anh (dùng ở phòng họp, đủ để khỏi chạm vân tay; gửi cho vợ, nó còn xóa luôn nghi ngờ ngoại tình — đúng công dụng anh tưởng lúc lưu). Có một trong hai, đi đúng phòng, là đủ |
| Kết cục | `END_BINH_MINH_SAU_CON_MUA` (True: 5A ở phòng nghỉ — vào được nhờ cờ LÂM HẠ VẪN TIN ANH; hoặc 6A ở phòng họp — cần cờ CÓ ĐOẠN QUAY ĐÊM MƯA) · `END_CHIEC_GHE_TRONG` (Bittersweet, chọn 4B, 5B hoặc 6C) · `END_VAN_CO_LAT_NGUOC` (Bad, chọn 5C hoặc 6B) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Văn phòng 21:45, Bạch Trà loạng choạng về phía bạn"] --> C1{"LỰA CHỌN 1: đáp lại Bạch Trà?"}
    C1 -->|"1A · Dứt khoát giữ khoảng cách (đặt cờ CÓ ĐOẠN QUAY ĐÊM MƯA)"| S02_A["S02_A · A: Trà rút khóa ra về, bạn lưu đoạn camera phòng khi bị đồn"]
    C1 -->|"1B · Đỡ lấy và hỏi han ân cần"| S02_B["S02_B · A: Trà nắm tay bạn, vạt áo quệt lên tay áo vest"]
    C1 -->|"1C · Im lặng quan sát lạnh lùng (đặt cờ CÓ ĐOẠN QUAY ĐÊM MƯA)"| S02_C["S02_C · A: Qua vách kính, bạn quay cảnh Trà ấn vân tay hỏng lên máy tính bảng"]
    S02_A --> S03["S03 · B: Penthouse 23:10, Lâm Hạ hỏi về thư ký mới"]
    S02_B --> S03
    S02_C --> S03
    S03 --> C2{"LỰA CHỌN 2: trả lời vợ thế nào?"}
    C2 -->|"2A · Thành thật và trân trọng (đặt cờ LÂM HẠ VẪN TIN ANH)"| S04_A["S04_A · B: Lâm Hạ lật điện thoại, tin nhắn lạ lúc 21:46"]
    C2 -->|"2B · Né tránh, bao biện"| S04_B["S04_B · B: Màn hình máy vợ sáng lên, tin nhắn lạ chưa xóa"]
    C2 -->|"2C · Khó chịu, gắt gỏng"| S04_C["S04_C · B: Lâm Hạ gập sổ phác thảo, sang phòng khách ngủ"]
    S04_A --> S05_A["S05_A · C: Hai vợ chồng khoác tay bước vào sảnh tiệc"]
    S04_B --> C3{"LỰA CHỌN 3: tin nhắn lạ trên máy vợ?"}
    C3 -->|"3A · Nói thật chuyện tối nay, mời vợ đi tiệc cùng (đặt cờ LÂM HẠ VẪN TIN ANH)"| S05_A
    C3 -->|"3B · Làm như chưa thấy gì, đi ngủ"| S05_B["S05_B · C: Bạn đến tiệc một mình, Lâm Hạ tự đến sau"]
    S04_C --> S05_B
    S05_A --> S06["S06 · C: Sảnh tiệc 20:15, nước bắn lên váy Lâm Hạ dưới đèn flash"]
    S05_B --> S06
    S06 --> C4{"LỰA CHỌN 4: nước đổ, đèn flash?"}
    C4 -->|"4A · Cởi áo vest choàng cho vợ, dắt vợ vào phòng nghỉ (cần cờ LÂM HẠ VẪN TIN ANH: đi 2A hoặc 3A)"| S07_A["S07_A · C: Phòng nghỉ, Lâm Hạ đọc ra tâm điểm bức ảnh 21:46"]
    C4 -->|"4B · Ở lại dỗ dành Bạch Trà để tránh ồn ào trước báo giới"| END_CHIEC_GHE_TRONG(["ENDING 2 · Chiếc Ghế Trống"])
    C4 -->|"4C · Lạnh mặt đưa Bạch Trà vào thế bị động, kiểm tra sơ hở"| S07_C["S07_C · C: Phòng họp, Bạch Trà đẩy máy tính bảng chờ vân tay"]
    S07_A --> C5{"LỰA CHỌN 5: trả giá bằng gì?"}
    C5 -->|"5A · Xin ảnh 21:46 gửi ban kiểm soát, cho thu máy tính bảng của Trà, hoãn ký sáp nhập"| END_BINH_MINH_SAU_CON_MUA(["ENDING 1 · Bình Minh Sau Cơn Mưa"])
    C5 -->|"5B · Để vợ lại phòng nghỉ, ra sảnh dàn xếp với báo giới"| END_CHIEC_GHE_TRONG
    C5 -->|"5C · Gọi Bạch Trà vào, tự mở máy tính bảng của cô ta để kiểm tra"| END_VAN_CO_LAT_NGUOC(["ENDING 3 · Ván Cờ Lật Ngược"])
    S07_C --> C6{"LỰA CHỌN 6: máy tính bảng của Trà?"}
    C6 -->|"6A · Không mở, gửi đoạn quay đêm mưa cho ban kiểm soát và cho vợ, gọi bảo vệ (cần cờ CÓ ĐOẠN QUAY ĐÊM MƯA: đi 1A hoặc 1C)"| END_BINH_MINH_SAU_CON_MUA
    C6 -->|"6B · Chạm vân tay mở máy tính bảng để tự kiểm tra"| END_VAN_CO_LAT_NGUOC
    C6 -->|"6C · Đẩy máy trả Bạch Trà, quay ra sảnh ký cho kịp giờ"| END_CHIEC_GHE_TRONG
```

### Mở đầu / Tóm tắt

Đêm mưa trước tiệc cổ đông mừng thương vụ sáp nhập, Chủ tịch Trần Minh (người chơi) làm việc muộn; thư ký mới Bạch Trà mang trà, loạng choạng ngã về phía anh. Ở nhà, vợ anh — Lâm Hạ — đã nhận được một tin nhắn lạ. Tối hôm sau, giữa sảnh tiệc đầy phóng viên, Bạch Trà hất nước lên váy Lâm Hạ đúng lúc đèn flash nháy. Người chơi tưởng đây là chuyện một "trà xanh" muốn cướp chồng người khác.

**Twist cốt lõi:** Bạch Trà chưa bao giờ muốn Trần Minh. Mọi cử chỉ mập mờ chỉ là màn che: lúc 21:46, khi cô nghiêng người về phía anh, chiếc khóa dữ liệu trên laptop đã bị chép sang máy tính bảng của cô — và đúng phút đó cô nhắn cho Lâm Hạ để vợ chồng anh nghi nhau. Bản sao bị khóa, chỉ mở được bằng vân tay Chủ tịch. Cú hất nước ở tiệc là để Trần Minh nổi giận, tự kéo cô vào phòng họp "kiểm tra sơ hở" — và tự tay chạm vân tay mở máy cho cô. Lựa chọn "cứng rắn" nhất lại chính là thứ cô cần. Trước nhịp lật bài, người chơi chỉ thấy những mảnh mơ hồ (một cái chạm ngón cái, một đoạn camera lưu phòng tin đồn, mấy lần ấn vân tay hỏng qua vách kính, một ánh nhìn vào bàn tay phải) và đọc chúng như chuyện tán tỉnh.

### Tuyến nhân vật

Góc quay chủ đạo: POV (Góc nhìn thứ nhất của nhân vật Trần Minh – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Tạo hình nhân vật & bối cảnh**

* **Trần Minh (POV – 32t – Chủ tịch):** Tóc cắt gọn gàng kiểu Side-part hoặc Textured Crop, râu ria nhẵn nhụi, vóc dáng cân đối. Mặc suit xanh navy/sơ mi trắng khi đi làm; áo thun trơn cổ tròn hoặc sơ mi linen mở khuy trên khi ở nhà.
* **Lâm Hạ (30t – Người vợ):** Tóc dài ngang lưng hoặc lỡ vai uốn sóng lơi nhẹ nhàng, mái bay tự nhiên, trang điểm tông nude/cam đào trong trẻo. Mặc đầm lụa hoặc cardigan dáng rộng màu kem/be khi ở nhà; đầm cocktail trắng tối giản khi dự tiệc; đầm linen vàng nhạt ở kết cục đẹp.
* **Bạch Trà (24t – Thư ký / "Trà xanh"):** Tóc dài đen hoặc nâu hạt dẻ buông xõa, mái thưa nhẹ, trang điểm tự nhiên, vẻ ngoài mong manh ngây thơ nhưng ánh mắt đôi lúc thoáng sắc lạnh. Mặc sơ mi voan trắng mềm, chân váy chữ A sáng màu khi đi làm; đầm sáng màu khéo khoe đường nét khi dự tiệc.

**Đạo cụ xuyên suốt (gài từ S01):** chiếc khóa dữ liệu USB bạc có đèn xanh (mở kho dữ liệu sáp nhập; Bạch Trà giữ hộ Chủ tịch mỗi tối) · laptop của Chủ tịch (mở bằng cảm biến vân tay ngón cái phải) · camera an ninh góc trần văn phòng (xem được trên điện thoại của Chủ tịch) · máy tính bảng công ty của Bạch Trà (kẹp dưới xấp tài liệu) · tách trà hoa cúc · điện thoại của Lâm Hạ · quyển sổ phác thảo của Lâm Hạ (trang vẽ một ngôi nhà vườn).

### S01 · Văn phòng Chủ tịch — 21:45 (ĐÊM MƯA) (≈35s)

**Bối cảnh:** Văn phòng lớn, cửa kính cao sát trần nhìn ra thành phố mưa tầm tã, ánh đèn bàn vàng ấm, xung quanh hơi tối, bàn làm việc ngổn ngang hồ sơ. Tiếng mưa gõ kính rì rào hòa cùng nhạc nền trầm nhẹ.

**Neo đạo cụ (thêm):** Laptop mở kho dữ liệu sáp nhập, cắm chiếc khóa dữ liệu bạc nháy đèn xanh; cạnh bàn phím là cảm biến vân tay, bạn vừa đặt ngón cái phải lên để mở máy. Góc trần có mắt camera an ninh, đèn đỏ nhỏ. Bạch Trà ôm xấp tài liệu, bên dưới kẹp chiếc máy tính bảng công ty.

**Shot & góc quay:**

**Shot 1 (6s · Wide / Slow Push-in):** Máy ngang tầm mắt đẩy chậm từ cửa văn phòng lướt qua bàn làm việc đầy tài liệu, dừng lại trước ghế Chủ tịch.

**Shot 2 (7s · Medium Shot – POV):** Bạch Trà bước lại gần bàn, đặt tách trà hoa cúc nóng xuống, vô tình chạm nhẹ mu bàn tay vào tay bạn rồi cúi xuống nhặt xấp tài liệu rơi, nghiêng người loạng choạng về phía bạn.

**Shot 3 (8s · Cận mặt & thoại, nối tư thế nghiêng của Shot 2):**

**BẠCH TRÀ:** *(Giọng nhỏ nhẹ, hơi run)* Chủ tịch, anh làm việc muộn quá rồi... Sàn trơn nên em bị trượt chân. Chị Hạ ở nhà chắc ngủ rồi, anh đừng tự làm khó mình nữa.

**Shot 4 (6s · Medium Close-up / Slow Push-in):** Máy đẩy chậm tới gần khi Bạch Trà ngước nhìn lên đầy mong manh, tay bám nhẹ mép bàn và nghiêng thêm về phía khung hình.

**Shot 5 (5s · Cận cảnh – chi tiết gài, thêm):** Đồng hồ laptop nhảy sang 21:46; ngón cái bạn vừa rời cảm biến vân tay; đèn xanh của khóa dữ liệu nháy dồn ngay dưới xấp tài liệu cô đang tì lên.

**Shot 6 (4s · Close-up – Bạch Trà):** Cận mặt giữ biểu cảm tủi thân/dò xét trong 1.5 giây trước khi hiện lựa chọn, sau đó nối thẳng sang phản ứng tương ứng.

**[LỰA CHỌN 1 – 5 GIÂY]**

* **1A** · Dứt khoát giữ khoảng cách: "Bạch Trà, đây là văn phòng, chú ý tác phong. Đưa tài liệu rồi cô về đi."
  (Bạch Trà hơi sượng lại, hạ mắt giả vờ tủi thân rồi gật đầu bước ra; trước khi đóng cửa, cô liếc nhìn lại đầy ẩn ý -> Chuyển cảnh) → `S02_A` (đặt cờ CÓ ĐOẠN QUAY ĐÊM MƯA)
* **1B** · Đỡ lấy và hỏi han ân cần: "Cô có sao không? Đưa tay đây anh xem."
  (Bạch Trà mỉm cười nhẹ đầy đắc ý khi cúi mặt, ngước lên cảm kích rồi vô tình quệt vạt áo lên tay áo vest của bạn -> Chuyển cảnh) → `S02_B`
* **1C** · Im lặng quan sát lạnh lùng: (Không nói gì, chỉ nhìn cô ta chằm chằm)
  (Bạch Trà chột dạ, vội đứng thẳng dậy, lúng túng đặt tài liệu lên bàn rồi xin phép ra ngoài -> Chuyển cảnh) → `S02_C` (đặt cờ CÓ ĐOẠN QUAY ĐÊM MƯA)

### S02_A · Văn phòng Chủ tịch — Đoạn camera phòng khi bị đồn (≈35s)

**Bối cảnh & neo không gian:** Cùng văn phòng; Bạch Trà đứng cạnh bàn, xấp tài liệu đã trả về tay bạn, laptop vẫn cắm khóa dữ liệu.

**Ánh sáng & màu sắc:** Đèn bàn vàng ấm, ánh xanh lạnh của màn hình laptop hắt lên mép bàn.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh – POV):** Bạch Trà hơi sượng lại, hạ mắt, đưa xấp tài liệu cho bạn — chiếc máy tính bảng cô rút ra, ôm sát người — rồi với tay rút chiếc khóa dữ liệu khỏi laptop như mọi tối.

**Shot 2 (8s · Cận mặt & thoại):**

**BẠCH TRÀ:** Em rút khóa cất cho anh như mọi tối nhé. Mai ở tiệc anh cần mở máy gì cứ gọi em, chìa khóa em vẫn giữ mà.

**Shot 3 (6s · Trung cảnh):** Cô bước ra; trước khi đóng cửa, cô liếc nhìn lại đầy ẩn ý — ánh mắt dừng ở bàn tay bạn đặt trên laptop.

**Shot 4 (6s · Cận tay – POV):** Tay bạn mở ứng dụng camera văn phòng trên điện thoại, lưu đoạn 21:45–21:47. Ảnh xem trước: Bạch Trà nghiêng người sát về phía bạn, xấp tài liệu đè lên mép laptop.

**Shot 5 (7s · Cận tay & thoại POV):**

**TRẦN MINH (giọng POV):** Thư ký mới ngã vào Chủ tịch lúc gần mười giờ đêm. Mai ai đồn gì, mình có cái này.

### S02_B · Văn phòng Chủ tịch — Vạt áo trên tay vest (≈35s)

**Bối cảnh & neo không gian:** Cùng văn phòng; Bạch Trà đứng sát ghế Chủ tịch, tay cô trong tay bạn; laptop phía sau vai cô.

**Ánh sáng & màu sắc:** Đèn bàn vàng ấm khép gần hai bàn tay; hậu cảnh mờ.

**Shot & góc quay:**

**Shot 1 (8s · Cận tay – POV):** Bàn tay bạn đỡ lấy tay Bạch Trà; ngón cái cô miết lên đầu ngón cái phải của bạn lâu hơn một nhịp; cô cúi mặt, khóe môi nhếch nhẹ đầy đắc ý rồi ngước lên cảm kích, vạt áo voan quệt một vệt phấn nền lên tay áo vest của bạn.

**Shot 2 (6s · Trung cảnh):** Cô rút khóa dữ liệu khỏi laptop, động tác quen tay như mọi tối.

**Shot 3 (8s · Cận mặt & thoại):**

**BẠCH TRÀ:** Em rút khóa cất cho anh như mọi tối nhé. Mai ở tiệc anh cần mở máy gì cứ gọi em, chìa khóa em vẫn giữ mà.

**Shot 4 (6s · Trung cảnh, rack focus):** Sau vai cô, trên màn hình laptop, một thông báo nhỏ nháy lên rồi tắt trong một giây — nằm ngoài vùng nét, bạn không nhìn tới.

**Shot 5 (6s · Cận mặt & thoại):**

**BẠCH TRÀ:** Cảm ơn Chủ tịch. Anh tốt với em như vậy, em sẽ nhớ.

### S02_C · Văn phòng Chủ tịch — Qua vách kính (≈35s)

**Bối cảnh & neo không gian:** Văn phòng nhìn qua vách kính ra bàn thư ký bên ngoài; laptop của bạn trên bàn.

**Ánh sáng & màu sắc:** Trong phòng đèn vàng; ngoài vách kính khu thư ký tối, chỉ ánh màn hình xanh hắt lên mặt Bạch Trà.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh – POV):** Bạch Trà chột dạ, đứng thẳng dậy, lúng túng đặt tài liệu lên bàn nhưng giữ lại chiếc máy tính bảng ép sát người, tay hơi run khi rút khóa dữ liệu khỏi laptop.

**Shot 2 (8s · Cận mặt & thoại):**

**BẠCH TRÀ:** Em rút khóa cất cho anh như mọi tối nhé. Mai ở tiệc anh cần mở máy gì cứ gọi em, chìa khóa em vẫn giữ mà.

**Shot 3 (7s · Toàn cảnh qua kính):** Cô xin phép ra ngoài. Bạn vẫn không rời mắt: qua vách kính, cô ngồi xuống bàn, đặt chiếc máy tính bảng xuống, ấn ngón cái lên màn hình — chớp đỏ — ấn lại — lại chớp đỏ.

**Shot 4 (6s · Cận tay – POV):** Tay bạn giơ điện thoại quay lại; trong khung hình cô cắn môi, liếc về phía văn phòng bạn. Bạn hạ máy xuống.

**Shot 5 (7s · Cận tay & thoại POV):**

**TRẦN MINH (giọng POV):** Run đến mức mở máy mình không nổi. Để xem mai cô ta còn diễn đến đâu.

### S03 · Căn hộ penthouse — 23:10 (TỔ ẤM) (≈35s)

*Mở cảnh trung tính:* bạn về nhà muộn; chuyện ở văn phòng đã qua, không ai nhắc tới.

**Bối cảnh:** Phòng khách căn hộ cao cấp, ánh đèn vàng dịu ấm áp, trên bàn trà có bát canh dưỡng sinh nóng và quyển sổ phác thảo thiết kế. Tiếng mưa ngoài cửa sổ nhỏ dần.

**Neo đạo cụ (thêm):** Quyển sổ phác thảo mở ở trang vẽ một ngôi nhà vườn; cạnh bát canh, điện thoại của Lâm Hạ úp mặt xuống.

**Shot & góc quay:**

**Shot 1 (7s · Medium Shot – POV):** Máy tĩnh ở vị trí ngồi trên sofa; Lâm Hạ bưng ly nước ấm từ bếp bước ra, mỉm cười nhẹ, ánh mắt dịu dàng nhưng tinh ý lướt qua trang phục của bạn.

**Shot 2 (5s · Cận cảnh – bàn trà, thêm):** Bát canh bốc khói, sổ phác thảo mở trang ngôi nhà vườn, điện thoại của Lâm Hạ úp mặt xuống.

**Shot 3 (6s · Medium Close-up / Slow Push-in):** Máy đẩy chậm nhẹ nhàng khi Lâm Hạ bước tới gần, ngồi xuống hoặc đứng đối diện nhìn thẳng vào ống kính.

**Shot 4 (8s · Cận mặt & thoại, nối cuối cú đẩy máy của Shot 3):**

**LÂM HẠ:** *(Giọng trầm ấm, ánh mắt sắc sảo)* Anh về rồi à? Em hâm canh cho anh. Dạo này anh hay về muộn, thư ký mới chăm sóc anh chu đáo lắm phải không?

**Shot 5 (6s · Close-up – Lâm Hạ):** Cận mặt giữ khung hình ổn định vài giây chờ lựa chọn, rồi cắt sang phản ứng tương ứng trước khi cả hai chuẩn bị cho tiệc cổ đông ngày hôm sau.

**[LỰA CHỌN 2 – 6 GIÂY]**

* **2A** · Thành thật & trân trọng: "Em đừng lo. Anh đã giữ khoảng cách, mai tiệc cổ đông em đi cùng anh nhé."
  (Lâm Hạ khẽ mỉm cười dịu dàng, gật đầu đồng ý đi cùng -> Chuyển cảnh) → `S04_A` (đặt cờ LÂM HẠ VẪN TIN ANH)
* **2B** · Né tránh / Bao biện: "Công việc thôi mà, em đừng nghĩ nhiều quá."
  (Lâm Hạ khựng lại một nhịp, ánh mắt trầm xuống nhẹ nhàng rồi gật đầu im lặng -> Chuyển cảnh) → `S04_B`
* **2C** · Khó chịu, gắt gỏng: "Em dạo này nhạy cảm quá đấy, anh đi làm vì công ty chứ có đi chơi đâu."
  (Lâm Hạ giữ vẻ bình thản đến lạnh lùng, ánh mắt thoáng thất vọng rồi quay đi -> Chuyển cảnh) → `S04_C`

### S04_A · Căn hộ penthouse — Tin nhắn lúc 21:46 (≈35s)

**Bối cảnh & neo không gian:** Sofa phòng khách, bát canh, sổ phác thảo mở trang nhà vườn; Lâm Hạ ngồi cạnh bạn.

**Ánh sáng & màu sắc:** Đèn vàng dịu, màn hình điện thoại hắt sáng trắng lên mặt Lâm Hạ.

**Shot & góc quay:**

**Shot 1 (7s · Cận tay):** Lâm Hạ lật điện thoại lên, đưa về phía ống kính: tin nhắn từ số lạ lúc 21:46 — "Chị ngủ đi, Chủ tịch có em lo rồi." — kèm ảnh nhỏ một tách trà hoa cúc cạnh tay bạn.

**Shot 2 (6s · Cận mặt & thoại):**

**LÂM HẠ:** Em định không hỏi. Nhưng anh rủ em đi cùng trước, nên em cho anh xem.

**Shot 3 (6s · Cận tay):** Cô kéo quyển sổ phác thảo lại gần, ngón tay đặt lên bản vẽ ngôi nhà vườn.

**Shot 4 (7s · Cận mặt & thoại):**

**LÂM HẠ:** Nhà vườn này mình vẽ năm đầu cưới. Mai em đi cùng anh.

**Shot 5 (6s · Cận mặt & thoại, cùng trục Shot 4):**

**LÂM HẠ:** Ai muốn gì, cứ để họ nhìn thấy hai mình.

### S04_B · Căn hộ penthouse — Màn hình chưa xóa (≈35s)

**Bối cảnh & neo không gian:** Phòng khách; Lâm Hạ bưng bát canh vào bếp, điện thoại để lại trên bàn trà.

**Ánh sáng & màu sắc:** Đèn vàng dịu; ánh trắng từ màn hình điện thoại là điểm sáng duy nhất trên bàn.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Lâm Hạ gật đầu im lặng, bưng bát canh vào bếp. Điện thoại của cô rung, màn hình sáng lên.

**Shot 2 (7s · Cận cảnh – POV):** Bạn liếc xuống: tin nhắn chưa xóa từ số lạ, gửi lúc 21:46 — "Chị ngủ đi, Chủ tịch có em lo rồi." — kèm ảnh nhỏ một tách trà hoa cúc cạnh tay bạn.

**Shot 3 (6s · Trung cảnh):** Lâm Hạ quay lại, thấy bạn đang nhìn, lặng lẽ úp điện thoại xuống.

**Shot 4 (7s · Cận mặt & thoại):**

**LÂM HẠ:** Anh không cần giải thích. Em chỉ cần biết, mai anh muốn em đứng ở đâu.

**Shot 5 (6s · Cận mặt):** Lâm Hạ nhìn thẳng vào ống kính, chờ câu trả lời.

**[LỰA CHỌN 3 – 6 GIÂY]**

* **3A** · Nói thật mọi chuyện tối nay, mời vợ đi tiệc cùng: "Thư ký mới có ý đồ. Mai em đứng cạnh anh."
  (Lâm Hạ im một nhịp, rồi lật điện thoại lên lại, đặt vào tay bạn -> Chuyển cảnh) → `S05_A` (đặt cờ LÂM HẠ VẪN TIN ANH)
* **3B** · Làm như chưa thấy gì, đi ngủ: "Muộn rồi, mình ngủ thôi." → `S05_B`

### S04_C · Căn hộ penthouse — Cánh cửa phòng khách (≈35s)

**Bối cảnh & neo không gian:** Phòng khách; bát canh nguội dần trên bàn trà, cửa phòng ngủ khách ở cuối hành lang.

**Ánh sáng & màu sắc:** Đèn vàng tắt bớt một ngọn, hành lang tối.

**Shot & góc quay:**

**Shot 1 (6s · Cận tay):** Lâm Hạ gập quyển sổ phác thảo lại, che mất bản vẽ ngôi nhà vườn.

**Shot 2 (6s · Trung cảnh):** Cô cầm điện thoại và chiếc gối, đứng dậy, không nhìn vào ống kính.

**Shot 3 (8s · Cận mặt & thoại):**

**LÂM HẠ:** Mai em tự đến tiệc. Cổ đông cần thấy vợ Chủ tịch, chứ không cần thấy chúng ta.

**Shot 4 (7s · Toàn cảnh – POV):** Cô đi dọc hành lang tối; cửa phòng khách khép lại, tiếng chốt cửa nhỏ.

**Shot 5 (6s · Cận cảnh):** Bát canh trên bàn đã thôi bốc khói.

### S05_A · Sảnh tiệc khách sạn — Khoác tay bước vào (≈35s)

**Bối cảnh & neo không gian:** Lối vào sảnh tiệc tối hôm sau, thảm đỏ, phóng viên kinh tế ở góc xa; Lâm Hạ mặc đầm cocktail trắng tối giản khoác tay bạn.

**Ánh sáng & màu sắc:** Đèn vàng pha xanh tím, đèn flash lác đác.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh – POV):** Hai vợ chồng bước vào giữa tiếng nhạc nhẹ; tay Lâm Hạ siết nhẹ cánh tay bạn.

**Shot 2 (6s · Cận mặt & thoại):**

**LÂM HẠ:** Tối nay có gì, anh cứ nhìn em là được.

**Shot 3 (7s · Trung cảnh):** Bên kia sảnh, Bạch Trà trong chiếc đầm sáng màu đang nói gì đó với một phóng viên, tay cầm ly nước.

**Shot 4 (6s · Cận mặt – Bạch Trà):** Ánh mắt cô rời phóng viên, dừng ở bàn tay phải của bạn.

**Shot 5 (7s · Trung cảnh):** Khách mời dồn lại chúc mừng; Lâm Hạ đứng cạnh bạn giữa đám đông.

### S05_B · Sảnh tiệc khách sạn — Hai người đến riêng (≈35s)

**Bối cảnh & neo không gian:** Lối vào sảnh tiệc; bạn đi một mình, phóng viên kinh tế ở góc xa.

**Ánh sáng & màu sắc:** Đèn vàng pha xanh tím, đèn flash lia về phía bạn rồi tìm người đi cùng.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh – POV):** Bạn bước vào một mình; một phóng viên hỏi với theo: "Phu nhân không đi cùng Chủ tịch ạ?"

**Shot 2 (7s · Trung cảnh):** Lâm Hạ đến sau, đầm cocktail trắng tối giản, chào các cổ đông rồi bước tới đứng cạnh bạn chụp ảnh, không khoác tay.

**Shot 3 (6s · Cận mặt & thoại):**

**LÂM HẠ:** Em đến vì cổ đông, không phải vì anh.

**Shot 4 (7s · Cận mặt – Bạch Trà):** Bên kia sảnh, Bạch Trà cầm ly nước, ánh mắt dừng ở bàn tay phải của bạn.

**Shot 5 (6s · Trung cảnh):** Đèn flash nháy; Lâm Hạ đứng cạnh bạn giữa đám đông.

### S06 · Sảnh tiệc khách sạn — 20:15 (CAO TRÀO) (≈35s)

*Mở cảnh trung tính:* trên mọi đường, Lâm Hạ đang đứng cạnh bạn (khoác tay hoặc không) khi Bạch Trà tiến tới. **Nhịp cao trào 1 — BỊ DỒN.**

**Bối cảnh:** Sảnh tiệc sang trọng, đèn vàng pha xanh tím, tiếng nhạc nhẹ, khách mời nâng ly và các phóng viên kinh tế đứng ở góc xa.

**Shot & góc quay:**

**Shot 1 (7s · Wide / Tracking):** Máy di chuyển nhẹ theo nhịp sảnh tiệc, lấy khung cảnh bạn đang đứng cạnh Lâm Hạ giữa đám đông khách mời.

**Shot 2 (7s · Pan – Medium Wide):** Máy lia ngang khi Bạch Trà bưng ly nước tiến tới, đột ngột hất nhẹ cổ tay làm nước bắn lên váy Lâm Hạ ngay lúc đèn flash máy ảnh nhấp nháy.

**Shot 3 (8s · Cận mặt & thoại, cắt trên ánh flash):**

**BẠCH TRÀ:** *(Hoảng hốt)* Chị Hạ, em xin lỗi, em vấp chân... Chủ tịch, em không cố ý làm chị Hạ mất mặt trước truyền thông đâu!

**Shot 4 (7s · Medium Close-up / Dynamic Push):** Máy đẩy nhanh hơn một nhịp về phía Bạch Trà và Lâm Hạ khi ánh đèn flash rọi thẳng, đẩy cao trào trước thời gian đếm ngược.

**BẠCH TRÀ:** *(thì thầm, chỉ đủ cho bạn nghe, mắt vẫn ngấn nước)* Anh giận em đi, Chủ tịch. Giận thật to vào.

**Shot 5 (4s · Cut on Action):** Cắt ngay khoảnh khắc hành động theo lựa chọn của người chơi để nối mượt sang từng kết cục.

**[LỰA CHỌN 4 – 6 GIÂY]**

* **4A** · Cởi áo vest choàng cho vợ, dắt vợ vào phòng nghỉ: "Lâm Hạ, đi với anh." → `S07_A` *(cần cờ LÂM HẠ VẪN TIN ANH: đi 2A hoặc 3A; locked: "Lâm Hạ chưa đủ tin để đi cùng anh" / "Lam Ha doesn't trust you enough to go with you")*
* **4B** · Ở lại dỗ dành Bạch Trà để tránh ồn ào trước báo giới: "Cô bình tĩnh lại đi, để tôi xử lý." → `END_CHIEC_GHE_TRONG`
* **4C** · Lạnh mặt đưa Bạch Trà vào thế bị động, kiểm tra sơ hở: "Cô làm hỏng việc rồi, vào phòng họp nói chuyện ngay." → `S07_C`

### S07_A · Phòng nghỉ khách sạn — Tâm điểm bức ảnh 21:46 (≈38s)

**Nhịp cao trào 2 — LẬT BÀI.** (Chỉ vào được khi Lâm Hạ còn tin anh.)

**Bối cảnh & neo không gian:** Phòng nghỉ nhỏ cạnh sảnh, gương trang điểm viền đèn; Lâm Hạ ngồi trên ghế, khoác áo vest của bạn, vạt váy trắng ướt sẫm; ngoài cửa tiếng phóng viên xôn xao.

**Ánh sáng & màu sắc:** Đèn gương trắng ấm, khe cửa hắt vào ánh flash chớp nháy.

**Shot & góc quay:**

**Shot 1 (7s · Cận tay):** Điện thoại của bạn rung liên tục: ảnh "Phu nhân Chủ tịch làm khó thư ký" đã lên mạng; đè lên là tin nhắn mới của Bạch Trà: "Chủ tịch, em đợi anh ở phòng họp. Anh nghi em thì em đưa máy cho anh kiểm tra."

**Shot 2 (7s · Cận cảnh):** Lâm Hạ phóng to tấm ảnh tách trà lúc 21:46 trên máy mình: sau tách trà, cạnh ngón cái bạn, chiếc khóa dữ liệu trên laptop đang nháy đèn xanh.

**Shot 3 (6s · Cận mặt & thoại):**

**LÂM HẠ:** Em vẽ nhà mười năm rồi. Bản vẽ nào cũng có một tâm điểm.

**Shot 4 (7s · Cận mặt & thoại):**

**LÂM HẠ:** Ảnh này không chụp anh đâu, Minh. Nó chụp cái khóa cạnh tay anh.

**Shot 5 (6s · Cận mặt & thoại):**

**LÂM HẠ:** Cô ta không cần anh nhìn cô ta. Cô ta cần anh nhìn sai chỗ.

**Shot 6 (5s · Cận mặt & thoại, cùng trục):**

**LÂM HẠ:** Giờ anh định làm gì? Ký cho xong, hay nói cho rõ?

**[LỰA CHỌN 5 – 6 GIÂY]** *(nhịp 3 — TRẢ GIÁ: lựa chọn nào cũng mất một thứ)*

* **5A** · Xin ảnh 21:46 của vợ gửi ban kiểm soát, cho bảo vệ thu máy tính bảng của Bạch Trà, chấp nhận hoãn ký sáp nhập: "Gửi ảnh đó cho anh. Hoãn lễ ký, thu máy của cô ta." → `END_BINH_MINH_SAU_CON_MUA` *(mất: thương vụ đêm nay; mở với mọi tổ hợp cờ — vào được phòng nghỉ đã nghĩa là vợ còn tin; ảnh 21:46 chụp từ đúng bàn Chủ tịch, giờ đó chỉ Bạch Trà ở đó, cộng chiếc máy bị thu là đủ để ban kiểm soát điều tra mà không ai phải chạm vân tay)*
* **5B** · Để vợ lại phòng nghỉ, ra sảnh dàn xếp với báo giới để kịp ký: "Em ngồi đây, anh ra lo cho xong đã." → `END_CHIEC_GHE_TRONG` *(mất: Lâm Hạ)*
* **5C** · Gọi Bạch Trà vào, tự mở máy tính bảng của cô ta để kiểm tra: "Anh cần bằng chứng. Gọi cô ta vào đây." → `END_VAN_CO_LAT_NGUOC` *(mất: tập đoàn)*

### S07_C · Phòng họp khách sạn — Máy tính bảng chờ vân tay (≈35s)

**Nhịp cao trào 2 — LẬT BÀI.**

**Bối cảnh & neo không gian:** Phòng họp nhỏ cạnh sảnh tiệc, bàn dài, rèm kéo kín; Bạch Trà ngồi đối diện ống kính, chiếc máy tính bảng công ty đặt giữa bàn.

**Ánh sáng & màu sắc:** Đèn trần trắng lạnh; ánh màn hình máy tính bảng xanh nhạt hắt lên mặt Bạch Trà.

**Shot & góc quay:**

**Shot 1 (6s · Cận tay):** Điện thoại của bạn sáng lên tin nhắn của Lâm Hạ: "Em về trước." Ngoài cửa, phóng viên gõ hỏi.

**Shot 2 (6s · Cận mặt):** Bạch Trà ngẩng lên — không còn nước mắt, không còn run. Cô đẩy chiếc máy tính bảng về phía bạn.

**Shot 3 (6s · Cận cảnh – màn hình):** Màn hình sáng lên biểu tượng vân tay; một thông báo trượt xuống nửa giây — "Tệp 21:46 · chờ vân tay quản trị" — rồi ngón tay Bạch Trà gạt nó đi.

**Shot 4 (5s · Cận tay & thoại POV):**

**TRẦN MINH (giọng POV, nghĩ thầm):** 21:46... Lúc cô ta ngã vào mình.

**Shot 5 (8s · Cận mặt & thoại):**

**BẠCH TRÀ:** Anh muốn kiểm tra sơ hở của em? Máy công ty, chỉ vân tay Chủ tịch mở được. Mở đi.

**Shot 6 (7s · Cận mặt & thoại):**

**BẠCH TRÀ:** Chị Hạ về rồi. Ngoài kia báo chí chờ xem anh bênh ai. Trong này, một ngón tay là hết nghi.

**[LỰA CHỌN 6 – 6 GIÂY]** *(nhịp 3 — TRẢ GIÁ: lựa chọn nào cũng mất một thứ)*

* **6A** · Không chạm vào máy; gửi đoạn quay đêm mưa cho ban kiểm soát và cho Lâm Hạ, gọi bảo vệ giữ Bạch Trà cùng chiếc máy: "Tôi không cần mở. Đoạn quay đêm qua, cộng cái tệp 21:46 trong máy cô, là đủ. Bảo vệ!" → `END_BINH_MINH_SAU_CON_MUA` *(mất: lễ ký đêm nay — phải hoãn để điều tra — và đêm của Lâm Hạ: cô tự về một mình trong chiếc váy ướt; cần cờ CÓ ĐOẠN QUAY ĐÊM MƯA: đi 1A hoặc 1C; locked: "Anh không giữ lại đoạn quay nào từ đêm mưa" / "You kept no footage from the rainy night")*

  *Phản ứng 6A (3 shot, ≈20s, trước khi vào kết):*

  **Shot 1 (7s · Cận tay – POV):** Bạn gửi đoạn quay cho ban kiểm soát, rồi gửi luôn cho Lâm Hạ — đoạn phim cho thấy đêm mưa anh không đón lấy Bạch Trà. Hai bảo vệ bước vào giữ tay cô; chiếc máy vào túi niêm phong, màn hình vẫn nháy biểu tượng vân tay.

  **Shot 2 (7s · Cận mặt & thoại):**

  **BẠCH TRÀ:** *(ngoái lại)* Anh giữ được chìa khóa rồi, Chủ tịch. Về nhà xem còn cửa nào mở không.

  **Shot 3 (6s · Cận tay – POV):** Điện thoại sáng lên tin trả lời của Lâm Hạ: "Anh đúng về cô ta. Em cần anh đúng về em cơ, Minh." Bạn bấm gọi lại.
* **6B** · Chạm vân tay mở máy tính bảng để tự kiểm tra: "Được. Để tôi xem cô giấu gì." → `END_VAN_CO_LAT_NGUOC` *(mất: tập đoàn)*
* **6C** · Đẩy máy trả Bạch Trà, quay ra sảnh ký cho kịp giờ: "Không có tay tôi, cái máy đó là cục gạch. Ký xong tôi xử lý cô." → `END_CHIEC_GHE_TRONG` *(mất: Lâm Hạ — anh chọn lễ ký, không đuổi theo vợ — và để Bạch Trà mang bản sao đi)*

### CÁC KẾT CỤC

#### END_BINH_MINH_SAU_CON_MUA · ENDING 1 – Bình Minh Sau Cơn Mưa *(True)*

*Cách đạt:* `S07_A` → chọn 5A (vào phòng nghỉ cần cờ LÂM HẠ VẪN TIN ANH: đi 2A hoặc 3A), hoặc `S07_C` → chọn 6A (cần cờ CÓ ĐOẠN QUAY ĐÊM MƯA: đi 1A hoặc 1C). Mỗi cờ là một mảnh bằng chứng nằm ở một chiếc điện thoại, và mỗi mảnh chỉ dùng được ở một phòng: ảnh 21:46 trong máy vợ (phòng nghỉ, vợ ngồi cạnh) / đoạn quay trong máy anh (phòng họp, trước mặt Bạch Trà). Twist lộ trọn: bằng chứng mốc 21:46 tới ban kiểm soát, Bạch Trà bị giữ trước khi kịp có vân tay; lễ ký sáp nhập hoãn, nhưng anh giữ được vợ và sự thật. Đường 5A: anh chọn vợ ngay lúc nước đổ, cái giá chỉ là lễ ký. Đường 6A: anh đi với Bạch Trà, vợ tự về trong chiếc váy ướt; chính đoạn quay anh lưu "phòng tin đồn" — cho thấy đêm mưa anh không đón lấy cô ta — là thứ kéo vợ quay lại; đêm ấy là cái giá, câu chốt "vẫn kịp" nhắc lại nó. *Gợi ý chơi lại:* cờ niềm tin ở 2A/3A rồi chọn 4A, hoặc cờ đoạn quay ở 1A/1C rồi chọn 4C và đừng chạm vào máy.

**Bối cảnh & Tạo hình:** Ban công đầy nắng sớm tại nhà vườn ngập cây xanh, trên bàn có hai ly cà phê và bản vẽ thiết kế mới. Trần Minh mặc sơ mi trắng xắn tay áo, thư thái; Lâm Hạ mặc đầm linen vàng nhạt, tóc buộc thấp, rạng rỡ.

**Shot 0 (7s · Cận tay, cùng đêm – thêm):** Màn hình điện thoại của bạn: một tệp mang mốc "21:46", dòng "Đã gửi — Ban kiểm soát"; ngón cái bạn — thứ Bạch Trà cần — vừa rời nút gửi, không chạm vào thứ gì khác.

**Shot 1 (6s · Wide / Slow Push-in):** Ánh nắng mai phủ đầy ban công xanh mát, máy tiến chậm lại bàn cà phê và bản vẽ; dưới bản vẽ là tờ báo sáng gập đôi, tít nhỏ "Sáp nhập tạm hoãn — thư ký bị bắt vì chép trộm dữ liệu".

**Shot 2 (6s · Medium Close-up – Lâm Hạ):** Lâm Hạ đẩy bản vẽ về phía bạn, nhìn thẳng vào ống kính mỉm cười ấm áp.

**Shot 3 (5s · Cận mặt & thoại, cùng trục Shot 2):**

**LÂM HẠ:** *(Giọng dịu dàng, rạng rỡ)* Bản thiết kế này em vẽ lại từ ý tưởng cũ của hai mình.

**Shot 4 (6s · Cận mặt & thoại, máy đẩy nhẹ):**

**LÂM HẠ:** Lần này, không còn ai chen vào giữa nữa. Mình cùng bắt đầu lại nhé?

**Shot 5 (6s · Cận mặt – dòng kết):**

**LÂM HẠ:** Cô ta cần anh nhìn sai chỗ. May mà anh vẫn kịp nhìn về em.

#### END_CHIEC_GHE_TRONG · ENDING 2 – Chiếc Ghế Trống *(Bittersweet)*

*Cách đạt:* chọn 4B ở `S06`, 5B ở `S07_A`, hoặc 6C ở `S07_C` (mở với mọi tổ hợp cờ). Trên mọi đường, đúng lúc vợ cần, anh đã chọn lễ ký và thể diện trước báo giới: thương vụ được ký, bản sao vẫn khóa vì không ai chạm vân tay, Lâm Hạ ra đi. *Gợi ý chơi lại:* giữ niềm tin của vợ (2A/3A) và chọn 4A, hoặc giữ đoạn quay đêm mưa (1A/1C) và ở phòng họp đừng chạm vào máy cô ta.

**Bối cảnh & Tạo hình:** Văn phòng Chủ tịch rộng lớn về đêm, kính nhìn xuống thành phố rực đèn; trên bàn có hồ sơ ký kết thành công, chiếc nhẫn cưới và tờ đơn ly hôn đã ký. Trần Minh mặc vest đen chỉnh tề nhưng cô độc; qua cảnh flashback ngắn, Lâm Hạ khoác áo măng tô be kéo vali bước qua sảnh sân bay lúc rạng sáng.

**Shot 0 (6s · Cận tay – Flashback, thêm):** Tay Lâm Hạ đặt chiếc nhẫn cưới lên tờ đơn ly hôn đã ký trên bàn Chủ tịch, rồi rút tay về.

**Shot 1 (7s · Wide / Slow Pull-back):** Máy lùi chậm từ chiếc nhẫn cưới và tờ đơn ly hôn trên bàn, thu khung cảnh rộng lớn nhưng trống trải của văn phòng.

**Shot 2 (7s · Medium Shot – Flashback Lâm Hạ):** Lâm Hạ bước đi khoan thai qua sảnh sân bay dưới ánh sáng ban mai, không ngoái lại.

**Shot 3 (6s · Toàn cảnh – sảnh sân bay, VO):** Bóng Lâm Hạ nhỏ dần cuối sảnh.

**LÂM HẠ (VOICEOVER):** Có những người không cần cãi vã để rời đi...

**Shot 4 (7s · Trung cảnh – POV, văn phòng, VO):** Chiếc ghế trống bên cạnh ghế Chủ tịch.

**LÂM HẠ (VOICEOVER):** chỉ là khi nhận ra mình không còn là lựa chọn đầu tiên, họ tự biết phải dừng lại ở đâu.

**Shot 5 (6s · Toàn cảnh – dòng kết):** Thành phố rực đèn sau lớp kính, văn phòng tắt dần từng ngọn đèn; ngọn cuối là màn hình laptop, góc dưới còn dòng nhỏ "Nhật ký: 1 bản sao — 21:46" rồi tắt.

**Lời dẫn (Dòng kết):** "Anh giữ được chiếc ghế Chủ tịch. Chỉ mất người từng ngồi cạnh nó."

#### END_VAN_CO_LAT_NGUOC · ENDING 3 – Ván Cờ Lật Ngược *(Bad)*

*Cách đạt:* chọn 5C ở `S07_A` hoặc 6B ở `S07_C` (mở với mọi tổ hợp cờ). Muốn tự tìm bằng chứng, anh chạm vân tay mở máy của Bạch Trà — chính là thứ cô cần để mở bản sao 21:46. Twist lộ theo cách tệ nhất: lựa chọn "cứng rắn" của anh là chiếc chìa khóa cuối cùng. *Gợi ý chơi lại:* giữ niềm tin của vợ (2A/3A) để có ảnh 21:46 ở phòng nghỉ, hoặc giữ đoạn quay đêm mưa (1A/1C) để ở phòng họp không cần chạm vào máy cô ta.

**Bối cảnh & Tạo hình:** Phòng họp trống trơn vào đêm muộn, màn hình tivi lớn đang phát bản tin biến động cổ phiếu và bê bối rò rỉ dữ liệu của tập đoàn. Trần Minh áo sơ mi xộc xệch, cà vạt nới lỏng, gương mặt bàng hoàng; Bạch Trà lột xác sang chảnh với tóc chải gọn, đầm ánh kim xẻ sâu, cầm ly rượu vang bước vào.

**Shot 0 (6s · Cận tay – POV, thêm):** Ngón cái của bạn rời màn hình máy tính bảng; dòng "Bản sao 21:46 — đã mở khóa" chạy thanh tải tới 100%.

**Shot 1 (7s · Pan – Medium Wide):** Máy lia từ màn hình tivi đang phát bản tin bê bối sang căn phòng họp trống trải.

**Shot 2 (6s · Close-up – Bạch Trà):** Bạch Trà dừng lại bên bàn họp, nhìn thẳng vào ống kính với nụ cười lạnh lùng.

**Shot 3 (7s · Cận mặt & thoại):**

**BẠCH TRÀ:** *(Giọng sắc lạnh)* Cảm ơn Chủ tịch đã dạy em cách nắm quyền. Tiếc là anh lại giao nhầm người giữ chìa khóa rồi.

**Shot 4 (6s · Cận mặt – dòng kết):**

**BẠCH TRÀ:** Em chưa bao giờ muốn anh, Chủ tịch. Em chỉ cần ngón tay anh.

---

### Ghi chú lệch chuẩn

**(a) Thay đổi so với bản gốc:**

* **Twist (thêm):** Bạch Trà không phải "trà xanh" muốn cướp chồng mà là kẻ chép dữ liệu sáp nhập; màn tán tỉnh, tin nhắn gửi Lâm Hạ và cú hất nước đều để Trần Minh nhìn sai chỗ. Bản sao 21:46 bị khóa vân tay Chủ tịch, nên cú hất nước là để anh nổi giận, tự đưa cô vào phòng họp và chạm vân tay. Twist đảo ngược niềm tin về Bạch Trà (muốn anh → chỉ cần ngón tay anh) và về lựa chọn người chơi vừa làm (4C "kiểm tra sơ hở" tưởng khôn → là cái bẫy). Lộ ở cảnh áp chót (`S07_A` qua lời Lâm Hạ, `S07_C` qua dòng chữ trên máy tính bảng) và trọn vẹn ở kết True; không thêm nhân vật.
* **Manh mối gài (công bằng):** hình ảnh — `S01` laptop mở bằng vân tay ngón cái, cắm khóa dữ liệu, đồng hồ 21:46, đèn khóa nháy dưới xấp tài liệu, máy tính bảng kẹp dưới tài liệu; `S02_A` đoạn camera lưu "phòng khi bị đồn"; `S02_B` ngón cái Trà miết lên ngón cái bạn, thông báo nhoáng ngoài vùng nét; `S02_C` Trà ấn vân tay hỏng lên máy tính bảng; `S03` điện thoại Lâm Hạ úp mặt; `S05_A/B` Bạch Trà nhìn bàn tay phải của bạn. Thoại nghe vô hại — `S01` (gốc) "Chị Hạ ở nhà chắc ngủ rồi" (thật ra cô vừa nhắn cho Lâm Hạ); `S02_A/B/C` "chìa khóa em vẫn giữ mà" (nói trên mọi đường); `S06` (gốc) "em không cố ý làm chị Hạ mất mặt trước truyền thông" (lái mắt sang báo giới).
* **Cao trào 3 nhịp ở 2 cảnh cuối:** `S06` bị dồn (nước, flash, báo giới) → `S07_A`/`S07_C` lật bài (bức ảnh 21:46 / máy tính bảng chờ vân tay) → LỰA CHỌN 5/6 trả giá, mỗi phương án ghi rõ mất gì (thương vụ / vợ / tập đoàn). Đường 4B đi thẳng từ bị dồn sang kết Bittersweet (bỏ nhịp lật bài, có chủ ý: chọn dỗ Bạch Trà thì không bao giờ thấy sự thật).
* Thêm 2 cờ: `nam_bang_chung` (1A, 1C; đọc 5A, 6A) và `ha_van_tin` (2A, 3A; đọc 4A, 5A). Cờ đến đúng từ cách Trần Minh đối xử với Bạch Trà (lựa chọn 1) và với Lâm Hạ (lựa chọn 2, gỡ lại ở 3).
* Thêm cảnh: `S02_A/B/C` (hệ quả riêng của 1A/1B/1C), `S04_A/B/C` (hệ quả riêng của 2A/2B/2C), `S05_A/B` (đến tiệc cùng nhau / riêng rẽ), `S07_A` phòng nghỉ, `S07_C` phòng họp. Thêm LỰA CHỌN 3 (gỡ lại niềm tin), LỰA CHỌN 5 và 6 (lựa chọn đau). LỰA CHỌN 3 của bản gốc nay là LỰA CHỌN 4 (mã 4A/4B/4C, nhãn giữ nguyên).
* Ánh xạ kết đổi: bản gốc 3A→E1, 3B→E2, 3C→E3. Nay 4B→E2 giữ nguyên; 4A và 4C đi qua cảnh lật bài rồi mới tới kết, để kết phụ thuộc vào cờ. Nhãn loại kết: Good→True, Sad/Bad→Bittersweet (giữ được thương vụ, mất vợ), Twist→Bad (bị lật ngược).
* Thêm `Shot 0` cho cả 3 kết (cầu nối cùng đêm / flashback nhẫn và đơn ly hôn / ngón cái mở khóa) và một dòng kết mới mỗi kết; thoại kết gốc giữ nguyên ngay trước dòng kết.
* Tạo hình Lâm Hạ "nhà thiết kế" suy từ sổ phác thảo và bản vẽ trong bản gốc.

**(b) Bảng cờ:**

| Cờ | Đặt ở | Đọc ở |
|---|---|---|
| `nam_bang_chung` CÓ ĐOẠN QUAY ĐÊM MƯA | 1A (`S02_A` lưu đoạn camera) · 1C (`S02_C` quay qua vách kính) | 6A (mở kết True ở phòng họp) |
| `ha_van_tin` LÂM HẠ VẪN TIN ANH | 2A (`S04_A`) · 3A (`S04_B`) | 4A (mở phòng nghỉ `S07_A` → 5A kết True) |

| Bằng chứng | Vợ tin | Kết đạt được |
|---|---|---|
| không | không | Chiếc Ghế Trống (4B, 6C) · Ván Cờ Lật Ngược (6B) |
| có | không | Bình Minh Sau Cơn Mưa (4C → 6A) · Chiếc Ghế Trống (4B, 6C) · Ván Cờ Lật Ngược (6B) |
| không | có | Bình Minh Sau Cơn Mưa (4A → 5A) · Chiếc Ghế Trống (4B, 5B, 6C) · Ván Cờ Lật Ngược (5C, 6B) |
| có | có | Bình Minh Sau Cơn Mưa (5A hoặc 6A) · Chiếc Ghế Trống (4B, 5B, 6C) · Ván Cờ Lật Ngược (5C, 6B) |

Luật ngầm của Bạch Trà (giữ mọi kết nhất quán): cô chỉ tung dữ liệu khi có được vân tay Chủ tịch (5C, 6B); nếu không ai chạm vào máy cô, bản sao vẫn khóa — bị thu giữ (Kết 1, qua 5A hoặc 6A) hoặc theo cô ra khỏi phòng nhưng vô dụng (Kết 2).

**(c) Phương án mở theo cờ:**

| Nút | Cờ | Mở |
|---|---|---|
| LỰA CHỌN 4 | vợ không tin | 4B, 4C |
| LỰA CHỌN 4 | vợ tin | 4A, 4B, 4C |
| LỰA CHỌN 5 (chỉ vào khi vợ tin) | mọi tổ hợp | 5A, 5B, 5C |
| LỰA CHỌN 6 | không có đoạn quay | 6B, 6C |
| LỰA CHỌN 6 | có đoạn quay | 6A, 6B, 6C |

Mọi tổ hợp cờ có ít nhất 2 phương án mở. LỰA CHỌN 1, 2, 3 không khóa.

**(d) Thời lượng theo đường (cộng số giây từng shot):** 7 cảnh trước kết + 1 kết, hoặc 8 cảnh qua `S07_A`/`S07_C` (đường 6A thêm 3 shot phản ứng ≈20s). Máy đếm lại ở vòng hoàn thiện cuối, trên 62 tổ hợp đường × cờ: ngắn nhất ≈ 239s (đi thẳng 4B → Kết 2), trung vị ≈ 274s, dài nhất ≈ 295s (qua `S07_C` → 6A → Kết 1). Mỗi cảnh 32–38s, 5–7 shot.

**Quy tắc shot ≤ 8s:** mọi shot trong file dài 4–8s (máy đếm: dài nhất 8s); không có ngoại lệ > 8s. Các shot gốc chứa cả hành động lẫn thoại được tách thành shot hành động + shot thoại nối đúng tư thế/cú máy (`S01` Shot 2→3, `S03` Shot 3→4, `S06` Shot 2→3). Hai câu thoại gốc dài hơn 8s được chia theo nhịp câu sang hai shot liên tiếp, giữ nguyên chữ và thứ tự: Lâm Hạ ở Kết 1 (Shot 3 + Shot 4), VO Lâm Hạ ở Kết 2 (Shot 3 + Shot 4, cắt ở dấu "...").

**Hậu kỳ:** 13 cảnh + 3 kết = 16 hậu kỳ (≤ 20).

**(e) Lựa chọn yếu nhất:** LỰA CHỌN 1 — 1A và 1C cùng đặt một cờ (đoạn quay), chỉ khác cảnh hệ quả và nội dung đoạn quay (camera lúc cô ngã vào và bị anh bảo về / vân tay hỏng qua vách kính); về sau cả hai mở cùng lối 6A. Đã giảm nhẹ ở vòng cuối: 1B nay có hậu quả riêng (đóng lối phòng họp, chỉ còn đường niềm tin), còn 1A/1C giữ cả hai lối tới kết True. LỰA CHỌN 1 không có lối gỡ cờ bằng chứng nếu đã chọn 1B (có chủ ý: ân cần với Bạch Trà thì không thấy cô ta làm gì).

**(f) Giữ nguyên văn:** toàn bộ thoại gốc (Bạch Trà ở `S01`, `S06`, Kết 3; Lâm Hạ ở `S03`, Kết 1, VO Kết 2), nhãn và câu phản ứng của 1A–1C, 2A–2C, nhãn và thoại của 3A–3C (nay 4A–4C), các shot gốc của S01/S02/S03 (nay `S01`/`S03`/`S06`) và của 3 kết, khối Tạo hình nhân vật & bối cảnh, mã kết cục.

**(g) Lỗ hổng của bản 1:1 và cách sửa:**

* Lựa chọn 1, 2 hội tụ không đổi gì → mỗi phương án có cảnh hệ quả riêng (`S02_A/B/C`, `S04_A/B/C`) và đặt/không đặt cờ; cờ đọc ở LỰA CHỌN 4, 5, 6.
* Chỉ 2A rủ vợ đi tiệc nhưng Lâm Hạ có mặt trên mọi đường → `S05_A` (đi cùng) / `S05_B` (cô tự đến "vì cổ đông"); `S06` mở bằng câu trung tính "đứng cạnh" đúng cho cả hai.
* Lâm Hạ biết về "thư ký mới" không có setup → tin nhắn lạ lúc 21:46 kèm ảnh tách trà (gài ở `S03` điện thoại úp, lộ ở `S04_A/B`, `S07_A`).
* "Hồ sơ ký kết thành công" → thương vụ sáp nhập được gài từ `S01`; Kết 2 chỉ đạt khi bản sao chưa bị mở. "Tờ đơn ly hôn" → thêm Shot 0 cho thấy Lâm Hạ đặt nhẫn lên đơn trước khi máy lùi. Sân bay giữ nguyên trong flashback.
* "Bê bối rò rỉ dữ liệu" và "chìa khóa" ở Kết 3 không rõ do đâu → khóa dữ liệu (`S01`), câu "chìa khóa em vẫn giữ mà" (`S02_*`), bản sao chờ vân tay (`S02_C`, `S07_C`), Shot 0 mở khóa.
* 3C dẫn thẳng tới việc Bạch Trà thắng mà không có lý do → `S07_C` cho thấy cơ chế: anh tự chạm vân tay.
* Lâm Hạ đứng giữa Bạch Trà và Trần Minh ở phòng nghỉ: `S07_A` cần cờ niềm tin nên lời cô ghép mốc 21:46 đúng trên mọi đường vào.

**Sửa logic và nâng twist (vòng kiểm tra):**

* `S02_A` Shot 1, `S02_C` Shot 1 + 3: giữ đúng đạo cụ — Bạch Trà trả/đặt xấp tài liệu nhưng giữ lại máy tính bảng (trước đó máy kẹp dưới tài liệu, sẽ bị để lại trên bàn Chủ tịch).
* `S04_A` Shot 2: "anh đã nói thật trước" → "anh rủ em đi cùng trước" — đúng cả đường 1B (2A nói "Anh đã giữ khoảng cách" là nói dối trên đường đó).
* `S04_B` Shot 2 thêm ảnh tách trà; 3A thêm câu phản ứng Lâm Hạ lật lại điện thoại đưa anh — cờ LÂM HẠ VẪN TIN ANH nay đúng định nghĩa ("cho anh xem tin nhắn") trên cả 2A và 3A, và ảnh `S07_A` Shot 3 có gốc trên mọi đường.
* `S07_A` Shot 5: "cái máy sau lưng anh" (sai không gian: laptop ở trước mặt; Lâm Hạ không thể biết ánh mắt Trà) → "Ảnh này không chụp anh đâu... Nó chụp cái khóa cạnh tay anh" — suy ra được từ chính tấm ảnh.
* Kết 1 Shot 0: "ảnh nhật ký/đoạn quay" (2 phiên bản theo đường) → "tệp 21:46 bạn lưu đêm qua", quay một lần; Shot 1 thêm tít báo "Sáp nhập tạm hoãn" để cái giá của 5A còn hiện trong kết đẹp.
* Kết 2 Shot 5: thêm dòng "Nhật ký: 1 bản sao — 21:46" trên laptop trước khi tắt — dấu vết twist trên mọi đường vào Kết 2 (kể cả 4B, đường chưa từng thấy sự thật).

* Còn lệch, không sửa: bản gốc ghi POV nhưng Kết 2, Kết 3 tả Trần Minh trong khung (giữ nguyên tạo hình gốc; Shot 0 mới quay POV). `S06` Shot 3 nhắc "thời gian đếm ngược" là thời gian chọn 6 giây, không phải đồng hồ QTE. `S06` Shot 4 "nối sang từng kết cục" nay nối sang kết hoặc cảnh lật bài.

**Nâng cấp vòng 2 (logic + hay hơn):**

* **Tách 6A/6C (điểm yếu 1, 4):** thêm kết thứ 4 `END_NGUOI_GIU_CHIA_KHOA` · Người Giữ Chìa Khóa *(Bittersweet)*, dùng lại bối cảnh penthouse (không thêm địa điểm). 6A (có đoạn quay) → bắt Bạch Trà, tập đoàn an toàn, lễ ký hoãn, vali đứng ở cửa: thắng ván cờ, hôn nhân treo. 6C đổi nội dung từ "chạy theo vợ — vẫn mất vợ" (vô lý: chọn vợ mà vẫn bị phạt như bỏ vợ) thành "đẩy máy trả Trà, ra ký cho kịp" → Chiếc Ghế Trống. Nay Kết 2 có một nghĩa duy nhất trên cả 3 lối vào (4B, 5B, 6C): chọn lễ ký và thể diện thay vì vợ.
* **Công bằng (điểm yếu 3):** người có cả hai cờ nhưng chọn 4C không còn bị xử ly hôn: 6A cho Kết 4 (mất lễ ký + đêm của vợ, giữ được tập đoàn, vợ chưa đi). Bậc thang hậu quả: Kết 1 (mất lễ ký) < Kết 4 (mất lễ ký + niềm tin bị treo) < Kết 2 (mất vợ) < Kết 3 (mất tất cả). Kết 4 đúng với cả hai trạng thái cờ niềm tin (vali "chưa xách đi, cũng chưa cất").
* **Che twist (điểm yếu 2):** bỏ mọi chữ "bản sao" trước nhịp lật bài: `S01` bỏ dòng "Bản sao chỉ mở bằng vân tay Chủ tịch" → thay bằng cảm biến vân tay ngón cái + mắt camera góc trần; `S02_A` bỏ thông báo "1 bản sao — 21:46" và câu "Mình chưa sao chép gì cả" → Trần Minh lưu đoạn camera 21:45–21:47 "phòng khi bị đồn" (người chơi đọc là bằng chứng chống tin đồn ngoại tình); `S02_C` bỏ dòng "Bản sao 21:46 — đã lưu, chờ xác thực" → qua vách kính Trà ấn ngón cái lên máy tính bảng, chớp đỏ hai lần (người chơi đọc là cô run vì bị bắt bài). `S02_B` thêm ngón cái Trà miết lên ngón cái bạn (đọc là tán tỉnh). Cờ đổi nhãn `ĐÃ NẮM BẰNG CHỨNG VỀ BẠCH TRÀ` → `CÓ ĐOẠN QUAY ĐÊM MƯA` (id `nam_bang_chung` giữ nguyên) và gợi ý khóa → "Anh không giữ lại đoạn quay nào từ đêm mưa" để nhãn khóa không lộ twist.
* **Manh mối công bằng trên mọi đường chính:** (1) `S01` đồng hồ 21:46 + đèn khóa nháy dưới xấp tài liệu + ngón cái trên cảm biến; (2) `S02_*` "chìa khóa em vẫn giữ mà"; (3) `S05_A/B` Trà nhìn bàn tay phải của bạn; (4) `S06` lời thì thầm mới "Anh giận em đi, Chủ tịch. Giận thật to vào." (đọc như trà xanh muốn gây chuyện; thật ra cần anh nổi giận kéo cô vào phòng họp). Thêm (5) bức ảnh tách trà 21:46 trên đường 2A/2B.
* **Lật bài rõ, đảo niềm tin:** `S07_C` máy tính bảng lộ thông báo nửa giây "Tệp 21:46 · chờ vân tay quản trị" rồi Trà gạt đi (sửa lỗi logic cũ: Trà không thể tự cho anh xem dòng "Bản sao 21:46" nếu đang dụ anh chạm vân tay) + giọng POV "21:46... Lúc cô ta ngã vào mình." `S07_A` sửa lỗi Lâm Hạ trích câu "chị Hạ ngủ rồi" mà cô không thể nghe → "Em vẽ nhà mười năm rồi. Bản vẽ nào cũng có một tâm điểm." / "Cô ta không cần anh nhìn cô ta. Cô ta cần anh nhìn sai chỗ." (gộp 2 shot điện thoại thành 1 để giữ ≈38s).
* **Dấu vết twist ở mọi kết:** Kết 1 tít báo "thư ký bị bắt vì chép trộm dữ liệu"; Kết 2 dòng nhật ký "1 bản sao — 21:46" trên laptop; Kết 3 thanh mở khóa + "Em chỉ cần ngón tay anh"; Kết 4 máy tính bảng niêm phong vẫn nháy biểu tượng vân tay.
* **Câu chốt mới:** Kết 1 "Cô ta cần anh nhìn sai chỗ. May mà anh đã nhìn em." (gọi lại `S07_A`); Kết 4 Bạch Trà "Anh giữ được chìa khóa rồi, Chủ tịch. Về nhà xem còn cửa nào mở không." + Lâm Hạ "Em cần anh đúng về em cơ, Minh." + lời dẫn vali; `S07_C` Bạch Trà "Trong này, một ngón tay là hết nghi."; 6C "Không có tay tôi, cái máy đó là cục gạch." Thoại gốc 1:1 không đổi chữ nào.
* **Cao trào 3 nhịp:** `S06` bị dồn (nước + flash + lời thì thầm) → `S07_A`/`S07_C` lật bài → LỰA CHỌN 5/6 trả giá, mỗi phương án mất một thứ: 5A lễ ký · 5B Lâm Hạ · 5C tập đoàn · 6A lễ ký + đêm của vợ · 6B tập đoàn · 6C Lâm Hạ + để Trà mang bản sao đi.

| Mã / kết | Trước vòng 2 | Sau vòng 2 |
|---|---|---|
| 6A | Đặt bằng chứng 21:46, gọi bảo vệ → Chiếc Ghế Trống | Đặt đoạn quay đêm mưa, gọi bảo vệ → **Người Giữ Chìa Khóa (mới, ENDING 4)** |
| 6C | Bỏ mặc Trà, chạy theo vợ → Chiếc Ghế Trống | Đẩy máy trả Trà, ra ký cho kịp → Chiếc Ghế Trống |
| 5A | Ghép hai mốc 21:46, công bố → Bình Minh | Ghép đoạn quay đêm mưa với ảnh 21:46 → Bình Minh (đích không đổi) |
| Cờ `nam_bang_chung` | ĐÃ NẮM BẰNG CHỨNG VỀ BẠCH TRÀ | CÓ ĐOẠN QUAY ĐÊM MƯA (vẫn đặt 1A/1C, đọc 5A/6A) |
| Các mã khác, id kết cũ | — | không đổi |

* **Mô phỏng bằng code (vòng 2):** 60 đường × tổ hợp cờ; mọi nút có khóa luôn còn ≥ 2 phương án mở (LỰA CHỌN 4: 2–3, LỰA CHỌN 5: 2–3, LỰA CHỌN 6: 2–3); cả 4 kết đạt được; Kết 1 chỉ khi đủ 2 cờ, Kết 4 chỉ khi có cờ đoạn quay. Shot dài nhất 8s; 17 hậu kỳ.

**Rút gọn 3 kết (theo yêu cầu):** *(thay thế các nhắc tới Kết 4 trong mục vòng 2 ở trên)*

* **Bỏ `END_NGUOI_GIU_CHIA_KHOA` (Kết 4, do agent thêm ở vòng 2);** giữ đúng 3 kết gốc của tác giả, mỗi kết một cảm giác: `END_BINH_MINH_SAU_CON_MUA` *(True)* · `END_CHIEC_GHE_TRONG` *(Bittersweet)* · `END_VAN_CO_LAT_NGUOC` *(Bad)*. Bỏ luôn bối cảnh penthouse rạng sáng của Kết 4.
* **6A đổi đích, không trùng nghĩa với 6C:** 6A nay → Kết 1 *(True)*, cần **cả hai cờ** (giống 5A): đoạn quay đêm mưa chỉ thành bằng chứng khi ghép với ảnh 21:46 trong máy Lâm Hạ, mà cô chỉ gửi nếu còn tin anh. Cùng một cơ chế với 5A nên luật "True cần cả hai cờ" giữ nguyên; 6C vẫn → Kết 2 (chọn lễ ký), 6B → Kết 3. Hai đường vào Kết 1 đi qua hai nhịp khác nhau trước khi hội tụ: 5A (phòng nghỉ, vợ ngồi cạnh) / 6A (phòng họp, nhắn vợ xin ảnh, bảo vệ giữ Bạch Trà).
* **Dồn nội dung hay nhất của Kết 4:** câu Bạch Trà "Anh giữ được chìa khóa rồi, Chủ tịch. Về nhà xem còn cửa nào mở không.", hình máy tính bảng niêm phong vẫn nháy vân tay, và câu Lâm Hạ "Anh đúng về cô ta. Em cần anh đúng về em cơ, Minh." (nay là tin nhắn kèm ảnh) → dòng phản ứng dưới 6A ở `S07_C`. Lời dẫn vali bị bỏ.
* **Giá công bằng giữ nguyên:** người có cả hai cờ chọn 4C không bị buộc vào ly hôn (6A vẫn tới True), nhưng trả giá: lễ ký hoãn và đêm Lâm Hạ tự về trong chiếc váy ướt. Kết 1 sửa cho đúng cả hai đường: Shot 0 thành màn hình điện thoại ghép đoạn quay + ảnh 21:46 (bỏ bàn trang điểm và tay Lâm Hạ — chỉ có ở 5A); câu chốt "May mà anh đã nhìn em" → "May mà anh vẫn kịp nhìn về em" (đúng cả khi anh quay về phía vợ muộn ở 6A). Gợi ý chơi lại Kết 3 nay nhắc cả hai cờ.
* **Không đổi:** che twist (`S01`, `S02_*`, nhãn khóa không lộ "bản sao"), 5 manh mối, cao trào 3 nhịp, mọi thoại 1:1, id cảnh và kết gốc, mã lựa chọn. Thẻ tập (Cờ, Kết cục, Bối cảnh chính), sơ đồ, bảng cờ (b), bảng (c), thời lượng (d), Hậu kỳ, (e) đã cập nhật.
* **Mô phỏng bằng code (sau rút gọn):** 56 đường × tổ hợp cờ; mọi nút có khóa còn ≥ 2 phương án mở (LỰA CHỌN 4: 2–3, 5: 2–3, 6: 2–3); cả 3 kết đạt được; Kết 1 chỉ khi đủ 2 cờ. Shot dài nhất 8s; 13 cảnh + 3 kết = 16 hậu kỳ; checker: 22 nodes, 30 edges, 3 endings, 0 lỗi.

**Hoàn thiện lần cuối:** *(thay thế mọi mô tả "Kết 1 cần cả hai cờ" / "5A, 6A đọc cả hai cờ" ở các mục cũ phía trên; id cảnh, id kết, mã lựa chọn, số cảnh, cạnh sơ đồ không đổi)*

* **Mỗi cờ một mình đổi kết (sửa điểm yếu "cờ đoạn quay một mình không đổi kết nào"):** bằng chứng tách thành hai mảnh ở hai chiếc điện thoại, mỗi mảnh dùng ở một phòng. `S07_A` (vào bằng 4A, cần LÂM HẠ VẪN TIN ANH): 5A bỏ khóa cờ đoạn quay — ảnh 21:46 của vợ (chụp từ đúng bàn Chủ tịch, giờ đó chỉ Bạch Trà ở đó) + thu máy tính bảng là đủ cho ban kiểm soát. `S07_C` (vào bằng 4C, mọi tổ hợp): 6A bỏ khóa cờ niềm tin — đoạn quay đêm mưa + tệp "21:46 · chờ vân tay" vừa lộ trên máy cô là đủ, không cần ảnh của vợ. Nhãn khóa 6A đổi về "Anh không giữ lại đoạn quay nào từ đêm mưa" (bỏ nhãn kép).
* **Đoạn quay trả công hai lần (nâng twist):** 6A gửi đoạn quay cho cả Lâm Hạ — thứ anh lưu "phòng tin đồn" đúng là xóa được nghi ngờ ngoại tình (cho thấy đêm mưa anh không đón lấy Bạch Trà), nên kết True đúng cả khi vợ chưa tin (đường 2C/3B → 4C → 6A). Câu tin nhắn của Lâm Hạ giữ nguyên, nay là trả lời đoạn quay chứ không kèm ảnh.
* **4A vs 4C (điểm yếu "cả hai tới True khi đủ cờ"):** nay là hai cách thắng khác nhau, không còn cùng một cơ chế: 4A dùng mảnh của vợ, giá chỉ là lễ ký; 4C dùng mảnh của anh, giá thêm đêm của Lâm Hạ trong chiếc váy ướt. Người có cả hai cờ chọn đường nào cũng tới True nhưng trả giá khác nhau (giữ — đây là lựa chọn thật, không phải trùng nghĩa).
* **Phản ứng 6A > 8s (sửa):** khối ngoặc đơn dài dưới 6A tách thành "Phản ứng 6A" 3 shot (7s/7s/6s): gửi đoạn quay + bảo vệ niêm phong máy · Bạch Trà ngoái lại · tin trả lời của Lâm Hạ.
* **Kết 1 đúng cho mọi đường vào:** "Cách đạt" viết lại theo hai mảnh bằng chứng; Shot 0 bỏ "đoạn quay ghép ảnh vợ" (sai trên đường chỉ có một mảnh) → tệp mốc "21:46", dòng "Đã gửi — Ban kiểm soát", ngón cái chỉ chạm nút gửi. 5A đổi thoại thành "Gửi ảnh đó cho anh. Hoãn lễ ký, thu máy của cô ta." để ngón cái gửi ở Shot 0 đúng cả đường 5A.
* **Gợi ý chơi lại** Kết 1, 2, 3 và thẻ tập (Cờ, Cờ là gì?, Kết cục), sơ đồ (nhãn 5A, 6A), bảng (b), (c), (d), (e) cập nhật.
* **1A vs 1C (còn yếu, có chủ ý):** vẫn cùng một cờ; khác cảnh hệ quả và nội dung đoạn quay. Nay 1B có hậu quả hạ nguồn rõ (đóng lối phòng họp), nên LỰA CHỌN 1 không còn chỉ là "có/không cờ" vô hình.
* **Mô phỏng bằng code (`enum89.py`):** 62 đường × tổ hợp cờ; không nút treo, không cụt; mọi nút có khóa ≥ 2 phương án mở (LỰA CHỌN 4: 2–3, 5: 3, 6: 2–3); kết đạt theo tổ hợp cờ — không cờ: Kết 2, 3 · chỉ đoạn quay: Kết 1 (qua 6A), 2, 3 · chỉ niềm tin: Kết 1 (qua 5A), 2, 3 · cả hai: cả 3; số đường tới Kết 1/2/3 = 14/30/18. Mọi lựa chọn 1–3 đổi tập kết đạt được hoặc cờ. Shot dài nhất 8s (88 shot); 13 cảnh + 3 kết = 16; checker: 22 nodes, 30 edges, 3 endings, 0 lỗi.

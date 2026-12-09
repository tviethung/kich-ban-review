# KỊCH BẢN PHÂN NHÁNH — BẢN GIAO HƯỞNG SAU CƠN MƯA

> Chuyển 1:1 từ `C:\\Users\\Administrator\\phanh.kich ban fmv\\Bản giao hưởng sau cơn mưa.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: BẢN GIAO HƯỞNG SAU CƠN MƯA (FMV GAME)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật Việt (Trần Minh, Lâm Hạ, Bạch Trà) |
| Thể loại · cơ chế | Tâm lý, Đô thị, Ngôn tình, Đấu trí, Tương tác lựa chọn · Góc quay chủ đạo POV (góc nhìn thứ nhất của Trần Minh; diễn viên đối diện nhìn thẳng vào ống kính/người chơi); 3 cảnh chính + 3 kết cục, mỗi cảnh gồm 3 lựa chọn tương tác và 3–4 shot quay liền mạch |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Văn phòng Chủ tịch — 21:45, đêm mưa (S01) · B: Căn hộ penthouse — 23:10, tổ ấm (S02) · C: Sảnh tiệc khách sạn — 20:15, cao trào (S03) |
| Nhân vật | `tran_minh` Trần Minh (POV, 32t, Chủ tịch; tóc Side-part hoặc Textured Crop, râu ria nhẵn nhụi, suit xanh navy/sơ mi trắng) · `lam_ha` Lâm Hạ (30t, người vợ; tóc dài ngang lưng hoặc lỡ vai uốn sóng lơi, trang điểm tông nude/cam đào, đầm lụa hoặc cardigan kem/be) · `bach_tra` Bạch Trà (24t, thư ký / "Trà xanh"; tóc dài đen hoặc nâu hạt dẻ buông xõa, sơ mi voan trắng, chân váy chữ A sáng màu) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_BINH_MINH_SAU_CON_MUA` (Good Ending) · `END_CHIEC_GHE_TRONG` (Sad / Bad Ending) · `END_VAN_CO_LAT_NGUOC` (Twist Ending) — bản gốc ghi rõ lựa chọn 3A/3B/3C dẫn tới ENDING 1/2/3 |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Văn phòng Chủ tịch, 21:45 đêm mưa"] --> C1{"LỰA CHỌN 1: 5 GIÂY"}
    C1 -->|"1A · Dứt khoát giữ khoảng cách"| S02["S02 · Căn hộ penthouse, 23:10 tổ ấm"]
    C1 -->|"1B · Đỡ lấy và hỏi han ân cần"| S02
    C1 -->|"1C · Im lặng quan sát lạnh lùng"| S02
    S02 --> C2{"LỰA CHỌN 2: 6 GIÂY"}
    C2 -->|"2A · Thành thật & trân trọng"| S03["S03 · Sảnh tiệc khách sạn, 20:15 cao trào"]
    C2 -->|"2B · Né tránh / Bao biện"| S03
    C2 -->|"2C · Khó chịu, gắt gỏng"| S03
    S03 --> C3{"LỰA CHỌN 3: 6 GIÂY"}
    C3 -->|"3A · Cởi áo vest choàng cho vợ, dắt vợ vào phòng nghỉ"| E_1(["ENDING 1 · Bình Minh Sau Cơn Mưa"])
    C3 -->|"3B · Ở lại dỗ dành Bạch Trà để tránh ồn ào trước báo giới"| E_2(["ENDING 2 · Chiếc Ghế Trống"])
    C3 -->|"3C · Lạnh mặt đưa Bạch Trà vào thế bị động, kiểm tra sơ hở"| E_3(["ENDING 3 · Ván Cờ Lật Ngược"])
```

### Mở đầu / Tóm tắt

(bản gốc chưa ghi phần tóm tắt; bản gốc chỉ có tiêu đề, thể loại, góc quay và cấu trúc, đã chép ở thẻ tập và mục dưới)

**Góc quay chủ đạo:** POV (Góc nhìn thứ nhất của nhân vật Trần Minh – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Cấu trúc:** 3 Cảnh chính + 3 Kết cục (Mỗi cảnh gồm 3 lựa chọn tương tác và 3–4 shot quay liền mạch)

### Tuyến nhân vật

Góc quay chủ đạo: POV (Góc nhìn thứ nhất của nhân vật Trần Minh – diễn viên đối diện nhìn thẳng vào ống kính/người chơi)

**Tạo hình nhân vật & bối cảnh**

* **Trần Minh (POV – 32t – Chủ tịch):** Tóc cắt gọn gàng kiểu Side-part hoặc Textured Crop, râu ria nhẵn nhụi, vóc dáng cân đối. Mặc suit xanh navy/sơ mi trắng khi đi làm; áo thun trơn cổ tròn hoặc sơ mi linen mở khuy trên khi ở nhà.
* **Lâm Hạ (30t – Người vợ):** Tóc dài ngang lưng hoặc lỡ vai uốn sóng lơi nhẹ nhàng, mái bay tự nhiên, trang điểm tông nude/cam đào trong trẻo. Mặc đầm lụa hoặc cardigan dáng rộng màu kem/be khi ở nhà; đầm cocktail trắng tối giản khi dự tiệc; đầm linen vàng nhạt ở kết cục đẹp.
* **Bạch Trà (24t – Thư ký / "Trà xanh"):** Tóc dài đen hoặc nâu hạt dẻ buông xõa, mái thưa nhẹ, trang điểm tự nhiên, vẻ ngoài mong manh ngây thơ nhưng ánh mắt đôi lúc thoáng sắc lạnh. Mặc sơ mi voan trắng mềm, chân váy chữ A sáng màu khi đi làm; đầm sáng màu khéo khoe đường nét khi dự tiệc.

### S01 · Văn phòng Chủ tịch — 21:45 (ĐÊM MƯA) (bản gốc chưa ghi thời lượng)

**Bối cảnh:** Văn phòng lớn, cửa kính cao sát trần nhìn ra thành phố mưa tầm tã, ánh đèn bàn vàng ấm, xung quanh hơi tối, bàn làm việc ngổn ngang hồ sơ. Tiếng mưa gõ kính rì rào hòa cùng nhạc nền trầm nhẹ.

**Shot & góc quay:**

**Shot 1 (Wide / Slow Push-in):** Máy ngang tầm mắt đẩy chậm từ cửa văn phòng lướt qua bàn làm việc đầy tài liệu, dừng lại trước ghế Chủ tịch.

**Shot 2 (Medium Shot – POV):** Bạch Trà bước lại gần bàn, đặt tách trà hoa cúc nóng xuống, vô tình chạm nhẹ mu bàn tay vào tay bạn rồi cúi xuống nhặt xấp tài liệu rơi, nghiêng người loạng choạng về phía bạn.

**BẠCH TRÀ:** *(Giọng nhỏ nhẹ, hơi run)* Chủ tịch, anh làm việc muộn quá rồi... Sàn trơn nên em bị trượt chân. Chị Hạ ở nhà chắc ngủ rồi, anh đừng tự làm khó mình nữa.

**Shot 3 (Medium Close-up / Slow Push-in):** Máy đẩy chậm tới gần khi Bạch Trà ngước nhìn lên đầy mong manh, tay bám nhẹ mép bàn và nghiêng thêm về phía khung hình.

**Shot 4 (Close-up – Bạch Trà):** Cận mặt giữ biểu cảm tủi thân/dò xét trong 1.5 giây trước khi hiện lựa chọn, sau đó nối thẳng sang phản ứng tương ứng.

**[LỰA CHỌN 1 – 5 GIÂY]**

* **1A** · Dứt khoát giữ khoảng cách: "Bạch Trà, đây là văn phòng, chú ý tác phong. Đưa tài liệu rồi cô về đi."
  (Bạch Trà hơi sượng lại, hạ mắt giả vờ tủi thân rồi gật đầu bước ra; trước khi đóng cửa, cô liếc nhìn lại đầy ẩn ý -> Chuyển cảnh)
* **1B** · Đỡ lấy và hỏi han ân cần: "Cô có sao không? Đưa tay đây anh xem."
  (Bạch Trà mỉm cười nhẹ đầy đắc ý khi cúi mặt, ngước lên cảm kích rồi vô tình quệt vạt áo lên tay áo vest của bạn -> Chuyển cảnh)
* **1C** · Im lặng quan sát lạnh lùng: (Không nói gì, chỉ nhìn cô ta chằm chằm)
  (Bạch Trà chột dạ, vội đứng thẳng dậy, lúng túng đặt tài liệu lên bàn rồi xin phép ra ngoài -> Chuyển cảnh)

→ S02.

### S02 · Căn hộ penthouse — 23:10 (TỔ ẤM) (bản gốc chưa ghi thời lượng)

**Bối cảnh:** Phòng khách căn hộ cao cấp, ánh đèn vàng dịu ấm áp, trên bàn trà có bát canh dưỡng sinh nóng và quyển sổ phác thảo thiết kế. Tiếng mưa ngoài cửa sổ nhỏ dần.

**Shot & góc quay:**

**Shot 1 (Medium Shot – POV):** Máy tĩnh ở vị trí ngồi trên sofa; Lâm Hạ bưng ly nước ấm từ bếp bước ra, mỉm cười nhẹ, ánh mắt dịu dàng nhưng tinh ý lướt qua trang phục của bạn.

**Shot 2 (Medium Close-up / Slow Push-in):** Máy đẩy chậm nhẹ nhàng khi Lâm Hạ bước tới gần, ngồi xuống hoặc đứng đối diện nhìn thẳng vào ống kính.

**LÂM HẠ:** *(Giọng trầm ấm, ánh mắt sắc sảo)* Anh về rồi à? Em hâm canh cho anh. Dạo này anh hay về muộn, thư ký mới chăm sóc anh chu đáo lắm phải không?

**Shot 3 (Close-up – Lâm Hạ):** Cận mặt giữ khung hình ổn định vài giây chờ lựa chọn, rồi cắt sang phản ứng tương ứng trước khi cả hai chuẩn bị cho tiệc cổ đông ngày hôm sau.

**[LỰA CHỌN 2 – 6 GIÂY]**

* **2A** · Thành thật & trân trọng: "Em đừng lo. Anh đã giữ khoảng cách, mai tiệc cổ đông em đi cùng anh nhé."
  (Lâm Hạ khẽ mỉm cười dịu dàng, gật đầu đồng ý đi cùng -> Chuyển cảnh)
* **2B** · Né tránh / Bao biện: "Công việc thôi mà, em đừng nghĩ nhiều quá."
  (Lâm Hạ khựng lại một nhịp, ánh mắt trầm xuống nhẹ nhàng rồi gật đầu im lặng -> Chuyển cảnh)
* **2C** · Khó chịu, gắt gỏng: "Em dạo này nhạy cảm quá đấy, anh đi làm vì công ty chứ có đi chơi đâu."
  (Lâm Hạ giữ vẻ bình thản đến lạnh lùng, ánh mắt thoáng thất vọng rồi quay đi -> Chuyển cảnh)

→ S03.

### S03 · Sảnh tiệc khách sạn — 20:15 (CAO TRÀO) (bản gốc chưa ghi thời lượng)

**Bối cảnh:** Sảnh tiệc sang trọng, đèn vàng pha xanh tím, tiếng nhạc nhẹ, khách mời nâng ly và các phóng viên kinh tế đứng ở góc xa.

**Shot & góc quay:**

**Shot 1 (Wide / Tracking):** Máy di chuyển nhẹ theo nhịp sảnh tiệc, lấy khung cảnh bạn đang đứng cạnh Lâm Hạ giữa đám đông khách mời.

**Shot 2 (Pan – Medium Wide):** Máy lia ngang khi Bạch Trà bưng ly nước tiến tới, đột ngột hất nhẹ cổ tay làm nước bắn lên váy Lâm Hạ ngay lúc đèn flash máy ảnh nhấp nháy.

**BẠCH TRÀ:** *(Hoảng hốt)* Chị Hạ, em xin lỗi, em vấp chân... Chủ tịch, em không cố ý làm chị Hạ mất mặt trước truyền thông đâu!

**Shot 3 (Medium Close-up / Dynamic Push):** Máy đẩy nhanh hơn một nhịp về phía Bạch Trà và Lâm Hạ khi ánh đèn flash rọi thẳng, đẩy cao trào trước thời gian đếm ngược.

**Shot 4 (Cut on Action):** Cắt ngay khoảnh khắc hành động theo lựa chọn của người chơi để nối mượt sang từng kết cục.

**[LỰA CHỌN 3 – 6 GIÂY]**

* **3A** · Cởi áo vest choàng cho vợ, dắt vợ vào phòng nghỉ: "Lâm Hạ, đi với anh." -> ENDING 1
* **3B** · Ở lại dỗ dành Bạch Trà để tránh ồn ào trước báo giới: "Cô bình tĩnh lại đi, để tôi xử lý." -> ENDING 2
* **3C** · Lạnh mặt đưa Bạch Trà vào thế bị động, kiểm tra sơ hở: "Cô làm hỏng việc rồi, vào phòng họp nói chuyện ngay." -> ENDING 3

### CÁC KẾT CỤC

#### END_BINH_MINH_SAU_CON_MUA · ENDING 1 – Bình Minh Sau Cơn Mưa *(loại: Good Ending)*

*Điều kiện:* lựa chọn 3A (bản gốc: "-> ENDING 1").

**Bối cảnh & Tạo hình:** Ban công đầy nắng sớm tại nhà vườn ngập cây xanh, trên bàn có hai ly cà phê và bản vẽ thiết kế mới. Trần Minh mặc sơ mi trắng xắn tay áo, thư thái; Lâm Hạ mặc đầm linen vàng nhạt, tóc buộc thấp, rạng rỡ.

**Shot 1 (Wide / Slow Push-in):** Ánh nắng mai phủ đầy ban công xanh mát, máy tiến chậm lại bàn cà phê và bản vẽ.

**Shot 2 (Medium Close-up – Lâm Hạ):** Lâm Hạ đẩy bản vẽ về phía bạn, nhìn thẳng vào ống kính mỉm cười ấm áp.

**LÂM HẠ:** *(Giọng dịu dàng, rạng rỡ)* Bản thiết kế này em vẽ lại từ ý tưởng cũ của hai mình. Lần này, không còn ai chen vào giữa nữa. Mình cùng bắt đầu lại nhé?

#### END_CHIEC_GHE_TRONG · ENDING 2 – Chiếc Ghế Trống *(loại: Sad / Bad Ending)*

*Điều kiện:* lựa chọn 3B (bản gốc: "-> ENDING 2").

**Bối cảnh & Tạo hình:** Văn phòng Chủ tịch rộng lớn về đêm, kính nhìn xuống thành phố rực đèn; trên bàn có hồ sơ ký kết thành công, chiếc nhẫn cưới và tờ đơn ly hôn đã ký. Trần Minh mặc vest đen chỉnh tề nhưng cô độc; qua cảnh flashback ngắn, Lâm Hạ khoác áo măng tô be kéo vali bước qua sảnh sân bay lúc rạng sáng.

**Shot 1 (Wide / Slow Pull-back):** Máy lùi chậm từ chiếc nhẫn cưới và tờ đơn ly hôn trên bàn, thu khung cảnh rộng lớn nhưng trống trải của văn phòng.

**Shot 2 (Medium Shot – Flashback Lâm Hạ):** Lâm Hạ bước đi khoan thai qua sảnh sân bay dưới ánh sáng ban mai, không ngoái lại.

**LÂM HẠ (VOICEOVER):** Có những người không cần cãi vã để rời đi... chỉ là khi nhận ra mình không còn là lựa chọn đầu tiên, họ tự biết phải dừng lại ở đâu.

#### END_VAN_CO_LAT_NGUOC · ENDING 3 – Ván Cờ Lật Ngược *(loại: Twist Ending)*

*Điều kiện:* lựa chọn 3C (bản gốc: "-> ENDING 3").

**Bối cảnh & Tạo hình:** Phòng họp trống trơn vào đêm muộn, màn hình tivi lớn đang phát bản tin biến động cổ phiếu và bê bối rò rỉ dữ liệu của tập đoàn. Trần Minh áo sơ mi xộc xệch, cà vạt nới lỏng, gương mặt bàng hoàng; Bạch Trà lột xác sang chảnh với tóc chải gọn, đầm ánh kim xẻ sâu, cầm ly rượu vang bước vào.

**Shot 1 (Pan – Medium Wide):** Máy lia từ màn hình tivi đang phát bản tin bê bối sang căn phòng họp trống trải.

**Shot 2 (Close-up – Bạch Trà):** Bạch Trà dừng lại bên bàn họp, nhìn thẳng vào ống kính với nụ cười lạnh lùng.

**BẠCH TRÀ:** *(Giọng sắc lạnh)* Cảm ơn Chủ tịch đã dạy em cách nắm quyền. Tiếc là anh lại giao nhầm người giữ chìa khóa rồi.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Lựa chọn 1 và 2 hội tụ và không đổi gì:** 1A/1B/1C → `S02`, 2A/2B/2C → `S03`; cảnh sau dùng một bản thoại/shot duy nhất, không có cờ, nên các lựa chọn 1 và 2 chỉ đổi phản ứng ngay tại chỗ (câu phản ứng dưới mỗi lựa chọn), chưa có hậu quả về sau.
* **Lựa chọn 3 có ánh xạ rõ:** bản gốc ghi `-> ENDING 1/2/3` cho 3A/3B/3C nên sơ đồ vẽ đúng như vậy, không dùng nút kiểm tra xám. Không có điểm chơi lại.
* **Mã kết cục là mã phục hồi:** bản gốc chỉ ghi "ENDING 1/2/3" kèm tên; các id `END_BINH_MINH_SAU_CON_MUA` / `END_CHIEC_GHE_TRONG` / `END_VAN_CO_LAT_NGUOC` và tên hiển thị dạng Title Case là phục hồi từ tên in hoa của bản gốc.
* **Hậu quả lựa chọn 2 chưa được dùng:** chỉ 2A có câu "mai tiệc cổ đông em đi cùng anh nhé", nhưng ở `S03` Lâm Hạ có mặt cạnh Trần Minh trên mọi đường (kể cả 2B/2C, nơi cô im lặng hoặc quay đi).
* **Chi tiết xuất hiện không có setup:** ở `S02` Lâm Hạ đã nói về "thư ký mới" mà `S01` không cho thấy ai báo cho cô; `END_CHIEC_GHE_TRONG` nhắc "hồ sơ ký kết thành công", "tờ đơn ly hôn đã ký" và sân bay; `END_VAN_CO_LAT_NGUOC` nhắc "bê bối rò rỉ dữ liệu" và "chìa khóa" — bản gốc chưa nói rõ đây là gì hay do đâu mà có.
* **Thời gian:** `S01` 21:45 và `S02` 23:10 cùng đêm, `S03` 20:15 là tối hôm sau (theo "tiệc cổ đông ngày hôm sau"); các kết cục không ghi mốc giờ.
* **POV:** bản gốc ghi góc POV của Trần Minh nhưng các kết cục (`END_CHIEC_GHE_TRONG`, `END_VAN_CO_LAT_NGUOC`) mô tả Trần Minh như người đứng trong khung hình; không sửa.
* **Lựa chọn 1C:** nhãn của bản gốc là mô tả hành động trong ngoặc ("(Không nói gì, chỉ nhìn cô ta chằm chằm)"), không có lời thoại — giữ nguyên.
* **Tiêu đề lựa chọn:** bản gốc không ghi câu hỏi cho từng lựa chọn, chỉ có `[LỰA CHỌN n – N GIÂY]`; nút trên sơ đồ ghi lại đúng số giây này.
* **Thời lượng:** bản gốc không ghi thời lượng cảnh hay giây từng shot (chỉ 1.5 giây giữ biểu cảm ở `S01` Shot 4 và 5/6 giây thời gian chọn); giữ nguyên như bản gốc. Mỗi cảnh có 3–4 shot, tổng 3 cảnh trước khi vào kết cục.
* **Số nhân vật có tên cùng khung:** `S03` Shot 3 có Bạch Trà và Lâm Hạ cùng Trần Minh (POV); mỗi lựa chọn có 3 phương án (quy ước gợi ý 2 mặc định, tối đa 3).

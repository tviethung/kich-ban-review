# KỊCH BẢN PHÂN NHÁNH — BUỔI PHỎNG VẤN CỦA NGƯỜI THỪA KẾ ẨN DANH (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `buoi_phong_van_cua_nguoi_thua_ke_an_danh.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | TP. Hồ Chí Minh, Việt Nam · tiền VND · tên nhân vật tiếng Việt (bản gốc chưa ghi thị trường, chọn theo tên nhân vật) |
| Thể loại · cơ chế | Công sở / Twist hoán đổi vị thế · Chủ tịch cải trang thành ứng viên thực tập để tìm nguyên nhân chi nhánh thua lỗ dù báo cáo luôn đẹp; người chơi chọn thu bằng chứng nào trước khi lật bài, và bằng chứng đó quyết định có dọn sạch được đường dây hay chỉ để lại một người kế nhiệm gánh việc |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng phỏng vấn chi nhánh (vách kính mờ, bàn họp chữ nhật, bình nước, ba ghế hội đồng) · B: Hành lang kính ngoài phòng phỏng vấn (thang máy sảnh, tủ hồ sơ cuối hành lang) · C: Phòng giám đốc chi nhánh (tầng cao nhìn ra thành phố) |
| Nhân vật | `minh_triet` Minh Triết (Chủ tịch cải trang; áo sơ mi cũ, túi đeo chéo) · `pho_giam_doc` Phó giám đốc chi nhánh (vest bóng, đồng hồ vàng) · `thao_nhi` Thảo Nhi (nhân viên ghi biên bản; sơ mi trắng, kẹp hồ sơ) · đoàn trợ lý vest đen (vai phụ không tên, xuất hiện S04) |
| Cờ | `co_ghi_am=true` · **GHI ÂM** · đặt ở 1B, đọc ở 4A và 5A · gợi ý khóa: "Chưa có đoạn ghi âm Phó giám đốc tự ra giá nhận việc" / "No recording of the vice-director naming his price" · `co_so_that=true` · **SỔ THẬT** · đặt ở 2A, đọc ở 4A và 5A · gợi ý khóa: "Chưa lấy được cuốn sổ biên bản thật trong tủ cuối hành lang" / "The real minutes ledger from the hallway cabinet is still missing" |
| Cờ là gì? | **GHI ÂM**: cây bút ký của Minh Triết đã ghi lại lúc Phó giám đốc tự nói ra giá "phí nhận việc". **SỔ THẬT**: cuốn sổ biên bản tuyển dụng thật (có tên người đã nộp tiền và chữ ký Phó giám đốc) mà Thảo Nhi cất trong tủ cuối hành lang. Chỉ khi có cả hai thì Minh Triết mới đủ chứng cứ khép tội cả đường dây |
| Kết cục | `END_THANH_LOC_CHI_NHANH` (True, cần cả hai cờ, chọn 4A hoặc 5A) · `END_NGUOI_KE_NHIEM_XUNG_DANG` (Bittersweet, chọn 4C hoặc 5B) · `END_PHO_GD_THOAT_TOI` (Bad, chọn 4B hoặc 5C) |

**Mở đầu / Tóm tắt:** Để tìm ra nguyên nhân khiến chi nhánh trọng điểm liên tục thua lỗ dù báo cáo luôn đẹp, tân Chủ tịch Minh Triết cải trang thành ứng viên thực tập sinh lớn tuổi/ngoại tỉnh tới nộp hồ sơ trực tiếp. Tại phòng phỏng vấn, Phó giám đốc chi nhánh công khai chế giễu hồ sơ của anh và gạ gẫm nhận "phí chạy việc".

**Twist cốt lõi:** Không chỉ Minh Triết là Chủ tịch thật sự, mà chính cô nhân viên trẻ ngồi ghi biên bản ở góc bàn — người duy nhất đưa nước và nhắc anh giữ lại bản gốc hồ sơ — mới là người được anh chọn lên thay thế ban lãnh đạo chi nhánh ngay tại chỗ.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Phó GĐ chê hồ sơ · Thảo Nhi đẩy cốc nước, nhắc giữ bản gốc"] --> C1{"LỰA CHỌN 1: Đáp lại thế nào?"}
    C1 -->|"1A · Bình tĩnh hỏi ngược tiêu chuẩn tuyển dụng của chi nhánh"| S2A["S02_A · A: Phó GĐ nổi giận đòi thu hồ sơ · Minh Triết giữ bản gốc"]
    C1 -->|"1B · Giả vờ nhẫn nhịn để Phó GĐ tự nói ra phí nhận việc (đặt cờ GHI ÂM: bút ký đã ghi lại)"| S2B["S02_B · A: Phó GĐ ra giá nhận việc · bút ghi âm nháy đèn"]
    S2A --> S2C
    S2B --> S2C
    S2C["S02_C · B: dãy bàn trống · nhân viên trẻ nhắn đừng nộp tiền"] --> S3
    S3["S03 · B · Hành lang kính: Phó GĐ gọi bảo vệ · Thảo Nhi nhét mẩu giấy vào hồ sơ"] --> C2{"LỰA CHỌN 2: Lấy sổ trước hay lật bài?"}
    C2 -->|"2A · Theo Thảo Nhi lấy sổ biên bản thật trước (đặt cờ SỔ THẬT: có sổ trong tay)"| S4A["S04_A · B: tủ cuối hành lang · sổ thật · trợ lý cúi chào Chủ tịch"]
    C2 -->|"2B · Gọi nội bộ kích hoạt lệnh thanh tra ngay trước mặt Phó GĐ"| S4B["S04_B · B: thang máy mở · trợ lý cúi chào · bảo vệ chặn tủ hồ sơ"]
    S4A --> S4C
    S4B --> S4C
    S4C["S04_C · thang máy lên tầng cao · Thảo Nhi hỏi vì sao là tôi"] --> S5
    S5["S05 · C · Phòng giám đốc: Phó GĐ chối · Thảo Nhi nhận thẻ chức vụ"] --> C3{"LỰA CHỌN 3: Giao việc thế nào?"}
    C3 -->|"3A · Yêu cầu Thảo Nhi tiếp quản ngay hồ sơ tài chính chi nhánh"| S6A["S06_A · C: Thảo Nhi lần ra chi phí tư vấn ảo · nguyên nhân thua lỗ"]
    C3 -->|"3B · Để Thảo Nhi tự quyết cách xử lý ban quản lý cũ"| S6B["S06_B · C: Thảo Nhi gặp từng trưởng phòng · nhân viên ma lộ ra"]
    S6A --> C4{"LỰA CHỌN 4: Xử lý Phó GĐ cũ thế nào?"}
    S6B --> C5{"LỰA CHỌN 5: Xử lý Phó GĐ cũ thế nào?"}
    C4 -->|"4A · Công khai chứng cứ, chuyển cơ quan chức năng (cần cờ GHI ÂM: đi 1B và cờ SỔ THẬT: đi 2A)"| L1
    C4 -->|"4B · Cho Phó GĐ cũ tự nộp đơn thôi việc êm đẹp"| L3
    C4 -->|"4C · Giao Thảo Nhi đối chất và quyết định, Minh Triết đứng sau"| L2
    C5 -->|"5A · Công khai chứng cứ, chuyển cơ quan chức năng (cần cờ GHI ÂM: đi 1B và cờ SỔ THẬT: đi 2A)"| L1
    C5 -->|"5B · Để Thảo Nhi giữ người chính trực, dần thay máu bộ máy cũ"| L2
    C5 -->|"5C · Cho Phó GĐ cũ tự nộp đơn thôi việc êm đẹp"| L3
    L1["S07_TRUE · C: niêm phong sổ và bút ghi âm · Phó GĐ chối quà cảm ơn"] --> E1(["ENDING 1 · Thanh Lọc Chi Nhánh"])
    L2["S07_BS · C: buổi họp đầu tiên của Thảo Nhi"] --> E2(["ENDING 2 · Người Kế Nhiệm Xứng Đáng"])
    L3["S07_BAD · C: Phó GĐ nộp đơn thôi việc kèm danh sách khách"] --> E3(["ENDING 3 · Cáo Già Thoát Lưới"])
```

### Tuyến nhân vật

* **Minh Triết** (áo sơ mi đơn giản hơi cũ, túi đeo chéo vải tối màu, ánh mắt điềm tĩnh quan sát mọi chi tiết; luôn mang một cây bút ký có đèn tín hiệu nhỏ)

* **Phó giám đốc chi nhánh** (vest bóng bẩy, đồng hồ vàng, thái độ trịch thượng)

* **Nhân viên ghi biên bản — Thảo Nhi** (sơ mi trắng gọn gàng, kẹp hồ sơ, vẻ ngoài ít nói nhưng ánh mắt chính trực)

---

### S01 · Phòng phỏng vấn chi nhánh — Buổi sáng

**Bối cảnh & neo không gian:** Phòng phỏng vấn vách kính mờ có bàn họp chữ nhật, ba ghế phía hội đồng (chỉ Phó giám đốc ngồi giữa; hai ghế còn lại trống, biển tên "Trưởng phòng Nhân sự" đang để úp vì nghỉ phép), một ghế đơn phía ứng viên, bình nước lọc ở góc bàn và cửa kính ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng đèn trần trắng lạnh văn phòng; tông xám – trắng – xanh nhạt tạo cảm giác khô cứng, phân tầng quyền lực rõ rệt.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Minh Triết ngồi thẳng lưng trên ghế đơn đối diện Phó giám đốc, đặt cây bút ký (đèn tín hiệu đang tắt) cạnh tập hồ sơ gốc; Thảo Nhi ngồi lặng lẽ ghi chép ở góc bàn.

**Shot 2 · Trung cảnh:** Phó giám đốc ném nhẹ tập hồ sơ của Minh Triết sang một bên, cười khẩy chê bai xuất thân và kinh nghiệm.

**Shot 3 · Cận cảnh:** Thảo Nhi khẽ đẩy cốc nước về phía Minh Triết và gõ nhẹ hai ngón lên mép tập hồ sơ, ra hiệu bảo anh giữ lại bản gốc tài liệu.

**Shot 4 · Cận mặt & thoại:**

**Phó giám đốc:** "Ở đây không nhận người không có quan hệ."

**Minh Triết:** "Vậy những người đang ngồi đây đều vào bằng quan hệ sao?"

**[LỰA CHỌN 1: Đáp lại Phó giám đốc thế nào?]**

* **1A** · Bình tĩnh hỏi ngược về tiêu chuẩn tuyển dụng của chi nhánh → `S02_A`

* **1B** · Giả vờ nhẫn nhịn, bật bút ghi âm, để Phó giám đốc tự nói ra mức "phí nhận việc" → `S02_B` (đặt cờ `co_ghi_am`)

### S02_A · Hỏi ngược tiêu chuẩn — Phòng phỏng vấn chi nhánh

**Bối cảnh & neo không gian:** Giữ nguyên bàn họp chữ nhật; tập hồ sơ gốc nằm trước mặt Minh Triết, cốc nước và cửa kính phía sau.

**Ánh sáng & màu sắc:** Ánh trắng sắc nét làm rõ gương mặt đỏ gay của Phó giám đốc và ánh mắt bình thản của Minh Triết.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Minh Triết đặt hai tay lên bàn, hỏi tiêu chuẩn tuyển dụng của chi nhánh nằm ở văn bản nào. Phó giám đốc đập tay xuống bàn, đòi thu lại tập hồ sơ "để lưu".

**Shot 2 · Cận cảnh:** Minh Triết đặt tay lên bản gốc, không đẩy sang. Cây bút ký vẫn nằm yên, đèn tắt.

**Shot 3 · Trung cảnh:** Thảo Nhi ngừng bút, ánh mắt liếc rất nhanh về phía hành lang, nơi có dãy tủ hồ sơ cuối lối đi.

**Shot 4 · Cận mặt & thoại:**

**Phó giám đốc:** "Không có tên trong danh sách thì không có chỗ. Ra ngoài!"

**Minh Triết:** "Bản gốc tôi giữ. Tôi sẽ tự ra."

Phó giám đốc đứng dậy, dẫn đầu ra hành lang như muốn tiễn khách.

### S02_B · Giả vờ nhẫn nhịn — Phòng phỏng vấn chi nhánh

**Bối cảnh & neo không gian:** Giữ nguyên bàn họp chữ nhật, tập hồ sơ bị đẩy sang một bên, cốc nước và cửa kính phía sau.

**Ánh sáng & màu sắc:** Ánh sáng trắng sắc nét chiếu rõ nụ cười đắc ý của Phó giám đốc và ánh mắt sắc lạnh dần của Minh Triết.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Minh Triết cúi đầu, xin "một cơ hội". Phó giám đốc hạ giọng ra giá nhận việc và khoe khoang quyền lực tuyệt đối tại chi nhánh.

**Shot 2 · Cận cảnh:** Bút ghi âm nhỏ của Minh Triết khẽ nháy đèn tín hiệu rất nhẹ; Phó giám đốc không để ý vì mải đếm ngón tay báo giá.

**Shot 3 · Trung cảnh:** Thảo Nhi cúi đầu ghi chép nhưng ánh mắt liếc nhanh đầy cảnh giác về phía hành lang.

**Shot 4 · Cận mặt & thoại:**

**Phó giám đốc:** "Tân Chủ tịch sắp tới cũng phải nể tôi vài phần."

**Minh Triết (khẽ nhếch môi):** "Thật sao?"

Phó giám đốc xua tay, đòi anh để hồ sơ lại; Minh Triết vờ lưỡng lự rồi giữ chặt bản gốc: "Để tôi chuẩn bị đủ khoản rồi mang lại." Phó giám đốc cười, đứng dậy tiễn anh ra hành lang.

### S02_C · Dãy bàn trống — Khu văn phòng chung ngoài phòng phỏng vấn (cảnh chung)

**Bối cảnh & neo không gian:** Khu văn phòng mở nối phòng phỏng vấn với hành lang kính; những dãy bàn có biển tên nhưng nhiều bàn phủ bụi, màn hình đen; một nhân viên trẻ ngồi cuối dãy.

**Ánh sáng & màu sắc:** Đèn trần trắng lạnh, vài ô cửa sổ hắt nắng xám lên mặt bàn; tông xám – trắng – xanh nhạt.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Phó giám đốc đi trước, Minh Triết bước chậm phía sau, ánh mắt lướt qua những bàn có biển tên nhưng không ai ngồi.

**Shot 2 · Cận cảnh:** Trên một bàn trống, tờ bảng chấm công vẫn ghi "đủ công" tháng này; Minh Triết ghi nhớ ba cái tên.

**Shot 3 · Cận mặt & thoại:**

**Nhân viên trẻ (khẽ, không ngẩng đầu):** "Anh mới tới à? Đừng nộp tiền cho ai hết."

**Minh Triết:** "Tôi chưa nộp cho ai cả."

Phó giám đốc quay lại quát nhân viên trẻ về chỗ; cậu cúi đầu, tay vẫn nắm chặt một tập giấy dưới ngăn bàn.

### S03 · Hành lang kính — Ngoài phòng phỏng vấn

**Bối cảnh & neo không gian:** Hành lang kính sáng đèn bên ngoài phòng phỏng vấn, dãy nhân viên văn phòng đang làm việc phía sau vách kính, thang máy sảnh lớn ở cuối hành lang, dãy tủ hồ sơ sắt xám sát tường cuối lối đi.

**Ánh sáng & màu sắc:** Ánh sáng trắng – xanh hiện đại, lạnh và phẳng; bóng người in dài trên sàn đá bóng.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Phó giám đốc đi trước, bấm nút thang máy "tiễn khách". Minh Triết bước chậm phía sau, một tay đút vào túi đeo chéo, ngón cái đặt trên điện thoại cũ: đoàn trợ lý của anh đã chờ sẵn dưới sảnh, chỉ cần một tin nhắn là lên.

**Shot 2 · Trung cảnh:** Thảo Nhi chạy theo với kẹp hồ sơ, giả vờ trả lại "tờ bị sót". Mẩu giấy nhỏ kẹp giữa hai trang: "Sổ biên bản THẬT còn trong tủ cuối hành lang. Chỉ tôi có chìa."

**Shot 3 · Cận cảnh:** Phó giám đốc nhận ra thang máy chưa tới, quay lại nhìn hai người, rồi rút điện thoại gọi bảo vệ lên "tiễn" thêm.

**Shot 4 · Cận mặt & thoại:**

**Thảo Nhi (thì thầm):** "Chỉ vài phút nữa là bảo vệ lên tới. Anh định làm gì?"

Minh Triết nhìn mẩu giấy, rồi nhìn dãy tủ cuối hành lang và chiếc điện thoại trong túi.

**[LỰA CHỌN 2: Lấy sổ trước hay lật bài ngay?]**

* **2A** · Theo Thảo Nhi lấy cuốn sổ biên bản thật ở tủ cuối hành lang trước, lật bài sau → `S04_A` (đặt cờ `co_so_that`)

* **2B** · Gọi nội bộ kích hoạt lệnh thanh tra ngay trước mặt Phó giám đốc → `S04_B`

### S04_A · Sổ thật — Hành lang kính, tủ cuối lối đi

**Bối cảnh & neo không gian:** Dãy tủ hồ sơ sắt xám cuối hành lang, một ngăn đã mở; cuốn sổ bìa đen dày trong tay Thảo Nhi, trang đã kẹp que đánh dấu.

**Ánh sáng & màu sắc:** Ánh đèn hành lang trắng lạnh, vệt sáng của thang máy hắt dần lên mặt sàn.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thảo Nhi xoay chìa, rút cuốn sổ biên bản: mỗi dòng là tên một ứng viên, cột "phí" bên cạnh và chữ ký Phó giám đốc. Minh Triết chụp từng trang rồi nhắn một dòng cho trợ lý: chuẩn bị hồ sơ thanh tra.

**Shot 2 · Toàn cảnh:** Phó giám đốc cùng hai bảo vệ chạy tới; cửa thang máy mở, đoàn trợ lý vest đen bước nhanh ra, cúi chào Minh Triết giữa hành lang.

**Shot 3 · Cận cảnh:** Phó giám đốc chạy theo định thanh minh thì chết sững khi thấy toàn bộ đội ngũ cúi đầu gọi "Chủ tịch". Minh Triết cầm sổ giơ lên.

**Shot 4 · Cận mặt & thoại:**

**Minh Triết:** "Từ hôm nay, cô là quyền Giám đốc chi nhánh này."

Phó giám đốc tái mét mặt. Một trợ lý bước tới nhận cuốn sổ, cất vào túi niêm phong.

### S04_B · Lệnh thanh tra — Hành lang kính, trước thang máy

**Bối cảnh & neo không gian:** Hành lang kính, cửa thang máy sắp mở; hai bảo vệ vừa đến, một người đứng chắn trước dãy tủ hồ sơ cuối lối đi.

**Ánh sáng & màu sắc:** Ánh sáng trắng – xanh rực rỡ, đối lập hoàn toàn với vẻ tự tin vừa rồi của Phó giám đốc.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Minh Triết rút điện thoại, bấm gọi nội bộ, đọc mã kích hoạt lệnh thanh tra chi nhánh ngay trước mặt Phó giám đốc.

**Shot 2 · Toàn cảnh:** Cửa thang máy mở ra; đoàn trợ lý vest đen bước nhanh tới cúi chào Minh Triết giữa hành lang.

**Shot 3 · Cận cảnh:** Phó giám đốc chạy theo định thanh minh thì chết sững khi thấy toàn bộ đội ngũ cúi đầu gọi "Chủ tịch". Hắn liếc nhanh về phía tủ hồ sơ rồi ra hiệu cho bảo vệ canh chặt; Thảo Nhi nhìn theo, mím môi.

**Shot 4 · Cận mặt & thoại:**

**Minh Triết:** "Từ hôm nay, cô là quyền Giám đốc chi nhánh này."

Phó giám đốc tái mét mặt.

### S04_C · Thang máy lên tầng cao — Thang máy chi nhánh (cảnh chung)

**Bối cảnh & neo không gian:** Cabin thang máy kim loại chạy lên tầng cao; Minh Triết, Thảo Nhi và một trợ lý vest đen; hồ sơ thanh tra kẹp trong tay trợ lý.

**Ánh sáng & màu sắc:** Ánh đèn trắng dịu trong cabin, tông bạc – xám; gương thang máy phản chiếu Thảo Nhi hơi tái mặt.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Cửa thang máy khép; Thảo Nhi ôm kẹp hồ sơ trước ngực, mắt nhìn con số tầng nhảy.

**Shot 2 · Cận cảnh:** Trợ lý trình tập hồ sơ thanh tra; Minh Triết gạt đi, chỉ nhìn Thảo Nhi.

**Shot 3 · Cận mặt & thoại:**

**Thảo Nhi:** "Tôi chỉ là người ghi biên bản. Sao lại là tôi?"

**Minh Triết:** "Trong cả phòng, chỉ cô đẩy cho tôi cốc nước mà không hỏi tôi là ai."

### S05 · Ghế điều hành mới — Phòng giám đốc chi nhánh

**Bối cảnh & neo không gian:** Phòng giám đốc tầng cao nhìn ra thành phố ban ngày, bàn làm việc lớn gọn gàng, tập hồ sơ thanh tra đặt ngay ngắn trên bàn, tấm thẻ chức vụ mới còn nằm trong hộp.

**Ánh sáng & màu sắc:** Ánh tự nhiên ban ngày sáng rõ, tạo cảm giác minh bạch và khí thế mới.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Minh Triết đứng cạnh cửa kính lớn; Thảo Nhi bước tới nhận bàn giao, đặt ngay ngắn tấm thẻ chức vụ mới lên bàn làm việc.

**Shot 2 · Trung cảnh:** Phó giám đốc bị gọi vào, đứng cạnh đoàn trợ lý, cố lấy lại vẻ trịch thượng.

**Shot 3 · Cận mặt & thoại:**

**Phó giám đốc:** "Cải trang đi dò la thì chứng minh được gì? Báo cáo chi nhánh của tôi năm nào cũng đẹp."

**Minh Triết:** "Báo cáo đẹp mà chi nhánh vẫn lỗ. Ai trả lời được điều đó, người ấy ngồi ghế này."

Thảo Nhi nhìn tập hồ sơ thanh tra, rồi nhìn Minh Triết, chờ anh giao việc.

**[LỰA CHỌN 3: Minh Triết giao việc cho Thảo Nhi thế nào?]**

* **3A** · Yêu cầu Thảo Nhi tiếp quản ngay hồ sơ tài chính chi nhánh → `S06_A`

* **3B** · Để Thảo Nhi tự quyết định cách xử lý ban quản lý cũ → `S06_B`

### S06_A · Hồ sơ tài chính — Phòng giám đốc chi nhánh

**Bối cảnh & neo không gian:** Bàn làm việc lớn phủ đầy sổ sách; màn hình hiển thị bảng chi phí ba năm; ngoài kính, Phó giám đốc cũ đang thu dọn đồ ở khu làm việc tầng cao.

**Ánh sáng & màu sắc:** Ánh nắng ban ngày xiên qua kính, bụi giấy lơ lửng; tông trắng – xám – vàng nhạt của giấy cũ.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thảo Nhi lật từng khoản: "chi phí tư vấn tuyển dụng" lặp lại mỗi quý với cùng một nhà cung cấp, và nhiều khoản lương cho những cái tên không ai trong phòng nhận ra.

**Shot 2 · Cận cảnh:** Ngón tay cô dừng ở một dòng "doanh thu treo": khoản thu chưa về nhưng đã nằm trong báo cáo, lý do khiến báo cáo luôn đẹp.

**Shot 3 · Cận mặt & thoại:**

**Thảo Nhi:** "Báo cáo đẹp vì họ ghi thu trước, rồi rút tiền ra bằng khoản tư vấn ảo. Chi nhánh không thua lỗ, nó bị rút ruột."

**Minh Triết:** "Giờ cô đã biết nguyên nhân. Còn người phải trả giá thì sao?"

Ngoài kính, Phó giám đốc cũ bê thùng đồ đi ngang, cố không nhìn vào phòng.

**[LỰA CHỌN 4: Xử lý Phó giám đốc cũ thế nào?]**

* **4A** · Công khai chứng cứ, chuyển hồ sơ cho cơ quan chức năng (cần cờ GHI ÂM: đi 1B và cờ SỔ THẬT: đi 2A) → `S07_TRUE`
  * locked: "Chưa đủ chứng cứ để khép tội cả đường dây: cần cả đoạn ghi âm và cuốn sổ biên bản thật."

* **4B** · Cho Phó giám đốc cũ tự nộp đơn thôi việc êm đẹp, tránh ầm ĩ → `S07_BAD`

* **4C** · Giao Thảo Nhi trực tiếp đối chất và quyết định, Minh Triết đứng sau hậu thuẫn → `S07_BS`

### S06_B · Lòng người chi nhánh — Phòng giám đốc chi nhánh

**Bối cảnh & neo không gian:** Phòng giám đốc, ba chiếc ghế khách kê trước bàn; cửa kính nhìn ra khu làm việc tầng cao, nơi nhân viên thập thò nhìn vào.

**Ánh sáng & màu sắc:** Ánh nắng ban ngày dịu, đèn trần tắt; tông trắng – xanh nhạt ấm hơn so với phòng phỏng vấn.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thảo Nhi mời từng trưởng phòng vào, hỏi mỗi người một câu: "Anh/chị ở lại vì việc, hay vì được người ta cho ở lại?" Phần lớn cúi đầu né tránh.

**Shot 2 · Cận cảnh:** Cậu nhân viên trẻ ở dãy bàn trống hồi sáng run run đặt xuống bàn danh sách những người "có lương mà không đi làm" mà cậu vẫn phải duyệt công mỗi tháng.

**Shot 3 · Cận mặt & thoại:**

**Nhân viên trẻ:** "Em sợ mất việc, nhưng em sợ hơn nếu cứ ký thêm tên người không tồn tại."

**Thảo Nhi:** "Cảm ơn anh. Từ nay không ai phải ký thay nữa."

Ngoài kính, Phó giám đốc cũ bê thùng đồ đi ngang, cố không nhìn vào phòng.

**[LỰA CHỌN 5: Xử lý Phó giám đốc cũ thế nào?]**

* **5A** · Công khai chứng cứ, chuyển hồ sơ cho cơ quan chức năng (cần cờ GHI ÂM: đi 1B và cờ SỔ THẬT: đi 2A) → `S07_TRUE`
  * locked: "Chưa đủ chứng cứ để khép tội cả đường dây: cần cả đoạn ghi âm và cuốn sổ biên bản thật."

* **5B** · Để Thảo Nhi giữ người chính trực, dần thay máu bộ máy cũ → `S07_BS`

* **5C** · Cho Phó giám đốc cũ tự nộp đơn thôi việc êm đẹp, tránh ầm ĩ → `S07_BAD`

### S07_TRUE · Niêm phong chứng cứ — Phòng giám đốc chi nhánh

**Bối cảnh & neo không gian:** Phòng giám đốc tầng cao; trên bàn lớn có cuốn sổ bìa đen và cây bút ký ghi âm đặt cạnh nhau; đoàn trợ lý và hai cán bộ cơ quan chức năng đứng hai bên; Phó giám đốc cũ đứng gần cửa.

**Ánh sáng & màu sắc:** Nắng sáng rõ qua cửa kính, ánh sáng phẳng và minh bạch; tông trắng – xanh nhạt.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Cuốn sổ và cây bút ghi âm được cho vào túi niêm phong, từng trang đánh số; Thảo Nhi ký nhận.

**Shot 2 · Cận cảnh:** Đoạn ghi âm phát lên một đoạn: giọng Phó giám đốc ra giá nhận việc, khớp với cột "phí" trong sổ.

**Shot 3 · Cận mặt & thoại:**

**Phó giám đốc cũ:** "Tôi... tôi chỉ nhận quà cảm ơn thôi."

**Minh Triết:** "Cột phí trong sổ còn ghi ngày. Quà cảm ơn không ai ghi ngày."

### S07_BS · Buổi họp đầu tiên — Phòng họp chi nhánh

**Bối cảnh & neo không gian:** Phòng họp dài của chi nhánh (cảnh chung, ngay cạnh phòng giám đốc; Thảo Nhi vừa triệu tập các trưởng phòng), màn hình chiếu bảng chi phí; các trưởng phòng ngồi kín ghế; Thảo Nhi đứng ở đầu bàn, Minh Triết ngồi lùi phía cuối.

**Ánh sáng & màu sắc:** Ánh trắng đều từ trần, nắng chiều len vào một bên; tông trắng – xám – vàng nhạt.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Thảo Nhi đứng trước màn hình, đọc từng khoản chi bất thường và dừng ở những cái tên không ai nhận ra.

**Shot 2 · Cận cảnh:** Ở cuối phòng, nhân viên trẻ ngẩng lên lần đầu, tay đặt trên tập giấy.

**Shot 3 · Cận mặt & thoại:**

**Thảo Nhi:** "Chưa đủ giấy tờ để đưa ai ra trước pháp luật. Nhưng từ hôm nay, không khoản nào qua tay tôi mà không có tên người ký thật."

**Minh Triết (khẽ):** "Cứ làm đi. Tôi ngồi đây."

### S07_BAD · Đơn thôi việc — Phòng giám đốc chi nhánh

**Bối cảnh & neo không gian:** Phòng giám đốc chi nhánh lúc chiều muộn; Phó giám đốc cũ đứng trước bàn với đơn thôi việc, thùng đồ đặt dưới chân; Thảo Nhi ngồi sau bàn.

**Ánh sáng & màu sắc:** Nắng chiều xiên cam nhạt qua kính, tông ấm nhưng lạnh ở cách đối thoại.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Phó giám đốc cũ đặt đơn thôi việc lên bàn, nụ cười nhẹ như vừa mua được thêm thời gian.

**Shot 2 · Cận cảnh:** Tờ thỏa thuận bồi thường có chữ ký; một danh sách khách hàng lộ ra mép thùng đồ.

**Shot 3 · Cận mặt & thoại:**

**Phó giám đốc cũ:** "Êm đẹp cả làng. Tôi sẽ không làm khó cô."

**Thảo Nhi (nhìn mép thùng đồ, im lặng một nhịp):** "Vâng. Anh đi cẩn thận."

### CÁC KẾT CỤC

#### END_THANH_LOC_CHI_NHANH · ENDING 1 – Thanh Lọc Chi Nhánh *(True)*
Qua `S07_TRUE`, đến từ 4A hoặc 5A, cần cả `co_ghi_am` (1B) và `co_so_that` (2A). Đoạn ghi âm và cuốn sổ biên bản thật được niêm phong, giao cho cơ quan chức năng ngay trước mặt đoàn trợ lý. Minh Triết dọn sạch bộ máy trục lợi và trao cơ hội cho người chính trực; Thảo Nhi ký nhận bàn giao, cài tấm thẻ chức vụ lên ngực áo.
*Chơi lại:* từ `S01` chọn 1B rồi 2A để đủ hai cờ; hoặc thử 4C/5B để xem Thảo Nhi một mình gánh việc.

#### END_NGUOI_KE_NHIEM_XUNG_DANG · ENDING 2 – Người Kế Nhiệm Xứng Đáng *(Bittersweet)*
Qua `S07_BS`, đến từ 4C hoặc 5B, với bất kỳ tổ hợp cờ nào. Thảo Nhi tự tin tiếp quản chi nhánh dưới sự hậu thuẫn của tân Chủ tịch, từng bước gỡ dần các khoản chi và những cái tên không có thật. Nhưng đường dây cũ chưa bị khép tội trọn vẹn, và cô biết mình sẽ còn phải dọn dẹp rất lâu.
*Chơi lại:* từ `S01`, gom đủ hai cờ (1B, 2A) rồi chọn 4A hoặc 5A.

#### END_PHO_GD_THOAT_TOI · ENDING 3 – Cáo Già Thoát Lưới *(Bad)*
Qua `S07_BAD`, đến từ 4B hoặc 5C, với bất kỳ tổ hợp cờ nào. Phó giám đốc cũ nhận khoản bồi thường, ký đơn thôi việc rồi sang một công ty đối thủ mang theo danh sách khách hàng. Chi nhánh vẫn lỗ, đường dây còn nguyên người, và Thảo Nhi nhận ra "êm đẹp" chính là món quà dành cho kẻ đã gây ra mọi chuyện.
*Chơi lại:* từ `S05`, chọn lại LỰA CHỌN 3 rồi LỰA CHỌN 4 hoặc 5.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Chọn 1 và 2 giờ đổi cảnh thật: 1A/1B → `S02_A`/`S02_B` (hỏi ngược khiến Phó GĐ đòi thu hồ sơ, hay giả nhẫn nhịn để Phó GĐ tự ra giá); 2A/2B → `S04_A`/`S04_B` (lấy sổ thật trước, hay lệnh thanh tra ngay). Chọn 3 chia thành `S06_A`/`S06_B` (đọc sổ sách hay gặp lòng người).
* Thêm 2 cờ `co_ghi_am` (đặt ở 1B) và `co_so_that` (đặt ở 2A), đọc ở 4A/5A: chỉ khi có cả hai mới mở nút công khai chứng cứ; nút khóa vẫn hiện kèm lý do.
* Thêm lựa chọn 4 và 5 (cuối từng nhánh S06) và thêm kết `END_PHO_GD_THOAT_TOI` (Bad); gán loại cho hai kết gốc (Thanh Lọc = True, Người Kế Nhiệm = Bittersweet) và điều kiện đến từng kết.
* Thêm `S03` hành lang tách riêng (bản gốc nhảy từ S02 sang cảnh trợ lý chào): trả lời "cách ra khỏi phòng" (Phó GĐ tiễn khách) và cài sẵn sổ thật + tin nhắn cho trợ lý. Chuyển cảnh "Thảo Nhi quyền Giám đốc" vào cuối `S04_A`/`S04_B`; `S05` phòng giám đốc là cảnh mới nối với S04 gốc.
* Gài chi tiết còn bỏ ngỏ: cây bút ghi âm xuất hiện ngay `S01` (trước khi dùng); "trưởng phòng nhân sự" bỏ khỏi tóm tắt và chuyển thành ghế trống có biển tên úp (không thêm nhân vật); "bản gốc hồ sơ" Thảo Nhi nhắc nay được dùng (Minh Triết giữ chặt ở S02, mẩu giấy kẹp ở S03); nguyên nhân thua lỗ dù báo cáo đẹp được giải ở `S06_A` (ghi thu trước, rút tiền bằng tư vấn ảo) và `S06_B` (lương nhân viên ma).
* Bỏ phần "Prompt AI" của bản gốc (Mức 1 không có prompt). Lời thoại gốc giữ nguyên ở S01, S02, S03/S04.
* Thị trường ghi TP.HCM · VND (bản gốc chưa ghi). Đoàn trợ lý là vai phụ không tên; S05 có 3 nhân vật có tên trong cùng cảnh nhưng dựng luân phiên, không quá 2 người trong một khung.
* Thêm 5 cảnh mới (tổng 14 cảnh + 3 kết = 17): `S02_C` (khu văn phòng, dãy bàn trống, nhân viên trẻ xuất hiện sớm để S06_B nhận ra), `S04_C` (thang máy, Thảo Nhi hỏi "sao là tôi" và lý do chọn cô), và 3 cảnh dẫn vào kết `S07_TRUE`, `S07_BS`, `S07_BAD` (niêm phong chứng cứ / buổi họp đầu tiên / đơn thôi việc). Nút 4/5 nay trỏ vào S07, rồi mới tới kết.

**Thời lượng ước tính** (mỗi cảnh ~28–35s, kết ~20–30s; mọi đường đều qua 9 cảnh trước kết; tổng 14 cảnh + 3 kết = 17):
* Ngắn nhất: ~270s (9 cảnh đi qua, ~28s/cảnh, kết ~20s)
* Trung vị: ~300s
* Dài nhất: ~345s (kết ~30s)

**Sửa logic (vòng kiểm tra):**
* `S04_A`: Minh Triết nhắn trợ lý chuẩn bị hồ sơ thanh tra (để `S04_C`/`S05` đúng cả khi không gọi lệnh thanh tra ở 2B); trợ lý nhận cuốn sổ cất vào túi niêm phong (để `S07_TRUE` có sổ).
* `S06_A`/`S06_B`: "khu văn phòng chung" (tầng dưới) đổi thành "khu làm việc tầng cao" cho khớp phòng giám đốc ở tầng cao; `S06_B` nhận lại cậu nhân viên trẻ ở dãy bàn trống (`S02_C`).
* `S07_BS`: bỏ chữ "tư vấn" (đường 3B chưa biết khoản tư vấn ảo) cho đúng mọi đường; ghi rõ phòng họp là cảnh chung cạnh phòng giám đốc.
* `END_THANH_LOC_CHI_NHANH`: thẻ chức vụ đã đặt lên bàn ở `S05`, nay cài lên ngực áo thay vì lặp lại.
* Thời lượng: sửa "10 cảnh" thành 9 cảnh trước kết và số giây tương ứng.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 (3A/3B): hai nhánh chỉ khác cảnh S06 và đều dẫn tới cùng bộ ba kết; chưa đặt/đọc cờ.

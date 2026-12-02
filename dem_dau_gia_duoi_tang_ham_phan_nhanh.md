# KỊCH BẢN PHÂN NHÁNH — ĐÊM ĐẤU GIÁ DƯỚI TẦNG HẦM (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `dem_dau_gia_duoi_tang_ham.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | TP. Hồ Chí Minh (đề xuất; bản gốc chưa ghi) · tiền VND · tên nhân vật Việt (Hoài Nam, Gia Huy, Minh Châu) |
| Thể loại · cơ chế | Bí ẩn / Tội phạm kịch tính – Ván bài giấu mặt – Twist người thắng cuộc · Hoài Nam đấu giá để dụ đối thủ mang chiếc hộp về cho kẻ đứng sau; cái giá của lựa chọn là giữ được tín hiệu định vị và lời khai hay để đối thủ kịp cắt đuôi |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng đấu giá tầng hầm, đêm kín cửa (S01, S02) · B: Hành lang & khu bàn giao tầng hầm (S03, S04, S05) · C: Cầu thang dẫn lên mặt đất và sảnh phía trên (S06, S07) |
| Nhân vật | `hoai_nam` Hoài Nam (người thách đấu; vest tối màu cắt may gọn, khuy măng sét bạc là máy thu tín hiệu, lạnh lùng quyết đoán) · `gia_huy` Gia Huy (đối thủ; vest sáng/bóng bẩy, tai nghe trong suốt, tự tin hiếu thắng) · `minh_chau` Minh Châu (người điều phối; vest/đầm tối màu sắc sảo, điềm đạm, luôn đứng cạnh chiếc cặp hồ sơ đen có khóa số) |
| Cờ | `bat_duoc_song=true` · **ĐÃ BẮT ĐƯỢC SÓNG ĐỊNH VỊ**: khuy măng sét của Hoài Nam đã khóa vào tín hiệu của chiếc hộp — đặt ở 1B, 2B hoặc 3A, đọc ở 5A — gợi ý khóa: "Máy thu chưa khóa được sóng của hộp" / "The receiver has not locked onto the box" <br> `gia_huy_lo_chu=true` · **GIA HUY ĐÃ LỘ CHỦ**: cuộc gọi của Gia Huy với kẻ đứng sau đã bị ghi lại qua đường truyền của phiên — đặt ở 1A, 2A hoặc 4A, đọc ở 5A — gợi ý khóa: "Chưa có lời của Gia Huy làm bằng chứng" / "Gia Huy's call has not been recorded" |
| Cờ là gì? | ĐÃ BẮT ĐƯỢC SÓNG ĐỊNH VỊ = Hoài Nam biết chiếc hộp đang chỉ đường tới đâu. GIA HUY ĐÃ LỘ CHỦ = có bản ghi cuộc gọi chứng minh Gia Huy làm việc cho kẻ đứng sau. Dứt điểm cả ván cần cả hai: một địa chỉ và một lời khai |
| Kết cục | `END_KE_XOAY_VAN_BAI` (True, cần cả hai cờ, chọn 5A) · `END_CON_BAI_MOI` (Bittersweet, chọn 5B) · `END_DOI_HOP_MAT_DAU` (Bad, chọn 5C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Phiên đấu giá kín dưới tầng hầm, Gia Huy ra giá gấp đôi, Hoài Nam đáp trả"] --> C1{"LỰA CHỌN 1: đáp trả Gia Huy thế nào?"}
    C1 -->|"1A · Nâng giá dứt khoát, ép Gia Huy lộ giới hạn (đặt cờ GIA HUY ĐÃ LỘ CHỦ)"| S02_A["S02_A · A: Cuộc nâng giá nghẹt thở, Gia Huy xin thêm vốn qua tai nghe"]
    C1 -->|"1B · Dừng nâng giá, quan sát Gia Huy và Minh Châu (đặt cờ ĐÃ BẮT ĐƯỢC SÓNG)"| S02_B["S02_B · A: Nhịp gõ của Minh Châu khớp nhịp đèn dưới đáy hộp"]
    S02_A --> C2{"LỰA CHỌN 2: lượt trả giá cuối"}
    S02_B --> C2
    C2 -->|"2A · Nhường lượt cuối để Gia Huy tự chốt giá (đặt cờ GIA HUY ĐÃ LỘ CHỦ)"| S03_A["S03_A · B: Hành lang bàn giao, Gia Huy mở hộp một mình, thiết bị đỏ nháy"]
    C2 -->|"2B · Đòi kiểm tra hộp ngay tại hành lang trước bàn giao (đặt cờ ĐÃ BẮT ĐƯỢC SÓNG)"| S03_B["S03_B · B: Hành lang bàn giao, hộp mở ngay trước mặt hai người, thiết bị đỏ nháy"]
    S03_A --> C3{"LỰA CHỌN 3: thiết bị đang nháy đỏ"}
    S03_B --> C4{"LỰA CHỌN 4: Gia Huy bị dồn"}
    C3 -->|"3A · Ghép máy thu vào hộp trước khi Gia Huy kịp tắt (đặt cờ ĐÃ BẮT ĐƯỢC SÓNG)"| S04_A["S04_A · B: Khuy măng sét khóa sóng, Gia Huy giật tay khỏi công tắc"]
    C3 -->|"3B · Đứng yên, để Minh Châu xử lý"| S04_B["S04_B · B: Gia Huy gạt thiết bị rơi xuống sàn, Minh Châu nêu luật phiên"]
    C4 -->|"4A · Ép Gia Huy gọi chủ xác nhận, ghi âm đường truyền (đặt cờ GIA HUY ĐÃ LỘ CHỦ)"| S04_C["S04_C · B: Gia Huy gọi qua đường truyền phiên, bục điều khiển ghi lại"]
    C4 -->|"4B · Chỉ giữ máy thu, không động tới Gia Huy"| S04_D["S04_D · B: Hoài Nam giữ nhịp rung, Gia Huy đứng im"]
    S04_A --> S05["S05 · B: Cửa thoát bị khóa, tầng hầm không có sóng điện thoại"]
    S04_B --> S05
    S04_C --> S05
    S04_D --> S05
    S05 --> S06["S06 · C: Chân cầu thang lên mặt đất, bản đồ hiện hai kết nối"]
    S06 --> C5{"LỰA CHỌN 5: dứt ván thế nào?"}
    C5 -->|"5A · Thu hồi dữ liệu định vị và lời khai, dứt điểm Gia Huy (cần cờ ĐÃ BẮT ĐƯỢC SÓNG: đi 1B, 2B hoặc 3A; và cờ GIA HUY ĐÃ LỘ CHỦ: đi 1A, 2A hoặc 4A)"| S07_A["S07_A · C: Cầu thang lên mặt đất, Hoài Nam bước lên, Gia Huy đứng sững"]
    C5 -->|"5B · Để Minh Châu công bố danh sách kẻ đứng sau"| S07_B["S07_B · C: Danh sách thiếu cái tên đầu, chấm đỏ thứ hai rời bến cảng"]
    C5 -->|"5C · Dùng chiếc hộp làm đòn bẩy trao đổi với Gia Huy"| S07_C["S07_C · C: Gia Huy đập nát thiết bị, chấm đỏ tắt"]
    S07_A --> E_A(["ENDING 1 · Kẻ Xoay Ván Bài"])
    S07_B --> E_B(["ENDING 2 · Còn Bài Mới"])
    S07_C --> E_C(["ENDING 3 · Đổi Hộp Mất Dấu"])
```

### Mở đầu / Tóm tắt

Tại một phiên đấu giá kín dưới tầng hầm dành cho giới quyền lực, món vật phẩm bí ẩn — chiếc hộp được rao là chứa hồ sơ danh tính thật của kẻ đứng sau — đẩy giá lên mức nghẹt thở khi hai đối thủ không đội trời chung liên tục nâng giá để giành quyền kiểm soát. Gia Huy mua cho ông chủ của mình, kẻ muốn chôn hồ sơ đó; Hoài Nam muốn đưa nó ra ánh sáng.

**Twist cốt lõi:** Chiếc hộp bán ra là một cái bẫy: bên trong không có hồ sơ mà là thiết bị phát tín hiệu định vị. Người điều phối Minh Châu — đứng cùng phe Hoài Nam từ trước phiên — mới là người cầm bản gốc (trong chiếc cặp đen cạnh bục). Người thắng đấu giá, Gia Huy, mua với giá cao nhất đúng thứ Hoài Nam muốn hắn mang về, và sẽ dẫn thẳng tới nơi ẩn náu của chủ hắn.

### Tuyến nhân vật

* **Hoài Nam (Người thách đấu):** Vest tối màu cắt may gọn gàng, thần thái lạnh lùng và quyết đoán; khuy măng sét bạc bên cổ tay là máy thu tín hiệu, rung khi bắt được sóng của chiếc hộp.
* **Gia Huy (Đối thủ):** Vest sáng/bóng bẩy, vẻ mặt tự tin hiếu thắng; tai nghe trong suốt nối với kẻ đứng sau.
* **Minh Châu (Người điều phối):** Trang phục vest/đầm tối màu sắc sảo, phong thái điềm đạm làm chủ cuộc chơi; cạnh bục luôn đặt chiếc cặp hồ sơ đen có khóa số.

### S01 · Phòng đấu giá tầng hầm — Đêm kín cửa (≈35s)

**Bối cảnh & neo không gian:** Phòng đấu giá tối sang trọng với bàn tròn/bàn dài đặt đèn bàn nhỏ, bục trưng bày có tủ kính chiếu sáng chiếc hộp kim loại tối màu ở trung tâm (đáy hộp có một đèn tí hon đang tắt), chiếc cặp hồ sơ đen cạnh bục và cửa ra vào cách âm phía sau.

**Ánh sáng & màu sắc:** Ánh đèn rọi tập trung vào tủ kính vật phẩm và ánh đèn bàn vàng dịu, phần còn lại chìm trong sắc tối trầm; tông đen – vàng ánh kim – xanh trầm tạo cảm giác bí mật, căng thẳng.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng đấu giá kín đáo dưới tầng hầm; Hoài Nam và Gia Huy ngồi ở hai phía đối diện quanh bàn, ánh mắt khóa chặt vào tủ kính trung tâm.

**Shot 2 (7s · Trung cảnh):** Minh Châu đứng cạnh bục trưng bày, giọng điềm tĩnh công bố mức giá khởi điểm; cạnh chân bục là chiếc cặp hồ sơ đen.

**MINH CHÂU:** "Giá khởi điểm đã mở. Mọi liên lạc ra ngoài phòng phải đi qua đường truyền của phiên."

**Shot 3 (6s · Cận cảnh):** Chiếc hộp kim loại tối màu nằm gọn trong tủ kính dưới ánh đèn rọi sắc nét; Hoài Nam chạm nhẹ khuy măng sét, nó sáng mờ một nhịp.

**Shot 4 (5s · Cận cảnh):** Gia Huy khẽ chạm tai nghe trong suốt, nụ cười hiếu thắng.

**Shot 5 (11s · Cận mặt & thoại):**

**GIA HUY:** "Tôi trả gấp đôi mức giá hiện tại. Thứ này thuộc về tôi."

**HOÀI NAM:** "Tiền nhiều chưa chắc đã giữ được thứ không thuộc về mình."

**[LỰA CHỌN 1: đáp trả Gia Huy thế nào?]**

* **1A** · Nâng giá dứt khoát để ép Gia Huy lộ giới hạn tài chính. → `S02_A` (đặt cờ GIA HUY ĐÃ LỘ CHỦ)
* **1B** · Dừng nâng giá, quan sát kỹ phản ứng của Gia Huy và Minh Châu. → `S02_B` (đặt cờ ĐÃ BẮT ĐƯỢC SÓNG)

### S02_A · Cuộc nâng giá nghẹt thở — Gia Huy xin thêm vốn (≈35s)

**Bối cảnh & neo không gian:** Giữ nguyên tủ kính vật phẩm ở trung tâm, bàn đấu giá với bảng số/tín hiệu và Minh Châu đứng bên bục.

**Ánh sáng & màu sắc:** Ánh sáng rọi tăng độ tương phản trên gương mặt hai người đấu giá khi con số đẩy lên đỉnh điểm.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hoài Nam liên tục giơ bảng nâng giá; Gia Huy ra tín hiệu nâng giá với nụ cười hiếu thắng, tin chắc mình đang dồn ép.

**Shot 2 (6s · Cận cảnh):** Khi con số vượt mức, Gia Huy đưa tay lên tai nghe và thì thầm xin thêm vốn; đường truyền của phiên ghi lại từng chữ, Minh Châu ngón tay khẽ gõ lên bục điều khiển.

**Shot 3 (6s · Trung cảnh):** Hoài Nam đặt bảng số xuống bàn, thôi nâng giá; vẻ mặt không đổi, ánh nhìn chuyển từ chiếc hộp sang Minh Châu một nhịp ngắn.

**Shot 4 (16s · Cận mặt & thoại):**

**GIA HUY:** "Cậu chùn bước rồi sao, Hoài Nam?"

**HOÀI NAM:** "Có những cái bẫy, để người khác trả tiền mua lấy thì thú vị hơn."

→ LỰA CHỌN 2.

### S02_B · Nhịp gõ bí mật — Hoài Nam dừng nâng giá (≈35s)

**Bối cảnh & neo không gian:** Giữ nguyên tủ kính vật phẩm ở trung tâm; Hoài Nam đặt bảng số xuống bàn, bàn tay chạm khuy măng sét.

**Ánh sáng & màu sắc:** Ánh đèn rọi hạ độ tương phản xuống gương mặt Hoài Nam, chỉ còn đèn đỏ nhỏ dưới đáy hộp phản qua kính.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hoài Nam dừng nâng giá; Gia Huy nâng tiếp, tin chắc mình đang thắng.

**Shot 2 (6s · Cận cảnh):** Minh Châu gõ ngón tay lên bục theo nhịp ba–hai; đèn đỏ tí hon dưới đáy hộp nháy cùng nhịp qua lớp kính, khuy măng sét của Hoài Nam rung theo.

**Shot 3 (6s · Trung cảnh):** Hoài Nam hỏi thẳng nguồn gốc món vật trước mặt mọi người.

**HOÀI NAM:** "Món này từ đâu ra, Minh Châu?"

**MINH CHÂU:** "Từ người cần nó bán gấp. Phiên này không hỏi tên."

**Shot 4 (16s · Cận mặt & thoại):**

**GIA HUY:** "Cậu chùn bước rồi sao, Hoài Nam?"

**HOÀI NAM:** "Có những cái bẫy, để người khác trả tiền mua lấy thì thú vị hơn."

**[LỰA CHỌN 2: lượt trả giá cuối]**

* **2A** · Nhường lượt trả giá cuối để Gia Huy tự chốt mức giá cao nhất. → `S03_A` (đặt cờ GIA HUY ĐÃ LỘ CHỦ)
* **2B** · Đòi kiểm tra chiếc hộp ngay tại hành lang trước khi bàn giao. → `S03_B` (đặt cờ ĐÃ BẮT ĐƯỢC SÓNG)

### S03_A · TWIST CHIẾC HỘP ĐỊNH VỊ — Hành lang bàn giao, Gia Huy mở hộp (≈40s)

**Bối cảnh & neo không gian:** Hành lang tối sang trọng nối từ phòng đấu giá ra khu vực bàn giao và cầu thang thoát hiểm, ánh đèn vách vàng nhạt hắt dọc lối đi.

**Ánh sáng & màu sắc:** Ánh đèn vách vàng trầm tương phản với bóng tối hành lang, làm bật lên sự đảo chiều khi chiếc hộp được mở ra.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Gia Huy chốt giá cuối, thì thầm vào tai nghe "Tôi chốt rồi" — đèn xanh trên bục điều khiển của Minh Châu nháy, đường truyền của phiên ghi lại lời hắn. Gia Huy ôm chiếc hộp thắng đấu giá bước ra hành lang với vẻ đắc thắng; Minh Châu xách chiếc cặp đen đi theo, trao biên nhận.

**Shot 2 (9s · Cận cảnh):** Gia Huy đặt hộp lên bàn kiểm soát, tự tay mở nắp: bên trong không phải hồ sơ gốc mà là thiết bị phát tín hiệu định vị đang nháy sáng đỏ, khiến Gia Huy sững sờ.

**Shot 3 (7s · Toàn cảnh):** Hoài Nam đứng ở đầu hành lang với phong thái ung dung, trong khi lối ra phía sau Gia Huy bị khóa lại.

**Shot 4 (17s · Cận mặt & thoại):**

**GIA HUY:** "Cái này là sao?! Bản hồ sơ đâu?!"

**MINH CHÂU:** "Hồ sơ gốc đang ở nơi an toàn. Còn chiếc hộp này vừa ghi lại chính xác vị trí của anh."

**[LỰA CHỌN 3: thiết bị đang nháy đỏ]**

* **3A** · Bước tới ghép máy thu của mình vào hộp trước khi Gia Huy kịp tắt. → `S04_A` (đặt cờ ĐÃ BẮT ĐƯỢC SÓNG)
* **3B** · Đứng yên, để Minh Châu xử lý. → `S04_B`

### S03_B · TWIST CHIẾC HỘP ĐỊNH VỊ — Hành lang bàn giao, hộp mở trước mặt hai người (≈40s)

**Bối cảnh & neo không gian:** Cùng hành lang bàn giao; theo luật phiên, hộp được mở ngay tại chỗ trước khi trao tay; Hoài Nam đứng sát bàn kiểm soát, Gia Huy đứng cạnh chiếc hộp.

**Ánh sáng & màu sắc:** Ánh đèn vách vàng trầm, đèn đỏ của thiết bị nháy rõ trên gương mặt Gia Huy.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Phiên chốt giá, Gia Huy thắng; ra tới hành lang, Hoài Nam đòi kiểm tra chiếc hộp. Minh Châu (xách chiếc cặp đen) gật đầu theo luật phiên và đặt hộp lên bàn kiểm soát; Gia Huy đứng cạnh, bực bội.

**Shot 2 (9s · Cận cảnh):** Nắp hộp mở: không phải hồ sơ gốc mà là thiết bị phát tín hiệu định vị nháy sáng đỏ; khuy măng sét của Hoài Nam rung đồng nhịp, Gia Huy sững sờ.

**Shot 3 (7s · Toàn cảnh):** Hoài Nam đứng ở đầu hành lang với phong thái ung dung, trong khi lối ra phía sau Gia Huy bị khóa lại.

**Shot 4 (17s · Cận mặt & thoại):**

**GIA HUY:** "Cái này là sao?! Bản hồ sơ đâu?!"

**MINH CHÂU:** "Hồ sơ gốc đang ở nơi an toàn. Còn chiếc hộp này vừa ghi lại chính xác vị trí của anh."

**[LỰA CHỌN 4: Gia Huy bị dồn]**

* **4A** · Ép Gia Huy gọi cho chủ để xác nhận, ghi âm qua đường truyền của phiên. → `S04_C` (đặt cờ GIA HUY ĐÃ LỘ CHỦ)
* **4B** · Chỉ giữ máy thu, không động tới Gia Huy. → `S04_D`

### S04_A · Hành lang bàn giao — Ghép máy thu vào hộp (≈35s)

**Bối cảnh & neo không gian:** Hành lang bàn giao, chiếc hộp đang mở nằm trên bàn kiểm soát, thiết bị định vị nháy đỏ; Hoài Nam ở bên trái bàn, Gia Huy bên phải với tay đang vươn tới công tắc nguồn.

**Ánh sáng & màu sắc:** Đèn vách vàng trầm chớp nhẹ; đèn đỏ của thiết bị hắt lên khuy măng sét bạc của Hoài Nam.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Hoài Nam úp khuy măng sét xuống cạnh thiết bị đúng lúc ngón tay Gia Huy chạm công tắc; khuy rung một nhịp dài, đèn đỏ nháy đồng nhịp: sóng đã khóa.

**Shot 2 (7s · Trung cảnh):** Gia Huy giật tay lại như bị bỏng, nhìn Hoài Nam rồi nhìn chiếc hộp.

**Shot 3 (21s · Cận mặt & thoại):**

**GIA HUY:** "Cậu đã biết trong đó có gì."

**HOÀI NAM:** "Tôi biết nó sẽ nói với tôi anh đi đâu. Ngoài chuyện đó ra, tôi không cần biết thêm."

**GIA HUY:** "Tắt nó đi!"

### S04_B · Hành lang bàn giao — Minh Châu xử lý thiết bị (≈35s)

**Bối cảnh & neo không gian:** Hành lang bàn giao, bàn kiểm soát có chiếc hộp đang mở và chiếc cặp đen của Minh Châu; Hoài Nam đứng lùi sau bàn, hai tay buông thõng.

**Ánh sáng & màu sắc:** Đèn vách vàng trầm; đèn đỏ thiết bị nháy chập chờn.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Minh Châu bước tới bàn, đặt tay lên thiết bị định vị; Hoài Nam đứng yên, khuy măng sét chưa chạm vào hộp.

**Shot 2 (7s · Cận cảnh):** Gia Huy gạt mạnh thiết bị khỏi bàn; nó rơi xuống sàn, đèn đỏ chập chờn rồi sáng lại yếu ớt.

**Shot 3 (21s · Cận mặt & thoại):**

**MINH CHÂU:** "Phiên này cấm động vào vật phẩm sau khi chốt giá. Anh vừa phạm luật, anh Huy."

**GIA HUY:** "Luật của cô thì ai thèm giữ. Cứ để nó nằm đó."

**HOÀI NAM:** "Để nó nằm đó. Còn chạy được thì nó vẫn chỉ đường."

### S04_C · Hành lang bàn giao — Cuộc gọi bị ghi lại (≈35s)

**Bối cảnh & neo không gian:** Hành lang bàn giao, bàn kiểm soát có chiếc hộp đang mở; bục điều khiển của Minh Châu đặt đường truyền phiên (đèn xanh báo đang ghi).

**Ánh sáng & màu sắc:** Đèn vách vàng trầm; đèn xanh nhỏ trên bục điều khiển, đèn đỏ thiết bị.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hoài Nam chỉ vào bục điều khiển: đường truyền phiên là liên lạc duy nhất ra ngoài, và Gia Huy buộc phải dùng nó.

**Shot 2 (7s · Cận cảnh):** Gia Huy đưa tay lên tai nghe, bấm gọi; đèn xanh trên bục điều khiển nhấp nháy: cuộc gọi được ghi lại.

**Shot 3 (21s · Cận mặt & thoại):**

**GIA HUY:** "Hộp có vấn đề. Em bị chặn ở tầng hầm. Anh nghe rõ không?"

**GIỌNG TRONG TAI NGHE:** "Giữ nguyên vị trí. Đừng mở thêm gì."

**HOÀI NAM:** "Cảm ơn. Câu đó đủ rồi."

### S04_D · Hành lang bàn giao — Giữ máy thu, im lặng (≈35s)

**Bối cảnh & neo không gian:** Hành lang bàn giao, chiếc hộp mở trên bàn kiểm soát; Hoài Nam đứng cạnh bàn, tay đặt hờ lên khuy măng sét; Gia Huy đứng đối diện.

**Ánh sáng & màu sắc:** Đèn vách vàng trầm; bóng hai người đổ dài lên tường.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hoài Nam không nói gì, chỉ giữ khuy măng sét sát cạnh thiết bị; khuy rung đều theo nhịp đèn đỏ.

**Shot 2 (7s · Cận cảnh):** Gia Huy nghiến răng, tay đưa lên tai nghe rồi hạ xuống, như tính xem có nên liên lạc hay không.

**Shot 3 (21s · Cận mặt & thoại):**

**GIA HUY:** "Cậu giữ nó thì được gì? Một chiếc hộp rỗng và một cái máy rung."

**HOÀI NAM:** "Tôi giữ nhịp. Anh cứ đứng đó, nhịp sẽ tự nói."

### S05 · Hành lang bàn giao — Không có sóng (≈35s)

**Bối cảnh & neo không gian:** Hành lang tối, cánh cửa thoát phía sau Gia Huy đã khóa, chiếc cặp hồ sơ đen đặt trên bàn kiểm soát cạnh Minh Châu.

**Ánh sáng & màu sắc:** Đèn vách vàng nhạt chớp nhẹ, đèn đỏ của thiết bị là nguồn sáng ấm duy nhất.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Gia Huy giật mạnh tay nắm cánh cửa thoát, không nhúc nhích.

**Shot 2 (7s · Cận cảnh):** Màn hình điện thoại của Gia Huy hiện "Không có tín hiệu".

**Shot 3 (7s · Trung cảnh):** Minh Châu đặt tay lên khóa số chiếc cặp đen nhưng chưa mở.

**Shot 4 (14s · Cận mặt & thoại):**

**HOÀI NAM:** "Dưới này không có sóng, anh Huy. Chỉ còn sóng của chiếc hộp."

**GIA HUY:** "Các người nghĩ mình chơi được ván này sao?"

### S06 · Chân cầu thang lên mặt đất — Hai kết nối (≈35s)

**Bối cảnh & neo không gian:** Lối cầu thang dẫn lên khu vực sảnh sáng đèn phía trên, bàn kiểm soát ở chân cầu thang, chiếc hộp đặt trên bàn, máy tính bảng của Minh Châu hiện bản đồ.

**Ánh sáng & màu sắc:** Ánh sáng trắng ấm từ lối lên phía trên hòa cùng sắc tối của tầng hầm.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Minh Châu nhập mã mở khóa cánh cửa thoát đã khóa từ đầu phiên; ba người đi qua, tới chân cầu thang, ánh sáng rõ nét phía trên.

**Shot 2 (7s · Cận cảnh):** Máy tính bảng của Minh Châu: chấm đỏ của chiếc hộp ở chân cầu thang, góc màn hình ghi "KẾT NỐI: 2" và một chấm đỏ thứ hai nhấp nháy xa tận bến cảng.

**Shot 3 (6s · Cận cảnh):** Hoài Nam nhìn chấm đỏ thứ hai rồi quay sang Gia Huy.

**Shot 4 (15s · Cận mặt & thoại):**

**MINH CHÂU:** "Chiếc hộp không chỉ phát đi. Ở đầu bên kia có người đang nghe."

**HOÀI NAM:** "Vậy là chủ của anh Huy đang theo dõi từng lời ta nói."

**[LỰA CHỌN 5: dứt ván thế nào?]**

* **5A** · Thu hồi dữ liệu từ thiết bị định vị và lời khai đã ghi, dứt điểm Gia Huy. → `S07_A` *(cần cờ ĐÃ BẮT ĐƯỢC SÓNG: đi 1B, 2B hoặc 3A; và cờ GIA HUY ĐÃ LỘ CHỦ: đi 1A, 2A hoặc 4A; locked: "Chưa đủ địa chỉ và lời khai")*
* **5B** · Để Minh Châu công bố danh sách kẻ đứng sau từ hồ sơ gốc. → `S07_B`
* **5C** · Dùng chính chiếc hộp làm đòn bẩy trao đổi với Gia Huy. → `S07_C`

### S07_A · Cầu thang lên mặt đất — KẺ XOAY VÁN BÀI (≈35s)

**Bối cảnh & neo không gian:** Lối cầu thang lên mặt đất, cửa ra phía trên mở ánh sáng rõ nét; chiếc hộp nằm gọn trên bàn kiểm soát, thiết bị định vị đã tháo ra.

**Ánh sáng & màu sắc:** Ánh sáng trắng ấm từ lối lên phía trên hòa cùng sắc tối của tầng hầm, khép lại cuộc chơi ngầm.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Cửa thoát tầng hầm mở ra ánh sáng rõ nét; Hoài Nam bước lên phía trên, để lại Gia Huy đứng sững dưới chân cầu thang.

**Shot 2 (6s · Trung cảnh):** Minh Châu khép lại hồ sơ phiên đấu giá, thần thái bình thản và dứt khoát; địa chỉ của chấm đỏ thứ hai và giọng Gia Huy trong bản ghi khớp với cái tên bị gạch đầu danh sách trong bản gốc.

**Shot 3 (6s · Cận cảnh):** Ánh mắt sắc bén của Hoài Nam khép lại cuộc đấu trí ngầm.

**Shot 4 (16s · Toàn cảnh chậm & thoại):**

**HOÀI NAM:** "Anh mua đắt nhất đêm nay, Huy. Giá là cái tên của chính ông chủ anh."

**MINH CHÂU:** "Phan Đình Thạnh, biệt thự bến cảng. Tín hiệu, bản ghi và bản gốc khớp từng chữ."

### S07_B · Cầu thang lên mặt đất — CÒN BÀI MỚI (≈30s)

**Bối cảnh & neo không gian:** Chân cầu thang, bàn kiểm soát, bản gốc mở trên bàn; máy tính bảng hiện bản đồ.

**Ánh sáng & màu sắc:** Ánh sáng trắng ấm từ trên, màn hình máy tính bảng ánh xanh lạnh.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Minh Châu mở chiếc cặp đen, rút bản gốc: danh sách năm cái tên công ty bình phong; dòng đầu bị gạch kín.

**Shot 2 (8s · Cận cảnh):** Chấm đỏ thứ hai trên máy tính bảng rời bến cảng, trượt dần ra biển.

**Shot 3 (15s · Cận mặt & thoại):**

**MINH CHÂU:** "Năm cái tên, đủ để đóng cửa năm công ty bình phong. Cái tên đầu đã bị gạch từ trước khi hồ sơ đến tay tôi."

**HOÀI NAM:** "Vậy hắn không phải kẻ đứng sau. Hắn chỉ đứng trước một kẻ khác."

### S07_C · Chân cầu thang — ĐỔI HỘP MẤT DẤU (≈30s)

**Bối cảnh & neo không gian:** Chân cầu thang, bàn kiểm soát, chiếc hộp trong tay Gia Huy; ánh sáng từ lối lên phía trên hắt xuống.

**Ánh sáng & màu sắc:** Ánh sáng trắng ấm lạnh dần khi tín hiệu tắt.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hoài Nam đẩy chiếc hộp qua bàn, đòi đổi lấy tên chủ; Gia Huy cầm hộp.

**Shot 2 (8s · Cận cảnh):** Gia Huy bẻ gãy thiết bị định vị, ném xuống cống; chấm đỏ trên máy tính bảng tắt.

**Shot 3 (15s · Cận mặt & thoại):**

**GIA HUY:** "Cậu vừa tự tay trả lại tôi thứ duy nhất giữ tôi ở đây."

**MINH CHÂU:** "Hồ sơ gốc vẫn còn. Nhưng nơi ẩn náu của hắn thì hết dấu rồi."

### CÁC KẾT CỤC

#### END_KE_XOAY_VAN_BAI · ENDING 1 – Kẻ Xoay Ván Bài *(True)*

*Cách đạt:* `S06` → chọn 5A, cần cờ ĐÃ BẮT ĐƯỢC SÓNG (đi 1B, 2B hoặc 3A) và cờ GIA HUY ĐÃ LỘ CHỦ (đi 1A, 2A hoặc 4A) → `S07_A`. Hoài Nam và Minh Châu lật ngược hoàn toàn ván đấu giá, biến kẻ mua đắt thành kẻ lộ diện. *Gợi ý chơi lại:* nhặt lá cờ còn thiếu ở các lựa chọn 1–4 (cờ sóng: 1B/2B/3A; cờ lời khai: 1A/2A/4A).

**Lời dẫn (VO / Dòng kết):** "Kẻ đứng sau tưởng mình mua được sự im lặng. Hóa ra hắn đã trả tiền để chỉ đường cho chính mình."

#### END_CON_BAI_MOI · ENDING 2 – Còn Bài Mới *(Bittersweet)*

*Cách đạt:* `S06` → chọn 5B (mở với mọi tổ hợp cờ) → `S07_B`. Phiên đấu giá khép lại nhưng chấm đỏ thứ hai mở ra một mục tiêu lớn hơn. *Gợi ý chơi lại:* nhặt đủ hai cờ rồi chọn 5A.

**Lời dẫn (VO / Dòng kết):** "Có những ván bài khép lại chỉ để lộ ra bàn bài lớn hơn."

#### END_DOI_HOP_MAT_DAU · ENDING 3 – Đổi Hộp Mất Dấu *(Bad)*

*Cách đạt:* `S06` → chọn 5C (mở với mọi tổ hợp cờ) → `S07_C`. Gia Huy phá thiết bị, kẻ đứng sau đổi chỗ ẩn náu. *Gợi ý chơi lại:* từ `S06`, chọn 5A hoặc 5B.

**Lời dẫn (VO / Dòng kết):** "Con bài duy nhất đang dẫn đường đã bị đổi lấy một lời hứa rỗng."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**

* Thêm 2 cờ: `bat_duoc_song` (1B, 2B, 3A) và `gia_huy_lo_chu` (1A, 2A, 4A), đọc ở 5A (cần cả hai). 1A/1B rẽ sang `S02_A`/`S02_B` khác nhau, 2A/2B rẽ sang `S03_A`/`S03_B` khác nhau (Gia Huy tự mở hộp / hộp mở ngay trước mặt hai người).
* Giảm từ 3 xuống 2 lựa chọn mỗi nút ở LỰA CHỌN 1 và 2: ý "đặt câu hỏi trực diện về nguồn gốc" (1C) chuyển thành thoại trong `S02_B`; ý "ra tín hiệu riêng cho Minh Châu" (2C) đã có sẵn từ cái gõ nhịp ở `S02_B` và `S01`. LỰA CHỌN 5 giữ 3 phương án như 3A/3B/3C của bản gốc.
* Sửa mâu thuẫn 2B: bản gốc cho phép "kiểm tra hộp trước bàn giao" nhưng vẫn mở hộp lần đầu ở `S03`; nay kiểm tra diễn ra đúng tại hành lang trước bàn giao (`S03_B`).
* Đặt trước khi dùng: khuy măng sét máy thu (`S01`), tai nghe của Gia Huy (`S01`), chiếc cặp hồ sơ đen của Minh Châu (`S01`), luật "mọi liên lạc qua đường truyền của phiên" (`S01`), đèn đáy hộp và kết nối thứ hai trên máy tính bảng (`S02_B`, `S06`).
* Danh tính kẻ đứng sau được nêu: Phan Đình Thạnh (chỉ ở `END_KE_XOAY_VAN_BAI`). `END_CON_BAI_MOI` có hình: chấm đỏ thứ hai rời bến cảng.
* Bỏ câu "người thắng không có ý định giữ chiếc hộp" (mâu thuẫn với cảnh Gia Huy ôm hộp); Gia Huy nay mua giúp chủ.
* Thêm `END_DOI_HOP_MAT_DAU` (Bad, 5C). Mỗi lựa chọn 3A/3B/4A/4B có cảnh hệ quả riêng `S04_A`–`S04_D` (khóa sóng / thiết bị bị gạt rơi / cuộc gọi bị ghi / giữ nhịp rung), rồi cùng về `S05` (không có sóng). Thêm `S05` và `S06` (bối cảnh C, cầu thang); đường chơi 7 cảnh thay vì 4. Khung hình ≤ 2 nhân vật có tên cho mọi shot cận/trung; cảnh hành lang có 3 nhân vật chỉ ở cú toàn cảnh. Mã cảnh kết là `S07_A/B/C`.
* Bỏ "Prompt AI" của bản gốc.

**Thời lượng ước tính theo đường:** mọi đường đi qua 7 cảnh: S01 35 + S02 35 + S03 40 + S04 35 + S05 35 + S06 35 = 215s, cộng cảnh kết (5A 35s, 5B 30s, 5C 30s); ngắn nhất ≈ 245s (5B/5C), trung vị ≈ 245s, dài nhất ≈ 250s (5A) — trong khoảng 180–480s. Tổng sản xuất: 14 cảnh + 3 kết = 17.

**Sửa logic (vòng kiểm tra):**
* Thẻ tập: sửa nhãn bối cảnh (B gồm S03–S05, C gồm S06–S07; trước ghi nhầm "S06, S06").
* `S03_A`: cờ `gia_huy_lo_chu` đặt ở 2A trước đó không có cảnh nào cho thấy cuộc gọi bị ghi → thêm Gia Huy báo "Tôi chốt rồi" qua đường truyền phiên, đèn xanh ghi âm; đưa chiếc cặp đen và bàn kiểm soát vào hành lang (`S03_A`, `S03_B`) vì `S04_*`/`S05` dùng tới.
* `S02_A`: Gia Huy nói "Cậu chùn bước" trong khi Hoài Nam đang nâng giá liên tục → thêm Hoài Nam đặt bảng xuống ở Shot 3. `S03_B`: ghi rõ Gia Huy đã thắng phiên (2B không phải lượt trả giá).
* `S06`: cửa thoát khóa ở `S05` nhưng mở sẵn ở `S06` → Minh Châu nhập mã mở khóa. `S07_A`: Gia Huy "trong hành lang tối" → dưới chân cầu thang; `S07_C`: "cửa phía trên vẫn đóng" mâu thuẫn `S06` → ánh sáng từ lối lên.
* `S07_A` vs `S07_B`: S07_B nói tên đầu bản gốc đã bị gạch, S07_A nói bản gốc "khớp" → S07_A nay khớp với dấu gạch (địa chỉ + bản ghi suy ra tên).
* `S02_A`: thêm "→ LỰA CHỌN 2" (khối lựa chọn nằm ở cuối `S02_B`). Gợi ý chơi lại của kết True sửa theo mã cờ thật.

**Điểm lệch:** 5B và 5C mở với mọi tổ hợp cờ (chỉ 5A đọc cờ); tổ hợp "không có cờ nào" không thể đạt `S06`. Hoài Nam đã đồng minh với Minh Châu từ trước phiên, nên lựa chọn là cách chơi chứ không phải việc tin ai.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 / LỰA CHỌN 4 — chỉ khác ở cờ nhặt thêm, cùng dẫn về `S05`.

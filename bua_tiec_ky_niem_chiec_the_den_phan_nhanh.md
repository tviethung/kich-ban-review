# KỊCH BẢN PHÂN NHÁNH — BỮA TIỆC KỶ NIỆM & CHIẾC THẺ ĐEN (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `bua_tiec_ky_niem_chiec_the_den.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Đô thị hiện đại, nhân vật tên Việt, tiền đồng (bản gốc chưa ghi thành phố, tiền tệ) |
| Thể loại · cơ chế | Tình cảm – vả mặt hào môn · Lâm yêu Vy ba năm, âm thầm giữ hợp đồng cung ứng nuôi công ty nhà họ Vũ nhưng giấu thân phận Chủ tịch; đúng ngày kỷ niệm Vy khoác tay Khải (tình nhân giàu rởm) và khinh miệt anh trước khách khứa. Cái giá: cắt đứt đến đâu — và có nuốt lời trả thù vào lòng hay không |
| Chế độ trạng thái | `free` |
| Bối cảnh chính | A: Phòng VIP nhà hàng sang trọng (bàn tiệc dài, đèn chùm, cửa đôi gỗ/kính) · B: Hành lang thảm đỏ ngoài phòng VIP · C: Sảnh cửa chính nhà hàng / xe chờ sẵn |
| Nhân vật | `lam` Lâm (sơ mi/áo khoác tối giản, điềm tĩnh; Chủ tịch giấu thân phận) · `vy` Vy (váy dạ hội sang trọng, kiêu kỳ; con gái nhà họ Vũ) · `khai` Khải (vest sáng bóng bẩy, khoe mẽ; giàu rởm) · `quan_ly` Quản lý nhà hàng (vai phụ, vest đen; xuất hiện từ S03) |
| Đạo cụ neo | Hộp bánh kem (S01) · tờ tiền lẻ nhàu (S01 → S07) · thẻ đen kim loại (mép ló ở túi áo Lâm từ S01; đặt lên bàn ở S02_B) |
| Cờ | `da_cat_hop_dong_vu=true` (ĐÃ CẮT HỢP ĐỒNG NHÀ HỌ VŨ): đặt ở 1A, đọc ở ô kiểm tra kết cục · `khai_bi_siet_no=true` (KHẢI BỊ SIẾT NỢ): đặt ở 2A, đọc ở 3C và ở ô kiểm tra kết cục — gợi ý khóa 3C: "Khải chưa bị siết nợ, chưa có lời khai" / "Khải hasn't been called in, so there is no statement" |
| Cờ là gì? | ĐÃ CẮT HỢP ĐỒNG NHÀ HỌ VŨ = Lâm đã rút khoản hợp đồng cung ứng anh giữ cho công ty gia đình Vy. KHẢI BỊ SIẾT NỢ = Lâm đã ra lệnh siết khoản vay của Khải ngay tại bàn tiệc |
| Kết cục | `END_CAT_DUT` (True, cần cả hai cờ + chọn 4A) · `END_SOI_DAY_DO_DANG` (Bittersweet, thêm mới: chọn 4A khi thiếu ít nhất một cờ) · `END_BAO_THU` (Bad, chọn 4B) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Tiệc kỷ niệm · Vy khoác tay Khải · hộp bánh đổ, tờ tiền rơi"] --> C1{"LỰA CHỌN 1: Vy hất tay, bánh đổ?"}
    C1 -->|"1A · Im lặng nhặt bánh, gọi cắt hợp đồng nhà họ Vũ (đặt cờ ĐÃ CẮT HỢP ĐỒNG NHÀ HỌ VŨ)"| S2A["S02_A · A: Lâm gọi điện giữa tiệc · Vy nghe tên nhà mình"]
    C1 -->|"1B · Đặt thẻ đen lên bàn"| S2B["S02_B · A: Khải bảo thẻ giả · Vy bẻ không gãy"]
    S2A --> S3["S03 · A: Quản lý cúi chào Chủ tịch · khoản vay thuộc tập đoàn Lâm"]
    S2B --> S3
    S3 --> C2{"LỰA CHỌN 2: Xử Khải thế nào?"}
    C2 -->|"2A · Yêu cầu quản lý siết nợ ngay tại bàn (đặt cờ KHẢI BỊ SIẾT NỢ)"| S4A["S04_A · A: Khải bị đưa đi ngay tại bàn"]
    C2 -->|"2B · Bỏ mặc cặp đôi, bước ra cửa"| S4B["S04_B · B: Lâm rời phòng · Khải lẩn ra cửa phụ"]
    S4A --> S5["S05 · B: Hành lang · Vy níu tay: Em sai rồi, Quá muộn rồi"]
    S4B --> S5
    S5 --> C3{"LỰA CHỌN 3: Vy đang níu tay?"}
    C3 -->|"3A · Dứt khoát bước đi"| S6A["S06_A · B: Lâm đi hết hành lang, không ngoái lại"]
    C3 -->|"3B · Dừng lại, cảnh cáo một câu"| S6B["S06_B · B: Lâm quay lại cảnh cáo Vy"]
    C3 -->|"3C · Xem lời khai của Khải (cần cờ KHẢI BỊ SIẾT NỢ: đi 2A)"| S6C["S06_C · B: Quản lý đưa hồ sơ Khải · Vy tái mặt"]
    S6A --> S7["S07 · C: Sảnh cửa chính · Vy gục xuống · xe chờ sẵn"]
    S6B --> S7
    S6C --> S7
    S7 --> C4{"LỰA CHỌN 4: Bước tới cửa xe?"}
    C4 -->|"4A · Hất tay Vy ra, lên xe không ngoái lại"| S8A["S08_A · C: Lâm hất tay Vy khỏi gấu áo · lên xe"]
    C4 -->|"4B · Dừng lại, thề bắt cô trả giá"| S8B["S08_B · C: Lâm quay lại nói lời thề với Vy"]
    S8A --> CHK{"Kiểm tra: cờ nào đang có?"}
    S8B --> E3(["ENDING 3 · Báo Thù"])
    CHK -->|"Cả 1A và 2A"| E1(["ENDING 1 · Cắt Đứt"])
    CHK -->|"Thiếu 1A hoặc thiếu 2A"| E2(["ENDING 2 · Sợi Dây Dở Dang"])
```

---

### Tuyến nhân vật

Mở đầu / Tóm tắt: Lâm yêu Vy ba năm, âm thầm hỗ trợ gia đình Vy vượt khó nhưng giấu kín thân phận Chủ tịch tập đoàn nắm giữ chuỗi nhà hàng và tài chính lớn. Đến ngày kỷ niệm, Vy lại khoác tay Khải (tình nhân giàu rởm) và quay sang khinh miệt Lâm ngay trước mặt khách khứa.

Nhân vật & tạo hình: Lâm (sơ mi/áo khoác tối giản, vẻ điềm tĩnh), Vy (váy dạ hội sang trọng, vẻ kiêu kỳ), Khải (vest sáng màu bóng bẩy, điệu bộ khoe mẽ), Quản lý nhà hàng (vest đen).

### S01 · Bữa tiệc tối — Phòng VIP nhà hàng sang trọng (35s)

**Bối cảnh & neo không gian:** Phòng VIP bàn tiệc dài trải khăn trắng, ly rượu vang, nến và hộp bánh kem đặt ở rìa bàn; cửa đôi gỗ/kính dẫn ra sảnh phía sau.

**Ánh sáng & màu sắc:** Đèn chùm vàng ấm sang trọng, ánh sáng dịu rọi mặt bàn, tông vàng – trắng – đen.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Bàn tiệc kỷ niệm ba năm đông người; Vy khoác tay Khải đang cười nói khoe "dự án" mới; Lâm đứng cạnh bàn cầm hộp bánh kem nhỏ cắm nến.

**Shot 2 (8s · Trung cảnh):** Vy hất tay làm hộp bánh nghiêng; một tờ tiền lẻ nhàu rơi xuống mặt bàn — cô ném nó như tiền boa: "Lấy mà mua cái bánh khác."

**Shot 3 (7s · Cận cảnh):** Hộp bánh đổ lệch, kem lem lên tờ tiền; trong túi áo khoác Lâm, mép một tấm thẻ kim loại đen ló ra dưới ánh đèn.

**Shot 4 (13s · Cận mặt & thoại):**

**LÂM:** "Cô chắc chắn chứ?"

**VY:** "Anh có gì mà so với Khải?"

**[LỰA CHỌN 1: Vy hất tay, bánh đổ?]**
* **1A** · Im lặng nhặt bánh, gọi điện cắt hợp đồng cung ứng nhà họ Vũ (đặt cờ ĐÃ CẮT HỢP ĐỒNG NHÀ HỌ VŨ) → `S02_A`
* **1B** · Đặt chiếc thẻ đen lên bàn; Khải cười nhạo bảo thẻ giả, Vy định bẻ gãy → `S02_B`

### S02_A · Cuộc gọi giữa tiệc — Phòng VIP (30s)

**Bối cảnh & neo không gian:** Như S01; Lâm quỳ nhặt hộp bánh, tờ tiền nhàu vẫn nằm trên mặt bàn, điện thoại áp tai.

**Ánh sáng & màu sắc:** Đèn chùm ấm, tương phản sáng trên gương mặt đắc ý của Khải và ánh mắt lạnh của Lâm.

**Shot & góc quay:**

**Shot 1 (8s · Cận cảnh):** Lâm bấm một số quen thuộc trong khi tay kia đặt hộp bánh ngay ngắn lên bàn.

**Shot 2 (10s · Trung cảnh & thoại):**

**LÂM:** "Hủy hợp đồng cung ứng của công ty nhà họ Vũ. Từ đêm nay. Ba năm nay tôi giữ nó."

**KHẢI:** "Gọi cho ai thế, mẹ à? Diễn kịch cũng phải có kịch bản chứ."

**Shot 3 (12s · Cận mặt):** Nụ cười của Vy khựng lại khi nghe đúng họ nhà mình; cô nhìn Lâm, rồi nhìn tờ tiền nhàu dưới ly rượu.

### S02_B · Chiếc thẻ đen — Phòng VIP (35s)

**Bối cảnh & neo không gian:** Như S01; Lâm đặt tấm thẻ kim loại đen cạnh hộp bánh đổ, thẻ nằm trên lớp kem.

**Ánh sáng & màu sắc:** Ánh đèn chùm phản chiếu một vệt lạnh trên mặt thẻ.

**Shot & góc quay:**

**Shot 1 (8s · Cận vật thể):** Tấm thẻ đen đặt xuống mặt bàn, ngón tay Lâm không rời nó.

**Shot 2 (12s · Trung cảnh & thoại):**

**KHẢI:** "Thẻ giả. In ở đâu mà nhìn cũng ra dáng thế?"

**VY:** "Để em bẻ cho anh ta thấy."

**Shot 3 (15s · Cận cảnh):** Vy cầm thẻ gập đôi; thẻ kim loại không cong, mép cứa vào ngón tay cô; cô thảng thốt buông xuống bàn. Qua khe cửa đôi, một bóng vest đen khựng lại khi thấy tấm thẻ.

### S03 · Cú vả mặt giữa tiệc — Phòng VIP (30s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn tiệc, hộp bánh lem kem, tờ tiền nhàu và cửa đôi phía sau; Lâm đứng bên bàn, tấm thẻ đen nằm trong túi áo anh (nếu đã đặt lên bàn ở 1B thì anh đã cất lại). Quản lý vào vì nhận cuộc gọi của Lâm (1A) hoặc vì đã thấy tấm thẻ qua khe cửa (1B).

**Ánh sáng & màu sắc:** Giữ ánh đèn vàng ấm, đẩy tương phản sáng trên gương mặt đắc ý của Khải và ánh mắt lạnh của Lâm.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh từ góc cửa):** Cửa phòng mở bật, quản lý nhà hàng vest đen bước nhanh vào, cúi rạp trước Lâm.

**Shot 2 (8s · Cận cảnh):** Quản lý cúi đầu gọi "Chủ tịch"; Khải và Vy sững sờ.

**Shot 3 (16s · Trung cảnh & thoại):**

**QUẢN LÝ:** "Thưa Chủ tịch. Nhà hàng này, và khoản vay 'dự án' của ngài Khải, đều thuộc tập đoàn của ngài."

**KHẢI:** "Ông nói... cái gì?"

**[LỰA CHỌN 2: Xử Khải thế nào?]**
* **2A** · Yêu cầu quản lý siết nợ Khải ngay tại bàn tiệc (đặt cờ KHẢI BỊ SIẾT NỢ) → `S04_A`
* **2B** · Bỏ mặc cặp đôi đang bàng hoàng, bước thẳng ra cửa → `S04_B`

### S04_A · Siết nợ tại bàn — Phòng VIP (30s)

**Bối cảnh & neo không gian:** Như S03; hai bảo vệ đứng sau quản lý, bản thông báo đáo hạn đặt trên khăn trắng cạnh hộp bánh lem kem.

**Ánh sáng & màu sắc:** Đèn chùm giữ ấm nhưng mặt Khải tái xanh.

**Shot & góc quay:**

**Shot 1 (8s · Cận vật thể):** Quản lý đặt bản thông báo đáo hạn trước mặt Khải; số tiền in đỏ.

**Shot 2 (10s · Trung cảnh):** Khải vùng dậy, hai bảo vệ giữ hai bên vai; anh ta bị mời đi làm việc về khoản nợ.

**Shot 3 (12s · Cận mặt & thoại):**

**KHẢI:** "Vy! Nói gì đi chứ, cứu anh!"

Vy bấu tay vào mép bàn, không đáp; Lâm quay lưng đi ra cửa đôi.

### S04_B · Lâm rời phòng — Phòng VIP → hành lang (30s)

**Bối cảnh & neo không gian:** Từ cửa đôi phòng VIP ra hành lang; quản lý đi nhanh bên cạnh Lâm, phía sau Khải thì thầm vào điện thoại.

**Ánh sáng & màu sắc:** Ấm trong phòng chuyển lạnh dần khi bước ra hành lang.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Lâm bước qua cửa đôi không ngoái lại; Khải vội bắt điện thoại gọi người, giọng run.

**Shot 2 (9s · Cận cảnh & thoại):**

**QUẢN LÝ:** "Thưa Chủ tịch, có cần giữ ngài Khải lại không ạ?"

Lâm không trả lời, chỉ khẽ lắc đầu.

**Shot 3 (13s · Toàn cảnh):** Khải kéo vội áo vest, lẩn ra cửa phụ khi quản lý còn chờ lệnh; Vy bật dậy chạy theo Lâm.

### S05 · Níu tay — Hành lang ngoài phòng VIP (30s)

**Bối cảnh & neo không gian:** Hành lang thảm đỏ/đá hoa cương ngoài phòng VIP, cửa phòng khép hờ, ánh đèn hành lang kéo dài; quản lý đã theo Lâm ra, đứng cách vài bước (hai bảo vệ ở lại lo Khải nếu đã 2A).

**Ánh sáng & màu sắc:** Đèn hắt tường vàng nhạt, sắc lạnh hơn bên trong tiệc.

**Shot & góc quay:**

**Shot 1 (7s · Lia máy ngang):** Vy chạy theo, giày cao gót gõ trên đá, níu tay áo Lâm, gương mặt hoảng hốt.

**Shot 2 (9s · Cận tay):** Bàn tay Vy bấu chặt cổ tay áo Lâm, run lên; tay kia cô nắm tờ tiền nhàu dính kem nhặt vội từ bàn.

**Shot 3 (14s · Cận mặt & thoại):**

**VY:** "Anh ơi, em sai rồi..."

**LÂM:** "Quá muộn rồi."

**[LỰA CHỌN 3: Vy đang níu tay?]**
* **3A** · Dứt khoát bước đi, không ngoái lại → `S06_A`
* **3B** · Dừng lại, cảnh cáo một câu trước khi rời đi → `S06_B`
* **3C** · Hỏi quản lý lời khai của Khải trước mặt Vy (cần cờ KHẢI BỊ SIẾT NỢ: đi 2A) → `S06_C` · *locked: "Khải chưa bị siết nợ, chưa có lời khai."*

### S06_A · Không ngoái lại — Hành lang (30s)

**Bối cảnh & neo không gian:** Như S05; đoạn hành lang cuối dẫn về sảnh, quản lý giữ cửa kính.

**Ánh sáng & màu sắc:** Ánh vàng nhạt cuối hành lang, bóng Lâm kéo dài trên thảm đỏ.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Lâm bước thẳng về cuối hành lang; tiếng giày Vy chậm dần phía sau.

**Shot 2 (8s · Cận cảnh):** Bàn tay Vy trượt khỏi cổ tay áo anh, rơi xuống.

**Shot 3 (12s · Trung cảnh):** Quản lý mở cánh cửa kính ra sảnh; Lâm không nói gì, chỉ gật nhẹ.

### S06_B · Một câu cảnh cáo — Hành lang (30s)

**Bối cảnh & neo không gian:** Như S05; Lâm dừng giữa hành lang, quay nửa người lại.

**Ánh sáng & màu sắc:** Đèn tường hắt một nửa gương mặt Lâm vào bóng tối.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Lâm quay nửa người, nhìn thẳng Vy, giọng thấp.

**Shot 2 (10s · Cận mặt & thoại):**

**LÂM:** "Hôm nay tôi chỉ lấy lại phần của tôi. Đừng bước đến trước mặt tôi lần nữa."

**Shot 3 (12s · Cận cảnh):** Vy nuốt tiếng nấc, môi run; Lâm quay đi, bước về phía sảnh.

### S06_C · Hồ sơ của Khải — Hành lang (35s)

**Bối cảnh & neo không gian:** Như S05; quản lý đứng bên Lâm, trên tay một máy tính bảng sáng màn hình.

**Ánh sáng & màu sắc:** Ánh lạnh của màn hình hắt lên mặt Vy.

**Shot & góc quay:**

**Shot 1 (9s · Cận vật thể):** Quản lý đưa tablet: hồ sơ "dự án" của Khải toàn số rỗng; khoản vay của anh ta được chi vào những món quà tặng Vy.

**Shot 2 (10s · Cận mặt):** Vy đọc, mặt tái dần; tay còn lại vẫn nắm tờ tiền lẻ nhàu.

**Shot 3 (16s · Trung cảnh & thoại):**

**QUẢN LÝ:** "Ngài Khải vừa khai cô Vy chính là người đề nghị vay để 'có mặt mũi với bạn bè'."

**VY:** "Em... em không biết..."

**LÂM:** "Cô được mua bằng tiền của chính mình, và vẫn không biết."

### S07 · Hậu quả — Sảnh cửa chính nhà hàng / Xe chờ sẵn (30s)

**Bối cảnh & neo không gian:** Sảnh ra vào kính lớn nhìn ra đường đêm, xe sang đỗ chờ sẵn bên ngoài.

**Ánh sáng & màu sắc:** Đèn sảnh ấm tương phản với đèn đường/đèn xe ngoài kính.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Vy gục xuống giữa sảnh, trong tay vẫn còn nắm tờ tiền nhàu; quanh cô không còn bóng dáng Khải.

**Shot 2 (9s · Trung cảnh):** Lâm bước tới cửa xe; tài xế mở cửa sau.

**Shot 3 (12s · Cận mặt):** Vy lê theo ra tới cửa xe, giơ tay chạm gấu áo Lâm; anh dừng một nhịp bên cửa xe.

**[LỰA CHỌN 4: Bước tới cửa xe?]**
* **4A** · Hất tay Vy ra, bước lên xe không ngoái lại → `S08_A` → ô kiểm tra cờ (đọc 1A và 2A)
* **4B** · Dừng lại, nói: "Thứ cô chọn hôm nay, tôi sẽ khiến cô trả giá gấp mười." → `S08_B` → `END_BAO_THU`

### S08_A · Hất tay — Sảnh cửa chính / Xe chờ (30s)

**Bối cảnh & neo không gian:** Bên cửa xe sang ngoài sảnh kính; tờ tiền nhàu rơi từ tay Vy xuống nền đá.

**Ánh sáng & màu sắc:** Đèn xe quét ngang, ánh đèn sảnh ấm phía sau lưng Vy.

**Shot & góc quay:**

**Shot 1 (9s · Cận tay):** Vy nắm gấu áo Lâm; anh gỡ từng ngón tay, rồi hất tay cô ra dứt khoát.

**Shot 2 (9s · Cận vật thể):** Tờ tiền lẻ nhàu rơi khỏi bàn tay Vy xuống nền đá, kem bánh khô lại trên mép.

**Shot 3 (12s · Trung cảnh):** Tài xế đóng cửa sau khi Lâm ngồi vào; ánh mắt anh khép lại cuộc tình, không ngoái lại.

### S08_B · Lời thề — Sảnh cửa chính / Xe chờ (30s)

**Bối cảnh & neo không gian:** Như S08_A; Lâm đứng ở bậc cuối trước cửa xe, quay hẳn người lại phía Vy đang quỳ dưới chân bậc thềm.

**Ánh sáng & màu sắc:** Đèn xe dựng bóng Lâm cao đổ lên người Vy.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Lâm dừng một nhịp bên cửa xe, rồi quay lại, ánh mắt lạnh hẳn.

**Shot 2 (9s · Cận mặt & thoại):**

**LÂM:** "Thứ cô chọn hôm nay, tôi sẽ khiến cô trả giá gấp mười."

**Shot 3 (12s · Cận cảnh):** Vy chết lặng, tờ tiền nhàu trượt khỏi tay; Lâm lên xe, cửa đóng lại sau lưng anh.

### CÁC KẾT CỤC

#### END_CAT_DUT · ENDING 1 – Cắt Đứt *(True)*

Cách đạt: chọn 4A (qua `S08_A`) khi đã có cả ĐÃ CẮT HỢP ĐỒNG NHÀ HỌ VŨ (đi 1A) và KHẢI BỊ SIẾT NỢ (đi 2A). Hợp đồng đã đứt, Khải đã bị siết, không còn sợi dây nào giữa hai người. Xe lăn bánh rời đi trong đêm; tờ tiền lẻ nhàu còn nằm lại trên nền sảnh. · Chơi lại: từ `S01` chọn 1A, rồi `S03` chọn 2A.

#### END_SOI_DAY_DO_DANG · ENDING 2 – Sợi Dây Dở Dang *(Bittersweet, thêm mới)*

Cách đạt: chọn 4A (qua `S08_A`) khi thiếu ít nhất một trong hai cờ. Lâm lên xe và rời đi, nhưng ít nhất một sợi dây còn chưa đứt hẳn: hoặc Khải vẫn lọt khỏi tay anh, hoặc gia đình Vy vẫn còn nằm trong hợp đồng của anh. Vy ngồi lại giữa sảnh, chưa biết mình đã mất gì và còn giữ được gì. · Chơi lại: từ `S01` chọn 1A rồi `S03` chọn 2A để cắt trọn.

#### END_BAO_THU · ENDING 3 – Báo Thù *(Bad)*

Cách đạt: chọn 4B ở `S07` (qua `S08_B`), bất kể cờ. Lời thề đã nói: "Thứ cô chọn hôm nay, tôi sẽ khiến cô trả giá gấp mười." Xe lăn bánh, nhưng người ngồi trong xe mang theo một lời thề thay vì sự nhẹ nhõm, còn Vy ở lại giữa sảnh với tờ tiền nhàu. · Chơi lại: từ `S07`, chọn 4A.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Thêm cờ `da_cat_hop_dong_vu` (đặt 1A, đọc ô kiểm tra) và `khai_bi_siet_no` (đặt 2A, đọc 3C và ô kiểm tra); bản gốc không có cờ.
* Tách 1A/1B thành `S02_A` (cuộc gọi) và `S02_B` (thẻ đen, Vy bẻ không gãy); gom lại ở `S03` với phần mở đầu không phụ thuộc tuyến (quản lý bước vào vì cuộc gọi hoặc vì thấy thẻ). Tách 2A/2B thành `S04_A` / `S04_B` (Khải bị đưa đi ngay hay lẩn ra cửa phụ), gom ở `S05`. Tách 3A/3B/3C thành `S06_A` / `S06_B` / `S06_C`.
* Thêm lựa chọn 3C (cần 2A) và lựa chọn thứ tư ở `S07` (4A/4B); hai kết gốc được gán 4A/4B, thêm kết `END_SOI_DAY_DO_DANG`. Thêm hai cảnh dẫn vào kết: `S08_A` (hất tay, rồi ô kiểm tra chọn kết 1/2) và `S08_B` (lời thề, dẫn tới kết 3).
* Trả chi tiết gài: "hợp đồng nhà họ Vũ" = hợp đồng cung ứng nuôi công ty gia đình Vy (lộ ở `S02_A`); thẻ đen có mặt từ `S01` và thành vật chứng ở `S02_B`; tờ tiền lẻ là cách Vy ném tiền "mua bánh khác", nhàu dần đến `S06_C`/`S07`.
* Sửa lỗi nối: `S03` không còn mặc định "Khải bị mời đi" (chỉ xảy ra ở 2A), không còn mặc định thẻ đen nằm trên bàn (chỉ có ở 1B); quản lý được liệt kê trong thẻ nhân vật.
* Bỏ khối tên truyện lặp ở bản gốc; không có khối "Prompt AI" ở Mức 1.

**Thời lượng ước tính (cảnh + kết cục 20–25s):**
* Ngắn nhất ≈ 265s (`S01` → `S02_A` → `S03` → `S04_A`/`S04_B` → `S05` → `S06_A`/`S06_B` → `S07` → `S08_B` → kết 20s).
* Trung vị ≈ 270s.
* Dài nhất ≈ 280s (qua `S02_B`, `S06_C`, `S08_A`, kết True 25s).

**Lựa chọn yếu nhất:** 4B — luôn dẫn tới `END_BAO_THU` bất kể cờ; đây là điểm lựa chọn đạo đức hơn là chiến thuật.

**Lệch chuẩn khác:** thoại hơi dày ở `S06_C` (≈ 30 từ trong 16s, đã dưới trần 2,5 từ/s nhưng chưa kiểm bằng TTS). Cắt hợp đồng (1A) khiến gia đình Vy mất chỗ dựa — đây là cái giá của kết True, ghi để tác giả cân nhắc có muốn kết True nhẹ tay hơn.

**Sửa logic (vòng kiểm tra)**
* `S01`: Khải khoe "dự án" ngay từ đầu, để "khoản vay dự án" ở `S03`/`S06_C` có chỗ bám.
* `S03`/`S04_A`: bỏ "hộp bánh đổ" (1A Lâm đã dựng hộp lại ở `S02_A`) → "hộp bánh lem kem"; thêm 1 dòng: thẻ đen đã về túi Lâm (1B) và vì sao quản lý bước vào (cuộc gọi 1A / thấy thẻ 1B).
* `S05`: thêm quản lý đã theo Lâm ra hành lang (trước đó chỉ có mặt ở phòng VIP, `S06_A` lại cho ông giữ cửa); bỏ "móng tay dính kem" (sai ở đường 1A, Vy chưa chạm kem) → "tờ tiền nhàu dính kem".
* `S06_C`: lời khai của Khải "vừa khai" (Khải mới bị đưa đi ở `S04_A`).
* `S07`/`S08_B`: Vy lê theo ra tới cửa xe; ở `S08_B` quỳ "dưới chân bậc thềm" thay vì "sàn sảnh" để khớp bối cảnh cửa xe.
* Chưa sửa: 3A/3B khác cảnh nhưng hội tụ ở `S07` và không đặt/đọc cờ (cosmetic, giữ vì là nhịp cảm xúc); 1B không đặt cờ (chỉ khác cảnh, kết cục vẫn đọc 1A).

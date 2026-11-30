# KỊCH BẢN PHÂN NHÁNH — CA TRỰC ĐÊM BÃO TUYẾT: 180 GIÂY GIẢI MÃ ĐỘC TỐ CỨU HAI MẠNG NGƯỜI

> Bản kịch bản game `GM02` (`kich-ban-game/02_bac_si_cap_cuu_dem_bao_tuyet`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *CODE RED IN THE BLIZZARD ER: 180 SECONDS TO DIAGNOSE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Trinh thám Y khoa Cấp cứu (Nam chính), Chẩn đoán máu màu sô-cô-la, Cứu người phút 89 (Medical Diagnostic Thriller FMV) · Âu-Mỹ · Cấp Cứu Y Khoa & Giải Độc (Medical ER Diagnostic Thriller)

**Cơ chế:** kịch bản game GM02 · 11 cảnh, 4 kết cục, 7 lựa chọn · 2 cờ: `toxicology_uploaded`, `banquet_sample_tested` · 1 lượt chơi 190–397s (trung vị 325s)

**Cấu trúc:** Tiêm Epinephrine theo chẩn đoán sốc phản vệ sai lầm của Viện trưởng, hay dùng xanh Methylene giải độc Nitrit từ lô thực phẩm bẩn của tập đoàn tài trợ?

> Giữa đêm bão tuyết cô lập Bệnh viện St. Jude, Bác sĩ nội trú trưởng Dr. Ethan Cole tiếp nhận Thống đốc bang và một bé gái nguy kịch với làn môi tím tái kỳ lạ sau bữa tiệc từ thiện của Tập đoàn Thực phẩm Hale. Viện trưởng Dr. Victor Hale — kẻ nhận 10 triệu USD tiền tài trợ của hãng thực phẩm — ép Ethan tiêm Epinephrine trị dị ứng thông thường để che giấu vụ ngộ độc hóa chất Nitrit công nghiệp!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `toxicology_uploaded` | Bạn chưa chạy xét nghiệm khí máu và lấy thuốc giải |
| `banquet_sample_tested` | Bạn chưa xét nghiệm mẫu thức ăn trong tiệc |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Báo Động Đỏ Khoa Cấp Cứu — Hai Bệnh Nhân Tím Tái Nhưng Phổi Hoàn Toàn…"]
    S01 --> C1{"LỰA CHỌN 1: Báo Động Đỏ Khoa Cấp Cứu — Hai…"}
    C1 -->|"1A · [Xét nghiệm Khí máu & Lấy thuốc giải 🔍] Chạy mẫu máu nâu trên máy ABG (toxicolo… (đặt cờ TOXICOLOGY_UPLOADED)"| S01_INSPECT
    C1 -->|"1B · [Tranh luận y khoa trực diện] Giơ ống máu màu nâu sô-cô-la ra vạch mặt Viện trư…"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC CHẨN ĐOÁN 🔍] Chỉ Số Methemoglobin 48% & Nối Thẳng Dữ Liệu Lên C…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Chỉ Số Methemoglobin 48% & Nối…"}
    C2 -->|"2A · [Kiểm tra mẫu thực phẩm 🔍] Xét nghiệm nhanh mẫu xúc xích từ bữa tiệc từ thiện c… (đặt cờ BANQUET_SAMPLE_TESTED)"| S01_CLUE_HUB
    C2 -->|"2B · [Tiến tới giường cấp cứu 💎] Cầm ống tiêm Xanh Methylene tiến ra giường bệnh đối…"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Claire Khoe Séc Tài Trợ 10 Triệu Đô & Viện Trưởng Ha…"]
    S01_TAUNT --> S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · [XÉT NGHIỆM TANG VẬT 🔍] Giấy Quỳ Độc Chất Đổi Màu Tím Đen Trên Lô Hàn…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Giấy Quỳ Độc Chất Đổi Màu Tím Đ…"}
    C3 -->|"3A · [Hội tụ Giường Cấp Cứu 💎] Bước ra ngăn chặn Viện trưởng Hale tiêm Epinephrine"| S01_TAUNT
    C3 -->|"3B · [Đánh tráo chiến thuật 🩸] Giả vờ ký biên bản chịu trách nhiệm độc lập để giành…"| S03
    S01_PRESSURE["S01_PRESSURE · [ÁP LỰC HỘI ĐỒNG 🧾] Hale Dọa Tước Giấy Phép Của Ethan & Sự Thật Về Bệ…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Hale Dọa Tước Giấy Phép Của Eth…"}
    C4 -->|"4A · [Đánh tráo chiến thuật 🩸] Giả vờ ký biên bản chịu trách nhiệm độc lập để giành…"| S03
    C4 -->|"4B · [Tiêm thẳng Xanh Methylene cứu mạng 💎] Gạt phắt Viện trưởng Hale & bơm ngay Xan… (cần cờ TOXICOLOGY_UPLOADED: đi 1A)"| S02_BRINK
    S03["S03 · Đặt Bút Ký Cam Kết Chịu Trách Nhiệm Sinh Tử — Khóa Chặt Chữ Ký Khai M…"]
    S03 --> S03_BEDSIDE
    S02_BRINK["S02_BRINK · [MẤT ĐIỆN 🌨️] Bão Tuyết Làm Máy Phát Ngắt & Chính Viện Trưởng Hale Cầ…"]
    S02_BRINK --> S02
    S03_BEDSIDE["S03_BEDSIDE · [QUYẾT ĐỊNH ĐẦU GIƯỜNG 🩺] Chỉ Còn Một Lọ Thuốc Giải & Bàn Tay Hale Vẫ…"]
    S03_BEDSIDE --> C5{"LỰA CHỌN 5: Chỉ Còn Một Lọ Thuốc Giải & Bàn…"}
    C5 -->|"5A · [Bơm thuốc giải Xanh Methylene ngay 💎] Tiêm Xanh Methylene cứu bệnh nhi ngay tr… (cần cờ TOXICOLOGY_UPLOADED: đi 1A)"| S02_BRINK
    C5 -->|"5B · [Đập vỡ ống Epinephrine của Hale 🔥] Hất văng ống tiêm sai bệnh của Hale xuống s… (cần cờ TOXICOLOGY_UPLOADED: đi 1A)"| END_REDEEM
    C5 -->|"5C · [Chần chừ nhường bước ⛓️] Đứng lùi lại để Viện trưởng Hale tự xử lý ca cấp cứu (khi CHƯA có cờ TOXICOLOGY_UPLOADED (1A))"| END_KARMA
    S02["S02 · [NÚT HỘI TỤ 2 💎] Dòng Thuốc Giải Xanh Lam Cứu Sống Bệnh Nhi & Chỉ Số…"]
    S02 --> S02_FATHER
    S02_FATHER["S02_FATHER · [KHOẢNG LẶNG 🕯️] Grant Nắm Tay Con Gái & Hơn Hai Trăm Đứa Trẻ Khác Ch…"]
    S02_FATHER --> C6{"LỰA CHỌN 6: Grant Nắm Tay Con Gái & Hơn Hai…"}
    C6 -->|"6A · [Mở Báo cáo Độc chất CDC trên màn hình tổng 💎] Chiếu kết quả Methemoglobin 48%… (cần cờ BANQUET_SAMPLE_TESTED: đi 2A)"| S04_BROADCAST
    C6 -->|"6B · [Chỉ đình chỉ nội bộ ⚡] Để bệnh viện tự xử lý nội bộ mà chưa phát cảnh báo toàn…"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Hệ Thống Cảnh Báo Y Tế Phát Lệnh Phong Tỏa Tập Đoàn…"]
    S04_BROADCAST --> C7{"LỰA CHỌN 7: Hệ Thống Cảnh Báo Y Tế Phát Lện…"}
    C7 -->|"7A · [KẾT CỤC 1 — BỔ NHIỆM VIỆN TRƯỞNG TRẺ NHẤT 👑] Tiếp nhận chức Viện trưởng Bệnh v…"| END_TRUE_SUPREME
    C7 -->|"7B · [KẾT CỤC ĐỘT PHÁ 🔥] Xé nát bệnh án dị ứng giả mạo trước mặt Viện trưởng Hale đa… (cần cờ TOXICOLOGY_UPLOADED: đi 1A)"| END_REDEEM
    END_REDEEM(["REDEMPTION ENDING · Hất Văng Kim Tiêm Sai Bệnh & Xé Nát Bệnh Án Giả (- Nối Tiếp S02)"])
    END_KARMA(["BAD ENDING (KARMA) · Tai Biến Vì Phác Đồ Sai Của Viện Trưởng & Thức Tỉnh Cứu Người (- Tua…"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Cứu Được Bệnh Nhi Nhưng Chưa Thu Hồi Lô Hàng Độc Ngoài Thị Trường (-…"])
    END_TRUE_SUPREME(["TRUE ENDING · Dr. Ethan Nhậm Chức Viện Trưởng & Cứu Sống Hàng Trăm Trẻ Em"])
```

### Tuyến nhân vật
* **Dr. Ethan:** Nam Bác Sĩ Trưởng Ca Cấp Cứu & Chuyên Gia Độc Chất / Nam chính
* **Director Hale:** Viện Trưởng Tham Nhũng Bao Che Vụ Ngộ Độc Thực Phẩm
* **Claire Hale:** Giám Đốc Truyền Thông Tập Đoàn Thực Phẩm Hale (Kẻ gây ngộ độc)
* **Commissioner Grant:** Ủy Viên Thanh Tra Y Tế Liên Bang (Cha của bệnh nhân nhi)

**Chủ đề:** Đôi mắt chẩn đoán sắc bén và lương tâm người thầy thuốc không bao giờ khuất phục trước đồng tiền che đậy dịch bệnh

---

### S01 · Báo Động Đỏ Khoa Cấp Cứu — Hai Bệnh Nhân Tím Tái Nhưng Phổi Hoàn Toàn Trong · 36s

*🎬 HỒI I — MỞ MÀN: Đêm bão tuyết tại Khoa Cấp cứu · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Bệnh nhi vừa ăn xúc xích đóng hộp tại buổi tiệc của Tập đoàn Hale nhập viện với chỉ số SpO2 tụt xuống 82%. Viện trưởng Hale và bà chủ hãng thực phẩm Claire Hale lao vào phòng cấp cứu, ép Dr. Ethan tiêm Epinephrine và ký bệnh án 'Sốc phản vệ đậu phộng' để nhận tấm séc tài trợ 10 triệu USD — nhưng Ethan nghe phổi bệnh nhân thấy hoàn toàn không có tiếng thở rít của dị ứng!

**S01_A** (5s) — Tại giường cấp cứu số 1: Dr. Ethan (môi khép) đặt ống nghe lên ngực bệnh nhân và chiếu đèn bút vào đồng tử, ánh mắt lập tức nhíu lại vì nghi vấn. Cắt Hard Cut lên màn hình theo dõi: dù đang thở oxy 100%, chỉ số bão hòa oxy SpO2 vẫn đứng chết ở con số 82% báo động đỏ.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Phổi cô bé hoàn toàn trong. Máu cô bé lại có màu nâu sô-cô-la."

**S01_B** (10s) — Claire Hale bước tới đầu giường, đặt tập bệnh án ghi sẵn 'PEANUT ALLERGY REPORT' và ống tiêm Epinephrine lên khay thép. Cắt Hard Cut cận cảnh Claire gõ ngón tay lên tờ séc tài trợ 10 triệu USD với ánh mắt đe dọa.

**CLAIRE HALE (LẠNH LÙNG):** "Bác sĩ Ethan, ký vào bệnh án dị ứng đậu phộng này và tiêm Epinephrine ngay đi—tập đoàn thực phẩm của tôi không thể vướng bê bối đêm nay!"

**S01_C** (11s) — Ethan (môi khép) rút nhanh 2ml máu động mạch của bệnh nhân vào ống nghiệm thủy tinh dưới ánh đèn mổ. Cắt Hard Cut cực cận: dòng máu động mạch không có màu đỏ tươi mà mang màu nâu sô-cô-la đặc trưng của ngộ độc Nitrit công nghiệp!

**DẪN CHUYỆN - DR. ETHAN (VO):** "Máu động mạch màu nâu sô-cô-la! Thực phẩm Hale đã nhiễm muối Nitrit công nghiệp quá liều—nếu tiêm Epinephrine lúc này bệnh nhân sẽ ngừng tim ngay!"

**S01_D** (10s) — Viện trưởng Hale (SCREEN-LEFT) và Claire (SCREEN-RIGHT) đứng chắn ngay trước tủ thuốc giải độc. Cắt Hard Cut góc thấp cận mặt Viện trưởng Hale quát ép Ethan phải tiêm ống Epinephrine trong 60 giây.

**DIRECTOR HALE (QUÁT LỚN):** "Tôi là Viện trưởng ở đây! Tiêm Epinephrine và ký vào bệnh án dị ứng ngay, không thì cậu bị tước áo blouse ngay đêm nay!"

**[LỰA CHỌN 1]**
* **1A ([Xét nghiệm Khí máu & Lấy thuốc giải 🔍] Chạy mẫu máu nâu trên máy ABG (`toxicology_uploaded=true`) & lấy lọ Xanh Methylene)** → `S01_INSPECT` *(đặt cờ TOXICOLOGY_UPLOADED)*
* **1B ([Tranh luận y khoa trực diện] Giơ ống máu màu nâu sô-cô-la ra vạch mặt Viện trưởng Hale ngay tại giường bệnh)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC CHẨN ĐOÁN 🔍] Chỉ Số Methemoglobin 48% & Nối Thẳng Dữ Liệu Lên Cục Thanh Tra Y Tế (`toxicology_uploaded=true`) · 36s

*🔍 HỒI II.A: Từ `S01`*

> Dr. Ethan đưa ống máu màu nâu sô-cô-la vào máy phân tích khí máu động mạch (ABG). Màn hình lập tức báo chỉ số Methemoglobinlên tới 48% (ngộ độc Nitrit cấp tính) và tự động đồng bộ hồ sơ trực tiếp lên hệ thống cảnh báo khẩn cấp của Ủy viên Y tế Liên bang Grant!

**S01_INSPECT_A** (12s) — Ethan (môi khép) cắm ống máu nâu vào khe đọc quang phổ của máy phân tích khí máu động mạch. Cắt Hard Cut cực cận màn hình: dòng chữ 'METHEMOGLOBIN: 48.2% — NITRITE POISONING' hiện lên kèm đèn xanh tải thẳng lên cổng Thanh tra Liên bang.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Bốn mươi tám phần trăm Methemoglobin đã xác nhận—và kết quả xét nghiệm gốc vừa được truyền thẳng lên Ủy ban Y tế Liên bang!"

**S01_INSPECT_B** (9s) — Ethan mở ngăn tủ khóa khẩn cấp, lấy ra lọ thủy tinh khắc nhãn 'METHYLENE BLUE ANTIDOTE'. Cắt Hard Cut cực cận: dung dịch thuốc giải màu xanh lam đậm được rút đầy vào ống tiêm 10ml.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Một mi-li-gam Xanh Methylene trên mỗi cân nặng sẽ khôi phục khả năng vận chuyển oxy của máu chỉ trong chín mươi giây!"

**S01_INSPECT_C** (5s) — Giọt máu nâu sẫm trượt chậm trên thành ống nghiệm dưới ánh đèn đỏ báo động.

**S01_INSPECT_D** (10s) — Ethan đứng trước máy phân tích, một tay vẫn đặt trên vai bệnh nhi.

**DR. ETHAN (ĐỀU GIỌNG, NÓI VỚI BÉ GÁI):** "Cố lên con. Chín mươi giây nữa, chú sẽ trả lại màu da cho con."

**[LỰA CHỌN 2]**
* **2A ([Kiểm tra mẫu thực phẩm 🔍] Xét nghiệm nhanh mẫu xúc xích từ bữa tiệc từ thiện của Claire Hale)** → `S01_CLUE_HUB` *(đặt cờ BANQUET_SAMPLE_TESTED)*
* **2B ([Tiến tới giường cấp cứu 💎] Cầm ống tiêm Xanh Methylene tiến ra giường bệnh đối mặt Viện trưởng Hale)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Claire Khoe Séc Tài Trợ 10 Triệu Đô & Viện Trưởng Hale Cầm Kim Tiêm Epinephrine · 35s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`*

> Để bịt đầu mối trước khi Ủy viên Y tế bước vào, Claire Hale đưa tấm séc 10 triệu USD vào túi áo Viện trưởng Hale. Viện trưởng Hale trực tiếp cầm ống tiêm Epinephrine định bơm vào ven bệnh nhi!

**S01_TAUNT_A** (10s) — Claire Hale nhét phong bì ngân phiếu 10 triệu USD vào túi áo blouse của Viện trưởng Hale. Cắt Hard Cut cực cận con số 10.000.000 USD và nụ cười lạnh máu của Claire.

**CLAIRE HALE (THÌ THẦM):** "Mười triệu đô cho tòa nhà mới của ông đấy Victor—chỉ cần đảm bảo bệnh án ghi là dị ứng đậu phộng!"

**S01_TAUNT_B** (8s) — Viện trưởng Hale cầm ống tiêm Epinephrine tiến sát lại cổng truyền tĩnh mạch của bệnh nhân. Cắt Hard Cut cận cảnh mũi kim Epinephrine chỉ còn cách cổng truyền đúng 2 cm.

**DIRECTOR HALE (LẠNH LÙNG):** "Tránh ra ngay Ethan! Chính tay tôi sẽ tiêm Epinephrine và khép lại hồ sơ ca này!"

**S01_TAUNT_C** (11s) — Bàn tay trái của Ethan (môi khép) chụp chặt lấy cổ tay cầm kim của Viện trưởng Hale giữa không trung. Cắt Hard Cut cực cận ống máu màu nâu sô-cô-la trong tay kia của Ethan.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Ở mức nhịp tim một trăm bốn mươi nhịp một phút, Epinephrine sẽ gây ngừng tim tức khắc! Tôi phải hành động ngay!"

**S01_TAUNT_D** (6s) — Mũi kim Epinephrine dừng cách cổng truyền của bé gái vài phân, trong tiếng máy theo dõi tim dồn dập.

*[Tiếp tục ▶] Hale tung đòn cuối → `S01_PRESSURE`*

### S01_CLUE_HUB · [XÉT NGHIỆM TANG VẬT 🔍] Giấy Quỳ Độc Chất Đổi Màu Tím Đen Trên Lô Hàng Của Tập Đoàn Hale · 32s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Ethan nhỏ thuốc thử Griess lên mẫu thức ăn thu từ túi nôn của bệnh nhân: que thử lập tức chuyển sang màu tím đen vượt ngưỡng cho phép 50 lần, chứng minh nhà máy của Claire Hale đã dùng muối công nghiệp giá rẻ.

**S01_CLUE_HUB_A** (11s) — Ethan (môi khép) nhỏ hai giọt thuốc thử độc chất lên mẫu thực phẩm đóng gói mang nhãn Hale Foods. Cắt Hard Cut cực cận: dải giấy thử đổi sang màu tím đen kịt ngay tức khắc.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Cao gấp năm mươi lần ngưỡng Nitrit gây chết người! Hàng trăm đứa trẻ ở bữa tiệc đó đều đang gặp nguy hiểm đêm nay!"

**S01_CLUE_HUB_B** (12s) — Qua cửa kính khoa cấp cứu: ánh đèn xe công vụ của Ủy viên Thanh tra Liên bang Grant đã rọi sáng màn tuyết trắng. Cắt Hard Cut cận cảnh đôi mắt kiên định của Ethan cầm chắc ống tiêm giải độc.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Ủy viên Thanh tra Grant vừa đỗ xe trước sảnh cấp cứu—và bệnh nhi trên Giường Số Một chính là con gái ruột của ông ấy!"

**S01_CLUE_HUB_C** (9s) — Máy trôi chậm dọc hành lang vắng về phía cửa kính phủ tuyết, nơi ánh đèn xe cứu thương vừa quét qua.

**[LỰA CHỌN 3]**
* **3A ([Hội tụ Giường Cấp Cứu 💎] Bước ra ngăn chặn Viện trưởng Hale tiêm Epinephrine)** → `S01_TAUNT`
* **3B ([Đánh tráo chiến thuật 🩸] Giả vờ ký biên bản chịu trách nhiệm độc lập để giành quyền tiêm thuốc giải ngay)** → `S03`

### S01_PRESSURE · [ÁP LỰC HỘI ĐỒNG 🧾] Hale Dọa Tước Giấy Phép Của Ethan & Sự Thật Về Bệnh Viện Sắp Đóng Cửa · 37s

*🧾 HỒI II.C: Từ `S01_TAUNT`*

> Hale đe dọa tước giấy phép hành nghề của Ethan ngay trong đêm. Nhưng hắn cũng nói ra lý do thật: không có 10 triệu USD, Bệnh viện St. Jude sẽ đóng cửa sau ba tháng và cả vùng tuyết này mất nơi cấp cứu duy nhất. Lần đầu Ethan thấy kẻ ép mình không chỉ vì tiền.

**S01_PRESSURE_A** (9s) — Hale giơ tập hồ sơ hành nghề của Ethan lên giữa hai người. Cận cảnh ngòi bút đỏ dừng trên số giấy phép.

**DIRECTOR HALE (LẠNH BĂNG):** "Một cuộc gọi thôi là anh không bao giờ được chạm vào bệnh nhân nữa, Ethan."

**S01_PRESSURE_B** (7s) — Toàn cảnh khu nội trú cũ kỹ: tường bong sơn, giường sắt, hai bệnh nhân già ngủ dưới đèn trực vàng.

**S01_PRESSURE_C** (10s) — Hale hạ tập hồ sơ xuống, gương mặt lần đầu lộ vẻ kiệt sức.

**DIRECTOR HALE (BỖNG MỆT MỎI):** "Không có tấm séc đó, ba tháng nữa ta đóng cửa. Lúc đó ai cứu cả hạt này?"

**S01_PRESSURE_D** (11s) — Ethan (môi khép) quay nhìn về giường số 1, nơi cô bé thở khó nhọc.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Có thể ông ấy nói đúng. Nhưng cô bé không đợi được ba tháng."

**[LỰA CHỌN 4]**
* **4A ([Đánh tráo chiến thuật 🩸] Giả vờ ký biên bản chịu trách nhiệm độc lập để giành quyền tiêm thuốc giải ngay)** → `S03`
* **4B ([Tiêm thẳng Xanh Methylene cứu mạng 💎] Gạt phắt Viện trưởng Hale & bơm ngay Xanh Methylene khi Ủy viên Grant bước vào)** → `S02_BRINK` *(cần cờ TOXICOLOGY_UPLOADED: đi 1A)* · khi bị khóa: Bạn chưa chạy xét nghiệm khí máu và lấy thuốc giải

### S03 · Đặt Bút Ký Cam Kết Chịu Trách Nhiệm Sinh Tử — Khóa Chặt Chữ Ký Khai Man Của Viện Trưởng · 34s

*🩸 HỒI III: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Ethan ký xác nhận 'Bác sĩ Hale ép chẩn đoán dị ứng trái ngược kết quả xét nghiệm máu' khiến Hale và Claire vội vã ký tên xác nhận bên dưới mà không đọc kỹ vì tưởng Ethan đã khuất phục.

**S03_A1** (9s) — Ethan (môi khép) ghi nhanh giờ hiện tại rồi đẩy bìa hồ sơ cho Viện trưởng Hale. Cắt Hard Cut cực cận: Hale và Claire lập tức ký tên đóng dấu xác nhận lệnh chỉ đạo của họ lên tờ giấy.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Chúng nóng lòng che đậy tội lỗi tới mức vừa tự tay ký tên vào bản cáo trạng hình sự của chính mình!"

**S03_A2** (10s) — Viện trưởng Hale và Claire cười đắc ý cầm tờ bệnh án vừa ký. Cắt Hard Cut ra cửa tự động khoa cấp cứu: Ủy viên Thanh tra Liên bang Grant lao vào giữa cơn bão tuyết.

**DIRECTOR HALE (ĐẮC THẮNG):** "Giờ thì trách nhiệm pháp lý khóa sổ rồi nhé! Nhìn kìa—Ủy viên Grant vừa tới thăm con gái ông ấy đấy!"

**S03_C** (7s) — Hai chữ ký còn ướt nằm cạnh nhau trên tờ cam kết; ngón tay Ethan (môi khép) rút chiếc bút về.

**S03_D** (8s) — Claire nhét lại cây bút vào túi áo blouse của Ethan như vỗ về một đứa trẻ.

**CLAIRE HALE (THÍCH THÚ):** "Thấy chưa? Bác sĩ nào rồi cũng ký. Khi khu nhà mới khánh thành, anh sẽ ngủ ngon thôi."

*[Tiếp tục ▶] Quay lại đầu giường → `S03_BEDSIDE`*

### S02_BRINK · [MẤT ĐIỆN 🌨️] Bão Tuyết Làm Máy Phát Ngắt & Chính Viện Trưởng Hale Cầm Lấy Bóng Bóp · 32s

*🌨️ HỒI III.C: Từ `S01_PRESSURE`, `S03_BEDSIDE`*

> Ngay trước khi Ethan tiêm thuốc giải, bão tuyết làm máy phát của bệnh viện ngắt. Máy thở của bé gái tắt. Không có ai khác trong phòng, Hale buông ống tiêm và cầm lấy bóng bóp oxy bằng tay. Trong bốn mươi giây tối om, kẻ ép Ethan khai man lại là bác sĩ đang giữ cho đứa trẻ còn thở.

**S02_BRINK_A** (7s) — Toàn cảnh buồng cấp cứu: dàn đèn tắt từng dãy, màn hình theo dõi tim đen ngòm, chỉ còn đèn khẩn cấp đỏ.

**S02_BRINK_B** (9s) — Hale buông ống tiêm, chụp lấy bóng bóp oxy trong ánh đèn khẩn cấp đỏ. Cận cảnh đôi tay thành thạo của Hale bóp bóng đều nhịp, như chưa từng rời nghề.

**DIRECTOR HALE (BUÔNG ỐNG TIÊM):** "Bốn mươi giây nữa có điện dự phòng. Để tôi bóp bóng. Đừng nói lời nào, Ethan."

**S02_BRINK_C** (10s) — Ethan (môi khép) đứng nhìn đôi tay Hale trong bóng tối, lọ thuốc giải trong tay anh.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Ông ấy từng là bác sĩ giỏi nhất tôi biết. Chính vì thế đêm nay không thể tha thứ."

**S02_BRINK_D** (6s) — Màn hình theo dõi tim chớp sáng trở lại, đường sóng yếu ớt chạy lại từ đầu.

*[Tiếp tục ▶] Điện dự phòng sáng lên → `S02`*

### S03_BEDSIDE · [QUYẾT ĐỊNH ĐẦU GIƯỜNG 🩺] Chỉ Còn Một Lọ Thuốc Giải & Bàn Tay Hale Vẫn Đặt Trên Ống Tiêm · 31s

*🩺 HỒI III.B: Từ `S03`*

> Kho thuốc chỉ còn một lọ Xanh Methylene. Hale vẫn đứng giữa Ethan và bệnh nhi với ống Epinephrine trong tay, còn Ủy viên Grant đã ở ngay ngoài cửa. Người chơi quyết định Ethan sẽ tiêm thuốc giải, đối đầu trực diện, hay lùi lại.

**S03_BEDSIDE_A** (8s) — Lọ thuốc xanh cuối cùng nằm giữa khay trống, rung nhẹ theo từng hồi còi báo động.

**S03_BEDSIDE_B** (12s) — Ethan (môi khép, SCREEN-LEFT) và Hale (SCREEN-RIGHT) đứng hai bên giường bệnh, ở giữa là bé gái tím tái. Cận cảnh những ngón tay bé gái sẫm dần trên ga trắng.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Chỉ còn một lọ. Sai lúc này là không có liều thứ hai."

**S03_BEDSIDE_C** (11s) — Ngón cái Hale đặt trên pít-tông ống tiêm, mắt không rời Ethan.

**DIRECTOR HALE (RÍT QUA KẼ RĂNG):** "Chạm vào lọ đó thì anh sẽ là bác sĩ đầu độc con gái Grant."

**[LỰA CHỌN 5]**
* **5A ([Bơm thuốc giải Xanh Methylene ngay 💎] Tiêm Xanh Methylene cứu bệnh nhi ngay trước mắt Ủy viên Grant)** → `S02_BRINK` *(cần cờ TOXICOLOGY_UPLOADED: đi 1A)* · khi bị khóa: Bạn chưa chạy xét nghiệm khí máu và lấy thuốc giải
* **5B ([Đập vỡ ống Epinephrine của Hale 🔥] Hất văng ống tiêm sai bệnh của Hale xuống sàn và trưng mẫu máu nâu)** → `END_REDEEM` *(cần cờ TOXICOLOGY_UPLOADED: đi 1A)* · khi bị khóa: Bạn chưa chạy xét nghiệm khí máu và lấy thuốc giải
* **5C ([Chần chừ nhường bước ⛓️] Đứng lùi lại để Viện trưởng Hale tự xử lý ca cấp cứu)** → `END_KARMA` *(khi CHƯA có cờ TOXICOLOGY_UPLOADED (1A))*

### S02 · [NÚT HỘI TỤ 2 💎] Dòng Thuốc Giải Xanh Lam Cứu Sống Bệnh Nhi & Chỉ Số Oxy Bật Lên 99%! · 40s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S02_BRINK`*

> Ngay khi Ủy viên Grant lao tới đầu giường con gái, Viện trưởng Hale vu khống Ethan dùng 'thuốc độc màu xanh'. Nhưng chỉ 30 giây sau khi dòng Xanh Methylene đi vào tĩnh mạch, đôi môi tím tái của cô bé hồng hào trở lại và chỉ số SpO2 trên màn hình nhảy vọt từ 82% lên 99%!

**S02_A1** (10s) — Ethan (môi khép) dứt khoát bơm ống tiêm 'METHYLENE BLUE ANTIDOTE' vào cổng truyền tĩnh mạch. Cắt Hard Cut cực cận: dòng dung dịch xanh lam đi vào mạch máu dưới ánh đèn phòng cấp cứu.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Xanh Methylene đã đi vào dòng máu—chuyển hóa sắt ba trở lại thành hemoglobin mang oxy cứu sống não bộ!"

**S02_A2** (11s) — Trên màn hình theo dõi: con số SpO2 nhảy vọt từ 82% lên 99% màu xanh lá rực sáng. Cắt Hard Cut trung cảnh: bệnh nhi mở mắt tỉnh lại hồng hào trước sự xúc động nghẹn ngào của Ủy viên Grant.

**COMMISSIONER GRANT (BÀNG HOÀNG XÚC ĐỘNG):** "Chỉ số oxy của con bé đã vọt lên chín mươi chín phần trăm! Nhưng tại sao ống mẫu máu kia lại có màu nâu sô-cô-la thế này?!"

**S02_A0** (7s) — Dòng thuốc xanh chảy vào đường truyền trong suốt. Đôi môi tím của bé gái nhạt dần, hồng trở lại. Con số SpO2 trên màn hình nhảy từ 82 lên 99.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Ba mươi giây. Cố lên. Cố lên nào con."

**S02_B** (12s) — Dr. Ethan giơ ống mẫu máu màu nâu sô-cô-la lên trước mặt Ủy viên Thanh tra Liên bang Grant. Cắt Hard Cut cận cảnh Viện trưởng Hale và Claire Hale mặt cắt không còn giọt máu.

**DR. ETHAN (ĐANH THÉP):** "Bởi vì cháu bé bị ngộ độc Nitrit cấp tính từ thực phẩm của Tập đoàn Hale—và Viện trưởng Hale đã ép tôi ghi khống thành dị ứng đậu phộng để che đậy!"

*[Tiếp tục ▶] Grant ngồi xuống cạnh con gái → `S02_FATHER`*

### S02_FATHER · [KHOẢNG LẶNG 🕯️] Grant Nắm Tay Con Gái & Hơn Hai Trăm Đứa Trẻ Khác Chưa Được Báo Tin · 31s

*🕯️ HỒI IV.B: Từ `S02`*

> Cô bé đã qua cơn nguy kịch, Grant lần đầu thôi là một quan chức và chỉ là người cha. Nhưng danh sách khách mời bữa tiệc có hơn hai trăm trẻ em khác đã ăn cùng lô xúc xích. Ethan phải chọn phát cảnh báo toàn bang ngay lập tức, kể cả khi điều đó phá hủy bệnh viện của chính mình, hay dừng lại ở đây.

**S02_FATHER_A** (8s) — Grant ngồi xuống mép giường, bàn tay to bản nắm trọn bàn tay nhỏ đã hồng trở lại.

**S02_FATHER_B** (12s) — Grant không ngẩng lên, nước mắt rơi xuống tay con gái.

**COMMISSIONER GRANT (GIỌNG VỠ RA):** "Chính tôi duyệt bữa tiệc đó, bác sĩ. Tôi đã bảo con bé xúc xích an toàn."

**S02_FATHER_C** (11s) — Ethan (môi khép) kéo dài danh sách khách mời trên máy bảng. Cận cảnh cột tên trẻ em chạy không hết màn hình.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Hơn hai trăm đứa trẻ nữa đã ăn món đó. Có đứa giờ đã ngủ ở nhà rồi."

**[LỰA CHỌN 6]**
* **6A ([Mở Báo cáo Độc chất CDC trên màn hình tổng 💎] Chiếu kết quả Methemoglobin 48% & lệnh thu hồi khẩn cấp (`toxicology_uploaded=true`))** → `S04_BROADCAST` *(cần cờ BANQUET_SAMPLE_TESTED: đi 2A)* · khi bị khóa: Bạn chưa xét nghiệm mẫu thức ăn trong tiệc
* **6B ([Chỉ đình chỉ nội bộ ⚡] Để bệnh viện tự xử lý nội bộ mà chưa phát cảnh báo toàn bang)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Hệ Thống Cảnh Báo Y Tế Phát Lệnh Phong Tỏa Tập Đoàn Hale & Tờ Séc Hối Lộ Rơi Ra · 32s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_FATHER`*

> Màn hình trung tâm Khoa Cấp cứu hiển thị báo cáo độc chất chính thức từ máy ABG cùng cảnh camera an ninh ghi lại khoảnh khắc Claire Hale nhét tấm séc 10 triệu USD vào túi áo Viện trưởng Hale để ép sửa bệnh án.

**S04_BROADCAST_A** (12s) — Trên màn hình trung tâm Khoa Cấp cứu, báo cáo độc chất Nitrit 48.2% và video Claire đút lót tờ séc 10 triệu USD hiện lên rõ nét. Cắt Hard Cut cực cận: tấm séc 10 triệu USD bị rút ra khỏi túi áo blouse của Viện trưởng Hale.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Mười triệu đô tiền hối lộ để làm giả bệnh án ngộ độc chết người—bị ghi lại ngay trên camera của phòng cấp cứu!"

**S04_BROADCAST_B** (11s) — Ủy viên Liên bang Grant rút tấm thẻ thanh tra vàng ra lệnh cho cảnh sát hộ tống khóa tay cả hai kẻ phạm tội. Cắt Hard Cut cận cảnh Ủy viên Grant giận dữ tuyên bố đóng cửa toàn bộ nhà máy của Claire Hale.

**COMMISSIONER GRANT (THỊNH NỘ):** "Niêm phong toàn bộ nhà máy Thực phẩm Hale ngay lập tức và bắt giam hai kẻ này vì tội đầu độc và hối lộ y tế!"

**S04_BROADCAST_C** (9s) — Ethan (môi khép) nhìn Viện trưởng Hale, người từng dạy nghề cho anh, bị dẫn đi qua hành lang.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Ông ấy từng dạy tôi đọc bệnh án. Đêm nay tôi đọc bệnh án của chính ông ấy."

**[LỰA CHỌN 7]**
* **7A ([KẾT CỤC 1 — BỔ NHIỆM VIỆN TRƯỞNG TRẺ NHẤT 👑] Tiếp nhận chức Viện trưởng Bệnh viện St. Jude & Huân chương Y tế Liên bang)** → `END_TRUE_SUPREME`
* **7B ([KẾT CỤC ĐỘT PHÁ 🔥] Xé nát bệnh án dị ứng giả mạo trước mặt Viện trưởng Hale đang bị còng tay)** → `END_REDEEM` *(cần cờ TOXICOLOGY_UPLOADED: đi 1A)* · khi bị khóa: Bạn chưa chạy xét nghiệm khí máu và lấy thuốc giải

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Hất Văng Kim Tiêm Sai Bệnh & Xé Nát Bệnh Án Giả (-> Nối Tiếp S02) *(Redemption)*

Dr. Ethan gạt văng ống tiêm Epinephrine nguy hiểm khỏi tay Viện trưởng Hale và xé toạc tờ bệnh án dị ứng giả mạo ngay trước mặt Ủy viên Grant vừa bước vào!

**END_REDEEM_A** (11s) — Ethan giật tờ 'PEANUT ALLERGY REPORT' xé làm đôi trước mặt Viện trưởng Hale. Cắt Hard Cut cận cảnh những mảnh giấy rơi xuống cạnh ống Epinephrine bị hất văng.

**DR. ETHAN (ĐANH THÉP):** "Tôi tuyên thệ để cứu mạng người đấy Victor—chứ không phải để ký giấy báo tử phục vụ nhà tài trợ của ông!"

**END_REDEEM_B** (10s) — Ethan (môi khép) nâng ống tiêm Xanh Methylene tiến sát cổng truyền của bệnh nhi. Cắt Hard Cut ánh mắt khẩn trương mời nối tiếp vào cảnh tiêm thuốc giải cứu mạng.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Bệnh án giả đã bị xé bỏ—giờ hãy tiêm ngay Xanh Methylene để giành lại mạng sống cho con bé!"

*Sau kết cục: [⚡ Nối tiếp Cảnh Tiêm Thuốc Giải Cứu Sống Bệnh Nhi] Chuyển sang S02 → `S02` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Tai Biến Vì Phác Đồ Sai Của Viện Trưởng & Thức Tỉnh Cứu Người (-> Tua Về S01_INSPECT) *(Karma)*

Vì Ethan lùi lại để Viện trưởng Hale tiêm Epinephrine, nhịp tim bệnh nhân lập tức vọt lên báo động đỏ nguy kịch và Hale quay sang đổ hết trách nhiệm cho Ethan! Ethan bừng tỉnh quay ngược về 3 phút trước để rút máu xét nghiệm và lấy Xanh Methylene ngay lập tức!

**END_KARMA_A** (8s) — Màn hình nhịp tim nhấp nháy đỏ rực ở mức 190 BPM ngay sau mũi tiêm sai lầm của Hale. Cắt Hard Cut trung cảnh: Viện trưởng Hale trơ trẽn chỉ tay đổ vạ cho Ethan trước mặt Ủy viên Grant.

**DIRECTOR HALE (HOẢNG LOẠN ĐỔ VẠ):** "Chính bác sĩ Ethan đã làm chậm trễ việc cấp cứu! Cậu ta phải chịu hoàn toàn trách nhiệm cho ca này!"

**END_KARMA_B** (12s) — Ethan (môi khép) nắm chặt ống nghe khi đồng hồ phòng cấp cứu quay ngược về thời điểm 3 phút trước. Cắt Hard Cut đôi mắt bừng tỉnh quyết không nhượng bộ.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Một người thầy thuốc không bao giờ nhường giường bệnh cho kẻ buôn danh lợi! Quay lại ba phút trước—chạy khí máu và lấy Xanh Methylene ngay!"

*Sau kết cục: [⏪ Thức tỉnh 3 phút trước — Chạy xét nghiệm khí máu & Lấy Xanh Methylene] Quay về S01_INSPECT → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Cứu Được Bệnh Nhi Nhưng Chưa Thu Hồi Lô Hàng Độc Ngoài Thị Trường (-> Tua Lại) *(Bittersweet)*

Bệnh nhi tại viện đã qua cơn nguy kịch, nhưng vì chưa phát cảnh báo độc chất lên hệ thống liên bang, Claire Hale vẫn kịp tẩu tán lô thực phẩm nhiễm Nitrit. Hãy tua lại để phát lệnh thu hồi toàn bang!

**END_BITTERSWEET_A** (10s) — Claire Hale vội vã gọi điện ra lệnh tẩu tán các lô hàng trong kho trước khi thanh tra tới. Cắt Hard Cut cận cảnh Ethan nhìn màn hình máy phân tích khí máu.

**CLAIRE HALE (NÓI VÀO ĐIỆN THOẠI):** "Hủy ngay sổ xuất kho trước khi đoàn thanh tra y tế ập tới!"

**END_BITTERSWEET_B** (11s) — Ethan (môi khép) đặt tay lên phím phát cảnh báo độc chất toàn liên bang. Cắt Hard Cut đôi mắt kiên quyết mời người chơi bấm nút Tua lại.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Cứu một bệnh nhân là chưa đủ nếu lô thực phẩm độc vẫn còn ngoài thị trường. Hãy tua lại và phát báo cáo độc chất ngay!"

*Sau kết cục: [⏪ Tua lại phát Cảnh báo Độc chất Liên bang] Chuyển sang S04_BROADCAST → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Dr. Ethan Nhậm Chức Viện Trưởng & Cứu Sống Hàng Trăm Trẻ Em *(True)*

Nhờ phác đồ Xanh Methylene được phát đi kịp thời, toàn bộ các ca ngộ độc từ bữa tiệc đều được cứu sống. Ủy viên Liên bang Grant đích thân trao Huân chương Y tế và bổ nhiệm Dr. Ethan Cole làm Tân Viện trưởng Bệnh viện St. Jude.

**END_TRUE_SUPREME_A** (10s) — Ủy viên Grant trang trọng gắn Huân chương Y đức Liên bang lên áo blouse trắng của Dr. Ethan. Cắt Hard Cut cận cảnh bảng tên 'DR. ETHAN COLE — HOSPITAL DIRECTOR' trước tiếng vỗ tay của toàn khoa.

**COMMISSIONER GRANT (TRANG TRỌNG):** "Chẩn đoán xuất thần của cậu đã cứu sống con gái tôi và hai trăm sinh mạng trong đêm nay, Tân Viện trưởng Ethan Cole!"

**END_TRUE_SUPREME_B** (11s) — Viện trưởng Hale và Claire bị áp giải lên xe cảnh sát giữa đêm tuyết trắng. Cắt Hard Cut góc thấp tôn vinh Dr. Ethan (môi khép) đeo ống nghe bước đi vững chãi giữa khoa cấp cứu.

**DẪN CHUYỆN - DR. ETHAN (VO):** "Tiền bạc có thể mua được chức tước đấy Victor, nhưng ở phòng cấp cứu này, chỉ có sự thật mới cứu được mạng người!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Trải nghiệm lại ca cấp cứu từ Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

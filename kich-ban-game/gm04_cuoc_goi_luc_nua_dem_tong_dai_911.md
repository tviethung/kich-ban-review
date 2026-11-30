# KỊCH BẢN PHÂN NHÁNH — TỔNG ĐÀI 911 LÚC NỬA ĐÊM: CUỘC GỌI TỪ CỐP XE TRÊN CAO TỐC

> Bản kịch bản game `GM04` (`kich-ban-game/04_cuoc_goi_luc_nua_dem_tong_dai_911`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *911 NIGHT DISPATCH: TRAPPED IN THE TRUNK ON HIGHWAY 9*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Cứu hộ khẩn cấp 911 (Real-Time Thriller), Định vị bằng âm thanh, Giải cứu con tin phút chót (911 Dispatch FMV) · Âu-Mỹ · Tổng Đài Cứu Hộ 911 (Real-Time 911 Dispatch Thriller)

**Cơ chế:** kịch bản game GM04 · 13 cảnh, 4 kết cục, 6 lựa chọn · 2 cờ: `highway_locked`, `thermal_confirmed` · 1 lượt chơi 187–418s (trung vị 285.5s)

**Cấu trúc:** Phân tích tần số tiếng còi tàu hỏa và nhịp gờ giảm tốc cầu cảng để khoanh vùng chiếc xe bắt cóc, hay nghe theo lệnh cấp trên đóng cuộc gọi?

> Tại Trung tâm Điều phối Khẩn cấp 911 Seattle lúc 23:50 đêm mưa bão, nữ điều phối viên trưởng Siena Vance nhận được cuộc gọi từ chiếc đồng hồ thông minh của cô gái trẻ Maya đang bị nhốt trong cốp một chiếc xe đen không biển số lao nhanh ra bến phà biên giới. Trưởng ca corrupt Sergeant Ross ép Siena phân loại đây là 'cuộc gọi báo giả' và điều xe tuần tra đi hướng khác để bảo vệ đường dây buôn lậu tại Cảng Bắc — buộc Siena phải dùng phân tích âm thanh môi trường và hướng dẫn nạn nhân đạp bung dây đèn hậu để chặn đứng chiếc xe!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `highway_locked` | Bạn chưa khóa tọa độ Cao tốc số 9 |
| `thermal_confirmed` | Bạn chưa quét nhiệt xác nhận con tin trong cốp xe |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Cuộc Gọi Cầu Cứu Lúc 23:50 Từ Trong Cốp Xe & Lệnh Hủy Hồ Sơ Đáng Ngờ"]
    S01 --> C1{"LỰA CHỌN 1: Cuộc Gọi Cầu Cứu Lúc 23:50 Từ T…"}
    C1 -->|"1A · [Định vị sóng âm & Hướng dẫn đạp đèn hậu 🔍] Tách tiếng còi tàu + nhịp cầu cảng… (đặt cờ HIGHWAY_LOCKED)"| S01_INSPECT
    C1 -->|"1B · [Tranh cãi trực tiếp với Ross] Chất vấn tại sao Ross biết điểm đến là Cảng 14"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC ĐỊNH VỊ ÂM THANH 🔍] Tách Nhịp Gờ Giảm Tốc Cầu Treo & Bảo Nạn Nh…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Tách Nhịp Gờ Giảm Tốc Cầu Treo…"}
    C2 -->|"2A · [Truy xuất biển số giả qua Camera nhiệt 🔍] Quét nhiệt độ khoang cốp xe trên cổn… (đặt cờ THERMAL_CONFIRMED)"| S01_CLUE_HUB
    C2 -->|"2B · [Hội tụ Bàn Điều Phối 💎] Đối mặt với Ross và Bree khi chúng tới kiểm tra màn hì…"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Ross & Bree Cố Tình Rút Chốt Cảnh Sát Cảng 14 Để Mở…"]
    S01_TAUNT --> S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · [QUÉT NHIỆT TRẠM THU PHÍ 🔍] Ảnh Nhiệt Hồng Ngoại Xác Nhận Con Tin Tro…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Ảnh Nhiệt Hồng Ngoại Xác Nhận C…"}
    C3 -->|"3A · [Bước chuyển kịch tính ⚡] [ĐƯỜNG HẦM CAO TỐC SỐ 9 🚓] Mất Sóng 30 Giây Trong Hầm…"| S02_TUNNEL_PURSUIT
    C3 -->|"3B · [Hội tụ Đối đầu 💎] Quay lại bàn điều phối khi Ross ra lệnh rút hết xe cảnh sát"| S01_TAUNT
    C3 -->|"3C · [Tương kế tựu kế 🩸] Giả vờ ký tờ phiếu đóng cuộc gọi phụ để rảnh tay phát lệnh…"| S03
    S01_PRESSURE["S01_PRESSURE · [ÁP LỰC TRONG CA TRỰC 🎧] Ross Dọa Đuổi Việc Siena & Lý Do Thật Khiến…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Ross Dọa Đuổi Việc Siena & Lý D…"}
    C4 -->|"4A · [Tương kế tựu kế 🩸] Giả vờ ký tờ phiếu đóng cuộc gọi phụ để rảnh tay phát lệnh…"| S03
    C4 -->|"4B · [Phát lệnh SWAT chặn đầu xe ngay 💎] Bấm nút phát tọa độ Cầu Số 9 cho Đội đặc nh… (cần cờ HIGHWAY_LOCKED: đi 1A)"| S02_BRINK
    S02_TUNNEL_PURSUIT["S02_TUNNEL_PURSUIT · [ĐƯỜNG HẦM CAO TỐC SỐ 9 🚓] Mất Sóng 30 Giây Trong Hầm Ngầm & Đếm Giây…"]
    S02_TUNNEL_PURSUIT --> S02
    S03["S03 · Khóa Chữ Ký Điều Động Sai Tuyến Của Ross — Bằng Chứng Phản Bội Không…"]
    S03 --> S03_LINE_OPEN
    S02_BRINK["S02_BRINK · [BIỂN SỐ THẬT 📟] Bree Lén Gửi Biển Số Thật Qua Máy Nhắn & Steele Chỉ…"]
    S02_BRINK --> S02
    S02["S02 · [NÚT HỘI TỤ 2 💎] Bốn Xe Bọc Thép SWAT Khóa Chặt Cầu Cảng 14 & Giải Cứ…"]
    S02 --> S02_TRUNK_OPEN
    S03_LINE_OPEN["S03_LINE_OPEN · [GIỮ MÁY HAY CÚP MÁY 📞] Pin Đồng Hồ Của Maya Còn 3% & Lệnh Của Ross Đ…"]
    S03_LINE_OPEN --> C5{"LỰA CHỌN 5: Pin Đồng Hồ Của Maya Còn 3% & L…"}
    C5 -->|"5A · [Tung Bản đồ Sóng âm & Ảnh nhiệt 💎] Chiếu tọa độ chiếc xe đen và lệnh SWAT chặn… (cần cờ HIGHWAY_LOCKED: đi 1A)"| S02_BRINK
    C5 -->|"5B · [Giật lại quyền điều khiển bàn chính 🔥] Đẩy Bree khỏi bàn máy chủ và khôi phục… (cần cờ HIGHWAY_LOCKED: đi 1A)"| END_REDEEM
    C5 -->|"5C · [Ngắt tai nghe theo lệnh Ross ⛓️] Tháo tai nghe để mặc chiếc xe chạy lên phà (khi CHƯA có cờ HIGHWAY_LOCKED (1A))"| END_KARMA
    S02_TRUNK_OPEN["S02_TRUNK_OPEN · [CỐP XE MỞ RA 🚨] Giọng Maya Qua Bộ Đàm & Ross Bắt Đầu Đổ Tội Cho 'Sự…"]
    S02_TRUNK_OPEN --> C6{"LỰA CHỌN 6: Giọng Maya Qua Bộ Đàm & Ross Bắ…"}
    C6 -->|"6A · [Phát băng ghi âm lời thú tội 500.000 USD của Ross 💎] Bật đoạn ghi âm bàn điều… (cần cờ THERMAL_CONFIRMED: đi 2A)"| S04_BROADCAST
    C6 -->|"6B · [Khép lại ở lỗi nghiệp vụ ⚡] Chỉ để Ross bị cách chức vì sai sót điều phối mà c…"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Loa Trung Tâm 911 Phát Vang Lời Thú Tội Bảo Kê Cảng…"]
    S04_BROADCAST --> S04_DESK_SEVEN
    S04_DESK_SEVEN["S04_DESK_SEVEN · [BÀN SỐ 7 🪪] Steele Hỏi Ai Gửi Biển Số & Siena Bảo Vệ Người Đã Xóa Cả…"]
    S04_DESK_SEVEN --> END_TRUE_SUPREME
    END_REDEEM(["REDEMPTION ENDING · Xé Nát Lệnh Báo Giả & Khóa Kênh Điều Phối Khẩn Cấp (- Nối Tiếp S02)"])
    END_KARMA(["BAD ENDING (KARMA) · Chiếc Xe Đen Kịp Lên Phà Vì Ngắt Máy & Thức Tỉnh Định Vị (- Tua Về S0…"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Cứu Được Con Tin Nhưng Ross Thoát Án Hình Sự (- Tua Lại Phát Băng)"])
    END_TRUE_SUPREME(["TRUE ENDING · Siena Nhậm Chức Giám Đốc Điều Phối 911 & Cuộc Hội Ngộ Xúc Động"])
```

### Tuyến nhân vật
* **Siena:** Nữ Điều Phối Viên Trưởng Tổng Đài 911 / Nữ chính
* **Sgt. Ross:** Trưởng Ca Điều Phối Biến Chất Bảo Kê Bến Cảng
* **Bree:** Nữ điều phối viên tay chân của Ross cố xóa log định vị
* **Commander Steele:** Chỉ Huy Trưởng Lực Lượng Đặc Nhiệm SWAT Liên Bang

**Chủ đề:** Một giọng nói bình tĩnh ở đầu dây bên kia và đôi tai phân tích từng nhịp âm thanh có thể kéo một sinh mạng trở về từ bóng tối

---

### S01 · Cuộc Gọi Cầu Cứu Lúc 23:50 Từ Trong Cốp Xe & Lệnh Hủy Hồ Sơ Đáng Ngờ · 36s

*🎬 HỒI I — MỞ MÀN: Bàn điều phối 911 số 07 · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Giữa ca trực đêm, màn hình của Siena nhấp nháy cuộc gọi SOS không có tọa độ GPS từ nạn nhân bị nhốt trong cốp xe đang lao về hướng cảng. Ngay khi nghe nhắc tới chiếc xe đen hướng ra Cảng số 14, Trưởng ca Sgt. Ross và Bree lập tức bước tới ép Siena đóng cuộc gọi với lý do 'Báo giả' và điều toàn bộ xe tuần tra sang hướng Nam!

**S01_A** (5s) — Tại bàn điều phối số 07: Siena (môi khép) giữ chặt tai nghe, ánh mắt căng thẳng nhìn dải sóng âm cầu cứu từ chiếc xe đang di chuyển. Cắt Hard Cut cực cận màn hình: tín hiệu GPS bị phá sóng nhưng sóng âm tiếng động cơ và tiếng gió rít hiện lên rõ nét.

**DẪN CHUYỆN - SIENA (VO):** "Mười phút. Một cô gái. Một cốp xe đang chạy, không có GPS."

**S01_B** (11s) — Sgt. Ross (SCREEN-LEFT) và Bree (SCREEN-RIGHT) đặt tờ lệnh 'FALSE ALARM OVERRIDE' đè lên bàn phím của Siena. Cắt Hard Cut cận cảnh Ross gằn giọng ra lệnh ngắt đường dây.

**SGT. ROSS (QUÁT GẰN):** "Đóng cuộc gọi này là tin báo giả và điều toàn bộ xe tuần tra về phía Nam ngay! Tuyệt đối KHÔNG được cử xe nào ra Cảng Mười Bốn!"

**S01_C** (12s) — Siena (môi khép) liếc thấy chiếc điện thoại vệ tinh mật trong túi áo của Ross đang nhấp nháy tin nhắn từ 'PIER 14 CARGO'. Cắt Hard Cut cực cận đôi mắt bừng tỉnh của Siena: chính Ross đang bảo kê cho chiếc xe bắt cóc vượt cảng!

**DẪN CHUYỆN - SIENA (VO):** "Khoan đã—tại sao Ross lại biết chiếc xe đang hướng ra Cảng Mười Bốn khi tôi còn chưa nói nửa lời?! Hắn chính là kẻ tiếp tay cho bọn bắt cóc!"

**S01_D** (8s) — Siena (môi khép) nghe giọng cô gái qua tai nghe, tay vẫn đặt trên công tắc đường dây.

**DẪN CHUYỆN - MAYA OVER THE PHONE (VO):** "Xin đừng cúp máy. Tối quá. Em nghe thấy tiếng nước ở đâu đó rất gần."

**[LỰA CHỌN 1]**
* **1A ([Định vị sóng âm & Hướng dẫn đạp đèn hậu 🔍] Tách tiếng còi tàu + nhịp cầu cảng & khóa tọa độ Cao tốc số 9 (`highway_locked=true`))** → `S01_INSPECT` *(đặt cờ HIGHWAY_LOCKED)*
* **1B ([Tranh cãi trực tiếp với Ross] Chất vấn tại sao Ross biết điểm đến là Cảng 14)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC ĐỊNH VỊ ÂM THANH 🔍] Tách Nhịp Gờ Giảm Tốc Cầu Treo & Bảo Nạn Nhân Đạp Vỡ Đèn Hậu Trái! · 32s

*🔍 HỒI II.A: Từ `S01`*

> Siena dùng bộ lọc tần số tách được tiếng lốp xe cán qua 4 gờ nối thép đôi (đặc trưng duy nhất của Cầu Treo Cao Tốc Số 9 hướng ra Cảng 14), đồng thời hướng dẫn nạn nhân rút dây đèn phanh sau bên trái để camera trạm thu phí tự động nhận diện chiếc xe!

**S01_INSPECT_A** (12s) — Siena (môi khép) kéo thanh trượt lọc bỏ tiếng mưa, làm nổi bật tiếng lốp xe cán qua nhịp gờ thép đôi mỗi 2.4 giây. Cắt Hard Cut cực cận màn hình bản đồ: thuật toán khớp âm thanh khoanh tròn đỏ rực vị trí 'HIGHWAY 9 ACOUSTIC LOCK — PIER 14'.

**DẪN CHUYỆN - SIENA (VO):** "Gờ nối thép đôi mỗi hai phẩy bốn giây—đó chính là Cầu Treo Cao Tốc Số Chín! Và cô bé vừa đạp bung đèn hậu bên trái để lộ diện trước camera trạm thu phí!"

**S01_INSPECT_A2** (8s) — Camera hồng ngoại trên cầu treo bắt được hình ảnh chiếc sedan đen vừa có một bên đèn hậu nhấp nháy cấp cứu!

**S01_INSPECT_B** (12s) — Siena âm thầm mở cổng liên lạc trực tiếp nối với Chỉ huy trưởng SWAT Steele và ghi âm toàn bộ bàn điều phối. Cắt Hard Cut cực cận đèn xanh lá 'ALL-UNITS SWAT INTERCEPT LIVE' bật sáng.

**DẪN CHUYỆN - SIENA (VO):** "Kênh đặc nhiệm SWAT đã kết nối ngầm. Giờ hãy để Ross tự phơi bày mệnh lệnh tiếp tay của hắn vào máy ghi âm!"

**[LỰA CHỌN 2]**
* **2A ([Truy xuất biển số giả qua Camera nhiệt 🔍] Quét nhiệt độ khoang cốp xe trên cổng thu phí để xác nhận người bên trong)** → `S01_CLUE_HUB` *(đặt cờ THERMAL_CONFIRMED)*
* **2B ([Hội tụ Bàn Điều Phối 💎] Đối mặt với Ross và Bree khi chúng tới kiểm tra màn hình)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Ross & Bree Cố Tình Rút Chốt Cảnh Sát Cảng 14 Để Mở Đường Cho Xe Bắt Cóc · 31s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`*

> Ngỡ không có ai nghe thấy, Sgt. Ross và Bree ngang nhiên xóa cảnh báo ở Cảng 14 và khoe khoang khoản tiền hoa hồng từ chuyến phà ngầm đêm nay.

**S01_TAUNT_A** (11s) — Bree gõ lệnh rút toàn bộ 3 xe tuần tra khỏi khu vực lối vào Cảng 14. Cắt Hard Cut cận cảnh Bree quay sang cười với Ross.

**BREE (ĐẮC Ý):** "Toàn bộ xe tuần tra đã rút khỏi Cảng Mười Bốn rồi thưa Sếp! Chiếc xe đen đã có làn đường trống tiến thẳng lên phà!"

**S01_TAUNT_B** (12s) — Sgt. Ross chống hai tay lên bàn điều phối của Siena, ngạo nghễ đe dọa. Cắt Hard Cut cận cảnh Ross thú nhận việc dọn đường cho chuyến phà nửa đêm.

**SGT. ROSS (CƯỜI GẰN):** "Chuyến phà nửa đêm nay mang về cho tao nửa triệu đô đấy Siena! Ký xác nhận cuộc gọi báo giả và ngậm miệng lại ngay!"

**S01_TAUNT_C** (8s) — Ngón tay Bree dừng trên phím xóa cảnh báo, mắt thoáng liếc sang đoạn âm thanh cô gái đang khóc.

*[Tiếp tục ▶] Ross gí sát lại → `S01_PRESSURE`*

### S01_CLUE_HUB · [QUÉT NHIỆT TRẠM THU PHÍ 🔍] Ảnh Nhiệt Hồng Ngoại Xác Nhận Con Tin Trong Cốp Xe Đen Cách Cảng 2 Km · 32s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Camera cảm biến nhiệt trên cổng thu phí số 9 ghi rõ bóng nhiệt cơ thể người đang đập tay trong cốp chiếc sedan đen mang biển số giả đang cách bến phà đúng 2 km.

**S01_CLUE_HUB_A** (12s) — Trên màn hình cảm biến nhiệt: hình ảnh hồng ngoại màu cam sáng rực của nạn nhân nằm trong cốp chiếc xe đen hiện lên rõ mồn một. Cắt Hard Cut cận cảnh ánh mắt quyết đoán của Siena.

**DẪN CHUYỆN - SIENA (VO):** "Ảnh chụp nhiệt đã xác nhận có con tin sống trong cốp xe cách Cảng Mười Bốn hai cây số—không kẻ nào có thể vu cho cuộc gọi này là báo giả được nữa!"

**S01_CLUE_HUB_B** (8s) — Trên ảnh nhiệt, bóng người nhỏ trong cốp xe đang đập tay từng hồi, yếu dần.

**S01_CLUE_HUB_C** (12s) — Siena ép chặt tai nghe, mắt không rời bóng nhiệt, giọng dịu đi như nói với em gái.

**SIENA (VÀO TAI NGHE, BÌNH TĨNH):** "Maya, cứ đạp tiếp đi. Chị thấy em rồi. Em không ở một mình trong đó đâu."

**[LỰA CHỌN 3]**
* **3A ([Bước chuyển kịch tính ⚡] [ĐƯỜNG HẦM CAO TỐC SỐ 9 🚓] Mất Sóng 30 Giây Trong Hầm Ngầm & Đếm Giây Chặn Đầu Cửa Hầm!)** → `S02_TUNNEL_PURSUIT`
* **3B ([Hội tụ Đối đầu 💎] Quay lại bàn điều phối khi Ross ra lệnh rút hết xe cảnh sát)** → `S01_TAUNT`
* **3C ([Tương kế tựu kế 🩸] Giả vờ ký tờ phiếu đóng cuộc gọi phụ để rảnh tay phát lệnh vây bắt trên kênh SWAT)** → `S03`

### S01_PRESSURE · [ÁP LỰC TRONG CA TRỰC 🎧] Ross Dọa Đuổi Việc Siena & Lý Do Thật Khiến Bree Làm Theo · 36s

*🎧 HỒI II.C: Từ `S01_TAUNT`*

> Ross rút thẻ nhân viên của Siena khỏi hệ thống và cho cô 60 giây để cúp máy. Trong lúc đó Siena thấy tin nhắn trên điện thoại của Bree: học phí và tiền thuốc cho mẹ cô đều do Ross trả. Kẻ đang xóa dấu vết không phải kẻ ác bẩm sinh, cô ta cũng là con tin.

**S01_PRESSURE_A** (9s) — Ross cầm thẻ nhân viên của Siena lơ lửng trên khe đọc thẻ. Cận cảnh thẻ dừng ngay trên khe đọc, đèn xanh nhấp nháy.

**SGT. ROSS (GẦN NHƯ THÌ THẦM):** "Sáu mươi giây, Siena. Cúp máy đi, không thì cô đừng hòng chạm vào tai nghe nữa."

**S01_PRESSURE_B** (6s) — Điện thoại của Bree sáng lên trên bàn: hóa đơn viện phí của mẹ cô, ghi chú 'Ross đã thanh toán'.

**S01_PRESSURE_C** (10s) — Siena (môi khép) nhìn qua vách ngăn, chạm phải ánh mắt né tránh của Bree.

**DẪN CHUYỆN - SIENA (VO):** "Hắn cũng sở hữu cô ấy. Kẻ như Ross điều hành cả ca trực bằng cách đó."

**S01_PRESSURE_D** (11s) — Bree tiếp tục gõ phím, không ngẩng lên, giọng nhỏ dần.

**BREE (KHÔNG NGẨNG LÊN):** "Đừng nhìn tôi như vậy. Chị không có mẹ đang thở máy."

**[LỰA CHỌN 4]**
* **4A ([Tương kế tựu kế 🩸] Giả vờ ký tờ phiếu đóng cuộc gọi phụ để rảnh tay phát lệnh vây bắt trên kênh SWAT)** → `S03`
* **4B ([Phát lệnh SWAT chặn đầu xe ngay 💎] Bấm nút phát tọa độ Cầu Số 9 cho Đội đặc nhiệm SWAT khi Chỉ huy Steele bước vào)** → `S02_BRINK` *(cần cờ HIGHWAY_LOCKED: đi 1A)* · khi bị khóa: Bạn chưa khóa tọa độ Cao tốc số 9

### S02_TUNNEL_PURSUIT · [ĐƯỜNG HẦM CAO TỐC SỐ 9 🚓] Mất Sóng 30 Giây Trong Hầm Ngầm & Đếm Giây Chặn Đầu Cửa Hầm! · 32s

*🚓 HỒI III.B: Từ `S01_CLUE_HUB`*

> Chiếc sedan đen lao vào Đường hầm Cảng Bắc dài 1,2 km làm tín hiệu âm thanh bị dội vang. Siena tính toán vận tốc 110 km/h của chiếc xe để chỉ đạo đội SWAT giăng đinh chặn ngay cửa ra đường hầm đúng giây thứ 38!

**S02_TUNNEL_PURSUIT_A** (12s) — Siena (môi khép) gõ nhanh công thức tính vận tốc chiếc xe dựa trên độ vang âm thanh trong hầm. Cắt Hard Cut cực cận màn hình: đồng hồ đếm ngược 38 giây tới cửa ra đường hầm Cảng 14.

**DẪN CHUYỆN - SIENA (VO):** "Với vận tốc một trăm mười cây số một giờ, hắn sẽ lao ra khỏi cửa hầm phía Bắc sau ba mươi tám giây nữa—trải thảm đinh chặn đầu ngay!"

**S02_TUNNEL_PURSUIT_A2** (9s) — Camera cửa hầm ghi cảnh đội SWAT trải thảm đinh thép khóa chặt làn đường ra.

**S02_TUNNEL_PURSUIT_B** (11s) — Chỉ huy trưởng Steele cầm bộ đàm ra lệnh cho toàn đội SWAT khóa mục tiêu. Cắt Hard Cut cận cảnh hai luồng đèn pha của chiếc xe bắt cóc vừa lao ra khỏi cửa hầm.

**COMMANDER STEELE (TRÊN BỘ ĐÀM):** "Mục tiêu đã lao ra khỏi cửa hầm—toàn bộ các mũi SWAT khóa chặt vòng vây!"

*[Khóa vòng vây Cảng 14 💎] Giải cứu con tin trực tiếp trên màn hình trung tâm → `S02`*

### S03 · Khóa Chữ Ký Điều Động Sai Tuyến Của Ross — Bằng Chứng Phản Bội Không Thể Chối Cãi · 34s

*🩸 HỒI III: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Siena yêu cầu Ross ký xác nhận mã định danh Chỉ huy trực tiếp lên lệnh rút xe tuần tra khỏi Cảng 14. Vừa thấy chữ ký của Ross đóng xuống, cánh cửa trung tâm bật mở đón Chỉ huy trưởng SWAT Steele!

**S03_A** (12s) — Sgt. Ross tự đắc đóng con dấu mã số cá nhân của hắn lên tờ lệnh hủy tuần tra Cảng 14. Cắt Hard Cut cực cận dòng chữ 'AUTHORIZED BY SGT. ROSS' trên tờ lệnh 'FALSE ALARM OVERRIDE'.

**DẪN CHUYỆN - SIENA (VO):** "Ross vừa tự tay đóng mã số phù hiệu của hắn lên lệnh rút chốt Cảng Mười Bốn—đúng lúc Chỉ huy trưởng Steele bước qua cánh cửa!"

**S03_A2** (5s) — Chỉ huy trưởng SWAT Steele sải bước tiến vào phòng điều phối.

**S03_B** (9s) — Ross đóng dấu lên lệnh ngay trên bàn điều khiển của Siena, không buồn đọc.

**SGT. ROSS (KÝ KHÔNG THÈM NHÌN):** "Xong. Huy hiệu của tôi, quyết định của tôi. Giờ cúp máy cái trò đùa đó đi."

**S03_C** (8s) — Toàn cảnh tầng điều phối tối: cửa kính mở, bóng Chỉ huy Steele bước vào giữa các dãy màn hình.

*[Tiếp tục ▶] Pin đồng hồ của Maya sắp hết → `S03_LINE_OPEN`*

### S02_BRINK · [BIỂN SỐ THẬT 📟] Bree Lén Gửi Biển Số Thật Qua Máy Nhắn & Steele Chỉ Cho Siena 60 Giây · 32s

*📟 HỒI III.C: Từ `S01_PRESSURE`, `S03_LINE_OPEN`*

> Steele chưa tin Siena: bản đồ âm thanh không phải bằng chứng. Đúng lúc đó, máy nhắn của Siena rung lên biển số thật của chiếc sedan, được gửi từ bàn của Bree. Bree không nhìn cô, vẫn tiếp tục gõ phím bên cạnh Ross. Kẻ vừa xóa cảnh báo giờ đang đánh cược cả mẹ mình.

**S02_BRINK_A** (10s) — Chỉ huy Steele khoanh tay nhìn bản đồ âm thanh trên tường, chưa hề gật đầu.

**COMMANDER STEELE (KHOANH TAY):** "Gờ cầu không phải căn cứ. Mang biển số cho tôi, không thì tôi không điều xe bọc thép được."

**S02_BRINK_B** (6s) — Chiếc máy nhắn cũ rung trên mặt bàn Siena, màn hình hiện một dãy biển số xe, người gửi: BÀN 7.

**S02_BRINK_C** (7s) — Bree tiếp tục gõ phím ngay cạnh Ross, không ngẩng lên; chỉ có hơi thở cô gấp hơn một chút.

**S02_BRINK_D** (9s) — Siena (môi khép) đọc dãy biển số rồi tìm về phía bàn số 7.

**DẪN CHUYỆN - SIENA (VO):** "Bàn số 7. Cô ấy vừa đánh cược máy thở của mẹ mình cho một cô gái chưa từng gặp."

*[Tiếp tục ▶] Siena đưa biển số cho Steele → `S02`*

### S02 · [NÚT HỘI TỤ 2 💎] Bốn Xe Bọc Thép SWAT Khóa Chặt Cầu Cảng 14 & Giải Cứu Con Tin Trực Tiếp! · 36s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S02_TUNNEL_PURSUIT`, `S02_BRINK`*

> Siena phóng toàn bộ Bản đồ Sóng âm 'HIGHWAY 9 ACOUSTIC LOCK — PIER 14' và ảnh nhiệt cốp xe lên màn hình tường khổng lồ trước mặt Chỉ huy trưởng Steele. Ngay trên màn hình trực tiếp, 4 xe bọc thép SWAT bật đèn xanh đỏ ép sát chặn đứng chiếc sedan đen cách cầu phà chỉ 50 mét và mở cốp cứu sống Maya!

**S02_A** (12s) — Trên màn hình tường trung tâm: 4 xe đặc nhiệm SWAT khóa chặt đầu và đuôi chiếc sedan đen có đèn hậu trái nhấp nháy ngay trước cổng Cảng 14. Cắt Hard Cut cận cảnh (Góc 2): camera gắn ngực lính SWAT truyền trực tiếp cảnh phá khóa cốp xe, đưa cô gái Maya ra ngoài an toàn.

**DẪN CHUYỆN - SIENA (VO):** "Chiếc xe mục tiêu đã bị khóa chặt cách cầu phà năm mươi mét—và con tin đã được đưa ra khỏi cốp xe an toàn!"

**S02_A2** (7s) — Siena (môi khép) nắm chặt micro tai nghe, đôi mắt ánh lên niềm xúc động nghẹn ngào.

**S02_A3** (5s) — Sgt. Ross và Bree chết trân nhìn màn hình trực tiếp.

**S02_B** (12s) — Chỉ huy trưởng Steele cầm tờ lệnh 'FALSE ALARM OVERRIDE' có đóng dấu của Ross lên chất vấn. Cắt Hard Cut cận cảnh ánh mắt dữ dội của Chỉ huy Steele.

**COMMANDER STEELE (THỊNH NỘ):** "Trung sĩ Ross! Tại sao anh dám ký lệnh báo giả và rút toàn bộ xe tuần tra khỏi hiện trường một vụ bắt cóc thật hả?!"

*[Tiếp tục ▶] Cốp xe được mở → `S02_TRUNK_OPEN`*

### S03_LINE_OPEN · [GIỮ MÁY HAY CÚP MÁY 📞] Pin Đồng Hồ Của Maya Còn 3% & Lệnh Của Ross Đã Có Chữ Ký · 32s

*📞 HỒI III.B: Từ `S03`*

> Đồng hồ của Maya chỉ còn 3% pin, Chỉ huy Steele vừa bước vào nhưng chưa biết gì. Siena có đúng một lượt báo cáo: trình bản đồ âm thanh cho Steele, tự xé lệnh của Ross, hay nghe lệnh và ngắt máy để giữ việc.

**S03_LINE_OPEN_A** (6s) — Biểu tượng pin trên màn hình chuyển đỏ: 3%, bíp từng nhịp đều.

**S03_LINE_OPEN_B** (10s) — Siena cúi sát micro, che miệng khỏi tầm nghe của Ross. Ross đứng ngay sau vai cô, chưa nghe thấy gì.

**SIENA (GẦN NHƯ NÍN THỞ):** "Maya, giữ pin đi em. Đừng nói nữa. Nếu còn nghe chị thì gõ hai cái."

**S03_LINE_OPEN_C** (5s) — Siena bất động chờ đợi; trong tai nghe vang lên hai tiếng gõ yếu ớt, cô khẽ nhắm mắt.

**S03_LINE_OPEN_D** (11s) — Siena (môi khép) đứng dậy quay về phía Chỉ huy Steele, tay vẫn đặt trên công tắc.

**DẪN CHUYỆN - SIENA (VO):** "Một lần báo cáo. Một cơ hội. Mọi việc tiếp theo, tôi làm với chữ ký của hắn trong tay."

**[LỰA CHỌN 5]**
* **5A ([Tung Bản đồ Sóng âm & Ảnh nhiệt 💎] Chiếu tọa độ chiếc xe đen và lệnh SWAT chặn đầu trước mặt Chỉ huy Steele)** → `S02_BRINK` *(cần cờ HIGHWAY_LOCKED: đi 1A)* · khi bị khóa: Bạn chưa khóa tọa độ Cao tốc số 9
* **5B ([Giật lại quyền điều khiển bàn chính 🔥] Đẩy Bree khỏi bàn máy chủ và khôi phục toàn bộ chốt chặn Cảng 14)** → `END_REDEEM` *(cần cờ HIGHWAY_LOCKED: đi 1A)* · khi bị khóa: Bạn chưa khóa tọa độ Cao tốc số 9
* **5C ([Ngắt tai nghe theo lệnh Ross ⛓️] Tháo tai nghe để mặc chiếc xe chạy lên phà)** → `END_KARMA` *(khi CHƯA có cờ HIGHWAY_LOCKED (1A))*

### S02_TRUNK_OPEN · [CỐP XE MỞ RA 🚨] Giọng Maya Qua Bộ Đàm & Ross Bắt Đầu Đổ Tội Cho 'Sự Cố Hệ Thống' · 32s

*🚨 HỒI IV.B: Từ `S02`*

> Maya được đưa ra khỏi cốp xe. Trong khi cả tầng điều phối vỡ òa, Ross đã kịp thì thầm với Steele rằng đây chỉ là lỗi hệ thống và xin xử lý nội bộ. Siena đang cầm đoạn băng ghi âm. Phát nó lên là tự tay kết thúc sự nghiệp của Bree cùng với Ross.

**S02_TRUNK_OPEN_A** (9s) — Máy trôi qua tầng điều phối đang vỡ òa, trên tường màn hình bodycam quay cảnh Maya được bế ra khỏi cốp xe.

**S02_TRUNK_OPEN_B** (11s) — Ross (SCREEN-LEFT) đặt tay lên vai Steele (SCREEN-RIGHT), nói như đồng đội lâu năm.

**SGT. ROSS (HẠ GIỌNG VỚI STEELE):** "Lỗi hệ thống thôi, chỉ huy. Mình xử lý nội bộ. Không ai cần lên báo cả."

**S02_TRUNK_OPEN_C** (12s) — Ngón tay Siena (môi khép) đặt trên phím phát lại, đèn đỏ nhấp nháy. Bree nhìn cô từ phía bên kia phòng, lắc đầu rất khẽ.

**DẪN CHUYỆN - SIENA (VO):** "Đoạn băng này kết liễu hắn. Nó cũng kết liễu Bree. Cái máy thở của mẹ cô ấy không quan tâm ai đúng."

**[LỰA CHỌN 6]**
* **6A ([Phát băng ghi âm lời thú tội 500.000 USD của Ross 💎] Bật đoạn ghi âm bàn điều phối lên hệ thống loa trung tâm (`highway_locked=true`))** → `S04_BROADCAST` *(cần cờ THERMAL_CONFIRMED: đi 2A)* · khi bị khóa: Bạn chưa quét nhiệt xác nhận con tin trong cốp xe
* **6B ([Khép lại ở lỗi nghiệp vụ ⚡] Chỉ để Ross bị cách chức vì sai sót điều phối mà chưa phát băng nhận hối lộ)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Loa Trung Tâm 911 Phát Vang Lời Thú Tội Bảo Kê Cảng 14 Của Ross! · 31s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_TRUNK_OPEN`*

> Hệ thống loa toàn Trung tâm 911 phát vang giọng nói của chính Ross về khoản tiền 500.000 USD bảo kê chuyến phà nửa đêm và lệnh cho Bree xóa chốt tuần tra.

**S04_BROADCAST_A** (12s) — Màn hình sóng âm trung tâm phát lại rõ từng chữ lời thú tội của Ross và Bree. Cắt Hard Cut cận cảnh Ross và Bree bị tước phù hiệu ngay tại bàn điều phối.

**GIỌNG GHI ÂM - SGT. ROSS (QUA LOA TRUNG TÂM):** "Chuyến phà nửa đêm nay mang về cho tao nửa triệu đô! Rút toàn bộ xe tuần tra khỏi Cảng Mười Bốn ngay!"

**S04_BROADCAST_B** (11s) — Chỉ huy trưởng Steele ra hiệu cho hai đặc nhiệm SWAT còng tay cả Ross và Bree. Cắt Hard Cut cận cảnh Steele tuyên bố truy tố hình sự.

**COMMANDER STEELE (RA LỆNH):** "Âm mưu bắt cóc và cản trở công lý! Đưa Trung sĩ Ross vào trại giam liên bang, ngay!"

**S04_BROADCAST_C** (8s) — Bree chậm rãi tháo tai nghe đặt xuống bàn khi giọng Ross vang khắp tầng điều phối.

*[Tiếp tục ▶] Steele quay sang tầng điều phối → `S04_DESK_SEVEN`*

### S04_DESK_SEVEN · [BÀN SỐ 7 🪪] Steele Hỏi Ai Gửi Biển Số & Siena Bảo Vệ Người Đã Xóa Cảnh Báo · 32s

*🪪 HỒI V.B: Từ `S04_BROADCAST`*

> Ross đã bị còng, Chỉ huy Steele quay sang hỏi ai trong tầng này đã xóa cảnh báo và ai đã gửi biển số. Bree đứng dậy định tự nhận. Siena cầm lấy tờ nhật ký, ghi tên mình vào cột người gửi, trả lại cho Bree con đường cuối cùng để giữ máy thở của mẹ.

**S04_DESK_SEVEN_A** (12s) — Chỉ huy Steele giơ nhật ký ca trực lên giữa tầng điều phối đã im lặng.

**COMMANDER STEELE (NHÌN KHẮP PHÒNG):** "Có người trên tầng này đã xóa cảnh báo. Có người khác gửi biển số cho tôi. Là ai?"

**S04_DESK_SEVEN_B** (8s) — Bree đẩy ghế lùi lại, chống tay đứng dậy, mặt trắng bệch nhưng không còn cúi xuống.

**S04_DESK_SEVEN_C** (12s) — Siena (môi khép) cầm bút ghi tên mình vào cột người gửi. Bree nhìn thấy, chậm rãi ngồi xuống, nước mắt rơi không thành tiếng.

**DẪN CHUYỆN - SIENA (VO):** "Cô ấy đã xóa một cảnh báo. Cô ấy cũng đã cứu một mạng người. Nhật ký của tôi chỉ ghi một điều."

*[KẾT CỤC 1 — THĂNG CHỨC CHỈ HUY ĐIỀU PHỐI TỐI CAO 👑] Nhận huy chương Cứu hộ Xuất sắc & chức Giám đốc Trung tâm 911 → `END_TRUE_SUPREME`*

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Xé Nát Lệnh Báo Giả & Khóa Kênh Điều Phối Khẩn Cấp (-> Nối Tiếp S02) *(Redemption)*

Siena giật tờ lệnh 'FALSE ALARM OVERRIDE' xé toạc trước mặt Ross và bấm nút khóa quyền điều khiển khẩn cấp để truyền thẳng tọa độ cho đội SWAT!

**END_REDEEM_Z** (11s) — Hai tay Siena (môi khép) nắm chặt tờ lệnh FALSE ALARM OVERRIDE, chuẩn bị xé.

**DẪN CHUYỆN - SIENA (VO):** "Mười hai năm tôi nghe lệnh hắn. Không phải đêm nay. Không phải khi giọng cô bé còn trong tai tôi."

**END_REDEEM_A** (12s) — Siena xé đôi tờ lệnh hủy cuộc gọi của Ross và ném xuống sàn. Cắt Hard Cut cận cảnh ngón tay Siena ấn nút đỏ truyền tọa độ vây bắt cho đội SWAT.

**SIENA (ĐANH THÉP):** "Không một mạng người nào bị bỏ mặc trong ca trực của tôi đâu Ross! Đội SWAT, chặn đầu Cảng Mười Bốn ngay!"

*Sau kết cục: [⚡ Nối tiếp Màn Vây Bắt Trên Cầu Cảng] Chuyển sang S02 → `S02` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Chiếc Xe Đen Kịp Lên Phà Vì Ngắt Máy & Thức Tỉnh Định Vị (-> Tua Về S01_INSPECT) *(Karma)*

Vì nghe theo lệnh Ross ngắt đường dây, chiếc xe đen kịp lao lên chuyến phà nửa đêm rời bến. Nhìn tín hiệu cầu cứu tắt lịm, Siena bừng tỉnh quay ngược về 5 phút trước để bật bộ lọc sóng âm định vị Cầu Số 9 ngay lập tức!

**END_KARMA_Z** (7s) — Toàn cảnh Siena ngồi một mình trước màn hình, đường tín hiệu của Maya kéo thành một vạch thẳng trong tiếng còi phà xa.

**END_KARMA_A** (11s) — Trên màn hình radar, chấm sáng của chuyến phà rời khỏi Cảng 14 khi cuộc gọi bị ngắt. Cắt Hard Cut đôi mắt bừng tỉnh của Siena khi đồng hồ trung tâm quay ngược về 23:50.

**DẪN CHUYỆN - SIENA (VO):** "Một điều phối viên không bao giờ dập máy trước tiếng kêu cứu! Quay lại năm phút trước—tách âm thanh cầu treo và khóa chặt Cao tốc Số Chín ngay!"

*Sau kết cục: [⏪ Thức tỉnh 5 phút trước — Định vị sóng âm Cầu Số 9 ngay] Quay về S01_INSPECT → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Cứu Được Con Tin Nhưng Ross Thoát Án Hình Sự (-> Tua Lại Phát Băng) *(Bittersweet)*

Con tin đã an toàn nhưng Ross chỉ bị kỷ luật hành chính vì đổ lỗi cho 'sự cố máy tính'. Hãy tua lại để phát đoạn băng nhận hối lộ 500.000 USD tống hắn vào tù!

**END_BITTERSWEET_Z** (8s) — Ross đóng thùng đồ cá nhân, vẫn cười như chưa từng có chuyện gì.

**SGT. ROSS (CƯỜI NHẾCH, DỌN BÀN):** "Nghỉ hành chính thôi, Vance. Lỗi máy tính mà. Ba mươi ngày nữa gặp lại."

**END_BITTERSWEET_A** (12s) — Ross lén nhếch mép cười khi thoát khỏi còng số tám. Cắt Hard Cut cận cảnh bàn tay Siena đặt trên nút phát đoạn băng ghi âm.

**DẪN CHUYỆN - SIENA (VO):** "Hắn đã bán mạng sống của một con tin lấy nửa triệu đô—hãy tua lại và phát lời thú tội của hắn lên loa ngay!"

*Sau kết cục: [⏪ Tua lại phát Băng ghi âm Hối lộ của Ross] Chuyển sang S04_BROADCAST → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Siena Nhậm Chức Giám Đốc Điều Phối 911 & Cuộc Hội Ngộ Xúc Động *(True)*

Cô gái được giải cứu gửi lời cảm ơn nghẹn ngào qua bộ đàm, trong khi Chỉ huy trưởng Steele trao Huy chương Dũng cảm và bổ nhiệm Siena Vance làm Giám đốc Điều hành Trung tâm 911.

**END_TRUE_SUPREME_Z** (10s) — Siena nhắm mắt nghe giọng Maya vang qua bộ đàm, môi khép, nước mắt chảy.

**DẪN CHUYỆN - MAYA OVER THE RADIO (VO):** "Có phải chị đã ở lại với em trên đường dây không? Xin hãy nói với chị ấy em ổn rồi."

**END_TRUE_SUPREME_A** (12s) — Chỉ huy trưởng Steele trang trọng trao tấm phù hiệu vàng 'CHIEF DISPATCH DIRECTOR' cho Siena. Cắt Hard Cut cận cảnh tấm phù hiệu vàng lấp lánh bên cạnh bản đồ 'HIGHWAY 9 ACOUSTIC LOCK'. Cắt Hard Cut góc 3 tôn vinh Siena đứng giữa trung tâm chỉ huy sáng đèn.

**COMMANDER STEELE (TỰ HÀO):** "Đôi tai của cô đã tìm ra một sinh mạng giữa cơn bão đêm nay, Tân Giám đốc Siena Vance!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Trải nghiệm lại ca trực từ Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

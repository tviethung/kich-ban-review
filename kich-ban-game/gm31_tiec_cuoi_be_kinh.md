# KỊCH BẢN PHÂN NHÁNH — TIỆC CƯỚI BỂ KÍNH: BA PHÚT TRƯỚC KHI XẢ NƯỚC

> Bản kịch bản game `GM31` (`kich-ban-game/31_tiec_cuoi_be_kinh`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE GLASS TANK WEDDING: THREE MINUTES BEFORE FLOODING*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Hào môn báo thù, Sinh tồn trong lồng kính, Lật mặt lễ cưới (Wedding Revenge Micro-Drama) · 

**Cơ chế:** kịch bản game GM31 · 8 cảnh, 5 kết cục, 8 lựa chọn · 1 cờ: `mic_live`

**Cấu trúc:** Rút trâm titan của mẹ phá bể kính & bật micro phát loa toàn sảnh, hay lăn tay nhượng cổ phần để được thả ra?

> Ngay giữa lễ cưới hào môn, vị hôn phu Gavin và tiểu tam Chloe nhốt bạn vào chiếc bể kính bát giác trưng bày giữa sảnh tiệc dưới danh nghĩa 'trò đùa thử lòng cô dâu' — nhưng nước lạnh dưới đáy bể đang dâng lên từng giây.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `mic_live` | Bạn chưa bật micro cài áo sang chế độ thu âm (S01_INSPECT) |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Chiếc Lồng Kính Giữa Tiệc Cưới & Bản Hợp Đồng Cướp Cổ Phần"]
    S01 --> C1{"LỰA CHỌN 1: Chiếc Lồng Kính Giữa Tiệc Cưới…"}
    C1 -->|"1A · [Thăm dò & Cài bẫy thu âm] Soi mối hàn lỗi góc trái bể kính & vén khăn voan bật… (đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED)"| S01_INSPECT
    C1 -->|"1B · [Đối đầu trực diện] Cự tuyệt điểm chỉ ngay lập tức, thách thức Gavin và Chloe t…"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Soi Điểm Ứng Suất Kính & Gạt Ngầm Công Tắc Micro Sảnh Tiệc"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Soi Điểm Ứng Suất Kính & Gạt Ng…"}
    C2 -->|"2A · [Kích động kẻ thù thú tội vào Micro (Hội tụ về S01_TAUNT)] Nhìn thẳng vào Chloe… (đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED)"| S01_TAUNT
    C2 -->|"2B · [Tương kế tựu kế giả vờ điểm chỉ (Sang S03)] Đã bật thu âm (REC) — Giả vờ lăn t… (đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED · đặt cờ FEIGNED_SIGN)"| S03
    S01_TAUNT["S01_TAUNT · Chloe Khoe Nhẫn Kim Cương Chiếm Đoạt & Gavin Mở Van Nước Cảnh Cáo"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Chloe Khoe Nhẫn Kim Cương Chiếm…"}
    C3 -->|"3A · [Tương kế tựu kế — Giả vờ điểm chỉ chờ Chủ tịch tới] Chấm mực đỏ lăn tay vào ph… (đặt cờ FEIGNED_SIGN)"| S03
    C3 -->|"3B · [Bình tĩnh soi mối hàn & Bật ngầm Micro (Về S01_INSPECT)] Giả vờ cúi đầu chỉnh… (đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED)"| S01_INSPECT
    C3 -->|"3C · [Phản kích đâm kính trực diện ngay lập tức] Không chờ thêm, đâm thẳng mũi trâm…"| S02
    S03["S03 · Nhánh Nhượng Bộ — Dấu Vân Tay Đỏ & Cú Lật Lọng Trắng Trợn"]
    S03 --> C4{"LỰA CHỌN 4: Nhánh Nhượng Bộ — Dấu Vân Tay Đ…"}
    C4 -->|"4A · [Nín thở theo dõi âm mưu diệt khẩu (Sang S03_BETRAYAL)] Giấu mũi trâm Titan sau… (đặt cờ WITNESSED_CURTAIN_TRAP)"| S03_BETRAYAL
    C4 -->|"4B · [Phản kích đâm rạn mặt kính ngay khi Chủ tịch bước vào (Hội tụ về S02)] Vung mũ… (đặt cờ COUNTERSTRIKE_AFTER_SIGN)"| S02
    S02["S02 · Nhánh Phá Kính — Mạng Nhện Cường Lực Chạy Dọc Vách Bể"]
    S02 --> C5{"LỰA CHỌN 5: Nhánh Phá Kính — Mạng Nhện Cườn…"}
    C5 -->|"5A · [Phát lại bản ghi âm ra loa đại sảnh] Kích hoạt kênh phát lại từ bàn mixer để C… (cần cờ MIC_LIVE: đi 1A hoặc 2A hoặc 2B hoặc 3B)"| S04_BROADCAST
    C5 -->|"5B · [Đập vỡ kính thoát thân ngay] Chưa phát loa, dồn lực đấm vỡ toang vách kính trư…"| S05_CRACK_ONLY
    S03_BETRAYAL["S03_BETRAYAL · Chiếc Chìa Khóa Rơi Vào Xô Đá & Tấm Rèm Nhung Đỏ Bị Kéo Sập"]
    S03_BETRAYAL --> C6{"LỰA CHỌN 6: Chiếc Chìa Khóa Rơi Vào Xô Đá &…"}
    C6 -->|"6A · [Đâm rạn mặt kính trước báo động Chủ tịch (Hội tụ về S02)] Phóng lên đâm mũi tr… (đặt cờ COUNTERSTRIKE_FROM_CURTAIN)"| S02
    C6 -->|"6B · [Lặn xuống đâm nổ van đáy & Xé nát hợp đồng (Sang END_REDEEM)] Nín thở lặn xuốn…"| END_REDEEM
    C6 -->|"6C · [Đập kính van xin trong tuyệt vọng (Sang END_KARMA)] Đập hai tay lên vách kính…"| END_KARMA
    S04_BROADCAST["S04_BROADCAST · Loa Đại Sảnh Vang Dội Lời Thú Tội & Cơn Thịnh Nộ Của Chủ Tịch"]
    S04_BROADCAST --> C7{"LỰA CHỌN 7: Loa Đại Sảnh Vang Dội Lời Thú T…"}
    C7 -->|"7A · [👑 KẾT CỤC 1 — Đập tung vách kính & Tiếp quản quyền lực] Tự tay phá sập lồng kí…"| END_TRUE_SUPREME
    C7 -->|"7B · [🦢 KẾT CỤC 2 — Đập tung vách kính & Trả nhẫn hủy hôn] Phá nát lồng kính, ném tr…"| END_TRUE_ESCAPE
    S05_CRACK_ONLY["S05_CRACK_ONLY · Vách Kính Nổ Tung Nhưng Bàn Mixer Chập Nước & Hợp Đồng Bị Đốt"]
    S05_CRACK_ONLY --> C8{"LỰA CHỌN 8: Vách Kính Nổ Tung Nhưng Bàn Mix…"}
    C8 -->|"8A · [Kích hoạt kênh phát dự phòng từ Micro cài áo (Hội tụ về S04_BROADCAST)] Trước… (đặt cờ USED_BACKUP_TRANSMITTER)"| S04_BROADCAST
    C8 -->|"8B · [Hất tay Gavin & Rời đi (Sang END_BITTERSWEET)] Hất phăng bàn tay giả tạo của G…"| END_BITTERSWEET
    END_REDEEM(["REDEMPTION ENDING · Lặn Đáy Đạp Sập Bể Kính & Xé Nát Hợp Đồng Đẫm Máu"])
    END_KARMA(["BAD ENDING (KARMA) · Cô Dâu Bù Nhìn Trong Chiếc Lồng Hào Môn"])
    END_TRUE_SUPREME(["TRUE ENDING · Phá Kính Đăng Quang & Tiếp Quản Ghế Chủ Tịch"])
    END_TRUE_ESCAPE(["SPECIAL ENDING · Đập Kính Trả Nhẫn & Kiêu Hãnh Rời Khỏi Hào Môn"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Thoát Khỏi Bể Kính Nhưng Chập Mạch Âm Thanh & Mất Chứng Cứ"])
```

### Tuyến nhân vật
* **Nora:** Nora — Cô dâu thừa kế di sản (Nữ chính & Người dẫn chuyện)
* **Gavin:** Gavin — Chú rể phản bội
* **Chloe:** Chloe — Tiểu tam (Em nuôi âm mưu)
* **Chairman Sterling:** Chairman Sterling — Billionaire Patriarch (Chủ tịch tập đoàn)

**Chủ đề:** Bản lĩnh tự cứu và giữ trọn di sản của mẹ trước màn sỉ nhục công khai giữa lễ cưới hào môn

---

### S01 · Chiếc Lồng Kính Giữa Tiệc Cưới & Bản Hợp Đồng Cướp Cổ Phần · 24s

*🎬 HỒI I — CẢNH MỞ MÀN (24s · 4 Shots): Điểm xuất phát của tập phim · Khớp nối vòng lặp từ `END_KARMA`*

> Năm phút trước giờ cử hành hôn lễ tại đại sảnh khách sạn 5 sao Châu Âu, cô dâu thừa kế Nora (Minh Khuê) bị chính vị hôn phu Gavin (Khải Minh) và ả nhân tình Chloe (Bảo Ngọc — em họ kế) lừa nhốt vào một chiếc bể kính pha lê khổng lồ đặt ngay giữa sân khấu tiệc cưới và xả nước ngập kín qua đầu, lấy cớ là 'màn trình diễn ảo thuật nàng tiên cá' để mua vui cho quan khách. Thực chất, chúng ép Nora phải lăn tay điểm chỉ mực đỏ vào bản Phụ lục chuyển nhượng 30% cổ phần Tập đoàn của người mẹ quá cố trước khi Chủ tịch Sterling bước vào sảnh trong 3 phút nữa. Giữa làn nước lạnh buốt, Nora âm thầm rút chiếc trâm ngọc trai bạc 15cm của mẹ ra khỏi búi tóc — bên trong ẩn giấu một mũi kim hợp kim Titan siêu cứng có thể phá vỡ kính cường lực.

**S01_A** (6s) — [0-3s Góc cao 35° dưới nước (High-Angle Underwater MCU)]: Máy quay đặt ngay trên mặt nước nhìn chúc xuống 35° xuyên qua ánh đèn chùm pha lê khúc xạ; Nora chìm hoàn toàn dưới làn nước xanh ngọc (môi khép kín cho giọng đọc nội tâm), tóc nâu và khăn voan bay bồng bềnh không trọng lực, hai bàn tay đập mạnh lên mặt kính trước và ngước mắt nhìn lên đầy chấn động. [3-6s Cắt sang Toàn cảnh đại sảnh (Hard Cut to Wide Ballroom WS)]: Cắt ra góc toàn cảnh ngang tầm mắt giữa đại sảnh tiệc cưới sang trọng, thấy trọn chiếc bể kính pha lê khổng lồ phát sáng trên thảm đỏ với Nora nhỏ bé vùng vẫy bên trong.

**S01_B** (6s) — Cắt sang góc đối diện bên ngoài vách kính (MCU, nền sảnh tiệc sạch không người phụ): Tiểu tam Chloe diện đầm dạ hội kim sa lông vũ hồng phấn đứng sát bên ngoài bể kính; trên bệ đồng ngang của khe đưa giấy đặt sẵn bìa hồ sơ da đen '30% SHARE TRANSFER' và hộp mực đỏ, ngón trỏ phải đeo nhẫn kim cương của Chloe gõ nhẹ lên mép ngoài bệ đồng (không chạm hay đè vào viền khe hở) với nụ cười ngọt ngào giả tạo.

**S01_C** (6s) — Trung cảnh cận (MCU) phóng gần vào chiếc bể kính bát giác (hai thanh trụ đồng mặt trước đi cắt ngang phía trước bờ vai Nora, khẳng định 100% cô nằm gọn bên trong bể kính, mực nước xanh cyan ngang eo, nền sạch không người phụ): cả hai tay Nora ở trên mặt nước — bàn tay trái áp phẳng lên mặt kính trong trước ngực, bàn tay phải cầm chiếc trâm ngọc trai mảnh dài 15cm đã mở nắp để lộ mũi kim titan sắc nhọn chĩa thẳng vào mối hàn lỗi trên thanh trụ đồng bên trái.

**S01_D** (6s) — Trung cảnh cận đôi (Two-Shot MCU) nhìn xuyên qua vách kính trong suốt không có hơi nước với đường mực nước xanh cyan sủi bọt ở đáy khung hình (nền đại sảnh sạch không người phụ): Bên ngoài mặt kính, Chú rể Gavin đeo kính không viền, mặc tuxedo nhung xanh đen cài trâm kim cương ngôi sao đứng bên trái lạnh lùng giơ 3 ngón tay đếm ngược tối hậu thư; Chloe mặc đầm kim sa lông vũ hồng phấn đeo nhẫn kim cương đứng sát bên phải tựa tay lên vai hắn cười khẩy.

**[LỰA CHỌN 1]**
* **1A ([Thăm dò & Cài bẫy thu âm] Soi mối hàn lỗi góc trái bể kính & vén khăn voan bật ngầm chế độ thu âm (REC) Micro)** → `S01_INSPECT` *(đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED)*
* **1B ([Đối đầu trực diện] Cự tuyệt điểm chỉ ngay lập tức, thách thức Gavin và Chloe trước vách kính)** → `S01_TAUNT`

### S01_INSPECT · Soi Điểm Ứng Suất Kính & Gạt Ngầm Công Tắc Micro Sảnh Tiệc · 18s

*🔀 HỒI II.A (18s · 3 Shots): Từ `S01` (chọn Thăm dò & Bật Mic) HOẶC vòng chiến thuật từ `S01_TAUNT` (lùi lại bật thu âm `mic_live=true` trước khi ra đòn)*

> Thay vì hoảng loạn đập kính, Nora giữ cái đầu lạnh. Cô bơi sát lại góc tiếp giáp của vách bể kính pha lê và dùng mũi kim Titan của chiếc trâm ngọc trai chạm thử vào điểm ứng suất của kính cường lực, xác định chính xác tọa độ có thể đâm vỡ vách kính chỉ bằng một đòn. Đồng thời, lợi dụng lúc váy cưới ren trắng xòe rộng che khuất tầm nhìn, bàn tay trái của Nora nhẹ nhàng bấm công tắc chiếc Micro thu âm chống nước gắn ngầm dưới cổ áo (`mic_live = true`, đèn LED đỏ bật sáng), thu trọn từng lời thú tội ngạo mạn của Gavin và Chloe bên ngoài bể kính vào hệ thống âm thanh đại sảnh.

**S01_INSPECT_A** (6s) — Cận cảnh bên trong bể kính khi nước dâng ngang đầu gối: Nora dùng tay trái ấn nhẹ mũi trâm titan vào điểm khuyết của mối hàn đồng góc trái, làm một đường rạn trắng dài 2cm bật lên trong lớp kính cường lực.

**S01_INSPECT_B** (6s) — Cận cảnh Nora bên trong bể kính: cô giả vờ cúi đầu đưa tay chỉnh lại lớp khăn voan cưới trước ngực để che mắt kẻ thù, ngón tay khẽ gạt công tắc bộ phát micro không dây chống nước cài ở cổ áo sang đèn LED xanh lá 'ON' để thu âm ngầm vào bàn mixer.

**S01_INSPECT_C** (6s) — Cắt ra ngoài vách kính (Two-Shot MCU): Gavin đứng bên trái sốt ruột gõ ngón tay lên mặt đồng hồ đeo tay, còn Chloe đứng bên phải khoanh tay cười khẩy ngạo mạn, hoàn toàn không biết mọi lời nói đều đang được thu vào bàn mixer.

**[LỰA CHỌN 2]**
* **2A ([Kích động kẻ thù thú tội vào Micro (Hội tụ về S01_TAUNT)] Nhìn thẳng vào Chloe & Gavin khi chúng tiến sát vách kính để thu trọn lời thú tội!)** → `S01_TAUNT` *(đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED)*
* **2B ([Tương kế tựu kế giả vờ điểm chỉ (Sang S03)] Đã bật thu âm (REC) — Giả vờ lăn tay điểm chỉ để dụ chúng lộ bộ mặt giết người diệt khẩu!)** → `S03` *(đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED · đặt cờ FEIGNED_SIGN)*

### S01_TAUNT · Chloe Khoe Nhẫn Kim Cương Chiếm Đoạt & Gavin Mở Van Nước Cảnh Cáo · 18s

*💎 HỒI II.B — NÚT HỘI TỤ KIM CƯƠNG 1 (18s · 3 Shots): Hội tụ từ `S01_INSPECT` (đã bật `mic_live=true`) HOẶC đi trực tiếp từ `S01`*

> Thấy Nora chưa chịu ký hợp đồng, Chloe cười đắc thắng áp sát vách kính, cố tình giơ bàn tay phải đeo chiếc nhẫn kim cương vuông — kỷ vật đính hôn của mẹ Nora — lên gõ cộp cộp vào mặt kính để khiêu khích, miệng khoe khoang việc ả và Gavin đã biển thủ quỹ từ thiện của mẹ cô suốt 3 năm qua. Bên cạnh, Gavin lạnh lùng nắm cần gạt van xả nước số 2, xả thêm luồng nước áp lực cao vào bể và ra tối hậu thư cuối cùng: Đâm trâm phá kính phản kích ngay lúc này, hay ngoan ngoãn điểm chỉ nhượng 30% cổ phần?

**S01_TAUNT_A** (6s) — Cận cảnh đặc tả (Tight CU) qua mặt kính trong suốt: Chloe đứng sát ngoài bể kính, đưa bàn tay phải lên trước ngực với mặt mu bàn tay hướng ra ống kính để khoe trọn mặt chiếc nhẫn kim cương di sản cỡ lớn ở ngón áp út, ánh mắt cáo già ánh lên vẻ đắc thắng.

**S01_TAUNT_B** (6s) — Trung cảnh cận (MCU) Gavin bên cạnh bệ điều khiển bể kính: hắn lạnh lùng nắm cần gạt van bơm nước thủy lực màu đỏ kéo mạnh sang nấc số 2, làm luồng nước lạnh dưới đáy bể sục bọt dữ dội.

**S01_TAUNT_C** (6s) — Cận cảnh (MCU) bên trong bể kính với mực nước xanh cyan dâng cao ngang ngực: ánh mắt Nora lạnh băng kiên định, hai bàn tay đưa lên trước ngực nắm chặt chiếc trâm ngọc trai titan (tay trái giữ đầu ngọc trai, tay phải đỡ thân kim titan hướng chéo về phía vết rạn trắng trên trụ đồng bên trái).

**[LỰA CHỌN 3]**
* **3A ([Tương kế tựu kế — Giả vờ điểm chỉ chờ Chủ tịch tới] Chấm mực đỏ lăn tay vào phụ lục 30% cổ phần để câu giờ và phơi bày âm mưu diệt khẩu!)** → `S03` *(đặt cờ FEIGNED_SIGN)*
* **3B ([Bình tĩnh soi mối hàn & Bật ngầm Micro (Về S01_INSPECT)] Giả vờ cúi đầu chỉnh khăn voan để bật thu âm (REC) và khóa điểm chết mối hàn trước!)** → `S01_INSPECT` *(đặt cờ MIC_LIVE · đặt cờ WELD_LOCKED)*
* **3C ([Phản kích đâm kính trực diện ngay lập tức] Không chờ thêm, đâm thẳng mũi trâm Titan vào mối hàn lỗi để kích nổ vách kính cường lực!)** → `S02`

### S03 · Nhánh Nhượng Bộ — Dấu Vân Tay Đỏ & Cú Lật Lọng Trắng Trợn · 26s

*🔀 HỒI III (26s · 5 Shots): Từ `S01_TAUNT` HOẶC `S01_INSPECT` — Khi chọn Tương kế tựu kế / Nhượng bộ ấn dấu vân tay đỏ vào hợp đồng*

> Vì sợ ngạt nước trong bể kính kín, Nora đành nhượng bộ. Cô vươn bàn tay phải ướt sũng lên khe hở trên đỉnh bể kính, chấm ngón cái vào hộp mực đỏ rồi ấn dấu vân tay đỏ chói lên ô ký tên của bản hợp đồng '30% SHARE TRANSFER'. Thế nhưng ngay khi vừa rút được tờ hợp đồng có dấu vân tay của Nora về tay, Chloe và Gavin lập tức lộ bộ mặt tàn độc: Thay vì mở van xả nước cứu cô như đã hứa, Gavin lạnh lùng ra lệnh khóa chặt nắp bể để 'biến vụ việc thành tai nạn đuối nước trong lễ cưới'!

**S03_A1** (4s) — Cận cảnh (CU) bên trong bể kính ngập tới cổ: Nora nghiến răng vươn cánh tay trái lên ấn ngón cái tay trái dính mực đỏ tươi lên trang giấy '30% SHARE TRANSFER' đặt trên thành bể kính.

**S03_A2** (4s) — Cắt ra ngoài vách kính (MCU): Chloe rút phắt bìa hồ sơ da đen '30% SHARE TRANSFER' có dấu vân tay đỏ ra khỏi khe đồng, ôm chặt vào ngực với nụ cười đắc thắng.

**S03_B** (6s) — Trung cảnh cận (MCU) Gavin bên ngoài vách kính: thay vì mở khóa như đã hứa, hắn nở nụ cười độc ác rồi bấm nút khóa chốt điện từ màu đỏ trên điều khiển từ xa.

**S03_C** (6s) — Cận cảnh (CU) Chloe bên ngoài vách kính: ả giơ chiếc chìa khóa đồng mở nắp bể kính lên lắc lư ngay sát mặt kính, đáy mắt lộ rõ sát ý muốn biến vụ việc thành tai nạn ngạt nước.

**S03_D** (6s) — Cận cảnh (CU) Nora bên trong bể kính khi nước ngập ngang vai: bàn tay phải còn đỏ vết mực điểm chỉ của cô bấu chặt lên mặt kính, còn tay trái âm thầm rút chiếc trâm titan từ búi tóc ra.

**[LỰA CHỌN 4]**
* **4A ([Nín thở theo dõi âm mưu diệt khẩu (Sang S03_BETRAYAL)] Giấu mũi trâm Titan sau lưng, chờ xem Chloe vứt chìa khóa vào xô đá và Gavin kéo rèm nhung!)** → `S03_BETRAYAL` *(đặt cờ WITNESSED_CURTAIN_TRAP)*
* **4B ([Phản kích đâm rạn mặt kính ngay khi Chủ tịch bước vào (Hội tụ về S02)] Vung mũi trâm Titan đâm toạc mối hàn trụ đồng trước khi chúng kịp kéo rèm!)** → `S02` *(đặt cờ COUNTERSTRIKE_AFTER_SIGN)*

### S02 · Nhánh Phá Kính — Mạng Nhện Cường Lực Chạy Dọc Vách Bể · 26s

*💎 HỒI V — NÚT HỘI TỤ CAO TRÀO 2 (26s · 5 Shots): Hội tụ từ `S03` / `S03_BETRAYAL` (Phản kích sau khi lật tẩy màn kịch điểm chỉ), từ `S01_TAUNT` (Đâm kính trực diện), hoặc nối tiếp từ `END_REDEEM`*

> Nora dồn toàn bộ sức lực đâm thẳng mũi kim Titan của chiếc trâm ngọc trai vào đúng điểm yếu ở góc vách bể kính pha lê! Một mạng lưới vết nứt trắng bạc như mạng nhện bùng nổ khắp mặt kính dày, nước từ trong bể phun thành tia mảnh qua khe nứt. Đúng khoảnh khắc Gavin và Chloe giật mình lùi lại, cánh cửa đại sảnh bật mở: Chủ tịch Sterling (chủ tọa hôn lễ kiêm Chủ tịch Hội đồng Quản trị) chống gậy đầu rồng vàng bước vào trên thảm đỏ! Gavin lập tức diễn kịch vu khống Nora 'hối hận muốn hủy hôn nên đập phá lễ cưới'. Từ bên trong vách kính rạn nứt, Nora đứng trước hai quyết định sinh tử: Bấm nút phát lại bản ghi âm ra loa toàn sảnh (nếu đã bật mic ở `S01_INSPECT`), hay đập vỡ tung bể kính thoát ra ngay!

**S02_A1** (4s) — Đặc tả cận cảnh (ECU) bên trong bể kính ngập ngang ngực: hai bàn tay Nora nắm chặt chiếc trâm ngọc trai đâm mạnh mũi kim titan sắc nhọn thẳng vào điểm khuyết của mối hàn đồng bên trái, làm bật lên tia rạn trắng đầu tiên.

**S02_A2** (4s) — Trung cảnh cận (MCU) bên trong bể kính: từ mũi trâm titan găm ở trụ đồng trái, hàng ngàn vết nứt mạng nhện trắng xóa lan nhanh khắp toàn bộ mặt kính cường lực phía trước gương mặt kiên định của Nora.

**S02_B** (6s) — Cắt sang phản ứng bên ngoài vách kính rạn (Two-Shot MCU): các tia nước mảnh bắn xuyên qua khe nứt làm ướt áo tuxedo nhung xanh đen của Gavin; hắn hoảng loạn hét vào bộ đàm gọi bảo vệ trong khi Chloe luống cuống rút điện thoại.

**S02_C** (6s) — Cắt thẳng ra cửa đại sảnh (Low-Angle Hero MS): Hai cánh cửa gỗ lớn bật mở, Chủ tịch Sterling chống cây gậy gỗ mun đầu rồng uy nghiêm bước dọc thảm đỏ với ánh mắt sắc lạnh.

**S02_D** (6s) — Cận cảnh (CU) Nora bên trong bể kính rạn trắng khi nước ngập ngang ngực: bàn tay phải cô đặt lên nút phát lại (Playback) của bộ micro cài áo, bàn tay trái nắm chặt đốc trâm titan nhìn thẳng về phía Chủ tịch Sterling vừa tới.

**[LỰA CHỌN 5]**
* **5A ([Phát lại bản ghi âm ra loa đại sảnh] Kích hoạt kênh phát lại từ bàn mixer để Chủ tịch nghe trọn lời đe dọa của chúng!)** → `S04_BROADCAST` *(cần cờ MIC_LIVE: đi 1A hoặc 2A hoặc 2B hoặc 3B)* · khi bị khóa: Bạn chưa bật micro cài áo sang chế độ thu âm (S01_INSPECT)
* **5B ([Đập vỡ kính thoát thân ngay] Chưa phát loa, dồn lực đấm vỡ toang vách kính trước khi bảo vệ ập tới (dẫn tới chập bàn mixer)!)** → `S05_CRACK_ONLY`

### S03_BETRAYAL · Chiếc Chìa Khóa Rơi Vào Xô Đá & Tấm Rèm Nhung Đỏ Bị Kéo Sập · 18s

*🔀 HỒI IV (18s · 3 Shots): Nối tiếp từ `S03` — Khi Chloe thả chìa khóa vào xô đá sâm-panh và Gavin giật sập rèm nhung đỏ bao kín bể kính*

> Chloe cười man rợ giơ chiếc chìa khóa đồng của bể kính lên trước mặt Nora rồi thẳng tay thả tõm nó vào xô đá ướp rượu champagne bên cạnh. Gavin đóng sập nắp kính trên đỉnh bể, quấn xích sắt khóa chặt lại và kéo tấm rèm nhung đỏ khổng lồ của sân khấu khép kín quanh bể kính, bỏ mặc Nora chìm trong bóng tối và làn nước đang dâng kín trần bể. Trong giây phút sinh tử cuối cùng, Nora nhìn xuống đáy bể thấy nắp van xả áp lực bằng thép — cô phải chọn: Lặn xuống đáy bể dùng trâm Titan bẩy tung van xả đáy, hay đập tay lên kính cầu cứu trong tuyệt vọng?

**S03_BETRAYAL_A** (6s) — Trung cảnh cận (MCU) Chloe đứng cạnh bàn tiệc: ả lạnh lùng buông ngón tay thả chiếc chìa khóa đồng mở bể kính rơi thẳng vào xô nước đá ướp sâm-panh.

**S03_BETRAYAL_B** (6s) — Trung cảnh cận góc thấp (Low-Angle MCU): Gavin nắm dây thừng vàng giật mạnh, kéo tấm rèm nhung đỏ khổng lồ của sân khấu sập xuống bao kín quanh bể kính.

**S03_BETRAYAL_C** (6s) — Cận cảnh dưới nước (Underwater CU) bên trong bể kính bị trùm rèm: Nora nín thở nhìn xuống cụm van xả áp bằng đồng dưới sàn bể đang rung bần bật, bàn tay cô siết chặt chiếc trâm titan chuẩn bị lao xuống đâm gãy van.

**[LỰA CHỌN 6]**
* **6A ([Đâm rạn mặt kính trước báo động Chủ tịch (Hội tụ về S02)] Phóng lên đâm mũi trâm Titan làm rạn nổ mặt kính đúng lúc Chủ tịch Sterling bước vào đại sảnh!)** → `S02` *(đặt cờ COUNTERSTRIKE_FROM_CURTAIN)*
* **6B ([Lặn xuống đâm nổ van đáy & Xé nát hợp đồng (Sang END_REDEEM)] Nín thở lặn xuống đáy bể, dùng trâm Titan bẩy gãy van xả áp và lao ra giật lại hợp đồng!)** → `END_REDEEM`
* **6C ([Đập kính van xin trong tuyệt vọng (Sang END_KARMA)] Đập hai tay lên vách kính cầu xin Gavin dừng máy bơm...)** → `END_KARMA`

### S04_BROADCAST · Loa Đại Sảnh Vang Dội Lời Thú Tội & Cơn Thịnh Nộ Của Chủ Tịch · 18s

*💎 HỒI VI.A — NÚT HỘI TỤ VẠCH MẶT 3 (18s · 3 Shots): Hội tụ từ `S02` (Phát loa trực tiếp), từ `S05_CRACK_ONLY` (Phát kênh dự phòng), hoặc từ nút Phục Hận của `END_BITTERSWEET`*

> Trước mặt Chủ tịch Sterling và hàng trăm quan khách hào môn, Nora ở trong bể kính rạn nứt lạnh lùng bấm nút phát sóng trên chiếc micro cổ áo. Ngay lập tức, giọng nói thật của Gavin và Chloe vang vọng khắp dàn loa đại sảnh: thừa nhận âm mưu nhốt Nora vào bể nước để cướp 30% cổ phần và việc biển thủ quỹ từ thiện! Chủ tịch Sterling giận dữ nện mạnh cây gậy đầu rồng vàng xuống sàn đá cẩm thạch, còn Gavin và Chloe tái mét mặt mày, quỳ sụp xuống thảm đỏ trong sự khinh bỉ của cả khán phòng. Nora vung trâm chuẩn bị phá nốt vách kính để bước ra định đoạt số phận của mình.

**S04_BROADCAST_A** (6s) — Cận cảnh (CU) Nora trong làn nước dâng sát cằm: tay phải cô bấm nút phát lại trên micro cài áo để phát đoạn ghi âm vang dội khắp loa đại sảnh, đồng thời tay trái giơ tờ phụ lục '30% SHARE TRANSFER' áp chặt lên mặt kính rạn!

**S04_BROADCAST_B** (6s) — Cắt sang Trung cảnh cận (Two-Shot MCU) trên thảm đỏ: Chủ tịch Sterling thịnh nộ nện mạnh cây gậy đầu rồng xuống sàn đá với ánh mắt rực lửa, chỉ thẳng vào mặt Gavin đang tái mét quỳ sụp xuống dưới ánh đèn flash của báo giới.

**S04_BROADCAST_C** (6s) — Cận cảnh (CU) Nora bên trong bể kính khi tâm vách kính phồng rạn dưới áp lực nước ngập tới cằm: cô nâng mũi trâm titan đặt vào tâm điểm nứt chuẩn bị tự tay phá tan chiếc lồng.

**[LỰA CHỌN 7]**
* **7A ([👑 KẾT CỤC 1 — Đập tung vách kính & Tiếp quản quyền lực] Tự tay phá sập lồng kính, lột lại nhẫn của mẹ và nhận con dấu Chủ tịch Tập đoàn!)** → `END_TRUE_SUPREME`
* **7B ([🦢 KẾT CỤC 2 — Đập tung vách kính & Trả nhẫn hủy hôn] Phá nát lồng kính, ném trả nhẫn cưới vào mặt Gavin và kiêu hãnh bước ra ánh nắng tự do!)** → `END_TRUE_ESCAPE`

### S05_CRACK_ONLY · Vách Kính Nổ Tung Nhưng Bàn Mixer Chập Nước & Hợp Đồng Bị Đốt · 20s

*🔀 HỒI VI.B (20s · 4 Shots): Từ `S02` — Khi chọn Đập vỡ kính thoát ra ngay làm nước tràn chập bàn Mixer và Gavin kịp đốt tờ hợp đồng*

> Vì không thu âm (hoặc nóng vội phá kính ngay mà chưa phát loa), Nora đâm vỡ toang vách bể kính pha lê! Hàng khối nước xanh ngọc cùng mảnh kính vỡ trào ập xuống thảm đỏ, cuốn phăng bàn điều khiển âm thanh (Mixer) cạnh sân khấu làm chập điện nổ tung tóe, khiến mọi dữ liệu âm thanh bị xóa sổ hoàn toàn. Lợi dụng lúc hỗn loạn không còn bằng chứng ghi âm, Gavin nhanh tay bật chiếc bật lửa vàng đốt cháy tờ hợp đồng chuyển nhượng 30% cổ phần để phi tang chứng cứ ép cung, đồng thời lao tới định nắm cổ tay Nora kéo đi dưới danh nghĩa 'đưa cô dâu đi thay đồ'.

**S05_CRACK_ONLY_A1** (4s) — [0-2s Trung cảnh cận dưới nước (Underwater MCU)]: Nora ở trong bể kính ngập nước dồn toàn lực đâm mũi trâm bạc ngọc trai 15cm xuyên thủng tâm điểm rạn làm tia nước áp lực cao phụt ra ngoài. [2-4s Cắt sang Góc ngoài đại sảnh nước tràn ập xuống thảm đỏ (Hard Cut to Exterior Ballroom Flood MS)]: Cắt ra góc nhìn từ ngoài đại sảnh khi vách kính trước vỡ tung và cả biển nước xanh ngọc ồ ạt chảy trào từ trong bể ập xuống ngập tràn thảm đỏ.

**S05_CRACK_ONLY_A2** (4s) — Cắt ra thảm đỏ đại sảnh sau khi bể kính đã sập hoàn toàn (MCU): Nora trong bộ váy cưới ren trắng ướt sũng bước hiên ngang qua làn nước và các hạt kính vỡ vụn trên thảm đỏ dưới ánh đèn chùm vàng rực.

**S05_CRACK_ONLY_B** (6s) — Cắt sang Gavin và Chloe trên sàn tiệc ngập nước (Two-Shot MCU): dòng nước tràn làm bàn mixer âm thanh cạnh sân khấu chập điện bốc khói, trong khi Gavin vội vã chộp tờ phụ lục '30% SHARE TRANSFER' dí vào ngọn nến bạc đốt cháy thành tro.

**S05_CRACK_ONLY_C** (6s) — Trung cảnh cận 2 người (Two-Shot MCU): Giữa thảm đỏ ngập mảnh kính vỡ và tro giấy đen, Gavin đứng dậy chìa bàn tay ra trước mặt Nora giả vờ đỡ cô nhưng đáy mắt lộ vẻ đắc thắng; Nora nhìn hắn với ánh mắt khinh bỉ tột cùng.

**[LỰA CHỌN 8]**
* **8A ([Kích hoạt kênh phát dự phòng từ Micro cài áo (Hội tụ về S04_BROADCAST)] Trước khi Gavin kịp chối tội, bấm phát bản ghi âm dự phòng lên loa trần đại sảnh!)** → `S04_BROADCAST` *(đặt cờ USED_BACKUP_TRANSMITTER)*
* **8B ([Hất tay Gavin & Rời đi (Sang END_BITTERSWEET)] Hất phăng bàn tay giả tạo của Gavin, giữ trọn cổ phần và tuyên bố hủy hôn rời lễ cưới!)** → `END_BITTERSWEET`

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Lặn Đáy Đạp Sập Bể Kính & Xé Nát Hợp Đồng Đẫm Máu *(Redemption)*

Không chấp nhận chết ngạt sau tấm rèm nhung đỏ, Nora lặn thẳng xuống đáy bể kính, dùng cả hai tay cắm chặt chiếc trâm Titan của mẹ vào khe nắp van xả áp lực bằng thép và bẩy tung chốt khóa! Áp lực nước khổng lồ cuộn thành lốc xoáy làm nổ tung chân đế bể kính, hất văng tấm rèm nhung đỏ và cuốn ngã cả Gavin lẫn Chloe ngay trên sân khấu. Giữa dòng nước chảy xiết trên sàn đá, Nora lao tới giật lại bản hợp đồng có dấu vân tay đỏ từ tay Chloe và xé nát thành từng mảnh trước mắt Chủ tịch Sterling vừa bước vào!

**END_REDEEM_A1** (4s) — Trung cảnh cận dưới đáy bể kính (Underwater MCU): Nora nín thở (môi khép kín), dùng hai tay cắm sâu mũi trâm titan vào khe van xả áp bằng đồng dưới đáy bể và bẩy mạnh làm bọt khí phun trào dữ dội.

**END_REDEEM_A2** (4s) — Cắt ra sàn đại sảnh ngập nước sau khi bể kính đã vỡ sập xuyên qua tấm rèm nhung đỏ (MCU): Nora ướt sũng đứng dậy hiên ngang từ giữa những mảnh kính cường lực vỡ vụn, tay nắm chặt chiếc trâm titan.

**END_REDEEM_B** (6s) — Trung cảnh cận 2 người (Two-Shot MCU): Giữa đống mảnh kính vỡ trên sàn, Nora lao tới giật phắt tờ phụ lục '30% SHARE TRANSFER' có dấu vân tay đỏ khỏi tay Chloe rồi xé toạc làm đôi!

**END_REDEEM_C** (6s) — Cắt sang phản ứng của Gavin và Chloe trên sàn kính vỡ (Two-Shot MCU): những mảnh giấy hợp đồng trắng xóa rách nát có vết mực đỏ bay tả tơi rơi phủ lên gương mặt kinh hoàng của hai kẻ phản bội.

**END_REDEEM_D** (6s) — Bước ra khỏi hiện trường hỗn loạn, Nora nâng bàn tay phải còn hằn vết mực đỏ điểm chỉ và bàn tay trái cầm chiếc trâm titan đã cong mũi lên ngang tầm mắt như một lời cảnh tỉnh khắc cốt ghi tâm.

*Sau kết cục: [⚡ Nối tiếp Cao trào Đại sảnh (Sang S02 -> S04_BROADCAST)] Sau khi xé nát hợp đồng, đối chất trực diện khi Chủ tịch Sterling bước vào đại sảnh (+70s) → `S02` · [🔄 Khép lại Kết cục 4 & Chơi lại từ đầu (S01)] → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Cô Dâu Bù Nhìn Trong Chiếc Lồng Hào Môn *(Karma)*

Nora tuyệt vọng đập hai bàn tay lên vách kính dày nhưng tiếng động hoàn toàn bị tiếng nhạc giao hưởng và tiếng cụng ly rượu mừng ngoài đại sảnh nuốt chửng. Bên ngoài tấm rèm nhung, Gavin và Chloe thản nhiên nâng ly champagne ăn mừng 30% cổ phần vừa cướp được. Bên trong lồng kính ngập nước, ý thức của Nora mờ dần khi giọt nước mắt hòa vào làn bọt khí — và khung hình kết thúc ở góc cao 35 độ nhìn xuống mặt Nora ép hai bàn tay lên kính, khớp liền mạch 100% (Seamless Loop) quay trở về giây `0.0s` của Cảnh mở màn `S01` để người chơi làm lại cuộc đời!

**END_KARMA_A** (6s) — Trung cảnh cận 2 người (Two-Shot MCU) tại cửa bể kính mở hé: Chloe dí sát màn hình điện thoại hiện chữ đỏ '30% SHARES TRANSFERRED' báo đã sang tên xong cổ phần ngay trước gương mặt kiệt sức của Nora.

**END_KARMA_B** (6s) — Trung cảnh cận 2 người (Two-Shot MCU): Chưa kịp bước ra, Nora đã bị Gavin lạnh lùng đẩy ngửa vào lại trong bể kính bát giác rồi sập cánh cửa kính khóa chặt chốt đồng lại.

**END_KARMA_C** (6s) — [0-3s Trung cảnh đôi bên ngoài bể kính (Two-Shot MCU)]: Chloe (mắt trang điểm khói sắc sảo không đeo kính, tay đeo nhẫn kim cương của mẹ Nora) tình tứ khoác tay Gavin (đeo kính không viền) cùng nâng hai ly champagne vàng. [3-6s Cắt sang Cận cảnh đơn Chloe (Hard Cut to Solo Close-Up of Chloe)]: Cắt vào góc cận riêng gương mặt Chloe (mắt trần hoàn toàn không đeo kính) cười đắc thắng cụng nhẹ ly champagne vào mặt kính ăn mừng.

**END_KARMA_D** (6s) — Cận cảnh trung (MCU) Nora bên trong bể kính khi nước lạnh lại bơm dâng lên quanh váy cưới, hai bàn tay cô áp phẳng lên mặt kính mờ sương với ánh mắt rực lửa — khớp nối hoàn hảo 100% về khung hình mở đầu S01_A!

*Sau kết cục: [⏪ Thức tỉnh 3 phút trước (Nhảy thẳng vào S01_INSPECT)] Thực hiện lời thề: Bật ngầm Micro thu âm & dùng trâm Titan đập nát lồng kính (+106s) → `S01_INSPECT` · [🔄 Vòng lặp Seamless Loop (Quay về Cảnh Mở Màn S01)] Khớp nối 100% khung hình cuối về đầu Tập 1 → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Phá Kính Đăng Quang & Tiếp Quản Ghế Chủ Tịch *(True)*

Sau khi bản ghi âm vạch trần toàn bộ tội ác của Gavin và Chloe trước toàn thể đại sảnh, Nora đâm mũi trâm Titan phá nổ vách kính pha lê, hiên ngang bước ra trên thảm đỏ trong bộ váy cưới ren trắng ướt sũng lấp lánh như nữ hoàng. Chủ tịch Sterling đích thân bước tới trao tận tay Nora chiếc Ấn Vàng Chủ Tịch Tập Đoàn và micro pha lê, đồng thời ra lệnh cho đội vệ sĩ áp giải Gavin và Chloe giao cho cảnh sát kinh tế. Nora giơ cao chiếc ấn vàng dưới ánh đèn chùm rực rỡ, chính thức trở thành Tân Chủ Tịch tối cao.

**END_TRUE_SUPREME_A1** (4s) — [0-2s Trung cảnh cận dưới nước (Underwater MCU)]: Nora chìm trong làn nước xanh ngọc, hai tay nắm chặt trâm bạc ngọc trai 15cm đâm mạnh mũi kim titan vào tâm vết nứt làm các tia nước áp lực cao và bọt khí trắng xóa phụt qua khe kính. [2-4s Cắt sang Toàn trung cảnh bên ngoài (Hard Cut to Exterior Ballroom MS)]: Mặt kính cường lực vỡ toang dưới áp lực nước, một thác nước xanh ngọc khổng lồ đổ ầm ầm xuống thảm đỏ theo trọng lực tự nhiên trong khi Nora bước xuyên qua màn nước đổ.

**END_TRUE_SUPREME_A2** (4s) — Cắt ra thảm đỏ đại sảnh sau khi bể kính đã sập hoàn toàn (MCU): Nora trong bộ váy cưới ren trắng ướt sũng bước hiên ngang qua làn nước và các hạt kính vỡ vụn trên thảm đỏ dưới ánh đèn chùm vàng rực.

**END_TRUE_SUPREME_B** (6s) — Trung cảnh cận 2 người (Two-Shot MCU) trên thảm đỏ: Chủ tịch Sterling trang trọng trao hộp gỗ sơn mài đựng con dấu vàng Chủ tịch tập đoàn vào tay Nora dưới ánh đèn flash rực rỡ của báo giới.

**END_TRUE_SUPREME_C** (6s) — Cận cảnh 2 người (Two-Shot CU): Nora một tay ôm hộp ấn vàng Chủ tịch, tay phải vươn ra tháo phắt chiếc nhẫn kim cương di sản của mẹ khỏi ngón tay đang run rẩy của Chloe.

**END_TRUE_SUPREME_D** (6s) — Cận cảnh uy quyền (Hero MCU) trên bục danh dự đại sảnh: Nora kiêu hãnh nâng hộp ấn vàng Chủ tịch cùng chiếc trâm titan của mẹ dưới ánh đèn chùm pha lê rực rỡ.

*Sau kết cục: [🦢 Xem tiếp Kết cục Song song (END_TRUE_ESCAPE)] Thưởng thức nhánh Tự Do Kiêu Hãnh: Ném trả nhẫn cưới & Rời bỏ hào môn (+26s) → `END_TRUE_ESCAPE` · [🔄 Chơi lại từ đầu Tập 1 (S01)] Khởi động lại phiên chơi mới → `S01`*

#### END_TRUE_ESCAPE · SPECIAL ENDING – Đập Kính Trả Nhẫn & Kiêu Hãnh Rời Khỏi Hào Môn *(Kết phụ)*

Vách bể kính vỡ tung, Nora bước ra giữa đại sảnh trong tiếng vỗ tay kinh ngạc của quan khách khi bộ mặt thật của đôi gian phu dâm phụ đã bị phơi bày. Gavin hoảng loạn quỳ sụp xuống chân cô cầu xin tha thứ, nhưng Nora chỉ lạnh lùng tháo chiếc nhẫn đính hôn kim cương khỏi ngón tay, thả rơi thẳng vào ly rượu champagne vàng sủi bọt trên khay của bồi bàn, rồi quay lưng sải bước kiêu hãnh qua cánh cửa đại sảnh mở rộng đón ánh nắng tự do.

**END_TRUE_ESCAPE_A1** (4s) — [0-2s Trung cảnh động (Dynamic Action MS)]: Từ tư thế hơi khuỵu gối giữa làn nước xanh ngọc và mảnh kính vỡ đang trào ra trong ảnh mở đầu, Nora đạp mạnh chân đứng thẳng dậy đầy uy lực trong bộ váy cưới ren trắng ướt sũng. [2-4s Cắt sang Trung cảnh chạy về phía trước (Hard Cut to Front-Tracking Running MS)]: Cắt sang góc máy đón trực diện khi Nora lao nhanh và sải bước chạy dứt khoát về phía trước dọc theo thảm đỏ ngập nước.

**END_TRUE_ESCAPE_A2** (4s) — Cắt ra thảm đỏ đại sảnh sau khi bể kính đã sập hoàn toàn (MCU): Nora trong bộ váy cưới ren trắng ướt sũng bước hiên ngang qua làn nước và các hạt kính vỡ vụn trên thảm đỏ dưới ánh đèn chùm vàng rực.

**END_TRUE_ESCAPE_B** (6s) — Trung cảnh cận 2 người (Two-Shot MCU): Đứng trên thảm đỏ ngập mảnh kính vỡ, Nora lạnh lùng rút chiếc nhẫn đính hôn bạch kim khỏi ngón áp út trái rồi ném thẳng xuống vũng nước trước mặt Gavin đang quỳ sụp.

**END_TRUE_ESCAPE_C** (6s) — Trung cảnh cận (MCU) Nora giữ chặt bìa hồ sơ '30% SHARE TRANSFER' nguyên vẹn của mẹ và chiếc trâm ngọc trai, kiêu hãnh quay lưng bước dọc thảm đỏ về phía cửa đại sảnh.

**END_TRUE_ESCAPE_D** (6s) — Nora đẩy tung hai cánh cửa gỗ lớn của đại sảnh tiệc cưới bước ra bậc thềm ngập tràn ánh nắng vàng tự do, khép lại bằng nụ cười kiêu hãnh của người phụ nữ làm chủ vận mệnh.

*Sau kết cục: [👑 Xem tiếp Kết cục Song song (END_TRUE_SUPREME)] Thưởng thức nhánh Đỉnh Cao Quyền Lực: Lột nhẫn của mẹ & Nhận ấn vàng Chủ tịch (+26s) → `END_TRUE_SUPREME` · [🔄 Chơi lại từ đầu Tập 1 (S01)] Khởi động lại phiên chơi mới → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Thoát Khỏi Bể Kính Nhưng Chập Mạch Âm Thanh & Mất Chứng Cứ *(Bittersweet)*

Khi Gavin lao tới định giữ lấy cổ tay Nora sau khi đã đốt tờ hợp đồng, Nora lạnh lùng hất văng tay hắn ra và kề mũi kim Titan sắc lẹm cách cổ họng Gavin chỉ một phân khiến hắn cứng họng không dám tiến tới. Dù giữ nguyên vẹn được 30% cổ phần thừa kế và hủy bỏ hôn lễ ngay tại chỗ, nhưng do bàn mixer âm thanh đã bị nước làm chập cháy, Nora không còn bản ghi âm để tống Gavin và Chloe vào tù ngay lập tức. Cô hiên ngang bước khỏi sảnh cưới, mở đầu cho cuộc chiến thương trường dài hơi.

**END_BITTERSWEET_A** (6s) — Trung cảnh cận 2 người (Two-Shot MCU) trên thảm đỏ ngập mảnh kính vỡ: Nora vung tay phải hất phăng cánh tay đang đưa ra đỡ giả tạo của Gavin ngay bên trên đống tro đen của tờ hợp đồng.

**END_BITTERSWEET_B** (6s) — Trung cảnh cận 2 người (Two-Shot MCU): Khi Chủ tịch Sterling bước tới, do bàn mixer âm thanh phía sau đã bị nước tràn làm chập điện bốc khói nên Gavin lập tức cúi đầu diễn kịch vô tội trước mặt ông nội.

**END_BITTERSWEET_C** (6s) — Trung cảnh cận (MCU) đúng chất cảnh kinh điển của Video 01: Nora ướt sũng nhưng ánh mắt sắc lạnh, dứt khoát giật phăng tấm khăn voan cưới trắng trên đầu ném thẳng xuống sàn kính vỡ tuyên bố hủy hôn!

**END_BITTERSWEET_D** (6s) — Bước ra hành lang khách sạn vắng lặng, Nora dừng bước, tay trái nâng chiếc trâm titan của mẹ, tay phải chạm nhẹ vào bộ phát micro cài áo đã hỏng do chập bàn mixer với ánh mắt trầm ngâm.

*Sau kết cục: [⏪ Phục hận ngay trong Session (Về S04_BROADCAST)] Tua lại khoảnh khắc trước khi chập mạch để Bấm Phát Loa vạch mặt Gavin & Chloe (+44s) → `S04_BROADCAST` · [🔄 Khép lại Kết cục 3 & Chơi lại từ đầu (S01)] → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

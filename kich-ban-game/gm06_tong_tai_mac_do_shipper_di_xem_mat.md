# KỊCH BẢN PHÂN NHÁNH — TỔNG TÀI NGHÌN TỶ MẶC ĐỒ SHIPPER ĐI XEM MẶT & CÔ DÂU BẤT ĐẮC DĨ

> Bản kịch bản game `GM06` (`kich-ban-game/06_tong_tai_mac_do_shipper_di_xem_mat`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *MY FLASH-MARRIAGE HUSBAND IS A CHAEBOL BILLIONAIRE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Ngôn tình Hào môn Ngọt sủng, Tổng tài giả làm Shipper đi xem mặt, Vả mặt bạn trai cũ thực dụng (K-Drama Rom-Com FMV) · Á Đông Hào Môn · Ngôn Tình Cưới Chớp Nhoáng & Tổng Tài Giả Shipper (K-Drama Rom-Com)

**Cơ chế:** kịch bản game GM06 · 11 cảnh, 4 kết cục, 6 lựa chọn · 2 cờ: `fleet_summoned`, `blueprint_spotted` · 1 lượt chơi 176.7–372.3s (trung vị 278.6s)

**Cấu trúc:** Diễn kịch làm anh chồng Shipper nghèo tặng nhẫn kim cương 10 carat 'hàng chợ 50 ngàn won', hay gọi dàn Rolls-Royce Tập đoàn Kang-san tới đón vợ trước mặt gã bạn trai cũ hám danh?

> Để trốn buổi xem mặt do Chủ tịch bà nội sắp đặt tại nhà hàng khách sạn 6 sao The Shilla Seoul, Chủ tịch trẻ Tập đoàn Kang-san Kang Joon-hyuk cố tình khoác áo đồng phục Shipper giao hàng. Không ngờ anh ngồi nhầm vào bàn của nữ kiến trúc sư Han Soo-jin — người đang bị gã bạn trai cũ đào mỏ Park Min-ho và cô vợ sắp cưới giàu xổi Yoo Na-rae cười nhạo 'bị đá nên phải đi xem mặt với thằng shipper'. Soo-jin thẳng thừng đứng ra bảo vệ Joon-hyuk tuyên bố: 'Anh shipper này gấp vạn lần loại đàn ông bán rẻ lương tâm như anh!' — khiến vị Tổng tài lập tức quyết định chiều lòng 'vợ mới cưới' tới bến!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `fleet_summoned` | Bạn chưa đeo nhẫn cho Soo-jin và gọi đoàn xe |
| `blueprint_spotted` | Bạn chưa soi ký hiệu bản quyền gốc ở góc bản vẽ (S01_CLUE_HUB) để tịch thu bản vẽ |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Cuộc Xem Mặt Nhầm Bàn & Màn Đứng Ra Bảo Vệ Chàng Shipper Của Nữ Kiến…"]
    S01 --> C1{"LỰA CHỌN 1: Cuộc Xem Mặt Nhầm Bàn & Màn Đứn…"}
    C1 -->|"1A · [Nhập vai Bạn trai Shipper 🔍] Trao nhẫn & gọi đoàn xe (đặt cờ FLEET_SUMMONED)"| S01_INSPECT
    C1 -->|"1B · [Giữ im lặng] Xem Min-ho và Na-rae giở trò gì"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC NGỌT SỦNG 🔍] Màn 'Diễn Kịch' Trao Nhẫn Kim Cương 15 Tỷ Won 'Hàn…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Màn 'Diễn Kịch' Trao Nhẫn Kim C…"}
    C2 -->|"2A · [Soi hồ sơ Min-ho 🔍] Kiểm tra góc bản vẽ thầu (đặt cờ BLUEPRINT_SPOTTED)"| S01_CLUE_HUB
    C2 -->|"2B · [Xem Min-ho nhận vơ 💎] Để họ tưởng đoàn xe đón mình"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Na-rae Khoe Nhẫn Chế Nhạo Chàng Shipper & Min-ho Kho…"]
    S01_TAUNT --> S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · [PHÁT HIỆN ĐẠO NHÁI 🔍] Bản Thiết Kế Dự Thi Kang-san Tower Của Min-ho…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Bản Thiết Kế Dự Thi Kang-san To…"}
    C3 -->|"3A · [Về bàn số 8 💎] Nghe cặp đôi khoác lác"| S01_TAUNT
    C3 -->|"3B · [Nhường đường 🩸] Để Min-ho chạy ra cúi chào trước"| S03
    S01_PRESSURE["S01_PRESSURE · [ÉP QUỲ GIỮA SẢNH VIP ⚡] Min-ho Đòi Quỳ Xin Lỗi & Điều Soo-jin Không…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Min-ho Đòi Quỳ Xin Lỗi & Điều S…"}
    C4 -->|"4A · [Nhường đường 🩸] Để Min-ho chạy ra cúi chào trước"| S03
    C4 -->|"4B · [Theo dõi góc cột 🥂] Xem Na-rae dồn ép Soo-jin (cần cờ FLEET_SUMMONED: đi 1A)"| S02_BRINK
    S03["S03 · Màn Nhận Vơ Quê Độ Nhất Seoul — Đoàn Vệ Sĩ Đi Ngang Qua Mặt Min-ho Để…"]
    S03 --> S03_TABLE_EIGHT
    S02_BRINK["S02_BRINK · [LỜI THÚ NHẬN CỦA NA-RAE 🥂] 'Tôi Biết Bản Vẽ Đó Của Cô' & Công Ty Cha…"]
    S02_BRINK --> S02
    S03_TABLE_EIGHT["S03_TABLE_EIGHT · [BÀN SỐ 8 ⚡] Soo-jin Đẩy Joon-hyuk Ra Cửa Sau & Đoàn Vệ Sĩ Chỉ Còn Cá…"]
    S03_TABLE_EIGHT --> C5{"LỰA CHỌN 5: Soo-jin Đẩy Joon-hyuk Ra Cửa Sa…"}
    C5 -->|"5A · [Chờ sau cột đá 💎] Mở màn cú lật bài Chủ tịch (cần cờ FLEET_SUMMONED: đi 1A)"| S02_BRINK
    C5 -->|"5B · [Bút vàng bác bỏ 🔥] Gạch chéo hồ sơ của Min-ho (cần cờ FLEET_SUMMONED: đi 1A)"| END_REDEEM
    C5 -->|"5C · [Giữ kín thân phận ⛓️] Đứng yên chưa nhận đoàn vệ sĩ (khi CHƯA có cờ FLEET_SUMMONED (1A))"| END_KARMA
    S02["S02 · [NÚT HỘI TỤ 2 💎] Phanh Áo Shipper Lộ Âu Phục Chủ Tịch & Giá Trị Thật…"]
    S02 --> S02_SHE_KNOWS
    S02_SHE_KNOWS["S02_SHE_KNOWS · [TỔNG TÀI CHE CHỞ 💔] 'Em Bảo Vệ Một Chàng Shipper—Giờ Để Chủ Tịch Kan…"]
    S02_SHE_KNOWS --> C6{"LỰA CHỌN 6: 'Em Bảo Vệ Một Chàng Shipper—Gi…"}
    C6 -->|"6A · [Tịch thu bản vẽ 💎] Bổ nhiệm Soo-jin Tổng Kiến Trúc Sư (cần cờ BLUEPRINT_SPOTTED: đi 2A)"| S04_BROADCAST
    C6 -->|"6B · [Chỉ hủy thầu ⚡] Chưa tịch thu tập bản vẽ gốc"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Min-ho Bị Đá Ngay Tại Chỗ & Công Bố Tân Tổng Kiến Tr…"]
    S04_BROADCAST --> END_TRUE_SUPREME
    END_REDEEM(["REDEMPTION ENDING · Ký Gạch Chéo Bác Bỏ Hồ Sơ Dự Thầu Của Min-ho Ngay Tại Bàn (- Tua Sang…"])
    END_KARMA(["BAD ENDING (KARMA) · Chưa Lộ Thân Phận Khiến Soo-jin Lặng Lẽ Rời Sảnh & Thức Tỉnh (- Tua V…"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Hủy Thầu Của Min-ho Nhưng Chưa Tịch Thu Tập Bản Vẽ Gốc (- Tua Lại)"])
    END_TRUE_SUPREME(["TRUE ENDING · Chàng Shipper Nghìn Tỷ Rước Nàng Về Dinh Bằng 6 Chiếc Rolls-Royce"])
```

### Tuyến nhân vật
* **Joon-hyuk:** Chủ Tịch Nghìn Tỷ Tập Đoàn Kang-san Giả Làm Shipper / Nam chính
* **Min-ho:** Gã bạn trai cũ thực dụng bỏ rơi nữ chính để bám phú bà
* **Na-rae:** Cô tiểu thư nhà thầu phụ hợm hĩnh cướp bạn trai của nữ chính
* **General Manager Choi:** Tổng Quản Lý Khách Sạn 6 Sao & Trưởng Ban Đấu Thầu Kang-san
* **Soo-jin:** Nữ kiến trúc sư Han Soo-jin / Nữ chính

**Chủ đề:** Người phụ nữ trân trọng phẩm giá chân thật của một người lao động xứng đáng được trao trọn cả đế chế nghìn tỷ

---

### S01 · Cuộc Xem Mặt Nhầm Bàn & Màn Đứng Ra Bảo Vệ Chàng Shipper Của Nữ Kiến Trúc Sư · 36s

*🎬 HỒI I — MỞ MÀN: Sảnh cà phê VIP Khách sạn The Shilla · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Chủ tịch Kang Joon-hyuk mặc áo khoác Shipper ngồi chờ ở bàn số 8 thì nữ kiến trúc sư Han Soo-jin bất ngờ ngồi xuống ngay bên cạnh để trốn gã bạn trai cũ Park Min-ho và cô tiểu thư Yoo Na-rae đang tiến tới chế giễu cô. Không hề chê bai chiếc áo giao hàng của Joon-hyuk, Soo-jin còn đứng ra bảo vệ anh khi Min-ho ném tiền lẻ xuống bàn sỉ nhục nghề giao hàng!

**S01_A** (5s) — Tại bàn VIP số 8: Joon-hyuk (môi khép) mặc áo khoác Shipper xanh bạc hà, khẽ kéo tay áo che chiếc đồng hồ Patek Philippe triệu đô. Cắt Hard Cut trung cận hai người tại bàn khăn trắng: Soo-jin bất ngờ bước vội tới kéo ghế ngồi xuống ngay bên phải Joon-hyuk (ánh mắt thoáng căng thẳng ngoái về phía cửa sảnh), Joon-hyuk bên trái ngước nhìn cô đầy bất ngờ thú vị.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Một chiếc áo giao hàng. Một chiếc đồng hồ chủ tịch. Và bàn số tám."

**S01_B** (12s) — Min-ho (SCREEN-LEFT) khoác eo Na-rae (SCREEN-RIGHT), giơ tập hồ sơ 'KANG-SAN TOWER ARCHITECT BID' ra khoe khoang. Cắt Hard Cut cận cảnh Min-ho hất hàm khinh miệt nhìn chiếc áo giao hàng của Joon-hyuk.

**MIN-HO (CƯỜI KHINH BỈ):** "Sau khi bị tôi đá để theo Na-rae, cô sa sút tới mức đi hẹn hò với một gã shipper cơ à?! Cầm lấy năm ngàn won—ra ngoài mua mì gói ăn đi!"

**S01_C** (11s) — Trung cận hai người ngồi cạnh nhau tại bàn khăn trắng (có mũ bảo hiểm góc trái và mấy đồng xu Min-ho vừa ném): Joon-hyuk (môi khép, giấu tay dưới gầm bàn) bình thản mỉm cười nhìn lên Min-ho, còn Soo-jin bên phải cúi nhìn đống tiền lẻ. Cắt Hard Cut cận cảnh dưới mép khăn bàn trắng (khuất tầm mắt Min-ho): bàn tay Joon-hyuk kín đáo bật hé chiếc hộp nhung xanh 5cm trong lòng bàn tay, lộ viên kim cương xanh 10 carat 'SOTHEBY'S ROYAL BLUE' lấp lánh.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Hắn đấu thầu Tòa tháp Kang-san của CHÍNH TÔI, còn chế nhạo cô gái ngồi cạnh tôi? Để xem hắn đi xa tới đâu."

**S01_D** (8s) — Soo-jin đứng chắn giữa Min-ho và bàn số 8, gom từng đồng xu trên bàn trả lại hắn. Cắt Hard Cut qua vai Soo-jin: Joon-hyuk ngồi phía sau ngước nhìn cô đầy trân trọng.

**SOO-JIN (VỮNG VÀNG, TRONG LÒNG RUN):** "Anh ấy chạy xe dưới mưa để loại người như anh được khô ráo. Nhặt tiền của anh lên."

**[LỰA CHỌN 1]**
* **1A ([Nhập vai Bạn trai Shipper 🔍] Trao nhẫn & gọi đoàn xe)** → `S01_INSPECT` *(đặt cờ FLEET_SUMMONED)*
* **1B ([Giữ im lặng] Xem Min-ho và Na-rae giở trò gì)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC NGỌT SỦNG 🔍] Màn 'Diễn Kịch' Trao Nhẫn Kim Cương 15 Tỷ Won 'Hàng Chợ 50 Ngàn' & Gọi Đoàn Xe Rolls-Royce! · 32s

*🔍 HỒI II.A: Từ `S01`*

> Joon-hyuk khẽ mỉm cười rủ Soo-jin phối hợp diễn kịch trước mặt gã bạn trai cũ, lấy chiếc nhẫn Kim cương Xanh 10 carat đeo vào tay cô và bảo: 'Nhẫn đá xanh mua ở sạp đầu ngõ năm mươi ngàn won thôi, đeo vào cho hắn sáng mắt ra!'. Ngay sau đó, anh chạm nhẹ vào đồng hồ thông minh phát lệnh tập kết 6 chiếc Rolls-Royce Phantom trước sảnh chính!

**S01_INSPECT_A** (12s) — Trung cận ngang ngực tại bàn số 8: Joon-hyuk mỉm cười ấm áp cầm tay trái Soo-jin đeo chiếc nhẫn kim cương xanh 10 carat vào ngón áp út của cô, hộp nhung xanh 5cm mở rỗng đặt trên khăn bàn trắng. Cắt Hard Cut cận cảnh chính diện 3/4 gương mặt Soo-jin: cô sững sờ giơ bàn tay trái ngang ngực ngắm viên kim cương xanh 10 carat lấp lánh trên ngón áp út.

**JOON-HYUK (CƯỜI ẤM ÁP):** "Diễn cùng tôi nhé—chiếc nhẫn đá xanh này tôi mua ở sạp đầu ngõ giá năm mươi ngàn won, đeo vào cho hắn sáng mắt ra!"

**S01_INSPECT_A2** (8s) — Na-rae và Min-ho ôm bụng cười ngặt nghẽo vì tưởng đó là cục thủy tinh màu mua ở chợ đêm.

**S01_INSPECT_B** (12s) — Joon-hyuk (môi khép) chạm nhẹ vào mặt đồng hồ kích hoạt chế độ 'CHAIRMAN ESCORT FLEET ARRIVING'. Cắt Hard Cut qua lớp kính sảnh: 6 chiếc Rolls-Royce Phantom đen bóng loáng đồng loạt tiến vào dừng ngay trước thảm đỏ khách sạn.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Sáu chiếc Rolls-Royce Phantom cùng Tổng quản lý Choi đã đỗ ngay trước thảm đỏ. Cứ để hai tên hề này tận hưởng ba mươi giây sĩ diện cuối cùng đi!"

**[LỰA CHỌN 2]**
* **2A ([Soi hồ sơ Min-ho 🔍] Kiểm tra góc bản vẽ thầu)** → `S01_CLUE_HUB` *(đặt cờ BLUEPRINT_SPOTTED)*
* **2B ([Xem Min-ho nhận vơ 💎] Để họ tưởng đoàn xe đón mình)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Na-rae Khoe Nhẫn Chế Nhạo Chàng Shipper & Min-ho Khoác Lác Phái Đoàn Kang-san Sắp Tới! · 25.8s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`*

> Na-rae đưa tay khoe chiếc nhẫn kim cương 0.5 carat của mình và cười nhạo chiếc áo giao hàng của Joon-hyuk giữa sảnh VIP. Min-ho xem đồng hồ, khoe phái đoàn Kang-san sắp tới ký hợp đồng với hắn và đòi đuổi 'tên shipper' ra khỏi sảnh!

**S01_TAUNT_A** (7.2s) — Na-rae giơ bàn tay đeo nhẫn 0.5 carat lên trước mặt, cười nhạo chiếc áo giao hàng của Joon-hyuk. Cắt Hard Cut cận cảnh gương mặt hợm hĩnh của Na-rae chỉ tay sang bàn số 8.

**NA-RAE (CƯỜI NGẶT NGHẼO):** "Lương shipper giao hàng mà đòi ăn tối ở sảnh VIP ư?! Người mù nhìn vào cũng biết anh ta không trả nổi đâu!"

**S01_TAUNT_B** (7.6s) — Min-ho xem đồng hồ vàng, hãnh diện chỉ về phía cửa sảnh còn trống. Cắt Hard Cut cận cảnh Min-ho hống hách quát bảo Joon-hyuk dẹp mũ bảo hiểm tránh đường.

**MIN-HO (HỐNG HÁCH):** "Phái đoàn Kang-san sắp tới ký hợp đồng với tôi rồi! Đuổi tên shipper này ra khỏi phòng VIP ngay!"

**S01_TAUNT_C** (11s) — Soo-jin (SCREEN-RIGHT) dúi mấy tờ tiền cuối cùng vào tay Joon-hyuk (SCREEN-LEFT) dưới gầm bàn. Cắt Hard Cut cận cảnh Joon-hyuk dịu dàng khép bàn tay cô lại, không nhận tiền của cô.

**SOO-JIN (KHẼ, VỚI JOON-HYUK):** "Bàn này đắt hơn số tiền tôi có. Cầm lấy, nói anh có đơn giao, rồi đi đi."

*[Tiếp tục ▶] Min-ho bắt Soo-jin quỳ → `S01_PRESSURE`*

### S01_CLUE_HUB · [PHÁT HIỆN ĐẠO NHÁI 🔍] Bản Thiết Kế Dự Thi Kang-san Tower Của Min-ho Là Đồ Ăn Cắp Của Bạn Gái Cũ! · 28.9s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Nhìn góc bản vẽ lấp ló trong tập hồ sơ trên tay Min-ho, Joon-hyuk và Soo-jin nhận ra ngay ký hiệu bản quyền gốc chưa kịp xóa hết chính là thiết kế tâm huyết ba năm thức đêm của Soo-jin bị Min-ho đánh cắp!

**S01_CLUE_HUB_A** (11s) — Joon-hyuk (môi khép) nhìn lướt qua bản vẽ mặt cắt tòa tháp trên tay Min-ho. Cắt Hard Cut cực cận dấu ký hiệu bản quyền gốc ở góc bản vẽ mà Min-ho chưa kịp xóa hết.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Hắn không chỉ phụ bạc cô ấy—mà còn ăn cắp luôn bản vẽ thiết kế của cô ấy để đem đi đấu thầu tòa tháp của tôi!"

**S01_CLUE_HUB_B** (12s) — Soo-jin nhìn thấy nét vẽ của mình trên bìa hồ sơ, ngón tay khẽ co lại. Cắt Hard Cut trung cảnh cận: Joon-hyuk bước lên đứng sát cạnh Soo-jin, ánh mắt sắc lạnh nhìn tập hồ sơ bị đánh cắp.

**SOO-JIN (GẦN NHƯ TỰ NÓI):** "Đó là bản vẽ của tôi. Ba năm thức đêm. Anh ta bảo đã vứt chúng đi rồi."

**S01_CLUE_HUB_C** (5.9s) — Góc nghiêng 3/4: Joon-hyuk (môi khép) nhìn bàn tay đang run của Soo-jin, nụ cười trêu đùa tắt hẳn.

**[LỰA CHỌN 3]**
* **3A ([Về bàn số 8 💎] Nghe cặp đôi khoác lác)** → `S01_TAUNT`
* **3B ([Nhường đường 🩸] Để Min-ho chạy ra cúi chào trước)** → `S03`

### S01_PRESSURE · [ÉP QUỲ GIỮA SẢNH VIP ⚡] Min-ho Đòi Quỳ Xin Lỗi & Điều Soo-jin Không Biết Về Chàng Shipper · 37.8s

*🍜 HỒI II.C: Từ `S01_TAUNT`*

> Min-ho buộc Soo-jin quỳ xin lỗi trước khi 'Chủ tịch' bước vào, nếu không hắn sẽ khiến cô mất việc ở mọi văn phòng kiến trúc Seoul. Soo-jin thà mất việc còn hơn để người giao hàng xa lạ bị đuổi đi. Joon-hyuk lặng lẽ đứng dậy ngay phía sau lưng cô, chạm nhẹ lên mặt đồng hồ Patek Philippe sẵn sàng bảo vệ cô.

**S01_PRESSURE_A** (10s) — Min-ho chỉ tay xuống sàn đá, liếc quanh để chắc chắn mọi người đang nhìn. Na-rae giơ điện thoại lên quay, môi cười.

**MIN-HO (ĐỦ TO CHO CẢ SẢNH NGHE):** "Quỳ xuống xin lỗi trước khi Chủ tịch tới, không thì đừng hòng văn phòng nào ở Seoul nhận cô."

**S01_PRESSURE_B** (8.8s) — Soo-jin nhìn xuống sàn đá rồi ngẩng lên nhìn thẳng Min-ho, không chớp mắt. Cắt Hard Cut: Joon-hyuk từ từ đứng dậy ngay phía sau lưng Soo-jin, ánh mắt trầm xuống đầy uy quyền.

**SOO-JIN (KHÔNG LỚN TIẾNG):** "Vậy tôi không làm ở Seoul nữa. Anh ấy ngồi yên ở bàn này, còn tôi vẫn đứng."

**S01_PRESSURE_C** (7s) — Góc nghiêng 3/4: Joon-hyuk (môi khép) đứng cạnh bàn, ngón tay chạm nhẹ lên mặt đồng hồ Patek Philippe.

**S01_PRESSURE_D** (12s) — Qua vai Soo-jin: Joon-hyuk (môi khép) đứng chắn ngay sau lưng cô, nhìn thẳng về phía Min-ho. Cắt Hard Cut trục đối diện: nụ cười khinh miệt trên môi Min-ho tắt ngấm, Na-rae khẽ hạ chiếc điện thoại đang quay xuống trước ánh nhìn sắc lạnh của Joon-hyuk.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Cô ấy vừa bỏ cả sự nghiệp vì một người cô tưởng chẳng là ai. Giờ đến lượt tôi bảo vệ cô ấy."

**[LỰA CHỌN 4]**
* **4A ([Nhường đường 🩸] Để Min-ho chạy ra cúi chào trước)** → `S03`
* **4B ([Theo dõi góc cột 🥂] Xem Na-rae dồn ép Soo-jin)** → `S02_BRINK` *(cần cờ FLEET_SUMMONED: đi 1A)* · khi bị khóa: Bạn chưa đeo nhẫn cho Soo-jin và gọi đoàn xe

### S03 · Màn Nhận Vơ Quê Độ Nhất Seoul — Đoàn Vệ Sĩ Đi Ngang Qua Mặt Min-ho Để Tới Bàn Số 8! · 25.799999999999997s

*🩸 HỒI III: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Min-ho và Na-rae vội vàng sửa cổ áo chạy ra chìa hai tay đón Tổng quản lý Choi và đoàn vệ sĩ Kang-san. Thế nhưng Tổng quản lý Choi chẳng thèm liếc mắt nhìn Min-ho lấy một cái, đi thẳng một mạch qua mặt hắn khiến bàn tay chìa ra của Min-ho cứng đờ giữa không trung!

**S03_B** (12s) — Min-ho lao tới chìa cả hai tay, chỉnh lại cổ áo khi Tổng quản lý Choi đi về phía hắn. Cắt Hard Cut: Na-rae khoác tay Min-ho cười đắc thắng nhìn về phía bàn số 8.

**MIN-HO (CÚI NGƯỜI, HỚN HỞ):** "Thưa Tổng quản lý Choi! Park Min-ho, hồ sơ đấu thầu Kang-san Tower. Tôi đợi ngài mãi!"

**S03_A** (7.7s) — Min-ho và Na-rae tươi cười cúi gập người, trịnh trọng đưa tập hồ sơ đấu thầu ra đón Tổng quản lý Choi. Cắt Hard Cut góc 2: Tổng quản lý Choi và dàn vệ sĩ đi lướt thẳng qua mặt cả hai như người vô hình để tiến về bàn số 8 của Joon-hyuk!

**DẪN CHUYỆN - JOON-HYUK (VO):** "Hắn cúi đầu khúm núm đón quản lý của tôi—để rồi bị bước qua mặt chẳng khác nào một cây cột điện!"

**S03_C** (6.1s) — Min-ho đứng bên trái khung, tay phải chìa ngang giữa không trung cứng đờ khi ba vệ sĩ sải bước đi ngang qua sau lưng hắn mà không ai liếc nhìn.

*[Tiếp tục ▶] Đoàn vệ sĩ tiến về bàn số 8 → `S03_TABLE_EIGHT`*

### S02_BRINK · [LỜI THÚ NHẬN CỦA NA-RAE 🥂] 'Tôi Biết Bản Vẽ Đó Của Cô' & Công Ty Cha Cô Ta Đang Chết Dần · 36s

*🥂 HỒI III.C: Từ `S01_PRESSURE`, `S03_TABLE_EIGHT`*

> Giữa lúc cả sảnh VIP đang dồn sự chú ý về phía cửa chính, Na-rae lén kéo Soo-jin ra sau cột đá cẩm thạch. Cô ta thừa nhận đã biết bản vẽ bị ăn cắp từ lâu, vì công ty của cha cô ta sẽ phá sản nếu thua thầu. Kẻ chế nhạo Soo-jin suốt buổi hóa ra đang sợ hơn bất kỳ ai trong phòng.

**S02_BRINK_A** (6s) — Máy theo Na-rae kéo tay Soo-jin vào sau cột đá cẩm thạch, ra khỏi tầm nhìn của cả sảnh.

**S02_BRINK_B** (10s) — Góc qua vai Soo-jin: Na-rae đứng chắn phía sau cột đá cẩm thạch, nụ cười giả tạo tắt hẳn khi cô ta hạ giọng đe dọa. Cắt Hard Cut trung cận Na-rae sau cột đá cẩm thạch: nụ cười tắt hẳn, bàn tay cô ta run rẩy bấu quanh chân ly sâm-panh.

**NA-RAE (TRANG ĐIỂM CÒN NGUYÊN, GIỌNG THÌ KHÔNG):** "Tôi biết bản vẽ đó là của cô. Công ty cha tôi chết nếu mất thầu này. Cô ra giá đi."

**S02_BRINK_C** (11s) — Soo-jin lần đầu thật sự nhìn Na-rae, không còn giận dữ, chỉ có sự dứt khoát. Cắt Hard Cut trung cảnh cận: Soo-jin lách qua người Na-rae bước thẳng ra sảnh chính.

**SOO-JIN (GẦN NHƯ NHẸ NHÀNG):** "Vậy là hắn ăn cắp, và cô biết. Tôi không bán. Về nhà đi, Na-rae."

**S02_BRINK_D** (9s) — Từ phía bên kia sảnh, Joon-hyuk (môi khép) nhìn hai người phụ nữ sau cột đá, không nghe được gì.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Hai người họ vừa nói gì không rõ, nhưng một người bước ra cao hơn hẳn."

*[Tiếp tục ▶] Tổng quản lý Choi dừng lại trước bàn số 8 → `S02`*

### S03_TABLE_EIGHT · [BÀN SỐ 8 ⚡] Soo-jin Đẩy Joon-hyuk Ra Cửa Sau & Đoàn Vệ Sĩ Chỉ Còn Cách Hai Bước · 32s

*💍 HỒI III.B: Từ `S03`*

> Thấy đoàn vệ sĩ tiến về phía bàn số 8, Soo-jin hoảng sợ tưởng họ tới đuổi Joon-hyuk. Cô đẩy anh về phía cửa sau và bảo anh chạy đi. Đây là khoảnh khắc người chơi quyết định Joon-hyuk sẽ lộ thân phận như thế nào, hay để mọi chuyện trôi qua.

**S03_TABLE_EIGHT_A** (9s) — Máy lùi chậm trước hàng mười vệ sĩ và Tổng quản lý Choi đang tiến về phía bàn số 8 giữa sảnh im phăng phắc.

**S03_TABLE_EIGHT_B** (11s) — Soo-jin (SCREEN-RIGHT) cuống quýt đẩy Joon-hyuk (SCREEN-LEFT) về phía hành lang phục vụ, tay níu chặt tay áo anh. Cận cảnh Soo-jin gương mặt lo lắng, bàn tay siết chặt ống tay áo giao hàng xanh bạc hà.

**SOO-JIN (THÌ THẦM GẤP GÁP):** "Họ tới bắt anh đấy. Bỏ mũ bảo hiểm lại, ra cửa sau đi. Đi đi, làm ơn!"

**S03_TABLE_EIGHT_C** (12s) — Joon-hyuk (môi khép) đứng bên cạnh nhẹ nhàng đặt bàn tay mình lên bàn tay đang níu chặt tay áo anh của Soo-jin, ánh mắt ấm áp và kiên định. Cắt Hard Cut góc thấp: Tổng quản lý Choi cùng hàng vệ sĩ áo đen đồng loạt dừng bước cách bàn đúng hai bước chân, kính cẩn cúi đầu chờ lệnh.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Năm bước nữa, cô ấy sẽ biết tôi là ai. Tôi vẫn chưa quyết định cô ấy nên biết theo cách nào."

**[LỰA CHỌN 5]**
* **5A ([Chờ sau cột đá 💎] Mở màn cú lật bài Chủ tịch)** → `S02_BRINK` *(cần cờ FLEET_SUMMONED: đi 1A)* · khi bị khóa: Bạn chưa đeo nhẫn cho Soo-jin và gọi đoàn xe
* **5B ([Bút vàng bác bỏ 🔥] Gạch chéo hồ sơ của Min-ho)** → `END_REDEEM` *(cần cờ FLEET_SUMMONED: đi 1A)* · khi bị khóa: Bạn chưa đeo nhẫn cho Soo-jin và gọi đoàn xe
* **5C ([Giữ kín thân phận ⛓️] Đứng yên chưa nhận đoàn vệ sĩ)** → `END_KARMA` *(khi CHƯA có cờ FLEET_SUMMONED (1A))*

### S02 · [NÚT HỘI TỤ 2 💎] Phanh Áo Shipper Lộ Âu Phục Chủ Tịch & Giá Trị Thật Của Chiếc Nhẫn 15 Tỷ Won! · 34s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S02_BRINK`*

> Trước ánh mắt chết trân của Min-ho và Na-rae, Tổng quản lý Choi cùng 10 vệ sĩ đứng xếp hàng cúi chào kính cẩn trước bàn số 8, hai tay đeo găng trắng nâng chìa khóa vàng Rolls-Royce ngang ngực. Joon-hyuk đứng thẳng mở phanh hai vạt áo khoác Shipper xanh bạc hà, để lộ bộ gile âu phục ba mảnh đặt may cùng sơ mi trắng và cà vạt lụa sẫm, đồng thời giấy kiểm định xác nhận chiếc nhẫn xanh là bảo vật Sotheby's trị giá 15 tỷ won!

**S02_A** (12s) — Joon-hyuk (môi khép) đứng thẳng mở rộng hai vạt áo gió Shipper xanh bạc hà (không cởi rời khỏi vai), để lộ trọn vẹn bộ gile âu phục ba mảnh xám than, sơ mi trắng và cà vạt lụa sẫm của Chủ tịch. Cắt Hard Cut toàn cảnh (Góc 2): Tổng quản lý Choi cùng mười vệ sĩ cúi chào kính cẩn, ông Choi đưa hai tay đeo găng trắng nâng chìa khóa vàng Rolls-Royce ngang ngực.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Anh chàng shipper mà các người vừa ném tiền lẻ vào mặt chính là Chủ tịch Tập đoàn Kang-san—còn chiếc 'nhẫn thủy tinh' kia có giá mười lăm tỷ won tại sàn Sotheby's đấy!"

**S02_A2** (7s) — Chìa khóa vàng Rolls-Royce đặt cạnh giấy kiểm định 'SOTHEBY'S ROYAL BLUE - 15,000,000,000 KRW' trên mặt bàn khăn trắng.

**S02_A3** (4s) — Min-ho và Na-rae giật lùi bám chặt lấy nhau, mắt mở to kinh hãi và hai chân run bần bật.

**S02_B** (11s) — Góc qua vai Min-ho ở tiền cảnh: Tổng quản lý Choi đứng nghiêm nghị chỉ mặt buộc tội hành vi ăn cắp bản vẽ của hắn. Cắt Hard Cut cận cảnh ông Choi tuyên bố hủy bỏ tư cách đối tác của gia đình Na-rae.

**TỔNG QUẢN LÝ CHOI (NGHIÊM NGHỊ):** "Thưa Chủ tịch Kang, ban thẩm định xác nhận anh ta đã ăn cắp bản vẽ gốc của Kiến trúc sư Han để dự thầu Kang-san Tower! Tôi đưa họ vào danh sách đen nhé ạ?"

*[Tiếp tục ▶] Soo-jin nhìn anh → `S02_SHE_KNOWS`*

### S02_SHE_KNOWS · [TỔNG TÀI CHE CHỞ 💔] 'Em Bảo Vệ Một Chàng Shipper—Giờ Để Chủ Tịch Kang-san Đòi Lại Tất Cả Cho Em!' · 31s

*💔 HỒI IV.B: Từ `S02`*

> Cả sảnh cúi chào Chủ tịch Kang. Soo-jin sững sờ nhận ra người mình vừa liều cả sự nghiệp để che chở chính là chủ nhân tòa tháp. Joon-hyuk bước tới nắm tay cô, tuyên bố trước toàn sảnh rằng không ai được phép động tới người phụ nữ của anh, khiến Min-ho sợ hãi lùi dần ra cửa.

**S02_SHE_KNOWS_A** (8s) — Giữa hàng người cúi gập, Soo-jin đứng thẳng bất động nhìn Joon-hyuk trong bộ gile Chủ tịch.

**S02_SHE_KNOWS_B** (11s) — Soo-jin ngước nhìn Joon-hyuk, đôi mắt long lanh vừa ngỡ ngàng vừa xúc động. Cắt Hard Cut trung cảnh cận: Joon-hyuk bước sát lại, dịu dàng nâng bàn tay đeo nhẫn kim cương xanh của Soo-jin lên.

**SOO-JIN (NGỠ NGÀNG, KHẼ RUN):** "Anh là Chủ tịch Kang ư? Vậy sao nãy giờ anh lại để mặc bọn họ ném tiền lẻ vào mặt mình?"

**S02_SHE_KNOWS_C** (12s) — Joon-hyuk (môi khép) đứng sừng sững trong chiếc áo khoác shipper mở phanh lộ gile Chủ tịch, ánh mắt sắc lạnh quét thẳng về phía Min-ho đang lén lùi ra cửa. Phía đối diện, Min-ho mặt cắt không còn giọt máu đang lén lùi dần về phía cửa.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Vì tôi muốn biết ai sẽ đứng về phía mình khi tôi chẳng có gì. Giờ thì chúng phải trả giá cho từng đồng xu."

**[LỰA CHỌN 6]**
* **6A ([Tịch thu bản vẽ 💎] Bổ nhiệm Soo-jin Tổng Kiến Trúc Sư)** → `S04_BROADCAST` *(cần cờ BLUEPRINT_SPOTTED: đi 2A)* · khi bị khóa: Bạn chưa soi ký hiệu bản quyền gốc ở góc bản vẽ (S01_CLUE_HUB) để tịch thu bản vẽ
* **6B ([Chỉ hủy thầu ⚡] Chưa tịch thu tập bản vẽ gốc)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Min-ho Bị Đá Ngay Tại Chỗ & Công Bố Tân Tổng Kiến Trúc Sư Tập Đoàn Kang-san! · 28s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_SHE_KNOWS`*

> Biết công ty gia đình mình phá sản vì thói hống hách và ăn cắp bản vẽ của Min-ho, Na-rae điên cuồng ấn tập hồ sơ thầu bị hủy thẳng vào ngực Min-ho tuyên bố chấm dứt ngay tại sảnh, trong khi Joon-hyuk trân trọng trao quyết định bổ nhiệm Tổng Kiến Trúc Sư Kang-san Tower bằng hai tay cho người phụ nữ đã bảo vệ mình!

**S04_BROADCAST_A** (8s) — Na-rae (SCREEN-RIGHT) hoảng loạn ấn mạnh tập hồ sơ bị hủy vào ngực Min-ho (SCREEN-LEFT) vì làm công ty cha cô phá sản. Cắt Hard Cut cận cảnh Min-ho quỳ sụp trên sàn đá cẩm thạch, chết lặng nhìn theo bóng lưng Soo-jin. Cắt Hard Cut trung cận trong sảnh đá cẩm thạch VIP: Joon-hyuk (áo khoác shipper mở rộng lộ gile và cà vạt Chủ tịch) đứng sát bên che chở cho Soo-jin dưới ánh đèn chùm.

**NA-RAE (GÀO LÊN HOẢNG LOẠN):** "Đồ ngu xuẩn! Anh xúc phạm Chủ tịch Kang-san và làm hại tiêu tùng công ty gia đình tôi rồi! Chúng ta chấm dứt tại đây!"

**S04_BROADCAST_B** (12s) — Joon-hyuk trao tờ quyết định bổ nhiệm Tổng Kiến Trúc Sư cho Soo-jin bằng hai tay đầy trân trọng. Cắt Hard Cut cận cảnh Soo-jin ngước nhìn Joon-hyuk, ánh mắt rưng rưng xúc động.

**JOON-HYUK (NHẸ NHÀNG):** "Đây không phải đặc quyền anh ban riêng cho em. Tòa tháp cần kiến trúc sư thật của nó. Em từ chối, nó vẫn là của em."

**S04_BROADCAST_C** (8s) — Soo-jin đọc tên mình trên tờ quyết định, môi mím chặt để không khóc trước đám đông.

*[KẾT CỤC 1 👑] Rước Tân Tổng Kiến Trúc Sư ra đoàn Phantom → `END_TRUE_SUPREME`*

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Ký Gạch Chéo Bác Bỏ Hồ Sơ Dự Thầu Của Min-ho Ngay Tại Bàn (-> Tua Sang Tuyến S02) *(Redemption)*

Tổng quản lý Choi hai tay dâng cây bút máy vàng trước mặt cả sảnh; Joon-hyuk rút bút gạch thẳng một đường bác bỏ lên bìa hồ sơ 'KANG-SAN TOWER ARCHITECT BID' của Min-ho với tư cách Chủ tịch Kang-san!

**END_REDEEM_Z** (10s) — Tổng quản lý Choi hai tay dâng cây bút vàng và tập hồ sơ thầu. Cắt Hard Cut trung cảnh cận: Min-ho và Na-rae tái mặt lùi lại phía sau.

**GENERAL MANAGER CHOI (DÂNG CÂY BÚT):** "Chỉ một chữ ký của ngài là chấm dứt hồ sơ của hắn, thưa Chủ tịch. Cả phòng sẽ nhớ mãi."

**END_REDEEM_A** (12s) — Joon-hyuk rút cây bút máy vàng gạch chéo bìa hồ sơ 'KANG-SAN TOWER ARCHITECT BID' của Min-ho. Cắt Hard Cut cận cảnh Min-ho sững sờ nhìn xuống tập hồ sơ vừa bị Chủ tịch gạch bỏ.

**JOON-HYUK (ĐIỀM NHIÊN):** "Hồ sơ dự thầu Tòa tháp Kang-san của anh chính thức bị loại—do chính tay Chủ tịch ký đấy!"

*Sau kết cục: [⏪ Tuyến S02 💎] Xem màn phanh áo trước toàn sảnh → `S02` · [Chơi lại 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Chưa Lộ Thân Phận Khiến Soo-jin Lặng Lẽ Rời Sảnh & Thức Tỉnh (-> Tua Về S01_INSPECT) *(Karma)*

Vì Joon-hyuk chưa trao nhẫn và chưa lên tiếng lộ diện, Soo-jin đành ôm túi làm việc lặng lẽ bước một mình ra phía cửa sảnh. Nhìn theo bóng cô, Joon-hyuk mở hộp nhung chiếc nhẫn Kim cương Xanh 10 carat và quyết định tua lại 3 phút trước để bảo vệ cô tới cùng!

**END_KARMA_Z** (7s) — Soo-jin ôm chiếc túi làm việc lặng lẽ bước một mình ra phía cửa sảnh khách sạn.

**END_KARMA_A** (13s) — Góc trung cận nghiêng 3/4 trong sảnh VIP: Joon-hyuk (môi khép) đứng bên bàn khăn trắng trống trải, bật mở hộp nhung xanh 5cm lộ viên kim cương xanh 10 carat 'SOTHEBY'S ROYAL BLUE'. Cắt Hard Cut ánh mắt quyết tâm chiều vợ tới bến.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Không ai được phép sỉ nhục người phụ nữ đã đứng ra bảo vệ tôi! Quay lại ba phút trước—đeo chiếc nhẫn mười carat lên tay cô ấy và gọi dàn xe Rolls-Royce tới ngay!"

*Sau kết cục: [⏪ Tua lại 3 phút 🔍] Đeo nhẫn & gọi đoàn xe → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Hủy Thầu Của Min-ho Nhưng Chưa Tịch Thu Tập Bản Vẽ Gốc (-> Tua Lại) *(Bittersweet)*

Min-ho bị hủy tư cách dự thầu nhưng vẫn ôm tập bản vẽ gốc đứng ngoài bậc thềm gọi điện gạ bán cho tập đoàn đối thủ Daesung. Hãy tua lại tìm ký hiệu bản quyền gốc để thu hồi bản vẽ và phong sát hắn toàn ngành!

**END_BITTERSWEET_Z** (8s) — Min-ho ôm tập bản vẽ đứng ngoài bậc thềm khách sạn, gọi điện như chưa có gì xảy ra. Cắt Hard Cut qua vai Min-ho ngoái lại nhìn sảnh khách sạn với vẻ thách thức.

**MIN-HO (TRÊN BẬC THỀM KHÁCH SẠN, NÓI VÀO ĐIỆN THOẠI):** "Kang-san đâu phải khách duy nhất. Bản vẽ vẫn trong tay tôi. Gọi cho Daesung đi."

**END_BITTERSWEET_A** (12s) — Joon-hyuk đứng trên thềm khách sạn lạnh lùng nhìn theo Min-ho đang ôm tập bản vẽ đi xa. Cắt Hard Cut ánh mắt quyết đoán của Joon-hyuk mời người chơi tua lại.

**DẪN CHUYỆN - JOON-HYUK (VO):** "Đừng để hắn bước ra cửa cùng tập bản vẽ ăn cắp đó! Hãy tua lại và đưa hắn vào danh sách đen trên toàn ngành ngay!"

*Sau kết cục: [⏪ Tua lại 💎] Thu hồi bản vẽ tại S04_BROADCAST → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại 🔄] Quay về Hồi I → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Chàng Shipper Nghìn Tỷ Rước Nàng Về Dinh Bằng 6 Chiếc Rolls-Royce *(True)*

Trên thảm đỏ dưới mái vòm sảnh chính khách sạn The Shilla, sáu vệ sĩ đồng loạt mở cửa đoàn xe Rolls-Royce Phantom đen bóng đón Chủ tịch Kang Joon-hyuk (kẹp chiếc mũ bảo hiểm Shipper bên hông, tay cầm chìa khóa vàng) và Tân Tổng Kiến Trúc Sư Han Soo-jin.

**END_TRUE_SUPREME_A** (12s) — Trước sảnh khách sạn: hàng vệ sĩ mở cửa chiếc Rolls-Royce Phantom đầu tiên. Cắt Hard Cut trung cảnh cận: Joon-hyuk cầm chiếc mũ bảo hiểm shipper nháy mắt tinh nghịch.

**JOON-HYUK (CƯỜI DỊU DÀNG):** "Từ hôm nay trở đi, anh tình nguyện làm anh shipper riêng của em suốt đời—còn toàn bộ Đế chế Kang-san này là sính lễ anh tặng em!"

**END_TRUE_SUPREME_A2** (13s) — Soo-jin mỉm cười dịu dàng ngắm chiếc nhẫn Kim cương Xanh 10 carat lấp lánh trên ngón tay dưới ánh đèn sảnh. Cắt Hard Cut toàn cảnh thảm đỏ: Joon-hyuk (kẹp mũ bảo hiểm bên hông, áo gió mở rộng lộ âu phục Chủ tịch) lịch thiệp đưa tay dắt Soo-jin bước vào chiếc Rolls-Royce Phantom đầu tiên giữa hàng vệ sĩ cúi chào.

*Sau kết cục: [Chơi lại 🔄] Quay về buổi xem mặt Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

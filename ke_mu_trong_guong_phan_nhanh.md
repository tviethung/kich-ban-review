# KỊCH BẢN PHÂN NHÁNH — KẺ MÙ TRONG GƯƠNG (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `ke_mu_trong_guong.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Normandie, Pháp · tiền EUR · bối cảnh châu Âu, tên nhân vật Pháp (Camille, Henri) |
| Thể loại · cơ chế | Tâm lý giật gân châu Âu · Twist tự nhận diện ở cuối · Camille lần theo manh mối rời rạc trong biệt thự cổ bên vách đá sương mù rồi nhận ra chính nhân cách thứ hai của mình đã sắp đặt tất cả; người chơi chọn tin ai và đọc gì, quyết định cô có dám nghe trọn lý do của nhân cách ấy hay không |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng khách biệt thự lúc nửa đêm (bàn gỗ có ngăn kéo khóa, sổ tay, hộp nhỏ, khung cửa kính nhìn ra màn sương mưa và vách đá) · B: Hành lang kính nhìn ra vườn mưa (rạng sáng → bình minh, mặt kính phản chiếu; dùng cho S04_A, S04_C, S05, S06_A, S06_B, S07_TRUE, S07_BAD) — S07_BS quay về A, buổi sáng |
| Nhân vật | `camille_a` Camille — Nhân cách A (dịu dàng / hay quên; cardigan xám nhạt, tóc rủ) · `camille_b` Camille — Nhân cách B (lạnh lùng / sắc bén; ghi-lê đen, tóc gạt sau tai; cùng một người, chỉ hiện ở S05 trở đi) · `henri` Henri (bác sĩ riêng của Camille, trầm mặc; sơ mi đen, ghi-lê đen) |
| Cờ | `henri_ke_thuc=true` · **HENRI KỂ** · đặt ở 1B, đọc ở 4A và 5A · gợi ý khóa: "Henri chưa từng kể cho em những đêm em tự thức dậy" / "Henri has never told you about the nights you wake and write" · `co_thu_cua_b=true` · **THƯ CỦA B** · đặt ở 2B, đọc ở 4A và 5A · gợi ý khóa: "Em chưa mở phong thư trong ngăn kéo" / "You have not opened the letter from the drawer" |
| Cờ là gì? | **HENRI KỂ**: Henri nói ra rằng đã nhiều đêm Camille tự thức dậy lúc ba giờ sáng, ngồi viết rồi ngủ lại không nhớ gì — Camille biết mình không bị ai xâm nhập. **THƯ CỦA B**: lá thư kín trong ngăn kéo, do chính nhân cách B viết, đủ làm Camille tin rằng B không phải kẻ thù. Cần cả hai thì Camille mới đủ vững để gọi tên B và xin nghe trọn lý do |
| Kết cục | `END_TU_NHAN_DIEN_TRON_VEN` (True, cần cả hai cờ, chọn 4A hoặc 5A) · `END_GUONG_CHIEU_HAI_MAT` (Bittersweet, chọn 4B hoặc 5B) · `END_GUONG_VO` (Bad, chọn 4C hoặc 5C) |

**Mở đầu / Tóm tắt:** Tại một biệt thự cổ bên vách đá sương mù ở Normandie, Camille — cô gái trẻ luôn tin mình là người nhút nhát, hay quên và dễ bị chi phối — cố tìm lại những mảnh ký ức rời rạc sau một đêm ở vách đá mà cô không còn nhớ. Henri, bác sĩ riêng trầm mặc đi cùng, nói rằng anh đang giúp cô xâu chuỗi mọi chuyện. Càng lần theo ghi chú, chiếc chìa khóa và dấu vết trong căn nhà, Camille càng nhận ra những manh mối kỳ lạ nhưng không ngờ kẻ đứng sau lại chính là mình.

**Twist cốt lõi:** Không có kẻ thứ ba bí ẩn nào — chính Camille có một nhân cách thứ hai lạnh lùng, sắc bén, đã âm thầm sắp đặt manh mối, khóa các cánh cửa và dựng lớp vỏ "yếu đuối, hay quên" để bảo vệ cô khỏi sự thật ở vách đá; mãi đến rạng sáng, khi đối diện mặt kính và những nét chữ trùng khớp, Camille mới thấy người cầm trịch bấy lâu nay chính là mình.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Phòng khách nửa đêm: nét chữ lạ trong sổ tay · Henri nói cửa vẫn khóa"] --> C1{"LỰA CHỌN 1: Truy dấu hay hỏi Henri?"}
    C1 -->|"1A · Truy tìm dấu vết trên bàn gỗ"| S2A["S02_A · A: Camille mở hộp nhỏ, thấy chìa khóa · Henri đứng sát phía sau"]
    C1 -->|"1B · Hỏi thẳng Henri về khoảng trống ký ức (đặt cờ HENRI KỂ: nghe kể những đêm tự thức dậy)"| S2B["S02_B · A: Henri kể về những đêm cô tự viết · chỉ vào chiếc hộp"]
    S2A --> S2C
    S2B --> S2C
    S2C["S02_C · A: mảnh ký ức vách đá · tiếng sóng và bàn tay buông"] --> S3
    S3["S03 · A · Chìa khóa mở ngăn kéo: mẩu giấy nét chữ giống hệt · phong thư kín"] --> C2{"LỰA CHỌN 2: Đi tiếp hay mở thư?"}
    C2 -->|"2A · Cầm mẩu giấy ra hành lang tự tìm lời giải"| S4A["S04_A · B: hành lang kính rạng sáng · Camille đi một mình"]
    C2 -->|"2B · Mở phong thư cùng Henri, đối chiếu nét chữ (đặt cờ THƯ CỦA B: đã đọc thư)"| S4B["S04_B · A: Camille đọc thư kín cùng Henri · hai người ra hành lang"]
    S4A --> S4C
    S4B --> S4C
    S4C["S04_C · B: hơi thở trên kính · dòng chữ hiện trong hơi nước"] --> S5
    S5["S05 · B · TWIST: gương phản chiếu Nhân cách A sang B · Camille là người sắp đặt"] --> C3{"LỰA CHỌN 3: Đối diện hai nhân cách?"}
    C3 -->|"3A · Chấp nhận và hòa nhập hai nhân cách"| S6A["S06_A · B: mưa tạnh · Camille đứng vững · Nhân cách B lắng dịu"]
    C3 -->|"3B · Hoang mang giữ khoảng cách"| S6B["S06_B · B: mưa tạnh · Camille lùi một bước giữa A và B"]
    S6A --> C4{"LỰA CHỌN 4: Camille làm gì với B?"}
    S6B --> C5{"LỰA CHỌN 5: Camille làm gì với B?"}
    C4 -->|"4A · Gọi tên Nhân cách B, xin nghe trọn lý do (cần cờ HENRI KỂ: đi 1B và cờ THƯ CỦA B: đi 2B)"| L1
    C4 -->|"4B · Chấp nhận B tồn tại nhưng chưa hỏi lý do"| L2
    C4 -->|"4C · Nhờ Henri tìm cách làm B im lặng hẳn"| L3
    C5 -->|"5A · Gọi tên Nhân cách B, xin nghe trọn lý do (cần cờ HENRI KỂ: đi 1B và cờ THƯ CỦA B: đi 2B)"| L1
    C5 -->|"5B · Quay đi, nói với Henri cần thêm thời gian"| L2
    C5 -->|"5C · Phủ nhận, đập vỡ tấm gương"| L3
    L1["S07_TRUE · B: Camille và B nói chuyện · đêm vách đá được kể lại"] --> E1(["ENDING 1 · Tự Nhận Diện Trọn Vẹn"])
    L2["S07_BS · A: Camille viết câu hỏi · dòng mực Chưa phải bây giờ"] --> E2(["ENDING 2 · Gương Chiếu Hai Mặt"])
    L3["S07_BAD · B: Camille quăng ống thuốc vào kính · mặt gương nứt"] --> E3(["ENDING 3 · Gương Vỡ"])
```

### Tuyến nhân vật

* **Camille — Nhân cách A (Dịu dàng / Hay quên):** Áo sơ mi trắng cổ cao cài kín, khoác áo cardigan/blazer dạ sáng/xám nhạt cài hờ, chân váy xếp ly tối màu; tóc buông lơi tự nhiên có lọn tóc rủ nhẹ trước trán/má, ánh mắt hơi chùng, vai hơi thu lại, giọng nói nhẹ và dè dặt.

* **Camille — Nhân cách B (Lạnh lùng / Sắc bén):** Giữ nền sơ mi trắng cổ cao và chân váy tối màu để nối liền mạch cơ thể, nhưng cởi lớp áo ngoài sáng màu hoặc chuyển sang áo khoác/ghi-lê dạ đen ôm dáng cài gọn; gạt lọn tóc che mặt ra sau tai để lộ rõ đường nét gương mặt, ánh mắt sắc lạnh, ít chớp mắt, dáng đứng thẳng và dứt khoát.

* **Henri:** Bác sĩ riêng của Camille; áo sơ mi đen cài kín cúc khoác áo ghi-lê/vest dạ đen cổ điển, phong thái trầm tĩnh, dè chừng, luôn cố giữ mọi thứ trong tầm kiểm soát nhưng dần lúng túng khi nhận ra mình không hề nắm thế chủ động.

---

### S01 · Phòng khách biệt thự lúc nửa đêm — Những manh mối lạ và khoảng trống ký ức

**Bối cảnh & neo không gian:** Phòng khách biệt thự châu Âu có khung cửa kính cao nhìn ra màn sương mưa đêm và đường nét vách đá phía xa, bàn gỗ đặt cuốn sổ tay, chiếc hộp nhỏ và ly nước; ngăn kéo bàn gỗ đang khóa. Ghế bành tối màu và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng trầm hòa sắc mưa đêm xanh xám ngoài kính; tông đen dạ – xanh mưa – vàng hổ phách tạo không khí tâm lý ngột ngạt, bí ẩn.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Đêm mưa ngoài khung cửa kính; Camille (Nhân cách A — áo khoác xám nhạt, tóc rủ nhẹ) ngồi bên ghế bành lật cuốn sổ, Henri — bác sĩ riêng của cô — đứng gần bàn gỗ quan sát cô.

**Shot 2 · Trung cảnh:** Camille khựng lại khi thấy một trang ghi chú viết bằng nét chữ sắc gọn mà cô không nhớ mình từng viết, vẻ mặt bối rối xen lẫn hoài nghi.

**Shot 3 · Cận cảnh:** Trang sổ ghi chú và chiếc hộp nhỏ trên bàn gỗ, cạnh ngăn kéo khóa kín — nơi có những dấu vết khớp với từng bước đi trong đêm của hai người.

**Shot 4 · Cận mặt & thoại:**

**Camille (Nhân cách A, giọng hoang mang):** "Em không nhớ mình đã viết dòng này... có ai khác đã vào phòng này lúc nãy sao?"

**Henri:** "Ngoài em và tôi, cửa chính vẫn khóa từ đầu buổi tối."

**[LỰA CHỌN 1: Camille truy dấu hay hỏi Henri?]**

* **1A** · Truy tìm dấu vết trên bàn gỗ: bước lại bàn, kiểm tra kỹ từng món đồ để tìm xem ai đã sắp xếp chúng → `S02_A`

* **1B** · Hỏi thẳng Henri về những khoảng trống: quay sang nhìn Henri, hỏi lý do ký ức của cô luôn bị ngắt quãng đúng lúc quan trọng → `S02_B` (đặt cờ `henri_ke_thuc`)

### S02_A · Truy dấu vết — Phòng khách biệt thự

**Bối cảnh & neo không gian:** Bàn gỗ với sổ tay, chiếc hộp nhỏ, ly nước và ngăn kéo khóa; Henri đứng sát phía sau, cạnh ghế bành.

**Ánh sáng & màu sắc:** Ánh đèn bàn rọi vào góc bàn, bóng Camille và Henri chồng lên nhau trên mặt gỗ.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille (Nhân cách A) cầm chiếc hộp nhỏ lên xem xét; ở các cú cắt tay, nhịp tay cô chắc chắn hơn vẻ dè dặt thường ngày.

**Shot 2 · Cận cảnh:** Ly nước vẫn còn ấm, mọi món đồ đặt thẳng theo mép bàn, không một hạt bụi lệch chỗ. Cô mở nắp hộp: bên trong là một chiếc chìa khóa nhỏ.

**Shot 3 · Cận mặt & thoại:**

**Camille:** "Ly nước vẫn còn ấm... chiếc hộp lại không khóa. Ai đã để chìa ở đây?"

**Henri (đứng sát sau cô, giọng dò xét):** "Hãy thử xem chiếc chìa mở được gì."

### S02_B · Hỏi thẳng Henri — Phòng khách biệt thự

**Bối cảnh & neo không gian:** Camille và Henri đối mặt nhau cạnh bàn gỗ; ngăn kéo khóa nằm giữa hai người.

**Ánh sáng & màu sắc:** Ánh đèn vàng hắt từ phía bàn lên gương mặt Henri, để lộ vẻ mệt mỏi của người đã thức nhiều đêm.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille đối mặt trực diện với Henri, hỏi vì sao những ký ức của cô luôn đứt đúng lúc quan trọng.

**Shot 2 · Cận cảnh:** Henri nhìn xuống tay mình một nhịp, rồi nói rằng anh là bác sĩ của cô, và đã nhiều đêm thấy cô tự thức dậy lúc ba giờ, ngồi viết rồi ngủ lại.

**Shot 3 · Cận mặt & thoại:**

**Henri:** "Em viết rất nhanh, nét chữ rất khác lúc em ở cạnh tôi. Sáng ra em không nhớ gì. Chiếc chìa nằm trong cái hộp kia, tự tay em để vào đó."

**Camille (giọng nhỏ lại, bối rối hơn):** "Vậy... em đã tự giấu mọi thứ khỏi chính mình sao?"

Camille mở hộp: bên trong là một chiếc chìa khóa nhỏ.

### S02_C · Mảnh ký ức vách đá — Phòng khách biệt thự, bên khung cửa kính (cảnh chung)

**Bối cảnh & neo không gian:** Camille đứng bên khung cửa kính cao của phòng khách, chiếc chìa khóa nhỏ trong lòng bàn tay; ngoài kính là màn sương mưa và đường nét vách đá xa; Henri đứng lùi sau bàn gỗ.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng hổ phách phía sau, mưa đêm xanh xám phía trước; mặt kính phản chiếu mờ gương mặt cô.

**Diễn biến:**

**Shot 1 · Cận cảnh:** Ngón tay Camille siết chiếc chìa; cô nhìn ra vách đá, chớp mắt chậm.

**Shot 2 · Cắt ngắn (ký ức vụn):** Tiếng sóng đập, bóng một bàn tay đang buông, một giọng phụ nữ nói rất thấp. Cô khép miệng, hơi thở nặng.

**Shot 3 · Cận mặt & thoại:**

**Lời dẫn (VO):** "Tôi nhớ tiếng sóng. Tôi không nhớ mình đã đứng ở bên nào của bàn tay ấy."

Henri không nói gì, chỉ nhìn chiếc chìa trong tay cô rồi nhìn sang ngăn kéo khóa.

### S03 · Ngăn kéo khóa — Phòng khách biệt thự

**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ đặt cuốn sổ tay, chiếc hộp nhỏ (đã mở, trống) và ly nước; ngăn kéo vừa mở, ghế bành tối màu, khung cửa kính mưa đêm và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm rọi rõ sự căng thẳng trên gương mặt Camille và Henri khi từng mảnh ghép bắt đầu khớp nhau.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille (Nhân cách A) tra chiếc chìa vào ngăn kéo; chìa vừa khít. Cô nhận ra đây là chiếc chìa mà chính cô từng nghĩ đã đánh mất.

**Shot 2 · Cận cảnh:** Trong ngăn kéo có hai thứ: một mẩu giấy với nét chữ sắc nét, dứt khoát, giống hệt nét bút của cô khi viết nhanh; và một phong thư kín, mặt ngoài ghi "Gửi Camille — khi em hết sợ".

**Shot 3 · Trung cảnh:** Henri nheo mắt nhìn mẩu giấy rồi nhìn Camille, nét mặt không đổi — như người đã thấy nét chữ này nhiều lần.

**Shot 4 · Cận mặt & thoại:**

**Camille (Nhân cách A):** "Nếu cửa không ai mở... thì những thứ này nằm đây từ khi nào? Em không nhớ đã cất chúng."

**Henri:** "Có lẽ... câu trả lời nằm ở nơi em chưa bao giờ nghĩ tới."

**[LỰA CHỌN 2: Đi tiếp hay mở thư?]**

* **2A** · Cầm mẩu giấy, để phong thư lại trong ngăn kéo, bước ra hành lang tự tìm lời giải → `S04_A`

* **2B** · Dừng lại, mở phong thư cùng Henri và đối chiếu nét chữ → `S04_B` (đặt cờ `co_thu_cua_b`)

### S04_A · Một mình ra hành lang — Hành lang kính, rạng sáng

**Bối cảnh & neo không gian:** Hành lang kính dọc theo khu vườn mưa khi trời bắt đầu hửng sáng, mặt kính phản chiếu mờ, cửa phòng khách mở hé phía sau; Henri đứng xa ở ngưỡng cửa.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt hòa đèn hành lang vàng dịu; bóng Camille in mờ trên mặt kính.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille cầm mẩu giấy đi nhanh, nhịp bước dứt khoát hơn hẳn lúc ở phòng khách; cô không đợi Henri.

**Shot 2 · Cận cảnh:** Mẩu giấy trong tay cô run nhẹ khi cô so nét chữ với những ngón tay mình trong phản chiếu.

**Shot 3 · Cận mặt & thoại:**

**Henri (từ ngưỡng cửa):** "Em đi một mình được không?"

**Camille:** "Nếu tôi không tự nhìn, tôi sẽ không tin."

### S04_B · Lá thư kín — Phòng khách biệt thự

**Bối cảnh & neo không gian:** Camille và Henri đứng bên bàn gỗ, ngăn kéo mở, phong thư vừa được bóc.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng hổ phách, hơi chao nhẹ như thể nguồn điện chập chờn.

**Diễn biến:**

**Shot 1 · Cận cảnh:** Camille mở phong thư, nét chữ sắc gọn lại chạy kín trang. Cô đọc từng dòng, môi mím chặt.

**Shot 2 · Cận mặt & thoại:**

**Camille (đọc to, giọng đổi từng chữ):** "Nếu em đọc đến đây, em đã đủ gan mở cánh cửa còn lại. Đừng sợ nét chữ này. Nó đã bảo vệ em. Đừng hỏi ai khác ngoài tấm gương."

**Henri:** "Tôi đã hứa không nói trước. Nhưng em có thể ra hành lang, nơi trời sáng sớm nhất."

**Shot 3 · Trung cảnh:** Hai người rời phòng khách, bước ra hành lang kính.

### S04_C · Hơi thở trên mặt kính — Hành lang kính, rạng sáng (cảnh chung)

**Bối cảnh & neo không gian:** Hành lang kính nhìn ra vườn mưa lúc rạng sáng, một mặt kính lớn đứng đối diện lối vào; Camille đứng trước mặt kính, Henri đứng sau cô một sải tay.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt hòa đèn hành lang vàng; hơi nước mờ trên mặt kính.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille bước chậm tới trước mặt kính, tay giữ mẩu giấy (hoặc lá thư vừa đọc).

**Shot 2 · Cận cảnh:** Hơi thở cô làm mờ mặt kính; từ phía phản chiếu, một nét chữ sắc gọn hiện dần trong lớp hơi nước: "Đến rồi à."

**Shot 3 · Cận mặt & thoại:**

**Camille (thì thầm):** "Tôi không viết dòng này."

**Henri:** "Em đang nhìn vào nó rất lâu rồi. Đừng quay đi."

### S05 · TWIST TỰ NHẬN DIỆN NHÂN CÁCH — Hành lang kính nhìn ra vườn mưa lúc rạng sáng

**Bối cảnh & neo không gian:** Hành lang kính dọc theo khu vườn mưa khi trời bắt đầu hửng sáng, có mặt kính/gương soi phản chiếu ánh rạng sáng, đèn hành lang vàng nhạt bật dịu và cửa phòng khách mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm, làm bật lên cú sốc khi sự thật về đa nhân cách vỡ òa và tạo hình hai nhân cách được đối chiếu trực diện.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille đứng trước mặt kính; Henri theo sau ngay sát khi mảnh ghép cuối cùng được lật mở.

**Shot 2 · Cận cảnh & cắt ghép đối lập:** Camille nhìn qua mặt kính phản chiếu — cut trực diện/qua phản chiếu từ Camille (Nhân cách A: áo khoác xám nhạt, lọn tóc rủ nhẹ, ánh mắt hoang mang) sang Camille (Nhân cách B: áo khoác/ghi-lê dạ đen ôm dáng, tóc gạt gọn sau tai, ánh mắt sắc lạnh đầy kiểm soát).

**Shot 3 · Cận mặt & thoại:**

**Camille (đổi giọng từ bần thần sang sắc sảo đầy chấn động):** "Không thể nào... người sắp đặt tất cả, người giấu đi những phần ký ức này... chính là tôi sao?"

**Henri:** "Từ đầu đến giờ, không có ai khác đứng sau căn nhà này cả... ngoài chính em. Tôi đã hứa với em — chính em — sẽ không nói trước."

**Shot 4 · Lia máy ngang:** Camille đứng lặng bên ô cửa kính, nhịp thở chùng xuống khi nhận ra nhân cách kia đã bảo vệ cô bằng cách khiến cô quên đi.

**[LỰA CHỌN 3: Camille đối diện hai nhân cách thế nào?]**

* **3A** · Chấp nhận và hòa nhập hai nhân cách: giữ tư thế vững vàng của Nhân cách B nhưng ánh mắt bớt lạnh lẽo hơn, chọn đối diện trọn vẹn hai phần của mình → `S06_A`

* **3B** · Hoang mang giữ khoảng cách: lùi lại một bước trong dáng vẻ giằng xé giữa Nhân cách A và Nhân cách B, chưa thể tiêu hóa việc chính mình đã giấu giếm mọi chuyện → `S06_B`

### S06_A · Chấp nhận — Hành lang kính, khi mưa tạnh

**Bối cảnh & neo không gian:** Hành lang nhìn ra khu vườn ướt mưa trong ánh sáng ban mai, khung cửa kính và bàn nhỏ gọn gàng; mặt kính vẫn phản chiếu mờ hai hình dáng của Camille.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt dịu dàng thay thế sắc mưa đêm u ám.

**Diễn biến:**

**Shot 1 · Toàn cảnh:** Ánh sáng đầu ngày rọi xuống hành lang; Camille đứng bên ô cửa khi mưa đã tạnh hẳn, dáng đứng điềm tĩnh của Nhân cách B nhưng bờ vai đã thả lỏng.

**Shot 2 · Cận cảnh:** Trong mặt kính, hình ảnh Nhân cách B không còn nhìn thẳng đầy thách thức, mà khẽ gật đầu, ánh mắt bớt lạnh.

**Shot 3 · Cận mặt & thoại:**

**Camille:** "Ra là em cứ đứng ở đó... đợi tôi quay lại nhìn."

Henri đứng lặng sau lưng cô, chờ cô quyết định điều tiếp theo.

**[LỰA CHỌN 4: Camille làm gì với Nhân cách B?]**

* **4A** · Gọi tên Nhân cách B, xin nghe trọn lý do (cần cờ HENRI KỂ: đi 1B và cờ THƯ CỦA B: đi 2B) → `S07_TRUE`
  * locked: "Chưa đủ vững để nghe trọn sự thật: cần cả lời kể của Henri và lá thư của B."

* **4B** · Chấp nhận B tồn tại nhưng chưa hỏi lý do, đứng lặng nhìn ánh sáng → `S07_BS`

* **4C** · Nhờ Henri tìm cách làm B im lặng hẳn để trở lại làm "cô gái cũ" → `S07_BAD`

### S06_B · Giữ khoảng cách — Hành lang kính, khi mưa tạnh

**Bối cảnh & neo không gian:** Hành lang nhìn ra khu vườn ướt mưa trong ánh sáng ban mai; Camille đứng sát ô cửa, một tay vịn khung kính.

**Ánh sáng & màu sắc:** Ánh nắng sớm vàng nhạt, nhưng mặt kính chia đôi bóng cô thành hai mảng sáng – tối.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille lùi một bước, tay bấu mép bàn nhỏ; ánh mắt chuyển qua lại giữa mặt kính và Henri.

**Shot 2 · Cận cảnh:** Trong phản chiếu, Nhân cách B đứng yên, chờ; Nhân cách A siết chặt tờ giấy trong tay (mẩu giấy hoặc lá thư) đến nhàu.

**Shot 3 · Cận mặt & thoại:**

**Henri:** "Em không cần quyết ngay."

**Camille:** "Tôi không biết mình sợ nhìn thấy cô ấy, hay sợ điều cô ấy đã nhìn thấy thay tôi."

**[LỰA CHỌN 5: Camille làm gì với Nhân cách B?]**

* **5A** · Gọi tên Nhân cách B, xin nghe trọn lý do (cần cờ HENRI KỂ: đi 1B và cờ THƯ CỦA B: đi 2B) → `S07_TRUE`
  * locked: "Chưa đủ vững để nghe trọn sự thật: cần cả lời kể của Henri và lá thư của B."

* **5B** · Quay đi, nói với Henri cần thêm thời gian → `S07_BS`

* **5C** · Phủ nhận tất cả, đập vỡ tấm gương → `S07_BAD`

### S07_TRUE · Cuộc trò chuyện hai nhân cách — Hành lang kính lúc bình minh

**Bối cảnh & neo không gian:** Hành lang kính khi mặt trời vừa lên; Camille đứng trước mặt kính, phản chiếu là Nhân cách B; Henri ngồi trên ghế dài cuối hành lang, lặng lẽ.

**Ánh sáng & màu sắc:** Ánh nắng đầu ngày vàng nhạt xuyên mặt kính, hai hình Camille lồng nhau ở rìa vai.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille mở lời bằng cái tên chưa từng gọi; trong mặt kính, B gật đầu.

**Shot 2 · Cắt đối lập:** Camille (A, cardigan xám) và Camille (B, ghi-lê đen) cùng nói, từng câu nối nhau không giành lời.

**Shot 3 · Cận mặt & thoại:**

**Camille (B):** "Đêm ở vách đá, người buông tay không phải em. Chị giữ lại ký ức đó để em ngủ được."

**Camille (A):** "Cảm ơn vì đã mang nó một mình."

### S07_BS · Câu hỏi bỏ ngỏ — Phòng khách biệt thự, buổi sáng

**Bối cảnh & neo không gian:** Phòng khách biệt thự khi trời sáng hẳn; Camille ngồi bên bàn gỗ với cuốn sổ tay; ly nước vẫn đặt cạnh cuốn sổ; Henri đặt tách trà xuống rồi lùi ra cửa.

**Ánh sáng & màu sắc:** Ánh sáng ban ngày trắng đục qua kính, bớt ngột ngạt hơn đêm qua.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille cùng Henri trở về phòng khách khi trời đã sáng hẳn; cô ngồi xuống viết một câu dưới trang có nét chữ sắc gọn: "Vì sao em giấu?"

**Shot 2 · Cận cảnh:** Cô gấp sổ lại, đứng dậy; trang giấy ở phía sau khẽ hiện thêm một dòng mực còn ướt: "Chưa phải bây giờ."

**Shot 3 · Cận mặt & thoại:**

**Henri (từ cửa):** "Em ổn không?"

**Camille:** "Chưa. Nhưng em biết mình không đứng một mình."

### S07_BAD · Mặt gương nứt — Hành lang kính, mây kéo về

**Bối cảnh & neo không gian:** Hành lang kính, mặt kính lớn trước mặt Camille; Henri đứng cạnh, tay vừa rút ống thuốc an thần từ túi áo (theo lời nhờ ở 4C hoặc theo phản xạ nghề nghiệp khi cô hoảng loạn ở 5C), chưa mở nắp.

**Ánh sáng & màu sắc:** Mây dày kéo lại che nắng sớm vừa lên, đèn hành lang vàng nhạt tạo bóng dài trên sàn.

**Diễn biến:**

**Shot 1 · Trung cảnh:** Camille nhìn thẳng mặt kính, cố đẩy Nhân cách B ra khỏi phản chiếu; B không chớp mắt.

**Shot 2 · Cận cảnh:** Cô giật ống thuốc từ tay Henri rồi quăng thẳng vào mặt kính; kính nứt ra nhiều mảnh, trong mỗi mảnh B vẫn đứng nguyên.

**Shot 3 · Cận mặt & thoại:**

**Camille:** "Biến đi. Tôi không cần cô."

**Henri (lùi một bước):** "Tôi không còn lời nào để kể cho em nữa."

### CÁC KẾT CỤC

#### END_TU_NHAN_DIEN_TRON_VEN · ENDING 1 – Tự Nhận Diện Trọn Vẹn *(True)*
Qua `S07_TRUE`, đến từ 4A hoặc 5A, cần cả `henri_ke_thuc` (1B) và `co_thu_cua_b` (2B). Camille gọi tên B, và lần đầu hai nhân cách nói chuyện mà không phải chen nhau giành miệng. B kể rằng đêm ở vách đá, người buông tay không phải Camille; B đã giấu để cô không phải mang ký ức ấy một mình.

**Camille:** "Hóa ra người bảo vệ tôi suốt thời gian qua... chính là phần mạnh mẽ nhất của tôi mà tôi từng lãng quên."

**Lời dẫn (VO / Dòng kết):** "Khi gương soi phản chiếu cả hai bản thể, cô không còn là kẻ mù giữa những ký ức rời rạc nữa."

*Chơi lại:* từ `S01` chọn 1B rồi 2B để đủ hai cờ; hoặc thử 4B/5B để xem câu hỏi bỏ ngỏ.

#### END_GUONG_CHIEU_HAI_MAT · ENDING 2 – Gương Chiếu Hai Mặt *(Bittersweet)*
Qua `S07_BS`, đến từ 4B hoặc 5B, với bất kỳ tổ hợp cờ nào. Camille chưa hỏi B vì sao đã giấu; cô chấp nhận mình có hai nửa nhưng chưa biết nửa kia cất giữ điều gì. Bình minh lên sau đêm mưa, nhưng câu hỏi về hai con người trong cùng một cơ thể vẫn vang lên lặng lẽ.

**Camille:** "Nếu chính tôi là người giấu đi sự thật này... thì tôi đã giấu vì điều gì?"

**Lời dẫn (VO / Dòng kết):** "Bình minh lên sau đêm mưa, nhưng câu hỏi về hai con người trong cùng một cơ thể vẫn vang lên lặng lẽ."

*Chơi lại:* từ `S06_A`/`S06_B`, hoặc từ `S01` để gom đủ cờ rồi chọn 4A/5A.

#### END_GUONG_VO · ENDING 3 – Gương Vỡ *(Bad)*
Qua `S07_BAD`, đến từ 4C hoặc 5C, với bất kỳ tổ hợp cờ nào. Camille cố trục xuất B: mặt kính nứt thành nhiều mảnh, trong mỗi mảnh B vẫn đứng nguyên, nhìn cô không chớp mắt. Henri lùi lại, biết mình không còn lời nào để kể. Vài đêm sau, Camille thức dậy lúc ba giờ sáng, cầm bút, và nét chữ sắc gọn lại hiện lên trên trang giấy.
*Chơi lại:* từ `S05`, chọn lại LỰA CHỌN 3 rồi LỰA CHỌN 4 hoặc 5.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Chọn 1 và 2 giờ đổi cảnh thật: 1A/1B → `S02_A`/`S02_B` (tự lục bàn gỗ hay nghe Henri kể về những đêm cô tự viết); 2A/2B → `S04_A`/`S04_B` (một mình ra hành lang hay mở lá thư cùng Henri). Chọn 3 → `S06_A`/`S06_B`.
* Thêm 2 cờ: `henri_ke_thuc` (1B) và `co_thu_cua_b` (2B), đọc ở 4A/5A để mở nút "gọi tên B, xin nghe trọn lý do"; nút khóa hiện kèm lý do.
* Thêm lựa chọn 4 và 5 (cuối từng nhánh S06), thêm kết `END_GUONG_VO` (Bad); gán loại kết cho hai kết gốc (Tự Nhận Diện = True, Gương Chiếu Hai Mặt = Bittersweet). Bản gốc quyết kết bằng 3A/3B; nay 3A/3B chỉ đổi cảnh và cảm xúc, kết quyết định ở LỰA CHỌN 4/5.
* Sửa các chi tiết gài: ngăn kéo khóa xuất hiện từ `S01`, chiếc hộp chứa chìa được mở ở `S02` (cả hai nhánh), phong thư kín trong ngăn kéo (cài cho cờ THƯ CỦA B); Henri được xác định là bác sĩ riêng của Camille và lời hứa "không nói trước" được nêu ở `S05`, giải mâu thuẫn "Henri biết sẵn" với "cả hai mới bàng hoàng"; "biến cố ở vách đá" được nói tới ở S01 (cảnh nền) và ở kết 1 (B giữ ký ức đêm đó giúp Camille); "vách đá sương mù" thêm vào cảnh nền S01.
* Bỏ phần "Prompt AI" gốc. Hai biến thể S04 gốc (một bộ shot chung) được viết thành hai cảnh `S06_A`/`S06_B` có shot riêng.
* `S04_A` ở bối cảnh B còn `S04_B` ở bối cảnh A (bản gốc đổi sang hành lang ngay sau S02). Nhân cách A và B là cùng một người nên chỉ tính 1 nhân vật có tên trong khung; mỗi khung vẫn ≤ 2 nhân vật có tên (Camille + Henri).
* Thị trường ghi Normandie · EUR (bản gốc chỉ ghi "châu Âu").
* Thêm 5 cảnh mới (tổng 14 cảnh + 3 kết = 17): `S02_C` (mảnh ký ức vách đá, gài trước cho lời kể của B ở kết True), `S04_C` (dòng chữ hiện trên hơi nước, nối vào twist `S05`), và 3 cảnh dẫn vào kết `S07_TRUE`, `S07_BS`, `S07_BAD`. Nút 4/5 nay trỏ vào S07, rồi mới tới kết.

**Sửa logic (vòng kiểm tra)**
* `S01`: nói rõ Henri là bác sĩ riêng ngay từ đầu (đường 1A trước đó chỉ biết điều này ở `S05`).
* `S03`: bỏ "nhận ra sự trùng khớp mà cả hai chưa từng lý giải" (đường 1B Henri đã kể Camille tự viết) → Henri nét mặt không đổi như đã thấy nét chữ nhiều lần; câu Camille đổi thành "những thứ này nằm đây từ khi nào? Em không nhớ đã cất chúng" để đúng với cả đường 1A (chưa biết gì) lẫn 1B (đã nghe Henri kể).
* `S05`: bỏ "hồ sơ" (chưa từng xuất hiện) trong shot 1.
* `S06_B`: "mẩu giấy" → "tờ giấy (mẩu giấy hoặc lá thư)" vì đường 2B Camille cầm lá thư, không phải mẩu giấy.
* `S07_BS`: thêm câu nối Camille và Henri trở về phòng khách (trước đó nhảy từ hành lang sang phòng khách không giải thích).
* `S07_BAD`: ống thuốc an thần có nguồn (Henri rút từ túi áo, đúng cho cả 4C lẫn 5C); bầu trời "mây kéo về che nắng sớm" thay cho "ánh bình minh bị che" (`S06` đã tả nắng sớm, tránh lùi thời gian).
* Thẻ tập: bổ sung đủ các cảnh dùng bối cảnh B (S04_C, S06_A/B, S07_TRUE, S07_BAD) và ghi `S07_BS` ở bối cảnh A.
* Thời lượng: sửa "10 cảnh trước kết" → 9 (đếm lại theo đường chơi) và các mốc 270/300/345s.

**Thời lượng ước tính** (mỗi cảnh ~28–35s, kết ~20–30s; mọi đường đều qua 9 cảnh trước kết: S01, S02_A/B, S02_C, S03, S04_A/B, S04_C, S05, S06_A/B + cảnh S07; tổng 14 cảnh + 3 kết = 17):
* Ngắn nhất: ~270s (9 cảnh × ~28s, kết ~20s)
* Trung vị: ~300s
* Dài nhất: ~345s (9 cảnh × ~35s, kết ~30s)

**Lựa chọn yếu nhất:** LỰA CHỌN 3 (3A/3B): hai nhánh chỉ khác cảnh S06 và cùng dẫn tới bộ kết như nhau; 4C/5C ("làm B im lặng" / "đập gương") cũng dễ đoán là nút bẫy.

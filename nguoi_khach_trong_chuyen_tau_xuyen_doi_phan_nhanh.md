# KỊCH BẢN PHÂN NHÁNH — NGƯỜI KHÁCH TRONG CHUYẾN TÀU XUYÊN ĐỒI (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `nguoi_khach_trong_chuyen_tau_xuyen_doi.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Tuyến tàu đêm vùng đồi, châu Âu (thành phố hư cấu) · tiền euro · tên nhân vật theo thị trường (bản sản xuất viết tiếng Anh); tập đoàn hư cấu "Halden" |
| Thể loại · cơ chế | Trinh thám – Bí mật gia tộc – Twist người khai báo · Nhà báo điều tra Lucas gặp người phụ nữ tự nhận là người thừa kế mang cuốn nhật ký tài chính có thể làm sụp đổ Tập đoàn Halden; cái giá: tin nhầm người mồi nhử thì mất bản gốc, bỏ mặc người mồi nhử thì mất mạng một con người. |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Khoang tàu đêm sương mù (S01, S02_A, S02_B, S02, S03_A, S03_B, S05) · B: Hành lang nối toa & cửa khoang (S04, S05_A, S05_B) · C: Sân ga nhỏ trong sương sớm (S06, S07_A, S07_B, S07_C) |
| Nhân vật | `lucas` Lucas (nhà báo điều tra; áo khoác dạ xám tro, sổ tay/máy ghi âm) · `mireille` Mireille (người tự xưng thừa kế, thực ra là mồi nhử; áo măng tô lạc đà/nâu sáng, khăn choàng) · `anton` Anton (người giữ nhật ký thật, nhân viên phục vụ toa; trang phục tối màu giản dị, mũ/khăn gọn gàng; rót trà ở S01) · `brandt` Brandt (kẻ theo dõi của Halden; áo khoác đen, mũ phớt xám, sẹo ngang chân mày) |
| Cờ | `thay_ke_theo_doi=true`: đặt ở 1B hoặc 2B, đọc ở 4C · `cam_ban_goc=true`: đặt ở 3A, đọc ở hình thoi kiểm tra sau 4B và 4C |
| Cờ là gì? | **THẤY KẺ THEO DÕI** (`thay_ke_theo_doi`) = Lucas đã nhìn rõ mặt/biết tên kẻ rình trên tàu (qua kính cửa sổ hoặc nhờ Mireille chỉ điểm). **CẦM BẢN GỐC** (`cam_ban_goc`) = Lucas đã nhận bản nhật ký gốc từ Anton, mang theo xuống sân ga. |
| Gợi ý khóa nút | 4C: "Chưa nhìn rõ kẻ theo dõi — cần đi 1B hoặc 2B" / "You have not yet seen the tail — needs 1B or 2B" |
| Kết cục | `END_MANH_MOI_THAT` (True, 4C + CẦM BẢN GỐC) · `END_VAN_CO_MOI` (Bittersweet, 4B + CẦM BẢN GỐC, hoặc 4C không cầm bản gốc) · `END_NHAT_KY_MAT_DAU` (Bad, 4A, hoặc 4B không cầm bản gốc) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Khoang tàu đêm · Anton rót trà · người phụ nữ đặt cuốn sổ bìa da lên bàn · Cuốn sổ này có thể phơi bày tất cả"] --> C1{"LỰA CHỌN 1: Mở sổ hay dò kẻ rình?"}
    C1 -->|"1A · Kiểm tra kỹ nội dung cuốn sổ ngay tại bàn"| S2A["S02_A · A: Lật sổ tại bàn · trang bị cắt gọn bằng dao · số trang nhảy cóc"]
    C1 -->|"1B · Quan sát phản ứng khi nhắc kẻ theo dõi (đặt cờ THẤY KẺ THEO DÕI)"| S2B["S02_B · A: Hỏi về kẻ theo dõi · bóng người mũ xám phản chiếu trên kính · Lucas thấy rõ sẹo ngang chân mày"]
    S2A --> S2["S02 · A: Trang sổ bị xé, không khớp mốc thời gian · Đây không phải bản gốc · Anton đứng dậy ở hàng ghế sau"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2: Đi tìm hay hỏi thẳng?"}
    C2 -->|"2A · Lập tức quay lại hàng ghế sau tìm người giữ bản gốc"| S3A["S03_A · A: Hàng ghế sau trống · khăn ăn có chữ Hành lang, một mình"]
    C2 -->|"2B · Giữ bình tĩnh, hỏi ai nắm bản thật (đặt cờ THẤY KẺ THEO DÕI)"| S3B["S03_B · A: Mireille thú nhận làm mồi nhử · chỉ tên Brandt · bước sang toa ăn để kéo mắt kẻ rình"]
    S3A --> S4["S04 · B: Hành lang nối toa · Anton lộ diện · Anh mới là người tôi cần gặp"]
    S3B --> S4
    S4 --> C3{"LỰA CHỌN 3: Nhận bản gốc hay tự xác minh?"}
    C3 -->|"3A · Nhận bản gốc và bắt tay công bố sự thật (đặt cờ CẦM BẢN GỐC)"| S5A["S05_A · B: Lucas giấu bản gốc vào lớp lót áo · lời hứa giữ tên Mireille ngoài mặt báo"]
    C3 -->|"3B · Giữ thế độc lập, xác minh lại thông tin"| S5B["S05_B · B: Lucas dò dấu mốc dưới đèn hành lang · khớp trang bị cắt · Anton giữ lại bản gốc, đưa danh thiếp"]
    S5A --> S5["S05 · B · 05:30: Toa ăn trống · ghế Mireille để lại khăn choàng · tàu qua đường hầm cuối chặng"]
    S5B --> S5
    S5 --> S6["S06 · C: Sân ga nhỏ rạng sáng · Brandt chờ ở bậc thang · Mireille xuống tàu"]
    S6 --> C4{"LỰA CHỌN 4: Đối mặt kẻ rình thế nào?"}
    C4 -->|"4A · Rời ga lối sau cùng Anton, để Mireille lại một mình"| S7A["S07_A · C: Theo Anton ra lối sau · nhìn Mireille bị dẫn đi qua kính"]
    C4 -->|"4B · Chặn Brandt, hỏi thẳng ai thuê ông ta"| S7B["S07_B · C: Chặn Brandt dưới mái che · hắn liếc vạt áo Lucas"]
    S7A --> E_C(["ENDING 3 · Nhật Ký Mất Dấu"])
    S7B --> K1{"Kiểm tra: cầm bản gốc (đi 3A)?"}
    C4 -->|"4C · Chỉ mặt Brandt trước trưởng ga (cần cờ THẤY KẺ THEO DÕI: đi 1B hoặc 2B)"| S7C["S07_C · C: Chỉ mặt Brandt trước trưởng ga · đèn lồng giơ lên"]
    S7C --> K2{"Kiểm tra: cầm bản gốc (đi 3A)?"}
    K1 -->|"Đi 3A"| E_B(["ENDING 2 · Ván Cờ Mới"])
    K1 -->|"Không đi 3A"| E_C
    K2 -->|"Đi 3A"| E_A(["ENDING 1 · Manh Mối Thật"])
    K2 -->|"Không đi 3A"| E_B
```

---

### Tuyến nhân vật
* **Lucas:** áo khoác dạ xám tro, sổ tay/máy ghi âm, ánh mắt sắc bén và thận trọng.
* **Mireille (người tự xưng thừa kế):** áo măng tô màu lạc đà/nâu sáng, khăn choàng, vẻ ngoài gấp gáp và đầy lo âu; thật ra là mồi nhử được thuê.
* **Anton (người giữ nhật ký thật):** nhân viên phục vụ toa, trang phục tối màu giản dị, mũ/khăn gọn gàng, phong thái điềm nhiên quan sát từ xa; người rót trà ở S01.
* **Brandt (kẻ theo dõi):** áo khoác đen, mũ phớt xám, sẹo ngang chân mày; làm việc cho Tập đoàn Halden.

**Twist cốt lõi:** Người phụ nữ tự xưng thừa kế chỉ là "mồi nhử" được cử lên tàu để đánh lạc hướng kẻ truy đuổi — bản nhật ký gốc nằm trong tay người nhân viên phục vụ lặng lẽ ngồi ở hàng ghế sau từ đầu chuyến đi (người đã rót cho Lucas tách trà ở S01).

---

### S01 · Khoang tàu đêm sương mù — Đoạn đồi vắng (~32s)
**Bối cảnh & neo không gian:** Khoang tàu cổ điển châu Âu với ghế bọc nhung tối màu, bàn nhỏ giữa hai ghế có tách trà và cuốn sổ bìa da (khóa đồng), cửa kính lớn nhìn ra đồi sương mù và cửa khoang ở phía sau; hàng ghế sau cùng có Anton ngồi lặng, và ở cuối toa một người đàn ông mũ phớt xám giấu mặt sau tờ báo.

**Ánh sáng & màu sắc:** Đèn vách vàng ấm nhẹ hòa với ánh sương mù xanh xám ngoài cửa kính; tông nâu nhung – vàng ấm – xám sương tạo cảm giác bí ẩn, khép kín.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Khoang tàu yên tĩnh khi chạy qua vùng đồi mờ sương; Lucas ngồi đối diện Mireille bên chiếc bàn nhỏ. Anton đặt tách trà xuống bàn, cúi chào rồi lui về hàng ghế sau cùng.

Shot 2 (8s · Trung cảnh): Mireille đặt cuốn sổ bìa da lên bàn, giọng gấp gáp kể về âm mưu đứng sau Tập đoàn Halden và nhắc có kẻ đang theo dõi cô trên tàu.

Shot 3 (8s · Cận cảnh): Cuốn sổ bìa da đặt trên bàn nhỏ; ánh mắt Lucas quan sát từng chi tiết trên bìa sổ và tay người đối diện.

Shot 4 (10s · Cận mặt & thoại): **Mireille:** "Cuốn sổ này có thể phơi bày tất cả." — Lucas khẽ nheo mắt: "Nếu vậy, tại sao cô lại mang nó đi một mình trên chuyến tàu này?"

**[LỰA CHỌN 1: Mở sổ hay dò kẻ rình?]**
* **1A** · Kiểm tra kỹ nội dung bên trong cuốn sổ ngay tại bàn → `S02_A`
* **1B** · Quan sát phản ứng của cô ấy khi nhắc tới kẻ đang theo dõi trên tàu → `S02_B` (đặt cờ THẤY KẺ THEO DÕI)

### S02_A · Lật sổ tại bàn — Vẫn tại khoang tàu (~30s)
**Bối cảnh & neo không gian:** Giữ nguyên ghế nhung, bàn nhỏ có tách trà và cuốn sổ, cửa kính sương mù; người đàn ông mũ xám vẫn ngồi sau tờ báo ở cuối toa.

**Ánh sáng & màu sắc:** Đèn vách vàng ấm rọi lên trang giấy ố vàng.

**Shot & góc quay:**

Shot 1 (8s · Cận cảnh): Lucas mở khóa đồng, lật từng trang: mực khác sắc, số trang nhảy cóc.

Shot 2 (8s · Cận cảnh): Mép giấy những trang bị mất cắt gọn như bằng dao rọc, không phải xé vội.

Shot 3 (8s · Trung cảnh): Bàn tay Mireille đưa ra định gập sổ lại; Lucas giữ nguyên trang đang mở.

Shot 4 (6s · Cận mặt): Lucas ngước lên, ánh mắt chậm rãi, không nói gì.

→ `S02`.

### S02_B · Hỏi về kẻ theo dõi — Vẫn tại khoang tàu (~30s)
**Bối cảnh & neo không gian:** Giữ nguyên ghế nhung, bàn nhỏ, ô cửa kính sương mù đóng vai gương phản chiếu toàn khoang.

**Ánh sáng & màu sắc:** Đèn vách vàng ấm phản chiếu mờ lên kính, bóng người phía sau hiện rõ như trong gương.

**Shot & góc quay:**

Shot 1 (8s · Cận mặt): Lucas hạ giọng: "Cô nói có người theo dõi trên tàu. Ở đâu?" Mireille không quay đầu.

Shot 2 (8s · Cận cảnh): Mắt Mireille liếc về ô kính; trong kính, người đàn ông mũ xám hạ tờ báo xuống — sẹo ngang chân mày hiện rõ.

Shot 3 (8s · Trung cảnh): Lucas giữ nguyên vẻ mặt, nhớ kỹ gương mặt phản chiếu; ngón tay Mireille siết quai túi, nhưng ánh mắt cô giống đã tập trước hơn là sợ hãi.

Shot 4 (6s · Cận mặt): Người đàn ông mũ xám nâng báo lên lại như chưa có chuyện gì.

→ `S02`.

### S02 · Điểm bất thường trên trang giấy — Vẫn tại khoang tàu (~32s)
**Bối cảnh & neo không gian:** Giữ nguyên ghế nhung tối màu, bàn nhỏ có tách trà/cuốn sổ và cửa kính sương mù bên hông; ô kính hành lang nhìn ra hàng ghế sau cùng.

**Ánh sáng & màu sắc:** Ánh đèn vách ấm rọi rõ sự thay đổi biểu cảm của hai nhân vật khi điểm mâu thuẫn lộ ra.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Lucas lật mở các trang sổ, nhận ra nhiều trang bị cắt rời hoặc chỉ là bản ghi chép rời rạc, mốc thời gian nhảy từ tháng Ba sang tháng Mười một năm sau.

Shot 2 (7s · Cận cảnh): Gương mặt Mireille thoáng bối rối khi bị Lucas chỉ thẳng điểm không khớp.

Shot 3 (8s · Trung cảnh): Qua ô kính khoang tàu, Anton ở hàng ghế sau khẽ chuyển động, thu khay trà rồi đứng dậy.

Shot 4 (10s · Cận mặt & thoại): **Lucas:** "Đây không phải bản gốc." — **Mireille:** "Vì bản gốc chưa bao giờ nằm trong tay tôi." Cô đẩy cuốn sổ về phía anh.

**[LỰA CHỌN 2: Đi tìm hay hỏi thẳng?]**
* **2A** · Lập tức quay lại hàng ghế sau để tìm người giữ bản gốc → `S03_A`
* **2B** · Giữ bình tĩnh, hỏi người phụ nữ ai là người nắm bản thật → `S03_B` (đặt cờ THẤY KẺ THEO DÕI)

### S03_A · Hàng ghế sau — Khoang tàu, ~04:30 (~30s)
**Bối cảnh & neo không gian:** Lối đi giữa các hàng ghế nhung, hàng ghế sau cùng trống với khay trà xếp gọn; người đàn ông mũ xám vẫn ở cuối toa, mặt khuất sau tờ báo.

**Ánh sáng & màu sắc:** Đèn vách vàng mờ, sương ngoài kính xanh xám nhạt dần về bình minh.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Lucas cầm cuốn sổ đứng dậy, bước nhanh dọc lối đi; Mireille nhìn theo, không ngăn.

Shot 2 (8s · Cận cảnh): Hàng ghế sau trống; trên ghế chỉ còn một chiếc khăn ăn gấp tư, dòng chữ bút chì: "Hành lang. Một mình."

Shot 3 (8s · Trung cảnh): Lucas lướt ngang người đàn ông mũ xám — chỉ thấy vành mũ và tờ báo, hắn không hề ngẩng lên — rồi đẩy cửa khoang.

Shot 4 (6s · Cận cảnh): Cửa khoang khép lại sau lưng anh; ánh đèn ga nhỏ le lói xa xa.

→ `S04`.

### S03_B · Mồi nhử thú nhận — Vẫn tại khoang tàu, ~04:30 (~32s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn nhỏ giữa hai ghế, tách trà nguội, cuốn sổ đã khép lại trong tay Lucas.

**Ánh sáng & màu sắc:** Ánh đèn vách vàng mờ, hai gương mặt gần nhau trong quầng sáng nhỏ.

**Shot & góc quay:**

Shot 1 (8s · Cận mặt): Lucas hạ giọng hỏi ai nắm bản thật; Mireille nuốt khan, vẻ gấp gáp dịu đi, chỉ còn mệt mỏi.

Shot 2 (8s · Cận mặt & thoại): **Mireille:** "Tôi chỉ là mồi. Họ trả tiền để tôi ngồi đây cho kẻ kia nhìn. Hắn tên Brandt, người của Halden, bám tôi từ ga đầu."

Shot 3 (8s · Trung cảnh): **Mireille:** "Người pha trà cho anh. Anton. Anh ấy chờ anh ngoài hành lang." Cô đứng dậy, khoác lại áo măng tô.

Shot 4 (8s · Toàn cảnh): Mireille đi chậm sang toa ăn, cố tình để Brandt nhìn thấy, chiếc khăn choàng bỏ lại trên bàn; người đàn ông mũ xám gấp báo, đi theo cách cô một khoảng.

→ `S04`.

### S04 · TWIST NGƯỜI GIỮ BẢN GỐC — Hành lang nối toa & cửa khoang, ~04:50 (~34s)
**Bối cảnh & neo không gian:** Hành lang hẹp nối giữa các khoang tàu có cửa kính nhỏ, đèn hành lang vàng nhạt chiếu dọc lối đi và ánh đèn ga nhỏ hiện ra ở phía xa; Anton đứng cạnh cửa kính, hai tay chắp trước ngực.

**Ánh sáng & màu sắc:** Ánh đèn vàng nhạt hành lang tương phản với sắc sương đêm lạnh lẽo qua cửa kính, đẩy nhịp chuyện sang cao trào.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Lucas bước ra hành lang khoang tàu, đối diện Anton đang đứng điềm nhiên.

Shot 2 (9s · Cận cảnh): Tập tài liệu/nhật ký gốc có chữ ký và dấu mốc đầy đủ được đưa ra trong tầm mắt Lucas.

Shot 3 (8s · Toàn cảnh): Tàu chậm lại qua một khúc cua; xa xa giữa đồi sương le lói ánh đèn ga nhỏ.

Shot 4 (10s · Cận mặt & thoại): **Anton:** "Cô ấy chỉ là người thu hút sự chú ý. Anh mới là người tôi cần gặp." — **Lucas:** "Tại sao là tôi?" — **Anton:** "Vì anh là người duy nhất hỏi cô ấy tại sao đi một mình." Lucas sững lại một nhịp rồi mỉm cười thận trọng.

**[LỰA CHỌN 3: Nhận bản gốc hay tự xác minh?]**
* **3A** · Nhận bản gốc và bắt tay cùng người giữ bí mật để công bố sự thật → `S05_A` (đặt cờ CẦM BẢN GỐC)
* **3B** · Giữ thế độc lập, xác minh lại toàn bộ thông tin trước khi quyết định → `S05_B`

### S05_A · Lời hứa trên hành lang — Hành lang nối toa (~32s)
**Bối cảnh & neo không gian:** Hành lang hẹp, cửa kính phủ sương, đèn ga ngày một gần.

**Ánh sáng & màu sắc:** Vàng nhạt hành lang, xám bình minh bắt đầu lọt qua kính.

**Shot & góc quay:**

Shot 1 (8s · Cận cảnh): Anton trao tập tài liệu; Lucas nhận bằng cả hai tay.

Shot 2 (8s · Cận cảnh): Lucas rạch lớp lót áo khoác dạ, giấu tập tài liệu vào trong.

Shot 3 (8s · Trung cảnh): **Anton:** "Tên cô ấy không được xuất hiện trên mặt báo." — **Lucas:** "Tôi hứa." Hai người bắt tay.

Shot 4 (8s · Toàn cảnh): Tàu rền chậm qua khúc cua, ánh đèn ga hiện lên xa xa; Anton liếc ra cửa kính: "Ngoài sân ga sẽ có người chờ."

→ `S05`.

### S05_B · Dò dấu mốc — Hành lang nối toa (~34s)
**Bối cảnh & neo không gian:** Hành lang hẹp, đèn vàng nhạt trên trần; cuốn sổ bìa da của Mireille còn trong tay Lucas.

**Ánh sáng & màu sắc:** Vàng nhạt gắt trên giấy, bóng hai người đổ nghiêng.

**Shot & góc quay:**

Shot 1 (9s · Cận cảnh): Lucas lật tài liệu gốc dưới đèn; đặt cạnh mép trang bị cắt của cuốn sổ Mireille — dấu mốc và chữ ký khớp từng nét.

Shot 2 (8s · Cận mặt): Lucas gật đầu chậm, nhưng gập tập tài liệu lại, trả về tay Anton.

Shot 3 (9s · Trung cảnh & thoại): **Lucas:** "Tôi cần người thứ ba xác nhận chữ ký." — **Anton:** "Khi sương tan, tôi không còn ở đây." Anton nhét vào tay anh một tấm danh thiếp: "Quán Lantern, đường nhà ga, trước tám giờ."

Shot 4 (8s · Toàn cảnh): Tàu vẫn lăn bánh giữa sương; Anton cất tập tài liệu vào áo, bước nhanh về cuối hành lang.

→ `S05`.

### S05 · Toa ăn trống — Khoang tàu & toa ăn, ~05:30 (~30s)
**Bối cảnh & neo không gian:** Lucas đi ngược từ hành lang về khoang tàu qua toa ăn; ghế nhung, bàn nhỏ với tách trà nguội, cửa kính đã sáng xám; cuối toa, chỗ ngồi của người đàn ông mũ xám.

**Ánh sáng & màu sắc:** Đèn vách vàng nhạt chập chờn rồi tắt hẳn khi tàu vào hầm; xám bình minh trở lại khi tàu ra khỏi hầm.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Lucas bước vào khoang: ghế của Mireille trống, chiếc khăn choàng nâu sáng bỏ lại trên bàn; ghế cuối toa của người đàn ông mũ xám cũng trống, tờ báo gấp gọn.

Shot 2 (7s · Cận cảnh): Tàu lao vào đường hầm cuối chặng, đèn vụt tắt; trong bóng tối chỉ có tiếng bánh sắt, rồi tiếng cửa toa đóng sầm ở phía xa.

Shot 3 (8s · Cận cảnh): Đèn sáng lại; tách trà nguội đổ nghiêng, dưới tách có một mẩu giấy vé của Mireille ghi hai chữ "ga nhỏ".

Shot 4 (7s · Toàn cảnh): Tàu ra khỏi hầm, đồi sương và mái ga nhỏ hiện ra phía trước; còi tàu báo vào ga.

→ `S06`.

### S06 · Sân ga nhỏ trong sương sớm — Khi tàu dừng hẳn, ~05:50 (~32s)
**Bối cảnh & neo không gian:** Sân ga nhỏ lát đá với mái che cổ điển, ánh đèn ga sáng dịu và đoàn tàu dừng lại bên cạnh trong màn sương sớm; trưởng ga cầm đèn lồng đứng cạnh cột; Anton đứng gần mái che; Brandt chờ ở chân bậc thang, Mireille bước xuống.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xám nhạt – vàng dịu hòa với đèn sân ga, khép lại chuyến đi đêm đầy bí ẩn.

**Shot & góc quay:**

Shot 1 (8s · Toàn cảnh): Tàu dừng hẳn bên sân ga nhỏ; Lucas bước xuống bậc thang. Nếu đã nhận bản gốc, tập tài liệu nằm ép trong lớp lót áo anh.

Shot 2 (8s · Trung cảnh): Anton đứng gần mái che sân ga, thần thái bình thản; chỉ cần một cái gật đầu, ông lùi vào bóng mái che, chờ.

Shot 3 (8s · Cận cảnh): Brandt chặn Mireille ở chân bậc thang, bàn tay đặt lên khuỷu tay cô; Mireille không dám nhìn Lucas.

Shot 4 (8s · Toàn cảnh chậm): Khung hình giữ ổn định trên sân ga yên tĩnh lúc rạng sáng; mọi ánh mắt dồn về phía Lucas.

**[LỰA CHỌN 4: Đối mặt kẻ rình thế nào?]**
* **4A** · Rời ga bằng lối sau cùng Anton, để Mireille lại một mình → `S07_A`
* **4B** · Bước ra chặn Brandt, hỏi thẳng ai thuê ông ta → `S07_B`
* **4C** · Chỉ mặt Brandt trước trưởng ga, nói rõ đã thấy ông ta rình trên tàu → `S07_C`
  * `locked:` cần cờ THẤY KẺ THEO DÕI (đi 1B hoặc 2B) — gợi ý: "Chưa nhìn rõ kẻ theo dõi — cần đi 1B hoặc 2B".

### S07_A · Lối sau sân ga — Sân ga nhỏ, ~05:55 (~28s)
**Bối cảnh & neo không gian:** Lối nhỏ sau mái che sân ga dẫn ra con đường đá; cánh cửa kho hành lý hé; từ khe cửa nhìn ra sân ga.

**Ánh sáng & màu sắc:** Xám sương sáng dần, vệt vàng của đèn lồng trưởng ga ở xa.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Lucas theo Anton luồn qua cửa kho hành lý, rời khỏi sân ga.

Shot 2 (7s · Cận cảnh): Qua khe cửa, Brandt dẫn Mireille đi dọc sân ga; cô ngoái lại một lần, không gọi tên anh.

Shot 3 (7s · Cận mặt & thoại): **Anton:** "Anh quay lại, cả hai ta đều mất. Nhớ lấy tên cô ấy mà đừng viết ra." Lucas siết vạt áo, nơi tập tài liệu nằm nếu anh đã nhận từ Anton.

Shot 4 (7s · Toàn cảnh): Sương khép lại sau lưng hai người, tiếng tàu rời ga xa dần.

→ `END_NHAT_KY_MAT_DAU`.

### S07_B · Chặn Brandt — Chân bậc thang sân ga, ~05:55 (~28s)
**Bối cảnh & neo không gian:** Dưới mái che sân ga, Brandt đứng cạnh Mireille ở chân bậc thang, trưởng ga cầm đèn lồng đứng cách vài bước; Lucas chặn lối đi.

**Ánh sáng & màu sắc:** Xám sương, đèn lồng vàng hắt lên sẹo ngang chân mày Brandt.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Lucas bước ra chắn đường; Brandt dừng, tay vẫn đặt trên khuỷu Mireille.

Shot 2 (7s · Cận mặt & thoại): **Lucas:** "Ai thuê ông?" — **Brandt:** "Anh nhà báo nên hỏi mình đang giữ gì thì hơn."

Shot 3 (7s · Cận cảnh): Brandt liếc vạt áo khoác của Lucas: nếu bản gốc nằm trong lớp lót, mắt hắn khựng lại một nhịp; nếu không, hắn nhếch môi.

Shot 4 (7s · Cận mặt): Mireille nhìn Lucas, môi mấp máy một chữ không thành tiếng; trưởng ga ngoảnh lại vì tiếng ồn.

→ Kiểm tra cờ CẦM BẢN GỐC (đi 3A): có → `END_VAN_CO_MOI`; không → `END_NHAT_KY_MAT_DAU`.

### S07_C · Chỉ mặt trước trưởng ga — Sân ga nhỏ, ~05:55 (~28s)
**Bối cảnh & neo không gian:** Giữa sân ga lát đá, trưởng ga cầm đèn lồng đứng cạnh cột, Brandt và Mireille ở chân bậc thang, Lucas bước vào giữa.

**Ánh sáng & màu sắc:** Đèn lồng vàng giơ cao quét lên các gương mặt trong sương xám.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Lucas gọi to trưởng ga, chỉ thẳng Brandt: "Người này bám theo một hành khách suốt chuyến."

Shot 2 (7s · Cận cảnh): Trưởng ga giơ đèn lồng lên mặt Brandt; sẹo ngang chân mày hiện rõ; hắn buông khuỷu Mireille.

Shot 3 (7s · Cận mặt & thoại): **Brandt:** "Anh sẽ hối tiếc vì làm lớn chuyện." — **Trưởng ga:** "Ông cho xem giấy tờ."

Shot 4 (7s · Cận cảnh): Mireille lùi hẳn ra sau lưng trưởng ga, thở dốc; Lucas thấy bàn tay mình run.

→ Kiểm tra cờ CẦM BẢN GỐC (đi 3A): có → `END_MANH_MOI_THAT`; không → `END_VAN_CO_MOI`.

---

### CÁC KẾT CỤC

#### END_MANH_MOI_THAT · ENDING 1 – Manh Mối Thật *(True)*
Lucas có được bản nhật ký gốc và mở ra bước ngoặt lớn cho vụ điều tra. Trước ánh mắt trưởng ga và tiếng đèn lồng khua trên đá, Brandt buông tay khỏi khuỷu Mireille, lùi vào sương; Mireille tự do, Anton gật đầu một lần cuối rồi lên chuyến tàu ngược. Cách đạt: 3A (cầm bản gốc) rồi 4C (cần 1B hoặc 2B). Chơi lại từ `S04` để thử 3B.

#### END_VAN_CO_MOI · ENDING 2 – Ván Cờ Mới *(Bittersweet)*
Bí mật trên chuyến tàu khép lại một nửa: hoặc bản gốc nằm trong áo Lucas, hoặc gương mặt Brandt đã bị lột công khai — chưa đủ cả hai. Trước khi quay đi, Brandt khẽ nhắc một cái tên cao hơn mình ("bà Halden không thích người thứ ba trên bàn cờ"), và cuộc chơi trở nên khó lường hơn. Cách đạt: 4B khi đã cầm bản gốc (3A), hoặc 4C khi chưa cầm (3B). Chơi lại từ `S06`.

#### END_NHAT_KY_MAT_DAU · ENDING 3 – Nhật Ký Mất Dấu *(Bad)*
Không ai đứng ra làm chứng cho nguồn gốc cuốn sổ: Mireille bị đưa đi trong sương, Anton biến vào sương và không bao giờ liên lạc lại, và dù Lucas giữ trong tay bản nào đi nữa, tòa soạn hoãn bài vô thời hạn. Cách đạt: 4A, hoặc 4B khi chưa cầm bản gốc. Chơi lại từ `S06`.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Thêm 2 cờ: `thay_ke_theo_doi` (đặt 1B hoặc 2B, đọc 4C) và `cam_ban_goc` (đặt 3A, đọc hai hình thoi sau 4B/4C); bản gốc không có cờ.
* Tách 1A/1B, 2A/2B, 3A/3B thành các cảnh khác nhau (`S02_A`/`S02_B`, `S03_A`/`S03_B`, `S05_A`/`S05_B`) thay vì hội tụ ngay; các cảnh hội tụ (`S02`, `S04`, `S06`) mở bằng đoạn trung lập.
* Thêm lựa chọn 4 ở `S06` (bản gốc `S04` không có lựa chọn) và hai hình thoi kiểm tra để kết cục phụ thuộc cờ; bản gốc chỉ liệt kê hai kết cục không điều kiện.
* Thêm 4 cảnh mới (14 cảnh + 3 kết = 17): `S05` (cầu nối trung lập: toa ăn trống, Mireille và Brandt đã đi trước, giải thích vì sao họ có mặt ở sân ga ở `S06`) và `S07_A`/`S07_B`/`S07_C` (mỗi lựa chọn 4 có cảnh hệ quả riêng dẫn vào kết cục hoặc hình thoi kiểm tra).
* Thêm kết cục thứ 3 `END_NHAT_KY_MAT_DAU` (Bad); gán loại: `END_MANH_MOI_THAT` = True, `END_VAN_CO_MOI` = Bittersweet.
* Đặt tên và gài sẵn nhân vật: Mireille (mồi nhử), Anton (người giữ bản gốc, rót trà ở S01 để người xem đã gặp ông từ đầu), Brandt (kẻ theo dõi của Halden, ngồi ở cuối toa từ S01 — nay thật sự xuất hiện trên hình, đã giải tỏa chi tiết "kẻ theo dõi chưa xuất hiện" ở 1B); đặt tên tập đoàn là Halden.
* Sửa mâu thuẫn thời gian: tóm tắt gốc nói tàu dừng "giữa đêm" còn S04 là bình minh; nay tàu đến ga nhỏ lúc 05:50 (rạng sáng), có mốc 04:30 / 04:50 trước đó.
* Sửa logic không gian: 2A "quay lại hàng ghế sau" nay thành cảnh riêng (hàng ghế trống, khăn ăn dặn ra hành lang), nên cuộc gặp ở hành lang `S04` khớp.
* Cờ `thay_ke_theo_doi` có thể đặt ở 1B (thấy mặt qua kính) hoặc 2B (Mireille chỉ điểm): cùng một ý nghĩa, đường 1A+2A không có cờ.
* Bỏ phần Prompt AI (Mức 1 không có prompt).

**Kiểm tra tổ hợp cờ ở lựa chọn có khóa (LỰA CHỌN 4)**
* THẤY KẺ THEO DÕI = không (đi 1A và 2A): mở 4A, 4B; 4C khóa có lý do.
* THẤY KẺ THEO DÕI = có (đi 1B hoặc 2B): mở 4A, 4B, 4C.
* CẦM BẢN GỐC chỉ đọc ở hai hình thoi sau 4B/4C; không tổ hợp nào ngõ cụt. Cả 3 kết cục tới được từ `S01`: True = 4C + 3A (cần 1B hoặc 2B); Bittersweet = 4B + 3A, hoặc 4C + 3B; Bad = 4A, hoặc 4B + 3B.

**Thời lượng ước tính** (cảnh ~28–34s, kết cục ~18–22s): ngắn nhất ~285s (1A, 2A, 3A, 4A: 9 cảnh + kết) · trung vị ~300s · dài nhất ~305s. Mỗi đường 9 cảnh + 1 kết, 4 lựa chọn; tổng toàn kịch bản 14 cảnh + 3 kết = 17.

**Lựa chọn yếu nhất:** LỰA CHỌN 4A (rời ga để Mireille lại) — kết thẳng vào Bad, ít hấp dẫn hơn 4B/4C.

**Sửa logic (vòng kiểm tra)**
* `S01`: Mireille nhắc có kẻ theo dõi (trước đó `S02_B` cho Lucas nói "cô nói có người theo dõi" mà chưa ai nói).
* `S02`/`S03_A`/`S03_B`/`S05_B`: cuốn sổ giả được Mireille đẩy sang cho Lucas, nên ở `S05_B` anh có sổ để so mép trang cắt (trước đó "tờ giấy trang sổ gốc" không có nguồn); `S02` đổi "xé rời" → "cắt rời" cho khớp `S02_A`.
* `S03_A`: bỏ "không thấy mặt" (sai với đường 1B+2A, Lucas đã thấy sẹo) → "hắn không hề ngẩng lên".
* `S03_B`: "áo choàng" → áo măng tô, và Mireille bỏ lại khăn choàng trên bàn (khớp `S05`).
* Mốc tàu: `S04`, `S05_A`, `S05_B` không còn cho tàu "giảm tốc hẳn" lúc 04:50 rồi lại lao vào đường hầm 05:30 → chỉ chậm qua khúc cua, đèn ga xa xa.
* `S06` shot 2: Anton không "biến vào sương" trước lựa chọn (4A còn cần anh dẫn lối sau) → lùi vào bóng mái che, chờ.
* Chưa sửa: Lucas ở đường 1A+2A không biết Brandt là kẻ theo dõi cho tới `S06` (đúng ý đồ: 4C bị khóa); mẩu vé "ga nhỏ" ở `S05` chỉ là chi tiết không gắn nhánh.

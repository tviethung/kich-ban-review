# KỊCH BẢN PHÂN NHÁNH — BẢN HỢP ĐỒNG HÔN NHÂN CỦA NGƯỜI LẠ

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Bản Hợp Đồng Hôn Nhân Của Người Lạ.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Cưới trước yêu sau – Twist danh tính – Chồng hờ hóa chủ nợ lớn nhất. Để giữ lại xưởng thiết kế gia đình trước nguy cơ bị thu hồi nợ, Gia Hân chấp nhận ký hợp đồng kết hôn giả một năm với Lục Thiên — người đàn ông tự nhận chỉ là kiến trúc sư tự do đang cần hộ khẩu thành phố. Suốt nửa năm sống chung bình lặng, Gia Hân luôn cố gắng che giấu khoản nợ khổng lồ vì sợ làm liên lụy anh, cho đến ngày chủ nợ lớn nhất trực tiếp tới xưởng để siết tài sản |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | Xưởng thiết kế nhỏ (S01–S02) · góc cửa sổ xưởng thiết kế (S03) · khoảng sân trước xưởng thiết kế (S04) — theo tiêu đề cảnh của bản gốc |
| Nhân vật | Gia Hân (áo sơ mi vải lanh/len mỏng màu be, tạp dề vải hoặc cầm cuộn bản vẽ, ánh mắt kiên cường nhưng giấu nét lo âu) · Lục Thiên (áo sơ mi tối màu xắn tay áo gọn gàng, đồng hồ dây da, phong thái điềm đạm, ánh nhìn luôn dịu xuống khi ở cạnh Hân) · Đại diện quỹ thu hồi nợ (vest xám cứng nhắc, cầm tập hồ sơ niêm phong) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_HOP_DONG_TRON_DOI` · `END_CHU_NO_NGOT_NGAO` (bản gốc chưa ghi loại, chưa ghi điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Xưởng: chủ nợ tới đòi hạn cuối · Gia Hân che giấy báo nợ"] --> C1{"LỰA CHỌN 1: S01"}
    C1 -->|"1A · Kéo đại diện ra ngoài nói riêng để giấu Lục Thiên"| S2["S02 · Lục Thiên giữ lệnh niêm phong · đại diện: Ngài Lục sao ngài lại ở đây"]
    C1 -->|"1B · Đứng chắn trước bàn, tự nhận trách nhiệm"| S2
    S2 --> C2{"LỰA CHỌN 2: S02"}
    C2 -->|"2A · Hỏi thẳng Lục Thiên về thân phận thật"| S3["S03 · Twist: hợp đồng cùng giấy xóa nợ trên bệ cửa sổ · chữ ký ký sẵn từ sáu tháng trước"]
    C2 -->|"2B · Im lặng quan sát Lục Thiên xử lý đại diện"| S3
    S3 --> C3{"LỰA CHỌN 3: S03"}
    C3 -->|"3A · Trách nhẹ sự giấu giếm nhưng xúc động"| S4["S04 · Sân xưởng nắng chiều · Lục Thiên nắm tay Gia Hân"]
    C3 -->|"3B · Xé điều khoản kết hôn giả, đổi thành lời hẹn nghiêm túc"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"điều kiện: bản gốc chưa ghi"| E_1(["ENDING 1 · Hợp Đồng Trọn Đời"])
    K -->|"điều kiện: bản gốc chưa ghi"| E_2(["ENDING 2 · Chủ Nợ Ngọt Ngào"])
    style K fill:#9e9e9e,color:#fff
```

---

### Tuyến nhân vật

* **Gia Hân:** áo sơ mi vải lanh/len mỏng màu be, tạp dề vải hoặc cầm cuộn bản vẽ, ánh mắt kiên cường nhưng giấu nét lo âu.
* **Lục Thiên:** áo sơ mi tối màu xắn tay áo gọn gàng, đồng hồ dây da, phong thái điềm đạm, ánh nhìn luôn dịu xuống khi ở cạnh Hân.
* **Đại diện quỹ thu hồi nợ:** vest xám cứng nhắc, cầm tập hồ sơ niêm phong.

**Mở đầu / Tóm tắt:** Để giữ lại xưởng thiết kế gia đình trước nguy cơ bị thu hồi nợ, Gia Hân chấp nhận ký hợp đồng kết hôn giả một năm với Lục Thiên — người đàn ông tự nhận chỉ là kiến trúc sư tự do đang cần hộ khẩu thành phố. Suốt nửa năm sống chung bình lặng, Gia Hân luôn cố gắng che giấu khoản nợ khổng lồ vì sợ làm liên lụy anh, cho đến ngày chủ nợ lớn nhất trực tiếp tới xưởng để siết tài sản.

**Twist cốt lõi:** Lục Thiên không hề là kiến trúc sư bình thường cần hộ khẩu — chính anh là người đứng sau quỹ đầu tư đã mua lại toàn bộ khoản nợ của xưởng Gia Hân từ đầu, và bản hợp đồng hôn nhân chỉ là cái cớ hợp pháp để anh bảo vệ cô mà không làm tổn thương lòng tự trọng của cô.

---

### S01 · Xưởng thiết kế nhỏ — Buổi sáng nắng nhẹ (25s)

**Bối cảnh & neo không gian:** Xưởng thiết kế trần cao với bàn gỗ lớn bày bản vẽ và mẫu vật liệu, kệ gỗ đựng cuộn giấy, cửa kính lớn nhìn ra sân nhỏ và cánh cửa gỗ ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt chiếu xuyên qua cửa kính tạo vệt sáng ấm trên bàn gỗ; tông be – nâu gỗ – trắng ngà tạo cảm giác mộc mạc, gần gũi.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Gia Hân đứng bên bàn gỗ sắp xếp bản vẽ; Lục Thiên bước tới đặt cốc cà phê ấm lên góc bàn.

Shot 2 (7s · Trung cảnh): Chuông cửa vang lên; Đại diện quỹ thu hồi nợ đẩy cửa bước vào cầm tập hồ sơ niêm phong.

Shot 3 (6s · Cận cảnh): Bàn tay Gia Hân khẽ run khi che tờ giấy báo nợ trên bàn, không muốn Lục Thiên nhìn thấy.

Shot 4 (6s · Cận mặt & thoại): **Đại diện:** "Hôm nay là hạn cuối thanh toán." — **Gia Hân:** "Cho tôi thêm ba ngày, đừng làm ồn ở đây."

**[LỰA CHỌN 1]**
* **1A** · Kéo đại diện ra ngoài nói chuyện riêng để giấu Lục Thiên → `S02`
* **1B** · Đứng chắn trước bàn làm việc, tự mình nhận toàn bộ trách nhiệm → `S02`

### S02 · Cú bẻ lái ngay tại bàn làm việc — Vẫn tại xưởng thiết kế (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ lớn bày bản vẽ, kệ cuộn giấy và cửa kính sáng nắng phía sau.

**Ánh sáng & màu sắc:** Ánh sáng ban ngày rõ nét làm nổi bật sự thay đổi bầu không khí từ ấm áp sang căng thẳng đối đầu.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Đại diện giơ lệnh niêm phong lên chuẩn bị dán lên bàn thiết kế; Gia Hân bước tới ngăn lại.

Shot 2 (6s · Cận cảnh): Một bàn tay khác giữ lấy tờ lệnh niêm phong từ phía sau — Lục Thiên bước lên ngang hàng với Gia Hân.

Shot 3 (6s · Cận mặt): Đại diện nhìn rõ gương mặt Lục Thiên liền sững người, lập tức thu lại vẻ cứng rắn ban đầu.

Shot 4 (6s · Trung cảnh & thoại): Đại diện cúi đầu: **Đại diện:** "Ngài Lục... sao ngài lại ở đây?" — Gia Hân chết lặng nhìn sang chồng mình.

**[LỰA CHỌN 2]**
* **2A** · Hỏi thẳng Lục Thiên về thân phận thật sự của anh → `S03`
* **2B** · Im lặng quan sát cách Lục Thiên xử lý đại diện thu hồi nợ → `S03`

### S03 · TWIST BẢN HỢP ĐỒNG GỐC — Góc cửa sổ xưởng thiết kế (25s)

**Bối cảnh & neo không gian:** Bệ cửa sổ gỗ rộng nhìn ra khoảng sân nhiều cây xanh, bàn trà nhỏ cạnh cửa sổ và ánh sáng dịu hắt ngang.

**Ánh sáng & màu sắc:** Ánh sáng tự nhiên dịu nhẹ, làm nổi bật khoảng lặng cảm xúc và sự đảo chiều mối quan hệ.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Đại diện rời đi; căn xưởng trở lại yên tĩnh, Gia Hân đứng quay lưng bên cửa sổ.

Shot 2 (7s · Trung cảnh): Lục Thiên bước tới đặt bản hợp đồng hôn nhân cùng giấy xóa nợ lên bệ cửa sổ.

Shot 3 (6s · Cận cảnh): Dòng chữ ký chuyển nhượng quyền sở hữu xưởng về lại tên Gia Hân đã được ký sẵn từ sáu tháng trước.

Shot 4 (6s · Cận mặt & thoại): **Gia Hân:** "Ngay từ đầu anh đã biết?" — **Lục Thiên:** "Anh chỉ sợ nói thẳng thì em sẽ không chịu nhận sự giúp đỡ."

**[LỰA CHỌN 3]**
* **3A** · Trách nhẹ sự giấu giếm của anh nhưng không giấu nổi sự xúc động → `S04`
* **3B** · Xé bỏ điều khoản "kết hôn giả", đổi thành lời hẹn nghiêm túc → `S04`

### S04 · Nắng chiều trên khung cửa — Trước sân xưởng thiết kế (25s)

**Bối cảnh & neo không gian:** Khoảng sân nhỏ lát gạch trước cửa kính xưởng thiết kế, chậu cây xanh, bàn gỗ ngoài trời và ánh nắng chiều ấm áp.

**Ánh sáng & màu sắc:** Ánh nắng vàng chiều tà dịu ngọt, tạo cảm giác bình yên và khởi đầu mới trọn vẹn.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Cửa kính xưởng mở rộng; Gia Hân và Lục Thiên cùng bước ra khoảng sân đầy nắng.

Shot 2 (6s · Cận cảnh): Bàn tay Lục Thiên tự nhiên nắm lấy tay Gia Hân, không còn khoảng cách của bản hợp đồng cũ.

Shot 3 (6s · Trung cảnh): Gia Hân mỉm cười nhẹ nhõm, ánh mắt sáng rõ nhìn anh.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định trong ánh nắng chiều ấm áp.

### Prompt AI (Anchor + S01–S04) — giữ nguyên bản gốc

**Anchor:** Sunlit small architectural design studio in morning, high ceiling, large wooden drafting table with blueprints and material samples, rolled paper shelves, large glass window overlooking green courtyard, wooden entrance door behind, soft golden morning sunbeams, warm beige-wood-offwhite palette, romantic FMV cinema style, consistent characters: resilient woman in cream linen shirt with rolled blueprints, calm man in rolled-sleeve dark shirt with leather watch, stiff debt agent in grey suit with sealed folder.

**S01:** Wide shot of sunlit design studio with woman arranging blueprints on wooden table as man places warm coffee mug beside her, medium shot of stiff agent entering with sealed folder, close-up of woman's hand covering debt notice nervously.

**S02:** Medium shot of agent raising seizure notice over drafting table as woman steps forward to stop him, close-up of man's hand catching notice from behind, close-up of agent freezing in shock upon recognizing the man.

**S03:** Medium shot by wide wooden window overlooking green courtyard in soft natural light, man placing marriage contract and debt cancellation paper on windowsill, close-up of signature dated six months earlier returning studio ownership.

**S04:** Wide shot outside glass studio doors opening to brick courtyard in warm golden afternoon light, man naturally taking woman's hand without contract distance, medium shot of relieved warm smile, slow cinematic pullback.

### CÁC KẾT CỤC

Bản gốc: "Ending: END_HOP_DONG_TRON_DOI (…) / END_CHU_NO_NGOT_NGAO (…)" — không ghi lựa chọn nào dẫn tới kết nào.

#### END_HOP_DONG_TRON_DOI · ENDING 1 – Hợp Đồng Trọn Đời *(bản gốc chưa ghi loại)*

Từ hôn nhân hợp đồng thành tình yêu thật sự, cùng nhau gây dựng lại xưởng thiết kế.

#### END_CHU_NO_NGOT_NGAO · ENDING 2 – Chủ Nợ Ngọt Ngào *(bản gốc chưa ghi loại)*

Gia Hân quyết định "trả nợ" cả đời bằng cách ở bên Lục Thiên.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Cả 3 lựa chọn hội tụ:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; bản gốc không ghi cảnh riêng cho từng lựa chọn, nên checker sẽ báo lựa chọn "FAKE" (hội tụ, không đặt/đọc cờ).
* **Bản gốc không có cờ.**
* **Hai kết cục chưa ghi điều kiện:** bản gốc không nói lựa chọn nào (1A–3B) dẫn tới `END_HOP_DONG_TRON_DOI` hay `END_CHU_NO_NGOT_NGAO`; sơ đồ để nút kiểm tra xám "bản gốc chưa ghi điều kiện", không tự gán.
* **Chưa ghi loại kết** (True/Bittersweet…); tên kết ở sơ đồ lấy từ mã `END_*`.
* **Lựa chọn không có câu hỏi/tiêu đề** trong bản gốc; thẻ chỉ ghi "LỰA CHỌN n".
* **Bối cảnh:** S01–S02 cùng xưởng, S03 góc cửa sổ, S04 sân; bản gốc không khai mã bối cảnh.
* **Thời lượng:** mỗi cảnh ghi 25s (4 shot 6–7s, vài shot cùng độ dài liền nhau, vd. S01 shot 3–4, S02 shot 2–4); mọi đường ~100s, thấp hơn mốc ≥180s của pipeline game.
* **S04** không có thoại; hai kết cũng không có thoại/lời dẫn.

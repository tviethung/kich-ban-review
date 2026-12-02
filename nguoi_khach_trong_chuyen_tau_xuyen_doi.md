# KỊCH BẢN PHÂN NHÁNH — NGƯỜI KHÁCH TRONG CHUYẾN TÀU XUYÊN ĐỒI

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Người Khách Trong Chuyến Tàu Xuyên….txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · bối cảnh châu Âu, tên Lucas |
| Thể loại · cơ chế | Trinh thám – Bí mật gia tộc – Twist người khai báo · Trên chuyến tàu đêm chạy qua vùng đồi sương mù châu Âu, nhà báo điều tra Lucas gặp gỡ một người phụ nữ tự nhận là người thừa kế đang mang theo cuốn nhật ký tài chính có thể làm sụp đổ một tập đoàn quyền lực. Nhưng khi chuyến tàu dừng lại ở ga nhỏ giữa đêm, Lucas mới nhận ra người nắm giữ bản nhật ký thật sự lại không phải người đang ngồi trước mặt anh. |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Khoang tàu đêm sương mù (S01, S02) · B: Hành lang nối toa & cửa khoang (S03) · C: Sân ga nhỏ trong sương sớm (S04) |
| Nhân vật | Lucas (nhà báo điều tra; áo khoác dạ xám tro, sổ tay/máy ghi âm) · Người tự xưng thừa kế (áo măng tô màu lạc đà/nâu sáng, khăn choàng) · Người giữ nhật ký thật sự (trang phục tối màu giản dị, mũ/khăn gọn gàng) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_MANH_MOI_THAT` · `END_VAN_CO_MOI` (bản gốc chưa ghi loại và điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Khoang tàu đêm · người phụ nữ đặt cuốn sổ bìa da lên bàn · Cuốn sổ này có thể phơi bày tất cả"] --> C1{"LỰA CHỌN 1"}
    C1 -->|"1A · Kiểm tra kỹ nội dung cuốn sổ ngay tại bàn"| S2
    C1 -->|"1B · Quan sát phản ứng khi nhắc kẻ theo dõi trên tàu"| S2
    S2["S02 · A: Trang sổ bị xé, không khớp mốc thời gian · Đây không phải bản gốc · người giữ nhật ký thật đứng dậy"] --> C2{"LỰA CHỌN 2"}
    C2 -->|"2A · Quay lại hàng ghế sau tìm người giữ bản gốc"| S3
    C2 -->|"2B · Giữ bình tĩnh, hỏi ai nắm bản thật"| S3
    S3["S03 · B: Hành lang nối toa · người giữ bản gốc lộ diện · Anh mới là người tôi cần gặp"] --> C3{"LỰA CHỌN 3"}
    C3 -->|"3A · Nhận bản gốc, bắt tay công bố sự thật"| S4
    C3 -->|"3B · Giữ thế độc lập, xác minh lại thông tin"| S4
    S4["S04 · C: Sân ga nhỏ trong sương sớm · tàu dừng hẳn · Lucas mang theo manh mối thật"] --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"chưa ghi điều kiện"| E_A(["ENDING 1 · Manh Mối Thật"])
    K -->|"chưa ghi điều kiện"| E_B(["ENDING 2 · Ván Cờ Mới"])
    style K fill:#eeeeee,stroke:#888888
```

---

### Tuyến nhân vật
* **Lucas:** áo khoác dạ xám tro, sổ tay/máy ghi âm, ánh mắt sắc bén và thận trọng.
* **Người tự xưng thừa kế:** áo măng tô màu lạc đà/nâu sáng, khăn choàng, vẻ ngoài gấp gáp và đầy lo âu.
* **Người giữ nhật ký thật sự:** trang phục tối màu giản dị, mũ/khăn gọn gàng, phong thái điềm nhiên quan sát từ xa.

**Twist cốt lõi:** Người phụ nữ tự xưng là người thừa kế chỉ là "mồi nhử" được cử lên tàu để đánh lạc hướng kẻ truy đuổi — còn bản nhật ký gốc lại nằm trong tay người nhân viên phục vụ/hành khách lặng lẽ ngồi ở hàng ghế sau từ đầu chuyến đi.

---

### S01 · Khoang tàu đêm sương mù — Đoạn đồi vắng (25s)
**Bối cảnh & neo không gian:** Khoang tàu cổ điển châu Âu với ghế bọc nhung tối màu, bàn nhỏ giữa hai ghế có tách trà và cuốn sổ bìa da, cửa kính lớn nhìn ra đồi sương mù và cửa khoang ở phía sau.

**Ánh sáng & màu sắc:** Đèn vách vàng ấm nhẹ hòa với ánh sương mù xanh xám ngoài cửa kính; tông nâu nhung – vàng ấm – xám sương tạo cảm giác bí ẩn, khép kín.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Khoang tàu yên tĩnh khi chạy qua vùng đồi mờ sương; Lucas ngồi đối diện người phụ nữ bên chiếc bàn nhỏ.

Shot 2 (7s · Trung cảnh): Người phụ nữ đặt cuốn sổ bìa da lên bàn, giọng gấp gáp kể về âm mưu đứng sau tập đoàn.

Shot 3 (6s · Cận cảnh): Cuốn sổ bìa da đặt trên bàn nhỏ; ánh mắt Lucas quan sát kỹ từng chi tiết trên bìa sổ và tay người đối diện.

Shot 4 (6s · Cận mặt & thoại): **Người phụ nữ:** "Cuốn sổ này có thể phơi bày tất cả." — Lucas khẽ nheo mắt: "Nếu vậy, tại sao cô lại mang nó đi một mình trên chuyến tàu này?"

**[LỰA CHỌN 1]**
* **1A** · Kiểm tra kỹ nội dung bên trong cuốn sổ ngay tại bàn → `S02`
* **1B** · Quan sát phản ứng của cô ấy khi nhắc tới kẻ đang theo dõi trên tàu → `S02`

### S02 · Điểm bất thường trên trang giấy — Vẫn tại khoang tàu (25s)
**Bối cảnh & neo không gian:** Giữ nguyên ghế nhung tối màu, bàn nhỏ có tách trà/cuốn sổ và cửa kính sương mù bên hông.

**Ánh sáng & màu sắc:** Ánh đèn vách ấm rọi rõ sự thay đổi biểu cảm của hai nhân vật khi điểm mâu thuẫn lộ ra.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Lucas lật mở các trang sổ, nhận ra nhiều trang bị xé rời hoặc chỉ là bản ghi chép rời rạc không khớp mốc thời gian.

Shot 2 (6s · Cận cảnh): Gương mặt người phụ nữ thoáng bối rối khi bị Lucas chỉ thẳng điểm không khớp.

Shot 3 (6s · Trung cảnh): Qua ô kính/hành lang khoang tàu, người giữ nhật ký thật sự khẽ chuyển động ở hàng ghế sau rồi đứng dậy.

Shot 4 (6s · Cận mặt & thoại): **Lucas:** "Đây không phải bản gốc." — **Người phụ nữ:** "Vì bản gốc chưa bao giờ nằm trong tay tôi."

**[LỰA CHỌN 2]**
* **2A** · Lập tức quay lại hàng ghế sau để tìm người giữ bản gốc → `S03`
* **2B** · Giữ bình tĩnh, hỏi người phụ nữ ai là người nắm bản thật → `S03`

### S03 · TWIST NGƯỜI GIỮ BẢN GỐC — Hành lang nối toa & cửa khoang (25s)
**Bối cảnh & neo không gian:** Hành lang hẹp nối giữa các khoang tàu có cửa kính nhỏ, đèn hành lang vàng nhạt chiếu dọc lối đi và ánh đèn ga nhỏ hiện ra ở phía xa.

**Ánh sáng & màu sắc:** Ánh đèn vàng nhạt hành lang tương phản với sắc sương đêm lạnh lẽo qua cửa kính, đẩy nhịp chuyện sang cao trào.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Lucas bước ra hành lang khoang tàu, đối diện với người giữ nhật ký thật sự đang đứng điềm nhiên.

Shot 2 (7s · Cận cảnh): Tập tài liệu/nhật ký gốc có chữ ký và dấu mốc đầy đủ được đưa ra trong tầm mắt Lucas.

Shot 3 (6s · Toàn cảnh): Tàu bắt đầu giảm tốc khi tiến gần sân ga nhỏ giữa đồi sương.

Shot 4 (6s · Cận mặt & thoại): **Người giữ bản gốc:** "Cô ấy chỉ là người thu hút sự chú ý. Anh mới là người tôi cần gặp." — Lucas sững lại một nhịp rồi mỉm cười thận trọng.

**[LỰA CHỌN 3]**
* **3A** · Nhận bản gốc và bắt tay cùng người giữ bí mật để công bố sự thật → `S04`
* **3B** · Giữ thế độc lập, xác minh lại toàn bộ thông tin trước khi quyết định → `S04`

### S04 · Sân ga nhỏ trong sương sớm — Khi tàu dừng hẳn (25s)
**Bối cảnh & neo không gian:** Sân ga nhỏ lát đá với mái che cổ điển, ánh đèn ga sáng dịu và đoàn tàu dừng lại bên cạnh trong màn sương sớm.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xám nhạt – vàng dịu hòa với đèn sân ga, khép lại chuyến đi đêm đầy bí ẩn.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Tàu dừng hẳn bên sân ga nhỏ; Lucas bước xuống bậc thang mang theo manh mối thật sự.

Shot 2 (6s · Trung cảnh): Người giữ bản gốc đứng gần mái che sân ga, thần thái bình thản khép lại màn đánh lạc hướng.

Shot 3 (6s · Cận cảnh): Ánh mắt sắc bén của Lucas nhìn về phía trước, sẵn sàng cho cuộc điều tra tiếp theo.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định trên sân ga yên tĩnh lúc rạng sáng.

→ `END_MANH_MOI_THAT` / `END_VAN_CO_MOI` (bản gốc chưa ghi điều kiện).

---

### CÁC KẾT CỤC

#### END_MANH_MOI_THAT · ENDING 1 – Manh Mối Thật *(bản gốc chưa ghi loại)*
Lucas có được bản nhật ký gốc và mở ra bước ngoặt lớn cho vụ điều tra.

#### END_VAN_CO_MOI · ENDING 2 – Ván Cờ Mới *(bản gốc chưa ghi loại)*
Bí mật trên chuyến tàu khép lại nhưng danh tính kẻ đứng sau khiến cuộc chơi trở nên khó lường hơn.

**Prompt AI (Anchor + S01–S04)** *(giữ nguyên từ bản gốc)*

**Anchor:** Vintage European train compartment and misty hill station at night into dawn, dark velvet seats, small side table with teacup and leather notebook, large window overlooking misty hills, narrow train corridor, warm cabin wall lamps against cool misty slate-blue outside, dark velvet-warm amber-mist grey palette, European detective mystery FMV style, consistent characters: observant investigator in charcoal wool coat with notepad, anxious woman in camel trench coat with scarf, calm true keeper in understated dark attire.

**S01:** Wide shot of quiet train compartment crossing misty hills at night with investigator and woman opposite by small table, medium shot of woman placing leather notebook on table urgently, close-up of leather notebook and investigator's sharp gaze.

**S02:** Medium shot of investigator flipping notebook pages and spotting missing/mismatched entries, close-up of woman's brief fluster, medium shot along compartment showing true keeper stirring in back row.

**S03:** Medium shot in narrow train corridor as investigator meets calm true keeper, close-up of authentic journal/documents revealed in warm corridor light, wide shot of train slowing near small station.

**S04:** Wide shot on small stone train station platform at dawn as train stops beside vintage canopy, medium shot of true keeper standing calmly, close-up of investigator's focused eyes in pale morning light, slow wide hold.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê, không nói lựa chọn nào dẫn tới kết nào → vẽ hình thoi xám "Kiểm tra: bản gốc chưa ghi điều kiện", không tự gán.
* **Cả ba lựa chọn đều hội tụ:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; không có cờ nên mọi lựa chọn chỉ mang tính trang trí (checker báo FAKE/hội tụ).
* **S04 không có lựa chọn;** 3A/3B có vẻ liên quan hai kết (nhận bản gốc ↔ `END_MANH_MOI_THAT`, độc lập xác minh ↔ `END_VAN_CO_MOI`) nhưng bản gốc không ghi.
* **Tên hiển thị của kết cục** (Manh Mối Thật, Ván Cờ Mới) suy từ mã `END_*` — "VAN_CO_MOI" có thể hiểu khác; bản gốc không ghi loại.
* **Mâu thuẫn nhỏ:** tóm tắt nói tàu "dừng lại ở ga nhỏ giữa đêm", S04 lại là bình minh/sương sớm.
* **Chi tiết chưa trả:** kẻ đang theo dõi trên tàu (1B) chưa xuất hiện; "tập đoàn quyền lực" chưa có tên; người giữ bản gốc chưa có tên/động cơ; Lucas trong 2A "quay lại hàng ghế sau" trong khi S03 diễn ra ở hành lang.
* **Tạo hình:** phần Prompt AI nằm trong bản gốc, đưa vào cuối mục kết cục để giữ 1:1.

# KỊCH BẢN PHÂN NHÁNH — BẢN GIAO KÈO DƯỚI ÁNH ĐÈN CHÙM

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Bản Giao Kèo Dưới Ánh Đèn Chùm (Quý.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | Quý tộc châu Âu (theo tiêu đề bản gốc) · (bản gốc chưa ghi thành phố, tiền tệ) |
| Thể loại · cơ chế | Quý tộc châu Âu · Hôn nhân lợi ích · Twist người đứng sau. Elena đồng ý làm hôn thê danh nghĩa của tử tước Adrian để cứu xưởng chế tác đồng hồ/trang sức cổ của gia đình khỏi bị thâu tóm; đêm dạ tiệc đính hôn hé lộ Adrian chủ động gánh món nợ để tiếp cận chiếc hộp cơ khí gia truyền mà chỉ tay thợ của Elena mới mở được |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng tiệc lớn của dinh thự (đèn chùm pha lê, bàn tiệc dài, cửa đôi gỗ) · B: Căn phòng cơ khí kín cửa (bàn gỗ lớn, đèn bàn đồng) · C: Ban công đá nhìn ra khu vườn đêm · D: Bậc thềm đá trước sảnh lớn dinh thự (buổi sáng) |
| Nhân vật | `elena` Elena (hôn thê danh nghĩa, thợ chế tác; váy dạ hội nhung xanh đậm/kem, vòng cổ mảnh) · `adrian` Adrian (tử tước trẻ, lạnh lùng; vest dạ/tweed tối màu, khuy măng sét kim loại) · `nu_khach_quy_toc` Nữ khách quý tộc/Người dò xét (đầm lụa sáng màu, trang sức nổi bật) · (ID do bản chuyển đặt, bản gốc chưa ghi) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_LIEN_MINH_CHAN_THANH` (bản gốc chưa ghi loại/điều kiện) · `END_BI_MAT_MO_CUA` (bản gốc chưa ghi loại/điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Phòng tiệc đính hôn · khách mỉa mai món nợ xưởng · hộp cơ khí"] --> C1{"LỰA CHỌN 1: sau S01"}
    C1 -->|"1A · Nhờ Adrian đưa rời đám đông nói chuyện riêng"| S2["S02 · B: Phòng cơ khí kín cửa · Elena mở hộp · Adrian biết hộp từ trước món nợ"]
    C1 -->|"1B · Tự đáp trả sắc sảo trước khách mời"| S2
    S2 --> C2{"LỰA CHỌN 2: sau S02"}
    C2 -->|"2A · Yêu cầu Adrian nói rõ mục đích thật sau chiếc hộp"| S3["S03 · C: Ban công đá · nợ đã được xóa từ đầu · Tôi chỉ cần một lý do để giữ cô ở lại"]
    C2 -->|"2B · Tiếp tục mở lớp cơ khí tiếp theo"| S3
    S3 --> C3{"LỰA CHỌN 3: sau S03"}
    C3 -->|"3A · Hợp tác thẳng thắn, mở khóa bí mật còn lại"| S4["S04 · D: Bậc thềm dinh thự buổi sáng · Elena và Adrian cùng bước ra"]
    C3 -->|"3B · Giữ khoảng cách, đặt điều kiện rõ ràng"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"bản gốc chưa ghi"| E1(["ENDING 1 · Liên Minh Chân Thành"])
    K -->|"bản gốc chưa ghi"| E2(["ENDING 2 · Bí Mật Mở Cửa"])
    style K fill:#ddd,stroke:#888,color:#333
```

---

### Tuyến nhân vật

Mở đầu / Tóm tắt: Để cứu xưởng chế tác đồng hồ/trang sức cổ của gia đình khỏi nguy cơ bị thâu tóm, Elena đồng ý làm hôn thê danh nghĩa cho Adrian — một tử tước trẻ nổi tiếng lạnh lùng và thờ ơ với mọi cuộc liên minh hôn nhân. Ai cũng nghĩ Adrian chỉ cần một cái tên sạch sẽ để xoa dịu hội đồng quý tộc, nhưng đêm dạ tiệc đính hôn lại hé lộ chính Elena mới là người nắm giữ chìa khóa của khoản quỹ mà Adrian đã tìm kiếm suốt ba năm.

Twist cốt lõi: Adrian không hề ép Elena vì món nợ của xưởng chế tác — anh chủ động đứng ra gánh khoản nợ đó để có lý do hợp pháp đưa Elena vào phủ, nhằm tiếp cận chiếc hộp cơ khí gia truyền mà chỉ bàn tay thợ chế tác của cô mới mở được.

Nhân vật & tạo hình: Elena (váy dạ hội nhung xanh đậm/kem sang trọng, vòng cổ mảnh tinh tế, ánh mắt điềm tĩnh nhưng kiên định), Adrian (vest dạ/tweed tối màu cắt may sắc sảo, khuy măng sét kim loại, thần thái trầm tĩnh đầy kiểm soát), Nữ khách quý tộc/Người dò xét (đầm lụa sáng màu, trang sức nổi bật, thái độ tò mò pha mỉa mai).

### S01 · Phòng tiệc lớn của dinh thự — Đêm dạ tiệc đính hôn (25s)

**Bối cảnh & neo không gian:** Phòng tiệc cổ điển trần cao với đèn chùm pha lê sáng ấm, bàn tiệc dài có ly thủy tinh và hộp quà/hộp cơ khí nhỏ đặt cạnh rìa bàn, cửa đôi gỗ lớn dẫn ra hành lang ở phía sau.

**Ánh sáng & màu sắc:** Ánh đèn chùm vàng ấm sang trọng hòa với ánh sáng dịu từ dãy nến tường; tông xanh đậm – vàng ấm – kem ngà tạo cảm giác quý tộc, trang trọng nhưng ngầm chứa toan tính.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng tiệc sang trọng đông khách mời; Adrian đứng cạnh Elena giữa không gian sáng đèn, ánh mắt quét qua đám đông.

**Shot 2 (7s · Trung cảnh):** Nữ khách quý tộc bước tới mỉa mai về nguồn gốc của Elena và món nợ của xưởng gia đình; Adrian lập tức bước lên chắn nửa bước, giọng điềm đạm chặn đứng lời châm chọc.

**Shot 3 (6s · Cận cảnh):** Chiếc hộp cơ khí nhỏ bằng đồng/thép mờ đặt trên bàn tiệc, ngón tay Elena khẽ chạm vào chốt khóa.

**Shot 4 (6s · Cận mặt & thoại):** Nữ khách: "Một cuộc hôn nhân chỉ vì cứu một xưởng nhỏ sao?" — Elena khẽ ngẩng đầu: "Ít nhất, nó có giá trị hơn những lời đồn."

**[LỰA CHỌN 1: sau S01]**
* **1A** · Nhờ Adrian đưa mình rời khỏi đám đông để nói chuyện riêng → `S02`
* **1B** · Giữ vững bình tĩnh, tự mình đáp trả sắc sảo trước mặt khách mời → `S02`

### S02 · Căn phòng cơ khí kín cửa — Vẫn trong khu cánh đông dinh thự (25s)

**Bối cảnh & neo không gian:** Căn phòng làm việc/phòng cơ khí riêng với bàn gỗ lớn, đèn bàn đồng ánh vàng, các chi tiết bánh răng/đồng hồ đặt trên bàn và cửa gỗ đóng kín phía sau.

**Ánh sáng & màu sắc:** Đèn bàn đồng rọi tập trung xuống mặt bàn gỗ, phần còn lại của căn phòng chìm trong sắc nâu tối trầm ấm, đẩy cao sự tập trung và bí mật.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Adrian đóng chốt cửa lại, bước tới bàn gỗ đặt chiếc hộp cơ khí lớn trước mặt Elena.

**Shot 2 (6s · Cận cảnh):** Bàn tay Elena xoay nhẹ núm khóa trên hộp cơ khí; tiếng lách cách nhỏ vang lên khi lớp vỏ đầu tiên hé mở.

**Shot 3 (6s · Trung cảnh):** Adrian đứng khoanh tay/tựa mép bàn, ánh mắt chăm chú dõi theo từng thao tác của Elena.

**Shot 4 (6s · Cận mặt & thoại):** Elena: "Anh biết chiếc hộp này từ bao giờ?" — Adrian: "Từ trước khi món nợ của xưởng cô được nhắc tới."

**[LỰA CHỌN 2: sau S02]**
* **2A** · Yêu cầu Adrian nói rõ mục đích thật sự phía sau chiếc hộp → `S03`
* **2B** · Tiếp tục mở lớp cơ khí tiếp theo để xem bên trong giấu gì → `S03`

### S03 · TWIST SỰ THẬT SAU BẢN GIAO KÈO — Ban công đá nhìn ra khu vườn đêm (25s)

**Bối cảnh & neo không gian:** Ban công đá kiểu châu Âu với lan can chạm khắc nhìn xuống khu vườn tối có đèn dẫn lối, khung cửa kính lớn mở ra phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm từ cửa phòng hắt ra lan can đá hòa với ánh xanh xám của đêm vườn, tạo khoảng lặng rõ nét sau bí mật vừa lộ.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Elena bước ra ban công hít thở; Adrian đi theo đứng bên cạnh, giữ khoảng cách chừng mực.

**Shot 2 (7s · Cận cảnh):** Gương mặt Elena thoáng ngỡ ngàng khi nhận ra khoản nợ năm xưa thực chất đã được Adrian âm thầm hóa giải ngay từ đầu.

**Shot 3 (6s · Cận vật thể):** Tờ giấy xác nhận xóa nợ/hợp đồng bảo vệ xưởng nằm gọn trên tay Elena dưới ánh đèn ban công.

**Shot 4 (6s · Cận mặt & thoại):** Adrian: "Tôi không mua xưởng của cô. Tôi chỉ cần một lý do để giữ cô ở lại." — Elena nhìn anh lặng đi một nhịp.

**[LỰA CHỌN 3: sau S03]**
* **3A** · Chấp nhận hợp tác thẳng thắn với Adrian để mở khóa bí mật còn lại → `S04`
* **3B** · Giữ khoảng cách dứt khoát, đặt điều kiện rõ ràng cho mối quan hệ → `S04`

### S04 · Nắng sớm trên bậc thềm dinh thự — Buổi sáng hôm sau (25s)

**Bối cảnh & neo không gian:** Bậc thềm đá trước sảnh lớn dinh thự nhìn ra con đường lát sỏi và khu vườn buổi sớm, cửa kính lớn mở rộng đón nắng.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt trong trẻo xóa đi sắc trầm nặng của đêm dạ tiệc, mang lại cảm giác sáng tỏ và khởi đầu mới.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh nắng ban mai rọi xuống bậc thềm đá; Elena và Adrian cùng bước ra từ sảnh lớn.

**Shot 2 (6s · Trung cảnh):** Cả hai dừng lại bên bậc thềm, không còn sự gượng gạo của cuộc gặp gỡ ban đầu.

**Shot 3 (6s · Cận cảnh):** Ánh mắt Elena điềm tĩnh, tự tin khi cùng Adrian nhìn về phía khu vườn sáng nắng.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong ánh sáng buổi sớm.

### CÁC KẾT CỤC

#### END_LIEN_MINH_CHAN_THANH · ENDING 1 – Liên Minh Chân Thành *(bản gốc chưa ghi loại)*

Cuộc hôn nhân danh nghĩa chuyển sang sự thấu hiểu và đồng hành thật sự · điều kiện: bản gốc chưa ghi · chơi lại: bản gốc chưa ghi

#### END_BI_MAT_MO_CUA · ENDING 2 – Bí Mật Mở Cửa *(bản gốc chưa ghi loại)*

Bí mật của chiếc hộp được hé mở, kéo cả hai vào một hành trình lớn hơn · điều kiện: bản gốc chưa ghi · chơi lại: bản gốc chưa ghi

### Prompt AI (nguyên văn bản gốc)

Prompt AI (Anchor + S01–S04):

Anchor: Grand European aristocratic estate interior and stone balcony, warm crystal chandelier, carved wood double doors, watchmaker/jewelry workshop table with brass lamp and mechanical box, stone balcony overlooking night garden, warm amber chandelier mixed with cool night-blue and soft morning sun, deep navy-warm gold-cream palette, European noble drama FMV style, consistent characters: poised woman in deep navy velvet evening gown with delicate necklace, composed young viscount in dark tailored wool coat with metal cufflinks, gossipy noblewoman in light silk dress.

S01: Wide shot of grand chandelier-lit estate ballroom during engagement party with woman and viscount standing amid guests, medium shot of noblewoman making snide remark as viscount steps half-pace forward calmly, close-up of small mechanical box on banquet table.

S02: Medium shot inside private wood-paneled mechanical room as viscount latches door and sets mechanical box on desk, close-up of woman's fingers turning lock dial as outer casing clicks open, medium shot of viscount watching attentively.

S03: Medium shot on carved stone balcony overlooking dark garden at night with warm light spilling from glass doors, close-up of woman realizing debt was settled early by viscount, close-up of debt-release paper held in light.

S04: Wide shot on stone estate steps in soft golden morning sunlight opening to garden path, medium shot of woman and viscount standing together comfortably, close-up of calm confident gaze in morning light, slow pullback.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Cả 3 lựa chọn đều hội tụ:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; bản gốc không có cảnh con, không có cờ, và S02–S04 viết giống nhau dù chọn gì (S03 vẫn "nhận ra khoản nợ đã được hóa giải" dù chọn 2A hay 2B).
* **Hai kết không có điều kiện:** bản gốc chỉ liệt kê `END_LIEN_MINH_CHAN_THANH` và `END_BI_MAT_MO_CUA` sau `S04`, không nói lựa chọn nào dẫn tới kết nào, không ghi loại kết, không ghi điểm chơi lại → sơ đồ dùng ô "Kiểm tra: bản gốc chưa ghi điều kiện", chưa suy đoán (chỉ có gợi ý ngầm: 3A "hợp tác" ↔ kết 1, nhưng bản gốc không nối).
* **`S04` không có lựa chọn, không có thoại**, và 4 shot chỉ tả ánh sáng; nội dung hai kết chỉ có một dòng mô tả mỗi kết.
* **Mâu thuẫn kích thước hộp:** `S01` shot 3 "chiếc hộp cơ khí nhỏ" trên bàn tiệc, `S02` shot 1 "chiếc hộp cơ khí lớn" — chưa rõ cùng một hộp hay hai hộp.
* **Chi tiết gài chưa trả:** "khoản quỹ mà Adrian tìm suốt ba năm" (phần Mở đầu) không xuất hiện trong cảnh nào; hộp mở lớp đầu ở `S02` nhưng bên trong có gì không được nói; "bí mật còn lại" (3A) và kết `END_BI_MAT_MO_CUA` không có cảnh tương ứng.
* **Thời lượng:** mọi đường chỉ 4 cảnh × 25s ≈ 100s (không tính kết) — thấp hơn gợi ý đường ngắn nhất ≥ 180s / trung vị ~5 phút.
* **Khung hình:** bản gốc ghi shot/góc máy/thời lượng từng shot và một khối "Prompt AI" — Mức 1 không có phần này; giữ nguyên để không sửa chữ của tác giả.
* **Quy ước đặt ID:** `elena`, `adrian`, `nu_khach_quy_toc` do bản chuyển đặt; tên kết trong sơ đồ (Liên Minh Chân Thành, Bí Mật Mở Cửa) lấy từ ID gốc `END_LIEN_MINH_CHAN_THANH`, `END_BI_MAT_MO_CUA`.
* **Bốn bối cảnh chính (A–D)** vì mỗi cảnh một địa điểm riêng; thoại mỗi shot ngắn, chưa kiểm tốc độ.

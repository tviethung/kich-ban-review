# KỊCH BẢN PHÂN NHÁNH — TIN NHẮN CUỐI NGÀY Ở HÀNH LANG LỚP HỌC

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Tin Nhắn Cuối Ngày Ở Hành Lang Lớp.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Thanh xuân vườn trường – Rung động giấu kín & hiểu lầm tuổi trẻ – Twist người đứng sau · Trước kỳ thi cuối kỳ và lễ hội trường, lớp trưởng nghiêm khắc Minh Khôi bất ngờ bị đồn thổi là người đã làm rách bản đề cương chung của cả nhóm, khiến cô bạn cùng bàn hay cãi nhau với anh — Hạ Vy — hiểu lầm anh cố tình chơi xấu. Trong căn phòng học vắng lặng sau giờ tan trường, cả hai bị khóa lại cùng nhau khi cơn mưa rào bất chợt đổ xuống |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng học cuối hành lang (dãy bàn ghế gỗ, bảng đen phía trước, cửa sổ lớn nhìn ra sân trường dưới mưa rào, cửa gỗ ra hành lang phía sau) · B: Hành lang lớp học sau cơn mưa (lan can, ánh đèn hành lang bật sáng khi trời sập tối; S04 khoảng sân/hành lang nhìn ra bầu trời chiều tà) |
| Nhân vật | `ha_vy` Hạ Vy (đồng phục sơ mi trắng – chân váy/quần tối màu, dây buộc tóc/ba lô học sinh, biểu cảm thẳng thắn, dễ bộc lộ cảm xúc) · `minh_khoi` Minh Khôi (lớp trưởng; sơ mi trắng cài cúc gọn gàng, áo khoác mỏng/cardigan tối màu, ít nói nhưng ánh mắt luôn âm thầm quan tâm Hạ Vy) · Bạn cùng lớp/Người gây hiểu lầm (xuất hiện tạo nút thắt) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_RUNG_DONG_TUOI_TRE` (bản gốc chưa ghi điều kiện) · `END_CHIEC_DE_CUONG_MOI` (bản gốc chưa ghi điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Phòng học chiều mưa · Hạ Vy hỏi thẳng Minh Khôi về lời đồn đề cương rách"] --> C1{"LỰA CHỌN 1"}
    C1 -->|"1A · Giữ thái độ dỗi hờn, không nghe giải thích"| S2["S02 · A · Cãi vã nhỏ · Minh Khôi đặt xấp vở chép tay: Tớ viết lại từ đêm qua"]
    C1 -->|"1B · Hỏi sao đề cương nằm ở ngăn bàn Minh Khôi"| S2
    C1 -->|"1C · Nhắc chuyện Minh Khôi hay lảng tránh"| S2
    S2 --> C2{"LỰA CHỌN 2"}
    C2 -->|"2A · Lật xem từng trang vở, cảm động nhưng cứng miệng"| S3["S03 · B · TWIST bí mật được lật mở · Hạ Vy xin lỗi, hai người bước dọc hành lang"]
    C2 -->|"2B · Hỏi Minh Khôi ai đứng sau chuyện này"| S3
    C2 -->|"2C · Đẩy xấp vở lại, trêu để bớt căng thẳng"| S3
    S3 --> C3{"LỰA CHỌN 3"}
    C3 -->|"3A · Mỉm cười rủ cùng đi ăn/ôn bài sau giờ học"| S4["S04 · B · Ánh chiều tà trên sân trường sau mưa · Hạ Vy và Minh Khôi bước ra hành lang"]
    C3 -->|"3B · Cầm xấp vở, hẹn cùng chuẩn bị cho kỳ thi"| S4
    C3 -->|"3C · Trêu Minh Khôi thức trắng đêm vì ai đó"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"bản gốc chưa ghi điều kiện"| E_RD(["ENDING 1 · Rung Động Tuổi Trẻ"])
    K -->|"bản gốc chưa ghi điều kiện"| E_DC(["ENDING 2 · Chiếc Đề Cương Mới"])
    style K fill:#ddd,stroke:#888,color:#333
```

---

### Tuyến nhân vật
**Nhân vật & tạo hình:** Hạ Vy (đồng phục sơ mi trắng – chân váy/quần tối màu, dây buộc tóc/ba lô học sinh, biểu cảm thẳng thắn, dễ bộc lộ cảm xúc), Minh Khôi (sơ mi trắng cài cúc gọn gàng, áo khoác mỏng/cardigan tối màu, vẻ ngoài ít nói nhưng ánh mắt luôn âm thầm quan tâm Hạ Vy), Bạn cùng lớp/Người gây hiểu lầm (xuất hiện tạo nút thắt).

**Mở đầu / Tóm tắt:** Trước kỳ thi cuối kỳ và lễ hội trường, lớp trưởng nghiêm khắc — Minh Khôi — bất ngờ bị đồn thổi là người đã làm rách bản đề cương chung của cả nhóm, khiến cô bạn cùng bàn hay cãi nhau với anh — Hạ Vy — hiểu lầm anh cố tình chơi xấu. Trong căn phòng học vắng lặng sau giờ tan trường, cả hai bị khóa lại cùng nhau khi cơn mưa rào bất chợt đổ xuống.

**Twist cốt lõi:** Không phải Minh Khôi làm rách bản đề cương — chính cậu bạn thân luôn tỏ ra thân thiện với Hạ Vy mới là người làm hỏng nó để đổ tội cho Minh Khôi, còn Minh Khôi đã thức trắng đêm viết lại toàn bộ bản đề cương mới kèm ghi chú riêng cho Hạ Vy.

### S01 · Phòng học cuối hành lang — Chiều mưa bất chợt (25s)
**Bối cảnh & neo không gian:** Phòng học có dãy bàn ghế gỗ, bảng đen ở phía trước, cửa sổ lớn nhìn ra sân trường dưới mưa rào và cửa gỗ ra hành lang ở phía sau.

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa xám xanh hắt qua cửa sổ hòa với đèn lớp học vàng nhạt; tông trắng áo sơ mi – xanh mưa – nâu gỗ tạo cảm giác thanh xuân trong trẻo nhưng pha chút chông chênh.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Cơn mưa chiều đổ xuống sân trường; Hạ Vy ngồi ở bàn cuối dọn sách vở, Minh Khôi đứng cạnh bảng đen thu dọn phấn và tài liệu.

**Shot 2 (7s · Trung cảnh):** Hạ Vy đặt tập đề cương bị rách lên bàn, giọng bực bội hỏi thẳng Minh Khôi về lời đồn trong lớp.

**Shot 3 (6s · Cận cảnh):** Tờ đề cương bị rách một góc nằm trên mặt bàn gỗ; ngón tay Hạ Vy gõ nhẹ đầy ấm ức.

**Shot 4 (6s · Cận mặt & thoại):**

**HẠ VY:** "Cậu lúc nào cũng tỏ ra công bằng, vậy mà lại làm thế với đề cương của cả nhóm sao?"

**MINH KHÔI:** "Tớ chưa từng làm rách nó. Cậu không tin tớ đến vậy à, Hạ Vy?"

**[LỰA CHỌN 1]**
* **1A** · Giữ thái độ dỗi hờn, không chịu nghe Minh Khôi giải thích
* **1B** · Hỏi thẳng tại sao bản đề cương lại nằm ở ngăn bàn của Minh Khôi
* **1C** · Nhắc tới chuyện Minh Khôi hay lảng tránh mỗi khi mình hỏi chuyện riêng

→ `S02`.

### S02 · Cãi vã nhỏ & sự lúng túng tuổi trẻ — Vẫn tại phòng học (25s)
**Bối cảnh & neo không gian:** Giữ nguyên dãy bàn gỗ, bảng đen phía trước, cửa sổ mưa rào và cửa gỗ phía sau.

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa dịu đi, đèn lớp học rọi rõ nét mặt ngại ngùng lẫn giận dỗi của hai người trẻ.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Minh Khôi bước tới bàn của Hạ Vy, đặt xuống một xấp vở chép tay dày dặn, nét chữ ngay ngắn từng trang.

**Shot 2 (6s · Cận cảnh):** Trang đầu xấp vở có ghi chú nhỏ đánh dấu những phần Hạ Vy hay nhầm lẫn khi ôn bài; ánh mắt Hạ Vy khựng lại.

**Shot 3 (6s · Trung cảnh):** Minh Khôi đứng hơi cúi đầu, tai hơi ửng đỏ vì lần đầu nói ra điều mình đã chuẩn bị âm thầm.

**Shot 4 (6s · Cận mặt & thoại):**

**MINH KHÔI:** "Tớ viết lại từ đêm qua... sợ đề cương cũ thiếu ý làm cậu bị điểm kém."

**HẠ VY:** "Vậy còn chuyện trong lớp... rốt cuộc ai là người nói dối?"

**[LỰA CHỌN 2]**
* **2A** · Lật xem từng trang vở chép tay, cảm động nhưng vẫn giả vờ cứng miệng
* **2B** · Hỏi Minh Khôi xem ai đã đứng sau chuyện này
* **2C** · Đẩy nhẹ xấp vở lại phía Minh Khôi, trêu lại cậu ấy để bớt căng thẳng

→ `S03`.

### S03 · TWIST BÍ MẬT ĐƯỢC LẬT MỞ — Hành lang lớp học sau cơn mưa (25s)
**Bối cảnh & neo không gian:** Hành lang dài trước cửa lớp học nhìn ra sân trường ướt mưa, lan can hành lang và ánh đèn hành lang bật sáng khi trời sập tối.

**Ánh sáng & màu sắc:** Ánh đèn hành lang vàng nhạt hòa với sắc xanh mát của sân trường sau mưa, làm bật lên khoảnh khắc gỡ rối chân thành.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Cửa lớp mở ra hành lang; sự thật về người đã vô tình/cố tình làm rách đề cương và đổ tội được làm rõ qua tin nhắn/nhân chứng.

**Shot 2 (7s · Cận cảnh):** Gương mặt Hạ Vy bừng tỉnh vì nhận ra mình đã hiểu lầm Minh Khôi, ánh mắt chuyển sang áy náy xen lẫn bối rối.

**Shot 3 (6s · Cận mặt & thoại):**

**HẠ VY:** "Xin lỗi cậu nhé, Minh Khôi... tớ đã vội kết luận rồi."

**MINH KHÔI:** "Chỉ cần cậu chịu tin tớ một lần, chừng đó đã đủ rồi."

**Shot 4 (6s · Lia máy ngang):** Hai người cùng bước dọc hành lang dưới ánh đèn vàng dịu, khoảng cách không còn gượng gạo.

**[LỰA CHỌN 3]**
* **3A** · Mỉm cười rủ Minh Khôi cùng đi ăn/ôn bài sau giờ học
* **3B** · Cầm xấp vở chép tay, hẹn cậu ấy cùng chuẩn bị cho kỳ thi tới
* **3C** · Trêu nhẹ về chuyện Minh Khôi "thức trắng đêm vì ai đó"

→ `S04`.

### S04 · Ánh chiều tà trên sân trường sau mưa — Cầu thang/sân hành lang (25s)
**Bối cảnh & neo không gian:** Khoảng sân/hành lang nhìn ra bầu trời chiều tà sau mưa có vệt sáng vàng hồng nhẹ, cây xanh ướt mưa và ba lô/sách vở trên tay.

**Ánh sáng & màu sắc:** Ánh nắng chiều tà sau mưa trong trẻo, ấm áp, khép lại một buổi chiều đầy hiểu lầm bằng sự rung động nhẹ nhàng.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Bầu trời chiều sau mưa hửng sáng; Hạ Vy và Minh Khôi bước ra hành lang, không khí nhẹ nhõm và vui tươi hơn.

**Shot 2 (6s · Trung cảnh):** Hạ Vy nghiêng đầu cười nhẹ khi trò chuyện cùng Minh Khôi bên lan can.

**Shot 3 (6s · Cận cảnh):** Ánh mắt rạng rỡ của Hạ Vy và nụ cười hiền hiếm hoi của Minh Khôi.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong ánh chiều tà dịu dàng.

### CÁC KẾT CỤC

#### END_RUNG_DONG_TUOI_TRE · ENDING 1 – Rung Động Tuổi Trẻ *(bản gốc chưa ghi loại)*
Hiểu lầm tan biến, mối quan hệ từ "bạn cùng bàn hay cãi nhau" chuyển sang rung động đầu đời.

#### END_CHIEC_DE_CUONG_MOI · ENDING 2 – Chiếc Đề Cương Mới *(bản gốc chưa ghi loại)*
Cuốn vở chép tay trở thành khởi đầu cho sự gắn kết thân thiết hơn giữa hai người.

---

### Ghi chú lệch chuẩn
* **Lựa chọn 1, 2 và 3 không đổi nhánh:** cả ba nút đều dồn về cảnh kế tiếp (`S02`, `S03`, `S04`), không có cảnh con và không có cờ. Kết chỉ còn hai và bản gốc không nói lựa chọn nào dẫn tới kết nào.
* **Kết cục chưa có điều kiện:** bản gốc liệt kê `END_RUNG_DONG_TUOI_TRE` và `END_CHIEC_DE_CUONG_MOI` nhưng không ghi lựa chọn/cờ nào dẫn tới từng kết nên sơ đồ dùng ô "Kiểm tra: bản gốc chưa ghi điều kiện". Bản gốc cũng chưa ghi loại kết, chưa ghi lời gợi ý chơi lại, kết chưa có cảnh riêng (S04 là cảnh cuối chung).
* **Hai kết cục không loại trừ nhau:** "rung động đầu đời" và "cuốn vở chép tay khởi đầu gắn kết" đều khớp với S04; chưa rõ hai kết khác nhau ở điều gì.
* **Lựa chọn 3 chưa phản ánh trong S04:** 3A (đi ăn/ôn bài), 3B (hẹn chuẩn bị thi), 3C (trêu) cùng dẫn tới một S04 giống nhau.
* **Lựa chọn 1B** ("hỏi sao đề cương nằm ở ngăn bàn Minh Khôi") là một manh mối nhưng S02 không phản hồi câu hỏi đó; S03 Shot 1 cũng chưa nói ai là người làm rách.
* **Chi tiết gài chưa trả:** Bạn cùng lớp/Người gây hiểu lầm có trong danh sách nhân vật, nhưng không có cảnh/thoại, và S03 chỉ ghi "qua tin nhắn/nhân chứng" (chưa nêu là ai, chưa nói rõ là cậu bạn thân của Hạ Vy như phần Twist cốt lõi) · "bị khóa lại cùng nhau" trong phần tóm tắt chưa xuất hiện trong cảnh nào · lễ hội trường, kỳ thi cuối kỳ chỉ nhắc trong tóm tắt · S01 Shot 4 Minh Khôi nói "Tớ chưa từng làm rách nó" trong khi tóm tắt chỉ nói bị đồn thổi.
* **Thời lượng:** mỗi cảnh ghi ~25s, mọi đường 4 cảnh ≈ 100s (gợi ý trung vị 5 phút, ngắn nhất ≥ 3 phút) — chỉ ghi nhận, chưa sửa.
* **Bối cảnh:** S04 ghi "Cầu thang/sân hành lang" nhưng mô tả chỉ có hành lang/lan can; chưa rõ là bối cảnh B (hành lang) hay một bối cảnh thứ ba.

### Prompt AI của bản gốc (Kịch bản 37)
**Anchor:** School classroom and covered corridor beside rain-wet schoolyard from rainy late afternoon to soft post-rain sunset, wooden desks and chairs, chalkboard in front, large windows overlooking rain, warm classroom lights against cool rainy blue-grey and soft sunset glow, crisp white shirt-rain blue-warm wood palette, youthful school romance FMV style, consistent characters: expressive candid schoolgirl in white shirt and dark skirt with backpack, quiet observant class monitor boy in neat white shirt and dark cardigan.

**S01:** Wide shot of classroom during rain shower as girl packs desk and boy cleans chalkboard, medium shot of girl placing torn study sheet on desk confronting boy, close-up of torn corner of study sheet on wooden desk.

**S02:** Medium shot of boy walking to desk setting down thick neat handwritten notebook, close-up of margin note highlighting her weak study spots as she pauses in surprise, warm earnest youth dialogue.

**S03:** Medium shot on covered corridor after rain as truth clears misunderstanding, close-up of girl looking apologetic and touched, gentle lateral pan as they walk side by side under warm corridor lights.

**S04:** Wide shot on corridor overlooking clearing post-rain sunset sky as girl and boy walk out relaxed, medium shot of girl smiling lightly beside boy, close-up of bright youthful expression, slow pullback.

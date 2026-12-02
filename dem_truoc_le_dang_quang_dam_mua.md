# KỊCH BẢN PHÂN NHÁNH — ĐÊM TRƯỚC LỄ ĐĂNG QUANG ĐẪM MƯA

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Đêm Trước Lễ Đăng Quang Đẫm Mưa (Cu.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · cổ trang cung đấu, tên nhân vật tiếng Việt/Hán Việt |
| Thể loại · cơ chế | Cung đấu / Trùng sinh kịch tính – Ép sát thời khắc – Twist người đứng sau · còn một canh giờ trước lễ đăng quang, hoàng hậu trọng sinh Lạc Thanh bị nhiếp chính vương Triệu Hoài bao vây nội điện, ép ký chiếu nhượng quyền binh để đổi mạng người thân đang bị giữ làm con tin; thực ra Lạc Thanh đã bí mật đổi chỗ con tin từ chiều và gài quân mai phục |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Nội điện lúc nửa đêm (bàn chính án, giá nến đồng, cửa gỗ đôi, cửa sổ mưa) · B: Hành lang cột đỏ & cửa điện, đèn lồng (trước giờ đăng quang) · C: Chính điện/bệ cao lúc bình minh |
| Nhân vật | `lac_thanh` Lạc Thanh (hoàng hậu trọng sinh; cổ phục đen – đỏ sẫm thêu chỉ vàng, trâm bạc) · `trieu_hoai` Triệu Hoài (nhiếp chính vương; áo giáp/cổ phục đen trầm, ánh mắt sắc bén) · Cận vệ/Hộ vệ (trang phục tối màu, xuất hiện đúng nhịp cao trào) · (ID do bản chuyển đặt, bản gốc chưa ghi) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_DANG_QUANG_NGHICH_THIEN` (bản gốc chưa ghi loại/điều kiện) · `END_KHUC_KHAI_HOAN_LANH` (bản gốc chưa ghi loại/điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Nội điện nửa đêm · Triệu Hoài ép Lạc Thanh ký chiếu thư"] --> C1{"LỰA CHỌN 1: sau S01"}
    C1 -->|"1A · Giả vờ khuất phục, cầm bút câu giờ"| S2["S02 · A: Áp sát bàn chính án · trâm bạc xoay như hiệu lệnh"]
    C1 -->|"1B · Hất chiếu thư xuống bàn, thách thức"| S2
    C1 -->|"1C · Hỏi về mật khẩu/tín vật của con tin"| S2
    S2 --> C2{"LỰA CHỌN 2: sau S02"}
    C2 -->|"2A · Rút tín vật/chứng cứ đã chuẩn bị sẵn"| S3["S03 · B: Hành lang cột đỏ · cận vệ dẫn người thân ra · cấm vệ quân bao vây"]
    C2 -->|"2B · Bước lùi, ra hiệu cho lực lượng bên ngoài"| S3
    C2 -->|"2C · Đẩy ngược thế cờ, buộc Triệu Hoài lộ đồng phạm"| S3
    S3 --> C3{"LỰA CHỌN 3: sau S03"}
    C3 -->|"3A · Ra lệnh bắt toàn bộ phe cánh Triệu Hoài"| S4["S04 · C: Chính điện lúc bình minh · Triệu Hoài bị áp giải · Lạc Thanh đứng giữa bệ cao"]
    C3 -->|"3B · Thu hồi binh phù/ấn tín từ tay Triệu Hoài"| S4
    C3 -->|"3C · Cho Triệu Hoài cơ hội tự thú trước triều thần"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"bản gốc chưa ghi"| E1(["ENDING 1 · Đăng Quang Nghịch Thiên"])
    K -->|"bản gốc chưa ghi"| E2(["ENDING 2 · Khúc Khải Hoàn Lạnh"])
    style K fill:#ddd,stroke:#888,color:#333
```

---

### Tuyến nhân vật

Mở đầu / Tóm tắt: Chỉ còn một canh giờ trước lễ đăng quang, hoàng hậu trọng sinh — Lạc Thanh — bị vị nhiếp chính vương tưởng chừng trung thành — Triệu Hoài — bao vây nội điện, ép ký chiếu nhượng quyền binh để đổi lấy mạng sống của người thân đang bị giữ làm con tin.

Twist cốt lõi: Người thân của Lạc Thanh chưa từng nằm trong tay Triệu Hoài — chính Lạc Thanh đã bí mật đổi chỗ con tin từ chiều và gài sẵn quân mai phục ngay sau bức rèm nội điện để bẫy ngược Triệu Hoài lộ toàn bộ tội phản nghịch.

Nhân vật & tạo hình: Lạc Thanh (cổ phục đen – đỏ sẫm thêu chỉ vàng, trâm bạc sắc sảo, thần thái lạnh lùng và tính toán), Triệu Hoài (áo giáp/cổ phục đen trầm, ánh mắt sắc bén pha vẻ ép buộc tự tin), Cận vệ/Hộ vệ (trang phục tối màu, xuất hiện đúng nhịp cao trào).

### S01 · Nội điện lúc nửa đêm — Mưa rào quất cửa sổ (25s)

**Bối cảnh & neo không gian:** Gian nội điện gỗ tối màu có bàn chính án đặt chiếu thư và nghiên mực, đèn nến đồng sáng lay động, cửa gỗ đôi khép kín và cửa sổ gỗ hoa văn có mưa hắt bên ngoài.

**Ánh sáng & màu sắc:** Ánh nến vàng cam chập chờn hòa cùng ánh chớp xanh xám ngoài cửa sổ mưa; tông đen – đỏ thẫm – vàng nến tạo cảm giác ngột ngạt, cận kề biến cố.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Cửa gỗ đôi nội điện bật mở dưới ánh nến lay động; Triệu Hoài bước vào cùng hộ vệ, không khí lập tức nặng trĩu.

**Shot 2 (7s · Trung cảnh):** Triệu Hoài đặt chiếu thư và con dấu lên bàn chính án, ép Lạc Thanh đứng sát mép bàn.

**Shot 3 (6s · Cận cảnh):** Đầu ngón tay Lạc Thanh chạm nhẹ lên tờ chiếu thư mà chưa cầm bút, ánh mắt lạnh lẽo nhìn lên.

**Shot 4 (6s · Cận mặt & thoại):**

**Triệu Hoài:** "Trời sắp sáng rồi, Nương nương. Ký đi, nếu không người kia sẽ không sống qua canh giờ này."

**Lạc Thanh:** "Ngài chắc chắn người đang ở trong tay ngài là người ta muốn giữ chứ?"

**[LỰA CHỌN 1: sau S01]**
* **1A** · Giả vờ khuất phục, cầm bút nhưng kéo dài thời gian câu giờ → `S02`
* **1B** · Hất thẳng tờ chiếu thư xuống bàn, thách thức ngược lại Triệu Hoài → `S02`
* **1C** · Đặt câu hỏi đánh trúng điểm yếu về mật khẩu/tín vật của con tin → `S02`

### S02 · Áp sát trên bàn chính án — Vẫn tại nội điện (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn chính án gỗ tối, giá nến đồng, tờ chiếu thư và cửa gỗ đôi phía sau.

**Ánh sáng & màu sắc:** Ánh nến rọi sát hai gương mặt, đẩy tương phản sáng – tối khi cuộc đấu khẩu chạm ngưỡng nguy hiểm.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Triệu Hoài bước tới áp sát bàn, giọng hạ thấp đầy uy hiếp khi thấy Lạc Thanh không hề hoảng loạn.

**Shot 2 (6s · Cận cảnh):** Chiếc trâm bạc trên tay Lạc Thanh khẽ xoay nhẹ trong tầm mắt, như một hiệu lệnh ngầm.

**Shot 3 (6s · Trung cảnh):** Lạc Thanh giữ nhịp thở đều, ánh mắt sắc lẹm khóa chặt vào Triệu Hoài.

**Shot 4 (6s · Cận mặt & thoại):**

**Triệu Hoài:** "Đừng thử thách sự nhẫn nại của ta, Lạc Thanh!"

**Lạc Thanh:** "Kiếp trước ta thua vì tin lời ngài. Đêm nay, ta mời ngài xem ai mới là kẻ rơi vào bẫy."

**[LỰA CHỌN 2: sau S02]**
* **2A** · Rút tín vật/chứng cứ đã chuẩn bị sẵn để bẻ gãy lời đe dọa → `S03`
* **2B** · Chủ động bước lùi tạo khoảng trống, ra hiệu cho lực lượng bên ngoài → `S03`
* **2C** · Đẩy ngược thế cờ, buộc Triệu Hoài tự lộ danh sách đồng phạm → `S03`

### S03 · TWIST BỨC RÈM LẬT MỞ — Hành lang & cửa điện trước giờ đăng quang (25s)

**Bối cảnh & neo không gian:** Lối cửa điện mở ra hành lang cột đỏ dài có đèn lồng treo dọc lối đi, bóng người xuất hiện sau lớp rèm/cửa lớn khi trời hửng sáng.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng đỏ hòa với ánh sáng xanh nhạt của rạng sáng, làm nổi bật cú đảo chiều quyền lực.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Cánh cửa điện mở toang; cận vệ trung thành của Lạc Thanh dẫn người thân an toàn bước ra giữa hành lang, đập tan lời uy hiếp của Triệu Hoài.

**Shot 2 (7s · Cận cảnh):** Gương mặt Triệu Hoài sững sờ khi nhận ra kế hoạch bắt giữ của mình đã bị bẻ gãy từ trước.

**Shot 3 (6s · Toàn cảnh):** Đội cấm vệ quân bao vây lối ra hành lang; Triệu Hoài lùi lại trong thế mất quyền kiểm soát.

**Shot 4 (6s · Cận mặt & thoại):**

**Triệu Hoài:** "Sao có thể... ngươi biết từ lúc nào?!"

**Lạc Thanh:** "Từ khoảnh khắc ngài bước vào nội điện tay không mang theo bằng chứng."

**[LỰA CHỌN 3: sau S03]**
* **3A** · Ra lệnh bắt giữ toàn bộ phe cánh của Triệu Hoài ngay tại hành lang → `S04`
* **3B** · Tự tay thu hồi binh phù/ấn tín từ tay Triệu Hoài → `S04`
* **3C** · Cho Triệu Hoài một cơ hội tự thú trước triều thần để đổi lấy phán quyết → `S04`

### S04 · Ánh sáng bình minh trên bệ điện — Thời khắc đăng quang (25s)

**Bối cảnh & neo không gian:** Không gian chính điện/bệ cao trang nghiêm khi ánh sáng ban mai tràn vào, cột trụ lớn và hàng quan viên/hộ vệ hai bên.

**Ánh sáng & màu sắc:** Ánh sáng bình minh vàng nhạt trong trẻo lan tỏa khắp điện, khép lại đêm mưa bão đầy máu lửa.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh sáng ban mai chiếu rọi lên bệ cao; Lạc Thanh đứng vững vàng giữa chính điện trong sự kính phục của toàn bộ hiện trường.

**Shot 2 (6s · Trung cảnh):** Triệu Hoài bị áp giải rời đi phía sau, chấm dứt tham vọng lật đổ.

**Shot 3 (6s · Cận cảnh):** Ánh mắt Lạc Thanh sắc sảo mà bình thản khi đón nhận ánh sáng đầu ngày.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trên thế nắm trọn giang sơn.

### CÁC KẾT CỤC

#### END_DANG_QUANG_NGHICH_THIEN · ENDING 1 – Đăng Quang Nghịch Thiên *(bản gốc chưa ghi loại)*

Lạc Thanh lật ngược toàn bộ bàn cờ đêm mưa và bước lên ngôi vị tối cao · điều kiện: bản gốc chưa ghi · chơi lại: bản gốc chưa ghi

#### END_KHUC_KHAI_HOAN_LANH · ENDING 2 – Khúc Khải Hoàn Lạnh *(bản gốc chưa ghi loại)*

Phe phản nghịch sụp đổ, Lạc Thanh giữ vững quyền lực bằng sự tính toán lạnh lùng · điều kiện: bản gốc chưa ghi · chơi lại: bản gốc chưa ghi

### Prompt AI (nguyên văn bản gốc)

Prompt AI (Kịch bản 32)

Anchor: Ancient imperial inner hall and grand throne hall from stormy midnight to dawn, dark carved wood desk with imperial edict and inkstone, glowing brass candlesticks, heavy wooden double doors, rain-lashed lattice windows, red-pillar corridor with hanging lanterns, flickering amber candlelight against stormy blue-grey and soft dawn gold, black-deep crimson-candle gold palette, high-stakes historical twist FMV style, consistent characters: sharp poised empress in black-and-deep-crimson silk robes with gold embroidery and silver hairpin, intense regent in dark armor-trimmed robes with sharp eyes, dark-clad guards.

S01: Wide shot of dark inner hall at midnight as heavy doors open and regent enters with guards under flickering candles, medium shot of regent placing edict on dark wood desk cornering empress, close-up of empress's fingertips touching edict calmly.

S02: Medium shot of regent leaning close over desk threateningly as empress stands unmoved, close-up of silver hairpin rotating subtly in hand as silent signal, tight tense confrontation dialogue.

S03: Medium shot as hall doors open to lantern-lit corridor revealing safe hostage and loyal guards breaking regent's threat, close-up of regent freezing in shock, wide shot of guards encircling corridor.

S04: Wide shot of grand hall in soft golden dawn light as empress stands commanding on raised dais, medium shot of regent escorted away in background, close-up of sharp calm eyes in morning light, slow pullback.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Cả 3 lựa chọn đều hội tụ:** 1A/1B/1C → `S02`, 2A/2B/2C → `S03`, 3A/3B/3C → `S04`; bản gốc không có cảnh con, không có cờ, và S02–S04 viết giống nhau dù chọn gì (vd. `S04` shot 2 luôn "Triệu Hoài bị áp giải" dù chọn 3C "cho cơ hội tự thú"; `S03` luôn là cận vệ dẫn người thân ra dù 2A/2B/2C khác nhau).
* **Hai kết không có điều kiện:** bản gốc chỉ liệt kê `END_DANG_QUANG_NGHICH_THIEN` và `END_KHUC_KHAI_HOAN_LANH` sau `S04`, không nói lựa chọn nào dẫn tới kết nào, không ghi loại kết, không ghi điểm chơi lại → ô "Kiểm tra: bản gốc chưa ghi điều kiện", chưa suy đoán.
* **Chi tiết gài chưa trả:** "mật khẩu/tín vật của con tin" (1C) và "tín vật/chứng cứ đã chuẩn bị sẵn" (2A) không được cho thấy là gì; "lực lượng bên ngoài" (2B), "danh sách đồng phạm" (2C), "binh phù/ấn tín" (3B) chỉ xuất hiện trong lựa chọn; người thân/con tin không được nêu tên hay vai.
* **Mâu thuẫn bố cục với twist:** phần Twist ghi quân mai phục "ngay sau bức rèm nội điện", nhưng `S03` (tiêu đề "Bức rèm lật mở") diễn ra ở hành lang cột đỏ & cửa điện, không còn bức rèm nội điện; `S01`–`S02` không có đạo cụ rèm hay quân mai phục.
* **Thời gian:** Mở đầu nói "còn một canh giờ" trước đăng quang, nhưng `S01` đã ghi "nửa đêm" và Triệu Hoài nói "Trời sắp sáng rồi"; `S03` "trời hửng sáng", `S04` bình minh — nhịp thời gian chưa khớp một canh giờ.
* **Thời lượng:** mọi đường 4 cảnh × 25s ≈ 100s (không tính kết) — thấp hơn gợi ý đường ngắn nhất ≥ 180s; mỗi lựa chọn có 3 phương án (tối đa theo gợi ý).
* **Bản gốc có nhãn "Prompt AI (Kịch bản 32)"** — số 32 không khớp tiêu đề; giữ nguyên văn khối Prompt AI, Mức 1 không có phần này.
* **Quy ước đặt ID:** `lac_thanh`, `trieu_hoai` do bản chuyển đặt; tên kết lấy từ ID gốc `END_DANG_QUANG_NGHICH_THIEN`, `END_KHUC_KHAI_HOAN_LANH`. Nhân vật Cận vệ/Hộ vệ và Cấm vệ quân là vai phụ không đặt ID.

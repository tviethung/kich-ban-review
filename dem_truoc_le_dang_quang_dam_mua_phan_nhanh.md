# KỊCH BẢN PHÂN NHÁNH — ĐÊM TRƯỚC LỄ ĐĂNG QUANG ĐẪM MƯA (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `dem_truoc_le_dang_quang_dam_mua.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Cổ trang cung đấu, tên nhân vật tiếng Việt/Hán Việt (bản gốc chưa ghi thị trường) |
| Thể loại · cơ chế | Cung đấu / Trùng sinh · Ép sát thời khắc · Twist người đứng sau. Còn một canh giờ trước lễ đăng quang, hoàng hậu trọng sinh Lạc Thanh bị nhiếp chính vương Triệu Hoài bao vây nội điện, ép ký chiếu nhượng quyền binh để đổi mạng em trai Lạc Minh đang bị giữ làm con tin; thực ra từ chiều Lạc Thanh đã bí mật đổi chỗ con tin và gài cấm vệ sau rèm nội điện. Cái giá: vạch mặt Hoài bằng cách nào, và lấy ngôi vị bằng ánh sáng hay bằng máu |
| Chế độ trạng thái | `free` |
| Bối cảnh chính | A: Nội điện gần canh tư (bàn chính án, giá nến đồng, bức rèm lụa đỏ sẫm sau bàn, cửa gỗ đôi, cửa sổ mưa) · B: Hành lang cột đỏ & cửa điện, đèn lồng (hửng sáng) · C: Chính điện/bệ cao lúc bình minh |
| Nhân vật | `lac_thanh` Lạc Thanh (hoàng hậu trọng sinh; cổ phục đen – đỏ sẫm thêu chỉ vàng, trâm bạc) · `trieu_hoai` Triệu Hoài (nhiếp chính vương; áo giáp/cổ phục đen trầm, binh phù hổ đeo bên hông) · `lac_minh` Lạc Minh (em trai Lạc Thanh, vai phụ, chỉ xuất hiện từ S05, đeo nửa ngọc bội) · Cận vệ/Hộ vệ, Cấm vệ quân, Thư lại ẩn sau rèm (vai phụ không đặt ID) |
| Đạo cụ neo | Chiếu thư (S01–S04) · trâm bạc (hiệu lệnh) · ngọc bội nứt đôi (một nửa trong tay áo Lạc Thanh, một nửa trên cổ Lạc Minh) · binh phù hổ trên đai Hoài (S01 → bị tháo ở S06_A/B/C) |
| Cờ | `hoai_lo_khong_co_con_tin=true` (HOÀI LỘ KHÔNG CÓ CON TIN): đặt ở 1C, đọc ở 2C — gợi ý khóa: "Hoài chưa bị lung lay đủ để tự đọc tên đồng phạm" / "Zhao Huai isn't rattled enough yet to name his accomplices" · `nam_danh_sach_dong_pham=true` (NẮM DANH SÁCH ĐỒNG PHẠM): đặt ở 2C, đọc ở 3A và ở ô kiểm tra kết cục — gợi ý khóa 3A: "Chưa có tên đồng phạm nào để bắt" / "No accomplice names yet" |
| Cờ là gì? | HOÀI LỘ KHÔNG CÓ CON TIN = ở `S02_C` Hoài vấp trước câu hỏi mật ngữ, lộ ra y không nắm con tin thật nên đã nao núng; chỉ khi đó mới ép được y đọc tên đồng phạm ở 2C (ai không đi 1C thì Hoài chỉ nhận tin xấu ở `S03` và vẫn giữ kín danh sách). NẮM DANH SÁCH ĐỒNG PHẠM = chính miệng Hoài đã đọc tên đồng phạm và có người ghi lại sau rèm |
| Kết cục | `END_DANG_QUANG_NGHICH_THIEN` (True, chọn 4A khi có NẮM DANH SÁCH) · `END_KHUC_KHAI_HOAN_LANH` (Bittersweet, chọn 4B) · `END_BINH_MINH_DAM_MAU` (Bad, thêm mới: chọn 4A khi chưa có danh sách) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Nội điện gần canh tư · Triệu Hoài ép Lạc Thanh ký chiếu thư"] --> C1{"LỰA CHỌN 1: Chiếu thư trên bàn?"}
    C1 -->|"1A · Giả vờ khuất phục, cầm bút câu giờ"| S2A["S02_A · A: Cầm bút câu giờ · trâm bạc xoay"]
    C1 -->|"1B · Hất chiếu thư, thách thức"| S2B["S02_B · A: Hất chiếu thư · hộ vệ rút kiếm"]
    C1 -->|"1C · Hỏi mật ngữ của con tin (đặt cờ HOÀI LỘ KHÔNG CÓ CON TIN)"| S2C["S02_C · A: Hoài đứng hình trước câu hỏi mật ngữ"]
    S2A --> S3["S03 · A: Sấm nổ · hộ vệ thì thầm báo tin · rèm khẽ lay"]
    S2B --> S3
    S2C --> S3
    S3 --> C2{"LỰA CHỌN 2: Phản đòn thế nào?"}
    C2 -->|"2A · Đặt nửa ngọc bội lên bàn"| S4A["S04_A · A: Ngọc bội chứng minh đổi con tin từ chiều"]
    C2 -->|"2B · Lùi bước, ra hiệu cho cấm vệ sau rèm"| S4B["S04_B · A: Rèm kéo toang · cấm vệ ra"]
    C2 -->|"2C · Buộc Hoài đọc tên đồng phạm (cần cờ HOÀI LỘ KHÔNG CÓ CON TIN: đi 1C, đặt cờ NẮM DANH SÁCH ĐỒNG PHẠM)"| S4C["S04_C · A: Hoài lỡ miệng đọc tên · thư lại ghi sau rèm"]
    S4A --> S5["S05 · B: Hành lang cột đỏ · cận vệ dẫn Lạc Minh ra · cấm vệ vây kín"]
    S4B --> S5
    S4C --> S5
    S5 --> C3{"LỰA CHỌN 3: Triệu Hoài bị vây?"}
    C3 -->|"3A · Bắt toàn bộ phe cánh (cần cờ NẮM DANH SÁCH ĐỒNG PHẠM: đi 2C)"| S6A["S06_A · B: Bắt đồng phạm theo danh sách"]
    C3 -->|"3B · Thu binh phù, ấn tín từ tay Hoài"| S6B["S06_B · B: Lạc Thanh tháo binh phù hổ khỏi đai Hoài"]
    C3 -->|"3C · Cho Hoài tự thú trước triều thần"| S6C["S06_C · B: Hoài xin tự thú trước triều thần"]
    S6A --> S7["S07 · C: Chính điện bình minh · Hoài đứng dưới bệ · Lạc Thanh trước ngai"]
    S6B --> S7
    S6C --> S7
    S7 --> C4{"LỰA CHỌN 4: Lễ đăng quang?"}
    C4 -->|"4A · Đăng quang ngay trong bình minh"| S8A["S08_A · C: Lạc Thanh nâng ngọc tỷ trước triều thần"]
    C4 -->|"4B · Hoãn lễ, mở phiên xử Hoài trước triều thần"| S8B["S08_B · C: Phiên xử công khai · Hoài bị buộc khai"]
    S8A --> CHK{"Kiểm tra: có cờ NẮM DANH SÁCH?"}
    S8B --> E2(["ENDING 2 · Khúc Khải Hoàn Lạnh"])
    CHK -->|"Có (đi 2C)"| E1(["ENDING 1 · Đăng Quang Nghịch Thiên"])
    CHK -->|"Không (bỏ qua 2C)"| E3(["ENDING 3 · Bình Minh Đẫm Máu"])
```

---

### Tuyến nhân vật

Mở đầu / Tóm tắt: Chỉ còn một canh giờ trước lễ đăng quang, hoàng hậu trọng sinh — Lạc Thanh — bị vị nhiếp chính vương tưởng chừng trung thành — Triệu Hoài — bao vây nội điện, ép ký chiếu nhượng quyền binh để đổi lấy mạng sống của người thân đang bị giữ làm con tin.

Twist cốt lõi: Người thân của Lạc Thanh (em trai Lạc Minh) chưa từng nằm trong tay Triệu Hoài — chính Lạc Thanh đã bí mật đổi chỗ con tin từ chiều và gài sẵn cấm vệ ngay sau bức rèm nội điện để bẫy ngược Triệu Hoài lộ toàn bộ tội phản nghịch.

Nhân vật & tạo hình: Lạc Thanh (cổ phục đen – đỏ sẫm thêu chỉ vàng, trâm bạc sắc sảo, thần thái lạnh lùng và tính toán), Triệu Hoài (áo giáp/cổ phục đen trầm, ánh mắt sắc bén, binh phù hổ bên hông), Cận vệ/Hộ vệ (trang phục tối màu, xuất hiện đúng nhịp cao trào).

### S01 · Nội điện gần canh tư — Mưa rào quất cửa sổ (35s)

**Bối cảnh & neo không gian:** Gian nội điện gỗ tối màu có bàn chính án đặt chiếu thư và nghiên mực; sau bàn là bức rèm lụa đỏ sẫm rủ kín một mảng tường; đèn nến đồng lay động, cửa gỗ đôi khép kín, cửa sổ gỗ hoa văn có mưa hắt bên ngoài.

**Ánh sáng & màu sắc:** Ánh nến vàng cam chập chờn hòa ánh chớp xanh xám ngoài cửa sổ mưa; tông đen – đỏ thẫm – vàng nến, ngột ngạt, cận kề biến cố.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Cửa gỗ đôi nội điện bật mở dưới ánh nến lay động; Triệu Hoài bước vào cùng hộ vệ, binh phù hổ lủng lẳng bên đai; bức rèm sau bàn khẽ gợn như có hơi thở.

**Shot 2 (8s · Trung cảnh):** Triệu Hoài đặt chiếu thư và con dấu lên bàn chính án, ép Lạc Thanh đứng sát mép bàn.

**Shot 3 (7s · Cận cảnh):** Đầu ngón tay Lạc Thanh chạm nhẹ lên tờ chiếu thư mà chưa cầm bút; trong tay áo kia, một nửa miếng ngọc bội nứt đôi lấp ló.

**Shot 4 (13s · Cận mặt & thoại):**

**TRIỆU HOÀI:** "Còn một canh giờ nữa là trời sáng, Nương nương. Ký đi, nếu không người kia sẽ không sống qua canh giờ này."

**LẠC THANH:** "Ngài chắc chắn người đang ở trong tay ngài là người ta muốn giữ chứ?"

**[LỰA CHỌN 1: Chiếu thư trên bàn?]**
* **1A** · Giả vờ khuất phục, cầm bút nhưng kéo dài thời gian câu giờ → `S02_A`
* **1B** · Hất thẳng tờ chiếu thư xuống bàn, thách thức ngược lại Triệu Hoài → `S02_B`
* **1C** · Đặt câu hỏi đánh trúng điểm yếu: mật ngữ của con tin (đặt cờ HOÀI LỘ KHÔNG CÓ CON TIN) → `S02_C`

### S02_A · Câu giờ bằng ngòi bút — Nội điện (30s)

**Bối cảnh & neo không gian:** Giữ bàn chính án, giá nến, chiếu thư, bức rèm lụa phía sau.

**Ánh sáng & màu sắc:** Ánh nến rọi sát hai gương mặt, tương phản sáng – tối.

**Shot & góc quay:**

**Shot 1 (9s · Cận cảnh):** Lạc Thanh nhúng bút, viết nét đầu của chữ "Lạc" thật chậm; giọt mực nhỏ xuống bàn.

**Shot 2 (7s · Cận cảnh):** Chiếc trâm bạc trên tóc cô khẽ xoay trong tầm mắt, như hiệu lệnh ngầm; bức rèm gợn nhẹ một nhịp.

**Shot 3 (14s · Cận mặt & thoại):**

**TRIỆU HOÀI:** "Đừng thử thách sự nhẫn nại của ta, Lạc Thanh!"

**LẠC THANH:** "Kiếp trước ta thua vì tin lời ngài. Đêm nay, ta mời ngài xem ai mới là kẻ rơi vào bẫy."

### S02_B · Hất chiếu thư — Nội điện (30s)

**Bối cảnh & neo không gian:** Như S02_A; chiếu thư bị hất lệch khỏi giữa bàn, một góc rủ xuống mép bàn, hai hộ vệ của Hoài tiến lên nửa bước.

**Ánh sáng & màu sắc:** Ánh nến lay dữ dội theo cơn gió từ cửa sổ.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Lạc Thanh hất tờ chiếu thư lệch khỏi mặt bàn; hộ vệ rút kiếm khỏi vỏ nửa gang.

**Shot 2 (8s · Cận cảnh):** Triệu Hoài giơ tay chặn hộ vệ, mắt vẫn không rời cô; chiếc trâm bạc khẽ xoay như hiệu lệnh ngầm.

**Shot 3 (14s · Cận mặt & thoại):**

**TRIỆU HOÀI:** "Đừng thử thách sự nhẫn nại của ta, Lạc Thanh!"

**LẠC THANH:** "Kiếp trước ta thua vì tin lời ngài. Đêm nay, ta mời ngài xem ai mới là kẻ rơi vào bẫy."

### S02_C · Mật ngữ — Nội điện (30s)

**Bối cảnh & neo không gian:** Như S02_A; Lạc Thanh bước hẳn lên một bước, tay đặt lên mép bàn.

**Ánh sáng & màu sắc:** Ánh nến hắt xuống hai gương mặt, nét mặt Hoài lần đầu lộ sự do dự.

**Shot & góc quay:**

**Shot 1 (9s · Cận mặt & thoại):**

**LẠC THANH:** "Chiều qua ta dặn người ấy một câu mật ngữ. Nếu thật là người của ngài, hãy đọc lại xem."

**Shot 2 (9s · Cận cảnh):** Triệu Hoài mở miệng rồi khựng lại, ngón tay siết chặt binh phù hổ bên hông.

**Shot 3 (12s · Trung cảnh & thoại):**

**TRIỆU HOÀI:** "Ngươi... dùng trò trẻ con gì vậy?"

**LẠC THANH:** "Kiếp trước ta thua vì tin lời ngài. Đêm nay, ta mời ngài xem ai mới là kẻ rơi vào bẫy."

### S03 · Tin báo lạc nhịp — Nội điện (30s)

**Bối cảnh & neo không gian:** Nội điện, mưa gõ dữ dội vào cửa sổ; bức rèm lụa đỏ sẫm sau bàn vẫn phẳng lì, nhưng đáy rèm có bóng mũi giày.

**Ánh sáng & màu sắc:** Chớp xanh xám quét qua cửa sổ, soi rõ gương mặt Hoài rồi tắt.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Sấm nổ; cánh cửa gỗ đôi hé, một hộ vệ của Hoài lao vào, thì thầm vào tai ông ta.

**Shot 2 (9s · Cận mặt):** Sắc mặt Triệu Hoài đổi — người của ông ta vừa báo "nơi giam không còn ai".

**Shot 3 (14s · Trung cảnh & thoại):**

**TRIỆU HOÀI:** "Ngươi... đã làm gì?"

**LẠC THANH:** "Ta chỉ làm điều ta nên làm từ chiều. Giờ đến lượt ngài chọn."

**[LỰA CHỌN 2: Phản đòn thế nào?]**
* **2A** · Rút nửa ngọc bội đã chuẩn bị sẵn, đặt lên bàn để bẻ gãy lời đe dọa → `S04_A`
* **2B** · Chủ động bước lùi tạo khoảng trống, ra hiệu cho cấm vệ sau rèm → `S04_B`
* **2C** · Đẩy ngược thế cờ, buộc Triệu Hoài tự đọc danh sách đồng phạm (cần cờ HOÀI LỘ KHÔNG CÓ CON TIN: đi 1C; đặt cờ NẮM DANH SÁCH ĐỒNG PHẠM) → `S04_C` · *locked: "Hoài chưa bị lung lay đủ để tự đọc tên đồng phạm."*

### S04_A · Nửa ngọc bội — Nội điện (30s)

**Bối cảnh & neo không gian:** Như S03; Lạc Thanh đặt nửa miếng ngọc bội nứt đôi lên mặt bàn chính án, cạnh chiếu thư.

**Ánh sáng & màu sắc:** Ánh nến phản chiếu trên mặt ngọc, vệt sáng trắng giữa nền đen – đỏ.

**Shot & góc quay:**

**Shot 1 (8s · Cận vật thể):** Nửa ngọc bội đặt xuống mặt bàn cạnh chiếu thư; mặt vỡ khớp đúng vết nứt Hoài từng thấy trên cổ em trai cô.

**Shot 2 (10s · Cận mặt):** Hoài nhận ra đây là ngọc của Lạc Minh; bàn tay ông ta run.

**Shot 3 (12s · Trung cảnh & thoại):**

**LẠC THANH:** "Nửa còn lại nằm trên cổ em ta, ở nơi ngài không bao giờ tới được. Ta đổi chỗ người từ chiều."

**TRIỆU HOÀI:** "Từ chiều?!"

### S04_B · Rèm kéo toang — Nội điện (35s)

**Bối cảnh & neo không gian:** Như S03; bức rèm lụa đỏ sẫm sau bàn kéo toang, lộ hàng cấm vệ quân đứng nín thở.

**Ánh sáng & màu sắc:** Ánh chớp quét qua mũi giáo, đỏ thẫm của rèm tràn khắp khung hình.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Lạc Thanh bước lùi hai nhịp, tay giơ nhẹ; rèm bị kéo toang, cấm vệ quân bước ra, nỏ giương.

**Shot 2 (10s · Toàn cảnh):** Hộ vệ của Hoài nửa rút kiếm nhưng chững lại; mũi nỏ chĩa vào từng người.

**Shot 3 (16s · Cận mặt & thoại):**

**TRIỆU HOÀI:** "Từ lúc nào ngươi đặt người ở đây?"

**LẠC THANH:** "Từ trước khi ngài gõ cửa."

### S04_C · Lỡ miệng đọc tên — Nội điện (35s)

**Bối cảnh & neo không gian:** Như S03; sau bức rèm lụa, đầu cây bút lông của một thư lại ló khẽ qua khe.

**Ánh sáng & màu sắc:** Ánh nến chao nghiêng, nửa gương mặt Hoài chìm trong bóng.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh & thoại):**

**LẠC THANH:** "Chiếu thư này ngài định đem về ký cho ai? Đọc tên đi."

**Shot 2 (12s · Cận mặt):** Hoài mất bình tĩnh, giọng nghẹn giận: "Thái phó họ Phạm, Đại tướng họ Tôn, cả quan Lễ bộ..." — rồi tự khựng lại.

**Shot 3 (14s · Cận cảnh):** Sau rèm, ngòi bút thư lại vẫn ghi liên tục; Hoài nhìn theo âm thanh cọ giấy, nhận ra mình đã bị bẫy.

### S05 · Hành lang cột đỏ — Cửa điện mở toang (30s)

**Bối cảnh & neo không gian:** Lối cửa điện mở ra hành lang cột đỏ dài có đèn lồng treo dọc lối đi, trời hửng sáng, mưa tạnh dần.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng đỏ hòa với xanh nhạt của rạng sáng, làm nổi bật cú đảo chiều quyền lực.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Cánh cửa điện mở toang; cận vệ trung thành của Lạc Thanh dẫn Lạc Minh an toàn bước ra giữa hành lang, nửa ngọc bội còn lấp lánh trên cổ cậu.

**Shot 2 (9s · Toàn cảnh):** Đội cấm vệ quân (đã ẩn sau rèm nội điện từ chiều) bao vây lối ra hành lang; Triệu Hoài lùi lại trong thế mất quyền kiểm soát.

**Shot 3 (14s · Cận mặt & thoại):**

**TRIỆU HOÀI:** "Sao có thể... ngươi biết từ lúc nào?!"

**LẠC THANH:** "Từ khoảnh khắc ngài bước vào nội điện tay không mang theo bằng chứng."

**[LỰA CHỌN 3: Triệu Hoài bị vây?]**
* **3A** · Ra lệnh bắt giữ toàn bộ phe cánh của Triệu Hoài ngay tại hành lang (cần cờ NẮM DANH SÁCH ĐỒNG PHẠM: đi 2C) → `S06_A` · *locked: "Chưa có tên đồng phạm nào để bắt."*
* **3B** · Tự tay thu hồi binh phù/ấn tín từ tay Triệu Hoài → `S06_B`
* **3C** · Cho Triệu Hoài một cơ hội tự thú trước triều thần để đổi lấy phán quyết → `S06_C`

### S06_A · Bắt theo danh sách — Hành lang cột đỏ (30s)

**Bối cảnh & neo không gian:** Như S05; thư lại bước ra từ cửa điện, trên tay cuộn giấy ghi tên.

**Ánh sáng & màu sắc:** Ánh đèn lồng đỏ rọi lên cuộn giấy trắng.

**Shot & góc quay:**

**Shot 1 (10s · Trung cảnh):** Thư lại dâng cuộn giấy; Lạc Thanh đọc từng tên, cấm vệ lần lượt chặn lối đi các quan viên đang vào chờ lễ.

**Shot 2 (9s · Cận cảnh):** Thái phó họ Phạm bị tước kiếm giữa hành lang, gương mặt xám ngoét.

**Shot 3 (11s · Cận mặt):** Hoài nhìn quan viên của mình lần lượt bị áp giải, môi mấp máy không thành tiếng; cấm vệ gỡ binh phù hổ khỏi đai ông ta.

### S06_B · Binh phù hổ — Hành lang cột đỏ (30s)

**Bối cảnh & neo không gian:** Như S05; Lạc Thanh bước tới sát Hoài, bàn tay đặt lên đai ông ta.

**Ánh sáng & màu sắc:** Ánh sáng rạng đông xanh nhạt phủ lên đồng hổ phù.

**Shot & góc quay:**

**Shot 1 (9s · Cận vật thể):** Lạc Thanh gỡ binh phù hổ khỏi đai Hoài; ông ta giữ chặt rồi buông.

**Shot 2 (9s · Trung cảnh):** Hộ vệ quanh Hoài lần lượt hạ kiếm khi thấy binh phù đổi chủ.

**Shot 3 (12s · Cận mặt & thoại):**

**LẠC THANH:** "Quân lệnh chỉ nghe một người. Giờ người đó không còn là ngài."

**TRIỆU HOÀI:** "Còn kẻ khác nữa... ngươi đừng tưởng ta đứng một mình."

### S06_C · Cơ hội tự thú — Hành lang cột đỏ (30s)

**Bối cảnh & neo không gian:** Như S05; tiếng chuông báo giờ lễ vọng từ xa, quan viên đứng chờ ở đầu hành lang.

**Ánh sáng & màu sắc:** Ánh đèn lồng nhạt dần theo ánh sáng sớm.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Lạc Thanh bước chậm quanh Hoài, giọng bình thản như kể chuyện cũ.

**Shot 2 (9s · Cận mặt & thoại):**

**LẠC THANH:** "Ta cho ngài một cơ hội: tự nói trước triều thần. Nói thật, mạng ngài còn có chỗ mặc cả."

**Shot 3 (12s · Cận cảnh):** Hoài cười nhạt, khóe mắt đỏ; ông ta gật đầu một nhịp, tự tháo binh phù hổ trao cho cấm vệ, hẹn sẽ khai trước triều thần.

### S07 · Ánh sáng bình minh trên bệ điện — Thời khắc đăng quang (30s)

**Bối cảnh & neo không gian:** Chính điện/bệ cao trang nghiêm khi ánh ban mai tràn vào, cột trụ lớn và hàng quan viên/hộ vệ hai bên; Triệu Hoài đứng dưới bệ giữa hai cấm vệ, Lạc Thanh đứng trước ngai.

**Ánh sáng & màu sắc:** Ánh bình minh vàng nhạt trong trẻo lan khắp điện, khép lại đêm mưa bão.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Cửa chính điện mở ra khi trời sáng hẳn; ánh ban mai chiếu lên bệ cao; Lạc Thanh đứng vững vàng giữa chính điện trong ánh nhìn kính phục xen sợ hãi của quan viên.

**Shot 2 (9s · Trung cảnh):** Triệu Hoài đứng dưới bệ, hai cấm vệ giữ hai bên vai; binh phù hổ không còn trên đai ông ta.

**Shot 3 (13s · Cận cảnh):** Ánh mắt Lạc Thanh sắc sảo mà bình thản đón ánh sáng đầu ngày; hàng quan viên chờ lệnh của cô.

**[LỰA CHỌN 4: Lễ đăng quang?]**
* **4A** · Đăng quang ngay trong bình minh, nhận ngọc tỷ giữa triều thần → `S08_A` → ô kiểm tra cờ (đọc 2C)
* **4B** · Hoãn lễ, tuyên bố mở phiên xử Triệu Hoài trước triều thần → `S08_B` → `END_KHUC_KHAI_HOAN_LANH`

### S08_A · Ngọc tỷ — Chính điện (30s)

**Bối cảnh & neo không gian:** Bệ cao chính điện; ngọc tỷ đặt trên khay lụa đỏ cạnh ngai, hai hàng quan viên đứng hai bên.

**Ánh sáng & màu sắc:** Nắng sớm rọi thẳng lên ngọc tỷ, bóng quan viên kéo dài trên nền đá.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Lạc Thanh bước từng bậc lên bệ, vạt áo đen – đỏ sẫm quét trên đá.

**Shot 2 (9s · Cận vật thể):** Cô nâng ngọc tỷ khỏi khay lụa; mặt ngọc ánh lên một vệt bình minh.

**Shot 3 (12s · Trung cảnh):** Hàng quan viên lần lượt cúi đầu; vài ánh mắt dưới bệ vẫn không rời cô, Hoài cười nhạt giữa hai cấm vệ, lặng thinh vì lễ đã bắt đầu trước khi ông ta kịp khai.

### S08_B · Phiên xử công khai — Chính điện (30s)

**Bối cảnh & neo không gian:** Chính điện, ngai bỏ trống; Hoài quỳ giữa điện, một thư lại của triều đình đứng bên cạnh ghi lời khai, hai hàng quan viên nín thở.

**Ánh sáng & màu sắc:** Ánh bình minh vàng nhạt cắt ngang gương mặt Hoài, nền điện lạnh.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Lạc Thanh đứng dưới bệ, không bước lên ngai, tuyên bố hoãn lễ; quan viên xôn xao.

**Shot 2 (9s · Cận mặt & thoại):**

**LẠC THANH:** "Ngai vàng chờ được. Công lý trước triều thần thì không."

**Shot 3 (12s · Trung cảnh):** Hoài bị buộc khai (theo danh sách đã ghi nếu có, hoặc bằng chính lời khai của ông ta); từng cái tên đồng phạm lần lượt bị gọi ra giữa điện, sắc mặt quan viên tái dần.

### CÁC KẾT CỤC

#### END_DANG_QUANG_NGHICH_THIEN · ENDING 1 – Đăng Quang Nghịch Thiên *(True)*

Cách đạt: chọn 4A (qua `S08_A`) khi đã có cờ NẮM DANH SÁCH ĐỒNG PHẠM (đi 2C). Tên các đồng phạm đã nằm trong tay thư lại; những kẻ có tên trong danh sách không dám nhúc nhích khi cô nhận ngọc tỷ. Lạc Thanh lật ngược toàn bộ bàn cờ đêm mưa và đón ngôi vị tối cao trong ánh bình minh. · Chơi lại: từ `S02_C` (chọn 1C) rồi chọn 2C ở `S03`.

#### END_KHUC_KHAI_HOAN_LANH · ENDING 2 – Khúc Khải Hoàn Lạnh *(Bittersweet)*

Cách đạt: chọn 4B ở `S07` (qua `S08_B`), bất kể cờ. Lễ đăng quang lùi lại; phe phản nghịch sụp đổ qua phiên xử công khai. Lạc Thanh giữ vững quyền lực bằng sự tính toán lạnh lùng, nhưng không ai còn dám nhìn thẳng vào mắt cô. · Chơi lại: từ `S07`, chọn 4A khi đã có cờ NẮM DANH SÁCH.

#### END_BINH_MINH_DAM_MAU · ENDING 3 – Bình Minh Đẫm Máu *(Bad, thêm mới)*

Cách đạt: chọn 4A (qua `S08_A`) khi chưa có cờ NẮM DANH SÁCH ĐỒNG PHẠM. Cô nhận ngọc tỷ khi chưa biết ai còn đứng sau Hoài; giữa nghi lễ, vài quan viên rút kiếm, cấm vệ phải trấn áp ngay dưới bệ — bình minh đầu tiên của triều đại mới mở ra bằng máu. · Chơi lại: từ `S03`, chọn 2C (cần 1C ở `S01`).

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Thêm cờ `hoai_lo_khong_co_con_tin` (đặt 1C, đọc 2C) và `nam_danh_sach_dong_pham` (đặt 2C, đọc 3A và ô kiểm tra); bản gốc không có cờ.
* Tách 1A/1B/1C thành `S02_A` / `S02_B` / `S02_C` (ba kiểu đối đầu), gom ở `S03` với phần mở đầu không phụ thuộc tuyến; tách 2A/2B/2C thành `S04_A` / `S04_B` / `S04_C`; tách 3A/3B/3C thành `S06_A` / `S06_B` / `S06_C`.
* Thêm `S03` (tin báo nơi giam trống) và lựa chọn thứ tư ở `S07` (4A/4B), thêm kết `END_BINH_MINH_DAM_MAU`; hai kết gốc giữ ID và nghĩa, được gán điều kiện. Thêm hai cảnh dẫn vào kết: `S08_A` (nhận ngọc tỷ, rồi ô kiểm tra chọn kết 1/3) và `S08_B` (phiên xử công khai, dẫn tới kết 2).
* Sửa lỗi bố cục: bức rèm lụa đỏ sẫm có mặt từ `S01`; cấm vệ ẩn sau rèm; cảnh "rèm lật mở" là `S04_B` ở nội điện, hành lang chuyển thành `S05`.
* Sửa mốc thời gian: `S01` ở gần canh tư (không còn "nửa đêm"), Hoài nói "còn một canh giờ nữa là trời sáng"; `S05` hửng sáng, `S07` bình minh.
* Trả chi tiết gài: người thân = em trai Lạc Minh (đặt tên, xuất hiện ở `S05`); mật ngữ (S02_C), tín vật = nửa ngọc bội (S01 gài, S04_A dùng), lực lượng bên ngoài = cấm vệ sau rèm, danh sách đồng phạm (S04_C), binh phù hổ (S01 gài, S06_B dùng).
* `S07`: Hoài đứng dưới bệ giữa hai cấm vệ trên mọi tuyến (không mặc định "bị áp giải" nên không mâu thuẫn với 3C tự thú).
* Bỏ khối "Prompt AI" và nhãn "Kịch bản 32" (Mức 1 không có prompt).

**Thời lượng ước tính (cảnh + kết cục 20–25s):**
* Ngắn nhất ≈ 265s (`S01` → `S02_A` → `S03` → `S04_A` → `S05` → `S06_B` → `S07` → `S08_A` → kết 20s).
* Trung vị ≈ 270s.
* Dài nhất ≈ 275s (qua `S04_B` hoặc `S04_C`, `S08_A`/`S08_B`, kết 25s).

**Lựa chọn yếu nhất:** 1A/1B — hai nhánh khác hành động nhưng cùng vào `S03` và không đặt cờ; chủ yếu đổi cách Hoài đánh giá Lạc Thanh.

**Lệch chuẩn khác:** 4B luôn ra cùng một kết bất kể cờ (nó là lựa chọn "pháp lý thay vì ngai vàng"); `S01` có thoại 4 câu trong 13s ở shot cuối.

**Sửa logic (vòng kiểm tra)**
* Cờ `hoai_lo_khong_co_con_tin`: lý do khóa cũ ("Hoài vẫn tin mình nắm con tin") mâu thuẫn với `S03` (mọi tuyến Hoài đều nhận tin nơi giam trống) → đổi thành "chưa bị lung lay đủ để tự đọc tên" (thẻ tập, ô Cờ là gì?, lựa chọn 2C).
* `S02_B`/`S04_A`: chiếu thư không còn "nằm dưới chân bàn" (sau 1B thì `S04_A` không còn chiếu thư trên bàn để đặt ngọc bội lên).
* `S05`: cấm vệ (chỉ lộ ở `S04_B`) nay ghi rõ đã ẩn sau rèm từ chiều, để tuyến 2A/2C không thấy cấm vệ từ đâu ra.
* Binh phù hổ: được tháo ở cả `S06_A` (cấm vệ gỡ), `S06_B`, `S06_C` (Hoài tự trao) để `S07` nói đúng trên mọi tuyến; `S06_C` Hoài hẹn khai trước triều thần, `S08_A` Hoài lặng thinh (không mâu thuẫn với kết Bad do chưa có danh sách).
* `S07`: thêm câu nối hành lang → chính điện; `S08_B`: bỏ cuộn giấy/danh sách mặc định (tuyến không đi 2C không có), thư lại ghi lời khai; thẻ tập thêm vai phụ Thư lại; END_DANG_QUANG_NGHICH_THIEN: bỏ câu "không ai còn đứng sau lưng Hoài" (3B không bắt phe cánh).

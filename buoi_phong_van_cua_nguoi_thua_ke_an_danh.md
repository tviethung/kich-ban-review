# KỊCH BẢN PHÂN NHÁNH — BUỔI PHỎNG VẤN CỦA NGƯỜI THỪA KẾ ẨN DANH

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Buổi Phỏng Vấn Của Người Thừa Kế Ẩn.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Công sở / Twist hoán đổi vị thế – Ứng viên nghèo hóa người kiểm tra hội đồng · Chủ tịch cải trang thành ứng viên thực tập nộp hồ sơ để tìm nguyên nhân chi nhánh thua lỗ; người ghi biên bản ở góc bàn mới là người được chọn thay ban lãnh đạo |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng phỏng vấn chi nhánh (vách kính mờ, bàn họp chữ nhật, bình nước, cửa kính) · B: Hành lang kính ngoài phòng phỏng vấn (thang máy sảnh) · C: Phòng giám đốc chi nhánh (tầng cao nhìn ra thành phố) |
| Nhân vật | `minh_triet` Minh Triết (Chủ tịch cải trang; áo sơ mi cũ, túi đeo chéo) · `pho_giam_doc` Phó giám đốc chi nhánh (vest bóng, đồng hồ vàng) · `thao_nhi` Thảo Nhi (nhân viên ghi biên bản; sơ mi trắng, kẹp hồ sơ) · đoàn trợ lý vest đen (xuất hiện S03) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_THANH_LOC_CHI_NHANH` · `END_NGUOI_KE_NHIEM_XUNG_DANG` (bản gốc chưa ghi loại và điều kiện) |

**Mở đầu / Tóm tắt:** Để tìm ra nguyên nhân khiến chi nhánh trọng điểm liên tục thua lỗ dù báo cáo luôn đẹp, tân Chủ tịch Minh Triết cải trang thành ứng viên thực tập sinh lớn tuổi/ngoại tỉnh tới nộp hồ sơ trực tiếp. Tại phòng phỏng vấn, trưởng phòng nhân sự cùng phó giám đốc chi nhánh công khai chế giễu hồ sơ của anh và gạ gẫm nhận "phí chạy việc".

**Twist cốt lõi:** Không chỉ Minh Triết là Chủ tịch thật sự, mà chính cô nhân viên trẻ ngồi ghi biên bản ở góc bàn — người duy nhất đưa nước và nhắc anh giữ lại bản gốc hồ sơ — mới là người được anh chọn lên thay thế toàn bộ ban lãnh đạo chi nhánh ngay tại chỗ.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Phó GĐ chê hồ sơ · Thảo Nhi đẩy cốc nước, nhắc giữ bản gốc"] --> C1{"LỰA CHỌN 1: Đáp lại thế nào?"}
    C1 -->|"1A · Bình tĩnh hỏi ngược tiêu chuẩn tuyển dụng của chi nhánh"| S2
    C1 -->|"1B · Giả vờ nhẫn nhịn để Phó GĐ tự nói ra phí nhận việc"| S2
    S2["S02 · A · Phó GĐ ra giá nhận việc · bút ghi âm nháy đèn"] --> C2{"LỰA CHỌN 2: Lật bài thế nào?"}
    C2 -->|"2A · Rút thẻ Chủ tịch đặt lên bàn phỏng vấn"| S3
    C2 -->|"2B · Gọi nội bộ kích hoạt lệnh thanh tra trước mặt"| S3
    S3["S03 · B · Trợ lý cúi chào Chủ tịch · bổ nhiệm Thảo Nhi quyền Giám đốc"] --> C3{"LỰA CHỌN 3: Giao việc thế nào?"}
    C3 -->|"3A · Yêu cầu Thảo Nhi tiếp quản ngay hồ sơ tài chính"| S4
    C3 -->|"3B · Để Thảo Nhi tự quyết cách xử lý ban quản lý cũ"| S4
    S4["S04 · C · Phòng giám đốc: Thảo Nhi nhận bàn giao · Phó GĐ cũ rời đi"] --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"kết 1 · điều kiện chưa ghi"| E1(["ENDING 1 · Thanh Lọc Chi Nhánh"])
    K -->|"kết 2 · điều kiện chưa ghi"| E2(["ENDING 2 · Người Kế Nhiệm Xứng Đáng"])
    style K fill:#ddd,stroke:#888
```

### Tuyến nhân vật

* **Minh Triết** (áo sơ mi đơn giản hơi cũ, túi đeo chéo vải tối màu, ánh mắt điềm tĩnh quan sát mọi chi tiết)

* **Phó giám đốc chi nhánh** (vest bóng bẩy, đồng hồ vàng, thái độ trịch thượng)

* **Nhân viên ghi biên bản — Thảo Nhi** (sơ mi trắng gọn gàng, kẹp hồ sơ, vẻ ngoài ít nói nhưng ánh mắt chính trực)

---

### S01 · Phòng phỏng vấn chi nhánh — Buổi sáng (25s)

**Bối cảnh & neo không gian:** Phòng phỏng vấn vách kính mờ có bàn họp chữ nhật, ba ghế phía hội đồng, một ghế đơn phía ứng viên, bình nước lọc ở góc bàn và cửa kính ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng đèn trần trắng lạnh văn phòng; tông xám – trắng – xanh nhạt tạo cảm giác khô cứng, phân tầng quyền lực rõ rệt.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Minh Triết ngồi thẳng lưng trên ghế đơn đối diện Phó giám đốc; Thảo Nhi ngồi lặng lẽ ghi chép ở góc bàn.

**Shot 2 (7s · Trung cảnh):** Phó giám đốc ném nhẹ tập hồ sơ của Minh Triết sang một bên, cười khẩy chê bai xuất thân và kinh nghiệm.

**Shot 3 (6s · Cận cảnh):** Thảo Nhi khẽ đẩy cốc nước về phía Minh Triết và ra hiệu nhỏ bảo anh giữ lại bản gốc tài liệu.

**Shot 4 (6s · Cận mặt & thoại):**

**Phó giám đốc:** "Ở đây không nhận người không có quan hệ."

**Minh Triết:** "Vậy những người đang ngồi đây đều vào bằng quan hệ sao?"

**[LỰA CHỌN 1 — rẽ nhánh sang S02]**

* **1A** · Bình tĩnh hỏi ngược về tiêu chuẩn tuyển dụng của chi nhánh → `S02`

* **1B** · Giả vờ nhẫn nhịn để Phó giám đốc tự nói ra mức "phí nhận việc" → `S02`

### S02 · Lộ rõ đường dây trục lợi — Vẫn tại phòng phỏng vấn (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn họp chữ nhật, tập hồ sơ bị đẩy sang một bên, cốc nước và cửa kính phía sau.

**Ánh sáng & màu sắc:** Ánh sáng trắng sắc nét chiếu rõ nụ cười đắc ý của Phó giám đốc và ánh mắt sắc lạnh dần của Minh Triết.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Phó giám đốc hạ giọng ra giá nhận việc và khoe khoang quyền lực tuyệt đối tại chi nhánh.

**Shot 2 (6s · Cận cảnh):** Bút ghi âm nhỏ trong túi áo/bút ký của Minh Triết khẽ nháy đèn tín hiệu rất nhẹ.

**Shot 3 (6s · Trung cảnh):** Thảo Nhi cúi đầu ghi chép nhưng ánh mắt liếc nhanh đầy cảnh giác.

**Shot 4 (6s · Cận mặt & thoại):**

**Phó giám đốc:** "Tân Chủ tịch sắp tới cũng phải nể tôi vài phần."

**Minh Triết (khẽ nhếch môi):** "Thật sao?"

**[LỰA CHỌN 2 — rẽ nhánh sang S03]**

* **2A** · Rút thẻ Chủ tịch đặt thẳng lên bàn phỏng vấn → `S03`

* **2B** · Gọi cuộc gọi nội bộ kích hoạt lệnh thanh tra ngay trước mặt → `S03`

### S03 · TWIST BỔ NHIỆM NGAY TẠI CHỖ — Hành lang kính ngoài phòng phỏng vấn (25s)

**Bối cảnh & neo không gian:** Hành lang kính sáng đèn bên ngoài phòng phỏng vấn, dãy nhân viên văn phòng đang làm việc phía sau vách kính, thang máy sảnh lớn ở cuối hành lang.

**Ánh sáng & màu sắc:** Ánh sáng trắng – xanh hiện đại rực rỡ, làm nổi bật sự đảo ngược hoàn toàn vị thế giữa các nhân vật.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Cửa thang máy mở ra; đoàn trợ lý vest đen bước nhanh tới cúi chào Minh Triết giữa hành lang.

**Shot 2 (7s · Trung cảnh):** Phó giám đốc chạy theo định thanh minh thì chết sững khi thấy toàn bộ đội ngũ cúi đầu gọi "Chủ tịch".

**Shot 3 (6s · Cận cảnh):** Minh Triết quay sang Thảo Nhi — cô nhân viên ghi biên bản đang ngỡ ngàng đứng phía sau.

**Shot 4 (6s · Cận mặt & thoại):**

**Minh Triết:** "Từ hôm nay, cô là quyền Giám đốc chi nhánh này."

Phó giám đốc tái mét mặt.

**[LỰA CHỌN 3 — rẽ nhánh sang S04]**

* **3A** · Yêu cầu Thảo Nhi tiếp quản ngay hồ sơ tài chính chi nhánh → `S04`

* **3B** · Để Thảo Nhi tự quyết định cách xử lý ban quản lý cũ → `S04`

### S04 · Ghế điều hành mới — Phòng giám đốc chi nhánh (25s)

**Bối cảnh & neo không gian:** Phòng giám đốc tầng cao nhìn ra thành phố ban ngày, bàn làm việc lớn gọn gàng, tập hồ sơ thanh tra đặt ngay ngắn trên bàn.

**Ánh sáng & màu sắc:** Ánh sáng tự nhiên ban ngày sáng rõ, tạo cảm giác minh bạch và khí thế mới.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Minh Triết đứng cạnh cửa kính lớn; Thảo Nhi bước tới nhận bàn giao hồ sơ chi nhánh.

**Shot 2 (6s · Trung cảnh):** Phó giám đốc cũ thu dọn đồ rời khỏi khu vực văn phòng trong im lặng.

**Shot 3 (6s · Cận cảnh):** Thảo Nhi đặt ngay ngắn tấm thẻ chức vụ mới lên bàn làm việc.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình dừng lại trên thế cục mới đầy bản lĩnh.

### CÁC KẾT CỤC

#### END_THANH_LOC_CHI_NHANH · ENDING 1 – Thanh Lọc Chi Nhánh *(bản gốc chưa ghi loại)*
Minh Triết dọn sạch bộ máy trục lợi và trao cơ hội cho người chính trực.

#### END_NGUOI_KE_NHIEM_XUNG_DANG · ENDING 2 – Người Kế Nhiệm Xứng Đáng *(bản gốc chưa ghi loại)*
Thảo Nhi tự tin tiếp quản chi nhánh dưới sự hậu thuẫn của tân Chủ tịch.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Lựa chọn 1, 2, 3 không đổi cảnh tiếp theo:** mỗi cặp 1A/1B, 2A/2B, 3A/3B đều dẫn thẳng tới cùng một cảnh (S02, S03, S04); bản gốc không ghi chi tiết nào thay đổi theo lựa chọn, và không có cờ.
* **Hai kết cục không ghi điều kiện:** bản gốc chỉ liệt kê `END_THANH_LOC_CHI_NHANH` / `END_NGUOI_KE_NHIEM_XUNG_DANG` sau S04, không nói lựa chọn nào dẫn tới kết nào → vẽ qua nút kiểm tra xám, không tự gán. Bản gốc cũng không ghi loại kết (True/Bad/…).
* **Cảnh S04 không có lựa chọn;** 3A (tiếp quản hồ sơ tài chính) và 3B (Thảo Nhi tự quyết) chưa được thể hiện khác nhau trong S04.
* **Chi tiết gài chưa trả:** "trưởng phòng nhân sự" nhắc ở phần tóm tắt nhưng không có nhân vật/shot nào; "ba ghế phía hội đồng" nhưng chỉ có Phó giám đốc và Thảo Nhi; nguyên nhân chi nhánh thua lỗ dù báo cáo đẹp không được giải; bản gốc hồ sơ mà Thảo Nhi nhắc giữ lại không được dùng.
* **Chuyển cảnh S02 → S03:** 2A (rút thẻ trên bàn) và 2B (gọi nội bộ) đều nhảy sang hành lang với đoàn trợ lý; bản gốc chưa ghi cách ra khỏi phòng.
* **Thời lượng:** 4 cảnh × 25s ≈ 100s (+ kết); dưới gợi ý ≥ 180s. Chưa có kết chết sớm nên lựa chọn chưa có rủi ro thật.
* **Prompt AI** của bản gốc được giữ ở cuối trang, không dùng cho dựng hình ở Mức 1.

### Prompt AI (bản gốc, giữ nguyên)

**Anchor:** Frosted-glass corporate interview room in morning, rectangular meeting table, three interviewer chairs, single applicant chair opposite, water pitcher on corner, glass door behind, crisp cool white office lighting, grey-white-pale blue palette, workplace twist FMV style, consistent characters: calm disguised Chairman in simple worn shirt with canvas crossbody bag, arrogant branch vice-director in shiny suit with gold watch, honest young note-taker woman in crisp white shirt with clipboard.

**S01:** Wide shot of interview room with disguised man sitting straight opposite arrogant vice-director while quiet woman takes notes in corner, medium shot of vice-director tossing resume aside smugly, close-up of note-taker sliding water glass gently.

**S02:** Medium shot of vice-director lowering voice to demand hiring bribe, close-up of tiny recording pen indicator blinking subtly in applicant's pocket, close-up of applicant's faint knowing smirk.

**S03:** Wide shot in bright glass hallway outside interview room as elevator opens and black-suited assistants bow to disguised man, medium shot of vice-director freezing in shock, close-up of man appointing shocked note-taker as acting branch director.

**S04:** Wide shot inside high-floor branch director office in bright daylight overlooking city, old vice-director leaving quietly, close-up of new director badge placed neatly on big desk, slow wide hold.

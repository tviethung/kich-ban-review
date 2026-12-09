# KỊCH BẢN PHÂN NHÁNH — ÁC NỮ KHÔNG ĐÒI LÀM CHÍNH DIỆN

> Chuyển 1:1 từ `C:\Users\Administrator\phanh.kich ban fmv\Ác Nữ Không Đòi Làm Chính Diện (Phả.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn hay kết (ngoại lệ: 1 cờ + điều kiện kết cục do biên tập bổ sung theo yêu cầu, xem Ghi chú). Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: Ác Nữ Không Đòi Làm Chính Diện (Phản diện nữ sắc sảo – Đạp lên âm mưu – Tự lập vương)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật Việt (Tịch Lan) |
| Thể loại · cơ chế | Phản diện nữ sắc sảo – Đạp lên âm mưu – Tự lập vương · Tịch Lan bị gán mác "ác nữ" trong giới thượng lưu, dùng sự lạnh lùng và quyền lực riêng để bẻ gãy mọi âm mưu nhắm vào mình |
| Chế độ trạng thái | `free` (1 cờ do biên tập bổ sung để gắn điều kiện kết cục; bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng tiệc / Sảnh lounge tối — đêm dạ tiệc (S01, S02) · B: Hành lang / Ban công tầng cao (S03) · C: Sảnh lớn / Xe sang chờ sẵn (S04) |
| Nhân vật | `tich_lan` Tịch Lan (đầm/vest đỏ rượu hoặc đen quyền lực, trang sức tối giản sắc nét) · `ke_ham_hai` Kẻ hãm hại (trang phục sáng màu, vẻ mặt giả vờ đáng thương) · `tro_ly` Trợ lý (vest tối màu, tác phong nhanh gọn) |
| Cờ | `cat_dut_ke_hai_minh` = TỊCH LAN ĐÃ CẮT ĐỨT: đặt ở lựa chọn 3A, đọc ở nút kiểm tra trước kết cục (không có cờ = đã chọn 3B). Bản gốc không có cờ; đây là điều kiện biên tập bổ sung |
| Kết cục | `END_AC_NU_KHOI_DONG` · `END_KHONG_CAN_AI_THUONG` (bản gốc liệt kê hai kết, chưa ghi loại và chưa ghi điều kiện; điều kiện đã bổ sung: 3A → `END_KHONG_CAN_AI_THUONG`, 3B → `END_AC_NU_KHOI_DONG`) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Phòng tiệc / Sảnh lounge tối, đêm dạ tiệc"] --> C1{"LỰA CHỌN 1: rẽ nhánh sang S02"}
    C1 -->|"1A · Bóc trần màn kịch yếu đuối ngay giữa đám đông"| S02["S02 · Đảo chiều dư luận, vẫn tại khu vực lounge"]
    C1 -->|"1B · Không giải thích một lời, tung bằng chứng thẳng vào mặt"| S02
    S02 --> C2{"LỰA CHỌN 2: rẽ nhánh sang S03"}
    C2 -->|"2A · Đẩy kẻ hãm hại vào thế tự thân vận động"| S03["S03 · Không có chỗ cho sự nuông chiều, hành lang / ban công"]
    C2 -->|"2B · Giáng đòn phủ đầu khiến đối phương mất sạch uy tín"| S03
    S03 --> C3{"LỰA CHỌN 3: rẽ nhánh sang S04"}
    C3 -->|"3A · Cắt đứt hoàn toàn mọi liên kết với kẻ hãm hại (đặt cờ TỊCH LAN ĐÃ CẮT ĐỨT)"| S04["S04 · Vương miện của kẻ không cần ai cứu, sảnh lớn / xe sang"]
    C3 -->|"3B · Để lại một lời cảnh cáo trước khi bước đi"| S04
    S04 --> K{"Kiểm tra: cờ TỊCH LAN ĐÃ CẮT ĐỨT?"}
    K -->|"3B · không có cờ"| E_A(["ENDING 1 · Ác Nữ Khởi Động"])
    K -->|"3A · có cờ"| E_B(["ENDING 2 · Không Cần Ai Thương"])
    style K fill:#ddd,stroke:#888,color:#333
```

### Mở đầu / Tóm tắt

Tịch Lan bị gán mác "ác nữ" trong giới thượng lưu vì luôn thẳng tay trừng trị những kẻ giả nhân giả nghĩa. Thay vì thanh minh hay van xin ai yêu thương mình, Tịch Lan dùng chính sự lạnh lùng và quyền lực riêng để bẻ gãy mọi âm mưu nhắm vào cô.

### Tuyến nhân vật

Nhân vật & tạo hình: Tịch Lan (đầm/vest đỏ rượu hoặc đen quyền lực, trang sức tối giản sắc nét), Kẻ hãm hại (trang phục sáng màu, vẻ mặt giả vờ đáng thương), Trợ lý (vest tối màu, tác phong nhanh gọn).

### S01 · Phòng tiệc / Sảnh lounge tối — Đêm dạ tiệc (25s)

**Bối cảnh & neo không gian:** Khu vực lounge sang trọng có bàn cocktail, ly rượu vang đỏ, ghế sofa da và cửa ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng – hổ phách trầm ấm, làm nổi bật sắc đỏ/đen trên trang phục Tịch Lan.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Kẻ hãm hại đang rưng rưng nước mắt trước đám đông, ám chỉ Tịch Lan chèn ép mình.

**Shot 2 (7s · Trung cảnh):** Tịch Lan bước tới đặt ly rượu vang xuống bàn, ánh mắt bình thản.

**Shot 3 (6s · Cận cảnh):** Tiếng ly thủy tinh chạm mặt bàn dứt khoát, không khí lập tức chùng xuống.

**Shot 4 (6s · Cận mặt & thoại):**

**KẺ HÃM HẠI:** "Tịch Lan, chị đừng ép em..."

**TỊCH LAN:** "Cô chưa đủ tư cách để tôi ép."

**[LỰA CHỌN 1: luồng rẽ nhánh sang S02]**

* **1A** · Bóc trần màn kịch yếu đuối ngay giữa đám đông
* **1B** · Không giải thích một lời, tung bằng chứng thẳng vào mặt

→ S02.

### S02 · Đảo chiều dư luận — Vẫn tại khu vực lounge (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn cocktail, ly rượu vang đỏ và không gian xung quanh.

**Ánh sáng & màu sắc:** Đèn tập trung vào Tịch Lan, làm lu mờ vẻ lúng túng của kẻ hãm hại.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Trợ lý bước tới đưa máy tính bảng/tài liệu cho Tịch Lan.

**Shot 2 (6s · Cận cảnh):** Kẻ hãm hại biến sắc khi thấy bằng chứng bị đưa ra ánh sáng.

**Shot 3 (6s · Trung cảnh):** Những người xung quanh đổi thái độ, giãn ra khỏi kẻ hãm hại.

**Shot 4 (6s · Cận mặt & thoại):**

**TỊCH LAN:** "Diễn chưa đủ sâu thì đừng bước vào sân khấu của tôi."

**[LỰA CHỌN 2: luồng rẽ nhánh sang S03]**

* **2A** · Đẩy kẻ hãm hại vào thế tự thân vận động
* **2B** · Giáng đòn phủ đầu khiến đối phương mất sạch uy tín

→ S03.

### S03 · Không có chỗ cho sự nuông chiều — Hành lang / Ban công tầng cao (25s)

**Bối cảnh & neo không gian:** Hành lang kính hoặc ban công nhìn xuống sảnh tiệc, lan can hiện đại, ánh đèn sang trọng.

**Ánh sáng & màu sắc:** Ánh sáng xanh – vàng nhẹ, tạo khoảng lặng sắc lạnh sau màn đối đầu.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Tịch Lan đứng tựa lan can, giọng nói đều và lạnh.

**Shot 2 (7s · Cận cảnh):** Kẻ hãm hại tiến lại níu kéo cơ hội nhưng bị chặn lại.

**Shot 3 (6s · Cận mặt):** Tịch Lan không quay đầu, ánh mắt sắc lẹm.

**Shot 4 (6s · Lia máy ngang):** Nhịp dựng gọn gàng, dứt khoát.

**[LỰA CHỌN 3: luồng rẽ nhánh sang S04]**

* **3A** · Cắt đứt hoàn toàn mọi liên kết với kẻ hãm hại
* **3B** · Để lại một lời cảnh cáo trước khi bước đi

→ S04.

### S04 · Vương miện của kẻ không cần ai cứu — Sảnh lớn / Xe sang chờ sẵn (25s)

**Bối cảnh & neo không gian:** Sảnh lớn sang trọng nối ra khu vực xe đỗ, cửa kính cao sáng đèn.

**Ánh sáng & màu sắc:** Ánh sáng rực rỡ, sắc nét, tôn thần thái độc lập và quyền lực.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Tịch Lan bước đi thẳng lưng giữa sảnh, trợ lý theo sau.

**Shot 2 (6s · Cận cảnh):** Nụ cười nhạt khép lại mọi lời đàm tiếu.

**Shot 3 (6s · Trung cảnh):** Cửa xe mở ra, Tịch Lan bước vào dứt khoát.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình dừng lại trên thế chủ động tuyệt đối.

### CÁC KẾT CỤC

#### END_AC_NU_KHOI_DONG · ENDING 1 – Ác Nữ Khởi Động *(bản gốc chưa ghi loại)*

*Điều kiện (biên tập bổ sung, bản gốc chưa ghi):* không có cờ `cat_dut_ke_hai_minh` (đã chọn 3B).

Ending: END_AC_NU_KHOI_DONG (Tịch Lan bước lên đỉnh cao mới bằng chính thực lực của mình)

#### END_KHONG_CAN_AI_THUONG · ENDING 2 – Không Cần Ai Thương *(bản gốc chưa ghi loại)*

*Điều kiện (biên tập bổ sung, bản gốc chưa ghi):* cờ `cat_dut_ke_hai_minh` (đã chọn 3A).

Ending: END_KHONG_CAN_AI_THUONG (Lạnh lùng, tự do và bất khả xâm phạm).

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, trừ điều kiện kết cục bổ sung)

* **Điều kiện kết cục (biên tập bổ sung theo yêu cầu của chủ bản thảo; bản gốc chưa ghi):** bản gốc chỉ liệt kê `END_KHONG_CAN_AI_THUONG` / `END_AC_NU_KHOI_DONG` ở cuối `S04`. Bản này nối: `3A` → `END_KHONG_CAN_AI_THUONG` (Lạnh lùng, tự do và bất khả xâm phạm), `3B` → `END_AC_NU_KHOI_DONG` (Tịch Lan bước lên đỉnh cao mới bằng chính thực lực của mình), bằng cờ `cat_dut_ke_hai_minh` (đặt ở 3A) và nút kiểm tra xám trước kết cục. Căn cứ: 3A "cắt đứt hoàn toàn mọi liên kết" ↔ "lạnh lùng, tự do và bất khả xâm phạm"; 3B "để lại lời cảnh cáo rồi bước đi" ↔ "bước lên đỉnh cao mới bằng chính thực lực" (cách ghép này là suy luận từ mô tả, bản gốc không nói). Không thêm cảnh, lựa chọn hay kết nào; thoại và shot giữ nguyên. Nếu bạn muốn ghép ngược lại, chỉ cần đổi hai cạnh của nút kiểm tra.
* **Cả ba lựa chọn đều hội tụ và không đổi gì:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; cảnh sau dùng một bản thoại/shot duy nhất, không có cờ, nên các lựa chọn chưa có hậu quả (chỉ mang tính hình thức). Riêng lựa chọn 3 đã quyết định kết cục từ bản này (xem bullet đầu); lựa chọn 1 và 2 vẫn chỉ mang tính hình thức.
* **Lựa chọn không khớp cảnh sau:** `S02` luôn có Trợ lý đưa tài liệu/bằng chứng và Kẻ hãm hại "biến sắc khi thấy bằng chứng", dù 1A chỉ là bóc trần màn kịch (không nhắc bằng chứng); `S03` luôn có cảnh Kẻ hãm hại níu kéo dù 2B làm đối phương "mất sạch uy tín"; 3A (cắt đứt) và 3B (để lại lời cảnh cáo) đi tới cùng một `S04`, không có thoại cảnh cáo nào trên hình.
* **Chi tiết xuất hiện chưa có thiết lập:** "bằng chứng" ở `S02` chưa được nói là gì hay Tịch Lan có từ đâu; Trợ lý chỉ xuất hiện đầu tiên ở `S02`; `S03` và `S04` không có thoại, chỉ có dòng shot.
* **Bản gốc không ghi câu hỏi cho từng lựa chọn:** tiêu đề `[LỰA CHỌN n: luồng rẽ nhánh sang …]` lấy từ dòng "→ S0x" sau mỗi khối lựa chọn; bản gốc dùng "Lựa chọn: 1A (…) / 1B (…) → S02" trên một dòng, tách thành từng gạch đầu dòng. Bản gốc không có dòng phản ứng dưới mỗi lựa chọn.
* **Tên kết cục:** bản gốc chỉ ghi ID; tên hiển thị "Ác Nữ Khởi Động" / "Không Cần Ai Thương" là phục hồi dấu từ ID.
* **Tiêu đề:** tên file .txt bị Windows cắt ("... (Phả"); H1 và dòng tiêu đề lấy từ dòng đầu của nội dung file, phần ngoặc đơn giữ nguyên làm phụ đề trong thẻ tập (Thể loại · cơ chế).
* **Thời lượng:** mọi đường đều 4 cảnh × 25s = 100s; thời lượng cảnh và số giây từng shot giữ nguyên như bản gốc (không sửa).

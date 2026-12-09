# KỊCH BẢN PHÂN NHÁNH — ĐÊM Ở CÂU LẠC BỘ NGẦM

> Chuyển 1:1 từ `C:\Users\Administrator\phanh.kich ban fmv\Đêm Ở Câu Lạc Bộ Ngầm (4 cảnh).txt` sang khung Mức 1. Không thêm cảnh, lựa chọn hay kết (ngoại lệ: 1 cờ + điều kiện kết cục do biên tập bổ sung theo yêu cầu, xem Ghi chú). Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: Đêm Ở Câu Lạc Bộ Ngầm (4 cảnh)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật Việt (Khải Phong, Tuấn) |
| Thể loại · cơ chế | (bản gốc chưa ghi) · Khải Phong phát hiện cánh tay phải Tuấn bắt tay kẻ thù gài bẫy mình trong đêm giao dịch ở câu lạc bộ ngầm |
| Chế độ trạng thái | `free` (1 cờ do biên tập bổ sung để gắn điều kiện kết cục; bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng VIP câu lạc bộ ngầm (S01, S02) · B: Góc phòng VIP / hành lang ngầm, không gian ngầm trung tâm (S03, S04) |
| Nhân vật | `khai_phong` Khải Phong (sơ mi đen/vest tối màu, đồng hồ kim loại, ly rượu whiskey) · `tuan` Tuấn (vest xám, nụ cười giả tạo) · `dan_em` Đàn em (áo khoác tối, thần thái cảnh giác) |
| Cờ | `bat_tuan_goi_lai` = PHONG BẮT TUẤN GỌI LẠI: đặt ở lựa chọn 3A, đọc ở nút kiểm tra trước kết cục (không có cờ = đã chọn 3B). Bản gốc không có cờ; đây là điều kiện biên tập bổ sung |
| Kết cục | `END_ONG_TRUM` · `END_VAN_NO_MAU` (bản gốc liệt kê hai kết, chưa ghi loại và chưa ghi điều kiện; điều kiện đã bổ sung: 3A → `END_VAN_NO_MAU`, 3B → `END_ONG_TRUM`) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Phòng VIP câu lạc bộ ngầm, bàn rượu tối"] --> C1{"LỰA CHỌN 1: rẽ nhánh sang S02"}
    C1 -->|"1A · Khống chế Tuấn ngay tại bàn"| S02["S02 · Kẻ phản bội lộ mặt, vẫn tại phòng VIP"]
    C1 -->|"1B · Giả vờ say, đẩy ngược vấn đề mật mã"| S02
    S02 --> C2{"LỰA CHỌN 2: rẽ nhánh sang S03"}
    C2 -->|"2A · Ép Tuấn khai ra kẻ đứng sau"| S03["S03 · Đối chất căng thẳng, góc phòng VIP và hành lang ngầm"]
    C2 -->|"2B · Ra lệnh xử lý theo luật ngầm"| S03
    S03 --> C3{"LỰA CHỌN 3: rẽ nhánh sang S04"}
    C3 -->|"3A · Bắt Tuấn gọi lại cho kẻ đứng sau (đặt cờ PHONG BẮT TUẤN GỌI LẠI)"| S04["S04 · Luật ngầm, trung tâm không gian ngầm"]
    C3 -->|"3B · Tước toàn bộ quyền lực và đàn em của Tuấn"| S04
    S04 --> K{"Kiểm tra: cờ PHONG BẮT TUẤN GỌI LẠI?"}
    K -->|"3B · không có cờ"| E_A(["ENDING 1 · Ông Trùm"])
    K -->|"3A · có cờ"| E_B(["ENDING 2 · Vẫn Nợ Máu"])
    style K fill:#ddd,stroke:#888,color:#333
```

### Mở đầu / Tóm tắt

Khải Phong là trùm ngầm giao toàn bộ lô hàng và mật mã két sắt cho cánh tay phải Tuấn. Trong đêm giao dịch ở câu lạc bộ ngầm, Phong phát hiện Tuấn bắt tay kẻ thù gài bẫy mình.

### Tuyến nhân vật

Nhân vật & tạo hình: Khải Phong (sơ mi đen/vest tối màu, đồng hồ kim loại, ly rượu whiskey), Tuấn (vest xám, nụ cười giả tạo), Đàn em (áo khoác tối, thần thái cảnh giác).

### S01 · Phòng VIP câu lạc bộ ngầm — Bàn rượu tối (25s)

**Bối cảnh & neo không gian:** Phòng VIP tối màu với bàn gỗ thấp, ly thủy tinh whiskey, khói mỏng và cửa phòng bọc cách âm ở phía sau.

**Ánh sáng & màu sắc:** Đèn neon đỏ – xanh trầm, ánh sáng hắt ngang tạo bóng đổ sắc nét.

**Shot & góc quay:**

**Shot 1 (6s · Cận cảnh):** Ly rượu đặt xuống bàn, ngón tay Phong gõ nhịp đều.

**Shot 2 (7s · Trung cảnh):** Tuấn rót rượu cười gượng; tiếng bước chân vang lên ngoài cửa.

**Shot 3 (6s · Cận qua vai Tuấn):** Ánh mắt lạnh của Phong khóa chặt vào Tuấn.

**Shot 4 (6s · Cận mặt & thoại):** Phong: "Mật mã đó, mày đưa cho ai?"

**[LỰA CHỌN 1: rẽ nhánh sang S02]**

* **1A** · Khống chế Tuấn ngay tại bàn
* **1B** · Giả vờ say, đẩy ngược vấn đề mật mã

→ S02.

### S02 · Kẻ phản bội lộ mặt — Vẫn tại phòng VIP (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn rượu thấp, cửa phòng VIP và không gian tối trầm.

**Ánh sáng & màu sắc:** Đèn đỏ nhấp nháy nhẹ, tăng độ tương phản trên gương mặt hoảng loạn của Tuấn.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Cửa phòng mở tung nhưng người của Phong đã khóa chặt lối ra.

**Shot 2 (6s · Cận cảnh):** Tuấn lùi lại va vào bàn, ly thủy tinh vỡ trên sàn.

**Shot 3 (6s · Trung cảnh):** Đàn em của Phong bước vào giữ thế áp đảo.

**Shot 4 (6s · Cận mặt & thoại):** Tuấn: "Sao lại là bọn tao bị vây?!"

**[LỰA CHỌN 2: rẽ nhánh sang S03]**

* **2A** · Ép Tuấn khai ra kẻ đứng sau
* **2B** · Ra lệnh xử lý theo luật ngầm

→ S03.

### S03 · Đối chất căng thẳng — Góc phòng VIP / Hành lang ngầm (25s)

**Bối cảnh & neo không gian:** Hành lang/góc khuất ánh đèn đỏ tối, tường bê tông/kim loại, tiếng vang trầm.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen chủ đạo, ánh sáng hắt từ trên cao.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Phong đứng đối diện Tuấn đang bị khống chế.

**Shot 2 (6s · Cận cảnh):** Điện thoại/tín hiệu rung lên, gương mặt Tuấn tái mét.

**Shot 3 (6s · Cận mặt & thoại):** Tuấn: "Tao chỉ muốn một đường sống!" — Phong: "Trong giới này không có chữ nếu."

**Shot 4 (6s · Lia máy ngang):** Không khí căng như dây đàn trước phán quyết.

**[LỰA CHỌN 3: rẽ nhánh sang S04]**

* **3A** · Bắt Tuấn gọi lại cho kẻ đứng sau
* **3B** · Tước toàn bộ quyền lực và đàn em của Tuấn

→ S04.

### S04 · Luật ngầm — Trung tâm không gian ngầm (25s)

**Bối cảnh & neo không gian:** Không gian phòng VIP/hành lang tối rộng, ánh sáng tập trung vào trung tâm.

**Ánh sáng & màu sắc:** Đèn đỏ trầm và ánh sáng hắt lạnh lẽo, tôn nét uy quyền.

**Shot & góc quay:**

**Shot 1 (7s · Góc máy thấp):** Dáng đứng Phong nổi bật giữa khung hình, đàn em đứng hai bên.

**Shot 2 (6s · Trung cảnh):** Tuấn quỳ xuống nền tối, không còn đường lui.

**Shot 3 (6s · Cận cảnh):** Phong giữ biểu cảm lạnh tanh, không dao động.

**Shot 4 (6s · Toàn cảnh chậm):** Phong quay lưng bước đi, khép lại cảnh.

### CÁC KẾT CỤC

#### END_ONG_TRUM · ENDING 1 – Ông Trùm *(loại: bản gốc chưa ghi)*

*Điều kiện (biên tập bổ sung, bản gốc chưa ghi):* không có cờ `bat_tuan_goi_lai` (đã chọn 3B).

Ending: END_ONG_TRUM (Giữ thế thượng phong giữa đàn em)

#### END_VAN_NO_MAU · ENDING 2 – Vẫn Nợ Máu *(loại: bản gốc chưa ghi)*

*Điều kiện (biên tập bổ sung, bản gốc chưa ghi):* cờ `bat_tuan_goi_lai` (đã chọn 3A).

Ending: END_VAN_NO_MAU (Cái kết dứt khoát khép lại sự phản bội).

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, trừ điều kiện kết cục bổ sung)

* **Điều kiện kết cục (biên tập bổ sung theo yêu cầu của chủ bản thảo; bản gốc chưa ghi):** bản gốc chỉ liệt kê `END_VAN_NO_MAU` / `END_ONG_TRUM` ở cuối `S04`. Bản này nối: `3A` → `END_VAN_NO_MAU` (Cái kết dứt khoát khép lại sự phản bội), `3B` → `END_ONG_TRUM` (Giữ thế thượng phong giữa đàn em), bằng cờ `bat_tuan_goi_lai` (đặt ở 3A) và nút kiểm tra xám trước kết cục. Căn cứ: 3B "tước toàn bộ quyền lực và đàn em của Tuấn" ↔ "giữ thế thượng phong giữa đàn em"; 3A "bắt Tuấn gọi lại cho kẻ đứng sau" ↔ "khép lại sự phản bội" (cách ghép này là suy luận từ mô tả, bản gốc không nói). Không thêm cảnh, lựa chọn hay kết nào; thoại và shot giữ nguyên. Nếu bạn muốn ghép ngược lại, chỉ cần đổi hai cạnh của nút kiểm tra.
* **Mọi lựa chọn đều hội tụ và không đổi gì:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; cảnh sau dùng một bản thoại/shot duy nhất, không có cờ, nên các lựa chọn chỉ mang tính hình thức. Riêng lựa chọn 3 đã quyết định kết cục từ bản này (xem bullet trên); lựa chọn 1 và 2 vẫn chỉ mang tính hình thức.
* **Lựa chọn không khớp cảnh sau:** 1B "giả vờ say" không được nhắc ở `S02` (người của Phong đã khóa lối ra, Tuấn hoảng loạn); 3A "bắt Tuấn gọi lại" và 3B "tước quyền lực" đều tới cùng một `S04` (Tuấn quỳ, Phong quay đi), không có hình ảnh cuộc gọi hay việc tước quyền.
* **Chi tiết chưa trả / thiếu thiết lập:** "kẻ thù gài bẫy" và "kẻ đứng sau" không bao giờ được nêu danh tính; lô hàng và két sắt ở phần tóm tắt không xuất hiện trên hình; `S01` Phong hỏi "Mật mã đó, mày đưa cho ai?" trong khi `S02` Tuấn hỏi "Sao lại là bọn tao bị vây?!" (nói "bọn tao" dù không có đồng bọn nào xuất hiện); `S01` Shot 2 có "tiếng bước chân ngoài cửa" nhưng `S02` Shot 1 cửa mở tung và nói là "người của Phong"; `S02` có ly thủy tinh vỡ nhưng `S03`–`S04` không nhắc lại; `S03` dùng "điện thoại/tín hiệu rung" mà chưa có thiết lập trước.
* **Nhân vật Đàn em:** xuất hiện từ `S02` Shot 3 và `S04` Shot 1 nhưng không có thoại; bản gốc không nói số lượng.
* **Bản gốc không ghi câu hỏi cho từng lựa chọn:** tiêu đề `[LỰA CHỌN n: rẽ nhánh sang …]` lấy từ đích "→ S0x" ở dòng `Lựa chọn:` của bản gốc.
* **Tên kết cục:** bản gốc chỉ ghi ID; tên hiển thị "Ông Trùm" / "Vẫn Nợ Máu" là phục hồi dấu từ ID (`VAN_NO_MAU` có thể là "Vẫn Nợ Máu" hoặc "Ván Nợ Máu" — chưa chắc).
* **Thể loại, thị trường:** bản gốc chưa ghi.
* **Thời lượng:** mọi đường đều 4 cảnh × 25s = 100s, thời lượng cảnh và số giây từng shot giữ nguyên như bản gốc.

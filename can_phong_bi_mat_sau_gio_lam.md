# KỊCH BẢN PHÂN NHÁNH — CĂN PHÒNG BÍ MẬT SAU GIỜ LÀM

> Chuyển 1:1 từ `C:\Users\Administrator\phanh.kich ban fmv\Căn Phòng Bí Mật Sau Giờ Làm.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn hay kết (ngoại lệ: 1 cờ + điều kiện kết cục do biên tập bổ sung theo yêu cầu, xem Ghi chú). Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: Căn Phòng Bí Mật Sau Giờ Làm

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật Việt (Hà My, Minh Triết, Thư Kỳ An) |
| Thể loại · cơ chế | (bản gốc chưa ghi thể loại) · Hà My và Minh Triết kết hôn bí mật vì hợp đồng gia đình, cô làm nhân viên quèn để hỗ trợ anh âm thầm; nhân viên mới Thư Kỳ An giả vờ ngây thơ để tiếp cận Minh Triết và chèn ép Hà My |
| Chế độ trạng thái | `free` (1 cờ do biên tập bổ sung để gắn điều kiện kết cục; bản gốc không có cờ) |
| Bối cảnh chính | A: Văn phòng Chủ tịch tầng cao (S01, S02, S03) · B: Cửa văn phòng & hành lang thang máy (S04) |
| Nhân vật | `ha_my` Hà My (sơ mi/chân váy công sở gọn gàng, kẹp tài liệu) · `minh_triet` Minh Triết (vest tối màu, cà vạt chỉnh tề) · `thu_ky_an` Thư Kỳ An (váy công sở sáng màu, cốc cà phê, biểu cảm giả vờ yếu đuối) |
| Cờ | `ha_my_ky_lenh` = HÀ MY ĐÃ KÝ LỆNH: đặt ở lựa chọn 3A, đọc ở nút kiểm tra trước kết cục (không có cờ = đã chọn 3B). Bản gốc không có cờ; đây là điều kiện biên tập bổ sung |
| Kết cục | `END_CHINH_THAT` · `END_NGUOC_TONG_TAI` (bản gốc liệt kê hai kết, chưa ghi loại và chưa ghi điều kiện; điều kiện đã bổ sung: 3A → `END_CHINH_THAT`, 3B → `END_NGUOC_TONG_TAI`) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Văn phòng tối — Phòng Chủ tịch tầng cao"] --> C1{"LỰA CHỌN 1: rẽ nhánh sang S02"}
    C1 -->|"1A · Giơ điện thoại đang quay lại toàn cảnh"| S02["S02 · Lật bài ngửa — Vẫn tại văn phòng Chủ tịch"]
    C1 -->|"1B · Im lặng đặt tờ đơn ly hôn lên bàn trước mặt cả hai"| S02
    S02 --> C2{"LỰA CHỌN 2: rẽ nhánh sang S03"}
    C2 -->|"2A · Vạch trần bộ mặt thật của An trước sự sững sờ của nhân viên"| S03["S03 · Tuyên bố chủ quyền — Trung tâm văn phòng Chủ tịch"]
    C2 -->|"2B · Lạnh lùng tuyên bố hủy mọi ưu ái dành cho An"| S03
    S03 --> C3{"LỰA CHỌN 3: rẽ nhánh sang S04"}
    C3 -->|"3A · Hà My tự tay ký lệnh xử lý An (đặt cờ HÀ MY ĐÃ KÝ LỆNH)"| S04["S04 · Hậu quả / Chốt cảnh — Hành lang thang máy"]
    C3 -->|"3B · Hà My đứng dậy rời đi, để Minh Triết tự giải quyết"| S04
    S04 --> K{"Kiểm tra: cờ HÀ MY ĐÃ KÝ LỆNH?"}
    K -->|"3A · có cờ"| E_A(["ENDING 1 · Chính Thất"])
    K -->|"3B · không có cờ"| E_B(["ENDING 2 · Ngược Tổng Tài"])
    style K fill:#ddd,stroke:#888,color:#333
```

### Mở đầu / Tóm tắt

Hà My và Minh Triết kết hôn bí mật vì hợp đồng gia đình, cô tình nguyện làm nhân viên quèn để hỗ trợ anh âm thầm. Thư Kỳ An — nhân viên mới đầy mưu mô — lại giả vờ ngây thơ để tiếp cận Minh Triết và chèn ép Hà My.

### Tuyến nhân vật

Nhân vật & tạo hình: Hà My (sơ mi/chân váy công sở gọn gàng, kẹp tài liệu), Minh Triết (vest tối màu, cà vạt chỉnh tề), Thư Kỳ An (váy công sở sáng màu, cốc cà phê, biểu cảm giả vờ yếu đuối).

### S01 · Văn phòng tối — Phòng Chủ tịch tầng cao (25s)

**Bối cảnh & neo không gian:** Văn phòng kính lớn nhìn ra thành phố đêm, bàn làm việc lớn ở giữa, bộ sofa da ở góc, ly cà phê đặt cạnh mép bàn.

**Ánh sáng & màu sắc:** Đèn bàn làm việc vàng dịu kết hợp ánh đèn thành phố xanh/trắng qua kính.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Hà My đẩy cửa cầm tập tài liệu bước vào; An đang nghiêng người cạnh bàn làm việc.

**Shot 2 (7s · Trung cảnh):** Cốc cà phê nghiêng đổ lên áo sơ mi Minh Triết, An ngã vào lòng anh.

**Shot 3 (6s · Cận cảnh):** Vệt cà phê sẫm trên áo trắng và gương mặt hoảng hốt giả tạo của An.

**Shot 4 (6s · Trung cảnh & thoại):**

**AN:** "Chị Hà My, sao chị lại đẩy em?" — Hà My đứng yên nhìn thẳng.

**[LỰA CHỌN 1: luồng rẽ nhánh sang S02]**

* **1A** · Giơ điện thoại đang quay lại toàn cảnh
* **1B** · Im lặng đặt tờ đơn ly hôn lên bàn trước mặt cả hai

→ S02.

### S02 · Lật bài ngửa — Vẫn tại văn phòng Chủ tịch (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn làm việc lớn, bộ sofa da và cửa văn phòng phía sau.

**Ánh sáng & màu sắc:** Ánh sáng văn phòng tập trung vào khu vực bàn làm việc, tạo không khí ngột ngạt.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** An định giật điện thoại hoặc xé tờ giấy trên bàn.

**Shot 2 (6s · Cận tay):** Minh Triết giữ chặt cổ tay An, hất ra dứt khoát.

**Shot 3 (6s · Cận biểu cảm):** An biến sắc ngỡ ngàng; Minh Triết ánh mắt nghiêm nghị hướng về Hà My.

**Shot 4 (6s · Trung cảnh & thoại):**

**MINH TRIẾT:** "Đủ rồi. Cô đang làm gì vậy?"

**[LỰA CHỌN 2: luồng rẽ nhánh sang S03]**

* **2A** · Vạch trần bộ mặt thật của An trước sự sững sờ của nhân viên
* **2B** · Lạnh lùng tuyên bố hủy mọi ưu ái dành cho An

→ S03.

### S03 · Tuyên bố chủ quyền — Trung tâm văn phòng Chủ tịch (25s)

**Bối cảnh & neo không gian:** Ghế Chủ tịch sau bàn làm việc lớn, rèm cửa kính cao, không gian rộng và sang trọng.

**Ánh sáng & màu sắc:** Ánh sáng trắng – vàng cân bằng, làm nổi bật khí chất quyền lực.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Minh Triết bước tới kéo Hà My ngồi vào vị trí ghế Chủ tịch.

**Shot 2 (6s · Cận cảnh):** Hà My ngồi vững trên ghế, ánh mắt bình thản mà sắc sảo.

**Shot 3 (6s · Trung cảnh & thoại):**

**MINH TRIẾT:** "Đây mới là bà chủ thực sự của tập đoàn này."

**Shot 4 (6s · Toàn cảnh):** An đứng sững ở góc phòng, không thốt nên lời.

**[LỰA CHỌN 3: luồng rẽ nhánh sang S04]**

* **3A** · Hà My tự tay ký lệnh xử lý An
* **3B** · Hà My đứng dậy rời đi, để Minh Triết tự giải quyết

→ S04.

### S04 · Hậu quả / Chốt cảnh — Cửa văn phòng & Hành lang thang máy (25s)

**Bối cảnh & neo không gian:** Cửa gỗ/kính văn phòng mở ra sảnh thang máy tầng cao.

**Ánh sáng & màu sắc:** Đèn hành lang sáng rõ, tạo cảm giác kết thúc rõ rệt.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** An thu dọn đồ đạc/bị mời rời khỏi khu vực văn phòng.

**Shot 2 (6s · Cận tay):** Chi tiết ký tên hoặc bước chân rời đi dứt khoát.

**Shot 3 (6s · Trung cảnh):** Minh Triết nhìn theo Hà My, sắc mặt đổi hẳn sang dịu dàng hoặc gấp gáp.

**Shot 4 (6s · Toàn cảnh chậm):** Cửa thang máy khép lại.

### CÁC KẾT CỤC

#### END_CHINH_THAT · ENDING 1 – Chính Thất *(bản gốc chưa ghi loại)*

*Điều kiện (biên tập bổ sung, bản gốc chưa ghi):* cờ `ha_my_ky_lenh` (đã chọn 3A).

Ending: END_CHINH_THAT (Hà My ký lệnh sa thải An, Minh Triết dịu dàng lau tay cho vợ)

#### END_NGUOC_TONG_TAI · ENDING 2 – Ngược Tổng Tài *(bản gốc chưa ghi loại)*

*Điều kiện (biên tập bổ sung, bản gốc chưa ghi):* không có cờ `ha_my_ky_lenh` (đã chọn 3B).

Ending: END_NGUOC_TONG_TAI (Hà My quay lưng rời đi, Minh Triết bỏ lại tất cả chạy đuổi theo).

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, trừ điều kiện kết cục bổ sung)

* **Điều kiện kết cục (biên tập bổ sung theo yêu cầu của chủ bản thảo; bản gốc chưa ghi):** bản gốc chỉ liệt kê `END_CHINH_THAT` / `END_NGUOC_TONG_TAI` ở cuối `S04`. Bản này nối: `3A` → `END_CHINH_THAT` (Hà My tự tay ký lệnh sa thải An, Minh Triết dịu dàng lau tay cho vợ), `3B` → `END_NGUOC_TONG_TAI` (Hà My quay lưng rời đi, Minh Triết bỏ lại tất cả chạy đuổi theo), bằng cờ `ha_my_ky_lenh` (đặt ở 3A) và nút kiểm tra xám trước kết cục. Căn cứ: mô tả mỗi kết khớp từng phương án của lựa chọn 3: 3A "Hà My tự tay ký lệnh xử lý An" ↔ "Hà My ký lệnh sa thải An"; 3B "Hà My đứng dậy rời đi" ↔ "Hà My quay lưng rời đi". Không thêm cảnh, lựa chọn hay kết nào; thoại và shot giữ nguyên. Nếu bạn muốn ghép ngược lại, chỉ cần đổi hai cạnh của nút kiểm tra.
* **Mọi lựa chọn đều hội tụ và không đổi gì:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; cảnh sau dùng một bản thoại/shot duy nhất, không có cờ, nên các lựa chọn chỉ mang tính trang trí. Riêng lựa chọn 3 đã quyết định kết cục từ bản này (xem bullet trên); lựa chọn 1 và 2 vẫn chỉ mang tính hình thức.
* **Cảnh sau gộp cả hai nhánh bằng "hoặc":** `S02` Shot 1 "giật điện thoại hoặc xé tờ giấy" (điện thoại chỉ có ở 1A, tờ giấy chỉ có ở 1B); `S04` Shot 1 "thu dọn đồ đạc/bị mời rời", Shot 2 "ký tên hoặc bước chân rời đi", Shot 3 "dịu dàng hoặc gấp gáp" — gộp cả hai hướng kết, bản gốc chưa chọn.
* **Lựa chọn 2A/2B chưa có đối ứng ở cảnh sau:** `S03` không nhắc "vạch trần" hay "hủy ưu ái"; 2A nhắc "nhân viên" nhưng không có nhân viên nào trên hình ở `S01`–`S03`.
* **Chi tiết xuất hiện chưa có chuẩn bị:** "tờ đơn ly hôn" (1B) chưa được nhắc trước đó (bản gốc nói hai người kết hôn bí mật); "điện thoại đang quay" (1A) chưa có trong bối cảnh S01; Minh Triết mặc "vest tối màu" ở tạo hình nhưng `S01` đổ cà phê lên "áo sơ mi/áo trắng".
* **Thông tin chưa nhất quán/chưa trả:** Mở đầu nói Hà My là nhân viên quèn, `S03` mới tiết lộ cô là "bà chủ thực sự của tập đoàn" (bản gốc không giải thích mối nối với "hợp đồng gia đình"); "hợp đồng gia đình" không xuất hiện trên hình; `END_CHINH_THAT` nhắc "lau tay cho vợ" nhưng không có chi tiết lau tay ở `S04`.
* **Lời thoại S01:** bản gốc ghi thoại và hành động trên cùng một dòng (An: "..." — Hà My đứng yên nhìn thẳng); giữ nguyên, chỉ tách người nói cho đúng khung. Tiêu đề bản gốc bị lặp 2 dòng đầu file — chỉ giữ một.
* **Bản gốc không ghi câu hỏi cho từng lựa chọn:** tiêu đề `[LỰA CHỌN n: luồng rẽ nhánh sang …]` lấy từ dòng "→ S0x" sau mỗi khối lựa chọn của bản gốc.
* **Tên kết cục:** bản gốc chỉ ghi ID; tên hiển thị "Chính Thất" / "Ngược Tổng Tài" là phục hồi dấu từ ID (`CHINH_THAT` có thể là "Chính Thất" hoặc "Chính Thật" — chưa chắc).
* **Thời lượng:** mọi đường đều 4 cảnh × 25s = 100s; thời lượng cảnh và số giây từng shot giữ nguyên như bản gốc (dưới gợi ý đường ngắn nhất ≥ 180s). Mỗi nút chỉ có 2 phương án.

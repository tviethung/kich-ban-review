# KỊCH BẢN PHÂN NHÁNH — CUỘC GỌI ĐẾM NGƯỢC Ở PHÒNG ĐIỀU HÀNH

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Cuộc Gọi Đếm Ngược Ở Phòng Điều Hàn.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Giật gân / Hành động tâm lý – 5 phút khóa cửa – Twist kẻ đứng sau · Một tòa trung tâm dữ liệu tài chính bị khóa chặt toàn bộ cửa từ xa và hệ thống báo động kích hoạt đếm ngược 5 phút trước khi toàn bộ hồ sơ bị xóa vĩnh viễn. Chuyên viên an ninh Khải Vũ phải cùng người quản lý ca trực Đình Phong tìm ra mã khóa thủ công ngay trong căn phòng đang dần cạn oxy/dữ liệu |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng điều hành trung tâm (dãy màn hình lớn hiển thị bộ đếm ngược, bàn điều khiển trung tâm có bảng phím mã hóa và cốc nước, cửa kính/cửa khóa từ dày phía sau; S04 cửa mở ra hành lang sáng đèn bên ngoài) |
| Nhân vật | `khai_vu` Khải Vũ (chuyên viên an ninh; áo khoác kỹ thuật/sơ mi tối màu, thẻ an ninh, ánh mắt nhanh nhạy và lý trí) · `dinh_phong` Đình Phong (người quản lý ca trực; áo sơ mi/vest tối màu xắn tay áo, vẻ mặt căng thẳng giả tạo nhưng luôn hướng Khải Vũ vào bảng điều khiển) · Kỹ thuật viên/Giám sát (xuất hiện ngắn qua màn hình/cửa kính) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_BAO_TOAN_DU_LIEU` (bản gốc chưa ghi điều kiện) · `END_KE_GIAT_DAY_SA_BAY` (bản gốc chưa ghi điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng điều hành · Đồng hồ đếm ngược bật sáng · cửa khóa từ sập đóng · Đình Phong giục giải mã"] --> C1{"LỰA CHỌN 1"}
    C1 -->|"1A · Bẻ gãy chuỗi lệnh xóa dữ liệu trên bảng điều khiển chính"| S2["S02 · Dấu vết trên nhật ký hệ thống · Khải Vũ rút thiết bị lưu trữ dự phòng"]
    C1 -->|"1B · Kiểm tra nhật ký tài khoản quản trị gần mình nhất"| S2
    C1 -->|"1C · Ngắt kết nối mạng cục bộ để làm chậm đồng hồ"| S2
    S2 --> C2{"LỰA CHỌN 2"}
    C2 -->|"2A · Khóa chặt quyền truy cập của Đình Phong"| S3["S03 · TWIST kẻ cài lệnh lộ diện · lệnh xóa bị chặn · Đình Phong lạnh lùng chặn bàn điều khiển"]
    C2 -->|"2B · Chuyển hướng dữ liệu sang máy chủ dự phòng bên ngoài"| S3
    C2 -->|"2C · Đặt câu hỏi gài bẫy để Đình Phong tự thừa nhận"| S3
    S3 --> C3{"LỰA CHỌN 3"}
    C3 -->|"3A · Kích hoạt mã mở cửa khẩn cấp, gọi lực lượng an ninh"| S4["S04 · Đèn xanh an toàn bật sáng · cửa khóa từ mở · dữ liệu được bảo toàn"]
    C3 -->|"3B · Khóa luôn lối thoát của Đình Phong trong phòng"| S4
    C3 -->|"3C · Lưu bằng chứng lên hệ thống công khai trước khi mở cửa"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"bản gốc chưa ghi điều kiện"| E_BT(["ENDING 1 · Bảo Toàn Dữ Liệu"])
    K -->|"bản gốc chưa ghi điều kiện"| E_KG(["ENDING 2 · Kẻ Giật Dây Sa Bẫy"])
    style K fill:#ddd,stroke:#888,color:#333
```

---

### Tuyến nhân vật
**Nhân vật & tạo hình:** Khải Vũ (áo khoác kỹ thuật/sơ mi tối màu, thẻ an ninh, ánh mắt nhanh nhạy và lý trí), Đình Phong (áo sơ mi/vest tối màu xắn tay áo, vẻ mặt căng thẳng giả tạo nhưng luôn hướng Khải Vũ vào bảng điều khiển), Kỹ thuật viên/Giám sát (xuất hiện ngắn qua màn hình/cửa kính).

**Mở đầu / Tóm tắt:** Một tòa trung tâm dữ liệu tài chính bị khóa chặt toàn bộ cửa từ xa và hệ thống báo động kích hoạt đếm ngược 5 phút trước khi toàn bộ hồ sơ bị xóa vĩnh viễn. Chuyên viên an ninh — Khải Vũ — phải cùng người quản lý ca trực — Đình Phong — tìm ra mã khóa thủ công ngay trong căn phòng đang dần cạn oxy/dữ liệu.

**Twist cốt lõi:** Không có hacker bên ngoài tấn công hệ thống — chính Đình Phong là người đã cài mã đếm ngược từ trước để xóa dấu vết tham ô của bản thân, và cố tình tạo ra cảm giác "cùng nhau tìm cách cứu dữ liệu" để Khải Vũ vô tình mở khóa quyền truy cập cuối cùng cho hắn.

### S01 · Phòng điều hành trung tâm — Đồng hồ đếm ngược bật sáng (25s)
**Bối cảnh & neo không gian:** Phòng điều hành có dãy màn hình lớn hiển thị bộ đếm ngược, bàn điều khiển trung tâm đặt bảng phím mã hóa và cốc nước, cửa kính/cửa khóa từ dày ở phía sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh lam – đỏ cảnh báo từ màn hình hắt thẳng lên gương mặt và bàn tay hai nhân vật; tông xanh công nghệ – đỏ báo động – đen kim loại.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng điều hành chìm trong ánh đèn cảnh báo; đồng hồ đếm ngược nhấp nháy trên màn hình lớn khi cửa khóa từ sập đóng.

**Shot 2 (7s · Trung cảnh):** Đình Phong chạy tới bàn điều khiển, giọng gấp gáp chỉ vào bảng mã hóa yêu cầu Khải Vũ giải mã ngay.

**Shot 3 (6s · Cận cảnh):** Bàn tay Khải Vũ gõ nhanh trên bàn phím, ánh mắt quan sát kỹ từng dòng mã lệnh đang chạy.

**Shot 4 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Chỉ còn vài phút nữa là toàn bộ dữ liệu bị xóa sạch! Nhanh lên, Khải Vũ!"

**KHẢI VŨ:** "Lệnh xóa này không đến từ bên ngoài. Nó được kích hoạt bằng tài khoản quản trị nội bộ."

**[LỰA CHỌN 1]**
* **1A** · Bẻ gãy chuỗi lệnh xóa dữ liệu ngay trên bảng điều khiển chính
* **1B** · Kiểm tra nhật ký tài khoản quản trị đang đứng gần mình nhất
* **1C** · Ngắt kết nối mạng cục bộ để làm chậm đồng hồ đếm ngược

→ `S02`.

### S02 · Dấu vết trên nhật ký hệ thống — Vẫn tại phòng điều hành (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn điều khiển trung tâm, bảng phím mã hóa, màn hình đếm ngược và cửa khóa từ phía sau.

**Ánh sáng & màu sắc:** Ánh sáng đỏ – xanh nhấp nháy mạnh hơn khi thời gian rút ngắn, làm rõ sự căng thẳng đối đầu giữa hai người.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Khải Vũ xoay màn hình phụ về phía mình, đối chiếu dấu vân tay/mã xác thực của lần can thiệp đầu tiên.

**Shot 2 (6s · Cận cảnh):** Đình Phong khựng lại một nhịp khi thấy Khải Vũ nhìn thẳng vào thông số tài khoản quản trị, vội vàng tìm cách đánh lạc hướng.

**Shot 3 (6s · Trung cảnh):** Khải Vũ không làm theo lời dẫn của Đình Phong mà rút thẻ/thiết bị lưu trữ dự phòng ra khỏi khe cắm.

**Shot 4 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Cậu đang làm gì thế?! Đưa mã xác thực đây nếu muốn cứu hệ thống!"

**KHẢI VŨ:** "Cứu hệ thống, hay giúp anh xóa sạch hồ sơ chuyển tiền đêm qua?"

**[LỰA CHỌN 2]**
* **2A** · Khóa chặt quyền truy cập của Đình Phong ngay trên bàn điều khiển
* **2B** · Chuyển hướng dữ liệu sang máy chủ dự phòng an toàn bên ngoài
* **2C** · Đặt câu hỏi gài bẫy để Đình Phong tự thừa nhận lý do cài lệnh

→ `S03`.

### S03 · TWIST KẺ CÀI LỆNH LỘ DIỆN — Khu vực cửa khóa từ & bảng điều khiển (25s)
**Bối cảnh & neo không gian:** Cửa khóa từ dày có đèn báo trạng thái và bàn điều khiển trung tâm dưới ánh đèn cảnh báo đang chuyển màu.

**Ánh sáng & màu sắc:** Ánh đèn cảnh báo xanh – đỏ tương phản gắt trên gương mặt hai nhân vật khi chân tướng phơi bày.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Khi lệnh xóa bị chặn đứng, Đình Phong đổi thái độ từ sốt ruột sang lạnh lùng, tiến tới chặn trước bàn điều khiển.

**Shot 2 (7s · Cận cảnh):** Gương mặt Khải Vũ đanh lại khi nhận ra Đình Phong chính là người tạo ra cuộc đếm ngược giả này.

**Shot 3 (6s · Cận vật thể):** Màn hình hiển thị thông báo "Hệ thống đã được bảo toàn — Đã ghi nhận hành vi can thiệp trái phép".

**Shot 4 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Cậu tưởng phá được lệnh xóa là xong sao? Cửa phòng vẫn đang khóa!"

**KHẢI VŨ:** "Anh quên mất rằng người giữ mã mở cửa khẩn cấp chính là tôi."

**[LỰA CHỌN 3]**
* **3A** · Kích hoạt mã mở cửa khẩn cấp và gọi lực lượng an ninh can thiệp
* **3B** · Khóa luôn lối thoát của Đình Phong bên trong phòng điều hành
* **3C** · Lưu toàn bộ bằng chứng lên hệ thống công khai trước khi mở cửa

→ `S04`.

### S04 · Đèn xanh an toàn bật sáng — Phòng điều hành sau biến cố (25s)
**Bối cảnh & neo không gian:** Phòng điều hành khi đèn báo chuyển sang màu xanh ổn định, cửa khóa từ mở ra hành lang sáng đèn bên ngoài, bàn điều khiển gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng xanh trắng ổn định thay thế ánh đỏ cảnh báo, khép lại cuộc đấu trí căng thẳng.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Cửa khóa từ bật mở; ánh đèn hành lang tràn vào phòng điều hành khi toàn bộ dữ liệu được bảo toàn.

**Shot 2 (6s · Trung cảnh):** Đình Phong đứng lặng trong thế bị cô lập khi lực lượng an ninh xuất hiện ở cửa.

**Shot 3 (6s · Cận cảnh):** Khải Vũ rút thiết bị lưu trữ an toàn, ánh mắt điềm tĩnh và dứt khoát.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trên màn hình báo trạng thái an toàn.

### CÁC KẾT CỤC

#### END_BAO_TOAN_DU_LIEU · ENDING 1 – Bảo Toàn Dữ Liệu *(bản gốc chưa ghi loại)*
Khải Vũ bẻ gãy âm mưu xóa chứng cứ và giữ trọn hệ thống an toàn.

#### END_KE_GIAT_DAY_SA_BAY · ENDING 2 – Kẻ Giật Dây Sa Bẫy *(bản gốc chưa ghi loại)*
Kẻ đứng sau bị lật mặt ngay tại phòng điều hành, mở ra cuộc điều tra lớn hơn.

---

### Ghi chú lệch chuẩn
* **Lựa chọn 1, 2 và 3 không đổi nhánh:** cả ba nút đều dồn về cảnh kế tiếp (`S02`, `S03`, `S04`), không có cảnh con và không có cờ. Kết chỉ còn hai và bản gốc không nói lựa chọn nào dẫn tới kết nào.
* **Kết cục chưa có điều kiện:** bản gốc liệt kê `END_BAO_TOAN_DU_LIEU` và `END_KE_GIAT_DAY_SA_BAY` nhưng không ghi lựa chọn/cờ nào dẫn tới từng kết nên sơ đồ dùng ô "Kiểm tra: bản gốc chưa ghi điều kiện". Bản gốc cũng chưa ghi loại kết (True/Bad…), chưa ghi lời gợi ý chơi lại, kết chưa có nội dung cảnh riêng (S04 là cảnh cuối chung).
* **Hai kết cục gần như chồng nhau:** S04 đã chiếu Đình Phong bị cô lập khi an ninh tới, nên "kẻ đứng sau bị lật mặt" gần với "bảo toàn dữ liệu"; chưa rõ hai kết khác nhau ở điều gì.
* **Lựa chọn 3 mô tả lệch với S04:** 3B (khóa Đình Phong trong phòng) và 3C (đưa bằng chứng lên hệ thống công khai trước khi mở cửa) đều dẫn tới cùng S04 "cửa mở, an ninh ở cửa" mà không có cảnh nào phản ánh khác biệt.
* **Chi tiết gài chưa trả:** "căn phòng đang dần cạn oxy" (phần tóm tắt) chưa xuất hiện trên hình · đồng hồ "5 phút" nhưng cảnh ghi 25s mỗi cảnh, chưa nói đồng hồ trong truyện chạy thế nào · "rút thẻ/thiết bị lưu trữ dự phòng" (S02) trả ở S04 nhưng nội dung thiết bị chưa nói · nhân vật Kỹ thuật viên/Giám sát có trong danh sách nhưng không có cảnh nào dùng · thông báo "Hệ thống đã được bảo toàn" ở S03 hiện trước khi người chơi chọn 3A/3B/3C.
* **Thời lượng:** mỗi cảnh ghi ~25s, mọi đường 4 cảnh ≈ 100s (gợi ý trung vị 5 phút, ngắn nhất ≥ 3 phút) — chỉ ghi nhận, chưa sửa.
* **Bối cảnh:** chỉ một bối cảnh chính (phòng điều hành); hành lang ở S04 chỉ là ánh sáng ngoài cửa, chưa tách bối cảnh riêng.
* **Chuỗi 1A–1C:** 1A ("bẻ gãy chuỗi lệnh xóa") đã ngụ ý ngăn lệnh xóa ngay từ S01, nhưng S03 Shot 1 mới là lúc "lệnh xóa bị chặn đứng"; 1B/1C khác 1A về hành động nhưng S02 không phản ánh khác biệt.

### Prompt AI của bản gốc (Kịch bản 33)
**Anchor:** High-security data control room with countdown screens and magnetic lock door, central console with keypad and water glass, glass-metal door behind, flashing blue-red warning lights shifting to steady calm green-white light, tech blue-alert red-dark metal palette, high-tension thriller FMV style, consistent characters: sharp-eyed security specialist in dark technical jacket with badge, tense-turned-cold shift manager in rolled-sleeve dark shirt.

**S01:** Wide shot of control room under flashing warning lights as countdown screen glows and magnetic door locks shut, medium shot of manager rushing to console urging code decryption, close-up of specialist's hands typing rapidly on keypad.

**S02:** Medium shot of specialist turning side monitor to check admin access log, close-up of manager pausing nervously as specialist pulls backup drive from slot, tight tense dialogue.

**S03:** Medium shot as deletion command is blocked and manager shifts to cold confrontation blocking console, close-up of screen showing data preserved and unauthorized access logged, sharp face-off.

**S04:** Wide shot of control room as magnetic door opens to bright hallway and warning lights turn steady green, medium shot of manager isolated as security arrives at door, close-up of specialist holding secure drive calmly, slow pullback.

# KỊCH BẢN PHÂN NHÁNH — CA TRỰC CUỐI Ở THÁP QUAN SÁT

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Ca Trực Cuối Ở Tháp Quan Sát (Giật….txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Giật gân / Twist mục đích – Kẻ báo động hóa kẻ điều khiển tín hiệu · Trực đêm tại một trạm quan sát/tháp điều khiển vắng người, Nhật Khang liên tục nhận được các tín hiệu cảnh báo bất thường từ vùng rừng/biển phía xa. Khi cố gắng liên lạc với trung tâm chính, Khang phát hiện mọi tín hiệu cảnh báo đều xuất phát từ chính thiết bị điều khiển bên cạnh mình. |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng điều khiển tháp quan sát (S01, S02, S04) · B: Hành lang / cầu thang tháp quan sát (S03) |
| Nhân vật | Nhật Khang (áo khoác kỹ thuật/len tối màu, tai nghe/bộ đàm) · Người liên lạc / Đồng ca (trang phục trực ca tối màu, giọng nói điềm tĩnh qua máy) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_BAO_VE_TRAM_DIEU_KHIEN` · `END_DAU_MOI_BI_MAT` (bản gốc chưa ghi loại và điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · 01:40: Phòng điều khiển · tín hiệu cảnh báo khẩn qua bộ đàm: Tín hiệu đang tiến gần hơn"] --> C1{"LỰA CHỌN 1"}
    C1 -->|"1A · Kiểm tra nguồn phát tín hiệu trên bảng điều khiển"| S2
    C1 -->|"1B · Đáp lại bộ đàm để dò thêm thông tin"| S2
    S2["S02 · A: Tọa độ cảnh báo trùng vị trí trong trạm · nhật ký hiện dấu can thiệp thủ công · Không có thứ gì ở ngoài kia cả"] --> C2{"LỰA CHỌN 2"}
    C2 -->|"2A · Khóa chặt hệ thống, giữ nguyên vị trí"| S3
    C2 -->|"2B · Lật ngược tín hiệu, gửi cảnh báo về trung tâm"| S3
    S3["S03 · B: Người đồng ca lộ mặt ở hành lang · Chỉ cần cậu rời bàn điều khiển một phút"] --> C3{"LỰA CHỌN 3"}
    C3 -->|"3A · Khống chế, vô hiệu hóa thiết bị điều khiển phụ"| S4
    C3 -->|"3B · Dùng ghi âm/kết nối dự phòng ghi lời thú nhận"| S4
    S4["S04 · A: Bình minh trên tháp · thiết bị phụ nằm yên · đường truyền an toàn"] --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"chưa ghi điều kiện"| E_A(["ENDING 1 · Bảo Vệ Trạm Điều Khiển"])
    K -->|"chưa ghi điều kiện"| E_B(["ENDING 2 · Đầu Mối Bí Mật"])
    style K fill:#eeeeee,stroke:#888888
```

---

### Tuyến nhân vật
* **Nhật Khang:** áo khoác kỹ thuật/len tối màu, tai nghe/bộ đàm, ánh mắt tập trung và cảnh giác.
* **Người liên lạc / Đồng ca:** trang phục trực ca tối màu, giọng nói điềm tĩnh qua máy, xuất hiện ở cao trào với thần thái tính toán.

**Twist cốt lõi:** Không có mối đe dọa nào từ bên ngoài đang tiến tới — người đồng ca/người liên lạc từ xa chính là kẻ tạo ra chuỗi cảnh báo giả để ép Khang rời khỏi vị trí điều khiển.

---

### S01 · Phòng điều khiển tháp quan sát — 01:40 sáng (25s)
**Bối cảnh & neo không gian:** Phòng điều khiển hình bán nguyệt có khung kính lớn nhìn ra màn đêm, bàn điều khiển đặt dãy màn hình sáng đèn, ly nước và cửa ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh lam – trắng từ các màn hình điều khiển hắt lên gương mặt và bàn phím, phần còn lại chìm trong bóng đêm; tông xanh điều khiển – đen – xám kim loại.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Phòng điều khiển vắng lặng về đêm; Nhật Khang ngồi trước dãy màn hình đang nhấp nháy tín hiệu.

Shot 2 (7s · Trung cảnh): Bộ đàm/máy liên lạc vang lên cảnh báo khẩn, yêu cầu Khang kiểm tra khu vực ngoài tháp.

Shot 3 (6s · Cận cảnh): Ngón tay Nhật Khang lướt trên bảng điều khiển, đối chiếu thông số tín hiệu trên màn hình.

Shot 4 (6s · Cận mặt & thoại): **Giọng qua bộ đàm:** "Tín hiệu đang tiến gần hơn, kiểm tra ngay!" — Nhật Khang cau mày nhìn biểu đồ lạ.

**[LỰA CHỌN 1]**
* **1A** · Kiểm tra nguồn phát của tín hiệu ngay trên bảng điều khiển → `S02`
* **1B** · Đáp lại bộ đàm để dò thêm thông tin từ người ở đầu dây bên kia → `S02`

### S02 · Tín hiệu từ bên trong — Vẫn tại phòng điều khiển (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn điều khiển có dãy màn hình sáng đèn, khung kính đêm và cửa ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh từ màn hình rọi rõ sự thay đổi biểu cảm trên gương mặt Nhật Khang khi phát hiện điểm bất thường.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Nhật Khang đổi chế độ hiển thị, nhận ra tọa độ cảnh báo trùng khớp với vị trí ngay trong phòng/trạm.

Shot 2 (6s · Cận cảnh): Dòng thông báo/nhật ký hệ thống trên màn hình hiện lên dấu hiệu can thiệp thủ công.

Shot 3 (6s · Trung cảnh): Nhật Khang tháo nhẹ một bên tai nghe, ánh mắt sắc bén nhìn về phía cửa ra vào.

Shot 4 (6s · Cận mặt & thoại): **Nhật Khang:** "Không có thứ gì ở ngoài kia cả." — Đầu dây bên kia khựng lại: "Cậu nhận ra nhanh hơn tôi nghĩ."

**[LỰA CHỌN 2]**
* **2A** · Khóa chặt hệ thống điều khiển và giữ nguyên vị trí → `S03`
* **2B** · Lật ngược tín hiệu để gửi cảnh báo ngược lại về trung tâm → `S03`

### S03 · TWIST KẺ GIẬT DÂY LỘ MẶT — Hành lang / Cầu thang tháp quan sát (25s)
**Bối cảnh & neo không gian:** Hành lang hẹp và cầu thang sắt/bê tông nối từ phòng điều khiển xuống tầng dưới, đèn khẩn cấp xanh nhạt dọc lối đi.

**Ánh sáng & màu sắc:** Ánh đèn khẩn cấp xanh – trắng lạnh lẽo tạo bóng đổ sắc nét khi cuộc đối đầu diễn ra.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Cửa phòng điều khiển mở ra; Người đồng ca xuất hiện ở lối đi với vẻ điềm tĩnh, tay cầm thiết bị điều khiển phụ.

Shot 2 (7s · Cận cảnh): Gương mặt Nhật Khang đanh lại khi ghép nối toàn bộ lý do của ca trực bất thường này.

Shot 3 (6s · Toàn cảnh): Góc máy lia dọc cầu thang/hành lang, nhấn mạnh sự cô lập của tháp quan sát giữa đêm.

Shot 4 (6s · Cận mặt & thoại): **Người đồng ca:** "Chỉ cần cậu rời khỏi bàn điều khiển một phút, mọi thứ sẽ xong." — **Nhật Khang:** "Tiếc là tôi chưa bao giờ rời đi."

**[LỰA CHỌN 3]**
* **3A** · Chủ động khống chế và vô hiệu hóa thiết bị điều khiển phụ → `S04`
* **3B** · Dùng hệ thống ghi âm/kết nối dự phòng để ghi lại toàn bộ lời thú nhận → `S04`

### S04 · Ánh sáng bình minh trên tháp — Phòng điều khiển lúc rạng sáng (25s)
**Bối cảnh & neo không gian:** Phòng điều khiển khi ánh sáng bình minh bắt đầu hửng qua khung kính lớn, bàn điều khiển hoạt động ổn định và nhật ký đã lưu.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh nhạt – vàng dịu hòa với đèn bảng điều khiển, khép lại ca trực căng thẳng.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Ánh sáng ban mai chiếu qua khung kính; Nhật Khang ngồi vững trước bàn điều khiển.

Shot 2 (6s · Trung cảnh): Thiết bị điều khiển phụ nằm yên trên bàn sau khi bị vô hiệu hóa.

Shot 3 (6s · Cận cảnh): Ánh mắt Nhật Khang tỉnh táo, dứt khoát khi xác nhận đường truyền đã an toàn.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định khi bình minh sáng rõ ngoài khung kính.

→ `END_BAO_VE_TRAM_DIEU_KHIEN` / `END_DAU_MOI_BI_MAT` (bản gốc chưa ghi điều kiện).

---

### CÁC KẾT CỤC

#### END_BAO_VE_TRAM_DIEU_KHIEN · ENDING 1 – Bảo Vệ Trạm Điều Khiển *(bản gốc chưa ghi loại)*
Nhật Khang bẻ gãy âm mưu can thiệp và giữ vững toàn bộ hệ thống.

#### END_DAU_MOI_BI_MAT · ENDING 2 – Đầu Mối Bí Mật *(bản gốc chưa ghi loại)*
Âm mưu tại tháp bị ngăn chặn nhưng danh tính người đứng sau lớn hơn hé lộ.

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê, không nói lựa chọn nào dẫn tới kết nào → vẽ hình thoi xám "Kiểm tra: bản gốc chưa ghi điều kiện", không tự gán.
* **Cả ba lựa chọn đều hội tụ:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; bản gốc không có cờ nên mọi lựa chọn chỉ mang tính trang trí (checker sẽ báo FAKE/hội tụ).
* **S04 không có lựa chọn;** kết cục không thể suy ra từ 3A/3B (3A có vẻ khớp "bẻ gãy âm mưu", 3B khớp "hé lộ người đứng sau" nhưng bản gốc không ghi).
* **Tên hiển thị của kết cục** (Bảo Vệ Trạm Điều Khiển, Đầu Mối Bí Mật) suy từ mã `END_*`; bản gốc không ghi loại (True/Bad/…).
* **Bối cảnh:** S03 ở hành lang/cầu thang (khác phòng điều khiển) nhưng bản gốc không đặt tên mã bối cảnh; thẻ chỉ ghi A/B theo cảnh.
* **Chi tiết chưa trả:** "vùng rừng/biển phía xa" và "trung tâm chính" không xuất hiện trên hình; 2B "gửi cảnh báo ngược về trung tâm" không có hệ quả riêng; người đồng ca chưa có tên.

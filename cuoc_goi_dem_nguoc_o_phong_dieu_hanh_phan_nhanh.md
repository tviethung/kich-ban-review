# KỊCH BẢN PHÂN NHÁNH — CUỘC GỌI ĐẾM NGƯỢC Ở PHÒNG ĐIỀU HÀNH (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `cuoc_goi_dem_nguoc_o_phong_dieu_hanh.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Trung tâm dữ liệu tài chính tại TP. Hồ Chí Minh, Việt Nam · tiền VND (bản gốc chưa ghi thị trường; chọn tạm khi phân nhánh, đổi được trước khi chuyển game) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Giật gân / Hành động tâm lý – Phòng khóa kín – Twist kẻ đứng sau · Cả tòa nhà bị khóa cửa từ xa, đồng hồ đếm ngược 05:00 trước khi hồ sơ bị xóa vĩnh viễn. Chuyên viên an ninh Khải Vũ phải tìm ra mã khóa thủ công cùng quản lý ca trực Đình Phong — kẻ thật sự cài lệnh xóa. Cái giá: mỗi phút dành cho việc giữ bằng chứng là một phút không dành cho việc phá lệnh; mà không có bằng chứng thì chính Khải Vũ bị ghi nhận là kẻ can thiệp trái phép |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng điều hành trung tâm (dãy màn hình lớn hiển thị bộ đếm ngược, bàn điều khiển trung tâm có bảng phím mã hóa, cốc nước và khe cắm thiết bị lưu trữ dự phòng, cửa khóa từ dày phía sau) · B: Hành lang sáng đèn bên ngoài cửa khóa từ (chỉ dùng ở các kết cục) |
| Nhân vật | `khai_vu` Khải Vũ (chuyên viên an ninh; áo khoác kỹ thuật/sơ mi tối màu, thẻ an ninh, ánh mắt nhanh nhạy và lý trí) · `dinh_phong` Đình Phong (người quản lý ca trực; áo sơ mi/vest tối màu xắn tay áo, vẻ mặt căng thẳng giả tạo nhưng luôn hướng Khải Vũ vào bảng điều khiển) · `thu_ha` Thu Hà (kỹ thuật viên trực ở phòng giám sát tầng dưới; chỉ hiện trong cửa sổ video trên màn hình phụ, tai nghe, mắt thâm vì thức khuya) |
| Cờ | `ban_sao_nhat_ky=true` — BẢN SAO NHẬT KÝ: đặt ở 2B hoặc 3A, đọc ở 5A, 5B, 5C (khóa nút 5C) — gợi ý khóa: "Cậu chưa có bản sao nhật ký nào để đưa lên" / "No backup copy of the log exists yet" · `phong_lo_loi=true` — PHONG LỠ LỜI: đặt ở 4B, đọc ở 5B và 5C (ô Kiểm tra quyết định kết) |
| Cờ là gì? | **BẢN SAO NHẬT KÝ:** Khải Vũ đã cắm thiết bị lưu trữ dự phòng vào cổng phụ để nó chép song song mọi nhật ký hệ thống (kể cả ghi âm micro phòng) mà Đình Phong, dù là quản lý, không với tới. **PHONG LỠ LỜI:** Đình Phong bị gài bẫy và tự buột miệng nói ra cuộc chuyển tiền còn có người khác ký; câu nói này nằm trong ghi âm micro phòng — chỉ còn giá trị khi có BẢN SAO NHẬT KÝ giữ nó khỏi tay Phong |
| Kết cục | `END_KE_GIAT_DAY_SA_BAY` (True — cần BẢN SAO + LỠ LỜI) · `END_BAO_TOAN_DU_LIEU` (Bittersweet — có BẢN SAO nhưng thiếu LỠ LỜI, hoặc chọn mở cửa gọi an ninh ngay) · `END_LENH_CAN_THIEP_TRAI_PHEP` (Bad — không có BẢN SAO) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Đồng hồ đếm ngược bật sáng, cửa khóa từ sập, Đình Phong giục giải mã"] --> C1{"LỰA CHỌN 1: Ra tay hay soi dấu vết?"}
    C1 -->|"1A · Bẻ gãy chuỗi lệnh xóa ngay trên bảng điều khiển chính"| S2A["S02_A · A · Lệnh xóa tự dựng lại, Thu Hà báo không có kẻ xâm nhập từ ngoài"]
    C1 -->|"1B · Kiểm tra nhật ký tài khoản quản trị gần mình nhất"| S2B["S02_B · A · Nhật ký chỉ về thẻ ca trực của Đình Phong, Phong đánh lạc hướng"]
    S2A --> C2{"LỰA CHỌN 2: Cắt mạng hay giữ bằng chứng?"}
    C2 -->|"2A · Ngắt kết nối mạng cục bộ để làm chậm đồng hồ"| S2C["S02_C · A · Mạng cục bộ bị cắt, Thu Hà mất liên lạc, đồng hồ chậm lại"]
    C2 -->|"2B · Rút thiết bị dự phòng, cắm cổng phụ chép song song nhật ký (đặt cờ BẢN SAO NHẬT KÝ)"| S2D["S02_D · A · Thiết bị dự phòng bắt đầu chép nhật ký và ghi âm, Phong liếc đèn xanh"]
    S2C --> S3["S03 · A · TWIST kẻ cài lệnh lộ diện, lệnh xóa bị chặn, Đình Phong chắn bàn điều khiển"]
    S2D --> S3
    S2B --> C3{"LỰA CHỌN 3: Chép lại hay chuyển đi?"}
    C3 -->|"3A · Cắm thiết bị dự phòng vào cổng phụ chép song song nhật ký (đặt cờ BẢN SAO NHẬT KÝ)"| S2D
    C3 -->|"3B · Chuyển hướng dữ liệu sang máy chủ dự phòng của công ty"| S2E["S02_E · A · Dữ liệu đẩy sang máy chủ công ty, Phong chen vào xác nhận bằng thẻ"]
    S2E --> S3
    S3 --> C4{"LỰA CHỌN 4: Chặn quyền hay gài bẫy?"}
    C4 -->|"4A · Khóa chặt quyền truy cập của Đình Phong ngay trên bàn điều khiển"| S4A["S04_A · A · Phong bị khóa quyền, quay sang tố Khải Vũ can thiệp trái phép"]
    C4 -->|"4B · Đặt câu hỏi gài bẫy để Đình Phong tự thừa nhận (đặt cờ PHONG LỠ LỜI)"| S4B["S04_B · A · Phong mất bình tĩnh, buột miệng nói ra người ký cùng"]
    S4A --> S5["S05 · A · Cửa khóa từ còn đóng, mã khẩn cấp nằm trong tay Khải Vũ"]
    S4B --> S5
    S5 --> C5{"LỰA CHỌN 5: Mở cửa thế nào?"}
    C5 -->|"5A · Kích hoạt mã mở cửa khẩn cấp, gọi an ninh vào ngay"| S6A["S06_A · A · Nhập mã khẩn cấp, Phong lao về phía bàn điều khiển"]
    C5 -->|"5B · Khóa luôn lối thoát của Đình Phong, giữ hắn đến khi an ninh tới"| S6B["S06_B · A · Phong bị nhốt vào phòng lưu trữ, đập cửa kính phụ"]
    C5 -->|"5C · Đưa bản sao lên hệ thống công khai trước khi mở cửa (cần cờ BẢN SAO NHẬT KÝ: đi 2B hoặc 3A)"| S6C["S06_C · A · Bản sao đẩy lên cổng kiểm toán công khai, không rút lại được"]
    S6A --> K1{"Kiểm tra: có BẢN SAO?"}
    S6B --> K2{"Kiểm tra: BẢN SAO và LỠ LỜI?"}
    S6C --> K3{"Kiểm tra: có LỠ LỜI?"}
    K1 -->|"Có BẢN SAO (đi 2B hoặc 3A)"| E_BT(["ENDING 2 · Bảo Toàn Dữ Liệu"])
    K1 -->|"Không có BẢN SAO (đi 2A hoặc 3B)"| E_CT(["ENDING 3 · Lệnh Can Thiệp Trái Phép"])
    K2 -->|"Có cả hai (đi 2B hoặc 3A, và 4B)"| E_KG(["ENDING 1 · Kẻ Giật Dây Sa Bẫy"])
    K2 -->|"Chỉ có BẢN SAO (đi 4A)"| E_BT
    K2 -->|"Không có BẢN SAO (đi 2A hoặc 3B)"| E_CT
    K3 -->|"Có LỠ LỜI (đi 4B)"| E_KG
    K3 -->|"Không có LỠ LỜI (đi 4A)"| E_BT
    style K1 fill:#ddd,stroke:#888,color:#333
    style K2 fill:#ddd,stroke:#888,color:#333
    style K3 fill:#ddd,stroke:#888,color:#333
```

---

### Tuyến nhân vật
**Nhân vật & tạo hình:** Khải Vũ (áo khoác kỹ thuật/sơ mi tối màu, thẻ an ninh, ánh mắt nhanh nhạy và lý trí), Đình Phong (áo sơ mi/vest tối màu xắn tay áo, vẻ mặt căng thẳng giả tạo nhưng luôn hướng Khải Vũ vào bảng điều khiển), Thu Hà (kỹ thuật viên trực từ xa, chỉ hiện trong cửa sổ video trên màn hình phụ).

**Mở đầu / Tóm tắt:** Một tòa trung tâm dữ liệu tài chính bị khóa chặt toàn bộ cửa từ xa và hệ thống báo động kích hoạt đếm ngược 05:00 trước khi toàn bộ hồ sơ bị xóa vĩnh viễn. Chuyên viên an ninh — Khải Vũ — phải cùng người quản lý ca trực — Đình Phong — tìm ra mã khóa thủ công ngay trong phòng điều hành.

**Twist cốt lõi:** Không có hacker bên ngoài tấn công hệ thống — chính Đình Phong là người đã cài mã đếm ngược từ trước để xóa dấu vết tham ô của bản thân, và cố tình tạo ra cảm giác "cùng nhau tìm cách cứu dữ liệu" để Khải Vũ vô tình mở khóa quyền truy cập cuối cùng cho hắn.

**Đồng hồ trong truyện:** chỉ là chi tiết dựng cảnh, không phải đồng hồ chọn của người chơi. Các cú cắt nhảy 05:00 (S01) → khoảng 03:40 (S02) → khựng ở 00:47 (S03); người chơi không bị tính giờ khi chọn.

### S01 · Phòng điều hành trung tâm — Đồng hồ đếm ngược bật sáng (≈ 35s)
**Bối cảnh & neo không gian:** Phòng điều hành (A) có dãy màn hình lớn hiển thị bộ đếm ngược, bàn điều khiển trung tâm đặt bảng phím mã hóa, cốc nước và một thiết bị lưu trữ dự phòng màu đen cắm ở khe bên hông bàn, cửa kính/cửa khóa từ dày ở phía sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh lam – đỏ cảnh báo từ màn hình hắt thẳng lên gương mặt và bàn tay hai nhân vật; tông xanh công nghệ – đỏ báo động – đen kim loại.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng điều hành chìm trong ánh đèn cảnh báo; đồng hồ đếm ngược 05:00 nhấp nháy trên màn hình lớn khi cửa khóa từ sập đóng.

**Shot 2 (7s · Trung cảnh):** Đình Phong chạy tới bàn điều khiển, giọng gấp gáp chỉ vào bảng mã hóa yêu cầu Khải Vũ giải mã ngay.

**Shot 3 (6s · Cận cảnh):** Bàn tay Khải Vũ gõ nhanh trên bàn phím, ánh mắt quan sát kỹ từng dòng mã lệnh đang chạy; cạnh bàn phím, đèn xanh nhỏ trên thiết bị lưu trữ dự phòng vẫn sáng.

**Shot 4 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Chỉ còn vài phút nữa là toàn bộ dữ liệu bị xóa sạch! Nhanh lên, Khải Vũ!"

**KHẢI VŨ:** "Lệnh xóa này không đến từ bên ngoài. Nó được kích hoạt bằng tài khoản quản trị nội bộ."

**Shot 5 (6s · Trung cảnh):** Đình Phong siết chặt thẻ quản lý ca trên cổ áo, nói như ra lệnh: "Tôi là quản lý ca, mọi lệnh trong phòng này đều qua tôi." Khải Vũ nhìn thẻ đó một nhịp rồi quay lại màn hình.

**[LỰA CHỌN 1: Ra tay phá lệnh ngay hay soi dấu vết trước?]**
* **1A** · Bẻ gãy chuỗi lệnh xóa dữ liệu ngay trên bảng điều khiển chính → `S02_A`
* **1B** · Kiểm tra nhật ký tài khoản quản trị đang đứng gần mình nhất → `S02_B`

### S02_A · Lệnh xóa tự dựng lại — Bàn điều khiển trung tâm (≈ 36s)
**Bối cảnh & neo không gian:** Phòng điều hành (A), Khải Vũ ngồi trước bàn điều khiển; cạnh bàn là khe cắm thiết bị dự phòng và màn hình phụ đang chớp. Đồng hồ trên màn hình lớn: khoảng 03:40.

**Ánh sáng & màu sắc:** Đỏ – xanh nhấp nháy mạnh hơn khi thời gian rút ngắn; cửa sổ video nhỏ trên màn hình phụ hắt ánh trắng lạnh lên mặt Khải Vũ.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Khải Vũ gõ phá chuỗi lệnh xóa; từng khúc lệnh nứt ra rồi tắt, nhưng bộ đếm vẫn chạy.

**Shot 2 (6s · Cận vật thể):** Vài giây sau, dòng lệnh xóa tự dựng lại từ đầu; ô nguồn lệnh ghi: tài khoản quản trị nội bộ, phát từ cổng trong phòng điều hành lúc 02:14; ô đích ghi: hồ sơ chuyển tiền đêm qua bị xóa đầu tiên.

**Shot 3 (7s · Cận cảnh màn hình phụ):** Cửa sổ video bật lên — Thu Hà ở phòng giám sát tầng dưới, tai nghe lệch, nói nhanh. **THU HÀ:** "Không có kết nối nào từ bên ngoài, anh Vũ. Lệnh này phát ra từ chính phòng anh đang đứng."

**Shot 4 (6s · Trung cảnh):** Đình Phong chen vào sát vai Khải Vũ, che mất nửa cửa sổ video.

**Shot 5 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Đưa mã xác thực cuối đây, nhanh lên! Còn chưa tới bốn phút thôi!"

**KHẢI VŨ:** "Mã xác thực đó chính là thứ lệnh xóa đang chờ."

**[LỰA CHỌN 2: Cắt mạng cho chậm đồng hồ hay giữ bằng chứng trước?]**
* **2A** · Ngắt kết nối mạng cục bộ để làm chậm đồng hồ đếm ngược → `S02_C`
* **2B** · Rút thiết bị lưu trữ dự phòng, cắm vào cổng phụ để nó chép song song mọi nhật ký hệ thống (đặt cờ BẢN SAO NHẬT KÝ) → `S02_D`

### S02_B · Dấu vết trên nhật ký hệ thống — Màn hình phụ (≈ 36s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn điều khiển trung tâm, bảng phím mã hóa, màn hình đếm ngược và cửa khóa từ phía sau; Khải Vũ xoay màn hình phụ về phía mình.

**Ánh sáng & màu sắc:** Ánh sáng đỏ – xanh nhấp nháy mạnh hơn khi thời gian rút ngắn, làm rõ sự căng thẳng đối đầu giữa hai người.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Khải Vũ xoay màn hình phụ về phía mình, đối chiếu dấu vân tay/mã xác thực của lần can thiệp đầu tiên.

**Shot 2 (6s · Cận vật thể):** Dòng nhật ký hiện rõ: tài khoản quản trị phát lệnh xóa lúc 02:14, nhắm đầu tiên vào hồ sơ chuyển tiền đêm qua, xác thực bằng thẻ ca trực số 02 — số thẻ trùng với thẻ trên cổ áo Đình Phong.

**Shot 3 (6s · Cận cảnh):** Đình Phong khựng lại một nhịp khi thấy Khải Vũ nhìn thẳng vào thông số tài khoản quản trị, vội vàng tìm cách đánh lạc hướng.

**Shot 4 (6s · Trung cảnh):** Khải Vũ không làm theo lời dẫn của Đình Phong mà rút thiết bị lưu trữ dự phòng ra khỏi khe cắm, giữ chặt trong lòng bàn tay.

**Shot 5 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Cậu đang làm gì thế?! Đưa mã xác thực đây nếu muốn cứu hệ thống!"

**KHẢI VŨ:** "Cứu hệ thống, hay giúp anh xóa sạch hồ sơ chuyển tiền đêm qua?"

**[LỰA CHỌN 3: Giữ bản sao riêng hay đẩy dữ liệu sang máy chủ khác?]**
* **3A** · Cắm thiết bị dự phòng vào cổng phụ để nó chép song song mọi nhật ký hệ thống (đặt cờ BẢN SAO NHẬT KÝ) → `S02_D`
* **3B** · Chuyển hướng dữ liệu sang máy chủ dự phòng của công ty (máy chủ này thuộc quyền quản lý ca — Đình Phong cũng với tới được) → `S02_E`

### S02_C · Mạng cục bộ bị cắt — Phòng điều hành (≈ 30s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); tủ chuyển mạch nhỏ dưới bàn điều khiển, màn hình phụ với cửa sổ video của Thu Hà, thiết bị dự phòng vẫn cắm nguyên trong khe bên hông bàn.

**Ánh sáng & màu sắc:** Đèn đỏ lấn xanh; từng màn hình phụ tắt dần, chỉ còn màn hình lớn sáng.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Khải Vũ cúi xuống tủ chuyển mạch, rút phích mạng cục bộ; đèn tín hiệu trên tủ tắt hàng loạt.

**Shot 2 (7s · Cận vật thể):** Cửa sổ video của Thu Hà vỡ thành ô nhiễu: **THU HÀ:** "Anh Vũ? Tôi mất tín hiệu — anh Vũ?" rồi tắt hẳn.

**Shot 3 (8s · Trung cảnh):** Trên màn hình lớn, nhịp giây của bộ đếm chậm lại, mỗi giây kéo dài như hai. Đình Phong thoáng thở ra, rồi nhanh chóng giấu đi: **ĐÌNH PHONG:** "Cậu vừa tự cắt đường cứu viện của mình rồi đấy."

**Shot 4 (8s · Cận mặt):** Khải Vũ liếc xuống khe cắm: thiết bị dự phòng vẫn nằm yên chưa rút — anh chưa giữ lại được gì ngoài việc câu thêm vài chục giây.

**[Chuyển thẳng sang `S03` — không có lựa chọn ở cảnh này.]**

### S02_D · Thiết bị bắt đầu chép — Cổng phụ trên màn hình phụ (≈ 30s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); cổng phụ nhỏ ở cạnh màn hình phụ; thiết bị lưu trữ dự phòng màu đen vừa được cắm vào, đèn xanh nhấp nháy chậm.

**Ánh sáng & màu sắc:** Ánh xanh dịu của đèn thiết bị nổi bật giữa nền đỏ cảnh báo.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Ngón tay Khải Vũ ấn thiết bị vào cổng phụ; màn hình phụ hiện dòng chữ nhỏ: "Chế độ chép song song: nhật ký hệ thống + ghi âm micro phòng — 12%".

**Shot 2 (7s · Cận vật thể):** Thanh tiến trình nhích từ 12% lên 30%; đèn xanh trên thiết bị nhấp nháy đều theo nhịp.

**Shot 3 (8s · Trung cảnh):** Đình Phong liếc đèn xanh, mắt nheo lại. **ĐÌNH PHONG:** "Cậu cắm cái gì vào cổng đó?" **KHẢI VŨ:** "Đồ của tôi. Anh cứ lo đồng hồ đi."

**Shot 4 (8s · Cận mặt):** Khải Vũ quay lại bảng phím như chưa có gì xảy ra, nhưng chỉ còn nhìn Đình Phong qua mép mắt.

**[Chuyển thẳng sang `S03` — không có lựa chọn ở cảnh này.]**

### S02_E · Dữ liệu sang máy chủ công ty — Bàn điều khiển trung tâm (≈ 30s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); bàn điều khiển trung tâm, màn hình phụ hiện sơ đồ luồng dữ liệu sang máy chủ dự phòng của công ty.

**Ánh sáng & màu sắc:** Đỏ – xanh nhấp nháy mạnh; ánh trắng từ thanh tiến trình hắt lên mặt hai người.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Khải Vũ nhập lệnh chuyển hướng; thanh tiến trình chạy từ 0%, tốc độ chậm bất thường.

**Shot 2 (7s · Trung cảnh):** Đình Phong chen vào, cắm thẻ quản lý ca vào đầu đọc, giọng giả tạo hợp tác: **ĐÌNH PHONG:** "Máy chủ đó cần xác nhận của quản lý ca. Để tôi giúp."

**Shot 3 (8s · Cận vật thể):** Thanh tiến trình nhảy vọt lên 100% quá nhanh, kèm dòng "Hoàn tất" — Khải Vũ nhận ra máy chủ này Đình Phong cũng đăng nhập được, và hắn vừa chạm vào nó.

**Shot 4 (8s · Cận mặt):** Bộ đếm tụt xuống khoảng 01:50 vì lệnh chuyển tốn thời gian; Khải Vũ siết chặt tay, không còn bản sao nào hắn không với tới.

**[Chuyển thẳng sang `S03` — không có lựa chọn ở cảnh này.]**

### S03 · TWIST KẺ CÀI LỆNH LỘ DIỆN — Khu vực cửa khóa từ & bảng điều khiển (≈ 36s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); cửa khóa từ dày có đèn báo trạng thái và bàn điều khiển trung tâm dưới ánh đèn cảnh báo đang chuyển màu. Đồng hồ khựng ở 00:47.

**Ánh sáng & màu sắc:** Ánh đèn cảnh báo xanh – đỏ tương phản gắt trên gương mặt hai nhân vật khi chân tướng phơi bày.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Tiếng bíp dài; bộ đếm ngừng ở 00:47 — lệnh xóa bị chặn đứng. Đình Phong đổi thái độ từ sốt ruột sang lạnh lùng, tiến tới chặn trước bàn điều khiển.

**Shot 2 (7s · Cận cảnh):** Gương mặt Khải Vũ đanh lại khi nhận ra Đình Phong chính là người tạo ra cuộc đếm ngược giả này.

**Shot 3 (6s · Cận vật thể):** Màn hình hiển thị thông báo "Hệ thống tạm thời được bảo toàn — Đã ghi nhận hành vi can thiệp trái phép (tài khoản: K.VU)". Đình Phong liếc dòng chữ, khóe môi nhếch lên.

**Shot 4 (6s · Cận mặt & thoại):**

**ĐÌNH PHONG:** "Cậu tưởng phá được lệnh xóa là xong sao? Cửa phòng vẫn đang khóa!"

**KHẢI VŨ:** "Anh quên mất rằng người giữ mã mở cửa khẩn cấp chính là tôi."

**Shot 5 (6s · Trung cảnh):** Đình Phong đặt bàn tay lên thẻ quản lý ca, giọng thấp xuống: "Quản lý ca là tôi. Dòng ghi nhận kia chỉ có tên cậu."

**[LỰA CHỌN 4: Chặn quyền Đình Phong hay gài hắn tự thú?]**
* **4A** · Khóa chặt quyền truy cập của Đình Phong ngay trên bàn điều khiển → `S04_A`
* **4B** · Đặt câu hỏi gài bẫy để Đình Phong tự thừa nhận lý do cài lệnh (đặt cờ PHONG LỠ LỜI) → `S04_B`

### S04_A · Quyền truy cập bị khóa — Bàn điều khiển trung tâm (≈ 36s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); thẻ quản lý ca của Đình Phong cắm ở đầu bàn điều khiển, đèn thẻ chuyển đỏ.

**Ánh sáng & màu sắc:** Đỏ cảnh báo lấn xanh; bóng hai người đổ dài lên màn hình lớn.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Khải Vũ gõ lệnh thu hồi quyền; đèn trên thẻ của Đình Phong chuyển từ xanh sang đỏ.

**Shot 2 (7s · Trung cảnh):** Đình Phong giật thẻ ra, bước lùi, không còn vẻ giả tạo. **ĐÌNH PHONG:** "Cậu khóa quyền của quản lý ca giữa sự cố. Bản ghi sẽ viết đúng như vậy."

**Shot 3 (7s · Cận mặt):** Khải Vũ không đáp, nhìn xuống màn hình: thanh trạng thái báo mọi quyền nay chỉ còn mã khẩn cấp ở tay mình.

**Shot 4 (7s · Toàn cảnh):** Đình Phong lùi về phía cửa khóa từ, nơi bảng khóa thủ công nhấp nháy.

**[Chuyển thẳng sang `S05` — không có lựa chọn ở cảnh này.]**

### S04_B · Phong buột miệng — Bàn điều khiển trung tâm (≈ 36s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); trần phòng có micro tròn nhỏ, đèn micro sáng đỏ; Khải Vũ đứng đối diện Đình Phong qua bàn điều khiển.

**Ánh sáng & màu sắc:** Ánh xanh lạnh phía Khải Vũ, ánh đỏ phía Đình Phong.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Khải Vũ chậm rãi bỏ tay khỏi bàn phím, giọng bình thản như hỏi chuyện ca trực.

**Shot 2 (7s · Cận mặt & thoại):**

**KHẢI VŨ:** "Lệnh xóa nhắm vào hồ sơ chuyển tiền đêm qua đầu tiên. Ai ký lệnh chuyển đó, anh Phong?"

**ĐÌNH PHONG:** "Không chỉ mình tôi ký! Ông ấy bảo tôi phải xóa sạch trước sáng, cậu hiểu chưa?!"

**Shot 3 (6s · Cận cảnh):** Đình Phong khựng lại, mặt tái đi khi nhận ra mình vừa nói gì; đèn đỏ trên micro trần nhấp nháy.

**Shot 4 (7s · Trung cảnh):** Đình Phong quay lại bàn điều khiển, bấm lia lịa. **ĐÌNH PHONG:** "Xóa đoạn ghi âm đó đi — tôi là quản lý ca, tôi có quyền!" Khải Vũ nhìn khe cắm phụ nơi thiết bị dự phòng đang chép (nếu chưa cắm vào cổng phụ thì nhìn thiết bị nằm im, chưa chép được gì) rồi giữ im lặng.

**[Chuyển thẳng sang `S05` — không có lựa chọn ở cảnh này.]**

### S05 · Cửa khóa từ còn đóng — Phòng điều hành (≈ 36s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); cửa khóa từ dày phía sau, bảng khóa khẩn cấp có ô nhập mã bên cạnh; qua tấm kính nhỏ trên cửa thấp thoáng ánh đèn hành lang.

**Ánh sáng & màu sắc:** Đèn đỏ cảnh báo chuyển dần sang vàng nhạt khi bộ đếm đứng im; ánh sáng hành lang hắt qua khe kính.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng điều hành im ắng hẳn; chỉ còn tiếng quạt tản nhiệt và tiếng thở của hai người.

**Shot 2 (7s · Trung cảnh):** Khải Vũ bước tới bảng khẩn cấp cạnh cửa; Đình Phong đứng ngay giữa phòng, canh cả bàn điều khiển lẫn bảng khóa.

**Shot 3 (6s · Cận cảnh):** Ngón tay Khải Vũ dừng trên bàn phím mã; qua kính cửa hiện bóng người của đội an ninh tầng dưới, được báo động từ lúc cửa sập, đang đến gần.

**Shot 4 (7s · Cận mặt):** Hai ánh mắt đối nhau — mỗi người đều biết ai bước ra khỏi cánh cửa này trước sẽ là người kể chuyện của đêm nay.

**[LỰA CHỌN 5: Mở cửa bằng cách nào?]**
* **5A** · Kích hoạt mã mở cửa khẩn cấp, gọi an ninh vào ngay → `S06_A` → Kiểm tra có BẢN SAO (đi 2B hoặc 3A)
* **5B** · Khóa luôn lối thoát của Đình Phong bên trong phòng điều hành, giữ hắn lại đến khi an ninh tới → `S06_B` → Kiểm tra BẢN SAO (đi 2B hoặc 3A) và LỠ LỜI (đi 4B)
* **5C** · Đưa bản sao lên hệ thống công khai trước khi mở cửa (cần cờ BẢN SAO NHẬT KÝ: đi 2B hoặc 3A) → `S06_C` → Kiểm tra có LỠ LỜI (đi 4B)
  * *locked:* "Cậu chưa có bản sao nhật ký nào để đưa lên." (hiện khi chưa đi 2B hoặc 3A; 5A và 5B luôn mở)

### S06_A · Nhập mã khẩn cấp — Cửa khóa từ (≈ 30s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); bảng khóa khẩn cấp cạnh cửa khóa từ, bàn điều khiển trung tâm cách đó vài bước.

**Ánh sáng & màu sắc:** Đèn đỏ nhấp nháy dồn dập lần cuối rồi đổi sang vàng nhạt khi mã được nhận.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Khải Vũ nhập từng ký tự của mã mở cửa khẩn cấp; màn hình bảng khóa hiện "Đang gửi tín hiệu tới an ninh".

**Shot 2 (8s · Trung cảnh):** Đình Phong lao về phía bàn điều khiển, tay lướt nhanh trên bảng phím: bảng phím nháy "từ chối" nếu quyền của hắn đã bị khóa (đi 4A), còn nếu chưa, hắn kịp gõ vài dòng sửa nhật ký.

**Shot 3 (7s · Cận vật thể):** Tiếng "tách" nặng của chốt từ; đèn trên cửa chuyển từ đỏ sang xanh.

**Shot 4 (8s · Toàn cảnh):** Cánh cửa khóa từ bật ra một khe; ánh sáng hành lang đổ vào, đội an ninh ùa tới.

**[Chuyển sang ô Kiểm tra có BẢN SAO — không có lựa chọn ở cảnh này.]**

### S06_B · Phong bị nhốt — Cửa kính phụ phòng điều hành (≈ 30s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); cửa kính phụ dẫn sang phòng lưu trữ nhỏ cạnh bàn điều khiển; Đình Phong bị đẩy vào đó, cửa kính phụ khóa từ phía ngoài.

**Ánh sáng & màu sắc:** Ánh đỏ phản chiếu trên kính; bóng Đình Phong méo mó sau lớp kính.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Khải Vũ dùng mã của mình khóa cửa kính phụ, Đình Phong đứng ngay phía sau cánh cửa nửa khép.

**Shot 2 (8s · Cận mặt):** Đình Phong đập vào kính, gào lên: **ĐÌNH PHONG:** "Cậu nhốt quản lý ca giữa sự cố! Mở ra!"

**Shot 3 (7s · Cận vật thể):** Khải Vũ không đáp; ánh mắt anh lướt qua cổng phụ, kiểm tra xem còn thiết bị nào đang nhấp nháy xanh hay không.

**Shot 4 (8s · Trung cảnh):** Bàn tay Khải Vũ đặt lên bảng mã khẩn cấp; tiếng bước chân đội an ninh vang ngoài cửa.

**[Chuyển sang ô Kiểm tra BẢN SAO và LỠ LỜI — không có lựa chọn ở cảnh này.]**

### S06_C · Bản sao lên cổng công khai — Màn hình phụ (≈ 30s)
**Bối cảnh & neo không gian:** Phòng điều hành (A); thiết bị dự phòng cắm ở cổng phụ cạnh màn hình phụ; màn hình phụ mở giao diện cổng kiểm toán nội bộ công khai cho ban giám sát.

**Ánh sáng & màu sắc:** Ánh trắng sạch của giao diện kiểm toán chen vào ánh đỏ cảnh báo.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Khải Vũ rút thiết bị khỏi cổng phụ, cắm sang cổng tải lên của giao diện kiểm toán; dòng "Xác nhận tải lên công khai?" hiện ra.

**Shot 2 (8s · Trung cảnh):** Đình Phong thấy giao diện, đổi sắc mặt, lao tới bàn. **ĐÌNH PHONG:** "Dừng lại! Đó là dữ liệu nội bộ!"

**Shot 3 (7s · Cận vật thể):** Ngón tay Khải Vũ bấm xác nhận; thanh tiến trình chạy hết và dòng "Đã lưu — Không thể thu hồi" hiện lên.

**Shot 4 (8s · Cận mặt):** Đình Phong khựng lại giữa chừng; tay hắn còn lơ lửng trên bàn phím nhưng không còn gì để xóa.

**[Chuyển sang ô Kiểm tra có LỠ LỜI — không có lựa chọn ở cảnh này.]**

### CÁC KẾT CỤC

#### END_KE_GIAT_DAY_SA_BAY · ENDING 1 – Kẻ Giật Dây Sa Bẫy *(True)*
**Cách đạt:** có cả BẢN SAO NHẬT KÝ (đi 2B hoặc 3A) và PHONG LỠ LỜI (đi 4B), rồi chọn 5B hoặc 5C.
Cửa khóa từ bật mở; ánh đèn hành lang (B) tràn vào phòng. Đội an ninh bước vào và nghe thấy ngay trên thiết bị của Khải Vũ giọng Đình Phong: "Không chỉ mình tôi ký." Đình Phong đứng lặng, bị đưa ra từ phòng lưu trữ (nếu 5B) hoặc bị cô lập giữa phòng (nếu 5C), không còn quyền gì để sửa dòng nào. Khải Vũ cầm thiết bị lưu trữ an toàn, ánh mắt điềm tĩnh và dứt khoát; trên màn hình, một cái tên thứ hai trong lệnh chuyển tiền bắt đầu được lật ra — cuộc điều tra lớn hơn chỉ vừa mở.
**Chơi lại:** thử `S04_A` để xem Phong không lỡ lời thì kết thay đổi thế nào; hoặc 5C để đưa bằng chứng ra công khai trước.

#### END_BAO_TOAN_DU_LIEU · ENDING 2 – Bảo Toàn Dữ Liệu *(Bittersweet)*
**Cách đạt:** có BẢN SAO NHẬT KÝ (đi 2B hoặc 3A) nhưng thiếu PHONG LỠ LỜI (đi 4A); hoặc có BẢN SAO và chọn 5A (mở cửa gọi an ninh ngay, dù đã có đủ hai cờ).
Cửa mở; hành lang (B) sáng đèn; toàn bộ hồ sơ còn nguyên trên máy chủ. An ninh đưa Đình Phong đi "hỗ trợ điều tra" và đình chỉ ca trực, nhưng mọi thứ ghi trong hệ thống đã qua tay một quản lý ca còn quyền sửa. Bản sao nhật ký trên thiết bị của Khải Vũ là bằng chứng duy nhất còn lại (nếu đã có PHONG LỠ LỜI, câu nói đó nằm trong bản sao nhưng chưa ai nghe kịp khi an ninh dẫn Phong đi) — đủ để mở hồ sơ, chưa đủ để chạm tới người đứng sau. Khải Vũ nhìn màn hình trạng thái an toàn: hệ thống được cứu, câu chuyện thì chưa.
**Chơi lại:** từ `S04_B` — làm Đình Phong lỡ lời để nối thêm mắt xích; hoặc chọn 5B/5C.

#### END_LENH_CAN_THIEP_TRAI_PHEP · ENDING 3 – Lệnh Can Thiệp Trái Phép *(Bad)*
**Cách đạt:** không có BẢN SAO NHẬT KÝ (đi 2A hoặc 3B), rồi chọn 5A hoặc 5B.
Cửa mở. Đội an ninh đọc dòng ghi nhận trên màn hình: "Đã ghi nhận hành vi can thiệp trái phép (tài khoản: K.VU)". Đình Phong, người quản lý ca vẫn đang cầm thẻ, nhận lại quyền điều khiển trước mặt họ và gọi tên Khải Vũ là người đã khóa quyền hoặc đụng vào hồ sơ và hệ thống giữa sự cố. Không còn gì trong tay Khải Vũ để chứng minh điều ngược lại; dữ liệu còn đó nhưng nhật ký đêm qua đã được viết lại (kể cả đoạn ghi âm lỡ lời của Phong, nếu có, đã bị xóa cùng).
**Chơi lại:** từ `S02_A` chọn 2B hoặc từ `S02_B` chọn 3A để giữ một bản sao ngoài tầm tay Phong.

---

### Ghi chú lệch chuẩn
**Thay đổi so với bản gốc:**
* **Đổi nhánh thật:** `S02` tách thành `S02_A` (phá lệnh trực tiếp, Thu Hà xuất hiện) / `S02_B` (soi nhật ký, thấy thẻ ca trực của Phong); sau lựa chọn 4 lại tách `S04_A` / `S04_B`; hai nhánh hội tụ ở `S03` (mở bằng cảnh bộ đếm khựng, không nhắc đường đi) và `S05`.
* **Thêm 2 cờ** (`free`): `ban_sao_nhat_ky` (đặt 2B hoặc 3A) và `phong_lo_loi` (đặt 4B). Cả hai đều được đọc ở lựa chọn 5 và các ô Kiểm tra.
* **Lựa chọn gốc → mã mới:** 1A, 1B giữ; 1C (ngắt mạng) thành 2A; 2A (khóa quyền) thành 4A; 2B (chuyển hướng dữ liệu) thành 3B; 2C (gài bẫy) thành 4B; 3A, 3B, 3C thành 5A, 5B, 5C. Thêm nút 2B/3A (cắm thiết bị dự phòng chép song song) để thiết bị rút ra ở bản gốc S02 có tác dụng.
* **Đồng hồ:** thêm mốc 05:00 → 03:40 → khựng 00:47, ghi rõ là chi tiết truyện, không phải đồng hồ chọn.
* **"Cạn oxy":** bỏ khỏi tóm tắt vì bản gốc không có cảnh nào dựng và truyện không cần.
* **Thiết bị lưu trữ dự phòng:** được dựng sẵn ở `S01` (khe bên hông bàn) trước khi rút ra ở `S02_B`/2B; nói rõ công dụng (chép song song nhật ký hệ thống kể cả ghi âm micro phòng).
* **Kỹ thuật viên/Giám sát:** thành `thu_ha` Thu Hà, xuất hiện ở `S02_A` qua cửa sổ video và xác nhận "không có kết nối từ ngoài" (nối với twist). Chỉ hiện trên màn hình nên không làm quá 2 nhân vật có tên cùng khung.
* **Thông báo "Hệ thống đã được bảo toàn":** sửa thành "tạm thời được bảo toàn — Đã ghi nhận hành vi can thiệp trái phép (tài khoản: K.VU)" và chỉ hiện sau khi bộ đếm khựng; dòng ghi nhận này thành mối đe dọa trả ở kết Bad.
* **Quyền của Đình Phong:** thêm câu "Tôi là quản lý ca, mọi lệnh đều qua tôi" ở `S01`/`S03` để giải thích vì sao thiếu bản sao là mất hết.
* **Kết cục:** giữ `END_BAO_TOAN_DU_LIEU` (Bittersweet) và `END_KE_GIAT_DAY_SA_BAY` (True, nối với cuộc điều tra lớn hơn nhờ câu "Không chỉ mình tôi ký"); thêm `END_LENH_CAN_THIEP_TRAI_PHEP` (Bad). Mỗi kết có điều kiện và gợi ý chơi lại. Bỏ ô "Kiểm tra: bản gốc chưa ghi điều kiện".
* **Bối cảnh B (hành lang):** chỉ dùng cho cảnh kết, không cần bộ ảnh tham chiếu riêng cho cảnh chơi.
* **Thêm 6 cảnh hệ quả (tổng 13 cảnh + 3 kết = 16):** `S02_C` (2A ngắt mạng — Thu Hà mất liên lạc, đồng hồ chậm lại), `S02_D` (2B hoặc 3A — thiết bị bắt đầu chép song song), `S02_E` (3B — Phong chen vào máy chủ công ty); `S06_A` (5A nhập mã, Phong lao ra bàn), `S06_B` (5B nhốt Phong vào phòng lưu trữ), `S06_C` (5C tải lên cổng kiểm toán công khai, không thu hồi được). Mỗi lựa chọn đã có cảnh hệ quả riêng, không còn lựa chọn nào nhảy thẳng sang cảnh chung hay ô Kiểm tra.
* **Bỏ "Prompt AI":** Mức 1 không có prompt.

**Sửa logic (vòng kiểm tra):**
* `S02_A`, `S02_B`: nêu ô đích/dòng nhật ký "hồ sơ chuyển tiền đêm qua bị xóa đầu tiên" để câu hỏi gài ở `S04_B` đúng trên cả hai tuyến (trước đó chỉ tuyến 1B biết).
* `S02_A`: Phong nói "chưa tới bốn phút" cho khớp đồng hồ 03:40.
* `S04_B`: câu cuối shot 4 không còn nói "bàn tay trống" (tuyến 3B thiết bị đang trong tay, tuyến 2A vẫn ở khe).
* `S05`: nói rõ an ninh được báo động từ lúc cửa sập (Thu Hà không xuất hiện ở tuyến 1B và mất liên lạc ở 2A).
* `S06_A`: Phong lao tới bàn điều khiển không còn "bằng quyền quản lý ca" trên tuyến 4A (quyền đã bị khóa ở `S04_A`).
* Kết 1: Phong ra từ phòng lưu trữ (5B) hoặc đứng giữa phòng (5C). Kết 2: nói rõ lời lỡ miệng nằm trong bản sao khi chọn 5A. Kết 3: bỏ "ngắt mạng" (chỉ đúng tuyến 2A), thêm đoạn ghi âm lỡ lời bị xóa nếu có 4B.

**Thời lượng ước tính** (cảnh chính ≈ 35–36s, cảnh hệ quả ≈ 30s, kết ≈ 25–30s; mọi đường 7 cảnh + kết):
* Ngắn nhất ≈ 260s · trung vị ≈ 265s · dài nhất ≈ 270s. Mọi đường dài xấp xỉ nhau vì cấu trúc đối xứng; nằm trong khoảng 180–480s.
* Mỗi đường có 4 lựa chọn (1, 2 hoặc 3, 4, 5); `S02_C/D/E`, `S04_A/B`, `S06_A/B/C` không có nút.

**Lựa chọn yếu nhất:** 2A (ngắt mạng) — dù đã có cảnh riêng `S02_C`, nó vẫn chỉ là nước đi mất đường cứu viện và đóng cửa kết True; cần một hậu quả sau này ở `S05` (ví dụ Thu Hà không thể báo an ninh) khi chuyển sang game.

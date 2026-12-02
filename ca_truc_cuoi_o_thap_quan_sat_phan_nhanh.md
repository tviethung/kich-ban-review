# KỊCH BẢN PHÂN NHÁNH — CA TRỰC CUỐI Ở THÁP QUAN SÁT (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `ca_truc_cuoi_o_thap_quan_sat.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Trạm quan sát ven biển, Việt Nam · tên nhân vật tiếng Việt (bản sản xuất viết tiếng Anh) |
| Thể loại · cơ chế | Giật gân / Twist mục đích – Kẻ báo động hóa kẻ điều khiển tín hiệu · Nhật Khang trực đêm một mình trước bàn điều khiển, nhận cảnh báo từ vùng rừng phía Tây và vịnh Đá Chìm phía Đông, rồi phát hiện mọi tín hiệu đều phát ra từ thiết bị phụ nằm ngay trong tháp. Cái giá: giữ trạm một mình thì phải tự gom bằng chứng, rời bàn một phút là mất cả vịnh. |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng điều khiển tháp quan sát (S01, S02_A, S02_B, S02, S03_A, S03_B, S03, S06, S07_A, S07_B, S07_C) · B: Hành lang / cầu thang sắt của tháp (S04, S05_A, S05_B) |
| Nhân vật | `nhat_khang` Nhật Khang (kỹ thuật viên trực, áo khoác kỹ thuật/len tối màu, tai nghe/bộ đàm) · `dong_ca_vinh` Vĩnh (người đồng ca, trang phục trực ca tối màu, giọng điềm tĩnh qua máy; ở S01 chỉ có áo khoác treo trên ghế) · `ong_ha` ông Hạ (trực điều hành trung tâm, chỉ có giọng qua máy, không lên hình) |
| Cờ | `co_nhat_ky=true`: đặt ở 1A, đọc ở 4C · `co_ghi_am=true`: đặt ở 3B, đọc ở hình thoi kiểm tra sau 4B (cùng với đường 2B) và sau 4C |
| Cờ là gì? | **CÓ NHẬT KÝ** (`co_nhat_ky`) = Khang kịp lưu bản sao dòng nhật ký "can thiệp thủ công" (có mã ca của người can thiệp) trước khi hệ thống tự ghi đè. **CÓ GHI ÂM** (`co_ghi_am`) = bộ ghi dự phòng đã thu lời Vĩnh tự thú trên cầu thang. |
| Gợi ý khóa nút | 4C: "Chưa lưu bản sao nhật ký — cần đi 1A" / "No saved copy of the intervention log — needs 1A" |
| Kết cục | `END_BAO_VE_TRAM_DIEU_KHIEN` (True, 4C + CÓ GHI ÂM) · `END_DAU_MOI_BI_MAT` (Bittersweet, 4B + [CÓ GHI ÂM hoặc đã đi 2B], hoặc 4C không có ghi âm) · `END_CA_TRUC_IM_LANG` (Bad, 4A, hoặc 4B khi không có ghi âm và chưa đi 2B) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · 01:40: Phòng điều khiển · cảnh báo khẩn từ vịnh Đá Chìm · Tín hiệu đang tiến gần hơn"] --> C1{"LỰA CHỌN 1: Dò bảng hay đáp máy?"}
    C1 -->|"1A · Dò nguồn phát trên bảng điều khiển, lưu bản sao nhật ký (đặt cờ CÓ NHẬT KÝ)"| S2A["S02_A · A: Dò bảng điều khiển · lưu kịp dòng nhật ký can thiệp thủ công"]
    C1 -->|"1B · Đáp lại bộ đàm để dò thêm thông tin"| S2B["S02_B · A: Đáp bộ đàm · tiếng vọng lạ từ kênh phụ · dòng nhật ký tự ghi đè"]
    S2A --> S2["S02 · A: Tọa độ cảnh báo trùng vị trí trong tháp · Không có thứ gì ở ngoài kia cả"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2: Khóa hay đẩy ngược?"}
    C2 -->|"2A · Khóa chặt hệ thống điều khiển, giữ nguyên vị trí"| S3A["S03_A · A: Niêm phong bàn điều khiển · lệnh từ xa bị từ chối · bước chân trên cầu thang sắt"]
    C2 -->|"2B · Lật ngược tín hiệu, gửi cảnh báo về trung tâm"| S3B["S03_B · A: Trung tâm đáp nhanh bất thường · hộp phụ ngoài hành lang kêu theo"]
    S3A --> S3["S03 · A · 04:20: Radar vịnh Đá Chìm · tàu không số tắt định danh tiến vào vịnh · tiếng động ngoài hành lang tắt hẳn"]
    S3B --> S3
    S3 --> S4["S04 · B: Người đồng ca lộ mặt ở cửa phòng điều khiển · Chỉ cần cậu rời khỏi bàn điều khiển một phút"]
    S4 --> C3{"LỰA CHỌN 3: Khống chế hay ghi âm?"}
    C3 -->|"3A · Khống chế, vô hiệu hóa thiết bị điều khiển phụ"| S5A["S05_A · B: Giằng co trên cầu thang · hộp phụ bị tháo nguồn · Vĩnh bị trói dây rút"]
    C3 -->|"3B · Bật ghi âm dự phòng, dụ Vĩnh tự thú (đặt cờ CÓ GHI ÂM)"| S5B["S05_B · B: Vĩnh tưởng chỉ có hai người · tự thú tàu cập vịnh Đá Chìm lúc 05:30"]
    S5A --> S6["S06 · A · 06:05: Bình minh · Vĩnh bị trói dưới chân bàn · điện thoại trung tâm đổ chuông"]
    S5B --> S6
    S6 --> C4{"LỰA CHỌN 4: Trả lời ông Hạ thế nào?"}
    C4 -->|"4A · Báo cáo như thường, coi như chưa có chuyện"| S7A["S07_A · A: Báo cáo ca trực yên · ông Hạ dặn đừng ghi gì vào sổ giao ca"]
    C4 -->|"4B · Giữ máy, hỏi thẳng ai ra lệnh"| S7B["S07_B · A: Hỏi ai ra lệnh · ba giây im lặng bên kia đầu dây"]
    S7A --> E_C(["ENDING 3 · Ca Trực Im Lặng"])
    S7B --> K1{"Kiểm tra: ghi âm (3B) hay 2B?"}
    C4 -->|"4C · Gửi nhật ký mã ca lên thanh tra ngoài hệ thống (cần cờ CÓ NHẬT KÝ: đi 1A)"| S7C["S07_C · A: Gửi nhật ký mã ca 07 lên đường truyền riêng · điện thoại trung tâm vẫn reo"]
    S7C --> K2{"Kiểm tra: có cờ GHI ÂM (đi 3B)?"}
    K1 -->|"Đi 3B hoặc đi 2B"| E_B(["ENDING 2 · Đầu Mối Bí Mật"])
    K1 -->|"Không đi 3B, không đi 2B"| E_C
    K2 -->|"Đi 3B"| E_A(["ENDING 1 · Bảo Vệ Trạm Điều Khiển"])
    K2 -->|"Không đi 3B"| E_B
```

---

### Tuyến nhân vật
* **Nhật Khang:** áo khoác kỹ thuật/len tối màu, tai nghe/bộ đàm, ánh mắt tập trung và cảnh giác.
* **Vĩnh (người đồng ca):** trang phục trực ca tối màu, giọng nói điềm tĩnh qua máy, xuất hiện ở cao trào với thần thái tính toán; tay cầm hộp điều khiển phụ (hộp đen nhỏ, có ăng-ten ngắn).
* **Ông Hạ (trực điều hành trung tâm):** chỉ nghe giọng, luôn trả lời trong chưa đầy hai giây.

**Twist cốt lõi:** Không có mối đe dọa nào từ bên ngoài — Vĩnh tạo chuỗi cảnh báo giả để Khang rời bàn điều khiển một phút; trong phút đó anh ta sẽ đóng dấu "đã kiểm tra – an toàn" cho vịnh Đá Chìm để một con tàu không số cập bến lúc 05:30. Người ra lệnh nằm ở trung tâm.

---

### S01 · Phòng điều khiển tháp quan sát — 01:40 sáng (~32s)
**Bối cảnh & neo không gian:** Phòng điều khiển hình bán nguyệt có khung kính lớn nhìn ra màn đêm (rừng phía Tây, vịnh Đá Chìm phía Đông), bàn điều khiển đặt dãy màn hình sáng đèn, ly nước, hộp dụng cụ nhỏ (dây rút, băng keo, kìm), ghế bên cạnh trống với áo khoác của Vĩnh treo ở lưng ghế, cửa ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh lam – trắng từ các màn hình điều khiển hắt lên gương mặt và bàn phím, phần còn lại chìm trong bóng đêm; tông xanh điều khiển – đen – xám kim loại.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Phòng điều khiển vắng lặng về đêm; Nhật Khang ngồi trước dãy màn hình nhấp nháy tín hiệu. Chiếc ghế bên cạnh trống — Vĩnh xuống tầng máy phát dự phòng từ nửa đêm, chưa lên.

Shot 2 (8s · Trung cảnh): Bộ đàm vang lên cảnh báo khẩn, yêu cầu Khang kiểm tra khu vực ngoài tháp.

Shot 3 (8s · Cận cảnh): Ngón tay Nhật Khang lướt trên bảng điều khiển, đối chiếu thông số tín hiệu; một chấm sáng nhảy nhịp bất thường trên sơ đồ.

Shot 4 (10s · Cận mặt & thoại): **Giọng qua bộ đàm:** "Tín hiệu đang tiến gần hơn, kiểm tra ngay!" — Nhật Khang cau mày nhìn biểu đồ lạ.

**[LỰA CHỌN 1: Dò bảng hay đáp máy?]**
* **1A** · Dò nguồn phát của tín hiệu ngay trên bảng điều khiển và lưu bản sao nhật ký → `S02_A` (đặt cờ CÓ NHẬT KÝ)
* **1B** · Đáp lại bộ đàm để dò thêm thông tin từ người ở đầu dây bên kia → `S02_B`

### S02_A · Dò bảng điều khiển — Phòng điều khiển (~30s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn điều khiển, dãy màn hình, áo khoác của Vĩnh trên ghế trống; màn hình chính mở sơ đồ các tầng tháp.

**Ánh sáng & màu sắc:** Xanh lam lạnh từ màn hình, vệt đỏ nhỏ của dòng cảnh báo hắt lên ngón tay Khang.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Khang đổi chế độ hiển thị: chấm tín hiệu không nằm ngoài rừng hay vịnh mà nhấp nháy ngay trong sơ đồ tháp, tầng hành lang kỹ thuật.

Shot 2 (8s · Cận cảnh): Dòng nhật ký hệ thống hiện lên: "CAN THIỆP THỦ CÔNG · MÃ CA 07 · QUYỀN: QUẢN TRỊ TRUNG TÂM" và đếm ngược 60 giây trước khi tự ghi đè.

Shot 3 (8s · Cận cảnh): Khang bấm "Lưu bản sao" kịp lúc, ghi sao lưu vào thẻ niêm phong; dòng chữ "ĐÃ LƯU" sáng xanh.

Shot 4 (6s · Cận mặt): Khang ngước nhìn chiếc áo khoác treo trên ghế bên cạnh, ánh mắt chậm lại.

→ `S02`.

### S02_B · Đáp bộ đàm — Phòng điều khiển (~30s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn điều khiển và dãy màn hình; bộ đàm đặt cạnh ly nước; áo khoác của Vĩnh trên ghế trống.

**Ánh sáng & màu sắc:** Ánh xanh màn hình, quầng vàng nhạt từ đèn báo của bộ đàm.

**Shot & góc quay:**

Shot 1 (8s · Cận cảnh): Khang bóp nút bộ đàm, trả lời bằng giọng bình tĩnh, hỏi vị trí người gọi; đầu dây im lặng rồi hối thúc ra ngoài kiểm tra.

Shot 2 (8s · Cận mặt): Khang nghiêng đầu — sau giọng nói là tiếng vọng nhẹ của chính cầu thang sắt, cùng nhịp với tiếng gió lùa qua cửa phòng.

Shot 3 (8s · Cận cảnh): Đèn kênh trên bộ đàm sáng chữ "KÊNH PHỤ", không phải kênh trung tâm. Trên màn hình, dòng nhật ký "can thiệp thủ công" hiện lên rồi tự ghi đè trước khi Khang kịp chạm vào.

Shot 4 (6s · Cận mặt): Khang buông bộ đàm, hơi thở chậm lại.

→ `S02`.

### S02 · Tín hiệu từ bên trong — Vẫn tại phòng điều khiển (~32s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn điều khiển có dãy màn hình sáng đèn, khung kính đêm và cửa ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng xanh từ màn hình rọi rõ sự thay đổi biểu cảm trên gương mặt Nhật Khang khi phát hiện điểm bất thường.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Khang vòng sơ đồ tầng tháp: tọa độ cảnh báo trùng khớp với vị trí ngay trong trạm, ngay dưới chân anh.

Shot 2 (7s · Cận cảnh): Trên màn hình hiện lại dấu hiệu can thiệp thủ công; đồng hồ trên tường chỉ 02:10.

Shot 3 (8s · Trung cảnh): Nhật Khang tháo nhẹ một bên tai nghe, ánh mắt sắc bén nhìn về phía cửa ra vào.

Shot 4 (10s · Cận mặt & thoại): **Nhật Khang:** "Không có thứ gì ở ngoài kia cả." — Bộ đàm vẫn mở, đầu dây bên kia khựng lại: "Cậu nhận ra nhanh hơn tôi nghĩ."

**[LỰA CHỌN 2: Khóa hay đẩy ngược?]**
* **2A** · Khóa chặt hệ thống điều khiển và giữ nguyên vị trí → `S03_A`
* **2B** · Lật ngược tín hiệu để gửi cảnh báo ngược lại về trung tâm → `S03_B`

### S03_A · Niêm phong bàn điều khiển — Phòng điều khiển, ~03:30 (~30s)
**Bối cảnh & neo không gian:** Bàn điều khiển, màn hình khóa đỏ "NIÊM PHONG", cửa ra vào phía sau khép hờ, hộp dụng cụ trên bàn.

**Ánh sáng & màu sắc:** Đỏ cảnh báo lấn dần xanh lam; bóng Khang đổ dài lên khung kính.

**Shot & góc quay:**

Shot 1 (8s · Cận cảnh): Khang nhập mã ca; mọi lệnh điều khiển chuyển sang chế độ niêm phong, bàn phím tối đi.

Shot 2 (8s · Trung cảnh): Bộ đàm gắt lên: "Mở khóa. Chỉ một phút thôi" — rồi tắt hẳn khi Khang cắt kênh bộ đàm đang gọi.

Shot 3 (8s · Toàn cảnh): Đồng hồ chỉ 03:30; từ cầu thang sắt vọng lên tiếng bước chân đều, chậm, đi lên từng bậc.

Shot 4 (6s · Cận mặt): Khang kéo ghế sát bàn, lưng thẳng, mắt không rời cửa.

→ `S03`.

### S03_B · Đẩy ngược tín hiệu — Phòng điều khiển, ~03:30 (~32s)
**Bối cảnh & neo không gian:** Bàn điều khiển, màn hình định tuyến mở sang kênh trung tâm, bộ đàm cạnh ly nước.

**Ánh sáng & màu sắc:** Xanh – trắng lạnh, đèn kênh trung tâm nhấp nháy vàng.

**Shot & góc quay:**

Shot 1 (8s · Cận cảnh): Khang gom chuỗi báo động giả, đóng gói thành một báo cáo "tháp phát hiện tín hiệu lạ" và gửi ngược lên trung tâm.

Shot 2 (8s · Cận mặt): Chưa đầy hai giây sau, trung tâm đáp bằng giọng nam điềm tĩnh: "Đã nhận. Giữ nguyên vị trí, không rời tháp." Khang nhíu mày — quá nhanh, quá gọn.

Shot 3 (8s · Toàn cảnh): Dưới hành lang, một hộp nhỏ kêu một tiếng "bíp" đúng lúc trung tâm đáp — tiếng vọng lên qua khe cửa.

Shot 4 (8s · Cận cảnh): Khang ghi một chữ lên tờ giấy nhớ: "Hạ — trung tâm, trả lời trong 2 giây", dán lên mép màn hình.

→ `S03`.

### S03 · Chấm lạ trên radar — Phòng điều khiển, ~04:20 (~30s)
**Bối cảnh & neo không gian:** Bàn điều khiển, màn radar ven biển ở góc trái, sổ trực bìa xanh mở sẵn trang ngày hôm nay, đồng hồ treo tường; cửa ra vào phía sau khép hờ.

**Ánh sáng & màu sắc:** Xanh lam lạnh của màn radar, vệt vàng nhạt từ đèn bàn rọi lên sổ trực.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Gần một tiếng đã trôi; tiếng động ngoài hành lang (bước chân hoặc tiếng bíp) bất ngờ tắt hẳn, khiến Khang càng không dám rời mắt khỏi bàn.

Shot 2 (8s · Cận cảnh): Trên màn radar vịnh Đá Chìm, một chấm sáng không số hiệu, đã tắt định danh, đang tiến chậm vào vịnh.

Shot 3 (8s · Cận cảnh): Khang lật sổ trực: ô "an toàn – đã kiểm tra" của vịnh Đá Chìm còn trống, chờ chữ ký ca trực; anh chợt hiểu thứ bị nhắm tới là con dấu của chính mình.

Shot 4 (7s · Cận mặt): Khang nhìn đồng hồ chỉ 04:20, rồi nhìn cánh cửa khép hờ; ngoài hành lang im phăng phắc, nặng như có ai đang đứng đợi sau cánh cửa.

→ `S04`.

### S04 · TWIST KẺ GIẬT DÂY LỘ MẶT — Cửa phòng điều khiển & hành lang, ~05:10 (~34s)
**Bối cảnh & neo không gian:** Hành lang hẹp và cầu thang sắt/bê tông nối từ phòng điều khiển xuống tầng dưới, đèn khẩn cấp xanh nhạt dọc lối đi; Khang đứng ngay ngưỡng cửa phòng điều khiển, một tay còn đặt lên mép bàn.

**Ánh sáng & màu sắc:** Ánh đèn khẩn cấp xanh – trắng lạnh lẽo tạo bóng đổ sắc nét khi cuộc đối đầu diễn ra.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Cửa phòng điều khiển mở ra; Vĩnh xuất hiện ở lối đi với vẻ điềm tĩnh, tay cầm hộp điều khiển phụ có ăng-ten ngắn; trước khi ra cửa Khang đã kẹp bộ ghi dự phòng vào thắt lưng và nhét nắm dây rút từ hộp dụng cụ vào túi áo.

Shot 2 (8s · Cận cảnh): Gương mặt Nhật Khang đanh lại khi ghép nối toàn bộ lý do của ca trực bất thường này: giọng bộ đàm chính là giọng người đứng trước mặt.

Shot 3 (9s · Toàn cảnh): Góc máy lia dọc cầu thang/hành lang, nhấn mạnh sự cô lập của tháp quan sát giữa đêm; đồng hồ cuối hành lang chỉ 05:10.

Shot 4 (10s · Cận mặt & thoại): **Người đồng ca (Vĩnh):** "Chỉ cần cậu rời khỏi bàn điều khiển một phút, mọi thứ sẽ xong." — **Nhật Khang:** "Tiếc là tôi chưa bao giờ rời đi."

**[LỰA CHỌN 3: Khống chế hay ghi âm?]**
* **3A** · Chủ động khống chế và vô hiệu hóa thiết bị điều khiển phụ → `S05_A`
* **3B** · Bật hệ thống ghi âm/kết nối dự phòng, dụ Vĩnh nói ra toàn bộ → `S05_B` (đặt cờ CÓ GHI ÂM)

### S05_A · Giằng co trên cầu thang — Hành lang / cầu thang sắt (~32s)
**Bối cảnh & neo không gian:** Cầu thang sắt hẹp, tay vịn lạnh, hộp phụ trong tay Vĩnh, dây rút lấy từ hộp dụng cụ trên bàn Khang.

**Ánh sáng & màu sắc:** Đèn khẩn cấp xanh lấp loáng trên kim loại, chuyển động nhanh.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Khang lao tới, nắm cổ tay Vĩnh; hộp phụ rơi, trượt xuống mấy bậc thang.

Shot 2 (9s · Cận cảnh): Khang đạp tháo nắp hộp, giật dây nguồn; đèn đỏ trên hộp tắt hẳn.

Shot 3 (8s · Trung cảnh): Vĩnh quay đầu định chạy; Khang kéo anh ta lại, siết dây rút quanh cổ tay vào tay vịn.

Shot 4 (8s · Cận mặt & thoại): **Vĩnh:** "Cậu không hiểu mình vừa chặn thứ gì đâu." — Khang không đáp, chỉ nhìn đồng hồ: 05:25.

→ `S06`.

### S05_B · Lời thú nhận trên cầu thang — Hành lang / cầu thang sắt (~34s)
**Bối cảnh & neo không gian:** Cầu thang sắt hẹp; bộ ghi dự phòng nhỏ gắn ở thắt lưng Khang, đèn đỏ ghi âm giấu dưới vạt áo; dây rút trong túi áo.

**Ánh sáng & màu sắc:** Đèn khẩn cấp xanh nhạt, bóng hai người đổ lên tường bê tông.

**Shot & góc quay:**

Shot 1 (8s · Cận cảnh): Khang gạt công tắc ghi âm dự phòng; đèn đỏ nhỏ sáng sau vạt áo.

Shot 2 (9s · Trung cảnh): Khang kéo dài câu chuyện, hỏi "một phút để làm gì"; Vĩnh, tưởng chỉ có hai người, nhếch môi và nói trơn tru.

Shot 3 (9s · Cận mặt & thoại): **Vĩnh:** "Năm giờ rưỡi có tàu vào vịnh Đá Chìm. Chỉ cần dấu 'an toàn' trên sổ trực. Ông Hạ lo phần còn lại."

Shot 4 (8s · Trung cảnh): Vĩnh nhận ra đèn đỏ, lao vào Khang; Khang né, ghì anh ta vào tay vịn và siết dây rút. Hộp phụ vẫn kêu bíp yếu trên sàn; Khang đạp tháo nắp, giật dây nguồn cho tới khi đèn đỏ tắt hẳn.

→ `S06`.

### S06 · Ánh sáng bình minh trên tháp — Phòng điều khiển, 06:05 (~32s)
**Bối cảnh & neo không gian:** Phòng điều khiển khi ánh sáng bình minh bắt đầu hửng qua khung kính lớn; Vĩnh ngồi bệt dưới chân bàn, hai tay bị trói bằng dây rút vào chân bàn; hộp phụ nằm yên trên bàn; điện thoại trung tâm đặt cạnh bàn phím. Khang vừa dẫn Vĩnh từ cầu thang về phòng điều khiển, bất kể đường nào đã đưa anh tới đây.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh nhạt – vàng dịu hòa với đèn bảng điều khiển, khép lại ca trực căng thẳng.

**Shot & góc quay:**

Shot 1 (8s · Toàn cảnh): Ánh sáng ban mai chiếu qua khung kính; Nhật Khang ngồi vững trước bàn điều khiển, Vĩnh bị trói dưới chân bàn.

Shot 2 (7s · Trung cảnh): Thiết bị điều khiển phụ nằm yên trên bàn sau khi bị vô hiệu hóa; trên màn radar, chấm sáng không số hiệu dừng ngoài phao rồi lùi xa; vịnh Đá Chìm yên ắng.

Shot 3 (7s · Cận cảnh): Điện thoại trung tâm đổ chuông, màn hình hiện "TRUNG TÂM · HẠ". Ánh mắt Nhật Khang tỉnh táo, dứt khoát.

Shot 4 (10s · Cận mặt & thoại): **Ông Hạ (qua máy):** "Ca trực đêm nay yên chứ, Khang? Tôi nghe nói đường truyền phía Đông có nhiễu."

**[LỰA CHỌN 4: Trả lời ông Hạ thế nào?]**
* **4A** · Báo cáo như thường, coi như chưa có chuyện gì → `S07_A`
* **4B** · Giữ máy, hỏi thẳng ai đã ra lệnh cho Vĩnh → `S07_B`
* **4C** · Gửi nhật ký mã ca 07 lên đường truyền riêng của thanh tra ngoài hệ thống → `S07_C`
  * `locked:` cần cờ CÓ NHẬT KÝ (đi 1A) — gợi ý: "Chưa lưu bản sao nhật ký — cần đi 1A".

### S07_A · Báo cáo như thường — Phòng điều khiển, 06:10 (~28s)
**Bối cảnh & neo không gian:** Bàn điều khiển, ống nghe điện thoại trung tâm, Vĩnh ngồi bệt dưới chân bàn bị trói dây rút, sổ giao ca mở sẵn trang trắng.

**Ánh sáng & màu sắc:** Vàng nhạt bình minh lấn dần ánh xanh màn hình.

**Shot & góc quay:**

Shot 1 (7s · Cận mặt): Khang nhấc máy, giọng đều: "Ca trực yên, thưa ông."

Shot 2 (7s · Cận cảnh): Ông Hạ (qua máy): "Tốt. Đừng ghi gì vào sổ giao ca — người thay ca sẽ lo Vĩnh."

Shot 3 (7s · Cận cảnh): Bút của Khang dừng trên trang giấy trắng; anh để trống ô "can thiệp".

Shot 4 (7s · Trung cảnh): Vĩnh ngước nhìn Khang, nở nụ cười nhạt; ngoài khung kính, trời sáng hẳn.

→ `END_CA_TRUC_IM_LANG`.

### S07_B · Hỏi ai ra lệnh — Phòng điều khiển, 06:10 (~28s)
**Bối cảnh & neo không gian:** Bàn điều khiển, điện thoại trung tâm kẹp vào vai Khang, Vĩnh dưới chân bàn, tờ giấy nhớ "Hạ — trung tâm, trả lời trong 2 giây" dán ở mép màn hình nếu Khang đã đi 2B.

**Ánh sáng & màu sắc:** Vàng nhạt bình minh, bóng Khang phủ lên điện thoại.

**Shot & góc quay:**

Shot 1 (7s · Cận mặt & thoại): **Nhật Khang:** "Ai đã ra lệnh cho Vĩnh, thưa ông?"

Shot 2 (7s · Cận cảnh): Đầu dây bên kia im lặng; trên màn hình, đồng hồ cuộc gọi đếm: một, hai, ba giây.

Shot 3 (7s · Cận mặt & thoại): **Ông Hạ (qua máy):** "Cậu mệt rồi, Khang. Về nghỉ đi." — rồi cúp máy.

Shot 4 (7s · Cận cảnh): Khang liếc xuống những gì anh có trong tay và nhắc đúng thứ đó với đầu dây đã cúp: bộ ghi dự phòng ở thắt lưng nếu đã đi 3B ("Tôi đã ghi lại hết"), tờ giấy nhớ "2 giây" nếu đã đi 2B, hoặc chỉ mặt bàn trống.

→ Kiểm tra: đã bật ghi âm (đi 3B) hoặc đã đẩy ngược tín hiệu (đi 2B): có → `END_DAU_MOI_BI_MAT`; không → `END_CA_TRUC_IM_LANG`.

### S07_C · Gửi nhật ký thanh tra — Phòng điều khiển, 06:10 (~28s)
**Bối cảnh & neo không gian:** Bàn điều khiển, thẻ niêm phong mang bản sao nhật ký cắm vào cổng ngoài hệ thống, điện thoại trung tâm đang reo, Vĩnh dưới chân bàn.

**Ánh sáng & màu sắc:** Xanh lam của thanh tiến độ gửi, vàng bình minh ngoài kính.

**Shot & góc quay:**

Shot 1 (7s · Cận cảnh): Khang cắm thẻ niêm phong có dòng "CAN THIỆP THỦ CÔNG · MÃ CA 07" vào cổng riêng của thanh tra; nếu đã đi 3B, anh gửi kèm tệp ghi âm lấy từ bộ ghi dự phòng.

Shot 2 (7s · Cận cảnh): Thanh tiến độ chạy từng nấc; điện thoại trung tâm vẫn reo, Khang không nhấc máy.

Shot 3 (7s · Cận mặt & thoại): **Vĩnh:** "Cậu biết mình vừa làm gì không?" — **Nhật Khang:** "Có. Lần đầu có người chịu đọc nó."

Shot 4 (7s · Cận cảnh): Chữ "ĐÃ GỬI" sáng xanh; điện thoại im bặt.

→ Kiểm tra cờ CÓ GHI ÂM (đi 3B): có → `END_BAO_VE_TRAM_DIEU_KHIEN`; không → `END_DAU_MOI_BI_MAT`.

---

### CÁC KẾT CỤC

#### END_BAO_VE_TRAM_DIEU_KHIEN · ENDING 1 – Bảo Vệ Trạm Điều Khiển *(True)*
Nhật Khang bẻ gãy âm mưu can thiệp và giữ vững toàn bộ hệ thống. Nhật ký mã ca 07 và đoạn ghi âm "ông Hạ lo phần còn lại" nằm cùng một đường truyền, thanh tra không còn cần lời của ai khác; tàu không số quay đầu khi vịnh Đá Chìm sáng đèn tuần tra. Cách đạt: chọn 1A (lưu nhật ký) + 3B (ghi âm) rồi 4C. Chơi lại từ `S04` để thử 3A hoặc từ `S06` để thử 4B.

#### END_DAU_MOI_BI_MAT · ENDING 2 – Đầu Mối Bí Mật *(Bittersweet)*
Âm mưu tại tháp bị ngăn chặn nhưng danh tính người đứng sau lớn hơn hé lộ: một cái tên cao hơn Vĩnh hiện ra, khi thì qua tiếng điện thoại im lặng ba giây rồi cúp máy (khi Khang nhắc bản ghi âm hoặc lần trả lời hai giây lúc 03:30), khi thì qua mã quản trị trung tâm lẫn trong nhật ký — nhưng chưa đủ sức để chạm tới. Cách đạt: 4B khi đã ghi âm (3B) hoặc đã đẩy ngược tín hiệu (2B), hoặc 4C khi chưa ghi âm. Chơi lại từ `S04` để lấy đủ cả nhật ký lẫn ghi âm.

#### END_CA_TRUC_IM_LANG · ENDING 3 – Ca Trực Im Lặng *(Bad)*
Khang giữ được trạm đêm nay nhưng dòng "có can thiệp" không bao giờ vào biên bản bàn giao ca. Tuần sau Vĩnh "nghỉ phép dài", hộp phụ biến mất khỏi tháp, còn Khang bị điều chuyển — người đứng sau xóa sạch dấu vết. Cách đạt: 4A, hoặc 4B khi chưa ghi âm và chưa đi 2B. Chơi lại từ `S06`.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Thêm 2 cờ: `co_nhat_ky` (đặt 1A, đọc 4C) và `co_ghi_am` (đặt 3B, đọc ở hai hình thoi kiểm tra sau 4B/4C; hình thoi sau 4B còn đọc đường 2B); bản gốc không có cờ.
* Tách 1A/1B và 2A/2B thành cảnh khác nhau (`S02_A`/`S02_B`, `S03_A`/`S03_B`) thay vì hội tụ ngay; 3A/3B thành `S05_A`/`S05_B`; mở các cảnh hội tụ (`S02`, `S04`, `S06`) bằng đoạn mở trung lập với đường đi.
* Bản gốc `S04` (bình minh) thành `S06` + thêm lựa chọn 4 (4A/4B/4C) để kết cục phụ thuộc lựa chọn và cờ; bản gốc chỉ liệt kê 2 kết cục không có điều kiện.
* Thêm kết cục thứ 3 `END_CA_TRUC_IM_LANG` (Bad); loại kết cho 2 kết cục gốc: `END_BAO_VE_TRAM_DIEU_KHIEN` = True, `END_DAU_MOI_BI_MAT` = Bittersweet.
* Lấp chi tiết chưa trả: "vùng rừng/biển phía xa" = rừng phía Tây và vịnh Đá Chìm phía Đông; "trung tâm chính" có người (ông Hạ, chỉ nghe giọng) và có động cơ (cấp dấu "an toàn" cho tàu không số 05:30); người đồng ca có tên (Vĩnh) và có mặt từ S01 qua chiếc áo khoác trên ghế; 2B có hệ quả riêng (trung tâm đáp trong 2 giây).
* Đồng bộ đạo cụ trước khi dùng: hộp dụng cụ có dây rút nằm trên bàn từ S01 (dùng ở S05); dòng nhật ký tự ghi đè sau 60 giây được đặt ở S02_A/S02_B trước khi cờ CÓ NHẬT KÝ có nghĩa.
* Thêm 4 cảnh mới (14 cảnh + 3 kết = 17): `S03` (cầu nối trung lập trước twist: radar thấy tàu không số, sổ trực chờ chữ ký của Khang, để mục đích và con dấu có trước khi Vĩnh nói) và `S07_A`/`S07_B`/`S07_C` (mỗi lựa chọn 4 có cảnh hệ quả riêng dẫn vào kết cục); không còn nút nào nhảy thẳng từ lựa chọn vào kết.
* Thêm mốc thời gian (01:40 → 02:10 → 03:30 → 04:20 → 05:10 → 06:05 → 06:10) để S04 nằm đúng trước giờ tàu cập vịnh; bỏ phần Prompt AI (Mức 1 không có prompt).
* Khang ở S04 vẫn đứng ngưỡng cửa phòng điều khiển (không rời bàn), khớp câu thoại "Tiếc là tôi chưa bao giờ rời đi".

**Sửa logic (vòng kiểm tra)**
* `S02`: "đầu dây khựng lại" thêm "bộ đàm vẫn mở" để đúng cả đường 1A (Khang chưa đáp máy).
* `S03_A`: bỏ "cắt kênh phụ" (đường 1A chưa thấy nhãn KÊNH PHỤ) → "cắt kênh bộ đàm đang gọi".
* `S03`: "Hơn một tiếng" (03:30→04:20) sửa "Gần một tiếng"; shot 4 bỏ "bước chân" (đường 2B chỉ có tiếng bíp) → im lặng như có người đứng đợi.
* `S04`: Khang kẹp bộ ghi dự phòng và nhét dây rút vào túi trước khi ra cửa, để dây rút ở `S05_A` và bộ ghi ở `S05_B` có nguồn trên cả hai đường.
* `S05_B`: Khang tháo nguồn hộp phụ sau khi trói Vĩnh, khớp `S06` (hộp phụ "đã vô hiệu hóa", chấm radar lùi).
* `S07_B`: Hạ cúp máy; Khang nhắc đúng thứ anh có (ghi âm / giấy nhớ), khớp mô tả kết `END_DAU_MOI_BI_MAT`.
* `S07_C`: nếu đã đi 3B, gửi kèm tệp ghi âm, khớp kết True ("nhật ký và ghi âm cùng một đường truyền").

**Kiểm tra tổ hợp cờ ở lựa chọn có khóa (LỰA CHỌN 4)**
* CÓ NHẬT KÝ = không: mở 4A, 4B (2 nút), 4C khóa có lý do.
* CÓ NHẬT KÝ = có: mở 4A, 4B, 4C (3 nút).
* CÓ GHI ÂM chỉ đọc ở hình thoi kiểm tra sau 4B/4C (sau 4B đọc thêm đường 2B), không có tổ hợp nào ngõ cụt; cả 3 kết cục đều tới được từ `S01`: Bad = 4A; Bittersweet = 4B+(3B hoặc 2B); True = 4C+3B (cần 1A).

**Thời lượng ước tính** (cảnh ~28–34s, kết cục ~18–22s): ngắn nhất ~285s (1A, 2A, 3A, 4A: 9 cảnh + kết) · trung vị ~300s · dài nhất ~305s (1B, 2B, 3B, 4B hoặc 4C). Mỗi đường 9 cảnh + 1 kết, 4 lựa chọn; tổng toàn kịch bản 14 cảnh + 3 kết = 17.

**Lựa chọn yếu nhất:** LỰA CHỌN 2 (khóa hay đẩy ngược) — chỉ đổi cảnh và một điều kiện ở hình thoi sau 4B, không đặt cờ.

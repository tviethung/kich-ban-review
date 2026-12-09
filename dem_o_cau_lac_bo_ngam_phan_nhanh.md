# KỊCH BẢN PHÂN NHÁNH — ĐÊM Ở CÂU LẠC BỘ NGẦM (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `dem_o_cau_lac_bo_ngam.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | TP. Hồ Chí Minh (đề xuất; bản gốc chưa ghi) · tên nhân vật Việt (Khải Phong, Tuấn, Báo; Quách Thiên chỉ có giọng) |
| Thể loại · cơ chế | Tội phạm / Giang hồ – Phản bội – Twist nội gián · Khải Phong bắt được cánh tay phải Tuấn bán mật mã két cho kẻ thù Quách Thiên; cái giá của mỗi lựa chọn là nhặt được lời của Quách hay dấu vết kẻ thật sự đã mở két, và cuối đêm phải trả bằng lô hàng, câu lạc bộ hoặc người mình tin nhất |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng VIP câu lạc bộ ngầm, bàn rượu tối (S01, S02_A, S02_B) · B: Hành lang ngầm & trung tâm không gian ngầm (S03_A – S07_C). Kho bến 7 chỉ xuất hiện qua màn hình camera trên máy tính bảng của Báo (chèn màn hình, không dựng bối cảnh) |
| Nhân vật | `khai_phong` Khải Phong (trùm ngầm; sơ mi đen/vest tối màu, đồng hồ kim loại, ly rượu whiskey) · `tuan` Tuấn (cánh tay phải; vest xám, nụ cười giả tạo, cổ tay để trần không đeo đồng hồ) · `bao` Báo (đàn em thân tín, người thi hành; áo khoác tối, thần thái cảnh giác, đồng hồ đeo mặt quay vào trong cổ tay, luôn cầm máy tính bảng nối camera kho bến 7) · `quach_thien` Quách Thiên (kẻ thù ở cảng; chỉ có giọng và tin nhắn ký "Q.T.") |
| Cờ | `mat_lenh_quach=true` · **ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN**: Phong đã đọc/nghe chính lời Quách Thiên rằng người của hắn đang đứng cạnh Phong — đặt ở 1B, 3A hoặc 4A, đọc ở 5A — gợi ý khóa: "Chưa nghe được lời của kẻ đứng sau" / "You have not heard the man behind it" <br> `dau_vet_ket=true` · **ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT**: Phong đã thấy dấu vết chỉ vào kẻ thật sự mở két lúc chín giờ — một người trong nhà, không phải Tuấn (bàn tay đeo găng có đồng hồ quay mặt vào trong, thẻ kho bến 7 biến khỏi chùm chìa của Tuấn từ chiều) — đặt ở 1A, 3B hoặc 4B, đọc ở 5A — gợi ý khóa: "Chưa biết ai thật sự mở két lúc chín giờ" / "You don't know who really opened the safe at nine" |
| Cờ là gì? | ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN = Phong có lời của chính Quách: "người của tao đứng cạnh Phong". ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT = Phong có dấu vết chứng minh bàn tay mở két không phải của Tuấn. Một mình mỗi cờ chỉ là nghi ngờ; đủ cả hai, Phong mới biết kẻ đứng cạnh mình là ai |
| Kết cục | `END_ONG_TRUM` (True, cần cả hai cờ, chọn 5A) · `END_VAN_NO_MAU` (Bittersweet, chọn 5B) · `END_KET_SAT_RONG` (Bad, chọn 5C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Phòng VIP, Báo báo két bến 7 bị mở đúng mã, Phong hỏi Tuấn mật mã"] --> C1{"LỰA CHỌN 1: đáp lại Tuấn thế nào?"}
    C1 -->|"1A · Khống chế Tuấn ngay tại bàn (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)"| S02_A["S02_A · A: Tuấn bị ghìm xuống bàn, clip két chín giờ chạy bên cạnh"]
    C1 -->|"1B · Giả vờ say, đẩy ngược vấn đề mật mã (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)"| S02_B["S02_B · A: Phong giả say, tin nhắn Q.T. sáng trên điện thoại Tuấn"]
    S02_A --> C2{"LỰA CHỌN 2: Tuấn bị vây, làm gì?"}
    S02_B --> C2
    C2 -->|"2A · Ép Tuấn khai ra kẻ đứng sau"| S03_A["S03_A · B: Hành lang ngầm, Tuấn khai bán mã cho Quách Thiên"]
    C2 -->|"2B · Ra lệnh xử lý theo luật ngầm"| S03_B["S03_B · B: Hành lang ngầm, Báo lôi Tuấn đi xử theo luật"]
    S03_A --> C3{"LỰA CHỌN 3: Tuấn đã khai tên"}
    S03_B --> C4{"LỰA CHỌN 4: trước khi xử Tuấn"}
    C3 -->|"3A · Bắt Tuấn gọi lại cho kẻ đứng sau (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)"| S04_A["S04_A · B: Cuộc gọi loa ngoài, Quách bỏ rơi Tuấn"]
    C3 -->|"3B · Tước toàn bộ quyền lực và đàn em của Tuấn (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)"| S04_B["S04_B · B: Đàn em Tuấn nộp chìa, thẻ kho bến 7 đã mất từ chiều"]
    C4 -->|"4A · Lục điện thoại của Tuấn trước khi xử (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)"| S04_C["S04_C · B: Tin nhắn thoại của Quách trong điện thoại Tuấn"]
    C4 -->|"4B · Lột vest, khám người Tuấn trước khi xử (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)"| S04_D["S04_D · B: Chùm chìa thiếu thẻ kho, Báo bịt miệng Tuấn"]
    S04_A --> S05["S05 · B: Trung tâm không gian ngầm, Tuấn quỳ, xe đen chặn cửa, Quách ra tối hậu thư"]
    S04_B --> S05
    S04_C --> S05
    S04_D --> S05
    S05 --> S06["S06 · B: Tuấn lật bài, chín giờ hắn ngồi ở đây, vậy ai mở két?"]
    S06 --> C5{"LỰA CHỌN 5: trả giá bằng gì?"}
    C5 -->|"5A · Tha mạng Tuấn, đổi mã két và gọi tên kẻ mở két lúc chín giờ (cần cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN: đi 1B, 3A hoặc 4A; và cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT: đi 1A, 3B hoặc 4B)"| S07_A["S07_A · B: Mặt đồng hồ quay vào trong, đổi mã mà máy không rung, két báo sai mã"]
    C5 -->|"5B · Xử Tuấn theo luật ngầm, bỏ lô hàng để giữ câu lạc bộ"| S07_B["S07_B · B: Tuấn bị lôi vào bóng tối, Báo trở lại đứng cạnh Phong"]
    C5 -->|"5C · Đổi mã, chỉ đọc mã mới cho Báo, cho Tuấn theo Báo ra bến 7 chuộc tội"| S07_C["S07_C · B: Báo mở két bằng mã mới, quay mặt đồng hồ ra ngoài, câu lạc bộ bốc khói"]
    S07_A -->|"kết True"| END_ONG_TRUM(["ENDING 1 · Ông Trùm"])
    S07_B -->|"kết Bittersweet"| END_VAN_NO_MAU(["ENDING 2 · Vẫn Nợ Máu"])
    S07_C -->|"kết Bad"| END_KET_SAT_RONG(["ENDING 3 · Két Sắt Rỗng"])
```

### Mở đầu / Tóm tắt

Khải Phong là trùm ngầm giao toàn bộ lô hàng và mật mã két sắt cho cánh tay phải Tuấn. Trong đêm giao dịch ở câu lạc bộ ngầm, Phong phát hiện Tuấn bắt tay kẻ thù gài bẫy mình.

Lô hàng cập bến 7 lúc hai giờ sáng; chìa container nằm trong két điện tử ở kho bến 7, mã sáu số chỉ Phong và Tuấn biết. Lúc chín giờ tối, có người nhập đúng mã rồi đóng két lại. Tuấn đã bán mã cho Quách Thiên — kẻ thù đang chờ ở cảng — và dẫn hai "vị khách" của Quách tới câu lạc bộ để giữ chân Phong.

**Twist cốt lõi:** Tuấn chỉ là kẻ bán mã. Kẻ cầm mã ra bến 7 lúc chín giờ, kẻ báo tin cho Quách từ bên trong và kẻ sẽ mở két đêm nay là **Báo** — đàn em thân tín nhất, người Phong giao mọi mệnh lệnh suốt đêm. Lúc chín giờ Tuấn đang ngồi rót rượu cho Phong, còn Báo "ra bến canh cả tối"; bàn tay đeo găng trong clip két đeo đồng hồ quay mặt vào trong, đúng kiểu Báo đeo. Báo tự đưa clip cho Phong để đổ hết lên Tuấn rồi xin "xử theo luật" cho mất người làm chứng, tin rằng găng tay đã che được mình.

**Cơ chế (để twist không có lỗ):** Quách mua mã từ Tuấn; chiều nay Báo mượn thẻ kho trong chùm chìa của Tuấn, lúc chín giờ tự ra bến thử mã cho Quách ("Mã đúng"), rồi đóng két chờ hai giờ. Két tự gửi bản sao nhật ký về điện thoại Phong, nên Báo không giấu được — hắn chỉ có thể tới trước, cầm clip đổ cho Tuấn. Cả đêm Báo đứng cạnh Phong và báo cho Quách từng cử động của Phong, kể cả lúc ngón tay Phong chạm vào nút đổi mã.

### Tuyến nhân vật

* **Khải Phong (Trùm ngầm):** Sơ mi đen/vest tối màu, đồng hồ kim loại, ly rượu whiskey; lạnh, ít lời, chỉ tin người đã theo mình lâu năm.
* **Tuấn (Cánh tay phải):** Vest xám, nụ cười giả tạo, cổ tay để trần; nợ nần, bán mã két cho Quách để mua "một đường sống", nhưng không biết ai là người cầm mã ra bến 7.
* **Báo (Đàn em thân tín, tên do bản phân nhánh đặt cho "Đàn em" của bản gốc):** Áo khoác tối, thần thái cảnh giác; đồng hồ đeo mặt quay vào trong cổ tay; luôn cầm máy tính bảng nối camera kho bến 7. Mười năm đứng bên phải Phong.
* **Quách Thiên (Kẻ thù ở cảng):** Không xuất hiện trên hình; chỉ có giọng qua điện thoại và tin nhắn ký "Q.T.".

### S01 · Phòng VIP câu lạc bộ ngầm — Bàn rượu tối (≈40s)

**Bối cảnh & neo không gian:** Phòng VIP tối màu với bàn gỗ thấp, ly thủy tinh whiskey, khói mỏng và cửa phòng bọc cách âm ở phía sau. Điện thoại của Tuấn úp trên bàn; Báo đứng cạnh ghế Phong, cầm máy tính bảng.

**Ánh sáng & màu sắc:** Đèn neon đỏ – xanh trầm, ánh sáng hắt ngang tạo bóng đổ sắc nét.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh màn hình):** Máy tính bảng của Báo chiếu camera kho bến 7 có cả tiếng: cửa kho mở bằng thẻ từ, một bàn tay đeo găng bấm sáu số lên két điện tử, dưới mép găng lấp ló dây đồng hồ; đèn xanh, rồi đóng két lại; góc màn hình ghi "21:00 · MỞ THÀNH CÔNG".

**Shot 2 (7s · Trung cảnh & thoại):** Báo cúi xuống sát tai Phong; khi anh chỉ vào màn hình, mặt đồng hồ trên cổ tay anh quay vào phía trong.

**BÁO:** "Hai giờ lô hàng cập bến 7. Chìa container nằm trong két. Sáu số đó, chỉ anh với Tuấn biết."

**Shot 3 (6s · Cận cảnh & thoại):** Ly rượu đặt xuống bàn, ngón tay Phong gõ nhịp đều; cạnh ly, điện thoại của Phong hiện thông báo chưa đọc từ 21:00: "KÉT BẾN 7 · MỞ".

**BÁO:** "Chiều nay người của Quách Thiên hỏi giờ tàu cập. Em ra bến canh cả tối, không thấy ai lạ."

**Shot 4 (7s · Trung cảnh & thoại):** Tuấn rót rượu cười gượng; tiếng bước chân vang lên ngoài cửa. Tuấn liếc điện thoại úp trên bàn: hai "vị khách" hắn hẹn cho giao dịch đêm nay đã tới; Báo lặng lẽ ra cửa.

**TUẤN:** "Từ tám giờ em đã ngồi đây rót rượu cho anh, khách tới thì mình bàn luôn."

**Shot 5 (6s · Cận qua vai Tuấn):** Ánh mắt lạnh của Phong khóa chặt vào Tuấn.

**Shot 6 (7s · Cận mặt & thoại):**

**PHONG:** "Mật mã đó, mày đưa cho ai?"

**[LỰA CHỌN 1: đáp lại Tuấn thế nào?]**

* **1A** · Khống chế Tuấn ngay tại bàn → `S02_A` (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)
* **1B** · Giả vờ say, đẩy ngược vấn đề mật mã → `S02_B` (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)

### S02_A · Kẻ phản bội lộ mặt — Khống chế tại bàn (≈35s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn rượu thấp, cửa phòng VIP và không gian tối trầm; máy tính bảng của Báo để lại trên bàn, clip két chín giờ chạy lặp.

**Ánh sáng & màu sắc:** Đèn đỏ nhấp nháy nhẹ, tăng độ tương phản trên gương mặt hoảng loạn của Tuấn.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Phong túm cổ tay Tuấn, ghìm xuống mặt bàn gỗ ngay cạnh máy tính bảng; cổ tay Tuấn để trần, không đồng hồ.

**Shot 2 (7s · Cận cảnh màn hình):** Clip chín giờ chạy lại sát cổ tay Tuấn: bàn tay đeo găng bấm mã, dưới mép găng là dây đồng hồ, mặt đồng hồ quay vào trong. Phong nhìn hai cổ tay, không nói gì. (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)

**Shot 3 (7s · Toàn cảnh):** Cửa phòng mở tung nhưng người của Phong đã khóa chặt lối ra; hai "vị khách" của Tuấn bị ghìm ngoài hành lang.

**Shot 4 (7s · Cận cảnh):** Tuấn vùng ra, lùi lại va vào bàn, ly thủy tinh vỡ trên sàn. Đàn em của Phong bước vào giữ thế áp đảo, Báo đi đầu.

**Shot 5 (7s · Cận mặt & thoại):**

**TUẤN:** "Sao lại là bọn tao bị vây?!"

→ LỰA CHỌN 2.

### S02_B · Kẻ phản bội lộ mặt — Giả say (≈35s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn rượu thấp, cửa phòng VIP và không gian tối trầm; điện thoại của Tuấn úp trên bàn.

**Ánh sáng & màu sắc:** Đèn đỏ nhấp nháy nhẹ, tăng độ tương phản trên gương mặt hoảng loạn của Tuấn.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh & thoại):** Phong bật cười, ngả người ra ghế, giọng lè nhè như say.

**PHONG:** "Đùa thôi… tao say rồi. Mã két là gì nhỉ? Mày đọc lại tao nghe."

**Shot 2 (7s · Cận cảnh):** Tuấn khựng lại, lật điện thoại vừa sáng lên. Qua mép ly, Phong đọc được tin nhắn: "Q.T.: Mã đúng. Hai giờ, bến 7. Người của tao đứng cạnh Phong lo phần còn lại." (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)

**Shot 3 (7s · Toàn cảnh):** Cửa phòng mở tung nhưng người của Phong đã khóa chặt lối ra; hai "vị khách" của Tuấn bị ghìm ngoài hành lang.

**Shot 4 (7s · Cận cảnh):** Tuấn lùi lại va vào bàn, ly thủy tinh vỡ trên sàn. Đàn em của Phong bước vào giữ thế áp đảo, Báo đi đầu.

**Shot 5 (7s · Cận mặt & thoại):**

**TUẤN:** "Sao lại là bọn tao bị vây?!"

**[LỰA CHỌN 2: Tuấn bị vây, làm gì?]**

* **2A** · Ép Tuấn khai ra kẻ đứng sau → `S03_A`
* **2B** · Ra lệnh xử lý theo luật ngầm → `S03_B`

### S03_A · Đối chất căng thẳng — Hành lang ngầm (≈35s)

**Bối cảnh & neo không gian:** Hành lang/góc khuất ánh đèn đỏ tối, tường bê tông/kim loại, tiếng vang trầm. Báo giữ hai tay Tuấn sau lưng; điện thoại của Tuấn đã bị thu, nằm trong tay Phong.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen chủ đạo, ánh sáng hắt từ trên cao.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Phong đứng đối diện Tuấn đang bị khống chế.

**Shot 2 (6s · Cận cảnh):** Điện thoại của Tuấn rung lên trong tay Phong, gương mặt Tuấn tái mét.

**Shot 3 (7s · Cận mặt & thoại):**

**TUẤN:** "Tao chỉ muốn một đường sống!"

**PHONG:** "Trong giới này không có chữ nếu."

**Shot 4 (8s · Cận mặt & thoại):** Báo siết tay, Tuấn gập người.

**TUẤN:** "Quách Thiên! Tao nợ hắn, hắn mua mã két, hứa chừa tao một đường. Tao chỉ bán mã, có vậy thôi!"

**Shot 5 (7s · Lia máy ngang):** Không khí căng như dây đàn trước phán quyết.

**[LỰA CHỌN 3: Tuấn đã khai tên]**

* **3A** · Bắt Tuấn gọi lại cho kẻ đứng sau → `S04_A` (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)
* **3B** · Tước toàn bộ quyền lực và đàn em của Tuấn → `S04_B` (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)

### S03_B · Luật ngầm — Hành lang ngầm (≈35s)

**Bối cảnh & neo không gian:** Hành lang/góc khuất ánh đèn đỏ tối, tường bê tông/kim loại, tiếng vang trầm. Báo lôi Tuấn ra khỏi phòng VIP; điện thoại của Tuấn đã bị thu, nằm trong tay Phong.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen chủ đạo, ánh sáng hắt từ trên cao.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh & thoại):** Phong đứng đối diện Tuấn đang bị khống chế; Báo ấn vai Tuấn sát tường.

**BÁO:** "Luật ngầm, để em lo. Anh khỏi bẩn tay."

**Shot 2 (6s · Cận cảnh):** Điện thoại của Tuấn rung lên trong tay Phong, gương mặt Tuấn tái mét.

**Shot 3 (7s · Cận mặt & thoại):**

**TUẤN:** "Tao chỉ muốn một đường sống!"

**PHONG:** "Trong giới này không có chữ nếu."

**Shot 4 (8s · Trung cảnh):** Báo rút dao gấp, chờ một cái gật đầu; Phong giơ tay, bảo đợi.

**Shot 5 (7s · Lia máy ngang):** Không khí căng như dây đàn trước phán quyết.

**[LỰA CHỌN 4: trước khi xử Tuấn]**

* **4A** · Lục điện thoại của Tuấn trước khi xử → `S04_C` (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)
* **4B** · Lột vest, khám người Tuấn trước khi xử → `S04_D` (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)

### S04_A · Cuộc gọi ngược — Hành lang ngầm (≈35s)

**Bối cảnh & neo không gian:** Hành lang ngầm, đèn đỏ tối; Phong bật loa ngoài điện thoại của Tuấn, Báo đứng sau gáy Tuấn.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen; màn hình điện thoại hắt sáng xanh lên mặt Tuấn.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Phong đặt điện thoại vào tay Tuấn, bấm gọi số "Q.T.", bật loa ngoài.

**Shot 2 (7s · Cận mặt & thoại):**

**TUẤN:** "Anh Thiên… em lộ rồi. Phong bắt được em."

**Shot 3 (8s · Cận cảnh điện thoại & thoại):**

**GIỌNG QUÁCH THIÊN:** "Phong nghe đó hả? Người của tao vẫn đứng cạnh mày. Đoán đi. Hai giờ két vẫn mở."

**Shot 4 (6s · Cận cảnh):** Máy tắt. Tuấn nhìn điện thoại, rồi nhìn quanh hành lang như tìm người đó. (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)

**Shot 5 (7s · Cận mặt & thoại):**

**PHONG:** "Đường sống của mày, hắn không chừa."

### S04_B · Tước quyền — Hành lang ngầm (≈35s)

**Bối cảnh & neo không gian:** Hành lang ngầm; hai đàn em của Tuấn (áo khoác tối) bị gọi ra đứng giữa lối đi, Báo đứng chắn trước họ.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen; ánh sáng hắt từ trên cao in bóng mọi người xuống sàn bê tông.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hai đàn em của Tuấn đặt dao xuống sàn, lần lượt bước sang sau lưng Báo; Báo lộn túi vest Tuấn, ném chùm chìa khóa cho Phong.

**Shot 2 (7s · Cận cảnh):** Phong nhặt chùm chìa, lật từng chiếc: đủ cả, trừ chiếc thẻ từ kho bến 7.

**Shot 3 (7s · Cận mặt & thoại):**

**ĐÀN EM CỦA TUẤN:** "Thẻ kho bến 7 không còn trong chùm chìa của anh Tuấn từ chiều rồi."

**Shot 4 (7s · Trung cảnh & thoại):** Báo đáp nhanh, không nhìn Phong. (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)

**BÁO:** "Chắc nó giấu đâu đó rồi, anh."

**Shot 5 (7s · Cận mặt & thoại):**

**PHONG:** "Từ giờ người của Tuấn nghe Báo."

### S04_C · Lục điện thoại — Hành lang ngầm (≈35s)

**Bối cảnh & neo không gian:** Hành lang ngầm; Báo ghì Tuấn vào tường, Phong cầm điện thoại của Tuấn.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen; màn hình điện thoại là nguồn sáng lạnh duy nhất trong khung hình.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Phong kéo ngón cái của Tuấn ấn lên màn hình, điện thoại mở khóa.

**Shot 2 (6s · Cận cảnh màn hình):** Hộp thư: một tin nhắn thoại từ "Q.T.", gửi lúc 21:05.

**Shot 3 (8s · Cận cảnh điện thoại & thoại):** Phong bấm nghe, loa ngoài.

**GIỌNG QUÁCH THIÊN:** "Mã đúng rồi. Mày giữ chân Phong. Người của tao đứng cạnh hắn lo phần còn lại."

**Shot 4 (7s · Cận mặt):** Phong nhìn Tuấn đang bị ghì vào tường, rồi liếc dọc hành lang, nơi đàn em đứng thành hàng. (đặt cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN)

**Shot 5 (7s · Cận mặt & thoại):**

**PHONG:** "Quách Thiên. Mày bán tao cho đúng thằng tao ghét nhất."

### S04_D · Khám người — Hành lang ngầm (≈35s)

**Bối cảnh & neo không gian:** Hành lang ngầm; Báo lột vest xám của Tuấn, lộn từng túi ra ngoài.

**Ánh sáng & màu sắc:** Đỏ sẫm – đen; ánh sáng hắt từ trên cao.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Báo giật vest xám khỏi người Tuấn, lộn túi, ném chùm chìa khóa cho Phong.

**Shot 2 (7s · Cận cảnh):** Phong lật chùm chìa: đủ cả, trừ chiếc thẻ từ kho bến 7.

**Shot 3 (7s · Cận mặt & thoại):**

**TUẤN:** "Thẻ kho? Chiều nay có người mượn…"

**Shot 4 (7s · Cận cảnh & thoại):** Báo đập Tuấn vào tường trước khi hắn nói hết câu. (đặt cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT)

**BÁO:** "Câm! Tới giờ này còn bịa."

**Shot 5 (7s · Cận mặt):** Phong nhìn chùm chìa thiếu một chiếc, im lặng lâu hơn thường lệ.

### S05 · Luật ngầm — Trung tâm không gian ngầm (≈35s) · CAO TRÀO 1: BỊ DỒN

**Bối cảnh & neo không gian:** Không gian phòng VIP/hành lang tối rộng, ánh sáng tập trung vào trung tâm. Dù ai vừa giữ Tuấn ở hành lang, giờ Báo dẫn hắn ra giữa; máy tính bảng của Báo nối camera kho và camera cửa câu lạc bộ.

**Ánh sáng & màu sắc:** Đèn đỏ trầm và ánh sáng hắt lạnh lẽo, tôn nét uy quyền.

**Shot & góc quay:**

**Shot 1 (7s · Góc máy thấp):** Dáng đứng Phong nổi bật giữa khung hình, đàn em đứng hai bên.

**Shot 2 (6s · Trung cảnh):** Tuấn quỳ xuống nền tối, không còn đường lui.

**Shot 3 (7s · Cận cảnh màn hình):** Camera cửa câu lạc bộ: hai xe đen đỗ chặn lối ra. Camera kho bến 7: ba gã áo tối đứng quanh két, chưa chạm vào. Góc màn hình: 01:40.

**Shot 4 (8s · Cận cảnh điện thoại):** Phong mở ứng dụng két; ngón cái vừa chạm nút đổi mã thì máy rung. Bên phải khung hình, ngón tay Báo vừa rời màn hình máy tính bảng. Tin nhắn: "Mày giữ Tuấn, tao giữ cửa. Đổi một số của két, câu lạc bộ cháy. Hai giờ két phải mở. — Q.T."

**Shot 5 (7s · Cận cảnh):** Phong giữ biểu cảm lạnh tanh, không dao động; ngón cái rời nút đổi mã, không bấm. Tin tới đúng giây hắn định bấm: có kẻ trong phòng này đang nhìn tay hắn — mắt Phong lướt chậm qua những người đứng quanh mình.

### S06 · Ai mở két? — Trung tâm không gian ngầm (≈35s) · CAO TRÀO 2: LẬT BÀI

**Bối cảnh & neo không gian:** Giữ nguyên trung tâm không gian ngầm; Tuấn quỳ giữa vòng sáng, Báo đứng ngay bên phải Phong, máy tính bảng trên tay.

**Ánh sáng & màu sắc:** Đèn đỏ trầm; ánh màn hình máy tính bảng hắt lên tay Báo.

**Shot & góc quay:**

**Shot 1 (7s · Cận mặt & thoại):** Tuấn ngẩng đầu, lần đầu đêm nay không cười.

**TUẤN:** "Tao bán mã thật. Nhưng chín giờ tao ngồi đây rót rượu cho mày."

**Shot 2 (7s · Cận mặt & thoại):**

**TUẤN:** "Vậy cả tối nay, ai ở ngoài bến 7?"

**Shot 3 (7s · Trung cảnh & thoại):** Báo bước lên nửa bước, tay chạm dao gấp.

**BÁO:** "Nó cắn càn đấy, anh. Để em xử."

**Shot 4 (7s · Cận cảnh):** Đồng hồ kim loại trên cổ tay Phong: 01:50. Bên cạnh, mép tay áo Báo che nửa mặt đồng hồ quay vào trong.

**Shot 5 (7s · Cận mặt & thoại):** CAO TRÀO 3: TRẢ GIÁ — Phong nói chậm, như đọc giá cho chính mình.

**PHONG:** "Đổi mã thì mất câu lạc bộ. Không đổi thì mất lô hàng. Tin sai người thì mất cả hai."

**[LỰA CHỌN 5: trả giá bằng gì?]**

* **5A** · Tha mạng Tuấn, đổi mã két và gọi tên kẻ mở két lúc chín giờ → `S07_A` *(cần cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN: đi 1B, 3A hoặc 4A; và cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT: đi 1A, 3B hoặc 4B; locked: "Chưa đủ lời và dấu vết để biết ai thật sự mở két" / "Not enough words and traces to know who really opened the safe")* — cái giá: mất cả hai cánh tay trong một đêm: người anh em mười năm và kẻ đã bán mình nhưng phải tha.
* **5B** · Xử Tuấn theo luật ngầm, bỏ lô hàng để giữ câu lạc bộ → `S07_B` — cái giá: mất lô hàng.
* **5C** · Đổi mã, chỉ đọc mã mới cho Báo, cho Tuấn theo Báo ra bến 7 chuộc tội → `S07_C` — cái giá: trái lệnh Quách (câu lạc bộ thành con tin) và đặt cả lô hàng vào tay một người.

### S07_A · ÔNG TRÙM — Trung tâm không gian ngầm (≈40s)

**Bối cảnh & neo không gian:** Trung tâm không gian ngầm; Tuấn vẫn quỳ, đàn em đứng hai bên, Báo bên phải Phong.

**Ánh sáng & màu sắc:** Đèn đỏ trầm dịu dần thành ánh trắng lạnh tập trung vào Phong khi ván bài lật xong.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Phong nắm cổ tay Báo, lật lên: mặt đồng hồ quay vào trong — giống hệt bàn tay đeo găng trong clip chín giờ.

**Shot 2 (7s · Cận mặt & thoại):**

**PHONG:** "Cả tối mày ở bến. Cả đêm mày đứng cạnh tao. Quách nói đúng một câu."

**Shot 3 (7s · Trung cảnh):** Hai đàn em ghìm Báo xuống cạnh Tuấn; Phong rút thẻ kho bến 7 từ túi áo khoác của Báo, rồi bấm đổi mã két ngay trên điện thoại: "MÃ MỚI ĐÃ LƯU" — lần này máy không rung.

**Shot 4 (8s · Cận cảnh màn hình):** Phong ấn ngón cái Báo mở khóa điện thoại của hắn, gõ: "Tuấn xong rồi. Phong không đổi mã. Rút xe kẻo lộ." — hai xe đen ngoài cửa nổ máy bỏ đi. 02:00, camera kho: gã áo tối nhập mã cũ, két kêu "SAI MÃ".

**Shot 5 (7s · Cận mặt & thoại):**

**BÁO:** "Mười năm, anh chưa từng nghi em."

**PHONG:** "Đồng hồ của mày quay vào trong, Báo. Hóa ra lòng mày cũng vậy."

**Shot 6 (7s · Góc máy thấp & thoại):** Phong quay sang Tuấn; đàn em hai bên cúi đầu. Tuấn đi khuất, hai bên Phong — chỗ của Tuấn và chỗ của Báo — giờ đều trống.

**PHONG:** "Mày muốn một đường sống. Đi đi, và đừng bao giờ quay đầu."

### S07_B · VẪN NỢ MÁU — Trung tâm không gian ngầm (≈35s)

**Bối cảnh & neo không gian:** Trung tâm không gian ngầm; Tuấn quỳ giữa vòng sáng, cánh cửa thép dẫn vào hành lang tối mở hé.

**Ánh sáng & màu sắc:** Đèn đỏ trầm; ánh màn hình tắt, chỉ còn ánh hắt lạnh từ trên cao.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Phong úp máy tính bảng xuống bàn; camera kho tắt, hai giờ đến mà Phong không nhìn két mở.

**Shot 2 (7s · Trung cảnh):** Báo và hai đàn em dựng Tuấn dậy, lôi vào hành lang tối; Tuấn ngoái lại nhìn Phong, miệng mấp máy chữ "chín giờ". Cánh cửa thép khép lại.

**Shot 3 (7s · Cận mặt & thoại):** Báo quay ra, đứng lại bên phải Phong.

**BÁO:** "Xong rồi, anh. Còn Quách Thiên?"

**PHONG:** "Kẻ bán tao đã trả nợ. Kẻ mua thì vẫn còn nợ máu."

**Shot 4 (7s · Cận cảnh & thoại):** Báo kéo tay áo, xoay mặt đồng hồ vào trong cổ tay.

**BÁO:** "Em vẫn đứng cạnh anh đây."

**Shot 5 (7s · Toàn cảnh chậm):** Phong quay lưng bước đi, khép lại cảnh.

### S07_C · KÉT SẮT RỖNG — Trung tâm không gian ngầm (≈42s)

**Bối cảnh & neo không gian:** Trung tâm không gian ngầm; máy tính bảng dựng trên bàn chiếu camera kho bến 7 và camera cửa, đàn em đứng quanh Phong.

**Ánh sáng & màu sắc:** Đèn đỏ trầm; ánh màn hình xanh lạnh dần trên mặt Phong, cuối cảnh khói xám lẫn vào ánh đỏ.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Phong bấm đổi mã két: "MÃ MỚI ĐÃ LƯU". Hắn kéo Báo cúi xuống, ghé tai đọc sáu số mới — đúng như Báo ghé tai hắn đầu đêm.

**Shot 2 (7s · Trung cảnh):** Phong kéo Tuấn đứng dậy, đẩy hắn về phía Báo; hai người ra cửa sau, tránh hai xe đen chặn cửa trước.

**Shot 3 (7s · Cận cảnh màn hình):** 02:10, camera kho: Báo tự tay bấm sáu số mới, két mở; anh đưa chìa container cho ba gã áo tối.

**Shot 4 (7s · Cận màn hình & thoại):** Báo đẩy Tuấn quỳ trước két rỗng, rồi xoay mặt đồng hồ ra ngoài, nhìn thẳng vào camera.

**BÁO:** "Anh lo nhìn kẻ bán mã. Còn kẻ mở két, anh để đứng sau lưng mười năm."

**Shot 5 (7s · Cận cảnh điện thoại):** Điện thoại của Phong rung: "Mày đổi một số. Tao giữ lời. — Q.T." Camera cửa: hai xe đen vẫn đỗ; khói luồn qua khe cửa thép, chuông báo cháy rú.

**Shot 6 (7s · Trung cảnh):** Đàn em quanh Phong nhìn nhau, không ai lên tiếng. Phong bóp ly whiskey đến nứt trong tay.

### CÁC KẾT CỤC

#### END_ONG_TRUM · ENDING 1 – Ông Trùm *(True)*

*Cách đạt:* `S06` → chọn 5A, cần cờ ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN (đi 1B, 3A hoặc 4A) và cờ ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT (đi 1A, 3B hoặc 4B) → `S07_A`. Giữ thế thượng phong giữa đàn em: twist lộ (Báo là nội gián; lần đổi mã này máy không rung vì tai mắt của Quách đã bị ghìm), két đổi mã kịp, lô hàng giữ được, Quách rút xe. Cái giá: Phong mất cả hai cánh tay trong một đêm — người anh em mười năm và kẻ bán mình được tha nhưng phải đi. *Gợi ý chơi lại:* ở lựa chọn 3 hoặc 4, nhặt lá cờ mà lựa chọn 1 chưa cho.

**Lời dẫn (VO / Dòng kết):** "Kẻ phản bội ồn ào nhất thường chỉ là tấm bình phong cho kẻ im lặng nhất."

#### END_VAN_NO_MAU · ENDING 2 – Vẫn Nợ Máu *(Bittersweet)*

*Cách đạt:* `S06` → chọn 5B (mở với mọi tổ hợp cờ) → `S07_B`. Cái kết dứt khoát khép lại sự phản bội: Tuấn trả giá theo luật ngầm, câu lạc bộ còn nguyên, nhưng lô hàng mất về tay Quách — và người thật sự mở két vẫn đứng bên phải Phong. *Gợi ý chơi lại:* nghe lại câu "chín giờ" của Tuấn và nhìn kỹ cổ tay những người đứng cạnh Phong.

**Lời dẫn (VO / Dòng kết):** "Hắn trả xong nợ cho kẻ bán mình. Món nợ thật vẫn đứng ngay bên cạnh, chưa đòi."

#### END_KET_SAT_RONG · ENDING 3 – Két Sắt Rỗng *(Bad)*

*Cách đạt:* `S06` → chọn 5C (mở với mọi tổ hợp cờ) → `S07_C`. Phong đổi mã và chỉ đọc mã mới cho Báo: chính Báo mở két, chìa container về tay Quách, Tuấn bị bỏ lại làm kẻ thế mạng, Quách vẫn đốt câu lạc bộ vì Phong đã đổi một số, và đàn em tận mắt thấy ông trùm bị qua mặt — mất cả hai, đúng như Phong tự đọc giá ở `S06`. *Gợi ý chơi lại:* từ `S06`, chọn 5A (nếu đủ cờ) hoặc 5B.

**Lời dẫn (VO / Dòng kết):** "Đêm đó hắn đổi mã két, và chỉ đọc mã mới cho đúng một người — kẻ đã mở nó lúc chín giờ."

---

### Ghi chú lệch chuẩn

**(a) Thay đổi so với bản gốc:**

* **Twist (mới, theo yêu cầu):** Tuấn chỉ là kẻ bán mã; nội gián thật là Báo — "Đàn em" của bản gốc, được đặt tên và làm người thi hành mọi mệnh lệnh của Phong suốt đêm. Twist đảo ngược niềm tin của người chơi về Báo (người "trung thành" nhất) và về chính các lựa chọn họ vừa làm: 2B "để Báo lo luật ngầm", 3B "giao đàn em của Tuấn cho Báo" đều đang trao thêm quyền cho kẻ phản bội thật. Lộ trọn ở `S07_A` (kết True, dựa vào 2 cờ người chơi tự nhặt); lộ theo kiểu bị lật ngược ở `S07_C` (Bad); chỉ để lại vị đắng cho người xem ở `S07_B` (Bittersweet: Báo xoay mặt đồng hồ, "Em vẫn đứng cạnh anh đây"). Không thêm nhân vật mới ngoài cast: Báo = Đàn em của bản gốc; Quách Thiên = "kẻ thù" của bản gốc, chỉ có giọng/tin nhắn.
* **Manh mối gài (S01–S03, có mặt trên MỌI tuyến):** (1) hình ảnh — `S01` Shot 1–2: clip két 21:00 là bàn tay đeo găng, và Báo đeo đồng hồ mặt quay vào trong (lặp lại ở `S06` Shot 4); (2) câu thoại nghe vô hại — `S01` Shot 4, Tuấn: "Từ tám giờ em đã ngồi đây rót rượu cho anh…" (chứng cứ ngoại phạm: két mở lúc 21:00 ở bến 7); (3) `S01` Shot 2, Báo: "Sáu số đó, chỉ anh với Tuấn biết" (Báo biết mã có sáu số); (4) `S03_B` Shot 1, Báo: "Luật ngầm, để em lo" (vội diệt người làm chứng). Manh mối theo tuyến: thẻ kho mất "từ chiều" và Báo chen lời (`S04_B`, `S04_D`), Quách nói "người của tao đứng cạnh Phong" (`S02_B`, `S04_A`, `S04_C`), tối hậu thư của Quách ngầm cho thấy hắn có tai mắt bên trong (`S05`).
* **Nhịp cao trào 3 bước (2 cảnh trước kết):** `S05` BỊ DỒN — xe đen chặn cửa, Quách cấm đổi mã ("đổi một số, câu lạc bộ cháy"), Phong không ra được, không bấm được; `S06` LẬT BÀI — Tuấn lật lại câu hỏi "chín giờ tao ngồi đây, vậy ai cầm mã ra bến 7?", Báo nóng vội đòi xử; `S06` Shot 5 TRẢ GIÁ — Phong tự đọc giá: đổi mã mất câu lạc bộ, không đổi mất lô hàng, tin sai người mất cả hai. Lựa chọn 5 đau ở cả ba nhánh: 5A mất người anh em mười năm và phải tha Tuấn; 5B mất lô hàng; 5C mất tất cả.
* Thêm 2 cờ `mat_lenh_quach` (1B, 3A, 4A) và `dau_vet_ket` (1A, 3B, 4B), đọc ở 5A (cần cả hai).
* Tách đôi: 1A/1B → `S02_A`/`S02_B` (ghìm tay thấy clip / giả say đọc tin nhắn), 2A/2B → `S03_A`/`S03_B` (ép khai / luật ngầm), mỗi nhánh có lựa chọn riêng (LỰA CHỌN 3 cho 2A, LỰA CHỌN 4 mới cho 2B) và cảnh hệ quả riêng `S04_A`–`S04_D`, rồi cùng về `S05`.
* Thêm LỰA CHỌN 4 (4A lục điện thoại / 4B khám người) và LỰA CHỌN 5 (gated). Thêm cảnh `S04_A`–`S04_D`, `S06`, `S07_A`–`S07_C`. Bản gốc `S04` thành `S05` (Shot 1–3 giữ nguyên), Shot 4 "Phong quay lưng bước đi" chuyển sang kết `S07_B`.
* Đổi điều kiện kết so với bản 1:1 (trước: 3A → `END_VAN_NO_MAU`, 3B → `END_ONG_TRUM`): nay kết cục quyết định ở LỰA CHỌN 5 + cờ; `END_ONG_TRUM` = True (khớp "Giữ thế thượng phong giữa đàn em"), `END_VAN_NO_MAU` = Bittersweet (khớp "Cái kết dứt khoát khép lại sự phản bội", còn nợ máu với Quách và kẻ đứng cạnh). Thêm `END_KET_SAT_RONG` (Bad, Phong thua).
* Đặt trước khi dùng: lô hàng + bến 7 + giờ cập + chìa container trong két (`S01` Shot 2), mã sáu số (`S01`), máy tính bảng camera kho (`S01` Shot 1), Quách Thiên (`S01` Shot 3), điện thoại của Tuấn (`S01` bối cảnh), hai "vị khách"/tiếng bước chân (`S01` Shot 4), cửa kho mở bằng thẻ từ (`S01` Shot 1), thẻ kho trong chùm chìa (`S04_B`/`S04_D`), xe đen của khách (`S05`).
* Mọi shot ≤ 8s (6–8s), mỗi cảnh 5–6 shot. Ngoại lệ shot > 8s: không có (thoại dài đã chia thành shot liền nhau, vd. `S06` Shot 1–2, `S04_A` Shot 2–3).

**Sửa logic và nâng twist (vòng kiểm tra):**

* `S01` Shot 1: clip kho thêm "cửa kho mở bằng thẻ từ" và "dưới mép găng lấp ló dây đồng hồ" — thẻ kho bến 7 nay có trên MỌI tuyến trước khi Phong rút nó từ túi Báo ở `S07_A` (trước chỉ có ở `S04_B`/`S04_D`); manh mối đồng hồ hiện trên mọi tuyến.
* `S01` Shot 3: Báo thêm "Em ra bến canh cả tối, không thấy ai lạ" — manh mối ngoại phạm ngược (Báo vắng mặt lúc 21:00, giấu ngay trong lời khai), trả ở `S06` Shot 2 (Tuấn: "Vậy cả tối nay, ai ở ngoài bến 7?") và `S07_A` Shot 2.
* `S04_B` Shot 1: lỗi giữ đạo cụ — điện thoại Tuấn đã nằm trong tay Phong từ `S03_A`, nay đàn em của Tuấn chỉ đặt dao; Báo lộn túi vest lấy chùm chìa.
* `S04_A` Shot 3: Quách lộ có nội gián là cố ý khiêu khích ("Phong nghe đó hả? … Đoán đi."), không còn là lỡ miệng vô lý.
* `S05` Shot 5: Phong nhận ra Quách biết Tuấn bị giữ (trên tuyến 2B không ai báo cho Quách) — tai mắt ở bên trong, beat BỊ DỒN rõ hơn.
* `S07_A` Shot 2: bỏ "Chỉ còn mày đứng" (sai — đàn em hai bên cũng đứng), thay bằng câu chốt gộp hai manh mối: "Cả tối mày ở bến. Cả đêm mày đứng cạnh tao. Quách nói đúng một câu."
* `S07_A` Shot 4: tin nhắn giả "Két mở xong" gửi trước 02:00 thiếu lý → "Tuấn xong rồi. Phong không đổi mã. Rút xe kẻo lộ." (Quách rút xe vì tin nội gián, 02:00 mới phát hiện SAI MÃ).
* Tóm tắt: thêm động cơ Báo tự đưa clip cho Phong (đổ tội cho Tuấn, xin xử để diệt người làm chứng).

**Hoàn thiện lần cuối:**

* Kiểm bằng script `enum_93.py` (parse file): 20 tuyến, mọi nút tới được, không ngõ cụt; tổ hợp cờ thực tế M, D, MD (không có ∅ vì lựa chọn 1 luôn đặt một cờ); mọi lựa chọn mở ≥ 2 phương án ở mọi tổ hợp (5A khóa khi thiếu cờ → còn 5B/5C); mỗi cờ đặt trên 3 lựa chọn, đọc ở 5A; `END_ONG_TRUM` 4 tuyến, `END_VAN_NO_MAU` 8, `END_KET_SAT_RONG` 8; không lựa chọn nào trùng đích + trùng cờ.
* `S05` Shot 4–5 (lỗ logic): suy luận "Quách biết Tuấn đang bị giữ → có tai mắt bên trong" sai trên tuyến 3A (Tuấn tự báo Quách qua cuộc gọi ở `S04_A`). Nay tin nhắn Quách tới đúng giây ngón cái Phong chạm nút đổi mã, Báo vừa rời tay khỏi máy tính bảng — suy luận đúng trên cả 4 tuyến vào `S05`. Trả ở `S07_A` Shot 3: đổi mã khi Báo đã bị ghìm, "lần này máy không rung".
* Lựa chọn 5 (spoil): nhãn 5A "quay sang kẻ đứng cạnh mình" chỉ thẳng vào Báo kể cả khi khóa → "Tha mạng Tuấn, đổi mã két và gọi tên kẻ mở két lúc chín giờ" (câu hỏi đã được Tuấn đặt ra ở `S06`, không lộ tên). Mermaid cập nhật theo.
* `S07_C` + 5C (lỗ logic): người của Quách đã có mã, Báo không có lý do tự mở két → 5C nay là "Đổi mã, chỉ đọc mã mới cho Báo, cho Tuấn theo Báo ra bến 7 chuộc tội": Báo cần đúng mã mới Phong vừa ghé tai đọc (đảo lại cảnh Báo ghé tai Phong ở `S01`), 02:10 tự mở két. Thêm Shot 5: Quách giữ lời "đổi một số, câu lạc bộ cháy" → Bad mất cả lô hàng lẫn câu lạc bộ, đúng câu Phong tự đọc giá. VO kết Bad viết lại cho khớp.
* Cơ chế twist: thêm đoạn "Cơ chế" ở Tóm tắt (Báo mượn thẻ của Tuấn chiều nay, thử mã lúc chín giờ cho Quách, két tự gửi nhật ký về máy Phong nên Báo phải tới trước đổ tội) + `S01` Shot 3 hình ảnh thông báo chưa đọc "KÉT BẾN 7 · MỞ" trên điện thoại Phong — trả lời câu hỏi "sao nội gián lại tự mang clip tới?".
* `S07_A`: Shot 4 thêm cách mở khóa điện thoại Báo (ấn ngón cái, như `S04_C`), 6s → 8s; Shot 6 thêm cái giá hiện hình: hai bên Phong đều trống (6s → 7s). Cái giá 5A ghi lại: mất cả hai cánh tay.
* Cờ `dau_vet_ket` (thẻ tập): "kẻ mở két không phải Tuấn" thừa (Phong ngồi với Tuấn từ tám giờ) → "chỉ vào kẻ thật sự mở két — một người trong nhà".

**(b) Cờ — đặt / đọc / bảng chân trị:**

| Cờ | Đặt ở | Cảnh cho thấy | Đọc ở |
|---|---|---|---|
| `mat_lenh_quach` ĐÃ NGHE MẬT LỆNH QUÁCH THIÊN | 1B, 3A, 4A | `S02_B` Shot 2, `S04_A` Shot 3–4, `S04_C` Shot 3–4 | 5A |
| `dau_vet_ket` ĐÃ THẤY DẤU VẾT KẺ MỞ KÉT | 1A, 3B, 4B | `S02_A` Shot 2, `S04_B` Shot 2–4, `S04_D` Shot 2–4 | 5A |

Cờ chỉ xóa ở `S01`. Kết: `END_ONG_TRUM` = 5A ∧ hai cờ; `END_VAN_NO_MAU` = 5B (mọi tổ hợp); `END_KET_SAT_RONG` = 5C (mọi tổ hợp). Đủ hai cờ: 1A-2A-3A, 1A-2B-4A, 1B-2A-3B, 1B-2B-4B (4/8 đường) — ở lựa chọn 3/4 người chơi phải chọn đúng lá cờ lựa chọn 1 chưa cho.

**(c) Phương án mở ở LỰA CHỌN 5 theo tổ hợp cờ:**

| mat_lenh_quach | dau_vet_ket | Mở |
|---|---|---|
| có | có | 5A, 5B, 5C |
| có | không | 5B, 5C |
| không | có | 5B, 5C |
| không | không | (không đạt được: 1A hoặc 1B luôn đặt một cờ) — nếu có thì 5B, 5C |

**(d) Thời lượng theo đường:** mọi đường qua 7 cảnh: S01 40 + S02 35 + S03 35 + S04 35 + S05 35 + S06 35 = 215s, cộng cảnh kết (5A 43s, 5B 35s, 5C 42s): ngắn nhất ≈ 250s (5B), trung vị ≈ 257s, dài nhất ≈ 258s (5A).

**Hậu kỳ:** 14 cảnh `S..` + 3 kết `END_` = 17 hậu kỳ (≤ 20).

**(e) Lựa chọn yếu nhất:** LỰA CHỌN 2 — tự nó không đặt cờ; nó chỉ quyết định người chơi gặp LỰA CHỌN 3 hay 4 (hai bộ phương án đối xứng, mỗi bên một cờ). Rủi ro: người chơi chọn 1A rồi 3B/4B (cùng cờ) sẽ khóa kết True mà không thấy lý do ngay; gợi ý chơi lại ở các kết đã nói rõ. Lựa chọn 2 vẫn không đổi cờ (giữ đúng 2 cờ), nhưng đổi cảnh và bộ manh mối: 2A cho Tuấn khai tên Quách, 2B giao Tuấn cho Báo và lộ con dao Báo nóng lòng dùng (`S03_B`, `S04_D`).

**(f) Giữ nguyên nguyên văn:** tóm tắt mở đầu; toàn bộ thoại gốc ("Mật mã đó, mày đưa cho ai?", "Sao lại là bọn tao bị vây?!", "Tao chỉ muốn một đường sống!", "Trong giới này không có chữ nếu."); 6 nhãn lựa chọn gốc 1A/1B/2A/2B/3A/3B; mô tả kết "Giữ thế thượng phong giữa đàn em" / "Cái kết dứt khoát khép lại sự phản bội"; bối cảnh/ánh sáng và các shot gốc của S01–S04 (S02 Shot 3 thêm chữ "vùng ra", S03 Shot 2 ghi rõ "điện thoại của Tuấn"). Thoại gốc S03 Shot 3 (một dòng có "—") tách thành hai dòng thoại.

**(g) Lỗ hổng của bản 1:1 và cách sửa:**

* "Kẻ thù / kẻ đứng sau" không danh tính → Quách Thiên (đặt ở `S01`), và tầng sâu hơn là Báo (twist).
* Lô hàng, két sắt không lên hình → `S01` Shot 1–2 (camera kho, két, giờ tàu cập), dùng lại ở `S05`, `S07_*`.
* `S01` Phong hỏi mật mã mà không có lý do → clip két 21:00 "mở thành công" và "chỉ anh với Tuấn biết".
* "Bọn tao bị vây" không có đồng bọn; tiếng bước chân ngoài cửa → hai "vị khách" Tuấn dẫn tới cho giao dịch, bị người của Phong ghìm ngoài hành lang.
* 1B "giả vờ say" không được nhắc ở `S02` → `S02_B` riêng (Phong giả say, đọc tin nhắn).
* "Điện thoại/tín hiệu rung" chưa thiết lập → điện thoại Tuấn úp trên bàn ở `S01`, bị thu ở `S02_*`.
* 3A/3B cùng về một `S04` không có cuộc gọi hay tước quyền → `S04_A` (cuộc gọi) và `S04_B` (tước quyền) riêng.
* Lựa chọn 1–2 chỉ hình thức → mỗi nhánh có cảnh riêng và đặt cờ / mở bộ lựa chọn khác.
* Đàn em không thoại, không số lượng → Báo có thoại; đàn em của Tuấn (2 người) chỉ ở `S04_B`.
* Ly thủy tinh vỡ ở `S02` không nhắc lại → không cần (đạo cụ một lần); ly whiskey của Phong dùng lại ở `S07_C`.
* Tên kết `VAN_NO_MAU` đọc là "Vẫn Nợ Máu" (giữ như bản 1:1; có thể là "Ván Nợ Máu" — chưa chắc).

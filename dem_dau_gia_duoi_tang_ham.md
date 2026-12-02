# KỊCH BẢN PHÂN NHÁNH — ĐÊM ĐẤU GIÁ DƯỚI TẦNG HẦM

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Đêm Đấu Giá Dưới Tầng Hầm (Bí ẩn  T.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: Đêm Đấu Giá Dưới Tầng Hầm (Bí ẩn / Tội phạm kịch tính – Ván bài giấu mặt – Twist người thắng cuộc)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật Việt (Hoài Nam, Gia Huy, Minh Châu) |
| Thể loại · cơ chế | Bí ẩn / Tội phạm kịch tính – Ván bài giấu mặt – Twist người thắng cuộc · Hoài Nam đấu giá với Gia Huy để giành chiếc hộp chứa hồ sơ danh tính thật của kẻ đứng sau; người điều phối Minh Châu mới là người cầm bản gốc |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng đấu giá tầng hầm — đêm kín cửa (S01, S02) · B: Hành lang & khu vực bàn giao tầng hầm, cầu thang lên mặt đất (S03, S04) |
| Nhân vật | `hoai_nam` Hoài Nam (người thách đấu; vest tối màu cắt may gọn, lạnh lùng quyết đoán) · `gia_huy` Gia Huy (đối thủ; vest sáng/bóng bẩy, tự tin hiếu thắng) · `minh_chau` Minh Châu (người điều phối; vest/đầm tối màu sắc sảo, điềm đạm) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_KE_XOAY_VAN_BAI` · `END_CON_BAI_MOI` (bản gốc liệt kê hai kết, chưa ghi loại và chưa ghi điều kiện/lựa chọn dẫn tới) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Phiên đấu giá kín dưới tầng hầm, Gia Huy ra giá gấp đôi, Hoài Nam đáp trả"] --> C1{"LỰA CHỌN 1: rẽ nhánh sang S02"}
    C1 -->|"1A · Nâng giá dứt khoát, ép Gia Huy lộ giới hạn"| S02["S02 · A: Cuộc nâng giá nghẹt thở quanh tủ kính"]
    C1 -->|"1B · Dừng nâng giá, quan sát Gia Huy và Minh Châu"| S02
    C1 -->|"1C · Hỏi thẳng nguồn gốc món vật phẩm"| S02
    S02 --> C2{"LỰA CHỌN 2: rẽ nhánh sang S03"}
    C2 -->|"2A · Nhường lượt trả giá cuối cho Gia Huy"| S03["S03 · B: Hành lang bàn giao, hộp mở ra thiết bị định vị đỏ, Gia Huy sững sờ"]
    C2 -->|"2B · Đòi kiểm tra hộp trước khi bàn giao"| S03
    C2 -->|"2C · Ra tín hiệu riêng cho Minh Châu đổi luật"| S03
    S03 --> C3{"LỰA CHỌN 3: rẽ nhánh sang S04"}
    C3 -->|"3A · Thu hồi thông tin từ thiết bị định vị, dứt điểm Gia Huy"| S04["S04 · B: Cầu thang dẫn lên mặt đất, Hoài Nam bước lên, Gia Huy đứng sững"]
    C3 -->|"3B · Minh Châu công bố danh sách kẻ đứng sau"| S04
    C3 -->|"3C · Dùng chiếc hộp làm đòn bẩy trao đổi với Gia Huy"| S04
    S04 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"Bản gốc chưa ghi điều kiện"| E_A(["ENDING 1 · Kẻ Xoay Ván Bài"])
    K -->|"Bản gốc chưa ghi điều kiện"| E_B(["ENDING 2 · Còn Bài Mới"])
    style K fill:#ddd,stroke:#888,color:#333
```

### Mở đầu / Tóm tắt

Tại một phiên đấu giá kín dưới tầng hầm dành cho giới quyền lực, món vật phẩm bí ẩn — chiếc hộp chứa hồ sơ danh tính thật của kẻ đứng sau — đẩy giá lên mức nghẹt thở khi hai đối thủ không đội trời chung liên tục nâng giá để giành quyền kiểm soát.

**Twist cốt lõi:** Người thắng phiên đấu giá với mức giá cao nhất không hề có ý định giữ chiếc hộp — mà chính người điều phối/người đứng ra đấu giá mới là người cầm bản gốc, còn chiếc hộp vừa bán ra chỉ chứa định vị dẫn thẳng tới nơi ẩn náu của kẻ đã mua nó.

### Tuyến nhân vật

Nhân vật & tạo hình: Người thách đấu — Hoài Nam (vest tối màu cắt may gọn gàng, thần thái lạnh lùng và quyết đoán), Đối thủ — Gia Huy (vest sáng/bóng bẩy, vẻ mặt tự tin hiếu thắng), Người điều phối — Minh Châu (trang phục vest/đầm tối màu sắc sảo, phong thái điềm đạm làm chủ cuộc chơi).

### S01 · Phòng đấu giá tầng hầm — Đêm kín cửa (25s)

**Bối cảnh & neo không gian:** Phòng đấu giá tối sang trọng với bàn tròn/bàn dài đặt đèn bàn nhỏ, bục trưng bày có tủ kính chiếu sáng món vật phẩm ở trung tâm và cửa ra vào cách âm phía sau.

**Ánh sáng & màu sắc:** Ánh đèn rọi tập trung vào tủ kính vật phẩm và ánh đèn bàn vàng dịu, phần còn lại chìm trong sắc tối trầm; tông đen – vàng ánh kim – xanh trầm tạo cảm giác bí mật, căng thẳng.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng đấu giá kín đáo dưới tầng hầm; Hoài Nam và Gia Huy ngồi ở hai phía đối diện quanh bàn, ánh mắt khóa chặt vào tủ kính trung tâm.

**Shot 2 (7s · Trung cảnh):** Minh Châu đứng cạnh bục trưng bày, giọng điềm tĩnh công bố mức giá khởi điểm cho món vật phẩm đặc biệt.

**Shot 3 (6s · Cận cảnh):** Chiếc hộp kim loại/gỗ tối màu nằm gọn trong tủ kính dưới ánh đèn rọi sắc nét.

**Shot 4 (6s · Cận mặt & thoại):**

**GIA HUY:** "Tôi trả gấp đôi mức giá hiện tại. Thứ này thuộc về tôi."

**HOÀI NAM:** "Tiền nhiều chưa chắc đã giữ được thứ không thuộc về mình."

**[LỰA CHỌN 1: luồng rẽ nhánh sang S02]**

* **1A** · Hoài Nam nâng giá dứt khoát để ép Gia Huy lộ giới hạn tài chính
* **1B** · Hoài Nam dừng nâng giá, quan sát kỹ phản ứng của Gia Huy và Minh Châu
* **1C** · Hoài Nam đặt câu hỏi trực diện về nguồn gốc món vật phẩm trước mặt tất cả

→ S02.

### S02 · Cuộc nâng giá nghẹt thở — Vẫn tại phòng đấu giá tầng hầm (25s)

**Bối cảnh & neo không gian:** Giữ nguyên tủ kính vật phẩm ở trung tâm, bàn đấu giá với bảng số/tín hiệu và Minh Châu đứng bên bục.

**Ánh sáng & màu sắc:** Ánh sáng rọi tăng độ tương phản trên gương mặt hai người đấu giá khi con số đẩy lên đỉnh điểm.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Gia Huy liên tục ra tín hiệu nâng giá với nụ cười hiếu thắng, tin chắc mình đang dồn ép Hoài Nam.

**Shot 2 (6s · Cận cảnh):** Ánh mắt Minh Châu lướt qua cả hai người với vẻ bình thản khó đoán, ngón tay khẽ gõ lên bục điều khiển.

**Shot 3 (6s · Trung cảnh):** Hoài Nam giữ vẻ mặt không đổi, ánh nhìn chuyển từ chiếc hộp sang Minh Châu một nhịp ngắn.

**Shot 4 (6s · Cận mặt & thoại):**

**GIA HUY:** "Cậu chùn bước rồi sao, Hoài Nam?"

**HOÀI NAM:** "Có những cái bẫy, để người khác trả tiền mua lấy thì thú vị hơn."

**[LỰA CHỌN 2: luồng rẽ nhánh sang S03]**

* **2A** · Nhường lại lượt trả giá cuối để Gia Huy tự chốt mức giá cao nhất
* **2B** · Ra điều kiện kiểm tra chiếc hộp ngay trước khi bàn giao
* **2C** · Đưa ra tín hiệu riêng cho Minh Châu để đổi luật phiên đấu giá

→ S03.

### S03 · TWIST CHIẾC HỘP ĐỊNH VỊ — Hành lang & khu vực bàn giao tầng hầm (25s)

**Bối cảnh & neo không gian:** Hành lang tối sang trọng nối từ phòng đấu giá ra khu vực bàn giao và cầu thang thoát hiểm, ánh đèn vách vàng nhạt hắt dọc lối đi.

**Ánh sáng & màu sắc:** Ánh đèn vách vàng trầm tương phản với bóng tối hành lang, làm bật lên sự đảo chiều khi chiếc hộp được mở ra.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Gia Huy ôm chiếc hộp thắng đấu giá bước ra hành lang với vẻ đắc thắng; Minh Châu bước tới trao biên nhận và kích hoạt tín hiệu.

**Shot 2 (7s · Cận cảnh):** Khi chiếc hộp mở ra, bên trong không phải hồ sơ gốc mà là thiết bị phát tín hiệu định vị đang nháy sáng đỏ, khiến Gia Huy sững sờ.

**Shot 3 (6s · Toàn cảnh):** Hoài Nam đứng ở đầu hành lang với phong thái ung dung, trong khi lối ra phía sau Gia Huy bị khóa lại.

**Shot 4 (6s · Cận mặt & thoại):**

**GIA HUY:** "Cái này là sao?! Bản hồ sơ đâu?!"

**MINH CHÂU:** "Hồ sơ gốc đang ở nơi an toàn. Còn chiếc hộp này vừa ghi lại chính xác vị trí của anh."

**[LỰA CHỌN 3: luồng rẽ nhánh sang S04]**

* **3A** · Hoài Nam bước tới thu hồi thông tin từ thiết bị định vị và dứt điểm Gia Huy
* **3B** · Minh Châu công bố danh sách kẻ đứng sau đứng đằng sau phiên đấu giá
* **3C** · Hoài Nam dùng chính chiếc hộp làm đòn bẩy trao đổi với Gia Huy

→ S04.

### S04 · Ánh đèn cầu thang dẫn lên mặt đất — Kết thúc ván đấu (25s)

**Bối cảnh & neo không gian:** Lối cầu thang/cửa ra từ tầng hầm dẫn lên khu vực sảnh sáng đèn phía trên, chiếc hộp nằm gọn trên bàn kiểm soát.

**Ánh sáng & màu sắc:** Ánh sáng trắng ấm từ lối lên phía trên hòa cùng sắc tối của tầng hầm, khép lại cuộc chơi ngầm.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Cửa thoát tầng hầm mở ra ánh sáng rõ nét; Hoài Nam bước lên phía trên, để lại Gia Huy đứng sững trong hành lang tối.

**Shot 2 (6s · Trung cảnh):** Minh Châu khép lại hồ sơ phiên đấu giá, thần thái bình thản và dứt khoát.

**Shot 3 (6s · Cận cảnh):** Ánh mắt sắc bén của Hoài Nam khép lại cuộc đấu trí ngầm.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định khi cánh cửa khép lại.

### CÁC KẾT CỤC

#### END_KE_XOAY_VAN_BAI · ENDING 1 – Kẻ Xoay Ván Bài *(bản gốc chưa ghi loại)*

*Điều kiện:* bản gốc chưa ghi.

Ending: END_KE_XOAY_VAN_BAI (Hoài Nam và Minh Châu lật ngược hoàn toàn ván đấu giá, biến kẻ mua đắt thành kẻ lộ diện)

#### END_CON_BAI_MOI · ENDING 2 – Còn Bài Mới *(bản gốc chưa ghi loại)*

*Điều kiện:* bản gốc chưa ghi.

Ending: END_CON_BAI_MOI (Phiên đấu giá khép lại nhưng tín hiệu cuối cùng mở ra một mục tiêu lớn hơn).

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê `END_KE_XOAY_VAN_BAI` / `END_CON_BAI_MOI` ở cuối `S04`, không nói lựa chọn nào dẫn tới kết nào. Sơ đồ đi qua nút "Kiểm tra: bản gốc chưa ghi điều kiện" (xám); chưa có điểm chơi lại và chưa ghi loại kết.
* **Cả ba lựa chọn đều hội tụ và không đổi gì:** 1A/1B/1C → `S02`, 2A/2B/2C → `S03`, 3A/3B/3C → `S04`; cảnh sau dùng một bản thoại/shot duy nhất, không có cờ, nên các lựa chọn chưa có hậu quả.
* **Mâu thuẫn giữa lựa chọn và twist:** 2B "kiểm tra chiếc hộp ngay trước khi bàn giao" lẽ ra lộ thiết bị định vị trước `S03`, nhưng `S03` vẫn mở hộp lần đầu; 3A/3B/3C (thu hồi thông tin, công bố danh sách, dùng hộp làm đòn bẩy) đều đi tới cùng một `S04` không nhắc đến lựa chọn.
* **Chi tiết chưa trả:** danh tính "kẻ đứng sau" (hồ sơ trong hộp, danh sách ở 3B) không bao giờ được nêu; "tín hiệu cuối cùng mở ra một mục tiêu lớn hơn" (`END_CON_BAI_MOI`) không có trên hình ở `S04`; bản gốc nói người thắng đấu giá "không có ý định giữ chiếc hộp", nhưng `S03` Gia Huy ôm hộp như thể giữ nó.
* **Bản gốc không ghi câu hỏi cho từng lựa chọn:** tiêu đề `[LỰA CHỌN n: luồng rẽ nhánh sang …]` lấy từ dòng "→ S0x" sau mỗi khối lựa chọn của bản gốc. Bản gốc có lỗi chính tả/lặp từ ở 3B ("kẻ đứng sau đứng đằng sau") — giữ nguyên.
* **Tên kết cục:** bản gốc chỉ ghi ID; tên hiển thị "Kẻ Xoay Ván Bài" / "Còn Bài Mới" là phục hồi dấu từ ID.
* **Ba nhân vật có tên trong cùng một khung hình** (S01, S03): vượt quy ước ≤ 2 nhân vật có tên/khung của Mức 3. Lựa chọn có 3 phương án mỗi nút (quy ước gợi ý 2 mặc định, tối đa 3).
* **Thời lượng:** mọi đường đều 4 cảnh × 25s = 100s (dưới gợi ý đường ngắn nhất ≥ 180s).
* **Prompt AI:** mục "Prompt AI (Kịch bản 34)" của bản gốc không đưa vào trang Mức 1 (Mức 1 không chứa prompt ảnh/video); còn nguyên trong file .txt gốc.

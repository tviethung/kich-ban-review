# KỊCH BẢN PHÂN NHÁNH — BUỔI LIVESTREAM CUỐI CÙNG CỦA ẢNH HẬU

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Buổi Livestream Cuối Cùng Của Ảnh H.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật Trung (Thẩm Miên) |
| Thể loại · cơ chế | Giới giải trí / Twist truyền thông – Kẻ bị bóc phốt hóa người giăng bẫy trực tiếp · Ảnh hậu Thẩm Miên bất ngờ bị chính người quản lý thân cận và đàn em cùng công ty tung tin chèn ép, cướp vai diễn ngay trước buổi họp báo/livestream ra mắt phim mới; buổi livestream hóa ra là phòng thu phát sóng độc lập do chính cô kiểm soát đường truyền, nơi bằng chứng của người quản lý bị phát trực tiếp |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng chờ/trang điểm hậu trường livestream (S01) · B: Sân khấu / phòng quay livestream với màn hình LED (S02, S03) · C: Hành lang thảm đỏ / cửa ra xe (S04) |
| Nhân vật | Thẩm Miên (ảnh hậu) · Người quản lý · Đàn em cùng công ty |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_NU_HOANG_TRUYEN_THONG` · `END_PHO_BAY_TOAN_BO` (bản gốc chưa ghi loại và điều kiện dẫn tới từng kết) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng chờ hậu trường · 5 phút trước giờ lên sóng · kịch bản xin lỗi"] --> C1{"LỰA CHỌN 1 · cuối S01"}
    C1 -->|"1A · Cầm kịch bản xin lỗi bước ra sân khấu"| S2["S02 · Lên sóng trực tiếp · ON AIR · bản thu âm gốc"]
    C1 -->|"1B · Để lại kịch bản, mang USB / máy tính bảng"| S2
    S2 --> C2{"LỰA CHỌN 2 · cuối S02"}
    C2 -->|"2A · Phát đoạn ghi âm hậu trường lên loa và LED"| S3["S03 · Twist trên màn hình lớn · bằng chứng phát trực tiếp"]
    C2 -->|"2B · Chiếu hợp đồng ăn chặn và tin nhắn dàn dựng"| S3
    S3 --> C3{"LỰA CHỌN 3 · cuối S03"}
    C3 -->|"3A · Tuyên bố chấm dứt hợp đồng trên sóng"| S4["S04 · Rời ánh đèn sân khấu · hành lang thảm đỏ · cửa ra xe"]
    C3 -->|"3B · Chuyển bằng chứng cho đơn vị pháp lý"| S4
    S4 --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"bản gốc chưa ghi · kết 1"| E_A(["ENDING 1 · Nữ Hoàng Truyền Thông"])
    K -->|"bản gốc chưa ghi · kết 2"| E_B(["ENDING 2 · Phơi Bày Toàn Bộ"])
    style K fill:#eee,stroke:#999
```

### Tuyến nhân vật
* **Thẩm Miên:** đầm đen cắt xẻ tinh tế/vest lụa sang trọng, khuyên tai ngọc trai nhỏ, thần thái điềm tĩnh rực sáng.
* **Người quản lý:** vest tối màu, vẻ ngoài lo lắng giả tạo.
* **Đàn em cùng công ty:** váy trắng tinh khôi, biểu cảm giả vờ yếu đuối.

---

Buổi Livestream Cuối Cùng Của Ảnh Hậu (Giới giải trí / Twist truyền thông – Kẻ bị bóc phốt hóa người giăng bẫy trực tiếp)

**Mở đầu / Tóm tắt:** Ảnh hậu Thẩm Miên bất ngờ bị chính người quản lý thân cận và đàn em cùng công ty tung tin chèn ép, cướp vai diễn ngay trước buổi họp báo/livestream ra mắt phim mới. Khi Thẩm Miên xuất hiện trên sóng trực tiếp với vẻ mặt bình thản, cả công ty đều tưởng cô tới để cúi đầu xin lỗi công chúng.

**Twist cốt lõi:** Toàn bộ buổi livestream không phải màn xin lỗi của Thẩm Miên, mà là phòng thu phát sóng độc lập do chính cô kiểm soát đường truyền — nơi mọi đoạn ghi âm hậu trường và hợp đồng ăn chặn của người quản lý bị phát trực tiếp lên màn hình lớn trước hàng triệu người xem.

### S01 · Phòng chờ hậu trường livestream — 5 phút trước giờ lên sóng (25s)
**Bối cảnh & neo không gian:** Phòng trang điểm/hậu trường có bàn gương gắn dãy bóng đèn sáng, ghế da, máy tính bảng theo dõi bình luận trực tiếp và cánh cửa dẫn ra sân khấu/phòng phát sóng phía sau.

**Ánh sáng & màu sắc:** Đèn gương trang điểm vàng trắng sáng rực chiếu vào gương mặt nhân vật, hậu cảnh hơi tối tạo chiều sâu điện ảnh; tông đen – vàng ánh kim – trắng sáng.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Thẩm Miên ngồi trước bàn gương chỉnh lại khuyên tai; người quản lý và đàn em đứng phía sau với vẻ mặt ép buộc.

**Shot 2 (7s · Trung cảnh):** Người quản lý đặt tờ kịch bản xin lỗi lên bàn gương, giục Thẩm Miên đọc đúng từng chữ để cứu vãn hình ảnh.

**Shot 3 (6s · Cận cảnh):** Trên màn hình máy tính bảng bên cạnh, dòng bình luận công kích Thẩm Miên chạy liên tục; ngón tay cô khẽ chạm tắt màn hình.

**Shot 4 (6s · Cận mặt & thoại):** **Đàn em:** "Chị Miên, em cũng chỉ muốn tốt cho chị thôi." — **Thẩm Miên** nhìn qua gương mỉm cười nhạt: "Kịch bản hay đấy, nhưng hơi cũ."

**[LỰA CHỌN 1]**
* **1A** · Cầm tờ kịch bản xin lỗi bước thẳng ra sân khấu phát sóng → `S02`.
* **1B** · Để lại tờ kịch bản trên bàn, chỉ mang theo một chiếc USB/máy tính bảng nhỏ → `S02`.

### S02 · Lên sóng trực tiếp — Sân khấu / Phòng quay livestream (25s)
**Bối cảnh & neo không gian:** Bục phát sóng hiện đại với phông nền màn hình LED lớn phía sau, bàn kính đặt micro, đèn quay phim rọi thẳng và khung theo dõi lượng người xem trực tiếp.

**Ánh sáng & màu sắc:** Đèn studio trắng rực rỡ tập trung vào vị trí của Thẩm Miên, tạo khí chất ngôi sao áp đảo mọi góc máy.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Thẩm Miên bước tới ngồi vững vàng trước bàn micro; bên cạnh là người quản lý và đàn em đang diễn vẻ buồn bã.

**Shot 2 (6s · Cận cảnh):** Đèn báo "ON AIR / LIVE" bật đỏ rực; hàng triệu mắt xem đổ dồn vào khung hình.

**Shot 3 (6s · Trung cảnh):** Người quản lý vừa mở lời dẫn dắt hướng dư luận thì Thẩm Miên nhẹ nhàng ngắt micro của đối phương.

**Shot 4 (6s · Cận mặt & thoại):** **Thẩm Miên** nhìn thẳng ống kính: "Trước khi xin lỗi, tôi muốn mời mọi người nghe một bản thu âm gốc."

**[LỰA CHỌN 2]**
* **2A** · Phát thẳng đoạn ghi âm hậu trường lên hệ thống loa và màn hình LED → `S03`.
* **2B** · Chiếu song song hợp đồng ăn chặn và tin nhắn dàn dựng → `S03`.

### S03 · TWIST BÙNG NỔ TRÊN MÀN HÌNH LỚN — Vẫn tại sân khấu livestream (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bục phát sóng, bàn micro và màn hình LED khổng lồ phía sau đang sáng rực bằng chứng.

**Ánh sáng & màu sắc:** Ánh sáng từ màn hình LED hắt lên gương mặt tái mét của người quản lý và đàn em, tương phản hoàn toàn với vẻ ung dung của Thẩm Miên.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Màn hình LED phía sau hiện rõ sóng âm ghi âm và từng trang hợp đồng giả mạo trước toàn bộ ống kính.

**Shot 2 (7s · Trung cảnh):** Người quản lý hoảng loạn lao tới định ngắt nguồn phát nhưng đội kỹ thuật riêng của Thẩm Miên đã khóa toàn bộ quyền điều khiển.

**Shot 3 (6s · Cận cảnh):** Gương mặt đàn em sụp đổ lớp mặt nạ ngây thơ, không thốt nên lời trước máy quay.

**Shot 4 (6s · Cận mặt & thoại):** **Người quản lý:** "Cô dám phá hủy tất cả sao?!" — **Thẩm Miên:** "Tôi chỉ đang trả lại sự thật cho khán giả."

**[LỰA CHỌN 3]**
* **3A** · Tuyên bố chấm dứt hợp đồng ngay trên sóng trực tiếp → `S04`.
* **3B** · Chuyển giao toàn bộ bằng chứng cho đơn vị pháp lý trước ống kính → `S04`.

### S04 · Rời khỏi ánh đèn sân khấu — Hành lang thảm đỏ / Cửa ra xe (25s)
**Bối cảnh & neo không gian:** Hành lang kính sang trọng nối từ phim trường ra khu vực xe đón, ánh đèn flash/đèn hành lang sáng rõ, cửa kính mở ra đêm thành phố.

**Ánh sáng & màu sắc:** Ánh sáng vàng trắng sang trọng, tôn lên bước đi kiêu hãnh và tự do của Thẩm Miên.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Thẩm Miên bước dọc hành lang rời khỏi phim trường trong tiếng vỗ tay/ánh nhìn ngưỡng mộ từ ê-kíp.

**Shot 2 (6s · Trung cảnh):** Ở phía xa sau cửa kính, người quản lý và đàn em bị vây kín bởi câu hỏi và sự quay lưng.

**Shot 3 (6s · Cận cảnh):** Thẩm Miên tháo nhẹ thẻ tên công ty cũ đặt lên khay, ánh mắt rạng rỡ đầy tự chủ.

**Shot 4 (6s · Toàn cảnh chậm):** Cửa xe khép lại, khép lại màn lật kèo ngoạn mục nhất showbiz.

→ kết cục: `END_NU_HOANG_TRUYEN_THONG` / `END_PHO_BAY_TOAN_BO` (bản gốc chưa ghi điều kiện dẫn tới từng kết).

### CÁC KẾT CỤC

#### END_NU_HOANG_TRUYEN_THONG · ENDING 1 – Nữ Hoàng Truyền Thông *(loại: bản gốc chưa ghi)*
Thẩm Miên lấy lại toàn bộ danh dự ngay trên sóng trực tiếp và mở ra studio độc lập.

#### END_PHO_BAY_TOAN_BO · ENDING 2 – Phơi Bày Toàn Bộ *(loại: bản gốc chưa ghi)*
Kẻ dàn dựng bị phơi bày trước hàng triệu khán giả, không còn đường quay lại giới giải trí.

---

### Ghi chú lệch chuẩn
* **Lựa chọn 1, 2, 3 đều hội tụ:** cả hai phương án của mỗi lựa chọn dẫn tới cùng một cảnh tiếp theo, bản gốc không ghi khác biệt nào giữa các nhánh (checker sẽ báo FAKE/reconverging). Bản gốc không có cờ.
* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê `END_NU_HOANG_TRUYEN_THONG` / `END_PHO_BAY_TOAN_BO` sau S04, không nói lựa chọn nào dẫn tới kết nào, nên sơ đồ đi qua ô "Kiểm tra: bản gốc chưa ghi điều kiện". Bản gốc cũng không ghi loại kết (True/Bad/...) và không có câu gợi ý chơi lại.
* **Tên kết** (`Nữ Hoàng Truyền Thông`, `Phơi Bày Toàn Bộ`) lấy theo mã `END_` của bản gốc, thêm dấu; bản gốc không ghi tên hiển thị.
* **Lựa chọn không có tiêu đề câu hỏi** trong bản gốc, nên ghi là `LỰA CHỌN n`.
* **Thời lượng:** mỗi cảnh 25s × 4 cảnh = 100s, chưa có cảnh kết riêng; ngắn hơn gợi ý (đường ngắn nhất ≥ 180s, trung vị ~300s).
* **Chi tiết gài chưa trả:** USB/máy tính bảng nhỏ ở 1B không được dùng ở S02 (bản gốc nói về "đoạn ghi âm"); "đội kỹ thuật riêng của Thẩm Miên" xuất hiện lần đầu ở S03; việc Thẩm Miên có quyền kiểm soát đường truyền không được chuẩn bị ở S01.

### Prompt AI (Anchor + S01–S04)

Anchor: Backstage dressing room and modern live-broadcast studio stage, vanity mirror with bright bulbs, tablet showing live comments, huge LED backdrop screen on stage, glass desk with studio microphone, red ON AIR light, bright studio key lighting against dark cinema background, black-gold-white palette, showbiz revenge FMV style, consistent characters: poised top actress in sleek black silk dress with pearl earrings, fake-concerned manager in dark suit, fake-innocent junior actress in white dress.

S01: Wide shot of backstage dressing room with top actress adjusting pearl earrings at lit vanity mirror while manager and junior actress stand behind, medium shot of manager placing apology script on vanity table, close-up of actress tapping off hateful live comments on tablet.

S02: Wide shot on modern broadcast stage as top actress sits calmly at glass microphone desk beside manager and junior actress, close-up of red ON AIR indicator glowing, medium shot of actress smoothly muting manager's mic and looking into camera.

S03: Wide shot of huge LED stage screen suddenly displaying audio waveforms and forged contract pages live on air, medium shot of panicked manager failing to cut power as actress's tech crew locks console, close-up of junior actress's innocent mask crumbling.

S04: Wide shot along luxury glass corridor exiting studio toward waiting car, manager and junior actress trapped behind glass in background, close-up of actress placing old agency badge onto tray with confident smile, slow pullback.

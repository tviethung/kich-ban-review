# KỊCH BẢN PHÂN NHÁNH — BUỔI LIVESTREAM CUỐI CÙNG CỦA ẢNH HẬU (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `buoi_livestream_cuoi_cung_cua_anh_hau.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Thượng Hải, Trung Quốc · tiền CNY · tên nhân vật Trung (Thẩm Miên, Tiểu Chu) |
| Thể loại · cơ chế | Giới giải trí / Twist truyền thông – Kẻ bị bóc phốt hóa người giăng bẫy trực tiếp · Thẩm Miên bị chính người quản lý và đàn em tung tin chèn ép; cô chỉ có vài phút trước giờ lên sóng để quyết định mang theo thứ gì và dùng thứ gì. Cái giá: tung bằng chứng thiếu thì kẻ kia chối được; chọn cách chấm dứt càng ồn ào thì càng nhiều rủi ro |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng chờ hậu trường (S01) · B: Sân khấu / phòng quay livestream và cánh gà (S02_A, S02_A2, S03, S04_A, S04_B, S04_C, S05, S06_A, S06_B) · C: Hành lang thảm đỏ / cửa ra xe / trong xe (S07, S08) · D: Phòng điều khiển kỹ thuật phía sau sân khấu (S02_B, S02_B2) |
| Nhân vật | `tham_mien` Thẩm Miên (ảnh hậu, đầm đen cắt xẻ, khuyên tai ngọc trai) · `quan_ly` Người quản lý (vest tối màu, lo lắng giả tạo) · `dan_em` Đàn em cùng công ty (váy trắng, yếu đuối giả vờ) · `tieu_chu` Tiểu Chu (trưởng nhóm kỹ thuật riêng của Miên, áo phông đen, tai nghe) |
| Cờ | `co_ghi_am=true` (**CÓ GHI ÂM**): đặt ở 1B hoặc 2A; đọc ở 4A và ở ô Kiểm tra cuối truyện — gợi ý khóa: "Bạn chưa mang hay tải bản thu âm gốc" / "You never loaded the original recording" · `co_hop_dong=true` (**CÓ HỢP ĐỒNG**): đặt ở 1A hoặc 3A; đọc ở 4B và ở ô Kiểm tra cuối truyện — gợi ý khóa: "Bạn chưa có bản hợp đồng ăn chặn và tin nhắn dàn dựng" / "You have no copy of the skimming contract or the staged messages" |
| Cờ là gì? | **CÓ GHI ÂM** = Miên nắm trong tay bản thu âm gốc cuộc nói chuyện hậu trường của người quản lý. **CÓ HỢP ĐỒNG** = Miên nắm bản hợp đồng ăn chặn thù lao và chuỗi tin nhắn dàn dựng. Đủ cả hai mới đóng đinh được kẻ dàn dựng; thiếu một thì chỉ là "nửa sự thật" — trừ khi đàn em tự lỡ lời trên sóng (4C) và lấp phần thiếu |
| Kết cục | `END_NU_HOANG_TRUYEN_THONG` (True, đủ 2 cờ hoặc đi 4C, + 5A) · `END_PHO_BAY_TOAN_BO` (Bittersweet, đủ 2 cờ hoặc đi 4C, + 5B) · `END_NUA_SU_THAT` (Bad, thiếu 1 cờ và không đi 4C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng chờ hậu trường · 5 phút trước giờ lên sóng"] --> C1{"LỰA CHỌN 1: Mang gì ra sân khấu?"}
    C1 -->|"1A · Cầm tập kịch bản xin lỗi (đặt cờ CÓ HỢP ĐỒNG)"| S2A["S02_A · Cánh gà · bìa kẹp hồ sơ lòi ra tờ giấy lạ"]
    C1 -->|"1B · Để kịch bản, mang USB và máy tính bảng (đặt cờ CÓ GHI ÂM)"| S2B["S02_B · Phòng điều khiển · USB cắm vào bảng điều khiển"]
    S2A --> C2{"LỰA CHỌN 2: Nhờ kỹ thuật tải bản thu âm?"}
    S2B --> C3{"LỰA CHỌN 3: Nhờ lọc thêm hồ sơ công ty?"}
    C2 -->|"2A · Nhắn Tiểu Chu tải bản thu âm từ máy chủ (đặt cờ CÓ GHI ÂM)"| S2A2["S02_A2 · Hành lang kỹ thuật · Tiểu Chu tải ghi âm, quản lý nghi ngờ"]
    S2A2 --> S3
    C2 -->|"2B · Ra thẳng sân khấu, không gọi ai"| S3
    C3 -->|"3A · Nhờ Tiểu Chu lọc hợp đồng và tin nhắn (đặt cờ CÓ HỢP ĐỒNG)"| S2B2["S02_B2 · Phòng điều khiển · hợp đồng và tin nhắn hiện lên"]
    S2B2 --> S3
    C3 -->|"3B · Chỉ khóa đường truyền rồi ra sân khấu"| S3
    S3["S03 · Lên sóng trực tiếp · ON AIR · Miên ngắt mic quản lý"] --> C4{"LỰA CHỌN 4: Tung quân bài nào?"}
    C4 -->|"4A · Phát bản thu âm gốc lên loa và LED (cần cờ CÓ GHI ÂM: đi 1B hoặc 2A)"| S4A["S04_A · Bản thu âm vang khắp phòng quay"]
    C4 -->|"4B · Chiếu hợp đồng ăn chặn và tin nhắn dàn dựng (cần cờ CÓ HỢP ĐỒNG: đi 1A hoặc 3A)"| S4B["S04_B · Hợp đồng giả mạo hiện trên màn hình LED"]
    C4 -->|"4C · Đưa micro cho đàn em nói trước, giữ bằng chứng lại"| S4C["S04_C · Đàn em diễn nạn nhân rồi lỡ lời"]
    S4A --> S5["S05 · Ngắt nguồn bất thành · quản lý hoảng loạn"]
    S4B --> S5
    S4C --> S5
    S5 --> C5{"LỰA CHỌN 5: Kết thúc màn lật kèo thế nào?"}
    C5 -->|"5A · Tuyên bố chấm dứt hợp đồng ngay trên sóng"| S6A["S06_A · Miên ký chấm dứt hợp đồng ngay trên sóng"]
    C5 -->|"5B · Chuyển bằng chứng cho đơn vị pháp lý trước ống kính"| S6B["S06_B · Luật sư lên sân khấu nhận bằng chứng"]
    S6A --> S7["S07 · Rời ánh đèn sân khấu · hành lang thảm đỏ · cửa ra xe"]
    S6B --> S7
    S7 --> K1{"Kiểm tra: đủ 2 cờ hoặc đã đi 4C?"}
    K1 -->|"Thiếu 1 cờ và chưa đi 4C"| S8["S08 · Trong xe đêm Thượng Hải · đơn phản tố của quản lý"]
    S8 --> E3(["ENDING 3 · Nửa Sự Thật"])
    K1 -->|"Đủ 2 cờ (ghi âm: 1B hoặc 2A · hợp đồng: 1A hoặc 3A) hoặc đã đi 4C"| K2{"Kiểm tra: đi 5A hay 5B?"}
    K2 -->|"Đi 5A"| E1(["ENDING 1 · Nữ Hoàng Truyền Thông"])
    K2 -->|"Đi 5B"| E2(["ENDING 2 · Phơi Bày Toàn Bộ"])
```

### Tuyến nhân vật
* **Thẩm Miên:** đầm đen cắt xẻ tinh tế/vest lụa sang trọng, khuyên tai ngọc trai nhỏ, thần thái điềm tĩnh rực sáng.
* **Người quản lý:** vest tối màu, vẻ ngoài lo lắng giả tạo.
* **Đàn em cùng công ty:** váy trắng tinh khôi, biểu cảm giả vờ yếu đuối.
* **Tiểu Chu (mới):** áo phông đen, tai nghe, ngồi sau bảng điều khiển; hiện trực tiếp ở S02_B, S02_B2, S06_B (sao lưu bằng chứng), S07, S08; ở các cảnh khác chỉ qua tai nghe/khung chat.

---

**Mở đầu / Tóm tắt:** Ảnh hậu Thẩm Miên bất ngờ bị chính người quản lý thân cận và đàn em cùng công ty tung tin chèn ép, cướp vai diễn ngay trước buổi livestream ra mắt phim mới. Cả công ty tưởng cô sẽ cúi đầu xin lỗi công chúng.

**Twist cốt lõi:** Buổi livestream không phải màn xin lỗi, mà là phòng thu phát sóng độc lập do chính Miên kiểm soát đường truyền — nơi bằng chứng của người quản lý bị phát trực tiếp lên màn hình lớn trước hàng triệu người xem.

### S01 · Phòng chờ hậu trường livestream — 5 phút trước giờ lên sóng (40s)
**Bối cảnh & neo không gian:** Phòng trang điểm/hậu trường có bàn gương gắn dãy bóng đèn sáng, ghế da, máy tính bảng theo dõi bình luận và cánh cửa dẫn ra sân khấu. Trên bàn: tập kịch bản xin lỗi đóng bìa kẹp hồ sơ dày, và một chiếc USB nhỏ cạnh máy tính bảng.

**Ánh sáng & màu sắc:** Đèn gương trang điểm vàng trắng sáng rực chiếu vào gương mặt nhân vật, hậu cảnh hơi tối tạo chiều sâu điện ảnh; tông đen – vàng ánh kim – trắng sáng.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Thẩm Miên ngồi trước bàn gương chỉnh lại khuyên tai; người quản lý và đàn em đứng phía sau với vẻ mặt ép buộc.

**Shot 2 (11s · Trung cảnh):** Người quản lý đặt tập kịch bản xin lỗi lên bàn gương, giục Thẩm Miên đọc đúng từng chữ để cứu vãn hình ảnh. Mép bìa kẹp lòi ra một góc tờ giấy in chữ nhỏ; quản lý vội ấn nó xuống; Miên liếc thấy nhưng không nói gì.

**Shot 3 (10s · Cận cảnh):** Trên máy tính bảng, dòng bình luận công kích Thẩm Miên chạy liên tục; ngón tay cô vuốt khung bình luận sang một bên, lộ ra khung chat ẩn: "Tiểu Chu · Đường truyền độc lập đã khóa quyền, chờ lệnh chị" và một tệp "Bản thu âm gốc · đã sao lưu máy chủ". Cô tắt màn hình trước khi quản lý liếc sang. Chiếc USB cạnh máy tính bảng chứa bản sao của tệp ấy; cô nhét chiếc tai nghe nhỏ nối với Tiểu Chu vào tai, giấu dưới tóc.

**Shot 4 (11s · Cận mặt & thoại):** **Đàn em:** "Chị Miên, em cũng chỉ muốn tốt cho chị thôi." — **Thẩm Miên** nhìn qua gương mỉm cười nhạt: "Kịch bản hay đấy, nhưng hơi cũ."

**[LỰA CHỌN 1: Mang gì ra sân khấu?]**
* **1A** · Cầm cả tập kịch bản xin lỗi (cùng tờ giấy lạ kẹp trong bìa) bước ra sân khấu → `S02_A` (đặt cờ `co_hop_dong`)
* **1B** · Để kịch bản lại trên bàn, chỉ mang chiếc USB và máy tính bảng → `S02_B` (đặt cờ `co_ghi_am`)

### S02_A · Cánh gà sân khấu — Tờ giấy trong bìa kẹp (40s)
**Bối cảnh & neo không gian:** Cánh gà sân khấu phát sóng, dây cáp chằng chịt, màn hình LED lớn phía xa đang đếm lượng người xem. Trong tay Miên là tập kịch bản dày.

**Ánh sáng & màu sắc:** Ánh xanh lạnh từ màn hình LED hắt lên bìa kẹp; tông đen – xanh lạnh – trắng.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Người quản lý đi sát bên Miên, vừa dặn vừa nghe điện thoại: "Đọc đúng từng chữ, đừng ứng biến."

**Shot 2 (11s · Cận cảnh):** Quản lý quay đi nghe máy; Miên mở bìa kẹp. Tờ giấy lạ là bản photo "Hợp đồng đại diện (bản sửa)": tỷ lệ chia thù lao đã bị sửa, chữ ký của cô bị cắt ghép. Kèm theo là trang in chuỗi tin nhắn giữa quản lý và một số lạ: "Đăng bài lúc tám giờ, nhớ cắt ghép đoạn cô ta cãi nhau."

**Shot 3 (10s · Cận mặt):** Ánh mắt Miên không lay động; cô gấp tờ giấy lại một nếp rất nhỏ.

**Shot 4 (10s · Cận mặt & thoại):** Trong tai nghe nhỏ, giọng **Tiểu Chu** thì thầm: "Chị, bản thu âm vẫn nằm trên máy chủ. Chị chỉ cần ra lệnh."

**[LỰA CHỌN 2: Nhờ kỹ thuật tải bản thu âm?]**
* **2A** · Nhắn Tiểu Chu qua tai nghe, bảo tải bản thu âm gốc từ máy chủ lên bảng điều khiển → `S02_A2` (đặt cờ `co_ghi_am`)
* **2B** · Gấp tờ hợp đồng vào túi, bước thẳng ra sân khấu, không gọi ai → `S03`

### S02_A2 · Hành lang kỹ thuật cạnh cánh gà — Tiểu Chu tải bản thu âm (40s)
**Bối cảnh & neo không gian:** Đoạn hành lang hẹp sau cánh gà, thùng cáp và giá đèn dựng sát tường; tai nghe nhỏ của Miên nối với phòng điều khiển; Miên lách vào đây khi quản lý còn mải nghe điện thoại ở cánh gà.

**Ánh sáng & màu sắc:** Ánh đèn kỹ thuật xanh trắng hắt từ trên cao, bóng hai người đổ dài lên tường; tông xanh lạnh – đen.

**Shot & góc quay:**

**Shot 1 (9s · Cận mặt):** Miên áp tay lên tai nghe, thì thầm ra lệnh; ở đầu dây, **Tiểu Chu:** "Đã tải xong, chị. Sóng âm đang nằm trên console."

**Shot 2 (11s · Trung cảnh):** Người quản lý xuất hiện ở cuối hành lang, bước nhanh lại gần: "Cô nói chuyện với ai?"

**Shot 3 (10s · Cận cảnh):** Miên khép bìa kẹp, nghiêng đầu mỉm cười: "Với chính mình, trước khi đọc lời xin lỗi." Ánh mắt quản lý dừng ở chiếc tai nghe nhỏ.

**Shot 4 (10s · Trung cảnh):** Đàn em chạy tới giục vì sắp đến giờ lên sóng; quản lý nghiến răng, đành quay đi dẫn họ ra sân khấu.

→ `S03`

### S02_B · Phòng điều khiển phía sau sân khấu — USB vào bảng điều khiển (40s)
**Bối cảnh & neo không gian:** Phòng điều khiển nhỏ có dãy màn hình, bàn trộn tín hiệu và nút "ON AIR" chưa bật; bảng ghi tên "Studio Thẩm Miên" dán trên console.

**Ánh sáng & màu sắc:** Ánh đèn màn hình xanh trắng, bóng người kỹ thuật in đậm; tông xanh đen – trắng.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Miên đẩy cửa phòng điều khiển vào, USB trong tay; trên màn hình giám sát, quản lý và đàn em đang đứng chờ ở sân khấu.

**Shot 2 (11s · Cận cảnh):** **Tiểu Chu** cắm USB vào console; sóng âm của bản thu âm gốc hiện lên màn hình; dòng chữ "Quyền điều khiển đường truyền: Studio Thẩm Miên" sáng xanh.

**Shot 3 (10s · Trung cảnh):** Điện thoại Miên rung: quản lý nhắn "Cô đâu rồi?!". Tiểu Chu: "Chỉ còn bốn phút. Chị cần em lọc thêm gì từ hộp thư công ty cũ không? Tài khoản của chị chưa bị khóa."

**Shot 4 (11s · Cận mặt & thoại):** Miên nhìn thẳng ống kính giám sát: "Tôi không cần nhiều. Chỉ cần đủ."

**[LỰA CHỌN 3: Nhờ lọc thêm hồ sơ công ty?]**
* **3A** · Nhờ Tiểu Chu lọc hợp đồng ăn chặn và tin nhắn dàn dựng từ hộp thư công ty cũ → `S02_B2` (đặt cờ `co_hop_dong`)
* **3B** · Chỉ khóa quyền điều khiển đường truyền rồi ra sân khấu ngay → `S03`

### S02_B2 · Phòng điều khiển — Hộp thư công ty cũ (40s)
**Bối cảnh & neo không gian:** Vẫn trong phòng điều khiển; một màn hình phụ mở hộp thư công ty cũ của Miên, tài khoản chưa bị khóa.

**Ánh sáng & màu sắc:** Ánh màn hình trắng xanh hắt lên hai gương mặt chăm chú; tông xanh đen – trắng.

**Shot & góc quay:**

**Shot 1 (9s · Cận cảnh):** **Tiểu Chu** gõ nhanh vài dòng lọc thư: một tệp scan "Hợp đồng đại diện" hiện ra, bên cạnh là chuỗi tin nhắn giữa quản lý và một số lạ.

**Shot 2 (11s · Cận mặt):** Tỷ lệ thù lao bị sửa từ ba mươi lên bảy mươi; chữ ký của Miên bị cắt ghép. Miên đọc chậm từng dòng, không chớp mắt.

**Shot 3 (10s · Cận cảnh):** Tin nhắn dàn dựng: "Đăng bài lúc tám giờ, nhớ cắt ghép đoạn cô ta cãi nhau." Tiểu Chu khẽ nuốt khan: "Chị, nhiêu đây đủ rồi."

**Shot 4 (10s · Cận mặt & thoại):** **Thẩm Miên:** "Lưu hết lên console. Và nhớ khóa đường truyền thật chặt."

→ `S03`

### S03 · Lên sóng trực tiếp — Sân khấu / Phòng quay livestream (40s)
**Bối cảnh & neo không gian:** Bục phát sóng hiện đại với phông nền màn hình LED lớn phía sau, bàn kính đặt micro, đèn quay phim rọi thẳng và khung theo dõi lượng người xem trực tiếp.

**Ánh sáng & màu sắc:** Đèn studio trắng rực rỡ tập trung vào vị trí của Thẩm Miên, tạo khí chất ngôi sao áp đảo mọi góc máy.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Thẩm Miên bước tới ngồi vững vàng trước bàn micro; bên cạnh là người quản lý và đàn em đang diễn vẻ buồn bã.

**Shot 2 (10s · Cận cảnh):** Đèn báo "ON AIR / LIVE" bật đỏ rực; lượng người xem nhảy vọt qua ba triệu.

**Shot 3 (10s · Trung cảnh):** Người quản lý vừa mở lời dẫn dắt hướng dư luận thì Thẩm Miên nhẹ nhàng ngắt micro của đối phương.

**Shot 4 (11s · Cận mặt & thoại):** **Thẩm Miên** nhìn thẳng ống kính: "Trước khi xin lỗi, tôi muốn mời mọi người xem vài thứ."

**[LỰA CHỌN 4: Tung quân bài nào?]**
* **4A** · Phát bản thu âm gốc lên hệ thống loa và màn hình LED (cần cờ CÓ GHI ÂM: đi 1B hoặc 2A) → `S04_A` — *locked: bạn chưa mang hay tải bản thu âm gốc*
* **4B** · Chiếu hợp đồng ăn chặn và tin nhắn dàn dựng lên màn hình LED (cần cờ CÓ HỢP ĐỒNG: đi 1A hoặc 3A) → `S04_B` — *locked: bạn chưa có bản hợp đồng và tin nhắn*
* **4C** · Đưa micro cho đàn em nói trước, giữ bằng chứng lại → `S04_C`

### S04_A · Bản thu âm vang khắp phòng quay — Sân khấu (40s)
**Bối cảnh & neo không gian:** Giữ nguyên bục phát sóng; màn hình LED phía sau hiện sóng âm khổng lồ, loa hai bên cánh gà vang rõ tiếng.

**Ánh sáng & màu sắc:** Ánh sáng sóng âm xanh lạnh hắt lên gương mặt người quản lý, tương phản với vẻ ung dung của Miên.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Màn hình LED hiện sóng âm lớn; **Thẩm Miên:** "Trước khi xin lỗi, tôi muốn mời mọi người nghe một bản thu âm gốc."

**Shot 2 (11s · Cận cảnh):** Giọng người quản lý vang trong loa: "Cứ tung tin cô ta chèn ép con bé, vai diễn sẽ về tay nó. Thù lao cứ chia theo hợp đồng cũ." Đàn em ngồi cứng đơ.

**Shot 3 (10s · Trung cảnh):** Quản lý bật dậy, mắt trợn trắng, tay mò tìm công tắc micro đã bị ngắt.

**Shot 4 (10s · Cận mặt):** Miên không nhúc nhích, ánh mắt như đang đếm từng giây ngôn từ rơi xuống.

→ `S05`

### S04_B · Hợp đồng giả mạo hiện trên màn hình LED — Sân khấu (40s)
**Bối cảnh & neo không gian:** Giữ nguyên bục phát sóng; màn hình LED phía sau lật từng trang hợp đồng và chuỗi tin nhắn.

**Ánh sáng & màu sắc:** Ánh sáng trắng của trang giấy trên màn hình hắt lên hai gương mặt tái mét; tông trắng – xám – đỏ của đèn ON AIR.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Miên đặt các trang giấy lên máy quét tài liệu ở mép bàn kính (hoặc mở tệp Tiểu Chu đã lưu trên console); LED hiện từng trang hợp đồng: tỷ lệ thù lao bị sửa từ ba mươi lên bảy mươi cho "bên quản lý"; chữ ký của Miên bị cắt ghép.

**Shot 2 (11s · Cận cảnh):** Tin nhắn dàn dựng lần lượt hiện: "Đăng bài lúc tám giờ, nhớ cắt ghép đoạn cô ta cãi nhau."

**Shot 3 (10s · Cận mặt):** Gương mặt đàn em sụp đổ lớp mặt nạ ngây thơ, không thốt nên lời trước máy quay.

**Shot 4 (10s · Trung cảnh):** Quản lý lắp bắp: "Đó… đó là giấy tờ cũ…" nhưng bình luận đã chạy kín màn hình.

→ `S05`

### S04_C · Đàn em diễn nạn nhân rồi lỡ lời — Sân khấu (40s)
**Bối cảnh & neo không gian:** Giữ nguyên bục phát sóng; micro đã được đưa sang tay đàn em; màn hình LED phía sau vẫn đen.

**Ánh sáng & màu sắc:** Đèn studio trắng, tập trung vào đàn em; Miên ngồi chìm trong vùng sáng dịu hơn.

**Shot & góc quay:**

**Shot 1 (8s · Cận mặt):** Đàn em nghẹn ngào, nước mắt trực trào: "Chị Miên chỉ muốn tốt cho em… nhưng em sợ lắm…"

**Shot 2 (11s · Trung cảnh):** Bình luận chia phe; quản lý khẽ mỉm cười thắng thế, tay vỗ nhẹ lên vai đàn em.

**Shot 3 (10s · Cận cảnh):** Miên vẫn im lặng, chỉ nhìn bàn tay quản lý trên vai đàn em; cô khẽ gật.

**Shot 4 (11s · Cận mặt & thoại):** **Đàn em** (mất bình tĩnh): "Em đâu muốn vậy… anh ấy bảo em chỉ cần khóc là được, thù lao anh ấy giữ hết!" — **Thẩm Miên** nhẹ giọng: "Cảm ơn em đã nói thật." Lời lỡ miệng ấy được phát trực tiếp, đủ lấp phần bằng chứng còn thiếu.

→ `S05`

### S05 · Ngắt nguồn bất thành — Sân khấu livestream (40s)
**Bối cảnh & neo không gian:** Bục phát sóng, bảng điều khiển phát sóng ở mép sân khấu, màn hình LED lớn phía sau, đội kỹ thuật của Miên đứng sát cánh gà.

**Ánh sáng & màu sắc:** Ánh sáng từ màn hình LED hắt lên gương mặt tái mét của người quản lý và đàn em, tương phản hoàn toàn với vẻ ung dung của Thẩm Miên.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Người quản lý hoảng loạn lao tới bảng điều khiển định ngắt nguồn phát.

**Shot 2 (11s · Trung cảnh):** Bảng điều khiển hiện dòng chữ "Quyền điều khiển: Studio Thẩm Miên"; đội kỹ thuật của Miên đã khóa toàn bộ quyền điều khiển từ lúc cô bước lên sóng.

**Shot 3 (9s · Cận cảnh):** Lượng người xem nhảy vọt bốn triệu hai; bình luận đổ dồn kín màn hình.

**Shot 4 (11s · Cận mặt & thoại):** **Người quản lý:** "Cô dám phá hủy tất cả sao?!" — **Thẩm Miên:** "Tôi chỉ đang trả lại sự thật cho khán giả."

**[LỰA CHỌN 5: Kết thúc màn lật kèo thế nào?]**
* **5A** · Tuyên bố chấm dứt hợp đồng ngay trên sóng trực tiếp, kèm toàn bộ bằng chứng đang nắm → `S06_A`
* **5B** · Chuyển giao toàn bộ bằng chứng cho đơn vị pháp lý ngay trước ống kính → `S06_B`

### S06_A · Chấm dứt hợp đồng ngay trên sóng — Sân khấu livestream (40s)
**Bối cảnh & neo không gian:** Bục phát sóng, bàn kính, màn hình LED phía sau hiện lượng người xem; Miên đứng dậy khỏi ghế.

**Ánh sáng & màu sắc:** Đèn studio trắng dồn vào Miên, đèn ON AIR đỏ thẫm ở rìa khung hình.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Miên đứng dậy, kéo micro về phía mình, giơ chồng bằng chứng đang nắm ra trước ống kính, bản hợp đồng đại diện của chính cô hiện trên LED phía sau.

**Shot 2 (11s · Cận mặt & thoại):** **Thẩm Miên:** "Từ giờ phút này, tôi chấm dứt mọi hợp đồng đại diện giữa tôi và công ty. Tất cả những gì tôi đang nắm, tôi để các bạn tự xem."

**Shot 3 (10s · Trung cảnh):** Quản lý và đàn em đứng chết lặng; bình luận chạy kín màn hình như thác.

**Shot 4 (10s · Cận cảnh):** Miên đặt bút ký tờ đơn chấm dứt ngay trên bàn kính, ánh mắt không rời ống kính.

→ `S07`

### S06_B · Luật sư bước lên sân khấu nhận bằng chứng — Sân khấu livestream (40s)
**Bối cảnh & neo không gian:** Bục phát sóng, bàn kính; một vị luật sư (vai phụ, không tên), người Tiểu Chu đã mời chờ sẵn ở cánh gà, bước lên theo hiệu lệnh của Miên.

**Ánh sáng & màu sắc:** Đèn studio trắng, tông sạch sẽ và lạnh hơn, nhấn vào chiếc ổ cứng bạc đặt trên bàn.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Vị luật sư bước lên, đứng cạnh Miên, cặp tài liệu mở sẵn trước ống kính.

**Shot 2 (11s · Cận cảnh):** Miên đặt chiếc ổ cứng bạc (Tiểu Chu đã sao lưu toàn bộ bằng chứng của đêm nay vào đó) lên bàn, ký biên bản bàn giao ngay trước hàng triệu người xem.

**Shot 3 (10s · Cận mặt & thoại):** **Thẩm Miên:** "Từ giờ, mọi thứ sẽ nói bằng pháp luật."

**Shot 4 (10s · Trung cảnh):** Quản lý định bước tới ngăn nhưng nhân viên bảo vệ đã đứng chắn; đàn em cúi gằm mặt.

→ `S07`

### S07 · Rời khỏi ánh đèn sân khấu — Hành lang thảm đỏ / Cửa ra xe (40s)
**Bối cảnh & neo không gian:** Hành lang kính sang trọng nối từ phim trường ra khu vực xe đón, ánh đèn flash/đèn hành lang sáng rõ, cửa kính mở ra đêm thành phố.

**Ánh sáng & màu sắc:** Ánh sáng vàng trắng sang trọng, tôn lên bước đi kiêu hãnh và tự do của Thẩm Miên.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Thẩm Miên bước dọc hành lang rời khỏi phim trường trong tiếng vỗ tay của ê-kíp xen những ánh nhìn dò xét.

**Shot 2 (9s · Trung cảnh):** Ở phía xa sau cửa kính, người quản lý và đàn em bị vây kín bởi câu hỏi của phóng viên và những cái quay lưng.

**Shot 3 (10s · Cận cảnh):** Thẩm Miên tháo thẻ tên công ty cũ đặt lên khay; Tiểu Chu đưa cho cô chiếc điện thoại báo lượng xem cuối cùng.

**Shot 4 (11s · Toàn cảnh chậm):** Cửa xe khép lại, khép lại buổi livestream ồn ào nhất showbiz.

→ `Kiểm tra` (xem sơ đồ; thiếu cờ thì qua `S08`)

### S08 · Trong xe, đêm Thượng Hải — Đơn phản tố (40s)
**Bối cảnh & neo không gian:** Khoang sau chiếc xe đón đang chạy qua những tòa nhà sáng đèn; Tiểu Chu ngồi ghế trước, điện thoại sáng trong tay Miên.

**Ánh sáng & màu sắc:** Ánh đèn thành phố trượt qua cửa kính, tông xanh đêm – vàng nhạt.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Điện thoại Miên rung liên tục: lượng người xem sụt dần, các bài bình luận chia hai phe.

**Shot 2 (11s · Cận cảnh):** Một thông báo hiện lên: luật sư của quản lý đã gửi đơn phản tố, gọi phần còn thiếu là "cắt ghép / giấy tờ giả".

**Shot 3 (10s · Cận mặt & thoại):** **Tiểu Chu:** "Chị, mình chỉ có một nửa. Họ sẽ kéo dài vụ này." — **Thẩm Miên** (nhìn đường phố trượt qua): "Tôi biết. Kịch bản hay đấy, nhưng hơi cũ."

**Shot 4 (10s · Toàn cảnh chậm):** Chiếc xe hòa vào dòng đèn đêm, bóng Miên in mờ trên cửa kính.

→ `END_NUA_SU_THAT`

### CÁC KẾT CỤC

#### END_NU_HOANG_TRUYEN_THONG · ENDING 1 – Nữ Hoàng Truyền Thông *(True)*
**Điều kiện:** đủ cả hai cờ `co_ghi_am` (đặt ở 1B hoặc 2A) và `co_hop_dong` (đặt ở 1A hoặc 3A) — hoặc chỉ có một cờ nhưng đã chọn 4C để đàn em tự lỡ lời — và chọn 5A.
Thẩm Miên lấy lại toàn bộ danh dự ngay trên sóng trực tiếp và mở ra studio độc lập; dòng chữ "Studio Thẩm Miên" sáng trên bảng điều khiển trở thành bảng hiệu thật.
*Chơi lại:* từ LỰA CHỌN 5, chọn 5B để xem con đường pháp lý.

#### END_PHO_BAY_TOAN_BO · ENDING 2 – Phơi Bày Toàn Bộ *(Bittersweet)*
**Điều kiện:** đủ cả hai cờ như trên (hoặc một cờ cộng 4C), và chọn 5B.
Kẻ dàn dựng bị phơi bày trước hàng triệu khán giả, không còn đường quay lại giới giải trí. Nhưng Miên phải chờ nhiều tháng cho phiên tòa, studio của cô chưa kịp mở.
*Chơi lại:* từ LỰA CHỌN 5, chọn 5A để tự mình tuyên bố trên sóng.

#### END_NUA_SU_THAT · ENDING 3 – Nửa Sự Thật *(Bad)*
**Điều kiện:** chỉ có một trong hai cờ và không chọn 4C (dù chọn 5A hay 5B).
Bằng chứng chỉ có một nửa và không ai lỡ lời giúp cô: quản lý kêu "cắt ghép / giấy tờ giả" cho phần còn thiếu, dư luận chia làm hai phe. Miên rời hành lang với danh dự lung lay, còn luật sư của quản lý đã soạn sẵn đơn phản tố.
*Chơi lại:* từ LỰA CHỌN 1 để gom đủ hai cờ (1A rồi 2A, hoặc 1B rồi 3A), hoặc ở LỰA CHỌN 4 chọn 4C.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Thêm 2 cờ `co_ghi_am` / `co_hop_dong` đặt ở 1A/1B/2A/3A và đọc ở 4A/4B và ô Kiểm tra cuối; mọi đường đi đều có ít nhất một cờ trước LỰA CHỌN 4 nên không có tổ hợp nào chỉ còn 1 nút mở.
* Tách lựa chọn 1 thành hai cảnh khác nhau: `S02_A` (cánh gà, tờ giấy lạ trong bìa kẹp) và `S02_B` (phòng điều khiển, USB vào bảng điều khiển) — sửa lỗi "USB ở 1B không được dùng".
* Thêm lựa chọn 2 (nhánh A) và lựa chọn 3 (nhánh B) làm việc "tải ghi âm / lọc hợp đồng" thành hành động có nhãn rõ.
* Dời câu "mời mọi người nghe một bản thu âm gốc" sang `S04_A` (chỉ đúng khi chọn phát ghi âm); S03 dùng câu trung tính "Trước khi xin lỗi, tôi muốn mời mọi người xem vài thứ".
* Lựa chọn 2 gốc (2A phát ghi âm / 2B chiếu hợp đồng) thành LỰA CHỌN 4 có 3 phương án (thêm 4C đưa micro cho đàn em, đàn em lỡ lời thay cho bằng chứng còn thiếu) để chắc chắn mọi tổ hợp cờ có ≥ 2 nút mở; mỗi phương án dẫn tới một cảnh khác nhau.
* Tách cảnh S03 gốc: câu "Cô dám phá hủy tất cả sao?!" / "Tôi chỉ đang trả lại sự thật cho khán giả." chuyển sang `S05` chung để đúng sau cả ba nhánh `S04_*`.
* Chuẩn bị trước S03 gốc: đội kỹ thuật riêng (Tiểu Chu) và quyền kiểm soát đường truyền xuất hiện ngay từ S01 (khung chat ẩn) và S02_B; thêm tờ giấy lòi ra khỏi bìa kẹp ở S01 để "hợp đồng" có nguồn.
* Thêm nhân vật Tiểu Chu (≤ 2 người có tên mỗi khung; nhiều nhất 3 người nói trong một cảnh).
* Thêm 1 kết cục phụ `END_NUA_SU_THAT` (Bad) và gán điều kiện cho cả ba kết; loại các kết và điều kiện "bản gốc chưa ghi". Đi 4C (đàn em lỡ lời trên sóng) lấp phần bằng chứng thiếu nên ô Kiểm tra đọc cả 4C — để LỰA CHỌN 4 có hệ quả thật tới kết cục.
* Thêm `S05` làm cảnh chung, giữ lựa chọn 3 gốc (chấm dứt hợp đồng / chuyển pháp lý) thành LỰA CHỌN 5 để quyết định kết True hay Bittersweet.
* Thêm cảnh hệ quả cho từng lựa chọn đặt cờ: `S02_A2` (2A: Tiểu Chu tải ghi âm, quản lý bắt gặp thì thầm) và `S02_B2` (3A: hộp thư công ty cũ lộ hợp đồng và tin nhắn); thêm `S06_A` / `S06_B` để 5A và 5B mỗi bên có cảnh riêng (ký chấm dứt trên sóng / luật sư nhận bằng chứng), rồi nhập vào `S07` (hành lang, đổi tên từ S06).
* Thêm `S08` (trong xe, đơn phản tố) làm cảnh dẫn vào `END_NUA_SU_THAT`.
* Bỏ khối "Prompt AI" (Mức 1 không có prompt); thời lượng mỗi cảnh ≈ 40s thay vì 25s.

**Thời lượng ước tính** (cảnh ≈ 40s, kết ≈ 22s): ngắn nhất ≈ 302s (S01, S02_x, S03, S04_x, S05, S06_x, S07 + kết, khi chọn 2B hoặc 3B và không phải Bad) · trung vị ≈ 342s (thêm S02_A2 hoặc S02_B2) · dài nhất ≈ 382s (đường Bad: thêm S08).

**Số liệu:** 14 cảnh (S01, S02_A, S02_A2, S02_B, S02_B2, S03, S04_A, S04_B, S04_C, S05, S06_A, S06_B, S07, S08) + 3 kết cục = **17** (không tính 2 ô kiểm tra); 5 lựa chọn (mỗi đường 4 lựa chọn), 2 cờ.

**Lựa chọn yếu nhất:** LỰA CHỌN 5 — 5A và 5B chỉ rẽ kết khi đã đủ bằng chứng; với người còn thiếu cả hai đều tới `END_NUA_SU_THAT`, nên có cảm giác "không quan trọng".

**Sửa logic (vòng kiểm tra)**
* `S01`: tai nghe nối Tiểu Chu được đeo từ đầu (trước đó `S02_A`/`S02_A2` dùng tai nghe mà chưa từng giới thiệu); USB chứa bản sao ghi âm; Miên liếc thấy tờ giấy lạ để 1A có chủ đích.
* `S02_A`: thêm trang in chuỗi tin nhắn dàn dựng kèm bản photo hợp đồng — trước đây 1A chỉ có hợp đồng mà `S04_B` lại chiếu cả tin nhắn.
* `S02_A2`: thêm câu nối cánh gà → hành lang kỹ thuật (Miên lách vào khi quản lý còn nghe máy).
* `S04_B`: nêu cách đưa giấy/tệp lên LED (máy quét ở bàn kính hoặc tệp Tiểu Chu lưu) cho cả hai tuyến 1A và 3A.
* `S06_A`: bỏ "giơ bản hợp đồng" (tuyến 1B+3B không có tờ giấy nào) → giơ chồng bằng chứng đang nắm, hợp đồng của chính Miên hiện trên LED.
* `S06_B`: giải thích ổ cứng (Tiểu Chu sao lưu) và luật sư (Tiểu Chu mời chờ sẵn) — trước đó chưa từng xuất hiện.
* `S07` shot 4: bỏ "màn lật kèo ngoạn mục nhất" vì cảnh này cũng dẫn tới kết Bad; END_NU_HOANG_TRUYEN_THONG: bỏ "bảng trên console" (chỉ thấy ở tuyến 1B) → dùng dòng chữ trên bảng điều khiển ở `S05`; cập nhật Tiểu Chu trong Tuyến nhân vật.

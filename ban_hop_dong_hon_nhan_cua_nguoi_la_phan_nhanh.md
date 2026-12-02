# KỊCH BẢN PHÂN NHÁNH — BẢN HỢP ĐỒNG HÔN NHÂN CỦA NGƯỜI LẠ (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `ban_hop_dong_hon_nhan_cua_nguoi_la.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Việt Nam (TP. Hồ Chí Minh) · tiền VND — bản gốc chưa ghi thị trường; chọn theo tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Cưới trước yêu sau – Twist danh tính – Chồng hờ hóa chủ nợ lớn nhất. Gia Hân ký hợp đồng kết hôn giả một năm với Lục Thiên để giữ xưởng thiết kế gia đình. Cái giá của lựa chọn: giấu hay thú nhận khoản nợ, hỏi thẳng hay im lặng, nhận sự giúp đỡ hay giữ lòng tự trọng — mỗi lựa chọn quyết định cô bước ra sân xưởng với tư cách người được cứu hay người ngang hàng |
| Chế độ trạng thái | `free` (2 cờ tự đặt) |
| Bối cảnh chính | A: xưởng thiết kế nhỏ (bàn gỗ lớn, kệ cuộn giấy, bệ cửa sổ) · B: sân trước xưởng (gạch, chậu cây, bàn gỗ ngoài trời) |
| Nhân vật | gia_han Gia Hân (nữ chủ, áo sơ mi vải lanh màu be, tạp dề hoặc cuộn bản vẽ, nhẫn cưới giản dị, ánh mắt kiên cường giấu lo âu) · luc_thien Lục Thiên (chồng hờ, áo sơ mi tối màu xắn tay, đồng hồ dây da, tập hồ sơ da nâu buộc dây) · dai_dien Đại diện quỹ thu hồi nợ (vai phụ, vest xám, tập hồ sơ niêm phong) |
| Cờ là gì? | **THÚ NHẬN KHOẢN NỢ** = Gia Hân tự nói thật về món nợ trước mặt Lục Thiên, không đợi bị vạch trần. **GIỮ TỰ TRỌNG** = Gia Hân đòi tự trả khoản nợ gốc bằng tay mình thay vì chỉ nhận món quà xóa nợ |
| Cờ | `thu_nhan_no=true`: đặt ở 1B, đọc ở khối Kiểm tra sau S08_B (chọn 1B → kết Hợp Đồng Trọn Đời) — gợi ý: "Em đã chọn nói thật ngay từ lúc đầu" / "You chose honesty from the very start" · `giu_tu_trong=true`: đặt ở 3B, đọc ở 4B — gợi ý khóa: "Em chưa tự đứng lên trả phần của mình, chưa đủ ngang hàng để hẹn một lời nghiêm túc" / "You haven't yet paid your own share — not equal enough to make a serious promise" |
| Kết cục | `END_HOP_DONG_TRON_DOI` (True, cần 1B + 3B + 4B) · `END_CHU_NO_NGOT_NGAO` (Bittersweet, 4A hoặc 4B khi chưa có `thu_nhan_no`) · `END_HOP_DONG_CHAM_DUT` (Bad, 4C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Xưởng: chủ nợ tới đòi hạn cuối · Gia Hân che giấy báo nợ"] --> C1{"LỰA CHỌN 1: Giấu hay thú nhận?"}
    C1 -->|"1A · Kéo đại diện ra sân nói riêng để giấu Lục Thiên"| S2A["S02_A · Sân trước xưởng: Hân van xin · Lục Thiên xuất hiện sau cửa kính"]
    C1 -->|"1B · Đứng chắn bàn, tự nhận nợ trước mặt Lục Thiên (đặt cờ THÚ NHẬN KHOẢN NỢ)"| S2B["S02_B · Xưởng: Lục Thiên giữ lệnh niêm phong · Ngài Lục sao ngài lại ở đây"]
    S2A --> C2{"LỰA CHỌN 2: Hỏi thẳng hay im lặng?"}
    S2B --> C2
    C2 -->|"2A · Hỏi thẳng Lục Thiên về thân phận thật"| S3A["S03_A · Cửa sổ xưởng: Hân chất vấn · hợp đồng cùng giấy xóa nợ trên bệ cửa"]
    C2 -->|"2B · Im lặng quan sát Lục Thiên xử lý đại diện"| S3B["S03_B · Cửa sổ xưởng: Thiên tự nói trước sự im lặng của Hân · chữ ký sáu tháng trước"]
    S3A --> S4["S04 · Hồi tưởng sáu tháng trước: lễ ký hợp đồng · Thiên lặng lẽ ký giấy chuyển nhượng"]
    S3B --> S4
    S4 --> S5["S05 · Chiều muộn bên bàn trà: giấy chuyển nhượng xưởng chờ chữ ký"]
    S5 --> C3{"LỰA CHỌN 3: Nhận lại hay tự trả?"}
    C3 -->|"3A · Ký nhận lại xưởng, không đòi thêm"| S6A["S06_A · Bàn gỗ hoàng hôn: Hân ký nhận · xưởng về tay mà lòng chênh vênh"]
    C3 -->|"3B · Viết giấy hẹn tự trả dần khoản nợ gốc (đặt cờ GIỮ TỰ TRỌNG)"| S6B["S06_B · Bàn gỗ hoàng hôn: Hân tự viết giấy hẹn trả dần · Thiên ký bên dưới"]
    S6A --> S7["S07 · Xưởng về đêm: bản vẽ phục dựng xưởng trong tập hồ sơ da nâu"]
    S6B --> S7
    S7 --> C4{"LỰA CHỌN 4: Hợp đồng đi về đâu?"}
    C4 -->|"4A · Trách nhẹ sự giấu giếm nhưng không giấu nổi xúc động"| S8A["S08_A · Sân xưởng nắng chiều: Thiên nắm tay Hân"]
    C4 -->|"4B · Xé điều khoản kết hôn giả, đổi thành lời hẹn nghiêm túc (cần cờ GIỮ TỰ TRỌNG: đi 3B)"| S8B["S08_B · Sân xưởng nắng chiều: mảnh giấy bị xé rơi xuống gạch"]
    C4 -->|"4C · Trả nhẫn cưới, xin chấm dứt hợp đồng"| S8C["S08_C · Cổng xưởng: Hân đặt nhẫn lên hợp đồng · kéo vali"]
    S8A --> E2(["ENDING 2 · Chủ Nợ Ngọt Ngào"])
    S8B --> CHK{"Kiểm tra: đã thú nhận nợ ngay từ đầu?"}
    S8C --> E3(["ENDING 3 · Hợp Đồng Chấm Dứt"])
    CHK -->|"Đi 1B"| S9["S09 · Sân xưởng chạng vạng: viết thêm một dòng không thời hạn"]
    CHK -->|"Đi 1A"| E2
    S9 --> E1(["ENDING 1 · Hợp Đồng Trọn Đời"])
```

---

### Tuyến nhân vật

* **Gia Hân:** áo sơ mi vải lanh/len mỏng màu be, tạp dề vải hoặc cầm cuộn bản vẽ, chiếc nhẫn cưới giản dị trên ngón áp út, ánh mắt kiên cường nhưng giấu nét lo âu.
* **Lục Thiên:** áo sơ mi tối màu xắn tay áo gọn gàng, đồng hồ dây da, phong thái điềm đạm, ánh nhìn luôn dịu xuống khi ở cạnh Hân; luôn mang theo tập hồ sơ da nâu buộc dây, tự nhận là "mớ bản vẽ cũ".
* **Đại diện quỹ thu hồi nợ:** vest xám cứng nhắc, cầm tập hồ sơ niêm phong.

**Mở đầu / Tóm tắt:** Để giữ lại xưởng thiết kế gia đình trước nguy cơ bị thu hồi nợ, Gia Hân chấp nhận ký hợp đồng kết hôn giả một năm với Lục Thiên — người đàn ông tự nhận chỉ là kiến trúc sư tự do đang cần hộ khẩu thành phố. Suốt nửa năm sống chung bình lặng, Gia Hân luôn cố gắng che giấu khoản nợ khổng lồ vì sợ làm liên lụy anh, cho đến ngày chủ nợ lớn nhất trực tiếp tới xưởng để siết tài sản.

**Twist cốt lõi:** Lục Thiên không hề là kiến trúc sư bình thường cần hộ khẩu — chính anh là người đứng sau quỹ đầu tư đã mua lại toàn bộ khoản nợ của xưởng Gia Hân từ đầu, và bản hợp đồng hôn nhân chỉ là cái cớ hợp pháp để anh bảo vệ cô mà không làm tổn thương lòng tự trọng của cô. Lệnh niêm phong hôm nay chỉ là hồ sơ cũ của quỹ chưa kịp bị gỡ.

---

### S01 · Xưởng thiết kế nhỏ — Buổi sáng nắng nhẹ (~40s)

**Nhân vật:** Gia Hân · Lục Thiên (rời cảnh giữa chừng) · Đại diện · **Đạo cụ neo:** tờ giấy báo nợ (đồng thời gieo sẵn tập hồ sơ da nâu của Lục Thiên và chiếc nhẫn cưới)

**Bối cảnh & neo không gian:** Xưởng thiết kế trần cao với bàn gỗ lớn bày bản vẽ và mẫu vật liệu, kệ gỗ đựng cuộn giấy, cửa kính lớn nhìn ra sân nhỏ và cánh cửa gỗ ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt chiếu xuyên qua cửa kính tạo vệt sáng ấm trên bàn gỗ; tông be – nâu gỗ – trắng ngà tạo cảm giác mộc mạc, gần gũi.

Shot 1 (Toàn cảnh): Gia Hân đứng bên bàn gỗ sắp xếp bản vẽ, chiếc nhẫn cưới giản dị lấp lánh dưới nắng; Lục Thiên bước tới đặt cốc cà phê ấm lên góc bàn. Trên kệ cuộn giấy, tập hồ sơ da nâu buộc dây của anh nằm yên — thứ anh vẫn gọi là "mớ bản vẽ cũ", và cô chưa bao giờ mở.

**Lục Thiên:** "Anh xuống kho lấy mẫu gỗ. Cần gì thì gọi anh."

Shot 2 (Trung cảnh): Chuông cửa vang lên ngay khi bước chân Lục Thiên vừa khuất sau cánh cửa gỗ phía sau; Đại diện quỹ thu hồi nợ đẩy cửa bước vào, cầm tập hồ sơ niêm phong.

Shot 3 (Cận cảnh): Bàn tay Gia Hân khẽ run khi che tờ giấy báo nợ trên bàn — tờ giấy cô giấu suốt nửa năm, không muốn Lục Thiên nhìn thấy.

Shot 4 (Cận mặt & thoại): **Đại diện:** "Hôm nay là hạn cuối thanh toán." — **Gia Hân:** "Cho tôi thêm ba ngày, đừng làm ồn ở đây."

Shot 5 (Trung cảnh): Từ phía kho vọng lại tiếng bước chân Lục Thiên đang quay lên; Đại diện đã mở tập hồ sơ, rút ra tờ lệnh niêm phong. Gia Hân phải quyết định ngay.

**[LỰA CHỌN 1: Giấu hay thú nhận?]**
* **1A** · Kéo đại diện ra sân nói chuyện riêng để giấu Lục Thiên → `S02_A`
* **1B** · Đứng chắn trước bàn làm việc, tự mình nhận toàn bộ trách nhiệm trước mặt Lục Thiên → `S02_B` (đặt cờ THÚ NHẬN KHOẢN NỢ `thu_nhan_no`)

### S02_A · Sân trước xưởng — sau 1A (~36s)

**Nhân vật:** Gia Hân · Đại diện · Lục Thiên (cuối cảnh) · **Đạo cụ neo:** tờ giấy báo nợ nhàu

**Bối cảnh & neo không gian:** Khoảng sân nhỏ lát gạch trước cửa kính xưởng, chậu cây xanh, bàn gỗ ngoài trời; cửa kính xưởng khép hờ phía sau.

**Ánh sáng & màu sắc:** Nắng sớm xuyên qua tán cây, bóng hai người đổ dài trên nền gạch; sắc ấm của buổi sáng đối lập với giọng nói lạnh của đại diện.

Shot 1 (Trung cảnh): Gia Hân nắm khuỷu tay Đại diện kéo ra khỏi xưởng, khép cửa kính sau lưng; tờ giấy báo nợ nhàu nát trong lòng bàn tay còn lại.

Shot 2 (Cận mặt & thoại): **Gia Hân:** "Chồng tôi không được biết. Ba ngày thôi — tôi sẽ lo đủ." — **Đại diện:** "Tôi chỉ làm theo hồ sơ, cô Hân. Lệnh niêm phong ghi rõ hôm nay."

Shot 3 (Cận cảnh): Cửa kính bật mở. Lục Thiên đứng đó với mẫu gỗ trong tay, đã nghe đủ; ánh mắt anh chạm vào ánh mắt Đại diện.

Shot 4 (Trung cảnh & thoại): Đại diện lập tức thu lại vẻ cứng rắn, cúi đầu: **Đại diện:** "Ngài Lục... sao ngài lại ở đây?" — Gia Hân chết lặng nhìn sang chồng mình. **Lục Thiên:** "Lệnh hoãn tôi gửi sáng nay chưa tới chỗ anh sao?" — **Đại diện:** "Hệ thống cũ vẫn chạy theo hồ sơ cũ, thưa ngài."

→ LỰA CHỌN 2.

### S02_B · Xưởng thiết kế — sau 1B (~36s)

**Nhân vật:** Gia Hân · Lục Thiên · Đại diện · **Đạo cụ neo:** lệnh niêm phong

**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ lớn bày bản vẽ, kệ cuộn giấy và cửa kính sáng nắng phía sau.

**Ánh sáng & màu sắc:** Ánh sáng ban ngày rõ nét làm nổi bật sự thay đổi bầu không khí từ ấm áp sang căng thẳng đối đầu.

Shot 1 (Trung cảnh): Gia Hân đứng chắn trước bàn thiết kế, giấu tờ báo nợ phía sau lưng nhưng ngẩng cằm nhìn thẳng Đại diện. Lục Thiên đã quay lên từ kho, đứng sững ở ngưỡng cửa gỗ, mẫu gỗ trên tay. **Gia Hân:** "Khoản nợ này là của tôi. Xưởng này là của tôi. Anh ấy không liên quan." — Lục Thiên nghe trọn câu.

Shot 2 (Trung cảnh): Đại diện giơ lệnh niêm phong lên chuẩn bị dán lên bàn thiết kế; Gia Hân bước tới ngăn lại.

Shot 3 (Cận cảnh): Một bàn tay khác giữ lấy tờ lệnh niêm phong từ phía sau — Lục Thiên bước lên ngang hàng với Gia Hân. Đại diện nhìn rõ gương mặt anh liền sững người, lập tức thu lại vẻ cứng rắn ban đầu.

Shot 4 (Trung cảnh & thoại): Đại diện cúi đầu: **Đại diện:** "Ngài Lục... sao ngài lại ở đây?" — Gia Hân chết lặng nhìn sang chồng mình. **Lục Thiên:** "Lệnh hoãn tôi gửi sáng nay chưa tới chỗ anh sao?" — **Đại diện:** "Hệ thống cũ vẫn chạy theo hồ sơ cũ, thưa ngài."

**[LỰA CHỌN 2: Hỏi thẳng hay im lặng?]**
* **2A** · Hỏi thẳng Lục Thiên về thân phận thật sự của anh → `S03_A`
* **2B** · Im lặng quan sát cách Lục Thiên xử lý đại diện thu hồi nợ → `S03_B`

### S03_A · TWIST BẢN HỢP ĐỒNG GỐC — Góc cửa sổ xưởng thiết kế, sau 2A (~38s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** tập hồ sơ da nâu (đã gieo ở S01) → bản hợp đồng hôn nhân + giấy xóa nợ

**Bối cảnh & neo không gian:** Bệ cửa sổ gỗ rộng nhìn ra khoảng sân nhiều cây xanh, bàn trà nhỏ cạnh cửa sổ và ánh sáng dịu hắt ngang.

**Ánh sáng & màu sắc:** Ánh sáng tự nhiên dịu nhẹ, làm nổi bật khoảng lặng cảm xúc và sự đảo chiều mối quan hệ.

Shot 1 (Trung cảnh): Cả ba người đã ở trong xưởng, bên bệ cửa sổ (nếu đi từ sân vào: Lục Thiên mở cửa kính, dẫn hai người trở vào). Lục Thiên ra lệnh trước khi Đại diện rời đi: **Lục Thiên:** "Hủy lệnh niêm phong. Hồ sơ này tôi tự xử lý." Căn xưởng trở lại yên tĩnh; Gia Hân đứng quay lưng bên cửa sổ, tờ giấy báo nợ nhàu nát trong tay.

Shot 2 (Trung cảnh): **Gia Hân** (không quay lại): "Kiến trúc sư tự do cần hộ khẩu thành phố — câu đó có thật không?" Lục Thiên không đáp bằng lời. Anh lấy tập hồ sơ da nâu trên kệ, tháo dây buộc, đặt bản hợp đồng hôn nhân cùng giấy xóa nợ lên bệ cửa sổ.

Shot 3 (Cận cảnh): Dòng chữ ký chuyển nhượng quyền sở hữu xưởng về lại tên Gia Hân đã được ký sẵn từ sáu tháng trước — đúng ngày hai người ký hợp đồng hôn nhân.

Shot 4 (Cận mặt & thoại): **Gia Hân:** "Ngay từ đầu anh đã biết?" — **Lục Thiên:** "Quỹ của anh mua lại khoản nợ của xưởng từ ngày anh gặp em. Anh chỉ sợ nói thẳng thì em sẽ không chịu nhận sự giúp đỡ."

### S03_B · TWIST BẢN HỢP ĐỒNG GỐC — Góc cửa sổ xưởng thiết kế, sau 2B (~36s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** tập hồ sơ da nâu → bản hợp đồng hôn nhân + giấy xóa nợ

**Bối cảnh & neo không gian:** Bệ cửa sổ gỗ rộng nhìn ra khoảng sân nhiều cây xanh, bàn trà nhỏ cạnh cửa sổ và ánh sáng dịu hắt ngang.

**Ánh sáng & màu sắc:** Ánh sáng tự nhiên dịu nhẹ; bóng hai người đứng cách nhau một sải tay trên sàn gỗ.

Shot 1 (Trung cảnh): Cả ba người đã ở trong xưởng, bên bệ cửa sổ (nếu đi từ sân vào: Lục Thiên mở cửa kính, dẫn hai người trở vào). Lục Thiên đưa điện thoại lên tai ngay trước mặt Gia Hân, không giấu giếm: **Lục Thiên:** "Hủy lệnh niêm phong. Giữ mọi thứ nguyên trạng." Đại diện cúi chào rồi rời đi. Gia Hân vẫn im lặng, không hỏi một câu.

Shot 2 (Trung cảnh): Căn xưởng yên tĩnh; Gia Hân đứng quay lưng bên cửa sổ. Lục Thiên đứng chờ rất lâu rồi tự lấy tập hồ sơ da nâu trên kệ, đặt bản hợp đồng hôn nhân cùng giấy xóa nợ lên bệ cửa sổ. **Lục Thiên:** "Em không hỏi, nên anh tự nói. Anh sợ em im lặng thế này rồi sẽ đi mất."

Shot 3 (Cận cảnh): Dòng chữ ký chuyển nhượng quyền sở hữu xưởng về lại tên Gia Hân đã được ký sẵn từ sáu tháng trước — đúng ngày hai người ký hợp đồng hôn nhân.

Shot 4 (Cận mặt & thoại): **Gia Hân** (khẽ, vẫn không quay lại): "Ngay từ đầu anh đã biết?" — **Lục Thiên:** "Quỹ của anh mua lại khoản nợ của xưởng từ ngày anh gặp em. Anh chỉ sợ nói thẳng thì em sẽ không chịu nhận sự giúp đỡ."

### S04 · Hồi tưởng — Sáu tháng trước, ngày ký hợp đồng (~30s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** bản hợp đồng hôn nhân (ký lần đầu) + giấy chuyển nhượng xưởng trong tập hồ sơ da nâu

**Bối cảnh & neo không gian:** Chính xưởng thiết kế này sáu tháng trước: bàn gỗ lớn còn ngổn ngang bản vẽ, trên bàn là tờ hợp đồng hôn nhân; bệ cửa sổ chưa có chậu cây.

**Ánh sáng & màu sắc:** Ánh sáng mờ, tông xám be lạnh hơn ban sáng hôm nay, như ký ức nhạt màu.

Shot 1 (Trung cảnh): Tờ giấy trên bệ cửa sổ hôm nay dần mờ đi, thay bằng cảnh sáu tháng trước: Gia Hân cầm bút, tay hơi run, ký vào trang cuối của bản hợp đồng. **Gia Hân:** "Một năm thôi. Hết hạn, mỗi người một đường." — **Lục Thiên:** "Một năm. Anh hứa không làm phiền em."

Shot 2 (Cận cảnh): Khi cô quay đi lấy khăn lau mực, Lục Thiên mở tập hồ sơ da nâu, rút ra tờ giấy chuyển nhượng quyền sở hữu xưởng, ký tên mình rồi gấp lại, cất xuống đáy tập — cùng một ngày, cùng một cây bút.

Shot 3 (Cận mặt): Anh nhìn cô đang cười trước cửa sổ, ánh mắt dịu xuống. **Lục Thiên (nội tâm):** "Nếu em biết mình đang được cứu, em sẽ không để anh lại gần."

→ `S05`.

### S05 · Bàn trà bên cửa sổ — Chiều muộn (~36s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** giấy chuyển nhượng quyền sở hữu xưởng (còn trống ô chữ ký nhận)

**Bối cảnh & neo không gian:** Bàn trà nhỏ cạnh bệ cửa sổ gỗ; trên bệ là bản hợp đồng hôn nhân và giấy xóa nợ, cốc cà phê buổi sáng đã nguội.

**Ánh sáng & màu sắc:** Nắng đã nghiêng sang chiều, vàng đậm hơn, hắt dài lên mặt bàn.

Shot 1 (Trung cảnh): Cả buổi trôi qua trong lặng lẽ, nắng đã nghiêng sang chiều; hai tờ giấy vẫn nằm trên bệ cửa sổ. Gia Hân ngồi xuống bên bàn trà, đọc kỹ từng dòng của giấy xóa nợ; Lục Thiên đứng cạnh, không chạm vào cô.

Shot 2 (Cận cảnh): Lục Thiên đặt thêm giấy chuyển nhượng xưởng lên bàn — chỉ còn trống ô chữ ký nhận của cô. **Lục Thiên:** "Xưởng này vốn là của em. Khoản nợ anh đã xóa. Em chỉ cần ký nhận."

Shot 3 (Cận mặt & thoại): Cây bút nằm giữa hai người. **Gia Hân:** "Anh xóa nợ rồi... nhưng em chưa nhận, Thiên." — Ánh mắt cô dừng lại ở chữ ký sáu tháng trước.

**[LỰA CHỌN 3: Nhận lại hay tự trả?]**
* **3A** · Ký nhận lại quyền sở hữu xưởng, không đòi thêm → `S06_A`
* **3B** · Viết giấy hẹn tự trả dần khoản nợ gốc bằng doanh thu xưởng, giữ lòng tự trọng → `S06_B` (đặt cờ GIỮ TỰ TRỌNG `giu_tu_trong`)

### S06_A · Bàn gỗ lớn — Hoàng hôn, sau 3A (~36s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** giấy chuyển nhượng đã ký

**Bối cảnh & neo không gian:** Bàn gỗ lớn của xưởng, bản vẽ được dọn gọn sang một bên, cửa kính phía sau nhuộm màu hổ phách.

**Ánh sáng & màu sắc:** Ánh hoàng hôn cam nhạt, bóng dài; tông be – nâu gỗ lắng xuống.

Shot 1 (Cận cảnh): Gia Hân cầm bút, ký nhận vào ô còn trống. Nét chữ của cô nằm cạnh chữ ký sáu tháng trước của anh.

Shot 2 (Trung cảnh & thoại): **Gia Hân:** "Xưởng về tên em rồi. Sao em lại thấy mình như vừa được tặng lại thứ vốn là của mình?" — **Lục Thiên:** "Là của em. Chỉ là anh đến sớm hơn em một bước."

Shot 3 (Cận cảnh): Chiếc nhẫn cưới của cô lấp lánh trên tờ hợp đồng hôn nhân. **Lục Thiên:** "Hợp đồng của chúng ta còn nửa năm. Em muốn giữ hay chấm dứt, anh đều theo em."

### S06_B · Bàn gỗ lớn — Hoàng hôn, sau 3B (~36s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** giấy hẹn trả dần viết tay

**Bối cảnh & neo không gian:** Bàn gỗ lớn của xưởng, một tờ giấy vẽ trắng được rút ra từ tập bản vẽ, cửa kính phía sau nhuộm màu hổ phách.

**Ánh sáng & màu sắc:** Ánh hoàng hôn cam nhạt, bóng dài; tông be – nâu gỗ lắng xuống.

Shot 1 (Cận cảnh): Gia Hân rút một tờ giấy trắng, tự tay viết "Giấy hẹn trả dần": số tiền gốc, mỗi tháng trích từ doanh thu xưởng. Đầu bút dừng lại ở dòng cuối cùng.

Shot 2 (Trung cảnh & thoại): **Lục Thiên:** "Anh đã xóa nợ rồi." — **Gia Hân:** "Anh xóa nợ cho em khi em còn đang giấu anh. Em muốn trả phần của mình bằng chính tay em, để đứng ngang hàng với anh."

Shot 3 (Cận cảnh): Lục Thiên im lặng nhìn nét chữ của cô, rồi cầm bút ký tên bên dưới. **Lục Thiên:** "Anh giữ nó. Còn hợp đồng một năm của chúng ta — em muốn giữ hay chấm dứt, anh đều theo em."

### S07 · Xưởng về đêm — Bản vẽ trong tập hồ sơ da nâu (~32s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** tập hồ sơ da nâu (trước: buộc dây · sau: mở ra, bản vẽ phục dựng xưởng)

**Bối cảnh & neo không gian:** Bàn gỗ lớn trong xưởng, đèn bàn bật vàng; trên bàn là giấy tờ của buổi chiều, tập hồ sơ da nâu của Lục Thiên đã tháo dây; ngoài cửa kính là sân tối.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng ấm trong căn xưởng tối, tông be – nâu gỗ trầm lại.

Shot 1 (Trung cảnh): Trời đã tối. Gia Hân ngồi một mình bên bàn gỗ, lần đầu mở tập hồ sơ da nâu mà cô chưa bao giờ đụng tới. Bên trong không chỉ có giấy tờ: là hàng chục bản vẽ — mặt bằng xưởng được phục dựng, từng khung cửa, từng kệ cuộn giấy, ghi chú nhỏ bằng nét chữ của anh.

Shot 2 (Cận cảnh): Một bản vẽ đề ngày sáu tháng trước: "Xưởng của Hân — cửa kính hướng đông để nắng sáng chiếu vào bàn vẽ của em." Cô đặt tay lên dòng chữ, ngón tay run.

Shot 3 (Cận mặt & thoại): Lục Thiên đặt cốc trà cạnh tay cô, không nói gì, rồi đứng lùi ra. **Gia Hân:** "Anh vẽ lại cả xưởng của em. Suốt nửa năm." — **Lục Thiên:** "Anh là kiến trúc sư thật. Điều đó anh không nói dối." Cô nhìn bản hợp đồng một năm bên cạnh, rồi nhìn anh.

**[LỰA CHỌN 4: Hợp đồng đi về đâu?]**
* **4A** · Trách nhẹ sự giấu giếm của anh nhưng không giấu nổi sự xúc động → `S08_A`
* **4B** · Xé bỏ điều khoản "kết hôn giả", đổi thành lời hẹn nghiêm túc → `S08_B` — *locked: cần cờ GIỮ TỰ TRỌNG (đi 3B). Gợi ý khóa: "Em chưa tự đứng lên trả phần của mình, chưa đủ ngang hàng để hẹn một lời nghiêm túc."*
* **4C** · Tháo nhẫn cưới đặt lên hợp đồng, xin chấm dứt hợp đồng và đi một mình → `S08_C`

### S08_A · Nắng chiều trên khung cửa — Trước sân xưởng thiết kế, sau 4A (~34s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** bản hợp đồng hôn nhân còn nguyên

**Bối cảnh & neo không gian:** Khoảng sân nhỏ lát gạch trước cửa kính xưởng thiết kế, chậu cây xanh, bàn gỗ ngoài trời và ánh nắng chiều ấm áp.

**Ánh sáng & màu sắc:** Ánh nắng vàng chiều tà dịu ngọt, tạo cảm giác bình yên và khởi đầu mới.

Shot 1 (Toàn cảnh): Chiều hôm sau, cửa kính xưởng mở rộng; Gia Hân và Lục Thiên cùng bước ra khoảng sân đầy nắng, bản hợp đồng còn nguyên trong tay cô.

Shot 2 (Trung cảnh & thoại): **Gia Hân:** "Anh giấu em suốt nửa năm. Em đáng ra phải giận anh lắm." — **Lục Thiên:** "Em có quyền." — **Gia Hân:** "Nhưng em chỉ thấy tay mình run vì nhẹ nhõm."

Shot 3 (Cận cảnh): Bàn tay Lục Thiên tự nhiên nắm lấy tay Gia Hân, không còn khoảng cách của bản hợp đồng cũ.

Shot 4 (Toàn cảnh chậm): Gia Hân mỉm cười nhẹ nhõm, ánh mắt sáng rõ nhìn anh; khung hình giữ ổn định trong ánh nắng chiều ấm áp.

### S08_B · Nắng chiều trên khung cửa — Trước sân xưởng thiết kế, sau 4B (~34s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** bản hợp đồng — trước: nguyên vẹn; sau: trang điều khoản kết hôn giả bị xé làm đôi

**Bối cảnh & neo không gian:** Khoảng sân nhỏ lát gạch trước cửa kính xưởng thiết kế, chậu cây xanh, bàn gỗ ngoài trời và ánh nắng chiều ấm áp.

**Ánh sáng & màu sắc:** Ánh nắng vàng chiều tà dịu ngọt, tạo cảm giác bình yên và khởi đầu mới trọn vẹn.

Shot 1 (Trung cảnh & thoại): Chiều hôm sau, trước khi bước ra sân, Gia Hân lật tới trang điều khoản "hôn nhân có thời hạn một năm", xé làm đôi. **Gia Hân:** "Điều khoản này em không ký lại." — **Lục Thiên:** "Vậy thay bằng gì?" — **Gia Hân:** "Bằng một lời hẹn nghiêm túc: em ở lại, và lần này em là người chọn."

Shot 2 (Toàn cảnh): Hai mảnh giấy rơi xuống nền gạch; cửa kính xưởng mở rộng, hai người cùng bước ra khoảng sân đầy nắng.

Shot 3 (Cận cảnh): Bàn tay Lục Thiên nắm lấy tay Gia Hân, không còn khoảng cách của bản hợp đồng cũ.

Shot 4 (Toàn cảnh chậm): Gia Hân mỉm cười nhẹ nhõm, ánh mắt sáng rõ nhìn anh; khung hình giữ ổn định trong ánh nắng chiều ấm áp.

### S08_C · Cổng xưởng — Chiều muộn, sau 4C (~30s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** chiếc nhẫn cưới (trước: trên tay · sau: đặt trên bản hợp đồng)

**Bối cảnh & neo không gian:** Bệ cửa sổ xưởng với bản hợp đồng hôn nhân; chiếc vali nhỏ cạnh cánh cửa gỗ phía sau; ngoài kia là khoảng sân và cổng xưởng.

**Ánh sáng & màu sắc:** Ánh nắng chiều xiên, vàng nhạt nhưng lạnh; tông be – nâu gỗ phai dần.

Shot 1 (Cận cảnh): Chiều hôm sau, chiếc vali đã xếp sẵn cạnh cánh cửa gỗ phía sau. Gia Hân tháo chiếc nhẫn cưới khỏi ngón áp út, đặt lên bản hợp đồng trên bệ cửa sổ.

Shot 2 (Cận mặt & thoại): **Gia Hân:** "Em cần một nơi để tự đứng vững — không có hợp đồng nào bên cạnh." — **Lục Thiên:** "Anh sẽ không ép em ở lại. Cánh cửa này luôn mở."

Shot 3 (Trung cảnh): Cô kéo vali ra khỏi cánh cửa gỗ phía sau; Lục Thiên đứng bất động bên bệ cửa sổ, bàn tay anh đặt lên chiếc nhẫn.

→ `END_HOP_DONG_CHAM_DUT`

### S09 · Lời hẹn không thời hạn — Sân xưởng, lúc chạng vạng (~30s)

**Nhân vật:** Gia Hân · Lục Thiên · **Đạo cụ neo:** hai nửa trang hợp đồng bị xé + một dòng chữ viết tay mới

**Bối cảnh & neo không gian:** Bàn gỗ ngoài trời trước cửa kính xưởng, chậu cây xanh; trên bàn là bản hợp đồng đã mất trang điều khoản kết hôn giả.

**Ánh sáng & màu sắc:** Ánh chạng vạng vàng cam, đèn trong xưởng bật lên sau cửa kính.

Shot 1 (Trung cảnh): Gia Hân ngồi xuống bàn gỗ ngoài trời, lấy bút, viết thêm vào chỗ trang giấy bị xé một dòng tay: "Không thời hạn." Lục Thiên đứng nhìn, ngập ngừng đặt bút ký bên cạnh.

Shot 2 (Cận mặt & thoại): **Gia Hân:** "Lần này em ký không phải vì cứu xưởng." — **Lục Thiên:** "Vậy em ký vì điều gì?" — **Gia Hân:** "Vì em đã dám nói thật với anh ngay từ đầu, và anh đã học cách nói thật với em."

Shot 3 (Cận cảnh): Hai chữ ký nằm cạnh nhau trên nền giấy, mực chưa khô.

→ `END_HOP_DONG_TRON_DOI`

### CÁC KẾT CỤC

#### END_HOP_DONG_TRON_DOI · ENDING 1 – Hợp Đồng Trọn Đời *(True)*

**Cách đạt:** thú nhận nợ ngay từ đầu (1B) → tự trả phần của mình (3B) → xé điều khoản kết hôn giả (4B); khối Kiểm tra sau S08_B đi 1B, qua S09. **Chơi lại:** từ LỰA CHỌN 1, chọn 1B rồi 3B để mở 4B.

Từ hôn nhân hợp đồng thành tình yêu thật sự, cùng nhau gây dựng lại xưởng thiết kế. Đèn trong xưởng sáng lên, hai bóng người đứng cạnh nhau trước bản vẽ phục dựng đang được treo lên tường.

**Lời dẫn (VO):** "Có những bản hợp đồng bắt đầu bằng một lời giấu, và kết thúc bằng một lời hứa không thời hạn."

#### END_CHU_NO_NGOT_NGAO · ENDING 2 – Chủ Nợ Ngọt Ngào *(Bittersweet)*

**Cách đạt:** chọn 4A (mọi tổ hợp cờ), hoặc chọn 4B khi đi 1A (chưa thú nhận nợ; khối Kiểm tra sau S08_B đi 1A). **Chơi lại:** thử 1B + 3B + 4B để mở kết True.

Gia Hân quyết định "trả nợ" cả đời bằng cách ở bên Lục Thiên.

**Gia Hân:** "Anh nói anh đã xóa nợ. Nhưng em nợ anh nhiều hơn mấy dòng giấy — em sẽ trả bằng cả đời." — **Lục Thiên:** "Chủ nợ này không đòi gì khác ngoài em."

**Lời dẫn (VO):** "Khoản nợ tiền đã được xóa; khoản nợ tình thì cô vẫn đang học cách nhận."

#### END_HOP_DONG_CHAM_DUT · ENDING 3 – Hợp Đồng Chấm Dứt *(Bad)*

**Cách đạt:** chọn 4C ở LỰA CHỌN 4 (mọi tổ hợp cờ), qua S08_C. **Chơi lại:** từ LỰA CHỌN 4, chọn 4A.

Gia Hân kéo vali ra khỏi cổng xưởng; căn xưởng vẫn thuộc về cô, nhưng nắng chiều trên bàn gỗ chỉ còn một cốc cà phê nguội và chiếc nhẫn nằm trên bản hợp đồng.

**Lời dẫn (VO):** "Cô giữ được xưởng, và đánh mất người duy nhất đã giữ nó cho cô."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Thêm chế độ `free` với 2 cờ: `thu_nhan_no` (đặt ở 1B, đọc ở khối Kiểm tra sau S08_B) và `giu_tu_trong` (đặt ở 3B, đọc ở 4B).
* **Tách nhánh thật:** LỰA CHỌN 1 (S02_A sân trước xưởng / S02_B trong xưởng), LỰA CHỌN 2 (S03_A hỏi thẳng / S03_B im lặng), LỰA CHỌN 3 (S06_A nhận lại / S06_B tự trả dần), LỰA CHỌN 4 (S08_A / S08_B / S08_C → ba kết). Nhánh của lựa chọn 1–3 nhập lại ở cảnh mở đầu trung tính (S04, S05, S07).
* **Thêm cảnh mới (tổng 14 cảnh + 3 kết = 17):** S04 hồi tưởng ký hợp đồng sáu tháng trước (giải thích chữ ký "ký sẵn"), S05 chiều muộn (giấy chuyển nhượng chờ chữ ký), S06_A/S06_B (hệ quả của lựa chọn 3), S07 đêm (bản vẽ phục dựng xưởng trong tập hồ sơ da nâu — bằng chứng Thiên là kiến trúc sư thật), S08_C (cảnh dẫn vào kết Bad), S09 (cảnh dẫn vào kết True, lời hẹn không thời hạn). Lựa chọn 3A/3B của bản gốc nay là 4A/4B.
* Thêm kết `END_HOP_DONG_CHAM_DUT` (Bad, 4C). Gán loại: `END_HOP_DONG_TRON_DOI` = True, `END_CHU_NO_NGOT_NGAO` = Bittersweet; điều kiện tới từng kết đã ghi rõ.
* Sửa lỗ hổng: tập hồ sơ da nâu gieo sẵn ở S01 (nguồn hợp đồng + giấy xóa nợ ở S03, bản vẽ ở S07); nhẫn cưới gieo ở S01 (dùng ở S08_C); Lục Thiên xuống kho ở S01 để Gia Hân giấu nợ được và lệnh niêm phong xuất hiện hợp lý.
* Giải thích mâu thuẫn "chủ nợ lớn nhất lại là chồng": lệnh niêm phong là hồ sơ cũ của quỹ chưa kịp gỡ ("Lệnh hoãn tôi gửi sáng nay chưa tới chỗ anh sao?").
* Chữ ký "sáu tháng trước" trùng ngày hai người ký hợp đồng hôn nhân (khớp "nửa năm sống chung"), được dựng lại ở S04.
* Bỏ khối "Prompt AI"; bỏ số giây từng shot (thay bằng ước lượng thời lượng cảnh); thêm Thị trường (VN) vì bản gốc chưa ghi.

**Thời lượng ước tính (cảnh ~30–40s, kết ~28s):**
* Ngắn nhất ≈ 304s: S01 40 + S02 36 + S03 36 + S04 30 + S05 36 + S06 36 + S07 32 + S08_C 30 + kết 28 (đường 4C).
* Trung vị ≈ 308s (đường 4A: 9 cảnh + kết 2).
* Dài nhất ≈ 340s (đường True: S01 40 + S02 36 + S03_A 38 + S04 30 + S05 36 + S06 36 + S07 32 + S08_B 34 + S09 30 + kết 28).
* Mỗi đường có 4 lựa chọn.

**Kiểm tra tổ hợp cờ ở LỰA CHỌN 4:** (không cờ) → 4A, 4C mở; (`thu_nhan_no`) → 4A, 4C; (`giu_tu_trong`) → 4A, 4B, 4C; (cả hai) → 4A, 4B, 4C. Không ngõ cụt, cả 3 kết tới được từ S01.

**Sửa logic (vòng kiểm tra):**
* `S03_A`/`S03_B`: thêm câu nối — sau 1A cả ba đang ở sân, nay Lục Thiên dẫn hai người trở vào xưởng trước khi sang bệ cửa sổ. `S02_A`: thêm "→ LỰA CHỌN 2".
* `S05`: thêm "cả buổi trôi qua lặng lẽ" để nối từ sáng sang chiều.
* `S06_B`: câu của Gia Hân không còn nói "người dám nói" (sai nếu đi 1A, cô từng giấu); đổi thành trung tính theo đường.
* `S08_A`/`S08_B`/`S08_C`: S07 là đêm nhưng S08 là nắng chiều → ghi rõ "chiều hôm sau"; `S08_C` ghi vali đã xếp sẵn (trước đó chưa gieo).
* `END_HOP_DONG_TRON_DOI`: VO "lời hứa không cần chữ ký" mâu thuẫn S09 (hai người ký) → "không thời hạn". Trung vị sửa 315s → 308s theo cộng thực.

**Lựa chọn yếu nhất:** LỰA CHỌN 2 — hai nhánh chỉ đổi cảnh và cảm xúc (Hân chất vấn / Hân im lặng), chưa đặt hay đọc cờ; có thể cho 2B thêm một manh mối riêng.

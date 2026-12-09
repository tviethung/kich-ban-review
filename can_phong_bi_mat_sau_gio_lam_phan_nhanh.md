# KỊCH BẢN PHÂN NHÁNH — CĂN PHÒNG BÍ MẬT SAU GIỜ LÀM (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `can_phong_bi_mat_sau_gio_lam.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Việt Nam (đề xuất; bản gốc chưa ghi) · tiền VND · tên nhân vật Việt (Hà My, Minh Triết, Thư Kỳ An) |
| Thể loại · cơ chế | Ngôn tình công sở – Vợ bí mật của Chủ tịch – Twist kẻ chen chân không cần người chồng · Hà My và Minh Triết kết hôn bí mật vì hợp đồng gia đình, cô làm nhân viên quèn để hỗ trợ anh âm thầm; Thư Kỳ An giả vờ ngây thơ để tiếp cận Minh Triết và chèn ép Hà My. Cái giá của lựa chọn: lật bài bằng đoạn quay hay bằng giấy tờ, và đêm hợp đồng đáo hạn phải mất một thứ: vỏ bọc (và những đồng nghiệp từng tin cô), tờ đơn trong tay kẻ thù, hoặc cuộc hôn nhân cùng 51% cổ phần |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Văn phòng Chủ tịch tầng cao, đêm sau giờ làm (S01–S07_A, S08_A Shot 1–2) · B: Cửa văn phòng & hành lang thang máy tầng cao (S07_B, S07_C, S08_A Shot 3–8) |
| Nhân vật | `ha_my` Hà My (vợ bí mật, nắm 51% cổ phần theo hợp đồng gia đình; sơ mi/chân váy công sở gọn gàng, kẹp tài liệu, điện thoại kẹp trên tập hồ sơ) · `minh_triet` Minh Triết (Chủ tịch, chồng; vest tối màu vắt trên lưng ghế sau giờ làm, sơ mi trắng, cà vạt chỉnh tề, khăn tay trong túi ngực áo vest) · `thu_ky_an` Thư Kỳ An (nhân viên mới, bí mật là người thừa kế kế tiếp trong hợp đồng; váy công sở sáng màu, cốc cà phê, biểu cảm giả vờ yếu đuối, thẻ ra vào tầng Chủ tịch đeo cổ) · vai phụ không tên: vài nhân viên tăng ca ngoài vách kính |
| Cờ | `co_doan_quay=true` · **ĐÃ CÓ ĐOẠN QUAY**: đoạn quay trên điện thoại của Hà My cho thấy An tự nghiêng cốc cà phê (điện thoại quay từ đầu `S01` trên mọi đường; cờ bật khi Hà My đem nó ra dùng) — đặt ở 1A, 2A hoặc 3B, đọc ở 4A — gợi ý khóa: "Chưa ai xem đoạn quay An tự đổ cà phê" / "Nobody has seen the footage of An spilling the coffee" <br> `hop_dong_ra_mat=true` · **HỢP ĐỒNG ĐÃ RA MẶT**: hợp đồng gia đình (điều khoản 51% cổ phần, phụ lục đơn ly hôn ký sẵn, dòng người thừa kế kế tiếp) đã được mở trên bàn trước mặt An — đặt ở 1B, 2B hoặc 3A, đọc ở 4A — gợi ý khóa: "Hợp đồng gia đình chưa ra mặt, Hà My chưa có quyền ký" / "The family contract is still hidden; Hà My has no authority to sign" |
| Cờ là gì? | ĐÃ CÓ ĐOẠN QUAY = có bằng chứng An tự làm đổ cà phê rồi vu cho Hà My. HỢP ĐỒNG ĐÃ RA MẶT = giấy tờ chứng minh Hà My là vợ và là cổ đông lớn nhất đã nằm trên bàn. Tự tay ký lệnh sa thải An cần cả hai: một lý do và một chữ ký có quyền; ghép hai thứ lại cũng là cách Hà My nhìn ra An thật sự muốn gì |
| Kết cục | `END_CHINH_THAT` (True, cần cả hai cờ, chọn 4A) · `END_NGUOC_TONG_TAI` (Bittersweet, chọn 4B) · `END_TO_DON_KY_SAN` (Bad, chọn 4C; đã gộp `END_CHUA_TAN_CA` cũ vào đây) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Văn phòng tối, An tự đổ cà phê lên áo Minh Triết rồi vu cho Hà My"] --> C1{"LỰA CHỌN 1: đáp trả lời vu khống?"}
    C1 -->|"1A · Giơ điện thoại đang quay lại toàn cảnh (đặt cờ ĐÃ CÓ ĐOẠN QUAY)"| S02_A["S02_A · A: An giật điện thoại, đoạn quay phát lại bàn tay An tự nghiêng cốc"]
    C1 -->|"1B · Im lặng đặt tờ đơn ly hôn lên bàn trước mặt cả hai (đặt cờ HỢP ĐỒNG ĐÃ RA MẶT)"| S02_B["S02_B · A: An vồ tờ đơn, Minh Triết nhận ra chữ ký của chính mình"]
    S02_A --> C2{"LỰA CHỌN 2: xử lý An thế nào?"}
    S02_B --> C2
    C2 -->|"2A · Vạch trần bộ mặt thật của An trước sự sững sờ của nhân viên (đặt cờ ĐÃ CÓ ĐOẠN QUAY)"| S03_A["S03_A · A: Cửa kính mở, nhân viên tăng ca xem đoạn quay"]
    C2 -->|"2B · Lạnh lùng tuyên bố hủy mọi ưu ái dành cho An (đặt cờ HỢP ĐỒNG ĐÃ RA MẶT)"| S03_B["S03_B · A: Trang ký của hợp đồng gia đình, thẻ ra vào của An bị thu lại"]
    S03_A --> S04["S04 · A: An bị dồn vào góc, dọa đăng bài lên nhóm chung công ty"]
    S03_B --> S04
    S04 --> C3{"LỰA CHỌN 3: An dọa đăng bài?"}
    C3 -->|"3A · Mở trang điều khoản cổ phần của hợp đồng trước mặt An (đặt cờ HỢP ĐỒNG ĐÃ RA MẶT)"| S05_A["S05_A · A: Trang 51% cổ phần, ngón tay An khựng trên nút gửi"]
    C3 -->|"3B · Phát đoạn quay sát mặt An, để Minh Triết lên tiếng (đặt cờ ĐÃ CÓ ĐOẠN QUAY)"| S05_B["S05_B · A: Đoạn quay chiếu trước mặt An, Minh Triết úp điện thoại của An xuống bàn"]
    S05_A --> S06["S06 · A: Ghế Chủ tịch, An tung đòn cuối: hợp đồng đáo hạn nửa đêm nay"]
    S05_B --> S06
    S06 --> C4{"LỰA CHỌN 4: bà chủ quyết gì?"}
    C4 -->|"4A · Hà My tự tay ký lệnh xử lý An (cần cờ ĐÃ CÓ ĐOẠN QUAY: đi 1A, 2A hoặc 3B; và cờ HỢP ĐỒNG ĐÃ RA MẶT: đi 1B, 2B hoặc 3A)"| S07_A["S07_A · A: Ánh mắt trong đoạn quay và dòng T.K.A., An lộ mặt người thừa kế"]
    C4 -->|"4B · Hà My đứng dậy rời đi, để Minh Triết tự giải quyết"| S07_B["S07_B · B: Minh Triết chặn cửa thang máy, An cất tờ đơn vào túi"]
    C4 -->|"4C · Đặt tờ đơn ly hôn ký sẵn lên ghế Chủ tịch rồi rời đi"| S07_C["S07_C · B: Cửa thang máy khép, An chỉ dòng thừa kế trên tờ đơn"]
    S07_A --> S08_A["S08_A · A-B: Ký lệnh tại bàn, nhóm chat công ty dậy sóng, An ra thang máy, Minh Triết lau tay cho vợ"]
    S08_A --> E_A(["ENDING 1 · Chính Thất"])
    S07_B --> E_B(["ENDING 2 · Ngược Tổng Tài"])
    S07_C --> E_C(["ENDING 3 · Tờ Đơn Ký Sẵn"])
```

### Mở đầu / Tóm tắt

Hà My và Minh Triết kết hôn bí mật vì hợp đồng gia đình, cô tình nguyện làm nhân viên quèn để hỗ trợ anh âm thầm. Thư Kỳ An — nhân viên mới đầy mưu mô — lại giả vờ ngây thơ để tiếp cận Minh Triết và chèn ép Hà My.

**Điều người xem biết từ đầu:** hợp đồng gia đình ghi Hà My nắm 51% cổ phần tập đoàn, đổi lại cô làm việc ẩn danh một năm bên cạnh chồng; cuối hợp đồng là phụ lục đơn ly hôn cả hai đã ký sẵn, có hiệu lực nếu Hà My để lại nó vào đêm đáo hạn. Đêm nay là đêm đáo hạn: Hà My mang bản hợp đồng lên phòng Chủ tịch để cùng Minh Triết quyết định giữ hay xé.

**Twist cốt lõi (chỉ lộ trọn ở kết True):** An chưa bao giờ muốn Minh Triết. Dòng chữ nhỏ cuối trang hợp đồng — "Người thừa kế kế tiếp: T.K.A." — là Thư Kỳ An. Nếu hôn nhân chấm dứt bằng tờ đơn ký sẵn, 51% cổ phần về tay cô ta. Cú đổ cà phê không nhằm quyến rũ người chồng mà nhằm ép người vợ tự bỏ đi đúng đêm nay.

### Tuyến nhân vật

* **Hà My (vợ bí mật, "nhân viên quèn"):** Sơ mi/chân váy công sở gọn gàng, kẹp tài liệu; điện thoại kẹp trên tập hồ sơ, đang quay theo quy định bàn giao hồ sơ mật ngoài giờ. Trong kẹp: hồ sơ công việc, bên dưới là hợp đồng gia đình kèm tờ đơn ly hôn ký sẵn.
* **Minh Triết (Chủ tịch, chồng):** Vest tối màu, cà vạt chỉnh tề; sau giờ làm áo vest vắt trên lưng ghế Chủ tịch, trên người là sơ mi trắng (nơi vệt cà phê đổ lên). Khăn tay gấp trong túi ngực áo vest.
* **Thư Kỳ An (nhân viên mới):** Váy công sở sáng màu, cốc cà phê, biểu cảm giả vờ yếu đuối; đeo thẻ ra vào tầng Chủ tịch (ưu ái được cấp sớm), điện thoại trong túi váy. Mục tiêu thật: tờ đơn ly hôn, không phải người chồng.
* **Vai phụ không tên:** vài nhân viên tăng ca ở khu làm việc ngoài vách kính (nền S01, tụ lại ở S03_A).

### S01 · Văn phòng tối — Phòng Chủ tịch tầng cao (≈37s)

**Bối cảnh & neo không gian:** Văn phòng kính lớn nhìn ra thành phố đêm, bàn làm việc lớn ở giữa, bộ sofa da ở góc, ly cà phê đặt cạnh mép bàn. Áo vest của Minh Triết vắt trên lưng ghế Chủ tịch. Ngoài vách kính, khu làm việc chung còn vài nhân viên tăng ca cúi đầu trước màn hình.

**Ánh sáng & màu sắc:** Đèn bàn làm việc vàng dịu kết hợp ánh đèn thành phố xanh/trắng qua kính.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Hà My đẩy cửa cầm tập tài liệu bước vào; An đang nghiêng người cạnh bàn làm việc.

**Shot 2 (6s · Trung cảnh & thoại):** An liếc lên, giọng nhẹ như đùa xã giao.

**AN:** "Ngày cuối rồi mà chị vẫn chăm thế."

**Shot 3 (6s · Cận cảnh):** Điện thoại kẹp trên tập tài liệu của Hà My, chấm đỏ "ĐANG QUAY" sáng; mép một tờ giấy ghi "HỢP ĐỒNG GIA ĐÌNH – PHỤ LỤC: ĐƠN LY HÔN" lấp ló dưới hồ sơ, dòng chữ nhỏ cuối trang "Người thừa kế kế tiếp:" — phần tên bị chính chiếc điện thoại đè che mất.

**Shot 4 (7s · Trung cảnh):** Cốc cà phê nghiêng đổ lên áo sơ mi Minh Triết, An ngã vào lòng anh.

**Shot 5 (6s · Cận cảnh):** Vệt cà phê sẫm trên áo trắng và gương mặt hoảng hốt giả tạo của An; mắt An không nhìn Minh Triết mà liếc về kẹp tài liệu trên tay Hà My.

**Shot 6 (6s · Trung cảnh & thoại):**

**AN:** "Chị Hà My, sao chị lại đẩy em?"

Hà My đứng yên nhìn thẳng, cách bàn ba bước chân.

**[LỰA CHỌN 1: đáp trả lời vu khống?]**

* **1A** · Giơ điện thoại đang quay lại toàn cảnh → `S02_A` (đặt cờ ĐÃ CÓ ĐOẠN QUAY)
* **1B** · Im lặng đặt tờ đơn ly hôn lên bàn trước mặt cả hai → `S02_B` (đặt cờ HỢP ĐỒNG ĐÃ RA MẶT)

### S02_A · Lật bài ngửa — Đoạn quay phát lại (≈32s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn làm việc lớn, bộ sofa da và cửa văn phòng phía sau; Hà My giơ điện thoại ngang ngực, màn hình hướng về phía Minh Triết.

**Ánh sáng & màu sắc:** Ánh sáng văn phòng tập trung vào khu vực bàn làm việc, tạo không khí ngột ngạt; màn hình điện thoại hắt sáng trắng lên mặt An.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** An định giật điện thoại khỏi tay Hà My; khuỷu tay An quệt trúng ly cà phê ở mép bàn, cà phê bắn lên mu bàn tay Hà My.

**Shot 2 (6s · Cận tay):** Minh Triết giữ chặt cổ tay An, hất ra dứt khoát.

**Shot 3 (7s · Cận màn hình):** Hà My bấm phát lại: khung hình đứng yên, cách bàn ba bước chân — không ai chạm vào An, bàn tay An tự nghiêng cốc cà phê lên áo Minh Triết.

**Shot 4 (6s · Cận biểu cảm):** An biến sắc ngỡ ngàng; Minh Triết rời mắt khỏi màn hình, ánh mắt nghiêm nghị hướng về An.

**Shot 5 (6s · Trung cảnh & thoại):**

**MINH TRIẾT:** "Đủ rồi. Cô đang làm gì vậy?"

→ LỰA CHỌN 2.

### S02_B · Lật bài ngửa — Tờ đơn ký sẵn (≈32s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn làm việc lớn, bộ sofa da và cửa văn phòng phía sau; trên bàn là tờ đơn ly hôn đặt trên bìa "HỢP ĐỒNG GIA ĐÌNH".

**Ánh sáng & màu sắc:** Ánh sáng văn phòng tập trung vào khu vực bàn làm việc, tạo không khí ngột ngạt.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** An vồ lấy tờ giấy trên bàn như định xé, nhưng ngón tay kẹp chặt mép giấy kéo về phía mình; khuỷu tay An quệt trúng ly cà phê ở mép bàn, cà phê bắn lên mu bàn tay Hà My.

**Shot 2 (6s · Cận tay):** Minh Triết giữ chặt cổ tay An, hất ra dứt khoát; tờ đơn rơi lại nguyên vẹn xuống bàn.

**Shot 3 (7s · Cận cảnh):** Tờ đơn ly hôn: hai chữ ký "Hà My" và "Minh Triết", dòng "Hiệu lực nếu Bên A để lại đơn này vào đêm hợp đồng gia đình đáo hạn"; góc dưới tờ đơn bị gập lên đúng chỗ ngón tay An vừa kẹp, che mất dòng chữ nhỏ cuối trang.

**Shot 4 (6s · Cận biểu cảm):** An biến sắc ngỡ ngàng; Minh Triết nhận ra chữ ký của chính mình, ánh mắt nghiêm nghị hướng về Hà My.

**Shot 5 (6s · Trung cảnh & thoại):**

**MINH TRIẾT:** "Đủ rồi. Cô đang làm gì vậy?"

**[LỰA CHỌN 2: xử lý An thế nào?]**

* **2A** · Vạch trần bộ mặt thật của An trước sự sững sờ của nhân viên → `S03_A` (đặt cờ ĐÃ CÓ ĐOẠN QUAY)
* **2B** · Lạnh lùng tuyên bố hủy mọi ưu ái dành cho An → `S03_B` (đặt cờ HỢP ĐỒNG ĐÃ RA MẶT)

### S03_A · Vạch trần — Cửa kính mở ra khu làm việc (≈34s)

**Bối cảnh & neo không gian:** Cửa kính văn phòng Chủ tịch mở ra khu làm việc chung; ba bốn nhân viên tăng ca đứng dậy khỏi bàn, tụ lại ở ngưỡng cửa.

**Ánh sáng & màu sắc:** Đèn trắng khu làm việc tràn vào căn phòng vàng dịu, phá vỡ không khí riêng tư.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Hà My mở toang cửa kính, cầm điện thoại giơ màn hình về phía nhóm nhân viên tăng ca.

**Shot 2 (7s · Cận màn hình):** Đoạn quay từ lúc Hà My bước vào, khung hình đứng yên cách bàn ba bước chân: bàn tay An tự nghiêng cốc cà phê lên áo Minh Triết.

**Shot 3 (6s · Trung cảnh):** Nhân viên tăng ca nhìn nhau sững sờ, có người che miệng; An lùi một bước khỏi bàn.

**Shot 4 (7s · Cận mặt & thoại):**

**AN:** "Cái đó… góc quay lệch thôi mà!"

**Shot 5 (7s · Cận mặt & thoại):**

**HÀ MY:** "Góc nào thì tay em vẫn tự nghiêng cốc."

### S03_B · Hủy ưu ái — Trang ký của hợp đồng gia đình (≈33s)

**Bối cảnh & neo không gian:** Cửa kính khép kín; bàn làm việc lớn, hợp đồng gia đình mở ở trang ký với con dấu hai gia đình; thẻ ra vào tầng Chủ tịch trên cổ An.

**Ánh sáng & màu sắc:** Đèn bàn vàng dịu rọi thẳng xuống trang giấy, gương mặt ba người chìm nửa trong bóng.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hà My kéo hợp đồng gia đình ra giữa bàn, mở tới trang ký: chữ ký Hà My và Minh Triết, hai con dấu gia đình.

**Shot 2 (6s · Cận tay):** Hà My đưa tay ra; Minh Triết tháo thẻ ra vào khỏi cổ An, đặt vào lòng bàn tay vợ.

**Shot 3 (8s · Cận mặt & thoại):**

**HÀ MY:** "Thẻ ra vào tầng này, xe đưa đón, suất chuyển chính thức sớm của cô — hủy hết."

**Shot 4 (6s · Cận mặt & thoại):** An không nhìn tấm thẻ mà nhìn trang hợp đồng trên bàn.

**AN:** "Chị lấy quyền gì mà hủy?"

**Shot 5 (6s · Cận mặt & thoại):**

**HÀ MY:** "Quyền của người ký trang này."

### S04 · An phản đòn — Văn phòng Chủ tịch (≈33s)

**Bối cảnh & neo không gian:** Cửa kính đã khép; khu làm việc ngoài vách kính đã vắng. An đứng sát góc phòng cạnh sofa da, Hà My và Minh Triết ở hai bên bàn làm việc.

**Ánh sáng & màu sắc:** Đèn bàn vàng dịu; màn hình điện thoại của An là nguồn sáng lạnh duy nhất ở góc phòng.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** An lau khóe mắt, nước mắt khô ngay lập tức; cô rút điện thoại từ túi váy.

**Shot 2 (7s · Cận màn hình):** Nhóm chat chung của công ty; An gõ "Nhân viên quèn quyến rũ Chủ tịch — có ảnh", ngón cái treo trên nút gửi.

**Shot 3 (6s · Trung cảnh):** Minh Triết bước lên nửa bước rồi dừng, quay sang nhìn Hà My, để cô quyết.

**Shot 4 (6s · Cận mặt & thoại):**

**AN:** "Chị nghĩ mình thắng rồi sao?"

**Shot 5 (7s · Cận mặt & thoại):**

**AN:** "Em bấm gửi một cái, cả công ty sẽ biết chị leo lên bằng cách nào."

**[LỰA CHỌN 3: An dọa đăng bài?]**

* **3A** · Mở trang điều khoản cổ phần của hợp đồng trước mặt An → `S05_A` (đặt cờ HỢP ĐỒNG ĐÃ RA MẶT)
* **3B** · Phát đoạn quay sát mặt An, để Minh Triết lên tiếng → `S05_B` (đặt cờ ĐÃ CÓ ĐOẠN QUAY)

### S05_A · Trang 51% — Văn phòng Chủ tịch (≈33s)

**Bối cảnh & neo không gian:** Hà My đứng đối diện An ở góc phòng, tay cầm hợp đồng gia đình mở ở trang điều khoản; Minh Triết đứng lùi phía sau bàn.

**Ánh sáng & màu sắc:** Đèn bàn hắt vàng lên trang giấy; màn hình điện thoại của An tối dần.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hà My cầm hợp đồng gia đình lên, lật tới trang điều khoản, giơ ngang tầm mắt An.

**Shot 2 (7s · Cận cảnh):** Dòng chữ: "Bên A: Hà My — 51% cổ phần tập đoàn — làm việc ẩn danh một năm bên cạnh Bên B: Minh Triết (chồng)".

**Shot 3 (6s · Cận tay):** Ngón cái An khựng trên nút gửi, rồi buông điện thoại xuống.

**Shot 4 (7s · Cận mặt & thoại):**

**HÀ MY:** "Gửi đi. Nhớ chụp kèm trang này."

**Shot 5 (6s · Cận mặt & thoại):** An làm bộ sững sờ, nhưng không hỏi về người chồng; mắt cô dừng ở con số 51%, không chút ngạc nhiên.

**AN:** "Chị… là cổ đông?"

### S05_B · Đoạn quay chiếu lại — Văn phòng Chủ tịch (≈41s)

**Bối cảnh & neo không gian:** Kẹp tài liệu nằm trên bàn làm việc, điện thoại của Hà My trong tay cô; An ở góc phòng cạnh sofa da, Minh Triết đứng giữa hai người.

**Ánh sáng & màu sắc:** Đèn bàn vàng dịu; hai màn hình điện thoại đối diện nhau, ánh trắng hắt lên hai gương mặt; bóng Minh Triết phủ dần lên màn hình của An.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hà My không đáp lời dọa, bước tới chìa màn hình điện thoại sát mặt An: đoạn quay từ lúc cô bước vào, bàn tay An tự nghiêng cốc cà phê lên áo Minh Triết.

**Shot 2 (6s · Cận biểu cảm):** An chỉ liếc đoạn quay một giây; mắt cô trượt xuống kẹp tài liệu trên bàn, như thể thứ đáng sợ không nằm trên màn hình.

**Shot 3 (7s · Cận mặt & thoại):**

**HÀ MY:** "Gửi đi. Chị gửi đoạn này ngay bên dưới."

**Shot 4 (7s · Cận tay):** Minh Triết lấy điện thoại khỏi tay An, úp màn hình xuống mặt bàn.

**Shot 5 (8s · Cận mặt & thoại):**

**MINH TRIẾT:** "Cô cứ gửi. Tiêu đề nên ghi: Chủ tịch bảo vệ vợ mình."

**Shot 6 (6s · Cận cảnh):** Hà My khẽ thở ra; bàn tay còn vệt cà phê siết lại rồi buông.

### S06 · Tuyên bố chủ quyền — Trung tâm văn phòng Chủ tịch (≈39s)

**Bối cảnh & neo không gian:** Ghế Chủ tịch sau bàn làm việc lớn, rèm cửa kính cao, không gian rộng và sang trọng. Minh Triết đã khoác lại áo vest lên chiếc sơ mi còn vệt cà phê sẫm. Hợp đồng gia đình và tờ đơn ly hôn đã được Hà My gom lại vào kẹp tài liệu, kẹp nằm trên bàn; vệt cà phê đã khô trên mu bàn tay cô.

**Ánh sáng & màu sắc:** Ánh sáng trắng – vàng cân bằng, làm nổi bật khí chất quyền lực.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Minh Triết bước tới kéo Hà My ngồi vào vị trí ghế Chủ tịch.

**Shot 2 (6s · Cận cảnh):** Hà My ngồi vững trên ghế, ánh mắt bình thản mà sắc sảo.

**Shot 3 (6s · Trung cảnh & thoại):**

**MINH TRIẾT:** "Đây mới là bà chủ thực sự của tập đoàn này."

**Shot 4 (6s · Toàn cảnh):** An đứng sững ở góc phòng, không thốt nên lời.

**Shot 5 (7s · Cận mặt & thoại):** Rồi An bật cười khẽ, giọng không còn chút yếu đuối nào.

**AN:** "Bà chủ? Đến nửa đêm nay thôi. Anh Triết, hỏi chị ấy xem tờ đơn trong kẹp kia, đêm nay chị ấy xé hay để lại."

**Shot 6 (7s · Cận mặt & thoại):** Minh Triết khựng lại — ngày đáo hạn chỉ hai vợ chồng biết; anh nhìn xuống kẹp tài liệu rồi nhìn vợ; Hà My không né.

**HÀ MY:** "Tờ đó, anh cũng ký."

**[LỰA CHỌN 4: bà chủ quyết gì?]** — mỗi phương án đều mất một thứ.

* **4A** · Hà My tự tay ký lệnh xử lý An → `S07_A` *(cần cờ ĐÃ CÓ ĐOẠN QUAY: đi 1A, 2A hoặc 3B; và cờ HỢP ĐỒNG ĐÃ RA MẶT: đi 1B, 2B hoặc 3A; locked: "Chưa đủ đoạn quay và hợp đồng để ký lệnh" / "You need both the footage and the contract to sign the order")* — *Cái giá:* vỏ bọc nhân viên quèn và những đồng nghiệp đã tin cô suốt một năm; sáng mai cả tập đoàn biết chữ ký của bà chủ, cái bàn ngoài vách kính không còn là của cô.
* **4B** · Hà My đứng dậy rời đi, để Minh Triết tự giải quyết → `S07_B` — *Cái giá:* cơ hội lột mặt An; kẹp tài liệu bỏ quên trên bàn, An ở lại một mình với nó.
* **4C** · Đặt tờ đơn ly hôn ký sẵn lên ghế Chủ tịch rồi rời đi → `S07_C` — *Cái giá:* cuộc hôn nhân, và theo phụ lục, cả 51% cổ phần.

### S07_A · Lật bài — Ánh mắt trong đoạn quay (≈43s)

**Bối cảnh & neo không gian:** Ghế Chủ tịch, bàn làm việc lớn; lệnh sa thải Minh Triết vừa in, chờ ký, đặt cạnh điện thoại của Hà My và hợp đồng gia đình mở ở trang cuối. An đứng sát mép bàn, Minh Triết đứng sau ghế vợ.

**Ánh sáng & màu sắc:** Đèn bàn vàng dịu thu hẹp lại quanh mặt bàn; màn hình điện thoại hắt trắng lên tay Hà My.

**Shot & góc quay:**

**Shot 1 (8s · Cận mặt & thoại):** Hà My cầm bút trên lệnh sa thải; An bước sát mép bàn.

**AN:** "Chị ký đi. Sáng mai cả tập đoàn biết chị là ai, một năm làm nhân viên quèn đổ sông."

**Shot 2 (7s · Cận màn hình):** Hà My không đáp, tua đoạn quay tới khung An ngã vào lòng Minh Triết, phóng to: mắt An không nhìn anh mà nhìn thẳng vào ống kính, tức là vào chính kẹp tài liệu chiếc điện thoại đang kẹp.

**Shot 3 (7s · Cận cảnh):** Hà My rút tờ đơn ly hôn khỏi kẹp, vuốt phẳng góc dưới; lần đầu dòng chữ nhỏ cuối trang không bị gì che: "Người thừa kế kế tiếp: T.K.A."; mặt An trắng bệch.

**Shot 4 (8s · Cận mặt & thoại):**

**HÀ MY:** "T.K.A. — Thư Kỳ An. Em chưa bao giờ cần chồng chị."

**Shot 5 (7s · Cận mặt & thoại):**

**HÀ MY:** "Em cần chị tự để lại tờ đơn kia, đúng đêm nay."

**Shot 6 (6s · Cận mặt & thoại):** An buông vai, nụ cười ngây thơ rơi khỏi mặt.

**AN:** "Một năm. Em chờ chị bỏ cuộc cả một năm."

### S08_A · Trả giá — Bàn Chủ tịch ra sảnh thang máy: CHÍNH THẤT (≈52s)

**Bối cảnh & neo không gian:** Shot 1–2 tại bàn làm việc lớn trong văn phòng Chủ tịch (lệnh sa thải, tờ đơn, điện thoại của Hà My); Shot 3–8 ở cửa gỗ/kính văn phòng mở ra sảnh thang máy tầng cao. Ngoài vách kính, khu làm việc chung đã tắt gần hết đèn; chỉ còn đèn bàn của Hà My ở dãy cuối sáng, thẻ "Nhân viên – Hà My" treo trên màn hình tắt.

**Ánh sáng & màu sắc:** Đèn bàn vàng dịu ở Shot 1–2; đèn hành lang sáng rõ từ Shot 3, tạo cảm giác kết thúc rõ rệt; khu làm việc chung chìm trong tối, trừ một ngọn đèn bàn.

**Shot & góc quay:**

**Shot 1 (7s · Cận tay):** Chi tiết ký tên trên mặt bàn Chủ tịch: Hà My ký lệnh sa thải dưới dòng "Cổ đông – Hà My", rồi xé đôi tờ đơn ly hôn ký sẵn.

**Shot 2 (8s · Cận màn hình):** Điện thoại Hà My rung liên tục: thông báo nhân sự gửi toàn tập đoàn, "Người ký: Hà My – cổ đông 51%"; trong chính nhóm chat chung An định đăng bài, tin nhắn dồn lên: "Nhân viên quèn là bà chủ?", "Cả năm nay chị nghe hết tụi em nói gì à?"; một cái tên quen rời nhóm.

**Shot 3 (7s · Trung cảnh & thoại):** An thu dọn đồ đạc, bị mời rời khỏi khu vực văn phòng, ôm thùng giấy ra sảnh thang máy, dừng lại ngoái nhìn.

**AN:** "Chị thắng rồi. Từ mai chẳng ai dám ngồi ăn trưa với chị nữa."

**Shot 4 (6s · Cận cảnh):** Hà My nhìn qua vách kính về bàn của mình ở dãy cuối: tấm thẻ nhân viên treo trên màn hình tắt; cô không bước về phía đó.

**Shot 5 (7s · Trung cảnh & thoại):** Minh Triết nhìn theo Hà My, sắc mặt đổi hẳn sang dịu dàng; anh rút khăn tay từ túi ngực áo vest, lau vệt cà phê trên mu bàn tay vợ.

**MINH TRIẾT:** "Tay em bẩn rồi. Mấy việc này để anh."

**Shot 6 (6s · Cận mặt & thoại):**

**HÀ MY:** "Việc của bà chủ, bà chủ tự làm."

**Shot 7 (5s · Toàn cảnh chậm):** Cửa thang máy khép lại trước gương mặt tái nhợt của An.

**Shot 8 (6s · Toàn cảnh):** Khu làm việc ngoài vách kính, ngọn đèn cuối cùng trên bàn Hà My tắt; tấm thẻ nhân viên vẫn treo đó.

### S07_B · Hậu quả — Hành lang thang máy: NGƯỢC TỔNG TÀI (≈39s)

**Bối cảnh & neo không gian:** Cửa gỗ/kính văn phòng mở ra sảnh thang máy tầng cao; trong phòng, kẹp tài liệu của Hà My vẫn nằm trên bàn.

**Ánh sáng & màu sắc:** Đèn hành lang sáng rõ, tạo cảm giác kết thúc rõ rệt.

**Shot & góc quay:**

**Shot 1 (6s · Cận chân):** Bước chân rời đi dứt khoát: giày công sở của Hà My gõ đều trên sàn hành lang.

**Shot 2 (7s · Trung cảnh):** Minh Triết nhìn theo Hà My, sắc mặt đổi hẳn sang gấp gáp; điện thoại bàn đổ chuông, An gọi với theo, anh bỏ lại tất cả.

**Shot 3 (6s · Cận tay):** Bàn tay Minh Triết chèn vào khe cửa thang máy đang khép, cửa bật mở lại.

**Shot 4 (7s · Cận mặt & thoại):**

**MINH TRIẾT:** "Em đi đâu, anh đi đó. Chuyện trên kia để mai."

**Shot 5 (6s · Toàn cảnh chậm):** Cửa thang máy khép lại với hai người bên trong.

**Shot 6 (7s · Trung cảnh & thoại):** Văn phòng trống, đồng hồ treo tường chỉ 23:52; An mở kẹp tài liệu trên bàn, rút tờ đơn ly hôn ký sẵn, gấp gọn vào túi váy.

**AN:** "Mai à? Chị bỏ lại nó trước nửa đêm rồi."

### S07_C · Hậu quả — Hành lang thang máy: TỜ ĐƠN KÝ SẴN (≈39s)

**Bối cảnh & neo không gian:** Cửa gỗ/kính văn phòng mở ra sảnh thang máy tầng cao; trong phòng, ghế Chủ tịch trống, kẹp tài liệu vẫn nằm trên bàn.

**Ánh sáng & màu sắc:** Đèn hành lang sáng rõ nhưng lạnh, tạo cảm giác kết thúc rõ rệt.

**Shot & góc quay:**

**Shot 1 (6s · Cận tay):** Hà My đặt tờ đơn ly hôn ký sẵn lên ghế Chủ tịch, vuốt phẳng mép giấy.

**Shot 2 (7s · Cận mặt & thoại):**

**HÀ MY:** "Hợp đồng đáo hạn đêm nay. Anh ký từ năm ngoái rồi."

**Shot 3 (7s · Trung cảnh):** Minh Triết cầm tờ đơn lên, nhìn chữ ký của chính mình, sắc mặt gấp gáp; khi anh chạy ra, Hà My đã ở trong thang máy.

**Shot 4 (6s · Toàn cảnh chậm):** Cửa thang máy khép lại ngay trước mặt Minh Triết.

**Shot 5 (7s · Trung cảnh):** An bước tới cạnh anh, màn hình điện thoại trong tay cô sáng một dòng ghi chú "Đáo hạn: 00:00 — còn 0 ngày" đã đánh dấu xong; cô vuốt phẳng góc dưới tờ đơn trong tay anh, ngón tay đặt lên dòng "Người thừa kế kế tiếp: T.K.A."

**Shot 6 (6s · Cận mặt & thoại):**

**AN:** "Chúc mừng anh Triết. Từ mai, anh làm việc cho em."

### CÁC KẾT CỤC

#### END_CHINH_THAT · ENDING 1 – Chính Thất *(True)*

*Cách đạt:* `S06` → chọn 4A, cần cờ ĐÃ CÓ ĐOẠN QUAY (đi 1A, 2A hoặc 3B) và cờ HỢP ĐỒNG ĐÃ RA MẶT (đi 1B, 2B hoặc 3A) → `S07_A` → `S08_A`. Twist lộ trọn: An là người thừa kế kế tiếp, cú đổ cà phê nhắm vào tờ đơn chứ không vào người chồng. Hà My ký lệnh sa thải An, xé tờ đơn, giữ trọn chồng, cổ phần và công lý; cái giá trả ngay trên màn hình: chính nhóm chat An định bôi nhọ cô dậy sóng, đồng nghiệp một năm rời nhóm, bàn làm việc ngoài vách kính tắt đèn và không còn là của cô. Minh Triết dịu dàng lau tay cho vợ. *Gợi ý chơi lại:* nhặt lá cờ còn thiếu (đoạn quay: 1A/2A/3B; hợp đồng: 1B/2B/3A).

**Lời dẫn (VO / Dòng kết):** "Cô ta chờ một năm để tôi tự bỏ đi. Tôi ở lại bằng một chữ ký — và từ đêm nay, không bao giờ còn được làm người bình thường nữa."

#### END_NGUOC_TONG_TAI · ENDING 2 – Ngược Tổng Tài *(Bittersweet)*

*Cách đạt:* `S06` → chọn 4B (mở với mọi tổ hợp cờ) → `S07_B`. Hà My quay lưng rời đi, Minh Triết bỏ lại tất cả chạy đuổi theo: tình yêu được chứng minh, hai người cùng xuống thang máy; nhưng kẹp tài liệu bị bỏ quên trên bàn trước nửa đêm: tờ đơn ký sẵn nằm trong túi An, An vẫn ở lại công ty và sáng mai sẽ có một cuộc chiến giấy tờ. *Gợi ý chơi lại:* nhặt đủ hai cờ rồi chọn 4A.

**Lời dẫn (VO / Dòng kết):** "Anh chạy theo vợ. Còn tờ đơn ký sẵn thì ở lại với người kiên nhẫn hơn cả hai."

#### END_TO_DON_KY_SAN · ENDING 3 – Tờ Đơn Ký Sẵn *(Bad)*

*Cách đạt:* `S06` → chọn 4C (mở với mọi tổ hợp cờ) → `S07_C`. Bị lật ngược: Hà My tưởng mình bước đi tự do, nhưng đó đúng là nước đi An đếm ngược cả năm (ghi chú "còn 0 ngày" trên điện thoại An); hôn nhân chấm dứt, 51% cổ phần về tay người thừa kế kế tiếp. Kết này gộp `END_CHUA_TAN_CA` cũ (An đếm ngày đáo hạn) thành một đòn duy nhất. *Gợi ý chơi lại:* nhặt đủ hai cờ (đoạn quay: 1A/2A/3B; hợp đồng: 1B/2B/3A) rồi chọn 4A.

**Lời dẫn (VO / Dòng kết):** "Cô tưởng mình rời khỏi một cái bẫy. Thật ra cô vừa tự tay sập nó — đúng ngày An đếm đến số không."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**

* **Twist (thêm mới):** An là "người thừa kế kế tiếp" ghi cuối hợp đồng gia đình (T.K.A.); cô ta không cần Minh Triết mà cần Hà My tự để lại tờ đơn ly hôn ký sẵn đúng đêm đáo hạn để 51% cổ phần về tay mình. Đảo ngược niềm tin "An là kẻ chen chân muốn quyến rũ Chủ tịch", và đảo ngược ý nghĩa lựa chọn 1B/4C: rút tờ đơn ra là đang làm đúng điều An muốn. Lộ trọn ở `S07_A` (cảnh áp chót của kết True), chỉ khi người chơi có cả hai cờ: đoạn quay (ánh mắt An) + hợp đồng (dòng T.K.A.). Ở `S07_C` twist lộ như đòn phản công của An; ở `S07_B` chỉ để lại dấu hiệu (An cất tờ đơn vào túi).
* **Manh mối gài (S01–S03):** (1) hình ảnh: dòng chữ nhỏ "Người thừa kế kế tiếp:" ở `S01` Shot 3, tên bị điện thoại che (đường 1B: bị góc đơn An vừa kẹp gập lên che, `S02_B` Shot 3); (2) hình ảnh: An ngã vào lòng Minh Triết nhưng mắt liếc về kẹp tài liệu (`S01` Shot 5); (3) thoại nghe vô hại: "Ngày cuối rồi mà chị vẫn chăm thế." (`S01` Shot 2 — nghe như ngày cuối tuần, thật ra là ngày đáo hạn); (4) phụ: ở `S02_B` An "vồ" tờ đơn nhưng kéo về phía mình chứ không xé; ở `S03_B` An nhìn trang hợp đồng chứ không nhìn tấm thẻ; ở `S05_A` An hỏi "Chị… là cổ đông?" chứ không hỏi về người chồng; ở `S05_B` An chỉ liếc đoạn quay rồi nhìn kẹp tài liệu; ở `S06` An biết ngày đáo hạn là nửa đêm nay — điều chỉ hai vợ chồng biết (mọi đường).
* **Cao trào 3 nhịp ở 2 cảnh cuối trước kết:** đường 4B/4C: `S06` = bị dồn (An lật mặt: "Đến nửa đêm nay thôi", ép Minh Triết hỏi về tờ đơn, Hà My thừa nhận "Tờ đó, anh cũng ký") → `S07_x` = lật bài + trả giá (An cất tờ đơn / An chìa trang thừa kế cùng ghi chú đếm ngày; mỗi kết mất một thứ). Đường 4A: `S07_A` = bị dồn (An: ký đi thì một năm ẩn danh đổ sông) + lật bài (twist T.K.A.) → `S08_A` = trả giá (nhóm chat dậy sóng, đồng nghiệp rời nhóm, bàn cũ tắt đèn) rồi trọn vẹn (lau tay).
* **Lựa chọn cuối đau:** mỗi phương án 4A–4C ghi rõ *Cái giá* ở `S06`: vỏ bọc + đồng nghiệp / tờ đơn trong túi An (An ở lại) / hôn nhân + cổ phần.
* Thêm 2 cờ: `co_doan_quay` (1A, 2A, 3B) và `hop_dong_ra_mat` (1B, 2B, 3A), đọc ở 4A (cần cả hai). Lý do: ký lệnh sa thải cần một lý do (đoạn quay) và một chữ ký có quyền (hợp đồng 51%); ghép hai thứ cũng là chìa khóa của twist.
* LỰA CHỌN 1 rẽ thật: 1A → `S02_A` (điện thoại, đoạn quay phát lại), 1B → `S02_B` (tờ đơn ly hôn); thay cho `S02` gộp "giật điện thoại hoặc xé tờ giấy" của bản gốc. Hội tụ ở LỰA CHỌN 2.
* LỰA CHỌN 2 rẽ thật: 2A → `S03_A` (nhân viên tăng ca xem đoạn quay), 2B → `S03_B` (thu thẻ ra vào, dựa trên trang ký hợp đồng). Hội tụ ở `S04`.
* Thêm `S04` (An dọa đăng bài lên nhóm chung) + LỰA CHỌN 3 mới, rẽ `S05_A` (trang 51% cổ phần, đặt cờ hợp đồng lần 3) / `S05_B` (đoạn quay chiếu sát mặt An rồi Minh Triết lên tiếng, đặt cờ đoạn quay lần 3). Hội tụ ở `S06`.
* `S03` gốc thành `S06` (thêm nhịp bị dồn ở Shot 5–6); lựa chọn 3 gốc thành LỰA CHỌN 4 (4A/4B giữ nguyên nhãn 3A/3B gốc), thêm 4C.
* `S04` gốc (cảnh gộp "hoặc") tách thành các cảnh kết `S07_B`, `S07_C`, `S08_A` (cùng cửa văn phòng mở ra hành lang thang máy, cùng shot "cửa thang máy khép lại"); thêm `S07_A` (lật bài twist) trước `S08_A` trên đường True.
* Thêm 1 kết: `END_TO_DON_KY_SAN` (Bad, 4C — bị lật ngược bởi chính tờ đơn; đã gộp `END_CHUA_TAN_CA`, xem `Hoàn thiện lần cuối`). Gắn loại cho 2 kết gốc: `END_CHINH_THAT` True, `END_NGUOC_TONG_TAI` Bittersweet.
* Không thêm nhân vật có tên; nhân viên tăng ca là vai phụ không tên. Mọi shot trung/cận ≤ 2 nhân vật có tên; 3 người chỉ ở toàn cảnh (S01 Shot 1, S06 Shot 4) hoặc người thứ ba ở hậu cảnh xa.
* **Quy tắc shot ngắn:** mọi shot 5–8s, không có ngoại lệ > 8s. Thoại dài đã tách: `S04` Shot 4/5, `S07_A` Shot 4/5, `S03_B` Shot 3/4/5.

**Sửa logic và nâng twist (vòng kiểm tra):**

* Twist bị lộ sớm: `S01` Shot 3 in nguyên "T.K.A." (trùng tên Thư Kỳ An) → tên bị điện thoại kẹp che; `S02_B` Shot 3 tên bị góc đơn An vừa kẹp gập che (manh mối mới); chỉ lộ ở `S07_A` Shot 3 (Hà My vuốt phẳng góc dưới tờ đơn) và `S07_C` Shot 5.
* Dòng thừa kế thống nhất nằm cuối tờ đơn ly hôn (trước: lúc "trang cuối hợp đồng", lúc phụ lục) — `S07_A` Shot 3, `S07_C` Shot 5 + nhãn mermaid `S07_C`.
* Đoạn quay vô lý: điện thoại kẹp trên tập tài liệu của Hà My không thể quay thấy Hà My "còn đứng ở cửa" → khung hình đứng yên cách bàn ba bước chân, không ai chạm An (`S02_A` Shot 3, `S03_A` Shot 2).
* Đạo cụ theo đường: `S03_A` Shot 1 bỏ "tháo điện thoại khỏi kẹp" (đường 1A đã cầm sẵn); `S05_A` Shot 1 "cầm hợp đồng lên" (đường 1B/2B hợp đồng đã trên bàn); `S06` bối cảnh: hợp đồng + tờ đơn được gom lại vào kẹp (để `S07_B`/`S07_C`/`S07_A` lấy từ kẹp đúng trên mọi đường).
* `S06` Shot 5–6: câu của An "hỏi chị ấy trong kẹp còn tờ gì" sai ở đường 1B (Minh Triết đã thấy tờ đơn) → hỏi "xé hay để lại"; Minh Triết khựng vì ngày đáo hạn chỉ hai vợ chồng biết (manh mối thứ ba, có trên mọi đường).
* `S05_A` Shot 5: "Chị… là cổ đông?" mâu thuẫn với twist (An đã biết hợp đồng) → ghi rõ An làm bộ, mắt không chút ngạc nhiên.
* `S02_B` Shot 4: thêm Minh Triết nhận ra chữ ký của mình (khớp nhãn mermaid).
* Cao trào/kết: `S07_B` Shot 6 thêm đồng hồ 23:52 và câu chốt "Mai à? Chị bỏ lại nó trước nửa đêm rồi." (Hà My bỏ lại kẹp = để lại tờ đơn đúng đêm đáo hạn, cái giá của 4B rõ hơn); `S08_A` Shot 2 thêm đồng nghiệp nhìn Hà My như người lạ (cái giá của 4A thấy được); `S07_A` lệnh sa thải có nguồn (Minh Triết vừa in).
* Gợi ý chơi lại ở kết 3: thay "chọn 4A hoặc 4B" (4A có thể đang khóa) bằng "nhặt đủ hai cờ rồi chọn 4A".

**Hoàn thiện lần cuối:**

* **Gộp 4 kết → 3 (bảng id):** `END_CHINH_THAT` ← 4A (giữ) · `END_NGUOC_TONG_TAI` ← 4B (giữ) · `END_TO_DON_KY_SAN` ← 4C (giữ) · `END_CHUA_TAN_CA` (4D, `S07_D`) → **bỏ, gộp vào `END_TO_DON_KY_SAN`**. Lý do: 4D là kết mở yếu nhất (không ai mất gì ngay đêm nay, trùng ý "An ở lại chờ" với 4B). Nội dung tốt nhất của nó (An đếm ngày đáo hạn) chuyển vào `S07_C` Shot 5 (ghi chú "Đáo hạn: 00:00 — còn 0 ngày") và dòng VO kết 3. Đã xóa `S07_D`, cạnh 4D, nút `E_D`; LỰA CHỌN 4 còn 4A/4B/4C.
* **LỰA CHỌN 3 hết trang trí:** 3B cũ ("không đáp, nhìn Minh Triết", không cờ) → "Phát đoạn quay sát mặt An, để Minh Triết lên tiếng" (đặt cờ ĐÃ CÓ ĐOẠN QUAY); `S05_B` viết lại (Shot 1 chiếu đoạn quay, Shot 2 An liếc kẹp tài liệu = manh mối mới, Shot 3 thoại mới của Hà My; giữ thoại Minh Triết và nhịp lau tay). Nay 3A/3B đối xứng (giấy tờ / đoạn quay): đường 1A-2A cần 3A, đường 1B-2B cần 3B mới mở 4A; True từ 5 lên 6 đường, đường 1B-2B hết bị khóa True vĩnh viễn. Cập nhật nhãn mermaid, gợi ý khóa 4A, bảng cờ, bảng tổ hợp.
* **Cái giá của True nặng hơn:** `S08_A` viết lại — Shot 2: chính nhóm chat chung An định bôi nhọ cô dậy sóng ("Cả năm nay chị nghe hết tụi em nói gì à?"), một cái tên quen rời nhóm; Shot 3: An ra về buông câu "Từ mai chẳng ai dám ngồi ăn trưa với chị nữa."; Shot 4 và Shot 8: bàn làm việc của Hà My ngoài vách kính, thẻ nhân viên còn treo, ngọn đèn cuối tắt. *Cái giá* của 4A ở `S06` và VO kết True viết lại theo đó ("…không bao giờ còn được làm người bình thường nữa").
* **`S08_A` ký lệnh giữa hành lang:** bối cảnh tách rõ Shot 1–2 tại bàn Chủ tịch, Shot 3–8 ở cửa văn phòng ra sảnh thang máy; nhãn mermaid `S08_A` thành "A-B". Sửa luôn lỗi liên tục cũ: Shot 2 cũ cho "đồng nghiệp tăng ca ngoài vách kính ngẩng lên" trong khi `S04` đã ghi khu làm việc vắng → chuyển cái giá vào nhóm chat.
* **Cơ chế twist:** `S07_A` Shot 2 — mắt An trong đoạn quay "nhìn thẳng vào ống kính, tức là vào kẹp tài liệu chiếc điện thoại đang kẹp" (giải thích vì sao đoạn quay bắt được ánh mắt nhắm vào kẹp, khớp `S01` Shot 3/5).
* **4B khác hẳn 4C:** *Cái giá* 4B ở `S06` đổi thành "kẹp tài liệu bỏ quên trên bàn, An ở lại một mình với nó" (không lộ cơ chế tờ đơn trước); mô tả kết 2 ghi rõ hai vợ chồng vẫn bên nhau, sáng mai là cuộc chiến giấy tờ — còn 4C là tự tay để lại, mất cả chồng lẫn 51%.
* Shot mới ngắn nhất 5s (`S08_A` Shot 7); không shot nào > 8s. Cảnh+kết 18 → 16.

**Bảng cờ:**

| Cờ | Đặt ở (cảnh cho thấy) | Đọc ở |
|---|---|---|
| `co_doan_quay` ĐÃ CÓ ĐOẠN QUAY | 1A (`S02_A` Shot 3), 2A (`S03_A` Shot 2), 3B (`S05_B` Shot 1) | 4A (và dùng lại ở `S07_A` Shot 2) |
| `hop_dong_ra_mat` HỢP ĐỒNG ĐÃ RA MẶT | 1B (`S02_B` Shot 3), 2B (`S03_B` Shot 1), 3A (`S05_A` Shot 2) | 4A (và dùng lại ở `S07_A` Shot 3) |

Bảng chân trị kết cục: (có đoạn quay, có hợp đồng) → 4A/4B/4C đều mở, True chỉ qua 4A · (chỉ đoạn quay) → 4B/4C · (chỉ hợp đồng) → 4B/4C · (không cờ) → không thể xảy ra (LỰA CHỌN 1 luôn đặt một cờ). Cờ chỉ xóa khi về `S01`.

**Phương án mở theo tổ hợp cờ (LỰA CHỌN 4):**

| Đoạn quay | Hợp đồng | Mở | Ví dụ đường |
|---|---|---|---|
| có | có | 4A, 4B, 4C | 1A-2B-*, 1B-2A-*, 1A-2A-3A, 1B-2B-3B |
| có | không | 4B, 4C | 1A-2A-3B |
| không | có | 4B, 4C | 1B-2B-3A |
| không | không | (không đạt được) | — |

**Thời lượng theo đường:** (cộng số giây từng shot) đường kết Bad/Bittersweet đi 7 cảnh: S01 37 + S02_x 32 + S03_x 33–34 + S04 33 + S05_x 33–41 + S06 39 + S07_B/C 39 ≈ 246–255s; đường True đi 8 cảnh (S07_A 43 + S08_A 52 thay cho S07_x) ≈ 302–311s. Ngắn nhất ≈ 246s, dài nhất ≈ 311s (bản gốc 100s). **Hậu kỳ:** 13 cảnh `### S..` + 3 kết `#### END_` = 16 (15–20).

**Đảm bảo khi hội tụ:** vào LỰA CHỌN 2 từ cả hai nhánh: cà phê đã bắn lên tay Hà My, Minh Triết đã chặn An, tờ đơn (nếu đã ra) còn nguyên. Vào `S04`: cửa kính đã khép, khu làm việc đã vắng (đúng cả khi nhân viên vừa tụ lại ở `S03_A`), An đã bị lật mặt hoặc bị tước ưu ái. Vào `S05_B`: điện thoại quay từ đầu `S01` trên mọi đường nên đoạn quay luôn có (đường 1A/2A: An đã xem, nay xem lại). Vào `S06`: An đã dừng việc đăng bài; câu "bà chủ thực sự" đúng trên mọi đường vì Minh Triết là người ký hợp đồng; An biết ngày đáo hạn và tờ đơn trên mọi đường dù chưa ai nói — đây là manh mối; hợp đồng và tờ đơn đã được gom lại vào kẹp (mọi đường). Vào `S07_*`: tờ đơn luôn còn nguyên, kẹp tài liệu nằm trên bàn.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 với người chơi đã có cả hai cờ (đi 1A-2B hoặc 1B-2A): chỉ khác cảnh `S05_A`/`S05_B` (giấy tờ hay đoạn quay dập lời dọa), không đổi kết. Nó quyết định 4A với đường 1A-2A (cần 3A) và 1B-2B (cần 3B).

**Giữ nguyên văn:** toàn bộ thoại gốc ("Chị Hà My, sao chị lại đẩy em?", "Đủ rồi. Cô đang làm gì vậy?" ở cả `S02_A` và `S02_B`, "Đây mới là bà chủ thực sự của tập đoàn này."), 6 nhãn lựa chọn gốc (1A, 1B, 2A, 2B; 3A/3B gốc nay là 4A/4B), đoạn Mở đầu, các dòng bối cảnh/ánh sáng và shot S01, S03 (nay `S06`), S04 (nay rải vào các cảnh kết). Sửa chữ có chủ đích: `S02_A`/`S02_B` Shot 1 tách "giật điện thoại hoặc xé tờ giấy" theo nhánh (`S02_B` thành "vồ lấy… như định xé" để gài manh mối); `S02_A` Shot 4 Minh Triết nhìn về An (đã xem đoạn quay), `S02_B` giữ "hướng về Hà My" (câu "Cô đang làm gì vậy?" hỏi vợ về tờ đơn); `S04` gốc tách "thu dọn đồ đạc/bị mời rời", "ký tên hoặc bước chân rời đi", "dịu dàng hoặc gấp gáp" theo từng kết; số giây shot gốc (25s/cảnh) đổi theo nhịp mới.

**Lỗ hổng bản 1:1 và cách sửa:**

* "Hợp đồng gia đình" không có trên hình, không nối với "bà chủ thực sự" → hợp đồng nằm trong kẹp tài liệu từ `S01` Shot 3, trang ký ở `S03_B`, điều khoản 51% ở `S05_A`, dòng thừa kế cuối tờ đơn (tên bị che ở `S01`/`S02_B`, lộ ở `S07_A`/`S07_C`); Mở đầu nêu đêm nay hợp đồng đáo hạn.
* "Tờ đơn ly hôn" (1B) xuất hiện không chuẩn bị → là phụ lục ký sẵn của hợp đồng gia đình, lộ mép ở `S01` Shot 3, đọc rõ ở `S02_B` Shot 3, trả lại ở `S07_B`, `S07_C`, `S08_A`.
* "Điện thoại đang quay" (1A) không có trong `S01` → điện thoại kẹp trên tập tài liệu, đang quay theo quy định bàn giao hồ sơ mật ngoài giờ (`S01` Shot 3); dùng lại ở `S03_A`, `S05_B` và `S07_A`.
* Minh Triết mặc vest nhưng cà phê đổ lên áo sơ mi trắng → sau giờ làm áo vest vắt trên lưng ghế (`S01` bối cảnh), anh khoác lại trước `S06`; khăn tay trong túi ngực áo vest dùng ở `S08_A`.
* `END_CHINH_THAT` "lau tay cho vợ" không có chi tiết → ly cà phê ở mép bàn (`S01` bối cảnh) bắn lên mu bàn tay Hà My ở `S02_A`/`S02_B` Shot 1, còn vệt ở `S05_B`/`S06`, được lau ở `S08_A` Shot 5.
* 2A nhắc "nhân viên" nhưng không ai trên hình → nhân viên tăng ca ngoài vách kính từ `S01`, tụ lại ở `S03_A`.
* 2A/2B không có đối ứng ở cảnh sau → mỗi phương án có cảnh riêng (`S03_A`, `S03_B`) và đặt cờ.
* Các lựa chọn 1 và 2 không đổi gì → nay rẽ cảnh và đặt cờ quyết định việc mở 4A và việc twist có lộ hay không.
* Tên kết "Chính Thất" vẫn là phục hồi dấu từ ID (`CHINH_THAT`), giữ như bản 1:1.

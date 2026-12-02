# KỊCH BẢN PHÂN NHÁNH — BẢN GIAO KÈO DƯỚI ÁNH ĐÈN CHÙM (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `ban_giao_keo_duoi_anh_den_chum.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Quý tộc châu Âu (bản gốc chưa ghi thành phố, tiền tệ) |
| Thể loại · cơ chế | Quý tộc châu Âu · Hôn nhân lợi ích · Twist người đứng sau. Elena làm hôn thê danh nghĩa của tử tước Adrian để cứu xưởng đồng hồ gia đình; đêm đính hôn lộ ra Adrian chủ động gánh món nợ để có cớ đưa cô vào phủ, vì chiếc hộp cơ khí gia truyền chỉ tay thợ nhà cô mở được. Cái giá: tin Adrian quá sớm hay giữ khoảng cách quá lâu |
| Chế độ trạng thái | `free` |
| Bối cảnh chính | A: Phòng tiệc lớn (đèn chùm pha lê, bàn tiệc dài, cửa đôi gỗ) · B: Phòng cơ khí kín cửa (bàn gỗ, đèn bàn đồng) · C: Ban công đá nhìn ra vườn đêm · D: Bậc thềm đá trước sảnh dinh thự (buổi sáng) |
| Nhân vật | `elena` Elena (hôn thê danh nghĩa, thợ chế tác; váy nhung xanh đậm/kem, vòng cổ mảnh) · `adrian` Adrian (tử tước trẻ, lạnh lùng; vest dạ tối màu, khuy măng sét kim loại) · `nu_khach_quy_toc` Nữ khách quý tộc (đầm lụa sáng màu, trang sức nổi bật; chỉ xuất hiện ở S01, S02_A, S02_B) |
| Đạo cụ neo xuyên truyện | Chiếc hộp cơ khí bằng đồng mờ cỡ hai bàn tay, khóa ba lớp (một hộp duy nhất từ S01 đến S07) |
| Cờ | `hieu_chiec_hop=true` (HIỂU CHIẾC HỘP): đặt ở 2B, đọc ở 3C và ở ô kiểm tra kết cục — gợi ý khóa: "Cô chưa nhìn thấy dấu thợ bên trong hộp" / "You haven't seen the maker's mark inside the box" · `giu_giay_xoa_no=true` (GIỮ GIẤY XÓA NỢ): đặt ở 3A, đọc ở ô kiểm tra kết cục |
| Cờ là gì? | HIỂU CHIẾC HỘP = Elena đã tự mở lớp thứ hai và nhận ra dấu thợ của ông nội mình khắc bên trong. GIỮ GIẤY XÓA NỢ = Elena đã cầm tờ xác nhận xóa nợ và chọn tin Adrian một lần |
| Kết cục | `END_LIEN_MINH_CHAN_THANH` (True, cần cả hai cờ + chọn 4A) · `END_BI_MAT_MO_CUA` (Bittersweet, chọn 4A khi chỉ có một cờ) · `END_HOP_DONG_LANH` (Bad, thêm mới: chọn 4B, hoặc chọn 4A khi không có cờ nào) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Tiệc đính hôn · khách mỉa mai món nợ · chiếc hộp trên bàn"] --> C1{"LỰA CHỌN 1: Đối phó thế nào?"}
    C1 -->|"1A · Nhờ Adrian đưa ra góc riêng"| S2A["S02_A · A: Góc cửa đôi · Adrian nói nhỏ"]
    C1 -->|"1B · Tự đáp trả trước khách mời"| S2B["S02_B · A: Elena sửa đồng hồ giữa phòng tiệc"]
    S2A --> S3["S03 · B: Phòng cơ khí · lớp hộp đầu hé mở"]
    S2B --> S3
    S3 --> C2{"LỰA CHỌN 2: Trong phòng cơ khí?"}
    C2 -->|"2A · Đòi Adrian nói rõ mục đích"| S4A["S04_A · B: Adrian kể về quỹ bị khóa"]
    C2 -->|"2B · Mở lớp hộp kế tiếp (đặt cờ HIỂU CHIẾC HỘP)"| S4B["S04_B · B: Dấu thợ của ông nội trong hộp"]
    S4A --> S5["S05 · C: Ban công · tờ xác nhận xóa nợ"]
    S4B --> S5
    S5 --> C3{"LỰA CHỌN 3: Trước tờ giấy xóa nợ?"}
    C3 -->|"3A · Nhận giấy, tin anh một lần (đặt cờ GIỮ GIẤY XÓA NỢ)"| S6A["S06_A · C: Elena nhận giấy · hai bên bắt tay"]
    C3 -->|"3B · Không nhận giấy, đặt điều kiện"| S6B["S06_B · C: Elena từ chối giấy · đặt điều kiện"]
    C3 -->|"3C · Đưa dấu thợ, đòi sự thật (cần cờ HIỂU CHIẾC HỘP: đi 2B)"| S6C["S06_C · C: Adrian thú nhận về quỹ ba năm"]
    S6A --> S7["S07 · D: Bậc thềm buổi sáng · hộp còn một lớp khóa"]
    S6B --> S7
    S6C --> S7
    S7 --> C4{"LỰA CHỌN 4: Chiếc hộp trên tay?"}
    C4 -->|"4A · Cùng Adrian xoay lớp cuối"| S8A["S08_A · D: Hai bàn tay cùng đặt lên lớp khóa cuối"]
    C4 -->|"4B · Trả hộp, giữ khoảng cách"| S8B["S08_B · D: Elena trả hộp · ký điều kiện bằng văn bản"]
    S8A --> CHK{"Kiểm tra: cờ nào đang có?"}
    S8B --> E3(["ENDING 3 · Hợp Đồng Lạnh"])
    CHK -->|"Cả 2B và 3A"| E1(["ENDING 1 · Liên Minh Chân Thành"])
    CHK -->|"Chỉ có một trong 2B hoặc 3A"| E2(["ENDING 2 · Bí Mật Mở Cửa"])
    CHK -->|"Không có cờ nào"| E3
```

---

### Tuyến nhân vật

Mở đầu / Tóm tắt: Để cứu xưởng chế tác đồng hồ/trang sức cổ của gia đình khỏi bị thâu tóm, Elena đồng ý làm hôn thê danh nghĩa cho Adrian — một tử tước trẻ nổi tiếng lạnh lùng và thờ ơ với mọi cuộc liên minh hôn nhân. Ai cũng nghĩ Adrian chỉ cần một cái tên sạch sẽ để xoa dịu hội đồng quý tộc, nhưng đêm dạ tiệc đính hôn lại hé lộ chính Elena mới nắm chìa khóa của khoản quỹ bảo chứng mà Adrian đã tìm suốt ba năm.

Twist cốt lõi: Adrian không hề ép Elena vì món nợ của xưởng — anh chủ động gánh khoản nợ đó để có lý do hợp pháp đưa Elena vào phủ, nhằm tiếp cận chiếc hộp cơ khí gia truyền mà chỉ bàn tay thợ của cô mới mở được. Bên trong hộp là chìa của quỹ bảo chứng hội thợ do ông nội Elena và ba thợ khác lập, bị hội đồng khóa từ ba năm trước bằng một món nợ giả.

Nhân vật & tạo hình: Elena (váy dạ hội nhung xanh đậm/kem, vòng cổ mảnh, ánh mắt điềm tĩnh nhưng kiên định), Adrian (vest dạ/tweed tối màu, khuy măng sét kim loại, thần thái trầm tĩnh đầy kiểm soát), Nữ khách quý tộc (đầm lụa sáng màu, trang sức nổi bật, tò mò pha mỉa mai).

### S01 · Phòng tiệc lớn của dinh thự — Đêm dạ tiệc đính hôn (35s)

**Bối cảnh & neo không gian:** Phòng tiệc cổ điển trần cao với đèn chùm pha lê sáng ấm, bàn tiệc dài có ly thủy tinh; chiếc hộp cơ khí bằng đồng mờ cỡ hai bàn tay đặt cạnh rìa bàn; cửa đôi gỗ lớn dẫn ra hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn chùm vàng ấm hòa với nến tường; tông xanh đậm – vàng ấm – kem ngà, trang trọng nhưng ngầm chứa toan tính.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng tiệc đông khách; Adrian đứng cạnh Elena giữa ánh đèn, ánh mắt quét qua đám đông rồi dừng lại ở rìa bàn tiệc, nơi đặt chiếc hộp.

**Shot 2 (8s · Trung cảnh):** Nữ khách quý tộc bước tới mỉa mai nguồn gốc của Elena và món nợ của xưởng gia đình; Adrian bước lên chắn nửa bước, giọng điềm đạm chặn đứng lời châm chọc.

**Shot 3 (7s · Cận cảnh):** Ngón tay Elena khẽ chạm vào chốt khóa chiếc hộp; cô nhận ra Adrian không nhìn đám đông mà nhìn đúng bàn tay cô.

**Shot 4 (8s · Cận mặt & thoại):**

**NỮ KHÁCH:** "Một cuộc hôn nhân chỉ vì cứu một xưởng nhỏ sao?"

**ELENA:** "Ít nhất, nó có giá trị hơn những lời đồn."

**[LỰA CHỌN 1: Đối phó thế nào?]**
* **1A** · Nhờ Adrian đưa mình rời khỏi đám đông để nói chuyện riêng → `S02_A`
* **1B** · Giữ bình tĩnh, tự mình đáp trả sắc sảo trước mặt khách mời → `S02_B`

### S02_A · Góc cửa đôi — Hành lang cạnh phòng tiệc (30s)

**Bối cảnh & neo không gian:** Khúc rẽ sau cửa đôi gỗ, tiếng nhạc tiệc vọng lại mờ; Adrian một tay cầm chiếc hộp đồng đã nhấc khỏi bàn tiệc.

**Ánh sáng & màu sắc:** Hành lang tối hơn phòng tiệc, vệt vàng từ khe cửa kẻ ngang mặt hai người.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Adrian dẫn Elena khỏi đám đông; nữ khách nhìn theo, đôi môi cong lên đầy dò xét.

**Shot 2 (10s · Cận cảnh):** Adrian hạ giọng; Elena quan sát bàn tay anh ôm hộp quá cẩn trọng cho một món quà tiệc.

**Shot 3 (12s · Cận mặt & thoại):**

**ADRIAN:** "Cô không cần chứng minh gì với họ. Nhưng có thứ tôi cần cô xem trước khi đêm nay kết thúc."

**ELENA:** "Anh đưa tôi ra đây chỉ để nói điều đó?"

**ADRIAN:** "Không. Đi theo tôi, phòng cánh đông."

### S02_B · Lời đáp giữa phòng tiệc — Phòng tiệc lớn (35s)

**Bối cảnh & neo không gian:** Giữa phòng tiệc, vòng tròn khách mời khép lại quanh Elena; nữ khách đeo một chiếc đồng hồ quả quýt đã chết máy.

**Ánh sáng & màu sắc:** Đèn chùm rọi thẳng xuống chiếc đồng hồ trong tay Elena, cả phòng im phăng phắc.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Elena không lùi; cô nói về ba đời thợ của xưởng. Nữ khách mỉm cười, thách cô sửa chiếc đồng hồ quả quýt đang chết máy của mình ngay tại chỗ.

**Shot 2 (12s · Cận cảnh):** Elena tháo móc khóa mảnh của vòng cổ, dùng đầu nhọn nâng cò máy; bánh răng nhỏ khẽ chuyển động, kim giây chạy lại.

**Shot 3 (15s · Trung cảnh & thoại):**

**NỮ KHÁCH:** "...Tay nghề thật."

**ELENA:** "Xưởng nhà tôi sửa đồng hồ cho cả vùng này ba đời rồi."

**ADRIAN:** "Tôi cần đúng đôi tay đó. Đi với tôi."

Elena cài lại móc vòng cổ; Adrian cầm chiếc hộp từ bàn tiệc, dẫn cô qua cửa đôi.

### S03 · Căn phòng cơ khí kín cửa — Cánh đông dinh thự (30s)

**Bối cảnh & neo không gian:** Phòng làm việc riêng với bàn gỗ lớn, đèn bàn đồng ánh vàng, bánh răng/đồng hồ trên bàn, cửa gỗ đóng kín phía sau; chiếc hộp đồng đặt giữa bàn.

**Ánh sáng & màu sắc:** Đèn bàn đồng rọi tập trung xuống mặt bàn gỗ, phần còn lại chìm trong sắc nâu tối trầm ấm.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Adrian chốt cửa, bước tới bàn gỗ, đặt chiếc hộp trước mặt Elena.

**Shot 2 (9s · Cận cảnh):** Bàn tay Elena xoay núm khóa; tiếng lách cách nhỏ vang lên khi lớp vỏ đầu tiên hé mở.

**Shot 3 (14s · Cận mặt & thoại):**

**ELENA:** "Anh biết chiếc hộp này từ bao giờ?"

**ADRIAN:** "Từ trước khi món nợ của xưởng cô được nhắc tới."

**[LỰA CHỌN 2: Trong phòng cơ khí?]**
* **2A** · Dừng tay, yêu cầu Adrian nói rõ mục đích thật sự phía sau chiếc hộp → `S04_A`
* **2B** · Mở tiếp lớp cơ khí thứ hai để xem bên trong giấu gì (đặt cờ HIỂU CHIẾC HỘP) → `S04_B`

### S04_A · Lời kể của Adrian — Căn phòng cơ khí (30s)

**Bối cảnh & neo không gian:** Như S03; Elena rút tay khỏi hộp, khoanh tay tựa mép bàn đối diện Adrian.

**Ánh sáng & màu sắc:** Đèn bàn nghiêng một nửa gương mặt Adrian vào bóng tối.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Adrian im lặng một nhịp rồi nói về hội thợ bị khóa quỹ bảo chứng ba năm trước.

**Shot 2 (8s · Cận cảnh):** Elena nhìn chiếc hộp; lớp thứ hai vẫn đóng kín dưới ngón tay cô.

**Shot 3 (14s · Cận mặt & thoại):**

**ADRIAN:** "Ba năm trước hội đồng khóa quỹ của hội thợ. Chìa nằm trong hộp này, và chỉ tay một thợ nhà cô mở được."

**ELENA:** "Vậy tôi chỉ là chiếc chìa khóa biết đi."

**ADRIAN:** "Đó là lý do đầu tiên. Phần còn lại, mời cô ra ban công."

### S04_B · Lớp hộp thứ hai — Căn phòng cơ khí (35s)

**Bối cảnh & neo không gian:** Như S03; hộp mở sang lớp thứ hai, lộ một khoang đồng có tấm khắc nhỏ và một ổ khóa tròn chưa mở.

**Ánh sáng & màu sắc:** Đèn bàn hắt ánh vàng lên tấm đồng, bóng bánh răng quét qua mặt Elena.

**Shot & góc quay:**

**Shot 1 (9s · Cận cảnh):** Elena xoay đúng thứ tự ba bánh răng; lớp thứ hai bật mở với tiếng lách cách trầm hơn.

**Shot 2 (10s · Cận vật thể):** Tấm khắc trong khoang là dấu thợ ba nan bánh răng cùng hai chữ cái đầu tên ông nội Elena.

**Shot 3 (16s · Cận mặt & thoại):**

**ELENA:** "Dấu của ông nội tôi... Anh đã thấy nó từ trước?"

**ADRIAN:** "Ba năm tôi đi tìm người biết đọc dấu này. Hộp giữ chìa quỹ bảo chứng của hội thợ, bị hội đồng khóa từ ba năm trước. Lớp cuối không mở được bằng sức, chỉ mở được bằng tay thợ."

Adrian khép nắp lớp hai lại. "Phần còn lại, mời cô ra ban công."

### S05 · Ban công đá — Nhìn ra khu vườn đêm (30s)

**Bối cảnh & neo không gian:** Ban công đá kiểu châu Âu, lan can chạm khắc nhìn xuống khu vườn tối có đèn dẫn lối; khung cửa kính lớn mở phía sau.

**Ánh sáng & màu sắc:** Ánh vàng ấm từ cửa phòng hắt ra lan can hòa với ánh xanh xám của đêm vườn.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Elena bước ra ban công hít thở; Adrian đi theo, chiếc hộp kẹp dưới tay, giữ khoảng cách chừng mực.

**Shot 2 (9s · Cận vật thể):** Adrian lấy từ áo một tờ giấy gấp: bản xác nhận xóa nợ của xưởng, ngày ký sớm hơn cả lễ đính hôn.

**Shot 3 (14s · Cận mặt & thoại):**

**ADRIAN:** "Tôi không mua xưởng của cô. Tôi chỉ cần một lý do để giữ cô ở lại."

Elena nhìn anh lặng đi một nhịp.

**[LỰA CHỌN 3: Trước tờ giấy xóa nợ?]**
* **3A** · Nhận tờ giấy xóa nợ và tin lời anh một lần (đặt cờ GIỮ GIẤY XÓA NỢ) → `S06_A`
* **3B** · Không nhận giấy, giữ khoảng cách và đặt điều kiện rõ ràng → `S06_B`
* **3C** · Đưa ra dấu thợ của ông nội, đòi nghe sự thật về quỹ ba năm (cần cờ HIỂU CHIẾC HỘP: đi 2B) → `S06_C` · *locked: "Cô chưa nhìn thấy dấu thợ bên trong hộp."*

### S06_A · Tờ giấy đổi chủ — Ban công đá (30s)

**Bối cảnh & neo không gian:** Như S05; tờ xác nhận xóa nợ nằm gọn trong tay Elena.

**Ánh sáng & màu sắc:** Đèn ban công rọi lên mặt giấy, lấp lánh mép đồng của lan can.

**Shot & góc quay:**

**Shot 1 (9s · Cận vật thể):** Elena đọc kỹ từng điều khoản, ngón cái dừng ở chữ ký Adrian.

**Shot 2 (9s · Trung cảnh):** Cô gấp giấy, cất vào tay áo; vai Adrian khẽ hạ xuống.

**Shot 3 (12s · Cận mặt & thoại):**

**ELENA:** "Anh không đòi gì cho tờ giấy này?"

**ADRIAN:** "Chỉ một việc. Mở chiếc hộp đến lớp cuối cùng, nếu cô muốn."

### S06_B · Điều kiện của Elena — Ban công đá (30s)

**Bối cảnh & neo không gian:** Như S05; tờ giấy vẫn trên tay Adrian, Elena lùi một bước ra xa lan can.

**Ánh sáng & màu sắc:** Ánh xanh xám của vườn đêm áp lên nửa mặt Elena.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Elena đẩy nhẹ tờ giấy trở lại tay anh.

**Shot 2 (9s · Cận cảnh):** Adrian nhìn tờ giấy, rồi nhìn cô, không giấu vẻ bất ngờ.

**Shot 3 (12s · Cận mặt & thoại):**

**ELENA:** "Tôi chưa đọc được sự thật, thì tôi chưa nhận được thứ này. Lớp nào của chiếc hộp tôi mở, anh không được giấu tôi lớp nào."

**ADRIAN:** "Được."

### S06_C · Sự thật về quỹ — Ban công đá (35s)

**Bối cảnh & neo không gian:** Như S05; Elena đứng đối diện Adrian bên lan can đá, tờ xác nhận xóa nợ vẫn nằm trong tay anh.

**Ánh sáng & màu sắc:** Ánh đèn ban công hắt một vệt vàng giữa hai người, phần còn lại xanh xám.

**Shot & góc quay:**

**Shot 1 (9s · Cận vật thể):** Elena vẽ lại dấu thợ trên mặt đá bằng ngón tay; Adrian siết chặt tờ giấy xóa nợ trong tay.

**Shot 2 (10s · Trung cảnh):** Adrian thú nhận: quỹ của ông cô và ba thợ khác bị khóa bằng món nợ giả; anh gánh nợ của xưởng để chứng minh nợ đó chưa từng tồn tại.

**Shot 3 (16s · Cận mặt & thoại):**

**ELENA:** "Vậy tờ giấy kia chỉ là một nửa câu trả lời."

**ADRIAN:** "Nửa còn lại nằm trong lớp cuối của chiếc hộp. Tôi đặt tờ giấy lên lan can, cô nhận hay không là quyền của cô."

Tờ giấy nằm yên trên đá; Elena chưa chạm vào.

### S07 · Nắng sớm trên bậc thềm — Buổi sáng hôm sau (30s)

**Bối cảnh & neo không gian:** Bậc thềm đá trước sảnh lớn nhìn ra con đường lát sỏi và khu vườn buổi sớm; chiếc hộp đồng nằm trong tay Adrian, lớp cuối vẫn khóa.

**Ánh sáng & màu sắc:** Nắng sớm vàng nhạt trong trẻo xóa đi sắc trầm nặng của đêm dạ tiệc.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Sau một đêm gần như không ngủ, nắng ban mai rọi bậc thềm; Elena và Adrian cùng bước ra từ sảnh lớn.

**Shot 2 (9s · Trung cảnh):** Hai người dừng lại bên bậc thềm; Adrian đặt chiếc hộp vào tay Elena, anh không nói gì thêm.

**Shot 3 (13s · Cận mặt):** Elena nhìn chiếc hộp rồi nhìn Adrian; cô đã tới lúc phải quyết định.

**[LỰA CHỌN 4: Chiếc hộp trên tay?]**
* **4A** · Đưa tay cho Adrian, cùng xoay lớp cuối của chiếc hộp ngay trên bậc thềm → `S08_A` → ô kiểm tra cờ (đọc 2B và 3A)
* **4B** · Giữ khoảng cách, trả lại hộp và rời dinh thự với điều kiện viết ra giấy → `S08_B` → `END_HOP_DONG_LANH`

### S08_A · Lớp khóa cuối — Bậc thềm đá (30s)

**Bối cảnh & neo không gian:** Bậc thềm đá buổi sáng; chiếc hộp đồng nằm giữa hai bàn tay, lớp thứ ba (lớp cuối) lộ ra một vòng quay chưa động đến.

**Ánh sáng & màu sắc:** Nắng sớm rọi nghiêng lên mặt đồng, vệt sáng chạy theo ngón tay xoay.

**Shot & góc quay:**

**Shot 1 (9s · Cận vật thể):** Bàn tay Adrian đỡ đáy hộp. Elena lướt qua lớp thứ hai (đã mở: tấm khắc dấu thợ quen thuộc; chưa mở: cô chỉ kịp xoay vội cho nó bật ra, không nhìn kỹ) rồi đặt tay lên vòng quay cuối.

**Shot 2 (9s · Cận cảnh):** Elena nhắm mắt nửa giây, xoay một nấc; tiếng lách cách rất khẽ.

**Shot 3 (12s · Cận mặt & thoại):**

**ADRIAN:** "Dù bên trong có gì, tôi sẽ không rút lại lời đã nói ở ban công."

**ELENA:** "Đừng hứa. Hãy nhìn."

Vòng quay dừng ở nấc cuối; khung hình giữ trên chiếc hộp một nhịp rồi cắt.

### S08_B · Trả hộp — Bậc thềm đá (30s)

**Bối cảnh & neo không gian:** Bậc thềm đá buổi sáng, con đường lát sỏi phía trước; chiếc hộp đồng chuyển từ tay Elena sang tay Adrian.

**Ánh sáng & màu sắc:** Nắng sớm trong nhưng bóng hai người tách xa nhau trên bậc đá.

**Shot & góc quay:**

**Shot 1 (9s · Cận vật thể):** Elena đặt chiếc hộp vào hai tay Adrian; ngón tay cô không chạm vào anh.

**Shot 2 (9s · Cận cảnh):** Cô viết vài dòng điều kiện lên tờ giấy mỏng, ký tên rồi gấp lại.

**Shot 3 (12s · Cận mặt & thoại):**

**ELENA:** "Hôn ước vẫn còn, Adrian. Nhưng chiếc hộp là của anh cho tới khi tôi tin anh."

**ADRIAN:** "Tôi hiểu."

Elena bước xuống bậc thềm, không ngoái lại.

### CÁC KẾT CỤC

#### END_LIEN_MINH_CHAN_THANH · ENDING 1 – Liên Minh Chân Thành *(True)*

Cách đạt: chọn 4A khi đã có cả HIỂU CHIẾC HỘP (đi 2B) và GIỮ GIẤY XÓA NỢ (đi 3A). Elena biết cách đọc dấu thợ, đã tin Adrian một lần; lớp cuối xoay mở, bên trong là chìa quỹ bảo chứng. Cô nói: "Tôi là thợ, không phải chìa khóa." Cuộc hôn nhân danh nghĩa chuyển sang sự thấu hiểu và đồng hành thật sự. · Chơi lại: từ `S03` (chọn 2B) rồi chọn 3A ở `S05`.

#### END_BI_MAT_MO_CUA · ENDING 2 – Bí Mật Mở Cửa *(Bittersweet)*

Cách đạt: chọn 4A khi chỉ có một trong hai cờ. Lớp cuối xoay mở nhờ tay Elena, bí mật của chiếc hộp kéo cả hai vào một hành trình lớn hơn — nhưng còn một nửa sự thật chưa được nói ra giữa họ. · Chơi lại: từ `S03` chọn 2B rồi 3A ở `S05` để có đủ cả hai cờ.

#### END_HOP_DONG_LANH · ENDING 3 – Hợp Đồng Lạnh *(Bad, thêm mới)*

Cách đạt: chọn 4B ở `S07` (qua `S08_B`), hoặc chọn 4A (qua `S08_A`) khi không có cờ nào. Lớp cuối của hộp vẫn khóa (không nhúc nhích, hoặc cô trả lại nó chưa mở); hôn ước chỉ còn là chữ trên giấy, hai người đứng cạnh nhau như hai bên ký hợp đồng. · Chơi lại: từ `S03`, chọn 2B, rồi 3A ở `S05` và 4A ở `S07`.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Thêm cờ `hieu_chiec_hop` (đặt 2B, đọc 3C và ô kiểm tra) và `giu_giay_xoa_no` (đặt 3A, đọc ô kiểm tra); bản gốc không có cờ.
* Tách 1A/1B thành `S02_A` (nói riêng sau cửa đôi) và `S02_B` (Elena sửa đồng hồ của nữ khách giữa phòng tiệc), gom lại ở `S03` với phần mở đầu không phụ thuộc tuyến. Tách 2A/2B thành `S04_A` / `S04_B`; tách 3A/3B/3C thành `S06_A` / `S06_B` / `S06_C`.
* Thêm lựa chọn 3C (cần 2B) và lựa chọn thứ tư ở `S07` (4A/4B); đây là lựa chọn cuối, đọc cờ qua ô kiểm tra. Thêm hai cảnh dẫn vào kết: `S08_A` (cùng xoay lớp khóa cuối, rồi ô kiểm tra chọn kết 1/2/3) và `S08_B` (Elena trả hộp, ký điều kiện, dẫn tới kết 3).
* Sửa mâu thuẫn hộp nhỏ/lớn: một chiếc hộp đồng cỡ hai bàn tay, mang theo từ `S01` đến `S08`.
* Trả chi tiết gài: "khoản quỹ ba năm" (lộ ở `S04_A` / `S06_C`), nội dung hộp (dấu thợ ông nội, chìa quỹ), "bí mật còn lại" (lớp cuối của hộp, mở ở kết 1/2).
* `S03` ban công cũ chuyển thành `S05`; tờ xác nhận xóa nợ xuất hiện trước khi được dùng (S05) thay vì "tự nhận ra".
* Thêm kết `END_HOP_DONG_LANH` (Bad) và gán điều kiện/loại cho hai kết gốc; kết gốc giữ nguyên ID, tên và nghĩa.
* Bỏ khối "Prompt AI" (Mức 1 không có prompt).

**Thời lượng ước tính (cảnh + kết cục 20–25s; tính bằng script từ đường đi hợp lệ):**
* Ngắn nhất ≈ 265s (đường 1A → 2A → 3B → 4B, qua `S02_A`, `S04_A`, `S06_B`, `S08_B`, kết 20s).
* Trung vị ≈ 275s.
* Dài nhất ≈ 285s (qua `S02_B`, `S04_B`, `S06_C`, `S08_A`, kết True 25s).

**Lựa chọn yếu nhất:** 1A/1B — hai nhánh khác cảnh nhưng cùng dẫn vào `S03` và không đặt cờ; chủ yếu đổi giọng điệu và cách Adrian nhìn Elena.

**Lệch chuẩn khác:**
* 4B luôn ra kết Bad dù có đủ cờ (ý đồ: chọn giữ khoảng cách sau khi biết hết sự thật vẫn là hợp đồng lạnh).
* Bốn bối cảnh chính A–D, mỗi cảnh một địa điểm riêng (giữ từ bản gốc).

**Sửa logic (vòng kiểm tra):**
* `S04_B`: thêm lời Adrian nói rõ hộp giữ chìa quỹ bảo chứng (tuyến 2B không nghe `S04_A`, nhưng kết 1 nhắc "chìa quỹ") và câu mời ra ban công để `S05` nối được.
* `S05`: Adrian mang hộp theo ra ban công (trước đó hộp biến mất giữa `S03` và `S07`).
* `S06_A`: "mở nốt lớp cuối" → "mở chiếc hộp đến lớp cuối" (tuyến 2A chưa mở lớp hai).
* `S07`: sửa mâu thuẫn hộp "trên tay Elena" vs Adrian đặt hộp vào tay cô; thêm cầu nối "sau một đêm không ngủ" từ ban công đêm sang buổi sáng.
* `S08_A`: thêm dòng lớp hai trung tính theo cờ 2B (tuyến 2A không có lớp hai đã mở, cờ vẫn giữ nghĩa).
* `S02_B`: Elena cài lại móc vòng cổ sau khi dùng làm dụng cụ sửa đồng hồ.
* Thẻ tập: nữ khách cũng xuất hiện ở `S02_A`. Sửa gợi ý chơi lại của kết 2, kết 3 (cũ chỉ sai đường).

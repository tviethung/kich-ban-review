# KỊCH BẢN PHÂN NHÁNH — CHIẾC TRÂM GÃY BÊN KHUNG CỬA TUYẾT

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Chiếc Trâm Gãy Bên Khung Cửa Tuyết.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Lựa chọn đánh số lại theo toàn truyện (LỰA CHỌN 1–3); tên kết cục lấy từ ID `END_*` của bản gốc.

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · bối cảnh cổ trang, phủ Trấn Nam Vương, tên nhân vật Hán-Việt |
| Thể loại · cơ chế | Cổ trang – Tình cảm giằng xé – Yêu hận đan xen & twist bảo vệ ngầm · Mở đầu / Tóm tắt: Vì gia tộc bị vu oan thông đồng với nghịch đảng, Vãn Tịch buộc phải gả vào phủ Trấn Nam Vương — người từng tự tay hạ lệnh bắt cha cô năm xưa. Đêm tuyết rơi ở thư phòng phủ vương, Vãn Tịch tìm cách trộm mật thư minh oan cho gia tộc thì chạm trán Cố Diễn — vị vương gia lạnh lùng vốn được cho là kẻ thù không đội trời chung. · Twist cốt lõi: Chính Cố Diễn là người đã âm thầm giữ lại bản mật thư gốc suốt ba năm qua và cố tình sắp xếp cuộc hôn nhân này để giữ Vãn Tịch trong tầm mắt bảo vệ, vì năm xưa người ra lệnh sát hại gia tộc Vãn Tịch thực chất là phe triều thần muốn đổ vạ lên đầu Cố Diễn. |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Thư phòng phủ Trấn Nam Vương, đêm tuyết (S01–S02) · B: Hiên hành lang phủ vương nhìn ra sân tuyết, rạng sáng → nắng sớm (S03–S04) |
| Nhân vật | `van_tich` Vãn Tịch · `co_dien` Cố Diễn · Thị nữ/Hộ vệ (bản gốc có liệt kê ở phần tạo hình nhưng không có trong cảnh nào) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_HAN_HOA_TRONG_TUYET` (bản gốc chưa ghi loại / điều kiện) · `END_KIEP_NAY_KHONG_ROI` (bản gốc chưa ghi loại / điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Thư phòng đêm tuyết · Vãn Tịch lật tìm mật thư · Cố Diễn bước vào · nửa chiếc trâm ngọc chạm nghiên mực"] --> C1{"LỰA CHỌN 1: Đối mặt Cố Diễn?"}
    C1 -->|"1A · Giấu chặt mật thư, thách thức Cố Diễn"| S2
    C1 -->|"1B · Đặt mật thư lên bàn, chất vấn Cố Diễn"| S2
    C1 -->|"1C · Lùi sát giá sách, tìm đường thoát"| S2
    S2["S02 · A: Cố Diễn chặn trước bàn thư án · chạm tay Vãn Tịch · vết xước trên cổ tay"] --> C2{"LỰA CHỌN 2: Đáp lại thế nào?"}
    C2 -->|"2A · Hất tay Cố Diễn, đòi lại mật thư"| S3
    C2 -->|"2B · Im lặng nhìn sâu vào mắt anh"| S3
    C2 -->|"2C · Hỏi: sao giữ mật thư suốt ba năm?"| S3
    S3["S03 · B: Hiên hành lang rạng sáng · mật thư gốc có dấu ấn kẻ vu oan · hai nửa trâm khớp nhau"] --> C3{"LỰA CHỌN 3: Sau sự thật?"}
    C3 -->|"3A · Nhận nửa trâm, thừa nhận lòng đã lay động"| S4
    C3 -->|"3B · Cùng Cố Diễn lập kế vạch mặt kẻ vu oan"| S4
    C3 -->|"3C · Rơi nước mắt hối hận, giữ khoảng lặng"| S4
    S4["S04 · B: Nắng sớm trên sân tuyết · Cố Diễn khoác áo ấm cho Vãn Tịch"] --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"Chưa ghi: kết 1"| E_A(["ENDING 1 · Hận Hóa Trong Tuyết"])
    K -->|"Chưa ghi: kết 2"| E_B(["ENDING 2 · Kiếp Này Không Rời"])
    style K fill:#9e9e9e,color:#fff
```

### Tuyến nhân vật
* **Vãn Tịch:** cổ phục lụa xanh ngọc/trắng ngà viền bạc, trâm ngọc gãy một nửa, ánh mắt vừa phòng bị vừa chất chứa nỗi đau.
* **Cố Diễn:** cổ phục đen trầm thêu chỉ bạc, áo choàng lông tối màu, khí chất lạnh lùng nhưng ánh nhìn luôn chùng xuống khi chạm vào Vãn Tịch.
* **Thị nữ/Hộ vệ:** xuất hiện tạo nhịp căng thẳng.

**Prompt AI (Kịch bản 35) · Anchor:** Ancient East Asian noble estate study and snow-covered timber corridor from snowy midnight to dawn sunlight, dark wood desk with inkstone and secret letter, glowing brass oil lamp, carved lattice window overlooking falling snow, red-pillar corridor with lanterns, warm amber oil light against cool snowy blue-grey and soft morning gold, jade-deep black-warm gold palette, emotional historical romance FMV style, consistent characters: poignant woman in pale jade-and-white silk ancient robe with silver trim and half jade hairpin, brooding noble lord in dark robe with silver embroidery and dark fur cloak.

---

### S01 · Thư phòng phủ Trấn Nam Vương — Đêm tuyết rơi (25s)
**Bối cảnh & neo không gian:** Thư phòng cổ gỗ tối màu có giá sách cao, bàn thư án đặt nghiên mực, đèn dầu đồng sáng dịu, cửa sổ gỗ chạm khắc nhìn ra tuyết rơi và cửa gỗ lớn phía sau.

**Ánh sáng & màu sắc:** Ánh đèn dầu vàng ấm hắt nhẹ lên mặt gỗ hòa với sắc xanh bạc lạnh lẽo của tuyết đêm ngoài cửa sổ; tông xanh ngọc – đen trầm – vàng dầu tạo cảm giác vừa sâu lắng vừa nghẹt thở.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Thư phòng yên tĩnh trong đêm tuyết; Vãn Tịch đứng bên bàn thư án lật tìm mật thư dưới ánh đèn dầu.

Shot 2 (7s · Trung cảnh): Cửa gỗ phía sau khẽ mở; Cố Diễn bước vào rũ nhẹ tuyết trên áo choàng, ánh mắt khóa chặt vào Vãn Tịch.

Shot 3 (6s · Cận cảnh): Nửa chiếc trâm ngọc trên tay Vãn Tịch khẽ chạm vào cạnh nghiên mực khi cô giật mình quay lại.

Shot 4 (6s · Cận mặt & thoại):

**Cố Diễn:** "Nàng tìm thứ này để giết ta, hay để tự đẩy mình vào chỗ chết?"

**Vãn Tịch:** "Nếu vương gia đã biết ta tới đây, chi bằng hạ lệnh luôn đi — đỡ phải diễn cảnh phu thê giả tạo."

**[LỰA CHỌN 1: Đối mặt Cố Diễn?]**
* **1A** · Giấu chặt mật thư sau lưng, giữ thế cứng rắn thách thức Cố Diễn → `S02`
* **1B** · Đặt thẳng mật thư lên bàn, chất vấn Cố Diễn về cái chết của cha mình → `S02`
* **1C** · Lùi sát vào giá sách, tìm đường thoát khi Cố Diễn bước tới gần → `S02`

**Prompt AI · S01:** Wide shot of dark wood study at snowy midnight as woman searches desk by oil lamp, medium shot of lord entering brushing snow off cloak with intense gaze, close-up of half jade hairpin touching inkstone as she turns.

### S02 · Khoảng cách bị thu hẹp bên bàn thư án — Vẫn tại thư phòng (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn thư án gỗ tối, giá sách, đèn dầu đồng và cửa sổ tuyết đêm bên cạnh.

**Ánh sáng & màu sắc:** Ánh đèn dầu chiếu rõ sự giằng xé cảm xúc trên gương mặt hai người khi khoảng cách thu hẹp, bóng đổ đậm trên tường gỗ.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Cố Diễn bước tới chặn ngang trước bàn thư án, bàn tay đưa ra lấy lại tờ mật thư nhưng khựng lại khi chạm vào tay Vãn Tịch.

Shot 2 (6s · Cận cảnh): Ngón tay Cố Diễn khẽ lướt qua vết xước nhỏ trên cổ tay Vãn Tịch; ánh mắt lạnh lùng của anh thoáng mềm đi một nhịp.

Shot 3 (6s · Trung cảnh): Vãn Tịch ngẩng mặt nhìn anh, đôi mắt ngấn lệ nhưng không chịu cúi đầu nhận thua.

Shot 4 (6s · Cận mặt & thoại):

**Cố Diễn:** "Ta chưa từng muốn nàng hận ta... nhưng sự thật đôi khi còn tàn nhẫn hơn cả hận thù."

**Vãn Tịch:** "Vương gia đừng thương hại ta. Một kẻ mang nợ máu như ngài không có tư cách nói đến hai chữ thương hại."

**[LỰA CHỌN 2: Đáp lại thế nào?]**
* **2A** · Hất tay Cố Diễn ra, đòi lại mật thư bằng mọi giá → `S03`
* **2B** · Im lặng nhìn sâu vào mắt anh, tìm kẽ hở trong lời nói → `S03`
* **2C** · Đặt câu hỏi trực diện: "Nếu vương gia không hại cha ta, tại sao lại giữ mật thư suốt ba năm?" → `S03`

**Prompt AI · S02:** Medium shot of lord blocking desk as hand reaches for secret letter and brushes her wrist, close-up of lord's cold eyes softening slightly over small scratch, tight emotional confrontation dialogue.

### S03 · TWIST MẬT THƯ GỐC — Hiên hành lang phủ vương lúc rạng sáng (25s)
**Bối cảnh & neo không gian:** Hiên hành lang gỗ có cột trụ đỏ sẫm nhìn ra sân phủ phủ tuyết trắng, đèn lồng hành lang sáng nhẹ khi trời bắt đầu hửng sáng.

**Ánh sáng & màu sắc:** Ánh sáng xanh nhạt của bình minh tuyết hòa với sắc đỏ – vàng ấm của đèn lồng, làm nổi bật cú lật tâm lý đầy chấn động.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Cố Diễn mở tờ mật thư gốc có đóng dấu ấn của kẻ vu oan thật sự trước mặt Vãn Tịch giữa hành lang vắng.

Shot 2 (7s · Cận cảnh): Vãn Tịch chết sững khi đọc những dòng chữ chứng minh Cố Diễn đã âm thầm bảo vệ phần mộ và di vật của gia tộc cô.

Shot 3 (6s · Cận mặt & thoại):

**Vãn Tịch:** "Tại sao... tại sao chàng không nói sớm hơn?"

**Cố Diễn:** "Vì nếu nàng biết sự thật quá sớm, nàng sẽ liều mạng đi trả thù — còn ta chỉ muốn nàng sống."

Shot 4 (6s · Lia máy ngang): Nửa chiếc trâm ngọc của Vãn Tịch khớp với nửa còn lại trong lòng bàn tay Cố Diễn.

**[LỰA CHỌN 3: Sau sự thật?]**
* **3A** · Nhận lấy nửa chiếc trâm, thừa nhận lòng mình đã lay động từ lâu → `S04`
* **3B** · Cùng Cố Diễn lập kế hoạch vạch mặt kẻ vu oan ngay trong triều → `S04`
* **3C** · Rơi nước mắt vì hối hận, nhưng vẫn giữ một khoảng lặng để tự chữa lành → `S04`

**Prompt AI · S03:** Medium shot on snowy timber corridor at early dawn as lord unfolds original sealed letter, close-up of woman freezing in shock upon reading truth, close-up of two halves of jade hairpin matching.

### S04 · Nắng sớm trên sân tuyết — Trước hiên thư phòng (25s)
**Bối cảnh & neo không gian:** Hiên hành lang và khoảng sân phủ tuyết khi nắng mai đầu tiên chiếu xuống, bàn trà nhỏ đặt tách trà nóng và chiếc trâm ngọc trọn vẹn.

**Ánh sáng & màu sắc:** Ánh nắng sớm vàng nhạt ấm áp phủ lên mặt tuyết trắng, xóa đi vẻ u ám của đêm dài.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Ánh nắng bình minh rọi xuống hiên phủ; Vãn Tịch và Cố Diễn đứng cạnh nhau nhìn ra sân tuyết sáng rực.

Shot 2 (6s · Trung cảnh): Cố Diễn khoác thêm lớp áo ấm cho Vãn Tịch; cô khẽ tựa nhẹ một nhịp rồi mỉm cười dịu dàng.

Shot 3 (6s · Cận cảnh): Ánh mắt Vãn Tịch ấm áp, tin cậy khi nhìn sang Cố Diễn.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định trong ánh nắng sớm bình yên.

**Prompt AI · S04:** Wide shot of estate porch in soft golden morning sunlight over snowy courtyard as woman and lord stand together, medium shot of lord draping warm coat over her shoulders as she smiles softly, slow pullback.

### CÁC KẾT CỤC
Bản gốc: "Ending: END_HAN_HOA_TRONG_TUYET (…) / END_KIEP_NAY_KHONG_ROI (…)" — không ghi lựa chọn hay điều kiện nào dẫn tới kết nào (xem sơ đồ: cả hai đi qua nút "Kiểm tra: bản gốc chưa ghi điều kiện").

#### END_HAN_HOA_TRONG_TUYET · ENDING 1 – Hận Hóa Trong Tuyết *(bản gốc chưa ghi loại)*
Hiểu lầm và hận thù tan biến, cả hai cùng bước qua giông bão để ở bên nhau. · điều kiện: (bản gốc chưa ghi) · chơi lại: (bản gốc chưa ghi)

#### END_KIEP_NAY_KHONG_ROI · ENDING 2 – Kiếp Này Không Rời *(bản gốc chưa ghi loại)*
Sự thật phơi bày, Vãn Tịch chọn ở lại cạnh Cố Diễn để đòi lại công bằng cho gia tộc. · điều kiện: (bản gốc chưa ghi) · chơi lại: (bản gốc chưa ghi)

---

### Ghi chú lệch chuẩn
* **Cả 3 lựa chọn đều hội tụ:** 1A/1B/1C → `S02`, 2A/2B/2C → `S03`, 3A/3B/3C → `S04`; không lựa chọn nào đổi cảnh tiếp theo, đổi cờ hay đổi kết (checker sẽ báo FAKE/reconverging). Bản gốc không có cờ.
* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê, không nói lựa chọn nào dẫn tới kết nào → sơ đồ dùng nút xám "Kiểm tra: bản gốc chưa ghi điều kiện". Không có ending type (True/Bad/…) và không có điểm chơi lại.
* **Tên kết cục** ("Hận Hóa Trong Tuyết", "Kiếp Này Không Rời") suy ra từ ID `END_*`, bản gốc chỉ ghi ID.
* **S04 không có lựa chọn và không có cảnh kết riêng:** hai kết chỉ là một dòng mô tả sau S04.
* **Thời lượng:** 4 cảnh × 25s ≈ 100s, thấp hơn gợi ý ≥ 180s (chưa tính kết).
* **Nhân vật "Thị nữ/Hộ vệ"** được liệt kê (xuất hiện tạo nhịp căng thẳng) nhưng không có trong cảnh nào.
* **Đạo cụ nửa trâm còn lại** (trong tay Cố Diễn) chỉ xuất hiện lần đầu ở S03 Shot 4, chưa được gài ở S01–S02; "chiếc trâm ngọc trọn vẹn" ở S04 cũng chưa nói hai nửa được ghép lại bằng cách nào (lựa chọn 3A "nhận nửa trâm" không nối tới S04).
* **Lựa chọn 1C** ("lùi sát giá sách, tìm đường thoát") không có hệ quả riêng: S02 vẫn mở bằng cảnh Cố Diễn chặn trước bàn thư án.
* **Mâu thuẫn nhỏ:** phần Mở đầu nói Vãn Tịch đi trộm mật thư, twist nói Cố Diễn giữ mật thư gốc; S01 Vãn Tịch đã cầm "mật thư" trong tay trước khi S03 lộ "mật thư gốc" — chưa rõ hai bản khác nhau thế nào.
* **Phần "Prompt AI"** (Anchor + S01–S04) của bản gốc được giữ lại theo từng cảnh; Mức 1 thường không có prompt, bỏ khi chuyển sang game.

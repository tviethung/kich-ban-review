# KỊCH BẢN PHÂN NHÁNH — LỜI HỨA KHÔNG THỂ CẤT THÀNH TÊN (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `loi_hua_khong_the_cat_thanh_ten.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Châu Âu — biệt thự cổ bên bờ hồ sương mù (vùng hồ miền Đông nước Pháp) · tiền EUR · tên nhân vật tiếng Pháp |
| Thể loại · cơ chế | Tình cảm bi kịch châu Âu – yêu sâu đậm mà không thể đến được với nhau – twist cùng cha khác mẹ. Éléonore trở về xử lý di sản; Laurent là người đã âm thầm chở che cô. Đêm trước ngày hai người rời biệt thự để bắt đầu cuộc sống mới, họ trao nhau một lời hứa — và chiếc hộp gỗ của mẹ Laurent được mở ra. Cái giá của lựa chọn: mở lòng trước hay lắng nghe trước, đọc hết sự thật một mình hay hỏi thẳng người mình yêu; chỉ người chịu nghe và chịu đọc đến cùng mới có thể giữ lời hứa dưới một cái tên khác |
| Chế độ trạng thái | `free` (2 cờ tự đặt) |
| Bối cảnh chính | A: phòng khách biệt thự bên hồ (bàn gỗ, hộp gỗ, ghế bành, cửa kính nhìn hồ) · B: hành lang kính nhìn ra mặt hồ lúc rạng sáng · C: bến hồ / lan can đá ánh sáng đầu ngày |
| Nhân vật | eleonore Éléonore (nữ chủ, áo len cổ lọ/sơ mi trắng khoác blazer hoặc măng-tô dạ tông trầm, ánh mắt dịu dàng, tin cậy) · laurent Laurent (nam chủ, sơ mi tối màu xắn tay áo gọn gàng khoác ghi-lê/vest dạ sẫm màu, điềm tĩnh, ấm áp) — người cha Henri đã khuất chỉ xuất hiện trong ký ức (S06), quay lưng; mẹ Laurent chỉ qua thư và ảnh |
| Cờ là gì? | **ĐÃ NGHE KÝ ỨC GIA ĐÌNH LAURENT** = Éléonore chọn lắng nghe câu chuyện về người cha bỏ đi của Laurent trước khi mở hộp. **ĐÃ ĐỌC HẾT LÁ THƯ** = Éléonore tự bóc phong thư niêm phong của mẹ Laurent và đọc đến dòng cuối, kể cả lời nhắn của người cha |
| Cờ | `nghe_ky_uc=true`: đặt ở 1B, đọc ở 4C — gợi ý khóa: "Em chưa nghe hết câu chuyện về người cha của anh" / "You have not yet heard his father's story" · `doc_het_thu=true`: đặt ở 2A, đọc ở 4C — gợi ý khóa: "Lá thư vẫn còn niêm phong, em chưa biết lời cuối của cha" / "The letter is still sealed — you do not know your father's last words" |
| Kết cục | `END_LOI_HUA_KHONG_TEN` (True, cần `nghe_ky_uc` + `doc_het_thu`, chọn 4C) · `END_TINH_YEU_KHEP_CUA` (Bittersweet, chọn 4A) · `END_HUYET_THONG_CACH_XA` (Bad, chọn 4B) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng khách bên hồ: Laurent đặt hộp gỗ · lời hứa đêm cuối trước khi rời biệt thự"] --> C1{"LỰA CHỌN 1: Mở lòng hay lắng nghe?"}
    C1 -->|"1A · Mở Lòng Trọn Vẹn: nắm tay Laurent, thừa nhận tình cảm"| S2A["S02_A · Phòng khách: nắm tay · nắp hộp gỗ hé lộ sáp đỏ phong thư"]
    C1 -->|"1B · Giữ Nhịp Trân Trọng và Lắng Nghe: hỏi ký ức gia đình (đặt cờ ĐÃ NGHE KÝ ỨC GIA ĐÌNH LAURENT)"| S2B["S02_B · Phòng khách: Laurent kể về người cha bỏ đi · trùng khớp kỳ lạ"]
    S2A --> S3["S03 · Mở hộp gỗ: gia phả cũ · phong thư niêm phong · tên người cha"]
    S2B --> S3
    S3 --> C2{"LỰA CHỌN 2: Đọc tiếp hay hỏi thẳng?"}
    C2 -->|"2A · Lật Mở Trang Cuối Cùng: bóc phong thư, đọc hết (đặt cờ ĐÃ ĐỌC HẾT LÁ THƯ)"| S4A["S04_A · Hành lang kính: bóc thư niêm phong · mẹ Laurent kể sự thật và lời cha"]
    C2 -->|"2B · Đối Chất Trực Tiếp Với Laurent về người cha của anh"| S4B["S04_B · Hành lang kính: Laurent xác nhận người cha chung · phong thư vẫn niêm phong"]
    S4A --> S5["S05 · Hành lang kính rạng sáng: cùng cha khác mẹ · hai bên khung cửa kính"]
    S4B --> S5
    S5 --> S6["S06 · Ký ức bến hồ mười lăm năm trước: người cha bế cô bé · cậu bé đứng nhìn sau hàng rào"]
    S6 --> C3{"LỰA CHỌN 3: Chạm tay hay giữ khoảng cách?"}
    C3 -->|"3A · Bước qua ranh giới, nắm tay Laurent lần cuối"| S7A["S07_A · Hành lang kính: nắm tay lần cuối · Laurent từ từ buông"]
    C3 -->|"3B · Lùi một bước, hỏi Laurent về người cha chung"| S7B["S07_B · Hành lang kính: Laurent kể về tấm ảnh trong hộp"]
    S7A --> C4{"LỰA CHỌN 4: Chia tay thế nào?"}
    S7B --> C4
    C4 -->|"4A · Buông Tay Trong Nước Mắt và Trân Trọng"| S8A["S08_A · Bến hồ: Éléonore lặng nhìn mặt hồ"]
    C4 -->|"4B · Đứng Lặng Giữ Trọn Lời Chào Cuối rồi quay bước"| S8B["S08_B · Bến hồ: Laurent nhìn theo bóng Éléonore xa dần"]
    C4 -->|"4C · Giữ lời hứa đêm qua dưới một cái tên khác (cần cờ ĐÃ NGHE KÝ ỨC: đi 1B và cờ ĐÃ ĐỌC THƯ: đi 2A)"| S8C["S08_C · Bến hồ: hai người đứng cạnh nhau bên lan can đá"]
    S8A --> E1(["ENDING 1 · Tình Yêu Khép Cửa"])
    S8B --> E2(["ENDING 2 · Huyết Thống Cách Xa"])
    S8C --> S9["S09 · Biệt thự lúc bình minh: khóa cửa, rời đi cùng nhau"]
    S9 --> E3(["ENDING 3 · Lời Hứa Không Tên"])
```

---

### Tuyến nhân vật

* **Éléonore:** áo len cổ lọ/sơ mi trắng khoác áo blazer/măng-tô dạ tông trầm, chân váy/quần âu gọn gàng, ánh mắt dịu dàng, tin cậy và chan chứa yêu thương khi nhìn Laurent; đến khi sự thật vỡ òa, ánh mắt cô sững lại, bàng hoàng và đẫm sự xót xa.
* **Laurent:** sơ mi tối màu xắn tay áo gọn gàng khoác áo ghi-lê/vest dạ sẫm màu, phong thái điềm tĩnh, ấm áp và kiên nhẫn, ánh nhìn luôn dành cho Éléonore sự trân trọng sâu sắc trước khi biến thành sự bất lực nặng trĩu.

**Mở đầu / Tóm tắt:** Tại một biệt thự cổ bên bờ hồ sương mù châu Âu, Éléonore — cô gái trở về xử lý di sản sau biến cố gia đình — và Laurent — người đàn ông trầm ấm, từng âm thầm đồng hành và chở che cô qua những ngày chông chênh nhất — nảy sinh tình cảm sâu đậm, chân thành đến mức cả hai tin rằng mình đã tìm thấy bến đỗ bình yên sau bao tổn thương. Đêm trước khi rời khỏi biệt thự để bắt đầu cuộc sống mới cùng nhau, một phong thư niêm phong và hồ sơ gia phả cũ được hé mở ngay trên bàn làm việc.

**Twist cốt lõi:** Không có kẻ thứ ba phản bội hay âm mưu hãm hại từ bên ngoài — chính người cha đã khuất của Éléonore và cha của Laurent vốn là cùng một người đàn ông trong quá khứ, khiến Éléonore và Laurent là anh em ruột cùng cha khác mẹ; tình yêu chân thành nhất đời họ lại va vào ranh giới huyết thống không thể vượt qua đúng vào khoảnh khắc cả hai sắp bước sang một chương mới.

---

### S01 · Phòng khách biệt thự bên bờ hồ — Khoảnh khắc rung động sâu đậm (~40s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** hộp gỗ nhỏ (bên trong: tờ gia phả cũ, ảnh, phong thư niêm phong sáp đỏ)

**Bối cảnh & neo không gian:** Phòng khách biệt thự cổ châu Âu có khung cửa kính lớn nhìn ra mặt hồ sương đêm, bàn gỗ đặt chiếc hộp gỗ nhỏ, ly nước và bản ghi chép gia đình, ghế bành tối màu và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng trầm hòa sắc mặt hồ xanh xám dịu bên ngoài kính; tông nâu gỗ – xanh hồ – vàng ấm tạo cảm giác thân mật, lắng đọng nhưng phảng phất nỗi niềm.

Shot 1 (Toàn cảnh): Đêm lặng trên mặt hồ ngoài khung cửa kính; những chiếc vali đã xếp sẵn cạnh cửa hành lang — mai là ngày hai người rời biệt thự. Éléonore ngồi gần bàn gỗ, Laurent đứng cạnh khung cửa nhìn sang cô với ánh mắt dịu dàng.

Shot 2 (Trung cảnh): Laurent bước lại gần đặt chiếc hộp gỗ nhỏ lên bàn, bàn tay vô tình chạm nhẹ lên tay Éléonore. **Laurent:** "Mẹ anh gửi lại chiếc hộp này, dặn chỉ mở khi anh tìm được người để cùng rời khỏi nơi này." Cô ngước lên mỉm cười chân thành, không còn chút dè dặt như lúc mới gặp.

Shot 3 (Cận cảnh): Khoảng cách gần gũi và sự đồng điệu trong ánh mắt của hai người bên ánh đèn bàn vàng ấm.

Shot 4 (Cận mặt & thoại): **Laurent** (giọng trầm ấm, chân thành): "Sau tất cả những gì đã qua, anh chỉ mong từ hôm nay em không còn phải bước đi một mình nữa."

**Éléonore:** "Ở cạnh anh... em cảm thấy lần đầu tiên mình được bình yên thật sự."

**Laurent:** "Hứa với anh... dù mai này thế nào, chúng ta cũng không buông tay nhau."

**Éléonore:** "Em hứa."

**[LỰA CHỌN 1: Mở lòng hay lắng nghe?]**
* **1A** · Nhánh Mở Lòng Trọn Vẹn: Éléonore khẽ nắm lấy tay Laurent, thừa nhận tình cảm sâu sắc của mình dành cho anh. → `S02_A`
* **1B** · Nhánh Giữ Nhịp Trân Trọng & Lắng Nghe: Éléonore mỉm cười dịu dàng, tựa nhẹ vào không gian ấm áp bên Laurent và hỏi về những ký ức gia đình còn bỏ ngỏ. → `S02_B` (đặt cờ ĐÃ NGHE KÝ ỨC GIA ĐÌNH LAURENT `nghe_ky_uc`)

### S02_A · Phòng khách — sau 1A (nhánh Mở Lòng Trọn Vẹn) (~34s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** hộp gỗ nhỏ (nắp hé)

**Bối cảnh & neo không gian:** Vẫn tại phòng khách, Éléonore và Laurent đứng gần nhau bên bàn gỗ; chiếc hộp gỗ trên bàn.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm, đầu họ gần chạm nhau; mặt hồ ngoài kính tối hơn, sương dày.

Shot 1 (Trung cảnh & thoại): Éléonore nắm lấy bàn tay Laurent bằng cả hai tay. **Éléonore:** "Em chưa từng nói với ai điều này... em yêu anh, Laurent." — **Laurent:** "Anh đã chờ câu đó từ mùa thu năm ngoái."

Shot 2 (Cận cảnh): Khi hai người tiến lại gần nhau, khuỷu tay Laurent khẽ đụng vào hộp gỗ; nắp hộp bật hé, để lộ góc phong thư niêm phong sáp đỏ — thứ khiến không khí lắng lại.

Shot 3 (Trung cảnh): Éléonore nhìn phong thư rồi nhìn anh; Laurent khẽ gật: mở hộp, cùng nhau.

→ `S03`.

### S02_B · Phòng khách — sau 1B (nhánh Giữ Nhịp Trân Trọng & Lắng Nghe) (~34s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** hộp gỗ nhỏ (đóng) và bản ghi chép gia đình

**Bối cảnh & neo không gian:** Vẫn tại phòng khách; hai người ngồi cạnh nhau ở ghế bành tối màu, hộp gỗ nằm giữa bàn, ly nước còn nguyên.

**Ánh sáng & màu sắc:** Ánh đèn dịu hơn, ánh lửa nhỏ từ lò sưởi đối diện hắt lên mặt hai người.

Shot 1 (Trung cảnh & thoại): Éléonore tựa nhẹ vào vai anh. **Éléonore:** "Anh chưa kể em nghe về gia đình anh." — **Laurent:** "Cha anh bỏ đi khi anh bảy tuổi. Mẹ chỉ nhắc đúng một lần, gọi ông là Henri, và nói ông từng sống trong một ngôi nhà bên hồ."

Shot 2 (Cận mặt): Sắc mặt Éléonore khẽ chùng xuống: cha cô cũng tên Henri. Cô gạt đi — tên ấy có hàng nghìn người mang — nhưng bàn tay đặt trên bàn siết lại.

Shot 3 (Cận cảnh): Laurent đưa tay chạm hộp gỗ, ngón cái lướt qua sáp đỏ. **Laurent:** "Mẹ dặn mở nó khi anh tìm được người cùng rời hồ này."

→ `S03`.

### S03 · Bên bàn gỗ trước ánh đèn đêm — Khi sợi dây quá khứ bắt đầu lộ diện (~36s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** tờ gia phả cũ + phong thư niêm phong sáp đỏ (ghi "Gửi Laurent")

**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ đặt chiếc hộp gỗ nhỏ, ly nước và bản ghi chép gia đình, ghế bành tối màu, khung cửa kính hồ đêm và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm chiếu rõ sự đối lập giữa vẻ ấm áp của hai nhân vật và những dòng chữ cũ bắt đầu gây xáo trộn.

Shot 1 (Trung cảnh): Chiếc hộp gỗ nằm giữa hai người. Éléonore mở nắp, lấy ra tờ giấy cũ và bức ảnh/ghi chép gia phả (trong ảnh: một người đàn ông bế cô bé đứng trước hồ); phong thư niêm phong sáp đỏ nằm ở đáy hộp, ghi "Gửi Laurent". Laurent đứng bên cạnh chăm chú nhìn theo.

Shot 2 (Cận cảnh): Ngón tay Éléonore dừng lại ở tên người cha và ngày tháng ghi trên tờ giấy — một cái tên quen thuộc đến mức khiến tim cô hẫng một nhịp.

Shot 3 (Trung cảnh): Laurent cúi xuống nhìn tờ giấy, ánh mắt ấm áp dần chuyển sang sự ngỡ ngàng rồi dằn vặt khó tin.

Shot 4 (Cận mặt & thoại): **Éléonore** (giọng chùng xuống, hoài nghi): "Tên người đàn ông này... là tên cha em. Tại sao nó lại nằm trong hộp của mẹ anh?"

**Laurent:** "Đừng đọc tiếp nữa, Éléonore... anh có cảm giác điều này sẽ làm tổn thương em."

**[LỰA CHỌN 2: Đọc tiếp hay hỏi thẳng?]**
* **2A** · Nhánh Lật Mở Trang Cuối Cùng: Éléonore bóc phong thư niêm phong, kiên quyết đọc hết dòng ghi chú còn lại để đối diện với sự thật. → `S04_A` (đặt cờ ĐÃ ĐỌC HẾT LÁ THƯ `doc_het_thu`)
* **2B** · Nhánh Đối Chất Trực Tiếp Với Laurent: Éléonore giữ tờ giấy lại và nhìn thẳng vào Laurent, hỏi rõ về người cha của anh. → `S04_B`

### S04_A · Hành lang kính — sau 2A (nhánh Lật Mở Trang Cuối Cùng) (~38s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** lá thư của mẹ Laurent (trước: niêm phong · sau: sáp đỏ đã bóc)

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ hồ khi trời bắt đầu hửng sáng, đèn hành lang vàng nhạt bật dịu và cửa phòng khách mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm; tờ thư trắng nổi lên giữa nền tối.

Shot 1 (Trung cảnh): Éléonore bóc lớp sáp đỏ khi đêm gần tàn, rồi bước ra hành lang kính với lá thư trên tay; Laurent bước theo sau, không dám ngăn.

Shot 2 (Cận cảnh): Ánh mắt cô lướt qua từng dòng chữ nghiêng của mẹ Laurent, dừng lại khi tới trang cuối. **Lời thư của mẹ Laurent (VO):** "Con trai, cha con là Henri, chủ ngôi nhà bên hồ. Ông có một cô con gái, tên Éléonore. Ông xin mẹ im lặng để hai gia đình sống yên — nhưng nếu một ngày hai con gặp nhau, hãy nói với con bé: ông thương cả hai đứa."

Shot 3 (Trung cảnh): Laurent đọc theo qua vai cô; gương mặt anh tái đi, bàn tay đưa lên rồi buông xuống bất lực.

→ `S05`.

### S04_B · Hành lang kính — sau 2B (nhánh Đối Chất Trực Tiếp Với Laurent) (~38s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** phong thư niêm phong sáp đỏ (còn nguyên) và tờ gia phả

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ hồ khi trời bắt đầu hửng sáng, đèn hành lang vàng nhạt bật dịu và cửa phòng khách mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm; hai bóng người cách nhau một khung kính.

Shot 1 (Trung cảnh): Éléonore giữ tờ gia phả và bước ra hành lang kính; Laurent bước theo, phong thư niêm phong còn nguyên trong tay anh — anh chưa dám bóc.

Shot 2 (Cận mặt & thoại): **Éléonore:** "Người cha của anh là ai, Laurent? Hãy nói thật." — **Laurent:** "Mẹ anh từng làm việc ở biệt thự này. Cha anh là Henri — chủ ngôi nhà bên hồ. Anh chưa bao giờ dám hỏi thêm."

Shot 3 (Cận cảnh): Laurent nhìn phong thư trong tay, ngón cái run trên lớp sáp đỏ. **Laurent:** "Anh không đủ can đảm để mở lá thư này."

→ `S05`.

### S05 · TWIST CÙNG CHA KHÁC MẸ — Hành lang kính nhìn ra mặt hồ lúc rạng sáng (~36s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** tờ gia phả cũ

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ hồ khi trời bắt đầu hửng sáng, đèn hành lang vàng nhạt bật dịu và cửa phòng khách mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm, làm bật lên nỗi đau bàng hoàng khi sự thật huyết thống không thể chối cãi được phơi bày.

Shot 1 (Trung cảnh): Họ đã thức suốt đêm; tờ gia phả vẫn trong tay Éléonore. Khoảng cách giữa hai người bỗng trở nên nặng nề và xa cách vô hình.

Shot 2 (Cận cảnh): Ánh mắt Éléonore sững sờ, ướt lệ khi nhận ra cô và Laurent là anh em ruột cùng cha khác mẹ — tình yêu vừa chớm nở bỗng hóa thành điều không thể chạm tới.

Shot 3 (Cận mặt & thoại):

**Éléonore** (giọng nghẹn lại, đau đớn): "Chúng ta... cùng một người cha sao? Vậy tình cảm này... phải gọi tên là gì đây?"

**Laurent** (giọng trầm đắng, xót xa): "Anh yêu em... nhưng chính sự thật này lại khiến anh không có quyền giữ em lại nữa."

Shot 4 (Lia máy ngang): Hai người đứng lặng hai bên khung cửa kính khi bình minh lên, không ai dám bước thêm một bước vượt qua ranh giới. Lời hứa đêm qua vẫn lơ lửng giữa họ, chưa ai biết phải gọi nó bằng tên gì.

### S06 · Ký ức bến hồ — Mười lăm năm trước (~30s)

**Nhân vật:** Éléonore · Laurent (hai người lớn, đứng hai bên khung cửa; ký ức chỉ chiếu qua bức ảnh) · **Đạo cụ neo:** bức ảnh cũ trong hộp gỗ

**Bối cảnh & neo không gian:** Hành lang kính rạng sáng nhìn ra bến hồ, bức ảnh cũ cầm trên tay Éléonore; hình ảnh trong ảnh chuyển động thành ký ức: bến hồ trước biệt thự, mười lăm năm trước.

**Ánh sáng & màu sắc:** Ký ức nhuốm màu hổ phách nhạt, mờ viền như phim cũ; trở về hiện tại là xanh nhạt của bình minh.

Shot 1 (Trung cảnh): Éléonore vô thức nhìn xuống bức ảnh trong tay. Hình ảnh chuyển động: người đàn ông (chỉ thấy từ phía sau, mặt chìm trong bóng) bế cô bé năm tuổi đứng trên bến hồ, cô bé cười vang chỉ tay xuống nước.

Shot 2 (Cận cảnh): Phía bên kia hàng rào đá, một người phụ nữ nắm tay cậu bé bảy tuổi đứng lặng nhìn. Người đàn ông ngoái lại, bàn tay đưa lên như định gọi — rồi dừng giữa chừng và quay đi.

Shot 3 (Trung cảnh): Trở về hiện tại: Laurent đứng bên kia khung cửa kính, ánh mắt anh dừng đúng nơi bức ảnh đang trong tay cô — cả hai đều đã nhận ra cậu bé ấy.

→ LỰA CHỌN 3.

**[LỰA CHỌN 3: Chạm tay hay giữ khoảng cách?]**
* **3A** · Éléonore bước qua ranh giới vô hình, nắm lấy tay Laurent lần cuối. → `S07_A`
* **3B** · Éléonore lùi một bước, giữ khoảng cách và hỏi Laurent về người cha chung của hai người. → `S07_B`

### S07_A · Hành lang kính — sau 3A (~34s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** hai bàn tay đan nhau

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ hồ, những chiếc vali đã xếp cạnh cửa hành lang, mặt hồ ngoài kính sáng dần.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt, đèn hành lang vàng nhạt dịu xuống; hai bàn tay nổi lên trên nền kính.

Shot 1 (Cận cảnh): Éléonore bước một bước qua ranh giới vô hình giữa hai người, nắm lấy bàn tay Laurent. Anh không rút ra ngay.

Shot 2 (Cận mặt & thoại): **Éléonore:** "Chỉ một lần này thôi. Em muốn nhớ bàn tay anh." — **Laurent:** "Anh cũng vậy... nhưng nếu anh không buông, anh sẽ không còn là người em tin."

Shot 3 (Cận cảnh): Laurent từ từ gỡ từng ngón tay, ánh mắt không rời cô; hai người cùng quay nhìn ra mặt hồ.

→ LỰA CHỌN 4.

### S07_B · Hành lang kính — sau 3B (~34s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** bức ảnh cũ trong hộp gỗ

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ hồ; hộp gỗ nhỏ được mang theo đặt trên bệ cửa kính, bức ảnh cũ nằm cạnh tờ gia phả.

**Ánh sáng & màu sắc:** Ánh bình minh xanh nhạt, ánh đèn hành lang vàng nhạt rọi nghiêng lên bức ảnh.

Shot 1 (Trung cảnh & thoại): Éléonore lùi một bước, giữ khoảng cách. **Éléonore:** "Kể em nghe thêm về cha — người đàn ông mà chúng ta cùng gọi là cha."

Shot 2 (Cận cảnh): Laurent cầm bức ảnh cũ trong hộp, ngón cái lướt lên khuôn mặt cô bé. **Laurent:** "Mẹ anh nhắc về tấm ảnh này cả chục năm nay, và anh luôn tự hỏi cô bé ấy là ai. Anh chưa bao giờ biết đó là em."

Shot 3 (Cận mặt): Éléonore nhìn bức ảnh, nước mắt chực rơi — lần đầu tiên cô thấy khuôn mặt cha mình hiện lên trong chính câu chuyện của Laurent.

→ LỰA CHỌN 4.

**[LỰA CHỌN 4: Chia tay thế nào?]**
* **4A** · Nhánh Buông Tay Trong Nước Mắt & Trân Trọng: Éléonore khẽ gật đầu chấp nhận thực tại tàn nhẫn, lùi lại một bước để giữ trọn sự thanh thản cho cả hai. → `S08_A`
* **4B** · Nhánh Đứng Lặng Giữ Trọn Lời Chào Cuối: Éléonore nhìn Laurent lần cuối với ánh mắt chan chứa yêu thương lẫn bất lực, rồi quay bước rời đi. → `S08_B`
* **4C** · Nhánh Giữ Lời Hứa Dưới Một Cái Tên Khác: Éléonore nói lời hứa đêm qua vẫn còn, chỉ đổi cách gọi tên. → `S08_C` — *locked: cần cờ ĐÃ NGHE KÝ ỨC GIA ĐÌNH LAURENT (đi 1B) và cờ ĐÃ ĐỌC HẾT LÁ THƯ (đi 2A). Gợi ý khóa: "Em chưa nghe hết câu chuyện về người cha của anh" / "Lá thư vẫn còn niêm phong, em chưa biết lời cuối của cha."*

### S08_A · Bến hồ / hành lang — sau 4A (nhánh Buông Tay Trong Nước Mắt & Trân Trọng) (~34s)

**Nhân vật:** Éléonore · Laurent (xa, cuối cảnh) · **Đạo cụ neo:** mép áo khoác

**Bối cảnh & neo không gian:** Hành lang/bến hồ nhìn ra mặt nước yên ả trong ánh sáng ban mai dịu lạnh, lan can đá và khung cửa kính gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh nhạt hòa sắc vàng nhạt nhòa, mang sắc thái trầm buồn, day dứt.

Shot 1 (Toàn cảnh): Hai người bước ra bến hồ. Ánh sáng đầu ngày rọi xuống bờ hồ; không gian tĩnh lặng đến se lòng khi hai người đứng ở hai khoảng cách xa nhau.

Shot 2 (Trung cảnh): Éléonore cúi nhẹ đầu, bàn tay siết hờ mép áo khoác để kìm nén nỗi xót xa.

Shot 3 (Cận cảnh): Ánh mắt đượm buồn nhưng sâu thẳm của Éléonore nhìn ra mặt hồ, giữ trọn kỷ niệm đẹp nhưng không thể ở bên nhau.

→ `END_TINH_YEU_KHEP_CUA`

### S08_B · Bến hồ / hành lang — sau 4B (nhánh Đứng Lặng Giữ Trọn Lời Chào Cuối) (~34s)

**Nhân vật:** Éléonore (xa dần) · Laurent · **Đạo cụ neo:** vali xếp sẵn ở cửa hành lang

**Bối cảnh & neo không gian:** Hành lang/bến hồ nhìn ra mặt nước yên ả trong ánh sáng ban mai dịu lạnh, lan can đá và khung cửa kính gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh nhạt, sương mỏng phủ mặt hồ.

Shot 1 (Toàn cảnh): Hai người bước ra bến hồ. Ánh sáng đầu ngày rọi xuống bờ hồ; Éléonore kéo chiếc vali đã xếp sẵn, bước dọc theo lan can đá.

Shot 2 (Trung cảnh): Laurent đứng lặng nhìn theo bóng dáng cô xa dần bên bờ hồ, bàn tay đưa lên rồi buông xuống.

Shot 3 (Cận cảnh): Ánh mắt anh đượm sự day dứt sâu sắc — yêu thương nhưng buộc phải tách rời vì định mệnh trớ trêu.

→ `END_HUYET_THONG_CACH_XA`

### S08_C · Bến hồ — sau 4C (nhánh Giữ Lời Hứa Dưới Một Cái Tên Khác) (~34s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** lá thư của mẹ Laurent (đã bóc, ở trong tay Éléonore)

**Bối cảnh & neo không gian:** Bến hồ với lan can đá nhìn ra mặt nước yên ả trong ánh sáng ban mai, khung cửa kính hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh nhạt xuyên sương, vàng nhạt viền lên hai bóng người đứng cạnh nhau — lần đầu tiên không còn khoảng cách vô hình.

Shot 1 (Toàn cảnh): Hai người bước ra bến hồ. Ánh sáng đầu ngày rọi xuống bờ hồ; Éléonore tiến lại đứng cạnh Laurent bên lan can đá, vẫn giữ một sải tay.

Shot 2 (Cận cảnh): Lá thư của mẹ Laurent trong tay cô, dòng cuối: "ông thương cả hai đứa." Cô đưa nó cho anh đọc.

Shot 3 (Cận mặt & thoại): **Éléonore:** "Em đã nghe chuyện cha anh bỏ đi — em sẽ không như ông ấy. Lời hứa đêm qua em vẫn giữ, Laurent. Chỉ là từ nay em sẽ không gọi tên nó nữa." — **Laurent:** "Gọi bằng gì cũng được... miễn là em không bước đi một mình."

→ `S09`

### S09 · Biệt thự lúc bình minh — Khép cửa và rời đi cùng nhau (~30s)

**Nhân vật:** Éléonore · Laurent · **Đạo cụ neo:** chìa khóa cổng biệt thự + vali xếp sẵn

**Bối cảnh & neo không gian:** Sảnh trước biệt thự cổ; những chiếc vali xếp sẵn từ đêm qua cạnh cửa; phía sau là hành lang kính và mặt hồ sáng dần.

**Ánh sáng & màu sắc:** Nắng đầu ngày vàng nhạt xuyên sương, ấm hơn hẳn đêm qua; tông nâu gỗ – xanh hồ – vàng dịu.

Shot 1 (Trung cảnh): Hai người từ bến hồ quay vào biệt thự lấy vali. Éléonore khóa cánh cửa chính, trao chiếc chìa khóa cho Laurent giữ; Laurent kẹp chiếc hộp gỗ đã trống dưới tay. Hai người xách vali, đứng cạnh nhau — vẫn cách một sải tay, nhưng không còn né tránh ánh mắt nhau.

Shot 2 (Cận mặt & thoại): **Éléonore:** "Em chưa biết gọi nó là gì. Nhưng em sẽ không để anh một mình." — **Laurent:** "Vậy mình giữ nó lại. Bằng cái tên nào em chọn."

Shot 3 (Toàn cảnh): Hai bóng người cùng bước ra con đường dọc hồ, biệt thự khép cửa sau lưng.

→ `END_LOI_HUA_KHONG_TEN`

### CÁC KẾT CỤC

#### END_TINH_YEU_KHEP_CUA · ENDING 1 – Tình Yêu Khép Cửa *(Bittersweet)*

**Cách đạt:** chọn 4A ở LỰA CHỌN 4 (mọi tổ hợp cờ). **Chơi lại:** từ LỰA CHỌN 4, hoặc LỰA CHỌN 1, 2 để mở 4C.

**Thoại kết:** **Éléonore:** "Có những tình yêu đẹp đến mức... dù không thể đi cùng nhau, em vẫn chưa từng hối hận vì đã từng rung động." — **Laurent:** "Anh sẽ giữ trọn phần bình yên này cho em, theo một cách khác."

**Lời dẫn (VO / Dòng kết):** "Ranh giới huyết thống khép lại cánh cửa của đôi lứa, nhưng những ký ức dịu dàng bên bờ hồ sẽ mãi là một phần không thể xóa nhòa."

#### END_HUYET_THONG_CACH_XA · ENDING 2 – Huyết Thống Cách Xa *(Bad)*

**Cách đạt:** chọn 4B ở LỰA CHỌN 4 (mọi tổ hợp cờ). **Chơi lại:** từ LỰA CHỌN 4, chọn 4A hoặc 4C.

**Thoại kết:** **Éléonore:** "Chúng ta dừng lại ở đây nhé... trước khi cả hai đều không thể quay đầu." — **Laurent:** "Tạm biệt... người anh em mà anh từng muốn yêu suốt đời."

**Lời dẫn (VO / Dòng kết):** "Sương sớm phủ kín mặt hồ, bỏ lại sau lưng một mối tình dang dở vì sự trớ trêu của định mệnh."

#### END_LOI_HUA_KHONG_TEN · ENDING 3 – Lời Hứa Không Tên *(True)*

**Cách đạt:** đi 1B (nghe ký ức gia đình Laurent) + 2A (đọc hết lá thư) rồi chọn 4C, qua S08_C và S09. **Chơi lại:** từ LỰA CHỌN 1, chọn 1B, rồi 2A.

Hai người rời biệt thự khi mặt trời lên; lời nhắn cuối của người cha trong lá thư ("ông thương cả hai đứa") cho họ một cách để ở lại với nhau — không phải như người yêu, mà là anh em. Chiếc hộp gỗ, đã trống, được Laurent giữ dưới tay như một thứ nhẹ nhõm.

**Lời dẫn (VO / Dòng kết):** "Có những lời hứa không thể cất thành tên — nhưng vẫn có thể giữ cả một đời."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Thêm chế độ `free` với 2 cờ: `nghe_ky_uc` (đặt ở 1B) và `doc_het_thu` (đặt ở 2A), cả hai được đọc ở lựa chọn 4C.
* **Tách nhánh thật:** LỰA CHỌN 1 (S02_A nồng ấm / S02_B kể ký ức gia đình) và LỰA CHỌN 2 (S04_A đọc thư / S04_B hỏi thẳng) dẫn tới các cảnh đầy đủ khác nhau; S03, S05, S06 là cảnh dùng chung, mở đầu trung tính. Bản gốc chỉ có dòng "Cảnh tiếp theo" ngắn.
* **Đổi cấu trúc cảnh:** S03 = thân S02 gốc (hộp gỗ), S04_A/S04_B = hành lang kính (nội dung dẫn vào S03 gốc), S05 = thân S03 gốc (twist), S08_A/B/C = bến hồ (nội dung S04 gốc).
* **Thêm cảnh mới (tổng 14 cảnh + 3 kết = 17):** S06 ký ức bến hồ mười lăm năm trước (cảnh hé lộ trước cao trào, không tiết lộ lời cha để giữ cổng cờ `doc_het_thu`), S07_A/S07_B (hệ quả của lựa chọn 3: nắm tay lần cuối / hỏi về người cha), S09 (cảnh dẫn vào kết True: khóa cửa biệt thự, rời đi cùng nhau). Thêm LỰA CHỌN 3; 3A/3B của bản gốc nay là 4A/4B, thêm 4C.
* Thêm kết `END_LOI_HUA_KHONG_TEN` (True) để cờ có tác dụng; gán loại cho hai kết gốc (`END_TINH_YEU_KHEP_CUA` = Bittersweet, `END_HUYET_THONG_CACH_XA` = Bad). Thoại/lời dẫn của hai kết gốc giữ nguyên.
* Sửa lỗ hổng: phong thư niêm phong sáp đỏ nay thật sự xuất hiện trên hình (S01, S02_A, S03); thêm lời hứa đêm cuối ở S01 để tiêu đề "lời hứa" có nghĩa và kết True có điểm tựa; thêm câu "mai là ngày rời biệt thự" (khớp "đêm trước khi rời đi"); thêm lý do hộp gỗ liên quan tới biệt thự (mẹ Laurent từng làm việc ở đó) và nội dung lá thư (lời nhắn của người cha); thêm "họ đã thức suốt đêm" để mốc đêm → rạng sáng liền mạch.
* Làm rõ vì sao Éléonore chưa biết trước: ở nhánh 1A cô chỉ thấy tên cha mình trên tờ gia phả; ở nhánh 1B cô nghe tên Henri từ Laurent nhưng cho là trùng tên.
* Tên "KB 52" ở hai kết gốc bỏ đi (bản gốc không giải thích). Bỏ khối "Prompt AI" và số giây từng shot.
* Thị trường: bản gốc chỉ ghi "châu Âu"; thẻ nay ghi vùng hồ miền Đông nước Pháp, tiền EUR (đề xuất).

**Sửa logic (vòng kiểm tra):**
* `S03`: câu của Éléonore nhắc "cả hai câu chuyện của chúng ta" sai ở nhánh 1A (Laurent chưa kể gì về cha) → đổi thành câu trung tính (tên cha em nằm trong hộp của mẹ anh).
* `S07_B`: Laurent "đã nhìn tấm ảnh cả chục năm" mâu thuẫn S01/S03 (hộp mới mở đêm nay) → "mẹ nhắc về tấm ảnh cả chục năm".
* `S08_C`: cờ `nghe_ky_uc` chưa được dùng trong nội dung kết True → Éléonore nhắc chuyện cha Laurent bỏ đi (nghe ở S02_B). `S09`: thêm đoạn nối từ bến hồ về biệt thự và chiếc hộp gỗ trống (kết True nhắc hộp mà cảnh chưa có); kết True nay trích lời cha trong thư làm điểm tựa.
* `S08_A`/`S08_B`/`S08_C`: thêm "bước ra bến hồ" nối từ hành lang kính. `S04_A`: "giữa đêm" mâu thuẫn bối cảnh bình minh → "khi đêm gần tàn".

**Thời lượng ước tính (cảnh ~30–40s, kết ~28s):** ngắn nhất ≈ 310s (đường 4A/4B: S01 40 + S02 34 + S03 36 + S04 38 + S05 36 + S06 30 + S07 34 + S08 34 + kết 28) · trung vị ≈ 310s · dài nhất ≈ 340s (đường True, thêm S09 30). Mỗi đường có 4 lựa chọn.

**Kiểm tra tổ hợp cờ ở LỰA CHỌN 4:** (không cờ) → 4A, 4B mở; (`nghe_ky_uc`) → 4A, 4B; (`doc_het_thu`) → 4A, 4B; (cả hai) → 4A, 4B, 4C. Mọi tổ hợp có ≥ 2 lựa chọn mở; cả 3 kết tới được từ S01.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 — S07_A/S07_B khác cảnh và cảm xúc nhưng không đặt/đọc cờ, không đổi kết cục; chủ yếu dựng nhịp trước lựa chọn chia tay. Kế tiếp là LỰA CHỌN 1: chỉ ảnh hưởng kết qua cờ `nghe_ky_uc`.

# KỊCH BẢN PHÂN NHÁNH — BỨC THƯ KHÔNG GỬI Ở GA CUỐI (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `buc_thu_khong_gui_o_ga_cuoi.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Marseille, Pháp (đề xuất; bản gốc chỉ ghi "thành phố cảng châu Âu") · tiền EUR · tên nhân vật Pháp (Claire, Mathieu) |
| Thể loại · cơ chế | Tình cảm châu Âu – Tái ngộ & lời hứa dang dở – Twist lý do rời đi · Claire gặp lại Mathieu sau bốn năm; cái giá của lựa chọn là tin hay không tin một sự thật đến muộn, và hỏi hay không hỏi khi người kia đã hứa im lặng |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng triển lãm nhỏ bên sông, chiều muộn mưa nhẹ (S01, S02) · B: Hành lang kính nhìn ra sông lúc chạng vạng (S03) · C: Bến sông và sân ga cuối, đêm rồi rạng sáng (S04–S06) |
| Nhân vật | `claire` Claire (áo khoác dạ dài xám tro/kem nhạt, khăn len mỏng, vali nhỏ) · `mathieu` Mathieu (họa sĩ, sơ mi tối màu xắn tay, áo len/vest trầm, tay vương vệt màu vẽ) |
| Cờ | `biet_thoa_thuan=true` · **BIẾT THỎA THUẬN**: Claire đã thấy tờ thỏa thuận mà cha cô ép Mathieu ký — đặt ở 2A hoặc 4A, đọc ở 5A và ở nút kiểm tra sau 5C — gợi ý khóa: "Em chưa biết vì sao anh đi" / "Claire has not seen the agreement" <br> `da_doc_thu=true` · **ĐÃ ĐỌC THƯ**: Claire đã đọc bốn lá thư Mathieu chưa gửi — đặt ở 2B hoặc 3A, đọc ở 5A — gợi ý khóa: "Em chưa đọc thư của anh" / "Claire has not read the letters" |
| Cờ là gì? | BIẾT THỎA THUẬN = Claire biết sự thật về lý do Mathieu rời đi. ĐÃ ĐỌC THƯ = Claire biết anh đã yêu cô suốt bốn năm. Muốn ở lại bên nhau, cô cần cả hai: hiểu vì sao anh đi và tin anh còn yêu |
| Kết cục | `END_MOI_TINH_DUOC_VIET_TIEP` (True, cần cả hai cờ, chọn 5A) · `END_LO_HEN_MOT_DOI` (Bad, biết thỏa thuận mà vẫn lên tàu) · `END_HEN_MOT_MUA_SAU` (Bittersweet, chọn 5B) · `END_BUC_THU_KHONG_GUI` (Bad, lên tàu khi chưa biết thỏa thuận) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Phòng triển lãm bên sông, Claire gặp lại Mathieu sau bốn năm"] --> C1{"LỰA CHỌN 1: Claire đối diện Mathieu thế nào?"}
    C1 -->|"1A · Bước tới giá vẽ, đòi lời giải thích"| S02_A["S02_A · A: Bên giá vẽ, Mathieu kể đêm chờ ở ga"]
    C1 -->|"1B · Lùi về băng ghế, giữ khoảng cách"| S02_B["S02_B · A: Bên băng ghế, Mathieu đẩy hộp thư chưa gửi ra mép bệ"]
    S02_A --> C2{"LỰA CHỌN 2: hộp thư và phong bì cũ"}
    S02_B --> C2
    C2 -->|"2A · Hỏi vì sao anh im lặng bốn năm (đi 1A: cô đã kể chuyện cha; đi 1B: chưa nói gì) (đặt cờ BIẾT THỎA THUẬN)"| S03_A["S03_A · B: Hành lang kính, Mathieu đưa tờ thỏa thuận"]
    C2 -->|"2B · Lặng lẽ mở hộp, đọc thư (đặt cờ ĐÃ ĐỌC THƯ)"| S03_B["S03_B · B: Hành lang kính, Claire đọc thư, Mathieu đứng xa"]
    S03_A --> C3{"LỰA CHỌN 3: sau khi biết thỏa thuận"}
    S03_B --> C4{"LỰA CHỌN 4: sau khi đọc thư"}
    C3 -->|"3A · Xin đọc cả bốn lá thư (đặt cờ ĐÃ ĐỌC THƯ)"| S04["S04 · C: Bến sông ban đêm, mưa tạnh, chuyến sớm sáu giờ mười"]
    C3 -->|"3B · Trả lại tờ thỏa thuận, xin một đêm để nghĩ"| S04
    C4 -->|"4A · Hỏi anh vì sao đi, xem tờ thỏa thuận (đặt cờ BIẾT THỎA THUẬN)"| S04
    C4 -->|"4B · Gấp thư lại, không hỏi gì"| S04
    S04 --> S05["S05 · C: Sân ga cuối lúc rạng sáng, Mathieu mang lá thư thứ năm"]
    S05 --> C5{"LỰA CHỌN 5: ở lại hay lên tàu?"}
    C5 -->|"5A · Nắm tay Mathieu, ở lại (cần cờ BIẾT THỎA THUẬN: đi 2A hoặc 4A; và cờ ĐÃ ĐỌC THƯ: đi 2B hoặc 3A)"| S06_HAPPY["S06_HAPPY · C: Bến sông nắng sớm, hai người đứng cạnh nhau"]
    C5 -->|"5B · Dán tem lá thư thứ năm, hẹn gặp lại sau một mùa"| S06_SEASON["S06_SEASON · C: Hộp thư đỏ đầu sân ga, Claire gửi lá thư thứ năm, hẹn một mùa sau"]
    C5 -->|"5C · Nói lời tạm biệt lần hai, lên chuyến sớm"| K{"Kiểm tra: đã biết thỏa thuận?"}
    K -->|"Có cờ (đi 2A hoặc 4A)"| S06_BAD["S06_BAD · C: Sân ga mưa lạnh, Claire khuất dần, Mathieu đứng lặng"]
    K -->|"Chưa có cờ"| S06_BLANK["S06_BLANK · C: Toa tàu rời ga, lá thư thứ năm còn trong túi áo Mathieu"]
    S06_HAPPY --> E_H(["ENDING 1 · Mối Tình Được Viết Tiếp"])
    S06_BAD --> E_B(["ENDING 2 · Lỡ Hẹn Một Đời"])
    S06_SEASON --> E_S(["ENDING 3 · Hẹn Một Mùa Sau"])
    S06_BLANK --> E_U(["ENDING 4 · Bức Thư Không Gửi"])
```

### Mở đầu / Tóm tắt

Bốn năm trước, Claire biến mất khỏi thành phố cảng ngay trước đêm hẹn cuối cùng với Mathieu — người họa sĩ trẻ từng hứa sẽ cùng cô đi qua mọi mùa đổi thay. Hôm nay, trong căn phòng triển lãm nhỏ ven sông, Claire — chỉ ghé qua thành phố một đêm, vé tàu sáng mai trong túi áo — tình cờ đứng trước bức tranh dang dở mang tên cô, đúng lúc Mathieu bước vào sau nhiều năm im lặng.

**Twist cốt lõi:** Mathieu không bỏ rơi Claire vì một cuộc hôn nhân môn đăng hộ đối như lời đồn. Cha của Claire đe dọa đóng cửa xưởng và gọi nợ nếu cô bỏ nhà theo một họa sĩ nghèo; Mathieu ký tờ thỏa thuận: rời thành phố, không liên lạc, đứng ra bảo lãnh trả khoản nợ của gia đình cô bằng tiền bán tranh. Anh vẫn đến ga đêm đó vì chưa chịu tin cô sẽ không đến, và suốt bốn năm viết bốn lá thư — mỗi mùa một lá — không dám gửi. Khoản cuối cùng được trả xong tháng trước, nên anh dựng triển lãm này, chờ ngày Claire đủ tự do để tự chọn.

### Tuyến nhân vật

* **Claire:** Áo khoác dạ dáng dài màu xám tro/kem nhạt, khăn len mỏng quàng hờ, ánh mắt vừa chạnh lòng vừa cố giữ lớp vỏ bình thản; khi xúc động ánh nhìn trở nên mềm mại và dễ vỡ.
* **Mathieu:** Áo sơ mi tối màu xắn tay áo gọn gàng khoác áo len/vest trầm, dáng vẻ điềm tĩnh, đôi tay vương chút vệt màu vẽ, ánh mắt sâu lắng và chất chứa nỗi niềm chưa nguôi.

### S01 · Phòng triển lãm nhỏ bên sông — Chiều muộn mưa nhẹ (≈35s)

**Bối cảnh & neo không gian:** Phòng triển lãm có tường gạch sáng/vữa trắng cũ, khung cửa sổ kính cao nhìn ra mặt sông mưa lất phất, giá vẽ đặt bức tranh dang dở ở trung tâm, băng ghế gỗ dài gần cửa ra vào (chiếc vali nhỏ của Claire đặt cạnh). Bệ đá cạnh giá vẽ có một phong bì chưa dán tem và một hộp gỗ nhỏ đựng bốn phong bì ghi "Gửi Claire — Xuân / Hạ / Thu / Đông".

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa xám xanh dịu bên ngoài hòa với đèn rọi vàng ấm chiếu lên giá vẽ; tông kem nhạt – xám mưa – vàng đèn tạo không khí hoài niệm, lắng đọng.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng triển lãm yên tĩnh giữa chiều mưa; Claire đứng trước bức tranh dang dở, Mathieu bước qua khung cửa sau lưng cô.

**Shot 2 (7s · Trung cảnh):** Mathieu khựng lại khi nhận ra Claire; cô quay đầu lại, khoảng lặng kéo dài giữa tiếng mưa gõ nhẹ lên kính.

**Shot 3 (6s · Cận cảnh):** Nét cọ còn dở trên bức tranh, gương mặt người trong tranh chưa vẽ đôi mắt; trên bệ gần giá vẽ là chiếc phong bì chưa dán tem và hộp gỗ nhỏ với bốn phong bì xếp theo mùa.

**Shot 4 (5s · Trung cảnh):** Claire siết quai chiếc vali nhỏ cạnh băng ghế; tấm vé tàu chuyến sáu giờ mười sáng mai nhô khỏi túi áo khoác.

**Shot 5 (11s · Cận mặt & thoại):**

**CLAIRE:** "Bốn năm... anh quay lại đây chỉ để trưng bày những điều đã cũ sao, Mathieu?"

**MATHIEU:** "Tôi chưa bao giờ dỡ bức tranh này xuống. Chỉ là chưa có ai đủ kiên nhẫn để nghe phần còn lại."

**[LỰA CHỌN 1: Claire đối diện Mathieu thế nào?]**

* **1A** · Bước tới giá vẽ, giữ ánh mắt nhìn thẳng vào Mathieu để đòi một lời giải thích rõ ràng. → `S02_A`
* **1B** · Lùi nửa bước về phía băng ghế gỗ, cố tỏ ra dửng dưng như người xa lạ. → `S02_B`

### S02_A · Bên giá vẽ — Mathieu kể đêm chờ ở ga (≈35s)

**Bối cảnh & neo không gian:** Claire đứng đối diện Mathieu cạnh giá vẽ; bệ đá với phong bì và hộp gỗ ở giữa hai người, khung cửa sổ sông mưa phía sau.

**Ánh sáng & màu sắc:** Đèn rọi vàng ấm chiếu rõ gương mặt hai nhân vật khi chiều sụp tối nhanh hơn ngoài ô kính.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Mathieu cầm chiếc phong bì chưa gửi đặt lên bệ cạnh giá vẽ, ánh mắt nhìn Claire đầy day dứt.

**Shot 2 (6s · Cận cảnh):** Gương mặt Claire thoáng dao động khi nhận ra nét chữ quen thuộc của chính mình trên phong bì: tấm thư hẹn năm xưa, "Ga cuối, mười một giờ đêm. Em sẽ đến."

**Shot 3 (5s · Trung cảnh):** Mathieu không bước tới ép buộc; bàn tay vương màu vẽ đặt khẽ lên nắp hộp gỗ, đứng yên chờ phản ứng của Claire.

**Shot 4 (17s · Cận mặt & thoại):**

**CLAIRE:** "Ai cũng nói anh bỏ đi để cưới một cô gái môn đăng hộ đối."

**MATHIEU:** "Đêm đó tôi đã chờ ở ga tàu đến khi chuyến cuối rời đi. Người không xuất hiện là em, Claire."

**CLAIRE:** "Vì cha tôi nói rằng nếu tôi bước lên chuyến tàu đó, gia đình tôi sẽ sụp đổ ngay sáng hôm sau..."

### S02_B · Bên băng ghế — Mathieu đẩy hộp thư ra mép bệ (≈35s)

**Bối cảnh & neo không gian:** Claire ngồi mép băng ghế gỗ cạnh vali, xa giá vẽ năm bước chân; bệ đá đặt phong bì và hộp gỗ nằm giữa họ.

**Ánh sáng & màu sắc:** Đèn rọi vàng chỉ chạm tới nửa gương mặt Claire, nửa còn lại chìm trong xám mưa từ cửa sổ.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Khoảng cách giữa hai người xa hơn; Mathieu đứng yên cạnh giá vẽ, không bước tới.

**Shot 2 (6s · Trung cảnh):** Mathieu lặng lẽ đẩy chiếc hộp gỗ ra mép bệ về phía cô, bàn tay vương màu vẽ dừng lại sát cạnh hộp.

**Shot 3 (5s · Cận cảnh):** Claire liếc chiếc phong bì chưa dán tem bên cạnh — nét chữ của chính mình, tấm thư hẹn năm xưa — rồi quay mặt đi.

**Shot 4 (17s · Cận mặt & thoại):**

**MATHIEU:** "Đêm đó anh đã chờ ở ga đến khi chuyến cuối rời đi. Anh không trách em."

**CLAIRE:** "Không trách? Ai cũng nói anh bỏ đi để cưới một cô gái môn đăng hộ đối. Anh đâu cần ai chờ."

**MATHIEU:** "Có những điều anh không được phép tự mình nói ra. Nhưng chúng nằm cả trong cái hộp kia."

**[LỰA CHỌN 2: hộp thư và phong bì cũ]**

* **2A** · Hỏi thẳng vì sao anh im lặng suốt bốn năm. → `S03_A` (đặt cờ BIẾT THỎA THUẬN: Mathieu đưa tờ thỏa thuận)
* **2B** · Lặng lẽ mở hộp gỗ, đọc thư trước khi nói gì. → `S03_B` (đặt cờ ĐÃ ĐỌC THƯ)

### S03_A · TWIST SỰ THẬT BỐN NĂM TRƯỚC — Hành lang kính, Mathieu đưa tờ thỏa thuận (≈40s)

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ sông khi đèn ven bờ bật sáng dịu, khung cửa mở ra phòng triển lãm phía sau; trên lan can kính đặt hộp gỗ Mathieu mang theo.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm từ hành lang hòa với sắc xanh tím chạng vạng trên mặt sông, đẩy cảm xúc lên đỉnh điểm.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Mathieu bước ra hành lang cùng Claire, đưa tờ thỏa thuận bốn năm trước có chữ ký của cha cô và của chính anh.

**Shot 2 (9s · Cận cảnh):** Claire đọc từng điều khoản: Mathieu rời thành phố, không liên lạc, đứng ra bảo lãnh khoản nợ của gia đình cô để cha cô không đóng cửa xưởng. Ánh mắt cô ngỡ ngàng khi nhận ra người cô từng trách móc chưa từng quay lưng với lời hứa.

**Shot 3 (17s · Cận mặt & thoại):**

**MATHIEU:** "Lời đồn về một cô gái môn đăng hộ đối là do cha em tung ra, để em thôi chờ anh."

**MATHIEU:** "Tôi rời đi không phải vì hết yêu. Tôi rời đi để em có thể đứng vững mà không mang theo mặc cảm nợ nần."

**CLAIRE:** "Vậy còn bức tranh này... tại sao anh vẫn giữ nó đến hôm nay?"

**Shot 4 (7s · Lia máy ngang):** Mathieu dừng lại bên lan can kính, nhìn hộp gỗ rồi nhìn Claire, chờ cô quyết định.

**[LỰA CHỌN 3: sau khi biết thỏa thuận]**

* **3A** · Xin Mathieu cho đọc cả bốn lá thư trong hộp. → `S04` (đặt cờ ĐÃ ĐỌC THƯ)
* **3B** · Trả lại tờ thỏa thuận, nói em cần một đêm để nghĩ. → `S04`

### S03_B · Hành lang kính — Claire đọc thư, Mathieu đứng xa (≈40s)

**Bối cảnh & neo không gian:** Cùng hành lang kính; Claire ngồi ở băng ghế dọc lan can, hộp gỗ mở trên đầu gối; Mathieu đứng ở cuối hành lang, gần khung cửa, không bước lại.

**Ánh sáng & màu sắc:** Đèn vàng ấm rọi lên trang giấy; khoảng tối xanh tím giữa hai người kéo dài như một hàng rào.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Claire mang hộp ra hành lang, ngồi xuống đọc lá "Xuân"; Mathieu đứng xa cuối hành lang.

**Shot 2 (10s · Cận cảnh):** Những dòng chữ lướt qua: "Anh vẫn vẽ đôi mắt em mỗi đêm"; lá "Đông" viết: "Có điều anh không nói được. Nếu em hỏi, anh sẽ trả lời." Ngón tay Claire run nhẹ trên trang giấy.

**Shot 3 (17s · Cận mặt & thoại):**

**MATHIEU:** "Tôi rời đi không phải vì hết yêu."

**CLAIRE:** "Vậy còn bức tranh này... tại sao anh vẫn giữ nó đến hôm nay?"

**MATHIEU:** "Vì anh hứa sẽ vẽ nốt khi em đủ tự do. Còn lý do anh đi... anh chỉ nói khi em hỏi."

**Shot 4 (7s · Lia máy ngang):** Mathieu dừng lại bên lan can kính, ánh nhìn hướng về Claire chờ đợi.

**[LỰA CHỌN 4: sau khi đọc thư]**

* **4A** · Hỏi anh vì sao lại đi, đòi xem tờ thỏa thuận (Mathieu đưa ra). → `S04` (đặt cờ BIẾT THỎA THUẬN)
* **4B** · Gấp thư lại, không hỏi gì. → `S04`

### S04 · Bến sông ban đêm — Mưa tạnh (≈35s)

**Bối cảnh & neo không gian:** Lan can đá bên bến sông sau khi triển lãm đóng cửa, mặt nước đen lấp lánh đèn bờ; ga cuối nằm cách đó vài trăm bước, đồng hồ ga hiện mười một giờ.

**Ánh sáng & màu sắc:** Ánh đèn bờ vàng nhạt trên đá ướt, bầu trời quang dần sau mưa.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Hai bóng người đi chậm dọc bến sông; tiếng mưa cuối cùng nhỏ giọt từ mái hiên.

**Shot 2 (7s · Cận cảnh):** Claire kéo vali đi chậm, tay còn giữ thứ cô vừa đọc (đi 3A: bốn lá thư; đi 4A: tờ thỏa thuận; đi 3B/4B: tay trống, cô đã trả hoặc gấp lại); tấm vé sáu giờ mười trong túi áo khẽ lộ ra.

**Shot 3 (7s · Trung cảnh):** Mathieu đứng cách cô một bước, cố tình không chạm vào cô.

**Shot 4 (14s · Cận mặt & thoại):**

**MATHIEU:** "Chuyến sớm nhất sáng mai là sáu giờ mười. Dù em chọn gì, anh vẫn sẽ đứng ở đó."

**CLAIRE:** "Anh đã đứng ở ga đêm đó một lần rồi. Một lần là đủ cho cả đời."

### S05 · Sân ga cuối — Rạng sáng, lá thư thứ năm (≈35s)

**Bối cảnh & neo không gian:** Sau một đêm gần như không ngủ, Claire ra sân ga cuối nhỏ cạnh bến sông, đồng hồ ga chỉ năm giờ năm mươi; tàu sáu giờ mười đã vào đường ray; đầu sân ga có một hộp thư đỏ. Claire kéo vali; Mathieu đến sau với một phong bì mới.

**Ánh sáng & màu sắc:** Sương mỏng xám bạc, sắc vàng đầu tiên của bình minh ở phía sông.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Sân ga vắng; Claire đứng cạnh vali dưới đồng hồ ga, tàu đã mở cửa.

**Shot 2 (7s · Trung cảnh):** Mathieu chạy chậm tới, hơi thở bốc khói, tay cầm một phong bì còn thơm mùi mực mới.

**Shot 3 (6s · Cận cảnh):** Phong bì ghi "Gửi Claire — Hôm nay", chưa dán tem; Claire nhìn nó rồi nhìn cánh cửa toa tàu.

**Shot 4 (15s · Cận mặt & thoại):**

**MATHIEU:** "Lá thứ năm anh viết đêm qua. Gửi hay không, em quyết định."

**CLAIRE:** "Lần này em sẽ không để ai quyết định thay em."

**[LỰA CHỌN 5: ở lại hay lên tàu?]**

* **5A** · Nắm tay Mathieu và ở lại. → `S06_HAPPY` *(cần cờ BIẾT THỎA THUẬN: đi 2A hoặc 4A; và cờ ĐÃ ĐỌC THƯ: đi 2B hoặc 3A; locked: "Em chưa đủ hiểu để ở lại")*
* **5B** · Dán tem lá thư thứ năm, tự bỏ vào hộp thư đỏ, hẹn gặp lại sau một mùa. → `S06_SEASON`
* **5C** · Nói lời tạm biệt lần thứ hai, lên chuyến sớm. → Kiểm tra: đã biết thỏa thuận (đi 2A hoặc 4A)? Có → `S06_BAD`; chưa → `S06_BLANK`

### S06_HAPPY · Nắng sớm trên bến sông — HAPPY ENDING (≈35s)

**Bối cảnh & neo không gian:** Lan can đá bên bờ sông trong ánh nắng ban mai vàng nhạt, mặt nước lấp lánh nhẹ, lá thư thứ năm (đã dán tem) đặt trên lan can, cây cọ Mathieu mang trong túi áo; hai người đi bộ ra lại bến sông sau khi chuyến sáu giờ mười rời ga không có Claire, chiếc vali nằm cạnh lan can.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt ấm áp, rạng rỡ, xóa tan mọi u ám của bốn năm xa cách.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Nắng mai rọi xuống bến sông; Claire và Mathieu cùng đứng bên lan can, tàu sáu giờ mười khuất dần ở xa; Mathieu mở túi lấy cây cọ.

**Shot 2 (7s · Trung cảnh):** Mathieu nắm nhẹ tay Claire, cả hai mỉm cười nhẹ nhõm.

**Shot 3 (7s · Cận cảnh):** Ánh mắt rạng rỡ, ấm áp của Claire nhìn Mathieu; cô cầm cây cọ.

**Shot 4 (13s · Toàn cảnh chậm & thoại):**

**CLAIRE:** "Bức tranh ấy chưa hoàn thành... vì nó đang chờ chúng ta vẽ tiếp phần còn lại."

**MATHIEU:** "Lần này, anh sẽ không để em phải đứng một mình ở ga cuối nữa."

### S06_SEASON · Hộp thư đỏ đầu sân ga — BITTERSWEET (≈30s)

**Bối cảnh & neo không gian:** Hộp thư đỏ ở đầu sân ga, đồng hồ ga năm giờ năm mươi tám, Claire đứng trước cửa toa tàu; bức tranh dang dở không có mặt trong cảnh.

**Ánh sáng & màu sắc:** Ánh bình minh vàng nhạt xuyên sương, ấm nhưng còn lạnh.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** Claire dán tem lên lá thư thứ năm bằng ngón tay run nhẹ, bỏ vào hộp thư đỏ.

**Shot 2 (7s · Cận cảnh):** Mathieu nhìn lá thư rơi vào hộp, nụ cười lẫn nước mắt.

**Shot 3 (15s · Toàn cảnh chậm & thoại):**

**CLAIRE:** "Lần này lá thư có tem. Mùa xuân tới, em sẽ đến ga này — bằng một chuyến tàu đúng giờ."

**MATHIEU:** "Anh sẽ vẽ nốt đôi mắt trước khi em tới."

### S06_BAD · Sân ga mưa lạnh — BAD ENDING (≈35s)

**Bối cảnh & neo không gian:** Sân ga cuối khi mưa sớm đổ trở lại, mặt đường ray xám lạnh, đồng hồ ga chỉ sáu giờ mười, đèn hành lang kính phía xa hắt ánh nhạt.

**Ánh sáng & màu sắc:** Ánh sáng sớm xanh xám lạnh lẽo, trầm buồn, đẩy cảm giác mất mát lên cao trào.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Mưa rơi trên sân ga; Claire bước lên toa, cánh cửa khép lại; Mathieu đứng lặng một mình.

**Shot 2 (7s · Trung cảnh):** Mathieu nhìn theo bóng Claire khuất dần qua ô cửa kính nhòe mưa.

**Shot 3 (6s · Cận cảnh):** Ánh mắt buồn bã, bất lực của Mathieu.

**Shot 4 (14s · Toàn cảnh chậm & thoại):**

**CLAIRE:** "Có những sự thật đến muộn... chỉ đủ để khiến ta biết mình đã đánh mất điều gì."

**MATHIEU:** "Anh vẫn giữ bức tranh... nhưng người trong tranh đã đi xa khỏi tầm với rồi."

### S06_BLANK · Toa tàu rời ga — BAD ENDING (≈35s)

**Bối cảnh & neo không gian:** Sân ga cuối lúc sáu giờ mười, tàu từ từ chuyển bánh; lá thư thứ năm còn nằm trong túi áo Mathieu; hộp gỗ bốn lá thư ở trong vali Claire.

**Ánh sáng & màu sắc:** Sương xám bạc, ánh bình minh bị mây che, không có nắng.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Claire ngồi sau ô cửa toa, tay đặt lên hộp gỗ; tàu rời ga.

**Shot 2 (7s · Trung cảnh):** Mathieu đứng trên sân ga, giữ đúng lời hứa chỉ nói khi được hỏi — không gọi, không chạy theo.

**Shot 3 (6s · Cận cảnh):** Tay Mathieu vuốt lên phong bì thứ năm trong túi áo rồi buông xuống.

**Shot 4 (14s · Toàn cảnh chậm & thoại):**

**CLAIRE:** "Em đã đọc hết thư của anh... mà vẫn không biết vì sao anh đi."

**MATHIEU** *(chỉ nói với chính mình)*: "Giá mà em hỏi."

### CÁC KẾT CỤC

#### END_MOI_TINH_DUOC_VIET_TIEP · ENDING 1 – Mối Tình Được Viết Tiếp *(True / Happy)*

*Cách đạt:* `S05` → chọn 5A, cần cả cờ BIẾT THỎA THUẬN (đi 2A hoặc 4A) và cờ ĐÃ ĐỌC THƯ (đi 2B hoặc 3A) → `S06_HAPPY`. *Gợi ý chơi lại:* từ `S03_A`/`S03_B`, đi nhánh còn lại để nhặt đủ hai cờ.

**Lời dẫn (VO / Dòng kết):** "Bốn năm có thể làm nhòa đi nhiều thứ, nhưng không thể xóa được người đã đứng chờ ở nơi cũ."

#### END_LO_HEN_MOT_DOI · ENDING 2 – Lỡ Hẹn Một Đời *(Bad)*

*Cách đạt:* `S05` → chọn 5C khi đã có cờ BIẾT THỎA THUẬN (đi 2A hoặc 4A) → `S06_BAD`. *Gợi ý chơi lại:* từ `S05`, chọn 5B (hoặc 5A nếu đã đủ hai cờ).

**Lời dẫn (VO / Dòng kết):** "Không phải mọi cuộc tái ngộ đều được viết tiếp; đôi khi, gặp lại chỉ để khép lại một lời hẹn không bao giờ thành."

#### END_HEN_MOT_MUA_SAU · ENDING 3 – Hẹn Một Mùa Sau *(Bittersweet)*

*Cách đạt:* `S05` → chọn 5B (mở với mọi tổ hợp cờ) → `S06_SEASON`. *Gợi ý chơi lại:* lấy đủ hai cờ rồi chọn 5A.

**Lời dẫn (VO / Dòng kết):** "Có những lời hứa không cần được giữ ngay, chỉ cần được gửi đi."

#### END_BUC_THU_KHONG_GUI · ENDING 4 – Bức Thư Không Gửi *(Bad)*

*Cách đạt:* `S05` → chọn 5C khi chưa có cờ BIẾT THỎA THUẬN (chỉ có cờ ĐÃ ĐỌC THƯ; đi 2B → 4B) → `S06_BLANK`. *Gợi ý chơi lại:* từ `S03_B`, chọn 4A để hỏi.

**Lời dẫn (VO / Dòng kết):** "Có những lá thư viết xong chỉ để nằm lại trong túi áo người viết."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**

* Thêm 2 cờ `biet_thoa_thuan` (2A, 4A) và `da_doc_thu` (2B, 3A), đọc ở 5A (cần cả hai) và nút kiểm tra sau 5C. 1A/1B vẫn rẽ sang `S02_A`/`S02_B` khác nhau (khác vị trí, khác thoại), 2A/2B rẽ sang `S03_A`/`S03_B` khác nhau và đặt hai cờ khác nhau.
* Thêm `C3`/`C4` (3A/3B, 4A/4B): lần thứ hai để nhặt cờ còn thiếu; thêm cảnh `S04` (bến sông đêm) và `S05` (sân ga rạng sáng), đường chơi 6 cảnh thay vì 4.
* Sửa mốc thời gian: bản gốc cho S04_BAD là "chiều mưa" sau tối hành lang — nay cả bốn kết đều diễn ra sáng hôm sau ở bến sông/sân ga, tàu sáu giờ mười được đặt từ `S01` (vali và vé).
* Thêm đạo cụ đặt trước khi dùng: hộp gỗ bốn lá thư (trả lời "những lá thư chưa gửi" của twist), tờ thỏa thuận (nội dung nói rõ: bảo lãnh nợ, rời thành phố, không liên lạc), phong bì trên bệ là thư hẹn Claire tự viết bốn năm trước, lời đồn "môn đăng hộ đối" được nói thành lời ở `S02_A`/`S02_B` và được giải thích ở `S03_A`.
* Thoại theo nhánh: `S02_B` có thoại riêng, thoại `S03_B` chỉ có nửa đầu của câu "Tôi rời đi…" (nửa sau nằm ở `S03_A`), vì Mathieu chỉ nói lý do khi Claire hỏi.
* Cổng 3A/Happy của bản gốc nay cần hiểu sự thật và tin tình yêu (hai cờ); bản gốc cho phép chọn Happy ngay cả khi 2B "khoảng cách vẫn căng cứng".
* Thêm 2 kết: `END_HEN_MOT_MUA_SAU` (Bittersweet, 5B) và `END_BUC_THU_KHONG_GUI` (Bad, lên tàu khi chưa biết thỏa thuận). Thoại kết `END_LO_HEN_MOT_DOI` giữ nguyên, giờ chỉ đúng với người chơi đã biết thỏa thuận. Thêm thẻ thị trường Marseille/EUR (bản gốc chưa ghi).
* Bỏ phần "Prompt AI" và điểm kết dùng chung 4 cảnh × 25s của bản gốc.

**Thời lượng ước tính theo đường:** ngắn nhất ≈ 210s (kết 5B, 6 cảnh: 35+35+40+35+35+30); trung vị ≈ 215s; dài nhất ≈ 220s (kết 5A/5C, cảnh cuối 35s). Thấp hơn mục tiêu trung vị 240–300s vì đây là truyện hai nhân vật, một vị trí xoay quanh hộp thư; chưa thêm cảnh phụ để khỏi kéo dài.

**Điểm lệch:** chỉ 1 cờ (`biet_thoa_thuan`) được đọc ở nút kiểm tra; cờ `da_doc_thu` chỉ được đọc ở 5A. Tổ hợp "không có cờ nào" không thể đạt tới `S05`.

**Lựa chọn yếu nhất:** LỰA CHỌN 1 (1A/1B) chỉ đổi cảnh `S02`, không đổi cờ hay kết;  LỰA CHỌN 3 (3A/3B) và LỰA CHỌN 4 (4A/4B): cả hai nhánh đều rẽ về cùng `S04`, chỉ khác ở cờ nhặt thêm.

**Sửa logic (vòng kiểm tra):**

* `S01`: thêm chi tiết bức tranh chưa vẽ đôi mắt, để câu "vẽ nốt đôi mắt" ở `S06_SEASON` có nguồn trên mọi đường.
* `S04`: bỏ "những gì cô vừa nhận từ anh" (sai với 3B/4B, cô không nhận gì); thay bằng câu tách theo 3A/4A/3B/4B.
* `S05`: thêm câu nối đêm 11 giờ sang 5 giờ 50 sáng.
* `S06_HAPPY`: nối từ sân ga ra lại bến sông, bỏ "bàn nhỏ" vô căn cứ, đổi "Bức tranh này" thành "Bức tranh ấy" (tranh ở phòng triển lãm, không có mặt ở bến sông).
* Sơ đồ `S06_SEASON`: bỏ "tiễn chuyến tàu một mình" (Mathieu có mặt); bullet 5B khớp cảnh (Claire tự bỏ thư vào hộp).
* `4A`: ghi rõ Mathieu đưa tờ thỏa thuận; gợi ý chơi lại của `END_LO_HEN_MOT_DOI` không còn gợi 5A khi 5A đang khóa.
* Đã rà mọi tổ hợp cờ ở `S05`: không có tổ hợp nào chỉ còn một lựa chọn; 4 kết đều đạt được. Chưa sửa: Mathieu xưng "Tôi" (S01, S02_A, S03) lẫn "anh" (S02_B, S04–S06), vì bản gốc đã lẫn.

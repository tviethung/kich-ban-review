# MẸ CHỒNG CAY NGHIỆT TRỌNG SINH THÀNH NÀNG TIÊN CÁ — PHẦN 3: NÓI THẲNG VỚI VUA BIỂN

| Thẻ phần | |
|---|---|
| Tập game | chưa chuyển · đề xuất 1 tập game · 20 hậu kỳ (17 cảnh + 3 kết) |
| Vào từ | Phần 1 `S07`, lựa chọn "Nói thẳng: con không phải Ariel" → `S01` của phần này (nối từ cảnh Vua quay đi nửa người, Ariel cầm vỏ sò tay trái). Mang theo cờ `ghe_co_van` nếu ở Phần 1 đã hỏi miếng san hô vàng ở thắt lưng Vua |
| Thị trường | Việt Nam (phòng khách bà Hạnh, không dùng ở phần này) + vương quốc biển hư cấu · tiếng Việt · fantasy hài 2.5D semi-realistic CG 9:16 |
| Thể loại · cơ chế | Fantasy hài xuyên không · bà mẹ chồng 53 tuổi trong thân tiên cá 16 tuổi chọn nói thẳng với ông Vua cấm đoán: kể tội, chứng minh bằng chính truyện cổ tích rồi chọn cách thuyết phục. Cái giá: càng nói thẳng càng phải gánh trách nhiệm của người được nghe |
| Chế độ trạng thái | free · 1 cờ mang từ Phần 1 (`ghe_co_van`), phần này không đặt cờ mới |
| Bối cảnh chính | B02: Điện san hô (sàn đá ngọc lam, hoa văn tròn đã tắt) · B03: Phòng học san hô · B04: Hang Phù thủy biển · B05: Vịnh cát và trạm cứu hộ |
| Nhân vật | Ariel (thân xác 16 tuổi, ý thức bà Hạnh 53 tuổi; thoại giọng trẻ, VO giọng Hạnh, VO ký ức Ariel chỉ là tiếng vọng) · Vua Biển (~55 tuổi, râu bạc, đinh ba tay phải) · Ursula (phù thủy biển, 8 xúc tu tím) · Hoàng tử (20 tuổi, áo khoác navy viền vàng, luôn đứng trên bậc đá hoặc cát khô) · ba chị em Coral, Nacre, Mira (nhóm vai phụ, không quá hai người có tên trong cùng một khung) — chi tiết ở bộ thiết lập nguồn |
| Cờ là gì? | Một ghi nhớ đúng/sai game tự giữ giùm bạn. Ở Phần 1, nếu bạn đã hỏi Vua về miếng san hô vàng ở thắt lưng ông, game ghi lại rằng bạn biết ghế cố vấn của Vua bỏ trống mười năm. Đến LỰA CHỌN 7 ở phần này, ghi nhớ đó mới mở phương án xin làm cố vấn thử. Chưa có thì phương án đó bị khóa kèm một gợi ý, hai phương án còn lại vẫn mở |
| Cờ | `ghe_co_van` (GHẾ CỐ VẤN) `=true`: đặt ở Phần 1 (hỏi miếng san hô vàng ở thắt lưng Vua), đọc ở 7A — gợi ý khóa: "Bạn chưa biết ghế cố vấn của Vua bỏ trống mười năm." / "You don't know the king's adviser seat has been empty for ten years." |
| Kết cục | `END_CO_VAN_TOI_CAO` (True, cần cờ GHẾ CỐ VẤN) · `END_LEN_BO_24_GIO` (Bittersweet) · `END_HOANG_TU_BI_DAY` (Bittersweet, tự nhận lỗi) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · B02: Con không phải Ariel thật · nhạc tắt · Vua sững sờ"] --> C6{"LỰA CHỌN 6: Vua sững sờ. Nói tiếp kiểu gì?"}
    C6 -->|"6A · Kể tội như họp gia đình"| S02_A["S02_A · B02: ba điều thấy trong mười phút · Cha cấm hết thì con vẫn lén đi"]
    C6 -->|"6B · Hạ giọng hỏi: đêm qua con bé nói gì với ông?"| S02_B["S02_B · B02: Vua thú nhận đã bơi đi lúc con nói dở · tiếng vọng"]
    S02_A --> S03["S03 · B02: ba chị em nhìn nhau · Nếu thật, nói cho ta cách chứng minh"]
    S02_B --> S03
    S03 --> S04["S04 · B02: kể trước truyện cổ tích · đúng khế ước cũ Vua giấu · ba điều"]
    S04 --> S05["S05 · B02: Hay con bị Ursula yểm phép? · Ariel hạ ba ngón tay"]
    S05 --> C7{"LỰA CHỌN 7: Giải thích, tìm phù thủy, hay xem hoàng tử?"}
    C7 -->|"7A · Giải thích bình tĩnh, xin làm cố vấn thử (cần cờ GHẾ CỐ VẤN, mang từ Phần 1)"| S06_A["S06_A · B02: Cho con thử một buổi học · Vua trao san hô vàng"]
    C7 -->|"7B · Nhờ Vua đưa tới Phù thủy"| S06_B["S06_B · B02 → hang: hành lang tím · Kiểm tra xem nó có bị yểm phép không"]
    C7 -->|"7C · Nhân lúc Vua choáng, bơi đi tìm hoàng tử"| S06_C["S06_C · B02 → B05: Ariel! Khoan đã! · sóng dạt vào đá cứu hộ"]
    S06_A --> S07_A["S07_A · B03: mẫu hợp đồng an toàn · dạy đi thì phải biết đường về"]
    S07_A --> S08_A["S08_A · B03 → B05: gọi trạm cứu hộ · bơi lên vịnh"]
    S08_A --> S09_A["S09_A · B05: Cậu không phải ứng viên con rể · phao buộc chặt"]
    S09_A --> E_CO_VAN(["TRUE ENDING · Cố Vấn Tối Cao"])
    S06_B --> S07_B["S07_B · B04: dấu P12 không sáng · Ta bán chân, không bán vé"]
    S07_B --> S08_B["S08_B · B04: mười viên → bảy viên · Vua trả phí thử"]
    S08_B --> S09_B["S09_B · B04: ký · chime · cổng tím · Chân chỉ hiện ở nước nông"]
    S09_B --> E_LEN_BO(["ENDING · Bị Đưa Đến Phù Thủy"])
    S06_C --> S07_C["S07_C · B05: hoàng tử đưa tay rồi bỏ đi · Nàng ổn rồi chứ?"]
    S07_C --> S08_C["S08_C · B05: phỏng vấn hoàng tử · tháo phao · Ta sẽ sửa"]
    S08_C --> E_HOANG_TU(["ENDING · Hoàng Tử Bị Dạy"])
```

---

### S01 · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (MỞ ĐẦU PHẦN 3) (~34s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (nhóm vai phụ, ló ở lối phải) · **Đạo cụ neo:** vỏ sò, đinh ba

Nối từ cảnh trước: Vua vừa quay đi nửa người, dặn quân chuyện gọi Ursula lên hỏi tội; Ariel giữ vỏ sò bên tay trái, lược xà cừ cài thắt lưng phải; hoa văn tròn dưới sàn đá ngọc lam đã tắt. Ở lối phải, Nacre còn đang ngó ra.

VO Hạnh: "Vòng vo mệt lắm. Nói thẳng một lần cho xong."

Ariel đặt tay phải lên ngực, nói như mở đầu một cuộc họp gia đình.

Ariel: "Con không phải Ariel thật. Con là mẹ chồng từ thế giới khác."

Tiếng nước ngưng một nhịp. Vua quay phắt lại, nắm chặt đinh ba; mắt mở lớn, nhưng không tiến tới.

Vua Biển: "Con… con nói gì?"

Ariel: "Ông nghe rồi đấy. Và nhân tiện, cách ông nuôi con có vấn đề."

Ở lối phải, ba chị em ngừng nín cười.

**[LỰA CHỌN 6 — Vua sững sờ. Nói tiếp kiểu gì?]**
* **6A (Kể tội như họp gia đình)** → `S02_A`: bà liệt kê ba điều thấy trong mười phút, giọng đều như đọc sổ chợ.
* **6B (Hạ giọng hỏi: đêm qua con bé nói gì với ông?)** → `S02_B`: bà chọn nghe trước khi kể tội; Vua phải tự nói ra điều ông đã làm.

### S02_A · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (~36s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (lối phải, vai phụ) · **Đạo cụ neo:** đinh ba

Ngay sau lựa chọn: Ariel hạ tay khỏi ngực, chỉ về phía lối lớp học mà không rời chỗ, tay trái vẫn giữ vỏ sò. Ở lối phải, Mira thì thào đọc nhẩm câu cha vẫn dặn, như đã nghe cả ngàn lần.

Mira: "…Không ra khỏi vạch đỏ. Lại bắt đầu rồi."

Bà kể những gì vừa thấy trong mười phút, đếm từng ngón tay phải.

Ariel: "Mười phút nay tôi thấy đúng ba chuyện. Một: con bé lén lên mặt nước ba lần một tuần. Hai: ba đứa chị chỉ thuộc mỗi câu 'không ra khỏi vạch đỏ'. Ba: ông trả lời mọi chuyện bằng chữ 'cấm'."

Ariel: "Cha cấm hết thì con vẫn lén đi. Phải dạy cách nhận biết nguy hiểm chứ!"

Vua đứng sững, đinh ba trong tay phải siết chặt, chưa kịp đáp.

→ tiếp tục `S03`.

### S02_B · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (CẢNH MỚI) (~42s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (lối phải, vai phụ) · **Đạo cụ neo:** vỏ sò, hoa văn tròn đã tắt dưới sàn

Ngay sau lựa chọn: Ariel hạ giọng, bơi lại gần nửa nhịp, tay phải rời ngực, vỏ sò vẫn trong tay trái.

Ariel: "Đêm qua con bé nói gì với ông?"

Vua khựng; đinh ba hạ nửa chừng trong tay phải. Ông nhìn sang lối phải, rồi nhìn xuống sàn đá ngọc lam, nơi hoa văn tròn đã tắt. Giọng ông khàn đi.

Vua Biển: "Nó nói được nửa câu. 'Cha nghe con nói đã…' Ta bơi đi."

VO Hạnh: "'Cha nghe con nói đã…' Đúng cái tiếng vọng lúc mình mở mắt. Cùng một câu, bị cắt ngang ở hai đầu."

Bà thấy mình có thể dừng ở đây, nhưng không dừng. Lần này bà không hạ giọng nữa.

Ariel: "Cha cấm hết thì con vẫn lén đi. Phải dạy cách nhận biết nguy hiểm chứ!"

→ tiếp tục `S03`.

### S03 · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (~28s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (lối phải, vai phụ) · **Đạo cụ neo:** đinh ba

Mở trung tính với cả hai đường vào: Vua đứng cách Ariel chừng một mét rưỡi bên trái, đinh ba tay phải; Ariel vỏ sò tay trái. Ở lối phải, ba chị em nhìn nhau: đây đúng là câu cả ba muốn nói mà không dám.

Coral (thì thào): "Điều tụi mình không dám nói."

Vua hạ đinh ba chéo xuống, tay trái mở ra. Ông không tin, nhưng ông bị đánh trúng.

Vua Biển: "Nếu thật, nói cho ta cách chứng minh."

VO Hạnh: "Đòi chứng minh à. Được. Mình có đúng một thứ để trình: mình thuộc cái truyện này."

→ tiếp tục `S04`.

### S04 · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (~38s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (lối phải, vai phụ) · **Đạo cụ neo:** đinh ba, vỏ sò

Bà Hạnh chứng minh bằng thứ duy nhất bà mang theo: bà thuộc cái truyện này. Bà kể trước, giọng đều như đọc sổ chợ.

Ariel: "Một nàng tiên cá đổi giọng lấy chân. Cho ba ngày. Phải được hoàng tử hôn, không thì hóa bọt biển."

Ariel: "Nếu con là Ariel thật, mai con sẽ ký đúng cái giấy đó. Vì một thằng con trai con chưa nói với nó câu nào."

Mặt Vua tái đi. Đó đúng từng điều khoản trong mẫu khế ước cũ, những chi tiết mười năm nay ông chưa kể đủ với ai.

VO Hạnh: "Tái mặt rồi. Vậy là đúng tờ giấy ông đã giấu."

Ariel đưa tay phải lên, đếm từng ngón.

Ariel: "Một: học an toàn. Hai: biết tự quyết. Ba: cha phải chịu nghe."

→ tiếp tục `S05`.

### S05 · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (~32s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (lối phải, vai phụ) · **Đạo cụ neo:** vỏ sò, túi ngọc và miếng san hô vàng ở thắt lưng Vua

Mở từ cuối cảnh trước: Ariel giơ ba ngón tay phải, vỏ sò tay trái. Vua nhíu mày, nhìn vỏ sò trên tay con, rồi nhìn về phía cổng hang bên phải. Ánh mắt Ariel lướt qua thắt lưng ông: một túi lưới đựng ngọc và một miếng san hô vàng khắc sóng.

Vua Biển (thấp giọng): "Những điều khoản đó, ta cấm và giấu mười năm nay. Người ngoài chỉ biết khi đã tới hang."

Vua Biển: "Hay con bị Ursula yểm phép?"

Ariel: "Tôi chưa đặt chân tới hang nào."

Ariel hạ ba ngón tay. Cô liếc về cổng dẫn lên mặt nước, rồi nhìn Vua. Có ba cách để ông bố này tin.

VO Hạnh: "Giải thích tiếp, tìm bà phù thủy, hay kiểm tra thằng hoàng tử?"

**[LỰA CHỌN 7 — Vua nghi bị yểm phép. Giải thích, tìm phù thủy, hay xem hoàng tử?]**
* **7A (Giải thích bình tĩnh, xin làm cố vấn thử)** → `S06_A` · *cần* `ghe_co_van` (mang từ Phần 1) — gợi ý khóa: "Bạn chưa biết ghế cố vấn của Vua bỏ trống mười năm." / "You don't know the king's adviser seat has been empty for ten years.": bà nhắc đúng chiếc ghế bỏ trống để xin một buổi học thử. Ngắn hạn: Vua có phương án thử thay vì nghi ngờ. Dài hạn: Được quyền cải tổ nhưng phải gánh trách nhiệm.
* **7B (Nhờ Vua đưa tới Phù thủy)** → `S06_B`: có Vua làm nhân chứng ngay trong hang Ursula. Ngắn hạn: Có Vua làm nhân chứng đàm phán. Dài hạn: Đổi chân tạm thời phải trả phí và chịu giới hạn thời gian.
* **7C (Nhân lúc Vua choáng, bơi đi tìm hoàng tử)** → `S06_C`: bà tự lên bờ kiểm tra người trên cạn, không báo ai. Ngắn hạn: Tự kiểm tra người trên cạn. Dài hạn: Mạo hiểm mất niềm tin, gặp dòng nước nguy hiểm.

### S06_A · Bối cảnh B02 · NỘI · ĐIỆN SAN HÔ · SÁNG (~32s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (lối phải, vai phụ) · **Đạo cụ neo:** thẻ cố vấn (miếng san hô vàng)

Ngay sau lựa chọn: Ariel không cãi nữa. Tay phải mở lòng bàn tay, bà đổi giọng từ "mẹ chồng" sang "người đi xin việc".

Ariel: "Cho con thử một buổi học. Không hiệu quả, cha cứ dừng."

Ariel: "Ghế cố vấn của cha bỏ trống mười năm rồi. Một buổi thôi."

Vua nhìn thẳng cô rất lâu. Đây là đề xuất đầu tiên trong mười năm mà ông có quyền dừng, nên ông không thấy bị ép. Ông tháo miếng san hô vàng ở thắt lưng, đưa bằng tay trái. Ariel nhận bằng tay phải.

Vua Biển: "Được. Con phụ trách thử."

Ariel: "Vậy mời cả bên trên cạn dự."

Hai cha con bơi qua cửa lớp, ba chị em theo sau; Ariel cầm thẻ cố vấn tay phải, vỏ sò tay trái.

→ tiếp tục `S07_A`.

### S07_A · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~30s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (nhóm vai phụ, Coral cầm bút) · **Đạo cụ neo:** mẫu hợp đồng an toàn P03b, bản đồ

Phòng học sáng xanh ngọc: bàn đá thấp giữa phòng, bản đồ trải ra, sổ trống và bút bên cạnh. Ariel đặt thẻ cố vấn và vỏ sò lên bàn, lấy tờ hợp đồng mẫu từ kệ, đặt cạnh bản đồ và chỉ vào mục "báo người nhà".

Ariel: "Hợp đồng phải rõ. Lên bờ phải có kế hoạch về."

Coral cầm bút ghi. Bà Hạnh dạy đúng cái bà từng cấm.

Ariel: "Không phải 'đừng đi'. Đi thì phải biết đường về, báo ai, bám vào đâu khi sóng lên."

Coral: "Ghi rồi: đường về, người báo, chỗ bám."

Vua đứng nghe, đinh ba hạ thấp.

VO Hạnh: "Dạy đúng cái mình từng cấm. Không phải đừng đi, mà là đi cho có đường về."

Ariel cài thẻ cố vấn vào thắt lưng, nhấc vỏ sò khỏi mặt bàn.

→ tiếp tục `S08_A`.

### S08_A · Bối cảnh B03 → B05 · NỘI → NGOẠI · PHÒNG HỌC → VỊNH CÁT · SÁNG (~38s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (theo sau, vai phụ) · Hoàng tử (cuối cảnh, khung riêng trên bậc đá) · **Đạo cụ neo:** vỏ sò, bản đồ tuyến an toàn

Ariel cầm vỏ sò gọi về trạm cứu hộ trên vịnh, mời người phụ trách trạm ra gặp.

Ariel (vào vỏ sò): "Trạm cứu hộ trên vịnh nghe không? Mời người phụ trách ra bờ đá. Có buổi học."

Vua Biển: "Ta dẫn các con tới trạm gặp người trên cạn."

Cả nhóm theo tuyến an toàn vẽ trên bản đồ, lên dần tới vùng nước sáng.

VO Hạnh: "Lên mặt nước không ai cấm. Chỉ cần có người biết mình ở đâu."

Mặt nước vỡ ra thành vịnh cát trắng. Ariel và Vua nổi cạnh đá cứu hộ, đuôi vẫn ở dưới nước; ba chị em dừng sau lưng. Trên bậc đá, hoàng tử áo khoác navy viền vàng đứng chờ, nụ cười tự tin, đúng kiểu người tưởng mình được mời đi ra mắt.

→ tiếp tục `S09_A`.

### S09_A · Bối cảnh B05 · NGOẠI · VỊNH CÁT VÀ TRẠM CỨU HỘ · SÁNG (~36s)
**Nhân vật:** Ariel, Hoàng tử · Vua Biển (cạnh đá, khung riêng) · ba chị em (sau lưng, vai phụ) · **Đạo cụ neo:** phao P13 buộc chặt vào cột trạm

Hoàng tử (mỉm cười): "Nàng Ariel, ta rất vinh—"

Ariel (trước khi anh kịp mở miệng): "Cậu không phải ứng viên con rể. Con bé mới mười sáu. Cậu là ứng viên trưởng trạm."

Cô đưa tay phải chỉ về mái gỗ và cột phao.

Ariel: "Cứu người xong, cậu đưa họ tới đâu? Ai phụ trách?"

Hoàng tử nhìn trạm cứu hộ. Phao vẫn buộc chặt vào cột như từ ngày dựng trạm. Anh mở miệng, rồi cúi đầu.

VO Hạnh: "Hai mươi tuổi. Cứu người bằng nụ cười, chưa có quy trình."

→ tiếp tục `END_CO_VAN_TOI_CAO`.

### S06_B · Bối cảnh B02 → B04 · NỘI · ĐIỆN SAN HÔ → HÀNH LANG ĐÁ → NGƯỠNG HANG · SÁNG (~34s)
**Nhân vật:** Ariel, Vua Biển · Ursula (trong hang, khung riêng) · **Đạo cụ neo:** vỏ sò soi đường, đinh ba

Ngay sau lựa chọn: Ariel đưa tay phải chỉ cổng hang, nơi ký hiệu vỏ ốc tối chỉ đường xuống.

Ariel: "Cha đi cùng con gặp Ursula. Có nhân chứng càng tốt."

Vua thận trọng gật rồi dẫn đường. Ông đi vì một lý do khác: nếu con gái bị yểm phép, người gỡ được là mụ phù thủy. Ba chị em ở lối phải nhìn theo. Hai người bơi vào hành lang đá, ánh xanh tối dần thành tím.

VO Hạnh: "Ông đi vì nghĩ mình bị yểm. Cũng được. Miễn là ông chịu đi."

Vua Biển (không quay lại): "Ta đi vì nó. Không phải vì lời con vừa nói."

Tiếng nồi thuốc sủi lục bục ở cuối đường. Tới ngưỡng hang, Vua dừng lại, đinh ba tay phải, và nói vọng vào trong:

Vua Biển: "Kiểm tra xem nó có bị yểm phép không."

→ tiếp tục `S07_B`.

### S07_B · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~36s)
**Nhân vật:** Ariel, Ursula · Vua Biển (cạnh trái ngưỡng, khung riêng) · **Đạo cụ neo:** dấu khế ước P12, cuộn hợp đồng P03

Ursula xoay lại phía bàn đá, ngạc nhiên vì thấy Vua tới sớm hơn giờ hẹn hỏi tội.

Ursula: "Vua tới sớm. Ta còn chưa kịp lên cung."

Bà áp dấu P12 lại gần Ariel. Dấu không sáng.

Ursula: "Không phải phép của ta. Cái này cổ hơn ta nhiều."

Ariel: "Thế bà đưa tôi về thế giới khác được không?"

Ursula: "Ta bán chân, không bán vé."

Bà mở P03 trên bàn, chỉ mức phí và điều kiện gốc. Ariel đặt vỏ sò ở góc trái bàn, chỉ vào điều khoản bằng tay phải.

→ tiếp tục `S08_B`.

### S08_B · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~34s)
**Nhân vật:** Ariel, Ursula · Vua Biển (cạnh trái bàn, khung riêng) · **Đạo cụ neo:** túi ngọc, hợp đồng P03

Ursula: "Mười viên ngọc, đổi cả giọng."

Ariel: "Bảy viên. Giữ giọng, chân tạm thôi."

Bà mặc cả như ở chợ: chỉ ra rằng điều khoản hôn và hóa bọt nằm trong danh mục Vua đã cấm, mà Vua đang đứng ngay đây. Rồi bà quay sang Vua, dùng lại đúng lập luận lúc nãy.

Ariel: "Cấm thì con vẫn lén đi. Cho thử một lần, có giám sát, có nhân chứng, có hạn giờ, còn an toàn hơn để con lén ký mẫu cũ."

Vua nghiến răng, rồi tháo túi lưới ngọc khỏi thắt lưng. Ursula sửa P03: bảy viên ngọc, chân trong 24 giờ, không hôn, không hóa bọt, giữ nguyên giọng. Vua đặt túi ngọc lên bàn bằng tay trái.

Vua Biển: "Ta trả phí thử."

Ursula: "Bảy viên. Chốt."

→ tiếp tục `S09_B`.

### S09_B · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~38s)
**Nhân vật:** Ariel, Ursula · Vua Biển (đứng nhìn, khung riêng) · **Đạo cụ neo:** bút P06, dấu P12 (sáng tím), cổng dịch chuyển

Ariel ký bằng bút P06, đặt bút xuống mép phải giấy. Dấu khế ước kêu một tiếng chime. Cô lấy lại vỏ sò bằng tay trái.

Ursula: "Chữ ký của cô, phí của ông ta. Chime kêu là xong."

Ursula kích hoạt dấu P12, mở một lối dịch chuyển màu tím xanh cạnh ngưỡng ra.

Ursula: "Chân chỉ hiện ở nước nông."

Ariel: "Điều khoản rõ thế mới ký."

VO Hạnh: "Có điều khoản, có nhân chứng, có hạn giờ. Đây mới là cách cho con đi."

Ariel bơi vào vòng sáng. Đuôi chưa biến khi còn ở nước sâu.

→ tiếp tục `END_LEN_BO_24_GIO`.

### S06_C · Bối cảnh B02 → B05 · NỘI → NGOẠI · ĐIỆN SAN HÔ → LỐI NƯỚC SÁNG → ĐÁ CỨU HỘ · SÁNG MUỘN, NƯỚC ĐANG LÊN (~32s)
**Nhân vật:** Ariel, Vua Biển · **Đạo cụ neo:** vỏ sò (tay trái), đá cứu hộ

Ngay sau lựa chọn: lợi dụng lúc Vua còn đang choáng, đinh ba buông thõng trong tay phải, Ariel quay người bơi thẳng về lối nước sáng, vỏ sò trong tay trái.

VO Hạnh: "Thằng hoàng tử đó, nhìn một cái là biết. Đi nhanh về nhanh."

Vua Biển: "Ariel! Khoan đã!"

Ông gọi với theo, giọng vỡ ra như người bị bỏ lại giữa câu. Người không chịu nghe lúc này là bà Hạnh.

Ariel bơi theo dải sáng. Thân Ariel bơi rất khỏe, nhưng gần bờ nước đang lên. Một con sóng dồn cô dạt vào đá cứu hộ.

Ariel: "Ơ, dòng nước mạnh thế!"

Cô chống tay phải lên đá, nằm nghiêng, đuôi ngập dưới nước, tay trái ôm vỏ sò sát ngực.

→ tiếp tục `S07_C`.

### S07_C · Bối cảnh B05 · NGOẠI · VỊNH CÁT VÀ ĐÁ CỨU HỘ · SÁNG MUỘN, NƯỚC ĐANG LÊN (~38s)
**Nhân vật:** Ariel, Hoàng tử · **Đạo cụ neo:** mảnh gỗ nổi, phao P13 trên cột trạm

Trên bậc đá, hoàng tử thấy cô. Anh bước xuống bậc thấp nhất (không xuống nước), đẩy mảnh gỗ nổi khỏi lối, đưa tay cho cô bám giữ thăng bằng. Ariel nắm bằng tay phải, tựa vững vào đá. Hoàng tử buông tay, quay lưng bỏ đi luôn, vẻ hài lòng của người vừa làm xong việc tốt trong ngày.

Hoàng tử: "Nàng ổn rồi chứ?"

Anh hỏi khi đã quay lưng, không chờ câu trả lời.

Ariel: "Này, cậu kia! Quay lại!"

Ariel chỉ tay phải về trạm cứu hộ rồi đặt tay lại lên đá.

Ariel: "Cứu xong không hỏi người ta cần gì? Không chỉ chỗ an toàn à?"

VO Hạnh: "Tay thì đưa nhanh. Còn đầu thì không nghĩ tiếp."

→ tiếp tục `S08_C`.

### S08_C · Bối cảnh B05 · NGOẠI · VỊNH CÁT VÀ TRẠM CỨU HỘ · SÁNG MUỘN (~34s)
**Nhân vật:** Ariel, Hoàng tử · **Đạo cụ neo:** phao P13 (buộc dây → tháo dây)

Hoàng tử quay lại, đỏ mặt. Bà Hạnh hỏi tiếp như phỏng vấn người giúp việc.

Ariel: "Trạm có phao không? Phao có tháo dây được không? Ai trực khi cậu đi ăn trưa?"

Hoàng tử: "Cái phao… ta chưa từng tháo."

Hoàng tử nhìn cột phao như lần đầu thấy nó, rồi tháo dây phao, đặt xuống cạnh bậc đá và chỉ cho cô góc nước lặng sau đá để trú.

Hoàng tử: "Ta sẽ sửa."

Ariel gật nhưng không đi theo anh. Cô giơ vỏ sò lên; mặt lõm phát sáng, và từ đầu bên kia vọng ra một giọng quen.

→ tiếp tục `END_HOANG_TU_BI_DAY`.

---

### HỆ THỐNG KẾT CỤC
* **`END_CO_VAN_TOI_CAO` · TRUE · CỐ VẤN TỐI CAO** *(chọn 7A, cần cờ GHẾ CỐ VẤN, mang từ Phần 1; ~38s)*: Trên bậc đá trạm cứu hộ, hoàng tử đứng thẳng lại, bàn tay vẫn chưa chạm vào sợi dây phao buộc chặt. Hoàng tử: "Thần… sẽ học." Ariel, thẻ cố vấn cài ở thắt lưng, vỏ sò trong tay trái: "Tốt. Mai kiểm tra lại." Vua Biển nhìn con gái rồi gật đầu: "Mai ta cũng tới nghe." Ba chị em đứng sau lưng họ ở mép nước, lần đầu được nhìn bờ biển mà không phải núp. **Đánh đổi:** Được Vua tin và giao quyền; phải chịu trách nhiệm đào tạo và giám sát, không biến quyền lực thành áp đặt. **Lớp sự thật:** Vua tin vì được quyền dừng, không phải vì bị cãi thắng. Hạnh nhận ra đó cũng là thứ con dâu bà chưa bao giờ được trao. · chơi lại từ `S05` (gợi ý: "Xin một buổi học thử, đừng xin quyền; người ta tin khi được quyền dừng."); hoặc chơi lại từ đầu Phần 1 `S01`.
* **`END_LEN_BO_24_GIO` · BITTERSWEET · BỊ ĐƯA ĐẾN PHÙ THỦY** *(chọn 7B; ~38s)*: Ánh phép mở ra ở vùng nước ngang mắt cá của vịnh. Lớp sáng tan đi: Ariel có hai chân, mặc tunic xanh bạc và legging lam nhạt, lược vẫn cài ở đai eo. Cô đặt từng bàn chân lên cát ướt, loạng choạng như người lớn tuổi vừa xuống xe đường dài, rồi đứng vững và giơ vỏ sò. Ariel (giọng trong): "Giữ nguyên giọng, giảm ba mươi phần trăm. Quá lời!" Vua Biển (qua vỏ sò, nghẹn giọng): "…Hai mươi bốn giờ. Báo ta mỗi canh giờ." Ariel: "Con biết. Đi đâu báo nhà." **Đánh đổi:** Có quyền lên bờ tạm thời, giọng đầy đủ, giảm đúng 30% phí; đánh đổi 7 viên ngọc do Vua chi trả và thời hạn 24 giờ. Chân sẽ tự trở lại đuôi khi hết hạn hoặc chủ động xuống nước sâu (ngoài thời lượng kết thúc). **Lớp sự thật:** lần đầu Vua cho phép thay vì cấm, kèm giới hạn và báo cáo. Đó cũng chính là thứ con dâu Hạnh xin cho đứa cháu. · chơi lại từ `S05` (gợi ý: "Cho phép có giới hạn an toàn hơn cấm; mặc cả cho ra bảy viên."); nếu chưa có cờ, muốn mở kết True thì chơi lại từ đầu Phần 1 `S01` và hỏi Vua về miếng san hô vàng.
* **`END_HOANG_TU_BI_DAY` · BITTERSWEET · HOÀNG TỬ BỊ DẠY** *(chọn 7C; ~36s)*: Trên cát vịnh, hoàng tử cúi xuống đặt vòng phao đã tháo dây cạnh bậc đá, lần đầu thấy nó là việc của mình. Từ vỏ sò trong tay Ariel, giọng Vua vừa giận vừa sợ vọng ra. Vua Biển (qua vỏ sò): "Con đi mà không báo một câu!" Bà Hạnh định cãi theo thói quen, rồi thôi. VO Hạnh: "Bỏ đi không báo. Đúng cái mình vẫn trách người khác." Ariel: "Con sai. Lẽ ra con phải báo trước." Ariel: "Thế mới được. Cha, con ổn!" **Đánh đổi:** Kiểm tra được tính thiếu sót của chàng, khiến phía trên cạn phải xem lại quy trình cứu hộ; phải thừa nhận mình cũng đã liều khi bơi ra ngoài không báo trước. **Lớp sự thật:** bà Hạnh vừa làm đúng điều bà trách người khác. Không nghe, bỏ đi, liều, và chỉ thoát vì một trạm cứu hộ chưa ai tập. Lần này bà nhận lỗi. · chơi lại từ `S05` (gợi ý: "Muốn dạy người khác báo trước thì mình báo trước đã."); nếu chưa có cờ, muốn mở kết True thì chơi lại từ đầu Phần 1 `S01` và hỏi Vua về miếng san hô vàng.

---

### Đường chơi
Ước tính cộng từ (~Ns) của các node. Chọn 6A hay 6B chỉ khác thời lượng cảnh thứ hai; kết cục chia theo LỰA CHỌN 7.

| Đường đi (theo id) | Tổng ước tính |
|---|---|
| `S01` → `S02_A` → `S03` → `S04` → `S05` → `S06_A` → `S07_A` → `S08_A` → `S09_A` → `END_CO_VAN_TOI_CAO` | 34+36+28+38+32+32+30+38+36+38 = **342s** (5:42) |
| `S01` → `S02_B` → `S03` → `S04` → `S05` → `S06_A` → `S07_A` → `S08_A` → `S09_A` → `END_CO_VAN_TOI_CAO` | 34+42+28+38+32+32+30+38+36+38 = **348s** (5:48) |
| `S01` → `S02_A` → `S03` → `S04` → `S05` → `S06_B` → `S07_B` → `S08_B` → `S09_B` → `END_LEN_BO_24_GIO` | 34+36+28+38+32+34+36+34+38+38 = **348s** (5:48) |
| `S01` → `S02_B` → `S03` → `S04` → `S05` → `S06_B` → `S07_B` → `S08_B` → `S09_B` → `END_LEN_BO_24_GIO` | 34+42+28+38+32+34+36+34+38+38 = **354s** (5:54) |
| `S01` → `S02_A` → `S03` → `S04` → `S05` → `S06_C` → `S07_C` → `S08_C` → `END_HOANG_TU_BI_DAY` | 34+36+28+38+32+32+38+34+36 = **308s** (5:08) |
| `S01` → `S02_B` → `S03` → `S04` → `S05` → `S06_C` → `S07_C` → `S08_C` → `END_HOANG_TU_BI_DAY` | 34+42+28+38+32+32+38+34+36 = **314s** (5:14) |

### Ghi chú lệch chuẩn
* **Khung hình:** `END_CO_VAN_TOI_CAO` có Hoàng tử, Ariel và Vua; Vua chờ ở khung riêng dưới mép nước. `S08_A` có Hoàng tử ở khung riêng cuối cảnh. Mỗi khung ≤ 2 nhân vật có tên.
* **Cảnh mới so với nguồn:** `S02_B` (nguồn HK08 không có lựa chọn; thêm LỰA CHỌN 6 để người chơi có nút đầu tiên trong phần). 6A và 6B đều về `S03` và không đọc cờ (checker báo `(info) FAKE?` cho LỰA CHỌN 6 là chấp nhận); khác biệt nằm ở cách Vua và Hạnh nhìn nhau trước khi nói câu then chốt.
* **Câu thêm (không đổi đích):** VO Hạnh ở `S01`, `S03`, `S04`, `S05`, `S06_B`, `S07_C`, `S09_A`; Mira/Coral thì thào ở `S02_A`/`S03`; Vua "Những điều khoản đó…" và Ariel "Tôi chưa đặt chân tới hang nào." ở `S05`; Ariel "Ghế cố vấn của cha…" ở `S06_A`; các câu gọi trạm, dạy bài, mặc cả (dạng thoại của đoạn nguồn chỉ tả hành động) ở `S07_A`, `S08_A`, `S08_B`, `S07_C`, `S08_C`; Ursula "Vua tới sớm…" ở `S07_B`; Vua "Mai ta cũng tới nghe." ở `END_CO_VAN_TOI_CAO`. Mọi chú thích kiểu "(sửa lỗi n)", "(Luật n)" của nguồn đã bỏ khỏi trang.
* **Cờ:** `ghe_co_van` đặt ở Phần 1, trong phần này chỉ được đọc ở 7A; phần này không đặt cờ mới nên "đặt" chỉ kiểm được ở Phần 1. Mọi tổ hợp cờ vẫn còn ≥ 2 lựa chọn mở ở LỰA CHỌN 7 (7B, 7C luôn mở). Người chưa có cờ không đi vào `S06_A` nên không cảnh nào mặc định họ biết chuyện ghế cố vấn.
* **Nhãn TRUE tự gán:** `END_CO_VAN_TOI_CAO` gán True theo bảng kết của bible; nguồn gọi là "Trở thành cố vấn tối cao" và vẫn ghi rõ phải gánh trách nhiệm.
* **Thời lượng:** trung vị ~348s, cao hơn gợi ý 5 phút (270–330s) vì mỗi lượt có 9–10 node ~28–42s; đường ngắn nhất 308s, dài nhất 354s, trong khoảng cho phép. Không cắt cảnh để đạt con số.
* **Phụ lục sản xuất §5b:** không viết ở file phần theo yêu cầu của bible; nhân vật, bối cảnh, đạo cụ tra ở bộ thiết lập nguồn (N01–N06, B01–B05, P01–P13).

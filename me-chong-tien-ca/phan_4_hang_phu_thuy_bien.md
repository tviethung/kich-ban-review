# MẸ CHỒNG CAY NGHIỆT TRỌNG SINH THÀNH NÀNG TIÊN CÁ — PHẦN 4: HANG PHÙ THỦY BIỂN

| Thẻ phần | |
|---|---|
| Tập game | chưa chuyển · đề xuất 1 tập game · 20 hậu kỳ (17 cảnh + 3 kết) |
| Vào từ | Phần 1, nút chọn cuối cùng ("Ngoan, nói thẳng, hay đi mặc cả?"), phương án **"Bơi tới hang Phù thủy để đàm phán"** → `S01` của phần này. Không mang cờ nào từ Phần 1 |
| Thị trường | Việt Nam (phòng khách bà Hạnh) + vương quốc biển hư cấu · tiếng Việt · fantasy hài 2.5D semi-realistic CG 9:16 |
| Thể loại · cơ chế | Fantasy hài xuyên không · bà mẹ chồng 53 tuổi trong thân Ariel 16 tuổi tự đi gặp phù thủy, đọc từng dòng hợp đồng "đổi giọng lấy chân". Cái giá: đi một mình thì nhanh nhưng không ai biết mình ở đâu; nhượng giọng thì được chân tạm; đổi bằng công sức thì nhận quyền kèm nghĩa vụ |
| Chế độ trạng thái | free · 1 cờ: `da_bao_nha` |
| Bối cảnh chính | B02 điện san hô (chỉ đầu `S01`) · B04 hang Phù thủy biển (hầu hết phần) · B05 vịnh cát và trạm cứu hộ (chỉ nhánh 9B) |
| Nhân vật | Ariel (thân tiên cá 16 tuổi, ý thức bà Hạnh; VO là giọng Hạnh) · Ursula (phù thủy biển) · Vua Biển (cuối nhánh 9A; giọng qua vỏ sò ở `S02_A`) · Hoàng tử (nhánh 9B; giọng qua vỏ sò ở kết 9C) · ba chị em Coral / Nacre / Mira (nhóm vai phụ, `S01` và kết 9B) — chi tiết ở nguồn thiết lập gốc |
| Cờ là gì? | Một ghi nhớ đúng/sai, không phải điểm số: ở ngưỡng hang bạn có thì thầm báo Vua qua vỏ sò hay không. Nếu có, lúc cãi nhau với Ursula bạn có thể trông vào việc Vua đã nhận tin và tới |
| Cờ | `da_bao_nha=true`: đặt ở **8A**, đọc ở **9A** — gợi ý khóa: "Vua không biết bạn đang ở hang: bạn đã không báo nhà." / "The king doesn't know you're in the cave. You never told him." (9B và 9C luôn mở) |
| Kết cục | `END_PHA_GAME` (True, chọn 9A, cần `da_bao_nha`) · `END_LEN_BO_CACH_RIENG` (Bittersweet, chọn 9B) · `END_PHU_THUY_MOI` (Twist, chọn 9C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · B02 → B04: Con đi hỏi giá một chút! · Vua nói dở · hành lang tím · tới ngưỡng hang"] --> C8{"LỰA CHỌN 8: Tới ngưỡng hang. Báo nhà không?"}
    C8 -->|"8A · Thì thầm báo Vua qua vỏ sò (đặt cờ ĐÃ BÁO NHÀ)"| S02_A["S02_A · B04 ngưỡng: thì thầm Con ở hang Ursula · vỏ sò sáng rồi tắt"]
    C8 -->|"8B · Lặng lẽ vào, không báo"| S02_B["S02_B · B04 ngưỡng: giơ vỏ sò lên rồi hạ xuống · tự lo được"]
    S02_A --> S03
    S02_B --> S03
    S03["S03 · B04: Cô bé quay lại đúng hẹn · Ta bán chân, không bán vé"] --> S04["S04 · B04: mở hợp đồng · gạch chân ba chỗ · Hôn gì?"]
    S04 --> S05["S05 · B04: dấu khế ước · mẫu chép lại · không ai soạn hợp đồng này"]
    S05 --> C9{"LỰA CHỌN 9: Không ký, ký bản sửa, hay đổi giá?"}
    C9 -->|"9A · Không ký nếu không sửa có lợi (cần cờ ĐÃ BÁO NHÀ: đi 8A)"| S06_A["S06_A · B04: Không sửa thì tôi không ký · Ursula câu giờ · Vua bước vào"]
    C9 -->|"9B · Ký bản sửa, chỉ nhượng một phần giọng"| S06_B["S06_B · B04: Lấy một phần giọng trong 24 giờ · Ursula sửa · Ký đi"]
    C9 -->|"9C · Đề nghị đổi bằng thứ khác ngoài giọng"| S06_C["S06_C · B04: Tôi đổi bằng công tư vấn · Thử sửa dấu này xem"]
    S06_A --> S07_A["S07_A · B04: Vua và Ursula cãi chuyện mười năm · Ariel đứng giữa"]
    S07_A --> S08_A["S08_A · B04: Lập hội đồng duyệt hợp đồng · điều kiện công khai"]
    S08_A --> E_PHA_GAME(["TRUE ENDING · Phá Game Hoàn Toàn"])
    S06_B --> S07_B["S07_B · B04: dòng hoàn giọng · chime · sợi giọng · cổng tím"]
    S07_B --> S08_B["S08_B · B05: đứng lên cát · kiểm tra nhân phẩm · hoàng tử mời đi dạo"]
    S08_B --> S09_B["S09_B · B05: Người lạ cần chỗ an toàn, cậu làm gì?"]
    S09_B --> S10_B["S10_B · B05: quay xuống nước · đuôi trở lại · Không đạt, về biển"]
    S10_B --> E_LEN_BO(["ENDING · Lên Bờ Theo Cách Của Mình"])
    S06_C --> S07_C["S07_C · B04: Thiếu điều khoản hoàn trả · luồng tím vào cổ tay"]
    S07_C --> S08_C["S08_C · B04: Giờ cô phải duyệt giao kèo mới · dòng nụ hôn tự gạch · Ursula ngồi xuống"]
    S08_C --> E_PHU_THUY(["ENDING · Trở Thành Phù Thủy Mới"])
```

---

### S01 · Bối cảnh B02 → B04 · NỘI · ĐIỆN SAN HÔ → HÀNH LANG ĐÁ · SÁNG (~38s)
**Nhân vật:** Ariel, Vua Biển · ba chị em (nhóm phụ, ở lối phải) · **Đạo cụ neo:** vỏ sò phát sáng

Ariel nhấc vỏ sò (tay trái) lên ngang ngực, lùi một nhịp bơi rồi quay về cổng phải. Vua Biển mới mở miệng nói được nửa câu.

Ariel: "Con đi hỏi giá một chút!"

Vua chưa kịp ngăn. Ông đứng giữa điện với câu nói dở dang, chưa kịp hỏi con đi đâu. Ba chị em ở lối phải nhìn theo.

VO Hạnh: "Người ta đi mua đồ còn hỏi giá trước. Cái gì mình cũng phải hỏi trước."

Ariel bơi qua hành lang đá, dùng ánh vỏ sò soi đường. Ánh xanh tối dần thành tím, tiếng nồi thuốc sủi lục bục ở cuối đường.

Ariel: "Đường vào cửa hàng gì tối thế này?"

Cô tới ngưỡng hang: một vòm đá bazan, ánh tím lạnh hắt ra, vỏ sò vẫn nằm trong tay trái.

**[LỰA CHỌN 8 — Tới ngưỡng hang. Báo nhà không?]**
* **8A (Thì thầm báo Vua qua vỏ sò)** → `S02_A` · đặt `da_bao_nha`: thói quen cả đời của bà Hạnh thắng cái máu bỏ nhà đi; Vua biết con đang ở đâu.
* **8B (Lặng lẽ vào, không báo)** → `S02_B`: không ai biết cô ở đâu ngoài ba chị em; không có ai tới nếu cô gặp rắc rối.

### S02_A · Bối cảnh B04 · NỘI · NGƯỠNG HANG · SÁNG (~30s)
**Nhân vật:** Ariel · **Đạo cụ neo:** vỏ sò phát sáng (tay trái)

Cô đứng trước ngưỡng hang, nghe tiếng nồi thuốc, rồi giơ vỏ sò lên sát môi. Thói quen cả đời của bà Hạnh thắng cái máu bỏ nhà đi: bà thì thầm vào vỏ sò báo chỗ mình đang ở.

Ariel (nhỏ): "Con ở hang Ursula. Cần thì cha đến."

Mặt lõm của vỏ sò sáng lên một nhịp, hắt vệt xanh lên gương mặt cô. Từ đầu bên kia vọng lại một tiếng rất khẽ.

Vua Biển (qua vỏ sò, rất khẽ): "…Ta nghe."

VO Hạnh: "Đi đâu báo nhà. Cả đời dặn người ta, hôm nay tới lượt mình."

Ánh sáng tắt. Ariel hạ vỏ sò xuống, bơi qua ngưỡng vào hang.

→ tiếp tục `S03`.

### S02_B · Bối cảnh B04 · NỘI · NGƯỠNG HANG · SÁNG (~32s)
**Nhân vật:** Ariel · **Đạo cụ neo:** vỏ sò phát sáng (tay trái)

Cô đứng trước ngưỡng hang, nghe tiếng nồi thuốc, rồi giơ vỏ sò lên sát môi. Ngón tay cái dừng ngay mép vỏ. Cô hạ vỏ sò xuống.

VO Hạnh: "Năm mươi ba tuổi đầu rồi, tự lo được. Có phải con nít đâu."

Cô nhét vỏ sò trở lại lòng bàn tay trái, siết lại; ánh sáng của nó mờ đi và chỉ còn đủ soi dưới chân. Phía sau lưng, hành lang đá trống, chỉ có ba chị em ở xa biết cô đi đâu.

VO Hạnh: "Vào xem giá đã. Có gì tính sau."

Ariel bơi qua ngưỡng vào hang một mình.

→ tiếp tục `S03`.

### S03 · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~34s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** hợp đồng P03 (cuộn)

Ariel qua ngưỡng, vỏ sò trong tay trái, ánh vỏ nhạt dần khi hòa vào ánh tím của hang. Bàn đá dài ở giữa; nồi thuốc xanh tím sôi sau lưng Ursula bên phải; cuộn hợp đồng nằm sẵn giữa bàn, bút ở mép phải, dấu tròn tím cạnh mép giấy. Ursula ngồi sau bàn, tay đan lại.

Ursula: "Cô bé quay lại đúng hẹn."

VO Hạnh: "Đúng hẹn? Con bé này đã hẹn người ta từ bao giờ thế?"

Ariel bơi sát bàn đá.

Ariel: "Trước khi mua, hỏi cái đã. Bà có bán vé về thế giới khác không?"

Ursula (cười kéo chữ): "Ta bán chân, không bán vé."

Ursula nở nụ cười, đẩy cuộn giấy tới phía Ariel bằng một xúc tu. Ariel nhìn cuộn giấy, đặt tay phải lên mép.

Ursula: "Muốn lên bờ? Ta có một giao kèo."

→ tiếp tục `S04`.

### S04 · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~34s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** hợp đồng P03 · bút

Ariel mở P03 bằng tay phải, đặt vỏ sò ở góc trái bàn. Ursula dùng xúc tu chỉ từng dòng, đọc trơn tru như đã đọc cả trăm lần.

Ursula: "Đổi giọng lấy chân ba ngày. Không được hoàng tử hôn thì thành bọt."

Ariel cầm bút tay phải, gạch chân ba chỗ, không ký.

Ariel: "Hôn gì? Tính giờ từ lúc nào? Có bảo hiểm không? Mơ hồ hết!"

Ariel: "Con bé mười sáu tuổi, hôn hít cái gì. Mà bọt là bọt gì, có ai làm chứng không?"

Ursula thu xúc tu về, cố giữ nụ cười. Lần đầu có người đọc tới dòng cuối.

VO Hạnh: "Hợp đồng mà không có chỗ nào để hỏi lại. Bà này làm ăn kiểu gì."

→ tiếp tục `S05`.

### S05 · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~38s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** dấu khế ước P12 (mép hợp đồng)

Ursula chỉ vào dấu tròn ở mép hợp đồng.

Ursula: "Khế ước phải có cái giá. Luật biển là vậy."

Bà giải thích: dấu chỉ niêm phong khi có giá, giá phải là thứ có giá trị với người trả, giọng, ngọc, hay công sức. Mẫu này có từ đời trước; mười năm nay bị cấm nên không ai duyệt, không ai sửa, bà cứ chép lại. Bà Hạnh nghe ra ngay: không ai soạn cái hợp đồng này cả, nó chỉ được chép lại.

VO Hạnh: "Mười năm không ai duyệt. Nhà nào cũng có một tờ giấy như vậy, cứ truyền từ đời trước xuống."

Ariel đặt bút cạnh mép phải tờ giấy, tay phải trống. Cô nhướng mày, nhìn thẳng Ursula.

Ariel: "Vậy mình sửa giá. Không thì tôi đi."

**[LỰA CHỌN 9 — Không ký, ký bản sửa, hay đổi giá?]**
* **9A (Không ký nếu điều khoản không được sửa có lợi)** → `S06_A` · *cần* `da_bao_nha` (đi 8A) — gợi ý khóa: "Vua không biết bạn đang ở hang: bạn đã không báo nhà." / "The king doesn't know you're in the cave. You never told him.": Ariel đẩy hợp đồng trả lại, Ursula câu giờ, Vua tới vì đã nhận tin. Ngắn hạn: giữ giọng, đuôi và quyền từ chối. Dài hạn: mâu thuẫn với Ursula; phải đứng ra giải quyết tranh chấp.
* **9B (Ký bản sửa, chỉ nhượng một phần giọng)** → `S06_B`: lấy chân 24 giờ, không hôn, không bọt; giọng khàn tạm. Ngắn hạn: có chân tạm, nói được nhưng khàn. Dài hạn: chịu phí giọng tạm thời, mất thời gian thử nghiệm và phải trở lại biển.
* **9C (Đề nghị đổi bằng thứ khác ngoài giọng)** → `S06_C`: trả bằng công tư vấn. Ngắn hạn: tìm cơ chế trao đổi mới. Dài hạn: có thể nhận quyền lực ngoài dự kiến, đồng thời gánh nghĩa vụ phép thuật.

### S06_A · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~32s)
**Nhân vật:** Ariel, Ursula → Vua Biển, Ursula (khung riêng) · **Đạo cụ neo:** hợp đồng P03 · vỏ sò

Ariel đẩy P03 sang phía Ursula bằng tay phải, lấy lại vỏ sò ở góc bàn bằng tay trái.

Ariel: "Không sửa thì tôi không ký. Thế thôi."

Ursula dựng hai xúc tu lên, bực bội. Bà câu giờ, kể lể, dọa giá sẽ tăng.

Ursula: "Giá còn lên nữa đấy, cô bé. Tờ giấy này ta giữ mười năm, nói bỏ là bỏ được sao?"

VO Hạnh: "Càng kể lể càng chứng tỏ bà ta sợ. Cứ đứng im."

Ariel (khẽ, vào vỏ sò): "Cha. Bây giờ."

Đúng lúc ấy Vua bơi vào từ ngưỡng trái, đinh ba thẳng trong tay phải. Ông đã trên đường tới từ lúc nhận tin ở ngưỡng hang.

Ursula: "Ngươi gọi cả vua tới?"

Vua Biển: "Ta đã nhận tin."

Vua tiến tới cạnh trái bàn.

→ tiếp tục `S07_A`.

### S07_A · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~34s)
**Nhân vật:** Vua Biển, Ursula (trong khung) · Ariel (khung riêng, chỉ có bàn tay và VO) · **Đạo cụ neo:** hợp đồng P03

Hai người lớn lập tức lôi chuyện mười năm trước ra cãi, quên luôn người đứng giữa.

Vua Biển: "Mười năm trước một đứa con dân mất giọng vì tờ giấy của bà!"

Ursula: "Giấy đó ta thừa kế, còn lệnh cấm là của ông! Từ đó chẳng ai được phép sửa nó!"

Vua Biển: "Bà từng làm hại con dân!"

Ursula: "Ông cấm cả việc làm ăn hợp lệ!"

Ariel đưa tay phải mở ngang giữa hai người. Cảnh này bà quá quen: một người cấm tiệt, một người cứ lén làm theo cách cũ, và đứa nhỏ ở giữa không ai hỏi. Ở nhà bà, người cấm tiệt là bà.

VO Hạnh: "Một ông cấm hết, một bà lén làm. Đứa nhỏ đứng giữa. Quen mặt quá."

→ tiếp tục `S08_A`.

### S08_A · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~36s)
**Nhân vật:** Ariel, Vua Biển → Ursula (khung riêng) · **Đạo cụ neo:** hợp đồng P03

Ariel chỉ từng người bằng tay phải, rồi chỉ vào P03.

Ariel: "Một ông cấm hết, một bà tính phí mập mờ. Lập hội đồng duyệt hợp đồng đi!"

Bà nói rõ điều kiện:

Ariel: "Điều kiện: mọi giao kèo lên bờ phải công khai qua trạm vỏ sò, có người duyệt, không phép nào được lấy thứ không hoàn trả."

Ursula (xúc tu gõ mặt bàn): "Và ai trả công cho người duyệt?"

Vua hạ đinh ba chéo xuống, Ursula hạ xúc tu. Tờ P03 vẫn không có chữ ký.

→ tiếp tục `END_PHA_GAME`.

### S06_B · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~32s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** hợp đồng P03 · bút

Ariel chỉ tay phải vào dòng phí, đề nghị giữ phần lớn giọng và bỏ điều kiện hôn.

Ariel: "Lấy một phần giọng trong 24 giờ. Không hôn, không bọt. Đồng ý không?"

VO Hạnh: "Mặc cả. Cái này mình giỏi nhất."

Ursula cân nhắc. Một phần giọng là ít, nhưng vẫn là giọng thật, dấu khế ước chịu niêm phong. Bà kéo P03 về, sửa: chân 24 giờ, giọng khàn tạm thời, khế ước kết thúc khi người ký quay về biển, không hôn, không bọt.

Ursula: "Ký đi."

→ tiếp tục `S07_B`.

### S07_B · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~34s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** dấu khế ước P12 · hợp đồng P03

Ariel đọc lại từng dòng. Có dòng hoàn giọng ở cuối. Cô cầm bút ký rồi đặt lại mép phải.

Ariel: "Có dòng hoàn giọng rồi. Chốt."

Tiếng chime vang. Dấu khế ước bắt đầu sáng tím; phần giọng ký gửi chảy vào dấu thành một sợi sáng mảnh. Ursula mở một vòng phép cạnh ngưỡng ra.

Ursula: "Cổng chỉ đưa cô tới nước nông. Hết hạn thì tự xuống nước mà về."

Vỏ sò ở góc bàn vẫn im; giao kèo chốt xong trước khi có ai kịp tới.

Ariel lấy vỏ sò bằng tay trái, bơi vào vòng phép Ursula vừa mở.

Ariel (khàn): "Ơ, giọng như vừa họp ba tiếng."

→ tiếp tục `S08_B`.

### S08_B · Bối cảnh B05 · NGOẠI · VỊNH CÁT · NƯỚC NÔNG · BAN NGÀY (~34s)
**Nhân vật:** Ariel, Hoàng tử · **Đạo cụ neo:** vỏ sò

Ánh tím xanh mở ra ở vùng nước ngang mắt cá của vịnh. Hai bàn chân người đứng trong nước. Ariel bước lên cát, giữ vỏ sò. Trên bậc đá gần đó, hoàng tử đang đứng ngắm lâu đài phía chân trời.

Ariel (khàn): "Đứng được rồi. Giờ kiểm tra nhân phẩm."

VO Hạnh: "Con bé mê cậu này. Thì mẹ chồng kiểm tra hộ."

Hoàng tử thấy một cô gái lạ bước lên từ biển, lập tức đưa tay mời đi dạo, mắt vẫn liếc về phía lâu đài xem có ai trên ban công thấy mình ga-lăng không.

Hoàng tử: "Nàng từ biển lên sao? Để ta dẫn nàng đi dạo một vòng nhé?"

Ariel không nhận tay.

Ariel (khàn): "Cậu không phải ứng viên con rể. Con bé mới mười sáu. Cậu là ứng viên trưởng trạm."

→ tiếp tục `S09_B`.

### S09_B · Bối cảnh B05 · NGOẠI · VỊNH CÁT · BẬC ĐÁ · BAN NGÀY (~28s)
**Nhân vật:** Ariel, Hoàng tử · **Đạo cụ neo:** bậc đá cứu hộ

Ariel đứng trên cát ướt, hai chân người, vỏ sò tay trái. Bà hỏi đúng một câu nghề nghiệp.

Ariel (khàn): "Người lạ cần chỗ an toàn, cậu làm gì?"

Hoàng tử: "Ta… mời đi dạo đã?"

VO Hạnh: "Hỏi chỗ an toàn, trả lời bằng đi dạo. Trượt."

Ariel lắc đầu. Hoàng tử rút tay về, vẫn đứng trên bậc đá.

→ tiếp tục `S10_B`.

### S10_B · Bối cảnh B05 · NGOẠI · NƯỚC NÔNG → NƯỚC SÂU VỪA · BAN NGÀY (~30s)
**Nhân vật:** Ariel, Hoàng tử · **Đạo cụ neo:** dấu khế ước P12 (vòng sáng tím quanh chân)

Ariel quay lưng lại với hoàng tử, bước ngược xuống nước nông. Vòng sáng tím của dấu khế ước hiện quanh chân; nước vừa đủ sâu thì đôi chân hóa lại thành đuôi. Khế ước kết thúc, sợi sáng giọng trả về.

Hoàng tử (với theo, ngơ ngác): "Nàng đi đâu? Ta còn chưa kịp dẫn nàng đi dạo!"

Giữa câu, giọng cô trong trở lại.

Ariel (giọng trở lại trong ở cuối): "Không đạt. Về biển!"

Hoàng tử không đuổi theo. Ariel nổi gần đá cứu hộ, đuôi ngập dưới nước, vỏ sò trong tay trái.

→ tiếp tục `END_LEN_BO_CACH_RIENG`.

### S06_C · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~30s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** dấu khế ước P12 · hợp đồng P03

Ariel đặt tay phải lên mép hợp đồng, đưa ra một mức giá khác hẳn: không trả bằng giọng, không trả bằng ngọc. Vỏ sò ở góc bàn vẫn im.

Ariel: "Bà cần người sửa hợp đồng chứ gì? Tôi đổi bằng công tư vấn."

Ursula nheo mắt hổ phách. Công sức cũng là một loại giá. Bà đẩy dấu khế ước ra giữa bàn, đặt một xúc tu lên mặt dấu để thử phép chuyển giao điều khoản mới. Dấu bắt đầu sáng.

Ursula: "Thử sửa dấu này xem…"

VO Hạnh: "Nó đang thử mình. Được. Đọc giấy tờ cả đời, thiếu chỗ nào là thấy ngay."

→ tiếp tục `S07_C`.

### S07_C · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~32s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** dấu khế ước P12 (sáng)

Ariel nhìn vòng ký hiệu, thấy ngay chỗ thiếu. Theo thói quen chỉ vào lỗi của bà, cô gí ngón tay phải vào dấu đúng lúc nó sáng nhất.

Ariel: "Thiếu điều khoản hoàn trả!"

Một luồng sáng tím chạy từ dấu vào cổ tay phải Ariel. Ursula giật xúc tu về; ánh tím trên người bà nhạt hẳn, vai hạ xuống, các xúc tu chậm lại. Ariel rụt tay, nhìn dấu nhỏ hai phân đang phát sáng trên cổ tay.

Ursula: "Ơ?! Quyền duyệt khế ước của ta!"

VO Hạnh: "Ơ… cái gì vừa chui vào tay mình thế?"

→ tiếp tục `S08_C`.

### S08_C · Bối cảnh B04 · NỘI · HANG PHÙ THỦY BIỂN · SÁNG (~34s)
**Nhân vật:** Ariel, Ursula · **Đạo cụ neo:** hợp đồng P03 · dấu tím trên cổ tay phải

Ursula giải thích, giọng không còn kéo chữ: dấu cổ tự chuyển một phần quyền cho người sửa đúng luật trong lúc thử. Từ nay mọi khế ước đều phải qua cổ tay này.

Ursula: "Giờ cô phải duyệt những giao kèo mới."

Ariel nhìn tờ P03 cũ, đưa tay phải lên. Dòng "nụ hôn" tự gạch ngang dưới cổ tay cô. Bà dừng ở đó, không gạch thêm, không lấy thêm sức mạnh nào.

Ariel: "Thế thì sửa từ đầu!"

Ursula lùi về ghế đá sau bàn và ngồi xuống, mệt nhưng tỉnh. Bà không biến mất, chỉ yếu đi. Vỏ sò trên góc bàn bắt đầu rung nhẹ.

→ tiếp tục `END_PHU_THUY_MOI`.

---

### HỆ THỐNG KẾT CỤC
* **`END_PHA_GAME` · TRUE · PHÁ GAME HOÀN TOÀN** *(chọn 9A, cần cờ `da_bao_nha`: đi 8A; ~32s)*: Vua tháo miếng san hô vàng khắc sóng ở thắt lưng, thẻ cố vấn dự phòng ông giữ mười năm chưa trao ai, đưa bằng tay trái. Ariel nhận bằng tay phải. Ursula dùng xúc tu cuộn P03 lại, chấp nhận trình hợp đồng mới. Vua Biển: "Con làm trung gian." Ariel: "Nhận. Nhưng hai người phải nghe nhau trước, nghe tôi sau." Ursula: "Nhớ tính phí tư vấn!" VO Hạnh: "Đứng giữa. Nghe cả hai. Khó hơn nhiều so với đứng một phía hét sang." **Đánh đổi:** Không mất giọng, có quyền trung gian; đánh đổi bằng việc phải chịu trách nhiệm cân bằng hai bên và giám sát quy định lâu dài. **Lớp sự thật:** cái cổ tích bị "phá" chính là thói quen đứng ở một phía rồi hét sang phía kia. Từ giờ bà Hạnh phải đứng giữa và nghe cả hai. · chơi lại từ `S01` (gợi ý: "Nói cho ai đó biết bạn đang ở đâu trước khi vào hang."); hoặc chơi lại từ đầu Phần 1 `S01`.
* **`END_LEN_BO_CACH_RIENG` · BITTERSWEET · LÊN BỜ THEO CÁCH CỦA MÌNH** *(chọn 9B; ~40s)*: Ariel giơ vỏ sò gọi về phía cung điện. Ba chị em bơi tới từ phía nước, xếp thành nửa vòng an toàn theo hiệu tay của cô. Coral: "Em lên đó nói chuyện với cậu ta, rồi bỏ về luôn à?" Mira: "Anh ấy ga-lăng thế mà!" Ariel giơ tay phải chỉ về phía bờ, mở buổi học đầu tiên ngay giữa vịnh. Ariel: "Bài một: không đánh đổi bản thân để lấy một người chưa hiểu mình." VO ký ức Ariel (rất khẽ): "…Ừ." **Đánh đổi:** Được thử chân và giữ phần lớn giọng, nhận ra hoàng tử không phù hợp; đánh đổi thời gian, giọng khàn trong lúc thử. Chủ động kết thúc khế ước để về biển và mở lớp. **Lớp sự thật:** Ariel đang ngủ đã nghe trọn buổi thử. Lần đầu cô bé đồng ý với người lớn, vì được thấy tận mắt chứ không phải vì bị cấm. · chơi lại từ `S05` (gợi ý: "Muốn biết chân có đáng không, hãy thử trả giá rồi tự đi kiểm tra."); nếu chưa có cờ, muốn mở kết True thì chơi lại từ `S01` của phần này và báo nhà ở ngưỡng hang; hoặc chơi lại từ đầu Phần 1 `S01`.
* **`END_PHU_THUY_MOI` · TWIST · TRỞ THÀNH PHÙ THỦY MỚI** *(chọn 9C; ~34s)*: Vỏ sò trên góc bàn sáng lên: có tiếng gọi từ trạm cứu hộ trên bờ. Ariel cầm vỏ sò bằng tay trái. Hoàng tử (qua vỏ sò): "Cho ta xin bí quyết yêu đương?" Ariel: "Về học kỹ năng sống trước!" Vỏ sò tắt. Ursula (mệt, khóe môi nhếch lên): "Khách đầu tiên của cô đấy, phù thủy nhỏ." Ariel nhìn dấu tím trên cổ tay. VO Hạnh: "Ở biển này, từ nay cái gì cũng có điều khoản hoàn trả." **Đánh đổi:** Nhận quyền lực sửa khế ước, nhưng kèm nghĩa vụ kiểm duyệt và trách nhiệm lâu dài; Ursula yếu đi chứ không biến mất. **Lớp sự thật:** người cả đời thích đặt luật cho người khác giờ bị buộc phải đặt luật công bằng. Quyền đến kèm nghĩa vụ nghe từng người tới xin. · chơi lại từ `S05` (gợi ý: "Dấu phép chỉ sáng với người dám chỉ ra lỗi trong hợp đồng."); nếu chưa có cờ, muốn mở kết True thì chơi lại từ `S01` của phần này và báo nhà ở ngưỡng hang; hoặc chơi lại từ đầu Phần 1 `S01`.

---

### Đường chơi
| Đường chơi | Cờ | Tổng giây ước tính |
|---|---|---|
| `S01` → 8A → `S02_A` → `S03` → `S04` → `S05` → 9A → `S06_A` → `S07_A` → `S08_A` → `END_PHA_GAME` | có `da_bao_nha` | 38+30+34+34+38+32+34+36+32 = **308s** (~5:08) |
| `S01` → 8A → `S02_A` → `S03` → `S04` → `S05` → 9B → `S06_B` → … → `S10_B` → `END_LEN_BO_CACH_RIENG` | có `da_bao_nha` | 38+30+34+34+38+32+34+34+28+30+40 = **372s** (~6:12) |
| `S01` → 8A → `S02_A` → `S03` → `S04` → `S05` → 9C → `S06_C` → `S07_C` → `S08_C` → `END_PHU_THUY_MOI` | có `da_bao_nha` | 38+30+34+34+38+30+32+34+34 = **304s** (~5:04) |
| `S01` → 8B → `S02_B` → `S03` → `S04` → `S05` → 9B → … → `END_LEN_BO_CACH_RIENG` | không cờ | 38+32+34+34+38+32+34+34+28+30+40 = **374s** (~6:14) |
| `S01` → 8B → `S02_B` → `S03` → `S04` → `S05` → 9C → … → `END_PHU_THUY_MOI` | không cờ | 38+32+34+34+38+30+32+34+34 = **306s** (~5:06) |

(9A bị khóa khi đi 8B, nên chỉ có 5 đường chơi khả dụng.)

### Ghi chú lệch chuẩn
* **Khung hình:** `S06_A`–`S08_A` và `END_PHA_GAME` có Vua, Ariel và Ursula; Ursula ở khung riêng sau bàn đá để mỗi khung ≤ 2 nhân vật có tên.
* **Cảnh mới so với nguồn:** `S02_B` (không báo nhà). Cảnh `S02_A` tách từ đoạn thì thầm ở ngưỡng hang của nguồn; `S03` mở trung tính với cả hai đường.
* **Câu thêm (nối, không đổi nguyên văn nguồn):** VO Hạnh ở `S01`, `S02_A`, `S02_B`, `S03`, `S04`, `S05`, `S06_A`, `S07_A`, `S06_B`, `S08_B`, `S09_B`, `S06_C`, `S07_C`; Vua Biển "…Ta nghe." (`S02_A`, qua vỏ sò); Ursula câu giờ (`S06_A`), tranh cãi về mười năm trước (`S07_A`), "Và ai trả công cho người duyệt?" (`S08_A`), nhắc cổng một chiều (`S07_B`); Ariel đọc điều kiện hội đồng thành lời (`S08_A`) và "Nhận. Nhưng hai người phải nghe nhau trước…" (kết 9A); Hoàng tử mời đi dạo và "Nàng đi đâu?…" (`S08_B`, `S10_B`); Coral, Mira (kết 9B); Ursula "Khách đầu tiên của cô đấy…" (kết 9C). Câu Ariel tuyên bố hoàng tử "không phải ứng viên con rể" được chép từ cảnh khác của nguồn vào `S08_B` để khớp quy ước không có tuyến yêu đương.
* **Lựa chọn 8** không đổi đích (cả hai → `S03`); chỉ đặt/không đặt cờ, đọc ở lựa chọn 9. Lựa chọn 9: 9A khóa khi không có cờ, 9B và 9C luôn mở (còn ≥ 2 lựa chọn mở ở mọi tổ hợp cờ).
* **Vua Biển ở 9B/9C:** nguồn chốt giao kèo nhanh nên Vua không có mặt trong hang; nếu đi 8A thì Vua tới sau, ngoài khung (không viết). Nếu đi 8B thì Vua không được nhắc là "đang tới".
* **Nhiều hơn 2 nhân vật có tên:** nguồn đặt Ariel, Ursula, Vua cùng cảnh ở cuối nhánh 9A; đã tách khung (`S06_A`–`S08_A`: hai người trong khung, người còn lại khung riêng). Ba chị em ở `S01` và kết 9B tính là nhóm vai phụ.
* **Nhãn TRUE:** `END_PHA_GAME` là True tự gán (nguồn chỉ ghi "Phá game hoàn toàn"); `END_PHU_THUY_MOI` ghi Twist.
* **Thời lượng:** đường 9B dài ~6:12–6:14, vượt gợi ý trung vị 5 phút nhưng vẫn dưới 8 phút; đường 9A/9C ~5:04–5:08. Mọi đường ≥ 3 phút.
* **Phụ lục sản xuất (PL1–PL4):** dùng chung cho cả truyện từ nguồn thiết lập gốc (nhân vật, B02/B04/B05, đạo cụ P03/P04/P06/P12, trạng thái đuôi/chân, giọng khàn), không lặp lại trong phần này.

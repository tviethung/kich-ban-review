# MẸ CHỒNG CAY NGHIỆT TRỌNG SINH THÀNH NÀNG TIÊN CÁ — PHẦN 2: GIẢ VỜ CON NGOAN

| Thẻ phần | |
|---|---|
| Tập game | Chưa chuyển · đề xuất 1 tập game · 19 hậu kỳ (16 cảnh + 3 kết) |
| Vào từ | Phần 1, nút LỰA CHỌN 3, phương án «Giả vờ là Ariel ngoan, quan sát trước» → `S01` của phần này. Mang theo cờ `hoa_van_tron` nếu ở Phần 1 bạn đã sờ hoa văn tròn đang tắt dưới sàn điện |
| Thị trường | Việt Nam (phòng khách bà Hạnh) + vương quốc biển hư cấu · tiếng Việt · fantasy hài 2.5D semi-realistic CG 9:16 |
| Thể loại · cơ chế | Fantasy hài xuyên không · bà mẹ chồng 53 tuổi trong thân Ariel 16 tuổi chọn giả làm con ngoan; cái giá: giữ thân phận giả thì phải sống dưới biển, lộ thân phận thì mất lợi thế, còn đường về chỉ mở khi bà chịu học nghe |
| Chế độ trạng thái | `free` · 1 cờ mang từ Phần 1 (`hoa_van_tron`), không đặt cờ mới trong phần này |
| Bối cảnh chính | B02: Điện san hô (hoa văn tròn trên sàn) · B03: Phòng học / thư phòng san hô · B01: Phòng khách bà Hạnh (chỉ ở kết Về Nhà) |
| Nhân vật | Ariel (thân xác Ariel 16 tuổi, ý thức bà Hạnh) · Vua Biển · Coral · Nacre · Mira · Ursula (chỉ nhánh dạy chị em) · bà Hạnh + con dâu qua điện thoại (chỉ kết Về Nhà) — tạo hình, giọng, đạo cụ chi tiết theo bộ thiết lập nguồn |
| Cờ là gì? | Một ghi nhớ đúng/sai: ở Phần 1 bạn có kịp chú ý hoa văn tròn đang tắt dưới sàn điện hay không. Nếu có, ở LỰA CHỌN 5 bạn mới hỏi được Vua về nó và mở phương án xin học bài bản. Nếu không, phương án đó bị khóa, hai phương án còn lại vẫn mở |
| Cờ | `hoa_van_tron=true`: đặt ở Phần 1 (sờ hoa văn tròn đang tắt dưới sàn), đọc ở LỰA CHỌN 5, phương án 5C. Gợi ý khóa: "Bạn chưa để ý hoa văn tròn dưới sàn điện." / "You never noticed the circle on the palace floor." |
| Kết cục | `END_CAI_TO_CUNG_DIEN` (Bittersweet) · `END_LO_DIEN` (Bittersweet) · `END_VE_NHA` (True, cần `hoa_van_tron`) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · B02 → B03: nụ cười gượng, Vua thở phào · vào phòng học, ba chị em rủ lên bờ"] --> C4{"LỰA CHỌN 4: Ba đứa rủ lên bờ. Bà làm gì?"}
    C4 -->|"4A · Cầm thẻ quy tắc lên đọc"| S02_A["S02_A · B03: thẻ chỉ một dòng cấm · ba câu hỏi chưa ai trả lời được"]
    C4 -->|"4B · Quát theo phản xạ: cấm, ngồi xuống học"| S02_B["S02_B · B03 (mới): quát ra trước khi nghĩ · nghe chính mình rồi mới hỏi lại"]
    S02_A --> S03["S03 · B03: chạm hình con tàu · tiếng hát ký ức · Mira bảo nhại giọng bà trong truyện"]
    S02_B --> S03
    S03 --> S04["S04 · B03: lối tắt, tin đồn Ursula, cha gọi mụ lên cung chiều nay"]
    S04 --> C5{"LỰA CHỌN 5: Dạy tụi nhỏ, hỏi hợp đồng, hay xin học?"}
    C5 -->|"5A · Dạy chị em về an toàn và tự trọng"| S05_A["S05_A · B03: bài giảng đi đâu báo nhà"]
    C5 -->|"5B · Đi tìm Phù thủy biển hỏi hợp đồng"| S05_B["S05_B · B03: ra cổng dòng chảy · Mira qua vạch đỏ"]
    C5 -->|"5C · Xin Vua cho học bài bản (cần cờ HOA VĂN TRÒN, mang từ Phần 1)"| S05_C["S05_C · B03: xin học bài bản · hỏi hoa văn tròn · Vua mang sách cổ"]
    S05_A --> S06_A["S06_A · B03: Coral viết lý do lên thẻ · Hạnh khựng · gọi Vua mời Ursula"]
    S06_A --> S07_A["S07_A · B03: Vua và Ursula tới · Đổi giọng lấy chân nhé · hỏi từng dòng"]
    S07_A --> S08_A["S08_A · B03: Ursula gạch và sửa · Ariel không ký · hợp đồng mới"]
    S08_A --> E_CAI(["ENDING · Cải Tổ Cung Điện"])
    S05_B --> S06_B["S06_B · B03: Con với chả cái · Em là ai · Tôi là mẹ chồng"]
    S06_B --> S07_B["S07_B · B03: Vua tới · Thế Ariel của ta đâu · tiếng vọng đêm qua"]
    S07_B --> E_LO(["ENDING · Lộ Diện"])
    S05_C --> S06_C["S06_C · B03: Vua đọc luật cửa nghe · Hạnh hiểu vì sao là mình · viết sổ"]
    S06_C --> S07_C["S07_C · B03: đinh ba sáng · cổng mở · Tôi về, trả Ariel thật cho cha"]
    S07_C --> S08_C["S08_C · B03: ngưỡng cổng · Ta sẽ học cách lắng nghe · Ariel thật tỉnh"]
    S08_C --> E_VE_NHA(["TRUE ENDING · Về Nhà Theo Cách Khác"])
```

---

### S01 · Bối cảnh B02 → B03 · NỘI · ĐIỆN SAN HÔ → PHÒNG HỌC SAN HÔ · SÁNG (~40s)
**Nhân vật:** Ariel (thân Ariel, ý thức Hạnh), Vua Biển · Coral, Nacre, Mira (nhóm phụ, ở lối phải rồi trong phòng học) · **Đạo cụ neo:** vỏ sò P04 (tay trái Ariel)

Giữa điện san hô, Vua Biển vẫn quay đi nửa người, đinh ba trong tay phải; Ariel đứng đúng chỗ vừa nhận vỏ sò, vỏ sò trong tay trái, mắt vừa liếc xong cổng phải. Bà Hạnh chọn giả ngoan: mỉm cười gượng, nụ cười bà vẫn dùng khi họ hàng hỏi lương con trai, cúi nhẹ đầu, siết vỏ sò.

Ariel: "Con biết lỗi rồi ạ. Cho con đi học với các chị nhé?"

Vua thở phào thành tiếng. Bao nhiêu năm nay đây là lần đầu con gái ông nhận lỗi mà không cãi.

Vua Biển: "Được. Nhớ đừng ra ngoài một mình."

Ông chỉ lối phải bằng tay trái. Ariel quay người bơi theo ba chị em. Thân Ariel tự bơi rất đẹp, nhưng đầu óc bà Hạnh cứ muốn "bước", nên hai nhịp đầu cô quẫy lệch, suýt đâm vào cột san hô. Mira cười khúc khích.

Qua cửa nối, phòng học sáng xanh ngọc. Bàn đá thấp giữa phòng trải tấm bản đồ P07, cạnh đó là sổ trống P09 và một cây bút; tấm thẻ quy tắc san hô nằm bên bản đồ; trên kệ có tờ hợp đồng mẫu P03b. Ở cổng dòng chảy bên phải, vạch san hô đỏ đánh dấu giới hạn.

Coral (chỉ bản đồ, mắt sáng rỡ): "Lên bờ xem người đi! Biết đâu gặp hoàng tử."

Nacre: "Hoàng tử trực ở cái trạm cứu hộ trên vịnh đó. Ariel nhìn anh ta suốt từ sau đá cứu hộ mà."

Mira: "Đi lối dòng chảy là nhanh nhất!"

Ariel tiến tới cạnh bàn, vỏ sò vẫn trong tay trái, tay phải trống. Ba cái đầu quay lại chờ cô trả lời.

**[LỰA CHỌN 4 — Ba đứa rủ lên bờ. Bà làm gì?]**
* **4A (Cầm thẻ quy tắc lên đọc)** → `S02_A`: thẻ chỉ có một dòng cấm, bà hỏi lại ba đứa những câu mà chưa ai từng hỏi chúng.
* **4B (Quát theo phản xạ: cấm, ngồi xuống học)** → `S02_B`: câu cấm bật ra trước khi kịp nghĩ; bà nghe chính mình rồi mới quay lại cầm thẻ.

### S02_A · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~32s)
**Nhân vật:** Ariel, Coral · Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** thẻ quy tắc (P07)

Ariel đặt tay phải lên tấm thẻ quy tắc, nhấc nó lên đọc, vỏ sò vẫn trong tay trái. Thẻ chỉ có một dòng: "Không ra khỏi vạch đỏ." Không ghi vì sao, không ghi nếu lỡ ra thì làm gì.

Ariel (lật mặt sau thẻ, trống trơn): "Không ra khỏi vạch đỏ. …Hết à?"

Coral (nhỏ): "Từ nhỏ cha chỉ nói vậy thôi."

VO Hạnh: "Cấm mà không dạy. Nghe quen quá."

Ariel nhướng mày, đặt thẻ xuống, chỉ ngón trỏ phải vào bản đồ, hỏi một mạch như hỏi tội con trai đi chơi khuya.

Ariel: "Có ai biết đường về không? Có báo người nhà chưa? Tiền đâu?"

Cả ba chị em ngừng cười. Không ai trả lời được câu nào. Ariel đứng cạnh bàn, ngón trỏ phải còn chạm bản đồ.

→ tiếp tục `S03`.

### S02_B · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~38s) *(cảnh mới)*
**Nhân vật:** Ariel, Mira · Coral, Nacre (nhóm phụ phía sau) · **Đạo cụ neo:** thẻ quy tắc (P07)

Ba cái đầu vẫn chờ. Mira đã quẫy đuôi về phía cổng dòng chảy, tay vẫy gọi hai chị. Thói quen hai mươi năm quát cả nhà bật ra trước khi bà Hạnh kịp giả vờ.

Ariel: "Cấm! Ngồi xuống!"

Mira (khựng giữa nước, quay lại): "Em nói y như cha!"

Ba đứa cụp đuôi xuống cạnh bàn, nhưng mắt vẫn liếc về phía cổng dòng chảy. Ariel đứng yên, nghe tiếng mình còn vang trong phòng đá.

VO Hạnh: "Ơ. Mình vừa nói y như mình hay nói."

Bà cầm thẻ quy tắc lên đọc. Thẻ chỉ có một dòng: "Không ra khỏi vạch đỏ." Không ghi vì sao, không ghi nếu lỡ ra thì làm gì.

VO Hạnh: "Cấm mà không dạy. Nghe quen quá."

Bà đặt thẻ xuống, chỉ ngón trỏ phải vào bản đồ, lần này hỏi nhỏ nhẹ.

Ariel: "Có ai biết đường về không? Có báo người nhà chưa? Tiền đâu?"

Cả ba chị em ngẩn ra vì giọng đã đổi. Không ai trả lời được câu nào. Ariel đứng cạnh bàn, ngón trỏ phải còn chạm bản đồ.

→ tiếp tục `S03`.

### S03 · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~34s)
**Nhân vật:** Ariel, Coral · Mira, Nacre (nhóm phụ phía sau) · **Đạo cụ neo:** bản đồ P07 (hình con tàu)

Ariel rút ngón tay, vô tình chạm vào hình con tàu vẽ trên bản đồ. Một giai điệu ngân lên trong đầu, không phải của bà.

VO ký ức Ariel: "Ước gì được gặp chàng…"

Ariel khựng lại, nhìn xuống. Cùng tiếng hát là một cảm giác rất rõ: cô bé này chưa từng nói với chàng trai kia câu nào, chỉ nhìn từ sau một tảng đá, vậy mà sẵn sàng đổi cả giọng.

VO Hạnh: "Chưa nói với người ta câu nào mà đòi bán giọng?"

Cô rụt tay khỏi bản đồ, thở dài, nhăn mũi, quay sang Coral.

Ariel: "Yêu đương kiểu này mẹ… à, em không chấp nhận được."

Coral nhìn cô, ngạc nhiên. Mira phá lên cười.

Mira: "Ariel lại nhại giọng mấy bà trong truyện người kìa!"

Ariel gượng cười theo, đuôi đập nhẹ một nhịp. Ba chị em không nghi gì.

→ tiếp tục `S04`.

### S04 · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~38s)
**Nhân vật:** Ariel, Nacre · Coral, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** vạch san hô đỏ ở cổng dòng chảy

Mira chỉ ra cổng dòng chảy bên cạnh lớp, vạch đỏ hiện lờ mờ trong luồng nước.

Mira: "Lối tắt đó!"

Nacre hạ giọng như kể chuyện bí mật.

Nacre: "Ursula có cách lên bờ. Chị nghe đồn vậy."

Nacre (liếc Ariel): "Mà tuần trước em đi hỏi rồi còn gì. Mụ hẹn em sáng nay đó."

Coral: "Chiều nay cha gọi mụ lên cung hỏi tội rồi. Em mà đi bây giờ là cha biết."

Ariel quay nhìn cổng dòng chảy nhưng không bơi. Cô nhìn lại tấm bản đồ, tay phải đặt lên mép bàn, vỏ sò tay trái. Trước mặt bà Hạnh là ba đứa trẻ chỉ biết một luật cấm, một bản hợp đồng đang chờ ở đâu đó, và một ông bố có cả thư viện nhưng chỉ dạy bằng chữ "không".

VO Hạnh: "Dạy tụi nhỏ, hỏi hợp đồng, hay bắt ông bố dạy cho tử tế?"

**[LỰA CHỌN 5 — Dạy tụi nhỏ, hỏi hợp đồng, hay xin học?]**
* **5A (Dạy chị em về an toàn và tự trọng)** → `S05_A`: bà kéo bản đồ ra giữa bàn, mở một buổi học thật sự.
  *Ngắn hạn:* cả nhóm lắng nghe vì được giải thích cụ thể. *Dài hạn:* Ariel có vai trò cố vấn nhưng vẫn phải sống trong thân phận mới.
* **5B (Đi tìm Phù thủy biển hỏi hợp đồng)** → `S05_B`: bà nhờ Mira chỉ lối tắt tới hang.
  *Ngắn hạn:* có cơ hội tiếp cận lời giải; xảy ra sự cố ở cổng. *Dài hạn:* thân phận bị lộ, phải xây dựng niềm tin lại.
* **5C (Xin Vua cho học bài bản về thế giới con người)** → `S05_C` · *cần* `hoa_van_tron` — gợi ý khóa: "Bạn chưa để ý hoa văn tròn dưới sàn điện." / "You never noticed the circle on the palace floor."
  *Ngắn hạn:* được tiếp cận bản đồ và tri thức cổ. *Dài hạn:* tìm được đường về nhưng phải rời vương quốc và những người vừa quen.

### S05_A · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG → QUÁ TRƯA (~34s)
**Nhân vật:** Ariel, Coral · Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** bản đồ P07 (tuyến an toàn)

Ariel rời tay khỏi mép bàn, kéo bản đồ ra giữa và vạch tuyến an toàn bằng ngón tay phải. Mira kéo lại tấm thẻ quy tắc. Bà giảng theo kiểu bà vẫn giảng trong mâm cơm, có điều lần này giảng có lý do.

Ariel: "Đi đâu báo nhà, tự quyết định, không hy sinh vì người lạ."

Coral: "Thế lỡ gặp người tốt thì sao?"

Ariel: "Người tốt thì chờ được. Người không chờ được thì chưa chắc đã tốt."

Nacre: "Báo nhà? Báo thì cha cấm tiệt mất."

Ariel: "Báo là để người ta biết mà tới đón, không phải để xin phép. Có người biết mình ở đâu mới gọi là an toàn."

Bóng cá lướt qua bàn, vệt sáng trên bản đồ dời dần: buổi học kéo dài tới quá trưa. Mira chìa tấm thẻ quy tắc cho Coral.

→ tiếp tục `S06_A`.

### S06_A · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · QUÁ TRƯA (~36s)
**Nhân vật:** Ariel, Coral · Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** thẻ quy tắc (P07)

Coral cầm thẻ, viết thêm từng dòng dưới chữ "Không ra khỏi vạch đỏ". Mira hỏi, Nacre cãi, Ariel trả lời.

Coral (viết, đọc theo): "Vì sao có vạch đỏ: dòng chảy ngoài cổng cuốn người đi. Đi đâu thì báo ai. Lạc thì…"

Mira: "Lạc thì bám đá nào?"

Ariel: "Đá có rong đỏ gần cổng. Viết vào."

Lần đầu tiên tấm thẻ có lý do. Giữa chừng, bà Hạnh khựng lại khi nghe chính mình nói "đi đâu báo nhà".

VO Hạnh: "…Con dâu mình cũng nói y câu này về vụ cho thằng cháu học bơi."

Ariel giơ vỏ sò lên gần miệng. Chiều nay Ursula bị triệu lên cung; giờ mụ đã có mặt ở tiền sảnh để bị hỏi tội.

Ariel: "Cha, mời cả Ursula tới duyệt quy tắc lên bờ."

Vua Biển (qua vỏ sò): "Ta tới đây."

→ tiếp tục `S07_A`.

### S07_A · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · QUÁ TRƯA (~38s)
**Nhân vật:** Ariel, Ursula · Vua Biển (đứng nghe ở cạnh trái, khung riêng) · Coral, Nacre, Mira (dạt ra phía sau) · **Đạo cụ neo:** hợp đồng P03

Chỉ một lúc sau Vua vào cửa lớp, đinh ba tay phải, Ursula theo sau với cuộn hợp đồng kẹp trong xúc tu. Ba chị em dạt về phía sau. Ursula bơi tới bàn, trải P03 ra và mở ngay mục chính.

Ursula: "Đổi giọng lấy chân nhé?"

Ariel giữ vỏ sò trong tay trái, chỉ vào điều khoản bằng tay phải như chỉ vào hóa đơn tính sai.

Ariel: "Điều kiện mơ hồ. Sửa."

Bà hỏi từng dòng.

Ariel: "'Ba ngày' tính từ lúc nào? 'Nụ hôn' của ai, ai làm chứng? 'Hóa bọt' thì có hoàn tiền không?"

Ursula (lúng túng): "Mẫu này có từ đời trước… mười năm nay chẳng ai được phép duyệt, ta chưa sửa lần nào."

Vua nghe mà mặt đổi màu: chính lệnh cấm của ông đã giữ nguyên tờ giấy độc hại này.

→ tiếp tục `S08_A`.

### S08_A · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · QUÁ TRƯA (~32s)
**Nhân vật:** Ariel, Ursula · Vua Biển (cạnh trái, khung riêng) · **Đạo cụ neo:** hợp đồng P03 (bản sửa chưa ký) · bút P06

Ursula cầm bút P06, gạch điều khoản hôn và hóa bọt, viết vào chỗ trống điều kiện an toàn và mức phí rõ ràng.

Ursula: "Gạch. Cả hôn lẫn bọt."

Vua Biển (thấp giọng, nhìn tờ giấy): "Mười năm… chính lệnh cấm của ta giữ nguyên tờ giấy này."

Ariel không ký; cô nhấc tay phải khỏi giấy. Cô không muốn có chân, cô muốn có luật.

Ursula: "Được rồi, hợp đồng mới."

Ariel: "Thế mới gọi là làm ăn."

Tờ P03 đã sửa nằm trên bàn, chưa có chữ ký. Vua nhìn tấm thẻ quy tắc trên tay Coral, rồi nhìn con gái.

→ tiếp tục `END_CAI_TO_CUNG_DIEN`.

### S05_B · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ → CỔNG DÒNG CHẢY · SÁNG (~34s)
**Nhân vật:** Ariel, Mira · Coral, Nacre (nhóm phụ phía sau) · **Đạo cụ neo:** vạch san hô đỏ

Ariel nhấc tay khỏi bàn, quyết đi hỏi thẳng người nắm hợp đồng trước khi mụ lên cung kịp giấu giấy tờ.

Ariel: "Chỉ chị đường tới hang."

Mira: "Em biết lối tắt!"

Ariel bơi về phía cổng dòng chảy, tiếng nước lớn dần. Mira háo hức vượt lên, đuôi vàng lục quẫy qua vạch san hô đỏ.

Coral (gọi với): "Mira! Vạch đỏ!"

Một luồng nước hất Mira lệch hẳn về phía miệng cổng.

Mira (hoảng): "Ơ… nước kéo em!"

Ariel phóng tới, tay phải chộp cổ tay Mira, kéo ngược vào trong vạch, giữ cho tới khi Mira đứng vững rồi mới thả ra.

→ tiếp tục `S06_B`.

### S06_B · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~36s)
**Nhân vật:** Ariel, Coral · Mira, Nacre (nhóm phụ) · **Đạo cụ neo:** vỏ sò P04

Phản xạ của bà Hạnh bật ra trước khi kịp giả vờ.

Ariel: "Con với chả cái! Mẹ dặn bao nhiêu lần rồi?"

Tiếng nước ngắt. Coral và Nacre nhìn sững. Coral tiến lại, không cười nữa.

Coral: "Em là ai?"

Ariel nhìn ba gương mặt, thở ra, thôi giả vờ.

Ariel: "Tôi là mẹ chồng. Tôi từ thế giới khác tới."

Nacre (thì thầm): "Mẹ chồng là… chức gì?"

Ariel: "Là chức không được nghỉ hưu."

Cô giơ vỏ sò trong tay trái lên miệng.

Ariel (vào vỏ sò): "Cha, xin cha tới cổng dòng chảy ở lớp học."

→ tiếp tục `S07_B`.

### S07_B · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~38s)
**Nhân vật:** Ariel, Mira (sát bên Ariel) · Vua Biển (khung riêng, cạnh cửa) · Coral, Nacre (nhóm phụ) · **Đạo cụ neo:** vỏ sò P04

Vua vào từ cửa nối B02, đinh ba tay phải. Mira bơi ra trước, chỉ vào vạch đỏ.

Mira: "Cha, chị ấy cứu con!"

Vua nhìn Mira, rồi nhìn thân xác của đứa con gái khác.

Vua Biển: "Thế Ariel của ta đâu?"

Ariel hạ vỏ sò về ngang eo. Bà kể những gì bà biết: phòng khách, cuộc điện thoại, tiếng vọng. Bà nói thêm một chi tiết làm Vua chết lặng.

Ariel: "Lúc tôi tới, có một giọng con gái nói: 'Cha nghe con nói đã…'"

Đó là câu Ariel nói với ông đêm qua, lúc ông bơi đi. Vua không đáp; bàn tay cầm đinh ba trắng bệch.

→ tiếp tục `END_LO_DIEN`.

### S05_C · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~36s)
**Nhân vật:** Ariel, Vua Biển · Coral, Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** sách phép cổ P08 (trang cổng tròn)

Ariel nhấc tay khỏi bàn, giơ vỏ sò trong tay trái lên miệng.

Ariel: "Cha, con muốn học bài bản trước khi lên bờ."

Đầu bên kia im một lúc lâu. Lần đầu tiên con gái ông xin học thay vì lén đi.

Ariel (hạ giọng, như chợt nhớ): "Còn nữa, cha. Sáng nay con chạm vào hoa văn tròn dưới sàn điện, nó ù lên một tiếng rồi tắt dưới tay con. Nó là gì vậy ạ?"

Vua Biển (qua vỏ sò, chậm): "…Hoa văn đó. Chờ ta."

Vua bơi vào lớp qua cửa nối, tay trái ôm một cuốn sách đá viền vỏ ốc bìa xám ngọc lấy từ kho, đinh ba tay phải. Ông đặt sách lên bàn. Ariel hạ vỏ sò, mở sách bằng tay phải. Trang giữa là một vòng cổng tròn, y hệt hoa văn trên sàn điện, và bên trong vòng tròn phản chiếu một căn phòng có sofa và đồng hồ tường.

Vua Biển: "Sách này nói về cửa giữa hai thế giới."

Ariel: "Ơ, có cả đường về?"

→ tiếp tục `S06_C`.

### S06_C · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~36s)
**Nhân vật:** Ariel, Vua Biển · Coral, Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** sổ tay P09 · bút

Vua nhìn cô rất lâu.

Vua Biển (khẽ): "Con hỏi đường về. Không phải đường ra."

Ông cúi xuống trang sách, đọc dòng chữ cổ.

Vua Biển (đọc): "Cửa mở khi hai lời xin được nghe chạm nhau. Cửa chỉ đóng lại khi kẻ không chịu nghe đã học nghe, và người cấm đoán hứa sẽ nghe."

Bà Hạnh nghe hai vế, im lặng rất lâu.

VO Hạnh: "Hai lời xin được nghe. 'Mẹ nghe con nói đã.' 'Cha nghe con nói đã.' …Thì ra là mình."

Bà hiểu vì sao người bị kéo xuống đây là bà. Bà lấy cây bút cạnh sổ P09, viết những nguyên tắc ngắn như viết giấy dặn con trước khi đi xa.

Ariel (vừa viết vừa đọc): "Không kiểm soát bằng sợ hãi. Dạy con tự bảo vệ mình."

Dòng thứ ba bà viết mà không đọc to: "Nghe hết câu rồi hãy nói." Bà đặt bút xuống cạnh bản đồ, đẩy cuốn sổ về phía Vua.

→ tiếp tục `S07_C`.

### S07_C · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~34s)
**Nhân vật:** Ariel, Vua Biển · Coral, Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** đinh ba P02 (phát sáng) · cổng tròn

Vua nhận sổ bằng tay trái, kẹp vào ngực, rồi chạm đầu đinh ba vào ký hiệu trên trang cổng của cuốn sách đá. Đinh ba sáng lên lần đầu tiên. Một vòng cổng tròn mở ra cạnh bàn.

Ariel đặt vỏ sò xuống góc bàn bằng tay trái; vỏ sò không theo bà qua cổng. Cô quay lại nhìn ba chị em.

Ariel: "Đi đâu báo nhà. Nhớ chưa?"

Ba cái đầu gật lia lịa.

Mira (nhỏ): "Chị đi thật hả?"

Ariel bơi tới trước cổng sáng, hai tay trống, đuôi vẫn nguyên.

Ariel: "Tôi về. Trả Ariel thật cho cha."

Vua Biển: "Cảm ơn con."

→ tiếp tục `S08_C`.

### S08_C · Bối cảnh B03 · NỘI · PHÒNG HỌC SAN HÔ · SÁNG (~34s)
**Nhân vật:** Ariel (Hạnh → Ariel thật), Vua Biển · Coral, Nacre, Mira (nhóm phụ phía sau) · **Đạo cụ neo:** sổ tay P09 (Vua ôm) · cổng tròn

Ariel dừng sát ngưỡng cổng và nhắm mắt. Vòng sáng hút ý thức bà Hạnh vào cổng; thân Ariel vẫn lơ lửng trong phòng học. Cổng chưa đóng, vì vế thứ hai chưa đủ.

VO Hạnh: "Con dâu cũng xin mình đúng một câu. Mình chưa nghe hết."

Vua ôm cuốn sổ trước ngực, nước mắt rơi.

Vua Biển: "Ta sẽ học cách lắng nghe."

Vế thứ hai đã đủ. Ariel thật mở mắt trong thân xác duy nhất của mình.

Ariel (thật): "Cha… nghe con nói đã."

Vua Biển: "Ta nghe."

Ánh sáng trắng phủ kín khung.

→ tiếp tục `END_VE_NHA`.

---

### HỆ THỐNG KẾT CỤC
* **`END_CAI_TO_CUNG_DIEN` · BITTERSWEET · CẢI TỔ CUNG ĐIỆN** *(chọn 5A · ~38s)*: Vua nhìn tấm thẻ quy tắc trên tay Coral, rồi nhìn con gái. Ông tháo miếng san hô vàng khắc sóng đã đeo ở thắt lưng suốt mười năm, đưa bằng tay trái; Ariel nhận bằng tay phải. Vua Biển: "Từ nay con cố vấn cho ta." Ariel: "Có phụ cấp không?" Vua (sau một nhịp): "…Có. Một bữa tối mỗi tuần, ta ngồi nghe con nói hết." Ursula cuộn tờ hợp đồng đã sửa. Ba chị em xúm quanh tấm bản đồ. Không ai biết người đang cầm thẻ cố vấn là một bà mẹ chồng 53 tuổi. **Đánh đổi:** không ký đổi giọng; đạt ảnh hưởng và an toàn hơn cho chị em, nhưng vẫn ở dưới biển và nhận trách nhiệm cố vấn. Giữ thân phận giả trong nhánh này. **Lớp sự thật:** lệnh cấm tuyệt đối mới là thứ làm hợp đồng xấu sống sót. Trong đầu Hạnh, tiếng hát của Ariel ngân lên rất khẽ: cô bé đang nghe. · chơi lại từ `S04` (gợi ý: "Dạy người khác là một cách; còn một cách để thoát khỏi chỗ này."); nếu chưa có cờ, muốn mở kết True thì chơi lại từ đầu Phần 1 `S01` và lặn xuống chạm hoa văn tròn đang tắt.
* **`END_LO_DIEN` · BITTERSWEET · LỘ DIỆN** *(chọn 5B · ~40s)*: Ariel hạ vỏ sò. Ariel: "Tôi chưa biết đường về. Tôi không hại con ông." Vua hạ đinh ba nhưng không buông. Ông nghĩ tới một cuốn sách trong kho mà ông chưa từng mở ra cho ai xem, nhưng chưa nói ra. Vua Biển: "Ta sẽ giúp tìm. Trước mắt, ở lại và giúp chúng ta." Chuyến đi tới hang tạm hoãn. Mira vẫn bám lấy tay "chị" không buông. Mira (nhỏ): "Chị đừng đi nữa nhé." **Đánh đổi:** được ở lại vì có ích và đã bảo vệ Mira, nhưng không còn lợi thế giấu thân phận; phải hợp tác tìm cách đưa Ariel trở lại. **Lớp sự thật:** Vua nhận ra con gái ông biến mất ngay sau lần ông không chịu nghe. Ở nhánh này cuốn sách cổ vẫn trong kho, cánh cửa về nhà còn để ngỏ cho lần sau. · chơi lại từ `S04` (gợi ý: "Có một lối khác không cần băng qua vạch đỏ."); nếu chưa có cờ, muốn mở kết True thì chơi lại từ đầu Phần 1 `S01` và lặn xuống chạm hoa văn tròn đang tắt.
* **`END_VE_NHA` · TRUE · VỀ NHÀ THEO CÁCH KHÁC** *(chọn 5C, cần `hoa_van_tron` · ~42s)*: Từ trắng mở vào phòng khách. Đồng hồ vẫn chỉ 21:07. Bà Hạnh mở mắt trên sofa, điện thoại vẫn nằm trên đùi, cuộc gọi vẫn treo. VO Hạnh: "Vẫn 21:07. Nó chưa cúp máy." Bà nhấc máy bằng tay phải, giọng mềm hơn hẳn. Hạnh: "A lô… con nói tiếp đi." Con dâu (qua máy, ngập ngừng): "…Con muốn cho cháu học bơi, mẹ ạ. Học để biết tránh chỗ nước xoáy." Hạnh (nhìn tay mình, im một nhịp): "Ừ. Cho nó học. Mẹ đưa đón." Đồng hồ tích tắc chạy tiếp. **Đánh đổi:** Hạnh trở về và để lại sổ tay; mất vai trò có thể xây dựng ở biển, đổi lại cơ hội sửa cách đối xử với gia đình thật. Cơ chế cổng và việc Ariel trở lại là bổ sung sản xuất. **Lớp sự thật:** lớp sâu nhất. Hai câu "nghe con nói đã" được nghe trọn ở cả hai thế giới. · chơi lại từ `S04` (gợi ý: "Mỗi lần ai đó xin được nghe, một cánh cửa hé ra."); hoặc chơi lại từ đầu Phần 1 `S01`.

---

### Đường chơi
| Đường đi (id) | Tổng ước tính |
|---|---|
| `S01` → `S02_A` → `S03` → `S04` → `S05_A` → `S06_A` → `S07_A` → `S08_A` → `END_CAI_TO_CUNG_DIEN` | 40+32+34+38+34+36+38+32+38 = **322s** |
| `S01` → `S02_B` → `S03` → `S04` → `S05_A` → `S06_A` → `S07_A` → `S08_A` → `END_CAI_TO_CUNG_DIEN` | 40+38+34+38+34+36+38+32+38 = **328s** |
| `S01` → `S02_A` → `S03` → `S04` → `S05_B` → `S06_B` → `S07_B` → `END_LO_DIEN` | 40+32+34+38+34+36+38+40 = **292s** |
| `S01` → `S02_B` → `S03` → `S04` → `S05_B` → `S06_B` → `S07_B` → `END_LO_DIEN` | 40+38+34+38+34+36+38+40 = **298s** |
| `S01` → `S02_A` → `S03` → `S04` → `S05_C` → `S06_C` → `S07_C` → `S08_C` → `END_VE_NHA` | 40+32+34+38+36+36+34+34+42 = **326s** |
| `S01` → `S02_B` → `S03` → `S04` → `S05_C` → `S06_C` → `S07_C` → `S08_C` → `END_VE_NHA` | 40+38+34+38+36+36+34+34+42 = **332s** |

### Ghi chú lệch chuẩn
* **Khung kết `END_CAI_TO_CUNG_DIEN`:** Vua, Ariel và Ursula cùng có mặt; Ursula đứng khung riêng cạnh cửa để mỗi khung ≤ 2 nhân vật có tên.
* **Cảnh mới so với nguồn:** `S02_B` (quát theo phản xạ). Phương án 4A là nguyên văn nguồn; LỰA CHỌN 4 là lựa chọn mỹ phẩm (cả hai phương án cùng về `S03`, không đọc cờ, chỉ đổi cách Hạnh lộ tính cách). Đây cũng là lựa chọn yếu nhất của phần.
* **Câu nối thêm (đều ngắn, không đổi đích):** `S02_A` Ariel "…Hết à?" và Coral "Từ nhỏ cha chỉ nói vậy thôi."; `S02_B` VO "Ơ. Mình vừa nói y như mình hay nói."; `S03` VO "Chưa nói với người ta câu nào mà đòi bán giọng?"; `S05_A` Nacre/Ariel về "báo nhà"; `S06_A` Mira "Lạc thì bám đá nào?" + Ariel trả lời; `S08_A` Ursula "Gạch. Cả hôn lẫn bọt." và Vua "Mười năm…"; `S05_B` Coral "Mira! Vạch đỏ!", Mira "Ơ… nước kéo em!"; `S06_B` câu gọi Vua qua vỏ sò; `END_LO_DIEN` Mira "Chị đừng đi nữa nhé."; `S05_C` hai câu hỏi hoa văn tròn; `S06_C` Vua "Con hỏi đường về. Không phải đường ra." và VO "…Thì ra là mình."; `S07_C` Mira "Chị đi thật hả?"; `S08_C` VO "Con dâu cũng xin mình đúng một câu…"; `END_VE_NHA` VO "Vẫn 21:07. Nó chưa cúp máy." Một số lời nguồn vốn là dẫn truyện (điều khoản hỏi từng dòng, Ursula nhận mẫu từ đời trước, Vua đọc dòng chữ cổ, Coral ghi lý do lên thẻ) được viết thành thoại.
* **Cờ:** phương án 5C đọc cờ `hoa_van_tron`; nguồn không khóa phương án này và không có việc Ariel hỏi về hoa văn tròn, đây là bổ sung. Mọi tổ hợp cờ vẫn còn ≥ 2 phương án ở LỰA CHỌN 5.
* **Nhãn TRUE** của `END_VE_NHA` do bản này tự gán; nguồn chỉ gọi là lớp sâu nhất.
* **Thời lượng:** đường 292–332s, trung vị ≈ 324s, trong khoảng gợi ý; đường ngắn nhất ≥ 180s.
* **Khung hình:** `S07_A`, `S08_A`, `S07_B` có 3 nhân vật có tên trong cùng không gian; ghi Vua ở khung riêng/cạnh trái và ba chị em là nhóm phụ phía sau để mỗi khung ≤ 2 nhân vật có tên.
* **Điểm lệch nguồn đã xử lý:** (1) nguồn không có cảnh Hạnh tự lộ thân phận với Vua trước câu "Tôi về. Trả Ariel thật cho cha." ở kết Về Nhà, nên thêm câu Vua "Con hỏi đường về. Không phải đường ra."; (2) nguồn viết Vua "chạm đầu đinh ba vào ký hiệu trên trang" ngay sau khi nhận sổ, bảng đạo cụ ghi là trang của sách P08, nên viết rõ là trang cổng của cuốn sách đá; (3) tiếng vọng "Cha nghe con nói đã…" vừa được gọi là câu Ariel nói đêm qua (kết Lộ Diện) vừa là câu cô bé tập lại sáng nay (dòng thời gian nguồn): giữ nguyên chữ nguồn ở cả hai nơi.
* **Phụ lục sản xuất:** không lặp trong phần này; dùng bộ thiết lập nguồn (nhân vật, bối cảnh B01–B05, đạo cụ P01–P13).

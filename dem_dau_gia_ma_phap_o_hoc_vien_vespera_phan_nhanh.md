# KỊCH BẢN PHÂN NHÁNH — ĐÊM ĐẤU GIÁ MA PHÁP Ở HỌC VIỆN VESPERA (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `dem_dau_gia_ma_phap_o_hoc_vien_vespera.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Học viện phép thuật châu Âu hư cấu (Vespera) · tiền không dùng, đặt cược bằng quyền thừa kế thư viện cổ · tên nhân vật theo thị trường (bản sản xuất viết tiếng Anh) |
| Thể loại · cơ chế | Học viện phép thuật – Hai phe đối địch & ghen tuông ngầm – Twist người cài bẫy · Béatrice bị đẩy vào ván cược công khai: nếu cổ vật không bừng sáng trước ba hồi chuông, quyền thừa kế thư viện cổ chuyển sang phe Adrian. Cái giá: tin Adrian thì phải nhận mình cần anh, từ chối thì thắng một mình. |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Sảnh đấu phép thuật lúc nửa đêm (S01, S02_A, S02_B, S02, S03_A, S03_B, S04) · B: Hành lang kính vòm lúc rạng sáng (S03, S04_A, S04_B) · C: Hành lang đá ánh sáng đầu ngày (S05, S06_A, S06_B, S06_C) |
| Nhân vật | `beatrice` Béatrice (nữ học viên; sơ mi trắng cổ cao, vest/corset nhung đỏ sẫm hoặc đen huyền, nhẫn đá thạch anh sẫm, dải lụa chúc may xanh thẫm trên cổ tay phải) · `adrian` Adrian (thủ lĩnh phe đối địch; sơ mi tối màu, măng-tô dạ đen, khuy cài bạc khắc biểu tượng học viện) · `seraphine` Seraphine (bạn đồng minh thân thiết nhất của Béatrice, kẻ cài bẫy; áo choàng len xám bạc, tóc tết, xuất hiện từ S01) |
| Cờ | `adrian_lo_ghen=true`: đặt ở 1A, đọc ở 4A · `tin_adrian=true`: đặt ở 2A hoặc 3A, đọc ở 4A |
| Cờ là gì? | **ADRIAN LỘ GHEN** (`adrian_lo_ghen`) = Béatrice đã thấy Adrian lỡ lời vì ghen và để ý tới dải lụa trên tay cô. **TIN ADRIAN** (`tin_adrian`) = Béatrice đã mở lòng để anh lại gần: hoặc để anh dẫn luồng năng lượng (2A), hoặc ở lại nghe Seraphine thú nhận anh đã âm thầm bù ma lực cho cô (3A). |
| Gợi ý khóa nút | 4A: "Cô chưa hề mở lòng với Adrian đêm nay — cần đi 1A, 2A hoặc 3A" / "She has not yet opened up to Adrian tonight — needs 1A, 2A or 3A" |
| Kết cục | `END_DOI_THU_HOA_NGUOI_THUONG` (True, 4A) · `END_LIEN_MINH_THUONG_DINH` (Bittersweet, 4B) · `END_CHIEN_THANG_CO_DON` (Bad, 4C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · nửa đêm: Béatrice trong vòng ma trận, ma lực suy yếu · Adrian: nên rút lui trước khi thành trò cười"] --> C1{"LỰA CHỌN 1: Quyến rũ hay phản đòn?"}
    C1 -->|"1A · Khiêu khích và quyến rũ đánh lạc hướng (đặt cờ ADRIAN LỘ GHEN)"| S2A["S02_A · A: Khoảng cách thu hẹp · Adrian lỡ lời vì ghen · hỏi ai buộc dải lụa lên tay cô"]
    C1 -->|"1B · Tính toán, phản đòn lạnh lùng"| S2B["S02_B · A: Béatrice chỉ ra ma lực bị chặn từ ngoài vòng · Adrian nhập cuộc, dải lụa rung khi anh lại gần"]
    S2A --> S2["S02 · A: Sát mép vòng ma trận · Adrian giữ cổ tay Béatrice, tiếp sức cho cổ vật"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2: Thuận theo hay vạch mặt?"}
    C2 -->|"2A · Thuận theo dòng năng lượng của Adrian (đặt cờ TIN ADRIAN)"| S3A["S03_A · A: Cổ vật bừng sáng dưới tay hai người · dải lụa nứt · Seraphine tái mặt bỏ chạy"]
    C2 -->|"2B · Vạch mặt kẻ cài bẫy ngay tức khắc"| S3B["S03_B · A: Béatrice chỉ dải lụa bùa trước cả sảnh · cổ vật bùng sáng · Seraphine bỏ chạy"]
    S3A --> S3["S03 · B: Hành lang kính vòm rạng sáng · dấu bùa triệt lực tan biến · Ta không làm vì lòng tốt"]
    S3B --> S3
    S3 --> C3{"LỰA CHỌN 3: Nghe hay giao nộp?"}
    C3 -->|"3A · Để Seraphine nói hết lý do (đặt cờ TIN ADRIAN)"| S4A["S04_A · B: Seraphine thú nhận · có người bù lại ma lực của Béatrice từng chút một"]
    C3 -->|"3B · Giao Seraphine cho giám thị Hội đồng ngay"| S4B["S04_B · B: Giám thị đọc bản ghi cổ vật · dòng năng lượng nền mang dấu của Adrian"]
    S4A --> S4["S04 · A · rạng sáng: Hội đồng khắc tên Béatrice lên bảng đá · Adrian ký nhận thua trước cả sảnh"]
    S4B --> S4
    S4 --> S5["S05 · C: Hành lang đá ngập ánh sáng đầu ngày · hai người đứng cạnh nhau bên khung cửa"]
    S5 --> C4{"LỰA CHỌN 4: Đáp lại Adrian thế nào?"}
    C4 -->|"4A · Đáp lại sự chiếm hữu bằng rung động (cần cờ ADRIAN LỘ GHEN: đi 1A, hoặc cờ TIN ADRIAN: đi 2A hoặc 3A)"| S6A["S06_A · C: Béatrice bước tới gần · Adrian không lùi nữa · tro dải lụa dưới chân"]
    C4 -->|"4B · Giữ thế chủ động song hành"| S6B["S06_B · C: Béatrice đưa tay như người ngang hàng · Adrian nhận lời liên minh"]
    C4 -->|"4C · Nhận quyền thừa kế rồi rời đi một mình"| S6C["S06_C · C: Béatrice nhận ấn thư viện · cảm ơn lạnh nhạt · bước đi trước khi anh mở lời"]
    S6A --> E_A(["ENDING 1 · Đối Thủ Hóa Người Thương"])
    S6B --> E_B(["ENDING 2 · Liên Minh Thượng Đỉnh"])
    S6C --> E_C(["ENDING 3 · Chiến Thắng Cô Độc"])
```

---

### Tuyến nhân vật
* **Béatrice:** đồng phục học viện phép thuật châu Âu cách tân dự đêm hội — áo sơ mi trắng cổ cao, áo vest/corset nhung đỏ sẫm hoặc đen huyền, chân váy xếp ly tối màu, vòng tay/nhẫn đá thạch anh sẫm, dải lụa chúc may xanh thẫm thêu chỉ bạc quanh cổ tay phải (do Seraphine buộc); ánh mắt sắc bén, vừa kiêu hãnh vừa có nét quyến rũ khó lường khi muốn đánh lạc hướng đối thủ.
* **Adrian:** sơ mi tối màu cài cúc gọn gàng khoác áo vest/măng-tô dạ đen cổ điển, khuy cài bạc khắc biểu tượng học viện, thần thái lạnh lùng, ngạo nghễ nhưng ánh nhìn luôn dõi theo từng chuyển động của Béatrice với sự chiếm hữu khó giấu.
* **Seraphine:** bạn đồng minh thân thiết nhất của Béatrice, áo choàng len xám bạc, tóc tết; cười nhiều, luôn đứng sát hàng khán giả phía sau; kẻ âm thầm gài bùa.

**Twist cốt lõi:** Chính Seraphine — người bạn đồng minh thân thiết nhất của Béatrice — dùng bùa triệt lực gài trong dải lụa chúc may để làm suy yếu cô nhằm chiếm lấy cổ vật; còn Adrian — kẻ bề ngoài châm chọc và ghen tuông ngầm khi thấy Béatrice thân thiết với người khác — đã lặng lẽ dồn năng lượng của chính mình tiếp sức cho cô ngay từ khoảnh khắc cô bước lên bục đấu.

---

### S01 · Sảnh đấu phép thuật lúc nửa đêm — Bục đá & vòng ma trận (~32s)
**Bối cảnh & neo không gian:** Sảnh đá cổ điển của học viện phép thuật có cột vòm cao, vòng ma trận khắc chìm phát sáng tím xanh trên sàn ở trung tâm, bục đặt cổ vật phát sáng nhẹ ở phía trước kèm tấm bảng đá khắc điều khoản ván cược (nếu cổ vật không bừng sáng trước ba hồi chuông, quyền thừa kế thư viện cổ thuộc phe Adrian), cửa sổ kính vòm nhìn ra màn sương đêm, cửa lớn phía sau và hàng khán giả phía xa.

**Ánh sáng & màu sắc:** Ánh sáng tím xanh ma thuật từ vòng ma trận hòa với đèn treo vàng trầm; tông đỏ sẫm – đen nhung – tím xanh tạo không khí sang trọng, bí ẩn và đầy tính khiêu khích.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Sảnh đấu nửa đêm căng thẳng; Béatrice đứng ở trung tâm vòng ma trận, trên cổ tay phải buộc dải lụa chúc may xanh thẫm (Seraphine đã buộc cho cô trước giờ đấu); Adrian đứng khoanh tay gần cột đá quan sát cô với ánh mắt sắc lạnh.

Shot 2 (7s · Trung cảnh): Khi Béatrice cố dồn ma lực, tia sáng trên tay cô chập chờn yếu đi; Adrian khẽ nhíu mày, ánh nhìn lộ rõ sự bất mãn lẫn quan tâm ngầm.

Shot 3 (7s · Cận cảnh): Chiếc nhẫn/vòng đá trên tay Béatrice lóe lên tia sáng yếu ớt rồi khựng lại, dải lụa xanh thẫm nhói lên một vệt mờ; Adrian bước lên một nhịp tiến sát mép vòng ma trận.

Shot 4 (12s · Cận mặt & thoại):

**Adrian:** "Nếu ma lực của cô đã cạn, tốt nhất nên rút lui trước khi trở thành trò cười cho cả sảnh đường."

**Béatrice:** "Còn quá sớm để anh mừng. Đôi khi... người khiến anh bận tâm nhất mới là người giữ quân bài cuối." Ở hàng khán giả phía xa, Seraphine giơ tay chúc may, mỉm cười.

**[LỰA CHỌN 1: Quyến rũ hay phản đòn?]**
* **1A** · Nhánh Khiêu Khích & Quyến Rũ Đánh Lạc Hướng: Béatrice không lùi bước mà tiến sát mép vòng ma trận, hạ giọng đầy mê hoặc và khiêu khích để kéo Adrian vào thế đối đầu tâm lý. → `S02_A` (đặt cờ ADRIAN LỘ GHEN)
  * Béatrice dùng sự tự tin quyến rũ để che giấu việc ma lực đang bị kìm hãm, buộc Adrian lộ ra phản ứng thật.
* **1B** · Nhánh Tính Toán & Phản Đòn Lạnh Lùng: Béatrice giữ gương mặt điềm tĩnh, tung ra lời lẽ sắc bén chỉ thẳng sự can thiệp của kẻ đứng sau vòng ma trận. → `S02_B`
  * Béatrice giữ thế chủ động lạnh lùng, hướng mũi nhọn nghi ngờ ra ngoài vòng đấu.

### S02_A · Cảnh tiếp theo của 1A — Vẫn tại sảnh đấu (~30s)
**Bối cảnh & neo không gian:** Mép vòng ma trận, cột đá phía sau Adrian, dải lụa xanh thẫm trên cổ tay Béatrice.

**Ánh sáng & màu sắc:** Tím xanh dịu, ánh đỏ sẫm từ vest Béatrice hắt lên mặt Adrian.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Béatrice bước sát Adrian, nghiêng đầu, mỉm cười như thể cả sảnh chỉ có hai người.

Shot 2 (8s · Cận mặt & thoại): **Béatrice:** "Anh sợ tôi thắng, hay sợ tôi cười với người khác?" Khoảng cách thu hẹp; ghen tuông ngầm và sự giằng xé của Adrian lộ rõ.

Shot 3 (8s · Cận cảnh): Ánh mắt Adrian lướt xuống dải lụa trên cổ tay cô.

Shot 4 (6s · Cận mặt & thoại): **Adrian:** "Dải lụa đó... ai buộc lên tay cô?" Anh chợt nhận ra mình lỡ lời, quay mặt đi: "Đừng hiểu lầm. Trông nó không hợp với cô." Béatrice khẽ nhìn dải lụa, bỗng thấy nó nặng hơn lúc nãy.

→ `S02`.

### S02_B · Cảnh tiếp theo của 1B — Vẫn tại sảnh đấu (~30s)
**Bối cảnh & neo không gian:** Giữa vòng ma trận, dải lụa xanh thẫm, hàng khán giả phía xa.

**Ánh sáng & màu sắc:** Tím xanh lạnh, đèn treo vàng trầm hắt bóng dài.

**Shot & góc quay:**

Shot 1 (8s · Cận mặt & thoại): **Béatrice:** "Ma lực của tôi không cạn. Nó bị chặn, từ bên ngoài vòng."

Shot 2 (8s · Trung cảnh): Adrian khẽ nheo mắt, quét ánh nhìn khắp sảnh khán giả rồi quay về cô — không châm chọc nữa.

Shot 3 (8s · Cận cảnh): Anh bước đến sát; dải lụa trên cổ tay cô rung lên khi anh lại gần, như phản ứng với ma lực của anh.

Shot 4 (6s · Cận mặt & thoại): **Adrian:** "Đứng yên." Anh quyết định nhập cuộc.

→ `S02`.

### S02 · Sát mép vòng ma trận — Khi sự ghen tuông ngầm lộ diện (~32s)
**Bối cảnh & neo không gian:** Giữ nguyên vòng ma trận tím xanh trên sàn đá, bục đặt cổ vật, cột vòm cao, cửa sổ kính vòm sương đêm và cửa lớn phía sau.

**Ánh sáng & màu sắc:** Ánh sáng tím xanh hòa sắc vàng đèn sảnh chiếu rõ sự đối đầu đầy lực hút giữa Béatrice và Adrian.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Béatrice đứng sát phía trước Adrian, ánh mắt chạm nhau thẳng thắn; khi cô khẽ nghiêng người, biểu cảm của Adrian trở nên căng cứng và chiếm hữu hơn.

Shot 2 (7s · Cận cảnh): Bàn tay Adrian đưa ra bất ngờ giữ lấy cổ tay Béatrice, truyền vào một luồng sáng dịu giúp cổ vật trên bục phản ứng trở lại; dải lụa dưới ngón tay anh rung lên, nóng dần.

Shot 3 (8s · Trung cảnh): Béatrice khẽ mỉm cười khi cảm nhận nguồn năng lượng lạ nhưng quen thuộc đang chảy qua tay mình, nhận ra Adrian đã âm thầm tiếp sức, và nhớ ra ai đã buộc dải lụa đang nóng rát trên tay mình.

Shot 4 (10s · Cận mặt & thoại):

**Adrian:** "Đừng dùng ánh mắt đó với người khác... đặc biệt là khi cô còn chưa tự bảo vệ nổi mình."

**Béatrice:** "Anh đang ghen vì ánh nhìn của tôi, hay đang lo tôi sẽ thắng ván cược này?"

**[LỰA CHỌN 2: Thuận theo hay vạch mặt?]**
* **2A** · Nhánh Thuận Theo Dòng Năng Lượng Của Adrian: Béatrice giữ nguyên tay trong tay Adrian, khẽ cười đầy ẩn ý và để anh dẫn dắt luồng sức mạnh bật sáng cổ vật. → `S03_A` (đặt cờ TIN ADRIAN)
  * Sự ăn ý ngầm bùng nổ, biến thế yếu thành đòn phản công choáng ngợp.
* **2B** · Nhánh Vạch Mặt Kẻ Cài Bẫy Ngay Tức Khắc: Béatrice mượn luồng năng lượng vừa được tiếp thêm để lật ngược tình thế, chỉ thẳng kẻ đã gài bùa triệt lực. → `S03_B`
  * Dứt khoát, sắc sảo, bẻ gãy âm mưu của kẻ phản bội ngay trước mặt tất cả.

### S03_A · Cảnh tiếp theo của 2A — Vẫn tại sảnh đấu (~30s)
**Bối cảnh & neo không gian:** Giữa vòng ma trận, bục cổ vật, hàng khán giả phía xa.

**Ánh sáng & màu sắc:** Tím xanh bùng sáng dần thành trắng vàng, dải lụa xanh thẫm hóa xám.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Tay trong tay Adrian, Béatrice để luồng năng lượng dẫn dắt; cổ vật trên bục run lên rồi bừng sáng.

Shot 2 (8s · Cận cảnh): Ba hồi chuông vang; dải lụa trên cổ tay cô nứt thành những sợi bạc li ti.

Shot 3 (8s · Cận mặt): Ở hàng khán giả, Seraphine tái mặt, nụ cười vụt tắt.

Shot 4 (6s · Toàn cảnh): Seraphine xoay người chạy ra cửa lớn; Béatrice và Adrian nhìn nhau rồi cùng đuổi theo.

→ `S03`.

### S03_B · Cảnh tiếp theo của 2B — Vẫn tại sảnh đấu (~32s)
**Bối cảnh & neo không gian:** Giữa vòng ma trận, bục cổ vật, hàng khán giả phía xa; Béatrice giơ cổ tay phải có dải lụa lên cao.

**Ánh sáng & màu sắc:** Tím xanh sắc lạnh, một tia sáng bạc xé ngang sảnh.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Béatrice mượn luồng năng lượng của Adrian, bật thành xung sáng, giơ cổ tay có dải lụa ra trước cả sảnh.

Shot 2 (8s · Cận mặt & thoại): **Béatrice:** "Dải lụa này. Ai dạy cậu thêu chỉ bạc triệt lực, Seraphine?"

Shot 3 (8s · Toàn cảnh): Cả sảnh xôn xao quay về hàng khán giả; cổ vật bùng sáng ngay khi dải lụa nứt ra.

Shot 4 (8s · Trung cảnh): Seraphine lùi một bước rồi bỏ chạy ra cửa lớn; Béatrice đuổi theo, Adrian bước theo sau với ánh nhìn trầm lắng hơn.

→ `S03`.

### S03 · TWIST NGƯỜI CÀI BẪY & SỰ TIẾP SỨC NGẦM — Hành lang kính vòm lúc rạng sáng (~34s)
**Bối cảnh & neo không gian:** Hành lang kính vòm cổ điển bên ngoài sảnh đấu nhìn ra màn sương mờ khi trời hửng sáng, đèn hành lang vàng nhạt chiếu dọc lối đi và cửa lớn sảnh đấu mở hé phía sau; Seraphine bị dồn vào cuối hành lang bên ô cửa kính.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm, làm rõ bước ngoặt khi âm mưu bị phơi bày và tình cảm hai người đổi chiều.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Béatrice bước ra hành lang kính vòm; Adrian đi theo sau khi cổ vật hoàn tất phép thử; Seraphine đứng cuối hành lang, hai tay siết áo choàng.

Shot 2 (8s · Cận cảnh): Dải lụa cháy thành tro xanh, dấu ấn bùa triệt lực tan biến trên tay Béatrice, để lộ bằng chứng cho thấy người bạn đồng minh từng tỏ ra thân thiết mới là kẻ đứng sau hãm hại cô.

Shot 3 (10s · Cận mặt & thoại):

**Béatrice:** "Hóa ra người cười bên cạnh tôi suốt thời gian qua mới là kẻ muốn tôi gục ngã... còn anh lại là người âm thầm giữ tôi đứng vững."

**Adrian:** "Ta không làm vì lòng tốt. Chỉ là... thứ của Vespera này, không tới lượt kẻ khác chạm vào."

Shot 4 (10s · Lia máy ngang): Adrian đứng sát bên Béatrice bên ô cửa kính vòm, ánh mắt trầm xuống đầy cuốn hút; ở cuối hành lang, hai giám thị học viện bước tới.

**[LỰA CHỌN 3: Nghe hay giao nộp?]**
* **3A** · Để Seraphine nói hết lý do mình đã làm → `S04_A` (đặt cờ TIN ADRIAN)
* **3B** · Giao Seraphine cho giám thị Hội đồng ngay, không nghe giải thích → `S04_B`

### S04_A · Lời Seraphine — Hành lang kính vòm (~30s)
**Bối cảnh & neo không gian:** Cuối hành lang kính vòm, ô cửa kính mờ sương, tro xanh của dải lụa trên sàn.

**Ánh sáng & màu sắc:** Bình minh xanh nhạt, bóng Seraphine nhỏ lại trên nền kính.

**Shot & góc quay:**

Shot 1 (8s · Cận mặt): Seraphine ngước lên, nước mắt chạy dài nhưng giọng không run.

Shot 2 (10s · Cận mặt & thoại): **Seraphine:** "Tôi chỉ muốn một lần được ngồi vào bàn thư viện. Bùa của tôi đáng ra dập tắt cậu ngay lúc cậu bước lên bục... nhưng có ai đó cứ bù lại từng chút một. Là anh ta."

Shot 3 (6s · Cận mặt): Béatrice quay sang Adrian; anh không phủ nhận, chỉ nhìn ra cửa kính.

Shot 4 (6s · Toàn cảnh): Hai giám thị đưa Seraphine đi; tiếng bước chân xa dần.

→ `S04`.

### S04_B · Bản ghi cổ vật — Hành lang kính vòm (~30s)
**Bối cảnh & neo không gian:** Hành lang kính vòm; giám thị cầm một tấm bản ghi bằng đá nhỏ do cổ vật nhả ra sau phép thử.

**Ánh sáng & màu sắc:** Bình minh xanh nhạt, tấm bản ghi phát sáng tím nhẹ.

**Shot & góc quay:**

Shot 1 (8s · Trung cảnh): Hai giám thị giữ Seraphine, không để cô kịp nói; cô quay đi, môi mím chặt.

Shot 2 (8s · Cận cảnh): Giám thị đọc bản ghi cổ vật: một dòng năng lượng nền chảy vào bục từ khoảnh khắc Béatrice bước lên, mang dấu của phe Adrian.

Shot 3 (8s · Cận mặt): Béatrice nhìn Adrian; anh quay mặt đi, vành tai đỏ.

Shot 4 (6s · Toàn cảnh): Giám thị đưa Seraphine đi; Béatrice và Adrian đứng lại bên ô cửa.

→ `S04`.

### S04 · Phán quyết của Hội đồng — Sảnh đấu, rạng sáng (~30s)
**Bối cảnh & neo không gian:** Béatrice và Adrian được giám thị triệu trở lại sảnh đấu sau khi Seraphine bị đưa đi; sảnh đã vắng khán giả, vòng ma trận tắt hẳn, bục cổ vật yên lặng; bảng đá khắc điều khoản ván cược dựng bên bục; giám thị chủ tọa đứng cạnh bảng đá cầm bút khắc; Béatrice và Adrian đứng đối diện nhau.

**Ánh sáng & màu sắc:** Ánh bình minh nhạt lọt qua cửa sổ kính vòm thay cho tím xanh ma thuật; vệt vàng trên mặt đá.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Chuông sớm vang; giám thị chủ tọa tuyên cổ vật đã bừng sáng trước ba hồi chuông, bắt đầu khắc tên Béatrice lên bảng đá.

Shot 2 (8s · Cận cảnh): Mũi bút khắc lướt trên đá, lớp bụi mịn rơi xuống; dòng chữ "quyền thừa kế thư viện cổ" đổi chủ.

Shot 3 (8s · Cận mặt & thoại): Adrian bước lên ký nhận thua trước cả sảnh. **Adrian:** "Phe tôi nhận thua." Giọng đều, nhưng bàn tay cầm bút hơi siết.

Shot 4 (7s · Trung cảnh): Giám thị trao Béatrice ấn thư viện cổ; Adrian đã quay đi ra cửa lớn, để lại một nhịp nhìn khó đoán.

→ `S05`.

### S05 · Ánh sáng đầu ngày trên hành lang đá — Khi sương đêm tan hết (~32s)
**Bối cảnh & neo không gian:** Hành lang đá cổ châu Âu nhìn ra khuôn viên học viện và màn sương tan dần dưới ánh sáng đầu ngày, lan can và ô cửa vòm gọn gàng; Adrian đã đợi sẵn ở đây, Béatrice bước ra từ sảnh với ấn trong tay.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt dịu dàng thay thế sắc tím xanh u ám của đêm đấu phép.

**Shot & góc quay:**

Shot 1 (8s · Toàn cảnh): Ánh sáng đầu ngày rọi xuống hành lang đá; Béatrice và Adrian cùng đứng bên khung cửa vòm, thần thái nhẹ nhõm và cuốn hút.

Shot 2 (8s · Trung cảnh): Hai người trao nhau ánh nhìn trầm tĩnh, khoảng cách gần gũi nhưng đầy ăn ý.

Shot 3 (8s · Cận cảnh): Ánh mắt tự tin và nụ cười nhẹ của Béatrice; trong tay cô là ấn thư viện cổ, còn tiếng chuông sớm từ sảnh vọng tới như vừa chốt lại tên cô trên bảng đá.

Shot 4 (8s · Toàn cảnh chậm): Khung hình giữ ổn định trong ánh sáng buổi sớm, chờ cô lên tiếng.

**[LỰA CHỌN 4: Đáp lại Adrian thế nào?]**
* **4A** · Nhánh Đáp Lại Sự Chiếm Hữu Bằng Rung Động: Béatrice khẽ bước tới gần Adrian hơn, nụ cười sắc sảo nhường chỗ cho sự dịu dàng và thừa nhận tình cảm thật. → `S06_A`
  * `locked:` cần cờ ADRIAN LỘ GHEN (đi 1A) hoặc cờ TIN ADRIAN (đi 2A hoặc 3A) — gợi ý: "Cô chưa hề mở lòng với Adrian đêm nay — cần đi 1A, 2A hoặc 3A".
* **4B** · Nhánh Giữ Thế Chủ Động Song Hành: Béatrice gật đầu thừa nhận sự giúp đỡ của Adrian nhưng giữ phong thái kiêu hãnh ngang hàng để cùng anh bước tiếp. → `S06_B`
* **4C** · Nhánh Nhận Quyền Thừa Kế Rồi Rời Đi Một Mình: Béatrice lấy phần thắng, cảm ơn lạnh nhạt và bước đi trước khi anh kịp mở lời. → `S06_C`

### S06_A · Bước tới gần — Hành lang đá, ánh sáng đầu ngày (~28s)
**Bối cảnh & neo không gian:** Hành lang đá, khung cửa vòm nhìn ra khuôn viên; tro xanh của dải lụa vương trên đế giày Béatrice.

**Ánh sáng & màu sắc:** Vàng nhạt ban mai phủ lên hai người, bóng đổ chạm vào nhau.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Béatrice khẽ bước tới; nụ cười sắc sảo nhường chỗ cho ánh mắt dịu lại.

Shot 2 (7s · Cận cảnh): Adrian nhìn xuống bàn tay cô đang chạm vào khuy cài bạc trên áo anh, không lùi.

Shot 3 (7s · Cận mặt): Anh không còn giữ vẻ lạnh lùng; yết hầu khẽ chuyển động.

Shot 4 (7s · Toàn cảnh): Gió buổi sớm cuốn tro xanh khỏi sàn đá, cả hai đứng sát nhau bên cửa vòm.

→ `END_DOI_THU_HOA_NGUOI_THUONG`.

### S06_B · Bàn tay ngang hàng — Hành lang đá, ánh sáng đầu ngày (~28s)
**Bối cảnh & neo không gian:** Hành lang đá, khung cửa vòm, ấn thư viện cổ trong tay Béatrice.

**Ánh sáng & màu sắc:** Vàng nhạt ban mai, ánh bạc của ấn thư viện lóe trên tay cô.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Béatrice gật đầu thừa nhận sự giúp đỡ của anh, nhưng cằm vẫn ngẩng cao.

Shot 2 (7s · Cận cảnh): Cô chìa tay ra như với một đối thủ ngang vai, không phải như với một ân nhân.

Shot 3 (7s · Cận mặt): Adrian nhếch môi, lần đầu mỉm cười thật.

Shot 4 (7s · Cận cảnh): Hai bàn tay siết nhau; ấn thư viện sáng nhẹ giữa hai lòng tay.

→ `END_LIEN_MINH_THUONG_DINH`.

### S06_C · Bước đi trước — Hành lang đá, ánh sáng đầu ngày (~28s)
**Bối cảnh & neo không gian:** Hành lang đá, cửa vòm, lối xuống khuôn viên học viện ở cuối hành lang.

**Ánh sáng & màu sắc:** Xanh xám lạnh pha vàng nhạt, hành lang kéo dài thành một đường một chiều.

**Shot & góc quay:**

Shot 1 (7s · Cận mặt & thoại): **Béatrice:** "Cảm ơn vì đêm qua. Hết rồi." Giọng lạnh, ngắn.

Shot 2 (7s · Cận cảnh): Adrian đưa tay lên, định gọi tên cô, bàn tay dừng lại giữa chừng.

Shot 3 (7s · Trung cảnh): Béatrice quay đi, ấn thư viện trong tay, không ngoảnh lại.

Shot 4 (7s · Toàn cảnh): Tiếng bước chân xa dần dọc hành lang đá; Adrian đứng lại một mình bên cửa vòm.

→ `END_CHIEN_THANG_CO_DON`.

---

### CÁC KẾT CỤC

#### END_DOI_THU_HOA_NGUOI_THUONG · ENDING 1 – Đối Thủ Hóa Người Thương *(True)*
**Thoại kết:** **Béatrice:** "Anh che giấu sự quan tâm kỹ đến thế... nhưng lại để lộ hết qua từng bước chắn trước mặt em." — **Adrian:** "Đừng biến điều đó thành thói quen... nếu em không định ở lại."

**Lời dẫn (VO / Dòng kết):** "Từ đối đầu trên vòng ma trận đến sự gắn kết lặng lẽ khi bình minh lên, ranh giới giữa địch và thương chưa bao giờ mong manh đến thế."

Cách đạt: chọn 4A (cần 1A, hoặc 2A, hoặc 3A). Chơi lại từ `S05` để thử 4B/4C; từ `S01` chọn 1B rồi 2B, 3B để thấy 4A bị khóa.

#### END_LIEN_MINH_THUONG_DINH · ENDING 2 – Liên Minh Thượng Đỉnh *(Bittersweet)*
**Thoại kết:** **Béatrice:** "Ván cược này em thắng... nhưng phần thú vị nhất mới vừa bắt đầu."

**Lời dẫn (VO / Dòng kết):** "Giữa những âm mưu của học viện, họ chọn đứng cạnh nhau như hai thế lực không ai có thể khuất phục."

Cách đạt: chọn 4B. Chơi lại từ `S05`.

#### END_CHIEN_THANG_CO_DON · ENDING 3 – Chiến Thắng Cô Độc *(Bad)*
Béatrice giữ trọn quyền thừa kế thư viện cổ, nhưng ngồi vào bàn dài một mình; kẻ đã tiếp sức cho cô từ đầu đêm không còn là người cô đứng cạnh. **Lời dẫn:** "Cô thắng ván cược, và thua đúng người đã giữ cô đứng vững." Cách đạt: chọn 4C. Chơi lại từ `S05`.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Thêm 2 cờ: `adrian_lo_ghen` (đặt 1A, đọc 4A) và `tin_adrian` (đặt 2A hoặc 3A, đọc 4A); bản gốc không có cờ.
* Chia `S04`: bản gốc có hai nhánh 3A/3B dẫn thẳng vào hai kết; nay 3A/3B dời thành lựa chọn 4 (4A/4B) ở `S05`, còn lựa chọn 3 mới là "nghe hay giao nộp Seraphine" (`S04_A`/`S04_B`). Giữ nguyên lời thoại và tên hai kết cục gốc.
* Thêm kết cục thứ 3 `END_CHIEN_THANG_CO_DON` (Bad); gán loại: `END_DOI_THU_HOA_NGUOI_THUONG` = True, `END_LIEN_MINH_THUONG_DINH` = Bittersweet; bản gốc chưa ghi loại. Bỏ ghi chú "(KB 47)".
* Khóa 4A theo cờ (bản gốc cả hai nhánh đều mở): chỉ khi Béatrice đã từng mở lòng với Adrian (1A, 2A hoặc 3A).
* Gài sẵn đạo cụ/nhân vật trước khi dùng: dải lụa chúc may do Seraphine buộc ở S01 (bùa triệt lực nằm trong dải lụa, nay hiện trên hình), Seraphine có mặt từ S01 và lộ diện ở S03 thay vì chỉ được nhắc trong thoại; tấm bảng điều khoản ván cược ở S01 và dòng chữ đổi chủ ở S05 giải thích "ván cược công khai", "thư viện cổ/quyền thừa kế"; có 3 nhân vật có tên nhưng mỗi khung hình chỉ ≤ 2 người.
* Hai nhánh 2A/2B nay là hai cảnh khác nhau (`S03_A` cổ vật bừng sáng nhờ dẫn dắt, `S03_B` vạch mặt giữa sảnh) thay vì cùng dẫn tới một cảnh vạch mặt.
* Giải thích điều gốc để lửng: Adrian tiếp sức từ lúc Béatrice bước lên bục được xác nhận qua lời Seraphine (3A) hoặc bản ghi cổ vật (3B), nên đúng ở mọi đường.
* Thêm 4 cảnh mới (14 cảnh + 3 kết = 17): `S04` (cầu nối trung lập: Hội đồng khắc tên Béatrice, Adrian ký nhận thua — giải thích bảng đá ván cược thay vì đổi dòng chữ ngoài màn ảnh) và `S06_A`/`S06_B`/`S06_C` (mỗi kết cục có cảnh dẫn riêng, nút 4A/4B/4C không còn nhảy thẳng vào kết).
* Bỏ phần Prompt AI (Mức 1 không có prompt).

**Kiểm tra tổ hợp cờ ở lựa chọn có khóa (LỰA CHỌN 4)**
* ADRIAN LỘ GHEN = không và TIN ADRIAN = không (đi 1B, 2B, 3B): mở 4B, 4C; 4A khóa có lý do.
* Mọi tổ hợp khác (ít nhất một cờ): mở 4A, 4B, 4C.
* Cả 3 kết cục tới được từ `S01`; không ngõ cụt.

**Thời lượng ước tính** (cảnh ~28–34s, kết cục ~18–24s): ngắn nhất ~296s (qua 2A) · trung vị ~300s · dài nhất ~304s (qua 2B). Mỗi đường 9 cảnh + 1 kết, 4 lựa chọn; tổng toàn kịch bản 14 cảnh + 3 kết = 17.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 (nghe hay giao nộp Seraphine) — hai cảnh khác nhau nhưng cùng tiết lộ một sự thật, chỉ khác cách người chơi biết; chỉ 3A đặt cờ.

**Sửa logic (vòng kiểm tra)**
* `S01`/`S02`: nói rõ Seraphine buộc dải lụa trước giờ đấu và Béatrice nhớ ra điều đó ở `S02`; nếu không, 2B (vạch mặt Seraphine) và 1B (Béatrice nghi kẻ từ ngoài vòng) thiếu căn cứ trên hình.
* Cờ `tin_adrian`/gợi ý khóa 4A: lời khóa cũ "chưa có lý do tin" mâu thuẫn với `S02` shot 3 và `S03` (ở mọi đường Béatrice đã biết Adrian tiếp sức) → đổi thành "chưa hề mở lòng với Adrian đêm nay" (card, `S05`, "Cờ là gì?", ghi chú); logic cờ giữ nguyên.
* `S04`: thêm cầu nối từ hành lang kính vòm về sảnh đấu (giám thị triệu hai người); `S05`: Adrian đã đợi sẵn ở hành lang đá (trước đó ra cửa lớn ở `S04`).
* Sửa lại số liệu thời lượng đường ngắn/dài nhất theo tổng thật (~296s / ~304s).
* Chưa sửa: LỰA CHỌN 3 (3B không đặt cờ dù `S04_B` cũng tiết lộ Adrian tiếp sức) — giữ vì nếu 3B đặt cờ thì khóa 4A không bao giờ còn khóa.

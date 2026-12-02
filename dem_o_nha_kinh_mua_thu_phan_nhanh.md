# KỊCH BẢN PHÂN NHÁNH — ĐÊM Ở NHÀ KÍNH MÙA THU (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `dem_o_nha_kinh_mua_thu.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi nước) · thị trấn ven đồi châu Âu, tên nhân vật Camille, Julien, Étienne · tiền tệ không xuất hiện |
| Thể loại · cơ chế | Ngôn tình châu Âu – Hiểu lầm năm xưa – Tái ngộ & lời thú nhận · Camille muốn dọn đồ rồi rời đi; cái giá là phải chọn biết sự thật và mở lòng, hay bỏ đi với hiểu lầm cũ. Twist: Julien âm thầm trả nợ gia đình cô, mua lại khu đất và nhà kính, rồi chuyển nhượng đứng tên Camille |
| Chế độ trạng thái | `free` — 2 cờ |
| Bối cảnh chính | A: Nhà kính cũ bên sườn đồi, bàn gỗ dài đặt bản vẽ phục dựng (S01, S02_A, S02_A2, S02_B2, S02_B3) · B: Lối đi lát đá trong vườn, hiên nhà kính chạng vạng → sáng hôm sau (S02_B, S03–S06) · phụ: con dốc và nhà gỗ ông Étienne dưới chân dốc, đêm (S04_C, S04_C2 — chỉ trên đường 4C) |
| Nhân vật | `camille` Camille (nữ chính, áo dạ kem, khăn choàng mỏng) · `julien` Julien (kiến trúc sư phục dựng, áo len cổ lọ tối dưới áo dạ sẫm) · `etienne` ông Étienne (người làm vườn lâu năm, áo lao động tối màu — xuất hiện ở S02_B và S04_C2). Tối đa 2 nhân vật có tên trong một khung hình |
| Cờ 1 · `biet_khoan_no` · ĐÃ BIẾT JULIEN GÁNH KHOẢN NỢ | **Cờ là gì?** Camille đã biết chính Julien đã trả các khoản nợ gia đình cô và chịu tiếng xấu thay. Đặt ở 1B hoặc 2B · đọc ở 4B và 5A · gợi ý khóa: "Cô chưa biết anh đã làm gì suốt năm năm qua." / "She doesn't know yet what he has done for five years." |
| Cờ 2 · `mo_long` · ĐÃ MỞ LÒNG VỚI JULIEN | **Cờ là gì?** Camille đã chủ động nói với Julien điều mình biết hoặc nắm tay anh — cô cho anh thấy mình còn nhớ. Đặt ở 3A hoặc 4A · đọc ở 5A · gợi ý khóa: "Cô chưa nói với anh rằng mình cũng chưa quên." / "She hasn't told him she never forgot either." |
| Kết cục | `END_TRO_VE_BEN_NHAU` (True, chọn 5A, cần cả 2 cờ) · `END_LOI_CHUA_NOI_HET` (Bittersweet, chọn 5B) · `END_CHIA_KHOA_TREN_BAN` (Bad, chọn 5C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Nhà kính chiều thu · Camille gặp lại Julien bên bản vẽ phục dựng · tách trà nóng"] --> C1{"LỰA CHỌN 1: Camille phản ứng?"}
    C1 -->|"1A · Chất vấn lý do im lặng suốt năm năm"| S2A["S02_A · A: Bản vẽ giữ nguyên khu vườn cũ · ghi chú quen thuộc · Julien kể chuyện năm xưa"]
    C1 -->|"1B · Cầm bản vẽ bước ra vườn (đặt cờ biet_khoan_no)"| S2B["S02_B · B: Lối đi lát đá · ông Étienne kể ai đã trả nợ"]
    S2A --> C2{"LỰA CHỌN 2: Camille nói gì?"}
    C2 -->|"2A · Trách nhẹ sự tự quyết một mình của Julien"| S2A2["S02_A2 · A: Góc nhà kính · gốc hồng của mẹ được giâm lại"]
    S2A2 --> S3
    C2 -->|"2B · Hỏi về giấy tờ sở hữu và khoản nợ (đặt cờ biet_khoan_no)"| S3
    S2B --> C3{"LỰA CHỌN 3: Quay lại với Julien?"}
    C3 -->|"3A · Nói thẳng điều vừa nghe (đặt cờ mo_long)"| S2B2["S02_B2 · A: Trong nhà kính · Camille nói thẳng · Julien thừa nhận"]
    S2B2 --> S3
    C3 -->|"3B · Giữ im lặng, chờ xem anh có tự nói"| S2B3["S02_B3 · A: Trong nhà kính · Julien vá ô kính nứt"]
    S2B3 --> S3
    S3["S03 · B: Hiên nhà kính chạng vạng · chìa khóa cũ và hồ sơ chuyển nhượng đứng tên Camille"] --> C4{"LỰA CHỌN 4: Đáp lại Julien?"}
    C4 -->|"4A · Nắm tay anh, thừa nhận chưa từng quên (đặt cờ mo_long)"| S4A["S04_A · B: Dưới đèn vách · hai bàn tay chạm nhau"]
    C4 -->|"4B · Mỉm cười, khép hiểu lầm bằng tin tưởng mới (cần cờ biet_khoan_no: đi 1B hoặc 2B)"| S4B["S04_B · B: Trà nóng và bản vẽ mới trải trên bàn"]
    C4 -->|"4C · Đặt chìa khóa lại, xin một đêm một mình"| S4C["S04_C · B: Con dốc trong sương · Julien ở lại cổng"]
    S4A --> S5
    S4B --> S5
    S4C --> S4C2["S04_C2 · B: Nhà gỗ ông Étienne dưới chân dốc · bát canh nóng"]
    S4C2 --> S5
    S5["S05 · B: Sáng hôm sau trên hiên nhà kính · chìa khóa, hồ sơ và hai tách nóng trên bàn"] --> C5{"LỰA CHỌN 5: Camille quyết định?"}
    C5 -->|"5A · Ký tên vào kế hoạch phục dựng, ở lại (cần cờ biet_khoan_no: đi 1B hoặc 2B; cần cờ mo_long: đi 3A hoặc 4A)"| S6A["S06_A · B: Nét bút trên bản vẽ"]
    C5 -->|"5B · Nhận chìa khóa, lên chuyến xe sáng, hẹn mùa xuân"| S6B["S06_B · B: Chuyến xe đầu ngày dưới chân đồi"]
    C5 -->|"5C · Để chìa khóa lại trên bàn, rời đi không nói"| S6C["S06_C · B: Chiếc chìa khóa nằm lại trên bàn gỗ"]
    S6A --> E1(["ENDING 1 · Trở Về Bên Nhau"])
    S6B --> E2(["ENDING 2 · Lời Chưa Nói Hết"])
    S6C --> E3(["ENDING 3 · Chìa Khóa Trên Bàn"])
```

---

### S01 · Nhà kính cũ bên sườn đồi — Chiều thu se lạnh (~40s)
**Bối cảnh & neo không gian:** Nhà kính khung sắt đen/gỗ cũ giữa khu vườn mùa thu, bàn gỗ dài đặt bản vẽ phục dựng và tách trà nóng ở trung tâm, chậu cây lá rụng nhẹ, cửa kính lớn mở ra lối đi lát đá và đồi sương phía xa.

**Ánh sáng & màu sắc:** Ánh sáng chiều thu vàng nhạt xuyên qua các ô kính tạo vệt sáng ấm dịu trên nền lá rụng và khung sắt sẫm; tông kem – nâu gỗ – vàng thu – xanh sương tạo cảm giác hoài niệm, lắng đọng.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Căn nhà kính ngập ánh chiều thu dịu nhẹ; Camille bước vào qua khung cửa kính, tay siết nhẹ vạt khăn choàng.

Shot 2 (Trung cảnh): Julien đứng cạnh bàn gỗ gập bản vẽ lại, ngước lên nhìn Camille — khoảng lặng ngắn khi ánh mắt hai người chạm nhau.

Shot 3 (Cận cảnh): Tách trà nóng đặt trên bản vẽ kiến trúc có nét phác thảo khu vườn cũ của Camille.

Shot 4 (Cận mặt & thoại):

**Camille:** "Anh quay lại đây làm gì? Chẳng phải năm năm trước anh đã chọn rời đi rồi sao?"

**Julien:** "Tôi chưa bao giờ rời đi khỏi nơi này, Camille. Chỉ là lúc đó tôi không có tư cách đứng cạnh em."

**[LỰA CHỌN 1: Camille phản ứng?]**
* **1A** · Camille chất vấn thẳng lý do anh im lặng suốt năm năm → `S02_A`
* **1B** · Camille bước tới bàn cầm bản vẽ lên, giọng chùng xuống vì thấy nét vẽ quen thuộc, rồi mang nó ra lối đi vườn cho thoáng đầu → `S02_B` (đặt cờ `biet_khoan_no`)

### S02_A · Những dòng ghi chú trên bản vẽ — Vẫn trong nhà kính (~35s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ dài, bản vẽ phục dựng, tách trà nóng và khung cửa kính nhìn ra khu vườn thu.

**Ánh sáng & màu sắc:** Ánh chiều tà chuyển dần sang sắc vàng cam ấm hơn, hắt ngang gương mặt hai nhân vật làm rõ những cảm xúc giấu kín.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Julien mở rộng bản vẽ, chỉ vào từng góc cây và bậc thềm đá mà anh đã giữ nguyên theo ký ức của Camille.

Shot 2 (Cận cảnh): Ngón tay Camille lướt qua dòng chữ ghi chú nhỏ ở góc bản vẽ — nét chữ cô viết năm mười bảy tuổi, danh sách các loài hoa của mẹ cô.

Shot 3 (Cận mặt & thoại):

**Camille:** "Anh đã biết chuyện gia đình tôi năm xưa?"

**Julien:** "Tôi biết từ đêm trước khi em rời đi. Nếu tôi ở lại lúc đó, người ta sẽ nói tôi bám víu vào đống đổ nát của nhà em."

**Camille:** "Và rồi anh chọn cách im lặng để tự chịu tiếng xấu một mình?"

**[LỰA CHỌN 2: Camille nói gì?]**
* **2A** · Camille trách nhẹ sự tự quyết một mình của Julien → `S02_A2`
* **2B** · Camille hỏi về giấy tờ sở hữu khu vườn và nhà kính hiện tại; Julien ngập ngừng rồi rút từ bản vẽ ra xấp biên nhận nhỏ — các khoản nợ của cha cô, đều đã tất toán → `S03` (đặt cờ `biet_khoan_no`)

### S02_B · Lối đi lát đá giữa vườn thu — Ngoài nhà kính (~35s)
**Bối cảnh & neo không gian:** Lối đi lát đá giữa luống hoa cúc cuối mùa, nhà kính phía sau lưng; Camille cầm bản vẽ cuộn, ông Étienne đang cắt tỉa cành.

**Ánh sáng & màu sắc:** Nắng chiều vàng cam xiên qua tán cây, lá thu rơi trên đá.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Camille mở bản vẽ trên lối đi, ngón tay chạm vào nét chữ năm mười bảy tuổi của mình; ông Étienne ngừng kéo cắt, nhận ra cô.

Shot 2 (Cận mặt & thoại):

**Étienne:** "Cô Camille... Cậu chủ trẻ đã trả hết nợ nhà cô, trong ba năm trời. Tối nào cậu cũng ngồi bên bản vẽ ấy."

**Camille:** "Anh ấy chưa bao giờ nói với tôi."

**Étienne:** "Cậu bảo tôi đừng nói. Nhưng tôi già rồi, tôi không giữ kín được."

**[LỰA CHỌN 3: Quay lại với Julien?]**
* **3A** · Quay lại nhà kính, nói thẳng với Julien điều mình vừa nghe → `S02_B2` (đặt cờ `mo_long`)
* **3B** · Giữ im lặng về điều vừa biết, chờ xem anh có tự nói ra không → `S02_B3`

### S02_A2 · Gốc hồng của mẹ — Góc nhà kính (~35s)
**Bối cảnh & neo không gian:** Góc trong cùng của nhà kính, luống hồng leo cũ mới được trồng lại dọc khung sắt đen; bản vẽ vẫn mở trên bàn gỗ xa xa.

**Ánh sáng & màu sắc:** Nắng chiều vàng cam lọc qua ô kính cũ, cánh hồng muộn ánh lên ấm.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Julien không biện hộ; anh chỉ dẫn Camille tới góc nhà kính, nơi những gốc hồng của mẹ cô đã được giâm lại từ cành cũ.

Shot 2 (Cận cảnh): Ngón tay Camille chạm vào một cánh hồng, nhận ra đúng giống mẹ cô từng trồng.

Shot 3 (Cận mặt & thoại):

**Julien:** "Tôi không biết giải thích sao cho đủ. Nên tôi để cho khu vườn trả lời."

**Camille:** "Anh vẫn chưa nói gì về năm năm đó."

**Julien:** "Ra hiên đi. Trời sắp tối, và còn một thứ em cần thấy."

→ `S03`.

### S02_B2 · Nói thẳng giữa những ô kính — Trong nhà kính (~35s)
**Bối cảnh & neo không gian:** Bàn gỗ dài, bản vẽ cuộn mới được Camille đặt lại; Julien đang nghiêng người trên khung kính, một ô kính nứt đã được vá.

**Ánh sáng & màu sắc:** Nắng cuối chiều xiên qua ô kính vá, vệt sáng lệch trên nền đá.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Camille bước vào, đặt bản vẽ xuống; Julien ngẩng lên, nhận ra sự thay đổi trong ánh mắt cô.

Shot 2 (Cận mặt & thoại):

**Camille:** "Ông Étienne nói anh đã trả hết nợ nhà em."

**Julien:** "Ông ấy hứa với tôi sẽ im lặng."

**Camille:** "Ông ấy già rồi, không giữ kín được nữa."

Shot 3 (Cận cảnh): Julien đặt dụng cụ xuống, thở ra, vai chùng xuống: "Vậy thì em đã biết. Ra hiên đi, còn một thứ nữa em cần thấy."

→ `S03`.

### S02_B3 · Chờ trong nhà kính — Trong nhà kính (~35s)
**Bối cảnh & neo không gian:** Nhà kính cuối chiều, Julien đang vá một ô kính nứt bằng mảnh kính cũ; Camille đứng ở cửa, bản vẽ cuộn trong tay.

**Ánh sáng & màu sắc:** Nắng chiều thu chuyển cam, bóng khung sắt dài trên nền đá.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Camille lặng lẽ bước vào, giả vờ chưa biết gì; Julien không ngẩng lên, cặm cụi vá ô kính.

Shot 2 (Cận cảnh): Mảnh kính cũ cứa xước ngón tay Julien; anh lau máu vào vạt áo, không nhắc gì, tiếp tục làm.

Shot 3 (Cận mặt & thoại):

**Julien:** "Trời tối rồi. Ra hiên đi, tôi có thứ muốn đưa em xem."

→ `S03`.

### S03 · TWIST BÍ MẬT ĐƯỢC GỠ BỎ — Hành lang đá & hiên nhà kính lúc chạng vạng (~40s)
**Bối cảnh & neo không gian:** Hiên nhà kính lát đá nối ra lối đi nhỏ trong vườn, ghế gỗ đặt bên hiên, đèn lồng/đèn vách vàng ấm bật sáng khi trời sập tối. Julien đưa Camille ra hiên, mang theo một chiếc hộp gỗ cũ đựng chìa khóa và hồ sơ.

**Ánh sáng & màu sắc:** Ánh đèn vách vàng ấm hòa cùng sắc xanh tím chạng vạng, tạo không khí thân mật và sâu lắng khi sự thật được mở ra.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Julien bước ra hiên cùng Camille, mở hộp gỗ, đặt chiếc chìa khóa cũ và hồ sơ chuyển nhượng hợp pháp đã đứng tên cô từ lâu lên bàn gỗ — anh đã mua lại khu đất từ phiên đấu giá năm xưa, rồi chuyển nhượng sang tên cô.

Shot 2 (Cận cảnh): Gương mặt Camille thoáng bàng hoàng khi nhận ra người "lạnh nhạt" năm xưa lại là người âm thầm giữ gìn toàn bộ kỷ niệm của cô.

Shot 3 (Cận mặt & thoại):

**Julien:** "Khu vườn này chưa từng thuộc về ai khác. Tôi chỉ giữ hộ em cho tới khi em đủ bình yên để quay lại."

**Camille:** "Tại sao anh không bao giờ nói cho em biết?"

**Julien:** "Vì tôi muốn em quay lại vì chính mình, không phải vì mang ơn."

Shot 4 (Lia máy ngang): Khoảng cách giữa hai người thu hẹp lại trong ánh đèn hiên ấm áp.

**[LỰA CHỌN 4: Đáp lại Julien?]**
* **4A** · Camille nắm lấy tay Julien, thừa nhận mình cũng chưa từng quên được anh → `S04_A` (đặt cờ `mo_long`)
* **4B** · Camille khẽ mỉm cười, khép lại những năm tháng hiểu lầm bằng sự tin tưởng mới (cần cờ ĐÃ BIẾT JULIEN GÁNH KHOẢN NỢ: đi 1B hoặc 2B) → `S04_B`; *locked: cô chưa biết anh đã làm gì suốt năm năm nên chưa thể tin tưởng thật sự*
* **4C** · Camille đặt chiếc chìa khóa lại trên bàn, xin một đêm một mình để nghĩ → `S04_C`

### S04_A · Hai bàn tay dưới đèn vách — Hiên nhà kính, đêm (~35s)
**Bối cảnh & neo không gian:** Hiên đá, ghế gỗ, đèn vách vàng ấm, sương bắt đầu xuống vườn.

**Ánh sáng & màu sắc:** Vàng ấm của đèn vách và xanh tím của đêm thu.

**Shot & góc quay:**

Shot 1 (Cận cảnh): Bàn tay Camille phủ lên tay Julien trên mép bàn gỗ, cạnh chiếc chìa khóa cũ.

Shot 2 (Cận mặt & thoại):

**Julien:** "Họ nói tôi lợi dụng lúc nhà em sa sút."

**Camille:** "Còn em thì nói anh là người duy nhất không bỏ rơi nơi này."

Shot 3 (Trung cảnh): Hai người ngồi cạnh nhau trên ghế gỗ, trò chuyện đến khi đèn vách mờ dần.

→ `S05`.

### S04_B · Trà nóng và bản vẽ mới — Hiên nhà kính, đêm (~35s)
**Bối cảnh & neo không gian:** Bàn gỗ trên hiên, bản vẽ phục dựng trải rộng, hai tách trà nóng bốc hơi.

**Ánh sáng & màu sắc:** Vàng ấm của đèn vách, hơi nước từ tách trà tạo quầng mờ.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Julien trải một tờ bản vẽ mới lên bàn, chỉ vào chỗ trống ở góc vườn.

Shot 2 (Cận mặt & thoại):

**Camille:** "Còn chỗ này, anh định để làm gì?"

**Julien:** "Chờ em viết nốt vào."

Shot 3 (Cận cảnh): Camille cầm bút, dừng lại ở góc giấy, chưa viết.

→ `S05`.

### S04_C · Con dốc trong sương — Lối đi xuống đồi, đêm (~30s)
**Bối cảnh & neo không gian:** Lối đi dốc lát đá nối nhà kính với cổng vườn, sương dày, đèn cổng vàng nhạt; Julien đứng ở cổng.

**Ánh sáng & màu sắc:** Xanh tím đêm lạnh, ánh đèn cổng vàng nhạt mờ trong sương.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Camille bước một mình xuống con dốc trong sương, chiếc khăn choàng bay nhẹ.

Shot 2 (Cận cảnh): Julien đứng nguyên ở cổng vườn, không đuổi theo, tay cầm đèn lồng.

Shot 3 (Cận mặt): Camille dừng lại giữa dốc, ngoái nhìn ánh đèn nhà kính rồi bước tiếp.

→ `S04_C2`.

### S04_C2 · Bếp nhà ông Étienne — Căn nhà gỗ dưới chân dốc, đêm (~30s)
**Bối cảnh & neo không gian:** Căn nhà gỗ nhỏ của ông Étienne dưới chân dốc, lò sưởi, bàn gỗ nhỏ; trên tường có tấm ảnh nhà kính đổ nát chụp vài năm trước.

**Ánh sáng & màu sắc:** Ánh lò sưởi cam ấm trên gỗ tối, ngoài cửa sổ là sương xanh tím.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Camille gõ cửa; ông Étienne mở, không hỏi, kéo ghế và rót cho cô một bát canh nóng.

Shot 2 (Cận cảnh): Camille nhìn tấm ảnh nhà kính đổ nát trên tường — ngay bên cạnh là tấm ảnh chính nhà kính ấy sáng đèn giữa đêm, các ô kính đã được vá lại.

Shot 3 (Cận mặt & thoại):

**Étienne:** "Cậu ấy thắp đèn nhà kính suốt đêm. Năm năm nay vẫn vậy."

→ `S05`.

### S05 · Ánh sáng ban mai trên khu vườn — Hiên nhà kính, sáng hôm sau (~35s)
**Bối cảnh & neo không gian:** Hiên nhà kính và lối đi lát đá trong ánh nắng ban mai; trên bàn gỗ gọn gàng có chiếc chìa khóa cũ, hồ sơ chuyển nhượng, bản vẽ phục dựng trải ra với góc dưới còn để trống và hai tách cà phê/trà nóng; từ chân đồi vọng lên tiếng xe đầu ngày.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt trong trẻo xóa tan mọi bóng tối của quá khứ.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Ánh nắng ban mai rọi xuống hiên nhà kính; Camille bước ra hiên (đi 4C: từ chân dốc leo lên lại), tới bên bàn gỗ.

Shot 2 (Cận cảnh): Chiếc chìa khóa cũ nằm cạnh hồ sơ chuyển nhượng, hơi nóng bốc lên từ hai tách.

Shot 3 (Cận mặt & thoại):

**Julien:** "Khu vườn là của em. Em muốn làm gì với nó cũng được."

**[LỰA CHỌN 5: Camille quyết định?]**
* **5A** · Cầm bút ký tên vào kế hoạch phục dựng, ở lại cùng Julien (cần cờ ĐÃ BIẾT JULIEN GÁNH KHOẢN NỢ: đi 1B hoặc 2B; cần cờ ĐÃ MỞ LÒNG VỚI JULIEN: đi 3A hoặc 4A) → `S06_A`; *locked: cô chưa biết hết điều anh đã làm, hoặc chưa nói với anh rằng mình cũng chưa quên*
* **5B** · Nhận chìa khóa nhưng lên chuyến xe sáng, hẹn trở lại vào mùa xuân → `S06_B`
* **5C** · Để chiếc chìa khóa lại trên bàn, rời đi không nói lời nào → `S06_C`

### S06_A · Nét bút trên bản vẽ — Hiên nhà kính, buổi sáng (~30s)
**Bối cảnh & neo không gian:** Bàn gỗ trên hiên, bản vẽ phục dựng trải rộng, hai tách đã vơi nửa.

**Ánh sáng & màu sắc:** Nắng sớm vàng nhạt, bóng khung sắt in lên mặt bàn.

**Shot & góc quay:**

Shot 1 (Cận cảnh): Camille viết tên mình vào góc trống của bản vẽ, cạnh nét chữ năm mười bảy tuổi.

Shot 2 (Trung cảnh): Julien đứng sau, đặt tay lên vai cô; cô nghiêng đầu tựa nhẹ một nhịp rồi mỉm cười.

→ `END_TRO_VE_BEN_NHAU`.

### S06_B · Chuyến xe đầu ngày — Cổng vườn và chân đồi, buổi sáng (~30s)
**Bối cảnh & neo không gian:** Cổng vườn lát đá, chiếc xe đầu ngày dừng dưới chân đồi, sương sớm tan dần.

**Ánh sáng & màu sắc:** Nắng sớm vàng nhạt xuyên sương, tông ấm pha tím xám.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Camille cầm chiếc chìa khóa cũ, bước ra cổng; Julien đứng bên cột cổng, không giữ cô lại.

Shot 2 (Cận cảnh): Cô kẹp một mảnh giấy gấp nhỏ vào góc bản vẽ rồi đặt lại vào tay anh — trên đó là những lời cô chưa kịp nói.

Shot 3 (Toàn cảnh): Chiếc xe lăn bánh xuống đồi; Julien đứng nhìn theo, mảnh giấy trong tay.

→ `END_LOI_CHUA_NOI_HET`.

### S06_C · Chiếc chìa khóa nằm lại — Hiên nhà kính, buổi sáng (~30s)
**Bối cảnh & neo không gian:** Bàn gỗ trên hiên, chiếc chìa khóa cũ nằm lại cạnh hai tách đã nguội.

**Ánh sáng & màu sắc:** Nắng sớm vẫn vàng nhưng bàn gỗ chìm trong bóng khung sắt, tông lạnh hơn.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Camille quay lưng đi dọc lối lát đá xuống cổng, không ngoái lại.

Shot 2 (Cận cảnh): Chiếc chìa khóa cũ nằm lại trên hồ sơ chuyển nhượng, hơi nóng từ hai tách tan hẳn.

Shot 3 (Trung cảnh): Julien bước ra hiên, đứng trước chiếc bàn trống, tay buông thõng.

→ `END_CHIA_KHOA_TREN_BAN`.

### CÁC KẾT CỤC

#### END_TRO_VE_BEN_NHAU · ENDING 1 – Trở Về Bên Nhau *(True)*
Hiểu lầm năm xưa tan biến, cả hai cùng mở ra một khởi đầu mới ngay tại khu vườn cũ. Điều kiện: chọn 5A, cần cờ `biet_khoan_no` (đi 1B hoặc 2B) và cờ `mo_long` (đi 3A hoặc 4A). · Chơi lại: lấy `biet_khoan_no` (từ `S01` chọn 1B, hoặc 1A rồi 2B) và `mo_long` (3A hoặc 4A), rồi chọn 5A ở `S05`.

#### END_LOI_CHUA_NOI_HET · ENDING 2 – Lời Chưa Nói Hết *(Bittersweet)*
Những lời chưa kịp nói được trao đi trong một mảnh giấy gấp nhỏ, khi chuyến xe sáng lăn bánh xuống đồi; khu vườn vẫn đứng tên cô, và mùa xuân là hẹn ước chưa chắc chắn. Điều kiện: chọn 5B (mở với mọi tổ hợp cờ). · Chơi lại: từ `S05` chọn 5A (cần cả hai cờ).

#### END_CHIA_KHOA_TREN_BAN · ENDING 3 – Chìa Khóa Trên Bàn *(Bad)*
Camille rời đi mà không nói gì; chiếc chìa khóa nằm lại trên bàn gỗ, những lời cần nói vẫn không thành lời, dù cô đã biết hay chưa biết sự thật. Điều kiện: chọn 5C (mở với mọi tổ hợp cờ). · Chơi lại: từ `S05` chọn 5B (hoặc 5A nếu đã đủ hai cờ).

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Tách S02 thành `S02_A` (nhà kính, bản vẽ, Julien kể — giữ nguyên thoại gốc) và `S02_B` (lối đi vườn, gặp ông Étienne); LỰA CHỌN 1B đổi từ "cầm bản vẽ lên" thành "cầm bản vẽ lên và mang ra vườn" để dẫn sang cảnh mới. Nhánh B có lựa chọn riêng (LỰA CHỌN 3); nhánh A giữ LỰA CHỌN 2 (cũ) có hệ quả thật.
* 2 cờ: `biet_khoan_no` (đặt 1B hoặc 2B) và `mo_long` (đặt 3A hoặc 4A); mỗi cờ có hai điểm đặt để người chơi bỏ lỡ lần đầu vẫn có cơ hội thứ hai. `biet_khoan_no` mở khóa 4B và 5A; `mo_long` đọc ở 5A.
* Thêm `S04_A/B/C` (mỗi lựa chọn 4 dẫn tới một cảnh khác), `S05` (sáng hôm sau, mở đầu không phụ thuộc đường), `S06_A/B/C`, nâng đường chơi lên 6 cảnh + kết. Nhân vật ông Étienne (bản gốc liệt kê "Người làm vườn" nhưng không có cảnh nào) nay có cảnh thật ở S02_B.
* Thêm 4 cảnh hệ quả cho đủ 18 cảnh sản xuất (15 cảnh + 3 kết): `S02_A2` (hệ quả 2A: gốc hồng của mẹ được giâm lại), `S02_B2` (hệ quả 3A: Camille nói thẳng, Julien thừa nhận), `S02_B3` (hệ quả 3B: Camille chờ, thấy Julien vá ô kính), `S04_C2` (hệ quả 4C: Camille trú nhà ông Étienne, thấy ảnh nhà kính trước và sau — lý do cô quay lại hiên vào sáng hôm sau).
* Thêm kết `END_CHIA_KHOA_TREN_BAN` (Bad) để có 3 kết; gán loại: `END_TRO_VE_BEN_NHAU` = True (cần cả hai cờ), `END_LOI_CHUA_NOI_HET` = Bittersweet. Câu kết của từng kết đúng với mọi tổ hợp cờ dẫn tới nó.
* Sửa các điểm chưa khớp: (1) S02 "đêm trước khi anh em rời đi" → "đêm trước khi em rời đi"; (2) xưng hô của Camille giữ "tôi" khi còn phòng bị (S02) và đổi sang "em" khi tan băng (S03) — giữ như bản gốc, coi là chủ ý; (3) làm rõ quá khứ: Julien trả nợ gia đình Camille, mua lại khu đất ở phiên đấu giá rồi sang tên cô (thay cho câu "gánh phần bất lợi" mơ hồ); (4) nét chữ ghi chú trên bản vẽ là của chính Camille năm mười bảy tuổi (bản gốc chỉ nói "quen thuộc"); (5) chìa khóa cũ và hồ sơ chuyển nhượng vẫn xuất hiện lần đầu ở S03 (twist), nhưng nay được gài từ S02_A (xấp biên nhận) và S02_B (lời ông Étienne); (6) 2B giờ được trả lời ngay trong cảnh.
* Bỏ khối "Prompt AI".

**Thời lượng ước tính (cảnh ~30–40s, kết ~25s):** đường ngắn nhất ≈ 240s (1A→2B→4A→5C: S01 40 + S02 35 + S03 40 + S04 35 + S05 35 + S06 30 + kết 25), trung vị ≈ 270s, dài nhất ≈ 300s (1B→3x→4C→5x: thêm `S02_B2/B3` 35s và `S04_C2` 30s) — dưới trần 480s. Mỗi đường 4 lựa chọn (1, 2 hoặc 3, 4, 5). Tổng 18 cảnh sản xuất = 15 tiêu đề `S..` + 3 kết.

**Kiểm tra tổ hợp cờ:** LỰA CHỌN 4 — chưa có `biet_khoan_no`: mở 4A, 4C (khóa 4B); đã có: mở cả 3. LỰA CHỌN 5 — mọi tổ hợp đều mở 5B, 5C; 5A chỉ mở khi có cả hai cờ.

**Lựa chọn yếu nhất:** 3B (giữ im lặng chờ xem anh có tự nói) — chỉ khác 3A ở chỗ không đặt `mo_long`; khác biệt thật nằm ở LỰA CHỌN 4.

**Sửa logic (vòng kiểm tra):**
* `S03`: hộp gỗ cũ trước đây không có công dụng; nay chứa chìa khóa và hồ sơ (gài đạo cụ trước khi dùng).
* `S05`: thêm bản vẽ phục dựng (góc còn trống) lên bàn, vì `S04_B`/`S06_A`/`S06_B` dùng bản vẽ mà đường 4A/4C chưa có; thêm lời nối "từ chân dốc leo lên lại" cho đường 4C.
* `S04_C2`: bỏ "nhà kính mới phục dựng" (mâu thuẫn với S01, kế hoạch phục dựng mới được ký ở 5A); thay bằng ảnh nhà kính sáng đèn, kính đã vá.
* `S06_B`: bỏ "bản vẽ cuộn" (bản vẽ đang trải trên bàn).
* `END_CHIA_KHOA_TREN_BAN`: bỏ "hiểu lầm cũ không được giải" (sai khi người chơi đã đủ hai cờ rồi vẫn chọn 5C).
* Gợi ý chơi lại của `END_TRO_VE_BEN_NHAU` (ghi đủ cả hai cờ) và `END_CHIA_KHOA_TREN_BAN` (5A khóa khi thiếu cờ).
* Thẻ tập: `S04_C`/`S04_C2` là bối cảnh phụ (dốc + nhà ông Étienne), không thuộc B; ông Étienne còn xuất hiện ở `S04_C2`.
* Đã rà mọi tổ hợp cờ ở LỰA CHỌN 4 và 5: đều còn ≥2 lựa chọn mở. Chưa sửa: 3B vẫn chỉ khác 3A ở cờ `mo_long` (đã ghi ở "Lựa chọn yếu nhất").

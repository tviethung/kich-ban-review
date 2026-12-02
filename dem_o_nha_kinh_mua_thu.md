# KỊCH BẢN PHÂN NHÁNH — ĐÊM Ở NHÀ KÍNH MÙA THU

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Đêm Ở Nhà Kính Mùa Thu (Ngôn tình c.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Lựa chọn đánh số lại theo toàn truyện (LỰA CHỌN 1–3); tên kết cục lấy từ ID `END_*` của bản gốc.

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · bối cảnh thị trấn ven đồi châu Âu (chưa nêu nước), tên nhân vật Camille, Julien |
| Thể loại · cơ chế | Ngôn tình châu Âu – Hiểu lầm năm xưa – Tái ngộ & lời thú nhận · Mở đầu / Tóm tắt: Sau năm năm xa cách vì một biến cố hiểu lầm liên quan đến gia đình, Camille quay trở lại thị trấn ven đồi châu Âu để thu dọn đồ đạc tại nhà kính cũ của gia đình, nơi cô không ngờ sẽ gặp lại Julien — người từng rời đi không một lời giải thích và giờ là kiến trúc sư phục dựng chính khu vườn này. · Twist cốt lõi: Julien chưa từng bỏ đi vì sự lạnh nhạt hay danh vọng — chính anh đã âm thầm mua lại mảnh đất và sửa sang nhà kính suốt nhiều năm để giữ nơi ấy nguyên vẹn chờ Camille quay về, đồng thời gánh phần bất lợi của gia đình cô để tránh mọi lời đàm tiếu. |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Nhà kính cũ bên sườn đồi, bàn gỗ dài đặt bản vẽ phục dựng (S01–S02) · B: Hiên nhà kính lát đá / lối đi trong vườn, chạng vạng → sáng hôm sau (S03–S04) |
| Nhân vật | `camille` Camille · `julien` Julien · Người làm vườn/Quản lý phục dựng (bản gốc có liệt kê ở phần tạo hình nhưng không có trong cảnh nào) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_TRO_VE_BEN_NHAU` (bản gốc chưa ghi loại / điều kiện) · `END_LOI_CHUA_NOI_HET` (bản gốc chưa ghi loại / điều kiện) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Nhà kính chiều thu · Camille gặp lại Julien bên bản vẽ phục dựng · tách trà nóng"] --> C1{"LỰA CHỌN 1: Camille phản ứng?"}
    C1 -->|"1A · Chất vấn lý do im lặng suốt năm năm"| S2
    C1 -->|"1B · Cầm bản vẽ lên, giọng chùng xuống"| S2
    S2["S02 · A: Bản vẽ giữ nguyên khu vườn cũ · dòng ghi chú quen thuộc · Julien kể chuyện năm xưa"] --> C2{"LỰA CHỌN 2: Camille nói gì?"}
    C2 -->|"2A · Trách nhẹ sự tự quyết một mình của Julien"| S3
    C2 -->|"2B · Hỏi về giấy tờ sở hữu khu vườn và nhà kính"| S3
    S3["S03 · B: Hiên nhà kính chạng vạng · chìa khóa cũ và hồ sơ chuyển nhượng đứng tên Camille"] --> C3{"LỰA CHỌN 3: Đáp lại Julien?"}
    C3 -->|"3A · Nắm tay Julien, thừa nhận chưa từng quên"| S4
    C3 -->|"3B · Mỉm cười, khép lại hiểu lầm bằng tin tưởng mới"| S4
    S4["S04 · B: Ánh nắng ban mai trên hiên nhà kính · Camille và Julien bước ra, hai tách nóng"] --> K{"Kiểm tra: bản gốc chưa ghi điều kiện"}
    K -->|"Chưa ghi: kết 1"| E_A(["ENDING 1 · Trở Về Bên Nhau"])
    K -->|"Chưa ghi: kết 2"| E_B(["ENDING 2 · Lời Chưa Nói Hết"])
    style K fill:#9e9e9e,color:#fff
```

### Tuyến nhân vật
* **Camille:** áo khoác len/dạ dáng dài màu kem hoặc xanh xám nhạt, khăn choàng mỏng, ánh mắt vừa phòng bị vừa chất chứa nỗi niềm cũ.
* **Julien:** áo len cổ lọ/sơ mi tối màu khoác áo dạ sẫm, dáng vẻ trầm tĩnh nhưng ánh nhìn luôn dịu xuống khi đối diện Camille.
* **Người làm vườn/Quản lý phục dựng:** trang phục lao động tối màu gọn gàng, xuất hiện thoáng qua tạo nhịp chuyện.

**Prompt AI (Anchor + S01–S04) · Anchor:** Vintage European glass greenhouse and stone garden path on a hillside from autumn late afternoon to morning sunlight, black iron and wood greenhouse frame, long wooden table with restoration blueprints and warm teacups, autumn leaves, warm afternoon sunbeams and amber wall lanterns shifting into soft golden morning light, cream-warm wood-autumn gold-soft slate palette, European romantic drama FMV style, consistent characters: expressive woman in cream wool coat with thin scarf, composed man in dark knit sweater under dark wool coat with gentle observant eyes.

---

### S01 · Nhà kính cũ bên sườn đồi — Chiều thu se lạnh (25s)
**Bối cảnh & neo không gian:** Nhà kính khung sắt đen/gỗ cũ giữa khu vườn mùa thu, bàn gỗ dài đặt bản vẽ phục dựng và tách trà nóng ở trung tâm, chậu cây lá rụng nhẹ, cửa kính lớn mở ra lối đi lát đá và đồi sương phía xa.

**Ánh sáng & màu sắc:** Ánh sáng chiều thu vàng nhạt xuyên qua các ô kính tạo vệt sáng ấm dịu trên nền lá rụng và khung sắt sẫm; tông kem – nâu gỗ – vàng thu – xanh sương tạo cảm giác hoài niệm, lắng đọng.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Căn nhà kính ngập ánh chiều thu dịu nhẹ; Camille bước vào qua khung cửa kính, tay siết nhẹ vạt khăn choàng.

Shot 2 (7s · Trung cảnh): Julien đứng cạnh bàn gỗ gập bản vẽ lại, ngước lên nhìn Camille — khoảng lặng ngắn khi ánh mắt hai người chạm nhau.

Shot 3 (6s · Cận cảnh): Tách trà nóng đặt trên bản vẽ kiến trúc có nét phác thảo khu vườn cũ của Camille.

Shot 4 (6s · Cận mặt & thoại):

**Camille:** "Anh quay lại đây làm gì? Chẳng phải năm năm trước anh đã chọn rời đi rồi sao?"

**Julien:** "Tôi chưa bao giờ rời đi khỏi nơi này, Camille. Chỉ là lúc đó tôi không có tư cách đứng cạnh em."

**[LỰA CHỌN 1: Camille phản ứng?]**
* **1A** · Camille chất vấn thẳng lý do anh im lặng suốt năm năm → `S02`
* **1B** · Camille bước tới bàn cầm bản vẽ lên, giọng chùng xuống vì thấy nét vẽ quen thuộc → `S02`

**Prompt AI · S01:** Wide shot of glass greenhouse in soft autumn afternoon light as woman enters holding scarf edge, medium shot of man setting down blueprint and meeting her gaze across wooden table, close-up of warm teacup resting on garden blueprint.

### S02 · Những dòng ghi chú trên bản vẽ — Vẫn trong nhà kính (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ dài, bản vẽ phục dựng, tách trà nóng và khung cửa kính nhìn ra khu vườn thu.

**Ánh sáng & màu sắc:** Ánh chiều tà chuyển dần sang sắc vàng cam ấm hơn, hắt ngang gương mặt hai nhân vật làm rõ những cảm xúc giấu kín.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Julien mở rộng bản vẽ, chỉ vào từng góc cây và bậc thềm đá mà anh đã giữ nguyên theo ký ức của Camille.

Shot 2 (6s · Cận cảnh): Ngón tay Camille lướt qua dòng chữ ghi chú nhỏ ở góc bản vẽ, ánh mắt cô khựng lại vì nhận ra nét chữ quen thuộc.

Shot 3 (6s · Trung cảnh): Julien không vội giải thích thêm, đứng yên nhìn cô với ánh mắt kiên nhẫn và dịu dàng.

Shot 4 (6s · Cận mặt & thoại):

**Camille:** "Anh đã biết chuyện gia đình tôi năm xưa?"

**Julien:** "Tôi biết từ đêm trước khi anh em rời đi. Nếu tôi ở lại lúc đó, người ta sẽ nói tôi bám víu vào đống đổ nát của nhà em."

**Camille:** "Và rồi anh chọn cách im lặng để tự chịu tiếng xấu một mình?"

**[LỰA CHỌN 2: Camille nói gì?]**
* **2A** · Camille trách nhẹ sự tự quyết một mình của Julien → `S03`
* **2B** · Camille hỏi về giấy tờ sở hữu khu vườn và nhà kính hiện tại → `S03`

**Prompt AI · S02:** Medium shot of man unfolding blueprint pointing to preserved garden steps and trees, close-up of woman's fingers tracing small handwriting note in shock, medium shot of man waiting patiently, tight emotional dialogue.

### S03 · TWIST BÍ MẬT ĐƯỢC GỠ BỎ — Hành lang đá & hiên nhà kính lúc chạng vạng (25s)
**Bối cảnh & neo không gian:** Hiên nhà kính lát đá nối ra lối đi nhỏ trong vườn, ghế gỗ đặt bên hiên, đèn lồng/đèn vách vàng ấm bật sáng khi trời sập tối.

**Ánh sáng & màu sắc:** Ánh đèn vách vàng ấm hòa cùng sắc xanh tím chạng vạng, tạo không khí thân mật và sâu lắng khi sự thật được mở ra.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Julien bước ra hiên cùng Camille, đặt chiếc chìa khóa cũ và hồ sơ chuyển nhượng hợp pháp đã đứng tên cô từ lâu lên bàn gỗ.

Shot 2 (7s · Cận cảnh): Gương mặt Camille thoáng bàng hoàng khi nhận ra người "lạnh nhạt" năm xưa lại là người âm thầm giữ gìn toàn bộ kỷ niệm của cô.

Shot 3 (6s · Cận mặt & thoại):

**Julien:** "Khu vườn này chưa từng thuộc về ai khác. Tôi chỉ giữ hộ em cho tới khi em đủ bình yên để quay lại."

**Camille:** "Tại sao anh không bao giờ nói cho em biết?"

**Julien:** "Vì tôi muốn em quay lại vì chính mình, không phải vì mang ơn."

Shot 4 (6s · Lia máy ngang): Khoảng cách giữa hai người thu hẹp lại trong ánh đèn hiên ấm áp.

**[LỰA CHỌN 3: Đáp lại Julien?]**
* **3A** · Camille nắm lấy tay Julien, thừa nhận mình cũng chưa từng quên được anh → `S04`
* **3B** · Camille khẽ mỉm cười, khép lại những năm tháng hiểu lầm bằng sự tin tưởng mới → `S04`

**Prompt AI · S03:** Medium shot on stone greenhouse porch at twilight as warm lantern lights glow, man placing old key and ownership papers on wooden bench, close-up of woman's stunned realization, gentle lateral pan as distance narrows.

### S04 · Ánh sáng ban mai trên khu vườn — Trước hiên nhà kính sáng hôm sau (25s)
**Bối cảnh & neo không gian:** Hiên nhà kính và lối đi lát đá trong ánh nắng ban mai, bàn gỗ gọn gàng với hai tách cà phê/trà nóng, cây xanh trong vườn bừng sáng dưới nắng sớm.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt trong trẻo xóa tan mọi bóng tối của quá khứ, mang lại cảm giác bình yên và trọn vẹn.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Ánh nắng ban mai rọi xuống hiên nhà kính; Camille và Julien cùng bước ra, thần thái nhẹ nhõm và ấm áp.

Shot 2 (6s · Trung cảnh): Hai người dừng lại bên bàn sáng, trò chuyện khẽ khàng trong không khí yên bình.

Shot 3 (6s · Cận cảnh): Ánh mắt Camille rạng rỡ và dịu dàng hơn hẳn đầu cảnh khi nhìn sang Julien.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định giữa khu vườn ngập nắng sớm.

**Prompt AI · S04:** Wide shot on stone greenhouse porch in bright golden morning sunlight with two warm cups on wooden table, medium shot of woman and man talking softly at ease, close-up of gentle warm smile in morning light, slow pullback.

### CÁC KẾT CỤC
Bản gốc: "Ending: END_TRO_VE_BEN_NHAU (…) / END_LOI_CHUA_NOI_HET (…)" — không ghi lựa chọn hay điều kiện nào dẫn tới kết nào (xem sơ đồ: cả hai đi qua nút "Kiểm tra: bản gốc chưa ghi điều kiện").

#### END_TRO_VE_BEN_NHAU · ENDING 1 – Trở Về Bên Nhau *(bản gốc chưa ghi loại)*
Hiểu lầm năm xưa tan biến, cả hai cùng mở ra một khởi đầu mới ngay tại khu vườn cũ. · điều kiện: (bản gốc chưa ghi) · chơi lại: (bản gốc chưa ghi)

#### END_LOI_CHUA_NOI_HET · ENDING 2 – Lời Chưa Nói Hết *(bản gốc chưa ghi loại)*
Những lời chưa kịp nói được trao đi trọn vẹn trong ánh sáng bình minh. · điều kiện: (bản gốc chưa ghi) · chơi lại: (bản gốc chưa ghi)

---

### Ghi chú lệch chuẩn
* **Cả 3 lựa chọn đều hội tụ:** 1A/1B → `S02`, 2A/2B → `S03`, 3A/3B → `S04`; không lựa chọn nào đổi cảnh tiếp theo, đổi cờ hay đổi kết (checker sẽ báo FAKE/reconverging). Bản gốc không có cờ.
* **Hai kết cục không có điều kiện:** bản gốc chỉ liệt kê, không nói lựa chọn nào dẫn tới kết nào → sơ đồ dùng nút xám "Kiểm tra: bản gốc chưa ghi điều kiện". Không có ending type (True/Bad/…) và không có điểm chơi lại.
* **Tên kết cục** ("Trở Về Bên Nhau", "Lời Chưa Nói Hết") suy ra từ ID `END_*`, bản gốc chỉ ghi ID.
* **S04 không có lựa chọn, không có thoại và không có cảnh kết riêng:** hai kết chỉ là một dòng mô tả sau S04.
* **Thời lượng:** 4 cảnh × 25s ≈ 100s, thấp hơn gợi ý ≥ 180s (chưa tính kết).
* **Nhân vật "Người làm vườn/Quản lý phục dựng"** được liệt kê (xuất hiện thoáng qua) nhưng không có trong cảnh nào.
* **Lựa chọn không có hệ quả:** 1A (chất vấn) trùng nội dung câu thoại Camille ở cuối S01; 1B (cầm bản vẽ) trùng với S02 Shot 1 (Julien mở bản vẽ); 2B (hỏi giấy tờ sở hữu) không được trả lời trong S02 mà chỉ lộ ở S03.
* **Câu thoại có thể là lỗi chính tả hoặc chưa rõ:** S02 Julien: "Tôi biết từ đêm trước khi anh em rời đi" ("anh em" — chưa rõ có phải "anh/em" hay nói về anh/em của Camille); xưng hô của Camille đổi từ "tôi" (S02) sang "em" (S03).
* **Twist có điểm chưa khớp:** Mở đầu nói Julien "mua lại mảnh đất", S03 nói hồ sơ chuyển nhượng "đã đứng tên cô từ lâu" và "Khu vườn này chưa từng thuộc về ai khác"; "biến cố hiểu lầm liên quan đến gia đình" và việc Julien "gánh phần bất lợi của gia đình cô" chưa được kể cụ thể. Chìa khóa cũ và hồ sơ chuyển nhượng chỉ xuất hiện lần đầu ở S03.
* **Phần "Prompt AI"** (Anchor + S01–S04) của bản gốc được giữ lại theo từng cảnh; Mức 1 thường không có prompt, bỏ khi chuyển sang game.

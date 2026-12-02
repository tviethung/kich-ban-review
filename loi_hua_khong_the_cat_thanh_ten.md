# KỊCH BẢN PHÂN NHÁNH — LỜI HỨA KHÔNG THỂ CẤT THÀNH TÊN

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Lời Hứa Không Thể Cất Thành Tên (Tì.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | Châu Âu (biệt thự cổ bên bờ hồ sương mù) · tên nhân vật tiếng Pháp |
| Thể loại · cơ chế | Tình cảm bi kịch châu Âu – Yêu sâu đậm & không thể đến được với nhau – Twist cùng cha khác mẹ ở cuối – 2 lựa chọn/cảnh. Tại một biệt thự cổ bên bờ hồ sương mù châu Âu, Éléonore — cô gái trở về xử lý di sản sau biến cố gia đình — và Laurent — người đàn ông trầm ấm, từng âm thầm đồng hành và chở che cô qua những ngày chông chênh nhất — nảy sinh tình cảm sâu đậm, chân thành đến mức cả hai tin rằng mình đã tìm thấy bến đỗ bình yên sau bao tổn thương. Đêm trước khi rời khỏi biệt thự để bắt đầu cuộc sống mới cùng nhau, một phong thư niêm phong và hồ sơ gia phả cũ được hé mở ngay trên bàn làm việc |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | Phòng khách biệt thự bên bờ hồ (S01, S02) · hành lang kính nhìn ra mặt hồ lúc rạng sáng (S03) · hành lang/bến hồ ánh sáng đầu ngày (S04) — theo tiêu đề cảnh của bản gốc |
| Nhân vật | Éléonore (áo len cổ lọ/sơ mi trắng khoác áo blazer/măng-tô dạ tông trầm, chân váy/quần âu gọn gàng, ánh mắt dịu dàng, tin cậy và chan chứa yêu thương khi nhìn Laurent; khi sự thật vỡ òa, ánh mắt sững lại, bàng hoàng và đẫm xót xa) · Laurent (sơ mi tối màu xắn tay áo gọn gàng khoác áo ghi-lê/vest dạ sẫm màu, phong thái điềm tĩnh, ấm áp và kiên nhẫn, ánh nhìn luôn dành cho Éléonore sự trân trọng sâu sắc trước khi biến thành sự bất lực nặng trĩu) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_TINH_YEU_KHEP_CUA` (đến từ S04_A, sau 3A) · `END_HUYET_THONG_CACH_XA` (đến từ S04_B, sau 3B) — bản gốc chưa ghi loại kết |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng khách bên hồ: Laurent đặt hộp gỗ · hai người rung động"] --> C1{"LỰA CHỌN 1: S01"}
    C1 -->|"1A · Mở Lòng Trọn Vẹn: nắm tay Laurent, thừa nhận tình cảm"| S2A["S02_A · Hộp gỗ hé mở, lộ chi tiết đầu tiên"]
    C1 -->|"1B · Giữ Nhịp Trân Trọng và Lắng Nghe: hỏi ký ức gia đình"| S2B["S02_B · Laurent nhắc quá khứ gia đình · sự trùng khớp kỳ lạ"]
    S2A --> S2["S02 · Mở hộp gỗ, tờ giấy cũ, tên người cha trong cả hai câu chuyện"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2: S02"}
    C2 -->|"2A · Lật Mở Trang Cuối Cùng: đọc hết dòng ghi chú"| S3A["S03_A · Hành lang kính rạng sáng: sự thật cùng cha khác mẹ vỡ òa"]
    C2 -->|"2B · Đối Chất Trực Tiếp Với Laurent về người cha của anh"| S3B["S03_B · Hành lang kính rạng sáng: Laurent xác nhận người cha chung"]
    S3A --> S3["S03 · Twist cùng cha khác mẹ · hai người đứng hai bên khung cửa kính"]
    S3B --> S3
    S3 --> C3{"LỰA CHỌN 3: S03"}
    C3 -->|"3A · Buông Tay Trong Nước Mắt và Trân Trọng"| S4A["S04_A · Bến hồ: Éléonore lặng nhìn mặt hồ"]
    C3 -->|"3B · Đứng Lặng Giữ Trọn Lời Chào Cuối"| S4B["S04_B · Bến hồ: Laurent nhìn theo bóng Éléonore xa dần"]
    S4A --> S4["S04 · Ánh sáng đầu ngày bên bờ hồ · ranh giới không thể vượt qua"]
    S4B --> S4
    S4 --> K{"Kiểm tra: đã đi 3A hay 3B"}
    K -->|"3A · S04_A dẫn tới END_TINH_YEU_KHEP_CUA"| E_1(["ENDING 1 · Tình Yêu Khép Cửa"])
    K -->|"3B · S04_B dẫn tới END_HUYET_THONG_CACH_XA"| E_2(["ENDING 2 · Huyết Thống Cách Xa"])
    style K fill:#9e9e9e,color:#fff
```

---

### Tuyến nhân vật

* **Éléonore:** áo len cổ lọ/sơ mi trắng khoác áo blazer/măng-tô dạ tông trầm, chân váy/quần âu gọn gàng, ánh mắt dịu dàng, tin cậy và chan chứa yêu thương khi nhìn Laurent; đến khi sự thật vỡ òa, ánh mắt cô sững lại, bàng hoàng và đẫm sự xót xa.
* **Laurent:** sơ mi tối màu xắn tay áo gọn gàng khoác áo ghi-lê/vest dạ sẫm màu, phong thái điềm tĩnh, ấm áp và kiên nhẫn, ánh nhìn luôn dành cho Éléonore sự trân trọng sâu sắc trước khi biến thành sự bất lực nặng trĩu.

**Mở đầu / Tóm tắt:** Tại một biệt thự cổ bên bờ hồ sương mù châu Âu, Éléonore — cô gái trở về xử lý di sản sau biến cố gia đình — và Laurent — người đàn ông trầm ấm, từng âm thầm đồng hành và chở che cô qua những ngày chông chênh nhất — nảy sinh tình cảm sâu đậm, chân thành đến mức cả hai tin rằng mình đã tìm thấy bến đỗ bình yên sau bao tổn thương. Đêm trước khi rời khỏi biệt thự để bắt đầu cuộc sống mới cùng nhau, một phong thư niêm phong và hồ sơ gia phả cũ được hé mở ngay trên bàn làm việc.

**Twist cốt lõi:** Không có kẻ thứ ba phản bội hay âm mưu hãm hại từ bên ngoài — chính người cha đã khuất của Éléonore và cha của Laurent vốn là cùng một người đàn ông trong quá khứ, khiến Éléonore và Laurent là anh em ruột cùng cha khác mẹ; tình yêu chân thành nhất đời họ lại va vào ranh giới huyết thống không thể vượt qua đúng vào khoảnh khắc cả hai sắp bước sang một chương mới.

---

### S01 · Phòng khách biệt thự bên bờ hồ — Khoảnh khắc rung động sâu đậm (25s)

**Bối cảnh & neo không gian:** Phòng khách biệt thự cổ châu Âu có khung cửa kính lớn nhìn ra mặt hồ sương đêm, bàn gỗ đặt chiếc hộp gỗ nhỏ, ly nước và bản ghi chép gia đình, ghế bành tối màu và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng trầm hòa sắc mặt hồ xanh xám dịu bên ngoài kính; tông nâu gỗ – xanh hồ – vàng ấm tạo cảm giác thân mật, lắng đọng nhưng phảng phất nỗi niềm.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Đêm lặng trên mặt hồ ngoài khung cửa kính; Éléonore ngồi gần bàn gỗ, Laurent đứng cạnh khung cửa nhìn sang cô với ánh mắt dịu dàng.

Shot 2 (7s · Trung cảnh): Laurent bước lại gần đặt chiếc hộp gỗ nhỏ lên bàn, bàn tay vô tình chạm nhẹ lên tay Éléonore; cô ngước lên mỉm cười chân thành, không còn chút dè dặt như lúc mới gặp.

Shot 3 (6s · Cận cảnh): Khoảng cách gần gũi và sự đồng điệu trong ánh mắt của hai người bên ánh đèn bàn vàng ấm.

Shot 4 (6s · Cận mặt & thoại):

**Laurent** (giọng trầm ấm, chân thành): "Sau tất cả những gì đã qua, anh chỉ mong từ hôm nay em không còn phải bước đi một mình nữa."

**Éléonore:** "Ở cạnh anh... em cảm thấy lần đầu tiên mình được bình yên thật sự."

**[LỰA CHỌN 1]**
* **1A** · Nhánh Mở Lòng Trọn Vẹn: Éléonore khẽ nắm lấy tay Laurent, thừa nhận tình cảm sâu sắc của mình dành cho anh. → `S02_A`
* **1B** · Nhánh Giữ Nhịp Trân Trọng & Lắng Nghe: Éléonore mỉm cười dịu dàng, tựa nhẹ vào không gian ấm áp bên Laurent và hỏi về những ký ức gia đình còn bỏ ngỏ. → `S02_B`

### S02_A · Phòng khách — sau 1A (nhánh Mở Lòng Trọn Vẹn)

**Trạng thái & cách ghép clip:** Tình cảm nồng ấm và sự tin tưởng tuyệt đối được đẩy lên cao, làm nền cho cú rơi đau đớn phía sau.

**Cảnh tiếp theo (S02_A):** Vẫn tại phòng khách, Éléonore và Laurent đứng gần nhau bên bàn gỗ; chiếc hộp gỗ trên bàn khẽ hé mở, để lộ chi tiết đầu tiên khiến không khí lắng lại.

→ `S02`.

### S02_B · Phòng khách — sau 1B (nhánh Giữ Nhịp Trân Trọng & Lắng Nghe)

**Trạng thái & cách ghép clip:** Dịu dàng, sâu lắng nhưng vô tình chạm vào sợi dây liên kết quá khứ giữa hai gia đình.

**Cảnh tiếp theo (S02_B):** Vẫn tại phòng khách, Laurent nhắc tới quá khứ của gia đình mình; sắc mặt Éléonore khẽ chùng xuống khi nhận ra sự trùng khớp kỳ lạ.

→ `S02`.

### S02 · Bên bàn gỗ trước ánh đèn đêm — Khi sợi dây quá khứ bắt đầu lộ diện (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ đặt chiếc hộp gỗ nhỏ, ly nước và bản ghi chép gia đình, ghế bành tối màu, khung cửa kính hồ đêm và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm chiếu rõ sự đối lập giữa vẻ ấm áp của hai nhân vật và những dòng chữ cũ bắt đầu gây xáo trộn.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Éléonore mở chiếc hộp gỗ trên bàn, lấy ra tờ giấy cũ và bức ảnh/ghi chép gia phả; Laurent đứng bên cạnh chăm chú nhìn theo.

Shot 2 (6s · Cận cảnh): Ngón tay Éléonore dừng lại ở tên người cha và ngày tháng ghi trên tờ giấy — một cái tên quen thuộc đến mức khiến tim cô hẫng một nhịp.

Shot 3 (6s · Trung cảnh): Laurent cúi xuống nhìn tờ giấy, ánh mắt ấm áp dần chuyển sang sự ngỡ ngàng rồi dằn vặt khó tin.

Shot 4 (6s · Cận mặt & thoại):

**Éléonore** (giọng chùng xuống, hoài nghi): "Tên người đàn ông này... tại sao lại xuất hiện trong cả hai câu chuyện của chúng ta?"

**Laurent:** "Đừng đọc tiếp nữa, Éléonore... anh có cảm giác điều này sẽ làm tổn thương em."

**[LỰA CHỌN 2]**
* **2A** · Nhánh Lật Mở Trang Cuối Cùng: Éléonore kiên quyết đọc hết dòng ghi chú còn lại để đối diện với sự thật. → `S03_A`
* **2B** · Nhánh Đối Chất Trực Tiếp Với Laurent: Éléonore giữ tờ giấy lại và nhìn thẳng vào Laurent, hỏi rõ về người cha của anh. → `S03_B`

### S03_A · Hành lang kính — sau 2A (nhánh Lật Mở Trang Cuối Cùng)

**Trạng thái & cách ghép clip:** Kiên cường nhưng tự bước vào cú sốc lớn nhất đời mình.

**Cảnh tiếp theo (S03_A):** Ra hành lang kính nhìn ra mặt hồ lúc rạng sáng; sự thật cùng cha khác mẹ vỡ òa khiến cả hai sững sờ trong sự bất lực.

→ `S03`.

### S03_B · Hành lang kính — sau 2B (nhánh Đối Chất Trực Tiếp Với Laurent)

**Trạng thái & cách ghép clip:** Căng thẳng và xót xa tăng dần khi từng mảnh ghép sự thật khớp lại.

**Cảnh tiếp theo (S03_B):** Ra hành lang kính nhìn ra mặt hồ lúc rạng sáng; khi Laurent xác nhận sự thật về người cha chung, ranh giới không thể vượt qua chính thức hiện ra.

→ `S03`.

### S03 · TWIST CÙNG CHA KHÁC MẸ — Hành lang kính nhìn ra mặt hồ lúc rạng sáng (25s)

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ hồ khi trời bắt đầu hửng sáng, đèn hành lang vàng nhạt bật dịu và cửa phòng khách mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm, làm bật lên nỗi đau bàng hoàng khi sự thật huyết thống không thể chối cãi được phơi bày.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Éléonore bước ra hành lang kính với tờ giấy trên tay; Laurent bước theo sau, khoảng cách giữa hai người bỗng trở nên nặng nề và xa cách vô hình.

Shot 2 (7s · Cận cảnh): Ánh mắt Éléonore sững sờ, ướt lệ khi nhận ra cô và Laurent là anh em ruột cùng cha khác mẹ — tình yêu vừa chớm nở bỗng hóa thành điều không thể chạm tới.

Shot 3 (6s · Cận mặt & thoại):

**Éléonore** (giọng nghẹn lại, đau đớn): "Chúng ta... cùng một người cha sao? Vậy tình cảm này... phải gọi tên là gì đây?"

**Laurent** (giọng trầm đắng, xót xa): "Anh yêu em... nhưng chính sự thật này lại khiến anh không có quyền giữ em lại nữa."

Shot 4 (6s · Lia máy ngang): Hai người đứng lặng hai bên khung cửa kính khi bình minh lên, không ai dám bước thêm một bước vượt qua ranh giới.

**[LỰA CHỌN 3]**
* **3A** · Nhánh Buông Tay Trong Nước Mắt & Trân Trọng: Éléonore khẽ gật đầu chấp nhận thực tại tàn nhẫn, lùi lại một bước để giữ trọn sự thanh thản cho cả hai. → `S04_A`
* **3B** · Nhánh Đứng Lặng Giữ Trọn Lời Chào Cuối: Éléonore nhìn Laurent lần cuối với ánh mắt chan chứa yêu thương lẫn bất lực, rồi quay bước rời đi. → `S04_B`

### S04_A · Bến hồ / hành lang — sau 3A (nhánh Buông Tay Trong Nước Mắt & Trân Trọng)

**Trạng thái & cách ghép clip:** Đau đớn nhưng tự chủ, chọn dừng lại đúng lúc trước khi đi quá giới hạn.

**Cảnh tiếp theo (S04_A):** Bến hồ/hành lang trong ánh sáng đầu ngày dịu lạnh; Éléonore lặng lẽ nhìn ra mặt hồ, giữ trọn kỷ niệm đẹp nhưng không thể ở bên nhau → Dẫn tới `END_TINH_YEU_KHEP_CUA`.

→ `S04`.

### S04_B · Bến hồ / hành lang — sau 3B (nhánh Đứng Lặng Giữ Trọn Lời Chào Cuối)

**Trạng thái & cách ghép clip:** Day dứt sâu sắc, yêu thương nhưng buộc phải tách rời vì định mệnh trớ trêu.

**Cảnh tiếp theo (S04_B):** Bến hồ/hành lang trong ánh sáng đầu ngày dịu lạnh; Laurent đứng lặng nhìn theo bóng dáng Éléonore xa dần bên bờ hồ → Dẫn tới `END_HUYET_THONG_CACH_XA`.

→ `S04`.

### S04 · Ánh sáng đầu ngày bên bờ hồ — Khi ranh giới không thể vượt qua (25s)

**Bối cảnh & neo không gian:** Hành lang/bến hồ nhìn ra mặt nước yên ả trong ánh sáng ban mai dịu lạnh, lan can đá và khung cửa kính gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh nhạt hòa sắc vàng nhạt nhạt nhòa, mang sắc thái trầm buồn, day dứt.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Ánh sáng đầu ngày rọi xuống bờ hồ; không gian tĩnh lặng đến se lòng khi hai người đứng ở hai khoảng cách xa nhau.

Shot 2 (6s · Trung cảnh): Éléonore cúi nhẹ đầu, bàn tay siết hờ mép áo khoác để kìm nén nỗi xót xa.

Shot 3 (6s · Cận cảnh): Ánh mắt đượm buồn nhưng sâu thẳm của Éléonore nhìn ra mặt hồ khép lại cảnh phim.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định trong ánh sáng buổi sớm trầm lắng.

Ending: `END_TINH_YEU_KHEP_CUA` / `END_HUYET_THONG_CACH_XA`.

### Prompt AI (Anchor + S01–S04) — giữ nguyên bản gốc

**Anchor:** European lakeside villa living room and glass corridor overlooking misty lake from quiet night to pale morning light, tall glass windows overlooking lake, dark armchair, wooden table with small wooden box and family papers, warm amber lamps against cool lake blue-grey and pale morning light, dark wool-lake blue-amber palette, tragic romance FMV style, consistent characters: tender emotional woman in dark tailored blazer over knit top shifting from warm affection to heartbroken shock, gentle reserved man in dark rolled-sleeve shirt and dark vest shifting from warm devotion to quiet sorrow.

**S01:** Wide shot of quiet night lakeside villa living room with woman near wooden table and man standing by window, medium shot as man places wooden box on table and touches her hand gently while she smiles warmly.

**S02:** Medium shot beside wooden table as woman opens wooden box and reads old family paper while man watches with growing dawning sorrow, close-up of her eyes faltering as realization begins.

**S03:** Medium shot in misty glass corridor by lake at dawn as heartbreaking family truth is revealed, close-up of woman's tearful stunned gaze and man's sorrowful restraint, lateral pan beside glass window.

**S04:** Wide shot along lakeside villa corridor in pale morning light overlooking still water, medium shot of quiet sorrowful posture, close-up of poignant reflective eyes, slow pullback.

### CÁC KẾT CỤC

#### END_TINH_YEU_KHEP_CUA · ENDING 1 – Tình Yêu Khép Cửa *(bản gốc chưa ghi loại · KB 52)*

**Thoại kết:** **Éléonore:** "Có những tình yêu đẹp đến mức... dù không thể đi cùng nhau, em vẫn chưa từng hối hận vì đã từng rung động." — **Laurent:** "Anh sẽ giữ trọn phần bình yên này cho em, theo một cách khác."

**Lời dẫn (VO / Dòng kết):** "Ranh giới huyết thống khép lại cánh cửa của đôi lứa, nhưng những ký ức dịu dàng bên bờ hồ sẽ mãi là một phần không thể xóa nhòa."

#### END_HUYET_THONG_CACH_XA · ENDING 2 – Huyết Thống Cách Xa *(bản gốc chưa ghi loại · KB 52)*

**Thoại kết:** **Éléonore:** "Chúng ta dừng lại ở đây nhé... trước khi cả hai đều không thể quay đầu." — **Laurent:** "Tạm biệt... người anh em mà anh từng muốn yêu suốt đời."

**Lời dẫn (VO / Dòng kết):** "Sương sớm phủ kín mặt hồ, bỏ lại sau lưng một mối tình dang dở vì sự trớ trêu của định mệnh."

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Các lựa chọn 1 và 2 chỉ đổi cảnh dẫn vào rồi hội tụ:** S02_A/S02_B đều → `S02`, S03_A/S03_B đều → `S03`; bản gốc không có cờ, nên checker sẽ báo lựa chọn "FAKE" (hội tụ, không đặt/đọc cờ). Lựa chọn 3 cũng hội tụ về `S04`, kết chỉ phụ thuộc 3A/3B (đã ghi ở S04_A/S04_B).
* **Vị trí của S02_A/B, S03_A/B, S04_A/B:** bản gốc chỉ viết chúng như dòng "Cảnh tiếp theo (…)" trong khối lựa chọn, không có shot riêng; sơ đồ đặt chúng làm cảnh dẫn vào trước phần thân S02/S03/S04 (vì phần thân mô tả cảnh dùng chung). Nếu ý tác giả khác (vd. S04_A/S04_B là 2 cảnh thay thế S04) thì cần sửa lại.
* **Kết cục gắn với S04_A/S04_B nhưng S04 (thân) dùng chung:** sơ đồ dùng nút kiểm tra xám "đã đi 3A hay 3B" sau S04 để giữ đúng ánh xạ 3A → `END_TINH_YEU_KHEP_CUA`, 3B → `END_HUYET_THONG_CACH_XA` mà bản gốc ghi.
* **Bản gốc không có cờ.**
* **Chưa ghi loại kết** (True/Bittersweet…); cả hai kết cùng ghi "KB 52" mà bản gốc không giải thích. Tên kết ở sơ đồ lấy từ mã `END_*`.
* **Lựa chọn không có câu hỏi/tiêu đề** trong bản gốc; thẻ chỉ ghi "LỰA CHỌN n". Tên nhánh (Mở Lòng Trọn Vẹn…) lấy nguyên từ bản gốc.
* **Thị trường:** bản gốc chỉ ghi "châu Âu"; "tên nhân vật tiếng Pháp" là nhận xét từ tên, không có trong bản gốc.
* **Mở đầu nói** "Đêm trước khi rời khỏi biệt thự… phong thư niêm phong và hồ sơ gia phả" nhưng S01–S02 chỉ có hộp gỗ, tờ giấy cũ, bản ghi chép gia đình; không có "phong thư niêm phong" trên hình.
* **Thời lượng:** mỗi cảnh 25s; S01 shot 3–4, S02 shot 2–4, S03 shot 3–4, S04 shot 2–4 cùng 6s liền nhau; mọi đường ~100s (4 cảnh × 25s), thấp hơn mốc ≥180s của pipeline game. S04 không có thoại; thoại kết nằm ở hai kết cục.

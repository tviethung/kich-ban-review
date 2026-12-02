# KỊCH BẢN PHÂN NHÁNH — Tôi mà lại xuyên không vào Công chúa Tóc Mây, làm gì để giải trí đâyyy

| Thẻ tập | |
|---|---|
| Thị trường | Cổ tích giả tưởng, nhân vật chính là Gen Z Việt Nam; không dùng thương hiệu thật |
| Thể loại · cơ chế | Hài xuyên không, parody cổ tích · người chơi chọn giữa trốn thoát, thương lượng hoặc tìm đường về; mỗi hướng có cái giá riêng |
| Chế độ trạng thái | `free` |
| Bối cảnh chính | A: phòng tháp · B: sân đá/thị trấn · C: phòng pháp sư/cung điện · D: phòng ngủ hiện đại |
| Nhân vật | `toc_may` Tóc Mây (18 tuổi ở cổ tích, người chơi, tóc phép dài 20–22 m) · `gothel` Gothel (người giám hộ kiểm soát, hút sinh lực từ tóc) · `flynn` Flynn (23 tuổi, muốn làm anh hùng nhưng tôn trọng lựa chọn) · `pascal` Pascal (tắc kè hoa, bạn đồng hành câm) · `maximus` Maximus (ngựa tuần tra, hỗ trợ cứu hộ) · `phap_su` Pháp sư (biết quy tắc xuyên thế giới) · `quan_phu_trach` Quan phụ trách (đại diện hoàng gia)
| Cờ | Không dùng cờ; mỗi lựa chọn đi thẳng tới hậu quả riêng. |
| Kết cục | `END_TU_THAO` (tự lập, mở tiệm tóc) · `END_RANH_GIOI` (thoát an toàn, Gothel tự tìm tư vấn) · `END_HOMESTAY` (thỏa thuận lưu trú tự nguyện) · `END_CO_VAN` (ở lại làm cố vấn) · `END_VE_NHA` (cắt tóc phép để về hiện đại) · `END_NHAN_CHUNG` (vạch trần Gothel) · `END_TOC_NGAN` (thoát và mở tiệm) · `END_PHA_PHEP` (rừng mất phép, đổi lấy tự do) · `END_HOP_DONG` (ở lại theo điều khoản có quyền rời đi)

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Tỉnh dậy trong tháp, phát hiện mái tóc phép và Gothel gọi bên ngoài"] --> C1{"LỰA CHỌN 1: Đối phó thế nào?"}
    C1 -->|"1A · Tạm ngoan ngoãn, quan sát"| S02["S02 · Đêm đầu, Flynn xuất hiện và Tóc Mây đánh giá người có thể giúp"]
    C1 -->|"1B · Công khai đòi gặp quản trị viên"| S08["S08 · Tóc Mây công khai mình đến từ thế giới hiện đại"]
    C1 -->|"1C · Im lặng ghi chép, cân nhắc cắt tóc"| S14["S14 · Tóc Mây nhận ra tóc liên quan tới phép và phải chọn"]
    S02 --> C2{"LỰA CHỌN 2: Dùng cơ hội nào?"}
    C2 -->|"2A · Nhờ Flynn giúp thoát, tự đặt ranh giới"| S03["S03 · Flynn đưa Tóc Mây xuống sân đá bằng cứu hộ/phép"]
    C2 -->|"2B · Hỏi chuyện điện thoại, phản biện Gothel"| S05["S05 · Sau hai tuần đặt ranh giới, Gothel tự chọn gặp chuyên gia"]
    C2 -->|"2C · Đề nghị biến tháp thành homestay"| S06["S06 · Tóc Mây thương lượng quyền ra vào và chia lợi nhuận"]
    S03 --> S04["S04 · Tóc Mây tự lập, mở tiệm tóc; Gothel bị xử lý vì giam giữ"]
    S04 --> E1(["ENDING · Tự lập, chưa về nhà"])
    S05 --> E2(["ENDING · Thoát an toàn; Gothel có cơ hội thay đổi nhưng không bảo đảm"])
    S06 --> S07["S07 · Homestay vận hành theo thỏa thuận tự nguyện, Tóc Mây giữ quyền rời đi"]
    S07 --> E3(["ENDING · Ở lại cải tạo tháp, có thu nhập"])
    S08 --> C3{"LỰA CHỌN 3: Tận dụng sự chú ý ra sao?"}
    C3 -->|"3A · Yêu cầu gặp pháp sư và trình kiến thức"| S09["S09 · Pháp sư xác nhận Tóc Mây đến từ thế giới khác; cô nhận chức cố vấn"]
    C3 -->|"3B · Tranh thủ thoát tháp tìm đường về"| S10["S10 · Tóc Mây rời tháp an toàn, tìm pháp sư"]
    C3 -->|"3C · Giả vờ ngoan để ra ngoài tìm nhân chứng"| S13["S13 · Tóc Mây công khai bằng chứng Gothel kiểm soát và hút sinh lực"]
    S09 --> E4(["ENDING · Ở lại làm cố vấn, giúp cải thiện vương quốc"])
    S10 --> S11["S11 · Pháp sư nói tóc là neo phép; Tóc Mây chủ động chọn cắt tóc"]
    S11 --> S12["S12 · Tóc Mây trở về phòng ngủ hiện đại, còn một sợi tóc vàng"]
    S12 --> E5(["ENDING · Về nhà, mất phép và chia tay Pascal"])
    S13 --> E6(["ENDING · Sự thật được công khai; Gothel chịu hậu quả, quan hệ đổ vỡ"])
    S14 --> C4{"LỰA CHỌN 4: Cắt tóc đến mức nào?"}
    C4 -->|"4A · Cắt còn 3–4 m"| S15["S15 · Gothel yếu phép; Tóc Mây thoát bằng bục cứu hộ và mở tiệm"]
    C4 -->|"4B · Cắt cụt, phá neo phép"| S16["S16 · Phép rừng tắt; Tóc Mây chấp nhận mất danh tiếng và chu du"]
    C4 -->|"4C · Không cắt, thương lượng hợp đồng"| S17["S17 · Gothel ký điều khoản; Tóc Mây giữ chìa khóa và quyền rời tháp bất cứ lúc nào"]
    S15 --> E7(["ENDING · Tóc ngắn, tự do, mở tiệm"])
    S16 --> E8(["ENDING · Phá phép, mất sinh kế cũ nhưng được tự do"])
    S17 --> E9(["ENDING · Ở lại theo lựa chọn của mình, có quyền rời đi"])
```

### S01 · Phòng tháp · NỘI · Ngày 1, ngay sau khi tỉnh dậy
**Nhân vật:** Tóc Mây, Gothel, Pascal · **Đạo cụ neo:** gương nhỏ, tóc phép

Một cô gái Gen Z tỉnh dậy trong thân xác Tóc Mây, phát hiện mái tóc vàng dài và không thấy điện thoại. Gothel gọi cô thả tóc xuống; Pascal xác nhận cô không còn ở thế giới cũ. Cô phải chọn phản ứng trước khi Gothel nhận ra điều bất thường.

**LỰA CHỌN 1**
* **1A (ngoan ngoãn đón Gothel, âm thầm quan sát)** → `S02`: có thời gian dò xét nhưng vẫn bị kiểm soát.
* **1B (công khai đòi gặp quản trị viên)** → `S08`: có cơ hội tìm người hiểu phép, nhưng bị chú ý.
* **1C (im lặng ghi chép, cân nhắc cắt tóc)** → `S14`: giữ bí mật và chuẩn bị quyết định, nhưng chưa thoát.

### S02 · Phòng tháp và sân đá · NỘI/NGOẠI · Đêm đầu
**Nhân vật:** Tóc Mây, Gothel, Pascal, Flynn, Maximus · **Đạo cụ neo:** sổ tay, chảo, thẻ cứu hộ

Tóc Mây quan sát cách Gothel dùng sự bảo vệ để biện minh cho kiểm soát. Flynn xuất hiện với ý định cứu người nhưng chưa chứng minh được mình đáng tin. Cô đặt điều kiện: không cưới, không định mệnh, phải đưa cô tới nơi an toàn.

**LỰA CHỌN 2**
* **2A (nhờ Flynn hỗ trợ thoát, tự đặt ranh giới)** → `S03`: có cơ hội rời tháp nhưng phải đối mặt Gothel.
* **2B (hỏi Flynn về điện thoại, phản biện Gothel)** → `S05`: tìm cách bảo vệ quyền nói “không”; cần thời gian và không chắc Gothel thay đổi.
* **2C (đề nghị dùng tháp làm homestay)** → `S06`: đổi tài sản thành thu nhập, nhưng phải có điều khoản bảo vệ quyền tự do.

### S03 · Sân đá · NGOẠI · Đêm
**Nhân vật:** Tóc Mây, Flynn, Maximus · **Đạo cụ neo:** thẻ cứu hộ

Flynn đồng ý đưa Tóc Mây tới chỗ đông người và không áp đặt chuyện tình cảm. Tóc phép hỗ trợ một cuộc xuống sân được thể hiện như phép thuật/cứu hộ, không mô tả kỹ thuật có thể bắt chước ngoài đời. Maximus xác nhận cô đã tới nơi an toàn.

→ `S04`.

### S04 · Quảng trường · NGOẠI · Vài tuần sau
**Nhân vật:** Tóc Mây, Flynn, Pascal, Maximus, Gothel · **Đạo cụ neo:** biển tiệm tóc

Maximus xác nhận Gothel bị xử lý vì giam giữ. Tóc Mây mở tiệm tóc, tự kiếm sống; Flynn làm nhân viên có lương theo thỏa thuận của cô. Cô được tự do nhưng chưa tìm được đường về thế giới cũ.

`END_TU_THAO` · **Kết cục:** tự lập và an toàn; đánh đổi là phải tự mưu sinh, vẫn mang mái tóc dài và chưa về nhà. Chơi lại từ `S01`.

### S05 · Phòng tháp · NỘI · Hai tuần sau
**Nhân vật:** Tóc Mây, Gothel, Pascal · **Đạo cụ neo:** sổ tay, giấy hẹn tư vấn

Tóc Mây hỏi về điện thoại, rồi chất vấn mâu thuẫn trong lời Gothel. Bà tự quyết định gặp chuyên gia; việc đó không đồng nghĩa Tóc Mây phải ở lại hoặc bảo đảm Gothel sẽ thay đổi. Tín hiệu cứu hộ tới; Tóc Mây rời tháp an toàn bằng bục nâng và không cần Gothel cho phép.

`END_RANH_GIOI` · **Kết cục:** Tóc Mây thoát an toàn; Gothel có cơ hội tìm hỗ trợ nhưng trách nhiệm và sự thay đổi của bà còn bỏ ngỏ. Chơi lại từ `S01`.

### S06 · Phòng tháp · NỘI · Đêm sang sáng
**Nhân vật:** Tóc Mây, Gothel, Flynn · **Đạo cụ neo:** bản thỏa thuận homestay

Tóc Mây đề nghị cho khách thuê tháp để đổi lấy quyền ra vào, phần lợi nhuận và cam kết Gothel không hút tóc khi chưa có sự đồng ý. Thỏa thuận ghi rõ Tóc Mây có thể rời đi bất cứ lúc nào, cửa không bị khóa và cô giữ chìa khóa bục nâng; Gothel ký vì lợi ích kinh tế.

→ `S07`.

### S07 · Phòng tháp cải tạo · NỘI · Vài tuần sau
**Nhân vật:** Tóc Mây, Gothel, Pascal, Maximus · **Đạo cụ neo:** bảng giá homestay

Homestay đi vào hoạt động. Maximus kiểm tra việc tuân thủ; Tóc Mây trực tiếp quản lý tiền và quyền ra vào. Cô có thu nhập và quyền tự chủ nhưng vẫn chọn sống tại tháp, chưa về nhà.

`END_HOMESTAY` · **Kết cục:** ở lại theo lựa chọn của mình và có thu nhập; đánh đổi là phải vận hành homestay, tiếp tục giữ ranh giới. Chơi lại từ `S01`.

### S08 · Phòng tháp và sân đá · NỘI/NGOẠI · Sáng ngày 1
**Nhân vật:** Tóc Mây, Gothel, Flynn, Maximus, Pascal · **Đạo cụ neo:** giấy giới thiệu pháp sư

Tóc Mây nói mình đến từ nơi có điện, mạng và trà sữa. Gothel tưởng cô bị nguyền; Flynn biết một pháp sư ở thị trấn. Sự chú ý giúp cô tiếp cận người có thể giải thích xuyên không, nhưng cũng khiến thân phận bị bàn tán.

**LỰA CHỌN 3**
* **3A (yêu cầu gặp pháp sư và trình kiến thức)** → `S09`: có cơ hội được công nhận, đổi lại mất riêng tư.
* **3B (tranh thủ thoát tháp tìm pháp sư)** → `S10`: tự giành quyền di chuyển nhưng chưa biết có thể về nhà không.
* **3C (giả vờ ngoan để ra ngoài tìm nhân chứng)** → `S13`: có thể công khai hành vi của Gothel nhưng quan hệ sẽ đổ vỡ.

### S09 · Sảnh cố vấn · NỘI · Vài ngày sau
**Nhân vật:** Tóc Mây, Pháp sư, Quan phụ trách, Pascal · **Đạo cụ neo:** pha lê, sổ tay

Pháp sư xác nhận Tóc Mây thuộc thế giới khác. Cô trình bày kiến thức thực dụng về vệ sinh và hạ tầng; quan phụ trách bổ nhiệm cô làm cố vấn. Cô có uy tín và thu nhập, nhưng lựa chọn ở lại thay vì tìm đường về.

`END_CO_VAN` · **Kết cục:** ở lại giúp cải thiện vương quốc; đánh đổi là chưa về nhà và đời tư bị chú ý. Chơi lại từ `S01`.

### S10 · Sân đá và đường xuống thị trấn · NGOẠI · Ngày 1
**Nhân vật:** Tóc Mây, Flynn, Maximus, Pascal · **Đạo cụ neo:** bản đồ

Khi Gothel phân tâm, Maximus tổ chức đưa Tóc Mây xuống sân bằng phương án cứu hộ. Flynn đưa bản đồ tới chỗ pháp sư. Tóc Mây chủ động rời nơi trú ẩn và đi tìm câu trả lời.

→ `S11`.

### S11 · Phòng pháp sư · NỘI · Chiều ngày 1
**Nhân vật:** Tóc Mây, Pháp sư, Pascal · **Đạo cụ neo:** pha lê, kéo

Pháp sư cho biết tóc là neo giữ Tóc Mây ở thế giới cổ tích; muốn trở về, cô phải cắt bỏ tóc phép. Tóc Mây tự cân nhắc cái giá, rồi chủ động quyết định cắt; ánh phép tắt.

→ `S12`.

### S12 · Phòng ngủ hiện đại · NỘI · 02:00
**Nhân vật:** Tóc Mây ở hình dạng hiện đại · **Đạo cụ neo:** điện thoại, sợi tóc vàng

Tóc Mây tỉnh lại trong phòng ngủ với mái tóc đen như trước. Điện thoại có mạng; một sợi tóc vàng trong lòng bàn tay khiến cô không thể chắc mọi chuyện chỉ là mơ.

`END_VE_NHA` · **Kết cục:** về nhà và có WiFi; đánh đổi là mất phép thuật, Pascal và cuộc sống cổ tích. Chơi lại từ `S01`.

### S13 · Quảng trường · NGOẠI · Ngày xét chứng
**Nhân vật:** Tóc Mây, Gothel, Flynn, Maximus · **Đạo cụ neo:** sổ ghi chép

Tóc Mây đưa sổ ghi chép ra trước nhân chứng và nói rõ Gothel đã ngăn cô rời tháp. Khi Gothel định hút sinh lực từ tóc, Maximus can thiệp; phép suy yếu và Gothel già đi. Tóc Mây được tự do, nhưng chuyện riêng tư trở thành lời đồn và quan hệ với Gothel đổ vỡ.

`END_NHAN_CHUNG` · **Kết cục:** sự thật được công khai và Gothel chịu hậu quả; không coi sự lão hóa là bệnh lý hay bằng chứng bà đã thay đổi. Chơi lại từ `S01`.

### S14 · Phòng tháp · NỘI · Chiều ngày 1
**Nhân vật:** Tóc Mây, Pascal, Gothel (ngoài khung) · **Đạo cụ neo:** kéo, sổ tay

Tóc Mây phát hiện tóc phản ứng khi Gothel gọi. Pascal cảnh báo cô chưa biết hậu quả của việc cắt tóc; cô đặt kéo xuống và để người chơi quyết định mức độ đánh đổi.

**LỰA CHỌN 4**
* **4A (cắt còn 3–4 m)** → `S15`: Gothel yếu phép một phần; Tóc Mây có thể thoát nhưng không còn dùng tóc như trước.
* **4B (cắt cụt, phá neo phép)** → `S16`: phép rừng tắt; Tóc Mây mất sinh kế và danh tiếng.
* **4C (không cắt, thương lượng hợp đồng)** → `S17`: giữ phép nhưng phải có quyền rời tháp và cách bảo đảm hợp đồng.

### S15 · Phòng tháp và tiệm tóc · NỘI/NGOẠI · Vài tuần sau
**Nhân vật:** Tóc Mây, Gothel, Flynn, Pascal · **Đạo cụ neo:** tóc đã cắt, bục nâng

Tóc Mây cắt một phần tóc; Gothel yếu phép và tóc bạc. Flynn đưa cô xuống bằng bục nâng cứu hộ, không dùng mái tóc ngắn để thoát. Vài tuần sau, Tóc Mây mở tiệm; Gothel hỏi mua tóc giả với giá người nhà nhưng không miễn phí.

`END_TOC_NGAN` · **Kết cục:** tự do, nhẹ gánh và có tiệm tóc; đánh đổi là phép yếu và chưa về nhà. Chơi lại từ `S01`.

### S16 · Phòng tháp và sân đá · NỘI/NGOẠI · Sau khi cắt
**Nhân vật:** Tóc Mây, Gothel, Flynn, Maximus, Pascal · **Đạo cụ neo:** tóc đã cắt, hoa phép

Tóc Mây cắt cụt tóc phép; hoa phát sáng trong rừng tắt nhưng khu rừng vẫn an toàn. Gothel già đi. Tóc Mây rời tháp, mất danh tiếng và nguồn sinh kế cũ, rồi cùng Flynn chu du kể chuyện để kiếm sống.

`END_PHA_PHEP` · **Kết cục:** tự do và chấm dứt phép hút sinh lực; đánh đổi là phép rừng, danh tiếng và sinh kế cũ. Không mặc định Tóc Mây và Flynn kết hôn. Chơi lại từ `S01`.

### S17 · Phòng tháp · NỘI · Ngày 1
**Nhân vật:** Tóc Mây, Gothel, Flynn, Pascal · **Đạo cụ neo:** hợp đồng, chìa khóa bục nâng

Tóc Mây giữ nguyên mái tóc nhưng yêu cầu hợp đồng: được rời tháp bất cứ lúc nào, cửa không bị khóa, cô giữ chìa khóa bục nâng, Gothel không được ép dùng tóc; việc thăm nom phải được hẹn trước. Gothel ký; Tóc Mây giữ bản hợp đồng và chìa khóa. Ở lại là lựa chọn có thể chấm dứt, không phải bị giam giữ dưới tên gọi thỏa thuận.

`END_HOP_DONG` · **Kết cục:** giữ phép và sống theo điều kiện của mình; đánh đổi là tiếp tục ở tháp và phải giám sát việc thực hiện. Chơi lại từ `S01`.

### Ghi chú lệch chuẩn
* Số node giữ theo 17 hậu kỳ gốc; nội dung được gộp theo cảnh, không mang shot/góc máy/thời lượng sang bản duyệt.
* Kết 1B được diễn đạt lại thành thoát an toàn và Gothel tự tìm hỗ trợ; không khẳng định Gothel đã được “trị” hay chắc chắn thay đổi.
* Kết homestay và hợp đồng được làm rõ quyền rời đi, cửa không khóa và quyền giữ chìa khóa để tránh biến kiểm soát thành thỏa thuận tự nguyện trên danh nghĩa.
* Mở truyện ghi rõ thời điểm sau khi tỉnh dậy; kết về nhà giữ mốc 02:00 như bản gốc.

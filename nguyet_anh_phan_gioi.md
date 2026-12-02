# KỊCH BẢN PHÂN NHÁNH — NGUYỆT ẢNH PHÂN GIỚI

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Nguyệt Ảnh Phân Giới (Bản hoàn chỉn.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: Nguyệt Ảnh Phân Giới (Bản hoàn chỉnh: Tiên giới – Ma giới – Giao chiến & giải oan ma giới – 1 nam chính tu tiên + 1 nữ chính ma giới + 1 nữ phụ tiên giới – Có phát triển tình cảm nam nữ chính – 2 lựa chọn/cảnh)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tiên hiệp, tên nhân vật Hán Việt |
| Thể loại · cơ chế | Tiên giới – Ma giới – Giao chiến & giải oan ma giới – 1 nam chính tu tiên + 1 nữ chính ma giới + 1 nữ phụ tiên giới – Có phát triển tình cảm nam nữ chính – 2 lựa chọn/cảnh (theo tiêu đề bản gốc) · Lục Khải đứng giữa Mộ Ly (ma giới, oan khuất dòng tộc) và Lạc Thanh (tiên quan đại diện luật tiên môn) để tìm sự thật về cấm trận |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Hành lang Vấn Giới Đài lúc nửa đêm (S01, S02) · B: Bậc thềm hành lang nhìn ra biển sương lúc rạng sáng và đầu ngày (S03, S04) |
| Nhân vật | `luc_khai` Lục Khải (nam chính, người tu tiên; cổ phục đen huyền – xám khói, cổ kiếm bên hông) · `mo_ly` Mộ Ly (nữ chính, ma giới; ma phục đỏ thắm – đen tuyền, áo choàng lụa sẫm) · `lac_thanh` Lạc Thanh (nữ phụ, tiên giới; tiên phục trắng ngà – xanh băng, trâm ngọc) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_GIAI_OAN_MA_GIOI` (chọn 3A) · `END_KIEM_TAM_THIEN_HA` (chọn 3B) · bản gốc chưa ghi loại |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Vấn Giới Đài nửa đêm, Lục Khải giữa Mộ Ly và Lạc Thanh, giao phong bên mảnh cổ ngọc"] --> C1{"LỰA CHỌN 1: rẽ nhánh sang S02"}
    C1 -->|"1A · Phá vòng giao tranh, mở cổ ngọc kiểm chứng"| S02_A["S02_A · A: Cổ ngọc chiếu rõ vết nứt cấm trận, Lạc Thanh khựng lại"]
    C1 -->|"1B · Ép Mộ Ly và Lạc Thanh đối chất tại bệ đá"| S02_B["S02_B · A: Mộ Ly chỉ dấu ấn trên cổ ngọc, Lạc Thanh chùng mặt dằn vặt"]
    S02_A --> C2{"LỰA CHỌN 2: rẽ nhánh sang S03"}
    S02_B --> C2
    C2 -->|"2A · Kề vai bước ra bậc thềm đối diện rạng sáng"| S03_A["S03_A · B: Bậc thềm nhìn ra biển sương, sự thật cấm trận vỡ òa"]
    C2 -->|"2B · Giữ nhịp kề cạnh, ép Lạc Thanh công bố mật lục"| S03_B["S03_B · B: Bậc thềm rạng sáng, Lạc Thanh trước lựa chọn danh dự hay sai lầm"]
    S03_A --> C3{"LỰA CHỌN 3: rẽ nhánh sang S04"}
    S03_B --> C3
    C3 -->|"3A · Cùng Mộ Ly giải oan trọn vẹn"| S04_A["S04_A · B: Bậc thềm ngập ánh sáng đầu ngày, Lục Khải và Mộ Ly đứng cạnh nhau"]
    C3 -->|"3B · Đứng giữa hai giới, làm chứng cho sự thật"| S04_B["S04_B · B: Bậc thềm ánh nắng sớm, Lục Khải đứng hiên ngang"]
    S04_A --> E_A(["ENDING 1 · Giải Oan Ma Giới"])
    S04_B --> E_B(["ENDING 2 · Kiếm Tâm Thiên Hạ"])
```

### Mở đầu / Tóm tắt

Tại hành lang Vấn Giới Đài nằm giữa ranh giới tiên giới và ma giới chìm trong sương đêm, nam tu sĩ Lục Khải đối mặt trực diện với Mộ Ly (nữ nhân ma giới sắc sảo, mang vết thương và oan khuất dòng tộc) và Lạc Thanh (nữ tiên quan thanh lãnh đại diện luật pháp tiên môn). Cuộc giao phong căng thẳng dần hé lộ vết nứt cổ ngọc chứa sự thật giới vực, đồng thời kéo Lục Khải và Mộ Ly từ đối đầu sang sự che chở và tin cậy lẫn nhau.

**Twist cốt lõi:** Ma giới không hề gây ra hạo kiếp năm xưa — chính người đứng đầu tiên môn đã dùng cấm trận để phong ấn linh mạch và đổ toàn bộ tội lỗi lên ma giới nhằm che giấu sai lầm đạo tâm; hơn thế nữa, Lạc Thanh vốn giữ một phần mật lục chứng minh sự vô tội của ma giới nhưng từng do dự chưa dám công bố vì sợ làm sụp đổ trật tự tiên môn, còn Mộ Ly chính là người đã giữ lại một tia nguyên khí để cứu sinh linh cả hai giới trước khi cấm trận bùng nổ.

### Tuyến nhân vật

* **Lục Khải (Nam chính — Người tu tiên):** Cổ phục tu tiên tông đen huyền – xám khói thêu chỉ bạc trầm, đai sẫm màu, bên hông mang cổ kiếm, dáng đứng vững vàng, ánh mắt sắc sảo và kiên định nhưng trở nên trầm ấm, che chở khi đứng bên Mộ Ly và đối diện sự thật.
* **Mộ Ly (Nữ chính — Ma giới):** Ma phục đỏ thắm – đen tuyền kết hợp áo choàng lụa sẫm màu và trang sức kim loại mảnh sắc nét, vẻ đẹp kiêu kỳ, lạnh lùng và đầy bản lĩnh, ánh mắt mang nỗi oan khuất sâu thẳm rồi dần dịu lại thành sự tin cậy khi được Lục Khải bảo vệ.
* **Lạc Thanh (Nữ phụ — Tiên giới):** Tiên phục trắng ngà – xanh băng thanh lãnh thêu chỉ bạc nhạt, trâm ngọc mảnh, thần thái cao ngạo, điềm đạm nhưng ánh mắt lộ rõ sự giằng xé giữa đạo luật tiên môn và sự thật.

### S01 · Hành lang Vấn Giới Đài lúc nửa đêm — Giao phong và mảnh cổ ngọc (25s)

**Bối cảnh & neo không gian:** Hành lang đá cổ Vấn Giới Đài nối giữa hai giới có cột đá sẫm, đèn lồng vàng trầm, bệ đá đặt mảnh cổ ngọc và linh kiếm, cửa điện mở ra màn sương đêm giao giới.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng trầm hòa sắc sương đêm xanh xám; sắc đỏ thắm – đen tuyền của Mộ Ly và sắc trắng băng của Lạc Thanh tương phản rõ nét quanh dáng đứng đen huyền – xám khói của Lục Khải.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Sương đêm cuộn quanh hành lang Vấn Giới Đài; Lục Khải đứng giữa hành lang, Mộ Ly đứng bên phải với ma khí trầm lạnh, Lạc Thanh đứng bên trái giữ thế tiên pháp.

**Shot 2 (7s · Trung cảnh — Giao chiến mở màn):** Mộ Ly lướt tới tung chưởng/kiếm thế ép sát, Lạc Thanh giơ pháp quyết phản kích, còn Lục Khải rút kiếm đỡ đòn giữa luồng kình lực va chạm mạnh.

**Shot 3 (6s · Cận cảnh):** Mảnh cổ ngọc khắc vết nứt trận pháp và thanh kiếm rung nhẹ trên bệ đá dưới ánh đèn lồng vàng ấm.

**Shot 4 (6s · Cận mặt & thoại):**

**LẠC THANH:** "Ma giới các ngươi gây ra tai họa... hôm nay vẫn dám bước lên Vấn Giới Đài sao?"

**MỘ LY:** "Người đẩy hai giới vào binh đao... chưa bao giờ là ma giới chúng ta!"

**[LỰA CHỌN 1: luồng rẽ nhánh sang S02]**

* **1A** · Nhánh Xông Lên Phá Vòng Giao Tranh Để Kiểm Chứng Cổ Ngọc: Lục Khải hất ngược thế công của cả hai, lao tới bệ đá mở mảnh cổ ngọc để tự mắt kiểm chứng lời khẳng định của Mộ Ly.
  * Trạng thái & cách ghép clip: Chuyển nhanh từ giao tranh cận chiến sang điều tra vật chứng.
  * Cảnh tiếp theo (S02_A): Vẫn tại hành lang Vấn Giới Đài, ánh sáng cổ ngọc chiếu rõ vết nứt cấm trận; Lạc Thanh khựng lại khi nhận ra dấu ấn quen thuộc.
* **1B** · Nhánh Ép Mộ Ly & Lạc Thanh Đối Chất Tại Bệ Đá: Lục Khải giữ kiếm ngang giữa hai nữ nhân vật, buộc Mộ Ly và Lạc Thanh nói rõ bí mật của trận chiến năm xưa.
  * Trạng thái & cách ghép clip: Giữ thế chủ động trên chiến trường, đẩy mâu thuẫn đối thoại sang bước ngoặt mới.
  * Cảnh tiếp theo (S02_B): Vẫn tại hành lang Vấn Giới Đài, Mộ Ly chỉ thẳng vào dấu ấn trên cổ ngọc; sắc mặt Lạc Thanh chùng xuống đầy dằn vặt.

### S02 · Bên bệ đá giữa sương đêm — Cú chạm giữ nhau giữa dư chấn cổ ngọc (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bệ đá đặt mảnh cổ ngọc và linh kiếm, cột đá sẫm, đèn lồng vàng ấm và màn sương đêm giao giới phía sau.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng ấm chiếu rõ vết nứt cổ ngọc, ánh mắt kiên định và che chở của Lục Khải, sự rung động bớt gai góc của Mộ Ly và nỗi dao động của Lạc Thanh.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Vết nứt trên mảnh cổ ngọc bùng lên luồng dư chấn bất ngờ; Lục Khải lướt tới chắn trước Mộ Ly, thân kiếm gạt luồng khí trong khi tay kia khẽ giữ nhịp bước của cô để không bị đẩy lùi.

**Shot 2 (6s · Cận cảnh):** Khoảnh khắc Lục Khải giữ nhịp cho Mộ Ly sát bên bệ đá — ánh mắt hai người chạm nhau trong tích tắc khi sự phòng bị của Mộ Ly khẽ chùng xuống, còn dấu ấn cấm trận trên cổ ngọc lộ rõ nguồn gốc từ tiên môn.

**Shot 3 (6s · Trung cảnh):** Lạc Thanh sững người khi đối diện dấu ấn không thể chối cãi, còn Mộ Ly nhìn Lục Khải với ánh mắt sắc sảo mà bớt đi phần lạnh băng.

**Shot 4 (6s · Cận mặt & thoại):**

**MỘ LY (giọng trầm xuống, bớt sắc lạnh):** "Ngươi chắn cho ta... dù biết rõ thân phận ma giới của ta sao?"

**LỤC KHẢI (ánh mắt dịu lại khi nhìn cô):** "Ta chỉ chắn cho người đang đứng trước sự thật... và trước mắt ta lúc này, chỉ có nàng."

**[LỰA CHỌN 2: luồng rẽ nhánh sang S03]**

* **2A** · Nhánh Kề Vai Bước Ra Bậc Thềm Đối Diện Rạng Sáng: Lục Khải hạ kiếm nhưng vẫn đứng sát cạnh bảo vệ Mộ Ly, cùng cô bước ra bậc thềm đối diện biển sương khi bình minh ló dạng.
  * Trạng thái & cách ghép clip: Khoảng cách giữa Lục Khải và Mộ Ly thu hẹp rõ rệt, chuyển từ đối đầu sang sự gắn kết, che chở và tin tưởng lẫn nhau.
  * Cảnh tiếp theo (S03_A): Ra bậc thềm hành lang nhìn ra biển sương lúc rạng sáng; sự thật về cấm trận vỡ òa, tình cảm âm thầm nảy nở giữa ranh giới tiên – ma.
* **2B** · Nhánh Giữ Nhịp Kề Cạnh & Ép Lạc Thanh Công Bố Mật Lục: Lục Khải giữ thế đứng bảo hộ bên Mộ Ly, hướng kiếm về phía Lạc Thanh để buộc sự thật phải phơi bày trước rạng sáng.
  * Trạng thái & cách ghép clip: Vững vàng, che chở nhưng vẫn sắc bén khi đối diện luật pháp tiên môn.
  * Cảnh tiếp theo (S03_B): Ra bậc thềm hành lang nhìn ra biển sương lúc rạng sáng; Lạc Thanh đứng trước lựa chọn giữ danh dự tiên môn hay thừa nhận sai lầm.

### S03 · TWIST GIẢI OAN MA GIỚI & CHÂN TƯỚNG CẤM TRẬN — Bậc thềm hành lang nhìn ra biển sương lúc rạng sáng (25s)

**Bối cảnh & neo không gian:** Bậc thềm đá của hành lang Vấn Giới Đài nhìn ra biển sương khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh bình minh và cửa điện mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm nổi bật dáng đứng kiên cường của Lục Khải, sắc đỏ thắm của Mộ Ly và sắc trắng băng của Lạc Thanh khi sự thật được giải oan.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Lục Khải và Mộ Ly bước ra bậc thềm hành lang kề sát nhau khi sương sớm bắt đầu tan, Lạc Thanh bước theo sau với vẻ mặt trầm tư.

**Shot 2 (7s · Cận cảnh):** Mảnh cổ ngọc tỏa sáng dịu dưới ánh rạng sáng; Lục Khải khẽ nghiêng người giữ nhịp linh lực ổn định cho Mộ Ly, xác nhận ma giới từng bị vu oan nhằm che giấu cấm trận của người đứng đầu tiên môn và Mộ Ly từng giữ lại một tia nguyên khí bảo toàn sinh linh.

**Shot 3 (6s · Cận mặt & thoại):**

**LỤC KHẢI (giọng trầm ấm, kiên định):** "Tội danh năm xưa không thuộc về ma giới... hôm nay, ta sẽ cùng nàng trả lại sự trong sạch cho những kẻ đã bị oan khuất!"

**MỘ LY (ánh mắt chùng xuống, đầy tin cậy):** "Giữa ranh giới hai giới này... có lẽ đây là lần đầu tiên ta cảm thấy mình không còn đơn độc."

**Shot 4 (6s · Lia máy ngang):** Lạc Thanh khẽ cúi mắt thừa nhận phần sự thật mình từng giữ kín, khép lại cuộc giao tranh mù quáng của đêm dài trước ánh bình minh.

**[LỰA CHỌN 3: luồng rẽ nhánh sang S04]**

* **3A** · Nhánh Cùng Mộ Ly Giải Oan Trọn Vẹn & Giữ Trọn Nhịp Đồng Hành (END_GIAI_OAN_MA_GIOI): Lục Khải đứng sát bên Mộ Ly, cùng phơi bày toàn bộ sự thật trước rạng sáng để rửa sạch nỗi oan khuất cho ma giới và mở ra sợi dây gắn kết giữa hai người.
  * Trạng thái & cách ghép clip: Giải tỏa hận thù giới vực, tình cảm giữa nam chính tu tiên và nữ chính ma giới lắng đọng, sâu sắc.
  * Cảnh tiếp theo (S04_A): Hành lang/bậc thềm ngập ánh sáng đầu ngày, Lục Khải và Mộ Ly đứng vững vàng cạnh nhau trước bình minh giải oan → Dẫn tới END_GIAI_OAN_MA_GIOI.
* **3B** · Nhánh Đứng Giữa Hai Giới Giữ Trọn Công Lý & Đạo Nghĩa (END_KIEM_TAM_THIEN_HA): Lục Khải giữ chặt cổ ngọc, trao Mộ Ly ánh nhìn vững vàng trước khi đứng ra làm chứng cho sự thật giữa cả hai giới.
  * Trạng thái & cách ghép clip: Bản lĩnh, giữ trọn lời hứa bảo vệ sự thật nhưng vẫn mang dư âm tình cảm khó nói thành lời.
  * Cảnh tiếp theo (S04_B): Hành lang/bậc thềm ngập ánh sáng đầu ngày, Lục Khải đứng hiên ngang giữa ánh nắng sớm → Dẫn tới END_KIEM_TAM_THIEN_HA.

### S04 · Ánh sáng đầu ngày trên bậc thềm — Khi sương giới vực tan hết (25s)

**Bối cảnh & neo không gian:** Bậc thềm và hành lang Vấn Giới Đài nhìn ra biển sương dưới ánh sáng ban mai dịu nhẹ, đèn lồng tắt dần và cột đá gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh bạc hòa sắc vàng nhạt trong trẻo, làm nổi bật dáng đứng kiên cường của Lục Khải dưới nắng sớm.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh sáng đầu ngày rọi xuống bậc thềm hành lang; sương đêm tan dần để lộ khoảng trời rộng mở giữa hai giới.

**Shot 2 (6s · Trung cảnh):** Dáng đứng tự chủ, kiên cường và trầm tĩnh của Lục Khải trên bậc thềm.

**Shot 3 (6s · Cận cảnh):** Ánh mắt sâu thẳm, vững vàng và sáng tỏ của Lục Khải khép lại cảnh phim.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong ánh sáng buổi sớm.

### CÁC KẾT CỤC

#### END_GIAI_OAN_MA_GIOI · ENDING 1 – Giải Oan Ma Giới *(bản gốc chưa ghi loại)*

*Điều kiện:* chọn 3A → `S04_A`.

**Thoại kết:** Lục Khải: "Ánh sáng hôm nay sẽ xóa đi lời vu oan kéo dài suốt trăm năm... và từ hôm nay, ta sẽ không để nàng phải đối mặt với giới vực này một mình." — Mộ Ly: "Nếu công lý đã được gọi tên... thì lời oán hận này cũng có thể khép lại bên cạnh ngươi."

**Lời dẫn (VO / Dòng kết):** "Khi sự thật về cấm trận được phơi bày dưới bình minh, nỗi oan khuất của ma giới được rửa sạch, còn sự rung động giữa hai bờ ranh giới cũng vừa kịp chớm nở."

#### END_KIEM_TAM_THIEN_HA · ENDING 2 – Kiếm Tâm Thiên Hạ *(bản gốc chưa ghi loại)*

*Điều kiện:* chọn 3B → `S04_B`.

**Thoại kết:** Lục Khải: "Thanh kiếm của ta không chém kẻ vô tội... và lời hứa che chở của ta dành cho nàng cũng chưa từng đổi." — Lạc Thanh: "Tiên môn năm xưa... đã nợ một lời thừa nhận."

**Lời dẫn (VO / Dòng kết):** "Đứng giữa tiên giới và ma giới, người tu tiên ấy đã chọn sự thật làm ranh giới cao nhất của đạo kiếm, giữ trọn một niềm thương thầm lặng dưới nắng sớm."

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Lựa chọn 1 và 2 không đổi kết:** 1A/1B chỉ đổi mô tả `S02_A`/`S02_B`, 2A/2B chỉ đổi `S03_A`/`S03_B`; thoại và shot của `S02`, `S03` dùng chung. Kết chỉ phụ thuộc lựa chọn 3. Bản gốc không có cờ.
* **Hai kết cùng một cảnh `S04`:** `S04_A` và `S04_B` dùng chung các shot của `S04`; hai kết chỉ khác thoại kết và lời dẫn. Bản gốc không ghi loại kết (True/Bad…) và chưa ghi điểm chơi lại.
* **Bản gốc không ghi câu hỏi cho từng lựa chọn:** tiêu đề `[LỰA CHỌN n: luồng rẽ nhánh sang …]` lấy từ dòng "Lựa chọn & luồng rẽ nhánh sang …" của bản gốc.
* **Tên kết cục:** bản gốc chỉ ghi ID; tên hiển thị "Giải Oan Ma Giới" / "Kiếm Tâm Thiên Hạ" là phục hồi dấu từ ID.
* **Ba nhân vật có tên trong cùng một khung hình** (S01 toàn cảnh, S03 shot 1): vượt quy ước ≤ 2 nhân vật có tên/khung của Mức 3.
* **Thời lượng:** mọi đường đều 4 cảnh × 25s = 100s (dưới gợi ý đường ngắn nhất ≥ 180s).
* **Chi tiết chưa khớp/chưa trả:** "mật lục" của Lạc Thanh và "người đứng đầu tiên môn" (kẻ lập cấm trận) không xuất hiện trên cảnh nào; 2B/`S03_B` nói Lạc Thanh còn đứng trước lựa chọn nhưng shot 4 của `S03` luôn là Lạc Thanh thừa nhận; 3B (đứng giữa hai giới) và 3A (giải oan) khác nhau chủ yếu ở thoại kết; Mộ Ly "giữ lại một tia nguyên khí" chỉ nằm trong mô tả, chưa có hình.
* **Prompt AI:** mục "Prompt AI (Anchor + S01–S04)" của bản gốc không đưa vào trang Mức 1 (Mức 1 không chứa prompt ảnh/video); còn nguyên trong file .txt gốc.

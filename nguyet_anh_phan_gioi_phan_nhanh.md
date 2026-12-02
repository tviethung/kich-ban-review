# KỊCH BẢN PHÂN NHÁNH — NGUYỆT ẢNH PHÂN GIỚI (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `nguyet_anh_phan_gioi.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Tiên hiệp (Hán Việt) · không có tiền tệ; (bản gốc chưa ghi thị trường) |
| Thể loại · cơ chế | Tiên giới – Ma giới – Giao chiến & giải oan ma giới · 1 nam chính tu tiên, 1 nữ chính ma giới, 1 nữ phụ tiên giới, có phát triển tình cảm · Lục Khải đứng giữa Mộ Ly và Lạc Thanh, tìm sự thật về cấm trận; cái giá là phải có đủ bằng chứng mới giải oan được, còn một mình làm chứng thì chỉ giữ được danh dự |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Hành lang Vấn Giới Đài lúc nửa đêm (S01, S02) · B: Bậc thềm hành lang nhìn ra biển sương lúc rạng sáng (S03–S05) · C: Đài Phán Quyết lát đá ở đầu bậc thềm, buổi sớm (S06, S07) |
| Nhân vật | `luc_khai` Lục Khải (nam chính, tu tiên; cổ phục đen huyền – xám khói, cổ kiếm bên hông) · `mo_ly` Mộ Ly (nữ chính, ma giới; ma phục đỏ thắm – đen tuyền, áo choàng lụa sẫm) · `lac_thanh` Lạc Thanh (nữ phụ, tiên giới; tiên phục trắng ngà – xanh băng, trâm ngọc, tay áo giữ ngọc giản bạc). Vai phụ không tên: Chấp Pháp Trưởng Lão và đoàn chấp pháp tiên môn (không lên khung cùng hai nhân vật có tên trong cùng cú máy) |
| Cờ | `da_kiem_chung=true` · **ĐÃ KIỂM CHỨNG CỔ NGỌC**: Lục Khải đã tận mắt thấy ấn cấm trận của chưởng môn trên cổ ngọc — đặt ở 1A, 2A hoặc 4A, đọc ở 5A — gợi ý khóa: "Chưa tận mắt kiểm chứng cổ ngọc" / "The jade shard has not been verified" <br> `mat_luc_lo=true` · **MẬT LỤC ĐÃ LỘ**: ngọc giản mật lục của Lạc Thanh đã bị lộ ra (thoáng thấy ở 1B, buộc mở ra ở 2B, nàng tự nói nốt ở 3A) — đặt ở 1B, 2B hoặc 3A, đọc ở 5A — gợi ý khóa: "Mật lục vẫn nằm trong tay áo Lạc Thanh" / "The secret record is still hidden" |
| Cờ là gì? | ĐÃ KIỂM CHỨNG CỔ NGỌC = bằng chứng vật: ấn của người đứng đầu tiên môn trên cấm trận. MẬT LỤC ĐÃ LỘ = bằng chứng lời: bản ghi của tiên môn chứng minh ma giới vô tội. Muốn giải oan trọn vẹn trước chấp pháp cần cả hai |
| Kết cục | `END_GIAI_OAN_MA_GIOI` (True, cần cả hai cờ, chọn 5A) · `END_KIEM_TAM_THIEN_HA` (Bittersweet, chọn 5B) · `END_KIEM_PHA_CAM_TRAN` (Bad, chọn 5C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Vấn Giới Đài nửa đêm, Lục Khải giữa Mộ Ly và Lạc Thanh, giao phong bên mảnh cổ ngọc"] --> C1{"LỰA CHỌN 1: phá vòng giao tranh thế nào?"}
    C1 -->|"1A · Hất ngược thế công, tự tay mở cổ ngọc (đặt cờ ĐÃ KIỂM CHỨNG CỔ NGỌC)"| S02_A["S02_A · A: Cổ ngọc chiếu rõ ấn cấm trận, Lạc Thanh khựng lại"]
    C1 -->|"1B · Giữ kiếm ngang, ép hai nàng đối chất tại bệ đá (đặt cờ MẬT LỤC ĐÃ LỘ)"| S02_B["S02_B · A: Mộ Ly chạm cổ ngọc, ngọc giản trong tay áo Lạc Thanh lộ ra"]
    S02_A --> C2{"LỰA CHỌN 2: trời hửng sáng"}
    S02_B --> C2
    C2 -->|"2A · Kề vai ra bậc thềm, để bình minh soi ấn trên cổ ngọc (đặt cờ ĐÃ KIỂM CHỨNG CỔ NGỌC)"| S03_A["S03_A · B: Bậc thềm biển sương, ấn cấm trận hiện trọn dưới rạng sáng"]
    C2 -->|"2B · Hướng kiếm về Lạc Thanh, ép nàng mở mật lục (đặt cờ MẬT LỤC ĐÃ LỘ)"| S03_B["S03_B · B: Bậc thềm rạng sáng, Lạc Thanh mở mật lục"]
    S03_A --> C3{"LỰA CHỌN 3: Lạc Thanh còn giấu điều gì?"}
    S03_B --> C4{"LỰA CHỌN 4: mật lục đã mở"}
    C3 -->|"3A · Xin Lạc Thanh nói nốt phần nàng giấu (đặt cờ MẬT LỤC ĐÃ LỘ)"| S04_A["S04_A · B: Lạc Thanh đặt mật lục cạnh cổ ngọc, nói nốt phần nàng giấu"]
    C3 -->|"3B · Không ép nàng, quay sang giữ nhịp linh lực cho Mộ Ly"| S04_B["S04_B · B: Mộ Ly xòe đốm sáng bạc, kể đêm cấm trận bùng nổ"]
    C4 -->|"4A · Đối chiếu cổ ngọc với ấn trong mật lục (đặt cờ ĐÃ KIỂM CHỨNG CỔ NGỌC)"| S04_C["S04_C · B: Hai ấn trùng khít trên lan can đá"]
    C4 -->|"4B · Trao mật lục cho Mộ Ly giữ, tin lời nàng"| S04_D["S04_D · B: Mộ Ly cầm mật lục, thấy tên mình trong dòng ghi nhận"]
    S04_A --> S05["S05 · B: Sương tan, chuông Thiên Môn vang, đoàn chấp pháp lên bậc thềm"]
    S04_B --> S05
    S04_C --> S05
    S04_D --> S05
    S05 --> S06["S06 · C: Đài Phán Quyết, Chấp Pháp Trưởng Lão đòi giao Mộ Ly và cổ ngọc"]
    S06 --> C5{"LỰA CHỌN 5: đối đáp với chấp pháp"}
    C5 -->|"5A · Cùng Mộ Ly trình cổ ngọc và mật lục, giải oan trọn vẹn (cần cờ ĐÃ KIỂM CHỨNG CỔ NGỌC: đi 1A, 2A hoặc 4A; và cờ MẬT LỤC ĐÃ LỘ: đi 1B, 2B hoặc 3A)"| S07_A["S07_A · C: Ánh sáng đầu ngày, ấn cấm trận vỡ, Lục Khải và Mộ Ly đứng cạnh nhau"]
    C5 -->|"5B · Đứng giữa hai giới, một mình làm chứng bằng danh dự"| S07_B["S07_B · C: Nắng sớm, Lục Khải đứng hiên ngang, Mộ Ly lùi về cổng giới"]
    C5 -->|"5C · Rút kiếm chém vào cấm trận, mở đường cho Mộ Ly"| S07_C["S07_C · C: Cấm trận nổ, linh mạch tràn ra, chấp pháp hô ma giới phá trận"]
    S07_A --> E_A(["ENDING 1 · Giải Oan Ma Giới"])
    S07_B --> E_B(["ENDING 2 · Kiếm Tâm Thiên Hạ"])
    S07_C --> E_C(["ENDING 3 · Kiếm Phá Cấm Trận"])
```

### Mở đầu / Tóm tắt

Tại hành lang Vấn Giới Đài nằm giữa ranh giới tiên giới và ma giới chìm trong sương đêm, nam tu sĩ Lục Khải đối mặt trực diện với Mộ Ly (nữ nhân ma giới sắc sảo, mang vết thương và oan khuất dòng tộc) và Lạc Thanh (nữ tiên quan thanh lãnh đại diện luật pháp tiên môn). Cuộc giao phong căng thẳng dần hé lộ vết nứt cổ ngọc chứa sự thật giới vực, đồng thời kéo Lục Khải và Mộ Ly từ đối đầu sang sự che chở và tin cậy lẫn nhau.

**Twist cốt lõi:** Ma giới không hề gây ra hạo kiếp năm xưa — chính người đứng đầu tiên môn (chưởng môn) đã dùng cấm trận để phong ấn linh mạch và đổ toàn bộ tội lỗi lên ma giới nhằm che giấu sai lầm đạo tâm; ấn của chưởng môn khắc ngay trên vết nứt cổ ngọc. Lạc Thanh giữ một cuộn ngọc giản bạc (mật lục) chứng minh sự vô tội của ma giới nhưng chưa dám công bố vì sợ làm sụp đổ trật tự tiên môn, còn Mộ Ly chính là người đã giữ lại một tia nguyên khí (đốm sáng bạc trong lòng bàn tay) để cứu sinh linh cả hai giới trước khi cấm trận bùng nổ.

### Tuyến nhân vật

* **Lục Khải (Nam chính — Người tu tiên):** Cổ phục tu tiên tông đen huyền – xám khói thêu chỉ bạc trầm, đai sẫm màu, bên hông mang cổ kiếm, dáng đứng vững vàng, ánh mắt sắc sảo và kiên định nhưng trở nên trầm ấm, che chở khi đứng bên Mộ Ly và đối diện sự thật.
* **Mộ Ly (Nữ chính — Ma giới):** Ma phục đỏ thắm – đen tuyền kết hợp áo choàng lụa sẫm màu và trang sức kim loại mảnh sắc nét, vẻ đẹp kiêu kỳ, lạnh lùng và đầy bản lĩnh, ánh mắt mang nỗi oan khuất sâu thẳm rồi dần dịu lại thành sự tin cậy khi được Lục Khải bảo vệ.
* **Lạc Thanh (Nữ phụ — Tiên giới):** Tiên phục trắng ngà – xanh băng thanh lãnh thêu chỉ bạc nhạt, trâm ngọc mảnh, tay áo luôn siết một cuộn ngọc giản bạc; thần thái cao ngạo, điềm đạm nhưng ánh mắt lộ rõ sự giằng xé giữa đạo luật tiên môn và sự thật.

### S01 · Hành lang Vấn Giới Đài lúc nửa đêm — Giao phong và mảnh cổ ngọc (≈35s)

**Bối cảnh & neo không gian:** Hành lang đá cổ Vấn Giới Đài nối giữa hai giới có cột đá sẫm, đèn lồng vàng trầm, bệ đá đặt mảnh cổ ngọc và linh kiếm, cửa điện mở ra màn sương đêm giao giới.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng trầm hòa sắc sương đêm xanh xám; sắc đỏ thắm – đen tuyền của Mộ Ly và sắc trắng băng của Lạc Thanh tương phản rõ nét quanh dáng đứng đen huyền – xám khói của Lục Khải.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Sương đêm cuộn quanh hành lang Vấn Giới Đài; Lục Khải đứng giữa hành lang, hai bóng nữ nhân đối nhau ở hai đầu — Mộ Ly bên phải với ma khí trầm lạnh, Lạc Thanh bên trái giữ thế tiên pháp (cú máy xa, hai bóng chỉ là hình dáng).

**Shot 2 (7s · Trung cảnh — Giao chiến mở màn):** Mộ Ly lướt tới tung chưởng/kiếm thế ép sát, Lục Khải rút kiếm đỡ đòn giữa luồng kình lực va chạm mạnh.

**Shot 3 (5s · Cận cảnh):** Lạc Thanh giơ pháp quyết phản kích; tay áo kia siết chặt một cuộn ngọc giản bạc (mật lục tiên môn).

**Shot 4 (6s · Cận cảnh):** Mảnh cổ ngọc khắc vết nứt trận pháp và thanh kiếm rung nhẹ trên bệ đá dưới ánh đèn lồng vàng ấm.

**Shot 5 (11s · Cận mặt & thoại):**

**LẠC THANH:** "Ma giới các ngươi gây ra tai họa... hôm nay vẫn dám bước lên Vấn Giới Đài sao?"

**MỘ LY:** "Người đẩy hai giới vào binh đao... chưa bao giờ là ma giới chúng ta!"

**[LỰA CHỌN 1: phá vòng giao tranh thế nào?]**

* **1A** · Hất ngược thế công của cả hai, lao tới bệ đá tự tay mở mảnh cổ ngọc để kiểm chứng lời Mộ Ly. → `S02_A` (đặt cờ ĐÃ KIỂM CHỨNG CỔ NGỌC)
* **1B** · Giữ kiếm ngang giữa hai nữ nhân, buộc Mộ Ly và Lạc Thanh đối chất tại bệ đá. → `S02_B` (đặt cờ MẬT LỤC ĐÃ LỘ)

### S02_A · Bên bệ đá — Cổ ngọc mở ra, dư chấn (≈35s)

**Bối cảnh & neo không gian:** Giữ nguyên bệ đá đặt mảnh cổ ngọc và linh kiếm, cột đá sẫm, đèn lồng vàng ấm và màn sương đêm giao giới phía sau.

**Ánh sáng & màu sắc:** Ánh cổ ngọc bạc chiếu rõ vết nứt, ánh mắt kiên định của Lục Khải và nỗi dao động của Lạc Thanh.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Lục Khải hất ngược thế công của cả hai, chạm tay lên cổ ngọc; ánh sáng cổ ngọc chiếu rõ vết nứt cấm trận, bên trong khắc một ấn lạ: ấn của chưởng môn tiên môn.

**Shot 2 (6s · Trung cảnh):** Vết nứt bùng lên luồng dư chấn bất ngờ; Lục Khải lướt tới chắn trước Mộ Ly, thân kiếm gạt luồng khí trong khi tay kia khẽ giữ nhịp bước của cô để không bị đẩy lùi; trong lòng bàn tay Mộ Ly chớp lên một đốm sáng bạc nhỏ (tia nguyên khí nàng đã giữ lại), nàng vội nắm tay lại; ánh mắt hai người chạm nhau trong tích tắc.

**Shot 3 (6s · Cận cảnh):** Lạc Thanh khựng lại khi nhận ra dấu ấn quen thuộc, bàn tay siết chặt tay áo.

**Shot 4 (16s · Cận mặt & thoại):**

**MỘ LY (giọng trầm xuống, bớt sắc lạnh):** "Ngươi chắn cho ta... dù biết rõ thân phận ma giới của ta sao?"

**LỤC KHẢI (ánh mắt dịu lại khi nhìn cô):** "Ta chỉ chắn cho người đang đứng trước sự thật... và trước mắt ta lúc này, chỉ có nàng."

### S02_B · Bên bệ đá — Đối chất, ngọc giản lộ ra (≈35s)

**Bối cảnh & neo không gian:** Lục Khải đứng giữa bệ đá, kiếm ngang ngực; Mộ Ly đứng bên phải, Lạc Thanh bên trái; cổ ngọc và linh kiếm ở trung tâm.

**Ánh sáng & màu sắc:** Đèn lồng vàng ấm, ánh cổ ngọc lấp lánh lên gương mặt ba người khi đối chất kéo dài.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Mộ Ly chỉ thẳng vào dấu nứt trên cổ ngọc, giọng sắc nhưng không khép kín; Lục Khải giữ kiếm ngang không nghiêng về bên nào.

**Shot 2 (6s · Trung cảnh):** Mộ Ly đặt lòng bàn tay lên cổ ngọc: một đốm sáng bạc (tia nguyên khí nàng đã giữ lại) bùng lên, vết nứt tuôn dư chấn; Lục Khải lướt tới chắn trước Mộ Ly, tay kia khẽ giữ nhịp bước của nàng; ánh mắt hai người chạm nhau trong tích tắc.

**Shot 3 (6s · Cận cảnh):** Lạc Thanh sững người, tay áo bị dư chấn hất tung để lộ một góc cuộn ngọc giản bạc.

**Shot 4 (16s · Cận mặt & thoại):**

**MỘ LY (giọng trầm xuống, bớt sắc lạnh):** "Ngươi chắn cho ta... dù biết rõ thân phận ma giới của ta sao?"

**LỤC KHẢI (ánh mắt dịu lại khi nhìn cô):** "Ta chỉ chắn cho người đang đứng trước sự thật... và trước mắt ta lúc này, chỉ có nàng."

**[LỰA CHỌN 2: trời hửng sáng]**

* **2A** · Hạ kiếm nhưng vẫn đứng sát cạnh Mộ Ly, cùng nàng bước ra bậc thềm để ánh bình minh soi rõ ấn trên cổ ngọc. → `S03_A` (đặt cờ ĐÃ KIỂM CHỨNG CỔ NGỌC)
* **2B** · Giữ thế bảo hộ bên Mộ Ly, hướng kiếm về Lạc Thanh để buộc nàng mở mật lục trước rạng sáng. → `S03_B` (đặt cờ MẬT LỤC ĐÃ LỘ)

### S03_A · TWIST GIẢI OAN MA GIỚI — Bậc thềm nhìn ra biển sương lúc rạng sáng (≈40s)

**Bối cảnh & neo không gian:** Bậc thềm đá của hành lang Vấn Giới Đài nhìn ra biển sương khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh bình minh và cửa điện mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm nổi bật dáng đứng kiên cường của Lục Khải và sắc đỏ thắm của Mộ Ly.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Lục Khải và Mộ Ly bước ra bậc thềm kề sát nhau khi sương sớm bắt đầu tan.

**Shot 2 (9s · Cận cảnh):** Mảnh cổ ngọc tỏa sáng dịu dưới ánh rạng sáng, ấn của chưởng môn hiện trọn trên vết nứt; Lục Khải khẽ nghiêng người giữ nhịp linh lực ổn định cho Mộ Ly, xác nhận ma giới từng bị vu oan nhằm che giấu cấm trận của người đứng đầu tiên môn và Mộ Ly từng giữ lại một tia nguyên khí bảo toàn sinh linh.

**Shot 3 (17s · Cận mặt & thoại):**

**LỤC KHẢI (giọng trầm ấm, kiên định):** "Tội danh năm xưa không thuộc về ma giới... hôm nay, ta sẽ cùng nàng trả lại sự trong sạch cho những kẻ đã bị oan khuất!"

**MỘ LY (ánh mắt chùng xuống, đầy tin cậy):** "Giữa ranh giới hai giới này... có lẽ đây là lần đầu tiên ta cảm thấy mình không còn đơn độc."

**Shot 4 (8s · Lia máy ngang):** Lạc Thanh bước theo ra sau, dừng lại ở cửa điện, bàn tay siết chặt cuộn ngọc giản trong tay áo, cúi mắt, chưa nói ra phần mình giấu.

**[LỰA CHỌN 3: Lạc Thanh còn giấu điều gì?]**

* **3A** · Xin Lạc Thanh nói nốt phần nàng giấu. → `S04_A` (đặt cờ MẬT LỤC ĐÃ LỘ)
* **3B** · Không ép nàng, quay sang giữ nhịp linh lực cho Mộ Ly. → `S04_B`

### S03_B · TWIST CHÂN TƯỚNG CẤM TRẬN — Bậc thềm rạng sáng, Lạc Thanh mở mật lục (≈40s)

**Bối cảnh & neo không gian:** Cùng bậc thềm đá nhìn ra biển sương; Lục Khải đứng giữa bậc thềm hướng kiếm về Lạc Thanh, Mộ Ly đứng sát phía sau anh.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm nổi bật chữ bạc của cuộn ngọc giản và sắc trắng băng của Lạc Thanh.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Lục Khải (tay kia ôm mảnh cổ ngọc mang từ bệ đá) và Mộ Ly bước ra bậc thềm kề sát nhau, Lục Khải xoay mũi kiếm về phía Lạc Thanh đang bước theo (Lạc Thanh ngoài khung).

**Shot 2 (9s · Cận cảnh):** Lạc Thanh mở cuộn ngọc giản bạc dưới rạng sáng: những dòng chữ ghi cấm trận do chưởng môn lập, linh mạch bị phong, ma giới bị gán tội, và một dòng ghi nhận Mộ Ly đã giữ lại nguyên khí cứu sinh linh hai giới.

**Shot 3 (17s · Cận mặt & thoại):**

**LỤC KHẢI (giọng trầm ấm, kiên định):** "Tội danh năm xưa không thuộc về ma giới... hôm nay, ta sẽ cùng nàng trả lại sự trong sạch cho những kẻ đã bị oan khuất!"

**MỘ LY (ánh mắt chùng xuống, đầy tin cậy):** "Giữa ranh giới hai giới này... có lẽ đây là lần đầu tiên ta cảm thấy mình không còn đơn độc."

**Shot 4 (8s · Lia máy ngang):** Lạc Thanh khẽ cúi mắt thừa nhận phần sự thật mình từng giữ kín, đặt cuộn mật lục vào tay Lục Khải, khép lại cuộc giao tranh mù quáng của đêm dài trước ánh bình minh.

**[LỰA CHỌN 4: mật lục đã mở]**

* **4A** · Đặt cổ ngọc cạnh ấn trong mật lục để đối chiếu. → `S04_C` (đặt cờ ĐÃ KIỂM CHỨNG CỔ NGỌC)
* **4B** · Trao mật lục cho Mộ Ly giữ, tin lời nàng. → `S04_D`

### S04_A · Bậc thềm — Lạc Thanh nói nốt phần nàng giấu (≈35s)

**Bối cảnh & neo không gian:** Bậc thềm đá nhìn ra biển sương, đèn lồng sắp tắt; Lạc Thanh đứng sát cửa điện, Lục Khải đứng cách nàng ba bước, cổ ngọc đặt trên lan can đá giữa hai người.

**Ánh sáng & màu sắc:** Ánh bạc rạng sáng trên cuộn ngọc giản; sắc trắng băng của Lạc Thanh nhạt đi trong sương.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Lạc Thanh rút cuộn ngọc giản bạc khỏi tay áo, đặt cạnh cổ ngọc trên lan can; hai ấn khắc trên hai vật khớp nhau từng nét.

**Shot 2 (7s · Cận cảnh):** Đầu ngón tay Lạc Thanh run khi lướt qua dòng chữ: lệnh phong linh mạch ký bằng ấn chưởng môn, ngày lập trận trùng ngày hạo kiếp bùng nổ.

**Shot 3 (21s · Cận mặt & thoại):**

**LẠC THANH:** "Ta đã giữ cuộn này mười năm. Ta nghĩ giữ im lặng là giữ được tiên môn."

**LỤC KHẢI:** "Còn bây giờ?"

**LẠC THANH:** "Bây giờ ta nghĩ im lặng chính là thứ đã giết hạo kiếp năm xưa."

### S04_B · Bậc thềm — Giữ nhịp linh lực cho Mộ Ly (≈35s)

**Bối cảnh & neo không gian:** Góc bậc thềm khuất gió, Lục Khải và Mộ Ly ngồi cạnh nhau trên bậc đá; Lạc Thanh đứng xa ở cửa điện, tay vẫn siết ống tay áo.

**Ánh sáng & màu sắc:** Ánh bạc rạng sáng, đốm sáng bạc trong lòng bàn tay Mộ Ly là nguồn sáng ấm duy nhất.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Lục Khải đặt hai ngón tay lên cổ tay Mộ Ly, dẫn linh lực ổn định nhịp thở cho nàng.

**Shot 2 (7s · Cận cảnh):** Mộ Ly xòe tay, đốm sáng bạc nàng đã giữ suốt trăm năm lặng lẽ xoay trong lòng bàn tay.

**Shot 3 (21s · Cận mặt & thoại):**

**MỘ LY:** "Đêm cấm trận bùng nổ, ta chỉ kịp giữ lại chút này. Không ai hỏi ta đã giữ vì cái gì."

**LỤC KHẢI:** "Bây giờ có người hỏi rồi."

**MỘ LY:** "Nếu ta nói ta giữ vì sinh linh hai giới, ngươi có tin không?"

### S04_C · Bậc thềm — Đối chiếu ấn cổ ngọc với mật lục (≈35s)

**Bối cảnh & neo không gian:** Lan can đá bậc thềm, cổ ngọc và cuộn mật lục mở ra cạnh nhau; Lục Khải cúi xuống đối chiếu, Lạc Thanh đứng đối diện bên kia lan can.

**Ánh sáng & màu sắc:** Ánh bạc rạng sáng hắt lên mặt đá, hai ấn phản quang cùng một sắc.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Lục Khải đặt cổ ngọc sát cạnh mật lục; ấn chưởng môn khắc trên ngọc chồng khít lên ấn đóng cuối cuộn giản.

**Shot 2 (7s · Trung cảnh):** Lạc Thanh quay mặt đi khi hai ấn trùng khít; Lục Khải ngẩng lên nhìn nàng.

**Shot 3 (21s · Cận mặt & thoại):**

**LỤC KHẢI:** "Ấn trên ngọc và ấn trong lục là một. Không ai làm giả được hai thứ này cùng lúc."

**LẠC THANH:** "Ta biết. Nên ta mới không dám mở nó ra."

**LỤC KHẢI:** "Giờ nó đã mở."

### S04_D · Bậc thềm — Trao mật lục cho Mộ Ly (≈35s)

**Bối cảnh & neo không gian:** Bậc thềm đá, Lục Khải đứng cạnh Mộ Ly, cuộn mật lục vừa được trao sang tay nàng; Lạc Thanh đứng cách một bước, ánh mắt dõi theo.

**Ánh sáng & màu sắc:** Ánh bạc rạng sáng; sắc đỏ thắm của Mộ Ly nổi lên trên nền trắng băng.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Lục Khải đặt cuộn mật lục vào tay Mộ Ly; nàng khựng lại vì chưa từng được ai trao thứ gì của tiên môn.

**Shot 2 (7s · Cận cảnh):** Mộ Ly mở cuộn giản; ngón tay dừng ở dòng ghi nhận nàng đã giữ lại nguyên khí cứu sinh linh hai giới.

**Shot 3 (21s · Cận mặt & thoại):**

**MỘ LY:** "Họ ghi tên ta ở đây... không phải để kết tội."

**LỤC KHẢI:** "Ta đã nói, ta tin lời nàng. Giờ chính lời tiên môn tự ghi nằm trong tay nàng."

**MỘ LY:** "Cầm cái này, ta nặng hơn cả đêm cấm trận."

### S05 · Bậc thềm lúc sương tan — Chuông Thiên Môn (≈35s)

**Bối cảnh & neo không gian:** Bậc thềm đá, biển sương đang tan, từ phía chân trời có ba tiếng chuông Thiên Môn.

**Ánh sáng & màu sắc:** Ánh bạc rạng sáng xuyên qua sương, đèn lồng tắt dần.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Sương tan, hiện ra khoảng trời rộng giữa hai giới; ba tiếng chuông Thiên Môn vang lên.

**Shot 2 (7s · Toàn cảnh):** Đoàn chấp pháp tiên môn áo trắng, mặt che mạng, bước lên bậc thềm theo hai hàng.

**Shot 3 (7s · Trung cảnh):** Lạc Thanh bước lên một bước, đứng giữa đoàn chấp pháp và hai người còn lại.

**Shot 4 (14s · Cận mặt & thoại):**

**LẠC THANH:** "Chấp pháp đến sớm hơn dự liệu. Chưởng môn đã biết đêm nay ngọc lộ."

**LỤC KHẢI:** "Vậy là có kẻ canh giữ bí mật này suốt trăm năm."

### S06 · Đài Phán Quyết — Chấp Pháp Trưởng Lão đòi giao người (≈35s)

**Bối cảnh & neo không gian:** Đoàn chấp pháp dẫn Lục Khải, Mộ Ly và Lạc Thanh từ bậc thềm lên Đài Phán Quyết (Lục Khải vẫn giữ cổ ngọc và kiếm); đài lát đá ở đầu bậc thềm, cờ tiên môn phấp phới, Chấp Pháp Trưởng Lão đứng giữa đài, sau lưng là đoàn chấp pháp.

**Ánh sáng & màu sắc:** Ánh sáng sớm vàng nhạt, bóng cờ phủ lên đá lát.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Đài Phán Quyết, Chấp Pháp Trưởng Lão đứng giữa đài, Lục Khải đứng phía đối diện.

**Shot 2 (7s · Cận cảnh):** Ngón tay Chấp Pháp Trưởng Lão chỉ vào cổ ngọc và Mộ Ly.

**Shot 3 (6s · Cận cảnh):** Ấn chưởng môn trên cổ ngọc phản lại ánh sáng sớm; Lục Khải siết chuôi cổ kiếm.

**Shot 4 (15s · Cận mặt & thoại):**

**CHẤP PHÁP TRƯỞNG LÃO:** "Phản đồ Lục Khải, giao yêu nữ ma giới và cổ ngọc. Tiên môn không nghe lời oan."

**LỤC KHẢI:** "Vậy ta hỏi ngược lại: trăm năm nay, ai đã từng nghe lời oan của ma giới?"

**[LỰA CHỌN 5: đối đáp với chấp pháp]**

* **5A** · Cùng Mộ Ly trình cổ ngọc và mật lục trước chấp pháp, giải oan trọn vẹn. → `S07_A` *(cần cờ ĐÃ KIỂM CHỨNG CỔ NGỌC: đi 1A, 2A hoặc 4A; và cờ MẬT LỤC ĐÃ LỘ: đi 1B, 2B hoặc 3A; locked: "Chưa đủ chứng cứ vật và lời")*
* **5B** · Đứng giữa hai giới, một mình làm chứng bằng danh dự của mình. → `S07_B`
* **5C** · Rút kiếm chém vào cấm trận để mở đường cho Mộ Ly. → `S07_C`

### S07_A · Ánh sáng đầu ngày trên Đài Phán Quyết — GIẢI OAN (≈35s)

**Bối cảnh & neo không gian:** Đài Phán Quyết ngập ánh sáng ban mai, đoàn chấp pháp lùi ra hai bên, cổ ngọc và mật lục đặt trên đài; ấn chưởng môn trên cổ ngọc nứt vỡ.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh bạc hòa sắc vàng nhạt trong trẻo, làm nổi bật dáng đứng kiên cường của Lục Khải và Mộ Ly dưới nắng sớm.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh sáng đầu ngày rọi xuống đài; sương đêm tan dần để lộ khoảng trời rộng mở giữa hai giới.

**Shot 2 (7s · Trung cảnh):** Cuộn mật lục đã lộ trước mắt hai người, Lạc Thanh không còn giấu được nữa: nàng bước lên đặt cuộn trước Chấp Pháp Trưởng Lão (đi 4B: Mộ Ly trao cuộn lại cho nàng trước); ông ngả người lùi một bước. Ấn chưởng môn vỡ.

**Shot 3 (7s · Cận cảnh):** Mộ Ly thả đốm sáng bạc trong lòng bàn tay vào cổ ngọc, vết nứt khép lại, linh mạch lặng xuống.

**Shot 4 (14s · Trung cảnh & thoại):**

**LỤC KHẢI:** "Ánh sáng hôm nay sẽ xóa đi lời vu oan kéo dài suốt trăm năm... và từ hôm nay, ta sẽ không để nàng phải đối mặt với giới vực này một mình."

**MỘ LY:** "Nếu công lý đã được gọi tên... thì lời oán hận này cũng có thể khép lại bên cạnh ngươi."

### S07_B · Nắng sớm trên Đài Phán Quyết — KIẾM TÂM (≈35s)

**Bối cảnh & neo không gian:** Đài Phán Quyết dưới nắng sớm; Lục Khải đứng giữa đài, đoàn chấp pháp vây thành vòng; ở cổng giới phía xa, Mộ Ly đang lùi về phía ma giới.

**Ánh sáng & màu sắc:** Ánh nắng sớm vàng nhạt, bóng Lục Khải đổ dài trên đá lát.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Đài Phán Quyết, Lục Khải đứng một mình trước vòng chấp pháp, ánh nắng sớm rọi xuống.

**Shot 2 (7s · Trung cảnh):** Lục Khải bước chắn ngang giữa chấp pháp và Mộ Ly, mở đường lui cho nàng; Mộ Ly lùi về cổng giới, ánh mắt chạm Lục Khải lần cuối trước khi sương khép lại.

**Shot 3 (6s · Cận cảnh):** Ánh mắt sâu thẳm, vững vàng và sáng tỏ của Lục Khải.

**Shot 4 (15s · Trung cảnh & thoại):**

**LỤC KHẢI:** "Thanh kiếm của ta không chém kẻ vô tội... và lời hứa che chở của ta dành cho nàng cũng chưa từng đổi."

**LẠC THANH:** "Tiên môn năm xưa... đã nợ một lời thừa nhận."

### S07_C · Cấm trận nổ — BAD ENDING (≈35s)

**Bối cảnh & neo không gian:** Đài Phán Quyết, luồng linh mạch bị phong ấn tràn ra qua vết nứt cấm trận, sương hóa đỏ; chấp pháp lùi và hô lệnh.

**Ánh sáng & màu sắc:** Ánh đỏ gắt từ linh mạch át ánh bình minh.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Mũi kiếm của Lục Khải chém vào ấn chưởng môn; cấm trận nổ, linh mạch tràn lên bậc thềm.

**Shot 2 (7s · Trung cảnh):** Mộ Ly dang tay thả đốm sáng bạc để giữ nguyên khí, quá muộn so với dòng linh khí.

**Shot 3 (6s · Cận cảnh):** Chấp Pháp Trưởng Lão chỉ tay vào Mộ Ly: "Ma giới phá trận!"

**Shot 4 (15s · Trung cảnh & thoại):**

**MỘ LY:** "Ngươi cứu ta... mà trao cho họ đúng lý do họ cần."

**LỤC KHẢI:** "Ta chém được cấm trận, nhưng không chém được lời họ đã kể suốt trăm năm."

### CÁC KẾT CỤC

#### END_GIAI_OAN_MA_GIOI · ENDING 1 – Giải Oan Ma Giới *(True)*

*Cách đạt:* `S06` → chọn 5A, cần cờ ĐÃ KIỂM CHỨNG CỔ NGỌC (đi 1A, 2A hoặc 4A) và cờ MẬT LỤC ĐÃ LỘ (đi 1B, 2B hoặc 3A) → `S07_A`. *Gợi ý chơi lại:* từ `S03_A`/`S03_B`, nhặt lá cờ còn thiếu (3A hoặc 4A).

**Lời dẫn (VO / Dòng kết):** "Khi sự thật về cấm trận được phơi bày dưới bình minh, nỗi oan khuất của ma giới được rửa sạch, còn sự rung động giữa hai bờ ranh giới cũng vừa kịp chớm nở."

#### END_KIEM_TAM_THIEN_HA · ENDING 2 – Kiếm Tâm Thiên Hạ *(Bittersweet)*

*Cách đạt:* `S06` → chọn 5B (mở với mọi tổ hợp cờ) → `S07_B`. *Gợi ý chơi lại:* nhặt đủ hai cờ rồi chọn 5A.

**Lời dẫn (VO / Dòng kết):** "Đứng giữa tiên giới và ma giới, người tu tiên ấy đã chọn sự thật làm ranh giới cao nhất của đạo kiếm, giữ trọn một niềm thương thầm lặng dưới nắng sớm."

#### END_KIEM_PHA_CAM_TRAN · ENDING 3 – Kiếm Phá Cấm Trận *(Bad)*

*Cách đạt:* `S06` → chọn 5C (mở với mọi tổ hợp cờ) → `S07_C`. *Gợi ý chơi lại:* từ `S06`, chọn 5B (hoặc 5A nếu đã đủ hai cờ).

**Lời dẫn (VO / Dòng kết):** "Có những xiềng xích phải gỡ bằng sự thật; chém bằng kiếm chỉ khiến lời vu oan vang to hơn."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**

* Thêm 2 cờ: `da_kiem_chung` (1A, 2A, 4A) và `mat_luc_lo` (1B, 2B, 3A), đọc ở 5A (cần cả hai). 1A/1B rẽ sang `S02_A`/`S02_B` khác nhau (kiểm chứng cổ ngọc / đối chất), 2A/2B rẽ sang `S03_A`/`S03_B` khác nhau (soi ấn / mở mật lục).
* Thêm `C3`/`C4`; mỗi lựa chọn 3A/3B/4A/4B có cảnh hệ quả riêng `S04_A`–`S04_D` (Lạc Thanh nói nốt / Mộ Ly kể đốm sáng / đối chiếu ấn / Mộ Ly cầm mật lục), rồi cùng về `S05` (chuông Thiên Môn). Thêm `S05` và `S06` (Đài Phán Quyết, bối cảnh C); đường chơi 7 cảnh thay vì 4. Chấp Pháp Trưởng Lão là vai phụ không tên. Mã cảnh kết là `S07_A/B/C`.
* Đạo cụ nay đặt trước khi dùng: ngọc giản mật lục (tay áo Lạc Thanh ở `S01`), ấn chưởng môn trên cổ ngọc (`S02_A`, `S03_A`), tia nguyên khí của Mộ Ly là đốm sáng bạc (`S02_B`, `S07_A`); "người đứng đầu tiên môn" xuất hiện qua ấn và lệnh chấp pháp.
* Tách khung hình 3 nhân vật có tên: `S01` toàn cảnh xa chỉ còn bóng, các shot khác tối đa 2 nhân vật có tên.
* Thêm `END_KIEM_PHA_CAM_TRAN` (Bad, 5C). `END_GIAI_OAN_MA_GIOI` nay là True và cần cả hai cờ; `END_KIEM_TAM_THIEN_HA` là Bittersweet. Thoại kết của hai kết gốc được chép nguyên; câu "Tiên môn năm xưa… đã nợ một lời thừa nhận" của Lạc Thanh đúng với mọi đường vì là lời cô nói tại đài.
* Bỏ "Prompt AI"; hai kết gốc giữ cảnh riêng (`S07_A`, `S07_B`).

**Thời lượng ước tính theo đường:** mọi đường đều 7 cảnh (S01 35 + S02 35 + S03 40 + S04 35 + S05 35 + S06 35 + S07 35) ≈ 250s; ngắn nhất ≈ 250s, trung vị ≈ 250s, dài nhất ≈ 250s (≥180s, ≤480s). Tổng sản xuất: 14 cảnh + 3 kết = 17.

**Điểm lệch:** chỉ một lựa chọn cuối (5A) đọc cờ, 5B/5C mở với mọi tổ hợp; tổ hợp "không có cờ" không thể đạt `S06`.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 / LỰA CHỌN 4 — chỉ khác nhau ở cờ nhặt thêm, cùng dẫn về `S05`.

**Sửa logic (vòng kiểm tra):**

* Thẻ tập: sửa bối cảnh C `(S06, S06)` → `(S06, S07)`, bối cảnh B gồm `S04`; làm rõ cờ `mat_luc_lo` đặt bằng ba cách khác nhau (1B thoáng thấy, 2B buộc mở, 3A nàng tự nói).
* `S02_A`: đốm sáng bạc của Mộ Ly xuất hiện lần đầu (trước đây đường 1A không bao giờ thấy, `S07_A` lại dùng nó).
* `S01`: ngọc giản gọi là "mật lục", để lựa chọn 2B và 5A không dùng từ chưa từng xuất hiện.
* `S03_B`: Lục Khải mang cổ ngọc theo (4A cần nó); Lạc Thanh đặt mật lục vào tay Lục Khải (4B/4A cần anh cầm).
* `S06`: thêm câu nối bậc thềm → Đài Phán Quyết (ai đưa ai, ai giữ cổ ngọc).
* `S07_A`: Lạc Thanh đặt mật lục có lý do trên mọi đường cờ (nó đã lộ; đi 1B-2A-3B nàng chưa tự mở); đi 4B Mộ Ly đang giữ cuộn nên trao lại.
* `S07_B`: Lục Khải chắn đường để Mộ Ly lui về cổng giới (trước đây Mộ Ly tự biến mất khỏi vòng chấp pháp).
* `END_KIEM_PHA_CAM_TRAN`: gợi ý chơi lại không còn gợi 5A khi 5A đang khóa.
* Đã rà mọi tổ hợp cờ ở `S06`: 1A-2A-3B và 1B-2B-4B chỉ mở 5B, 5C (đủ 2 lựa chọn); các tổ hợp còn lại mở cả 3. Chưa sửa: LỰA CHỌN 3/4 vẫn chỉ khác ở cờ; 5C chém "ấn chưởng môn" ở bậc thềm/đài chưa nói rõ ấn nằm ở đâu.

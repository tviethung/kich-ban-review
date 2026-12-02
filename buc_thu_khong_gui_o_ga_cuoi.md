# KỊCH BẢN PHÂN NHÁNH — BỨC THƯ KHÔNG GỬI Ở GA CUỐI

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Bức Thư Không Gửi Ở Ga Cuối (Tình c.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Tiêu đề bản gốc: Bức Thư Không Gửi Ở Ga Cuối (Tình cảm châu Âu – Tái ngộ & lời hứa dang dở – Twist lý do rời đi – Happy Ending vs Bad Ending)

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · thành phố cảng châu Âu, tên nhân vật Pháp (Claire, Mathieu) |
| Thể loại · cơ chế | Tình cảm châu Âu – Tái ngộ & lời hứa dang dở – Twist lý do rời đi – Happy Ending vs Bad Ending · Claire và Mathieu gặp lại sau bốn năm; chọn đối mặt hay giữ khoảng cách, tin hay rời đi |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng triển lãm nhỏ bên sông (S01, S02 — chiều muộn mưa nhẹ) · B: Hành lang kính nhìn ra sông lúc chạng vạng (S03) · C: Bến sông / lan can đá (S04 — nắng sớm cho Happy, chiều mưa cho Bad) |
| Nhân vật | `claire` Claire (áo khoác dạ dài xám tro/kem nhạt, khăn len mỏng) · `mathieu` Mathieu (họa sĩ, sơ mi tối màu xắn tay, áo len/vest trầm, tay vương vệt màu vẽ) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_MOI_TINH_DUOC_VIET_TIEP` (Happy, chọn 3A) · `END_LO_HEN_MOT_DOI` (Bad, chọn 3B) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Claire đứng trước bức tranh dang dở, Mathieu bước vào sau bốn năm im lặng"] --> C1{"LỰA CHỌN 1: rẽ nhánh sang S02"}
    C1 -->|"1A · Đối mặt, đòi lời giải thích"| S02_A["S02_A · A: Claire đối diện Mathieu cạnh giá vẽ, Mathieu kể biến cố bốn năm trước"]
    C1 -->|"1B · Lùi nửa bước, giữ khoảng cách phòng vệ"| S02_B["S02_B · A: Khoảng cách xa hơn, Mathieu đứng yên, thoại dè dặt"]
    S02_A --> C2{"LỰA CHỌN 2: rẽ nhánh sang S03"}
    S02_B --> C2
    C2 -->|"2A · Hỏi tiếp lý do Mathieu im lặng bốn năm"| S03_A["S03_A · B: Hành lang kính chạng vạng, Mathieu hé lộ sự thật, gần gũi hơn"]
    C2 -->|"2B · Cúi mặt im lặng, khép kín nỗi đau"| S03_B["S03_B · B: Hành lang kính chạng vạng, khoảng cách vẫn căng cứng, tiếc nuối"]
    S03_A --> C3{"LỰA CHỌN 3: rẽ nhánh sang S04"}
    S03_B --> C3
    C3 -->|"3A · Chọn ở lại và tin yêu, nắm tay Mathieu"| S04_HAPPY["S04_HAPPY · C: Bến sông nắng sớm, hai người đứng cạnh nhau"]
    C3 -->|"3B · Chọn rời đi trong tiếc nuối"| S04_BAD["S04_BAD · C: Bến sông chiều mưa, Claire khuất dần, Mathieu đứng lặng"]
    S04_HAPPY --> E_H(["ENDING 1 · Mối Tình Được Viết Tiếp"])
    S04_BAD --> E_B(["ENDING 2 · Lỡ Hẹn Một Đời"])
```

### Mở đầu / Tóm tắt

Bốn năm trước, Claire biến mất khỏi thành phố cảng châu Âu ngay trước đêm hẹn cuối cùng với Mathieu — người họa sĩ trẻ từng hứa sẽ cùng cô đi qua mọi mùa đổi thay. Hôm nay, trong căn phòng triển lãm nhỏ ven bờ sông, Claire tình cờ đứng trước bức tranh dang dở mang tên cô, đúng lúc Mathieu bước vào sau nhiều năm im lặng.

**Twist cốt lõi:** Mathieu không hề bỏ rơi Claire vì một cuộc hôn nhân môn đăng hộ đối như lời đồn — chính cha của Claire đã dùng áp lực công việc và khoản nợ gia đình để ép Mathieu rời đi, còn Mathieu suốt bốn năm qua vẫn giữ nguyên bức tranh và những lá thư chưa gửi, chờ đúng ngày Claire đủ tự do để tự chọn con đường của mình.

### Tuyến nhân vật

* **Claire:** Áo khoác dạ dáng dài màu xám tro/kem nhạt, khăn len mỏng quàng hờ, ánh mắt vừa chạnh lòng vừa cố giữ lớp vỏ bình thản; khi xúc động ánh nhìn trở nên mềm mại và dễ vỡ.
* **Mathieu:** Áo sơ mi tối màu xắn tay áo gọn gàng khoác áo len/vest trầm, dáng vẻ điềm tĩnh, đôi tay vương chút vệt màu vẽ, ánh mắt sâu lắng và chất chứa nỗi niềm chưa nguôi.

### S01 · Phòng triển lãm nhỏ bên sông — Chiều muộn mưa nhẹ (25s)

**Bối cảnh & neo không gian:** Phòng triển lãm có tường gạch sáng/vữa trắng cũ, khung cửa sổ kính cao nhìn ra mặt sông mưa lất phất, giá vẽ đặt bức tranh dang dở ở trung tâm và băng ghế gỗ dài gần cửa ra vào phía sau.

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa xám xanh dịu bên ngoài hòa với đèn rọi vàng ấm chiếu lên giá vẽ; tông kem nhạt – xám mưa – vàng đèn tạo không khí hoài niệm, lắng đọng.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng triển lãm yên tĩnh giữa chiều mưa; Claire đứng trước bức tranh dang dở, Mathieu bước qua khung cửa sau lưng cô.

**Shot 2 (7s · Trung cảnh):** Mathieu khựng lại khi nhận ra Claire; cô quay đầu lại, khoảng lặng kéo dài giữa tiếng mưa gõ nhẹ lên kính.

**Shot 3 (6s · Cận cảnh):** Nét cọ còn dở trên bức tranh và chiếc phong bì thư chưa dán tem đặt trên bệ gần giá vẽ.

**Shot 4 (6s · Cận mặt & thoại):**

**CLAIRE:** "Bốn năm... anh quay lại đây chỉ để trưng bày những điều đã cũ sao, Mathieu?"

**MATHIEU:** "Tôi chưa bao giờ dỡ bức tranh này xuống. Chỉ là chưa có ai đủ kiên nhẫn để nghe phần còn lại."

**[LỰA CHỌN 1: luồng rẽ nhánh sang S02]**

* **1A** · Nhánh Đối Mặt Thẳng Thắn: Claire bước lại gần giá vẽ, giữ ánh mắt nhìn thẳng vào Mathieu để đòi một lời giải thích rõ ràng.
  * Trạng thái & cách ghép clip: Claire không trốn tránh cuộc gặp, sẵn sàng nghe sự thật dù có thể làm đau lòng.
  * Cảnh tiếp theo (S02_A): Vẫn trong phòng triển lãm, Claire đứng đối diện Mathieu cạnh giá vẽ, giọng nói sắc nhưng không khép kín hoàn toàn; Mathieu hạ giọng kể về biến cố bốn năm trước.
* **1B** · Nhánh Giữ Khoảng Cách Phòng Vệ: Claire lùi lại nửa bước về phía băng ghế gỗ, cố tỏ ra dửng dưng như người xa lạ.
  * Trạng thái & cách ghép clip: Claire dùng sự lạnh nhạt để che giấu vết thương cũ.
  * Cảnh tiếp theo (S02_B): Vẫn trong phòng triển lãm, khoảng cách giữa hai người xa hơn; Mathieu đứng yên nhìn cô, lời thoại mang sắc thái chùng xuống và dè dặt hơn.

### S02 · Trước bức tranh dang dở — Vẫn trong phòng triển lãm (25s)

**Bối cảnh & neo không gian:** Giữ nguyên giá vẽ bức tranh, bệ đặt phong bì thư, khung cửa sổ sông mưa và băng ghế gỗ phía sau.

**Ánh sáng & màu sắc:** Đèn rọi vàng ấm chiếu rõ gương mặt hai nhân vật khi chiều sụp tối nhanh hơn ngoài ô kính.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Mathieu cầm chiếc phong bì chưa gửi đặt lên bệ cạnh giá vẽ, ánh mắt nhìn Claire đầy day dứt.

**Shot 2 (6s · Cận cảnh):** Gương mặt Claire thoáng dao động khi nhận ra nét chữ quen thuộc của chính mình trên phong bì thư năm xưa.

**Shot 3 (6s · Trung cảnh):** Mathieu không bước tới ép buộc, đứng yên chờ đợi phản ứng của Claire.

**Shot 4 (6s · Cận mặt & thoại):**

**MATHIEU:** "Đêm đó tôi đã chờ ở ga tàu đến khi chuyến cuối rời đi. Người không xuất hiện là em, Claire."

**CLAIRE:** "Vì cha tôi nói rằng nếu tôi bước lên chuyến tàu đó, gia đình tôi sẽ sụp đổ ngay sáng hôm sau..."

**[LỰA CHỌN 2: luồng rẽ nhánh sang S03]**

* **2A** · Nhánh Tháo Gỡ Hiểu Lầm: Claire hỏi tiếp về lý do Mathieu im lặng suốt bốn năm qua, mở đường cho sự thấu hiểu.
  * Trạng thái & cách ghép clip: Nút thắt hiểu lầm bắt đầu được mở ra bằng sự chân thành.
  * Cảnh tiếp theo (S03_A): Hành lang/ban công kính nhìn ra sông lúc chạng vạng; Mathieu hé lộ toàn bộ sự thật về việc anh bảo vệ gia đình cô từ xa, không khí chuyển sang xúc động và gần gũi hơn.
* **2B** · Nhánh Khép Kín Nỗi Đau: Claire cúi mặt im lặng, cảm thấy quá khứ đã quá muộn để sửa chữa.
  * Trạng thái & cách ghép clip: Nỗi đau cũ khiến Claire chùn bước, e ngại tin thêm một lần nữa.
  * Cảnh tiếp theo (S03_B): Hành lang/ban công kính nhìn ra sông lúc chạng vạng; dù Mathieu giải thích lý do, khoảng cách giữa hai người vẫn căng cứng và nặng trĩu sự tiếc nuối.

### S03 · TWIST SỰ THẬT BỐN NĂM TRƯỚC — Hành lang kính nhìn ra sông lúc chạng vạng (25s)

**Bối cảnh & neo không gian:** Hành lang kính dọc theo bờ sông khi đèn ven bờ bật sáng dịu, khung cửa mở ra phòng triển lãm phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm từ hành lang hòa với sắc xanh tím chạng vạng trên mặt sông, đẩy cảm xúc lên đỉnh điểm.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Mathieu bước ra hành lang cùng Claire, đưa ra biên bản/thư xác nhận cho thấy năm xưa chính anh đã âm thầm gánh phần ràng buộc để giữ cho gia đình cô bình yên.

**Shot 2 (7s · Cận cảnh):** Ánh mắt Claire ngỡ ngàng khi nhận ra người cô từng trách móc hóa ra chưa từng quay lưng với lời hứa.

**Shot 3 (6s · Cận mặt & thoại):**

**MATHIEU:** "Tôi rời đi không phải vì hết yêu. Tôi rời đi để em có thể đứng vững mà không mang theo mặc cảm nợ nần."

**CLAIRE:** "Vậy còn bức tranh này... tại sao anh vẫn giữ nó đến hôm nay?"

**Shot 4 (6s · Lia máy ngang):** Mathieu dừng lại bên lan can kính, ánh nhìn hướng về Claire chờ đợi quyết định cuối cùng.

**[LỰA CHỌN 3: luồng rẽ nhánh sang S04 (Happy Ending vs Bad Ending)]**

* **3A** · Nhánh Chọn Ở Lại & Tin Yêu (Dẫn tới HAPPY ENDING): Claire bước tới nắm lấy tay Mathieu, thừa nhận mình vẫn chưa từng ngừng yêu anh.
  * Trạng thái & cách ghép clip: Chấp nhận quá khứ, buông bỏ tự trọng cứng nhắc để chọn hạnh phúc ở hiện tại.
  * Cảnh tiếp theo (S04_HAPPY): Bến sông ngập ánh nắng sớm trong trẻo; Claire và Mathieu đứng cạnh nhau bên lan can, ánh mắt rạng rỡ và ấm áp, khép lại bằng nụ cười viên mãn.
* **3B** · Nhánh Chọn Rời Đi Trong Tiếc Nuối (Dẫn tới BAD ENDING): Claire mỉm cười buồn, lùi lại một bước và nói lời tạm biệt lần thứ hai vì tin rằng hai người đã lỡ mất thời điểm đẹp nhất.
  * Trạng thái & cách ghép clip: Sự tiếc nuối và khoảng cách thời gian chiến thắng tất cả, để lại dư âm day dứt.
  * Cảnh tiếp theo (S04_BAD): Bến sông chiều tà xám lạnh khi mưa rơi trở lại; Claire bước khuất dần dọc lối đi, còn Mathieu đứng lặng một mình bên khung cửa kính tối dần.

### S04 · Hai ngã rẽ kết thúc (25s mỗi nhánh)

**Nhánh S04_HAPPY · Nắng sớm trên bến sông — HAPPY ENDING**

**Bối cảnh & neo không gian:** Lan can đá bên bờ sông trong ánh nắng ban mai vàng nhạt, mặt nước lấp lánh nhẹ, chiếc phong bì thư và cây cọ đặt gọn trên bàn nhỏ.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt ấm áp, rạng rỡ, xóa tan mọi u ám của bốn năm xa cách.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Nắng mai rọi xuống bến sông; Claire và Mathieu cùng đứng bên lan can.

**Shot 2 (6s · Trung cảnh):** Mathieu nắm nhẹ tay Claire, cả hai mỉm cười nhẹ nhõm.

**Shot 3 (6s · Cận cảnh):** Ánh mắt rạng rỡ, ấm áp của Claire nhìn Mathieu.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong nắng sớm viên mãn.

**Nhánh S04_BAD · Chiều mưa trên bến sông — BAD ENDING**

**Bối cảnh & neo không gian:** Lan can đá bên bờ sông khi mưa chiều đổ nhẹ trở lại, mặt nước xám lạnh, khung cửa kính phía sau hắt ánh đèn nhạt.

**Ánh sáng & màu sắc:** Ánh chiều mưa xanh xám lạnh lẽo, trầm buồn, đẩy cảm giác mất mát lên cao trào.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Mưa chiều rơi trên bến sông; Claire bước đi xa dần dọc lối đi vắng, Mathieu đứng lặng một mình.

**Shot 2 (6s · Trung cảnh):** Mathieu nhìn theo bóng Claire khuất dần qua màn mưa.

**Shot 3 (6s · Cận cảnh):** Ánh mắt buồn bã, bất lực của Mathieu khép lại cảnh phim.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong màn mưa chiều lặng lẽ.

### CÁC KẾT CỤC

#### END_MOI_TINH_DUOC_VIET_TIEP · ENDING 1 – Mối Tình Được Viết Tiếp *(HAPPY)*

*Điều kiện:* chọn 3A → `S04_HAPPY`.

Ending: HAPPY ENDING — END_MOI_TINH_DUOC_VIET_TIEP (Hiểu lầm tan biến, Claire và Mathieu chọn ở lại bên nhau để hoàn tất bức tranh dang dở và bắt đầu lại từ đầu).

**Thoại kết:** Claire: "Bức tranh này chưa hoàn thành... vì nó đang chờ chúng ta vẽ tiếp phần còn lại." — Mathieu: "Lần này, anh sẽ không để em phải đứng một mình ở ga cuối nữa."

**Lời dẫn (VO / Dòng kết):** "Bốn năm có thể làm nhòa đi nhiều thứ, nhưng không thể xóa được người đã đứng chờ ở nơi cũ."

#### END_LO_HEN_MOT_DOI · ENDING 2 – Lỡ Hẹn Một Đời *(BAD)*

*Điều kiện:* chọn 3B → `S04_BAD`.

Ending: BAD ENDING — END_LO_HEN_MOT_DOI (Dù sự thật được hé mở, khoảng cách bốn năm và sự chần chừ khiến cả hai một lần nữa lỡ mất nhau mãi mãi).

**Thoại kết:** Claire: "Có những sự thật đến muộn... chỉ đủ để khiến ta biết mình đã đánh mất điều gì." — Mathieu: "Anh vẫn giữ bức tranh... nhưng người trong tranh đã đi xa khỏi tầm với rồi."

**Lời dẫn (VO / Dòng kết):** "Không phải mọi cuộc tái ngộ đều được viết tiếp; đôi khi, gặp lại chỉ để khép lại một lời hẹn không bao giờ thành."

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)

* **Lựa chọn 1 và 2 không đổi kết:** 1A/1B chỉ đổi mô tả `S02_A`/`S02_B`, 2A/2B chỉ đổi `S03_A`/`S03_B`; thoại và shot của `S02`, `S03` dùng chung. Kết chỉ phụ thuộc lựa chọn 3. Bản gốc không có cờ.
* **Bản gốc không ghi câu hỏi cho từng lựa chọn:** tiêu đề `[LỰA CHỌN n: luồng rẽ nhánh sang …]` lấy từ dòng "Lựa chọn & luồng rẽ nhánh sang …" của bản gốc.
* **Tên kết cục:** bản gốc chỉ ghi ID (`END_MOI_TINH_DUOC_VIET_TIEP`, `END_LO_HEN_MOT_DOI`), nên tên hiển thị "Mối Tình Được Viết Tiếp" / "Lỡ Hẹn Một Đời" là phục hồi dấu từ ID. Dòng lặp lại "HAPPY/BAD ENDING — END_…" ở cuối mỗi nhánh được gộp vào tiêu đề kết cục.
* **Thời lượng:** mọi đường đều 4 cảnh × 25s = 100s (dưới gợi ý đường ngắn nhất ≥ 180s). Chưa có điểm chơi lại cho hai kết cục (bản gốc chưa ghi).
* **Chi tiết chưa khớp/chưa trả:** twist nói Mathieu giữ "những lá thư chưa gửi", nhưng trên hình chỉ có một phong bì mà Claire nhận ra "nét chữ của chính mình"; nội dung bức thư (tên truyện) không được đọc; "biên bản/thư xác nhận" ở `S03` chưa nói rõ nội dung; lời đồn "hôn nhân môn đăng hộ đối" chỉ có trong twist, không có trên cảnh.
* **Thoại/ngữ khí theo nhánh chưa thể hiện:** `S02_B` ghi "lời thoại dè dặt hơn" nhưng thoại `S02` ghi sẵn một bản duy nhất; 2B/`S03_B` "khoảng cách căng cứng" vẫn cho phép chọn 3A (Happy).
* **Prompt AI:** mục "Prompt AI (Anchor + S01–S04 Happy/Bad)" của bản gốc không đưa vào trang Mức 1 (Mức 1 không chứa prompt ảnh/video); còn nguyên trong file .txt gốc.

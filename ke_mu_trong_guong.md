# KỊCH BẢN PHÂN NHÁNH — KẺ MÙ TRONG GƯƠNG

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Kẻ Mù Trong Gương (Bản cập nhật tạo.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · bối cảnh châu Âu, tên nhân vật Pháp (Camille, Henri) |
| Thể loại · cơ chế | Tâm lý giật gân châu Âu · Twist tự nhận diện ở cuối · 2 lựa chọn/cảnh · Camille tìm lại ký ức rời rạc trong biệt thự cổ bên vách đá sương mù, rồi nhận ra chính nhân cách thứ hai của mình đã sắp đặt mọi manh mối |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Phòng khách biệt thự lúc nửa đêm (bàn gỗ, sổ tay, hộp nhỏ, khung cửa kính mưa) · B: Hành lang kính nhìn ra vườn mưa (rạng sáng, mặt kính phản chiếu; dùng cho S03 và S04) |
| Nhân vật | `camille_a` Camille — Nhân cách A (dịu dàng / hay quên; cardigan xám nhạt, tóc rủ) · `camille_b` Camille — Nhân cách B (lạnh lùng / sắc bén; ghi-lê đen, tóc gạt sau tai) · `henri` Henri (trầm mặc; sơ mi đen, ghi-lê đen) |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_TU_NHAN_DIEN_TRON_VEN` (chọn 3A) · `END_GUONG_CHIEU_HAI_MAT` (chọn 3B) · bản gốc chưa ghi loại; ghi chú `(KB 51)` ở cả hai kết |

**Mở đầu / Tóm tắt:** Tại một biệt thự cổ bên vách đá sương mù châu Âu, Camille — cô gái trẻ luôn tin mình là người nhút nhát, hay quên và dễ bị chi phối — cố tìm lại những mảnh ký ức rời rạc sau biến cố, dưới sự theo sát của Henri, người đàn ông trầm mặc tuyên bố đang giúp cô xâu chuỗi mọi chuyện. Càng lần theo ghi chú, chiếc chìa khóa và dấu vết trong căn nhà, Camille càng nhận ra những manh mối kỳ lạ nhưng hoàn toàn không ngờ kẻ đứng sau lại chính là mình.

**Twist cốt lõi:** Không có kẻ thứ ba bí ẩn nào thao túng căn biệt thự — chính Camille sở hữu nhân cách thứ hai lạnh lùng, sắc bén và đầy toan tính đã âm thầm sắp đặt toàn bộ manh mối, khóa chặt các cánh cửa và tự tạo ra lớp vỏ "yếu đuối, hay quên" để bảo vệ sự thật cốt lõi; mãi đến cuối cùng, khi đối diện mặt kính rạng sáng và những nét chữ trùng khớp, cả Camille lẫn Henri mới bàng hoàng nhận ra người cầm trịch thực sự bấy lâu nay chính là cô.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Phòng khách nửa đêm: nét chữ lạ trong sổ tay · Henri nói cửa vẫn khóa"] --> C1{"LỰA CHỌN 1: Truy dấu hay hỏi Henri?"}
    C1 -->|"1A · Truy tìm dấu vết trên bàn gỗ"| S2A["S02_A · A: Camille cầm hộp nhỏ xem xét · Henri đứng sát phía sau dò xét"]
    C1 -->|"1B · Hỏi thẳng Henri về những khoảng trống ký ức"| S2B["S02_B · A: Camille đối mặt Henri · lời giải thích làm cô bối rối hơn"]
    S2A --> S2
    S2B --> S2
    S2["S02 · A · Chìa khóa trong hộp mở ngăn kéo · nét chữ giống hệt Camille"] --> C2{"LỰA CHỌN 2: Đi tiếp hay đối chiếu?"}
    C2 -->|"2A · Cầm mẩu giấy ra hành lang tự tìm lời giải"| S3A["S03_A · B: hành lang kính rạng sáng · Camille đối diện bằng chứng cuối"]
    C2 -->|"2B · Dừng lại đối chiếu nét chữ và ký ức với Henri"| S3B["S03_B · B: hành lang kính rạng sáng · Henri chỉ ra điểm mấu chốt"]
    S3A --> S3
    S3B --> S3
    S3["S03 · B · TWIST: gương phản chiếu Nhân cách A sang B · Camille là người sắp đặt"] --> C3{"LỰA CHỌN 3: Đối diện hai nhân cách?"}
    C3 -->|"3A · Chấp nhận và hòa nhập hai nhân cách"| S4A["S04_A · B: mưa tạnh · Camille đứng vững, Nhân cách B lắng dịu"]
    C3 -->|"3B · Hoang mang giữ khoảng cách"| S4B["S04_B · B: mưa tạnh · Camille trầm tư, giằng xé giữa A và B"]
    S4A --> E1(["ENDING 1 · Tự Nhận Diện Trọn Vẹn"])
    S4B --> E2(["ENDING 2 · Gương Chiếu Hai Mặt"])
```

### Tuyến nhân vật

* **Camille — Nhân cách A (Dịu dàng / Hay quên):** Áo sơ mi trắng cổ cao cài kín, khoác áo cardigan/blazer dạ sáng/xám nhạt cài hờ, chân váy xếp ly tối màu; tóc buông lơi tự nhiên có lọn tóc rủ nhẹ trước trán/má, ánh mắt hơi chùng, vai hơi thu lại, giọng nói nhẹ và dè dặt.

* **Camille — Nhân cách B (Lạnh lùng / Sắc bén):** Giữ nền sơ mi trắng cổ cao và chân váy tối màu để nối liền mạch cơ thể, nhưng cởi lớp áo ngoài sáng màu hoặc chuyển sang áo khoác/ghi-lê dạ đen ôm dáng cài gọn; gạt lọn tóc che mặt ra sau tai để lộ rõ đường nét gương mặt, ánh mắt sắc lạnh, ít chớp mắt, dáng đứng thẳng và dứt khoát.

* **Henri:** Áo sơ mi đen cài kín cúc khoác áo ghi-lê/vest dạ đen cổ điển, phong thái trầm tĩnh, dè chừng, luôn cố giữ mọi thứ trong tầm kiểm soát nhưng dần lúng túng khi nhận ra mình không hề nắm thế chủ động.

---

### S01 · Phòng khách biệt thự lúc nửa đêm — Những manh mối lạ và khoảng trống ký ức (25s)

**Bối cảnh & neo không gian:** Phòng khách biệt thự châu Âu có khung cửa kính cao nhìn ra màn sương mưa đêm, bàn gỗ đặt cuốn sổ tay, chiếc hộp nhỏ và ly nước, ghế bành tối màu và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn bàn vàng trầm hòa sắc mưa đêm xanh xám ngoài kính; tông đen dạ – xanh mưa – vàng hổ phách tạo không khí tâm lý ngột ngạt, bí ẩn.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Đêm mưa ngoài khung cửa kính; Camille (Nhân cách A — áo khoác xám nhạt, tóc rủ nhẹ) ngồi bên ghế bành lật cuốn sổ, Henri đứng gần bàn gỗ quan sát cô.

**Shot 2 (7s · Trung cảnh):** Camille (Nhân cách A) khựng lại khi thấy một trang ghi chú viết bằng nét chữ sắc gọn mà cô không nhớ mình từng viết, vẻ mặt bối rối xen lẫn hoài nghi.

**Shot 3 (6s · Cận cảnh):** Trang sổ ghi chú và chiếc hộp nhỏ trên bàn gỗ — nơi có những dấu vết khớp với từng bước đi trong đêm của hai người.

**Shot 4 (6s · Cận mặt & thoại):**

**Camille (Nhân cách A, giọng hoang mang):** "Em không nhớ mình đã viết dòng này... có ai khác đã vào phòng này lúc nãy sao?"

**Henri:** "Ngoài em và tôi, cửa chính vẫn khóa từ đầu buổi tối."

**[LỰA CHỌN 1 — rẽ nhánh sang S02]**

* **1A** · Nhánh Truy Tìm Dấu Vết Trên Bàn Gỗ: Camille (Nhân cách A) bước lại bàn gỗ, kiểm tra kỹ từng món đồ để tìm xem ai đã sắp xếp chúng. → `S02_A`

* **1B** · Nhánh Hỏi Thẳng Henri Về Những Khoảng Trống: Camille (Nhân cách A) quay sang nhìn Henri, hỏi lý do những ký ức của cô luôn bị ngắt quãng đúng lúc quan trọng. → `S02_B`

### S02_A · Biến thể S02 theo 1A — Nhánh Truy Tìm Dấu Vết Trên Bàn Gỗ

**Trạng thái & cách ghép clip:** Giữ tạo hình Camille (Nhân cách A) nhưng ở các cú cắt chi tiết tay cầm đồ vật, giữ nhịp tay chắc chắn để gieo mầm cho nhân cách ẩn mà chưa lộ mặt.

**Cảnh tiếp theo (S02_A):** Vẫn tại phòng khách, Camille (Nhân cách A) cầm chiếc hộp nhỏ lên xem xét; Henri đứng sát phía sau với ánh mắt dò xét khi nhận ra chi tiết lạ.

### S02_B · Biến thể S02 theo 1B — Nhánh Hỏi Thẳng Henri Về Những Khoảng Trống

**Trạng thái & cách ghép clip:** Giữ nguyên vẻ dè dặt, dễ dao động của Camille (Nhân cách A), hướng toàn bộ sự nghi ngờ ra bên ngoài.

**Cảnh tiếp theo (S02_B):** Vẫn tại phòng khách, Camille (Nhân cách A) đối mặt trực diện với Henri; lời giải thích của anh khiến sự bối rối của cô tăng thêm một bậc.

### S02 · Bên bàn gỗ giữa đêm mưa — Khi mọi manh mối đều trỏ về một hướng (25s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn gỗ đặt cuốn sổ tay, chiếc hộp nhỏ và ly nước, ghế bành tối màu, khung cửa kính mưa đêm và cửa hành lang phía sau.

**Ánh sáng & màu sắc:** Ánh đèn vàng ấm rọi rõ sự căng thẳng trên gương mặt Camille và Henri khi từng mảnh ghép bắt đầu khớp nhau.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Camille (Nhân cách A — áo khoác xám nhạt, tóc rủ nhẹ) đứng bên bàn gỗ đối diện Henri; cô nhận ra chiếc chìa khóa trong hộp mở được ngăn kéo mà chính cô từng nghĩ mình đã đánh mất.

**Shot 2 (6s · Cận cảnh):** Ngón tay Camille chạm vào nét chữ trên mẩu giấy bên trong ngăn kéo — nét chữ sắc nét, dứt khoát và giống hệt nét bút của cô khi viết nhanh.

**Shot 3 (6s · Trung cảnh):** Henri nheo mắt nhìn mẩu giấy rồi nhìn Camille (Nhân cách A), nhận ra sự trùng khớp kỳ lạ mà cả hai chưa từng lý giải được.

**Shot 4 (6s · Cận mặt & thoại):**

**Camille (Nhân cách A):** "Nếu cửa không ai mở... thì ai đã giấu những thứ này đúng vào lúc em không nhớ gì?"

**Henri:** "Có lẽ... câu trả lời nằm ở nơi em chưa bao giờ nghĩ tới."

**[LỰA CHỌN 2 — rẽ nhánh sang S03]**

* **2A** · Nhánh Mở Cánh Cửa Hành Lang Để Tự Tìm Lời Giải: Camille (Nhân cách A) cầm mẩu giấy bước về phía cửa hành lang, quyết tâm tự mình đi đến tận cùng manh mối. → `S03_A`

* **2B** · Nhánh Dừng Lại Đối Chiếu Nét Chữ & Ký Ức: Camille (Nhân cách A) giữ mẩu giấy lại, đối chiếu từng chi tiết với Henri để tìm ra kẻ đứng sau. → `S03_B`

### S03_A · Biến thể S03 theo 2A — Nhánh Mở Cánh Cửa Hành Lang Để Tự Tìm Lời Giải

**Trạng thái & cách ghép clip:** Chuyển cảnh sang S03_A với nhịp bước dứt khoát hơn ngay khi chạm ngưỡng cửa hành lang, chuẩn bị cho cú đổi tạo hình ở cảnh twist.

**Cảnh tiếp theo (S03_A):** Ra hành lang kính nhìn ra vườn mưa lúc rạng sáng; Camille đối diện với bằng chứng cuối cùng và khoảnh khắc phản chiếu đối lập giữa Nhân cách A và Nhân cách B.

### S03_B · Biến thể S03 theo 2B — Nhánh Dừng Lại Đối Chiếu Nét Chữ & Ký Ức

**Trạng thái & cách ghép clip:** Giữ sự lưỡng lự đến sát thời điểm sang S03_B để cú nhận diện ở hành lang đánh mạnh hơn.

**Cảnh tiếp theo (S03_B):** Ra hành lang kính nhìn ra vườn mưa lúc rạng sáng; khi Henri chỉ ra điểm mấu chốt, Camille trải qua cú sốc đối diện hai bản thể của chính mình.

### S03 · TWIST TỰ NHẬN DIỆN NHÂN CÁCH — Hành lang kính nhìn ra vườn mưa lúc rạng sáng (25s)

**Bối cảnh & neo không gian:** Hành lang kính dọc theo khu vườn mưa khi trời bắt đầu hửng sáng, có mặt kính/gương soi phản chiếu ánh sáng rạng sáng, đèn hành lang vàng nhạt bật dịu và cửa phòng khách mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng bình minh xanh nhạt hòa sắc đèn hành lang vàng ấm, làm bật lên cú sốc khi sự thật về đa nhân cách vỡ òa và tạo hình hai nhân cách được đối chiếu trực diện.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Camille bước ra hành lang kính; Henri theo sau ngay sát khi mảnh ghép cuối cùng của hồ sơ được lật mở.

**Shot 2 (7s · Cận cảnh & cắt ghép đối lập):** Camille nhìn qua mặt kính phản chiếu trong hành lang — cut trực diện/qua phản chiếu từ Camille (Nhân cách A: áo khoác xám nhạt, lọn tóc rủ nhẹ, ánh mắt hoang mang) sang Camille (Nhân cách B: áo khoác/ghi-lê dạ đen ôm dáng, tóc gạt gọn sau tai, ánh mắt sắc lạnh đầy kiểm soát).

**Shot 3 (6s · Cận mặt & thoại):**

**Camille (đổi giọng từ bần thần sang sắc sảo đầy chấn động):** "Không thể nào... người sắp đặt tất cả, người giấu đi những phần ký ức này... chính là tôi sao?"

**Henri:** "Từ đầu đến giờ, không có ai khác đứng sau căn nhà này cả... ngoài chính em."

**Shot 4 (6s · Lia máy ngang):** Camille đứng lặng bên ô cửa kính, nhịp thở chùng xuống khi nhận ra nhân cách kia đã bảo vệ cô bằng cách khiến cô quên đi.

**[LỰA CHỌN 3 — rẽ nhánh sang S04]**

* **3A** · Nhánh Chấp Nhận & Hòa Nhập Hai Nhân Cách: Camille giữ nguyên tư thế vững vàng của Nhân cách B (áo khoác/ghi-lê đen, tóc gạt gọn sau tai) nhưng ánh mắt bớt lạnh lẽo hơn, chọn đối diện trọn vẹn hai phần của mình. → `S04_A`

* **3B** · Nhánh Hoang Mang Giữ Khoảng Cách: Camille lùi lại một bước trong dáng vẻ giằng xé giữa Nhân cách A và Nhân cách B, chưa thể tiêu hóa hết việc chính mình đã giấu giếm mọi chuyện. → `S04_B`

### S04_A · Biến thể S04 theo 3A — Nhánh Chấp Nhận & Hòa Nhập Hai Nhân Cách

**Trạng thái & cách ghép clip:** Tự nhận thức và làm chủ bản thân, không chối bỏ phần sắc bén bên trong.

**Cảnh tiếp theo (S04_A):** Hành lang khi mưa tạnh trong ánh sáng đầu ngày, Camille đứng vững vàng bên ô cửa sáng với tạo hình Nhân cách B đã lắng dịu → Dẫn tới END_TU_NHAN_DIEN_TRON_VEN.

### S04_B · Biến thể S04 theo 3B — Nhánh Hoang Mang Giữ Khoảng Cách

**Trạng thái & cách ghép clip:** Dư âm ám ảnh tâm lý, sự đối lập giữa vẻ mong manh và sự lạnh lùng vẫn chưa khép lại.

**Cảnh tiếp theo (S04_B):** Hành lang khi mưa tạnh trong ánh sáng đầu ngày, Camille nhìn ra khoảng trời sáng dần với ánh mắt trầm tư khó đoán → Dẫn tới END_GUONG_CHIEU_HAI_MAT.

### S04 · Ánh sáng đầu ngày khi mưa tạnh — Bên hành lang biệt thự (25s)

**Bối cảnh & neo không gian:** Hành lang nhìn ra khu vườn ướt mưa trong ánh sáng ban mai, khung cửa kính và bàn nhỏ gọn gàng.

**Ánh sáng & màu sắc:** Ánh nắng sáng sớm vàng nhạt dịu dàng thay thế sắc mưa đêm u ám.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh sáng đầu ngày rọi xuống hành lang; Camille đứng bên ô cửa khi mưa đã tạnh hẳn.

**Shot 2 (6s · Trung cảnh):** Dáng đứng điềm tĩnh, trầm lắng của Camille sau đêm bàng hoàng.

**Shot 3 (6s · Cận cảnh):** Ánh mắt sâu thẳm, vừa tỉnh táo vừa mang dư âm của cú twist khép lại cảnh phim.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong nắng sớm.

### CÁC KẾT CỤC

#### END_TU_NHAN_DIEN_TRON_VEN · ENDING 1 – Tự Nhận Diện Trọn Vẹn *(bản gốc chưa ghi loại)*
*(bản gốc ghi: KB 51; chưa giải thích)*

**Thoại kết:**

**Camille:** "Hóa ra người bảo vệ tôi suốt thời gian qua... chính là phần mạnh mẽ nhất của tôi mà tôi từng lãng quên."

**Lời dẫn (VO / Dòng kết):** "Khi gương soi phản chiếu cả hai bản thể, cô không còn là kẻ mù giữa những ký ức rời rạc nữa."

#### END_GUONG_CHIEU_HAI_MAT · ENDING 2 – Gương Chiếu Hai Mặt *(bản gốc chưa ghi loại)*
*(bản gốc ghi: KB 51; chưa giải thích)*

**Thoại kết:**

**Camille:** "Nếu chính tôi là người giấu đi sự thật này... thì tôi đã giấu vì điều gì?"

**Lời dẫn (VO / Dòng kết):** "Bình minh lên sau đêm mưa, nhưng câu hỏi về hai con người trong cùng một cơ thể vẫn vang lên lặng lẽ."

---

### Ghi chú lệch chuẩn (giữ nguyên bản gốc, chưa sửa)
* **Lựa chọn 1 và 2 hội tụ:** 1A/1B chỉ đổi biến thể mở đầu S02 (`S02_A`/`S02_B`), 2A/2B chỉ đổi biến thể mở đầu S03; cả hai đều quay về cùng S02/S03. Bản gốc không có cờ, nên chưa có lựa chọn nào đổi kết.
* **Kết chỉ phụ thuộc lựa chọn 3:** 3A → `END_TU_NHAN_DIEN_TRON_VEN`, 3B → `END_GUONG_CHIEU_HAI_MAT` (bản gốc có ghi rõ). Bản gốc chưa ghi loại kết (True/Bad/…) và ghi `(KB 51)` ở cả hai kết nhưng không giải thích.
* **S04 dùng chung:** bản gốc chỉ viết một bộ shot S04; hai biến thể `S04_A`/`S04_B` chỉ khác ở mô tả "Cảnh tiếp theo" và lời kết, chưa có shot riêng.
* **Mâu thuẫn nhẹ trong twist:** phần tóm tắt nói cả Camille lẫn Henri "mới bàng hoàng nhận ra", nhưng S03 Henri nói sẵn "không có ai khác đứng sau căn nhà này... ngoài chính em" và S02 Henri đã nheo mắt nhận ra nét chữ trùng; Henri "tuyên bố đang giúp cô" nhưng động cơ của anh chưa được nói.
* **Chi tiết gài chưa trả:** chiếc chìa khóa/hộp nhỏ chỉ xuất hiện ở S02 (S01 chỉ có hộp nhỏ và sổ tay); "biến cố" khiến Camille mất ký ức, "vách đá sương mù", và vì sao nhân cách B che giấu sự thật chưa được giải (kết 2 để ngỏ câu hỏi này).
* **Thời lượng:** 4 cảnh × 25s ≈ 100s (+ kết); dưới gợi ý ≥ 180s. Chưa có kết chết sớm.
* **Prompt AI** của bản gốc (gồm Character A/B) được giữ ở cuối trang.

### Prompt AI (bản gốc, giữ nguyên)

**Anchor:** European villa living room and glass garden corridor from rainy midnight to soft morning light, tall glass windows overlooking rain, dark armchair, wooden table with notebook and small box, warm amber lamps against cool rainy blue-grey and pale morning light, dark wool-rain blue-amber palette, psychological mystery FMV style, consistent reserved man in high-collared black shirt and dark vest.

**Character A (Camille — Gentle / Forgetful):** European woman with soft wavy hair and loose strands framing face, wearing white high-collared shirt under a soft light grey cardigan/blazer and dark pleated skirt, gentle uncertain expression, slightly guarded posture.

**Character B (Camille — Cold / Sharp):** Same European woman with hair swept cleanly behind ear revealing sharp jawline and piercing composed gaze, wearing crisp white shirt with dark tailored black vest/coat, upright commanding posture, calm controlled expression.

**S01:** Wide shot of rainy midnight villa living room with Character A sitting in dark armchair reading notebook and reserved man standing near wooden table, close-up of unfamiliar sharp handwriting on notebook page as Character A looks up in confusion.

**S02:** Medium shot beside wooden table as Character A examines small box and note while reserved man watches closely, close-up of matching handwriting detail and puzzled expression, tight mystery dialogue.

**S03:** Dramatic reveal in misty European glass corridor at dawn, split or glass-reflection transition showing the same woman shifting from Character A with soft uncertain look, loose hair and light grey cardigan to Character B with sharp cold composed gaze, hair swept back and dark tailored black vest/coat as hidden truth dawns, emotional psychological FMV style.

**S04:** Wide shot along villa corridor in soft morning light after rain as Camille stands quietly by window, medium shot of composed posture, close-up of deep reflective eyes, slow pullback.

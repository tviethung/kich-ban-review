# KỊCH BẢN PHÂN NHÁNH — KHÚC DẠO ĐẦU CỦA LỜI NGUYỀN

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Khúc Dạo Đầu Của Lời Nguyền (Học vi.txt` sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)".

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · tên nhân vật châu Âu (Léa, Cassian) |
| Thể loại · cơ chế | Học viện châu Âu – Giáo sư Thần Chết – Ép quyến rũ để sống sót – Rung động thật, twist & cảnh kiss cao trào · các học sinh bị giữ lại trong phòng học đêm để vượt qua bài sát hạch sinh tử do giáo sư Cassian giám sát; Léa bị ép dùng sự quyến rũ để giữ mạng rồi dần nảy sinh tình cảm thật; Cassian bị trói buộc bởi lời nguyền, nụ hôn ở cao trào là chìa khóa làm lời nguyền rạn nứt |
| Chế độ trạng thái | `free` (bản gốc không có cờ; mỗi cảnh có nhánh `_A` / `_B` theo lựa chọn rồi hội tụ về cảnh chính) |
| Bối cảnh chính | A: Phòng học cổ kính lúc nửa đêm / bục giảng (S01, S02) · B: Hành lang kính vòm lúc rạng sáng (S03) · C: Hành lang đá, ánh sáng đầu ngày (S04) |
| Nhân vật | Léa (học sinh) · Giáo sư Cassian (Thần Chết) · Các học sinh cùng lớp |
| Cờ | Chưa có (bản gốc không có cờ) |
| Kết cục | `END_NU_HON_GIAI_NGUYEN` (nối từ 3A) · `END_KHONG_CON_SO_HAI` (nối từ 3B) · loại kết (True/Bad/...) bản gốc chưa ghi |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng học nửa đêm · Léa bước lên bục giảng để giữ mạng"] --> C1{"LỰA CHỌN 1 · cuối S01"}
    C1 -->|"1A · Chủ động gượng ép, hạ giọng quyến rũ"| S2A["S02_A · Bục giảng · Léa cố diễn tự tin, ánh mắt chùng xuống"]
    C1 -->|"1B · Mong manh, ngước nhìn thẳng vào mắt giáo sư"| S2B["S02_B · Bục giảng · Cassian khựng lại quan sát"]
    S2A --> S2["S02 · Bên bục giảng tối đèn · gượng gạo hóa rung động"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2 · cuối S02"}
    C2 -->|"2A · Thừa nhận rung động thật"| S3A["S03_A · Hành lang kính vòm · thừa nhận dẫn sang cảnh kiss"]
    C2 -->|"2B · Thì thầm hỏi vì sao giáo sư chưa ra tay"| S3B["S03_B · Hành lang kính vòm · Cassian hé lộ nương tay từ đầu"]
    S3A --> S3["S03 · Cao trào cảnh kiss và twist lời nguyền"]
    S3B --> S3
    S3 --> C3{"LỰA CHỌN 3 · cuối S03"}
    C3 -->|"3A · Siết tay giáo sư, trao thêm nụ hôn ngắn"| S4A["S04_A · Hành lang đá · bàn tay anh nắm nhẹ tay cô"]
    C3 -->|"3B · Tựa nhẹ vào vai giáo sư"| S4B["S04_B · Hành lang đá · Léa tựa vào bên cạnh giáo sư"]
    S4A --> S4["S04 · Ánh sáng đầu ngày trên hành lang đá · sương mù tan"]
    S4B --> S4
    S4 -->|"nhánh S04_A / 3A"| E_A(["ENDING 1 · Nụ Hôn Giải Nguyền"])
    S4 -->|"nhánh S04_B / 3B"| E_B(["ENDING 2 · Không Còn Sợ Hãi"])
```

### Tuyến nhân vật
* **Léa:** Đồng phục học viện châu Âu tối màu — áo sơ mi trắng, nơ/cà-vạt mảnh, áo blazer/vest đen sẫm, chân váy xếp ly tối màu, tất dài; giai đoạn đầu dáng đứng hơi thu lại vì sợ hãi, sau đó ánh mắt chuyển sang chân thành, mềm mại và cuốn hút dần.
* **Giáo sư Cassian:** Áo sơ mi đen cài kín cúc khoác áo ghi-lê/vest dạ đen cổ điển, phong thái lạnh lẽo, trầm tĩnh và uy quyền của Thần Chết, nhưng ánh nhìn khi đối diện Léa luôn có độ chùng xuống khó giấu.
* **Các học sinh cùng lớp:** Đồng phục học viện châu Âu đồng bộ, vẻ mặt căng thẳng, lo âu trước bài kiểm tra.

---

Khúc Dạo Đầu Của Lời Nguyền (Học viện châu Âu – Giáo sư Thần Chết – Ép quyến rũ để sống sót – Rung động thật, twist & cảnh kiss cao trào)

**Mở đầu / Tóm tắt:** Tại một học viện cổ kính biệt lập giữa rừng thông châu Âu, các học sinh bị giữ lại trong phòng thí nghiệm/phòng học đêm để vượt qua bài sát hạch sinh tử do vị giáo sư bí ẩn — Cassian — giám sát; ai không vượt qua khi đồng hồ kết thúc sẽ phải bỏ mạng. Cô học sinh Léa vốn sợ hãi tột độ khi chứng kiến ranh giới sống – chết, nhưng bị ép buộc phải dùng sự quyến rũ để làm phân tâm và giữ mạng trước giáo sư Cassian — rồi dần nảy sinh tình cảm thật sự khi nhận ra phần ấm áp giấu kín sau vẻ lạnh lùng ấy.

**Twist cốt lõi:** Giáo sư Cassian vốn không hề tạo ra bài kiểm tra chết chóc để tiêu diệt học sinh — anh đang bị trói buộc bởi lời nguyền kéo dài nhiều thế kỷ, buộc phải tìm một người dám tự nguyện chạm vào trái tim băng giá của mình bằng cảm xúc thật; hơn thế nữa, những nhịp nương tay mà Léa tưởng là "bị ép mới thoát chết" thực chất là Cassian đã âm thầm giữ đường sống cho cô ngay từ đầu, và nụ hôn ở cao trào là chìa khóa khiến lời nguyền rạn nứt.

### S01 · Phòng học cổ kính lúc nửa đêm — Nỗi sợ và sự ép buộc (25s)
**Bối cảnh & neo không gian:** Phòng học đá cổ kiểu châu Âu với dãy bàn ghế gỗ sẫm màu, bảng đen viết những ký hiệu/bài toán kỳ dị ở phía trước, chiếc đồng hồ cổ phát sáng dịu trên bục giảng và ô cửa kính vòm cao nhìn ra màn sương đêm.

**Ánh sáng & màu sắc:** Ánh đèn bàn/đèn treo vàng trầm hòa với sắc xanh xám lạnh lẽo từ ô cửa kính sương mù; tông đen đồng phục – xanh sương – vàng hổ phách tạo không khí u ám, bí ẩn nhưng đẩy rõ sự tương phản giữa nỗi sợ và lực hút.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Phòng học nửa đêm lặng ngắt; các học sinh ngồi căng thẳng quanh bàn gỗ, giáo sư Cassian đứng yên trên bục giảng với ánh mắt dò xét.

**Shot 2 (7s · Trung cảnh):** Kim đồng hồ tiến gần mốc kết thúc; Léa siết nhẹ vạt áo đồng phục vì run sợ, ánh mắt nhìn lên bục giảng đầy lo âu.

**Shot 3 (6s · Cận cảnh):** Bàn tay Léa khẽ run khi đặt lên mép bàn gỗ, nhưng rồi cô hít sâu một hơi, tự ép mình đứng dậy bước về phía bục giảng để giữ mạng sống.

**Shot 4 (6s · Cận mặt & thoại):**

**Giáo sư Cassian:** "Hết lượt. Em chưa có đáp án đúng, Léa."

**Léa** (giọng run nhẹ nhưng cố giữ bình tĩnh): "Xin giáo sư... đừng kết thúc sớm vậy. Em... em sẽ làm theo điều giáo sư muốn."

**[LỰA CHỌN 1: luồng rẽ nhánh sang S02]**
* **1A** · Nhánh Chủ Động Gượng Ép: Cố gượng vẻ bình tĩnh, bước sát lên bục giảng và hạ giọng quyến rũ giáo sư để câu thêm thời gian. → `S02_A`
* **1B** · Nhánh Mong Manh Chạm Lòng: Vừa sợ hãi vừa ngước nhìn thẳng vào mắt giáo sư, dùng sự dịu dàng mong manh để làm anh chùn tay. → `S02_B`

### S02_A · Nhánh 1A — Chủ Động Gượng Ép (cảnh tiếp theo, vẫn tại bục giảng)
**Trạng thái & cách ghép clip:** Léa ép bản thân vượt qua nỗi sợ bằng vẻ ngoài táo bạo, chủ đích kéo dài thời gian để sống.

**Cảnh tiếp theo (S02_A):** Vẫn tại bục giảng, Léa đứng sát mép bục, dáng đứng hơi cứng vì cố diễn sự tự tin nhưng ánh mắt bắt đầu chùng xuống khi chạm vào ánh nhìn trầm lặng của Cassian; thoại đi theo hướng thử thách trực diện.

→ `S02`.

### S02_B · Nhánh 1B — Mong Manh Chạm Lòng (cảnh tiếp theo, vẫn tại bục giảng)
**Trạng thái & cách ghép clip:** Léa không gồng cứng mà dùng sự yếu đuối thật lòng để làm mềm đi sự lạnh lẽo của kẻ phán quyết.

**Cảnh tiếp theo (S02_B):** Vẫn tại bục giảng, Léa đứng gần hơn nhưng giữ nhịp thở nhẹ, ánh mắt mềm hơn; Cassian không tiến sát áp đảo mà khựng lại quan sát sự chân thành đang dần thay thế nỗi sợ của cô.

→ `S02`.

### S02 · Bên bục giảng tối đèn — Khi sự gượng gạo dần hóa rung động (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bục giảng, bảng đen với các ký hiệu kỳ dị, chiếc đồng hồ cổ trên bục và dãy bàn học sinh phía sau.

**Ánh sáng & màu sắc:** Ánh sáng vàng ấm từ bục giảng rọi sát lên gương mặt Léa và giáo sư Cassian, làm rõ từng nhịp đổi thay từ sợ hãi gượng ép sang sự đồng điệu ngầm.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Léa đứng gần bục giảng; ban đầu cô hơi lúng túng khi cố tỏ ra quyến rũ, nhưng khi chạm vào ánh mắt trầm lặng của giáo sư Cassian, nhịp thở cô dần dịu lại.

**Shot 2 (6s · Cận cảnh):** Ngón tay Léa chạm nhẹ lên vạt áo vest của giáo sư Cassian; không còn vẻ run rẩy hoảng loạn của lúc đầu mà thay bằng sự tin cậy và rung động khó giấu.

**Shot 3 (6s · Trung cảnh):** Giáo sư Cassian không lùi lại, ánh mắt lạnh lẽo thường ngày mềm đi rõ rệt khi nhìn sự chân thành đang len qua lớp vỏ gượng gạo của cô.

**Shot 4 (6s · Cận mặt & thoại):**

**Giáo sư Cassian:** "Lúc đầu em đến đây chỉ vì muốn sống. Còn bây giờ thì sao, Léa?"

**Léa:** "Em từng sợ giáo sư... nhưng khi đứng gần thế này, em lại sợ mình phải rời đi."

**[LỰA CHỌN 2: luồng rẽ nhánh sang S03]**
* **2A** · Nhánh Thừa Nhận Trực Diện: Giữ nguyên bàn tay trên áo giáo sư, khẽ nghiêng đầu thừa nhận rung động thật của mình. → `S03_A`
* **2B** · Nhánh Dò Hỏi & Mở Nút Thắt: Thì thầm hỏi nhỏ lý do giáo sư vẫn chưa ra tay dù thời gian đã sắp cạn. → `S03_B`

### S03_A · Nhánh 2A — Thừa Nhận Trực Diện (cảnh tiếp theo, hành lang kính vòm lúc rạng sáng)
**Trạng thái & cách ghép clip:** Léa bỏ lớp mặt nạ "quyến rũ để sinh tồn", công khai thừa nhận cô đã rung động thật với giáo sư.

**Cảnh tiếp theo (S03_A):** Ra hành lang kính vòm lúc rạng sáng; nối thẳng từ sự thừa nhận ở S02_A sang cảnh kiss cao trào mang sắc thái ấm áp, sâu lắng và tự nguyện hoàn toàn, dẫn tới lời thoại của Cassian về lời nguyền chỉ tan khi có người thật lòng yêu anh.

→ `S03`.

### S03_B · Nhánh 2B — Dò Hỏi & Mở Nút Thắt (cảnh tiếp theo, hành lang kính vòm lúc rạng sáng)
**Trạng thái & cách ghép clip:** Léa dùng sự tinh tế để kéo giáo sư Cassian lộ ra kẽ hở cảm xúc, dẫn thẳng tới cú lật sự thật.

**Cảnh tiếp theo (S03_B):** Ra hành lang kính vòm lúc rạng sáng; ngay sau khi Cassian hé lộ việc anh đã nương tay từ đầu, Léa chủ động kéo nhẹ ve áo anh để thực hiện cảnh kiss cao trào mang tính bước ngoặt, đẩy sự ngỡ ngàng của cô lên đỉnh điểm.

→ `S03`.

### S03 · CAO TRÀO CẢNH KISS & TWIST LỜI NGUYỀN — Hành lang kính vòm lúc rạng sáng (25s)
**Bối cảnh & neo không gian:** Hành lang kính vòm cổ điển bên ngoài phòng học nhìn ra khu rừng sương mù châu Âu khi trời bắt đầu hửng sáng, cửa gỗ lớp học mở hé và ánh đèn hành lang vàng nhạt chiếu dọc lối đi.

**Ánh sáng & màu sắc:** Ánh sáng xanh nhạt của bình minh sương mù hòa với sắc vàng ấm của đèn hành lang, làm bật lên khoảnh khắc bùng nổ cảm xúc và cú bẻ lái sự thật.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Cửa phòng học mở ra hành lang; giáo sư Cassian bước theo Léa khi vòng phán quyết khép lại nhưng sinh mệnh cô vẫn toàn vẹn.

**Shot 2 (7s · Cao trào — Cảnh Kiss):** Giữa hành lang yên tĩnh dưới ánh đèn vàng dịu, Léa không còn bị ép buộc nữa mà chủ động tiến sát hơn, khẽ kéo nhẹ ve áo giáo sư Cassian và trao cho anh một nụ hôn sâu, ấm áp và đầy tình cảm thật; giáo sư Cassian khựng lại rồi vòng tay ôm nhẹ eo cô, đáp lại trọn vẹn trong khoảnh khắc phá vỡ lời nguyền băng giá.

**Shot 3 (6s · Cận mặt & thoại ngay sau nụ hôn):**

**Giáo sư Cassian** (giọng trầm ấm, ánh mắt xúc động): "Lời nguyền này vốn chỉ tan khi có người thật lòng yêu ta... và ta đã nương tay vì em ngay từ đầu."

**Léa** (mắt ánh lên sự ngỡ ngàng lẫn hạnh phúc): "Vậy bài kiểm tra chết chóc đó... chỉ là cái cớ để giáo sư giữ em ở lại sao?"

**Shot 4 (6s · Lia máy ngang):** Ánh sáng lạnh lẽo trên chiếc đồng hồ/tín hiệu phán quyết tan biến hoàn toàn khi hai người đứng cạnh nhau bên ô cửa kính vòm.

**[LỰA CHỌN 3: luồng rẽ nhánh sang S04]**
* **3A** · Nhánh Gắn Kết Trọn Vẹn: Siết nhẹ tay giáo sư, mỉm cười trao thêm một nụ hôn ngắn đầy trân trọng để khép lại lời nguyền. → `S04_A`
* **3B** · Nhánh Nương Tựa Bình Yên: Tựa nhẹ vào vai giáo sư giữa hành lang rạng sáng, cùng anh bước qua cánh cửa mới. → `S04_B`

### S04_A · Nhánh 3A — Gắn Kết Trọn Vẹn (cảnh tiếp theo, hành lang đá đầu ngày)
**Trạng thái & cách ghép clip:** Sự gắn bó được khẳng định chắc chắn ngay sau nụ hôn cao trào.

**Cảnh tiếp theo (S04_A):** Hành lang đá tràn ánh sáng đầu ngày; Léa và giáo sư Cassian đứng cạnh nhau bên lan can, bàn tay anh nắm nhẹ tay cô, thần thái rạng rỡ, ấm áp → Dẫn tới `END_NU_HON_GIAI_NGUYEN`.

→ `S04`.

### S04_B · Nhánh 3B — Nương Tựa Bình Yên (cảnh tiếp theo, hành lang đá đầu ngày)
**Trạng thái & cách ghép clip:** Nỗi sợ tan biến hoàn toàn, nhường chỗ cho sự bình yên khi ở cạnh người từng khiến cô run rẩy.

**Cảnh tiếp theo (S04_B):** Hành lang đá tràn ánh sáng đầu ngày; Léa tựa nhẹ vào vai/bên cạnh giáo sư Cassian nhìn ra khu rừng sương tan, nụ cười dịu dàng khép lại đêm dài → Dẫn tới `END_KHONG_CON_SO_HAI`.

→ `S04`.

### S04 · Ánh sáng đầu ngày trên hành lang đá — Khi sương mù tan hết (25s)
**Bối cảnh & neo không gian:** Hành lang đá cổ châu Âu nhìn ra khu rừng và sân trường khi sương đêm tan hết dưới ánh sáng đầu ngày ấm áp, lan can và cửa lớp gọn gàng.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt dịu dàng thay thế sắc lạnh u ám của đêm thử thách, khép lại bằng sự ấm áp và gắn kết thật sự.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Ánh sáng đầu ngày chiếu xuyên qua khung cửa hành lang; Léa và giáo sư Cassian cùng đứng bên lan can, thần thái nhẹ nhõm và ấm áp.

**Shot 2 (6s · Trung cảnh):** Giáo sư Cassian khẽ đặt tay lên tay Léa; cô mỉm cười dịu dàng, trọn vẹn niềm tin.

**Shot 3 (6s · Cận cảnh):** Ánh mắt rạng rỡ, chân thành của Léa nhìn sang giáo sư Cassian khép lại cảnh phim.

**Shot 4 (6s · Toàn cảnh chậm):** Khung hình giữ ổn định trong ánh sáng buổi sớm yên bình.

→ kết cục: `END_NU_HON_GIAI_NGUYEN` (từ nhánh `S04_A`, chọn 3A) / `END_KHONG_CON_SO_HAI` (từ nhánh `S04_B`, chọn 3B).

### CÁC KẾT CỤC

#### END_NU_HON_GIAI_NGUYEN · ENDING 1 – Nụ Hôn Giải Nguyền *(loại: bản gốc chưa ghi)*
Tình cảm chân thành và nụ hôn ở cao trào hóa giải lời nguyền của Thần Chết, đưa cả hai bước sang cuộc sống mới.

**Thoại kết:** **Giáo sư:** "Từ khoảnh khắc em dám bước qua nỗi sợ để chạm vào ta, bóng tối không còn quyền giữ em nữa." — **Nữ chính:** "Vậy thì từ hôm nay... em sẽ là người giữ giáo sư ở lại."

**Lời dẫn (VO / Dòng kết):** "Có những nụ hôn không chỉ làm tan chảy lớp băng ngàn năm, mà còn trả lại nhịp thở cho một linh hồn tưởng đã quên cách yêu."

#### END_KHONG_CON_SO_HAI · ENDING 2 – Không Còn Sợ Hãi *(loại: bản gốc chưa ghi)*
Từ nỗi sợ bị ép buộc sinh tồn đến tình yêu thật sự, Léa ở lại bên giáo sư trong ánh bình minh đầu tiên.

**Thoại kết:** **Nữ chính:** "Em từng bước tới đây để xin một mạng sống... nhưng lại tìm thấy lý do để sống thật lòng."

**Lời dẫn (VO / Dòng kết):** "Khi nỗi sợ bị ép buộc nhường chỗ cho sự rung động tự nguyện, ranh giới sinh tử khép lại bằng một bình minh chưa từng có."

---

### Ghi chú lệch chuẩn
* **Lựa chọn 1 và 2 không đổi kết:** nhánh `S02_A`/`S02_B` và `S03_A`/`S03_B` chỉ khác ở mô tả "Cảnh tiếp theo" rồi hội tụ về cảnh chính `S02` / `S03` (checker sẽ báo FAKE/reconverging); kết chỉ phụ thuộc lựa chọn 3. Bản gốc không có cờ.
* **Sơ đồ của S04:** bản gốc ghi `S04_A` → `END_NU_HON_GIAI_NGUYEN` và `S04_B` → `END_KHONG_CON_SO_HAI` nhưng cũng có một cảnh `S04` chung; sơ đồ vẽ `S04_A`/`S04_B` hội tụ về `S04` rồi rẽ tới hai kết bằng nhãn cạnh ghi nhánh gốc — đường thật đi từ `S04_A`/`S04_B` thẳng tới kết như bản gốc ghi, chưa được tách ra thành hai cảnh `S04` riêng.
* **Cùng một tình huống tách đôi:** các nhánh `S02_A`, `S02_B`, `S03_A`, `S03_B`, `S04_A`, `S04_B` chỉ có mô tả "Trạng thái & cách ghép clip" và "Cảnh tiếp theo", không có shot/thoại riêng; shot/thoại nằm ở cảnh chính.
* **Mâu thuẫn nhẹ giữa nhánh và cảnh chính:** `S03_B` ghi Cassian hé lộ việc nương tay *trước* nụ hôn, còn cảnh chính `S03` đặt lời thú nhận *sau* nụ hôn (Shot 3); `S03_A` ghi lời thoại về lời nguyền dẫn tới *sau* cảnh kiss. Bản gốc chưa chốt thứ tự cho từng nhánh.
* **Thời lượng:** 4 cảnh × 25s = 100s mỗi đường, chưa có cảnh kết riêng; ngắn hơn gợi ý (đường ngắn nhất ≥ 180s, trung vị ~300s).
* **Loại kết (True/Bad/...), điểm chơi lại và câu gợi ý chơi lại:** bản gốc chưa ghi.

### Prompt AI (Anchor + S01–S04)

Anchor: Uncanny European gothic boarding academy classroom and arched glass stone corridor from midnight to early dawn, dark wooden desks, chalkboard with mysterious symbols, glowing antique clock on podium, tall arched windows overlooking misty European forest, warm amber lamp light against cool misty blue-grey and pale dawn light, dark uniform-mist blue-amber palette, emotional dark-romance FMV style, consistent characters: initially fearful-turned-sincerely-affectionate European female student in dark tailored academy uniform with white shirt, thin neck bow and dark pleated skirt, enigmatic cold Grim-Reaper professor in high-collared black shirt under dark tailored vest and coat with softening gaze.

S01: Wide shot of eerie midnight European classroom as tense students sit at dark desks and professor stands at podium, medium shot of fearful female student clutching uniform then stepping toward podium to survive, close-up of trembling hand on wooden desk.

S02: Medium shot beside podium as female student's nervous seduction shifts into genuine affection meeting professor's softening gaze, close-up of her hand resting gently on professor's dark vest lapel, intimate emotional dialogue.

S03: Medium shot in misty arched glass corridor at dawn as classroom door opens, emotional climax kiss in warm corridor light as female student pulls his lapel gently and kisses him with real affection while Grim-Reaper professor wraps arm around her waist returning the kiss, close-up revelation dialogue.

S04: Wide shot of European academy corridor in soft morning light overlooking clearing forest mist with student and professor standing peacefully by railing, medium shot of professor holding her hand gently as she smiles warmly, slow pullback.

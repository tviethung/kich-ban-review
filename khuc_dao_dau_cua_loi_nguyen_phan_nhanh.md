# KỊCH BẢN PHÂN NHÁNH — KHÚC DẠO ĐẦU CỦA LỜI NGUYỀN (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `khuc_dao_dau_cua_loi_nguyen.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Học viện cổ biệt lập giữa rừng thông châu Âu (không gắn quốc gia cụ thể) · tiền EUR · tên nhân vật châu Âu (Léa, Cassian) |
| Thể loại · cơ chế | Học viện châu Âu – Giáo sư Thần Chết – Ép quyến rũ để sống sót – Rung động thật, twist & cảnh kiss cao trào · Léa phải qua đêm sát hạch bằng cách làm giáo sư Cassian chùn tay; Cassian bị lời nguyền ăn dần mỗi lần anh nương tay. Cái giá: diễn thì sống thêm một nhịp nhưng không chạm được anh; thật lòng thì có thể giải nguyền nhưng phải bỏ lớp mặt nạ |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng học cổ kính lúc nửa đêm / bục giảng (S01, S02_A, S02_A1, S02_A2, S02_B, S02_B2, S03) · B: Hành lang kính vòm lúc rạng sáng (S04_A, S04_B, S04_C, S05, S06_A, S06_B) · C: Hành lang đá, ánh sáng đầu ngày (S05_C, S07) |
| Nhân vật | `lea` Léa (học sinh, đồng phục tối màu, áo sơ mi trắng, nơ mảnh) · `cassian` Giáo sư Cassian (áo sơ mi đen cài kín, ghi-lê đen, vết nứt đen như băng trên cổ tay trái) · các học sinh cùng lớp (nền, không thoại) |
| Cờ | `lea_chan_that=true` (**LÉA CHÂN THẬT**): đặt ở 1B hoặc 2A; đọc ở 4A và ô Kiểm tra cuối truyện — gợi ý khóa: "Em vẫn còn đang diễn, chưa dám nói thật" / "You are still performing, not yet speaking honestly" · `biet_nuong_tay=true` (**BIẾT ANH NƯƠNG TAY**): đặt ở 2B, 3A hoặc 4B; đọc ở ô Kiểm tra cuối truyện |
| Cờ là gì? | **LÉA CHÂN THẬT** = Léa đã bỏ vai "quyến rũ để sống" và nói điều thật lòng với Cassian. **BIẾT ANH NƯƠNG TAY** = Léa đã nhìn ra (hoặc hỏi ra) rằng Cassian cố tình kéo dài từng lượt cho cô và phải trả giá bằng vết nứt đen trên tay. Có cả hai thì nụ hôn thứ hai mới khép được lời nguyền; chỉ nghe Cassian tự thú ở `S04_A` mà chưa từng tự nhìn ra hay hỏi ra thì chưa tính là BIẾT ANH NƯƠNG TAY |
| Kết cục | `END_NU_HON_GIAI_NGUYEN` (True, đủ 2 cờ + 5A) · `END_KHONG_CON_SO_HAI` (Bittersweet, các trường hợp còn lại sau nụ hôn đầu) · `END_HET_GIO` (Bad, chọn 4C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Phòng học nửa đêm · Léa bước lên bục giảng để giữ mạng"] --> C1{"LỰA CHỌN 1: Dùng cách nào để giữ mạng?"}
    C1 -->|"1A · Gượng ép, hạ giọng quyến rũ giáo sư"| S2A["S02_A · Bục giảng · bị bóc mặt nạ, thấy vết nứt đen"]
    C1 -->|"1B · Mong manh, ngước nhìn thẳng vào mắt giáo sư (đặt cờ LÉA CHÂN THẬT)"| S2B["S02_B · Cạnh cửa sổ vòm · Cassian khựng lại quan sát"]
    S2A --> C2{"LỰA CHỌN 2: Léa nói gì với anh?"}
    S2B --> C3{"LỰA CHỌN 3: Léa làm gì khi anh khựng lại?"}
    C2 -->|"2A · Bỏ vai diễn, thú nhận mình đang sợ (đặt cờ LÉA CHÂN THẬT)"| S2A1["S02_A1 · Bục giảng · Léa thú nhận nỗi sợ"]
    C2 -->|"2B · Nhìn vết nứt đen, hỏi vì sao anh chưa gạch tên em (đặt cờ BIẾT ANH NƯƠNG TAY)"| S2A2["S02_A2 · Bục giảng · vết nứt và câu hỏi nguy hiểm"]
    S2A1 --> S3["S03 · Bên bục giảng tối đèn · gượng gạo hóa rung động"]
    S2A2 --> S3
    C3 -->|"3A · Thì thầm hỏi vì sao anh chưa ra tay (đặt cờ BIẾT ANH NƯƠNG TAY)"| S2B2["S02_B2 · Cạnh cửa sổ vòm · câu hỏi anh không đáp"]
    S2B2 --> S3
    C3 -->|"3B · Đặt tay lên áo anh, ở lại gần hơn trong im lặng"| S3
    S3 --> C4{"LỰA CHỌN 4: Giữa hành lang kính, Léa làm gì?"}
    C4 -->|"4A · Thừa nhận rung động thật rồi kéo ve áo hôn anh (cần cờ LÉA CHÂN THẬT: đi 1B hoặc 2A)"| S4A["S04_A · Hành lang kính · thừa nhận, nụ hôn, rồi lời thú nhận"]
    C4 -->|"4B · Hỏi lý do anh chưa ra tay trước khi chạm vào anh (đặt cờ BIẾT ANH NƯƠNG TAY)"| S4B["S04_B · Hành lang kính · lời thú nhận, rồi nụ hôn"]
    C4 -->|"4C · Buông tay áo, lùi lại cúi đầu nhận thua trước chuông cuối"| S4C["S04_C · Hành lang kính · chuông cuối điểm, vết đen lan"]
    S4A --> S5["S05 · Hành lang kính · chuông tan, cả lớp được thả ra"]
    S4B --> S5
    S4C --> S5C["S05_C · Hành lang đá · bình minh không có anh"]
    S5C --> E3(["ENDING 3 · Hết Giờ"])
    S5 --> C5{"LỰA CHỌN 5: Khép lại đêm dài thế nào?"}
    C5 -->|"5A · Siết tay anh, trao thêm một nụ hôn ngắn"| S6A["S06_A · Hành lang kính · nụ hôn thứ hai"]
    C5 -->|"5B · Tựa nhẹ vào vai anh, cùng anh bước qua cánh cửa mới"| S6B["S06_B · Hành lang kính · cùng bước qua cánh cửa"]
    S6A --> S7["S07 · Ánh sáng đầu ngày trên hành lang đá · sương mù tan"]
    S6B --> S7
    S7 --> K{"Kiểm tra: đủ 2 cờ và đi 5A?"}
    K -->|"Đủ 2 cờ (chân thật: 1B hoặc 2A · nương tay: 2B, 3A hoặc 4B) và đi 5A"| E1(["ENDING 1 · Nụ Hôn Giải Nguyền"])
    K -->|"Các trường hợp còn lại"| E2(["ENDING 2 · Không Còn Sợ Hãi"])
```

### Tuyến nhân vật
* **Léa:** đồng phục học viện châu Âu tối màu — áo sơ mi trắng, nơ/cà-vạt mảnh, áo blazer/vest đen sẫm, chân váy xếp ly tối màu, tất dài; giai đoạn đầu dáng đứng hơi thu lại vì sợ hãi, sau đó ánh mắt chuyển sang chân thành, mềm mại và cuốn hút dần.
* **Giáo sư Cassian:** áo sơ mi đen cài kín cúc khoác ghi-lê/vest dạ đen cổ điển, phong thái lạnh lẽo, trầm tĩnh và uy quyền của Thần Chết; mỗi lần anh nương tay, vết nứt đen như băng trên cổ tay trái lại lan thêm. Ánh nhìn khi đối diện Léa luôn có độ chùng xuống khó giấu.
* **Các học sinh cùng lớp:** đồng phục đồng bộ, căng thẳng, xuất hiện ở S01 và được thả ra ở S05; không thoại.

---

**Mở đầu / Tóm tắt:** Tại một học viện cổ kính biệt lập giữa rừng thông châu Âu, các học sinh bị giữ lại trong phòng học đêm để vượt qua bài sát hạch sinh tử do giáo sư Cassian giám sát; ai không có đáp án khi chuông cuối đêm điểm sẽ bị gạch tên. Léa sợ hãi tột độ, bị ép dùng sự quyến rũ để giữ mạng — rồi dần nảy sinh tình cảm thật.

**Twist cốt lõi:** Cassian không hề muốn giết học sinh — anh bị lời nguyền trói buộc, mỗi lần nương tay là vết nứt đen trên tay anh lại lan thêm. Lời nguyền chỉ rạn khi có người dám tự nguyện chạm vào trái tim băng giá bằng cảm xúc thật; và anh đã âm thầm giữ đường sống cho Léa ngay từ đầu.

### S01 · Phòng học cổ kính lúc nửa đêm — Nỗi sợ và sự ép buộc (40s)
**Bối cảnh & neo không gian:** Phòng học đá cổ kiểu châu Âu với dãy bàn ghế gỗ sẫm, bảng đen viết ký hiệu kỳ dị, chiếc đồng hồ cổ phát sáng dịu trên bục giảng (chuông cuối đêm sắp điểm), cuốn sổ điểm dày của Cassian đặt trên bàn giáo sư và ô cửa kính vòm nhìn ra màn sương đêm. Trên dãy bàn có vài chiếc ghế trống của những học sinh đã bị gạch tên.

**Ánh sáng & màu sắc:** Ánh đèn bàn/đèn treo vàng trầm hòa với sắc xanh xám lạnh lẽo từ ô cửa kính sương mù; tông đen đồng phục – xanh sương – vàng hổ phách.

**Shot & góc quay:**

**Shot 1 (8s · Toàn cảnh):** Phòng học nửa đêm lặng ngắt; các học sinh ngồi căng thẳng quanh bàn gỗ, giáo sư Cassian đứng yên trên bục giảng với ánh mắt dò xét.

**Shot 2 (11s · Trung cảnh):** Kim đồng hồ tiến gần mốc cuối đêm. Mỗi nhịp tích tắc, vết nứt đen như băng trên cổ tay trái Cassian khẽ giật rồi lan thêm một chút; anh kéo tay áo che lại. Léa siết vạt áo đồng phục vì run sợ.

**Shot 3 (10s · Cận cảnh):** Bàn tay Léa run khi đặt lên mép bàn gỗ, nhưng cô hít sâu một hơi, tự ép mình đứng dậy bước về phía bục giảng để giữ mạng sống.

**Shot 4 (11s · Cận mặt & thoại):**

**Giáo sư Cassian:** "Hết lượt. Em chưa có đáp án đúng, Léa."

**Léa** (giọng run nhẹ nhưng cố giữ bình tĩnh): "Xin giáo sư... đừng kết thúc sớm vậy. Em... em sẽ làm theo điều giáo sư muốn."

**[LỰA CHỌN 1: Dùng cách nào để giữ mạng?]**
* **1A** · Cố gượng vẻ bình tĩnh, bước sát lên bục giảng và hạ giọng quyến rũ giáo sư để câu thêm thời gian → `S02_A`
* **1B** · Vừa sợ hãi vừa ngước nhìn thẳng vào mắt giáo sư, dùng sự mong manh thật để làm anh chùn tay → `S02_B` (đặt cờ `lea_chan_that`)

### S02_A · Bục giảng — Chủ Động Gượng Ép (40s)
**Bối cảnh & neo không gian:** Vẫn tại bục giảng, Léa đứng sát mép bục, dáng đứng hơi cứng vì cố diễn sự tự tin; chiếc đồng hồ cổ sáng dịu bên cạnh.

**Ánh sáng & màu sắc:** Ánh vàng ấm từ bục giảng rọi nghiêng lên gương mặt Léa, bóng Cassian đổ dài lên bảng đen.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Léa nghiêng người sát bục, hạ giọng, ngón tay lướt nhẹ lên mép bàn giáo sư theo kiểu cô cố bắt chước trong phim.

**Shot 2 (11s · Cận mặt & thoại):** **Giáo sư Cassian** (không nhúc nhích): "Diễn dở lắm, Léa. Người đang sợ chết không quyến rũ được ai." Ánh mắt anh lạnh nhưng chùng xuống một nhịp.

**Shot 3 (10s · Cận cảnh):** Cassian đưa tay nâng cằm cô để buộc cô nhìn anh; tay áo trượt xuống, lộ vết nứt đen đã lan gần tới khuỷu. Bàn tay anh khẽ run.

**Shot 4 (10s · Cận mặt):** Léa nhìn vết nứt, lớp mặt nạ gượng ép rạn dần; cô nhận ra anh không đang giận mà đang đau.

**[LỰA CHỌN 2: Léa nói gì với anh?]**
* **2A** · Bỏ vai diễn, thú nhận mình đang sợ chết khiếp → `S02_A1` (đặt cờ `lea_chan_that`)
* **2B** · Nhìn vết nứt đen trên cổ tay anh, hỏi vì sao anh vẫn chưa gạch tên cô → `S02_A2` (đặt cờ `biet_nuong_tay`)

### S02_A1 · Bục giảng — Thú nhận nỗi sợ (40s)
**Bối cảnh & neo không gian:** Vẫn tại bục giảng, Léa buông tay khỏi mép bàn; chiếc đồng hồ cổ sáng dịu bên cạnh, ghế trống của những người đã bị gạch tên ở hàng đầu.

**Ánh sáng & màu sắc:** Ánh vàng ấm từ bục giảng dịu xuống, bóng Cassian không còn áp đảo bảng đen.

**Shot & góc quay:**

**Shot 1 (9s · Cận mặt & thoại):** **Léa** (giọng vỡ ra, thật): "Em sợ chết khiếp. Em không biết quyến rũ ai cả. Em chỉ biết mình muốn sống."

**Shot 2 (11s · Cận cảnh):** Bàn tay Cassian đang nâng cằm cô khựng lại rồi buông xuống; anh kéo tay áo che vết nứt đen.

**Shot 3 (10s · Cận mặt & thoại):** **Giáo sư Cassian** (rất khẽ): "Đó là câu đầu tiên thật sự em nói đêm nay."

**Shot 4 (10s · Trung cảnh):** Anh lùi nửa bước nhường chỗ cho cô; Léa lần đầu hít thở được mà không run.

→ `S03`

### S02_A2 · Bục giảng — Vết nứt và câu hỏi nguy hiểm (40s)
**Bối cảnh & neo không gian:** Vẫn tại bục giảng, cuốn sổ điểm mở trên bàn, ngòi bút treo lơ lửng trên một trang chưa có tên cô.

**Ánh sáng & màu sắc:** Ánh vàng hổ phách lạnh dần, vết nứt đen trên tay anh phản chiếu một vệt xanh xám.

**Shot & góc quay:**

**Shot 1 (9s · Cận cảnh):** Léa chỉ vào cổ tay anh: "Tay giáo sư... nó lan thêm mỗi lần chuông điểm."

**Shot 2 (11s · Cận mặt):** Cassian sững người, rồi khép sổ điểm thật mạnh; căn phòng im phăng phắc, các học sinh khác cúi gằm mặt.

**Shot 3 (10s · Cận mặt & thoại):** **Giáo sư Cassian** (khàn đi): "Đừng hỏi ta điều em chưa sẵn sàng nghe." — **Léa:** "Vậy vì sao giáo sư vẫn chưa gạch tên em?"

**Shot 4 (10s · Cận cảnh):** Cassian không trả lời, siết chặt cổ tay như giữ một thứ đang chực vỡ ra.

→ `S03`

### S02_B · Cạnh cửa sổ vòm — Mong Manh Chạm Lòng (40s)
**Bối cảnh & neo không gian:** Cassian không áp sát mà bước lùi nửa bước về phía ô cửa kính vòm nhìn ra sương đêm, Léa theo sau; chiếc đồng hồ cổ vẫn sáng dịu ở phía sau họ.

**Ánh sáng & màu sắc:** Ánh xanh sương của cửa sổ vòm hòa với ánh vàng hổ phách từ bục giảng, hai nửa gương mặt hai người sáng tối khác nhau.

**Shot & góc quay:**

**Shot 1 (9s · Toàn cảnh):** Cassian dừng lại bên cửa sổ, không tiến sát; Léa đứng cách anh một bước, hơi thở ổn định hơn.

**Shot 2 (11s · Cận mặt & thoại):** **Giáo sư Cassian:** "Em không diễn. Vì sao?" — **Léa:** "Vì em sợ hơn thế này, thưa giáo sư. Em sợ cả đêm nay chỉ còn lại tiếng chuông."

**Shot 3 (10s · Cận cảnh):** Cassian khựng lại, tay trái khẽ kéo tay áo che vết nứt đen vừa giật mạnh; Léa nhìn thấy nhưng không nói.

**Shot 4 (10s · Trung cảnh):** Cassian không lùi, ánh mắt lạnh lẽo mềm đi rõ rệt khi nhìn sự chân thành đang thay dần nỗi sợ của cô.

**[LỰA CHỌN 3: Léa làm gì khi anh khựng lại?]**
* **3A** · Thì thầm hỏi nhỏ vì sao anh vẫn chưa ra tay dù chuông sắp điểm → `S02_B2` (đặt cờ `biet_nuong_tay`)
* **3B** · Đặt tay lên vạt áo vest của anh, ở lại gần hơn trong im lặng → `S03`

### S02_B2 · Cạnh cửa sổ vòm — Câu hỏi anh không đáp (40s)
**Bối cảnh & neo không gian:** Vẫn bên ô cửa kính vòm, sương mù dày lên ngoài kính; chiếc đồng hồ cổ vọng tiếng tích tắc khô khan.

**Ánh sáng & màu sắc:** Ánh xanh sương lạnh hơn, hắt lên gò má Cassian làm vết nứt trên cổ tay nổi rõ hơn.

**Shot & góc quay:**

**Shot 1 (9s · Cận mặt & thoại):** **Léa** (thì thầm): "Chuông sắp điểm rồi. Vì sao giáo sư vẫn chưa ra tay?"

**Shot 2 (11s · Cận cảnh):** Cassian kéo tay áo lên: vết nứt đen đã lan tới khuỷu và khẽ giật mỗi nhịp tích tắc.

**Shot 3 (10s · Cận mặt & thoại):** **Giáo sư Cassian:** "Em hỏi như thể đã biết câu trả lời. Có những câu trả lời phải trả bằng giá đắt, Léa."

**Shot 4 (10s · Trung cảnh):** Léa không rút lại câu hỏi; cô đứng gần thêm, nhìn thẳng vào vết nứt.

→ `S03`

### S03 · Bên bục giảng tối đèn — Khi sự gượng gạo dần hóa rung động (40s)
**Bối cảnh & neo không gian:** Quay lại bục giảng khi đèn trong lớp tối dần, bảng đen với ký hiệu kỳ dị, chiếc đồng hồ cổ chỉ còn ít phút; cánh cửa gỗ dẫn ra hành lang kính hé mở.

**Ánh sáng & màu sắc:** Ánh sáng vàng ấm từ bục giảng rọi sát lên gương mặt Léa và giáo sư Cassian, làm rõ từng nhịp đổi thay từ sợ hãi sang sự đồng điệu ngầm.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Léa đứng sát bục; nhịp thở cô dịu lại khi chạm ánh mắt trầm lặng của giáo sư.

**Shot 2 (10s · Cận cảnh):** Ngón tay Léa chạm nhẹ vạt áo vest giáo sư; không còn run rẩy hoảng loạn mà thay bằng sự tin cậy và rung động khó giấu. Cassian không lùi.

**Shot 3 (10s · Cận mặt & thoại):**

**Giáo sư Cassian:** "Lúc đầu em đến đây chỉ vì muốn sống. Còn bây giờ thì sao, Léa?"

**Léa:** "Em từng sợ giáo sư... nhưng khi đứng gần thế này, em lại sợ mình phải rời đi."

**Shot 4 (11s · Trung cảnh):** Tiếng chuông đầu của hồi chuông cuối đêm ngân lên. Cassian cầm cuốn sổ điểm, mở cánh cửa gỗ: "Ra hành lang." Các học sinh khác ngồi sững lại, không ai dám nhúc nhích.

**[LỰA CHỌN 4: Giữa hành lang kính, Léa làm gì?]**
* **4A** · Giữ bàn tay trên áo anh, nghiêng đầu thừa nhận rung động thật rồi kéo ve áo anh hôn (cần cờ LÉA CHÂN THẬT: đi 1B hoặc 2A) → `S04_A` — *locked: em vẫn còn đang diễn, chưa dám nói thật*
* **4B** · Thì thầm hỏi vì sao anh vẫn chưa ra tay trước khi chạm vào anh → `S04_B` (đặt cờ `biet_nuong_tay`)
* **4C** · Buông tay áo, lùi lại cúi đầu nhận thua trước hồi chuông cuối → `S04_C`

### S04_A · Hành lang kính vòm rạng sáng — Thừa nhận rồi nụ hôn (40s)
**Bối cảnh & neo không gian:** Hành lang kính vòm cổ điển nhìn ra khu rừng sương mù khi trời bắt đầu hửng sáng, cửa gỗ lớp học mở hé, đèn hành lang vàng nhạt chiếu dọc lối đi.

**Ánh sáng & màu sắc:** Ánh xanh nhạt của bình minh sương mù hòa với sắc vàng ấm của đèn hành lang.

**Shot & góc quay:**

**Shot 1 (8s · Trung cảnh):** **Léa:** "Em không còn diễn nữa, thưa giáo sư. Em rung động thật."

**Shot 2 (11s · Cao trào — Cảnh Kiss):** Léa chủ động tiến sát, khẽ kéo ve áo giáo sư Cassian và trao cho anh một nụ hôn sâu, ấm áp, hoàn toàn tự nguyện; Cassian khựng lại rồi vòng tay ôm nhẹ eo cô, đáp lại trọn vẹn.

**Shot 3 (11s · Cận mặt & thoại ngay sau nụ hôn):** **Giáo sư Cassian** (giọng trầm ấm, ánh mắt xúc động): "Lời nguyền này vốn chỉ tan khi có người thật lòng yêu ta... và ta đã nương tay vì em ngay từ đầu." — **Léa** (mắt ánh lên sự ngỡ ngàng lẫn hạnh phúc): "Vậy bài kiểm tra chết chóc đó... chỉ là cái cớ để giáo sư giữ em ở lại sao?"

**Shot 4 (10s · Lia máy ngang):** Vết nứt đen trên cổ tay Cassian rạn ra, vỡ thành những mảnh sáng nhỏ rồi mờ dần; ánh lạnh trên chiếc đồng hồ phán quyết tan biến.

→ `S05`

### S04_B · Hành lang kính vòm rạng sáng — Hỏi trước, hôn sau (40s)
**Bối cảnh & neo không gian:** Giữ nguyên hành lang kính vòm rạng sáng; Léa đứng đối diện Cassian sát ô cửa kính, đèn hành lang vàng nhạt.

**Ánh sáng & màu sắc:** Ánh xanh bình minh hòa với vàng ấm; Cassian đứng ngược sáng nên gương mặt chìm nửa tối.

**Shot & góc quay:**

**Shot 1 (9s · Cận mặt & thoại):** **Léa** (thì thầm): "Chuông cuối sắp dứt rồi mà giáo sư vẫn chưa ra tay. Vì sao?"

**Shot 2 (11s · Cận mặt & thoại):** **Giáo sư Cassian** (giọng khàn, kéo tay áo lộ vết nứt đen): "Lời nguyền này chỉ tan khi có người thật lòng yêu ta... và ta đã nương tay vì em ngay từ đầu. Mỗi lần ta trì hoãn, nó lại ăn vào ta thêm một chút."

**Shot 3 (11s · Cao trào — Cảnh Kiss):** Léa kéo nhẹ ve áo anh và trao nụ hôn sâu, ấm áp, hoàn toàn tự nguyện; Cassian khựng lại rồi ôm nhẹ eo cô đáp lại, vết nứt đen trên cổ tay anh bắt đầu rạn.

**Shot 4 (9s · Lia máy ngang):** **Léa** (mắt ánh lên sự ngỡ ngàng lẫn hạnh phúc): "Vậy bài kiểm tra chết chóc đó... chỉ là cái cớ để giáo sư giữ em ở lại sao?" Ánh lạnh trên chiếc đồng hồ phán quyết tan biến.

→ `S05`

### S04_C · Hành lang kính vòm rạng sáng — Hồi chuông cuối (40s)
**Bối cảnh & neo không gian:** Hành lang kính vòm trước bình minh, sương dày hơn, đèn hành lang lập lòe; cửa lớp học phía sau vẫn mở hé.

**Ánh sáng & màu sắc:** Ánh vàng đèn hành lang chớp tắt, xanh sương chuyển xám; vết nứt đen trên tay Cassian phát sáng tối.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Léa buông vạt áo, lùi hai bước, cúi đầu: "Em xin lỗi... em không làm được."

**Shot 2 (11s · Cận cảnh):** Hồi chuông cuối điểm trong lớp học; vết nứt đen lan từ cổ tay lên khuỷu rồi qua vai Cassian, anh nghiến răng chịu đựng.

**Shot 3 (10s · Cận mặt & thoại):** **Giáo sư Cassian** (giọng nghẹn): "Ta không viết tên em, Léa. Ta không thể."

**Shot 4 (10s · Trung cảnh):** Cassian lùi vào bóng tối sau cánh cửa lớp, bóng anh tan dần vào sương; Léa đưa tay ra nhưng không kịp chạm.

→ `S05_C`

### S05 · Hành lang kính vòm — Chuông tan, cả lớp được thả ra (40s)
**Bối cảnh & neo không gian:** Hành lang kính vòm khi ánh bình minh đầu tiên rọi xuống, cửa lớp học mở rộng hết cỡ, tiếng chuông cuối đêm ngân dứt.

**Ánh sáng & màu sắc:** Ánh bình minh vàng nhạt thay dần sắc xanh sương lạnh lẽo.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Các học sinh lục tục bước ra khỏi lớp, còn nguyên mạng sống, ngơ ngác nhìn hai người đứng cạnh nhau bên ô cửa kính vòm.

**Shot 2 (10s · Cận cảnh):** Trên cổ tay Cassian, vết nứt đen chỉ còn một đường mảnh sáng mờ; anh nhìn nó rồi nhìn Léa, như không tin vào mắt mình.

**Shot 3 (10s · Trung cảnh):** Cassian: "Còn một nhịp nữa, Léa. Ta không biết liệu một nụ hôn có đủ khép hẳn nó." — Léa nắm lấy bàn tay có vết nứt.

**Shot 4 (10s · Cận mặt):** Ánh mắt hai người chạm nhau, im lặng trong tiếng chuông vọng cuối.

**[LỰA CHỌN 5: Khép lại đêm dài thế nào?]**
* **5A** · Siết nhẹ tay giáo sư, mỉm cười trao thêm một nụ hôn ngắn đầy trân trọng để khép lời nguyền → `S06_A`
* **5B** · Tựa nhẹ vào vai giáo sư giữa hành lang rạng sáng, cùng anh bước qua cánh cửa mới → `S06_B`

### S05_C · Hành lang đá — Bình minh không có anh (40s)
**Bối cảnh & neo không gian:** Hành lang đá cổ tràn ánh sáng đầu ngày, lan can và cửa lớp gọn gàng; cánh cửa phòng học đóng kín.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt nhưng lạnh, tông xám – vàng nhợt.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Các học sinh được thả ra khỏi lớp, ôm nhau khóc vì sống sót; Léa theo họ như người mất hồn, qua hành lang kính xuống hành lang đá, nắm chặt vạt áo.

**Shot 2 (10s · Cận cảnh):** Chiếc đồng hồ cổ trên bục giảng ngừng chạy; trên bàn giáo sư chỉ còn cuốn sổ điểm khép, không có tên Léa trong đó.

**Shot 3 (10s · Cận mặt & thoại):** **Léa** (thì thầm): "Anh đã chọn em... còn em chỉ biết lùi lại."

**Shot 4 (10s · Toàn cảnh chậm):** Léa đứng bên lan can nhìn khu rừng tan sương; bóng ai đó trên bục giảng trong lớp phía sau đã không còn.

→ `END_HET_GIO`

### S06_A · Hành lang kính vòm — Nụ hôn thứ hai (40s)
**Bối cảnh & neo không gian:** Vẫn hành lang kính vòm, ánh bình minh đầu tiên xuyên qua kính, các học sinh đã khuất sau góc hành lang.

**Ánh sáng & màu sắc:** Ánh vàng bình minh rực lên trên hai bóng người, tông vàng – trắng sương.

**Shot & góc quay:**

**Shot 1 (9s · Cận cảnh):** Léa siết nhẹ bàn tay có vết nứt, đưa lên áp vào má mình.

**Shot 2 (11s · Cận mặt & thoại):** **Léa:** "Lần này không phải để sống sót. Lần này là vì em muốn." — Cassian khẽ cười, lần đầu không giấu.

**Shot 3 (10s · Cao trào — Cảnh Kiss):** Một nụ hôn ngắn, đầy trân trọng; vết nứt đen sáng lên như băng dưới nắng, rung lên từng đợt.

**Shot 4 (10s · Cận cảnh):** Ánh sáng từ vết nứt tản ra thành những hạt nhỏ bay lên trong nắng sớm; hai người nắm tay đi về phía cánh cửa gỗ cuối hành lang, bước ra hành lang đá.

→ `S07`

### S06_B · Hành lang kính vòm — Cùng bước qua cánh cửa mới (40s)
**Bối cảnh & neo không gian:** Vẫn hành lang kính vòm, cuối hành lang là cánh cửa gỗ dẫn ra hành lang đá đầu ngày.

**Ánh sáng & màu sắc:** Ánh bình minh vàng nhạt, đổ dài hai bóng người cạnh nhau.

**Shot & góc quay:**

**Shot 1 (9s · Trung cảnh):** Léa tựa nhẹ vào vai Cassian; anh cứng người một thoáng rồi thả lỏng.

**Shot 2 (11s · Cận mặt & thoại):** **Léa:** "Em không cần gì thêm, chỉ cần đi cùng giáo sư tới hết hành lang này." — **Giáo sư Cassian** (khẽ): "Vậy thì đi."

**Shot 3 (10s · Cận cảnh):** Vết nứt đen trên cổ tay anh không lan thêm nữa, chỉ còn nằm yên như một vết sẹo cũ.

**Shot 4 (10s · Toàn cảnh):** Hai người cùng đẩy cánh cửa gỗ cuối hành lang, bước ra ánh sáng.

→ `S07`

### S07 · Ánh sáng đầu ngày trên hành lang đá — Khi sương mù tan hết (40s)
**Bối cảnh & neo không gian:** Hành lang đá cổ châu Âu nhìn ra khu rừng và sân trường khi sương đêm tan hết dưới ánh sáng đầu ngày, lan can và cửa lớp gọn gàng.

**Ánh sáng & màu sắc:** Ánh nắng ban mai vàng nhạt dịu dàng thay thế sắc lạnh u ám của đêm thử thách, khép lại bằng sự ấm áp và gắn kết thật sự.

**Shot & góc quay:**

**Shot 1 (10s · Toàn cảnh):** Ánh sáng đầu ngày chiếu xuyên qua khung cửa hành lang; Léa và giáo sư Cassian cùng đứng bên lan can, thần thái nhẹ nhõm và ấm áp.

**Shot 2 (10s · Trung cảnh):** Giáo sư Cassian khẽ đặt tay lên tay Léa; cô mỉm cười dịu dàng, trọn vẹn niềm tin.

**Shot 3 (10s · Cận cảnh):** Ánh mắt rạng rỡ, chân thành của Léa nhìn sang giáo sư Cassian; trên cổ tay anh, vết nứt đen đã mờ đi.

**Shot 4 (10s · Toàn cảnh chậm):** Khung hình giữ ổn định trong ánh sáng buổi sớm yên bình.

→ `Kiểm tra` (xem sơ đồ)

### CÁC KẾT CỤC

#### END_NU_HON_GIAI_NGUYEN · ENDING 1 – Nụ Hôn Giải Nguyền *(True)*
**Điều kiện:** đủ cả hai cờ `lea_chan_that` (1B hoặc 2A) và `biet_nuong_tay` (2B, 3A hoặc 4B), và chọn 5A ở LỰA CHỌN 5.
Tình cảm chân thành và nụ hôn thứ hai hóa giải hẳn lời nguyền của Thần Chết; vết nứt đen biến mất, đưa cả hai bước sang cuộc sống mới.

**Thoại kết:** **Giáo sư:** "Từ khoảnh khắc em dám bước qua nỗi sợ để chạm vào ta, bóng tối không còn quyền giữ em nữa." — **Nữ chính:** "Vậy thì từ hôm nay... em sẽ là người giữ giáo sư ở lại."

**Lời dẫn (VO / Dòng kết):** "Có những nụ hôn không chỉ làm tan chảy lớp băng ngàn năm, mà còn trả lại nhịp thở cho một linh hồn tưởng đã quên cách yêu."

*Chơi lại:* từ LỰA CHỌN 5 chọn 5B, hoặc từ LỰA CHỌN 1–4 để xem cách khác gom đủ hai cờ.

#### END_KHONG_CON_SO_HAI · ENDING 2 – Không Còn Sợ Hãi *(Bittersweet)*
**Điều kiện:** đi qua nụ hôn đầu (4A hoặc 4B) nhưng thiếu một cờ hoặc chọn 5B (tức là mọi trường hợp còn lại sau S05, không phải 5A với đủ 2 cờ).
Từ nỗi sợ bị ép buộc sinh tồn đến tình yêu thật sự, Léa ở lại bên giáo sư trong ánh bình minh đầu tiên. Vết nứt đen trên cổ tay anh chỉ còn một đường mảnh — lời nguyền chưa tan hẳn, nhưng không ai còn sợ nó.

**Thoại kết:** **Nữ chính:** "Em từng bước tới đây để xin một mạng sống... nhưng lại tìm thấy lý do để sống thật lòng."

**Lời dẫn (VO / Dòng kết):** "Khi nỗi sợ bị ép buộc nhường chỗ cho sự rung động tự nguyện, ranh giới sinh tử khép lại bằng một bình minh chưa từng có."

*Chơi lại:* từ LỰA CHỌN 5 chọn 5A khi đã đủ 2 cờ (ví dụ 1B rồi 3A) để thấy lời nguyền tan hẳn.

#### END_HET_GIO · ENDING 3 – Hết Giờ *(Bad)*
**Điều kiện:** chọn 4C ở LỰA CHỌN 4.
Léa sống sót, tên cô không bị viết vào sổ — nhưng Cassian đã trả giá bằng chính mình, tan vào sương khi chuông cuối điểm. Cô đứng giữa bình minh rực sáng, bàn tay vẫn còn đưa ra trước khoảng trống anh để lại.

**Lời dẫn (VO / Dòng kết):** "Có những đêm, chỉ một nhịp do dự là đủ để một người phải gánh thay toàn bộ lời nguyền."

*Chơi lại:* từ LỰA CHỌN 4 chọn 4A hoặc 4B.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Đặt 2 cờ `lea_chan_that` (1B, 2A) và `biet_nuong_tay` (2B, 3A, 4B), đọc ở 4A và ô Kiểm tra cuối; `S02_A`/`S02_B` thành hai cảnh thật sự khác nhau (bị bóc mặt nạ vs mong manh) thay vì chỉ ghi chú rồi hội tụ.
* Thêm lựa chọn 2 (nhánh A) và lựa chọn 3 (nhánh B) có hệ quả; lựa chọn 2 gốc (2A thừa nhận / 2B dò hỏi) được dời thành LỰA CHỌN 4, kèm 4C (bad) để chắc chắn mọi tổ hợp cờ còn ≥ 2 nút mở (kết hợp cờ có thể gặp: {chân thật}, {nương tay}, {cả hai}).
* Gài trước đạo cụ: vết nứt đen trên cổ tay Cassian xuất hiện từ S01, lan thêm ở S02_A/S02_B và là bằng chứng của lời thú nhận ở S04; ghế trống của học sinh bị gạch tên ở S01 để bài sát hạch có giá thật.
* Sửa mâu thuẫn thứ tự lời thú nhận: `S04_A` (thừa nhận → hôn → thú nhận) và `S04_B` (hỏi → thú nhận → hôn) tách thành hai cảnh riêng, mỗi cảnh một thứ tự rõ ràng.
* Nhất quán địa điểm: bỏ chữ "phòng thí nghiệm", chỉ còn "phòng học"; các học sinh cùng lớp xuất hiện ở S01 và được thả ra ở S05 (không còn là nhân vật thừa).
* Thêm cảnh hệ quả cho từng lựa chọn đặt cờ: `S02_A1` (2A thú nhận nỗi sợ), `S02_A2` (2B vết nứt và câu hỏi nguy hiểm), `S02_B2` (3A câu hỏi anh không đáp); thêm `S06_A` (nụ hôn thứ hai) và `S06_B` (cùng bước qua cánh cửa) để 5A/5B mỗi bên có cảnh riêng rồi nhập vào `S07`.
* Cảnh S04 gốc tách thành `S05` (chuông tan, chung cho nhánh nụ hôn) và `S07` (hành lang đá, đổi tên từ S06) để lựa chọn 3A/3B gốc (siết tay hôn / tựa vai) thành LỰA CHỌN 5 có hệ quả rõ rệt; kết cục được gán điều kiện thay vì "bản gốc chưa ghi".
* Thêm kết cục phụ `END_HET_GIO` (Bad) nối từ 4C; thêm loại kết (True/Bittersweet/Bad), điểm chơi lại cho cả ba kết.
* Bỏ khối "Prompt AI"; mỗi cảnh ≈ 40s thay vì 25s; "đồng hồ" chỉ còn là chi tiết truyện (chuông cuối đêm), không phải đếm ngược để chọn.

**Sửa logic (vòng kiểm tra):**
* `S01`: gài sẵn cuốn sổ điểm trên bàn giáo sư (trước đó chỉ xuất hiện ở `S02_A2`); `S03` bỏ chữ "khép sổ" (tuyến 2B đã khép ở `S02_A2`).
* `S02_A2`, `S02_B2`, `S06_B`: đổi "thầy" thành "giáo sư" cho khớp cách xưng hô cả truyện.
* `S04_B`: bỏ "thời gian đã hết từ lâu" (chuông cuối chưa dứt, `S05` mới ngân dứt).
* `S05_C`: thêm cầu nối Léa theo đám học sinh từ hành lang kính sang hành lang đá (bối cảnh C).
* `S06_A`: thêm cầu nối cùng đi qua cánh cửa gỗ sang hành lang đá để nối `S07` (trước đó `S06_B` có, `S06_A` không).
* Thẻ tập "Cờ là gì?": nói rõ vì sao tuyến 4A không tự đặt cờ BIẾT ANH NƯƠNG TAY dù Cassian tự thú ở `S04_A` (tự thú ≠ tự nhìn ra/hỏi ra).

**Thời lượng ước tính** (cảnh ≈ 40s, kết ≈ 22s): ngắn nhất ≈ 222s (S01, S02_B, S03, S04_C, S05_C → `END_HET_GIO`, chọn 1B rồi 3B) · trung vị ≈ 302s (S01, S02_B, S03, S04_A/B, S05, S06_x, S07 → kết, đường 1B + 3B) · dài nhất ≈ 342s (thêm một cảnh hệ quả ở S02, qua S06_x và S07).

**Số liệu:** 15 cảnh (S01, S02_A, S02_A1, S02_A2, S02_B, S02_B2, S03, S04_A, S04_B, S04_C, S05, S05_C, S06_A, S06_B, S07) + 3 kết cục = **18** (không tính ô kiểm tra); 5 lựa chọn (mỗi đường 4–5 lựa chọn), 2 cờ.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 — 3B không đặt cờ nên chỉ là phiên bản "im lặng" của 3A; người chơi nên thấy hậu quả rõ hơn ở S03.

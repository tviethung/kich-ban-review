# KỊCH BẢN PHÂN NHÁNH — BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — PHẦN 3: GIẢ NGẤT

> Bản kịch bản game `GM79` (`kich-ban-game/79_bach_tuyet_phan_3_gia_ngat`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *SNOW WHITE: NO LONGER SLEEPING - PART 3: PLAYING DEAD*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Cổ tích đen – Bí ẩn – Kinh dị tiết chế · Âu-Mỹ · vương quốc hư cấu Elderwyn · rừng già, căn nhà bảy giường, hầm quan tài, tháp Gương · 3 ngày tới đêm trăng tròn thứ ba

**Cơ chế:** kịch bản game GM79 · 7 cảnh, 3 kết cục, 2 lựa chọn · 1 cờ: `dao_tho_san` · 1 lượt chơi 117–146s (trung vị 118s)

**Cấu trúc:** Bạch Tuyết giả vờ ngất trong căn nhà bảy giường và nằm im nghe hết: Gương, quan tài kính, đêm trăng tròn, và kẻ đã giết cha cô.

> Thợ săn tha Bạch Tuyết bằng tim nai. Cô chạy vào căn nhà của bảy người lùn, những người biết tên cô và ngửi thấy máu cô. Hoàng hậu muốn tim cô, bảy người muốn máu cô để giải nguyền, còn Gương đã chọn một hiệp sĩ để hút sức mạnh của cô vào đêm trăng tròn thứ ba.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `dao_tho_san` | Bạn không có cách nào gọi người bên ngoài khu rừng. |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Nằm im nghe hết"]
    S01 --> C1{"LỰA CHỌN 1: Nằm im nghe hết"}
    C1 -->|"1A · Hất chăn ra, ngồi dậy đối chất"| S04_MAC_CA
    C1 -->|"1B · Siết con dao dưới chăn: giả vờ tiếp, nhờ Pip mang dao đi gọi thợ săn (cần cờ DAO_THO_SAN: đi (chưa có lựa chọn đặt cờ))"| S04_KE_HOACH
    C1 -->|"1C · Chờ lửa tàn, lén bỏ chạy trong đêm"| S04_BA_PHIA
    S04_MAC_CA["S04_MAC_CA · Ra điều kiện"]
    S04_MAC_CA --> S05_SU_THAT
    S04_KE_HOACH["S04_KE_HOACH · Con dao đi gọi thợ săn"]
    S04_KE_HOACH --> S05_PHA
    S04_BA_PHIA["S04_BA_PHIA · Ba phía"]
    S04_BA_PHIA --> C2{"LỰA CHỌN 2: Ba phía"}
    C2 -->|"2A · Cắn mặt đỏ, tự chọn giấc ngủ"| S05_LOI_HUA
    C2 -->|"2B · Ném táo, quay về đối mặt"| S04_MAC_CA
    S05_SU_THAT["S05_SU_THAT · Kẻ giết vua"]
    S05_SU_THAT --> END_THUONG_LUONG
    S05_PHA["S05_PHA · Hai tiếng vỡ, một nhịp"]
    S05_PHA --> END_PHA_HUY
    S05_LOI_HUA["S05_LOI_HUA · Lời hứa của giấc ngủ"]
    S05_LOI_HUA --> END_CHON_NGU
    END_THUONG_LUONG(["SPECIAL ENDING · Thương lượng với quỷ"])
    END_PHA_HUY(["SPECIAL ENDING · Phá hủy từ bên trong"])
    END_CHON_NGU(["SPECIAL ENDING · Bạch Tuyết chọn ngủ"])
```

### Tuyến nhân vật
* **Snow:** Bạch Tuyết (Snow) — 18 tuổi, con gái hoàng hậu Eleanor đã mất, mang máu tuyết; ai cũng muốn máu hoặc tim cô
* **Morwen:** Hoàng hậu Morwen — dáng 35, thật hơn trăm tuổi; giữ tuổi trẻ bằng tim các cô gái dòng Eleanor; đồng tử co thành hình thoi khi giận
* **Garrick:** Garrick — thợ săn ~40 của lâu đài; tha Bạch Tuyết bằng tim nai, con gái ông bị Hoàng hậu bắt làm con tin
* **Aldric:** Aldric — người lùn đứng đầu, từng là đội trưởng cận vệ của vua; theo lệnh Morwen đã giết vua cha; giữ chìa hầm
* **Pip:** Pip — người lùn trẻ nhất, câm vì vết sẹo rune bạc ở cổ; chỉ nói bằng chữ than; thương Bạch Tuyết
* **Cedric:** Hiệp sĩ Cedric — kẻ được Gương chọn; không bao giờ lộ mặt (mũ giáp bạc kín), hút sức mạnh máu tuyết qua phong ấn
* **Mirror:** Gương thần — gương của dòng họ Eleanor; mặt một ông già bằng sương trên mặt kính; sống nhờ một vật chủ

**Chủ đề:** Ai cũng muốn một phần của cô; tự do nào cũng phải trả bằng máu, niềm tin hoặc mạng của người khác.

---

### S01 · Nằm im nghe hết · 33s

*Giả vờ ngất · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Chạng vạng: hai người lùn không tên đỡ Bạch Tuyết lên hai giường nhỏ kê sát nhau; Pip kéo chăn xám nâu cho cô. Tối, bóng bảy người chụm đầu quanh lò in trên vách. ALDRIC (hạ giọng): 'Hai đêm nữa trăng tròn. Gương và quan tài là hai nửa của một phong ấn. Phải đặt nàng vào; nàng mà tự nằm thì không ai mở được.' Câu hỏi của một người lùn không tên được gộp vào lời Aldric: 'Kẻ nào tới đòi nàng như vua năm ấy? Lần trước, tay ta không run.' Mi mắt cô giật nhẹ. Pip thấy, ngoái về phía lò rồi kéo chăn che kín mặt cô khỏi tầm mắt cả nhóm. LỰA CHỌN 8.

**S01_A** (5s) — Chạng vạng: hai người lùn trùm mũ, quay lưng, đặt Bạch Tuyết mềm oặt lên hai giường nhỏ kê sát nhau dọc tường trái. Pip kéo tấm chăn len xám nâu lên tới cằm cô, ngón tay đen than dừng trên mép chăn một nhịp.

**S01_B** (9s) — Bóng bảy người lùn chụm đầu quanh lò in lớn trên vách gỗ, không thấy mặt ai. Bạch Tuyết nằm trên hai giường kê sát, mắt hé, nghe.

**ALDRIC (VO, HẠ GIỌNG):** "Hai đêm nữa trăng tròn. Gương và quan tài là hai nửa của một phong ấn."

**S01_C** (8s) — Aldric ngồi thấp bên lò, ánh lửa hằn vết sẹo ngang lông mày, chìa sắt bên đai; ông nói nhỏ về phía nhóm người ngoài khung phải, mắt liếc về phía giường.

**ALDRIC:** "Phải đặt nàng vào. Nàng mà tự nằm thì không ai mở được."

**S01_D** (11s) — Cận Aldric: bàn tay nhỏ đeo nhẫn ấn vàng từ từ siết thành nắm đấm trên đầu gối, mắt xanh nhạt cứng lạnh. Sát mặt Bạch Tuyết trên gối: mi mắt khép giật nhẹ một lần. Pip ngoái về phía lò, kéo chăn trùm kín mặt cô, che cô khỏi tầm mắt cả nhóm.

**ALDRIC:** "Kẻ nào tới đòi nàng sẽ chết như vua. Tay ta đã không run."

**[LỰA CHỌN 1]**
* **1A (Hất chăn ra, ngồi dậy đối chất)** → `S04_MAC_CA`
* **1B (Siết con dao dưới chăn: giả vờ tiếp, nhờ Pip mang dao đi gọi thợ săn)** → `S04_KE_HOACH` *(cần cờ DAO_THO_SAN: đi (chưa có lựa chọn đặt cờ))* · khi bị khóa: Bạn không có cách nào gọi người bên ngoài khu rừng.
* **1C (Chờ lửa tàn, lén bỏ chạy trong đêm)** → `S04_BA_PHIA`

### S04_MAC_CA · Ra điều kiện · 28s

*Ngồi dậy đối chất / Ném táo, quay về đối mặt: Từ `S01`, `S04_BA_PHIA`*

> Bạch Tuyết đứng giữa nhà, tóc rối, áo choàng trên vai, tay không. Bảy người im bặt. BẠCH TUYẾT: 'Ta đã nghe hết.' Cô đặt một chén gỗ trống giữa bàn: 'Mỗi tháng một ít máu, tự nguyện. Đổi lại: các người bảo vệ ta, và sự thật về cha ta.' Aldric nhìn cái chén rất lâu, rồi tháo chìa sắt khỏi đai, chìa về phía cô ngang qua cửa hầm. ALDRIC: 'Sự thật nằm dưới sàn. Xuống đi.' (Cảnh giao tuyến 8A / 9B: mở khi cô đã đứng giữa nhà, không chăn, không táo.)

**S04_MAC_CA_A** (6s) — Bạch Tuyết đứng một mình giữa gian nhà cạnh bàn thấp, áo choàng đỏ rượu, tóc đen rối, tay không, nhìn về phía lò. Góc ngược qua bàn: Aldric đứng bên lò, sáu người lùn trùm mũ đứng sững quanh ông, mặt chìm trong bóng.

**BẠCH TUYẾT:** "Ta đã nghe hết."

**S04_MAC_CA_B** (10s) — Bạch Tuyết đặt chén gỗ trống giữa bàn giữa bảy cái bát nhỏ, vừa nói vừa nhìn về phía lò. Bàn tay cô (vết xước cổ tay) buông chén gỗ trống giữa bàn. Aldric ở đầu bàn bên phải nhìn chằm chằm cái chén rất lâu, quai hàm nghiến dưới bộ râu bạc.

**BẠCH TUYẾT:** "Mỗi tháng một ít máu, tự nguyện. Đổi lại: các người bảo vệ ta, và sự thật về cha ta."

**S04_MAC_CA_C** (5s) — Bàn tay đeo nhẫn ấn vàng tháo chìa sắt khỏi đai cạnh mép giáp gỉ.

**S04_MAC_CA_D** (7s) — Hai người hai bên cửa hầm có vòng sắt: Aldric chìa chìa khóa sắt về phía Bạch Tuyết; cô nhìn từ chìa khóa xuống cửa hầm.

**ALDRIC:** "Sự thật nằm dưới hầm. Xuống đi."

*Cầm chìa, xuống hầm → `S05_SU_THAT`*

### S04_KE_HOACH · Con dao đi gọi thợ săn · 31s

*Siết con dao dưới chăn: Từ `S01`*

> Sáng ngày 2, Bạch Tuyết 'tỉnh lại', mỉm cười yếu ớt với Aldric: 'Tôi sẽ giúp các người.' Lúc chỉ còn hai người, cô dúi con dao của Garrick vào tay Pip: 'Cây sồi có dấu móc câu.' Đêm 2: Pip cắm con dao vào thân sồi ngay dưới dấu móc câu. Garrick bước ra từ bóng tối, nhận ra con dao của mình. Pip đưa ông một mảnh vỏ cây bạch dương viết than: 'TRĂNG TRÒN. GƯƠNG VÀ QUAN TÀI. CÙNG LÚC.' (EN trên đạo cụ: 'FULL MOON. MIRROR AND COFFIN. TOGETHER.'; Bạch Tuyết đọc lên bằng VO.) Garrick rút dao, gật đầu.

**S04_KE_HOACH_A** (6s) — Sáng: Bạch Tuyết chống khuỷu tay trên hai giường kê sát, mỉm cười yếu ớt nói với Aldric; ông đứng bên giường, nhìn cô dò xét.

**BẠCH TUYẾT:** "Tôi sẽ giúp các người."

**S04_KE_HOACH_B** (7s) — Gian nhà vắng, cạnh giường cuối: Bạch Tuyết cúi ngang tầm Pip, dúi con dao săn vào tay anh, nói khẽ; Pip liếc ra cửa. Bàn tay cô gập những ngón tay đen than của Pip quanh cán dao quấn da.

**BẠCH TUYẾT:** "Cây sồi có dấu móc câu."

**S04_KE_HOACH_C** (8s) — Đêm: cây sồi rỗng có dấu móc câu, nấm phát quang giữa rễ, không người. Pip dùng cả hai tay cắm con dao vào vỏ sồi ngay dưới dấu móc câu, ngoái nhìn vào bóng tối. Con dao cắm trên thân sồi dưới dấu móc câu, cán còn rung, không thấy tay.

**S04_KE_HOACH_D** (10s) — Garrick bước ra từ sau cây sồi, mắt dừng ở con dao cắm trên vỏ cây, nhận ra; Pip lùi một bước. Ngón tay đen than của Pip giơ mảnh vỏ bạch dương viết than; bàn tay to thô của Garrick nhận lấy. Garrick rút dao khỏi thân sồi, mảnh vỏ cây gập trong nắm tay kia, gật đầu một lần về phía Pip.

**BẠCH TUYẾT (VO, ĐỌC CHỮ TRÊN VỎ CÂY):** "Trăng tròn. Gương và quan tài. Cùng lúc."

*Chờ đêm trăng tròn → `S05_PHA`*

### S04_BA_PHIA · Ba phía · 29s

*Chờ lửa tàn, lén bỏ chạy trong đêm: Từ `S01`*

> Đêm 1. Bạch Tuyết chạy qua rừng nấm phát quang. Sau lưng là đèn lồng của bảy người lùn, xa xa là tiếng tù và của một hiệp sĩ đang tới. BẠCH TUYẾT (VO): 'Sau lưng, bảy kẻ canh giữ. Phía trước, một chủ nhân mới.' Trên một rễ cây, bà lão ngồi chờ, giỏ táo đặt trên đùi. BÀ LÃO: 'Con chạy đi đâu?' Cô cầm lấy quả táo hai mặt. BẠCH TUYẾT: 'Ai cũng muốn một thứ của ta. Mặt nào làm ta ngủ?' BÀ LÃO (mỉm cười, nói thật): 'Mặt đỏ.' LỰA CHỌN 9. (Cô mang ủng, không chạy chân trần.)

**S04_BA_PHIA_A** (8s) — Bạch Tuyết chạy qua rừng đêm nấm phát quang, áo choàng đỏ rượu, ngoái lại. Ba chiếc đèn lồng lắc lư xa giữa các thân cây, người lùn trùm mũ quay lưng, nấm phát quang tiền cảnh.

**BẠCH TUYẾT (VO):** "Sau lưng, bảy kẻ canh giữ. Phía trước, một chủ nhân mới."

**S04_BA_PHIA_B** (6s) — Bà lão trùm khăn xám ngồi trên rễ cây to, giỏ liễu trên đùi, quả táo hai mặt nằm trên cùng; đôi mắt xanh xám bắt ánh nấm. Bạch Tuyết khựng lại trên lối mòn, hơi thở trắng, mũ trùm rơi ra sau, mắt dán vào bà lão.

**BÀ LÃO:** "Con chạy đi đâu?"

**S04_BA_PHIA_C** (10s) — Bạch Tuyết cầm quả táo hai mặt giơ lên giữa hai người, hỏi thẳng. Bàn tay cô xoay quả táo: mặt đỏ bóng rồi mặt hồng nhạt. Cận gương mặt nhăn nheo dưới khăn xám, nụ cười mỏng chậm rãi; đôi mắt xanh xám không hề già.

**BẠCH TUYẾT:** "Ai cũng muốn một thứ của ta. Mặt nào làm ta ngủ?"

**S04_BA_PHIA_D** (5s) — Bà lão nghiêng người về trước, giỏ táo trên đùi, mỉm cười trả lời thật.

**BÀ LÃO (MỈM CƯỜI, NÓI THẬT):** "Mặt đỏ."

**[LỰA CHỌN 2]**
* **2A (Cắn mặt đỏ, tự chọn giấc ngủ)** → `S05_LOI_HUA`
* **2B (Ném táo, quay về đối mặt)** → `S04_MAC_CA`

### S05_SU_THAT · Kẻ giết vua · 31s

*Cầm chìa, xuống hầm: Từ `S04_MAC_CA`*

> Đèn lồng soi vào hốc sâu: những quan tài kính mờ, bóng các cô gái tóc đen, lõi táo khô. BẠCH TUYẾT (VO): 'Cô nào cũng giống ta.' Aldric đứng trước quan tài gần cửa hốc nhất. ALDRIC: 'Cha cô đã đưa bà ta tới với Gương. Ông không chịu giao cô. Nên chính ta giết ông.' Bạch Tuyết không lùi. Cô đặt chén gỗ lên nắp quan tài mờ; trong chén dâng lên một ánh đỏ (không thấy thao tác gây thương). Aldric quỳ một gối trước cái chén, không phải trước cô.

**S05_SU_THAT_A** (7s) — Đèn lồng soi dần vào hốc sâu: hàng quan tài kính mờ, bóng các cô gái tóc đen, lõi táo khô; không thấy người cầm đèn.

**BẠCH TUYẾT (VO):** "Cô nào cũng giống ta."

**S05_SU_THAT_B** (8s) — Aldric đứng trước quan tài kính mờ gần cửa hốc nhất, đèn lồng đặt trên gờ đá hắt sáng lên mặt; bóng cô gái mờ sau vai ông. Bạch Tuyết ôm chén gỗ trống trước ngực, không lùi, mắt nhìn thẳng Aldric.

**ALDRIC:** "Cha cô đã đưa bà ta tới với Gương. Ông không chịu giao cô..."

**S05_SU_THAT_C** (9s) — Cận Aldric nói thẳng, mắt không chớp, nhẫn ấn vàng lóe trên giáp gỉ. Bạch Tuyết bước lên ngang qua Aldric, đặt chén gỗ trống lên nắp quan tài mờ. Chén gỗ trên nắp kính mờ: một ánh đỏ ấm dâng lên bên trong, không thấy tay, không vết thương.

**ALDRIC:** "...Nên chính ta giết ông."

**S05_SU_THAT_D** (7s) — Aldric quỳ một gối trước cái chén ánh đỏ, mắt nhìn chén chứ không nhìn cô; Bạch Tuyết đứng cạnh nhìn xuống ông.

*Tiếp tục → `END_THUONG_LUONG`*

### S05_PHA · Hai tiếng vỡ, một nhịp · 33s

*Chờ đêm trăng tròn: Từ `S04_KE_HOACH`*

> Đêm trăng tròn thứ ba. Bảy người lùn xách đèn lồng ra bìa rừng đón 'kẻ được Gương chọn'. BẠCH TUYẾT (VO): 'Bảy hiệp sĩ đi đón chủ mới của ta.' Trăng tròn trượt vào giếng trăng; dưới hầm, cô một mình nâng chiếc cuốc sắt cạnh quan tài kính. [Cắt song song] Garrick đạp tung cửa Phòng Gương, Hoàng hậu quay phắt lại. GƯƠNG: 'Không. Không phải cùng lúc.' Lưỡi cuốc bổ xuống nắp quan tài, cán dao đập vào mặt Gương: hai tiếng vỡ trùng đúng một nhịp. Mặt người già tan thành sương; Hoàng hậu già đi trong vài hơi thở, gục bên khung Gương trống. Dưới hầm chỉ còn khung sắt và mảnh kính vỡ dưới ánh trăng.

**S05_PHA_A** (9s) — Bên ngoài căn nhà, đêm trăng tròn: bảy người lùn trùm mũ xách đèn lồng nối nhau đi về bìa rừng, quay lưng. Nhìn thẳng lên giếng trăng: trăng tròn trượt vào vòng trời, không quan tài, không người. Dưới hầm, Bạch Tuyết một mình cạnh quan tài kính trống đóng nắp, nâng chiếc cuốc sắt cán gỗ lên vai bằng hai tay.

**BẠCH TUYẾT (VO):** "Bảy hiệp sĩ đi đón chủ mới của ta."

**S05_PHA_B** (6s) — Phòng Gương: cửa gỗ sồi bật tung, Garrick ở ngưỡng cửa với con dao trở cán trong nắm tay; Hoàng hậu quay phắt lại trước Gương.

**S05_PHA_C** (8s) — Mặt người già bằng sương trên kính Gương, bất động, môi khép. Lưỡi cuốc trong tay Bạch Tuyết bổ xuống nắp quan tài kính; nắp vỡ tung thành mảnh. Cùng một nhịp: cán dao trong nắm tay Garrick đập vào mặt kính Gương; kính vỡ bung ra.

**GƯƠNG (VO):** "Không. Không phải cùng lúc..."

**S05_PHA_D** (10s) — Làn sương cuối của mặt người già tan vào không khí; Hoàng hậu khuỵu xuống bên khung Gương trống, da nhăn lại, tóc bạc trắng trong vài hơi thở. Hầm dưới trăng: chỉ còn khung sắt trống trên bệ và mảnh kính dày lấp lánh khắp sàn; Bạch Tuyết đứng giữa, cuốc buông thõng.

*Chờ trời sáng → `END_PHA_HUY`*

### S05_LOI_HUA · Lời hứa của giấc ngủ · 31s

*Cắn mặt đỏ, tự chọn giấc ngủ: Từ `S04_BA_PHIA`*

> BẠCH TUYẾT (với bà lão): 'Không phải ở đây. Và không phải cho bà.' Đèn lồng ập tới; chỗ rễ cây bà lão ngồi đã trống. Bạch Tuyết đi thẳng qua đám người lùn, về nhà, xuống hầm, tự bước vào quan tài kính và nằm ngửa, quả táo trong tay. BẠCH TUYẾT: 'Ta tự nằm. Đừng để ai mở.' Pip quỳ bên quan tài, lắc đầu. Cô cắn vào mặt đỏ. Aldric khép nắp; vòng ký hiệu sáng lên màu trắng, không phải màu đỏ.

**S05_LOI_HUA_A** (5s) — Cận Bạch Tuyết cầm quả táo, nói khẽ và chắc với bà lão ngoài khung; đèn lồng nhấp nhô xa sau lưng.

**BẠCH TUYẾT:** "Không phải ở đây. Và không phải cho bà."

**S05_LOI_HUA_B** (9s) — Đèn lồng của người lùn trùm mũ lắc lư giữa rừng nấm phát quang. Bạch Tuyết đi thẳng giữa ba người lùn xách đèn, không nhìn ai; rễ cây phía sau đã trống. Dưới hầm: Bạch Tuyết tự bước qua thành quan tài kính đang mở nắp trên bệ đá, quả táo trong tay.

**S05_LOI_HUA_C** (7s) — Từ trên cao: Bạch Tuyết nằm ngửa trong quan tài kính mở nắp, tóc đen xõa, hai tay ôm quả táo trên ngực, nói. Pip quỳ bên quan tài, bàn tay đen than đặt lên thành kính, chậm rãi lắc đầu, mắt ướt.

**BẠCH TUYẾT:** "Ta tự nằm. Đừng để ai mở."

**S05_LOI_HUA_D** (10s) — Cận: Bạch Tuyết nằm trong quan tài cắn vào nửa đỏ bóng của quả táo, mắt khép dần. Aldric hạ nắp kính khép lên Bạch Tuyết đang ngủ, quả táo bị cắn mặt đỏ nằm lỏng trong tay cô. Vòng ký hiệu trên nắp quan tài sáng lên từng ký hiệu một, màu trắng tinh.

*Ngủ → `END_CHON_NGU`*

---

### HỆ THỐNG KẾT CỤC

#### END_THUONG_LUONG · SPECIAL ENDING – Thương lượng với quỷ *(Kết phụ)*

TWIST ENDING. Nhiều tháng sau. Bạch Tuyết ngồi đầu bàn, vòng hoa trắng trên tóc, Aldric và sáu người lùn cúi đầu hai bên. Một vết sẹo mảnh nằm trong lòng bàn tay cô. Ngoài khung hình, tiếng khóa cửa vang lên. BẠCH TUYẾT (VO): 'Ta có quyền lực. Nhưng không có chìa khóa.' [Cắt] Phòng Gương, trăng lại tròn. GƯƠNG: 'Nàng đã có bảy hiệp sĩ của mình.' Gợi ý chơi lại: 'Một người ngoài rừng vẫn đang chờ tín hiệu của bạn.'

**END_THUONG_LUONG_A** (8s) — Nhiều tháng sau: Bạch Tuyết ngồi đầu bàn thấp, vòng hoa dại trắng trên tóc; Aldric và sáu người lùn trùm mũ đứng cúi đầu hai bên. Lòng bàn tay trái của cô mở trên mặt bàn, một vết sẹo mảnh đã lành chạy ngang.

**END_THUONG_LUONG_B** (6s) — Cận Bạch Tuyết đội vòng hoa trắng, mắt liếc về cửa chính khi tiếng khóa xoay từ bên ngoài; mặt bất động.

**BẠCH TUYẾT (VO):** "Ta có quyền lực. Nhưng không có chìa khóa."

**END_THUONG_LUONG_C** (11s) — Phòng Gương trống, trăng tròn to trong khung cửa sổ vòm, Gương sáng mờ trên tường sau. Mặt người già bằng sương hiện trên kính Gương, bất động, môi khép.

**GƯƠNG (VO):** "Nàng đã có bảy hiệp sĩ của mình."

*Sau kết cục: ⏪ Về lúc giả ngất (Phần 3) → `S01` · Chơi lại từ Phần 1: một người ngoài rừng vẫn chờ tín hiệu của bạn → tập GM75 · `S01`*

#### END_PHA_HUY · SPECIAL ENDING – Phá hủy từ bên trong *(Kết phụ)*

TRUE ENDING (bittersweet). Sáng, bảy người lùn trở về tuổi thật trên bảy giường nhỏ, tóc bạc, da nhăn. BẠCH TUYẾT (VO): 'Ta phá lời nguyền của họ. Nó trả lại họ trăm năm.' Cô đi từ giường này sang giường kia với bát nước. Pip già nắm tay cô, viết bằng than lên lòng bàn tay cô 'ĐÁNG' (EN trên hình: 'WORTH IT'), rồi buông tay. Hình cuối: bảy nấm mộ ở sân sau, ống khói đã tắt, Bạch Tuyết đứng một mình với chiếc trâm bông tuyết. Chữ trên màn hình (VI): LỜI NGUYỀN ĐÃ VỠ. TỰ DO KHÔNG MIỄN PHÍ. (EN): THE CURSE IS BROKEN. FREEDOM IS NOT FREE. Gợi ý chơi lại: 'Có cách cứu bảy người, nếu bạn chịu mất một phần chính mình.'

**END_PHA_HUY_A** (9s) — Bình minh: bảy giường nhỏ dọc tường, trên mỗi giường một ông lão nhỏ tóc bạc da nhăn; Pip ở giường gần nhất, mắt hé. Bạch Tuyết quỳ bên từng giường với bát nước gỗ, đỡ đầu một ông lão tóc trắng cho uống.

**BẠCH TUYẾT (VO):** "Ta phá lời nguyền của họ. Nó trả lại họ trăm năm."

**END_PHA_HUY_B** (7s) — Bàn tay nhỏ già nua ngón đen than viết bằng mẩu than lên lòng bàn tay cô. Lòng bàn tay cô với chữ than 'WORTH IT'. Bàn tay già nhỏ ngón đen than của Pip từ từ tuột khỏi tay cô, nằm yên trên chăn.

**END_PHA_HUY_C** (11s) — Sân sau buổi sớm xám: bảy nấm mộ nhỏ thẳng hàng, ống khói nguội; Bạch Tuyết đứng một mình cuối hàng, chiếc trâm bông tuyết gỡ khỏi tóc trong tay.

*Sau kết cục: Chơi lại từ đầu (Phần 1) → tập GM75 · `S01`*

#### END_CHON_NGU · SPECIAL ENDING – Bạch Tuyết chọn ngủ *(Kết phụ)*

TWIST ENDING. Trăng tròn rơi vào giếng trăng. Hiệp sĩ mũ bạc áp găng lên phong ấn, nhưng vòng ký hiệu trắng không đổi màu, không ánh sáng nào chảy vào găng. Pip đứng chắn trước quan tài. ALDRIC: 'Nàng đã chọn.' Hiệp sĩ quay đi, bước lên cầu thang. [Cắt] Trăm năm sau: rễ cây xuyên trần hầm, hoa dại phủ miệng giếng trăng, bảy tượng đá nhỏ phủ rêu quỳ quanh quan tài; một tượng nắm mẩu than. Bên trong, cô vẫn ngủ. Chữ trên màn hình (VI): KHÔNG AI CÓ ĐƯỢC NÀNG. KỂ CẢ CHÍNH NÀNG. (EN): NO ONE GETS HER. NOT EVEN HERSELF.

**END_CHON_NGU_A** (8s) — Nhìn thẳng lên giếng trăng: trăng tròn trượt vào vòng trời. Găng thép áp phẳng lên vòng ký hiệu trắng; ký hiệu vẫn trắng, không gì chảy vào găng. Pip dang hai tay nhỏ đứng chắn trước quan tài, quay mặt về phía cầu thang; sau lưng, Bạch Tuyết ngủ dưới nắp kính, vòng ký hiệu trắng.

**END_CHON_NGU_B** (5s) — Aldric quỳ dọc tường hầm dưới trăng, ngước nhìn hiệp sĩ ngoài khung, nói khẽ. Hiệp sĩ mũ giáp bạc kín, áo choàng đỏ, quay lưng khỏi quan tài, bước lên cầu thang đá.

**ALDRIC:** "Nàng đã chọn."

**END_CHON_NGU_C** (12s) — Trăm năm sau: rễ cây xuyên trần, hoa dại tràn miệng giếng trăng, bảy tượng đá rêu quỳ quanh quan tài, một tượng nắm mẩu than; vòng ký hiệu vẫn trắng, cô vẫn ngủ bên trong.

*Sau kết cục: ⏪ Về rừng đêm, trước bà lão: chạy về đối mặt cũng là một lựa chọn → `S04_BA_PHIA` · Chơi lại từ đầu (Phần 1) → tập GM75 · `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

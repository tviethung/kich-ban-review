# KỊCH BẢN PHÂN NHÁNH — BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — TẬP 1: KỂ THẬT

> Bản kịch bản game `GM75` (`kich-ban-game/75_bach_tuyet_khong_con_ngu_ngon`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *SNOW WHITE: NO LONGER SLEEPING - PART 1: THE TRUTH*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Cổ tích đen – Bí ẩn – Kinh dị tiết chế · Âu-Mỹ · vương quốc hư cấu Elderwyn · rừng già, căn nhà bảy giường, hầm quan tài, tháp Gương · 3 ngày tới đêm trăng tròn thứ ba

**Cơ chế:** kịch bản game GM75 · 10 cảnh, 3 kết cục, 4 lựa chọn · 2 cờ: `dao_tho_san`, `biet_luat_tao` · 1 lượt chơi 198–224s (trung vị 211s)

**Cấu trúc:** Thợ săn tha cô bằng một quả tim nai. Bảy người đàn ông lùn biết tên cô, ngửi thấy máu cô, và dưới sàn nhà họ có một quan tài kính vừa khít một cô gái.

> Thợ săn tha Bạch Tuyết bằng tim nai. Cô chạy vào căn nhà của bảy người lùn, những người biết tên cô và ngửi thấy máu cô. Hoàng hậu muốn tim cô, bảy người muốn máu cô để giải nguyền, còn Gương đã chọn một hiệp sĩ để hút sức mạnh của cô vào đêm trăng tròn thứ ba.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `dao_tho_san` | Bạn không có cách nào gọi người bên ngoài khu rừng. |
| `biet_luat_tao` | Bạn chưa biết quả táo có hai mặt. |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Dao kề cổ"]
    S01 --> C1{"LỰA CHỌN 1: Dao kề cổ"}
    C1 -->|"1A · Chạy ngay vào rừng sâu"| S02
    C1 -->|"1B · Giật lấy con dao rồi mới chạy (đặt cờ DAO_THO_SAN)"| S02
    S02["S02 · Ngôi nhà bảy giường"]
    S02 --> C2{"LỰA CHỌN 2: Ngôi nhà bảy giường"}
    C2 -->|"2A · Kể hết: 'Mẹ kế muốn tim tôi. Xin cho tôi ở lại.'"| S03_TIN
    C2 -->|"2B · Giấu thân phận: 'Tôi chỉ là dân làng lạc đường.'"| GM78_S01
    C2 -->|"2C · Giả vờ ngất"| GM79_S01
    S03_TIN["S03_TIN · Hai điều luật"]
    S03_TIN --> C3{"LỰA CHỌN 3: Hai điều luật"}
    C3 -->|"3A · Mở ra đọc dưới ánh lò (đặt cờ BIET_LUAT_TAO)"| S03_TIN_DOC
    C3 -->|"3B · Ném vào lò, giữ lời Aldric"| S04_CUA
    S03_TIN_DOC["S03_TIN_DOC · Mảnh giấy dưới gối"]
    S03_TIN_DOC --> S04_CUA
    S04_CUA["S04_CUA · Bà lão ở cửa sổ tròn"]
    S04_CUA --> C4{"LỰA CHỌN 4: Bà lão ở cửa sổ tròn"}
    C4 -->|"4A · Mở cửa mời bà vào"| S05_TAO_DO
    C4 -->|"4B · Không mở: 'Tôi đã hứa không mở cửa.'"| S05_HAM
    C4 -->|"4C · Hé cửa, nói thẳng mặt nào của quả táo là gì (cần cờ BIET_LUAT_TAO: đi 3A)"| S05_MAT_NHAT
    S05_TAO_DO["S05_TAO_DO · Nước táo đỏ"]
    S05_TAO_DO --> S06_NGHI_THUC
    S05_HAM["S05_HAM · Aldric giữ lời"]
    S05_HAM --> S06_DEM_TRANG
    S05_MAT_NHAT["S05_MAT_NHAT · Mặt nhạt"]
    S05_MAT_NHAT --> END_HOANG_HAU_MOI
    S06_NGHI_THUC["S06_NGHI_THUC · Nghi thức trăng tròn"]
    S06_NGHI_THUC --> END_NGU_BI_PHAN_BOI
    S06_DEM_TRANG["S06_DEM_TRANG · Hoàng hậu thật tới"]
    S06_DEM_TRANG --> END_LIEN_MINH
    GM78_S01(["↪ Sang tập GM78 · S01"])
    GM79_S01(["↪ Sang tập GM79 · S01"])
    END_HOANG_HAU_MOI(["SPECIAL ENDING · Hoàng hậu mới"])
    END_NGU_BI_PHAN_BOI(["SPECIAL ENDING · Giấc ngủ bị phản bội"])
    END_LIEN_MINH(["BITTERSWEET ENDING · Liên minh với người lùn"])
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

### S01 · Dao kề cổ · 31s

*BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Chiều, bìa rừng già. Mũi dao săn kề cổ Bạch Tuyết, lưng cô ép vào thân cây sồi rỗng. Garrick thở dốc, tay run, hạ dao, nhét một bọc vải (tim nai, không thấy máu) vào chiếc hộp gỗ mun rồi đóng nắp. GARRICK: 'Hoàng hậu muốn tim cô. Bà ta sẽ nhận tim nai.' Ông gõ ngón tay lên dấu móc câu khắc trên thân sồi: 'Tôi đi qua cây này mỗi đêm.' Tiếng tù và vọng từ phía lâu đài. Ông xoay cán dao về phía cô: 'Giữ lấy. Cắm nó vào cây này, tôi sẽ tới.' Rồi ông quay lưng, con dao lơi trong tay. LỰA CHỌN 1.

**S01_A** (5s) — Cận mũi dao săn kề cổ trắng của Bạch Tuyết, lưng cô ép vào vỏ sồi; bàn tay Garrick run trên cán dao quấn da.

**BẠCH TUYẾT (VO):** "Thợ săn của Hoàng hậu đã tìm thấy tôi. Dao của ông ta tìm thấy cổ tôi."

**S01_B** (8s) — Garrick hạ dao, mồ hôi trên trán, vừa thở dốc vừa nói khẽ. Cận tay Garrick nhét bọc vải sẫm vào hộp gỗ mun và đóng nắp, không thấy máu.

**GARRICK:** "Hoàng hậu muốn tim cô. Bà ta sẽ nhận tim nai."

**S01_C** (7s) — Garrick gõ hai ngón tay lên dấu móc câu khắc trên thân sồi cạnh đầu Bạch Tuyết, nói khẽ; cô áp lưng vào thân cây, miệng khép. Toàn cảnh bìa rừng: cây sồi rỗng, cột mốc đá, lâu đài xa; tiếng tù và vọng lại.

**GARRICK:** "Tôi đi qua cây này mỗi đêm."

**S01_D** (11s) — Garrick xoay cán dao về phía cô, nói. Garrick quay lưng, con dao lơi trong tay buông thõng, cán quay về phía cô; Bạch Tuyết nhìn theo, miệng khép.

**GARRICK:** "Giữ lấy. Cắm nó vào cây này, tôi sẽ tới."

**[LỰA CHỌN 1]**
* **1A (Chạy ngay vào rừng sâu)** → `S02`
* **1B (Giật lấy con dao rồi mới chạy)** → `S02` *(đặt cờ DAO_THO_SAN)*

### S02 · Ngôi nhà bảy giường · 32s

*Chạy vào rừng sâu: Từ `S01`*

> Bạch Tuyết lao qua cửa một ngôi nhà gỗ thấp, tay siết vạt áo choàng: bảy chiếc giường nhỏ, bảy cái bát, một cửa hầm có vòng sắt giữa sàn. [Cắt] Phòng Gương: Hoàng hậu Morwen nâng nắp hộp gỗ mun, ngón tay cứng lại. GƯƠNG: 'Tim nai. Nàng vẫn sống, và bảy kẻ bị nguyền đang giữ nàng cho ta.' MORWEN: 'Cho ngươi?' [Cắt] Cửa nhà bật mở. Bảy bóng người thấp đứng ngược sáng. Aldric bước lên, tay đặt lên chìa sắt bên đai, mắt dừng ở vết xước trên cổ tay cô. ALDRIC: 'Bạch Tuyết. Chúng ta ngửi thấy máu cô từ ngoài bìa rừng.' LỰA CHỌN 2.

**S02_A** (7s) — Bạch Tuyết lao qua cửa thấp, thở dốc, tay siết vạt áo choàng, miệng khép. Toàn cảnh gian nhà: bảy giường nhỏ, bảy bát gỗ, cửa hầm có vòng sắt giữa sàn; Bạch Tuyết đứng ở cửa, miệng khép.

**S02_B** (9s) — Phòng Gương: Morwen nâng nắp hộp gỗ mun về phía mình, không thấy bên trong; ngón tay cứng lại, miệng khép. Mặt người già bằng sương hiện trong Gương, bất động, môi khép.

**GƯƠNG (VO):** "Tim nai. Nàng vẫn sống, và bảy kẻ bị nguyền đang giữ nàng cho ta."

**S02_C** (5s) — Morwen quay phắt về phía Gương, hỏi hai chữ; đồng tử co lại thành hình thoi.

**MORWEN:** "...Cho ngươi?"

**S02_D** (11s) — Cửa bật mở, bảy bóng thấp ngược sáng; Aldric bước lên đầu, tay đặt lên chìa sắt, nói. Cận cổ tay phải Bạch Tuyết với vết xước, bàn tay siết vạt áo choàng. Bạch Tuyết lùi tới mép bàn thấp, mắt mở to, miệng khép.

**ALDRIC:** "Bạch Tuyết. Chúng ta ngửi thấy máu cô từ ngoài bìa rừng."

**[LỰA CHỌN 2]**
* **2A (Kể hết: "Mẹ kế muốn tim tôi. Xin cho tôi ở lại.")** → `S03_TIN`
* **2B (Giấu thân phận: "Tôi chỉ là dân làng lạc đường.")** → tập GM78 · `S01`
* **2C (Giả vờ ngất)** → tập GM79 · `S01`

### S03_TIN · Hai điều luật · 30s

*Kể hết sự thật: Từ `S02`*

> Bạch Tuyết đã kể hết: mẹ kế muốn tim cô. Aldric nghe xong, đặt hai ngón tay lên bàn. ALDRIC: 'Hai điều. Không mở cửa cho người lạ. Không hỏi về cái hầm.' Pip lặng lẽ kê hai giường nhỏ sát nhau cho cô, đặt một bông hoa dại trắng lên gối. Đêm. Cô nằm hé mắt; trên tường, bóng bảy người chụm đầu quanh lò. ALDRIC (thì thầm, ngoài khung): 'Chỉ cần nàng ở đủ lâu, chúng ta sẽ được tự do.' Cô luồn tay dưới gối: một mảnh giấy gấp, mép đen bụi than. BẠCH TUYẾT (VO): 'Bảy người muốn tôi ở lại. Một người muốn cảnh báo tôi.' LỰA CHỌN 3.

**S03_TIN_A** (9s) — Aldric đặt hai ngón tay lên bàn thấp, nhìn thẳng cô, nói. Pip lặng lẽ kê hai giường nhỏ sát nhau, đặt một bông hoa dại trắng lên gối, miệng khép.

**ALDRIC:** "Hai điều. Không mở cửa cho người lạ. Không hỏi về cái hầm."

**S03_TIN_B** (7s) — Đêm: Bạch Tuyết nằm trên hai giường kê sát, mắt hé, miệng khép. Bóng bảy người chụm đầu quanh lò in trên vách gỗ.

**ALDRIC (THÌ THẦM, VO):** "Chỉ cần nàng ở đủ lâu, chúng ta sẽ được tự do."

**S03_TIN_C** (8s) — Bàn tay Bạch Tuyết luồn dưới gối, mắt cô vẫn nhìn bóng trên tường, miệng khép. Cận ngón tay cô kéo ra một mảnh giấy gấp, mép đen bụi than.

**BẠCH TUYẾT (VO):** "Bảy người muốn tôi ở lại. Một người muốn cảnh báo tôi."

**S03_TIN_D** (6s) — Bạch Tuyết nửa ngồi dậy, mảnh giấy gấp trong tay, nhìn về phía lò lửa sắp tàn, miệng khép.

**[LỰA CHỌN 3]**
* **3A (Mở ra đọc dưới ánh lò)** → `S03_TIN_DOC` *(đặt cờ BIET_LUAT_TAO)*
* **3B (Ném vào lò, giữ lời Aldric)** → `S04_CUA`

### S03_TIN_DOC · Mảnh giấy dưới gối · 13s

*Mở ra đọc dưới ánh lò: Từ `S03_TIN`*

> Bạch Tuyết mở mảnh giấy dưới ánh lò. Nét than nguệch ngoạc. Chữ trên giấy (EN): 'APPLE: RED = SLEEP. PALE = CURSE.' (VI: TÁO: ĐỎ = NGỦ · NHẠT = NGUYỀN). Bên lò, Pip quay mặt đi rất nhanh. BẠCH TUYẾT (VO): 'Có người ở đây biết Hoàng hậu giết người bằng cách nào.'

**S03_TIN_DOC_A** (6s) — Cận mảnh giấy mở ra trong tay cô dưới ánh lò, chữ than.

**S03_TIN_DOC_B** (7s) — Bạch Tuyết ngẩng lên khỏi mảnh giấy, nhìn về phía lò, miệng khép. Bên lò, Pip quay mặt đi rất nhanh, ngón tay đen than giấu vào tay áo, miệng khép.

**BẠCH TUYẾT (VO):** "Có người ở đây biết Hoàng hậu giết người bằng cách nào."

*Tiếp tục → `S04_CUA`*

### S04_CUA · Bà lão ở cửa sổ tròn · 32s

*Sáng ngày 2: Từ `S03_TIN`, `S03_TIN_DOC`*

> Sáng ngày 2. Bảy người vác cuốc ra rừng. ALDRIC (ở cửa): 'Nhớ lời ta.' Cửa khép. Ba tiếng gõ. Ở ô cửa sổ tròn, một bà lão trùm khăn xám; giỏ liễu có quả táo hai mặt, nửa đỏ tươi, nửa đỏ nhạt; bà giơ quả táo lên. Đôi mắt xanh xám ấy không giống mắt người già. BÀ LÃO: 'Bạch Tuyết, con gái của Eleanor. Cho bà xin ngụm nước.' BẠCH TUYẾT (VO): 'Tôi chưa từng nói tên mẹ. Chưa một lần, trong khu rừng này.' LỰA CHỌN 4.

**S04_CUA_A** (7s) — Aldric đứng ở cửa thấp, cuốc trên vai, quay lại nói; sau lưng mấy bóng trùm mũ đi ra rừng. Cửa khép lại; Bạch Tuyết đứng một mình trong nhà, miệng khép.

**ALDRIC:** "Nhớ lời ta."

**S04_CUA_B** (8s) — Ba tiếng gõ: Bạch Tuyết quay phắt về phía cửa sổ tròn, miệng khép. Cận quả táo hai mặt trong giỏ liễu. Qua kính cửa sổ tròn: bà lão khăn xám giơ quả táo nửa đỏ tươi nửa đỏ nhạt; mắt xanh xám sắc lạ, miệng khép.

**S04_CUA_C** (9s) — Bà lão nói qua ô cửa sổ tròn, giọng ngọt, mắt không chớp. Bạch Tuyết đứng sững, tay siết bát gỗ, miệng khép.

**BÀ LÃO:** "Bạch Tuyết, con gái của Eleanor. Cho bà xin ngụm nước."

**S04_CUA_D** (8s) — Bạch Tuyết đứng sát cửa, bàn tay lơ lửng trên then cửa; bóng bà lão in ở ô cửa sổ tròn phía sau, miệng khép.

**BẠCH TUYẾT (VO):** "Tôi chưa từng nói tên mẹ. Chưa một lần, trong khu rừng này."

**[LỰA CHỌN 4]**
* **4A (Mở cửa mời bà vào)** → `S05_TAO_DO`
* **4B (Không mở: "Tôi đã hứa không mở cửa.")** → `S05_HAM`
* **4C (Hé cửa, nói thẳng mặt nào của quả táo là gì)** → `S05_MAT_NHAT` *(cần cờ BIET_LUAT_TAO: đi 3A)* · khi bị khóa: Bạn chưa biết quả táo có hai mặt.

### S05_TAO_DO · Nước táo đỏ · 31s

*Mở cửa mời bà vào: Từ `S04_CUA`*

> Bà lão ngồi bên lò. BÀ LÃO: 'Eleanor thích nhất mặt đỏ.' Bạch Tuyết quay đi rót nước; sau lưng cô, bàn tay nhăn nheo bóp nửa đỏ quả táo trên miệng chén gỗ (không thấy cắn). Cô uống. BẠCH TUYẾT: 'Sao lạnh thế?' Chén gỗ rơi lăn trên sàn. Bà lão đứng thẳng lên, áo choàng nâu tuột khỏi vai để lộ váy nhung đen tím: Hoàng hậu Morwen, tay cầm hộp gỗ mun. MORWEN: 'Trái tim con thuộc về ta.' Tiếng chân bảy người dội về, bà tháo chạy qua cửa sau. [Cắt] Hầm, chạng vạng: Aldric khép nắp quan tài kính trên người Bạch Tuyết đang ngủ dưới giếng trăng. ALDRIC: 'Gương hứa sẽ có người tới.' Vòng ký hiệu trên nắp sáng đỏ.

**S05_TAO_DO_A** (8s) — Bà lão ngồi bên lò, quả táo trong tay, giỏ liễu dưới chân, vừa nói vừa nhìn lưng Bạch Tuyết. Cận bàn tay nhăn nheo siết nửa đỏ quả táo ngay trên miệng chén gỗ; lưng Bạch Tuyết mờ phía sau.

**BÀ LÃO:** "Eleanor thích nhất mặt đỏ."

**S05_TAO_DO_B** (6s) — Bạch Tuyết hạ chén khỏi môi, rùng mình, hỏi khẽ; chén gỗ tuột khỏi tay.

**BẠCH TUYẾT:** "Sao... lạnh thế?"

**S05_TAO_DO_C** (9s) — Bà lão đứng thẳng, áo choàng nâu tuột xuống lộ váy nhung đen tím; Morwen giơ hộp gỗ mun, nói. Bạch Tuyết khuỵu xuống cạnh bàn, mắt khép dần, miệng khép. Tiếng chân bảy người dội về; Morwen tháo chạy qua cửa sau cạnh lò sưởi, miệng khép.

**MORWEN:** "Trái tim con thuộc về ta."

**S05_TAO_DO_D** (8s) — Hầm, chạng vạng: Aldric khép nắp quan tài kính trên người Bạch Tuyết đang ngủ dưới giếng trăng, nói. Vòng ký hiệu trên nắp quan tài sáng đỏ từng rune một.

**ALDRIC:** "Gương hứa sẽ có người tới."

*Đêm trăng tròn thứ ba → `S06_NGHI_THUC`*

### S05_HAM · Aldric giữ lời · 31s

*Không mở cửa: Từ `S04_CUA`*

> Chiều ngày 2. Quả táo nằm nguyên trên bậu cửa sổ. Aldric về, dùng khăn vải bọc nó lại mà không chạm tay, rồi tháo chìa sắt khỏi đai. ALDRIC: 'Cô đã giữ lời. Giờ tới lượt ta.' Hầm: bảy hộp gỗ nhỏ dọc tường, một quan tài kính trống dưới giếng trăng. Đèn lồng soi vào hốc sâu: những quan tài kính mờ, bóng các cô gái tóc đen, lõi táo khô. ALDRIC: 'Người gần cửa là dì cô. Bảy hộp nhỏ kia là của chúng ta.' Ông quỳ một gối, giáp cổ gỉ kêu khẽ. ALDRIC: 'Lần này, chúng ta không giữ cô cho ai cả.'

**S05_HAM_A** (8s) — Aldric bọc quả táo trên bậu cửa sổ bằng khăn vải mà không chạm tay, nói; Bạch Tuyết đứng nhìn, miệng khép. Cận tay Aldric tháo chìa sắt khỏi đai.

**ALDRIC:** "Cô đã giữ lời. Giờ tới lượt ta."

**S05_HAM_B** (6s) — Toàn cảnh hầm: bảy hộp gỗ nhỏ, quan tài kính trống dưới giếng trăng.

**S05_HAM_C** (9s) — Đèn lồng soi vào hốc sâu: quan tài kính mờ, bóng các cô gái tóc đen, lõi táo khô. Gương mặt Bạch Tuyết dưới ánh đèn lồng, nhìn vào hốc, miệng khép.

**ALDRIC (VO):** "Người gần cửa là dì cô. Bảy hộp nhỏ kia là của chúng ta."

**S05_HAM_D** (8s) — Aldric quỳ một gối trước Bạch Tuyết, giáp cổ gỉ kêu khẽ, nói; cô đứng, miệng khép.

**ALDRIC:** "Lần này, chúng ta không giữ cô cho ai cả."

*Nửa đêm → `S06_DEM_TRANG`*

### S05_MAT_NHAT · Mặt nhạt · 35s

*Hé cửa, nói thẳng mặt nào của quả táo là gì: Từ `S04_CUA`*

> Bạch Tuyết hé cửa: 'Mặt đỏ làm người ta ngủ, đúng không... Hoàng hậu?' (lời trong nút chọn). Qua khe cửa, đồng tử bà lão co lại thành hình thoi. Bà đứng thẳng lên, áo choàng nâu tuột xuống lộ váy nhung đen tím, đặt quả táo lên bậc cửa, mặt đỏ xoay về phía cô. MORWEN: 'Mặt đỏ ngọt nhất. Ta để con tự chọn.' Bà lùi về bìa rừng. Hoàng hôn: Bạch Tuyết bước ra, nhặt quả táo, xoay nó lại và cắn vào mặt nhạt. Ánh đỏ chạy dưới da cô, nhưng cô vẫn đứng vững. BẠCH TUYẾT: 'Lần này, ta chọn.' Ở bìa rừng, Hoàng hậu lảo đảo; tóc bà bạc trắng, lưng còng xuống. MORWEN: 'Không... đó là chỗ của ta!'

**S05_MAT_NHAT_A** (9s) — Bên trong: Bạch Tuyết hé cửa một khe hẹp, nói thẳng qua khe. Qua khe cửa: mắt xanh xám của bà lão, đồng tử co lại thành hình thoi, miệng khép. Bà lão đứng thẳng lên trên bậc cửa; áo choàng nâu tuột lộ váy nhung đen tím, miệng khép.

**BẠCH TUYẾT:** "Mặt đỏ làm người ta ngủ, đúng không... Hoàng hậu?"

**S05_MAT_NHAT_B** (8s) — Morwen đặt quả táo lên bậc cửa, mặt đỏ xoay về phía khe cửa, nói. Morwen lùi dần về bìa rừng, quả táo trên bậc cửa ở tiền cảnh, miệng khép.

**MORWEN:** "Mặt đỏ ngọt nhất. Ta để con tự chọn."

**S05_MAT_NHAT_C** (7s) — Hoàng hôn: Bạch Tuyết bước ra, nhặt quả táo, xoay mặt nhạt lên, miệng khép. Cận cô cắn vào mặt nhạt quả táo.

**S05_MAT_NHAT_D** (6s) — Ánh đỏ chạy dưới da cô; cô vẫn đứng vững, quả táo cắn dở mặt nhạt trong tay, nói. Ở bìa rừng, Morwen lảo đảo, tóc bạc trắng, lưng còng xuống, miệng khép.

**BẠCH TUYẾT:** "Lần này, ta chọn."

**S05_MAT_NHAT_E** (5s) — Morwen già đi, tựa thân cây, gào lên.

**MORWEN:** "Không... đó là chỗ của ta!"

*Vài ngày sau → `END_HOANG_HAU_MOI`*

### S06_NGHI_THUC · Nghi thức trăng tròn · 30s

*Đêm trăng tròn thứ ba: Từ `S05_TAO_DO`*

> Đêm trăng tròn thứ ba. Ánh trăng rơi thẳng xuống giếng trăng. Hiệp sĩ Cedric mũ giáp bạc kín mặt, áo choàng đỏ, bước xuống cầu thang; bảy người lùn quỳ dọc tường. Hắn không mở nắp; hắn áp găng sắt lên vòng ký hiệu đỏ. Ánh đỏ chảy ngược lên găng hắn. Bên trong, mắt Bạch Tuyết bật mở, nhưng cô không nhúc nhích được. CEDRIC: 'Gương nói nàng thuộc về kẻ mạnh nhất.' Aldric nhìn xuống hai bàn tay mình: vẫn nhỏ như cũ.

**S06_NGHI_THUC_A** (8s) — Trăng tròn trượt vào miệng giếng trăng, không người. Hiệp sĩ mũ bạc bước xuống bậc cuối; bảy người lùn quỳ dọc tường; quan tài mờ trắng, ký hiệu đỏ.

**S06_NGHI_THUC_B** (6s) — Găng sắt áp lên vòng ký hiệu đỏ, sợi ánh đỏ bị rút lên găng.

**S06_NGHI_THUC_C** (9s) — Qua mặt kính: mắt Bạch Tuyết bật mở, không nhúc nhích được, ánh đỏ rời khỏi cổ tay cô, miệng khép. Vòng ký hiệu trên nắp sáng đỏ từng rune một.

**CEDRIC (VO):** "Gương nói nàng thuộc về kẻ mạnh nhất."

**S06_NGHI_THUC_D** (7s) — Aldric quỳ dọc tường, lật hai bàn tay nhìn: vẫn nhỏ.

*Tiếp tục → `END_NGU_BI_PHAN_BOI`*

### S06_DEM_TRANG · Hoàng hậu thật tới · 30s

*Nửa đêm: Từ `S05_HAM`*

> Nửa đêm. Cửa bật tung. Hoàng hậu Morwen thật, váy nhung đen tím, giơ chiếc hộp gỗ mun mở trống. MORWEN: 'Ta tới lấy thứ của ta.' Một người lùn không tên hắt hơi ra bụi đen. Aldric lao lên trước, một luồng phép quật ông vào lò sưởi. Bạch Tuyết chộp lấy cổ tay Hoàng hậu: ánh đỏ lóe dưới da cô, nếp nhăn lan khắp tay bà. Bà đánh rơi hộp rồi tháo chạy. Bình minh: Aldric nằm trên giường nhỏ, thở yếu, nắm tay cô. ALDRIC: 'Ta... là kẻ đã giết cha cô. Theo lệnh bà ta.'

**S06_DEM_TRANG_A** (7s) — Cửa bật tung; Morwen đứng ở ngưỡng cửa, giơ hộp gỗ mun mở trống, nói. Một người lùn trùm mũ bên lò hắt hơi ra một làn bụi đen.

**MORWEN:** "Ta tới lấy thứ của ta."

**S06_DEM_TRANG_B** (8s) — Aldric lao lên chắn trước, miệng khép. Một luồng phép tím đen quật Aldric bay vào lò sưởi đá, tàn lửa bắn tung. Bạch Tuyết chộp cổ tay Morwen: ánh đỏ lóe dưới da cô, nếp nhăn lan khắp bàn tay bà, cả hai miệng khép.

**S06_DEM_TRANG_C** (5s) — Hộp gỗ mun mở trống rơi xuống sàn; vạt váy nhung lướt ra cửa.

**S06_DEM_TRANG_D** (10s) — Bình minh: Aldric nằm trên giường nhỏ, thở yếu, nắm tay cô, nói. Bạch Tuyết nghe, tay không rút ra, miệng khép.

**ALDRIC:** "Ta... là kẻ đã giết cha cô. Theo lệnh bà ta."

*Tiếp tục → `END_LIEN_MINH`*

---

### HỆ THỐNG KẾT CỤC

#### END_HOANG_HAU_MOI · SPECIAL ENDING – Hoàng hậu mới *(Kết phụ)*

Vài ngày sau. Bạch Tuyết bước vào Phòng Gương, Aldric theo sau. Morwen già co ro bên khung cửa. GƯƠNG: 'Người đẹp nhất.' Trong mặt kính, đồng tử Bạch Tuyết co lại thành hình thoi. Cô không trả lời Gương. Chữ trên màn hình (VI): NGAI VÀNG MỚI. LỜI NGUYỀN CŨ. (EN): NEW THRONE. OLD CURSE. Gợi ý chơi lại: 'Thay chỗ bà ta không phải cách duy nhất.'

**END_HOANG_HAU_MOI_A** (8s) — Bạch Tuyết sải bước vào Phòng Gương, Aldric theo sau một bước, miệng khép. Morwen già co ro bên khung cửa, miệng khép.

**END_HOANG_HAU_MOI_B** (5s) — Mặt Gương già bằng sương, bất động, môi khép.

**GƯƠNG (VO):** "Người đẹp nhất."

**END_HOANG_HAU_MOI_C** (12s) — Trong mặt kính: phản chiếu Bạch Tuyết, đồng tử co lại thành hình thoi; cô không trả lời, miệng khép. Bạch Tuyết đứng trước Gương, im lặng, miệng khép.

*Sau kết cục: ⏪ Về sáng ngày 2: thay chỗ bà ta không phải cách duy nhất → `S04_CUA` · Chơi lại từ đầu → `S01`*

#### END_NGU_BI_PHAN_BOI · SPECIAL ENDING – Giấc ngủ bị phản bội *(Kết phụ)*

Cedric nhấc nắp quan tài, dìu Bạch Tuyết ra như dìu một ngọn đèn. Cô đứng được nhưng không bước theo ý mình: mỗi lần hắn siết găng, ánh đỏ dưới da cô lại chảy về phía hắn. [Cắt] Phòng Gương. MORWEN: 'Ngươi dẫn hắn tới?' GƯƠNG: 'Ta dẫn kẻ mạnh nhất.' Hình cuối: Pip đứng trong gian nhà trống, nhặt quả táo bị bóp dở mặt đỏ trên bàn, siết chặt. Chữ trên màn hình (VI): CỨU RỖI CHỈ LÀ MỘT LỜI NÓI DỐI. (EN): SALVATION IS JUST A LIE. Gợi ý chơi lại: 'Người lạ biết quá nhiều về mẹ bạn.'

**END_NGU_BI_PHAN_BOI_A** (8s) — Cedric nhấc nắp quan tài kính, ánh trăng rơi xuống. Cedric dìu Bạch Tuyết đứng dậy; cô bước như bị kéo, ánh đỏ dưới da cô chảy về găng hắn mỗi lần hắn siết, miệng khép.

**END_NGU_BI_PHAN_BOI_B** (5s) — Phòng Gương: Morwen quay phắt vào Gương, giận dữ, đồng tử hình thoi.

**MORWEN:** "Ngươi dẫn hắn tới?"

**END_NGU_BI_PHAN_BOI_C** (11s) — Mặt Gương già bằng sương, bất động, môi khép. Pip đứng một mình trong gian nhà trống, nhặt quả táo bị bóp dở mặt đỏ trên bàn, siết chặt, miệng khép.

**GƯƠNG (VO):** "Ta dẫn kẻ mạnh nhất."

*Sau kết cục: ⏪ Về sáng ngày 2: người lạ biết quá nhiều về mẹ bạn → `S04_CUA` · Chơi lại từ đầu → `S01`*

#### END_LIEN_MINH · BITTERSWEET ENDING – Liên minh với người lùn *(Bittersweet)*

Bình minh, nấm mộ Aldric sau nhà. Bạch Tuyết nhặt chiếc hộp gỗ mun Hoàng hậu đánh rơi, cầm mẩu than của Pip viết lên nắp: 'I WILL COME.' (VI: TA SẼ ĐẾN.) Sáu người lùn đứng sau cô, cùng nhìn về ngọn tháp đen ở cuối rừng. BẠCH TUYẾT (VO): 'Kẻ giết cha ta đã chết vì ta. Ta vẫn chưa biết có nên tha thứ.' Gợi ý chơi lại: 'Có một mẩu giấy bạn chưa đọc.'

**END_LIEN_MINH_A** (7s) — Bình minh, sân sau: một nấm mộ mới; Bạch Tuyết quỳ bên cạnh, miệng khép.

**END_LIEN_MINH_B** (6s) — Cận bàn tay cô dùng mẩu than viết chữ lên nắp hộp gỗ mun.

**END_LIEN_MINH_C** (12s) — Bạch Tuyết đứng ôm hộp, Pip và năm người lùn trùm mũ đứng sau, miệng khép, nhìn về phía tháp. Từ sau lưng: cô và sáu bóng nhỏ nhìn về ngọn tháp đen xa cuối rừng.

**BẠCH TUYẾT (VO):** "Kẻ giết cha ta đã chết vì ta. Ta vẫn chưa biết có nên tha thứ."

*Sau kết cục: ⏪ Về đêm đầu: có một mẩu giấy bạn chưa đọc → `S03_TIN` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

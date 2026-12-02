# BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — PHẦN 1: KỂ THẬT

| Thẻ phần | |
|---|---|
| Tập game | **GM75** · `kich-ban-game/75_bach_tuyet_khong_con_ngu_ngon/` · 13 hậu kỳ (10 cảnh + 3 kết) |
| Mở đầu | Cảnh chung của cả 3 phần: `S01` (thợ săn) và `S02` (lựa chọn 2). Chọn **2A** thì chơi tiếp Phần 1; **2B** sang Phần 2; **2C** sang Phần 3 |
| Nhân vật | Bạch Tuyết (18) · Hoàng hậu Morwen · thợ săn Garrick · Aldric · Pip · hiệp sĩ Cedric (mũ giáp kín) · Gương thần (mặt sương) — chi tiết ở **Setup tác phẩm** |
| Cờ | `dao_tho_san` (đặt ở 1B, mang sang Phần 2/3) · `biet_luat_tao` (đặt ở 3A, mở 4C) |
| Kết cục | `END_NGU_BI_PHAN_BOI` (Bad) · `END_LIEN_MINH` (Bittersweet) · `END_HOANG_HAU_MOI` (Twist) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Dao kề cổ: Garrick tha Bạch Tuyết, bỏ tim nai vào hộp gỗ mun · cây sồi rỗng có dấu móc câu"] --> C1{"LỰA CHỌN 1: Chạy ngay hay lấy theo con dao?"}
    C1 -->|"1A · Chạy ngay vào rừng sâu"| S2["S02 · B + D · Ngôi nhà bảy giường · Gương: bảy kẻ bị nguyền đang giữ nàng cho ta · Aldric: chúng ta ngửi thấy máu cô"]
    C1 -->|"1B · Cầm lấy con dao rồi mới chạy (đặt cờ DAO THỢ SĂN)"| S2
    S2 --> C2{"LỰA CHỌN 2: Bảy người lạ biết tên cô. Làm gì?"}
    C2 -->|"2A · Kể hết sự thật"| S3T["S03_TIN · B · Đêm đầu: hai điều luật của Aldric · tiếng thì thầm · mảnh giấy dưới gối"]
    C2 -->|"2B · Giấu thân phận (mang theo cờ DAO THỢ SĂN nếu có)"| J2(["↪ SANG PHẦN 2 · LỜI NÓI DỐI"])
    C2 -->|"2C · Giả vờ ngất (mang theo cờ DAO THỢ SĂN nếu có)"| J3(["↪ SANG PHẦN 3 · GIẢ NGẤT"])
    S3T --> C3{"LỰA CHỌN 3: Mảnh giấy dưới gối?"}
    C3 -->|"3A · Mở ra đọc dưới ánh lò (đặt cờ BIẾT LUẬT TÁO)"| S3D["S03_TIN_DOC · B · Chữ than: TÁO ĐỎ = NGỦ, NHẠT = NGUYỀN · Pip quay mặt đi"]
    C3 -->|"3B · Ném vào lò, giữ lời Aldric"| S4C
    S3D --> S4C["S04_CUA · B · Sáng: bảy người đi vắng · bà lão ở cửa sổ tròn gọi đúng tên mẹ cô"]
    S4C --> C4{"LỰA CHỌN 4: Người lạ biết tên mẹ cô?"}
    C4 -->|"4A · Mở cửa mời bà vào"| S5TD["S05_TAO_DO · B → C · Nước táo đỏ trong chén · ngủ · Aldric đặt cô vào quan tài kính"]
    C4 -->|"4B · Không mở cửa"| S5H["S05_HAM · B → C · Aldric giữ lời: mở hầm, các cô gái cũ, lời thề hiệp sĩ"]
    C4 -->|"4C · Hé cửa, nói thẳng mặt nào của quả táo là gì (cần cờ BIẾT LUẬT TÁO: đi 3A)"| S5MN["S05_MAT_NHAT · B · Đồng tử hình thoi · cô chủ động cắn mặt nhạt · Hoàng hậu già đi"]
    S5TD --> S6NT["S06_NGHI_THUC · C · Trăng tròn: hiệp sĩ mũ bạc áp găng lên phong ấn, ánh đỏ rời cô"]
    S6NT --> E_NGU(["BAD ENDING · Giấc Ngủ Bị Phản Bội"])
    S5H --> S6DT["S06_DEM_TRANG · B · Nửa đêm Hoàng hậu thật tới · máu tuyết phản kháng · Aldric gục, thú tội"]
    S6DT --> E_LM(["ENDING · Liên Minh Với Người Lùn"])
    S5MN --> E_HHM(["TWIST ENDING · Hoàng Hậu Mới"])
```

---

### S01 · Bối cảnh A · NGOẠI · RỪNG GIÀ · CHIỀU
**Nhân vật:** Bạch Tuyết, Garrick · **Đạo cụ neo:** dao săn cán gỗ quấn da · Cài trước: cây sồi rỗng có khắc **dấu móc câu**, hộp gỗ mun lót nhung đỏ ở thắt lưng Garrick

Mũi dao kề cổ Bạch Tuyết, lưng cô ép vào thân cây sồi rỗng. Garrick thở dốc, tay run. Ông hạ dao, rút từ bao tải ra một quả tim nai và nhét vào chiếc hộp gỗ mun (không cận chi tiết máu). Tiếng tù và vọng từ phía lâu đài.

GARRICK: "Hoàng hậu muốn tim cô. Bà ta sẽ nhận tim nai."

Ông gõ ngón tay lên dấu móc câu trên thân sồi: "Tôi đi qua cây này mỗi đêm." Ông xoay cán dao về phía cô.

GARRICK: "Giữ lấy. Cắm nó vào cây này, tôi sẽ tới."

**[LỰA CHỌN 1 — Người vừa định giết cô đang quay lưng]**
* **1A (Chạy ngay vào rừng sâu)** → `S02`: cô chạy không ngoái lại, gấu váy mắc gai rách toạc.
* **1B (Cầm lấy con dao rồi mới chạy)** → `S02` · đặt `dao_tho_san`: cô giật con dao, chạy không ngoái lại.

### S02 · Bối cảnh B → D → B · NỘI · NHÀ NGƯỜI LÙN / PHÒNG GƯƠNG · CHẠNG VẠNG
**Nhân vật:** Bạch Tuyết, Aldric · Hoàng hậu (cú xen) · **Đạo cụ neo:** hộp gỗ mun · Cài trước: cửa hầm vòng sắt, chìa khóa sắt trên đai Aldric

Bạch Tuyết lao qua cửa một ngôi nhà gỗ thấp. Bảy chiếc giường nhỏ, bảy cái bát, và một cửa hầm có vòng sắt ngay giữa sàn. [Cắt] Phòng Gương: Hoàng hậu bật nắp hộp gỗ mun, ngón tay cứng lại.

GƯƠNG: "Tim nai. Nàng vẫn sống, và bảy kẻ bị nguyền đang giữ nàng cho ta."
HOÀNG HẬU: "...Cho *ta*?"

[Cắt] Cửa nhà bật mở. Bảy bóng người thấp đứng ngược sáng. Aldric bước lên, tay đặt lên chìa sắt bên đai, mắt dừng ở vết xước trên cổ tay cô.

ALDRIC: "Bạch Tuyết. Chúng ta ngửi thấy máu cô từ ngoài bìa rừng."

**[LỰA CHỌN 2 — Bảy người lạ biết tên cô]**
* **2A (Kể hết sự thật)** → `S03_TIN`: BẠCH TUYẾT: "Mẹ kế muốn tim tôi. Xin cho tôi ở lại."
* **2B (Giấu thân phận)** → **↪ PHẦN 2: LỜI NÓI DỐI** (`S01` của Phần 2, mang theo cờ `dao_tho_san`): BẠCH TUYẾT: "Tôi chỉ là dân làng lạc đường."
* **2C (Giả vờ ngất)** → **↪ PHẦN 3: GIẢ NGẤT** (`S01` của Phần 3, mang theo cờ `dao_tho_san`): mắt cô trợn ngược, cô đổ sụp xuống sàn.

### S03_TIN · Bối cảnh B · NỘI · GIAN CHÍNH · ĐÊM ĐẦU
**Nhân vật:** Bạch Tuyết, Aldric · Pip · **Đạo cụ neo:** mảnh giấy gấp dính bụi than dưới gối

Aldric nghe hết, rồi đặt hai ngón tay lên bàn. Pip lặng lẽ kê hai giường nhỏ sát nhau cho cô, đặt một bông hoa dại trắng lên gối.

ALDRIC: "Hai điều. Không mở cửa cho người lạ. Không hỏi về cái hầm."

Đêm. Cô nằm hé mắt; trên tường, bóng bảy người chụm đầu quanh lò. MỘT GIỌNG THÌ THẦM (ngoài khung): "Chỉ cần nàng ở đủ lâu, chúng ta sẽ được tự do." Cô luồn tay dưới gối: một mảnh giấy gấp, mép đen bụi than.

**[LỰA CHỌN 3 — Ai đó nhét giấy dưới gối cô]**
* **3A (Mở ra đọc dưới ánh lò)** → `S03_TIN_DOC` · đặt `biet_luat_tao`.
* **3B (Ném vào lò, giữ lời Aldric)** → `S04_CUA`: tờ giấy cong lại trong lửa. Trong bóng tối, Aldric khẽ gật đầu.

### S03_TIN_DOC · Bối cảnh B · NỘI · BÊN LÒ SƯỞI · ĐÊM ĐẦU (CẢNH NGẮN ~13s)
**Nhân vật:** Bạch Tuyết · Pip · **Đạo cụ neo:** mảnh giấy dính bụi than (đã mở)

Cô mở mảnh giấy dưới ánh lò. Nét than nguệch ngoạc: **"APPLE: RED = SLEEP. PALE = CURSE."** (VI: TÁO: ĐỎ = NGỦ · NHẠT = NGUYỀN). Bên lò, Pip quay mặt đi rất nhanh.

→ tiếp tục `S04_CUA`.

### S04_CUA · Bối cảnh B · NỘI · GIAN CHÍNH (CỬA SỔ TRÒN) · SÁNG NGÀY 2
**Nhân vật:** Bạch Tuyết, bà lão bán táo (Hoàng hậu cải trang) · **Đạo cụ neo:** quả táo hai mặt (nửa đỏ tươi, nửa đỏ nhạt) trong giỏ liễu

Bảy người vác cuốc ra rừng. Cửa khép. ALDRIC (vọng lại): "Nhớ lời ta." Ba tiếng gõ. Ở ô cửa sổ tròn, một bà lão trùm khăn xám giơ quả táo lên, nửa đỏ tươi, nửa đỏ nhạt. Đôi mắt xanh xám ấy không giống mắt người già.

BÀ LÃO: "Bạch Tuyết, con gái của Eleanor. Cho bà xin ngụm nước."

Bạch Tuyết chưa từng nói tên mẹ với ai trong khu rừng này.

**[LỰA CHỌN 4 — Người lạ biết tên mẹ cô]**
* **4A (Mở cửa mời bà vào)** → `S05_TAO_DO`: bà lão bước qua ngưỡng cửa, dựa giỏ táo vào chân bàn.
* **4B (Không mở cửa)** → `S05_HAM`: BẠCH TUYẾT: "Tôi đã hứa không mở cửa."
* **4C (Hé cửa, nói thẳng mặt nào của quả táo là gì)** → `S05_MAT_NHAT` · *cần* `biet_luat_tao`: BẠCH TUYẾT: "Mặt đỏ làm người ta ngủ, đúng không... Hoàng hậu?"

### S05_TAO_DO · Bối cảnh B → C · NỘI · GIAN CHÍNH → HẦM · SÁNG → CHẠNG VẠNG
**Nhân vật:** Bạch Tuyết, bà lão → Hoàng hậu · Aldric · **Đạo cụ neo:** chén gỗ nước

Bà lão ngồi bên lò, kể Eleanor thích nhất mặt đỏ. Bạch Tuyết để quả táo sang bên, quay đi rót nước. Sau lưng cô, bàn tay nhăn nheo bóp nửa đỏ quả táo vào chén. Cô uống, và chén rơi xuống đất.

BẠCH TUYẾT: "Sao... lạnh thế?"

Bà lão đứng thẳng lên, hết còng lưng, rút chiếc hộp gỗ mun ra: "Trái tim con thuộc về ta." Tiếng chân bảy người dội về, bà tháo chạy qua cửa sau. [Cắt] Hầm: Aldric đặt cô vào quan tài kính dưới giếng trăng, khép nắp. Vòng ký hiệu trên nắp sáng đỏ.

ALDRIC: "Gương hứa sẽ có người tới."

### S06_NGHI_THUC · Bối cảnh C · NỘI · HẦM · ĐÊM TRĂNG TRÒN THỨ BA
**Nhân vật:** Bạch Tuyết (trong quan tài), Cedric · Aldric (khung riêng) · **Đạo cụ neo:** vòng ký hiệu phong ấn trên nắp quan tài

Ánh trăng tròn rơi thẳng xuống giếng trăng. Một hiệp sĩ mũ giáp bạc kín mặt, áo choàng đỏ, bước xuống cầu thang; bảy người lùn quỳ dọc tường. Hắn không mở nắp. Hắn áp găng sắt lên vòng ký hiệu. Ánh đỏ từ cổ tay Bạch Tuyết chảy ngược lên găng hắn. Mắt cô bật mở, nhưng không nhúc nhích được.

CEDRIC: "Gương nói nàng thuộc về kẻ mạnh nhất."

Aldric nhìn xuống hai bàn tay mình: vẫn nhỏ như cũ. → `END_NGU_BI_PHAN_BOI`

### S05_HAM · Bối cảnh B → C · NỘI · GIAN CHÍNH → HẦM · CHIỀU NGÀY 2
**Nhân vật:** Bạch Tuyết, Aldric · **Đạo cụ neo:** chìa khóa sắt · quả táo bọc khăn vải

Quả táo nằm nguyên trên bậu cửa sổ. Aldric về, dùng khăn bọc nó lại mà không chạm tay, rồi tháo chìa sắt khỏi đai.

ALDRIC: "Cô đã giữ lời. Giờ tới lượt ta."

Hầm: bảy hộp gỗ nhỏ dọc tường, một quan tài kính trống dưới giếng trăng. Trong hốc sâu, những quan tài kính mờ: bóng các cô gái tóc đen, lõi táo khô bên cạnh (không cận thi thể). ALDRIC: "Người gần cửa là dì cô. Bảy hộp nhỏ là của chúng ta, cho ngày lời nguyền tan." Ông quỳ một gối, giáp cổ gỉ kêu khẽ: "Lần này, chúng ta không giữ cô cho ai cả."

### S06_DEM_TRANG · Bối cảnh B · NỘI/NGOẠI · CỬA NHÀ · NỬA ĐÊM → BÌNH MINH
**Nhân vật:** Bạch Tuyết, Hoàng hậu · Aldric (khung riêng) · **Đạo cụ neo:** hộp gỗ mun (mở trống)

Cửa bật tung. Hoàng hậu thật, váy nhung đen tím, giơ chiếc hộp gỗ mun mở trống. Một người lùn không tên hắt hơi ra bụi đen.

HOÀNG HẬU: "Ta tới lấy thứ của ta."

Aldric lao lên trước, và một luồng phép quật ông vào lò sưởi. Bạch Tuyết chộp lấy cổ tay Hoàng hậu: ánh đỏ lóe dưới da cô, nếp nhăn lan khắp tay bà. Bà đánh rơi hộp rồi tháo chạy. Bình minh: Aldric nằm trên giường nhỏ, thở yếu, nắm tay cô.

ALDRIC: "Ta... là kẻ đã giết cha cô. Theo lệnh bà ta." → `END_LIEN_MINH`

### S05_MAT_NHAT · Bối cảnh B · NGOẠI · BẬC CỬA · SÁNG → HOÀNG HÔN
**Nhân vật:** Bạch Tuyết, bà lão → Hoàng hậu · **Đạo cụ neo:** quả táo hai mặt (nguyên → cắn một miếng ở mặt nhạt)

Qua khe cửa, đồng tử bà lão co lại thành hình thoi. Bà đứng thẳng lên, đặt quả táo lên bậc cửa, mặt đỏ xoay về phía cô, rồi lùi về bìa rừng.

HOÀNG HẬU: "Mặt đỏ ngọt nhất. Ta để con tự chọn."

Hoàng hôn. Bạch Tuyết bước ra, nhặt quả táo, xoay nó lại và cắn vào **mặt nhạt**. Ánh đỏ chạy dưới da cô, nhưng cô vẫn đứng vững. Ở bìa rừng, Hoàng hậu lảo đảo; tóc bà bạc trắng, lưng còng xuống.

BẠCH TUYẾT: "Lần này, ta chọn."
HOÀNG HẬU: "Không... đó là chỗ của ta!" → `END_HOANG_HAU_MOI`

---

### HỆ THỐNG KẾT CỤC
* **`END_NGU_BI_PHAN_BOI` · BAD · GIẤC NGỦ BỊ PHẢN BỘI** *(4A)*: Cedric nhấc nắp, dìu cô ra như dìu một ngọn đèn. Cô đứng được nhưng không bước theo ý mình: mỗi lần hắn siết găng, ánh đỏ dưới da cô lại chảy về phía hắn. [Cắt] Phòng Gương. HOÀNG HẬU: "Ngươi dẫn hắn tới?" GƯƠNG: "Ta dẫn kẻ mạnh nhất." Hình cuối: Pip đứng trong gian nhà trống, nhặt nửa quả táo đỏ trên bàn, siết chặt. Chữ trên màn hình: **CỨU RỖI CHỈ LÀ MỘT LỜI NÓI DỐI.** · chơi lại từ `S04_CUA` (gợi ý: "Người lạ biết quá nhiều về mẹ bạn.").
* **`END_LIEN_MINH` · BITTERSWEET · LIÊN MINH VỚI NGƯỜI LÙN** *(4B)*: Bình minh, nấm mộ Aldric sau nhà. Bạch Tuyết nhặt chiếc hộp gỗ mun Hoàng hậu đánh rơi, cầm mẩu than của Pip viết lên nắp **"TA SẼ ĐẾN."** Sáu người lùn đứng sau cô, cùng nhìn về ngọn tháp đen ở cuối rừng. BẠCH TUYẾT (VO): "Kẻ giết cha ta đã chết vì ta. Ta vẫn chưa biết có nên tha thứ." · chơi lại từ `S04_CUA` (gợi ý: "Có một mẩu giấy bạn chưa đọc.").
* **`END_HOANG_HAU_MOI` · TWIST · HOÀNG HẬU MỚI** *(4C)*: Vài ngày sau. Bạch Tuyết bước vào Phòng Gương, Aldric theo sau. Morwen già co ro bên khung cửa. GƯƠNG: "Người đẹp nhất." Trong mặt kính, đồng tử Bạch Tuyết co lại thành hình thoi. Cô không trả lời Gương. Chữ trên màn hình: **NGAI VÀNG MỚI. LỜI NGUYỀN CŨ.** · chơi lại từ `S04_CUA` (gợi ý: "Thay chỗ bà ta không phải cách duy nhất.").

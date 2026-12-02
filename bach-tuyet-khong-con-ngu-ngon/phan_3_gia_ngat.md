# BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — PHẦN 3: GIẢ NGẤT

| Thẻ phần | |
|---|---|
| Tập game | **GM79** · `kich-ban-game/79_bach_tuyet_phan_3_gia_ngat/` · 10 hậu kỳ (7 cảnh + 3 kết) |
| Vào từ | Phần 1, `S02`, lựa chọn **2C (Giả vờ ngất)** → `S01` của phần này (là cảnh `S03_NGHE` cũ). Mang theo cờ `dao_tho_san` nếu đã chọn 1B |
| Nhân vật | Bạch Tuyết (18) · Hoàng hậu Morwen · thợ săn Garrick · Aldric · Pip · hiệp sĩ Cedric (mũ giáp kín) · Gương thần (mặt sương) — chi tiết ở **Setup tác phẩm** |
| Cờ | `dao_tho_san` (mang từ Phần 1, mở 8B — đường tới kết True) |
| Kết cục | `END_PHA_HUY` (True · bittersweet) · `END_THUONG_LUONG` (Twist) · `END_CHON_NGU` (Twist) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S3N["S01 · B · Mở đầu Phần 3 (đã chọn Giả vờ ngất): nằm im nghe hai nửa phong ấn, trăng tròn, Aldric từng giết vua · Pip che cho cô"] --> C8{"LỰA CHỌN 8: Đã nghe hết âm mưu. Làm gì?"}
    C8 -->|"8A · Ngồi dậy đối chất"| S4MC["S04_MAC_CA · B · Ta đã nghe hết · đặt chén gỗ giữa bàn, ra điều kiện"]
    C8 -->|"8B · Tiếp tục giả vờ, nhờ Pip mang dao đi gọi thợ săn (cần cờ DAO THỢ SĂN mang từ Phần 1: đã cầm dao)"| S4KH["S04_KE_HOACH · B → A · Pip cắm dao vào cây sồi · Garrick nhận kế hoạch"]
    C8 -->|"8C · Lén bỏ chạy trong đêm"| S4BP["S04_BA_PHIA · A · Đèn lồng sau lưng, tù và phía xa, bà lão ngồi chờ trên rễ cây"]
    S4MC --> S5ST["S05_SU_THAT · C · Hốc hầm: Aldric thú nhận giết vua · chén máu đầu tiên"]
    S5ST --> E_TL(["TWIST ENDING · Thương Lượng Với Quỷ"])
    S4KH --> S5PH["S05_PHA · C + D · Trăng tròn: cuốc bổ quan tài, cán dao đập Gương, cùng một nhịp"]
    S5PH --> E_PH(["TRUE ENDING · Phá Hủy Từ Bên Trong"])
    S4BP --> C9{"LỰA CHỌN 9: Mặt đỏ làm ta ngủ. Cắn hay không?"}
    C9 -->|"9A · Cắn mặt đỏ, tự chọn giấc ngủ"| S5LH["S05_LOI_HUA · A → C · Tự bước vào hầm, tự nằm vào quan tài rồi mới cắn"]
    C9 -->|"9B · Ném táo, quay về đối mặt"| S4MC
    S5LH --> E_CN(["TWIST ENDING · Bạch Tuyết Chọn Ngủ"])
```

---

### S01 · Bối cảnh B · NỘI · GIAN CHÍNH · CHẠNG VẠNG → TỐI (MỞ ĐẦU PHẦN 3 — người chơi đã chọn 2C ở Phần 1)
**Nhân vật:** Bạch Tuyết (nằm), Aldric · Pip · **Đạo cụ neo:** chăn xám nâu

Hai người lùn không tên đỡ cô lên hai giường kê sát nhau; Pip kéo chăn cho cô. Tối, quanh lò, Aldric hạ giọng.

ALDRIC: "Hai đêm nữa trăng tròn. Gương và quan tài là hai nửa phong ấn. Phải đặt nàng vào; nàng mà tự nằm thì không ai mở được."
MỘT GIỌNG (ngoài khung): "Còn nếu có kẻ lại tới đòi nàng như vua năm ấy?"
ALDRIC: "Lần trước, tay ta không run."

Mi mắt cô giật nhẹ. Pip nhìn thấy, và kéo chăn che kín mặt cô khỏi tầm mắt cả nhóm.

**[LỰA CHỌN 8 — Đã nghe hết âm mưu]**
* **8A (Ngồi dậy đối chất)** → `S04_MAC_CA`: cô hất chăn ra; tiếng lửa bỗng nghe rất rõ.
* **8B (Tiếp tục giả vờ, nhờ Pip mang dao đi gọi thợ săn)** → `S04_KE_HOACH` · *cần* `dao_tho_san`: dưới chăn, cô siết con dao của Garrick.
* **8C (Lén bỏ chạy trong đêm)** → `S04_BA_PHIA`: chờ lửa tàn, cô trượt khỏi giường, đi chân trần ra cửa.

### S04_MAC_CA · Bối cảnh B · NỘI · GIAN CHÍNH · ĐÊM 1
**Nhân vật:** Bạch Tuyết, Aldric · **Đạo cụ neo:** chén gỗ trống

Bạch Tuyết đứng giữa nhà, tóc rối. Bảy người im bặt.

BẠCH TUYẾT: "Ta đã nghe hết."

Cô đặt chén gỗ trống giữa bàn: "Mỗi tháng một ít máu, tự nguyện. Đổi lại, các người bảo vệ ta và kể ta nghe sự thật về cha ta." Aldric nhìn cái chén rất lâu, rồi tháo chìa sắt khỏi đai.

ALDRIC: "Sự thật nằm dưới hầm. Xuống đi."

### S05_SU_THAT · Bối cảnh C · NỘI · HẦM / HỐC SÂU · ĐÊM 1
**Nhân vật:** Bạch Tuyết, Aldric · **Đạo cụ neo:** chén gỗ (trống → ánh đỏ tượng trưng)

Đèn lồng soi vào hốc sâu: những quan tài kính mờ, bóng các cô gái tóc đen. Aldric đứng trước quan tài gần cửa nhất.

ALDRIC: "Vua cha cô đã đưa bà ta tới với Gương. Khi ông không chịu giao cô... chính ta giết ông."

Bạch Tuyết không lùi. Cô đặt chén gỗ lên nắp quan tài; trong chén dâng lên một ánh đỏ (không thấy thao tác gây thương). Aldric quỳ xuống trước cái chén, không phải trước cô. → `END_THUONG_LUONG`

### S04_KE_HOACH · Bối cảnh B → A · NỘI → NGOẠI · NGÀY 2 → ĐÊM 2
**Nhân vật:** Bạch Tuyết, Pip → Pip, Garrick · **Đạo cụ neo:** dao săn

Sáng, cô "tỉnh lại", mỉm cười yếu ớt với Aldric: "Tôi sẽ giúp các người." Lúc chỉ còn hai người, cô dúi con dao của Garrick vào tay Pip.

BẠCH TUYẾT: "Cây sồi có dấu móc câu."

Đêm. Pip cắm con dao vào thân sồi. Garrick bước ra từ bóng tối và nhận ra con dao của mình. Pip viết lên một mảnh vỏ cây: **"TRĂNG TRÒN. GƯƠNG + QUAN TÀI. CÙNG LÚC."** Garrick rút dao, gật đầu.

### S05_PHA · Bối cảnh C + D · NỘI · HẦM / PHÒNG GƯƠNG · ĐÊM TRĂNG TRÒN THỨ BA
**Nhân vật:** Bạch Tuyết (C) · Garrick, Hoàng hậu (D) · **Đạo cụ neo:** cuốc (C), dao săn + Gương (D); quan tài kính và Gương: nguyên → vỡ

Bảy người lùn ra bìa rừng đón "kẻ được Gương chọn". Bạch Tuyết xuống hầm một mình, nâng chiếc cuốc. [Cắt song song] Garrick đạp tung cửa Phòng Gương, Hoàng hậu quay phắt lại. Lưỡi cuốc bổ xuống, cán dao đập vào mặt kính: hai tiếng vỡ trùng đúng một nhịp.

GƯƠNG: "Không..."

Mặt người già tan thành sương. Hoàng hậu già đi trong vài hơi thở, gục bên khung Gương trống. Dưới hầm, chỉ còn mảnh kính vỡ dưới ánh trăng. → `END_PHA_HUY`

### S04_BA_PHIA · Bối cảnh A · NGOẠI · RỪNG ĐÊM · ĐÊM 1
**Nhân vật:** Bạch Tuyết, bà lão (Hoàng hậu cải trang) · **Đạo cụ neo:** quả táo hai mặt

Cô chạy chân trần qua rừng nấm phát quang. Sau lưng là đèn lồng của bảy người lùn, xa xa là tiếng tù và của một hiệp sĩ đang tới. Trên một rễ cây, bà lão ngồi chờ, giỏ táo đặt trên đùi.

BÀ LÃO: "Con chạy đi đâu?"
BẠCH TUYẾT: "Ai cũng muốn một thứ của ta."

Cô cầm lấy quả táo. BẠCH TUYẾT: "Mặt nào làm ta ngủ?" BÀ LÃO (mỉm cười, nói thật): "Mặt đỏ."

**[LỰA CHỌN 9 — Giấc ngủ là thứ duy nhất không ai lấy được]**
* **9A (Cắn mặt đỏ, tự chọn giấc ngủ)** → `S05_LOI_HUA`: BẠCH TUYẾT: "Không phải ở đây. Và không phải cho bà."
* **9B (Ném táo, quay về đối mặt)** → `S04_MAC_CA`: quả táo lăn vào bóng tối; cô quay lưng về phía đèn lồng.

### S05_LOI_HUA · Bối cảnh A → C · NGOẠI → NỘI · RỪNG → HẦM · ĐÊM 1
**Nhân vật:** Bạch Tuyết, Pip · Aldric (khung riêng) · **Đạo cụ neo:** quả táo hai mặt · quan tài kính

Đèn lồng ập tới. Bà lão đã biến mất. Bạch Tuyết đi thẳng qua đám người lùn, về nhà, xuống hầm. Cô tự bước vào quan tài kính, nằm ngửa, quả táo trong tay.

BẠCH TUYẾT: "Ta tự nằm. Đừng để ai mở."

Pip quỳ xuống bên quan tài, lắc đầu. Cô cắn vào mặt đỏ. Aldric khép nắp; vòng ký hiệu sáng lên một màu trắng, không phải màu đỏ. → `END_CHON_NGU`

---

### HỆ THỐNG KẾT CỤC
* **`END_THUONG_LUONG` · TWIST · THƯƠNG LƯỢNG VỚI QUỶ** *(8A, hoặc 9B)*: Nhiều tháng sau. Bạch Tuyết ngồi đầu bàn, vòng hoa trắng trên tóc, bảy người cúi đầu. Một vết sẹo mảnh nằm trong lòng bàn tay cô. Ngoài khung hình, tiếng khóa cửa vang lên. BẠCH TUYẾT (VO): "Ta có quyền lực. Nhưng không có chìa khóa." [Cắt] Phòng Gương, trăng lại tròn. GƯƠNG: "Nàng đã có bảy hiệp sĩ." · chơi lại từ `S01` của Phần 3, hoặc từ đầu Phần 1 `S01` (gợi ý: "Một người ngoài rừng vẫn đang chờ tín hiệu của bạn.").
* **`END_PHA_HUY` · TRUE (bittersweet) · PHÁ HỦY TỪ BÊN TRONG** *(1B + 2C + 8B)*: Sáng, bảy người lùn trở về tuổi thật trên bảy giường nhỏ, tóc bạc, da nhăn. Bạch Tuyết đi từ giường này sang giường kia với bát nước. Pip nắm tay cô, viết bằng than lên lòng bàn tay cô **"ĐÁNG"**, rồi buông tay. Hình cuối: bảy nấm mộ ở sân sau, ống khói đã tắt, Bạch Tuyết đứng một mình với chiếc trâm bông tuyết. Chữ trên màn hình: **LỜI NGUYỀN ĐÃ VỠ. TỰ DO KHÔNG MIỄN PHÍ.** · chơi lại từ đầu Phần 1 `S01` (xóa cờ; gợi ý: "Có cách cứu bảy người, nếu bạn chịu mất một phần chính mình.").
* **`END_CHON_NGU` · TWIST · BẠCH TUYẾT CHỌN NGỦ** *(9A)*: Trăng tròn. Hiệp sĩ mũ bạc áp găng lên phong ấn, nhưng vòng ký hiệu trắng không đổi màu. Pip đứng chắn trước quan tài. ALDRIC: "Nàng đã chọn." Hắn quay đi. [Cắt] Trăm năm sau: rễ cây xuyên trần hầm, hoa dại phủ giếng trăng, bảy tượng đá nhỏ phủ rêu quây quanh quan tài; một tượng ôm mẩu than. Bên trong, cô vẫn ngủ. Chữ trên màn hình: **KHÔNG AI CÓ ĐƯỢC NÀNG. KỂ CẢ CHÍNH NÀNG.** · chơi lại từ `S04_BA_PHIA` (gợi ý: "Chạy về đối mặt cũng là một lựa chọn."); hoặc chơi lại từ đầu Phần 1 `S01`.

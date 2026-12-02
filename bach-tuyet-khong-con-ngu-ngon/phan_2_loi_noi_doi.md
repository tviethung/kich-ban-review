# BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — PHẦN 2: LỜI NÓI DỐI

| Thẻ phần | |
|---|---|
| Tập game | **GM78** · `kich-ban-game/78_bach_tuyet_phan_2_loi_noi_doi/` · 12 hậu kỳ (8 cảnh + 4 kết) |
| Vào từ | Phần 1, `S02`, lựa chọn **2B (Giấu thân phận)** → `S01` của phần này (là cảnh `S03_GIAU` cũ). Mang theo cờ `dao_tho_san` nếu đã chọn 1B |
| Nhân vật | Bạch Tuyết (18) · Hoàng hậu Morwen · thợ săn Garrick · Aldric · Pip · hiệp sĩ Cedric (mũ giáp kín) · Gương thần (mặt sương) — chi tiết ở **Setup tác phẩm** |
| Cờ | `dao_tho_san` (mang từ Phần 1, đọc sau `S05_CHAY`) · `pip_tin` (đặt ở 5A, mở 6B) |
| Kết cục | `END_CHAY_CUNG_THO_SAN` (Bittersweet) · `END_QUAN_TAI_CHO_SAN` (Bad) · `END_MAU_CHO_BAY_NGUOI` (Bittersweet) · `END_PIP_MO_KHOA` (Bittersweet) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S3G["S01 · B · Mở đầu Phần 2 (đã chọn Giấu thân phận): ngày 2 bị canh chừng · Pip viết ĐỪNG TIN ALDRIC rồi quệt vội"] --> C5{"LỰA CHỌN 5: Aldric sắp bước vào thấy vách than?"}
    C5 -->|"5A · Đứng chắn trước vách cho Pip (đặt cờ PIP TIN CÔ)"| S3GC["S03_GIAU_CHAN · B · Aldric đi qua · Pip gật đầu thật khẽ"]
    C5 -->|"5B · Quay đi như không thấy"| S4H
    S3GC --> S4H["S04_HAM · B → C · Đêm 2: lấy trộm chìa · quan tài kính vừa khít một cô gái"]
    S4H --> C6{"LỰA CHỌN 6: Quan tài này là cho mình?"}
    C6 -->|"6A · Trả chìa, sáng mai cười như chưa thấy gì"| S5CH["S05_CHAY · B → A · Đêm 3 trốn qua cửa sổ · đèn lồng đuổi · tới cây sồi rỗng, một bàn tay bịt miệng"]
    C6 -->|"6B · Đánh thức Pip (cần cờ PIP TIN CÔ: đi 5A)"| S5P["S05_PIP · B · Bốn dòng chữ than · Aldric thừa nhận giết vua · chén gỗ trống"]
    C6 -->|"6C · Đánh thức Aldric, đối chất"| S5DC["S05_DOI_CHAT · B → C · Cho cô đấy · bị đặt vào quan tài khi còn tỉnh"]
    S5CH --> CHK1{"Kiểm tra: có cờ DAO THỢ SĂN (mang từ Phần 1: đã cầm dao)?"}
    CHK1 -->|"Có DAO THỢ SĂN"| S6TS["S06_THO_SAN · A · Bàn tay là của Garrick · con gái ông bị bắt · trao cán dao"]
    CHK1 -->|"Không có DAO THỢ SĂN"| E_QT(["BAD ENDING · Quan Tài Đã Chờ Sẵn"])
    S6TS --> E_CHAY(["ENDING · Chạy Cùng Thợ Săn"])
    S5DC --> E_QT
    S5P --> C7{"LỰA CHỌN 7: Cho máu cứu bảy người?"}
    C7 -->|"7A · Tự nguyện cho máu"| E_MAU(["ENDING · Máu Cho Bảy Người"])
    C7 -->|"7B · Đẩy chén lại: Không"| S6BG["S06_BI_GIAM · C · Nhiều đêm bị nhốt · ổ khóa bật, Pip cầm chìa"]
    S6BG --> E_PIP(["ENDING · Pip Mở Khóa"])
```

---

### S01 · Bối cảnh B · NỘI · GIAN CHÍNH · NGÀY 2 (MỞ ĐẦU PHẦN 2 — người chơi đã chọn 2B ở Phần 1)
**Nhân vật:** Bạch Tuyết, Pip · Aldric (xa, khung riêng) · **Đạo cụ neo:** mẩu than, vách gỗ cạnh giường Pip

Aldric đặt bát súp trước mặt cô, không chớp mắt: "Vậy ở lại làm việc." Cô gánh nước, quét nhà, và đi tới đâu cũng thấy Aldric đứng canh ở xa. Chiều, cô bắt gặp Pip đang viết lên vách gỗ: **"ĐỪNG TIN ALDRIC"**. Tiếng bước chân Aldric ngoài cửa. Pip cuống cuồng lấy tay áo quệt, chữ vẫn còn nhòe.

BẠCH TUYẾT (VO): "Ở đây ai cũng có một bí mật. Kể cả người không nói được."

**[LỰA CHỌN 5 — Aldric sắp bước vào]**
* **5A (Đứng chắn trước vách, hỏi Aldric chuyện bữa tối)** → `S03_GIAU_CHAN` · đặt `pip_tin`.
* **5B (Quay đi như không thấy gì)** → `S04_HAM`: Aldric đi ngang vách, ngón tay quệt lên vệt than còn sót. Pip cúi gằm.

### S03_GIAU_CHAN · Bối cảnh B · NỘI · GIAN CHÍNH · CHIỀU NGÀY 2 (CẢNH NGẮN ~13s)
**Nhân vật:** Bạch Tuyết, Aldric · Pip · **Đạo cụ neo:** vách than

BẠCH TUYẾT: "Aldric, tối nay nấu gì đây?" Aldric nhìn cô một lúc rồi đi qua. Sau lưng cô, Pip gật đầu thật khẽ.

→ tiếp tục `S04_HAM`.

### S04_HAM · Bối cảnh B → C · NỘI · GIAN CHÍNH → HẦM · ĐÊM 2
**Nhân vật:** Bạch Tuyết, Aldric (ngủ) · **Đạo cụ neo:** chìa khóa sắt · quan tài kính

Aldric trở mình trong giấc ngủ, lẩm bẩm: "Đêm mai... trăng tròn." Bạch Tuyết rút chìa sắt khỏi đai ông. Dưới hầm: bảy hộp gỗ nhỏ, và ngay dưới giếng trăng là một quan tài kính trống, vừa khít chiều cao một cô gái. Mặt kính phản chiếu gương mặt cô, méo đi.

BẠCH TUYẾT: "Họ chuẩn bị cái này... cho mình."

Trên đầu cô, sàn gỗ kẽo kẹt.

**[LỰA CHỌN 6 — Quan tài này là cho mình]**
* **6A (Trả chìa, sáng mai cười như chưa thấy gì)** → `S05_CHAY`: cô móc chìa lại vào đai Aldric, tay không run.
* **6B (Đánh thức Pip)** → `S05_PIP` · *cần* `pip_tin`: cô lay vai Pip, chỉ xuống hầm rồi chỉ vào ngực mình.
* **6C (Cầm chìa, đánh thức Aldric để đối chất)** → `S05_DOI_CHAT`: cô giơ chìa khóa ngay trước mặt ông.

### S05_CHAY · Bối cảnh B → A · NỘI → NGOẠI · SÁNG → ĐÊM 3 (TRĂNG TRÒN)
**Nhân vật:** Bạch Tuyết, Aldric · **Đạo cụ neo:** cây sồi rỗng có dấu móc câu

Bữa sáng.
ALDRIC: "Ngủ ngon chứ?"
BẠCH TUYẾT: "Rất ngon."

Đêm, trăng tròn. Cô trèo qua cửa sổ, chạy vào rừng; nấm phát quang dưới chân, đèn lồng lắc lư sau lưng. GIỌNG ALDRIC (ngoài khung): "Bạch Tuyết!" Cô lao tới cây sồi rỗng có dấu móc câu. Một bàn tay từ bóng tối bịt miệng cô, kéo cô sụp xuống sau rễ cây.

→ kiểm tra `dao_tho_san`: có → `S06_THO_SAN`; không → `END_QUAN_TAI_CHO_SAN`.

### S06_THO_SAN · Bối cảnh A · NGOẠI · BÌA RỪNG · ĐÊM 3
**Nhân vật:** Bạch Tuyết, Garrick · **Đạo cụ neo:** dao săn (cắm trên thân sồi → trong tay cô)

Bàn tay ấy là của Garrick. Con dao cô vừa cắm vào thân sồi còn rung. Đèn lồng đi ngang qua, xa dần.

GARRICK: "Bà ta biết tim nai là giả. Bà ta bắt con gái tôi."

Ông rút dao khỏi thân cây, trao cán về phía cô.

BẠCH TUYẾT: "Vậy ta cùng đưa con bé về." → (Chờ ở cột mốc đá tới rạng đông) `END_CHAY_CUNG_THO_SAN`

### S05_DOI_CHAT · Bối cảnh B → C · NỘI · GIAN CHÍNH → HẦM · ĐÊM 2
**Nhân vật:** Bạch Tuyết, Aldric · **Đạo cụ neo:** quan tài kính (mở → đóng, ký hiệu sáng)

Aldric ngồi dậy, không hề bất ngờ.

BẠCH TUYẾT: "Quan tài kính là cho ai?"
ALDRIC: "Cho cô."

Hai người lùn không tên giữ chặt hai tay cô; Pip nép vào tường, lắc đầu. Dưới hầm, Aldric đặt cô vào quan tài và khép nắp. Vòng ký hiệu sáng lên. Cô vẫn tỉnh táo nhưng không nhấc nổi một ngón tay.

ALDRIC: "Gương hứa nắp này mở ra thì chúng ta được tự do." → `END_QUAN_TAI_CHO_SAN`

### S05_PIP · Bối cảnh B · NỘI · GIAN CHÍNH · ĐÊM 2
**Nhân vật:** Bạch Tuyết, Pip → Aldric (khung riêng) · **Đạo cụ neo:** vách than · chén gỗ trống

Pip kéo khăn quấn cổ xuống: một vết sẹo rune bạc chạy ngang cổ họng. Anh chỉ lên vách gỗ cạnh giường, chỗ vệt than bị quệt, nơi có bốn dòng chữ viết từ lâu: **"BẢY CHÚNG TÔI TỪNG LÀ HIỆP SĨ CỦA VUA. / GƯƠNG BẮT CHÚNG TÔI CANH CÁC CÔ GÁI. / MÁU CÔ GIẢI ĐƯỢC LỜI NGUYỀN. / ALDRIC GIẾT VUA."** Sau lưng họ, Aldric đã ngồi dậy.

ALDRIC: "Cha cô không chịu giao cô cho bà ta. Vì thế ông chết. Gương hứa với chúng ta suốt trăm năm, ta không tin nó nữa."

Ông đặt một chén gỗ trống lên bàn: "Máu tự nguyện cứu được bảy người. Còn cô sẽ yếu đi mãi mãi."

**[LỰA CHỌN 7 — Cái giá của máu]**
* **7A (Tự nguyện cho máu)** → `END_MAU_CHO_BAY_NGUOI`: BẠCH TUYẾT: "Ta cho các người. Nhưng đây là lựa chọn của ta."
* **7B (Đẩy chén lại)** → `S06_BI_GIAM`: BẠCH TUYẾT: "Không."

### S06_BI_GIAM · Bối cảnh C · NỘI · HẦM · NHIỀU ĐÊM
**Nhân vật:** Bạch Tuyết, Pip · **Đạo cụ neo:** chìa khóa sắt

Cửa hầm sập khóa. GIỌNG ALDRIC (trên sàn): "Khi nào đồng ý thì gõ cửa." Qua giếng trăng, trời đổi ngày rồi đổi đêm, trăng khuyết dần. Cô ngồi tựa vào quan tài trống, không gõ cửa. Một đêm, ổ khóa bật. Pip đứng ở đầu cầu thang, tay run, chìa sắt trong tay. Anh viết bằng than lên lòng bàn tay cô: **"ĐI."** → `END_PIP_MO_KHOA`

---

### HỆ THỐNG KẾT CỤC
* **`END_CHAY_CUNG_THO_SAN` · BITTERSWEET · CHẠY CÙNG THỢ SĂN** *(6A khi có 1B)*: Rạng đông ở cột mốc đá bìa rừng. Garrick phi ngựa xuống con đường từ lâu đài, một bé gái quấn chăn ngồi trước yên. Bạch Tuyết đu lên ngồi sau ông; ba người phi qua cột mốc biên giới. [Cắt] Phòng Gương: Hoàng hậu gào lên. Trên mặt kính hiện gương mặt một cô gái tóc đen khác. GƯƠNG: "Nàng đi rồi. Luôn có người khác." Chữ trên màn hình: **BẠN ĐÃ THOÁT. LỜI NGUYỀN THÌ CHƯA.** · chơi lại từ `S04_HAM` (gợi ý: "Có người trong nhà này đang cố nói với bạn."); hoặc chơi lại từ đầu Phần 1 `S01`.
* **`END_QUAN_TAI_CHO_SAN` · BAD · QUAN TÀI ĐÃ CHỜ SẴN** *(6C, hoặc 6A khi không có 1B)*: Mở thẳng bằng hình qua mặt kính quan tài: mọi khuôn mặt méo đi, nắp đã khép. Trăng tròn. Hiệp sĩ mũ bạc áp găng lên ký hiệu, ánh đỏ rời khỏi cô. Aldric quỳ dọc tường, nhìn tay mình, vẫn nhỏ. CEDRIC: "Gương chỉ hứa với kẻ có ích. Mang quan tài đi." Ánh sáng tắt dần trên mặt cô, mắt cô vẫn mở. Chữ trên màn hình: **BẠN TỈNH. MÃI MÃI.** · chơi lại từ `S04_HAM` (gợi ý: "Chạy trốn cần một người chờ bạn ở bìa rừng."); hoặc chơi lại từ đầu Phần 1 `S01`.
* **`END_MAU_CHO_BAY_NGUOI` · BITTERSWEET · MÁU CHO BẢY NGƯỜI** *(7A)*: Bình minh trên bậc cửa, chén gỗ ánh đỏ. Bảy người lùn cao dần lên thành bảy người đàn ông. Vết sẹo trên cổ Pip mờ đi, và anh nói câu đầu tiên sau trăm năm: "Cảm ơn." Năm người rời đi; Aldric cúi đầu rồi cũng đi. Chỉ Pip ở lại. Bạch Tuyết tái nhợt, tay run, một lọn tóc bạc trắng. [Cắt] Phòng Gương: GƯƠNG: "Không còn ai là người đẹp nhất nữa." Hoàng hậu thét lên. · chơi lại từ `S05_PIP` (gợi ý: "Giữ máu mình cũng có cái giá của nó."); hoặc chơi lại từ đầu Phần 1 `S01`.
* **`END_PIP_MO_KHOA` · BITTERSWEET · PIP MỞ KHÓA** *(7B)*: Rạng đông, Pip dẫn cô chạy tới cột mốc đá ở bìa rừng. Anh dừng lại: bàn tay anh chạm vào ranh giới thì hóa xám. Lời nguyền không cho anh rời khu rừng. Anh đẩy cô sang bên kia. Cô ngoảnh lại: Pip đứng một mình, giơ bàn tay đen than vẫy cô. Chữ trên màn hình: **BẠN GIỮ ĐƯỢC MÁU MÌNH. MỘT NGƯỜI KHÁC ĐÃ TRẢ GIÁ.** · chơi lại từ `S05_PIP`; hoặc chơi lại từ đầu Phần 1 `S01`.

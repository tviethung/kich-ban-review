# KỊCH BẢN PHÂN NHÁNH — BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — PHẦN 2: LỜI NÓI DỐI

> Bản kịch bản game `GM78` (`kich-ban-game/78_bach_tuyet_phan_2_loi_noi_doi`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *SNOW WHITE: NO LONGER SLEEPING - PART 2: THE LIE*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Cổ tích đen – Bí ẩn – Kinh dị tiết chế · Âu-Mỹ · vương quốc hư cấu Elderwyn · rừng già, căn nhà bảy giường, hầm quan tài, tháp Gương · 3 ngày tới đêm trăng tròn thứ ba

**Cơ chế:** kịch bản game GM78 · 8 cảnh, 4 kết cục, 4 lựa chọn · 2 cờ: `dao_tho_san`, `pip_tin` · 1 lượt chơi 119–166s (trung vị 136.5s)

**Cấu trúc:** Bạch Tuyết nói dối rằng mình chỉ là dân làng lạc đường. Ngày thứ hai trong căn nhà bảy giường: Aldric canh chừng cô, Pip viết chữ than rồi quệt vội, và dưới sàn có một quan tài kính.

> Thợ săn tha Bạch Tuyết bằng tim nai. Cô chạy vào căn nhà của bảy người lùn, những người biết tên cô và ngửi thấy máu cô. Hoàng hậu muốn tim cô, bảy người muốn máu cô để giải nguyền, còn Gương đã chọn một hiệp sĩ để hút sức mạnh của cô vào đêm trăng tròn thứ ba.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `dao_tho_san` | Bạn không có cách nào gọi người bên ngoài khu rừng. |
| `pip_tin` | Pip chưa tin bạn đủ để kể. |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ba chữ trên vách gỗ"]
    S01 --> C1{"LỰA CHỌN 1: Ba chữ trên vách gỗ"}
    C1 -->|"1A · Đứng chắn trước vách, hỏi Aldric chuyện bữa tối (đặt cờ PIP_TIN)"| S03_GIAU_CHAN
    C1 -->|"1B · Quay đi như không thấy gì"| S04_HAM
    S03_GIAU_CHAN["S03_GIAU_CHAN · Đứng chắn cho Pip"]
    S03_GIAU_CHAN --> S04_HAM
    S04_HAM["S04_HAM · Quan tài vừa khít một cô gái"]
    S04_HAM --> C2{"LỰA CHỌN 2: Quan tài vừa khít một cô gái"}
    C2 -->|"2A · Trả chìa, sáng mai cười như chưa thấy gì"| S05_CHAY
    C2 -->|"2B · Đánh thức Pip (cần cờ PIP_TIN: đi 1A)"| S05_PIP
    C2 -->|"2C · Cầm chìa, đánh thức Aldric để đối chất"| S05_DOI_CHAT
    S05_CHAY["S05_CHAY · Chạy trong đêm trăng tròn"]
    S05_CHAY --> C3{"LỰA CHỌN 3: Chạy trong đêm trăng tròn"}
    C3 -->|"3A · Bàn tay ấy là của ai? (khi CHƯA có cờ DAO_THO_SAN (?))"| END_QUAN_TAI_CHO_SAN
    C3 -->|"3B · Bàn tay ấy là của ai? (cần cờ DAO_THO_SAN: đi (chưa có lựa chọn đặt cờ))"| S06_THO_SAN
    S05_PIP["S05_PIP · Bốn dòng chữ than"]
    S05_PIP --> C4{"LỰA CHỌN 4: Bốn dòng chữ than"}
    C4 -->|"4A · Tự nguyện cho máu"| END_MAU_CHO_BAY_NGUOI
    C4 -->|"4B · Đẩy chén lại: 'Không.'"| S06_BI_GIAM
    S05_DOI_CHAT["S05_DOI_CHAT · Quan tài là cho ai?"]
    S05_DOI_CHAT --> END_QUAN_TAI_CHO_SAN
    S06_THO_SAN["S06_THO_SAN · Bàn tay của thợ săn"]
    S06_THO_SAN --> END_CHAY_CUNG_THO_SAN
    S06_BI_GIAM["S06_BI_GIAM · Nhiều đêm dưới hầm"]
    S06_BI_GIAM --> END_PIP_MO_KHOA
    END_QUAN_TAI_CHO_SAN(["SPECIAL ENDING · KẾT: Quan Tài Đã Chờ Sẵn"])
    END_MAU_CHO_BAY_NGUOI(["SPECIAL ENDING · KẾT: Máu Cho Bảy Người"])
    END_CHAY_CUNG_THO_SAN(["SPECIAL ENDING · KẾT: Chạy Cùng Thợ Săn"])
    END_PIP_MO_KHOA(["SPECIAL ENDING · KẾT: Pip Mở Khóa"])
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

### S01 · Ba chữ trên vách gỗ · 31s

*Giấu thân phận · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Ngày 2. Bạch Tuyết vừa nói mình chỉ là dân làng lạc đường. Aldric đặt bát súp trước mặt cô, không chớp mắt: 'Vậy ở lại làm việc.' Cô gánh nước, quét nhà; đi tới đâu cũng thấy Aldric đứng canh ở xa. Chiều, cô bắt gặp Pip viết than lên vách gỗ cạnh giường cuối: 'ĐỪNG TIN ALDRIC' (trên hình: 'DO NOT TRUST ALDRIC'). BẠCH TUYẾT (VO): 'Ở đây ai cũng có một bí mật. Kể cả người không nói được.' Tiếng bước chân Aldric ngoài bậc cửa. Pip cuống cuồng lấy tay áo quệt, chữ vẫn còn nhòe. LỰA CHỌN 5: Aldric sắp bước vào.

**S01_A** (5s) — Aldric đặt bát súp gỗ trước mặt Bạch Tuyết, nhìn thẳng không chớp mắt, nói cộc lốc. Bạch Tuyết ngồi trên ghế đẩu nhỏ, hai tay ôm bát, mắt né ánh nhìn của ông.

**ALDRIC:** "Vậy ở lại làm việc."

**S01_B** (7s) — Bạch Tuyết quét nhà giữa hàng giường nhỏ, hai xô nước vừa gánh về đặt cạnh cửa; ở khung cửa, Aldric khoanh tay đứng canh.

**S01_C** (9s) — Chiều, Bạch Tuyết vòng qua giường cuối, bắt gặp Pip đang viết than lên vách gỗ; anh khựng lại, quay nhìn cô. Cận vách gỗ: giữa những vệt than cũ bị quệt, ba chữ mới đậm nét DON'T TRUST ALDRIC.

**BẠCH TUYẾT (VO):** "Ở đây ai cũng có một bí mật. Kể cả người không nói được."

**S01_D** (10s) — Bên ngoài: Aldric bước lên bậc cửa đá, bàn tay đeo nhẫn đặt lên chốt cửa. Pip cuống cuồng lấy tay áo quệt dòng chữ; than nhòe thành vệt xám đen. Pip đứng cạnh vách than đã nhòe, nhìn về phía cửa; Aldric sắp bước vào.

**[LỰA CHỌN 1]**
* **1A (Đứng chắn trước vách, hỏi Aldric chuyện bữa tối)** → `S03_GIAU_CHAN` *(đặt cờ PIP_TIN)*
* **1B (Quay đi như không thấy gì)** → `S04_HAM`

### S03_GIAU_CHAN · Đứng chắn cho Pip · 13s

*Đứng chắn trước vách, hỏi Aldric chuyện bữa tối: Từ `S01`*

> Aldric bước vào. Bạch Tuyết bước ra chắn ngay trước vách than, hỏi nhẹ tênh: 'Aldric, tối nay nấu gì?' Aldric nhìn cô một lúc lâu rồi đi qua. Sau lưng cô, Pip gật đầu thật khẽ một lần. (Đặt cờ PIP TIN CÔ.)

**S03_GIAU_CHAN_A** (7s) — Aldric vừa bước vào; Bạch Tuyết bước ra chắn trước vách than, mỉm cười hỏi chuyện bữa tối. Aldric nhìn cô rất lâu, mắt xanh nhạt nheo lại, rồi đi qua về phía lò.

**BẠCH TUYẾT:** "Aldric, tối nay nấu gì đây?"

**S03_GIAU_CHAN_B** (6s) — Sau lưng cô, Pip đứng cạnh vách, gật đầu thật khẽ một lần.

*Đêm thứ hai → `S04_HAM`*

### S04_HAM · Quan tài vừa khít một cô gái · 30s

*Đêm thứ hai / Quay đi như không thấy gì: Từ `S01`, `S03_GIAU_CHAN`*

> Đêm 2. Aldric trở mình trong giấc ngủ, lẩm bẩm: 'Đêm mai... trăng tròn.' Bạch Tuyết tháo chìa sắt khỏi đai ông, mở cửa hầm. Dưới hầm: bảy hộp gỗ nhỏ, và ngay dưới giếng trăng là một quan tài kính trống, dài vừa khít chiều cao của cô. Mặt kính phản chiếu gương mặt cô, méo đi. BẠCH TUYẾT: 'Họ làm cái này... cho mình.' Trên đầu cô, sàn gỗ kẽo kẹt. LỰA CHỌN 6.

**S04_HAM_A** (6s) — Đêm 2, lửa lò đã tàn: Aldric trở mình trên giường nhỏ, mắt nhắm, lẩm bẩm trong mơ. Bạch Tuyết nằm trên giường nhỏ, mắt mở trong bóng tối, nín thở nghe.

**ALDRIC (LẨM BẨM TRONG MƠ):** "Đêm mai... trăng tròn."

**S04_HAM_B** (8s) — Ngón tay Bạch Tuyết tháo chìa sắt khỏi đai Aldric từng chút một; ông vẫn ngủ. Bạch Tuyết quỳ bên cửa hầm cạnh bàn, xoay chìa trong ổ, nhấc vòng sắt.

**S04_HAM_C** (7s) — Dưới hầm: bảy hộp gỗ nhỏ dọc tường, quan tài kính trống ngay dưới giếng trăng.

**S04_HAM_D** (9s) — Bạch Tuyết cúi xuống quan tài kính trống, dài vừa khít chiều cao của cô; mặt kính phản chiếu gương mặt cô méo đi; cô thì thầm. Máy thấp nhìn lên cầu thang đá: bụi rơi qua khe cửa hầm, sàn gỗ phía trên kẽo kẹt.

**BẠCH TUYẾT (THÌ THẦM):** "Họ làm cái này... cho mình."

**[LỰA CHỌN 2]**
* **2A (Trả chìa, sáng mai cười như chưa thấy gì)** → `S05_CHAY`
* **2B (Đánh thức Pip)** → `S05_PIP` *(cần cờ PIP_TIN: đi 1A)* · khi bị khóa: Pip chưa tin bạn đủ để kể.
* **2C (Cầm chìa, đánh thức Aldric để đối chất)** → `S05_DOI_CHAT`

### S05_CHAY · Chạy trong đêm trăng tròn · 30s

*Trả chìa, sáng mai cười như chưa thấy gì: Từ `S04_HAM`*

> Chìa sắt đã nằm lại trên đai Aldric. Bữa sáng. ALDRIC: 'Ngủ ngon chứ?' BẠCH TUYẾT: 'Chưa bao giờ ngon hơn.' Đêm 3, trăng tròn. Cô luồn qua cửa sổ tròn, chạy vào rừng; nấm phát quang dưới chân, đèn lồng lắc lư sau lưng. ALDRIC (ngoài khung): 'Bạch Tuyết!' Cô lao tới cây sồi rỗng có dấu móc câu. Một bàn tay đeo găng từ bóng tối bịt miệng cô, kéo cô sụp xuống sau rễ cây (không thấy mặt chủ bàn tay). Kiểm tra ẩn: có DAO THỢ SĂN → S06_THO_SAN; không → END_QUAN_TAI_CHO_SAN.

**S05_CHAY_A** (6s) — Bữa sáng: Aldric ngồi đầu bàn, chìa sắt đã nằm lại trên đai, hỏi mà không ngẩng lên. Bạch Tuyết mỉm cười rạng rỡ quá mức, tay vững vàng cầm bát.

**ALDRIC:** "Ngủ ngon chứ?"

**S05_CHAY_B** (5s) — Bạch Tuyết đáp nhẹ tênh; phía sau mờ, Aldric cầm bánh, nhìn cô.

**BẠCH TUYẾT:** "Chưa bao giờ ngon hơn."

**S05_CHAY_C** (9s) — Đêm 3, trăng tròn: Bạch Tuyết luồn người qua ô cửa sổ tròn, đáp xuống sân đất. Cô chạy vào rừng, nấm phát quang dưới chân, ngoái lại. Sau lưng cô, ba ngọn đèn lồng lắc lư giữa rừng; tiếng gọi vọng tới.

**ALDRIC (GỌI VỌNG, NGOÀI KHUNG):** "Bạch Tuyết!"

**S05_CHAY_D** (10s) — Cây sồi rỗng có dấu móc câu hiện ra trong đêm. Bạch Tuyết lao tới, áp lưng vào thân sồi thở dốc; một bàn tay đeo găng da từ bóng tối bịt chặt miệng cô, kéo cô sụp xuống sau rễ cây.

**[LỰA CHỌN 3]**
* **3A (Bàn tay ấy là của ai?)** → `END_QUAN_TAI_CHO_SAN` *(khi CHƯA có cờ DAO_THO_SAN (?))*
* **3B (Bàn tay ấy là của ai?)** → `S06_THO_SAN` *(cần cờ DAO_THO_SAN: đi (chưa có lựa chọn đặt cờ))* · khi bị khóa: Bạn không có cách nào gọi người bên ngoài khu rừng.

### S05_PIP · Bốn dòng chữ than · 34s

*Đánh thức Pip: Từ `S04_HAM`*

> Đêm 2. Bạch Tuyết lay vai Pip, chỉ xuống hầm rồi chỉ vào ngực mình. Pip kéo khăn quấn cổ xuống: vết sẹo rune bạc chạy ngang cổ họng. Anh chỉ lên vách gỗ cạnh giường, chỗ vệt than bị quệt, nơi có bốn dòng viết từ lâu (không vẽ chữ; Bạch Tuyết đọc thành tiếng): 'BẢY CHÚNG TÔI TỪNG LÀ HIỆP SĨ CỦA VUA. / GƯƠNG BẮT CHÚNG TÔI CANH CÁC CÔ GÁI. / MÁU CÔ GIẢI ĐƯỢC LỜI NGUYỀN. / ALDRIC GIẾT VUA.' Sau lưng họ, Aldric đã ngồi dậy. ALDRIC: 'Cha cô không chịu giao cô cho bà ta. Vì thế ông chết.' Ông đặt một chén gỗ trống lên bàn: 'Ta hết tin Gương rồi. Máu tự nguyện cứu được cả bảy. Còn cô sẽ yếu đi mãi mãi.' LỰA CHỌN 7.

**S05_PIP_A** (7s) — Bạch Tuyết lay vai Pip dậy, chỉ xuống cửa hầm rồi chỉ vào ngực mình. Pip kéo khăn quấn cổ xuống: vết sẹo rune bạc chạy ngang cổ họng.

**S05_PIP_B** (11s) — Pip chỉ lên vách gỗ cạnh giường, nơi bốn dòng than cũ bị quệt nhòe. Bạch Tuyết ghé sát vách, ngón tay lần theo những vệt than nhòe, đọc từng dòng; tay kia che miệng.

**BẠCH TUYẾT (VO, ĐỌC CHỮ THAN):** "Bảy chúng tôi từng là hiệp sĩ của vua. Gương bắt chúng tôi canh các cô gái. Máu cô giải được lời nguyền. Aldric giết vua."

**S05_PIP_C** (6s) — Sau lưng họ, Aldric đã ngồi dậy trên giường từ lúc nào, nói chậm, không chối.

**ALDRIC:** "Cha cô không chịu giao cô cho bà ta. Vì thế ông chết."

**S05_PIP_D** (10s) — Aldric đặt một chén gỗ trống lên bàn, đẩy về phía cô, nói rõ cái giá. Cận chén gỗ trống trên bàn, giữa cô và ông.

**ALDRIC:** "Ta hết tin Gương rồi. Máu tự nguyện cứu được cả bảy. Còn cô sẽ yếu đi mãi mãi."

**[LỰA CHỌN 4]**
* **4A (Tự nguyện cho máu)** → `END_MAU_CHO_BAY_NGUOI`
* **4B (Đẩy chén lại: "Không.")** → `S06_BI_GIAM`

### S05_DOI_CHAT · Quan tài là cho ai? · 33s

*Cầm chìa, đánh thức Aldric để đối chất: Từ `S04_HAM`*

> Đêm 2. Bạch Tuyết giơ chìa sắt ngay trước mặt Aldric. Ông ngồi dậy, không hề bất ngờ. BẠCH TUYẾT: 'Quan tài kính là cho ai?' ALDRIC: 'Cho cô.' Hai người lùn không tên giữ chặt hai tay cô; Pip nép vào vách, lắc đầu. Dưới hầm, Aldric đặt cô vào quan tài và khép nắp. Vòng ký hiệu sáng đỏ. Cô vẫn tỉnh nhưng không nhấc nổi một ngón tay. ALDRIC: 'Gương thề rằng nắp này mở ra thì chúng ta được tự do.'

**S05_DOI_CHAT_A** (6s) — Bạch Tuyết giơ chìa sắt ngay trước mặt Aldric vừa ngồi dậy, hỏi thẳng; ông không hề bất ngờ.

**BẠCH TUYẾT:** "Quan tài kính là cho ai?"

**S05_DOI_CHAT_B** (8s) — Aldric đáp gọn, giọng đều. Hai người lùn không tên trùm mũ từ sau lưng giữ chặt hai tay cô; chìa sắt rơi xuống sàn. Pip nép sát vách gỗ cạnh giường, lắc đầu, bất lực.

**ALDRIC:** "Cho cô."

**S05_DOI_CHAT_C** (9s) — Dưới hầm: Aldric hạ nắp kính xuống trên người Bạch Tuyết nằm trong quan tài, mắt cô mở trừng. Vòng ký hiệu trên nắp sáng đỏ từng chữ một.

**S05_DOI_CHAT_D** (10s) — Aldric quỳ một gối bên quan tài, nói với cô qua lớp kính. Qua mặt kính: Bạch Tuyết vẫn tỉnh, mắt mở, nhưng không nhấc nổi một ngón tay.

**ALDRIC:** "Gương thề rằng nắp này mở ra thì chúng ta được tự do."

*Đêm trăng tròn thứ ba → `END_QUAN_TAI_CHO_SAN`*

### S06_THO_SAN · Bàn tay của thợ săn · 31s

*Bàn tay ấy là của ai? (có DAO THỢ SĂN): Từ `S05_CHAY`*

> Bàn tay ấy là của Garrick. Con dao cô vừa cắm vào thân sồi, ngay dưới dấu móc câu, vẫn còn rung. Đèn lồng đi ngang qua rồi xa dần. GARRICK: 'Bà ta biết đó là tim nai. Bà ta bắt con gái tôi.' Ông rút dao khỏi thân cây, trao cán về phía cô. BẠCH TUYẾT: 'Vậy giúp tôi đưa con bé về.'

**S06_THO_SAN_A** (7s) — Bàn tay ấy là của Garrick: ông nép sau rễ sồi, bịt miệng cô, ngón tay kia đặt lên môi ra hiệu im lặng. Con dao cô vừa cắm vào thân sồi vẫn còn rung.

**S06_THO_SAN_B** (8s) — Đèn lồng của những người lùn đi ngang qua, xa dần. Bìa rừng lặng đi, chỉ còn cây sồi và nấm phát quang.

**S06_THO_SAN_C** (9s) — Garrick hạ tay, thì thào khàn khàn, mắt đỏ hoe. Ông rút dao khỏi thân sồi, xoay cán về phía cô.

**GARRICK (THÌ THÀO):** "Bà ta biết đó là tim nai. Bà ta bắt con gái tôi."

**S06_THO_SAN_D** (7s) — Bạch Tuyết nắm lấy cán dao, nhìn thẳng ông, nói chắc nịch.

**BẠCH TUYẾT:** "Vậy ta cùng đưa con bé về."

*Chờ ở cột mốc đá tới rạng đông → `END_CHAY_CUNG_THO_SAN`*

### S06_BI_GIAM · Nhiều đêm dưới hầm · 32s

*Đẩy chén lại: Từ `S05_PIP`*

> BẠCH TUYẾT: 'Không.' Cửa hầm sập khóa. ALDRIC (vọng từ trên sàn): 'Khi nào đồng ý thì gõ cửa.' Qua giếng trăng, trời đổi ngày rồi đổi đêm, trăng khuyết dần. Cô ngồi tựa vào quan tài trống, không gõ cửa. Một đêm, ổ khóa bật. Pip đứng ở đầu cầu thang, tay run, chìa sắt trong tay. Anh viết bằng than lên lòng bàn tay cô: 'ĐI.' (trên hình: 'GO.').

**S06_BI_GIAM_A** (6s) — Bạch Tuyết đẩy chén gỗ trống trở lại phía Aldric, nói một chữ. Hầm quan tài: bảy hộp gỗ, quan tài kính trống dưới giếng trăng.

**BẠCH TUYẾT:** "Không."

**S06_BI_GIAM_B** (7s) — Cửa hầm sập xuống, tiếng chốt khóa. Bạch Tuyết ngồi bệt dưới sàn, lưng tựa quan tài kính trống, không đứng dậy gõ cửa.

**ALDRIC (VO, VỌNG TỪ TRÊN SÀN):** "Khi nào đồng ý thì gõ cửa."

**S06_BI_GIAM_C** (9s) — Qua giếng trăng, ngày đổi sang đêm rồi lại ngày, trăng khuyết dần; cô vẫn ngồi đó, không gõ cửa.

**S06_BI_GIAM_D** (10s) — Một đêm, ổ khóa bật. Pip đứng ở đầu cầu thang, tay run, cầm chìa sắt. Pip viết bằng than lên lòng bàn tay cô. Lòng bàn tay cô với một chữ than: GO.

*Chạy theo Pip → `END_PIP_MO_KHOA`*

---

### HỆ THỐNG KẾT CỤC

#### END_QUAN_TAI_CHO_SAN · SPECIAL ENDING – KẾT: Quan Tài Đã Chờ Sẵn *(Kết phụ)*

BAD. Mở thẳng bằng hình nhìn qua mặt kính quan tài đã khép: mọi khuôn mặt méo đi. Trăng tròn rơi vào giếng trăng. Hiệp sĩ mũ bạc bước xuống, bảy người lùn quỳ dọc tường. Hắn áp găng sắt lên vòng ký hiệu đỏ, ánh đỏ rời khỏi cô. Aldric nhìn hai bàn tay mình: vẫn nhỏ. CEDRIC: 'Gương chỉ giữ lời với kẻ có ích. Mang quan tài đi.' Ánh sáng tắt dần trên mặt cô, mắt cô vẫn mở. Chữ trên màn hình (VI): BẠN TỈNH. MÃI MÃI. (EN): AWAKE. FOREVER. Gợi ý chơi lại: 'Chạy trốn cần một người chờ bạn ở bìa rừng.'

**END_QUAN_TAI_CHO_SAN_A** (8s) — Nhìn từ trong quan tài lên qua nắp kính đã khép: những bóng người trùm mũ méo mó cúi nhìn vào. Trăng tròn trượt vào miệng giếng trăng. Hiệp sĩ mũ bạc bước xuống cầu thang; bảy người lùn quỳ dọc tường.

**END_QUAN_TAI_CHO_SAN_B** (9s) — Găng sắt áp lên vòng ký hiệu đỏ; ánh đỏ bị hút lên găng. Vòng ký hiệu trên nắp quan tài cháy đỏ. Aldric nhìn hai bàn tay mình: vẫn nhỏ.

**CEDRIC (VO):** "Gương chỉ giữ lời với kẻ có ích. Mang quan tài đi."

**END_QUAN_TAI_CHO_SAN_C** (11s) — Qua kính: ánh đỏ rời khỏi gương mặt Bạch Tuyết, da cô nhợt dần, mắt vẫn mở; quan tài bị nhấc lên.

*Sau kết cục: ⏪ Về đêm cầm chìa: chạy trốn cần một người chờ ở bìa rừng → `S04_HAM` · Chơi lại từ đầu (Phần 1) → tập GM75 · `S01`*

#### END_MAU_CHO_BAY_NGUOI · SPECIAL ENDING – KẾT: Máu Cho Bảy Người *(Kết phụ)*

BITTERSWEET. BẠCH TUYẾT: 'Ta cho các người. Nhưng đây là lựa chọn của ta.' Bình minh trên bậc cửa, chén gỗ ánh đỏ. Bảy người lùn cao dần lên thành bảy người đàn ông. Vết sẹo trên cổ Pip mờ đi, và anh nói câu đầu tiên sau trăm năm: 'Cảm ơn.' Năm người rời đi; Aldric cúi đầu rồi cũng đi. Chỉ Pip ở lại. Bạch Tuyết tái nhợt, tay run, một lọn tóc bạc trắng. [Cắt] Phòng Gương: GƯƠNG: 'Không còn ai là người đẹp nhất nữa.' Hoàng hậu thét lên. Gợi ý chơi lại: 'Giữ máu mình cũng có cái giá của nó.'

**END_MAU_CHO_BAY_NGUOI_A** (7s) — Bạch Tuyết kéo chén gỗ trống về phía mình, nói rõ từng chữ. Bình minh trên bậc cửa: chén gỗ ánh đỏ; bảy bóng người lùn cao dần lên thành bảy người đàn ông.

**BẠCH TUYẾT:** "Ta cho các người. Nhưng đây là lựa chọn của ta."

**END_MAU_CHO_BAY_NGUOI_B** (6s) — Vết sẹo trên cổ Pip mờ đi; anh nói câu đầu tiên sau trăm năm. Aldric cúi đầu rồi quay đi theo năm người kia vào rừng.

**PIP (GIỌNG KHÀN VỠ):** "Cảm ơn."

**END_MAU_CHO_BAY_NGUOI_C** (7s) — Bạch Tuyết ngồi trên bậc cửa, tái nhợt, tay run, một lọn tóc bạc trắng bên thái dương; Pip ở lại bên cô.

**END_MAU_CHO_BAY_NGUOI_D** (10s) — Phòng Gương: mặt người già hiện ra trong sương. Hoàng hậu thét lên trước Gương.

**GƯƠNG (VO):** "Không còn ai là người đẹp nhất nữa."

*Sau kết cục: ⏪ Về lúc Pip kéo khăn: giữ máu mình cũng có cái giá → `S05_PIP` · Chơi lại từ đầu (Phần 1) → tập GM75 · `S01`*

#### END_CHAY_CUNG_THO_SAN · SPECIAL ENDING – KẾT: Chạy Cùng Thợ Săn *(Kết phụ)*

BITTERSWEET. Rạng đông ở cột mốc đá bìa rừng: Garrick phi ngựa xuống con đường từ lâu đài, đứa con gái nhỏ quấn chăn ngồi trước yên (không thấy mặt). Bạch Tuyết đu lên ngồi sau ông; ba người phi qua cột mốc biên giới. [Cắt] Phòng Gương: Hoàng hậu gào lên. Mặt sương của Gương tan, trên mặt kính hiện gương mặt một cô gái tóc đen khác. GƯƠNG: 'Nàng đi rồi. Luôn có người khác.' Chữ trên màn hình (VI): BẠN ĐÃ THOÁT. LỜI NGUYỀN THÌ CHƯA. (EN): YOU ESCAPED. THE CURSE DID NOT. Gợi ý chơi lại: 'Có người trong nhà này đang cố nói với bạn.'

**END_CHAY_CUNG_THO_SAN_A** (8s) — Rạng đông: Garrick phi ngựa xuống con đường từ lâu đài về phía cột mốc đá, một bé gái quấn chăn ngồi trước yên. Bạch Tuyết nắm tay Garrick, đu người lên ngồi sau yên.

**END_CHAY_CUNG_THO_SAN_B** (7s) — Ba người phi ngựa vượt qua cột mốc biên giới, về phía mặt trời mọc.

**END_CHAY_CUNG_THO_SAN_C** (11s) — Mặt người già hiện ra trong sương trên mặt Gương. Phòng Gương: Hoàng hậu gào lên trước Gương. Sương tan, trên mặt kính hiện gương mặt một cô gái tóc đen khác.

**GƯƠNG (VO):** "Nàng đi rồi. Luôn có người khác."

*Sau kết cục: ⏪ Về đêm cầm chìa khóa xuống hầm → `S04_HAM` · ⏪ Về ngày thứ hai: có người trong nhà đang cố nói với bạn → `S01` · Chơi lại từ đầu (Phần 1) → tập GM75 · `S01`*

#### END_PIP_MO_KHOA · SPECIAL ENDING – KẾT: Pip Mở Khóa *(Kết phụ)*

BITTERSWEET. Rạng đông, Pip dẫn cô chạy tới cột mốc đá ở bìa rừng. Anh dừng lại: bàn tay anh chạm vào ranh giới thì hóa xám. Lời nguyền không cho anh rời khu rừng. Anh đẩy cô sang bên kia. BẠCH TUYẾT (VO): 'Anh ấy mở khóa cửa cho mình. Khu rừng sẽ không bao giờ mở cho anh ấy.' Cô ngoảnh lại: Pip đứng một mình, giơ bàn tay đen than vẫy cô. Chữ trên màn hình (VI): BẠN GIỮ ĐƯỢC MÁU MÌNH. MỘT NGƯỜI KHÁC ĐÃ TRẢ GIÁ. (EN): YOU KEPT YOUR BLOOD. SOMEONE ELSE PAID.

**END_PIP_MO_KHOA_A** (8s) — Rạng đông: Pip nắm tay Bạch Tuyết chạy dọc con đường đất tới cột mốc đá bìa rừng. Pip chạm tay vào ranh giới: bàn tay anh hóa xám như đá từ đầu ngón.

**END_PIP_MO_KHOA_B** (7s) — Pip đẩy cô sang bên kia cột mốc; cô loạng choạng bước qua.

**BẠCH TUYẾT (VO):** "Anh ấy mở khóa cửa cho mình. Khu rừng sẽ không bao giờ mở cho anh ấy."

**END_PIP_MO_KHOA_C** (11s) — Bên kia ranh giới, Bạch Tuyết ngoảnh lại. Pip đứng một mình phía sau cột mốc, giơ bàn tay đen than vẫy cô.

*Sau kết cục: ⏪ Về lúc Pip kéo khăn quấn cổ xuống → `S05_PIP` · Chơi lại từ đầu (Phần 1) → tập GM75 · `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

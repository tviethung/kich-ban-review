# KỊCH BẢN PHÂN NHÁNH — PHẢN DIỆN XIN NGHỈ PHÉP

> Seri **Tập làm phản diện** · Tập 01. Nguồn: `C:\Users\dan-ryu\kich_ban_ai_ma\seri Tập làm phản diện\phản diện xin nghỉ phép.docx` (bản 01: 7 nút, 8 kết, cây nhị phân thuần = 15 hậu kỳ).
> **Giới hạn người dùng: tối đa 20 video hậu kỳ (HK = 1 node, tính cả kết).** Bản này dùng **18 HK** (9 cảnh + 9 kết). Dự toán và cách xử lý khi vượt 20 ở mục "Dự toán hậu kỳ".
> **Bản sửa 2 (theo góp ý):** (1) lựa chọn 5A được làm nặng hơn — Lương chìa **giấy bảo lãnh có dấu mẹ Vân Chi**, ký là cứu mẹ, không ký là mẹ bị hỏi tội trước; dấu là giả, lộ ở S05 (5B) và ở kết Karma (5A); (2) bỏ bối cảnh F (thư phòng): Tam điện hạ gặp nàng ở phòng trà phụ (C), còn 8 bộ bối cảnh.
> Giữ: tiền đề, 6 luật chống "phản diện tự hủy", giọng VO, 7 nhân vật chính của nguồn, toàn bộ thông số tạo hình/bối cảnh/đạo cụ, đủ 8 kết của nguồn. Sửa: chốt cơ chế bẫy chén rượu, hội tụ 3 tuyến vào 2 cảnh chung (S04, S05), thêm trục lựa chọn "gia tộc hay sự thật", thêm kết Karma, cờ được đọc thật, tối đa 3 người thoại/cảnh. Chi tiết ở "Ghi chú lệch chuẩn".

| Thẻ tập | |
|---|---|
| Thị trường | Việt Nam (bản nguồn tiếng Việt; bản sản xuất viết tiếng Anh, chưa chốt) · triều đại hư cấu **Đại Ninh**, tiền tính bằng **lượng bạc** · tên Hán Việt hư cấu, không tái dựng lịch sử |
| Thể loại · cơ chế | Xuyên không · cổ trang hư cấu · hài đấu trí · bí ẩn. Linh (27, kiểm soát nội bộ) tỉnh dậy trong thân ác nữ Tô Vân Chi đúng đêm bị vu cáo. Nàng sống sót bằng **lễ nghi và sổ sách** chứ không bằng hào quang; cái giá là chữ ký thật của thân xác cũ trên lô bạc bị rút ruột |
| Chế độ trạng thái | `free` (truyện là chọn đồng minh và chọn cách gánh trách nhiệm, không phải 2 manh mối dạng `house`) |
| `narrative_camera_mode` | `cinematic_storyteller` · VO nội tâm hiện đại của Vân Chi (miệng khép), thoại ngoài cổ phong |
| Bối cảnh chính | A: **Điện Trường Minh** (yến tiệc đêm) · B: **Hành lang phía tây** · C: **Phòng trà phụ** · D: **Phòng nghị sự Ngự sử đài** · *Theo tuyến*: E **Kho lễ vật phía tây** (chỉ S03_KHO + 2 kết) · *Ngoại lệ kết*: G1 quán trà, G2 sân phát bạc, G3 phòng làm việc mới |
| Nhân vật | `to_van_chi` **Tô Vân Chi** (23, người chơi; áo giao lĩnh đỏ rượu vang, trâm ngọc đỏ bên phải, vòng ngọc trắng tay trái, nốt ruồi dưới đuôi mắt trái) · `tham_minh_nguyet` **Thẩm Minh Nguyệt** (22, nữ chính nguyên tác; áo trắng ngà, váy xanh ngọc nhạt, túi vải xanh hông phải) · `tieu_canh_hanh` **Tiêu Cảnh Hành** (28, Tam điện hạ; áo xanh than viền sóng vàng đồng, nhẫn ngọc ngón cái phải) · `phuc_cong_cong` **Phúc công công** (49, nội thị; áo xanh xám, bưng khay) · `luong_thua` **Lương Thừa** (52, cậu ruột, chủ mưu; áo quan tím nâu, nhẫn vàng tay trái) · `a_lac` **A Lạc** (20, thị nữ; áo nâu nhạt, tạp dề kem, đĩa bánh hoa quế) · `ngu_su_han` **Ngự sử Hàn** (45, quan giám sát; áo xanh đen, tập hồ sơ vải nâu) · *Vai phụ không tên*: thái y (không thoại), thư lại, 2 lính, nội thị trực, 6–10 khách yến |
| Cờ là gì? | Cờ là **chứng cứ người chơi thực sự đang giữ** khi tới Ngự sử đài. Game tự nhớ, không hiện thanh điểm. Mỗi tuyến tới S05 mang đúng 1 cờ. **NHÂN CHỨNG** (`co_phuc`): Phúc đã được bảo hộ và khai, kèm bản sao phiếu chuyển khay · **SỔ CỨU TẾ** (`co_so`): Minh Nguyệt đã giao bản sao sổ cứu tế · **LỆNH TRẮNG** (`co_lenh`): Tam điện hạ đã giao lệnh cấp phát chưa điền |
| Cờ | `co_phuc=true`: đặt ở **2A**, đọc ở **S05** (chứng cứ trên bàn) và kiểm tra sau **6A/6B**. Gợi ý khi kết bị khóa: "Bạn chưa bảo vệ người duy nhất dám nói thật." / "You never protected the one man willing to talk." · `co_so=true`: đặt ở **3A**, đọc ở S05 và kiểm tra sau 6A/6B. Gợi ý: "Bạn chưa nghe con gái của người bị kết tội." / "You never heard out the convicted man's daughter." · `co_lenh=true`: đặt ở **3B**, đọc ở S05 và kiểm tra sau 6A/6B. Gợi ý: "Bạn chưa đòi người có quyền đưa ra văn bản của chính hắn." / "You never made the man in power hand over his own order." |
| Kết cục | `END_KIEM_TOAN` (**TRUE** · Phản diện chuyển nghề kiểm toán; cần `co_so`, chọn 6B) · `END_NU_CHINH_LAM_NU_CHINH` (Bittersweet · Nữ chính làm nữ chính, ác nữ đi ăn bánh; cần `co_so`, chọn 6A) · `END_TU_NOP_DON` (Redeem · Ác nữ tự nộp đơn tố mình; cần `co_phuc`, 6A) · `END_GIA_TOC_CON` (Bittersweet · Gia tộc còn, tiếng oan chưa hết; cần `co_phuc`, 6B) · `END_DIEN_HA_KY_BIEN_BAN` (Redeem · Điện hạ cũng phải ký biên bản; cần `co_lenh`, 6A) · `END_CO_CHUC_KHONG_NGHI` (Bittersweet tối · Ác nữ có chức, không có ngày nghỉ; cần `co_lenh`, 6B) · `END_NOI_NHU_CON` (Thắng có giá · Vụ án nổi như cồn; 4A) · `END_MOT_MANG_NGUOI` (Ấm · Một mạng người đáng hơn một màn thắng; 4B) · `END_KARMA_NGUYEN_TAC` (**KARMA** · Đúng như nguyên tác; 5A, chơi lại từ S04) |
| Nhịp (ước lượng) | Hook 3s (chén trên khay + VO "còn một chén nữa là đi tù") · lựa chọn đầu ~giây 35 · lượt chơi 185–280s, trung vị ~280s · 4 lựa chọn trên tuyến chính, 3 trên tuyến kho |

### Sự thật phía sau (cho biên kịch — mỗi kết hé một lớp, không kết nào mâu thuẫn kết khác)
* **Lô Tây–07:** Lương Thừa chuyển bạc cứu tế qua kho lễ vật, cho đúc một phần thành **đồ bạc lễ** (có chén ngọc viền vàng) rồi ghi khống khoản chi. Số bạc còn lại thất thoát.
* **Chữ ký thật:** ba tháng trước, Vân Chi nguyên bản ký **phiếu nhận lô Tây–07** thay cậu ruột ("đồ lễ cho yến mừng thọ nhà Tô") mà không kiểm. Lương giữ bản chính, kho giữ bản lưu.
* **Lệnh trắng:** Tam điện hạ từng đóng ấn một **lệnh cấp phát chưa điền số lượng** để cứu tế nhanh; Lương dùng lệnh ấy hợp thức hóa việc chuyển bạc. Hắn không chiếm bạc, nhưng sai quy trình.
* **Cha Minh Nguyệt** (quan coi kho) phản đối chuyển bạc vào kho Tây nên bị kết tội thất thoát. Minh Nguyệt giữ bản sao sổ cứu tế để minh oan; nàng dự yến để tìm người trình đơn.
* **Cơ chế cái bẫy (chốt):** cái bẫy không phải độc. Chén ngự ban là **một món của lô Tây–07**. Kế hoạch của Lương: Vân Chi nhận và uống trước cả điện, **không ai ghi người giao**; sau đó người của Lương "phát hiện" chén là tang vật của vụ bạc cứu tế, đối chiếu phiếu nhận có chữ ký nàng → nàng thành kẻ giữ tang vật, Lương vô can. Trong nguyên tác, Minh Nguyệt nhận ra ký hiệu của vụ án cha mình và đứng lên chất vấn; Vân Chi cũ hắt rượu vào nàng → thêm tội "hại Thẩm cô nương" → bị giam (chương 12). Vì vậy **có biên nhận ghi người giao (1A)** hoặc **niêm phong không chạm (1B)** đều phá được cái bẫy ngay đêm đó. Nhưng chữ ký cũ vẫn còn.
* **Phúc công công** đã thấy ký hiệu dưới đáy chén, giữ **bản sao phiếu chuyển khay** ghi tên thuộc hạ Lương là người giao. Ông chỉ dám khai khi được bảo hộ hoặc có biên nhận.
* **Thái y** kiểm chén: chưa thấy dấu hiệu độc chất trong phạm vi kiểm tra. Không ai kết luận có độc chỉ từ màu rượu.
* **Giấy bảo lãnh giả:** Lương đã chuẩn bị sẵn một giấy bảo lãnh lô Tây–07 đóng **dấu riêng của Tô phu nhân** (mẹ Vân Chi, em gái Lương). Dấu được khắc lại từ bản in cũ; dấu thật của bà có **một vết sứt ở góc trên phải** mà bản khắc lại không có. Ban đêm, dưới đèn lồng, không ai phân biệt được. Lương dùng tờ này để ép cháu ký nhận lỗi. Mẹ Vân Chi không biết gì về lô Tây–07.
* **Ở mọi kết (trừ Karma) Lương bị đưa ra xét xử**; các kết khác nhau ở ai được minh oan, bạc về nhanh hay chậm, Vân Chi trả giá gì và còn ngày nghỉ hay không.

### Luật chống "phản diện tự hủy" (giữ nguyên từ nguồn)
1. Không nói tiếng Anh, thuật ngữ hiện đại, tên ứng dụng hay câu đùa xuyên thời đại trước NPC. Suy nghĩ hiện đại chỉ ở VO nội tâm; miệng khép, NPC không nghe.
2. Không tự xưng người xuyên không, không nói biết trước tương lai, không gọi ai là nam chính/nữ chính khi đối thoại.
3. Không tin tuyệt đối nguyên tác; chỉ hành động khi có bằng chứng, quan sát hoặc đường lui. Không tự mở niêm phong, không nếm rượu nghi vấn, không giật đạo cụ.
4. Giữ vai tiểu thư: xưng "thần nữ" trước hoàng tộc, "ta" với gia nhân, gọi "cô nương"/"đại nhân" đúng vai vế.
5. Không độc thoại thú nhận âm mưu trước đối thủ. Không bỏ mặc người biết chuyện; không đánh cược mạng chỉ để chứng minh mình thông minh.
6. Được chọn sai về đạo đức hoặc chấp nhận rủi ro có tính toán (5A là rủi ro có lý do: bảo vệ mẹ và gia tộc). Không có lựa chọn ngớ ngẩn; thông minh không đồng nghĩa toàn thắng.

**Cơ chế hài:** vẻ ngoài bình tĩnh, trong đầu hoảng loạn có phương pháp. Đối thủ chờ ác nữ nổi giận; nàng hỏi biên nhận, người chứng kiến, danh sách khách. Câu đùa lặp: **xin nghỉ phép** (gài ở S01, nhắc ở S02_A, trả ở lựa chọn 6 và các kết), **bánh hoa quế**, "quy củ" bị dùng ngược để tự vệ. Không meme chữ nổi.

### Định hướng nhịp (cho Mức 3, không phải shot list)
* Mỗi cảnh mở **giữa hành động**; cảnh có nhiều đường vào (S04) mở trung tính.
* Tối đa 3 người có thoại/cảnh; ≤ 2 nhân vật có tên trong một khung (bắt buộc). Cảnh đông người (S01, S02_A) chia shot đôi/insert; nhân vật thứ ba chỉ là bóng mờ hậu cảnh không lộ mặt rõ.
* Mọi chữ (Tây–07, biên nhận, tờ trình, con dấu) **ghép hậu kỳ**.
* Lựa chọn hiện trên khung cuối, không đếm ngược.

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A · Chén ngự ban trên khay · góc phiếu Tây–07 dưới tay Phúc · còn một chén nữa là đi tù"] --> C1{"LỰA CHỌN 1: Nhận chén ngự ban thế nào?"}
    C1 -->|"1A · Xin công công lập biên nhận trước mặt khách"| S02_A["S02_A · A · Một tờ giấy làm cả điện im lặng · Ngự sử Hàn hỏi Tây–07 là lô nào"]
    C1 -->|"1B · Xin niêm phong chén, giữ kín theo quy củ"| S02_B["S02_B · B · Giữ chén, giữ bí mật · một người có thông tin, một người có quyền"]
    S02_A --> C2{"LỰA CHỌN 2: Hàn chỉ làm kịp một việc trước. Việc nào?"}
    C2 -->|"2A · Bảo hộ Phúc, lấy lời khai trước (đặt cờ NHÂN CHỨNG)"| S03_LOI_KHAI["S03_LOI_KHAI · C · Nhân chứng nói thật · chữ ký trên phiếu nhận là của nàng"]
    C2 -->|"2B · Kiểm kho Tây–07 ngay, trước khi hồ sơ biến mất"| S03_KHO["S03_KHO · E · Kiểm kho · ác nữ tự mở hồ sơ của mình · Phúc run tay"]
    S02_B --> C3{"LỰA CHỌN 3: Một người có thông tin, một người có quyền. Tìm ai?"}
    C3 -->|"3A · Mời Thẩm Minh Nguyệt nói chuyện ở phòng trà (đặt cờ SỔ CỨU TẾ)"| S03_MINH_NGUYET["S03_MINH_NGUYET · C · Nữ chính cũng không tin cốt truyện"]
    C3 -->|"3B · Theo lời truyền đến gặp Tam điện hạ (đặt cờ LỆNH TRẮNG)"| S03_THU_PHONG["S03_THU_PHONG · C · Nam chính không hề vô can · lệnh đóng ấn chưa điền"]
    S03_KHO --> C4{"LỰA CHỌN 4: Lương đứng cạnh, Phúc run tay. Lấy lời khai ở đâu?"}
    C4 -->|"4A · Đối chất ngay tại kho, ghi từng câu"| END_NOI_NHU_CON(["ENDING · Vụ Án Nổi Như Cồn"])
    C4 -->|"4B · Niêm kho, đưa Phúc về đài khai riêng"| END_MOT_MANG_NGUOI(["ENDING · Một Mạng Người Đáng Hơn Một Màn Thắng"])
    S03_LOI_KHAI --> S04["S04_CAU_RA_GIA · B · Cậu ruột chặn đường · giấy bảo lãnh có dấu của mẹ · tờ trình nhận lỗi chỉ thiếu chữ ký"]
    S03_MINH_NGUYET --> S04
    S03_THU_PHONG --> S04
    S04 --> C5{"LỰA CHỌN 5: Ký nhận lỗi để mẹ không bị hỏi tội?"}
    C5 -->|"5A · Ký để cứu mẹ, đổi lấy lời hứa cậu hoàn bạc trong ba ngày"| END_KARMA_NGUYEN_TAC(["KARMA ENDING · Đúng Như Nguyên Tác"])
    C5 -->|"5B · Không ký. Mang cả giấy bảo lãnh đến Ngự sử đài đối chiếu"| S05["S05_DOI_CHAT · D · Đối chất ở Ngự sử đài · chứng cứ trên bàn đổi theo cờ"]
    S05 --> C6{"LỰA CHỌN 6: Hồ sơ đã đủ. Xin nghỉ phép hay ở lại gánh việc?"}
    C6 -->|"6A · Công khai hết, kể cả lỗi của mình, rồi xin lui khỏi cung"| CHK_A{"Kiểm tra: chứng cứ nào trên bàn?"}
    C6 -->|"6B · Chưa công bố, nhận việc truy thu bạc dưới giám sát"| CHK_B{"Kiểm tra: chứng cứ nào trên bàn?"}
    CHK_A -->|"Có cờ NHÂN CHỨNG (đi 2A)"| END_TU_NOP_DON(["ENDING · Ác Nữ Tự Nộp Đơn Tố Mình"])
    CHK_A -->|"Có cờ SỔ CỨU TẾ (đi 3A)"| END_NU_CHINH_LAM_NU_CHINH(["ENDING · Nữ Chính Làm Nữ Chính, Ác Nữ Đi Ăn Bánh"])
    CHK_A -->|"Có cờ LỆNH TRẮNG (đi 3B)"| END_DIEN_HA_KY_BIEN_BAN(["ENDING · Điện Hạ Cũng Phải Ký Biên Bản"])
    CHK_B -->|"Có cờ NHÂN CHỨNG (đi 2A)"| END_GIA_TOC_CON(["ENDING · Gia Tộc Còn, Tiếng Oan Chưa Hết"])
    CHK_B -->|"Có cờ SỔ CỨU TẾ (đi 3A)"| END_KIEM_TOAN(["TRUE ENDING · Phản Diện Chuyển Nghề Kiểm Toán"])
    CHK_B -->|"Có cờ LỆNH TRẮNG (đi 3B)"| END_CO_CHUC_KHONG_NGHI(["ENDING · Ác Nữ Có Chức, Không Có Ngày Nghỉ"])
```

---

### S01 · Bối cảnh A · NỘI · ĐIỆN TRƯỜNG MINH · ĐÊM YẾN
**Nhân vật có thoại:** Vân Chi, Phúc, Lương (3) · **Có mặt không thoại:** Cảnh Hành trên bục, Minh Nguyệt bàn phía đông, A Lạc sau vai trái Vân Chi, khách yến · **Đạo cụ neo:** P01a chén ngọc trên khay P02, góc phiếu P03 dưới tay Phúc
**Mở:** cận chén rượu hổ phách trên khay, tiếng đàn dây xa. **Kết:** khay vẫn trong tay Phúc, không ai chạm chén; mắt Vân Chi nhìn thẳng.

Cận chén trên khay. Vân Chi mở mắt, ngón cái chạm vòng ngọc trái. Chớp hình trang truyện (overlay chủ quan, không chữ hiện đại).

**VÂN CHI (VO):** Tỉnh dậy thành ác nữ. Còn đúng một chén nữa là đi tù. Ngày đầu đi làm, xin nghỉ phép được không?

Phúc dừng bên phải nàng, khay ngang bụng.

**PHÚC:** Tô cô nương, Tam điện hạ ban rượu.

Nàng đưa hai tay lên nhận lễ, dừng trước khi chạm chén.

**VÂN CHI:** Thần nữ tạ ân điện hạ.

**LƯƠNG** *(từ bàn gần bục, cười)*: Cháu ta vốn tửu lượng tốt. Điện hạ đã ban, sao còn do dự?

Minh Nguyệt nhìn khay. Vân Chi thấy góc phiếu dưới tay Phúc: ký hiệu **Tây–07** (ghép hậu kỳ).

**VÂN CHI (VO):** Người giục uống thường không phải người chịu trách nhiệm.

Trên bục, Cảnh Hành khẽ nghiêng đầu về phía Phúc. Phúc cúi người truyền lời:

**PHÚC:** Điện hạ hỏi, cô nương có điều gì muốn nói?

**VÂN CHI** *(mỉm cười một nhịp)*: Thần nữ chỉ e có sai sót trong việc nhận lễ, phụ lòng điện hạ.

Ngón tay Phúc siết mép khay.

**VÂN CHI (VO):** Một là làm rõ trước mặt mọi người. Hai là giữ chén lại, rồi tìm người cùng phe.

**[LỰA CHỌN 1 — Nhận chén ngự ban thế nào?]**
* **1A (xin công công lập biên nhận trước mặt khách: "Xin công công ghi tên người giao, người nhận và tình trạng chén. Thần nữ xin cùng ký.")** → `S02_A`: biên nhận có người chứng kiến; Lương biết nàng đã cảnh giác.
* **1B (xin niêm phong chén, giữ kín theo quy củ: "Thần nữ xin phép giữ chén để kiểm tra cùng thái y, sau đó sẽ tạ ân điện hạ.")** → `S02_B`: Cảnh Hành gật đầu cho phép; khách không biết chi tiết.

---

### S02_A · Bối cảnh A · NỘI · ĐIỆN TRƯỜNG MINH (GÓC BÀN PHÍA TÂY) · ĐÊM
**Nhân vật có thoại:** Vân Chi, Lương, Hàn · **Không thoại:** Phúc, thư lại, thái y, A Lạc · **Đạo cụ neo:** P03 biên nhận mới (trạng thái: vừa ký, dấu đỏ)
**Mở:** ngay hành động vừa chọn — thư lại đặt bút cạnh khay, Phúc chỉ vào ô "người giao". **Kết:** Hàn đứng giữa Vân Chi và Phúc, tay cầm biên nhận, chờ nàng trả lời.

Thư lại ghi biên nhận. Phúc gật đầu chỉ vào ô người giao: thuộc hạ nhà Lương. Thái y kiểm chén theo lệnh, lắc đầu với thư lại: chưa thấy dấu hiệu độc chất. Chén được lật cho thư lại chép ký hiệu đáy rồi đặt lại khay (P01c → P01b).

**LƯƠNG:** Chỉ là chén rượu, cần gì nhiều giấy thế?

**VÂN CHI:** Cậu dạy cháu cẩn trọng, cháu nào dám quên.

Lương cười cứng. Ngự sử Hàn từ lối giữa bước tới, thư lại cúi chào, xướng "Ngự sử Hàn đại nhân". Hàn đọc biên nhận.

**HÀN:** Tây–07 là lô nào?

Phúc né mắt về phía hành lang. Lương đứng dậy, chỉnh tay áo, rời bàn.

**VÂN CHI (VO):** Từ bị cáo thành người đi nộp đơn. Tiến bộ đáng kể.

Hàn đưa thêm một tờ cho nàng ký làm người nhận.

**VÂN CHI:** Đại nhân, thần nữ ký xong có được xin nghỉ một hôm?

**HÀN:** Ký xong rồi tính. Ta làm kịp một việc trước: ghi lời khai của nội thị, hoặc xin lệnh kiểm kho ngay. Việc sau còn tùy chứng cứ.

**[LỰA CHỌN 2 — Hàn chỉ làm kịp một việc trước]**
* **2A (bảo hộ Phúc, lấy lời khai trước: "Xin đại nhân bảo hộ công công, rồi ghi lời khai theo đúng phép.")** → `S03_LOI_KHAI` · đặt `co_phuc`: nhân chứng an toàn, kho chưa kiểm.
* **2B (kiểm kho Tây–07 ngay: "Xin đại nhân lập tức xin lệnh đối chiếu lô Tây–07. Thần nữ xin có mặt với tư cách người nhận.")** → `S03_KHO`: giữ hồ sơ kịp thời, nhưng Phúc chưa được bảo hộ.

---

### S02_B · Bối cảnh B · NỘI · HÀNH LANG PHÍA TÂY · ĐÊM
**Nhân vật có thoại:** Vân Chi, Phúc, A Lạc · **Không thoại:** nội thị trực; Minh Nguyệt xuất hiện cuối cảnh · **Đạo cụ neo:** P04 hộp niêm phong (trạng thái: niêm nguyên)
**Mở:** ngay hành động vừa chọn — đầu hành lang sát cửa điện, Phúc đặt chén vào hộp trước mặt Vân Chi và nội thị trực. **Kết:** Vân Chi đứng giữa hành lang, nhìn hai hướng: Minh Nguyệt ở cuối hành lang, Phúc chờ dẫn đường về phía phòng trà phụ.

Phúc đặt chén vào hộp, kéo nắp, dán giấy niêm, ký tên.

**PHÚC:** Nô tài sẽ giữ đến khi điện hạ cho phép kiểm tra.

**VÂN CHI:** Xin ghi thêm tên hai người chứng kiến lên phiếu.

**VÂN CHI (VO):** Niêm phong xong. Giờ phải tìm người không muốn mình biến mất.

A Lạc chạy tới với đĩa bánh hoa quế (4 bánh).

**A LẠC:** Tiểu thư, lúc nãy người không làm khó Thẩm cô nương sao?

**VÂN CHI:** Ta bận.

**A LẠC:** Bận gì ạ?

**VÂN CHI:** Bận sống cho tử tế. *(nhón một bánh — còn 3)*

A Lạc chớp mắt hai lần. Phúc ghé sát, nói nhỏ:

**PHÚC:** Chén là từ kho Tây. Nô tài có phiếu chuyển, nhưng không dám tự ý giao. Điện hạ cho người truyền: điện hạ đợi cô nương ở phòng trà phụ.

Cuối hành lang, Minh Nguyệt đứng dưới đèn lồng, hai tay giữ túi vải xanh, nhìn thẳng về phía nàng.

**VÂN CHI (VO):** Một người có thông tin, một người có quyền. Cả hai đều không phải quỹ từ thiện.

**[LỰA CHỌN 3 — Tìm ai?]**
* **3A (mời Minh Nguyệt: "Thẩm cô nương, ta muốn hỏi chuyện kho Tây. Chúng ta nói ở phòng trà được chứ?")** → `S03_MINH_NGUYET` · đặt `co_so`: phải chia sẻ thông tin bất lợi cho mình.
* **3B (theo lời truyền đến gặp điện hạ: "Xin công công dẫn đường. Thần nữ muốn điện hạ cho phép tra xét chén rượu.")** → `S03_THU_PHONG` · đặt `co_lenh`: có quyền tiếp cận hồ sơ cao cấp, dễ thành quân cờ.

---

### S03_LOI_KHAI · Bối cảnh C · NỘI · PHÒNG TRÀ PHỤ (HÀN MƯỢN LẤY LỜI KHAI) · ĐÊM
**Nhân vật có thoại:** Vân Chi, Hàn, Phúc · **Không thoại:** thư lại, 1 lính ngoài cửa · **Đạo cụ neo:** P08 phiếu nhận lô cũ (chữ ký Tô Vân Chi)
**Mở:** ngay hành động vừa chọn — lính đứng sau Phúc, Hàn kéo cửa trượt phòng trà, ra hiệu Phúc ngồi. **Kết:** Hàn dẫn Phúc ra cửa; Vân Chi một mình bước ra hành lang phía tây.

Phúc ngồi, hai tay đặt trên đùi, đứng nghiêm như tượng dù đang ngồi. Thư lại mài mực.

**PHÚC:** Người của Lương đại nhân đưa chén từ lô Tây–07, dặn nô tài đợi Tô cô nương uống xong rồi mới báo "mất đồ lễ".

Ông rút bản sao phiếu chuyển khay từ tay áo. Thư lại chép tên người giao. Hàn mở tập hồ sơ vải nâu, đặt cạnh đó một tờ giấy ngả nâu.

**HÀN:** Lương đại nhân nộp tờ này từ chiều, để "tự bảo vệ". Chữ ký nhận lô là của cô nương.

Cận chữ ký (ghép hậu kỳ). Ngón cái Vân Chi chạm vòng ngọc.

**VÂN CHI (VO):** Tuyệt. Không phải ký nhầm hôm nay. Là ký nhầm từ kiếp trước của cái thân này.

**VÂN CHI:** Thần nữ không chối chữ ký của mình.

**HÀN:** Nhận lô đồ lễ không chứng minh đã nhận bạc. Cô nương tự đến đài trong nửa canh giờ. Ta đưa công công đi trước.

**PHÚC** *(đứng dậy, cúi thấp)*: Cô nương… đi đường hành lang tây, đừng đi một mình quá lâu.

→ `S04_CAU_RA_GIA`

---

### S03_KHO · Bối cảnh E · NỘI · KHO LỄ VẬT PHÍA TÂY · ĐÊM
**Nhân vật có thoại:** Hàn, Lương, Phúc · **Vân Chi chỉ có VO trong cảnh này** (càng nguy hiểm càng ít nói) · **Không thoại:** thư lại, 2 lính · **Đạo cụ neo:** P09 hòm Tây–07 (trạng thái: đóng niêm → mở sau đối chiếu thẻ), P05 sổ kho
**Mở:** ngay hành động vừa chọn — Hàn giơ lệnh, lính đứng hai bên cửa kho, Vân Chi đứng ngoài vùng hòm. **Kết:** Phúc ở khu an toàn cạnh cửa, tay run; Lương đứng bên kệ phải; Vân Chi nhìn Phúc rồi nhìn sổ.

Thư lại đối chiếu thẻ tre rồi mới mở hòm Tây–07. Sổ kho: lô bạc đã điều chuyển thành lễ vật, số lượng không khớp chứng từ đóng gói.

**HÀN:** Bạc vào kho là bạc cứu tế. Ra khỏi kho lại thành đồ lễ. Ai ký nhận?

**LƯƠNG** *(đưa phiếu nhận lô)*: Cháu ta. Ta chỉ giao hàng.

Hàn đối chiếu với bản lưu trong sổ, gật đầu: chữ ký thật.

**VÂN CHI (VO):** Cốt truyện bảo mình ghen. Hóa ra mình còn kiêm người nhận hàng. Thật đa nhiệm.

Một lính báo nhỏ với Hàn. Phúc được đưa vào, đứng sát cửa.

**PHÚC:** Người của Lương đại nhân vừa tới hỏi bản sao phiếu chuyển. Nô tài xin khai, nhưng xin đừng để nô tài trở về chỗ cũ.

**LƯƠNG:** Nội thị nói bừa cũng có thể thành tội.

**HÀN:** Ta có thể đối chất ngay với những người có mặt. Hoặc niêm kho, đưa người và hồ sơ về đài rồi khai riêng.

**VÂN CHI (VO):** Thắng ở đây thì nhanh. Nhưng người run tay kia sẽ phải sống tiếp sau đêm nay.

**[LỰA CHỌN 4 — Lấy lời khai ở đâu?]**
* **4A (đối chất ngay tại kho: "Xin ghi từng câu hỏi đáp. Công công chỉ cần nói điều mình biết.")** → `END_NOI_NHU_CON`: Lương không sửa lời được nữa; Phúc chịu áp lực trước mặt mọi người.
* **4B (niêm kho, đưa Phúc về đài: "Xin đại nhân niêm sổ, đưa công công về đài khai riêng. Không để ai tự ý tiếp xúc.")** → `END_MOT_MANG_NGUOI`: giữ được người và chứng cứ, điều tra kéo dài.

---

### S03_MINH_NGUYET · Bối cảnh C · NỘI · PHÒNG TRÀ PHỤ · ĐÊM
**Nhân vật có thoại:** Vân Chi, Minh Nguyệt, A Lạc · **Đạo cụ neo:** P06 sổ cứu tế (trạng thái: trong túi → trên bàn, Minh Nguyệt chưa buông tay → giao)
**Mở:** ngay hành động vừa chọn — Minh Nguyệt bước qua cửa trượt trước, ngồi bên phải; Vân Chi ngồi bên trái; A Lạc đứng gần cửa với đĩa bánh. **Kết:** Minh Nguyệt cầm sổ rời phòng trước; Vân Chi bước ra hành lang phía tây.

Minh Nguyệt mở túi, đặt sổ cứu tế lên bàn, tay vẫn đè lên bìa.

**MINH NGUYỆT:** Cha ta từng phản đối chuyển bạc vào kho Tây. Ông bị kết tội ngay sau đó.

**VÂN CHI** *(đặt phiếu niêm chén cạnh sổ)*: Ta cũng đang tìm lô Tây–07.

Minh Nguyệt lật bản sao chứng từ trong sổ, xoay về phía nàng.

**MINH NGUYỆT:** Tên cô nương nằm trên phiếu nhận.

**VÂN CHI (VO):** Nữ chính có chứng cứ, còn mình có chữ ký. Một cuộc gặp gỡ rất cân bằng.

**VÂN CHI:** A Lạc, thư cũ trong phòng ta, hộp gỗ ngăn thứ hai. Mang bản phiếu nhận lại đây.

A Lạc chạy đi, trở lại với bản sao phiếu nhận. Hai bản khớp. A Lạc đặt đĩa bánh lên góc bàn, xa sổ.

**A LẠC:** Tiểu thư, nhà mình… có sao không?

**MINH NGUYỆT:** Ta không cần cô xin lỗi suông. Hồ sơ phải đến tay Ngự sử, không qua người nhà cô.

**VÂN CHI:** Vậy cô đi trước. Để không ai nói cô bị ta ép.

Minh Nguyệt buộc dây sổ, cầm đi. Ra tới cửa, nàng dừng một nhịp, không quay lại.

**MINH NGUYỆT:** Hành lang tây có người của cậu cô.

→ `S04_CAU_RA_GIA`

---

### S03_THU_PHONG · Bối cảnh C · NỘI · PHÒNG TRÀ PHỤ (TAM ĐIỆN HẠ MƯỢN) · ĐÊM
**Nhân vật có thoại:** Vân Chi, Cảnh Hành, Phúc · **Không thoại:** thái y · **Đạo cụ neo:** P07 lệnh cấp phát chưa điền (dấu đỏ, mục số lượng trống)
**Mở:** ngay hành động vừa chọn — Phúc kéo cửa trượt, dẫn Vân Chi vào, đặt hộp niêm lên bàn trà; Cảnh Hành đã ngồi bên phải, xoay nhẫn, cạnh hắn là **hộp hồ sơ sơn đen** hắn mang theo. **Kết:** Cảnh Hành cầm lệnh đứng dậy; Vân Chi lui ra hành lang phía tây.

Thái y kiểm chén theo lệnh hoàng tử, giấy niêm rách có chủ ý (P04 mở, P01c). Phúc lật đáy chén: Tây–07. Ông giao bản sao phiếu chuyển dưới lệnh.

**CẢNH HÀNH:** Chuyện này, nàng muốn gì?

**VÂN CHI:** Một lời giải thích có chứng từ.

Hắn mở hộp hồ sơ sơn đen, đặt ra hai tờ: lệnh đã đóng ấn chưa điền số lượng, và phiếu nhận cũ Lương trình trước yến.

**CẢNH HÀNH:** Ta muốn cứu tế nhanh. Hắn lợi dụng lệnh ấy. Còn chữ ký này là của nàng.

**VÂN CHI (VO):** Nam chính ký giấy trắng. Ác nữ ký nhận hàng. Đúng là một đội hình đáng lo.

**VÂN CHI:** Điện hạ có thể giao cả hai văn bản cho Ngự sử chứ?

Hắn ngừng xoay nhẫn.

**CẢNH HÀNH:** Nếu văn bản này bị công bố, người tranh ngôi sẽ không bỏ qua.

**VÂN CHI:** Thần nữ không dám tự ý định tội. Chỉ xin việc tra xét không bỏ sót bất cứ ai.

Khóe miệng hắn nhếch một bên. Hắn gấp lệnh, đứng dậy.

**CẢNH HÀNH:** Lệnh này ta tự giao Hàn. Nàng đi đường hành lang tây.

→ `S04_CAU_RA_GIA`

---

### S04_CAU_RA_GIA · Bối cảnh B · NỘI · HÀNH LANG PHÍA TÂY · ĐÊM KHUYA
*Cảnh hội tụ: 3 đường vào (S03_LOI_KHAI, S03_MINH_NGUYET, S03_THU_PHONG). Mở trung tính, không nhắc chứng cứ của tuyến nào.*
**Nhân vật có thoại:** Vân Chi, Lương (2) · **Đạo cụ neo:** P15 tờ trình nhận lỗi viết sẵn (trạng thái: chưa ký) · P16 giấy bảo lãnh có dấu Tô phu nhân (tối đa 2 vật có chữ trong một shot)
**Mở:** Vân Chi một mình bước dọc hành lang về phía cửa đi Ngự sử đài, bóng trăng kéo dài, trúc đung đưa. **Kết (5B):** Vân Chi đi trước, tay cầm tờ bảo lãnh; Lương theo sau nửa bước, cả hai qua cửa cuối hành lang. **Kết (5A):** Lương gấp tờ trình đã ký cho vào tay áo, đốt tờ bảo lãnh trên đèn lồng.

Lương bước ra từ bóng cột, chặn giữa lối. Nụ cười không tới mắt; ngón tay vuốt nhẫn vàng.

**LƯƠNG:** Cháu đi đâu muộn thế? Ngự sử đài không phải chỗ cho tiểu thư nhà Tô.

**VÂN CHI:** Đại nhân gọi, cháu không dám không đến.

Ông rút từ tay áo một tờ trình đã viết sẵn, chỉ thiếu chữ ký, giơ dưới đèn lồng (chữ ghép hậu kỳ).

**LƯƠNG:** Cháu chỉ cần nhận là mình sơ suất làm thất lạc đồ lễ. Lỗi nhỏ, nhà ta đền. Ba ngày, cậu hoàn bạc. Không ai phải ra công đường.

**VÂN CHI (VO):** Câu đầu tiên người ta học trong nghề: không ký thứ mình không viết.

Nàng không đưa tay. Lương rút tờ thứ hai, giơ sát đèn: **giấy bảo lãnh lô Tây–07, cuối tờ là dấu son của Tô phu nhân** (cận dấu, ghép hậu kỳ).

**LƯƠNG** *(hạ giọng)*: Mẹ cháu đứng tên bảo lãnh. Sáng mai đài mở hồ sơ, người đầu tiên bị giải đi là bà ấy. Cháu ký nhận sơ suất, tờ này cậu đốt ngay trước mặt cháu.

Ngón cái nàng chạm vòng ngọc trái. Nàng nhìn con dấu, rồi nhìn cửa cuối hành lang.

**VÂN CHI (VO):** Dấu của mẹ. Đêm tối, không có bản đối chiếu. Đúng loại giấy mình từng dạy người khác đừng tin. Nhưng nếu nó là thật…

**VÂN CHI:** Cậu cho cháu xem kỹ con dấu.

**LƯƠNG** *(rút tờ bảo lãnh về một nhịp)*: Xem kỹ thì sáng mai mẹ cháu xem ở công đường.

**VÂN CHI (VO):** Ký thì có thể cứu mẹ đêm nay. Không ký thì đặt cược mẹ vào một con dấu mình chưa kiểm.

**[LỰA CHỌN 5 — Ký tờ trình để giữ nhà họ Tô?]**
* **5A (ký để cứu mẹ: "Cháu ký. Cậu đốt tờ kia trước mặt cháu. Ba ngày, cậu phải hoàn đủ.")** → `END_KARMA_NGUYEN_TAC`: rủi ro có tính toán để bảo vệ mẹ; không có chứng cứ nào cứu được người tự nhận tội.
* **5B (không ký, giữ tờ bảo lãnh: "Nếu mẹ có tội, đài sẽ xét. Nếu dấu là giả, cậu sẽ phải giải thích. Mời cậu cùng đến Ngự sử đài, mang theo tờ này.")** → `S05_DOI_CHAT`: đặt cược an nguy của mẹ vào việc đối chiếu; mất chỗ dựa gia tộc.

---

### S05_DOI_CHAT · Bối cảnh D · NỘI · PHÒNG NGHỊ SỰ NGỰ SỬ ĐÀI · ĐÊM KHUYA
*Cảnh hội tụ: 3 tuyến cùng một cảnh. Chỉ khác **1 insert chứng cứ trên bàn + 1 câu Hàn đọc** theo cờ (không tính HK mới).*
**Nhân vật có thoại:** Vân Chi, Hàn, Lương (3) · **Không thoại:** thư lại, 2 lính ngoài cửa · **Đạo cụ neo:** P08 phiếu nhận lô cũ + chứng cứ theo cờ + P16 giấy bảo lãnh (đối chiếu dấu)
**Mở:** Vân Chi bước qua cửa, Lương theo sau nửa bước; Hàn ngồi giữa bàn dài, thư lại bên phải. **Kết:** Hàn đặt bút xuống, chờ; Vân Chi nhìn bút trên bàn.

Hàn đặt phiếu nhận lô cũ ra giữa bàn. Bên cạnh là chứng cứ đã tới đài trước nàng:

| Cờ | Insert trên bàn | Hàn đọc |
|---|---|---|
| `co_phuc` | Bản sao phiếu chuyển khay P03 + lời khai Phúc có điểm chỉ | "Nội thị khai: người giao chén là thuộc hạ Lương đại nhân." |
| `co_so` | Sổ cứu tế P06 mở ở trang Tây–07 | "Sổ cứu tế ghi thiếu ba nghìn lượng, đúng lô cô nương ký nhận." |
| `co_lenh` | Lệnh cấp phát chưa điền P07, dấu đỏ | "Lệnh của Tam điện hạ, mục số lượng để trống. Người điền là ai?" |

**LƯƠNG:** Ta đã giao hàng đủ cho cháu. Giấy trắng mực đen.

**HÀN:** Nhận lô đồ lễ không chứng minh đã nhận đủ bạc. Còn chứng cứ này thì chỉ về một hướng.

Vân Chi đặt tờ bảo lãnh lên bàn. Thư lại lấy từ kệ hồ sơ một bản khai gia sản có dấu thật của Tô phu nhân, đặt cạnh. Cận hai con dấu: bản thật **sứt góc trên phải**, bản bảo lãnh nguyên vẹn.

**HÀN:** Dấu khắc lại. Ai làm giả giấy bảo lãnh, ta ghi thêm một tội.

**VÂN CHI (VO):** Mẹ an toàn. Kiểm tra trước, cảm động sau.

Lương nhìn chứng cứ, giọng nhỏ đi, rồi đổi sang đe dọa:

**LƯƠNG:** Chuyện này ra ngoài, họ Tô mang tiếng ba đời.

**HÀN** *(không ngẩng lên)*: Họ Tô có tiếng hay không là việc của họ Tô. Bạc của dân là việc của đài. *(ra hiệu lính đưa Lương sang phòng bên)*

Lương bị dẫn ra. Hàn quay về phía Vân Chi, đẩy một tờ giấy trắng và cây bút.

**HÀN:** Phần của cô nương: chữ ký thật, lỗi thật. Cô có thể xin công khai toàn bộ, kể cả phần mình, rồi lui khỏi cung chờ xét. Hoặc chưa công bố, ở lại nhận việc truy thu dưới sự giám sát của ta.

**VÂN CHI:** Lui khỏi cung… có tính là nghỉ phép không, đại nhân?

**HÀN:** Không.

**VÂN CHI (VO):** Xin nghỉ, hay ở lại gánh việc. Ở thế giới nào cũng là câu hỏi khó nhất.

**[LỰA CHỌN 6 — Xin nghỉ phép hay ở lại gánh việc?]**
* **6A (công khai hết: "Xin ghi cả phần sai sót của thần nữ. Ai có tội, xin xét đúng phần người ấy. Rồi thần nữ xin lui.")** → kiểm tra cờ: `co_phuc` → `END_TU_NOP_DON` · `co_so` → `END_NU_CHINH_LAM_NU_CHINH` · `co_lenh` → `END_DIEN_HA_KY_BIEN_BAN`
* **6B (ở lại truy thu: "Thần nữ xin chưa công bố, nhận việc đối chiếu phần nhà mình dưới sự giám sát của đại nhân.")** → kiểm tra cờ: `co_phuc` → `END_GIA_TOC_CON` · `co_so` → `END_KIEM_TOAN` · `co_lenh` → `END_CO_CHUC_KHONG_NGHI`

---

### HỆ THỐNG KẾT CỤC
*Mọi kết: shot đầu nối ánh mắt/bàn tay từ khung cuối cảnh trước, giữ trang phục đêm; chữ hậu kỳ báo thời gian trôi rồi mới sang hậu truyện. Kết bằng một nhịp im lặng → thẻ tên kết + "Chơi lại từ đầu" / "Quay lại quyết định gần nhất" (phục hồi trạng thái ngay trước quyết định đó, không giữ chứng cứ từ tương lai).*

* **`END_KIEM_TOAN` · TRUE · PHẢN DIỆN CHUYỂN NGHỀ KIỂM TOÁN** *(cần `co_so`, chọn 6B)* · D → G3: Hàn nhận chữ ký của nàng cạnh sổ cứu tế. Chữ: "Hai tháng sau." Lương bị xét xử; cha Minh Nguyệt được phục hồi danh dự; bạc thu hồi nhiều hơn nhờ hồ sơ gia tộc nàng tự nộp, một phần tài sản nhà Tô bị phong tỏa. Phòng làm việc mới: Vân Chi (áo xanh xám) và Minh Nguyệt (áo xanh đậm) đối diện hai chồng hồ sơ. **MINH NGUYỆT:** "Cô muốn tiếp tục chứ?" **VÂN CHI:** "Có được xin một ngày không xem sổ không?" **HÀN** *(giọng ngoài khung)*: "Không." A Lạc đặt đĩa bánh. **VO:** "Xuyên không rồi vẫn làm đúng nghề cũ. Trời quả có mắt, nhưng mắt hơi kém." · chơi lại từ `S05_DOI_CHAT`
* **`END_NU_CHINH_LAM_NU_CHINH` · BITTERSWEET · NỮ CHÍNH LÀM NỮ CHÍNH, ÁC NỮ ĐI ĂN BÁNH** *(cần `co_so`, chọn 6A)* · D → G1: Minh Nguyệt đứng tên người tố cáo chính, Vân Chi ký lời xác nhận. Chữ: "Một tháng sau." Cha Minh Nguyệt được xem xét minh oan; Lương bị xét xử; Vân Chi bồi hoàn phần lỗi ký nhận, rút khỏi các buổi yến, mất quyền định đoạt hướng đi của vụ án. Quán trà sáng sớm, Vân Chi áo đỏ nâu. **MINH NGUYỆT:** "Ta sẽ không nói cô chưa từng làm sai." **VÂN CHI:** "Cũng đừng nói ta chưa từng ăn hết một đĩa bánh." Hai người bật cười nhẹ; Minh Nguyệt rời đi với hồ sơ minh oan. **A LẠC:** "Tiểu thư, bánh cuối…" **VO:** "Không cướp vai chính. Không cướp nam chính. Chỉ cướp… miếng bánh cuối." · chơi lại từ `S05_DOI_CHAT`
* **`END_TU_NOP_DON` · REDEEM · ÁC NỮ TỰ NỘP ĐƠN TỐ MÌNH** *(cần `co_phuc`, chọn 6A)* · D → G1: Hàn nhận đơn công khai cạnh lời khai Phúc. Chữ: "Ba tuần sau." Lương bị bắt để xét xử; bạc thu hồi phần lớn. Vân Chi bị xác định thiếu trách nhiệm khi ký nhận, phạt bằng tài sản riêng, tước đặc quyền dự yến; gia tộc lạnh nhạt. Quán trà, áo đỏ nâu. **MINH NGUYỆT** *(ghé bàn, đứng)*: "Ta không ngờ cô chịu nhận phần mình." **VÂN CHI:** "Ta cũng không ngờ giấy phạt dài thế." A Lạc đặt một tập đơn kiện: "Tiểu thư, người ta nhờ người xem giúp." **VO:** "Nghỉ việc ở cung, lại nhận việc ngoài cung." · chơi lại từ `S05_DOI_CHAT`
* **`END_GIA_TOC_CON` · BITTERSWEET · GIA TỘC CÒN, TIẾNG OAN CHƯA HẾT** *(cần `co_phuc`, chọn 6B)* · D → G3: Hàn niêm hồ sơ, Phúc ở dưới bảo hộ. Chữ: "Ba tuần sau." Lương bị chuyển xét xử kín; thu hồi một phần bạc; tên người thân vô can được giữ kín; ngoài phố vẫn đồn nàng gây chuyện ở yến tiệc. Phòng làm việc, áo xanh xám. **A LẠC:** "Họ vẫn bảo tiểu thư lòng dạ xấu." **VÂN CHI:** "May quá, họ chưa biết ta còn phải chép sổ." Hàn đặt thêm một chồng hồ sơ rà soát. **HÀN:** "Thêm." Nàng nhìn bánh rồi nhìn sổ. **VO:** "Được bảo toàn danh phận. Danh tiếng thì đang chờ xét duyệt." · chơi lại từ `S05_DOI_CHAT`
* **`END_DIEN_HA_KY_BIEN_BAN` · REDEEM · ĐIỆN HẠ CŨNG PHẢI KÝ BIÊN BẢN** *(cần `co_lenh`, chọn 6A)* · D → G2: Hàn đóng dấu biên bản có lệnh trắng. Chữ: "Hai tháng sau." Lương bị xét xử; triều đình xác định Cảnh Hành sai quy trình cấp lệnh, đình quyền quản lý cứu tế (chưa có căn cứ hắn chiếm bạc); phe hoàng tử ngừng bảo trợ nàng. Sân phát bạc, Vân Chi áo đỏ nâu đứng ngoài hàng cùng A Lạc, nhận giấy xác nhận đã chấp hành phạt. Cảnh Hành đi ngang. **CẢNH HÀNH:** "Nàng có biết một tờ giấy đã khiến ta mất bao nhiêu không?" **VÂN CHI:** "Thần nữ biết. Vì phần mình, thần nữ cũng đã nộp rồi." Hắn bật cười ngắn. **VO:** "Mất chống lưng. Bù lại, lần sau ai ban rượu cũng tự mang biên nhận." · chơi lại từ `S05_DOI_CHAT`
* **`END_CO_CHUC_KHONG_NGHI` · BITTERSWEET TỐI · ÁC NỮ CÓ CHỨC, KHÔNG CÓ NGÀY NGHỈ** *(cần `co_lenh`, chọn 6B)* · D → G3: Hàn cất lệnh và phiếu vào hộp niêm của đài. Chữ: "Một tháng sau." Lương bị xét xử kín; bạc truy thu nhanh nhờ lệnh điều phối; kết luận về sai sót của Cảnh Hành bị trì hoãn công bố. Vân Chi bồi hoàn, nhận chức giám sát kho một năm, không có quyền tự sửa sổ; Minh Nguyệt dè dặt. Phòng làm việc, Vân Chi áo tím sẫm viền vàng, bàn chất hồ sơ. **CẢNH HÀNH:** "Nàng muốn phần thưởng gì?" **VÂN CHI:** "Một tháng không nhận công văn." **CẢNH HÀNH:** "Ba ngày." **VÂN CHI:** "Thần nữ tạ ân." A Lạc đặt một đĩa bánh và một chồng sổ; nàng kéo bánh về phía mình. **VO:** "Từ phản diện thành quản lý. Từ quản lý thành người bị quản lý." · chơi lại từ `S05_DOI_CHAT`
* **`END_NOI_NHU_CON` · THẮNG CÓ GIÁ · VỤ ÁN NỔI NHƯ CỒN** *(chọn 4A)* · E → G2: biên bản đối chất đóng tại kho, Lương không sửa lời được. Chữ: "Hai tuần sau." Lương bị xét xử; bạc về sớm nhờ lô kho bị giữ; Vân Chi bị phạt vì ký nhận thiếu kiểm tra. Phúc được minh oan nhưng nội thị tránh mặt, xin đổi nơi trực. Sân phát bạc, áo xanh xám. **PHÚC:** "Nô tài được minh oan, nhưng xin đổi chỗ." **VÂN CHI:** "Công công có quyền chọn. Ta sẽ không giữ người." Dân xếp hàng gọi "Tô cô nương kiểm sổ". **VO:** "Danh hiệu mới nghe không oai, nhưng ít nhất không kèm chữ tử hình." · chơi lại từ `S03_KHO`
* **`END_MOT_MANG_NGUOI` · ẤM · MỘT MẠNG NGƯỜI ĐÁNG HƠN MỘT MÀN THẮNG** *(chọn 4B)* · E → G1: lính dán niêm cửa kho, Phúc đi giữa hai lính. Chữ: "Hai tháng sau." Lương kéo dài thủ tục nhưng không chạm được chứng cứ gốc; rồi vẫn bị xét xử; bạc về chậm, một khoản chưa tìm thấy; Vân Chi chịu phạt và phải trình diện định kỳ. Quán trà, áo đỏ nâu. Phúc ghé trao bản sao quyết định bảo hộ. **PHÚC:** "Cô nương có thể thắng ngay ở kho." **VÂN CHI:** "Công công sống yên thì lần sau mới còn người dám nói thật." A Lạc đặt bánh; nàng vừa cười vừa mở giấy triệu tiếp theo. **VO:** "Chế độ nghỉ phép này khá nhiều thủ tục." · chơi lại từ `S03_KHO`
* **`END_KARMA_NGUYEN_TAC` · KARMA · ĐÚNG NHƯ NGUYÊN TÁC** *(chọn 5A)* · B: Lương gấp tờ trình, cất vào tay áo, hơ tờ bảo lãnh lên đèn lồng; tro rơi lên tay áo Vân Chi. Ông vỗ vai nàng. **LƯƠNG:** "Ngoan. Ba ngày." Chữ: "Rạng sáng." Cùng hành lang, ánh xanh sớm; hai lính đứng hai bên Vân Chi (vẫn áo đỏ rượu vang của đêm qua). Hàn cầm tờ trình có chữ ký nàng. **HÀN:** "Tô cô nương tự nhận làm thất lạc đồ lễ thuộc bạc cứu tế. Chứng cứ khác, đài không cần xét nữa." **VÂN CHI:** "Người hứa hoàn bạc đâu, đại nhân?" **HÀN:** "Lương đại nhân cáo bệnh từ canh tư." **VÂN CHI:** "Mẹ ta có bị hỏi tội không?" **HÀN** *(nhíu mày)*: "Tô phu nhân? Đài chưa từng có hồ sơ nào đứng tên bà." Một nhịp im. Cận tay áo Vân Chi: vệt tro giấy của đêm qua. Cuối hành lang, A Lạc ôm đĩa bánh đứng sững. **VO:** "Nguyên tác chương mười hai: Tô Vân Chi bị giam. Lần này mình không hắt rượu vào ai. Mình chỉ ký để chuộc một con dấu chưa từng kiểm." Thẻ gợi ý: "Người làm sổ sách không ký thứ mình không viết, và không tin con dấu chưa đối chiếu." · chơi lại từ `S04_CAU_RA_GIA`

---

### Đường chơi (ước lượng: cảnh 40–55s, kết 40–45s, chưa cộng thời gian UI)
| Đường | Cảnh đi qua | Kết | Ước lượng |
|---|---|---|---|
| 1A → 2A → 5B → 6A/6B | S01 · S02_A · S03_LOI_KHAI · S04 · S05 | TU_NOP_DON / GIA_TOC_CON | ~280s |
| 1B → 3A → 5B → 6A/6B | S01 · S02_B · S03_MINH_NGUYET · S04 · S05 | NU_CHINH… / KIEM_TOAN | ~280s |
| 1B → 3B → 5B → 6A/6B | S01 · S02_B · S03_THU_PHONG · S04 · S05 | DIEN_HA… / CO_CHUC… | ~280s |
| 1A → 2B → 4A/4B | S01 · S02_A · S03_KHO | NOI_NHU_CON / MOT_MANG_NGUOI | ~185s |
| … → 5A | S01 · S02_x · S03_x · S04 | KARMA_NGUYEN_TAC | ~225s |

11 đường, 9 kết, kết nào cũng tới được từ S01. Ngắn nhất ~185s (≥ 180s), trung vị ~280s, dài nhất ~280s (S04 dài thêm ~10s ở bản sửa 2).

---

### Dự toán hậu kỳ (HK = 1 video node, tính cả kết)
| Phương án | Cảnh | Kết | Tổng HK | Ghi chú |
|---|---|---|---|---|
| Nguồn docx 1:1 | 7 | 8 | **15** | Đủ ≤ 20 nhưng mỗi đường chỉ 3 lựa chọn, ~220s, biến số không được đọc, không có kết thất bại |
| Sửa đủ lỗi nhưng giữ cây nhị phân thuần (4 lựa chọn/đường + Karma) | 15 | 16–17 | **31–32** | **Vượt 20** — mỗi tầng lựa chọn mới nhân đôi số node |
| **Bản này (hội tụ)** | **9** | **9** | **18** | ≤ 20, dư 2 HK; 4 lựa chọn/đường chính |

Footage độc nhất ước lượng: 9 cảnh ~430s + 9 kết ~390s ≈ **820s**, khoảng 3,0× trung vị lượt chơi (~830s / ~280s) (gợi ý thị trường 1,7–2,7×).

**Cách xử lý khi HK vượt 20 (đã áp dụng 1–3; 4–6 để dành nếu bản sau phình ra):**
1. **Hội tụ qua nút thắt cổ chai:** nhiều tuyến dồn về một cảnh chung (S04, S05). Mỗi tầng hội tụ thay vì nhân đôi thì chỉ cộng 1 HK.
2. **Biến thể insert thay cho cảnh riêng:** khác biệt giữa các tuyến dồn vào 1 shot insert đạo cụ + 1 câu thoại (bảng chứng cứ ở S05). Đó là 1 HK với 3 bản insert, không phải 3 HK.
3. **Cờ chọn kết thay cho cảnh trung gian:** lựa chọn cuối giống nhau cho mọi tuyến (6A/6B), cờ quyết định kết. 6 kết chỉ cần 1 cảnh dẫn.
4. **Gộp đoạn không có lựa chọn vào cùng HK:** cảnh nào chỉ có 1 lối ra thì nhập vào cảnh trước hoặc sau (vd. gộp S03_LOI_KHAI vào S02_A nếu cần thêm chỗ).
5. **Kết dùng chung hậu truyện:** các kết cùng bối cảnh hậu truyện (G1/G2/G3) dùng chung shot thiết lập, chỉ đổi phần thoại cuối. Nếu vẫn thiếu chỗ thì kết phụ thành **thẻ kết tĩnh + VO** (ảnh keyframe, không clip).
6. **Tách sang tập sau của seri:** cắt ở S04 (Lương chìa tờ trình) làm cliffhanger, đẩy S05 + 6 kết sang Tập 02. Mỗi tập dưới 20 HK, và seri có móc nối tự nhiên.

---

### Ghi chú lệch chuẩn
* **Không còn biến U/T/C/K và 7 cờ chứng cứ P/S/W/I/M/F/R của nguồn:** MAU_PHAC_THAO cấm thanh chỉ số. Giữ 3 cờ đúng/sai là chứng cứ người chơi đang giữ. Hệ quả mỗi lựa chọn trong nguồn vẫn còn ở lời hệ quả và nội dung kết.
* **Gộp 6 lựa chọn cuối của nguồn (AA1/AA2, BA1/BA2, BB1/BB2) thành 1 lựa chọn chung 6A/6B ở S05.** Trục của cả 3 cặp đều là công khai/rút lui hay ở lại/xử lý kín. Đủ 6 kết tương ứng vẫn giữ nguyên nội dung. Tuyến kho (AB1/AB2) giữ nguyên là lựa chọn riêng 4A/4B.
* **Thêm S04_CAU_RA_GIA và `END_KARMA_NGUYEN_TAC`:** trục lựa chọn mới (gia tộc hay sự thật), trả món nợ của câu hook "còn một chén nữa là đi tù". Kết Karma đến từ một rủi ro có lý do (bảo vệ mẹ), không phải lựa chọn ngớ ngẩn (luật 6).
* **Chốt cơ chế bẫy chén rượu** (mục Sự thật phía sau): bẫy tang vật, không phải độc. Lý do: nguồn để thái y kết luận không độc nên câu "đi tù" thiếu căn cứ.
* **Tối đa 3 người có thoại/cảnh:** S01 Cảnh Hành không thoại (truyền lời qua Phúc); S03_KHO Vân Chi chỉ VO; S03_MINH_NGUYET bỏ đoạn nội thị báo kết quả kiểm chén. Thái y thành vai phụ không tên, không thoại (nguồn là C07 "Thái y Tần").
* **S03_LOI_KHAI dời từ phòng nghị sự (B06) sang phòng trà phụ (B03)** để Ngự sử đài để dành cho cao trào S05 và các tuyến đều đi qua hành lang tây ở S04.
* **7 nhân vật có tên** (gợi ý 4–5): giữ đủ vì seri dùng chung dàn nhân vật. Mỗi khung ≤ 2 người có tên; S01/S02_A cần chia shot kỹ ở Mức 3.
* **8 bộ bối cảnh** (gợi ý ≤ 4 chính): A–D chính; E chỉ tuyến kho; G1–G3 là bối cảnh kết. Bản sửa 2 đã bỏ thư phòng (F): Tam điện hạ mượn phòng trà phụ (C), nên C dùng cho 3 cảnh S03. Nếu cần giảm thêm: dồn 2 kết G2 về G3 thì bớt G2 (mất hình ảnh dân nhận bạc).
* **Bản sửa 2 — lựa chọn 5A:** bản 1 chỉ có lời đe dọa miệng nên ký là quá dễ thấy sai. Nay Lương có vật chứng (giấy bảo lãnh dấu mẹ) và không cho kiểm kỹ, nên 5A là cứu mẹ ngay, 5B là đặt cược mẹ vào việc đối chiếu. Cả hai đều có lý; sự thật (dấu giả) chỉ lộ sau khi chọn. Thêm P16; S04 và S05 mỗi shot giữ ≤ 2 vật có chữ.
* Đường kho ngắn hơn (~185s, 3 lựa chọn) vì giữ nguyên tuyến AB của nguồn có 2 kết riêng.
* Footage ~3,0× trung vị (trên gợi ý 2,7×) do giữ đủ 8 kết nguồn + Karma.
* Cảnh dài 40–55s, kết 40–45s (gợi ý 28–40s / 15–30s): giữ theo nhịp thoại của nguồn.

---

## PHỤ LỤC SẢN XUẤT

### PL1 · Nhân vật
| ID | Tạo hình khóa | Biến thể (mỗi dòng = 1 ảnh tham chiếu) | Giọng / diễn xuất |
|---|---|---|---|
| `to_van_chi` Tô Vân Chi (23; nội tâm Linh 27) | 168 cm, thanh mảnh, vai thẳng, cổ dài vừa, tay thon, da sáng trung tính; mặt trái xoan hơi góc cạnh, cằm gọn; mắt hạnh nâu đen hơi xếch, mày thanh dài, mũi thẳng, môi hồng đất; **nốt ruồi nhỏ dưới đuôi mắt trái**; tóc đen dài ngang eo, búi bán cao, hai lọn mảnh trước tai; **trâm vàng cổ hạt ngọc đỏ bên phải**; khuyên ngọc trai nhỏ; **vòng ngọc trắng đục cổ tay trái** | **C01-A** (đêm yến, mọi cảnh S01–S05 + shot đầu mọi kết + toàn bộ Karma): áo giao lĩnh đỏ rượu vang #782F3C, cổ trong kem #EADCC4, viền thêu mây vàng cổ, váy đen mận #302633, thắt lưng gấm đỏ sẫm, giày vải đen thêu vàng; tay áo rộng vừa, không che ngón · **C01-B1** xanh xám viền kem giản dị (bị phạt/phục vụ rà soát: GIA_TOC_CON, KIEM_TOAN, NOI_NHU_CON) · **C01-B2** tím sẫm viền vàng (nắm chức: CO_CHUC_KHONG_NGHI) · **C01-B3** đỏ nâu ít trang sức (ngoài cung: TU_NOP_DON, NU_CHINH…, MOT_MANG_NGUOI, DIEN_HA…) | Thoại ngoài: nữ trung, rõ, chậm, cổ phong dễ hiểu. VO: cùng giọng nhưng nhanh, hài khô hiện đại, môi không cử động. Mỉm cười 1 nhịp, mắt liếc vật chứng rồi nhìn thẳng, hai tay đặt trước bụng; bị ép: ngón cái chạm vòng ngọc trái; quyết tâm: thả tay, ngẩng cằm nhẹ. Càng nguy hiểm càng nói chậm. Tay phải thao tác; nốt ruồi + vòng bên trái không đảo khi đổi góc. 6 biểu cảm: lễ phép, cười xã giao, nghi ngờ, hoảng nội tâm (chỉ mắt), bất lực, quyết đoán |
| `tham_minh_nguyet` Thẩm Minh Nguyệt (22) | 163 cm, nhỏ gọn, vai mềm, da sáng ấm; mặt tròn trái xoan, mắt nâu đen tròn đuôi hơi rủ, mày cong, môi hồng nhạt; tóc đen ngang lưng búi thấp, **trâm bạc hình lá bên trái**; không nốt ruồi | **C02-A** (đêm): áo giao lĩnh trắng ngà #F2EBDC, váy xanh ngọc nhạt #729B91, thắt lưng xanh xám, **túi vải xanh nhỏ hông phải**, giày mềm trắng ngà; không đồ đỏ · **C02-B** áo xanh đậm làm điều tra (KIEM_TOAN) | Nữ mềm nhưng dứt khoát; nhìn lâu khi dò xét; hai tay nắm túi vải khi nói về cha; chỉ cười thật khi người chơi chịu chia trách nhiệm. Không khóc vô cớ |
| `tieu_canh_hanh` Tiêu Cảnh Hành (28) | 183 cm, vai rộng, eo gọn, da sáng hơi lạnh; mặt dài góc cạnh, sống mũi cao, mắt hẹp nâu đậm, mày thẳng; tóc búi cao dưới **quan nhỏ đen vàng**; không râu; chai tay phải | **C03-A**: áo cổ chéo xanh than #243747, lớp trong trắng xám, thắt lưng da đen gắn ngọc tối, viền tay áo sóng vàng đồng, giày đen, **nhẫn ngọc xanh đen ngón cái phải**; không mang kiếm (dùng cả S01, S03_THU_PHONG, kết DIEN_HA…, CO_CHUC…) | Nam trầm, ít chữ, nhìn thẳng; xoay nhẫn khi khó xử, ngừng xoay khi bị nắm điểm yếu; nhếch một bên khóe miệng khi bị phản đòn bằng lễ nghi |
| `phuc_cong_cong` Phúc công công (49) | 166 cm, hơi đậm, mặt tròn, mắt nhỏ tinh, mày thưa, không râu | **C04-A**: mũ nội thị đen thấp, áo xanh xám #53666C, đai đen, cổ trắng, giày vải | Nam trung cao, lễ phép, cười gượng, mắt liếc quanh; căng thẳng thì siết mép khay; bị hỏi thủ tục thì đứng nghiêm như tượng |
| `luong_thua` Lương Thừa (52) | 176 cm, thân trên nặng, bụng vừa, da vàng ấm, mặt vuông, mắt sâu, ria và râu cằm đen pha bạc | **C05-A**: áo quan tím nâu #504052, đai vàng xỉn, mũ đen cánh ngắn, **nhẫn vàng bản rộng tay trái** | Nam dày, kiểu trưởng bối; cười không tới mắt; vuốt nhẫn khi tính toán; lộ chứng cứ thì giọng nhỏ đi rồi đe dọa bằng danh dự gia tộc |
| `a_lac` A Lạc (20) | 157 cm, nhỏ nhắn nhanh nhẹn, da ngăm sáng, má hơi tròn, mắt đen to; tóc búi đôi thấp buộc dây xanh | **C06-A**: áo nâu nhạt, váy xanh rêu, tạp dề kem, giày vải đen; thường cầm đĩa bánh P11 | Giọng nhanh, nhỏ; bối rối chớp mắt hai lần; chân thành, không làm trò hề quá mức; không chạm vật chứng |
| `ngu_su_han` Ngự sử Hàn (45) | 178 cm, gọn, da trung tính, mặt chữ điền, mày đậm, râu mép mảnh | **C08-A**: áo quan xanh đen, đai ngọc xám, mũ cánh thấp, **tập hồ sơ vải nâu** (đêm và hậu truyện; KIEM_TOAN chỉ có giọng ngoài khung) | Khô khan, câu ngắn, ghét người nói dài, tin văn bản có đối chiếu. Hài: nghe tiểu thư xin nghỉ mà vẫn đưa thêm giấy |
| *Vai phụ không tên* | **Thái y** (58, gầy, râu cằm bạc ngắn, áo xám lam, túi y cụ gỗ nâu; S02_A, S03_THU_PHONG; không thoại) · **Thư lại** (áo xám, đầu cúi, bút tay phải; S02_A, S03_LOI_KHAI, S03_KHO, S05; không thoại) · **2 lính** (25–35, giáp vải đen xám, đai nâu, mũ tròn, không mặt nạ; S03_KHO, S05, Karma; không thoại) · **Nội thị trực** (S02_B; không thoại) · **Khách yến** 6–10 người, áo kem/nâu/xanh trầm, tránh đỏ đậm (S01, S02_A; bóng mờ, không thoại) · **Dân nhận bạc** (G2; không cận mặt) | | Không tạo thêm gương mặt nổi bật trùng nhân vật chính |

### PL2 · Bối cảnh
| ID | Bố cục cố định | Ánh sáng | Vị trí / khóa trục |
|---|---|---|---|
| A · Điện Trường Minh (B01) | Sảnh chữ nhật ~18 × 10 m, nền đá xanh xám bóng nhẹ, cột gỗ đỏ sẫm chân đá, xà chạm mây, rèm lụa kem, cửa sổ nan nhìn ra đêm lam; bàn gỗ thấp hai bên, lối giữa 2,5 m, bục chủ tọa đầu bắc | Đèn lồng 2800–3200K + trăng xanh nhẹ qua cửa; mặt đủ sáng, nền tối hơn 1 stop | Master nam → bắc: Vân Chi bàn tây (trái khung), Minh Nguyệt đông (phải), Cảnh Hành giữa bục, Lương gần bục phía đông; Phúc từ lối giữa tới bên phải Vân Chi; A Lạc sau vai trái nàng. Shot đối thoại: Vân Chi trái, Phúc phải. Không thêm bàn ghế giữa các shot |
| B · Hành lang phía tây (B02) | Dài 12 m, rộng 2,2 m, sàn gỗ cũ, lan can đỏ nâu bên trái nhìn ra sân, cửa phòng trà bên phải, đèn lồng cách 3 m, cuối hành lang có cửa đi sân kho / Ngự sử đài; trúc đung đưa | Đêm: đèn lồng + bóng trăng kéo dài · *Biến thể rạng sáng* (Karma): ánh xanh sớm, đèn lồng đã tắt | Hai người cách một cánh tay, không che mặt. S04: Vân Chi trái, Lương phải. Khay vật chứng không đặt chung đĩa bánh |
| C · Phòng trà phụ (B03) | 4 × 5 m, cửa trượt nan gỗ phía nam, bàn trà vuông thấp giữa phòng, 2 ghế đệm, tủ trà sau lưng, bình phong vải xám xanh bên phải, đèn dầu góc bàn trái | Hổ phách + viền xanh đêm từ cửa | Dùng cho 3 cảnh: S03_LOI_KHAI, S03_MINH_NGUYET, S03_THU_PHONG. Vân Chi luôn trái; người đối diện (Phúc / Minh Nguyệt / Cảnh Hành) phải; Hàn, A Lạc, Phúc hoặc lính đứng gần cửa. Sổ/hồ sơ giữa bàn; túi vải phía Minh Nguyệt; hộp hồ sơ sơn đen phía Cảnh Hành. Không áp sát thân mật |
| D · Phòng nghị sự Ngự sử đài (B06) | 7 × 5 m, bàn dài gỗ trầm, 3 ghế phía sau, kệ hồ sơ xám nâu, cửa sổ cao, nền gạch xám | Đêm: đèn bàn | Hàn giữa bàn, thư lại bên phải Hàn; Vân Chi đứng trái khung, Lương phải; 2 lính ngoài cửa. Hồ sơ đều trên bàn, không rải sàn |
| E · Kho lễ vật phía tây (B04) | 8 × 6 m, cửa gỗ 2 cánh có khóa và thẻ kho, 2 dãy kệ dọc, lối giữa 1,5 m, hòm gỗ nâu dây niêm vải, bàn kiểm kê cạnh cửa có sổ kho; lô "Tây–07" ở dãy kệ trái | Đèn lồng + bụi nhẹ, đủ sáng đọc vật chứng | Hàn phía cửa, thư lại ở bàn, Lương bên kệ phải, Vân Chi ngoài vùng hòm mở; Phúc ở khu an toàn cạnh cửa |
| G1 · Quán trà (B07a) | Mặt tiền gỗ nâu, **bảng gỗ trơn** để ghép chữ hậu kỳ, 2 bàn, mái vải kem, chậu trúc, ngõ lát đá | Sáng sớm, ấm | Kết TU_NOP_DON, NU_CHINH…, MOT_MANG_NGUOI |
| G2 · Sân phát bạc (B07b) | Sân gạch rộng, mái hiên, bàn cấp phát, hàng dân sau dây vải phân luồng | Ban ngày, dịu | Kết NOI_NHU_CON, DIEN_HA…. Không cận số tiền hay tên dân |
| G3 · Phòng làm việc mới (B07c) | Bàn gỗ dài, giá hồ sơ, cửa sổ sáng, chồng đơn thư, đĩa bánh hoa quế | Ngày, trung tính | Kết GIA_TOC_CON, KIEM_TOAN, CO_CHUC… |

Mọi không gian: không logo hiện đại, không điện, không kính cửa kiểu hiện đại. Biển chữ, con dấu, tài liệu ghép hậu kỳ.

### PL3 · Đạo cụ
| Mã | Hình dạng khóa | Trạng thái → cảnh |
|---|---|---|
| P01 Chén ngọc trắng | Cao 6 cm, miệng 7 cm, chân 3,5 cm; sứ men ngà bán lì, viền vàng mảnh, hai nét mây xanh lam dưới miệng; đáy khắc "Tây–07" nhỏ (chỉ đọc khi cận đáy, ghép hậu kỳ); rượu hổ phách nhạt đầy 2/3; không khói, không phát sáng | P01a trên khay chưa chạm (S01) · P01b dưới biên nhận / trong hộp niêm (S02_A, S02_B) · P01c mở hợp lệ để kiểm (S02_A, S03_THU_PHONG) · P01d chén rỗng sau kiểm. **Vân Chi không bao giờ uống.** Ký hiệu chỉ ở đáy |
| P02 Khay gỗ Phúc | 36 × 24 × 3 cm, gỗ nâu đen, mép nổi 1,5 cm chạm mây, tay cầm lõm hai cạnh ngắn, lót vải đỏ thẫm; chén giữa khay, không bình rượu | Phúc đỡ hai tay dưới đáy, khay ngang (S01, S02_A) |
| P03 Phiếu chuyển khay & biên nhận | Phiếu cũ 12 × 18 cm giấy dó ngà, mép sờn, dây buộc xanh xám, ô người giao/người nhận/mã lô; biên nhận mới 18 × 24 cm giấy ngà phẳng, mực đen, dấu đỏ thư lại | Biên nhận mới: S02_A · bản sao phiếu chuyển của Phúc: S02_B (nhắc), S03_LOI_KHAI, S03_THU_PHONG, S05 (`co_phuc`) |
| P04 Hộp niêm phong | Gỗ lê 18 × 16 × 14 cm, lót vải kem, nắp trượt, dây vải đỏ, giấy niêm có chữ ký trên đường mở | Niêm nguyên (S02_B) → giấy niêm rách có chủ ý khi mở (S03_THU_PHONG); không tự phục hồi, không có bản nguyên thứ hai trong khung |
| P05 Sổ kho lễ vật | 22 × 30 cm, bìa vải xanh xám, đóng chỉ trắng, giấy ngả vàng, hàng Tây–07 mực đen, một trang kẹp thẻ tre số kho | S03_KHO (mở trên bàn kiểm kê) |
| P06 Sổ cứu tế Minh Nguyệt | 16 × 23 cm, bìa chàm bạc, góc dưới phải sờn, dây buộc vải nâu; bản sao ghi chuyến bạc, dấu kho Tây–07, khoản thiếu | Trong túi vải (S02_B) → trên bàn (S03_MINH_NGUYET) → bàn Hàn (S05 `co_so`) |
| P07 Lệnh cấp phát chưa điền | Giấy gấp 20 × 28 cm màu kem, dấu đỏ của Tam điện hạ ở cuối, mục số lượng và chữ ký để trống | Hộp hồ sơ sơn đen của Cảnh Hành (S03_THU_PHONG) → bàn Hàn (S05 `co_lenh`) |
| P08 Phiếu nhận lô cũ | 15 × 22 cm, mực ngả nâu, góc trên gấp chéo, chữ ký Tô Vân Chi thật, mã Tây–07 | Bản Lương nộp: S03_LOI_KHAI, S03_KHO, S03_THU_PHONG, S05 · bản sao thư cũ do A Lạc lấy: S03_MINH_NGUYET. Chứng minh nàng nhận lô, không tự chứng minh nàng biết tham ô |
| P09 Hòm lễ vật & thẻ tre | Hòm gỗ 60 × 40 × 35 cm, đai sắt đen, nắp bản lề, dây vải kem có thẻ tre 4 × 10 cm | Đóng niêm → mở sau lệnh và đối chiếu thẻ (S03_KHO); không đổ hòm ra sàn |
| P10 Bút, nghiên, dấu thư lại | Bút lông cán tre 20 cm, nghiên đá đen 12 × 8 cm, dấu gỗ vuông 3 cm, hộp son nhỏ | Luôn bên phải thư lại (S02_A, S03_LOI_KHAI, S03_KHO, S05); giữ nguyên số lượng |
| P11 Bánh hoa quế | 4 bánh vuông 3 × 3 cm kem vàng, hoa quế li ti, đĩa sứ men xanh nhạt 15 cm | S02_B: 4 → 3 sau khi Vân Chi nhón · S03_MINH_NGUYET, các kết. Số bánh giảm đúng sau mỗi lần ăn; không đặt vào khay rượu |
| P12 Trâm đỏ & vòng ngọc Vân Chi | Trâm vàng cổ 12 cm, hạt ngọc đỏ giọt nước, cài bên phải; vòng ngọc trắng đục ĐK trong ~5,7 cm cổ tay trái | Khóa nhận diện mọi cảnh; không phải vật chứng; không lấp lánh quá mức |
| P13 Nhẫn ngọc Tam điện hạ | Bản trơn ngọc xanh đen, rộng 1 cm, ngón cái phải | Xoay = căng thẳng; không dùng làm ấn, không đổi tay |
| P14 Tập hồ sơ vải nâu của Hàn | Bìa vải nâu, dây buộc, khổ ~24 × 32 cm | Luôn trong tay/bàn Hàn (S02_A, S03_LOI_KHAI, S03_KHO, S05, kết) |
| P16 Giấy bảo lãnh lô Tây–07 (mới) | Giấy ngà 16 × 22 cm, gấp đôi, mực đen, **dấu son vuông 2,5 cm của Tô phu nhân** cuối tờ, dấu **nguyên vẹn** (dấu thật trên bản khai gia sản của đài **sứt góc trên phải**); chữ ghép hậu kỳ | Trong tay Lương (S04) → 5A: bị đốt trên đèn lồng, chỉ còn tro (Karma), không có bản nguyên thứ hai trong khung · 5B: Vân Chi cầm → đặt cạnh bản khai có dấu thật trên bàn Hàn (S05) |
| P15 Tờ trình nhận lỗi (mới) | Giấy ngà 18 × 24 cm, mực đen chữ đã viết sẵn, ô ký trống ở cuối (chữ ghép hậu kỳ) | Chưa ký (S04) → có chữ ký Vân Chi (S04 nhánh 5A, Karma). Không có bản chưa ký thứ hai trong khung khi đã ký |

### PL4 · Âm hậu kỳ (video vẫn khóa không nhạc)
* **S01, S02_A:** tiếng đàn dây xa, chén bát nhỏ, khách rì rầm; **nhạc dừng một nhịp** khi Vân Chi xin biên nhận (1A) / xin niêm phong (1B).
* **S02_B, S04:** gió qua trúc, gỗ sàn kêu, đèn lồng lắc nhẹ; S04 có tiếng bước chân Lương từ bóng cột.
* **S03_KHO:** tiếng then cửa, dây niêm cắt, bụi; tiếng giấy lật sổ.
* **S04:** tiếng giấy cháy xèo trên đèn lồng (nhánh 5A).
* **S05:** tiếng bút lông trên giấy, dấu son đóng.
* **Các kết:** nhạc dây và sáo nhẹ, hạ nền khi thoại; nhịp im lặng trước thẻ tên kết. G1 tiếng người bán hàng xa; G2 tiếng dân xếp hàng; Karma: tiếng khóa xích vải, gà gáy xa.
* **Giọng ngoài khung:** Hàn "Không." (KIEM_TOAN).
* VO nội tâm Vân Chi: không lip-sync, chỉ ở hậu kỳ.

# KỊCH BẢN PHÂN NHÁNH — TIN NHẮN CUỐI NGÀY Ở HÀNH LANG LỚP HỌC (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `tin_nhan_cuoi_ngay_o_hanh_lang_lop_hoc.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Trường THPT tại Hà Nội, Việt Nam · không dùng tiền (bản gốc chưa ghi thị trường; chọn tạm khi phân nhánh, đổi được trước khi chuyển game) · tên nhân vật tiếng Việt |
| Thể loại · cơ chế | Thanh xuân vườn trường – Rung động giấu kín & hiểu lầm tuổi trẻ – Twist người đứng sau · Trước kỳ thi cuối kỳ và lễ hội trường, lớp trưởng Minh Khôi bị đồn là người làm rách bản đề cương chung, khiến Hạ Vy hiểu lầm. Hai người bị khóa lại trong phòng học vắng sau giờ tan trường khi mưa rào đổ xuống. Cái giá: tin Khôi trước hay đi tìm bằng chứng trước — tin mù quáng thì mất sự thật, chỉ đòi bằng chứng thì mất lòng người |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng học cuối hành lang (dãy bàn ghế gỗ, bảng đen phía trước, cửa sổ lớn nhìn ra sân trường dưới mưa rào, cửa chính bị khóa ngoài, cửa gỗ phía sau kẹt vì ẩm) · B: Hành lang lớp học sau cơn mưa (lan can, ánh đèn hành lang bật sáng khi trời sập tối; về cuối là khoảng sân/hành lang nhìn ra bầu trời chiều tà, cùng một bối cảnh) |
| Nhân vật | `ha_vy` Hạ Vy (đồng phục sơ mi trắng – chân váy tối màu, dây buộc tóc, ba lô học sinh, biểu cảm thẳng thắn, dễ bộc lộ cảm xúc) · `minh_khoi` Minh Khôi (lớp trưởng; sơ mi trắng cài cúc gọn gàng, cardigan tối màu, ít nói nhưng ánh mắt luôn âm thầm quan tâm Hạ Vy) · `quoc_bao` Quốc Bảo (cậu bạn thân luôn thân thiện với Hạ Vy; áo khoác đồng phục xanh, tai nghe vắt cổ, nụ cười dễ mến; chính là người làm rách đề cương) |
| Cờ | `doc_ghi_chu_rieng=true` — ĐÃ ĐỌC GHI CHÚ RIÊNG: đặt ở 2A hoặc 3A, đọc ở 5C (khóa nút 5C) — gợi ý khóa: "Cậu chưa lật tới trang cuối xấp vở nên chưa hiểu 'vì ai đó'" / "You never reached the last page of the notebook" · `thay_tin_nhan_bao=true` — ĐÃ ĐỌC TIN NHẮN CỦA QUỐC BẢO: đặt ở 4A, đọc ở 5A và 5C (ô Kiểm tra quyết định kết) |
| Cờ là gì? | **ĐÃ ĐỌC GHI CHÚ RIÊNG:** Hạ Vy đã lật hết xấp vở chép tay và đọc dòng Minh Khôi viết riêng cho cô ở trang cuối — cô hiểu Khôi thức trắng đêm vì ai. **ĐÃ ĐỌC TIN NHẮN CỦA QUỐC BẢO:** Hạ Vy đã mở tin nhắn nhóm lớp lúc 17:46 (tin nhắn cuối ngày) và tận mắt thấy Quốc Bảo nhận mình xé đề cương rồi nhét vào ngăn bàn Khôi |
| Kết cục | `END_RUNG_DONG_TUOI_TRE` (True — cần ĐÃ ĐỌC GHI CHÚ RIÊNG + ĐÃ ĐỌC TIN NHẮN CỦA QUỐC BẢO, chọn 5C) · `END_CHIEC_DE_CUONG_MOI` (Bittersweet/ấm — chọn 5B; hoặc 5A khi đã đọc tin nhắn; hoặc 5C khi chưa đọc tin nhắn) · `END_NU_CUOI_NGUOI_BAN_THAN` (Bad — chưa đọc tin nhắn của Bảo mà chọn 5A) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A · Chiều mưa, hai người bị khóa trong lớp, Hạ Vy hỏi thẳng Minh Khôi về lời đồn đề cương rách"] --> C1{"LỰA CHỌN 1: Giận dỗi hay hỏi cho ra lẽ?"}
    C1 -->|"1A · Giữ thái độ dỗi hờn, không chịu nghe Minh Khôi giải thích"| S2A["S02_A · A · Hạ Vy nhắn Quốc Bảo kể tội, Minh Khôi lặng lẽ đặt xấp vở chép tay"]
    C1 -->|"1B · Hỏi thẳng sao bản đề cương nằm ở ngăn bàn của Minh Khôi"| S2B["S02_B · A · Minh Khôi mở ngăn bàn: chỗ rách là xé tay, rồi đặt xấp vở chép tay"]
    S2A --> C2{"LỰA CHỌN 2: Đọc vở hay giả vờ lơ đi?"}
    C2 -->|"2A · Lật xem từng trang vở chép tay đến trang cuối (đặt cờ ĐÃ ĐỌC GHI CHÚ RIÊNG)"| S2C["S02_C · A · Trang cuối xấp vở: dòng ghi chú riêng của Minh Khôi dành cho Hạ Vy"]
    C2 -->|"2B · Đẩy nhẹ xấp vở lại phía Minh Khôi, trêu để bớt căng thẳng"| S2D["S02_D · A · Minh Khôi lúng túng trước lời trêu, xấp vở nằm khép giữa hai người"]
    S2C --> S3["S03 · B · Bác bảo vệ mở cửa, tin nhắn cuối ngày của Quốc Bảo hiện trên điện thoại Hạ Vy"]
    S2D --> S3
    S2B --> C3{"LỰA CHỌN 3: Đọc vở hay hỏi tiếp?"}
    C3 -->|"3A · Lật xem từng trang vở chép tay đến trang cuối (đặt cờ ĐÃ ĐỌC GHI CHÚ RIÊNG)"| S2C
    C3 -->|"3B · Hỏi Minh Khôi xem ai đã đứng sau chuyện này"| S2E["S02_E · A · Minh Khôi nghi ngờ nhưng không có bằng chứng, chỉ gợi ý nhỏ"]
    S2E --> S3
    S3 --> C4{"LỰA CHỌN 4: Đọc tin nhắn hay tin Khôi?"}
    C4 -->|"4A · Mở tin nhắn nhóm lớp, đọc đầy đủ (đặt cờ ĐÃ ĐỌC TIN NHẮN CỦA QUỐC BẢO)"| S4A["S04_A · B · Bằng chứng trong tay, Quốc Bảo xuất hiện ở đầu cầu thang"]
    C4 -->|"4B · Gạt thông báo đi, tin Minh Khôi trước"| S4B["S04_B · B · Hạ Vy tin không cần bằng chứng, Minh Khôi ngập ngừng nói mình nghi ai"]
    S4A --> S5["S05 · B · Hạ Vy xin lỗi, hai người bước dọc hành lang dưới đèn vàng"]
    S4B --> S5
    S5 --> C5{"LỰA CHỌN 5: Nói gì với Minh Khôi?"}
    C5 -->|"5A · Mỉm cười rủ Minh Khôi cùng đi ăn/ôn bài sau giờ học"| S6A["S06_A · B · Hai người xuống cầu thang tới lối vào căng-tin"]
    S6A --> K1{"Kiểm tra: đã đọc tin nhắn Bảo?"}
    C5 -->|"5B · Cầm xấp vở chép tay, hẹn cùng chuẩn bị cho kỳ thi tới"| S6B["S06_B · B · Hai người ngồi lại bên lan can chia nhau phần ôn trong xấp vở"]
    S6B --> E_DC(["ENDING 2 · Chiếc Đề Cương Mới"])
    C5 -->|"5C · Trêu Minh Khôi thức trắng đêm vì ai đó (cần cờ ĐÃ ĐỌC GHI CHÚ RIÊNG: đi 2A hoặc 3A)"| S6C["S06_C · B · Hạ Vy trêu, tai Minh Khôi đỏ bừng bên lan can"]
    S6C --> K3{"Kiểm tra: có tin nhắn của Bảo?"}
    K1 -->|"Đã đọc (đi 4A)"| E_DC
    K1 -->|"Chưa đọc (đi 4B)"| E_NC(["ENDING 3 · Nụ Cười Người Bạn Thân"])
    K3 -->|"Đã đọc (đi 4A)"| E_RD(["ENDING 1 · Rung Động Tuổi Trẻ"])
    K3 -->|"Chưa đọc (đi 4B)"| E_DC
    style K1 fill:#ddd,stroke:#888,color:#333
    style K3 fill:#ddd,stroke:#888,color:#333
```

---

### Tuyến nhân vật
**Nhân vật & tạo hình:** Hạ Vy (đồng phục sơ mi trắng – chân váy tối màu, dây buộc tóc, ba lô học sinh, biểu cảm thẳng thắn, dễ bộc lộ cảm xúc), Minh Khôi (sơ mi trắng cài cúc gọn gàng, cardigan tối màu, ít nói nhưng ánh mắt luôn âm thầm quan tâm Hạ Vy), Quốc Bảo (cậu bạn thân luôn thân thiện với Hạ Vy; áo khoác đồng phục xanh, tai nghe vắt cổ).

**Mở đầu / Tóm tắt:** Trước kỳ thi cuối kỳ và lễ hội trường, lớp trưởng nghiêm khắc — Minh Khôi — bất ngờ bị đồn là người đã làm rách bản đề cương chung của cả nhóm, khiến cô bạn cùng bàn hay cãi nhau với anh — Hạ Vy — hiểu lầm anh cố tình chơi xấu. Trong phòng học vắng lặng sau giờ tan trường, cả hai bị khóa lại cùng nhau khi cơn mưa rào bất chợt đổ xuống.

**Twist cốt lõi:** Không phải Minh Khôi làm rách bản đề cương — chính cậu bạn thân luôn tỏ ra thân thiện với Hạ Vy là Quốc Bảo mới là người làm hỏng nó để đổ tội cho Minh Khôi, còn Minh Khôi đã thức trắng đêm viết lại toàn bộ bản đề cương mới kèm ghi chú riêng cho Hạ Vy.

**Tên truyện có nghĩa gì:** "Tin nhắn cuối ngày" là tin Quốc Bảo gửi nhầm vào nhóm lớp lúc 17:46 (mạng chập chờn vì mưa nên tin tới điện thoại Hạ Vy muộn) — và cũng là dòng ghi chú riêng Minh Khôi để ở trang cuối xấp vở: hai "tin nhắn" ngược nghĩa của cùng một ngày.

### S01 · Phòng học cuối hành lang — Chiều mưa bất chợt, cửa bị khóa (≈ 38s)
**Bối cảnh & neo không gian:** Phòng học (A) có dãy bàn ghế gỗ, bảng đen ở phía trước, cửa sổ lớn nhìn ra sân trường dưới mưa rào, cửa chính ở phía trước và cửa gỗ ra hành lang ở phía sau. Đạo cụ neo: tờ đề cương bị rách một góc.

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa xám xanh hắt qua cửa sổ hòa với đèn lớp học vàng nhạt; tông trắng áo sơ mi – xanh mưa – nâu gỗ tạo cảm giác thanh xuân trong trẻo nhưng pha chút chông chênh.

**Shot & góc quay:**

**Shot 1 (7s · Toàn cảnh):** Cơn mưa chiều đổ xuống sân trường; Hạ Vy ngồi ở bàn cuối dọn sách vở, Minh Khôi đứng cạnh bảng đen thu dọn phấn và tài liệu. Ngoài hành lang vang tiếng chìa khóa lạch cạch — bác bảo vệ khóa cửa chính từ ngoài, giọng xa dần: "Hết người rồi nhé!". Cửa gỗ phía sau kẹt cứng vì ẩm, hai người nhìn nhau: họ bị khóa lại.

**Shot 2 (7s · Trung cảnh):** Hạ Vy đặt lên bàn tập đề cương bị rách mà cô vừa lôi ra từ ngăn bàn của Minh Khôi, giọng bực bội hỏi thẳng Minh Khôi về lời đồn trong lớp — ngày mai là thi cuối kỳ, tuần sau là lễ hội trường.

**Shot 3 (6s · Cận cảnh):** Tờ đề cương bị rách một góc nằm trên mặt bàn gỗ; ngón tay Hạ Vy gõ nhẹ đầy ấm ức.

**Shot 4 (6s · Cận mặt & thoại):**

**HẠ VY:** "Cậu lúc nào cũng tỏ ra công bằng, vậy mà lại làm thế với đề cương của cả nhóm sao?"

**MINH KHÔI:** "Tớ chưa từng làm rách nó. Cậu không tin tớ đến vậy à, Hạ Vy?"

**Shot 5 (6s · Cận cảnh):** Minh Khôi cúi xuống ngăn bàn của mình, không nói thêm — trên bàn cậu, một xấp vở chép tay dày đặt sẵn từ lúc nào, mép giấy hơi nhăn vì cầm nhiều.

**[LỰA CHỌN 1: Giận dỗi hay hỏi cho ra lẽ?]**
* **1A** · Giữ thái độ dỗi hờn, không chịu nghe Minh Khôi giải thích → `S02_A`
* **1B** · Hỏi thẳng tại sao bản đề cương lại nằm ở ngăn bàn của Minh Khôi → `S02_B`

### S02_A · Dỗi hờn và xấp vở chép tay — Vẫn tại phòng học (≈ 38s)
**Bối cảnh & neo không gian:** Giữ nguyên dãy bàn gỗ, bảng đen phía trước, cửa sổ mưa rào; Hạ Vy xoay lưng ra cửa sổ.

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa dịu đi, đèn lớp học rọi rõ nét mặt giận dỗi của Hạ Vy.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hạ Vy khoanh tay quay mặt ra cửa sổ, rút điện thoại, mạng chập chờn; cô gõ nhắn cho Quốc Bảo: "Khôi xé đề cương thật đó. Tớ bực lắm." Chữ "đang gửi" xoay mãi vì mạng chập chờn.

**Shot 2 (6s · Cận vật thể):** Tin nhắn vẫn chưa gửi đi được, chưa ai trả lời. Cô nhìn vòng xoay trên màn hình, hơi chột dạ vì đã kể tội Minh Khôi sau lưng cậu.

**Shot 3 (7s · Trung cảnh):** Minh Khôi bước tới bàn của Hạ Vy, đặt xuống một xấp vở chép tay dày dặn, nét chữ ngay ngắn từng trang.

**Shot 4 (6s · Cận cảnh):** Trang đầu xấp vở có ghi chú nhỏ đánh dấu những phần Hạ Vy hay nhầm lẫn khi ôn bài; ánh mắt Hạ Vy khựng lại.

**Shot 5 (6s · Cận mặt & thoại):**

**MINH KHÔI:** "Tớ viết lại từ đêm qua... sợ đề cương cũ thiếu ý làm cậu bị điểm kém."

**HẠ VY:** "Vậy còn chuyện trong lớp... rốt cuộc ai là người nói dối?"

**[LỰA CHỌN 2: Đọc vở hay giả vờ lơ đi?]**
* **2A** · Lật xem từng trang vở chép tay đến trang cuối, cảm động nhưng vẫn giả vờ cứng miệng (đặt cờ ĐÃ ĐỌC GHI CHÚ RIÊNG) → `S02_C`
* **2B** · Đẩy nhẹ xấp vở lại phía Minh Khôi, trêu lại cậu ấy để bớt căng thẳng → `S02_D`

### S02_B · Ngăn bàn của Minh Khôi — Vẫn tại phòng học (≈ 38s)
**Bối cảnh & neo không gian:** Giữ nguyên dãy bàn gỗ, bảng đen phía trước; Hạ Vy và Minh Khôi đứng cạnh bàn của Minh Khôi, ngăn bàn kéo nửa.

**Ánh sáng & màu sắc:** Ánh sáng chiều mưa dịu đi, đèn lớp học rọi rõ nét mặt ngại ngùng lẫn giận dỗi của hai người trẻ.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Hạ Vy chỉ vào ngăn bàn nơi cô vừa lôi tờ đề cương ra; Minh Khôi kéo ngăn ra hết cỡ, chỉ vào khoảng trống. **MINH KHÔI:** "Trưa nay tớ mới thấy nó nằm trong này. Tớ định mang trả cậu, mà chưa kịp."

**Shot 2 (6s · Cận vật thể):** Chỗ rách ở góc tờ đề cương là vết xé bằng tay, mép bị vò nhăn — không phải rách vì kẹt hay vô ý.

**Shot 3 (7s · Trung cảnh):** Minh Khôi đặt xuống bàn Hạ Vy một xấp vở chép tay dày dặn, nét chữ ngay ngắn từng trang; tai cậu hơi ửng đỏ vì lần đầu nói ra điều mình đã chuẩn bị âm thầm.

**Shot 4 (6s · Cận cảnh):** Trang đầu xấp vở có ghi chú nhỏ đánh dấu những phần Hạ Vy hay nhầm lẫn khi ôn bài; ánh mắt Hạ Vy khựng lại.

**Shot 5 (6s · Cận mặt & thoại):**

**MINH KHÔI:** "Tớ viết lại từ đêm qua... sợ đề cương cũ thiếu ý làm cậu bị điểm kém."

**HẠ VY:** "Vậy còn chuyện trong lớp... rốt cuộc ai là người nói dối?"

**[LỰA CHỌN 3: Đọc vở hay hỏi tiếp?]**
* **3A** · Lật xem từng trang vở chép tay đến trang cuối, cảm động nhưng vẫn giả vờ cứng miệng (đặt cờ ĐÃ ĐỌC GHI CHÚ RIÊNG) → `S02_C`
* **3B** · Hỏi Minh Khôi xem ai đã đứng sau chuyện này → `S02_E`

### S02_C · Trang cuối xấp vở — Vẫn tại phòng học (≈ 28s)
**Bối cảnh & neo không gian:** Phòng học (A); xấp vở chép tay mở trên bàn của Hạ Vy, bên ngoài cửa sổ mưa vẫn rơi.

**Ánh sáng & màu sắc:** Đèn lớp học vàng nhạt rọi xuống mặt giấy; mưa xanh xám ngoài khung cửa.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Hạ Vy lật từng trang; bên lề mỗi trang là những mũi tên và ghi chú nhỏ đánh dấu chỗ cô hay nhầm, nét chữ ngay ngắn đến cuối cùng.

**Shot 2 (7s · Cận vật thể):** Trang cuối chỉ có một dòng viết riêng bằng bút khác màu: "Gửi Vy: Cậu cứ giận tớ cũng được. Tớ vẫn viết hết những phần cậu hay nhầm. — K."

**Shot 3 (7s · Cận mặt):** Hạ Vy mím môi, ngón tay chạm nhẹ vào dòng chữ; cô cố giữ vẻ cứng miệng. **HẠ VY:** "Chữ cậu xấu thật đấy."

**Shot 4 (7s · Trung cảnh):** Minh Khôi đứng hơi cúi đầu, tai đỏ ửng, không đáp — chỉ khẽ gật như hiểu rằng đó là lời cảm ơn.

**[Chuyển thẳng sang `S03` — không có lựa chọn ở cảnh này.]**

### S02_D · Lời trêu lệch nhịp — Vẫn tại phòng học (≈ 28s)
**Bối cảnh & neo không gian:** Phòng học (A); xấp vở chép tay nằm khép giữa hai bàn, trang bìa quay lên.

**Ánh sáng & màu sắc:** Đèn lớp học vàng nhạt, bóng hai người đổ chéo lên bảng đen.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Hạ Vy đẩy xấp vở về phía Minh Khôi, vờ như không quan tâm.

**Shot 2 (7s · Cận mặt & thoại):** **HẠ VY:** "Viết nhiều thế, định thi hộ tớ luôn à?" **MINH KHÔI:** "Tớ... không giỏi đùa. Nhưng nếu cậu cần thì tớ chép thêm."

**Shot 3 (7s · Cận cảnh):** Minh Khôi lúng túng gom xấp vở lại, đặt ngay ngắn giữa hai người; trang cuối vẫn úp xuống chưa ai mở.

**Shot 4 (7s · Trung cảnh):** Hạ Vy bật cười khẽ rồi vội che đi; khoảng cách giữa họ nhỏ lại một chút, dù cô chưa biết xấp vở còn gì ở trang cuối.

**[Chuyển thẳng sang `S03` — không có lựa chọn ở cảnh này.]**

### S02_E · Người đứng sau — Vẫn tại phòng học (≈ 28s)
**Bối cảnh & neo không gian:** Phòng học (A); Hạ Vy và Minh Khôi đứng cạnh bàn, ngăn bàn Minh Khôi kéo nửa.

**Ánh sáng & màu sắc:** Ánh chiều mưa xám xanh và đèn lớp vàng nhạt, nét mặt Minh Khôi nửa sáng nửa tối.

**Shot & góc quay:**

**Shot 1 (7s · Cận mặt & thoại):** **HẠ VY:** "Vậy ai đứng sau chuyện này?" **MINH KHÔI:** "Tớ có nghi... nhưng chưa có bằng chứng thì tớ không nói."

**Shot 2 (7s · Cận cảnh):** Minh Khôi nhìn ngăn bàn, giọng thấp: "Chỉ người biết ngăn bàn này không khóa mới nhét vào được."

**Shot 3 (7s · Cận mặt):** Hạ Vy khựng lại, hơi nhíu mày — chợt nhớ ai trong lớp đã từng tựa vào bàn Khôi hôm trước.

**Shot 4 (7s · Trung cảnh):** Cô không hỏi tiếp, cầm xấp vở lên lật sơ qua rồi trả lại cho Minh Khôi; trang cuối vẫn chưa kịp mở.

**[Chuyển thẳng sang `S03` — không có lựa chọn ở cảnh này.]**

### S03 · Bác bảo vệ mở cửa — Hành lang lớp học sau cơn mưa (≈ 38s)
**Bối cảnh & neo không gian:** Hành lang dài (B) trước cửa lớp học nhìn ra sân trường ướt mưa, lan can hành lang và ánh đèn hành lang bật sáng khi trời sập tối.

**Ánh sáng & màu sắc:** Ánh đèn hành lang vàng nhạt hòa với sắc xanh mát của sân trường sau mưa.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tiếng chìa khóa lách cách; bác bảo vệ quay lại kiểm tra lần hai, mở cửa. "Ơ, còn hai đứa trong này à?" Hai người bước ra hành lang, Minh Khôi ôm xấp vở chép tay.

**Shot 2 (7s · Cận cảnh):** Mưa ngớt dần; điện thoại trong túi Hạ Vy rung liên hồi — mạng trở lại, hàng loạt tin nhắn đến muộn cùng lúc.

**Shot 3 (7s · Cận vật thể):** Thông báo trên màn hình khóa: nhóm "Lớp 11A3 – ôn thi cuối kỳ", lúc 17:46, **Quốc Bảo:** "Xong rồi nhé, cái đề cương…" — phần còn lại bị cắt ở mép màn hình.

**Shot 4 (6s · Trung cảnh):** Minh Khôi nhìn màn hình ở khoảng cách vừa đủ, rồi lịch sự quay đi nhìn sân trường, nhường cho cô quyết định.

**[LỰA CHỌN 4: Đọc tin nhắn hay tin Khôi trước?]**
* **4A** · Mở tin nhắn nhóm lớp, đọc đầy đủ (đặt cờ ĐÃ ĐỌC TIN NHẮN CỦA QUỐC BẢO) → `S04_A`
* **4B** · Gạt thông báo đi, tin Minh Khôi trước → `S04_B`

### S04_A · Tin nhắn cuối ngày — Hành lang, đầu cầu thang (≈ 38s)
**Bối cảnh & neo không gian:** Hành lang (B), lan can gần cầu thang xuống sân; Hạ Vy đứng cạnh lan can, điện thoại sáng trong tay.

**Ánh sáng & màu sắc:** Ánh đèn hành lang vàng nhạt; màn hình điện thoại hắt ánh trắng lạnh lên gương mặt cô.

**Shot & góc quay:**

**Shot 1 (7s · Cận vật thể):** Tin nhắn mở ra đầy đủ: "Xong rồi nhé, đề cương tao xé rồi nhét vô ngăn bàn thằng Khôi. Mai khỏi ai nghi tao." — gửi nhầm vào nhóm lớp thay vì tin riêng.

**Shot 2 (6s · Cận mặt):** Gương mặt Hạ Vy bừng tỉnh, tái đi rồi đỏ lên vì áy náy; Minh Khôi chỉ nhìn cô, không nói "tớ đã bảo rồi".

**Shot 3 (7s · Trung cảnh):** Quốc Bảo bước lên từ cầu thang, cười thân thiện như mọi hôm: **QUỐC BẢO:** "Vy! Tớ đợi cậu nãy giờ, mưa to quá." (Khôi ở sau lưng Vy, ngoài khung.)

**Shot 4 (7s · Cận mặt & thoại):**

**HẠ VY:** "Tin nhắn cuối ngày của cậu đây này, Bảo."

**QUỐC BẢO:** "Tớ... chỉ muốn cậu đừng ngồi cạnh cậu ấy nữa thôi."

**Shot 5 (6s · Trung cảnh):** Quốc Bảo cúi đầu, quay đi xuống cầu thang, không còn nụ cười; tiếng bước chân xa dần trên nền gạch ướt.

**[Chuyển thẳng sang `S05` — không có lựa chọn ở cảnh này.]**

### S04_B · Tin cậu một lần — Hành lang lớp học (≈ 38s)
**Bối cảnh & neo không gian:** Hành lang (B), cạnh lan can; điện thoại Hạ Vy úp trong tay, thông báo nhóm lớp vẫn nằm chưa mở.

**Ánh sáng & màu sắc:** Ánh đèn hành lang vàng nhạt, hơi chùng xuống.

**Shot & góc quay:**

**Shot 1 (6s · Cận vật thể):** Ngón tay Hạ Vy vuốt thông báo nhóm lớp đi, rồi úp điện thoại xuống.

**Shot 2 (7s · Cận mặt & thoại):**

**HẠ VY:** "Tớ không cần biết ai nói gì nữa. Tớ tin cậu."

**MINH KHÔI:** "Tớ... nghĩ tớ biết ai làm. Nhưng chưa có bằng chứng thì tớ không muốn nói xấu bạn cậu."

**Shot 3 (7s · Cận cảnh):** Điện thoại rung trên tay Hạ Vy, màn hình hiện "Quốc Bảo đang gọi"; cô nhìn qua rồi bấm từ chối.

**Shot 4 (7s · Trung cảnh):** Minh Khôi mở miệng định nói gì đó, thôi, chỉ khẽ gật đầu; khoảng cách giữa hai người hẹp lại một chút.

**[Chuyển thẳng sang `S05` — không có lựa chọn ở cảnh này.]**

### S05 · Hai người bước dọc hành lang — Hành lang lớp học (≈ 38s)
**Bối cảnh & neo không gian:** Hành lang (B) với lan can, sân trường ướt mưa phía dưới; trời đang chuyển từ sập tối sang vệt sáng vàng hồng cuối chiều.

**Ánh sáng & màu sắc:** Ánh đèn hành lang vàng nhạt hòa với sắc xanh mát của sân trường sau mưa, làm bật lên khoảnh khắc gỡ rối chân thành.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Cơn mưa tạnh hẳn; chiếc ô gấp lại dựa vào lan can; hai người đứng cách nhau một sải tay.

**Shot 2 (7s · Cận cảnh):** Gương mặt Hạ Vy chuyển sang áy náy xen lẫn bối rối khi nhìn xấp vở chép tay Minh Khôi đang ôm.

**Shot 3 (6s · Cận mặt & thoại):**

**HẠ VY:** "Xin lỗi cậu nhé, Minh Khôi... tớ đã vội kết luận rồi."

**MINH KHÔI:** "Chỉ cần cậu chịu tin tớ một lần, chừng đó đã đủ rồi."

**Shot 4 (7s · Lia máy ngang):** Hai người cùng bước dọc hành lang dưới ánh đèn vàng dịu, khoảng cách không còn gượng gạo.

**Shot 5 (6s · Toàn cảnh):** Bầu trời cuối chiều hửng sáng; Hạ Vy dừng lại cạnh lan can, hơi nghiêng đầu nhìn Minh Khôi.

**[LỰA CHỌN 5: Nói gì với Minh Khôi?]**
* **5A** · Mỉm cười rủ Minh Khôi cùng đi ăn/ôn bài sau giờ học → `S06_A` → Kiểm tra đã đọc tin nhắn Bảo (đi 4A)
* **5B** · Cầm xấp vở chép tay, hẹn cậu ấy cùng chuẩn bị cho kỳ thi tới → `S06_B` → `END_CHIEC_DE_CUONG_MOI`
* **5C** · Trêu nhẹ về chuyện Minh Khôi "thức trắng đêm vì ai đó" (cần cờ ĐÃ ĐỌC GHI CHÚ RIÊNG: đi 2A hoặc 3A) → `S06_C` → Kiểm tra có tin nhắn của Bảo (đi 4A)
  * *locked:* "Cậu chưa lật tới trang cuối xấp vở nên chưa hiểu 'vì ai đó'." (hiện khi chưa đi 2A hoặc 3A; 5A và 5B luôn mở)

### S06_A · Xuống cầu thang — Hành lang và chân cầu thang (≈ 28s)
**Bối cảnh & neo không gian:** Hành lang (B) dẫn xuống cầu thang; ánh đèn vàng của căng-tin hắt lên bậc thang cuối.

**Ánh sáng & màu sắc:** Ánh nắng cuối chiều xuyên qua mây tan, lẫn ánh đèn vàng ấm từ dưới cầu thang.

**Shot & góc quay:**

**Shot 1 (7s · Cận mặt & thoại):** **HẠ VY:** "Đi ăn gì đi, rồi ôn bài luôn. Cậu dẫn tớ đi." **MINH KHÔI:** "Tớ... dẫn?"

**Shot 2 (7s · Trung cảnh):** Minh Khôi ngần ngừ rồi gật đầu, gài lại cúc áo cardigan.

**Shot 3 (7s · Lia máy ngang):** Hai người bước xuống từng bậc thang, ba lô trên vai, xấp vở chép tay kẹp dưới tay Minh Khôi.

**Shot 4 (7s · Toàn cảnh):** Cuối cầu thang, lối vào căng-tin sáng đèn ấm; tiếng ghế bàn và tiếng cười vọng ra.

**[Chuyển sang ô Kiểm tra đã đọc tin nhắn Bảo — không có lựa chọn ở cảnh này.]**

### S06_B · Chia nhau phần ôn — Bên lan can hành lang (≈ 28s)
**Bối cảnh & neo không gian:** Hành lang (B), bên lan can nhìn ra sân ướt mưa; Hạ Vy đặt xấp vở lên mặt lan can.

**Ánh sáng & màu sắc:** Vệt sáng vàng hồng cuối chiều rọi trên giấy và lên mu bàn tay hai người.

**Shot & góc quay:**

**Shot 1 (7s · Cận cảnh):** Hạ Vy giữ chặt xấp vở như giữ báu vật. **HẠ VY:** "Cái này giữ lại làm đề cương mới nhé. Cho cả nhóm."

**Shot 2 (7s · Cận mặt & thoại):** **MINH KHÔI:** "Ừ. Cậu lo phần đầu, tớ lo phần sau." Cậu mỉm cười hiền hiếm hoi.

**Shot 3 (7s · Trung cảnh):** Hai người mở sổ tay, chia nhau từng chương, vai kề vai bên lan can.

**Shot 4 (7s · Cận vật thể):** Một trang giấy trắng mới được đặt bên cạnh xấp vở, dòng đầu tiên: "Đề cương cuối kỳ — bản mới."

**[Chuyển thẳng sang `END_CHIEC_DE_CUONG_MOI` — không có lựa chọn ở cảnh này.]**

### S06_C · Thức trắng đêm vì ai đó — Bên lan can hành lang (≈ 28s)
**Bối cảnh & neo không gian:** Hành lang (B), lan can sát bầu trời cuối chiều; xấp vở chép tay nằm giữa hai người.

**Ánh sáng & màu sắc:** Hoàng hôn hồng vàng sau mưa phủ lên mặt hai người, tông ấm hơn mọi cảnh trước.

**Shot & góc quay:**

**Shot 1 (7s · Cận mặt & thoại):** **HẠ VY:** "Cậu thức trắng đêm vì ai đó thế, lớp trưởng?" Cô nghiêng đầu cười.

**Shot 2 (7s · Cận cảnh):** Tai Minh Khôi đỏ bừng; cậu quay đi nhìn sân trường. **MINH KHÔI:** "Cậu... đọc trang cuối rồi à?"

**Shot 3 (7s · Cận mặt):** Hạ Vy gật nhẹ, không giả vờ cứng miệng nữa; ánh mắt rạng rỡ.

**Shot 4 (7s · Trung cảnh):** Minh Khôi quay lại, nụ cười hiền hiếm hoi nở trên môi; giữa hai người, xấp vở và khoảng trống nhỏ đã gần như biến mất.

**[Chuyển sang ô Kiểm tra có tin nhắn của Bảo — không có lựa chọn ở cảnh này.]**

### CÁC KẾT CỤC

#### END_RUNG_DONG_TUOI_TRE · ENDING 1 – Rung Động Tuổi Trẻ *(True)*
**Cách đạt:** có ĐÃ ĐỌC GHI CHÚ RIÊNG (đi 2A hoặc 3A) và ĐÃ ĐỌC TIN NHẮN CỦA QUỐC BẢO (đi 4A), rồi chọn 5C.
Ánh chiều tà sau mưa phủ vệt vàng hồng lên sân trường; Hạ Vy kể rằng cô đã đọc dòng chữ ở trang cuối xấp vở. Tai Minh Khôi đỏ bừng, cậu bật cười hiếm hoi, và hiểu lầm cuối cùng giữa hai người tan hẳn. Từ "bạn cùng bàn hay cãi nhau", họ bước ra khỏi hành lang bằng một nhịp tim chung — lần đầu tiên cả hai không giả vờ.
**Chơi lại:** từ `S03` chọn 4B để thấy cô tin cậu mà chưa cần bằng chứng; hoặc 5B để chọn một kết nhẹ nhàng hơn.

#### END_CHIEC_DE_CUONG_MOI · ENDING 2 – Chiếc Đề Cương Mới *(Bittersweet/ấm)*
**Cách đạt:** chọn 5B; hoặc 5A khi đã đọc tin nhắn của Bảo (đi 4A); hoặc 5C khi chưa đọc tin nhắn (đi 4B).
Xấp vở chép tay của Minh Khôi trở thành bản đề cương mới cho cả nhóm, và là khởi đầu cho một sự gắn kết thân thiết hơn giữa hai người. Họ vừa đi vừa chia nhau những phần phải ôn, chuyện tờ đề cương cũ để sau kỳ thi mới tính tiếp. Rung động chưa ai gọi tên, nhưng tối nay Hạ Vy không còn ngồi cuối bàn một mình.
**Chơi lại:** từ `S03` chọn 4A rồi 5C; trong `S02_A`/`S02_B` đọc tới trang cuối để mở lựa chọn trêu.

#### END_NU_CUOI_NGUOI_BAN_THAN · ENDING 3 – Nụ Cười Người Bạn Thân *(Bad)*
**Cách đạt:** chưa đọc tin nhắn của Bảo (đi 4B), rồi chọn 5A.
Hạ Vy và Minh Khôi xuống căng-tin ôn bài thì Quốc Bảo xuất hiện, kéo ghế ngồi chen vào giữa với nụ cười dễ mến quen thuộc. Minh Khôi lặng lẽ rút xấp vở lại; lời đồn trong lớp vẫn ghi tên cậu, còn Hạ Vy vẫn chưa có gì để chứng minh điều cô tin. Buổi chiều kết thúc êm ả, và ngày mai người bạn thân vẫn ngồi cạnh cô.
**Chơi lại:** từ `S03` chọn 4A để đọc tin nhắn trước khi rủ ai đi đâu.

---

### Ghi chú lệch chuẩn
**Thay đổi so với bản gốc:**
* **Đổi nhánh thật:** `S02` tách thành `S02_A` (dỗi, nhắn Quốc Bảo) / `S02_B` (mở ngăn bàn, tờ đề cương xé tay); `S04` mới tách thành `S04_A` (đọc tin nhắn, đối mặt Bảo) / `S04_B` (tin Khôi không cần bằng chứng); hội tụ ở `S03` và `S05`.
* **Thêm 2 cờ** (`free`): `doc_ghi_chu_rieng` (đặt 2A hoặc 3A, đọc 5C) và `thay_tin_nhan_bao` (đặt 4A, đọc ô Kiểm tra sau 5A và 5C).
* **Lựa chọn gốc → mã mới:** 1A, 1B giữ; 1C (nhắc chuyện Khôi hay lảng tránh) bỏ vì không có hệ quả riêng; 2A thành 2A/3A (thêm "đến trang cuối"); 2B (hỏi ai đứng sau) thành 3B; 2C (đẩy xấp vở) thành 2B; 3A, 3B, 3C thành 5A, 5B, 5C; thêm lựa chọn 4 (đọc tin nhắn / tin Khôi).
* **"Bị khóa lại cùng nhau":** dựng ở `S01` (bác bảo vệ khóa cửa chính, cửa sau kẹt vì ẩm) và giải ở `S03` (bác quay lại mở cửa).
* **Bạn cùng lớp/Người gây hiểu lầm:** thành `quoc_bao` Quốc Bảo, cậu bạn thân trong twist; xuất hiện qua tin nhắn (`S02_A`, `S03`), trực tiếp ở `S04_A`, và ở kết Bad.
* **"Tin nhắn/nhân chứng" của S03 gốc:** cụ thể hóa thành tin nhắn gửi nhầm 17:46 vào nhóm lớp (mạng chập chờn vì mưa nên tới muộn); tên truyện có nghĩa rõ (tin nhắn cuối ngày của Bảo + ghi chú riêng của Khôi).
* **1B của bản gốc** ("đề cương nằm ở ngăn bàn Khôi") nay được trả lời trong `S02_B` (Khôi mở ngăn bàn, chỗ rách là xé tay, mới thấy trưa nay).
* **Lời nói S01:** "Tớ chưa từng làm rách nó" giữ nguyên; thêm ngữ cảnh "bị đồn" qua câu hỏi của Hạ Vy và chi tiết kỳ thi/lễ hội trường nhắc một lần ở `S01`.
* **Lời thoại S03 gốc "Xin lỗi cậu nhé…"** chuyển sang `S05` (sau khi người chơi chọn cách tin/đọc tin nhắn); lia máy ngang giữ nguyên.
* **Kết cục:** giữ `END_RUNG_DONG_TUOI_TRE` (True) và `END_CHIEC_DE_CUONG_MOI` (ấm), thêm `END_NU_CUOI_NGUOI_BAN_THAN` (Bad); câu cuối mỗi kết viết để đúng trên mọi đường tới nó. Bỏ ô "Kiểm tra: bản gốc chưa ghi điều kiện".
* **Bối cảnh:** S04 gốc ("Cầu thang/sân hành lang") gom về bối cảnh B (hành lang), không thêm bối cảnh thứ ba.
* **Thêm 6 cảnh hệ quả (tổng 13 cảnh + 3 kết = 16):** `S02_C` (2A/3A — trang cuối, ghi chú riêng của Khôi), `S02_D` (2B — lời trêu lệch nhịp, trang cuối chưa mở), `S02_E` (3B — Khôi nghi nhưng chưa có bằng chứng); `S06_A` (5A xuống cầu thang tới căng-tin), `S06_B` (5B chia nhau phần ôn, dẫn thẳng tới kết ấm), `S06_C` (5C trêu chuyện thức trắng đêm). Mỗi lựa chọn đã có cảnh hệ quả riêng.
* **Bỏ "Prompt AI":** Mức 1 không có prompt.

**Sửa logic (vòng kiểm tra):**
* `S01` shot 2: nói rõ Hạ Vy lôi tờ đề cương ra từ ngăn bàn Minh Khôi (trước đây chỉ `S02_B` nhắc, đường 1A không biết nó từ đâu).
* `S02_A`: tin nhắn Hạ Vy gửi Quốc Bảo chưa đi được (mạng chập chờn), bỏ lời hồi đáp tức thì của Bảo — mâu thuẫn với tin nhóm tới muộn ở `S03`.
* `S03` shot 3: thông báo màn hình khóa chỉ hiện "Xong rồi nhé, cái đề cương…" (trước đó lộ gần hết lời nhận xé đề cương, làm đường 4B/kết Bad mất cái giá); tin đầy đủ vẫn chỉ ở `S04_A`.
* `S03` shot 1 và `S02_E` shot 4: Minh Khôi ôm xấp vở khi ra hành lang, để `S05`/`S06_A`/`S06_B` đúng trên mọi đường.
* `END_CHIEC_DE_CUONG_MOI`: bỏ ý "chưa biết ai làm rách" (sai khi đã đọc tin nhắn/đối mặt Bảo), thay bằng câu trung tính.

**Thời lượng ước tính** (cảnh chính ≈ 38s, cảnh hệ quả ≈ 28s, kết ≈ 25–30s; mọi đường 7 cảnh + kết):
* Ngắn nhất ≈ 255s · trung vị ≈ 260s · dài nhất ≈ 265s. Mọi đường dài xấp xỉ nhau vì cấu trúc đối xứng; nằm trong khoảng 180–480s.
* Mỗi đường có 4 lựa chọn (1, 2 hoặc 3, 4, 5); `S02_C/D/E`, `S04_A/B`, `S06_A/B/C` không có nút.

**Lựa chọn yếu nhất:** 5B (cầm xấp vở hẹn ôn thi) — luôn mở và luôn tới `END_CHIEC_DE_CUONG_MOI` bất kể cờ, nên là lối an toàn thiếu cái giá; có thể cho Khôi đáp lại khác nhau theo cờ khi chuyển sang game.

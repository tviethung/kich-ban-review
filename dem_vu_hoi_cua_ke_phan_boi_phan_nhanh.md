# KỊCH BẢN PHÂN NHÁNH — ĐÊM VŨ HỘI CỦA KẺ PHẢN BỘI (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `dem_vu_hoi_cua_ke_phan_boi.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | Châu Âu — dạ tiệc hoàng gia, quý tộc · tiền tệ không xuất hiện trong truyện · tên nhân vật theo thị trường châu Âu |
| Thể loại · cơ chế | Ngôn tình châu Âu kịch tính – tái ngộ đối đầu – ghen tuông & twist lật mặt. Ba năm sau ngày bị Công tước Maximilian hủy hôn, Genevieve xuất hiện tại dạ tiệc hoàng gia trong tay Sebastian, người thừa kế gia tộc đối thủ. Cái giá của lựa chọn: diễn trước cả sảnh hay lặng lẽ, thăm dò hay tin ngay vào tín hiệu cũ, công khai chung chiến tuyến hay hành động một mình — một nước đi lệch nhịp có thể làm mất bằng chứng |
| Chế độ trạng thái | `free` (2 cờ tự đặt) |
| Bối cảnh chính | A: đại sảnh vũ hội hoàng gia (cột đá, đèn chùm, cầu thang lớn, bàn chủ tọa của các trưởng lão) · B: thư phòng kín cửa cánh tây (lò sưởi, bàn gỗ chạm khắc, hộp tài liệu niêm phong) · C: ban công đá nhìn xuống sân trong dinh thự |
| Nhân vật | genevieve Genevieve (nữ chủ, váy dạ hội lụa đỏ rượu vang, găng tay satin dài, nhẫn đính hôn do Sebastian trao) · maximilian Maximilian (Công tước, lễ phục dạ tiệc đen cổ điển, ghim bạc huy hiệu Công tước) · sebastian Sebastian (vị hôn phu mới của Genevieve, vest nhung xanh đậm, nụ cười đắc thắng nông cạn) |
| Cờ là gì? | **CẢ SẢNH ĐÃ CHÚ Ý** = Genevieve thách thức Maximilian công khai giữa đại sảnh nên các trưởng lão và khách quý đã dõi theo cuộc đối đầu, có người chứng kiến cho cú chốt cuối. **TÍN HIỆU NGẦM ĐÃ GỬI** = Genevieve thì thầm tín hiệu cũ đúng lúc ở thư phòng, Maximilian nhận ra ngay và hai người ăn ý trọn vẹn |
| Cờ | `ca_sanh_chu_y=true`: đặt ở 1A, đọc ở 4A — gợi ý khóa: "Chưa ai trong sảnh để mắt tới cuộc đối đầu của hai người, các trưởng lão chưa có lý do tin" / "No one in the hall has watched your feud — the elders have no reason to trust you" · `tin_hieu_ngam=true`: đặt ở 2B, đọc ở 4A — gợi ý khóa: "Hai người chưa thật sự trao tín hiệu cũ, chưa đủ tin nhau để cùng ra tay" / "You never exchanged the old signal — not trusting enough to strike together" |
| Kết cục | `END_CAP_DOI_NGUY_HIEM` (True, cần `ca_sanh_chu_y` + `tin_hieu_ngam`, chọn 4A) · `END_MON_NO_TINH_CAM` (Bittersweet, chọn 4B) · `END_VAN_CO_LECH_NHIP` (Bad, chọn 4C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · Đại sảnh: Genevieve khoác tay Sebastian · Maximilian ghen · nhẫn đính hôn mới"] --> C1{"LỰA CHỌN 1: Thách thức hay rút lui?"}
    C1 -->|"1A · Nâng ly chạm ly Maximilian đầy thách thức giữa sảnh (đặt cờ CẢ SẢNH ĐÃ CHÚ Ý)"| S2A["S02_A · Đại sảnh: ly chạm ly · các trưởng lão dõi theo · Maximilian thì thầm hẹn cánh tây"]
    C1 -->|"1B · Xoay người rời sảnh tiệc, cố tình dẫn Maximilian đi theo"| S2B["S02_B · Hành lang cánh tây: lặng lẽ thoát khỏi Sebastian · Maximilian bám theo"]
    S2A --> S3["S03 · Thư phòng: Maximilian dồn Genevieve vào mép bàn · hộp tài liệu niêm phong"]
    S2B --> S3
    S3 --> C2{"LỰA CHỌN 2: Thăm dò hay báo hiệu?"}
    C2 -->|"2A · Tát nhẹ hoặc đẩy ngực Maximilian để thăm dò"| S4A["S04_A · Ban công: Maximilian bắt cổ tay · màn kịch lộ ra sau cú thăm dò"]
    C2 -->|"2B · Thì thầm sát tai anh tín hiệu cũ (đặt cờ TÍN HIỆU NGẦM ĐÃ GỬI)"| S4B["S04_B · Ban công: nhận ra tín hiệu ba năm trước · ăn ý ngay lập tức"]
    S4A --> S5["S05 · Hồi tưởng ba năm trước: đêm hủy hôn giả · hẹn cầu thang thứ mười hai"]
    S4B --> S5
    S5 --> C3{"LỰA CHỌN 3: Mở cửa hay khóa đường lui?"}
    C3 -->|"3A · Mở cửa kính để Sebastian tận mắt chứng kiến cú lật kèo"| S6A["S06_A · Thư phòng: Sebastian đứng chết lặng · thị vệ chặn cửa"]
    C3 -->|"3B · Chủ động bước ngược ra hành lang cài then cửa sau để khóa đường lui của Sebastian"| S6B["S06_B · Hành lang cánh tây: cài then cửa sau · Sebastian đập cửa"]
    S6A --> S7["S07 · Đại sảnh: cánh cửa cánh tây mở rộng · sổ cái mật trong tay Maximilian"]
    S6B --> S7
    S7 --> C4{"LỰA CHỌN 4: Cú chốt trước trưởng lão?"}
    C4 -->|"4A · Cùng Maximilian đặt bằng chứng lên bàn chủ tọa, công khai chung chiến tuyến (cần cờ CẢ SẢNH ĐÃ CHÚ Ý: đi 1A và cờ TÍN HIỆU NGẦM ĐÃ GỬI: đi 2B)"| S8A["S08_A · Bàn chủ tọa: ấn ghim bạc lên sổ cái · cả sảnh làm chứng"]
    C4 -->|"4B · Đặt bằng chứng rồi lùi lại để Maximilian tính món nợ ba năm"| S8B["S08_B · Bàn chủ tọa: Genevieve đặt sổ rồi lùi lại · Maximilian giữ cổ tay cô"]
    C4 -->|"4C · Tự mình giật sổ vạch mặt Sebastian, không đợi ấn của Maximilian"| S8C["S08_C · Bàn chủ tọa: Genevieve giật sổ · Sebastian phản đòn"]
    S8A --> E1(["ENDING 1 · Cặp Đôi Nguy Hiểm"])
    S8B --> E2(["ENDING 2 · Món Nợ Tình Cảm"])
    S8C --> E3(["ENDING 3 · Ván Cờ Lệch Nhịp"])
```

---

### Tuyến nhân vật

* **Genevieve:** váy dạ hội lụa đỏ rượu vang hoặc đen tuyền cắt xẻ sắc sảo, găng tay satin dài, ánh mắt kiêu hãnh và thách thức; nhẫn đính hôn mới trên ngón áp út.
* **Maximilian:** lễ phục dạ tiệc đen cổ điển, cà vạt nơ, ghim cài bạc mang huy hiệu Công tước, thần thái nguy hiểm, ánh nhìn sắc lạnh pha nét chiếm hữu.
* **Sebastian (vị hôn phu đối thủ):** vest nhung xanh đậm bóng bẩy, nụ cười đắc thắng nhưng nông cạn.

**Mở đầu / Tóm tắt:** Ba năm sau ngày bị vị hôn phu quyền thế — Maximilian — lạnh lùng hủy hôn ngay trước lễ cưới, Genevieve bất ngờ xuất hiện tại dạ tiệc hoàng gia châu Âu trong tay người thừa kế gia tộc đối thủ, công khai tuyên bố đính hôn mới. Maximilian bề ngoài giữ vẻ cao ngạo, nhưng ngay khi rời khỏi tầm mắt đám đông, anh lập tức dồn Genevieve vào thư phòng kín để đòi lại câu trả lời.

**Twist cốt lõi:** Genevieve không hề đính hôn thật với kẻ đối đầu để trả thù Maximilian — toàn bộ màn kịch tay trong tay đó là cái bẫy cô và Maximilian đã ngầm phối hợp từ ba năm trước để dụ gia tộc đối thủ tự lộ bằng chứng hãm hại cha cô; người thực sự bị lừa suốt buổi tiệc chính là vị "hôn phu mới" đang đắc thắng ngoài sảnh.

---

### S01 · Đại sảnh vũ hội hoàng gia — Đêm dạ tiệc (~40s)

**Nhân vật:** Genevieve · Sebastian · Maximilian · **Đạo cụ neo:** nhẫn đính hôn (gieo luôn sổ cái mật cất trong thư phòng cánh tây)

**Bối cảnh & neo không gian:** Đại sảnh cổ điển cột đá cẩm thạch cao vút, đèn chùm pha lê rực sáng, bàn tiệc rượu champagne ở rìa sảnh, cầu thang lớn, bàn chủ tọa của các trưởng lão quý tộc ở cuối sảnh và cánh cửa gỗ đôi dẫn sang cánh tây phía sau.

**Ánh sáng & màu sắc:** Ánh đèn chùm vàng rực rỡ tương phản với sắc đỏ rượu vang của váy Genevieve và bộ lễ phục đen của Maximilian; tông đỏ thẫm – đen – vàng kim tạo cảm giác xa hoa và căng thẳng.

Shot 1 (Toàn cảnh): Giữa đại sảnh đông khách quý tộc, Genevieve khoác tay Sebastian bước xuống cầu thang lớn; ánh mắt cả khán phòng đổ dồn vào họ.

Shot 2 (Trung cảnh): Maximilian đứng bên bàn rượu, ly champagne trên tay khẽ khựng lại; ánh mắt anh khóa chặt vào bàn tay Genevieve đang đặt trên tay Sebastian.

Shot 3 (Cận cảnh): Chiếc nhẫn đính hôn mới trên tay Genevieve bắt sáng đèn chùm — Sebastian khoe nó như một chiến lợi phẩm; ly champagne của Maximilian đặt xuống bàn một tiếng gọn gàng.

Shot 4 (Cận mặt & thoại):

**Sebastian:** "Ngài Maximilian, thật tiếc vì người từng thuộc về ngài giờ đã chọn một cái tên xứng đáng hơn. Sổ hồi môn của nhà tôi đã nằm sẵn trong thư phòng cánh tây — chẳng ai ngoài tôi mở được."

**Maximilian:** "Thứ tôi chưa từng buông tay, chưa bao giờ đến lượt người khác nhận."

**Genevieve:** "Ngài tự tin quá rồi, Công tước. Ba năm trước chính ngài là người ký giấy hủy hôn."

**[LỰA CHỌN 1: Thách thức hay rút lui?]**
* **1A** · Genevieve nâng ly chạm nhẹ vào ly của Maximilian đầy thách thức giữa sảnh → `S02_A` (đặt cờ CẢ SẢNH ĐÃ CHÚ Ý `ca_sanh_chu_y`)
* **1B** · Genevieve xoay người rời khỏi sảnh tiệc, cố tình dẫn Maximilian đi theo → `S02_B`

### S02_A · Đại sảnh — sau 1A (~34s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** hai ly champagne chạm nhau

**Bối cảnh & neo không gian:** Giữa đại sảnh gần bàn tiệc rượu; các trưởng lão quý tộc ở bàn chủ tọa quay đầu nhìn sang; Sebastian đứng lùi một bước, bị một vị khách giữ lại hỏi chuyện.

**Ánh sáng & màu sắc:** Đèn chùm vàng rực chiếu thẳng vào hai người; tiếng nhạc dịu xuống.

Shot 1 (Trung cảnh): Genevieve nâng ly tới trước ly của Maximilian, chạm một tiếng "keng" trong vắt giữa sảnh yên tĩnh. Những tiếng xì xào lan nhanh: "Công tước và vị hôn thê cũ."

Shot 2 (Cận mặt & thoại): **Genevieve:** "Chúc mừng ngài — vì đã mất đi thứ ngài chưa từng biết giữ." — **Maximilian** (thì thầm, môi gần như không động): "Cánh tây. Một mình. Ngay bây giờ."

Shot 3 (Trung cảnh): Genevieve mỉm cười, quay sang Sebastian: "Em cần chỉnh lại găng tay." Cô bước về phía cánh cửa gỗ đôi, ánh mắt của các trưởng lão theo cô suốt dọc sảnh. Maximilian đặt ly xuống và đi theo, chậm rãi.

→ `S03`.

### S02_B · Hành lang cánh tây — sau 1B (~34s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** cánh cửa gỗ đôi dẫn sang cánh tây

**Bối cảnh & neo không gian:** Hành lang cánh tây dài lát đá, tường treo chân dung tiền nhân; tiếng nhạc đại sảnh vọng lại xa dần phía sau cánh cửa gỗ đôi.

**Ánh sáng & màu sắc:** Ánh đèn dầu vàng thưa, đối lập với ánh chùm rực rỡ của sảnh; bóng váy đỏ kéo dài trên đá.

Shot 1 (Trung cảnh): Genevieve xoay người giữa lúc Sebastian đang bận đáp lời một vị khách, lặng lẽ rời sảnh qua cửa gỗ đôi mà không ai để ý.

Shot 2 (Cận cảnh): Cô đi nhanh dọc hành lang cánh tây, tay nắm chặt chiếc nhẫn như để trấn tĩnh; sau lưng cô, bước chân Maximilian đã vang lên.

Shot 3 (Trung cảnh & thoại): **Maximilian** (giọng trầm, từ phía sau): "Em nghĩ có thể bỏ đi mà không để tôi hỏi một câu?" — **Genevieve:** "Vậy theo tôi vào thư phòng, nếu ngài đủ can đảm."

→ `S03`.

### S03 · Thư phòng kín cửa — Cánh tây dinh thự (~36s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** hộp tài liệu niêm phong trên bàn gỗ (sổ hồi môn của Sebastian — thực chất là sổ cái mật)

**Bối cảnh & neo không gian:** Thư phòng cổ điển tường gỗ tối màu, lò sưởi đang cháy lửa đỏ nhẹ, bàn làm việc gỗ chạm khắc đặt chiếc hộp tài liệu niêm phong, khung cửa sổ cao và cánh cửa gỗ nặng đóng kín phía sau; cửa kính thư phòng thông ra ban công đá.

**Ánh sáng & màu sắc:** Ánh lửa lò sưởi cam đỏ hắt ngang hòa cùng ánh đèn bàn vàng trầm, tạo bóng đổ sâu trên gương mặt hai nhân vật khi đối đầu trực diện.

Shot 1 (Trung cảnh): Genevieve vừa bước vào thư phòng thì cánh cửa gỗ phía sau bị đẩy khép lại và chốt khóa; Maximilian bước tới ép cô lùi sát mép bàn gỗ, nơi chiếc hộp tài liệu niêm phong nằm yên.

Shot 2 (Cận cảnh): Một tay Maximilian chống lên mặt bàn chặn lối thoát của Genevieve, ánh mắt tối sầm lại vì giận dữ và chiếm hữu.

Shot 3 (Trung cảnh): Genevieve không hề lùi bước, ngẩng cằm nhìn thẳng vào anh với nụ cười nửa miệng sắc sảo.

Shot 4 (Cận mặt & thoại):

**Maximilian:** "Em nghĩ tôi sẽ đứng nhìn em đeo chiếc nhẫn của hắn bước vào lễ đường sao?"

**Genevieve:** "Chẳng phải ngài muốn tôi biến mất khỏi giới quý tộc này sao? Giờ tôi quay lại với vị thế ngang hàng rồi đấy."

**Maximilian:** "Nếu muốn chọc tức tôi, em làm được rồi. Nhưng đừng hòng bước ra khỏi cửa với cái tên của nhà hắn."

**[LỰA CHỌN 2: Thăm dò hay báo hiệu?]**
* **2A** · Genevieve giơ tay tát nhẹ hoặc đẩy mạnh ngực Maximilian để thăm dò phản ứng → `S04_A`
* **2B** · Genevieve thì thầm sát tai anh, tung tín hiệu cho thấy màn kịch đã đạt mục đích → `S04_B` (đặt cờ TÍN HIỆU NGẦM ĐÃ GỬI `tin_hieu_ngam`)

### S04_A · TWIST BẺ LÁI MÀN KỊCH — Ban công đá, sau 2A (~36s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** nhẫn đính hôn + chìa khóa nhỏ bằng đồng (bản đúc từ ba năm trước)

**Bối cảnh & neo không gian:** Ban công đá nhìn xuống sân trong dinh thự, lan can chạm khắc cổ điển, khung cửa kính mở ra thư phòng sáng ánh lửa lò sưởi phía sau và sảnh tiệc lấp lánh ánh đèn ở cánh đối diện.

**Ánh sáng & màu sắc:** Ánh lửa cam ấm hắt từ trong phòng ra hòa với sắc xanh đêm lạnh lẽo ngoài ban công, tạo bước chuyển bất ngờ từ đối đầu sang đồng lõa.

Shot 1 (Trung cảnh): Bàn tay đeo găng của Genevieve giáng xuống ngực áo Maximilian — một cái tát nhẹ rồi đẩy mạnh. Anh không lùi; tay anh bắt lấy cổ tay cô, giữ chặt. Ngoài hành lang, tiếng bước chân Sebastian vang lên; nét căng thẳng trên mặt hai người lập tức biến mất, thay bằng sự ăn ý lạnh lùng.

Shot 2 (Cận mặt & thoại): **Maximilian** (thì thầm): "Em tát mạnh hơn kế hoạch." — **Genevieve:** "Tôi cần biết ngài còn diễn, hay đã giận thật." — **Maximilian:** "Cả hai." Anh kéo cô ra ban công đá, khép cửa kính.

Shot 3 (Cận cảnh): Genevieve tháo chiếc nhẫn đính hôn đặt vào lòng bàn tay Maximilian; anh đáp lại bằng chiếc chìa khóa nhỏ bằng đồng — chìa khóa hộp tài liệu niêm phong, bản sao anh cho đúc từ ba năm trước. Chiếc nhẫn mang huy hiệu gia tộc Sebastian chính là con dấu để chứng minh sổ cái do tay hắn ký.

Shot 4 (Cận mặt & thoại):

**Genevieve:** "Hắn đã mang toàn bộ sổ sách mật tới dạ tiệc để khoe mẽ với tôi rồi."

**Maximilian:** "Ba năm qua em diễn tốt hơn tôi tưởng. Suýt chút nữa chính tôi cũng tin em hận tôi thật. Nhớ lấy: cuốn sổ chỉ thành chứng cứ khi có ấn của tôi — chiếc ghim bạc này — và các trưởng lão tận mắt chứng kiến."

**Genevieve:** "Phần hận ngài để tôi tính sau. Đêm nay phải dọn sạch gia tộc hắn trước đã."

Shot 5 (Lia máy ngang): Maximilian kéo nhẹ eo Genevieve đứng sát bên cạnh khi tiếng bước chân Sebastian dừng lại ngoài hành lang, gần cánh cửa gỗ thư phòng.

→ `S05`.

### S04_B · TWIST BẺ LÁI MÀN KỊCH — Ban công đá, sau 2B (~36s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** nhẫn đính hôn + chìa khóa nhỏ bằng đồng (bản đúc từ ba năm trước)

**Bối cảnh & neo không gian:** Ban công đá nhìn xuống sân trong dinh thự, lan can chạm khắc cổ điển, khung cửa kính mở ra thư phòng sáng ánh lửa lò sưởi phía sau và sảnh tiệc lấp lánh ánh đèn ở cánh đối diện.

**Ánh sáng & màu sắc:** Ánh lửa cam ấm hắt từ trong phòng ra hòa với sắc xanh đêm lạnh lẽo ngoài ban công, tạo bước chuyển bất ngờ từ đối đầu sang đồng lõa.

Shot 1 (Trung cảnh): Genevieve kiễng chân thì thầm sát tai Maximilian một câu duy nhất — **Genevieve:** "Cầu thang thứ mười hai. Mồi đã cắn câu." Maximilian đứng sững nửa nhịp, rồi thở ra một hơi dài. Ngoài hành lang, tiếng bước chân Sebastian vang lên; nét căng thẳng trên mặt hai người lập tức biến mất, thay bằng sự ăn ý lạnh lùng.

Shot 2 (Cận mặt & thoại): **Maximilian** (thì thầm): "Ba năm tôi chỉ chờ nghe đúng câu đó." Anh kéo cô ra ban công đá, khép cửa kính.

Shot 3 (Cận cảnh): Genevieve tháo chiếc nhẫn đính hôn đặt vào lòng bàn tay Maximilian; anh đáp lại bằng chiếc chìa khóa nhỏ bằng đồng — chìa khóa hộp tài liệu niêm phong, bản sao anh cho đúc từ ba năm trước. Chiếc nhẫn mang huy hiệu gia tộc Sebastian chính là con dấu để chứng minh sổ cái do tay hắn ký.

Shot 4 (Cận mặt & thoại):

**Genevieve:** "Hắn đã mang toàn bộ sổ sách mật tới dạ tiệc để khoe mẽ với tôi rồi."

**Maximilian:** "Ba năm qua em diễn tốt hơn tôi tưởng. Suýt chút nữa chính tôi cũng tin em hận tôi thật. Nhớ lấy: cuốn sổ chỉ thành chứng cứ khi có ấn của tôi — chiếc ghim bạc này — và các trưởng lão tận mắt chứng kiến."

**Genevieve:** "Phần hận ngài để tôi tính sau. Đêm nay phải dọn sạch gia tộc hắn trước đã."

Shot 5 (Lia máy ngang): Maximilian kéo nhẹ eo Genevieve đứng sát bên cạnh khi tiếng bước chân Sebastian dừng lại ngoài hành lang, gần cánh cửa gỗ thư phòng.

→ `S05`.

### S05 · Hồi tưởng — Ba năm trước, đêm hủy hôn (~34s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** tập thư và sổ ghi chép của cha Genevieve (đã khuất) · ghim bạc huy hiệu Công tước

**Bối cảnh & neo không gian:** Chính thư phòng cánh tây này ba năm trước, đêm trước lễ cưới; bàn gỗ chạm khắc chưa có hộp tài liệu niêm phong; lò sưởi cháy nhỏ; chân dung tiền nhân phủ khăn tang.

**Ánh sáng & màu sắc:** Ánh lửa cam trầm, tông ấm nhạt mờ viền như ký ức; trở về hiện tại là sắc lạnh xanh đêm.

Shot 1 (Trung cảnh): Hình ảnh tay hai người trên ban công mờ đi, thay bằng thư phòng ba năm trước. Genevieve trong váy cưới chưa mặc xong, trước mặt cô là tập thư của người cha vừa mất; Maximilian đặt tờ giấy lên bàn: dấu vết cho thấy gia tộc Aldern đã gài bẫy cha cô.

Shot 2 (Cận mặt & thoại): **Maximilian:** "Nếu tôi hủy hôn ngay trước lễ cưới, cả giới quý tộc sẽ tin tôi bỏ rơi em — và nhà Aldern sẽ hạ cảnh giác." — **Genevieve:** "Ba năm. Rồi em sẽ quay lại, trong tay một người của họ."

Shot 3 (Cận cảnh): Maximilian tháo chiếc ghim bạc huy hiệu Công tước đặt vào lòng bàn tay cô rồi lấy lại, như một lời thề. **Maximilian:** "Khi mồi cắn câu, em chỉ cần nói: cầu thang thứ mười hai." — **Genevieve:** "Vậy ngài phải hận em thật giống."

Shot 4 (Trung cảnh): Anh cầm bút, ký tờ giấy hủy hôn trước mặt cô; mực đen loang ra như một vết thương. Cảnh trở lại hiện tại: ban công đá lạnh, tiếng bước chân Sebastian đã gần.

→ LỰA CHỌN 3.

**[LỰA CHỌN 3: Mở cửa hay khóa đường lui?]**
* **3A** · Mở cửa kính để Sebastian tận mắt chứng kiến cú lật kèo → `S06_A`
* **3B** · Chủ động bước ngược ra hành lang cánh tây, cài then cửa sau để khóa chặt đường lui của Sebastian → `S06_B`

### S06_A · Thư phòng — sau 3A (~34s)

**Nhân vật:** Genevieve · Maximilian · Sebastian (không thoại) · **Đạo cụ neo:** hộp tài liệu niêm phong (trước: đóng · sau: mở, sổ cái mật lộ ra)

**Bối cảnh & neo không gian:** Thư phòng với lò sưởi đang cháy; hộp tài liệu niêm phong trên bàn gỗ chạm khắc; cửa kính ban công ở một đầu phòng, cánh cửa gỗ nặng ra hành lang ở đầu kia.

**Ánh sáng & màu sắc:** Ánh lửa lò sưởi cam đỏ hắt lên gương mặt tái đi của Sebastian khi hắn đứng ở ngưỡng cửa.

Shot 1 (Trung cảnh): Cánh cửa gỗ nặng bật mở — Sebastian bước vào thư phòng tìm Genevieve. Cô đẩy cửa kính ban công mở rộng cho hắn thấy rõ: Maximilian bước vào phòng, tra chiếc chìa đồng vào hộp tài liệu niêm phong, mở nắp và lấy ra sổ cái mật của gia tộc hắn. Chiếc ly trong tay Sebastian rơi xuống đá, vỡ tan.

Shot 2 (Cận mặt & thoại): **Genevieve:** "Để hắn tự thấy thì hắn sẽ không còn đường chối." — **Maximilian:** "Mời ngài ở lại, Sebastian. Ngài có phần trong đêm nay." Sebastian chết lặng, không thốt nên lời.

Shot 3 (Trung cảnh): Hai thị vệ của Maximilian đứng chặn cửa hành lang sau lưng Sebastian; Maximilian cầm sổ cái, Genevieve khoác tay anh, cả hai bước về phía đại sảnh, Sebastian bị buộc phải đi theo.

→ `S07`.

### S06_B · Hành lang cánh tây — sau 3B (~34s)

**Nhân vật:** Genevieve · Maximilian · **Đạo cụ neo:** then cài cửa sau cánh tây

**Bối cảnh & neo không gian:** Hành lang cánh tây dài lát đá; ở cuối hành lang là cánh cửa sau dẫn ra sân xe ngựa, ở đầu kia là cánh cửa gỗ đôi dẫn ra đại sảnh.

**Ánh sáng & màu sắc:** Ánh đèn dầu vàng thưa; tiếng nhạc đại sảnh vọng rõ hơn khi cửa gỗ đôi mở hé.

Shot 1 (Trung cảnh): Genevieve rời ban công, bước ngược theo hành lang cánh tây, đi nhanh về phía cánh cửa sau — lối thoát duy nhất ra sân xe ngựa của Sebastian — trước khi hắn kịp lùng tới đây.

Shot 2 (Cận cảnh): Cô cài then chặt cánh cửa sau; ngoài hành lang, Sebastian đang đi tìm cô, thử đẩy cánh cửa sau để ra xe ngựa nhưng cửa đã bị khóa. Hắn chỉ còn một đường: quay về đại sảnh.

Shot 3 (Trung cảnh & thoại): Maximilian đến bên cô, sổ cái mật trong tay — anh đã mở hộp bằng chìa khóa đồng. **Maximilian:** "Hắn sẽ phải đi qua sảnh." — **Genevieve:** "Và các trưởng lão sẽ đang đợi sẵn."

→ `S07`.

### S07 · Cú chốt giữa đại sảnh — Khi mặt nạ sụp đổ (~38s)

**Nhân vật:** Genevieve · Maximilian · Sebastian · **Đạo cụ neo:** sổ cái mật (trước: niêm phong · sau: đã mở)

**Bối cảnh & neo không gian:** Quay lại trung tâm đại sảnh vũ hội dưới ánh đèn chùm pha lê, cầu thang lớn, bàn chủ tọa của các trưởng lão quý tộc và cửa chính dẫn ra xe ngựa/xe sang chờ sẵn bên ngoài.

**Ánh sáng & màu sắc:** Ánh đèn chùm rực rỡ chiếu thẳng vào trung tâm sảnh, phơi bày toàn bộ sự thật trước đám đông quý tộc.

Shot 1 (Toàn cảnh): Cánh cửa cánh tây mở rộng; Maximilian tay trong tay với Genevieve bước ra giữa đại sảnh trong sự sững sờ của toàn bộ khách mời, sổ cái mật trong tay anh. Ở ngưỡng cửa cánh tây phía sau họ, Sebastian xuất hiện, mặt trắng bệch.

Shot 2 (Trung cảnh): Các trưởng lão ở bàn chủ tọa đứng dậy; tiếng nhạc dừng hẳn. Ánh mắt Sebastian khóa vào cuốn sổ — hắn đã hiểu mình bị gài bẫy, và giờ cả sảnh cũng sắp hiểu.

Shot 3 (Cận mặt & thoại): **Sebastian:** "Hai người... ngay từ đầu đã là một phe?!"

Shot 4 (Toàn cảnh chậm): Genevieve và Maximilian đứng sát nhau dưới đèn chùm, cuốn sổ nằm giữa hai người, chỉ cách bàn chủ tọa vài bước chân. Cô có thể đặt nó xuống cùng anh, đặt xuống rồi lùi lại, hoặc tự tay giật lấy.

**[LỰA CHỌN 4: Cú chốt trước trưởng lão?]**
* **4A** · Genevieve cùng Maximilian đặt tập tài liệu mật lên bàn chủ tọa, công khai đứng chung chiến tuyến → `S08_A` — *locked: cần cờ CẢ SẢNH ĐÃ CHÚ Ý (đi 1A) và cờ TÍN HIỆU NGẦM ĐÃ GỬI (đi 2B). Gợi ý khóa: "Chưa ai trong sảnh để mắt tới cuộc đối đầu của hai người" / "Hai người chưa thật sự trao tín hiệu cũ."*
* **4B** · Genevieve đặt tập tài liệu lên bàn rồi lùi lại, để Maximilian ấn ghim bạc xác nhận và giữ cô lại tính món nợ ba năm → `S08_B`
* **4C** · Genevieve tự giật sổ khỏi tay Maximilian, vạch mặt Sebastian ngay, không đợi ấn của Công tước → `S08_C`

### S08_A · Bàn chủ tọa — Ấn ghim bạc, sau 4A (~32s)

**Nhân vật:** Genevieve · Maximilian · Trưởng lão (vai phụ, ít thoại) · **Đạo cụ neo:** sổ cái mật (trước: chưa ấn · sau: có dấu ghim bạc)

**Bối cảnh & neo không gian:** Bàn chủ tọa dài trước các trưởng lão quý tộc ở cuối đại sảnh; sổ cái mật nằm giữa bàn; khách mời vây thành vòng tròn.

**Ánh sáng & màu sắc:** Đèn chùm rọi thẳng xuống mặt bàn, sắc vàng kim và đỏ rượu vang.

Shot 1 (Trung cảnh): Genevieve và Maximilian cùng đặt tay lên cuốn sổ cái rồi đặt lên bàn chủ tọa. **Trưởng lão:** "Cuốn sổ này có ai làm chứng không?" — **Genevieve:** "Cả sảnh đã thấy ngài Công tước và tôi đối đầu suốt đêm. Không ai nghĩ chúng tôi là một phe."

Shot 2 (Cận cảnh): Maximilian ấn chiếc ghim bạc huy hiệu Công tước lên trang đầu, dấu ấn lõm xuống giấy, cạnh chiếc nhẫn huy hiệu nhà Sebastian mà anh đặt xuống làm con dấu; các trưởng lão cúi nhìn rồi gật đầu.

Shot 3 (Cận mặt & thoại): Sebastian tái mét bị hai thị vệ giữ lại. **Maximilian:** "Cảm ơn vì đã tự tay mang bằng chứng tới lễ đính hôn của chúng tôi."

→ `END_CAP_DOI_NGUY_HIEM`

### S08_B · Bàn chủ tọa — Lùi lại, sau 4B (~32s)

**Nhân vật:** Genevieve · Maximilian · Trưởng lão (vai phụ, ít thoại) · **Đạo cụ neo:** sổ cái mật

**Bối cảnh & neo không gian:** Bàn chủ tọa dài trước các trưởng lão quý tộc ở cuối đại sảnh; sổ cái mật nằm giữa bàn; khách mời vây quanh.

**Ánh sáng & màu sắc:** Đèn chùm rọi thẳng xuống bàn; bóng Genevieve lùi dần ra rìa ánh sáng.

Shot 1 (Trung cảnh): Genevieve đặt cuốn sổ lên bàn chủ tọa rồi lùi một bước, buông tay khỏi Maximilian. Các trưởng lão chờ ấn xác nhận.

Shot 2 (Cận cảnh): Maximilian đặt chiếc nhẫn huy hiệu nhà Sebastian cạnh sổ rồi ấn chiếc ghim bạc huy hiệu Công tước lên trang đầu; các trưởng lão cúi nhìn trang giấy, không ai nói gì. **Maximilian:** "Cảm ơn vì đã tự tay mang bằng chứng tới lễ đính hôn của chúng tôi." Sebastian bị thị vệ dẫn đi.

Shot 3 (Cận mặt): Anh quay sang cô, bàn tay nắm lấy cổ tay cô không chịu buông.

→ `END_MON_NO_TINH_CAM`

### S08_C · Bàn chủ tọa — Giật sổ, sau 4C (~32s)

**Nhân vật:** Genevieve · Sebastian · Maximilian (đứng bất động) · **Đạo cụ neo:** sổ cái mật (chưa có dấu ấn Công tước)

**Bối cảnh & neo không gian:** Bàn chủ tọa dài; các trưởng lão đứng dậy; khách mời chen chúc.

**Ánh sáng & màu sắc:** Đèn chùm sáng gắt, bóng người đổ chồng chéo lên nhau.

Shot 1 (Trung cảnh): Genevieve giật cuốn sổ khỏi tay Maximilian và đập xuống bàn chủ tọa trước khi anh kịp ấn ghim bạc. **Genevieve:** "Đây là sổ sách của hắn! Chính tay hắn ký!"

Shot 2 (Cận mặt & thoại): Sebastian lấy lại bình tĩnh, mỉm cười nhạt. **Sebastian:** "Một cuốn sổ không có ấn của Công tước chỉ là giấy. Thưa các vị, cô ta vừa tự tay giả mạo bằng chứng."

Shot 3 (Trung cảnh): Các trưởng lão trao đổi ánh mắt rồi đồng loạt quay đi. Maximilian đứng bất động, ghim bạc vẫn cài trên ve áo, chưa kịp ấn xuống.

→ `END_VAN_CO_LECH_NHIP`

### CÁC KẾT CỤC

#### END_CAP_DOI_NGUY_HIEM · ENDING 1 – Cặp Đôi Nguy Hiểm *(True)*

**Cách đạt:** đi 1A (thách thức giữa sảnh) + 2B (tín hiệu ngầm), rồi chọn 4A, qua S08_A. **Chơi lại:** từ LỰA CHỌN 1, chọn 1A; ở LỰA CHỌN 2, chọn 2B.

Genevieve và Maximilian chính thức công khai đứng chung chiến tuyến, nghiền nát kẻ thù ngay tại vũ hội. Maximilian khẽ cúi đầu hôn lên mu bàn tay Genevieve giữa ánh đèn chùm. **Genevieve:** "Món nợ ba năm, ngài vẫn phải trả." — **Maximilian:** "Cả đời này, nếu em cho phép."

**Lời dẫn (VO / Dòng kết):** "Hai kẻ từng bị cả giới quý tộc gọi là kẻ thù, đêm nay đứng cùng một phía — và không ai trong sảnh còn dám gọi họ bằng cái tên cũ."

#### END_MON_NO_TINH_CAM · ENDING 2 – Món Nợ Tình Cảm *(Bittersweet)*

**Cách đạt:** chọn 4B ở LỰA CHỌN 4 (mọi tổ hợp cờ), qua S08_B. **Chơi lại:** thử 1A + 2B + 4A để mở kết True.

Vụ án gia tộc khép lại, nhưng Maximilian giữ chặt Genevieve không cho rời đi để tính tiếp "món nợ" ba năm xa cách. **Maximilian:** "Việc của gia tộc hắn xong rồi. Còn món nợ ba năm của chúng ta thì chưa." — **Genevieve:** "Ngài định tính bằng gì?" — **Maximilian:** "Bằng cả đêm nay — và không ai rời khỏi cánh cửa này."

**Lời dẫn (VO / Dòng kết):** "Kẻ thù đã gục. Còn người ở lại phải trả một món nợ không ghi trong sổ nào."

#### END_VAN_CO_LECH_NHIP · ENDING 3 – Ván Cờ Lệch Nhịp *(Bad)*

**Cách đạt:** chọn 4C ở LỰA CHỌN 4 (mọi tổ hợp cờ), qua S08_C. **Chơi lại:** từ LỰA CHỌN 4, chọn 4B (hoặc 4A khi đủ cờ).

Sebastian rút lui giữa tiếng xì xào của khách mời, danh dự còn nguyên; Genevieve đứng một mình giữa vòng người, chiếc găng satin siết chặt, nhận ra mình vừa tự tay phá vỡ ván cờ ba năm.

**Lời dẫn (VO / Dòng kết):** "Bẫy giăng suốt ba năm, bại vì một giây không đợi nhau."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**
* Thêm chế độ `free` với 2 cờ: `ca_sanh_chu_y` (đặt ở 1A) và `tin_hieu_ngam` (đặt ở 2B), cùng được đọc ở lựa chọn 4A.
* **Tách nhánh thật:** LỰA CHỌN 1 (S02_A giữa sảnh / S02_B hành lang cánh tây), LỰA CHỌN 2 (S04_A tát thăm dò / S04_B thì thầm tín hiệu — hai cảnh ban công đầy đủ), LỰA CHỌN 3 (S06_A mở cửa kính / S06_B khóa cửa sau), LỰA CHỌN 4 (S08_A / S08_B / S08_C → ba kết). Mỗi cặp nhập lại ở cảnh mở đầu trung tính: S03, S05, S07.
* **Đổi cấu trúc cảnh:** S02 gốc nay là S03 (thư phòng), S03 gốc nay là S04_A/S04_B (ban công), S04 gốc nay là S07 (đại sảnh); cú chốt "đặt tài liệu lên bàn chủ tọa" và nụ hôn mu bàn tay chuyển sang S08_A/phần kết.
* **Thêm cảnh mới (tổng 13 cảnh + 3 kết = 16):** S02_A/S02_B (dẫn từ sảnh sang thư phòng), S05 hồi tưởng ba năm trước (cảnh tiết lộ trước cao trào: vì sao có màn kịch, tín hiệu "cầu thang thứ mười hai"), S06_A/S06_B (hệ quả của lựa chọn 3), S08_A/S08_B/S08_C (cảnh dẫn vào từng kết).
* Thêm lựa chọn 4 và kết thứ ba `END_VAN_CO_LECH_NHIP` (Bad). Gán loại: `END_CAP_DOI_NGUY_HIEM` = True, `END_MON_NO_TINH_CAM` = Bittersweet; bản gốc không ghi điều kiện, nay có điều kiện rõ ràng ở lựa chọn 4.
* Sửa lỗ hổng: nhẫn đính hôn gieo ở S01 và có vai trò (con dấu gia tộc Sebastian chứng minh sổ do hắn ký); sổ cái mật được Sebastian nhắc ở S01 và nằm trong hộp tài liệu niêm phong ở thư phòng; chiếc chìa khóa đồng "đổi lấy nhẫn" có nguồn gốc rõ (bản đúc từ ba năm trước); quy tắc "cuốn sổ chỉ thành chứng cứ khi có ấn ghim bạc của Công tước và trưởng lão chứng kiến" gieo ở S04 và S05 để kết Bad có logic.
* Làm rõ vì sao Maximilian dồn Genevieve vào thư phòng nếu hai người cùng một phe: S03 giữ thoại gốc (ghen tuông nửa thật nửa diễn); S04_A có "Cả hai", S04_B có "Ba năm tôi chỉ chờ nghe đúng câu đó"; S05 cho thấy lời hẹn cũ. Lựa chọn 2A/2B giờ tạo khác biệt thật (bản gốc: S03 luôn mở bằng "nét căng thẳng biến mất").
* Bỏ khối "Prompt AI"; bỏ số giây từng shot. Vai phụ không tên: hai thị vệ của Maximilian (S06_A), trưởng lão (S08_A/B). Tối đa 3 người có thoại trong một cảnh (S01, S07).

**Sửa logic (vòng kiểm tra):**
* Lựa chọn 3B: nhãn cũ "bước ra sảnh" không khớp `S06_B` (cảnh ở hành lang cài then cửa sau); đổi nhãn ở sơ đồ, nút chọn và `S06_B`; thêm lý do Sebastian thử cửa sau (đi tìm Genevieve).
* `S04_A`/`S04_B` shot 5: "bóng Sebastian sau lớp kính" mâu thuẫn với `S06_B` (hắn chưa tới thư phòng); đổi thành tiếng bước chân ngoài hành lang.
* `S07` shot 1–2: bỏ "thở dốc" và "nhận ra bị gài bẫy từ đầu" để đúng cả khi Sebastian đã chứng kiến ở `S06_A` lẫn khi chưa (`S06_B`).
* `S08_A`/`S08_B`: chiếc nhẫn Genevieve đã trao Maximilian ở `S04` được đặt cạnh sổ làm con dấu, khớp lời gieo ở `S04`.
* Sơ đồ: nhãn cờ ở nút 4A ghi đủ tên "CẢ SẢNH ĐÃ CHÚ Ý" / "TÍN HIỆU NGẦM ĐÃ GỬI" như thẻ tập.

**Thời lượng ước tính (cảnh ~32–40s, kết ~28s):** mọi đường đều 9 cảnh + kết: S01 40 + S02 34 + S03 36 + S04 36 + S05 34 + S06 34 + S07 38 + S08 32 + kết 28 = 312s. Ngắn nhất ≈ 312s · trung vị ≈ 312s · dài nhất ≈ 312s (truyện tuyến tính, các đường chỉ khác nhau về nội dung); mỗi đường có 4 lựa chọn.

**Kiểm tra tổ hợp cờ ở LỰA CHỌN 4:** (không cờ) → 4B, 4C mở; (`ca_sanh_chu_y`) → 4B, 4C; (`tin_hieu_ngam`) → 4B, 4C; (cả hai) → 4A, 4B, 4C. Mọi tổ hợp có ≥ 2 lựa chọn mở; cả 3 kết tới được từ S01.

**Lựa chọn yếu nhất:** LỰA CHỌN 3 — S06_A/S06_B khác cảnh nhưng không đặt/đọc cờ và nhập lại ở S07; nó chủ yếu đổi cách Sebastian xuất hiện. Kế tiếp là LỰA CHỌN 1: S02_A/S02_B chỉ khác ở việc có đặt cờ hay không.

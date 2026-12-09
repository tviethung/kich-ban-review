# NHÀ CỦA NHỮNG KẺ KHÔNG THỂ CHẾT — PHẦN 2 · NHÁNH 2 "DAO BẠC"

> Bản kịch bản game `GM45` (`kich-ban-game/45_nha_cua_nhung_ke_khong_the_chet`), sinh tự động từ `scenes.json`. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại. Tổng thời lượng phần: 409s.

**Hook:** GM45-HK01 chỉ chạy trước Phần 1; Phần 2 nối từ C1/1B, không lặp lại hook và không pending của hook.

**Thể loại:** Fantasy đô thị – Thriller siêu nhiên – Drama tâm lý · live-action 9:16 · Sài Gòn

**Cơ chế:** kịch bản game GM45 (free mode, 1 cờ `tang_hinh` = TÀNG HÌNH: đặt ở 6B, đọc ở 7B) · mỗi node 28–40s, kết 29–30s

---

### Sơ đồ phân nhánh PHẦN 2
```mermaid
flowchart TD
    P1IN["S01_B · Từ PHẦN 1 – lựa chọn: Hỏi thẳng: 'Ai cầm dao bạc?'"]
    P1IN --> S022
    S022["S02_2 · Phần 2 · Dao bạc đâu?"]
    S022 --> S022K
    S022K["S02_2K · Phần 2 · Con dao trên sàn"]
    S022K --> C4{"LỰA CHỌN 4: Dao bạc nằm dưới chân An"}
    C4 -->|"4A · Tin Khôi, yêu cầu anh kể lại toàn bộ"| S032A
    C4 -->|"4B · Giữ khoảng cách, nhặt Dao Bạc và không đưa cho ai"| S032B
    C4 -->|"4C · Dùng sức mạnh hấp thụ lên Khôi (chạm máu vết thương) để kiểm chứng"| S032C
    S032A["S03_2A · Phần 3 · Tin Khôi"]
    S032A --> S032
    S032B["S03_2B · Phần 3 · Nhặt dao"]
    S032B --> S032
    S032C["S03_2C · Phần 3 · Hấp thụ Khôi"]
    S032C --> S032
    S032["S03_2 · Phần 3 · Kẻ hấp thụ đã khoét lỗ"]
    S032 --> S032X
    S032X["S03_2X · Phần 3 · Vì ông muốn chết"]
    S032X --> C5{"LỰA CHỌN 5: An là lỗ thủng, ông Trúc muốn chết"}
    C5 -->|"5A · Hỏi thẳng: 'Ông muốn chết, phải không?'"| S042A
    C5 -->|"5B · Trao dao cho Khôi, người trung thành nhất với ông"| END2B
    C5 -->|"5C · Quay mũi dao về phía tim mình"| END2C
    S042A["S04_2A · Phần 4 · Phản bội từ trụ cột"]
    S042A --> C8{"LỰA CHỌN 8: (phụ) Ông Trúc xin được chết"}
    C8 -->|"8A · Giúp ông chết"| END2A1
    C8 -->|"8B · Buộc ông tiếp tục sống"| END2A2
    END2A1(["BITTERSWEET ENDING · Giúp ông chết"])
    END2A2(["HOLLOW ENDING · Buộc ông tiếp tục sống"])
    END2B(["DARK ENDING · Khôi là kẻ phản bội"])
    END2C(["DEAD ENDING · Không ai trong sạch"])
```

### Tuyến nhân vật
* **Lê Hoàng An:** trầm lặng, đa nghi, hay tự trách; mới vào nhà 3 tháng nên vẫn thấy mình là kẻ ngoài cuộc. Yêu Linh. Không biết mình là "lỗ thủng" của hợp ước: mỗi lần lau nước mắt cho Linh, anh đã lấy đi một phần sức mạnh chuyển sinh của cô.
* **Ông Trúc:** trầm ổn, từ bi bề ngoài, mệt mỏi cực độ bên trong. Lập hợp ước năm 1927, giết hai thế hệ thành viên để giữ bí mật. Biết An là lỗ thủng từ tuần thứ hai mà để yên, vì muốn được chết hợp lệ.
* **Linh:** nhẹ nhàng, nói ít, quen hy sinh bản thân. Kiếp 6 (1968) từng đâm ông Trúc theo lệnh hợp ước; một mảnh linh hồn kiếp đó kẹt trong gương và đang chiếm lấy cô.
* **Khôi:** cynic, trung thành với ông Trúc nhưng muốn sự bất tử để giữ Linh ở mọi kiếp. Cố tình quệt vỡ góc vòng tròn, không biết Yến đang ở trong gương.
* **Yến:** người phát hiện "người phụ nữ" trong giấc mơ của Linh; lên kế hoạch cùng Khôi kéo nó ra. Linh hồn kẹt giữa hai thế giới, cơ thể như đã chết.


---

### S02_2 · PHẦN 2 · Dao bạc đâu? · PHÒNG KHÁCH · 38s

**S02_2_A** (6s) — Qua vai ông Trúc (nhòe tiền cảnh): An vừa đứng thẳng dậy, nhìn thẳng ông, hỏi; tay trái rụt vào tay áo hoodie. Ông Trúc dựa tường phải, im lặng, hai bàn tay run xoa vào nhau; giá dao trống mờ phía sau.

**AN:** "Dao bạc đâu?"

**S02_2_B** (9s) — Linh quỳ cạnh Yến, ngẩng lên, mắt ướt, nói nhỏ; một tay vô thức che đầu gối trái. Cận mũi tất trắng của Linh dính vệt máu đỏ sẫm, đặt sát mép đường máu vòng tròn.

**LINH:** "Em… em không nhớ rõ. Lúc em xuống thì dao đã không còn trên giá."

**S02_2_C** (10s) — Ông Trúc rời tường, bước chậm tới bàn thấp, tay đặt lên ngực, nói khàn rồi quay đầu rất chậm nhìn An. Cổ tay trái An: vết bớt giọt nước nhói ánh tím, tay phải kéo tay áo hoodie phủ lại.

**ÔNG TRÚC:** "Ta cảm thấy sức mạnh đang bị rút. Ai đó đang phá vỡ hợp ước từ bên trong. Hoặc từ người mới nhất."

**S02_2_D** (6s) — Linh quỳ, nhìn lên ông Trúc, mắt đẫm nước nhưng cứng lại, nói nhỏ mà dứt khoát; tay vẫn đặt trên tay Yến. Ông Trúc nhắm mắt nửa giây rồi mở ra, tay đặt lên mép bàn thấp.

**LINH:** "Anh ấy mới đến ba tháng."

**S02_2_E** (7s) — Mặt ông Trúc cận từ dưới, nói bình thản, mắt bạc phản chiếu hai đốm sáng. An đứng sát Linh đang quỳ; Linh liếc nhanh xuống tay áo che cổ tay trái của An rồi quay đi, An nhìn lại cô.

**ÔNG TRÚC:** "Ba tháng là đủ."

*Tiếp tục → `S02_2K`*

### S02_2K · PHẦN 2 · Con dao trên sàn · PHÒNG KHÁCH · 38s

**S02_2K_A** (7s) — Góc phòng cạnh cửa sổ trống không: hơi thở trắng lơ lửng ngang đầu người, không khí méo, nến gần đó nghiêng về phía nó, một dấu chân ẩm hiện trên sàn. An quay đầu sắc về góc phòng, mắt nheo, nhích người chắn trước Linh. Khôi hiện hình từ trong ra ngoài như sương tan, tựa vai vào góc tường, tay ôm bụng trái ướt máu, tay kia cầm Dao Bạc thõng xuống.

**S02_2K_B** (8s) — Khôi nói, giọng cộc đứt hơi, mắt khóa vào An, rồi vung tay ném dao về phía trước. Dao Bạc rơi xuống sàn, xoay nửa vòng, trượt tới sát ngón chân trần của An, lưỡi rung một nhịp.

**KHÔI:** "Tao không giết Yến. Tao cố dừng cô ấy."

**S02_2K_C** (6s) — Linh vẫn quỳ cạnh Yến, ngẩng sang góc Khôi, thì thầm; bàn tay buông khỏi tay Yến rồi nắm lại. Khôi nhìn Linh bằng ánh mắt lạ, nuốt khan, không trả lời, rồi lưng trượt dần xuống tường.

**LINH:** "Dừng chị Yến?"

**S02_2K_D** (8s) — Ông Trúc tiến về phía con dao, tay phải run đưa ra, nói khàn thấp. An bước tới chắn giữa ông Trúc và con dao, bàn chân trần sát lưỡi dao, hàm căng.

**ÔNG TRÚC:** "Đưa dao cho ta. Cậu không biết nó là gì."

**S02_2K_E** (9s) — An nói một từ, giọng thấp khô, mắt không chớp. Bàn chân An tiến sát lưỡi dao: dao rung mạnh dần, sương tách thành sợi, mũi dao xoay về phía cổ chân anh. Đồng hồ cát chỉ còn 1/3, cát đỏ sẫm chảy dày và nhanh hơn.

**AN:** "Chưa."

**[LỰA CHỌN 4]**
* **4A (Tin Khôi, yêu cầu anh kể lại toàn bộ)** → `S03_2A`
* **4B (Giữ khoảng cách, nhặt Dao Bạc và không đưa cho ai)** → `S03_2B`
* **4C (Dùng sức mạnh hấp thụ lên Khôi (chạm máu vết thương) để kiểm chứng)** → `S03_2C`

### S03_2A · PHẦN 3 · Tin Khôi · PHÒNG KHÁCH · 33s

**S03_2A_A** (6s) — An đứng trước Khôi đang ngồi dựa tường, cách một sải, không cúi nhặt dao, ra lệnh. Khôi ngước nhìn An, nuốt khan, nhắm mắt hít vào chuẩn bị kể.

**AN:** "Kể hết. Từ đầu."

**S03_2A_B** (9s) — Khôi kể, giọng cộc đứt đoạn, mắt nhìn xuống sàn. Linh quỳ cạnh Yến, nắm chặt mặt đá dây chuyền, nghe tới người đàn bà thì cúi mặt.

**KHÔI:** "Yến thấy một người đàn bà trong giấc mơ của Linh. Tụi tao định dùng gương kéo cô ta ra."

**S03_2A_C** (10s) — Khôi kể tiếp, giọng hạ thấp, khựng một nhịp như bỏ qua một đoạn; bàn tay đè vết thương, máu rịn qua kẽ ngón. Ông Trúc đứng cạnh bàn thấp nghe, bình thản lạ lùng, tay đã ngừng run, khẽ gật như nghe chuyện quen.

**KHÔI:** "Tao tàng hình, cầm dao chờ. Cô ta bước ra, cầm lấy dao như dao của cô ta. Rồi đâm tao."

**S03_2A_D** (8s) — Gót chân trần của Khôi bám máu khô nâu đỏ, bàn chân co lại như muốn rút đi. Cắt khớp sang nửa dấu chân trần ở góc vòng tròn vỡ: cùng hình, cùng cỡ. An đứng im nhìn Khôi, mặt không lộ gì; Khôi gục đầu vào tường; Dao Bạc nằm trên sàn cách chân An một bước.

**AN (VO):** "Kể trơn tru đến cả tiếng thở. Trừ đúng một đoạn."

*Tiếp tục → `S03_2`*

### S03_2B · PHẦN 3 · Nhặt dao · PHÒNG KHÁCH · 34s

**S03_2B_A** (8s) — POV: tay phải An nắm chuôi xương Dao Bạc trên sàn, sương lạnh bò lên ngón tay. An đứng thẳng lên với dao trong tay, mắt mở lớn vì lạnh, hơi thở trắng dày.

**S03_2B_B** (5s) — Qua vai An: mũi dao xoay về phía Linh đang quỳ, dao rung nhẹ, Linh đứng yên nhìn mũi dao.

**AN (VO):** "Nó rung. Nhưng chưa đủ để buộc tội ai."

**S03_2B_C** (6s) — Linh nhìn thẳng lưỡi dao, không né, rồi nhìn lên người cầm, gọi rất khẽ. An thu dao về, mũi dao lướt ngang cổ tay trái hở: dao rung dữ dội, vết bớt phát sáng tím.

**LINH:** "Anh An."

**S03_2B_D** (7s) — An giật dao ra xa cổ tay, nhắm mắt một nhịp, miệng khép chặt. Khôi ngồi dựa tường, mắt dán vào con dao trong tay An, ánh mắt thèm khát cố che.

**AN (VO):** "Thứ này biết điều tôi chưa dám tự hỏi."

**S03_2B_E** (8s) — Ông Trúc đứng cạnh bàn thấp, mắt bạc nheo lại, khóe miệng giật như một nụ cười mệt mỏi không thành, nói chậm. Qua vai An: An cầm dao thõng thấp bên hông, nhìn thẳng ông Trúc; ông im lặng.

**ÔNG TRÚC:** "Cậu cầm nó vững hơn ta tưởng."

*Tiếp tục → `S03_2`*

### S03_2C · PHẦN 3 · Hấp thụ Khôi · PHÒNG KHÁCH · 31s

**S03_2C_A** (6s) — An bước qua con dao, ngồi xổm trước Khôi, bảo anh bỏ tay khỏi vết thương; Khôi yếu, buông tay. POV: đầu ngón tay phải An chạm vệt máu ướt ở mép vết thương trên áo Khôi.

**AN:** "Bỏ tay ra. Kiểm chứng."

**S03_2C_B** (7s) — Vết bớt sáng tím, gân tím lan quanh cổ tay; bàn tay An mờ dần từ đầu ngón như sương tan. Ánh tím hắt lên cằm An, mắt trợn lên, đồng tử giãn, hơi thở dừng.

**S03_2C_C** (8s) — Ký ức Khôi, tông đồng sepia, không tiếng mưa: bàn chân trần của anh quệt qua góc vòng tròn máu còn ướt, đường máu đứt. Ký ức tiếp: Yến quay phắt lại, nửa người bị hút vào mặt gương đồng gợn như nước, một vết nứt chạy chéo mặt gương.

**KHÔI (VO):** "Để ông ấy yếu thêm chút nữa."

**S03_2C_D** (10s) — An bật ra khỏi ký ức: mắt mở bừng, da xám, máu mũi chảy từ lỗ mũi trái. Khôi nhìn thẳng An từ cự ly gần, không né, hàm siết, vừa thách vừa nhận. An đứng dậy, lảo đảo nửa nhịp, mu bàn tay phải quệt máu mũi; Dao Bạc nằm cách chân một bước.

**AN (VO):** "Hóa ra anh ta không giết Yến. Anh ta chỉ làm cô ấy kẹt."

*Tiếp tục → `S03_2`*

### S03_2 · PHẦN 3 · Kẻ hấp thụ đã khoét lỗ · PHÒNG KHÁCH → PHÒNG LINH · 39s

**S03_2_D** (8s) — Ông Trúc đứng cạnh bàn thấp, ngắt hẳn cuộc cãi, nói khàn và mệt, tay đặt lên bìa sách đen. POV: bàn tay phải An siết chặt chuôi xương Dao Bạc, sương bò lên khớp ngón, lưỡi rung khẽ.

**ÔNG TRÚC:** "Đêm nay nó là của cậu. Cậu là người duy nhất chưa từng dùng nó."

**S03_2_E** (7s) — Ông Trúc đưa tay mời trên bìa sách; Linh rời Yến, bước tới đứng cạnh ông, còn ngoái nhìn lại. Từ trên xuống: ba bàn tay đặt lên trang sách (tay già đồi mồi, tay mảnh của Linh, tay trái An có bớt sáng tím), trang lật vun vút rồi dừng ở trang cuối.

**ÔNG TRÚC:** "Lại đây, cả hai đứa. Đặt tay lên sách."

**S03_2_F** (8s) — Trang cuối: chữ máu khô mờ hiện từng dòng, một dòng ở giữa sáng đỏ hồng; ngón trỏ run của ông Trúc đặt cạnh. Một dòng máu tươi chảy ra từ giấy, tự viết thành chữ; cổ tay trái An ở góc dưới sáng tím.

**S03_2_G** (7s) — Linh ngước từ trang sách lên nhìn An, mắt mở lớn, nước mắt dâng, tay chạm mặt dây chuyền. Chớp ký ức trong phòng Linh: ngón tay An lau nước mắt trên má cô sau ác mộng, vết bớt cổ tay sáng tím rất nhẹ.

**LINH:** "Những đêm anh lau nước mắt cho em…"

**S03_2_H** (9s) — Cận gáy Linh từ phía sau: bớt lưỡi liềm tối lại thành tím đen, gân sẫm mảnh nổi hai bên cổ, vai co lại. Gương đồng nứt trên sàn mép vòng tròn: phản chiếu của Linh là một bóng đen tóc dài ướt, nghiêng lệch nhịp so với Linh thật. An đứng cầm dao thõng, nhìn xuống gương rồi lên Linh, mắt co lại, miệng khép.

**AN (VO):** "Hóa ra tử tế cũng có thể là một cách ăn cắp."

*Tiếp tục → `S03_2X`*

### S03_2X · PHẦN 3 · Vì ông muốn chết · PHÒNG KHÁCH · 39s

**S03_2X_D** (8s) — Ông Trúc rút tay khỏi sách, nhìn thẳng An, thú nhận bằng giọng khàn, không biểu cảm. An nghe, đốt ngón tay cầm dao siết đến trắng ra, dao ngân rung theo.

**ÔNG TRÚC:** "Ta biết từ tuần thứ hai. Ta để yên."

**S03_2X_E** (6s) — An hỏi ngắn, giọng thấp và khô. Ông Trúc im lặng, ánh mắt trượt về gầm cầu thang tối, nơi một tấm ván sàn hơi lệch.

**AN:** "Tại sao?"

**S03_2X_F** (7s) — Khôi dựa tường, đầu tựa vôi, nói giọng phẳng và cộc, không nhìn ai. Ông Trúc mỉm cười mệt mỏi; trong chính nụ cười, gương mặt già đi thêm một nấc: má hóp, tóc thưa, mắt bạc đục.

**KHÔI:** "Vì ông muốn chết."

**S03_2X_G** (8s) — Cận mặt Yến nằm ngửa: đôi môi cong như cười khẽ mấp máy không thành tiếng rồi khép lại. Góc thấp từ phía đầu Yến: An và Linh cùng cúi nhìn xuống; An cầm dao hạ thấp, Linh bịt miệng, nước mắt trào.

**S03_2X_H** (10s) — Đồng hồ cát chỉ còn 1/6, sợi cát mảnh chảy nhanh. Dao Bạc dựng đứng trong tay An, mũi dao tự xoay chậm hướng về ngực trái anh, rung rất khẽ. An đứng yên cầm dao, nhìn xuống lưỡi, hơi thở trắng đều; khung giữ cho lựa chọn.

**[LỰA CHỌN 5]**
* **5A (Hỏi thẳng: "Ông muốn chết, phải không?")** → `S04_2A`
* **5B (Trao dao cho Khôi, người trung thành nhất với ông)** → `END_2B`
* **5C (Quay mũi dao về phía tim mình)** → `END_2C`

### S04_2A · PHẦN 4 · Phản bội từ trụ cột · PHÒNG KHÁCH → PHÒNG KHÁCH NĂM 1968 · 39s

**S04_2A_A** (6s) — An đứng ở mép vòng tròn, dao hạ bên hông, nhìn thẳng ông Trúc và hỏi. Ông Trúc dựa tường phải cạnh bàn thờ nhỏ, hai tay gân guốc ngừng xoa, khóe môi nhếch mệt mỏi.

**AN:** "Ông muốn chết, phải không?"

**S04_2A_B** (10s) — Ông Trúc thú nhận từng điều, giọng khàn. Góc vòng tròn vỡ với nửa dấu chân trần, máy ngước lên mép gương nứt nằm sát đó.

**ÔNG TRÚC:** "Ta để cậu vào nhà dù biết cậu là kẻ hấp thụ. Ta để giá dao không khóa. Ta để vòng tròn vỡ."

**S04_2A_C** (8s) — Ông Trúc ép bàn tay đồi mồi lên ngực áo nơi vết sẹo, nhìn xuống. Hồi tưởng 1968, phim cũ có hạt: Linh kiếp sáu đâm Dao Bạc vào ngực ông Trúc; ông không giãy, chỉ nhìn xuống cô.

**ÔNG TRÚC (VO):** "Năm sáu mươi tám, con bé đâm ta. Lệch đúng một đốt ngón tay. Ta rút cạn cả thế hệ của nó để sống."

**S04_2A_D** (6s) — An hỏi thẳng, vết bớt cổ tay trái nhói tím một nhịp. Ông Trúc rời tường, dép gỗ bước qua nét máu vòng tròn vào giữa.

**AN:** "Còn tôi? Tôi chỉ là cái cớ của ông?"

**S04_2A_E** (9s) — Ông Trúc quỳ trong vòng tròn, cổ áo mở lộ vết sẹo dọc cạnh tim, ngước nhìn An, nói khàn. POV: hai tay An nắm chuôi xương, mũi dao hướng xuống vết sẹo, lưỡi rung, bớt sáng tím.

**ÔNG TRÚC:** "Cậu là người đến đúng lúc. Lần này, đừng lệch."

**[LỰA CHỌN 8]**
* **8A (Giúp ông chết)** → `END_2A1`
* **8B (Buộc ông tiếp tục sống)** → `END_2A2`

### S01_B · (thuộc PHẦN 1) · Cửa không mở và giọt nước mắt
Điểm vào từ Lựa chọn 1 ở cuối Phần 1. Xem **PHẦN 1**.

---

### HỆ THỐNG KẾT CỤC PHẦN 2
* **`END_2A1` · BITTERSWEET · KẾT 2A-1: GIÚP ÔNG CHẾT** *(8A)*: Ông Trúc: "Đừng ai chạm vào máu ta." Bàn tay lớn của ông phủ lên tay An trên chuôi dao và đẩy vào: lần này không lệch. Một giọt máu bắn lên cổ tay trái An. Máu ông chảy theo kẽ sàn vào nét vòng tròn, nét máu bừng đỏ rồi tắt như than nguội; bóng đen trong gương nứt giãy rồi tan thành khói mực; viền đỏ phong ấn trên cửa sổ tắt. Ông Trúc tựa vào vai An: "Nhẹ quá…" rồi thở ra lần cuối. Yến hít một hơi dài và ngồi dậy. Vết bớt trên cổ tay An chuyển màu bạc, nhịp tim anh chậm lại một cách lạ lùng. Rạng sáng, cửa chính mở; An ngồi ở một trong năm chiếc ghế, ba người kia đứng lặng ở cửa, đồng hồ cát dừng chảy. Chữ trên màn hình (hậu kỳ, VI): ÔNG ĐƯỢC NGHỈ. CÒN BẠN THÌ CÓ LẼ KHÔNG BAO GIỜ. (EN): HE GETS TO REST. YOU MAYBE NEVER WILL. *Chơi lại: ⏪ Về lúc ông Trúc chịu nói thật → `S04_2A` · Chơi lại từ đầu → `S01`.*
* **`END_2A2` · HOLLOW · KẾT 2A-2: BUỘC ÔNG TIẾP TỤC SỐNG** *(8B)*: An lùi lại: "Ông đã chọn thay mọi người đủ lâu rồi." Anh ném Dao Bạc, dao cắm nghiêng vào sàn cạnh góc vòng tròn vỡ; anh cứa lòng bàn tay trái vào mép lưỡi và nhỏ máu khép góc vỡ. Linh: "Em làm được." và cứa tay theo; Khôi lết tới, cắn răng làm theo. Máu ba người nối vòng tròn khép kín, nến bừng sáng, đồng hồ cát dừng giữa dòng, Yến tỉnh dậy. Ông Trúc vẫn sống, già đi thêm, ngồi bất động trên ghế: "Cậu vừa kết án ta thêm ba trăm năm." Rạng sáng, ông ngồi một mình dưới gốc phượng trước sân trong mưa bụi, mắt trống rỗng. Chữ trên màn hình (hậu kỳ, VI): BẠN CỨU MỘT NGƯỜI KHÔNG MUỐN ĐƯỢC CỨU. (EN): YOU SAVED SOMEONE WHO DID NOT WANT TO BE SAVED. *Chơi lại: ⏪ Về lúc ông Trúc chịu nói thật → `S04_2A` · Chơi lại từ đầu → `S01`.*
* **`END_2B` · DARK · KẾT 2B: KHÔI LÀ KẺ PHẢN BỘI** *(5B)*: An trao dao: "Anh là người ông ấy tin nhất. Cầm lấy." Dao ngừng rung ngay khi rời tay An. Khôi nắm dao, tàng hình: chỉ còn hơi thở trắng và con dao lơ lửng. Giọng không thân hình thú nhận: "Tao phá vòng tròn. Ba trăm năm của ông, đưa tao. Tao sẽ giữ Linh ở mọi kiếp." Dấu chân trần ướt máu hiện lần lượt băng qua vòng tròn, dao dừng cách ngực ông Trúc một gang tay; ông không lùi. An quệt giọt máu Khôi vừa rơi từ khoảng không, hấp thụ tàng hình, và hai người vật nhau trong vô hình: hai luồng hơi thở xoắn vào nhau, dấu chân to và hẹp chồng chéo, nến đổ, sáp bắn, không khí méo. Linh lao vào giữa, mắt vàng nhạt, chộp cán dao lơ lửng và đâm vào khoảng không dưới hơi thở bằng đúng động tác của kiếp sáu: Khôi hiện hình, dao cắm dưới xương ức. Anh gục dựa bức tường bên phải, bên ngoài vòng tròn: "Kiếp nào… em cũng cầm dao." Anh chết ngoài vòng tròn nên phong ấn trên cửa chính vẫn đỏ. Chữ trên màn hình (hậu kỳ, VI): KẺ PHẢN BỘI ĐÃ CHẾT. CÁNH CỬA THÌ CHƯA MỞ. (EN): THE TRAITOR IS DEAD. THE DOOR IS STILL NOT OPEN. *Chơi lại: ⏪ Về phòng khách, lúc cát còn 1/6 → `S03_2X` · Chơi lại từ đầu → `S01`.*
* **`END_2C` · DEAD · KẾT 2C: KHÔNG AI TRONG SẠCH** *(5C)*: An bước vào vòng tròn, quỳ cạnh Yến, quay mũi dao về ngực trái (dao rung mạnh nhất gần cổ tay trái anh): "Nói thật đi. Từng người một. Tôi đang nghe." Khôi: "Tao phá vòng tròn." Linh: "Em biết nó ở trong em từ tuần trước. Em im lặng." An: "Vậy để lỗ thủng tự lấp." Anh đâm. Máu đổ trọn trong vòng tròn, phong ấn vỡ, những gì anh đã hút trả về: bóng đen bị kéo ngược vào vết nứt rồi gương đồng vỡ thành mảnh. Linh ôm An; anh thều thào: "Lần này… đừng nhớ anh." Rạng sáng, cửa mở; An nằm trong vòng tròn, dao cạnh tay; Yến tỉnh dậy, nhìn xác An. Chữ trên màn hình (hậu kỳ, VI): KHÔNG AI TRONG SẠCH. CHỈ MỘT NGƯỜI TRẢ GIÁ. (EN): NO ONE IS CLEAN. ONLY ONE PAYS THE PRICE. *Chơi lại: ⏪ Về phòng khách, lúc cát còn 1/6 → `S03_2X` · Chơi lại từ đầu → `S01`.*

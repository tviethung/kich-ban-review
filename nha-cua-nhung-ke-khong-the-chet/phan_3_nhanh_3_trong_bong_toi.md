# NHÀ CỦA NHỮNG KẺ KHÔNG THỂ CHẾT — PHẦN 3 · NHÁNH 3 "TRONG BÓNG TỐI" ★

> Bản kịch bản game `GM45` (`kich-ban-game/45_nha_cua_nhung_ke_khong_the_chet`), sinh tự động từ `scenes.json`. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại. Tổng thời lượng phần: 375s.

**Hook:** GM45-HK01 chỉ chạy trước Phần 1; Phần 3 nối từ C1/1C, không lặp lại hook và không pending của hook.

**Thể loại:** Fantasy đô thị – Thriller siêu nhiên – Drama tâm lý · live-action 9:16 · Sài Gòn

**Cơ chế:** kịch bản game GM45 (free mode, 1 cờ `tang_hinh` = TÀNG HÌNH: đặt ở 6B, đọc ở 7B) · mỗi node 28–40s, kết 29–30s

---

### Sơ đồ phân nhánh PHẦN 3
```mermaid
flowchart TD
    P1IN["S01_B · Từ PHẦN 1 – lựa chọn: Bỏ qua thi thể, chạy đi tìm Khôi"]
    P1IN --> S023
    S023["S02_3 · Phần 2 · Trong bóng tối"]
    S023 --> S023K
    S023K["S02_3K · Phần 2 · Dao kề cổ"]
    S023K --> C6{"LỰA CHỌN 6: Khôi bị thương trong phòng tối"}
    C6 -->|"6A · Tin Khôi, băng bó cho anh rồi cùng xuống đối chất"| S033A
    C6 -->|"6B · Hấp thụ sức tàng hình của Khôi, một mình đi điều tra"| S033B
    C6 -->|"6C · Đánh gục Khôi, lấy Dao Bạc"| S033C
    S033A["S03_3A · Phần 3 · Băng bó cho Khôi"]
    S033A --> S033
    S033B["S03_3B · Phần 3 · Mượn sức tàng hình"]
    S033B --> S033
    S033C["S03_3C · Phần 3 · Đánh gục Khôi"]
    S033C --> S033
    S033["S03_3 · Phần 3 · Kiếp thứ sáu"]
    S033 --> S033X
    S033X["S03_3X · Phần 3 · Bóng đen bước ra"]
    S033X --> C7{"LỰA CHỌN 7: Bóng đen bước ra khỏi gương"}
    C7 -->|"7A · Cùng Khôi làm nghi lễ đảo ngược"| END3A
    C7 -->|"7B · Tàng hình xuống hầm dưới gầm cầu thang (có cờ)"| END3B
    C7 -->|"7B · Tàng hình xuống hầm dưới gầm cầu thang (chưa có cờ)"| S043BMAU
    C7 -->|"7C · Cầm Dao Bạc, buộc tất cả phải chọn"| END3C
    C7 -->|"7D · Kéo 'phiên bản cũ' vào chính mình"| END3D
    S043BMAU["S04_3B_MAU · Phần 4 · Mượn một chút của Khôi"]
    S043BMAU --> END3B
    END3A(["TRUE ENDING · Liên minh tàng hình"])
    END3B(["BITTERSWEET ENDING · Một mình trong bóng tối"])
    END3C(["DARK ENDING · Kẻ thống trị mới"])
    END3D(["BITTERSWEET ENDING · Hy sinh vì tình"])
```

### Tuyến nhân vật
* **Lê Hoàng An:** trầm lặng, đa nghi, hay tự trách; mới vào nhà 3 tháng nên vẫn thấy mình là kẻ ngoài cuộc. Yêu Linh. Không biết mình là "lỗ thủng" của hợp ước: mỗi lần lau nước mắt cho Linh, anh đã lấy đi một phần sức mạnh chuyển sinh của cô.
* **Ông Trúc:** trầm ổn, từ bi bề ngoài, mệt mỏi cực độ bên trong. Lập hợp ước năm 1927, giết hai thế hệ thành viên để giữ bí mật. Biết An là lỗ thủng từ tuần thứ hai mà để yên, vì muốn được chết hợp lệ.
* **Linh:** nhẹ nhàng, nói ít, quen hy sinh bản thân. Kiếp 6 (1968) từng đâm ông Trúc theo lệnh hợp ước; một mảnh linh hồn kiếp đó kẹt trong gương và đang chiếm lấy cô.
* **Khôi:** cynic, trung thành với ông Trúc nhưng muốn sự bất tử để giữ Linh ở mọi kiếp. Cố tình quệt vỡ góc vòng tròn, không biết Yến đang ở trong gương.
* **Yến:** người phát hiện "người phụ nữ" trong giấc mơ của Linh; lên kế hoạch cùng Khôi kéo nó ra. Linh hồn kẹt giữa hai thế giới, cơ thể như đã chết.


---

### S02_3 · PHẦN 2 · Trong bóng tối · PHÒNG KHÁCH → CẦU THANG & HÀNH LANG → PHÒNG KHÔI · 35s

**S02_3_A** (7s) — An rút tay khỏi vai Linh, chống tay đứng dậy bên vòng tròn máu, quay về phía cầu thang, không nhìn lại Yến. An lao qua gầm cầu thang; một tấm ván sàn nhô cao nửa ngón tay, khe tối đen (gieo cho hầm).

**AN (VO):** "Yến có Linh ngồi cạnh. Khôi thì không có ai."

**S02_3_B** (5s) — Ông Trúc vịn trụ lan can ở chân cầu thang, tay kia run, gọi với theo mà không bước theo. Mắt bạc ông liếc xuống gầm cầu thang một nhịp rồi ngẩng lên.

**ÔNG TRÚC (KHÀN, GỌI VỚI):** "An!"

**S02_3_C** (6s) — An đứng ở đầu hành lang tầng hai bốn cửa phòng, gọi tên Khôi; cuối hành lang cửa sổ đỏ phong ấn, mưa quất kính. Chuỗi dấu chân trần bằng máu cỡ chân nam nhạt dần như mực cạn, mất hẳn cách cửa phòng Khôi hai bước.

**AN (GIỌNG NÉN):** "Khôi! Khôi... anh ở đó không?"

**S02_3_D** (8s) — An đẩy cửa, đứng ở ngưỡng phòng Khôi gần như trống: nệm có vệt máu, gương đứng cao dựa tường góc xa. Trên mặt gương đứng, một vệt hơi thở mờ ngang đầu người nở ra rồi co lại, không ai đứng trước gương.

**AN (VO):** "Hơi thở không tự đứng một mình."

**S02_3_E** (9s) — POV: hai ngón tay phải An chạm vệt máu se trên nệm, kéo thành sợi mảnh; vết bớt cổ tay trái nhói sáng tím một nhịp. An nhìn cổ tay trái sáng tím mờ hắt lên cằm, hai ngón tay dính máu, rồi kéo tay áo hoodie xuống che. Trong gương đứng: An quỳ quay lưng; sau lưng không ai, nhưng không khí méo và một làn hơi trắng hiện ngay gáy anh. An khựng lại, không quay đầu.

*Tiếp tục → `S02_3K`*

### S02_3K · PHẦN 2 · Dao kề cổ · PHÒNG KHÔI → CẦU THANG & HÀNH LANG → PHÒNG KHÁCH · 38s

**S02_3K_A** (9s) — Khôi hiện hình từ trong ra ngay sau lưng An, tay trái bịt miệng An, tay phải kề Dao Bạc vào cổ, lưỡi dao đọng sương rung nhẹ; Khôi thì thầm. Cận lưỡi Dao Bạc rung, đọng sương kề cổ An; mắt An mở lớn rồi dịu lại, anh gật rất nhỏ.

**KHÔI (THÌ THẦM, CỘC):** "Đừng hét. Yến chưa chết hẳn. Cô ấy đang ở trong giấc mơ của ai đó... và người đó đang cố kéo cô ấy đi vĩnh viễn."

**S02_3K_B** (5s) — An quay lại, xoa cổ, quỳ một gối giữ khoảng cách một sải tay, hỏi thẳng. Khôi ngồi phịch dựa tường, tay trái ép vết thương bụng, máu ứa qua kẽ ngón, dao trên đầu gối.

**AN:** "Ai đâm anh?"

**S02_3K_C** (9s) — Khôi nhìn xuống sàn, nuốt khan, nói cộc; ánh mắt chớp sang gương đứng rồi quay lại. Gân xanh nhạt phát sáng chạy từ cổ tay lên bắp tay Khôi, nhịp theo mạch; ngón tay run quanh chuôi xương dao.

**KHÔI:** "Một người đàn bà. Mặc áo dài. Mặt... giống Linh. Đủ để tao khựng lại. Chỉ một nhịp."

**S02_3K_D** (8s) — An quỳ một gối bên trái, Khôi ngồi dựa tường bên phải; Khôi hạ giọng nói điều chưa từng nói với ai, An cứng người. Chớp ký ức 2 giây tông lạnh khử màu: tấm ván lệch dưới gầm cầu thang.

**KHÔI (HẠ GIỌNG):** "Mỗi Đêm Cân Bằng, ông Trúc xuống gầm cầu thang. Tao chưa dám theo."

**S02_3K_E** (7s) — Cả hai quay đầu về phía cửa khi giọng hát ru vọng qua sàn; Khôi cứng người, An đứng dậy nửa chừng. Cát đỏ sẫm chảy nhanh, bầu trên chỉ còn khoảng một phần ba. An nhìn thẳng máy: băng bó Khôi, chạm máu mượn sức mạnh, hay đoạt dao. Giọng hát chìm xuống rồi tắt.

Linh (VO, vọng từ dưới nhà, giọng trầm già không phải của cô): "À ơi... ví dầu cầu ván đóng đinh... cầu tre lắt lẻo gập ghềnh khó đi..."

**[LỰA CHỌN 6]**
* **6A (Tin Khôi, băng bó cho anh rồi cùng xuống đối chất)** → `S03_3A`
* **6B (Hấp thụ sức tàng hình của Khôi, một mình đi điều tra)** → `S03_3B`
* **6C (Đánh gục Khôi, lấy Dao Bạc)** → `S03_3C`

### S03_3A · PHẦN 3 · Băng bó cho Khôi · PHÒNG KHÔI → CẦU THANG & HÀNH LANG → PHÒNG KHÁCH · 28s

**S03_3A_A** (8s) — An ép miếng gạc gấp từ vỏ gối vào bụng đang chảy máu của Khôi; Khôi tự giữ nó bằng tay trái, nhăn mặt rồi nhếch mép cay chua nói. Tay An ép miếng gạc trắng lên vết loang trên áo Khôi, tay trái Khôi đè lên giữ chặt; gót chân trần của Khôi ở mép khung còn máu khô nâu.

**KHÔI:** "Mày ngốc thật."

**S03_3A_B** (9s) — Mắt An rơi xuống gót chân Khôi một nhịp rồi ngẩng lên, nói chậm, vừa thật vừa thăm dò. Khôi đứng dậy, giắt Dao Bạc vào cạp quần sau lưng rồi mờ dần từ chân và đầu ngón tay, cuối cùng chỉ còn hơi thở trắng.

**AN:** "Ba tháng nay, anh là người duy nhất chưa nói dối tôi."

**S03_3A_C** (11s) — An đi dọc hành lang không quay lại; sau vai phải anh một làn hơi thở trắng bay theo, dấu chân ẩm hiện dần. An bước xuống từng bậc; hơi thở trắng đi sau anh một bậc; phía dưới là quầng nến cam phòng khách. An bước qua ngưỡng phòng khách rồi dừng; làn hơi thở trắng đứng lại ở chân cầu thang trong bóng tối.

**KHÔI (THÌ THẦM TỪ KHOẢNG KHÔNG):** "Đi đi. Tao ở ngay sau lưng mày. Tao chỉ tàng hình được hai mươi ba phút. Đừng quay lại nhìn."

*Tiếp tục → `S03_3`*

### S03_3B · PHẦN 3 · Mượn sức tàng hình · PHÒNG KHÔI → PHÒNG LINH → CẦU THANG & HÀNH LANG · 29s

**S03_3B_A** (8s) — Ngón tay An chạm máu mép vết thương; tay trái Khôi chộp cổ tay An, yếu và run, rồi buông, nói cộc. POV: bàn tay An trong suốt dần từ đầu ngón, thấy vân sàn gỗ và gân tím xuyên qua lòng bàn tay.

**KHÔI (YẾU, CỘC):** "Mày điên rồi... Bảy phút. Mười hai là cùng. Đừng phí."

**S03_3B_B** (9s) — Cửa phòng Linh tự mở như có gió; dấu chân ẩm hiện trên sàn; hàng chục gương nhỏ không phản chiếu ai; chỗ trống hình gương đồng trên tường. Cuốn nhật ký mở ở trang năm 1968; một đầu ngón tay vô hình lướt qua dòng chữ mờ, góc trang lật lên.

**LINH (VO, ĐỌC NHẬT KÝ):** "Tôi đã đâm ông ấy. Ông ấy không chết. Những người khác thì chết."

**S03_3B_C** (12s) — Ông Trúc quỳ một gối dưới gầm cầu thang nhấc tấm ván lệch; hơi lạnh trắng bốc lên; ở bậc cuối không khí méo như có người đứng nhìn. Ông Trúc nhìn xuống khe tối rất lâu, mắt bạc nhòa nước, rồi đặt ván lại, vẫn lệch nửa ngón tay. Ở chân cầu thang, thân hình An hiện dần như sương tan; máu mũi chảy xuống môi, anh quệt bằng tay áo hoodie, vết bớt cổ tay trái còn nhịp tím mờ, nhìn vào phòng khách.

**AN (VO):** "Một tấm ván lệch. Tôi đã bước qua nó ba tháng."

*Tiếp tục → `S03_3`*

### S03_3C · PHẦN 3 · Đánh gục Khôi · PHÒNG KHÔI → CẦU THANG & HÀNH LANG → PHÒNG KHÁCH · 28s

**S03_3C_A** (10s) — An nhìn bàn tay phải Khôi nắm dao trên đầu gối, ánh mắt từ nghi ngờ chuyển sang quyết định lạnh; Khôi không biết gì. Bàn tay phải An chộp cổ tay phải Khôi đang cầm dao, ngón siết trắng; dao rung, lớp sương nứt. An vặn cổ tay, dùng cả người xô Khôi vào gương đứng; kính nứt mạng nhện lan từ điểm va.

**AN (VO):** "Ba tháng chưa từng đánh ai. Đêm nay trả một lần."

**S03_3C_B** (8s) — Khôi gục vào mặt gương nứt, thái dương xước, nhìn An lần cuối, thều thào rồi mí mắt sụp xuống. Ngón tay An gỡ từng ngón tay Khôi buông lỏng khỏi chuôi xương rồi cầm lấy; sương bám lên ngón tay, lưỡi dao rung khi gần vết bớt.

**KHÔI (THỀU THÀO):** "Mày không biết... mày đang làm gì..."

**S03_3C_C** (10s) — An đứng thẳng, dao buông thấp tay phải, nhìn Khôi bất tỉnh ở chân gương nứt; ngực Khôi vẫn phập phồng. An xuống cầu thang một mình, tay trái vịn lan can, dao tay phải giữ xa thân người, sương nhỏ giọt từ lưỡi. An bước qua ngưỡng phòng khách rồi dừng, dao buông thấp, bóng đổ dài vào trong; chân cầu thang sau lưng tối, Khôi chưa xuống.

*Tiếp tục → `S03_3`*

### S03_3 · PHẦN 3 · Kiếp thứ sáu · PHÒNG KHÁCH · 37s

**S03_3_A** (8s) — Phòng khách nhìn từ chân cầu thang: Linh đứng giữa vòng tròn bên đầu Yến nằm bất động, ôm gương nứt vào ngực, ngân nga bằng giọng già hơn. Trong mặt gương đồng nứt, bóng đen đứng đúng chỗ Linh nhưng cử động lệch một nhịp: Linh khép môi thì bóng mới hé miệng, Linh nghiêng đầu thì bóng nghiêng sau.

**LINH (NGÂN NGA, GIỌNG KHÔNG PHẢI CỦA CÔ):** "À ơi... ví dầu cầu ván đóng đinh... cầu tre lắt lẻo gập ghềnh khó đi..."

**S03_3_B** (7s) — Linh quay đầu chậm về phía An, chậm hơn lời nói một nhịp; giọng thật chồng giọng già; một giọt nước mắt lăn. An dừng ở rìa vòng tròn, không bước vào.

**LINH (HAI GIỌNG CHỒNG LÊN NHAU):** "An... nếu em biến mất, đừng tìm em ở kiếp sau."

**S03_3_C** (6s) — An nheo mắt nhìn Linh, hỏi giọng thấp. Ông Trúc ngồi trên một trong năm ghế, hai tay xoa vào nhau không ngừng, nhìn mà không ngăn.

**AN:** "Em đang nói với tôi, hay với nó?"

**S03_3_D** (9s) — Ông Trúc nói chậm, khàn, mắt không rời Linh. Từ sau lưng Linh: bớt lưỡi liềm ở gáy ánh tím đen, gân mảnh sẫm lan hai bên cổ; cô ngân nga khẽ.

**ÔNG TRÚC (KHÀN):** "Nó là phần không chết của con bé năm sáu mươi tám. Nó bám vào máu ta."

**S03_3_E** (7s) — Ông Trúc nói tiếp, cuối câu nhắm mắt một nhịp. An quay sang ông, ánh mắt cảnh giác: ông nói như đã chọn xong ai chết.

**ÔNG TRÚC (KHÀN):** "Muốn nó chết thì ta cũng phải chết... hoặc con bé."

*Tiếp tục → `S03_3X`*

### S03_3X · PHẦN 3 · Bóng đen bước ra · PHÒNG KHÁCH → CẦU THANG & HÀNH LANG · 39s

**S03_3X_A** (8s) — Ông Trúc quay đầu chậm nhìn về gầm cầu thang tối, giọng thấp. Gầm cầu thang: tấm ván lệch nhô nửa ngón tay, một sợi hơi trắng mảnh lọt qua khe như hơi thở lạnh.

**ÔNG TRÚC (KHÀN):** "Dưới sàn kia là những người từng ngồi trên năm chiếc ghế này."

**S03_3X_B** (9s) — An nhìn theo ánh mắt ông Trúc về gầm cầu thang, mặt trắng bệch. Một giọt nước mắt lăn từ khóe mắt mở của Yến, chảy ngang thái dương vào tóc nâu đỏ; môi vẫn mỉm cười. Ở chân cầu thang một làn hơi thở trắng hiện trước, rồi thân hình Khôi hiện dần như sương tan; anh tựa trụ lan can, tay trái ép bụng, thở dốc.

**AN (VO):** "Ba tháng ngủ trên đầu họ, mà tôi chưa từng cúi xuống."

**S03_3X_C** (6s) — Khôi nhìn về phía gương trong vòng tròn, nói cộc qua hơi thở dốc; tay phải ngoài khung. Mắt Linh chuyển vàng hẳn, đồng tử co nhỏ; tiếng hát ngưng; cô khuỵu xuống, vẫn ôm gương.

**KHÔI (THỞ DỐC, CỘC):** "Là nó. Cái thứ đã đâm tao."

**S03_3X_D** (7s) — Ông Trúc ngồi bất động, mặt già thêm một nấc ngay trước mắt: tóc thưa, má hõm, mắt bạc đục; nói khẽ. Trong gương, bóng đen áp bàn tay lên mặt kính từ bên trong; vết nứt nở rộng, ngón tay như mực loang thò ra bò lên cổ tay Linh.

**ÔNG TRÚC (KHÀN, RẤT KHẼ):** "Nó đang lấy phần của ta."

**S03_3X_E** (9s) — Cát đỏ sẫm tuôn xuống, bầu trên sụt từ 1/3 xuống còn 1/6, khung kính rung khẽ. Linh quỳ giữa vòng tròn ôm gương; bóng đen đã ló nửa thân ra khỏi mặt kính, tay mực đặt lên vai cô. An nhìn thẳng máy, vết bớt cổ tay khẽ nhói tím; hậu cảnh mờ: Linh khuỵu trong vòng tròn, bóng đen trồi khỏi gương.

**AN (VO):** "Bốn lối. Không lối nào dẫn ra khỏi căn nhà này nguyên vẹn."

**[LỰA CHỌN 7]**
* **7A (Cùng Khôi làm nghi lễ đảo ngược)** → `END_3A`
* **7B (Tàng hình xuống hầm dưới gầm cầu thang)** → `END_3B` *(chỉ hiện khi có cờ TÀNG HÌNH)*
* **7B (Tàng hình xuống hầm dưới gầm cầu thang)** → `S04_3B_MAU` *(hiện khi CHƯA có cờ TÀNG HÌNH: xem thêm cảnh `S04_3B_MAU`)*
* **7C (Cầm Dao Bạc, buộc tất cả phải chọn)** → `END_3C`
* **7D (Kéo "phiên bản cũ" vào chính mình)** → `END_3D`

### S04_3B_MAU · PHẦN 4 · Mượn một chút của Khôi · PHÒNG KHÁCH · 22s

**S04_3B_MAU_A** (7s) — An ngồi xổm cạnh Khôi đang dựa chân ghế gần bàn thấp, nói thấp và chắc. Khôi nhìn An một nhịp, rồi tay trái kéo vạt áo thun thấm máu ra; tay phải ngoài khung.

**AN:** "Cho tôi mượn một chút của anh."

**S04_3B_MAU_B** (6s) — Khôi tựa đầu vào ghế, nói cộc, mắt vừa mệt vừa thèm. POV: đầu ngón tay An chạm mép máu ướt đen bóng ở bụng Khôi; vết bớt sáng tím, ánh tím chạy dọc gân.

**KHÔI:** "Lấy đi. Bảy phút. Mười hai là cùng."

**S04_3B_MAU_C** (9s) — Bàn tay An mờ dần từ đầu ngón đến cổ tay như sương tan; qua bàn tay trong suốt thấy sàn gỗ và vệt máu. An nhắm mắt khi sức mạnh chảy vào; ánh tím hắt lên cằm; một giọt máu mũi đầu tiên ứa ra.

*Tiếp tục → `END_3B`*

### S01_B · (thuộc PHẦN 1) · Cửa không mở và giọt nước mắt
Điểm vào từ Lựa chọn 1 ở cuối Phần 1. Xem **PHẦN 1**.

---

### HỆ THỐNG KẾT CỤC PHẦN 3
* **`END_3A` · TRUE · LIÊN MINH TÀNG HÌNH** *(7A)*: KẾT THÚC 3A – LIÊN MINH TÀNG HÌNH. Chuôi Dao Bạc nằm giữa tay An và tay Khôi; Khôi khép tay lên tay An kéo dao về mình: 'Cùng nắm. Tao còn đủ hơi cho một nhát.' (An: 'Lần này đừng hụt.' chỉ còn bằng ánh mắt). Ba bàn tay (An, Khôi, ông Trúc) đặt lên Sách Hợp Ước; ông Trúc đọc ngược điều khoản thu hồi, chữ máu trôi ngược khỏi trang. Khôi tàng hình giữ chặt Linh; An chạm nước mắt Linh một lần cuối, có chủ đích, thấy sợi neo mực nối gáy cô xuống gương. AN (VO): 'Ba tháng tôi lấy trộm. Đêm nay, lần đầu, tôi xin phép.' Dao Bạc trong tay vô hình của Khôi đâm vào vết nứt gương, bóng đen thét rồi tan. Linh tự do, giữ nguyên ký ức các kiếp; Yến hít một hơi dài, tỉnh lại. Vòng tròn cần một cân bằng mới để lấp lỗ thủng là An: ông Trúc cứa lòng bàn tay bằng Dao Bạc, áp lên cổ tay An: 'Một nửa thôi. Nửa kia ta giữ, để còn được mệt.' Rạng sáng, cửa mở; An khẽ cứa ngón tay vào lưỡi dao, vết cứa liền ngay. AN (VO): 'Chín kiếp em đi qua. Tôi ở lại đủ lâu để đón kiếp mười.' Bốn ghế có người, ghế của An trống. Chữ trên màn hình (VI): NGÔI NHÀ MỞ CỬA. NHƯNG BẠN ĐÃ THÀNH MỘT PHẦN CỦA NÓ. (EN): THE HOUSE OPENS ITS DOOR. BUT YOU HAVE BECOME PART OF IT. *Chơi lại: ⏪ Về phòng khách, lúc bóng đen bước ra → `S03_3X` · Chơi lại từ đầu → `S01`.*
* **`END_3B` · BITTERSWEET · MỘT MÌNH TRONG BÓNG TỐI** *(7B, 7B qua S04_3B_MAU)*: KẾT THÚC 3B – MỘT MÌNH TRONG BÓNG TỐI. An và Khôi cùng đặt Dao Bạc xuống bàn thấp cạnh sách; bàn tay An đã mờ như sương. KHÔI: 'Đi đi. Đừng chết dưới đó.' An tàng hình, chiếc đèn dầu tự nhấc khỏi bàn bay về gầm cầu thang (ông Trúc nhìn theo mà không ngăn). Tấm ván lệch được nhấc lên bởi bàn tay không thấy; đèn dầu đi xuống thang gỗ. Dưới hầm: hài cốt các thế hệ trước ngồi dựa tường trong áo 1940 và 1960, lòng bàn tay còn sẹo ký máu; bức tường khắc tên giống trang đầu sách, tên nào cũng bị gạch, còn chừa một khoảng trống. An hiện hình giữa những người chết. AN (VO): 'Nhà của những kẻ không thể chết... vì không ai được phép rời đi.' Anh trở lên, đưa Sách Hợp Ước vào ngọn đèn dầu. ÔNG TRÚC: 'Đốt đi. Ta chưa bao giờ đủ can đảm.' Sách cháy, tên máu quăn lại. Mọi sức mạnh tắt: đá mặt trăng của Linh xỉn và nứt, gân xanh của Khôi biến mất, bớt của An thành vết da thường, bóng đen tan khỏi gương. YẾN (thều thào): 'Mưa tạnh rồi à?' Phong ấn tắt, mưa tạnh, cát dừng. Ông Trúc già hẳn nhưng còn sống. Rạng sáng, năm chiếc ghế trống, tro sách và Dao Bạc xỉn trên bàn. Chữ trên màn hình (VI): TỰ DO. VÀ YẾU ỚT NHƯ MỌI NGƯỜI KHÁC. (EN): FREE. AND AS FRAIL AS EVERYONE ELSE. (Lược bỏ: câu 'Ta thấy lạnh...' của ông Trúc và shot năm người ra hẻm.) *Chơi lại: ⏪ Về phòng khách, lúc bóng đen bước ra → `S03_3X` · Chơi lại từ đầu → `S01`.*
* **`END_3C` · DARK · KẺ THỐNG TRỊ MỚI** *(7C)*: KẾT THÚC 3C – KẺ THỐNG TRỊ MỚI. Bàn tay phải An khép quanh chuôi xương Dao Bạc, siết đến trắng khớp. AN: 'Không ai ra khỏi vòng tròn.' Ông Trúc ngồi yên, xoa tay (lời 'Cho ta xem cậu chọn gì.' chỉ còn bằng hình). An lần lượt hấp thụ khi từng người suy yếu, lần này là đánh cắp vĩnh viễn: máu Khôi (gân xanh tắt, Khôi hiện hình mãi mãi, mất sức mạnh), nước mắt Linh (Linh mất khả năng chuyển sinh, sợi neo đứt, bóng đen tan), máu Yến (linh hồn cô không còn sức quay về, cô chết thật trong vòng tròn). AN (VO): 'Cả nhà này đều đã nói dối tôi. Giờ người cầm dao là tôi.' Máu đổ trọn trong vòng tròn, phong ấn vỡ, cửa mở. Khôi bế Linh ra ngưỡng cửa: 'Rồi mày sẽ sống một mình.' rồi đi vào màn mưa. Bình minh chỉ còn An và ông Trúc. Ông cười buồn, mở cổ áo lộ vết sẹo cạnh tim, tự đẩy dao vào đúng vết sẹo; An đỡ ông, tay chạm máu tim ông đầu tiên, sự bất tử chảy sang anh. ÔNG TRÚC: 'Giờ cậu sẽ hiểu ta.' Hậu truyện: An một mình ngồi ghế của ông Trúc, bốn ghế trống, gương nứt chỉ phản chiếu một người. Chữ trên màn hình (VI): BẠN CÓ TẤT CẢ. TRỪ MỘT NGƯỜI ĐỂ Ở CÙNG. (EN): YOU HAVE EVERYTHING. EXCEPT SOMEONE TO BE WITH. (Lược bỏ: các câu 'Mày điên rồi, An', 'Trả lại đây', 'An... đừng', 'Em không còn nghe thấy họ nữa', 'Cậu làm được điều ta chưa từng dám'.) *Chơi lại: ⏪ Về phòng khách, lúc bóng đen bước ra → `S03_3X` · Chơi lại từ đầu → `S01`.*
* **`END_3D` · BITTERSWEET · HY SINH VÌ TÌNH** *(7D)*: KẾT THÚC 3D – HY SINH VÌ TÌNH ★ (kết của bản tuyến tính). Chuôi Dao Bạc giữa tay An và tay Khôi; An ấn dao xuống sàn ngay mép vòng tròn rồi cả hai buông. KHÔI: 'Mày vào đó là chết đấy.' An bước qua vạch máu (ánh mắt thay cho 'Tôi biết.'), quỳ ôm Linh, áp trán vào trán cô, chạm giọt nước mắt và vệt máu trên môi cô (cô cắn môi khi chống lại bóng đen). Anh hấp thụ tất cả: bóng đen trôi từ gáy Linh vào vết bớt của An, ánh tím chuyển đen, gân đen lan lên cổ. AN (VO): 'Ba tháng tôi lấy của em từng chút. Đêm nay tôi trả lại hết.' Cơ thể anh không chịu nổi; anh gục trong vòng tròn, máu đổ trọn, phong ấn vỡ, Yến tỉnh dậy, bóng đen không còn. Linh ôm anh, mắt vàng, giữ toàn bộ ký ức: 'Em sẽ nhớ anh. Ở mọi kiếp.' Hậu truyện: rạng sáng, Linh ngồi ở bậc thềm dưới cây phượng, mở cuốn nhật ký mới, viết dòng đầu 'Kiếp thứ chín. Người tên An.' (EN trong ảnh: 'Ninth life. A man named An.'). Chữ trên màn hình (VI): BẠN CHẾT MỘT LẦN. CÔ ẤY SẼ NHỚ BẠN MÃI MÃI. (EN): YOU DIE ONCE. SHE WILL REMEMBER YOU FOREVER. (Lược bỏ: 'Tôi biết.', 'An... đi đi.', 'Nhìn anh. Một lần nữa thôi.', 'An... anh làm gì vậy?'; không dùng biến thể An sống mất trí nhớ.) *Chơi lại: ⏪ Về phòng khách, lúc bóng đen bước ra → `S03_3X` · Chơi lại từ đầu → `S01`.*

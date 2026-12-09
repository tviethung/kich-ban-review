# NHÀ CỦA NHỮNG KẺ KHÔNG THỂ CHẾT — PHẦN 1 · NHÁNH 1 "KÝ ỨC CUỐI" (gồm Phần 1 chung "01:17")

> Bản kịch bản game `GM45` (`kich-ban-game/45_nha_cua_nhung_ke_khong_the_chet`), sinh tự động từ `scenes.json`. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại. Tổng thời lượng phần: 397s.

**Thể loại:** Fantasy đô thị – Thriller siêu nhiên – Drama tâm lý · live-action 9:16 · Sài Gòn

**Cơ chế:** kịch bản game GM45 (free mode, 1 cờ `tang_hinh` = TÀNG HÌNH: đặt ở 6B, đọc ở 7B) · mỗi node 28–40s, kết 29–30s

---

### HOOK MỞ PHIM 3 GIÂY (GM45-HK01)

Hook chạy trước `S01` ở lượt chơi mới; không nằm trong graph của Phần 1. Cắt 3.000 ms liên tục từ `S01_E` (9s), dừng frame cuối và hiện 3 lựa chọn; timer 10s, mặc định 1A. Chọn xong chỉ lưu pending; tới C1 cuối `S01_B` mới gọi handler gốc. Không thêm shot/node, không đổi cờ/lịch sử/thời lượng main.

| Timecode | Hình ảnh | Âm thanh |
|---|---|---|
| 00:00–00:01 | Yến nằm ngửa giữa nét máu trên sàn gỗ, trong vòng tròn; mắt mở nhìn trần. | Mưa/room tone source; không nhạc mới. |
| 00:01–00:02 | Giữ khung/điểm nhìn; gương mặt bình yên bất thường; không cắt giữa câu VO. | Giữ nền mưa. |
| 00:02–00:03 | Nụ cười nhẹ, bất động; dừng frame cuối. | Kết thúc sạch; không lời tiết lộ. |

**[LỰA CHỌN 1: Yến nằm giữa vòng tròn. An sẽ làm gì?]**
- **1A** — Kiểm tra mạch, hơi thở của Yến và hấp thụ ký ức cuối của cô → S02_1
- **1B** — Hỏi thẳng: "Ai cầm dao bạc?" → S02_2
- **1C** — Bỏ qua thi thể, chạy đi tìm Khôi → S02_3

---

### Sơ đồ phân nhánh PHẦN 1
```mermaid
flowchart TD
    S01["S01 · Phần 1 · 01:17"]
    S01 --> S01B
    S01B["S01_B · Phần 1 · Cửa không mở và giọt nước mắt"]
    S01B --> C1{"LỰA CHỌN 1: 01:17 – Yến nằm giữa vòng tròn"}
    C1 -->|"1A · Kiểm tra mạch, hơi thở của Yến và hấp thụ ký ức cuối của cô"| S021
    C1 -->|"1B · Hỏi thẳng: 'Ai cầm dao bạc?'"| XS022
    XS022["S02_2 · sang phần khác"]
    C1 -->|"1C · Bỏ qua thi thể, chạy đi tìm Khôi"| XS023
    XS023["S02_3 · sang phần khác"]
    S021["S02_1 · Phần 2 · Ký ức cuối: cô ấy còn thở"]
    S021 --> S021M
    S021M["S02_1M · Phần 2 · Trong gương: người đàn bà bước ra"]
    S021M --> C2{"LỰA CHỌN 2: An vừa thấy ký ức cuối của Yến"}
    C2 -->|"2A · Nói ra toàn bộ, kể cả 'bóng đen thứ sáu'"| S031A
    C2 -->|"2B · Giữ bí mật, chỉ nói Khôi có mặt tại hiện trường"| S031B
    C2 -->|"2C · Nhờ Linh dùng Gương Ký Ức xác minh"| S031C
    S031A["S03_1A · Phần 3 · Kể hết"]
    S031A --> S031
    S031B["S03_1B · Phần 3 · Giữ bí mật"]
    S031B --> S031
    S031C["S03_1C · Phần 3 · Nhờ gương"]
    S031C --> S031
    S031["S03_1 · Phần 3 · Người thứ sáu: lời thú nhận"]
    S031 --> S031X
    S031X["S03_1X · Phần 3 · Giọng Yến trong gương"]
    S031X --> C3{"LỰA CHỌN 3: Cát còn 1/6 – bóng đen đang mặc lấy Linh"}
    C3 -->|"3A · Tin Yến, liên minh với Khôi, tách phiên bản cũ ra khỏi Linh"| END1A
    C3 -->|"3B · Hấp thụ thêm máu của Yến để tự đi vào gương kéo cô ra"| END1B
    C3 -->|"3C · Chìm lại vào ký ức của Yến, tìm xem bàn chân nào đã phá vòng tròn"| END1C
    END1A(["BITTERSWEET ENDING · Sự thật từ người chết"])
    END1B(["BITTERSWEET ENDING · Hấp thụ quá đà"])
    END1C(["DEAD ENDING · Bị ký ức nuốt chửng"])
```

### Tuyến nhân vật
* **Lê Hoàng An:** trầm lặng, đa nghi, hay tự trách; mới vào nhà 3 tháng nên vẫn thấy mình là kẻ ngoài cuộc. Yêu Linh. Không biết mình là "lỗ thủng" của hợp ước: mỗi lần lau nước mắt cho Linh, anh đã lấy đi một phần sức mạnh chuyển sinh của cô.
* **Ông Trúc:** trầm ổn, từ bi bề ngoài, mệt mỏi cực độ bên trong. Lập hợp ước năm 1927, giết hai thế hệ thành viên để giữ bí mật. Biết An là lỗ thủng từ tuần thứ hai mà để yên, vì muốn được chết hợp lệ.
* **Linh:** nhẹ nhàng, nói ít, quen hy sinh bản thân. Kiếp 6 (1968) từng đâm ông Trúc theo lệnh hợp ước; một mảnh linh hồn kiếp đó kẹt trong gương và đang chiếm lấy cô.
* **Khôi:** cynic, trung thành với ông Trúc nhưng muốn sự bất tử để giữ Linh ở mọi kiếp. Cố tình quệt vỡ góc vòng tròn, không biết Yến đang ở trong gương.
* **Yến:** người phát hiện "người phụ nữ" trong giấc mơ của Linh; lên kế hoạch cùng Khôi kéo nó ra. Linh hồn kẹt giữa hai thế giới, cơ thể như đã chết.


---

### S01 · PHẦN 1 · 01:17 · PHÒNG KHÁCH → PHÒNG AN → CẦU THANG & HÀNH LANG · 35s

**S01_A** (5s) — Mở từ màn đen: cận eo đồng hồ cát, cát đỏ sẫm chảy thành sợi dày và nhanh bất thường, hai nửa gần bằng nhau; chữ tiêu đề hiện ở nửa trên khung.

**AN (VO):** "Một giờ mười bảy. Một tiếng hét của phụ nữ, rồi cả nhà im bặt."

**S01_C** (7s) — Phòng An: An bật ngồi dậy trên nệm thấp cạnh thùng carton, hơi thở trắng, mắt mở to nhìn ra cửa. Cận tường ảnh polaroid, nét ở tấm An đứng cạnh Linh, Linh cười rất khẽ, mắt hơi cúi. Bàn chân trần An chạm sàn lim lạnh, ngón chân co lại; anh đứng dậy đi ra cửa.

**AN (VO):** "Ba tháng ở đây, tôi chưa từng nghe ai trong nhà này hét."

**S01_D** (6s) — Hành lang tầng hai tối, bốn cánh cửa phòng; An bước nhanh về phía cửa sổ cuối hành lang viền đỏ. An đẩy hé cửa phòng Khôi: bên trong tối và trống, chỉ lờ mờ chiếc nệm và gương đứng. Máy thấp ở chân cầu thang: An lao xuống cầu thang lim hai bậc một, khựng lại ở bậc cuối trước ánh nến đỏ.

**AN (VO):** "Cửa phòng Khôi hé mở. Phòng trống trơn. Khôi đâu rồi?"

**S01_E** (9s) — Yến nằm ngửa giữa vòng tròn máu, mắt mở nhìn trần, môi cong như cười, vệt máu ướt nhỏ ở cổ trái, da còn hồng. Bàn thấp: đồng hồ cát đã chảy một nửa, Sách Hợp Ước mở ở trang nghi thức, đèn dầu; trên tường phía sau, giá dao trống với vệt bụi sạch hình con dao. Ông Trúc dựa tường cạnh cửa sổ lớn, hai tay run xoa vào nhau; khi bị An nhìn, da mặt và cổ chùng dần, nếp nhăn sâu thêm, vai sụp xuống.

**AN (VO):** "Yến đang mỉm cười với trần nhà. Còn Dao Bạc thì đã biến mất."

**S01_F** (8s) — Máy sát sàn: gương đồng nứt nằm ở mép vòng tròn ở tiền cảnh; phía sau, Linh ngồi xổm, nước mắt rơi không thành tiếng, thì thầm. Từ trên xuống: góc vòng tròn bị vỡ, vệt quệt và nửa dấu chân trần to bằng máu; bàn chân trần của An đứng ngay cạnh, ngón chân co lại.

**LINH (THÌ THẦM):** "Gương của em… sao nó lại ở đây?"

*Tiếp tục → `S01_B`*

### S01_B · PHẦN 1 · Cửa không mở và giọt nước mắt · TIỀN SẢNH → PHÒNG KHÁCH · 38s

**S01_B_A** (8s) — Tiền sảnh: An chạy tới cửa chính hai cánh chạm khắc, khe cửa và ổ khóa đỏ như than hồng, mưa tạt ô kính bên cạnh. Tay phải An nắm tay nắm đồng: ánh đỏ chạy dọc tay nắm lên lòng bàn tay, da đỏ rát, tay bị đẩy bật ra.

**ÔNG TRÚC (GIỌNG KHÀN, TỪ PHÍA SAU):** "Phong ấn máu. Chỉ mở khi nghi lễ xong… hoặc khi máu một sinh mạng đổ trọn trong vòng tròn."

**S01_B_B** (6s) — An ôm lòng bàn tay phải đỏ rát, quay lại nói, giọng khô và đa nghi. Qua vai An: ông Trúc đứng ở khung cửa vòm, một tay run vịn khung gỗ, im lặng.

**AN:** "Yến chết rồi mà."

**S01_B_C** (5s) — Ông Trúc nhìn về phía phòng khách nơi Yến nằm, rất lâu, rồi thì thào.

**ÔNG TRÚC:** "…Vậy thì cửa đã phải mở."

**S01_B_D** (10s) — POV: ngón cái trái An lau giọt nước mắt trên má Linh; vết bớt giọt nước ở cổ tay trái nhói sáng tím, gân tím mảnh quanh cổ tay. An giật tay về, kéo tay áo hoodie che cổ tay; Linh ngồi xổm cạnh, nhìn cổ tay anh, im lặng. Ông Trúc nhìn xuống cổ tay giấu trong tay áo của An, đôi mắt bạc nheo lại.

**AN (VO):** "Mỗi lần chạm vào nước mắt em, tôi lại thấy mình ấm hơn. Tôi chưa từng hỏi vì sao."

**S01_B_E** (9s) — Ông Trúc nhìn xuống đồng hồ cát, hai bàn tay đồi mồi run, nói chậm, giọng khàn. Linh ngước lên nhìn ông Trúc; mống mắt chuyển vàng nhạt phát sáng trong một giây rồi trở lại nâu hổ phách.

**ÔNG TRÚC:** "Cát chảy nhanh gấp đôi. Hợp ước đang rò."

**[LỰA CHỌN 1]**
* **1A (Kiểm tra mạch, hơi thở của Yến và hấp thụ ký ức cuối của cô)** → `S02_1`
* **1B (Hỏi thẳng: "Ai cầm dao bạc?")** → `S02_2`
* **1C (Bỏ qua thi thể, chạy đi tìm Khôi)** → `S02_3`

### S02_1 · PHẦN 2 · Ký ức cuối: cô ấy còn thở · PHÒNG KHÁCH · 30s

**S02_1_A** (6s) — Ông Trúc dựa tường, nhấc bàn tay run lên như muốn ngăn, khàn giọng quát, rồi để tay rơi xuống. Bàn chân trần An bước qua nét máu rộng 3–4cm, đặt xuống bên trong vòng tròn.

**ÔNG TRÚC (KHÀN):** "Đừng!"

**S02_1_B** (8s) — Hai ngón tay phải An đặt lên cổ phải Yến: không có mạch, nhưng da vẫn ấm. An giơ gương đồng nứt trước môi Yến: mặt gương mờ đi một lớp hơi thở rất mỏng. Linh ngồi xổm ngoài mép vòng, hai tay ép trước ngực, nín thở nhìn mặt gương.

**AN (KHẼ):** "Không có mạch. Nhưng da còn ấm. Cô ấy còn thở."

**S02_1_C** (7s) — Ông Trúc nhìn thẳng vào An từ chỗ dựa tường, hai tay xoa vào nhau, khàn giọng cảnh báo; ánh tím phản chiếu trong tròng mắt bạc. POV: hai ngón tay trái An chạm vệt máu ướt ở cổ trái Yến; vết bớt sáng tím nhạt, gân tím mảnh lan quanh cổ tay.

**ÔNG TRÚC (KHÀN):** "Cậu sẽ kẹt trong đó."

**S02_1_D** (9s) — An quỳ cạnh Yến, ánh tím nhạt hắt lên cằm, mi mắt run rồi nhắm hẳn. Cận mắt mở của Yến: ngọn nến phản chiếu kéo dài rồi lật ngược, màu trượt dần sang tông đồng sepia.

**AN (VO):** "Nếu cô ấy còn ở đâu đó, tôi phải nghe được."

*Đi vào ký ức của Yến → `S02_1M`*

### S02_1M · PHẦN 2 · Trong gương: người đàn bà bước ra · TRONG GƯƠNG → PHÒNG KHÁCH · 38s

**S02_1M_A** (8s) — Tông đồng, không mưa: Yến ngồi xếp bằng giữa vòng tròn còn nguyên, gương đồng lành trên đùi; nến quanh vòng cháy ngược, sàn như mặt nước. Khôi đứng ngay sau lưng Yến, Dao Bạc thả dọc đùi, không giơ lên; mắt anh dán vào gương trên đùi cô. Sát sàn nước: một bàn chân trần cỡ chân nam, chỉ thấy tới mắt cá, quệt ngang góc vòng tròn, để lại nửa dấu chân.

**AN (VO):** "Anh ta cầm dao. Nhưng chưa từng nhìn cô ấy lấy một lần."

**S02_1M_B** (7s) — Mặt gương đồng trên đùi Yến rạn toác: vết nứt chéo chạy từ góc trên xuống, tóc đen dài ướt trườn ra qua khe. Từ khe nứt, bóng đen như mực loang dựng dậy thành dáng người Linh: tóc dài ướt, áo dài cổ cao tối, mặt chìm trong bóng, mắt vàng mờ.

**S02_1M_C** (8s) — Yến quay thẳng mặt về phía máy, tức về phía An, nói thấp và rõ; sau lưng cô bóng đen nghiêng đầu. Màu thật trở lại, mưa ập vào: An giật tay khỏi cổ Yến, thở dốc như vừa ngoi lên khỏi nước, máu chảy từ lỗ mũi trái.

**YẾN:** "Đừng tin người còn sống… tin người đã chết."

**S02_1M_D** (7s) — Linh nhìn An sợ hãi; mắt chuyển vàng nhạt một giây rồi trở lại hổ phách; cô thì thầm. Ông Trúc quỳ ngay ngoài nét máu, hai tay run vừa đỡ vai An, mắt bạc nheo lại nhìn Linh.

**LINH (KHẼ):** "Anh cũng thấy… người phụ nữ đó."

**S02_1M_E** (8s) — An ngẩng lên khỏi tay ông Trúc, máu mũi khô trên môi, hỏi Linh bằng giọng khàn. Bàn tay Linh siết chặt mặt dây chuyền đến trắng khớp, không trả lời; phía sau mờ là đồng hồ cát chỉ còn 1/3.

**AN (KHÀN):** "Em biết cô ta?"

**[LỰA CHỌN 2]**
* **2A (Nói ra toàn bộ, kể cả "bóng đen thứ sáu")** → `S03_1A`
* **2B (Giữ bí mật, chỉ nói Khôi có mặt tại hiện trường)** → `S03_1B`
* **2C (Nhờ Linh dùng Gương Ký Ức xác minh)** → `S03_1C`

### S03_1A · PHẦN 3 · Kể hết · PHÒNG KHÁCH · 29s

**S03_1A_A** (10s) — An ngồi trong vòng tròn, da xám, máu mũi khô, nói khàn từng chữ một. Linh run lên, hai tay ôm lấy cánh tay, mặt dây chuyền chao nhẹ.

**AN:** "Khôi đứng sau lưng chị Yến, tay cầm dao. Rồi một người đàn bà tóc ướt bước ra từ vết nứt gương."

**S03_1A_B** (8s) — Ông Trúc lặng đi rất lâu, mắt bạc dán vào khoảng không, rồi nói hai chữ gần như không thành tiếng. Từ phía cửa sổ nhìn về cầu thang: cạnh giá dao trống, hơi thở trắng lơ lửng ngang đầu, không khí méo, thân hình Khôi hiện dần từ trong ra như sương tan.

**ÔNG TRÚC (KHÀN, RẤT KHẼ):** "Kiếp thứ sáu."

**S03_1A_C** (11s) — Khôi tựa tường chân cầu thang, tay trái ôm bụng thấm máu, tay phải cầm Dao Bạc dính máu chúc xuống, nói cộc. An nhìn Khôi, rồi vết máu ở bụng, rồi con dao; ánh mắt chuyển từ nhẹ nhõm sang cảnh giác.

**KHÔI (CỘC):** "Nó ra từ gương. Tao đâm hụt."

*Tiếp tục → `S03_1`*

### S03_1B · PHẦN 3 · Giữ bí mật · PHÒNG KHÁCH · 32s

**S03_1B_A** (8s) — An khép môi, mắt đảo sang trái rồi sang phải rồi dừng lại cân nhắc, cơ hàm siết.

**AN (VO):** "Tôi nói đúng một nửa sự thật. Nửa còn lại, tôi chưa biết đưa cho ai."

**S03_1B_B** (7s) — An ngẩng lên nói ngắn gọn, không kể gương hay bóng đen. Ông Trúc khép mắt lại như nhận một cú đánh, bàn tay run chạm lên ngực.

**AN:** "Khôi có mặt. Anh ấy cầm dao."

**S03_1B_C** (8s) — Linh lắc đầu rất khẽ, mắt nhìn về phía cầu thang rồi cụp xuống, né ánh mắt An. Không khí lạnh đi: các ngọn nến nghiêng về phía chân cầu thang; cạnh giá dao trống, một hơi thở trắng không chủ lơ lửng ngang đầu người.

**LINH (KHẼ):** "Không thể."

**S03_1B_D** (9s) — Khôi hiện hình hoàn toàn, tựa tường chân cầu thang, tay trái ôm bụng thấm máu, tay phải cầm Dao Bạc, gằn giọng. Qua vai An: vết bớt lưỡi liềm ở gáy Linh tối dần từ nâu nhạt sang tím đen, cô không biết mình đang bị nhìn.

**KHÔI (GẰN GIỌNG):** "Mày thấy tao, mà không thấy cái thứ đứng trước mặt Yến à?"

*Tiếp tục → `S03_1`*

### S03_1C · PHẦN 3 · Nhờ gương · PHÒNG KHÁCH → PHÒNG KHÁCH NĂM 1968 · 28s

**S03_1C_A** (9s) — An đẩy gương nứt trượt trên sàn qua vai Yến về phía Linh, ngước lên nói khàn. Linh nhận gương bằng hai tay, ngón cái vuốt theo khung trăng khuyết, nhìn sâu vào mặt gương, mống mắt chuyển vàng nhạt.

**AN (KHÀN):** "Linh, cho anh mượn gương của em. Anh cần biết thứ gì đã bước ra."

**S03_1C_B** (10s) — Mặt gương đồng nứt mờ đi như sương rồi hiện phòng khách năm 1968: phim màu cũ, hạt, đèn măng-sông, vòng tròn máu và năm ghế. Trong gương, năm 1968: cô gái mặc áo dài cổ cao sáng màu, mặt Linh, tóc búi, đâm Dao Bạc vào ngực ông Trúc; ông lùi nửa bước, không già hơn chút nào. Ảnh năm 1968 tan đi; trong gương là phản chiếu của Linh mắt vàng, chậm hơn cô một nhịp rồi mỉm cười lạnh.

**AN (VO):** "Năm 1968. Gương mặt của em. Và ông ấy không già đi lấy một ngày."

**S03_1C_C** (9s) — Ở chân cầu thang: hơi thở trắng và không khí méo, rồi Khôi đặc dần, áo thấm máu ở bụng, gân xanh dọc tay, cầm Dao Bạc, gắt lên. Linh giật tay buông gương, mắt trở lại hổ phách, thở dồn dập, lùi nhẹ ra sau.

**KHÔI (GẮT):** "Đừng nhìn nữa!"

*Tiếp tục → `S03_1`*

### S03_1 · PHẦN 3 · Người thứ sáu: lời thú nhận · PHÒNG KHÁCH · 40s

**S03_1_A** (9s) — Linh ngồi xổm ngoài mép vòng, nhìn xuống bàn tay rồi ngẩng lên nói rất khẽ, giọng bằng như đã quá quen điều mình nói. Ông Trúc đứng sau một chiếc ghế gỗ, bàn tay run bám lưng ghế, nghe, mắt bạc khép lại chậm rồi mở ra.

**LINH (KHẼ):** "Em biết người đó là ai. Kiếp thứ sáu, hợp ước bắt em đâm ông. Ông không chết."

**S03_1_B** (7s) — Ông Trúc mở cổ áo dài xám chì, kéo viền áo lót đen sang bên; vết sẹo dọc cạnh tim lộ ở mép khung; ông nói một câu rồi mím môi. Cận lồng ngực: vết sẹo dài bạc dọc ngay cạnh tim, lệch tim đúng một đốt ngón tay, ngón tay run chạm viền cổ áo.

**ÔNG TRÚC (KHÀN):** "Những người khác thì chết."

**S03_1_C** (9s) — Khôi tựa tường chân cầu thang, tay trái ôm bụng, tay phải cầm Dao Bạc dính máu, nói cộc, mắt nhìn Linh. Linh cúi nhìn bàn tay mình, ngón tay vân vê mặt dây chuyền, không ngẩng lên.

**KHÔI (CỘC):** "Yến thấy người đàn bà đó trong giấc mơ của Linh. Mấy tuần rồi. Đêm nay hai đứa tao định kéo nó ra khỏi gương."

**S03_1_D** (7s) — Khôi nhìn xuống lưỡi Dao Bạc trên tay mình, mồ hôi trên trán, nói thấp. Cận lưỡi Dao Bạc dính máu, sương đọng mỏng, rung nhẹ; chuôi xương ngà trong các ngón siết chặt.

**KHÔI (CỘC, THẤP):** "Nó cầm lấy dao như thể dao là của nó."

**S03_1_E** (8s) — An nhìn Khôi, liếc xuống góc vòng tròn vỡ cạnh bàn thấp, rồi nhìn lại Khôi, nhận ra điều anh không nhắc tới. Sát sàn chân cầu thang: bàn chân trần Khôi, máu từ bụng nhỏ xuống sàn cạnh một tấm ván hơi lệch dưới gầm cầu thang.

**AN (VO):** "Ai cũng kể thật. Chỉ thiếu đúng một đoạn."

*Tiếp tục → `S03_1X`*

### S03_1X · PHẦN 3 · Giọng Yến trong gương · PHÒNG KHÁCH · 38s

**S03_1X_A** (7s) — An khựng lại, mắt mở lớn khi giọng Yến trong đầu bỗng rõ lên, đầu nghiêng như nghe. POV: cổ tay trái An run, vết bớt sáng tím nhịp theo giọng Yến; tay phải nhấc gương nứt khỏi sàn.

**YẾN (GIỌNG TRONG ĐẦU AN):** "Tôi đang ở trong gương… nó đang mặc lấy Linh."

**S03_1X_B** (8s) — Trong gương nứt, chỗ lẽ ra là phản chiếu của Linh lại là bóng đen tóc ướt, áo dài cổ cao, mắt vàng mờ, cử động lệch nhịp. An hạ gương xuống đầu gối, nhìn Linh thật ngoài khung rồi nhìn lại gương; một giọt máu mũi mới chảy xuống môi.

**AN (VO):** "Ra là nó chưa từng rời đi."

**S03_1X_C** (7s) — Linh ngẩng đột ngột, mắt vàng hẳn, đồng tử co; cô nói bằng giọng già hơn, lạnh, tư thế thẳng và tĩnh lạ lùng. Ông Trúc đứng sau ghế, bất động nhìn Linh.

**LINH (GIỌNG GIÀ HƠN, LẠNH):** "Căn nhà này nợ tôi một cái chết."

**S03_1X_D** (6s) — Mắt Linh trở lại hổ phách, cô chớp mắt bối rối, nhìn quanh rồi hỏi nhỏ, không nhớ mình vừa nói gì.

**LINH (BỐI RỐI, KHẼ):** "Sao mọi người nhìn em vậy?"

**S03_1X_E** (10s) — Ông Trúc nhìn xuống An, mắt bạc dõi vết bớt đã tối, báo bằng giọng khàn, bình thản. Cận đồng hồ cát: bầu trên chỉ còn khoảng 1/6 cát đỏ sẫm, dòng cát rơi nhanh; giữ hình cho lựa chọn.

**ÔNG TRÚC (KHÀN):** "Còn vài phút trước khi nó rời khỏi cậu."

**[LỰA CHỌN 3]**
* **3A (Tin Yến, liên minh với Khôi, tách phiên bản cũ ra khỏi Linh)** → `END_1A`
* **3B (Hấp thụ thêm máu của Yến để tự đi vào gương kéo cô ra)** → `END_1B`
* **3C (Chìm lại vào ký ức của Yến, tìm xem bàn chân nào đã phá vòng tròn)** → `END_1C`

### S02_2 · (thuộc PHẦN 2) · Dao bạc đâu?
Nhánh này tiếp tục ở **PHẦN 2 · NHÁNH 2 "DAO BẠC"**.

### S02_3 · (thuộc PHẦN 3) · Trong bóng tối
Nhánh này tiếp tục ở **PHẦN 3 · NHÁNH 3 "TRONG BÓNG TỐI" ★**.

---

### HỆ THỐNG KẾT CỤC PHẦN 1
* **`END_1A` · BITTERSWEET · KẾT 1A: SỰ THẬT TỪ NGƯỜI CHẾT** *(3A)*: An chọn tin Yến, tin 'người đã chết'. AN (với Khôi): 'Tôi không tin anh. Nhưng tôi tin Yến.' Khôi tàng hình sau lưng Linh, chỉ còn hơi thở trắng và hai bàn tay vô hình giữ cô đứng yên trong vòng tròn. An cố ý chạm giọt nước mắt Linh lần cuối, lần đầu có chủ đích: bóng đen bị rút khỏi gáy Linh như mực trồi khỏi nước, giãy về phía gương nứt; Khôi, vẫn vô hình, đâm Dao Bạc đúng vào vết nứt. Gương vỡ thành mảnh, bóng đen tan. Yến hít một hơi dài, chớp mắt: '…Đã bảo rồi mà.' Khôi, An và ông Trúc lần lượt cứa tay bằng Dao Bạc, nhỏ máu khép góc vòng tròn; đồng hồ cát dừng, ánh đỏ phong ấn tắt, cửa chính mở ra màn mưa sắp tạnh; Dao Bạc nằm lại trên bàn thấp. Linh tỉnh lại trên ghế, nhìn An như người lạ một nhịp: 'Anh là… An, đúng không?' Cô vẫn nhớ kiếp này nhưng mất toàn bộ ký ức các kiếp trước, và sẽ không bao giờ chuyển sinh có ký ức nữa. Khôi quay đi. Mặt đá mặt trăng xỉn màu, nứt. Chữ trên màn hình (VI): CÔ ẤY ĐƯỢC SỐNG. MỘT LẦN – VÀ CHỈ MỘT LẦN. (EN): SHE GETS TO LIVE. ONCE - AND ONLY ONCE. *Chơi lại: ⏪ Về phòng khách, lúc giọng Yến vọng ra từ gương → `S03_1X` · Chơi lại từ đầu → `S01`.*
* **`END_1B` · BITTERSWEET · KẾT 1B: HẤP THỤ QUÁ ĐÀ** *(3B)*: Máu mũi An lại chảy, sức hấp thụ chỉ còn vài phút. ÔNG TRÚC: 'Cậu mượn của con bé đủ rồi. Lấy nữa, cậu không ra được.' Nhưng An chạm máu Yến thêm hai lần liền: vết bớt chuyển từ tím sang tím đen, gân đen lan lên cẳng tay. Anh rơi vào không gian trong gương: Yến đứng giữa căn phòng tông đồng, bóng đen sau lưng đặt bàn tay mực lên vai cô, quanh họ là những bóng người mờ không mặt của các thế hệ trước thì thầm những cái tên (Tâm… Bích… Thuận… Lượng… Hòa…). YẾN: 'Cậu đi quá xa rồi, An.' An nắm tay Yến kéo ra, sợi mực đứt. Yến bật dậy, sống, thở dốc; nhưng khi cô nhắm mắt thử đi vào giấc mơ, không có gì xảy ra: 'Tôi… không vào được nữa.' An đã lấy mất vĩnh viễn sức mạnh của cô. Bốn người (An, Yến, Linh, ông Trúc) khép vòng tròn, nghi lễ hoàn thành, cửa mở lúc rạng sáng; Khôi ngất dựa tường. Hậu truyện vài đêm sau: An nằm thức trong phòng, những giọng người chết thì thầm các cái tên trên trang đầu sách; ở phòng bên, Linh ngủ mà đôi mắt mở vàng trong bóng tối, gương nứt trên bàn vẫn phản chiếu bóng đen lệch nhịp. Chữ trên màn hình (VI): BẠN CỨU ĐƯỢC CÔ ẤY. VÀ MANG VỀ CẢ NHỮNG NGƯỜI KHÔNG ĐƯỢC CỨU. (EN): YOU SAVED HER. AND BROUGHT BACK THE ONES NO ONE SAVED. *Chơi lại: ⏪ Về phòng khách, lúc giọng Yến vọng ra từ gương → `S03_1X` · Chơi lại từ đầu → `S01`.*
* **`END_1C` · DEAD · KẾT 1C: BỊ KÝ ỨC NUỐT CHỬNG** *(3C)*: An chìm lại vào ký ức của Yến để tìm bàn chân đã phá vòng tròn. Lần này anh thấy chủ của nó: Khôi cúi xuống, lộ hình xăm con mắt sau gáy. Sâu hơn nữa là mảnh ký ức Yến từng thấy: năm 1968, ông Trúc kéo các thi thể phủ vải xuống gầm cầu thang. An ở lại quá lâu. Khi tỉnh, anh chạm vào dái tai trái, nơi Yến đeo khuyên, và cười bằng đôi 'mắt cười' của Yến. LINH: 'Anh… đang cười như chị Yến.' Phản chiếu của An trong gương nứt là bóng đen: nó đang dùng anh làm cửa. Khôi gục, buông Dao Bạc; ông Trúc gỡ nó khỏi bàn tay lỏng đẫm máu của anh: 'Ta xin lỗi, con.' Ông đâm An ngay trong vòng tròn. Máu đổ trọn trong vòng, phong ấn vỡ, cửa chính bật tung, gió mưa ùa vào. Hấp hối trong lòng Linh, An truyền lại điều mình thấy: 'Khôi… phá vòng tròn. Dưới cầu thang… những người cũ.' Mắt Linh vàng: cô sẽ nhớ. Yến tỉnh dậy. Hậu truyện: rạng sáng, Linh một mình đứng trước tấm ván lệch dưới gầm cầu thang, đặt tay lên mép ván. Chữ trên màn hình (VI): SỰ THẬT ĐÃ ĐƯỢC TRAO ĐI. NGƯỜI GIỮ NÓ ĐÃ NẰM XUỐNG. (EN): THE TRUTH HAS BEEN PASSED ON. THE ONE WHO HELD IT HAS LAID DOWN. *Chơi lại: ⏪ Về phòng khách, lúc giọng Yến vọng ra từ gương → `S03_1X` · Chơi lại từ đầu → `S01`.*

# Tôi dám!Bạn dám không? — PHẦN 6 · Ra ngoài 1 mình là điều quá giản đơn

> Chuyển 1:1 từ `C:\Users\dan-ryu\kich_ban_ai_ma\seri_Tôi dám, bạn dám không\Phần 6. Ra ngoài 1 mình là điều quá giản đơn.docx` (sinh bằng `_gen_tu_docx.py`, không biên tập nội dung). Sơ đồ vẽ đúng cấu trúc bản gốc: mỗi tập 4 shot chung → chọn A/B/C → 3 shot nhánh, các nhánh hội tụ ở tập kế và chỉ mang trạng thái (history, L/Q/R, ngân sách…). Tập 16–18 của seri.

**Thể loại:** Hài hước đời thường • Tương tác • Động viên • Không phán xét · live-action 9:16 (đề xuất của bản gốc)

**Cơ chế:** 3 tập × (4 shot chung 22s → chọn A/B/C → 3 shot nhánh 18s) ≈ 40s/tập · A = Lên tiếng (L), B = Quan sát (Q), C = Ranh giới / chuẩn bị (R) · không có lựa chọn thắng/thua

### Sơ đồ phân nhánh PHẦN 6 · Ra ngoài 1 mình là điều quá giản đơn
```mermaid
flowchart TD
    S01["S01 · Tập 16 · Đi ăn một mình"]
    S01 --> C1{"LỰA CHỌN 1: Bạn dám không?"}
    C1 -->|"1A · Tự tin trả lời: “Cho em bàn một người ạ…"| S01_A["S01_A · Nhánh 1A"]
    C1 -->|"1B · Gọi đồ mang về."| S01_B["S01_B · Nhánh 1B"]
    C1 -->|"1C · Chọn vị trí ngồi ở quầy hoặc cạnh cửa s…"| S01_C["S01_C · Nhánh 1C"]
    S02["S02 · Tập 17 · Nhờ người lạ chụp ảnh"]
    S01_A --> S02
    S01_B --> S02
    S01_C --> S02
    S02 --> C2{"LỰA CHỌN 2: Bạn dám không?"}
    C2 -->|"2A · Lịch sự nhờ người lạ chụp giúp."| S02_A["S02_A · Nhánh 2A"]
    C2 -->|"2B · Tự tìm vị trí đặt điện thoại và hẹn giờ."| S02_B["S02_B · Nhánh 2B"]
    C2 -->|"2C · Đề nghị chụp ảnh giúp người khác rồi nh…"| S02_C["S02_C · Nhánh 2C"]
    S03["S03 · Tập 18 · Đi xem phim một mình"]
    S02_A --> S03
    S02_B --> S03
    S02_C --> S03
    S03 --> C3{"LỰA CHỌN 3: Bạn dám không?"}
    C3 -->|"3A · Mua một vé và tận hưởng bộ phim."| S03_A["S03_A · Nhánh 3A"]
    C3 -->|"3B · Về nhà, chờ dịp khác."| S03_B["S03_B · Nhánh 3B"]
    C3 -->|"3C · Mua vé ở vị trí khiến mình thoải mái hơ…"| S03_C["S03_C · Nhánh 3C"]
    S03_A --> KQ
    S03_B --> KQ
    S03_C --> KQ
    KQ{"Kiểm tra: nhóm L/Q/R nhiều nhất trong history"}
    KQ -->|"nhiều L nhất"| END_E01(["E01 · Tôi đã thử lên tiếng"])
    KQ -->|"nhiều Q nhất"| END_E02(["E02 · Tôi đã nhận ra mình cần gì"])
    KQ -->|"nhiều R nhất"| END_E03(["E03 · Tôi đã chọn nhịp độ của mình"])
```

### Tuyến nhân vật

02 / HỒ SƠ NHÂN VẬT

AN • Nguyễn Mai An

Ngoại hình và đặc điểm cơ thể  Nữ, 22 tuổi, 162 cm; sinh viên năm cuối, thực tập thiết kế bán thời gian. Dáng người trung bình hơi nhỏ, vai xuôi, khuôn mặt oval, má tròn nhẹ, mắt nâu đen hình hạnh nhân, lông mày ngang mềm, mũi nhỏ sống thấp, môi hồng tự nhiên. Da trung bình sáng tông ấm; tóc đen nâu ngang vai, ngôi lệch trái 6:4, một lọn kẹp sau tai trái. Nốt ruồi nhỏ dưới mắt phải. Không đổi đặc điểm giữa các phần.

Tính cách, động cơ, biểu cảm và giọng  Hay quan sát, hài hước trong đầu, ngại làm phiền; không yếu đuối. Muốn giữ hòa khí nhưng cũng cần ngân sách và thời gian. Khi ngại, chạm ngón cái vào ngón trỏ, nhìn xuống một nhịp rồi nhìn lại; giọng nữ Bắc nhẹ, rõ, tốc độ vừa. VO nói tự nhiên như kể chuyện với bạn, miệng khép khi VO.

Trang phục khóa theo phần  AN-M: áo thun kem, cardigan xanh sage, jean xanh nhạt ống đứng, sneaker trắng, túi vải be vai trái. AN-W: sơ mi xanh nhạt, quần âu than, loafer đen, túi tote đen. AN-S: áo thun trắng, sơ mi khoác xanh denim, quần đen, balô xám. AN-F: áo len mỏng màu gạch, quần jean sẫm, sneaker trắng, túi đeo chéo nâu. Kẹp tóc đen và điện thoại màu xanh xám cố định. AN-D0 (5.1): áo thun cotton hồng bụi, quần dài mặc nhà kem, dép vải; AN-D1 (5.2): blouse kem cổ vuông kín, cardigan hồng đất, quần âu nâu nhạt, giày bệt kem, túi nâu P27; AN-D2 (5.3): sơ mi xanh sage, quần jean xanh đậm, sneaker trắng, P27. AN-O (6.1–6.3): áo thun trắng ngà, sơ mi khoác xanh dương nhạt, quần jean xanh vừa, sneaker trắng, túi canvas be P41. Tất cả giữ kẹp tóc đen, nốt ruồi dưới mắt phải, tóc ngôi trái 6:4 và điện thoại P13.

Bộ reference cần tạo

Ảnh full body chính diện, 3/4 trái, 3/4 phải, profile và sau lưng; close-up mặt trung tính, vui nhẹ, ngại, tập trung, ngạc nhiên, mệt. Tạo turnaround đồng nhất chiều cao và tỉ lệ. Mỗi bộ trang phục có full body riêng; giữ mặt, nốt ruồi, ngôi tóc, chiều dài tóc và ốp điện thoại.

Biểu cảm và chuyển động

Trung tính: môi khép, mắt nhìn người đối diện. Ngại: hạ mắt 0,5 giây, ngón cái chạm ngón trỏ, thở ra. Quyết định: nâng cằm nhẹ, nhìn thẳng, nói rõ. Hài: một nhịp nhìn đạo cụ, không trợn mắt quá mức. Không dùng diễn xuất giật gân hoặc khóc vô cớ.

Quy tắc nhận diện

An là cùng một người qua cả sáu phần; học và làm bán thời gian ở các ngày khác nhau. Khi thoại NPC, An không mấp máy môi. Khi đọc VO, chỉ có phản ứng mắt/tay. Không đổi tuổi, vóc dáng, màu da, khuôn mặt hoặc các chi tiết bất biến qua shot.

02 / HỒ SƠ NHÂN VẬT

Ra ngoài một mình

MA • Mạnh

Ngoại hình và trang phục  Nam, 27 tuổi, 170 cm; người cân đối, mặt tròn, tóc đen cắt ngắn, da trung bình, mắt nâu, không râu. Sơ mi trắng ngà, tạp dề xanh than, quần đen, giày đen.

Tính cách / động cơ / diễn xuất  Nhân viên nhà hàng, quen khách đi một mình; giọng Bắc bình thường, tay phải chỉ chỗ trống. Động cơ xếp chỗ thuận tiện, không dò xét khách.

Continuity  6.1 đứng bên phải cửa, không chặn lối; đưa menu hoặc túi mang về đúng nhánh.

NG • Ngọc

Ngoại hình và trang phục  Nữ, 26 tuổi, 165 cm; thân khỏe, vai vừa, mặt trái tim, da nâu sáng, mắt nâu, tóc đen buộc đuôi ngựa thấp. Áo thun vàng bơ, quần jean xám, giày trắng, túi chéo xanh rêu.

Tính cách / động cơ / diễn xuất  Khách tham quan đang chờ bạn, vui vẻ nhưng có lịch riêng. Giọng nữ rõ, cười nhẹ; có thể nhận lời hoặc từ chối lịch sự. Biết giữ điện thoại chắc, không tự xem ảnh riêng.

Continuity  6.2 đứng phải bồn cây; khi chụp giúp, đứng cách An 2 m, trả ngay điện thoại; nhánh B không cầm máy An.

TI • Tiến

Ngoại hình và trang phục  Nam, 25 tuổi, 174 cm; dáng cao vừa, mặt oval, da trung bình, tóc ngắn chải gọn, kính chữ nhật đen. Áo polo xanh navy viền cam nhỏ, bảng tên TIẾN giả lập, quần đen.

Tính cách / động cơ / diễn xuất  Nhân viên rạp, chuyên nghiệp, giải thích ghế trống/suất chiếu; giọng nam Bắc vừa, không ngạc nhiên vì một vé.

Continuity  6.3 đứng sau quầy phải; chỉ phát vé đã mua, không xuất hiện trong phòng chiếu.

Reference: full body trước, 3/4, sau lưng; cận mặt trung tính, cười nhẹ, bối rối; giữ tỷ lệ cơ thể và chi tiết nhận diện.

### S01 · Tập 16 / C6.1 • Đi ăn một mình

Thiết lập  BG-O01 | AN / MA | P13, P36, P41

Mục tiêu / xung đột  An đói, muốn ăn tại quán nhưng ngại bị nhìn vì đi một mình.

Manh mối / bất ngờ  Nhân viên quen khách lẻ; khách nền chỉ tập trung vào món ăn. Không dựng đám đông chế giễu thật.

Cảnh chung • 22 giây

C6.1-S01  |  5s  WS | An vào từ trái, khách nền ăn uống; Mạnh ở quầy phải.

C6.1-S02  |  6s  MS | Mạnh: “Dạ, chị đi mấy người ạ?” Tay chỉ khu bàn, không nhìn dò xét.

C6.1-S03  |  6s  CU | An nhìn quanh. VO: “Một người. Sao nghe như phải họp báo vậy?” Overlay mấy ánh mắt tưởng tượng bằng icon.

C6.1-S04  |  5s  WS | Trở về thực tế: khách nhìn món ăn, Mạnh chờ bình thường. An giữ quai túi, dừng UI.

UI: “Bạn dám không?” — giữ khung, tắt VO; hiện đủ 3 phương án, không giới hạn thời gian.

**[LỰA CHỌN 1 · Đi ăn một mình]**

* **1A** · Tự tin trả lời: “Cho em bàn một người ạ.”
* **1B** · Gọi đồ mang về.
* **1C** · Chọn vị trí ngồi ở quầy hoặc cạnh cửa sổ.

Chuyển cảnh: C6.2. Lưu history, trạng thái và lựa chọn.


### S01_A · Nhánh 1A — Tự tin trả lời: “Cho em bàn một người ạ.”

A  |  Tự tin trả lời: “Cho em bàn một người ạ.”

C6.1-A1  |  7s  MCU | An nói câu lựa chọn, mỉm cười nhẹ.

C6.1-A2  |  6s  WS | Mạnh: “Dạ, bàn bên này ạ.” An ngồi bàn đôi, túi cạnh ghế.

C6.1-A3  |  5s  CU | An ăn cơm, VO: “Có mỗi mình nên món ngon không cần chia.”

Hậu quả / về sau  Ăn tại quán, ban đầu hơi ngại rồi thoải mái; trả 65.000đ. Có thêm kinh nghiệm ăn một mình.

Lời động viên UI  Bạn có quyền dùng một bàn cho một người. [Lên tiếng]


### S01_B · Nhánh 1B — Gọi đồ mang về.

B  |  Gọi đồ mang về.

C6.1-B1  |  7s  MCU | An: “Cho em một suất mang về ạ.”

C6.1-B2  |  6s  ECU | Mạnh giao hộp kraft trong túi, An thanh toán 65.000đ.

C6.1-B3  |  5s  WS | An rời quán, VO: “Hôm nay mình thích ăn ở chỗ quen hơn.”

Hậu quả / về sau  Có bữa trưa, tránh cảm giác ngại lúc này; chưa trải nghiệm ngồi ăn tại quán. Không phát sinh chỗ ngồi.

Lời động viên UI  Bạn có thể chọn nơi mình thấy thoải mái hôm nay. [Quan sát]


### S01_C · Nhánh 1C — Chọn vị trí ngồi ở quầy hoặc cạnh cửa sổ.

C  |  Chọn vị trí ngồi ở quầy hoặc cạnh cửa sổ.

C6.1-C1  |  7s  MCU | An: “Em ngồi cạnh cửa sổ được không ạ?”

C6.1-C2  |  6s  WS | Mạnh chỉ quầy cửa sổ; An ngồi ghế cao, túi đặt cạnh chân.

C6.1-C3  |  5s  CU | An ăn, nhìn ra phố; VO: “Có view đẹp, lại chẳng cần đặt bàn đôi.”

Hậu quả / về sau  Ăn tại chỗ trong không gian dễ chịu hơn, trả 65.000đ; phải chọn ghế phù hợp còn trống.

Lời động viên UI  Bạn có thể điều chỉnh môi trường thay vì ép mình chịu đựng. [Ranh giới / chuẩn bị]


### S02 · Tập 17 / C6.2 • Nhờ người lạ chụp ảnh

Thiết lập  BG-O02 | AN / NG | P13, P37, P41

Mục tiêu / xung đột  An muốn ảnh có cả người và cảnh, nhưng không muốn làm phiền người lạ.

Manh mối / bất ngờ  Ngọc có thể giúp vì đang rảnh; hỏi trước và nhận lại máy ngay. Không mặc định ai cũng phải đồng ý.

Cảnh chung • 22 giây

C6.2-S01  |  5s  WS | An cạnh bồn cây, cảnh đẹp phía sau, Ngọc đứng phải chờ bạn.

C6.2-S02  |  6s  ECU | Camera P13: ảnh đầu cắt tóc, ảnh thứ hai chỉ thấy mũi; tiếng chụp tách tách.

C6.2-S03  |  6s  CU | An xem album. VO: “Ảnh du lịch hay hồ sơ nhận dạng thế này?”

C6.2-S04  |  5s  MS | An nhìn Ngọc rồi nhìn ghế thấp gần mình, hít nhẹ; dừng UI.

UI: “Bạn dám không?” — giữ khung, tắt VO; hiện đủ 3 phương án, không giới hạn thời gian.

**[LỰA CHỌN 2 · Nhờ người lạ chụp ảnh]**

* **2A** · Lịch sự nhờ người lạ chụp giúp.
* **2B** · Tự tìm vị trí đặt điện thoại và hẹn giờ.
* **2C** · Đề nghị chụp ảnh giúp người khác rồi nhờ họ chụp lại.

Chuyển cảnh: C6.3. Lưu history, trạng thái và lựa chọn.


### S02_A · Nhánh 2A — Lịch sự nhờ người lạ chụp giúp.

A  |  Lịch sự nhờ người lạ chụp giúp.

C6.2-A1  |  7s  2S | An: “Bạn ơi, nếu tiện, chụp giúp mình một tấm được không?”

C6.2-A2  |  6s  MS | Ngọc: “Được chứ.” An đưa máy mở camera; Ngọc chụp một tấm.

C6.2-A3  |  5s  ECU | Ngọc trả máy; An xem ảnh đủ người/cảnh, cảm ơn.

Hậu quả / về sau  Có ảnh đẹp và tương tác ngắn; chấp nhận người khác có thể bận. Không trao thông tin riêng.

Lời động viên UI  Một lời nhờ lịch sự là đủ; đối phương có quyền từ chối. [Lên tiếng]


### S02_B · Nhánh 2B — Tự tìm vị trí đặt điện thoại và hẹn giờ.

B  |  Tự tìm vị trí đặt điện thoại và hẹn giờ.

C6.2-B1  |  7s  ECU | An đặt điện thoại chắc trên ghế thấp ngay cạnh, chọn 10 giây.

C6.2-B2  |  6s  WS | An lùi một bước vào khung; chụp tự động, không chắn lối.

C6.2-B3  |  5s  CU | An lấy máy ngay, xem ảnh lệch nhẹ. VO: “Đạo diễn kiêm diễn viên kiêm chân máy.”

Hậu quả / về sau  Tự chủ, ảnh có thể chưa hoàn hảo và mất thêm thời gian; không cần nhờ người lạ.

Lời động viên UI  Tự tìm cách cũng là một kỹ năng đáng ghi nhận. [Quan sát]


### S02_C · Nhánh 2C — Đề nghị chụp ảnh giúp người khác rồi nhờ họ chụp lại.

C  |  Đề nghị chụp ảnh giúp người khác rồi nhờ họ chụp lại.

C6.2-C1  |  7s  2S | An thấy Ngọc mở camera: “Bạn cần mình chụp giúp không?”

C6.2-C2  |  6s  MS | Ngọc đồng ý, An chụp bằng máy Ngọc rồi trả lại; An hỏi nhờ chụp mình.

C6.2-C3  |  5s  ECU | Ngọc trả máy An sau khi chụp; hai người cảm ơn, không trao liên hệ.

Hậu quả / về sau  Hai người có ảnh, mất thêm thời gian; giúp đỡ không tạo nghĩa vụ đáp trả, Ngọc đồng ý tự nguyện.

Lời động viên UI  Kết nối có thể bắt đầu bằng một lời đề nghị nhỏ. [Ranh giới / chuẩn bị]


### S03 · Tập 18 / C6.3 • Đi xem phim một mình

Thiết lập  BG-O03 / BG-O04 | AN / TI | P13, P38, P39, P40, P41, P42

Mục tiêu / xung đột  Suất cuối phim yêu thích lúc 19:00, bạn bè đều bận. An muốn chọn có xem hay không.

Manh mối / bất ngờ  Rạp có ghế đơn và ghế sát lối; không ai tranh bỏng ngô. Chọn C là đổi vị trí, không bịa thêm suất sau.

Cảnh chung • 22 giây

C6.3-S01  |  5s  WS | An ở sảnh rạp, poster phim hư cấu, quầy vé phải, cửa chiếu trái.

C6.3-S02  |  6s  ECU | Chat bạn bè đều bận; bảng suất cuối 19:00, ghế E5 và F1 còn trống.

C6.3-S03  |  6s  MS | Tiến: “Chị xem suất bảy giờ ạ?” An nhìn màn ghế.

C6.3-S04  |  5s  CU | An nhìn hộp bỏng ngô. VO: “Không có bạn đi cùng… cũng không có ai tranh bỏng.” Dừng UI.

UI: “Bạn dám không?” — giữ khung, tắt VO; hiện đủ 3 phương án, không giới hạn thời gian.

**[LỰA CHỌN 3 · Đi xem phim một mình]**

* **3A** · Mua một vé và tận hưởng bộ phim.
* **3B** · Về nhà, chờ dịp khác.
* **3C** · Mua vé ở vị trí khiến mình thoải mái hơn.

Kết phần 6: recap và E01/E02/E03 theo history.


### S03_A · Nhánh 3A — Mua một vé và tận hưởng bộ phim.

A  |  Mua một vé và tận hưởng bộ phim.

C6.3-A1  |  7s  MCU | An: “Cho em một vé E5, suất bảy giờ.” Tiến xác nhận, vé hiện ở quầy.

C6.3-A2  |  6s  WS | Cut phòng chiếu, An ngồi E5, túi cạnh chân, bỏng ngô trên đùi.

C6.3-A3  |  5s  CU | An cười nhẹ, ăn bỏng; VO: “Một vé, một hộp, quá hợp lý.”

Hậu quả / về sau  Xem đúng phim, trả 90.000đ tiền vé, thêm đồ ăn nếu mua; trải nghiệm mới nhưng không có bạn cùng bình luận.

Lời động viên UI  Một mình vẫn có thể là một buổi tối vui. [Lên tiếng]


### S03_B · Nhánh 3B — Về nhà, chờ dịp khác.

B  |  Về nhà, chờ dịp khác.

C6.3-B1  |  7s  MCU | An: “Em chưa mua hôm nay, cảm ơn anh.”

C6.3-B2  |  6s  WS | An rời sảnh về trái, không có vé hay bỏng ngô.

C6.3-B3  |  5s  CU | An lưu tên phim trên P13. VO: “Hôm nay mình chọn nghỉ, dịp khác tìm xem hợp pháp.”

Hậu quả / về sau  Tiết kiệm tiền vé, bỏ lỡ suất cuối tại rạp; chưa chắc phim có dịp chiếu lại.

Lời động viên UI  Bạn không phải xem ngay để chứng minh điều gì. [Quan sát]


### S03_C · Nhánh 3C — Mua vé ở vị trí khiến mình thoải mái hơn.

C  |  Mua vé ở vị trí khiến mình thoải mái hơn.

C6.3-C1  |  7s  MCU | An: “Cho em ghế F1 sát lối đi nhé.” Tiến xác nhận một vé 19:00.

C6.3-C2  |  6s  WS | An ngồi F1, lối đi bên trái, cốc ở hộc phải, túi gọn cạnh chân.

C6.3-C3  |  5s  CU | An thả lỏng, ăn bỏng. VO: “Chọn ghế cũng là chọn mức dễ chịu của mình.”

Hậu quả / về sau  Vẫn xem suất cuối, trả 90.000đ tiền vé; góc nhìn lệch hơn E5 nhưng dễ ra vào.

Lời động viên UI  Bạn có thể chọn điều kiện để trải nghiệm vừa sức. [Ranh giới / chuẩn bị]

### KẾT CỤC PHẦN 6

Kết phần 6: recap và E01/E02/E03 theo history.

06 / CONTINUITY • KẾT PHẦN

Nối cảnh và lượt chơi mẫu

6.1 A/C ăn tại chỗ, B mang về; cả ba trả 65.000đ. 6.2 A/C Ngọc chụp giúp, B tự chụp; P13 luôn trở về tay An. 6.3 A ghế E5, C F1, B không mua vé và không có bỏng ngô/cốc. Giá vé 90.000đ, tiền đồ ăn rạp không xác định. Không dùng ghế hoặc hóa đơn sai nhánh. Khi chơi lại, reset cảnh và trạng thái sau đó.

Lượt chơi mẫu

Tôi chọn 6.1C → 6.2A → 6.3C. Tôi ăn cạnh cửa sổ, nhờ Ngọc chụp một tấm, chọn ghế sát lối đi. Chi phí xác định 155.000đ, chưa tính đồ ăn rạp. L=1, R=2.

Kết từng tập / kết phần

Recap UI hiển thị hành động đã chọn, một lợi ích và một đánh đổi. Không đánh giá A/B/C là thắng/thua. Hành động tự nhập trả kết quả văn bản nếu không có clip phù hợp. Tập độc lập chỉ tính dữ liệu đã chơi.

07 / KẾT THÚC

Tổng kết hành trình • 3 biến thể

Đếm số lần L/Q/R trong history. Chọn recap theo nhóm xuất hiện nhiều nhất; nếu bằng nhau ưu tiên nhóm của lựa chọn cuối trong số nhóm bằng điểm. Các nhóm chỉ mô tả cách ứng xử, không đo giá trị hoặc sự mạnh mẽ của người chơi. Dùng nền phòng An trung tính (góc bàn nhỏ cạnh cửa sổ, tường kem, đèn vàng dịu) hoặc plate montage từ footage đã quay, không bắt buộc phát sinh set mới; phương án sản xuất cơ sở dùng montage.

#### END_E01 · E01 – Tôi đã thử lên tiếng *(tổng kết theo history, không thắng/thua)*

E01-01  |  6s  Montage 6s: cận tay hỏi giá, tin nhắn hỏi hạn, giơ tay, hoặc chia tiền; chỉ lấy clip L thực sự đã chọn.

E01-02  |  6s  MCU 6s: An mỉm cười nhìn máy. VO: “Mình không cần nói thật hay. Mình chỉ cần nói điều mình muốn.”

#### END_E02 · E02 – Tôi đã nhận ra mình cần gì *(tổng kết theo history, không thắng/thua)*

E02-01  |  6s  Montage 6s: ví, ghi chú, bản phác hoặc đồng hồ từ clip Q đã chọn; không dựng như thất bại.

E02-02  |  6s  MCU 6s: An thả lỏng, VO: “Có lúc mình chọn im lặng. Giờ mình hiểu mình hơn một chút.”

#### END_E03 · E03 – Tôi đã chọn nhịp độ của mình *(tổng kết theo history, không thắng/thua)*

E03-01  |  6s  Montage 6s: đặt đồ xuống, ghi lịch, nhắn riêng, hoặc rời quán từ clip R đã chọn.

E03-02  |  6s  MCU 6s: An gật nhẹ. VO: “Mình có quyền từ chối, chuẩn bị và thử lại khi sẵn sàng.”

#### Màn hình cuối dùng chung & lượt chơi mẫu

Màn hình cuối dùng chung: “Tôi dám một lần nhỏ hôm nay. Còn bạn, bạn dám không?” Kèm nhật ký 18 tình huống, lựa chọn chơi lại hoặc chọn phần khác. Không có nhãn thắng/thua.

Lượt chơi mẫu toàn series

1.1A → 1.2B → 1.3C → 2.1A → 2.2C → 2.3B → 3.1C → 3.2A → 3.3B → 4.1C → 4.2A → 4.3C → 5.1C → 5.2A → 5.3C → 6.1C → 6.2A → 6.3C. Tổng L=6, Q=3, R=9 → E03. Nếu chỉ chơi phần 6, tính 3 tình huống tương ứng. Montage dùng đúng clip đã chọn; không có clip tưởng tượng phát sinh.

Sản xuất: đã viết toàn bộ lựa chọn cố định và shot list; chưa tạo ảnh reference, video AI, prompt riêng hoặc engine tương tác.

---

## PHỤ LỤC SẢN XUẤT (bản gốc)

FILE 06 / PHẦN 6 • HỒ SƠ SẢN XUẤT

TÔI DÁM  
BẠN DÁM KHÔNG?

PHẦN 06 • RA NGOÀI MỘT MÌNH

3 tập phim ngắn • 9 nhánh lựa chọn • 39 shot cơ sở + 6 shot kết thúc series

Danh mục tập phim

Tập 16 / C6.1 • Đi ăn một mình | 13 shot

Tập 17 / C6.2 • Nhờ người lạ chụp ảnh | 13 shot

Tập 18 / C6.3 • Đi xem phim một mình | 13 shot

Cách phát hành

4 shot chung (22 giây) → 3 nút chọn → 3 shot nhánh (18 giây) → recap hoặc tập kế. 40 giây/tập, 2 phút/phần, chưa tính UI. Từng tập xem độc lập được; không cần quay 27 tuyến đầy đủ.

Trạng thái mặc định

An có ngày nghỉ, không có bạn đi cùng; chưa mua bữa trưa, chưa chụp ảnh hoặc mua vé. Ngân sách không lấy từ phần đi chợ.

Sáng tác bổ sung theo hai chủ đề đã duyệt; giữ nguyên nhận diện và quy chuẩn từ Master Bible.

01 / CẤU TRÚC

Thiết kế tương tác và sản xuất

Trình tự: 1.1 → 1.2 → 1.3 → 2.1 → 2.2 → 2.3 → 3.1 → 3.2 → 3.3 → 4.1 → 4.2 → 4.3 → 5.1 → 5.2 → 5.3 → 6.1 → 6.2 → 6.3 → tổng kết. Mỗi tình huống có 4 shot mở chung, 3 nút A/B/C, mỗi nhánh có 3 shot riêng và một thông điệp. Không lặp 3^18 tuyến phim đầy đủ: các nhánh hội tụ ở tình huống kế tiếp, mang trạng thái theo. Người chơi có thể chơi từng phần riêng hoặc toàn bộ series.

Quy tắc trạng thái

Lưu history[scene] = A/B/C hoặc hành động tự nhập, số lần lên tiếng (L), quan sát/chọn im lặng (Q), giữ ranh giới hoặc chuẩn bị (R), ngân sách chợ, đồ đã mua, việc đã nhận và thời hạn, cách chia bài nhóm, quán ăn và chi phí, giờ về, chat Huy, trạng thái cuộc hẹn, phản hồi Nam, kiểu bữa trưa, ảnh và vé rạp. A/B/C không phải thứ hạng. “+1 điểm dám” ở 1.1A giữ từ bản gốc, dùng như dấu mốc riêng, không trừ điểm người chọn B. Các nhánh khác lưu dấu mốc tương ứng, không xếp hạng người chơi.

Mỗi phần kết bằng một recap UI gồm ba hành động đã chọn, một lợi ích và một đánh đổi; cho xem lại cảnh nếu muốn. Hành động tự nhập được kiểm tra tính hợp lý trong bối cảnh, ghi lại trạng thái và trả kết quả bằng lời thoại/VO văn bản; dùng clip gần nhất nếu khớp, nếu không thì dùng khung giữ trung tính + chữ. Không tuyên bố có video riêng cho mọi hành động tự do.

Quy chuẩn hình ảnh và âm thanh

Đề xuất live-action điện ảnh hiện đại, dọc 9:16, 1080 × 1920, 24fps, màu trung thực, độ tương phản vừa, nét mặt tự nhiên. WS = toàn cảnh; MS = trung cảnh; MCU = cận vừa; CU = cận; ECU = đặc tả; 2S = hai người. Trục 180° khóa theo từng set. Lời thoại tiếng Việt; VO nội tâm không làm môi chuyển động. Thoại chỉ một người mỗi shot trừ đối đáp rõ; chèn chữ/menu/UI bằng hậu kỳ. Nhạc nhẹ, âm thanh môi trường và khoảng lặng; không dùng tiếng cười chế giễu.

Thời lượng dự kiến

Shot chung 5/6/6/5 giây; mỗi nhánh 7/6/5 giây. 18 cảnh × 40 giây + 12 giây kết = 12 phút 12 giây/lượt, chưa tính chọn và recap. Tổng footage cơ sở 240 shot = 23 phút 24 giây (234 shot tình huống + 6 shot kết). Biến thể 4.2–4.3 có thể thêm 52 shot; tổng 292 nếu quay lại toàn bộ biến thể, chưa tính retake. Overlay tưởng tượng ghép trong shot, không tính clip riêng. Thoại dài có thể nới hoặc tách khi thu âm.

Mỗi đoạn clip: giữ người, tóc, trang phục, tỷ lệ, vị trí tay và đạo cụ; không tự đổi hướng ánh sáng, sinh chữ, tăng số đồ vật hoặc thay đổi khuôn mặt.

03 / HỒ SƠ BỐI CẢNH

Phần 06 • RA NGOÀI MỘT MÌNH

BG-O01 • Nhà hàng

12:00 thứ Bảy, phòng 8 × 6 m, tường kem, gạch xám nhạt, cửa kính trước trái, quầy Mạnh ngay phải, bàn đôi 60 × 60 cm ở giữa, quầy cửa sổ sâu 40 cm bên trái có ghế cao. Ánh ngày 5000K từ trái, đèn thả vàng nhẹ; khách nền nói nhỏ, không nhìn máy. An vào từ trái; A ngồi bàn đôi, B nhận đồ quầy, C ngồi cửa sổ, giữ đúng variant.

BG-O02 • Quảng trường

15:30, sân lát đá 18 × 12 m, bồn cây tròn Ø2 m ở phải, bậc thấp/ghế rộng ở trái, tường gạch và cây phía xa, lối đi công cộng thông thoáng. An trái, Ngọc phải, cách máy 2–3 m khi chụp. Nắng tản qua mây, tông xanh lá/xanh dương; 35 mm ngang tầm mắt. Nhánh B đặt điện thoại trên ghế thấp sát tay, không chắn đường. Không dùng biển địa danh thật.

BG-O03 • Sảnh rạp phim

18:15, sảnh 10 × 7 m, sàn đá xám, vách xanh than, quầy vé 3 × 0,7 m bên phải, tủ bỏng ngô sau phải, cửa phòng chiếu xa trái, poster phim hư cấu. Ánh LED trắng ấm và điểm cam, không nhấp nháy. An trái quầy, Tiến phải, màn ghế hướng máy để ghép UI; lối về phía trái tiền cảnh.

BG-O04 • Phòng chiếu

19:00, phòng 9 × 12 m, ghế vải xanh đậm 8 hàng, lối đi trái, màn trắng ngoài khung hình phía trước, đèn chân ghế cam mờ. An ngồi E5 nhánh A hoặc F1 sát lối đi nhánh C; P39 bỏng ngô trên đùi, P40 cốc trong hộc phải. Ánh màn xanh nhạt trên mặt, không dùng nội dung phim có bản quyền. Máy nhìn chếch 30° từ phía trước ghế; không quay màn hình phim.

Tạo master wide nền trống, bản blocking, cận vật liệu, plate chữ/UI. Giữ hướng nguồn sáng và trục 180°; không tạo chữ bằng video AI.

04 / DANH MỤC ĐẠO CỤ

Phần 06 • Asset sử dụng

P36 • Menu và khay cơm  Menu bìa xanh than A5, suất cơm 65.000đ; khay gỗ 30 × 22 cm, đĩa sứ trắng Ø22 cm, cơm, rau, thịt, cốc nước; bản nguyên/ăn dở, hoặc hộp kraft 18 × 12 × 6 cm đóng trong túi giấy.

P37 • UI camera  Dùng P13, viewfinder 9:16, nút chụp trắng, hẹn giờ 10 giây; ảnh lỗi cắt đầu/mất nền, ảnh thành công, album riêng; không giả tạo màn hình vật lý.

P38 • Vé rạp  Vé giấy 6 × 14 cm trắng cam, phim hư cấu “Một Ngày Nắng”, suất 19:00, ghế E5 hoặc F1, 90.000đ; mã giả không quét được. B không có vé.

P39 • Hộp bỏng ngô  Hộp giấy sọc kem/cam cao 18 cm, miệng 14 cm, bỏng vàng nhạt, bản đầy/ăn dở; chỉ A/C có; không logo.

P40 • Cốc nước rạp  Cốc giấy xanh than 500 ml, nắp trắng Ø9 cm, ống hút giấy; đặt hộc tay phải ghế, bản đầy/đã uống.

P41 • Túi canvas An  Túi canvas be 32 × 36 cm, quai 55 cm, đường may kem, không chữ; vai trái khi đi, đặt cạnh ghế khi ngồi, mang theo lúc rời.

P42 • UI ghế và lịch chiếu  Màn quầy 21 inch, sơ đồ hàng A–H, E5/F1 còn trống, suất cuối 19:00; A E5, C F1, B không thanh toán. Chữ và mã ghế ghép hậu kỳ.

P13 và P27 giữ đúng bản gốc; P29/P37/P42 là lớp UI, không phải điện thoại mới. Reference: chính diện, 3/4, mặt sau, đặc tả chất liệu và trạng thái; nền trắng hoặc trong suốt.

### Ghi chú lệch chuẩn

* Chuyển 1:1, không thêm cờ, kết hay lời thoại. Dòng tiêu đề trang `05 / KỊCH BẢN • PHẦN 6` lặp lại ở đầu mỗi tập được bỏ; phần mở đầu, cấu trúc, bối cảnh, đạo cụ chuyển xuống phụ lục này.
* Các lựa chọn A/B/C hội tụ ở tập kế (đúng thiết kế bản gốc), nên công cụ kiểm tra có thể báo chúng là lựa chọn "chỉ mang trạng thái".
* Nhãn nút trong sơ đồ (Nhánh 1A…, Kiểm tra L/Q/R) là nhãn trang duyệt đặt; mã tập, shot, thoại giữ nguyên.

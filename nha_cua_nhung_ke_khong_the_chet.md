# KỊCH BẢN PHÂN NHÁNH — NHÀ CỦA NHỮNG KẺ KHÔNG THỂ CHẾT

> Nguồn: `C:\Users\dan-ryu\kich_ban_ai_ma\Nha_Cua_Nhung_Ke_Khong_The_Chet\00_Tong_Quan_va_Tham_Chieu.docx` (bản 4 phần, ~16 phút mỗi lượt, phát triển từ `Nhà của những kẻ không thể chết.docx`). Trang hiển thị bản **kịch bản game GM45** đã compile, chia 3 phần theo 3 nhánh (Phần 1 chung nằm trong Phần 1). Danh sách shot chi tiết bản phim, ref và keyframe mong đợi nằm trong các file docx 01–07 cùng thư mục nguồn.

| Thẻ tập | |
|---|---|
| Thị trường | Sài Gòn ven sông, Việt Nam · tiếng Việt · live-action 9:16 (giữ bối cảnh bản địa theo bản gốc) |
| Thể loại · cơ chế | Fantasy đô thị – Thriller siêu nhiên – Drama tâm lý · Short film tương tác 4 phần (Phần 1 chung → Phần 2 theo Lựa chọn 1 → Phần 3 → Phần 4 kết thúc), mỗi phần ~4–4:30, kết ở một nút lựa chọn · *Hợp ước máu*: năm người mang sức mạnh bị khóa trong nhà, đồng hồ cát chảy nhanh dần, mỗi người đều có lý do phản bội |
| Chế độ trạng thái | free · 1 cờ: Lựa chọn 2/4/6 dẫn vào cảnh mở đầu biến thể rồi hội tụ; cờ `tang_hinh` quyết định 7B đi thẳng hay qua `S04_3B_MAU` |
| Bối cảnh chính | A: Phòng khách Nhà Trúc (vòng tròn máu 3m, 5 ghế hình sao, đồng hồ cát) · B: Cầu thang lim + hành lang tầng 2 · C: Các phòng riêng (An, Trúc, Linh, Khôi) · D: Không gian trong gương (ký ức tông đồng) · Phụ: tiền sảnh, hầm dưới gầm cầu thang (3B), hồi tưởng 1968, sân trước lúc bình minh |
| Nhân vật | `an_le` Lê Hoàng An (24, người chơi, Hấp Thụ; hoodie xám đậm, chân đất, **bớt giọt nước cổ tay trái**) · `truc` Ông Trúc (317 tuổi, bề ngoài 58–60, Bất Tử; **mắt xám bạc**, áo dài cách tân xám chì) · `linh` Linh (22, kiếp 9, Chuyển Sinh; váy sơ mi trắng, **bớt lưỡi liềm sau gáy**, dây chuyền đá mặt trăng) · `khoi` Khôi (29, Tàng Hình 23 phút; áo thun đen, **xăm con mắt sau gáy**) · `yen` Yến (27, Xâm Nhập Giấc Mơ; nằm giữa vòng tròn, chưa chết hẳn) · `bong_linh6` "Người thứ sáu" (mảnh linh hồn Linh kiếp 6 kẹt trong gương) |
| Cờ là gì? | `tang_hinh` (TÀNG HÌNH): An đang mang sức tàng hình chép từ Khôi. Đặt ở **6B**; đọc ở **7B** (có cờ → `END_3B`; chưa có → cảnh `S04_3B_MAU` An chạm máu Khôi rồi `END_3B`). |
| Kết cục | `END_1A` Sự Thật Từ Người Chết · `END_1B` Hấp Thụ Quá Đà · `END_1C` Bị Ký Ức Nuốt Chửng · `END_2A1` Ông Được Nghỉ · `END_2A2` Kết Án Ba Trăm Năm · `END_2B` Khôi Là Kẻ Phản Bội · `END_2C` Không Ai Trong Sạch · `END_3A` Liên Minh Tàng Hình (True) · `END_3B` Một Mình Trong Bóng Tối · `END_3C` Kẻ Thống Trị Mới · `END_3D` Hy Sinh Vì Tình (★ bản tuyến tính) |

### Tổng quan
* Thể loại: Fantasy đô thị – Thriller siêu nhiên – Drama tâm lý.
* Thời lượng mỗi lượt xem: khoảng 15:30–17:00 tùy nhánh, nằm trong khung 15–22 phút của bản gốc.
* Cấu trúc 4 phần. Mỗi phần kết thúc ở một nút lựa chọn (cliffhanger), nên có thể đăng thành series hoặc ghép thành một phim tương tác liền mạch.
* Ý nghĩa tên phim: không ai trong nhà "chết được" đúng nghĩa. Ông Trúc bất tử. Linh chết rồi lại sinh. Yến nằm như xác nhưng chưa chết. Một mảnh linh hồn kiếp thứ sáu của Linh bị kẹt trong gương vì dính máu bất tử. Các thế hệ trước bị giữ lại dưới sàn nhà, không bao giờ được rời đi. Kết thúc nào cũng trả lời câu hỏi: ai trong nhà này cuối cùng được chết, và ai phải tiếp tục sống.
* Nút lựa chọn: đếm ngược 10 giây. Hết giờ thì mặc định chọn phương án đầu tiên.
* Thị trường và hình ảnh: giữ bối cảnh Việt Nam (Sài Gòn ven sông, mưa) và tên tiếng Việt như bản gốc, vì truyện dựa vào chất liệu bản địa (áo dài cách tân, thuốc bắc, bàn thờ, nhà Pháp cổ 1927). Phong cách live-action như người thật, khung dọc 9:16. Gương mặt người phải ra nét người Việt (Kinh), da Đông Nam Á.
* Bản tuyến tính đề xuất (phim không tương tác, khoảng 15:30): Phần 1 → Phần 2-3 → Phần 3-3 (mở đầu biến thể A) → Kết thúc 3D "Hy sinh vì tình" ★.

| Phần | Tên | Thời gian trong truyện | Thời lượng | Số phiên bản | File |
|---|---|---|---|---|---|
| Phần 1 | "01:17" (chung) | 01:17 → 01:31 | ~4:30 | 1 | 01_Phan1_0117 |
| Phần 2 | Theo Lựa chọn 1: Ký ức cuối / Dao bạc / Trong bóng tối | 01:31 → 01:50 | ~4:00 | 3 | 02, 03, 04 |
| Phần 3 | Theo Lựa chọn 2: Người thứ sáu / Lỗ thủng / Kiếp thứ sáu | 01:50 → gần cạn cát | ~4:30 (1:20 mở đầu biến thể + 3:10 phần chung) | 3 (mỗi phần 3 mở đầu biến thể) | 02, 03, 04 |
| Phần 4 | Kết thúc | đến bình minh + hậu truyện | 3:00–4:30 | 10 (2A có 2 kết phụ) | 05, 06, 07 |

Thời gian trong truyện không chạy thật. Đồng hồ cát là "đồng hồ" của phim: cuối mỗi phần luôn có một shot cận đồng hồ cát cho thấy lượng cát còn lại (xem P06 ở mục 6).

### Sự thật phía sau (cho biên kịch — người chơi lần ra dần)
Mỗi nhánh hé lộ một lớp. Các kết thúc không mâu thuẫn nhau vì chúng chỉ là những lớp khác nhau của cùng một sự thật.

1. Hợp Ước (1927). Ông Trúc xây Nhà Trúc và lập Hợp Ước Máu để che chở những người mang sức mạnh. Phong ấn giấu họ khỏi thế giới bên ngoài, và Đêm Cân Bằng hằng tháng giữ cho sức mạnh không thiêu chính người mang nó. Có một điều khoản ẩn ở trang cuối sách mà chỉ ông biết: mỗi Đêm Cân Bằng, mỗi thành viên góp một phần sinh lực cho "trụ cột", tức Người Bất Tử. Ngôi nhà nuôi sự bất tử của ông bằng tuổi thọ của những người khác.
2. Hai thế hệ bị giết. Thế hệ thứ nhất (1927–1945) phát hiện điều khoản ẩn và muốn rời đi, nên ông Trúc giết họ. Thế hệ thứ hai (1950–1968), trong đó có Linh ở kiếp thứ 6, bỏ phiếu "thu hồi" sự sống của ông, và Hợp Ước chọn Linh kiếp 6 cầm Dao Bạc. Năm 1968, cô đâm ông trong phòng khách. Lưỡi dao lệch tim đúng một đốt ngón tay, để lại vết sẹo ngay cạnh tim. Đang hấp hối, ông kích hoạt điều khoản ẩn và rút cạn sinh lực của cả thế hệ thứ hai để hồi sinh. Xác họ được giấu trong hầm dưới gầm cầu thang (L09). Linh kiếp 6 chết theo.
3. "Người thứ sáu". Lúc đâm, Linh kiếp 6 bị máu bất tử của ông Trúc bắn lên mặt. Một mảnh linh hồn cô vì thế không chết được và bị kẹt trong Gương Ký Ức (tấm gương nằm trong phòng khách đêm đó). Mảnh này gắn vào máu ông Trúc: nó sống nhờ sự bất tử của ông và muốn có lại một cơ thể. Cơ thể hợp nhất với nó là cơ thể Linh hiện tại (kiếp 9). Đây là "bóng đen thứ sáu" (C06). Gương lưu lạc qua nhiều đời chủ rồi về lại tay Linh ở kiếp 8. Cô giữ nó như một vật kỷ niệm mà chính mình không hiểu vì sao.
4. Lỗ thủng: An. An vào nhà 3 tháng trước. Linh thường gặp ác mộng và khóc. Nhiều đêm An lau nước mắt cho cô bằng ngón tay, và mỗi lần như vậy vết bớt ở cổ tay trái An nhói sáng rất nhẹ. Anh tưởng đó chỉ là phản ứng vô hại. Thật ra anh đã hấp thụ từng chút sức mạnh chuyển sinh của Linh, và theo bí mật của sức mạnh hấp thụ, hấp thụ lặp lại nhiều lần sẽ dần đánh cắp vĩnh viễn. Điểm neo linh hồn của Linh yếu đi, mảnh kiếp 6 trong gương bắt đầu trỗi dậy và hút sự bất tử của ông Trúc. Ông bắt đầu già đi từ vài tuần trước.
5. Ông Trúc biết, và để yên. Từ tuần thứ hai sau khi An đến, ông đã nhận ra. Ông không ngăn, vì sau 317 năm ông muốn được chết một cách hợp lệ: bằng Dao Bạc trong tay người có máu hợp ước, hoặc khi tất cả thành viên cùng đồng ý thu hồi. Ông để giá dao không khóa và để mọi chuyện tự trượt về phía đó.
6. Kế hoạch của Yến và Khôi. Nhiều tuần nay, khi đi vào giấc mơ của Linh, Yến thấy một người phụ nữ mặc áo dài đứng sau lưng Linh. Trong một giấc mơ, Yến còn thấy mảnh ký ức năm 1968: ông Trúc kéo những thi thể xuống gầm cầu thang. Vì nghi ông Trúc, Yến chỉ kể với Khôi. Hai người lên kế hoạch cho đêm nay. Theo nghi lễ, Yến đi qua giấc mơ của từng người. Cô sẽ mượn gương của Linh, ngồi trong vòng tròn máu để kéo "người phụ nữ" ra khỏi gương, và Khôi tàng hình đứng chờ sẵn với Dao Bạc, thứ duy nhất được rèn cho Hợp Ước.
7. Bí mật riêng của Khôi (chỉ lộ hẳn ở KT 2B; các nhánh khác chỉ để lại dấu vết). Qua Yến, Khôi biết điều khoản: khi Người Bất Tử chết dưới Dao Bạc, sự bất tử chảy sang người có máu hợp ước chạm vào máu tim ông đầu tiên. Khôi muốn có sự bất tử đó để giữ Linh ở mọi kiếp và để thôi làm một bóng ma. Lúc 01:15 anh cố tình dùng bàn chân trần quệt vỡ một góc vòng tròn để ông Trúc yếu hẳn. Anh không lường được rằng lúc đó Yến đang nửa người trong gương. Vòng tròn vỡ làm Yến hét lên và linh hồn cô bị kẹt lại, gương nứt toác, người phụ nữ bước ra, giật Dao Bạc khỏi tay Khôi như thể dao vốn là của cô, đâm vào bụng anh rồi tan vào gáy Linh qua vết bớt lưỡi liềm. Khôi giành lại dao và chạy lên lầu trong trạng thái tàng hình.
8. Bốn tiếng tàng hình của Khôi. Từ 21:17, Khôi bám theo ông Trúc để kiểm chứng lời Yến. Anh không tàng hình liền 4 tiếng (giới hạn là 23 phút). Anh tàng hình theo chu kỳ 23 phút, rồi về phòng hiện hình hồi sức 10 phút, cứ thế lặp lại. Đến 01:17 cơ thể anh đã quá tải, các đường gân xanh nhạt nổi dọc hai cánh tay.
9. Đêm Cân Bằng tối nay. Lúc 00:00 cả năm người nhỏ máu vào vòng tròn, chạm tay mở Sách Hợp Ước (sách mở được vì có ít nhất 3 người chạm cùng lúc, và mở suốt khi cát còn chảy), rồi lật đồng hồ cát. Theo nghi lễ, mọi người về phòng ngủ để Yến đi qua giấc mơ của họ. Ông Trúc thiền trong phòng mình. Bình thường cát chảy từ 00:00 đến rạng sáng, nhưng vì Hợp Ước đang rò, đến 01:17 cát đã chảy một nửa và càng lúc càng nhanh. Ở mọi Phần, cát chảy nhanh hơn mỗi khi sức mạnh bị dùng hoặc máu rơi.

### Các xử lý để cốt truyện khớp logic (không đổi thiết lập)
1. Khôi "tàng hình 4 tiếng" so với giới hạn 23 phút: anh tàng hình theo chu kỳ 23 phút, hiện hình 10 phút, lặp lại (mục 2.8). Gân xanh trên tay là dấu hiệu quá tải.
2. Luật phong ấn "mở khi nghi lễ hoàn thành hoặc có người chết" được làm rõ trong sách: "…hoặc khi máu của một sinh mạng đổ trọn trong vòng tròn." Yến nằm trong vòng tròn mà cửa vẫn khóa, và đó là manh mối đầu tiên cho thấy cô chưa chết. Ở KT 2B, Khôi chết bên ngoài vòng tròn nên cửa vẫn chưa mở, đúng như bản gốc.
3. Đồng hồ cát chảy một nửa lúc 01:17 là bất thường: cát chảy nhanh vì Hợp Ước đang rò. Chi tiết này tạo đồng hồ đếm ngược cho phim.
4. Gương Ký Ức là đồ trong phòng Linh, nhưng đêm nay nằm ở mép vòng tròn trong phòng khách vì Yến mượn để làm nghi thức.
5. Sách Hợp Ước "nằm mở" dù cần 3 người chạm: sách được 5 người mở lúc 00:00 và mở suốt khi cát còn chảy. Muốn đọc trang khác hoặc đóng sách vẫn cần 3 bàn tay.
6. Khôi nói "Tao cố dừng cô ấy": mọi người tưởng "cô ấy" là Yến, nhưng anh nói về người phụ nữ bước ra từ gương.
7. Linh kiếp 6 từng đâm ông Trúc mà ông vẫn sống: lưỡi dao lệch tim một đốt ngón tay, ông hồi sinh bằng cách rút sinh lực thế hệ thứ hai. Vết sẹo cạnh tim là bằng chứng.
8. "Phiên bản khác của Linh tồn tại đồng thời" chính là mảnh kiếp 6 trong gương (C06).
9. Mỗi nhân vật đều có động cơ phản bội (đúng ghi chú đạo diễn bản gốc), và các động cơ đó chồng lên nhau thay vì loại trừ nhau. Khôi phá vòng tròn. Ông Trúc để mọi thứ xảy ra. Linh biết "nó" đang ở trong mình mà im lặng. An là lỗ thủng mà không biết.
10. Lời Yến "Đừng tin người còn sống… tin người đã chết" có nghĩa kép. "Người đã chết" vừa là Yến (cơ thể như đã chết, nên hãy tin lời cô) vừa là những người đã chết dưới sàn nhà (sự thật nằm ở họ).
11. An và Khôi đều đi chân đất, còn Linh đi tất, ông Trúc đi dép gỗ, nên nửa dấu chân trần to ở góc vòng tròn có thể là của An hoặc Khôi. Chi tiết này là nguồn nghi ngờ cho cả hai.
12. Ông Trúc "già đi rõ rệt": ông vốn trông 58–60 tuổi, nhưng đêm nay già thêm theo từng nấc (ref C02_TRUC_AGE1, AGE2). Mỗi lần cát chảy nhanh, nếp nhăn sâu thêm.
13. Hầm bí mật (KT 3B) được gieo sớm: ở Phần 2-3 Khôi kể ông Trúc xuống gầm cầu thang mỗi Đêm Cân Bằng, ở Phần 3-1 và 3-3 ông Trúc nói "những người khác thì chết" và "dưới sàn là những người từng ngồi trên năm chiếc ghế này".
14. KT 3C "chỉ còn bạn và Ông Trúc": Yến chết thật trong vòng tròn nên cửa mở, Khôi và Linh đã mất sức mạnh và rời đi. Bình minh chỉ còn hai người.
15. Bản gốc không ghi trang phục của Yến. Đề xuất: áo len mỏng cổ tròn màu kem, chân váy dài vải mềm màu nâu đất, chân trần (xem C05). Cần người duyệt chốt.
16. Bản gốc chỉ có chữ "bóng đen". Bản này phát triển thành C06: dáng người Linh, tóc dài ướt, áo dài cổ cao kiểu năm 1960, gương mặt chìm trong bóng tối.

### Khóa thiết lập nhân vật & ref
Ref nhân vật: mỗi nhân vật cần một bảng gồm mặt chính diện, nghiêng 3/4, toàn thân trước, sau và nghiêng, nền trung tính, ánh sáng dịu, đúng trang phục. Các trạng thái (STATE) là bản chỉnh từ ref gốc, giữ nguyên mặt và trang phục.

| Mã ref | Nhân vật / trạng thái | Chi tiết khóa (nguyên văn bản gốc) | Mong đợi khi tạo ref |
|---|---|---|---|
| C01_AN | Lê Hoàng An (24) – người chơi | Cao 1m76, thân hình mảnh nhưng săn chắc, vai hơi hẹp. Da trắng ngà, hơi xanh dưới ánh đèn vì thiếu ngủ. Tóc đen dài ngang vai thường buộc thấp hoặc xõa rối. Mắt một mí màu nâu đen, nhìn sâu và hay quan sát. Vết bớt hình giọt nước nhỏ ở cổ tay trái. Áo hoodie xám đậm oversized, bên trong áo thun trắng cũ, quần jogger đen, chân đất. | Nam thanh niên Việt điển trai kiểu trầm lặng, quầng mắt nhẹ, tóc ngang vai buộc thấp lỏng (vài lọn xõa). Hoodie rộng vừa phải, cổ áo thun trắng lộ ra. Có một shot cận cổ tay trái thấy rõ vết bớt giọt nước màu nâu nhạt. |
| C01_AN_GLOW | An – đang dùng sức mạnh | Vết bớt phát sáng tím nhạt, mạch máu quanh cổ tay nổi rõ. | Giữ nguyên ref gốc, cận tay và mặt: ánh tím hắt lên cằm, gân tím mảnh lan 5–8cm quanh cổ tay. |
| C01_AN_DRAIN | An – suy kiệt sau hấp thụ | Hậu quả: suy kiệt nặng, mũi chảy máu (Nhánh 1). | Da xám hơn, môi nhợt, mồ hôi lạnh ở thái dương, một vệt máu mũi khô từ lỗ mũi trái xuống môi trên. Dùng từ Phần 2-1 trở đi ở Nhánh 1, và sau mỗi lần hấp thụ ở nhánh khác. |
| C02_TRUC | Ông Trúc – Người Bất Tử (bề ngoài 58–60) | Cao 1m80, lưng thẳng. Tóc bạc trắng dài buộc búi thấp phía sau, vài sợi xõa trước trán. Mặt khắc khổ, gò má cao, mắt xám nhạt gần như bạc. Da nhiều vết sẹo cũ bạc màu. Bàn tay lớn, đốt ngón gân guốc, hay xoa vào nhau. Áo dài cách tân xám chì, áo lót đen, quần vải mềm, dép gỗ. | Người đàn ông Việt cao, đứng thẳng, uy nghi và mệt mỏi. Mắt màu bạc nhạt phải thấy rõ ở cận cảnh. Thêm một shot riêng vết sẹo dọc cạnh tim (lộ khi mở cổ áo). |
| C02_TRUC_AGE1 | Ông Trúc – già nấc 1 (~70) | Đêm nay sức mạnh bất tử bị rút cạn bất thường. | Nếp nhăn sâu, đồi mồi trên mu bàn tay, tay run, vai hơi chùng. Mặt và trang phục giữ nguyên. Dùng từ giữa Phần 1. |
| C02_TRUC_AGE2 | Ông Trúc – già nấc 2 (~85) | (phát triển) | Gầy rộc, tóc thưa, mắt bạc đục hơn. Dùng ở cuối Phần 3 và các kết thúc. |
| C02_TRUC_AGE3 | Ông Trúc – già nấc 3 (~95, chỉ KT 2A-2) | (phát triển) | Già hơn AGE2: da mỏng sát xương, lưng còng nhẹ, mắt bạc gần như trắng đục. Dùng ở KT 2A-2 khi ông bị buộc sống tiếp. |
| C03_LINH | Linh – Người Chuyển Sinh (22, kiếp 9) | Cao 1m63, mảnh mai, xương quai xanh lộ rõ. Da trắng xanh. Tóc đen dài thẳng, xõa hoặc tết lệch một bên. Mắt to màu nâu hổ phách. Môi nhạt. Vết bớt lưỡi liềm nhỏ sau gáy. Váy sơ mi trắng dài tay, legging đen, tất chân trong nhà. Dây chuyền bạc mỏng mặt đá mặt trăng. | Cô gái Việt rất đẹp: gò má cao, mắt to mi dài, môi đầy nhưng nhạt màu, ánh mắt như người đã sống quá lâu. Đêm nay tóc tết lệch vai phải để lộ gáy. Thêm một shot riêng gáy có bớt lưỡi liềm. |
| C03_LINH_YELLOW | Linh – mắt vàng | Khi nhớ ký ức đau thương, mắt chuyển vàng nhạt vài giây. | Cận mắt và mặt: mống mắt vàng nhạt phát sáng nhẹ, đồng tử co lại. |
| C03_LINH_HAUNTED | Linh – bị chiếm hữu từng phần | (phát triển) | Bớt lưỡi liềm ở gáy ánh lên màu tím đen, gân mảnh sẫm ở hai bên cổ, ánh mắt lúc ngây lúc sắc. Không biến dạng mặt. |
| C04_KHOI | Khôi – Người Tàng Hình (29) | Cao 1m81, săn chắc, cơ bụng rõ. Da ngăm. Tóc húi cua, hơi bạc hai bên thái dương. Mặt góc cạnh, hàm vuông, khó đoán. Hình xăm con mắt nhỏ sau gáy. Áo thun đen cổ tròn, quần cargo tối màu, chân đất. | Đàn ông Việt da ngăm, rắn rỏi, ánh mắt sắc lạnh. Thêm một shot riêng gáy có hình xăm con mắt. |
| C04_KHOI_WOUND | Khôi – bị thương | Giấu vết thương do dao bạc ở bụng. | Máu thấm loang qua áo thun đen ở bụng bên trái (đen bóng ướt, mép đỏ sẫm), tay ôm bụng, mặt tái. |
| C04_KHOI_VEINS | Khôi – sắp hết giờ tàng hình | Da xuất hiện đường gân xanh nhạt chạy dọc cánh tay. | Gân xanh nhạt phát sáng mờ chạy từ cổ tay lên bắp tay. Dùng kèm WOUND. |
| FX_TANGHINH | Hiệu ứng tàng hình (Khôi hoặc An) | Vẫn để lại hơi thở và nhiệt độ nhẹ. | Không thấy người. Chỉ có hơi thở trắng lơ lửng ngang đầu, không khí méo nhẹ, dấu chân ẩm hoặc máu xuất hiện trên sàn, ánh nến nghiêng. Lúc hiện hình thì thân hình hiện dần từ trong ra như sương tan. |
| C05_YEN_XAC | Yến – nằm giữa vòng tròn | Cao 1m68, đầy đặn vừa phải. Tóc ngắn ngang vai nhuộm nâu đỏ. Da trắng hồng. Khuyên bạc tai trái. Nằm ngửa, mắt mở, miệng hơi mỉm cười. Trang phục (đề xuất, bản gốc chưa ghi): áo len mỏng cổ tròn màu kem, chân váy dài vải mềm nâu đất, chân trần. | Phụ nữ Việt xinh, mặt bình yên kỳ lạ. Mắt mở nhìn trần, môi cong nhẹ, da chưa tím tái (còn hồng nhẹ, gợi ý chưa chết). Vệt máu ướt nhỏ ở cổ bên trái. |
| C05_YEN_SONG | Yến – còn sống (trong ký ức / khi tỉnh lại) | Mắt cười khi còn sống. | Cùng trang phục, ngồi xếp bằng, mắt cười, đôi lúc chạm khuyên tai trái (thói quen). |
| C06_BONG_LINH6 | "Người thứ sáu" – mảnh linh hồn Linh kiếp 6 | (phát triển từ "bóng đen" của bản gốc) | Dáng người giống hệt Linh, tóc đen dài ướt xõa, áo dài cổ cao màu tối hoa văn chìm kiểu 1960. Mặt chìm trong bóng, chỉ lộ cằm và đôi mắt vàng mờ. Viền thân như mực loang trong nước. Không ra ma kinh dị kiểu máu me. |
| C07_LINH6_1968 | Linh kiếp 6 – hồi tưởng 1968, rõ mặt | (phát triển) | Gương mặt Linh, tóc búi kiểu 1960, áo dài cổ cao màu sáng hoa nhỏ. Ánh sáng ấm, có hạt phim. |
| X01_THEHE_CU | Hài cốt các thế hệ trước (chỉ KT 3B) | Xác của các thành viên thế hệ trước. | Hài cốt khô ngồi hoặc nằm dựa tường, áo quần 1940 và 1960 đã bạc màu, lòng bàn tay mỗi người còn vết sẹo ký máu. Không máu me, không dòi bọ: lạnh, buồn, như hầm mộ. |

### Khóa đạo cụ & ref
| Mã ref | Đạo cụ / trạng thái | Chi tiết khóa (bản gốc) | Mong đợi khi tạo ref |
|---|---|---|---|
| P01_SACH | Sách Hợp Ước Máu | Bìa da đen dày khoảng 400 trang, khổ lớn. Trang đầu là danh sách tên các thế hệ viết bằng máu khô. Tự khóa, chỉ mở khi ít nhất ba thành viên chạm cùng lúc. Bên trong có nghi thức "Cân Bằng" và điều khoản thu hồi. | Ref gồm: (a) sách mở ở trang danh sách tên, chữ máu khô nâu đỏ, nhiều tên bị gạch; (b) trang nghi thức có hình vòng tròn và ngôi sao năm cánh; (c) trang cuối điều khoản ẩn, chữ máu còn tươi tự hiện; (d) sách bốc cháy (KT 3B). Chữ trên trang để mờ, không đọc rõ, tránh lỗi chữ. |
| P02_DAO | Dao Bạc Hợp Ước | Dao găm dài 22cm, lưỡi bạc nguyên chất. Chuôi làm từ xương thành viên đầu tiên. Lạnh buốt, hơi rung khi gần người có sức mạnh. | Lưỡi bạc sáng lạnh, chuôi xương màu ngà có vân. Thêm trạng thái lưỡi dao đọng sương mỏng (lạnh) và lưỡi dính máu. |
| P03_GIA_DAO | Giá dao trống | "Dao bạc không có trên giá." | Giá gỗ treo tường gần bàn thấp, hai móc đỡ trống, vệt bụi sạch hình con dao còn lộ. |
| P04_VONG_TRON | Vòng Tròn Máu trên sàn | Vẽ bằng máu năm thành viên, đường kính 3 mét. Đêm nay bị phá vỡ ở một góc. Máu còn ướt. | Nét máu rộng 3–4cm trên sàn gỗ sẫm, bóng ướt dưới nến. Ở góc vỡ có một vệt quệt và nửa dấu chân trần to (cỡ chân nam). Thêm trạng thái "vòng tròn được khép lại" (vệt máu mới nối liền góc vỡ). |
| P05_GUONG | Gương Ký Ức của Linh | Gương đồng cổ, khung chạm hình mặt trăng khuyết. Đêm nay bị nứt một đường dài. | Gương cầm tay cỡ khoảng 30cm, mặt đồng phản chiếu ngả vàng mờ, vết nứt chéo từ góc trên xuống. Thêm trạng thái gương vỡ thành mảnh (dùng ở một số kết thúc). |
| P06_DONG_HO_CAT | Đồng hồ cát Đêm Cân Bằng | Lớn, đặt giữa phòng khách, cát đỏ sẫm. Cát chảy hết mà nghi lễ chưa xong thì mọi sức mạnh bị phong ấn 100 năm. | Cao khoảng 60cm, khung gỗ sẫm, đặt trên bàn thấp. Các mức cần ref: 1/2 (cuối Phần 1), 1/3 (cuối Phần 2), 1/6 (cuối Phần 3), vài hạt cuối, và dừng chảy (nghi lễ xong). |
| P07_NEN_DEN | Nến đỏ & đèn dầu | Ánh sáng chỉ từ vài ngọn nến đỏ và một chiếc đèn dầu. | Nến đỏ to chảy sáp quanh vòng tròn, một đèn dầu bóng thủy tinh trên bàn thấp. |
| P08_GHE_SAO | Năm chiếc ghế gỗ cũ | Xếp thành hình ngôi sao quanh vòng tròn. | Ghế tựa gỗ kiểu Đông Dương, sẫm màu, mòn tay vịn. |
| P09_DAY_CHUYEN | Dây chuyền Linh | Bạc mỏng, mặt đá mặt trăng. | Cận cảnh: đá trắng ánh xanh. Thêm trạng thái đá xỉn, nứt (KT 1A, 3B). |
| P10_NHAT_KY | Nhật ký viết tay của các kiếp | Ở phòng Linh. | Chồng sổ nhiều thời kỳ khác nhau (bìa vải, bìa da, sổ học trò), một cuốn mở ở trang năm 1968. Chữ mờ, không đọc rõ. |
| P11_POLAROID | Ảnh polaroid phòng An | Trên tường vài ảnh chụp cùng mọi người. | 5–6 tấm ghim tường; một tấm An đứng cạnh Linh (Linh cười rất khẽ). |
| P12_SEAL | Ánh phong ấn trên cửa và cửa sổ | Ánh sáng đỏ nhạt của phong ấn. | Khe cửa và mép kính viền đỏ nhạt như than hồng, có hoa văn máu mờ chạy theo khung. |

### Khóa bối cảnh & ref
Mỗi bối cảnh cần một plate chính (hướng máy chính), một plate ngược (reverse) cùng một căn phòng nhìn từ phía đối diện, và bản đêm (mặc định) hoặc bình minh nếu có ghi.

| Mã ref | Bối cảnh | Chi tiết khóa (bản gốc) | Mong đợi khi tạo ref |
|---|---|---|---|
| L01_NGOAI_THAT | Ngôi nhà "Nhà Trúc" – ngoại thất | Nhà hai tầng kiểu Pháp cổ xây năm 1927, sâu trong hẻm cụt ven sông Sài Gòn. Tường vàng úa, cửa sổ gỗ chạm khắc, sân trước có cây phượng già. | Đêm mưa như trút, hẻm cụt có dây điện chằng chịt, cổng sắt xếp. Mọi cửa sổ viền đỏ phong ấn. Cần thêm bản L01_BINHMINH: mưa tạnh, ánh xanh sớm, cửa chính mở. |
| L02_PHONG_KHACH | Phòng khách – nơi xảy ra sự việc | Khoảng 40m², sàn gỗ sẫm. Giữa phòng có vòng tròn máu 3m, Yến nằm ngửa giữa vòng. Năm ghế gỗ xếp hình sao. Bàn thấp có Sách Hợp Ước và đồng hồ cát. Sáng từ nến đỏ và đèn dầu. Mưa đập cửa kính. | Plate chính nhìn từ chân cầu thang về phía cửa sổ lớn (mưa, viền đỏ). Plate ngược L02R nhìn từ phía cửa sổ về cầu thang và giá dao. Trần cao, tường gỗ và vôi vàng cũ nhưng sạch, bàn thờ nhỏ trên tường. Cần thêm L02_BINHMINH: ánh sáng xám xanh qua cửa sổ, nến tàn. |
| L03_CAU_THANG | Cầu thang gỗ lim & hành lang tầng 2 | Sàn gỗ lim kêu cót két, trần cao, nhiều phòng nhỏ nối bằng hành lang tối. | Cầu thang lim tay vịn tiện, hành lang dài 4 cửa phòng, cuối hành lang có cửa sổ phát sáng đỏ phong ấn. Gầm cầu thang ở tầng trệt có một tấm ván sàn hơi lệch (gieo cho L09). |
| L04_TIEN_SANH | Tiền sảnh & cửa chính | Cửa chính và mọi cửa sổ tự khóa bằng phong ấn máu. | Cửa gỗ hai cánh chạm khắc, khe cửa và ổ khóa phát sáng đỏ, mưa tạt vào cửa kính bên cạnh. |
| L05_PHONG_AN | Phòng An | Mới dọn, còn hộp carton chưa mở, trên tường vài ảnh polaroid. | Nệm thấp, 3–4 thùng carton, đèn dầu nhỏ đã tắt, ảnh polaroid ghim tường, cửa sổ gỗ viền đỏ. |
| L06_PHONG_TRUC | Phòng Ông Trúc | Tối giản, bàn thờ nhỏ, nhiều sách cũ, mùi đàn hương. | Bồ đoàn thiền, khói nhang mảnh, kệ sách cũ chạm trần. |
| L07_PHONG_LINH | Phòng Linh | Nhiều gương nhỏ, nhật ký viết tay của các kiếp, ánh sáng dịu. | Hàng chục gương nhỏ trên tường (một chỗ trống hình gương đồng đã bị mượn), bàn chất nhật ký, nến nhỏ. |
| L08_PHONG_KHOI | Phòng Khôi | Gần như trống, chỉ có nệm và một chiếc gương để kiểm tra khi hiện hình. | Nệm trên sàn có vệt máu, một gương đứng cao dựa tường, sàn trống. |
| L09_HAM_DUOI_SAN | Hầm dưới gầm cầu thang (phát triển, KT 3B) | Phòng bí mật dưới sàn nhà, chứa xác các thế hệ trước. | Hầm gạch thấp, thang gỗ dựng đứng, hài cốt dựa tường, một bức tường khắc tên như trang đầu sách (bị gạch). Ánh sáng chỉ từ đèn dầu An mang xuống. |
| L10_TRONG_GUONG | Không gian ký ức / giấc mơ trong gương (phát triển) | Ký ức của Yến, giấc mơ, "giữa hai thế giới". | Phòng khách L02 phiên bản tông đồng, không mưa, mặt sàn như mặt nước nông phản chiếu, nến cháy ngược. Khi An vào sâu: những bóng người mờ đứng quanh. |
| L11_PHONG_KHACH_1968 | Hồi tưởng phòng khách năm 1968 (phát triển) | Kiếp 6 Linh đâm ông Trúc. | Cùng phòng khách, đồ đạc thời 1960, đèn măng-sông, hạt phim. Cùng vòng tròn máu và năm ghế. |

## MỤC LỤC 3 PHẦN (bản kịch bản game GM45)

1. **[PHẦN 1 · NHÁNH 1 "KÝ ỨC CUỐI" (gồm Phần 1 chung "01:17")](./nha-cua-nhung-ke-khong-the-chet/phan_1_nhanh_1_ky_uc_cuoi.md)**
   * **Cảnh:** `S01`, `S01_B`, `S02_1`, `S02_1M`, `S03_1A`, `S03_1B`, `S03_1C`, `S03_1`, `S03_1X` · **Thời lượng phần:** 397s
   * **Số kết cục:** 3 (`END_1A`, `END_1B`, `END_1C`)
2. **[PHẦN 2 · NHÁNH 2 "DAO BẠC"](./nha-cua-nhung-ke-khong-the-chet/phan_2_nhanh_2_dao_bac.md)**
   * **Cảnh:** `S02_2`, `S02_2K`, `S03_2A`, `S03_2B`, `S03_2C`, `S03_2`, `S03_2X`, `S04_2A` · **Thời lượng phần:** 409s
   * **Số kết cục:** 4 (`END_2A1`, `END_2A2`, `END_2B`, `END_2C`)
3. **[PHẦN 3 · NHÁNH 3 "TRONG BÓNG TỐI" ★](./nha-cua-nhung-ke-khong-the-chet/phan_3_nhanh_3_trong_bong_toi.md)**
   * **Cảnh:** `S02_3`, `S02_3K`, `S03_3A`, `S03_3B`, `S03_3C`, `S03_3`, `S03_3X`, `S04_3B_MAU` · **Thời lượng phần:** 375s
   * **Số kết cục:** 4 (`END_3A`, `END_3B`, `END_3C`, `END_3D`)

* Phần 2 và Phần 3 bắt đầu từ Lựa chọn 1 ở cuối Phần 1 (`S01_B`: 1B → Phần 2, 1C → Phần 3).

---

### Ghi chú đạo diễn & sản xuất
* Không khí xuyên suốt (giữ từ bản gốc): mưa lớn, nến lung linh, sàn gỗ kêu, hơi thở trắng trong không khí lạnh, ánh sáng đỏ của phong ấn.
* Sức mạnh phải có giá. Hấp thụ gây suy kiệt và máu mũi. Tàng hình có giới hạn, quá tải thì nổi gân xanh. Chuyển sinh mang nỗi đau chồng chất: mắt vàng. Bất tử mang sự mệt mỏi tồn tại: ông Trúc già theo từng nấc.
* Twist rải theo tầng. Phần 1 gieo mầm: gương ở sai chỗ, dấu chân trần, cửa không mở dù "có người chết", tay An lau nước mắt Linh, mắt vàng. Phần 2 cho manh mối: ký ức Yến, câu "tao cố dừng cô ấy", dao rung gần An, hầm dưới cầu thang. Phần 3 lật bài: "người thứ sáu" là Linh kiếp 6, An là lỗ thủng, ông Trúc muốn chết. Nhánh nào cũng chạm ít nhất hai lớp của sự thật.
* Motif lặp lại. Nước mắt của Linh: thứ An lấy, rồi trả lại. Vết sẹo cạnh tim ông Trúc ("lần này đừng lệch"). Gương: phản chiếu lệch nhịp nghĩa là có thứ gì không phải người. Năm chiếc ghế: kết nào cũng có shot cuối cho thấy bao nhiêu ghế còn người ngồi.
* Không có kết thúc trọn vẹn: ngay cả khi "thắng" vẫn có thứ mất vĩnh viễn, đúng tinh thần bản gốc.
* Âm thanh: mưa là nền liên tục. Trong gương và trong ký ức thì im bặt tiếng mưa. Dao Bạc có tiếng ngân rung kim loại rất khẽ. Mỗi lần cắt về đồng hồ cát có tiếng cát rơi khuếch đại. Chỉ dùng tiếng động, không nhạc nền trong clip gốc (nhạc thêm ở hậu kỳ).
* Hành động ngoài lựa chọn (giữ từ bản gốc): nếu người chơi mô tả việc đập gương, đốt sách, hay hôn Linh để truyền sức mạnh, hãy xử lý như lựa chọn hợp lệ và tạo hậu quả tương ứng. Bản này đã đưa "đốt sách" vào 3B và "trao bằng nụ hôn hoặc áp trán" vào 3D.
* Khi đăng thành series, mỗi phần mở bằng 5 giây tóm tắt "Trước đó…". Trong bản tương tác liền mạch thì bỏ đoạn này.
* Các bước sản xuất tiếp theo: (1) duyệt ref ở mục 5–7 trước, (2) tạo keyframe theo "Keyframe mong đợi" của từng shot, (3) render video theo "Chuyển động (I2V)". Không tạo keyframe khi ref chưa được duyệt.

### Ghi chú lệch chuẩn
* **Đánh số lựa chọn:** bản docx đánh số "Lựa chọn 1/2/3" lại từ đầu trong mỗi nhánh. Trên trang, lựa chọn được đánh số liền mạch 1–8 (1 chung; 2–3 Nhánh 1; 4–5 Nhánh 2; 6–7 Nhánh 3; 8 là lựa chọn phụ bên trong KT 2A).
* **KT 2A** có hai kết phụ (`END_2A1` Giúp ông chết, `END_2A2` Buộc ông sống), nên trang đếm 11 kết cục cho 10 kết thúc của bản gốc. Phần chung của 2A là cảnh `S04_2A`.
* **Nhãn kết cục:** bản gốc không phân loại. Trang tạm gắn: `END_3A` = TRUE (nhà mở cửa, mọi người sống, giá phải trả là An thành nửa bất tử), `END_1C`/`END_2C` = DEAD (An chết), `END_2B`/`END_3C` = DARK, `END_2A2` = HOLLOW, còn lại BITTERSWEET.
* **Lựa chọn hội tụ:** 2A/2B/2C, 4A/4B/4C, 6A/6B/6C chỉ đổi đoạn mở đầu biến thể của Phần 3 rồi gộp về phần chung (thiết kế có chủ đích).
* **Lựa chọn 7 có 4 phương án** (A–D) để giữ đủ 4 kết thúc 3A–3D của bản gốc.
* **Đồng hồ đếm ngược 10 giây**, hết giờ chọn phương án đầu tiên.

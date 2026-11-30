# KỊCH BẢN PHÂN NHÁNH — THE WHEELCHAIR SISTER: EM GÁI NGỒI XE LĂN BỊ CẤM DỰ ĐÁM CƯỚI

> Bản kịch bản game `GM34` (`kich-ban-game/34_the_wheelchair_sister`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE WHEELCHAIR SISTER*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Phản bội đám cưới, tranh chấp tài sản gia đình, lật kèo bằng chìa khóa chủ sở hữu · Mỹ · Hồ Ardent, Wisconsin · Em gái ngồi xe lăn bị cấm dự đám cưới của chị

**Cơ chế:** kịch bản game GM34 · 12 cảnh, 5 kết cục, 12 lựa chọn · 2 cờ: `ramp_deed_found`, `lift_crate_found` · 1 lượt chơi 180–547s (trung vị 359s)

**Cấu trúc:** Maddie có dám lăn thẳng lên chính ngôi nhà của mình, và tha thứ hay bỏ lại người chị đã chặn kín dốc của bố?

> Đêm trước đám cưới của chị gái Delia tại Boathouse Larkspur bên hồ Ardent, Maddie Linden (24 tuổi, ngồi xe lăn ba năm nay) bị bảo đừng đến vì không ai rảnh trông cô. Cô lăn xe tới con dốc bố xây cho mẹ thì thấy nó bị chặn kín bằng chậu hoa, rồi biết chính ngôi nhà này đứng tên quỹ tín thác của mình, còn chiếc thang nâng mua bằng tiền của cô vẫn nằm trong thùng chưa mở.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `ramp_deed_found` | Cần mở tấm biển đồng ở chân dốc và đọc bản sao giấy chủ quyền trước |
| `lift_crate_found` | Cần vào kho thuyền Walt đã chỉ và xem thứ nằm dưới tấm bạt trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Mai em đừng đến"]
    S01 --> C1{"LỰA CHỌN 1: Mai em đừng đến"}
    C1 -->|"1A · Lăn tới tấm biển đồng ở chân dốc, đọc chữ bố khắc (đặt cờ RAMP_DEED_FOUND)"| S01_INSPECT
    C1 -->|"1B · Giật xe khỏi tay Brent, bắt họ xin phép em"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Tấm biển ngang tầm bánh xe"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Tấm biển ngang tầm bánh xe"}
    C2 -->|"2A · Nhìn theo cái hất cằm của Walt, vào kho thuyền kéo tấm bạt (đặt cờ LIFT_CRATE_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Giấu bản sao vào lòng, lăn thẳng lên boong tới tủ điện (cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02_BRINK
    S01_TAUNT["S01_TAUNT · Xin phép trước khi đẩy"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Xin phép trước khi đẩy"}
    C3 -->|"3A · Lăn tới tấm biển đồng ở chân dốc, xem bố khắc gì (đặt cờ RAMP_DEED_FOUND)"| S01_INSPECT
    C3 -->|"3B · Quay sang Delia: hỏi vì sao túi của em đã nằm sẵn trên xe"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Thùng gỗ dưới tấm bạt"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Thùng gỗ dưới tấm bạt"}
    C4 -->|"4A · Lăn lên dốc, mang bản sao giấy chủ quyền tới tủ điện (cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02_BRINK
    C4 -->|"4B · Cùng Walt đẩy cả thùng lên boong, vạch trần trước mọi người (cần cờ LIFT_CRATE_FOUND: đi 2A)"| S04_BROADCAST
    S02_BRINK["S02_BRINK · Chìa khóa ngang tầm bánh xe"]
    S02_BRINK --> C5{"LỰA CHỌN 5: Chìa khóa ngang tầm bánh xe"}
    C5 -->|"5A · Giơ bản sao giấy chủ quyền lên, nói với cả bàn tiệc (cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| S02
    C5 -->|"5B · Gọi Walt mang bằng chứng ra boong, rồi xoay chìa mở tủ (cần cờ LIFT_CRATE_FOUND: đi 2A)"| S04_BROADCAST
    C5 -->|"5C · Nhận lời mua lại 620.000 đô của Marlow và rời hồ"| END_BITTERSWEET
    S01_PRESSURE["S01_PRESSURE · Chiếc túi đã xếp sẵn"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Chiếc túi đã xếp sẵn"}
    C6 -->|"6A · Nhả phanh, tự lăn qua hàng chậu hoa lên boong"| S03
    C6 -->|"6B · Quay lại bức tường đá, đọc tấm biển đồng trước (đặt cờ RAMP_DEED_FOUND · khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))"| S01_INSPECT
    S04_BROADCAST["S04_BROADCAST · Cầu dao ngang tầm bánh xe"]
    S04_BROADCAST --> C7{"LỰA CHỌN 7: Cầu dao ngang tầm bánh xe"}
    C7 -->|"7A · Giữ im lặng, chờ Brent tự lao tới chỗ em"| S05_SEIZE
    C7 -->|"7B · Gạt cầu dao lên lại, nhận thỏa thuận 620.000 đô của Marlow"| END_BITTERSWEET
    S02["S02 · Sáu trăm hai mươi nghìn đô"]
    S02 --> C8{"LỰA CHỌN 8: Sáu trăm hai mươi nghìn đô"}
    C8 -->|"8A · Xoay chìa, cắt điện nhạc và đèn trên boong (cần cờ LIFT_CRATE_FOUND: đi 2A)"| S04_BROADCAST
    C8 -->|"8B · Cho Delia đường lui: tự tay dọn dốc cho em (cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| END_REDEEM
    C8 -->|"8C · Nhận thỏa thuận 620.000 đô của Marlow và rời hồ"| END_BITTERSWEET
    S03["S03 · Bốn mươi khách, không ai nhường lối"]
    S03 --> C9{"LỰA CHỌN 9: Bốn mươi khách, không ai nhường…"}
    C9 -->|"9A · Giữ nguyên chỗ giữa vòng người, chờ Brent ra tay"| S03_TERMS
    C9 -->|"9B · Lùi xuống chân dốc, đọc tấm biển đồng trước (đặt cờ RAMP_DEED_FOUND · khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))"| S01_INSPECT
    S05_SEIZE["S05_SEIZE · Ngang tầm mắt"]
    S05_SEIZE --> C10{"LỰA CHỌN 10: Ngang tầm mắt"}
    C10 -->|"10A · Hạ tay xuống, để Delia tự chọn đứng phía nào"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Quay xe đi: tối nay không ai được lại gần xe em"| END_ALONE
    S03_TERMS["S03_TERMS · Thành hành lý"]
    S03_TERMS --> C11{"LỰA CHỌN 11: Thành hành lý"}
    C11 -->|"11A · Buông vành xe, để họ đẩy mình ra xe van (khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))"| END_KARMA
    C11 -->|"11B · Giật xe thoát tay Brent, lăn xuống đọc tấm biển đồng (đặt cờ RAMP_DEED_FOUND · khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))"| S01_INSPECT
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Con dốc dưới dây hoa"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Con dốc dưới dây hoa"}
    C12 -->|"12A · Rút dây cáp Marlow khỏi tủ điện, chờ Delia xin phép"| END_TRUE_SUPREME
    C12 -->|"12B · Lăn xuống dốc, bắt Delia tự dọn từng chậu hoa (cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)"| END_REDEEM
    END_BITTERSWEET(["BITTERSWEET ENDING · Rất nhiều con dốc, không cái nào của mẹ"])
    END_REDEEM(["REDEMPTION ENDING · Từng chậu một"])
    END_ALONE(["SPECIAL ENDING · Giữ nhà, giữ ranh giới"])
    END_KARMA(["BAD ENDING (KARMA) · Vẫn ngang tầm bánh xe"])
    END_TRUE_SUPREME(["TRUE ENDING · Bên cạnh, không phải sau lưng"])
```

### Tuyến nhân vật
* **Maddie:** Cô em gái ngồi xe lăn bị cấm dự đám cưới của chị / Nữ chính
* **Delia:** Chị gái sắp cưới, người quản lý quỹ của Maddie và tiêu quỹ vào đám cưới
* **Brent:** Chú rể, chủ công ty Marlow Events thuê Boathouse, muốn đưa Maddie đi cho khuất mắt
* **Walt:** Bác trông coi Boathouse ba mươi năm, người bạn cũ của bố Maddie

**Chủ đề:** Người ngồi xe lăn không cần ai đẩy hộ; chỉ cần được hỏi trước

---

### S01 · Mai em đừng đến · 46s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Đêm trước đám cưới, Delia đặt một chậu cẩm tú cầu chắn ngay trước bánh xe Maddie ở chân dốc Boathouse Larkspur và bảo em đừng đến dự vì không ai rảnh trông em. Maddie hỏi sao lối dốc của bố chất đầy hoa; Delia giật sợi dây đeo chìa khóa đồng trên cổ cô. Brent nắm tay đẩy xe của cô mà không hỏi, báo xe đưa đi viện dưỡng đã tới và Maddie ở Pine Haven hai đêm để họ làm đám cưới; một tài xế van không tên bước xuống từ xe đó.

**S01_A** (7s) — Delia bên trái đặt chậu cẩm tú cầu sứ trắng nặng chắn ngay trước hai bánh nhỏ của Maddie bên phải; đầu ngón tay ấn lên chiếc nơ lụa; bánh xe Maddie khựng lại. Maddie khép môi, hai bàn tay đeo găng hở ngón đặt phẳng trên vành đẩy; sợi dây da xanh mang chiếc chìa khóa đồng lộ ở cổ áo; cô không lùi.

**DELIA:** "Maddie, mai em đừng đến đám cưới. Em đang ngồi xe lăn."

**S01_B** (6s) — Delia nghiêng đầu, cười dịu dàng như thương hại, đầu ngón tay sơn móng kiểu Pháp vuốt phẳng chiếc nơ lụa trên chậu hoa. Cận tấm biển đồng gắn trên tường đá xám, ngang tầm bánh xe, một nửa bị dải nơ của chậu hoa che; chữ khắc vẫn đọc được.

**DELIA:** "Chẳng ai rảnh để trông chừng em đâu."

**S01_C** (9s) — Maddie ngẩng cằm nhìn Delia ngoài khung, giọng bình tĩnh, mắt không chớp. Toàn cảnh con dốc gỗ dài: chậu cẩm tú cầu xếp so le, mỗi chậu thu hẹp lối còn vừa bề rộng xe lăn; hàng đèn đồng cũ bụi bặm, tắt, dọc lan can xanh.

**MADDIE:** "Buồn cười nhỉ. Em chỉ hỏi sao lối dốc xe lăn của bố lại chất đầy hoa của chị."

**S01_D** (7s) — Bàn tay móng Pháp của Delia, chiếc chìa nhỏ ruy băng ngà lủng lẳng ở dây chuyền cổ tay, chộp sợi dây da xanh ở cổ Maddie rồi giật; tay Maddie siết lấy cổ tay chị.

**DELIA:** "Còn cái chìa khóa xấu xí đó thì bỏ đi. Nó làm hỏng mọi tấm ảnh."

**S01_E** (6s) — Maddie giữ chặt cổ tay Delia, mắt không chớp, rồi hất tay chị ra.

**MADDIE:** "Đó là món duy nhất của bố mà chị chưa đụng tới."

**S01_F** (11s) — Brent rời bàn tiệc, bước ra sau Maddie và nắm hai tay đẩy xe mà không hỏi; Maddie ngoái lại, hai bàn tay đeo găng siết vành đẩy giữ bánh đứng yên. Xe van y tế trắng lùi vào sân sỏi; một tài xế không tên áo điều dưỡng xanh bước xuống, chiếc túi vải của Maddie đã nằm sẵn trên ghế sau; Walt đứng lặng ở cửa kho thuyền xa xa.

**BRENT:** "Xe tới rồi, Maddie. Delia với anh quyết rồi. Em ở Pine Haven hai đêm, để bọn anh làm đám cưới."

**[LỰA CHỌN 1]**
* **1A (Lăn tới tấm biển đồng ở chân dốc, đọc chữ bố khắc)** → `S01_INSPECT` *(đặt cờ RAMP_DEED_FOUND)*
* **1B (Giật xe khỏi tay Brent, bắt họ xin phép em)** → `S01_TAUNT`

### S01_INSPECT · Tấm biển ngang tầm bánh xe · 52s

*Kiểm tra tấm biển đồng: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`, `S03`, `S03_TERMS`*

> Maddie lăn tới bức tường đá qua một chậu hoa nghiêng sát chân tường, lấy cây bẩy lốp trong túi dụng cụ dưới ghế cạy tấm biển đồng: nó bật mở như cánh cửa nhỏ trên bản lề, trong hốc đá có một ống đồng đựng bản sao giấy chủ quyền và chiếc chìa nhỏ. Giấy ghi Boathouse thuộc Quỹ tín thác Madison Linden, người quản lý là Delia. Walt nói bố cô làm cái ngăn đó; Delia trả lương cho ông nên ông chỉ dám giấu bản sao ở chỗ cô với tới. Chiếc chìa trên cổ cô mở tủ điện trên boong và mọi con dốc bố đã làm.

**S01_INSPECT_A** (7s) — Máy trượt thấp bên bánh xe Maddie lăn một mình qua chậu hoa nghiêng tới bức tường đá; phía sau lưng, khách trên boong và ánh đèn xe van lùi dần về hậu cảnh. Cận cây bẩy lốp thép nhỏ cạy dưới mép tấm biển đồng; tấm biển bật mở như cánh cửa trên bản lề, lộ ra hốc đá tối có một ống đồng nhỏ.

**S01_INSPECT_B** (9s) — Maddie khép môi, luồn bàn tay đeo găng vào hốc đá sau tấm biển, mắt mở lớn dần. Cận ống đồng nhỏ trượt ra khỏi hốc đá trong tay Maddie, nắp ống có hình ngôi nhà nhỏ.

**MADDIE (VO):** "Cho Ellie. Tên của mẹ. Bố xây mọi thứ ngang tầm mẹ, nên bí mật cũng giấu ở đó."

**S01_INSPECT_C** (6s) — Nhìn từ trên xuống: hai bàn tay đeo găng trải bản sao giấy chủ quyền phẳng trên đùi quần sẫm, cạnh đó là một chiếc chìa đồng cũ nhỏ.

**MADDIE (VO):** "Bố chẳng bao giờ cất một chiếc chìa mà không có ổ khóa đi kèm."

**S01_INSPECT_D** (9s) — Maddie đọc to khe khẽ, mắt chạy dọc từng dòng, miệng mím lại khi tới tên Delia.

**MADDIE:** "Chủ sở hữu: Quỹ tín thác Madison Linden. Là tôi. Người giám hộ quỹ: Delia. Chị ta đang chặn ngay trên đất của tôi."

**S01_INSPECT_E** (10s) — Walt, râu xám, áo khoác flannel và tạp dề thợ, bước ra từ cửa kho thuyền bên cạnh Maddie, nói nhỏ rồi hất cằm về phía kho thuyền tối sau lưng ông. Maddie ngước nhìn Walt, mắt ướt nhưng vẫn vững.

**WALT:** "Bố cháu làm hốc này. Delia trả lương cho chú. Chú giấu chỗ cháu vừa tầm với."

**S01_INSPECT_F** (11s) — Walt chạm hai ngón tay vào xương quai xanh của mình rồi chỉ về chiếc chìa đồng trên cổ Maddie ngoài khung, giọng khàn mà chắc. Cận bàn tay đeo găng của Maddie siết quanh chiếc chìa đồng trên dây da xanh ở cổ.

**WALT:** "Chìa đó mở tủ điện của bố cháu trên boong. Mở cả đèn của ông ấy, và mọi con dốc."

**[LỰA CHỌN 2]**
* **2A (Nhìn theo cái hất cằm của Walt, vào kho thuyền kéo tấm bạt)** → `S01_CLUE_HUB` *(đặt cờ LIFT_CRATE_FOUND)*
* **2B (Giấu bản sao vào lòng, lăn thẳng lên boong tới tủ điện)** → `S02_BRINK` *(cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở tấm biển đồng ở chân dốc và đọc bản sao giấy chủ quyền trước

### S01_TAUNT · Xin phép trước khi đẩy · 38s

*Giật xe khỏi tay Brent: Từ `S01`*

> Maddie giật xe tiến lên cho hai bàn tay Brent trượt khỏi tay đẩy rồi xoay xe tại chỗ để đối mặt. Cô nói không ai đẩy xe cô nếu cô chưa gật đầu; Brent bảo phải có người lái em, em chỉ chắn lối đi. Maddie đáp rằng hãy xây một lối đi vừa với em, bố đã làm vậy.

**S01_TAUNT_A** (7s) — Hai bàn tay Brent trượt khỏi tay đẩy khi Maddie giật xe tiến lên một bước. Maddie đẩy một vành, kéo vành kia, xoay trọn chiếc xe tại chỗ để đối mặt với Brent.

**S01_TAUNT_B** (9s) — Maddie nhìn thẳng vào Brent, nói chậm từng chữ.

**MADDIE:** "Không ai được tự ý đẩy xe của em khi em chưa cho phép. Thử mở miệng hỏi trước xem."

**S01_TAUNT_C** (7s) — Brent chỉnh lại cổ tay áo sơ mi, cười nhạt như đang kiên nhẫn với một đứa trẻ.

**BRENT:** "Phải có người đẩy em đi chứ, Maddie. Em ngồi đó chỉ vướng lối đi thôi."

**S01_TAUNT_D** (6s) — Maddie lăn tới trọn một vòng bánh, bóng cô trải dài trên ván dốc dưới dây đèn.

**MADDIE:** "Vậy thì xây một lối đi vừa với em đi. Bố đã làm thế rồi."

**S01_TAUNT_E** (9s) — Maddie nhìn về phía boong sáng đèn phía trên con dốc, nói khẽ.

**MADDIE:** "Ngày nào em cũng tự lăn bánh, vậy mà chưa một ai hỏi em muốn đi đâu."

**[LỰA CHỌN 3]**
* **3A (Lăn tới tấm biển đồng ở chân dốc, xem bố khắc gì)** → `S01_INSPECT` *(đặt cờ RAMP_DEED_FOUND)*
* **3B (Quay sang Delia: hỏi vì sao túi của em đã nằm sẵn trên xe)** → `S01_PRESSURE`

### S01_CLUE_HUB · Thùng gỗ dưới tấm bạt · 43s

*Kéo tấm bạt trong kho thuyền: Từ `S01_INSPECT`*

> Trong kho thuyền, Walt kéo tấm bạt khỏi một thùng gỗ dài còn nguyên dây đai: thang nâng hiên nhà đề tên Quỹ Linden, mua bằng tiền của Maddie. Tờ giấy hồng dán trên nắp ghi đã lắp xong, có chữ ký Delia. Brent xông vào xô Walt; Maddie lăn xe chắn giữa hai người, bàn để chân đập vào ống chân Brent. Walt hỏi vì sao đã lắp xong mà vẫn nằm trong thùng.

**S01_CLUE_HUB_A** (7s) — Trong kho thuyền gỗ tối, Walt kéo tấm bạt xám bụi khỏi một thùng gỗ dài; Maddie ngồi xe đứng cạnh; bụi bay trong luồng sáng hoàng hôn từ cửa. Cận chữ sơn khuôn trên thùng và hai đai thép còn nguyên, phủ bụi dày.

**S01_CLUE_HUB_B** (9s) — Maddie khép môi, đưa bàn tay đeo găng lau lớp bụi trên nắp thùng, để lộ tờ giấy hồng dán ở góc. Cận tờ giấy hồng dán trên nắp thùng: dòng chữ in đậm và một chữ ký bút bi xanh.

**MADDIE (VO):** "Một chiếc thang nâng hiên nhà, mua bằng tiền của tôi. Vẫn còn nguyên đai thép. Vẫn phủ đầy bụi."

**S01_CLUE_HUB_C** (10s) — Brent xông qua cửa kho thuyền, hai tay xô Walt lùi khỏi thùng; Walt loạng choạng vào mép thùng. Maddie đẩy mạnh xe tiến lên chắn giữa hai người, bàn để chân thép đập vào ống chân Brent khiến hắn khựng lại.

**BRENT:** "Đừng đụng vào cái thùng đó, ông già. Giấy tờ ghi là đã lắp xong rồi."

**S01_CLUE_HUB_D** (6s) — Walt xoa vai, mắt xám nhìn thẳng Brent ngoài khung, giọng bình thản.

**WALT:** "Lắp xong rồi hả? Vậy sao nó vẫn nằm trong thùng, cậu trai?"

**S01_CLUE_HUB_E** (11s) — Maddie khép môi, cúi nhìn tờ giấy hồng trên nắp thùng, rồi ngẩng lên nhìn qua cửa kho thuyền về phía boong sáng đèn.

**MADDIE (VO):** "Khai khống tiền lắp đặt vào quỹ của tôi, giấu biến cái thùng kẻo hỏng ảnh cưới, rồi ký xác nhận đã lắp xong."

**[LỰA CHỌN 4]**
* **4A (Lăn lên dốc, mang bản sao giấy chủ quyền tới tủ điện)** → `S02_BRINK` *(cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở tấm biển đồng ở chân dốc và đọc bản sao giấy chủ quyền trước
* **4B (Cùng Walt đẩy cả thùng lên boong, vạch trần trước mọi người)** → `S04_BROADCAST` *(cần cờ LIFT_CRATE_FOUND: đi 2A)* · khi bị khóa: Cần vào kho thuyền Walt đã chỉ và xem thứ nằm dưới tấm bạt trước

### S02_BRINK · Chìa khóa ngang tầm bánh xe · 42s

*Lăn thẳng tới tủ điện thấp: Từ `S01_INSPECT`, `S01_CLUE_HUB`*

> Maddie lăn qua hàng khách dạt ra tới chiếc tủ thép thấp cạnh cửa kính và cắm chiếc chìa đồng của bố vào ổ khóa nhãn OWNER ONLY. Delia bảo cô lùi ra vì tủ này chạy nhạc và đèn cho cả bữa tiệc. Maddie nói bố đặt mọi công tắc ngang tầm bánh xe để mẹ và cô với tới. Brent chỉ sợi cáp cam cắm dưới tủ: Marlow Events thuê Boathouse, dây và dàn âm thanh là của anh, và anh muốn mua nó với giá sáu trăm hai mươi nghìn đô. Tay cô đặt trên chiếc chìa, chưa xoay.

**S02_BRINK_A** (7s) — Máy theo sau vai Maddie khi cô lăn khỏi đỉnh dốc, qua chậu hoa nghiêng cuối cùng, rồi qua hàng khách dạt ra hai bên về phía chiếc tủ thép thấp cạnh cửa kính. Cận chiếc chìa đồng trên dây da xanh trượt vào ổ khóa đồng của tủ thép đang đóng, nhãn đồng nhỏ khắc OWNER ONLY ngay phía trên.

**S02_BRINK_B** (8s) — Delia len qua hàng khách, mắt hoảng, bàn tay móng Pháp đưa ra phía trước.

**DELIA:** "Maddie, tủ đó chạy nhạc và đèn cho cả bữa tiệc. Lùi ra đi."

**S02_BRINK_C** (10s) — Maddie nhìn thẳng Delia ngoài khung, một tay đeo găng nắm sợi dây da xanh của chiếc chìa trong ổ khóa. Chiếc tủ thép thấp ngang vai Maddie khi cô ngồi, trong khi Brent bên phải phải cúi cổ xuống mới nhìn được.

**MADDIE:** "Bố đặt mọi công tắc ngang tầm bánh xe, chị Delia. Để mẹ và em với tới được."

**S02_BRINK_D** (11s) — Brent chỉ xuống sợi cáp điện cam to bằng cổ tay cắm vào đáy tủ thép, nhìn Maddie đầy hách dịch.

**BRENT:** "Marlow thuê chỗ này rồi, Maddie. Dây điện của bọn anh, dàn loa của bọn anh -- cầm sáu trăm hai mươi nghìn đô rồi giao nhà đi."

**S02_BRINK_E** (6s) — Tay Maddie đặt trên chiếc chìa trong ổ khóa, chưa xoay; sau lưng cô cả bàn tiệc nín thở.

**[LỰA CHỌN 5]**
* **5A (Giơ bản sao giấy chủ quyền lên, nói với cả bàn tiệc)** → `S02` *(cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở tấm biển đồng ở chân dốc và đọc bản sao giấy chủ quyền trước
* **5B (Gọi Walt mang bằng chứng ra boong, rồi xoay chìa mở tủ)** → `S04_BROADCAST` *(cần cờ LIFT_CRATE_FOUND: đi 2A)* · khi bị khóa: Cần vào kho thuyền Walt đã chỉ và xem thứ nằm dưới tấm bạt trước
* **5C (Nhận lời mua lại 620.000 đô của Marlow và rời hồ)** → `END_BITTERSWEET`

### S01_PRESSURE · Chiếc túi đã xếp sẵn · 37s

*Hỏi Delia về chiếc xe van: Từ `S01_TAUNT`*

> Delia nhận bìa kẹp giấy từ một tài xế van không tên và nói Pine Haven có y tá và có dốc, ở đây Maddie là một nguy cơ trên boong sát mặt hồ. Maddie nói thẳng rằng Delia đã xếp hành lý cho cô từ trước khi bảo cô ở nhà. Brent dọa nếu cô không ký tắt thì anh tự bế cô lên xe; Maddie ấn hai cần phanh bánh xe về phía trước và nói thẳng vào mặt anh: bế cô thì bế cả xe.

**S01_PRESSURE_A** (6s) — Delia nhận bìa kẹp giấy chuyển viện từ tài xế van không tên bên chiếc xe hạ cửa nâng; người tài xế cau mày liếc về phía Maddie ngoài khung; Delia đưa cây bút ra ngoài khung cho Brent.

**S01_PRESSURE_B** (8s) — Delia nghiêng đầu, hạ giọng như thương em, một tay đặt khẽ lên xương quai xanh.

**DELIA:** "Pine Haven có y tá và lối dốc riêng. Ở đây sát mặt hồ, em chỉ gây mất an toàn thôi."

**S01_PRESSURE_C** (7s) — Maddie nhìn chiếc túi vải quen thuộc của mình nằm sẵn trên ghế xe ngoài khung, nói thấp, hàm siết lại.

**MADDIE:** "Chị xếp hành lý cho em từ trước khi bảo em ở nhà."

**S01_PRESSURE_D** (9s) — Brent cúi xuống, hai cánh tay dang rộng như định luồn xuống dưới đầu gối và lưng Maddie để bế cô khỏi xe; Maddie ngả người tránh. Cận hai bàn tay đeo găng của Maddie ấn cần phanh bánh xe về phía trước hai bên khung xe; tiếng khóa kêu tách.

**BRENT:** "Ký nháy vào giấy chuyển viện đi, không thì anh tự bế em lên xe đấy."

**S01_PRESSURE_E** (7s) — Maddie ngồi vững, hai bàn tay đeo găng giữ chặt cần phanh bánh xe đã khóa, nhìn thẳng Brent ngoài khung và nói chậm. Brent đứng thẳng dậy, rụt hai bàn tay đang dang rộng về sát người, môi mím lại; chiếc xe lăn của Maddie đứng yên vững trước mặt anh.

**MADDIE:** "Bế em thì bế cả xe luôn."

**[LỰA CHỌN 6]**
* **6A (Nhả phanh, tự lăn qua hàng chậu hoa lên boong)** → `S03`
* **6B (Quay lại bức tường đá, đọc tấm biển đồng trước)** → `S01_INSPECT` *(đặt cờ RAMP_DEED_FOUND · khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))*

### S04_BROADCAST · Cầu dao ngang tầm bánh xe · 45s

*Xoay chìa, kéo cầu dao: Từ `S01_CLUE_HUB`, `S02_BRINK`, `S02`*

> Walt đẩy xe kéo chở thùng gỗ dài qua boong; Maddie xoay chìa mở tủ, kéo cần cầu dao đỏ của sợi cáp Marlow xuống: loa nhóm nhạc rít lên rồi tắt giữa nhịp, các cột đèn pha thuê của Marlow tắt từng cột, chỉ còn dây đèn trên đầu và tiếng sóng hồ. Walt hạ chiếc thùng nằm ngang trước bàn tiệc, nắp thùng ngang tầm xe lăn; Maddie bắt Delia đọc to tờ giấy hồng. Delia đọc chữ ký của chính mình; Brent chối là nhầm giấy tờ, nói đó là dàn Marlow Events của anh, đòi bật lại và nhắc sáu trăm hai mươi nghìn vẫn còn đó. Rồi khách lần lượt rời ghế, cúi xuống quanh chiếc thùng thấp để tự đọc, mặt hướng về phía Delia.

**S04_BROADCAST_A** (7s) — Walt đẩy xe kéo chở thùng gỗ dài qua boong sáng đèn; khách quay lại nhìn; đèn pha thuê chói ở góc boong, bục hoa hai bậc có đường nối trắng phía sau; Maddie chờ bên tủ thép thấp. Cận chìa đồng xoay trong ổ khóa; cửa tủ thép bật mở, lộ cần cầu dao đỏ lớn ở vị trí BẬT và sợi cáp cam cắm ở đáy tủ.

**S04_BROADCAST_B** (6s) — Cận bàn tay đeo găng kéo cần cầu dao đỏ xuống một nhịp dứt khoát. Loa nhóm nhạc rít rồi tắt giữa nhịp, đèn pha thuê tắt từng cột; dây đèn trên đầu vẫn sáng, hàng đèn đồng cũ dọc lan can vẫn tối; khách đông cứng, ly giơ cao.

**S04_BROADCAST_C** (9s) — Giữa boong im phăng phắc, Maddie nói đều và rõ; sau lưng cô các cột đèn pha thuê đã tối đen. Walt hạ chiếc thùng gỗ dài nằm ngang trên ván ngay trước bàn tiệc; nắp thùng ngang tầm xe lăn, tờ giấy hồng dán ở góc nắp.

**MADDIE:** "Walt, đặt thùng xuống đây giúp cháu. Chị Delia, đọc to tờ chứng nhận đó lên."

**S04_BROADCAST_D** (6s) — Delia cúi sát tờ giấy hồng trên nắp thùng thấp, môi run, đọc từng chữ.

**DELIA:** "Đã lắp thang nâng hiên nhà. Ký tên: Delia Linden, người quản lý quỹ."

**S04_BROADCAST_E** (11s) — Brent lấm tấm mồ hôi giữa boong im lặng, mắt đảo giữa Maddie và đám khách. Walt đứng khoanh tay bên chiếc thùng thấp; khách ngồi cứng đơ, nhóm nhạc nhìn những cột đèn pha đã tắt, không ai bước tới tủ điện để bật lại.

**BRENT:** "Đó là dàn máy của Marlow, Madison. Gạt cầu dao lên lại đi. Sáu trăm hai mươi nghìn đô mua đứt căn nhà này tối nay."

**S04_BROADCAST_F** (6s) — Boong lặng đi: từng vị khách rời ghế, cúi xuống hoặc ngồi xổm quanh chiếc thùng thấp để đọc tờ giấy hồng; mặt ai cũng hướng về phía Delia, không ai hướng về tủ điện. Maddie dưới ánh dây đèn, môi mím, gật đầu một nhịp rất nhẹ.

**MADDIE (VO):** "Giờ họ mới chịu cúi xuống nhìn. Giờ họ mới nghe."

**[LỰA CHỌN 7]**
* **7A (Giữ im lặng, chờ Brent tự lao tới chỗ em)** → `S05_SEIZE`
* **7B (Gạt cầu dao lên lại, nhận thỏa thuận 620.000 đô của Marlow)** → `END_BITTERSWEET`

### S02 · Sáu trăm hai mươi nghìn đô · 34s

*Giơ giấy chủ quyền trước bàn tiệc: Từ `S02_BRINK`*

> Maddie giơ bản sao giấy chủ quyền lên, nói Boathouse thuộc Quỹ tín thác Madison Linden và mọi người ở đây là khách của cô. Delia tái mặt, dắt xe Maddie ra mép boong, hạ giọng xin cô nhận sáu trăm hai mươi nghìn đô của Marlow; Brent đặt séc lên bàn nhỏ. Maddie nhận ra séc không nhắc một chữ nào về con dốc của bố.

**S02_A** (10s) — Maddie giơ bản sao giấy chủ quyền lên cao bằng cả hai tay, quay mặt giấy về phía bàn tiệc; dây đèn sáng sau lưng cô. Cả bàn tiệc đứng hình: phù rể hạ ly, khách đặt dao nĩa, nhóm nhạc ngừng chỉnh nhạc cụ; sau họ là bục hoa hai bậc thấp với đường nối trắng mảnh.

**MADDIE:** "Nhà thuyền Larkspur thuộc Quỹ tín thác Linden. Chính là tôi. Tất cả mọi người ở đây đều là khách của tôi."

**S02_B** (6s) — Delia đưa tay lên cổ, máu rút khỏi mặt; chiếc nhẫn đính hôn run nhẹ trong ánh đèn dây.

**S02_C** (11s) — Delia cúi xuống ngang tầm mắt Maddie ở mép boong, hạ giọng; bàn tay chị đưa ra nhưng dừng cách tay vịn xe vài phân. Brent đẩy tờ thỏa thuận mua lại và tấm séc ngân hàng xanh nhạt qua mặt bàn nhỏ về phía ống kính.

**DELIA:** "Maddie, chị xin em. Marlow trả sáu trăm hai mươi nghìn đô. Nhận đi rồi quên hết nơi này đi."

**S02_D** (7s) — Maddie khép môi nhìn tấm séc trên bàn nhỏ, rồi nhìn về con dốc tối ngoài lan can.

**MADDIE (VO):** "Sáu trăm hai mươi nghìn. Không một chữ nào nhắc tới con dốc của bố."

**[LỰA CHỌN 8]**
* **8A (Xoay chìa, cắt điện nhạc và đèn trên boong)** → `S04_BROADCAST` *(cần cờ LIFT_CRATE_FOUND: đi 2A)* · khi bị khóa: Cần vào kho thuyền Walt đã chỉ và xem thứ nằm dưới tấm bạt trước
* **8B (Cho Delia đường lui: tự tay dọn dốc cho em)** → `END_REDEEM` *(cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở tấm biển đồng ở chân dốc và đọc bản sao giấy chủ quyền trước
* **8C (Nhận thỏa thuận 620.000 đô của Marlow và rời hồ)** → `END_BITTERSWEET`

### S03 · Bốn mươi khách, không ai nhường lối · 27s

*Lên boong bữa tối tổng duyệt: Từ `S01_PRESSURE`*

> Maddie lăn lên con dốc ván hẹp lại vì chậu xếp so le, bàn để chân đẩy dạt một chậu sát lan can, tới boong gỗ sáng đèn dây; bốn mươi khách quay nhìn. Brent giơ ly, nói em vợ xin phép về sớm vì dễ mệt; hai phù rể bước tới khép vòng quanh xe cô.

**S03_A** (6s) — Máy thấp bên bánh xe Maddie lăn lên con dốc ván hẹp lại vì chậu xếp so le; bánh xe lách sát một chậu hoa khiến vài cánh trắng rụng xuống ván dốc. Boong gỗ bên hồ sáng dây đèn: bàn tiệc khăn trắng, nhóm nhạc đang chỉnh nhạc cụ, bục hoa hai bậc thấp có đường nối trắng; bốn mươi khách quay nhìn Maddie ở đầu dốc.

**S03_B** (8s) — Maddie khép môi lăn dọc bàn tiệc; khách ngồi nhìn đi chỗ khác, một người đặt ly xuống rồi quay mặt.

**MADDIE (VO):** "Bốn mươi khách mời. Không ai đứng dậy để nhường lối."

**S03_C** (7s) — Brent giơ ly sâm panh về phía bàn tiệc, mỉm cười tự nhiên như đã tập; khách cười lịch sự.

**BRENT:** "Mọi người ơi, em vợ tương lai của tôi xin phép về sớm. Con bé dễ mệt lắm."

**S03_D** (6s) — Hai phù rể áo vest xanh bước từ hai bên khép lại quanh xe Maddie ngay mép boong, chặn lối tới bàn tiệc; Brent bước lên phía sau cô.

**[LỰA CHỌN 9]**
* **9A (Giữ nguyên chỗ giữa vòng người, chờ Brent ra tay)** → `S03_TERMS`
* **9B (Lùi xuống chân dốc, đọc tấm biển đồng trước)** → `S01_INSPECT` *(đặt cờ RAMP_DEED_FOUND · khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))*

### S05_SEIZE · Ngang tầm mắt · 42s

*Giữ im lặng: Từ `S04_BROADCAST`*

> Giữa boong im lặng, Brent lao ra từ bên cột đèn pha đã tắt, chộp hai tay đẩy xe và kéo giật Maddie lùi khỏi tủ điện, gằn rằng đủ lời rồi, cô đi với anh. Ba năm tập phục hồi giúp cô biết xe thăng bằng ở đâu: một cú xoay dứt khoát bằng hai vành, Brent mất tay đẩy và ngã khuỵu hai gối xuống ngang tầm mắt cô. Delia bước tới, liếc xuống bàn để chân xe của em rồi quay đi, hai tay vươn tới thành xe và dừng lại cách vài phân.

**S05_SEIZE_A** (6s) — Giữa boong im lặng, Brent lao ra từ bên cột đèn pha đã tắt sau lưng Maddie, hai bàn tay chộp hai tay đẩy xe.

**S05_SEIZE_B** (8s) — Brent kéo giật xe lùi khỏi chiếc tủ thép đang mở, miệng gằn từng chữ; vai Maddie giật ngược ra sau, hai bàn tay đeo găng bám chặt vành đẩy.

**BRENT:** "Đủ lý lẽ rồi đấy. Em đi với anh."

**S05_SEIZE_C** (7s) — Maddie khép môi, mắt hạ xuống bàn tay phải khi ngón cái tìm cần phanh bánh xe.

**MADDIE (VO):** "Ba năm tập phục hồi. Tôi biết chính xác chiếc xe này giữ thăng bằng ở đâu."

**S05_SEIZE_D** (9s) — Maddie nghiến hàm, đẩy khóa phanh bánh phải về trước rồi giật mạnh vành bánh trái khiến xe xoay gắt quanh bánh khóa, vai xoay theo chiếc xe. Chiếc xe đã quay mặt về phía Brent; anh quỳ hai gối trên ván, hai tay trống không, mặt ngang tầm mắt Maddie ngồi trên xe.

**S05_SEIZE_E** (7s) — Maddie nhìn xuống Brent ngoài khung, giọng thấp và đều, ánh dây đèn vàng trên gò má.

**MADDIE:** "Nhìn kìa, Brent. Cuối cùng chúng ta cũng ngang tầm mắt nhau."

**S05_SEIZE_F** (5s) — Delia bước tới, liếc xuống bàn để chân xe rồi quay đi; hai tay chị vươn tới xe và dừng cách vài phân; Maddie giơ lòng bàn tay đeo găng ra.

**[LỰA CHỌN 10]**
* **10A (Hạ tay xuống, để Delia tự chọn đứng phía nào)** → `S06_BOSS_SHOWDOWN`
* **10B (Quay xe đi: tối nay không ai được lại gần xe em)** → `END_ALONE`

### S03_TERMS · Thành hành lý · 29s

*Đứng yên giữa vòng người: Từ `S03`*

> Delia bước khỏi bàn tiệc, nhẹ giọng bảo Maddie đừng làm khó mọi người, để Brent đưa xuống xe. Brent nắm hai tay đẩy xe kéo lùi trên ván boong, hai bàn chân Maddie đặt trên bàn để chân; khách nhìn đi chỗ khác. Walt bước ra cửa kính bảo cậu bỏ tay ra, đó không phải xe chở hành lý.

**S03_TERMS_A** (8s) — Delia rời bàn tiệc với nụ cười dịu dàng gượng gạo, một tay đưa ra phía Maddie ngoài khung như dắt một đứa trẻ.

**DELIA:** "Đừng làm khó mọi người nữa, Maddie. Để Brent đưa em xuống xe."

**S03_TERMS_B** (6s) — Cận gương mặt Maddie khi chiếc xe bị kéo lùi đều đều từ phía sau, mắt dán thẳng phía trước, hàm siết lại; hai bàn tay đeo găng bám vành đẩy ở mép dưới khung hình. Brent ghì hai tay đẩy xe Maddie lùi từng bước trên ván boong; hai tay đeo găng của Maddie bám chặt vành đẩy; khách nhìn đi chỗ khác.

**S03_TERMS_C** (7s) — Maddie mắt dán thẳng phía trước dù bị kéo lùi, cằm không cúi, nói chậm và khẽ.

**MADDIE:** "Chỉ cần có người đặt tay lên tay đẩy, em liền biến thành món hành lý."

**S03_TERMS_D** (8s) — Walt từ cửa kính bước ra boong, hai phù rể túm tay áo giữ ông lại nhưng ông vẫn đi tiếp, mắt không rời Brent.

**WALT:** "Bỏ tay ra, cậu trai. Đó là xe của cháu nó, không phải xe chở hành lý."

**[LỰA CHỌN 11]**
* **11A (Buông vành xe, để họ đẩy mình ra xe van)** → `END_KARMA` *(khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))*
* **11B (Giật xe thoát tay Brent, lăn xuống đọc tấm biển đồng)** → `S01_INSPECT` *(đặt cờ RAMP_DEED_FOUND · khi CHƯA có cờ RAMP_DEED_FOUND (1A / 3A / 6B / 9B / 11B))*

### S06_BOSS_SHOWDOWN · Con dốc dưới dây hoa · 57s

*Để Delia tự chọn: Từ `S05_SEIZE`*

> Maddie hạ tay; Delia nói chị đã ký hợp đồng thuê và tự nhủ tiền đó là để lo cho em, rồi nhận rằng đêm cầu thang gác mái chị bảo em lan can chắc chắn mà chưa hề kiểm tra, nó gãy. Maddie đáp cô chưa bao giờ trách chị vì cái lan can, chỉ trách chị đã chắn con dốc của bố. Brent chế giễu rằng cô còn chẳng lên nổi bục làm lễ cao hai bậc. Maddie cắm chìa vào ổ khóa nhỏ giấu sau dây hoa: một tấm ván bản lề sơn trắng, tay vịn xanh hạ xuống thành con dốc của mẹ; cô lăn lên giữa vòm hoa và bắt Delia hỏi xin.

**S06_BOSS_SHOWDOWN_A** (8s) — Delia đứng trong ánh dây đèn, mắt ướt, nói không dám nhìn thẳng chiếc xe.

**DELIA:** "Chị đã ký hợp đồng thuê. Chị tự nhủ tiền đó là để lo cho em."

**S06_BOSS_SHOWDOWN_B** (10s) — Delia nói thẳng, mặt run rẩy trong ánh dây đèn, không dám nhìn xuống phía chiếc xe. Cận hai bàn tay Delia mở ra rồi nắm lại như vẫn đang cố giữ một thanh lan can không còn ở đó.

**DELIA:** "Chị đã hứa với em lan can cầu thang chắc chắn. Chị chưa hề kiểm tra. Nó gãy."

**S06_BOSS_SHOWDOWN_C** (11s) — Maddie nhìn thẳng Delia ngoài khung, giọng khản nhưng không run. Cận Maddie lăn lùi lại một sải tay, bàn tay đeo găng rút chiếc chìa đồng khỏi tủ thép thấp phía sau rồi siết trong lòng bàn tay.

**MADDIE:** "Em chưa bao giờ trách chị vì cái lan can. Em trách chị đã chắn con dốc của bố."

**S06_BOSS_SHOWDOWN_D** (8s) — Bục làm lễ hai bậc thấp phủ dây hoa trắng dưới vòm hoa; Brent bên trái chỉ tay lên với vẻ khinh khỉnh; Maddie bên phải ngước nhìn từ dưới.

**BRENT:** "Nói hay lắm. Nhưng em còn chẳng leo nổi lên bục làm lễ. Cao tận hai bậc đấy."

**S06_BOSS_SHOWDOWN_E** (12s) — Cận chìa đồng trượt vào ổ khóa đồng nhỏ giấu sau dây hoa trắng ở thành bục gỗ. Phía trước bục thấp, tấm dốc gập đôi sơn trắng có gờ xanh hai bên mở phẳng xuống boong, đúng dáng con dốc của mẹ; dây hoa rơi xuống đất; khách hít vào. Máy theo sau vai Maddie từ chân tấm dốc khi cô lăn đều lên dốc gập đôi sơn trắng với gờ xanh hai bên tới mặt bục; bím tóc nâu trên vai.

**S06_BOSS_SHOWDOWN_F** (8s) — Góc thấp: Maddie ngồi xe giữa bục dưới vòm hoa, ánh dây đèn hắt lên mặt, nói xuống Delia và Brent bên dưới.

**MADDIE:** "Ngày mai ai cưới ở đây thì cưới trên dốc của em. Chị phải xin phép em, Delia."

**[LỰA CHỌN 12]**
* **12A (Rút dây cáp Marlow khỏi tủ điện, chờ Delia xin phép)** → `END_TRUE_SUPREME`
* **12B (Lăn xuống dốc, bắt Delia tự dọn từng chậu hoa)** → `END_REDEEM` *(cần cờ RAMP_DEED_FOUND: đi 1A hoặc 3A hoặc 6B hoặc 9B hoặc 11B)* · khi bị khóa: Cần mở tấm biển đồng ở chân dốc và đọc bản sao giấy chủ quyền trước

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Rất nhiều con dốc, không cái nào của mẹ *(Bittersweet)*

Ở góc boong, Delia nói Marlow sẽ mua lại chỗ này: sáu trăm hai mươi nghìn đô, đủ để Maddie chọn bất cứ ngôi nhà nào, miễn là không ở đây. Maddie trượt bản sao giấy chủ quyền qua mặt bàn nhỏ về phía Delia và nhận séc. Cô lăn xuống con dốc; dưới chân dốc một tài xế van không tên đứng đợi bên cửa xe, không bước tới, còn Walt đứng lặng bên tấm biển đồng, cọc khảo sát màu cam đã đóng xuống sỏi cạnh ủng ông.

**END_BITTERSWEET_A** (11s) — Ở góc boong cách xa bàn tiệc, Delia bên trái cúi xuống bên chiếc bàn nhỏ có tờ thỏa thuận mua lại và tấm séc xanh nhạt, Maddie bên phải ngồi xe nhìn lên chị.

**DELIA:** "Marlow sẽ mua lại chỗ này. Sáu trăm hai mươi nghìn đô, Maddie. Đủ để em chọn bất cứ ngôi nhà nào, miễn là không ở đây."

**END_BITTERSWEET_B** (7s) — Delia bên trái nhìn xuống bàn nhỏ trong lúc Maddie bên phải đẩy bản sao giấy chủ quyền qua mặt bàn về phía chị, ngón tay buông ra chậm rãi.

**END_BITTERSWEET_C** (9s) — Maddie khép môi nhìn con dốc ván tối phía dưới lan can, cằm hơi run rồi giữ lại.

**MADDIE (VO):** "Sáu trăm hai mươi nghìn đô mua được biết bao nhiêu con dốc. Nhưng không cái nào là con dốc của mẹ."

**END_BITTERSWEET_D** (13s) — Maddie lăn xuống con dốc ván dài dưới ánh dây đèn; dưới chân dốc một tài xế van không tên đứng đợi bên cửa xe van đang mở, hai tay buông xuôi, không bước tới. Walt đứng một mình dưới ánh dây đèn ở chân dốc, đặt bàn tay chai sạn lên tấm biển đồng đóng kín; bó cọc khảo sát màu cam và tập kẹp hồ sơ nằm trên sỏi cạnh ủng ông.

*Sau kết cục: [⏪ Quay lại tấm biển đồng, chọn một hướng khác] → `S01_INSPECT` · [⏪ Tìm bằng chứng còn thiếu] Về kho thuyền Walt đã chỉ → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Từng chậu một *(Redemption)*

Ở chân dốc, Delia nói chị chưa từng hỏi em một lần nào và xin được bảo phải làm gì; Maddie nói em không cần chị chữa chuyện này bằng lời nói: dọn dốc của em đi, từng chậu một. Delia ôm chậu đầu tiên mang xuống, tóc xổ khỏi búi; khách mời lần lượt bước tới nhấc từng chậu, con dốc thông lối dần. Delia tháo nhẫn đính hôn đặt vào tay Brent rồi khép ngón tay anh lại. Chị hỏi có được đẩy Maddie lên dốc không, chỉ khi cô đồng ý. Maddie bảo được, chậm thôi và để tay chị ở chỗ cô nhìn thấy; Brent đứng một mình dưới chân dốc.

**END_REDEEM_A** (5s) — Maddie lăn xuống con dốc ván dài từ boong sáng đèn tới bãi sỏi, bản sao giấy chủ quyền trong lòng; trên lan can boong khách lặng lẽ nhìn xuống.

**END_REDEEM_B** (9s) — Delia đứng ở chân dốc, mắt ướt, hai bàn tay mở ra trống rỗng trước ngực như chờ được chỉ bảo.

**DELIA:** "Chị chắn dốc của bố mà chưa từng hỏi em một lần. Bảo chị phải làm gì đi."

**END_REDEEM_C** (8s) — Maddie ở chân dốc ván giữa hàng chậu cẩm tú cầu, nhìn thẳng Delia; Delia đứng đó trong chiếc váy champagne, hai tay buông xuôi.

**MADDIE:** "Đừng chữa chuyện này bằng lời nói, chị Delia. Dọn dốc của em đi. Từng chậu một."

**END_REDEEM_D** (9s) — Delia ôm chặt chậu sứ đầu tiên vào ngực, hai cánh tay run, tóc xổ khỏi búi. Khách mời lần lượt bước tới, từng đôi nhấc các chậu hoa khác khỏi dốc đặt xuống bãi sỏi; Delia dẫn đầu hàng, con dốc dần thông lối.

**END_REDEEM_E** (6s) — Delia tháo chiếc nhẫn đính hôn, đặt vào lòng bàn tay Brent và nói khẽ; Brent chết lặng, mặt căng. Cận Brent nhìn xuống lòng bàn tay, các ngón tay từ từ khép lại quanh chiếc nhẫn; anh không cười.

**DELIA:** "Hết đám cưới, Brent."

**END_REDEEM_F** (7s) — Delia đứng sau xe, hai bàn tay mở ra lơ lửng cách tay đẩy vài phân mà không chạm, chờ câu trả lời.

**DELIA:** "Maddie, chị đẩy em lên dốc được không? Chỉ khi em đồng ý."

**END_REDEEM_G** (11s) — Maddie ngoái đầu nhìn qua vai về phía Delia, gật đầu một nhịp rồi nhìn thẳng phía trước. Delia đẩy xe lên con dốc đã thông lối dưới dây đèn, hai bên là hàng chậu hoa xếp trên sỏi; phía sau, Brent đứng nhỏ bé một mình, chiếc van trắng chạy đi trống.

**MADDIE:** "Ừ. Chậm thôi. Và dừng ngay khi em bảo dừng."

*Sau kết cục: [⏪ Quay lại tấm biển đồng, chọn một hướng khác] → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_ALONE · SPECIAL ENDING – Giữ nhà, giữ ranh giới *(Kết phụ)*

Maddie xoay xe quay đi, giơ lòng bàn tay chặn lại; Delia khựng lại, hạ hai tay xuống, gật đầu một nhịp rồi ngồi chờ ở mép boong, Brent nhặt áo vest ra cổng, khách lặng lẽ rời bàn tiệc. Một mình bên tủ điện, Maddie đẩy cần cầu dao lên: loa nhóm nhạc rè lên vọng giữa boong vắng, đèn pha thuê của Marlow chói lại trên bàn tiệc bỏ trống. Cô giữ được ngôi nhà và giữ được luật của mình; nếu Delia muốn một chỗ bên cạnh, chị cứ hỏi.

**END_ALONE_A** (7s) — Maddie xoay xe quay đi, một lòng bàn tay đeo găng giơ phẳng ra phía Delia; Delia dừng lại, hạ hai tay xuống chậm rãi và gật đầu một nhịp. Delia ngồi chờ ở mép boong, lưng quay ra hồ; một người áo vest xanh nhặt áo khoác ra cổng, chiếc van trắng đã chạy đi trống; khách lặng lẽ rời bàn tiệc.

**END_ALONE_B** (8s) — Maddie một mình ở tủ điện mở, đẩy cần cầu dao đỏ lên; loa rè lên và đèn pha thuê chói lại phía sau cô trên chiếc bàn tiệc bỏ trống.

**END_ALONE_C** (10s) — Một mình Maddie giữa boong rộng dưới dây đèn, bàn tiệc dài bỏ trống với ly rượu dở; đèn pha thuê chói lên những chiếc ghế trống; xa xa một bóng người ngồi chờ.

**MADDIE (VO):** "Tối nay không ai đẩy nổi tôi khỏi mảnh đất của mình. Nếu Delia muốn sánh bước cùng tôi, chị ấy tự biết mở lời."

*Sau kết cục: [⏪ Quay lại tủ điện cạnh cửa kính, chọn lại] → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Vẫn ngang tầm bánh xe *(Karma)*

Maddie buông tay khỏi vành xe, để Brent đẩy cô xuống con dốc qua hàng chậu hoa tới chiếc xe van đã hạ cửa nâng; hai phù rể giữ Walt lại ở cửa kho thuyền. Brent dỗ rằng Pine Haven nhìn ra hồ đẹp lắm. Qua cửa sổ xe van, Maddie nhìn lại: tấm biển đồng ở chân tường đá vẫn đóng kín, bố để lại thứ gì đó ngang tầm cô mà cô đã để mình lăn qua.

**END_KARMA_A** (7s) — Hai bàn tay đeo găng của Maddie buông khỏi vành đẩy và rơi xuống đùi, đầu cô cúi xuống. Brent đẩy xe xuống con dốc dưới ánh dây đèn, ngang qua hàng chậu cẩm tú cầu trắng, về phía xe van đã hạ cửa nâng; xa xa hai phù rể giữ người đàn ông trông coi râu xám mặc áo khoác flannel lại ở cửa kho thuyền.

**END_KARMA_B** (8s) — Brent nói từ sau lưng xe bằng giọng dỗ dành, mắt đã liếc lên boong sáng đèn.

**BRENT:** "Thấy chưa? Dễ mà. Pine Haven nhìn ra hồ đẹp lắm."

**END_KARMA_C** (12s) — Qua cửa sổ xe van đang chạy, Maddie khép môi nhìn lại, hình phản chiếu của cô in trên kính. Cận tấm biển đồng trên tường đá vẫn đóng kín, dải nơ của chậu hoa phất qua nó, khuất dần trong bụi sỏi sau đuôi xe.

**MADDIE (VO):** "Bố gắn tên mẹ ngang tầm xe của tôi. Vậy mà tôi thậm chí chưa từng dừng lại đọc."

*Sau kết cục: [⏪ Quay lại chân dốc: mở tấm biển đồng ngang tầm bánh xe] → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Bên cạnh, không phải sau lưng *(True)*

Maddie lăn xuống tấm dốc sơn trắng, qua boong tới tủ điện, rút phích cáp cam của Marlow rồi đẩy cần cầu dao lên: dãy đèn đồng cũ của bố, tối suốt đêm, sáng ấm dọc con dốc, còn những cột đèn pha thuê của Marlow vẫn tắt ngúm. Maddie bảo Walt đưa cuộn cáp cho Brent, xe anh chờ ngoài cổng. Delia đặt chiếc nhẫn đính hôn lên cuộn cáp trong tay Brent và nói hết đám cưới; Brent ôm cáp ra cổng, phù rể lặng lẽ theo sau; chiếc van trắng chạy đi trống, chiếc túi của Maddie bị bỏ lại trên sỏi. Delia đặt chiếc chìa quản lý vào lòng Maddie, hỏi cô đi bên cạnh được không, hứa không đẩy; rồi cùng Walt bẩy nắp chiếc thùng gỗ, lộ chiếc thang nâng chưa từng được lắp. Maddie bảo bên cạnh, không phải sau lưng, và lần nào cũng phải hỏi trước. Rạng sáng, Maddie lăn qua kho thuyền, ngang khoảng sàn trống nơi chiếc thùng từng đứng, tới cánh cửa ngách phía sau; chiếc chìa nhỏ vừa ổ khóa, bên trong là chiếc xuồng tuyết tùng có ghế xoay mang tên Ellie, tên mẹ cô. Delia đứng chờ sau cô vài bước, hai tay cầm hai cốc giấy, không bước lên cho tới khi cô gật đầu.

**END_TRUE_SUPREME_A** (8s) — Maddie lăn xuống tấm dốc sơn trắng có tay vịn xanh, qua boong; chiếc tủ thép thấp nhỏ dần ở bức tường cạnh cửa kính, những cột đèn pha thuê đứng tối quanh boong. Cận bàn tay đeo găng nắm phích cắm cam nặng nề và rút ra khỏi ổ ở đáy tủ thép; phích văng khỏi ổ, đầu cáp đung đưa. Maddie đẩy cần cầu dao lên: hàng đèn đồng cũ của bố, tối suốt đêm, sáng ấm dọc dốc và lan can; đèn pha thuê của Marlow vẫn tắt ngúm; nhạc công bắt đầu thu dọn.

**END_TRUE_SUPREME_B** (6s) — Maddie nói đều, nhìn về phía Brent ngoài khung; bên cạnh, Walt nhấc cuộn dây cáp cam to nặng đưa về phía anh.

**MADDIE:** "Walt, đưa Brent cuộn dây của anh ấy. Xe anh ấy đang chờ ngoài cổng."

**END_TRUE_SUPREME_C** (5s) — Delia tháo chiếc nhẫn đính hôn, đặt lên trên cuộn cáp cam Brent đang ôm, rồi rụt tay về, không chạm vào anh; Brent chết lặng, mặt căng, không cười.

**DELIA:** "Hết đám cưới, Brent."

**END_TRUE_SUPREME_D** (6s) — Brent ôm cuộn cáp bước dọc boong qua đám khách lặng im về phía cổng, hai phù rể theo sau, cột đèn pha thuê đã tắt ngay bên cạnh. Từ cổng nhìn vào: chiếc van trắng chạy ra khỏi sân sỏi sáng dây đèn, trống không; chiếc túi vải của Maddie bị bỏ lại đứng trên sỏi.

**END_TRUE_SUPREME_E** (10s) — Delia tháo chiếc chìa đồng có thẻ lụa ngà khỏi dây đeo cổ tay, đặt nhẹ vào lòng Maddie rồi rụt tay về, không chạm vào xe. Delia và Walt dùng cây xà beng thép cạy nắp chiếc thùng gỗ dài; đai thép đã tháo nằm cuộn trên ván; nắp nhấc lên, lộ khung thang nâng nhôm mới tinh nằm bên trong.

**DELIA:** "Chiếc chìa người giám hộ này vốn không phải của chị. Cho chị đi bên cạnh em được không? Chị hứa sẽ không tự ý đẩy."

**END_TRUE_SUPREME_F** (7s) — Hai chị em ở đầu dốc ván sáng đèn đồng: Delia đứng bên trái cạnh xe, hai bàn tay buông xuôi bên người, không chạm vào xe; Maddie ngồi xe bên phải.

**MADDIE:** "Đi bên cạnh em. Không phải sau lưng. Và lần nào cũng phải hỏi trước."

**END_TRUE_SUPREME_G** (12s) — Bình minh trên hồ: Maddie lăn qua cửa kho thuyền mở, ngang khoảng sàn trống nơi thùng từng đứng; Delia đứng cách vài bước, tay cầm hai cốc giấy, chưa bước tới. Cận chiếc chìa nhỏ trượt vào ổ khóa treo trên cánh cửa ngách phía sau kho thuyền. Cận mũi chiếc xuồng gỗ tuyết tùng đánh vecni trong kho thuyền mờ tối; tên ELLIE sơn trắng trên mũi và chiếc ghế xoay nhô ra phía sau.

**MADDIE (VO):** "Rạng sáng, chiếc chìa nhỏ vừa cánh cửa sau kho thuyền. Bố còn làm thêm một thứ: chiếc xuồng của mẹ."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

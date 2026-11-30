# KỊCH BẢN PHÂN NHÁNH — ĐẤU TRƯỜNG ẨM THỰC: KHĂN BỊT MẮT CỦA GIÁM KHẢO, CON DAO CỦA CHA

> Bản kịch bản game `GM01` (`kich-ban-game/01_dau_truong_am_thuc_michelin`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE BLINDFOLD DUEL*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Đấu trường ẩm thực, phá hoại nguyên liệu, chấm điểm mù ba món · Âu-Mỹ · Đấu trường ẩm thực chấm điểm mù ba món

**Cơ chế:** kịch bản game GM01 · 12 cảnh, 9 kết cục, 12 lựa chọn · 2 cờ: `aroma_unlocked`, `synthetic_oil_traced` · 1 lượt chơi 131–498s (trung vị 306s)

**Cấu trúc:** Phục vụ tôm hùm hỏng để giữ lịch sự, hay đổi thực đơn và đặt cược cả tiệm của cha vào một người chấm điểm bịt mắt?

> Ông trùm chuỗi nhà hàng công nghiệp Lucien Wexley thách đấu ba món chấm điểm mù ngay tại tiệm Pháp của người cha đã khuất để ép đầu bếp trẻ Celine Beaumont bán mặt bằng. Mười lăm phút trước giờ chấm, Celine mở tủ đông và thấy dây điện bị rút khỏi ổ cắm, tôm hùm ngâm trong nước tan đá. Lucien giơ chiếc phích cắm lên ngón tay và đưa luật chơi: phục vụ tôm hỏng, hoặc ký tiệm.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `aroma_unlocked` | Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước |
| `synthetic_oil_traced` | Cần tìm ra chai hương liệu truffle giả trên bàn bếp của Lucien trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Phích cắm trên đầu ngón tay"]
    S01 --> C1{"LỰA CHỌN 1: Phích cắm trên đầu ngón tay"}
    C1 -->|"1A · Đổi thực đơn: nhum biển sống, Cognac của cha và phiến đá núi lửa (đặt cờ AROMA_UNLOCKED)"| S01_INSPECT
    C1 -->|"1B · Bước thẳng lên bàn chấm với những gì đang có"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Chỗ lõm trên cán dao"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Chỗ lõm trên cán dao"}
    C2 -->|"2A · Dò bàn bếp và chai lọ của Lucien trước giờ chấm (đặt cờ SYNTHETIC_OIL_TRACED)"| S01_CLUE_HUB
    C2 -->|"2B · Bước lên bàn chấm với món của cô"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · Năm nghìn đô và một cầu dao"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Năm nghìn đô và một cầu dao"}
    C3 -->|"3A · Nghe Lucien ra giá mua con dao của cha"| S01_PRESSURE
    C3 -->|"3B · Bắt Lucien ký lời khoe: sao của hắn đổi lấy tiệm của bố"| S03
    S01_CLUE_HUB["S01_CLUE_HUB · Vị kim loại sau ba mươi giây"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Vị kim loại sau ba mươi giây"}
    C4 -->|"4A · Bước lên bàn chấm với món của cô"| S01_TAUNT
    C4 -->|"4B · Bước sang quầy Lucien: hắn đang vẫy tấm séc"| S01_PRESSURE
    S01_PRESSURE["S01_PRESSURE · Tấm séc và ngón tay trên con dao"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Tấm séc và ngón tay trên con dao"}
    C5 -->|"5A · Bắt Lucien ký lời khoe: sao của hắn đổi lấy tiệm của bố"| S03
    C5 -->|"5B · Bưng phiến đá núi lửa nóng ra trước mặt Vasseur (cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)"| S02
    C5 -->|"5C · Cầm tấm séc: bán con dao và tiệm của cha"| END_BUYOUT
    S03["S03 · Hai chữ ký và một cái cau mày"]
    S03 --> C6{"LỰA CHỌN 6: Hai chữ ký và một cái cau mày"}
    C6 -->|"6A · Nghe lời đề nghị cuối của Lucien trước món thứ ba"| S03_LAST_OFFER
    C6 -->|"6B · Bưng phiến đá núi lửa nóng ra trước mặt Vasseur (cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)"| S02
    C6 -->|"6C · Xin năm phút đổi thực đơn (đặt cờ AROMA_UNLOCKED · khi CHƯA có cờ AROMA_UNLOCKED (1A / 6C / 8E))"| S03_SWITCH
    S02["S02 · Sáu giây trên đá núi lửa"]
    S02 --> C7{"LỰA CHỌN 7: Sáu giây trên đá núi lửa"}
    C7 -->|"7A · Mời Lucien tự nếm đĩa của mình, bịt mắt, giữ ba mươi giây (cần cờ SYNTHETIC_OIL_TRACED: đi 2A hoặc 7D)"| S04_BROADCAST
    C7 -->|"7B · Dừng ở đây: nhận tỷ số 3-0 và về nhà, để Lucien yên thân (khi CHƯA có cờ SYNTHETIC_OIL_TRACED (2A / 7D))"| END_BITTERSWEET
    C7 -->|"7C · Dừng ở đây: nhận tỷ số 3-0 và để Lucien đi, chai hương liệu vẫn trong túi cô (cần cờ SYNTHETIC_OIL_TRACED: đi 2A hoặc 7D)"| END_SPARED
    C7 -->|"7D · Xin ba phút, lục quầy của Lucien tìm thứ vừa làm vị Vasseur gắt lên (đặt cờ SYNTHETIC_OIL_TRACED · khi CHƯA có cờ SYNTHETIC_OIL_TRACED (2A / 7D))"| S02_SEARCH
    S03_LAST_OFFER["S03_LAST_OFFER · Giữ nhân viên hay giữ tên của cha"]
    S03_LAST_OFFER --> C8{"LỰA CHỌN 8: Giữ nhân viên hay giữ tên của c…"}
    C8 -->|"8A · Bưng phiến đá núi lửa 400 độ ra trước mũi Vasseur (cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)"| S02
    C8 -->|"8B · Xin Vasseur ngửi đĩa của Celine trước miếng nếm kế tiếp (cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)"| END_REDEEM
    C8 -->|"8C · Nhận lời: thua lịch sự để giữ năm đầu bếp lớn tuổi"| END_STAFF_KEPT
    C8 -->|"8D · Im lặng bưng tôm hùm hỏng ra: để Vasseur tự chấm (khi CHƯA có cờ AROMA_UNLOCKED (1A / 6C / 8E))"| END_KARMA
    C8 -->|"8E · Xin năm phút đổi thực đơn (đặt cờ AROMA_UNLOCKED · khi CHƯA có cờ AROMA_UNLOCKED (1A / 6C / 8E))"| S03_SWITCH
    S03_SWITCH["S03_SWITCH · Năm phút và ngọn lửa của bố"]
    S03_SWITCH --> C9{"LỰA CHỌN 9: Năm phút và ngọn lửa của bố"}
    C9 -->|"9A · Bưng phiến đá núi lửa 400 độ ra trước mũi Vasseur (cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)"| S02
    C9 -->|"9B · Xin Vasseur ngửi đĩa của Celine trước miếng nếm kế tiếp (cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)"| END_REDEEM
    S04_BROADCAST["S04_BROADCAST · Ba mươi giây trong miệng Lucien"]
    S04_BROADCAST --> C10{"LỰA CHỌN 10: Ba mươi giây trong miệng Lucien"}
    C10 -->|"10A · Nhận lời: một nhát dao, điểm 3-0 của cô đổi lấy sao của hắn"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Dừng ở đây: giữ điểm 3-0, từ chối nhát dao"| END_SPARED_PUBLIC
    S02_SEARCH["S02_SEARCH · Ba phút ở quầy của Lucien"]
    S02_SEARCH --> C11{"LỰA CHỌN 11: Ba phút ở quầy của Lucien"}
    C11 -->|"11A · Mời Lucien tự nếm đĩa của mình, bịt mắt, giữ ba mươi giây (cần cờ SYNTHETIC_OIL_TRACED: đi 2A hoặc 7D)"| S04_BROADCAST
    C11 -->|"11B · Dừng ở đây: nhận tỷ số 3-0 và để Lucien đi, chai hương liệu vẫn trong túi cô"| END_SPARED
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Ngón cái của bố"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Ngón cái của bố"}
    C12 -->|"12A · Nói thật với Vasseur: dao bị tráo theo lệnh Lucien. Liều cả điểm ba không"| END_TRUE_SUPREME
    C12 -->|"12B · Đổ cho Gigi: giữ điểm ba không, năm đầu bếp lớn tuổi giữ được việc"| END_TRUE_COLD
    END_BUYOUT(["SPECIAL ENDING · Năm mươi nghìn đô cho con dao"])
    END_BITTERSWEET(["BITTERSWEET ENDING · 3-0 nhưng hắn vẫn cười"])
    END_SPARED(["BITTERSWEET ENDING · Ba không, và hắn được đi"])
    END_REDEEM(["REDEMPTION ENDING · Đĩa của cô nếm trước"])
    END_STAFF_KEPT(["SPECIAL ENDING · Năm tạp dề ở lại"])
    END_KARMA(["BAD ENDING (KARMA) · Đĩa nguội và tấm biển bị tháo"])
    END_SPARED_PUBLIC(["BITTERSWEET ENDING · Cả hội trường thấy chai, và hắn vẫn đi"])
    END_TRUE_SUPREME(["TRUE ENDING · Phích cắm trở về ổ"])
    END_TRUE_COLD(["TRUE ENDING · Chiếc tủ vẫn rút điện"])
```

### Tuyến nhân vật
* **Celine:** Nữ đầu bếp thừa kế tiệm ăn gia truyền / Nữ chính
* **Lucien:** Vua đầu bếp chuỗi nhà hàng công nghiệp, kẻ thách đấu
* **Gigi:** Bếp phó của Lucien, người rút điện tủ đông theo lệnh
* **Vasseur:** Giám khảo tối cao chấm điểm bịt mắt của Hội đồng Michelin

**Chủ đề:** Giác quan không nói dối: mùi, vị và đôi bàn tay của người đầu bếp là bằng chứng cuối cùng

---

### S01 · Phích cắm trên đầu ngón tay · 45s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Mười lăm phút trước giờ chấm điểm mù, Celine mở tủ đông và thấy dây điện bị rút khỏi tường, lô tôm hùm ngâm trong nước tan đá. Lucien xoay chiếc phích cắm trên ngón tay, ra luật: phục vụ tôm hỏng hoặc ký nhượng tiệm. Bếp phó Gigi cười nhỏ và gửi lời chia buồn thay bếp trưởng Wexley. Lucien tuyên bố ba món chấm mù: thua một món, hợp đồng thuê và cả đám đầu bếp của cô thuộc về hắn; thắng cả ba thì sao Michelin của hắn treo lên cửa tiệm của bố cô. Năm đầu bếp già nép sau khe cửa phụ nhìn Celine.

**S01_A** (8s) — Lucien tựa vào tủ đông, mặt và miệng nét rõ khi nói, cười tươi như đang quay quảng cáo; chiếc phích cắm rời xoay giữa hai ngón tay ở tiền cảnh dưới của khung. Cận Celine (môi khép) đứng trước cánh tủ đông mở, những con tôm xanh ngâm nước tan đá phản chiếu trong mắt; sợi dây điện chạy từ lưng tủ ra sàn tới chiếc phích trong tay Lucien ở mép khung.

**LUCIEN:** "Tôm của cô hỏng rồi. Hợp đồng thuê cũng vậy."

**S01_B** (8s) — Gigi tựa vào cánh tủ đông inox, mắt liếc xuống sàn rồi nhìn Celine cười rất mỏng. Cận Celine (môi khép) nhìn tủ đông trống, hàm siết lại nhưng không nói.

**GIGI:** "Ối. Tủ đông của bố cô chết rồi, Celine. Bếp trưởng Lucien Wexley gửi lời chia buồn."

**S01_C** (8s) — Celine (môi khép) đẩy khay tôm hỏng sang một bên, tay kia buông không; sau lưng cô, rổ nhum biển sống nằm nguyên trên kệ kho. Cận chai Cognac sẫm màu đã cũ của cha cô, nhãn giấy sờn, để nguyên trên kệ kho, cạnh chảo đồng.

**CELINE (VO):** "Ông Vasseur nếm mù sau mười lăm phút nữa. Bố từng nói đầu bếp không bao giờ đổ lỗi cho kho nguyên liệu."

**S01_D** (9s) — Lucien bên trái đặt chiếc cloche vàng lên đĩa khai vị, Gigi bên phải đứng cạnh, hai người cùng cười. Lucien vỗ mạnh lên chiếc chuông quầy bếp rồi nhìn thẳng sang Celine thách thức.

**LUCIEN:** "Ba món chấm mù, cô bé. Thua một món, hợp đồng thuê và cả đám đầu bếp của cô thuộc về tôi."

**S01_E** (6s) — Cận Lucien gõ ngón tay lên miếng vá ngôi sao vàng Michelin trên tay áo đen, nụ cười tự tin như kẻ chưa bao giờ thua.

**LUCIEN:** "Thắng cả ba món đi, và sao Michelin của tôi sẽ treo trên cửa tiệm của bố cô."

**S01_F** (6s) — Máy lia chậm qua khe cửa phụ: năm đầu bếp già mặc tạp dề sờn đứng nép nhau nhìn Celine từ xa, không ai dám bước ra.

**[LỰA CHỌN 1]**
* **1A (Đổi thực đơn: nhum biển sống, Cognac của cha và phiến đá núi lửa)** → `S01_INSPECT` *(đặt cờ AROMA_UNLOCKED)*
* **1B (Bước thẳng lên bàn chấm với những gì đang có)** → `S01_TAUNT`

### S01_INSPECT · Chỗ lõm trên cán dao · 28s

*Đổi thực đơn: Từ `S01`*

> Celine cầm con dao Damascus 'BEAUMONT 1988' của cha; ngón cái cô tìm thấy ngay chỗ lõm do tay ông mài mòn trên cán gỗ. Cô thái nhum biển và nấm truffle mỏng tang, đốt Cognac thành ngọn lửa xanh-hổ phách, rồi đặt phiến đá núi lửa lên bếp ga. Từ bên kia lối đi, Gigi liếc nhìn ngọn lửa xanh rồi vội cúi xuống.

**S01_INSPECT_A** (8s) — Celine thái nhum biển sống trên thớt; ngón cái phải nằm gọn trong chỗ lõm mòn của cán gỗ óc chó, cả khuôn mặt cô vẫn nằm trong khung. Cận những lát truffle trong suốt xếp đều trên lưỡi nhum vàng óng.

**CELINE (VO):** "Ngón cái tôi vừa khít chỗ lõm bàn tay bố mài mòn trên cán. Phần còn lại là việc của con dao."

**S01_INSPECT_B** (8s) — Celine nghiêng chảo đồng trên bếp ga, ngọn lửa Cognac xanh-hổ phách bùng lên rồi lắng thành sốt bóng. Hình dung của Celine: Vasseur bịt mắt bằng dải lụa đen ở bàn chấm, ngả đầu hít thật sâu.

**CELINE (VO):** "Giám khảo bịt mắt nếm bằng mũi trước. Cognac của bố sẽ chiếm trọn không khí."

**S01_INSPECT_C** (6s) — Celine dùng khăn bếp gấp đôi đặt phiến đá núi lửa đen-hồng lên vòng ga đang cháy, đá bắt đầu đỏ lên từ bên dưới.

**S01_INSPECT_D** (6s) — Gigi đứng ở quầy của Lucien, liếc về phía ngọn lửa xanh của Celine rồi vội cúi xuống.

**[LỰA CHỌN 2]**
* **2A (Dò bàn bếp và chai lọ của Lucien trước giờ chấm)** → `S01_CLUE_HUB` *(đặt cờ SYNTHETIC_OIL_TRACED)*
* **2B (Bước lên bàn chấm với món của cô)** → `S01_TAUNT`

### S01_TAUNT · Năm nghìn đô và một cầu dao · 29s

*Bàn chấm món đầu: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`*

> Ở bàn chấm, Lucien lật chiếc cloche vàng trước mặt Vasseur bịt mắt và khoe đĩa trứng cá Beluga phủ vàng lá năm nghìn đô. Ngay sau lưng, Gigi gạt cầu dao lò nướng của Celine xuống 'OFF' và màn hình lò tối đen. Celine nhìn màn hình lò tối đen, một tay nắm cán chảo đồng.

**S01_TAUNT_A** (9s) — Lucien nâng nắp cloche vàng trước mặt Vasseur bịt mắt, đĩa trứng cá phủ vàng lá lấp lánh dưới ánh nến. Cận đĩa trứng cá phủ vàng lá, từng mảnh vàng lấp lánh dưới nến.

**LUCIEN:** "Trứng cá Beluga Hoàng gia, thưa Monsieur Vasseur. Vàng lá hai mươi bốn cara. Năm nghìn đô cho một miếng tinh hoa."

**S01_TAUNT_B** (7s) — Từ phía sau quầy của Lucien, Gigi lén gạt cầu dao tổng của lò nướng của Celine xuống 'OFF'. Cận màn hình lò nướng nhấp nháy rồi tắt, nhiệt độ rơi về 0.

**S01_TAUNT_C** (6s) — Gigi chống khuỷu lên quầy, nói nhỏ và nhanh, mắt không nhìn thẳng vào Celine.

**GIGI:** "Thử nướng bò khi không có lò xem, Celine."

**S01_TAUNT_D** (7s) — Celine (môi khép) nhìn màn hình lò tối đen, một tay nắm cán chảo đồng.

**CELINE (VO):** "Trước là tủ đông, giờ là lò nướng. Bố tôi đâu cần lò mới nấu được."

**[LỰA CHỌN 3]**
* **3A (Nghe Lucien ra giá mua con dao của cha)** → `S01_PRESSURE`
* **3B (Bắt Lucien ký lời khoe: sao của hắn đổi lấy tiệm của bố)** → `S03`

### S01_CLUE_HUB · Vị kim loại sau ba mươi giây · 16s

*Dò bàn bếp của Lucien: Từ `S01_INSPECT`*

> Celine ngửi thấy mùi ngọt gắt từ bàn bếp của Lucien và tìm ra chai nhựa hổ phách 'SYNTHETIC TRUFFLE ESTER'. Cô nhận ra thứ hương này ngọt ngay lúc đầu rồi để lại vị kim loại trên lưỡi sau ba mươi giây. Gigi vội kéo chai ra sau khay đá; Celine lặng lẽ thò tay nhón chai, nhét vào túi áo bếp.

**S01_CLUE_HUB_A** (8s) — Celine (môi khép) khựng lại giữa lối đi, mũi khẽ nhăn, mắt dõi theo mùi hương về phía quầy Lucien. Cận chai nhựa hổ phách nhãn 'SYNTHETIC TRUFFLE ESTER' nằm giữa những lọ gia vị trên quầy Lucien.

**CELINE (VO):** "Truffle giả. Ngọt ngay miếng đầu. Sau ba mươi giây, trên lưỡi là vị kim loại."

**S01_CLUE_HUB_B** (8s) — Qua vai Celine nhòe: Gigi liếc về phía cô rồi vội kéo chai hương liệu ra sau khay đá vụn. Cận bàn tay Celine thò ra sau khay đá, nhón chai hương liệu hổ phách rồi nhét vào túi áo bếp; mắt cô vẫn dán vào Gigi.

**[LỰA CHỌN 4]**
* **4A (Bước lên bàn chấm với món của cô)** → `S01_TAUNT`
* **4B (Bước sang quầy Lucien: hắn đang vẫy tấm séc)** → `S01_PRESSURE`

### S01_PRESSURE · Tấm séc và ngón tay trên con dao · 23s

*Lời đề nghị của Lucien: Từ `S01_CLUE_HUB`, `S01_TAUNT`*

> Lucien trượt tấm séc năm mươi nghìn đô cho con dao và hợp đồng thuê sang cạnh con dao Damascus của Celine, hẹn cô giữ được phẩm giá. Trong lúc Celine đọc xấp biên lai bán xe cũ của cha, Lucien nhấc con dao khỏi thớt, xoay dưới ánh đèn, miết ngón cái qua chỗ lõm rồi đặt dao về thớt với nụ cười mỏng. Gigi bước ngang, mắt không nhìn Celine, và khẩn nài cô nhận tiền.

**S01_PRESSURE_A** (9s) — Lucien trượt tấm séc xanh nhạt qua mặt quầy đồng tới sát thớt của Celine, gõ nhẹ một ngón tay lên mép giấy. Cận Celine cúi mặt, ngón cái phải vô thức tìm tới chỗ lõm mòn trên cán dao của bố, tấm séc nằm ở rìa khung.

**LUCIEN:** "Năm mươi nghìn cho con dao và hợp đồng thuê, và tối nay cô giữ được phẩm giá."

**S01_PRESSURE_B** (8s) — Celine (môi khép) mở xấp biên lai cũ buộc dây gai lấy từ túi tạp dề của cha và đọc tờ trên cùng. Qua vai Celine nhòe: sau lưng cô, Lucien nhấc con dao khỏi thớt, xoay cán dưới ánh đèn, miết ngón cái qua chỗ lõm rồi đặt dao về chỗ cũ với nụ cười mỏng.

**CELINE (VO):** "Bố đã bán xe để giữ tiệm này. Ông chưa bao giờ nói với tôi."

**S01_PRESSURE_C** (6s) — Gigi bước ngang qua Celine, vai co lại, mắt nhìn xuống sàn, nói rất khẽ.

**GIGI:** "Cứ nhận tiền đi, Celine. Làm ơn. Cô không hiểu hắn đâu."

**[LỰA CHỌN 5]**
* **5A (Bắt Lucien ký lời khoe: sao của hắn đổi lấy tiệm của bố)** → `S03`
* **5B (Bưng phiến đá núi lửa nóng ra trước mặt Vasseur)** → `S02` *(cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)* · khi bị khóa: Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước
* **5C (Cầm tấm séc: bán con dao và tiệm của cha)** → `END_BUYOUT`

### S03 · Hai chữ ký và một cái cau mày · 32s

*Cược gấp đôi: Từ `S01_TAUNT`, `S01_PRESSURE`*

> Celine trượt bản cược 'WAGER' sang Lucien và buộc hắn viết ra lời khoe: sao Michelin của hắn đổi lấy tiệm của bố cô. Lucien cười lớn, ép miếng vá vàng Michelin trên tay áo xuống điều khoản như một con dấu rồi ký bay bướm. Hắn và Gigi bưng đĩa bò sous-vide tẩm hương liệu cho Vasseur; Vasseur nếm một miếng, nhíu mày vì thứ vị sắc nằm lại trên lưỡi.

**S03_A** (8s) — Celine nhìn thẳng vào Lucien, trượt tập bìa da 'WAGER' qua mặt quầy đồng về phía hắn. Cận điều khoản in trên giấy kem: ai thua sẽ mất sao Michelin hoặc mặt bằng.

**CELINE:** "Anh nói sao của anh sẽ treo trên cửa tiệm của bố tôi. Ký đi, Lucien."

**S03_B** (9s) — Lucien cười lớn, ép miếng vá vàng Michelin trên tay áo xuống điều khoản như một con dấu rồi ký nguệch ngoạc, máy ảnh báo chí chớp sáng. Cận Lucien giơ cao bản cược đã ký, nụ cười chiến thắng hướng về phía hội trường.

**LUCIEN:** "Ký xong rồi! Ngày mai tấm biển của bố cô bị tháo xuống!"

**S03_C** (7s) — Cận Vasseur bịt mắt vừa nuốt xong miếng đầu tiên, nhíu mày, đầu lưỡi lướt qua môi khi nói.

**VASSEUR:** "Hm. Ngọt, rồi lại có thứ gì đó tôi không gọi tên được."

**S03_D** (8s) — Celine (môi khép) đứng sẵn ở quầy, một tay đặt lên cán con dao của cha, nhìn về bàn chấm.

**CELINE (VO):** "Đĩa của hắn có gì đó không ổn. Giờ tôi phải thắng cái đĩa đó."

**[LỰA CHỌN 6]**
* **6A (Nghe lời đề nghị cuối của Lucien trước món thứ ba)** → `S03_LAST_OFFER`
* **6B (Bưng phiến đá núi lửa nóng ra trước mặt Vasseur)** → `S02` *(cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)* · khi bị khóa: Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước
* **6C (Xin năm phút đổi thực đơn)** → `S03_SWITCH` *(đặt cờ AROMA_UNLOCKED · khi CHƯA có cờ AROMA_UNLOCKED (1A / 6C / 8E))*

### S02 · Sáu giây trên đá núi lửa · 69s

*Món chính trên đá núi lửa: Từ `S01_PRESSURE`, `S03`, `S03_LAST_OFFER`, `S03_SWITCH`*

> Vasseur công bố tỷ số trên tấm bảng đá: hai món thuộc về Celine, Lucien chưa có gì; còn món thứ ba. Celine đặt lát bò lên phiến đá núi lửa nóng đỏ: sáu giây mỗi mặt. Chiếc khăn bếp trượt khỏi tay trái, lòng bàn tay cô chạm đá một giây nhưng cô không nao núng. Vasseur nếm, đẩy khăn bịt mắt lên trán, nhận ra bàn tay của người thầy cũ và nói ngày mai ông nghỉ hưu. Lucien đòi ông nếm kỹ đĩa của hắn; Vasseur nếm, nói nó ngọt rồi gắt, vạch thêm nét phấn thứ ba cho Celine: ba không. Lucien hạ giọng đe dọa: nhận điểm ba không rồi về nhà, còn bới bếp hắn thì luật sư sẽ nuốt cả tiệm.

**S02_A** (8s) — Vasseur ngồi giữa bàn chấm, khăn bịt mắt đen đã che mắt, hai chiếc đĩa sạch bóng trước mặt, giọng khô và rõ khi công bố tỷ số. Cận tấm bảng đá đen: cột bên trái (chữ C) có hai nét phấn trắng, cột bên phải (chữ L) trống trơn; một cây phấn nằm chờ nét thứ ba.

**VASSEUR:** "Hai món thuộc về cô Beaumont. Bếp trưởng Wexley chưa có gì. Giờ là món thứ ba."

**S02_B** (6s) — Celine dùng kẹp bạc đặt lát bò lên phiến đá núi lửa đỏ rực ngay trên bàn chấm, mỡ bắn xèo xèo. Cận Vasseur bịt mắt, mũi phập phồng, đầu nghiêng về phía tiếng xèo.

**CELINE (VO):** "Sáu giây trên đá. Không hơn một giây."

**S02_C** (6s) — Chiếc khăn bếp trượt khỏi tay trái Celine; lòng bàn tay trần chạm lên mặt đá đỏ rực đúng một giây. Cận mặt Celine, môi mím chặt, mắt vẫn nhìn vào lát bò, tay trái siết lại giấu sau mép bàn.

**S02_D** (10s) — Cận Vasseur bịt mắt vừa nếm xong miếng bò đầu tiên, gương mặt giãn ra kinh ngạc khi ông cất giọng. Vasseur đẩy khăn bịt mắt đen lên trán, mắt long lanh nhìn thẳng vào Celine, tay vẫn nắm khăn, môi khép lại.

**VASSEUR:** "Cognac, muối núi lửa, và một bàn tay không bao giờ vội. Cô là con gái của Henri Beaumont."

**S02_E** (6s) — Vasseur, khăn bịt mắt vẫn đẩy trên trán, mệt mỏi mà dịu dàng, nhìn Celine, một bàn tay đặt cạnh tấm bảng đá nhỏ.

**VASSEUR:** "Ngày mai tôi nghỉ hưu, cô Beaumont. Tôi chỉ muốn một đĩa ăn trung thực trước khi đi."

**S02_F** (6s) — Cận Lucien, mồ hôi lấm tấm ở thái dương, đẩy đĩa bò của mình về phía Vasseur.

**LUCIEN:** "Ông đang nếm lòng thương hại thôi, thưa Monsieur. Nếm đĩa của tôi cho đàng hoàng!"

**S02_G** (7s) — Vasseur, khăn bịt mắt còn đẩy trên trán, nếm một miếng bò của Lucien rồi nhíu mày từ từ, mắt nhìn vào Lucien.

**S02_H** (10s) — Cận Vasseur đặt nĩa xuống, giọng chậm và khô, mắt vẫn nhìn về phía Lucien. Cận bàn tay Vasseur vạch nét phấn trắng thứ ba ở cột chữ C; cột chữ L vẫn trống trơn.

**VASSEUR:** "Ngọt, rồi gắt. Tỷ số ba không cho cô Beaumont. Vì sao đĩa của anh lại gắt, bếp trưởng?"

**S02_I** (10s) — Cận Lucien nghiêng người qua góc bàn về phía Celine, giọng hạ thấp, ngón tay gõ nhẹ lên khăn trải trắng.

**LUCIEN:** "Bảng phấn không dời được ngôi sao. Cầm điểm ba không của cô mà đi. Bới bếp của tôi, luật sư của tôi sẽ nuốt cả tiệm của cô."

**[LỰA CHỌN 7]**
* **7A (Mời Lucien tự nếm đĩa của mình, bịt mắt, giữ ba mươi giây)** → `S04_BROADCAST` *(cần cờ SYNTHETIC_OIL_TRACED: đi 2A hoặc 7D)* · khi bị khóa: Cần tìm ra chai hương liệu truffle giả trên bàn bếp của Lucien trước
* **7B (Dừng ở đây: nhận tỷ số 3-0 và về nhà, để Lucien yên thân)** → `END_BITTERSWEET` *(khi CHƯA có cờ SYNTHETIC_OIL_TRACED (2A / 7D))*
* **7C (Dừng ở đây: nhận tỷ số 3-0 và để Lucien đi, chai hương liệu vẫn trong túi cô)** → `END_SPARED` *(cần cờ SYNTHETIC_OIL_TRACED: đi 2A hoặc 7D)* · khi bị khóa: Cần tìm ra chai hương liệu truffle giả trên bàn bếp của Lucien trước
* **7D (Xin ba phút, lục quầy của Lucien tìm thứ vừa làm vị Vasseur gắt lên)** → `S02_SEARCH` *(đặt cờ SYNTHETIC_OIL_TRACED · khi CHƯA có cờ SYNTHETIC_OIL_TRACED (2A / 7D))*

### S03_LAST_OFFER · Giữ nhân viên hay giữ tên của cha · 23s

*Lời đề nghị cuối: Từ `S03`*

> Bản cược đã ký. Năm nhân viên già của tiệm đứng nép sau cánh cửa phụ nhìn Celine. Lucien chồm qua quầy hạ giọng như người ban ơn: phục vụ tôm hùm hỏng, thua lịch sự, hắn sẽ giữ việc cho toàn bộ nhân viên cũ. Celine buộc dây tạp dề của cha ra sau lưng, chưa trả lời.

**S03_LAST_OFFER_A** (9s) — Celine nhìn xuống bản cược đã ký nằm trên quầy đồng. Cận chữ ký của cô, mực còn ướt, ngay dưới dòng 'WAGER'.

**CELINE (VO):** "Thua thì sáng mai tên của bố bị tháo khỏi cánh cửa đó."

**S03_LAST_OFFER_B** (8s) — Cận Lucien chống hai khuỷu lên quầy bếp, hạ giọng như người đang ban ơn.

**LUCIEN:** "Dọn tôm hùm ra, thua cho lịch sự, và nhân viên của bố cô giữ được việc."

**S03_LAST_OFFER_C** (6s) — Celine buộc chặt dây tạp dề của cha ra sau lưng, không trả lời.

**[LỰA CHỌN 8]**
* **8A (Bưng phiến đá núi lửa 400 độ ra trước mũi Vasseur)** → `S02` *(cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)* · khi bị khóa: Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước
* **8B (Xin Vasseur ngửi đĩa của Celine trước miếng nếm kế tiếp)** → `END_REDEEM` *(cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)* · khi bị khóa: Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước
* **8C (Nhận lời: thua lịch sự để giữ năm đầu bếp lớn tuổi)** → `END_STAFF_KEPT`
* **8D (Im lặng bưng tôm hùm hỏng ra: để Vasseur tự chấm)** → `END_KARMA` *(khi CHƯA có cờ AROMA_UNLOCKED (1A / 6C / 8E))*
* **8E (Xin năm phút đổi thực đơn)** → `S03_SWITCH` *(đặt cờ AROMA_UNLOCKED · khi CHƯA có cờ AROMA_UNLOCKED (1A / 6C / 8E))*

### S03_SWITCH · Năm phút và ngọn lửa của bố · 23s

*Năm phút đổi thực đơn: Từ `S03`, `S03_LAST_OFFER`*

> Trong năm phút xin được, Celine đặt ngón cái vào chỗ lõm trên cán con dao Damascus của bố và thái nhum biển mỏng tang. Cô đốt Cognac thành ngọn lửa xanh-hổ phách, rồi đặt phiến đá núi lửa lên bếp ga cho tới khi đáy đá đỏ lên.

**S03_SWITCH_A** (8s) — Celine thái nhum biển sống trên thớt; ngón cái phải nằm gọn trong chỗ lõm mòn của cán gỗ óc chó, cả khuôn mặt cô vẫn nằm trong khung. Cận những lát truffle trong suốt xếp đều trên lưỡi nhum vàng óng.

**CELINE (VO):** "Năm phút. Ngón cái tôi vẫn khít chỗ lõm bàn tay bố mài mòn trên cán."

**S03_SWITCH_B** (8s) — Celine nghiêng chảo đồng trên bếp ga, ngọn lửa Cognac xanh-hổ phách bùng lên rồi lắng thành sốt bóng. Cận Gigi đứng ở quầy của Lucien, nhìn ngọn lửa xanh bên kia lối đi, bàn tay đặt trên mặt quầy run rất nhẹ.

**S03_SWITCH_C** (7s) — Celine dùng khăn bếp gấp đôi đặt phiến đá núi lửa đen-hồng lên vòng ga đang cháy, đá bắt đầu đỏ lên từ bên dưới.

**[LỰA CHỌN 9]**
* **9A (Bưng phiến đá núi lửa 400 độ ra trước mũi Vasseur)** → `S02` *(cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)* · khi bị khóa: Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước
* **9B (Xin Vasseur ngửi đĩa của Celine trước miếng nếm kế tiếp)** → `END_REDEEM` *(cần cờ AROMA_UNLOCKED: đi 1A hoặc 6C hoặc 8E)* · khi bị khóa: Cần đổi thực đơn sang nhum biển, Cognac và đá muối núi lửa trước

### S04_BROADCAST · Ba mươi giây trong miệng Lucien · 70s

*Nếm đĩa của chính mình: Từ `S02`, `S02_SEARCH`*

> Celine xin Vasseur cho Lucien mượn khăn bịt mắt và tự nếm đĩa bò của mình, rồi gọi tên loại truffle. Lucien nhận lời vì không muốn ai nói hắn từ chối trước cả hội trường. Khi hắn đã bịt mắt, Celine lặng lẽ đặt chai hương liệu hổ phách lên chiếc khăn gấp cạnh ly nước của hắn, nhãn quay khỏi hắn. Hắn khen đĩa ngon, đoán Périgord rồi Alba; đến giây thứ hai mươi tám, vị kim loại bật lên và hắn gập người nhổ vào khăn ăn. Khi khăn bịt mắt được tháo ra, hắn nhìn thẳng vào chai trước mặt và Celine nói: đọc to cái nhãn đi, bếp trưởng. Hắn đọc từng chữ, rồi cùng đường gạt lời cũ: không phải phấn nữa, một nhát dao bịt mắt, cô thắng thì sao gỡ khỏi tay áo hắn ngay trước cả hội trường.

**S04_BROADCAST_A** (9s) — Celine bên trái nói thẳng sang bên kia bàn; Vasseur bên phải đưa khăn bịt mắt đen gấp gọn qua mặt khăn trải trắng. Cận khăn bịt mắt đen rơi vào bàn tay đeo nhẫn của Lucien; hắn nhìn nó như nhìn một trò đùa.

**CELINE:** "Nếm đĩa của chính anh đi, bếp trưởng. Ba mươi giây. Gọi tên loại truffle."

**S04_BROADCAST_B** (6s) — Lucien tự buộc khăn bịt mắt đen qua mắt, cười tươi nhìn về phía máy ảnh báo chí trước khi tối đi.

**LUCIEN:** "Lố bịch. Được thôi. Không ai nói được tôi từ chối."

**S04_BROADCAST_C** (5s) — Qua vai Celine: bàn tay cô đặt chai hương liệu hổ phách lên chiếc khăn gấp cạnh ly nước chưa đụng của Lucien, nhãn quay khỏi hắn; hắn bịt mắt, cười tự mãn ở phía sau, không hề biết. Cận chai hương liệu hổ phách trên chiếc khăn gấp, nhãn 'SYNTHETIC TRUFFLE ESTER' quay hẳn về phía ống kính, Lucien bịt mắt mờ nhòe xa phía sau.

**S04_BROADCAST_D** (8s) — Vasseur đưa chiếc thìa nhỏ có miếng bò của Lucien tới môi hắn. Cận đồng hồ quầy bếp đỏ rực đếm lên: 0:09, 0:19, rồi 0:28. Cận hàm Lucien nhai chậm rồi khựng lại; mồ hôi lăn xuống thái dương dưới khăn bịt mắt.

**S04_BROADCAST_E** (7s) — Lucien bịt mắt, miệng mím lại, lưỡi lướt trên răng, nụ cười mất dần.

**LUCIEN:** "Périgord. Không, Alba. Ngon lắm. Sao... sao trong miệng tôi có vị sắt?"

**S04_BROADCAST_F** (7s) — Lucien gập người, nhổ vào khăn ăn trắng, tay còn lại bám lấy mép bàn. Vasseur kéo khăn bịt mắt khỏi mắt Lucien; hắn chớp mắt dưới ánh nến, nhìn thẳng vào chai hương liệu hổ phách đang đứng ngay trước mặt mình trên chiếc khăn gấp.

**S04_BROADCAST_G** (6s) — Celine ngồi thẳng, giọng bình thản, một ngón tay chỉ vào chai hương liệu mờ ở tiền cảnh. Cận mắt Lucien dán vào nhãn chai, đồng tử co lại, môi hé ra không thành tiếng.

**CELINE:** "Đọc to cái nhãn đi, bếp trưởng."

**S04_BROADCAST_H** (4s) — Cận Lucien đọc từng chữ trên nhãn bằng giọng phẳng và khô, hàm đanh lại, mồ hôi ở thái dương, chai hổ phách mờ ở tiền cảnh.

**LUCIEN:** "Hương truffle... tổng hợp."

**S04_BROADCAST_I** (7s) — Vasseur đứng thẳng ở đầu bàn chấm, giọng khô và lạnh, nhìn Lucien.

**VASSEUR:** "Truffle thật còn ngọt thêm một phút. Của anh đã hóa thành kim loại sau ba mươi giây."

**S04_BROADCAST_J** (11s) — Cận Lucien gấp khăn ăn đặt xuống bàn rồi đặt cạnh nó một bọc dao quấn khăn bếp, mặt còn đỏ nhưng giọng bỗng bình thản, nụ cười nhếch như kẻ đã có sẵn đường lui. Cận Vasseur đặt khăn bịt mắt thứ hai lên bàn và gật đầu: được.

**LUCIEN:** "Được thôi. Không phải phấn. Một nhát dao, bịt mắt. Cô thắng thì tôi gỡ sao khỏi tay áo ngay trước cả hội trường."

**[LỰA CHỌN 10]**
* **10A (Nhận lời: một nhát dao, điểm 3-0 của cô đổi lấy sao của hắn)** → `S06_BOSS_SHOWDOWN`
* **10B (Dừng ở đây: giữ điểm 3-0, từ chối nhát dao)** → `END_SPARED_PUBLIC`

### S02_SEARCH · Ba phút ở quầy của Lucien · 16s

*Ba phút lục quầy Lucien: Từ `S02`*

> Vasseur cho ba phút nghỉ. Celine băng qua bếp, ngửi thấy mùi ngọt gắt và tìm ra chai nhựa hổ phách 'SYNTHETIC TRUFFLE ESTER' giữa lọ gia vị của Lucien. Cô nhận ra thứ hương ngọt ngay miếng đầu rồi để lại vị kim loại sau ba mươi giây. Gigi vội kéo chai ra sau khay đá vụn; Celine lặng lẽ nhón chai, nhét vào túi áo bếp.

**S02_SEARCH_A** (8s) — Celine (môi khép) khựng lại giữa lối đi, mũi khẽ nhăn, mắt dõi theo mùi hương về phía quầy Lucien. Cận chai nhựa hổ phách nhãn 'SYNTHETIC TRUFFLE ESTER' nằm giữa những lọ gia vị trên quầy Lucien.

**CELINE (VO):** "Truffle giả. Ngọt ngay miếng đầu. Sau ba mươi giây, trên lưỡi là vị kim loại."

**S02_SEARCH_B** (8s) — Qua vai Celine nhòe: Gigi liếc về phía cô rồi vội kéo chai hương liệu ra sau khay đá vụn, tay run nhẹ. Cận bàn tay Celine thò ra sau khay đá, nhón chai hương liệu hổ phách rồi nhét vào túi áo bếp; mắt cô vẫn dán vào Gigi.

**[LỰA CHỌN 11]**
* **11A (Mời Lucien tự nếm đĩa của mình, bịt mắt, giữ ba mươi giây)** → `S04_BROADCAST` *(cần cờ SYNTHETIC_OIL_TRACED: đi 2A hoặc 7D)* · khi bị khóa: Cần tìm ra chai hương liệu truffle giả trên bàn bếp của Lucien trước
* **11B (Dừng ở đây: nhận tỷ số 3-0 và để Lucien đi, chai hương liệu vẫn trong túi cô)** → `END_SPARED`

### S06_BOSS_SHOWDOWN · Ngón cái của bố · 97s

*Dao đối dao: Từ `S04_BROADCAST`*

> Điện thoại của Gigi sáng lên: tin nhắn của Lucien, 'SWAP IT. 10 SEC.' Vasseur nói rõ luật: dao bị tráo thì vòng này vô hiệu. Từ quầy của mình, Lucien đẩy bọc dao quấn khăn dọc mặt quầy tới Gigi; trong mười giây Celine rửa lòng bàn tay bỏng ở vòi nước, Gigi đổi nó lấy con dao Damascus. Celine bịt mắt, cầm dao và không thấy chỗ lõm: đây không phải dao của bố. Cô nói ra. Gigi run rẩy trượt con dao thật dọc mặt quầy cho đến khi cán chạm đầu ngón tay Celine. Ngón cái cô rơi vào chỗ lõm và những lát truffle trong suốt rơi xuống thớt. Vasseur giơ từng lát trước ngọn nến: ngọn lửa xuyên qua lát của cô, còn lát dày đục của Lucien chắn kín. Lucien ghé tai Celine thì thầm: nói dao bị tráo thì vòng này vô hiệu và điểm ba không chết theo; đổ hết cho Gigi thì điểm còn nguyên và năm đầu bếp lớn tuổi giữ được việc. Cô im lặng, rồi hắn đổ tội cho Gigi trước cả hội trường.

**S06_BOSS_SHOWDOWN_A** (10s) — Cận chiếc điện thoại của Gigi nằm trên quầy bếp bỗng sáng lên: tin nhắn từ LUCIEN, dòng chữ 'SWAP IT. 10 SEC.' Lucien ở quầy của mình, hai ngón tay đẩy bọc dao quấn khăn bếp dọc mặt quầy tới Gigi, mắt dán vào bóng lưng Celine xa xa ở vòi nước; Gigi chờ ở đầu bên kia, tay đã chìa ra. Qua vai Celine mờ ở vòi nước: bàn tay Gigi nhấc con dao Damascus khỏi thớt và đặt con dao bọc khăn xuống đúng chỗ đó. Cận hai cán dao sau khi tráo: cán thật gần đen có chỗ lõm nằm trong nắm tay Gigi, cán giả nâu cam bóng loáng nằm trên thớt, nhìn là phân biệt được.

**S06_BOSS_SHOWDOWN_B** (8s) — Vasseur bên trái buộc khăn bịt mắt đen qua mắt Celine bên phải; cô giữ lòng bàn tay quấn khăn lạnh trước ngực.

**VASSEUR:** "Bịt mắt vào. Mỗi người một con dao. Lát mỏng và đều nhất thắng. Dao bị tráo thì vòng này vô hiệu."

**S06_BOSS_SHOWDOWN_C** (7s) — Celine bịt mắt, ngón cái phải lần dọc cán gỗ nhẵn, tìm một chỗ lõm không có ở đó. Cận cán dao nhẵn bóng màu nâu cam, không một vết mòn, lưỡi dao trơn không khắc chữ.

**CELINE (VO):** "Không có chỗ lõm. Gỗ trơn. Không có chút gì của bố trong đó."

**S06_BOSS_SHOWDOWN_D** (6s) — Celine bịt mắt hạ con dao xuống mặt thớt, giọng đều, mặt hướng về phía Vasseur.

**CELINE:** "Monsieur Vasseur, đây không phải con dao của bố tôi."

**S06_BOSS_SHOWDOWN_E** (7s) — Cận Lucien bịt mắt, dao đã trong tay, miệng nhếch về phía tiếng Celine.

**LUCIEN:** "Sến súa nhảm nhí! Dao nào cũng là dao. Thái đi!"

**S06_BOSS_SHOWDOWN_F** (6s) — Gigi thì thầm, rút con dao thật từ sau thắt lưng, run rẩy trượt nó dọc mặt quầy đồng cho tới khi cán chạm đầu ngón tay Celine.

**GIGI:** "Cầm lấy đi. Tôi không thể làm thế này thêm lần nữa."

**S06_BOSS_SHOWDOWN_G** (8s) — Cận ngón cái của Celine rơi vào chỗ lõm quen thuộc trên cán dao thật, mặt cô vẫn bịt mắt. Cận Lucien bịt mắt, hàm đanh lại, quay mặt sai hướng về tiếng dao chạm quầy.

**S06_BOSS_SHOWDOWN_H** (7s) — Cận những lát truffle trong suốt cuộn nhẹ khỏi lưỡi dao và rơi xuống thớt. Celine bịt mắt thái đều tay, vai thả lỏng, ngón cái nằm trong chỗ lõm.

**CELINE (VO):** "Bố đây rồi."

**S06_BOSS_SHOWDOWN_I** (10s) — Vasseur giơ một lát truffle mỏng tang của Celine giữa hai ngón tay trước ngọn nến; ngọn lửa hổ phách hiện rõ xuyên qua lát. Cận ngọn lửa nến hổ phách sáng xuyên qua lát truffle mỏng của Celine.

**VASSEUR:** "Qua lát của cô ấy, tôi thấy cả ngọn lửa. Qua lát của bếp trưởng Wexley, tôi chẳng thấy gì."

**S06_BOSS_SHOWDOWN_J** (5s) — Cận lát truffle dày đục của Lucien chắn trước ngọn nến: không một tia sáng lọt qua.

**S06_BOSS_SHOWDOWN_K** (10s) — Lucien ghé sát tai Celine, khăn bịt mắt tụt quanh cổ, giọng hạ thật thấp; Celine kéo khăn lên trán, mắt nhìn thẳng phía trước, hàm siết chặt.

**LUCIEN:** "Nói dao bị tráo, vòng này vô hiệu, điểm ba không của cô chết theo. Đổ cho Gigi thì nó còn nguyên, và năm đầu bếp lớn tuổi giữ được việc."

**S06_BOSS_SHOWDOWN_L** (7s) — Cận Celine, môi mím chặt, ngón cái siết trong chỗ lõm trên cán dao của bố, mắt ướt nhưng không chớp. Gigi đứng bên quầy, mắt nhìn sàn; xa phía sau, năm đầu bếp già nép trong khung cửa phụ nhìn về phía Celine.

**S06_BOSS_SHOWDOWN_M** (6s) — Lucien gỡ khăn bịt mắt, chỉ thẳng ngón tay vào Gigi; Gigi đứng bất động, con dao thật vẫn nằm ngay cạnh tay cô.

**LUCIEN:** "Gigi đã đổi dao sau lưng tôi! Đuổi cô ta đi! Cô ta mới là kẻ phá hoại!"

**[LỰA CHỌN 12]**
* **12A (Nói thật với Vasseur: dao bị tráo theo lệnh Lucien. Liều cả điểm ba không)** → `END_TRUE_SUPREME`
* **12B (Đổ cho Gigi: giữ điểm ba không, năm đầu bếp lớn tuổi giữ được việc)** → `END_TRUE_COLD`

---

### HỆ THỐNG KẾT CỤC

#### END_BUYOUT · SPECIAL ENDING – Năm mươi nghìn đô cho con dao *(Kết phụ)*

Celine nhận tấm séc. Lucien lấy con dao Damascus của cha và chiếc tạp dề, người thợ gỡ tấm biển khỏi cửa. Nhân viên già được trả hai tuần lương. Con dao nằm trong tủ kính ở sảnh nhà hàng của Lucien, kèm một tấm nhãn giá; Celine đứng một mình trước tủ kính, ngón cái ép lên mặt kính đúng chỗ lõm của cán dao.

**END_BUYOUT_A** (7s) — Celine đặt con dao Damascus lên quầy đồng, đẩy nó về phía Lucien, tay kia cầm tấm séc.

**END_BUYOUT_B** (8s) — Người thợ hạ tấm biển 'MAISON BEAUMONT' khỏi cửa tiệm; năm nhân viên già đứng trên vỉa hè mặc tạp dề sờn, mỗi người cầm một phong bì lương.

**END_BUYOUT_C** (9s) — Cận con dao Damascus nằm trong tủ kính ở sảnh nhà hàng của Lucien, một tấm nhãn giá nhỏ đặt bên cạnh.

**CELINE (VO):** "Năm mươi nghìn đô. Nhân viên của bố được hai tuần lương."

**END_BUYOUT_D** (10s) — Celine đứng một mình trong sảnh vắng, ngón cái phải ép lên mặt kính lạnh ngay trên chỗ lõm của cán dao, mắt ướt nhưng gương mặt vẫn bất động. Cận chỗ lõm mòn trên cán dao nằm sau lớp kính, tấm nhãn giá ở rìa khung.

**CELINE (VO):** "Tôi vẫn nhớ ngón cái của bố đặt ở đâu."

*Sau kết cục: [⏪ Quay lại] Về lúc tủ đông chết: đổi sang thực đơn sống thay vì bán dao → `S01_INSPECT` · [⏪ Quay lại] Từ chối tấm séc: bưng phiến đá núi lửa ra → `S02` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – 3-0 nhưng hắn vẫn cười *(Bittersweet)*

Vasseur chấm xong ba không và tiệm của cha Celine được giữ lại. Nhưng Lucien bước ra với mọi miếng vá tài trợ vẫn nguyên trên tay áo, mỉm cười như người thua một ván cờ lịch sự. Celine băng lòng bàn tay một mình trong bếp vắng, biết mình thắng đĩa chứ chưa thắng được sự thật.

**END_BITTERSWEET_A** (10s) — Lucien lùi dần khỏi bàn chấm, mỉm cười thân thiện, vá vàng Michelin còn nguyên trên tay áo.

**LUCIEN:** "Thắng nhỏ ngọt ngào nhỉ, Celine. Cái lưỡi không phải bằng chứng, bảng điểm cũng không phải phán quyết. Sao của tôi vẫn là của tôi."

**END_BITTERSWEET_B** (8s) — Cận Vasseur lướt đầu lưỡi qua môi, khẽ nhăn mặt như vẫn còn vị lạ, nhìn theo Lucien rời đi.

**END_BITTERSWEET_C** (11s) — Celine (môi khép) quấn băng lòng bàn tay trái trong bếp vắng, con dao của cha nằm cạnh bên.

**CELINE (VO):** "Tôi thắng cái đĩa nhưng mất câu trả lời. Có thứ gì đó ở bàn đó không trung thực."

*Sau kết cục: [⏪ Quay lại] Xin ba phút lục quầy của Lucien tìm thứ vừa làm vị Vasseur gắt lên → `S02_SEARCH` · [⏪ Quay lại] Về lúc chuẩn bị: dò bàn bếp và chai lọ của Lucien trước giờ chấm → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_SPARED · BITTERSWEET ENDING – Ba không, và hắn được đi *(Bittersweet)*

Vasseur chấm xong ba không và tiệm của cha Celine được giữ lại. Lucien lùi khỏi bàn chấm, mỉm cười thân thiện, nói sao vẫn nằm trên tay áo hắn. Vasseur viết một dòng vào sổ chấm, gạch dưới hai lần. Gigi liếc xuống túi áo Celine, và mắt Lucien dõi theo cái liếc đó. Celine biết rõ trong chai có gì; bàn tay cô ép lên túi áo khi Lucien rời đi.

**END_SPARED_A** (8s) — Lucien lùi dần khỏi bàn chấm, mỉm cười thân thiện, một tay chỉnh lại cổ tay áo, miếng vá sao vàng Michelin còn nguyên.

**LUCIEN:** "Ba không, Celine. Cứ tận hưởng đi. Sao vẫn nằm trên tay áo tôi."

**END_SPARED_B** (8s) — Cận Vasseur viết một dòng vào sổ chấm điểm, gạch dưới hai lần, rồi ngẩng lên nhìn Celine không biểu lộ gì.

**END_SPARED_C** (6s) — Gigi đứng ở mép bàn chấm, liếc xuống túi áo bếp của Celine rồi vội nhìn đi; ở rìa khung, mắt Lucien dõi theo cái liếc đó. Cận bàn tay Celine ép phẳng lên túi áo bếp, hình dáng chai hổ phách nổi lên dưới lớp vải.

**END_SPARED_D** (11s) — Celine (môi khép) nhìn Lucien rời đi, bàn tay khép lại trên túi áo có chai, ngón cái miết lên lớp vải.

**CELINE (VO):** "Ba không, và tôi để hắn đi. Tôi biết rõ trong chai đó có gì."

*Sau kết cục: [⏪ Quay lại] Quay lại lúc Lucien còn thách: ép hắn nếm đĩa của chính mình → `S04_BROADCAST` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Đĩa của cô nếm trước *(Redemption)*

Celine xin Vasseur ngửi đĩa của cô trước miếng nếm kế tiếp. Vasseur cúi qua đĩa của cô, gương mặt giãn ra; rồi ông cúi qua đĩa của Lucien và mũi ông hẹp lại. Ông nói một mùi không chứng minh được điều gì, nhưng đĩa của cô Beaumont sẽ được nếm trước, đĩa của bếp trưởng Wexley nếm sau cùng. Nụ cười của Lucien khựng lại; thìa của Vasseur chuyển sang đĩa của hắn.

**END_REDEEM_A** (8s) — Celine bên trái nâng chiếc cloche bạc của mình trước mặt Vasseur bịt mắt bên phải.

**CELINE:** "Thưa ông, trước miếng kế tiếp, xin ông ngửi đĩa của tôi. Chỉ cần hít vào."

**END_REDEEM_B** (8s) — Cận Vasseur bịt mắt cúi xuống đĩa của Celine, hít vào thật sâu, gương mặt giãn ra. Cận Vasseur cúi qua đĩa bò của Lucien, mũi hẹp lại, hàm đanh lại.

**END_REDEEM_C** (10s) — Vasseur cầm thìa hướng về đĩa của Celine, giọng điềm đạm, đẩy đĩa của Lucien sang cuối bàn.

**VASSEUR:** "Một mùi không chứng minh được gì. Nhưng đĩa của cô Beaumont nếm trước, còn đĩa của bếp trưởng Wexley nếm sau cùng."

**END_REDEEM_D** (9s) — Cận Lucien nhìn đĩa của mình bị đẩy ra cuối bàn, nụ cười khựng lại, ngón tay gõ chậm lên khăn trải.

**CELINE (VO):** "Đĩa tôi trước. Đĩa hắn sau cùng. Đĩa của hắn có gì không ổn, Vasseur sẽ nếm nó lâu nhất."

*Sau kết cục: [⏪ Quay lại] Bưng phiến đá núi lửa ra trước, đừng xin ngửi → `S02` · Chơi lại từ đầu → `S01`*

#### END_STAFF_KEPT · SPECIAL ENDING – Năm tạp dề ở lại *(Kết phụ)*

Celine nhận đề nghị cuối của Lucien. Cô bưng đĩa tôm hùm ấm nhạt lên bàn chấm; Vasseur nếm một miếng, đặt nĩa xuống và không nói gì. Lucien giữ lời: năm đầu bếp già giữ được việc, nhưng tấm biển 'MAISON BEAUMONT' bị hạ xuống khỏi cửa theo bản cược đã ký.

**END_STAFF_KEPT_A** (8s) — Celine đặt đĩa tôm hùm ấm nhạt trước Vasseur bịt mắt; ông nếm một miếng, đặt nĩa xuống và không nói gì.

**END_STAFF_KEPT_B** (9s) — Lucien đặt tay lên ngực, mỉm cười rộng lượng như một người ban ơn.

**LUCIEN:** "Khôn đấy, cô bé. Năm người của cô giữ tạp dề. Tấm biển hạ xuống, đúng như đã ký."

**END_STAFF_KEPT_C** (11s) — Hai người thợ khiêng tấm biển gỗ 'MAISON BEAUMONT' đi khỏi cửa; năm đầu bếp già lần lượt bước vào dưới những giá treo trống, người cuối cùng ngoái lại nhìn Celine đứng trên vỉa hè. Cận Celine (môi khép) nhìn lên những giá treo trống phía trên cửa, tay vô thức siết dây tạp dề của bố.

**CELINE (VO):** "Năm chiếc tạp dề ở lại. Tên của bố ra đi. Tôi tự nhủ đó là cái giá công bằng."

*Sau kết cục: [⏪ Quay lại] Từ chối: xin năm phút đổi thực đơn → `S03_SWITCH` · [⏪ Quay lại] Từ chối: bưng phiến đá núi lửa ra → `S02` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Đĩa nguội và tấm biển bị tháo *(Karma)*

Celine bưng đĩa tôm hùm ngâm nước ấm và thịt chưa chín lên bàn chấm. Vasseur đẩy đĩa ra xa: không thể chấm điểm. Sáng hôm sau, hai người thợ của Lucien tháo tấm biển 'MAISON BEAUMONT' khỏi cửa tiệm theo bản cược đã ký.

**END_KARMA_A** (8s) — Vasseur đẩy đĩa nguội của Celine ra xa trên khăn trải trắng, nét mặt thất vọng.

**VASSEUR:** "Tôm hùm còn ấm và thịt bò chưa chín. Tôi không thể chấm đĩa này."

**END_KARMA_B** (8s) — Hai người thợ vặn từng con ốc, hạ tấm biển gỗ 'MAISON BEAUMONT' khỏi cửa; Celine đứng trong bếp nhìn theo.

**END_KARMA_C** (11s) — Celine (môi khép) nhìn con dao của cha, đồng hồ bếp phía sau quay ngược về mười lăm phút.

**CELINE (VO):** "Chúng chỉ cần tôi dọn ra thứ chúng đã làm hỏng. Quay lại mười lăm phút trước. Tôi chọn nguyên liệu còn tươi sống."

*Sau kết cục: Quay lại mười lăm phút trước: đổi sang thực đơn còn sống → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_SPARED_PUBLIC · BITTERSWEET ENDING – Cả hội trường thấy chai, và hắn vẫn đi *(Bittersweet)*

Celine từ chối nhát dao. Lucien lùi khỏi bàn chấm, vẫn mỉm cười, nói cả hội trường đã đọc một cái nhãn chứ chưa ai đọc một bản án, và sao của hắn vẫn là của hắn. Vasseur khép sổ chấm điểm và nói ông sẽ viết lại những gì ông đã nếm. Celine nhìn chai hương liệu còn đứng trên bàn và biết mình đã để hắn đi.

**END_SPARED_PUBLIC_A** (8s) — Lucien lùi dần khỏi bàn chấm, mỉm cười gượng, một tay chỉnh lại cổ tay áo, miếng vá sao vàng Michelin còn nguyên.

**LUCIEN:** "Ba không, Celine. Ai cũng đọc một cái nhãn. Không ai đọc một bản án. Sao của tôi vẫn là của tôi."

**END_SPARED_PUBLIC_B** (8s) — Cận Vasseur khép sổ chấm điểm lại trên cây bút chì, giọng khô và chậm, mắt nhìn theo lưng Lucien.

**VASSEUR:** "Tôi sẽ viết lại những gì tôi đã nếm, bếp trưởng."

**END_SPARED_PUBLIC_C** (10s) — Celine (môi khép) nhìn Lucien rời đi, chai hương liệu hổ phách vẫn đứng trên chiếc khăn gấp trước mặt cô, bàn tay cô đặt cạnh nó.

**CELINE (VO):** "Ai cũng thấy cái chai. Tôi vẫn để hắn đi."

*Sau kết cục: [⏪ Quay lại] Quay lại lời thách: nhận nhát dao → `S06_BOSS_SHOWDOWN` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Phích cắm trở về ổ *(True)*

Celine nói thật: Gigi đã đặt con dao của bố vào tay cô, và Lucien là người ra lệnh. Gigi đẩy điện thoại của mình qua quầy; Vasseur lật nó lên và đọc tin nhắn của Lucien. Ông tuyên người tráo dao bị loại, rồi gỡ từng miếng vá tài trợ Michelin vàng khỏi tay áo Lucien và đặt chúng lên quầy; tay áo hắn trống trơn, và hắn ký thả hợp đồng thuê ngay trên quầy với nụ cười không còn chạm tới mắt. Gigi quỳ xuống cắm lại phích tủ đông; máy nén kêu êm và đèn xanh sáng lên. Năm đầu bếp già bước vào qua cửa phụ, bà cụ lớn tuổi nhất treo lại tạp dề của Henri lên móc. Vasseur để lại một tấm thiệp và một chiếc chìa khóa đặt trên khăn bịt mắt thứ hai; giọng ông vang lên khi Celine cầm tấm thiệp.

**END_TRUE_SUPREME_A** (8s) — Celine kéo khăn bịt mắt xuống cổ, nhìn thẳng Vasseur và nói; phía sau cô, Gigi đứng cúi mặt nhìn sàn.

**CELINE:** "Gigi đã đặt con dao của bố tôi trở lại tay tôi, và Lucien là người ra lệnh."

**END_TRUE_SUPREME_B** (6s) — Gigi đẩy chiếc điện thoại của mình qua mặt quầy; Vasseur lật nó ngửa lên và đọc màn hình khóa. Cận màn hình khóa: tin nhắn từ LUCIEN, dòng chữ 'SWAP IT. 10 SEC.'

**END_TRUE_SUPREME_C** (8s) — Vasseur gỡ từng miếng vá vàng Michelin khỏi tay áo đen của Lucien và đặt chúng lên quầy, từng miếng một. Cận mặt Lucien khi miếng vá đầu tiên bị gỡ khỏi tay áo: nụ cười tắt dần, quai hàm đanh lại.

**END_TRUE_SUPREME_D** (6s) — Lucien, tay áo đã trống, ký một tờ giấy một dòng trên quầy bằng nụ cười mỏng không còn chạm tới mắt. Cận tờ giấy in vài dòng chữ xám và chữ ký mực còn ướt.

**END_TRUE_SUPREME_E** (12s) — Vasseur đứng thẳng trước hội trường, giọng vang và chậm, một tay đặt lên bàn chấm.

**VASSEUR:** "Người tráo dao bị loại, người bị tráo thì không. Vòng cuối thuộc về cô Beaumont. Đầu bếp pha tạp chất vào đĩa của mình thì không còn sao Michelin."

**END_TRUE_SUPREME_F** (9s) — Gigi quỳ xuống bên tủ đông inox và cắm chiếc phích tủ đông trở lại ổ tường; đèn xanh nhỏ sáng lên. Celine đứng cạnh, lòng bàn tay trái quấn băng trắng, nhìn Gigi cắm điện và không nói gì.

**END_TRUE_SUPREME_G** (7s) — Năm đầu bếp già bước vào qua cửa phụ; bà cụ lớn tuổi nhất nhón chân treo lại chiếc tạp dề sờn của Henri lên chiếc móc đã bỏ trống.

**END_TRUE_SUPREME_H** (10s) — Celine cầm lên tấm thiệp kem Vasseur để lại cạnh khăn bịt mắt đen. Cận chiếc chìa khóa đồng nhỏ nằm trên chiếc khăn bịt mắt đen thứ hai gấp gọn. Cận mặt Celine, mắt hẹp lại khi hiểu ra ai sẽ ngồi vào ghế người nếm.

**VASSEUR (VO):** "Ngày mai tôi nghỉ hưu. Chiếc ghế người nếm là của cô, cô Beaumont."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_TRUE_COLD · TRUE ENDING – Chiếc tủ vẫn rút điện *(True)*

Celine đổ hết tội cho Gigi và nói Lucien không đụng vào gì cả, để năm đầu bếp lớn tuổi giữ được việc. Vasseur tuyên cô thắng vòng cuối và đuổi Gigi khỏi cuộc thi, còn Lucien mỉm cười nhận lấy lời nói dối của cô. Gigi gập áo bếp phó đặt lên quầy rồi bước ra một mình, và phích tủ đông vẫn nằm trên sàn.

**END_TRUE_COLD_A** (8s) — Cận Celine kéo khăn bịt mắt xuống cổ, mắt nhìn xuống mặt thớt, giọng đều và phẳng khi nói tên Gigi. Cận Lucien mỉm cười rất mỏng, khăn bịt mắt xoay xoay trong tay.

**CELINE:** "Là Gigi. Lucien không đụng vào gì cả."

**END_TRUE_COLD_B** (9s) — Vasseur khép sổ chấm điểm, giọng không lên xuống, mắt không nhìn về phía Gigi.

**VASSEUR:** "Vòng cuối thuộc về cô Beaumont. Cô Gigi, cô bị đuổi khỏi cuộc thi này."

**END_TRUE_COLD_C** (9s) — Gigi cởi chiếc áo bếp phó xám than, gập lại đặt lên quầy bếp rồi đi một mình ra cửa; sợi dây tủ đông vẫn nằm trên sàn bên cạnh cánh tủ. Cận Gigi tắt màn hình điện thoại còn sáng dòng tin 'SWAP IT. 10 SEC.' rồi nhét vào túi, mắt không nhìn Celine.

**END_TRUE_COLD_D** (11s) — Celine (môi khép) đứng một mình trong bếp vắng, lòng bàn tay trái quấn băng, nhìn đèn đỏ của tủ đông nhấp nháy.

**CELINE (VO):** "Năm công việc được giữ. Một người bị vứt đi. Chiếc tủ đông vẫn đang bị rút điện."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

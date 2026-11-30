# KỊCH BẢN PHÂN NHÁNH — SIGNED TO HIS BROTHER: KÝ HÔN ƯỚC VỚI ANH CẢ CỦA VỊ HÔN PHU

> Bản kịch bản game `GM11` (`kich-ban-game/11_signed_to_his_brother`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *SIGNED TO HIS BROTHER*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Ngôn tình Hào môn Cấm kỵ, Cưới anh cả của vị hôn phu để trả thù kẻ phản bội, Vả mặt tại tiệc đính hôn · Mỹ · Boston · Tình cấm kỵ và hôn ước bá đạo với người anh cả

**Cơ chế:** kịch bản game GM11 · 13 cảnh, 7 kết cục, 13 lựa chọn · 2 cờ: `clause_14_read`, `statements_found` · 1 lượt chơi 122–497s (trung vị 346.5s)

**Cấu trúc:** Giật nhẫn khỏi tay Sabine, ký hôn ước với anh cả của vị hôn phu và cầm con dao hai lưỡi Điều khoản 14 để lật mặt Preston ngay giữa đại tiệc?

> Trước giờ tiệc đính hôn, nữ kiến trúc sư Hannah Reed thấy vị hôn phu Preston bẻ gãy đỉnh mô hình tòa tháp Harbor Point do chính cô thiết kế, tháo nhẫn khỏi tay cô rồi đeo cho Sabine—trợ lý của cô—và ép cô ký bảo lãnh khoản nợ 2,4 triệu đô bằng chữ ký giả có nét H vòng. Khi ngân hàng đến siết nợ lúc 6 giờ chiều, người anh cả Graham Whitlock bước vào, cầm đỉnh tháp bỏ túi và đặt xuống bản hôn ước một năm kèm Điều khoản 14: quyền kiểm toán và đóng băng mọi tài khoản nhà Whitlock, kể cả của chính anh. Hannah sẽ cầm con dao hai lưỡi đó như thế nào?

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `clause_14_read` | Cần đọc điều khoản 14 trong hôn ước trước |
| `statements_found` | Cần xem các lệnh chuyển tiền Harbor Point và bắt Sabine viết chữ H vòng trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Đỉnh tháp bị bẻ gãy & Bản hôn ước của người anh cả"]
    S01 --> C1{"LỰA CHỌN 1: Đỉnh tháp bị bẻ gãy & Bản hôn ư…"}
    C1 -->|"1A · Cầm hôn ước lên, lật thẳng tới trang bốn mươi (đặt cờ CLAUSE_14_READ)"| S01_INSPECT
    C1 -->|"1B · Giật nhẫn khỏi tay Sabine, đập vào lòng bàn tay Preston"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Điều khoản 14: Dao hai lưỡi của người vợ"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Điều khoản 14: Dao hai lưỡi của…"}
    C2 -->|"2A · Đòi Graham mở sổ: tiền Harbor Point đã chảy đi đâu? (đặt cờ STATEMENTS_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Ký hôn ước ngay, trước hạn sáu giờ"| S03
    S01_TAUNT["S01_TAUNT · Giật nhẫn khỏi tay Sabine & Lời mời đọc trang bốn mươi"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Giật nhẫn khỏi tay Sabine & Lời…"}
    C3 -->|"3A · Lật hôn ước tới trang bốn mươi (đặt cờ CLAUSE_14_READ)"| S01_INSPECT
    C3 -->|"3B · Đứng yên, để ngân hàng tự gõ cửa"| S01_PRESSURE
    C3 -->|"3C · Ký hôn ước luôn, khỏi đọc trang bốn mươi"| S03
    S01_CLUE_HUB["S01_CLUE_HUB · Mười một lần rút ruột & Chữ H vòng của Sabine"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Mười một lần rút ruột & Chữ H v…"}
    C4 -->|"4A · Tự tay ký hôn ước, rồi khoác tay Graham vào đại tiệc"| S03
    C4 -->|"4B · Đưa máy tính bảng mười một lệnh chuyển tiền cho nhân viên ngân hàng"| S01_BANK
    C4 -->|"4C · Gạt bút đi, không ký, mặc ngân hàng niêm phong văn phòng"| END_SEALED
    S03["S03 · Chị dâu bước vào đại tiệc: Màn chiếu & Ly rượu đổ"]
    S03 --> C5{"LỰA CHỌN 5: Chị dâu bước vào đại tiệc: Màn…"}
    C5 -->|"5A · Rời khỏi bàn chủ tọa một mình"| S03_TERMS
    C5 -->|"5B · Bỏ tiệc ngay, nợ đã trả là đủ"| END_BITTERSWEET
    C5 -->|"5C · Nhận lời mời nhảy của Preston để hắn ngậm miệng (khi CHƯA có cờ CLAUSE_14_READ (1A / 3A / 6B))"| END_KARMA
    S01_PRESSURE["S01_PRESSURE · Đồng hồ 5:58 & Bảo vệ ngân hàng"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Đồng hồ 5:58 & Bảo vệ ngân hàng"}
    C6 -->|"6A · Ký ngay, trước khi kim đồng hồ chạm sáu giờ"| S03
    C6 -->|"6B · Bỏ chuyện ký, lật tới trang bốn mươi (đặt cờ CLAUSE_14_READ · khi CHƯA có cờ CLAUSE_14_READ (1A / 3A / 6B))"| S01_INSPECT
    C6 -->|"6C · Không ký, mặc ngân hàng niêm phong văn phòng"| END_SEALED
    S01_BANK["S01_BANK · Bằng chứng đụng phải bức tường ngân hàng"]
    S01_BANK --> C7{"LỰA CHỌN 7: Bằng chứng đụng phải bức tường…"}
    C7 -->|"7A · Ký hôn ước, nắm lấy quyền kiểm toán"| S03
    C7 -->|"7B · Không ký, mặc ngân hàng niêm phong văn phòng"| END_SEALED
    S03_TERMS["S03_TERMS · Bẫy một điệu nhảy với 'người em chồng sai'"]
    S03_TERMS --> C8{"LỰA CHỌN 8: Bẫy một điệu nhảy với 'người em…"}
    C8 -->|"8A · Nắm tay Preston, nhảy một bài để hắn buông ra (khi CHƯA có cờ CLAUSE_14_READ (1A / 3A / 6B))"| END_KARMA
    C8 -->|"8B · Giật tay ra, bước thẳng lên bục lấy micro (cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C8 -->|"8C · Hất tay Preston ra, bỏ về giữa tiếng xì xào"| END_BITTERSWEET
    S02_BRINK["S02_BRINK · Điều khoản 14 trên bục phát biểu"]
    S02_BRINK --> C9{"LỰA CHỌN 9: Điều khoản 14 trên bục phát biểu"}
    C9 -->|"9A · Để Preston cầm micro, nghe hắn tự nói (cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)"| S02
    C9 -->|"9B · Gọi Sabine lên bục, dọa đọc to mười một lệnh chuyển tiền (cần cờ STATEMENTS_FOUND: đi 2A)"| S04_BROADCAST
    C9 -->|"9C · Đọc to danh sách trên micro, khỏi cần bằng chứng"| END_BACKFIRE
    S02["S02 · Kẻ ác quay lưng với nhau: Vé máy bay chín giờ"]
    S02 --> C10{"LỰA CHỌN 10: Kẻ ác quay lưng với nhau: Vé má…"}
    C10 -->|"10A · Bắt Sabine viết tên Hannah trước mặt cả sảnh (cần cờ STATEMENTS_FOUND: đi 2A)"| S04_BROADCAST
    C10 -->|"10B · Bắt Preston tự tay viết lời thú tội (cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C10 -->|"10C · Nhận lại tờ bảo lãnh đã tất toán, rời khỏi sảnh"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Sabine phải viết tên Hannah trước hai trăm khách"]
    S04_BROADCAST --> C11{"LỰA CHỌN 11: Sabine phải viết tên Hannah trư…"}
    C11 -->|"11A · Nhìn thẳng Graham, hỏi: anh có duyệt những khoản đó không?"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Bỏ qua Graham, ép Sabine và Preston khai ngay (cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Kiểm toán Graham trước & Điệu nhảy đầu tiên"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Kiểm toán Graham trước & Điệu n…"}
    C12 -->|"12A · Viết Điều khoản 15, rồi nghe máy ngân hàng"| END_TRUE_SUPREME
    C12 -->|"12B · Bắt Preston tự viết lời thú tội lên tấm thiệp bàn tiệc (cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C12 -->|"12C · Mở phong bì Graham vừa nhét vào tay"| S07_PAGE41
    S07_PAGE41["S07_PAGE41 · Trang 41: Mảnh đất đứng tên em"]
    S07_PAGE41 --> C13{"LỰA CHỌN 13: Trang 41: Mảnh đất đứng tên em"}
    C13 -->|"13A · Nhận lại đỉnh tháp từ Graham, lắp vào mô hình"| END_PAGE_41
    C13 -->|"13B · Cầm bút, viết Điều khoản 15, rồi nghe máy ngân hàng"| END_TRUE_SUPREME
    END_SEALED(["BITTERSWEET ENDING · Sáu giờ, văn phòng bị niêm phong"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Sạch nợ nhưng chưa vạch trần tận gốc"])
    END_KARMA(["BAD ENDING (KARMA) · Nhảy vào bẫy 'em chồng sai'"])
    END_BACKFIRE(["SPECIAL ENDING · Một danh sách không phải bằng chứng"])
    END_REDEEM(["REDEMPTION ENDING · Lời thú tội viết tay & Điện thoại của Sabine"])
    END_TRUE_SUPREME(["TRUE ENDING · Điều khoản 15 & Cuộc gọi của ngân hàng"])
    END_PAGE_41(["SPECIAL ENDING · Trang 41 — Tòa tháp luôn là của em"])
```

### Tuyến nhân vật
* **Hannah:** Nữ kiến trúc sư trưởng / Nữ chính
* **Graham:** Anh cả quyền lực nhà Whitlock / Nam chính
* **Preston:** Vị hôn phu phản bội giả chữ ký của Hannah
* **Sabine:** Trợ lý kiến trúc sư của Hannah, nhân tình của Preston, kẻ viết chữ ký giả

**Chủ đề:** Người đàn ông thật sự yêu bạn sẽ trao cho bạn con dao hai lưỡi, kể cả khi nó có thể cắt vào chính anh, để bạn tự tay đòi lại chữ ký của mình

---

### S01 · Đỉnh tháp bị bẻ gãy & Bản hôn ước của người anh cả · 40s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Preston bẻ gãy đỉnh mô hình tòa tháp Harbor Point và đeo chiếc nhẫn của Hannah vào tay Sabine để ép cô ký bảo lãnh 2,4 triệu đô. Hannah nhận ra nét H vòng của Sabine trên chữ ký giả. Graham bước vào, cầm đỉnh tháp bỏ túi và đặt xuống bản hôn ước một năm.

**S01_A** (8s) — Preston bẻ gãy đỉnh mô hình Harbor Point, thả nó xuống bàn; Hannah ngồi sau mô hình, hàm siết, ngón áp út trái trống trơn, đốt ngón tay trắng bệch trên mép bàn. Preston đeo chiếc nhẫn đính hôn của Hannah vào ngón áp út Sabine; tay kia của cô ta kẹp hai vé máy bay giơ lên cạnh má.

**PRESTON:** "Ký đi, Hannah. Không thì Harbor Point mất như chiếc nhẫn của em."

**S01_B** (11s) — Qua vai Preston: hắn đẩy tờ bảo lãnh nợ về phía Hannah rồi ném cây bút xuống trước mặt cô; ngón áp út trái của cô trống trơn, còn hằn vết nhẫn. Cận cảnh Hannah một mình: mắt dán chặt vào chiếc nhẫn của mình đang nằm trên tay Sabine (ngoài khung), quai hàm siết lại, môi khép.

**PRESTON:** "Ký dưới chữ ký kia đi. Sáu giờ ngân hàng lấy văn phòng của em. Boston sẽ không ai thuê kiến trúc sư vỡ nợ."

**S01_C** (10s) — Hannah gạt cây bút sang một bên, đầu ngón tay chặn lên chữ H có nét vòng trên tờ bảo lãnh. Qua vai Hannah: Sabine nhếch môi, khoe chiếc nhẫn trên tay mà không đáp.

**HANNAH:** "Nét vòng trên chữ H là của cô, Sabine. Cô đeo nhẫn của tôi mà giả luôn tên tôi."

**S01_D** (11s) — Cửa mở, Graham bước vào, giơ đỉnh tháp phát sáng giữa hai ngón tay, sắp nhét vào túi áo gi-lê; nụ cười của Preston tắt ngấm. Graham đứng sau ghế Hannah, đặt hôn ước dấu sáp đỏ xuống bàn trước mặt cô, mẩu giấy đỏ số 40 thò ra mép; tay kia nhét đỉnh tháp vào túi gi-lê.

**GRAHAM:** "Làm vợ tôi một năm đi, Hannah. Khoản nợ tôi sẽ gánh, và em trai tôi sẽ phải gọi cô là chị dâu."

**[LỰA CHỌN 1]**
* **1A (Cầm hôn ước lên, lật thẳng tới trang bốn mươi)** → `S01_INSPECT` *(đặt cờ CLAUSE_14_READ)*
* **1B (Giật nhẫn khỏi tay Sabine, đập vào lòng bàn tay Preston)** → `S01_TAUNT`

### S01_INSPECT · Điều khoản 14: Dao hai lưỡi của người vợ · 34s

*Đọc hôn ước: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Hannah cầm hôn ước lên, lật tới trang bốn mươi. Preston chồm qua bàn hất tập giấy bay tung tóe, Graham tóm chặt cổ tay hắn. Hannah đọc Điều khoản 14: người vợ được đóng băng và kiểm toán mọi tài khoản nhà Whitlock, kể cả của Graham, và một bản phác thảo tòa tháp trượt ra từ sau hôn ước.

**S01_INSPECT_A** (8s) — Graham đứng sát Hannah khi cô lật nhanh hôn ước tới trang bốn mươi; xa phía sau, một nhân viên ngân hàng và hai bảo vệ đứng im cạnh cửa, đồng hồ 5:58 mờ. Preston chồm qua bàn hất tung bản hôn ước khỏi tay Hannah, các trang kẹp giấy bay khắp phòng. Hannah chụp được trang bốn mươi giữa không trung, dòng chữ 'CLAUSE 14: AUDIT RIGHTS' hiện rõ.

**S01_INSPECT_B** (9s) — Graham tóm chặt cổ tay Preston giữa không trung, giữ khựng hắn lại. Cận cảnh Preston nhăn mặt vì bị siết chặt cổ tay.

**GRAHAM:** "Đụng vào cô ấy lần nữa, Preston, thì tối nay cậu tự giải thích với hội đồng."

**S01_INSPECT_C** (8s) — Cận cảnh tiêu đề 'CLAUSE 14: AUDIT RIGHTS', một đầu ngón tay dừng ngay dưới dòng chữ. Hannah khép môi, ngước mắt nhìn Graham. Cực cận bản phác thảo tòa tháp trên giấy can trượt ra từ sau hôn ước, nét chì mảnh của tòa nhà choán khung hình.

**HANNAH (VO):** "Điều khoản mười bốn: vợ nhà Whitlock được đóng băng và kiểm toán mọi tài khoản."

**S01_INSPECT_D** (9s) — Graham hơi cúi người sát Hannah đang cầm trang Điều khoản 14, ánh mắt trầm ổn; tay kia anh gập bản phác thảo giấy can trên bàn rồi nhét vào túi áo gi-lê.

**GRAHAM:** "Mọi tài khoản nhà Whitlock, kể cả của tôi. Hội đồng có thể sa thải tôi, nhưng không thể sa thải một người vợ."

**[LỰA CHỌN 2]**
* **2A (Đòi Graham mở sổ: tiền Harbor Point đã chảy đi đâu?)** → `S01_CLUE_HUB` *(đặt cờ STATEMENTS_FOUND)*
* **2B (Ký hôn ước ngay, trước hạn sáu giờ)** → `S03`

### S01_TAUNT · Giật nhẫn khỏi tay Sabine & Lời mời đọc trang bốn mươi · 30s

*Giật nhẫn: Từ `S01`*

> Hannah giật chiếc nhẫn khỏi ngón tay Sabine rồi đập vào lòng bàn tay Preston. Preston đeo ngay chiếc nhẫn lại vào tay Sabine, cười khẩy: sáu giờ ngân hàng niêm phong văn phòng, tên và khoản nợ vẫn là của cô. Graham bước lên đẩy bản hôn ước tới trước tay cô và bảo cô đọc trang bốn mươi.

**S01_TAUNT_A** (6s) — Hannah túm cổ tay Sabine, rút chiếc nhẫn khỏi ngón áp út của cô ta.

**S01_TAUNT_B** (9s) — Hannah đập chiếc nhẫn vào lòng bàn tay Preston rồi gập các ngón tay hắn lại. Cận cảnh gương mặt lạnh của Hannah, mắt rực lên.

**HANNAH:** "Giữ nhẫn đi, Preston. Đem bán đi. Anh sẽ cần tiền thuê luật sư."

**S01_TAUNT_C** (7s) — Preston đeo ngay chiếc nhẫn lại vào ngón áp út Sabine, cô ta giơ tay ra và bật cười. Preston gõ ngón tay hai lần lên tờ bảo lãnh nợ trước mặt Hannah.

**PRESTON:** "Cứ giữ lòng tự trọng. Khoản nợ vẫn mang tên em."

**S01_TAUNT_D** (8s) — Graham bước lên đứng cạnh Hannah, đẩy bản hôn ước có dấu sáp đỏ tới trước tay cô.

**GRAHAM:** "Đỡ giận chưa? Giờ thì đọc trang bốn mươi."

**[LỰA CHỌN 3]**
* **3A (Lật hôn ước tới trang bốn mươi)** → `S01_INSPECT` *(đặt cờ CLAUSE_14_READ)*
* **3B (Đứng yên, để ngân hàng tự gõ cửa)** → `S01_PRESSURE`
* **3C (Ký hôn ước luôn, khỏi đọc trang bốn mươi)** → `S03`

### S01_CLUE_HUB · Mười một lần rút ruột & Chữ H vòng của Sabine · 43s

*Đòi sổ dự án: Từ `S01_INSPECT`*

> Graham mở máy tính bảng: mười một lần rút tiền Harbor Point đều gửi đi từ máy tính của Preston lúc 2 giờ 13 sáng. Hannah đẩy bút và khăn giấy cho Sabine; Sabine tự mãn hỏi 'chữ H nào' rồi viết chữ H vòng, còn Graham gập tờ khăn nhét vào túi trong áo vest. Preston kéo Sabine chạy ra cửa, gào rằng Graham đã duyệt từng khoản; Graham chắn ngang khung cửa rồi quay sang Hannah: ngân hàng đã đứng ngay cửa, chỉ chữ ký của cô trên hôn ước mới cản được họ.

**S01_CLUE_HUB_A** (8s) — Graham mở khóa máy tính bảng trao cho Hannah (môi khép), anh đứng sát vai cô cùng nhìn màn hình. Cực cận màn hình 'HARBOR POINT WITHDRAWALS' với con số 11 thật lớn phía trên bảng rút tiền mờ. Cận cảnh Hannah, môi khép, mắt lướt xuống từng dòng, quai hàm siết lại.

**HANNAH (VO):** "Mười một lệnh chuyển tiền, đều mang chữ ký giả của tôi, đều gửi từ máy tính của Preston lúc hai giờ mười ba sáng."

**S01_CLUE_HUB_B** (6s) — Qua vai Hannah: cô rút tờ khăn giấy trắng từ dưới ly nước, đẩy cùng cây bút sang cho Sabine; Sabine nhếch môi nhìn tờ khăn.

**HANNAH:** "Ký tên tôi đi, Sabine. Cho mọi người thấy nó dễ cỡ nào."

**S01_CLUE_HUB_C** (5s) — Sabine tự mãn cầm cây bút máy, liếc về phía Hannah; Preston đứng cạnh khẽ gật đầu trấn an cô ta.

**SABINE:** "Rất sẵn lòng. Cô muốn chữ H nào?"

**S01_CLUE_HUB_D** (8s) — Cực cận tờ khăn giấy trên mặt bàn gỗ: 'Hannah Reed' do Sabine vừa viết, chữ H có nét vòng khổng lồ choán một phần ba khung hình. Graham, môi khép, gập đôi tờ khăn đã ký rồi nhét vào túi trong áo vest than, mắt vẫn nhìn Sabine. Cận cảnh Preston tái mặt khi nhìn nét chữ vòng.

**S01_CLUE_HUB_E** (7s) — Preston túm cổ tay Sabine lôi ra cửa, vừa lùi vừa gào. Graham bước vào mép khung, cánh tay chắn ngang khung cửa, chặn đứng Preston; phía sau, hai người mặc vest đen đứng im cạnh cửa, đồng hồ 5:58 mờ phía sau.

**PRESTON:** "Anh tôi duyệt từng lệnh chuyển tiền đấy! Hỏi anh ấy đi!"

**S01_CLUE_HUB_F** (9s) — Graham hạ tay khỏi khung cửa, nhìn qua vai Preston về phía Hannah ngoài khung và nói bình thản; Preston đứng sững ngay cửa, mồ hôi túa ra, tay vẫn còn giơ. Cận cảnh Hannah, môi khép, mắt chuyển từ cánh cửa xuống bản hôn ước và cây bút trên bàn, quai hàm siết lại.

**GRAHAM:** "Ngân hàng đã ở ngay cửa. Chỉ chữ ký của cô cản được họ."

**[LỰA CHỌN 4]**
* **4A (Tự tay ký hôn ước, rồi khoác tay Graham vào đại tiệc)** → `S03`
* **4B (Đưa máy tính bảng mười một lệnh chuyển tiền cho nhân viên ngân hàng)** → `S01_BANK`
* **4C (Gạt bút đi, không ký, mặc ngân hàng niêm phong văn phòng)** → `END_SEALED`

### S03 · Chị dâu bước vào đại tiệc: Màn chiếu & Ly rượu đổ · 44s

*Đã ký hôn ước: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_BANK`, `S01_TAUNT`, `S01_PRESSURE`*

> Hannah ký hôn ước bằng chữ H thẳng của chính mình, Graham bấm chuyển khoản trả nợ lúc 5:59. Tại đại tiệc, Preston bật màn chiếu hiện khoản bảo lãnh 2,4 triệu đô mang tên Hannah trước hơn chục chiếc điện thoại, rồi 'vô ý' hắt ly rượu vang lên áo cô. Graham khoác áo vest của anh lên người cô và thì thầm rằng nợ đã được trả; ngay sau đó hai thành viên hội đồng thuộc phe Preston giữ anh lại, bỏ cô một mình.

**S03_A** (11s) — Qua vai Hannah: tay cô cầm bút máy ký 'Hannah Reed' với chữ H thẳng, không vòng, lên dòng ký cuối hôn ước cạnh dấu sáp đỏ. Cận cảnh ngón cái Graham bấm gửi lệnh chuyển khoản; màn hình hiện dấu tích xanh; xa phía sau, nhân viên ngân hàng hạ tập hồ sơ xuống, hai bảo vệ đứng cạnh, mờ nét. Toàn cảnh phòng tiệc rực rỡ, Hannah khoác tay Graham bước vào giữa hai hàng khách đang ngoái nhìn, điện thoại khách quay hết về phía họ.

**S03_B** (11s) — Preston đứng trên bục nâng ly; màn chiếu sau lưng hắn hiện tên Hannah cùng khoản bảo lãnh 2,4 triệu đô, hơn chục vị khách giơ điện thoại lên quay. Cận cảnh Hannah đứng sững, môi khép, ánh đèn điện thoại lấp loáng trên mặt.

**PRESTON:** "Xin hãy chào đón cô dâu của anh trai tôi! Tiếc là tên cô ấy đang gánh hai triệu bốn trăm nghìn đô nợ."

**S03_C** (9s) — Graham cúi sát tai Hannah thì thầm ở bàn chủ tọa, tay đặt lên mu bàn tay cô đang siết khăn bàn. Preston đi ngang bàn chủ tọa, 'vô ý' nghiêng ly rượu vang làm đổ lên áo lụa của Hannah, rồi chìa tay mời nhảy đầy mỉa mai.

**GRAHAM:** "Để cậu ta nâng ly. Khoản nợ đã được trả lúc 5:59. Cười đi em."

**S03_D** (7s) — Graham cởi áo vest than, giữ mở sau lưng Hannah; cô xỏ tay vào ống tay áo, tấm áo che vết rượu đỏ trên áo cô.

**S03_E** (6s) — Hai thành viên hội đồng mặc tuxedo đen giữ chặt hai cánh tay Graham kéo anh rời bàn chủ tọa; Hannah ngồi lại một mình.

**HANNAH (VO):** "Người duy nhất cứu được tôi vừa bị kéo đi."

**[LỰA CHỌN 5]**
* **5A (Rời khỏi bàn chủ tọa một mình)** → `S03_TERMS`
* **5B (Bỏ tiệc ngay, nợ đã trả là đủ)** → `END_BITTERSWEET`
* **5C (Nhận lời mời nhảy của Preston để hắn ngậm miệng)** → `END_KARMA` *(khi CHƯA có cờ CLAUSE_14_READ (1A / 3A / 6B))*

### S01_PRESSURE · Đồng hồ 5:58 & Bảo vệ ngân hàng · 32s

*Sức ép từ ngân hàng: Từ `S01_TAUNT`*

> Đồng hồ chỉ 5:58. Nhân viên ngân hàng cùng hai bảo vệ bước vào phòng họp, Preston thở phào và ép cô ký giấy bảo lãnh. Hannah nhận ra mình bị đòi nợ bằng chính chữ ký giả của hắn. Graham đặt hôn ước cùng cây bút trước mặt cô, nhưng nhấn mạnh: cô phải tự chọn.

**S01_PRESSURE_A** (6s) — Cực cận đồng hồ số treo tường trên cửa phòng họp hiện 5:58, dấu hai chấm nhấp nháy. Một nhân viên ngân hàng cầm tập hồ sơ cùng hai bảo vệ mặc vest đen thường phục bước vào phòng họp. Cận cảnh Preston thở phào, khóe môi nhếch lên.

**S01_PRESSURE_B** (9s) — Preston chống tay lên bàn, cúi sát Hannah, tay kia chỉ lên đồng hồ. Cận cảnh Hannah, môi khép, không nhìn đi đâu.

**PRESTON:** "Nghe đồng hồ chưa? Ký giấy bảo lãnh thì họ đi."

**S01_PRESSURE_C** (8s) — Hannah khép môi, nhìn từ hai bảo vệ ngoài khung xuống tờ bảo lãnh giả trên bàn, quai hàm siết lại.

**HANNAH (VO):** "Hắn giả chữ ký của tôi, vậy mà ngân hàng lại cử bảo vệ tới đòi nợ tôi."

**S01_PRESSURE_D** (9s) — Graham đặt bản hôn ước có dấu sáp đỏ cùng cây bút máy xuống trước mặt Hannah, đứng cạnh chờ cô quyết định.

**GRAHAM:** "Sáu giờ là của họ. Trang bốn mươi là của cô. Chọn đi, Hannah."

**[LỰA CHỌN 6]**
* **6A (Ký ngay, trước khi kim đồng hồ chạm sáu giờ)** → `S03`
* **6B (Bỏ chuyện ký, lật tới trang bốn mươi)** → `S01_INSPECT` *(đặt cờ CLAUSE_14_READ · khi CHƯA có cờ CLAUSE_14_READ (1A / 3A / 6B))*
* **6C (Không ký, mặc ngân hàng niêm phong văn phòng)** → `END_SEALED`

### S01_BANK · Bằng chứng đụng phải bức tường ngân hàng · 15s

*Đưa bằng chứng cho ngân hàng: Từ `S01_CLUE_HUB`*

> Hannah chìa máy tính bảng với mười một lệnh chuyển tiền cho nhân viên ngân hàng đã chờ ở cửa, đồng hồ chỉ 5:59. Ông ta lắc đầu đẩy máy tính bảng trở lại: phải chờ xét duyệt vài tuần, không kịp trước sáu giờ. Graham nhắc lại thỏa thuận: cô ký, anh gánh nợ, cô nắm quyền kiểm toán. Cô có thể ký, hoặc không ký và để ngân hàng niêm phong văn phòng lúc sáu giờ.

**S01_BANK_A** (6s) — Hannah chìa máy tính bảng sáng các dòng rút tiền cho nhân viên ngân hàng đứng ở cửa; hai bảo vệ vest đen đứng sau ông ta, đồng hồ cạnh cửa chỉ 5:59. Cận cảnh nhân viên ngân hàng lắc đầu, đẩy máy tính bảng trở lại mặt bàn chưa nhận rồi gõ ngón tay lên một tờ biểu mẫu in sẵn: phải chờ xét duyệt.

**HANNAH (VO):** "Mười một lệnh chuyển tiền giả mạo. Ngân hàng đòi xét duyệt mất nhiều tuần."

**S01_BANK_B** (9s) — Graham đứng cạnh Hannah, đặt một tay lên bản hôn ước có dấu sáp đỏ trước mặt cô; Hannah cầm bút lơ lửng trên trang ký, môi khép, còn do dự. Cận cảnh Hannah, môi khép, mắt hẹp lại đầy quyết tâm khi hạ cây bút xuống trang ký.

**GRAHAM:** "Cô thấy rồi đấy. Ký đi, tôi gánh nợ. Cô nắm quyền kiểm toán."

**[LỰA CHỌN 7]**
* **7A (Ký hôn ước, nắm lấy quyền kiểm toán)** → `S03`
* **7B (Không ký, mặc ngân hàng niêm phong văn phòng)** → `END_SEALED`

### S03_TERMS · Bẫy một điệu nhảy với 'người em chồng sai' · 35s

*Sau ly rượu đổ: Từ `S03`*

> Graham bị giữ xa, Preston chặn Hannah cạnh bàn phụ và mời cô nhảy một bài. Sabine hất cằm về phía phóng viên và mỉa mai: 'Cười cho ống kính đi, chị dâu.' Nếu Hannah nắm tay hắn, đèn flash sẽ nổ và Graham bị giữ chặt, bất lực nhìn theo.

**S03_TERMS_A** (11s) — Preston chặn trước mặt Hannah cạnh bàn phụ, chìa bàn tay mời nhảy. Cận cảnh nụ cười gượng của Preston, mắt liếc về phía đám phóng viên.

**PRESTON:** "Graham trả được nợ cho em, Hannah, nhưng không mua nổi hội đồng. Nhảy với anh một bài, họ sẽ im."

**S03_TERMS_B** (9s) — Sabine bước ra cạnh Preston, hất cằm về phía hai phóng viên đang giơ máy ảnh; chiếc nhẫn bạch kim lấp lánh trên ngón tay cô ta. Cận cảnh Hannah, môi khép, nhìn xuống bàn tay Preston đang chìa ra, ánh mắt tính toán.

**SABINE:** "Cười cho ống kính đi, chị dâu."

**S03_TERMS_C** (8s) — Preston túm cổ tay Hannah, kéo cô về phía sàn khiêu vũ. Cận cảnh Hannah gồng người chống lại, nghiến răng. Ở đầu kia phòng, hai thành viên hội đồng vẫn giữ chặt Graham; anh nhìn về phía cô, bất lực.

**S03_TERMS_D** (7s) — Bàn tay Hannah lơ lửng, run nhẹ, ngay trên lòng bàn tay Preston đang chìa ra.

**[LỰA CHỌN 8]**
* **8A (Nắm tay Preston, nhảy một bài để hắn buông ra)** → `END_KARMA` *(khi CHƯA có cờ CLAUSE_14_READ (1A / 3A / 6B))*
* **8B (Giật tay ra, bước thẳng lên bục lấy micro)** → `S02_BRINK` *(cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc điều khoản 14 trong hôn ước trước
* **8C (Hất tay Preston ra, bỏ về giữa tiếng xì xào)** → `END_BITTERSWEET`

### S02_BRINK · Điều khoản 14 trên bục phát biểu · 34s

*Viện điều khoản 14: Từ `S03_TERMS`*

> Hannah giật tay khỏi Preston, sải bước lên bục, đặt trang Điều khoản 14 lên giá micro và tuyên bố kiểm toán mọi tài khoản nhà Whitlock, bắt đầu từ tài khoản của chồng mình, Graham. Preston gào lên chế nhạo, còn Graham hất tay hai thành viên hội đồng, bước lên đặt máy tính bảng vào tay cô và nói mười một lệnh chuyển tiền đều nằm trong đó.

**S02_BRINK_A** (7s) — Máy theo Hannah: cô giật cổ tay khỏi tay Preston rồi sải thẳng lên bục phát biểu, trang Điều khoản 14 trong tay, khách khứa đồng loạt ngoái nhìn.

**S02_BRINK_B** (9s) — Hannah đặt trang Điều khoản 14 lên giá đỡ, nói thẳng vào micro. Cận cảnh Preston tái mặt, ngước nhìn lên bục, môi mím chặt.

**HANNAH:** "Điều khoản mười bốn. Tối nay tôi kiểm toán mọi tài khoản nhà Whitlock, bắt đầu từ tài khoản của chồng tôi, Graham."

**S02_BRINK_C** (10s) — Preston chỉ tay lên bục gào lớn, Sabine bám chặt cánh tay hắn, lo lắng liếc nhìn bốn vị khách xung quanh. Hannah nhìn xuống từ bục, không nao núng.

**PRESTON:** "Điều khoản đó là trò hề! Hội đồng sẽ nghiền nát em trước Giáng sinh!"

**S02_BRINK_D** (8s) — Graham thoát khỏi hai thành viên hội đồng, bước lên bục đứng sát sau lưng Hannah, đặt máy tính bảng sáng đầy các dòng số vào tay cô và nói khẽ.

**GRAHAM:** "Mười một lệnh chuyển tiền của Harbor Point, đều gửi từ máy Preston. Tất cả nằm trong này."

**[LỰA CHỌN 9]**
* **9A (Để Preston cầm micro, nghe hắn tự nói)** → `S02` *(cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc điều khoản 14 trong hôn ước trước
* **9B (Gọi Sabine lên bục, dọa đọc to mười một lệnh chuyển tiền)** → `S04_BROADCAST` *(cần cờ STATEMENTS_FOUND: đi 2A)* · khi bị khóa: Cần xem các lệnh chuyển tiền Harbor Point và bắt Sabine viết chữ H vòng trước
* **9C (Đọc to danh sách trên micro, khỏi cần bằng chứng)** → `END_BACKFIRE`

### S02 · Kẻ ác quay lưng với nhau: Vé máy bay chín giờ · 37s

*Preston cầm micro: Từ `S02_BRINK`*

> Preston giật micro, đổ hết tội cho Sabine. Sabine giận dữ đập hai tấm vé máy bay chín giờ lên bục: hắn bảo cô làm, mọi tin nhắn đều nằm trong điện thoại cô. Hannah chốt hạ trong lòng rằng hai kẻ đã thôi bao che cho nhau; Graham đứng sát bên cô.

**S02_A** (10s) — Preston giật micro, chỉ thẳng vào mặt Sabine, vẻ hoảng loạn. Cận cảnh Sabine sững sờ, nụ cười tắt hẳn.

**PRESTON:** "Sabine giả chữ ký đấy! Cô ta là trợ lý của chính Hannah, tôi có thấy gì đâu!"

**S02_B** (11s) — Sabine quay phắt lại hét vào mặt Preston, tay nắm chặt hai tấm vé máy bay. Cực cận hai tấm vé máy bay bị đập xuống mặt bục gỗ, cạnh micro.

**SABINE:** "Anh bảo tôi làm! Anh hứa chuyến bay chín giờ! Tin nhắn còn nguyên trong điện thoại tôi!"

**S02_C** (7s) — Hannah đứng ở bục giọng lạnh lùng, một tay đặt bên cạnh hai tấm vé.

**HANNAH:** "Hai người lên kế hoạch bỏ trốn. Tôi lên kế hoạch kiểm toán."

**S02_D** (9s) — Graham đứng cạnh Hannah ở bục, ánh mắt ấm và đầy uy lực; Hannah khép môi, mắt nhìn thẳng ra sảnh.

**HANNAH (VO):** "Họ đã thôi bao che cho nhau. Giờ tôi quyết định chuyện này kết thúc ra sao."

**[LỰA CHỌN 10]**
* **10A (Bắt Sabine viết tên Hannah trước mặt cả sảnh)** → `S04_BROADCAST` *(cần cờ STATEMENTS_FOUND: đi 2A)* · khi bị khóa: Cần xem các lệnh chuyển tiền Harbor Point và bắt Sabine viết chữ H vòng trước
* **10B (Bắt Preston tự tay viết lời thú tội)** → `END_REDEEM` *(cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc điều khoản 14 trong hôn ước trước
* **10C (Nhận lại tờ bảo lãnh đã tất toán, rời khỏi sảnh)** → `END_BITTERSWEET`

### S04_BROADCAST · Sabine phải viết tên Hannah trước hai trăm khách · 42s

*Bắt Sabine viết: Từ `S02_BRINK`, `S02`*

> Hannah gọi Sabine lên bục, đặt cây bút và tấm thiệp bàn tiệc trắng trước mặt cô ta, và dọa đọc to mười một lệnh chuyển tiền nếu cô ta không viết. Dưới ánh mắt hai trăm khách quý, Sabine run tay viết tên Hannah, và chữ H có nét vòng lộ ra, giống hệt tờ khăn giấy ở phòng họp, nơi chính cô ta đã hỏi Hannah muốn chữ H nào. Preston chồm lên chộp tấm thiệp, Graham ập tay xuống ghim nó lại rồi đẩy hắn lùi; Preston quay sang đổ tội cho Graham, còn Graham im lặng không đáp.

**S04_BROADCAST_A** (9s) — Hannah ra lệnh ở bục; Sabine run rẩy bước lên, nhìn tấm thiệp trắng và cây bút Hannah đẩy tới trước mặt. Qua vai Sabine: bàn tay run run viết xong 'Hannah Reed' lên tấm thiệp bàn tiệc, chữ H có nét vòng lớn, mực còn ướt.

**HANNAH:** "Lên đây, Sabine. Viết tên tôi, không thì tôi đọc to cả mười một lệnh chuyển tiền."

**S04_BROADCAST_B** (6s) — Preston chồm qua bục, vươn tay chộp tấm thiệp bàn tiệc vừa viết; Sabine lùi một bước, ôm hai tấm vé máy bay vào ngực. Bàn tay Graham ập xuống ghim tấm thiệp vào mặt bục, tay kia đẩy Preston lùi lại; anh không nói, mắt vẫn nhìn Hannah.

**S04_BROADCAST_C** (10s) — Hannah rút tờ khăn giấy đã gập từ túi trong áo vest Graham đang khoác trên người, đặt cạnh tấm thiệp, nói thẳng vào Sabine. Cận cảnh Sabine cắn môi, mắt đỏ hoe, không dám nhìn lên.

**HANNAH:** "Cô hỏi tôi muốn chữ H nào, Sabine. Cùng nét vòng, cùng bàn tay. Mười một lệnh chuyển tiền mang chữ ký giả."

**S04_BROADCAST_D** (10s) — Preston chỉ tay về phía Graham, mồ hôi túa ra trên trán. Cận cảnh Graham im lặng, ánh mắt không rời Hannah.

**PRESTON:** "Hỏi Graham ai duyệt các lệnh chuyển tiền! Anh tôi dùng tờ hôn ước đó để mua cô ấy!"

**S04_BROADCAST_E** (7s) — Hannah quay đầu thật chậm về phía Graham, nụ cười chiến thắng tắt đi; anh không phân bua, ánh mắt không rời cô, cả sảnh im phăng phắc.

**[LỰA CHỌN 11]**
* **11A (Nhìn thẳng Graham, hỏi: anh có duyệt những khoản đó không?)** → `S06_BOSS_SHOWDOWN`
* **11B (Bỏ qua Graham, ép Sabine và Preston khai ngay)** → `END_REDEEM` *(cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc điều khoản 14 trong hôn ước trước

### S06_BOSS_SHOWDOWN · Kiểm toán Graham trước & Điệu nhảy đầu tiên · 53s

*Đối chất với Graham: Từ `S04_BROADCAST`*

> Graham nói thẳng lệnh duyệt đó gửi từ máy Preston lúc hai giờ mười ba, đưa cô thẻ truy cập ghi 'LOG 02:13' rồi yêu cầu cô kiểm toán anh trước. Hannah chạm thẻ vào máy tính bảng, đóng băng toàn bộ tài khoản của Graham ngay giữa sảnh và gửi bản kiểm toán tới ngân hàng; màn hình báo kết quả: Graham không duyệt khoản nào. Điều khoản 14 cắt cả hai chiều, và anh vẫn đứng đó. Trong điệu nhảy đầu tiên, Graham đưa cô bản phác thảo tòa tháp hai năm trước, nét vẽ của chính cô, rồi ấn vào tay cô một phong bì ghi 'PAGE 41' và nhắc rằng Điều khoản mười lăm còn trống. Preston lùi ra cửa nhưng bị hai bảo vệ ngân hàng chặn lại và kèm ngược về bàn chủ tọa, còn Sabine ôm điện thoại đi theo.

**S06_BOSS_SHOWDOWN_A** (11s) — Graham đối diện Hannah trên bục, đặt tấm thẻ truy cập đen ghi 'LOG 02:13' vào lòng bàn tay cô, bỏ hết vẻ lạnh lùng. Cận cảnh Hannah, môi khép, tìm sự thật trong mắt anh.

**GRAHAM:** "Lệnh duyệt đó rời máy Preston lúc hai giờ mười ba. Thẻ này mở nhật ký ngân hàng. Hãy kiểm toán anh trước."

**S06_BOSS_SHOWDOWN_B** (7s) — Hannah áp thẻ đen của Graham lên máy tính bảng rồi chạm dứt khoát vào nút đóng băng đỏ. Cực cận màn hình máy tính bảng: một dải đỏ 'ACCOUNTS FROZEN' cùng ổ khóa trắng. Cực cận màn hình máy tính bảng: một dải xanh lớn 'GRAHAM APPROVALS: 0'.

**S06_BOSS_SHOWDOWN_C** (10s) — Hannah giữ máy tính bảng thấp trước ngực, nói lạnh lùng về phía Preston ngoài khung. Khách ồ lên, Preston lảo đảo lùi lại, lời đổ tội cho Graham không còn chỗ đứng.

**HANNAH:** "Xong. Graham không duyệt khoản nào, và ngân hàng đã nhận bản kiểm toán. Giờ anh còn đổ tội cho ai?"

**S06_BOSS_SHOWDOWN_D** (11s) — Giữa điệu nhảy, Graham rút bản phác thảo giấy can đã gấp từ túi gi-lê, đặt vào tay Hannah: nét vẽ của chính cô. Toàn cảnh điệu nhảy đầu tiên: Graham và Hannah đung đưa, xoay nửa vòng thật chậm giữa sàn gỗ trống, khách đứng lặng quanh rìa sàn.

**GRAHAM:** "Hai năm trước em phác tòa tháp này. Anh giữ nó. Trang bốn mươi để không ai ký thay em nữa."

**S06_BOSS_SHOWDOWN_E** (9s) — Graham ấn một phong bì kem ghi 'PAGE 41' vào lòng bàn tay Hannah rồi khép các ngón tay cô lại. Cận cảnh Hannah, môi khép, nhìn xuống phong bì 'PAGE 41' trong tay, ngón cái đặt lên nắp phong bì.

**GRAHAM:** "Khi nào sẵn sàng thì mở nó. Điều khoản mười lăm còn trống. Em tự viết đi."

**S06_BOSS_SHOWDOWN_F** (5s) — Preston lùi dần ra phía cửa lớn, Sabine lẽo đẽo sau lưng hắn. Hai bảo vệ ngân hàng chắn cửa rồi kèm Preston quay ngược về phía bàn chủ tọa, không hề túm tay hắn; Sabine đi theo sau, ôm chặt điện thoại vào ngực.

**[LỰA CHỌN 12]**
* **12A (Viết Điều khoản 15, rồi nghe máy ngân hàng)** → `END_TRUE_SUPREME`
* **12B (Bắt Preston tự viết lời thú tội lên tấm thiệp bàn tiệc)** → `END_REDEEM` *(cần cờ CLAUSE_14_READ: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc điều khoản 14 trong hôn ước trước
* **12C (Mở phong bì Graham vừa nhét vào tay)** → `S07_PAGE41`

### S07_PAGE41 · Trang 41: Mảnh đất đứng tên em · 23s

*Mở phong bì Trang 41: Từ `S06_BOSS_SHOWDOWN`*

> Hannah mở phong bì 'PAGE 41': trượt ra giấy chủ quyền mảnh đất Harbor Point. Graham nói hai năm trước anh đã âm thầm mua mảnh đất và để cô đứng tên, nhưng hội đồng đã đóng băng nó và kiểm toán của cô vừa mở nó ra; mô hình tòa tháp gãy đỉnh mà anh cho mang từ phòng họp xuống đã đặt sẵn trên bàn chủ tọa. Cô phải chọn: nhận lại đỉnh tháp và tòa tháp, hay cầm bút viết Điều khoản mười lăm rồi nghe máy ngân hàng.

**S07_PAGE41_A** (7s) — Hannah mở phong bì 'PAGE 41': tờ giấy chủ quyền mảnh đất gấp đôi trượt ra lòng bàn tay; sau lưng cô, mô hình tòa tháp gãy đỉnh đã đứng sẵn trên bàn chủ tọa.

**S07_PAGE41_B** (10s) — Graham đứng đối diện Hannah, giọng trầm và chân thành; mô hình tòa tháp gãy đỉnh đứng trên bàn chủ tọa giữa hai người, Hannah cầm giấy chủ quyền. Cận cảnh Hannah, mắt long lanh, môi khép.

**GRAHAM:** "Anh cho mang mô hình xuống đây. Hai năm trước anh mua mảnh đất này, đứng tên em."

**S07_PAGE41_C** (6s) — Cận cảnh Graham, giọng trầm, ánh mắt không rời Hannah.

**GRAHAM:** "Hội đồng đã đóng băng nó. Kiểm toán của em sẽ mở nó ra."

**[LỰA CHỌN 13]**
* **13A (Nhận lại đỉnh tháp từ Graham, lắp vào mô hình)** → `END_PAGE_41`
* **13B (Cầm bút, viết Điều khoản 15, rồi nghe máy ngân hàng)** → `END_TRUE_SUPREME`

---

### HỆ THỐNG KẾT CỤC

#### END_SEALED · BITTERSWEET ENDING – Sáu giờ, văn phòng bị niêm phong *(Bittersweet)*

Hannah không ký. Sáu giờ, nhân viên ngân hàng cùng hai bảo vệ niêm phong văn phòng của cô; Preston và Sabine rời phòng họp với hai vé máy bay. Graham ở lại, đặt bản hôn ước chưa ký cùng cây bút trước mặt cô, mẩu giấy số 40 vẫn thò ra mép giấy: lời đề nghị chưa hết hạn.

**END_SEALED_A** (9s) — Nhân viên ngân hàng cầm tập hồ sơ cùng hai bảo vệ rời phòng họp qua cửa; Hannah đứng một mình bên bàn gỗ, tay trống, môi khép. Preston nhếch mép bước ra cửa, Sabine giơ hai vé máy bay lên cạnh má và cười.

**HANNAH (VO):** "Tôi giữ nguyên tên mình, không ký. Sáu giờ, ngân hàng niêm phong văn phòng của tôi, và tôi đứng đó với hai bàn tay trắng."

**END_SEALED_B** (11s) — Graham đặt bản hôn ước chưa ký, mẩu giấy đỏ số 40 thò ra mép, cùng cây bút máy xuống bàn trước mặt Hannah đang ngồi, hai tay đặt trong lòng. Cận cảnh Hannah, môi khép, mắt chuyển từ cánh cửa vừa khép lại xuống bản hôn ước, một đầu ngón tay đặt lên mép giấy, chưa nhấc cây bút.

**GRAHAM:** "Trang bốn mươi vẫn mở, Hannah. Lời đề nghị của tôi cũng vậy."

*Sau kết cục: ⏪ Quay lại trước sáu giờ, cầm bút ký hôn ước → `S03` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Sạch nợ nhưng chưa vạch trần tận gốc *(Bittersweet)*

Graham viết PAID lên tờ bảo lãnh 2,4 triệu đô và trả lại sự trong sạch cho Hannah, mong cô ở lại. Cô cởi áo vest của anh, để lại trên ghế rồi rời đi khi Preston chưa phải trả giá: hắn vẫn đứng vững còn Sabine cúi gằm mặt bên cạnh. Ở bàn chủ tọa, Graham một mình đặt đỉnh tháp trước chiếc ghế trống của cô và nhìn ra cửa, chờ.

**END_BITTERSWEET_A** (7s) — Graham, tay áo nhàu vì vừa gạt hai giám đốc, dùng bút máy viết chữ PAID lớn chéo lên tờ bảo lãnh nợ.

**END_BITTERSWEET_B** (11s) — Graham trao tờ bảo lãnh đã tất toán cho Hannah, ánh mắt đầy tiếc nuối; Hannah cúi nhìn tờ giấy, lòng còn vướng bận. Cận cảnh Graham nhìn vết rượu đỏ trên áo cô (ngoài khung), rồi quay mặt đi để nhường cô tự quyết.

**GRAHAM:** "Tên em đã sạch, Hannah. Em không nợ anh gì cả, kể cả một năm ấy. Anh vẫn mong em ở lại."

**END_BITTERSWEET_C** (14s) — Hannah tuột hai tay khỏi áo vest của Graham, đặt lên lưng ghế chủ tọa; vết rượu đỏ lộ ra. Ở đầu kia bàn, Preston siết ly rượu chưa uống, mím môi nhìn theo Hannah; Sabine đứng cạnh, cúi gằm mặt. Hannah khép môi bước ra cửa đại sảnh, vài khách xì xào phía sau. Ở bàn chủ tọa, Graham một mình đặt đỉnh tháp phát sáng lên mặt bàn trước chiếc ghế trống của Hannah, rồi ngước nhìn cánh cửa đại sảnh, ánh mắt chờ đợi.

**HANNAH (VO):** "Graham đã rửa sạch tên tôi. Preston vẫn còn nợ tôi tất cả. Vậy mà tôi lại bước đi."

*Sau kết cục: Quay lại phòng họp, lần này lật tới trang bốn mươi → `S01_INSPECT` · Quay lại phòng họp, bắt Sabine lộ chữ H vòng → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Nhảy vào bẫy 'em chồng sai' *(Karma)*

Vì chưa đọc Điều khoản 14 mà đã nắm tay Preston nhảy, Hannah bị phóng viên chụp trong tay 'người em chồng sai': sáng hôm sau tờ báo lá cải sẽ lên tít 'THE WRONG BROTHER', hội đồng có cớ gọi cuộc hôn nhân là giả. Preston khoác tay Sabine cầm hai vé máy bay chín giờ bước ra cửa.

**END_KARMA_A** (7s) — Toàn cảnh: Preston ôm Hannah giữa sàn khiêu vũ, đèn flash của phóng viên nổ liên hồi quanh hai người. Cực cận trang nhất tờ báo lá cải số sáng mai: tít 'THE WRONG BROTHER' trên tấm ảnh trắng đen cô dâu trong tay em chồng.

**END_KARMA_B** (11s) — Preston buông tay Hannah, nhếch mép đắc thắng, vuốt lại khăn túi. Preston khoác tay Sabine quay ra cửa, Sabine giơ hai tấm vé máy bay lên cười.

**PRESTON:** "Quá dễ! Tối nay hội đồng sẽ có tấm ảnh này, còn chuyến bay của bọn em cất cánh lúc chín giờ. Cảm ơn nhé, chị dâu!"

**END_KARMA_C** (10s) — Hannah khép môi đứng một mình giữa sàn khiêu vũ đã vắng, nhìn bản hôn ước chưa mở trong tay.

**HANNAH (VO):** "Tôi đã nhảy vào bẫy của hắn mà chưa đọc trang bốn mươi. Graham đã bảo tôi phải đọc nó."

*Sau kết cục: Quay lại phòng họp, lần này lật tới trang bốn mươi → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_BACKFIRE · SPECIAL ENDING – Một danh sách không phải bằng chứng *(Kết phụ)*

Hannah đọc to danh sách lệnh chuyển tiền Harbor Point trên micro khi chưa có chữ ký giả nào làm bằng chứng. Preston thản nhiên thách cô đưa ra một chữ ký giả duy nhất và đổ rằng anh trai hắn đã duyệt mọi khoản; cô không còn gì trong tay, còn cả sảnh quay điện thoại về phía Graham đang đứng im bên cạnh cô.

**END_BACKFIRE_A** (9s) — Hannah giơ cao máy tính bảng ở bục, màn hình nghiêng về phía khách, giọng vang khắp sảnh. Cận cảnh Preston thản nhiên giữa đám đông, môi mím, không nhúc nhích.

**HANNAH:** "Preston đã rút ruột Harbor Point. Mọi lệnh chuyển tiền đều nằm trong máy tính bảng này!"

**END_BACKFIRE_B** (10s) — Preston dang hai tay về phía khách, giọng bình thản như người bị oan. Cận cảnh Hannah từ từ hạ tay xuống, môi khép, không có chữ ký nào trong tay.

**PRESTON:** "Cho tôi xem một chữ ký giả thôi! Mọi lệnh chuyển tiền trong danh sách đó đều có anh tôi duyệt!"

**END_BACKFIRE_C** (11s) — Toàn cảnh sảnh tiệc: hơn chục vị khách quay điện thoại về phía bục, nơi Graham đứng im cạnh Hannah. Cận cảnh Graham, môi khép, quai hàm siết lại, nhìn thẳng về phía hàng điện thoại.

**HANNAH (VO):** "Một danh sách không phải bằng chứng. Tôi có tờ vay giả và chữ H vòng mà chẳng dùng cái nào."

*Sau kết cục: ⏪ Quay lại phòng họp, tìm bằng chứng chữ H trước → `S01_CLUE_HUB` · ⏪ Quay lại bục, gọi Sabine viết tên Hannah → `S04_BROADCAST` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Lời thú tội viết tay & Điện thoại của Sabine *(Redemption)*

Khi mưu đồ sụp đổ và chuyến bay chín giờ coi như hỏng, Sabine đặt điện thoại chứa mọi tin nhắn của Preston lên bục. Hannah giơ chiếc điện thoại ấy ra trước mặt Preston và đòi hắn tự tay viết lời thú tội lên tấm thiệp bàn tiệc, không thì cô đọc to những gì hắn nhắn cho Sabine. Preston viết; cả sảnh giơ điện thoại quay hắn, còn Graham gập tấm thiệp thú tội cất vào túi gi-lê rồi kéo ghế chủ tọa mời Hannah ngồi.

**END_REDEEM_A** (8s) — Sabine cúi đầu đặt điện thoại lên bục gỗ, tay kia siết hai tấm vé máy bay nhàu.

**SABINE:** "Preston hứa tôi chuyến bay chín giờ rồi lợi dụng tôi. Mọi thứ nằm trong điện thoại này."

**END_REDEEM_B** (6s) — Hannah giơ chiếc điện thoại lấy từ bục ra trước mặt Preston, tay kia chỉ cây bút xuống tấm thiệp trắng trên bục; Preston nhìn màn hình, tái mặt.

**HANNAH:** "Viết đi, Preston. Không thì tôi đọc to những gì anh nhắn cho cô ta."

**END_REDEEM_C** (8s) — Preston đứng cúi đầu bên bục, mắt dán vào điện thoại Hannah đang giơ, tay run run viết lên tấm thiệp. Graham đứng sát bên Hannah, cả hai nhìn Preston viết.

**PRESTON:** "Thôi được. Tôi bắt Sabine giả chữ ký. Bỏ điện thoại xuống đi."

**END_REDEEM_D** (10s) — Preston đứng một mình bên bục, tấm thiệp thú tội trước mặt, đầu cúi gằm; hơn chục vị khách giơ điện thoại quay hắn, đèn flash nháy lên mặt hắn. Graham gập tấm thiệp thú tội, nhét vào túi áo gi-lê, rồi kéo chiếc ghế chủ tọa cho Hannah ngồi xuống cạnh anh.

**HANNAH (VO):** "Preston tự ký bản án của mình. Graham kéo ghế cho tôi, và lần này tôi ngồi xuống."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Điều khoản 15 & Cuộc gọi của ngân hàng *(True)*

Hannah cầm bút viết 'Điều khoản 15: bữa tối' ở lề hôn ước và ký bằng chữ H thẳng của chính mình. Điện thoại ngân hàng reo vì bản kiểm toán của Hannah đã tới tay họ; cô đẩy nó qua bàn cho Preston. Chính những bảo vệ hắn từng gọi tới đòi nợ cô giờ đứng chắn sau ghế hắn, hồ sơ ngân hàng nằm trước mặt hắn, còn Sabine tái mét tháo nhẫn đặt cạnh tập hồ sơ. Graham đặt đỉnh tháp vào tay cô, mời cô bữa tối; Hannah đồng ý ngay tại bàn và bắt đầu viết Điều khoản 16.

**END_TRUE_SUPREME_A** (5s) — Cận cảnh ngòi bút máy viết dòng 'CLAUSE 15: DINNER' ở lề hôn ước. Điện thoại của Hannah reo và sáng trên mặt bàn.

**END_TRUE_SUPREME_B** (11s) — Hannah dùng một ngón tay đẩy chiếc điện thoại đang reo qua mặt bàn về phía Preston. Tập hồ sơ xanh nằm trước mặt Preston; Sabine tái mét tháo nhẫn đặt cạnh tập hồ sơ; hai bảo vệ vest đen đứng sau ghế hắn, chắn lối ra cửa.

**HANNAH:** "Ngân hàng gọi đấy, Preston. Anh gọi bảo vệ tới đòi nợ tôi. Họ đến đòi nợ anh."

**END_TRUE_SUPREME_C** (9s) — Graham đặt đỉnh tháp phát sáng lên lòng bàn tay Hannah; cô mỉm cười rạng rỡ dưới ánh đèn chùm. Cận cảnh Hannah mỉm cười ấm áp, các ngón tay khép lại quanh đỉnh tháp đang sáng.

**GRAHAM:** "Vậy bữa tối nay nhé. Em chọn bàn, em viết thực đơn. Đồng ý chứ?"

**END_TRUE_SUPREME_D** (10s) — Cận cảnh Hannah nhìn thẳng vào Graham, mỉm cười chắc chắn khi nhận lời. Cực cận ngòi bút của Hannah bắt đầu một dòng mới dưới dòng Điều khoản 15 rồi dừng giữa chừng.

**HANNAH:** "Đồng ý. Trang bốn mươi mốt cứ để đó. Điều khoản mười sáu là của em."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_PAGE_41 · SPECIAL ENDING – Trang 41 — Tòa tháp luôn là của em *(Kết phụ)*

Hai bảo vệ ngân hàng dẫn Preston và Sabine ra khỏi sảnh, Hannah không quay đầu lại. Graham đặt đỉnh tháp phát sáng vào tay cô; Hannah lắp nó vào mô hình tòa tháp gãy đỉnh trên bàn chủ tọa và tòa tháp sáng lên nguyên vẹn.

**END_PAGE_41_A** (7s) — Toàn cảnh cửa đại sảnh sau bàn chủ tọa: hai bảo vệ ngân hàng mặc vest đen dẫn Preston và Sabine ra ngoài, mỗi người một bên; Preston mặt xám ngắt, Sabine tái mét. Cận cảnh Hannah môi khép, mắt hướng về Graham, không nhìn theo cánh cửa phía sau lưng.

**HANNAH (VO):** "Ngân hàng đã nhận bản kiểm toán của tôi. Bảo vệ lo phần còn lại."

**END_PAGE_41_B** (10s) — Graham đặt đỉnh tháp phát sáng vào lòng bàn tay Hannah; mô hình tòa tháp gãy đỉnh đứng trên bàn chủ tọa bên cạnh hai người. Hannah đặt đỉnh tháp phát sáng lên chân đế cụt của mô hình và ấn xuống: một tiếng 'tách' khẽ. Cực cận mô hình tòa tháp Harbor Point nguyên vẹn, đỉnh tháp sáng lên.

**HANNAH (VO):** "Anh mua mảnh đất này năm tôi vẽ tòa tháp. Tôi chưa từng hỏi vì sao anh đợi."

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

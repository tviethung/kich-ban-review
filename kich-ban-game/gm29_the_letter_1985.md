# KỊCH BẢN PHÂN NHÁNH — THE LETTER, 1985: SỐNG LẠI ĐÚNG NGÀY THƯ HỌC BỔNG BỊ ĐÁNH TRÁO

> Bản kịch bản game `GM29` (`kich-ban-game/29_the_letter_1985`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE LETTER, 1985*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Trùng sinh niên đại 1985, điều tra bưu phẩm, công lý học đường · Mỹ · Ohio 1985 · Trùng sinh đúng ngày thư học bổng bị đánh tráo

**Cơ chế:** kịch bản game GM29 · 10 cảnh, 5 kết cục, 10 lựa chọn · 2 cờ: `postmark_checked`, `receipt_ledger_found` · 1 lượt chơi 153–447s (trung vị 292s)

**Cấu trúc:** Ký phiếu từ bỏ để giấy nợ nhà của mẹ nằm yên, hay lật phong thư mà ông trưởng bưu điện đã bóc ra dán lại?

> Chiều thứ Sáu 6 tháng 9 năm 1985, Grace Miller (18 tuổi) mở mắt sống lại trước quầy bưu điện Millfield, bang Ohio, đúng lúc bác ruột Walter, trưởng bưu điện, đẩy tấm phiếu từ bỏ học bổng và cây bút về phía cô, dọa đòi giấy nợ nhà của mẹ. Kiếp trước cô đã ký và làm ở xưởng đồ hộp ba mươi năm. Kiếp này cô có đến hai giờ chiều, lúc bảng danh sách nhập học được dán lên, để chứng minh phong thư học bổng của mình đã bị chính tay Walter bóc ra, tráo thư rồi dán lại.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `postmark_checked` | Cần lật mặt sau phong thư, soi dấu bưu điện ngày 22/8 và mép dán trước |
| `receipt_ledger_found` | Cần có dòng 14 trong sổ ký nhận thư bảo đảm thì thầy Everett mới cho hấp phong thư |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Chiều thứ Sáu 6 tháng 9 năm 1985"]
    S01 --> C1{"LỰA CHỌN 1: Chiều thứ Sáu 6 tháng 9 năm 1985"}
    C1 -->|"1A · Cầm phong thư thầy Everett vừa đặt xuống, lật lên soi (đặt cờ POSTMARK_CHECKED)"| S01_INSPECT
    C1 -->|"1B · Đẩy trả tấm phiếu từ bỏ vào tay bác Walter"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Mép dán bị hấp hơi nước"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Mép dán bị hấp hơi nước"}
    C2 -->|"2A · Đòi mở sổ ký nhận thư bảo đảm năm 1985 (đặt cờ RECEIPT_LEDGER_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Bỏ qua cuốn sổ: tới sân nhập học Weyland, giữ chặt phong thư và để mắt tới Walt…"| S03
    S01_TAUNT["S01_TAUNT · Đẩy trả tấm phiếu"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Đẩy trả tấm phiếu"}
    C3 -->|"3A · Cầm phong thư lên, lật mặt sau soi kỹ (đặt cờ POSTMARK_CHECKED)"| S01_INSPECT
    C3 -->|"3B · Quay ra cửa khi nghe chuông, Lori bước vào"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Sổ ký nhận thư bảo đảm"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Sổ ký nhận thư bảo đảm"}
    C4 -->|"4A · Cùng thầy Everett tới thẳng bàn nhập học, đưa dấu bưu điện ra trước mặt mọi ngư… (cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C4 -->|"4B · Tới sân nhập học Weyland, im lặng, chờ xem Walter ra tay"| S03
    S03["S03 · Chiếc bút trước tháp chuông"]
    S03 --> C5{"LỰA CHỌN 5: Chiếc bút trước tháp chuông"}
    C5 -->|"5A · Ký tấm phiếu để giấy nợ nhà của mẹ nằm yên (khi CHƯA có cờ POSTMARK_CHECKED (1A / 3A / 6B))"| END_KARMA
    C5 -->|"5B · Đưa phong thư cho thầy Everett đọc mặt sau trước mặt mọi người (cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C5 -->|"5C · Đặt bút xuống, từ chối ký dù bằng chứng chưa đủ mạnh"| END_BELL
    S01_PRESSURE["S01_PRESSURE · Mái nhà của mẹ"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Mái nhà của mẹ"}
    C6 -->|"6A · Cùng mọi người tới sân nhập học Weyland, giữ chặt phong thư"| S03
    C6 -->|"6B · Quay lại quầy, lật phong thư lên soi (đặt cờ POSTMARK_CHECKED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Hai tuần nằm ở bưu điện"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Hai tuần nằm ở bưu điện"}
    C7 -->|"7A · Quay sang Lori, chờ em ấy lên tiếng (cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)"| S02
    C7 -->|"7B · Không chờ nữa: hấp nắp phong thư trên hơi nước của bình cà phê (cần cờ RECEIPT_LEDGER_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Rút lui: xin thầy Everett giữ suất cho mình, không làm ầm"| END_BITTERSWEET
    S02["S02 · Hộp thiếc của Lori"]
    S02 --> C8{"LỰA CHỌN 8: Hộp thiếc của Lori"}
    C8 -->|"8A · Cho cả sân thấy tận mắt: hấp nắp phong thư trên hơi nước của bình cà phê (cần cờ RECEIPT_LEDGER_FOUND: đi 2A)"| S04_BROADCAST
    C8 -->|"8B · Cho Walter một cơ hội nói thật trước mọi người (cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C8 -->|"8C · Nhận lại suất học bổng, không làm to chuyện nữa"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Hơi nước bóc nắp phong thư"]
    S04_BROADCAST --> C9{"LỰA CHỌN 9: Hơi nước bóc nắp phong thư"}
    C9 -->|"9A · Đứng cạnh thầy Everett khi thầy chặn Walter lại, đòi mở chiếc túi bưu phẩm"| S06_BOSS_SHOWDOWN
    C9 -->|"9B · Dừng ở đây: nhận suất học bổng, để Walter đi"| END_BITTERSWEET
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Túi bưu phẩm bật tung"]
    S06_BOSS_SHOWDOWN --> C10{"LỰA CHỌN 10: Túi bưu phẩm bật tung"}
    C10 -->|"10A · Giữ nguyên chiếc túi, để thanh tra bưu chính tới lấy cả đống thư"| END_TRUE_SUPREME
    C10 -->|"10B · Bắt Walter tự tay trả lại từng lá thư và từ chức, trước khi thanh tra tới (cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    END_KARMA(["BAD ENDING (KARMA) · Chữ ký không mua được mái nhà"])
    END_BELL(["SPECIAL ENDING · Hồi chuông hai giờ khi bằng chứng chưa đủ"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Thư gửi mẹ phải qua tay ông ta"])
    END_REDEEM(["REDEMPTION ENDING · Từng lá thư trả về tay chủ"])
    END_TRUE_SUPREME(["TRUE ENDING · Chữ ký của chính mình"])
```

### Tuyến nhân vật
* **Grace:** Nữ sinh 18 tuổi sống lại chiều năm 1985 / Nữ chính
* **Everett:** Trưởng khoa học bổng Đại học Weyland
* **Walter:** Trưởng bưu điện thị trấn, bác ruột của Grace
* **Lori:** Em họ 18 tuổi, con gái Walter, bị cha ép nhận suất tráo

**Chủ đề:** Tờ giấy có thể bị giữ lại sau quầy bưu điện, nhưng hơi nước, dấu bưu điện và sổ ký nhận không bao giờ nói dối

---

### S01 · Chiều thứ Sáu 6 tháng 9 năm 1985 · 37s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Grace sống lại ở tuổi 18, đúng sinh nhật, trước quầy bưu điện Millfield, đồng hồ treo tường chỉ một giờ kém mười. Bác ruột Walter gõ ngón tay lên dòng ký của tấm phiếu từ bỏ, cổ tay đè lên một tờ thông báo niêm sáp đỏ, đẩy cây bút về phía cô và dọa đòi giấy nợ nhà của mẹ cô ngay tối nay. Ông nói dối rằng Lori mới là người trúng học bổng, cô chỉ là dự khuyết. Thầy Everett Hollis của Đại học Weyland tự giới thiệu, nói trưởng bưu điện vừa đưa ông phong thư này và hai giờ khi bảng danh sách dán lên ông mới mở. Khi Everett quay đi, Walter hạ giọng gọi điện thoại tường cho phòng đăng ký: chìa khóa của Lori Miller phải nằm sẵn trên bàn, tên con bé vào danh sách; rồi ông móc quai chiếc túi bưu phẩm (buộc tấm thẻ ĐÃ KÝ XUẤT) kéo ra khỏi gầm quầy.

**S01_A** (8s) — Ngón trỏ to của Walter gõ xuống dòng ký trống trên tấm phiếu hồng, cổ tay đè lên một tờ thông báo gấp niêm sáp đỏ, tay kia trượt cây bút bi qua mặt quầy gỗ sồi về phía hai bàn tay Grace đang bất động; máy trườn lên mặt ông khi ông gằn giọng. Grace khép môi, mắt mở bừng: gương mặt 18 tuổi của cô sững lại, cây bút bi nằm sát đầu ngón tay.

**WALTER:** "Ký đi, Grace, không thì tối nay bác đòi giấy nợ nhà của mẹ cháu."

**S01_B** (6s) — Grace khép môi, xòe các ngón tay và để cây bút bi lăn khỏi tay, rơi trên mặt quầy. Nháy ký ức kiếp trước: cận hàng lon đồ hộp thép trượt trên băng chuyền xưởng đồ hộp dưới đèn huỳnh quang gắt, đôi bàn tay già nua đeo găng cao su chộp lấy một lon.

**GRACE (VO):** "Cùng thứ Sáu. Ba mươi năm trước, sinh nhật mười tám tuổi, tôi đã ký."

**S01_C** (7s) — Walter nhặt cây bút bi, đặt nằm ngang trên tấm phiếu hồng ngay trước mặt Grace.

**WALTER:** "Lori trúng rồi. Cháu chỉ dự khuyết. Ký đi, giấy nợ nhà bác để yên trong ngăn kéo."

**S01_D** (8s) — Thầy Everett, trưởng khoa học bổng, rời dãy hòm thư đồng, bước lại gần quầy gỗ. Everett đặt phong thư dày màu kem, nắp còn dán kín, lên mặt quầy.

**EVERETT:** "Trưởng khoa Hollis. Ông trưởng bưu điện đưa tôi cái này. Hai giờ tôi mới mở."

**S01_E** (8s) — Walter quay nửa lưng về phía Everett, nghiêng người ôm ống nghe điện thoại tường, một tay che ống nói, hạ giọng, mắt liếc ra cửa. Cận ngón cái thô của Walter móc dưới quai da chiếc túi bưu phẩm, kéo nó ra khỏi gầm quầy; trên quai buộc tấm thẻ giấy cứng ghi ĐÃ KÝ XUẤT.

**WALTER:** "Phòng đăng ký à? Bưu điện Millfield đây. Chìa khóa Lori Miller, tên con bé vào danh sách."

**[LỰA CHỌN 1]**
* **1A (Cầm phong thư thầy Everett vừa đặt xuống, lật lên soi)** → `S01_INSPECT` *(đặt cờ POSTMARK_CHECKED)*
* **1B (Đẩy trả tấm phiếu từ bỏ vào tay bác Walter)** → `S01_TAUNT`

### S01_INSPECT · Mép dán bị hấp hơi nước · 33s

*Soi phong thư: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Grace lật mặt sau phong thư: mép gấp bị dán lại bằng hồ trắng, các đường lượn sóng của dấu bưu điện ngày 22 tháng 8 lệch đi ngay chỗ mép dán. Walter lao qua quầy giằng lại phong thư, nói đó là thư liên bang. Thầy Everett hỏi vì sao thư bảo đảm hai ngày là tới mà phong thư còn nằm đây, bị dán kín.

**S01_INSPECT_A** (8s) — Máy trượt dọc mép quầy gỗ theo bàn tay Grace lật mặt sau phong thư ra ánh sáng cửa sổ. Cận đầu ngón tay Grace rê dọc các đường lượn sóng của dấu bưu điện ngày 22 tháng 8; đường lượn sóng gãy ngang khoảng 6 mm đúng chỗ vắt qua dải hồ ở mép nắp, chuyển động ngón tay phóng đại chỗ gãy.

**S01_INSPECT_B** (10s) — Walter nhoài người qua quầy, kẹp một tay lên mép phong thư trong khi Grace giữ chặt mép bên kia. Hai bàn tay, một nhỏ trong cổ tay áo denim, một to gân gồ, cùng kéo căng phong thư.

**WALTER:** "Đặt xuống, Grace. Đó là thư liên bang, cháu không có quyền mở. Đưa đây."

**S01_INSPECT_C** (7s) — Đầu ngón tay Grace miết dọc dải hồ trắng nhăn ở mép nắp phong thư. Grace khép môi, từ từ ngước mắt khỏi phong thư, mắt nhìn chằm chằm sang bên phải ngoài khung hình.

**GRACE (VO):** "Gửi ngày 22 tháng 8, nay mùng 6 tháng 9. Hai tuần mất tích, nắp thư lại bị hấp bóc."

**S01_INSPECT_D** (8s) — Everett chỉnh lại gọng kính, mắt xám nhìn xoáy sang bên phải ngoài khung hình; sau lưng ông, trên giá phân loại, nằm cuốn sổ ký nhận thư bảo đảm bìa vải xanh.

**EVERETT:** "Thư bảo đảm thì phải có người ký nhận, ông Walter. Sao thư này còn nằm đây, lại bị dán kín?"

**[LỰA CHỌN 2]**
* **2A (Đòi mở sổ ký nhận thư bảo đảm năm 1985)** → `S01_CLUE_HUB` *(đặt cờ RECEIPT_LEDGER_FOUND)*
* **2B (Bỏ qua cuốn sổ: tới sân nhập học Weyland, giữ chặt phong thư và để mắt tới Walter)** → `S03`

### S01_TAUNT · Đẩy trả tấm phiếu · 30s

*Đẩy trả phiếu: Từ `S01`*

> Grace hất tấm phiếu từ bỏ trượt qua quầy tới đập vào chuông đồng. Walter không nổi giận, chỉ hỏi ai là người chuyển thư cho cả hạt này, rồi cất phiếu vào túi áo len. Grace nhận ra cãi tay đôi không mở được phong thư.

**S01_TAUNT_A** (6s) — Grace hất mạnh tấm phiếu hồng trượt qua mặt quầy gỗ. Tấm phiếu hồng đập vào chân chiếc chuông đồng, chuông rung lên.

**S01_TAUNT_B** (8s) — Grace đứng thẳng trước quầy, hai lòng bàn tay áp mặt gỗ, giọng đanh gọn.

**GRACE:** "Cháu đứng nhất hạt Millfield. Cháu không ký bỏ tên mình trên tấm phiếu hồng này đâu."

**S01_TAUNT_C** (9s) — Walter nhặt tấm phiếu hồng, điềm nhiên gõ cạnh phiếu vào lòng bàn tay. Walter đút tấm phiếu vào túi áo len màu xanh navy.

**WALTER:** "Đứng nhất hạt à. Mà ai là người chuyển thư cho cả hạt này hả cháu? Nghĩ đi."

**S01_TAUNT_D** (7s) — Grace khép môi, nhìn sang phong thư màu kem còn nằm trên mặt quầy.

**GRACE (VO):** "Thư cả hạt đều qua quầy ông ta. Cãi lớn không mở được phong thư. Hai giờ sắp tới."

**[LỰA CHỌN 3]**
* **3A (Cầm phong thư lên, lật mặt sau soi kỹ)** → `S01_INSPECT` *(đặt cờ POSTMARK_CHECKED)*
* **3B (Quay ra cửa khi nghe chuông, Lori bước vào)** → `S01_PRESSURE`

### S01_CLUE_HUB · Sổ ký nhận thư bảo đảm · 35s

*Mở sổ bưu điện: Từ `S01_INSPECT`*

> Grace mở cuốn sổ thư bảo đảm trên kệ phân loại: kiện thư 409 gửi Grace Miller do chính Walter ký nhận ngày 27 tháng 8, mười ngày trước. Walter tái mặt, thò tay xuống chiếc túi bưu phẩm dưới chân; thầy Everett ấn tay lên cuốn sổ, nói đó là tài sản liên bang, chép lại dòng mười bốn vào sổ tay và dặn Grace giữ chặt phong thư.

**S01_CLUE_HUB_A** (8s) — Grace khép môi, ngón tay dò dọc trang sổ ký nhận thư bảo đảm. Cận dòng ký nhận số 14: số kiện 409, ngày 8/27 và chữ W.M. đóng khung vuông bằng mực đen.

**GRACE (VO):** "Dòng mười bốn. Kiện thư 409, ký nhận ngày 27 tháng 8. Chữ W.M. Mười ngày im lặng."

**S01_CLUE_HUB_B** (6s) — Walter tái dần mặt, mồ hôi lấm tấm trên ria xám. Bàn tay Walter lần xuống quai chiếc túi bưu phẩm bằng vải bạt nâu đặt dưới chân, sau quầy.

**S01_CLUE_HUB_C** (10s) — Walter nhoài người qua quầy định giật cuốn sổ. Bàn tay Everett ấn phẳng cuốn sổ xuống mặt quầy, chặn tay Walter.

**WALTER:** "Trưởng bưu điện ngày nào cũng ký nhận hộ thư người nhà. Giờ đặt cuốn sổ đó lại sau quầy của bác."

**S01_CLUE_HUB_D** (11s) — Everett chép dòng mười bốn vào cuốn sổ tay bỏ túi bằng bút máy, mắt không rời bên phải ngoài khung hình. Grace ghì phong thư vào ngực, lưng áo denim áp sát hòm thư đồng.

**EVERETT:** "Cuốn sổ đó là tài sản liên bang. Tôi chép lại dòng mười bốn. Em Grace, giữ thật chắc phong thư đó."

**[LỰA CHỌN 4]**
* **4A (Cùng thầy Everett tới thẳng bàn nhập học, đưa dấu bưu điện ra trước mặt mọi người)** → `S02_BRINK` *(cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần lật mặt sau phong thư, soi dấu bưu điện ngày 22/8 và mép dán trước
* **4B (Tới sân nhập học Weyland, im lặng, chờ xem Walter ra tay)** → `S03`

### S03 · Chiếc bút trước tháp chuông · 48s

*Tới sân trường Đại học Weyland: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Trên sân gạch đỏ Đại học Weyland, chìa khóa ký túc xá và tấm thẻ ghi tên Lori đã nằm sẵn trên bàn: cú điện thoại của Walter ở bưu điện đã đặt trước tên người trúng. Walter kẹp chặt chiếc túi bưu phẩm dưới khuỷu tay, nói với phụ huynh rằng Grace chỉ đi nhờ lên xem trường. Thầy Everett nhắc bảng danh sách dán lên sau bốn mươi phút nữa, lúc hai giờ, ai có giấy tờ gì thì mang tới. Walter đặt tấm phiếu từ bỏ và cây bút trước mặt Grace, nhắc giấy nợ nhà đến hạn thứ Hai. Lori đẩy chiếc chìa khóa trả về phía Grace, bàn tay Walter đập xuống đè lên chìa khóa.

**S03_A** (6s) — Toàn cảnh sân gạch đỏ đông tân sinh viên: Grace bên trái đi cạnh thầy Everett bên phải về phía bàn nhập học dưới băng rôn; cuối bàn là bình cà phê thép bốc hơi, sau lưng là tháp chuông đồng. Walter sải bước phía trước, một tay đặt lên vai Lori, chiếc túi bưu phẩm bằng vải bạt nâu kẹp chặt dưới khuỷu tay.

**S03_B** (8s) — Cận chiếc chìa khóa đồng trên mặt bàn gỗ, cạnh một tấm thẻ trắng nhỏ in tên Lori Miller. Grace khép môi, dừng bước trước bàn nhập học, hai vai dựng thẳng.

**GRACE (VO):** "Walter đã gọi trước. Chìa khóa của Lori nằm chờ khi phong thư còn chưa ai mở."

**S03_C** (8s) — Walter đứng cạnh bàn đăng ký, vỗ vai Lori trước các phụ huynh, chiếc túi bưu phẩm vẫn kẹp dưới tay.

**WALTER:** "Cảm ơn thầy Hollis đi, Lori. Grace chỉ đi nhờ xe lên xem trường. Bốn giờ chiều có xe về quê."

**S03_D** (10s) — Everett liếc lên tháp chuông đồng rồi nhìn thẳng vào Grace. Cận mặt đồng hồ tháp chuông: kim phút chỉ số bốn, kim giờ vừa qua số một.

**EVERETT:** "Bốn mươi phút nữa bảng danh sách dán lên kia. Có giấy tờ gì trong tay thì mang tới cho tôi trước đó."

**S03_E** (8s) — Walter đặt tấm phiếu hồng lên góc bàn gỗ và chìa cây bút bi ra trước mặt Grace.

**WALTER:** "Một chữ ký thôi, Grace. Ký thì giấy nợ của mẹ cháu nằm yên qua thứ Hai. Lori nhận chìa khóa."

**S03_F** (8s) — Lori nói khẽ, đẩy chiếc chìa khóa ký túc xá cùng tấm thẻ DORM 204 ngược qua mặt bàn về phía Grace, mắt run rẩy nhìn thẳng vào chị. Bàn tay to của Walter đập xuống đè lên chiếc chìa khóa, Lori giật tay lại, mặt cúi gằm.

**LORI:** "Em chưa bao giờ nhờ bố dọa mẹ chị đâu, chị Grace. Chưa bao giờ."

**[LỰA CHỌN 5]**
* **5A (Ký tấm phiếu để giấy nợ nhà của mẹ nằm yên)** → `END_KARMA` *(khi CHƯA có cờ POSTMARK_CHECKED (1A / 3A / 6B))*
* **5B (Đưa phong thư cho thầy Everett đọc mặt sau trước mặt mọi người)** → `S02_BRINK` *(cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần lật mặt sau phong thư, soi dấu bưu điện ngày 22/8 và mép dán trước
* **5C (Đặt bút xuống, từ chối ký dù bằng chứng chưa đủ mạnh)** → `END_BELL`

### S01_PRESSURE · Mái nhà của mẹ · 31s

*Sức ép từ gia đình: Từ `S01_TAUNT`*

> Lori bước vào bưu điện, hạ giọng cảnh báo rằng bố em khóa chặt túi thư, đừng chọc ông ở đây. Grace nhớ bố mất năm 1979 và Walter giữ giấy nợ ngôi nhà, rồi thì thầm bảo Lori giữ kỹ chiếc hộp thiếc vàng trong túi, đừng để bố em thấy. Lori sững người.

**S01_PRESSURE_A** (6s) — Lori đẩy cửa bước vào sảnh bưu điện, hai tay ôm chặt chiếc túi xách quai da.

**S01_PRESSURE_B** (7s) — Lori đứng sát quầy, hạ giọng nói nhanh, mắt liếc về phía cha.

**LORI:** "Chị Grace, bố khóa túi thư kỹ lắm. Đừng chọc ông ấy ở đây."

**S01_PRESSURE_C** (8s) — Grace khép môi, nhìn lên đồng hồ treo tường chỉ một giờ kém mười. Cận miệng chiếc túi xách của Lori mở hé: viền tròn một hộp thiếc đựng kẹo màu vàng thò lên.

**GRACE (VO):** "Bố mất năm 79. Bác Walter giữ giấy nợ nhà mẹ. Mái nhà của mẹ đổi lấy bốn năm đại học của tôi."

**S01_PRESSURE_D** (10s) — Qua vai Lori bên trái khung hình, Grace nghiêng sát thì thầm vào tai em họ. Lori khép môi, đôi mắt xanh nhạt mở to, bàn tay siết chặt quai túi.

**GRACE:** "Lori, hộp thiếc vàng trong túi em. Giữ nó thật kỹ, đừng để bố em nhìn thấy."

**[LỰA CHỌN 6]**
* **6A (Cùng mọi người tới sân nhập học Weyland, giữ chặt phong thư)** → `S03`
* **6B (Quay lại quầy, lật phong thư lên soi)** → `S01_INSPECT` *(đặt cờ POSTMARK_CHECKED)*

### S02_BRINK · Hai tuần nằm ở bưu điện · 40s

*Trình dấu bưu điện: Từ `S01_CLUE_HUB`, `S03`*

> Grace cầm phong thư lật mặt sau tới bàn nhập học, nơi Walter và Lori đã đứng chờ, chiếc túi bưu phẩm kẹp dưới tay ông. Cô nhận ra chiếc hộp thiếc vàng trong túi Lori, thứ em ấy từng đưa cô ở đám tang Walter kiếp trước. Cô bảo thầy Everett đọc to dấu bưu điện ngày 22 tháng 8. Walter gạt đi: trời nóng làm bong keo, Grace ghen với em họ, cứ hỏi con gái ông, người trúng học bổng. Thầy Everett bảo Lori nếu cha em nói em trúng thì hãy nói. Lori tái mặt, kéo hộp thiếc vàng ra nửa chừng khỏi túi.

**S02_BRINK_A** (8s) — Máy theo lưng Grace sải bước qua hàng tân sinh viên, phong thư lật mặt sau trong tay, tới bàn nhập học. Walter áo xanh đá và Lori áo len vàng đứng chờ sau bàn gỗ; túi bưu phẩm kẹp dưới tay Walter, hộp thiếc vàng lấp ló trong túi da của Lori, cuối bàn là bình cà phê thép bốc hơi.

**GRACE (VO):** "Túi của Lori. Hộp thiếc vàng em ấy đưa tôi ở đám tang ông ta đầy giấy ông ta tập giả chữ ký."

**S02_BRINK_B** (7s) — Grace giơ mặt sau phong thư có dấu bưu điện về phía thầy Everett, bên cạnh băng rôn bàn nhập học. Everett cúi xuống đọc ngày trên dấu bưu điện, đôi mắt xám nheo lại sau cặp kính.

**GRACE:** "Thầy Hollis, xin thầy đọc to dấu bưu điện này cho mọi người nghe."

**S02_BRINK_C** (10s) — Walter cười lớn, giơ tay về phía các phụ huynh quanh bàn để tìm sự đồng tình. Lori tái mặt khi nghe cha gọi mình là người trúng học bổng, mắt cụp xuống.

**WALTER:** "Trời nóng mùa hè thì keo nào chẳng bong, thầy Hollis! Nó ghen tị thôi. Cứ hỏi con gái tôi, người trúng học bổng!"

**S02_BRINK_D** (9s) — Everett hạ phong thư xuống, quay đôi mắt xám bình thản sang bên phải khung hình, nơi Lori đứng.

**EVERETT:** "Ngày 22 tháng 8. Nóng không đổi được dấu bưu điện, ông Walter. Em Lori, cha em nói em trúng. Em nói đi."

**S02_BRINK_E** (6s) — Lori khép môi bước ra khỏi hàng, bàn tay run kéo một hộp thiếc tròn màu vàng ra nửa chừng khỏi túi xách.

**[LỰA CHỌN 7]**
* **7A (Quay sang Lori, chờ em ấy lên tiếng)** → `S02` *(cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần lật mặt sau phong thư, soi dấu bưu điện ngày 22/8 và mép dán trước
* **7B (Không chờ nữa: hấp nắp phong thư trên hơi nước của bình cà phê)** → `S04_BROADCAST` *(cần cờ RECEIPT_LEDGER_FOUND: đi 2A)* · khi bị khóa: Cần có dòng 14 trong sổ ký nhận thư bảo đảm thì thầy Everett mới cho hấp phong thư
* **7C (Rút lui: xin thầy Everett giữ suất cho mình, không làm ầm)** → `END_BITTERSWEET`

### S02 · Hộp thiếc của Lori · 38s

*Lori lên tiếng: Từ `S02_BRINK`*

> Lori mở nắp hộp thiếc vàng, đặt lên bàn ba tờ giấy đánh máy nhàu: bố em gõ lá thư giả lúc nửa đêm và tập chữ ký của thầy Everett nhiều lần. Walter quát con gái im đi, gọi đó là rác trong bếp. Thầy Everett đưa bút máy cho Walter, bảo ông ký tên thầy trên một tờ biên nhận trắng ngay trước mặt phụ huynh. Walter ký trơn tru, nét chữ y hệt tập giấy trong hộp; đám đông xì xào.

**S02_A** (10s) — Lori đặt hộp thiếc vàng lên bàn nhập học, mở nắp và đẩy ba tờ giấy đánh máy nhàu về phía thầy Everett. Cận hàng chữ ký 'Everett Hollis' viết đi viết lại bằng mực xanh ở cuối mỗi tờ.

**LORI:** "Bố gõ máy một lá thư giả lúc nửa đêm. Đây là mấy tờ bố tập ký tên thầy Hollis. Em đã giữ lại, chị Grace."

**S02_B** (6s) — Walter quát con gái, bàn tay khóa chặt trên quai túi bưu phẩm, mắt long lên.

**WALTER:** "Lori, im đi! Đó là rác trong bếp nhà tôi! Nó đâu biết mình đang nói gì!"

**S02_C** (6s) — Grace khép môi nhìn Lori, Lori khẽ gật đầu, mắt đỏ hoe. Nháy ký ức kiếp trước: cận hộp thiếc tròn màu vàng đặt trên nắp quan tài gỗ sẫm, bàn tay già nua của Lori buông khỏi hộp.

**S02_D** (10s) — Everett mở nắp cây bút máy, chìa bút qua bàn cho Walter, cạnh một tờ biên nhận trắng. Cận đầu bút máy trong bàn tay thô của Walter viết nốt chữ cái cuối của tên 'Everett Hollis' trên tờ biên nhận.

**EVERETT:** "Ký tên tôi đi, Walter. Ba tờ, mười hai lần tập. Tay ông thuộc lòng rồi."

**S02_E** (6s) — Cận tờ biên nhận vừa ký 'Everett Hollis' đặt cạnh tờ giấy tập: hai nét chữ lượn y hệt nhau. Walter đông cứng, mồ hôi chảy dọc thái dương, phụ huynh xung quanh xì xào chỉ trỏ.

**[LỰA CHỌN 8]**
* **8A (Cho cả sân thấy tận mắt: hấp nắp phong thư trên hơi nước của bình cà phê)** → `S04_BROADCAST` *(cần cờ RECEIPT_LEDGER_FOUND: đi 2A)* · khi bị khóa: Cần có dòng 14 trong sổ ký nhận thư bảo đảm thì thầy Everett mới cho hấp phong thư
* **8B (Cho Walter một cơ hội nói thật trước mọi người)** → `END_REDEEM` *(cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần lật mặt sau phong thư, soi dấu bưu điện ngày 22/8 và mép dán trước
* **8C (Nhận lại suất học bổng, không làm to chuyện nữa)** → `END_BITTERSWEET`

### S04_BROADCAST · Hơi nước bóc nắp phong thư · 38s

*Hấp nắp phong thư trước mọi người: Từ `S02_BRINK`, `S02`*

> Grace mang nắp phong thư tới bình cà phê thép ở đầu bàn. Hơi nước làm mềm lớp hồ trắng; nắp bong ra nguyên mảnh, lộ dải niêm giấy vàng bên trong bị một đường dao lam rạch qua hai chữ E.H. in sẵn bằng mực đen của thầy Everett. Walter đổ cho phòng thư của Weyland. Thầy Everett khẳng định chữ viết tắt và dấu niêm là của ông, lưỡi dao thì không. Walter ôm chặt túi bưu phẩm lùi về phía cổng; từ cổ tay áo len, một lưỡi dao lam gấp trượt ra vào các ngón tay. Lori bước sang đặt hộp thiếc vàng nắp đóng lên bàn cạnh Grace. Đồng hồ tháp chỉ gần hai giờ.

**S04_BROADCAST_A** (8s) — Grace bước tới đầu bàn, giữ mép nắp phong thư trong luồng hơi nước trắng bốc lên từ nắp bình cà phê thép. Cận lớp hồ trắng mềm ra, nắp phong thư bong lên nguyên mảnh với một tiếng tách khẽ, để lộ dải niêm giấy vàng ở mặt trong. Đám tân sinh viên và phụ huynh chồm tới quanh bàn; thầy Everett cúi xuống nhìn dải niêm vàng.

**S04_BROADCAST_B** (9s) — Grace bên trái giơ nắp phong thư đã bong ra về phía thầy Everett bên phải. Cận dải niêm giấy vàng bị một đường dao lam thẳng tắp rạch đôi qua hai chữ E.H. in mực đen.

**GRACE:** "Hơi nước chỉ bóc được keo, không giấu được vết dao lam. Thầy đọc chữ viết tắt của chính thầy đi."

**S04_BROADCAST_C** (6s) — Walter chỉ tay về phía thầy Everett, mồ hôi lấm tấm trên ria xám.

**WALTER:** "Nóng thì keo nào chẳng bong! Ai có lưỡi dao cũng rạch được dấu niêm đó!"

**S04_BROADCAST_D** (8s) — Ngón tay cái của Everett đặt lên hai chữ E.H. bị rạch đôi trên dải niêm vàng. Everett quay mặt khỏi dải niêm, ánh mắt xám lạnh nhìn chằm chằm sang bên phải ngoài khung hình.

**EVERETT:** "Chữ viết tắt của tôi. Dấu niêm của tôi. Còn lưỡi dao lam này không phải của tôi."

**S04_BROADCAST_E** (7s) — Cận cổ tay áo len xanh navy của Walter đang ôm túi bưu phẩm: lưỡi dao lam gấp trượt ra khỏi cổ tay áo vào các ngón tay. Lori bước sang đứng cạnh Grace, đặt chiếc hộp thiếc vàng nắp đóng lên bàn nhập học, bàn tay đặt lên nắp. Cận mặt đồng hồ tháp chuông: kim phút chỉ số mười, kim giờ gần chạm số hai, gần hai giờ.

**[LỰA CHỌN 9]**
* **9A (Đứng cạnh thầy Everett khi thầy chặn Walter lại, đòi mở chiếc túi bưu phẩm)** → `S06_BOSS_SHOWDOWN`
* **9B (Dừng ở đây: nhận suất học bổng, để Walter đi)** → `END_BITTERSWEET`

### S06_BOSS_SHOWDOWN · Túi bưu phẩm bật tung · 59s

*Đối chất bằng chiếc túi bưu phẩm: Từ `S04_BROADCAST`*

> Thầy Everett chặn đường Walter ra cổng, đòi mở túi và nói thanh tra bưu chính đang có mặt ở trường để kiểm toán, đã có người chạy đi gọi. Thầy mở sổ tay: kiện 409, W.M. ký nhận ngày 27 tháng 8, và phòng đăng ký báo trưởng bưu điện đã gọi đặt tên Lori lúc một giờ kém mười. Walter mặc cả bằng bí mật của cả hạt. Grace chộp quai túi giằng lại; khóa đồng bật, hàng chục lá thư đã bị bóc rải kín nền gạch, lá thư học bổng thật của Grace nằm trên cùng. Túi đã ký xuất nên Walter không đốt được. Walter quỳ xuống vơ thư về phía mình, thì thào 'Không, lá đó thì không' khi mắt dán vào một phong thư vàng cũ; cây bút bi lăn tới chân Grace; tháp chuông gần điểm hai giờ.

**S06_BOSS_SHOWDOWN_A** (8s) — Everett bước vào giữa đường Walter ra cổng, giơ một tay lên; Walter ôm túi, đám đông đứng khựng quanh họ; phía xa một sinh viên tình nguyện chạy về dãy nhà gạch.

**EVERETT:** "Walter, mở túi ra. Thanh tra bưu chính đang ở trường kiểm toán. Đã có người chạy đi gọi ông ấy."

**S06_BOSS_SHOWDOWN_B** (10s) — Everett mở cuốn sổ tay bỏ túi đã chép từ sổ bưu điện, ngón tay đặt dưới dòng mười bốn, nhìn xoáy ra khỏi khung hình. Quai hàm Walter siết lại, mồ hôi chảy xuống ria xám, mắt đảo sang một bên.

**EVERETT:** "Kiện 409. Walter, phòng đăng ký nói ông gọi báo tên Lori lúc một giờ kém mười."

**S06_BOSS_SHOWDOWN_C** (10s) — Walter ôm túi bưu phẩm vào ngực, mắt long lên, giọng hạ thấp nhưng đanh lại. Ngón cái thô của Walter đè lên khóa đồng của chiếc túi.

**WALTER:** "Thư của nửa thị trấn này đều qua tay tôi. Đổ nó ra là đổ luôn bí mật của họ."

**S06_BOSS_SHOWDOWN_D** (7s) — Grace chộp quai túi, Walter giật ngược; hai người giằng nhau trước bàn đăng ký. Cận khóa đồng bật tung, miệng túi toác ra. Hàng chục phong thư đã bị bóc đổ ra, rải kín nền gạch đỏ như một đàn giấy; đám đông chết lặng.

**S06_BOSS_SHOWDOWN_E** (9s) — Cận lá thư học bổng thật, nhăn vì hơi nước, dập nổi huy hiệu và đánh máy tên Grace M. Miller. Everett nhặt lá thư lên đọc, quai hàm cứng lại.

**GRACE (VO):** "Túi đã ký xuất thì không đốt được. Tên cả xóm tôi, lá nào cũng đã bị bóc."

**S06_BOSS_SHOWDOWN_F** (7s) — Walter quỳ xuống nền gạch, hai tay vơ thư về phía ngực, mắt dán vào một chỗ bên đống thư, thì thào. Cận mặt trước một phong thư vàng cũ nằm ở rìa đống thư: tên Grace Miller và dòng nhỏ 'OPEN AT 18'.

**WALTER:** "Không, lá đó thì không."

**S06_BOSS_SHOWDOWN_G** (8s) — Tháp chuông đồng: hai kim đồng hồ khép lại trên số hai, quả chuông bắt đầu đung đưa. Cây bút bi rơi khỏi túi áo Walter lăn trên nền gạch rồi dừng lại sát giày Grace.

**[LỰA CHỌN 10]**
* **10A (Giữ nguyên chiếc túi, để thanh tra bưu chính tới lấy cả đống thư)** → `END_TRUE_SUPREME`
* **10B (Bắt Walter tự tay trả lại từng lá thư và từ chức, trước khi thanh tra tới)** → `END_REDEEM` *(cần cờ POSTMARK_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần lật mặt sau phong thư, soi dấu bưu điện ngày 22/8 và mép dán trước

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · BAD ENDING (KARMA) – Chữ ký không mua được mái nhà *(Karma)*

Grace ký vào tấm phiếu từ bỏ mà chưa từng lật phong thư. Walter đặt lên bàn tờ thông báo niêm sáp đỏ đóng dấu ĐÒI NỢ - M. MILLER: giấy nợ nhà vẫn đến hạn thứ Hai dù cô ký hay không. Lori run tay nhận chìa khóa ký túc xá cạnh thẻ tên. Grace ngồi một mình ở ghế đá bên sân, xe Greyhound bốn giờ nổ máy xa xa; phong thư màu kem vẫn nằm trên bàn, chưa ai lật mặt sau.

**END_KARMA_A** (5s) — Cận chữ ký Grace vừa viết xong trên tấm phiếu từ bỏ màu hồng.

**END_KARMA_B** (9s) — Walter đập tờ thông báo gấp niêm sáp đỏ đóng dấu ĐÒI NỢ - M. MILLER xuống bàn cạnh tấm phiếu đã ký, gật đầu hài lòng. Lori run rẩy nhấc chiếc chìa khóa đồng khỏi mặt bàn, cạnh tấm thẻ ghi tên em, mắt không dám nhìn Grace.

**WALTER:** "Giấy nợ vẫn đến hạn thứ Hai, cháu ạ. Lori, nhận chìa khóa đi con. Bốn giờ có chuyến Greyhound."

**END_KARMA_C** (12s) — Grace khép môi, ngồi một mình trên ghế đá bên sân, hai tay trống rỗng trong lòng; xa xa chiếc xe Greyhound bạc đang nổ máy, tháp chuông sừng sững phía sau. Cận phong thư màu kem vẫn nằm trên bàn nhập học đã vắng, nắp dán kín, chưa ai lật mặt sau.

**GRACE (VO):** "Chữ ký này chưa bao giờ mua được mái nhà cho mẹ. Và tôi còn chưa từng lật mặt sau phong thư."

*Sau kết cục: Quay về quầy bưu điện, lật phong thư lên soi → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_BELL · SPECIAL ENDING – Hồi chuông hai giờ khi bằng chứng chưa đủ *(Kết phụ)*

Grace đặt bút xuống, từ chối ký và đòi thầy Everett mở phong thư trước mặt mọi người, nhưng bằng chứng trong tay chưa đủ. Thầy mở phong thư: lá thư bên trong đánh máy tên Lori. Bốn mươi phút trôi qua, đồng hồ tháp gần hai giờ, Grace vẫn chưa tìm thêm được gì; thầy nói nghi ngờ suông không lật được thư của hội đồng. Chuông điểm hai giờ, Grace bước ra cổng mà chưa ký gì; Lori suýt bước theo thì bàn tay Walter đặt lên vai em.

**END_BELL_A** (6s) — Grace đặt cây bút xuống mặt bàn và đẩy tấm phiếu hồng trở lại phía Walter.

**GRACE:** "Em không ký. Xin thầy Hollis mở phong thư ngay trước mặt mọi người."

**END_BELL_B** (8s) — Everett mở nắp phong thư bằng dao rọc giấy bằng đồng và rút ra một lá thư đánh máy. Cận lá thư đánh máy dưới huy hiệu màu rượu vang, dòng chữ ghi tên Lori Miller.

**END_BELL_C** (9s) — Everett nhìn Grace, nét mặt nặng trĩu, bàn tay vẫn giữ lá thư đánh máy; sau vai ông, đồng hồ tháp chỉ gần hai giờ.

**EVERETT:** "Bốn mươi phút đã hết. Nghi ngờ suông không lật được thư của hội đồng, và tôi không giữ suất cho em được."

**END_BELL_D** (12s) — Grace khép môi, một mình bước qua cổng gạch khi tháp chuông điểm hai tiếng; đám đông tân sinh viên không ai nhìn theo. Lori nhấc nửa bước định chạy theo, bàn tay Walter đặt lên vai giữ em lại.

**GRACE (VO):** "Tôi dành từng phút trong bốn mươi phút ấy để đi tìm giấy tờ. Chuông tháp điểm hai giờ, và tôi bước ra cổng, chẳng ký gì."

*Sau kết cục: Quay về quầy bưu điện, lật mặt sau phong thư lên soi → `S01_INSPECT` · Quay lại sân nhập học: đưa phong thư cho thầy Everett đọc mặt sau trước mặt mọi người → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Thư gửi mẹ phải qua tay ông ta *(Bittersweet)*

Thầy Everett gạch tên Lori khỏi tờ danh sách nhập học sắp dán lên, viết tên Grace lên trên, đưa chìa khóa ký túc xá cho cô và nói: suất thầy giữ được, nhưng thanh tra bưu chính chỉ nhận chứng cứ kèm đơn tố cáo có chữ ký. Grace từ chối để mẹ giữ mái nhà. Walter dặn cô viết thư về cho mẹ, gửi qua quầy của ông và nhớ chọn chữ cẩn thận, rồi dẫn Lori, ôm chặt hộp thiếc vàng, lên xe với chiếc túi bưu phẩm vẫn kẹp dưới khuỷu tay.

**END_BITTERSWEET_A** (11s) — Thầy Everett gạch một đường mực dứt khoát qua tên đánh máy trên tờ danh sách nhập học ghim trên bàn, rồi viết tên mới lên trên. Thầy Everett bên trái đưa chìa khóa ký túc xá cho Grace bên phải.

**EVERETT:** "Suất của em tôi giữ được, em Grace. Thanh tra bưu chính chỉ nhận chứng cứ kèm đơn tố cáo có chữ ký."

**END_BITTERSWEET_B** (6s) — Grace giữ chặt chiếc chìa khóa, đáp bằng giọng nhỏ, mắt nhìn xuống chìa khóa.

**GRACE:** "Không ạ. Mẹ em cần mái nhà đó. Cho em vào lớp là được rồi."

**END_BITTERSWEET_C** (10s) — Walter đứng cạnh cửa chiếc xe van trắng của trường, túi bưu phẩm kẹp dưới tay, đẩy Lori lên xe; Lori ôm hộp thiếc vàng vào ngực. Walter vỗ nhẹ lên chiếc túi bưu phẩm, nụ cười mỏng dè dặt dưới ria xám.

**WALTER:** "Tối nay viết thư cho mẹ cháu đi. Gửi ở quầy của bác. Nhớ chọn chữ cho cẩn thận."

**END_BITTERSWEET_D** (11s) — Chiếc xe van trắng rời cổng sân trường; sau cửa kính sau, gương mặt tái của Walter nhìn Grace. Grace khép môi, đứng một mình giữa sân gạch, siết chìa khóa đồng trong tay.

**GRACE (VO):** "Tôi giữ được suất. Ông ta giữ quầy bưu điện, chiếc túi, và mọi lá thư mẹ gửi. Lori mang theo hộp thiếc."

*Sau kết cục: Chơi lại từ đầu → `S01` · [⏪ Quay về quầy bưu điện] Mở sổ ký nhận thư bảo đảm → `S01_CLUE_HUB`*

#### END_REDEEM · REDEMPTION ENDING – Từng lá thư trả về tay chủ *(Redemption)*

Thầy Everett đòi Walter một câu nói thật trước cả sân. Walter tháo bảng tên đặt cạnh chùm chìa khóa, nhận đã giữ thư của Grace mười ngày và bóc thư của nửa hạt, ký đơn từ chức cùng giấy hủy giấy nợ nhà của mẹ Grace, rồi tự tay lôi từng xấp thư ra khỏi túi bưu phẩm để trả; một phong thư vàng cũ trượt ra rìa đống thư và tay ông khựng lại một nhịp. Lori xin làm thư viện một năm rồi thi lại. Grace ôm lá thư học bổng thật của mình; sau lưng cô, Walter lén trượt phong thư vàng ghi tên Grace vào túi áo len.

**END_REDEEM_A** (8s) — Everett giơ phong thư học bổng lên ngang ngực, nhìn thẳng sang bên phải khung hình, nơi Walter đứng. Walter cúi đầu, ria xám run run, bàn tay nới lỏng quai túi bưu phẩm.

**EVERETT:** "Cho tôi một câu thật lòng thôi, Walter. Cả sân đang nghe."

**END_REDEEM_B** (9s) — Walter tháo bảng tên đồng đặt cạnh chùm chìa khóa trên bàn đăng ký, mặt cúi thấp.

**WALTER:** "Tôi giữ thư của Grace mười ngày, và tôi đã bóc thư của nửa thị trấn. Tất cả nằm trong túi này."

**END_REDEEM_C** (8s) — Bàn tay thô của Walter ký lên tờ giấy hủy giấy nợ nhà đánh máy và đơn từ chức. Walter bên trái lôi từng xấp phong thư đã bóc ra khỏi túi bưu phẩm đặt lên mặt bàn đăng ký; một phong thư vàng cũ trượt ra rìa đống thư và tay ông khựng lại một nhịp; Lori bên phải xếp từng lá theo tên người nhận.

**END_REDEEM_D** (7s) — Lori ôm cuốn sổ tay trước ngực, mỉm cười nhẹ nhõm nhìn Grace.

**LORI:** "Năm nay em làm ở thư viện rồi thi lại. Giữ cho em một chỗ ngồi nhé."

**END_REDEEM_E** (12s) — Grace khép môi, ôm lá thư học bổng thật của mình vào ngực, đứng trước bậc thềm giảng đường. Walter cúi người trên đống thư ở bàn đăng ký, quay lưng về phía máy; mọi người đang nhìn Lori. Cận ngón cái Walter trượt một phong thư vàng cũ ghi tên Grace Miller và dòng OPEN AT 18 khỏi đống thư vào túi áo len xanh navy.

**GRACE (VO):** "Ông ta mất quầy bưu điện. Mẹ tôi giữ được mái nhà. Tháng Chín sang năm, tôi sẽ đón chuyến xe của Lori ngay ở cổng này."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Chữ ký của chính mình *(True)*

Giữa tiếng chuông hai giờ, thầy Everett báo Lori có chỗ làm thêm ở thư viện từ thứ Hai và đưa Grace phiếu nhận suất; Grace nhặt cây bút bi lăn tới chân mình và ký xong tên, tiếng chuông thứ hai vang lên. Thanh tra bưu chính băng qua sân, gỡ chùm chìa khóa và bảng tên đồng khỏi người Walter, bỏ lưỡi dao lam gấp vào túi bưu phẩm rồi dán nhãn niêm phong đỏ; không có còng tay. Từ đáy túi, thầy Everett rút hồ sơ GIẤY NỢ NHÀ của M. Miller đóng dấu VOID và nói thanh tra đã cho hủy mọi giấy nợ Walter lừa lấy. Lori xin lỗi vì đã im quá lâu và trao Grace hộp thiếc giữ những thứ bố em từng giấu. Cuối cùng thanh tra nhặt từ đống thư một phong thư vàng cũ đưa Grace: tên cô và dòng 'OPEN AT 18' bằng nét chữ của bố, dấu bưu điện tháng 1 năm 1980, hai tháng sau khi bố mất; ngón cái Grace luồn dưới nắp thư, dòng đầu hiện ra: 'Gracie'.

**END_TRUE_SUPREME_A** (9s) — Everett bên trái trượt tấm phiếu nhận suất trắng cho Grace bên phải, tiếng chuông tháp đang điểm.

**EVERETT:** "Em Lori, thư viện có một chỗ làm thêm cho em, tám giờ sáng thứ Hai. Em Grace, phiếu nhận suất của em đây."

**END_TRUE_SUPREME_B** (7s) — Grace khép môi, ký nốt chữ cái cuối tên mình trên phiếu nhận suất bằng chính cây bút bi vừa lăn tới chân cô. Tiếng chuông thứ hai vang lên, đàn bồ câu bay vụt khỏi mái tháp trên sân gạch.

**END_TRUE_SUPREME_C** (8s) — Người đàn ông áo vest xám cầm ví đựng huy hiệu da băng qua nền gạch từ dãy nhà gạch tới bàn; Walter đứng cứng bên đống thư. Thanh tra gỡ chùm chìa khóa đồng khỏi thắt lưng Walter và bảng tên đồng khỏi áo ông; Walter đứng cứng, hai tay trống. Cận bàn tay thanh tra thả lưỡi dao lam gấp lấy từ cổ tay áo Walter vào miệng túi bưu phẩm; nhãn niêm phong đỏ đã kẹp sẵn trên quai; không có còng tay.

**END_TRUE_SUPREME_D** (10s) — Everett nhấc từ chiếc túi bưu phẩm mở một tập hồ sơ mỏng, trao về phía Grace. Cận tập hồ sơ GIẤY NỢ NHÀ của M. Miller với con dấu VOID đỏ chéo trên bìa.

**EVERETT:** "Thanh tra đã hủy mọi giấy nợ ông ta lừa lấy. Em Grace, mẹ em giữ được nhà."

**END_TRUE_SUPREME_E** (11s) — Lori nói, hai tay chìa chiếc hộp thiếc vàng nắp đóng, nước mắt chảy dọc những nốt tàn nhang, mắt nhìn chằm chằm sang bên phải ngoài khung hình. Walter khép môi, nhìn xuống chiếc thắt lưng trống nơi chùm chìa khóa từng treo và chiếc áo không còn bảng tên; hai tay buông thõng.

**LORI:** "Ông ấy vẫn là bố em, chị Grace. Em xin lỗi. Hộp thiếc này là của chị. Mọi thứ bố cố giấu đều ở trong đó."

**END_TRUE_SUPREME_F** (13s) — Grace nhận phong thư vàng cũ từ tay thanh tra, nét bút xanh đã phai ghi tên cô. Cận dấu bưu điện tròn MILLFIELD OH ngày 14 tháng 1 năm 1980, và chữ T. MILLER ở góc trên. Cận ngón cái Grace luồn dưới nắp phong thư vàng, giấy cũ tách ra khẽ; dòng đầu trên tờ thư gấp hiện ra bằng mực xanh phai: Gracie.

**GRACE (VO):** "Bố mất năm 1979. T. Miller là tên bố. Dấu bưu điện năm 1980. Hôm nay tôi tròn mười tám. Ai đã gửi nó?"

*Sau kết cục: Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

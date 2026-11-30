# KỊCH BẢN PHÂN NHÁNH — MY EX'S SECOND WEDDING: TỔ CHỨC ĐÁM CƯỚI CHO CHỒNG CŨ TẠI VƯỜN NHO NAPA

> Bản kịch bản game `GM19` (`kich-ban-game/19_my_exs_second_wedding`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *MY EX'S SECOND WEDDING*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Đám cưới chồng cũ, điều tra tài chính, lãng mạn chậm · Mỹ · Thung lũng Napa · Đám cưới chồng cũ và khoản nợ bị ghim

**Cơ chế:** kịch bản game GM19 · 11 cảnh, 7 kết cục, 11 lựa chọn · 2 cờ: `joint_invoice_checked`, `creditor_seat_found` · 1 lượt chơi 153–455s (trung vị 288s)

**Cấu trúc:** Ký phiếu nhận nợ để đám cưới êm đẹp, hay mang hóa đơn lên lối đi và đặt ghế cho chủ nợ ngồi cạnh chú rể?

> Người tổ chức tiệc cưới Vivian Hartwell (33 tuổi) bị chồng cũ Derek thuê điều phối đám cưới lần hai ở vườn nho Napa của nhà Calloway, rồi bị ép ký phiếu nhận nợ 146.000 đô. Khoản cọc ấy lấy từ tài khoản chung của studio Hartwell mà Derek từng thề đã đóng. Chú của cô dâu là Trent Calloway đã đặt tờ hóa đơn trước mặt cô và xếp chủ nợ của Derek ngồi bàn số một. Derek cần hai chữ ký trong ngày cưới: của Vivian để che vụ rút tiền, của cô dâu để gánh khoản nợ 2,35 triệu đô.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `joint_invoice_checked` | Cần đọc hóa đơn đặt cọc từ tài khoản chung trước |
| `creditor_seat_found` | Cần mở sổ khách mời để thấy tên chủ nợ trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Tờ phiếu và cây bút"]
    S01 --> C1{"LỰA CHỌN 1: Tờ phiếu và cây bút"}
    C1 -->|"1A · Đọc tờ hóa đơn Trent vừa đè lên phiếu nhận nợ (đặt cờ JOINT_INVOICE_CHECKED)"| S01_INSPECT
    C1 -->|"1B · Búng cành hoa cài áo dự phòng vào ve áo Derek"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Tài khoản chưa đóng"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Tài khoản chưa đóng"}
    C2 -->|"2A · Nhìn cuốn sổ khách mời Trent đẩy tới (đặt cờ CREDITOR_SEAT_FOUND)"| S01_CLUE_HUB
    C2 -->|"2B · Cầm hóa đơn ra thẳng sân lễ, chưa hỏi thêm"| S03
    S01_TAUNT["S01_TAUNT · Cành hoa cài áo"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Cành hoa cài áo"}
    C3 -->|"3A · Đọc tờ hóa đơn nằm cạnh phiếu bị ghim (đặt cờ JOINT_INVOICE_CHECKED)"| S01_INSPECT
    C3 -->|"3B · Cô dâu Brooke vừa bước vào hầm rượu"| S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · Vị khách ở bàn số một"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Vị khách ở bàn số một"}
    C4 -->|"4A · Cầm hóa đơn bước lên lối đi giữa vườn nho (cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C4 -->|"4B · Ra sân lễ, nhìn xem ông khách bàn số một làm gì"| S03
    S03["S03 · Lối đi giữa hai hàng nho"]
    S03 --> C5{"LỰA CHỌN 5: Lối đi giữa hai hàng nho"}
    C5 -->|"5A · Đặt bút ký cho xong buổi lễ (khi CHƯA có cờ JOINT_INVOICE_CHECKED (1A / 3A / 6B))"| END_KARMA
    C5 -->|"5B · Cầm hóa đơn bước thẳng lên lối đi (cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)"| S02_BRINK
    C5 -->|"5C · Gạt bút ra: không ký, không lấy tiền công"| END_BITTERSWEET
    S01_PRESSURE["S01_PRESSURE · Mười lăm phút trước giờ lễ"]
    S01_PRESSURE --> C6{"LỰA CHỌN 6: Mười lăm phút trước giờ lễ"}
    C6 -->|"6A · Ra thẳng sân lễ để kịp giờ cô dâu vào lễ"| S03
    C6 -->|"6B · Đọc tờ giấy Brooke vừa chỉ (đặt cờ JOINT_INVOICE_CHECKED)"| S01_INSPECT
    S02_BRINK["S02_BRINK · Hóa đơn dưới vòm hoa"]
    S02_BRINK --> C7{"LỰA CHỌN 7: Hóa đơn dưới vòm hoa"}
    C7 -->|"7A · Nghe Brooke nói vì sao cô cản bảo vệ (cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)"| S02
    C7 -->|"7B · Vác chiếc ghế bàn số một lên vòm hoa (cần cờ CREDITOR_SEAT_FOUND: đi 2A)"| S04_BROADCAST
    C7 -->|"7C · Gấp tờ hóa đơn vào túi áo, quay lưng bước khỏi lối đi"| END_BITTERSWEET
    S02["S02 · Hai chữ ký trong một ngày"]
    S02 --> C8{"LỰA CHỌN 8: Hai chữ ký trong một ngày"}
    C8 -->|"8A · Vác chiếc ghế bàn số một lên vòm hoa (cần cờ CREDITOR_SEAT_FOUND: đi 2A)"| S04_BROADCAST
    C8 -->|"8B · Bắt Derek ký giấy hoàn trả quỹ trước mặt nhà Calloway (cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)"| END_REDEEM
    C8 -->|"8C · Để Trent hủy phiếu nhận nợ rồi lên xe rời Napa"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Chiếc ghế bên chú rể"]
    S04_BROADCAST --> C9{"LỰA CHỌN 9: Chiếc ghế bên chú rể"}
    C9 -->|"9A · Hét gọi Trent chặn Derek lại"| S05_SCUFFLE
    C9 -->|"9B · Mặc hắn bỏ chạy"| END_RUNAWAY
    S05_SCUFFLE["S05_SCUFFLE · Rượu tràn lối đi"]
    S05_SCUFFLE --> C10{"LỰA CHỌN 10: Rượu tràn lối đi"}
    C10 -->|"10A · Nhặt sơ đồ dưới sỏi, bước tới chỗ Brooke"| S06_BOSS_SHOWDOWN
    C10 -->|"10B · Dắt Brooke ra khỏi lối đi ướt rượu, bỏ sơ đồ lại trên sỏi"| END_WALKOUT
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Cây bút chì đỏ"]
    S06_BOSS_SHOWDOWN --> C11{"LỰA CHỌN 11: Cây bút chì đỏ"}
    C11 -->|"11A · Gạch tên Derek khỏi sơ đồ chỗ ngồi"| END_TRUE_SUPREME
    C11 -->|"11B · Đặt bút chì vào tay Brooke, lùi lại để cô quyết"| END_BRIDE
    END_KARMA(["BAD ENDING (KARMA) · Hai chữ ký không ai đọc"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Không ký, rời trang trại rượu"])
    END_REDEEM(["REDEMPTION ENDING · Một năm ngồi cạnh cửa"])
    END_RUNAWAY(["SPECIAL ENDING · Cổng sắt khép lại"])
    END_WALKOUT(["SPECIAL ENDING · Cô dâu bước ra khỏi lễ"])
    END_TRUE_SUPREME(["TRUE ENDING · Ghế chú rể đổi bàn"])
    END_BRIDE(["SPECIAL ENDING · Cô dâu mua lại chú rể"])
```

### Tuyến nhân vật
* **Vivian:** Người tổ chức tiệc cưới, vợ cũ của chú rể / Nữ chính
* **Trent:** Chú của cô dâu, người phụ trách hợp đồng trang trại rượu
* **Derek:** Chồng cũ của Vivian, chú rể đang trốn nợ
* **Brooke:** Cô dâu mới của Derek, tưởng là tình địch nhưng cũng bị lừa

**Chủ đề:** Người sắp xếp chỗ ngồi cho cả bàn tiệc sẽ quyết định ai phải đứng dậy trả giá

---

### S01 · Tờ phiếu và cây bút · 33s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Trong phòng điều phối hầm rượu Napa, Derek ghim tờ phiếu nhận nợ 146.000 đô xuống bàn, nhét cây bút vào tay Vivian và dọa nói với nhà Brooke rằng cô đến phá đám cưới để xin quay lại. Trent, chú của cô dâu, bước ra khỏi dãy thùng sồi, đặt tờ hóa đơn đặt cọc đè lên tờ phiếu và nói cô nên đọc nó trước khi ký.

**S01_A** (5s) — Cận bàn tay Derek áo ngà ghim tờ phiếu nhận nợ xuống mặt gỗ, nhét cây bút vào kẽ ngón tay Vivian; cô giật tay lại. Vivian khép môi, huy hiệu đồng cài trên ve áo, mắt ngước nhìn Derek ngoài khung; cây bút đen nằm cạnh tay cô, sơ đồ chỗ ngồi phía sau.

**VIVIAN (VO):** "Chồng cũ thuê tôi dựng đám cưới. Rồi đẩy nợ sang tôi."

**S01_B** (10s) — Derek ghim tờ phiếu nhận nợ xuống bàn bằng một tay, tay kia chìa cây bút, nghiêng người dí sát mặt Vivian; cành hoa cài áo dự phòng nằm cạnh sơ đồ. Vivian khép môi, bàn tay vẫn úp phẳng trên mặt bàn, không đưa ra nhận bút.

**DEREK:** "Ký tên em vào đó đi, Viv. Không thì nhà Brooke sẽ nghe chuyện em phá đám cưới để xin anh quay lại."

**S01_C** (8s) — Vivian khép môi, nhìn xuống tờ phiếu nhận nợ bị ghim góc dưới bàn tay Derek; cây bút nằm nguyên đó, cô chưa chạm vào. Cận dòng đóng dấu PLANNER ASSUMES BALANCE $146,000 trên tờ phiếu nhận nợ, cây bút đen nằm vắt ngang bên dưới.

**VIVIAN (VO):** "Ly hôn hồi tháng Tư. Tháng Sáu đã đặt vườn nho Napa. Sao anh ta cần tên tôi trên tờ phiếu nhận nợ?"

**S01_D** (10s) — Trent bước ra từ dãy thùng sồi, đặt tờ hóa đơn đặt cọc đè lên tờ phiếu nhận nợ, che kín dòng đóng dấu của Derek. Derek khựng tay trên tờ hóa đơn Trent vừa đè xuống; bàn tay áo lanh ô-liu rút cây bút đen khỏi ngón tay hắn, quai hàm Derek siết lại.

**TRENT:** "Cô Hartwell được tiến cử vì sự chính xác. Để cô ấy đọc hóa đơn trước khi ký."

**[LỰA CHỌN 1]**
* **1A (Đọc tờ hóa đơn Trent vừa đè lên phiếu nhận nợ)** → `S01_INSPECT` *(đặt cờ JOINT_INVOICE_CHECKED)*
* **1B (Búng cành hoa cài áo dự phòng vào ve áo Derek)** → `S01_TAUNT`

### S01_INSPECT · Tài khoản chưa đóng · 42s

*Soát hóa đơn đặt cọc: Từ `S01`, `S01_TAUNT`, `S01_PRESSURE`*

> Derek chộp tờ hóa đơn nhưng tay Trent đã ghì nó xuống bàn. Vivian đọc dấu đỏ rồi thấy một dòng ký mực xanh 'authorized by D. Hartwell': khoản cọc 146.000 đô được rút từ tài khoản chung của studio Hartwell, nơi giữ quỹ dự phòng của cô, mà Derek từng thề đã đóng. Trent nói kế toán trang trại rượu đã đánh dấu tờ này từ đêm qua, còn Derek bảo nhà Calloway đó là quỹ riêng của anh ta. Vivian tự hỏi Trent nhắm tờ giấy vào Derek hay vào cô.

**S01_INSPECT_A** (7s) — Máy lướt dọc bàn gỗ theo tay Vivian kéo tờ hóa đơn khỏi phiếu nhận nợ, nghiêng ra ánh sáng cửa vòm; dấu đỏ tài khoản chung hiện dưới đầu ngón tay.

**S01_INSPECT_B** (9s) — Derek nhoài qua mặt bàn, chộp một góc tờ hóa đơn giật về phía mình, mắt liếc ra cửa vòm. Bàn tay Trent đập xuống góc còn lại của tờ hóa đơn, ghì nó nằm yên trên bàn; vết sẹo ở lông mày và đôi mắt xám của anh bình thản.

**DEREK:** "Sổ sách bình thường thôi, Viv. Đừng đem nó làm phiền gia đình vào ngày cưới của anh."

**S01_INSPECT_C** (8s) — Cận dấu đỏ tài khoản chung và con số 146.000 đô trên tờ hóa đơn, bóng ngón tay Vivian lướt qua. Cận dòng chữ ký mực xanh authorized by D. Hartwell ở cuối tờ hóa đơn; đầu ngón tay Vivian lướt ngang qua mà không dừng.

**VIVIAN (VO):** "Tài khoản chung của Hartwell Studio. Anh ta thề đã đóng. Có người đã ký xanh lên đây."

**S01_INSPECT_D** (10s) — Trent khoanh tay cạnh dãy thùng sồi, nhìn thẳng vào Derek bằng ánh mắt trầm tĩnh. Vivian khép môi, ngước mắt khỏi tờ hóa đơn nhìn sang Trent.

**TRENT:** "Kế toán của trang trại đã đánh dấu tờ này từ đêm qua. Derek nói tiền cọc là quỹ riêng của cậu ta. Đó là quỹ dự phòng của cô."

**S01_INSPECT_E** (8s) — Vivian khép môi, cầm tờ hóa đơn giữa hai ngón tay, đưa mắt từ Trent sang Derek rồi nhìn lại tờ giấy.

**VIVIAN (VO):** "Trent không đưa tờ này cho tôi. Anh ấy đặt nó như đặt bẫy. Cho Derek, hay cho tôi?"

**[LỰA CHỌN 2]**
* **2A (Nhìn cuốn sổ khách mời Trent đẩy tới)** → `S01_CLUE_HUB` *(đặt cờ CREDITOR_SEAT_FOUND)*
* **2B (Cầm hóa đơn ra thẳng sân lễ, chưa hỏi thêm)** → `S03`

### S01_TAUNT · Cành hoa cài áo · 32s

*Trả hoa cài áo: Từ `S01`*

> Vivian búng cành hoa cài áo dự phòng vào ngực Derek. Hắn nhặt chiếc ghim bạc, đâm xuyên góc tờ phiếu nhận nợ xuống mặt gỗ sồi để cô không thể gạt nó đi, rồi bảo cô đọc huy hiệu của mình: nhân viên thì không từ chối chú rể.

**S01_TAUNT_A** (7s) — Vivian búng cành hoa cài áo trắng vào ngực Derek; nó nảy khỏi ve áo ngà rồi rơi xuống bàn. Cận chiếc ghim bạc dài lăn qua mặt gỗ sồi xước rồi dừng lại.

**S01_TAUNT_B** (8s) — Vivian đứng thẳng sau bàn điều phối, hai tay úp phẳng lên mặt gỗ, giọng điềm tĩnh.

**VIVIAN:** "Tự cài hoa của anh đi, Derek. Tôi lo ghế ngồi và giờ giấc, không lo thể diện cho anh."

**S01_TAUNT_C** (9s) — Derek cầm chiếc ghim bạc dài ấn mũi ghim xuyên góc tờ phiếu nhận nợ xuống khe giữa hai tấm ván sồi, ghim chặt tờ giấy, nụ cười mỏng dính. Cận chiếc ghim bạc dài ghim góc tờ phiếu nhận nợ xuống khe ván sồi.

**DEREK:** "Đọc huy hiệu của em đi, Viv. Nhân viên. Mà nhân viên thì không từ chối chú rể."

**S01_TAUNT_D** (8s) — Vivian khép môi, nhìn xuống tờ phiếu bị ghim xuống bàn và tờ hóa đơn đặt cọc nằm bên cạnh.

**VIVIAN (VO):** "Còn mười lăm phút nữa là cô dâu vào lễ. Anh ta không xin tôi ký nữa. Anh ta ghim tôi xuống."

**[LỰA CHỌN 3]**
* **3A (Đọc tờ hóa đơn nằm cạnh phiếu bị ghim)** → `S01_INSPECT` *(đặt cờ JOINT_INVOICE_CHECKED)*
* **3B (Cô dâu Brooke vừa bước vào hầm rượu)** → `S01_PRESSURE`

### S01_CLUE_HUB · Vị khách ở bàn số một · 34s

*Đối chiếu sổ khách mời: Từ `S01_INSPECT`*

> Trent trượt cuốn sổ khách mời về phía Vivian: bàn số một, ghế bốn là chủ nợ 2,35 triệu đô mà Derek đã bỏ San Francisco để trốn; ngay dưới ông ta, bằng bút chì mờ, là tên Vivian ở ghế năm. Trent nói ông ta đã hỏi Derek ở đâu nên anh gửi thiệp mời và xếp ông ngồi bàn gia đình ngay cạnh vòm hoa. Derek giật tấm thiệp chỗ ngồi của chủ nợ khỏi sơ đồ; Vivian kẹp cổ tay hắn, lấy tấm thiệp và cất vào túi áo.

**S01_CLUE_HUB_A** (7s) — Vivian khép môi, ngón tay chạy dọc cuốn sổ khách mời Trent vừa trượt qua bàn, dừng ở một dòng được tô sáng. Cận dòng tô sáng ghi chủ nợ ở bàn số một, ngay dưới là dòng bút chì mờ V. HARTWELL - SEAT 5 (HELD) cùng nét bút của Trent.

**VIVIAN (VO):** "Bàn số một, ghế bốn: chủ nợ của Derek. Ngay dưới ông ta, bằng bút chì, là tên tôi."

**S01_CLUE_HUB_B** (10s) — Trent đứng cạnh dãy thùng sồi, một tay chống lên mép sổ khách mời, nói chậm và rõ. Derek biến sắc, mắt dán vào tấm sơ đồ chỗ ngồi sau lưng Vivian.

**TRENT:** "Vị khách ghế bốn là chủ nợ, cho Derek vay hơn hai triệu đô. Cậu ta bỏ San Francisco chạy trốn thay vì trả."

**S01_CLUE_HUB_C** (8s) — Derek nhoài tay tới sơ đồ chỗ ngồi, giật tấm thiệp chỗ ngồi của chủ nợ khỏi kẹp vàng. Bàn tay Vivian kẹp cổ tay Derek, giật tấm thiệp chỗ ngồi của chủ nợ khỏi ngón tay hắn.

**DEREK:** "Rút tấm thiệp của ông ta đi, Viv. Báo nhân viên là bàn đó xếp dư chỗ."

**S01_CLUE_HUB_D** (9s) — Trent bước chen vào giữa Derek và sơ đồ chỗ ngồi, ngăn tay hắn với thêm lần nữa. Vivian khép môi, cất tấm thiệp chỗ ngồi của chủ nợ vào túi áo blazer, mắt vẫn nhìn Trent.

**TRENT:** "Chủ nợ hỏi Derek đã đi đâu. Tôi mời ông ta. Bàn gia đình, cạnh vòm hoa."

**[LỰA CHỌN 4]**
* **4A (Cầm hóa đơn bước lên lối đi giữa vườn nho)** → `S02_BRINK` *(cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc hóa đơn đặt cọc từ tài khoản chung trước
* **4B (Ra sân lễ, nhìn xem ông khách bàn số một làm gì)** → `S03`

### S03 · Lối đi giữa hai hàng nho · 49s

*Ra sân lễ vườn nho: Từ `S01_INSPECT`, `S01_CLUE_HUB`, `S01_PRESSURE`*

> Ngoài sân lễ, Vivian, tờ hóa đơn vàng kẹp dưới nách, ôm sơ đồ chỗ ngồi đi dọc lối về phía giá gỗ đầu lối đi. Ở bàn gia đình dài trải khăn trắng có một ông râu trắng mặc vest kem lặng lẽ nhìn Derek. Derek đưa cô chiếc ly rỗng trước mặt khách như thể cô là người phục vụ, rồi gõ tay lên một thùng rượu bên tờ phiếu nhận nợ, dọa nói với cả nhà vợ rằng cô lấy tiền rồi bỏ đi. Ông khách bàn gia đình vẫn chưa động vào ly rượu của mình. Brooke nhắc chuông vườn sắp điểm.

**S03_A** (6s) — Vivian ôm sơ đồ chỗ ngồi trên tấm gỗ sồi, tờ hóa đơn vàng kẹp dưới nách, đi dọc lối giữa hai hàng thùng về phía giá gỗ đầu lối. Ở bàn gia đình dài trải khăn trắng, ông râu trắng vest kem cầm cặp da ngồi một mình, im lặng nhìn về vòm hoa.

**S03_B** (10s) — Derek đứng dưới vòm hoa, không nhìn Vivian, dúi chiếc ly sâm panh rỗng vào tay cô trước mặt hàng ghế đầu. Các ngón tay Vivian siết quanh chân ly rỗng, các đốt tay trắng bệch; mắt cô vẫn nhìn thẳng.

**DEREK:** "Mọi người ơi, ly ai cạn cứ gọi Vivian nhé. Vợ cũ của tôi phụ trách phục vụ hôm nay."

**S03_C** (7s) — Cận chiếc huy hiệu điều phối viên bằng đồng cài trên ve áo blazer của Vivian, chiếc ly rỗng đặt trên thùng rượu mờ phía sau.

**VIVIAN (VO):** "Cũng tháng thu hoạch nho năm chúng tôi cưới. Chỉ khác là giờ tên tôi nằm trên thẻ nhà cung cấp."

**S03_D** (9s) — Derek gõ hai ngón tay xuống nắp thùng rượu cạnh tờ phiếu nhận nợ, mắt quét qua các hàng ghế, nụ cười đã tắt. Cận cây bút treo lơ lửng trên dòng ký trống của tờ phiếu, đầu ngón tay run nhẹ ở mép khung.

**DEREK:** "Tám mươi người đang nhìn, Viv. Em từ chối là họ nghe chuyện em lấy tiền rồi bỏ đi."

**S03_E** (8s) — Vivian nhìn thẳng vào mắt Derek dưới nắng chiều, giọng thấp và đều, tay vẫn úp trên nắp thùng cạnh cây bút. Ở bàn gia đình, ông râu trắng vest kem chưa động vào ly rượu đầy trước mặt, mắt vẫn dán vào chú rể.

**VIVIAN:** "Ký thì tôi gánh nợ của anh. Không ký thì tôi gánh lời nói dối của anh."

**S03_F** (9s) — Brooke đứng cạnh giàn nho đầu lối đi, bên cạnh trụ treo chiếc chuông đồng nhỏ của vườn, hai tay đan trước váy cưới. Cận quả lắc chiếc chuông đồng nhỏ của vườn bắt đầu đung đưa chạm thành chuông.

**BROOKE:** "Còn hai phút nữa chuông điểm, cô Hartwell. Cô đang cầm gì thì mang lên trước."

**[LỰA CHỌN 5]**
* **5A (Đặt bút ký cho xong buổi lễ)** → `END_KARMA` *(khi CHƯA có cờ JOINT_INVOICE_CHECKED (1A / 3A / 6B))*
* **5B (Cầm hóa đơn bước thẳng lên lối đi)** → `S02_BRINK` *(cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc hóa đơn đặt cọc từ tài khoản chung trước
* **5C (Gạt bút ra: không ký, không lấy tiền công)** → `END_BITTERSWEET`

### S01_PRESSURE · Mười lăm phút trước giờ lễ · 35s

*Sức ép giờ làm lễ: Từ `S01_TAUNT`*

> Cô dâu Brooke bước vào hầm rượu trong chiếc váy cưới satin, báo tám mươi khách đang chờ ngoài nắng. Cô nói chú cô tiến cử Vivian vì không bỏ sót chi tiết nào, rồi gõ ngón tay lên tờ hóa đơn đặt cọc trên bàn và nhắc cô bắt đầu từ tờ giấy Derek không muốn cô đọc.

**S01_PRESSURE_A** (6s) — Brooke nâng nhẹ tà váy cưới bước qua cửa vòm hầm rượu, giàn nho sáng nắng phía sau.

**S01_PRESSURE_B** (10s) — Brooke dừng cạnh dãy thùng sồi, hai tay đan trước váy cưới, giọng dứt khoát.

**BROOKE:** "Tám mươi khách đang chờ ngoài nắng, cô Hartwell. Chú tôi bảo cô không bỏ sót chi tiết nào."

**S01_PRESSURE_C** (9s) — Cô dâu đứng nghiêng ở cuối hầm rượu, hoa tai ngọc trai đung đưa bên má, mắt nhìn thẳng về phía Vivian.

**VIVIAN (VO):** "Hai mươi bảy tuổi, đeo đôi ngọc trai mẹ anh ta từng hứa cho tôi. Và cô ấy không nhìn tôi như nhìn tình địch."

**S01_PRESSURE_D** (10s) — Brooke gõ một ngón tay lên tờ hóa đơn đặt cọc nằm trên bàn rồi quay ra cửa vòm.

**BROOKE:** "Kiểm tra từng chi tiết đi, cô Hartwell. Bắt đầu từ tờ giấy anh ấy không cho cô đọc."

**[LỰA CHỌN 6]**
* **6A (Ra thẳng sân lễ để kịp giờ cô dâu vào lễ)** → `S03`
* **6B (Đọc tờ giấy Brooke vừa chỉ)** → `S01_INSPECT` *(đặt cờ JOINT_INVOICE_CHECKED)*

### S02_BRINK · Hóa đơn dưới vòm hoa · 34s

*Đưa hóa đơn ra sân lễ: Từ `S01_CLUE_HUB`, `S03`*

> Vivian đi giữa hai hàng thùng rượu, giơ tờ hóa đơn đặt cọc 146.000 đô; ở bàn gia đình, ông râu trắng bàn số một, chủ nợ ghế bốn của Derek, đóng cặp da, nhìn cô rồi nhìn chú rể. Cô hỏi chú rể tài khoản nào đã trả tiền vườn nho. Derek gọi cô là vợ cũ đang ghen với cô dâu rồi gọi bảo vệ. Từ xa dưới vòm hoa, Brooke đã quay đầu nhìn lối đi, một góc giấy hồng thò ra khỏi dải ruy băng bó hoa; hai bảo vệ bước tới thì cô bước ra chặn trước mặt họ; Trent đưa hai ngón tay, hai bảo vệ khựng lại và quay sang nghe anh.

**S02_BRINK_A** (7s) — Máy theo sau lưng Vivian cầm hóa đơn lên lối đi giữa hai hàng thùng; xa xa dưới vòm hoa, cô dâu Brooke quay đầu nhìn lại, một góc giấy hồng thò ra khỏi dải ruy băng bó hoa. Ở bàn gia đình, ông râu trắng vest kem đóng cặp da lại, ngẩng lên nhìn Vivian đi qua rồi nhìn sang chú rể.

**VIVIAN (VO):** "Bàn gia đình số một, ghế bốn: chủ nợ của Derek. 2,35 triệu đô, ông ta chưa rời mắt."

**S02_BRINK_B** (8s) — Vivian đặt sơ đồ chỗ ngồi lên giá gỗ đầu lối đi rồi giơ cao tờ hóa đơn đặt cọc về phía hàng ghế đầu.

**VIVIAN:** "Trước khi cô dâu bước vào, hãy hỏi chú rể tài khoản của ai đã trả tiền vườn nho này."

**S02_BRINK_C** (9s) — Derek cười gượng, chỉ thẳng vào Vivian rồi phẩy hai ngón tay gọi bảo vệ, mắt nhìn khách mời. Hai bảo vệ áo polo xanh navy rời cổng vườn nho, sải bước lên lối đi.

**DEREK:** "Cô ta là vợ cũ tôi, và đang ghen với cô dâu của tôi. Bảo vệ, đưa cô ta ra ngoài ngay!"

**S02_BRINK_D** (10s) — Brooke bước vào lối đi chặn trước hai bảo vệ, giơ một bàn tay ngăn họ lại, bó hoa cưới buông bên người. Qua vai Brooke: góc giấy hồng gấp thò ra khỏi dải ruy băng bó hoa ở tiền cảnh; phía sau, Trent đưa hai ngón tay, hai bảo vệ khựng lại rồi quay sang nghe anh.

**BROOKE:** "Cô Hartwell không ra khỏi đây khi tôi chưa nghe hết. Không ai ở đây được động vào chị ấy, Derek."

**[LỰA CHỌN 7]**
* **7A (Nghe Brooke nói vì sao cô cản bảo vệ)** → `S02` *(cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc hóa đơn đặt cọc từ tài khoản chung trước
* **7B (Vác chiếc ghế bàn số một lên vòm hoa)** → `S04_BROADCAST` *(cần cờ CREDITOR_SEAT_FOUND: đi 2A)* · khi bị khóa: Cần mở sổ khách mời để thấy tên chủ nợ trước
* **7C (Gấp tờ hóa đơn vào túi áo, quay lưng bước khỏi lối đi)** → `END_BITTERSWEET`

### S02 · Hai chữ ký trong một ngày · 33s

*Brooke lên tiếng: Từ `S02_BRINK`*

> Brooke rút tờ phụ lục nợ hôn nhân màu hồng từ dải ruy băng bó hoa: cô tìm thấy nó trong tập hồ sơ đăng ký kết hôn, chờ chữ ký của cô sau lời thề, nên mới nhờ chú Trent tiến cử Vivian; Derek mới là người ký thuê cô. Vivian hiểu Derek cần hai chữ ký: của cô để che vụ rút tiền, của Brooke để gánh nợ. Trent nói anh biết chỉ một người tổ chức tiệc chịu kiểm từng dòng sổ. Derek chộp khuỷu tay Brooke, cô giật ra.

**S02_A** (10s) — Brooke rút tờ phụ lục nợ hôn nhân màu hồng từ dải ruy băng bó hoa, mở ra trước mặt Vivian. Derek sững người dưới vòm hoa, nụ cười tắt hẳn, màu máu rút khỏi mặt.

**BROOKE:** "Chú em tiến cử chị. Còn Derek tự tay ký thuê chị. Tờ này nằm trong hồ sơ đăng ký kết hôn của em, chờ chữ ký em."

**S02_B** (8s) — Vivian khép môi nhìn Brooke, cô dâu trẻ khẽ gật đầu đứng cùng chiến tuyến. Cận tiêu đề tờ phụ lục nợ hôn nhân và dòng ký còn trống.

**VIVIAN (VO):** "Hai chữ ký: của tôi vùi vụ ăn cắp. Trang hai tờ giấy hồng bắt cô ấy trả nợ cho anh ta."

**S02_C** (9s) — Trent đứng cạnh dãy thùng sồi, nhìn thẳng vào Vivian khi nói.

**TRENT:** "Brooke cần một người kiểm tra từng dòng. Tôi chỉ biết một người tổ chức tiệc như vậy."

**S02_D** (6s) — Derek nhoài tới chộp khuỷu tay Brooke; cô giật mạnh tay ra, mắt không rời hắn.

**[LỰA CHỌN 8]**
* **8A (Vác chiếc ghế bàn số một lên vòm hoa)** → `S04_BROADCAST` *(cần cờ CREDITOR_SEAT_FOUND: đi 2A)* · khi bị khóa: Cần mở sổ khách mời để thấy tên chủ nợ trước
* **8B (Bắt Derek ký giấy hoàn trả quỹ trước mặt nhà Calloway)** → `END_REDEEM` *(cần cờ JOINT_INVOICE_CHECKED: đi 1A hoặc 3A hoặc 6B)* · khi bị khóa: Cần đọc hóa đơn đặt cọc từ tài khoản chung trước
* **8C (Để Trent hủy phiếu nhận nợ rồi lên xe rời Napa)** → `END_BITTERSWEET`

### S04_BROADCAST · Chiếc ghế bên chú rể · 32s

*Đặt ghế cho chủ nợ: Từ `S02_BRINK`, `S02`*

> Vivian vác một chiếc ghế trắng có kẹp tấm thiệp chỗ ngồi THE LENDER lên vòm hoa, đặt ngay cạnh chú rể và mời ông khách ghế bốn ngồi đó. Ông râu trắng đứng dậy khỏi bàn gia đình, hai luật sư vest đen đứng dậy theo, đi dọc lối đi và ngồi xuống với cặp da trên đầu gối. Derek chộp cổ tay Brooke, hối cha chủ hôn bắt đầu lời thề; Brooke giật tay ra, Derek buông ra và liếc ra cổng.

**S04_BROADCAST_A** (8s) — Máy theo Vivian vác chiếc ghế gỗ trắng có kẹp tấm thiệp chỗ ngồi dọc lối đi, khách ngoái đầu nhìn. Cận tấm thiệp chỗ ngồi THE LENDER kẹp vàng trên lưng ghế trắng, ngón tay Vivian miết phẳng nó. Dưới vòm hoa, Vivian đặt chiếc ghế trắng xuống sỏi ngay cạnh Derek; cha chủ hôn lùi nửa bước.

**S04_BROADCAST_B** (9s) — Vivian đứng cạnh chiếc ghế, đưa một bàn tay mời về phía hàng ghế đầu.

**VIVIAN:** "Thưa ông, bàn số một đã dời lên đây. Chỗ của ông ở cạnh chú rể."

**S04_BROADCAST_C** (7s) — Ông râu trắng vest kem đứng dậy khỏi bàn gia đình, bước lên lối đi giữa khách nghiêng người tránh; hai luật sư vest đen cầm cặp hồ sơ đứng dậy theo sau. Nụ cười của Derek chết cứng khi ông râu trắng ngồi xuống chiếc ghế cạnh hắn và mở cặp da trên đầu gối.

**VIVIAN (VO):** "Ông ta mang hai luật sư đến đám cưới."

**S04_BROADCAST_D** (8s) — Derek chộp cổ tay Brooke, kéo cô về phía cha chủ hôn, miệng hét ra lệnh. Brooke giật cổ tay ra và lùi một bước, mắt lạnh; Derek mở bàn tay trống, liếc ra cổng vườn nho.

**DEREK:** "Cha chủ hôn, bắt đầu lời thề ngay! Brooke, nói cùng anh, nhanh lên!"

**[LỰA CHỌN 9]**
* **9A (Hét gọi Trent chặn Derek lại)** → `S05_SCUFFLE`
* **9B (Mặc hắn bỏ chạy)** → `END_RUNAWAY`

### S05_SCUFFLE · Rượu tràn lối đi · 39s

*Chặn Derek giữa hàng thùng: Từ `S04_BROADCAST`*

> Derek xô cha chủ hôn, lao dọc lối đi; Vivian hét gọi Trent chặn lại, hắn va đổ giá gỗ khiến sơ đồ chỗ ngồi rơi xuống sỏi. Trent chắn ngang, ghì ve áo Derek vào một thùng rượu, nói bảo vệ đã giữ cổng và mọi người Derek nợ đều đã ở trong khuôn viên. Cái vòi thùng bị khuỷu tay Derek làm bật ra, rượu Cabernet phun đỏ lên ngực áo ngà. Derek van Brooke tin hắn vì hắn làm tất cả cho hai người; cô không nhúc nhích. Trent quay sang Vivian: tờ hóa đơn anh đặt xuống là để bẫy Derek, chưa bao giờ để bẫy cô.

**S05_SCUFFLE_A** (8s) — Vivian ở tiền cảnh bên trái, một tay khum bên miệng, hét gọi Trent; Derek xô cha chủ hôn, chạy thục mạng dọc lối đi giữa hàng thùng, khách đứng nửa chừng khỏi ghế. Vai Derek va vào giá gỗ đầu lối đi; sơ đồ chỗ ngồi đổ úp xuống sỏi, cây bút chì đỏ văng theo dây. Trent bước ra giữa lối đi, một tay giang ngang chắn đường Derek, quai hàm siết chặt.

**S05_SCUFFLE_B** (9s) — Trent bên trái tóm ve áo ngà của Derek bằng cả hai tay, ghì hắn vào thùng rượu sồi bên phải. Khuỷu tay Derek đập vào cái vòi gỗ cắm trên thùng; nó bật lỏng ra.

**TRENT:** "Bảo vệ đã giữ cổng rồi, Derek. Mọi người cậu nợ đều đã ở trong khuôn viên."

**S05_SCUFFLE_C** (7s) — Cận vòi thùng bật lỏng: dòng rượu Cabernet đỏ sẫm phun ngang khung hình. Derek giật lùi khi rượu đỏ phun ướt ngực và ve áo dạ hội ngà, rượu nhỏ từ cằm xuống hai bàn tay.

**S05_SCUFFLE_D** (9s) — Derek đỏ rượu từ ngực xuống tay, quay về phía Brooke ngoài khung, giọng lạc đi. Brooke đứng yên giữa lối đi, hai tay giữ bó hoa cưới, không nhúc nhích.

**DEREK:** "Brooke, đây là cái bẫy! Anh làm tất cả vì hai đứa mình!"

**S05_SCUFFLE_E** (6s) — Trent buông ve áo Derek, quay sang Vivian, nói chậm, giọng bình thản, mắt xám nhìn thẳng.

**TRENT:** "Tờ hóa đơn đó tôi đặt xuống là để bẫy cậu ta, Vivian. Chưa bao giờ là bẫy cô."

**[LỰA CHỌN 10]**
* **10A (Nhặt sơ đồ dưới sỏi, bước tới chỗ Brooke)** → `S06_BOSS_SHOWDOWN`
* **10B (Dắt Brooke ra khỏi lối đi ướt rượu, bỏ sơ đồ lại trên sỏi)** → `END_WALKOUT`

### S06_BOSS_SHOWDOWN · Cây bút chì đỏ · 55s

*Đối chất trước chủ nợ: Từ `S05_SCUFFLE`*

> Vivian nhặt sơ đồ chỗ ngồi khỏi sỏi, cây bút chì đỏ đung đưa trên dây. Brooke rút tờ phụ lục nợ hôn nhân màu hồng từ dải ruy băng bó hoa và đọc to trang hai: người vợ trả mọi khoản nợ cũ của chồng. Derek, ướt đẫm rượu, nói tài khoản là tài khoản chung nên chủ nợ sẽ đòi cả Vivian. Cô đưa tờ hóa đơn cho ông râu trắng đọc dòng chữ ký mực xanh duy nhất, D. Hartwell, và ngón tay ông gõ ngay dưới tên đó. Derek lao tay giật tờ hóa đơn; ông úp cặp da lên cổ tay hắn, ghim nó cùng tờ giấy xuống đầu gối mình. Trent nói ông ta đến vì một chữ ký và đã đọc xong. Vivian cầm bút chì đỏ trước ô chú rể.

**S06_BOSS_SHOWDOWN_A** (6s) — Vivian khép môi, nhấc tấm sơ đồ khỏi sỏi bằng hai tay, cây bút chì đỏ đung đưa trên sợi dây. Toàn cảnh dưới vòm hoa: ông râu trắng ngồi ghế trắng cạnh chú rể, Trent đứng sát vai Derek ướt rượu, khách đứng dọc lối đi.

**S06_BOSS_SHOWDOWN_B** (10s) — Brooke rút tờ phụ lục màu hồng từ dải ruy băng bó hoa, mở ra bằng hai tay rồi nói về phía Derek ngoài khung. Derek đỏ rượu, môi mím chặt, nhìn tờ giấy hồng bị đọc to trước hàng ghế đầu.

**BROOKE:** "Trang hai, Derek. Người vợ trả mọi khoản nợ cũ của chồng. Anh giấu nó trong hồ sơ kết hôn của em."

**S06_BOSS_SHOWDOWN_C** (7s) — Vivian bên trái và Brooke bên phải đứng sát vai nhau, cùng nhìn về phía chú rể ngoài khung. Cận bàn tay Vivian nhấc cây bút chì đỏ khỏi sợi dây buộc bên khung sơ đồ.

**VIVIAN (VO):** "Một cây bút chì. Một ô trống. Ai cầm nó, người đó quyết định ai phải trả giá."

**S06_BOSS_SHOWDOWN_D** (9s) — Derek ướt đẫm rượu đỏ, cười gằn trong hơi thở, rít vào mặt Vivian ngoài khung. Vivian khép môi, mắt không chớp, tay vẫn giữ chặt tấm sơ đồ.

**DEREK:** "Đó là tài khoản chung, Viv. Và khi chủ nợ đòi nợ, ông ta đòi luôn cả em."

**S06_BOSS_SHOWDOWN_E** (10s) — Vivian giơ tờ hóa đơn đặt cọc về phía ông râu trắng ngồi trên ghế trắng; cây bút đen vòng vàng cài ở túi áo blazer cô. Cận dòng chữ ký mực xanh authorized by D. Hartwell ở cuối tờ hóa đơn, ngón tay ông râu trắng gõ nhẹ ngay bên dưới.

**VIVIAN:** "Xin ông đọc dòng chữ ký. D. Hartwell. Là tay Derek, không phải tôi."

**S06_BOSS_SHOWDOWN_F** (7s) — Derek ướt đẫm rượu chồm tới, tay lao ra giật tờ hóa đơn trong tay ông râu trắng ngồi ở mép khung, mắt hoảng loạn. Cận từ trên cao: cổ tay áo ngà ướt rượu chồm qua đầu gối người đàn ông ngồi, bàn tay áo vest kem úp cặp da lên cổ tay ấy và tờ hóa đơn.

**S06_BOSS_SHOWDOWN_G** (6s) — Trent đứng sát vai Derek ướt rượu, nói thẳng, đều giọng; phía sau họ ông râu trắng gập cặp da trên đầu gối bằng một tiếng cạch chậm.

**TRENT:** "Ông ta đến vì một chữ ký. Ông ta đã đọc nó. Giờ ông ta đòi nợ."

**[LỰA CHỌN 11]**
* **11A (Gạch tên Derek khỏi sơ đồ chỗ ngồi)** → `END_TRUE_SUPREME`
* **11B (Đặt bút chì vào tay Brooke, lùi lại để cô quyết)** → `END_BRIDE`

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · BAD ENDING (KARMA) – Hai chữ ký không ai đọc *(Karma)*

Vivian ký tờ phiếu nhận nợ mà không đọc hóa đơn đặt cọc. Derek gấp bản sao bỏ túi, nói thứ Hai sổ sách của cô sẽ cho thấy chính cô lấy khoản tiền đó, rồi quay sang nhờ cô dâu ký tiếp. Dưới vòm hoa, Brooke ký một tờ phụ lục hồng trên bàn đăng ký sau lời mở đầu của cha chủ hôn, còn Vivian đứng một mình cuối lối đi, khách ngồi quay lưng về phía cô, với tờ hóa đơn chưa đọc.

**END_KARMA_A** (6s) — Cận chữ ký thật của Vivian vừa viết xong trên dòng ký của tờ phiếu nhận nợ.

**END_KARMA_B** (9s) — Derek gấp bản sao phiếu nhận nợ đã ký bỏ vào túi áo ngà, quay lưng về phía vòm hoa. Vivian khép môi, nhìn theo lưng Derek, cây bút còn trong tay.

**DEREK:** "Đáng tin lắm, Viv. Thứ Hai sổ sách của em sẽ cho thấy chính em lấy khoản tiền đó. Giờ đến lượt cô dâu của anh ký."

**END_KARMA_C** (7s) — Dưới vòm hoa, Brooke ký tờ phụ lục hồng trên bàn đăng ký phủ khăn trắng, Derek cầm cuốn sổ của cha chủ hôn; xa phía sau, ông râu trắng đứng dậy ra về.

**END_KARMA_D** (11s) — Vivian khép môi, đứng một mình cuối lối đi, khách ngồi quay lưng về phía cô, mặt hướng vòm hoa; tờ hóa đơn đặt cọc chưa đọc buông trong tay.

**VIVIAN (VO):** "Tôi ký mà không đọc. Ít phút sau, Brooke ký tờ giấy hồng của anh ta. Không ai trong chúng tôi đọc một dòng."

*Sau kết cục: Quay lại đọc tờ hóa đơn trước khi ký → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Không ký, rời trang trại rượu *(Bittersweet)*

Vivian đẩy tờ phiếu nhận nợ chưa ký trả lại cho Derek và đặt huy hiệu điều phối viên lên trên nó; cô giữ tên mình sạch nhưng mất tiền thù lao và buổi lễ cô dựng nên. Trent viết VOID lên tờ phiếu, nói trang trại rượu sẽ không đòi cô theo tờ giấy đó. Cô ra cổng, bỏ lại huy hiệu trên tờ phiếu và buổi lễ không còn là của mình.

**END_BITTERSWEET_A** (7s) — Vivian đẩy tờ phiếu nhận nợ chưa ký trả lại bằng hai ngón tay rồi đặt huy hiệu điều phối viên bằng đồng lên trên nó. Trent cầm bút dạ đen viết chữ VOID chéo ngang tờ phiếu nhận nợ nằm trên thùng rượu.

**END_BITTERSWEET_B** (10s) — Trent bên trái trao lại tờ phiếu đã hủy cho Vivian bên phải đang khoác túi lên vai. Vivian khép môi, gấp đôi tờ phiếu đã hủy cất vào túi áo blazer, mắt nhìn ra cổng.

**TRENT:** "Trang trại rượu sẽ không đòi cô theo tờ giấy đó, Vivian. Xe đang chờ ở cổng."

**END_BITTERSWEET_C** (12s) — Vivian khép môi, khoác túi bước một mình trên lối sỏi ra cổng trang trại rượu; xa phía sau, vòm hoa nhỏ xíu giữa hàng nho. Cận chiếc huy hiệu điều phối viên bằng đồng nằm trên tờ phiếu đã bị viết VOID, gió lật nhẹ một góc giấy.

**VIVIAN (VO):** "Tên tôi không có trên tờ giấy của anh ta. Còn số tiền thì nằm lại trong túi anh ta. Chuyện gì xảy ra dưới vòm hoa kia, nó không còn là đám cưới của tôi."

*Sau kết cục: Quay lại đọc tờ hóa đơn Trent đã đặt xuống → `S01_INSPECT` · [⏪ Tìm lại bằng chứng] Về sổ khách mời của Trent → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Một năm ngồi cạnh cửa *(Redemption)*

Derek ký giấy hoàn trả quỹ dự phòng 146.000 đô cho studio Hartwell ngay trước mặt nhà Calloway, vì Vivian đe sẽ đưa trang hai của tờ phụ lục hồng cho ông khách bàn số một. Brooke hoãn lễ cưới một năm; cô dùng bút chì đỏ kéo ô chú rể từ bàn chính xuống bàn cuối sát cửa ra. Vivian có chữ ký của hắn nhưng chưa có tiền, chủ nợ chờ được nhưng tiền của cô thì không, và Brooke nhờ cô lên kế hoạch cho đám cưới ấy.

**END_REDEEM_A** (10s) — Vivian đẩy tờ giấy hoàn trả quỹ dự phòng qua nắp thùng rượu sồi về phía Derek ngoài khung. Brooke giơ góc tờ giấy hồng lên giữa hai ngón tay, Trent đứng sát vai cô; phía sau, ông râu trắng ở bàn gia đình nhìn sang.

**VIVIAN:** "Ký giấy hoàn trả đi, Derek. Không thì trang hai tới tay chủ nợ ở bàn số một."

**END_REDEEM_B** (9s) — Derek cúi đầu ký tờ giấy hoàn trả trên nắp thùng, không cười, bàn tay cầm bút cứng đơ. Brooke lặng lẽ gấp tờ phụ lục nợ hôn nhân màu hồng làm tư, nhét vào bó hoa cưới.

**DEREK:** "Một trăm bốn mươi sáu nghìn, trả lại tài khoản studio. Lời của anh, và chữ ký của anh."

**END_REDEEM_C** (10s) — Brooke cầm bút chì đỏ kéo ô chú rể từ bàn chính xuống bàn cuối sát cửa ra trên sơ đồ ở giá gỗ đầu lối đi.

**BROOKE:** "Lễ thề hoãn lại, Derek. Một năm. Anh ngồi cạnh cửa ra cho tới khi trả đủ từng đồng."

**END_REDEEM_D** (11s) — Vivian khép môi, nhìn tấm sơ đồ trên giá gỗ, nơi ô chú rể đã bị kéo xuống bàn cuối. Cận mũi tên bút chì đỏ kéo ô chú rể xuống bàn cuối sát cửa ra trên sơ đồ.

**VIVIAN (VO):** "Cô ấy cho anh ta một năm. Chủ nợ chờ được. Tiền của tôi thì không. Cô ấy còn nhờ tôi lên kế hoạch cho đám cưới ấy."

*Sau kết cục: Quay lại tờ hóa đơn Trent đặt xuống, lần này đặt ghế cho chủ nợ trên vòm hoa → `S01_INSPECT` · Chơi lại từ đầu → `S01`*

#### END_RUNAWAY · SPECIAL ENDING – Cổng sắt khép lại *(Kết phụ)*

Vivian đứng nhìn Derek buông Brooke, trèo qua hàng thùng rượu và chạy xuống lối sỏi. Hai bảo vệ polo xanh navy, đã quay sang nghe Trent từ trước, khép cổng sắt trước mặt hắn. Trent nói cổng sẽ đóng cho tới khi luật sư của chủ nợ đến lấy chìa khóa. Derek bám song cổng, áo ngà vẫn khô, còn sơ đồ chỗ ngồi vẫn nguyên trên giá với chiếc huy hiệu điều phối viên của Vivian đặt trên đó.

**END_RUNAWAY_A** (7s) — Derek leo qua hàng thùng rượu sồi rồi chạy thục mạng xuống lối sỏi về phía cổng vườn nho, khách đứng cả dậy khỏi ghế. Hai bảo vệ polo xanh navy đẩy hai cánh cổng sắt vườn nho khép lại, chặn đường.

**END_RUNAWAY_B** (9s) — Trent đứng sau hai cánh cổng sắt, hai tay đút túi áo vest, nói thẳng ra phía Derek ngoài khung. Derek bám hai tay vào song cổng sắt, áo dạ hội ngà vẫn khô, thở dốc, mắt hoảng loạn.

**TRENT:** "Cổng sẽ đóng, Derek. Luật sư của chủ nợ giữ chìa khóa."

**END_RUNAWAY_C** (11s) — Cận chiếc huy hiệu điều phối viên bằng đồng nằm trên ô chú rể của tấm sơ đồ chỗ ngồi còn nguyên trên giá gỗ. Vivian khép môi, đứng một mình dưới vòm hoa cạnh chiếc ghế trắng trống; cổng sắt nhỏ xíu cuối lối sỏi, sau những hàng khách đang ngồi.

**VIVIAN (VO):** "Anh ta chạy khỏi San Francisco, rồi hết đường ở Napa. Quỹ của tôi giờ là chuyện của chủ nợ."

*Sau kết cục: Quay lại cuốn sổ khách mời của Trent, lần này đừng để Derek chạy thoát → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_WALKOUT · SPECIAL ENDING – Cô dâu bước ra khỏi lễ *(Kết phụ)*

Vivian chìa cánh tay cho Brooke. Cô dâu giữ tờ phụ lục nợ hôn nhân màu hồng, đúng tờ giấy hồng thò ra khỏi bó hoa lúc cô cản bảo vệ, rồi cùng Vivian đi xuống lối đi, bỏ lại Derek ướt đẫm rượu bị hai luật sư vest đen ghì vào thùng. Sơ đồ chỗ ngồi nằm lại trên sỏi, chưa ai gạch ô chú rể, và lần này không ai bắt Vivian ký gì.

**END_WALKOUT_A** (7s) — Vivian chìa cánh tay; Brooke, bó hoa ở tay kia, khoác lấy rồi cả hai quay lưng khỏi vòm hoa. Hai người sánh vai đi xuống lối đi giữa hàng thùng; xa phía sau, Derek ướt đẫm rượu vẫn bị ghì vào thùng, ông râu trắng mở cặp da trên đầu gối.

**END_WALKOUT_B** (9s) — Brooke bước đi bên Vivian, tờ phụ lục hồng gấp cài vào ruy băng bó hoa, nói đều giọng. Vivian khép môi, ngoái nhìn về phía vòm hoa với nửa nụ cười mệt mỏi.

**BROOKE:** "Trang giấy này bắt người vợ trả nợ cũ của chồng. Em giữ nó, chị Vivian."

**END_WALKOUT_C** (12s) — Vivian khép môi và Brooke trong váy cưới đi qua cổng sắt đang mở của vườn nho, tiếng chuông xa xa. Cận tấm sơ đồ chỗ ngồi nằm ngửa trên sỏi, vài giọt rượu đỏ vương trên ô chú rể, cây bút chì đỏ vẫn treo trên dây.

**VIVIAN (VO):** "Sơ đồ nằm lại trên sỏi. Đám cưới nằm lại dang dở. Lần đầu tiên, không ai bắt tôi ký."

*Sau kết cục: Quay lại dưới vòm hoa, lần này ở lại đối chất với Derek đến cùng → `S02_BRINK` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Ghế chú rể đổi bàn *(True)*

Vivian đưa cây bút đen vòng vàng cho ông râu trắng, ông đặt nó lên các ngón tay ướt rượu của Derek, đúng cây bút Derek từng nhét vào tay cô, rồi Vivian gạch chéo ô chú rể bằng bút chì đỏ trên sơ đồ vẫn nguyên trên giá. Hai luật sư vest đen đặt Derek ướt đẫm rượu ngồi xuống bàn gia đình, đối diện chủ nợ; Brooke tuyên bố hôm nay không có đám cưới. Luật sư của chủ nợ đã phong tỏa các tài khoản của Derek, quỹ dự phòng của Vivian nằm trong đó, nhưng thiệp chỗ ngồi của cô đã được Trent đặt sẵn ở bàn số một, ghế năm.

**END_TRUE_SUPREME_A** (7s) — Cận: tay áo lanh ô-liu của Vivian đưa cây bút đen vòng vàng sang tay áo lanh kem; tay đó đặt nó lên các ngón tay ướt rượu của Derek. Vivian khép môi, bút chì đỏ gạch một đường chéo dày qua ô chú rể trên sơ đồ vẫn nguyên trên giá gỗ.

**VIVIAN (VO):** "Cùng cây bút. Khác bàn tay."

**END_TRUE_SUPREME_B** (10s) — Trent đứng cạnh Derek ướt rượu, đưa một tay chỉ về bàn gia đình dài phủ khăn trắng. Hai luật sư vest đen đặt Derek ướt rượu ngồi xuống ghế đối diện ông râu trắng, người đang đẩy một tờ giấy qua khăn trắng.

**TRENT:** "Derek, luật sư của chủ nợ đã phong tỏa các tài khoản của cậu. Chỗ của cậu ở bàn số một, ngay đối diện ông ta."

**END_TRUE_SUPREME_C** (9s) — Brooke đứng cạnh vòm hoa, bó hoa buông bên người, nói thẳng về phía Derek ngoài khung, giọng lạnh. Vivian dựa tấm sơ đồ có đường gạch đỏ vào thùng rượu rồi ngước nhìn Trent giữa ánh hoàng hôn.

**BROOKE:** "Hôm nay không có đám cưới. Không phải với anh ta. Không phải trên đất của chú em."

**END_TRUE_SUPREME_D** (11s) — Vivian khép môi, cúi nhìn tấm thiệp chỗ ngồi của mình đặt cạnh ly rượu dưới ánh đèn lồng. Cận tấm thiệp VIVIAN HARTWELL, bàn số một, ghế năm, trên khăn trắng.

**VIVIAN (VO):** "Các tài khoản bị phong tỏa của Derek giữ cả quỹ của tôi. Tôi sống được. Trent đã sắp sẵn chỗ cho tôi ở bàn số một."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_BRIDE · SPECIAL ENDING – Cô dâu mua lại chú rể *(Kết phụ)*

Vivian đặt bút chì đỏ vào tay Brooke. Cô không gạch tên chú rể mà khoanh tròn ô của hắn: lễ cưới vẫn diễn ra, Derek phải hoàn trả Vivian trước rồi mới trả chủ nợ, và ký ngay trên nắp thùng rượu. Vivian rời vườn nho với tờ giấy hoàn trả trong tay, vẫn không biết ai đang giữ ai.

**END_BRIDE_A** (7s) — Vivian đặt cây bút chì đỏ vào lòng bàn tay mở của Brooke rồi lùi lại một bước. Cận mũi bút chì đỏ khoanh một vòng tròn khép kín quanh ô chú rể trên sơ đồ chỗ ngồi.

**END_BRIDE_B** (10s) — Brooke cầm tấm sơ đồ có khoanh đỏ quanh ô chú rể, nói thẳng với Derek ngoài khung. Derek ướt đẫm rượu, môi run, cúi ký tờ giấy hoàn trả trên nắp thùng rượu sồi; ông râu trắng đứng sát vai hắn.

**BROOKE:** "Lễ cưới vẫn diễn ra. Derek hoàn trả cho chị Vivian trước, rồi mới tới chủ nợ. Sau đó anh mới được nói 'em đồng ý'."

**END_BRIDE_C** (12s) — Vivian một mình đi về phía cổng vườn nho; xa phía sau, cô dâu đứng cạnh chú rể dưới vòm hoa, bàn tay cô kẹp chặt cổ tay hắn. Cận ô chú rể khoanh đỏ trên tấm sơ đồ dựa vào thùng rượu; xa xa chuông đồng bắt đầu ngân.

**VIVIAN (VO):** "Cô ấy không giải thoát mình. Cô ấy mua anh ta. Tôi ra về với giấy nợ của anh ta, và vẫn không biết ai đang giữ ai."

*Sau kết cục: Quay lại lúc đặt ghế cho chủ nợ, lần này tự tay gạch tên Derek → `S04_BROADCAST` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

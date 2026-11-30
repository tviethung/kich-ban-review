# KỊCH BẢN PHÂN NHÁNH — ÁN MẠNG PHÒNG KÍN ĐÊM GIÔNG BÃO: BẺ GÃY NGOẠI PHẠM HOÀN HẢO

> Bản kịch bản game `GM03` (`kich-ban-game/03_tham_tu_pha_an_biet_thu_co`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE LOCKED-ROOM ALIBI AT RAVENWOOD MANOR*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Trinh thám suy luận (Whodunit), Phá mật thất khóa trong, Bẻ gãy bằng chứng ngoại phạm (Detective Mystery FMV) · Âu-Mỹ · Trinh Thám Phá Án Phòng Kín (Locked-Room Whodunit Mystery)

**Cơ chế:** kịch bản game GM03 · 12 cảnh, 6 kết cục, 9 lựa chọn · 2 cờ: `alibi_cracked`, `fishing_line_matched` · 1 lượt chơi 189–429s (trung vị 328s)

**Cấu trúc:** Soi sợi dây cước câu cá ở chốt cửa và chiếc đồng hồ chạy nhanh 15 phút để vạch mặt kẻ tạo hiện trường giả, hay đối chất thẳng từng nghi phạm?

> Đêm công bố di chúc tại dinh thự đảo biệt lập Ravenwood, tỷ phú Lord Arthur được phát hiện ngất lịm vì trúng độc trong thư phòng khóa chốt từ bên trong. Cháu trai Victor và Quản gia Bates lập tức vu tội cho cô cháu gái nuôi Eleanor vì tìm thấy lọ thuốc trong túi áo cô. Thám tử tư Liam Vance chỉ có 10 phút trước khi tàu cảnh sát cập bến để chứng minh căn phòng đã bị khóa từ bên ngoài bằng thủ thuật dây cước và đồng hồ bị vặn sớm 15 phút!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `alibi_cracked` | Bạn chưa kiểm tra đồng hồ và tiếng chuông 9:45 |
| `fishing_line_matched` | Bạn chưa đối chiếu sợi dây câu với Victor |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Bí Ẩn Căn Phòng Khóa Chốt Từ Bên Trong & Màn Đổ Tội Lúc 10 Giờ Đêm"]
    S01 --> C1{"LỰA CHỌN 1: Bí Ẩn Căn Phòng Khóa Chốt Từ Bê…"}
    C1 -->|"1A · [Khám nghiệm hiện trường & Bẻ gãy ngoại phạm 🔍] Soi đồng hồ quả lắc & đối chiếu… (đặt cờ ALIBI_CRACKED)"| S01_INSPECT
    C1 -->|"1B · [Chất vấn trực diện] Truy vấn ngay Victor và Claire về mâu thuẫn lời khai tại h…"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC SUY LUẬN 🔍] Bí Mật Kim Đồng Hồ Bị Vặn Nhanh 15 Phút & Tiếng Chu…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Bí Mật Kim Đồng Hồ Bị Vặn Nhanh…"}
    C2 -->|"2A · [Kiểm tra cuộn dây cước trong túi áo Victor 🔍] Tìm đầu dây cước bị đứt khớp với… (đặt cờ FISHING_LINE_MATCHED)"| S01_CLUE_HUB
    C2 -->|"2B · [Bước vào vòng đối chất 💎] Quay lại giữa phòng đối mặt Victor & Claire để bẫy l…"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Victor & Claire Khẳng Định 'Mật Thất Không Thể Mở Từ…"]
    S01_TAUNT --> S01_PRESSURE
    S01_CLUE_HUB["S01_CLUE_HUB · [KHỚP VẾT ĐỨT VẬT LÝ 🔍] Vết Cắt Răng Cưa Trên Cuộn Cước Trong Túi Áo…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Vết Cắt Răng Cưa Trên Cuộn Cước…"}
    C3 -->|"3A · [Bước chuyển kịch tính ⚡] [KHÁM NGHIỆM TÁCH TRÀ 🍵] Phát Hiện Thuốc Ngủ Hòa Tron…"| S01_TEA_TOXIN_TEST
    C3 -->|"3B · [Hội tụ Đối chất 💎] Để Victor và Claire tự tin khai báo gian dối trước khi lật…"| S01_TAUNT
    C3 -->|"3C · [Gài bẫy ký lời khai 🩸] Đưa biên bản cho Victor & Claire ký xác nhận 'Không hề…"| S03
    S01_PRESSURE["S01_PRESSURE · [ÁP LỰC BÌNH MINH 📜] Thuyền Cảnh Sát Sắp Cập Đảo & Eleanor Sắp Ký Nhậ…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Thuyền Cảnh Sát Sắp Cập Đảo & E…"}
    C4 -->|"4A · [Gài bẫy ký lời khai 🩸] Đưa biên bản cho Victor & Claire ký xác nhận 'Không hề…"| S03
    C4 -->|"4B · [Dựng lại hiện trường ngay 💎] Biểu diễn thủ thuật khóa cửa bằng dây cước ngay k… (cần cờ ALIBI_CRACKED: đi 1A)"| S02
    S01_TEA_TOXIN_TEST["S01_TEA_TOXIN_TEST · [KHÁM NGHIỆM TÁCH TRÀ 🍵] Phát Hiện Thuốc Ngủ Hòa Trong Đường Viên Chứ…"]
    S01_TEA_TOXIN_TEST --> C5{"LỰA CHỌN 5: Phát Hiện Thuốc Ngủ Hòa Trong Đ…"}
    C5 -->|"5A · [Tra khảo nghi phạm số 2: Lady Claire 🔍] Kiểm tra vết sáp nến trên găng tay lụa…"| S01_SUSPECT_CLAIRE
    C5 -->|"5B · [Bước vào Vòng Đối Chất Chung 💎] Tập hợp các nghi phạm tại giữa thư phòng"| S01_TAUNT
    S03["S03 · Khóa Chặt Lời Khai Hữu Thệ Của Hung Thủ Trước Khi Thanh Tra Bước Vào"]
    S03 --> C6{"LỰA CHỌN 6: Khóa Chặt Lời Khai Hữu Thệ Của…"}
    C6 -->|"6A · [Bước chuyển kịch tính ⚡] [THỬ THÁCH KHÓA CỬA TRỰC TIẾP 🔐] Thanh Tra Morrison G…"| S03_DOOR_SEAL_CHALLENGE
    C6 -->|"6B · [Trình diễn Phá Mật Thất 💎] Dùng dây cước khóa cửa từ bên ngoài & chỉ ra vết cắ… (cần cờ ALIBI_CRACKED: đi 1A)"| S02
    S02["S02 · [NÚT HỘI TỤ 2 💎] Dựng Lại Thủ Thuật Dây Cước Khóa Cửa & Vết Cứa Trên…"]
    S02 --> S02_CLOCK_FINGERPRINT_REVEAL
    S01_SUSPECT_CLAIRE["S01_SUSPECT_CLAIRE · [TRA KHẢO LADY CLAIRE 🧤] Bụi Phấn Đánh Bida Lúc 9h45 Trên Găng Tay Lụ…"]
    S01_SUSPECT_CLAIRE --> S01_TAUNT
    S03_DOOR_SEAL_CHALLENGE["S03_DOOR_SEAL_CHALLENGE · [THỬ THÁCH KHÓA CỬA TRỰC TIẾP 🔐] Thanh Tra Morrison Giao Chìa Khóa &…"]
    S03_DOOR_SEAL_CHALLENGE --> C7{"LỰA CHỌN 7: Thanh Tra Morrison Giao Chìa Kh…"}
    C7 -->|"7A · [Trình diễn Phá Mật Thất 💎] Dùng dây cước khóa cửa từ bên ngoài & chỉ ra vết cắ… (cần cờ ALIBI_CRACKED: đi 1A)"| S02
    C7 -->|"7B · [Lật tẩy lọ thuốc ngụy tạo 🔥] Chỉ ra lọ thuốc trong túi áo còn nguyên niêm phon… (cần cờ ALIBI_CRACKED: đi 1A)"| END_REDEEM
    C7 -->|"7C · [Do dự chưa đưa chứng cứ ⛓️] Để Victor giành quyền dẫn dắt cuộc điều tra của cả… (khi CHƯA có cờ ALIBI_CRACKED (1A))"| END_KARMA
    S02_CLOCK_FINGERPRINT_REVEAL["S02_CLOCK_FINGERPRINT_REVEAL · [DẤU VÂN TAY DẦU CÂU CÁ 🕰️] Rắc Bột Huỳnh Quang Lên Kim Phút Đồng Hồ…"]
    S02_CLOCK_FINGERPRINT_REVEAL --> C8{"LỰA CHỌN 8: Rắc Bột Huỳnh Quang Lên Kim Phú…"}
    C8 -->|"8A · [Phát tiếng chuông nhà thờ 9h45 & Vạch mặt đồng hồ lệch giờ 💎] Đập tan bằng chứ… (cần cờ FISHING_LINE_MATCHED: đi 2A)"| S04_BROADCAST
    C8 -->|"8B · [Khép án tại chỗ bằng tang vật dây cước ⚡] Giao Victor cho cảnh sát mà chưa bóc…"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Tiếng Chuông Nhà Thờ 9h45 Vang Lên & Cả Hai Kẻ Đồng…"]
    S04_BROADCAST --> C9{"LỰA CHỌN 9: Tiếng Chuông Nhà Thờ 9h45 Vang…"}
    C9 -->|"9A · [KẾT CỤC 1 — THÁM TỬ HUYỀN THOẠI ĐĂNG QUANG 👑] Lord Arthur tỉnh lại trao thưởng…"| END_TRUE_SUPREME
    C9 -->|"9B · [Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🎖️ KẾT CỤC 5 (SCOTLAND YARD CHIEF CONSULT…"| END_TRUE_SCOTLAND_YARD
    C9 -->|"9C · [Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm ⚡ KẾT CỤC 6 (PLEA DEAL TURNAROUND): Lady…"| END_ACCOMPLICE_TURN
    END_REDEEM(["REDEMPTION ENDING · Lật Tẩy Lọ Thuốc Ngụy Tạo Còn Nguyên Niêm Phong Sáp (- Nối Tiếp S02)"])
    END_KARMA(["BAD ENDING (KARMA) · Người Vô Tội Bị Bắt Oan Vì Bỏ Sót Manh Mối & Thức Tỉnh Suy Luận (- Tu…"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Bắt Được Victor Nhưng Đồng Phạm Claire Thoát Tội Nhờ Băng Ghi Âm (- T…"])
    END_TRUE_SUPREME(["TRUE ENDING · Phá Án Hoàn Hảo & Bản Di Chúc Mới Tại Dinh Thự Ravenwood"])
    END_TRUE_SCOTLAND_YARD(["SPECIAL ENDING · Bổ Nhiệm Cố Vấn Tối Cao Sở Cảnh Sát Luân Đôn"])
    END_ACCOMPLICE_TURN(["SPECIAL ENDING · Lady Claire Xin Làm Nhân Chứng Cáo Buộc Victor Để Giảm Án"])
```

### Tuyến nhân vật
* **Liam:** Thám Tử Tư Suy Luận Hiện Trường / Nam chính
* **Victor:** Gã cháu trai nợ nần dựng hiện trường phòng kín giả
* **Lady Claire:** Đồng phạm làm chứng giả về thời gian tử vong
* **Inspector Morrison:** Chánh Thanh Tra Cảnh Sát Đảo Ravenwood

**Chủ đề:** Mọi hiện trường giả hoàn hảo đều để lại vết xước vật lý dưới con mắt quan sát không bỏ sót một mi-li-mét

---

### S01 · Bí Ẩn Căn Phòng Khóa Chốt Từ Bên Trong & Màn Đổ Tội Lúc 10 Giờ Đêm · 37s

*🎬 HỒI I — MỞ MÀN: Hiện trường thư phòng khóa kín · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Cánh cửa gỗ sồi thư phòng vừa bị phá bung: Lord Arthur bất tỉnh bên tách trà đổ, đồng hồ quả lắc trong phòng chỉ đúng 10h00 tối. Victor và Lady Claire chỉ thẳng vào lọ thuốc rơi từ áo khoác để ép ký biên bản nhận tội, nhưng Thám tử Liam Vance nhận thấy tách trà trên bàn đã đóng váng nguội lạnh từ lâu!

**S01_A** (5s) — Toàn cảnh thư phòng cổ điển dưới ánh chớp: cánh cửa gỗ sồi bị đạp tung, đồng hồ quả lắc chỉ 10:00 tối. Cắt Hard Cut sang trung cảnh cận: Thám tử Liam (môi khép) quỳ một gối bên bàn trà, ngón tay đeo găng chạm vào thành tách sứ lạnh ngắt.

**DẪN CHUYỆN - LIAM (VO):** "Đồng hồ chỉ mười giờ. Tách trà này đã nguội từ ba mươi phút trước."

**S01_B** (12s) — Lady Claire giơ lọ thuốc màu hổ phách và tờ biên bản 'CONFESSION & ARREST WARRANT' ra giữa phòng. Cắt Hard Cut cận cảnh gương mặt sắc lạnh của Claire thúc giục khép hồ sơ trước khi Chánh thanh tra Morrison lên lầu.

**LADY CLAIRE (BUỘC TỘI):** "Cánh cửa chốt chặt từ bên trong và lọ độc dược nằm ngay trong túi áo này! Ký vào biên bản kết án ngay đi!"

**S01_C** (11s) — Liam (môi khép) bước tới cánh cửa gỗ sồi, đưa chiếc kính lúp đồng soi sát vào mặt dưới của thanh chốt cửa ngang. Cắt Hard Cut cực cận qua thấu kính lúp: một vết xước mới tinh hình vòng cung và mẩu dây cước câu cá trong suốt bị đứt kẹt lại ở lỗ khóa ('EVIDENCE TAG #04').

**DẪN CHUYỆN - LIAM (VO):** "Vết ma sát mới tinh trên thanh chốt đồng và một mẩu dây cước câu cá bị đứt—căn phòng này đã bị kéo chốt từ BÊN NGOÀI qua lỗ khóa!"

**S01_D** (9s) — Victor (SCREEN-LEFT) khoanh tay đứng cạnh Lady Claire (SCREEN-RIGHT), tự tin khoe bằng chứng ngoại phạm. Cắt Hard Cut góc thấp cận mặt Victor thách thức Liam chứng minh được hắn có mặt tại phòng lúc 10 giờ.

**VICTOR (NHẾCH MÉP):** "Đúng mười giờ tối tôi đang ở dưới sảnh ghi âm tin nhắn thoại cùng Claire! Bỏ cuộc đi ngài Thám tử!"

**[LỰA CHỌN 1]**
* **1A ([Khám nghiệm hiện trường & Bẻ gãy ngoại phạm 🔍] Soi đồng hồ quả lắc & đối chiếu âm thanh chuông nhà thờ 9h45 (`alibi_cracked=true`))** → `S01_INSPECT` *(đặt cờ ALIBI_CRACKED)*
* **1B ([Chất vấn trực diện] Truy vấn ngay Victor và Claire về mâu thuẫn lời khai tại hiện trường)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC SUY LUẬN 🔍] Bí Mật Kim Đồng Hồ Bị Vặn Nhanh 15 Phút & Tiếng Chuông Nhà Thờ Trong File Ghi Âm · 32s

*🔍 HỒI II.A: Từ `S01`*

> Liam mở mặt kính chiếc đồng hồ quả lắc trong thư phòng, phát hiện dấu vân tay dính dầu câu cá của Victor trên kim phút vừa bị vặn tiến thêm 15 phút. Đồng thời, trong file ghi âm 'ngoại phạm lúc 10h' của Victor lại lọt vào tiếng chuông nhà thờ đảo điểm 3 hồi của lúc 9h45!

**S01_INSPECT_A** (12s) — Liam (môi khép) mở nắp kính đồng hồ quả lắc và rọi đèn nghiêng góc 45 độ lên kim phút bằng đồng. Cắt Hard Cut cực cận: một vết dầu bôi trơn cần câu cá in rõ dấu vân tay cái trên đầu kim phút.

**DẪN CHUYỆN - LIAM (VO):** "Dầu bôi trơn máy câu cá dính ngay trên kim phút! Hắn đã vặn đồng hồ trong phòng nhanh hơn mười lăm phút để dựng hiện trường giả lúc mười giờ!"

**S01_INSPECT_A2** (8s) — Đồng hồ trong phòng đã bị vặn nhanh đúng 15 phút!

**S01_INSPECT_B** (12s) — Liam lọc tạp âm nền trong đoạn ghi âm ngoại phạm mà Victor vừa khoe. Cắt Hard Cut cực cận: sóng âm hiện rõ 3 tiếng chuông nhà thờ điểm khắc 21:45 thay vì 10 tiếng chuông của 22:00!

**DẪN CHUYỆN - LIAM (VO):** "Ba tiếng chuông nhà thờ điểm chín giờ bốn mươi lăm phút lọt vào nền băng! Đoạn ghi âm ngoại phạm lúc mười giờ của hắn là đồ thu sẵn từ trước!"

**[LỰA CHỌN 2]**
* **2A ([Kiểm tra cuộn dây cước trong túi áo Victor 🔍] Tìm đầu dây cước bị đứt khớp với mảnh vỡ ở ổ khóa)** → `S01_CLUE_HUB` *(đặt cờ FISHING_LINE_MATCHED)*
* **2B ([Bước vào vòng đối chất 💎] Quay lại giữa phòng đối mặt Victor & Claire để bẫy lời khai)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Victor & Claire Khẳng Định 'Mật Thất Không Thể Mở Từ Bên Ngoài' · 33s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`, `S01_TEA_TOXIN_TEST`, `S01_SUSPECT_CLAIRE`*

> Tin chắc không ai giải mã được căn phòng khóa trong, Victor và Claire lớn tiếng khẳng định không kẻ nào có thể xuyên tường vào khóa chốt cửa ngoài người ở sẵn bên trong.

**S01_TAUNT_A** (12s) — Victor bước tới gõ tay vào thanh chốt cửa bằng đồng dày cộp. Cắt Hard Cut cận cảnh Victor cười ngạo mạn thách thức.

**VICTOR (THÁCH THỨC):** "Thanh chốt đồng này được cài chặt từ bên trong! Trừ phi tôi có phép xuyên tường, không thì làm sao tôi khóa nó từ bên ngoài được!"

**S01_TAUNT_B** (10s) — Lady Claire giơ chiếc điện thoại hiển thị tệp ghi âm lúc 22:00 lên làm bằng chứng ngoại phạm. Cắt Hard Cut cận cảnh Claire mỉm cười đắc ý.

**LADY CLAIRE (ĐẮC Ý):** "Và đúng mười giờ tối Victor đang ở phòng khách cùng tôi khi nghe thấy tiếng động! Bằng chứng ngoại phạm của chúng tôi là bất khả xâm phạm!"

**S01_TAUNT_C** (11s) — Cú máy tiến chậm (Slow Push-In): Liam (môi khép) lắng nghe hai kẻ thủ ác tự khóa chặt lời khai của chính mình. Cắt Hard Cut cực cận bàn tay Liam xoay nhẹ chiếc kính lúp đồng.

**DẪN CHUYỆN - LIAM (VO):** "Một căn phòng khóa kín và một bằng chứng ngoại phạm hoàn hảo. Theo kinh nghiệm của tôi, thứ gì sạch đến thế chẳng bao giờ là thật."

*[Tiếp tục ▶] Biên bản được đưa cho Eleanor → `S01_PRESSURE`*

### S01_CLUE_HUB · [KHỚP VẾT ĐỨT VẬT LÝ 🔍] Vết Cắt Răng Cưa Trên Cuộn Cước Trong Túi Áo Khoác Của Victor · 31s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Liam nhớ lại vết hằn đỏ trên ngón trỏ phải của Victor — dấu vết đặc trưng khi giật đứt sợi dây cước nylon chịu lực cao sau khi rút qua khe cửa.

**S01_CLUE_HUB_A** (12s) — Liam (môi khép) liếc nhìn bàn tay phải đang giấu sau lưng của Victor. Cắt Hard Cut cực cận: một vết cứa mảnh màu đỏ hằn ngang đốt ngón trỏ của Victor do lực siết dây cước.

**DẪN CHUYỆN - LIAM (VO):** "Vết cứa mảnh màu đỏ ngang đốt ngón trỏ kia—hắn đã bị cứa vào tay lúc giật đứt sợi dây cước qua lỗ khóa!"

**S01_CLUE_HUB_B** (11s) — Ngoài hành lang: Chánh thanh tra Morrison đã bước lên tới bậc thang cuối cùng. Cắt Hard Cut cận cảnh nụ cười tự tin của Thám tử Liam khi mọi mảnh ghép đã hoàn chỉnh.

**DẪN CHUYỆN - LIAM (VO):** "Chánh thanh tra Morrison đã tới cửa. Đã đến lúc sập chiếc bẫy suy luận rồi!"

**S01_CLUE_HUB_C** (8s) — Victor vừa cười vừa khẽ nhét bàn tay phải vào túi áo, che đi vết hằn đỏ trên ngón trỏ.

**[LỰA CHỌN 3]**
* **3A ([Bước chuyển kịch tính ⚡] [KHÁM NGHIỆM TÁCH TRÀ 🍵] Phát Hiện Thuốc Ngủ Hòa Trong Đường Viên Chứ Không Phải Trong Ấm Trà!)** → `S01_TEA_TOXIN_TEST`
* **3B ([Hội tụ Đối chất 💎] Để Victor và Claire tự tin khai báo gian dối trước khi lật bài)** → `S01_TAUNT`
* **3C ([Gài bẫy ký lời khai 🩸] Đưa biên bản cho Victor & Claire ký xác nhận 'Không hề chạm vào ổ khóa hay đồng hồ')** → `S03`

### S01_PRESSURE · [ÁP LỰC BÌNH MINH 📜] Thuyền Cảnh Sát Sắp Cập Đảo & Eleanor Sắp Ký Nhận Tội Để Cứu Người Khác · 37s

*📜 HỒI II.C: Từ `S01_TAUNT`*

> Victor đưa biên bản cho cô cháu nuôi Eleanor, ép cô ký trước khi thuyền cảnh sát cập đảo. Liam phát hiện Eleanor sẵn sàng nhận tội vì tin rằng người bỏ độc là em trai mình. Cô không sợ bị bắt, cô sợ sự thật — điều làm Liam phải nhìn lại định kiến của chính anh về cô.

**S01_PRESSURE_A** (9s) — Victor đặt biên bản lên bàn, đẩy cây bút về phía người đang ngồi ngoài khung hình. Cây bút lăn chậm tới dòng chữ ký còn trống.

**VICTOR (DỊU DÀNG, TẨM ĐỘC):** "Ký đi, Eleanor. Bình minh thuyền cập bến, và sẽ không ai khác phải đau nữa."

**S01_PRESSURE_B** (7s) — Máy trôi chậm dọc thư phòng: mưa đập vào hàng cửa sổ cao, ánh đèn thuyền xa nhấp nháy ngoài biển.

**S01_PRESSURE_C** (10s) — Liam (môi khép) nhìn vết mực mới trên biên bản, nơi ai đó đã tập ký nháp.

**DẪN CHUYỆN - LIAM (VO):** "Cô ấy không sợ tù. Cô ấy nghĩ em trai mình đã làm chuyện này."

**S01_PRESSURE_D** (11s) — Lady Claire đứng ở khung cửa nhìn Liam, giọng nhỏ tới mức chỉ anh nghe thấy.

**LADY CLAIRE (CẢNH BÁO KHẼ):** "Cẩn thận đấy, thám tử. Cứu cô ta có thể đắt hơn số tiền anh được trả."

**[LỰA CHỌN 4]**
* **4A ([Gài bẫy ký lời khai 🩸] Đưa biên bản cho Victor & Claire ký xác nhận 'Không hề chạm vào ổ khóa hay đồng hồ')** → `S03`
* **4B ([Dựng lại hiện trường ngay 💎] Biểu diễn thủ thuật khóa cửa bằng dây cước ngay khi Thanh tra Morrison bước vào)** → `S02` *(cần cờ ALIBI_CRACKED: đi 1A)* · khi bị khóa: Bạn chưa kiểm tra đồng hồ và tiếng chuông 9:45

### S01_TEA_TOXIN_TEST · [KHÁM NGHIỆM TÁCH TRÀ 🍵] Phát Hiện Thuốc Ngủ Hòa Trong Đường Viên Chứ Không Phải Trong Ấm Trà! · 32s

*🍵 HỒI II.A3: Từ `S01_CLUE_HUB`*

> Thám tử Liam dùng thìa bạc thử nước trà còn trong ấm thấy hoàn toàn không có độc — chất gây mê nằm ở viên đường vuông mà chỉ mình Victor có thói quen bỏ vào tách trà của bác mình lúc 9h40!

**S01_TEA_TOXIN_TEST_A** (8s) — Liam (môi khép) kiểm tra chiếc ấm sứ và thố đường bạc trên bàn. Cắt Hard Cut cực cận: viên đường trên cùng trong thố có vết kim tiêm bơm dung dịch thuốc mê không màu. Cắt Hard Cut góc 3: Liam mỉm cười khi xác định chỉ người ngồi uống trà cùng nạn nhân lúc 9h40 mới biết nạn nhân dùng mấy viên đường.

**DẪN CHUYỆN - LIAM (VO):** "Nước trà trong ấm hoàn toàn sạch—thuốc mê đã được bơm vào đúng viên đường vuông pha lúc chín giờ bốn mươi phút!"

**S01_TEA_TOXIN_TEST_B** (10s) — Victor bước chen vào giữa Liam và khay trà, nụ cười cứng lại.

**VICTOR (ĐÁP QUÁ NHANH):** "Bác tôi tối nào cũng uống trà như vậy. Ai mà chẳng biết."

**S01_TEA_TOXIN_TEST_C** (5s) — Viên đường vuông tan không đều trên thìa bạc, để lại một vệt đục nơi mũi kim đã chọc vào.

**S01_TEA_TOXIN_TEST_D** (9s) — Liam (môi khép) nhìn Victor qua vành tách, không nói gì.

**DẪN CHUYỆN - LIAM (VO):** "Trong nhà này chỉ có một người từng bỏ đường vào tách trà của ông già."

**[LỰA CHỌN 5]**
* **5A ([Tra khảo nghi phạm số 2: Lady Claire 🔍] Kiểm tra vết sáp nến trên găng tay lụa của Claire)** → `S01_SUSPECT_CLAIRE`
* **5B ([Bước vào Vòng Đối Chất Chung 💎] Tập hợp các nghi phạm tại giữa thư phòng)** → `S01_TAUNT`

### S03 · Khóa Chặt Lời Khai Hữu Thệ Của Hung Thủ Trước Khi Thanh Tra Bước Vào · 33s

*🩸 HỒI III: Từ `S01_CLUE_HUB`, `S01_PRESSURE`*

> Liam mời Victor và Claire ký vào biên bản hữu thệ khẳng định 'Từ sáng tới tối chưa từng chạm vào đồng hồ quả lắc hay chốt cửa thư phòng' — biến chính lời thề thành cái bẫy cho bất kỳ dấu vết nào chúng để lại!

**S03_A** (12s) — Liam (môi khép) đặt tờ biên bản lời khai nhân chứng lên bàn cho Victor và Claire. Cắt Hard Cut cực cận: cả hai lập tức ký tên xác nhận chưa từng chạm tay vào đồng hồ hay chốt cửa.

**DẪN CHUYỆN - LIAM (VO):** "Chúng vừa ký lời thề bằng văn bản rằng chưa từng chạm vào đồng hồ hay chốt cửa. Giờ chỉ một sơ hở là đủ định tội chúng."

**S03_A2** (5s) — Liam cầm tờ lời khai vừa ráo mực lên đúng lúc Chánh thanh tra Morrison bước vào cửa.

**S03_C** (7s) — Chữ ký của Victor trên biên bản hữu thệ, ngay cạnh một dấu vân tay dính dầu mờ.

**S03_B** (9s) — Chánh thanh tra Morrison bước vào thư phòng, rũ nước mưa trên áo khoác. Cắt Hard Cut cận cảnh Morrison hỏi kết luận điều tra.

**INSPECTOR MORRISON (NGHIÊM NGHỊ):** "Thám tử Vance, báo cáo đi! Làm thế nào căn phòng này lại khóa chốt từ bên trong được?"

**[LỰA CHỌN 6]**
* **6A ([Bước chuyển kịch tính ⚡] [THỬ THÁCH KHÓA CỬA TRỰC TIẾP 🔐] Thanh Tra Morrison Giao Chìa Khóa & Cuộn Cước Cho Liam!)** → `S03_DOOR_SEAL_CHALLENGE`
* **6B ([Trình diễn Phá Mật Thất 💎] Dùng dây cước khóa cửa từ bên ngoài & chỉ ra vết cắt trên ngón tay Victor)** → `S02` *(cần cờ ALIBI_CRACKED: đi 1A)* · khi bị khóa: Bạn chưa kiểm tra đồng hồ và tiếng chuông 9:45

### S02 · [NÚT HỘI TỤ 2 💎] Dựng Lại Thủ Thuật Dây Cước Khóa Cửa & Vết Cứa Trên Ngón Tay Hung Thủ! · 40s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S01_PRESSURE`, `S03`, `S03_DOOR_SEAL_CHALLENGE`*

> Trước mắt Chánh thanh tra Morrison, Liam bước ra ngoài hành lang, luồn sợi dây cước vòng qua núm chốt đồng rồi xuyên qua lỗ khóa kéo nhẹ: thanh chốt trượt khóa 'CẠCH' từ bên trong, rồi giật mạnh làm dây đứt gọn! Khi Liam nắm tay Victor giơ lên, vết cứa dây cước đỏ hỏn trên ngón trỏ Victor khớp 100%!

**S02_A** (12s) — Liam (môi khép) vòng sợi dây cước qua núm chốt cửa rồi khép cánh cửa lại, đứng từ phía ngoài hành lang kéo hai đầu dây qua lỗ khóa. Cắt Hard Cut cực cận (Góc 2): thanh chốt đồng bên trong tự động trượt vào ổ khóa đóng sập lại.

**DẪN CHUYỆN - LIAM (VO):** "Vòng dây quanh chốt, kéo qua lỗ khóa, giật đứt gọn. Căn phòng khóa kín chỉ là ảo thuật."

**S02_A2** (7s) — Liam giật mạnh làm sợi dây đứt ngay tại rãnh sắc của lỗ khóa, để lại mẩu cước giống hệt tang vật 'EVIDENCE TAG #04'.

**S02_B** (11s) — Chánh thanh tra Morrison bước tới lật ngửa bàn tay phải của Victor lên dưới ánh đèn. Cắt Hard Cut cực cận vết cứa dây cước tươi mới trên ngón trỏ của Victor và cuộn dây cước lòi ra từ túi áo hắn.

**INSPECTOR MORRISON (QUÁT LỚN):** "Một vết cứa dây cước mới tinh ngay trên ngón trỏ của anh đấy Victor—cùng cuộn dây cước nằm ngay trong túi áo!"

**S02_C** (10s) — Victor và Claire hoảng loạn lùi lại, cố bấu víu vào bằng chứng ngoại phạm lúc 10 giờ tối. Cắt Hard Cut cận cảnh Victor gào lên đòi kiểm tra đoạn băng ghi âm.

**VICTOR (HOẢNG LOẠN):** "Dù thế đi nữa thì đúng mười giờ tôi vẫn ở dưới tầng! Đoạn ghi âm của tôi chứng minh lúc mười giờ tôi không hề ở đây!"

*[Tiếp tục ▶] Liam bước tới chiếc đồng hồ → `S02_CLOCK_FINGERPRINT_REVEAL`*

### S01_SUSPECT_CLAIRE · [TRA KHẢO LADY CLAIRE 🧤] Bụi Phấn Đánh Bida Lúc 9h45 Trên Găng Tay Lụa Đen! · 32s

*🧤 HỒI II.A4: Từ `S01_TEA_TOXIN_TEST`*

> Lady Claire khai lúc 10h00 cô đang ngồi đan khăn cùng Victor ở phòng khách, nhưng trên ngón tay găng lụa của cô lại dính bột lơ xanh đánh bida từ phòng giải trí cạnh tháp chuông — nơi họ thu âm sẵn tiếng chuông 9h45!

**S01_SUSPECT_CLAIRE_A** (12s) — Liam dùng kính lúp đồng soi vào đầu ngón tay đeo găng lụa của Lady Claire. Cắt Hard Cut cực cận: lớp bụi phấn lơ màu xanh lam chỉ có ở bàn bida cạnh tháp chuông.

**LIAM (ĐIỀM TĨNH):** "Bà khai lúc mười giờ đang ngồi ở phòng khách, thưa phu nhân Claire—vậy mà găng tay của bà lại dính đầy phấn lơ xanh từ phòng bida ngay cạnh tháp chuông!"

**S01_SUSPECT_CLAIRE_A2** (8s) — Claire giật mình rút tay lại.

**S01_SUSPECT_CLAIRE_B** (12s) — Lady Claire chậm rãi tháo chiếc găng lụa dính phấn, để lộ bàn tay đeo nhẫn đã tháo chỉ còn vệt trắng.

**LADY CLAIRE (KHẼ, NỨT GIỌNG):** "Arthur lấy nhà tôi, tên tôi, trường học của con trai tôi. Anh tưởng đêm nay tôi vui lắm sao?"

*[Hội tụ Đối chất Toàn diện 💎] Để Victor và Claire tự khóa chặt lời khai trước mặt mọi người → `S01_TAUNT`*

### S03_DOOR_SEAL_CHALLENGE · [THỬ THÁCH KHÓA CỬA TRỰC TIẾP 🔐] Thanh Tra Morrison Giao Chìa Khóa & Cuộn Cước Cho Liam! · 35s

*🔐 HỒI III.B: Từ `S03`*

> Victor cười nhạo bảo Liam không bao giờ có thể đứng ngoài hành lang mà kéo đóng thanh chốt đồng nặng nửa cân bên trong cửa. Thanh tra Morrison rút đồng hồ bấm giờ: 'Thám tử Vance, anh có đúng 60 giây để làm lại thủ thuật đó trước mắt tôi!'

**S03_DOOR_SEAL_CHALLENGE_A** (8s) — Chánh thanh tra Morrison đứng cạnh cánh cửa gỗ sồi, bấm đồng hồ đếm ngược 60 giây. Cắt Hard Cut cận cảnh Victor khoanh tay cười khinh bỉ. Cắt Hard Cut góc 3: Liam điềm tĩnh luồn sợi dây cước qua lỗ khóa đồng.

**INSPECTOR MORRISON (NGHIÊM NGHỊ):** "Hãy chứng minh cho tôi xem làm sao thanh chốt đồng nặng nửa cân đó tự khóa từ bên ngoài trong vòng sáu mươi giây đi, Thám tử Vance!"

**S03_DOOR_SEAL_CHALLENGE_B** (10s) — Victor gõ tay lên thanh chốt đồng nặng nửa cân gắn trên cửa gỗ sồi.

**VICTOR (CƯỜI LỚN):** "Nửa cân đồng đấy, thám tử. Trò ảo thuật của anh dừng ở đây thôi."

**S03_DOOR_SEAL_CHALLENGE_C** (7s) — Máy theo sau lưng Liam đi một mình dọc hành lang gỗ sồi tối, cuộn cước đung đưa trên ngón tay.

**S03_DOOR_SEAL_CHALLENGE_D** (10s) — Mắt Liam (môi khép) áp sát lỗ khóa, ánh đèn phòng trong hắt thành một chấm sáng.

**DẪN CHUYỆN - LIAM (VO):** "Sáu mươi giây. Nếu tôi thất bại, một người vô tội sẽ phải lên giá treo cổ."

**[LỰA CHỌN 7]**
* **7A ([Trình diễn Phá Mật Thất 💎] Dùng dây cước khóa cửa từ bên ngoài & chỉ ra vết cắt trên ngón tay Victor)** → `S02` *(cần cờ ALIBI_CRACKED: đi 1A)* · khi bị khóa: Bạn chưa kiểm tra đồng hồ và tiếng chuông 9:45
* **7B ([Lật tẩy lọ thuốc ngụy tạo 🔥] Chỉ ra lọ thuốc trong túi áo còn nguyên niêm phong sáp chưa hề mở)** → `END_REDEEM` *(cần cờ ALIBI_CRACKED: đi 1A)* · khi bị khóa: Bạn chưa kiểm tra đồng hồ và tiếng chuông 9:45
* **7C ([Do dự chưa đưa chứng cứ ⛓️] Để Victor giành quyền dẫn dắt cuộc điều tra của cảnh sát)** → `END_KARMA` *(khi CHƯA có cờ ALIBI_CRACKED (1A))*

### S02_CLOCK_FINGERPRINT_REVEAL · [DẤU VÂN TAY DẦU CÂU CÁ 🕰️] Rắc Bột Huỳnh Quang Lên Kim Phút Đồng Hồ Quả Lắc! · 32s

*🕰️ HỒI IV.B: Từ `S02`*

> Sau khi phá giải thủ thuật dây cước khóa cửa, Liam bước tới chiếc đồng hồ quả lắc, rắc bột từ tính lên kim phút: dấu vân tay cái dính dầu bôi trơn máy câu cá của Victor hiện lên rõ mồn một ngay trên đầu kim đồng hồ!

**S02_CLOCK_FINGERPRINT_REVEAL_A** (12s) — Liam (môi khép) dùng chổi chuyên dụng phủ bột vân tay lên kim phút chiếc đồng hồ quả lắc. Cắt Hard Cut cực cận: đường vân xoáy ngón cái của Victor hiện lên sắc nét trên lớp dầu câu cá.

**DẪN CHUYỆN - LIAM (VO):** "Anh vừa ký lời thề chưa từng chạm vào chiếc đồng hồ này—vậy mà dấu vân tay dính dầu câu cá của anh lại in rõ ngay trên kim phút!"

**S02_CLOCK_FINGERPRINT_REVEAL_A2** (8s) — Victor lùi sát vào kệ sách, mồ hôi túa ra như tắm.

**S02_CLOCK_FINGERPRINT_REVEAL_B** (12s) — Lady Claire (SCREEN-RIGHT) nhích dần khỏi Victor (SCREEN-LEFT), mắt không rời đồng hồ.

**LADY CLAIRE (THÌ THẦM VỚI VICTOR):** "Anh đã thề không ai mở mặt đồng hồ đó. Anh đã thề với tôi."

**[LỰA CHỌN 8]**
* **8A ([Phát tiếng chuông nhà thờ 9h45 & Vạch mặt đồng hồ lệch giờ 💎] Đập tan bằng chứng ngoại phạm cuối cùng (`alibi_cracked=true`))** → `S04_BROADCAST` *(cần cờ FISHING_LINE_MATCHED: đi 2A)* · khi bị khóa: Bạn chưa đối chiếu sợi dây câu với Victor
* **8B ([Khép án tại chỗ bằng tang vật dây cước ⚡] Giao Victor cho cảnh sát mà chưa bóc trần đồng phạm Claire)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Tiếng Chuông Nhà Thờ 9h45 Vang Lên & Cả Hai Kẻ Đồng Phạm Sụp Đổ! · 34s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_CLOCK_FINGERPRINT_REVEAL`*

> Liam bật loa khuếch đại đoạn ghi âm ngoại phạm của Victor và Claire: 3 tiếng chuông nhà thờ lúc 9h45 ngân vang rõ mồn một, khớp hoàn toàn với dấu vân tay dầu câu cá của Victor trên kim phút chiếc đồng hồ bị vặn nhanh 15 phút!

**S04_BROADCAST_A** (12s) — Thiết bị âm thanh phát rõ 3 tiếng chuông nhà thờ điểm 21:45 nằm ẩn trong tệp ghi âm của Victor và Claire. Cắt Hard Cut cực cận bột vân tay hiện rõ dấu tay Victor trên kim phút chiếc đồng hồ quả lắc.

**DẪN CHUYỆN - LIAM (VO):** "Ba tiếng chuông điểm chín giờ bốn mươi lăm, cộng thêm dấu vân tay của anh trên kim đồng hồ—hai người đã gây án lúc chín giờ bốn lăm rồi vặn đồng hồ lên mười giờ!"

**S04_BROADCAST_A2** (7s) — Victor và Lady Claire khuỵu xuống thảm khi toàn bộ màn kịch ngoại phạm sụp đổ.

**S04_BROADCAST_B** (9s) — Chánh thanh tra Morrison rút còng số tám tiến thẳng tới khóa tay cả Victor lẫn Lady Claire. Cắt Hard Cut cận cảnh Morrison tuyên bố bắt giữ cả hai vì tội mưu sát và ngụy tạo chứng cứ.

**INSPECTOR MORRISON (UY NGHIÊM):** "Suy luận xuất sắc lắm Thám tử Vance! Cảnh sát đâu, còng tay cả Victor và Lady Claire giải đi ngay lập tức!"

**S04_BROADCAST_C** (6s) — Toàn cảnh đại sảnh: bức chân dung gia tộc Ravenwood treo ngay phía trên hai kẻ đang bị còng tay giữa ánh đèn bão.

**[LỰA CHỌN 9]**
* **9A ([KẾT CỤC 1 — THÁM TỬ HUYỀN THOẠI ĐĂNG QUANG 👑] Lord Arthur tỉnh lại trao thưởng lớn & tước sạch quyền thừa kế của kẻ ác)** → `END_TRUE_SUPREME`
* **9B ([Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🎖️ KẾT CỤC 5 (SCOTLAND YARD CHIEF CONSULTANT): Bổ Nhiệm Cố Vấn Tối Cao Sở Cảnh Sát Luân Đôn)** → `END_TRUE_SCOTLAND_YARD`
* **9C ([Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm ⚡ KẾT CỤC 6 (PLEA DEAL TURNAROUND): Lady Claire Xin Làm Nhân Chứng Cáo Buộc Victor Để Giảm Án)** → `END_ACCOMPLICE_TURN`

---

### HỆ THỐNG KẾT CỤC

#### END_REDEEM · REDEMPTION ENDING – Lật Tẩy Lọ Thuốc Ngụy Tạo Còn Nguyên Niêm Phong Sáp (-> Nối Tiếp S02) *(Redemption)*

Liam giơ lọ thuốc mà Claire cáo buộc là hung khí lên dưới ánh đèn: lớp sáp niêm phong trên nắp lọ vẫn còn nguyên vẹn chưa từng bị cạy mở, chứng minh kẻ thủ ác đã nhét nhầm một lọ thuốc mới vào túi áo để vu khống!

**END_REDEEM_A** (11s) — Liam giơ cao lọ thuốc màu hổ phách trước mặt Chánh thanh tra Morrison và Lady Claire. Cắt Hard Cut cực cận: lớp sáp đỏ niêm phong quanh cổ lọ vẫn nguyên vẹn 100%.

**LIAM (SẮC BÉN):** "Hãy nhìn kỹ nắp lọ đi ngài Thanh tra—lớp sáp niêm phong trên lọ thuốc vu khống này thậm chí còn chưa hề mở!"

**END_REDEEM_B** (10s) — Liam (môi khép) cầm sợi dây cước tiến về phía cánh cửa gỗ sồi. Cắt Hard Cut ánh mắt mời nối tiếp sang màn biểu diễn phá mật thất.

**DẪN CHUYỆN - LIAM (VO):** "Tang vật ngụy tạo của chúng đã lộ tẩy—giờ hãy xem cách Victor khóa căn phòng này từ bên ngoài!"

*Sau kết cục: [⚡ Nối tiếp Màn Dựng Lại Hiện Trường Dây Cước] Chuyển sang S02 → `S02` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Người Vô Tội Bị Bắt Oan Vì Bỏ Sót Manh Mối & Thức Tỉnh Suy Luận (-> Tua Về S01_INSPECT) *(Karma)*

Vì chưa kịp kiểm tra kim đồng hồ quả lắc và tiếng chuông nhà thờ, bằng chứng ngoại phạm lúc 10 giờ của Victor được cảnh sát chấp nhận và người vô tội bị giải đi. Liam bừng tỉnh tua ngược lại 10 phút trước để khám nghiệm đồng hồ ngay!

**END_KARMA_A** (8s) — Victor cười thầm phía sau lưng cảnh sát khi thoát tội nhờ bằng chứng ngoại phạm lúc 10 giờ. Cắt Hard Cut cận cảnh Liam chợt nhìn thấy vết dầu bóng loáng trên kim đồng hồ quả lắc.

**VICTOR (CƯỜI KHẨY):** "Khép hồ sơ rồi nhé ngài Thám tử! Chẳng ai phá nổi mật thất khóa trong và ngoại phạm lúc mười giờ đâu!"

**END_KARMA_B** (10s) — Kim đồng hồ bỏ túi trên tay Liam quay ngược lại 10 phút trước. Cắt Hard Cut đôi mắt sáng rực của Liam quyết tâm kiểm tra chiếc đồng hồ quả lắc.

**DẪN CHUYỆN - LIAM (VO):** "Chính chiếc đồng hồ là lời nói dối! Quay lại mười phút trước—kiểm tra kim đồng hồ và tiếng chuông chín giờ bốn lăm ngay!"

*Sau kết cục: [⏪ Thức tỉnh 10 phút trước — Khám nghiệm Đồng hồ & Sóng âm Chuông nhà thờ] Quay về S01_INSPECT → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Bắt Được Victor Nhưng Đồng Phạm Claire Thoát Tội Nhờ Băng Ghi Âm (-> Tua Lại) *(Bittersweet)*

Victor bị bắt vì vết cắt dây cước, nhưng vì chưa phát đoạn phân tích tiếng chuông nhà thờ 9h45, Lady Claire vẫn thoát tội làm chứng giả. Hãy tua lại để bắt trọn ổ cả hai!

**END_BITTERSWEET_A** (11s) — Lady Claire vội vã phủi tay đổ hết mọi chuyện cho một mình Victor để bước ra khỏi phòng. Cắt Hard Cut cận cảnh Liam nhìn chiếc máy phân tích sóng âm trên tay.

**LADY CLAIRE (GIẢ NGÂY THƠ):** "Tôi hoàn toàn không biết Victor đã lừa tôi chuyện cái đồng hồ! Tôi chỉ là nhân chứng vô tội thôi!"

**END_BITTERSWEET_B** (10s) — Liam (môi khép) đặt ngón tay lên nút phát sóng âm tiếng chuông nhà thờ 9h45. Cắt Hard Cut ánh mắt sắc lạnh mời người chơi bấm nút Tua lại.

**DẪN CHUYỆN - LIAM (VO):** "Chính ả đã cùng hắn thu âm bằng chứng giả lúc chín giờ bốn lăm. Hãy tua lại và bật tiếng chuông nhà thờ lên!"

*Sau kết cục: [⏪ Tua lại bật Sóng âm Chuông nhà thờ 9h45] Chuyển sang S04_BROADCAST để bắt luôn Claire → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Phá Án Hoàn Hảo & Bản Di Chúc Mới Tại Dinh Thự Ravenwood *(True)*

Nhờ phát hiện kịp thời loại độc dược, Lord Arthur được cứu tỉnh và tuyên bố xóa tên Victor khỏi di chúc, đồng thờimời Thám tử Liam Vance làm Cố vấn An ninh Tối cao với khoản thù lao triệu đô.

**END_TRUE_SUPREME_A** (11s) — Chánh thanh tra Morrison bắt tay chúc mừng Thám tử Liam Vance giữa thư phòng. Cắt Hard Cut cận cảnh Victor và Claire bị giải đi qua hành lang dinh thự.

**INSPECTOR MORRISON (KÍNH TRỌNG):** "Sở Cảnh sát Scotland Yard nợ anh một lời cảm tạ đấy Liam. Không mật thất nào qua mắt được anh!"

**END_TRUE_SUPREME_B** (10s) — Liam (môi khép) bấm nắp chiếc đồng hồ bỏ túi bằng đồng vang lên tiếng 'TÁCH' thanh thúy. Cắt Hard Cut ánh mắt sắc sảo khép lại vụ án mật thất hoàn hảo.

**DẪN CHUYỆN - LIAM (VO):** "Trên đời này không có vụ án nào là hoàn hảo—chỉ có những manh mối đang chờ được đọc vị mà thôi!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Khám phá lại vụ án từ Hồi I → `S01`*

#### END_TRUE_SCOTLAND_YARD · SPECIAL ENDING – Bổ Nhiệm Cố Vấn Tối Cao Sở Cảnh Sát Luân Đôn *(Kết phụ)*

Chánh thanh tra Morrison chính thức trao huy hiệu Cố vấn Đặc biệt Scotland Yard cho Thám tử Liam Vance ngay tại cầu cảng đảo Ravenwood khi bình minh ló rạng sau cơn bão.

**END_TRUE_SCOTLAND_YARD_Z** (9s) — Morrison chìa huy hiệu bạc ra trên thềm đá hiên dinh thự giữa gió biển lúc bình minh.

**INSPECTOR MORRISON (CỘC CẰN, ĐƯA HUY HIỆU):** "London cần đôi mắt như của anh, Vance. Đừng bắt một ông già phải hỏi lần hai."

**END_TRUE_SCOTLAND_YARD_A** (10s) — Thanh tra Morrison trao tấm huy chương vàng Cố vấn Tối cao cho Liam. Cắt Hard Cut góc thấp tôn vinh Liam khoác áo măng-tô giữa ánh bình minh.

**INSPECTOR MORRISON (TỰ HÀO):** "Có anh làm Cố vấn Trưởng đấy Liam, sẽ không một tên tội phạm nào ở Luân Đôn còn có thể kê cao gối ngủ yên!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_ACCOMPLICE_TURN · SPECIAL ENDING – Lady Claire Xin Làm Nhân Chứng Cáo Buộc Victor Để Giảm Án *(Kết phụ)*

Hoảng sợ trước mức án tù chung thân, Lady Claire lập tức giao nộp toàn bộ tin nhắn bàn bạc kế hoạch đầu độc của Victor cho Liam để xin hưởng khoan hồng.

**END_ACCOMPLICE_TURN_Z** (9s) — Lady Claire đẩy điện thoại qua bàn thẩm vấn, tay không còn run.

**LADY CLAIRE (ĐỀU ĐỀU, KIỆT SỨC):** "Mọi tin nhắn hắn gửi tôi đều ở trong đó. Tôi muốn ghi vào biên bản."

**END_ACCOMPLICE_TURN_A** (10s) — Lady Claire vội vã đưa chiếc điện thoại chứa toàn bộ tin nhắn chủ mưu của Victor cho Liam. Cắt Hard Cut cận cảnh Liam khóa hồ sơ chứng cứ hoàn hảo.

**LADY CLAIRE (VAN XIN):** "Đây là toàn bộ tin nhắn Victor lên kế hoạch bỏ thuốc đấy ngài Thám tử—tôi xin đứng ra làm chứng chống lại hắn trước tòa!"

*Sau kết cục: [Xem tiếp Kết Cục Vinh Danh 👑] Chuyển sang END_TRUE_SUPREME → `END_TRUE_SUPREME` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

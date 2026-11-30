# KỊCH BẢN PHÂN NHÁNH — ĐÊM CHUNG KẾT: GIỌNG HÁT SAU TẤM MÀN NHUNG

> Bản kịch bản game `GM10` (`kich-ban-game/10_dem_chung_ket_ca_si_hat_the_truc_tiep`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE VOICE BEHIND THE VELVET*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Showbiz âm nhạc, lật mặt hát nhép trên sóng trực tiếp, hát chay nốt cao nhất · Á Đông Hào Môn · Đêm chung kết âm nhạc phát sóng trực tiếp

**Cơ chế:** kịch bản game GM10 · 13 cảnh, 6 kết cục, 13 lựa chọn · 2 cờ: `mixer_muted`, `stems_loaded` · 1 lượt chơi 81–443s (trung vị 324s)

**Cấu trúc:** Tắt bản thu sẵn đúng nốt cao nhất để ngôi sao hát nhép vỡ giọng trên sóng trực tiếp, nhưng cô ta cũng chỉ là con rối: bạn sẽ bật băng ghi âm đến đâu?

> Đêm chung kết giải Kim Khúc phát sóng trực tiếp cho 50 triệu người. Sở Dao, nhạc sĩ kiêm ca sĩ thật của bài 'Phượng Hoàng Niết Bàn', bị Lục Minh ép đứng sau tấm màn nhung hát thế cho ngôi sao nhép môi Sở Tâm. Ba phút trước nốt cao, hắn kẹp tờ viện phí chạy thận của mẹ cô vào hợp đồng: hát, hoặc mẹ cô ngừng được chữa, và 'ở đây không có gì được ghi âm'. Hắn nói sai: kênh 64 của bàn mixer vẫn ghi từng mệnh lệnh. Giọng ghi âm của chính hắn sẽ vang lên trong bộ đàm của vệ sĩ canh cửa cánh gà, rồi trong mọi chiếc loa, trong khi môi hắn khép chặt.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `mixer_muted` | Cần khóa mật mã bàn mixer và hẹn giờ tắt bản thu sẵn trước |
| `stems_loaded` | Cần lấy bản nhạc gốc và đoạn ghi kênh 64 ở bàn mixer trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Ba phút trước nốt cao"]
    S01 --> C1{"LỰA CHỌN 1: Ba phút trước nốt cao"}
    C1 -->|"1A · Khóa mật mã bàn mixer, hẹn giờ tắt bản thu sẵn khi vào điệp khúc (đặt cờ MIXER_MUTED)"| S01_INSPECT
    C1 -->|"1B · Im lặng: đẩy hợp đồng ngược lại cho Lục Minh và nhìn ra sân khấu"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Mật mã và mười hai đê-xi-ben"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Mật mã và mười hai đê-xi-ben"}
    C2 -->|"2A · Chờ nhịp điệp khúc: nhìn Sở Tâm bước lên bục nâng"| S01_TAUNT
    C2 -->|"2B · Ở lại bàn mixer khi Lục Minh cầm hợp đồng tiến tới"| S01_PRESSURE
    S01_TAUNT["S01_TAUNT · Cửa đã khóa, bảo vệ ngoài hành lang"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Cửa đã khóa, bảo vệ ngoài hành…"}
    C3 -->|"3A · Để Lục Minh nghiêng người tới với bìa hợp đồng"| S01_PRESSURE
    C3 -->|"3B · Gạt cần bản thu sẵn về 0 ngay nhịp điệp khúc (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| S03
    C3 -->|"3C · Khóa mật mã bàn mixer ngay trước điệp khúc (đặt cờ MIXER_MUTED · khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))"| S01_LOCKIN
    C3 -->|"3D · Cúi đầu: hát vào mic trong buồng như Lục Minh ra lệnh (khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))"| END_KARMA
    S01_PRESSURE["S01_PRESSURE · Cùng một sợi dây"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Cùng một sợi dây"}
    C4 -->|"4A · Gạt cần bản thu sẵn về 0 và bật mic thật trên sân khấu (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| S03
    C4 -->|"4B · Bước thẳng ra sân khấu với mixer đã khóa (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| S02
    C4 -->|"4C · Khóa mật mã bàn mixer trước khi làm gì khác (đặt cờ MIXER_MUTED · khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))"| S01_LOCKIN
    C4 -->|"4D · Cúi đầu: hát vào mic trong buồng như Lục Minh ra lệnh (khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))"| END_KARMA
    S03["S03 · Giọng thật của Sở Tâm"]
    S03 --> C5{"LỰA CHỌN 5: Giọng thật của Sở Tâm"}
    C5 -->|"5A · Giật chốt tấm màn nhung: phơi bày buồng hát thế"| S03_CURTAIN_DROP
    C5 -->|"5B · Cầm Micro Vàng bước qua khe màn ra sân khấu (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| S02
    S01_LOCKIN["S01_LOCKIN · Mười giây để khóa mật mã"]
    S01_LOCKIN --> C6{"LỰA CHỌN 6: Mười giây để khóa mật mã"}
    C6 -->|"6A · Gạt cần bản thu sẵn về 0 ngay điệp khúc"| S03
    C6 -->|"6B · Bước thẳng ra sân khấu với mixer đã khóa (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| S02
    S02["S02 · Nốt cao hơn cả bản thu sẵn"]
    S02 --> C7{"LỰA CHỌN 7: Nốt cao hơn cả bản thu sẵn"}
    C7 -->|"7A · Đưa Micro Vàng cho Sở Tâm: hát một câu của chính cô ấy"| S02_DUET_CHALLENGE
    C7 -->|"7B · Cúi chào, nhận tràng pháo tay rồi rời đi mà không nói gì về Lục Minh"| END_BITTERSWEET
    S03_CURTAIN_DROP["S03_CURTAIN_DROP · Hai trăm ký nhung đỏ"]
    S03_CURTAIN_DROP --> C8{"LỰA CHỌN 8: Hai trăm ký nhung đỏ"}
    C8 -->|"8A · Cầm Micro Vàng bước ra sân khấu hát chay nốt cao nhất (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| S02
    C8 -->|"8B · Trả hợp đồng chưa ký cho Lục Minh, giữ tờ viện phí của mẹ (cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)"| END_REDEEM
    S02_DUET_CHALLENGE["S02_DUET_CHALLENGE · Một câu hát của chính cô ấy"]
    S02_DUET_CHALLENGE --> C9{"LỰA CHỌN 9: Một câu hát của chính cô ấy"}
    C9 -->|"9A · Nắm tay Sở Tâm, lặng lẽ dẫn cô ấy rời sân khấu"| END_BITTERSWEET
    C9 -->|"9B · Xin Tần hai phút: về bàn mixer lấy bản nhạc gốc và kênh 64 (đặt cờ STEMS_LOADED · khi CHƯA có cờ STEMS_LOADED (9B))"| S01_CLUE_HUB
    S01_CLUE_HUB["S01_CLUE_HUB · Kênh sáu mươi tư vẫn đang ghi"]
    S01_CLUE_HUB --> C10{"LỰA CHỌN 10: Kênh sáu mươi tư vẫn đang ghi"}
    C10 -->|"10A · Đưa kênh 64 tới bộ đàm của vệ sĩ canh cửa cánh gà (cần cờ STEMS_LOADED: đi 9B)"| S04_BROADCAST
    C10 -->|"10B · Mất can đảm: cất bản nhạc vào túi, im lặng quay ra sân khấu"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · Giọng Lục Minh trong mọi bộ đàm và mọi chiếc loa"]
    S04_BROADCAST --> C11{"LỰA CHỌN 11: Giọng Lục Minh trong mọi bộ đàm…"}
    C11 -->|"11A · Bước ra giữa sân khấu: Lục Minh đang lao tới hộp cầu dao"| S06_BOSS_SHOWDOWN
    C11 -->|"11B · Trượt tiếp sang kênh 3: cuộn băng ghi cả lời van xin của Sở Tâm"| S05_CHANNEL_3
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Ba nốt nhạc trong bóng tối"]
    S06_BOSS_SHOWDOWN --> C12{"LỰA CHỌN 12: Ba nốt nhạc trong bóng tối"}
    C12 -->|"12A · Đứng dậy nhận Cúp Kim Khúc ngay tối nay: một năm viện phí cho mẹ"| END_TRUE_SUPREME
    C12 -->|"12B · Bỏ cúp lại cho người xếp thứ hai, vào cánh gà tới Sở Tâm"| END_TRUE_WING
    S05_CHANNEL_3["S05_CHANNEL_3 · Kênh ba: người cũng đã van xin"]
    S05_CHANNEL_3 --> C13{"LỰA CHỌN 13: Kênh ba: người cũng đã van xin"}
    C13 -->|"13A · Ấn nút: dừng cuộn băng trước khi phần còn lại lên sóng"| S06_BOSS_SHOWDOWN
    C13 -->|"13B · Để cuộn băng chạy hết: toàn bộ sự thật lên sóng"| END_TRUE_FULL_TAPE
    END_KARMA(["BAD ENDING (KARMA) · Cúp Kim Khúc trong tay người nhép"])
    END_BITTERSWEET(["BITTERSWEET ENDING · 'Viêm họng và lỗi tai nghe'"])
    END_REDEEM(["REDEMPTION ENDING · Tờ viện phí cô tự giữ"])
    END_TRUE_SUPREME(["TRUE ENDING · Cúp Kim Khúc và tờ thông báo cắt viện phí"])
    END_TRUE_WING(["TRUE ENDING · Chiếc mic thứ hai"])
    END_TRUE_FULL_TAPE(["TRUE ENDING · Cả cuộn băng lên sóng"])
```

### Tuyến nhân vật
* **Chu Yao:** Nữ ca sĩ - nhạc sĩ thiên tài bị ép hát thế / Nữ chính
* **Lu Ming:** Giám đốc công ty giải trí, kẻ cướp bản nhạc và ép hát thế
* **Chu Xin:** Ngôi sao lưu lượng chỉ biết nhép môi, cũng bị Lục Minh trói bằng hợp đồng
* **Maestro Tan:** Nhạc trưởng giao hưởng quốc gia, chủ tịch hội đồng giám khảo

**Chủ đề:** Giọng thật không thể bị giấu sau tấm màn; nhưng cái giá của việc phơi bày sự thật thuộc về cả người bị ép lẫn kẻ ép

---

### S01 · Ba phút trước nốt cao · 34s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Sau tấm màn nhung, Lục Minh đẩy hợp đồng hát thế kèm tờ thông báo viện phí chạy thận về phía Sở Dao và nói chắc nịch: ở đây không có gì được ghi âm. Còn ba phút đến nốt cao, đồng hồ trên tường đang đếm. Ngoài sân khấu, Sở Tâm nhép môi theo giọng thu sẵn của Sở Dao; màn hình hậu trường ghi 'Written & Performed by Chu Xin'. Nhạc trưởng Tần, ở bàn giám khảo, xướng tên bài hát và kể về cô gái từng đàn cho ông nghe đoạn mở đầu còn dang dở mà ông chưa hỏi tên. Cửa cánh gà đã khóa, hai vệ sĩ đứng sau lớp kính mờ.

**S01_A** (8s) — Lục Minh trượt bìa hợp đồng có kẹp tờ thông báo viện phí qua mặt bàn mixer về phía bàn tay đang cầm Micro Vàng của Sở Dao, ngón cái cô đặt trên nút bấm bên hông micro. Cận tờ thông báo 'DIALYSIS ACCOUNT: PAID THROUGH DECEMBER' kẹp trên hợp đồng 'GHOST SINGER NDA & ROYALTY WAIVER', góc bìa in dòng nhỏ 'SINGER NO. 1'.

**LỤC MINH:** "Hát đi, không thì mẹ cô ngừng chạy thận. Ở đây không có gì được ghi âm."

**S01_B** (8s) — Cận Sở Dao thì thầm trong bóng tối sau tấm màn nhung, Micro Vàng trong tay; đồng hồ đếm ngược trên tường cạnh cô chỉ 03:00; phía xa sau lưng chỉ còn một vệt đèn sân khấu nhòe. Cận màn hình hậu trường ghi 'WRITTEN & PERFORMED BY CHU XIN', tên tác giả thật đã bị thay; bên dưới là thanh trượt đầu tiên nhãn 'BACKING TRACK' (bản thu sẵn).

**SỞ DAO:** "Năm mươi triệu người sẽ nghe giọng tôi phát ra từ môi cô ấy. Không ai biết."

**S01_C** (10s) — Nhạc trưởng Tần ngồi ở bàn giám khảo, một tay gõ ba nhịp chậm lên tấm thẻ giới thiệu rồi dừng lại, ánh mắt thoáng xa xăm; cạnh ông trên mép bàn là một chiếc cúp nốt nhạc vàng đặt trên đế.

**NHẠC TRƯỞNG TẦN:** "Từng có cô gái đàn cho tôi nghe đoạn mở đầu này, còn dang dở. Tôi chưa hỏi tên cô ấy. Và bây giờ, 'Phượng Hoàng Niết Bàn', do Sở Tâm sáng tác!"

**S01_D** (8s) — Máy trượt chậm về khe hở của tấm màn nhung: biển hai mươi nghìn que sáng bên kia, Sở Tâm bé xíu tạo dáng dưới đèn, miệng mở không tiếng; Sở Dao đứng trong bóng tối với Micro Vàng. Cận thanh chặn cửa cánh gà đã khóa chặt; sau lớp kính mờ là bóng hai vệ sĩ áo đen, bộ đàm kẹp trước ngực. Cận chiếc điện thoại dựng cạnh một thanh trượt trên bàn mixer: khung hình trực tiếp từ phòng chạy thận, một bàn tay già đặt trên tay vịn ghế, một ngón tay gõ khẽ một nhịp.

**[LỰA CHỌN 1]**
* **1A (Khóa mật mã bàn mixer, hẹn giờ tắt bản thu sẵn khi vào điệp khúc)** → `S01_INSPECT` *(đặt cờ MIXER_MUTED)*
* **1B (Im lặng: đẩy hợp đồng ngược lại cho Lục Minh và nhìn ra sân khấu)** → `S01_TAUNT`

### S01_INSPECT · Mật mã và mười hai đê-xi-ben · 29s

*Khóa bàn mixer: Từ `S01`*

> Vốn là kỹ sư phối khí kiêm tác giả bài hát, Sở Dao lướt tay trên bàn mixer 64 kênh: cô khóa mật mã bằng sinh nhật của mẹ, đẩy mic của Sở Tâm ngoài sân khấu lên +12dB và hẹn giờ tắt bản thu sẵn khi điệp khúc vào. Chưa có gì bị tắt: bản thu sẵn vẫn chạy cho tới lúc đó. Lục Minh đứng ngay sau lưng mà không liếc xuống mặt bàn; trên dải kênh 64 một đèn ghi âm đỏ vẫn sáng đều.

**S01_INSPECT_A** (9s) — Các ngón tay của Sở Dao gõ mật mã trên bàn mixer 64 kênh khi Lục Minh vừa quay lưng nhìn ra sân khấu. Cận các thanh trượt tự chạy tới dòng hổ phách 'MUTE ON CHORUS / STAGE MIC ARMED'; kênh mic thật đẩy lên vùng đỏ, đèn đỏ 'PASSCODE LOCKED' sáng; thanh trượt bản thu sẵn vẫn còn nguyên, chưa có gì bị tắt.

**SỞ DAO (VO):** "Mật mã là sinh nhật của mẹ tôi. Anh ta chưa bao giờ biết là ngày nào."

**S01_INSPECT_B** (8s) — Qua vai Sở Dao nhòe: Lục Minh nhìn đồng hồ đeo tay, không một lần liếc xuống mặt bàn mixer.

**LỤC MINH:** "Đừng nghịch nữa, khởi động giọng đi. Việc của cô là thở khi tôi bảo thở."

**S01_INSPECT_C** (7s) — Sở Dao vuốt lại vạt đầm dạ hội xanh ánh sao, siết Micro Vàng trong tay, mắt liếc đồng hồ đếm ngược trên tường. Cận bóng Sở Dao mờ trên màn hình mixer, đèn đỏ khóa mật mã sáng ngay trên gương mặt phản chiếu.

**S01_INSPECT_D** (5s) — Cận dải kênh 'CH 64 TALKBACK REC' với đèn ghi âm đỏ sáng đều; một sợi cáp tai nghe đen đung đưa lướt qua.

**[LỰA CHỌN 2]**
* **2A (Chờ nhịp điệp khúc: nhìn Sở Tâm bước lên bục nâng)** → `S01_TAUNT`
* **2B (Ở lại bàn mixer khi Lục Minh cầm hợp đồng tiến tới)** → `S01_PRESSURE`

### S01_TAUNT · Cửa đã khóa, bảo vệ ngoài hành lang · 27s

*Điệp khúc đếm ngược: Từ `S01`, `S01_INSPECT`*

> Trên bục nâng, Sở Tâm quay mặt về phía cánh gà, mỉm cười khinh miệt qua tai nghe. Lục Minh nhắc rằng cửa cánh gà đã khóa, bảo vệ của hắn đứng ngoài hành lang, rồi ra lệnh hát khi điệp khúc vang lên. Sở Dao không nói một lời: cô đẩy bìa hợp đồng ngược lại cho hắn, nhắm mắt và nhớ lại người con gái từng mang cháo cho mình lúc sốt.

**S01_TAUNT_A** (8s) — Sở Tâm trên bục nâng giữa sân khấu, cầm mic đính đá, liếc về phía tấm màn nhung rồi nói qua tai nghe, môi hầu như không cử động.

**SỞ TÂM:** "Hát nốt cao thật sạch cho tôi nhé, cô bóng tối. Cúp Kim Khúc tối nay là của tôi."

**S01_TAUNT_B** (10s) — Lục Minh nhìn xuống Sở Dao, nhấn nút bộ đàm bên hông, tay kia chỉ về phía cánh cửa đã khóa cuối hành lang.

**LỤC MINH:** "Cửa cánh gà đã khóa, bảo vệ của tôi đứng ngoài. Không ai bước ra khỏi đây. Còn một phút đến điệp khúc. Hát đi."

**S01_TAUNT_C** (9s) — Sở Dao không nói gì, đẩy bìa hợp đồng trượt ngược qua mặt bàn mixer về phía Lục Minh. Sở Dao (môi khép) nhắm mắt khi điệp khúc bắt đầu, một tay đặt lên một thanh trượt trên bàn mixer.

**SỞ DAO (VO):** "Hồi tôi sốt, cô ấy từng mang cháo cho tôi. Chúng tôi đã từng như chị em."

**[LỰA CHỌN 3]**
* **3A (Để Lục Minh nghiêng người tới với bìa hợp đồng)** → `S01_PRESSURE`
* **3B (Gạt cần bản thu sẵn về 0 ngay nhịp điệp khúc)** → `S03` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer trước, nếu không Lục Minh sẽ gạt lại
* **3C (Khóa mật mã bàn mixer ngay trước điệp khúc)** → `S01_LOCKIN` *(đặt cờ MIXER_MUTED · khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))*
* **3D (Cúi đầu: hát vào mic trong buồng như Lục Minh ra lệnh)** → `END_KARMA` *(khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))*

### S01_PRESSURE · Cùng một sợi dây · 39s

*Hợp đồng viện phí: Từ `S01_INSPECT`, `S01_TAUNT`*

> Lục Minh chìa điện thoại cho Sở Dao xem một bàn tay già đặt trên tay vịn ghế chạy thận, ngón tay gõ khẽ một nhịp: y tá báo máy chạy cho tới khi hắn bảo ngừng. Trong tai nghe riêng, Sở Dao nghe Sở Tâm van xin hắn dừng lại vì hợp đồng của cô ấy cũng sắp hết hạn bằng một lời hứa suông, và đèn kênh 3 nhấp nháy theo từng tiếng thì thầm. Sở Dao đáp lại ngay một câu. Tay cô dừng lơ lửng trên thanh trượt bản thu sẵn.

**S01_PRESSURE_A** (9s) — Lục Minh giơ điện thoại về phía Sở Dao trong bóng tối cánh gà, giọng thong thả như đọc một thực đơn, tay kia gõ bìa hợp đồng vào vai cô. Cận màn hình điện thoại: một bàn tay già nhăn nheo đặt trên tay vịn ghế chạy thận, một ngón tay gõ khẽ một nhịp quen thuộc.

**LỤC MINH:** "Y tá báo máy chạy thận cứ chạy đến khi tôi bảo ngừng. Hát đi."

**S01_PRESSURE_B** (7s) — Sở Dao nhìn thẳng vào màn hình điện thoại Lục Minh đang giơ lên, nói thấp và đều, tay kia siết Micro Vàng. Lục Minh vẫn giơ điện thoại, môi khép lại thành một nụ cười nhạt lạnh, không đáp.

**SỞ DAO:** "Đừng nhắc tên mẹ tôi bằng cái tay đó."

**S01_PRESSURE_C** (6s) — Sở Dao ép tai nghe sâu hơn: một giọng khác lẫn vào kênh riêng của Lục Minh. Cận dải kênh 'CH 3 COMMS REC' nhấp đèn đỏ theo từng tiếng thì thầm.

**S01_PRESSURE_D** (8s) — Sở Tâm mỉm cười trước ống kính truyền hình trên sân khấu trong khi môi hầu như không cử động, giọng khẽ qua tai nghe.

**SỞ TÂM:** "Lục Minh, em xin anh. Lần cuối thôi. Anh hứa hợp đồng của em hết sau tối nay mà."

**S01_PRESSURE_E** (9s) — Sở Dao (môi khép) đưa tay lơ lửng trên thanh trượt bản thu sẵn, ngón tay chưa ấn xuống.

**SỞ DAO (VO):** "Nửa năm tôi hận cô ấy. Hóa ra cô ấy chỉ là con rối khác trên cùng một sợi dây."

**[LỰA CHỌN 4]**
* **4A (Gạt cần bản thu sẵn về 0 và bật mic thật trên sân khấu)** → `S03` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer trước, nếu không Lục Minh sẽ gạt lại
* **4B (Bước thẳng ra sân khấu với mixer đã khóa)** → `S02` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer và hẹn giờ tắt bản thu sẵn trước
* **4C (Khóa mật mã bàn mixer trước khi làm gì khác)** → `S01_LOCKIN` *(đặt cờ MIXER_MUTED · khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))*
* **4D (Cúi đầu: hát vào mic trong buồng như Lục Minh ra lệnh)** → `END_KARMA` *(khi CHƯA có cờ MIXER_MUTED (1A / 3C / 4C))*

### S03 · Giọng thật của Sở Tâm · 28s

*Cú gạt cần: Từ `S01_TAUNT`, `S01_PRESSURE`, `S01_LOCKIN`*

> Đúng giây đầu tiên của nốt cao, Sở Dao gạt cần bản thu sẵn về 0: đèn mic sân khấu từ hổ phách chuyển xanh. Ngoài sân khấu Sở Tâm há miệng lấy đà và phát ra một tiếng gào vỡ giọng chói tai trên mic thật của mình, vang khắp 20.000 chỗ ngồi và sóng truyền hình. Nhạc trưởng Tần dừng đũa nhạc. Lục Minh lao về phía bàn mixer, đập vào các nút trong khi đèn đỏ khóa mật mã vẫn sáng bất động, và la lên đòi cắt sóng.

**S03_A** (9s) — Cận bàn tay Sở Dao đập thanh trượt bản thu sẵn xuống 0, đèn 'STAGE MIC' chuyển từ hổ phách sang xanh 'STAGE MIC LIVE'. Sở Tâm trên bục nâng, miệng mở rộng giữa nốt hát, mặt méo đi vì hoảng khi giọng thật lạc tông vỡ ra; tiếng sẽ thêm ở hậu kỳ.

**SỞ DAO (VO):** "Sáu tháng tôi hát thay cô ấy. Tối nay họ nghe chính cô ấy."

**S03_B** (6s) — Nhạc trưởng Tần ở bàn giám khảo dừng giữa cú đưa tay, trong khi các hàng ghế đầu đứng bật dậy ồ lên.

**S03_C** (7s) — Lục Minh mặt trắng bệch, lao về phía bàn mixer, tay đập vào các nút; đèn xanh 'STAGE MIC LIVE' vẫn sáng, đèn đỏ 'PASSCODE LOCKED' không nhúc nhích.

**LỤC MINH:** "Cắt sóng! Cắt ngay! Đó không phải giọng mà tôi đã trả tiền!"

**S03_D** (6s) — Sở Tâm đứng đơ dưới đèn, miệng vẫn há sau tiếng vỡ, nước mắt làm lem lớp trang điểm lấp lánh.

**[LỰA CHỌN 5]**
* **5A (Giật chốt tấm màn nhung: phơi bày buồng hát thế)** → `S03_CURTAIN_DROP`
* **5B (Cầm Micro Vàng bước qua khe màn ra sân khấu)** → `S02` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer và hẹn giờ tắt bản thu sẵn trước

### S01_LOCKIN · Mười giây để khóa mật mã · 14s

*Khóa mật mã vào phút chót: Từ `S01_TAUNT`, `S01_PRESSURE`*

> Sở Dao chưa kịp khóa bàn mixer. Khi mắt Lục Minh còn dán vào sân khấu, cô gõ mật mã sinh nhật của mẹ: đèn đỏ 'PASSCODE LOCKED' sáng lên, chế độ tắt bản thu sẵn khi vào điệp khúc đã được cài; từ giờ chỉ mình cô chạm được vào các thanh trượt.

**S01_LOCKIN_A** (8s) — Sở Dao liếc Lục Minh đang quay nhìn sân khấu, bàn tay gõ nhanh mật mã trên bàn mixer. Cận đèn 'PASSCODE LOCKED' chuyển đỏ cạnh dòng hổ phách 'MUTE ON CHORUS / STAGE MIC ARMED'; chưa có gì bị tắt.

**SỞ DAO (VO):** "Mười giây, trong lúc mắt anh ta còn nhìn ra sân khấu. Mật mã: sinh nhật của mẹ tôi."

**S01_LOCKIN_B** (6s) — Cận bóng Sở Dao mờ trên màn hình mixer tối, đèn đỏ khóa mật mã sáng cạnh gương mặt phản chiếu, mắt cô nhìn về phía sân khấu.

**[LỰA CHỌN 6]**
* **6A (Gạt cần bản thu sẵn về 0 ngay điệp khúc)** → `S03`
* **6B (Bước thẳng ra sân khấu với mixer đã khóa)** → `S02` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer và hẹn giờ tắt bản thu sẵn trước

### S02 · Nốt cao hơn cả bản thu sẵn · 39s

*Bước ra sân khấu: Từ `S01_PRESSURE`, `S01_LOCKIN`, `S03`, `S03_CURTAIN_DROP`*

> Sở Dao bước ra từ bóng tối vào vệt đèn vàng giữa sân khấu, giơ tay ra hiệu cho bè trưởng dàn nhạc nâng tông rồi cất giọng hát chay nốt cao nhất, cao hơn bản thu sẵn mà Sở Tâm từng nhép; trên bàn mixer, bản thu sẵn đã nằm im ở mức 0. Hai mươi nghìn người đứng dậy từng hàng trong im lặng; ở một phòng chạy thận vắng, một ngón tay già gõ đúng nhịp bài hát trên tay vịn ghế. Lục Minh đứng bất động ở mép cánh gà. Nhạc trưởng Tần nhận ra đó là giọng trên bản thu sẵn và hỏi thẳng Sở Tâm: giọng đó là của ai?

**S02_A** (10s) — Máy lùi theo từ thấp: Sở Dao sải bước từ bóng tối cánh gà vào vệt đèn vàng giữa sân khấu, Micro Vàng trong tay; sau lưng cô, cánh cửa cánh gà cuối hành lang vẫn đóng chặt. Sở Dao giơ tay ra hiệu về phía hố nhạc; bè trưởng vĩ cầm ngước nhìn và gật đầu rất nhỏ. Sở Dao hát vào Micro Vàng khắc 'CHU YAO LIVE VOCAL', miệng mở theo một nốt cao, ngực nâng, mắt sáng; tiếng hát ghép ở hậu kỳ.

**SỞ DAO (VO):** "Không bản thu sẵn. Không dối trá. Một nốt cao hơn cả bản thu, chỉ mình tôi lên tới."

**S02_B** (8s) — Cận bàn mixer sau cánh gà: thanh trượt bản thu sẵn nằm im ở mức 0, đèn xanh 'STAGE MIC LIVE' sáng khi nốt cao vút lên. Máy đẩy chậm vào hai mươi nghìn người đứng dậy từng hàng, khoảng ba chục khán giả rõ ở tiền cảnh, không ai vỗ tay, tất cả lặng nghe; cây đại dương cầm pha lê đứng lặng ở rìa sân khấu.

**S02_C** (5s) — Cận bàn tay già nhăn nheo trên tay vịn ghế chạy thận trong phòng bệnh vắng, ngón tay gõ đúng nhịp bài hát; chiếc ti vi nhỏ phía sau nhòe đi trong ánh đèn sân khấu.

**S02_D** (7s) — Cận bàn tay Lục Minh đập vào các nút bàn mixer; đèn đỏ 'PASSCODE LOCKED' vẫn sáng bất động. Lục Minh ở mép cánh gà kéo micro tai nghe xuống sát môi, thì thầm một mệnh lệnh về phía hành lang cửa cánh gà, mắt không rời Sở Dao; ánh đèn quét qua gương mặt tái.

**S02_E** (9s) — Nhạc trưởng Tần đứng dậy ở bàn giám khảo, hỏi vào micro giám khảo, giọng vang qua sóng truyền hình. Sở Tâm bên trái để micro đính đá rơi khỏi tay, Lục Minh bên phải tái mặt ở mép cánh gà, cạnh ông ta là hộp cầu dao xám ghi 'MAIN STAGE POWER' trên tường.

**NHẠC TRƯỞNG TẦN:** "Sở Tâm, giọng đó đã nằm trong bản thu sẵn. Thật ra đó là giọng của ai?"

**[LỰA CHỌN 7]**
* **7A (Đưa Micro Vàng cho Sở Tâm: hát một câu của chính cô ấy)** → `S02_DUET_CHALLENGE`
* **7B (Cúi chào, nhận tràng pháo tay rồi rời đi mà không nói gì về Lục Minh)** → `END_BITTERSWEET`

### S03_CURTAIN_DROP · Hai trăm ký nhung đỏ · 29s

*Giật sập tấm màn: Từ `S03`*

> Lục Minh lao tới để kéo kín tấm màn nhung che buồng hát thế. Sở Dao nhanh hơn: cô giật chốt tháo nhanh, hai trăm ký nhung đỏ đổ sập xuống sàn sân khấu, phơi bàn mixer và buồng thu trước mắt 20.000 khán giả.

**S03_CURTAIN_DROP_A** (9s) — Sở Dao bên trái gạt tay Lục Minh ra và giật chốt tháo nhanh của tấm màn bên phải. Tấm màn nhung đỏ khổng lồ đổ xuống sàn sân khấu, phơi bàn mixer và buồng thu phía sau.

**SỞ DAO (VO):** "Để cả nước thấy ai mới là người đã hát sau tấm màn."

**S03_CURTAIN_DROP_B** (7s) — Lục Minh lao túm dây tời tấm màn, mặt trắng bệch, sợi dây trượt khỏi tay.

**LỤC MINH:** "Tấm màn đó đáng giá hơn cả sự nghiệp của cô! Kéo nó lên!"

**S03_CURTAIN_DROP_C** (6s) — Tấm màn đỏ nặng đổ ngang sàn sân khấu, gió của nó hất tung tóc các hàng ghế đầu.

**S03_CURTAIN_DROP_D** (7s) — Sở Tâm chậm rãi quay đầu về phía buồng hát thế vừa lộ ra, hai mươi nghìn ánh mắt quay theo.

**[LỰA CHỌN 8]**
* **8A (Cầm Micro Vàng bước ra sân khấu hát chay nốt cao nhất)** → `S02` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer và hẹn giờ tắt bản thu sẵn trước
* **8B (Trả hợp đồng chưa ký cho Lục Minh, giữ tờ viện phí của mẹ)** → `END_REDEEM` *(cần cờ MIXER_MUTED: đi 1A hoặc 3C hoặc 4C)* · khi bị khóa: Cần khóa mật mã bàn mixer và hẹn giờ tắt bản thu sẵn trước

### S02_DUET_CHALLENGE · Một câu hát của chính cô ấy · 24s

*Đưa mic cho Sở Tâm: Từ `S02`*

> Sở Tâm vẫn cãi rằng mình chỉ bị sặc nước. Sở Dao bước tới, đặt Micro Vàng vào tay cô ấy và đòi một câu 'Phượng Hoàng Niết Bàn' không có giọng của mình. Sở Tâm cầm mic run rẩy, mở miệng mà không phát ra tiếng nào. Khi Sở Tâm hạ mic xuống ngực, thì thầm chỉ để một mình Sở Dao nghe, rồi thả Micro Vàng lại vào tay cô. Muốn đưa băng ghi âm lên loa, Sở Dao phải quay lại bàn mixer lấy bản nhạc gốc và đoạn ghi kênh 64.

**S02_DUET_CHALLENGE_A** (10s) — Sở Dao bên trái chìa Micro Vàng tới Sở Tâm đang run bên phải, ở giữa sân khấu. Sở Tâm đầm đìa mồ hôi, lớp trang điểm chảy, miệng há ra gắng hát một câu của chính mình mà không có tiếng nào; tiếng khàn thêm ở hậu kỳ.

**SỞ DAO:** "Mic thật đây, Sở Tâm. Hát một câu 'Phượng Hoàng Niết Bàn' mà không có giọng của tôi."

**S02_DUET_CHALLENGE_B** (8s) — Sở Tâm bên trái hạ Micro Vàng xuống ngang ngực, ghé sát tai Sở Dao bên phải thì thầm để micro không thu được; đèn đỏ ON-AIR của micro tắt. Cận bàn tay run của Sở Tâm thả Micro Vàng vào lòng bàn tay mở của Sở Dao; nút bấm bên hông micro bắt một tia sáng đỏ.

**SỞ TÂM:** "Em đã nói với anh ta là em không hát được. Anh ta bảo chỉ một lần thôi."

**S02_DUET_CHALLENGE_C** (6s) — Toàn cảnh khán giả lắc đầu thất vọng nhìn người hát nhép, khoảng bốn chục gương mặt rõ.

**[LỰA CHỌN 9]**
* **9A (Nắm tay Sở Tâm, lặng lẽ dẫn cô ấy rời sân khấu)** → `END_BITTERSWEET`
* **9B (Xin Tần hai phút: về bàn mixer lấy bản nhạc gốc và kênh 64)** → `S01_CLUE_HUB` *(đặt cờ STEMS_LOADED · khi CHƯA có cờ STEMS_LOADED (9B))*

### S01_CLUE_HUB · Kênh sáu mươi tư vẫn đang ghi · 24s

*Lấy bản nhạc gốc: Từ `S02_DUET_CHALLENGE`*

> Nhạc trưởng Tần cho cô hai phút. Sở Dao quay về bàn mixer, lấy bản nhạc gốc viết tay: góc giấy có con dấu 'RECEIVED - TAN' của Nhạc trưởng và chữ ký 'C. YAO', nốt thứ tư của dòng mở đầu còn bỏ trống. Cô cũng thấy hai dải kênh còn sáng đèn ghi âm: kênh 64 giữ mọi mệnh lệnh Lục Minh đã ra trong buồng mà hắn khẳng định không được ghi, kênh 3 giữ những lời thì thầm của Sở Tâm trong tai nghe. Lục Minh đứng quay lưng với bàn mixer, mải nhìn Sở Tâm thất bại trên sân khấu.

**S01_CLUE_HUB_A** (10s) — Cận góc bản nhạc gốc ngả vàng trong tay Sở Dao: con dấu tròn 'RECEIVED - TAN', chữ ký viết tay 'C. YAO', nốt thứ tư của dòng mở đầu còn là một đầu nốt trống chưa viết xong. Cận hai dải kênh 'CH 64 TALKBACK REC' và 'CH 3 COMMS REC' đặt cạnh nhau, hai đèn ghi âm đỏ vẫn sáng.

**SỞ DAO (VO):** "Kênh sáu mươi tư giữ mọi mệnh lệnh anh ta ra trong buồng này. Kênh ba giữ lời thì thầm của Sở Tâm. Nút trên micro của tôi nối được cả hai."

**S01_CLUE_HUB_B** (6s) — Lục Minh quay lưng với bàn mixer, mải nhìn Sở Tâm thất bại trên sân khấu, tay gõ gõ vào bìa hợp đồng.

**S01_CLUE_HUB_C** (8s) — Nhạc trưởng Tần ở bàn giám khảo, nhìn về phía buồng mixer, ngón tay gõ một nhịp chậm lên mặt bàn.

**NHẠC TRƯỞNG TẦN:** "Cô có hai phút. Máy quay vẫn đang chạy."

**[LỰA CHỌN 10]**
* **10A (Đưa kênh 64 tới bộ đàm của vệ sĩ canh cửa cánh gà)** → `S04_BROADCAST` *(cần cờ STEMS_LOADED: đi 9B)* · khi bị khóa: Cần lấy bản nhạc gốc và đoạn ghi kênh 64 ở bàn mixer trước
* **10B (Mất can đảm: cất bản nhạc vào túi, im lặng quay ra sân khấu)** → `END_BITTERSWEET`

### S04_BROADCAST · Giọng Lục Minh trong mọi bộ đàm và mọi chiếc loa · 43s

*Kênh 64 vào bộ đàm: Từ `S01_CLUE_HUB`*

> Sở Dao bấm nút bên hông Micro Vàng, nút duy nhất còn nghe lệnh của chiếc bàn mixer đã khóa mật mã, và đưa kênh 64 vào bộ đàm của vệ sĩ canh cửa cánh gà. Giọng ghi âm của Lục Minh bảo họ rằng cô là kẻ trộm và không ai được rời đi cho tới khi cô ký giấy từ bỏ quyền tác giả. Hai vệ sĩ nhìn bộ đàm trên ngực, nhả tay khỏi thanh chặn cửa, bước sang bên: cửa mở ra ánh đèn sân khấu. Hắn hét rằng đó là băng giả, họ vẫn bỏ đi. Sở Dao đẩy tiếp kênh 64 lên loa nhà thi đấu: giọng hắn vang khắp 20.000 chỗ ngồi, 'Sở Tâm không hát nổi một nốt', trong khi môi hắn mím chặt. Hắn lao về hộp cầu dao ở cánh gà.

**S04_BROADCAST_A** (8s) — Sở Dao, mặt hướng về hành lang cửa cánh gà, đặt ngón cái lên nút bấm bên hông Micro Vàng. Cận dải kênh 'CH 64 TALKBACK REC' chuyển đèn đỏ sang đèn xanh 'GUARD RADIO'.

**SỞ DAO:** "Anh nói ở đây không có gì được ghi âm. Để vệ sĩ của anh nghe đi."

**S04_BROADCAST_B** (10s) — Toàn cảnh hành lang hẹp: hai vệ sĩ áo đen đứng hai bên cửa cánh gà đã khóa, bộ đàm trước ngực rè lên rồi phát ra giọng một người đàn ông điềm tĩnh. Cận vệ sĩ gần nhất cúi nhìn bộ đàm trên ngực khi giọng ghi âm gọi cô là kẻ trộm, hàm siết lại; anh ta liếc sang người đồng nghiệp, cả hai hiểu rằng mình đã bị lừa. Hai vệ sĩ nhả tay khỏi thanh chặn cửa và bước sang hai bên; cánh cửa bật mở, ánh đèn sân khấu tràn vào hành lang.

**LỤC MINH (GIỌNG GHI ÂM, TỪ BỘ ĐÀM):** "Bảo bọn bảo vệ là cô ta ăn cắp. Không ai được rời đi cho tới khi cô ta ký giấy từ bỏ quyền tác giả."

**S04_BROADCAST_C** (8s) — Lục Minh ở đầu hành lang phía sân khấu, mặt tái, một tay chỉ về phía hai vệ sĩ, hét giọng khản. Hai vệ sĩ quay lưng lại với hắn, đi thẳng xuống hành lang, cánh cửa cánh gà mở toang sau lưng họ.

**LỤC MINH:** "Băng giả đấy! Tôi là sếp của các anh! Giữ cửa lại!"

**S04_BROADCAST_D** (9s) — Cận dải kênh 'CH 64 TALKBACK REC' chuyển từ đèn xanh 'GUARD RADIO' sang đèn xanh 'HOUSE'. Từ góc thấp: Lục Minh đứng dưới hàng loa khổng lồ, môi mím chặt, giọng chính hắn vang ra từ mọi chiếc loa trong khi hắn không nói gì. Toàn cảnh hai mươi nghìn que sáng hạ xuống từng hàng khi giọng ghi âm vang khắp khán đài.

**LỤC MINH (GIỌNG GHI ÂM, TỪ LOA):** "Sở Tâm không hát nổi một nốt. Sẽ không ai biết."

**S04_BROADCAST_E** (8s) — Nhạc trưởng Tần hạ cây đũa nhạc xuống bàn giám khảo, nhìn thẳng về phía cánh gà. Lục Minh bỏ qua bàn mixer đã khóa, lao khỏi cánh gà tới hộp cầu dao, tay chụp lấy phích cắm nguồn nặng nề dưới biển 'MAIN STAGE POWER'.

**NHẠC TRƯỞNG TẦN:** "Cả hội đồng đã nghe rõ. Tối nay anh Lục phải trả lời trước năm mươi triệu người."

**[LỰA CHỌN 11]**
* **11A (Bước ra giữa sân khấu: Lục Minh đang lao tới hộp cầu dao)** → `S06_BOSS_SHOWDOWN`
* **11B (Trượt tiếp sang kênh 3: cuộn băng ghi cả lời van xin của Sở Tâm)** → `S05_CHANNEL_3`

### S06_BOSS_SHOWDOWN · Ba nốt nhạc trong bóng tối · 68s

*Màn độc tấu ba nốt: Từ `S04_BROADCAST`, `S05_CHANNEL_3`*

> Lục Minh giật phích cắm nguồn chính ở cánh gà: sân khấu tối đen, loa tắt hết, chỉ còn đèn thoát hiểm. Hắn nói: hát trong bóng tối đi, nửa đêm tài khoản của mẹ cô đóng. Nhạc trưởng Tần ngân ba nốt nhạc và kể cô gái từng đàn chúng cho ông nghe bảo nốt thứ tư chưa viết. Sở Dao ngồi xuống cây đại dương cầm pha lê: ông đã đuổi cô ở cửa hậu đài sáu tháng trước, và đêm đó cô viết nốt thứ tư. Cô dừng đúng chỗ cô gái năm xưa đã dừng, giữ một nhịp thở rồi mới đặt phím thứ tư; ông nhận ra quãng dừng ấy, và góc bản nhạc cũ trên giá hiện chữ ký 'C. YAO' cùng con dấu của chính ông: ông gọi đúng tên cô. Cô hát chay phần còn lại. Hai mươi nghìn người bật đèn điện thoại, từng hàng một. Nhạc trưởng Tần đặt chiếc cúp lên nắp đàn: một năm cho bất kỳ hóa đơn nào cô nêu, nhận ngay tối nay, không thì cúp về tay người xếp thứ hai.

**S06_BOSS_SHOWDOWN_A** (8s) — Lục Minh bên hộp cầu dao ở cánh gà, hai tay giật phích cắm nguồn dưới biển 'MAIN STAGE POWER', mắt nhìn ra sân khấu. Toàn cảnh nhà thi đấu rơi vào bóng tối, đèn LED tắt, chỉ còn đèn thoát hiểm xanh dọc lối đi và cây đại dương cầm pha lê trên sân khấu.

**LỤC MINH:** "Vậy hát trong bóng tối đi. Nửa đêm nay tài khoản của mẹ cô đóng."

**S06_BOSS_SHOWDOWN_B** (9s) — Nhạc trưởng Tần đứng ở bàn giám khảo trong ánh đèn thoát hiểm, ngân khẽ ba nốt trầm rồi nhìn thẳng về phía sân khấu. Sở Dao đứng lặng trong vệt đèn thoát hiểm xanh, mắt sáng lên khi nghe ba nốt quen thuộc.

**NHẠC TRƯỞNG TẦN:** "Ba nốt. Cô gái ấy bảo nốt thứ tư chưa viết."

**S06_BOSS_SHOWDOWN_C** (7s) — Sở Dao (môi khép) ngồi trước cây đại dương cầm pha lê trong vệt đèn thoát hiểm, hai tay đặt hờ lên phím, bản nhạc cũ dựng trên giá.

**SỞ DAO (VO):** "Ông ấy đã đuổi tôi ở cửa hậu đài. Đêm đó tôi viết nốt thứ tư."

**S06_BOSS_SHOWDOWN_D** (9s) — Cận những ngón tay Sở Dao tìm ba phím pha lê trong bóng tối, dừng đúng chỗ cô gái năm xưa đã dừng, giữ một nhịp thở rồi mới đặt phím thứ tư. Cận góc bản nhạc cũ trên giá đàn trong ánh đèn thoát hiểm: chữ ký 'C. YAO', rồi máy lướt sang con dấu 'RECEIVED - TAN'. Cận mắt Nhạc trưởng Tần mở to vì quãng ngừng quen thuộc sau nốt thứ ba, hơi thở ông nín lại.

**S06_BOSS_SHOWDOWN_E** (8s) — Nhạc trưởng Tần ngồi thẳng người trong ánh đèn thoát hiểm, ngón cái đặt lên chữ ký 'C. YAO' trên bản nhạc cũ, giọng trầm xuống.

**NHẠC TRƯỞNG TẦN:** "Sở Dao. Cô gái đã dừng ở ba nốt. Sáu tháng rồi, tôi chưa hỏi tên cô."

**S06_BOSS_SHOWDOWN_F** (10s) — Toàn cảnh Sở Dao ngồi một mình ở cây đại dương cầm giữa sân khấu tối, vừa đàn vừa hát chay, ánh đèn thoát hiểm vẽ đường viền quanh người; tiếng ghép ở hậu kỳ. Cận mặt Sở Dao hát không micro, mắt sáng, đôi tay không rời phím.

**S06_BOSS_SHOWDOWN_G** (9s) — Toàn cảnh hai mươi nghìn đèn điện thoại sáng lên từng hàng một khắp khán đài tối, soi hình Lục Minh đứng chết trân ở hộp cầu dao với tay vẫn nắm phích cắm. Sở Tâm một mình ở cánh gà tối tháo tai nghe, đặt xuống sàn và ngồi nghe như mọi khán giả khác.

**S06_BOSS_SHOWDOWN_H** (8s) — Nhạc trưởng Tần đặt chiếc cúp nốt nhạc vàng lên nắp đàn pha lê giữa biển đèn điện thoại và nói khẽ; cạnh cúp, máy tính bảng của ban tổ chức sáng dòng 'TROPHY CLOSES 00:00'.

**NHẠC TRƯỞNG TẦN:** "Một năm cho bất kỳ hóa đơn nào cô nêu. Nhận ngay tối nay, không thì cúp về tay người xếp thứ hai."

**[LỰA CHỌN 12]**
* **12A (Đứng dậy nhận Cúp Kim Khúc ngay tối nay: một năm viện phí cho mẹ)** → `END_TRUE_SUPREME`
* **12B (Bỏ cúp lại cho người xếp thứ hai, vào cánh gà tới Sở Tâm)** → `END_TRUE_WING`

### S05_CHANNEL_3 · Kênh ba: người cũng đã van xin · 25s

*Kênh ba của cuộn băng: Từ `S04_BROADCAST`*

> Kênh 3 là đường tai nghe riêng của Sở Tâm: cuộn băng có giọng cô ấy nức nở xin Lục Minh cho cô dừng lại, lặp lại hàng chục lần trong sáu tháng. Cô nghe chính giọng mình trong hàng loa, tay bịt miệng. Sở Dao đặt ngón cái lên nút: để cuộn băng chạy hết là cô ấy mất tất cả, dừng lại là cô ấy giữ được chút gì đó.

**S05_CHANNEL_3_A** (7s) — Sở Tâm đứng giữa sân khấu, bịt miệng bằng một tay, nghe chính giọng mình nức nở vang từ mọi chiếc loa.

**S05_CHANNEL_3_B** (10s) — Sở Dao (môi khép) đặt ngón cái lên nút bên hông Micro Vàng, nhìn Sở Tâm bên kia sân khấu, chưa ấn.

**SỞ DAO (VO):** "Sáu tháng cô ấy xin anh ta dừng lại. Cuộn băng giữ từng lời. Ngón cái của tôi đang đặt trên nút."

**S05_CHANNEL_3_C** (8s) — Sở Tâm quay mặt về phía Sở Dao, gương mặt trần không son phấn, môi run và mắt đỏ.

**SỞ TÂM:** "Làm ơn, đừng phát phần còn lại. Anh ta hứa tối nay là đêm cuối của em."

**[LỰA CHỌN 13]**
* **13A (Ấn nút: dừng cuộn băng trước khi phần còn lại lên sóng)** → `S06_BOSS_SHOWDOWN`
* **13B (Để cuộn băng chạy hết: toàn bộ sự thật lên sóng)** → `END_TRUE_FULL_TAPE`

---

### HỆ THỐNG KẾT CỤC

#### END_KARMA · BAD ENDING (KARMA) – Cúp Kim Khúc trong tay người nhép *(Karma)*

Sở Dao cúi đầu hát vào mic trong buồng như Lục Minh ra lệnh. Sở Tâm nhép theo, cầm Cúp Kim Khúc và cảm ơn khán giả vì 'đã nghe bài hát tôi viết một mình trong bóng tối'. Ở phòng chạy thận vắng, bàn tay già đang gõ nhịp chậm lại rồi đứng yên trước chiếc ti vi chiếu cảnh nhận cúp. Sở Dao đứng sau tấm màn, tự nói với mình: ba phút trước, khóa mật mã bàn mixer trước đã.

**END_KARMA_A** (9s) — Sở Tâm nâng chiếc cúp nốt nhạc vàng dưới ánh đèn, nói vào micro đính đá, mắt liếc về phía cánh gà.

**SỞ TÂM:** "Tôi viết bài này một mình trong bóng tối. Cảm ơn mọi người đã nghe tôi tối nay."

**END_KARMA_B** (11s) — Sở Dao (môi khép) đứng trong bóng cánh gà nhìn Sở Tâm ôm cúp, đồng hồ đếm ngược trên tường chạy ngược về ba phút. Cận bàn tay già trên tay vịn ghế chạy thận, ngón tay gõ nhịp chậm dần rồi đứng yên; chiếc ti vi nhỏ phía sau chiếu một người phụ nữ áo đỏ nâng cúp vàng.

**SỞ DAO (VO):** "Tôi đã hát. Cô ta nhép. Chiếc cúp về tay cô ta. Lần sau, tôi khóa bàn mixer và hẹn giờ tắt bản thu sẵn trước."

*Sau kết cục: Quay lại ba phút trước: khóa mật mã bàn mixer → `S01_INSPECT`*

#### END_BITTERSWEET · BITTERSWEET ENDING – 'Viêm họng và lỗi tai nghe' *(Bittersweet)*

Sở Dao được hoan hô, nhưng Lục Minh ra ngay trước ống kính báo chí hậu trường, tuyên bố Sở Tâm bị viêm họng, lỗi tai nghe làm lẫn nguồn âm và kỹ thuật viên đã bị sa thải. Không có băng ghi âm nào lên sóng. Sở Dao đứng ở cuối hành lang: máy chạy thận của mẹ vẫn chạy bằng tiền của hắn, nên cô im lặng; giọng hát của cô được nghe mà tên cô chưa được ghi.

**END_BITTERSWEET_A** (10s) — Lục Minh đứng trước hàng phóng viên ở hành lang báo chí hậu trường, vẻ mặt nghiêm trang.

**LỤC MINH:** "Sở Tâm bị viêm họng, và lỗi tai nghe làm lẫn nguồn âm. Một kỹ thuật viên đã bị sa thải."

**END_BITTERSWEET_B** (12s) — Sở Dao (môi khép) đứng ở cuối hành lang hậu trường, Micro Vàng thả xuống bên hông, nhìn Lục Minh nói dối ở xa. Cận bàn tay già trên tay vịn ghế chạy thận, ngón tay gõ nhịp đều, chiếc ti vi nhỏ phía sau chiếu cảnh Lục Minh trước báo chí.

**SỞ DAO (VO):** "Họ đã nghe giọng tôi. Họ chưa bao giờ đọc tên tôi. Máy chạy thận của mẹ vẫn chạy bằng tiền của anh ta, nên tôi im lặng."

*Sau kết cục: Quay lại: đưa kênh 64 tới bộ đàm của vệ sĩ canh cửa cánh gà → `S04_BROADCAST` · [⏪ Quay lại] Về bàn mixer: lấy bản nhạc gốc và đoạn ghi kênh 64 → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Tờ viện phí cô tự giữ *(Redemption)*

Giữa sàn sân khấu phủ nhung đổ, Sở Dao dùng móng tay bóc tờ thông báo viện phí khỏi chỗ ghim trên hợp đồng hát thế, gập nó vào lòng bàn tay mình và trượt bìa hợp đồng chưa ký trả lại cho Lục Minh. Hóa đơn của mẹ là việc của cô; giọng hát của cô thì chưa bao giờ thuộc về hắn. Rồi cô cầm Micro Vàng bước ra sân khấu.

**END_REDEEM_A** (7s) — Cận móng tay Sở Dao bóc tờ thông báo viện phí khỏi chỗ ghim trên hợp đồng 'GHOST SINGER NDA & ROYALTY WAIVER'. Sở Dao bên trái trượt bìa hợp đồng chưa ký ngược qua mặt bàn về phía Lục Minh bên phải, tờ viện phí đã gập trong lòng bàn tay còn lại.

**END_REDEEM_B** (9s) — Sở Dao bên trái nhìn thẳng vào Lục Minh bên phải, tay còn lại nắm Micro Vàng, nhung đỏ đổ ngổn ngang sau lưng họ. Cận Lục Minh đứng chết lặng với bìa hợp đồng chưa ký trong tay, Sở Dao quay lưng đi về phía sân khấu.

**SỞ DAO:** "Hóa đơn của mẹ tôi, tôi tự trả. Giọng của tôi chưa bao giờ là của anh, Lục Minh."

*Sau kết cục: Tiếp tục: bước ra sân khấu hát chay → `S02` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Cúp Kim Khúc và tờ thông báo cắt viện phí *(True)*

Nhạc trưởng Tần nhấc Cúp Kim Khúc khỏi nắp đàn, trao cho Sở Dao giữa biển đèn điện thoại và nói rằng ông chưa từng hỏi tên cô, còn giải thưởng thì sẽ không quên. Hai nhân viên truyền hình dẫn Lục Minh rời hộp cầu dao, một bàn tay găng cạy phích cắm khỏi nắm tay hắn. Nhưng khoản viện phí của mẹ cô do hắn trả đã dừng từ nửa đêm: ở một phòng chạy thận vắng, y tá đặt tờ thông báo 'PAYMENT STOPPED' xuống tay vịn ghế, ngay cạnh bàn tay già vẫn gõ nhịp. Chiếc cúp chỉ mua được một năm; Sở Dao nhấc điện thoại gọi đường dây nóng bệnh viện để nêu tên hóa đơn của mẹ. Sở Tâm lặng lẽ đưa cho cô một tờ hợp đồng nhăn: cô là người thứ nhất, và ngày mai người thứ bảy sẽ hát cho hắn.

**END_TRUE_SUPREME_A** (7s) — Nhạc trưởng Tần bên trái nhấc chiếc cúp nốt nhạc vàng khỏi nắp đàn pha lê, nâng bằng hai tay trao cho Sở Dao bên phải giữa biển đèn điện thoại.

**NHẠC TRƯỞNG TẦN:** "Tôi chưa từng hỏi tên cô. Cúp Kim Khúc thì sẽ không quên."

**END_TRUE_SUPREME_B** (8s) — Hai nhân viên truyền hình dẫn Lục Minh rời hộp cầu dao; một bàn tay đeo găng cạy phích cắm nguồn khỏi nắm tay hắn, mặt hắn trống rỗng.

**END_TRUE_SUPREME_C** (9s) — Cận bàn tay đeo găng của y tá đặt tờ thông báo 'DIALYSIS ACCOUNT: PAYMENT STOPPED' lên tay vịn ghế chạy thận, cạnh bàn tay già vẫn gõ nhịp. Sở Dao đứng ở hành lang hậu trường, ngón cái lơ lửng trên nút gọi của điện thoại hiện số đường dây nóng bệnh viện.

**SỞ DAO (VO):** "Tiền đã ngừng. Chiếc cúp mua cho mẹ một năm. Tiếng gõ nhịp thì không."

**END_TRUE_SUPREME_D** (10s) — Sở Tâm đứng ở cánh gà tối, giọng thấp, đưa ra một trang giấy nhăn mà không nhìn Sở Dao. Cận trang hợp đồng nhăn đề 'GHOST SINGER', bên dưới một dòng in 'SINGER NO. 7 - STARTS TOMORROW'.

**SỞ TÂM:** "Cô là người thứ nhất. Mai, người thứ bảy sẽ hát cho hắn."

*Sau kết cục: Chơi lại từ đầu → `S01`*

#### END_TRUE_WING · TRUE ENDING – Chiếc mic thứ hai *(True)*

Sở Dao bỏ lại chiếc cúp nốt nhạc vàng mà Nhạc trưởng Tần vừa đặt trên nắp đàn. Chiếc cúp ấy sẽ trả một năm viện phí cho mẹ cô, nhưng Tần đã nói: không nhận ngay tối nay thì cúp về tay người xếp thứ hai; điện thoại cô vừa sáng lên tin 'PAYMENT STOPPED'. Cô vẫn đi vào cánh gà, nơi Sở Tâm ngồi giữa đống dây cáp, đặt Micro Vàng vào tay cô ấy và bảo cô ấy tự nói với mọi người ai đã viết bài hát. Sáng mai chiếc cúp thuộc về người khác; Sở Tâm cũng không thể chờ. Ở phòng chạy thận vắng, bàn tay già vẫn gõ nhịp trước chiếc ti vi chiếu cây đàn, một bàn tay găng nhấc chiếc cúp đi.

**END_TRUE_WING_A** (7s) — Toàn cảnh chiếc cúp nốt nhạc vàng đặt trên nắp đại dương cầm pha lê trong sân khấu tối, Sở Dao quay lưng đi vào cánh gà.

**END_TRUE_WING_B** (9s) — Sở Dao bên trái đặt Micro Vàng vào bàn tay Sở Tâm ngồi bên phải giữa những thùng dây cáp trong cánh gà tối.

**SỞ DAO:** "Cô không cần tha thứ cho tôi. Cầm lấy. Cả khán phòng đang lắng nghe. Hãy nói với họ ai đã viết bài hát này."

**END_TRUE_WING_C** (10s) — Sở Dao (môi khép) nhìn xuống điện thoại vừa sáng lên tin nhắn viện phí viền đỏ 'DIALYSIS ACCOUNT: PAYMENT STOPPED', ánh sáng sân khấu lọt vào cánh gà phía sau. Cận bàn tay già trên tay vịn ghế chạy thận, ngón tay vẫn gõ nhịp; chiếc ti vi nhỏ phía sau nhòe đi, chiếu cây đàn tối, một bàn tay găng đang nhấc chiếc cúp đi.

**SỞ DAO (VO):** "Chiếc cúp ấy sẽ trả viện phí cho mẹ tôi. Sáng mai nó thuộc về người khác. Sở Tâm cũng không thể chờ."

*Sau kết cục: Quay lại bàn mixer: chọn lại cách dùng kênh 64 → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

#### END_TRUE_FULL_TAPE · TRUE ENDING – Cả cuộn băng lên sóng *(True)*

Cuộn băng chạy hết. Cả nước nghe Lục Minh ra lệnh và nghe Sở Tâm van xin. Lục Minh mất công ty ngay trong đêm; nhưng bản ghi âm cũng đưa Sở Tâm khỏi sân khấu vĩnh viễn, và cô ấy bị bao vây bởi tiếng la ó cho tới khi rời đi một mình. Sở Dao đứng lại giữa sân khấu, Micro Vàng thả bên hông. Anh ta cắt tiền viện phí của mẹ cô trước; cô cắt giọng anh ta, và ở một phòng chạy thận vắng, tờ thông báo 'PAYMENT STOPPED' nằm cạnh bàn tay già vẫn gõ nhịp.

**END_TRUE_FULL_TAPE_A** (9s) — Sở Tâm bỏ lại mic đính đá giữa sân khấu và đi một mình về phía lối thoát hiểm, tiếng la ó vang quanh cô trong lúc đèn điện thoại hạ xuống. Cận màn hình hậu trường: dòng 'WRITTEN & PERFORMED BY CHU XIN' bị gạch bỏ, thay bằng 'WRITTEN & PERFORMED BY CHU YAO'.

**END_TRUE_FULL_TAPE_B** (7s) — Lục Minh đứng chết trân dưới hàng loa; một bàn tay găng của nhân viên sân khấu giật phăng dây tai nghe của hắn khỏi ổ cắm, trong khi chiếc loa cuối cùng vẫn phát giọng hắn.

**END_TRUE_FULL_TAPE_C** (12s) — Sở Dao (môi khép) đứng một mình giữa sân khấu, Micro Vàng thả bên hông, mắt nhìn về phía lối thoát hiểm nơi Sở Tâm vừa đi khuất. Cận bàn tay già trên tay vịn ghế chạy thận, ngón tay vẫn gõ nhịp, bên cạnh là tờ thông báo viền đỏ 'DIALYSIS ACCOUNT: PAYMENT STOPPED'.

**SỞ DAO (VO):** "Anh ta cắt tiền trước. Tôi cắt giọng anh ta. Nó cũng chấm dứt sự nghiệp của cô ấy, và tôi sẽ nghe cuộn băng đó suốt phần đời còn lại."

*Sau kết cục: Quay lại bàn mixer: chọn lại cách dùng kênh 64 → `S01_CLUE_HUB` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

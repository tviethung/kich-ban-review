# KỊCH BẢN PHÂN NHÁNH — THẦN BÀI MACAU: XÚC XẮC CHẤN VỠ KHÔNG ĐIỂM & BÀN POKER 100 TRIỆU ĐÔ

> Bản kịch bản game `GM09` (`kich-ban-game/09_than_bai_macau_xuc_xac_nghe_am`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *GOD OF MACAU CASINO: SHATTERED DICE & ROYAL FLUSH*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Đấu trí Thần Bài Macau (Casino Mind-Game), Nghe âm đoán xúc xắc, Lật tẩy bài bịp hồng ngoại (High-Roller Gambling FMV) · Á Đông Hào Môn · Thần Bài Macau & Xúc Xắc Nghe Âm (Casino High-Roller Mind-Game)

**Cơ chế:** kịch bản game GM09 · 12 cảnh, 5 kết cục, 8 lựa chọn · 2 cờ: `uv_trap_armed`, `lens_trick_read` · 1 lượt chơi 210–402s (trung vị 306.5s)

**Cấu trúc:** Nghe âm thanh thủy ngân trong cốc xúc xắc rồi vỗ bàn chấn nứt xúc xắc thành '0 nút', hay đeo kính phân cực bóc trần bộ bài đánh dấu dạ quang của Vua Bài Bịp?

> Tại Phòng VIP Hoàng Gia Sòng bài Grand Lisboa Macau, nữ truyền nhân Thần Bài Vera Lam bước vào ván cược 100 triệu USD với 'Vua Bài Bịp' Raymond Hoắc để chuộc lại sòng bài gia tộc. Raymond dùng cốc xúc xắc gắn nam châm điện dưới gầm bàn và kính áp tròng hồng ngoại nhìn xuyên bài của nữ hồ ly Scarlett — nhưng Vera sở hữu 'Thính Âm Tuyệt Kỹ' nghe rõ từng chuyển động của hạt thủy ngân trong xúc xắc và kỹ thuật chấn vỡ xúc xắc thành 0 điểm!

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `uv_trap_armed` | Bạn chưa xếp chồng xúc xắc và bật sẵn đèn UV |
| `lens_trick_read` | Bạn chưa đọc ra mánh kính áp tròng hồng ngoại |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Tiếng Rung Thủy Ngân Trong Cốc Xúc Xắc Vàng & Đôi Mắt Đeo Kính Áp Trò…"]
    S01 --> C1{"LỰA CHỌN 1: Tiếng Rung Thủy Ngân Trong Cốc…"}
    C1 -->|"1A · [Vận lực lắc Xúc Xắc Chồng Tầng & Cài đèn UV trần 🔍] Lắc 3 viên xúc xắc chồng l… (đặt cờ UV_TRAP_ARMED)"| S01_INSPECT
    C1 -->|"1B · [Đấu trực diện sang bàn Poker] Chấp nhận bước vào ván cược tất tay All-In với R…"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · [TRỤC THẦN BÀI 🔍] Tuyệt Kỹ Lắc Xúc Xắc Dựng Đứng 3 Tầng & Kính Phân C…"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Tuyệt Kỹ Lắc Xúc Xắc Dựng Đứng…"}
    C2 -->|"2A · [Soi bàn đạp nam châm điện dưới chân Scarlett 🔍] Ghi hình thiết bị gian lận dướ… (đặt cờ LENS_TRICK_READ)"| S01_CLUE_HUB
    C2 -->|"2B · [Hội tụ Chiếu Bạc 💎] Để Raymond tự tin đẩy thêm toàn bộ giấy phép sòng bài của…"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · [NÚT HỘI TỤ 1 💎] Raymond Cười Ngạo Mạn: 'Ba Viên Xúc Xắc Làm Sao Nhỏ…"]
    S01_TAUNT --> S01_ROUND2_SQUEEZE
    S01_CLUE_HUB["S01_CLUE_HUB · [BẮT BÀI HỒNG NGOẠI 🔍] Tráo Lá Át Bích Thật Để Phá Hỏng Kính Áp Tròng…"]
    S01_CLUE_HUB --> C3{"LỰA CHỌN 3: Tráo Lá Át Bích Thật Để Phá Hỏn…"}
    C3 -->|"3A · [Bước chuyển kịch tính ⚡] [TUYỆT KỸ XÀO BÀI BỊT MẮT 🃏] Nghe Tiếng Gió Lá Bài Để…"| S01_BLINDFOLD_SHUFFLE
    C3 -->|"3B · [Hội tụ Ván Cược Tất Tay 💎] Thách Raymond đặt cược toàn bộ 100 triệu USD trước…"| S01_TAUNT
    S01_ROUND2_SQUEEZE["S01_ROUND2_SQUEEZE · [HIỆP PHỤ NẶN BÀI BACCARAT 🎴] Đổi Thứ Tự Rút Bài Khiến Raymond Nhận L…"]
    S01_ROUND2_SQUEEZE --> S01_PRESSURE
    S01_BLINDFOLD_SHUFFLE["S01_BLINDFOLD_SHUFFLE · [TUYỆT KỸ XÀO BÀI BỊT MẮT 🃏] Nghe Tiếng Gió Lá Bài Để Nhớ Thứ Tự Toàn…"]
    S01_BLINDFOLD_SHUFFLE --> S01_TAUNT
    S01_PRESSURE["S01_PRESSURE · [QUÂN BÀI CỦA MẸ 🀄] Raymond Đặt Chiếc Nhẫn Của Mẹ Lên Bàn & Lời Đề Ng…"]
    S01_PRESSURE --> C4{"LỰA CHỌN 4: Raymond Đặt Chiếc Nhẫn Của Mẹ L…"}
    C4 -->|"4A · [Khóa Khế Ước Tất Tay 100 Triệu Đô 🩸] Bắt Raymond đóng dấu cược giấy phép sòng…"| S03
    C4 -->|"4B · [Mở Cốc Xúc Xắc 0 Nút & Lật Royal Flush ngay 💎] Hạ màn ván bài sinh tử trước Ch… (cần cờ UV_TRAP_ARMED: đi 1A)"| S02
    S03["S03 · Đóng Dấu Cam Kết Tất Tay 100 Triệu Đô — Không Chấp Nhận Bất Kỳ Lời Kh…"]
    S03 --> S03_PALM_SHOCKWAVE
    S02["S02 · [NÚT HỘI TỤ 2 💎] Chưởng Lực Chấn Vỡ Xúc Xắc Thành 'Hai Nút' & Bộ Bài…"]
    S02 --> C5{"LỰA CHỌN 5: Chưởng Lực Chấn Vỡ Xúc Xắc Thàn…"}
    C5 -->|"5A · [Tiếp tục ▶] Raymond đòi kiểm tra lại bài (cần cờ LENS_TRICK_READ: đi 2A)"| S02_LENS_STRIP
    C5 -->|"5B · [Chỉ thu 100 triệu USD phỉnh vàng rồi rời bàn ⚡] Cầm tiền thắng cược mà chưa ph… (khi CHƯA có cờ LENS_TRICK_READ (2A))"| END_BITTERSWEET
    S03_PALM_SHOCKWAVE["S03_PALM_SHOCKWAVE · [CHƯỞNG LỰC ÁM KÌNH ✋] Truyền Chấn Động Qua Mặt Bàn Nỉ Xanh Tách Đôi…"]
    S03_PALM_SHOCKWAVE --> C6{"LỰA CHỌN 6: Truyền Chấn Động Qua Mặt Bàn Nỉ…"}
    C6 -->|"6A · [Mở Cốc Vàng: Xúc Xắc Vỡ Đôi 0 Nút + Lật Royal Flush 💎] Vỗ bàn chấn vỡ viên xúc… (cần cờ UV_TRAP_ARMED: đi 1A)"| S02
    C6 -->|"6B · [Lật ngửa gầm bàn lôi cuộn nam châm điện của Scarlett ra 🔥] Đập nát bộ điều khi… (cần cờ UV_TRAP_ARMED: đi 1A)"| END_REDEEM
    C6 -->|"6C · [Mở cốc nhẹ tay không dùng nội lực ⛓️] Nhấc cốc bình thường để 3 viên xúc xắc r… (khi CHƯA có cờ UV_TRAP_ARMED (1A))"| END_KARMA
    S02_LENS_STRIP["S02_LENS_STRIP · [BÓC TRẦN KÍNH ÁP TRÒNG HỒNG NGOẠI 👁️] Chiếu Đèn Phân Cực Làm Lộ Cặp…"]
    S02_LENS_STRIP --> C7{"LỰA CHỌN 7: Chiếu Đèn Phân Cực Làm Lộ Cặp K…"}
    C7 -->|"7A · [Bật Đèn Cực Tím UV & Lột trần Kính hồng ngoại + Nam châm điện 💎] Vạch mặt toàn… (cần cờ LENS_TRICK_READ: đi 2A)"| S04_BROADCAST
    C7 -->|"7B · [Chỉ thu 100 triệu USD phỉnh vàng rồi rời bàn ⚡] Cầm tiền thắng cược mà chưa ph…"| END_BITTERSWEET
    S04_BROADCAST["S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Đèn Cực Tím Bật Sáng Phơi Bày Mực Dạ Quang Trên Bộ B…"]
    S04_BROADCAST --> C8{"LỰA CHỌN 8: Đèn Cực Tím Bật Sáng Phơi Bày M…"}
    C8 -->|"8A · [KẾT CỤC 1 — ĐĂNG QUANG NỮ THẦN BÀI MACAU 👑] Tiếp quản toàn bộ chuỗi Sòng bài H…"| END_TRUE_SUPREME
    C8 -->|"8B · [Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🦢 KẾT CỤC 5 (SOVEREIGN GAMBLER LEGEND): Đ…"| END_TRUE_CHARITY
    END_BITTERSWEET(["BITTERSWEET ENDING · Thắng 100 Triệu Đô Nhưng Chưa Bật Đèn UV Bắt Bài Bịp (- Tua Lại)"])
    END_REDEEM(["REDEMPTION ENDING · Lật Khăn Trải Bàn Phơi Bày Cuộn Nam Châm Điện Dưới Chân Scarlett (- N…"])
    END_KARMA(["BAD ENDING (KARMA) · Thua Ván Xúc Xắc Vì Chưa Dùng Tuyệt Kỹ Chồng Tầng & Thức Tỉnh (- Tua…"])
    END_TRUE_SUPREME(["TRUE ENDING · Nữ Hoàng Sòng Bài Macau & Huyền Thoại Xúc Xắc Không Điểm"])
    END_TRUE_CHARITY(["SPECIAL ENDING · Đốt Hủy Bộ Bài Bịp & Lập Quỹ Từ Thiện 100 Triệu Đô"])
```

### Tuyến nhân vật
* **Vera:** Nữ Thần Bài Macau Tuyệt Kỹ Thính Âm / Nữ chính
* **Raymond:** Vua Bài Bịp Dùng Nam Châm Điện & Kính Hồng Ngoại
* **Scarlett:** Ả hồ ly chia bài mồi thông đồng bấm nút từ trường dưới bàn
* **Commissioner Ho:** Chủ Tịch Ủy Ban Giám Sát Sòng Bài Macau

**Chủ đề:** Mọi mánh khóe công nghệ gian lận trên chiếu bạc đều trở thành trò trẻ con trước tuyệt kỹ chân truyền và tâm lý chiến đỉnh cao

---

### S01 · Tiếng Rung Thủy Ngân Trong Cốc Xúc Xắc Vàng & Đôi Mắt Đeo Kính Áp Tròng Nhìn Bài · 32s

*🎬 HỒI I — MỞ MÀN: Phòng VIP Sòng bài Macau · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Trên bàn cược 100 triệu USD, Scarlett lắc cốc xúc xắc vàng rồi đặt mạnh xuống mặt bàn nỉ, còn Raymond cười ngạo mạn cược 'Nhất-Nhất-Nhất (3 nút nhỏ nhất)' ép Vera phải đoán nhỏ hơn 3 nút — một điều tưởng chừng bất khả thi với 3 viên xúc xắc! Nhưng đôi tai của Vera nghe rõ tiếng nam châm điện dưới gầm bàn vừa hút 3 viên xúc xắc ngậm thủy ngân về mặt 1 chấm!

**S01_A** (5s) — Toàn cảnh bàn cược VIP Macau: tháp phỉnh vàng 100 triệu USD chất cao giữa bàn. Cắt Hard Cut cận cảnh: Vera (môi khép) khẽ nghiêng tai lắng nghe âm thanh lăn nặng đục của 3 viên xúc xắc bên trong chiếc cốc vàng đậy kín.

**DẪN CHUYỆN - VERA (VO):** "Một trăm triệu đô. Ba viên xúc xắc. Và một cục nam châm dưới gầm bàn."

**S01_B** (12s) — Raymond (SCREEN-LEFT) đẩy toàn bộ tháp phỉnh 100 triệu USD và bản khế ước 'MACAU CASINO LICENSE STAKE $100M' ra giữa bàn bên cạnh Scarlett (SCREEN-RIGHT). Cắt Hard Cut cận cảnh đôi mắt ánh lên vệt tím nhẹ (do đeo kính áp tròng hồng ngoại) của Raymond.

**RAYMOND (CƯỜI LỚN):** "Cốc của tôi vừa lắc ra ba con một—tổng cộng ba nút! Trừ phi cô lắc ba viên xúc xắc mà ra điểm NHỎ HƠN BA, không thì sòng bài của cô thuộc về tôi!"

**S01_C** (6s) — Vera (môi khép) khẽ nghiêng đầu về phía chiếc cốc vàng, lắng nghe tiếng rung nặng đục bên trong.

**S01_D** (9s) — Scarlett giữ chiếc cốc vàng trên mặt nỉ, mũi chân khẽ dịch dưới gầm bàn.

**SCARLETT (ẤN CỐC XUỐNG, NGỌT NGÀO):** "Mẹ cô cũng từng ngồi đúng chiếc ghế đó, cô Lam. Bà ấy cũng thua ở chính bàn này."

**[LỰA CHỌN 1]**
* **1A ([Vận lực lắc Xúc Xắc Chồng Tầng & Cài đèn UV trần 🔍] Lắc 3 viên xúc xắc chồng lên nhau & bật sẵn đèn cực tím (`uv_trap_armed=true`))** → `S01_INSPECT` *(đặt cờ UV_TRAP_ARMED)*
* **1B ([Đấu trực diện sang bàn Poker] Chấp nhận bước vào ván cược tất tay All-In với Raymond)** → `S01_TAUNT`

### S01_INSPECT · [TRỤC THẦN BÀI 🔍] Tuyệt Kỹ Lắc Xúc Xắc Dựng Đứng 3 Tầng & Kính Phân Cực Soi Mực Dạ Quang! · 30s

*🔍 HỒI II.A: Từ `S01`*

> Vera cầm cốc xúc xắc vàng lắc trên không trung với tốc độ chóng mặt khiến 3 viên xúc xắc xếp chồng thẳng đứng lên nhau (1-1-1) và tạo một vết rạn vi mô ở viên trên cùng. Đồng thời, cô kết nối bộ điều khiển đèn cực tím (UV Blacklight) trên trần phòng VIP để chuẩn bị phơi bày lớp mực hồng ngoại trên lưng bộ bài Poker!

**S01_INSPECT_A** (8s) — Vera (môi khép) tung chiếc cốc vàng xoay hình số 8 trên không trung bằng kỹ thuật cổ tay thần sầu. Cắt Hard Cut góc nhìn xuyên thấu cực cận (Góc 2): 3 viên xúc xắc bên trong cốc dựng đứng chồng khít lên nhau thành một cột thẳng đứng. Cắt Hard Cut góc 3: Vera đặt cốc xuống bàn, ngón tay cái đeo nhẫn ngọc chạm nhẹ vào mép cốc tạo lực nén sẵn sàng chấn vỡ viên trên cùng khi mở nắp!

**DẪN CHUYỆN - VERA (VO):** "Ba viên xúc xắc chồng thành một cột. Một chưởng có thể tách đôi viên trên cùng."

**S01_INSPECT_B** (10s) — Máy trôi quanh bàn nỉ xanh khi chiếc cốc vàng xoay tít trong tay Vera giữa ánh đèn phòng VIP.

**S01_INSPECT_C** (12s) — Scarlett nhìn chằm chằm cổ tay Vera, ngón chân vô thức tìm công tắc dưới gầm bàn.

**SCARLETT (THÌ THẦM, NỂ PHỤC):** "Chỉ một người từng lắc cốc như thế. Họ bảo tôi bà ấy chết rồi."

**[LỰA CHỌN 2]**
* **2A ([Soi bàn đạp nam châm điện dưới chân Scarlett 🔍] Ghi hình thiết bị gian lận dưới gầm bàn bằng camera an ninh)** → `S01_CLUE_HUB` *(đặt cờ LENS_TRICK_READ)*
* **2B ([Hội tụ Chiếu Bạc 💎] Để Raymond tự tin đẩy thêm toàn bộ giấy phép sòng bài của hắn vào cược)** → `S01_TAUNT`

### S01_TAUNT · [NÚT HỘI TỤ 1 💎] Raymond Cười Ngạo Mạn: 'Ba Viên Xúc Xắc Làm Sao Nhỏ Hơn Ba Nút Được?!' · 33s

*💎 HỒI II.B [NÚT HỘI TỤ 1]: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`, `S01_BLINDFOLD_SHUFFLE`*

> Tin rằng theo toán học 3 viên xúc xắc tối thiểu phải là 1+1+1 = 3 nút và bộ bài trên tay Vera chỉ là bài rác qua kính áp tròng của hắn, Raymond đẩy toàn bộ 100 triệu USD phỉnh vàng ra giữa bàn hô lớn: 'Tất tay (All-In)!'

**S01_TAUNT_A** (12s) — Raymond dùng hai tay đẩy toàn bộ tháp phỉnh vàng 100 triệu USD vào tâm bàn cược. Cắt Hard Cut cận cảnh Raymond cười lớn chế giễu Vera.

**RAYMOND (CƯỜI NGẠO NGHỄ):** "Tố tất tay—một trăm triệu đô la! Ba viên xúc xắc không bao giờ nhỏ hơn ba nút được, còn bài trên tay cô chỉ là một đống rác!"

**S01_TAUNT_B** (11s) — Scarlett vươn tay định mở cốc xúc xắc và thu dọn phỉnh về phía Raymond. Cắt Hard Cut cận cảnh Scarlett cười đắc ý.

**SCARLETT (ĐẮC THẮNG):** "Mở cốc ra và giao nộp giấy phép sòng bài đi tiểu thư họ Lâm!"

**S01_TAUNT_C** (10s) — Toàn cảnh tháp phỉnh vàng trăm triệu đô bị đẩy ra giữa bàn, ánh vàng phản chiếu lên mọi gương mặt.

*[Tiếp tục ▶] Hiệp phụ nặn bài → `S01_ROUND2_SQUEEZE`*

### S01_CLUE_HUB · [BẮT BÀI HỒNG NGOẠI 🔍] Tráo Lá Át Bích Thật Để Phá Hỏng Kính Áp Tròng Nhìn Bài Của Raymond · 32s

*🔍 HỒI II.A2: Từ `S01_INSPECT`*

> Biết Raymond nhìn bài qua ký hiệu mực hồng ngoại sau lưng lá bài, Vera dùng kỹ thuật chia bài đáy (Bottom Deal) lật ngược ánh phản quang khiến Raymond tưởng Vera đang cầm bài lẻ (Bust) trong khi thực chất cô đang nắm giữ sảnh Rồng Royal Flush Bích!

**S01_CLUE_HUB_A** (12s) — Vera (môi khép) biểu diễn kỹ thuật chẻ bài một tay điêu luyện. Cắt Hard Cut cực cận lá Át Bích và K Bích tạo thành bộ Royal Flush đã nằm gọn trong tầm kiểm soát.

**DẪN CHUYỆN - VERA (VO):** "Hắn dựa dẫm vào ký hiệu hồng ngoại sau lưng lá bài—vậy tôi sẽ cho đôi mắt của hắn nhìn thấy ảo ảnh trong khi nắm chặt bộ Thùng Phá Sảnh!"

**S01_CLUE_HUB_B** (8s) — Trong tròng mắt Raymond, kính áp tròng ánh tím lóe lên khi hắn liếc qua lưng lá bài.

**S01_CLUE_HUB_C** (12s) — Raymond gõ ngón tay lên hai lá bài úp của Vera, như đã đọc được chúng.

**RAYMOND (NGẢ NGƯỜI, CHẮC THẮNG):** "Bài xấu rồi, cô Lam. Mẹ cô cũng toàn bỏ bài quá muộn."

**[LỰA CHỌN 3]**
* **3A ([Bước chuyển kịch tính ⚡] [TUYỆT KỸ XÀO BÀI BỊT MẮT 🃏] Nghe Tiếng Gió Lá Bài Để Nhớ Thứ Tự Toàn Bộ 52 Lá!)** → `S01_BLINDFOLD_SHUFFLE`
* **3B ([Hội tụ Ván Cược Tất Tay 💎] Thách Raymond đặt cược toàn bộ 100 triệu USD trước khi mở cốc)** → `S01_TAUNT`

### S01_ROUND2_SQUEEZE · [HIỆP PHỤ NẶN BÀI BACCARAT 🎴] Đổi Thứ Tự Rút Bài Khiến Raymond Nhận Lá Bù Nhìn! · 32s

*🎴 HỒI II.C: Từ `S01_TAUNT`*

> Để buộc Vera phải rút lá bài xấu mà Scarlett đã xếp sẵn ở đầu hộp, Raymond giả vờ nhường quyền rút bài trước. Vera lập tức chọn 'Không rút (Stand)' khiến chính Raymond phải bốc lá bài rác đó về tay hắn!

**S01_ROUND2_SQUEEZE_A** (12s) — Vera gõ nhẹ hai ngón tay lên mặt nỉ xanh từ chối rút lá bài mồi của Scarlett. Cắt Hard Cut cực cận: theo luật bàn cược, Raymond buộc phải rút lá bài đầu hộp về phía mình, làm đảo lộn thứ tự chia bài của Scarlett!

**VERA (CƯỜI LẠNH):** "Tôi dừng rút ở lượt này đấy Raymond—nên lá bài nào Scarlett xếp sẵn cho tôi cũng sẽ bay thẳng về tay ANH!"

**S01_ROUND2_SQUEEZE_A2** (8s) — Vera mỉm cười khi thứ tự chia bài của Scarlett bị đảo lộn.

**S01_ROUND2_SQUEEZE_B** (12s) — Raymond nhìn lá bài vừa rút, cơ hàm giật nhẹ, rồi cười lớn hơn cần thiết.

**RAYMOND (GIẤU RẤT TỆ):** "Được. Một chút may mắn chẳng hại gì con gái của người đã chết."

*[Tiếp tục ▶] Raymond đặt một chiếc nhẫn lên bàn → `S01_PRESSURE`*

### S01_BLINDFOLD_SHUFFLE · [TUYỆT KỸ XÀO BÀI BỊT MẮT 🃏] Nghe Tiếng Gió Lá Bài Để Nhớ Thứ Tự Toàn Bộ 52 Lá! · 32s

*🃏 HỒI II.A3: Từ `S01_CLUE_HUB`*

> Khi Scarlett đưa bộ bài mới ra, chỉ nghe tiếng sột soạt khi Scarlett chẻ bài 3 lần, Vera đã đọc vị và nhớ chính xác vị trí của từng lá bài trong cỗ bài 52 lá!

**S01_BLINDFOLD_SHUFFLE_A** (12s) — Scarlett chẻ bộ bài 3 lượt trên mặt bàn nỉ xanh. Cắt Hard Cut cực cận: Vera khép hờ đôi mắt, lắng nghe nhịp rơi của từng lá bài để lập bản đồ vị trí cả 52 lá.

**DẪN CHUYỆN - VERA (VO):** "Ba lượt chẻ bài—chỉ cần nghe tiếng lá bài ma sát với không khí, tôi đã thuộc nằm lòng vị trí của cả năm mươi hai lá trong hộp chia bài!"

**S01_BLINDFOLD_SHUFFLE_A2** (8s) — Vera mở mắt ra khi đã nắm rõ 5 lá bài tạo thành Royal Flush nằm ở vị trí thứ 4, 8, 12, 16 và 20!

**S01_BLINDFOLD_SHUFFLE_C** (12s) — Vera bịt mắt bằng dải lụa đen, nghiêng đầu, gọi tên lá bài tiếp theo.

**VERA (BỊT MẮT, THONG THẢ):** "Bảy cơ. Rồi tới bồi. Ngón cái trái của cô chậm hơn năm ngoái đấy, Scarlett."

*[Bước vào Hiệp 2: Đấu Tâm Lý Cược Tất Tay 💎] Nhử Raymond đẩy 100 triệu USD vào bàn → `S01_TAUNT`*

### S01_PRESSURE · [QUÂN BÀI CỦA MẸ 🀄] Raymond Đặt Chiếc Nhẫn Của Mẹ Lên Bàn & Lời Đề Nghị Nửa Sòng Bài · 31s

*🀄 HỒI II.D: Từ `S01_ROUND2_SQUEEZE`*

> Raymond đặt lên bàn chiếc nhẫn ngọc thứ hai, đôi của chiếc Vera đang đeo, tháo từ tay mẹ cô đêm bà qua đời. Hắn đề nghị chia đôi sòng bài để Vera dừng ván này. Scarlett đứng sau hắn khẽ lắc đầu, lần đầu tiên để lộ cô không hoàn toàn là người của hắn.

**S01_PRESSURE_A** (8s) — Chiếc nhẫn ngọc thứ hai được đặt xuống mặt nỉ, đôi hoàn hảo với chiếc trên tay Vera.

**S01_PRESSURE_B** (11s) — Raymond đẩy chiếc nhẫn bằng một ngón tay về phía Vera. Bàn tay Vera trên bàn đột nhiên bất động.

**RAYMOND (DỊU DÀNG, TẬN HƯỞNG):** "Bà ấy đeo nó đêm bà thua. Nửa sòng bài, và tay cô vẫn sạch."

**S01_PRESSURE_C** (12s) — Vera (môi khép) nhìn qua vai Raymond, bắt gặp Scarlett khẽ lắc đầu rất nhanh.

**DẪN CHUYỆN - VERA (VO):** "Người chia bài của mẹ vừa cảnh báo tôi. Sau mười năm đứng cạnh hắn. Sao lại là lúc này?"

**[LỰA CHỌN 4]**
* **4A ([Khóa Khế Ước Tất Tay 100 Triệu Đô 🩸] Bắt Raymond đóng dấu cược giấy phép sòng bài)** → `S03`
* **4B ([Mở Cốc Xúc Xắc 0 Nút & Lật Royal Flush ngay 💎] Hạ màn ván bài sinh tử trước Chủ tịch Ho)** → `S02` *(cần cờ UV_TRAP_ARMED: đi 1A)* · khi bị khóa: Bạn chưa xếp chồng xúc xắc và bật sẵn đèn UV

### S03 · Đóng Dấu Cam Kết Tất Tay 100 Triệu Đô — Không Chấp Nhận Bất Kỳ Lời Khiếu Nại Nào! · 30s

*🩸 HỒI III: Từ `S01_PRESSURE`*

> Vera đẩy tờ khế ước sòng bài ra bắt Raymond ký cam kết 'Mở cốc định thắng thua ngay trước mặt Chủ tịch Ủy ban Giám sát Sòng bài Macau Ho'. Raymond lập tức ký tên đóng dấu đỏ đúng lúc Chủ tịch Ho bước vào phòng VIP!

**S03_A** (8s) — Raymond cười khẩy đóng mạnh con dấu lên bản khế ước cược 100 triệu USD. Cắt Hard Cut cực cận dấu đỏ trên tờ 'MACAU CASINO LICENSE STAKE $100M'. Cắt Hard Cut góc 3: Chủ tịch Ủy ban Giám sát Sòng bài Macau Ho chống gậy đầu rồng bước vào chứng giám.

**DẪN CHUYỆN - VERA (VO):** "Bản cược đã khóa sổ dưới sự chứng giám của chính Chủ tịch Ủy ban Sòng bài Ho—giờ hãy chiêm ngưỡng kỳ tích trên mặt bàn nỉ xanh!"

**S03_B** (12s) — Raymond đóng mạnh con dấu đỏ xuống khế ước, cười lớn.

**RAYMOND (ĐÓNG DẤU ĐỎ):** "Mở cốc trước mặt Trời và cả Ủy ban đi. Tôi chưa ký gì nhanh đến thế."

**S03_C** (10s) — Chủ tịch Ho bước vào phòng VIP Hoàng Gia, hai trợ lý theo sau, căn phòng lập tức im bặt.

*[Bước chuyển kịch tính ⚡] [CHƯỞNG LỰC ÁM KÌNH ✋] Truyền Chấn Động Qua Mặt Bàn Nỉ Xanh Tách Đôi Viên Xúc Xắc Trên Đỉnh! → `S03_PALM_SHOCKWAVE`*

### S02 · [NÚT HỘI TỤ 2 💎] Chưởng Lực Chấn Vỡ Xúc Xắc Thành 'Hai Nút' & Bộ Bài Royal Flush Bích Chấn Động Macau! · 32s

*💎 HỒI IV [NÚT HỘI TỤ 2]: Từ `S01_PRESSURE`, `S03_PALM_SHOCKWAVE`*

> Vera vỗ nhẹ bàn tay đeo nhẫn ngọc xuống mặt bàn nỉ rồi nhấc bổng chiếc cốc vàng lên: 2 viên xúc xắc dưới hiện mặt 1 chấm (1+1 = 2 nút), còn viên thứ 3 trên đỉnh nứt toác làm hai nửa mặt cắt trắng tinh (0 nút) — tổng cộng ĐÚNG 2 NÚT thắng 3 nút của Raymond! Chưa dừng lại ở đó, Vera lật ngửa 5 lá bài trên tay: Sảnh Rồng Thượng Đẳng 'ROYAL FLUSH SPADES' (10-J-Q-K-A Bích) đè bẹp tứ quý Át của Raymond!

**S02_A** (12s) — Vera (môi khép, ánh mắt rực sáng) vỗ lòng bàn tay xuống mặt bàn rồi hất tung chiếc cốc vàng lên không trung. Cắt Hard Cut cực cận (Góc 2): viên xúc xắc thứ 3 trên đỉnh cột tách làm hai nửa trắng trơn không có chấm (0 nút), cộng với hai viên 1 chấm bên dưới thành TỔNG 2 NÚT!

**DẪN CHUYỆN - VERA (VO):** "Xúc xắc nứt đôi là mặt trắng. Một cộng một cộng không là hai, và Royal Flush của tôi chôn Tứ Quý Át của ông."

**S02_A2** (8s) — Bàn tay Vera quét mở 5 lá bài Poker tạo thành bộ 'ROYAL FLUSH SPADES' hoàn hảo.

**S02_B** (12s) — Chủ tịch Ủy ban Sòng bài Ho vỗ tay tán thưởng nồng nhiệt trước tuyệt kỹ chấn xúc xắc chỉ có trong truyền thuyết. Cắt Hard Cut cận cảnh Chủ tịch Ho tuyên bố kết quả ván cược.

**COMMISSIONER HO (THÁN PHỤC):** "Tuyệt kỹ Chấn Xúc Xắc Không Điểm trong truyền thuyết! Hai nút thắng ba nút—Vera Lam thắng trọn bàn cược một trăm triệu đô la!"

**[LỰA CHỌN 5]**
* **5A ([Tiếp tục ▶] Raymond đòi kiểm tra lại bài)** → `S02_LENS_STRIP` *(cần cờ LENS_TRICK_READ: đi 2A)* · khi bị khóa: Bạn chưa đọc ra mánh kính áp tròng hồng ngoại
* **5B ([Chỉ thu 100 triệu USD phỉnh vàng rồi rời bàn ⚡] Cầm tiền thắng cược mà chưa phơi bày thiết bị gian lận của chúng)** → `END_BITTERSWEET` *(khi CHƯA có cờ LENS_TRICK_READ (2A))*

### S03_PALM_SHOCKWAVE · [CHƯỞNG LỰC ÁM KÌNH ✋] Truyền Chấn Động Qua Mặt Bàn Nỉ Xanh Tách Đôi Viên Xúc Xắc Trên Đỉnh! · 32s

*✋ HỒI III.B: Từ `S03`*

> Khi Raymond đặt tay lên cốc định lật tẩy, Vera đặt bàn tay đeo nhẫn ngọc lên mặt bàn cách chiếc cốc 20cm, sẵn sàng phát lực chấn động xuyên qua lớp gỗ sồi. Người chơi quyết định có đánh cược vào cú chấn này hay không.

**S03_PALM_SHOCKWAVE_A** (12s) — Bàn tay đeo nhẫn ngọc của Vera ấn dứt khoát xuống mặt bàn nỉ xanh. Cắt Hard Cut cực cận chiếc cốc vàng trên mặt nỉ, vành cốc rung nhẹ dưới sức ép từ bàn tay.

**DẪN CHUYỆN - VERA (VO):** "Một luồng chấn lực qua mặt bàn gỗ sồi có thể tách đôi viên xúc xắc theo thớ ngà—mặt cắt trắng trơn, không điểm. Nếu tay tôi đủ vững."

**S03_PALM_SHOCKWAVE_A2** (7s) — Bàn tay Vera dừng ngay trên chiếc cốc vàng trước mắt toàn bộ sòng bài.

**S03_PALM_SHOCKWAVE_D** (6s) — Mặt rượu trong ly của Chủ tịch Ho gợn thành từng vòng tròn, dù không ai chạm vào bàn.

**S03_PALM_SHOCKWAVE_C** (7s) — Chiếc nhẫn ngọc của Vera (môi khép) ấn xuống mặt nỉ xanh, sợi nỉ rung lên như mặt nước.

**[LỰA CHỌN 6]**
* **6A ([Mở Cốc Vàng: Xúc Xắc Vỡ Đôi 0 Nút + Lật Royal Flush 💎] Vỗ bàn chấn vỡ viên xúc xắc trên cùng thắng tuyệt đối 2 nút đấu 3 nút!)** → `S02` *(cần cờ UV_TRAP_ARMED: đi 1A)* · khi bị khóa: Bạn chưa xếp chồng xúc xắc và bật sẵn đèn UV
* **6B ([Lật ngửa gầm bàn lôi cuộn nam châm điện của Scarlett ra 🔥] Đập nát bộ điều khiển từ trường dưới bàn ngay lập tức)** → `END_REDEEM` *(cần cờ UV_TRAP_ARMED: đi 1A)* · khi bị khóa: Bạn chưa xếp chồng xúc xắc và bật sẵn đèn UV
* **6C ([Mở cốc nhẹ tay không dùng nội lực ⛓️] Nhấc cốc bình thường để 3 viên xúc xắc rơi xuống)** → `END_KARMA` *(khi CHƯA có cờ UV_TRAP_ARMED (1A))*

### S02_LENS_STRIP · [BÓC TRẦN KÍNH ÁP TRÒNG HỒNG NGOẠI 👁️] Chiếu Đèn Phân Cực Làm Lộ Cặp Kính Gian Lận Trong Mắt Raymond! · 31s

*👁️ HỒI IV.B: Từ `S02`*

> Raymond gào lên đòi kiểm tra lại bộ bài của Vera. Vera bật chiếc đèn soi phân cực chiếu thẳng vào mắt Raymond khiến cặp kính áp tròng lọc tia hồng ngoại màu tím trong mắt hắn phản quang sáng rực trước mặt Chủ tịch Ho!

**S02_LENS_STRIP_A** (8s) — Vera chiếu chùm sáng phân cực ngang qua gương mặt Raymond. Cắt Hard Cut cực cận: hai tròng mắt của Raymond phản xạ ánh tím đặc trưng của thấu kính nhìn xuyên mực hồng ngoại. Cắt Hard Cut góc 3: Chủ tịch Ủy ban Sòng bài Ho lập tức nhận ra trò gian lận.

**VERA (SẮC LẠNH):** "Trước khi kiểm tra bài của tôi, xin Chủ tịch Ho hãy nhìn cặp kính áp tròng hồng ngoại đang phát sáng màu tím trong mắt của Raymond kìa!"

**S02_LENS_STRIP_B** (11s) — Raymond giơ tay che mắt trước luồng đèn phân cực, gân cổ nổi lên.

**RAYMOND (CHE MẮT LẠI):** "Bỏ cái đèn đó ra! Nó là con bạc, thưa Chủ tịch, ngài biết mẹ nó là ai mà!"

**S02_LENS_STRIP_C** (12s) — Vera (môi khép) hạ đèn xuống, quay sang nhìn Scarlett đang đứng lùi dần.

**DẪN CHUYỆN - VERA (VO):** "Cô ta chia bài cho mẹ tôi mười năm. Vậy sao chân cô ta vẫn đặt trên cái công tắc đó?"

**[LỰA CHỌN 7]**
* **7A ([Bật Đèn Cực Tím UV & Lột trần Kính hồng ngoại + Nam châm điện 💎] Vạch mặt toàn bộ đồ nghề bài bịp của Raymond & Scarlett (`uv_trap_armed=true`))** → `S04_BROADCAST` *(cần cờ LENS_TRICK_READ: đi 2A)* · khi bị khóa: Bạn chưa đọc ra mánh kính áp tròng hồng ngoại
* **7B ([Chỉ thu 100 triệu USD phỉnh vàng rồi rời bàn ⚡] Cầm tiền thắng cược mà chưa phơi bày thiết bị gian lận của chúng)** → `END_BITTERSWEET`

### S04_BROADCAST · [NÚT HỘI TỤ 3 💎] Đèn Cực Tím Bật Sáng Phơi Bày Mực Dạ Quang Trên Bộ Bài & Nam Châm Điện Dưới Bàn! · 31s

*💎 HỒI V [NÚT HỘI TỤ 3]: Từ `S02_LENS_STRIP`*

> Khi Raymond định chối cãi đòi hủy ván bài, Vera bấm công tắc bật hệ thống Đèn Cực Tím (UV Blacklight) trên trần phòng VIP: toàn bộ lưng bộ bài do Scarlett tráo vào phát sáng ký hiệu hồng ngoại rực rỡ, đồng thời máy dò từ trường báo động đỏ ngay dưới mũi giày của Scarlett!

**S04_BROADCAST_A** (8s) — Đèn cực tím UV bật sáng làm lộ rõ những con số dạ quang màu hồng tím in ẩn sau lưng bộ bài của Raymond. Cắt Hard Cut cực cận (Góc 2): giọt thủy ngân chảy ra từ viên xúc xắc bịp của Raymond cùng bàn đạp nam châm dưới gầm bàn. Cắt Hard Cut góc 3: Raymond và Scarlett tái mét khi bị bắt quả tang chơi bài bịp ngay trước mặt Chủ tịch Ủy ban Sòng bài.

**DẪN CHUYỆN - VERA (VO):** "Dưới ánh đèn cực tím UV, bộ bài đánh dấu mực hồng ngoại và xúc xắc ngậm thủy ngân của các người đã hiện nguyên hình trước toàn bộ Ủy ban!"

**S04_BROADCAST_B** (12s) — Chủ tịch Ho giận dữ giậm mạnh cây gậy đầu rồng xuống sàn sòng bài. Cắt Hard Cut cận cảnh Chủ tịch Ho ra lệnh cho an ninh Macau bắt giam cả hai kẻ gian lận.

**COMMISSIONER HO (THỊNH NỘ):** "Dám dùng nam châm điện và kính hồng ngoại chơi bịp tại Macau ư?! Tước toàn bộ giấy phép sòng bài của Raymond giao cho Vera và bắt giam cả hai!"

**S04_BROADCAST_C** (11s) — Scarlett tháo công tắc giấu trong giày, đặt lên bàn trước mặt Vera, không nói thêm gì nữa.

**SCARLETT (ĐƯA CÔNG TẮC RA):** "Mẹ cô đã xóa nợ cho tôi đêm bà mất. Từ đó tôi trả nợ cho hắn."

**[LỰA CHỌN 8]**
* **8A ([KẾT CỤC 1 — ĐĂNG QUANG NỮ THẦN BÀI MACAU 👑] Tiếp quản toàn bộ chuỗi Sòng bài Hoàng Gia & 100 triệu USD)** → `END_TRUE_SUPREME`
* **8B ([Nhánh Kết Cục Mở Rộng 🌟] Trải nghiệm 🦢 KẾT CỤC 5 (SOVEREIGN GAMBLER LEGEND): Đốt Hủy Bộ Bài Bịp & Lập Quỹ Từ Thiện 100 Triệu Đô)** → `END_TRUE_CHARITY`

---

### HỆ THỐNG KẾT CỤC

#### END_BITTERSWEET · BITTERSWEET ENDING – Thắng 100 Triệu Đô Nhưng Chưa Bật Đèn UV Bắt Bài Bịp (-> Tua Lại) *(Bittersweet)*

Vera thắng 100 triệu USD nhưng Raymond vẫn giữ được giấy phép sòng bài của hắn vì chưa bật đèn UV vạch trần thiết bị gian lận. Hãy tua lại để tước sạch cơ nghiệp của hắn!

**END_BITTERSWEET_Z** (8s) — Raymond khoác áo, kẹp hộp giấy phép dưới tay, bước ra cửa phòng VIP.

**RAYMOND (KHOÁC ÁO VÀO):** "Giữ tiền đi, nhóc. Mọi bàn khác trong thành phố này vẫn là của tôi."

**END_BITTERSWEET_A** (12s) — Vera (môi khép) nhìn công tắc đèn cực tím UV. Cắt Hard Cut ánh mắt sắc bén mời người chơi tua lại.

**DẪN CHUYỆN - VERA (VO):** "Một kẻ chơi bài bịp không xứng đáng giữ giấy phép sòng bài! Hãy tua lại và bật đèn cực tím UV lên ngay!"

*Sau kết cục: [⏪ Tua lại bật Đèn UV lột trần trò bịp của Raymond] Chuyển sang S04_BROADCAST → `S04_BROADCAST` · [⏪ Quay lại tìm bằng chứng còn thiếu] Về S01_CLUE_HUB → `S01_CLUE_HUB` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Lật Khăn Trải Bàn Phơi Bày Cuộn Nam Châm Điện Dưới Chân Scarlett (-> Nối Tiếp S02) *(Redemption)*

Vera giật phắt tấm khăn nhung phủ chân bàn lên, để lộ cuộn nam châm điện công suất lớn đang gắn ngay dưới vị trí đặt cốc của Scarlett!

**END_REDEEM_Z** (7s) — Mũi giày của Scarlett khựng lại trên bàn đạp giấu dưới khăn nhung ngay khi bàn tay Vera nắm mép khăn.

**END_REDEEM_A** (12s) — Vera kéo tung rèm nhung che gầm bàn trước mặt Chủ tịch Ho. Cắt Hard Cut cực cận bộ kích từ trường gắn dưới mặt bàn.

**VERA (LẠNH LÙNG):** "Xin Chủ tịch Ho hãy nhìn xuống dưới gầm bàn—một cuộn nam châm điện nối thẳng vào gót giày của Scarlett!"

*Sau kết cục: [⚡ Nối tiếp Màn Mở Cốc Xúc Xắc Vỡ Không Điểm] Chuyển sang S02 → `S02` · [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Thua Ván Xúc Xắc Vì Chưa Dùng Tuyệt Kỹ Chồng Tầng & Thức Tỉnh (-> Tua Về S01_INSPECT) *(Karma)*

Vì chưa lắc xúc xắc chồng tầng để chấn vỡ viên thứ ba, tổng điểm 3 viên xúc xắc không thể nhỏ hơn 3 nút của Raymond. Vera bừng tỉnh quay ngược về 3 phút trước để thi triển tuyệt kỹ lắc cốc chồng tầng ngay!

**END_KARMA_Z** (9s) — Raymond vơ cả tháp phỉnh vàng về phía mình, cười to.

**RAYMOND (VƠ PHỈNH VỀ):** "Ba viên, ba nút, cả sòng bài của cô. Gửi lời chào của tôi tới mẹ cô nhé."

**END_KARMA_A** (12s) — Vera (môi khép) nắm chặt chiếc cốc vàng khi thời gian quay lại đầu ván cược. Cắt Hard Cut đôi mắt sắc lẹm quyết tâm dùng tuyệt kỹ.

**DẪN CHUYỆN - VERA (VO):** "Muốn thắng được ba con một, một viên xúc xắc phải vỡ thành không điểm! Quay lại ba phút trước—lắc xúc xắc chồng tầng và bật đèn UV ngay!"

*Sau kết cục: [⏪ Thức tỉnh 3 phút trước — Lắc Xúc Xắc Chồng Tầng & Cài đèn UV] Quay về S01_INSPECT → `S01_INSPECT` · [🔄 Chơi lại từ đầu S01] → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Nữ Hoàng Sòng Bài Macau & Huyền Thoại Xúc Xắc Không Điểm *(True)*

Giữa phòng VIP rực rỡ ánh vàng của Macau, Vera Lam khoác chiếc áo choàng đỏ quyền lực ngồi ở vị trí Chủ tịch Sòng bài Hoàng Gia, tay xoay nhẹ chiếc nhẫn ngọc bên tháp phỉnh 100 triệu USD.

**END_TRUE_SUPREME_Z** (11s) — Chủ tịch Ho đặt giấy phép sòng bài lên bàn trước mặt Vera, khẽ cúi đầu.

**COMMISSIONER HO (CÚI ĐẦU):** "Giấy phép Grand Lisboa trở về nhà họ Lam. Macau nợ mẹ cô một lời xin lỗi."

**END_TRUE_SUPREME_A** (13s) — Góc máy thấp tôn vinh Vera Lam ngồi uy quyền trước núi phỉnh vàng 100 triệu USD. Cắt Hard Cut cực cận: Vera búng nhẹ lá Át Bích bay thẳng về phía ống kính với ánh mắt sắc lạnh.

**DẪN CHUYỆN - VERA (VO):** "Ở Macau này, trò bịp bợm chỉ đưa ngươi vào khám—chỉ có bản lĩnh thực thụ mới làm chủ cả sòng bài!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Trải nghiệm lại ván bài sinh tử từ Hồi I → `S01`*

#### END_TRUE_CHARITY · SPECIAL ENDING – Đốt Hủy Bộ Bài Bịp & Lập Quỹ Từ Thiện 100 Triệu Đô *(Kết phụ)*

Vera thu hồi giấy phép sòng bài gia tộc, tuyên bố quyên góp toàn bộ 100 triệu USD tiền thắng cược của Raymond vào Quỹ Giáo Dục Macau và vĩnh viễn xóa sổ các sòng bạc gian lận.

**END_TRUE_CHARITY_Z** (7s) — Vera thả cỗ bài đánh dấu vào lò than đồng, từng lá cong lại, ánh lửa hắt lên gương mặt bình thản.

**END_TRUE_CHARITY_A** (11s) — Vera đứng trên ban công tầng thượng nhìn ra bến cảng Macau rực sáng ánh đèn. Cắt Hard Cut cận cảnh nụ cười tự tại của Nữ Thần Bài Macau.

**DẪN CHUYỆN - VERA (VO):** "Một Thần Bài chân chính không bao giờ để lòng tham làm chủ chiếu bạc—một trăm triệu đô của Raymond giờ sẽ dựng xây trường học khắp Macau!"

*Sau kết cục: [Chơi lại từ đầu 🔄] Quay về Hồi I → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

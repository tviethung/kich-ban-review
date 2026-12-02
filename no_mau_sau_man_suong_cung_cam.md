# KỊCH BẢN PHÂN NHÁNH — NỢ MÁU SAU MÀN SƯƠNG CUNG CẤM

> Chuyển 1:1 từ `C:\Users\dan-ryu\phanh.kich ban fmv game\Nợ Máu Sau Màn Sương Cung Cấm (Bản.txt` (tiêu đề đầy đủ: "Nợ Máu Sau Màn Sương Cung Cấm (Bản hoàn chỉnh: Hung thủ là cha của Tiêu Dực — Tiêu Dực đồng hành phơi bày sự thật — Tề Minh giữ kẽ hở sổ trực & trao chứng cứ then chốt)") sang khung Mức 1. Không thêm cảnh, lựa chọn, cờ hay kết. Mục nào bản gốc chưa có ghi "(bản gốc chưa ghi)". Lựa chọn đánh số lại theo toàn truyện (LỰA CHỌN 1–3); tên kết cục lấy từ ID `END_*` của bản gốc.

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi) · bối cảnh cổ trang cung đình, tên nhân vật Hán-Việt |
| Thể loại · cơ chế | Bản hoàn chỉnh: Hung thủ là cha của Tiêu Dực — Tiêu Dực đồng hành phơi bày sự thật — Tề Minh giữ kẽ hở sổ trực & trao chứng cứ then chốt · Mở đầu / Tóm tắt: Sau biến cố khiến cha mẹ bị vu oan và sát hại năm xưa, Vân Chi — cô gái thông minh, xinh đẹp và kiên cường — tự dàn dựng thân phận để bước vào hành lang cung cấm, tiếp cận Tiêu Dực (vị đại thần quyền lực nắm hồ sơ cũ) và Tề Minh (cận thần/thị vệ từng trực đêm năm ấy). Nhờ kẽ hở về sổ trực và mảnh thẻ bài chứng cứ do Tề Minh cung cấp, Vân Chi từng bước lần ra sự thật đằng sau bản án oan khuất. · Twist cốt lõi: Kẻ trực tiếp ra tay/ra lệnh hại chết cha mẹ Vân Chi không phải kẻ bị đổ tội năm xưa mà chính là cha của Tiêu Dực — người từng dùng quyền thế dòng họ để dàn xếp án oan và bưng bít hồ sơ; khi sự thật phơi bày trước rạng sáng, Tiêu Dực chọn vượt qua ranh giới huyết thống để cùng Vân Chi đưa tội ác của phụ thân ra ánh sáng công lý. |
| Chế độ trạng thái | `free` (bản gốc không có cờ) |
| Bối cảnh chính | A: Hành lang cung cấm lúc nửa đêm, bàn nhỏ đặt hồ sơ cũ và chiếc trâm cài (S01–S02) · B: Bậc thềm hành lang nhìn ra sân cung lúc rạng sáng → ánh sáng đầu ngày (S03–S04) |
| Nhân vật | `van_chi` Vân Chi (nữ chính) · `tieu_duc` Tiêu Dực (đại thần quyền lực, con trai kẻ thủ ác) · `te_minh` Tề Minh (cận thần / thị vệ nắm kẽ hở quá khứ) |
| Cờ | Chưa có (bản gốc không có cờ; trạng thái chỉ ghi ở các dòng "Trạng thái & cách ghép clip") |
| Kết cục | `END_DONG_HANH_PHOI_BAY` (chọn 3A; bản gốc chưa ghi loại) · `END_CONG_LY_RANG_SANG` (chọn 3B; bản gốc chưa ghi loại) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Hành lang cung cấm nửa đêm · Tề Minh chỉ ra kẽ hở sổ trực và mật đạo trước giờ Hợi"] --> C1{"LỰA CHỌN 1: Hướng điều tra?"}
    C1 -->|"1A · Truy dấu vết mật đạo cùng Tề Minh"| S2A["S02_A · A: Tề Minh hé lộ dấu vết liên quan phủ phụ thân Tiêu Dực"]
    C1 -->|"1B · Ép Tiêu Dực giải trình về sổ trực"| S2B["S02_B · A: Tiêu Dực xem sổ trực · Tề Minh quan sát"]
    S2A --> S2["S02 · A: Tề Minh trao mảnh thẻ bài · dấu triện khớp phụ thân Tiêu Dực · Vân Chi kết luận"]
    S2B --> S2
    S2 --> C2{"LỰA CHỌN 2: Cầm chứng cứ thế nào?"}
    C2 -->|"2A · Ra bậc thềm đối diện án lệnh cùng Tề Minh"| S3A["S03_A · B: Bậc thềm rạng sáng · sự thật cha Tiêu Dực là hung thủ được khẳng định"]
    C2 -->|"2B · Cho Tiêu Dực thời gian đối mặt sự thật"| S3B["S03_B · B: Bậc thềm rạng sáng · Tiêu Dực đứng trước lựa chọn lớn nhất đời"]
    S3A --> S3["S03 · B: Rạng sáng · thẻ bài, hồ sơ, trâm xác nhận tội ác · Tiêu Dực không bao che"]
    S3B --> S3
    S3 --> C3{"LỰA CHỌN 3: Phơi bày cùng ai?"}
    C3 -->|"3A · Đồng hành cùng Tiêu Dực phơi bày công khai"| S4A["S04_A · B: Ánh sáng đầu ngày · Vân Chi và Tiêu Dực đứng vững dưới nắng sớm"]
    C3 -->|"3B · Tự khép nợ máu với lời làm chứng của Tề Minh"| S4B["S04_B · B: Ánh sáng đầu ngày · Vân Chi đứng hiên ngang giữa sân cung"]
    S4A --> S4["S04 · B: Ánh sáng đầu ngày trên bậc thềm · dáng đứng và ánh mắt kiên cường của Vân Chi"]
    S4B --> S4
    S4 --> K{"Kiểm tra: đi 3A hay 3B?"}
    K -->|"Đi 3A"| E_A(["ENDING 1 · Đồng Hành Phơi Bày"])
    K -->|"Đi 3B"| E_B(["ENDING 2 · Công Lý Rạng Sáng"])
```

### Tuyến nhân vật
* **Vân Chi (Nữ chính):** Cổ phục lụa đỏ son/đỏ thắm kết hợp lớp áo sẫm màu tinh tế, trâm cài tóc bạc/kim loại thanh mảnh, vẻ đẹp sắc sảo, kiêu kỳ nhưng ánh mắt luôn tỉnh táo, kiên cường và đong đầy quyết tâm báo thù.
* **Tiêu Dực (Đại thần quyền lực — Con trai kẻ thủ ác):** Cổ phục cung đình tông tím than/đen sẫm thêu chỉ bạc, đai ngọc trầm mặc, phong thái điềm đạm, sắc bén nhưng khi đối diện sự thật về cha mình lại lộ rõ sự chấn động, dằn vặt rồi đưa ra lựa chọn dứt khoát.
* **Tề Minh (Cận thần / Thị vệ nắm kẽ hở quá khứ):** Cổ phục thị vệ/cận thần tông xám khói/đen đậm gọn gàng, dáng đứng kín kẽ, ánh mắt mang nỗi dằn vặt của người từng giữ bí mật đêm xảy ra biến cố và quyết định trao lại mảnh chứng cứ đúng thời điểm.

**Prompt AI · Anchor:** Ancient East Asian imperial palace corridor and stone steps from misty midnight to pale early morning light, dark wooden pillars, glowing warm amber paper lanterns, low wooden table with old case file, hairpin and secret token, misty courtyard outside, warm lantern gold against cool misty blue-grey and pale morning light, striking crimson-black-indigo-charcoal palette, dramatic historical revenge FMV style, three consistent characters: intelligent striking woman in crimson-red silk robe with dark trim and silver hairpin with resolute gaze, calm official in dark indigo-black robe showing dawning shock and resolve over his father's crime, stoic guard in dark charcoal attire holding evidence token.

---

### S01 · Hành lang cung cấm lúc nửa đêm — Tề Minh gieo kẽ hở sổ trực (25s)
**Bối cảnh & neo không gian:** Hành lang cung điện gỗ cổ phủ sương đêm có cột son/gỗ sẫm, đèn lồng vàng ấm treo dọc lối đi, bàn nhỏ đặt hồ sơ cũ và chiếc trâm cài, cửa cung mở ra sân đêm mờ sương.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng trầm hòa sắc sương đêm xanh xám; sắc đỏ nổi bật của Vân Chi tương phản rõ rệt giữa không gian cung đình trầm tối.

**Shot & góc quay:**

Shot 1 (6s · Toàn cảnh): Hành lang cung cấm lúc nửa đêm; Vân Chi đứng gần bàn nhỏ, Tiêu Dực đứng đối diện, Tề Minh đứng gần cột gỗ nhưng chủ động bước nửa nhịp lên phía bàn.

Shot 2 (7s · Trung cảnh): Tề Minh liếc nhìn cuốn hồ sơ cũ rồi nhìn Vân Chi, chỉ ra chi tiết thời gian trên bản án không khớp với sổ trực đêm năm xưa.

Shot 3 (6s · Cận cảnh): Cuốn hồ sơ cũ và chiếc trâm cài đặt trên bàn gỗ dưới ánh đèn lồng vàng ấm.

Shot 4 (6s · Cận mặt & thoại):

**Tề Minh:** "Bản án ghi giờ án mạng là canh ba... nhưng sổ trực đêm ấy lại có người mở mật đạo trước giờ Hợi."

**Vân Chi:** "Vậy kẻ mở mật đạo đêm đó... chính là người đã sắp đặt toàn bộ ván cờ này."

**[LỰA CHỌN 1: Hướng điều tra?]** *(bản gốc: "Lựa chọn & luồng rẽ nhánh sang S02")*
* **1A** · Nhánh Truy Theo Dấu Vết Mật Đạo Cùng Tề Minh: Vân Chi nắm lấy chi tiết sổ trực mà Tề Minh vừa mở ra, ép làm rõ ai là người nắm quyền mở cửa đêm đó. → `S02_A`
  *Trạng thái & cách ghép clip:* Tề Minh chuyển từ người đứng ngoài thành mắt xích cung cấp thông tin trực tiếp.
* **1B** · Nhánh Ép Tiêu Dực Giải Trình Về Sổ Trực: Vân Chi quay sang Tiêu Dực, đặt câu hỏi trực diện về sự sai lệch giữa hồ sơ và sổ trực năm xưa. → `S02_B`
  *Trạng thái & cách ghép clip:* Đẩy Tiêu Dực vào thế phải đối mặt với kẽ hở mà Tề Minh vừa phơi bày.

**Prompt AI · S01:** Wide shot of misty midnight palace corridor with crimson-robed woman near low table, dark indigo official watching sharply and charcoal guard stepping forward to point out ledger discrepancy, medium shot of tense investigation.

### S02_A · Nhánh 1A — Cảnh tiếp theo
**Cảnh tiếp theo (S02_A):** Vẫn tại hành lang cung cấm, Tề Minh hé lộ thêm dấu vết liên quan tới phủ của phụ thân Tiêu Dực; sắc mặt Tiêu Dực chùng xuống.

→ `S02`.

### S02_B · Nhánh 1B — Cảnh tiếp theo
**Cảnh tiếp theo (S02_B):** Vẫn tại hành lang cung cấm, Tiêu Dực nhíu mày xem xét chi tiết sổ trực; Tề Minh lặng lẽ quan sát phản ứng của cấp trên.

→ `S02`.

### S02 · Bên bàn hồ sơ giữa sương đêm — Tề Minh trao mảnh chứng cứ then chốt (25s)
**Bối cảnh & neo không gian:** Giữ nguyên bàn nhỏ đặt hồ sơ cũ và chiếc trâm cài, cột gỗ sẫm, đèn lồng vàng ấm và sân cung sương đêm phía sau.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng ấm chiếu rõ nét mặt kiên cường của Vân Chi, sự thận trọng của Tiêu Dực và nỗi dằn vặt của Tề Minh.

**Shot & góc quay:**

Shot 1 (7s · Trung cảnh): Tề Minh rút từ tay áo ra một mảnh thẻ bài/ghi chép cũ đã được giữ kín bao lâu nay, đặt lên bàn trước mặt Vân Chi và Tiêu Dực.

Shot 2 (6s · Cận cảnh): Dấu triện và nét chữ trên mảnh thẻ bài khớp hoàn toàn với chiếc trâm và dấu ấn của phụ thân Tiêu Dực.

Shot 3 (6s · Trung cảnh): Tiêu Dực sững người khi nhận ra nét bút của cha mình, còn Vân Chi giữ ánh mắt sắc bén, kiên định.

Shot 4 (6s · Cận mặt & thoại):

**Tề Minh:** "Năm xưa ta giữ mảnh thẻ này vì không dám tin... nhưng hôm nay, nó phải thuộc về người đi tìm sự thật."

**Vân Chi:** "Chứng cứ đã đủ rõ... kẻ hại chết cha mẹ ta, chính là phụ thân của ngài."

**[LỰA CHỌN 2: Cầm chứng cứ thế nào?]** *(bản gốc: "Lựa chọn & luồng rẽ nhánh sang S03")*
* **2A** · Nhánh Bước Ra Bậc Thềm Đối Diện Án Lệnh: Vân Chi cầm lấy mảnh thẻ bài cùng hồ sơ, bước ra bậc thềm hành lang để buộc sự thật ra ánh sáng. → `S03_A`
  *Trạng thái & cách ghép clip:* Tề Minh đi cùng như người làm chứng xác thực cho mảnh bằng chứng.
* **2B** · Nhánh Cho Tiêu Dực Thời Gian Đối Mặt Sự Thật: Vân Chi giữ mảnh thẻ bài trên tay, nhìn thẳng vào Tiêu Dực để xem anh chọn huyết thống hay sự thật. → `S03_B`
  *Trạng thái & cách ghép clip:* Đẩy áp lực tâm lý lên Tiêu Dực trước khi bước sang rạng sáng.

**Prompt AI · S02:** Medium shot beside low table as charcoal guard places secret token and old record beside hairpin while crimson-robed woman examines it sharply and dark indigo official freezes in shock, close-up of matching seal and handwriting.

### S03_A · Nhánh 2A — Cảnh tiếp theo
**Cảnh tiếp theo (S03_A):** Ra bậc thềm hành lang nhìn ra sân cung lúc rạng sáng; sự thật cha của Tiêu Dực là hung thủ được khẳng định chắc chắn.

→ `S03`.

### S03_B · Nhánh 2B — Cảnh tiếp theo
**Cảnh tiếp theo (S03_B):** Ra bậc thềm hành lang nhìn ra sân cung lúc rạng sáng; Tiêu Dực đứng trước lựa chọn lớn nhất đời mình.

→ `S03`.

### S03 · TWIST HUNG THỦ LÀ CHA CỦA TIÊU DỰC — Bậc thềm hành lang nhìn ra sân cung lúc rạng sáng (25s)
**Bối cảnh & neo không gian:** Bậc thềm hành lang gỗ cổ nhìn ra sân cung khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh bình minh và cửa cung mở hé phía sau.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm bật lên thần thái kiên cường của Vân Chi và quyết định của Tiêu Dực khi sự thật nghiệt ngã được phơi bày.

**Shot & góc quay:**

Shot 1 (6s · Trung cảnh): Vân Chi bước ra bậc thềm hành lang khi sương sớm tan dần; Tề Minh đứng cạnh làm chứng, Tiêu Dực bước theo sau với ánh mắt nặng trĩu.

Shot 2 (7s · Cận cảnh): Mảnh thẻ bài, hồ sơ và chiếc trâm đặt dưới ánh rạng sáng — xác nhận trọn vẹn tội ác của phụ thân Tiêu Dực.

Shot 3 (6s · Cận mặt & thoại):

**Vân Chi:** "Nợ máu của cha mẹ ta không thể lấy danh dự của một dòng họ ra che giấu."

**Tiêu Dực (giọng trầm đanh, dứt khoát):** "Nếu phụ thân ta đã phạm tội... ta sẽ không dùng quyền lực của mình để bao che cho sai lầm ấy nữa."

Shot 4 (6s · Lia máy ngang): Tề Minh gật đầu trầm mặc bên cạnh, còn Vân Chi và Tiêu Dực đứng ngang hàng trước ánh bình minh đang lên.

**[LỰA CHỌN 3: Phơi bày cùng ai?]** *(bản gốc: "Lựa chọn & luồng rẽ nhánh sang S04")*
* **3A** · Nhánh Đồng Hành Cùng Tiêu Dực Phơi Bày Công Khai (`END_DONG_HANH_PHOI_BAY`): Vân Chi chấp nhận sự đồng hành của Tiêu Dực, cùng đưa toàn bộ chứng cứ ra công lý trước rạng sáng. → `S04_A`
  *Trạng thái & cách ghép clip:* Hai người đứng chung một chiến tuyến vì sự thật, khép lại mối nghi kỵ.
* **3B** · Nhánh Tự Tay Khép Lại Nợ Máu Với Lời Làm Chứng Của Tề Minh (`END_CONG_LY_RANG_SANG`): Vân Chi nhận lời xác thực từ Tề Minh, tự mình đứng ra hoàn tất việc phơi bày tội ác để giữ trọn lời thề báo thù. → `S04_B`
  *Trạng thái & cách ghép clip:* Kiên cường, độc lập, hoàn thành lời hứa với cha mẹ bằng chính bản lĩnh của mình.

**Prompt AI · S03:** Medium shot on palace corridor steps at dawn as lantern light meets pale morning mist and truth that culprit is official's father is revealed, dark indigo official standing firm beside crimson-robed woman and charcoal guard, close-up of woman's resolute gaze.

### S04_A · Nhánh 3A — Cảnh tiếp theo
**Cảnh tiếp theo (S04_A):** Hành lang/bậc thềm ngập ánh sáng đầu ngày, Vân Chi và Tiêu Dực cùng đứng vững vàng dưới nắng sớm → Dẫn tới `END_DONG_HANH_PHOI_BAY`.

→ `S04`.

### S04_B · Nhánh 3B — Cảnh tiếp theo
**Cảnh tiếp theo (S04_B):** Hành lang/bậc thềm ngập ánh sáng đầu ngày, Vân Chi đứng hiên ngang giữa sân cung → Dẫn tới `END_CONG_LY_RANG_SANG`.

→ `S04`.

### S04 · Ánh sáng đầu ngày trên bậc thềm — Khi ranh giới hiếu đạo và công lý khép lại (25s)
**Bối cảnh & neo không gian:** Bậc thềm và hành lang cung điện nhìn ra sân cung dưới ánh sáng ban mai dịu nhẹ, đèn lồng tắt dần và cột gỗ gọn gàng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh bạc hòa sắc vàng nhạt trong trẻo, làm nổi bật dáng đứng kiên cường của nhân vật chính dưới nắng sớm.

**Shot & góc quay:**

Shot 1 (7s · Toàn cảnh): Ánh sáng đầu ngày rọi xuống bậc thềm hành lang; không gian sáng rõ và yên tĩnh hơn sau đêm dài.

Shot 2 (6s · Trung cảnh): Dáng đứng tự chủ, kiên cường và sắc sảo của Vân Chi trên bậc thềm.

Shot 3 (6s · Cận cảnh): Ánh mắt sâu thẳm, vững vàng và không chút lay chuyển của Vân Chi khép lại cảnh phim.

Shot 4 (6s · Toàn cảnh chậm): Khung hình giữ ổn định trong ánh sáng buổi sớm.

**Prompt AI · S04:** Wide shot along palace corridor steps in pale early morning light overlooking courtyard, medium shot of poised resolute crimson-robed woman, close-up of unwavering eyes, slow pullback.

### CÁC KẾT CỤC

#### END_DONG_HANH_PHOI_BAY · ENDING 1 – Đồng Hành Phơi Bày *(bản gốc chưa ghi loại)*
Tiêu Dực đồng ý cùng Vân Chi phơi bày tội ác của cha mình. *(đi từ 3A → `S04_A`)* · chơi lại: (bản gốc chưa ghi)

**Thoại kết:**

**Tiêu Dực:** "Phụ thân có thể sinh ra ta... nhưng không thể bắt ta cúi đầu trước tội ác. Hôm nay, ta cùng cô phơi bày tất cả."

**Vân Chi:** "Vậy thì hãy để ánh sáng hôm nay trả lại sự trong sạch cho những người đã khuất."

**Lời dẫn (VO / Dòng kết):** "Vượt qua ranh giới nghiệt ngã của huyết thống, Tiêu Dực chọn đứng cùng Vân Chi để đưa sự thật ra ánh sáng, khép lại món nợ máu năm xưa bằng công lý."

#### END_CONG_LY_RANG_SANG · ENDING 2 – Công Lý Rạng Sáng *(bản gốc chưa ghi loại)*
Tự tay hoàn tất việc phơi bày với lời làm chứng của Tề Minh. *(đi từ 3B → `S04_B`)* · chơi lại: (bản gốc chưa ghi)

**Thoại kết:**

**Vân Chi:** "Mọi chứng cứ đã đủ... kẻ gây ra nỗi đau năm ấy không thể trốn sau bóng tối thêm nữa."

**Tề Minh:** "Những gì ta từng giấu kín, hôm nay đã đặt đúng vào tay người cần giữ nó."

**Lời dẫn (VO / Dòng kết):** "Sương đêm tan hết trên bậc thềm cổ, sự kiên cường của Vân Chi cùng mảnh ghép sự thật từ Tề Minh đã mở ra bình minh của công lý."

---

### Ghi chú lệch chuẩn
* **Lựa chọn 1 và 2 hội tụ:** 1A/1B → `S02`, 2A/2B → `S03` (qua cảnh nhánh một câu `S02_A/B`, `S03_A/B`), không đổi cờ hay kết (checker sẽ báo FAKE/reconverging). Bản gốc không có cờ.
* **Lựa chọn 3 mới đổi kết**, bản gốc ghi rõ 3A → `END_DONG_HANH_PHOI_BAY`, 3B → `END_CONG_LY_RANG_SANG` (không thêm điều kiện nào khác).
* **`S04` là cảnh chung cho cả hai nhánh nhưng chưa rõ thứ tự với kết:** dòng `S04_A/S04_B` ghi "→ Dẫn tới END_…" (đi thẳng vào kết), trong khi `S04` có đủ 4 shot và không có lời thoại; sơ đồ vẽ `S04_A/B → S04 → Kiểm tra: đi 3A hay 3B → kết` để mọi cảnh đều nối được — cần biên kịch chốt `S04` chiếu trước hay sau kết.
* **Cảnh `S02_A/B`, `S03_A/B`, `S04_A/B`** chỉ là một dòng mô tả, chưa có shot/thoại riêng; hai nhánh 1A/1B và 2A/2B chưa khác nhau về nội dung `S02`/`S03` (đều dùng lại cảnh chung).
* **Twist lộ sớm:** Vân Chi đã nói "kẻ hại chết cha mẹ ta, chính là phụ thân của ngài" ở cuối `S02`, trong khi `S03` mới được gọi là "TWIST HUNG THỦ LÀ CHA CỦA TIÊU DỰC".
* **Đạo cụ chưa lý giải:** dấu triện trên thẻ bài "khớp hoàn toàn với chiếc trâm và dấu ấn của phụ thân Tiêu Dực" (S02 Shot 2) — chiếc trâm cài (của Vân Chi?) vì sao khớp dấu ấn của phụ thân Tiêu Dực chưa được nói; "mật đạo", "giờ Hợi/canh ba" chưa được dùng lại sau S01.
* **Kết cục:** không ghi loại (True/Bad/…), không có điểm chơi lại; tên kết ("Đồng Hành Phơi Bày", "Công Lý Rạng Sáng") suy ra từ ID `END_*`. Lời dẫn VO chỉ có ở phần kết, không có trong các cảnh.
* **Khung hình 3 nhân vật có tên:** S01 Shot 1, S03 Shot 1, Shot 4 đưa cả Vân Chi, Tiêu Dực, Tề Minh vào cùng khung (vượt gợi ý ≤ 2 nhân vật có tên/khung khi chuyển sang game).
* **Thời lượng:** 4 cảnh × 25s ≈ 100s (+ cảnh nhánh một dòng), thấp hơn gợi ý ≥ 180s.
* **Phần "Prompt AI"** (Anchor + S01–S04) của bản gốc được giữ lại theo từng cảnh; Mức 1 thường không có prompt, bỏ khi chuyển sang game.

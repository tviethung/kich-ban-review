# KỊCH BẢN PHÂN NHÁNH — NỢ MÁU SAU MÀN SƯƠNG CUNG CẤM (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `no_mau_sau_man_suong_cung_cam.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi nước) · cổ trang cung đình, tên nhân vật Hán-Việt |
| Thể loại · cơ chế | Cổ trang báo thù – điều tra · Vân Chi muốn lật lại án oan của cha mẹ; cái giá là phải chọn dựa vào ai để phơi bày — con trai của kẻ thủ ác, người thị vệ giữ bí mật, hay chỉ một mình. Twist: hung thủ là cha của Tiêu Dực, và Tiêu Dực chọn đứng về phía sự thật |
| Chế độ trạng thái | `free` — 2 cờ |
| Bối cảnh chính | A: Hành lang cung cấm lúc nửa đêm, bàn nhỏ đặt hồ sơ cũ và chiếc trâm cài, cửa mật đạo sau bình phong cuối hành lang (S01, S02_A, S02_B, S02_A2, S02_B2, S03) · B: Bậc thềm hành lang nhìn ra sân cung, rạng sáng → ánh sáng đầu ngày (S04_A, S04_B, S05, S06_A, S06_B, S06_C, S07_A, S07_B) |
| Nhân vật | `van_chi` Vân Chi (nữ chính, cổ phục lụa đỏ thắm, trâm bạc) · `tieu_duc` Tiêu Dực (đại thần quyền lực, cổ phục tím than thêu chỉ bạc, đai ngọc) · `te_minh` Tề Minh (thị vệ, cổ phục xám khói, từng giữ sổ trực đêm xảy ra án). Tối đa 2 nhân vật có tên trong một khung hình |
| Cờ 1 · `loi_te_minh` · TỀ MINH SẴN SÀNG LÀM CHỨNG | **Cờ là gì?** Vân Chi đã nhận được cam kết làm chứng công khai từ Tề Minh. Đặt ở 2A hoặc 4A · đọc ở 5B · gợi ý khóa: "Tề Minh chưa hứa đứng ra làm chứng." / "Qi Ming hasn't promised to testify." |
| Cờ 2 · `tieu_duc_ngo` · TIÊU DỰC TỰ ĐỐI MẶT SỰ THẬT | **Cờ là gì?** Tiêu Dực đã tự đọc hoặc tự nhìn bằng chứng, không bị ép; anh đã có thời gian đối diện với cha mình. Đặt ở 3A hoặc 4B · đọc ở 5A · gợi ý khóa: "Tiêu Dực chưa tự mình đối mặt sự thật." / "Xiao Yi hasn't faced the truth on his own yet." |
| Kết cục | `END_DONG_HANH_PHOI_BAY` (True, chọn 5A, cần `tieu_duc_ngo`) · `END_CONG_LY_RANG_SANG` (Bittersweet, chọn 5B, cần `loi_te_minh`) · `END_SUONG_CHUA_TAN` (Bad, chọn 5C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Hành lang nửa đêm · Tề Minh chỉ kẽ hở sổ trực · mật đạo mở trước giờ Hợi"] --> C1{"LỰA CHỌN 1: Hướng điều tra?"}
    C1 -->|"1A · Truy dấu vết mật đạo cùng Tề Minh"| S2A["S02_A · A: Cửa mật đạo sau bình phong · dấu sáp niêm phong"]
    C1 -->|"1B · Ép Tiêu Dực giải trình về sổ trực"| S2B["S02_B · A: Tiêu Dực xem sổ trực · dòng chữ bị mài mờ"]
    S2A --> C2{"LỰA CHỌN 2: Với Tề Minh?"}
    C2 -->|"2A · Hứa che chở nếu hắn làm chứng công khai (đặt cờ loi_te_minh)"| S2A2["S02_A2 · A: Bên bình phong · Tề Minh kể vì sao im lặng"]
    S2A2 --> S3
    C2 -->|"2B · Chỉ lấy dấu vết, không ràng buộc hắn"| S3
    S2B --> C3{"LỰA CHỌN 3: Với Tiêu Dực?"}
    C3 -->|"3A · Để anh tự đọc nốt dòng mờ (đặt cờ tieu_duc_ngo)"| S3
    C3 -->|"3B · Giật sổ, đọc to dòng chữ trước mặt anh"| S2B2["S02_B2 · A: Tiêu Dực ra lệnh lui · Tề Minh không lui"]
    S2B2 --> S3
    S3["S03 · A: Bên bàn hồ sơ · Tề Minh trao mảnh thẻ bài · dấu triện khớp dấu niêm phong trên trâm"] --> C4{"LỰA CHỌN 4: Cầm chứng cứ thế nào?"}
    C4 -->|"4A · Ra bậc thềm đối diện án lệnh cùng Tề Minh (đặt cờ loi_te_minh)"| S4A["S04_A · B: Bậc thềm gần sáng · Tề Minh kể lại đêm trực"]
    C4 -->|"4B · Cho Tiêu Dực thời gian đối mặt sự thật (đặt cờ tieu_duc_ngo)"| S4B["S04_B · B: Bậc thềm gần sáng · Tiêu Dực cầm thẻ bài"]
    S4A --> S5
    S4B --> S5
    S5["S05 · B: Rạng sáng · dấu triện là của phụ thân Tiêu Dực · Tiêu Dực không bao che"] --> C5{"LỰA CHỌN 5: Phơi bày cùng ai?"}
    C5 -->|"5A · Đồng hành cùng Tiêu Dực phơi bày công khai (cần cờ tieu_duc_ngo: đi 3A hoặc 4B)"| S6A["S06_A · B: Ánh sáng đầu ngày · hai người cùng tiến ra cổng cung"]
    C5 -->|"5B · Tự khép nợ máu với lời làm chứng của Tề Minh (cần cờ loi_te_minh: đi 2A hoặc 4A)"| S6B["S06_B · B: Ánh sáng đầu ngày · Vân Chi cùng Tề Minh trình chứng cứ"]
    C5 -->|"5C · Một mình mang chứng cứ vào cung ngay"| S6C["S06_C · B: Cổng cung · hồ sơ bị tịch thu"]
    S6A --> S7A["S07_A · B: Sân cung trước cổng · phụ thân Tiêu Dực chặn lối"]
    S7A --> E1(["ENDING 1 · Đồng Hành Phơi Bày"])
    S6B --> S7B["S07_B · B: Bậc thềm · Tiêu Dực đặt đai ngọc xuống, đứng ngoài"]
    S7B --> E2(["ENDING 2 · Công Lý Rạng Sáng"])
    S6C --> E3(["ENDING 3 · Sương Chưa Tan"])
```

---

### S01 · Hành lang cung cấm lúc nửa đêm — Tề Minh gieo kẽ hở sổ trực (~40s)
**Bối cảnh & neo không gian:** Hành lang cung điện gỗ cổ phủ sương đêm, cột son/gỗ sẫm, đèn lồng vàng ấm treo dọc lối đi, bàn nhỏ đặt hồ sơ cũ và chiếc trâm cài (trâm của mẹ Vân Chi, thu làm vật chứng, nằm trong túi gấm niêm phong bằng sáp đỏ). Cuối hành lang là bình phong gỗ, sau bình phong là cánh cửa mật đạo; Tiêu Dực đứng quay lưng ở cửa sổ phía đầu hành lang (xa bình phong).

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng trầm hòa sắc sương đêm xanh xám; sắc đỏ nổi bật của Vân Chi tương phản rõ rệt giữa không gian cung đình trầm tối.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Hành lang cung cấm lúc nửa đêm; Vân Chi đứng gần bàn nhỏ, Tề Minh đứng gần cột gỗ nhưng chủ động bước nửa nhịp lên phía bàn; Tiêu Dực chỉ là bóng quay lưng ở đầu hành lang, phía cửa sổ.

Shot 2 (Trung cảnh): Tề Minh liếc nhìn cuốn hồ sơ cũ rồi nhìn Vân Chi, chỉ ra chi tiết thời gian trên bản án không khớp với sổ trực đêm năm xưa.

Shot 3 (Cận cảnh): Cuốn hồ sơ cũ và túi gấm đựng chiếc trâm cài, lớp sáp niêm phong đỏ còn nguyên, đặt trên bàn gỗ dưới ánh đèn lồng.

Shot 4 (Cận mặt & thoại):

**Tề Minh:** "Bản án ghi giờ án mạng là canh ba... nhưng sổ trực đêm ấy lại có người mở mật đạo trước giờ Hợi."

**Vân Chi:** "Vậy kẻ mở mật đạo đêm đó... chính là người đã sắp đặt toàn bộ ván cờ này."

**[LỰA CHỌN 1: Hướng điều tra?]**
* **1A** · Truy theo dấu vết mật đạo cùng Tề Minh: nắm lấy chi tiết sổ trực, ép làm rõ ai nắm quyền mở cửa đêm đó → `S02_A`
* **1B** · Quay sang Tiêu Dực, ép anh giải trình về sự sai lệch giữa hồ sơ và sổ trực năm xưa → `S02_B`

### S02_A · Cửa mật đạo sau bình phong — Hành lang cung cấm (~35s)
**Bối cảnh & neo không gian:** Bình phong gỗ ở cuối hành lang xê dịch, lộ cánh cửa mật đạo nhỏ; Tiêu Dực ở xa phía đầu hành lang, ngoài khung hình.

**Ánh sáng & màu sắc:** Ánh đèn lồng hắt xiên qua khe cửa mật đạo, sương đêm ùa vào lạnh.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Tề Minh đẩy bình phong, lộ cửa mật đạo; anh chỉ vào then cửa còn dính sáp đỏ.

Shot 2 (Cận cảnh): Vân Chi lấy móng tay cậy một mảnh sáp, so với lớp sáp trên túi gấm đựng trâm: cùng màu, cùng hạt.

Shot 3 (Cận mặt & thoại):

**Tề Minh:** "Mật đạo này chỉ dẫn về một khu phủ. Đêm đó ta đứng gác ngay đây, ta thấy kiệu đi qua."

**Vân Chi:** "Sao đến giờ ngươi mới nói?"

**Tề Minh:** "Vì đêm đó ta không dám."

**[LỰA CHỌN 2: Với Tề Minh?]**
* **2A** · Hứa che chở cho Tề Minh nếu hắn chịu đứng ra làm chứng công khai → `S02_A2` (đặt cờ `loi_te_minh`)
* **2B** · Chỉ lấy dấu vết, không ràng buộc hắn vào chuyện gì; Tề Minh gật đầu im lặng → `S03`

### S02_B · Dòng chữ bị mài mờ — Hành lang cung cấm (~35s)
**Bối cảnh & neo không gian:** Bàn nhỏ giữa hành lang, sổ trực mở ra dưới đèn lồng; Tề Minh đứng khuất sau cột gỗ, ngoài khung hình.

**Ánh sáng & màu sắc:** Quầng sáng đèn lồng tụ trên trang sổ; khuôn mặt Tiêu Dực bán chìm trong bóng tím than.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Tiêu Dực nhíu mày xem sổ trực, ngón tay dừng ở một dòng chữ bị mài mờ, chỉ còn nét đầu của chữ "Phủ".

Shot 2 (Cận cảnh): Vân Chi nhìn thẳng vào anh, không chớp mắt.

Shot 3 (Cận mặt & thoại):

**Vân Chi:** "Sổ trực và hồ sơ lệch nhau cả canh giờ. Ngài định giải thích thế nào?"

**Tiêu Dực:** "Ta chưa từng thấy trang này... Cho ta xem hết."

**[LỰA CHỌN 3: Với Tiêu Dực?]**
* **3A** · Để anh tự đọc nốt dòng chữ mờ, không giục → `S03` (đặt cờ `tieu_duc_ngo`)
* **3B** · Giật cuốn sổ khỏi tay anh, đọc to dòng chữ bị mài mờ trước mặt anh; Tiêu Dực tái mặt, ra lệnh cho Tề Minh lui → `S02_B2`

### S02_A2 · Lời hứa bên bình phong — Hành lang cung cấm (~30s)
**Bối cảnh & neo không gian:** Bình phong gỗ xê dịch, cửa mật đạo nhỏ phía sau; Vân Chi và Tề Minh đứng sát nhau trong bóng bình phong, Tiêu Dực ngoài khung hình.

**Ánh sáng & màu sắc:** Một vệt đèn lồng hẹp lọt qua khe bình phong, phần còn lại chìm trong sương xanh xám.

**Shot & góc quay:**

Shot 1 (Cận cảnh): Vân Chi đặt bàn tay lên mép bình phong, giọng thấp: nếu hắn đứng ra làm chứng, nàng sẽ không để hắn bị bỏ lại một mình.

Shot 2 (Cận mặt & thoại):

**Tề Minh:** "Đêm đó có người nhắc tên cả nhà ta nếu ta mở miệng. Ta im lặng suốt từ ấy đến giờ."

**Vân Chi:** "Hôm nay, ta nhận lời thay cho họ."

Shot 3 (Trung cảnh): Tề Minh siết chặt tay áo — nơi giấu mảnh thẻ bài — rồi gật đầu chậm rãi.

→ `S03`.

### S02_B2 · Tề Minh không lui — Hành lang cung cấm (~30s)
**Bối cảnh & neo không gian:** Bàn nhỏ giữa hành lang, sổ trực bị gập lại; Tiêu Dực đứng bên bàn, Tề Minh ở cột gỗ cách vài bước; Vân Chi ngoài khung hình.

**Ánh sáng & màu sắc:** Đèn lồng rung nhẹ trong gió sương, mặt Tiêu Dực chìm một nửa trong bóng tím than.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Tiêu Dực tái mặt, siết cuốn sổ, giọng lạnh đi: ra lệnh cho Tề Minh lui ra.

Shot 2 (Cận mặt & thoại):

**Tiêu Dực:** "Tề Minh, ngươi lui ra."

**Tề Minh:** "Hạ quan đã lui một lần, vào đêm năm xưa. Lần này hạ quan không lui."

Shot 3 (Cận cảnh): Tiêu Dực quay mặt đi, bàn tay đặt lên án — không ngăn nữa.

→ `S03`.

### S03 · Bên bàn hồ sơ giữa sương đêm — Tề Minh trao mảnh chứng cứ then chốt (~35s)
**Bối cảnh & neo không gian:** Bàn nhỏ đặt hồ sơ cũ và túi gấm đựng chiếc trâm cài, cột gỗ sẫm, đèn lồng vàng ấm và sân cung sương đêm phía sau.

**Cầu nối theo tuyến:** từ `S02_A`/`S02_A2`, Vân Chi và Tề Minh rời bình phong về bàn, Tiêu Dực từ đầu hành lang bước lại vì nghe động; từ `S02_B` (3A), Tiêu Dực vừa tự đọc hết dòng chữ mờ, tay vẫn giữ sổ trực, Tề Minh bước ra khỏi cột gỗ; từ `S02_B2`, Tiêu Dực đã thôi ngăn cản.

**Ánh sáng & màu sắc:** Ánh đèn lồng vàng ấm chiếu rõ nét mặt kiên cường của Vân Chi, sự thận trọng của Tiêu Dực và nỗi dằn vặt của Tề Minh.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Tề Minh rút từ tay áo ra một mảnh thẻ bài/ghi chép cũ đã giữ kín bao lâu nay, đặt lên bàn trước mặt Vân Chi.

Shot 2 (Cận cảnh): Dấu triện trên mảnh thẻ bài khớp hoàn toàn với dấu niêm phong sáp đỏ trên túi gấm đựng chiếc trâm.

Shot 3 (Cận mặt & thoại):

**Tề Minh:** "Năm xưa ta giữ mảnh thẻ này vì không dám tin... nhưng hôm nay, nó phải thuộc về người đi tìm sự thật."

**Vân Chi:** "Dấu triện này... ta đã thấy nó một lần, trên túi niêm phong hồ sơ vụ án cha mẹ ta. Ta cần biết nó là của ai."

**[LỰA CHỌN 4: Cầm chứng cứ thế nào?]**
* **4A** · Cầm mảnh thẻ bài, hồ sơ và túi gấm đựng trâm bước ra bậc thềm, buộc sự thật ra ánh sáng; Tề Minh đi cùng làm người chứng → `S04_A` (đặt cờ `loi_te_minh`)
* **4B** · Giữ mảnh thẻ bài trên tay, nhìn thẳng Tiêu Dực để xem anh chọn huyết thống hay sự thật → `S04_B` (đặt cờ `tieu_duc_ngo`)

### S04_A · Tề Minh kể lại đêm trực — Bậc thềm hành lang gần sáng (~35s)
**Bối cảnh & neo không gian:** Bậc thềm gỗ cổ nhìn ra sân cung đang tan sương, đèn lồng vàng nhạt; Tiêu Dực đứng chậm ở ngưỡng cửa phía sau.

**Ánh sáng & màu sắc:** Sắc xanh bạc đầu ngày hòa vàng đèn lồng, tông lạnh và nghiêm.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vân Chi bước ra bậc thềm, Tề Minh đi cạnh; Tiêu Dực bước theo sau, ngoài khung hình.

Shot 2 (Cận mặt & thoại):

**Tề Minh:** "Đêm đó ta thấy kiệu đi qua trước giờ Hợi, rèm kiệu có thêu gia huy. Ta nhận ra gia huy ấy."

**Vân Chi:** "Gia huy của ai?"

**Tề Minh:** "Cứ để dấu triện trả lời."

→ `S05`.

### S04_B · Một khắc cho Tiêu Dực — Bậc thềm hành lang gần sáng (~35s)
**Bối cảnh & neo không gian:** Bậc thềm gỗ cổ nhìn ra sân cung, bàn đá nhỏ đặt hồ sơ và túi gấm đựng trâm; Tề Minh đứng xa ở cột gỗ, ngoài khung hình.

**Ánh sáng & màu sắc:** Sương mỏng tan dần, ánh sáng xanh bạc phủ lên mảnh thẻ bài.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vân Chi đặt mảnh thẻ bài vào tay Tiêu Dực; anh cầm lên ngang đèn, ngón tay run khi lướt qua nét chữ.

Shot 2 (Cận mặt & thoại):

**Vân Chi:** "Không ai ép ngài. Ngài tự xem."

**Tiêu Dực:** "Cho ta một khắc."

Shot 3 (Cận cảnh): Tiêu Dực nhắm mắt, hít vào, rồi mở mắt nhìn thẳng vào dấu triện.

→ `S05`.

### S05 · TWIST HUNG THỦ LÀ CHA CỦA TIÊU DỰC — Bậc thềm hành lang nhìn ra sân cung lúc rạng sáng (~40s)
**Bối cảnh & neo không gian:** Bậc thềm hành lang gỗ cổ nhìn ra sân cung khi trời bắt đầu hửng sáng, đèn lồng vàng nhạt hòa ánh bình minh, cửa cung mở hé phía sau. Mảnh thẻ bài, hồ sơ và chiếc trâm đặt trên bàn đá nhỏ.

**Ánh sáng & màu sắc:** Ánh sáng rạng sáng xanh bạc hòa sắc đèn lồng vàng ấm, làm bật lên thần thái kiên cường của Vân Chi.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Sương sớm tan dần; Tiêu Dực nhìn mảnh thẻ bài, hồ sơ, trâm — dấu triện và nét bút hiện rõ dưới ánh rạng sáng.

Shot 2 (Cận mặt & thoại):

**Tiêu Dực:** "Dấu triện này... là của phụ thân ta."

**Vân Chi:** "Nợ máu của cha mẹ ta không thể lấy danh dự của một dòng họ ra che giấu."

**Tiêu Dực (giọng trầm đanh, dứt khoát):** "Nếu phụ thân ta đã phạm tội... ta sẽ không dùng quyền lực của mình để bao che. Còn phơi bày thế nào, ta chưa dám hứa."

Shot 3 (Lia máy ngang): Tề Minh gật đầu trầm mặc bên cạnh, còn Vân Chi và Tiêu Dực đứng ngang hàng trước ánh bình minh đang lên.

**[LỰA CHỌN 5: Phơi bày cùng ai?]**
* **5A** · Đồng hành cùng Tiêu Dực phơi bày công khai (cần cờ TIÊU DỰC TỰ ĐỐI MẶT SỰ THẬT: đi 3A hoặc 4B) → `S06_A`; *locked: Tiêu Dực chưa tự mình đối mặt sự thật*
* **5B** · Tự khép nợ máu bằng lời làm chứng của Tề Minh (cần cờ TỀ MINH SẴN SÀNG LÀM CHỨNG: đi 2A hoặc 4A) → `S06_B`; *locked: Tề Minh chưa hứa đứng ra làm chứng*
* **5C** · Một mình mang chứng cứ vào cung ngay, không chờ ai → `S06_C`

### S06_A · Cùng bước ra ánh sáng — Bậc thềm và cổng cung, ánh sáng đầu ngày (~30s)
**Bối cảnh & neo không gian:** Bậc thềm hành lang dẫn ra sân cung rộng, nắng sớm rọi lên nền đá; cổng cung phía xa.

**Ánh sáng & màu sắc:** Ánh sáng ban mai xanh bạc hòa vàng nhạt trong trẻo.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Vân Chi và Tiêu Dực sánh bước xuống bậc thềm, mang hồ sơ và mảnh thẻ bài về phía cổng cung; Tề Minh đi sau một đoạn.

Shot 2 (Cận mặt): Tiêu Dực cầm thẻ bài, ánh mắt dứt khoát; Vân Chi liếc nhìn anh một nhịp rồi nhìn thẳng về phía trước.

→ `S07_A`.

### S06_B · Lời làm chứng — Bậc thềm và sân cung, ánh sáng đầu ngày (~30s)
**Bối cảnh & neo không gian:** Bậc thềm và hành lang ngập ánh sáng ban mai; Tiêu Dực đứng riêng bên cột gỗ, tay buông thõng.

**Ánh sáng & màu sắc:** Ánh sáng sáng sớm xanh bạc, đèn lồng tắt dần.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vân Chi và Tề Minh cùng đặt hồ sơ và mảnh thẻ bài lên án trình, Tề Minh khai lời làm chứng với giọng trầm.

Shot 2 (Cận mặt): Vân Chi đứng hiên ngang giữa sân cung, ánh mắt không chút lay chuyển; ngoài khung hình, Tiêu Dực lặng lẽ cúi đầu.

→ `S07_B`.

### S06_C · Cổng cung bị chặn — Cổng cung, trời sáng (~30s)
**Bối cảnh & neo không gian:** Cổng cung đóng hé, hai hàng lính canh; sương chưa tan hết dưới chân tường.

**Ánh sáng & màu sắc:** Sắc xám lạnh, ánh sáng đầu ngày không xuyên được vào bóng cổng.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vân Chi bỏ lại Tiêu Dực và Tề Minh trên bậc thềm, một mình bước tới cổng với hồ sơ, mảnh thẻ bài và túi gấm đựng trâm trong tay; một viên quan chặn lại, giọng cao: "Theo lệnh phủ Thái phó, mọi hồ sơ cũ phải nộp lại."

Shot 2 (Cận cảnh): Vệ binh giật hồ sơ và mảnh thẻ bài khỏi tay nàng; túi gấm đựng trâm rơi xuống nền đá.

Shot 3 (Toàn cảnh): Vân Chi đứng một mình trước cổng đóng; phía xa, bóng Tề Minh khuất sau góc tường.

→ `END_SUONG_CHUA_TAN`.

### S07_A · Phụ thân chặn lối — Sân cung trước cổng, ánh sáng đầu ngày (~35s)
**Bối cảnh & neo không gian:** Sân cung rộng sát cổng, nắng sớm rọi nền đá; một vị Thái phó tóc bạc (cha Tiêu Dực, vai phụ không tên) đứng chắn giữa lối, hai tay buông sau lưng.

**Ánh sáng & màu sắc:** Nắng sớm vàng nhạt đổ xuống nền đá; bóng người cha kéo dài trước mặt Tiêu Dực.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Thái phó chặn trước mặt Tiêu Dực: "Con định hủy cả dòng họ vì một đứa con gái kia sao?"

Shot 2 (Cận cảnh): Tiêu Dực nhìn mảnh thẻ bài trong tay, rồi nhìn thẳng vào mắt cha; Vân Chi đứng lùi một bước phía sau, ngoài khung hình.

Shot 3 (Toàn cảnh): Tiêu Dực bước vòng qua cha, không quay đầu; Vân Chi sánh bước.

→ `END_DONG_HANH_PHOI_BAY`.

### S07_B · Đai ngọc trên bậc thềm — Bậc thềm, ánh sáng đầu ngày (~30s)
**Bối cảnh & neo không gian:** Bậc thềm trước sân cung, hồ sơ và mảnh thẻ bài đã đặt trên án trình; Tiêu Dực đứng cách xa vài bước, Vân Chi quay lưng về phía anh.

**Ánh sáng & màu sắc:** Ánh sáng ban mai xanh bạc, đèn lồng đã tắt hẳn.

**Shot & góc quay:**

Shot 1 (Cận cảnh): Tiêu Dực tháo đai ngọc quan phục, đặt xuống bậc thềm trước hồ sơ.

Shot 2 (Cận mặt & thoại):

**Tiêu Dực:** "Ta không đứng cùng cô được. Nhưng ta sẽ không cản."

Shot 3 (Trung cảnh): Vân Chi không quay lại; Tề Minh gật đầu với anh một nhịp.

→ `END_CONG_LY_RANG_SANG`.

### CÁC KẾT CỤC

#### END_DONG_HANH_PHOI_BAY · ENDING 1 – Đồng Hành Phơi Bày *(True)*
Tiêu Dực đồng ý cùng Vân Chi phơi bày tội ác của cha mình. Điều kiện: chọn 5A, cần cờ `tieu_duc_ngo` (đi 3A hoặc 4B). · Chơi lại: từ `S02_B` chọn 3A hoặc từ `S03` chọn 4B.

**Thoại kết:**

**Tiêu Dực:** "Phụ thân có thể sinh ra ta... nhưng không thể bắt ta cúi đầu trước tội ác. Hôm nay, ta cùng cô phơi bày tất cả."

**Vân Chi:** "Vậy thì hãy để ánh sáng hôm nay trả lại sự trong sạch cho những người đã khuất."

**Lời dẫn (VO / Dòng kết):** "Vượt qua ranh giới nghiệt ngã của huyết thống, Tiêu Dực chọn đứng cùng Vân Chi để đưa sự thật ra ánh sáng, khép lại món nợ máu năm xưa bằng công lý."

#### END_CONG_LY_RANG_SANG · ENDING 2 – Công Lý Rạng Sáng *(Bittersweet)*
Tự tay hoàn tất việc phơi bày với lời làm chứng của Tề Minh; Tiêu Dực đứng ngoài, mang món nợ của dòng họ một mình. Điều kiện: chọn 5B, cần cờ `loi_te_minh` (đi 2A hoặc 4A). · Chơi lại: từ `S05` chọn 5A (cần cờ `tieu_duc_ngo`) để đi cùng Tiêu Dực.

**Thoại kết:**

**Vân Chi:** "Mọi chứng cứ đã đủ... kẻ gây ra nỗi đau năm ấy không thể trốn sau bóng tối thêm nữa."

**Tề Minh:** "Những gì ta từng giấu kín, hôm nay đã đặt đúng vào tay người cần giữ nó."

**Lời dẫn (VO / Dòng kết):** "Sương đêm tan hết trên bậc thềm cổ, sự kiên cường của Vân Chi cùng mảnh ghép sự thật từ Tề Minh đã mở ra bình minh của công lý."

#### END_SUONG_CHUA_TAN · ENDING 3 – Sương Chưa Tan *(Bad)*
Một mình mang chứng cứ vào cung, Vân Chi bị chặn ở cổng; hồ sơ và thẻ bài bị tịch thu, sự thật lại bị chôn vào màn sương. Điều kiện: chọn 5C (mở với mọi tổ hợp cờ). · Chơi lại: từ `S05` chọn 5A hoặc 5B.

**Lời dẫn (VO / Dòng kết):** "Có những sự thật cần hơn một đôi tay để giữ cho khỏi bị dập tắt trước rạng đông."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Biến các cảnh một dòng `S02_A/B`, `S03_A/B`, `S04_A/B` thành cảnh thật: `S02_A` (mật đạo, cùng Tề Minh), `S02_B` (Tiêu Dực xem sổ trực); `S04_A/B` (bậc thềm — Tề Minh kể / Tiêu Dực đối diện thẻ bài). Bản gốc `S03_A/B` và `S04` (cảnh chung không thoại) được thay bằng `S05` (twist có thoại) và `S06_A/B/C` (mỗi kết một cảnh riêng).
* Thêm lựa chọn riêng cho từng nhánh `S02_x` (LỰA CHỌN 2 và 3), đưa lựa chọn cũ 2 thành LỰA CHỌN 4 (4A/4B giữ ý bản gốc 2A/2B) và lựa chọn cũ 3 thành LỰA CHỌN 5 (thêm 5C).
* 2 cờ: `loi_te_minh` (đặt 2A/4A) và `tieu_duc_ngo` (đặt 3A/4B) — mỗi cờ khóa một lựa chọn kết của bản gốc (5B khóa bằng lời làm chứng của Tề Minh; 5A khóa bằng việc Tiêu Dực tự đối mặt). Không tổ hợp nào có cả hai cờ bằng 0 ở LỰA CHỌN 5, vì LỰA CHỌN 4 luôn đặt một trong hai cờ.
* Thêm 4 cảnh hệ quả cho đủ 17 cảnh sản xuất (14 cảnh + 3 kết): `S02_A2` (hệ quả 2A: Tề Minh nói vì sao im lặng), `S02_B2` (hệ quả 3B: Tiêu Dực ra lệnh, Tề Minh không lui — giải thích vì sao Tề Minh vẫn trao thẻ bài ở S03), `S07_A` (dẫn vào kết True: phụ thân Tiêu Dực chặn lối) và `S07_B` (dẫn vào kết Bittersweet: Tiêu Dực đặt đai ngọc xuống, đứng ngoài).
* Thêm kết `END_SUONG_CHUA_TAN` (Bad) qua 5C; gán loại: `END_DONG_HANH_PHOI_BAY` = True, `END_CONG_LY_RANG_SANG` = Bittersweet (Tiêu Dực đứng ngoài).
* Sửa twist lộ sớm: bản gốc để Vân Chi nói "kẻ hại chết cha mẹ ta chính là phụ thân của ngài" ở cuối S02 — nay S03 chỉ nói dấu triện trùng dấu niêm phong trên hồ sơ; chính Tiêu Dực nói "dấu triện này là của phụ thân ta" ở S05 (đúng cảnh được gọi là twist).
* Giải thích đạo cụ: chiếc trâm cài là trâm của mẹ Vân Chi, thu làm vật chứng, đựng trong túi gấm niêm phong sáp đỏ; dấu triện trên thẻ bài khớp lớp sáp niêm phong đó (bản gốc nói khớp "với chiếc trâm" mà không nói lý do). "Mật đạo / giờ Hợi" được dùng lại ở S02_A (then cửa dính sáp, kiệu qua trước giờ Hợi) và S02_B (dòng chữ "Phủ" bị mài mờ).
* Giảm khung 3 nhân vật có tên: Tiêu Dực chỉ là bóng quay lưng ở S01, ngoài khung ở các cảnh Vân Chi–Tề Minh; Tề Minh ngoài khung ở các cảnh Vân Chi–Tiêu Dực. Riêng S05 Shot 3 vẫn có cả ba người (lia máy ngang) — lệch gợi ý, giữ vì là hình ảnh kết của twist.
* Lời dẫn VO chỉ ở phần kết như bản gốc; bỏ khối "Prompt AI".

**Thời lượng ước tính (cảnh ~30–40s, kết ~25s):** đường ngắn nhất ≈ 235s (1A→2B→4A→5C: S01 40 + S02 35 + S03 35 + S04 35 + S05 40 + S06 30 + kết 25 ≈ 240 trừ kết Bad ngắn hơn), trung vị ≈ 255s, dài nhất ≈ 305s (1A→2A→4A→5A: thêm `S02_A2` 30s và `S07_A` 35s) — đều dưới trần 480s. Mỗi đường 4 lựa chọn (1, 2 hoặc 3, 4, 5). Tổng 17 cảnh sản xuất = 14 tiêu đề `S..` + 3 kết.

**Kiểm tra tổ hợp cờ ở LỰA CHỌN 5:** (`loi_te_minh`, `tieu_duc_ngo`) = (1,0): mở 5B, 5C · (0,1): mở 5A, 5C · (1,1): mở cả 3 · (0,0): không thể xảy ra.

**Lựa chọn yếu nhất:** 2B (chỉ lấy dấu vết, không ràng buộc Tề Minh) — chỉ khác 2A ở chỗ không đặt cờ; khác biệt thật nằm ở LỰA CHỌN 4.

**Sửa logic (vòng kiểm tra)**
* `S01`/`S02_A`: Tiêu Dực đứng ở cửa sổ "cuối" hành lang trùng chỗ bình phong/mật đạo nhưng `S02_A` lại để anh ở "đầu" hành lang → thống nhất: bình phong ở cuối, Tiêu Dực ở đầu hành lang.
* `S03`: thêm "Cầu nối theo tuyến" (ai đứng đâu khi vào cảnh; 3A có Tiêu Dực tự đọc hết dòng mờ để cờ `tieu_duc_ngo` có hình ảnh).
* `S05`: câu của Tiêu Dực không còn cam kết "không bao che" tuyệt đối/dứt khoát — mâu thuẫn với lựa chọn 5A bị khóa "chưa tự đối mặt" trên tuyến không có cờ; nay chỉ hứa không bao che, chưa hứa phơi bày.
* Túi gấm đựng trâm: 4A mang theo, `S04_B` đặt trên bàn đá, `S06_C` rơi xuống nền đá (trước đó trâm "xuất hiện" ở `S05`/`S06_C` mà không có đường đi).
* `S06_C`: thêm câu nối Vân Chi bỏ Tiêu Dực/Tề Minh lại trên bậc thềm để một mình ra cổng.

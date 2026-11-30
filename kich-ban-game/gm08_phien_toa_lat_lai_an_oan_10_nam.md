# KỊCH BẢN PHÂN NHÁNH — MƯỜI NĂM CHIẾC ÁO MƯA ĐỎ: NHÂN CHỨNG KHÔNG PHÂN BIỆT NỔI ĐỎ VỚI XANH

> Bản kịch bản game `GM08` (`kich-ban-game/08_phien_toa_lat_lai_an_oan_10_nam`, Asset Studio), sinh tự động từ `scenes.json` bằng `gen_tu_kich_ban_game.py`. Tên EN: *THE RED RAINCOAT WITNESS*. Mỗi đoạn **`<shot>` (Ns)** là một shot: hình ảnh mong đợi + câu thoại/độc thoại (bản tiếng Việt để duyệt; bản sản xuất là tiếng Anh).

**Thể loại:** Pháp đình, lật án oan, đấu trí với công tố viên biến chất · Hàn Quốc · Seoul · Phiên phúc thẩm lật án oan mười năm

**Cơ chế:** kịch bản game GM08 · 14 cảnh, 7 kết cục, 14 lựa chọn · 2 cờ: `sealed_plate_ready`, `lighter_verified` · 1 lượt chơi 112–506s (trung vị 352s)

**Cấu trúc:** Nhận lá đơn nhận tội để cha về nhà thứ Sáu, hay đặt một tấm bảng niêm phong trước mặt nhân chứng duy nhất?

> Mười năm trước, bà Baek khai đã thấy cha của luật sư Shin Ji-yeon mặc áo mưa đỏ chạy khỏi kho cháy trong đêm. Sáng nay, ở phiên phúc thẩm Seoul, công tố viên Kwon Do-jin đẩy lá đơn nhận tội có chữ ký run rẩy của cha cô đến trước mặt cô: rút đơn kháng cáo trước trưa thì thứ Sáu ông được về nhà. Ji-yeon vừa nhận ra nhân chứng phải chờ cái gật đầu của cảnh vệ mới dám bấm micro, vì bà không nhìn ra đèn đỏ hay đèn xanh.

| Cờ | Cờ là gì? (gợi ý khi bị khóa) |
|---|---|
| `sealed_plate_ready` | Cần xin tòa bảng thử sắc giác niêm phong và hồ sơ mắt của Baek trước |
| `lighter_verified` | Cần lấy chiếc bật lửa (vật chứng 17) và áo mưa của bố (vật chứng 12) từ phòng tang vật trước |

---

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · Thứ Sáu hoặc sự thật"]
    S01 --> C1{"LỰA CHỌN 1: Thứ Sáu hoặc sự thật"}
    C1 -->|"1A · Xin tòa cho một bài thử sắc giác công bằng (đặt cờ SEALED_PLATE_READY)"| S01_INSPECT
    C1 -->|"1B · Xét hỏi chéo Baek về khoảng cách và ánh sáng đêm cháy"| S01_TAUNT
    S01_INSPECT["S01_INSPECT · Tấm bảng không ai biết trước"]
    S01_INSPECT --> C2{"LỰA CHỌN 2: Tấm bảng không ai biết trước"}
    C2 -->|"2A · Xuống phòng tang vật lấy chiếc bật lửa ghi 'không rõ chủ' (vật chứng 17) (đặt cờ LIGHTER_VERIFIED)"| S01_CLUE_HUB
    C2 -->|"2B · Về bục luật sư, xét hỏi chéo Baek"| S01_TAUNT
    S01_TAUNT["S01_TAUNT · Mắt tôi mười trên mười"]
    S01_TAUNT --> C3{"LỰA CHỌN 3: Mắt tôi mười trên mười"}
    C3 -->|"3A · Nhận giờ nghỉ, ra hành lang đọc lá đơn công tố đưa"| S01_PRESSURE
    C3 -->|"3B · Thách Do-jin ký cam kết ngay: nếu Baek không phân biệt nổi màu, vụ án sụp"| S03
    S01_CLUE_HUB["S01_CLUE_HUB · Vật chứng số 17 và số 12"]
    S01_CLUE_HUB --> C4{"LỰA CHỌN 4: Vật chứng số 17 và số 12"}
    C4 -->|"4A · Trở lại phòng xử, tiếp tục xét hỏi chéo Baek"| S01_TAUNT
    C4 -->|"4B · Ra hành lang: Do-jin đang chờ với một lá thư"| S01_PRESSURE
    S01_PRESSURE["S01_PRESSURE · Lá thư của cha"]
    S01_PRESSURE --> C5{"LỰA CHỌN 5: Lá thư của cha"}
    C5 -->|"5A · Đặt cược tất cả vào mắt Baek: ép Do-jin ký cam kết trước mặt Chánh án"| S03
    C5 -->|"5B · Đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau) (cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)"| S02
    C5 -->|"5C · Nhận lá đơn của cha: đưa ông về nhà thứ Sáu"| END_PLEA
    S03["S03 · Chữ ký không đọc"]
    S03 --> C6{"LỰA CHỌN 6: Chữ ký không đọc"}
    C6 -->|"6A · Rời bàn luật sư, bước tới bục nhân chứng"| S03_CONTEMPT_THREAT
    C6 -->|"6B · Đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau) (cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)"| S02
    C6 -->|"6C · Xin nghỉ giải lao để lấy hồ sơ mắt của Baek và bộ bảng niêm phong của tòa (đặt cờ SEALED_PLATE_READY · khi CHƯA có cờ SEALED_PLATE_READY (1A / 6C / 8D))"| S03_RECESS
    S02["S02 · Hai tấm bảng"]
    S02 --> C7{"LỰA CHỌN 7: Hai tấm bảng"}
    C7 -->|"7A · Quay sang bàn công tố, đặt chiếc bật lửa 'không rõ chủ' (vật chứng 17) xuống tr… (cần cờ LIGHTER_VERIFIED: đi 2A hoặc 7C)"| S02_LIGHTER_CONFRONT
    C7 -->|"7B · Dừng ở đây: nhận trắng án cho cha, và Do-jin được tự do"| END_BITTERSWEET
    C7 -->|"7C · Xin tòa nghỉ giải lao, xuống phòng tang vật lấy chiếc bật lửa 'không rõ chủ' (v… (đặt cờ LIGHTER_VERIFIED · khi CHƯA có cờ LIGHTER_VERIFIED (2A / 7C))"| S02_RECESS
    S03_CONTEMPT_THREAT["S03_CONTEMPT_THREAT · Ba mươi giây"]
    S03_CONTEMPT_THREAT --> C8{"LỰA CHỌN 8: Ba mươi giây"}
    C8 -->|"8A · Đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau) (cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)"| S02
    C8 -->|"8B · Không dùng bảng. Hỏi Baek như một người bà: chiếc cặp của cháu màu gì? (cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)"| END_REDEEM
    C8 -->|"8C · Rút lui trước áp lực của Do-jin (khi CHƯA có cờ SEALED_PLATE_READY (1A / 6C / 8D))"| END_KARMA
    C8 -->|"8D · Xin Chánh án nghỉ giải lao để lấy hồ sơ mắt của Baek và bộ bảng niêm phong của… (đặt cờ SEALED_PLATE_READY · khi CHƯA có cờ SEALED_PLATE_READY (1A / 6C / 8D))"| S03_RECESS
    S03_RECESS["S03_RECESS · Giờ nghỉ ở quầy thư ký"]
    S03_RECESS --> C9{"LỰA CHỌN 9: Giờ nghỉ ở quầy thư ký"}
    C9 -->|"9A · Về phòng xử, đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong… (cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)"| S02
    C9 -->|"9B · Không dùng bảng. Hỏi Baek như một người bà: chiếc cặp của cháu màu gì? (cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)"| END_REDEEM
    S02_LIGHTER_CONFRONT["S02_LIGHTER_CONFRONT · Chủ sở hữu không rõ"]
    S02_LIGHTER_CONFRONT --> C10{"LỰA CHỌN 10: Chủ sở hữu không rõ"}
    C10 -->|"10A · Đẩy tiếp dù bà Baek có thể ngã cùng anh ta: xin Chánh án hạ đèn (cần cờ LIGHTER_VERIFIED: đi 2A hoặc 7C)"| S04_BROADCAST
    C10 -->|"10B · Dừng ở đây: nhận trắng án, bà Baek được yên, Do-jin vẫn tự do"| END_BITTERSWEET
    S02_RECESS["S02_RECESS · Giờ nghỉ dưới phòng tang vật"]
    S02_RECESS --> C11{"LỰA CHỌN 11: Giờ nghỉ dưới phòng tang vật"}
    C11 -->|"11A · Về phòng xử, đặt chiếc bật lửa vật chứng 17 xuống trước mặt Do-jin"| S02_LIGHTER_CONFRONT
    C11 -->|"11B · Về phòng xử, bỏ qua đối chất: xin Chánh án hạ đèn ngay (cần cờ LIGHTER_VERIFIED: đi 2A hoặc 7C)"| S04_BROADCAST
    S04_BROADCAST["S04_BROADCAST · Một cánh tay giơ lên trong bóng tối"]
    S04_BROADCAST --> C12{"LỰA CHỌN 12: Một cánh tay giơ lên trong bóng…"}
    C12 -->|"12A · Thách Do-jin tự tay bật chiếc bật lửa ngay trước mặt cha cô"| S06_BOSS_SHOWDOWN
    C12 -->|"12B · Dừng ở đây: nhận trắng án trong khi Do-jin đổ lỗi cho cảnh sát và vẫn đứng đó"| END_BITTERSWEET_EXPOSED
    S06_BOSS_SHOWDOWN["S06_BOSS_SHOWDOWN · Ngọn lửa dưới mũi người cha"]
    S06_BOSS_SHOWDOWN --> C13{"LỰA CHỌN 13: Ngọn lửa dưới mũi người cha"}
    C13 -->|"13A · Để cha đặt lá nhận tội lại lên chính chiếc ghế của ông"| END_TRUE_SUPREME
    C13 -->|"13B · Giao cho Chánh án: đội điều tra đặc biệt xem xét hai trăm hồ sơ của Do-jin"| END_TRUE_PROSECUTOR
    S06_REPLAY["S06_REPLAY · Ghế của cha"]
    S06_REPLAY --> C14{"LỰA CHỌN 14: Ghế của cha"}
    C14 -->|"14A · Để cha đặt lá nhận tội lại lên chính chiếc ghế của ông"| END_TRUE_SUPREME
    C14 -->|"14B · Giao cho Chánh án: đội điều tra đặc biệt xem xét hai trăm hồ sơ của Do-jin"| END_TRUE_PROSECUTOR
    END_PLEA(["SPECIAL ENDING · Về nhà ngày thứ Sáu, mang tên có tội"])
    END_BITTERSWEET(["BITTERSWEET ENDING · Trắng án không lời xin lỗi"])
    END_REDEEM(["REDEMPTION ENDING · Màu chiếc cặp"])
    END_KARMA(["BAD ENDING (KARMA) · Kháng cáo bị bác"])
    END_BITTERSWEET_EXPOSED(["BITTERSWEET ENDING · Trắng án, chiếc bật lửa còn trong túi"])
    END_TRUE_SUPREME(["TRUE ENDING · Xanh lá trên bậc thềm"])
    END_TRUE_SUPREME -->|"Tua lại sau kết cục · ⏪ Quay lại ghế bị cáo: giao cho Chánh án mở hai trăm hồ sơ của Do-jin"| S06_REPLAY
    END_TRUE_PROSECUTOR(["TRUE ENDING · Hai trăm hồ sơ nữa"])
    END_TRUE_PROSECUTOR -->|"Tua lại sau kết cục · ⏪ Quay lại ghế bị cáo: để cha đặt lá nhận tội lên ghế thay vì mở hai…"| S06_REPLAY
```

### Tuyến nhân vật
* **Ji-yeon:** Nữ luật sư biện hộ, con gái người bị kết án oan / Nữ chính
* **Do-jin:** Công tố viên từng buộc tội cha Ji-yeon, kẻ thật sự châm lửa kho hàng
* **Baek:** Nhân chứng duy nhất, bà ngoại không phân biệt được màu đỏ và xanh lá
* **Chief Judge:** Chánh án chủ tọa phiên phúc thẩm, liêm khiết
* **Dae-ho:** Cha của Ji-yeon, người đã ngồi tù mười năm, trái tim yếu

**Chủ đề:** Sự thật phải được nhìn thấy bằng chính mắt người trong phòng xử, kể cả khi sự thật làm đau người vô tội khác

---

### S01 · Thứ Sáu hoặc sự thật · 37s

*HỒI I: Mở màn · Điểm quay lại khi người chơi chọn chơi lại từ đầu*

> Mười một giờ bốn mươi hai, ngay trước giờ trưa, mười năm sau vụ cháy kho khiến cha cô bị kết án phóng hỏa. Công tố viên Do-jin đẩy lá đơn nhận tội có chữ ký của cha vào dưới tay Ji-yeon, hẹn thứ Sáu ông được về nhà nếu cô rút đơn kháng cáo. Nhân chứng Baek khai chắc nịch về chiếc áo mưa đỏ, nhưng Ji-yeon thấy bà phải chờ cảnh vệ gật đầu mới dám chạm vào micro.

**S01_A** (8s) — Lá nhận tội chữ ký run rẩy trượt vào tiền cảnh cạnh micro bàn sáng đèn đỏ; Do-jin cúi sát vai Ji-yeon nói, Ji-yeon khép môi nhìn thẳng ghế chánh án. Cận chữ ký run rẩy dừng lại sát tập hồ sơ vụ án.

**DO-JIN:** "Rút đơn kháng cáo trước trưa nay, thứ Sáu cha cô về nhà ngủ giường mình."

**S01_B** (10s) — Bà Baek ngồi trên bục nhân chứng, chiếc cặp khủng long của cháu bà đặt trên đầu gối, bà chỉ vào chiếc ghế bị cáo trống. Do-jin đứng dậy, giơ cao tập hồ sơ 'RED RAINCOAT EYEWITNESS AFFIDAVIT' về phía bục chánh án.

**BAEK:** "Áo mưa đỏ, rừng thông xanh, cách năm mươi mét, nửa đêm. Tôi chưa bao giờ nhìn nhầm màu. Hỏi cháu tôi mà xem."

**S01_C** (8s) — Ngón tay bà Baek lơ lửng trên nút micro có đèn xanh nhỏ, bà liếc sang viên cảnh vệ ria xám đứng cạnh bục, người đó khẽ gật.

**JI-YEON (VO):** "Bà Baek chờ cảnh vệ tòa gật đầu mới dám chạm vào micro. Bà ấy không nhìn ra đèn của nó."

**S01_D** (11s) — Máy tiến chậm tới chiếc ghế bị cáo trống; trên mặt ghế có một cành oải hương khô buộc dây gai, phía sau đồng hồ tường chỉ 11:42.

**JI-YEON (VO):** "Mười một giờ bốn mươi hai. Mười năm trước một kho hàng cháy, bố bị kết án phóng hỏa chỉ vì một nhân chứng. Tôi để cành oải hương ở cổng nhà ông lên chiếc ghế trống của ông."

**[LỰA CHỌN 1]**
* **1A (Xin tòa cho một bài thử sắc giác công bằng)** → `S01_INSPECT` *(đặt cờ SEALED_PLATE_READY)*
* **1B (Xét hỏi chéo Baek về khoảng cách và ánh sáng đêm cháy)** → `S01_TAUNT`

### S01_INSPECT · Tấm bảng không ai biết trước · 24s

*Xin thử sắc giác: Từ `S01`*

> Ji-yeon mở hồ sơ khám mắt của bà Baek và thấy dòng 'miễn thử màu theo yêu cầu của công tố' từ mười năm trước. Cô không tự chọn bảng: cô nhờ thư ký tòa rút một tấm từ bộ niêm phong của tòa, để chính cô cũng không biết con số trên đó. Do-jin ngồi quan sát, ngón cái xoay một vòng nhỏ dưới mép bàn.

**S01_INSPECT_A** (8s) — Ji-yeon (môi khép) lật tập hồ sơ khám mắt của nhân chứng, ngón tay dừng ở một dòng. Cận dòng 'COLOR VISION: DEFICIENT - TEST WAIVED' bị gạch vàng trên trang hồ sơ.

**JI-YEON (VO):** "Thị lực màu: kém. Bài thử được miễn theo yêu cầu của công tố. Mười năm trước."

**S01_INSPECT_B** (10s) — Ji-yeon xoay nghiêng ba phần tư về phía bàn thư ký, hai tay chắp sau lưng, nhìn thư ký và nói; môi cô thấy rõ. Cận phong bì niêm phong nhãn 'SEALED LAB PLATE' nằm trên bàn thư ký, dấu đỏ còn nguyên.

**JI-YEON:** "Thư ký, xin tự rút một tấm từ bộ bảng đã niêm phong của tòa. Tôi sẽ không biết con số trên đó."

**S01_INSPECT_C** (6s) — Do-jin ngồi ở bàn công tố, mắt dõi theo chiếc phong bì, ngón cái tay phải xoay tròn nhỏ dưới mép bàn như đang xoay một bánh xe vô hình.

**[LỰA CHỌN 2]**
* **2A (Xuống phòng tang vật lấy chiếc bật lửa ghi 'không rõ chủ' (vật chứng 17))** → `S01_CLUE_HUB` *(đặt cờ LIGHTER_VERIFIED)*
* **2B (Về bục luật sư, xét hỏi chéo Baek)** → `S01_TAUNT`

### S01_TAUNT · Mắt tôi mười trên mười · 27s

*Phiên tiếp tục: Từ `S01`, `S01_INSPECT`, `S01_CLUE_HUB`*

> Phiên tòa tiếp tục. Bà Baek đập tay lên ngực thề mắt mình mười trên mười và vẫn thấy rõ áo mưa đỏ. Do-jin nâng tiền cược: trừ khi Ji-yeon chứng minh nhân chứng mù, cha cô ngồi thêm mười năm. Quanh bàn công tố có tiếng cười khẽ.

**S01_TAUNT_A** (8s) — Ji-yeon đứng dậy khỏi bàn biện hộ, hỏi thẳng bà Baek, giọng đều và chậm.

**JI-YEON:** "Bà Baek. Nửa đêm, trời mưa, cách năm mươi mét. Sao bà chắc chiếc áo đó màu đỏ?"

**S01_TAUNT_B** (9s) — Bà Baek vỗ ngực thề mắt mình hoàn hảo rồi chỉ thẳng về phía ghế bị cáo trống, mắt long lanh tự tin.

**BAEK:** "Mười trên mười! Áo đỏ giữa rừng thông xanh, chính mắt tôi thấy!"

**S01_TAUNT_C** (10s) — Do-jin đứng dậy từ bàn công tố, chỉnh cà vạt, nhìn xuống Ji-yeon. Cận Do-jin mỉm cười khinh khỉnh nhìn về bàn biện hộ.

**DO-JIN:** "Trừ khi Luật sư Shin chứng minh nhân chứng bị mù, còn không cha cô ngồi tù thêm mười năm nữa."

**[LỰA CHỌN 3]**
* **3A (Nhận giờ nghỉ, ra hành lang đọc lá đơn công tố đưa)** → `S01_PRESSURE`
* **3B (Thách Do-jin ký cam kết ngay: nếu Baek không phân biệt nổi màu, vụ án sụp)** → `S03`

### S01_CLUE_HUB · Vật chứng số 17 và số 12 · 41s

*Phòng tang vật: Từ `S01_INSPECT`*

> Trong giờ nghỉ ngắn, Ji-yeon xuống phòng tang vật và mở hồ sơ niêm phong mười năm. Vật chứng số 17 là chiếc bật lửa vàng khắc K.D.J (Kwon Do-jin), được ghi 'không rõ chủ sở hữu'; mẫu muội than cháy cùng màu lửa tím với dầu bật lửa oải hương của nó, loại dầu chỉ hội viên Câu lạc bộ Oải Hương Hanyang mới mua được. Vật chứng số 12 là chiếc áo mưa xanh lá của cha cô, chưa ai từng đem ra xét, kèm tấm ảnh hiện trường có hai dấu giày trong muội than. Do-jin đi ngang cửa, nhìn thấy gói trong tay cô và nụ cười không đổi.

**S01_CLUE_HUB_A** (9s) — Ji-yeon (môi khép) nâng gói tang vật trong suốt lên dưới đèn phòng tang vật, ba chữ cái khắc trên vỏ bật lửa hiện rõ. Cận ba chữ K.D.J khắc chìm trên vỏ đồng, nhãn 'ITEM 17' dán bên cạnh.

**JI-YEON (VO):** "Vật chứng số 17. Văn phòng công tố ghi là không rõ chủ. Nhưng chữ khắc là K.D.J: Kwon Do-jin."

**S01_CLUE_HUB_B** (10s) — Ji-yeon đứng bên bàn thí nghiệm thép, vừa đọc sổ nhà cung cấp vừa nói với nhân viên phòng tang vật đứng cạnh; môi cô thấy rõ. Hai ngọn lửa tím nhỏ cháy cạnh nhau trong hai chiếc thìa thép trên bàn thí nghiệm: một từ muội than cũ, một từ dầu bật lửa.

**JI-YEON:** "Cùng màu tím với muội than. Dầu bật lửa oải hương này chỉ Câu lạc bộ Oải Hương Hanyang bán, và chỉ cho hội viên. Kwon là một hội viên."

**S01_CLUE_HUB_C** (12s) — Ji-yeon (môi khép) kéo chiếc hộp bìa cứng từ kệ cao xuống, mở ra: chiếc áo mưa xanh rừng gấp phẳng trong túi tang vật. Cận tấm ảnh hiện trường: hai dấu giày khác nhau in trên nền muội than tím.

**JI-YEON (VO):** "Vật chứng số 12: áo mưa xanh của bố tôi, mười năm trong cái hộp. Thẻ ghi: không ghi màu, lời khai nhân chứng là đủ. Và tấm ảnh này: hai dấu giày. Báo cáo hiện trường chỉ ghi một người."

**S01_CLUE_HUB_D** (10s) — Qua vai Ji-yeon nhòe: Do-jin dừng ở cửa phòng tang vật, nhã nhặn chỉnh khuy măng-sét. Nụ cười của Do-jin đứng yên; mắt anh ta rơi xuống gói bật lửa trong tay Ji-yeon; ngón cái bắt đầu xoay.

**DO-JIN:** "Hai trăm hồ sơ của tôi kết thúc như vụ của bố cô. Chỉ mình ông ấy còn viết thư cảm ơn tôi."

**[LỰA CHỌN 4]**
* **4A (Trở lại phòng xử, tiếp tục xét hỏi chéo Baek)** → `S01_TAUNT`
* **4B (Ra hành lang: Do-jin đang chờ với một lá thư)** → `S01_PRESSURE`

### S01_PRESSURE · Lá thư của cha · 24s

*Hành lang giờ nghỉ: Từ `S01_CLUE_HUB`, `S01_TAUNT`*

> Trong hành lang giờ nghỉ, Do-jin đưa Ji-yeon lá thư của cha: ông mệt rồi, xin con nhận ngày thứ Sáu và nhớ tưới cây oải hương ngoài cổng. Ji-yeon đứng một mình với lá thư. Ở cuối hành lang, Do-jin thì thầm dặn bà Baek điều gì đó về bảy và bốn.

**S01_PRESSURE_A** (8s) — Do-jin bên trái đưa Ji-yeon bên phải phong bì có dấu nhà tù trong hành lang vắng.

**DO-JIN:** "Ông ấy nhờ tôi đưa cô cái này. Đọc đi, đừng phá nốt mùa đông cuối của ông."

**S01_PRESSURE_B** (9s) — Cận những dòng chữ nghiêng ngả của người cha trên tờ nhận tội kèm thư. Ji-yeon (môi khép) đọc từng dòng, ngón cái lướt qua tên của cha ở cuối trang.

**DAE-HO (THƯ, VO):** "Con gái, bố mệt rồi. Nhận ngày thứ Sáu đi con. Và nhớ tưới cây oải hương ngoài cổng."

**S01_PRESSURE_C** (7s) — Cuối hành lang, Do-jin bên trái cúi xuống thì thầm vào tai bà Baek bên phải; bà gật liên tục.

**DO-JIN:** "Bảy. Bốn. Thấy là đọc ngay. Đừng nhìn vào mấy chấm."

**[LỰA CHỌN 5]**
* **5A (Đặt cược tất cả vào mắt Baek: ép Do-jin ký cam kết trước mặt Chánh án)** → `S03`
* **5B (Đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau))** → `S02` *(cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)* · khi bị khóa: Cần xin tòa bảng thử sắc giác niêm phong và hồ sơ mắt của Baek trước
* **5C (Nhận lá đơn của cha: đưa ông về nhà thứ Sáu)** → `END_PLEA`

### S03 · Chữ ký không đọc · 24s

*Buộc ký cam kết: Từ `S01_TAUNT`, `S01_PRESSURE`*

> Ji-yeon xin ghi vào biên bản: nếu nhân chứng không phân biệt nổi đỏ với xanh lá thì toàn bộ cáo trạng sụp đổ. Do-jin cười, ký ngay mà không đọc. Chánh án đọc lại dòng mới hai lần rồi đặt bút xuống từ từ.

**S03_A** (8s) — Ji-yeon (môi khép) trượt tờ cam kết 'SOLE EVIDENCE STIPULATION' qua mặt bàn về phía Do-jin. Cận dòng ký tên còn trống ở cuối tờ cam kết.

**JI-YEON (VO):** "Nếu cả vụ án chỉ là đôi mắt của bà ấy, thì anh ta cứ ký cho đôi mắt đó."

**S03_B** (9s) — Do-jin bật nắp bút, ký vào tờ cam kết mà không đọc, như ban ơn. Cận chữ ký đậm mực đen và dấu đỏ của tòa trên tờ cam kết.

**DO-JIN:** "Cô thêm gì cũng được, luật sư. Chính đôi mắt đó đã đưa cha cô vào tù một lần rồi."

**S03_C** (7s) — Chánh án đọc lại dòng mới thêm vào biên bản lần thứ hai, rồi đặt bút xuống thật chậm.

**[LỰA CHỌN 6]**
* **6A (Rời bàn luật sư, bước tới bục nhân chứng)** → `S03_CONTEMPT_THREAT`
* **6B (Đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau))** → `S02` *(cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)* · khi bị khóa: Cần xin tòa bảng thử sắc giác niêm phong và hồ sơ mắt của Baek trước
* **6C (Xin nghỉ giải lao để lấy hồ sơ mắt của Baek và bộ bảng niêm phong của tòa)** → `S03_RECESS` *(đặt cờ SEALED_PLATE_READY · khi CHƯA có cờ SEALED_PLATE_READY (1A / 6C / 8D))*

### S02 · Hai tấm bảng · 47s

*Thử sắc giác: Từ `S01_PRESSURE`, `S03`, `S03_CONTEMPT_THREAT`, `S03_RECESS`*

> Ji-yeon đặt tấm bảng thử sắc giác thường trước mặt bà Baek. Bà đọc đúng ngay lập tức, không hề nhìn vào các chấm, mà nhìn sang Do-jin, và Do-jin mỉm cười. Ji-yeon không nao núng: cô nhờ thư ký mở phong bì niêm phong. Bà Baek đọc sai. Chánh án đọc lại con số thật cho cả phòng.

**S02_A** (8s) — Qua vai Ji-yeon nhòe đang giơ tấm bảng chấm tròn: bà Baek đọc to ngay lập tức, mắt không nhìn các chấm mà liếc sang bàn công tố. Cận Do-jin mỉm cười nhỏ; ngón cái phải khẽ xoay một vòng.

**BAEK:** "Bảy mươi bốn. Dễ ợt. Tiếp đi?"

**S02_B** (10s) — Ji-yeon (môi khép) không nao núng, hạ tấm bảng đầu tiên xuống mặt bàn.

**JI-YEON (VO):** "Bà ấy đọc trước khi tôi hạ tấm bảng xuống. Có người đã cho bà con số đó. Bà không nhìn mấy chấm, chỉ nhìn anh ta. Ngón cái anh ta cứ xoay mỗi khi anh ta thắng."

**S02_C** (10s) — Ji-yeon nhìn thẳng về ghế chánh án, không liếc sang Do-jin, và nói. Cận bàn tay thư ký kéo mở dán niêm phong đỏ trên phong bì 'SEALED LAB PLATE'.

**JI-YEON:** "Cảm ơn bà. Thư ký, xin mở tấm bảng niêm phong. Tấm mà không ai trong phòng này từng thấy."

**S02_D** (9s) — Ji-yeon bên trái giơ tấm bảng thứ hai; bà Baek bên phải nheo mắt, môi mấp máy tìm con số. Toàn cảnh phòng xử: hai mươi mấy người dự khán im phăng phắc, Do-jin cứng đờ ở bàn công tố.

**BAEK:** "Bảy, không, không. Là bảy mươi. Sao ai cũng nhìn tôi?"

**S02_E** (10s) — Chánh án chồm người tới, nhìn xuống bục nhân chứng, giọng trầm.

**CHÁNH ÁN:** "Tấm bảng ghi hai mươi chín. Toàn bộ vụ án của công tố dựa vào đôi mắt này. Thư ký, ghi vào biên bản: nhân chứng đọc là bảy mươi."

**[LỰA CHỌN 7]**
* **7A (Quay sang bàn công tố, đặt chiếc bật lửa 'không rõ chủ' (vật chứng 17) xuống trước mặt Do-jin)** → `S02_LIGHTER_CONFRONT` *(cần cờ LIGHTER_VERIFIED: đi 2A hoặc 7C)* · khi bị khóa: Cần lấy chiếc bật lửa (vật chứng 17) và áo mưa của bố (vật chứng 12) từ phòng tang vật trước
* **7B (Dừng ở đây: nhận trắng án cho cha, và Do-jin được tự do)** → `END_BITTERSWEET`
* **7C (Xin tòa nghỉ giải lao, xuống phòng tang vật lấy chiếc bật lửa 'không rõ chủ' (vật chứng 17))** → `S02_RECESS` *(đặt cờ LIGHTER_VERIFIED · khi CHƯA có cờ LIGHTER_VERIFIED (2A / 7C))*

### S03_CONTEMPT_THREAT · Ba mươi giây · 26s

*Công tố đòi trục xuất: Từ `S03`*

> Thấy Ji-yeon đứng dậy với tập hồ sơ khép kín, Do-jin phản đối ầm ĩ và đòi cảnh vệ đưa cô ra khỏi phòng xử. Chánh án giơ tay chặn cảnh vệ nhưng chỉ cho cô ba mươi giây. Ji-yeon dừng trước bục nhân chứng, nghĩ về ba nghìn sáu trăm ngày cha cô đã chờ.

**S03_CONTEMPT_THREAT_A** (9s) — Do-jin bên trái bật dậy chỉ vào Ji-yeon bên phải, đòi cảnh vệ chặn cô lại. Chánh án giơ tay chặn cảnh vệ, vẫn nhìn thẳng vào Ji-yeon.

**DO-JIN:** "Phản đối! Bên bào chữa đang biến một nhân chứng đã tuyên thệ thành vật thí nghiệm. Mời cô ta ra ngoài!"

**S03_CONTEMPT_THREAT_B** (10s) — Chánh án giữ chiếc búa gỗ lơ lửng trên mặt bàn, nhìn thẳng xuống Ji-yeon.

**CHÁNH ÁN:** "Luật sư Shin, công tố viên đã ký rằng cả vụ án của anh ta chính là đôi mắt này. Cô có ba mươi giây để cho tòa thấy chúng. Sau đó chính tôi cho đưa cô ra."

**S03_CONTEMPT_THREAT_D** (7s) — Ji-yeon (môi khép) dừng trước bục nhân chứng và hít một hơi dài.

**JI-YEON (VO):** "Bố đã chờ ba nghìn sáu trăm ngày. Tôi làm được ba mươi giây."

**[LỰA CHỌN 8]**
* **8A (Đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau))** → `S02` *(cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)* · khi bị khóa: Cần xin tòa bảng thử sắc giác niêm phong và hồ sơ mắt của Baek trước
* **8B (Không dùng bảng. Hỏi Baek như một người bà: chiếc cặp của cháu màu gì?)** → `END_REDEEM` *(cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)* · khi bị khóa: Cần có hồ sơ mắt của Baek trước (xin giờ nghỉ giải lao)
* **8C (Rút lui trước áp lực của Do-jin)** → `END_KARMA` *(khi CHƯA có cờ SEALED_PLATE_READY (1A / 6C / 8D))*
* **8D (Xin Chánh án nghỉ giải lao để lấy hồ sơ mắt của Baek và bộ bảng niêm phong của tòa)** → `S03_RECESS` *(đặt cờ SEALED_PLATE_READY · khi CHƯA có cờ SEALED_PLATE_READY (1A / 6C / 8D))*

### S03_RECESS · Giờ nghỉ ở quầy thư ký · 24s

*Nghỉ giải lao: Từ `S03`, `S03_CONTEMPT_THREAT`*

> Chánh án cho nghỉ giải lao. Ở quầy thư ký sau phòng tang vật, Ji-yeon mở hồ sơ khám mắt của bà Baek và thấy dòng 'miễn thử màu theo yêu cầu của công tố' từ mười năm trước. Cô không tự chọn bảng: cô nhờ thư ký tòa rút một tấm từ bộ niêm phong, để chính cô cũng không biết con số trên đó. Do-jin đứng dựa tường hành lang, ngón cái xoay một vòng nhỏ.

**S03_RECESS_A** (8s) — Ji-yeon (môi khép) lật tập hồ sơ khám mắt của nhân chứng ở quầy thư ký, ngón tay dừng ở một dòng. Cận dòng 'COLOR VISION: DEFICIENT - TEST WAIVED' bị gạch vàng trên trang hồ sơ.

**JI-YEON (VO):** "Thị lực màu: kém. Bài thử được miễn theo yêu cầu của công tố. Mười năm trước."

**S03_RECESS_B** (10s) — Ji-yeon xoay nghiêng ba phần tư về phía quầy thư ký, hai tay chắp sau lưng, nhìn thư ký và nói; môi cô thấy rõ. Cận phong bì niêm phong nhãn 'SEALED LAB PLATE' nằm trên quầy thư ký, dấu đỏ còn nguyên.

**JI-YEON:** "Thư ký, xin tự rút một tấm từ bộ bảng đã niêm phong của tòa. Tôi sẽ không biết con số trên đó."

**S03_RECESS_C** (6s) — Do-jin dựa tường hành lang ngoài quầy thư ký, mắt dõi theo chiếc phong bì, ngón cái tay phải xoay tròn nhỏ như đang xoay một bánh xe vô hình.

**[LỰA CHỌN 9]**
* **9A (Về phòng xử, đưa bảng thử sắc giác cho Baek (bảng thường trước, bảng niêm phong sau))** → `S02` *(cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)* · khi bị khóa: Cần xin tòa bảng thử sắc giác niêm phong và hồ sơ mắt của Baek trước
* **9B (Không dùng bảng. Hỏi Baek như một người bà: chiếc cặp của cháu màu gì?)** → `END_REDEEM` *(cần cờ SEALED_PLATE_READY: đi 1A hoặc 6C hoặc 8D)* · khi bị khóa: Cần có hồ sơ mắt của Baek trước (xin giờ nghỉ giải lao)

### S02_LIGHTER_CONFRONT · Chủ sở hữu không rõ · 28s

*Đối chất vật chứng: Từ `S02`, `S02_RECESS`*

> Ji-yeon đặt gói vật chứng số 17 lên bàn công tố trước mặt Do-jin, hỏi anh ta có còn nói chủ sở hữu là không rõ. Do-jin không chạm vào, chỉ gõ một ngón tay xuống bàn, nói chưa từng thấy chiếc bật lửa đó trong đời và cười mỏng: ai cũng mua được chữ khắc. Ji-yeon nhìn sang bà Baek đang run rẩy trong khi cháu bà chờ ngoài cửa và hiểu cô sắp đẩy bà ngã cùng anh ta.

**S02_LIGHTER_CONFRONT_A** (10s) — Ji-yeon bên trái đặt gói tang vật bật lửa lên bàn công tố, ngay trước mặt Do-jin bên phải. Cận túi tang vật có nhãn 'ITEM 17' nằm trên mặt bàn gỗ bóng.

**JI-YEON:** "Vật chứng số 17, thưa Công tố viên. Văn phòng anh ghi là không rõ chủ. Hôm nay anh vẫn nói vậy chứ?"

**S02_LIGHTER_CONFRONT_B** (10s) — Do-jin không chạm vào gói tang vật, chỉ gõ nhẹ một ngón tay xuống bàn, cười mỏng.

**DO-JIN:** "Tôi chưa từng thấy chiếc bật lửa đó trong đời. Ai cũng mua được chữ khắc, Luật sư Shin."

**S02_LIGHTER_CONFRONT_C** (8s) — Ji-yeon (môi khép) không nhìn Do-jin mà nhìn bà Baek đang run rẩy ôm chiếc cặp khủng long.

**JI-YEON (VO):** "Nếu tôi ép bây giờ, bà ấy ngã cùng anh ta. Cháu bà đang chờ ngoài cửa phòng này."

**[LỰA CHỌN 10]**
* **10A (Đẩy tiếp dù bà Baek có thể ngã cùng anh ta: xin Chánh án hạ đèn)** → `S04_BROADCAST` *(cần cờ LIGHTER_VERIFIED: đi 2A hoặc 7C)* · khi bị khóa: Cần lấy chiếc bật lửa (vật chứng 17) và áo mưa của bố (vật chứng 12) từ phòng tang vật trước
* **10B (Dừng ở đây: nhận trắng án, bà Baek được yên, Do-jin vẫn tự do)** → `END_BITTERSWEET`

### S02_RECESS · Giờ nghỉ dưới phòng tang vật · 41s

*Nghỉ giải lao: Từ `S02`*

> Chánh án cho nghỉ giải lao. Dưới phòng tang vật, Ji-yeon mở hồ sơ niêm phong mười năm. Vật chứng số 17 là chiếc bật lửa vàng khắc K.D.J, được ghi 'không rõ chủ'; K.D.J là Kwon Do-jin, hội viên Câu lạc bộ Oải Hương Hanyang, nơi duy nhất bán thứ dầu bật lửa oải hương cháy lửa tím này. Vật chứng số 12 là chiếc áo mưa xanh lá của cha cô, thẻ ghi 'không ghi màu, lời khai nhân chứng là đủ', kèm tấm ảnh hiện trường có hai dấu giày trong muội than. Do-jin đi ngang cửa, nhìn thấy gói trong tay cô và nụ cười không đổi.

**S02_RECESS_A** (9s) — Ji-yeon (môi khép) nâng gói tang vật trong suốt lên dưới đèn phòng tang vật, ba chữ cái khắc trên vỏ bật lửa hiện rõ. Cận ba chữ K.D.J khắc chìm trên vỏ đồng, nhãn 'ITEM 17' dán bên cạnh.

**JI-YEON (VO):** "Vật chứng số 17: văn phòng công tố ghi là không rõ chủ. Nhưng chữ khắc là K.D.J: Kwon Do-jin."

**S02_RECESS_B** (10s) — Ji-yeon đứng bên bàn thí nghiệm thép, vừa đọc sổ nhà cung cấp vừa nói với nhân viên phòng tang vật đứng cạnh; môi cô thấy rõ. Hai ngọn lửa tím nhỏ cháy cạnh nhau trong hai chiếc thìa thép trên bàn thí nghiệm: một từ muội than cũ, một từ dầu bật lửa.

**JI-YEON:** "Cùng màu tím với muội than. Dầu bật lửa oải hương này chỉ Câu lạc bộ Oải Hương Hanyang bán, và chỉ cho hội viên. Kwon là một hội viên."

**S02_RECESS_C** (12s) — Ji-yeon (môi khép) kéo chiếc hộp bìa cứng từ kệ cao xuống, mở ra: chiếc áo mưa xanh rừng gấp phẳng trong túi tang vật. Cận tấm ảnh hiện trường: hai dấu giày khác nhau in trên nền muội than tím.

**JI-YEON (VO):** "Vật chứng số 12: áo mưa xanh của bố tôi. Thẻ ghi: không ghi màu, lời khai nhân chứng là đủ. Và một tấm ảnh: hai dấu giày trong muội than. Báo cáo hiện trường chỉ ghi một người."

**S02_RECESS_D** (10s) — Qua vai Ji-yeon nhòe: Do-jin dừng ở cửa phòng tang vật, nhã nhặn chỉnh khuy măng-sét. Nụ cười của Do-jin đứng yên; mắt anh ta rơi xuống gói bật lửa trong tay Ji-yeon; ngón cái bắt đầu xoay.

**DO-JIN:** "Hai trăm hồ sơ của tôi kết thúc như vụ của bố cô. Chỉ mình ông ấy còn viết thư cảm ơn tôi."

**[LỰA CHỌN 11]**
* **11A (Về phòng xử, đặt chiếc bật lửa vật chứng 17 xuống trước mặt Do-jin)** → `S02_LIGHTER_CONFRONT`
* **11B (Về phòng xử, bỏ qua đối chất: xin Chánh án hạ đèn ngay)** → `S04_BROADCAST` *(cần cờ LIGHTER_VERIFIED: đi 2A hoặc 7C)* · khi bị khóa: Cần lấy chiếc bật lửa (vật chứng 17) và áo mưa của bố (vật chứng 12) từ phòng tang vật trước

### S04_BROADCAST · Một cánh tay giơ lên trong bóng tối · 76s

*Hạ đèn: Từ `S02_RECESS`, `S02_LIGHTER_CONFRONT`*

> Ji-yeon treo chiếc áo mưa xanh của cha và chiếc áo đỏ y hệt cô nhờ may lên lan can cuối phòng, xin Chánh án hạ đèn xuống mức ánh sáng của đêm cháy, rồi nói rõ điều kiện thử: trong ánh sáng đó không ai trong phòng gọi nổi màu một chiếc áo, riêng bà Baek thề là gọi được. Chánh án hỏi ai nhìn ra áo nào màu đỏ thì giơ tay. Cả phòng ngồi im; chỉ có bà Baek giơ tay, mắt lia khắp phòng tối tìm một gương mặt, còn viên cảnh vệ bên bục đứng bất động, không gật. Chánh án bảo bà chỉ chiếc màu đỏ: ngón tay bà chỉ thẳng vào chiếc áo xanh rừng. Đèn sáng lại, Chánh án hỏi bà vừa tìm ai; bà thì thào rằng bà tưởng sẽ có người báo trước. Do-jin đứng im, hai tay đặt phẳng trên bàn, ngón cái không còn xoay.

**S04_BROADCAST_A** (12s) — Ji-yeon quay về phía ghế chánh án, nét mặt bình tĩnh, nói rõ từng chữ. Toàn cảnh lan can cuối phòng xử: chiếc áo mưa xanh rừng và chiếc áo đỏ thắm y hệt treo cạnh nhau.

**JI-YEON:** "Thưa Chánh án, xin hạ đèn xuống mức ánh sáng đêm cháy. Đây là vật chứng số 12 và chiếc y hệt tôi nhờ may màu đỏ."

**S04_BROADCAST_B** (10s) — Chánh án gật đầu ra hiệu cho cảnh vệ hạ đèn, giọng trầm và chậm. Toàn cảnh phòng xử tối dần dưới ánh sáng xám của cửa sổ mưa, hai chiếc áo mưa chỉ còn là hai bóng tối ở cuối phòng.

**CHÁNH ÁN:** "Hạ đèn xuống. Ai trong phòng này nhìn ra áo nào màu đỏ, xin giơ tay."

**S04_BROADCAST_C** (12s) — Ji-yeon đứng ở bàn biện hộ trong ánh sáng mờ, nói đều và chậm, một tay giơ về phía viên cảnh vệ bên bục nhân chứng. Toàn cảnh phòng xử mờ: khán giả nheo mắt nhìn hai bóng áo ở lan can cuối phòng; viên cảnh vệ ria xám bên bục đứng bất động, hai tay khoanh.

**JI-YEON:** "Trong ánh sáng này, không ai trong phòng gọi nổi màu một chiếc áo. Bà Baek thì thề là gọi được. Cảnh vệ, xin đứng yên trong lúc thử."

**S04_BROADCAST_D** (10s) — Cận bà Baek trong ánh sáng mờ: mắt lia khắp phòng tối tìm một gương mặt, liếc viên cảnh vệ ria xám đứng im không gật, chỉ thấy bóng người. Cả phòng xử ngồi im, mọi cánh tay đều hạ xuống; chỉ có một cánh tay giơ lên trên bục nhân chứng, tay bà Baek. Cận Do-jin đứng im trong bóng tối, hai tay đặt phẳng trên bàn, ngón cái bất động, mặt quay đi khỏi bục nhân chứng.

**S04_BROADCAST_E** (9s) — Chánh án nhìn xuống bục nhân chứng trong phòng tối, giọng đều. Qua vai bà Baek: cánh tay run rẩy giơ thẳng, ngón trỏ chỉ vào chiếc áo xanh rừng ở cuối phòng; chiếc áo đỏ nằm ngay cạnh.

**CHÁNH ÁN:** "Bà Baek, chỉ có bà giơ tay. Giờ bà chỉ vào chiếc áo màu đỏ giúp tòa."

**S04_BROADCAST_F** (8s) — Đèn phòng xử sáng lại; Chánh án nhìn xuống bục nhân chứng, giọng đều. Cận bà Baek mặt tái, tay vẫn giơ, ngón vẫn chỉ vào áo xanh, mắt trượt sang bàn công tố.

**CHÁNH ÁN:** "Nhân chứng vừa nãy đang tìm một người. Là ai vậy, bà Baek?"

**S04_BROADCAST_G** (7s) — Bà Baek thì thào, mắt vẫn dán vào bàn công tố, cánh tay chậm rãi hạ xuống. Toàn cảnh cuối phòng dưới đèn đầy đủ: chiếc áo xanh rừng và chiếc áo đỏ thắm rực rỡ trên lan can, cả phòng nhìn chằm chằm.

**BAEK:** "Tôi tưởng sẽ có người báo trước cho tôi."

**S04_BROADCAST_H** (8s) — Do-jin đứng thẳng ở bàn công tố, giọng đều như đọc báo cáo, hai tay đặt phẳng trên mặt bàn, ngón cái đã dừng hẳn.

**DO-JIN:** "Mười năm trước cảnh sát đã dặn bà ấy, thưa Chánh án. Đó là lỗi của họ, không phải của tôi."

**[LỰA CHỌN 12]**
* **12A (Thách Do-jin tự tay bật chiếc bật lửa ngay trước mặt cha cô)** → `S06_BOSS_SHOWDOWN`
* **12B (Dừng ở đây: nhận trắng án trong khi Do-jin đổ lỗi cho cảnh sát và vẫn đứng đó)** → `END_BITTERSWEET_EXPOSED`

### S06_BOSS_SHOWDOWN · Ngọn lửa dưới mũi người cha · 92s

*Thách bật lửa: Từ `S04_BROADCAST`*

> Chánh án cho dẫn bị cáo Dae-ho từ phòng giam vào ghế bị cáo, lần đầu tiên ngồi vào đó; ông ôm ngực khi ngồi xuống, cảnh vệ phải đỡ khuỷu tay. Ji-yeon thử bật chiếc bật lửa ba lần mới lên rồi thách Do-jin bật chiếc bật lửa mà văn phòng anh ghi là không rõ chủ. Anh ta từ chối: 'Tôi không chạm vào vật chứng.' Đồng hồ chỉ mười hai giờ; Chánh án nói micro bàn đã thu lời hẹn thứ Sáu của anh, lời hẹn ấy giờ vô hiệu, và đòi anh bật lửa hoặc nói vì sao không thể. Búa gõ một tiếng, hàm Do-jin siết lại, và anh ta cầm bật lửa để chứng minh nó chẳng nói lên gì, gạt ngón cái một cái quen tay: ngọn lửa tím bay mùi oải hương tới chỗ người cha. Ji-yeon nói cô cần ba lần, anh chỉ cần một. Anh ta đáp một ngọn lửa không chứng minh gì; Chánh án đáp ngón cái của anh thì nhớ. Ông Dae-ho nhận ra mùi khói của đêm đó và kể điều ông chưa từng kể với ai: ông chỉ thấy một ngón cái lăn bánh xe.

**S06_BOSS_SHOWDOWN_A** (9s) — Hai cảnh vệ dẫn ông Dae-ho tóc bạc tới chiếc ghế bị cáo; ông ôm ngực ngồi xuống lần đầu tiên, một cảnh vệ đỡ khuỷu tay, Ji-yeon quay lại nhìn. Cận bàn tay trái có vết bỏng nhạt của ông Dae-ho nhặt cành oải hương khô trên mặt ghế lên.

**S06_BOSS_SHOWDOWN_B** (10s) — Ji-yeon vừa phải bật ba lần mới lên lửa chiếc bật lửa vàng, gập nắp, đưa nó ra khỏi túi qua bàn công tố cho Do-jin, vừa đưa vừa nói. Cận Do-jin nhìn chằm chằm vào chiếc bật lửa đưa tới trước mặt, hàm siết, môi khép.

**JI-YEON:** "Công tố viên Kwon. Văn phòng anh ghi là không rõ chủ. Vậy anh sẽ không ngại bật nó lên."

**S06_BOSS_SHOWDOWN_C** (8s) — Do-jin rụt hai tay khỏi mặt bàn, giấu xuống dưới, vừa rụt vừa nói. Cận Ji-yeon giữ nguyên tư thế, môi khép, chiếc bật lửa vẫn đưa ra trước mặt cô.

**DO-JIN:** "Tôi không chạm vào vật chứng."

**S06_BOSS_SHOWDOWN_D** (12s) — Chánh án liếc đồng hồ tường, gõ vào micro bàn, đặt hai tay lên mặt bàn gỗ, nhìn thẳng xuống Do-jin không chớp mắt và nói. Cận Do-jin: ngón cái tay phải bắt đầu xoay một vòng nhỏ trên ngón trỏ.

**CHÁNH ÁN:** "Micro trên bàn đã thu lời hẹn thứ Sáu của anh, Công tố viên. Đã trưa, và lời hẹn đó vô hiệu. Bật lên, hoặc nói vì sao anh không thể."

**S06_BOSS_SHOWDOWN_E** (11s) — Cận đồng hồ tường chỉ đúng mười hai giờ, tiếng chuông trưa điểm. Búa gõ một tiếng; Do-jin cầm chiếc bật lửa như để chứng minh nó chẳng nói lên gì, ngón cái gạt bánh xe một lần, ngọn lửa bật lên ngay; anh nhìn xuống tay mình. Cận ngọn lửa tím ổn định trên chiếc bật lửa mở nắp trong tay Do-jin, làn khói oải hương mỏng cuộn lên. Cận ông Dae-ho ngẩng đầu, mũi phập phồng, mắt ướt dần khi mùi khói đi tới chỗ ông.

**S06_BOSS_SHOWDOWN_F** (8s) — Ji-yeon bên trái nói qua bàn công tố với Do-jin bên phải, chiếc bật lửa đang cháy trong tay anh ta nằm giữa hai người. Cận ngón cái tay phải của Do-jin vẫn đặt trên bánh xe chiếc bật lửa đang cháy, bất động.

**JI-YEON:** "Tôi phải bật ba lần mới lên lửa. Anh chỉ cần một lần."

**S06_BOSS_SHOWDOWN_G** (6s) — Do-jin đặt chiếc bật lửa đang cháy xuống mặt bàn công tố, ngón cái là thứ rời bánh xe sau cùng, nụ cười gượng khi nói với ghế chánh án.

**DO-JIN:** "Một ngọn lửa không chứng minh gì, thưa Chánh án."

**S06_BOSS_SHOWDOWN_H** (5s) — Chánh án nhìn xuống bàn công tố, nói khẽ và chậm.

**CHÁNH ÁN:** "Không. Nhưng ngón cái của anh thì nhớ."

**S06_BOSS_SHOWDOWN_I** (12s) — Ông Dae-ho nghiêng người về phía trước trên ghế bị cáo, cành oải hương khô trên tay, giọng khàn nhưng rõ, nói với cả hội đồng xét xử.

**DAE-HO:** "Oải hương. Đêm đó khói có mùi oải hương. Tôi không thấy mặt hắn, chỉ thấy một ngón cái lăn bánh xe. Tay tôi bị bỏng vì đẩy cánh cửa."

**S06_BOSS_SHOWDOWN_J** (11s) — Chánh án nhìn xuống bàn công tố, hỏi chậm và rõ. Cận Do-jin: ngón cái dừng cứng giữa một vòng xoay, mắt liếc sang viên cảnh vệ ria xám bên cửa; môi khép.

**CHÁNH ÁN:** "Sổ sách câu lạc bộ cháy cùng cái kho đó, Công tố viên. Dầu oải hương nào đã châm lửa, nếu không phải của anh?"

**[LỰA CHỌN 13]**
* **13A (Để cha đặt lá nhận tội lại lên chính chiếc ghế của ông)** → `END_TRUE_SUPREME`
* **13B (Giao cho Chánh án: đội điều tra đặc biệt xem xét hai trăm hồ sơ của Do-jin)** → `END_TRUE_PROSECUTOR`

### S06_REPLAY · Ghế của cha · 8s

*Quay lại ghế bị cáo: Từ (chỉ vào qua nút quay lại)*

> Phòng xử vẫn ở giây phút trước phán quyết: ông Dae-ho ngồi trên ghế bị cáo với cành oải hương trên đầu gối, chiếc bật lửa đã gập nắp nằm trên bàn công tố, Do-jin ngồi im hai tay đặt phẳng. Ji-yeon chọn lại: để cha đặt lá nhận tội xuống, hay giao hai trăm hồ sơ cho Chánh án.

**S06_REPLAY_A** (8s) — Ông Dae-ho ngồi trên ghế bị cáo, cành oải hương khô trên đầu gối; chiếc bật lửa đã gập nắp nằm trên bàn công tố, Do-jin ngồi hai tay đặt phẳng. Cận bàn tay có vết bỏng của ông Dae-ho đặt lá nhận tội lên đầu gối cạnh cành oải hương, ngón tay do dự.

**[LỰA CHỌN 14]**
* **14A (Để cha đặt lá nhận tội lại lên chính chiếc ghế của ông)** → `END_TRUE_SUPREME`
* **14B (Giao cho Chánh án: đội điều tra đặc biệt xem xét hai trăm hồ sơ của Do-jin)** → `END_TRUE_PROSECUTOR`

---

### HỆ THỐNG KẾT CỤC

#### END_PLEA · SPECIAL ENDING – Về nhà ngày thứ Sáu, mang tên có tội *(Kết phụ)*

Ji-yeon rút đơn kháng cáo. Đúng nhát chuông trưa, Do-jin đóng dấu 'ACCEPTED' lên lá nhận tội của cha cô. Thứ Sáu, ông Dae-ho nhận giấy trả tự do ngay tại hành lang tòa, nơi ai cũng quay mặt đi. Ông vẫn là kẻ phóng hỏa trong hồ sơ, mãi mãi.

**END_PLEA_A** (6s) — Cận con dấu 'ACCEPTED' đóng xuống lá nhận tội có chữ ký run rẩy của người cha.

**END_PLEA_B** (7s) — Ông Dae-ho đứng giữa hành lang đá của tòa sáng thứ Sáu, túi nhựa trên tay; hai thư ký tòa quay mặt đi, tránh sang sát bức tường bên kia.

**DAE-HO:** "Bố được tự do rồi con gái. Sao không ai nhìn bố?"

**END_PLEA_C** (11s) — Ji-yeon (môi khép) nhìn bố đi chậm xuống hành lang; cành oải hương buộc dây gai trong tay cô đã khô đen, vụn ra.

**JI-YEON (VO):** "Bố được tự do. Cũng là kẻ có tội mãi mãi. Tôi đã ký cả điều đó."

*Sau kết cục: ⏪ Quay lại: đừng nhận lá đơn, ép Do-jin ký cam kết trước mặt Chánh án → `S03` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET · BITTERSWEET ENDING – Trắng án không lời xin lỗi *(Bittersweet)*

Chánh án tuyên bố nhân chứng bị loại và cha của Ji-yeon được trắng án. Nhưng Do-jin đổ mọi thứ lên một bà lão lẫn lộn và ký giấy trả tự do bằng bàn tay vẫn không run. Ông Dae-ho bước một mình dọc hành lang tòa lúc rạng sáng, tay xách túi nhựa, không ai xin lỗi ông.

**END_BITTERSWEET_A** (8s) — Do-jin ký giấy trả tự do bằng bàn tay vững chãi, nói như đọc diễn văn.

**DO-JIN:** "Một sai sót đáng tiếc của một bà lão lẫn lộn. Viện công tố vô cùng lấy làm tiếc."

**END_BITTERSWEET_B** (7s) — Ông Dae-ho một mình đi dọc hành lang đá của tòa lúc rạng sáng, một túi nhựa trong tay, nhìn quanh tìm một gương mặt.

**END_BITTERSWEET_C** (11s) — Ji-yeon (môi khép) đứng một mình ở hành lang tòa vắng, nhìn tờ giấy trả tự do có chữ ký của Do-jin.

**JI-YEON (VO):** "Bố tôi được tự do. Kẻ bà ấy nhìn thay cho mấy chấm lại là người ký giấy thả ông. Tôi dừng sớm mất một câu hỏi."

*Sau kết cục: Đổi ý, không dừng nữa: xin Chánh án hạ đèn phòng xử xuống ánh sáng đêm cháy → `S04_BROADCAST` · [⏪ Quay lại] Xuống phòng tang vật lấy chiếc bật lửa 'không rõ chủ' (vật chứng 17) và áo mưa của bố (vật chứng 12) → `S02_RECESS` · Chơi lại từ đầu → `S01`*

#### END_REDEEM · REDEMPTION ENDING – Màu chiếc cặp *(Redemption)*

Ji-yeon không rút bảng nào. Cô quỳ một chân trước bục và hỏi bà Baek một câu của người bà: chiếc cặp bà ôm trên đầu gối màu gì? Bà Baek nói đỏ rồi nói xanh, rồi bật khóc: bà chưa bao giờ biết các màu, chỉ biết con khủng long trên cặp. Bà tự rút lời khai trước mặt Chánh án. Do-jin chưa bị đụng tới, và phiên tòa vẫn phải tiếp tục.

**END_REDEEM_A** (8s) — Ji-yeon bên trái quỳ một chân trước bục, nói thật nhẹ với bà Baek bên phải đang ôm chiếc cặp khủng long.

**JI-YEON:** "Bà Baek, chiếc cặp trên đầu gối bà, của cháu bà. Nó màu gì?"

**END_REDEEM_B** (11s) — Bà Baek vừa nói vừa bật khóc, ngón tay lần theo hình con khủng long trên chiếc cặp. Cận Do-jin ngồi chết lặng ở bàn công tố, ngón cái đã ngừng xoay, mắt không dám nhìn lên bục nhân chứng.

**BAEK:** "Đỏ. Không, xanh. Tôi chỉ biết trên nó có con khủng long. Tôi chưa bao giờ biết màu. Họ bảo tôi là màu đỏ."

**END_REDEEM_C** (12s) — Chánh án hạ búa xuống, nhẹ như ghi nhận, rồi nhìn sang bàn công tố nơi Do-jin ngồi bất động. Cận Ji-yeon (môi khép) đứng lên chậm rãi ở bàn biện hộ, thở ra như lần đầu sau cả buổi sáng.

**CHÁNH ÁN:** "Lời khai của bà Baek Soon-ja được rút theo yêu cầu của chính bà. Tòa sẽ tiếp tục."

*Sau kết cục: Quay lại lúc cô đưa bảng thử sắc giác cho bà Baek → `S02` · Chơi lại từ đầu → `S01`*

#### END_KARMA · BAD ENDING (KARMA) – Kháng cáo bị bác *(Karma)*

Ji-yeon lùi lại trước áp lực của Do-jin. Chánh án bác đơn kháng cáo, và dấu đỏ 'DISMISSED' đóng lên hồ sơ của cha cô. Cô chưa từng kiểm tra mắt của nhân chứng duy nhất.

**END_KARMA_A** (6s) — Cận dấu đỏ 'DISMISSED' đóng xuống bìa hồ sơ của cha Ji-yeon.

**END_KARMA_B** (9s) — Do-jin đóng tập hồ sơ, mỉm cười, quay đi.

**DO-JIN:** "Mười năm nữa mình lại gặp nhau, luật sư. Mùa đông này nhớ giữ ấm cho ông ấy."

**END_KARMA_C** (11s) — Ji-yeon (môi khép) ngồi một mình ở bàn biện hộ trong phòng xử vắng, nhìn chiếc ghế bị cáo trống và cành oải hương khô trên đó.

**JI-YEON (VO):** "Tôi chưa từng kiểm tra mắt bà ấy. Tôi còn chưa xin hồ sơ. Lẽ ra tôi phải xin ngay từ đầu."

*Sau kết cục: Quay lại xin tòa nghỉ giải lao lấy hồ sơ mắt của Baek → `S03_RECESS` · Chơi lại từ đầu → `S01`*

#### END_BITTERSWEET_EXPOSED · BITTERSWEET ENDING – Trắng án, chiếc bật lửa còn trong túi *(Bittersweet)*

Ji-yeon dừng lại ngay sau khi bà Baek chỉ nhầm áo. Dưới ánh đèn sáng, Do-jin đổ cho cảnh sát đã dặn bà ngày xưa và ký giấy trả tự do bằng bàn tay vẫn không run; Chánh án tuyên cha cô trắng án. Ông Dae-ho bước ra hành lang một mình, Ji-yeon theo sau với chiếc bật lửa còn trong túi áo: cô chưa bao giờ buộc Do-jin bật nó.

**END_BITTERSWEET_EXPOSED_A** (8s) — Chánh án bên trái nói xuống Do-jin bên phải đang ký giấy trả tự do bằng bàn tay vững, không ngẩng đầu.

**CHÁNH ÁN:** "Tòa tuyên ông Shin Dae-ho trắng án. Công tố cứ việc tiếc nuối ngoài hành lang."

**END_BITTERSWEET_EXPOSED_B** (7s) — Ông Dae-ho đi trước dọc hành lang đá của tòa với một túi nhựa trong tay; Ji-yeon đi sau, một tay đặt lên túi áo khoác có gói bật lửa.

**END_BITTERSWEET_EXPOSED_C** (11s) — Ji-yeon (môi khép) đứng một mình ở hành lang tòa vắng, tay đặt lên túi áo, nhìn về cuối hành lang nơi cha vừa đi khuất.

**JI-YEON (VO):** "Bố bước ra tự do. Chiếc bật lửa nằm lại trong túi tôi, chưa từng bật. Tôi đã dừng sớm mất một ngọn lửa."

*Sau kết cục: ⏪ Quay lại lúc đèn sáng lại: đòi Do-jin tự tay bật lửa → `S06_BOSS_SHOWDOWN` · Chơi lại từ đầu → `S01`*

#### END_TRUE_SUPREME · TRUE ENDING – Xanh lá trên bậc thềm *(True)*

Thư ký gập nắp chiếc bật lửa còn cháy, đặt lên bục; Chánh án gõ búa, tuyên ông Dae-ho vô tội và miễn trách nhiệm cho bà Baek vì bà bị dặn lời; bảng tên 'PROSECUTOR KWON' bị thư ký nhấc khỏi bàn công tố. Ông Dae-ho gấp lá nhận tội quanh cành oải hương khô và đặt gói ấy lên chính chiếc ghế bị cáo của mình. Trên bậc thềm tòa, bà Baek quỳ ôm cậu cháu đeo cặp khủng long chạy tới, rồi nhìn lại phía ông Dae-ho và mấp máy xin lỗi. Ji-yeon khoác chiếc áo mưa xanh rừng lên đôi vai gầy của cha: nó rộng thùng thình so với người ông bây giờ. Ông thì thầm, điều ông chưa từng kể với ai.

**END_TRUE_SUPREME_A** (10s) — Thư ký gập nắp chiếc bật lửa còn cháy rồi đặt lên lan can bục; Chánh án gõ búa một lần và nói với ghế bị cáo.

**CHÁNH ÁN:** "Shin Dae-ho, đứng lên. Tòa tuyên ông không có tội. Bà Baek được miễn trách nhiệm; tòa xác định bà đã bị dặn lời."

**END_TRUE_SUPREME_B** (6s) — Bàn tay thư ký nhấc tấm bảng tên 'PROSECUTOR KWON' khỏi bàn công tố; Do-jin ngồi một mình, hai tay đặt phẳng trên mặt gỗ trống.

**END_TRUE_SUPREME_C** (7s) — Ji-yeon đặt lá nhận tội trước mặt cha; ông gấp nó làm ba quanh cành oải hương khô rồi đặt gói ấy lên ghế bị cáo bên cạnh.

**END_TRUE_SUPREME_D** (10s) — Dưới nắng trên bậc thềm tòa, Ji-yeon dìu ông Dae-ho xuống từng bậc; ông nheo mắt nhìn trời.

**JI-YEON:** "Bố nhìn đi. Thông vẫn xanh. Áo của bố chưa bao giờ là màu đỏ."

**END_TRUE_SUPREME_E** (9s) — Toàn cảnh bậc thềm đá: một cậu bé khoảng bảy tuổi chạy lên bậc tới bà Baek; bà quỳ xuống, đeo chiếc cặp khủng long lên vai cậu và hôn lên tóc cậu. Cận bà Baek nhìn qua vai cậu bé về phía ông Dae-ho ngoài khung hình, môi mấp máy một chữ xin lỗi không thành tiếng.

**JI-YEON (VO):** "Bà Baek về nhà với cháu. Không ai trả lại bố tôi mười năm."

**END_TRUE_SUPREME_F** (8s) — Ji-yeon khoác chiếc áo mưa xanh rừng lên vai cha; nó rộng thùng thình trên thân hình gầy, tay áo phủ cả bàn tay có vết bỏng.

**END_TRUE_SUPREME_G** (10s) — Ông Dae-ho thì thầm với con gái giữa hàng thông xanh, mắt nhìn về phía cánh cửa tòa phía sau họ. Cận viên cảnh vệ ria xám ở cửa tòa, rõ nét ở tiền cảnh, khẽ gật một cái với ai đó ngoài khung hình; Ji-yeon đứng sững mờ phía sau.

**DAE-HO:** "Ji-yeon à. Bố thấy ngón cái đó. Bố chưa kể với con ai đã đứng giữ chặt cánh cửa."

*Sau kết cục: ⏪ Quay lại ghế bị cáo: giao cho Chánh án mở hai trăm hồ sơ của Do-jin → `S06_REPLAY` · Chơi lại từ đầu → `S01`*

#### END_TRUE_PROSECUTOR · TRUE ENDING – Hai trăm hồ sơ nữa *(True)*

Ji-yeon không hỏi thêm người cha mệt mỏi. Chánh án tuyên ông Dae-ho vô tội ngay hôm nay, đóng băng hồ sơ của Do-jin và giao hai trăm vụ án có chữ ký anh ta cho tổ điều tra đặc biệt. Từ ô cửa sổ cao của hành lang tòa, Ji-yeon nhìn ông Dae-ho đứng một mình ngoài sân nắng, vẫy cành oải hương lên phía cô, sau lưng ông thư ký đẩy những xe hồ sơ dán nhãn rà soát đặc biệt; trong tập hồ sơ đầu tiên của hai trăm vụ, cô thấy một tấm ảnh chiếc áo mưa xanh khác.

**END_TRUE_PROSECUTOR_A** (11s) — Chánh án đẩy một chồng hồ sơ cũ cao ngất qua mặt bàn, vừa đẩy vừa nói. Cận Ji-yeon (môi khép) thở ra thật chậm, lần đầu sau cả buổi sáng.

**CHÁNH ÁN:** "Tòa tuyên ông Shin Dae-ho vô tội hôm nay. Hai trăm vụ án khác mang chữ ký của công tố viên này, và đợt rà soát bắt đầu từ bây giờ."

**END_TRUE_PROSECUTOR_B** (7s) — Qua ô cửa sổ cao của hành lang, ông Dae-ho đứng một mình giữa sân nắng vẫy cành oải hương khô lên phía Ji-yeon; sau lưng ông thư ký đẩy xe hồ sơ nhãn 'SPECIAL REVIEW'.

**END_TRUE_PROSECUTOR_C** (10s) — Ji-yeon (môi khép) mở tập hồ sơ đầu tiên: ảnh chiếc áo mưa xanh khác, tay áo vá, thẻ ghi số vụ khác, trong túi tang vật.

**JI-YEON (VO):** "Bố bước ra hôm nay. Hai trăm tập hồ sơ vẫn đang chờ. Mà tập đầu tiên đã có thêm một chiếc áo mưa xanh."

*Sau kết cục: ⏪ Quay lại ghế bị cáo: để cha đặt lá nhận tội lên ghế thay vì mở hai trăm hồ sơ → `S06_REPLAY` · Chơi lại từ đầu → `S01`*

---

### Ghi chú lệch chuẩn
* Sinh tự động từ bản compile; lựa chọn "Tua lại / Chơi lại" ở màn kết cục không vẽ trên sơ đồ (ghi dưới mỗi kết cục).
* Nhãn loại kết cục (TRUE / BITTERSWEET / REDEMPTION / BAD (KARMA) / SPECIAL) suy từ tiêu đề kết cục trong `scenes.json`.

# KỊCH BẢN PHÂN NHÁNH — CHIẾC TRÂM GÃY BÊN KHUNG CỬA TUYẾT (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `chiec_tram_gay_ben_khung_cua_tuyet.md`; bản gốc giữ nguyên trên trang.

| Thẻ tập | |
|---|---|
| Thị trường | (bản gốc chưa ghi nước) · cổ trang, phủ Trấn Nam Vương, tên nhân vật Hán-Việt |
| Thể loại · cơ chế | Cổ trang – Tình cảm giằng xé – Yêu hận đan xen & twist bảo vệ ngầm · Vãn Tịch muốn minh oan cho gia tộc; cái giá là phải chọn tin chàng vương gia từng ra lệnh bắt cha mình hay tin vào bằng chứng trong tay. Twist: Cố Diễn giữ mật thư gốc và nửa chiếc trâm ba năm để bảo vệ nàng |
| Chế độ trạng thái | `free` — 2 cờ |
| Bối cảnh chính | A: Thư phòng phủ Trấn Nam Vương, đêm tuyết, hành lang phụ và gian thờ sau thư phòng (S01, S02_A, S02_B, S02_A2, S02_B2, S07_A) · B: Hiên hành lang và sân tuyết, rạng sáng → nắng sớm (S03–S05, S06_B) · C: Điện triều, buổi sáng (S06_A, S06_C — chỉ ở hai nhánh kết) |
| Nhân vật | `van_tich` Vãn Tịch (nữ chính, cổ phục xanh ngọc/trắng ngà, nửa trâm ngọc) · `co_dien` Cố Diễn (vương gia, cổ phục đen thêu chỉ bạc, áo choàng lông). Nội thị và đại thần ấn hạc đỏ chỉ là vai phụ không tên |
| Cờ 1 · `thay_dau_an` · ĐÃ THẤY DẤU ẤN HẠC ĐỎ | **Cờ là gì?** Vãn Tịch đã tự tay xem kỹ nét khắc nửa dấu ấn hạc đỏ trên bản sao (dưới đèn dầu hoặc theo lời chỉ của Cố Diễn), đủ để nhận ra ấn này khi gặp lại. Đặt ở 1B hoặc 2B · đọc ở 4B và 5A · gợi ý khóa: "Nàng chưa tự nhìn kỹ nét khắc dấu hạc đỏ nên chưa đủ chắc để bàn kế." / "She hasn't studied the red-crane seal herself yet." |
| Cờ 2 · `tin_co_dien` · ĐÃ BẮT ĐẦU TIN CỐ DIỄN | **Cờ là gì?** Vãn Tịch đã để Cố Diễn nói hết, hoặc đã chạm vào nửa trâm của chàng — nàng cho chàng một cơ hội. Đặt ở 3A hoặc 4A · đọc ở 5A · gợi ý khóa: "Lòng nàng chưa đủ tin để sánh bước cùng chàng." / "She doesn't trust him enough to stand beside him yet." |
| Kết cục | `END_HAN_HOA_TRONG_TUYET` (Bittersweet, chọn 5B) · `END_KIEP_NAY_KHONG_ROI` (True, chọn 5A, cần cả 2 cờ) · `END_TRAM_VO_TRONG_TUYET` (Bad, chọn 5C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S1["S01 · A: Thư phòng đêm tuyết · Vãn Tịch lật ra bản sao mật thư · Cố Diễn bước vào giữ bọc gấm"] --> C1{"LỰA CHỌN 1: Đối mặt Cố Diễn?"}
    C1 -->|"1A · Giấu chặt bản sao, thách thức"| S2A["S02_A · A: Cố Diễn chặn bàn thư án · chạm tay vết xước"]
    C1 -->|"1B · Đặt bản sao lên bàn, chất vấn (đặt cờ thay_dau_an)"| S2B["S02_B · A: Bản sao dưới đèn dầu · nửa dấu ấn hạc đỏ"]
    S2A --> C2{"LỰA CHỌN 2: Đáp lại thế nào?"}
    C2 -->|"2A · Hất tay chàng, đòi mật thư gốc"| S2A2["S02_A2 · A: Bản sao rơi sát lò than · Cố Diễn lao tay cứu"]
    S2A2 --> S3
    C2 -->|"2B · Hỏi vì sao giữ mật thư ba năm (đặt cờ thay_dau_an)"| S3
    S2B --> C3{"LỰA CHỌN 3: Nghe chàng thế nào?"}
    C3 -->|"3A · Đứng yên nghe chàng nói hết (đặt cờ tin_co_dien)"| S3
    C3 -->|"3B · Cắt lời, đòi xem bọc gấm"| S2B2["S02_B2 · A: Hành lang tối · cánh cửa khép lọt ánh đèn"]
    S2B2 --> S3
    S3["S03 · B: Hiên rạng sáng · mật thư gốc dấu hạc đỏ · hai nửa trâm khớp nhau"] --> C4{"LỰA CHỌN 4: Sau sự thật?"}
    C4 -->|"4A · Đặt tay lên nửa trâm của chàng (đặt cờ tin_co_dien)"| S4A["S04_A · B: Hai nửa trâm kề nhau bên bàn trà"]
    C4 -->|"4B · Cùng lập kế vạch mặt (cần cờ thay_dau_an: đi 1B hoặc 2B)"| S4B["S04_B · B: Mật thư gốc và bản sao trải cạnh nhau · lập kế"]
    C4 -->|"4C · Rơi nước mắt, giữ khoảng lặng"| S4C["S04_C · B: Vãn Tịch một mình trên sân tuyết"]
    S4A --> S5
    S4B --> S5
    S4C --> S5
    S5["S05 · B: Nắng sớm trên sân tuyết · nội thị mang chỉ triệu vào điện"] --> C5{"LỰA CHỌN 5: Trước chuông điện?"}
    C5 -->|"5A · Cùng chàng vào điện đối chất (cần cờ thay_dau_an: đi 1B hoặc 2B; cần cờ tin_co_dien: đi 3A hoặc 4A)"| S6A["S06_A · C: Điện triều · dấu hạc đỏ khớp"]
    C5 -->|"5B · Ở lại phủ chờ tin, không bước vào triều"| S6B["S06_B · B: Hiên phủ · chàng đặt nửa trâm vào tay nàng"]
    C5 -->|"5C · Một mình cầm bản sao vào điện"| S6C["S06_C · C: Điện triều · bản sao bị bác là giả"]
    S6A --> S7A["S07_A · A: Gian thờ sau thư phòng · bài vị gia tộc Vãn · hai nửa trâm kề nhau"]
    S7A --> E2(["ENDING 2 · Kiếp Này Không Rời"])
    S6B --> E1(["ENDING 1 · Hận Hóa Trong Tuyết"])
    S6C --> E3(["ENDING 3 · Trâm Vỡ Trong Tuyết"])
```

---

### S01 · Thư phòng phủ Trấn Nam Vương — Đêm tuyết rơi (~40s)
**Bối cảnh & neo không gian:** Thư phòng cổ gỗ tối màu có giá sách cao, bàn thư án đặt nghiên mực, đèn dầu đồng sáng dịu, cửa sổ gỗ chạm khắc nhìn ra tuyết rơi và cửa gỗ lớn phía sau.

**Ánh sáng & màu sắc:** Ánh đèn dầu vàng ấm hắt lên mặt gỗ hòa với sắc xanh bạc lạnh của tuyết đêm ngoài cửa sổ; tông xanh ngọc – đen trầm – vàng dầu tạo cảm giác vừa sâu lắng vừa nghẹt thở.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Thư phòng yên tĩnh trong đêm tuyết; Vãn Tịch lật ngăn kéo bàn thư án (cổ tay nàng còn một vệt xước mới do cạnh ngăn kéo), rút ra một tờ **bản sao** mật thư bị xé mất một góc, chỉ còn nửa dấu ấn đỏ hình chim hạc.

Shot 2 (Trung cảnh): Cửa gỗ phía sau khẽ mở; Cố Diễn bước vào rũ nhẹ tuyết trên áo choàng, ánh mắt khóa chặt vào Vãn Tịch; tay trái chàng giữ chặt một bọc gấm nhỏ trước ngực, ánh ngọc xanh lấp ló qua lớp vải.

Shot 3 (Cận cảnh): Nửa chiếc trâm ngọc trên tay Vãn Tịch khẽ chạm vào cạnh nghiên mực khi cô giật mình quay lại; ánh mắt Cố Diễn dừng lại rất lâu trên nửa trâm.

Shot 4 (Cận mặt & thoại):

**Cố Diễn:** "Nàng tìm thứ này để giết ta, hay để tự đẩy mình vào chỗ chết?"

**Vãn Tịch:** "Nếu vương gia đã biết ta tới đây, chi bằng hạ lệnh luôn đi — đỡ phải diễn cảnh phu thê giả tạo."

**[LỰA CHỌN 1: Đối mặt Cố Diễn?]**
* **1A** · Giấu chặt bản sao sau lưng, giữ thế cứng rắn thách thức Cố Diễn → `S02_A`
* **1B** · Đặt thẳng bản sao lên bàn, chất vấn Cố Diễn về cái chết của cha mình → `S02_B` (đặt cờ `thay_dau_an`)

### S02_A · Khoảng cách bị thu hẹp bên bàn thư án — Thư phòng (~35s)
**Bối cảnh & neo không gian:** Bàn thư án gỗ tối, giá sách, đèn dầu đồng và cửa sổ tuyết đêm; bản sao vẫn nằm sau lưng Vãn Tịch.

**Ánh sáng & màu sắc:** Ánh đèn dầu chiếu rõ sự giằng xé trên gương mặt hai người khi khoảng cách thu hẹp, bóng đổ đậm trên tường gỗ.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Cố Diễn bước tới chặn ngang trước bàn thư án, bàn tay đưa ra nhưng khựng lại khi chạm vào tay Vãn Tịch.

Shot 2 (Cận cảnh): Ngón tay Cố Diễn khẽ lướt qua vết xước nhỏ trên cổ tay Vãn Tịch; ánh mắt lạnh lùng của chàng thoáng mềm đi một nhịp.

Shot 3 (Cận mặt & thoại):

**Cố Diễn:** "Ta chưa từng muốn nàng hận ta... nhưng sự thật đôi khi còn tàn nhẫn hơn cả hận thù."

**Vãn Tịch:** "Vương gia đừng thương hại ta. Một kẻ mang nợ máu như ngài không có tư cách nói đến hai chữ thương hại."

**[LỰA CHỌN 2: Đáp lại thế nào?]**
* **2A** · Hất tay Cố Diễn ra, đòi chàng trả mật thư gốc bằng mọi giá → `S02_A2`
* **2B** · Đặt câu hỏi trực diện: "Nếu vương gia không hại cha ta, tại sao lại giữ mật thư suốt ba năm?" Cố Diễn lặng đi, kéo mép bản sao ra khỏi tay nàng, chỉ vào nửa dấu hạc đỏ: "Nàng nhìn kỹ cái này." → `S03` (đặt cờ `thay_dau_an`)

### S02_B · Bản sao dưới đèn dầu — Thư phòng (~35s)
**Bối cảnh & neo không gian:** Bản sao mật thư trải trên bàn thư án giữa nghiên mực và đèn dầu; Cố Diễn đứng đối diện bàn, bọc gấm vẫn nằm trong ngực áo chàng.

**Ánh sáng & màu sắc:** Chùm sáng đèn dầu hẹp đổ xuống tờ giấy, phần còn lại của căn phòng chìm trong xanh bạc của tuyết.

**Shot & góc quay:**

Shot 1 (Cận cảnh): Nửa dấu ấn hạc đỏ ở mép tờ giấy bị xé; Cố Diễn nghiêng đèn dầu lại gần, ngón tay lướt qua vết xước trên cổ tay Vãn Tịch rồi khựng lại.

Shot 2 (Trung cảnh): Vãn Tịch ngẩng mặt, đôi mắt ngấn lệ nhưng không chịu cúi đầu.

Shot 3 (Cận mặt & thoại):

**Vãn Tịch:** "Vương gia đừng thương hại ta. Một kẻ mang nợ máu như ngài không có tư cách nói đến hai chữ thương hại."

**Cố Diễn:** "Ta chưa từng muốn nàng hận ta. Nhìn nửa dấu này đi — nó không phải ấn của vương phủ. Cũng không phải của ta."

**[LỰA CHỌN 3: Nghe chàng thế nào?]**
* **3A** · Đứng yên, để Cố Diễn nói hết mà không ngắt lời → `S03` (đặt cờ `tin_co_dien`)
* **3B** · Cắt lời, đòi xem bọc gấm chàng đang giấu trong ngực áo; Cố Diễn chỉ đáp: "Chưa phải lúc." → `S02_B2`

### S02_A2 · Bản sao chạm lò than — Thư phòng (~30s)
**Bối cảnh & neo không gian:** Lò than nhỏ cạnh bàn thư án, bản sao mật thư, đèn dầu đồng; cửa sổ tuyết đêm phía sau.

**Ánh sáng & màu sắc:** Đỏ cam của than hồng hắt lên mặt hai người, xanh bạc của tuyết ngoài cửa sổ.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vãn Tịch hất tay Cố Diễn ra mạnh đến mức bản sao tuột khỏi tay nàng, bay xuống sát miệng lò than.

Shot 2 (Cận cảnh): Cố Diễn chộp lấy tờ giấy trước khi lửa liếm tới; mu bàn tay chàng cháy sém, chàng không kêu một tiếng.

Shot 3 (Cận mặt & thoại):

**Vãn Tịch:** "Ngài... đốt tay vì một tờ giấy bị xé nát?"

**Cố Diễn:** "Nó là thứ duy nhất còn nói được cha nàng bị vu oan. Mật thư gốc ta sẽ đưa — nhưng không phải ở đây."

→ `S03`.

### S02_B2 · Hành lang tối, cánh cửa khép — Hành lang phụ sau thư phòng (~30s)
**Bối cảnh & neo không gian:** Hành lang gỗ hẹp nối thư phòng với hiên, đèn lồng thưa; giữa hành lang có một cánh cửa gỗ khép kín, ánh đèn trường minh lọt qua khe.

**Ánh sáng & màu sắc:** Tối, xanh bạc của tuyết dội lên vách gỗ, một vệt vàng ấm duy nhất ở khe cửa.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vãn Tịch vừa đòi xem bọc gấm thì Cố Diễn không đáp, chỉ khoác áo choàng lông lên vai nàng rồi dẫn nàng đi qua hành lang phụ ra hiên.

Shot 2 (Cận cảnh): Khi đi ngang cánh cửa khép, bước chân Cố Diễn nhanh hơn; Vãn Tịch ngoái nhìn ánh đèn lọt qua khe.

Shot 3 (Cận mặt & thoại):

**Vãn Tịch:** "Sau cánh cửa đó là gì?"

**Cố Diễn:** "Thứ ta chưa dám cho nàng thấy."

→ `S03`.

### S03 · TWIST MẬT THƯ GỐC — Hiên hành lang phủ vương lúc rạng sáng (~40s)
**Bối cảnh & neo không gian:** Tuyết ngớt. Hiên hành lang gỗ có cột trụ đỏ sẫm nhìn ra sân phủ phủ tuyết trắng, đèn lồng hành lang sáng nhẹ khi trời hửng sáng; một bàn trà nhỏ ở góc hiên. Cố Diễn dẫn Vãn Tịch ra hiên (nàng giữ bản sao xé góc trong tay áo), mở hộp gỗ khóa đồng chàng đã lấy từ ngăn kín sau giá sách thư phòng.

**Ánh sáng & màu sắc:** Ánh sáng xanh nhạt của bình minh tuyết hòa với sắc đỏ – vàng ấm của đèn lồng, làm nổi bật cú lật tâm lý.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Cố Diễn mở tờ mật thư gốc, đóng nguyên vẹn dấu ấn hạc đỏ của kẻ vu oan thật sự, đặt cạnh bản sao: nửa dấu ấn khớp vào dấu ấn trọn.

Shot 2 (Cận cảnh): Vãn Tịch chết sững khi đọc những dòng chứng minh Cố Diễn đã âm thầm bảo vệ phần mộ và di vật của gia tộc cô.

Shot 3 (Cận mặt & thoại):

**Vãn Tịch:** "Tại sao... tại sao chàng không nói sớm hơn?"

**Cố Diễn:** "Vì nếu nàng biết sự thật quá sớm, nàng sẽ liều mạng đi trả thù — còn ta chỉ muốn nàng sống. Cha nàng trao nửa trâm này cho ta đêm ta đến bắt người: ta ký lệnh để giữ ông ấy khỏi tay bọn chúng, nhưng đến sáng lệnh đã bị đổi thành lệnh xử."

Shot 4 (Lia máy ngang): Cố Diễn mở bọc gấm; nửa chiếc trâm ngọc của Vãn Tịch khớp với nửa còn lại trong lòng bàn tay chàng.

**[LỰA CHỌN 4: Sau sự thật?]**
* **4A** · Đặt tay lên nửa trâm trong lòng bàn tay chàng, thừa nhận lòng mình đã lay động từ lâu → `S04_A` (đặt cờ `tin_co_dien`)
* **4B** · Cùng Cố Diễn lập kế hoạch vạch mặt kẻ vu oan ngay trong triều (cần cờ THẤY DẤU ẤN HẠC ĐỎ: đi 1B hoặc 2B) → `S04_B`; *locked: nàng chưa tự nhìn kỹ nét khắc dấu hạc đỏ nên chưa đủ chắc để bàn kế*
* **4C** · Rơi nước mắt vì hối hận, nhưng giữ một khoảng lặng để tự chữa lành → `S04_C`

### S04_A · Hai nửa trâm kề nhau — Hiên, bên bàn trà nhỏ (~35s)
**Bối cảnh & neo không gian:** Bàn trà nhỏ ở góc hiên, tách trà nóng, hai nửa trâm ngọc đặt kề nhau trong lòng bàn tay Cố Diễn.

**Ánh sáng & màu sắc:** Ánh đèn lồng đỏ – vàng dịu dần khi trời sáng, hơi ấm của tách trà hắt lên hai gương mặt.

**Shot & góc quay:**

Shot 1 (Cận cảnh): Ngón tay Vãn Tịch chạm vào chỗ trâm gãy, hai mép ngọc khít nhau.

Shot 2 (Cận mặt & thoại):

**Vãn Tịch:** "Chàng giữ nó ba năm mà không dám chạm vào, phải không?"

**Cố Diễn:** "Ta sợ chạm vào rồi lại không nỡ trả."

Shot 3 (Trung cảnh): Hai người đứng cạnh nhau nhìn sân tuyết; khoảng cách thu hẹp lại. Chàng vẫn giữ trâm, chờ nàng sẵn sàng.

→ `S05`.

### S04_B · Mật thư gốc và bản sao — Hiên, bên bàn trà nhỏ (~40s)
**Bối cảnh & neo không gian:** Bàn trà nhỏ ở góc hiên, mật thư gốc và bản sao trải cạnh nhau, tách trà nguội dần.

**Ánh sáng & màu sắc:** Sắc xanh nhạt bình minh, ánh nến trên bàn tập trung vào hai tờ giấy.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vãn Tịch và Cố Diễn cùng cúi xuống hai tờ giấy, ngón tay nàng đi theo đường nét hạc đỏ.

Shot 2 (Cận mặt & thoại):

**Cố Diễn:** "Ấn hạc đỏ chỉ có một người trong triều được giữ. Hắn biết ta còn giữ mật thư gốc, nên đang tìm cách buộc ta nộp ra."

**Vãn Tịch:** "Vậy ta đừng để hắn chọn lúc nào. Mang thư gốc cùng bản sao vào điện khi hắn không ngờ."

Shot 3 (Cận cảnh): Cố Diễn cất nửa trâm vào bọc gấm, đặt bọc gấm vào tay nàng giữ hộ rồi lấy lại, lòng bàn tay chạm nhau.

→ `S05`.

### S04_C · Khoảng lặng trên sân tuyết — Hiên và sân (~30s)
**Bối cảnh & neo không gian:** Bậc thềm hiên nhìn ra sân tuyết; Cố Diễn đứng xa, tựa cột đỏ; bàn trà nhỏ trống.

**Ánh sáng & màu sắc:** Sắc xanh xám lạnh của rạng sáng, đèn lồng hành lang tắt dần.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vãn Tịch đứng một mình ở mép bậc thềm, nước mắt rơi trên áo cổ phục xanh ngọc.

Shot 2 (Cận cảnh): Cố Diễn khẽ đặt bọc gấm lên bàn trà rồi lùi lại, giữ khoảng cách để nàng thở.

Shot 3 (Toàn cảnh): Hai người đứng xa nhau giữa sân tuyết, không ai nói gì.

→ `S05`.

### S05 · Nắng sớm trên sân tuyết — Trước hiên (~35s)
**Bối cảnh & neo không gian:** Hiên hành lang và sân phủ tuyết trong nắng mai đầu tiên, bàn trà nhỏ bên hiên; tiếng chuông điện vọng từ xa, cổng phủ mở.

**Ánh sáng & màu sắc:** Ánh nắng sớm vàng nhạt phủ lên mặt tuyết trắng, xóa đi vẻ u ám của đêm dài.

**Shot & góc quay:**

Shot 1 (Toàn cảnh): Nắng bình minh rọi xuống hiên phủ; Vãn Tịch và Cố Diễn đứng nhìn ra sân tuyết sáng rực.

Shot 2 (Trung cảnh): Một nội thị đứng ngoài cổng phủ, giọng cao đọc chỉ: triều đình triệu Trấn Nam Vương vào điện trình bày về án gia tộc Vãn trước giờ ngọ.

Shot 3 (Cận cảnh): Mật thư gốc trong hộp gỗ, bản sao xé góc trên bàn trà, chiếc trâm ngọc — mọi thứ đã sẵn sàng.

Shot 4 (Cận mặt & thoại):

**Cố Diễn:** "Đây là nước cờ cuối cùng của bọn họ. Quyết định thế nào là ở nàng."

**[LỰA CHỌN 5: Trước chuông điện?]**
* **5A** · Cùng Cố Diễn vào điện đối chất, mang cả bản sao lẫn mật thư gốc (cần cờ THẤY DẤU ẤN HẠC ĐỎ: đi 1B hoặc 2B; cần cờ BẮT ĐẦU TIN CỐ DIỄN: đi 3A hoặc 4A) → `S06_A`; *locked: nàng chưa tự nhìn kỹ nét khắc dấu hạc đỏ, hoặc lòng chưa đủ tin để sánh bước cùng chàng*
* **5B** · Ở lại phủ chờ tin, giữ lời bên chàng nhưng không bước vào triều → `S06_B`
* **5C** · Một mình cầm bản sao vào điện, không chờ Cố Diễn → `S06_C`

### S06_A · Đối chất giữa điện triều — Điện triều, buổi sáng (~30s)
**Bối cảnh & neo không gian:** Đại điện lót đá, quần thần xếp hai hàng, thảm đỏ; vị đại thần giữ ấn hạc đỏ đứng ở hàng đầu.

**Ánh sáng & màu sắc:** Nắng xuyên qua cửa điện lên nền đá lạnh; tông đỏ thẫm – vàng nhạt.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Cố Diễn trình mật thư gốc lên điện; Vãn Tịch bước lên bên cạnh, đặt bản sao xé góc cạnh thư.

Shot 2 (Cận cảnh): Nửa dấu ấn hạc đỏ trên bản sao khớp trọn vào dấu ấn trên thư gốc; sắc mặt vị đại thần tái đi.

Shot 3 (Cận mặt & thoại):

**Vãn Tịch:** "Gia tộc ta bị vu oan bằng dấu ấn này. Ngày hôm nay, xin triều đình xét lại."

→ `S07_A`.

### S06_B · Chờ tin bên hiên — Hiên phủ (~30s)
**Bối cảnh & neo không gian:** Bàn trà nhỏ bên hiên, hộp gỗ đã đóng, sân tuyết sáng.

**Ánh sáng & màu sắc:** Nắng sớm vàng nhạt, tuyết tan nhỏ giọt trên mái hiên.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Cố Diễn thay áo triều, quay lại đặt nửa trâm vào tay Vãn Tịch.

Shot 2 (Cận mặt & thoại):

**Cố Diễn:** "Ta vào điện một mình. Nàng ở lại, giữ nó giúp ta."

Shot 3 (Cận cảnh): Vãn Tịch ghép hai nửa trâm trong lòng bàn tay, ngón tay run nhẹ.

→ `END_HAN_HOA_TRONG_TUYET`.

### S06_C · Bản sao bị bác — Điện triều, buổi sáng (~30s)
**Bối cảnh & neo không gian:** Đại điện lót đá, quần thần hai hàng; Vãn Tịch quỳ giữa điện, hai tay dâng bản sao xé góc.

**Ánh sáng & màu sắc:** Nắng chói lên nền đá, bóng quần thần đổ dài, tông lạnh.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Vãn Tịch theo chân đoàn nội thị vào điện trước Cố Diễn, quỳ dâng bản sao; vị đại thần ấn hạc đỏ cầm lên, cười nhạt.

Shot 2 (Cận cảnh): Ông ta chỉ vào góc bị xé: "Thiếu dấu ấn — đây là giấy giả." Vệ binh bước tới.

Shot 3 (Cận cảnh): Cố Diễn xuất hiện ở cửa điện, muộn một nhịp; nửa trâm trong bọc gấm tuột khỏi tay chàng, rơi xuống nền đá.

→ `END_TRAM_VO_TRONG_TUYET`.

### S07_A · Gian thờ sau thư phòng — Chiều cùng ngày (~30s)
**Bối cảnh & neo không gian:** Gian thờ nhỏ sau thư phòng, sau cánh cửa gỗ khép: đèn trường minh, hàng bài vị gia tộc Vãn xếp ngay ngắn trên án.

**Ánh sáng & màu sắc:** Vàng ấm của đèn trường minh, tuyết ngoài hiên đã tan thành những giọt nước.

**Shot & góc quay:**

Shot 1 (Trung cảnh): Cố Diễn dẫn nàng qua hành lang phụ tới cánh cửa gỗ khép kín, đèn trường minh lọt qua khe, rồi mở cửa; Vãn Tịch bước vào, sững lại trước các bài vị của gia tộc mình.

Shot 2 (Cận cảnh): Cố Diễn đặt nửa trâm của chàng cạnh nửa trâm của nàng trước bài vị; hai mép ngọc khít nhau.

Shot 3 (Cận mặt & thoại):

**Vãn Tịch:** "Ba năm... chàng thắp đèn cho họ mỗi đêm."

**Cố Diễn:** "Ta thắp, để họ biết vẫn có người nhớ."

→ `END_KIEP_NAY_KHONG_ROI`.

### CÁC KẾT CỤC

#### END_HAN_HOA_TRONG_TUYET · ENDING 1 – Hận Hóa Trong Tuyết *(Bittersweet)*
Hiểu lầm và hận thù tan biến; hai nửa trâm trọn vẹn trong tay Vãn Tịch khi cô ở lại phủ chờ chàng. Mật thư gốc vẫn chưa được trình, gia tộc chưa được minh oan, nhưng cả hai đã bước qua giông bão để ở bên nhau. Điều kiện: chọn 5B ở LỰA CHỌN 5 (mở với mọi tổ hợp cờ). · Chơi lại: từ `S05` chọn 5A (cần đủ cả hai cờ) để thấy vụ án được xét lại.

#### END_KIEP_NAY_KHONG_ROI · ENDING 2 – Kiếp Này Không Rời *(True)*
Sự thật phơi bày giữa điện triều, kẻ vu oan bị lật mặt; Vãn Tịch chọn ở lại cạnh Cố Diễn để đòi lại công bằng cho gia tộc. Điều kiện: chọn 5A, cần cờ `thay_dau_an` (đi 1B hoặc 2B) và cờ `tin_co_dien` (đi 3A hoặc 4A). · Chơi lại: từ `S01` chọn 1B hoặc từ `S03` chọn 4A.

#### END_TRAM_VO_TRONG_TUYET · ENDING 3 – Trâm Vỡ Trong Tuyết *(Bad)*
Bản sao thiếu nửa dấu ấn bị gọi là giấy giả; Vãn Tịch bị giữ lại, nửa trâm của Cố Diễn rơi vỡ trên nền đá điện. Điều kiện: chọn 5C ở LỰA CHỌN 5 (mở với mọi tổ hợp cờ). · Chơi lại: từ `S05` chọn 5B hoặc 5A.

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc**
* Bỏ lựa chọn 1C "lùi sát giá sách" (không có hệ quả riêng ở bản gốc) → còn 2 phương án mỗi nút, trừ LỰA CHỌN 4 và 5 có 3 phương án.
* Tách S02 thành `S02_A` (giấu bản sao, chạm tay vết xước) và `S02_B` (đặt bản sao lên bàn, nửa dấu hạc đỏ); mỗi nhánh có lựa chọn riêng (LỰA CHỌN 2 và 3), cùng hội tụ ở `S03` với cảnh mở đầu không phụ thuộc đường.
* Thêm 2 cờ `thay_dau_an` (đặt 1B/2B) và `tin_co_dien` (đặt 3A/4A) — mỗi cờ có hai điểm đặt để người chơi bỏ lỡ lần đầu vẫn có cơ hội thứ hai; cả hai đều được đọc ở 5A, `thay_dau_an` còn mở khóa 4B.
* Thêm `S04_A/B/C` (mỗi lựa chọn 4 dẫn tới một cảnh khác) và `S05`, `S06_A/B/C`, nâng đường chơi lên 6 cảnh + kết; thêm địa điểm C (điện triều) chỉ dùng ở S06_A, S06_C.
* Sửa lỗ hổng bản gốc: (1) phân biệt **bản sao** (Vãn Tịch lấy trong ngăn kéo, rách góc, còn nửa dấu hạc đỏ) với **mật thư gốc** (Cố Diễn giữ, dấu nguyên vẹn); (2) gài bọc gấm/ánh ngọc ở S01 trước khi nửa trâm thứ hai lộ ra ở S03; (3) giải thích vì sao Cố Diễn từng ký lệnh bắt cha nàng (để giữ ông khỏi tay phe triều thần, lệnh sau bị đổi thành lệnh xử) và vì sao chàng có nửa trâm; (4) xóa "Thị nữ/Hộ vệ" khỏi danh sách nhân vật (không xuất hiện), thay bằng nội thị/đại thần vô danh ở S05–S06; (5) hai nửa trâm chỉ ghép trọn ở kết (bản gốc ghi "trâm ngọc trọn vẹn" ở S04 mà không nói ghép thế nào).
* Thêm 3 cảnh hệ quả cho đủ 17 cảnh sản xuất (14 cảnh + 3 kết): `S02_A2` (hệ quả của 2A: bản sao suýt cháy, Cố Diễn bỏng tay cứu), `S02_B2` (hệ quả của 3B: hành lang tối, cánh cửa khép — gài gian thờ) và `S07_A` (cảnh dẫn vào kết True: mở gian thờ giữ bài vị gia tộc Vãn, hai nửa trâm kề nhau).
* Thêm kết `END_TRAM_VO_TRONG_TUYET` (Bad) để có 3 kết; gán loại và điều kiện cho 2 kết gốc: `END_KIEP_NAY_KHONG_ROI` = True (cần cả hai cờ), `END_HAN_HOA_TRONG_TUYET` = Bittersweet. Câu kết của từng kết đúng với mọi tổ hợp cờ dẫn tới nó.
* Bỏ khối "Prompt AI" (Mức 1 không có prompt).

**Sửa logic (vòng kiểm tra)**
* Cờ `thay_dau_an`: định nghĩa lại thành "đã tự xem kỹ nét khắc nửa dấu ấn trên bản sao" (trước ghi "chưa nhìn rõ dấu ấn" nhưng `S03` shot 1 cho mọi đường thấy dấu ấn trọn → khóa 4B/5A tự mâu thuẫn); sửa lại thẻ tập và chữ `locked` ở LỰA CHỌN 4, 5.
* `S01`: gài vệt xước ở cổ tay Vãn Tịch (`S02_A`, `S02_B` nhắc vết xước mà chưa từng được giới thiệu).
* `S02_A2`: câu Cố Diễn "thứ duy nhất nàng còn giữ được của cha nàng" → "thứ duy nhất còn nói được cha nàng bị vu oan" (bản sao lấy từ ngăn kéo thư phòng, không phải di vật của cha).
* `S03`: nối cầu — Vãn Tịch mang theo bản sao ra hiên (đường 3A/2B không có cảnh nào nói bản sao rời bàn), hộp gỗ lấy từ ngăn kín sau giá sách (trước đó chỉ có bọc gấm).
* `S07_A`: thêm đoạn đi qua hành lang phụ tới cánh cửa khép (đường không qua `S02_B2` chưa từng thấy cánh cửa này).
* `S06_C`: giải thích Vãn Tịch vào điện được (theo chân đoàn nội thị) vì chỉ triệu Trấn Nam Vương.

**Thời lượng ước tính (cảnh ~30–40s, kết ~25s):** đường ngắn nhất ≈ 235s (1A→2B→4C→5C), trung vị ≈ 255s, dài nhất ≈ 305s (1A→2A→4B→5A: có `S02_A2` và `S07_A`) — đều dưới trần 480s. Mỗi đường 4 lựa chọn (1, 2 hoặc 3, 4, 5). Tổng 17 cảnh sản xuất = 14 tiêu đề `S..` + 3 kết.

**Kiểm tra tổ hợp cờ ở các lựa chọn có khóa:** LỰA CHỌN 4 — chưa có `thay_dau_an`: mở 4A, 4C (khóa 4B); đã có: mở cả 3. LỰA CHỌN 5 — mọi tổ hợp đều mở 5B, 5C; 5A chỉ mở khi có cả hai cờ.

**Lựa chọn yếu nhất:** 3B (cắt lời đòi xem bọc gấm) — chỉ khác 3A ở chỗ không đặt `tin_co_dien`, tức khác biệt chủ yếu là cờ.

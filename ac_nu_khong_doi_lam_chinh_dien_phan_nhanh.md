# KỊCH BẢN PHÂN NHÁNH — ÁC NỮ KHÔNG ĐÒI LÀM CHÍNH DIỆN (BẢN PHÂN NHÁNH)

> Phát triển từ bản gốc 1:1 `ac_nu_khong_doi_lam_chinh_dien.md`; bản gốc giữ nguyên trên trang. Tiêu đề bản gốc: Ác Nữ Không Đòi Làm Chính Diện (Phản diện nữ sắc sảo – Đạp lên âm mưu – Tự lập vương)

| Thẻ tập | |
|---|---|
| Thị trường | TP. Hồ Chí Minh (đề xuất; bản gốc chưa ghi) · tiền VND · tên nhân vật Việt (Tịch Lan, Ngọc Diệp, An Khải) · trang tin Đêm Hồng và tập đoàn Tịch thị là tên hư cấu |
| Thể loại · cơ chế | Phản diện nữ sắc sảo – Đạp lên âm mưu – Tự lập vương · Tịch Lan bị Ngọc Diệp dựng kịch "bị ác nữ hất rượu" giữa dạ tiệc; cô không thanh minh mà lật màn kịch bằng thứ mình nắm trong tay. Nhưng màn kịch nông có chủ đích: chính đoạn camera Tịch Lan đem ra mới là mồi, và đích thật là ghế chủ khách sạn của cô. Lựa chọn quyết định đám đông và báo giới quay về phía ai, Tịch Lan giữ được gì trên Ngọc Diệp, cắt đứt thật hay chỉ treo tài trợ, bước ra bằng cửa nào và mất thứ gì |
| Chế độ trạng thái | `free` (2 cờ) |
| Bối cảnh chính | A: Phòng tiệc / Sảnh lounge tối — đêm dạ tiệc (S01, S02, S03) · B: Ban công tầng cao nhìn xuống sảnh tiệc (S04, S05) · C: Sảnh lớn / Xe sang chờ sẵn (S06, S07) |
| Nhân vật | `tich_lan` Tịch Lan (khoảng 28 tuổi, người thừa kế Tịch thị, chủ khách sạn tổ chức tiệc, bị gọi là "ác nữ"; đầm/vest đỏ rượu hoặc đen quyền lực, trang sức tối giản sắc nét; lạnh, ít lời, sắc) · `lam_ngoc_diep` Lâm Ngọc Diệp (khoảng 24 tuổi, kẻ hãm hại, tiểu thư nhà họ Lâm được Tịch thị tài trợ; đầm trắng ngà sáng màu, vẻ mặt giả vờ đáng thương, vệt rượu vang loang trên vạt váy) · `an_khai` An Khải (khoảng 30 tuổi, trợ lý của Tịch Lan; vest tối màu, tác phong nhanh gọn, luôn cầm máy tính bảng) · vai phụ không tên: đám đông khách mời, thợ ảnh và phóng viên đeo thẻ Đêm Hồng; ban giám đốc Tịch thị chỉ xuất hiện qua tin nhắn và cuộc gọi |
| Cờ | `nam_tin_dat_bai=true` · **ĐÃ NẮM TIN NHẮN ĐẶT BÀI**: Tịch Lan đang giữ ảnh chụp tin nhắn cho thấy Ngọc Diệp đặt ảnh và đặt bài từ trước, kể cả bài về "cái clip" — đặt ở 1A hoặc 2B, đọc ở 4A và biến thể `S07_B` — gợi ý khóa: "Chưa có tin nhắn đặt bài trong tay" / "You don't hold the booking message yet" <br> `cat_dut_ke_hai_minh=true` · **TỊCH LAN ĐÃ CẮT ĐỨT**: văn bản chấm dứt mọi tài trợ và hợp đồng với nhà họ Lâm đã ký và gửi, không kèm điều kiện, Tịch thị tự trả tiền phạt — đặt ở 3A, đọc ở 4A — gợi ý khóa: "Tịch thị vẫn còn dây dưa với nhà họ Lâm" / "Tịch Group is still tied to the Lâm family" |
| Cờ là gì? | ĐÃ NẮM TIN NHẮN ĐẶT BÀI = thứ Tịch Lan nắm trên Ngọc Diệp: bằng chứng cô ta đặt bài từ trước, kể cả bài về đoạn camera khi đoạn camera còn chưa tồn tại. TỊCH LAN ĐÃ CẮT ĐỨT = không còn gì để ép: hợp đồng đã chấm dứt vô điều kiện và chính Tịch thị chịu tiền phạt, nên không ai nói được cô chiếu camera để ép nhà họ Lâm. 2A chỉ treo tài trợ (văn bản soạn sẵn, chưa ký) — đó vẫn là đòn bẩy, nên chưa tính là cắt đứt. Lật được bài báo cuối đêm cần cả hai |
| Kết cục | `END_AC_NU_KHOI_DONG` (True, cần cả hai cờ, chọn 4A) · `END_KHONG_CAN_AI_THUONG` (Bittersweet, chọn 4B; có biến thể khi giữ tin nhắn) · `END_DUNG_NHU_LOI_DON` (Bad, chọn 4C) |

### Sơ đồ phân nhánh
```mermaid
flowchart TD
    S01["S01 · A: Lounge dạ tiệc, Ngọc Diệp khóc dưới mắt camera, An Khải đi lấy đoạn camera"] --> C1{"LỰA CHỌN 1: lật màn kịch thế nào?"}
    C1 -->|"1A · Bóc trần màn kịch yếu đuối ngay giữa đám đông (đặt cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI)"| S02_A["S02_A · A: Ly của Tịch Lan còn đầy, tin nhắn Đêm Hồng sáng trên bàn"]
    C1 -->|"1B · Không giải thích một lời, tung bằng chứng thẳng vào mặt"| S02_B["S02_B · A: Tịch Lan im lặng, đám đông quay lưng rồi lùi xa cả hai"]
    S02_A --> C2{"LỰA CHỌN 2: xử Ngọc Diệp ra sao?"}
    S02_B --> C2
    C2 -->|"2A · Đẩy kẻ hãm hại vào thế tự thân vận động (treo tài trợ, văn bản chưa ký)"| S03_A["S03_A · A: Tịch thị treo tài trợ, văn bản chấm dứt chờ ký, khách bỏ Ngọc Diệp"]
    C2 -->|"2B · Giáng đòn phủ đầu khiến đối phương mất sạch uy tín (đặt cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI)"| S03_B["S03_B · A: Thợ ảnh Đêm Hồng nộp điện thoại, ống kính quay về Ngọc Diệp"]
    S03_A --> S04["S04 · B: Ban công tầng cao, ban giám đốc nhắn hỏi, Ngọc Diệp níu kéo bị chặn"]
    S03_B --> S04
    S04 --> C3{"LỰA CHỌN 3: dứt Ngọc Diệp thế nào?"}
    C3 -->|"3A · Cắt đứt hoàn toàn mọi liên kết với kẻ hãm hại (đặt cờ TỊCH LAN ĐÃ CẮT ĐỨT)"| S05_A["S05_A · B: Ký văn bản chấm dứt, tự trả tiền phạt, cả sảnh ngước nhìn lên"]
    C3 -->|"3B · Để lại một lời cảnh cáo trước khi bước đi"| S05_B["S05_B · B: Lời cảnh cáo, Ngọc Diệp gõ vội một dòng tin, mắt đã khô"]
    S05_A --> S06["S06 · C: Sảnh lớn, bài camera lên sớm, Ngọc Diệp lật mặt nạ và nói vì sao"]
    S05_B --> S06
    S06 --> C4{"LỰA CHỌN 4: trả giá bằng gì?"}
    C4 -->|"4A · Ra cửa chính lật tin nhắn, cúi đầu xin lỗi khách mời (cần cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI: đi 1A hoặc 2B; và cờ TỊCH LAN ĐÃ CẮT ĐỨT: đi 3A)"| S07_A["S07_A · C: Cửa chính, bài về cái clip đặt trước khi có cái clip"]
    C4 -->|"4B · Không nói một lời, lên xe ở cửa sau, bỏ ghế khách sạn"| S07_B["S07_B · C: Cửa sau, bài báo đứng đầu trang, điện thoại úp xuống ghế xe"]
    C4 -->|"4C · Chặn Ngọc Diệp giữa sảnh, bắt cô ta cúi đầu xin lỗi trước mọi người"| S07_C["S07_C · C: Ngọc Diệp cúi đầu, đèn flash Đêm Hồng lóe qua cửa kính"]
    S07_A --> E_A(["ENDING 1 · Ác Nữ Khởi Động"])
    S07_B --> E_B(["ENDING 2 · Không Cần Ai Thương"])
    S07_C --> E_C(["ENDING 3 · Đúng Như Lời Đồn"])
```

### Mở đầu / Tóm tắt

Tịch Lan bị gán mác "ác nữ" trong giới thượng lưu vì luôn thẳng tay trừng trị những kẻ giả nhân giả nghĩa. Thay vì thanh minh hay van xin ai yêu thương mình, Tịch Lan dùng chính sự lạnh lùng và quyền lực riêng để bẻ gãy mọi âm mưu nhắm vào cô.

**Âm mưu đêm nay (người chơi thấy):** Dạ tiệc diễn ra ở khách sạn thuộc Tịch thị, do Tịch Lan đứng ghế. Lâm Ngọc Diệp — tiểu thư nhà họ Lâm, buổi ra mắt nhãn hàng của nhà cô ta do Tịch thị tài trợ — tố Tịch Lan hất rượu lên váy mình và dọa cắt tài trợ. Màn kịch vụng tới mức một đoạn camera là đủ lật.

**Twist cốt lõi (lộ ở `S06`, trọn vẹn ở `S07_A`):** Màn kịch vụng là cố ý. Ngọc Diệp đứng khóc ngay dưới mắt camera để Tịch Lan — chủ khách sạn — tự tay chiếu đoạn camera an ninh trước khách mời. Bài báo thật cô ta đặt cho Đêm Hồng không phải "ác nữ hất rượu" mà là "ác nữ chiếu camera khách sạn bêu riếu khách để ép nhà họ Lâm"; thợ ảnh ở cửa được dặn chụp bàn tay Tịch Lan giơ màn hình. Nước đi người chơi tưởng là đòn thắng chính là cái bẫy.

**Vì sao cô ta hại chính nhà tài trợ:** với Ngọc Diệp, tài trợ của Tịch Lan là sợi xích. Có người trong ban giám đốc Tịch thị hứa nuôi nhà họ Lâm tử tế hơn nếu Tịch Lan rời ghế khách sạn — nên bài báo nhắm vào thứ duy nhất làm mất ghế: khách không dám ngủ ở khách sạn của cô. Ban giám đốc biết chuyện camera nhanh bất thường (`S04`) và gọi tối hậu thư đúng lúc bài lên (`S06`).

### Tuyến nhân vật

* **Tịch Lan (`tich_lan`, "ác nữ"):** Đầm/vest đỏ rượu hoặc đen quyền lực, trang sức tối giản sắc nét. Nói ít, giọng đều và lạnh, không bao giờ giải thích hai lần, chưa từng cúi đầu trước ai; cầm ly rượu vang đỏ còn đầy suốt cảnh mở màn.
* **Lâm Ngọc Diệp (`lam_ngoc_diep`, kẻ hãm hại):** Đầm trắng ngà sáng màu, vẻ mặt giả vờ đáng thương, vệt rượu vang loang trên vạt váy; điện thoại luôn trong tay hoặc để trên bàn. Diễn nông có chủ đích; muốn thoát sợi xích tài trợ bằng cách đổi chủ.
* **An Khải (`an_khai`, trợ lý):** Vest tối màu, tác phong nhanh gọn, cầm máy tính bảng; là người Tịch Lan sai đi lấy đoạn camera ở phòng an ninh ngay từ `S01`; giữ văn bản chấm dứt và nhận tin của ban giám đốc.
* **Vai phụ không tên:** đám đông khách mời (phản ứng theo lựa chọn); thợ ảnh đeo thẻ Đêm Hồng (đứng ở cửa lounge từ `S01`); nhóm phóng viên Đêm Hồng ở cửa chính sảnh lớn (`S06`, `S07`); ban giám đốc Tịch thị (chỉ qua tin nhắn `S04`, cuộc gọi `S06`, `S07_A`, `S07_B`).

### S01 · Phòng tiệc / Sảnh lounge tối — Đêm dạ tiệc (≈36s)

**Bối cảnh & neo không gian:** Khu vực lounge sang trọng có bàn cocktail, ly rượu vang đỏ, ghế sofa da và cửa ra vào phía sau; mắt camera an ninh tròn gắn trên trần ngay phía trên góc sofa; một thợ ảnh đeo thẻ Đêm Hồng đứng sát cửa ra vào.

**Ánh sáng & màu sắc:** Ánh đèn vàng – hổ phách trầm ấm, làm nổi bật sắc đỏ/đen trên trang phục Tịch Lan.

**Shot & góc quay:**

**Shot 1 (6s · Toàn cảnh):** Ngọc Diệp đang rưng rưng nước mắt trước đám đông, ám chỉ Tịch Lan chèn ép mình; trước khi bật khóc, cô ta liếc lên mắt camera trên trần rồi lùi nửa bước, đứng đúng dưới nó.

**Shot 2 (7s · Trung cảnh):** Vạt đầm trắng ngà loang vệt rượu vang, ly của Ngọc Diệp rỗng trên bàn; thợ ảnh ở cửa giơ máy chụp liên tục.

**NGỌC DIỆP:** "Chị ấy hất rượu vào em, còn dọa cắt hết tài trợ của nhà em... Ở đây chỗ nào cũng là mắt của chị ấy, em biết kêu ai?"

**Shot 3 (7s · Trung cảnh):** Tịch Lan dừng ở rìa đám đông, mắt lướt lên mắt camera trên trần; cô nói nhỏ với An Khải, không quay đầu.

**TỊCH LAN:** "Phòng an ninh tầng hai. Lấy đoạn camera góc sofa từ 21 giờ."

**AN KHẢI:** "Mười phút, chị." *(rời đi ngay)*

**Shot 4 (6s · Trung cảnh):** Tịch Lan bước tới đặt ly rượu vang xuống bàn, ánh mắt bình thản — ly của cô vẫn còn đầy.

**Shot 5 (4s · Cận cảnh):** Tiếng ly thủy tinh chạm mặt bàn dứt khoát, không khí lập tức chùng xuống.

**Shot 6 (6s · Cận mặt & thoại):**

**NGỌC DIỆP:** "Tịch Lan, chị đừng ép em..."

**TỊCH LAN:** "Cô chưa đủ tư cách để tôi ép."

**[LỰA CHỌN 1: lật màn kịch thế nào?]**

* **1A** · Bóc trần màn kịch yếu đuối ngay giữa đám đông. → `S02_A` (đặt cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI)
* **1B** · Không giải thích một lời, tung bằng chứng thẳng vào mặt. → `S02_B`

### S02_A · Đảo chiều dư luận — Bóc trần màn kịch giữa lounge (≈36s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn cocktail, ly rượu vang đỏ và không gian xung quanh; điện thoại của Ngọc Diệp để ngửa trên bàn cạnh ly rỗng.

**Ánh sáng & màu sắc:** Đèn tập trung vào Tịch Lan, làm lu mờ vẻ lúng túng của kẻ hãm hại.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tịch Lan nâng ly rượu còn đầy của mình lên ngang tầm mắt mọi người, rồi chỉ vào ly rỗng của Ngọc Diệp.

**TỊCH LAN:** "Ly của tôi còn đầy. Rượu trên váy cô chảy ra từ ly của ai?"

**Shot 2 (6s · Cận cảnh):** Điện thoại của Ngọc Diệp trên bàn sáng lên, dòng xem trước: "Đêm Hồng: Ảnh đã nhận. 22 giờ lên bài như em đặt. Bài 2 chờ clip." Tịch Lan liếc xuống, lặng lẽ giơ điện thoại của mình chụp lại màn hình, không nói một lời.

**Shot 3 (7s · Trung cảnh):** Đám đông xì xào chia hai phe, vài người hạ điện thoại xuống. An Khải (trợ lý) bước tới đưa máy tính bảng cho Tịch Lan: đoạn camera góc sofa, mốc giờ 21:05, Ngọc Diệp tự nghiêng ly rượu lên váy mình.

**Shot 4 (6s · Trung cảnh):** Tịch Lan xoay màn hình về phía đám đông; ở cửa, thợ ảnh chĩa ống kính vào chính màn hình và bàn tay cô, không phải vào Ngọc Diệp.

**Shot 5 (5s · Cận cảnh):** Ngọc Diệp biến sắc khi thấy bằng chứng bị đưa ra ánh sáng; những người xung quanh đổi thái độ, giãn ra khỏi cô ta.

**Shot 6 (5s · Cận mặt & thoại):**

**TỊCH LAN:** "Diễn chưa đủ sâu thì đừng bước vào sân khấu của tôi."

→ LỰA CHỌN 2.

### S02_B · Đảo chiều dư luận — Im lặng và một màn hình (≈36s)

**Bối cảnh & neo không gian:** Giữ nguyên bàn cocktail, ly rượu vang đỏ và không gian xung quanh; Tịch Lan đứng cạnh ghế sofa da.

**Ánh sáng & màu sắc:** Đèn tập trung vào Tịch Lan, làm lu mờ vẻ lúng túng của kẻ hãm hại.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Tịch Lan ngồi xuống sofa, bắt chéo chân, im lặng; Ngọc Diệp khóc to hơn.

**Shot 2 (6s · Toàn cảnh):** Đám đông quay sang Tịch Lan, ánh nhìn khinh khỉnh, điện thoại giơ lên.

**KHÁCH MỜI (vai phụ):** "Đến một câu xin lỗi cũng không..."

**Shot 3 (7s · Trung cảnh):** An Khải (trợ lý) bước tới đưa máy tính bảng cho Tịch Lan; cô không nhìn, chỉ xoay màn hình về phía đám đông: đoạn camera góc sofa, mốc giờ 21:05, Ngọc Diệp tự nghiêng ly rượu lên váy mình.

**Shot 4 (5s · Cận cảnh):** Ở cửa, thợ ảnh chĩa ống kính vào chính màn hình và bàn tay Tịch Lan, không phải vào Ngọc Diệp.

**Shot 5 (6s · Cận cảnh):** Ngọc Diệp biến sắc khi thấy bằng chứng bị đưa ra ánh sáng — khóe môi giật lên một nhịp rồi tắt; những người xung quanh đổi thái độ, giãn ra khỏi cô ta, và lùi xa cả Tịch Lan.

**Shot 6 (6s · Cận mặt & thoại):**

**TỊCH LAN:** "Diễn chưa đủ sâu thì đừng bước vào sân khấu của tôi."

**[LỰA CHỌN 2: xử Ngọc Diệp ra sao?]**

* **2A** · Đẩy kẻ hãm hại vào thế tự thân vận động. → `S03_A` (treo tài trợ; văn bản chấm dứt soạn sẵn nhưng chưa ký — chưa đặt cờ)
* **2B** · Giáng đòn phủ đầu khiến đối phương mất sạch uy tín. → `S03_B` (đặt cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI)

### S03_A · Tự thân vận động — Góc sofa lounge (≈35s)

**Bối cảnh & neo không gian:** Lounge, góc sofa; bàn cocktail với hai ly (một đầy, một rỗng); khách mời đứng thành vòng quanh.

**Ánh sáng & màu sắc:** Đèn hổ phách dịu dần quanh Ngọc Diệp, chỉ còn một vệt sáng trên vạt váy dính rượu.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tịch Lan bước ra giữa vòng khách, không nhìn Ngọc Diệp, nói đủ to cho cả lounge.

**TỊCH LAN:** "Tài trợ của Tịch thị cho nhà họ Lâm, từ tối nay tôi treo lại. Cô tự thân vận động."

**Shot 2 (6s · Cận cảnh):** An Khải soạn văn bản chấm dứt trên máy tính bảng; màn hình hiện "Chờ chữ ký". Tịch Lan liếc qua, chưa ký.

**Shot 3 (8s · Toàn cảnh):** Từng vị khách lặng lẽ đặt ly xuống, rời khỏi góc sofa; Ngọc Diệp đứng một mình giữa vòng trống.

**Shot 4 (7s · Cận mặt & thoại):**

**NGỌC DIỆP:** "Chị làm vậy, ngày mai cả thành phố sẽ nói chị trả thù, nói chị ép nhà em!"

**Shot 5 (7s · Cận mặt & thoại):**

**TỊCH LAN:** "Họ gọi tôi là ác nữ lâu rồi. Thêm một câu cũng không nặng hơn."

### S03_B · Đòn phủ đầu — Cửa lounge (≈36s)

**Bối cảnh & neo không gian:** Lounge, khu cửa ra vào phía sau; thợ ảnh Đêm Hồng (có mặt từ `S01`) đang lùi dần ra cửa.

**Ánh sáng & màu sắc:** Ánh hổ phách từ lounge, ánh trắng lạnh từ màn hình điện thoại hắt lên mặt.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** An Khải hất cằm về phía cửa; Tịch Lan bước tới, đứng chặn trước mặt thợ ảnh.

**TỊCH LAN:** "Khách sạn này của Tịch thị. Anh muốn ra bằng cửa nào?"

**Shot 2 (7s · Cận cảnh):** Thợ ảnh run tay đưa điện thoại; tin nhắn của Ngọc Diệp lúc 20:40: "21 giờ, góc sofa. Chụp lúc em khóc. Chụp cả lúc chị ta giơ màn hình." An Khải chụp lại màn hình.

**Shot 3 (8s · Toàn cảnh):** Tịch Lan đọc to mốc giờ; đám đông bật cười, điện thoại lại giơ lên — lần này ống kính quay về Ngọc Diệp.

**TỊCH LAN:** "Tám giờ bốn mươi đặt ảnh. Chín giờ năm phút đổ rượu. Cô khóc đúng giờ thật."

**Shot 4 (7s · Cận mặt & thoại):**

**NGỌC DIỆP:** "Mọi người đừng quay nữa... em xin mọi người..."

**Shot 5 (7s · Cận mặt & thoại):**

**TỊCH LAN:** "Ống kính là cô gọi tới. Giờ nó chỉ quay đúng người."

### S04 · Không có chỗ cho sự nuông chiều — Ban công tầng cao (≈39s)

**Bối cảnh & neo không gian:** Hành lang kính hoặc ban công nhìn xuống sảnh tiệc, lan can hiện đại, ánh đèn sang trọng; tiếng xì xào dưới sảnh vẫn vọng lên.

**Ánh sáng & màu sắc:** Ánh sáng xanh – vàng nhẹ, tạo khoảng lặng sắc lạnh sau màn đối đầu.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tịch Lan đứng tựa lan can, giọng nói đều và lạnh.

**TỊCH LAN:** "Dưới đó họ còn bàn về tôi?"

**AN KHẢI:** "Về cô ấy nhiều hơn, chị."

**Shot 2 (6s · Cận cảnh):** Máy tính bảng của An Khải sáng hai tin liền từ "Ban giám đốc": "Chuyện camera ở lounge là sao?"

**AN KHẢI:** "Ban giám đốc hỏi hai lần rồi. Họ biết nhanh thật."

**Shot 3 (8s · Cận cảnh):** Ngọc Diệp tiến lại níu kéo cơ hội nhưng bị chặn lại — An Khải đưa tay chắn ngang.

**NGỌC DIỆP:** "Chị Lan, em chỉ nhất thời hồ đồ. Chị chừa cho em một con đường..."

**Shot 4 (6s · Cận mặt):** Tịch Lan không quay đầu, ánh mắt sắc lẹm.

**TỊCH LAN:** "Con đường đó cô tự đổ rượu lên rồi."

**Shot 5 (5s · Lia máy ngang):** Nhịp dựng gọn gàng, dứt khoát; lia từ lan can xuống sảnh tiệc, khách mời bên dưới ngước nhìn lên.

**Shot 6 (7s · Cận mặt & thoại):**

**NGỌC DIỆP:** "Chị muốn em phải thế nào mới vừa lòng?"

**[LỰA CHỌN 3: dứt Ngọc Diệp thế nào?]**

* **3A** · Cắt đứt hoàn toàn mọi liên kết với kẻ hãm hại. → `S05_A` (đặt cờ TỊCH LAN ĐÃ CẮT ĐỨT)
* **3B** · Để lại một lời cảnh cáo trước khi bước đi. → `S05_B` (không ký gì; nếu đã treo tài trợ ở 2A thì văn bản vẫn nằm chờ chữ ký)

### S05_A · Cắt đứt — Ban công tầng cao (≈34s)

**Bối cảnh & neo không gian:** Cùng ban công; An Khải cầm máy tính bảng, Ngọc Diệp đứng sau tay chắn của anh.

**Ánh sáng & màu sắc:** Xanh lạnh trên ban công, dưới sảnh lấm tấm ánh màn hình điện thoại.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tịch Lan nói với An Khải, mắt vẫn nhìn xuống sảnh.

**TỊCH LAN:** "Khải, mọi thứ còn dính tới nhà họ Lâm, cắt hết."

**Shot 2 (7s · Cận cảnh):** An Khải đưa máy tính bảng: văn bản chấm dứt (nếu đi 2A: chính văn bản đã soạn sẵn ở lounge, đang chờ chữ ký), dòng điều khoản "Bên chấm dứt chịu toàn bộ tiền phạt"; Tịch Lan ký.

**TỊCH LAN:** "Tiền phạt Tịch thị tự trả. Không đòi nhà họ Lâm thứ gì."

**Shot 3 (6s · Cận cảnh):** Tịch Lan mở danh bạ, xóa liên lạc "Diệp"; màn hình tắt.

**AN KHẢI:** "Đã gửi, chị. Không còn dòng nào mang tên Tịch thị."

**Shot 4 (7s · Toàn cảnh từ trên cao):** Dưới sảnh tiệc, điện thoại khách mời lần lượt sáng thông báo; đám đông ngước lên ban công — tin Tịch thị đã gửi văn bản chấm dứt với nhà họ Lâm đã lan.

**Shot 5 (7s · Cận mặt & thoại):**

**TỊCH LAN:** "Từ nay đừng gọi tôi là chị. Tôi không có em gái nào tự đổ rượu lên mình."

### S05_B · Lời cảnh cáo — Ban công tầng cao (≈30s)

**Bối cảnh & neo không gian:** Cùng ban công; An Khải lùi một bước, để hai người đối diện.

**Ánh sáng & màu sắc:** Xanh lạnh, vệt vàng từ sảnh tiệc hắt lên một nửa gương mặt Tịch Lan.

**Shot & góc quay:**

**Shot 1 (6s · Trung cảnh):** Tịch Lan quay lại, lần đầu nhìn thẳng Ngọc Diệp.

**Shot 2 (8s · Cận mặt & thoại):**

**TỊCH LAN:** "Cô còn đứng được ở đây vì tôi chưa muốn cô ngã."

**Shot 3 (6s · Cận mặt & thoại):**

**TỊCH LAN:** "Lần sau dựng kịch, nhớ chọn sân khấu không phải của tôi."

**Shot 4 (5s · Cận cảnh):** Ngọc Diệp cúi đầu, ngón tay gõ vội một dòng tin trên điện thoại giấu trong lòng bàn tay.

**Shot 5 (5s · Trung cảnh):** Tịch Lan bước đi; sau lưng cô, Ngọc Diệp ngẩng lên, mắt đã khô.

### S06 · Vương miện của kẻ không cần ai cứu — Sảnh lớn / Xe sang chờ sẵn (≈44s)

*Nhịp cao trào 1 — BỊ DỒN.*

**Bối cảnh & neo không gian:** Sảnh lớn sang trọng nối ra khu vực xe đỗ, cửa kính cao sáng đèn; ngoài cửa chính là nhóm phóng viên đeo thẻ Đêm Hồng; một xe sang chờ ở cửa chính, một xe khác chờ ở cửa sau; cầu thang từ tầng tiệc đổ xuống giữa sảnh.

**Ánh sáng & màu sắc:** Ánh sáng rực rỡ, sắc nét, tôn thần thái độc lập và quyền lực.

**Shot & góc quay:**

**Shot 1 (4s · Toàn cảnh):** Tịch Lan bước đi thẳng lưng giữa sảnh, trợ lý theo sau.

**Shot 2 (7s · Cận cảnh):** Điện thoại của An Khải: Đêm Hồng lên bài sớm, tít "Ác nữ Tịch Lan chiếu camera khách sạn bêu riếu khách mời để ép nhà họ Lâm"; ảnh bìa là bàn tay Tịch Lan giơ màn hình máy tính bảng về phía đám đông.

**AN KHẢI:** "Họ đăng sớm, chị. Không phải bài hất rượu."

**Shot 3 (6s · Toàn cảnh):** Khách mời dọc sảnh nhìn điện thoại rồi nhìn Tịch Lan, lùi xa từng bước.

**KHÁCH MỜI (vai phụ):** "Camera khách sạn... thế phòng của tôi thì sao?"

**Shot 4 (7s · Trung cảnh):** Ngọc Diệp đi xuống cầu thang, mắt khô, váy còn vệt rượu, dừng ngang vai Tịch Lan.

**NGỌC DIỆP:** "Chị nói em diễn chưa đủ sâu. Em diễn nông là để chị tự tay chiếu cái clip đó."

**Shot 5 (7s · Cận mặt & thoại):**

**NGỌC DIỆP:** "Ác nữ hất rượu, mai người ta quên. Ác nữ soi camera khách, không ai dám ngủ ở khách sạn của chị nữa."

**Shot 6 (6s · Cận mặt & thoại):**

**NGỌC DIỆP:** "Tài trợ của chị là sợi xích. Chị rời ghế, có người hứa nuôi nhà em mà không cần xích."

**Shot 7 (7s · Trung cảnh):** Điện thoại An Khải đổ chuông, màn hình hiện "Ban giám đốc"; anh nghe rồi hạ máy. Tịch Lan nhìn hai cánh cửa: cửa chính đầy đèn flash, cửa sau có xe chờ.

**AN KHẢI:** "Ban giám đốc gọi, chị. Hoặc ra cửa chính xin lỗi trước báo, hoặc rời ghế khách sạn."

**[LỰA CHỌN 4: trả giá bằng gì?]** *(mỗi lựa chọn đều mất một thứ)*

* **4A** · Ra cửa chính lật tin nhắn, cúi đầu xin lỗi khách mời. → `S07_A` *(cần cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI: đi 1A hoặc 2B; và cờ TỊCH LAN ĐÃ CẮT ĐỨT: đi 3A; locked: "Chưa có tin nhắn đặt bài trong tay" / "Tịch thị vẫn còn dây dưa với nhà họ Lâm")* — *Cái giá:* lần cúi đầu đầu tiên của Tịch Lan, trước mặt cả thành phố.
* **4B** · Không nói một lời, lên xe ở cửa sau, bỏ ghế khách sạn. → `S07_B` — *Cái giá:* ghế chủ khách sạn và cái tên của cô.
* **4C** · Chặn Ngọc Diệp giữa sảnh, bắt cô ta cúi đầu xin lỗi trước mọi người. → `S07_C` — *Cái giá:* đám đông, và chính câu chuyện.

### S07_A · Cửa chính — ÁC NỮ KHỞI ĐỘNG (≈46s)

*Nhịp cao trào 2–3 — LẬT BÀI → TRẢ GIÁ.*

**Bối cảnh & neo không gian:** Cửa kính chính của sảnh lớn, bậc thềm, nhóm phóng viên Đêm Hồng; khách mời đứng sau lưng trong sảnh; xe sang chờ sẵn ở chân bậc.

**Ánh sáng & màu sắc:** Đèn flash trắng chớp liên tục trên nền ánh sáng rực rỡ của sảnh.

**Shot & góc quay:**

**Shot 1 (4s · Toàn cảnh):** Tịch Lan bước qua cửa chính; ống kính, đèn flash ập tới; cô dừng lại — lần đầu trong đêm.

**Shot 2 (7s · Cận cảnh):** Tịch Lan tự giơ màn hình về phía ống kính — đúng cử chỉ trên ảnh bìa, lần này do cô chọn: ảnh tin nhắn chụp được trong lounge, phóng to dòng Ngọc Diệp đặt trước cho cái clip / cho khoảnh khắc "giơ màn hình", gửi đi khi đoạn camera còn nằm ở phòng an ninh.

**Shot 3 (6s · Cận mặt & thoại):**

**TỊCH LAN:** "Bài về cái clip được đặt trước khi có cái clip. Cô ấy viết đoạn kết trước khi diễn."

**Shot 4 (8s · Cận mặt & thoại):**

**TỊCH LAN:** "Nhà họ Lâm, tôi cắt trước khi bài này lên, tiền phạt tôi tự trả. Tôi không cần ép ai."

**Shot 5 (7s · Trung cảnh):** Tịch Lan quay vào sảnh, về phía khách mời, và cúi đầu một lần; sau lưng cô, An Khải khựng lại nửa bước.

**TỊCH LAN:** "Chiếu camera của khách là lỗi của tôi. Lời xin lỗi này dành cho các vị, không phải cho cô ta."

**Shot 6 (6s · Trung cảnh):** Đèn flash đồng loạt quay về Ngọc Diệp đang khựng ở ngưỡng cửa; Tịch Lan đi ngang qua, không dừng.

**TỊCH LAN:** "Muốn tôi đóng vai ác thì phải trả cát-xê."

**Shot 7 (8s · Toàn cảnh chậm):** Cửa xe mở ra, Tịch Lan bước vào dứt khoát; An Khải cúi xuống cửa xe.

**AN KHẢI:** "Ban giám đốc gọi lại, chị. Họ rút yêu cầu."

Nụ cười nhạt khép lại mọi lời đàm tiếu. Khung hình dừng lại trên thế chủ động tuyệt đối.

### S07_B · Cửa sau — KHÔNG CẦN AI THƯƠNG (≈28s)

*Nhịp cao trào 2–3 — LẬT BÀI (bằng cách rời bàn) → TRẢ GIÁ.*

**Bối cảnh & neo không gian:** Cửa sau sảnh lớn mở ra lối xe; chiếc xe sang chờ sẵn, cửa kính cao sáng đèn phía sau lưng.

**Ánh sáng & màu sắc:** Ánh vàng lạnh của lối xe, bên trong xe tối, chỉ có màn hình điện thoại.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tịch Lan rẽ khỏi cửa chính, đi thẳng ra cửa sau, không ngoái lại; An Khải mở cửa xe. Cửa xe mở ra, Tịch Lan bước vào dứt khoát.

**Shot 2 (7s · Cận cảnh):** Trong xe, điện thoại của An Khải: bài camera đứng đầu trang, bình luận chảy liên tục.

**AN KHẢI:** "Ban giám đốc muốn chị tạm rời ghế khách sạn."

**Shot 3 (7s · Cận mặt & thoại):**

**TỊCH LAN:** "Cho họ cái ghế. Để họ viết. Tôi chưa từng cần ai thương."

**Shot 4 (7s · Toàn cảnh chậm):** Cô úp điện thoại xuống ghế (nếu ĐÃ NẮM TIN NHẮN ĐẶT BÀI: ngay trước khi úp, màn hình vẫn đang mở ảnh tin nhắn đặt bài — cô giữ nó, không gửi cho ai); xe lăn bánh, khung hình dừng trên ô cửa kính sảnh lớn sáng đèn phía sau.

### S07_C · Giữa sảnh — ĐÚNG NHƯ LỜI ĐỒN (≈32s)

*Nhịp cao trào 2–3 — LẬT BÀI (sai bài) → TRẢ GIÁ.*

**Bối cảnh & neo không gian:** Giữa sảnh lớn, khách mời đứng dọc hai bên; cửa kính chính phía sau, phóng viên Đêm Hồng áp sát bên ngoài.

**Ánh sáng & màu sắc:** Ánh sáng rực rỡ chuyển trắng gắt khi đèn flash lóe qua kính.

**Shot & góc quay:**

**Shot 1 (7s · Trung cảnh):** Tịch Lan bước chắn ngang lối Ngọc Diệp ra cửa.

**TỊCH LAN:** "Xin lỗi. Ở đây. Trước mặt họ."

**Shot 2 (7s · Toàn cảnh):** Ngọc Diệp cúi gập người, nước mắt rơi; đèn flash Đêm Hồng lóe liên tục qua cửa kính; khách mời lùi lại, xì xào "quá đáng rồi".

**Shot 3 (6s · Cận mặt & thoại):**

**NGỌC DIỆP:** *(thì thầm, vẫn cúi đầu)* "Cảm ơn chị. Tấm này đẹp hơn tấm em đặt."

**Shot 4 (6s · Cận cảnh):** Điện thoại của An Khải: bài camera vừa đổi ảnh bìa — Ngọc Diệp cúi đầu khóc trước Tịch Lan.

**AN KHẢI:** "Chị... bài vừa đổi ảnh bìa."

**Shot 5 (6s · Cận mặt):** Tịch Lan đứng giữa sảnh đã trống người, lần đầu không có câu nào để nói. Khung hình dừng.

### CÁC KẾT CỤC

#### END_AC_NU_KHOI_DONG · ENDING 1 – Ác Nữ Khởi Động *(True)*

*Cách đạt:* `S06` → chọn 4A, cần cờ ĐÃ NẮM TIN NHẮN ĐẶT BÀI (đi 1A hoặc 2B) và cờ TỊCH LAN ĐÃ CẮT ĐỨT (đi 3A) → `S07_A`. Twist lộ trọn: bài về cái clip được đặt trước khi có cái clip; hợp đồng đã cắt vô điều kiện nên chữ "ép" trong tít bài sập; ban giám đốc rút tối hậu thư. Tịch Lan bước lên đỉnh cao mới bằng chính thực lực của mình — trả giá bằng tiền phạt và một lần cúi đầu, đúng người, đúng lỗi. *Gợi ý chơi lại:* nhặt cờ còn thiếu (tin nhắn: 1A/2B; cắt đứt: 3A).

**Lời dẫn (VO / Dòng kết):** "Ác nữ không cần làm chính diện. Cô chỉ cần là người duy nhất đọc hết tin nhắn."

#### END_KHONG_CAN_AI_THUONG · ENDING 2 – Không Cần Ai Thương *(Bittersweet)*

*Cách đạt:* `S06` → chọn 4B (mở với mọi tổ hợp cờ) → `S07_B`. Lạnh lùng, tự do và bất khả xâm phạm — nhưng mất ghế khách sạn vào tay đúng người Ngọc Diệp chờ, và cả thành phố tin bài camera. Nếu đang giữ tin nhắn đặt bài: cô cầm con dao mà không rút (gộp từ kết cũ `END_GIU_DAO_KHONG_RUT`). *Gợi ý chơi lại:* giữ tin nhắn đặt bài và ký cắt đứt ở ban công (3A), rồi bước ra cửa chính (4A).

**Lời dẫn (VO / Dòng kết):** "Cô giữ được mình. Thành phố giữ cái tên ác nữ."

#### END_DUNG_NHU_LOI_DON · ENDING 3 – Đúng Như Lời Đồn *(Bad)*

*Cách đạt:* `S06` → chọn 4C (mở với mọi tổ hợp cờ) → `S07_C`. Bị lật ngược: Tịch Lan tự tay dựng cho Ngọc Diệp tấm ảnh nạn nhân hoàn hảo; đám đông đã đứng về phía cô quay lưng lại, vở kịch thành sự thật. *Gợi ý chơi lại:* từ `S06`, chọn 4B; hoặc nhặt đủ hai cờ (tin nhắn: 1A/2B; cắt đứt: 3A) để mở 4A.

**Lời dẫn (VO / Dòng kết):** "Cô thắng vở kịch. Rồi đứng yên cho kẻ khác viết cái kết."

---

### Ghi chú lệch chuẩn

**Thay đổi so với bản gốc:**

* Đặt tên vai: Kẻ hãm hại = Lâm Ngọc Diệp (`lam_ngoc_diep`), Trợ lý = An Khải (`an_khai`). Thẻ thoại "KẺ HÃM HẠI" đổi thành "NGỌC DIỆP"; nội dung thoại giữ nguyên. Không thêm nhân vật có tên; thợ ảnh, phóng viên, khách mời là vai phụ không tên; ban giám đốc chỉ qua tin nhắn/cuộc gọi.
* **Twist (mới):** màn kịch "hất rượu" nông có chủ đích — Ngọc Diệp đứng khóc dưới mắt camera để Tịch Lan (chủ khách sạn) tự tay chiếu đoạn camera an ninh trước khách mời; bài thật cô ta đặt là "ác nữ chiếu camera khách sạn bêu riếu khách để ép nhà họ Lâm". Động cơ: tài trợ là sợi xích, có người trong ban giám đốc hứa nuôi nhà họ Lâm nếu Tịch Lan mất ghế (`S06` Shot 6–7). Twist đảo hai niềm tin: (1) Ngọc Diệp không vụng, cô ta là người viết kịch bản; (2) nước đi người chơi tưởng thắng (tung đoạn camera ở `S02`) chính là cái bẫy — và câu thoại gốc "Diễn chưa đủ sâu..." bị Ngọc Diệp ném ngược lại ở `S06`. Lộ một nửa ở `S06` (mọi tuyến), lộ trọn ở `S07_A` nhờ cờ tin nhắn người chơi tự nhặt. Không deus ex, không nhân vật mới.
* **Manh mối gài (S01–S04):** hình ảnh — `S01` Shot 1 Ngọc Diệp liếc lên camera rồi lùi đứng đúng dưới nó; `S02_A` Shot 4 / `S02_B` Shot 4 thợ ảnh chụp bàn tay Tịch Lan giơ màn hình chứ không chụp Ngọc Diệp; `S02_B` Shot 5 khóe môi Ngọc Diệp giật lên; `S04` Shot 2 ban giám đốc nhắn hỏi "chuyện camera" hai lần (mọi tuyến). Thoại nghe vô hại — `S01` "Ở đây chỗ nào cũng là mắt của chị ấy, em biết kêu ai?" (thật ra là tít bài); `S03_A` "nói chị trả thù, nói chị ép nhà em!"; `S04` "Họ biết nhanh thật." Chữ trên màn hình — `S02_A` "Bài 2 chờ clip", `S03_B` "Chụp cả lúc chị ta giơ màn hình" (20:40). Thêm `S05_B`: Ngọc Diệp gõ vội một dòng tin, mắt đã khô. Mọi tuyến gặp ít nhất 4 manh mối (liếc camera + "mắt của chị ấy" + thợ ảnh chụp màn hình + ban giám đốc biết nhanh).
* **Cao trào 3 nhịp ở 2 cảnh cuối trước kết:** `S06` = BỊ DỒN (bài camera lên sớm, ảnh bìa là tay Tịch Lan, khách mời lùi xa, Ngọc Diệp lật mặt nạ và nói vì sao, tối hậu thư của ban giám đốc) → `S07_*` = LẬT BÀI (4A lật tin nhắn trước báo giới / 4B rời bàn / 4C bắt cúi đầu) → TRẢ GIÁ (cúi đầu / mất ghế và tên / mất đám đông). LỰA CHỌN 4 ghi rõ cái giá từng phương án.
* 2 cờ: `nam_tin_dat_bai` (đặt 1A, 2B; đọc 4A và biến thể `S07_B`) và `cat_dut_ke_hai_minh` (giữ ID cờ của bản 1:1, đặt ở 3A như bản 1:1; đọc 4A). Cờ chỉ xóa ở `S01`.
* 3 chỗ rẽ thật: 1A/1B → `S02_A`/`S02_B`; 2A/2B → `S03_A`/`S03_B` (treo tài trợ, khách bỏ Ngọc Diệp / lật thợ ảnh, ống kính quay về Ngọc Diệp); 3A/3B → `S05_A`/`S05_B` (ký cắt đứt, tự trả tiền phạt / cảnh cáo, Ngọc Diệp chưa buông). Hội tụ ở `S04` và `S06`.
* Thêm LỰA CHỌN 4 có khóa ở `S06` (bản gốc kết thúc thẳng sau `S04`).
* Kết: giữ 2 kết gốc, thêm `END_DUNG_NHU_LOI_DON` (Bad). Hai kết gốc đổi điều kiện: bản 1:1 nối 3A → `END_KHONG_CAN_AI_THUONG`, 3B → `END_AC_NU_KHOI_DONG` (suy luận của biên tập); nay `END_AC_NU_KHOI_DONG` là True (4A, cần cả hai cờ), `END_KHONG_CAN_AI_THUONG` là Bittersweet (4B).
* Đặt trước khi dùng: mắt camera trên trần và lệnh lấy đoạn camera (`S01` → `S02_*`); ly rượu còn đầy (`S01` → `S02_A`); thợ ảnh Đêm Hồng ở cửa (`S01` → `S02_*`, `S03_B`, ảnh bìa `S06`); tài trợ của Tịch thị cho nhà họ Lâm (`S01` → `S03_A`, `S05_A`, `S06`, `S07_A`); văn bản chấm dứt (`S03_A` soạn, chờ ký → `S05_A` ký); ban giám đốc (`S04` tin nhắn → `S06` cuộc gọi → `S07_A`/`S07_B`); khách sạn thuộc Tịch thị (Tóm tắt, `S03_B`); xe ở hai cửa và phóng viên ở cửa chính (`S06` → `S07_*`).
* **Shot ngắn:** mọi shot 4–8s, không có ngoại lệ > 8s.

**Sửa logic và nâng twist (vòng kiểm tra):**

* `S02_A` Bối cảnh: điện thoại Ngọc Diệp "úp" → "để ngửa" (úp thì Shot 2 không đọc được dòng xem trước).
* `S03_A` Shot 1: "đứng dậy" → "bước ra giữa vòng khách"; `S02_B` Bối cảnh: "ngồi trên sofa" → "đứng cạnh sofa".
* `S07_A` Shot 2: bỏ câu chỉ đúng khi có cả hai tin nhắn; trung tính cho cả tuyến 1A lẫn 2B; Tịch Lan tự giơ màn hình, lặp lại đúng cử chỉ trên ảnh bìa.
* `S06`: thêm thoại Ngọc Diệp vì sao bài camera mạnh hơn bài hất rượu, và tối hậu thư của ban giám đốc trước LỰA CHỌN 4; `S07_A` Shot 5 An Khải khựng lại khi cô cúi đầu.

**Hoàn thiện lần cuối:**

* **Gộp 4 → 3 kết (giữ 2 kết của tác giả).** Bảng đổi mã: `END_AC_NU_KHOI_DONG` giữ nguyên (4A, `S07_A`) · `END_KHONG_CAN_AI_THUONG` giữ nguyên (4B, `S07_B`) và nhận phần hồn của `END_GIU_DAO_KHONG_RUT` qua biến thể cờ tin nhắn ở `S07_B` Shot 4 · `END_GIU_DAO_KHONG_RUT` bỏ (cùng lựa chọn 4C cũ và cảnh `S07_C` cũ "Phóng viên thu máy rời đi") · `END_DUNG_NHU_LOI_DON` giữ ID, đổi thứ tự: lựa chọn 4D → **4C**, cảnh `S07_D` → **`S07_C`**, node `E_D` → `E_C`, ENDING 4 → ENDING 3. Lý do bỏ "Giữ Dao": cảm giác trùng Bittersweet với kết 2; nay 3 kết khác hẳn nhau (thắng công khai / tự do mất ghế / bị lật ngược).
* **Cờ cắt đứt chỉ đặt ở 3A (như bản 1:1); 2A chuyển thành treo tài trợ.** `S03_A`: thoại "rút toàn bộ" → "treo lại", Shot 2 văn bản chấm dứt "Chờ chữ ký", Tịch Lan chưa ký; Ngọc Diệp thêm "nói chị ép nhà em" (manh mối cho tít bài). Sửa hai điểm yếu cùng lúc: (1) LỰA CHỌN 3 nay luôn quyết định cờ trên mọi tuyến; (2) treo tài trợ công khai đúng là trông như trả thù/ép — nên chỉ khi thực sự ký cắt vô điều kiện ở 3A thì câu "Tôi không cần ép ai" ở `S07_A` mới đứng vững.
* **`S05_A` cắt đứt có giá và có lý:** Tịch Lan ký văn bản (nếu đi 2A: chính văn bản chờ ký ở lounge), điều khoản "Bên chấm dứt chịu toàn bộ tiền phạt", thoại mới "Tiền phạt Tịch thị tự trả. Không đòi nhà họ Lâm thứ gì." → không đòi gì thì không có "ép", tự trả phạt thì không phải trả thù. `S07_A` Shot 4 thêm "tiền phạt tôi tự trả" (8s).
* **Động cơ sâu của Ngọc Diệp:** `S06` Shot 6 mới "Tài trợ của chị là sợi xích. Chị rời ghế, có người hứa nuôi nhà em mà không cần xích." + Shot 7 cuộc gọi "Ban giám đốc" ngay sau câu đó; manh mối công bằng ở `S04` Shot 2 mới (ban giám đốc nhắn hỏi "chuyện camera" hai lần, "Họ biết nhanh thật"); trả nợ ở `S07_A` Shot 7 ("Họ rút yêu cầu") và `S07_B` ("Ban giám đốc muốn chị tạm rời ghế"). Tóm tắt, Tuyến nhân vật cập nhật theo.
* **Cân lại `S06` 50 → 44s:** gộp hai câu ngắn của Ngọc Diệp vào Shot 4, Shot 1 7 → 4s, Shot 3 7 → 6s, bỏ câu "Để xem lần này ai đứng trước ống kính." (chỉ hợp với 4A, lộ hướng trước lựa chọn) thay bằng hình Tịch Lan nhìn hai cánh cửa. `S04` 35 → 39s (thêm Shot 2), `S05_A` 30 → 34s, `S07_A` 44 → 46s, `S07_B` 27 → 28s.
* Mermaid, bảng cờ, gợi ý khóa, gợi ý chơi lại cập nhật theo (cắt đứt: chỉ 3A; không còn nhắc 4C cũ).

**Bảng cờ:**

| Cờ | Đặt ở (cảnh cho thấy) | Đọc ở |
|---|---|---|
| `nam_tin_dat_bai` ĐÃ NẮM TIN NHẮN ĐẶT BÀI | 1A (`S02_A` Shot 2: Tịch Lan chụp màn hình tin Đêm Hồng) · 2B (`S03_B` Shot 2: An Khải chụp tin nhắn trên máy thợ ảnh) | 4A; biến thể `S07_B` Shot 4 |
| `cat_dut_ke_hai_minh` TỊCH LAN ĐÃ CẮT ĐỨT | 3A (`S05_A` Shot 2: ký văn bản chấm dứt, tự trả tiền phạt) | 4A |

**Liệt kê đường đi (kiểm bằng script, 8 đường × 3 phương án cuối):**

| Đường | Cờ có ở `S06` | Mở ở LỰA CHỌN 4 | Khóa |
|---|---|---|---|
| 1A-2A-3A · 1A-2B-3A · 1B-2B-3A | tin nhắn + cắt đứt | 4A, 4B, 4C | — |
| 1A-2A-3B · 1A-2B-3B · 1B-2B-3B | chỉ tin nhắn | 4B, 4C | 4A |
| 1B-2A-3A | chỉ cắt đứt | 4B, 4C | 4A |
| 1B-2A-3B | không cờ nào | 4B, 4C | 4A |

`END_AC_NU_KHOI_DONG` đạt bằng 3 đường; `END_KHONG_CAN_AI_THUONG` và `END_DUNG_NHU_LOI_DON` mỗi kết 8 đường. Tối thiểu 2 phương án mở ở mọi tổ hợp.

**Đường đi bảo đảm gì khi hội tụ:** `S04` — trên cả hai tuyến (`S03_A`, `S03_B`) đám đông đã quay lưng với Ngọc Diệp, nên "Về cô ấy nhiều hơn" và việc cô ta lên níu kéo đều đúng; tin ban giám đốc hỏi "chuyện camera" đúng vì mọi tuyến đều chiếu camera ở `S02_*`. `S05_A` — "mọi thứ còn dính tới nhà họ Lâm, cắt hết" đúng cả khi 2A đã treo tài trợ (biến thể: ký đúng văn bản chờ sẵn) lẫn 2B (soạn mới). `S05_B` — lời cảnh cáo đúng trên cả hai tuyến; ở 2A văn bản vẫn nằm chờ ký. `S06` — bài camera là bài đặt sẵn, ảnh bìa do thợ ảnh chụp ở `S02_*` (mọi tuyến), không cần cờ; Ngọc Diệp xuống sảnh trên cả hai tuyến ban công; câu "sợi xích" đúng dù tài trợ đã cắt hay chỉ treo. `S07_A` chỉ đến được khi có cả hai cờ (câu "đặt trước khi có cái clip" đúng cho cả tin "Bài 2 chờ clip" lẫn "Chụp cả lúc chị ta giơ màn hình"; "tôi cắt trước khi bài này lên" đúng vì 3A ở `S05_A`, trước `S06`). `S07_B` có biến thể theo cờ tin nhắn; `S07_C` không nhắc cờ.

**Thời lượng ước tính theo đường:** S01 36 + S02 36 + S03 35/36 + S04 39 + S05 34/30 + S06 44 ≈ 220–225s, cộng cảnh kết (`S07_A` 46s, `S07_B` 28s, `S07_C` 32s): ngắn nhất ≈ 248s (4B), dài nhất ≈ 271s (4A).

**Hậu kỳ:** 12 cảnh `S..` + 3 kết = 15 (trong khung 15–20).

**Lựa chọn yếu nhất:** LỰA CHỌN 2 trên tuyến 1A — cả 2A lẫn 2B đều không thêm cờ mới (đã có tin nhắn); khác nhau ở cảnh `S03_A`/`S03_B` và biến thể văn bản chờ ký ở `S05_A`/`S05_B`.

**Giữ nguyên nguyên văn:** Tóm tắt; toàn bộ thoại bản gốc ("Tịch Lan, chị đừng ép em...", "Cô chưa đủ tư cách để tôi ép.", "Diễn chưa đủ sâu thì đừng bước vào sân khấu của tôi."); 6 nhãn lựa chọn 1A–3B; các dòng bối cảnh/ánh sáng của `S01`, `S02`, `S03`, `S04` gốc (nay ở `S01`, `S02_A`/`S02_B`, `S04`, `S06`); các dòng shot gốc giữ trong `S01`, `S02_*`, `S04`, `S06`, `S07_A`, `S07_B` (có chèn tên nhân vật). Mô tả kết gốc giữ trong "Cách đạt".

**Lỗ hổng của bản 1:1 và cách sửa:**

* Cả ba lựa chọn hội tụ, không đổi gì → 3 chỗ rẽ sang cảnh khác nhau + 2 cờ + lựa chọn 4 có khóa.
* 1A không nhắc bằng chứng nhưng `S02` luôn có bằng chứng → bằng chứng (đoạn camera) do An Khải đi lấy từ `S01`, tới nơi trên cả hai tuyến; 1A chỉ thêm phần bóc trần bằng lời trước đó.
* "Bằng chứng" chưa nói là gì, Trợ lý chỉ xuất hiện ở `S02` → An Khải có mặt và được sai đi ở `S01`; bằng chứng = camera góc sofa mốc 21:05 (và tin nhắn đặt bài nếu nhặt cờ).
* `S03` có cảnh níu kéo dù 2B làm đối phương mất sạch uy tín → níu kéo là hệ quả của việc mất uy tín, đúng trên cả hai tuyến.
* 3A/3B cùng tới `S04`, không có thoại cảnh cáo → tách `S05_A`/`S05_B`, 3B có thoại cảnh cáo trên hình.
* `S03`, `S04` gốc không có thoại → thêm thoại ngắn.
* Điều kiện kết cục là suy luận → nay quyết định bằng lựa chọn 4 có khóa theo cờ.
* Bản gốc không có twist hay cao trào (đối thủ bị lật ngay ở `S02`, phần sau chỉ là đi ra) → twist đoạn camera là mồi + nhịp bị dồn ở `S06`.

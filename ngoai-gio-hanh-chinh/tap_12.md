# NGOÀI GIỜ HÀNH CHÍNH — TẬP 12 · Chính thức yêu anh ngoài giờ hành chính

> Kịch bản sản xuất V2 · Player Agency. Mỗi HK là một video hậu kỳ; chỉ phát ENTRY/NEXT đủ điều kiện (không chạy HK theo số), ghi lựa chọn một lần và chạy derive sau mỗi lựa chọn. Sơ đồ dưới vẽ mọi edge có điều kiện — điều kiện chính xác nằm trong từng HK.


**Thể loại:** Live-action 9:16 · BL công sở Hàn Quốc (Seoul · NOVA) · tương tác Player Agency V2 · 20 HK / 60 shot.

**Cơ chế:** Mục tiêu: Kết quả công việc độc lập; chỉ xác nhận yêu khi có quyết định và điều kiện phù hợp. Nguy cơ: Không đồng nhất thành công nghề nghiệp với yêu đương. D chỉ xác nhận tình cảm nếu J mở lời/đồng ý trao đổi. ENTRY: `E12-HK01 nếu CREDIT ∈ {Y} / E12-HK02 nếu CREDIT ∈ {N}`.

**Cấu trúc:** 20/20 HK · 60 shot · footage toàn nhánh 347 giây · lượt mẫu 76–117 giây. Điểm nối: Kế thừa trạng thái END đúng nhánh; không tự chọn tuyến ở tập trước. Điều kiện ENTRY phía dưới. Cliffhanger: 7 kết thúc, không tự reset lịch sử. Trang phục: EP12 tuần kế, J sơ mi ngà, cardigan sage, quần than; D sơ mi xanh than, quần xám, P02. T/R trang phục chuẩn. J còn làm hoặc đang bàn giao nên vẫn P07 tại NOVA; đến quán bỏ thẻ vào túi, không tự đổi áo. Không tự tạo trạng thái đã nghỉ hoàn tất.


### Sơ đồ phân nhánh TẬP 12
```mermaid
flowchart TD
    S01["S01 · HK01 · Kết quả review — xác minh"]
    S02["S02 · HK02 · Kết quả review — chờ"]
    S03["S03 · HK03 · Con đường nghề nghiệp — Ca"]
    S04["S04 · HK04 · Con đường nghề nghiệp — Cb"]
    S05["S05 · HK05 · Con đường nghề nghiệp — Cc"]
    S06["S06 · HK06 · Con đường nghề nghiệp — Cd"]
    S07["S07 · HK07 · Không cần sống trong cái bóng"]
    S08["S08 · HK08 · Tên mình trên hồ sơ"]
    S09["S09 · HK09 · Công việc riêng, thời gian chung"]
    S10["S10 · HK10 · Không thêm lời hứa"]
    S11["S11 · HK11 · Tuyến D · Lần cuối cùng gọi tên"]
    S12["S12 · HK12 · Tuyến T · Gặp nhau không vì chức danh"]
    S13["S13 · HK13 · Tuyến I · Một mình cũng là lựa chọn"]
    S14(["S14 · END01 · Chính thức yêu Do-yoon"])
    S15(["S15 · END02 · Bí mật của những ngày mưa"])
    S16(["S16 · END03 · Chậm thôi, Do-yoon"])
    S17(["S17 · END04 · Gặp Tae-oh ngoài chức danh"])
    S18(["S18 · END05 · Một lời hẹn còn để ngỏ"])
    S19(["S19 · END06 · Một người đáng nhớ"])
    S20(["S20 · END07 · Tên của chính em"])
    START["ENTRY · Điểm nối từ tập trước"]
    CH1{"LỰA CHỌN 1: Đứng dưới cái bóng của ai?"}
    CH2{"LỰA CHỌN 2: Lời cuối gọi tên — sao?"}
    START --> S01
    START --> S02
    S01 --> S03
    S01 --> S04
    S01 --> S05
    S01 --> S06
    S02 --> S03
    S02 --> S04
    S02 --> S05
    S02 --> S06
    S03 --> S07
    S04 --> S07
    S05 --> S07
    S06 --> S07
    S07 --> CH1
    CH1 -->|"Tên mình trên hồ sơ"| S08
    CH1 -->|"Công việc riêng, thời gian chung"| S09
    CH1 -->|"Không thêm lời hứa"| S10
    S08 --> S11
    S08 --> S12
    S08 --> S13
    S09 --> S11
    S09 --> S12
    S09 --> S13
    S10 --> S11
    S10 --> S12
    S10 --> S13
    S11 --> CH2
    CH2 -->|"END02 · Bí mật của những ngày mưa"| S15
    CH2 -->|"END01 · Chính thức yêu Do-yoon"| S14
    CH2 -->|"END03 · Chậm thôi, Do-yoon"| S16
    CH2 -->|"END03 · Chậm thôi, Do-yoon"| S16
    CH2 -->|"END06 · Một người đáng nhớ"| S19
    S12 --> CH2
    CH2 -->|"END04 · Gặp Tae-oh ngoài chức danh"| S17
    CH2 -->|"END05 · Một lời hẹn còn để ngỏ"| S18
    CH2 -->|"END05 · Một lời hẹn còn để ngỏ"| S18
    CH2 -->|"END06 · Một người đáng nhớ"| S19
    S13 --> CH2
    CH2 -->|"END07 · Tên của chính em"| S20
    CH2 -->|"END06 · Một người đáng nhớ"| S19
```

### Tuyến nhân vật

CH01 · J · Yoon Jae-in (윤재인)

Thông số  25 tuổi · 175 cm · 62 kg

Tạo hình  Nam Hàn Quốc, trưởng thành, chuyên viên thiết kế; thân thanh mảnh, vai khoảng 42 cm, ngực 88 cm, eo 73 cm, chân dài cân đối. Mặt trái xoan hơi góc cạnh, cằm gọn, mũi thẳng nhỏ, mắt nâu đen hai mí, nốt ruồi dưới mắt trái, tóc đen comma hair rẽ 6:4, da sáng ấm có lỗ chân lông. Không râu. Bàn tay thon, P01 tay trái.

Giọng  Giọng nam trung sáng, Seoul chuẩn khi bản địa hóa, tiếng Việt tự nhiên ở bản này; nhịp 3–3,5 tiếng/giây; mỉa nhẹ khi ngượng, hạ âm cuối khi nghiêm túc. Chạm gáy tay phải hoặc nhìn laptop để tránh mắt; giận thì hàm siết, không hét.

Tâm lý  Tài năng, muốn được ghi tên bằng năng lực. Sợ bị xem là được ưu ái; đã rung động với D ba tháng trước; giữ độc lập, có quyền nói không. Arc: từ phòng thủ, ghen ngầm đến nói rõ điều mình muốn; không phụ thuộc việc yêu D.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. slim elegant Korean adult man, 175 cm, black comma hair with 6:4 part, mole below left eye, warm fair natural skin, oval angular jaw, expressive brown-black eyes, ivory shirt, black trousers, brown leather watch left wrist, white sneakers. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH02 · D · Seo Do-yoon (서도윤)

Thông số  30 tuổi · 190 cm · 92 kg

Tạo hình  Nam Hàn Quốc, trưởng nhóm chiến lược, không quản lý lương J. Vai khoảng 54 cm, ngực 110 cm, eo 84 cm, lưng chữ V, cổ và cánh tay săn, bàn tay to. Hàm rõ, mũi cao, mắt đen sâu mí lót, lông mày ngang, tóc đen vuốt ngược nhẹ 7:3, da ngăm sáng tự nhiên, không râu. P02 tay trái.

Giọng  Giọng nam trầm, nhịp 2,8–3,2 tiếng/giây, âm lượng thấp; tán tỉnh bằng câu ngắn và nhếch môi rất nhẹ. Khi căng thẳng đặt bút, nhìn thẳng; tránh chặn cửa/giữ tay khi J muốn đi.

Tâm lý  Giỏi chiến lược, ngại đặt tên cảm xúc vì sợ ảnh hưởng sự nghiệp J. Giữ P10 từ lần gặp đầu; đã chia tay H trước đó. Tách tình cảm khỏi quyết định dự án. Arc: học cách lên tiếng đúng lúc, thừa nhận lỗi né tránh, tôn trọng lựa chọn.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. tall broad shouldered athletic Korean adult man, 190 cm, mature masculine angular jaw, deep black eyes, lightly swept back black 7:3 hair, warm tan skin, fitted navy shirt, charcoal trousers, silver steel watch left wrist, black shoes. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH03 · N · Choi Na-ri (최나리)

Thông số  26 tuổi · 164 cm · 54 kg

Tạo hình  Nữ Hàn, mặt oval, mắt nâu sáng, tóc nâu đen ngang vai rẽ giữa, kính kim loại mảnh, blazer kem, áo trắng, quần be, giày bệt; dáng nhanh nhẹn.

Giọng  Giọng nữ trung sáng, nhanh vừa, nhướng mày khi trêu, biết ngừng nếu J khó chịu.

Tâm lý  Bạn đồng nghiệp J, phát hiện chemistry; không phát tán ảnh. Giúp kiểm tra thông tin khi được nhờ, không nói thay J.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. Korean adult woman, shoulder length dark brown hair, thin metal glasses, cream blazer, ivory blouse, warm clever expression. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH04 · M · Kwon Min-seok (권민석)

Thông số  29 tuổi · 181 cm · 78 kg

Tạo hình  Nam Hàn, dáng thể thao, mặt dài sắc, undercut đen, kính chữ nhật kim loại, sơ mi xám graphite, quần đen, giày da. Không nhầm D: tóc cắt sát hai bên, có kính.

Giọng  Giọng nam trung thấp, nhanh, khô, mỉa mai; đặt bút mạnh, cười nhạt, khi bị chất vấn thì kéo kính.

Tâm lý  Đối thủ thành tích D; sợ mất quyền điều phối dự án AER. Dùng ảnh/tin đồn và cách ghi tên để củng cố vị trí; không phải mọi đề xuất đều sai. Không bịa chứng cứ ngoài nội dung.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. Korean adult man, athletic, angular long face, black undercut, rectangular metal glasses, graphite gray shirt, black trousers, cool ambitious expression. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH05 · H · Baek Hyun-woo (백현우)

Thông số  31 tuổi · 183 cm · 76 kg

Tạo hình  Nam Hàn, đại diện khách hàng AER, mặt sắc thanh, tóc đen gợn nhẹ ngôi giữa, da sáng trung tính, mắt nâu, suit than, sơ mi trắng, khăn túi màu rượu.

Giọng  Giọng nam mượt, nói chậm, cười xã giao; nhìn D lâu hơn khi nhắc quá khứ.

Tâm lý  Người yêu cũ D, chưa buông hẳn, muốn tìm lại sự thân thuộc; thay đổi phạm vi dự án vì cả mục tiêu nhãn hàng lẫn tính cạnh tranh. D không đáp lại tình cảm cũ.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. sophisticated Korean adult man, wavy center parted black hair, charcoal suit, white shirt, burgundy pocket square, confident refined face. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH06 · T · Lee Tae-oh (이태오)

Thông số  32 tuổi · 187 cm · 82 kg

Tạo hình  Nam Hàn, giám đốc sáng tạo mới, dáng cao săn, tóc đen tro rẽ 5:5, mặt dài đẹp, mắt nâu, blazer be, áo đen, quần than, giày nâu tối.

Giọng  Giọng nam trung ấm, rõ, tốc độ vừa; nói thẳng, bình tĩnh.

Tâm lý  Biết portfolio J từ trước; đánh giá qua R. Có cảm tình, nhưng không hẹn hò nếu còn quyền quản lý/đánh giá/ảnh hưởng quyền lợi. END04 chỉ sau khi R xác nhận nhóm báo cáo độc lập và T rút toàn bộ quyền đánh giá/điều phối J. Không khuyến khích J đổi việc vì tình cảm.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. handsome Korean adult creative director, ash black center parted hair, tall athletic build, beige blazer over black shirt, polished warm expression. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH07 · R · Han Mi-ra (한미라)

Thông số  39 tuổi · 168 cm · 58 kg

Tạo hình  Nữ Hàn, quản lý vận hành/đầu mối HR độc lập; tóc đen bob cằm, mắt nâu, blazer navy, sơ mi kem, kính không có; bút bạc P20.

Giọng  Giọng nữ trung trầm, dứt khoát, không lên giọng, ghi chép trước khi kết luận.

Tâm lý  Bảo vệ quy trình ghi nhận và quyền riêng tư; không kết luận trước rà soát. Nhận đơn/nguyện vọng qua kênh chính thức, không hỏi xu hướng tính dục.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. Korean adult woman age 39, neat chin-length black bob, navy blazer, ivory shirt, composed independent project operations manager. Full-body front/3-4/profile/back turnaround, neutral gray background.

CH08 · O · Oh Ji-ho (오지호)

Thông số  27 tuổi · 176 cm · 69 kg

Tạo hình  Nam Hàn, điều phối viên, tóc đen textured crop, mặt tròn nhẹ, cardigan xám nhạt, áo xanh nhạt, quần đen.

Giọng  Giọng nam trung, hơi nhanh, bối rối khi bị hỏi; tránh nhìn lâu.

Tâm lý  Chụp ảnh công việc/ảnh quán và chia sẻ thiếu suy nghĩ; không tự khẳng định động cơ ác. M phát tán lại để đặt nghi vấn. Chỉ xuất hiện rõ nếu nhánh tìm nguồn/được ghi.

Reference EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin. Korean adult male project coordinator, textured black crop, gray cardigan, pale blue shirt, round friendly face. Full-body front/3-4/profile/back turnaround, neutral gray background.

05 / Environment Bible

BG01 · Văn phòng NOVA, Gangnam

Tầng 18, 20 × 14 m, trần 3,2 m. Kính phía bắc nhìn skyline hư cấu Seoul; thảm xám, bàn walnut 140 × 70 × 74 cm, ghế đen. Bàn J cạnh kính, N bên trái J; D ở dãy đối diện; M gần đầu dãy. Cửa phòng họp phía đông, pantry phía tây, lối thoát rộng 1,5 m phía nam. Trục chính đông–tây; máy bên lối nam. Ngày 5200K qua kính, đêm đèn bàn 3200K; không tự đổi layout.

SFX  điều hòa, bàn phím, ghế dịch

BG02 · Phòng họp kính

7 × 5 m, bàn walnut 3,2 × 1,1 m, 8 ghế than. Cửa kính phía nam, màn hình LED ở tường đông; J bên trái bàn gần màn hình, D đối diện, M ở đầu phía đông; N phía cửa, khách phía bắc. Máy phía nam, không đảo hướng ánh nhìn. Đèn trần 4500K, ánh kính xanh nhẹ. Dùng laptop/P12 tại mép bàn, không tạo bản khác.

SFX  giấy, bút, máy chiếu, điều hòa

BG03 · Pantry

4 × 3 m, cửa nam, quầy chữ L gỗ sồi mặt đá kem cao 92 cm, máy espresso đen phía tây, bồn inox đông; cốc đen D và cốc ngà J ở kệ. J bên trái khung, D bên phải; máy từ cửa nam. Đèn 4000K, đêm 3200K.

SFX  máy pha, cốc chạm đá

BG04 · Sân hiên cà phê Seongsu

Sân 7 × 6 m, sàn gỗ tối, lan can kính phía bắc cao 1,1 m, chậu cây bên đông, lối cửa kính phía nam; bàn hai người 70 × 70 cm gần lan can, J bên trái nhìn từ lối vào, D bên phải; lối giữa ghế rộng 1 m. Đèn dây amber 3000K, skyline mờ không logo. Trục dọc bàn; máy phía nam. Quán hư cấu, không sao chép địa điểm thật.

SFX  gió nhẹ, nhạc quán không lời, ly sứ

BG05 · Khách sạn công tác Busan

Hành lang rộng 1,8 m, tường be, thảm xám, đèn 3000K. Phòng J 1208 bên trái khi nhìn từ thang, D 1209 đối diện. Mỗi phòng 27 m²: giường queen đầu giường phía cửa sổ, bàn làm việc bên phải cửa vào, ghế bành và rèm kem, ánh biển xanh qua kính; phòng họp khách sạn 6 × 4 m bàn nhỏ, cùng palette. Máy giữ trục hành lang từ thang, không đổi số phòng; không có cảnh chung giường.

SFX  điều hòa, khóa thẻ, gió biển xa

BG06 · Căn hộ Do-yoon

90 m², phòng khách 6 × 5 m, sofa than 2,8 m hướng TV, bàn trà walnut, đèn sàn phía trái; bếp đảo xám 2,1 × 0,9 m phía sau sofa; cửa kính nhìn sông hư cấu, rèm xám. Cửa vào nam; máy phía hành lang. Ánh 3000K buổi tối, 5200K ban ngày. Chỉ dùng nếu cảnh gọi tên set; mùa 1 không tự thêm cảnh nhà riêng.

SFX  tủ lạnh, phố xa

BG07 · Studio Jae-in

32 m², giường 1,2 × 2 m bên trái, bàn thiết kế 120 × 65 cm cạnh kính phía bắc, kệ sketch và cây xanh phải, rèm kem, sofa be nhỏ. Cửa nam, máy từ cửa. Đèn bàn 3200K; ánh sáng ngày mềm. Không tự đổi decor.

SFX  phố xa, phím, giấy

BG08 · Sảnh và hành lang NOVA

Sảnh 10 × 6 m, sàn đá ghi, cửa kính nam, thang máy bắc; ghế băng gỗ bên tây. Hành lang nối BG01/BG02 có kính mờ, bảng phòng bên phải. Ánh 4300K; đêm ánh phố xanh. Máy từ phía cửa, J thường trái, D phải. Dùng góc hành lang/sảnh cùng set, không sinh phòng mới.

SFX  chuông thang, cửa kính, bước chân

BG09 · Lối dạo ven biển Busan

Lối lát đá rộng 3 m, lan can phía biển, ghế gỗ 1,6 m, đèn cột 3000K, biển và phố mờ; gió nhẹ. J trái, D phải, máy từ phía đất liền. Không định danh địa điểm thật.

SFX  sóng xa, gió, bước chân

BG10 · Studio chụp sản phẩm NOVA

6 × 5 m, phông giấy be, bàn mẫu 120 × 60 cm, đèn softbox hai bên, laptop trên bàn phụ phía cửa nam, mẫu hộp nước hoa hư cấu AER. Máy từ nam, ánh 5000K mềm.

SFX  chân đèn, giấy, máy ảnh xa

06 / Prop Bible

P01 · Đồng hồ J  Mặt 38 mm, nền kem, dây da nâu 18 mm; tay trái, tháo khi kịch bản chỉ định.

P02 · Đồng hồ D  Mặt đen 42 mm, vỏ thép, dây thép bạc 22 mm; tay trái. Không tráo với P01.

P03 · Laptop J  14 inch, nhôm bạc, sticker NOVA xanh đậm góc dưới phải, bàn phím đen. Mở hướng J; màn hình UI ghép hậu kỳ. Cất vào túi khi di chuyển.

P04 · Sổ chiến lược D  A5 da đen lì, giấy kem, bút thép cài gáy; viết tay chỉ hiện qua UI khóa; D sở hữu.

P05 · Cốc cà phê  Hai cốc sứ 300 ml: D đen mờ, J ngà, quai tròn. Tại quán dùng cốc quán P15; cà phê J không đường. Không tự đổi màu/đầy rỗng.

P06 · Áo khoác D  Măng tô than dài 105 cm, len dày, ve notch, vai 54 cm, 3 nút; D sở hữu. Chỉ J mặc khi chọn mượn, trả tại chỗ hoặc ghi trạng thái. Không cùng tồn tại hai bản.

P07 · Thẻ NOVA  Thẻ PVC trắng 54 × 86 mm, logo chữ NOVA xanh hư cấu, dây đen; mỗi người tên riêng. Tháo ngoài giờ; khi họp vẫn đeo.

P08 · Portfolio J  Bìa cứng kem A4, 12 trang mockup AER và dự án cá nhân; túi vải đen đựng hồ sơ. J giữ bản gốc.

P09 · Điện thoại  J bạc 6,2 inch ốp trong, D đen 6,5 inch ốp đen, N xanh xám, M đen, H graphite, T bạc xám, R navy, O xám. Mọi chữ chính xác do hậu kỳ, không sinh logo/app thật. Mỗi máy chỉ của một người.

P10 · Hóa đơn mưa  Giấy nhiệt 58 × 90 mm hơi ngả kem, nét bút đen hình ô nhỏ mặt sau, gấp đôi một nếp. D cất trong ngăn P04 từ lần gặp ba tháng trước; EP10 lấy ra, EP11 đặt lên bàn, không cho J thấy sớm. Không đổi họa tiết.

P11 · Thẻ phòng  Hai thẻ nhựa be 54 × 86 mm, in số 1208 J / 1209 D bằng overlay; mỗi người giữ thẻ của mình. Không mở phòng người kia khi chưa được mời.

P12 · Hồ sơ AER  Bìa xanh navy 230 × 310 mm, bản brief, lịch sử phiên bản nội bộ, biên bản phê duyệt. Bản số có timestamp, bản giấy đánh dấu bằng bút. Không biến tin đồn thành bằng chứng.

P13 · Phong bì nghỉ việc  Phong bì trắng C5, tờ A4 đề “ĐƠN XIN NGHỈ VIỆC”; EP09 gõ draft, EP10 J mang bản in. Chỉ gửi HR/R nếu chọn A; B/C giữ bản không nộp.

P14 · Thỏa thuận tìm hiểu  A4 giấy ngà, sáu điều khoản in đen, ô ghi chú; không phải hợp đồng pháp lý hoặc lao động. D soạn, EP11 cho J tự quyết; không gán chữ ký nếu từ chối.

P15 · Đồ quán cà phê  Hai cốc sứ nâu kem 250 ml, đĩa mì sứ trắng, hai nĩa thép, khăn giấy; menu giấy nhỏ, bàn gỗ. Chỉ xuất hiện món được gọi. P10 cũ khác hóa đơn mới.

P16 · Túi và vali J/D  J tote đen 35 × 39 cm, D túi laptop da đen; Busan mỗi người vali xám/đen cabin 55 cm, kéo riêng. Không tự chuyển quyền giữ.

P17 · Mẫu AER  Hộp nước hoa giấy nhám 9 × 5 × 12 cm, thân kem, đường nét xanh đậm; mockup bản thử B01, không logo thật. Mỗi phiên bản phải đúng chữ “AER” do hậu kỳ.

P18 · Đồ ăn tăng ca  Hai hộp cơm giấy 18 × 12 cm, nắp kín trước khi mở; túi giấy be. D mua; J có thể nhận/không, đồ ăn không tự biến mất.

P19 · Cặp hồ sơ review  Tập A4 kẹp đen, biên bản R lập, chữ hậu kỳ; bản sao tài liệu công việc, không chứa thông tin đời tư.

P20 · Bút J/R  J bút đen thân mảnh, R bút bạc; giữ đúng người, khi đặt xuống ghi vị trí.

P21 · Sạc và bìa tài liệu chuyến đi  Sạc USB-C trắng, dây cuộn 1 m, của J; bìa giấy kraft A4 chứa bản sao lịch khảo sát, D trả ở cửa 1208. Sau khi nhận đặt trên bàn phòng J. Không xuất hiện trên biển.

P22 · Cốc giấy khách hàng  Cốc giấy kem 250 ml, nắp đen, sleeve nâu, H mang tới EP04; D không uống, đưa vào khay thu hồi khi rời họp.

P23 · Remote phòng họp  Remote trình chiếu đen 12 cm, M giữ khi trình EP09, đặt xuống bàn khi ngồi; không cầm nếu chỉ dùng máy tính.

P24 · Thẻ tích điểm quán Seongsu  Bìa giấy kem 85 × 54 mm, 6 dấu tròn xanh than mang 6 ngày thứ Sáu khác nhau trong ba tháng trước EP01; D giữ trong ví, chỉ lộ ở END02. Không lộ P24 ở tập trước; P10 hóa đơn vẫn chỉ mở ở EP11 tuyến D.

07 / Wardrobe & hình ảnh

W1  Ngày đầu, EP01–02. J sơ mi trắng ngà, quần âu đen, thắt lưng nâu, sneaker trắng, P01, P07, P16. D sơ mi xanh than, quần xám đậm, giày đen, P02, P07. N blazer kem; M sơ mi xám. Không thay áo trong cùng ngày.

W2  Ngày kế, EP03. J sơ mi xanh nhạt, quần đen, sneaker trắng; D sơ mi navy, quần than. N/M như hồ sơ. Tháo P07 khi rời công ty đến quán.

W3  Ngày kế, EP04. J sơ mi ngà, cardigan sage mỏng, quần đen; D sơ mi xanh đậm, blazer than, quần xám. H suit than khăn túi burgundy. P07 trong công ty.

W4  Tuần sau, EP05 công tác. J sơ mi trắng ngà, quần đen, sneaker; D sơ mi đen xắn tay, quần than, P06 khoác khi ra ngoài. H suit than. P11 riêng; P07 cất khi ở khách sạn. Không thay đồ giữa các đoạn buổi tối.

W5  Sau công tác, EP06–07 mở cùng ngày. J sơ mi kem, quần than; D sơ mi navy, quần xám. Tối tháo P07 khi vào quán. EP07 sáng sau cắt thời gian: J sơ mi xanh nhạt, D sơ mi đen, N/M như hồ sơ; P07 đeo lại.

W6  EP08 ngày sau thông báo. J sơ mi trắng ngà, quần đen; D sơ mi navy; T blazer be, áo đen; M xám. P07 trong công ty.

W7  EP09–10 cùng ngày, hai ngày sau EP08. J sơ mi trắng, cardigan than mỏng, quần đen; D sơ mi navy xắn tay, quần xám; R blazer navy; T be. Không đổi P01/P02/P07.

W8  EP11 tối thứ Sáu, vài ngày sau EP10. J cardigan kem, áo thun trắng, quần than, sneaker; D áo len mỏng xanh than, quần đen, P02. Không P07. P10 trong P04, P14 trong túi D.

W9  EP12 tuần kế, J sơ mi ngà, cardigan sage, quần than; D sơ mi xanh than, quần xám, P02. T/R trang phục chuẩn. J còn làm hoặc đang bàn giao nên vẫn P07 tại NOVA; đến quán bỏ thẻ vào túi, không tự đổi áo. Không tự tạo trạng thái đã nghỉ hoàn tất.

Style EN  RAW 35mm live-action luxury K-BL, ARRI Alexa Mini LF, Cooke spherical 35/50/85mm, 24 fps, vertical 9:16, realistic adult human skin micro-pores, natural subsurface scattering, restrained shallow depth of field, real hair and fabric, original fictional Korean actors, cinematic contrast, no beauty-filter plastic skin.

Camera  Trục 180°, 35/50/85mm; giữ vị trí, tay, tỷ lệ, ánh sáng, chất liệu. Không tự phóng đại thân hình. Chỉ người nói chuyển động môi; VO không lip-sync. UI hậu kỳ không tạo chữ bằng Gen.

08 / Kiểm thử và nhập Gen

Kiểm thử  15.007 tuyến mẫu; 180/180 HK. 267/267 liên kết nội tập. đủ 7 kết thúc. Không phải toàn bộ tổ hợp. Không kiểm chứng công cụ Gen. video hoặc TTS.

Nhập  Dùng toàn bộ V2; không trộn V1. MASTER → tập riêng → 00_Gen_Lock_V2.txt → shot/VO → phát theo JSON. Nếu công cụ tách HK khi đổi location, ghép lại theo HK ID; không sinh HK vượt ngân sách. Từng biến thể có ID riêng.

**[LỰA CHỌN 1: Đứng dưới cái bóng của ai?]**

- **1A · Theo đuổi dự án và portfolio độc lập** → S08
- **1B · Đồng hành nghề nghiệp độc lập, giữ lịch gặp ngoài giờ** → S09
- **1C · Tập trung xây con đường mới, chưa nhận thêm cam kết** → S10

**[LỰA CHỌN 2: Lời cuối gọi tên — sao?]**

**Từ S11 · Tuyến D · Lần cuối cùng gọi tên:**
- **2A · Nói em muốn chính thức yêu Do-yoon** → S15, S14, S16 (theo điều kiện — xem từng HK)
- **2B · Đề nghị tiến chậm, chưa là người yêu** → S16
- **2C · Khép lại chuyện tình cảm** → S19

**Từ S12 · Tuyến T · Gặp nhau không vì chức danh:**
- **2A · Chủ động hỏi Tae-oh có muốn hẹn hò không** → S17, S18 (theo điều kiện — xem từng HK)
- **2B · Tiếp tục tìm hiểu chậm, không hẹn hò khi còn quyền quản lý** → S18
- **2C · Khép lại khả năng tình cảm** → S19

**Từ S13 · Tuyến I · Một mình cũng là lựa chọn:**
- **2A · Dành thời gian cho mục tiêu nghề nghiệp đã chọn** → S20
- **2B · Giữ tình bạn, không bắt đầu tình yêu** → S19


### S01 · E12-HK01 — Kết quả review — xác minh

**Sơ đồ chạy:** E12-HK03 nếu E10D1 ∈ {A} / E12-HK04 nếu E10D1 ∈ {B} & E08D1 ∈ {A} / E12-HK05 nếu E10D1 ∈ {B} & E08D1 ∈ {B,C} / E12-HK06 nếu E10D1 ∈ {C} | CREDIT ∈ {Y}

**Điều kiện:** CREDIT ∈ {Y} · 3 shot / 16s
**Tài nguyên:** P08, P09, P16, P19

**Shot 1 — 3s · MS 50mm, cố định · BG07**
J

START  BG07 đêm W8: J ngồi bàn, P09 khóa màn hình đặt phải, P03 đóng trái, P08 trong tote P16 cạnh ghế; đèn bàn 3200K; một mình, không P07. Lịch sử tuyến lưu theo E11D1/D2.
ACTION  J tắt đèn bàn, đứng lên; cất điện thoại vào túi, nhấc tote.
PROP  P09, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG04 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  phố xa, phím, giấy · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG07 W8 đêm: J đứng cạnh bàn, tote vai trái, P09 trong túi, P03 đóng.
**NEXT SHOT  E12-HK01-S02**

**Shot 2 — 3s · MS 35mm · BG02**
J, R, T

START  BG07 W8 đêm: J đứng cạnh bàn, tote vai trái, P09 trong túi, P03 đóng.
CUT IN  Một tuần sau, J tới NOVA để nhận kết quả chính thức; W9, giữ nguyên tình trạng nghề nghiệp.  VISUAL START: BG02 tuần sau W9: J đứng cạnh ghế trái với P08, R/T ngồi đối diện, P19 trước R, D không có mặt.
ACTION  J đặt P08 lên bàn và ngồi; R mở hồ sơ.
PROP  P08, P19
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02 tuần sau W9: J ngồi trái với P08 đóng, R đối diện giữ P19, T ngồi cạnh R; D không dự. P07 nhân viên nếu còn làm; nếu đã nộp đơn vẫn đang bàn giao và dùng P07 cho tới khi trả thẻ; không có tình trạng đã nghỉ hoàn tất.
**NEXT SHOT  E12-HK01-S03**

**Shot 3 — 10s · MCU 85mm · BG02**
R, J, T

START  BG02 tuần sau W9: J ngồi trái với P08 đóng, R đối diện giữ P19, T ngồi cạnh R; D không dự. P07 nhân viên nếu còn làm; nếu đã nộp đơn vẫn đang bàn giao và dùng P07 cho tới khi trả thẻ; không có tình trạng đã nghỉ hoàn tất.
ACTION  R mở P19, chỉ đúng dòng kết quả, J đọc; T quan sát.
PROP  P08, P19
DIALOGUE 0.40–8.30s · R → J, T : “Lịch sử file đã được đối chiếu. Phần thiết kế của cậu được ghi lại đúng tên. Đây là kết quả chuyên môn, không phải ưu ái.” (rõ, trung lập; chỉ người nói lip-sync)
UI TEXT 0.50–9.80s ·  → Không đọc thành tiếng : “AER / ghi nhận thiết kế: Yoon Jae-in · đã xác minh” (chỉ hiển thị, giữ hình đọc nếu cần; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, P08 trên bàn, R/T đối diện, P19 mở đúng kết quả review; trạng thái CREDIT lưu theo điều kiện. Không đổi việc.
**NEXT  E12-HK03 nếu E10D1 ∈ {A} / E12-HK04 nếu E10D1 ∈ {B} & E08D1 ∈ {A} / E12-HK05 nếu E10D1 ∈ {B} & E08D1 ∈ {B,C} / E12-HK06 nếu E10D1 ∈ {C}**

### S02 · E12-HK02 — Kết quả review — chờ

**Sơ đồ chạy:** E12-HK03 nếu E10D1 ∈ {A} / E12-HK04 nếu E10D1 ∈ {B} & E08D1 ∈ {A} / E12-HK05 nếu E10D1 ∈ {B} & E08D1 ∈ {B,C} / E12-HK06 nếu E10D1 ∈ {C} | CREDIT ∈ {N}

**Điều kiện:** CREDIT ∈ {N} · 3 shot / 16s
**Tài nguyên:** P08, P09, P16, P19

**Shot 1 — 3s · MS 50mm, cố định · BG07**
J

START  BG07 đêm W8: J ngồi bàn, P09 khóa màn hình đặt phải, P03 đóng trái, P08 trong tote P16 cạnh ghế; đèn bàn 3200K; một mình, không P07. Lịch sử tuyến lưu theo E11D1/D2.
ACTION  J tắt đèn bàn, đứng lên; cất điện thoại vào túi, nhấc tote.
PROP  P09, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG04 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  phố xa, phím, giấy · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG07 W8 đêm: J đứng cạnh bàn, tote vai trái, P09 trong túi, P03 đóng.
**NEXT SHOT  E12-HK02-S02**

**Shot 2 — 3s · MS 35mm · BG02**
J, R, T

START  BG07 W8 đêm: J đứng cạnh bàn, tote vai trái, P09 trong túi, P03 đóng.
CUT IN  Một tuần sau, J tới NOVA để nhận kết quả chính thức; W9, giữ nguyên tình trạng nghề nghiệp.  VISUAL START: BG02 tuần sau W9: J đứng cạnh ghế trái với P08, R/T ngồi đối diện, P19 trước R, D không có mặt.
ACTION  J đặt P08 lên bàn và ngồi; R mở hồ sơ.
PROP  P08, P19
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02 tuần sau W9: J ngồi trái với P08 đóng, R đối diện giữ P19, T ngồi cạnh R; D không dự. P07 nhân viên nếu còn làm; nếu đã nộp đơn vẫn đang bàn giao và dùng P07 cho tới khi trả thẻ; không có tình trạng đã nghỉ hoàn tất.
**NEXT SHOT  E12-HK02-S03**

**Shot 3 — 10s · MCU 85mm · BG02**
R, J, T

START  BG02 tuần sau W9: J ngồi trái với P08 đóng, R đối diện giữ P19, T ngồi cạnh R; D không dự. P07 nhân viên nếu còn làm; nếu đã nộp đơn vẫn đang bàn giao và dùng P07 cho tới khi trả thẻ; không có tình trạng đã nghỉ hoàn tất.
ACTION  R mở P19, chỉ đúng dòng kết quả, J đọc; T quan sát.
PROP  P08, P19
DIALOGUE 0.40–7.80s · R → J, T : “Hồ sơ đã được giữ, nhưng còn mục chưa xác minh. Tôi chưa kết luận công lao; cậu sẽ nhận cập nhật bằng văn bản.” (rõ, trung lập; chỉ người nói lip-sync)
UI TEXT 0.50–9.80s ·  → Không đọc thành tiếng : “AER / ghi nhận: chờ đối chiếu · chưa kết luận” (chỉ hiển thị, giữ hình đọc nếu cần; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, P08 trên bàn, R/T đối diện, P19 mở đúng kết quả review; trạng thái CREDIT lưu theo điều kiện. Không đổi việc.
**NEXT  E12-HK03 nếu E10D1 ∈ {A} / E12-HK04 nếu E10D1 ∈ {B} & E08D1 ∈ {A} / E12-HK05 nếu E10D1 ∈ {B} & E08D1 ∈ {B,C} / E12-HK06 nếu E10D1 ∈ {C}**

### S03 · E12-HK03 — Con đường nghề nghiệp — Ca

**Sơ đồ chạy:** E12-HK07 | E10D1 ∈ {A}

**Điều kiện:** E10D1 ∈ {A} · 1 shot / 9s
**Tài nguyên:** P08, P19

**Shot 1 — 9s · MCU 85mm · BG02**
R, T, J

START  BG02: J ngồi trái, P08 trên bàn, R/T đối diện, P19 mở đúng kết quả review; trạng thái CREDIT lưu theo điều kiện. Không đổi việc.
ACTION  R chỉ biên nhận đơn và lịch bàn giao trong P19, không hủy đơn. J nghe, không ký cam kết mới.
PROP  P08, P19
DIALOGUE 0.40–6.90s · R → J, T : “Đơn đã nhận. Tuần này cậu bàn giao, chưa cần nhận thêm dự án. Sau đó cậu tự chọn nơi tiếp theo.” (rõ, không hứa quá mức; chỉ người nói lip-sync)
UI TEXT 0.50–8.80s ·  → Không đọc thành tiếng : “Nghề nghiệp: đang bàn giao sau nộp đơn” (chỉ hiển thị, giữ hình đọc nếu cần; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
**NEXT  E12-HK07**

### S04 · E12-HK04 — Con đường nghề nghiệp — Cb

**Sơ đồ chạy:** E12-HK07 | E10D1 ∈ {B} & E08D1 ∈ {A}

**Điều kiện:** E10D1 ∈ {B} & E08D1 ∈ {A} · 1 shot / 12s
**Tài nguyên:** P08, P19

**Shot 1 — 12s · MCU 85mm · BG02**
R, J, T

START  BG02: J ngồi trái, P08 trên bàn, R/T đối diện, P19 mở đúng kết quả review; trạng thái CREDIT lưu theo điều kiện. Không đổi việc.
ACTION  R mở quyết định chuyển thử sang nhóm độc lập đã giữ suất ở EP08; T ký xác nhận rút khỏi mọi quyết định đánh giá, giao việc, lương thưởng của J. J đọc, gật xác nhận; không có yêu cầu tình cảm.
PROP  P08, P19
DIALOGUE 0.40–10.76s · R → J, T : “Suất thử đã xác nhận. Nhóm độc lập báo cáo cho đầu mối khác; Tae-oh không còn quyền phân công, đánh giá hay quyết định quyền lợi của cậu.” (rõ ràng, chuyên nghiệp; chỉ người nói lip-sync)
UI TEXT 0.50–8.80s ·  → Không đọc thành tiếng : “Nghề nghiệp: chuyển thử đã xác nhận / sau bàn giao” (chỉ hiển thị, giữ hình đọc nếu cần; không lip-sync)
UI TEXT 0.50–11.85s · overlay → người chơi : “Tách quyền quản lý: xác nhận” (không đọc; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa; bút chạm giấy · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
**NEXT  E12-HK07**

### S05 · E12-HK05 — Con đường nghề nghiệp — Cc

**Sơ đồ chạy:** E12-HK07 | E10D1 ∈ {B} & E08D1 ∈ {B,C}

**Điều kiện:** E10D1 ∈ {B} & E08D1 ∈ {B,C} · 1 shot / 9s
**Tài nguyên:** P08, P19

**Shot 1 — 9s · MCU 85mm · BG02**
R, T, J

START  BG02: J ngồi trái, P08 trên bàn, R/T đối diện, P19 mở đúng kết quả review; trạng thái CREDIT lưu theo điều kiện. Không đổi việc.
ACTION  T chỉ lịch nhóm mới đã kín, R ghi đề nghị chưa xác nhận. J nghe, không ký cam kết mới.
PROP  P08, P19
DIALOGUE 0.40–6.30s · T → J, R : “Hiện chưa có suất thử được giữ cho cậu. Tôi ghi đề nghị chuyển; phải đợi đợt phân bổ sau.” (rõ, không hứa quá mức; chỉ người nói lip-sync)
UI TEXT 0.50–8.80s ·  → Không đọc thành tiếng : “Nghề nghiệp: đề nghị chuyển / chờ suất” (chỉ hiển thị, giữ hình đọc nếu cần; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
**NEXT  E12-HK07**

### S06 · E12-HK06 — Con đường nghề nghiệp — Cd

**Sơ đồ chạy:** E12-HK07 | E10D1 ∈ {C}

**Điều kiện:** E10D1 ∈ {C} · 1 shot / 9s
**Tài nguyên:** P08, P19

**Shot 1 — 9s · MCU 85mm · BG02**
R, T, J

START  BG02: J ngồi trái, P08 trên bàn, R/T đối diện, P19 mở đúng kết quả review; trạng thái CREDIT lưu theo điều kiện. Không đổi việc.
ACTION  R mở trang phân công hiện tại, T gật, không tự đề bạt. J nghe, không ký cam kết mới.
PROP  P08, P19
DIALOGUE 0.40–7.50s · R → J, T : “Cậu chọn ở lại. Tôi sẽ tiếp tục làm rõ phần việc và ghi nhận theo hồ sơ, không để lời đồn quyết định.” (rõ, không hứa quá mức; chỉ người nói lip-sync)
UI TEXT 0.50–8.80s ·  → Không đọc thành tiếng : “Nghề nghiệp: tiếp tục tại NOVA / theo quy trình review” (chỉ hiển thị, giữ hình đọc nếu cần; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
**NEXT  E12-HK07**

### S07 · E12-HK07 — Không cần sống trong cái bóng

**Sơ đồ chạy:** MENU E12D1: A → E12-HK08; B → E12-HK09; C → E12-HK10 | Mọi tuyến

**Điều kiện:** Mọi tuyến · 2 shot / 12s
**Tài nguyên:** P08, P19

**Shot 1 — 6s · MCU 85mm · BG02**
T

START  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
ACTION  T đẩy P08 về phía J, không chạm người.
PROP  P08, P19
DIALOGUE 0.40–3.30s · T → J, R : “Cậu muốn ưu tiên điều gì trong thời gian tới?” (ấm; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  P08 trước J, R giữ bút.
**NEXT SHOT  E12-HK07-S02**

**Shot 2 — 6s · CU 85mm · BG02**
J

START  P08 trước J, R giữ bút.
ACTION  J đặt tay trên portfolio, nhìn tên mình trên bìa.
PROP  P08, P19
VO 0.40–4.50s · J → Khán giả : “Lần này mình tự chọn. Không phải để chứng minh với bất kỳ ai.” (nội tâm, tự nhiên, môi khép; không lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
**MENU E12D1  Giữ frame cuối, chờ chọn; không mặc định phương án.**
- A · Theo đuổi dự án và portfolio độc lập
Cái giá / ngay: Ưu tiên xây năng lực riêng, có thể ít thời gian gặp D.
Về sau: Nếu đồng ý yêu, END Career & Love; không tự có việc mới.
Lưu E12D1=A; delta={'W': 4, 'B': 2}; chạy derive. NEXT: E12-HK08
- B · Đồng hành nghề nghiệp độc lập, giữ lịch gặp ngoài giờ
Cái giá / ngay: Giữ kế hoạch công việc hợp trạng thái, dành thời gian cho đời sống riêng.
Về sau: Nếu đồng ý yêu, END Sweet; không tự quay lại NOVA nếu đang nghỉ.
Lưu E12D1=B; delta={'C': 2, 'T': 2, 'W': 1}; chạy derive. NEXT: E12-HK09
- C · Tập trung xây con đường mới, chưa nhận thêm cam kết
Cái giá / ngay: Có khoảng trống để cân nhắc, tạm giảm nhịp công việc/tình cảm.
Về sau: Nếu đồng ý yêu, END Career & Love; giữ không gian riêng.
Lưu E12D1=C; delta={'B': 3, 'W': 1}; chạy derive. NEXT: E12-HK10

### S08 · E12-HK08 — Tên mình trên hồ sơ

**Sơ đồ chạy:** E12-HK11 nếu E11D1 ∈ {A} / E12-HK12 nếu E11D1 ∈ {B} / E12-HK13 nếu E11D1 ∈ {C} | Mọi tuyến

**Điều kiện:** Mọi tuyến · 3 shot / 15s
**Tài nguyên:** P08, P09, P19

**Shot 1 — 6s · CU 85mm · BG02**
J

START  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
ACTION  J đặt tay lên P08, mở một trang cá nhân.
PROP  P08, P19
DIALOGUE 0.40–4.20s · J → T, R : “Em muốn dành thời gian cho portfolio và dự án của riêng mình.” (chắc; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  J nhìn portfolio, T nghe.
**NEXT SHOT  E12-HK08-S02**

**Shot 2 — 5s · MCU 85mm · BG02**
T

START  J nhìn portfolio, T nghe.
ACTION  T gật, R ghi mục tiêu; J đóng P08.
PROP  P08, P19
DIALOGUE 0.40–3.90s · T → J, R : “Tốt. Kế hoạch của cậu không phụ thuộc vào bất kỳ ai.” (ấm; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
**NEXT SHOT  E12-HK08-S03**

**Shot 3 — 4s · MS 50mm, cố định · BG02**
J, R

START  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
ACTION  J mở lịch riêng trên P09, đánh dấu hai buổi tự học rồi khóa màn hình; R chỉ ghi kế hoạch, không xác nhận việc mới.
PROP  P09, P19, P08
UI TEXT 0.40–3.85s · overlay → người chơi : “Kế hoạch: 2 buổi/tuần cho portfolio cá nhân” (không đọc; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG02, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
**NEXT  E12-HK11 nếu E11D1 ∈ {A} / E12-HK12 nếu E11D1 ∈ {B} / E12-HK13 nếu E11D1 ∈ {C}**

### S09 · E12-HK09 — Công việc riêng, thời gian chung

**Sơ đồ chạy:** E12-HK11 nếu E11D1 ∈ {A} / E12-HK12 nếu E11D1 ∈ {B} / E12-HK13 nếu E11D1 ∈ {C} | Mọi tuyến

**Điều kiện:** Mọi tuyến · 3 shot / 16s
**Tài nguyên:** P08, P09, P19

**Shot 1 — 7s · CU 85mm · BG02**
J

START  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
ACTION  J chỉ lịch cá nhân trên bìa rồi khép P08.
PROP  P08, P19
DIALOGUE 0.40–5.40s · J → T, R : “Em muốn làm đúng phần việc của mình và giữ thời gian ngoài giờ cho bản thân.” (rõ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  J tay trên bìa đóng.
**NEXT SHOT  E12-HK09-S02**

**Shot 2 — 5s · MCU 85mm · BG02**
R

START  J tay trên bìa đóng.
ACTION  R ghi kế hoạch, T gật.
PROP  P08, P19
DIALOGUE 0.40–3.90s · R → J, T : “Được. Chúng ta giữ đúng lịch và trạng thái đã thống nhất.” (trung lập; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
**NEXT SHOT  E12-HK09-S03**

**Shot 3 — 4s · MS 50mm, cố định · BG02**
J, R

START  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
ACTION  J kiểm tra lịch công việc trên P09, tắt nhắc ngoài giờ không bắt buộc; R ghi lại.
PROP  P09, P19, P08
UI TEXT 0.40–3.85s · overlay → người chơi : “Kế hoạch: giữ lịch làm rõ ràng, không nhận việc ngoài giờ mặc định” (không đọc; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG02, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
**NEXT  E12-HK11 nếu E11D1 ∈ {A} / E12-HK12 nếu E11D1 ∈ {B} / E12-HK13 nếu E11D1 ∈ {C}**

### S10 · E12-HK10 — Không thêm lời hứa

**Sơ đồ chạy:** E12-HK11 nếu E11D1 ∈ {A} / E12-HK12 nếu E11D1 ∈ {B} / E12-HK13 nếu E11D1 ∈ {C} | Mọi tuyến

**Điều kiện:** Mọi tuyến · 3 shot / 15s
**Tài nguyên:** P08, P09, P19

**Shot 1 — 6s · CU 85mm · BG02**
J

START  BG02: J ngồi trái, T/R đối diện, P19 ghi trạng thái nghề nghiệp theo E10D1/E08D1, P08 trước J; không có D.
ACTION  J nhìn lịch rồi khép P08.
PROP  P08, P19
DIALOGUE 0.40–4.50s · J → T, R : “Em cần thời gian sắp xếp lại. Em chưa nhận thêm cam kết mới.” (bình tĩnh; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  J giữ P08 đóng.
**NEXT SHOT  E12-HK10-S02**

**Shot 2 — 5s · MCU 85mm · BG02**
T

START  J giữ P08 đóng.
ACTION  T gật, R ghi đúng kế hoạch.
PROP  P08, P19
DIALOGUE 0.40–3.00s · T → J, R : “Được. Cậu có quyền quyết định nhịp của mình.” (ấm; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  Theo ACTION và TONE; người nghe giữ môi khép tự nhiên, phản ứng mắt/cằm nhỏ. Không cười nhạo hoặc tự khóc nếu không ghi. Theo BG02 và thời điểm/wardrobe ở VISUAL START; khóa hướng nguồn sáng, bóng đổ, không đổi nhiệt độ trong shot.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M3 — piano ấm, dây mỏng; không lấn thoại
END  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
**NEXT SHOT  E12-HK10-S03**

**Shot 3 — 4s · MS 50mm, cố định · BG02**
J, R

START  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
ACTION  J mở lịch trên P09, đặt lịch tự xem lại sau một tuần; R ghi nhận, không hứa kết quả.
PROP  P09, P19, P08
UI TEXT 0.40–3.85s · overlay → người chơi : “Kế hoạch: chưa nhận dự án mới, hẹn rà lại sau một tuần” (không đọc; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG02, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
**NEXT  E12-HK11 nếu E11D1 ∈ {A} / E12-HK12 nếu E11D1 ∈ {B} / E12-HK13 nếu E11D1 ∈ {C}**

### S11 · E12-HK11 — Tuyến D · Lần cuối cùng gọi tên

**Sơ đồ chạy:** MENU E12D2: A → E12-HK15 nếu D_SECRET ∈ {Y} / E12-HK14 nếu D_READY ∈ {Y} & D_SECRET ∈ {N} / E12-HK16 nếu D_READY ∈ {N}; B → E12-HK16; C → E12-HK19 | E11D1 ∈ {A}

**Điều kiện:** E11D1 ∈ {A} · 4 shot / 21s
**Tài nguyên:** P08, P09, P15, P16, P19

**Shot 1 — 4s · MS 50mm, cố định · BG02**
J, R, T

START  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
ACTION  J nhấc portfolio, chào R/T rồi rời phòng. Không cam kết mới.
PROP  P08, P16, P19
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG02, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG02: J đứng cạnh ghế trái với tote P16 chứa P08, R/T còn ngồi.
**NEXT SHOT  E12-HK11-S02**

**Shot 2 — 4s · MS 50mm, cố định · BG04**
J, D

START  BG02: J đứng cạnh ghế trái với tote P16 chứa P08, R/T còn ngồi.
CUT IN  Tối cùng ngày, J chủ động đến quán. Cuộc hẹn do J đề nghị; không ép gặp hoặc mặc định hẹn hò.  VISUAL START: BG04 tối W9: J ghế trái, D ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  J tự ngồi ghế trái, đặt cốc xuống. Người đối diện ngồi ghế phải, không tiến sát.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J ghế trái, D ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
**NEXT SHOT  E12-HK11-S03**

**Shot 3 — 8s · MCU 85mm, cố định · BG04**
D, J

START  BG04 tối W9: J ghế trái, D ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  Người đối diện nhìn J, bàn tay giữ bên cốc riêng.
PROP  P15
DIALOGUE 0.35–6.42s · D → J : “Anh không muốn em trả lời vì nợ anh. Nếu có điều muốn nói, anh sẽ nghe.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J ghế trái, D ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
**NEXT SHOT  E12-HK11-S04**

**Shot 4 — 5s · MS 50mm, cố định · BG04**
J

START  BG04 tối W9: J ghế trái, D ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  J đứng lên, đeo tote vai trái, bước tới cửa kính; dừng lại, quay đầu. Người cùng bàn vẫn ngồi, không đi theo.
PROP  P16, P09
VO 0.35–3.21s · J → nội tâm : “Lần này không có ai chọn thay mình.” (tự nhiên, rõ chữ; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
**MENU E12D2  Giữ frame cuối, chờ chọn; không mặc định phương án.**
- A · Nói em muốn chính thức yêu Do-yoon
Cái giá / ngay: J chủ động nói rõ; D có quyền chưa sẵn sàng.
Về sau: Nếu đủ nền tảng: HE hoặc HE ẩn. Nếu chưa: hai người tiếp tục tìm hiểu.
Lưu E12D2=A; delta={}; chạy derive. NEXT: E12-HK15 nếu D_SECRET ∈ {Y} / E12-HK14 nếu D_READY ∈ {Y} & D_SECRET ∈ {N} / E12-HK16 nếu D_READY ∈ {N}
- B · Đề nghị tiến chậm, chưa là người yêu
Cái giá / ngay: Không xác nhận quan hệ.
Về sau: END D_SLOW.
Lưu E12D2=B; delta={}; chạy derive. NEXT: E12-HK16
- C · Khép lại chuyện tình cảm
Cái giá / ngay: Rời đi, giữ ranh giới.
Về sau: END FRIENDSHIP.
Lưu E12D2=C; delta={}; chạy derive. NEXT: E12-HK19

### S12 · E12-HK12 — Tuyến T · Gặp nhau không vì chức danh

**Sơ đồ chạy:** MENU E12D2: A → E12-HK17 nếu T_READY ∈ {Y} / E12-HK18 nếu T_READY ∈ {N}; B → E12-HK18; C → E12-HK19 | E11D1 ∈ {B}

**Điều kiện:** E11D1 ∈ {B} · 4 shot / 21s
**Tài nguyên:** P08, P09, P15, P16, P19

**Shot 1 — 4s · MS 50mm, cố định · BG02**
J, R, T

START  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
ACTION  J nhấc portfolio, chào R/T rồi rời phòng. Không cam kết mới.
PROP  P08, P16, P19
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG02, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG02: J đứng cạnh ghế trái với tote P16 chứa P08, R/T còn ngồi.
**NEXT SHOT  E12-HK12-S02**

**Shot 2 — 4s · MS 50mm, cố định · BG04**
J, T

START  BG02: J đứng cạnh ghế trái với tote P16 chứa P08, R/T còn ngồi.
CUT IN  Tối cùng ngày, J chủ động đến quán. Cuộc hẹn do J đề nghị; không ép gặp hoặc mặc định hẹn hò.  VISUAL START: BG04 tối W9: J ghế trái, T ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  J tự ngồi ghế trái, đặt cốc xuống. Người đối diện ngồi ghế phải, không tiến sát.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J ghế trái, T ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
**NEXT SHOT  E12-HK12-S03**

**Shot 3 — 8s · MCU 85mm, cố định · BG04**
T, J

START  BG04 tối W9: J ghế trái, T ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  Người đối diện nhìn J, bàn tay giữ bên cốc riêng.
PROP  P15
DIALOGUE 0.35–6.42s · T → J : “Tôi tôn trọng quyết định của cậu. Chuyện công việc đã có người độc lập xử lý.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J ghế trái, T ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
**NEXT SHOT  E12-HK12-S04**

**Shot 4 — 5s · MS 50mm, cố định · BG04**
J

START  BG04 tối W9: J ghế trái, T ghế phải, P15 hai cốc, tay riêng; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  J đứng lên, đeo tote vai trái, bước tới cửa kính; dừng lại, quay đầu. Người cùng bàn vẫn ngồi, không đi theo.
PROP  P16, P09
VO 0.35–3.21s · J → nội tâm : “Lần này không có ai chọn thay mình.” (tự nhiên, rõ chữ; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
**MENU E12D2  Giữ frame cuối, chờ chọn; không mặc định phương án.**
- A · Chủ động hỏi Tae-oh có muốn hẹn hò không
Cái giá / ngay: T chỉ nhận lời nếu đã tách quyền quản lý và có nền tảng chung.
Về sau: Nếu chưa đủ điều kiện: chờ hoặc tiến chậm, không tự yêu.
Lưu E12D2=A; delta={}; chạy derive. NEXT: E12-HK17 nếu T_READY ∈ {Y} / E12-HK18 nếu T_READY ∈ {N}
- B · Tiếp tục tìm hiểu chậm, không hẹn hò khi còn quyền quản lý
Cái giá / ngay: Giữ ranh giới; không nhận lời yêu.
Về sau: END T_SLOW.
Lưu E12D2=B; delta={}; chạy derive. NEXT: E12-HK18
- C · Khép lại khả năng tình cảm
Cái giá / ngay: Không ảnh hưởng cơ hội nghề nghiệp.
Về sau: END FRIENDSHIP.
Lưu E12D2=C; delta={}; chạy derive. NEXT: E12-HK19

### S13 · E12-HK13 — Tuyến I · Một mình cũng là lựa chọn

**Sơ đồ chạy:** MENU E12D2: A → E12-HK20; B → E12-HK19 | E11D1 ∈ {C}

**Điều kiện:** E11D1 ∈ {C} · 3 shot / 13s
**Tài nguyên:** P08, P09, P15, P16, P19

**Shot 1 — 4s · MS 50mm, cố định · BG02**
J, R, T

START  BG02: J ngồi trái, P08 đã đóng, R ghi kế hoạch cá nhân, T nhìn; không cam kết việc mới ngoài trạng thái đã xác nhận.
ACTION  J nhấc portfolio, chào R/T rồi rời phòng. Không cam kết mới.
PROP  P08, P16, P19
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG02, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  giấy, bút, máy chiếu, điều hòa · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG02: J đứng cạnh ghế trái với tote P16 chứa P08, R/T còn ngồi.
**NEXT SHOT  E12-HK13-S02**

**Shot 2 — 4s · MS 50mm, cố định · BG04**
J

START  BG02: J đứng cạnh ghế trái với tote P16 chứa P08, R/T còn ngồi.
CUT IN  Tối cùng ngày, J chủ động đến quán. J đi một mình.  VISUAL START: BG04 tối W9: J ghế trái, ghế phải trống, một cốc P15; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  J tự ngồi ghế trái, đặt cốc xuống. Ghế đối diện trống.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J ghế trái, ghế phải trống, một cốc P15; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
**NEXT SHOT  E12-HK13-S03**

**Shot 3 — 5s · MS 50mm, cố định · BG04**
J

START  BG04 tối W9: J ghế trái, ghế phải trống, một cốc P15; P09 trong túi, tote cạnh ghế; P07 cất trong tote.
ACTION  J đứng lên, đeo tote vai trái, bước tới cửa kính; dừng lại, quay đầu. Ghế phải vẫn trống.
PROP  P16, P09
VO 0.35–3.21s · J → nội tâm : “Lần này không có ai chọn thay mình.” (tự nhiên, rõ chữ; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
**MENU E12D2  Giữ frame cuối, chờ chọn; không mặc định phương án.**
- A · Dành thời gian cho mục tiêu nghề nghiệp đã chọn
Cái giá / ngay: J đi một mình.
Về sau: END INDEPENDENT; kết quả credit/chuyển việc giữ nguyên.
Lưu E12D2=A; delta={}; chạy derive. NEXT: E12-HK20
- B · Giữ tình bạn, không bắt đầu tình yêu
Cái giá / ngay: J không theo đuổi ai.
Về sau: END FRIENDSHIP.
Lưu E12D2=B; delta={}; chạy derive. NEXT: E12-HK19

### S14 · E12-HK14 — END01 · Chính thức yêu Do-yoon

**Sơ đồ chạy:** END D_HE | Mọi tuyến

**Điều kiện:** Mọi tuyến · 5 shot / 26s
**Tài nguyên:** P15, P16

**Shot 1 — 4s · MS 50mm, cố định · BG04**
J, D

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J quay lại từ cửa kính, đứng cạnh ghế trái; D tự đứng cạnh ghế phải, không chắn lối.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK14-S02**

**Shot 2 — 7s · MCU 85mm, cố định · BG04**
J, D

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J đứng thẳng, mỉm cười nhưng vẫn giữ khoảng cách.
PROP  P15
DIALOGUE 0.35–5.35s · J → D : “Em muốn yêu anh. Bây giờ em gọi anh là người yêu được chưa?” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK14-S03**

**Shot 3 — 5s · MCU 85mm, cố định · BG04**
D, J

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  D mở lòng bàn tay, mắt dịu, chưa chạm.
PROP  P15
DIALOGUE 0.35–3.56s · D → J : “Anh yêu em. Anh đợi câu này lâu rồi.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK14-S04**

**Shot 4 — 5s · MS 50mm, cố định · BG04**
J, D

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  D mở hai tay chờ; J chủ động bước vào, D ôm nhẹ lưng trên, J tựa đầu vào ngực D.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J/D ôm tự nguyện, tote vẫn vai trái J, cốc trên bàn.
**NEXT SHOT  E12-HK14-S05**

**Shot 5 — 5s · MCU 85mm, cố định · BG04**
D, J

START  BG04: J/D ôm tự nguyện, tote vẫn vai trái J, cốc trên bàn.
ACTION  D cúi nhẹ, J cười, môi khép, fade trên frame cuối.
PROP  P15, P16
DIALOGUE 0.35–3.92s · D → J : “Tan làm rồi. Từ giờ gọi anh là người yêu.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: J/D đang ôm, ánh amber; quan hệ chính thức xác nhận.
KẾT THÚC  D_HE · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### S15 · E12-HK15 — END02 · Bí mật của những ngày mưa

**Sơ đồ chạy:** END D_SECRET | Mọi tuyến

**Điều kiện:** Mọi tuyến · 7 shot / 40s
**Tài nguyên:** P15, P16, P24

**Shot 1 — 4s · MS 50mm, cố định · BG04**
J, D

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J quay lại từ cửa kính, đứng cạnh ghế trái; D tự đứng cạnh ghế phải, không chắn lối.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK15-S02**

**Shot 2 — 7s · MCU 85mm, cố định · BG04**
J, D

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J đứng thẳng, mỉm cười nhưng vẫn giữ khoảng cách.
PROP  P15
DIALOGUE 0.35–5.35s · J → D : “Em muốn yêu anh. Bây giờ em gọi anh là người yêu được chưa?” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK15-S03**

**Shot 3 — 5s · MCU 85mm, cố định · BG04**
D, J

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  D mở lòng bàn tay, mắt dịu, chưa chạm.
PROP  P15
DIALOGUE 0.35–3.56s · D → J : “Anh yêu em. Anh đợi câu này lâu rồi.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK15-S04**

**Shot 4 — 9s · MCU 85mm, cố định · BG04**
D, J

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  D lấy thẻ tích điểm P24 từ ví, mở cho J xem những dấu ngày thứ Sáu. J nhìn, sững lại.
PROP  P24, P15
DIALOGUE 0.35–7.85s · D → J : “Anh đã quay lại quán này sáu lần. Không phải vì cà phê ngon. Anh cứ nghĩ sẽ gặp lại em.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: D cầm P24 trước ngực, J đứng gần ghế trái, hai cốc trên bàn.
**NEXT SHOT  E12-HK15-S05**

**Shot 5 — 5s · MCU 85mm, cố định · BG04**
J, D

START  BG04: D cầm P24 trước ngực, J đứng gần ghế trái, hai cốc trên bàn.
ACTION  J cười, chạm nhẹ mép thẻ bằng tay phải, D cất thẻ vào ví sau khi J buông.
PROP  P24, P15
DIALOGUE 0.35–3.92s · J → D : “Thế mà anh còn bảo em đỏ mặt vì deadline.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK15-S06**

**Shot 6 — 5s · MS 50mm, cố định · BG04**
J, D

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  D mở hai tay chờ; J chủ động bước vào, D ôm nhẹ lưng trên, J tựa đầu vào ngực D.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J/D ôm tự nguyện, tote vẫn vai trái J, cốc trên bàn.
**NEXT SHOT  E12-HK15-S07**

**Shot 7 — 5s · MCU 85mm, cố định · BG04**
D, J

START  BG04: J/D ôm tự nguyện, tote vẫn vai trái J, cốc trên bàn.
ACTION  D cúi nhẹ, J cười, môi khép, fade trên frame cuối.
PROP  P15, P16
DIALOGUE 0.35–3.92s · D → J : “Tan làm rồi. Từ giờ gọi anh là người yêu.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: J/D đang ôm, ánh amber; quan hệ chính thức xác nhận.
KẾT THÚC  D_SECRET · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### S16 · E12-HK16 — END03 · Chậm thôi, Do-yoon

**Sơ đồ chạy:** END D_SLOW | Mọi tuyến

**Điều kiện:** Mọi tuyến · 4 shot / 24s
**Tài nguyên:** P15, P16

**Shot 1 — 4s · MS 50mm, cố định · BG04**
J, D

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J quay lại từ cửa kính, đứng cạnh ghế trái; D tự đứng cạnh ghế phải, không chắn lối.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK16-S02**

**Shot 2 — 6s · MCU 85mm, cố định · BG04**
J, D

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J nhìn người đối diện, bàn tay mở cạnh thân, không chạm.
PROP  P15
DIALOGUE 0.35–4.28s · J → D : “Em muốn biết liệu chúng ta có thể bước tiếp không.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK16-S03**

**Shot 3 — 9s · MCU 85mm, cố định · BG04**
D, J

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  D nhìn J, giữ nguyên khoảng cách, giọng dịu nhưng nghiêm túc.
PROP  P15
DIALOGUE 0.35–7.49s · D → J : “Anh không muốn gọi tên khi cả hai chưa thật sự sẵn sàng. Mình cứ tìm hiểu từ từ nhé.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK16-S04**

**Shot 4 — 5s · MCU 85mm, cố định · BG04**
J, D

START  BG04: J đứng cạnh ghế trái, D đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J gật nhẹ, quay về lối ra cùng D, đi song song cách một bước, không nắm tay. Fade.
PROP  P16
DIALOGUE 0.35–3.56s · J → D : “Được. Nhưng lần này, đừng bắt em đoán nữa.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: hai người đi song song; chưa yêu chính thức.
KẾT THÚC  D_SLOW · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### S17 · E12-HK17 — END04 · Gặp Tae-oh ngoài chức danh

**Sơ đồ chạy:** END T_HE | Mọi tuyến

**Điều kiện:** Mọi tuyến · 4 shot / 24s
**Tài nguyên:** P07, P15, P16

**Shot 1 — 4s · MS 50mm, cố định · BG04**
J, T

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J quay lại từ cửa kính, đứng cạnh ghế trái; T tự đứng cạnh ghế phải, không chắn lối.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK17-S02**

**Shot 2 — 8s · MCU 85mm, cố định · BG04**
J, T

START  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J nhìn T, chỉ tay về tấm thẻ đã cất trong tote, giọng chắc.
PROP  P16, P07
DIALOGUE 0.35–7.14s · J → T : “Bây giờ anh không còn quyền đánh giá em. Em muốn hẹn hò với anh, nếu anh cũng muốn.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK17-S03**

**Shot 3 — 7s · MCU 85mm, cố định · BG04**
T, J

START  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  T cười, chìa tay mở lòng bàn tay, chờ J.
PROP  P15
DIALOGUE 0.35–6.06s · T → J : “Anh cũng muốn. Lần này là lời mời của một người bình thường, không phải sếp.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK17-S04**

**Shot 4 — 5s · MS 50mm, cố định · BG04**
J, T

START  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J đặt tay phải vào tay trái T, T nắm nhẹ. Hai người nhìn nhau, fade.
PROP  P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: J/T nắm tay, hẹn hò chính thức; công việc độc lập.
KẾT THÚC  T_HE · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### S18 · E12-HK18 — END05 · Một lời hẹn còn để ngỏ

**Sơ đồ chạy:** END T_SLOW | Mọi tuyến

**Điều kiện:** Mọi tuyến · 4 shot / 26s
**Tài nguyên:** P15, P16

**Shot 1 — 4s · MS 50mm, cố định · BG04**
J, T

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J quay lại từ cửa kính, đứng cạnh ghế trái; T tự đứng cạnh ghế phải, không chắn lối.
PROP  P15, P16
THOẠI/VO  Không. Môi khép tự nhiên.
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK18-S02**

**Shot 2 — 6s · MCU 85mm, cố định · BG04**
J, T

START  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J nhìn người đối diện, bàn tay mở cạnh thân, không chạm.
PROP  P15
DIALOGUE 0.35–4.28s · J → T : “Em muốn biết liệu chúng ta có thể bước tiếp không.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK18-S03**

**Shot 3 — 9s · MCU 85mm, cố định · BG04**
T, J

START  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  T đứng cách J một bước, hai tay riêng.
PROP  P15
DIALOGUE 0.35–7.85s · T → J : “Tôi quý cậu. Nhưng mình chỉ gặp riêng khi cả hai sẵn sàng và quyền quản lý đã thực sự tách.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
**NEXT SHOT  E12-HK18-S04**

**Shot 4 — 7s · MCU 85mm, cố định · BG04**
J, T

START  BG04: J đứng cạnh ghế trái, T đứng cạnh ghế phải, hai người đối diện cách một bước, P15 hai cốc trên bàn, tote vai trái J, P09 trong túi; không chạm.
ACTION  J gật, nở nụ cười nhẹ, chủ động rời quán; T không chạm và không đi theo.
PROP  P16
DIALOGUE 0.35–5.71s · J → T : “Vậy để một ngày khác. Em không muốn đổi sự nghiệp lấy một lời hẹn.” (tự nhiên, rõ chữ; chỉ người nói lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: J rời quán, T đứng cạnh ghế; không hẹn hò.
KẾT THÚC  T_SLOW · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### S19 · E12-HK19 — END06 · Một người đáng nhớ

**Sơ đồ chạy:** END FRIENDSHIP | Mọi tuyến

**Điều kiện:** Mọi tuyến · 2 shot / 11s
**Tài nguyên:** P09, P16

**Shot 1 — 7s · MS 50mm, cố định · BG04**
J

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J nhìn về phía bàn một nhịp rồi tự bước qua cửa, không quay lại. Nếu có người cùng bàn, người đó không đuổi theo; ngoài khung.
PROP  P16
VO 0.35–5.71s · J → nội tâm : “Có những người rất đáng nhớ, nhưng không nhất thiết phải trở thành người yêu.” (tự nhiên, rõ chữ; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đã rời cửa kính, tote vai trái.
**NEXT SHOT  E12-HK19-S02**

**Shot 2 — 4s · MS 50mm, cố định · BG08**
J

START  BG04: J đã rời cửa kính, tote vai trái.
CUT IN  Ngày kế, J tự ghé NOVA theo trạng thái công việc đã xác nhận; không đổi tình trạng nghề nghiệp.  VISUAL START: BG08 sáng hôm sau: J mặc W9, P09 tay phải, tote trái; không có D/T.
ACTION  J đứng bên cửa kính sảnh NOVA ngày kế, gửi lời chào trung tính cho đồng nghiệp; cất máy rồi bước ra khỏi khung.
PROP  P09, P16
UI TEXT 0.40–3.85s · overlay → người chơi : “J chọn giữ ranh giới và tình bạn; không bắt đầu quan hệ.” (không đọc; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG08, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  chuông thang, cửa kính, bước chân · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: J bước đi một mình, không cam kết tình cảm.
KẾT THÚC  FRIENDSHIP · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### S20 · E12-HK20 — END07 · Tên của chính em

**Sơ đồ chạy:** END INDEPENDENT | Mọi tuyến

**Điều kiện:** Mọi tuyến · 2 shot / 12s
**Tài nguyên:** P03, P08, P09, P16

**Shot 1 — 6s · MS 50mm, cố định · BG04**
J

START  BG04 tối W9: J đứng cạnh cửa kính phía nam, tote vai trái, P09 cất túi, tay buông, nhìn về phía bàn. Khung chỉ J; người cùng bàn nếu có vẫn ngồi ở vị trí đã thiết lập theo E11D1. Không P07; chưa chạm.
ACTION  J quay về phía cửa, bước đi, không chờ ai.
PROP  P16
VO 0.35–4.64s · J → nội tâm : “Hợp đồng có thời hạn. Ước mơ của mình thì chưa chắc.” (tự nhiên, rõ chữ; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG04, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  gió nhẹ, nhạc quán không lời, ly sứ · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  BG04: J đã rời quán, tote vai trái.
**NEXT SHOT  E12-HK20-S02**

**Shot 2 — 6s · MS 50mm, cố định · BG07**
J

START  BG04: J đã rời quán, tote vai trái.
CUT IN  J tự về nhà; portfolio chỉ dùng dự án cá nhân hoặc tài liệu được phép, không ngầm khẳng định AER đã được ghi nhận.  VISUAL START: BG07 tối cùng ngày W9: J ngồi bàn, P03 mở, P08 mở cạnh trái, P09 đặt phải, ánh 3200K.
ACTION  J mở portfolio cá nhân, đặt P08 bên laptop, sửa dòng tên người thực hiện, nhấn lưu, nhìn màn hình và mỉm cười.
PROP  P03, P08, P09
UI TEXT 0.40–5.85s · overlay → người chơi : “YOON JAE-IN · PORTFOLIO CÁ NHÂN” (không đọc; không lip-sync)
DIỄN / ÁNH SÁNG  tự nhiên, rõ chữ; người nghe giữ môi khép tự nhiên. Theo BG07, đúng giờ và nguồn sáng khóa trong VISUAL START.
SFX / BGM  phố xa, phím, giấy · M2 — piano/keys nhẹ; hạ âm dưới thoại; không nhạc có lời
END  KẾT: J ngồi bàn, P03 mở portfolio có tên mình, P08 mở bên trái, P09 đặt phải.
KẾT THÚC  INDEPENDENT · giữ nguyên CREDIT và career; không phát cảnh kết khác.

### KẾT CỤC MÙA 1

* **END01 · Chính thức yêu Do-yoon** (S14) — END D_HE | Mọi tuyến.
* **END02 · Bí mật của những ngày mưa** (S15) — END D_SECRET | Mọi tuyến.
* **END03 · Chậm thôi, Do-yoon** (S16) — END D_SLOW | Mọi tuyến.
* **END04 · Gặp Tae-oh ngoài chức danh** (S17) — END T_HE | Mọi tuyến.
* **END05 · Một lời hẹn còn để ngỏ** (S18) — END T_SLOW | Mọi tuyến.
* **END06 · Một người đáng nhớ** (S19) — END FRIENDSHIP | Mọi tuyến.
* **END07 · Tên của chính em** (S20) — END INDEPENDENT | Mọi tuyến.

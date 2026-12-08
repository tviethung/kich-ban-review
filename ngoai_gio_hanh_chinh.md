# SERI — Ngoài giờ hành chính (12 tập · NOVA mùa 1)

> Seri BL công sở Hàn Quốc 12 tập, bản Player Agency V2. Hook mở phim đứng trước Tập 01 trong cùng mục series. Nguồn: `C:\Users\dan-ryu\kich_ban_ai_ma\boylove\ngoài giờ hành chính\*_Tap_*_NOVA_S1_KR_V2.docx` + Master Bible V2. Sửa trong docx rồi chạy lại `gen_nova.py`, không sửa tay file markdown.

| Thẻ tập | |
|---|---|
| Thị trường | Hàn Quốc (Seoul · NOVA, Gangnam) · bản review tiếng Việt · live-action 9:16 |
| Thể loại · cơ chế | BL công sở · Player Agency V2: mỗi tập 2 điểm quyết định; chỉ phát ENTRY/NEXT đủ điều kiện, không chạy HK theo số; menu hiện trên frame cuối, tắt thoại khi chờ chọn |
| Chế độ trạng thái | 24 cờ lựa chọn E##D1/D2 ∈ {A,B,C} (ghi một lần, giữ lịch sử qua tập, không reset) + 6 cờ suy ra bằng derive sau mỗi lựa chọn: RAIN_MEMORY, D_READY, D_SECRET, T_FREE, T_READY, CREDIT. Điểm số ban đầu C/T/W theo Branching JSON nguồn |
| Cờ là gì? | Cờ không hiện cho người chơi; cờ chỉ mở đúng cảnh/kết đã khóa. RAIN_MEMORY mở cảnh ẩn mưa ở EP05 + END02; CREDIT quyết định nhánh review ở EP12; D_/T_ quyết định các kết tình cảm cuối mùa |

**Cấu trúc:** 12 tập · 180 HK · 573 shot · 24 điểm quyết định/lượt · 7 kết thúc mùa (END01–END07 ở Tập 12). Mọi kết thúc nghề nghiệp độc lập, không ngầm nhận việc hay hoàn thành nghỉ việc; từ chối hôn không ảnh hưởng HE; tuyến tình cảm chỉ mở khi đã tách quyền quản lý thực sự (theo Gen Lock V2).

## TỔNG QUAN 12 TẬP

1. [TẬP 01 · Người quen trong phòng họp](./ngoai-gio-hanh-chinh/tap_01.md) — 9/20 HK · 29 shot · footage toàn nhánh 141 giây · lượt mẫu 91–92 giây..
2. [TẬP 02 · Tăng ca cùng người không nên thích](./ngoai-gio-hanh-chinh/tap_02.md) — 12/20 HK · 41 shot · footage toàn nhánh 188 giây · lượt mẫu 94–98 giây..
3. [TẬP 03 · Nụ hôn ngoài giờ làm](./ngoai-gio-hanh-chinh/tap_03.md) — 15/20 HK · 49 shot · footage toàn nhánh 244 giây · lượt mẫu 111–115 giây..
4. [TẬP 04 · Người cũ của anh là khách hàng của em](./ngoai-gio-hanh-chinh/tap_04.md) — 13/20 HK · 43 shot · footage toàn nhánh 205 giây · lượt mẫu 115–121 giây..
5. [TẬP 05 · Đi công tác, mỗi người một phòng](./ngoai-gio-hanh-chinh/tap_05.md) — 16/20 HK · 77 shot · footage toàn nhánh 337 giây · lượt mẫu 127–162 giây..
6. [TẬP 06 · Yêu nhau nhưng không được để lộ?](./ngoai-gio-hanh-chinh/tap_06.md) — 17/20 HK · 47 shot · footage toàn nhánh 241 giây · lượt mẫu 133–138 giây..
7. [TẬP 07 · Đồng nghiệp bắt gặp hai người hẹn hò](./ngoai-gio-hanh-chinh/tap_07.md) — 17/20 HK · 52 shot · footage toàn nhánh 257 giây · lượt mẫu 121–136 giây..
8. [TẬP 08 · Sếp mới lại là tình địch](./ngoai-gio-hanh-chinh/tap_08.md) — 18/20 HK · 46 shot · footage toàn nhánh 250 giây · lượt mẫu 115–122 giây..
9. [TẬP 09 · Giận nhau nhưng vẫn phải họp chung](./ngoai-gio-hanh-chinh/tap_09.md) — 17/20 HK · 50 shot · footage toàn nhánh 294 giây · lượt mẫu 116–122 giây..
10. [TẬP 10 · Em xin nghỉ việc, không phải chia tay](./ngoai-gio-hanh-chinh/tap_10.md) — 13/20 HK · 37 shot · footage toàn nhánh 192 giây · lượt mẫu 105–108 giây..
11. [TẬP 11 · Hợp đồng tình yêu](./ngoai-gio-hanh-chinh/tap_11.md) — 13/20 HK · 42 shot · footage toàn nhánh 216 giây · lượt mẫu 25–63 giây..
12. [TẬP 12 · Chính thức yêu anh ngoài giờ hành chính](./ngoai-gio-hanh-chinh/tap_12.md) — 20/20 HK · 60 shot · footage toàn nhánh 347 giây · lượt mẫu 76–117 giây..

---

## MASTER BIBLE

## 01 / Bản đồ mùa và quyền quyết định

Tập

Tên tập

HK

Shot

Giây/lượt*

01

Người quen trong phòng họp

9

29

91–92

02

Tăng ca cùng người không nên thích

12

41

94–98

03

Nụ hôn ngoài giờ làm

15

49

111–115

04

Người cũ của anh là khách hàng của em

13

43

115–121

05

Đi công tác, mỗi người một phòng

16

77

127–162

06

Yêu nhau nhưng không được để lộ?

17

47

133–138

07

Đồng nghiệp bắt gặp hai người hẹn hò

17

52

121–136

08

Sếp mới lại là tình địch

18

46

115–122

09

Giận nhau nhưng vẫn phải họp chung

17

50

116–122

10

Em xin nghỉ việc, không phải chia tay

13

37

105–108

11

Hợp đồng tình yêu

13

42

25–63

12

Chính thức yêu anh ngoài giờ hành chính

20

60

76–117

*Phạm vi quan sát từ kiểm thử mẫu, không phải cam kết thời lượng TTS.

Tuyến  EP01–07: tạo nền tảng và hậu quả; EP08 lựa chọn D/T/I; EP09 người đồng hành và hồ sơ khác nhau; EP10 có quyền đổi hướng; EP11 chọn gặp D/T hoặc ở nhà; EP12 kết quả nghề nghiệp rồi mới xác nhận tình cảm. Không có lời xác nhận yêu trước tập cuối.

Kết thúc

Điều kiện

Trạng thái cuối

END01 / D_HE

E11D1=A, E12D2=A, D_READY=Y, D_SECRET=N

Chính thức yêu Do-yoon

END02 / D_SECRET

E11D1=A, E12D2=A, D_SECRET=Y; thẻ P24

Bí mật của những ngày mưa

END03 / D_SLOW

E11D1=A và E12D2=B hoặc E12D2=A nhưng D_READY=N

Chậm thôi, Do-yoon

END04 / T_HE

E11D1=B, E12D2=A, T_READY=Y; đã tách quyền tại HK04

Gặp Tae-oh ngoài chức danh

END05 / T_SLOW

E11D1=B và E12D2=B hoặc A nhưng T_READY=N

Một lời hẹn còn để ngỏ

END06 / FRIENDSHIP

Tuyến D/T chọn C; hoặc tuyến I chọn B

Một người đáng nhớ

END07 / INDEPENDENT

Tuyến I chọn A

Tên của chính em

## 02 / Logic game – cờ và hệ quả

Bộ lưu  history E##D1/D2, C/T/W/B (0–100), RAIN_MEMORY, D_READY, D_SECRET, T_FREE, T_READY, CREDIT. Chỉ cờ là điều kiện định tuyến. Không tự đổi lựa chọn hoặc tạo kết thúc dựa vào điểm thiện cảm.

Cờ quyết định

Tác động

E01D1

EP02 phản hồi và điều kiện cảnh ẩn EP05/END02.

E01D2

EP09 loại bằng chứng, EP12 kết quả review.

E02D1

EP03 xác nhận lịch làm thật; phân công lưu.

E02D2

EP03 lời mời nói riêng.

E03D1

EP07 R phản hồi cách xử lý ảnh đầu.

E03D2

EP04 câu thoại chỉ nhắc tiếp xúc đã xảy ra.

E04D1

EP05 bản khảo sát và phạm vi.

E04D2

EP05 thay lời gõ cửa; A/C mở ký ức ẩn và góp phần điều kiện D_READY.

E05D1

EP06 tài liệu/lịch khảo sát thực tế.

E05D2

EP06 ký ức đúng nhánh; A/B có thể mở cảnh ẩn EP05.

E06D1

EP08 vai trò AER được rà soát.

E06D2

EP07 tính chất cuộc gặp; EP08 ranh giới.

E07D1

EP08 N phản hồi, nếu A có thể mở lại tìm hiểu.

E07D2

EP09 hồ sơ ảnh/nhân chứng/phản ánh.

E08D1

Giữ suất thử nếu A; chuyển độc lập chỉ xác nhận khi E10D1 B; ảnh hưởng career, T_FREE.

E08D2

A tuyến D, B tuyến T, C độc lập; thay người trao đổi EP09 và điều kiện HE.

E09D1

Xác minh hoặc tạm hoãn dựa trên chứng cứ E01D2; E09D2 có thể bổ sung qua rà soát độc lập kết hợp hồ sơ E07.

E09D2

A/B yêu cầu bổ sung/độc lập, C dừng; kết hợp E07D2 B/C để xác minh công lao ở EP12.

E10D1

A nộp đơn chưa hoàn tất; B chuyển nhóm có điều kiện; C ở lại. Không liên quan tới quyền lợi khi chọn tình cảm.

E10D2

A hẹn D; B mở hướng T; C đóng cả hai. Điều kiện HE/HE ẩn; không tự chọn partner.

E11D1

Chọn cuộc gặp D / T / ở nhà; quyết định toàn bộ cảnh EP11 và EP12.

E11D2

A sẵn sàng, B tiến chậm, C khép lại (tuyến I: portfolio/bạn bè/nghỉ). Điều kiện READY.

E12D1

Kế hoạch nghề nghiệp độc lập; không quyết định ai được yêu.

E12D2

Đồng ý/tiến chậm/khép lại theo tuyến, điều kiện READY kiểm tra trước xác nhận.

## 03 / Điều kiện mở khóa chính xác

Cờ

Quy tắc

RAIN_MEMORY

E01D1 A/C & E04D2 A/C & E05D2 A/B → EP05-HK16.

D_READY

E11D1=A; E11D2=A/B; (E08D2=A hoặc E10D2=A); và (E04D2=A/C hoặc E06D2=A hoặc E11D2=A).

D_SECRET

D_READY=Y & RAIN_MEMORY=Y & E10D2=A & E11D2=A.

T_FREE

E10D1=B & E08D1=A; phải phát EP12-HK04 xác nhận nhóm độc lập, T không có quyền đánh giá.

T_READY

T_FREE=Y & E08D2=B & E10D2=B & E11D1=B & E11D2=A.

CREDIT

E09D1=B hoặc (E09D1=A & E01D2 A/B) hoặc (E09D2 A/B & E07D2 B/C). Hồ sơ ảnh chỉ giúp giữ mốc thời gian và truy log, không tự chứng minh công lao.

Giữ quyền tự do  Từ chối hôn không trừ điều kiện HE. Tự mở lại tuyến muộn được phép nhưng không bảo đảm NPC đã sẵn sàng. Kết thúc T_SLOW có thể là chờ tách quyền hoặc chờ hiểu nhau; không thúc ép đổi việc vì yêu.

Công việc  E10D1 A đơn đã nhận, đang bàn giao; B chuyển, xác nhận nhóm độc lập iff E08D1 A; C ở lại. CREDIT theo derive; không gán trúng tuyển/thăng chức hoặc hoàn tất nghỉ việc. Quyền lợi không phụ thuộc tình cảm.

Vật thể  P10 giữ kín đến EP10/EP11 tuyến D; P24 chỉ END02. P13 với R nếu E10D1 A, nếu B/C trong tote J. P06 trả D sau EP05B; P11 hai phòng riêng. P07 cất ngoài giờ. Không nhắc tiếp xúc chưa xảy ra.

## 04 / Character Bible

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

## 05 / Environment Bible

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

## 06 / Prop Bible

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

## 07 / Wardrobe & hình ảnh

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

## 08 / Kiểm thử và nhập Gen

Kiểm thử  15.007 tuyến mẫu; 180/180 HK. 267/267 liên kết nội tập. đủ 7 kết thúc. Không phải toàn bộ tổ hợp. Không kiểm chứng công cụ Gen. video hoặc TTS.

Nhập  Dùng toàn bộ V2; không trộn V1. MASTER → tập riêng → 00_Gen_Lock_V2.txt → shot/VO → phát theo JSON. Nếu công cụ tách HK khi đổi location, ghép lại theo HK ID; không sinh HK vượt ngân sách. Từng biến thể có ID riêng.

---

### Ghi chú lệch chuẩn (trang duyệt)

- Hook mở phim (`hook_mo_phim.md`) là preview 3 giây từ E01-HK01-S02, đứng trước Tập 01; chọn ở hook chỉ lưu pending, commit ở cuối E01-HK01-S04.
- Sơ đồ mỗi tập vẽ mọi edge có điều kiện (ENTRY/NEXT theo cờ tập trước và cờ phái sinh); điều kiện chính xác xem dòng “Sơ đồ chạy” + “Điều kiện” trong từng HK.
- Bảng trong Master Bible (docx) hiển thị dạng từng dòng ô trên trang này.
- Tập 12 có 7 kết END01–END07; các tập 1–11 kết bằng stadium “KẾT TẬP” để dẫn sang tập sau.

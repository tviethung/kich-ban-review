# NHÀ CỦA NHỮNG KẺ KHÔNG THỂ CHẾT — HOOK MỞ PHIM 3 GIÂY (GM45)

> **Bộ:** 1 lượt chơi (GM45) · **Hook:** pre-roll 3.000 ms trước S01 ở new game · **Trạng thái:** DESIGN — đã xác minh logic graph dựng lại từ sơ đồ review; **HOLD** cho sản xuất vì thiếu source shot/asset/runtime ID.
> **Nguồn:** `00_Hook_Analysis.md` … `06_Production_Change_Log.md` trong cùng thư mục; `04_Branching_Update.json` là contract đề xuất, **không** phải schema native.
> **File truyện:** S0–S3 trên GitHub `tviethung/kich-ban-review` (không có DOCX/footage/lưu trữ cục bộ). GM45 là bản review 1 lượt, không quy đổi 4 phần phim.
> **Quy đổi:** gm45 = 1 lượt review, 3–4 quyết định/lượt (4 chỉ tới lựa chọn 8). Hook chỉ một lần, trước S01 ở new game; không phát lại ở checkpoint/replay.

## 1. Hook một câu

Yến nằm giữa vòng tròn máu, mắt vẫn mở nhìn trần, cười một cách bất thường — và An có ba lựa chọn: kiểm tra mạch, hỏi ai cầm dao bạc, hay bỏ đi tìm Khôi.

**Copy hook (dùng cho trailer/UI, không phải thoại phim):**

> 01:17. Yến nằm giữa vòng tròn máu, mắt vẫn mở, và nụ cười ấy không ổn. Bạn sẽ làm gì?

*Mốc 01:17 là mốc thời gian trong cảnh, không phải timecode clip; không đồng nhất hai thứ.*

## 2. Vai trò của hook trong GM45

GM45 có 25 scene không kết thúc, 11 ending (10 nhóm; nhóm 2A chia 2), 36 node, 42 cạnh chuyển scene, 8 lựa chọn, 24 nhãn lựa chọn logic, 109 ID shot; 33 đường lựa chọn hoàn chỉnh, 3–4 quyết định/lượt (4 chỉ tới lựa chọn 8). C1 nằm cuối S01_B, sau 73 giây nội dung (35s S01 + 38s S01_B) nếu playback giữ nguyên thời lượng; xác minh bằng sự kiện lựa chọn gốc, không bằng timestamp cứng.

Hook chỉ là pre-roll read-only 3s trước S01; UI ở 00:03; pending được commit tại C1 bằng handler gốc. Không thay media S01/S01_B; S01_E vẫn nằm trong phim. 1A→S02_1, 1B→S02_2, 1C→S02_3; timer 10s/mặc định 1A giữ nguyên; không set `tang_hinh` hay nhảy nhánh khi commit.

| Bước | Thời điểm | Hành vi |
|---|---|---|
| Preview | New game, trước S01 | 3s từ S01_E, read-only, không event gameplay |
| UI | 00:03.000 | Dừng frame cuối, hiện 1A/1B/1C, timer 10s, mặc định 1A; lưu pending |
| S01 | 0 | Phát S01 nguyên trạng từ đầu, kể cả S01_E |
| S01_B | sau S01 | Phát đầy đủ 38s; tới C1: ẩn UI, gọi handler gốc một lần |
| S02_1/2/3 | sau C1 | Đích theo 1A/1B/1C; quyết định sau giữ nguyên (timer, flag, history) |

## 3. Cơ chế 3 giây

- **Thời lượng:** đúng 3.000 ms. Frame count là điều kiện theo timebase, chưa chọn: 24 fps → 72 frame; 25 → 75; 30 → 90. Xác minh fps/timebase từ asset trước khi cố định frame.
- **Nguồn:** một đoạn liên tục 3s từ S01_E (9s), in/out TBD sau xem clip. S01_E nằm 18–27s của S01 theo tổng thời lượng review — không phải timecode media đã xác minh. Ưu tiên đoạn liên tục tập trung Yến, tránh chi tiết ông Trúc già đi nếu không cần; không cắt nhảy thời gian, không chớp mắt, không thở thấy rõ, không tỉnh dậy, không cử động mới. Khung tĩnh với chuyển động ánh sáng vốn có được chấp nhận. Không dùng `C05_YEN_SONG`.

| Timecode | Hình ảnh (dựng đề xuất, không sửa shot gốc) | Âm thanh |
|---|---|---|
| 00:00–00:01 | Vào thẳng Yến nằm ngửa giữa nét máu trên sàn gỗ, trong vòng tròn; ánh nến/đèn dầu; trạng thái bất động và bình yên bất thường. | Mưa và room tone từ source; không nhạc mới. |
| 00:01–00:02 | Giữ khung hoặc chuyển điểm nhìn tự nhiên đúng bản shot đã duyệt; nhấn gương mặt, mắt mở nhìn trần. Nếu có VO đầy đủ, không cắt giữa câu. | Giữ nền mưa; không thêm tiếng. |
| 00:02–00:03 | Nụ cười nhẹ, bất động; dừng trên frame thể hiện rõ Yến. Không đổi trạng thái, không lộ kết quả 1A/1B/1C. | Kết thúc sạch; không tiếng hét, không lời tiết lộ. |
| 00:03.000 | Dừng video tại frame cuối, UI overlay; không black, không loop. | Ngừng VO; có thể dùng loop room tone độc lập nếu được duyệt, không tính vào video. |

**Reference / đạo cụ (chỉ những gì có trong khung gốc):** `C05_YEN_XAC` (Yến, tóc nâu đỏ ngang vai, khuyên tai trái, da hồng, mắt mở hướng trần, môi cong nhẹ, vệt máu nhỏ cổ trái); `L02_PHONG_KHACH` (phòng khách Nhà Trúc, đêm mưa, sàn gỗ sẫm, bố trí source); `P04_VONG_TRON` (vòng máu có góc vỡ, không sửa hình); `P07_NEN_DEN` (nến đỏ, đèn dầu, khóa vị trí/phản chiếu/cường độ). `P01` sách mở trang nghi thức, `P03` giá dao trống, `P06` cát khoảng một nửa, `P08` ghế chỉ khi lọt khung gốc; không thêm vật. `C02_TRUC`/`C02_TRUC_AGE1` chỉ nếu Trúc có trong đúng đoạn source; không đưa AGE2/AGE3 vào Hook. `C01_AN`/`P05_GUONG` chỉ nếu keyframe gốc có; không gen thêm An hoặc gương. Không đưa `P02` dao vào giá, không tạo máu mới, không làm to/hợp vòng.

**Trang phục:** S0 ghi Yến chưa có trang phục gốc chốt; bộ áo kem/váy nâu đất/chân trần là đề xuất, không được coi là đã duyệt. Dùng file được chủ dự án duyệt; không tự đổi. Đây là gate quan trọng nhất cho phương án B.

**Âm thanh:** stem/ambience/thoại gốc duy nhất; không VO mới, không thoại mới, không lip-sync, không nhạc mới. Nếu VO đầu không vừa, dùng stem ambience source đã duyệt; không ghép câu hoặc phát âm mới. Không có stem/thoại sạch → A fail audio QA; dừng để cắt lại, không tự dựng.

**Phương án:**
- **A (ưu tiên tuyệt đối) — extract/reuse:** chờ render S01_E theo shot list gốc; xem clip 9s, chọn khoảng liên tục 3.000s; không render clip riêng nếu extract đạt; không thay shot gốc. Ghi `source_asset_id`, phiên bản/hash, fps/timebase, frame in, frame out exclusive, audio stem/version vào manifest thực tế; hiện TBD nếu chưa có.
- **B (chỉ khi A không đạt) — I2V 3s:** cần phê duyệt phương án B và cùng ref/keyframe S01_E trước khi gen; không dùng prompt làm ref mới; nếu ref/keyframe chưa có thì dừng. Prompt B tiếng Anh dùng cùng ref đã duyệt, giữ mọi khóa source shot.
- **C (nếu A/B fail):** đề xuất thay đổi cục bộ, không implement; đánh giá lại hình C1 bằng shot đã duyệt tiền lựa chọn như S01_F hoặc S01_B_C; không thay bằng shot chỉ có ở nhánh.

**Negative / loại:** không face drift, không thương tích mới, không máu thêm, không di chuyển đồ, không sửa/làm to vòng, không đổi tuổi đột ngột, không dao lên giá trống, không reinterpret trang phục, không đổi hướng camera, không phản chiếu mới, không reveal tương lai, không lip-sync ép. Không synth giọng nhân vật. Nếu source camera phải chuyển động, chỉ lặp chuyển động đã duyệt; nếu không, giữ khung. Lens/fps/seed/resolution/hash không có trong review — lấy từ production owner, không đoán.

**Hậu kỳ:** project dọc 9:16, đúng 3s, theo timebase source; dùng pipeline màu source, không LUT/retouch độc lập; giữ frame cuối hợp lệ (không black end-of-stream); overlay UI trong app, không nhúng nút vào video; kiểm safe-area và độ đọc trên nền tối, bảo vệ nét mặt; xuất clip overlay riêng chỉ nếu player không seek/extract được range source; ghi exact cut, audio, SHA256 và duyệt trong `06` trước khi `enabled=true`.

## 4. UI tại 00:03

**Câu hỏi đề xuất (không phải lời thoại):** Yến nằm giữa vòng tròn. An sẽ làm gì?

| Mã review | Nhãn gốc để tích hợp | Đích |
|---|---|---|
| 1A | Kiểm tra mạch, hơi thở của Yến và hấp thụ ký ức cuối của cô | S02_1 |
| 1B | Hỏi thẳng: "Ai cầm dao bạc?" | S02_2 |
| 1C | Bỏ qua thi thể, chạy đi tìm Khôi | S02_3 |

Giữ thứ tự A/B/C, không tô màu hướng lựa chọn. Timer 10s, mặc định 1A; đếm khi UI sẵn sàng và app foreground; pause/resume theo policy player hiện có (xác minh khi tích hợp). Click hoặc timeout hợp lệ đầu tiên khóa UI; video Hook không chạy tiếp. Không hiển thị tên đích, hệ quả, flag, ending. Không cho chọn lại tại S01_B sau khi lựa chọn Hook đã lưu và còn hợp lệ. Nếu cần dịch UI, chỉ dùng bản localization gốc được duyệt.

## 5. Luồng xem và thực thi

```text
New game
 → kiểm tra version/asset/mapping
 → preview 3s read-only, không event gameplay
 → 00:03: pause + UI 1A/1B/1C
 → lưu pending theo run (atomic, first valid event wins)
 → phát S01 từ đầu (kể cả S01_E)
 → S01_B phát đầy đủ
 → tới callback C1 gốc: ẩn UI C1, gọi handler gốc đúng một lần bằng pending
     1A → S02_1 · 1B → S02_2 · 1C → S02_3
 → các quyết định sau giữ nguyên (timer, flag, history)
```

- Hook không làm thời gian trong truyện trôi, không ghi lịch sử, không thực hiện 1A/1B/1C ở thời điểm preview; khi lưu quyết định không đặt `tang_hinh` hay nhảy nhánh.
- Replay từ đầu (S01): tạo run mới và có thể xem Hook lại; đây là đề xuất UX cần chủ sản phẩm duyệt. Replay checkpoint cuối phim không phải new game: giữ cơ chế/snapshot gốc, không chạy Hook, không đưa pending từ run khác vào. Resume giữa run: không hiện lại Hook nếu đã khóa lựa chọn; kiểm tra pending/commit receipt theo `04`. Bản tuyến tính hoặc recap đăng series: không bật Hook tương tác.
- Gate: không xuất video/asset mới trước khi duyệt reference, UI, mapping và đoạn cut. Thiếu asset, sai schema, pending hỏng hoặc phiên bản lệch → tắt Hook an toàn, chạy player gốc; nếu quyết định đã lưu không khôi phục được, báo lỗi; không tự chọn nhánh khác.

## 6. Hợp đồng tích hợp (contract, không import JSON)

`04_Branching_Update.json` là proposal contract, không phải runtime schema; cần adapter. Pending namespace `opening_hook`, các field đề xuất: `run_id`, `source_revision`, `bound_choice_id`, `bound_option_id`, `review_option`, `status`, `idempotency_key`.

- Chọn hoặc timeout: persist pending atomically trước khi vào S01; first valid event wins; nút/UI bị khóa.
- Tại C1 gốc: validate run/revision/binding và option còn mở; gọi handler gốc idempotent đúng một lần, commit native effects/history/transition + receipt; bỏ UI C1. Duplicate event → trả receipt cũ, không effect lần hai.
- Pending thiếu/hỏng/stale: discard, dùng UI lựa chọn gốc, không forced branch; lỗi binding → tắt overlay, chạy player gốc, báo lỗi nếu quyết định đã lưu không khôi phục.
- Resume: restore pending hoặc commit receipt cho cùng run chỉ; sau chọn không replay preview; sau commit không dispatch lại. Full restart: run mới, clear overlay state. Checkpoint replay: không Hook, restore native checkpoint, không carry pending. Linear/recap: không Hook.
- Không thêm cờ gameplay; không apply `tang_hinh` trước C1; giữ logic flag gốc (6B đặt, 7B đọc: có cờ → END_3B, không → S04_3B_MAU → END_3B).

| Review | Nhãn gốc | Đích | Runtime ID |
|---|---|---|---|
| 1A | Kiểm tra mạch, hơi thở của Yến và hấp thụ ký ức cuối của cô | S02_1 | chưa khóa |
| 1B | Hỏi thẳng: "Ai cầm dao bạc?" | S02_2 | chưa khóa |
| 1C | Bỏ qua thi thể, chạy đi tìm Khôi | S02_3 | chưa khóa |

## 7. Sơ đồ phân nhánh

```mermaid
flowchart TD
  H["HOOK 3s · GM45 pre-roll<br/>72f nếu 24fps"] --> S1["S01 · 35s<br/>S01_A/C/D/E/F"]
  S1 --> S1B["S01_B · 38s<br/>S01_B_A…E"]
  S1B --> C1["C1 · Lựa chọn 1"]
  C1 -->|1A| A["S02_1 → S02_1M → 2 → S03_1X → 3"]
  C1 -->|1B| B["S02_2 → S02_2K → 4 → S03_2X → 5 → S04_2A → 8"]
  C1 -->|1C| C["S02_3 → S02_3K → 6 → S03_3X → 7"]
  A --> E1["END_1A/B/C"]
  B --> E2["END_2A1/2A2, END_2B, END_2C"]
  C --> E3["END_3A/B/C/D<br/>7B: có `tang_hinh` → END_3B; không → S04_3B_MAU → END_3B"]
```

*Sơ đồ rút gọn để đọc; đầy đủ ở `04_Branching_Update.json` và `05_Continuity_Check.md`.*

## 8. Trạng thái sản xuất / blocker

**Đã đạt ở cấp thiết kế/tóm tắt (mô hình dựng lại từ sơ đồ review, không phải runtime/media):**
- 33/33 đường lựa chọn manual tương đương; 9/9 timeout 1A; 72/72 suffix từ điểm lựa chọn sau C1; 36/36 node; 42/42 cạnh; 11 ending; 109 ID shot.
- C1 mapping 1A→S02_1, 1B→S02_2, 1C→S02_3; 7B guard theo `tang_hinh` (6B đặt, 7B đọc) đúng sơ đồ.
- 0 file nguồn sửa; 0 ID gốc đổi; 0 branch/ending/lời thoại mới; chưa gen ảnh/video/giọng; chưa khóa timecode source.

**Chưa khóa — không render/gen/import tự động:**

| Hạng mục | Trạng thái |
|---|---|
| DOCX 00–07, scenes.json + schema/options/runtime, commit hash, shot master, ref approval manifest, footage | BLOCKED/PENDING — chưa truy cập |
| Yến wardrobe (C05) | BLOCKED phê duyệt — gate quan trọng nhất cho B |
| C1 runtime choice/option ID, UI kit, policy replay | UNRESOLVED |
| In/out frame 3s, fps/timebase, audio stem, SHA256 | UNRESOLVED |
| Adapter + IT01–IT12 + baseline player thật | PENDING |
| Chủ sản xuất duyệt bật feature | PENDING |

**Phương án sản xuất:** A ưu tiên cắt liên tục 3s từ S01_E trước C1; B chỉ khi A không đủ và có reference/phê duyệt; C không áp dụng trong gói này. Media mới = 0 nếu range reuse; tối đa 1 derivative/pre-roll ngoài graph khi duyệt. Không thêm shot/node/ending/montage; không tạo hình placeholder.

## 9. Bàn giao

1. **Biên kịch/game design:** xác nhận Hook C1, 3s pre-roll, câu hỏi/3 nhãn, chính sách replay và phạm vi (chỉ C1, không đổi 8 lựa chọn khác).
2. **Continuity/Reference:** khóa asset/state/camera/prop và mọi lịch sử trước C1; nếu không có đoạn chung tiền C1 → HOLD.
3. **Dựng phim/gen:** điền source/asset/range vào `02`/`03`, cắt A hoặc xin duyệt B; không gen bằng placeholder.
4. **Game integrator:** chuyển contract sang schema gốc, không import `04_Branching_Update.json` trực tiếp; test persistence/idempotency/resume/regression IT01–IT12 với baseline thật.
5. **Producer:** đối chiếu delta shot/asset, phê duyệt UI/replay, ký release chỉ sau QC thực tế.

**Ghi chú:** `04_Branching_Update.json` là contract đề xuất, không phải schema runtime; 7 file 00–06 là design/hold, không phải bằng chứng frame/asset/engine. Không sửa file nguồn; không tạo shot/node/ending mới; không đổi thoại hay tạo hình/đạo cụ.

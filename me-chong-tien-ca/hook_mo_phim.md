# MẸ CHỒNG CAY NGHIỆT TRỌNG SINH THÀNH NÀNG TIÊN CÁ — HOOK MỞ PHIM 3 GIÂY (gm88–gm91)

> **Bộ:** 4 phần · **Hook:** pre-roll 3.000 ms trước Phần 1 `S01` · **Trạng thái:** DESIGN — đã xác minh LC3/nhãn/đích trong 4 file phần; **HOLD** cho sản xuất vì thiếu source shot/asset/runtime ID.
> **Nguồn thiết kế:** `00_Hook_Analysis.md` … `06_Production_Change_Log.md` (bản nội bộ, chưa lên trang công khai); file này là bản hợp nhất dùng để duyệt.
> **File truyện:** `https://github.com/tviethung/kich-ban-review/tree/main/me-chong-tien-ca/` — `phan_1_cuoc_goi_luc_21h07.md`, `phan_2_gia_vo_con_ngoan.md`, `phan_3_noi_thang_voi_vua_bien.md`, `phan_4_hang_phu_thuy_bien.md`.
> **Quy đổi gm88–gm91:** gm88 = Phần 1 · gm89 = Phần 2 · gm90 = Phần 3 · gm91 = Phần 4 (theo yêu cầu; file thực tế như bảng dưới). Hook chỉ phát **một lần**, trước gm88; gm89–gm91 là đích của 3A/3B/3C, không phát hook lặp.

## 1. Hook một câu

Bà Hạnh đang mắng con dâu qua điện thoại lúc 21:07 thì chớp mắt có đuôi cá; Ariel 16 tuổi đối diện Vua Biển, và người chơi có ba cách thật: giả vờ là Ariel ngoan, nói thẳng với Vua, hoặc bơi tới hang Phù thủy.

**Copy hook (dùng cho trailer/UI, không phải thoại phim):**

> 21:07. Bà Hạnh đang mắng con dâu. Chớp mắt — đuôi cá. Vua Biển đang nhìn. Bạn sẽ làm gì?

## 2. Bốn phần và vai trò của hook

| Bên | Phần | File truyện | Vai trò với hook |
|---|---|---|---|
| gm88 | Phần 1 — Cuộc gọi lúc 21:07 (chung) | `phan_1_cuoc_goi_luc_21h07.md` | Hook → `S01`; LC1/LC2/LC3; 3A/3B/3C chốt nhánh. 9 HK, 3 lựa chọn, không kết. |
| gm89 | Phần 2 — Giả vờ con ngoan | `phan_2_gia_vo_con_ngoan.md` | 3A → `S01` Phần 2, mang `hoa_van_tron` nếu đã đặt. 19 HK, LC4/LC5, 3 kết. |
| gm90 | Phần 3 — Nói thẳng với Vua Biển | `phan_3_noi_thang_voi_vua_bien.md` | 3B → `S01` Phần 3, mang `ghe_co_van` nếu đã đặt. 20 HK, LC6/LC7, 3 kết. |
| gm91 | Phần 4 — Hang Phù thủy biển | `phan_4_hang_phu_thuy_bien.md` | 3C → `S01` Phần 4, không mang cờ. 20 HK, LC8/LC9, 3 kết. |

**Đã kiểm tra:** 4 file phần tồn tại; Phần 1 có `[LỰA CHỌN 3]` với 3A/3B/3C và đích đúng Phần 2/3/4; Phần 2/3/4 có `S01` và điều kiện nối tương ứng. Đây xác minh **reachability/nhãn/đích**, chưa thay thế shot/asset/runtime.

## 3. Cơ chế 3 giây

- **Thời lượng:** đúng 3.000 ms · 72 frame · 24 fps · 9:16. Ba cửa sổ 24 frame: f0–23, f24–47, f48–71.
- **Nguồn:** một shot liên tục tiền LC3, chung cho mọi lịch sử LC1/LC2. Không cắt xuyên action/P04/câu thoại; không retime, không reverse, không mirror.
- **00:00–01:00 (f0–23):** Ariel A1 — đuôi xanh ngọc, tunic ngọc trai, lược P05; nét mặt ngạc nhiên/cứng cỏi nếu có trong shot. Đầu phim vào thẳng, không intro.
- **00:01–02:00 (f24–47):** Vua Biển trái, Ariel phải, phản ứng/thế đối diện sẵn có. Giữ trục 180°, không đảo gương, không thêm đe dọa/phép sáng.
- **00:02–03:00 (f48–71):** nét mặt/trạng thái chờ trước khi hành động. Không quay đầu bơi theo một nhánh, không nhận vật mới, không lộ kết/portal/khế ước.
- **00:03.000:** giữ frame 71, tạm audio, hiện UI. Không phát frame 72 của pre-roll; không loop 3 giây; không chờ bằng footage.
- **Đạo cụ:** chỉ giữ gì có trong shot gốc. P04 (vỏ sò) chỉ có nếu shot đã có P04 và đúng trạng thái nguồn; **không thêm/chuyển P04**. P02/P10/P11 chỉ nếu lộ trong shot. P05 cố định eo phải.
- **Âm thanh:** stem/ambience/thoại gốc duy nhất; không VO mới, không thoại mới, không lip-sync VO. Không có stem/thoại hoàn chỉnh sạch → dừng để cắt lại, không tự dựng.
- **Nguồn shot:** ID scene/node/shot **chưa khóa**. `HK02` chỉ là gợi ý cũ, chưa phải source shot đã xác nhận. Nếu không có đoạn chung tiền LC3 → HOLD; không chọn một lịch sử LC1/2 làm đại.

## 4. UI tại 00:03

**Câu hỏi:** “Bạn sẽ làm gì?”

- **3A — Giả vờ là Ariel ngoan**
- **3B — Nói thẳng với Vua Biển**
- **3C — Bơi tới hang Phù thủy**

Nhãn ngắn để overlay 3 giây; nhãn đầy đủ trong game là:
`3A (Giả vờ là Ariel ngoan, quan sát trước)` · `3B (Nói thẳng: con không phải Ariel, cách nuôi dạy có vấn đề)` · `3C (Bơi tới hang Phù thủy biển để đàm phán)`.

Không timer, không mặc định chọn, không hiện cờ/điểm, không gợi ý kết True. Overlay, không nhúng chữ vào video. Font/vị trí/vùng an toàn theo UI kit đã duyệt (chưa có); tạm dùng vùng trống trên hình và 3 nút nửa dưới nếu không che nét mặt/đạo cụ. Chọn xong khóa double-tap, lưu pending, không xác nhận lại ngay.

## 5. Luồng xem và thực thi

```text
Lượt mới (wrapper ngoài graph)
  → preview 3s read-only, không event gameplay
  → 00:03: pause + UI 3A/3B/3C
  → lưu pending theo run_id
  → vào Phần 1 S01 (gm88) nguyên trạng, không kế thừa state preview
  → LC1 bình thường (1B đặt hoa_van_tron)
  → LC2 bình thường (2A đặt ghe_co_van)
  → hết nội dung tiền LC3
  → đúng trigger LC3 gốc: suppress UI, gọi handler gốc đúng một lần, dùng đích/effects gốc
     3A → Phần 2 S01 (gm89) · 3B → Phần 3 S01 (gm90) · 3C → Phần 4 S01 (gm91)
  → các lựa chọn sau giữ nguyên
```

**Không route trực tiếp từ hook sang Phần 2–4.** Hook chỉ precommit lựa chọn; apply tại trigger LC3 gốc. Preview không làm Hạnh xuyên không lần hai, không phát event P04, không đổi `hoa_van_tron`/`ghe_co_van`/`da_bao_nha`, không lộ kết/portal/khế ước.

## 6. Sơ đồ phân nhánh

```mermaid
flowchart TD
    H["HOOK 3s · gm88 pre-roll<br/>72f / 24fps / 9:16"] --> P1["gm88 · Phần 1 S01<br/>B01 21:07 → B02"]
    P1 --> C1["LC1"] --> C2["LC2"] --> C3["LC3"]
    C3 -->|"3A · Giả vờ là Ariel ngoan"| P2["gm89 · Phần 2 S01<br/>mang hoa_van_tron nếu có"]
    C3 -->|"3B · Nói thẳng với Vua Biển"| P3["gm90 · Phần 3 S01<br/>mang ghe_co_van nếu có"]
    C3 -->|"3C · Bơi tới hang Phù thủy"| P4["gm91 · Phần 4 S01<br/>không mang cờ"]
    P2 --> E2["LC4 → LC5 → 3 kết"]
    P3 --> E3["LC6 → LC7 → 3 kết"]
    P4 --> E4["LC8 → LC9 → 3 kết"]
```

## 7. Hợp đồng tích hợp (contract, không import JSON)

Wrapper chạy ngoài graph, metadata theo `run_id` (không phải cờ truyện):

- `run_id`, `phase` (`preview|awaiting_choice|pending|consumed`), `pending_source_option_code` (`null|3A|3B|3C`), `source_choice_label` (`LỰA CHỌN 3`), `committed_original_event_key`.
- Lưu pending **trước** khi vào S01; atomic cùng checkpoint; clear pending sau khi handler gốc commit thành công. Lưu lỗi → không vào phim/commit.
- Tại trigger LC3 gốc:
  - lượt không hook → UI/handler gốc;
  - hook run + pending hợp lệ + option còn mở → suppress UI, commit handler gốc + effects + consumed một transaction/idempotent;
  - pending thiếu/hỏng → fail closed, phục hồi checkpoint hoặc restart chủ động; **không** chọn mặc định, không bắt chọn lại LC3 như hành vi thường;
  - option không còn mở → block commit và báo lỗi tích hợp.
- Resume: trước chọn → restore preview/waiting không event; sau chọn trước LC3 → restore pending + checkpoint, không replay preview; sau commit → không dispatch lại; pending hỏng/phiên bản lạ → fail closed.
- Replay: lượt mới reset theo luật gốc, pending mới; pre-roll trước S01 chỉ nếu policy duyệt. Nếu không duyệt wrapper cho replay → giữ replay gốc và UI LC3 gốc.
- Không thêm cờ gameplay; không ghi legacy `choice_1`/`trust_king`/`contract` như schema mới.

## 8. Trạng thái sản xuất / blocker

**Đã đạt ở cấp thiết kế/tóm tắt:** 4 phần tồn tại; LC3 reachable; 3 nhãn ngắn/đích khớp thiết kế (nhãn đầy đủ game ghi kèm); mô hình 60 đường tương đương (từ `05_Continuity_Check.md`); 9/9 ending ID trong mô hình.

**Chưa khóa — không render/gen/import tự động:**

| Hạng mục | Trạng thái |
|---|---|
| Scene/node/shot ID + source clip/asset ID/version/hash | UNRESOLVED |
| In/out frame 72 ở timeline 24 fps đã conform | UNRESOLVED |
| Approved reference/manifest + START/END + camera/axis/audio stem | UNRESOLVED |
| Runtime trigger/route/option ID + schema gốc | UNRESOLVED |
| UI kit + policy replay | UNRESOLVED |
| 4 file phần | Có tại `https://github.com/tviethung/kich-ban-review/tree/main/me-chong-tien-ca/` |

**Phương án sản xuất:** A ưu tiên cắt 72 frame liên tục từ source gốc trước LC3; B chỉ khi A không đủ và có Reference/phê duyệt, phát pre-roll riêng ngoài graph, không tạo shot canon; C không áp dụng trong gói này. Không thêm HK/shot/cảnh/montage; media mới = 0 nếu range reuse, tối đa 1 derivative/pre-roll ngoài graph khi duyệt.

**QC tối thiểu:** 72 frame/24 fps; hold frame 71; pause audio; safe area; tap/double-tap; lưu/khôi phục pending; không commit trùng; resume trước/sau chọn/sau commit; pending hỏng fail closed; regression 68 HK/9 ending/3 cờ; preview không đổi state; asset count đúng.

## 9. Bàn giao

1. **Biên kịch/game designer:** rà bảng 2 + nhãn/đích với 4 file phần; xác nhận LC3 không khóa/ẩn, 3 option mở ở mọi lịch sử hợp lệ.
2. **Continuity/Reference:** khóa asset/state/camera/prop và mọi lịch sử LC1/2; nếu thiếu đoạn chung → HOLD.
3. **Dựng phim/gen:** điền source/asset/range vào `02`/`03`, cắt A hoặc xin duyệt B; không gen bằng placeholder.
4. **Game integrator:** chuyển contract sang schema gốc, không import `04_Branching_Update.json` trực tiếp; test persistence/idempotency/resume/regression.
5. **Producer:** đối chiếu delta HK/shot/asset, phê duyệt UI/replay, ký release chỉ sau QC thực tế.

**Ghi chú:** `04_Branching_Update.json` là proposal contract, không phải runtime schema; 6 file đầu là design/hold, không phải bằng chứng frame/asset/engine. Không sửa file nguồn; không tạo shot/node/ending mới; không đổi thoại/tạo hình/đạo cụ.

# Mẹ chồng cay nghiệt trọng sinh thành nàng tiên cá — HOOK MỞ PHIM · 3 giây (GM88 · S07_S4)

> **Cập nhật 2026-12-09 — đã thêm vào GM88:** hook là shot `S01_S6` (shot ĐẦU của node `S01`, 4 s = mức tối thiểu Seedance; hook dừng ở 3.000 ms theo contract), nội dung = tableau `S07_S4`. Chưa có UI 3 lựa chọn/pending trong engine nên hiện là pre-roll tuyến tính; `S07` vẫn hiện LC3 như cũ. Cần render keyframe+clip `S01_S6` (≈0,156 USD).

> Hook chèn **trước GM88 `S01`** (Phần 1). Phát một lần ở mỗi lượt chơi mới toàn bộ; không sửa kịch bản, không thêm node/shot/kết. Bản V1.1 đã **khóa nguồn vào game GM88–GM91 đã compile** (`kich-ban-game/88…91_me_chong_tien_ca_*`). Tên trong game: Ariel → **Nerine**, Vua Biển → **Vua Thalor**, Ursula → **mụ Morgra**. Chi tiết thiết kế đầy đủ: `hook_mo_phim.md` trong thư mục nguồn `kich_ban_ai_ma`.

**Thể loại:** 2.5D semi-real romance game CG 9:16 · xuyên không nàng tiên cá · hook mở phim tương tác (3 giây + 3 lựa chọn) · cắt từ shot đã có mã `S07_S4` của GM88, không dựng cảnh mới.

**Cơ chế:** 72 frame / 24 fps / 3.000 ms. Tại `00:03.000` giữ frame 71, tắt âm và hiện 3 nút (không timer, không mặc định). Chọn xong chỉ lưu `pending` riêng theo lượt (`S07_C1` / `S07_C2` / `S07_C3`) — chưa đổi cờ, chưa nhảy phần. Phim chính chạy từ GM88 `S01`; đến đúng nút `S07` thì ẩn UI LC3, gọi handler gốc đúng một lần với lựa chọn đã lưu, sang GM89 / GM90 / GM91 `S01`.

**Cấu trúc:** Không thêm HK/shot; +3 giây (chưa tính UI), 0 media mới nếu cắt từ `S07_S4`. Đầu phim: Hook → GM88 `S01`. Trạng thái: **nguồn đã khóa; sản xuất còn chờ clip `S07_S4.mp4` (chưa render), UI kit, policy replay và adapter runtime.**

### Sơ đồ phân nhánh HOOK
```mermaid
flowchart TD
    S01["S01 · 0–1s · Nerine, vỏ sò sáng, toàn cảnh điện san hô"]
    S02["S02 · 1–2s · Vua Thalor đối diện Nerine"]
    S03["S03 · 2–3s · Ba chị em ngó ra, im lặng chờ"]
    CH1{"LỰA CHỌN 1: Bạn sẽ làm gì?"}
    S12["S12 · Giả vờ là Nerine ngoan"]
    S13["S13 · Nói thẳng với Vua"]
    S14["S14 · Bơi tới hang phù thủy"]
    EHOOK(["HOOK XONG · VÀO GM88 S01"])
    S01 --> S02
    S02 --> S03
    S03 --> CH1
    CH1 -->|"Giả vờ là Nerine ngoan, quan sát trước"| S12
    CH1 -->|"Nói thẳng: con không phải Nerine"| S13
    CH1 -->|"Bơi tới hang phù thủy để mặc cả"| S14
    S12 --> EHOOK
    S13 --> EHOOK
    S14 --> EHOOK
```

### Tuyến nhân vật

**Nerine (`mctc_nerine`):** thân tiên cá 16 tuổi mà bà Hạnh (53 tuổi) đang nhập; đuôi xanh ngọc, áo ren sáng, vỏ sò sáng xanh ở **tay trái**, lược xà cừ bên phải đai. Trong hook: không thoại, không VO.

**Vua Thalor (`mctc_vua_thalor`):** cha của Nerine, đuôi xanh sapphire; nửa quay đi về ngai san hô, đinh ba tay phải, túi ngọc và thẻ cố vấn trên đai. Không thoại trong hook.

**Ba chị em:** ba bóng nhòe ở cổng phải (cam san hô · tím nhạt · vàng kem), chỉ là phông, không thoại.

**Bối cảnh:** `gm88_coral_palace` (điện san hô buổi sáng), trục máy cố định: Thalor trái, Nerine phải.

**Đạo cụ khóa:** `do_cam_tay__vo_so` (vỏ sò, tay trái Nerine, sáng xanh) · `hop_dong_va_phep__dinh_ba` (đinh ba) · `do_cam_tay__tui_ngoc` · `do_cam_tay__the_co_van` · `the_gioi__hoa_van_tat` (vòng tròn sàn đang tắt).

### Bảng khóa nguồn (đã bind vào GM88)

| Hạng mục | Giá trị khóa |
|---|---|
| Nguồn | GM88 `88_me_chong_tien_ca_phan_1_cuoc_goi_luc_21h07` · node `S07` · shot `S07_S4` |
| Shot | Wide Shot “The Choice Tableau”, 8 s, 1 góc liên tục, không thoại/VO, shot cuối trước UI LC3 |
| Keyframe | `keyframes/S07_S4_start.png` — đã duyệt trong `_studio/state.json` |
| Range | khung 0–71 của `clips/S07_S4.mp4` (24 fps; frame 0 = keyframe duyệt). Dự phòng: khung 120–191 nếu 3 s đầu của clip thật lỗi |
| Chung mọi lịch sử | cả 4 đường `S03_A/B × S06_A/B` đều qua `S07` → `S07_S4`; kiểm bằng code trên `scenes.json` |
| Trigger | node `S07` (nối từ `S06_A`/`S06_B`) |
| Option | `S07_C1` → GM89 `S01` · `S07_C2` → GM90 `S01` · `S07_C3` → GM91 `S01` (`target_episode`) |
| Cờ mang sang | `S07_C1` mang `hoa_van_tron` · `S07_C2` mang `ghe_co_van` · `S07_C3` không mang cờ; hook không đặt/đổi cờ nào |
| Chi phí | 0 asset mới; clip `S07_S4` (~0,312 USD ước tính) đã nằm trong chi phí GM88 |
| Còn chặn | clip chưa render · UI kit · policy replay · adapter runtime (GM88 chưa có `unity_export`) |

### S01 · 0–1s — toàn cảnh, Nerine và vỏ sò sáng

**Thời gian:** frame 0–23 của `S07_S4` (khung đầu = keyframe đã duyệt). **Hình:** toàn cảnh điện san hô buổi sáng; Nerine bên phải, đuôi xanh ngọc, vỏ sò sáng xanh ở tay trái, lược bên phải đai. Vào thẳng, không intro. **Âm:** ambience gốc của `S07` (nước chảy khẽ, vỏ sò ngân khẽ); không VO mới.

### S02 · 1–2s — Vua Thalor đối diện

**Thời gian:** frame 24–47. **Hình:** Thalor bên trái nửa quay đi về ngai san hô, đinh ba tay phải, túi ngọc và thẻ cố vấn trên đai; vòng tròn sàn đang tắt nằm giữa hai người. Giữ trục 180°, không đảo gương, không thêm đe dọa hay phép sáng. **Âm:** tiếp tục ambience.

### S03 · 2–3s — ba chị em ngó ra, chờ quyết định

**Thời gian:** frame 48–71. **Hình:** ba bóng chị em nhòe ở cổng phải ngó chờ; cả hai nhân vật im lặng, giữ thế chờ. Không quay đầu bơi theo nhánh nào, không nhận vật mới, không lộ ký hiệu vỏ ốc/hang/khế ước. **Âm:** vây quẫy khẽ ở cổng phải. **Hold:** dừng ở frame 71 tại 00:03.000, pause hình và âm khi UI mở.

**UI hậu kỳ (overlay, không burn-in):** câu hỏi “Bạn sẽ làm gì?”. Copy trailer/UI (không phải thoại phim): “21:07. Bà Hạnh đang mắng con dâu. Chớp mắt — đuôi cá. Vua Thalor đang nhìn. Bạn sẽ làm gì?”. Không timer, không mặc định chọn, không hiện cờ/điểm, không gợi ý kết True; khóa double-tap sau khi lưu hợp lệ.

**[LỰA CHỌN 1: Bạn sẽ làm gì?]**

- **1A · Giả vờ là Nerine ngoan, quan sát trước** → S12 (lưu `pending` = `S07_C1`; đích gốc: GM89 `S01`)
- **1B · Nói thẳng: con không phải Nerine** → S13 (lưu `pending` = `S07_C2`; đích gốc: GM90 `S01`)
- **1C · Bơi tới hang phù thủy để mặc cả** → S14 (lưu `pending` = `S07_C3`; đích gốc: GM91 `S01`)

### S12 · Giả vờ là Nerine ngoan

Lưu `pending` (`S07_C1`), chưa đổi cờ, chưa nhảy phần. Sau khi lưu thành công mới bắt đầu phim từ GM88 `S01` lúc 0 s và phát nguyên vẹn: cuộc gọi 21:07, hai lời xin được nghe, xuyên không, hai lựa chọn đầu (`S02`, `S05`) bình thường, tới `S07`. Tại `S07`: ẩn UI LC3, gọi handler gốc của `S07_C1` đúng một lần → GM89 `S01` (mang `hoa_van_tron` nếu đã đặt).

### S13 · Nói thẳng với Vua

Lưu `pending` (`S07_C2`), chưa đổi cờ, chưa nhảy phần. Phim chính chạy nguyên vẹn từ GM88 `S01` như trên. Tại `S07`: ẩn UI LC3, gọi handler gốc của `S07_C2` đúng một lần → GM90 `S01` (mang `ghe_co_van` nếu đã đặt).

### S14 · Bơi tới hang phù thủy

Lưu `pending` (`S07_C3`), chưa đổi cờ, chưa nhảy phần. Phim chính chạy nguyên vẹn từ GM88 `S01` như trên. Tại `S07`: ẩn UI LC3, gọi handler gốc của `S07_C3` đúng một lần → GM91 `S01` (không mang cờ).

### EHOOK · HOOK XONG · VÀO GM88 S01

Hook kết thúc khi người chơi chọn một phương án và phim chuyển vào GM88 `S01` lúc 0 s. Ba nhánh `S12/S13/S14` hội tụ ở điểm vào phim; lựa chọn chỉ được commit tại trigger `S07` gốc, không ở thời điểm bấm hook. Preview không làm bà Hạnh xuyên không lần hai, không phát event nào, không đổi `hoa_van_tron` / `ghe_co_van` / `da_bao_nha`.

**Contract wrapper (chưa có mã, cho integrator):** metadata theo `run_id` — `phase` (`preview|awaiting_choice|pending|consumed`), `pending_choice_id` (`null|S07_C1|S07_C2|S07_C3`), `source_episode` = `GM88`, `source_node` = `S07`. Lưu pending **trước** khi vào `S01`, atomic cùng checkpoint; thiếu/hỏng/phiên bản lạ → fail closed (khôi phục checkpoint hoặc restart chủ động, không chọn mặc định); commit idempotent. Resume: trước chọn → khôi phục preview/waiting; sau chọn trước `S07` → khôi phục pending, không phát lại preview; sau commit → không dispatch lại. Replay từ `S01`: mặc định **không** chạy hook, giữ UI LC3 gốc, tới khi producer duyệt.

**Chưa khóa:** clip `S07_S4.mp4` chưa render (GM88 `clips/` mới có `.mp3`); UI kit; policy replay; adapter runtime (GM88 chưa có `unity_export`). Không chọn một lịch sử nào làm đại: `S07_S4` chung cho cả 4 đường.

### KẾT CỤC HOOK

* **HOOK XONG · VÀO GM88 S01** — lựa chọn LC3 được lưu dạng `pending` (`S07_C1/C2/C3`); hook chỉ mở phim, không đổi state tại thời điểm bấm; commit tại trigger `S07` gốc.

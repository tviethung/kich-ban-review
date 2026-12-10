# Mẹ chồng cay nghiệt trọng sinh thành nàng tiên cá — HOOK MỞ PHIM · 3 giây (GM88 · S03_A_S1)

> **Cập nhật 2026-12-10 — hook là đoạn “đuôi cá”, cắt từ clip đã render:** nguồn là `S03_A_S1` giây 4–7 (Nerine quẫy thử đuôi, suýt lộn vòng; dự phòng `S03_B_S3` giây 5–8), cắt đúng 3 giây (72 frame) sau khi hậu kỳ xong; **không thêm shot nào vào GM88** (bản thêm shot `S01_S6` ngày 09/12 đã gỡ). Lựa chọn hiện ở `00:03.000` (đầu giây thứ 4). Chưa có UI 3 lựa chọn/pending trong engine; `S07` vẫn hiện LC3 như cũ. Chi phí hook 0 (clip `S03_A_S1` đã nằm trong kế hoạch GM88).

> Hook chèn **trước GM88 `S01`** (Phần 1). Phát một lần ở mỗi lượt chơi mới toàn bộ; không sửa kịch bản, không thêm node/shot/kết. Bản V1.1 đã **khóa nguồn vào game GM88–GM91 đã compile** (`kich-ban-game/88…91_me_chong_tien_ca_*`). Tên trong game: Ariel → **Nerine**, Vua Biển → **Vua Thalor**, Ursula → **mụ Morgra**. Chi tiết thiết kế đầy đủ: `hook_mo_phim.md` trong thư mục nguồn `kich_ban_ai_ma`.

**Thể loại:** 2.5D semi-real romance game CG 9:16 · xuyên không nàng tiên cá · hook mở phim tương tác (3 giây + 3 lựa chọn) · cắt từ shot đã có `S03_A_S1` (giây 4–7, khoảnh khắc đuôi cá) của GM88, không dựng cảnh mới.

**Cơ chế:** 72 frame / 24 fps / 3.000 ms. Tại `00:03.000` giữ frame 71, tắt âm và hiện 3 nút (không timer, không mặc định). Chọn xong chỉ lưu `pending` riêng theo lượt (`S07_C1` / `S07_C2` / `S07_C3`) — chưa đổi cờ, chưa nhảy phần. Phim chính chạy từ GM88 `S01`; đến đúng nút `S07` thì ẩn UI LC3, gọi handler gốc đúng một lần với lựa chọn đã lưu, sang GM89 / GM90 / GM91 `S01`.

**Cấu trúc:** Không thêm HK/shot; +3 giây (chưa tính UI), 0 media mới nếu cắt từ `S03_A_S1`. Đầu phim: Hook → GM88 `S01`. Trạng thái: **nguồn đã khóa; sản xuất còn chờ clip `S03_A_S1.mp4` (chưa render), UI kit, policy replay và adapter runtime.**

### Sơ đồ phân nhánh HOOK
```mermaid
flowchart TD
    S01["S01 · 0–1s · Nerine quẫy thử, đuôi xanh ngọc lộ ra"]
    S02["S02 · 1–2s · cả người chao nghiêng trong nước"]
    S03["S03 · 2–3s · suýt lộn vòng, giữ khung"]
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

**Nerine (`mctc_nerine`):** thân tiên cá 16 tuổi mà bà Hạnh (53 tuổi) đang nhập; đuôi xanh ngọc, áo ren sáng. Là nhân vật duy nhất trong khung 3 giây hook; không thoại, không VO.

**Bối cảnh:** `gm88_coral_palace` (điện san hô buổi sáng), toàn cảnh rộng, hoa văn tròn trên sàn đã tắt. Vua Thalor và ba chị em không vào khung hook.

**Đạo cụ khóa:** chỉ những gì có trong khung gốc `S03_A_S1` góc 2; không thêm vật, không lộ lược/vỏ sò/đinh ba nếu khung gốc không có.

### Bảng khóa nguồn (đã bind vào GM88)

| Hạng mục | Giá trị khóa |
|---|---|
| Nguồn | GM88 `88_me_chong_tien_ca_phan_1_cuoc_goi_luc_21h07` · node `S03_A` · shot `S03_A_S1` (7 s, 2 góc, không thoại/VO) |
| Góc | góc 2 `Wide Shot (WS) One Flick, Nearly Rolling Over`, giây 4–7 của shot (cắt cứng từ góc 1 ở giây 4; cắt đúng sau điểm cắt, không lấy frame trước cắt) |
| Keyframe | `keyframes/S03_A_S1_cut2.png` (góc 2) |
| Range | giây 4.000–7.000 của `clips/S03_A_S1.mp4` (24 fps → 72 frame). Dự phòng: `S03_B_S3` giây 5–8 (cùng hành động quẫy thử, tuyến B; có lời thoại lip-sync nên chỉ dùng khi đã kiểm âm) |
| Vì sao nằm trong 3 giây | khoảnh khắc “Chớp mắt — đuôi cá” rõ nhất: lần đầu thấy đuôi, cả người suýt lộn vòng; kịch tính nhất trước chọn lựa |
| Tuyến | `S03_A` chỉ nằm trên tuyến A của `S02`; hook là bản xem trước nên cắt từ clip này cho mọi người chơi, không phụ thuộc tuyến đã đi |
| Option | `S07_C1` → GM89 `S01` · `S07_C2` → GM90 `S01` · `S07_C3` → GM91 `S01` (`target_episode`); lựa chọn gốc vẫn ở `S07` |
| Cờ mang sang | `S07_C1` mang `hoa_van_tron` · `S07_C2` mang `ghe_co_van` · `S07_C3` không mang cờ; hook không đặt/đổi cờ nào |
| Chi phí | 0 asset mới; clip `S03_A_S1` (~0,273 USD ước tính) đã nằm trong chi phí GM88 |
| Còn chặn | clip `S03_A_S1` chưa render · đo lại điểm cắt cứng bằng scene detect · UI kit · policy replay · adapter runtime (GM88 chưa có `unity_export`) |

### S01 · 0–1s — đuôi cá bắt đầu quẫy

**Thời gian:** frame 0–23 của đoạn cắt (giây 4–5 của `S03_A_S1`). **Hình:** toàn cảnh điện san hô; Nerine vừa quẫy thử một nhịp, đuôi xanh ngọc lộ rõ giữa nước. Vào thẳng, không intro. **Âm:** ambience gốc (nước chảy khẽ); không VO, không SFX mới.

### S02 · 1–2s — cả người chao nghiêng

**Thời gian:** frame 24–47. **Hình:** thân Nerine chao nghiêng theo nhịp quẫy, tóc xanh biển trôi. Giữ khung, không thêm phép sáng. **Âm:** tiếp tục ambience.

### S03 · 2–3s — suýt lộn vòng, giữ khung

**Thời gian:** frame 48–71. **Hình:** cả người suýt lộn vòng rồi gần thăng bằng, vẫn nguyên trong khung rộng. Không lộ lựa chọn nào, không hệ quả. **Hold:** dừng ở frame 71 tại 00:03.000 (đầu giây thứ 4) rồi hiện nút; pause hình và âm khi UI mở.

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

**Chưa khóa:** clip `S03_A_S1.mp4` chưa render (GM88 `clips/` mới có `.mp3`); UI kit; policy replay; adapter runtime (GM88 chưa có `unity_export`). Clip phải đo lại điểm cắt cứng ở giây 4 và kiểm âm trước khi chốt IN/OUT.

### KẾT CỤC HOOK

* **HOOK XONG · VÀO GM88 S01** — lựa chọn LC3 được lưu dạng `pending` (`S07_C1/C2/C3`); hook chỉ mở phim, không đổi state tại thời điểm bấm; commit tại trigger `S07` gốc.

# Ngoài giờ hành chính — HOOK MỞ PHIM · 3 giây (E01-HK01-S02)

> Hook chèn trước `ENTRY E01-HK01` của Tập 01. Đây là preview độc lập phát một lần ở mỗi lượt chơi mới toàn mùa; không sửa docx, không thêm HK/shot. Nguồn: `01_Interactive_Opening_Hook.md` trong thư mục nguồn V2.

**Thể loại:** Live-action 9:16 · BL công sở Hàn Quốc · hook mở phim tương tác (3 giây + menu) · dùng footage `E01-HK01-S02` đã có mã.

**Cơ chế:** 72 frame / 24 fps / 3.000 ms. Tại `00:03.000` giữ frame 71 và hiện menu E01D1 (không mặc định, không countdown tự chọn). Chọn xong chỉ lưu `pending` riêng (E01D1, A/B/C) — chưa ghi history, chưa delta, chưa derive theo lựa chọn này; lỗi/phiên bản lạ: fail closed, không tự đổi lựa chọn. Vào phim chính từ `E01-HK01-S01`; đến cuối S04 mới commit pending theo đúng logic V2 (không mở lại menu E01D1).

**Cấu trúc:** Không thêm HK/shot; +3 giây (chưa tính UI). Nguồn: `E01-HK01-S02` (gốc 5s), thoại D 0,40–2,70s. Đầu phim: Hook -> TẬP 01.

### Sơ đồ phân nhánh HOOK
```mermaid
flowchart TD
    S01["S01 · 0–1s · CU 85mm · D đặt P04 xuống"]
    S02["S02 · 1–2s · D hỏi câu nhận ra người quen"]
    S03["S03 · 2–3s · D giữ ánh mắt, chờ đáp"]
    CH1{"LỰA CHỌN 1: Bạn sẽ đáp lại anh ấy thế nào?"}
    S12["S12 · E01D1=A · Thừa nhận mình nhớ anh"]
    S13["S13 · E01D1=B · Giả vờ không nhớ"]
    S14["S14 · E01D1=C · Trêu lại chuyện cũ"]
    EHOOK(["HOOK XONG · VÀO E01-HK01"])
    S01 --> S02
    S02 --> S03
    S03 --> CH1
    CH1 -->|"Thừa nhận mình nhớ anh"| S12
    CH1 -->|"Tiếp tục giả vờ không nhớ"| S13
    CH1 -->|"Trêu lại chuyện cũ"| S14
    S12 --> EHOOK
    S13 --> EHOOK
    S14 --> EHOOK
```

### Tuyến nhân vật

**Nhân vật người chơi:** Yoon Jae-in (J) — ngoài khung trong preview, chỉ được nhắc tới qua ánh nhìn/thoại của D.

**Do-yoon (D):** người nói thoại duy nhất của hook; lip-sync chỉ D, không có VO.

**Bối cảnh:** `BG02` phòng họp NOVA, `W1` (trang phục ngày đầu EP01–02).

**Đạo cụ khóa:** P04 (vật D đặt xuống bàn), P07, P08 theo shot gốc; P01/P02 theo W1 nếu vào khung.

### S01 · 0–1s — CU 85mm, D đặt P04 xuống

**Thời gian:** 00:00–00:01 của `E01-HK01-S02` gốc. **Hình:** CU 85mm cố định; D đặt P04 xuống, khóe môi nhếch nhẹ; nhìn J ngoài khung. **Âm:** room tone BG02, M2; thoại D bắt đầu 0,40s.

### S02 · 1–2s — D hỏi, giữ nguyên câu

**Thời gian:** 00:01–00:02. **Hình:** giữ cùng khung máy và trục mắt; sự nhận ra người quen hiện trong ánh nhìn. **Âm:** tiếp tục nguyên câu thoại, không cắt lời: **“Chúng ta từng gặp nhau rồi nhỉ?”**

### S03 · 2–3s — D giữ ánh mắt chờ đáp

**Thời gian:** 00:02–00:03. **Hình:** D giữ ánh mắt, kết thúc câu hỏi, tạo khoảng chờ; không tự thêm cử chỉ. **Âm:** thoại kết thúc 2,70s; 0,30s room tone. **Hold:** dừng ở frame 71 tại 00:03.000, tắt thoại/VO khi menu mở.

**UI hậu kỳ (không burn-in, không đọc thành tiếng):** nhãn “XEM TRƯỚC”, câu hỏi “Bạn sẽ đáp lại anh ấy thế nào?”, dòng dưới: “Lựa chọn của bạn sẽ thay đổi diễn biến câu chuyện.”

**[LỰA CHỌN 1: Bạn sẽ đáp lại anh ấy thế nào?]**

- **1A · Thừa nhận mình nhớ anh** → S12 (E01D1=A · lưu pending, chưa apply; đích commit: E01-HK02)
- **1B · Tiếp tục giả vờ không nhớ** → S13 (E01D1=B · lưu pending, chưa apply; đích commit: E01-HK03)
- **1C · Trêu lại chuyện cũ** → S14 (E01D1=C · lưu pending, chưa apply; đích commit: E01-HK04)

### S12 · E01D1 = A · Thừa nhận mình nhớ anh

Lưu `pending` (E01D1=A), chưa ghi history, chưa delta, chưa derive. Sau khi lưu thành công mới chuyển cảnh: bắt đầu phim từ `E01-HK01-S01` lúc 0s, phát đủ S01 (3s), S02 (5s), S03 (4s), S04 (7s) — tổng 19s (preview 3s không thay thế phần này trong phim chính). Đến cuối S04, lấy pending và commit theo logic V2: A → `E01-HK02`; không mở lại menu E01D1. E01D2 vẫn xuất hiện đúng nơi.

### S13 · E01D1 = B · Tiếp tục giả vờ không nhớ

Lưu `pending` (E01D1=B), chưa ghi history, chưa delta, chưa derive. Sau khi lưu thành công mới chuyển cảnh: bắt đầu phim từ `E01-HK01-S01` lúc 0s, phát đủ S01 (3s), S02 (5s), S03 (4s), S04 (7s) — tổng 19s (preview 3s không thay thế phần này trong phim chính). Đến cuối S04, lấy pending và commit theo logic V2: B → `E01-HK03`; không mở lại menu E01D1. E01D2 vẫn xuất hiện đúng nơi.

### S14 · E01D1 = C · Trêu lại chuyện cũ

Lưu `pending` (E01D1=C), chưa ghi history, chưa delta, chưa derive. Sau khi lưu thành công mới chuyển cảnh: bắt đầu phim từ `E01-HK01-S01` lúc 0s, phát đủ S01 (3s), S02 (5s), S03 (4s), S04 (7s) — tổng 19s (preview 3s không thay thế phần này trong phim chính). Đến cuối S04, lấy pending và commit theo logic V2: C → `E01-HK04`; không mở lại menu E01D1. E01D2 vẫn xuất hiện đúng nơi.

### EHOOK · HOOK XONG · VÀO E01-HK01

Hook kết thúc khi người chơi chọn một phương án E01D1 và chuyển vào `E01-HK01-S01` lúc 0s. Ba nhánh `S12/S13/S14` hội tụ ở điểm vào phim; lựa chọn chỉ được commit ở cuối S04 của HK01, không ở thời điểm bấm hook. Không thêm HK/shot; +3 giây (chưa tính UI). Runtime gốc cần adapter để phát preview + giữ pending như mô tả.

### Ghi chú đồng thuận

Chọn nhớ / giả vờ không nhớ / trêu không đồng nghĩa với chấp nhận tình cảm hay tiếp xúc. Các quyết định đồng thuận về sau vẫn xuất hiện theo graph V2 gốc; hook không tự mở nhánh thân mật nào.

### KẾT CỤC HOOK

* **HOOK XONG · VÀO E01-HK01** — lựa chọn E01D1 được persist dạng pending; hook chỉ mở phim, không thay đổi state trò chơi tại thời điểm bấm.

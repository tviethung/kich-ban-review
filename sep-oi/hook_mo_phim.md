# Sếp ơi, anh thích em à? — HOOK MỞ PHIM · 3 giây (EP12-HK08)

> Hook chung cho toàn mùa. Khởi chạy ở lượt chơi mới, phát 3 giây từ `E12-HK08` rồi vào EP01. Đây là preview độc lập, không phải flashback hay sự kiện mới trong timeline EP01. Không thêm HK/shot, không sửa nguồn V3; chỉ phát lại media E12-HK08.

**Thể loại:** Live-action 9:16 · BL công sở · hook mở phim tương tác (3 giây + menu STAY) · dùng footage `E12-HK08` đã có mã.

**Cơ chế:** 72 frame / 24 fps / 3.000 ms; 3 cửa sổ 24 frame. Tại `00:03.000` giữ frame 71 và hiện menu gốc 3 lựa chọn STAY. Chọn xong persist pending (run_id, graph hash, target, pending), không apply; vào EP01. Tại EP12 HK09/10/11 consume đúng một lần, bỏ popup STAY, apply tại đích theo timing gốc. Lỗi/phiên bản lạ: fail closed, phục hồi checkpoint, không tự đổi lựa chọn.

**Cấu trúc:** Không thêm HK/shot; +3 giây (chưa tính UI). Nguồn: `E12-HK08` S02/S03/S04. Đầu phim: Hook -> TẬP 01.

### Sơ đồ phân nhánh HOOK
```mermaid
flowchart TD
    S01["S01 · 0–1s · S02 5–6s · CU Y/góc bàn"]
    S02["S02 · 1–2s · S03 5–6s · MS BG09/S chờ"]
    S03["S03 · 2–3s · S04 6–7s · 2S/Y+S chờ"]
    CH1{"LỰA CHỌN 1: Tối nay bạn ở đâu?"}
    S12["S12 · E12-HK12 · STAY=SEO"]
    S13["S13 · E12-HK13 · STAY=MIN"]
    S14["S14 · E12-HK14 · STAY=HOTEL"]
    EHOOK(["HOOK XONG · VÀO EP01-HK01"])
    S01 --> S02
    S02 --> S03
    S03 --> CH1
    CH1 -->|"Nhận lời ở phòng khách nhà S"| S12
    CH1 -->|"Ở nhờ Min-ho"| S13
    CH1 -->|"Tự đặt khách sạn"| S14
    S12 --> EHOOK
    S13 --> EHOOK
    S14 --> EHOOK
```

### Tuyến nhân vật

**Nhân vật người chơi:** Han Yu-jin (Y), 25 tuổi, 172 cm, 60 kg; vai 43 cm, ngực 88 cm, eo 73 cm. Tóc nâu chocolate comma, khuyên bạc nhỏ tai trái P30, túi kem P31; má búp bê không. Giọng tenor nhẹ, ấm, nói rõ.

**Kang Seo-jun (S), 32 tuổi, TOP, 192 cm, 99 kg; vai 57 cm.** Suit than chì/navy, sơ mi trắng; P01 đồng hồ trái; giọng nam baritone trầm ấm, nhả chữ chậm, ít từ. Xưng tôi–cậu trong công việc; anh–em ngoài giờ khi REL=R hoặc được cả hai đồng ý.

**Bối cảnh:** `BG06` studio 28m², bàn cạnh cửa sổ, góc còn ẩm, điện đã ngắt theo quản lý; `BG09` sảnh công ty 12×8m, cửa kính, ghế gỗ phải, giá ô trái. Không thêm người, không chạm, không chuyển túi, không lộ kết quả nơi ở.

**Đạo cụ khóa:** P09 điện thoại Y (bạc, sticker mèo), P21 túi vải xám khóa đen, P30 khuyên tai trái, P31 túi kem. P21 vai phải theo END S04. Không dùng P07 ra ngoài túi trong preview.

### S01 · 0–1s — S02 5–6s · CU Y và góc bàn

**Timeline:** 00:00–00:01 (f0–23). **Nguồn:** `E12-HK08-S02`, 5–6s trong shot (12–13s nguồn, f288–311). **Hình:** CU Y và góc bàn còn ẩm, điện thoại P09 đang chụp hiện trạng; P21 đã đóng khóa; không chạm thiết bị điện. **Âm:** ambience/BGM có sẵn; VO kết thúc 1.8s, không lấy thoại.

### S02 · 1–2s — S03 5–6s · MS BG09, S chờ

**Timeline:** 00:01–00:02 (f24–47). **Nguồn:** `E12-HK08-S03`, 5–6s (18–19s, f432–455). **Hình:** MS tại sảnh `BG09`, Y trở lại, S đang chờ; cuối shot hai người cạnh nhau và hai túi. **Âm:** không DIALOGUE/VO; UI TEXT gốc kết thúc 2.8s, không kéo overlay sang preview.

### S03 · 2–3s — S04 6–7s · 2S, Y giữ túi, S chờ

**Timeline:** 00:02–00:03 (f48–71). **Nguồn:** `E12-HK08-S04`, 6–7s (25–26s, f600–623). **Hình:** 2S, Y giữ P09/P21 vai phải; S đứng bên phải, chờ; không chạm, không chuyển túi, không nhận chìa, không cử chỉ đồng ý. **Âm:** thoại S kết thúc 4.4s; chỉ ambience/BGM. **Hold:** frame 71 tại 00:03.000; không frame mới.

**[LỰA CHỌN 1: Tối nay bạn ở đâu?]**

- **1A · Nhận lời ở phòng khách nhà S** → S12 (E12-HK12 · STAY=SEO · T+2, I+1, C+1)
- **1B · Ở nhờ Min-ho** → S13 (E12-HK13 · STAY=MIN · B+3, T+1, C+1)
- **1C · Tự đặt khách sạn** → S14 (E12-HK14 · STAY=HOTEL · B+3, W+1)

### S12 · E12-HK12 · STAY=SEO

Đích: `E12-HK12`, `STAY=SEO`. Khi được consume tại EP12: bỏ popup STAY, apply tại đích theo timing gốc; delta T+2, I+1, C+1; không apply ở thời điểm bấm hook. Lưu `pending` (run_id, graph hash, target, pending); nếu checkpoint hỏng/phiên bản lạ: fail closed, phục hồi checkpoint, không tự chọn khác.

### S13 · E12-HK13 · STAY=MIN

Đích: `E12-HK13`, `STAY=MIN`. Khi được consume tại EP12: bỏ popup STAY, apply tại đích theo timing gốc; delta B+3, T+1, C+1; không apply ở thời điểm bấm hook. Lưu `pending` (run_id, graph hash, target, pending); nếu checkpoint hỏng/phiên bản lạ: fail closed, phục hồi checkpoint, không tự chọn khác.

### S14 · E12-HK14 · STAY=HOTEL

Đích: `E12-HK14`, `STAY=HOTEL`. Khi được consume tại EP12: bỏ popup STAY, apply tại đích theo timing gốc; delta B+3, W+1; không apply ở thời điểm bấm hook. Lưu `pending` (run_id, graph hash, target, pending); nếu checkpoint hỏng/phiên bản lạ: fail closed, phục hồi checkpoint, không tự chọn khác.

### EHOOK · HOOK XONG · VÀO EP01-HK01

Hook kết thúc khi người chơi chọn STAY và chuyển vào EP01-HK01. Ba nhánh `S12/S13/S14` hội tụ ở điểm vào phim; đích STAY chỉ được apply tại EP12, không ở đây. Không thêm HK/shot; +3 giây (chưa tính UI). Nguồn: `E12-HK08` S02/S03/S04; `04_Branching_Update.json` là bản sao graph gốc + extension đề xuất; runtime gốc cần adapter.

### KẾT CỤC HOOK

* **HOOK XONG · VÀO EP01-HK01** — ba lựa chọn STAY được persist; hook chỉ mở phim, không thay đổi state trò chơi tại thời điểm bấm.

**Ghi chú kỹ thuật:** EDL 24fps CFR, 72 frame; các range half-open [in,out). Nếu actual footage không khớp, chọn lại 3 khoảng 24 frame trong chính S02/S03/S04, giữ thứ tự; không cắt thoại/UI. Không xuất HK mới; không dựng cảnh mới. Kiểm tra frame/ảnh/thời điểm thực tế trước khi render; trạng thái hiện tại: logic PASS, chờ render/reference/player.

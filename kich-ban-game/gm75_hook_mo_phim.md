# BẠCH TUYẾT: KHÔNG CÒN NGỦ NGON — HOOK MỞ PHIM 3 GIÂY (GM75)

> Hook chèn **trước `S01`** của GM75 (Phần 1), chỉ ở **New Game từ màn hình chính**. Preview 3 giây cắt từ footage của shot `S02_D` (chưa render, chi phí hook 0, shot đã nằm trong kế hoạch GM75); không thêm scene/shot/kết, không sửa `scenes.json`. **Trạng thái: DESIGN — logic graph PASS; chưa có clip, chưa có adapter nên chưa chạy được trên player.** Hook xem trước lựa chọn 2 của bản game (cuối `S02`), nơi series rẽ ba hướng: ở lại GM75, sang GM78 hoặc sang GM79.

**Thể loại:** Cổ tích đen · hook mở phim tương tác 9:16 (3 giây + 3 lựa chọn) · dùng lại footage `S02_D`.

**Cơ chế:** Phát 3.000 ms (72 frame, 24 fps) cắt từ giây 1.958–4.958 của `S02_D` (góc 1, Aldric nói câu "ngửi thấy máu"), rồi giữ frame cuối và hiện đúng 3 lựa chọn gốc của `S02`. Chọn xong chỉ **lưu chờ (pending)**, chưa áp dụng; phim restart từ `S01`, chạy `S01` rồi `S02`. Tới lựa chọn gốc cuối `S02`, game ẩn popup, nhận đúng một lần lựa chọn đã lưu rồi đi tiếp theo nhánh gốc (hai nhánh nhảy sang tập khác bằng `target_episode`). Hook không đặt cờ. Replay từ ending không chạy hook.

**Cấu trúc:** +3 giây (chưa tính UI). Không thêm node, shot hay kết. Nguồn: `S02_D` góc 1. Đầu phim: Hook → `S01`.

### Sơ đồ phân nhánh HOOK
```mermaid
flowchart TD
    S01["S01 · 0–1s · Aldric đứng trước cửa, miệng khép"]
    S02["S02 · 1–2s · Aldric nói: ngửi thấy máu"]
    S03["S03 · 2–3s · Câu thoại kết, dừng frame cuối"]
    CH1{"LỰA CHỌN 1: Bảy bóng người chặn cửa. Bạn sẽ làm gì?"}
    S04_A["S04_A · Lưu chờ: Kể hết"]
    S04_B["S04_B · Lưu chờ: Giấu thân phận"]
    S04_C["S04_C · Lưu chờ: Giả vờ ngất"]
    EHOOK(["↪ HOOK XONG · RESTART S01 (GM75)"])
    S01 --> S02
    S02 --> S03
    S03 --> CH1
    CH1 -->|"1A · Kể hết"| S04_A
    CH1 -->|"1B · Giấu thân phận"| S04_B
    CH1 -->|"1C · Giả vờ ngất"| S04_C
    S04_A --> EHOOK
    S04_B --> EHOOK
    S04_C --> EHOOK
```

### Tuyến nhân vật

**Bạch Tuyết (người chơi):** 18 tuổi, con gái hoàng hậu Eleanor đã mất, đang trốn Hoàng hậu Morwen. Không xuất hiện trong khung hook: người chơi nhìn bằng mắt cô, Aldric nói thẳng vào camera.

**Aldric:** người đứng đầu bảy bóng người thấp, từng là đội trưởng cận vệ của vua, giữ chìa khóa hầm. Áo len nâu, giáp ngực gỉ, râu bạc bện một bím, chìa sắt đeo bên hông phải.

**Pip:** người trẻ nhất, câm, chỉ nói bằng chữ than; đứng lặng phía sau, miệng khép. Cùng khung có năm bóng người trùm áo choàng.

**Bối cảnh:** gian chính ngôi nhà gỗ giữa rừng: lò sưởi đá, bàn thấp với bảy chiếc bát, bảy giường nhỏ, cửa hầm có vòng sắt trên sàn. **Đạo cụ khóa:** chìa khóa sắt đen dài khoảng 15 cm trên vòng sắt dày, đúng cỡ thật.

### S01 · 0–1s — Aldric đứng trước cửa, miệng khép

**Timeline:** 00:00–00:01 (frame 0–23). **Nguồn:** `S02_D`, 1.958–2.958s, góc 1: Aldric đứng trước bảy bóng người, tay đặt lên chìa sắt, Pip lặng phía sau. **Âm:** foley cửa và ủng; lời bắt đầu khoảng 0.39s.

### S02 · 1–2s — Aldric nói: ngửi thấy máu

**Timeline:** 00:01–00:02 (frame 24–47). **Nguồn:** `S02_D`, 2.958–3.958s. Aldric nói "We smelled your blood from the forest edge." (VI: *Chúng ta ngửi thấy máu cô từ ngoài bìa rừng.*), nhép khớp giọng gốc. Không có hard cut trong cửa sổ.

### S03 · 2–3s — Câu thoại kết, dừng frame cuối

**Timeline:** 00:02–00:03 (frame 48–71). **Nguồn:** `S02_D`, 3.958–4.958s. Câu thoại kết thúc khoảng 2.92s, Aldric khép miệng giữ yên. **Hold:** frame cuối đứng yên tại 00:03.000 làm nền UI; khung không có dải trống ở đáy, nên nút đặt trên nền mờ ở khoảng 64–95% chiều cao, câu hỏi ở khoảng 56–62%.

**[LỰA CHỌN 1: Bảy bóng người chặn cửa. Bạn sẽ làm gì?]**

Tiền đề hiện trên màn hình: *Bảy bóng người chặn cửa. Họ ngửi thấy máu bạn từ ngoài bìa rừng.* Dùng nhãn gốc của GM75, không default, không hết giờ, không hiện hệ quả hay cờ.

- **1A · Kể hết: "Mẹ kế muốn tim tôi. Xin cho tôi ở lại."** → S04_A (lựa chọn gốc `S02_C1`, sau restart đi vào nhánh `S03_TIN` của GM75)
- **1B · Giấu thân phận: "Tôi chỉ là dân làng lạc đường."** → S04_B (lựa chọn gốc `S02_C2`, sau restart sang `S01` của GM78 Phần 2)
- **1C · Giả vờ ngất** → S04_C (lựa chọn gốc `S02_C3`, sau restart sang `S01` của GM79 Phần 3)

### S04_A · Lưu chờ: Kể hết

Hook lưu `pending` cho lựa chọn gốc `S02_C1`, rồi restart `S01` từ đầu. Tới cuối `S02`, game nhận lựa chọn này đúng một lần; sự kiện trùng lặp không tạo hiệu ứng lần hai.

### S04_B · Lưu chờ: Giấu thân phận

Hook lưu `pending` cho lựa chọn gốc `S02_C2` (kèm tập đích GM78), rồi restart `S01`. Cùng quy tắc nhận một lần; commit xong mới chuyển tập.

### S04_C · Lưu chờ: Giả vờ ngất

Hook lưu `pending` cho lựa chọn gốc `S02_C3` (kèm tập đích GM79), rồi restart `S01`. Cùng quy tắc nhận một lần.

---

### Ghi chú lệch chuẩn

- **Footage:** chưa có clip nào của GM75 (`clips/` mới có file mp3 VO); cửa sổ 1.958–4.958s tính từ mốc lời trong mp3 (lời 2.343–4.876s) và phải đo lại trên clip thật. Phương án dự phòng: `S02_D` 8.0–11.0s (không thoại).
- **Âm thanh:** chưa nghe, chưa whisper; chỉ có `silencedetect` trên mp3. Khung hình mô tả theo keyframe đã duyệt và motion prompt, chưa kiểm trên video.
- **Chọn `S02` thay vì `S01`:** hai nút của `S01` cùng đi `S02`, cờ `dao_tho_san` chỉ được đọc ở Phần 2/3, nên trong Phần 1 đó là lựa chọn chỉ có hình thức.
- **Lệch so với bản đề xuất cũ (DOCX):** bản cũ dùng ID `C0/C1/C1.1`, nhân vật "Doc" và câu "Cô là Bạch Tuyết."; game dùng `S01`/`S02`, Aldric và câu "Bạch Tuyết. Chúng ta ngửi thấy máu cô từ ngoài bìa rừng." (cửa sổ 3 giây chỉ chứa nửa sau). Bản game thắng.
- **Lặp footage:** sau khi chọn, `S02_D` phát lại 3 giây đã xem ngay trước nút lựa chọn gốc. Mặc định giữ nguyên; bỏ preview hay đổi nguồn là thay đổi thiết kế, cần chủ dự án duyệt.
- **Chơi lại:** các ending của GM75, GM78, GM79 đều có nút về `S01` của GM75. Hook **không** phát lại ở các lượt này; lựa chọn gốc hiện bình thường.
- **Đồ thị gốc:** GM75 có 13 node, 5 đường (198–224s), 3 kết, dựng lại bằng code khớp thống kê dự án; chưa chạy trên engine. Hai nhánh của `S02` ghi `target_node: S01` kèm `target_episode`, adapter phải dispatch theo tập.
- **Chưa làm:** render `S02_D` (khoảng 0.43 USD, nằm trong kế hoạch GM75), cắt/QA clip, adapter có chuyển tập, lưu bền, e2e mọi đường, nghe tai 3 giây audio, ký duyệt clip trong hệ thống asset.

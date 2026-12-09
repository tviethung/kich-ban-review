# MỘT CHÉN RƯỢU, MỘT ĐỜI MỆNH — HOOK MỞ PHIM 3 GIÂY (GM39)

> Hook chèn **trước `S01`** của GM39, chỉ ở **New Game từ màn hình chính**. Preview 3 giây lấy từ footage đã render của shot `S01_3_E` (không gen mới, chi phí 0); không thêm scene/shot/kết, không sửa `scenes.json`. Chủ dự án đã duyệt cửa sổ cắt và copy UI ngày 09/12/2026. **Chưa chạy trên player thật**: mới có bản chạy thử trong trình duyệt (adapter JS + test), cần port sang player và chạy lại toàn bộ đường chơi trên engine trước khi bật.

**Thể loại:** Cổ trang cung đấu 9:16 · hook mở phim tương tác (3 giây + 2 lựa chọn) · dùng lại footage `S01_3_E`.

**Cơ chế:** Phát 3.000 ms (72 frame, 24 fps) cắt từ giây 4.000–7.000 của `S01_3_E`, rồi giữ frame cuối và hiện đúng 2 lựa chọn gốc của `S01_3`. Chọn xong chỉ **lưu chờ (pending)**, chưa áp dụng; phim restart từ `S01`, chạy lần lượt `S01` → `S01_1` → `S01_2` → `S01_3`. Tới lựa chọn gốc của `S01_3`, game ẩn popup, nhận đúng một lần lựa chọn đã lưu rồi đi tiếp theo nhánh gốc. Hook không đặt cờ. Reload không phát lại hook; lưu lỗi thì chặn không cho chạy tiếp; đồ thị lệch với bản mô tả thì hook tự tắt, chạy luồng gốc.

**Cấu trúc:** +3 giây (chưa tính UI). Không thêm node, shot hay kết. Nguồn: `S01_3_E` angle 2 (khay rượu trao tay Thanh Duệ). Đầu phim: Hook → `S01`.

### Sơ đồ phân nhánh HOOK
```mermaid
flowchart TD
    S01["S01 · 0–1s · khay chạm vào tay Thanh Duệ"]
    S02["S02 · 1–2s · mắt nàng dán vào bình ngọc"]
    S03["S03 · 2–3s · cầm khay, dừng trước bước đi"]
    CH1{"LỰA CHỌN 1: Bạn thoát thế này bằng cách nào?"}
    S04_A["S04_A · Lưu chờ: Giả vờ ngã"]
    S04_B["S04_B · Lưu chờ: Đẩy Tam hoàng tử vào thế dâng rượu"]
    EHOOK(["↪ HOOK XONG · RESTART S01 (GM39)"])
    S01 --> S02
    S02 --> S03
    S03 --> CH1
    CH1 -->|"1A · Giả vờ ngã"| S04_A
    CH1 -->|"1B · Đẩy Tam hoàng tử vào thế dâng rượu"| S04_B
    S04_A --> EHOOK
    S04_B --> EHOOK
```

### Tuyến nhân vật

**Thanh Duệ (người chơi):** nữ chính bị buộc dâng chén rượu độc cho Vương gia trong yến Trung Thu. Trong 3 giây chỉ có ánh mắt và nét mặt, không thoại.

**Nội thị (`eunuch_wen` trong game):** quan hầu trung niên, mũ quan gauze tối, áo đỏ sẫm–xám đá, bưng khay gỗ chạm rồng mây có bình ngọc xanh và một chén ngọc.

**Tam hoàng tử Tống Cảnh Nghiêm:** ngồi cạnh, áo chàm và gấm tối thêu rồng–mây vàng, ra hiệu cho nội thị.

**Bối cảnh:** đại sảnh yến tiệc phủ Vương gia đêm Trung Thu, đèn lồng lụa đỏ, hồ sen ngoài hiên. **Đạo cụ khóa:** khay gỗ tối chạm rồng–mây, bình ngọc xanh nhạt vòi cong, một chén ngọc, nguyên vẹn, kích thước thật.

### S01 · 0–1s — khay chạm vào tay Thanh Duệ

**Timeline:** 00:00–00:01 (frame 0–23). **Nguồn:** `S01_3_E`, 4.000–5.000s, angle 1: nội thị bưng khay trước mặt Tam hoàng tử, hai người ngậm miệng. **Âm:** âm nền và nhạc yến gốc; không thoại, không SFX mới.

### S02 · 1–2s — mắt nàng dán vào bình ngọc

**Timeline:** 00:01–00:02 (frame 24–47). **Nguồn:** `S01_3_E`, 5.000–6.000s. Chuyển góc ở 5.083s (cắt cứng đã có sẵn trong clip gốc). Thanh Duệ nhìn xuống khay, hai tay bắt đầu mở đón. **Âm:** giữ nền.

### S03 · 2–3s — cầm khay, dừng trước bước đi

**Timeline:** 00:02–00:03 (frame 48–71). **Nguồn:** `S01_3_E`, 6.000–7.000s. Khay, bình, chén còn nguyên; không đổ, không ngã, không lộ hệ quả của hai lựa chọn. **Hold:** frame cuối đứng yên tại 00:03.000 làm nền UI; nửa dưới khung (từ khoảng 78% chiều cao) còn trống cho nút.

**[LỰA CHỌN 1: Bạn thoát thế này bằng cách nào?]**

Tiền đề hiện trên màn hình: *Bạn bị buộc dâng rượu độc cho Vương gia.* Dùng nhãn gốc của GM39, không default, không hết giờ, không hiện hệ quả hay cờ.

- **1A · Giả vờ ngã** → S04_A (lựa chọn gốc `S01_3_C1`, sau restart đi vào nhánh Giả vờ ngã của GM39)
- **1B · Đẩy Tam hoàng tử vào thế dâng rượu** → S04_B (lựa chọn gốc `S01_3_C2`, sau restart đi vào nhánh Đẩy Tam hoàng tử của GM39)

### S04_A · Lưu chờ: Giả vờ ngã

Hook lưu `pending` cho lựa chọn gốc `S01_3_C1`, rồi restart `S01` từ đầu. Tới `S01_3`, game nhận lựa chọn này đúng một lần; sự kiện trùng lặp không tạo hiệu ứng lần hai.

### S04_B · Lưu chờ: Đẩy Tam hoàng tử vào thế dâng rượu

Hook lưu `pending` cho lựa chọn gốc `S01_3_C2`, rồi restart `S01` từ đầu. Cùng quy tắc nhận một lần.

---

### Ghi chú lệch chuẩn

- **Footage:** clip nguồn là bản 480p (544×960) render cục bộ; hook cắt lại từ clip này, PSNR 50.6 dB / SSIM 0.996 so với đoạn nguồn. Nâng độ phân giải thì phải render lại và cắt cùng IN/OUT.
- **Âm thanh:** whisper không nhận ra lời nào trong 3 giây hook; toàn bộ clip 8 giây chỉ ra chuỗi chữ Hán vô nghĩa (ảo giác trên nhạc nền). Chưa nghe tai trên bản này ngoài một lần phát thử ở máy dựng.
- **Chơi lại từ ending:** cả 6 ending có lựa chọn quay về `S01`. Hook **không** phát lại ở các lượt này; lựa chọn gốc hiện bình thường. Muốn phát lại mỗi lần chơi lại là thay đổi thiết kế, cần chủ dự án duyệt.
- **Đồ thị gốc:** GM39 có 35 node, 61 lựa chọn, 6 ending; `S01` → `S01_1` → `S01_2` → `S01_3` mỗi cổng 1 lựa chọn, `S01_3` là điểm rẽ nhánh đầu tiên. Số 232 đường chơi lấy từ thống kê dự án, chưa chạy lại trên engine. Cạnh replay `END_PHAN_BOI` → `S07` đã có ở bản gốc, chưa có quy tắc replay riêng.
- **Chưa làm:** port adapter sang player Unity, lưu bền, e2e mọi ending; nghe tai 3 giây audio; ký duyệt clip trong hệ thống asset.

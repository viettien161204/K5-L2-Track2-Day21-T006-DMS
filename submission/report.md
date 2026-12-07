# Báo cáo bài lab Day 21 — Gán nhãn DMS & Kiểm tra chất lượng (Gói `day21-g01`)

## 1. Tổng quan dữ liệu & Quy trình thực hiện
Nhóm T006 (5 thành viên) thực hiện gán nhãn và kiểm tra chất lượng cho gói dữ liệu **`day21-g01`** (`driver_id = drv-g01`), gồm:
- **3 clip video tổng hợp** (`g01-c1`, `g01-c2`, `g01-c3`, mỗi clip 16 s, 30 fps = 480 frame; tổng cộng **1.440 frame state**).
- **12 ảnh landmark** (3 ảnh tổng hợp + 1 ảnh thật LaPa cho mỗi clip; tổng cộng **600 điểm mốc** thuộc 7 cụm skeleton).
- **Bản gán độc lập (overlap `g01-c1-r2`):** 480 frame video `c1` và 3 ảnh tổng hợp (150 điểm mốc) do Lâm Trung Hiếu thực hiện độc lập để đo mức đồng thuận.

Để tăng tốc độ gán tay mà vẫn tuân thủ nghiêm ngặt quy tắc bảo mật dữ liệu (không gửi ảnh ra ngoài), nhóm sử dụng **MediaPipe FaceLandmarker chạy 100% local** tạo nhãn gợi ý ban đầu (pre-label), sau đó từng thành viên mở trực tiếp trên CVAT để kiểm tra từng frame/điểm và chỉnh sửa theo đúng **guideline v1.1**. Toàn bộ 8 file ZIP xuất ra đều được làm sạch thông tin cá nhân (`<email>`, `<username>` trong `<owner>`/`<assignee>`) trước khi chạy `normalize`, `check` và `compare`.

---

## 2. Số liệu kiểm tra Trước / Sau (Before vs. After)

| Hạng mục | Trước khi sửa (`before`) | Sau khi sửa (`after`) | Thay đổi |
|---|---:|---:|---|
| Blocker | 0 | **0** | Giữ sạch |
| Error | 12 | **0** | **Đã xử lý 100% (12/12)** |
| Review flag | 10 | **8** | Còn 1 `partial_event` + 7 `VISIBILITY_MIN` hợp lệ |
| Tổng số flag | 22 | **8** | Giảm 14 flag |
| Tỉ lệ lỗi tầng `A_state_frames` (n = 1.440) | 3,19% (46 frame) | **0,00% (0 frame)** | Đạt (≤ 5%) |
| Tỉ lệ lỗi tầng `A_landmark_points` (n = 600) | 6,00% (36 điểm) | **0,00% (0 điểm)** | Đạt (≤ 5%) |
| Tỉ lệ lỗi tầng `B_events` (n = 3) | 100% (3/3 sự kiện có lỗi biên/mâu thuẫn) | **0,00% (0/3)** | Đạt (≤ 5%) |
| **Quyết định QC (`qc_summary.json`)** | **Hold** | **Release** | Đủ điều kiện phát hành trên mẫu kiểm |

Chi tiết 22 flag ở vòng 1 đã được rà soát toàn bộ trong `qc/review_log.csv`:
- **15 flag lỗi thật (`fixed`):** gồm `EYE_AGGREGATE_MISMATCH` trên `c3` (mắt trái/phải `occluded` nhưng quên đổi `eye=occluded`), `EVENT_STATE_CONFLICT` và `EVENT_DURATION` trên `c1`/`c2`/`c3` (sự kiện chạm biên cuối `c1` 470–479, `phone_event` ngắn hơn 30 frame ở `c2`, `yawn_event` lệch biên ở `c3`), `UNKNOWN_NO_REASON` ở `c2` (frame 118–119), `OUTSIDE_REASON` ở `c1r` (`matphai`), và lỗi tách group (`BAD_GROUP`/`MISSING_POINT_ID`) trên `c2` (`f00179`, `f00274`).
- **7 flag báo nhắc (`false_positive`):** các cờ `VISIBILITY_MIN` trên ảnh bị che kín (`c1r` quay nghiêng, `c2r` bị che lông mày, `c3` bị che mắt/miệng). Kiểm tra bằng chứng trên CVAT xác nhận các cụm này thực sự không quan sát được và đã đặt đúng `outside` + `visibility_reason`.

---

## 3. Đo đồng thuận (Overlap) & Phân xử bất đồng trên `g01-c1`
Kết quả `dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json`:
- **Landmark (150 điểm trên 3 ảnh tổng hợp `c1`):** **NME = 0,00616** (~0,62% khoảng cách liên mắt), 8/150 điểm vượt dung sai (chủ yếu ở vùng viền môi/mí mắt ca khó). Mức đồng thuận vị trí rất cao.
- **Frame state (480 frame `c1`):** `frame_error_rate = 9,17%` (đồng thuận **90,83%** số frame). Khác biệt tập trung ở các frame chuyển tiếp trạng thái mắt (`open`/`half`/`closed`) tại ranh giới keyframe.
- **Sự kiện (`events`):** `TP=0, FP=1, FN=0`. Nguyên nhân phân xử: clip `g01-c1` có đoạn `eye=closed` kéo dài 10 frame chạm biên cuối clip (frame 470–479). Bản `after` của Lâm Anh đã đánh dấu `review_reason=partial_event` nên công cụ ghi nhận là `pending` (không tính positive), trong khi bản độc lập `c1-r2` của Hiếu chưa gắn `partial_event`. Sau phân xử, nhóm thống nhất giữ bản `after` theo đúng guideline §4.2.

---

## 4. Các ca khó & Hạn chế
- **Ca khó landmark:** Ảnh thật LaPa (`c1r` quay nghiêng mạnh làm khuất hoàn toàn `matphai`, `c2r` tóc/kính che lông mày, `c3r` biểu cảm mạnh) và các frame tổng hợp có khẩu trang/kính râm/tay che. Pre-label MediaPipe thường đoán vị trí giả ở vùng bị che, nên annotator phải chuyển thủ công sang `outside` và ghi rõ `visibility_reason`.
- **Ca khó video state:** Phân biệt ranh giới 29 vs. 30 frame (1,0 s) cho `phone_event` và xử lý đoạn `eyes_closed` chạm biên cuối clip (`partial_event`).
- **Hạn chế:**
  1. Quyết định **Release** chỉ áp dụng trên mẫu kiểm hiện tại (3 clip × 16 s = 48 s, 12 ảnh), không phải kết luận hiệu năng sản phẩm hay tiêu chuẩn Euro NCAP.
  2. Máy thực hiện thiếu `ffprobe` trong PATH nên bỏ qua bước `prepare` tái tạo metadata (dùng trực tiếp file đã chuẩn bị sẵn trong gói `day21-g01-package.zip`).
  3. Bản pre-label tự động bằng MediaPipe chưa nhận diện được `head` và `gaze` (`phone`/`mirror`/`cluster`), nên toàn bộ thuộc tính hướng nhìn và sự kiện đều phụ thuộc vào việc review thủ công của annotator.

# Day 21 Submission — Nhóm T006 (Gói đề `day21-g01`)

## Phiên bản công cụ & quy chuẩn
- **CVAT Community:** `2.81.0`
- **Toolkit:** `dms_lab 1.1.0`
- **Guideline:** `dms-lab-v1.1` (schema landmark 50 điểm `bai3-v1+lab-v1.1`)
- **Python:** `3.14.6` (Windows PowerShell)

## Lệnh chạy lại (Reproducibility)
Từ thư mục gốc repo (sau khi kích hoạt `.venv` và đặt gói `day21-g01-package.zip` đã giải nén trong `data/`):

```powershell
# 1. Tạo task và kiểm tra môi trường
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1,c2,c3 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply

# 2. Xuất bản lần 1 (before) và overlap (-r2), chuẩn hóa & kiểm tra
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Sau khi review (qc/review_log.csv) và sửa lỗi trên CVAT, xuất lần 2 (after)
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Đo đồng thuận trên phần chung (c1 vs c1-r2) và ra quyết định QC
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Bảng đóng góp thành viên

| Thành viên | MSSV | Vai trò | Đóng góp |
|---|---|---|---|
| Nguyễn Viết Tiến | 03140 | Team Lead / Data Engineer / QC | Cấu hình môi trường & CVAT, tạo pre-label local bằng MediaPipe để hỗ trợ review, gom & làm sạch PII trong 8 file ZIP, chạy pipeline `normalize`/`check`/`compare`/`qc`, điền `qc_form.csv`, tổng hợp `submission/` và chốt tag nộp bài. |
| Phạm Lâm Anh | 03029 | Annotator A (`g01-c1`) | Review và gán nhãn video `g01-c1` và 4 ảnh landmark (`c1` + ảnh thật LaPa `c1r`), sửa lỗi `partial_event` ở biên cuối clip và `visibility_reason` trên `matphai`, tham gia phân xử bất đồng `c1`. |
| Phạm Thanh Tùng | 03159 | Annotator B (`g01-c2`) & Report | Review và gán nhãn video `g01-c2` và 4 ảnh landmark (`c2` + ảnh thật LaPa `c2r`), sửa lỗi biên sự kiện `phone_event`, lỗi `UNKNOWN_NO_REASON` và khôi phục `group_id=1` cho toàn bộ skeleton, hoàn thiện `report.md` và `README.md`. |
| Nguyễn Minh Đức | 03059 | Annotator C (`g01-c3`) & Reviewer | Review và gán nhãn video `g01-c3` và 4 ảnh landmark (`c3` + ảnh thật LaPa `c3r`), sửa lỗi tổng hợp `eye=occluded` và biên `yawn_event`, rà soát 22 flag vòng 1 và ghi nhận quyết định/bằng chứng trong `qc/review_log.csv`. |
| Lâm Trung Hiếu | 03048 | Annotator độc lập (`g01-c1-r2`) & Adjudicator | Gán nhãn độc lập bản overlap `g01-c1-r2` (video `c1` + 3 ảnh tổng hợp) không tham khảo bản của Lâm Anh, xuất `exports/overlap/`, đối chiếu `agreement.json` và phân xử các điểm bất đồng trên `c1`. |

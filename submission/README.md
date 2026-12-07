# Bài nộp Day21 — nhóm g01

Trạng thái QC: **Release trên mẫu kiểm tra**. Đã sửa mouth=occluded trên c3 frame 70–99, nhập/xuất lại task40 và đối chiếu đủ 480 frame; frame100 closed. Đủ 6 ZIP chính và 2 ZIP overlap sau phân xử đã qua CVAT. Phiếu 54/54 pass trong phạm vi mẫu, không phải accuracy so gold. Bản overlap độc lập ban đầu vẫn giữ riêng để đo đồng thuận trung thực.

## Môi trường

Python 3.12.10; CVAT local **2.81.0** theo hồ sơ round-trip; dms_lab **1.1.0**; guideline **dms-lab-v1.1**; FFmpeg/ffprobe 9.1 theo hồ sơ môi trường. Toolkit cảnh báo CVAT đã thử trên 2.75, vì vậy cả 8 ZIP sau sửa đã được nhập/xuất lại và đối chiếu nhãn theo hồ sơ nhóm. Kiểm tra lại tại checkout này với `PYTHONUTF8=1`: 78 passed, 7 skipped; offline rehearsal PASS (fixture, không phải accuracy nhóm). Không xác minh lại server CVAT trong lần chốt hồ sơ.

## Phân công và đóng góp


| Thành viên | Mã học viên | Vai trò | Đóng góp theo phân công |
|---|---|---|---|
| Võ Nguyễn Thành Phát | 2A202603195 | A — Annotator c1 | Gán video c1 và 4 ảnh; sửa nhãn, cung cấp export. |
| Phạm Trọng Hiện | 2A202603218 | B — Annotator c2 | Gán video c2 và 4 ảnh; sửa nhãn, cung cấp export. |
| Đặng Minh Huy | 2A202603162 | C — Annotator c3 | Gán video c3 và 4 ảnh; sửa nhãn, cung cấp export. |
| Hà Thanh Tùng | 2A202603036 | D — Annotator độc lập / Báo cáo | Gán c1-r2 và 3 ảnh tổng hợp; giữ bản độc lập trước phân xử; viết báo cáo ca khó, kết quả trước/sau và hạn chế. |
| Trương Tuấn Vũ | 2A202603078 | E — Reviewer / Data engineer / QC | Tổng hợp ZIP, phối hợp review, chạy pipeline sau phân xử, nhập/xuất lại CVAT và tổng hợp hồ sơ. |

## Tái lập

Chạy từ gốc repo, dùng Python của .venv. Nếu đã có thư mục đầu ra, chọn thư mục mới thay vì ghi đè export.

```powershell
.\.venv\Scripts\python.exe -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/reproduce/before
.\.venv\Scripts\python.exe -m dms_lab check --input work/reproduce/before --out reports/reproduce/before
.\.venv\Scripts\python.exe -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/reproduce/after
.\.venv\Scripts\python.exe -m dms_lab check --input work/reproduce/after --out reports/reproduce/after
.\.venv\Scripts\python.exe -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/reproduce/overlap
.\.venv\Scripts\python.exe -m dms_lab compare --ref work/reproduce/after --pred work/reproduce/overlap --intersect --out qc/reproduce_agreement.json
.\.venv\Scripts\python.exe -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/reproduce_summary.json
```

## Bản gán độc lập và bản sau phân xử

- `exports/overlap/`: bản độc lập nhận ban đầu; dùng cho `qc/agreement.json` so với nhãn chính cuối.
- `exports/overlap_assisted/`: bản sửa cấu trúc và tính nhất quán, đã qua CVAT; dùng cho `qc/agreement_cvat_final.json`. Không gọi kết quả này là đồng thuận độc lập ban đầu.
- `qc/agreement_before.json`: cả nhãn chính và overlap lúc đầu; giữ để truy vết.
- `qc/review_log.csv`: 19 cờ ban đầu, quyết định và nguồn bằng chứng. Phạm vi lấy mẫu và xác nhận nhóm được ghi trong qc/content_review_evidence.json.

## Kiểm tra tính toàn vẹn

`file_hashes.json` ghi SHA-256 của từng file trong submission, trừ chính file checksum. File văn bản dùng xuống dòng LF theo .gitattributes; ZIP giữ nguyên byte. Bản sau phân xử là tài liệu truy vết bổ sung, không phải yêu cầu bắt buộc hoặc phép đo độc lập thay thế bản overlap gốc.

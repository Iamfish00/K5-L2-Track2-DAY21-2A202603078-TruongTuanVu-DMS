# Báo cáo chất lượng dữ liệu — Day21, nhóm g01

## Phạm vi kiểm tra

Bộ chính gồm 3 video CFR30, mỗi video 480 frame, cùng 9 ảnh tổng hợp và 3 ảnh thật LaPa. Nhãn cuối được nhập và xuất lại từ CVAT local 2.81.0; đã đối chiếu 1.440 frame, 600 điểm và trạng thái visibility sau vòng nhập/xuất. Guideline dms-lab-v1.1, toolkit dms_lab 1.1.0. Giữ nguyên ZIP before và bản gán độc lập để truy vết.

Đã kiểm tra đủ 54 dòng phiếu QC: A1–A8 và B1–B7 cho mỗi video, A6–A8 cho mỗi ảnh thật. Mẫu nội dung được xác định trước: c1 77 frame, c2 69 frame, c3 59 frame; lấy đều mỗi 24 frame, cộng frame trước/tại/sau các chuyển trạng thái và hai đầu clip. Tổng 205 frame; đã xem đủ 12 ảnh với các ID landmark. Danh sách chính xác tại `qc/content_review_evidence.json`. Đây là kiểm tra trên mẫu, không phải xem liên tục toàn bộ video hoặc chấm so gold.

## Kết quả trước và sau sửa

| Chỉ số | Before | After |
|---|---:|---:|
| Frame state | 1440 | 1440 |
| Face/ảnh | 12 | 12 |
| Landmark rows | 570 | 600 |
| Error của checker | 12 | 0 |
| Review của checker | 7 | 1 |
| Blocker | 0 | 0 |

Các lỗi group, thiếu cụm, event không đủ ngưỡng và event mâu thuẫn state đã được sửa. Driver ID đã thống nhất `drv-g01`. Việc checker còn 0 error chỉ xác nhận cấu trúc/tính nhất quán; review nội dung phát hiện thêm lỗi dưới đây.

| Phép đo riêng từng tầng | Mẫu số | Before | After |
|---|---:|---:|---:|
| Frame sai driver_id hợp đồng | 1440 | 1440 | 0 |
| Vị trí ID landmark bị thiếu | 600 | 30 | 0 |
| Ứng viên event mâu thuẫn state/ngưỡng | 5 | 3 | 0 |
| Frame nội dung c1 sai đã xác nhận | 77 | 0 | 0 |
| Frame nội dung c2 sai đã xác nhận | 69 | 0 | 0 |
| Frame nội dung c3 sai đã xác nhận | 59 | 5 | 0 |

Không cộng mẫu số frame/điểm/event. Mẫu event gồm 5 ứng viên trước/sau, loại partial cuối clip. Phép đo landmark định lượng chỉ là độ phủ ID; vị trí được xem trực quan, chưa có reference để tính accuracy hoặc xác nhận toàn bộ dung sai pixel.

## Phát hiện nội dung và ca khó

**C3 — khẩu trang:** frame mẫu 70, 71, 72, 96 và 99 có khẩu trang che kín miệng, nhưng nhãn `mouth=unknown`. Guideline 4.1 quy định khẩu trang kín là `occluded`. Năm lỗi này thuộc cùng một nguyên nhân; tính một lỗi cho mỗi frame mẫu, không nhân thêm theo số trường. Cần kiểm tra đoạn 70–99 và sửa `mouth=occluded`, giữ `yawn_event=unknown` và lý do `occlusion`. Task local: 40. Lỗi đã được sửa trong ZIP after local: mouth=occluded trên đủ 30 frame 70–99, giữ yawn_event=unknown và review_reason=occlusion. Đã xem thêm từng frame cả đoạn để xác nhận khẩu trang; thay đổi cuối đã qua round-trip task 40 và khớp đủ 480 frame trong ZIP xuất lại.

**C1 — gaze:** đầu hướng trước chưa đủ xác định chắc chắn đích nhìn; giữ unknown, ambiguous_target và can_review trên hai đoạn đã phân xử. Bản độc lập road giữ nguyên để phản ánh bất đồng thực tế.

**C1 — cuối clip:** đã xem từng frame 464–479: mắt mở 464–467, nhắm 468–479 tới hết video. Giữ partial_event, trạng thái pending, không tính positive vì chỉ quan sát được 12 frame. Cảnh báo EVENT_DURATION còn lại đã có giải thích; không kéo dài nhãn để đủ ngưỡng.

**Ảnh thật c2:** đúng mặt nam được chỉ định; kính râm che mắt/lông mày, giữ outside và sunglasses khi mất căn cứ. Không đoán tọa độ. Theo rubric ảnh thật, outside có thể mất điểm vị trí. Hai ảnh thật còn lại được đối chiếu mặt chỉ định và vị trí giải phẫu bằng quan sát; không coi đây là điểm số so nhãn LaPa gốc.

**Landmark tổng hợp:** xem đủ 9 ảnh, các cụm/ID cùng group; mắt nhắm và môi khép có điểm trùng là hợp lệ. Ảnh c3 có khẩu trang, tay che và kính râm được kiểm theo visibility và lý do; điểm không quan sát được không bị xóa. Đánh giá vị trí này là review trực quan, không phải ground truth.

## Đồng thuận và phân xử

So nhãn chính cuối với bản độc lập ban đầu: event F1=0.5; 32/150 điểm thiếu hoặc khác ngoài dung sai (24 thiếu, 8 khác tọa độ). Sau phân xử/sửa cấu trúc: event F1=1.0; 0/150 điểm khác ngoài dung sai, NME khoảng 0.00235. Không dùng số sau sửa thay cho bằng chứng gán độc lập.

Gaze unknown so với road khiến `frames_any_error` là 480/480: đó là bất đồng ít nhất một trường, không phải 100% sai so gold. Nhóm đã xác nhận quyết định phân xử trong chat; hồ sơ giữ riêng cả bản gốc và bản sau phân xử.

## Quyết định

Phiếu QC sau sửa có **54 pass, 0 fail** theo phạm vi mẫu. Hai mục c3 trước đó fail vì cùng lỗi khẩu trang đã được cập nhật sau khi kiểm tra nhãn sửa. Vị trí landmark vẫn là kiểm tra trực quan, không khẳng định accuracy hoặc mọi dung sai so gold.

Quyết định before **Rework (batch)**; lượt review trung gian **Rework (partial)** vì 5/59 frame mẫu c3 sai nội dung; sau khi sửa đủ 30 frame khẩu trang và kiểm lại cùng mẫu, công cụ trả **Release trên mẫu kiểm tra**. Không suy rộng thành 100% chính xác toàn bộ dữ liệu.

Đã nhập ZIP state c3 mới vào task40, xuất annotations-only lại và đối chiếu đủ 480 frame không khác bản sửa. Như vậy vòng import/export cuối đã hoàn tất. Kết quả normalize/check sinh lại trực tiếp từ đúng 6 ZIP cuối trong bài nộp; còn 1 cảnh báo partial event đã có bằng chứng, không có error/blocker.

Hà Thanh Tùng phụ trách thêm báo cáo: tổng hợp ca khó, số liệu trước/sau và hạn chế, bên cạnh gán độc lập c1-r2. Không có ảnh/video hay thông tin đăng nhập trong gói; không làm bonus.

# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Hoa Thanh Tùng
- MSSV: 2A202603519
- Lớp: K5-L3L4-Track2
- Repo bài nộp: [Repo GitHub](https://github.com/blueT52Hz/K5-L3L4-Track2-DAY19-NguyenHoaThanhTung-2A202603519-Lakehouse-AI-Data)
- Commit được nộp: [Điền mã commit chứa phiên bản code và bằng chứng dùng để nộp.]
- Môi trường: Windows, Python 3.12.5, NumPy 2.0.2, pytest 8.4.2.

## 2. Tóm tắt cách làm

Bài lab dùng một thay đổi trong chính sách thu hộ COD của LogiX-VN để kiểm tra khả năng truy lại dữ liệu của một lượt chạy. Khi mức phí đổi từ 1.5% lên 2.0%, có hai câu hỏi riêng: lượt chạy cũ đã đọc văn bản nào, và hệ thống cần tính lại những vector nào? M1 trả lời câu đầu bằng snapshot đã ghi trong run manifest. M4 trả lời câu sau bằng hash của nội dung cùng cấu hình embedding.

Các thí nghiệm còn lại theo dõi cách catalog ghi một phiên bản mới, thời điểm một file thu hồi thật sự biến mất và số file phải đọc cho một truy vấn theo bưu cục. Engine lưu dữ liệu và metadata bằng JSON/JSONL trên máy cục bộ. Embedder sinh vector xác định từ hash, nên kết quả đo được là số lần tính vector trong mô phỏng. [Mã triển khai](../../lab/src/template.py) · [Phạm vi mô phỏng](../../docs/references/README.md)

## 3. Kết quả và bằng chứng

Các test M1–M5 dùng lệnh `python lab/tools/test_lab.py lab/tests/autograder -k m1 -v`, thay `m1` bằng tên milestone tương ứng. S1 dùng `python lab/tools/test_lab.py lab/tests/autograder -m stretch -v`.

| Phần | Quan sát và giải thích | Commit và bằng chứng |
|---|---|---|
| M1 · Đọc lịch sử | Manifest ghim snapshot `1001`, model, 64 chiều, phiên bản prompt và index. Sau khi cập nhật bảng, đọc `CHUNK-COD-01A` theo manifest vẫn cho phí **1.5%**. Đọc cùng chunk ở snapshot hiện tại `1002` cho **2.0%**. Con trỏ vẫn ở `1002` sau cả hai lượt đọc. | `fd51626` · [Log M1](../../lab/results/pytest-m1.txt) · [Manifest](../../lab/results/run_manifest.json) |
| M2 · Ghi qua catalog | Đọc theo đường dẫn metadata trả về 8 dòng. Thử ghi qua `DirectPathTableReader` gây `PermissionError`. Khi mở lại bảng qua catalog và thêm cùng chunk, bảng có 9 dòng và snapshot tiến lên. | `7dd7504` · [Log M2](../../lab/results/pytest-m2.txt) |
| M3 · Thu hồi chunk | Sau xóa logic, snapshot mới ẩn `CHUNK-RECALL-01`, còn snapshot trước đó vẫn đọc được chunk. Sau `expire_snapshots(keep_last=1)`, đọc snapshot cũ gây `KeyError` nhưng file vẫn tồn tại. File chứa chunk chỉ biến mất sau `remove_orphan_files()`, khi không còn snapshot nào tham chiếu tới nó. | `a8f6d09` · [Log M3](../../lab/results/pytest-m3.txt) |
| M4 · Tính lại embedding | Lượt đầu tạo 8 vector 64 chiều. Khi cập nhật corpus, chỉ 2 chunk đổi nội dung nên cần thêm 2 lượt tính. Chuyển sang 128 chiều cần 8 lượt nữa. Kết quả giữ đủ **18 vector**, gồm 10 vector 64 chiều và 8 vector 128 chiều. | `16a7c15` · [Log M4](../../lab/results/pytest-m4.txt) |
| M5 · Lọc theo phân vùng | Ghi riêng từng nhóm bưu cục tạo 4 file. Với bộ lọc vùng `HN` và bưu cục `HN-CG`, metadata phân vùng cho phép bỏ qua 3 file. Đọc file còn lại trả về đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`. | `bf0cfca` · [Log M5](../../lab/results/pytest-m5.txt) |
| S1 · Nâng v2 lên v3 | Sau khi nâng bảng và xóa logic `CHUNK-SLA-04B`, snapshot v2 vẫn đọc được 8 dòng. Snapshot v3 còn 7 dòng, mỗi dòng có `_row_id`. Engine ghi ID của dòng bị xóa vào file JSON riêng để mô phỏng deletion vector. | [cb79028](https://github.com/blueT52Hz/K5-L3L4-Track2-DAY19-NguyenHoaThanhTung-2A202603519-Lakehouse-AI-Data/commit/cb79028) · [Log S1](../../lab/results/pytest-stretch.txt) |

## 4. Quyết định kỹ thuật

Ở M4, một vector được nhận diện bằng bộ ba `(chunk_hash, model_id, dimension)`. Nếu chỉ dùng `chunk_id`, đoạn chính sách COD có thể giữ nguyên ID dù mức phí trong văn bản đã đổi. Hash nội dung giúp phát hiện thay đổi này. Khi nội dung giữ nguyên nhưng chuyển từ 64 sang 128 chiều, trường `dimension` tạo một khóa mới. Giữ các hàng cũ giúp cả hai cấu hình cùng sử dụng được trong giai đoạn chuyển đổi, với chi phí lưu trữ tăng lên. [Mã nguồn M4](../../lab/src/template.py#L222)

## 5. Khó khăn và cách xử lý

Trong phiên kiểm thử trên Windows, pytest gặp `PermissionError` khi mở thư mục tạm mặc định để chuẩn bị dữ liệu cho test M1. Lỗi xảy ra ở bước tạo thư mục, trước khi test kiểm tra kết quả time travel. Cách xử lý là cấp một đường dẫn tạm riêng cho mỗi lần chạy bằng `--basetemp`. Chạy lại trong môi trường ảo của bài cho kết quả 2/2 test M1 đạt. Có thể tái kiểm tra bằng PowerShell từ thư mục gốc của repo. [Log sau khi xử lý](../../lab/results/pytest-m1.txt)

```powershell
$testTemp = Join-Path $env:TEMP ([guid]::NewGuid().ToString())
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m1 -v --basetemp $testTemp
```

## 6. Tự đánh giá và sử dụng AI

Các lần chạy đã ghi nhận 8/8 test core, 20/20 test biên và FROZEN, cùng 2/2 test stretch đạt. Kiểm tra checksum xác nhận 17/17 file được bảo vệ khớp bản phát hành. Bảng ở mục 3 đối chiếu từng hành vi với kết quả quan sát. [Log core](../../lab/results/pytest-core.txt) · [Log edge và FROZEN](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt) · [Rubric](../../docs/RUBRIC.md)

Codex hướng dẫn triển khai code CP1–CP5 và S1, chạy test.

Mình chọn kiểm tra M1 vì cùng một chunk chính sách COD xuất hiện ở hai phiên bản dữ liệu. Khi chạy lệnh PowerShell ở mục 5, mình ghi nhận [điền dòng tổng kết pytest]. Trong `run_time_travel_proof`, mình đối chiếu hai lệnh đọc: `table.read_rows(snapshot_id=pinned["snapshot_id"])` dùng phiên bản đã ghi trong manifest, còn `table.read_rows()` dùng phiên bản hiện tại. [Mã nguồn M1](../../lab/src/template.py#L58)

Để xem trực tiếp kết quả, mình dùng lệnh sau từ thư mục gốc của repo:

```powershell
.\.venv\Scripts\python.exe -c "import sys; sys.path.insert(0, 'lab/src'); from template import run_time_travel_proof; r = run_time_travel_proof(); print(r['snap_v1'], r['historical_cod_text']); print(r['snap_v2'], r['latest_cod_text']); print(r['current_snapshot_after_time_travel'])"
```

Với `CHUNK-COD-01A`, mức phí ở snapshot đã ghim là [điền mức phí cũ], còn ở snapshot mới là [điền mức phí mới]. ID ở dòng cuối là [điền ID và so sánh với ID ở dòng thứ hai]. Hai mức phí cho biết nội dung chính sách đã thay đổi. Việc đối chiếu hai ID cho biết sau lượt đọc lịch sử, bảng đang trỏ tới phiên bản nào.

## 7. Tài liệu tham khảo

- Trình tự triển khai và cách chạy từng milestone. [Hướng dẫn học viên](../../docs/student_guide.md)
- Cách engine quản lý snapshot, dọn file và áp dụng deletion vector. [Mã nguồn engine](../../lab/src/lakehouse_engine.py)
- Điều kiện đánh giá kết quả core và stretch. [Rubric](../../docs/RUBRIC.md)

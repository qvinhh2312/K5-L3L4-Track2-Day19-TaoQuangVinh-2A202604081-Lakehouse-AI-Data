# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Tào Quang Vinh
- MSSV: 2A202604081
- Lớp: L3B
- Repo bài nộp: https://github.com/qvinhh2312/K5-L3L4-Track2-DAY19-TaoQuangVinh-2A202604081-Lakehouse-AI-Data.git
- Commit được nộp: `309eb78` 
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.5; Windows 11 (10.0.26200); numpy 2.0.2; pytest 8.4.2

## 2. Tóm tắt cách làm

Bài làm nằm trong `lab/src/template.py`, hoàn thành M1–M5 và stretch S1. Run manifest ghim snapshot để đọc lại đúng dữ liệu đầu vào cũ. Việc xóa được quan sát qua ba bước: xóa logic, expire snapshot và dọn file mồ côi. Vector chỉ được tính thêm khi khóa `(chunk_hash, model_id, dimension)` chưa tồn tại.

Giới hạn: engine dùng JSON/JSONL để mô phỏng khái niệm Iceberg, không tạo bảng Iceberg hay file Puffin chuẩn. Embedder là test double dựa trên hash, không phải model Qwen, nên vector không mang ý nghĩa ngữ nghĩa.

## 3. Kết quả và bằng chứng

Code: [template.py](../../lab/src/template.py). Log: [pytest-core.txt](../../lab/results/pytest-core.txt) (8 passed, 2 deselected), [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) (2 passed, 8 deselected), [pytest-edge.txt](../../lab/results/pytest-edge.txt) (20 passed). `check_frozen.py` báo FROZEN OK 17/17.

Lệnh kiểm từng milestone: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` (đổi `m1` thành `m2`…`m5`).

### M1 — Time Travel và Run Manifest (commit `06ce628`)

Corpus v1 được nạp thành snapshot 1001, và [run_manifest.json](../../lab/results/run_manifest.json) ghim snapshot này cùng model, dimension 64, prompt và index. Sau khi cập nhật v2, đọc theo snapshot trong manifest cho phí COD 1.5%, còn đọc latest cho 2.0%. Con trỏ hiện tại vẫn ở v2 vì đọc snapshot cũ chỉ là thao tác đọc, không commit metadata mới.

### M2 — Direct Path và Catalog (commit `c56a3eb`)

Đọc trực tiếp qua file metadata được 8 dòng; thử ghi thì bị `PermissionError`. Ghi thêm một chunk qua catalog tạo snapshot mới và bảng có 9 dòng. Direct path không có catalog để commit con trỏ metadata nên chỉ được đọc.

### M3 — Delete-But-Still-There (commit `0f4980a`)

Chunk `CHUNK-RECALL-01` được ghi bằng commit riêng nên nằm trong một data file riêng.

| Bước | Latest | Snapshot trước khi xóa | File vật lý |
|---|---|---|---|
| Xóa logic | không còn | vẫn đọc được chunk | còn |
| `expire_snapshots(keep_last=1)` | không còn | đọc báo `KeyError` | còn |
| `remove_orphan_files()` | không còn | không đọc được | đã xóa |

Như vậy chỉ xóa logic thì chưa đủ để gỡ dữ liệu bị thu hồi khỏi đĩa.

### M4 — Hash-Keyed Incremental Re-Embed (commit `1484692`)

Lần đầu nhúng 8 chunk ở 64d: 8 lần gọi. Với v2 chỉ `CHUNK-COD-01A` và `CHUNK-COD-01B` đổi nội dung: 2 lần gọi. Chuyển sang 128d thì khóa nào cũng mới: 8 lần gọi. Tổng là 8 + 2 + 8 = 18 hàng, vector 64d cũ vẫn được giữ cạnh vector 128d.

### M5 — Partition Pruning (commit `bf524a7`)

Mỗi bưu cục được ghi một commit, tạo 4 data file. Khi lọc `region_prefix='HN'`, `depot_id='HN-CG'`, engine đọc 1 file và bỏ qua 3 file dựa trên partition summary (bucket của `depot_id` và 2 ký tự đầu của `region`). Kết quả là `CHUNK-COD-01A` và `CHUNK-COD-01B`.

### Stretch S1: v2→v3

Bảng được tạo ở v2 với 8 dòng, nâng lên v3, rồi xóa logic `CHUNK-SLA-04B`. Snapshot v2 vẫn đọc được 8 dòng, snapshot v3 đọc được 7 dòng và các dòng đều có `_row_id`. Việc xóa được ghi vào sidecar `puffin/dv-*.json` (tên data file và row ID bị xóa), data file gốc không bị sửa. Đây là JSON mô phỏng deletion vector, không phải Puffin nhị phân.

## 4. Quyết định kỹ thuật

Ở M4, khóa nhận diện vector là `(chunk_hash, model_id, dimension)` thay vì `chunk_id`. Đầu vào là danh sách chunk và các hàng vector đã có; đầu ra là toàn bộ hàng cũ cộng các hàng mới cho khóa chưa có. Nội dung đổi thì hash đổi nên được tính lại, nội dung giữ nguyên thì không tốn lần gọi. Đánh đổi: giữ hàng cũ cho phép cutover giữa hai dimension nhưng tốn thêm dung lượng, và trong production cần chính sách dọn vector không còn dùng, đặc biệt với nội dung bị thu hồi.

## 5. Khó khăn và cách xử lý

Các lần chạy cuối dùng để tạo log không có test lỗi. Điểm cần chú ý là thứ tự ở M3: sau expire, file vẫn còn trên đĩa, nên phải kiểm riêng trước và sau `remove_orphan_files()`.

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí | Trạng thái theo test |
|---|---|
| M1 (25), M2 (10), M3 (25), M4 (25), M5 (15) | test core đạt |
| S1 (+5) | 2 test stretch đạt |

Test đạt không thay cho phần chấm code và vấn đáp của TA.

Sử dụng AI: Claude gợi ý viết code TODO 7 (S1), sửa dòng in trong `main()`, chạy test kiểm tra. Tôi tự chạy `check_frozen.py` và ba lệnh pytest trên máy Windows để tạo các log trong `lab/results`.

## 7. Tài liệu tham khảo

Tài liệu trong repo đề bài: `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/student_guide.md`, `docs/exercises.md` và mã nguồn `lab/src/lakehouse_engine.py`.

# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Đình Minh
- MSSV: 2A202603898
- Lớp: L3
- Repo bài nộp: https://github.com/MinhNGD76/K5-L3L4-Track2-DAY19-NguyenDinhMinh-2A202603898-Lakehouse-AI-Data
- Commit được nộp: code tại `952623a` (M1–S1); log và báo cáo ở commit cuối cùng trên `main` trước hạn nộp.
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.11.3, Windows 10 (10.0.19045), pytest 8.4.2, numpy 2.4.6. Bài chạy bằng Python hệ thống, không dùng venv; numpy khác bản ghim 2.0.2 trong `lab/config/requirements.txt` nhưng toàn bộ test vẫn đạt.

## 2. Tóm tắt cách làm

Toàn bộ code nằm trong `lab/src/template.py`; engine, raw-data và test giữ nguyên (`python lab/tools/check_frozen.py` báo `FROZEN OK: 17/17`). Mỗi drill tạo warehouse riêng trong thư mục được truyền vào (hoặc thư mục tạm), nạp corpus qua hàm phụ `_load_chunks` để gắn `chunk_hash = compute_chunk_hash(text)` cho từng chunk.

- **Run manifest + time travel (M1):** ghi `run_manifest.json` ghim `snapshot_id` cùng model, dimension, prompt và index; sau khi cập nhật v2, đọc lại manifest từ đĩa và đọc đúng snapshot đã ghim.
- **Direct path vs catalog (M2):** đọc metadata theo đường dẫn chỉ cho phép đọc; mọi lần ghi đi qua catalog.
- **Xóa logic/vật lý (M3):** quan sát chunk thu hồi qua ba bước `logical_delete` → `expire_snapshots` → `remove_orphan_files`, kiểm tra bằng `Path.exists()`.
- **Re-embed theo hash (M4):** chỉ gọi embedder khi khóa `(chunk_hash, model_id, dimension)` chưa có, giữ toàn bộ vector cũ.
- **Partition pruning (M5):** mỗi bưu cục một data file, lọc bằng `bucket(4, depot_id)` + `truncate(2, region)`.
- **S1:** nâng bảng v2 → v3 rồi xóa logic để engine tạo sidecar deletion vector.

Đã hoàn thành CP0–CP5 và S1.

**Giới hạn mô phỏng:** engine lưu metadata/manifest/data bằng JSON và JSONL trên filesystem cục bộ, không tạo bảng Iceberg thật để DuckDB/Spark mở được; catalog là file JSON thay bằng `os.replace` kèm khóa cục bộ; sidecar `puffin/dv-*.json` là JSON mô phỏng, không phải file Puffin nhị phân; bucket dùng MD5, không tương thích bucket Iceberg; `DeterministicMrlEmbedder` sinh vector từ hash để đếm số lần gọi, không phải model Qwen và không mang ngữ nghĩa.

## 3. Kết quả và bằng chứng

Code: [`../../lab/src/template.py`](../../lab/src/template.py). Log: [`pytest-core.txt`](../../lab/results/pytest-core.txt) (8 passed), [`pytest-edge.txt`](../../lab/results/pytest-edge.txt) (20 passed), [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (2 passed), tất cả exit code 0, chạy trên code commit `952623a`.

### M1 — Time Travel và Run Manifest

- Commit: `cde8a68`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → 2 passed.
- Manifest thật: [`../../lab/results/run_manifest.json`](../../lab/results/run_manifest.json), tạo bằng lệnh trong hướng dẫn, ghim `snapshot_id = 1001`, `model_id = Qwen3-Embedding-0.6B-LocalZeroKey`, `dimension = 64`, `prompt_version = ops-assistant-v2.3`, `index_version = cosine-mrl64-v1`.
- Quan sát: text `CHUNK-COD-01A` đọc tại snapshot trong manifest chứa **1.5%**, tại latest chứa **2.0%**; `current_snapshot_id` sau khi đọc vẫn bằng `snap_v2`, 8 chunk hash lịch sử được trả về.
- Giải thích: snapshot là một phiên bản bất biến của bảng. Đọc với `snapshot_id` chỉ chọn metadata cũ để đọc, không di chuyển con trỏ snapshot hiện tại — khác với `rollback_to_snapshot`, vốn tạo một commit mới trên catalog. Manifest phải được đọc lại từ đĩa (không dùng biến trong bộ nhớ) để chứng minh có thể dựng lại đầu vào index của một lượt chạy cũ chỉ từ file đã lưu.

### M2 — Direct Path và Catalog

- Commit: `83a1cfc`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` → 1 passed.
- Quan sát: `DirectPathTableReader(table.metadata_path)` đọc được **8** dòng; `write_rows` ném `PermissionError` nên `direct_write_blocked = True`. Qua `catalog.load_table(...)` ghi thêm một chunk minh họa (`CHUNK-EXTRA-99A`, chỉ dùng trong warehouse tạm) → **9** dòng, `snap_after > snap_before`.
- Giải thích: reader theo đường dẫn chỉ biết một file metadata cố định nên không có cách commit an toàn. Catalog giữ con trỏ đến metadata hiện hành và kiểm phiên bản (compare-and-swap) trước khi đổi con trỏ, nên ghi qua catalog mới tạo được snapshot mới mà không ghi đè commit của writer khác.

### M3 — Delete-But-Still-There

- Commit: `6596707`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` → 2 passed.
- `CHUNK-RECALL-01` được nạp trong commit riêng để nằm một mình trong `recall_file`. Kết quả chạy:

| Bước | Latest | Snapshot trước khi xóa | File `recall_file` |
|---|---|---|---|
| `logical_delete` | không còn | vẫn đọc được | còn |
| `expire_snapshots(keep_last=1)` | — | `KeyError` | còn |
| `remove_orphan_files()` | — | — | đã xóa (`data/part-….jsonl`) |

- Giải thích: xóa logic chỉ tạo snapshot mới không chứa dòng đó; snapshot cũ vẫn tham chiếu file gốc. Expire chỉ bỏ snapshot khỏi metadata hiện hành, file vẫn nằm trên đĩa. Chỉ `remove_orphan_files` mới xóa các file không còn snapshot sống nào tham chiếu. Với yêu cầu "xóa vĩnh viễn" của chunk thu hồi pháp lý, phải chạy đủ cả ba bước.

### M4 — Hash-Keyed Incremental Re-Embed

- Commit: `5a8a73a`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` → 2 passed.
- Quan sát: số lần gọi embedder **8** (v1, 64d), **2** (v2, 64d), **8** (v2, 128d); tổng **18** hàng vector; có cả 64d và 128d.
- Giải thích: v2 chỉ đổi nội dung `CHUNK-COD-01A` và `CHUNK-COD-01B` (tài liệu POL-COD-01) nên chỉ 2 hash mới, 6 chunk còn lại tái dùng vector. Khi chuyển 128d, khóa có `dimension` khác nên cả 8 chunk được nhúng lại. Kết quả bắt đầu từ `list(existing_embeddings)`, nên vector 64d cũ vẫn còn để phục vụ index cũ trong lúc chuyển đổi và để quay lại khi cần.

### M5 — Partition Pruning

- Commit: `f2aa57a`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` → 1 passed.
- Quan sát: plan có **4** file, đọc **1**, bỏ qua **3**; trả về `CHUNK-COD-01A`, `CHUNK-COD-01B`.
- Giải thích theo bucket thực tế (`bucket_transform(depot_id, 4)`): HN-CG → 1, HN-DD → 0, SG-Q1 → 0, DN-HC → 3. Tiền tố region `HN` loại file SG-Q1 và DN-HC; bucket 1 loại tiếp HN-DD. Nếu chỉ lọc theo region thì phải đọc 2 file. SG-Q1 và HN-DD cùng bucket 0, cho thấy bucket chỉ giúp loại file chắc chắn không khớp, không đảm bảo mỗi bucket một giá trị — engine vẫn lọc lại từng dòng trong file được đọc.

### Stretch S1: v2→v3 (tùy chọn, +5)

- Commit: `952623a`. Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` → 2 passed ([log](../../lab/results/pytest-stretch.txt)).
- Quan sát: `format_version` sau nâng cấp là **3**; `snap_v2` đọc **8** dòng, `snap_v3` đọc **7** dòng (đã xóa `CHUNK-SLA-04B`); mọi dòng ở v3 có `_row_id`; trên đĩa có file `puffin/dv-*.json`.
- Giải thích: ở v3, xóa không ghi lại data file mà ghi danh sách `_row_id` bị xóa vào sidecar; lúc đọc engine bỏ các row ID đó. Snapshot v2 cũ vẫn đọc đủ 8 dòng sau khi nâng cấp. Sidecar là JSON mô phỏng vai trò deletion vector, không phải Puffin chuẩn.

## 4. Quyết định kỹ thuật

**Giữ vector cũ và dùng khóa gồm cả `model_id` và `dimension` trong M4.**

- Đầu vào: danh sách chunk (có `chunk_hash`), danh sách vector đã có, model và dimension đích. Đầu ra: danh sách vector cũ cộng các hàng mới cho khóa chưa tồn tại.
- Nếu khóa chỉ là `chunk_hash`, lượt chuyển 128d sẽ bỏ qua toàn bộ chunk và không có vector 128d (0 lần gọi thay vì 8). Nếu trả về danh sách rỗng rồi chỉ thêm hàng mới, vector 64d bị mất, index cũ không phục vụ được trong lúc chuyển đổi và không thể quay lại.
- Đánh đổi: lưu song song hai bộ vector tốn gấp đôi dung lượng trong giai đoạn chuyển đổi; production cần bước dọn vector của cấu hình cũ sau khi cutover xong. Trong production, embedder là model thật (gọi tốn chi phí), nên tiết kiệm 6/8 lần gọi ở bước incremental là lợi ích chính; trong lab, embedder là hàm hash nên chỉ đếm được số lần gọi, không đo được chất lượng truy hồi.

## 5. Khó khăn và cách xử lý

- **M5 — `explain_pruning` không trả về `chunk_id`:** engine trả về `matched_rows` (dòng đầy đủ), trong khi test cần `matched_chunk_ids` đã sắp xếp. Xử lý: `sorted(r["chunk_id"] for r in plan["matched_rows"])`; kiểm lại bằng test M5.
- **Phiên bản numpy khác bản ghim:** máy dùng numpy 2.4.6 thay vì 2.0.2. Kiểm lại bằng cách chạy toàn bộ autograder, edge và FROZEN — đều đạt; ghi rõ ở mục 1.
- **Encoding log trên PowerShell 5.1:** `Tee-Object` có thể ghi UTF-16. Kiểm bằng `file lab/results/pytest-*.txt` → UTF-8 có BOM, đọc được trên GitHub, không cần chạy lại.
- **`create_table` báo lỗi nếu bảng đã tồn tại:** mỗi drill dùng thư mục warehouse riêng (test truyền `tmp_path` mới), nên chạy lại không bị xung đột.

## 6. Tự đánh giá và sử dụng AI

| CP | Điểm tối đa | Tự đánh giá |
|---|---:|---|
| M1 | 25 | Đạt: 2/2 test, manifest thật trong `lab/results` |
| M2 | 10 | Đạt: 1/1 test |
| M3 | 25 | Đạt: 2/2 test |
| M4 | 25 | Đạt: 2/2 test |
| M5 | 15 | Đạt: 1/1 test |
| S1 | +5 | Đạt: 2/2 test stretch |

Điều kiện bắt buộc M1, M3, M4 đều đạt. Hạn chế: chạy bằng Python hệ thống với numpy 2.4.6 thay vì môi trường ghim phiên bản.

**Sử dụng AI:** dùng Claude Code (Anthropic) trong VS Code để đọc repo và lập kế hoạch, viết code cho TODO 1–7 trong `template.py`, chạy test, lưu log, và **soạn bản nháp báo cáo này**. Các số liệu trong báo cáo lấy từ lần chạy thật (log trong `lab/results`, output của các hàm drill), không lấy từ số mẫu của đề. Tôi đã kiểm tra lại bằng: `python lab/tools/check_frozen.py`, ba lệnh pytest đã lưu log, và đọc lại code từng milestone.

## 7. Tài liệu tham khảo

- Tài liệu trong repo: `docs/student_guide.md`, `docs/exercises.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/references/README.md`, `docs/references/duckdb/iceberg_duckdb_reference.sql`.
- Code engine được cấp: `lab/src/lakehouse_engine.py`.
- Không dùng nguồn bên ngoài khác.

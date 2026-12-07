# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Hoa Thanh Tùng · MSSV: 2A202603519 · Mã học viên (`--team`): `2A202603519`

Máy đo dùng Intel Xeon E5-2682 v4 @ 2,50 GHz, 16 lõi vật lý, 32 bộ xử lý logic, RAM 32 GiB và Windows 10 Pro. Lab dùng `compose.yaml`, ghim PostgreSQL vào CPU 0–3.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## CP0 — kiểm tra dữ liệu chi nhánh

Bộ sinh tạo 200.000 giao dịch. Tỷ lệ gian lận là 0,297% so với 0,296% trong tập PaySim tham chiếu. Khoảng cách KS giữa hai phân phối log(1 + số tiền) là 0,0053 cho giao dịch hợp lệ và 0,0324 cho giao dịch gian lận. Theo chỉ số này, bộ sinh tái hiện phân phối số tiền của nhóm hợp lệ sát hơn. [Đầu ra của `bank-prepare`, mục `branch.rows` và `branch.fidelity`](../results/bank-prepare.json)

## Phần A: ngân sách SLO

**A1. Ngân sách thiết kế cho một lượt phê duyệt**

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và cổng dịch vụ | 20 | Nhận yêu cầu và trả quyết định cho bên gọi |
| Lấy dữ liệu và tạo đặc trưng | 15 | Đọc trạng thái tài khoản tại thời điểm phê duyệt |
| Tra vector | 25 | Tìm giao dịch tương tự để bổ sung tín hiệu gian lận |
| Luật nghiệp vụ và mô hình | 20 | Kết hợp tín hiệu, chấm điểm và quyết định |
| Ghi quyết định | 10 | Ghi kết quả để đối soát |
| Dự phòng | 10 | Hấp thụ dao động ở hàng đợi và giữa các dịch vụ |
| **Tổng** | **100** | |

Các khoản còn lại chiếm 75 ms, để lại 25 ms cho bước tra vector. SLO p99 ≤ 25 ms yêu cầu ít nhất 99% lượt tra hoàn tất trong ngân sách này. Một số ít truy vấn rất chậm vẫn có thể kéo dài thời gian chờ duyệt thẻ dù độ trễ trung bình thấp. Các khoản trên là ngân sách đề xuất. Cần đo p99 toàn luồng để kiểm chứng vì phân vị của các bước không cộng trực tiếp được.

**A2. Tra cứu chính xác trên PaySim.** Với 1 client và khoảng 70.000 giao dịch trong bộ nhớ, truy vấn top-10 có p50 **22,529 ms** và p99 **37,726 ms**. Quét toàn bảng đã vượt ngân sách p99 ngay ở quy mô đang đo. Nếu giữ phần cứng và cách truy vấn, cần chuyển sang ANN hoặc giảm chi phí quét để đạt SLO. Giả sử độ trễ tăng tuyến tính theo số dòng, ngưỡng 25 ms rơi vào khoảng **46.000 dòng** (70.000 × 25 / 37,726). Đây là ngoại suy từ một điểm đo ở tải đơn. Chi phí cố định và tỷ lệ dữ liệu nằm trong cache có thể làm ngưỡng thực tế thay đổi. [Số đo PaySim, dòng `index=none, setting=exact`](../results/fraud.csv)

**A3. Tải đồng thời trên Cohere.** Với `pg-hnsw` và `ef_search=40`, đường cong có đầu gối ở khoảng **8 client**. Từ 4 lên 8 client, thông lượng tăng từ 1.202,7 lên 1.888,3 QPS. Tăng tiếp lên 16 client chỉ đạt 1.812,5 QPS, trong khi p99 tăng từ 9,61 lên 21,29 ms. Mức 32 client là điểm đo đầu tiên vượt SLO, với p99 38,13 ms. Cả bảy mức tải đều ghi nhận 0 lỗi. [Các dòng `conc=1…64`](../results/ramp.csv) · [Đồ thị QPS và p99 theo tải](../results/ramp.png)

Kiểm định luật Little bằng **độ trễ trung bình** tính theo giây. Trước đầu gối, 1.202,7 × 0,00333 ≈ 4,00 truy vấn đang xử lý, khớp 4 client. Tại đầu gối, 1.888,3 × 0,00424 ≈ 8,01, khớp 8 client của bộ phát tải vòng kín. [Các dòng `conc=4,8`](../results/ramp.csv)

Giả sử mỗi giao dịch tra vector một lần, tải chia đều và các replica có tài nguyên độc lập như máy đo. Lấy điểm 8 client có p99 9,61 ms, số replica ước tính cho 2.000 TPS là **⌈2.000 / 1.888,3⌉ = 2**, tương ứng khoảng 1.000 truy vấn/s mỗi replica. Đây là ước lượng cho tải đọc từ một replica trên Cohere. Cần đo toàn hệ thống để xác nhận p99 khi có cân bằng tải và lưu lượng giao dịch thực. [Điểm vận hành `conc=8`](../results/ramp.csv)

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_

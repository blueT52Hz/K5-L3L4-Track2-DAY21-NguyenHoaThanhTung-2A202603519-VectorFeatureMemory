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

**B1. Chi phí đạt recall@10 ≥ 0,90 trên Cohere.** Mỗi dòng chọn mức tìm kiếm nhỏ nhất đã đo vượt ngưỡng. Recall dùng bộ láng giềng chính xác làm chuẩn. QPS được đo với 8 client vòng kín. [Số đo theo engine và tham số](../results/sweep.csv) · [Đường cong recall–QPS](../results/pareto.png)

| Engine | Tham số build | Build (s) | Đĩa (MiB) | RAM container (MiB) | Tham số tìm kiếm | Recall@10 | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| PostgreSQL HNSW | m=16, ef_construction=64 | 103,6 | 371,1 | 882,9 | ef_search=20 | 0,9072 | 2.699,4 |
| PostgreSQL HNSW halfvec | m=16, ef_construction=64 | 107,4 | 185,6 | 934,4 | ef_search=20 | 0,9022 | 2.389,0 |
| VectorChord IVF + RaBitQ | lists=300, build_threads=4 | 20,9 | 394,4 | 910,0 | probes=10, epsilon=1,9 | 0,9015 | 1.607,4 |
| Qdrant HNSW INT8 | m=16, ef_construct=64, quantile=0,99 | 12,1 | 755,0 | 824,9 | ef=64, rescore=1, oversampling=2 | 0,9510 | 2.644,5 (đo lại) |
| Qdrant HNSW binary | m=16, ef_construct=64, một bit/tọa độ | 7,1 | 884,0 | 887,6 | ef=64, rescore=1, oversampling=16 | 0,9395 | 2.539,8 (đo lại) |

VectorChord build nhanh hơn HNSW khoảng **4,96 lần** (103,6 / 20,9). Tại hai điểm đầu đạt ngưỡng recall, thông lượng của VectorChord thấp hơn khoảng 40,5% và chỉ mục lớn hơn 23,3 MiB. Tăng số cụm được dò giúp VectorChord tìm thêm láng giềng nhưng tốn thêm thời gian cho mỗi truy vấn. [Các dòng `ef_search=20` và `probes=10`](../results/sweep.csv)

Với cùng cấu trúc HNSW, halfvec giảm dung lượng chỉ mục từ 371,1 xuống 185,6 MiB, tiết kiệm **50,0%**. Mỗi tọa độ chiếm 2 byte nên một trang nhớ chứa được nhiều vector hơn, có thể giảm số lần đọc bộ nhớ. Tại ef_search=20 trên máy này, halfvec đạt 2.389,0 QPS so với 2.699,4 QPS của float32. Lợi ích quan sát được ở điểm này là dung lượng. Bảng gốc vẫn lưu vector float32; RAM container còn bao gồm bảng và cache. [Các dòng `pg-halfvec` và `pg-hnsw`, ef_search=20](../results/sweep.csv)

PostgreSQL báo riêng dung lượng chỉ mục. Qdrant báo dung lượng toàn collection, gồm cả vector gốc dùng để chấm điểm lại. RAM là mức dùng của cả container. Với Qdrant INT8, 12,1 s là thời gian chờ optimizer sau khi nạp, ngoài 10,9 s nạp dữ liệu. [Kết quả sweep](../results/sweep.csv) · [Trạng thái sau build INT8](../results/cp2-build-baseline-20261207-211722.json)

Với Qdrant binary, giữ ef=64 và tăng oversampling từ 2 lên 8, 16 và 32 nâng recall từ 0,6534 lên lần lượt 0,8732, 0,9395 và 0,9751. Chấm lại nhiều ứng viên hơn bằng vector gốc bù được một phần sai lệch khi lượng tử hóa mỗi tọa độ thành một bit. [Các dòng `qd-binary`, ef=64](../results/sweep.csv)

**Lưu ý khi đọc biểu đồ.** Các điểm Qdrant trong sweep ghi `errors=8` ở pha tải. Recall được đo ở pha truy vấn tuần tự riêng. Bảng dùng QPS đo lại bằng hàm phát tải của lab với cùng 8 client và cửa sổ đo 8 giây. INT8 đạt **2.644,5 QPS, 0 lỗi** với thời gian chuẩn bị mặc định 3 giây; binary đạt **2.539,8 QPS, 0 lỗi** với 15 giây chuẩn bị. Biểu đồ vẫn dùng QPS gốc trong CSV. CSV chỉ lưu số lỗi nên chưa xác định được nguyên nhân của từng lỗi. [Đo lại INT8](../results/qd-int8-startup-20261207-211113.json) · [Đo lại binary](../results/cp2-binary-load-20261207-213150.json)

**B1b. FAISS IVF-PQ trên Cohere.** Chia 95.000 vector thành 300 cụm IVF, mỗi mã con dùng 8 bit. Bảng cho biết recall@10 khi tăng số cụm được dò. FAISS 1.16.0 chạy trong tiến trình Python trên Linux vì bản Windows cùng phiên bản thiếu hỗ trợ đọc chỉ mục bằng `mmap` của lab. QPS của FAISS chỉ phản ánh truy vấn nội bộ, còn phép đo PostgreSQL và Qdrant bao gồm giao tiếp với dịch vụ. [Các dòng `engine=faiss-ivfpq`, tách theo `build` và `params`](../results/sweep.csv)

| Mã mỗi vector | Refine | 8 cụm | 32 cụm | 64 cụm | Toàn bộ 300 cụm |
|---|---:|---:|---:|---:|---:|
| 48 byte | 1 | 0,4542 | 0,4650 | 0,4654 | 0,4655 |
| 48 byte | 4 | 0,7268 | 0,7617 | 0,7641 | 0,7643 |
| 96 byte | 1 | 0,5835 | 0,6083 | 0,6107 | 0,6119 |
| 96 byte | 4 | 0,8313 | 0,8994 | **0,9084** | 0,9113 |

Các điểm FAISS trên biểu đồ cũng có cờ lỗi ở pha tải. Đo lại mã 96 byte tại 64 cụm với 8 client, cửa sổ đo 8 giây và 20 giây chuẩn bị cho kết quả 0 lỗi ở cả hai lượt. Khi chuyển từ refine=1 sang refine=4, thông lượng đo được từ 816,5 xuống 804,0 QPS, còn recall tăng từ 0,6107 lên 0,9084. Mỗi chế độ có một lượt kiểm tra thông lượng, nên chênh lệch QPS nhỏ này chỉ mô tả hai lượt đo. [Hai lượt FAISS đối chứng](../results/cp2-pq96-load-20261207-143248.json)

Ở `refine=1`, khi dò đủ 300 cụm, IVF đã bao phủ toàn bộ dữ liệu. Recall vẫn dừng ở 0,4655 hoặc 0,6119 vì thứ hạng gần đúng theo mã PQ có thể loại láng giềng thật khỏi top-10. Với `refine=4`, bộ tìm kiếm giữ 40 ứng viên cho k=10, đọc vector gốc và chấm lại. Mã 96 byte vượt recall 0,90 từ mức 64 cụm trong các điểm đã đo. Rerank chỉ có thể phục hồi hàng xóm còn nằm trong danh sách ứng viên. [Đối chiếu `nprobe=64,300`](../results/sweep.csv)

Mỗi vector float32 gốc chiếm 3.072 byte. Mã PQ 48 và 96 byte nhỏ hơn tương ứng 64 và 32 lần; phần chỉ mục gồm mã, ID và tâm cụm ước tính 6,0 và 10,3 MiB. Cả hai cấu hình đều cần **278,3 MiB** cho vector gốc để rerank, và file đầy đủ lần lượt là 285,0 và 289,4 MiB. Lab tạo sẵn phần rerank ngay khi build, kể cả khi truy vấn với `refine=1`. Khoản tiết kiệm nằm ở lượng dữ liệu phải đọc khi quét ứng viên; tổng dung lượng lưu trữ vẫn bao gồm vector gốc. [Build mã 48 byte](../results/cp2-pq48-build-20261207-212617.json) · [Build mã 96 byte, mục `faiss.metrics`](../results/state.json)

IVF-PQ và VectorChord đều chọn cụm trước khi xét ứng viên. PQ chia phần dư của vector thành các đoạn và tra bảng khoảng cách tới từ mã của từng đoạn. VectorChord ước lượng khoảng cách bằng mã RaBitQ. Qdrant INT8 lượng tử hóa từng tọa độ và dùng đồ thị HNSW để tìm ứng viên. Cả ba đều có thể dành phép tính chính xác hơn cho danh sách rút gọn; các núm điều chỉnh lần lượt là `nprobe/refine`, `probes/epsilon` và `ef/oversampling/rescore`. [Các cấu hình đã đo](../results/sweep.csv)

**B2. Độ lặp lại.** Giữ nguyên chỉ mục `pg-hnsw`, tập truy vấn, 8 client và `ef_search=80`. Ba lượt chạy lại lần lượt đạt 1.227,5, 1.206,9 và 1.204,1 QPS, cùng recall@10 bằng 0,9774. Biên độ là 23,4 QPS, khoảng 1,93% so với trung bình ba lượt. Ở mức tải này, chênh lệch cỡ 2% có thể nằm trong dao động giữa các lần chạy. Để kết luận một cấu hình nhanh hơn, cần đo lặp cả hai tại recall tương đương và thấy mức chênh vượt dao động một cách nhất quán. [Ba dòng chạy lại sau lượt sweep đầu, `pg-hnsw/ef_search=80`](../results/sweep.csv)

**B3. Chất lượng truy hồi và phát hiện gian lận trên PaySim.** Các điểm tiêu biểu dưới đây dùng k=10 và 1 client. Bảng lấy lần build đầu của mỗi cấu hình HNSW; B3b đối chiếu cả hai lần build. [Toàn bộ các mức tìm kiếm, cột `build` và `setting`](../results/fraud.csv)

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | quét toàn bảng | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 37,726 |
| HNSW | m=16, ef_construction=64, ef_search=5 | 0,4751 | 0,5006 | 0,8564 | 0,9646 | 2,348 |
| HNSW | m=16, ef_construction=64, ef_search=40 | 0,9594 | 1,0000 | 0,8749 | 0,9775 | 2,699 |
| HNSW | m=4, ef_construction=16, ef_search=5 | 0,4585 | 0,5006 | 0,8665 | 0,9621 | 2,303 |
| HNSW | m=4, ef_construction=16, ef_search=40 | 0,9003 | 1,0000 | 0,8842 | 0,9765 | 2,418 |
| IVFFlat | lists=265, probes=1 | 0,8815 | 1,0000 | 0,8875 | 0,9779 | 2,709 |
| IVFFlat | lists=265, probes=4 | 0,9990 | 1,0000 | 0,8913 | 0,9795 | 3,641 |

- **B3a. Kết quả thiếu hàng xóm.** Với HNSW `m=16, ef_search=5`, fill bằng 0,50 ở k=10. Giới hạn tập ứng viên ở 5 khiến truy vấn chỉ trả trung bình 5 hàng xóm. SQL vẫn thành công vì `LIMIT 10` chỉ quy định số dòng tối đa. Trong vận hành, theo dõi cả tỷ lệ truy vấn trả dưới k dòng và phân phối số hàng xóm thực nhận theo cấu hình. Chỉ đếm exception sẽ bỏ sót các truy vấn thiếu kết quả. [PaySim, dòng `m=16,ef_construction=64 / hnsw.ef_search=5`](../results/fraud.csv)
- **B3b. Recall và khả năng bắt gian lận.** Exact có recall 1,0000 và catch@1% 0,8915. Qua hai lần build HNSW dày (m=16, ef_construction=64), thu hẹp ef_search xuống 5 làm recall giảm **50,87–52,49 điểm phần trăm** so với exact, nhưng catch chỉ giảm **1,01–3,51 điểm**. Với đồ thị thưa (m=4, ef_construction=16) và ef_search=40, fill vẫn bằng 1; recall giảm **9,97–12,90 điểm**, còn catch giảm **0,73–1,35 điểm**. Ở cùng ef_search=40, cả hai lượt build đồ thị thưa đều cho recall thấp hơn đồ thị dày; khoảng catch của hai cấu hình chồng lấn. Riêng m=16, ef_search=5, catch đã dao động 2,50 điểm giữa hai lần build. Hai lượt đủ để thấy recall và catch biến động khác nhau, nhưng chưa đủ để xếp hạng catch khi chênh lệch nhỏ. [Các dòng HNSW có `ef_search=5,40` và dòng exact](../results/fraud.csv)

  Điểm gian lận dùng nhãn của hàng xóm với trọng số nghịch đảo khoảng cách. Bỏ lỡ một số hàng xóm xa có thể làm recall giảm mạnh mà điểm gian lận ít đổi nếu các hàng xóm gần nhất vẫn mang cùng nhãn. Nên giám sát cả catch tại ngân sách 1% cảnh báo nhầm để bảo vệ mục tiêu nghiệp vụ và recall@10 để phát hiện chất lượng truy hồi suy giảm sớm.
- **B3c. Chi phí ở quy mô lớn.** Trên 70.119 giao dịch, exact có p99 37,726 ms, vượt ngân sách 25 ms. HNSW m=16, ef_search=40 đạt 2,521–2,699 ms qua hai lần build, với catch@1% từ 0,8749 đến 0,8864. ANN tạo dư địa về độ trễ với chi phí duy trì chỉ mục và khả năng bỏ sót hàng xóm. Nếu thời gian quét tăng tuyến tính theo số dòng, 100 triệu giao dịch cho ước lượng 37,726 ms × 100.000.000 / 70.119 ≈ **54 giây** mỗi truy vấn. Đây là phép ngoại suy để thấy quy mô chi phí; kích thước cache, I/O và cách phân mảnh có thể làm kết quả thực tế khác đi. [Các dòng `index=none` và `m=16, ef_search=40`](../results/fraud.csv)
- **B3d. Độ trôi theo tuần.** Tỷ lệ gian lận trong các giao dịch TRANSFER và CASH_OUT tăng từ 0,225% ở tuần 0 lên 2,815% ở tuần 4, dù có giảm ở tuần 1. Tỷ lệ nền thay đổi chưa đủ để kết luận catch giảm. Nếu thủ đoạn mới tạo ra các giao dịch ở xa những ca gian lận đã lưu, điểm kNN có thể thấp và hệ thống sẽ bỏ sót chúng. Cần theo dõi catch tại cùng ngân sách 1% cảnh báo nhầm theo từng tuần. SLO độ tươi của lab yêu cầu p99 thời gian từ lúc đến hạn ghi đến khi có thể tra cứu không quá 2 giây, giúp đưa ca vừa xác nhận vào bộ nhớ sớm. Thời gian chờ xác nhận nhãn vẫn cần theo dõi riêng. [Thống kê `paysim.fraud_rate_by_week`](../results/bank-prepare.json)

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

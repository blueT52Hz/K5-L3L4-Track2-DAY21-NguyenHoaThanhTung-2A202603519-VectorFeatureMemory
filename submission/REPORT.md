# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Hoa Thanh Tùng · MSSV: 2A202603519 · Mã học viên (`--team`): `2A202603519`

Máy đo dùng Intel Xeon E5-2682 v4 @ 2,50 GHz, 16 lõi vật lý, 32 bộ xử lý logic, RAM 32 GiB và Windows 10 Pro. Lab dùng `compose.yaml`, ghim PostgreSQL vào CPU 0-3.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3-5 trang, memo Phần E tối đa 1 trang.

## CP0 - kiểm tra dữ liệu chi nhánh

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

**B1. Chi phí đạt recall@10 ≥ 0,90 trên Cohere.** Mỗi dòng chọn mức tìm kiếm nhỏ nhất đã đo vượt ngưỡng. Recall dùng bộ láng giềng chính xác làm chuẩn. QPS được đo với 8 client vòng kín. [Số đo theo engine và tham số](../results/sweep.csv) · [Đường cong recall-QPS](../results/pareto.png)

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
- **B3b. Recall và khả năng bắt gian lận.** Exact có recall 1,0000 và catch@1% 0,8915. Qua hai lần build HNSW dày (m=16, ef_construction=64), thu hẹp ef_search xuống 5 làm recall giảm **50,87-52,49 điểm phần trăm** so với exact, nhưng catch chỉ giảm **1,01-3,51 điểm**. Với đồ thị thưa (m=4, ef_construction=16) và ef_search=40, fill vẫn bằng 1; recall giảm **9,97-12,90 điểm**, còn catch giảm **0,73-1,35 điểm**. Ở cùng ef_search=40, cả hai lượt build đồ thị thưa đều cho recall thấp hơn đồ thị dày; khoảng catch của hai cấu hình chồng lấn. Riêng m=16, ef_search=5, catch đã dao động 2,50 điểm giữa hai lần build. Hai lượt đủ để thấy recall và catch biến động khác nhau, nhưng chưa đủ để xếp hạng catch khi chênh lệch nhỏ. [Các dòng HNSW có `ef_search=5,40` và dòng exact](../results/fraud.csv)

  Điểm gian lận dùng nhãn của hàng xóm với trọng số nghịch đảo khoảng cách. Bỏ lỡ một số hàng xóm xa có thể làm recall giảm mạnh mà điểm gian lận ít đổi nếu các hàng xóm gần nhất vẫn mang cùng nhãn. Nên giám sát cả catch tại ngân sách 1% cảnh báo nhầm để bảo vệ mục tiêu nghiệp vụ và recall@10 để phát hiện chất lượng truy hồi suy giảm sớm.
- **B3c. Chi phí ở quy mô lớn.** Trên 70.119 giao dịch, exact có p99 37,726 ms, vượt ngân sách 25 ms. HNSW m=16, ef_search=40 đạt 2,521-2,699 ms qua hai lần build, với catch@1% từ 0,8749 đến 0,8864. ANN tạo dư địa về độ trễ với chi phí duy trì chỉ mục và khả năng bỏ sót hàng xóm. Nếu thời gian quét tăng tuyến tính theo số dòng, 100 triệu giao dịch cho ước lượng 37,726 ms × 100.000.000 / 70.119 ≈ **54 giây** mỗi truy vấn. Đây là phép ngoại suy để thấy quy mô chi phí; kích thước cache, I/O và cách phân mảnh có thể làm kết quả thực tế khác đi. [Các dòng `index=none` và `m=16, ef_search=40`](../results/fraud.csv)
- **B3d. Độ trôi theo tuần.** Tỷ lệ gian lận trong các giao dịch TRANSFER và CASH_OUT tăng từ 0,225% ở tuần 0 lên 2,815% ở tuần 4, dù có giảm ở tuần 1. Tỷ lệ nền thay đổi chưa đủ để kết luận catch giảm. Nếu thủ đoạn mới tạo ra các giao dịch ở xa những ca gian lận đã lưu, điểm kNN có thể thấp và hệ thống sẽ bỏ sót chúng. Cần theo dõi catch tại cùng ngân sách 1% cảnh báo nhầm theo từng tuần. SLO độ tươi của lab yêu cầu p99 thời gian từ lúc đến hạn ghi đến khi có thể tra cứu không quá 2 giây, giúp đưa ca vừa xác nhận vào bộ nhớ sớm. Thời gian chờ xác nhận nhãn vẫn cần theo dõi riêng. [Thống kê `paysim.fraud_rate_by_week`](../results/bank-prepare.json)

## Phần C: lọc theo chi nhánh và RLS

Mỗi dòng đo 300 truy vấn ở 1 client trên tập 180.000 giao dịch, k=10 và ef_search=40. Chi nhánh 1, 18 và 95 lần lượt chiếm 9,78%, 1,04% và 0,20%. Phép đo dùng các hàm truy vấn và tính chỉ số của lab với chính sách RLS đã thiết lập và kiểm tra trước. [Số đo gốc theo chi nhánh và chế độ](../results/branch.csv)

| Chi nhánh | Chế độ | Fill | Recall@10 | p99 (ms) | Dòng ngoài chi nhánh | Đường truy vấn |
|---|---|---:|---:|---:|---:|---|
| 1 | post-filter | 0,389 | 0,3707 | 3,302 | 0 | HNSW index scan |
| 1 | iterative-strict | 1,0 | 0,9273 | 3,678 | 0 | HNSW index scan |
| 1 | iterative-relaxed | 1,0 | 0,9367 | 4,04 | 0 | HNSW index scan |
| 1 | exact-btree | 1,0 | 1,0 | 26,665 | 0 | btree bitmap + sort |
| 1 | rls | 0,389 | 0,3707 | 9,878 | 0 | HNSW index scan |
| 1 | rls-iterative | 1,0 | 0,9273 | 13,273 | 0 | HNSW index scan |
| 1 | qdrant | 1,0 | 0,9967 | 8,696 | 0 | qdrant filtered HNSW |
| 18 | post-filter | 0,045 | 0,0443 | 2,96 | 0 | HNSW index scan |
| 18 | iterative-strict | 1,0 | 0,91 | 26,444 | 0 | HNSW index scan |
| 18 | iterative-relaxed | 1,0 | 0,948 | 13,437 | 0 | HNSW index scan |
| 18 | exact-btree | 1,0 | 1,0 | 7,242 | 0 | btree bitmap + sort |
| 18 | rls | 0,045 | 0,0443 | 9,717 | 0 | HNSW index scan |
| 18 | rls-iterative | 1,0 | 0,91 | 32,725 | 0 | HNSW index scan |
| 18 | qdrant | 1,0 | 1,0 | 6,145 | 0 | qdrant payload-index scan (exact) |
| 95 | post-filter | 1,0 | 1,0 | 3,113 | 0 | btree bitmap + sort |
| 95 | iterative-strict | 1,0 | 1,0 | 2,84 | 0 | btree bitmap + sort |
| 95 | iterative-relaxed | 1,0 | 1,0 | 3,272 | 0 | btree bitmap + sort |
| 95 | exact-btree | 1,0 | 1,0 | 2,823 | 0 | btree bitmap + sort |
| 95 | rls | 1,0 | 1,0 | 9,881 | 0 | btree bitmap + sort |
| 95 | rls-iterative | 1,0 | 1,0 | 9,999 | 0 | btree bitmap + sort |
| 95 | qdrant | 1,0 | 1,0 | 6,078 | 0 | qdrant payload-index scan (exact) |

- **C1. Lọc sau HNSW.** Nếu tỷ lệ chi nhánh trong tập ứng viên gần với tỷ lệ toàn bảng, số kết quả kỳ vọng là 40 × tỷ lệ chi nhánh, còn fill xấp xỉ số đó chia 10 (tối đa 1). Với ba chi nhánh, fill dự kiến lần lượt khoảng 0,391, 0,041 và 0,008. Fill thực đo của cả post-filter và RLS lần lượt là 0,389, 0,045 và 1,000. Chi nhánh 95 dùng B-tree nên giả định lọc sau HNSW không áp dụng. Ở chi nhánh 18, màn hình thường trống: trung bình chỉ 0,45 kết quả mỗi truy vấn. Kiểm tra số dòng ngoài chi nhánh phát hiện vi phạm cách ly; cần đo thêm fill và recall để phát hiện danh sách thiếu. [Các dòng post-filter và rls](../results/branch.csv)
- **C2. Chọn đường truy vấn.** Với 358 dòng của chi nhánh 95, PostgreSQL lọc theo B-tree rồi tính khoảng cách và sắp xếp toàn bộ tập đã lọc, nên recall đạt 1,000. Với 17.605 dòng của chi nhánh 1, exact-btree vẫn đạt recall 1,000 nhưng p99 lên 26,665 ms, vượt ngân sách 25 ms. Trên máy này, ưu tiên exact cho tập lọc cỡ vài trăm đến khoảng hai nghìn dòng; với tập lớn, dùng HNSW quét lặp nếu fill, recall và p99 cùng đạt mục tiêu. Đây là quy tắc cho dữ liệu đã đo; cần hiệu chỉnh theo số dòng khớp thực tế. [Các dòng exact-btree, iterative-strict và rls-iterative](../results/branch.csv)
- **C3. Thứ tự kết quả.** Ở chi nhánh 18, cả strict và relaxed đều nâng fill lên 1,000. Strict cho recall 0,9100, relaxed đạt 0,9480 trong lượt này. Đánh đổi: strict đảm bảo kết quả trả ra đúng thứ tự khoảng cách tăng dần, nhưng dừng sớm hơn nên recall thấp hơn một chút; relaxed tiếp tục quét để tìm thêm ứng viên và đạt recall cao hơn, nhưng thứ tự trả ra có thể lệch (ứng viên gần hơn có thể đứng sau ứng viên xa hơn). Vì vậy bản relaxed bắt buộc phải sắp lại theo khoảng cách ở truy vấn ngoài (CTE `MATERIALIZED` rồi `ORDER BY` lại). Nếu quên bước này, danh sách vẫn đủ 10 dòng và không báo lỗi nhưng sai thứ tự gần nhất, nên giao dịch viên có thể thấy giao dịch giống nhất ở vị trí thấp hoặc bị cắt khỏi top đầu. Bước sắp lại chỉ đổi thứ tự những ứng viên đã tìm thấy, không tìm thêm ứng viên. Số p99 trong bảng chỉ là một lượt đo (ví dụ chi nhánh 18: strict 26,444 ms, relaxed 13,437 ms), chưa chạy lặp nên chưa đủ để xếp hạng hai chế độ theo tốc độ; chênh lệch recall (0,9100 so với 0,9480) cũng chỉ là một lượt. [Các dòng iterative-strict và iterative-relaxed](../results/branch.csv)
- **C4. Kiểm tra cách ly.** Kết quả của bộ tám phép thử `python lab.py leak` (cả 8 đều khớp kỳ vọng của đề). Tổng 180.000 dòng, chi nhánh của `analyst` có 1.864 dòng. Các phép thử 3, 4, 6, 8 cố ý tạo rò rỉ nên `foreign_rows` > 0 là đúng thiết kế; các phép thử 1, 2, 5, 7 là đường an toàn hoặc bản sửa và phải bằng 0. [Kết quả `leak`](../results/leak-20261207-220825.json)

| # | phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---|---:|---:|---|
| 1 | analyst + `SET LOCAL` chi nhánh | 1.864 | 0 | Đường an toàn: chỉ thấy chi nhánh của mình |
| 2 | analyst, quên đặt chi nhánh | 0 | 0 | Fail-closed: thiếu ngữ cảnh thì 0 dòng |
| 3 | Pool: request trước `SET` ở phạm vi session, request sau quên đặt | 17.605 | 17.605 | Rò chéo chi nhánh: ngữ cảnh của request trước còn trên kết nối |
| 4 | View của superuser (`security_invoker=false`) | 180.000 | 178.136 | View chạy bằng quyền owner nên bỏ qua RLS |
| 5 | View `security_invoker=true` | 1.864 | 0 | Bản sửa: view chạy bằng quyền người gọi |
| 6 | Hàm `SECURITY DEFINER` (top-10) | 10 | 8 | Hàm chạy bằng quyền owner nên top-k lấy toàn ngân hàng |
| 7 | Hàm `SECURITY INVOKER` (top-10) | 2 | 0 | Bản sửa: mặc định INVOKER, chỉ 2 dòng thuộc chi nhánh |
| 8 | Role `BYPASSRLS` (`etl_job`) | 180.000 | 178.136 | Đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  Bốn đường lách tương ứng với các phép thử 3, 4, 6, 8. Các kiểm tra bổ sung của riêng mình, chạy trước đó trên cùng cơ chế, cho kết quả nhất quán: [kiểm tra RLS nhiều transaction trên một kết nối](../results/cp3-rls-controls-20261207-214630.json) và [kiểm tra view và hàm](../results/cp3-invoker-controls-20261207-215120.json).

  | Điểm cần bảo vệ | Biện pháp và điều kiện đạt trong CI |
  |---|---|
  | Connection pool | Đặt chi nhánh trong phạm vi transaction. Tái sử dụng cùng kết nối cho A rồi B, đối chiếu kết quả với tập ID được phép của từng bên. Request tiếp theo thiếu ngữ cảnh phải thấy 0 dòng, kể cả sau rollback. |
  | View | Dùng quyền người gọi cho view nghiệp vụ. CI kiểm tra cấu hình view và đối chiếu tập ID qua view với tập ID được phép của tài khoản chi nhánh. |
  | Hàm tra cứu | Dùng quyền người gọi và cấp quyền thực thi theo vai trò. CI xác nhận hàm chạy bằng quyền người gọi và kiểm tra cả chi nhánh lẫn số lượng kết quả top-k trên dữ liệu mẫu. |
  | Vai trò đặc quyền | Tách tài khoản ETL khỏi tài khoản ứng dụng. CI kiểm tra vai trò ứng dụng cùng các vai trò nó có thể chuyển sang, báo lỗi nếu có quyền bỏ qua RLS hoặc quyền superuser. |
- **C5. Cô lập truy vấn Qdrant.** Chỉ dịch vụ tra cứu được kết nối tới Qdrant. Dịch vụ xác thực danh tính, lấy chi nhánh từ quyền đã cấp phía máy chủ, từ chối yêu cầu thiếu ngữ cảnh và gắn điều kiện `branch_id` vào mọi truy vấn. CI kiểm tra cả hai chi nhánh và trường hợp người gọi truyền một chi nhánh khác. Cách này dùng chung một collection, nhưng dịch vụ trở thành nơi chịu trách nhiệm về phân quyền và phải được giám sát.

  Cột plan của lab suy ra đường Qdrant từ số điểm khớp và ngưỡng cấu hình. Với 10 chiều float32, ngưỡng 100 KiB tương đương 2.560 vector. Hai chi nhánh 18 và 95 có 1.864 và 358 điểm khớp nên được phân loại quét exact qua payload index, recall bằng 1,000. Chi nhánh 1 có 17.605 điểm, được phân loại filtered HNSW, recall 0,9967. Đây cũng là cơ sở của quy tắc ở C2: chi phí quét chính xác phụ thuộc vào kích thước tập sau lọc. [Ba dòng qdrant và cột plan](../results/branch.csv)

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A-C:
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

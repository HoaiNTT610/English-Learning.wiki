# Từ vựng

<pre>
🧠 1. Core Database Concepts (nền tảng)
Database  /ˈdeɪ.t̬ə.beɪs/ / Database system – hệ cơ sở dữ liệu
Schema  /ˈskiː.mə/ – lược đồ
Table / Row / Column – bảng / dòng / cột
Primary key / Foreign  /ˈfɔːr.ən/ key – khóa chính / khóa ngoại
Constraint  /kənˈstreɪnt/ – ràng buộc
Data integrity /ɪnˈteɡ.rə.t̬i/ – tính toàn vẹn dữ liệu
</pre>

<pre>
⚙️ 2. Query & SQL (SQL Developer rất hay dùng)
Query / SQL query – truy vấn
Execution /ˌek.səˈkjuː.ʃən/ plan – kế hoạch thực thi
Query optimization / tuning /ˈtuː.nɪŋ/ – tối ưu truy vấn
Full table scan – quét toàn bảng
Index usage  /ˈjuː.sɪdʒ/ – sử dụng index
Nested subquery – subquery lồng nhau
Join condition – điều kiện JOIN
Duplicate rows – dữ liệu trùng lặp
Selectivity /səˈlek.t̬ɪv/– độ chọn lọc
</pre>

<pre>
🚀 3. Indexing (cực kỳ quan trọng)
Index – chỉ mục
B-tree index – index mặc định
GIN index – cho JSONB, full-text
BRIN index – cho bảng lớn, dữ liệu tuần tự
Composite index – index nhiều cột
Index scan / Sequential scan – scan qua index / scan toàn bảng
Index selectivity – độ hiệu quả của index
</pre>

<pre>
🔄 4. Transactions & Concurrency
Transaction – giao dịch
ACID – Atomicity, Consistency, Isolation, Durability
Transaction isolation level – mức cô lập
Lock / Locking – khóa
Deadlock – deadlock
Concurrency /kənˈkʌr.ən.si/ – xử lý đồng thời
Contention /kənˈten.tʃən/ – tranh chấp tài nguyên
Throughput /ˈθruː.pʊt/– thông lượng
</pre>

<pre>
🛠️ 5. PostgreSQL Internals (DBA cực hay hỏi)
WAL (Write-Ahead Logging) – ghi log trước
Checkpoint  /ˈtʃek.pɔɪnt/ – điểm ghi dữ liệu xuống disk
Autovacuum – tự động dọn dẹp
Vacuum / Vacuum analyze /ˈæn.əl.aɪz/ – thu hồi space / update stats
Table bloat  /bloʊt/ – phình bảng
MVCC (Multi-Version Concurrency Control)
Background writer – process ghi nền
</pre>

<pre>
💾 6. Backup & Recovery
Backup / Restore – sao lưu / khôi phục
Full backup / Incremental backup
WAL archiving – lưu WAL
PITR (Point-In-Time Recovery)
RPO (Recovery Point Objective)
RTO (Recovery Time Objective)
Data durability  /ˌdʊr.əˈbɪl.ə.t̬i/ – độ bền dữ liệu
</pre>

<pre>
🌐 7. Replication & Scaling
Replication – nhân bản dữ liệu
Streaming  /ˈstriː.mɪŋ/ replication
Read replica – bản sao đọc
Failover /ˈfeɪlˌəʊvə/ – chuyển đổi khi lỗi
High availability /əˌveɪ.ləˈbɪl.ə.t̬i/ (HA) – sẵn sàng cao
Sharding  /ʃɑːrding/– chia nhỏ dữ liệu
Partitioning /pɑːrˈtɪʃ.ən/– phân vùng bảng
</pre>

<pre>
⚡ 8. Performance & System
Performance bottleneck ˈbɑː.t̬əl.nek/ – điểm nghẽn
Latency /ˈleɪ.tən.si/ – độ trễ
System throughput – thông lượng hệ thống
Connection pooling /ˈpuːlɪŋ/ – quản lý connection
Caching – cache dữ liệu
Resource utilization  /ˌjuː.tɪ.laɪˈzeɪ.ʃən/ – sử dụng tài nguyên
</pre>

<pre>
🎯 9. Từ “ăn điểm” trong interview (nên dùng nhiều)
Root cause /kɔːz/ – nguyên nhân gốc
Trade-off – đánh đổi
Scalability /ˌskeɪ.ləˈbɪl.ə.t̬i/ – khả năng mở rộng
Reliability /rɪˌlaɪ.əˈbɪl.ə.t̬i/ – độ tin cậy
Maintainability – khả năng bảo trì
Optimization strategy/ˈstræt̬.ə.dʒi/ – chiến lược tối ưu
</pre>

# Pattern
<pre>
🔹 Problem
I encountered an issue where...
I noticed that...
</pre>

<pre>
🔹 Cause
This was caused by...
The root cause was...
</pre>

<pre>
🔹 Solution
To resolve this, I...
I addressed this by...
</pre>

<pre>
🔹 Result
As a result,...
This improved...
</pre>

<pre>
🔹 Bonus (xịn)
This helped reduce...
This ensured...
</pre>
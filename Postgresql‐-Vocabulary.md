# A. Từ vựng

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

# B. Kỹ thuật

## 1. Pattern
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

## 2. Chunking

Chunking (nói theo “cụm”, không phải từ)

<pre>
🧠 1. Query & Performance (dùng nhiều nhất)
poor query performance
query performance degradation
inefficient query pattern
optimize query performance
analyze the execution plan
identify performance bottlenecks
reduce query latency
improve query efficiency
eliminate full table scans
leverage indexes effectively

📌 Ví dụ:
I analyzed the execution plan to identify performance bottlenecks.
</pre>

<pre>
⚙️ 2. Indexing (rất hay dùng)
appropriate indexing strategy
index usage optimization
inefficient index usage
high index selectivity
composite index design
avoid unnecessary indexes
index maintenance overhead
balance read and write performance

📌 Ví dụ:
I designed an appropriate indexing strategy to balance read and write performance.
</pre>

<pre>
🔄 3. Transactions & Concurrency
high concurrent workload
transaction management
reduce lock contention
avoid long-running transactions
transaction isolation level
handle deadlocks effectively
improve transaction throughput
minimize locking overhead

📌 Ví dụ:
I reduced lock contention by keeping transactions short.
</pre>

<pre>
🛠️ 4. PostgreSQL Internals (DBA rất thích)
WAL archiving configuration
autovacuum tuning
vacuum and analyze operations
table bloat issue
memory configuration tuning
checkpoint configuration
disk I/O bottlenecks
optimize resource utilization

📌 Ví dụ:
I tuned autovacuum settings to reduce table bloat.
</pre>

<pre>
💾 5. Backup & Recovery
backup and recovery strategy
point-in-time recovery (PITR)
data durability guarantee
minimize data loss
ensure backup reliability
perform restore testing
disaster recovery planning
meet RPO and RTO requirements

📌 Ví dụ:
I implemented WAL archiving to support point-in-time recovery.
</pre>

<pre>
🌐 6. Replication & High Availability
streaming replication setup
read replica configuration
failover mechanism
high availability architecture
load distribution
replication lag monitoring
ensure service continuity
scale read workload

📌 Ví dụ:
I configured read replicas to scale read workloads.
</pre>

<pre>
⚡ 7. System & Performance
high system throughput
low latency response
handle peak traffic
system performance optimization
resource utilization efficiency
connection pooling mechanism
reduce system overhead
improve scalability

📌 Ví dụ:
Connection pooling helped reduce system overhead.
</pre>

<pre>
🧩 8. Data & Reporting (SQL Dev hay dùng)
data aggregation logic
prevent data duplication
ensure data accuracy
handle one-to-many relationships
correct aggregation level
reporting requirements
data consistency validation
optimize reporting queries

📌 Ví dụ:
I ensured correct aggregation levels to prevent data duplication.
</pre>

<pre>
🔥 9. “Super chunks” (câu nào cũng dùng được)
👉 Bạn nên thuộc lòng mấy cụm này:
identify the root cause
address the issue
resolve the problem
improve performance significantly
ensure system stability
optimize overall performance
reduce resource consumption
enhance system reliability
</pre>

## 3. Verb Upgrade

<pre>
🧠 1. Analyze – phân tích
👉 Dùng khi:
- xem execution plan
- tìm nguyên nhân vấn đề
📌 Nghĩa: phân tích chi tiết để hiểu vấn đề
📌 Ví dụ:
I analyzed the execution plan to identify performance bottlenecks.
👉 Không dùng “check” → quá yếu
</pre>

<pre>
⚙️ 2. Optimize – tối ưu
👉 Dùng khi:
- cải thiện performance
- tuning query / system
📌 Nghĩa: tối ưu để đạt hiệu năng tốt nhất
📌 Ví dụ:
I optimized the query to reduce execution time.
👉 mạnh hơn “improve”
</pre>

<pre>
🔥 3. Leverage – tận dụng (rất hay dùng)
👉 Dùng khi:
tận dụng index, feature, tool
📌 Nghĩa: tận dụng hiệu quả cái có sẵn
📌 Ví dụ:
I leveraged indexes to improve query performance.
</pre>

<pre>
🚀 4. Improve – cải thiện
👉 Dùng khi:
nói chung chung (safe verb)
📌 Nghĩa: cải thiện (không nhất thiết tối ưu)
📌 Ví dụ:
This improved overall system performance.
👉 nhẹ hơn “optimize”
</pre>

<pre>
📉 5. Reduce – giảm
👉 Dùng khi:
giảm latency, load, data, errors
📌 Nghĩa: làm giảm số lượng/mức độ
📌 Ví dụ:
This helped reduce query latency.
</pre>

<pre>
🔍 6. Identify – xác định
👉 Dùng khi:
tìm ra nguyên nhân / bottleneck
📌 Nghĩa: xác định chính xác
📌 Ví dụ:
I identified the root cause of the issue.
👉 thường đi với: root cause
</pre>

<pre>
🛠️ 7. Resolve – giải quyết (triệt để)
👉 Dùng khi:
fix xong vấn đề
📌 Nghĩa: giải quyết hoàn toàn
📌 Ví dụ:
I resolved the performance issue.
👉 mạnh hơn “fix”
</pre>

<pre>
⚡ 8. Address – xử lý (có hệ thống)
👉 Dùng khi:
xử lý vấn đề (chưa chắc triệt để)
📌 Nghĩa: giải quyết theo hướng tiếp cận
📌 Ví dụ:
I addressed the issue by rewriting the query.
👉 subtle nhưng rất hay dùng trong interview
</pre>

<pre>
🛡️ 9. Ensure – đảm bảo
👉 Dùng khi:
nói về reliability, correctness
📌 Nghĩa: đảm bảo điều gì đó xảy ra
📌 Ví dụ:
This ensures data consistency.
👉 cực kỳ hay dùng
</pre>

<pre>
✨ 10. Enhance – nâng cao (level cao hơn improve)
👉 Dùng khi:
nâng cấp hệ thống / tính năng
📌 Nghĩa: cải thiện theo hướng nâng cấp
📌 Ví dụ:
This enhanced system scalability.
👉 formal hơn “improve”
</pre>

## 4. Cause–Effect Thinking

Cause–Effect Thinking (logic rõ ràng). cấu trúc Cause–Effect:

<pre>
🧩 Pattern 1: due to / because of
📌 Công thức: Effect + due to + Cause
📌 Ví dụ:
The query was slow due to poor indexing.
</pre>

<pre>
🧩 Pattern 2: which led to / resulted in
👉 Dùng để nối tiếp hậu quả
📌 Công thức: Cause, which led to Effect
📌 Ví dụ:
The query did not use indexes, which resulted in full table scans.
</pre>

<pre>
🧩 Pattern 3: caused by
👉 đảo ngược (effect trước)
📌 Công thức: Effect + was caused by + Cause
📌 Ví dụ:
The issue was caused by inefficient query design.
</pre>

<pre>
🧩 Pattern 4: therefore / as a result
👉 dùng để kết luận
📌 Ví dụ:
The database had too many connections; therefore, performance degraded.
</pre>
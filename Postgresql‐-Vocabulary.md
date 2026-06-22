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
resource-intensive queries - Query tiêu tốn nhiều resource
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
=> hiệu năng truy vấn kém
query performance degradation
=> hiệu năng truy vấn bị suy giảm (so với trước)
Khác nhau:
- poor = vốn đã chậm
- degradation = trước nhanh, giờ chậm

inefficient query pattern
=> cách viết query không hiệu quả
optimize query performance
=> tối ưu hiệu năng truy vấn
analyze the execution plan
=> phân tích kế hoạch thực thi
identify performance bottlenecks
=> xác định điểm nghẽn hiệu năng
reduce query latency
=> giảm độ trễ của query => query chạy nhanh hơn
improve query efficiency
=> cải thiện hiệu quả của query
eliminate /iˈlɪm.ə.neɪt/ full table scans
=> loại bỏ việc quét toàn bộ bảng
leverage /ˈlev.ɚ.ɪdʒ/ indexes effectively
=> tận dụng index một cách hiệu quả
</pre>

<pre>
⚙️ 2. Indexing (rất hay dùng)
appropriate indexing strategy
=> chiến lược tạo index phù hợp => quyết định tạo index nào
index usage optimization
=> tối ưu cách sử dụng index
=> Không phải tạo index mới → mà là làm sao để query dùng index hiệu quả hơn
inefficient index usage
=> sử dụng index không hiệu quả
=> có index nhưng không dùng hoặc dùng sai cách
high index selectivity
=> index có độ chọn lọc cao (càng cao → càng hiệu quả)
composite index design
=> thiết kế index nhiều cột
avoid unnecessary indexes
=> tránh tạo index không cần thiết
index maintenance overhead(overhead = chi phí hệ thống phải trả)
=> chi phí duy trì index, gồm: update index khi insert/update => tốn CPU / disk
balance read and write performance
=> cân bằng hiệu năng đọc và ghi
</pre>

<pre>
🔄 3. Transactions & Concurrency
high concurrent workload
=> khối lượng truy cập đồng thời cao
=> nhiều user truy cập cùng lúc => hệ thống chịu tải lớn
transaction management
=> quản lý transaction
reduce lock contention
=> giảm tranh chấp lock
avoid long-running transactions
=> tránh transaction chạy lâu
transaction isolation level
=> mức độ cô lập transaction
handle deadlocks effectively
=> xử lý deadlock hiệu quả
improve transaction throughput
=> tăng thông lượng transaction (throughput = số transaction xử lý / giây)
minimize locking overhead
=> giảm chi phí do locking(overhead = chi phí hệ thống phải trả)
</pre>

<pre>
🛠️ 4. PostgreSQL Internals
WAL archiving configuration
=> cấu hình lưu trữ WAL (Write-Ahead Log)
autovacuum tuning
=> tối ưu cấu hình autovacuum
vacuum and analyze operations
=> các thao tác VACUUM và ANALYZE
table bloat issue
=> tình trạng bảng bị phình (bloat)
=> Khi: nhiều update/delete => space không được reclaim
memory configuration tuning
=> tối ưu cấu hình bộ nhớ
checkpoint configuration
=> cấu hình checkpoint
disk I/O bottlenecks
=> điểm nghẽn về I/O disk
optimize resource utilization /ˌjuː.tɪ.laɪˈzeɪ.ʃən/
=> tối ưu việc sử dụng resource
</pre>

<pre>
💾 5. Backup & Recovery
backup and recovery strategy
point-in-time recovery (PITR)
data durability guarantee
=> đảm bảo độ bền dữ liệu (không bị mất)
minimize data loss
=> giảm thiểu mất dữ liệu
👉 Không phải = 0 → mà là giảm tối đa có thể
ensure backup reliability
=> đảm bảo backup có thể dùng được
perform restore testing
disaster recovery planning
=> lập kế hoạch khôi phục khi thảm họa
meet RPO and RTO requirements
=> Nghĩa:
- RPO (Recovery Point Objective) → mất bao nhiêu data chấp nhận được
- RTO (Recovery Time Objective) → mất bao lâu để hệ thống lên lại
👉 Khi dùng: thiết kế hệ thống HA/backup
</pre>

<pre>
🌐 6. Replication & High Availability
streaming replication setup
read replica configuration
failover mechanism
=> cơ chế chuyển đổi khi hệ thống lỗi
high availability architecture
=> kiến trúc đảm bảo hệ thống luôn hoạt động
load distribution
=> phân phối tải
👉 Khi: chia request giữa nhiều server
replication lag monitoring
ensure service continuity
=> đảm bảo dịch vụ không bị gián đoạn
scale read workload
=> mở rộng khả năng xử lý read
</pre>

<pre>
⚡ 7. System & Performance
high system throughput
=> thông lượng hệ thống cao
→ xử lý được nhiều request / transaction mỗi giây
low latency response

handle peak traffic
=> xử lý lưu lượng cao điểm
system performance optimization
=> tối ưu hiệu năng hệ thống
resource utilization efficiency
=> hiệu quả sử dụng resource 
connection pooling mechanism
=> cơ chế connection pooling 
reduce system overhead
=> giảm chi phí hệ thống (overhead)
improve scalability
=> cải thiện khả năng mở rộng
</pre>

<pre>
🧩 8. Data & Reporting (SQL Dev hay dùng)
data aggregation /ˈæɡ.rə.ɡət/ logic
=> logic tổng hợp dữ liệu
prevent /prɪˈvent/ data duplication
=> ngăn dữ liệu bị trùng lặp
ensure data accuracy /ˈæk.jɚ.ə.si/
=> đảm bảo dữ liệu chính xác
handle one-to-many relationships
=> xử lý quan hệ một-nhiều
correct aggregation level
=> mức độ tổng hợp đúng
reporting requirements
data consistency validation
=> kiểm tra tính nhất quán dữ liệu
optimize reporting queries
</pre>

<pre>
🔥 9. “Super chunks”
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

## 5. Noun Phrase Compression
<pre>
Ví dụ:
- data duplication issue
- high-load system
- slow-running query
</pre>

<pre>
Các kỹ thuật:
Dạng 1: Verb → Noun
duplicate data => data duplication
optimize query => query optimization
perform analysis => performance analysis

Dạng 2: Clause → Noun phrase
the issue that is related to performance
=> performance-related issue

Dạng 3: Adjective + Noun
the query that is inefficient
=> inefficient query
the system that has high concurrency
=> high-concurrency system

Dạng 4: Multiple nouns
the problem of the performance of the query
=> query performance issue
</pre>

# C. Ví dụ

<pre>
Trong một hệ thống, tôi nhận thấy việc tạo quá nhiều index
giúp tăng tốc độ đọc
nhưng lại làm chậm hiệu năng ghi (insert/update)
</pre>

<pre>
BƯỚC 1: Hiểu ý (logic gốc)
tạo quá nhiều index → đọc nhanh hơn → nhưng ghi chậm hơn
👉 Đây là:
- Problem: system có issue
- Cause: too many indexes
- Effect 1: improve read performance
- Effect 2: degrade write performance
👉 Key concept:
- trade-off between read and write performance
</pre>

<pre>
BƯỚC 2: Chuyển sang “chunk”
❌ Đừng nghĩ:
- tạo index → create index
- làm chậm → make slow
Chuyển thành chunk:
- excessive indexing
- read performance improvement
- write performance degradation
- insert/update operations
- index maintenance overhead
- trade-off
</pre>

<pre>
BƯỚC 3: Noun Phrase Compression
Câu gốc dài:
việc tạo quá nhiều index làm chậm ghi

✅ Nén lại:
excessive indexing
write performance degradation
index maintenance overhead
</pre>

<pre>
BƯỚC 4: Cause–Effect
👉 Ta cần cấu trúc: X → leads to → Y
Áp dụng:
excessive indexing → leads to write performance degradation
</pre>

<pre>
BƯỚC 5: Verb Upgrade
❌ dùng: make slow
✅ dùng:
- improve
- degrade
- impact
- affect
</pre>

<pre>
I noticed a performance trade-off in the system.
This was caused by excessive indexing, which improved read performance but degraded write performance.
</pre>
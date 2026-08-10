# Core Computer Science Interview Handbook

## How to use this handbook

This guide is organized from beginner to advanced. For every interview question, answer in this order:

1. **Define** the concept in one sentence.
2. **Explain why it exists** and the problem it solves.
3. **Give an example** or contrast it with a nearby concept.
4. **Discuss trade-offs, edge cases, and failure modes.**
5. For a scenario, **clarify assumptions**, propose a solution, analyze it, and mention alternatives.

Do not memorize definitions alone. Interviewers usually test whether you can connect concepts—for example, how a database transaction interacts with locks, how an HTTP request becomes packets, or how threads interact with virtual memory.

---

# 1. Object-Oriented Programming (OOP)

## 1.1 The core idea

OOP models a program as collaborating **objects** that combine state and behavior. It is useful when a domain contains entities with clear responsibilities, lifecycles, and interactions. OOP is not automatically better than procedural or functional programming; it is one way to manage complexity.

### Class and object

- A **class** is a type or blueprint defining data and behavior.
- An **object** is a runtime instance of a class, with identity and state.
- An object usually lives in memory; the reference variable and the object itself are distinct.

### The four pillars

#### Encapsulation

Encapsulation groups state with the operations that preserve its invariants and restricts uncontrolled access.

```text
Bad: account.balance = -1000
Better: account.withdraw(1000), which validates balance and limits
```

Encapsulation is more than making fields private. A class is well encapsulated when callers cannot put it into an invalid state.

#### Abstraction

Abstraction exposes essential behavior while hiding implementation details. A payment interface may expose `pay(amount)` without revealing gateway-specific authentication, retries, or network calls.

- **Encapsulation** controls access to internal state.
- **Abstraction** controls which details a caller needs to understand.

#### Inheritance

Inheritance creates an “is-a” relationship in which a subtype reuses or specializes a base type. It enables polymorphism but also couples the child to the parent. Prefer it when the subtype truly satisfies the parent contract, not merely to reuse code.

#### Polymorphism

Polymorphism allows the same operation to behave differently for different types.

- **Compile-time/static polymorphism:** overloading; the compiler selects a method from its signature.
- **Runtime/dynamic polymorphism:** overriding; dispatch depends on the actual object type.

## 1.2 Essential distinctions

### Overloading vs overriding

| Overloading | Overriding |
|---|---|
| Same name, different parameter list | Subclass replaces inherited behavior |
| Usually compile-time resolution | Usually runtime dynamic dispatch |
| Inheritance not required | Inheritance/interface implementation required |
| Return type alone normally cannot distinguish overloads | Return type may be covariant in many languages |

### Abstract class vs interface

| Abstract class | Interface |
|---|---|
| Can commonly hold instance state and constructors | Describes a behavioral contract |
| Useful for closely related types with shared implementation | Useful for capabilities across unrelated types |
| Usually single class inheritance | A type can commonly implement multiple interfaces |
| Stronger coupling | Looser coupling |

Language rules differ, so state which language you are discussing.

### Association, aggregation, and composition

- **Association:** one object knows or uses another.
- **Aggregation:** a weak whole–part relationship; the part can outlive the whole.
- **Composition:** strong ownership; the part's lifecycle belongs to the whole.

Example: a university aggregates professors, while an order composes order-line items.

### Composition over inheritance

Composition assembles behavior from collaborating objects. It usually provides lower coupling and easier runtime substitution. Inheritance is appropriate when there is a stable, genuine subtype relationship and the Liskov Substitution Principle holds.

## 1.3 SOLID principles

- **S — Single Responsibility:** a module should have one reason to change. This concerns cohesion, not “one method per class.”
- **O — Open/Closed:** extend behavior without repeatedly modifying stable code, often using interfaces and strategies.
- **L — Liskov Substitution:** a subtype must be usable wherever its base type is expected without breaking correctness. It must not strengthen preconditions or weaken postconditions.
- **I — Interface Segregation:** clients should not depend on methods they do not use. Prefer focused interfaces.
- **D — Dependency Inversion:** high-level policy should depend on abstractions, not concrete low-level details.

SOLID principles are heuristics. Excessive abstraction can produce unnecessary classes and indirection.

## 1.4 Object design and patterns

Important patterns and when to use them:

- **Factory:** centralizes complex object creation and hides concrete classes.
- **Builder:** creates complex objects step by step, especially with many optional parameters.
- **Strategy:** swaps an algorithm or policy, such as pricing or routing.
- **Observer:** notifies subscribers of changes; beware ordering, failures, and memory leaks.
- **Decorator:** adds behavior without subclass explosion.
- **Adapter:** converts one interface into another expected interface.
- **Facade:** gives a simple entry point to a complex subsystem.
- **Command:** represents a request as an object, enabling queues, retries, and undo.
- **Singleton:** enforces one instance, but creates global state and complicates testing; dependency injection is often preferable.

## 1.5 Common OOP interview questions and answers

**Q1. Is encapsulation the same as data hiding?**  
No. Data hiding restricts direct access; encapsulation also groups behavior with state and protects invariants.

**Q2. Why is multiple inheritance difficult?**  
It can cause ambiguity, including the diamond problem, and makes initialization and method resolution more complex. Interfaces or traits often provide safer capability reuse.

**Q3. What is dynamic binding?**  
The method implementation is chosen at runtime based on the actual object type, enabling runtime polymorphism.

**Q4. What is an immutable object?**  
Its observable state cannot change after construction. Immutability simplifies reasoning, safe sharing, hashing, and concurrency. Construction cost and copied data can be trade-offs.

**Q5. Shallow copy vs deep copy?**  
A shallow copy duplicates the outer object but shares referenced nested objects. A deep copy recursively duplicates owned mutable state. Deep copying can be costly and may not make sense for shared resources.

**Q6. What are cohesion and coupling?**  
High cohesion means a module's elements serve one focused purpose. Low coupling means modules rely minimally on each other's implementation details. Good design usually seeks high cohesion and low coupling.

**Q7. What is dependency injection?**  
Dependencies are supplied from outside instead of constructed internally. This separates policy from wiring, supports substitution, and improves testability.

**Q8. Can a static method be overridden?**  
Usually no; static methods belong to the class and may be hidden, not dynamically overridden. Exact terminology depends on the language.

## 1.6 Scenario questions with solutions

### Scenario A: Notification system

**Question:** Design a system that sends email, SMS, and push notifications. New channels should be added without changing existing business logic.

**Solution:** Define a `NotificationChannel` interface with `send(message, recipient)`. Implement `EmailChannel`, `SmsChannel`, and `PushChannel`. Inject the needed channels into a notification service. Use a factory only if selection or construction is complex.

This applies Open/Closed and Dependency Inversion. Do not place a growing `if/else` chain containing all channel logic in the service. Production concerns include retries, idempotency, rate limits, templates, and dead-letter handling.

### Scenario B: Rectangle and square

**Question:** Why can making `Square` inherit from mutable `Rectangle` violate Liskov Substitution?

**Solution:** A caller may set width and height independently and expect area to equal their product. A square that changes both dimensions when one setter is called breaks that expectation. Use immutable shape values, separate interfaces, or avoid the subtype relationship in that model.

### Scenario C: Discount engine

**Question:** Discounts vary by customer type, campaign, and country. How would you avoid a large conditional block?

**Solution:** Model discount calculation as strategies. A coordinator selects or composes applicable strategies. Keep eligibility separate from calculation if rules become complex. Store volatile business rules in configuration or a rule engine only when justified; a rule engine adds operational and debugging complexity.

### Scenario D: Logger as a singleton

**Question:** A team proposes a global singleton logger. What would you discuss?

**Solution:** One shared output pipeline may be reasonable, but a global singleton hides dependencies and complicates tests and configuration. Prefer injecting a logger interface while letting the application container manage a shared implementation. Consider thread safety, structured context, buffering, rotation, and failure behavior.

---

# 2. Database Management Systems (DBMS)

## 2.1 Foundations

A DBMS stores, retrieves, secures, and coordinates access to data while providing abstractions such as queries, indexes, constraints, and transactions.

### Relational basics

- **Table/relation:** collection of rows with defined attributes.
- **Tuple:** row.
- **Schema:** logical structure and constraints.
- **Primary key:** uniquely identifies a row; unique and non-null.
- **Candidate key:** any minimal attribute set that can uniquely identify a row.
- **Superkey:** any attribute set that uniquely identifies a row, possibly with extra attributes.
- **Foreign key:** references a key in another table and preserves referential integrity.
- **Natural key:** derived from domain data.
- **Surrogate key:** artificial identifier such as an integer or UUID.

### SQL command families

- **DDL:** `CREATE`, `ALTER`, `DROP`.
- **DML:** `INSERT`, `UPDATE`, `DELETE`.
- **Query/DQL:** `SELECT`.
- **DCL:** `GRANT`, `REVOKE`.
- **TCL:** `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

## 2.2 Normalization

Normalization reduces redundancy and update anomalies.

- **1NF:** atomic column values; no repeating groups.
- **2NF:** 1NF plus every non-key attribute fully depends on the entire candidate key; relevant mainly to composite keys.
- **3NF:** 2NF plus no transitive dependency of non-key attributes on a key.
- **BCNF:** every determinant is a candidate key; stronger than 3NF.
- **4NF:** removes problematic independent multivalued dependencies.

**Denormalization** deliberately duplicates or precomputes data to improve reads. It trades simpler/faster reads for storage, write complexity, and consistency risks.

## 2.3 Transactions and ACID

- **Atomicity:** all transaction operations commit or none do.
- **Consistency:** a committed transaction preserves declared rules and invariants.
- **Isolation:** concurrent transactions behave according to an isolation contract.
- **Durability:** committed data survives expected failures.

ACID consistency is not the same as distributed-system consistency. Database constraints help, but applications also carry responsibility for business invariants.

### Concurrency anomalies

- **Dirty read:** reading uncommitted data.
- **Non-repeatable read:** rereading a row returns a different committed value.
- **Phantom read:** repeating a predicate query returns a different set of rows.
- **Lost update:** one write overwrites another without observing it.
- **Write skew:** transactions read overlapping facts and update different rows, jointly violating an invariant.

### Isolation levels

| Level | General intent |
|---|---|
| Read Uncommitted | Allows the most anomalies and concurrency |
| Read Committed | Prevents dirty reads; each statement sees committed data |
| Repeatable Read | Stabilizes rows read during a transaction; exact semantics vary |
| Serializable | Equivalent to some serial execution; strongest general isolation |

Implementation semantics vary by database. Snapshot isolation is not automatically serializable and can permit write skew.

### Locking and MVCC

- **Shared/read locks** permit compatible readers.
- **Exclusive/write locks** exclude conflicting access.
- **Two-phase locking** grows a lock set and then releases locks, supporting serializability in its strict forms.
- **MVCC** maintains multiple row versions so readers often do not block writers. Old versions require cleanup, and write conflicts still need coordination.

### Deadlock

A deadlock occurs when transactions wait cyclically for one another. Databases normally detect cycles and abort a victim. Reduce deadlocks by acquiring resources in a consistent order, keeping transactions short, indexing access paths, and retrying aborted transactions safely.

## 2.4 Indexing and query execution

An index is an auxiliary structure that trades storage and write cost for faster access.

### B+ tree index

Balanced, ordered, and suitable for equality, range, sorting, and prefix lookups. Leaf nodes contain or point to records and are commonly linked for range scans.

### Hash index

Strong for equality lookup but generally unsuitable for ordered range queries.

### Clustered and non-clustered

- A **clustered** organization determines or closely follows the physical row order; usually only one such order exists.
- A **non-clustered** index is a separate structure pointing to rows or clustered keys.

Terminology differs across engines.

### Composite indexes

For an index `(a, b, c)`, queries using the leading columns can usually benefit most. Equality conditions can often be followed by a range condition, but columns after a range may be less useful for seeking. Check the actual execution plan rather than relying only on rules of thumb.

### Query optimization

The optimizer estimates selectivity and cost, then chooses scans, joins, and access paths. Important join algorithms:

- **Nested-loop join:** effective when one input is small and the other has a useful index.
- **Hash join:** effective for large equality joins; builds a hash table on one input.
- **Merge join:** efficient for sorted inputs and equality/range-compatible conditions.

Use `EXPLAIN`/execution plans to inspect estimated versus actual rows, scan types, join order, sorting, spills, and missing indexes.

## 2.5 SQL interview essentials

### Logical query-processing order

Conceptually: `FROM/JOIN` → `WHERE` → `GROUP BY` → aggregate calculations → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → limit/offset. This explains why many aliases cannot be used in `WHERE`.

### WHERE vs HAVING

`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation. Filter early with `WHERE` when semantically possible.

### DELETE, TRUNCATE, DROP

- `DELETE` removes selected rows and commonly logs row-level changes.
- `TRUNCATE` removes all rows using an engine-specific fast mechanism.
- `DROP` removes the object definition.

Transactional behavior, triggers, identity handling, and rollback support are engine-specific.

### Window functions

Window functions compute across related rows without collapsing them into one row per group. Examples: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, and running `SUM`.

```sql
SELECT employee_id, department_id, salary,
       DENSE_RANK() OVER (
         PARTITION BY department_id ORDER BY salary DESC
       ) AS salary_rank
FROM employee;
```

### Common SQL exercises

**Second-highest distinct salary:**

```sql
SELECT MAX(salary)
FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee);
```

For ties, ordering, and the Nth value, a ranking window function is clearer.

**Find duplicate emails:**

```sql
SELECT email, COUNT(*) AS occurrences
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**Top three salaries per department:**

```sql
WITH ranked AS (
  SELECT e.*,
         DENSE_RANK() OVER (
           PARTITION BY department_id ORDER BY salary DESC
         ) AS rnk
  FROM employee e
)
SELECT * FROM ranked WHERE rnk <= 3;
```

Clarify whether ties should create more than three rows; that determines `ROW_NUMBER` versus `DENSE_RANK`.

## 2.6 NoSQL and distributed databases

- **Key-value:** simple, horizontally scalable lookup by key; sessions and caches.
- **Document:** flexible nested records; content and product catalogs.
- **Wide-column:** large sparse datasets and high write throughput.
- **Graph:** relationship-heavy traversals.

Choose from access patterns, consistency, transactions, scale, operations, and data shape—not from fashion.

### CAP theorem

When a network partition occurs, a distributed system cannot guarantee both perfect availability for every request and strong consistency. “CA system” is misleading in a real partitionable network; systems choose behavior during partitions, often differently per operation.

### Replication and sharding

- **Replication** copies data for availability and read scaling. Challenges: lag, conflict resolution, failover, and consistency.
- **Sharding** partitions data across nodes for capacity and write scaling. Challenges: shard-key choice, rebalancing, hotspots, and cross-shard operations.

## 2.7 Scenario questions with solutions

### Scenario A: Double booking

**Question:** Two users try to reserve the last seat simultaneously. How do you prevent double booking?

**Solution:** Make the database the final arbiter. Use a transaction plus a uniqueness constraint on the seat/event, or a conditional atomic update such as changing `AVAILABLE` to `RESERVED` only when its current state is `AVAILABLE`. Check affected-row count. For temporary holds, include expiration and a safe cleanup process. Locks alone without a constraint may leave paths that bypass the lock.

### Scenario B: Slow order-history query

**Question:** `SELECT ... FROM orders WHERE customer_id=? ORDER BY created_at DESC LIMIT 20` is slow.

**Solution:** Inspect the execution plan and data distribution. A composite index such as `(customer_id, created_at DESC)` often supports both filtering and ordering. Select only needed columns; consider a covering index if justified. Verify table statistics, pagination method, and whether customer skew creates hotspots. Keyset pagination is more stable than a large offset.

### Scenario C: Money transfer

**Question:** Transfer ₹500 from A to B.

**Solution:** Begin a transaction; lock or conditionally update A, verify sufficient balance, decrement A, increment B, write an immutable ledger entry, then commit. Use a request id/idempotency key to prevent duplicate transfers during retries. Maintain a consistent lock order. For services owning separate databases, do not pretend a local transaction is global; use a saga/outbox design and explicit pending/failure states.

### Scenario D: Read replicas show stale data

**Question:** After updating a profile, the user immediately reads the old profile.

**Solution:** This is replication lag. Options include read-your-writes routing to the primary for a short window, session consistency tokens, waiting until a replica reaches a required log position, or updating the UI optimistically. Choose based on consistency and latency requirements.

### Scenario E: Schema migration on a huge table

**Question:** Add a required column without long downtime.

**Solution:** Use expand–migrate–contract: add a nullable/backward-compatible column, deploy code that writes both forms, backfill in small batches, validate, make reads use the new field, add the constraint using the engine's low-lock mechanism, then remove legacy behavior later. Observe replication lag and lock duration.

---

# 3. Operating Systems (OS)

## 3.1 What an OS does

An operating system manages CPU time, memory, storage, devices, protection, and abstractions for programs. The **kernel** runs with privileged access; user programs use **system calls** to request protected operations.

### User mode vs kernel mode

User mode restricts direct access to hardware and privileged instructions. A system call triggers a controlled transition into kernel mode. Mode switches are not identical to process context switches.

## 3.2 Process and thread

- A **program** is passive code and data.
- A **process** is a running program with an address space and OS-managed resources.
- A **thread** is an execution stream within a process; threads commonly share code, heap, and open resources, while each has its own registers, stack, and program counter.

Threads are cheaper to communicate between but create synchronization risks. Separate processes provide stronger isolation but use inter-process communication (IPC).

### Process states

Typical states include new, ready, running, blocked/waiting, and terminated. A runnable task waits for CPU; a blocked task waits for an event such as I/O.

### Context switching

The OS saves one execution context and restores another. Costs include scheduler work, register state, cache disruption, and potentially translation lookaside buffer effects. Context switching is necessary, but excessive switching harms throughput.

### IPC

Pipes, message queues, shared memory, sockets, signals, and memory-mapped files. Shared memory can be fastest for bulk data but requires explicit synchronization; message passing provides clearer ownership.

## 3.3 CPU scheduling

- **FCFS:** simple; can cause convoy effects.
- **Shortest Job First:** minimizes average waiting time when burst lengths are known; may starve long jobs.
- **Shortest Remaining Time:** preemptive SJF.
- **Round Robin:** time slices improve responsiveness; tiny quanta increase overhead.
- **Priority scheduling:** supports importance classes; aging prevents starvation.
- **Multilevel feedback queues:** adapt priority based on observed behavior.

Metrics include throughput, turnaround time, waiting time, response time, fairness, deadline compliance, and CPU utilization.

## 3.4 Concurrency and synchronization

### Race condition

A race occurs when correctness depends on unpredictable interleaving. `counter++` is commonly a read–modify–write sequence, not an atomic operation.

### Critical section requirements

Mutual exclusion, progress, and bounded waiting are classic goals.

### Synchronization tools

- **Mutex:** ownership-based mutual exclusion; one thread owns the lock.
- **Semaphore:** counter controlling access to N permits; a binary semaphore resembles but is not necessarily identical to a mutex.
- **Condition variable:** allows threads to sleep until a predicate may be true; always recheck the predicate in a loop.
- **Read–write lock:** permits multiple readers or one writer; useful only with appropriate workload and implementation.
- **Spinlock:** busy-waits; appropriate for extremely short critical sections where sleeping is costlier.
- **Atomic operations:** hardware-supported indivisible updates; lock-free does not mean wait-free.

### Deadlock

Four Coffman conditions:

1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait

Strategies: prevention by breaking a condition, avoidance with safe-state reasoning, detection and recovery, or practical lock ordering and timeouts. A timeout detects symptoms, not necessarily the underlying cycle.

**Deadlock vs starvation vs livelock:** deadlock means no member can proceed; starvation means one task repeatedly loses access; livelock means tasks actively react but make no useful progress.

## 3.5 Memory management

### Virtual memory

Each process sees a private virtual address space. Page tables map virtual pages to physical frames. Benefits include isolation, relocation, controlled sharing, and using storage to extend apparent memory.

### Paging

Fixed-size pages avoid external fragmentation but can create internal fragmentation. A page fault occurs when translation or residency needs OS handling; a **major** page fault requiring storage I/O is much more expensive than a minor fault.

### TLB

The translation lookaside buffer caches recent virtual-to-physical translations. TLB misses require a page-table walk but are not necessarily page faults.

### Page replacement

- **FIFO:** simple; can exhibit Belady's anomaly.
- **Optimal:** theoretical benchmark using future knowledge.
- **LRU:** approximates locality but exact LRU can be costly.
- **Clock/second chance:** practical approximation.

**Thrashing** occurs when the working set exceeds available memory and the system spends excessive time paging. Reduce load, add memory, or improve locality.

### Stack vs heap

Stack allocation commonly stores call frames and local data, is automatically reclaimed, and is fast but size-limited. Heap allocation supports dynamic lifetime and size but requires an allocator/garbage collector and may fragment. Language runtimes can escape-analyze or optimize these choices.

## 3.6 Files and I/O

A file system maps names and directories to metadata and blocks. Key concepts: file descriptors/handles, inodes or equivalent metadata, buffering, page cache, journaling, permissions, and durability.

`fsync`-style operations request persistence of buffered changes, but exact guarantees depend on the OS, file system, and hardware. Sequential access is typically friendlier to storage and caches than random access.

## 3.7 OS interview questions and answers

**Q1. Process vs thread?**  
Processes provide isolation and separate address spaces; threads share process resources and communicate cheaply but need synchronization.

**Q2. Concurrency vs parallelism?**  
Concurrency is managing overlapping tasks; parallelism is executing tasks simultaneously on multiple compute units.

**Q3. What is a zombie process?**  
A terminated child whose exit status has not yet been collected by its parent. It no longer runs but retains a process-table entry.

**Q4. What is copy-on-write after `fork`?**  
Parent and child initially share physical pages marked read-only. A write triggers a private copy, avoiding eager duplication.

**Q5. Why are system calls expensive?**  
They require validation and a privilege transition and may involve scheduling or I/O. They are not uniformly expensive, and the cost should be measured.

**Q6. Internal vs external fragmentation?**  
Internal fragmentation wastes space inside allocated units; external fragmentation leaves free space split into unusable gaps.

## 3.8 Scenario questions with solutions

### Scenario A: Producer–consumer queue

**Question:** Multiple producers and consumers share a bounded buffer.

**Solution:** Protect queue state with a mutex. Use one condition for “not empty” and another for “not full.” Producers wait in a loop while full, enqueue, then signal not-empty. Consumers wait while empty, dequeue, then signal not-full. Recheck conditions after waking due to spurious wakeups and competing threads. A tested blocking-queue library is preferable in production.

### Scenario B: Application uses 100% CPU but makes no progress

**Solution:** Possibilities include a busy loop, spinlock contention, livelock, excessive retries, garbage collection, or runaway computation. Inspect thread stacks and CPU profiles, compare wall time to CPU time, examine lock contention and retry metrics, and reproduce with tracing. Do not assume deadlock: deadlocked threads usually block rather than consume all CPU.

### Scenario C: Memory steadily increases

**Solution:** Distinguish a true leak from cache growth, allocator retention, fragmentation, mapped files, or delayed garbage collection. Track resident memory and heap separately, take time-separated heap profiles, identify retained-object paths, check unbounded collections/listeners/thread locals, and define cache limits. Fix ownership/lifecycle, not just the allocation site.

### Scenario D: Transfer deadlock

**Question:** Thread 1 locks account A then B; thread 2 locks B then A.

**Solution:** Impose a global ordering, such as locking the lower account ID first. Keep the critical section short and use safe retry behavior if try-lock/timeouts are used. Database transactions need the same ordering principle.

---

# 4. Computer Networks (CN)

## 4.1 Layered models

### OSI model

1. Physical — signals and media
2. Data Link — frames, MAC addressing, local delivery
3. Network — packets and routing, IP
4. Transport — end-to-end delivery, TCP/UDP
5. Session — dialog/session management
6. Presentation — representation, encoding, encryption
7. Application — HTTP, DNS, SMTP and application protocols

The practical Internet stack is often described as link, internet, transport, and application. Layering provides modularity, though real implementations sometimes cross layers.

### Encapsulation

Application data becomes a transport segment/datagram, an IP packet, and a link-layer frame. The receiver decapsulates it.

## 4.2 Addressing and local delivery

- **MAC address:** link-layer identifier used on a local network segment.
- **IP address:** logical network-layer address used for routing.
- **Port:** identifies a transport endpoint/service within a host.
- **Socket:** commonly identified by protocol plus local/remote IP and port tuple.

### ARP and neighbor discovery

IPv4 ARP resolves a local IP address to a MAC address. IPv6 uses Neighbor Discovery. A host first determines from its subnet whether a destination is local; otherwise it sends the frame to its default gateway's link-layer address.

### Subnetting

CIDR `/n` means the first `n` bits form the network prefix. IPv4 `/24` contains 256 addresses, though traditionally network and broadcast addresses are not assigned to hosts. Routers use longest-prefix match.

### NAT

Network Address Translation rewrites addresses and often ports, allowing private addresses to share public connectivity. NAT conserves IPv4 space but complicates inbound connectivity and breaks pure end-to-end addressing.

## 4.3 TCP and UDP

### TCP

TCP provides a reliable, ordered **byte stream**. It does not preserve application message boundaries.

- Three-way handshake: `SYN` → `SYN-ACK` → `ACK`.
- Sequence numbers, acknowledgments, retransmissions, checksums, and receive windows support reliability and flow control.
- Congestion control protects the network using a congestion window and algorithms that react to loss/delay.
- Connection termination commonly uses FIN/ACK exchanges; `TIME_WAIT` helps absorb delayed segments and allows reliable final acknowledgment behavior.

### UDP

UDP provides connectionless datagrams with checksums but no built-in ordering, retransmission, congestion control, or duplicate suppression. It suits DNS, real-time media, telemetry, and protocols that implement custom reliability. “UDP is faster” is incomplete; it has less built-in machinery but applications may recreate it.

### Flow control vs congestion control

Flow control prevents overwhelming the receiver. Congestion control prevents overwhelming the network path.

## 4.4 DNS, HTTP, and TLS

### DNS

DNS maps names to records through a distributed hierarchy. Typical resolution uses browser/OS caches, a recursive resolver, root, TLD, and authoritative name servers. Records include `A`, `AAAA`, `CNAME`, `MX`, `TXT`, and `NS`. TTL controls cache lifetime, not an instant propagation guarantee.

### HTTP

HTTP is a request–response application protocol.

- Safe methods should not change server state (`GET`, `HEAD` by intent).
- Idempotent methods can be repeated with the same intended effect (`GET`, `PUT`, `DELETE`; implementation must honor semantics).
- Status classes: 1xx information, 2xx success, 3xx redirection, 4xx client-side issue, 5xx server-side issue.
- HTTP caching uses headers such as `Cache-Control`, `ETag`, `Last-Modified`, and `Vary`.

HTTP/2 multiplexes streams over a connection and compresses headers but still inherits TCP-level head-of-line effects. HTTP/3 uses QUIC over UDP, integrating security and stream-level transport behavior.

### TLS

TLS authenticates the server using certificates, negotiates cryptographic parameters, establishes session keys, and protects confidentiality and integrity. Public-key cryptography is mainly used for authentication/key establishment; efficient symmetric encryption protects application data.

## 4.5 Network devices

- **Hub:** repeats signals broadly.
- **Switch:** forwards frames using learned MAC addresses within a LAN.
- **Router:** forwards IP packets between networks using routing tables.
- **Load balancer:** distributes traffic, commonly at transport layer (L4) or application layer (L7).
- **Proxy:** acts on behalf of clients (forward proxy) or servers (reverse proxy).
- **Firewall:** filters traffic using configured policy and state.

## 4.6 Common network questions

**Q1. Why is the TCP handshake three steps?**  
Both directions must synchronize state and sequence information, while confirming that each side can receive the other's communication.

**Q2. Why can TCP packet loss affect later data?**  
TCP delivers an ordered byte stream; missing earlier bytes delay delivery of later bytes to the application even if later segments arrived.

**Q3. 502 vs 503 vs 504?**  
Typically: 502 means a gateway received an invalid upstream response; 503 means a service is unavailable/overloaded; 504 means a gateway timed out waiting for upstream. Exact infrastructure mapping matters.

**Q4. Cookie vs session?**  
A cookie is client-stored data sent under scope rules. A server session stores state server-side and often uses a cookie containing an opaque session identifier.

**Q5. WebSocket vs HTTP polling?**  
WebSocket provides a persistent bidirectional channel. Polling repeatedly requests updates; long polling holds a request until data or timeout. Choose based on update frequency, infrastructure, failure recovery, and scale.

## 4.7 Scenario questions with solutions

### Scenario A: What happens when you enter a URL?

**Solution outline:** Parse the URL and apply browser policies/cache checks. Resolve DNS, determine the route and local gateway, perform link-layer resolution if needed, establish transport (TCP or QUIC), perform TLS for HTTPS, send an HTTP request, traverse proxies/load balancers, receive a response, apply cache/cookie/security rules, parse HTML, fetch dependent resources, build DOM/CSS structures, layout, paint, and execute scripts. Many steps overlap, reuse existing connections, or come from caches.

### Scenario B: Users in one region see high latency

**Solution:** Separate DNS, connection, TLS, time-to-first-byte, download, and client rendering times. Compare regions and network providers. Check CDN cache hit ratio, routing, packet loss/retransmissions, regional backend saturation, database distance, and payload size. Mitigations may include a closer CDN/edge, regional services, caching, connection reuse, compression, and smaller responses. Measure before choosing.

### Scenario C: Chat application protocol

**Solution:** Use a persistent channel such as WebSocket for active delivery, but retain durable server-side message storage. Assign message IDs, acknowledgments, retry and deduplication rules, ordering scope (often per conversation), offline delivery, presence expiry, authentication refresh, heartbeat/reconnect behavior, and backpressure. Exactly-once network delivery is not a realistic primitive; implement effectively-once outcomes with IDs and idempotency.

### Scenario D: API retries cause duplicate orders

**Solution:** Network timeouts are ambiguous: the server may have committed even though the client saw no response. Require an idempotency key bound to the operation and caller, persist the result or operation status transactionally, and return the same outcome on retry. Retry only appropriate errors with bounded exponential backoff and jitter.

---

# 5. Data Structures and Algorithms (DSA)

## 5.1 Complexity

Big-O gives an asymptotic upper bound; interviews commonly use it to describe growth. Also know Ω (lower bound) and Θ (tight bound). Analyze time and auxiliary space, and distinguish worst, average, amortized, and expected complexity.

Examples: hash-table lookup is expected O(1), not guaranteed O(1); dynamic-array append is amortized O(1), though an individual resize is O(n).

## 5.2 Core structures

| Structure | Key strengths | Typical costs |
|---|---|---|
| Array/dynamic array | Random access, cache locality | Access O(1), middle insertion O(n) |
| Linked list | Stable node insertion with known position | Access/search O(n), poor locality |
| Stack | LIFO, parsing, DFS | Push/pop O(1) |
| Queue/deque | Scheduling, BFS, sliding windows | End operations O(1) amortized |
| Hash table | Fast key lookup | Expected O(1); collision/resizing concerns |
| Balanced BST | Ordered operations | Search/insert/delete O(log n) |
| Heap | Repeated min/max | Peek O(1), insert/remove O(log n) |
| Trie | Prefix queries | O(length), memory-heavy |
| Graph | General relationships | Traversal O(V+E) |
| Union–find | Connectivity components | Near-constant amortized with optimizations |

## 5.3 Problem-solving patterns

- Two pointers: sorted pairs, partitioning, subsequences.
- Sliding window: contiguous range constraints.
- Prefix sum: fast range sums and balance transforms.
- Hashing: membership, counts, complements.
- Binary search: sorted data or any monotonic predicate (“binary search on answer”).
- BFS: shortest path in unweighted graphs.
- DFS: traversal, components, cycle detection, backtracking.
- Topological sort: dependency order in a DAG.
- Greedy: make locally optimal choices only with a correctness argument.
- Dynamic programming: overlapping subproblems plus optimal substructure; define state, recurrence, base cases, and order.
- Monotonic stack/queue: next greater element and window extrema.

## 5.4 Interview questions

**Q1. BFS vs DFS?**  
BFS uses a queue and finds minimum-edge paths in unweighted graphs; it may consume large frontier memory. DFS uses a stack/recursion and is natural for exhaustive exploration, cycles, and ordering.

**Q2. Stable sort?**  
Equal-key items preserve their relative input order. This matters for multi-key sorting and records with hidden order.

**Q3. Hash collision strategies?**  
Separate chaining stores multiple entries per bucket; open addressing probes alternative slots. Load factor, hash quality, resizing, and adversarial inputs matter.

**Q4. Why is binary search often buggy?**  
Incorrect interval invariants, midpoint handling, termination, duplicates, and overflow. State whether the range is closed `[lo, hi]` or half-open `[lo, hi)` and preserve that invariant.

## 5.5 Scenario-style coding questions and solutions

### Scenario A: LRU cache

**Question:** Support O(1) `get` and `put`, evicting the least recently used key.

**Solution:** Combine a hash map from key to node with a doubly linked list ordered by recency. Move accessed nodes to the front; evict from the tail. Discuss capacity zero, updating existing keys, thread safety, and whether “recent” means read, write, or both.

### Scenario B: Meeting rooms

**Question:** Find the minimum rooms needed for time intervals.

**Solution:** Sort meetings by start time and keep a min-heap of current end times. Before each meeting, release all rooms whose end is no later than the new start; allocate the room and track maximum heap size. Complexity O(n log n). Clarify whether touching endpoints overlap.

### Scenario C: Dependency build order

**Question:** Produce a valid build order or report a circular dependency.

**Solution:** Model projects as a directed graph. Apply Kahn's algorithm with indegrees or DFS coloring. If fewer than V vertices are processed, a cycle exists. Complexity O(V+E).

### Scenario D: Search rotated sorted array

**Solution:** Use modified binary search. At each step, at least one half is sorted; determine whether the target falls inside that half. Complexity O(log n) without problematic duplicates; duplicates can degrade worst-case performance.

---

# 6. System Design and Distributed Systems

## 6.1 A reliable interview framework

1. Clarify users, core use cases, scope, and non-goals.
2. Define functional and non-functional requirements.
3. Estimate traffic, storage, bandwidth, and read/write ratio.
4. Propose APIs and data model.
5. Draw major components and data flow.
6. Deep-dive into bottlenecks, consistency, scaling, and failures.
7. Explain trade-offs, observability, security, and evolution.

Avoid starting with technologies. Requirements determine architecture.

## 6.2 Core building blocks

- **Load balancing:** distributes traffic; health checks and draining matter.
- **Caching:** reduces latency and load; define key, TTL, eviction, invalidation, and stampede protection.
- **CDN:** caches static and sometimes dynamic content near users.
- **Message queue/log:** decouples producers and consumers and absorbs bursts.
- **Database replicas/shards:** scale availability/read capacity or total capacity.
- **Object storage:** durable large-blob storage.
- **Search index:** specialized full-text and filtering access.
- **Rate limiter:** protects resources and enforces quotas.

### Cache strategies

- **Cache-aside:** application loads on miss and populates cache.
- **Read-through/write-through:** cache layer mediates reads/writes.
- **Write-back:** cache acknowledges before durable backing write; faster but riskier.

Invalidation is hard because multiple copies can become stale. TTL is a bounded staleness tool, not full consistency.

### Messaging semantics

“At most once” may lose messages; “at least once” may duplicate them. End-to-end exactly-once effects generally require idempotency, transactional state changes, deduplication, or carefully constrained systems. Use dead-letter queues for messages that repeatedly fail, but also monitor and replay them safely.

### Outbox pattern

Write the business change and an outbox event in the same database transaction. A relay later publishes the event. This closes the gap between committing data and publishing a message; consumers still need idempotency.

### Consistency models

- Strong/linearizable: operations appear instantaneously ordered.
- Sequential: all observe one order consistent with each process's program order.
- Causal: causally related operations are ordered.
- Eventual: replicas converge if updates stop.
- Read-your-writes and monotonic reads: useful session guarantees.

## 6.3 Availability and resilience

- Timeouts bound waiting.
- Retries handle transient failure but can amplify overload; use backoff, jitter, budgets, and idempotency.
- Circuit breakers stop repeatedly calling a failing dependency.
- Bulkheads isolate resource pools.
- Load shedding rejects excess work early.
- Health checks should distinguish process liveness from readiness to serve.
- Graceful degradation preserves core functions when dependencies fail.

## 6.4 Scenario questions with solutions

### Scenario A: URL shortener

**Requirements:** create short URLs, redirect quickly, optional expiry/analytics, very high read ratio.

**Solution:** Generate a unique numeric/random ID and encode it in base62, store `short_key → long_url` in a durable key-value-accessible database, cache popular mappings, and serve redirects behind load balancers. Avoid predictable IDs if enumeration is sensitive. Analytics should be asynchronous. Discuss custom aliases, abuse prevention, expiration, cache invalidation, and redirect status choice.

### Scenario B: Rate limiter

**Solution:** Token bucket supports controlled bursts and a steady refill rate. Store per-client state locally for one node or in a shared fast store for distributed enforcement. Atomic updates are required. Define identity, window, burst capacity, behavior on store failure, clock handling, multi-region approximation, and response headers.

### Scenario C: News feed

**Solution:** For normal users, fan-out-on-write precomputes followers' feeds for fast reads. Celebrities create huge write amplification, so use fan-out-on-read or a hybrid. Store canonical posts separately from feed entries, rank candidates, paginate by cursor, cache recent pages, and handle deletion/privacy propagation. Explain consistency expectations.

### Scenario D: Flash sale

**Solution:** Use edge caching and admission control, rate limits, a virtual waiting room, prevalidated inventory, atomic reservations, short-lived holds, idempotent checkout, and asynchronous downstream processing. Never trust cache alone for final inventory. Load-test the complete path and shed nonessential work.

---

# 7. Software Engineering, APIs, and Testing

## 7.1 API design

Design APIs around resources or domain operations with clear contracts, validation, error formats, pagination, versioning, authentication, idempotency, and observability.

For REST-style HTTP:

- Use nouns for resources and HTTP methods consistently.
- Return meaningful status codes without leaking internals.
- Prefer cursor pagination for large changing datasets.
- Make compatibility additive where possible.
- Treat an API contract as behavior, not only a URL shape.

### REST vs RPC vs GraphQL

- **REST-style:** familiar HTTP semantics and cacheability; can over/under-fetch.
- **RPC/gRPC:** strongly typed operations and efficient internal communication; tighter client coupling and browser constraints.
- **GraphQL:** clients request shaped data; requires query complexity controls, caching strategy, and resolver performance discipline.

## 7.2 Testing

- **Unit test:** one small unit, fast and isolated.
- **Integration test:** verifies components or real dependencies together.
- **Contract test:** checks producer/consumer interface compatibility.
- **End-to-end test:** validates a user flow through the deployed stack.
- **Performance test:** load, stress, endurance/soak, and spike behavior.

The test pyramid favors many fast focused tests, fewer integration tests, and a small number of expensive end-to-end tests. Test observable behavior rather than private implementation. Mocks are useful at boundaries but excessive mocking can make tests pass while integrations fail.

### Common questions

**Q1. Verification vs validation?**  
Verification asks whether the product was built according to specification; validation asks whether the right product was built for the user need.

**Q2. Regression vs retesting?**  
Retesting confirms a specific defect fix; regression testing checks that existing behavior was not broken elsewhere.

**Q3. What makes a good test?**  
Deterministic, focused, readable, behavior-oriented, fast enough for its layer, independent, and diagnostically useful on failure.

## 7.3 Git and delivery

Know commits, branches, merges, rebases, cherry-picks, conflict resolution, and revert. A merge preserves branch topology; a rebase rewrites commits onto a new base. Do not rebase shared public history casually.

CI validates changes automatically. Continuous delivery keeps software deployable; continuous deployment automatically releases qualifying changes. Safer release techniques include rolling, blue–green, canary, feature flags, and backward-compatible database changes.

### Scenario: A deployment causes errors

**Solution:** Halt or roll back/roll forward according to the safest known procedure, reduce blast radius, inspect recent changes and telemetry, preserve evidence, communicate status, and restore service before deep root-cause work. Later conduct a blameless review with causal factors, detection gaps, and owned preventive actions.

---

# 8. Security Fundamentals

## 8.1 Core principles

- **Confidentiality, integrity, availability (CIA).**
- **Authentication:** who are you?
- **Authorization:** what may you do?
- **Least privilege:** grant only necessary access.
- **Defense in depth:** use independent protective layers.
- **Fail secure:** errors should not silently grant access.
- **Threat modeling:** identify assets, actors, trust boundaries, threats, and mitigations.

## 8.2 Frequent web risks

- **SQL injection:** untrusted input changes a query. Use parameterized queries, least-privileged database accounts, and validation.
- **XSS:** attacker-controlled content executes in a browser. Use context-aware output encoding, safe DOM APIs, sanitization where HTML is allowed, and Content Security Policy.
- **CSRF:** a browser is tricked into sending an authenticated state-changing request. Use SameSite cookies, anti-CSRF tokens, and origin checks.
- **Broken access control/IDOR:** server fails to verify authorization for an object. Check authorization on every request server-side.
- **SSRF:** server fetches attacker-chosen destinations. Restrict schemes/destinations, validate resolved addresses, protect metadata services, and use controlled egress.

### Password storage

Store passwords using a password-specific slow, salted KDF such as Argon2id, bcrypt, or scrypt with current appropriate parameters. Do not encrypt passwords for later recovery and do not use a fast general hash alone. Support MFA and rate limiting.

### Sessions and tokens

Opaque server sessions are easy to revoke centrally. Self-contained tokens scale verification but require careful expiry, audience/issuer validation, key rotation, storage, and revocation strategy. Never assume a signed token is encrypted.

## 8.3 Security scenario questions

### Scenario A: File upload

**Solution:** Authenticate and authorize, limit size/count, generate server-side names, store outside executable web roots, verify content rather than trusting extension/MIME header, scan as appropriate, process in isolation, prevent path traversal, serve with safe content disposition/type, and apply lifecycle policies.

### Scenario B: “Admin” button hidden in UI

**Question:** Is this authorization?

**Solution:** No. The server must enforce permissions for every operation. Hiding UI controls improves usability but an attacker can call the endpoint directly.

### Scenario C: Secrets in a source repository

**Solution:** Revoke/rotate the secret immediately, assess access and logs, remove usage, migrate to a secret manager, and add scanning/prevention. Removing it from the latest commit is insufficient because history and clones may contain it.

---

# 9. Programming Language and Runtime Fundamentals

## 9.1 Compilation and interpretation

A compiler translates code before execution; an interpreter executes representations incrementally. Modern runtimes often combine bytecode, interpretation, and just-in-time compilation. The meaningful interview discussion is about startup, optimization, portability, tooling, and runtime behavior—not a false binary.

## 9.2 Memory management

- Manual management offers control but risks leaks, dangling pointers, and double frees.
- Garbage collection reclaims unreachable objects. Common techniques include tracing, generational collection, mark–sweep/compact, and reference counting.
- Reference counting reclaims promptly but needs help with cycles and adds update overhead.

Know value vs reference semantics, pass-by-value, mutability, equality vs identity, closures, recursion, exceptions, and generic types. “Pass by reference” is often used imprecisely; many languages pass object references **by value**.

## 9.3 Concurrency models

- OS threads with shared memory.
- Event loops and asynchronous I/O.
- Coroutines/async tasks.
- Actor/message-passing systems.
- Structured concurrency tying child-task lifetime to a scope.

Async improves scalability for waiting-heavy workloads; it does not make CPU work faster. CPU-bound parallelism requires multiple cores/processes/threads or accelerators, subject to runtime constraints.

### Scenario: Async endpoint still slow

**Solution:** Determine whether work is I/O-bound or CPU-bound. Blocking calls inside async code can stall the event loop. Use nonblocking clients for I/O; move CPU-heavy tasks to appropriate worker pools/services, bound concurrency, implement timeouts/cancellation, and measure queueing.

---

# 10. Cloud, Containers, and Observability

## 10.1 Containers and virtual machines

VMs virtualize hardware and run separate guest kernels. Containers isolate processes while sharing the host kernel. Containers typically start faster and are denser; VMs usually provide a stronger isolation boundary and support different kernels.

Container images should be minimal, reproducible, scanned, and run as non-root where possible. Containers are ephemeral; persistent state belongs in explicit storage/services.

## 10.2 Scalability and elasticity

- **Vertical scaling:** more resources for one machine; simple but limited and can increase blast radius.
- **Horizontal scaling:** more instances; requires distribution, statelessness or state coordination, and load balancing.
- **Scalability:** ability to handle growth.
- **Elasticity:** ability to add/remove capacity in response to demand.

## 10.3 Observability

- **Metrics:** aggregatable numerical trends and alerts.
- **Logs:** discrete event records with structured context.
- **Traces:** causal path of a request across services.

Golden signals: latency, traffic, errors, and saturation. Define service-level indicators (SLIs), objectives (SLOs), and an error budget. Alert on user-visible symptoms and actionable risks, not every internal fluctuation.

### Scenario: P99 latency rises but average is stable

**Solution:** A minority of requests is much slower. Segment by endpoint, region, dependency, payload, tenant, cache result, and deployment version. Inspect traces, queueing, retries, lock contention, garbage collection, slow queries, and cold starts. Percentiles reveal tail behavior hidden by averages.

---

# 11. Behavioral and Project-Depth Questions for Technical Interviews

Technical interviews often evaluate ownership and judgment. Use **STAR**—Situation, Task, Action, Result—but add technical reasoning and learning.

Prepare concise stories for:

1. A difficult bug you diagnosed.
2. A production incident or serious failure.
3. A disagreement on design and how evidence resolved it.
4. A performance improvement with measured before/after results.
5. A time requirements were ambiguous.
6. Technical debt you chose to accept or remove.
7. A feature you owned end to end.
8. A mistake and the system/process change that followed.

For every project on your résumé, be ready to explain:

- Architecture and your exact contribution.
- Request/data flow from end to end.
- Why each major technology was selected.
- Scale, constraints, bottlenecks, and failure modes.
- Data model, consistency, security, tests, and deployment.
- What you would redesign today.

Avoid claiming “we used X because it is scalable.” Explain the measured requirement, alternatives, and concrete trade-off.

---

# 12. Integrated Cross-Subject Scenarios

## Scenario 1: E-commerce checkout

**Question:** Explain checkout from browser click to durable order.

**Strong solution:** The browser sends an authenticated HTTPS request through DNS, CDN/load balancer, and an application service. The API validates input and an idempotency key. The service computes authoritative price, conditionally reserves inventory, and creates an order within the strongest practical transaction boundary. A database uniqueness constraint prevents duplicates. An outbox record triggers payment/fulfillment events. Consumers are idempotent. The client receives a stable order ID and can query pending status after timeouts. Locks are consistently ordered and short. Metrics, traces, audit logs, rate limits, fraud checks, secure session handling, and compensation for failed payment are included.

This answer connects CN, DBMS, OS/concurrency, security, and system design.

## Scenario 2: Cache shows deleted private data

**Question:** A user revokes document access but another user can still see cached data.

**Strong solution:** Treat authorization as a request-time server decision, not a property permanently cached with content. Ensure cache keys include the correct security scope or cache only non-sensitive canonical data and apply permission checks after retrieval. Invalidate affected entries on access changes, use short TTL as defense in depth, prevent CDN caching of personalized responses, and test race conditions. Audit exposure and rotate/revoke links if needed.

## Scenario 3: Service becomes slow under retries

**Question:** A dependency degrades; callers retry and everything collapses.

**Strong solution:** This is retry amplification and queueing. Add strict timeouts, bounded retry budgets with exponential backoff and jitter, circuit breakers, concurrency limits, load shedding, and idempotency. Propagate deadlines, isolate pools with bulkheads, and degrade nonessential features. Observe saturation and tail latency. Capacity alone may postpone rather than solve the feedback loop.

## Scenario 4: Counter is incorrect under load

**Question:** A global view counter loses increments.

**Strong solution:** A read–modify–write race causes lost updates. Use an atomic database increment, a concurrency-safe in-memory primitive for local approximate counts, or append events and aggregate asynchronously. Decide whether an exact real-time total is required. At high scale, shard counters and accept bounded staleness. Protect event ingestion with idempotency if duplicates matter.

## Scenario 5: Design a task scheduler

**Strong solution:** Store task definition, schedule, state, retry policy, and unique execution ID durably. Scheduler nodes partition or lease due tasks; fencing tokens prevent stale owners from committing. Workers pull from a durable queue, heartbeat long work, and make handlers idempotent. Define at-least-once behavior, retry/backoff, dead-letter policy, cancellation, time zones, clock skew, recurring schedule semantics, observability, and disaster recovery.

---

# 13. Rapid-Fire Revision Bank

## OOP

1. Explain abstraction with a real API.
2. When is inheritance preferable to composition?
3. Show an LSP violation.
4. Why can a singleton harm tests?
5. Factory vs builder?
6. Strategy vs state pattern?
7. What makes an object immutable?
8. Equality vs identity?
9. Explain dependency inversion.
10. What is a “God object,” and how would you split it?

## DBMS

1. Primary key vs unique constraint?
2. 3NF vs BCNF?
3. When would you denormalize?
4. Clustered vs secondary index?
5. Why can an index slow writes?
6. What is a covering index?
7. Dirty read vs phantom read?
8. Optimistic vs pessimistic concurrency?
9. Why can snapshot isolation allow write skew?
10. Replication vs sharding?
11. Offset vs cursor pagination?
12. What makes a retryable transaction safe?

## OS

1. Process vs thread?
2. Context switch vs mode switch?
3. Mutex vs semaphore?
4. Deadlock vs livelock?
5. Paging vs segmentation?
6. Page fault vs TLB miss?
7. What is thrashing?
8. User-level vs kernel-level threads?
9. Why does locality matter?
10. What is copy-on-write?

## CN

1. Switch vs router?
2. TCP vs UDP?
3. Flow vs congestion control?
4. DNS resolution path?
5. What does TLS protect?
6. Reverse proxy vs load balancer?
7. What is NAT?
8. HTTP 1.1 vs 2 vs 3?
9. Why does `TIME_WAIT` exist?
10. What happens after packet loss?

## DSA and design

1. Expected vs amortized complexity?
2. Heap vs balanced BST?
3. When does greedy fail?
4. How do you detect a graph cycle?
5. Cache-aside failure modes?
6. Why are retries dangerous?
7. What does idempotency require?
8. Strong vs eventual consistency?
9. Queue vs event log?
10. How do you find a bottleneck?

---

# 14. Mock Interview Sets

## Beginner set

1. Explain the four pillars of OOP with one example.
2. What are primary and foreign keys?
3. Process vs thread?
4. TCP vs UDP?
5. Array vs linked list?
6. Write SQL to count employees in each department.
7. Explain what happens when a browser requests a website.
8. What is a race condition?
9. Authentication vs authorization?
10. Describe one project end to end.

## Intermediate set

1. Refactor a discount engine using SOLID principles.
2. Design indexes for an order-history query and justify column order.
3. Explain transaction anomalies and choose an isolation level for booking.
4. Implement or describe an LRU cache.
5. Diagnose an application whose memory steadily grows.
6. Explain DNS, TCP/QUIC, TLS, and HTTP in one request.
7. Design an idempotent payment endpoint.
8. Compare cache-aside and write-through caching.
9. Design a bounded producer–consumer queue.
10. Explain a deployment strategy with safe rollback.

## Advanced set

1. Explain write skew under snapshot isolation and prevent it.
2. Design a multi-region rate limiter and state its accuracy trade-offs.
3. Handle a flash sale without overselling inventory.
4. Explain retry storms and design a resilient dependency client.
5. Design a high-volume notification system with ordering, retry, and preferences.
6. Compare fan-out-on-write and fan-out-on-read for a feed.
7. Diagnose high P99 latency with normal CPU and average latency.
8. Design a durable distributed task scheduler.
9. Explain how virtual memory, page cache, and database buffer pools interact.
10. Threat-model a public file-upload service.

---

# 15. Final Interview Checklist

Before the interview, make sure you can:

- Explain every core concept without jargon in under 60 seconds.
- Expand each answer with trade-offs and a concrete example.
- Write joins, grouping, window functions, and transaction-safe SQL.
- Analyze time and space complexity before coding.
- Use two pointers, sliding windows, hashing, BFS/DFS, heaps, binary search, and basic DP.
- Explain a web request from browser through DNS, transport, TLS, server, database, and back.
- Diagnose races, deadlocks, memory growth, high CPU, and high latency methodically.
- Design APIs with validation, pagination, idempotency, authorization, and errors.
- Discuss caching, queues, replication, sharding, rate limiting, and failure recovery.
- Tell precise project stories using measurable results and honest ownership.

The best interview answers are structured and conditional: “Given these requirements, I would choose X because…, but if Y changes, I would choose Z.” That shows engineering judgment rather than memorization.

---

# 16. OOP Deep-Dive Interview Module

## 16.1 From requirements to objects

A weak object model turns every noun in a requirement into a class. A stronger model starts from **responsibilities, invariants, ownership, and change patterns**.

Suppose an application manages library loans. Candidate concepts include `Book`, `BookCopy`, `Member`, `Loan`, and `FinePolicy`. A title such as *Operating Systems* is not the same thing as a physical copy. Modeling only `Book` can make it impossible to represent two copies with different availability or condition. A `Loan` should represent the time-bounded relationship between one member and one copy. A `FinePolicy` may be separate because its rules change independently.

Ask these questions when designing classes:

1. What invariant must this object protect?
2. Which object owns this state and controls its lifecycle?
3. Which rules change independently?
4. Does the object have behavior, or is it merely a data container?
5. Is the relationship truly “is-a,” or only “uses-a”?
6. What must be atomic when multiple callers act concurrently?

## 16.2 Tell, don't ask

“Tell, don't ask” means asking an object to perform behavior instead of extracting its state and manipulating it elsewhere.

```text
Weak:
if order.status == PENDING:
    order.status = CANCELLED
    inventory.release(order.items)

Stronger:
order.cancel(cancellationPolicy)
```

The stronger form lets `Order` protect legal state transitions. It does not mean objects should perform every external side effect themselves. Domain behavior can return events or commands that an application service coordinates.

## 16.3 Anemic vs rich domain models

An **anemic model** contains mostly getters and setters while services hold nearly all rules. This may be adequate for simple CRUD applications. A **rich domain model** places meaningful behavior near the state and invariants it governs. It becomes valuable when the domain has complex transitions and rules.

Do not force rich objects around every database table. Persistence shape, API shape, and domain shape serve different purposes and need not be identical.

## 16.4 Domain entities and value objects

- An **entity** has identity that persists across state changes: a customer or order.
- A **value object** is defined by its attributes: money, date range, or address in a particular context.

Good value objects are often immutable and validate themselves. `Money(100, "INR")` is safer than passing a decimal everywhere because it makes currency explicit and can prevent invalid arithmetic.

## 16.5 Method contracts

A method contract includes:

- Preconditions the caller must satisfy.
- Postconditions guaranteed after success.
- Invariants that remain true.
- Failure behavior and exceptions.
- Side effects and concurrency expectations.

LSP is easiest to understand through contracts. A subtype cannot demand more than its parent promised callers would need to provide, and it cannot guarantee less than its parent promised to return.

## 16.6 Exception design

Use exceptions for failures that interrupt the normal contract, not as routine branching. Distinguish domain failures such as `InsufficientFunds` from infrastructure failures such as a network timeout. Preserve the original cause and add useful context without exposing credentials or sensitive data.

Questions to discuss:

- Is the error recoverable by this caller?
- Should it be retried, translated, logged, or propagated?
- Will a broad catch accidentally hide programmer errors?
- Does cleanup run reliably through `finally`, RAII, or structured resource management?

## 16.7 Generics, covariance, and contravariance

Generics provide type-safe reusable algorithms and containers. Variance describes subtype relationships between constructed generic types.

- **Covariance:** if `Cat` is an `Animal`, a producer of `Cat` may be usable as a producer of `Animal`.
- **Contravariance:** a consumer that can accept any `Animal` can accept a `Cat`.
- **Invariance:** neither substitution is allowed, often because the type both consumes and produces values.

A mutable `List<Cat>` cannot generally be treated as `List<Animal>` because someone could insert a `Dog`, breaking the original list's type guarantee.

## 16.8 Additional OOP interview questions with model answers

**Q1. Why are getters and setters not sufficient encapsulation?**  
They may expose the exact representation and allow invalid transitions. Methods such as `withdraw`, `reschedule`, or `markDelivered` communicate intent and enforce rules.

**Q2. When would you use an abstract class?**  
When closely related types share stable state or implementation and a common lifecycle. If callers need only a capability contract across unrelated types, an interface is usually better.

**Q3. Can the Open/Closed Principle lead to overengineering?**  
Yes. Creating extension points before a credible variation exists adds indirection and maintenance cost. Abstract around demonstrated volatility, not every hypothetical future.

**Q4. What is the Fragile Base Class problem?**  
A seemingly safe base-class change can alter subclasses because they rely on inherited internals or call sequences. Keep base contracts narrow, prefer composition, and avoid calling overridable methods from constructors.

**Q5. What is double dispatch?**  
Behavior selection depends on the runtime types of two objects. Visitor is a common simulation in single-dispatch languages, but it trades easy addition of operations against harder addition of new element types.

**Q6. Is a DTO a bad design?**  
No. Data Transfer Objects intentionally carry data across process or layer boundaries. The problem is using transport objects as the entire domain model when important invariants disappear.

**Q7. What makes dependency injection different from a service locator?**  
Injection makes dependencies explicit in constructors or method parameters. A service locator lets code pull hidden dependencies from a global registry, making contracts and tests less clear.

**Q8. How should equality be defined?**  
For value objects, compare defining values. For entities, compare stable identity according to lifecycle rules. Equality must be reflexive, symmetric, transitive, consistent, and compatible with hashing.

## 16.9 Advanced OOP scenarios

### Scenario A: Payment providers

**Question:** An application supports multiple payment gateways with different request types, errors, refund rules, and webhook formats.

**Solution:** Expose a domain-facing gateway interface with operations the application actually needs. Put vendor translation in adapters. Use separate provider-specific webhook adapters that authenticate and normalize incoming events. Model idempotency and payment state transitions centrally. Avoid a lowest-common-denominator interface so generic that vendor rules leak everywhere. Capability interfaces may separate authorization, capture, refund, and tokenization.

### Scenario B: Undo/redo editor

**Solution:** Represent edits as command objects with execute and inverse/undo behavior, or store immutable document states/deltas. Maintain undo and redo stacks. Define how commands merge, how irreversible operations behave, and how memory is bounded. For collaborative editing, local command stacks alone are insufficient; conflict transformation or CRDT-style approaches may be needed.

### Scenario C: Thread-safe bank account object

**Solution:** Encapsulating fields as private does not make an object thread-safe. Protect compound invariants using one synchronization policy, or make state immutable and replace it atomically. Transfers spanning accounts require ordered coordination. Document whether methods are thread-safe rather than letting callers guess.

---

# 17. DBMS and SQL Deep-Dive Module

## 17.1 How database storage is organized

Databases commonly read and write fixed-size **pages**, not individual logical rows directly. A buffer pool caches database pages in memory. A query can be slow even with few returned rows if it must inspect many pages. Row layout, indexes, clustering, compression, and access locality all affect I/O.

### Write-ahead logging

With write-ahead logging (WAL), the log record describing a change reaches durable storage before the modified data page. After a crash, the database uses the log to redo committed changes and undo or ignore incomplete ones according to its recovery design. WAL also commonly feeds replication and point-in-time recovery.

Atomicity and durability are therefore not simply “write both rows instantly.” They emerge from logging, recovery rules, commit records, checksums, and storage guarantees.

## 17.2 Index internals and practical selection

An index should correspond to an important access path. More indexes are not always better:

- Each insert/update/delete may modify several index structures.
- Indexes occupy buffer cache and storage.
- Redundant indexes increase maintenance and optimizer choices.
- Low-selectivity columns may not justify a standalone index.

### Selectivity and cardinality

**Cardinality** is the number of distinct values. **Selectivity** describes how narrowly a predicate filters rows. An index on a boolean column alone often has low selectivity, although partial/filtered indexes can be excellent when one value is rare and frequently queried.

### Covering index

An index covers a query when all required values can be obtained from the index without fetching base-table rows, subject to visibility checks and engine behavior. Covering improves reads but widens the index and increases write cost.

### Partial and expression indexes

A partial index includes rows satisfying a predicate, such as only active jobs. An expression index stores a computed expression such as lowercase email. The query must use a compatible expression/predicate for the optimizer to benefit.

## 17.3 Optimistic and pessimistic concurrency

**Pessimistic control** locks before conflict. It fits frequent conflicts or operations where retry is expensive, but can reduce concurrency and create deadlocks.

**Optimistic control** reads a version and updates only if that version is unchanged:

```sql
UPDATE document
SET body = ?, version = version + 1
WHERE id = ? AND version = ?;
```

If zero rows change, another writer won and the caller must retry, merge, or report a conflict. Optimistic control performs well when conflicts are uncommon.

## 17.4 Constraints as correctness tools

Important constraints include `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, and `FOREIGN KEY`. Validate at the application boundary for good errors, but retain database constraints for invariants that the database can express. Multiple services, scripts, and race conditions may bypass application-only validation.

Some business rules span rows and require serializable transactions, explicit locking, materialized counters, exclusion constraints, or carefully designed data models.

## 17.5 Views, materialized views, procedures, and triggers

- A **view** stores a query definition and presents a virtual relation.
- A **materialized view** stores query results and must be refreshed.
- A **stored procedure/function** places logic near data and may reduce round trips, but can increase vendor coupling and split application logic.
- A **trigger** automatically runs on data events. It enforces centralized behavior but can create hidden side effects and debugging difficulty.

Use each deliberately and make operational behavior visible.

## 17.6 SQL semantics interviewers test

### NULL

`NULL` means unknown or absent, not zero or an empty string. SQL uses three-valued logic: true, false, and unknown. Use `IS NULL`, not `= NULL`.

`NOT IN` can behave unexpectedly if the subquery contains `NULL`; `NOT EXISTS` is often safer:

```sql
SELECT c.id
FROM customer c
WHERE NOT EXISTS (
  SELECT 1
  FROM orders o
  WHERE o.customer_id = c.id
);
```

### JOIN types

- `INNER JOIN`: matched rows only.
- `LEFT JOIN`: every left row plus matching right rows.
- `RIGHT JOIN`: symmetric right-preserving form.
- `FULL OUTER JOIN`: unmatched rows from both sides.
- `CROSS JOIN`: Cartesian product.
- Self join: a table joined to itself, often for hierarchies or comparisons.

Putting a right-table filter in `WHERE` after a left join can accidentally eliminate unmatched rows and behave like an inner join. Put the matching condition in `ON` when unmatched left rows must remain.

### Set operations

`UNION` removes duplicates; `UNION ALL` preserves them and is generally cheaper. `INTERSECT` keeps common rows and `EXCEPT`/`MINUS` subtracts rows, depending on dialect.

## 17.7 More SQL exercises with solutions

### Consecutive login days

**Question:** Find users who logged in on at least three consecutive dates.

**Approach:** Deduplicate login dates, subtract a row number from each date to create a stable group key for consecutive runs, group, and filter by count.

```sql
WITH days AS (
  SELECT DISTINCT user_id, CAST(login_time AS DATE) AS login_date
  FROM login_event
), grouped AS (
  SELECT user_id, login_date,
         login_date - INTERVAL '1 day' *
           ROW_NUMBER() OVER (
             PARTITION BY user_id ORDER BY login_date
           ) AS grp
  FROM days
)
SELECT user_id, MIN(login_date), MAX(login_date), COUNT(*)
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

Date arithmetic syntax varies by database.

### Employees earning more than their managers

```sql
SELECT e.name AS employee_name, m.name AS manager_name
FROM employee e
JOIN employee m ON m.id = e.manager_id
WHERE e.salary > m.salary;
```

### Running account balance

```sql
SELECT account_id, transaction_time, amount,
       SUM(amount) OVER (
         PARTITION BY account_id
         ORDER BY transaction_time, transaction_id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_balance
FROM account_transaction;
```

The tie-breaker makes ordering deterministic.

### Remove duplicates but retain one row

First define exactly what makes rows duplicates and which one should survive. Rank them, inspect the result, then delete rows whose rank exceeds one inside a controlled transaction.

```sql
WITH ranked AS (
  SELECT id,
         ROW_NUMBER() OVER (
           PARTITION BY email ORDER BY created_at, id
         ) AS rn
  FROM users
)
SELECT * FROM ranked WHERE rn > 1;
```

In an interview, show the selection first. Delete syntax varies and production deletion needs backup, batching, foreign-key analysis, and a new uniqueness constraint to prevent recurrence.

## 17.8 Database scenario extensions

### Scenario A: Hot counter row

**Question:** Thousands of requests update one row per second.

**Solution:** The row becomes a serialization hotspot. Decide whether exact synchronous totals are necessary. Options include sharded counters, append-only events with asynchronous aggregation, per-node counters, or a specialized atomic store. If exactness is essential, accept coordination cost or redesign the invariant. Periodically reconcile derived counts with source events.

### Scenario B: Multi-tenant SaaS database

**Solution:** Choices include shared tables with `tenant_id`, separate schemas, or separate databases. Shared tables are operationally efficient but require strict tenant-aware keys, indexes, authorization, row-level policy where appropriate, and protection from noisy neighbors. Separate databases improve isolation but complicate migrations, pooling, and analytics. Enterprise tenants may justify a hybrid.

### Scenario C: Online data repair

**Solution:** Define the invariant and source of truth, take a backup or recovery point, write an idempotent repair, process bounded batches, record progress, rate-limit, measure replication and load, and verify counts/checksums. Prevent concurrent code from recreating corruption. Use dry-run output before mutation.

### Scenario D: Database connection exhaustion

**Solution:** A connection is a scarce server resource. Inspect leak paths, pool sizes, acquisition latency, transaction duration, slow queries, and per-instance multiplication. Bound pools, release in structured cleanup, reject or queue excess work, and avoid scaling application replicas without considering total database connections.

---

# 18. Operating Systems and Concurrency Deep-Dive Module

## 18.1 Scheduling details

Preemptive scheduling can interrupt a task; cooperative scheduling depends on tasks yielding. Real general-purpose schedulers balance responsiveness, fairness, affinity, priority, and throughput rather than implementing one textbook algorithm exactly.

### CPU-bound and I/O-bound workloads

CPU-bound tasks spend most of their time computing. I/O-bound tasks frequently wait for storage, network, or user input. A scheduler can run another task while one waits. Excess threads do not create more CPU capacity and may increase context switching and contention.

### Priority inversion

A high-priority task waits for a lock held by a low-priority task, while medium-priority tasks keep preventing the low-priority task from running. Priority inheritance temporarily raises the lock owner's priority to reduce the inversion.

## 18.2 Memory consistency and synchronization

Compilers and CPUs can reorder operations as long as single-thread behavior appears valid. Without proper synchronization, another thread may observe surprising order or stale values. Locks and atomic operations establish language-defined ordering relationships.

### Atomicity, visibility, ordering

- **Atomicity:** an operation is indivisible with respect to relevant observers.
- **Visibility:** one thread's updates become observable to another.
- **Ordering:** operations appear in a guaranteed relative sequence.

A field marked for visibility does not automatically make a multi-step invariant atomic. For example, checking a balance and then decrementing it still needs compound synchronization.

### Compare-and-swap (CAS)

CAS changes a value only if it still equals an expected value. It supports many lock-free algorithms:

```text
repeat:
  old = value
  new = transform(old)
until CAS(value, old, new) succeeds
```

Challenges include retries under contention and the ABA problem, where a value changes from A to B and back to A. Version tags or other reclamation techniques may be needed.

## 18.3 Thread safety classifications

- Immutable: state never changes after safe publication.
- Stateless: no mutable instance state.
- Thread-confined: used by only one thread.
- Guarded by a lock: all access follows one lock policy.
- Concurrent/lock-free structure: implements safe internal coordination.

Thread-safe components do not automatically compose into a thread-safe multi-step operation.

## 18.4 Memory allocation and garbage collection pauses

Managed runtimes allocate quickly, often through thread-local regions, but collection cost depends on live objects, allocation rate, heap size, references, and collector design. A memory leak in a garbage-collected language means objects remain reachable even though the application no longer needs them.

Common retention sources:

- Unbounded caches and queues.
- Event listeners never removed.
- Static/global collections.
- Thread-local values.
- Closures capturing large object graphs.
- Pending tasks and forgotten timers.

## 18.5 File system and durability nuance

Application buffers, language runtime buffers, OS page cache, device caches, and physical media form a chain. “The write call returned” does not always mean data is on durable media. Correct durable replacement commonly involves writing a temporary file, flushing it, atomically renaming it, and sometimes flushing the containing directory, with platform-specific details.

## 18.6 Additional OS questions

**Q1. Why can more threads reduce performance?**  
They increase context switches, cache invalidation, memory use, lock contention, and scheduler overhead. Choose concurrency from workload and measured bottlenecks.

**Q2. What is false sharing?**  
Independent variables used by different cores occupy the same cache line. Writes cause unnecessary cache-line invalidation even without a logical data race. Padding or layout changes can help.

**Q3. Blocking vs nonblocking I/O?**  
Blocking I/O suspends the calling execution context until progress. Nonblocking I/O reports what can be done now and is often paired with readiness/completion notification and an event loop.

**Q4. What is memory mapping?**  
A file or device is mapped into virtual address space so access occurs through memory operations and page faults. It can simplify random access and sharing but needs careful durability and error handling.

**Q5. What is a kernel panic?**  
An unrecoverable kernel-level error that stops or restarts the system to avoid unsafe continuation. It differs from a user process crash, which the OS isolates.

## 18.7 Advanced concurrency scenarios

### Scenario A: Readers see partially initialized data

**Solution:** Publishing an object reference without the language's required synchronization can let another thread observe stale/default fields. Construct fully, then safely publish through a lock, atomic/volatile reference with the correct semantics, concurrent collection, static initialization, or another documented happens-before mechanism.

### Scenario B: Thread pool starvation

**Solution:** Tasks in a bounded pool submit child tasks to the same pool and block waiting for them, leaving no worker available for the children. Avoid blocking dependency cycles, use structured async composition, separate appropriately sized pools by workload, or redesign work scheduling. Inspect queued work and worker stacks.

### Scenario C: Cache stampede

**Solution:** When a popular entry expires, many threads recompute it simultaneously. Use per-key request coalescing/single-flight, stale-while-revalidate, randomized TTLs, proactive refresh, or bounded locking. Ensure failed refresh does not leave a lock or permanently poison the cache.

### Scenario D: Fork in a multithreaded process

**Solution:** After `fork`, only the calling thread exists in the child, but copied lock state may indicate a vanished thread owns a lock. Restrict child operations to safe functions and promptly execute a new program, or use a process-spawning facility designed for the platform/runtime.

---

# 19. Computer Networks Deep-Dive Module

## 19.1 Routing fundamentals

Routers forward packets using the most specific matching network prefix. A forwarding table determines the next hop; routing protocols build and exchange reachability information.

- Interior protocols operate within an administrative system.
- BGP exchanges routes between autonomous systems and is driven by policy as well as path information.
- IP forwarding is generally best effort: packets may be delayed, duplicated, reordered, or dropped.

### MTU and fragmentation

The Maximum Transmission Unit limits packet size on a link. Oversized IP packets may require fragmentation or path-MTU discovery. Broken filtering of discovery messages can produce connections that establish but stall on larger transfers. Modern applications also avoid oversized UDP datagrams because one lost fragment can invalidate the entire datagram.

## 19.2 TCP details interviewers value

### Reliability does not mean application success

TCP can confirm that bytes reached the peer's transport stack, not that the application processed or committed the business operation. Application-level acknowledgments and idempotency remain necessary.

### Retransmission

TCP infers loss using timers and acknowledgment patterns. Retransmission increases latency. Packet loss on a high-latency path can be especially costly, while excessive buffering can create **bufferbloat**, yielding high latency despite little packet loss.

### Keepalive and heartbeats

TCP keepalive can detect some dead peers, often slowly. Application heartbeats can validate that the remote application and its dependencies are responsive. Both must be tuned to avoid unnecessary traffic and false positives.

## 19.3 Load balancing algorithms

- Round robin: simple even distribution.
- Weighted round robin: accounts for differing capacity.
- Least connections: useful when connection durations vary.
- Consistent hashing: limits remapping when backend membership changes.
- Locality-aware routing: improves latency and controls cross-zone traffic.

Health checks must not route requests to an instance before it is ready. Connection draining lets in-flight work finish during removal.

## 19.4 Proxy and header trust

Reverse proxies may add client-address and protocol headers. Applications must trust these only from known proxies; accepting arbitrary forwarded headers lets clients spoof identity or scheme. Define the trusted proxy chain and normalize headers once.

## 19.5 HTTP caching scenarios

### Freshness and validation

`Cache-Control: max-age` defines freshness. Once stale, a cache can revalidate with `If-None-Match` and an `ETag`; a `304 Not Modified` avoids transferring the full body. `Vary` makes cache selection depend on request headers but excessive variation fragments the cache.

Never cache personalized responses under a shared key. Understand `private`, `public`, `no-cache` (revalidate), and `no-store` (do not store); `no-cache` does not mean the same thing as `no-store`.

## 19.6 Additional CN questions

**Q1. Why can ping work while an application fails?**  
Ping commonly uses ICMP, while the application uses a different protocol and port. Firewalls, DNS, TLS, proxy policy, or the application itself can fail independently.

**Q2. Why can an application connect by IP but not hostname?**  
DNS resolution, search domains, split-horizon records, IPv4/IPv6 selection, TLS certificate name checks, or virtual-host routing may be involved.

**Q3. What is anycast?**  
Multiple locations announce the same IP prefix, and routing directs clients toward a suitable location. It improves global reachability but route changes and stateful sessions need careful handling.

**Q4. Stateful vs stateless firewall?**  
A stateless firewall evaluates packets individually. A stateful firewall tracks connection state and can allow return traffic based on an established flow.

**Q5. Why does DNS use both UDP and TCP?**  
Traditional queries commonly use UDP for low overhead, while TCP supports cases such as large responses and zone transfer. Modern encrypted DNS transports introduce additional options.

## 19.7 Network troubleshooting scenarios

### Scenario A: Intermittent TLS failures

**Solution:** Check certificate validity, name and chain, clock skew, SNI routing, supported versions/ciphers, load balancer configuration, certificate rotation consistency, and whether only some backend/edge nodes are misconfigured. Capture exact handshake errors rather than reporting “network issue.”

### Scenario B: Connection works for small responses but hangs for large ones

**Solution:** Suspect path MTU discovery, fragmentation filtering, proxy/body limits, flow-control bugs, or timeout mismatch. Compare packet sizes, retransmissions, and behavior across routes. Test with controlled payload sizes.

### Scenario C: WebSocket disconnects every minute

**Solution:** Look for load-balancer or NAT idle timeout, missing heartbeat, proxy upgrade configuration, token expiry, deployment draining, or mobile-network changes. Reconnect with backoff and resume using the last acknowledged message ID.

---

# 20. DSA Advanced Preparation Module

## 20.1 A disciplined coding-interview process

1. Restate the problem and clarify inputs, outputs, limits, duplicates, ordering, and mutation.
2. Work through a small example, including an edge case.
3. Give the brute-force solution and complexity.
4. Identify the repeated work or structural property.
5. Propose the improved algorithm and justify correctness.
6. Code in small coherent steps with descriptive names.
7. Dry-run normal, minimum, maximum, duplicate, and failure cases.
8. State final time and auxiliary-space complexity.

An optimal algorithm with no explanation can score worse than a slightly less optimal solution with clear reasoning and correct trade-offs.

## 20.2 Dynamic programming framework

For DP, explicitly answer:

- What does `dp[state]` mean?
- What decisions or transitions lead to it?
- What are the base cases?
- In what order are states computed?
- What is the answer state?
- Can memory be compressed without losing needed history?

### Example: coin change minimum coins

Let `dp[x]` be the fewest coins needed to form amount `x`. Initialize `dp[0] = 0` and other states to infinity. For each amount and coin, relax `dp[x] = min(dp[x], dp[x-coin] + 1)` when valid. Complexity is O(amount × number of coin types), which is pseudo-polynomial because it depends on numeric amount.

## 20.3 Graph algorithms selection guide

- Unweighted shortest path: BFS.
- Nonnegative weighted shortest path: Dijkstra.
- Negative edges: Bellman–Ford; detect reachable negative cycles.
- All-pairs on small/dense graphs: Floyd–Warshall.
- Minimum spanning tree: Kruskal or Prim.
- Dependency ordering: topological sort.
- Strongly connected components: Kosaraju or Tarjan.
- Connectivity under incremental unions: union–find.

Do not use Dijkstra with negative edge weights; its greedy finalization assumption fails.

## 20.4 Trees

Important interview themes:

- Recursive definition and base cases.
- Preorder, inorder, postorder, and level-order traversal.
- Height-balanced trees.
- Binary search tree ordering and duplicate policy.
- Lowest common ancestor.
- Serialization/deserialization.
- Tries for prefixes.

Recursive solutions consume call-stack space proportional to height. A skewed tree can make that O(n), so mention iterative alternatives when stack depth matters.

## 20.5 Advanced coding scenarios

### Scenario A: Median from a stream

Maintain a max-heap for the lower half and a min-heap for the upper half. Rebalance so sizes differ by at most one and ordering is preserved. Insert in O(log n); median is O(1). Clarify numeric overflow when averaging and whether deletion/sliding windows are required.

### Scenario B: Autocomplete

Use a trie for prefix navigation. Store top suggestions at nodes for low-latency reads, updated synchronously or asynchronously. Rank by frequency, recency, personalization, and safety policy. At large scale, shard by prefix carefully because popular prefixes are hotspots. A plain trie answer is only the algorithmic starting point.

### Scenario C: Detect duplicate files

Group by size first, then hash likely duplicates in chunks, and finally compare bytes to protect against collision if exactness is essential. Do not read every file fully before applying cheap filters. Handle links, permissions, changing files, and memory limits.

### Scenario D: Sliding-window maximum

Maintain a deque of candidate indices with decreasing values. Remove indices outside the window from the front and smaller values from the back. Each index enters and leaves once, producing O(n) time and O(k) space.

### Scenario E: Randomized set

For average O(1) insertion, deletion, and uniform random selection, combine a dynamic array with a map from value to array index. Delete by swapping with the last element and updating its index, then pop. Clarify duplicates and cryptographic randomness requirements.

---

# 21. System Design Deep-Dive Module

## 21.1 Back-of-the-envelope estimation

Interview estimates need useful order of magnitude, not false precision.

Example: 10 million daily active users, each making 20 reads per day:

```text
200 million reads/day
Average ≈ 2,315 reads/second
Peak at 10× average ≈ 23,000 reads/second
```

If one record averages 2 KB, 100 million new records/year require roughly 200 GB of raw data before indexes, replication, metadata, and backups. Say which factors you omitted.

Estimate:

- Average and peak queries per second.
- Read/write ratio.
- Payload size and bandwidth.
- Retention and storage growth.
- Cache working set.
- Fan-out or amplification.

## 21.2 Partition-key selection

A good partition key distributes storage and traffic, supports primary access patterns, and remains stable. Poor choices cause hotspots:

- Timestamp-only keys direct new writes to one partition.
- Country keys can be extremely uneven.
- Celebrity user IDs can dominate traffic.
- Random keys distribute well but make range scans harder.

Compound or hashed keys, time buckets, virtual shards, and adaptive splitting are possible mitigations.

## 21.3 Consistent hashing

Consistent hashing maps keys and nodes onto a logical ring so adding or removing a node remaps only part of the keyspace. Virtual nodes improve balance. Real systems also consider node capacity, replication placement, failure domains, hot keys, and gradual movement.

## 21.4 Distributed coordination

### Leases and fencing tokens

A lease grants temporary ownership, but a paused owner may resume after expiry and still act. A monotonically increasing fencing token lets the protected resource reject stale owners. Timeouts alone do not establish exclusive correctness.

### Leader election

A leader coordinates a responsibility, but the system must handle election, membership, split brain, lost heartbeats, and stale leaders. Consensus systems provide stronger primitives than an improvised shared flag.

### Clock problems

Wall clocks can jump due to synchronization or administrative changes. Use monotonic clocks for measuring durations. Across machines, timestamps alone do not prove causality or total order. Distributed designs need explicit versioning, logical clocks, consensus order, or tolerant semantics.

## 21.5 Data pipelines

A robust pipeline defines:

- Source and schema ownership.
- Delivery and ordering guarantees.
- Event time versus processing time.
- Deduplication keys.
- Late and out-of-order event policy.
- Checkpointing and replay.
- Schema evolution.
- Backfill process.
- Data quality monitoring.

Reprocessing must not silently double-count outputs. Version transformations and make sinks idempotent or replace bounded partitions atomically.

## 21.6 Expanded system-design scenarios

### Scenario A: Search autocomplete service

Requirements include low latency, prefix matching, popularity ranking, language/region support, freshness, and abuse filtering. Build suggestions from query/product streams into a prefix index. Replicate the read index in memory near users. Cache popular prefixes. Separate offline ranking from rapid trend overlays. Version indexes for atomic rollout and retain a fallback version.

### Scenario B: Metrics monitoring platform

Agents batch and send samples to regional ingestion endpoints. Authenticate tenants, enforce quotas, write to a durable log, aggregate/downsample by time window, and store in a time-series-oriented system. Partition by tenant/metric/time while controlling hot tenants. Queries use recent high-resolution data plus older rollups. Alert evaluation needs defined lateness and missing-data semantics.

### Scenario C: Collaborative document editing

Maintain a persistent bidirectional session, durable operation log, access checks, document snapshots, and presence as ephemeral state. Resolve concurrent edits with operational transformation or CRDTs, clearly defining ordering and offline merge semantics. Assign operation IDs for deduplication and preserve history for recovery.

### Scenario D: Video upload and processing

Clients upload directly to object storage using short-lived authorized URLs and multipart uploads. A completion event starts virus/safety checks, metadata extraction, transcoding, thumbnails, and packaging. Workflows are idempotent, retryable, and observable. Store state transitions durably; deliver results through a CDN. Apply quotas and lifecycle cleanup to abandoned uploads.

### Scenario E: Ride-matching service

Ingest driver locations at high frequency, index approximate nearby availability geographically, and tolerate slightly stale position data. Matching considers distance, ETA, vehicle type, acceptance probability, and fairness. Reservation uses short leases to avoid assigning one driver twice. Partition geographically but handle boundary queries and hotspot events. Safety, privacy, and audit requirements are first-class.

### Scenario F: Distributed unique IDs

Options include database sequences, random UUIDs, time-based IDs with worker identifiers, or allocation ranges. Discuss uniqueness, sortability, information leakage, coordination, clock rollback, index locality, and collision probability. There is no universal best ID.

---

# 22. Security and Reliability Deep-Dive Module

## 22.1 Threat-modeling interview framework

1. Identify valuable assets: accounts, money, data, availability, reputation.
2. Draw entry points, data flows, and trust boundaries.
3. Identify attacker capabilities and abuse cases.
4. Prioritize by likelihood and impact.
5. Choose preventive, detective, and recovery controls.
6. Verify controls through tests, logging, reviews, and exercises.

Security answers should mention both prevention and detection. A control that silently fails for months is weak.

## 22.2 Encryption concepts

- Encryption protects confidentiality.
- A cryptographic hash provides a fixed-size digest and should resist preimage and collision attacks for its purpose.
- A MAC authenticates integrity using a shared secret.
- A digital signature provides integrity/authenticity using a private signing key and public verification key.
- Encoding such as Base64 is not encryption.

### Data at rest and in transit

TLS protects data in transit between its endpoints. Storage encryption protects lost media or snapshots but may not protect against a compromised application with decryption access. Field-level encryption can reduce exposure but complicates search, indexing, and key management.

Key management, rotation, access logging, backup encryption, and deletion are as important as algorithm choice.

## 22.3 Authorization models

- **RBAC:** permissions derive from roles; understandable but can cause role explosion.
- **ABAC:** policy uses attributes of subject, resource, action, and context; flexible but harder to reason about.
- **ReBAC:** decisions derive from relationships, useful for sharing and organizational graphs.

Default deny, central policy definitions, server-side enforcement, tenant isolation, and audit logs are recurring requirements.

## 22.4 Reliability mathematics and SLOs

If independent serial dependencies must all succeed, overall availability is the product of their availabilities. Several “three nines” dependencies in a synchronous chain can yield less than three nines overall. Parallel redundancy can improve availability only when failures are sufficiently independent and failover works.

An SLO such as 99.9% successful requests over 30 days implies an error budget of 0.1%. Error budgets guide the balance between release velocity and reliability work. Define what counts as success, which users and requests are included, and how latency thresholds apply.

## 22.5 Incident response scenario

**Question:** Database latency is rising and error rate begins to spike.

**Solution:** Declare and assign incident roles, measure user impact, freeze risky changes, and inspect saturation, slow queries, connection pools, lock waits, replication, and recent deploys. Reduce load with cache, rate limits, degraded features, or traffic shaping; cancel pathological queries if safe. Scale only if the bottleneck can use added capacity. Communicate on a fixed cadence. After recovery, document timeline, contributing conditions, detection/response gaps, and owned actions.

## 22.6 Abuse scenarios

### Credential stuffing

Use breached-password checks, rate limits by multiple signals, MFA, anomaly detection, secure recovery, session alerts, and careful failure messages. IP blocking alone harms shared networks and is easy to evade.

### Enumeration

Uniform outward responses and timing for login/recovery reduce account discovery. Rate-limit, monitor patterns, and avoid sequential public identifiers when exposure matters. Internal logs can retain specific diagnostic reasons securely.

### Webhook receiver

Verify a provider signature over the exact raw payload, validate timestamp/replay window, use event IDs for deduplication, acknowledge quickly after durable acceptance, process asynchronously, and support out-of-order delivery. Do not rely on source IP alone unless the provider explicitly supports it as an additional control.

---

# 23. Interview Answer Patterns and Common Traps

## 23.1 Patterns for strong answers

### Comparison question

Use this structure:

1. Define both concepts.
2. State the primary dimension of difference.
3. Give one use case for each.
4. Discuss costs and exceptions.

Example: “A process emphasizes isolation; a thread emphasizes shared execution within one process. Threads communicate cheaply but require synchronization. Processes cost more to coordinate but contain failures better.”

### “How does it work?” question

Explain the normal path, relevant state, failure path, and one optimization. For TCP: handshake, byte stream state, acknowledgments/retransmission, teardown, and congestion behavior.

### Design question

Clarify scale and correctness first. State the simplest design that satisfies them, then identify where it breaks and evolve it. Interviewers want reasoning, not a diagram filled with fashionable components.

### Debugging question

Do not jump directly to a fix. State:

- What evidence would distinguish hypotheses?
- Which metrics/logs/traces/profiles would you inspect?
- What recently changed?
- What mitigation safely reduces impact?
- How would you confirm recovery and prevent recurrence?

## 23.2 Frequent interview mistakes

1. Giving a definition without a use case or trade-off.
2. Using absolute claims such as “NoSQL is faster” or “UDP is unreliable and TCP is always safe.”
3. Ignoring concurrency, retries, partial failure, or duplicates.
4. Choosing a database before describing access patterns.
5. Writing code before clarifying edge cases.
6. Claiming O(1) without saying expected or amortized where relevant.
7. Treating authentication as authorization.
8. Adding caches without explaining invalidation.
9. Saying “exactly once” without defining the boundary and mechanism.
10. Hiding uncertainty instead of stating assumptions.
11. Describing team work as personal work or vice versa.
12. Optimizing before identifying the bottleneck.

## 23.3 Follow-up questions interviewers may ask

After nearly any design, expect:

- What happens when this component fails?
- How do you avoid duplicate work?
- How do you deploy or migrate it safely?
- How do you monitor it?
- What is the consistency model?
- Where is the bottleneck at 10× scale?
- How do you secure it?
- How do you test it?
- What would you simplify at one-tenth the scale?
- Which requirement would change your choice?

---

# 24. Eight-Week Preparation Roadmap

## Week 1: Foundations and baseline

- Review complexity, arrays, strings, hashing, stacks, and queues.
- Review OOP pillars and SOLID with one real example each.
- Explain one résumé project end to end.
- Solve 10–15 easy coding questions without rushing.

## Week 2: DBMS and SQL

- Keys, normalization, joins, aggregation, subqueries, and window functions.
- Transactions, anomalies, isolation, locking, MVCC, and indexes.
- Write SQL by hand and inspect sample query plans.
- Practice booking, transfer, migration, and slow-query scenarios.

## Week 3: Operating systems and concurrency

- Processes, threads, scheduling, virtual memory, paging, and files.
- Mutexes, semaphores, conditions, atomics, deadlocks, and thread pools.
- Implement or explain producer–consumer and a thread-safe cache.
- Practice CPU, memory, and contention diagnosis.

## Week 4: Computer networks and web

- Layering, subnetting, routing, TCP/UDP, DNS, TLS, and HTTP.
- Trace a URL request until you can explain it fluidly.
- Study proxies, load balancing, caching, WebSockets, and retries.
- Diagnose latency, TLS, DNS, and timeout scenarios.

## Week 5: Algorithms

- Trees, graphs, heaps, binary search, greedy, backtracking, and DP.
- Practice pattern recognition rather than memorizing individual solutions.
- Solve at least one timed problem per day and review mistakes.
- Re-solve missed questions after several days without notes.

## Week 6: System design

- Requirements, estimates, APIs, data model, caching, queues, and partitioning.
- Design URL shortening, feeds, rate limiting, file processing, and chat.
- For each, discuss failure, consistency, security, and observability.
- Practice both 15-minute low-level and 45-minute high-level designs.

## Week 7: Security, testing, and project depth

- Review common web vulnerabilities and authorization.
- Review test layers, CI/CD, deployment, and incident response.
- Prepare eight STAR stories with measurable outcomes.
- Challenge every résumé bullet with “how, why, scale, trade-off, result?”

## Week 8: Mock interviews and revision

- Alternate coding, CS fundamentals, system design, and behavioral mocks.
- Record answers and remove filler, vague claims, and missing assumptions.
- Use the rapid-fire bank for recall, then deepen weak topics.
- Reduce new study near interview day; focus on clear explanation and sleep.

## Daily 90-minute version

```text
20 minutes: revise one core concept
40 minutes: solve one coding/SQL/design problem
20 minutes: explain the solution aloud and answer follow-ups
10 minutes: write mistakes and a next-review date
```

## Self-scoring rubric

Score each answer from 0 to 2 on five dimensions:

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Correctness | Incorrect | Mostly correct | Correct with edge cases |
| Structure | Hard to follow | Understandable | Crisp progression |
| Depth | Definition only | Example included | Trade-offs and failure modes |
| Application | Cannot apply | Guided scenario | Independently solves scenario |
| Communication | Vague | Adequate | Precise assumptions and terms |

A score below 7/10 identifies a topic to revisit. A high score should require explaining it without notes, not merely recognizing the answer while reading.

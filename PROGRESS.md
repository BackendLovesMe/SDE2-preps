# SDE-2 Preparation Progress

**Target:** Interview readiness by 12 January 2027  
**Last documented study day:** 2 January 2027  
**Progress rule:** Explained is not the same as practised or mastered.

## Daily log

| Date | Actually covered | Practical status | Next step |
|---|---|---|---|
| [2026-11-29](daily-learning/2026-11-29.md) | JavaScript async/await, forEach/map/Promise.all, sequential loop/recursion/error handling; SQL indexing, InnoDB pages, BST/B-Tree/B+ Tree, range queries and indexing trade-offs | Discussion and explanations; no independent SQL coding solution verified | B+ Tree I/O follow-up; clustered/secondary/composite indexes; SQL queries; begin HLD and LLD |

| [2026-11-30](daily-learning/2026-11-30.md) | PostgreSQL heap/TID, clustered vs secondary, composite indexes, sorting, selectivity, index methods; JD-003 analysis | Four index scenarios attempted; corrections needed; no mastery or SQL execution verified | Finish index types, latest-order query, EXPLAIN, begin HLD/LLD/DSA |

| [2026-12-01](daily-learning/2026-12-01.md) | Node.js worker threads/pools, memory leaks and nextTick vs setImmediate; TypeScript interfaces, declaration merging, unions, generics and utility types | Mock answers attempted; several corrections and explanations; not mastered | Retest TypeScript utilities/generics and Node memory leak troubleshooting; resume SQL/DSA |

| [2026-12-02](daily-learning/2026-12-02.md) | Redis internals, SCAN, cache-aside, stampede, distributed locks and distributed systems; interview experience answer | Redis speed and stampede attempted; SCAN multiple-choice correct; lock expiry explained; not mastered | Retest lock ownership/expiry, Kafka replay, Redis scaling; carry forward SQL/TS |

| [2026-12-03](daily-learning/2026-12-03.md) | CI/CD failure recovery, readiness/liveness, Node.js memory metrics, heap snapshots and unbounded Map | Three mock answers attempted (7, 7.5, 7/10); not mastered | RSS vs heap follow-up; continue shared questionnaire only |

| [2026-12-04](daily-learning/2026-12-04.md) | Node.js Map retention retest, RSS vs heapUsed follow-up; interview topic research and prioritization | Map 10/10; RSS 4/10; no mastery or DSA solution verified | Event-loop output question, RSS retest, Node.js and DSA practice; continue existing questionnaire |

| [2026-12-05](daily-learning/2026-12-05.md) | Node.js memory investigation and streams; atomic wallet update; SQL window functions; Redis rate limiter introduced | Memory 8.5/10, streams 9/10; wallet explained after no answer; window function details unverified; no mastery | Cache invalidation, wallet retest, rate limiter boundary, window queries, event loop and DSA |

| [2026-12-06](daily-learning/2026-12-06.md) | Kafka/Node mock, SQL indexing and database locking; backend assessment requirements and reported interview topics | Mock 7.5/10 overall; Kafka 5.5, Node 8, concurrency 7; pessimistic locking 9/10; optimistic explained; assessment implementation unverified | Optimistic retest, Kafka lag/order, weak indexes, DSA and production questionnaire |

| [2026-12-07](daily-learning/2026-12-07.md) | 15-question mock, API optimization, PostgreSQL indexing, TypeScript revision, greedy DSA, monitoring HLD | Mock 8.6/10; DSA and HLD explained, independent implementation/design defense unverified; interview taken, outcome unknown | HLD/LLD practice, independent DSA dry runs, Promise/TS retest, carry forward Kafka and locking |

| [2026-12-08](daily-learning/2026-12-08.md) | PostgreSQL heap/index follow-up, leaderboard/outbox revision, hotel reservation HLD review | SQL scenarios attempted; HLD corrections explained; two interviews reported, outcomes unknown; DSA prompts only; no mastery | Reservation concurrency and schema, outbox retest, independent DSA and EXPLAIN |

| [2026-12-09](daily-learning/2026-12-09.md) | Reservation normalization, seasonal pricing, write/concurrency trade-offs; e-commerce cart storage | Reservation practiced/corrected; cart explained; no independent implementation or mastery verified | Defend atomic booking, cart checkout, SQL and DSA dry runs |

| [2026-12-10](daily-learning/2026-12-10.md) | Node.js event loop, Promise failure, PostgreSQL indexing/window functions, backend fundamentals, Koko binary search | I/O scheduling 10/10; indexing 8.5 and 9/10; DSA explained, HLD mock incomplete; no mastery | Top two distinct salaries, independent Koko solution, HLD requirements and EXPLAIN |

| [2026-12-11](daily-learning/2026-12-11.md) | Notification architecture: actual Agenda scheduling vs proposed Kafka event delivery; distributed systems | Explained/reviewed; no independent implementation or mastery verified | Defend scheduling, idempotency and recovery; carry forward SQL/DSA/LLD |

| [2026-12-12](daily-learning/2026-12-12.md) | Kafka rationale, traffic buffering, partition logs, lag and configuration versioning | Kafka answer 7/10; storage understanding confirmed after explanation; versioning explained; no mastery | Offset storage, restart/replay, retention, deterministic retries; carry forward SQL/DSA/LLD |

| [2026-12-13](daily-learning/2026-12-13.md) | Browser vs Node event loop; provider retry policy; notification HLD mock prompt | Explained/corrected; mock initiated, not completed; no mastery | Independent HLD defense, retry safety, Kafka recovery and event-loop retest |

| [2026-12-14](daily-learning/2026-12-14.md) | Partial backend mock: architecture, Kafka reliability, worker threads, memory leaks; Koko retrospective | Introduction 8/10, architecture 15/20, Kafka 8/10, workers 8/10, memory 7/10; event-loop answer incomplete; no mastery | Retest heap snapshots, libuv distinction, delayed webhooks, event loop and independent coding |

| [2026-12-15](daily-learning/2026-12-15.md) | Notification HLD, provider adapters, step-level retries, outbox, SOLID, proactive alerts and pessimistic locking | Locking practiced 8/10; other topics reviewed/explained; no mastery or completed implementation verified | Retest claim recovery, outbox, retry safety and independent coding |

| [2026-12-16](daily-learning/2026-12-16.md) | Interview feedback-request wording | No new technical completion or score verified; feedback receipt unverified | Independent SQL, DSA, LLD and reliability retests |

| [2026-12-17](daily-learning/2026-12-17.md) | Layered backend security interview retrospective; product-based Node.js job research | Security explained/corrected; no independent retest, new score or mastery verified | Retest threat-to-control mapping and credential leaks; carry forward independent coding |

| [2026-12-18](daily-learning/2026-12-18.md) | Backend technical-interview shortlist and availability reply; separate referral and application acknowledgement | No new technical practice, score or mastery verified | Independent SQL, DSA, security, LLD and Kafka retests; prepare for technical interview |

| [2026-12-19](daily-learning/2026-12-19.md) | Shipping capacity binary search; normalized e-commerce schema discussion; recovered question bank | DSA explained; HLD trade-off attempted; independent solution and MVCC answer pending | Retest bounds, MVCC, SQL and backend mock |

| [2026-12-20](daily-learning/2026-12-20.md) | AWS EC2 scaling, ALB/ASG, storage, IoT/MQTT/TLS and Node streams | Scaling answer attempted/corrected; other concepts reviewed; no mastery or independent coding verified | Retest scaling, IoT failure handling, SQL/DSA and backend mock |

| [2026-12-21](daily-learning/2026-12-21.md) | Security, proactive alerts, journey tracking, AI workflow and partial Node.js mock | Four-question mock 8.9/10; Node first answer 7/10; no mastery or independent coding verified | Logging durability, finish Node mock, independent SQL/DSA |

| [2026-12-22](daily-learning/2026-12-22.md) | Bus ticket booking HLD requirements, NFRs and capacity assumptions | Phase 1 explained; independent design and coding unverified; no mastery | Complete HLD phases, then concurrency defense; carry forward Node mock, SQL and DSA |

| [2026-12-23](daily-learning/2026-12-23.md) | Job-search refinement and recruitment activity; two DSA prompts received | No new technical completion, score or mastery verified | Finish bus HLD, independently solve DSA prompts, SQL and Node mock |

| [2026-12-27](daily-learning/2026-12-27.md) | Monitoring HLD: Kafka, InfluxDB raw/aggregate storage, query path, buffering and retry reliability | Architecture and failure scenarios explained; independent defense and mastery unverified | Partition sizing, aggregation, deduplication, SQL/DSA/Node practice |

| [2026-12-29](daily-learning/2026-12-29.md) | Application acknowledgement; no new technical completion verified | No new practice or mastery verified | Messaging routing, migration validation, independent SQL/DSA and Node mock |

| [2026-12-30](daily-learning/2026-12-30.md) | Two backend application emails sent | No new technical completion or mastery verified | Independent SQL/DSA, Node mock, migration validation and messaging routing |

| [2027-01-01](daily-learning/2027-01-01.md) | One application email sent; three application acknowledgements received | No new technical completion or mastery verified | Independent SQL/DSA, Node mock, HLD defense and TypeScript LLD |

| [2027-01-02](daily-learning/2027-01-02.md) | Existing question bank cumulative assessment; SQL indexing; HR outreach wording | Q1–39 cumulative 7.1/10; Q39 8/10; Q40 unanswered; no mastery | Resume Q40, retest indexing and pooling, continue collected questions |

## Subject tracker

| Track | Confirmed learning in daily log | Not yet confirmed complete |
|---|---|---|
| SQL | Full scans, tree structures, write overhead; heap/TID and clustered/secondary explained; composite indexes, sorting and selectivity attempted; six PostgreSQL methods introduced; window functions covered (details unverified); atomic conditional wallet update explained | Independent index selection, covering/partial/spatial indexes, EXPLAIN, practical queries and window functions |
| JavaScript | Async callbacks in forEach; map + Promise.all; for...of; error handling; recursion | Confident independent implementation and failure-handling mock |
| TypeScript | Interface/type and declaration merging explained; union question answered; generics and utility types explained with examples | Independent generics and utility type implementation, any vs unknown, confident interface/type explanation |
| Node.js | nextTick/setImmediate explained; CPU offloading, worker pools and memory-leak debugging practiced; Map leak remediation practiced; CI/CD failure recovery and readiness/liveness practiced; memory investigation and streams/backpressure practiced | Independent nextTick explanation, worker pool backpressure, heap snapshot interpretation, stable heap with growing RSS (4/10 on 4 Dec); event-loop output question |
| HLD | Distributed-system fundamentals and cache-aside/stampede scenarios discussed; Redis rate limiter introduced, boundary question pending | Full requirements, scaling and major design exercises |
| Redis / distributed systems | RAM, I/O multiplexing, command execution, SCAN, cache-aside, stampede and lock ownership/expiry | Independent safe-lock implementation, TTL/invalidation, persistence, eviction, replication/cluster, Kafka replay |
| LLD | Design prompts listed; no completed LLD exercise | OOP in TypeScript, SOLID, patterns and design exercises |
| DSA | — | Missing number, Two Sum and further problems |
| Job search | Three JDs tracked; ConveGenius analyzed 30 Nov | Backend/distributed-system experience answer drafted 2 Dec; actual applications/referrals not verified |

### 6 December tracker additions
- SQL: covering/composite indexes, leftmost prefix, selectivity and sorting practiced; pessimistic locking practiced (9/10), optimistic locking explained, independent answer pending.
- Kafka: partition assignment, failure takeover and offset timing attempted; lag, ordering and replay pending.
- Node.js: mock rating 8/10; backend assessment requirements discussed, no verified implementation or test result.
- HLD/LLD/DSA: interview prompts reported only; no completed designs or DSA solutions verified.

### 7 December tracker additions
- Node.js/JS/Redis: concurrency, Promise chains and cache-aside practiced; microtask/I/O distinction, rejection propagation and cache refill races need retest.
- SQL: API optimization, PostgreSQL B-tree, composite index and keyset pagination reviewed; query execution unverified.
- TypeScript: interfaces/types/generics revised; independent implementation pending.
- DSA: greedy sorting discount example reviewed; no accepted submission verified; dry-run variables and recalculate changed inputs.
- HLD: monitoring for 12,000 servers explained, including ingestion, push/pull, Kafka, time-series storage, downsampling and queries; independent defense pending. LLD planned only.
- Interview taken; outcome unknown. No mastery claimed.

### 8 December tracker additions
- SQL: heap storage without indexes explained; composite prefix practiced; planner sequential scan follow-up pending.
- HLD: leaderboard outbox transaction corrected; hotel reservation date ranges, concurrency, hold expiry, price snapshots and reliable events reviewed. Independent defense pending; write-count optimization needs validation.
- DSA: matrix rotation, string reorganization and House Robber prompts identified; independent solutions unverified. Two interviews reported, outcomes unknown. No new standalone JS/TS/Node/LLD exercise verified.

### 9 December tracker additions
- HLD/SQL: reservation normalization, pricing rules and inventory versus ledger trade-offs practiced; cart PostgreSQL/Redis storage explained. Independent implementation pending.
- Job search: feedback reviewed; upcoming interviews noted. No new attendance or application submission verified.

### 10 December tracker additions
- Node.js/JS: event-loop output practiced; I/O immediate versus timer retest 10/10. Promise.all rejection does not cancel work; critical versus optional database failure, streams and WebSocket/SSE reviewed.
- SQL: heap/TID, composite prefix and tie-breaker practiced (8.5 and 9/10); window functions reviewed, top two distinct salaries pending. TypeORM internals and database choice discussed.
- DSA: Koko Eating Bananas explained, O(n log M); independent implementation unverified.
- HLD mock requirements unanswered; interviews scheduled but attendance/outcomes unverified. No mastery or completed LLD/standalone TypeScript exercise verified.

### 11 December tracker additions
- HLD/Node.js: notification scheduling and event-driven alternative reviewed; Kafka explicitly proposed, not implemented in the reviewed platform. Component roles, validation, provider delivery, retries and observability explained.
- Distributed systems: fundamentals and failure-handling patterns explained; independent defense pending.
- Job search: further interview round confirmed; attendance/outcome and applications unverified. No new standalone SQL, JS, TS, DSA or completed LLD exercise verified.

### 12 December tracker additions
- Kafka: rationale practiced (7/10); buffering, partition log segments and lag explained; learner identified the .log file correctly after explanation. Offset storage and restart scenario pending.
- HLD: immutable configuration versions, event-time resolution, persisted version for retries and versioned cache keys explained. Question bank reviewed, not independently answered in full.
- No new standalone coding exercise, completed LLD or recruitment outcome verified.

### 13 December tracker additions
- Node.js/JS: browser versus Node event loop, libuv, async I/O, thread pool and scheduling explained; independent execution unverified.
- HLD: bounded retries, backoff/jitter, non-retryable client errors and ambiguous timeout outcomes corrected; notification HLD mock prompt presented, independent design pending.
- No new SQL, TS, DSA or completed LLD exercise verified; no new recruitment activity found in available earlier tracker checks.

### 14 December tracker additions
- HLD/Kafka: partial mock practiced; distinguish scheduling, idempotency and template validation; delayed webhook handling pending.
- Node.js: worker threads and memory leak answers practiced; libuv distinction and heap snapshots need retest; event-loop answer incomplete.
- DSA: Koko retrospective reviewed, corrected hours and binary search boundary; no new independent submission verified. No new standalone SQL, TS or completed LLD verified.

### 15 December tracker additions
- HLD/LLD: provider adapter, registry/factory, SOLID, step-level retries, outbox and proactive alert escalation reviewed; independent implementation pending.
- SQL: pessimistic locking practiced (8/10); SKIP LOCKED correction explained; execution unverified.
- Leadership preparation and recruitment activity noted; interview attendance/outcome unverified. No new independent JS/TS/Node coding or DSA submission verified.

### 16 December tracker additions
- Job search: feedback-request wording requested; sending and receipt unverified. No date-specific technical completion verified from available excerpts.

### 17 December tracker additions
- HLD/security: TLS, WAF, authentication/authorization, rate limiting, input validation, parameterized SQL, secret rotation, least privilege and audit/log masking explained; independent defense pending.
- Job search: product-based Node.js roles researched; no new interview invitation or application submission verified. No new independent coding exercise verified.

### 18 December tracker additions
- Job search: technical-interview shortlist received and availability sent; separate referral and application acknowledgement received. Interview confirmation/completion unverified.
- No new date-specific technical completion verified; existing subject statuses unchanged.

### 19 December tracker additions
- DSA/JS: shipping capacity brute force and binary search explained; independent solution unverified.
- HLD/SQL: normalization write-cost concern raised; MVCC/row-lock follow-up pending.
- Question bank recovered; no new mastery or mock score verified.

### 20 December tracker additions
- AWS/HLD: horizontal EC2 scaling attempted; investigate bottlenecks, ASG/ALB, multi-AZ and healthy instances clarified. IoT/MQTT/TLS and storage reviewed; full design unverified.
- Node.js: streams/pipeline/backpressure reviewed; no independent execution verified.
- Existing interview shortlist revisited; no new confirmed slot, application or mastery verified.

### 21 December tracker additions
- Backend mock: security 9/10, alerting 9/10, journey tracking 8/10, AI workflow 9.5/10. Logging await semantics and durable delivery remain unresolved; outbox not confirmed implemented.
- Node.js partial mock: first answer 7/10; second initially unanswered. Interview availability follow-up sent; confirmation unverified. No new independent coding or mastery verified.

### 22 December tracker additions
- HLD: bus booking restarted from requirements, NFRs and hypothetical capacity assumptions; remaining phases and independent defense pending.
- Interview confirmation remained unverified at latest tracker check; no new independent coding or mastery verified.

### 23 December tracker additions
- Job search: recent-posting filter and recruiter-contact tool discussed; application acknowledgement and unsuccessful outcome recorded; existing interview confirmation unverified.
- DSA prompts received, not solved. No new technical completion verified; prior HLD discussion not counted again.

### 27 December tracker additions
- HLD: full monitoring architecture draft explained; local durable buffering versus transactional outbox, exponential backoff, jitter and ambiguous HTTP 202 delivery discussed. Independent implementation and defense pending.
- No new standalone coding, score or recruitment outcome verified. Daily files for 24–26 December are not backfilled in this update; 26 December file lookup returned 404.

### 2 January tracker additions
- SQL: indexing practiced; B-tree internals, partial/covering/index-only indexes and cursor pagination need retest. Q40 logical execution order unanswered.
- Cumulative Q1–39 mock 7.1/10; depth 6/10 and communication 6.5/10. Individual question dates not fully verified.
- Later evidence from 1 January: connection pooling practiced (6/10); 50 pods × 20 = 1,000 potential connections, not 20 total. PgBouncer explained. Prior daily file unchanged.
- HR outreach wording requested; sending and new applications unverified. No new independent code or mastery verified.

## Important corrections
- Twenty separate secondary indexes generally mean **twenty separate B+ Tree index structures**, not a single deeper tree.
- `forEach` can invoke async callbacks but does not await their returned promises.
- `map` collects the promises; `Promise.all` waits for fulfillment or rejects on a failure, without cancelling already-started operations.

- Composite index column order determines usable search prefixes and ordering; a missing middle equality condition can prevent sort elimination.
- A suitable index is not necessarily cheaper than a sequential scan when most rows match.

- Redis lock ownership token is not an idempotency key; compare-and-delete must be atomic. Lease expiry can still permit stale writes.

- Readiness controls traffic eligibility; liveness can trigger restart. Process memory metrics do not identify a leaking endpoint directly; global scope alone does not imply a leak.

- Stable heapUsed with growing RSS does not by itself establish a JS heap leak; investigate native/external memory and allocator behavior.

- Prefer pipeline for stream error handling; backpressure limits buffering when a consumer is slower. A separate balance read and write is unsafe without appropriate locking; use an atomic conditional update and transactional ledger.

- Database row locks are released at transaction completion, not HTTP request completion; optimistic version checks detect stale writes through affected-row counts.

## Current study priority (2 January)
Resume collected question bank at Q40; retest SQL execution order, indexing and pooling without excessive specialization. Continue independent SQL/DSA and Node practice.

## Previous study priority (30 December)
Independently solve SQL and DSA exercises; resume Node mock; retest migration validation and messaging routing.

## Previous study priority (29 December)
Retest messaging routing and migration validation; resume independent SQL, DSA and Node.js practice.

## Previous study priority (27 December)
Defend monitoring partition sizing, aggregation, retention, alert deduplication and lost-202 retry safety; resume independent SQL, DSA and Node.js practice.

## Previous study priority (23 December)
Finish bus-booking architecture and concurrency defense; solve received DSA prompts independently; carry forward Node mock, logging durability, PostgreSQL and TypeScript LLD.

## Previous study priority (22 December)
Finish bus-booking HLD phases before cross-questioning; then defend seat concurrency and failures. Carry forward Node mock, logging durability, independent SQL/DSA and TypeScript LLD.

## Previous study priority (21 December)
Retest logging durability and outbox trade-offs; finish Node.js mock; independently solve SQL and DSA; carry forward AWS/IoT and TypeScript LLD.

## Previous study priority (20 December)
Retest AWS scaling and IoT design, Node streams and failure handling; independently solve shipping capacity and SQL salary ranking; carry forward MVCC, Kafka and TypeScript LLD.

## Previous study priority (19 December)
Independently solve shipping capacity, defend normalization and MVCC, and carry forward SQL salary ranking, Node.js, Kafka recovery and TypeScript LLD.

## Previous study priority (18 December)
Prepare for the shortlisted backend technical interview; independently retest security and credential leak response, salary ranking, Koko, TypeScript provider adapter, Kafka offsets and retry safety.

## Previous study priority (17 December)
Retest security layers, credential leak response and internal misuse; carry forward independent salary ranking, Koko, TypeScript provider adapter, Kafka offsets and retry safety.

## Previous study priority (16 December)
Review feedback if received; independently solve salary ranking and Koko; retest claim recovery, outbox, Kafka offsets, retry safety and memory diagnosis; implement TypeScript provider adapter.

## Previous study priority (15 December)
Retest SKIP LOCKED and claim recovery, outbox, provider retry safety and alert escalation. Carry forward heap snapshots, event loop, Kafka offsets, independent Koko, salary query and LLD.

## Previous study priority (14 December)
Retest heap snapshots, worker threads versus libuv, event-loop output, delayed webhooks and Kafka offset recovery. Independently solve Koko and PostgreSQL salary query; carry forward LLD.

## Previous study priority (13 December)
Complete notification HLD independently; defend provider retry safety and ambiguous delivery; retest event-loop output and Kafka offset/recovery. Carry forward PostgreSQL salary query, Koko and LLD.

## Previous study priority (12 December)
Explain consumer-group offset storage, restart/replay, commit timing and retention independently; defend configuration versioning and retry safety. Carry forward PostgreSQL salary query, Koko and LLD.

## Previous study priority (11 December)
Independently defend notification scheduling versus event delivery, idempotency, retry and recovery; solve pending PostgreSQL salary query and Koko independently; retest TypeORM/SQL execution and complete LLD.

## Previous study priority (10 December)
Solve top two distinct salaries and Koko independently; complete HLD requirements and concurrency defense; retest event loop, Promise failures and EXPLAIN. Carry forward LLD and TypeScript.

## Previous study priority (9 December)
Defend reservation concurrency and pricing, dry-run cart checkout, practice SQL and independent DSA; carry forward LLD and prior pending topics.

## Previous study priority (8 December)
Independently defend reservation schema, concurrency and write counts; retest outbox and leaderboard sharding/freshness; solve the three DSA prompts and explain sequential scan selection. Carry forward LLD and earlier pending topics.

## Previous study priority (7 December)
Practice HLD trade-offs and end-to-end dry runs, complete one LLD exercise, independently solve DSA with variable-level traces, retest Promise chains and TypeScript. Carry forward Kafka replay/order, optimistic locking and S3 questions.

## Previous study priority (6 December)
Retest optimistic locking, Kafka lag/order and weaker indexing scenarios. Prioritize independent DSA practice and production questionnaire (S3, CI/CD, memory); leaderboard and canvas are reported prompts, not completed designs. Assessment requirements reviewed; implementation and results unverified.

## Previous study priority (5 December)
Prioritize Node.js and DSA for the upcoming first round, alongside the existing interview questionnaire. Retest RSS and wallet concurrency; answer cache invalidation and event-loop output; practice window functions and rate limiter boundary question. High p99 latency and S3 security/presigned URLs remain unverified. No new application submission verified.

## Pending question from 29 November
Why does a shallower B+ Tree improve performance when a balanced BST and a B+ Tree are both logarithmic? Review I/O and page access costs; ask learner to explain independently.

## Journal maintenance
- Record only verifiable work from available conversations.
- Never mark a subject mastered solely because it was explained.
- Include yesterday-to-today comparison and the next day's priorities.
- Keep proprietary information, credentials and private work data out of this public repository.

## Job description tracker

| ID | Company / role | Tracked details | Status |
|---|---|---|---|
| JD-001 | Agrim — SDE-2 | Node.js, SQL, Redis, Kafka, microservices, system design | Earlier discussion; source JD not stored in this repository |
| JD-002 | Alaan — SDE-2 | Project deep dive, URL shortener, incident, PR review, SQL vs MongoDB | Earlier technical questionnaire discussion |
| [JD-003](job-descriptions/JD-003-ConveGenius-SDE2.md) | ConveGenius — SDE-2 Node.js Developer | Node.js/Express, SQL, MongoDB/DynamoDB, WebSockets, SOLID, AI backends, DSA, HLD | Extracted from supplied 2-page PDF on 30 Nov 2026 |

**Recurring high-priority themes:** Node.js, SQL/databases, scalable microservices, DSA, HLD and practical backend debugging. New JD-003 focus: WebSockets and AI-enhanced backend features.

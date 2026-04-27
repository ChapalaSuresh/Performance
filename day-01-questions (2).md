# Day 01 — Questions | JMeter (Groovy) | Generational GC

**Track:** JMeter Week — Day 1 of 7
**Groovy Level:** Beginner (1-liner)
**Share this file:** Start of day — attempt before looking at solutions

---

## Section 1 — Hands-on Logic: JMeter / Groovy / JSR223

### Business Scenario

Your login performance test uses a **CSV Data Set Config** to feed `username` values for each virtual user (e.g., `user001`, `user002`, etc.). Before the HTTP Login Request fires, you want to confirm the variable was loaded correctly by printing it to the JMeter log console.

This is a safety check — if you see blank or null usernames in the log during a test run, you know your CSV path or column header is misconfigured.

### Your Task

Write a **JSR223 PreProcessor** Groovy script that reads the `username` variable from JMeter and logs it.

> **Constraints:**
> - Exactly **1 line** of code
> - Use the `vars` object to read the variable
> - Use `log.info()` to print it
> - Place this PreProcessor directly under your HTTP Login sampler

```groovy
// Write your 1-line solution here

```

> **Hint:** JMeter exposes test variables through the `vars` object. To read a variable named `foo`, use `vars.get("foo")`. To write a message to the log, use `log.info("your message")`.

---

## Section 2 — MCQ

### Q1. Virtual User Calculation (Little's Law)

In a JMeter test, you are modeling a user journey with **3 seconds of think time** between steps. Your target throughput is **10 TPS** and the average transaction response time is **2 seconds**.

Using Little's Law (`N = λ × W`), what is the **minimum number of virtual users** required to sustain 10 TPS?

- A) 20 VUs
- B) 30 VUs
- C) 50 VUs
- D) 10 VUs

---

### Q2. Pacing Timer Calculation

You want each virtual user to complete exactly **1 full iteration every 10 seconds**, regardless of how long the response takes. Your HTTP request averages **4 seconds**.

What should the **Constant Timer value** be set to in JMeter so the total cycle time is 10 seconds?

- A) 10 seconds
- B) 6 seconds
- C) 4 seconds
- D) 14 seconds

---

## Section 3 — Descriptive Question

### Scenario

You are running a load test on a financial transactions API. Your APM tool (AppDynamics) shows the following data at 200 TPS (target SLA is 500 TPS):

| Metric | Value |
|--------|-------|
| DB Wait Time | 75% of total response time |
| SQL Slow Query Log | All queries < 5ms |
| DB CPU | 18% |
| DB Connection Pool | 100 configured / 98 in use |
| App Server CPU | 35% |

**Question:**

> The SQL queries are fast, DB CPU is healthy, yet 98% of your connection pool is exhausted and throughput is stuck at 200 TPS — well below the 500 TPS SLA. How do you investigate and resolve this bottleneck?

Walk through your approach from **initial hypothesis → investigation steps → fix → validation**.

*Write 200–400 words. Structure with clear steps.*

---

## Section 4 — Deep-Dive Concept of the Day

### Topic: Generational Garbage Collection in the JVM

#### Why Generational GC?

The JVM doesn't treat all objects equally — and that's intentional. The **Generational Hypothesis** states: *"Most objects die young."* In a typical application, 90–95% of objects become unreachable within milliseconds of creation (e.g., HTTP request objects, temporary DTOs, short-lived buffers). Only a small fraction survive long-term (caches, singletons, connection pools).

Collecting the entire heap on every GC cycle would be prohibitively expensive. Generational GC exploits this pattern by dividing the heap into regions and collecting the short-lived region far more frequently.

---

#### Heap Structure

```
|<------ Young Generation ------->|<-- Old Generation (Tenured) -->|<- Metaspace ->|
|  Eden  |  Survivor-0 | Survivor-1 |                                |               |
```

**Young Generation (Minor GC)**

- **Eden Space** — Where all new objects are allocated. Allocation is extremely fast using bump-pointer allocation (just move a pointer).
- **Survivor Spaces (S0, S1)** — Objects that survive a Minor GC are copied to a Survivor space. Only one is active at a time. The other is empty, ready to receive survivors from the next cycle.
- Objects that survive `N` Minor GC cycles (default: 15, controlled by `-XX:MaxTenuringThreshold`) are **promoted** to Old Gen.
- Minor GC is **Stop-The-World (STW)** but fast (< 50ms typically) because only Eden and Survivors are scanned.

**Old Generation (Major/Full GC)**

- Long-lived objects reside here: caches, static collections, session objects.
- Collected during a Major GC or Full GC — significantly slower, scans the entire heap.
- A **Full GC** pauses all application threads and can take seconds on a large heap. This is the GC event that kills your test SLA.

**Metaspace** (Java 8+)

- Stores class metadata (replaces PermGen from Java 7).
- Lives in **native memory**, not the heap. Won't cause heap OOM, but can cause `OutOfMemoryError: Metaspace` if class loading is unbounded (e.g., heavy use of reflection, dynamic proxies, or CGLIB under load).

---

#### What Performance Engineers Must Watch During a Load Test

| Signal | Likely Root Cause |
|--------|------------------|
| Minor GC every 1–2 seconds | Eden space too small — increase `-Xmn` or adjust `-XX:NewRatio` |
| Minor GC pause > 200ms | Survivor spaces too small → premature promotion to Old Gen |
| Full GC every few minutes | Old Gen filling up — possible memory leak or heap too small |
| GC CPU overhead > 10% | GC threads competing with app threads for CPU |
| `OutOfMemoryError: Java heap space` | True heap exhaustion — leak or `-Xmx` too low |
| Response time spikes aligning with GC pauses | Full GC pausing request processing threads |

---

#### G1GC vs ZGC — Quick Comparison

| Feature | G1GC (default Java 9+) | ZGC (Java 15+ production-ready) |
|---------|------------------------|--------------------------------|
| Pause goal | ~200ms (configurable) | < 1ms (sub-millisecond) |
| Best suited for | Balanced throughput + latency | Ultra-low-latency systems |
| Heap sweet spot | 4GB – 32GB | 8MB – 16TB |
| Enable flag | `-XX:+UseG1GC` | `-XX:+UseZGC` |
| Concurrent work | Concurrent marking, not compaction | Fully concurrent (mark + relocate) |

---

#### Key GC Flags for Load Test Environments

```bash
# Prevent heap resize pauses — set initial = max
-Xms4g -Xmx4g

# Use G1GC with a 200ms pause target
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200

# Young gen = 1/3 of heap (NewRatio=2 means Young:Old = 1:2)
-XX:NewRatio=2

# Enable detailed GC logging (Java 9+)
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

> **Interview tip:** When asked about GC tuning, always lead with: *"Before touching any flags, I analyze GC logs with GCViewer or GCEasy to understand pause frequency, pause duration, and object promotion rate."* Changing flags blindly is a red flag for interviewers.

---

*Solutions and discussion for today's questions will be shared tomorrow in `day-01-solutions.md`*
*Next challenge: `day-02-questions.md` — Groovy: null checks + conditional logging*

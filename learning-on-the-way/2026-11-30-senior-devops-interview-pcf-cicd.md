# Senior DevOps Interview Practice — 30 November 2026

**Context:** Java CCDX application deployed to Pivotal Cloud Foundry (PCF). Senior DevOps mock interview, troubleshooting and incident response.

## 1. Explain the CCDX CI/CD pipeline

**My answer:** Maven build → unit tests → CodeQL and Black Duck scans → publish versioned artifact to repository manager (Nexus/Artifactory mentioned; confirm actual target) → retrieve/unpack artifact → deploy to PCF → functional validation.

**Feedback: 7/10.** Include quality gates, failed-stage handling, approvals, immutable artifact versions, environment configuration and secrets, `cf push`/manifest, health checks and rollback. Promotion should reuse the exact validated artifact.

## 2. PCF deployment succeeds but HTTP 503 appears after five minutes

**My approach:** Check app status and logs; if the new release is faulty, use blue-green route switching to return traffic to the healthy previous version.

**Feedback: 8/10.** 503 means service unavailable, not necessarily a crashed app. Check instance health, routes, dependencies, capacity, logs and metrics. Confirm the previous version is healthy and validate recovery after rollback.

```bash
cf app CCDX
cf logs CCDX --recent
```

## 3. Latency increases from 200 ms to 5 seconds, but instances are healthy

Compare latency from outside and from within the container (if SSH enabled), using representative application endpoints. Inspect JVM/GC, thread states, database latency, connection pools, external APIs and traces. CPU 20% and memory 45% do **not** rule out DB or network waits.

**Follow-up:** DB pool limit is 20 per instance, and all connections are occupied. Don't immediately raise to 50. First inspect long-running queries, locks, connection leaks, query plans, statistics and DB capacity.

**Feedback: 8.5/10.** With four instances, pool size 20 permits up to 80 connections; increasing to 50 permits up to 200, potentially overloading the database.

## 4. One instance has 95% CPU while three have 20%

**Initial thought:** Load balancer might be sending uneven traffic.

**Correction:** CPU percentage is not traffic percentage. If request counts are comparable, investigate the hot Java instance: expensive code path, background tasks, GC, thread behavior, endpoint mix and per-instance logs/metrics. Capture diagnostics before restart when feasible.

**Java thread dump:** Snapshot of thread stack traces and states such as RUNNABLE, BLOCKED and WAITING. If tooling and SSH are available:

```bash
cf ssh CCDX -i 0
jcmd <PID> Thread.print
```

A thread dump alone does not prove which thread consumes CPU. Correlate repeated dumps with per-thread CPU metrics.

**Improved answer:** “Because traffic is distributed evenly, I would investigate the application behavior on the high-CPU instance before blaming the load balancer.”

## 5. What should you communicate in the incident channel within five minutes?

**My answer:** Inform the developers and ask them to check the suspected code path.

**Coaching:** A senior engineer owns the incident communication. State user impact, scope, confirmed observations versus hypotheses, current mitigation, engaged owners and next update time.

**Sample update:**
> Investigating high CPU on one CCDX PCF instance. Request distribution appears even, so an application code path is suspected but not confirmed. Collecting diagnostics and assessing safe mitigation. Development team engaged. Next update in 10 minutes.

Do not claim a restart or dump collection happened unless it actually did.

## Key takeaways

- Build once, promote the same immutable artifact, enforce CI/CD gates.
- For 503, verify health, routing and dependencies; roll back safely if needed.
- For latency, distinguish external path from app/DB delays.
- Diagnose saturated DB pools before increasing connection counts.
- Uneven CPU does not automatically imply uneven traffic.
- Thread dumps require correlation with CPU data.
- Incident updates should be factual, owned and time-bound.

## Next practice

PCF blue-green routing, JVM memory and GC, distributed tracing, pipeline security/approval gates, and comparison with Kubernetes incident response.

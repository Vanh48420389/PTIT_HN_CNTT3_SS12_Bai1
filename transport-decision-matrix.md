# MCP Transport Decision Matrix – RikkeiExpress

## Stdio Transport vs SSE Transport – Comparison Summary

### Technical Criteria Matrix

| Criteria | Stdio Transport | SSE Transport |
|---|---|---|
| Physical Channel | OS stdin/stdout pipe (kernel IPC) | HTTP long-lived connection (TCP/IP) |
| Network Scope | Local only (same machine) | Local + Remote (cross-network capable) |
| Latency | Ultra-low: < 1ms (kernel pipe) | Medium: 1-5ms local, 10-200ms+ remote |
| Security Complexity | Low (OS user permissions only) | High (TLS + Auth + CORS + Rate limiting) |

---

### Decision Per Scenario

| Scenario | Optimal Choice | Key Reason |
|---|---|---|
| A – IDE + PostgreSQL Local | STDIO | Same host, zero latency, natural security |
| B – K8s CSKH ↔ GPS Cloud | SSE | Cross-network boundary, real-time push |
| C – Spring Boot QA + File | STDIO | Same host, filesystem access, no port exposure |

---

### Risk Analysis Summary

| Scenario | Wrong Choice | Critical Risk |
|---|---|---|
| A | SSE instead of Stdio | Wasted HTTP infrastructure, port exposure, 3-10x higher latency |
| B | Stdio instead of SSE | TECHNICALLY IMPOSSIBLE (subprocess cannot cross network boundaries) |
| C | SSE instead of Stdio | RAM waste, LAN security exposure, complex filesystem mount |

---

### Decision Rule

> **If MCP Client and MCP Server are on the SAME HOST → Use STDIO**  
> **If MCP Client and MCP Server are on DIFFERENT HOSTS (cross-network) → Use SSE**


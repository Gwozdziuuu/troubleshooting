# 🧠 Memory Leak Diagnosis: HTTP Connection and Client Mismanagement

## 📘 Problem Description

This type of issue occurs when an application **creates new HTTP clients or connections for every request** instead of reusing existing ones.  
While it does not involve SSL/TLS objects like `SSLSessionImpl`, it can still cause memory and resource leaks.

Common symptoms include:
- Gradually increasing memory or CPU usage
- A growing number of open sockets or file descriptors
- Thread pool exhaustion (from unclosed HTTP connections)
- Containers being restarted without `OutOfMemoryError`

---

## ⚠️ When This Problem Can Occur

This leak affects **applications that make outbound HTTP requests** to other systems (internal or external).

### 🔹 Common Scenarios

| Application Type | Example | Description |
|------------------|----------|-------------|
| **Spring Boot REST clients** | `RestTemplate`, `WebClient` | creating a new client per request prevents connection reuse |
| **Third-party APIs or microservices** | `OkHttp`, `Apache HttpClient`, `FeignClient` | missing connection pooling or closing responses |
| **Integration services** | data synchronization, webhooks, external calls | long-running apps gradually consume more memory |
| **Custom HTTP utilities** | manually managed sockets | unclosed streams or connections leak OS resources |

### ❌ Not affected:
- applications that only **receive** HTTP requests (servers without outbound traffic).

---

## 🧭 Diagnostic Procedure

### Check for open socket growth

```bash
docker exec -it <container> lsof -p 1 | grep TCP | wc -l
```

**Interpretation:**
- Count > 1000 open sockets → likely connection leak
- To confirm, run the command multiple times (every 30-60 seconds)
- If the number keeps increasing → active leak confirmed

**Alternative check using class histogram:**
```bash
docker exec -it <container> jcmd 1 GC.class_histogram | grep -E "Socket|ConnectionPool"
```

Look for growing counts of:
- `java.net.Socket`
- `sun.nio.ch.SocketChannelImpl`
- `org.apache.http.impl.conn.*`

---

## 🩺 Root Cause

This leak occurs when HTTP clients are created per request or connections are not properly closed.

**Common culprits:**
- `RestTemplate` / `WebClient` created in methods (not as Spring beans)
- Missing `close()` on HTTP responses
- No connection pooling configured
- Unclosed input/output streams

---

## 💡 Key Takeaway

> Check open TCP connections with `lsof`. If the count grows continuously → fix by using singleton HTTP clients and closing resources.

---

## 📄 Authors

Prepared by:  
**Marcin G.** – diagnosis of HTTP connection leaks in Spring Boot (Java 21, Docker).  

Last updated: `2025-10-06`

---
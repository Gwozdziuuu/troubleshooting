# 🧠 Memory Leak Diagnosis: `SSLSessionImpl` / `TrustAnchor`

## 📘 Problem Description

This type of memory leak occurs when an application **improperly manages HTTPS connections**, leading to the creation of thousands of instances of classes such as:

- `sun.security.ssl.SSLSessionImpl`
- `java.security.cert.TrustAnchor`
- `[B` (byte buffers)
- `HashMap$Node`, `ConcurrentHashMap$Node`

As a result:
- heap memory usage grows over time,
- the application consumes more and more RAM,
- the container might get restarted (e.g., exit code `143` or `137`),
- there’s no `OutOfMemoryError`, so the issue can remain hidden for a long time.

---

## ⚠️ When This Problem Can Occur

This leak affects **applications that initiate HTTPS (REST / HTTP / SOAP)** requests to external systems.

### 🔹 Common Scenarios

| Application Type | Example | Description |
|------------------|----------|-------------|
| **Spring Boot REST client** | `RestTemplate`, `WebClient` | each new HTTPS request creates a new `SSLContext` if the client is not a singleton |
| **Keycloak adapter / OIDC client** | `KeycloakDeployment`, `PolicyEnforcerConfig` | dynamic configuration creates new `HttpClient` and SSL sessions |
| **External APIs / Microservices** | `OkHttp`, `Apache HttpClient`, `FeignClient` | no connection pooling → large number of SSL sessions |
| **Cloud service integrations** | AWS SDK, GCP API, REST webhooks | every HTTPS call with a new client spawns a new session |
| **Reactive stack (Netty)** | `WebFlux`, `Reactor Netty` | misconfigured `ConnectionProvider` may cause excessive SSL sessions |

### ❌ Not affected:
- pure server-side apps that **only receive requests** (no outbound calls),
- HTTP (non-TLS) connections.

---

## 🧭 Diagnostic Procedure

### Check for SSL session growth

```bash
docker exec -it <container> jcmd 1 GC.class_histogram | grep SSLSessionImpl
```

**Example output:**
```
23: 9880 instances, 1501760 bytes  sun.security.ssl.SSLSessionImpl
```

**Interpretation:**
- Count > 1000 instances → likely SSL session leak
- To confirm, run the command multiple times (every 30-60 seconds)
- If the number keeps increasing → active leak confirmed

**Quick monitoring:**
```bash
watch -n 30 'docker exec -it <container> jcmd 1 GC.class_histogram | grep SSLSessionImpl'
```

---

## 🩺 Root Cause

This leak occurs when HTTP clients are created per request instead of being reused as singletons.

**Common culprits:**
- `RestTemplate` / `WebClient` created in methods (not as Spring beans)
- `KeycloakDeployment` instantiated per request
- `HttpClient` / `OkHttp` not cached

---

## 💡 Key Takeaway

> Check `SSLSessionImpl` count with `jcmd`. If it grows continuously → fix by using singleton HTTP clients.

---

## 📄 Authors

Prepared by:  
**Marcin G.** – analysis and diagnosis of memory leak in Spring Boot (Java 21, Docker).  

Last updated: `2025-10-06`

---

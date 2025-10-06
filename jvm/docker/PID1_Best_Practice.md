# 🐳 Docker Best Practice: Running JVM as PID 1

## 📘 Problem Description

In Docker containers, the **main application process should run as PID 1**. When the JVM is not PID 1, it can lead to:

- **Signal handling issues** - improper shutdown on `docker stop` or Kubernetes pod termination
- **Zombie processes** - child processes not properly reaped
- **Diagnostic complications** - harder to identify the main process for monitoring
- **Resource management problems** - init systems consuming extra memory/CPU

Common symptoms:
- Container takes 10+ seconds to stop (timeout)
- Graceful shutdown hooks don't execute properly
- Extra wrapper processes in process tree
- Monitoring tools can't find the JVM process automatically

---

## ⚠️ When This Problem Occurs

This issue affects **containerized JVM applications** running in Docker or Kubernetes.

### 🔹 Common Anti-patterns

| Pattern | Example | Issue |
|---------|---------|-------|
| **Shell wrapper** | `ENTRYPOINT ["/bin/sh", "-c", "java -jar app.jar"]` | Shell becomes PID 1, Java gets higher PID |
| **Startup script** | `ENTRYPOINT ["./start.sh"]` with `exec` missing | Script stays as PID 1 |
| **Process supervisor** | `supervisord`, `s6` wrapping the JVM | Extra init system between Docker and JVM |
| **Debugging tools** | Running via `tini` or other wrappers | Adds unnecessary layer |

### ✅ Correct approach:
- Execute `java` directly as the main process
- Use `exec` form of `ENTRYPOINT`
- No shell wrappers unless absolutely necessary

---

## 🧭 Diagnostic Procedure

### Check if Java is PID 1

```bash
docker exec -it <container> ps aux
```

**Example output (CORRECT - Java is PID 1):**
```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.5  5.2 4234567 234567 ?      Ssl  10:00   0:15 java -jar app.jar
```

**Example output (INCORRECT - Shell is PID 1):**
```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1   4512  1234 ?        Ss   10:00   0:00 /bin/sh -c java -jar app.jar
root         7  0.5  5.2 4234567 234567 ?      Sl   10:00   0:15 java -jar app.jar
```

### Quick check with jcmd

```bash
docker exec -it <container> jcmd
```

**Example output (CORRECT):**
```
1 app.jar
```

**Example output (INCORRECT):**
```
42 app.jar
```

If Java PID is not 1, you need to fix your Dockerfile.

---

## 🩺 Root Cause

The JVM is not PID 1 when:

1. **Shell form of ENTRYPOINT/CMD** - Docker wraps the command in `/bin/sh -c`
2. **Missing `exec` in scripts** - Shell remains alive and doesn't replace itself
3. **Unnecessary wrapper processes** - Init systems or process managers

---

## 🔧 How to Fix

### ❌ WRONG - Shell form (creates shell as PID 1)

```dockerfile
# Shell form - wraps in /bin/sh -c
ENTRYPOINT java -jar app.jar
```

```dockerfile
# Shell wrapper without exec
ENTRYPOINT ["/bin/sh", "-c", "java -jar app.jar"]
```

```dockerfile
# Script without exec
COPY start.sh /
ENTRYPOINT ["/start.sh"]

# start.sh:
#!/bin/bash
java -jar app.jar  # Wrong - shell stays as PID 1
```

### ✅ CORRECT - Exec form (Java becomes PID 1)

```dockerfile
# Exec form - direct execution
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```dockerfile
# With JVM options
ENTRYPOINT ["java", "-Xmx512m", "-jar", "app.jar"]
```

```dockerfile
# Script with exec
COPY start.sh /
ENTRYPOINT ["/start.sh"]

# start.sh:
#!/bin/bash
exec java -jar app.jar  # Correct - shell replaces itself with Java
```

```dockerfile
# Environment variable substitution (when needed)
ENTRYPOINT ["/bin/sh", "-c", "exec java ${JAVA_OPTS} -jar app.jar"]
```

---

## 📊 Comparison Table

| Aspect | Java as PID 1 ✅ | Java as PID > 1 ❌ |
|--------|-----------------|-------------------|
| **Graceful shutdown** | Receives SIGTERM directly | May not receive signals properly |
| **Container stop time** | ~2-5 seconds | 10+ seconds (timeout) |
| **Zombie reaping** | Kernel handles it | Needs init system |
| **Monitoring** | Easy to identify | Requires PID discovery |
| **Resource usage** | Minimal overhead | Extra shell/wrapper process |
| **Kubernetes integration** | PreStop hooks work correctly | May cause shutdown issues |

---

## 🧪 Testing Your Configuration

### Build and test your container

```bash
# Build the image
docker build -t myapp .

# Run the container
docker run -d --name myapp-test myapp

# Check if Java is PID 1
docker exec myapp-test ps aux | head -2

# Check with jcmd
docker exec myapp-test jcmd

# Test graceful shutdown (should take <10 seconds)
time docker stop myapp-test

# Clean up
docker rm myapp-test
```

### Expected results

- `ps aux` shows `java` with PID 1
- `jcmd` shows the application at PID 1
- `docker stop` completes in under 10 seconds

---

## 🔍 Advanced: Why PID 1 Matters

In Unix-like systems, PID 1 has special responsibilities:

1. **Signal handling** - Receives termination signals from Docker/Kubernetes
2. **Zombie reaping** - Becomes parent of orphaned processes
3. **Init semantics** - Expected to handle system initialization

When a non-init process runs as PID 1:
- It must handle these responsibilities itself
- The JVM does this reasonably well since Java 8+
- But shell scripts and wrapper processes don't

---

## 🚀 Spring Boot Specific

### Recommended Dockerfile pattern

```dockerfile
FROM eclipse-temurin:21-jre-alpine

# Create non-root user
RUN addgroup -g 1000 appuser && \
    adduser -D -u 1000 -G appuser appuser

WORKDIR /app

# Copy JAR
COPY --chown=appuser:appuser target/app.jar app.jar

# Switch to non-root user
USER appuser

# Direct execution - Java becomes PID 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### With environment-based configuration

```dockerfile
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app
COPY target/app.jar app.jar

# Use exec to replace shell with Java
ENTRYPOINT ["/bin/sh", "-c", "exec java ${JAVA_OPTS} -jar app.jar"]
```

---

## 🛠️ JVM Diagnostic Commands Reference

| Command | Description | Notes |
|---------|-------------|-------|
| `docker exec <container> ps aux` | Show all processes | Check PID column |
| `docker exec <container> jcmd` | List Java processes | Should show PID 1 |
| `docker exec <container> jcmd 1 VM.uptime` | JVM uptime | Only works if Java is PID 1 |
| `docker exec <container> jcmd 1 GC.heap_info` | Heap information | Diagnostic commands assume PID 1 |
| `docker exec <container> kill -TERM 1` | Send termination signal | Tests signal handling |

---

## 💡 Key Takeaway

> Always run your JVM as PID 1 in Docker containers. Use the exec form of ENTRYPOINT or `exec` in shell scripts.

**Quick validation:**
```bash
docker exec <container> jcmd | head -1
# Should output: 1 app.jar
```

---

## 📄 Authors

Prepared by:
**Marcin G.** – JVM containerization and Docker best practices.

Last updated: `2025-10-06`

---
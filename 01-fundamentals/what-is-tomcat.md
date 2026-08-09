# 01 — What Is Apache Tomcat?

## Objective

Understand Apache Tomcat from an SRE perspective before learning its internals.

By the end of this topic, you should be able to explain:
- What Apache Tomcat is
- Why Tomcat exists
- What a Servlet container is
- Tomcat vs Nginx
- Tomcat vs a full Jakarta EE application server
- Tomcat vs Spring Boot embedded Tomcat
- How Tomcat relates to the JVM
- What a WAR file is
- Where Tomcat fits in a production request path
- Why process running does not necessarily mean application healthy

## 1. What is Apache Tomcat?

Apache Tomcat is an open-source Java web application runtime that implements Java web technologies, especially the Servlet specification.

Its primary job is to receive HTTP requests, execute Java web applications, and return HTTP responses.

```text
Browser
   |
   | HTTP/HTTPS request
   v
Tomcat
   |
   v
Java Application
   |
   v
Database / External Service
   |
   v
HTTP Response
```

## 2. Why does Tomcat exist?

A Java developer should not have to implement TCP handling, HTTP parsing, request processing, response generation, servlet/application lifecycle, sessions, cookies, class loading, deployment, and thread management from scratch.

Tomcat provides the runtime/container for Java web applications.

## 3. Tomcat is not the Java application

```text
Linux
  |
  v
JVM
  |
  v
Tomcat
  |
  v
Java Application
  |
  v
Database / APIs
```

The application runs inside the Tomcat runtime. One Tomcat installation can host multiple web applications.

## 4. Tomcat and Servlet Container

A Servlet is a Java component designed to process web requests. The Servlet container manages servlet lifecycle and request execution. Tomcat provides this container.

```text
HTTP Request
     |
     v
Tomcat
     |
     v
Servlet Container
     |
     v
Servlet / Application
     |
     v
HTTP Response
```

## 5. Tomcat vs Nginx

Nginx commonly handles reverse proxy, TLS termination, static content, load balancing, connection handling, routing, headers and traffic controls.

Tomcat commonly handles Java web application execution, Servlet processing, application lifecycle and Java application request processing.

Typical architecture:

```text
Internet
   |
   v
Nginx / Load Balancer
   |
   v
Tomcat
   |
   v
Java Application
   |
   v
Database
```

## 6. Tomcat vs Full Application Server

Tomcat is primarily a Servlet container / Java web application runtime. A full Jakarta EE application server can provide a broader set of enterprise specifications and services.

Examples include WildFly, JBoss EAP, WebLogic and WebSphere.

## 7. What is a WAR?

WAR means Web Application Archive.

```text
myapp.war
    |
    v
Tomcat deployment
    |
    v
myapp application
    |
    v
HTTP endpoint
```

A common URL is `http://server:8080/myapp/`, where `/myapp` is the application context path.

## 8. Tomcat and the JVM

```text
Linux
  |
  v
Java Process / JVM
  |
  v
Tomcat
  |
  v
Java Application
```

For SRE troubleshooting, a high-CPU Java process may require identifying the hot JVM thread, its Java stack, the application code and its dependency.

## 9. Tomcat default HTTP port

A common default Tomcat HTTP port is `8080`, but it is not mandatory.

```bash
curl -i http://localhost:8080/
```

Production systems can use other ports and may hide Tomcat behind Nginx or a load balancer.

## 10. Tomcat in production

```text
                         Users
                           |
                           v
                          DNS
                           |
                           v
                    Load Balancer
                           |
              +------------+------------+
              |                         |
              v                         v
           Nginx-1                  Nginx-2
              |                         |
              v                         v
          Tomcat-1                  Tomcat-2
              |                         |
              +------------+------------+
                           |
                           v
                     Application
                           |
                  +--------+--------+
                  |                 |
                  v                 v
               Database          Cache/API
```

## 11. Tomcat and Spring Boot

Traditional deployment:

```text
Linux -> Tomcat installation -> webapps/ -> myapp.war
```

Spring Boot embedded Tomcat:

```text
Linux -> JVM -> java -jar application.jar -> Spring Boot -> Embedded Tomcat -> Application
```

Both can process HTTP requests, but their operational models differ.

## 12. High-level lifecycle

```text
Tomcat start
    |
    v
JVM starts
    |
    v
Tomcat initializes
    |
    v
Configuration loaded
    |
    v
Connectors initialized
    |
    v
Applications deployed
    |
    v
Application ready
    |
    v
Requests processed
    |
    v
Shutdown
```

## 13. SRE health model

```text
Java process alive
       !=
Tomcat healthy
       !=
Application healthy
       !=
Business functionality healthy
```

`systemctl status tomcat` showing `active (running)` does not prove users can successfully use the application.

## 14. Failure categories

Tomcat startup failure can involve Java, configuration, ports, permissions, disk or memory.

Application unavailability can involve WAR deployment, application startup, configuration, database or external dependencies.

Slowness can involve Tomcat threads, JVM/GC, CPU, database, connection pools, external APIs or networking.

502 commonly starts an upstream/backend investigation. 504 commonly starts a timeout/latency investigation. Neither status code alone proves root cause.

## 15. SRE request-path model

```text
User
 |
 v
DNS
 |
 v
Load Balancer
 |
 v
Nginx
 |
 v
Tomcat Connector
 |
 v
Tomcat Thread / Executor
 |
 v
Java Application
 |
 v
Connection Pool
 |
 v
Database / External Service
```

The failing layer can be anywhere in this chain.

## 16. Hands-on lab

Run these on your Linux machine. Do not install, remove, restart or modify production services for this first lab.

```bash
java -version
which java
readlink -f $(which java)
ps -ef | grep -i tomcat
ps -ef | grep -i java
ss -lntp
ss -lntp | grep 8080
find /opt /usr/local /usr/share -maxdepth 4 -iname '*tomcat*' 2>/dev/null
curl -i http://localhost:8080/
```

Record actual outputs and explain what each observation means.

## 17. Screenshot checklist

Add screenshots only where they provide useful evidence:

- [ ] Java version
- [ ] Java path
- [ ] Tomcat process/PID
- [ ] Listening port
- [ ] curl response
- [ ] Tomcat installation structure

Never include passwords, tokens, private keys, sensitive certificates, customer data or confidential company information.


<img src="img/firstlab.png" alt="Project Screenshot" width="500">

## 18. Lab observation template

```text
OS:
Kernel:
Java version:
Java path:
Tomcat installed:
Tomcat path:
CATALINA_HOME:
CATALINA_BASE:
Tomcat running:
Tomcat PID:
Tomcat port:
curl result:

What I observed:
What surprised me:
What I understood:
What I still do not understand:
```

## 19. Questions

Answer without looking up the answers.

1. What is Apache Tomcat?
2. Why does a Java web application need a Servlet container?
3. Is Tomcat the Java application itself? Explain.
4. Tomcat vs Nginx — what is the primary responsibility of each?
5. What is a WAR file?
6. What is the relationship between Linux, JVM, Tomcat and the Java application?
7. Is port 8080 mandatory for Tomcat?
8. What is embedded Tomcat?
9. Traditional Tomcat deployment vs Spring Boot embedded Tomcat?
10. Tomcat is `active (running)` but users receive HTTP 500. Does that prove Tomcat is healthy? Why?
11. Users receive HTTP 502 from Nginx. Which layers would you investigate?
12. Users receive HTTP 504. How does your investigation differ from a 502?
13. If the Tomcat Java process uses 100% CPU, what would you investigate next?
14. Why should an SRE avoid immediately restarting Tomcat when evidence can safely be collected first?
15. Production scenario: the application became very slow while Tomcat is still running. Give your first five investigation steps in order and explain why.


## Answer of questions:
# Topic 01 — Tomcat Fundamentals

> **Status:** ✅ Completed  
> **Goal:** Understand Apache Tomcat from an SRE, production, and interview perspective.

---

## 1. What is Apache Tomcat?

Apache Tomcat is an open-source Java web application runtime and Servlet container. It receives HTTP requests, executes Java web applications, manages application lifecycle, and returns HTTP responses.

```text
Client
  ↓
Nginx / Load Balancer
  ↓
Tomcat
  ↓
Java Application
  ↓
Database / External Services
```

Tomcat commonly runs Java web applications packaged as WAR files.

### SRE perspective

A running Tomcat process does **not** automatically mean the application or business service is healthy.

---

## 2. Why does a Java web application need a Servlet container?

A Servlet container provides the runtime environment required to execute Java Servlets and manage their lifecycle.

It handles responsibilities such as:

- HTTP request processing
- Request/response objects
- Servlet lifecycle
- Application lifecycle
- Sessions
- Threads
- Class loading
- Web application deployment
- HTTP responses

Tomcat provides this Servlet container functionality.

---

## 3. Is Tomcat the Java application itself?

**No.**

Tomcat is the runtime/container. The Java application is the workload running inside Tomcat.

```text
Linux
  ↓
JVM
  ↓
Tomcat
  ↓
Java Application
  ↓
Database / APIs
```

One Tomcat installation can host multiple web applications.

---

## 4. Tomcat vs Nginx

### Tomcat

Primary responsibility:

> Run Java web applications and provide the Servlet runtime.

### Nginx

Common production responsibilities:

- Reverse proxy
- TLS termination
- Load balancing
- Request routing
- Static content
- Headers
- Connection/traffic management

```text
User
  ↓
Nginx
  ↓
Tomcat
  ↓
Java Application
```

Nginx is **not required** for Tomcat to work.

---

## 5. What is a WAR file?

WAR means **Web Application Archive**.

It is a packaged Java web application that can be deployed to a Servlet container such as Tomcat.

```text
Source Code
    ↓
Build
    ↓
myapp.war
    ↓
Tomcat
    ↓
Running Application
```

---

## 6. Linux → JVM → Tomcat → Application

```text
Linux Operating System
        ↓
JVM / Java Process
        ↓
Tomcat
        ↓
Java Web Application
        ↓
Database / External Services
```

Linux provides system resources. The JVM executes Java. Tomcat provides the web runtime. The application contains the business logic.

This layered model is critical for SRE troubleshooting.

---

## 7. Is port 8080 mandatory?

**No.**

`8080` is a common Tomcat HTTP port, but Tomcat can use another configured port.

```text
User
  ↓
Nginx:443
  ↓
Tomcat:8080
```

The user does not need to directly access the Tomcat port.

---

## 8. What is embedded Tomcat?

Embedded Tomcat means Tomcat is packaged with the application and started by the application/runtime.

Spring Boot commonly uses embedded Tomcat.

```text
JVM
 ↓
Spring Boot
 ↓
Embedded Tomcat
 ↓
Java Application
```

---

## 9. Traditional Tomcat vs Spring Boot Embedded Tomcat

### Traditional

```text
Linux
  ↓
JVM
  ↓
Tomcat installation
  ↓
webapps/
  ↓
myapp.war
```

### Embedded

```text
Linux
  ↓
JVM
  ↓
java -jar application.jar
  ↓
Spring Boot
  ↓
Embedded Tomcat
  ↓
Application
```

Traditional Tomcat is managed separately from the application. Embedded Tomcat is packaged into the application runtime.

---

# 10. Tomcat `active (running)` but HTTP 500

**No, this does not prove Tomcat is healthy.**

`active (running)` tells us the process/service is running. It does not prove:

- Application is healthy
- Database works
- Dependencies work
- Requests succeed
- Business functionality works

```text
Tomcat Process
      ↓
Running ✅

Application
      ↓
HTTP 500 ❌
```

Investigate Tomcat/application logs, stack traces, recent deployments, configuration, databases, and external dependencies.

> **Process health ≠ application health ≠ business health**

---

# 11. HTTP 502 from Nginx

Request path:

```text
Client
  ↓
Load Balancer
  ↓
Nginx
  ↓
Tomcat
  ↓
Java Application
```

For 502, first investigate the **Nginx → upstream/Tomcat boundary**.

Check:

1. Nginx status
2. Nginx error logs
3. Nginx upstream configuration
4. Tomcat process
5. Tomcat listening port
6. Direct connectivity to Tomcat
7. Tomcat/application logs

Useful commands:

```bash
ps -ef | grep '[j]ava'
ss -lntp | grep 8080
curl -v http://127.0.0.1:8080/
```

Do not assume `502 = Nginx is broken`. The root cause may be Tomcat, networking, configuration, or another upstream layer.

---

# 12. HTTP 504 vs HTTP 502

### 502

Think:

> **Problem communicating with the upstream or receiving a usable upstream response.**

Possible causes:

- Upstream unavailable
- Connection failure
- Connection reset
- Incorrect upstream configuration
- Network problem

### 504

Think:

> **Gateway/proxy waited for the upstream but did not receive a response within the configured timeout.**

Possible causes:

- Slow Tomcat
- Thread exhaustion
- Slow application
- Database latency
- Connection-pool exhaustion
- Slow external API
- Network latency
- Timeout configuration

### Memory rule

```text
502 → upstream communication/response problem

504 → upstream response took too long
```

Neither status code alone proves the root cause.

---

# 13. Tomcat Java Process Uses 100% CPU

First identify the Java PID:

```bash
top
```

or:

```bash
ps -eo pid,ppid,%cpu,%mem,cmd --sort=-%cpu | head
```

Then inspect threads:

```bash
top -H -p <PID>
```

Then investigate Java thread state:

```bash
jstack <PID>
```

or:

```bash
jcmd <PID> Thread.print
```

Investigation flow:

```text
High CPU
   ↓
Java PID
   ↓
Hot thread
   ↓
Thread dump
   ↓
Java stack
   ↓
Application code
   ↓
Dependency / algorithm / loop
   ↓
Root cause
```

Also correlate with recent deployments, traffic, GC, logs, database behavior, and external dependencies.

---

# 14. Why not immediately restart Tomcat?

A restart can destroy valuable diagnostic evidence:

- Thread state
- Heap state
- GC behavior
- CPU-consuming threads
- Open connections
- Runtime state
- Memory condition

Better SRE flow:

```text
Detect
  ↓
Assess impact
  ↓
Collect evidence
  ↓
Identify likely cause
  ↓
Mitigate
  ↓
Verify recovery
  ↓
Root cause
  ↓
Prevent recurrence
```

If immediate restart is the safest mitigation for severe customer impact, restore service first while collecting useful evidence when practical.

---

# 15. Production Scenario — Application Very Slow

Architecture:

```text
Users
  ↓
Load Balancer
  ↓
Nginx
  ↓
Tomcat
  ↓
Java Application
  ↓
Database
```

### Step 1 — Confirm symptom and impact

Check:

- Which endpoint is slow?
- When did it start?
- Number of affected users
- Intermittent vs constant
- P50/P95/P99
- Error rate
- Request rate

### Step 2 — Check recent changes

Investigate:

- Application deployment
- Tomcat configuration
- Nginx configuration
- Database changes
- Infrastructure changes
- External dependency changes

### Step 3 — Check infrastructure

```bash
top
free -h
df -h
```

Check CPU, memory, disk usage, and load average.

### Step 4 — Check Tomcat/application

Investigate:

- Tomcat threads
- Thread pool saturation
- Request latency
- Application logs
- Tomcat logs
- Errors/exceptions

### Step 5 — Investigate JVM and dependencies

Check:

- JVM heap
- Garbage collection
- Thread dumps
- CPU-consuming Java threads
- Database connection pool
- Database latency
- External API latency

Example:

```text
Slow Request
    ↓
Tomcat Thread Waiting
    ↓
DB Connection Waiting
    ↓
Slow Database Query
    ↓
Request Takes 30 Seconds
    ↓
Nginx Timeout
    ↓
504
```

> **Do not automatically blame Tomcat. Find the failing layer using evidence.**

---

# SRE Troubleshooting Mental Model

```text
Customer Symptom
      ↓
Impact
      ↓
Request Path
      ↓
Identify Failing Layer
      ↓
Collect Evidence
      ↓
Form Hypothesis
      ↓
Test Hypothesis
      ↓
Mitigate
      ↓
Verify Recovery
      ↓
Root Cause
      ↓
Prevent Recurrence
```

Commands should answer questions.

```bash
top
```

means:

> Is CPU/load/resource pressure contributing to the problem?

```bash
jstack <PID>
```

means:

> What are the Java threads doing right now?

---

# Hands-on Lab Evidence

## Environment

```text
OS:
Kernel:
Java version:
Java path:
```

## Tomcat

```text
Tomcat installed:
Tomcat path:
CATALINA_HOME:
CATALINA_BASE:
Tomcat running:
Tomcat PID:
Tomcat port:
```

## Observations

```text
Java is installed:
Tomcat process:
8080 listener:
curl result:
```

## First Lab Screenshot

Store the screenshot here:

```text
labs/01-installation/img/firstlab.png
```

Markdown:

```markdown
![First Lab Evidence](img/firstlab.png)
```

Do not commit passwords, tokens, private keys, customer data, confidential company information, or sensitive internal infrastructure details.

---

# Topic 01 — Key Takeaways

```text
Tomcat
  = Java web application runtime / Servlet container

Nginx
  = Optional reverse proxy / traffic layer

WAR
  = Web Application Archive

8080
  = Common Tomcat port, not mandatory

JVM
  = Runs the Java process/Tomcat

Running
  ≠
Healthy

502
  = Upstream communication/response problem

504
  = Upstream response timeout

High CPU
  → identify Java PID
  → identify hot thread
  → thread dump
  → investigate stack/code

SRE
  = Evidence → hypothesis → test → mitigation → root cause
```

---
## Completion criteria

Do not mark this topic complete until:

- Theory is understood
- Lab is actually completed
- Actual observations are documented
- Useful screenshots are added
- All 15 questions are answered
- SRE/production implications are understood

Next: **02 — Servlet Container**

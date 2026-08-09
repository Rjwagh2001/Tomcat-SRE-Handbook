# Servlet Container

**Status:** Not started

This topic will be completed during the learning sequence.

---

# 1. What is a Servlet?

A **Servlet** is a Java component that runs inside a Servlet Container and handles web requests.

Conceptually:

```text
HTTP Request
     ↓
Servlet Container
     ↓
Servlet
     ↓
Application Logic
     ↓
HTTP Response
```

A Servlet normally does not manage raw TCP connections itself. The Servlet Container provides the web runtime around it.

---

# 2. What is a Servlet Container?

A **Servlet Container** is the runtime environment that manages Java Servlets and web applications.

Apache Tomcat provides a Servlet Container.

It is responsible for things such as:

- Receiving and processing HTTP requests
- Creating request/response objects
- Mapping requests to web applications
- Mapping requests to Servlets
- Managing Servlet lifecycle
- Managing application lifecycle
- Managing sessions
- Running filters
- Handling listeners/events
- Class loading
- Concurrency/thread execution
- Web application deployment
- Returning HTTP responses

Think of it as:

```text
Tomcat
  |
  +-- Connector
  |
  +-- Engine
  |
  +-- Host
  |
  +-- Context
  |
  +-- Servlet
  +-- Filter
  +-- Listener
  +-- Session
```

---

# 3. Why do we need a Servlet Container?

Without a Servlet Container, application developers would have to manage much of the web runtime themselves.

The container provides standard infrastructure for:

```text
HTTP
Requests
Responses
Servlet lifecycle
Threads
Sessions
Deployment
Class loading
```

The application can concentrate on business logic:

```text
Login
Orders
Reports
Payments
```

while the container handles the web runtime.

---

# 4. Tomcat's Role

Tomcat is not simply:

> "A Java process listening on port 8080."

Tomcat provides a hierarchy and runtime for Java web applications.

A simplified architecture is:

```text
Server
  |
  +-- Service
       |
       +-- Connector
       |
       +-- Engine
            |
            +-- Host
                 |
                 +-- Context
                      |
                      +-- Servlet
```

You will see this hierarchy in Tomcat configuration, especially `server.xml`.

---

# 5. HTTP Request Flow Through Tomcat

Suppose the client requests:

```text
GET /reports/monthly
```

A simplified request path is:

```text
Client
  ↓
TCP Connection
  ↓
Connector
  ↓
Engine
  ↓
Host
  ↓
Context
  ↓
Servlet Mapping
  ↓
Filter
  ↓
Servlet
  ↓
Application Logic
  ↓
Database / API
  ↓
HTTP Response
```

The important goal of this topic is to understand what happens at each layer.

---

# 6. Connector

The **Connector** is the network entry point into Tomcat.

It accepts and processes network connections and passes requests into Tomcat's internal container.

A Connector commonly deals with:

- HTTP/HTTPS traffic
- Port
- Protocol
- Connection timeout
- Keep-alive
- Maximum connections
- Thread/executor configuration

Conceptual configuration:

```xml
<Connector
    port="8080"
    protocol="HTTP/1.1"
    connectionTimeout="20000" />
```

Do not memorize defaults. Understand what the configuration controls.

### SRE view

If a client cannot establish a connection to Tomcat, investigate the connector/listener/network layer first.

```text
Client
  ↓
TCP
  ↓
Connector
```

---

# 7. Engine

The **Engine** is the top-level processing container within a Tomcat Service.

At a high level:

```text
Connector
    ↓
Engine
```

The Engine receives requests from the Connector and routes them toward the appropriate Host.

You do not normally configure business logic at the Engine level.

---

# 8. Host

A **Host** represents a virtual host inside the Engine.

Conceptually:

```text
Engine
  |
  +-- example.com
  |
  +-- admin.example.com
```

A Host can contain multiple web applications/Contexts.

This allows one Tomcat instance to serve multiple applications or virtual hosts.

---

# 9. Context

A **Context** represents a web application.

For example:

```text
Host
 |
 +-- /reports
 |
 +-- /orders
 |
 +-- /admin
```

If the request is:

```text
http://server:8080/reports/monthly
```

then:

```text
Context Path = /reports
Application Path = /monthly
```

The Context is an important troubleshooting boundary.

Problems here can result in:

- 404
- Application not deployed
- Wrong context path
- Routing problems
- Deployment failures

---

# 10. Servlet Mapping

After Tomcat identifies the web application, it needs to determine which Servlet/resource handles the request.

Conceptually:

```text
/reports/monthly
       ↓
/reports Context
       ↓
Servlet Mapping
       ↓
Reports Servlet
```

Servlet mappings can be configured through:

- Annotations
- Deployment descriptors such as `web.xml`

Incorrect mappings can result in:

```text
404 Not Found
```

---

# 11. Servlet Lifecycle

The Servlet Container controls the Servlet lifecycle.

The simplified lifecycle is:

```text
Servlet class
     ↓
Object created
     ↓
init()
     ↓
service()
     ↓
service()
     ↓
service()
     ↓
destroy()
```

## init()

Called when the Servlet is initialized.

It can be used for initialization work such as:

- Preparing resources
- Reading configuration
- Initializing required state

## service()

Called to process requests.

For HTTP Servlets, request handling commonly involves:

```text
doGet()
doPost()
doPut()
doDelete()
```

## destroy()

Called when the Servlet is being taken out of service.

It can be used for cleanup.

### Important

> The container controls the Servlet lifecycle.

---

# 12. Can One Servlet Handle Multiple Requests?

Yes.

A common misconception is:

```text
1 HTTP Request = 1 Servlet Object
```

That is not generally true.

A Servlet instance can process multiple concurrent requests.

Conceptually:

```text
Request 1 ──> Thread 1
Request 2 ──> Thread 2
Request 3 ──> Thread 3
Request 4 ──> Thread 4
```

Therefore, Servlet code must be designed carefully around shared mutable state.

Poor thread-safety can cause:

- Race conditions
- Corrupted state
- Intermittent failures
- Unexpected responses

This becomes important later when we study Tomcat thread pools and JVM troubleshooting.

---

# 13. Filters

A **Filter** can intercept requests and/or responses before and after Servlet processing.

```text
Request
  ↓
Filter A
  ↓
Filter B
  ↓
Servlet
  ↓
Filter B
  ↓
Filter A
  ↓
Response
```

Common uses:

- Authentication
- Authorization
- Logging
- Correlation/request IDs
- Metrics
- Security headers
- Request preprocessing
- Response processing

### SRE importance

A shared Filter can affect many or all endpoints.

For example:

```text
All Requests
     ↓
Authentication Filter
     ↓
Slow Database Call
     ↓
All Requests Become Slow
```

Therefore, if every endpoint suddenly becomes slow after a middleware/configuration change, investigate shared Filters.

---

# 14. Listeners

**Listeners** allow an application to react to lifecycle or application events.

Examples:

- Application startup
- Application shutdown
- Session creation
- Session destruction
- Request lifecycle events

Conceptually:

```text
Application Startup
      ↓
Listener Event
      ↓
Initialization Logic
```

### SRE importance

Bad startup logic can prevent an application from becoming available:

```text
Tomcat starts
    ↓
Application deployment
    ↓
Listener initialization
    ↓
Exception
    ↓
Application startup failure
```

Therefore, application startup logs are important during deployment failures.

---

# 15. Context Path

The **Context Path** identifies a web application within a Host.

Example:

```text
http://server:8080/orders/
```

Context:

```text
/orders
```

Another application:

```text
http://server:8080/reports/
```

Context:

```text
/reports
```

A root application can use:

```text
/
```

### SRE importance

Incorrect context paths can cause:

- 404
- Reverse-proxy routing problems
- Incorrect application URLs
- Deployment confusion

When Nginx routes `/reports` to Tomcat, understanding the Context Path becomes important.

---

# 16. HTTP Sessions

HTTP is stateless by default.

A **session** allows an application to associate multiple requests with a logical user/session.

Conceptually:

```text
Request 1
   ↓
Session Created
   ↓
Session ID
   ↓
Request 2
   ↓
Same Session
```

A common session identifier is:

```text
JSESSIONID
```

Do not confuse:

```text
Cookie
```

with:

```text
Session
```

A cookie is client-side HTTP data.

A session represents server-side/application state associated with a session identifier.

---

# 17. Cookies

Cookies are small pieces of client-associated HTTP data.

Example:

```text
Set-Cookie: JSESSIONID=abc123
```

The browser may later send:

```text
Cookie: JSESSIONID=abc123
```

Conceptually:

```text
Server
  ↓
Set-Cookie
  ↓
Browser
  ↓
Cookie
  ↓
Next Request
  ↓
Server
```

Important security attributes include:

- `Secure`
- `HttpOnly`
- `SameSite`

---

# 18. Sessions in Multiple Tomcat Nodes

Suppose we have:

```text
Load Balancer
     |
     +-- Tomcat-1
     |
     +-- Tomcat-2
```

If session state exists only in Tomcat-1:

```text
Request 1
   ↓
Tomcat-1
   ↓
Session created
```

Then another request may go to:

```text
Request 2
   ↓
Tomcat-2
   ↓
Session not found
```

This creates an availability/session-consistency problem.

Later we will study:

- Sticky sessions
- Session replication
- External session stores
- Stateless application design

Do not assume one solution is always best.

---

# 19. Forward vs Redirect

These are different concepts.

## Forward

The server internally transfers processing:

```text
Request
  ↓
Servlet A
  ↓
forward
  ↓
Servlet B
```

The client does not normally make another HTTP request because of the forward itself.

## Redirect

The server tells the client to make another request.

```text
Client
  ↓
Server
  ↓
3xx
  ↓
Client
  ↓
New Request
```

### Important SRE difference

A redirect creates another client-visible request and can change:

- URL
- Request count
- Latency
- Authentication flow
- Client behavior

---

# 20. Class Loading

The JVM/Tomcat runtime loads:

```text
Tomcat classes
Application classes
Application libraries
```

Conceptually:

```text
JVM
 |
 +-- Tomcat/container classes
 |
 +-- Application classes
 |
 +-- Application dependencies
```

Common class-loading-related failures:

```text
ClassNotFoundException
NoClassDefFoundError
NoSuchMethodError
```

An application may build successfully but fail at runtime because of:

- Missing dependency
- Wrong library version
- Classpath problem
- Dependency conflict

A dedicated class-loading topic will cover this deeply later.

---

# 21. Connector vs Servlet Container

Do not confuse these.

### Connector

Primarily handles the network-facing side:

```text
Network
  ↓
Connector
```

### Container

Processes/routes the web application request:

```text
Connector
  ↓
Engine
  ↓
Host
  ↓
Context
  ↓
Servlet
```

Simplified:

```text
Network
  ↓
Connector
  ↓
Servlet Container
  ↓
Application
```

---

# 22. Concurrency and Threads

Tomcat can process many requests concurrently.

Conceptually:

```text
Request 1 → Thread 1
Request 2 → Thread 2
Request 3 → Thread 3
Request 4 → Thread 4
```

This connects directly to:

- `maxThreads`
- Executors
- Thread pools
- Blocking operations
- Database connection pools
- Thread exhaustion

A common failure chain is:

```text
High Traffic
     ↓
Threads Busy
     ↓
Requests Wait
     ↓
Latency Increases
     ↓
Timeouts
```

Later we will study Tomcat thread pools in depth.

---

# 23. Production Failure Mapping

## Connection refused

Possible investigation areas:

```text
Process
Port
Connector
Network
Firewall
```

Useful command:

```bash
ss -lntp
```

---

## 404 Not Found

Investigate:

```text
Application deployed?
Context path correct?
URL correct?
Servlet mapping correct?
Resource exists?
Application startup failed?
```

---

## 500 Internal Server Error

Investigate:

```text
Application logs
Tomcat logs
Exceptions
Stack traces
Recent deployment
Configuration
Database
External dependencies
Filters
Listeners
```

---

## Slow requests

Investigate:

```text
Tomcat threads
Thread pool
JVM
Application
Database
Connection pool
External APIs
Network
```

---

## 504 Gateway Timeout

Investigate:

```text
Nginx timeout
Tomcat latency
Thread availability
Application latency
Database latency
Connection pool
External dependency latency
```

---

# 24. SRE Request Investigation Model

When an HTTP request fails, ask these questions in order:

```text
Can I reach the server?
        ↓
Can I establish TCP connection?
        ↓
Is the Tomcat Connector listening?
        ↓
Did the Connector accept the request?
        ↓
Did the Engine route it?
        ↓
Did the correct Host receive it?
        ↓
Did the correct Context receive it?
        ↓
Did Servlet mapping find the handler?
        ↓
Did Filters execute successfully?
        ↓
Did the Servlet/application execute?
        ↓
Did dependencies respond?
        ↓
Did Tomcat return the response?
```

This model is more important than memorizing commands.

---

# 25. Lab

Complete these exercises on your local Linux machine.

> Do not perform destructive changes on production systems.

## Lab 1 — Check Tomcat state

```bash
ps -ef | grep '[j]ava'
```

```bash
ss -lntp
```

If Tomcat is installed:

```bash
find /opt /usr/local /usr/share -maxdepth 5 -iname '*tomcat*' 2>/dev/null
```

Record:

```text
Tomcat process:
PID:
Port:
Installation path:
```

---

## Lab 2 — Inspect `server.xml`

Once Tomcat is installed:

```text
$CATALINA_HOME/conf/server.xml
```

Identify:

```text
Server
Service
Connector
Engine
Host
Context
```

### Screenshot

Add:

```text
img/server-xml-hierarchy.png
```

Markdown:

```markdown
![Tomcat server.xml hierarchy](img/server-xml-hierarchy.png)
```

Sanitize:

- passwords
- tokens
- private keys
- certificates
- company hostnames
- customer data
- sensitive internal IPs

---

## Lab 3 — Identify deployed Contexts

Inspect:

```text
webapps/
```

Record:

```text
Application:
Context path:
How did I identify it?
```

### Screenshot

Optional:

```text
img/webapps-context.png
```

---

## Lab 4 — Observe a request

If Tomcat is running:

```bash
curl -v http://127.0.0.1:8080/
```

If an application exists:

```bash
curl -v http://127.0.0.1:8080/<context>/
```

Record:

```text
URL:
HTTP status:
Important headers:
Context:
Response:
```

---

## Lab 5 — Observe a 404

Run:

```bash
curl -i http://127.0.0.1:8080/does-not-exist
```

Record:

```text
Status:
Response:
Relevant logs:
```

Then answer:

> Which Tomcat/application layer could be responsible for this 404?

---

## Lab 6 — Inspect logs

Find logs:

```bash
ls -lah $CATALINA_BASE/logs/
```

or:

```bash
ls -lah $CATALINA_HOME/logs/
```

Useful:

```bash
tail -n 100 <log-file>
```

```bash
grep -iE 'error|exception|failed' <log-file>
```

Record the log files you find and what each appears to contain.

---

## Lab 7 — Observe session cookies

If your test application creates sessions:

```bash
curl -i -c cookies.txt http://127.0.0.1:8080/<context>/
```

Then:

```bash
cat cookies.txt
```

Send the cookie back:

```bash
curl -i -b cookies.txt http://127.0.0.1:8080/<context>/
```

Look for:

```text
JSESSIONID
```

If your application does not create sessions, document that instead of forcing a result.

---

## Lab 8 — Observe Java threads

If Tomcat is running:

```bash
pgrep -af java
```

Then:

```bash
ps -L -p <PID>
```

Observe that a Java process contains multiple threads.

Do not perform advanced thread-dump analysis yet. That will be covered later.

---

# 26. Interview Questions

Answer these **without looking at the notes**.

### Q1
What is a Servlet?

### Q2
What is a Servlet Container?

### Q3
Why do we need a Servlet Container?

### Q4
Why is Tomcat called a Servlet Container?

### Q5
Explain:

```text
Connector → Engine → Host → Context → Servlet
```

### Q6
What is the responsibility of a Tomcat Connector?

### Q7
What is an Engine?

### Q8
What is a Host in Tomcat?

### Q9
What is a Context?

### Q10
What is a Context Path? Give an example.

### Q11
What is Servlet mapping?

### Q12
Explain the Servlet lifecycle.

### Q13
What is the difference between `init()`, `service()`, and `destroy()`?

### Q14
Can the same Servlet instance handle multiple concurrent requests? Why does this matter?

### Q15
What is a Servlet Filter? Give three production use cases.

### Q16
What is a Servlet Listener?

### Q17
How can a Listener cause an application startup failure?

### Q18
What is an HTTP session?

### Q19
What is `JSESSIONID`?

### Q20
What is the difference between a cookie and a server-side session?

### Q21
Why do sessions become an issue when multiple Tomcat nodes are behind a load balancer?

### Q22
What is the difference between forward and redirect?

### Q23
Why can a bad Filter cause application-wide latency?

### Q24
What is the difference between a Connector and the Servlet Container?

### Q25
Tomcat accepts TCP connections but `/reports` returns 404. Which layers would you investigate?

### Q26
Tomcat is running, the application is deployed, but every request to `/orders` returns 404. Give a logical troubleshooting sequence.

### Q27
A request reaches Tomcat but becomes slow only after authentication is enabled. What shared component would you investigate?

### Q28
Users randomly lose sessions after requests are distributed between two Tomcat nodes. What could be happening?

### Q29
A WAR deploys but the application fails during startup with `ClassNotFoundException`. What does this suggest?

### Q30 — Production scenario

Users report:

> "All endpoints suddenly became slow after a configuration change. Tomcat is running and CPU is normal."

Explain how Filters, database calls, thread pools, and dependencies could be involved.

### Q31 — Deep SRE scenario

Nginx returns 504. Direct `curl` to Tomcat works, but the application sometimes takes 40 seconds to respond.

Which layers would you investigate and what evidence would you collect?

### Q32 — Architecture

Explain why a Servlet Container should not be confused with the network Connector.

### Q33 — Concurrency

Why is it dangerous for a Servlet to keep request-specific mutable data in an instance variable?

### Q34 — Incident

A deployment succeeds, but users immediately receive 500 errors. Tomcat is healthy and the WAR exists.

What application/container lifecycle stages would you investigate?

### Q35 — Design

If you had two Tomcat nodes and an application uses in-memory HTTP sessions, what design options would you consider for high availability?

---

# 27. Topic Completion Criteria

Do not mark this topic complete until you can explain, in your own words:

- [ ] What a Servlet is
- [ ] What a Servlet Container is
- [ ] Why Tomcat provides a Servlet Container
- [ ] Connector
- [ ] Engine
- [ ] Host
- [ ] Context
- [ ] Context Path
- [ ] Servlet Mapping
- [ ] Servlet Lifecycle
- [ ] Filters
- [ ] Listeners
- [ ] Sessions
- [ ] Cookies
- [ ] `JSESSIONID`
- [ ] Forward vs Redirect
- [ ] Class loading basics
- [ ] Thread/concurrency relationship
- [ ] 404 troubleshooting
- [ ] 500 troubleshooting
- [ ] 504 troubleshooting
- [ ] Complete all labs
- [ ] Add useful screenshots
- [ ] Answer all interview questions
- [ ] Review answers with mentor

---

# Key Mental Model

```text
Network
   ↓
Connector
   ↓
Engine
   ↓
Host
   ↓
Context
   ↓
Filter
   ↓
Servlet
   ↓
Application
   ↓
Database / APIs
```

For SRE:

```text
Symptom
   ↓
Identify failing layer
   ↓
Collect evidence
   ↓
Form hypothesis
   ↓
Test hypothesis
   ↓
Mitigate
   ↓
Verify
   ↓
Root Cause
```

---

## Next Topic

**03 — Tomcat Architecture & Internal Components**

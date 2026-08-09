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

## Completion criteria

Do not mark this topic complete until:

- Theory is understood
- Lab is actually completed
- Actual observations are documented
- Useful screenshots are added
- All 15 questions are answered
- SRE/production implications are understood

Next: **02 — Servlet Container**

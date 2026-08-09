# Tomcat SRE Master Handbook

This repository is a hands-on Tomcat/SRE learning system for production operations and top product-company SRE/Platform/Cloud interview preparation.

## Standard for this repository

We do not stop at "how to start Tomcat."

For every topic:

1. Understand the concept.
2. Practice it on Linux.
3. Observe normal behavior.
4. Intentionally create a safe failure when possible.
5. Troubleshoot using evidence.
6. Document the result.
7. Create/update a production runbook.
8. Create an incident simulation when useful.
9. Add interview questions and system-design implications.

## Coverage

Fundamentals → Architecture → Installation → Configuration → Connectors → Deployment → Runtime → JVM → Threads → Classloading → Logging → Networking → Nginx → TLS/Security → Database → Performance → Monitoring → Observability → HA → Capacity → Operations → Troubleshooting → Runbooks → Incidents → Postmortems → Interview preparation.

## SRE mental model

```text
Client
  ↓
DNS / Load Balancer
  ↓
Nginx
  ↓
Tomcat Connector
  ↓
Tomcat Thread / Executor
  ↓
Java Application / Servlet
  ↓
Connection Pool
  ↓
Database / External Services
```

A process being alive does not mean the application is healthy.

## Learning rule

Do not fill everything at once. The directory structure is the syllabus. We will complete one topic at a time with real Linux practice.

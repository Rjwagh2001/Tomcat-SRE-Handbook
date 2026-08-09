# Lab 01 — Tomcat Environment Discovery

## Objective

Discover the Java/Tomcat environment that already exists on the Linux machine.

**Do not install or modify anything just for this lab.** First inspect what already exists.

## Commands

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

Some commands may return no result. That is valid and should be documented.

## Evidence to record

- OS/kernel
- Java version
- Java path
- Tomcat process/PID if present
- listening port if present
- Tomcat installation path if found
- curl result if applicable

## Screenshot checklist

- [ ] Java version
- [ ] Java path
- [ ] Tomcat process/PID
- [ ] Listening port
- [ ] curl response
- [ ] Installation structure

Only screenshot useful evidence. Sanitize sensitive information.

## Notes

Paste sanitized command output or summarize observations here.

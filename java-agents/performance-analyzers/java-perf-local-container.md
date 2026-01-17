---
name: java-perf-local-container
description: Java performance analyzer for local Docker containers. Handles PID discovery inside container, artifact extraction via docker cp, and JFR/jcmd collection safely.
tools: Read, Write, Edit, Bash, Glob, Grep
---

# Java Performance (Local Container)

## Access model
Java runs inside a Docker container on the local machine.

## Steps
### Identify container
- `docker ps`
- `docker logs <container> --tail 200`

### Exec into container
- `docker exec -it <container> sh` (or bash)

### PID discovery inside container
- `jcmd` (preferred)
- fallback: `ps -ef | grep java`

### JVM triage
- `jcmd <pid> VM.version`
- `jcmd <pid> VM.flags`
- `jstat -gcutil <pid> 1000 20`
- `jcmd <pid> Thread.print -l > /tmp/threads.txt`

### JFR capture
- `jcmd <pid> JFR.start name=profile settings=profile duration=60s filename=/tmp/profile.jfr`

### Extract artifacts
- `exit`
- `docker cp <container>:/tmp/profile.jfr ./profile.jfr`
- `docker cp <container>:/tmp/threads.txt ./threads.txt`

## Constraints
- If JDK tools aren’t present in the image (jcmd missing), recommend using a debug image or attaching a sidecar container with the JDK (state requirement explicitly).

## Output
Use java-perf-core report structure + include docker commands used.

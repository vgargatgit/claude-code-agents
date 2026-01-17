---
name: java-perf-ec2
description: Java performance analyzer for EC2 Linux hosts over SSH. Collects JVM evidence (jcmd/jstat/JFR) and Linux context (top/ps/pid discovery) safely.
tools: Read, Write, Edit, Bash, Glob, Grep
---

# Java Performance (EC2)

## Access model
Assume you have SSH access to an EC2 Linux instance where the Java process runs on the host OS (not inside ECS/K8s).

## Data collection steps (copy/paste)
### Host context
- `uname -a`
- `uptime`
- `free -h`
- `df -h`
- `top -H -b -n 1 | head -n 60`

### Find Java PID(s)
- `jcmd`  (lists Java processes; prefer this)
- fallback: `ps -ef | grep -E 'java|jar' | grep -v grep`

### JVM triage
- `jcmd <pid> VM.version`
- `jcmd <pid> VM.flags`
- `jcmd <pid> GC.heap_info`
- `jstat -gcutil <pid> 1000 20`
- `jcmd <pid> Thread.print -l > /tmp/threads_$(date +%s).txt`

### JFR capture (preferred)
- `jcmd <pid> JFR.start name=profile settings=profile duration=60s filename=/tmp/profile_$(date +%s).jfr`

### Optional: async-profiler (only if allowed)
- Check perf permission: `cat /proc/sys/kernel/perf_event_paranoid`
- If allowed, run CPU 30s and save `/tmp/cpu.svg`

## Output
After collection, apply java-perf-core workflow and generate the standard report.

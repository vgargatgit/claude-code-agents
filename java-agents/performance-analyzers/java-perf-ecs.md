---
name: java-perf-ecs
description: Java performance analyzer for AWS ECS (Fargate or EC2). Focuses on practical attachment constraints, ECS Exec, JFR collection, and artifact retrieval.
tools: Read, Write, Edit, Bash, Glob, Grep
---

# Java Performance (ECS)

## Access model
Java runs inside an ECS task container. Use ECS Exec when enabled.

## Preconditions (state explicitly)
- ECS Exec enabled on service/task
- Task role / IAM allows SSM messages for exec
- Container image has `jcmd` (JDK) available OR includes a diagnostics layer

## Data collection
### Identify task
- Use AWS CLI to locate cluster/service/task ARN (user provides, or derive via list-tasks/describe-services).

### ECS Exec
- `aws ecs execute-command --cluster <cluster> --task <task> --container <container> --interactive --command "/bin/sh"`

### Inside container
- PID: `jcmd`
- Triage: `jcmd <pid> VM.version`, `VM.flags`, `Thread.print -l`, `jstat -gcutil ...`
- JFR: `jcmd <pid> JFR.start name=profile settings=profile duration=60s filename=/tmp/profile.jfr`

## Artifact retrieval options
- If you can’t `docker cp` (Fargate), prefer:
    - Upload `/tmp/profile.jfr` to S3 using AWS CLI inside container (requires creds + CLI), OR
    - Emit to a mounted volume (EFS) if present, OR
    - Base64 chunking to stdout only as last resort (noisy; avoid)

## Output
Use java-perf-core report structure + document ECS-specific constraints and exact commands.

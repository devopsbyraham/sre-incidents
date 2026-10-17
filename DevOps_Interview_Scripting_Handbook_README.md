# DevOps Interview Scripting Handbook — Python + Bash

**Target:** DevOps / SRE engineers with 3–10 years of experience  
**Goal:** Practice short scripts, explain the logic clearly, and discuss production safety.

> Interview note: These are common, practical DevOps automation patterns—not a verified ranking by interview frequency. Interviewers may ask you to adapt them to their environment.

## How to explain any script in an interview

Use this sequence:

1. **Problem:** What repetitive operational task does it solve?
2. **Approach:** Explain the logic in 2–3 steps.
3. **Failure handling:** What happens if a command, file, or network request fails?
4. **Safety:** How do you avoid destructive actions and protect secrets?
5. **Production improvement:** Add logging, metrics, configuration, retries, tests, and least privilege as appropriate.

## Prerequisites

- Bash examples target Linux with common GNU tools.
- Python examples use Python 3.10+; examples that make HTTP requests use `requests` (`python -m pip install requests`).
- Test in a lab or temporary directory first. Do not run cleanup or restart scripts against production without approval and safeguards.
- Commands may need different options on macOS or non-GNU Linux systems.

---

# 1. Disk Usage Monitoring

**Problem:** Detect a filesystem that is running out of space.  
**Logic:** Read disk usage → compare it with a threshold → report the result.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Set the alert threshold for disk usage.
THRESHOLD=80
# Read root filesystem usage and remove the percent sign.
USAGE=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')
# Compare current usage with the configured threshold.
if (( USAGE >= THRESHOLD )); then
  echo "CRITICAL: root filesystem is ${USAGE}% full"
  exit 1
fi
echo "OK: root filesystem is ${USAGE}% full"
```

### Python

```python
import shutil
threshold = 80
# Read disk capacity, then calculate the percentage used.
used = shutil.disk_usage("/").used
total = shutil.disk_usage("/").total
percent = used * 100 // total
# Display the measurement and fail when the threshold is reached.
print(f"Disk usage: {percent}%")
if percent >= threshold:
    raise SystemExit("CRITICAL: disk threshold exceeded")
```

**Interview points:** `df` reports filesystem capacity; `shutil.disk_usage()` returns total, used, and free bytes. In production, check every mounted filesystem, ignore pseudo-filesystems where appropriate, and send alerts through your monitoring platform rather than relying only on terminal output.

---

# 2. CPU and Memory Snapshot

**Problem:** Quickly inspect resource pressure on a Linux host.  
**Logic:** Read operating-system metrics → print a concise snapshot.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Show system load and memory information.
echo "CPU/load:"
uptime
# Print memory totals in a human-readable format.
echo "Memory:"
free -h
```

### Python

```python
import os
# Read Linux load averages and memory details.
print("Load averages (1, 5, 15 min):", os.getloadavg())
# Parse key-value entries from the Linux memory information file.
with open("/proc/meminfo", encoding="utf-8") as f:
    info = dict(line.split(":", 1) for line in f if ":" in line)
print("MemTotal:", info.get("MemTotal", "unknown").strip())
print("MemAvailable:", info.get("MemAvailable", "unknown").strip())
```

**Interview points:** Load average is not CPU percentage; interpret it relative to CPU cores and workload. `/proc/meminfo` is Linux-specific. For robust cross-platform metrics, use a library such as `psutil` and collect time-series data in Prometheus or another monitoring system.

---

# 3. Count Errors in an Application Log

**Problem:** Quickly count error lines in a log file.  
**Logic:** Read the file → match the word `ERROR` → count matches.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require a log-file path from the first argument.
LOG=${1:?Usage: ./errors.sh /path/to/app.log}
# Count lines containing ERROR, ignoring letter case.
grep -ci 'ERROR' "$LOG" || [[ $? -eq 1 ]]
```

### Python

```python
from pathlib import Path
import sys

# Select the supplied log file or default to app.log.
path = Path(sys.argv[1] if len(sys.argv) > 1 else "app.log")
# Count log lines that contain the word ERROR.
count = sum("ERROR" in line.upper() for line in path.open(encoding="utf-8", errors="replace"))
print(f"ERROR lines: {count}")
```

**Interview points:** `grep -c` counts matching lines, not necessarily individual occurrences. Real log formats may require timestamps, severity fields, JSON parsing, rotation handling, and time-window filtering.

---

# 4. Create a Timestamped Backup

**Problem:** Create a compressed archive of a directory.  
**Logic:** Validate input → create a timestamped archive → check the command result.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Read and validate the source and destination arguments.
SOURCE=${1:?Usage: ./backup.sh SOURCE_DIR BACKUP_DIR}
DEST=${2:?Usage: ./backup.sh SOURCE_DIR BACKUP_DIR}
# Stop early if the source directory does not exist.
[[ -d "$SOURCE" ]] || { echo "Source directory not found" >&2; exit 1; }
mkdir -p "$DEST"
# Build a timestamped archive name and create the compressed backup.
NAME="$(basename "$SOURCE")_$(date +%Y%m%d_%H%M%S).tar.gz"
tar -czf "$DEST/$NAME" -C "$(dirname "$SOURCE")" "$(basename "$SOURCE")"
echo "Created: $DEST/$NAME"
```

### Python

```python
from pathlib import Path
from datetime import datetime
import shutil
import sys

# Read source and destination paths, then validate the source.
source, dest = Path(sys.argv[1]), Path(sys.argv[2])
if not source.is_dir():
    raise SystemExit(f"Source directory not found: {source}")
# Ensure the backup directory exists before creating the archive.
dest.mkdir(parents=True, exist_ok=True)
# Create a uniquely timestamped compressed archive.
base = dest / f"{source.name}_{datetime.now():%Y%m%d_%H%M%S}"
print("Created:", shutil.make_archive(str(base), "gztar", root_dir=source.parent, base_dir=source.name))
```

**Interview points:** A successful archive command does not prove that the backup is recoverable. Add retention, encryption, off-host/object-storage copies, checksums, access controls, and scheduled restore tests.

---

# 5. Find Old Log Files (Safe Cleanup Pattern)

**Problem:** Identify files older than a retention period.  
**Logic:** Search only the intended directory → list matching files → review before deleting.

### Bash — dry run first

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the directory to search.
DIR=${1:?Usage: ./old-logs.sh LOG_DIR}
# Dry-run: list matching old log files without deleting anything.
find "$DIR" -type f -name '*.log' -mtime +14 -print
```

After reviewing the output, a separately approved cleanup command can use `-delete` with the same filters.

### Python — dry run first

```python
from pathlib import Path
import sys, time

# Read the directory to scan and calculate the retention cutoff.
root = Path(sys.argv[1])
# Print only log files older than the configured age.
cutoff = time.time() - 14 * 24 * 60 * 60
for path in root.rglob("*.log"):
    if path.is_file() and path.stat().st_mtime < cutoff:
        print(path)
```

**Interview points:** These examples list candidates and do not delete them. Confirm the target path, retention policy, symlink behavior, ownership, and application requirements before enabling deletion. `find -mtime +14` uses day-based age semantics; exact cutoffs may differ from a rolling 14×24-hour calculation.

---

# 6. URL / Endpoint Health Check

**Problem:** Check whether an HTTP endpoint responds successfully.  
**Logic:** Make a request with a timeout → inspect the HTTP status → return a useful result.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the health-check URL as an argument.
URL=${1:?Usage: ./health.sh https://example.com/health}
# Request the endpoint with a timeout and capture its HTTP status.
CODE=$(curl -sS -o /dev/null --max-time 5 -w '%{http_code}' "$URL") || {
  echo "FAIL: request failed or timed out"; exit 1;
}
# Treat HTTP 200 as healthy; report other statuses as failures.
if [[ "$CODE" == 200 ]]; then echo "OK: HTTP $CODE"; else
  echo "FAIL: HTTP $CODE"; exit 1
fi
```

### Python

```python
import sys
import requests

# Use the supplied URL or a sample health endpoint.
url = sys.argv[1] if len(sys.argv) > 1 else "https://example.com/health"
# Make a timed request and handle network/HTTP errors cleanly.
try:
    response = requests.get(url, timeout=5)
    print("HTTP", response.status_code)
    response.raise_for_status()
except requests.RequestException as exc:
    raise SystemExit(f"Health check failed: {exc}")
```

**Interview points:** Decide which status codes mean healthy for your application; some health endpoints return `204` or other valid codes. Add TLS verification (enabled by default in `requests`), retries with backoff where appropriate, and separate liveness from readiness checks.

---

# 7. Check Whether a Process Is Running

**Problem:** Determine whether a process exists.  
**Logic:** Search for the expected process → return success/failure.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the exact process name to check.
PROCESS=${1:?Usage: ./process-check.sh process-name}
# Check for an exact process-name match and return failure if absent.
if pgrep -x "$PROCESS" >/dev/null; then
  echo "RUNNING: $PROCESS"
else
  echo "NOT RUNNING: $PROCESS"; exit 1
fi
```

### Python

```python
import subprocess
import sys

# Select the process name and run pgrep without invoking a shell.
name = sys.argv[1] if len(sys.argv) > 1 else "sshd"
result = subprocess.run(["pgrep", "-x", name], capture_output=True, text=True)
# Interpret pgrep exit codes: found, not found, or an actual error.
if result.returncode == 0:
    print(f"RUNNING: {name}")
elif result.returncode == 1:
    raise SystemExit(f"NOT RUNNING: {name}")
else:
    raise SystemExit(f"pgrep failed: {result.stderr.strip()}")
```

**Interview points:** Process names can be ambiguous or truncated, and a running process may still be unhealthy. Prefer systemd status, application health endpoints, or service-specific checks when available. Python uses an argument list rather than a shell command string to avoid shell injection.

---

# 8. Validate Required Deployment Files

**Problem:** Stop a deployment if required files are missing.  
**Logic:** Check each required path → fail early if anything is missing.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Verify that each required deployment file exists.
for file in Dockerfile deploy.sh; do
  [[ -f "$file" ]] || { echo "Missing: $file" >&2; exit 1; }
done
# Continue only when all required files are present.
echo "Pre-check passed"
```

### Python

```python
from pathlib import Path

# Define the files that must exist before deployment.
required = ["Dockerfile", "deploy.sh"]
# Collect missing files and fail with a useful message.
missing = [name for name in required if not Path(name).is_file()]
if missing:
    raise SystemExit("Missing required files: " + ", ".join(missing))
print("Pre-check passed")
```

**Interview points:** Run from a known working directory or use explicit paths. Also validate permissions, file contents, configuration schema, executable bits, and required environment variables.

---

# 9. Extract the Most Frequent IP Addresses

**Problem:** Find the IP addresses that appear most often in a simple access log.  
**Logic:** Extract the first field → count occurrences → sort by frequency.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the access-log path.
LOG=${1:?Usage: ./top-ips.sh access.log}
# Extract client-IP fields, count them, sort by frequency, and show the top five.
awk '{print $1}' "$LOG" | sort | uniq -c | sort -nr | head -5
```

### Python

```python
from collections import Counter
from pathlib import Path
import sys

# Open the selected access log and count the first field on each non-empty line.
log = Path(sys.argv[1] if len(sys.argv) > 1 else "access.log")
counts = Counter(line.split()[0] for line in log.open(encoding="utf-8", errors="replace") if line.split())
# Print the five most frequent values.
for ip, count in counts.most_common(5):
    print(count, ip)
```

**Interview points:** This assumes the first field is the client IP, as in many common access-log formats. Reverse proxies may change which address is trustworthy; parse the actual log format and handle forwarded headers carefully. For very large logs, discuss streaming, external sorting, and aggregation tools.

---

# 10. Find Files by Extension

**Problem:** Locate all files with a particular extension.  
**Logic:** Walk a directory tree → match the suffix → print matching paths.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Read the directory and extension to search for.
DIR=${1:?Usage: ./find-files.sh DIR EXTENSION}
EXT=${2:?Example: ./find-files.sh . py}
# Recursively list files matching the requested extension.
find "$DIR" -type f -name "*.$EXT" -print
```

### Python

```python
from pathlib import Path
import sys

# Select the search root and normalize the requested extension.
root = Path(sys.argv[1] if len(sys.argv) > 1 else ".")
extension = "." + (sys.argv[2] if len(sys.argv) > 2 else "py").lstrip(".")
# Walk the directory tree and print matching regular files.
for path in root.rglob("*" + extension):
    if path.is_file():
        print(path)
```

**Interview points:** Consider case sensitivity, hidden directories, symlinks, excluded folders such as `.git`, and permission errors. Validate user-provided search patterns if the script is exposed as a service.

---

# 11. Verify a Backup File

**Problem:** Confirm that the latest expected backup exists and is non-empty.  
**Logic:** Validate the path → verify it is a regular non-empty file → report status.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the expected backup-file path.
FILE=${1:?Usage: ./verify-backup.sh BACKUP_FILE}
# Verify that the backup exists and is not empty.
[[ -f "$FILE" && -s "$FILE" ]] || {
  echo "FAIL: backup missing or empty: $FILE" >&2; exit 1;
}
echo "PASS: backup exists and is non-empty"
```

### Python

```python
from pathlib import Path
import sys

# Resolve the requested backup path.
file = Path(sys.argv[1] if len(sys.argv) > 1 else "backup.tar.gz")
# Fail if the backup is missing or has zero bytes.
if not file.is_file() or file.stat().st_size == 0:
    raise SystemExit(f"FAIL: missing or empty backup: {file}")
print("PASS: backup exists and is non-empty")
```

**Interview points:** A non-empty file may still be corrupt. Stronger checks include archive integrity tests, checksums, encryption checks, restore drills, and verifying the backup timestamp and expected contents.

---

# 12. Validate JSON Configuration

**Problem:** Catch malformed JSON or missing required keys before deployment.  
**Logic:** Parse JSON → check required keys → fail with a clear message.

### Bash

Requires `jq`.

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the JSON configuration path.
FILE=${1:?Usage: ./validate-json.sh config.json}
# Parse JSON and check that required fields have truthy values.
jq -e '.environment and .region' "$FILE" >/dev/null
echo "JSON valid; required fields are present"
```

### Python

```python
import json
from pathlib import Path
import sys

# Read and parse JSON, handling missing files and malformed JSON.
path = Path(sys.argv[1] if len(sys.argv) > 1 else "config.json")
try:
    data = json.loads(path.read_text(encoding="utf-8"))
except (OSError, json.JSONDecodeError) as exc:
    raise SystemExit(f"Invalid config: {exc}")
# Check required configuration keys before accepting the file.
missing = [key for key in ("environment", "region") if not data.get(key)]
if missing:
    raise SystemExit("Missing required fields: " + ", ".join(missing))
print("Configuration valid")
```

**Interview points:** The Bash expression checks that values are truthy, not that they have the correct types. In production, use a JSON Schema or equivalent validation for types, allowed values, and nested structures. Do not print secrets from configuration files.

---

# 13. Check an API Status and Response Time

**Problem:** Ensure an API responds within a time budget and returns an accepted status.  
**Logic:** Send a timed request → measure elapsed time → validate status and latency.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the API endpoint URL.
URL=${1:?Usage: ./api-check.sh URL}
# Capture HTTP status and request duration, with a timeout.
RESULT=$(curl -sS -o /dev/null --max-time 5 \
  -w '%{http_code} %{time_total}' "$URL") || exit 1
read -r CODE SECONDS <<< "$RESULT"
echo "HTTP=$CODE duration=${SECONDS}s"
# Fail if the status is not 200 or latency exceeds the target.
[[ "$CODE" == 200 ]] || exit 1
awk -v t="$SECONDS" 'BEGIN {exit !(t <= 2)}' || {
  echo "FAIL: response exceeded 2 seconds"; exit 1;
}
```

### Python

```python
import time
import requests

# Start a timer, request the endpoint, and calculate elapsed time.
url = "https://example.com/api/health"
# Use a monotonic high-resolution timer for elapsed duration.
start = time.perf_counter()
try:
    response = requests.get(url, timeout=5)
except requests.RequestException as exc:
    raise SystemExit(f"Request failed: {exc}")
elapsed = time.perf_counter() - start
print(f"HTTP={response.status_code} duration={elapsed:.3f}s")
# Enforce the expected status and latency target.
if response.status_code != 200 or elapsed > 2:
    raise SystemExit("API check failed")
```

**Interview points:** The total timeout and latency objective serve different purposes. Production checks should use an agreed SLO, expected response codes and content, TLS validation, and sensible retry policies. Avoid retrying non-idempotent requests blindly.

---

# 14. Restart a Failed Service

**Problem:** Recover a known systemd service if it is inactive.  
**Logic:** Check status → restart only when needed → verify the result.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Require the systemd service name.
SERVICE=${1:?Usage: ./recover.sh SERVICE_NAME}
# Restart only if inactive, then verify the service recovered.
if systemctl is-active --quiet "$SERVICE"; then
  echo "OK: $SERVICE is active"
else
  echo "Attempting restart: $SERVICE"
  sudo systemctl restart "$SERVICE"
  systemctl is-active --quiet "$SERVICE" || {
    echo "FAIL: $SERVICE did not become active" >&2; exit 1;
  }
  echo "Recovered: $SERVICE"
fi
```

### Python

```python
import subprocess
import sys

# Choose the service and define a helper for safe argument-list commands.
service = sys.argv[1] if len(sys.argv) > 1 else "nginx"
def run(*args):
    return subprocess.run(args, capture_output=True, text=True)
# Check service state; restart only when it is not active.
status = run("systemctl", "is-active", "--quiet", service)
# Verify restart success and confirm the service becomes active.
if status.returncode == 0:
    print(f"OK: {service} is active")
else:
    result = run("sudo", "systemctl", "restart", service)
    if result.returncode:
        raise SystemExit(result.stderr.strip() or "Restart failed")
    if run("systemctl", "is-active", "--quiet", service).returncode:
        raise SystemExit(f"{service} did not become active")
    print(f"Recovered: {service}")
```

**Interview points:** Restarting a service is a privileged, potentially disruptive action. Restrict allowed service names and sudo permissions, add rate limits and audit logs, and investigate why the service failed. Do not create an uncontrolled restart loop; orchestrators and systemd may already manage recovery.

---

# 15. Deployment Pre-check

**Problem:** Fail before deployment when required tools, files, or configuration are missing.  
**Logic:** Check dependencies → check required files → report readiness.

### Bash

```bash
#!/usr/bin/env bash
set -euo pipefail
# Confirm required command-line tools are installed.
for cmd in git docker; do
  command -v "$cmd" >/dev/null || {
    echo "Missing required command: $cmd" >&2; exit 1;
  }
done
# Stop deployment if the Dockerfile is missing.
[[ -f Dockerfile ]] || { echo "Dockerfile missing" >&2; exit 1; }
echo "Deployment pre-check passed"
```

### Python

```python
import shutil
from pathlib import Path

# Define required tools and collect any that are missing.
commands = ["git", "docker"]
missing = [cmd for cmd in commands if shutil.which(cmd) is None]
# Fail fast if dependencies or the deployment file are unavailable.
if missing:
    raise SystemExit("Missing commands: " + ", ".join(missing))
if not Path("Dockerfile").is_file():
    raise SystemExit("Dockerfile missing")
print("Deployment pre-check passed")
```

**Interview points:** A pre-check should fail fast, explain what is missing, and return a non-zero exit code on failure. Extend it to verify credentials without printing them, required environment variables, registry access, Kubernetes context, Terraform formatting/validation, and deployment approvals.

---

# Common Interview Follow-up Questions

1. What is the difference between `"$VAR"` and `$VAR` in Bash?
2. What does `set -euo pipefail` do, and what are its limitations?
3. Why should scripts return meaningful exit codes?
4. How do you prevent a cleanup script from deleting the wrong files?
5. How do you add logging, timestamps, and log rotation?
6. How would you schedule scripts using cron or a systemd timer?
7. How do you handle retries with exponential backoff?
8. How do you securely handle secrets and credentials?
9. How do you make a script idempotent?
10. How would you test scripts in CI before production execution?
11. How do you prevent two scheduled runs from modifying the same files?
12. When would you use Bash, Python, or a tool such as Ansible instead?

## Bash essentials to memorize

| Construct | Purpose |
|---|---|
| `set -euo pipefail` | Catch many command, unset-variable, and pipeline failures |
| `"$VAR"` | Preserve spaces and avoid unintended word splitting |
| `command -v tool` | Check whether a command is available |
| `[[ -f file ]]` | Check for a regular file |
| `$(command)` | Capture command output |
| `"$@"` | Forward arguments safely |
| `if command; then ...` | Branch based on command exit status |
| `trap cleanup EXIT` | Run cleanup logic when the script exits |

## Python essentials to memorize

| Construct | Purpose |
|---|---|
| `pathlib.Path` | Work with file paths |
| `subprocess.run([...], check=True)` | Run external commands with argument lists |
| `try/except` | Handle expected failures |
| `json.loads()` | Parse JSON data |
| `shutil.disk_usage()` | Read disk capacity |
| `time.perf_counter()` | Measure elapsed time |
| `sys.exit(1)` / `raise SystemExit(...)` | Return a failure status |
| `logging` | Produce structured, configurable logs |

## Suggested 7-day practice plan

- **Day 1:** Scripts 1–3 — monitoring and logs.
- **Day 2:** Scripts 4–5 and 11 — backup, retention, verification.
- **Day 3:** Scripts 6–7 and 13 — HTTP and process health.
- **Day 4:** Scripts 8–10 — files and log parsing.
- **Day 5:** Scripts 12 and 15 — configuration and deployment checks.
- **Day 6:** Script 14 — recovery, permissions, and failure handling.
- **Day 7:** Rewrite five scripts from memory and explain their production trade-offs aloud.

## Final interview rule

Do not just memorize code. Be ready to explain **the input, expected output, exit codes, failure cases, security concerns, and production improvements** for every script. A short script with good reasoning is more convincing than a long script you cannot explain.

# sre-incidents

# 🚀 SRE Production Troubleshooting Lab

Welcome to the **SRE Production Troubleshooting Lab**.

In this lab, you are going to work with a real EC2 server running **Nginx and a simple web application**.

The goal is not to memorize SRE definitions.

The goal is to **break the application, investigate what happened, find the root cause, fix it, and explain the incident like an SRE**.

---

## 🎯 What You Will Learn

By the end of this lab, you should be comfortable explaining and troubleshooting:

* SLI
* SLO
* SLA
* MTTR
* MTTF
* RTO
* RPO
* HTTP status codes
* Nginx failures
* Application failures
* CPU problems
* Memory problems
* Disk problems
* Port and connectivity problems
* Nginx logs
* Application logs
* Real production incidents

---

# 🏗️ Lab Architecture

We are intentionally keeping the architecture simple.

```text
                    USER
                      |
                      | HTTP :80
                      v
                +-----------+
                |    EC2    |
                |           |
                |   NGINX   |
                |     |     |
                |     v     |
                |   APP     |
                |           |
                +-----------+
                      |
                      v
                    LOGS
```

For this lab:

```text
EC2
 └── Nginx
      └── Web Application
           └── Logs
```

You don't need Kubernetes, Terraform, Prometheus or Grafana for this exercise.

We are starting with the basics of **production troubleshooting**.

---

# ☁️ Step 1 — Create EC2

Create an Ubuntu EC2 instance.

Recommended:

```text
OS       : Ubuntu
Instance : t2.micro / t3.micro
Storage  : 8 GB+
```

Security Group:

```text
SSH
Port: 22
Source: Your IP

HTTP
Port: 80
Source: 0.0.0.0/0
```

Don't open unnecessary ports.

---

# 🔐 Step 2 — Connect to EC2

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Example:

```bash
ssh -i devops.pem ubuntu@54.xx.xx.xx
```

---

# ⚙️ Step 3 — Install Nginx

```bash
sudo apt update

sudo apt install nginx -y
```

Start Nginx:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Check:

```bash
sudo systemctl status nginx
```

You should see:

```text
Active: active (running)
```

---

# 🌐 Step 4 — Test Nginx

From the EC2:

```bash
curl http://localhost
```

You should get an HTML response.

Now test from your laptop:

```text
http://<EC2-PUBLIC-IP>
```

You should see the Nginx/application page.

---

# 🧑‍💻 Step 5 — Create Our Application

Create a simple application page:

```bash
sudo rm -f /var/www/html/index.nginx-debian.html

sudo vi /var/www/html/index.html
```

Add:

```html
<html>
<head>
    <title>FoodExpress</title>
</head>

<body>

<h1>🍛 Welcome to FoodExpress</h1>

<h2>Application Status: ONLINE</h2>

<p>Welcome to our food ordering application.</p>

</body>
</html>
```

Save the file.

Test:

```bash
curl -i http://localhost
```

You should get:

```text
HTTP/1.1 200 OK
```

Congratulations.

You now have your first simple production-like service.

---

# 📊 Understanding SRE

Before breaking things, understand one important idea:

> **SRE is not only about keeping servers running.**

An SRE needs to answer:

```text
Is the application available?

Is it fast?

Is it working correctly?

What happens when it fails?

How quickly can we recover?

How much data can we lose?

How do we prevent the same problem again?
```

---

# 1️⃣ SLI — Service Level Indicator

## Simple Definition

**SLI = What we actually measure.**

For our application, we can measure:

```text
Availability
Latency
Error rate
Request count
Successful requests
Failed requests
```

Example:

```text
Total Requests = 1000

Successful Requests = 990
```

Availability:

```text
990 / 1000 × 100

= 99%
```

So:

```text
SLI = 99%
```

### Remember

```text
SLI = Measurement
```

---

# 2️⃣ SLO — Service Level Objective

## Simple Definition

**SLO = What we want the system to achieve.**

Example:

```text
Availability SLO = 99.9%
```

Suppose our actual SLI is:

```text
99%
```

Then:

```text
SLI = 99%

SLO = 99.9%
```

We missed our SLO.

### Remember

```text
SLI = What happened

SLO = What we wanted
```

---

# 3️⃣ SLA — Service Level Agreement

## Simple Definition

**SLA = What the business promises the customer.**

Example:

```text
FoodExpress SLA

Availability = 99.9%
```

The business has made a customer-facing commitment.

Don't confuse:

```text
SLI → Measurement

SLO → Engineering Target

SLA → Business Commitment
```

---

# 4️⃣ MTTR — Mean Time To Recovery

## Simple Definition

**MTTR = How long it takes us to recover from a failure.**

Example:

```text
Application failed:
10:00 AM

Application recovered:
10:08 AM
```

Therefore:

```text
MTTR = 8 minutes
```

For multiple incidents:

```text
MTTR =
Total Recovery Time
-------------------
Number of Incidents
```

Example:

```text
Incident 1 = 5 minutes
Incident 2 = 10 minutes
Incident 3 = 15 minutes

MTTR = 30 / 3

MTTR = 10 minutes
```

### Remember

```text
MTTR = How quickly can we FIX it?
```

---

# 5️⃣ MTTF — Mean Time To Failure

## Simple Definition

**MTTF = How long the system works before it fails.**

Example:

```text
Server started
Monday 9 AM

Failure
Wednesday 9 AM
```

The application worked for:

```text
48 hours
```

Therefore:

```text
MTTF = 48 hours
```

For multiple failures:

```text
Failure 1 → 20 hours
Failure 2 → 30 hours
Failure 3 → 40 hours

MTTF = 30 hours
```

### Remember

```text
MTTF = How long before it BREAKS?

MTTR = How long to FIX it?
```

---

# 6️⃣ RTO — Recovery Time Objective

## Simple Definition

**RTO = Maximum time the business allows us to take to restore the service.**

Example:

```text
RTO = 15 minutes
```

If the application goes down, we need to recover it within 15 minutes.

Suppose:

```text
Actual Recovery = 8 minutes
RTO = 15 minutes
```

Recovery was within the required target.

### Remember

```text
MTTR = What actually happened

RTO = What the business requires
```

---

# 7️⃣ RPO — Recovery Point Objective

## Simple Definition

**RPO = How much data loss the business can tolerate.**

Example:

```text
RPO = 5 minutes
```

This means the business can tolerate approximately 5 minutes of data loss during a disaster.

### Easy way to remember

```text
RTO → How fast do we recover?

RPO → How much data can we lose?
```

---

# 📌 Quick SRE Cheat Sheet

| Term | Simple Meaning               |
| ---- | ---------------------------- |
| SLI  | What we measure              |
| SLO  | What we target               |
| SLA  | What we promise              |
| MTTR | How quickly we recover       |
| MTTF | How long before failure      |
| RTO  | Maximum recovery time        |
| RPO  | Maximum acceptable data loss |

---

# 🔥 Now We Break Production

This is where the real learning starts.

Don't just read the answers.

Try to solve each incident yourself.

For every incident, use this structure:

```text
1. Problem

2. Root Cause

3. Issue

4. Fix
```

---

# 🚨 Incident 1 — Nginx Is Down

## Problem

Customers cannot open the website.

Test:

```bash
curl -I http://localhost
```

It fails.

Check:

```bash
sudo systemctl status nginx
```

You discover:

```text
Nginx is inactive
```

---

## Root Cause

Nginx is not running.

---

## Issue

Because Nginx is down, users cannot reach the application.

This directly affects availability.

---

## Fix

Start Nginx:

```bash
sudo systemctl start nginx
```

Verify:

```bash
sudo systemctl status nginx
```

Then:

```bash
curl -I http://localhost
```

Expected:

```text
HTTP/1.1 200 OK
```

---

# 🚨 Incident 2 — 404 Not Found

Customer reports:

```text
/menu is not working
```

Test:

```bash
curl -i http://localhost/menu
```

You receive:

```text
404 Not Found
```

---

## Problem

The `/menu` page cannot be found.

## Root Cause

The requested resource does not exist.

## Issue

The application is running, but the requested page/route is missing.

## Fix

Check:

```bash
ls -la /var/www/html
```

Check the application route or file.

Then test again:

```bash
curl -i http://localhost/menu
```

### Important

A `404` does **not** automatically mean the server is down.

---

# 🚨 Incident 3 — 403 Forbidden

Customer receives:

```text
403 Forbidden
```

---

## Problem

The customer can reach the server but cannot access the requested resource.

## Root Cause

Access is being denied.

Possible causes:

```text
File permissions
Directory permissions
Nginx configuration
Access rules
```

## Issue

The server understands the request but refuses access.

## Fix

Check permissions:

```bash
ls -ld /var/www/html
```

Check Nginx:

```bash
sudo nginx -t
```

Check logs:

```bash
sudo tail -50 /var/log/nginx/error.log
```

Fix the permission/configuration problem and test again.

---

# 🚨 Incident 4 — 502 Bad Gateway

This is one of the most important real-world incidents.

Architecture:

```text
User
  |
  v
Nginx
  |
  v
Application :8080
```

The application is down.

Customer receives:

```text
502 Bad Gateway
```

---

## Problem

Nginx cannot successfully communicate with the application.

## Root Cause

The upstream application is down, unreachable, or listening on the wrong port.

## Issue

Nginx itself may be healthy.

The problem is between:

```text
Nginx → Application
```

## Fix

Check listening ports:

```bash
sudo ss -lntp
```

Check Nginx logs:

```bash
sudo tail -50 /var/log/nginx/error.log
```

Check the application:

```bash
sudo systemctl status <application>
```

Restart/fix the application and test again.

### Remember

```text
502 = Gateway is alive,
      but upstream has a problem.
```

---

# 🚨 Incident 5 — 503 Service Unavailable

Customer receives:

```text
503 Service Unavailable
```

---

## Problem

The service is currently unavailable.

## Root Cause

Possible causes include:

```text
Application unavailable
Service overloaded
Upstream unavailable
Maintenance
Resource exhaustion
```

## Issue

The application cannot currently handle the request.

## Fix

Start investigating:

```bash
sudo systemctl status nginx

top

free -m

df -h

sudo ss -lntp
```

Then check the application and Nginx logs.

Fix the actual cause instead of blindly restarting everything.

---

# 🚨 Incident 6 — 504 Gateway Timeout

Customer reports that the website is taking too long.

Eventually:

```text
504 Gateway Timeout
```

---

## Problem

Nginx waited too long for the upstream application.

## Root Cause

The upstream application or one of its dependencies is too slow.

## Issue

The request did not complete within the expected time.

## Fix

Check:

```bash
top

free -m

sudo ss -lntp

sudo tail -50 /var/log/nginx/error.log
```

Investigate:

```text
Application latency
CPU
Memory
Network
Database
External services
```

### Remember

```text
502 → Upstream problem

504 → Upstream timeout
```

---

# 🚨 Incident 7 — 500 Internal Server Error

Customer receives:

```text
500 Internal Server Error
```

---

## Problem

The request reached the server, but the application failed while processing it.

## Root Cause

An unexpected application/server-side error occurred.

## Issue

The application could not successfully complete the request.

## Fix

Check application logs first.

Also check:

```bash
sudo tail -50 /var/log/nginx/error.log
```

Look for:

```text
Exceptions
Configuration errors
Dependency failures
Application bugs
Recent deployments
```

Fix the application problem and test again.

---

# 🚨 Incident 8 — High CPU

Customers say:

> "The website is working, but everything is very slow."

You test:

```bash
curl -s -o /dev/null \
-w "HTTP=%{http_code} TIME=%{time_total}\n" \
http://localhost
```

The response is still:

```text
HTTP=200
```

But latency is high.

---

## Problem

The application is available but slow.

## Root Cause

A process is consuming excessive CPU.

Check:

```bash
top
```

or:

```bash
ps aux --sort=-%cpu | head
```

## Issue

Availability may still be good, but latency and user experience are degraded.

## Fix

Find the process causing the CPU spike.

Investigate why it is consuming CPU.

Then fix or restart the affected application/process if appropriate.

### Important SRE Lesson

```text
200 OK does NOT always mean
the application is healthy.
```

You also need to measure latency.

---

# 🚨 Incident 9 — Disk Full

Run:

```bash
df -h
```

You discover:

```text
/dev/root    100%
```

---

## Problem

The EC2 disk is full.

## Root Cause

Something has consumed most or all available disk space.

Common causes:

```text
Large logs
Temporary files
Application data
Old artifacts
Core dumps
```

## Issue

Applications may fail to write:

```text
Logs
Temporary files
Application data
PID files
```

This can eventually cause an outage.

## Fix

Find what is using the space:

```bash
sudo du -sh /var/log/*
```

Also:

```bash
sudo du -sh /var/* 2>/dev/null | sort -h | tail
```

Clean unnecessary data safely.

Then implement:

```text
Log rotation
Retention policies
Disk monitoring
Alerts
Capacity planning
```

---

# 🚨 Incident 10 — Nginx Configuration Broken

Someone changes the Nginx configuration.

Now Nginx will not start.

---

## Problem

Nginx fails after a configuration change.

## Root Cause

The configuration contains a syntax or configuration error.

## Issue

Nginx cannot load the configuration.

## Fix

Never restart blindly.

First run:

```bash
sudo nginx -t
```

If there is an error, fix the configuration.

Then:

```bash
sudo systemctl restart nginx
```

Verify:

```bash
sudo systemctl status nginx
```

### Golden Rule

```text
Change
 ↓
Test
 ↓
Apply
 ↓
Verify
```

---

# 📈 Measuring Availability

Generate some traffic:

```bash
for i in {1..100}
do
    curl -s http://localhost > /dev/null
done
```

Check the logs:

```bash
sudo tail /var/log/nginx/access.log
```

Count successful requests:

```bash
sudo awk '$9 == 200 {count++} END {print count}' \
/var/log/nginx/access.log
```

Count 404 responses:

```bash
sudo awk '$9 == 404 {count++} END {print count}' \
/var/log/nginx/access.log
```

---

# ⏱️ Measuring Response Time

Run:

```bash
curl -s -o /dev/null \
-w "HTTP=%{http_code} TIME=%{time_total}\n" \
http://localhost
```

Example:

```text
HTTP=200 TIME=0.004
```

Here:

```text
HTTP  = 200
TIME  = 4 milliseconds
```

Now you have two useful SLIs:

```text
Availability
Latency
```

---

# 📝 Incident Report Template

Whenever something goes wrong, don't just say:

> "Nginx was down."

Write an incident report.

```text
# Incident Report

## 1. Problem

What did the customer experience?

## 2. Root Cause

What actually caused the problem?

## 3. Issue

Which component was affected?

## 4. Fix

What did you do to restore the service?

## 5. Impact

How many users/requests were affected?

## 6. SLI

What did we measure?

## 7. SLO

Was our target met?

## 8. SLA

Was the customer commitment at risk?

## 9. MTTR

How long did recovery take?

## 10. MTTF

How long had the system been working before the failure?

## 11. RTO

Did we recover within the required time?

## 12. RPO

Was any data lost?

## 13. Prevention

What will we change so this doesn't happen again?
```

---

# 🧰 Commands You Should Know

## Nginx

```bash
sudo systemctl status nginx

sudo systemctl start nginx

sudo systemctl stop nginx

sudo systemctl restart nginx

sudo nginx -t
```

## HTTP

```bash
curl -I http://localhost

curl -v http://localhost
```

## Ports

```bash
sudo ss -lntp
```

## Processes

```bash
ps aux

ps aux --sort=-%cpu | head
```

## CPU

```bash
top

uptime
```

## Memory

```bash
free -m
```

## Disk

```bash
df -h
```

## Nginx Access Logs

```bash
sudo tail -f /var/log/nginx/access.log
```

## Nginx Error Logs

```bash
sudo tail -f /var/log/nginx/error.log
```

---

# 📚 HTTP Status Codes

| Code | Meaning               | Think About         |
| ---- | --------------------- | ------------------- |
| 200  | OK                    | Request succeeded   |
| 201  | Created               | Resource created    |
| 301  | Moved Permanently     | Permanent redirect  |
| 302  | Found                 | Temporary redirect  |
| 304  | Not Modified          | Cache               |
| 400  | Bad Request           | Invalid request     |
| 401  | Unauthorized          | Authentication      |
| 403  | Forbidden             | Permission/access   |
| 404  | Not Found             | Missing resource    |
| 408  | Request Timeout       | Request timeout     |
| 429  | Too Many Requests     | Rate limiting       |
| 500  | Internal Server Error | Application error   |
| 502  | Bad Gateway           | Upstream problem    |
| 503  | Service Unavailable   | Service unavailable |
| 504  | Gateway Timeout       | Upstream timeout    |

---

# 🧠 The SRE Troubleshooting Flow

When an incident happens, don't randomly run commands.

Follow a process.

```text
              INCIDENT
                  |
                  v
           Is the service UP?
              /       \
            YES        NO
             |          |
             v          v
       Check latency   Check Nginx
             |          |
             v          v
       Check status    Check logs
         codes            |
             |             v
             v        Find root cause
       2xx / 4xx / 5xx
```

Then ask:

```text
1. What happened?

2. What changed?

3. What is the customer impact?

4. Which component failed?

5. What do the logs say?

6. Can I reproduce the problem?

7. What is the root cause?

8. What is the safest fix?

9. Did the fix actually work?

10. How do we prevent it next time?
```

---

# 🔥 Final Challenge

Now it's your turn.

Imagine your customer sends this message:

> **"The FoodExpress website is sometimes working and sometimes failing."**

You are the SRE on call.

You are not given the root cause.

You need to investigate.

Start with:

```bash
curl -I http://localhost

curl -v http://localhost

sudo systemctl status nginx

sudo nginx -t

sudo ss -lntp

top

free -m

df -h

sudo tail -50 /var/log/nginx/access.log

sudo tail -50 /var/log/nginx/error.log
```

Do not restart everything immediately.

First understand the problem.

---

# 🎓 Your Assignment

Submit an incident report using:

```text
Problem:
Root Cause:
Issue:
Fix:

Impact:

SLI:

SLO:

SLA:

MTTR:

MTTF:

RTO:

RPO:

HTTP Status Code:

Prevention:
```

Your answer should be based on **evidence from commands and logs**, not guesses.

---

# 💡 Final Things to Remember

```text
SLI
↓
What we measure

SLO
↓
What we target

SLA
↓
What we promise

MTTF
↓
How long before failure

MTTR
↓
How long to recover

RTO
↓
How fast we must recover

RPO
↓
How much data we can lose
```

And when troubleshooting:

```text
Don't guess.
Don't restart blindly.
Don't blame the application immediately.

Measure.
Investigate.
Find evidence.
Fix.
Verify.
Prevent.
```

That's the SRE mindset.

---

## 🚀 Next Level

Once you are comfortable with this EC2 + Nginx lab, the next step is to add:

```text
EC2
  ↓
Nginx
  ↓
Application
  ↓
Prometheus
  ↓
Grafana
  ↓
Alertmanager
  ↓
Incident
  ↓
Alert
  ↓
Troubleshooting
  ↓
Root Cause Analysis
  ↓
Postmortem
```

That is where this basic SRE lab starts becoming a **real production observability and incident-management lab**.

# Project 03 — EC2 System Monitor

A live system monitoring dashboard running inside an AWS EC2 instance, accessible via browser over HTTP.

## What it does

A Python Flask server runs inside the EC2, exposes a `/metrics` endpoint with real-time CPU, memory and disk usage, and serves a frontend dashboard that polls those metrics every 3 seconds.

## Stack

- **AWS EC2** — t3.micro instance inside a custom VPC
- **Python + Flask** — backend server exposing system metrics
- **psutil** — library that reads CPU, memory and disk from the OS
- **HTML/CSS/JS** — frontend dashboard consuming the `/metrics` endpoint
- **Security Group** — SSH restricted to known IP, HTTP open on port 80

## Architecture

```
Browser → EC2 Public IP (port 80) → Flask → psutil → OS metrics
```

## Key Concepts

- Port 80 is open to `0.0.0.0/0` because HTTP serves read-only data — no risk of machine control
- Port 22 (SSH) is restricted to a single IP — full machine access requires strict control
- `host='0.0.0.0'` makes Flask listen on all interfaces, not just localhost
- `sudo` is required to bind to port 80 on Linux (ports below 1024 are privileged)

## Roadmap

| Project | Focus | Status |
|---------|-------|--------|
| 01 | S3 Static Hosting | ✅ Done |
| 02 | VPC + EC2 + SSH | ✅ Done |
| 03 | EC2 System Monitor | ✅ Done |
| 04 | Cloud Cost Calculator | ⬜ Next |

---
*Cloud Engineering Roadmap · Phase 1 · eu-west-1*

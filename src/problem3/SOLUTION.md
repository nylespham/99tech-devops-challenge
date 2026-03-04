Provide your solution here:
This is a classic **real-world production debugging** scenario.

You have:

* Ubuntu 24.04 VM
* 64GB disk
* 99% disk usage
* Only running **NGINX** as a load balancer

That means disk usage is **abnormal**, because NGINX itself is lightweight.

Let’s approach this like a senior DevOps engineer.

---

# 🧭 Step 1: Immediate Risk Assessment

Before debugging deeply:

```bash
df -h
```

Check:

* Which mount is full?

  * `/`
  * `/var`
  * `/var/log`
  * `/tmp`

Then:

```bash
df -i
```

Check if inodes are exhausted (common log problem).

### Impact of 99% disk:

* NGINX may fail to write access logs
* Systemd may fail
* SSH login may fail
* VM may crash if `/` is full
* Cert renewals may fail

If critical:

```bash
sudo truncate -s 0 /var/log/nginx/*.log
```

Temporary emergency relief.

---

# 🧭 Step 2: Identify What Is Filling Disk

```bash
sudo du -h --max-depth=1 / | sort -hr
```

Then drill down:

```bash
sudo du -h --max-depth=1 /var | sort -hr
```

99% of the time on a load balancer VM, it's:

* `/var/log`
* `/var/cache`
* core dumps
* forgotten backup files
* systemd journal

---

# 🎯 Expected Root Causes (Ranked by Likelihood)

---

# 🔴 Root Cause 1: NGINX Logs Growing Unbounded

Most common.

Check:

```bash
ls -lh /var/log/nginx/
```

Look for:

* access.log
* error.log
* rotated logs

If logs are huge (10–50GB), problem is:

### Possible reasons:

* No logrotate
* Logrotate misconfigured
* Very high traffic
* Debug logging enabled

---

### Impact

* Disk fills
* NGINX crashes
* Dropped requests
* System instability

---

### Recovery

Immediate:

```bash
sudo truncate -s 0 /var/log/nginx/access.log
```

Long term:

Check logrotate:

```bash
cat /etc/logrotate.d/nginx
```

Fix config:

```bash
/var/log/nginx/*.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
    create 0640 www-data adm
}
```

Or switch to:

* Forward logs to ELK
* Disable access logs if not needed

---

# 🔴 Root Cause 2: Systemd Journal Logs

Check:

```bash
journalctl --disk-usage
```

If large:

```bash
sudo journalctl --vacuum-size=500M
```

---

### Why This Happens

Ubuntu default journald sometimes:

* Has no size cap
* Accumulates logs forever

---

### Fix Permanently

Edit:

```bash
/etc/systemd/journald.conf
```

Add:

```bash
SystemMaxUse=1G
```

Restart:

```bash
sudo systemctl restart systemd-journald
```

---

# 🔴 Root Cause 3: Log Shipping Agent Looping

If you have:

* Fluentd
* Filebeat
* Custom logging agent

Check:

```bash
ps aux | grep -i filebeat
```

Sometimes:

* Log agent logs its own errors
* Infinite retry loop
* Produces huge logs

---

# 🔴 Root Cause 4: Core Dumps

Check:

```bash
ls -lh /var/lib/systemd/coredump/
```

If NGINX crashed repeatedly:

* Core dumps may be massive

Disable core dumps:

```bash
ulimit -c 0
```

Or configure systemd to limit.

---

# 🔴 Root Cause 5: Misconfigured Caching

If NGINX caching is enabled:

```bash
grep proxy_cache /etc/nginx/nginx.conf -R
```

Check cache directory:

```bash
du -sh /var/cache/nginx/
```

Possible scenario:

* Cache not expiring
* Unlimited cache size

Fix:

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=mycache:10m max_size=5g inactive=60m use_temp_path=off;
```

---

# 🔴 Root Cause 6: Malware / Crypto Miner

Rare but serious.

Check:

```bash
sudo find / -type f -size +500M
```

If you see strange files:

* Investigate
* Check running processes
* Consider VM rebuild

---

# 🔴 Root Cause 7: /tmp Filled by Large Uploads

Check:

```bash
du -sh /tmp/*
```

If:

* Large temp files
* Not cleaned

May indicate:

* Broken upstream service
* NGINX buffering large requests

Fix:

* Set client_max_body_size
* Configure temp path cleanup

---

# 📊 Structured Troubleshooting Flow

```text
1. df -h
2. df -i
3. du -h /var
4. Check nginx logs
5. Check journalctl
6. Check cache dir
7. Check core dumps
8. Check rogue files
```

---

# 🧠 Production-Level Thinking (What Interviewers Love)

Mention:

* Add disk alerts at 70%, 85%, 95%
* Centralized logging (ELK / Loki)
* Immutable infrastructure (rebuild instead of patch)
* Auto-scaling group with fresh instances
* Separate log disk from root disk

---

# 🏗 Preventive Architecture Improvement

Instead of logging locally:

* Send NGINX logs to:

  * CloudWatch
  * ELK
  * Loki

Then:

```nginx
access_log off;
```

Or use log buffering.

---

# 🚨 Worst Case Scenario

If `/` is 100% full:

* SSH may stop working
* sudo may fail
* System may panic

Emergency trick:

```bash
echo > /var/log/syslog
```

Free small space to recover.

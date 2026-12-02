# Server Performance — hrm.xonixs.com

## Problem Summary

The site was slow under multiple concurrent users due to **MySQL burning 300% CPU**
caused by 18,378 stuck jobs in the `jobs` table that the queue worker wasn't processing.

---

## Root Cause

| Item | Finding |
|---|---|
| Server | Old server, Plesk-managed, CentOS |
| PHP | OPcache already ON — not the issue |
| RAM | 31GB total, 27GB free — not the issue |
| MySQL CPU | 300% — **root cause** |
| Jobs table | 18,378 unprocessed rows, 35MB |
| Queue worker | Was not running — jobs piling up for days |
| PDO Error 1615 | `Prepared statement needs to be re-prepared` — caused by bloated jobs table |

---

## Fix Applied

1. Truncated the jobs table:
```sql
TRUNCATE TABLE admin_hrms.jobs;
```

2. Added `QUEUE_RETRY_AFTER=90` to `.env`

3. Confirmed queue worker cron is active in Plesk Scheduled Tasks:
   - Command: `php /var/www/vhosts/hrm.xonixs.com/httpdocs/artisan queue:work --stop-when-empty --tries=3 --timeout=60`
   - Schedule: Every 1 minute

4. Ran Laravel config cache:
```bash
cd /var/www/vhosts/hrm.xonixs.com/httpdocs
php artisan config:cache
```

**Result: MySQL CPU dropped from 300% → 6.7%**

---

## Weekly Health Check

Run this in phpMyAdmin once a week:

```sql
SELECT count(*) FROM admin_hrms.jobs;
```

- **Under 50** — healthy, queue worker is running fine
- **Over 1000** — queue worker has stopped, restart it from Plesk Scheduled Tasks
- **Over 5000** — truncate the table immediately (see fix above)

---

## Diagnostic Commands

### System Resources

```bash
# Memory and swap usage
free -h

# CPU load average (compare to nproc output)
uptime

# Number of CPU cores
nproc

# Live CPU usage — watch for mysqld > 100%
top -b -n 1 | head -30

# MySQL CPU specifically
top -b -n 1 | grep mysqld
```

### PHP-FPM

```bash
# Find all FPM pool configs
find /etc/php-fpm.d/ -name "*.conf" -exec grep -l "hrm\|httpdocs" {} \;

# Check pool settings
cat /etc/php-fpm.d/www.conf | grep -E "pm\.|max_children|start_servers|min_spare|max_spare|max_requests"

# Find hrm's pool specifically
grep -r "hrm" /etc/php-fpm.d/ 2>/dev/null
```

### MySQL via phpMyAdmin (SQL tab)

```sql
-- Currently running queries (check for stuck/long-running)
SHOW PROCESSLIST;

-- Overall load counters
SHOW STATUS LIKE 'Slow_queries';
SHOW STATUS LIKE 'Threads_connected';
SHOW STATUS LIKE 'Threads_running';
SHOW STATUS LIKE 'Questions';

-- Largest tables in the HRM database
SELECT table_name, table_rows,
  ROUND(data_length/1024/1024, 2) AS data_mb,
  ROUND(index_length/1024/1024, 2) AS index_mb
FROM information_schema.tables
WHERE table_schema = 'admin_hrms'
ORDER BY data_length DESC
LIMIT 15;

-- Jobs table health
SELECT queue, attempts, count(*)
FROM admin_hrms.jobs
GROUP BY queue, attempts
ORDER BY count(*) DESC;

-- Jobs by type
SELECT SUBSTRING(payload,
  LOCATE('"displayName":"', payload) + 15,
  LOCATE('"', payload, LOCATE('"displayName":"', payload) + 15) - LOCATE('"displayName":"', payload) - 15
) as job_type, count(*)
FROM admin_hrms.jobs
GROUP BY job_type
ORDER BY count(*) DESC;

-- Jobs date range check
SELECT queue, count(*),
  FROM_UNIXTIME(MIN(created_at)) AS oldest,
  FROM_UNIXTIME(MAX(created_at)) AS newest,
  FROM_UNIXTIME(MIN(available_at)) AS available_from,
  FROM_UNIXTIME(MAX(available_at)) AS available_to
FROM admin_hrms.jobs
GROUP BY queue;

-- Check MySQL version
SELECT VERSION();

-- Check indexes on jobs table
SHOW INDEX FROM admin_hrms.jobs;
```

### Laravel Logs

```bash
# Last 100 lines of Laravel log
tail -100 /var/www/vhosts/hrm.xonixs.com/httpdocs/storage/logs/laravel.log

# Filter for errors only
tail -200 /var/www/vhosts/hrm.xonixs.com/httpdocs/storage/logs/laravel.log | grep -i "error\|exception\|slow"

# Check queue worker process is running
ps aux | grep "queue:work"
```

### Laravel Artisan

```bash
cd /var/www/vhosts/hrm.xonixs.com

# Clear and rebuild caches
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Clear jobs table via artisan
php artisan queue:clear

# Clear failed jobs
php artisan queue:flush

# Check queue status
php artisan queue:monitor default
```

---

## Indexes Applied

```sql
-- Already exists (applied previously)
ALTER TABLE admin_hrms.jobs ADD INDEX idx_queue_available (queue, available_at);
```

---

## .env Settings Confirmed

```env
QUEUE_CONNECTION=database
QUEUE_RETRY_AFTER=90
BROADCAST_DRIVER=log
```

> **Why `BROADCAST_DRIVER=log`:** A self-hosted Pusher-compatible socket server was
> configured on port 8080 but is not running. Every attendance clock-in/out fired
> `App\Events\AttendanceUpdated` which failed with "Connection refused", flooding the
> jobs table with 17,000+ failing jobs. Setting driver to `log` discards broadcast
> events safely. Realtime attendance widget no longer pushes live updates but this is
> acceptable — a page refresh shows current status. To restore realtime, a persistent
> websocket server (soketi or laravel-websockets) needs root/Supervisor access to run
> permanently on port 8080.

---

## OPcache Status

OPcache is ON. Verify anytime by checking phpinfo:

```php
<?php phpinfo(); // search for opcache.enable — should show On
```

Or via CLI:
```bash
php -r "echo opcache_get_status() ? 'OPcache ON' : 'OPcache OFF';"
```

---

## If Site Slows Down Again — Checklist

1. Check jobs table count:
   ```sql
   SELECT count(*) FROM admin_hrms.jobs;
   ```
2. Check MySQL CPU: `top -b -n 1 | grep mysqld`
3. Check queue worker is running: `ps aux | grep "queue:work"`
4. If jobs > 5000: `TRUNCATE TABLE admin_hrms.jobs;`
5. If queue worker stopped: restart cron from Plesk Scheduled Tasks
6. Run `php artisan config:cache` after any `.env` change
7. Check Laravel log for new errors
# Daily Coding Log

Automated daily activity tracker running on GitHub Actions at 12:00 AM IST.

## How It Works
- Scheduled via `.github/workflows/daily-commit.yml` (`cron: '30 18 * * *'` UTC = `12:00 AM IST`).
- Appends 1–3 timestamped entries per day to `activity-log.md`.
- Supports manual runs via **Actions → Daily Activity Log → Run workflow**.

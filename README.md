# TamperGuard: Digital Forensic Log Analysis Tool

TamperGuard is a standalone log-tampering forensic workspace. It watches Suricata's `eve.json`, links every log line into a **SHA-256 hash chain**, stores the baseline in **Supabase**, and re-verifies the file to detect **modified, inserted, deleted or truncated** logs. It also provides controlled manual scenarios, a bounded live packet monitor, account-isolated evidence, chain-of-custody records, and a printable court-style PDF report.

## How It Works
Each log line is linked into a SHA-256 hash chain, and baselines are stored in Supabase. Re-verification detects modified, inserted, deleted or truncated lines.

## Features
- Log tamper detection and demo tamper scripts
- Live packet monitor
- Email security checks (SMTP metadata only)
- Link and redirect monitor
- PDF forensic report
- ESP32 demo trigger with token and rate limit

## Tech Stack
Node.js, JavaScript, Supabase, Suricata, ESP32 (Python receiver script)

## Setup
1. Create a Supabase project and run `supabase_schema.sql`.
2. Create a `.env` file with your Supabase keys, `EVE_PATH` and ESP32 token. Never commit it.
3. In Suricata, enable EVE output (alert, HTTP, DNS, TLS, SMTP) at the same path as `EVE_PATH`.
4. Run:
```bash
npm install
npm start
```
5. Open http://localhost:3000

## Limitations
- Supabase row-level security policies are open for demo use. Tighten them before real use.
- A prototype: reports have not been validated for legal use.

## Author
Sunidhi S P

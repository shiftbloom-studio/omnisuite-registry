# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

Use GitHub's private vulnerability reporting (Security tab → "Report a vulnerability") or email **safety@shiftbloom.studio** with "omnisuite-registry security" in the subject. Include steps to reproduce and the impact you see.

We aim to acknowledge reports within 3 working days and to ship a fix or mitigation within 14 days for confirmed issues. We'll credit you in the release notes unless you'd rather stay anonymous.

## Supported versions

Only the latest `main` is supported. Self-hosters should redeploy after security fixes.

## Scope

In scope: getting a receipt on the list without a mandate that covers it, changing or removing a listing that is already there, a check page or receipt page that says "listed" for a file whose fingerprint is not on the list, stored XSS on the registry's origin (for example through the details an install reports or through operator settings), and anything that makes a mandate's id or a proof readable from outside.

Out of scope:

- Rate limiting and DDoS. These belong in your Cloudflare zone configuration.
- What an install reports about its own files. The registry checks the mandate, not those details, and the README says so.
- Listing a receipt id before the install that made the file does. The first listing of an id keeps it; the README describes this limit and how OmniSuite reports it.
- Problems in stem or in OmniSuite itself. Please report those in their own repositories.

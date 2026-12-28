# Secondary-Domain Cold Email DNS Pre-Flight Checklist

Use this checklist before Day 1 warmup on a **5-domain / 15-inbox** recruiting outbound pod (supporting up to ~3,000 verified email contacts/month at ~10 new contacts/inbox/weekday, Mon–Fri).

## 1. Domain Isolation Rules
- [ ] Primary recruiting agency domain is **never** used for cold outbound.
- [ ] Purchase `5` dedicated secondary domains with `3` fresh inboxes per domain (`15` total inboxes).
- [ ] Enable real sender names and plain-text signatures (no open-tracking pixels or URL shorteners in Email 1).

## 2. Per-Domain DNS Records
- [ ] **MX (`@`)**: Confirm mail-provider MX record resolves publicly (e.g., `1 smtp.google.com` or Microsoft Exchange protection MX).
- [ ] **SPF (`@`, TXT)**: Publish **exactly one** SPF TXT record per domain (e.g., `v=spf1 include:_spf.google.com ~all`). Multiple SPF records break authentication.
- [ ] **DKIM (`google._domainkey` TXT or `selector1`/`selector2` CNAME)**: Verify 2048-bit RSA DKIM signing is enabled in admin console and resolves cleanly.
- [ ] **DMARC (`_dmarc`, TXT)**: Publish `v=DMARC1; p=quarantine; rua=mailto:dmarc@<secondary-domain>; pct=100; adkim=r; aspf=r` (move to `p=reject` once aligned).
- [ ] **Header Check**: Send a test email to an external inbox and confirm `SPF=PASS`, `DKIM=PASS`, and `DMARC=PASS` before Day 1 warmup.

## 3. 14-Day Warmup & Launch Pacing
- [ ] **Days 1–5**: Baseline warmup threads only (`0` prospect emails). Verify DNS propagation and zero bounce flags.
- [ ] **Days 6–10**: Gradual warmup cadence (`0` prospect emails). Monitor spam-folder placement.
- [ ] **Days 11–14**: Verify prospect email list, load existing client/candidate suppression lists, finalize copy & reply guardrails (`0` prospect emails).
- [ ] **Day 15+ (Mon–Fri)**: Launch live plain-text outreach at `~10` new contacts/inbox/day (+ follow-ups and reply handling).

> Interactive generator (zero login): https://bytailwind.com/tools/dns-preflight-builder

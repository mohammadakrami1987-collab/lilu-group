# LILU GROUP email rollout — 16 December 2026

This is a release checklist, not permission to send customer mail or deploy to production.

| Brand | Official contact | Outbound service | Current state |
| --- | --- | --- | --- |
| Aevora Engineering | contact@aevoraengineering.com | Resend | Domain shown verified by owner; API key present in Vercel; preview provider selector exists; end-to-end outbound test still required |
| MedelixTech | contact@medelixtech.com | Resend | Three outbound DNS records registered; service verification and key pending; enquiry API has no email dispatch |
| GrantAlto | contact@grantalto.com | Resend | Three outbound DNS records registered; existing opt-in deadline reminder code; key, verification and feature approval pending |
| UniPathWorld | contact@unipathworld.com | SMTP2GO | Three outbound CNAME records registered; verification, key and integration pending |
| Nom Nom | contact@nomnom.kitchen | SMTP2GO | Three outbound CNAME records registered; offline test receipt planner only; do not enable dispatch from simulated orders |
| Kakapo Energy | contact@kakapo.energy | SMTP2GO | Three outbound CNAME records registered; verification, key and integration pending; retain free-only policy |
| FinShift | contact@finshift.money | SMTP2GO | Three outbound CNAME records registered; verification, key and integration pending |

All six non-Aevora domains use Forward Email MX and explicit contact forwarding to the company Gmail. Aevora uses ImprovMX. Preserve these root MX records and existing Clerk DNS records. Do not enable Resend receiving or change nameservers. Provider verification is separate from Vercel DNS registration. Aevora and MedelixTech passed an actual Outlook-to-central-Gmail forwarding test; four other test messages were submitted to Outlook but delivery not yet verified at the time of this note. FinShift test was rejected due to the Outlook daily recipient limit: do not retry or circumvent that limit. No paid upgrade or additional provider account is approved.

## Secret and release gates

- Obtain owner-confirmed verification for all domains in the respective service dashboards. No API keys, passwords, SMTP credentials, or login links in chat, GitHub, screenshots or public VITE_/NEXT_PUBLIC_ variables.
- Prefer separate sending-only project credentials wherever the provider permits, with domain restriction where available. Configure directly in Vercel encrypted/sensitive server-only environment variables, initially scoped to an isolated preview. Existing Aevora credentials must not be copied to another project without checking scope. Do not rotate or delete an existing credential without approval.
- Preserve existing feature gates and idempotency/suppression semantics. Resend acceptance is not delivery. For SMTP2GO, use the documented HTTPS API and inspect both HTTP status and provider response, including failures; no automatic failover or retry on ambiguous responses. Keep existing offline/manual mode until controlled test passes.
- Fixed From per brand, no caller-controlled From. Validate Reply-To, bound input and body size, escape HTML, use explicit consent where applicable, server-side authorization, rate limits and durable deduplication. No patient or financial records in email. Do not enable tracking pixels or link rewriting unless explicitly approved.
- Controlled preview test only: operator-approved internal recipients, synthetic content, no real transactions, no customer notifications, no bulk sends. Verify inbox delivery, headers SPF/DKIM/DMARC alignment, Reply-To, bounced/failed behavior and provider acceptance logs. Stop on rate limits or unexpected failure.
- Manual replies from Gmail are a separate workstream: verify current official Gmail third-party sender support, configure an approved SMTP-capable client or mailbox route if needed, and test actual From and Reply-To. Do not imply forwarding alone provides outbound sending. Keep the existing Gmail inbox intact.
- Confirm all seven projects' release-specific configuration, tests, and customer data safeguards before any production activation. No deployment, billing change, or live payment configuration is authorized here.

## Existing implementation boundaries

Aevora has a Resend adapter and existing branded enquiry delivery tests; do not bypass its archive, consent or provider approval gates. GrantAlto's deadline reminder policy requires its own owner-approved activation, verified sender, webhook signing secret, opt-in and suppression checks; a shared sending key alone is not approval. MedelixTech's current enquiry flow promises manual review, not automatic confirmation; retain that contract until a separately tested change. Nom Nom simulated receipts are intentionally offline-only. Other brands need a code-level review of their actual contact submission path before introducing dispatch.

No production files, database rows, provider settings, or email activation flags are changed by this document.

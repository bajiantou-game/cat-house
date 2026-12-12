---
name: supabase-survey-backend
description: Use when implementing survey response storage, anonymous submissions, PostgreSQL schema, row-level security, aggregate statistics, and CSV export with Supabase.
---

# Supabase Survey Backend

Project-adapted guide based on the official Supabase Agent Skills and Postgres best-practices repository. This is not a replacement for the upstream Supabase skill.

## When to use
Use only if the project chooses Supabase as its backend. A backend is not mandatory for a static prototype; real anonymous response collection does require an actual secure storage service.

## Data model principles
- Separate survey version/question definitions from respondent answers.
- Store a submission with a generated opaque response ID and timestamp.
- Store question answers in a normalized or well-documented JSON structure.
- Do not store names, phone numbers, email addresses, student IDs, or IP addresses unless the approved research protocol explicitly requires them.
- Keep raw responses separate from public aggregate charts.
- Define retention and deletion rules before collecting real data.

## Security requirements
- Enable Row Level Security (RLS) on every exposed table.
- Allow anonymous clients only the minimum insert action needed.
- Do not expose service-role keys in browser code, HTML, client bundles, or public repositories.
- Restrict reading raw responses to an authorized administrative path.
- Public statistics should be aggregated and should not reveal an individual respondent.
- Validate allowed question IDs, answer types, and payload size on the server.
- Add rate limiting or abuse controls where appropriate.
- Test policies using an anonymous role, not only an admin session.

## Reliability
- Use server-confirmed success before showing a submission-success page.
- Make submission idempotent or protect against accidental duplicate submission.
- Preserve the user's answers if the network fails.
- Export data with stable question IDs and a documented codebook.
- Test database migrations and policies in a non-production project first.

## Required handoff
Document schema, RLS policies, environment variables, backup/export process, deletion process, and who can access raw responses.

# EXP-042 — Local handoff (sample)

- Goal: download up to 50,000 rows. Above that, return a job ID.
- Source: session A proposed the cutoff. Verify it before approval.
- Done: exp-042.test.mjs contains the routing rule and two tests.
- Blocker: the check at 50,000 fails. Changing the timeout won't fix a routing decision.
- Still unverified: the fix, a real download and a real background job.
- Next: inspect the file and explain the mismatch before editing. Only change exportMode.
- Check: node --test exp-042.test.mjs
- Accept: 50,000 → download and 50,001 → return_job_id. Keep both tests.
- Stop if the files disagree with this note or another editor is active.

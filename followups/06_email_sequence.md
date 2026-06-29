# vu1nz — Trial Activation Email Sequence

5-email lifecycle drip for the free-trial signup. Goal: install → first scan →
"aha" finding → paid. Plain-text-feels, dev-to-dev tone. Subjects ≤ ~45 chars.

---

### Email 1 — Welcome / activate (sent immediately)
**Subject:** You're in. One step to your first scan.
Thanks for starting your vu1nz trial. One thing left:

**→ Install the GitHub App on the repo you care about most.** [Install]

That's it — no YAML, no secrets. Your next pull request gets 17 CI/CD checks plus
malware detection across 6 package ecosystems, posted inline in ~5 seconds.

Reply to this email if anything's unclear — a human (well, mostly) reads it.

---

### Email 2 — The "why this matters" (Day 1)
**Subject:** Dependabot scans the wrong thing
Quick story devs keep relearning the hard way:

A package you already use ships a new, malicious version. Dependabot stays silent —
it scans *existing* deps for *known* CVEs, and there's no CVE yet. CodeQL is busy
with *your* code. The poison rides in through the pipeline.

vu1nz watches exactly that: workflow config + newly-published packages, on the PR,
before merge. [See what it catches]

---

### Email 3 — Nudge if not installed (Day 3, conditional)
**Subject:** Still 5 seconds from your first finding
Noticed you haven't run a scan yet. It's genuinely one click:

1. Install the app on a repo
2. Open (or reopen) a PR
3. Read the Check Run

Most teams find at least one unpinned action or over-privileged token on the first
pass. [Install and find yours]

---

### Email 4 — Social proof / depth (Day 6)
**Subject:** 17 checks, 6 ecosystems, 0 YAML
Under the hood, every PR gets checked for: script injection, unpinned actions,
exposed secrets, over-privileged `GITHUB_TOKEN`, typosquatted packages, malicious
postinstalls, and known-bad versions across npm, PyPI, Go and more.

MIT-licensed and self-hostable, so it can live entirely inside your perimeter.
[Read the docs]

---

### Email 5 — Trial ending (Day 12)
**Subject:** Your trial ends in 2 days
Your vu1nz trial wraps up soon. If it's caught anything worth catching, keeping it on
is $100/month per GitHub org — less than one incident's first hour.

[Keep vu1nz on] · or reply and tell us what was missing. We read every one.

---

**Setup notes**
- Trigger Email 3 only if no scan has run; skip Email 4 for already-active teams.
- Send from a real person's name, not "noreply". Plain-text or very light HTML.
- One link per email, repeated as the CTA. UTM: `?utm_source=email&utm_campaign=trial&utm_content=e1`.

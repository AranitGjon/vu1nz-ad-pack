# vu1nz — Organic Launch Social Pack

Free, organic launch content to run alongside paid. Founder-voice, no hype.

## X / Twitter — launch thread
1/ Your CI/CD pipeline is a bigger attack surface than your code. We built vu1nz to
fix that: a GitHub App that scans every PR for supply-chain attacks in ~5 seconds. 🧵

2/ The problem: Dependabot scans *existing* deps for *known* CVEs. CodeQL scans *your*
code. Neither watches a package that turned malicious today, or a workflow leaking
your `GITHUB_TOKEN`.

3/ That's the gap modern attacks ride through — compromised actions, poisoned
postinstalls, typosquats, pwn-requests. No CVE yet = your scanners stay silent.

4/ vu1nz runs 17 CI/CD checks + malware detection across 6 ecosystems, inline on the
PR as a GitHub Check Run. One click to install. No YAML. No secrets to manage.

5/ It's MIT-licensed and self-hostable — run it fully inside your perimeter if you
want. Free 14-day trial, no card. → vu1nz.com

## LinkedIn — launch post
We kept seeing the same incident: a dependency or GitHub Action gets compromised,
ships a malicious version with no CVE, and every scanner stays green because they
only look for *known* problems in *your* code.

So we built vu1nz — a GitHub App that scans your CI/CD workflows and new dependencies
on every pull request, and blocks the bad ones before they merge. 17 checks, malware
detection across 6 ecosystems, results in ~5 seconds. One click to install, MIT-licensed.

If you ship through GitHub, the free trial takes 60 seconds: vu1nz.com

## Reddit — r/devops self-post (non-promoted, value-first)
**Title:** We open-sourced a CI/CD + supply-chain scanner that runs on every PR
**Body:** Built this after one too many "Dependabot was green but the package was
malicious" threads. It's a GitHub App: scans workflow config (script injection,
unpinned actions, exposed secrets, over-privileged tokens) + new dependencies
(malware, typosquats across 6 ecosystems), posts a Check Run in ~5s. MIT-licensed,
self-hostable. Happy to answer how it differs from Dependabot/Snyk in the comments.

## Hacker News — Show HN
**Title:** Show HN: vu1nz – Scan CI/CD and dependencies for supply-chain attacks on every PR
**First comment:** Founder here. The wedge is the no-CVE gap: existing scanners flag
known issues in your code/deps; we watch the pipeline config and brand-new packages,
which is where compromised-action and poisoned-postinstall attacks actually land.
MIT-licensed, free trial, self-host option. Feedback welcome.

## Posting notes
- Stagger: X + LinkedIn day 1, Reddit/HN day 2 (don't blast all at once).
- Reply to every comment in the first 4 hours — organic reach rewards it.
- Never paste the same text across platforms verbatim; these are already tailored.

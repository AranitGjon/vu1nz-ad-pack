# Reddit Ads — Promoted Posts

Reddit punishes hype. Copy reads like a dev talking to devs. Title ≤300 chars but
keep punchy. Pair with `creatives/vu1nz_reddit_1200x628.svg` (or the square for
sidebar/MPU `vu1nz_300x250.svg`).

---

### Ad 1 — Story hook (best for r/devops, r/netsec)
- **Title:** Dependabot said you were clean. The package was still malicious.
- **Body:** Known-CVE scanners can't see a package that turned malicious *today* or a
  workflow that leaks `GITHUB_TOKEN`. vu1nz is a GitHub App that scans your CI/CD
  config + new dependencies on every PR and posts findings inline in ~5s. Free
  14-day trial, no card, MIT-licensed.
- **CTA:** Install on GitHub

### Ad 2 — Practical/checklist (r/programming, r/github)
- **Title:** 17 CI/CD checks on every pull request — one click, no YAML
- **Body:** Unpinned actions, script injection, exposed secrets, typosquatted deps,
  malware across 6 ecosystems (npm, PyPI, Go, etc.). Install the app, get a GitHub
  Check Run on each PR. No workflow files, no secrets to manage. Free trial.
- **CTA:** Start free scan

### Ad 3 — Maintainer angle (r/golang, r/node, r/Python, r/opensource)
- **Title:** Your public CI is a softer target than your code. Here's a free scanner.
- **Body:** Pwn-requests, unpinned third-party actions, leaked tokens — public repos
  get hit through the pipeline. vu1nz flags it on the PR before it merges.
  MIT-licensed, self-host if you'd rather. Free for 14 days.
- **CTA:** Learn more

### Ad 4 — Blunt/contrarian (r/cybersecurity, r/netsec)
- **Title:** "We have CodeQL and Dependabot" isn't supply-chain security.
- **Body:** Those scan *your* code and *known* CVEs. They don't watch your workflow
  config or packages published this morning — which is exactly where modern
  supply-chain attacks land. vu1nz does. 5-second inline results on every PR.
- **CTA:** Start free scan

---

**Setup notes**
- Subreddits: r/devops, r/netsec, r/programming, r/github, r/kubernetes, r/golang,
  r/node, r/Python, r/cybersecurity, r/opensource.
- Match ad → subreddit: Ad 1 → devops/netsec, Ad 2 → programming/github,
  Ad 3 → language subs, Ad 4 → security subs.
- Engage real comments in the first 24h (Reddit rewards it); answer "how is this
  different from Snyk/Dependabot" with the no-CVE/pipeline angle.
- Landing: `https://vu1nz.com/?utm_source=reddit&utm_medium=cpc&utm_campaign=launch&utm_content=ad1`

# vu1nz — Ad Strategy Brief

## Product in one line
A GitHub App that catches CI/CD and package supply-chain attacks **on the pull
request, before they merge** — the class of attack Dependabot/CodeQL miss because
there's no CVE yet.

## Who we're talking to
1. **Platform / DevSecOps / SRE engineers** at teams shipping via GitHub Actions.
2. **Eng leads / CTOs** at 10–500-person startups who own breach risk but have no
   AppSec team.
3. **OSS maintainers** with public CI that's a soft target (pwn-request, unpinned
   actions, leaked `GITHUB_TOKEN`).

They already feel the pain: xz backdoor, tj-actions/changed-files compromise,
npm/pypi typosquats. They believe "my deps are scanned" — and they're wrong.

## The core insight (the hook)
> Your application code isn't where the breach comes from. Your **pipeline** is.

Dependabot scans *existing* deps for *known* CVEs. A freshly-malicious package or a
poisoned workflow has no CVE — so the scanner stays silent. vu1nz watches the
workflow config + newly-published packages and flags it inline in 5 seconds.

## Three message angles (test all three)
- **A — Fear/gap:** "Dependabot was silent. The package was malicious anyway."
- **B — Speed/ease:** "One click. No YAML. No secrets. Findings in 5 seconds."
- **C — Authority/credibility:** "17 CI/CD checks + malware detection across 6
  ecosystems. MIT-licensed, self-host if you want."

## Offer to lead with
**Free 14-day trial, no card.** Low-friction, matches the engineer buying motion.
Price ($100/mo/org) is fine to omit from cold ads — sell the trial click.

## Funnel
Cold ad → `vu1nz.com` (or `/dashboard` for warm) → install GitHub App → first scan
on next PR → trial-to-paid. Primary CTA: **Start free scan** / **Install on GitHub**.

## Platform targeting summary
| Platform | Best angle | Format | Targeting |
|---|---|---|---|
| **Meta (FB/IG)** | A + C, image/static | Feed 1:1 + 1.91:1 | Job titles: DevOps/Platform/SRE/Security Eng; interests: GitHub, Kubernetes, Docker, Datadog, Snyk; lookalikes off trial signups |
| **Reddit** | A (native, no-hype) | Promoted post, image | r/devops, r/programming, r/netsec, r/golang, r/node, r/Python, r/kubernetes, r/github, r/cybersecurity |
| **Google Search** | B + intent | RSA | Bottom-funnel keywords: "ci cd security scanner", "github actions security", "supply chain security tool", competitor terms |

## Measurement
Track GitHub App installs as the conversion (not just clicks). UTM every link:
`?utm_source={platform}&utm_medium=cpc&utm_campaign=launch&utm_content={variant}`.
Kill any creative under ~0.8% CTR (Meta) after 1k impressions; scale winners.

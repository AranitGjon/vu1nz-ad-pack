# vu1nz — Landing Page Copy (conversion-focused)

Drop-in copy for the homepage / paid-traffic landing page. Matches the ads so the
click-to-page message stays consistent (lower bounce, higher trial rate).

## Hero
**Eyebrow:** CI/CD & supply-chain security · GitHub App
**H1:** Stop supply-chain attacks before they merge
**Subhead:** vu1nz scans your CI/CD workflows and every new dependency on each pull
request — and catches the malicious code that has no CVE yet, so Dependabot and
CodeQL stay silent.
**Primary CTA:** Install free on GitHub →
**Secondary CTA:** See a sample scan
**Trust line:** Free 14-day trial · no credit card · MIT-licensed · self-host option

## Problem section — "The scanner was silent"
**Headline:** Your scanners only catch what's already known.
- Dependabot flags *known* CVEs in your *existing* deps.
- CodeQL analyzes *your* code.
- Neither watches your **pipeline config** or a package that turned malicious
  **this morning** — which is exactly how modern supply-chain attacks land.

> Real pattern: a popular action gets compromised, or a maintainer's token leaks, and
> a poisoned version ships. No CVE exists yet. Your PR goes green. vu1nz doesn't.

## How it works — 3 steps
1. **Install the GitHub App** — one click, no YAML, no secrets to manage.
2. **Open a pull request** — vu1nz runs 17 CI/CD checks + malware detection across
   6 package ecosystems.
3. **Get inline results in ~5 seconds** — findings post as a GitHub Check Run,
   blocking the merge if something's wrong.

## What we catch
| Pipeline | Dependencies |
|---|---|
| Script injection in workflows | Malware in newly-published packages |
| Unpinned / mutable actions | Typosquatted package names |
| Exposed secrets & tokens | Risky postinstall scripts |
| Over-privileged `GITHUB_TOKEN` | Across npm, PyPI, Go + 3 more |

## Objection-handlers (FAQ)
**"We already have Dependabot + CodeQL."** Great — keep them. They cover known CVEs
and your code. vu1nz covers the gap they don't: pipeline config and brand-new
malicious packages with no CVE.
**"Do I have to write workflow files?"** No. Install the app, that's it. No YAML, no
secrets.
**"Is my code sent anywhere?"** vu1nz inspects workflow config and dependency
metadata. MIT-licensed and self-hostable if you want it fully in your perimeter.
**"How fast is it?"** ~5 seconds per PR. It won't slow your team down.
**"What's the price?"** Free 14-day trial, no card. $100/month per GitHub org after.

## Final CTA band
**Headline:** Find your CI/CD vulnerabilities in the next 5 seconds.
**Button:** Install vu1nz free on GitHub →
**Subtext:** No card. Cancel anytime. MIT-licensed.

## Meta / SEO
- **Title tag:** vu1nz — Stop CI/CD & Supply-Chain Attacks Before They Merge
- **Meta description:** A GitHub App that scans CI/CD workflows and new dependencies
  on every PR. Catches malware with no CVE — the gap Dependabot & CodeQL leave. Free trial.

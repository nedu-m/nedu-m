# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two confirmed audiences read the same page:

- **Hiring decision-makers** (recruiters, engineering managers, QA leads) screening for senior QA, SDET, test-automation, release-quality, and product-security roles. They are skimming several candidates in a row, often on a phone, and they need to place this person's seniority and specialty in seconds before they read any detail.
- **Security researchers, maintainers, and peers** checking the credibility behind public disclosure work (2 CVEs, 3 GitHub Security Advisories). They read for specifics: the class of bug, the reproduction, the fix, and the writing quality of the writeups.

Job to be done: decide, quickly and with confidence, that this person is a serious senior engineer and that starting a conversation is worth it.

## Product Purpose

A single-page canonical portfolio that makes a QA, security, and software engineer legible at a glance and credible on inspection. Success is a qualified conversation started: an interview request, a recruiter reply, or a research/disclosure contact. Failure is a visitor who cannot tell what this person does that is different.

## Positioning

A quality engineer who also builds and operates the products they test, and who has independent, publicly credited security research behind the QA claim. The mechanism is evidence-led closure: risk-based scenarios authored against real implementation, automated checks that gate real releases, and findings driven from reproduction through verified remediation rather than reported and abandoned. The public CVE and GHSA credit is the part a neighboring portfolio could not truthfully copy.

## Operating Context

- The page is read in a hiring pipeline: skim first, then a deliberate second pass on one or two sections.
- Technical readers verify: they open the linked writeups, repositories, and live products.
- The work is remote and distributed; the person is in Lagos, Nigeria, and teams are frequently in other time zones.
- The page has no backend, no login, and no data of its own. It is static HTML, CSS, and a small amount of JavaScript, built with Parcel and deployed from the `master` branch to Vercel with `nedum.xyz` as the canonical origin.

## Capabilities and Constraints

- Static single page. No framework, no runtime dependency, no network calls at load beyond self-hosted assets.
- Existing required outbound links that must survive any redesign: `mailto:davidsonchinedum@gmail.com`, LinkedIn (`chukwunedum-davidson-24a1aa21b`), GitHub (`nedu-m`), `shippedwithbugs.com` (plus the Postiz writeup path), `techpolicyadvisory.com`, `betsignal.live`, `builderswhosell.com`, and the `prepcall` and `clicky` repositories.
- Canonical URL is `https://nedum.xyz/`; the `vercel.json` redirect from the `nedu-m.vercel.app` fallback host must stay.
- SEO surface is real and must not regress: title, description, Open Graph tags, canonical link, and the `Person` JSON-LD block, plus `robots.txt`, `sitemap.xml`, `llms.txt`, and the IndexNow key file under `static/`.
- Undecided: whether a downloadable CV file should ship. Not required for this build.

## Brand Commitments

- Name: Chukwunedum Davidson, shortened to "Nedu" in informal contexts. Based in Lagos, Nigeria.
- Current confirmed title: Senior QA, Security & Software Engineer.
- Voice: plain, specific, and evidence-led. Numbers with a system behind them, never vanity metrics, no hype, no aphorisms, no marketing buzzwords.
- Writing rule the owner set explicitly: **never use em dashes** in any copy. Use periods, commas, or plain conjunctions instead.
- No logo, no monogram, and no photograph exist. Both are confirmed absent, not pending, so nothing in the design may depend on them.
- Real, verifiable, unofficial and unrelated to any employer: any claim about an employer's product must match what the existing site already states.

## Evidence on Hand

All figures below already appear on the live site and are confirmed to carry through a copy rewrite.

- Independent research (Shipped With Bugs): 31 workflows mapped, 79 test scenarios, 45 automated checks, 15 escaped defects captured; repeat regression reduced from 8 hours to 2; public credit for 2 CVEs and 3 GitHub Security Advisories.
- Postiz case: one reused JWT secret signing six unrelated token purposes with no audience claim, forging SUPERADMIN from a free account, plus a crypto-payment webhook granting unlimited upgrades; 3 public advisories; fix in 55 minutes; CVE-2026-48781 (critical).
- Release ownership (Africa Tech Policy Tracker, 13 services): 29 requirements into 67 risk-based scenarios, 43 automated checks, 19 deployments steered, 2,517 monthly users served; full regression reduced from 2 days to 7 hours; no release approved with a known blocker open.
- Enterprise validation (DataFlex): 35 escalations; average field-defect reproduction reduced from 2 days to under 4 hours; four enterprise product ecosystems across 21 customer environments.
- Quality enablement (Springboard): 157 pull requests reviewed, 81 releases quality-gated for a nine-engineer cohort, repeated defect patterns down 29% over three delivery cycles.
- Career: 5+ years in QA inside a 7-year engineering career. AppSwift: 7 web and mobile products, 35 production releases, 149 test scenarios, 197 reproducible defects.
- Live products and repositories to link: Shipped With Bugs, Africa Tech Policy Tracker, BetSignal, PrepCall, RoleRadar, Clicky for macOS.
- Absent and must not be fabricated: testimonials, named customers, employer logos, benchmarks not listed here, salary, availability dates, and any metrics beyond the above.

## Product Principles

1. One page, one pass: a reader who leaves after sixty seconds must still know the specialty, the seniority, and the proof.
2. Every number carries its system. A metric is only shown next to what produced it.
3. Show the work, do not describe the work. The strongest asset is a specific finding, not an adjective about rigor.
4. Security credit and quality engineering are one identity, not two pages.
5. The page must be as reliable as the practice it advertises: fast, accessible, works without JavaScript, and correct on a phone.

## Accessibility & Inclusion

- Keyboard operable with a working skip link, visible focus, and sensible heading order.
- Target WCAG 2.1 AA: text contrast, no text below a legible size, no color-only meaning.
- Respect `prefers-reduced-motion`. Nothing essential may depend on animation or on JavaScript.

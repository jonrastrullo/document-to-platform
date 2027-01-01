# Document to Platform

**Live demo: [jonrastrullo.com/demo](https://jonrastrullo.com/demo) · QA: [jonrastrullo.com/qa](https://jonrastrullo.com/qa)**

I've spent 15+ years in ad operations where much of the work comes down to one task: someone sends you a document, and you set it up correctly in a system. Then someone has to check that what's in the system still matches the document. In advertising, that document is the insertion order (IO), and the system is Google Ad Manager. By hand, a 20-line IO takes one to two hours of copying and double-checking.

This project builds it in about a minute, proves the two match, and doesn't let the AI guess. Ad Manager is the platform here, but the pattern works for any document and any system with an API.

## How it works

1. **Read.** Claude reads the IO (a PDF, a scanned PDF or Excel) into a fixed schema. It copies values exactly as written, flags anything unclear, and does no math.
2. **Check.** Plain Python checks costs, dates and totals, matches every geo to an Ad Manager location ID, and holds back any line it can't build safely.
3. **Review.** A person approves or excludes every judgment call before anything is written.
4. **Build.** The order and its line items are created through the Ad Manager API, one line per call, in draft, so nothing serves until a person sets it live.
5. **QA.** What was built is read back through the platform's API and compared to the IO, field by field and line by line, across 14 checks. You get a pass/fail scorecard and a QA Artifact: a PDF that marks every field with a green check or a red X. It catches manual entry errors and changes made by hand after launch.

## Design choices

- **The AI reads; code decides.** Claude only turns documents into structured data. Every number, date and geo is checked by deterministic code, and the QA checks use no AI at all.
- **A person approves before anything is written.** Nothing reaches Ad Manager without a review.
- **Safe by default.** It writes only to an Ad Manager test network and only creates drafts. Read-backs use read-only API access, so they can't change an order even by mistake.
- **The live version is locked to me.** Anyone can watch it; only I can run it. Runs have hourly and daily limits and a daily spend cap.

## How I know it's accurate

- **Every IO has an answer key.** The sample IOs are fictional, and each one comes with the values a careful trafficker would key. Across the four samples (clean, a cost that doesn't add up, geo buried in the notes, and a 20-line campaign with a city that could be several places), Claude read 360 of 360 fields correctly.
- **The AI never does the math.** Costs, dates, totals and geos are checked by plain code, and anything that doesn't add up is held back for a person, not guessed.
- **The build is checked against the platform itself.** After the build, the order is read back from Ad Manager and compared to the IO, field by field.
- **The QA is tested on planted mistakes.** I had the tool generate 400 builds of the sample IOs against a simulated Ad Manager, each with zero to three typical keying mistakes planted (an extra zero, swapped rate digits, a wrong end date, a missed size, the wrong geo). Those mistakes should have produced 887 flags. QA raised all 887, and nothing on the correct lines.
- **It's tested like a public tool.** 278 automated attacks tried to get past the access codes, the spend limits, the off switch and the test-network lock. Those all held. The attacks also turned up 4 smaller bugs, such as an error message that echoed back what a visitor typed, and all four were fixed the same day.

## Stack

Python · FastAPI · Google Cloud Run · Firebase Hosting and Auth · Secret Manager · Anthropic API (Claude) · Google Ad Manager API

More than 1,150 automated tests run on every change.

## Screenshots

**A clean build.** The tool built this order from the IO; QA found every check matches on all 5 lines.

![The order in Ad Manager, built by the tool; every check matches on all 5 lines](docs/built-clean-ad-manager.png)

**Manual entry errors.** Three mistakes were planted on purpose, each boxed next to the IO value. QA flagged all three, plus the two budgets they threw off.

![The order in Ad Manager with three planted manual entry errors, each boxed next to the IO value](docs/manual-entry-errors-ad-manager.png)

## About

Designed and built by Jon Rastrullo with Claude. I own the product decisions; Claude writes the code.

The source is private. If you'd like to see it, email [hello@jonrastrullo.com](mailto:hello@jonrastrullo.com).

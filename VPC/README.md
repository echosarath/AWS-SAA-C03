# VPC

Interactive study guide for the Amazon VPC part of SAA-C03: all 21 topics, in the order of the VPC deck.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart, topic by topic (numbers, trigger → answer tables, traps, and a final "which service?" table). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or turn on GitHub Pages for this repo and visit `/VPC/`. GitHub's file view shows the HTML source, not the page.

## What's in it

- **An architecture diagram per topic** with scenario buttons. Green packets get through, red ones stop at the component that blocks them, orange means it works but costs more. Hover any icon for details.
- **The quiz questions from the study doc, linked under each topic** (103 in total), with how each one went in the study session ("Last time: wrong / needed help / right").
- **Mixed quiz** with filters: weak in the doc, not attempted yet, not answered here, got wrong here.
- **Hands-on tools:** CIDR calculator and overlap check (topic 1), /28 reserved-IP grid (2), longest-prefix-match route simulator (3), NACL rule evaluator (6), flow log record reader (11), VPN/ECMP bandwidth calculator (12, 15).
- **Exam trigger finder** and the **AZ / region / global scope table**.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

# CloudFront and Global Accelerator

Interactive study guide for SAA-C03 Amazon CloudFront and AWS Global Accelerator. Two topics, 13 areas, in the order of the study doc.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, trigger → answer tables, traps, a final CloudFront vs Global Accelerator table, confused pairs, and the topics still to study). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/CloudFront/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **An architecture diagram per area** (11 in total) with scenario buttons: cache hit and miss, Shield vs WAF at the edge; OAC with SSE-KMS, direct S3 URLs, the forgotten KMS key policy, legacy OAI; VPC origin vs public ALB; CloudFront vs S3 Cross-Region Replication; geo restriction; price classes; invalidation vs versioned file names; origin group failover; public internet vs Anycast; endpoint groups, traffic dial, weights and failover; CloudFront vs Global Accelerator. Green gets through, red stops where it is blocked, orange works but is slow, stale or costly. Hover any icon for details.
- **Your notes from the study session**, including "Where you got confused", the exam triggers, and the CloudFront topics still to study.
- **The 12 quiz questions from the study doc** (7 CloudFront, 5 Global Accelerator), with how each one went in the session. Questions start without options, so you can answer first.
- **Mixed quiz** with filters: weak in the doc, not answered here, got wrong here.
- **Hands-on tools:** origin and access-control picker, price class picker (topic 1); CloudFront-or-Global-Accelerator requirement checker, traffic dial simulator (topic 2); and an exam clue → answer card set for both topics.
- **Exam trigger finder** and a **"CloudFront or Global Accelerator?"** page.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

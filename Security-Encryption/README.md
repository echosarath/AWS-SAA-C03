# Security and encryption

Interactive study guide for SAA-C03 security and encryption: encryption basics, AWS KMS, copying and sharing encrypted data, SSM Parameter Store, Secrets Manager, ACM, CloudHSM, WAF, Shield, Firewall Manager, DDoS resiliency, GuardDuty, Inspector and Macie. Ten topics, 29 areas, in the order of the course deck (slides 1–49), plus the exam topics the slides don't cover.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, trigger → answer tables, traps, confused pairs, and the exam topics the slides didn't cover). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/Security-Encryption/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **17 architecture diagrams** with scenario buttons: encryption in flight, server-side and client-side; the two doors of cross-account key access; snapshots across Regions and accounts; multi-Region keys with DynamoDB; S3 replication with SSE-KMS; sharing an encrypted AMI; Parameter Store paths; secret rotation and replication; ACM on an ALB; API Gateway endpoints and certificate Regions; CloudHSM with a KMS custom key store; a fixed IP with WAF; Firewall Manager across accounts; layered DDoS defense; GuardDuty; Inspector and Macie; envelope encryption. Green gets through, red stops where it is blocked, orange works but is slow or costly, purple is a copy or key traffic. Hover any icon for details.
- **Notes from the study session**, including "Where you got confused" and the exam triggers for each topic.
- **52 quiz questions**: the 40 from the topic quizzes with how each one went (34 right), 5 more that came up while going through the slides, and 7 not attempted yet. Questions start without options, so you can answer first.
- **Mixed quiz** with filters: weak in the doc, not attempted in the doc, not answered here, got wrong here.
- **Hands-on tools:** a "Which steps do I need?" helper for snapshots, AMIs and S3 across accounts and Regions (topic 2), plus pickers for KMS keys, Parameter Store vs Secrets Manager, certificate Regions, and WAF vs Shield vs Firewall Manager. Exam clue → answer cards for every topic.
- **Exam trigger finder** and a **"Which security service?"** page with the numbers to know.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

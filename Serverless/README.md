# Serverless in AWS

Interactive study guide for SAA-C03 serverless: Lambda (concurrency, throttling, cold starts, provisioned concurrency, SnapStart, CloudFront Functions vs Lambda@Edge, Lambda in a VPC, RDS Proxy), DynamoDB (capacity modes, DAX, Streams, Global Tables, TTL, backups, S3 import/export), API Gateway, Step Functions and Cognito. Five topics, in the order of the course deck (53 slides), plus the exam topics the slides don't cover.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, comparison tables, traps, and the exam topics the slides didn't cover). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/Serverless/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **Notes from the voice study session** (18 December 2026), slide by slide, with "Where you got confused", the cross-topic recaps (Kinesis modes, CloudFront vs Global Accelerator, VPC endpoints, PrivateLink, Firehose, AWS Backup, TTL everywhere, provisioned vs on-demand) and the exam topics each section is missing.
- **31 quiz questions** from the session (23 right). Questions that had options start without them, so you can answer first; the rest are open: answer out loud, show the model answer, mark yourself.
- **Mixed quiz** with filters: weak in the session, not answered here, got wrong here.
- **Tables** for the confusable pairs (reserved vs provisioned vs SnapStart, CloudFront Functions vs Lambda@Edge, GSI vs LSI, Streams vs Kinesis, Global Tables vs Aurora Global, REST vs HTTP API, Standard vs Express), **exam clue → answer cards**, an **exam trigger finder** and a **"Which serverless service?"** page.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

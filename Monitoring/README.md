# Monitoring, audit and performance

Interactive study guide for SAA-C03 monitoring and audit: CloudWatch metrics, Metric Streams, logs, Logs Insights, subscriptions and cross-account aggregation, the agents, alarms (targets, composite alarms, EC2 recovery, testing), Network Synthetic Monitor, EventBridge (rules, buses, archive and replay, schema registry, resource policies), Container, Lambda, Contributor and Application Insights, CloudTrail and AWS Config. Five topics, in the order of the course deck (44 slides), plus the exam topics the slides don't cover.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, tables, exam clue → answer, confused pairs). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/Monitoring/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **10 animated diagrams** with scenario buttons: ways in and out of CloudWatch (Metric Stream to Datadog, RAM via the Unified Agent, subscription filter to Lambda, logs to S3 fast, S3 export, Logs Insights, OpenSearch), cross-account subscriptions (missing access policy, missing IAM role), alarms (scale out, recover, count log errors, test with set-alarm-state, one-off spike), composite alarms, Network Synthetic Monitor vs canaries, EventBridge (pattern match, no match, cron, root sign-in, replay, custom bus), the central event bus, CloudTrail (who did it, 7-year retention, DeleteTable alert, failed sign-ins, Insights, data events), Config remediation and notifications, and CloudWatch vs Config vs CloudTrail.
- **Notes from the voice study session** (18–19 December 2026), slide by slide, with "Where you got confused" and the exam topics each section is missing.
- **37 quiz questions** from the session (27 right). Questions that had options start without them, so you can answer first; the rest are open: answer out loud, show the model answer, mark yourself.
- **Mixed quiz** with filters, **exam clue → answer cards**, an **exam trigger finder** and a **"Which monitoring service?"** page.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

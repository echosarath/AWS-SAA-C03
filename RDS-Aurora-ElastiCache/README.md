# RDS, Aurora and ElastiCache

Interactive study guide for SAA-C03 relational databases and caching: Amazon RDS (storage auto scaling, read replicas, Multi-AZ, RDS Custom), Amazon Aurora (cluster and endpoints, replica auto scaling, Serverless, Global Database, Aurora ML, Babelfish), backups and restore, Aurora cloning, encryption and security, RDS Proxy, and Amazon ElastiCache (Redis vs Memcached, caching patterns, security, leaderboards). Five topics, 22 areas, in the order of the study doc (course slides 161–193), plus the exam topics the slides don't cover.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, trigger → answer tables, traps, a read replica vs Multi-AZ vs Aurora table, Redis vs Memcached, confused pairs, and the exam topics the slides didn't cover). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/RDS-Aurora-ElastiCache/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **10 architecture diagrams** with scenario buttons: read replicas (scale reads, reporting, writes refused, in-Region vs cross-Region cost, promoting in a Region outage); RDS Multi-AZ (sync writes, AZ failover behind one DNS name, the unreadable standby, Single-AZ → Multi-AZ with zero downtime, engine upgrade downtime); the Aurora cluster (writer, reader and custom endpoints, 6 copies across 3 AZs, writer failover, replica auto scaling); Aurora Global Database; Babelfish with SCT and DMS; backups, point-in-time restore, encrypting an unencrypted DB, restore from S3 and cloning; RDS Proxy with Lambda; ElastiCache lazy loading, write-through, session store and leaderboard; Blue/Green Deployments; the Multi-AZ DB cluster. Green gets through, red stops where it is blocked, orange works but is slow or costly, purple is a copy. Hover any icon for details.
- **Your notes from the study session**, including "Where you got confused" and the exam triggers for each topic. Sync vs async is highlighted.
- **All 45 quiz questions**: the 20 from the session (5 per topic), your 19 mock exam questions with their re-test result (17 of 19 right), and 6 new ones on the topics beyond the slides, marked not attempted. Questions start without options, so you can answer first.
- **Mixed quiz** with filters: weak in the doc, not attempted in the doc, not answered here, got wrong here.
- **Hands-on tools:** a "Replica, Multi-AZ, or something else?" picker (topics 1 and 2), a storage auto scaling check (topic 1), a "Redis or Memcached?" picker (topic 4), and exam clue → answer cards for every topic.
- **Exam trigger finder** and a **"Which database option?"** page with the read replica vs Multi-AZ instance vs Multi-AZ DB cluster vs Aurora table and the numbers to know.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

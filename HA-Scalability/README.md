# High availability and scalability

Interactive study guide for SAA-C03 high availability and scalability: vertical vs horizontal scaling, Multi-AZ, Elastic Load Balancing (health checks, CLB, ALB, NLB, GWLB, security groups), sticky sessions, cross-zone load balancing, SSL/TLS and SNI, deregistration delay, and Auto Scaling Groups. Six topics, 21 areas, in the order of the study doc (course slides 119–160), plus the exam topics the slides don't cover.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, trigger → answer tables, traps, an ALB vs NLB vs GWLB vs CLB table, confused pairs, and the exam topics the slides didn't cover). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/HA-Scalability/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **14 architecture diagrams** with scenario buttons: scale up vs scale out; an AZ failing, RDS Multi-AZ failover and a whole region going down; security groups and health checks (direct access blocked, a security group blocking the health check, 503 with no healthy targets); ALB path- and host-based rules, the HTTP → HTTPS redirect, Lambda targets and X-Forwarded-For; NLB with UDP, Elastic IPs, NLB in front of ALB and PrivateLink; GWLB with a firewall fleet; sticky sessions and a shared session store; cross-zone on vs off with the NLB inter-AZ charge; SNI and SSL termination; deregistration delay; ASG scale-out, ELB health checks and min capacity; lifecycle hooks; instance refresh; Global Accelerator, WAF, Cognito sign-in and weighted target groups. Green gets through, red stops where it is blocked, orange works but is uneven or costly. Hover any icon for details.
- **Your notes from the study session**, including "Where you got confused" and the exam triggers for each topic. The NLB cross-zone cost (inter-AZ data, not an hourly fee) is highlighted.
- **All 38 quiz questions**: the 33 from the session (5, 10, 5, 5 and 8 per group) with how each one went, plus 5 new ones on the topics beyond the slides, marked not attempted. Questions start without options, so you can answer first.
- **Mixed quiz** with filters: weak in the doc, not attempted in the doc, not answered here, got wrong here.
- **Hands-on tools:** a "Which load balancer?" picker (topic 2), a cross-zone calculator with the inter-AZ charge (topic 3), an ASG min/desired/max check (topic 5), and exam clue → answer cards for every topic.
- **Exam trigger finder** and a **"Which load balancer?"** page with the ALB vs NLB vs GWLB vs CLB table and the numbers to know.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

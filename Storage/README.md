# Storage extras

Interactive study guide for the SAA-C03 storage extras: Snowball, Amazon FSx, Storage Gateway, Transfer Family and DataSync. Four topics, 19 areas, in the order of the study doc.

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart, topic by topic (numbers, trigger → answer tables, traps, and a final "which service?" table). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/Storage/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **An architecture diagram per area** (14 in total) with scenario buttons: Snowball migration, edge computing and the Glacier rule; the four FSx types, protocol vs file system, Windows Multi-AZ and DFS, Lustre with S3, scratch vs persistent; Storage Gateway, File Gateway, cached vs stored volumes, Tape Gateway; Transfer Family and DataSync. Green data gets through, red stops where it is blocked, orange works but is slow or costly. Hover any icon for details.
- **Your notes from the study session**, including "Where you got confused" and the exam triggers for each topic.
- **The 17 quiz questions from the study doc**, linked under each topic, with how each one went in the session. Questions start without options, so you can answer first.
- **Mixed quiz** with filters: weak in the doc, not attempted yet, not answered here, got wrong here.
- **Hands-on tools:** network-or-Snowball transfer calculator (topic 1), cached-or-stored volume picker (3), transfer service and agent picker (4), and an exam clue → answer card set for every topic.
- **Exam trigger finder** and a **"Which storage service?"** page with a protocol → service table.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

# EC2 instance storage

Interactive study guide for SAA-C03 EC2 instance storage: EBS volumes, snapshots, AMIs, instance store, EBS volume types, Multi-Attach, EBS encryption and Amazon EFS. Eight topics, 23 areas, in the order of the study doc (course slides 94–118).

**Quick revision:** [`QUICK-REVISION.md`](QUICK-REVISION.md) is a one-page sheet of the facts to know by heart (numbers, trigger → answer tables, traps, an EBS vs EFS vs instance store table, confused pairs, and the exam topics the slides didn't cover). It renders right here on GitHub, so it works on a phone.

**Open it:** download `index.html` and open it in a browser, or visit `/EC2-Storage/` on this repo's GitHub Pages site. GitHub's file view shows the HTML source, not the page.

## What's in it

- **An architecture diagram per area** (13 in total) with scenario buttons: volumes locked to an AZ and moving them with snapshots; Delete on Termination and termination protection; Snapshots Archive, Recycle Bin and Fast Snapshot Restore; lazy loading on first read; DLM cross-Region copies and sharing with aws/ebs vs a customer managed key; AMI vs user data in an Auto Scaling group; copying and sharing AMIs, Marketplace; instance store on reboot, stop, hibernate and hardware failure; Multi-Attach limits; encrypting a volume through a snapshot copy; cross-Region keys vs multi-Region keys; EFS mount targets and security groups; EFS lifecycle classes. Green gets through, red stops where it is blocked, orange works but is slow or costly. Hover any icon for details.
- **Your notes from the study sessions**, including "Where you got confused" and the exam triggers for each topic.
- **All 45 quiz questions from the study doc** (five per topic, ten for EFS), with how each one went in the session. Questions start without options, so you can answer first.
- **Mixed quiz** with filters: weak in the doc, not answered here, got wrong here.
- **Hands-on tools:** "What survives?" for reboot, stop, hibernate, terminate and hardware failure (topic 4), an EBS volume type picker (5), an EFS settings picker (8), and an exam clue → answer card set for every topic.
- **Exam trigger finder** and a **"Which EC2 storage?"** page with the EBS vs EFS vs instance store table and the numbers to know.

Note: gp3 now goes up to 80,000 IOPS (since September 2025). The course slides and many practice exams still say 16,000; the guide flags both.

Answers are saved in your browser only (localStorage). The page is one self-contained file with no external dependencies.

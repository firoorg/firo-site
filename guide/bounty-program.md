---
layout: guide
title: "Reporting a Vulnerability in Firo"
summary: "Firo has discontinued its public vulnerability bounty program. We continue to welcome responsible disclosure of security vulnerabilities."
tags: [guide]
author: "Firo Team"
permalink: /guide/bounty-program.html
---

Over the years, independent security researchers have made valuable contributions to Firo, and we are grateful to everyone who has helped us identify and address vulnerabilities.

AI-assisted security research has changed considerably in recent years. We have incorporated advanced AI tools into our own security review process and recognise their value in identifying potential vulnerabilities.

However, we have also seen a substantial increase in automated submissions that have undergone little independent verification. These frequently contain false positives or overstate the severity of genuine issues. Many valid findings also overlap with those identified through our own internal reviews.

Investigating these submissions requires significant developer time. Given the increasing overlap with our internal security work, we believe these resources are better directed towards proactive security reviews, testing and remediation.

We continue to welcome original, independently verified research, including research conducted with the assistance of AI tools.

**Researchers should submit reports without any expectation of payment.** In exceptional circumstances, Firo may choose to reward particularly valuable contributions. The decision to offer a reward and its amount remain entirely at the discretion of the Firo team.

## How to report a vulnerability

Send your report by **PGP-encrypted email** to **reuben@firo.org** using [Reuben Yap’s public key](https://github.com/firoorg/firo/blob/master/reuben.asc).

The key fingerprint is `0186 454D 63E8 3D85 EF91 DE4E 1290 A1D0 FA7E E109`.

Please keep the details private and coordinate publication with us so we have time to investigate and protect users. Do not post details in GitHub issues, pull requests, public discussions or social media.

## What to include

Please reproduce the issue on the `master` branch of [firoorg/firo](https://github.com/firoorg/firo). A short report is enough if it covers these points.

- The exact commit hash, affected file paths and line numbers.
- A working proof of concept, such as a test, a script or steps we can follow to reproduce what you observed.
- What you expected to happen and what actually happened.
- Your assessment of who is affected, under what conditions and how the affected code leads to that impact.

Please run the test yourself and explain what it demonstrates. If you believe the consequences could be more serious than what you observed, explain why. You don’t need to assign a severity rating.

If you used AI tools at any stage, including writing the report, please tell us which tools you used and how. Verify every claim and code reference yourself before submitting.

## Scope and review

We prioritise new findings based on their demonstrated impact on Firo users and the network. If you’ve verified an issue and can’t find a public reference to it, please report it. We don’t expect you to know what we’ve found privately.

Please limit yourself to three open reports at a time. We may close duplicate, speculative or unverified reports, including raw scanner or AI output, without an individual reply.

### Out of scope

- Issues confined to older releases, forks, websites or third-party software, including dependency bugs that Firo’s code cannot trigger.
- Issues already reported to us or documented in commits, release notes or audit reports.
- Masternode, ChainLocks or LLMQ issues for which [Dash Core](https://github.com/dashpay/dash) had already published a fix or mitigation for the same underlying issue before submission.
- Attacks requiring more than half the network’s hashing power.
- Social engineering, physical attacks and attacks on third-party infrastructure.

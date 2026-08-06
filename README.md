# DEF CON Workshop: Practical Android App Security Testing with OWASP MAS

**Speaker:** Sven Schleier

**Session type:** Workshop

**Duration:** 90 minutes

## Abstract

Mobile app testing has many pitfalls, and a structured approach is needed to get a holistic picture of the attack surface. The [OWASP Mobile Application Security (MAS)](https://mas.owasp.org/) project supports you with exactly that. This hands-on workshop gives a practical
introduction to the MAS ecosystem — the standard, the mobile weaknesses, and how to test them. You'll run test cases and demos for Android in action, covering both static and dynamic analysis, and learn how to perform a mobile penetration test end to end.

## Learning Objectives

By the end of the workshop, attendees will be able to:

- Navigate the OWASP MAS project (MASVS, MASWE, MASTG) and locate relevant test cases for their own engagements.
- Apply a mix of static and dynamic analysis techniques against real Android apps.
- Use the right tooling (Frida, semgrep, APKLeaks, jadx, AI-assisted reverse engineering) in their pentest workflow.

## Agenda (90 min)

| Time      | Topic                                                                 |
|-----------|-----------------------------------------------------------------------|
| 0–10 min  | The MAS ecosystem: MASVS (what to test), MASWE (weaknesses), MASTG (how to test) |
| 10–15 min | Environment check & target apps                                       |
| 15–45 min | Static analysis: jadx, semgrep, APKLeaks, AI-assisted reverse engineering |
| 45–85 min | Dynamic analysis: Frida instrumentation, bypasses, runtime inspection |
| 85–90 min | Wrap-up, resources & Q&A                                              |

## Prerequisites

Attendees should arrive with:

- A laptop with **at least 15 GB free disk space**.
- **Git installed** and a **GitHub account** to check out this public repo with apps and further information.
- Setup instructions: https://github.com/sushi2k/defcon34-android-workshop

## Setup

Complete both guides before the workshop (do them in order):

1. [`02-Android-Studio.md`](./02-Android-Studio.md) — install Android Studio and create a pre-rooted Android emulator (AVD). This is the foundation.
2. [`01-Setup.md`](./01-Setup.md) — install the security tooling (jadx, Frida, APKLeaks, semgrep, AI-assisted RE).

## References

- OWASP MAS project: https://mas.owasp.org
- MASVS · MASWE · MASTG

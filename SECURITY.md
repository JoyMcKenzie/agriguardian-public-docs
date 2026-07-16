# Security policy

**Status:** Living document. This policy explains how to report a security vulnerability in AgriGuardian and what to expect when you do.
**Audience:** Anyone, security researchers, contributors, or users, who finds or suspects a security issue.

---

## Reporting a vulnerability

If you believe you have found a security vulnerability in AgriGuardian, please report it privately by email to **agriguardian.project@gmail.com**.

Please do not report security vulnerabilities through public GitHub issues, pull requests, or any other public channel. Reporting privately gives the project time to understand and address the issue before details are public, which protects the people AgriGuardian is meant to serve.

When you report, it helps to include as much of the following as you can:

- What the vulnerability is, and the part of AgriGuardian it affects.
- The steps to reproduce it.
- What an attacker could do with it, if you know.
- Any suggested fix, if you have one.

You do not need to have all of this to report. A partial report is far better than none.

## What is in scope

This policy covers AgriGuardian's own application, backend, and code.

## What is out of scope

AgriGuardian will rely on third-party service providers for certain functions, such as payment processing, messaging, and email delivery. Those providers' systems are not owned or operated by AgriGuardian, and this policy does not authorize testing them. Report vulnerabilities in AgriGuardian's own application and code; do not test the underlying third-party services.

The following are also out of scope:

- Denial-of-service testing, or anything that degrades or disrupts the service for others.
- Social engineering of any person connected to the project.
- Physical attacks.
- Accessing, modifying, or deleting real data belonging to other people. If a vulnerability exposes real data, stop at the minimum needed to demonstrate it, and do not collect, save, or share that data.

## What to expect from us

AgriGuardian is a project in active development. It does not yet have a dedicated security team or a production system serving real users, so this policy makes honest commitments rather than promising response times the project cannot yet reliably meet.

If you report in good faith, the project will:

- Acknowledge your report and work with you in good faith to understand it.
- Keep you informed as the issue is looked into.
- Address confirmed issues as the project's stage and resources allow.

As the project grows and takes on real users, this policy will be updated with firmer commitments, including defined response and resolution times.

## Rules of engagement

To keep your research in good faith and within this policy:

- Report any real or suspected vulnerability as soon as you can after you find it.
- Only interact with accounts and data you own or have explicit permission to use.
- Use only the minimum access needed to demonstrate a vulnerability. Do not use it to reach further into the system or to access other people's data.
- Give the project reasonable time to address an issue before disclosing it publicly.

## Safe harbor

If you make a good-faith effort to follow this policy while researching and reporting a vulnerability, the project will consider your research authorized, will work with you to understand and resolve the issue, and will not pursue or recommend legal action against you for that research.

If a third party takes legal action against you for activity that followed this policy, the project will make its authorization of that activity known.

This safe harbor covers only AgriGuardian's own systems as described in the scope above. It does not, and cannot, authorize testing of the third-party services AgriGuardian will depend on; those remain governed by their own providers' policies.

## A note on the project's stage

AgriGuardian is being built openly and is still in development. This policy exists from early on, before there is a production system, because a security product should take reporting seriously from the start, not add it later. If any part of this policy is unclear, or you are unsure whether something is in scope, email **agriguardian.project@gmail.com** and ask.

---

Last revised: 0711261214

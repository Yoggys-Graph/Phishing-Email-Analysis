# 🎣 Phishing Email Analysis and Security Awareness

**Type:** Mastercard Cybersecurity Virtual Experience Program, Forage, simulated environment

**Skills:** Phishing analysis, social engineering indicators, data interpretation, security awareness training, presentation

## Scenario

I acted as an analyst on Mastercard's Security Awareness team. The task was to analyze phishing emails, interpret the results of a simulated phishing campaign by team, and create targeted training for the teams most at risk.

## Part 1: Phishing Indicators Identified

Example analyzed: an email from `mastercardsIT@gmail.com` with subject "URGENT! Password Reset Required".

| Indicator | Evidence | Why It Matters |
| --- | --- | --- |
| Spoofed sender | Gmail address impersonating Mastercard IT, with misspelling | Legitimate IT teams do not use personal Gmail accounts |
| Urgency and fear | "URGENT", "account has been compromised", "locked within one hour" | Pressure stops employees from verifying |
| Generic greeting | "Hello (insert name)" | No personalization, mass-sent template |
| Suspicious link | Password reset link not on a Mastercard domain | Credential harvesting risk |
| Poor grammar | "immediate action is required" after a full stop | Common in low-effort phishing |

I also reviewed how sophisticated phishing removes these red flags through correct spelling, personalization, seasonal context such as Black Friday rewards, masked links, and confidentiality disclaimers. This is why training must teach verification habits, not only spelling checks.

## Part 2: Simulation Results by Team

| Team | Email Open Rate | Click-Through Rate | Phishing Success Rate |
| --- | --- | --- | --- |
| IT | 80% | 2% | 0% |
| HR | 100% | 85% | 75% |
| Card Services | 60% | 50% | 10% |
| Reception | 40% | 10% | 0% |
| Engineering | 70% | 4% | 1% |
| Marketing | 65% | 40% | 38% |
| R&D | 50% | 5% | 2% |
| Overall Average | 66% | 28% | 18% |

## Analysis

- HR was highest risk: 100% open rate, 85% click-through, 75% phishing success.
- Marketing was second highest risk at 38% phishing success.
- IT, Reception, Engineering, and R&D showed strong resistance, at 0% to 2% success.
- High open rates alone were not the problem. IT opened 80% but clicked only 2%, showing recognition and reporting behavior.

## Action Taken

I prepared targeted security awareness slides for HR and Marketing covering:
- How to spot spoofed senders, urgency, generic greetings, and masked links
- Why sophisticated phishing can look legitimate
- Verification steps before clicking, entering credentials, or approving access
- How to report suspicious emails instead of deleting them silently

## Evidence

![Phishing email analysis showing spoofed sender and sophisticated phishing techniques](screenshots/01-phishing-email-analysis.png)

![Phishing simulation results by team and targeted training for HR and Marketing](screenshots/02-phishing-results-and-training.png)

## Lessons Learned

- Phishing defense is a people and process problem, not only an email filter problem.
- Training should be targeted by risk data, not delivered equally to every team.
- Employees need a simple reporting process and positive reinforcement for reporting.

## Limitations

This was a Forage simulation with sample data. No real employees were phished and no production systems were involved.






## 🖼️ Screenshot and 🧩 Document

🖼️![Analyse Phishing Email](https://github.com/Yoggys-Graph/SIEM-Dashboard/blob/main/assets/Cybersecurity-Projects-5.png)

🖼️![Phishing Email](https://github.com/Yoggys-Graph/SIEM-Dashboard/blob/main/assets/Cybersecurity-Projects-6.png)

🧩 [View Project slides](https://docs.google.com/presentation/d/1GrDQo78b5a6HZN3dMhCGswcOjIeuHNaW2Vu-Xjc5fBw/edit?usp=drivesdk)

Or:

🧩 [View Project pdf](https://drive.google.com/file/d/1G2__BPOmJtruAtQ2xdHLc1PnwvUvP-0G/view?usp=drivesdk)



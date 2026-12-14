# TryHackMe: Pre Security Notes

Study notes from the [TryHackMe Pre Security Path](https://tryhackme.com/room/offensivesecurityintrokKx12) (December 2026).

## Room 1: Offensive Security Intro
* **Room Link:** https://tryhackme.com
* **Offensive Security:** Testing systems by thinking like an attacker to find and fix weaknesses before criminals exploit them.
* **HTTP GET Request:** What happens every time I type a URL in the browser—my browser asks the server to fetch and display that specific page (unlike a `POST` request, which sends form data like passwords to the server).
* **Hidden Directory:** A webpage or folder on a server that has no public button or link on the homepage, which can still be accessed if someone finds its URL.
* **`dirb` Tool:** A command-line scanner that sends rapid HTTP GET requests using a built-in wordlist to test common folder names against a target URL (`dirb http://fakebank.thm`).
* **Reading `dirb` Output:** A `+` means a valid page was found (`CODE: 200` = page accessible, `CODE: 301` = redirect, while `404` means not found).
* **Forced Browsing & Broken Access Control:** Typing `/bank-transfer` directly into the URL bar bypassed the main customer menu. In real life, this is called **Broken Access Control** (#1 on the OWASP Top 10 web security risks). It happens when developers rely on "Security by Obscurity" (hiding a link instead of requiring a login or session check).

---

## Room 2: Defensive Security Intro
 * **Room Link:** https://tryhackme.com/room/defensivesecurityintroexp
* **Defensive Security (Blue Team):** Protecting systems by monitoring networks, detecting suspicious activity, and responding to incidents before damage occurs.
* **SOC (Security Operations Center):** A team of security analysts who monitor alerts, investigate threats, and contain attacks.
* **The 3-Step SOC Workflow:** 
  1. **Alert (Triage):** Spotting a critical threat among noisy daily traffic.
  2. **Investigate:** Checking the attacker's IP address, which URLs they probed, and whether they actually got inside.
  3. **Respond (Containment):** Deploying controls to block the attack and lock down the weak spot.
* **Defensive Controls Deployed:**
  * **IP Blocking (Firewall):** Drops all traffic from the attacker's IP address (`32.122.195.63`) at the network edge.
  * **Rate Limiting:** Slows down how fast one user can request pages, breaking automated scanners like `dirb`.
  * **WAF (Web Application Firewall) Protection:** Shields sensitive `/admin` pages from unauthorized probing.
* **How Detection Works in Real Life:** Automated tools (WAF, IDS, Firewalls) detect abnormal behavior first—like rapid directory scanning—and send alerts to a central SIEM dashboard. A human SOC analyst then triages the alert, checks which URLs were targeted, and blocks the attacker's IP.
* **Red vs. Blue Staffing:** Large companies run in-house SOCs while smaller businesses outsource to MSSPs. Most companies hire external pentesters or bug bounty hunters for offensive testing rather than keeping full-time Red Teams.



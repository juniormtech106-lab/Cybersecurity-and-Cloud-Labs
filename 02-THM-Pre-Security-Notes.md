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

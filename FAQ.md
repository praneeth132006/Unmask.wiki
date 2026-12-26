**Does Unmask read all my email?**
It checks each email you open and, by default, up to 15 unread emails in the list you are looking at, so it can mark the risky ones. The checking happens in your browser: no email text, subject, address or attachment is sent to us or to anyone else.

On this computer only, it keeps a list of who emails you, recent results and weekly counts. You can switch these off and delete them in Settings → Privacy.

When you open the panel, the names of the sender's website and of up to three linked websites go to rdap.org, crt.sh and Google's DNS, to see how old they are. Turn that off in Settings → Privacy. Everything in detail: [privacy policy](https://github.com/praneeth132006/Unmask/blob/main/PRIVACY.md).

**Does it need my Google password or Gmail access permissions?**
No. It uses Gmail's own "Show original" feature in your already signed-in tab. There's no OAuth and no Google API access.

**Why "No red flags found" instead of "Safe"?**
Because no tool can prove an email is safe. New attacks can pass every check. Unmask tells you what it found and what it didn't.

**A legitimate email got a warning. Is that a bug?**
Not necessarily. Some legitimate senders do things phishers also do, such as using link shorteners or sending from a new domain. Read the explanation and judge for yourself. If a check is clearly wrong, [open an issue](https://github.com/praneeth132006/Unmask/issues).

**Why do newsletters show trackers?**
Most marketing emails include tracking pixels so senders know who opened them. That's a privacy matter, not phishing, so trackers don't raise the risk score.

**Is it free? Can it ever cost me money?**
Unmask is free and open source (MIT). VirusTotal and urlscan.io have free plans, and **free keys can't be billed**: if you exceed a limit, the service just refuses requests until it resets. Paid plans exist only for heavy or commercial use. Full details: [Free limits and costs](Free-limits-and-costs).

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

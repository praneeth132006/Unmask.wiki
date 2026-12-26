## The summary

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel/overview-light.png" width="300" align="right" alt="Summary tab">

At the top is the **verdict**:

| Verdict | Score | What to do |
|---|---|---|
| 🔴 **High risk** | 50 to 100 | Strong signs of phishing. Don't click links, open attachments or reply. |
| 🟠 **Suspicious** | 20 to 49 | Some warning signs. Check with the sender another way, for example by calling them, before acting. |
| 🟢 **No red flags found** | 0 to 19 | Nothing obviously wrong. That's not a guarantee, so stay careful. |

Below it, four **summary chips** give the state of the sender, links, files and trackers at a glance. Click a chip to open that section. When a genuine signature is being misused (a replayed email or a fake "passed" stamp), the sender chip says **Signature passes, but misused** instead of *Sender verified*.

**What this looks like** names the kind of attack the red flags point to, such as *Password phishing*, *Callback scam* or *Replayed genuine email*, each with a confidence. Open **What Unmask couldn't check** to see this email's blind spots, such as links checked by address only or a signature not verified with the sender's key.

<p><img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel/panel-assessment.png" width="320" alt="What this looks like: Replayed genuine email, high confidence"></p>

Then come the findings:

- **Red flags**: problems, worst first. Each one says what's wrong in plain words.
- **Good signs**: things that check out, such as a verified sender.
- **Notes**: neutral information, such as how old the sender's domain is.

> Unmask never says an email is "safe". A clean result means the checks found nothing, not that nothing is there.

<br clear="right">

## The tabs

The row under the Unmask logo stays visible while you scroll. A **red dot** on a tab means it contains a warning. Every tab has a **Back to summary** button that returns you to where you were.

| Tab | What it shows |
|---|---|
| **Summary** | Verdict, summary chips and all findings |
| **Sender** | Who really sent the email: the real address, where replies go, how old the domain is, and SPF/DKIM/DMARC results explained in plain language |
| **Links** | Each link: the text you see, where it **really** goes (with the real website in bold), warnings, and buttons for extra checks |
| **Files** | Each attachment: type, size, fingerprint (SHA-256), warnings, and a VirusTotal check |
| **Message** | The email shown safely: scripts off, links disabled, images blocked. Switch on **Show hidden text** to see invisible text outlined in red |
| Message → **Privacy** | Tracking pixels and click-tracked links, which company runs them, **where each pixel sits in the email**, and how to avoid tracking |
| Sender → **Headers** | Every DKIM signature (did the text change after signing? does the signature verify with the sender's key?), the forwarding record (ARC), the delivery path from the first server to your inbox (steps written before your provider got the email are marked *can't be verified*, and the sending server's network when that check is on), and every technical header, with a filter box |

<p>
  <img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel/sender-light.png" width="230" alt="Sender tab">
  <img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel/body-light.png" width="230" alt="Body tab with hidden text revealed">
  <img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel/privacy-light.png" width="230" alt="Privacy tab">
</p>

## What the most common red flags mean

| Red flag | In plain words |
|---|---|
| *Display name shows a different email address* | The name says one address but the email came from another. A classic trick. |
| *Sender domain imitates PayPal* (or another brand) | The address looks like the real company's but has swapped letters, such as `paypa1` or a Cyrillic `а`. |
| *Failed DMARC* | The domain in the From address did not authorize this email. Spoofed emails fail this. |
| *Replies go to a different address* | If you hit Reply, your answer goes to someone else, often a free webmail account. |
| *Link text shows one website but goes to another* | The link *looks* like `paypal.com` but takes you somewhere else. |
| *Risky attachment* | A file type that can run code or open a fake login page, or a file pretending to be a PDF. |
| *Hidden text blocks* | Invisible text, often stuffed in to fool spam filters. |
| *Sender domain was registered N days ago* | Real companies use domains that are years old. New ones are a strong warning sign. |
| *Calendar invite about "payroll" links to …* | A meeting invite whose link isn't Zoom, Teams or Meet. Your calendar may keep it even after you delete the email. |
| *SVG image contains JavaScript* | A "picture" that runs code when opened, usually to show a fake login page. Don't open it. |
| *Looks like a fake job offer* | Paid "tasks", fees, a cheque to buy equipment, or an interview moved to Telegram or WhatsApp. |
| *First time … sends you a file-share or sign-in link* | Someone you know has never sent you one before. Their account may have been hacked: ask them another way. |
| *Lands on a fake Microsoft sign-in page* | After **Trace redirects**: the link ends on a copy of a real login page. |

The full list, with points, is in [CHECKS.md](What-Unmask-checks). How each step works, from the delivery path to the analyst write-up, is in [How Unmask analyses an email](How-Unmask-analyses-an-email).

## Why the score is what it is

Under the findings, **Why the score is …** lists every check that added points (or took them off) as a bar, largest first. The bars add up to the number in the ring. Good signs such as a passing DMARC check are shown crossed out when something serious was also found: they prove who sent the email, not that it is safe.

## Warn someone about it

On Suspicious and High risk emails, **Warn someone about this email** makes a picture of the verdict (what it pretends to be, the main reasons and what to do) to paste into a family or team chat, or copies the same as text. Addresses are written as `paypa1[.]top` so nobody can click them by mistake.

## Scam radar: warn every other Unmask user

Open **Report to others, or export** and press **Report on GitHub** to warn everyone who uses Unmask, without sharing the email. Unmask turns the scam into a few **fingerprints**: codes made from the website its links go to, the sender's domain, any attached files, and the shape of the subject and layout. Your address and the text can't be worked out from them, but someone determined could work out which website or sender domain a code stands for. A company whose name was only faked, your own organisation and harmless links are left out. **What is shared** lists every code and what it was made from before you send.

The button opens a public GitHub issue with only those codes (and the brand name, if the scam faked one). You need a GitHub account and you press **Submit** yourself, so your GitHub name shows as the reporter. A maintainer looks at each report before it goes onto the public list. Cases in [Scam watch](https://praneeth132006.github.io/Unmask/scams.html) are on it already. If your own website or domain is listed by mistake, open an issue titled "Scam radar removal".

Everyone's Unmask downloads that list a few times a day and compares each email with it on the computer. A match shows **N Unmask users reported this scam** (or **Matches a confirmed scam campaign**), adds to the score, and says which part matched. Downloading the list sends nothing about your email. Turn it off under **Settings → Privacy → Scam radar**.

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

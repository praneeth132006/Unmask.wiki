**Outlook on the web** (outlook.live.com, outlook.office.com) works like Gmail: open an email and click the Unmask icon. Outlook doesn't let pages read an email's original source, so Unmask reads what Outlook shows. Links, text, QR codes, logos and sender checks all work; for the header checks (SPF, DKIM, DMARC, delivery path) paste the source as described below.

Unmask can also analyze any saved email:

- **Drop a file:** save the email as an `.eml` file and drag it onto the Unmask panel, or click the **upload icon** at the top.
  - *Gmail:* open the email → ⋮ → **Download message**
  - *Outlook on the web:* open the email → … → **Save as** (or **Download**)
  - *Apple Mail:* File → **Save As…** → format **Raw Message Source**
  - *Thunderbird:* File → **Save As** → **File**
- **Paste the source:** click the **clipboard icon** and paste the raw email.
  - *Gmail:* ⋮ → **Show original** → **Copy to clipboard**
  - *Outlook:* … → **View** → **View message source**

To open Unmask's panel outside Gmail, click its toolbar icon on any page. In **Firefox** the panel opens in the sidebar.

## Check a text message or a link

Scams arrive by text message and WhatsApp too. Open the panel with no email selected and click **Check a text message or link**, then paste the message, a bare link, or a whole email with its headers. A message has no sender to verify, so only its links and wording are checked. It runs on your computer; nothing is sent. The same check is on the [website](https://praneeth132006.github.io/Unmask/#try), with no install.

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

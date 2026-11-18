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

---

## 8a. Warnings inside your inbox

Unmask checks each email as you open it, even when its panel is closed:

- **Banner:** a red (high risk) or amber (suspicious) banner above the email lists the main reasons. **See why** opens the full report; **Dismiss** hides it for that email.
- **Inbox badges:** risky senders get a small **⚠ Risky** or **Check** badge in the email list. Hover it for the reasons.
- **Before a risky link opens** you'll see *"Wait, this link goes to paypa1-secure.top"*. **Go back** is the safe choice; **Open anyway** opens it in a new tab.
- **Before replying** to an email whose replies are set to go to a different address, Unmask shows where your answer would really go.
- **First contact:** Unmask remembers, only on your device, who normally emails you. It tells you when a sender has never emailed you before, or when "PayPal" writes from a domain your PayPal emails never came from. It starts doing this after it has seen 10 senders.

All of these are on by default; each can be switched off in **Settings → Protection inside Gmail**.

---

## 8b. Reporting an email

At the bottom of the Summary, **Report or export** offers:

- **Report phishing in Gmail:** opens Gmail's own *Report phishing*; confirm it in Gmail's dialog. This trains Gmail's filters.
- **Send to APWG** or **Netcraft:** downloads the email as an `.eml` file and opens a pre-filled email to their reporting address. Attach the downloaded file and send.
- **Report the riskiest link** to Google Safe Browsing (address filled in), PhishTank or Netcraft (address copied; paste it in).
- **PDF report**, **JSON** and **Original (.eml)** for your IT or security team.
- **Copy analyst write-up**: a plain-text case report in the order a security analyst works (verdict and attack type, message identifiers, authentication and DKIM signatures, delivery path, findings, indicators, what wasn't checked, recommended actions), ready to paste into a ticket.
- **Copy indicators**: the sender, Reply-To, bounce address, origin IP, delivering server, signing domains, suspicious URLs and domains, file hashes and callback phone numbers, one per line and defanged (`hxxps://paypa1[.]top`, `billing[@]evil[.]xyz`) so nothing becomes a clickable link.

Unmask never sends a report itself; you always review and send it.

---

## 8c. Peek: check an email without opening it

**Why:** when you open an email, Gmail shows its pictures. Marketing and scam emails hide tiny invisible pictures ("tracking pixels") among them. Loading one tells the sender *that* you opened it and *when*, which confirms your address is real. Gmail fetches pictures through its own proxy, so the sender doesn't get your IP address, but it still learns you opened the email.

**What Peek does:** every row in your inbox list gets a small **👁 Peek** button at the start of the subject, where Gmail shows its own labels. Risky senders also get a **⚠ Risky** or **Check** badge there.

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/inbox-peek.png" width="560" alt="Peek card over the Gmail inbox: High risk, This email looks like a scam, reasons, text preview, Read it safely in Unmask">

1. Click **Peek** on any email in the list. The email does **not** open.
2. Unmask downloads that email's original source from Gmail (the same file Gmail's *Download message* gives you) and checks it on your computer.
3. A card shows the verdict, the reasons in plain words, a **Trackers** section and a **text-only preview** of the email's words.
   - **Trackers** says exactly what the email contains, for example *"Contains 1 tracking pixel among 4 remote images. Peek loaded none of them"* and *"24 links are click-tracked"*. The email still has these trackers; Peek just didn't load them, so none fired. If you then open the email in Gmail, its images load and the pixels do fire.
   - The preview shows no pictures and loads nothing from the internet.
4. Choose:
   - **Read it safely in Unmask**: the side panel opens with the full report. The **Body** tab shows the email with pictures blocked and links disabled. It's still not opened in Gmail.
   - **Close** and delete or report the email from the list without ever opening it.
   - If it's fine, open it in Gmail as usual.

The row's badge updates with the full result, so you won't need to Peek again.

**New emails are checked automatically.** With **Settings → Protection inside Gmail → Check new emails before I open them** (on by default), Unmask Peeks at up to 15 unread emails in the list you're looking at, one at a time, and badges the risky ones before you open anything. Turn it off if you'd rather only check emails when you click Peek.

**No Peek buttons?**
1. Make sure you have version 0.3.0 or later: the version is at the bottom of Settings.
2. After updating, click **↻ reload** on Unmask in `chrome://extensions`, then **reload the Gmail tab**. Gmail tabs opened before the update keep running the old version.
3. Open the Unmask panel on your inbox. It says how many emails in the list have a Peek button, or that Peek is switched off.

**Good to know**
- In a conversation with several messages, Peek checks the first message.
- Peek works in Gmail. Outlook on the web doesn't let pages download a message's source, so there you get the inbox badges only.
- Unmask's tests use a stand-in for Gmail, so we can't promise how Gmail treats the download. If Gmail marks the email as read, that only changes the bold styling in your own inbox; it isn't sent to the sender.

---

## 8f. Finding the tracking pixels

A tracking pixel is a tiny image, usually 1×1 and invisible, that the sender's mailing service hosts. When your mail app downloads it, the service learns that you opened the email and when. Unmask shows exactly where each one is.

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel-pixel-where.png" width="330" alt="Privacy tab entry: Mailchimp pixel, where it is, why it's a pixel, its address">

**Privacy tab → Where the tracking pixels are.** Each pixel gets a number and:
- **which service** runs it (Mailchimp, SendGrid…) and the host it loads from;
- **Where:** for example *"Image 2 of 2, at the very end of the email's visible text (100% of the way down), after '…with your phone.'"*. The position is measured on the text you'd actually see; hidden text isn't counted. If the pixel sits inside a hidden block, it says so: you'd never see it, but it still loads with the email's images;
- **Why it's a pixel:** for example *1×1 pixel image*, *hidden image* or *image at a tracking address*;
- **the full address it loads from**, with a Copy button.

**See it in the email:**
- **Show it in the safe view** opens the Body tab with a red **"● Tracking pixel 1 (Mailchimp): blocked"** tag exactly where the invisible pixel is, highlighted, plus a note repeating where it is. Scroll the preview to that tag.
- With the email open in Gmail, **hover** a pixel in the Privacy tab and Unmask puts a red **"● Tracking pixel 1 is here"** label at that spot in Gmail. This only works when Gmail is showing the email's images; with "Ask before displaying external images" on, Gmail hasn't added the image, so there's nothing to label.

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel-pixel-tag.png" width="280" alt="Body tab safe view with a red 'Tracking pixel 1 (Mailchimp): blocked' tag at the pixel's spot">

**Tracking pixels never load in Unmask.** The safe view and Peek never load them, even if you switch on **Load remote images** in the Body tab (it says "tracking pixels stay blocked"). Other images do load then, straight from the sender's servers, which shows them your IP address. Unmask warns you when you switch it on.

---

## 8d. Plain words and simple mode

Every report starts with an **In plain words** card: one sentence ("This email looks like a scam."), up to three reasons in everyday language ("It pretends to be PayPal, but PayPal didn't send it.") and **What to do**. The warning banner inside Gmail uses the same sentence.

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel-simple.png" width="280" align="right" alt="Simple mode: only the plain-words card and the report buttons">

For parents or colleagues who don't want the technical side, turn on **Settings → Appearance → Simple mode**. The Summary then shows the plain-words card and the report buttons first, with the red flags folded under **Show the technical details**. The tabs (Sender, Links, Files, Body, Privacy, Headers) stay at the top as usual.

<br clear="right">

---

## 8e. Your protection list (and sharing it with family or a team)

Scammers usually pretend to be *your* bank, *your* boss or *your* family. Tell Unmask who those are and anything imitating them gets the strongest warning (Critical).

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/settings-protection-list.png" width="300" align="right" alt="Your protection list in Settings: companies, people, trusted senders, export and import">

Open **Settings → Your protection list**:

- **Companies you use:** a name and its real domains, for example *Canara Bank* → `canarabank.com`. Unmask then flags emails that name it in the sender or subject but come from elsewhere, sender domains imitating it (`canarabnak.com`), and links to look-alikes (`canarabank-kyc.top`).
- **People who might be impersonated:** a name and every real address they use, for example *Rahul Sharma* → `rahul@acme-corp.com`. An email calling itself "Rahul Sharma" from any other address gets a red warning. This is the classic "boss asks for gift cards" scam.
- **Trusted senders:** addresses (`mom@gmail.com`) or whole domains (`acme-corp.com`). Verified emails from them are marked trusted and never get a "first contact" warning. An email that *uses* a trusted address but fails verification is flagged as a fake.

**Quicker:** on any genuine email, open the **Sender** tab and click **Trust this sender** or **Protect "name"**.

**Set it up once for everyone:**
1. On your computer, fill in the list, then click **Export list**. You get `unmask-protection.json`.
2. Send the file to family members or teammates (email, WhatsApp, a shared drive).
3. On their computer: **Settings → Your protection list → Import list** and pick the file.

Importing only adds to their list; it never deletes what they already have. The file contains only names, domains and addresses you typed, nothing from anyone's emails.

<br clear="right">

---

## 8f2. On-device AI (Chrome, optional)

In **Settings → Privacy**, Chrome users with a recent desktop Chrome can turn on **Let Chrome's on-device AI read emails**. Chrome's own built-in model (Gemini Nano) then reads each email **on your computer** and adds a card to the Summary: what the email asks you to do (pay, sign in, call a number…) and two plain sentences on why the verdict fits, in English, Spanish, German, French or Japanese. Nothing is sent anywhere.

- It's **off by default**, and the setting only appears where Chrome has the model. Firefox and older computers don't show it.
- The first time, click **Download the model** in the card: Chrome downloads it once (several GB, over an unmetered connection). Chrome needs about 22 GB of free disk and 16 GB of memory or a graphics card with more than 4 GB.
- AI can be wrong, so it never decides a verdict on its own. It adds at most one red flag, at most *Medium*, and only for a request the other checks didn't already catch.

## 8f3. Was this right?

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel-was-this-right.png" width="420" alt="Was this right: what will be shared, with Open a GitHub issue and Copy instead">

At the end of the Summary, **Was this right?** lets you report a wrong verdict. Choose *No, it got this wrong*, pick whether it was a false alarm or a missed scam, and you see exactly what would be shared: the verdict, the score, the names of the checks that fired and the Unmask version, plus the sender's domain only if you tick it. The email, your address and its links are never included. **Open a GitHub issue** opens a pre-filled form you can edit or discard; **Copy instead** copies the text.

---

## 8g. Family mode: ask someone you trust

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/gmail-family-ask.png" width="420" alt="Family mode: the warning before a risky link offers Ask Sam and Go back">

For a parent, a grandparent, or anyone who'd rather have a second pair of eyes. In **Settings → Family mode**, tick **Ask someone I trust before risky emails** and enter the helper's name and email.

- On a **High risk** email, the warnings before a link or a reply no longer have *Open anyway* or *Reply anyway*. They offer **Ask Sam** (the helper's name) and **Go back**.
- **Ask Sam** opens a ready-written email to the helper in the person's own mail app: who sent the suspicious email, its subject, Unmask's verdict and the reasons in plain words. Links are written so they can't be clicked (`paypa1-support[.]xyz`). Nothing goes through Unmask; they choose whether to send it.
- The panel shows a **Not sure? Ask Sam** card on Suspicious and High risk emails.
- Turning family mode on also turns on *Simple mode* (plain words first).
- **Lock Settings with a PIN** (4 to 8 digits) so family mode isn't switched off by accident. Only a salted fingerprint of the PIN is stored. If it's forgotten, removing and reinstalling Unmask clears it, along with the other settings.

Family mode is a guard rail, not a cage: someone determined can still copy a link by hand or remove the extension.

---

## 8h. Practice: spot the scam

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/practice-quiz.png" width="420" alt="Practice: an email, the answer, the lesson and Unmask's explanation">

Open the panel with no email selected and click **Practise spotting scams**, or use the link on the welcome tab. You get 10 realistic, made-up emails (about six scams and four real ones) built like the real thing: a boss asking for gift cards, a changed bank account, a callback "invoice", a fake job, a payroll calendar invite, a device-code login, a ClickFix "CAPTCHA", and genuine bank alerts, shares and security codes. Choose *It's a scam* or *It's real*, then see the lesson and Unmask's explanation in plain words. Nothing in the emails can be clicked, and nothing is sent anywhere. It works well for family members, classes and team awareness sessions.

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

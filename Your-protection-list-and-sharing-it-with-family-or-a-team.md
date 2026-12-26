Scammers usually pretend to be *your* bank, *your* boss or *your* family. Tell Unmask who those are and anything imitating them gets the strongest warning (Critical).

<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/teams/settings-protection-list.png" width="300" align="right" alt="Your protection list in Settings: companies, people, trusted senders, export and import">

Open **Settings → People and companies I trust**:

- **Companies you use:** a name and its real domains, for example *Canara Bank* → `canarabank.com`. Unmask then flags emails that name it in the sender or subject but come from elsewhere, sender domains imitating it (`canarabnak.com`), and links to look-alikes (`canarabank-kyc.top`).
- **People who might be impersonated:** a name and every real address they use, for example *Rahul Sharma* → `rahul@acme-corp.com`. An email calling itself "Rahul Sharma" from any other address gets a red warning. This is the classic "boss asks for gift cards" scam.
- **Trusted senders:** addresses (`mom@gmail.com`) or whole domains (`acme-corp.com`). Verified emails from them are marked trusted and never get a "first contact" warning. An email that *uses* a trusted address but fails verification is flagged as a fake.

**Quicker:** on any genuine email, open the **Sender** tab and click **Trust this sender** or **Protect "name"**.

**Set it up once for everyone:**
1. On your computer, fill in the list, then click **Export list**. You get `unmask-protection.json`.
2. Send the file to family members or teammates (email, WhatsApp, a shared drive).
3. On their computer: **Settings → People and companies I trust → Import list** and pick the file.

Importing only adds to their list; it never deletes what they already have. The file contains only names, domains and addresses you typed, nothing from anyone's emails.

<br clear="right">

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

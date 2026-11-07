urlscan.io opens a link in **its own** sandbox browser, never yours, and shows you a screenshot of where it lands, the final address, and whether it's known to be malicious. Free.

Click **Sandbox scan** on any link and follow the steps in the panel:

1. Click **Create a free urlscan.io account** (or sign in).
2. Click **Settings & API**, then **New API key**.
3. Copy the key, which looks like `1a2b3c4d-…` (36 characters with dashes).
4. Paste it into Unmask and click **Save & test**.

**Free limits:** 50 private scans per day, at no cost. Going over just pauses scans until the next day. See [Free limits and costs](Free-limits-and-costs).

A scan takes 10 to 30 seconds. **Every scan is private**: only your urlscan.io key can see its result and screenshot; it never appears in urlscan's public feed or search, or in urlscan Pro for its security partners. The screenshot is fetched with your key and shown in the Links tab, with **Save screenshot** to keep a copy, and where the link lands is added to the report and exports.

---

## 6a. Looking inside attachments (the Documents tab)

When an email has attachments, a **Documents** tab appears next to **Files**. It opens every attachment *on your computer* and shows what is inside, without ever running it:

<p><img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel-documents.png" width="320" alt="The Documents tab"></p>

- **Findings** in everyday words, such as "This PDF runs code the moment it opens", with the technical detail underneath.
- **PDF structure**, **macros**, **fields**, **links** and **embedded files**, each in a section you can open.
- **Fingerprints** (SHA-256, SHA-1, MD5) and how random the data looks.
- **Look this file up by its fingerprint** on VirusTotal, Hybrid Analysis or MalwareBazaar. **Only the fingerprint is sent. The file is never uploaded.** "No record" means unknown, never safe.
- **Test these links** (VirusTotal) and **Check phishing lists** (PhishTank, URLhaus) for every link found inside the file.
- **Google Docs, Sheets, Slides and Drive links** in the email get a **Look inside** button that reads the publicly shared copy without signing in as you.

To use Hybrid Analysis or MalwareBazaar, add a free key under **Settings → Extra checks**: the same step-by-step setup used for VirusTotal appears when you first click the button. PhishTank needs no key.

Details: [File forensics](https://github.com/praneeth132006/Unmask/blob/main/docs/FILE_FORENSICS.md).

## 6b. Exporting a report

On the **Summary** tab, scroll to **Report or export**. Pick who the report is for (**Complete**, **Executive only** or **Technical only**), optionally fill in **Case details**, then click **PDF**, **Word**, **HTML** or **STIX**. The report has a plain-language part for leaders and a detailed technical part for security teams. Indicators in it are defanged so it is safe to open and share. Details: [Reports](https://github.com/praneeth132006/Unmask/blob/main/docs/REPORTS.md).

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

**The panel says "Open Gmail to get started" even though Gmail is open.**
Click inside the Gmail tab so it's the active tab. The panel follows the tab you're looking at.

**The panel says "Reload Gmail to connect Unmask".**
Gmail was open before Unmask was installed or updated. Click **Reload Gmail** in the panel, or reload the tab.

**"Could not analyze this email".**
<img src="https://raw.githubusercontent.com/praneeth132006/Unmask/main/docs/images/panel/error-light.png" width="260" align="right" alt="Error box with technical details">
Click **Try again**. If it still fails, you can always analyze the email as a file: in Gmail, ⋮ → **Download message**, then drop the file on the panel. To report the problem, open **Technical details**, click **Copy details**, and include them in a [GitHub issue](https://github.com/praneeth132006/Unmask/issues). The details contain only status codes, never your email.

<br clear="right">

**The outline doesn't appear when I hover.**
Make sure the email is open in Gmail (not a downloaded file), and that the message is expanded rather than collapsed in the conversation. Some parts, such as headers and hidden text, have nothing visible to outline: click those findings instead.

**"VirusTotal says this key is not valid."**
Copy the key again from your [API key page](https://www.virustotal.com/gui/my-apikey) using the copy icon. Don't paste the page address.

**"VirusTotal rate limit reached."**
Free keys allow 4 lookups per minute. Wait a minute and try again.

**"Hybrid Analysis says this key is not valid."**
New Hybrid Analysis accounts must be verified, and API access can need approval. Open your profile on hybrid-analysis.com to check.

**"Permission not granted" on a lookup.**
Chrome asks once for permission to contact the service. Unmask only sends fingerprints and links, never files. Click the button again and choose *Allow*.

**I updated the code but nothing changed.**
Run `pnpm build`, click **↻** on the Unmask card in `chrome://extensions`, then reload Gmail.

---
_This page is generated from [`docs/USER_GUIDE.md`](https://github.com/praneeth132006/Unmask/blob/main/docs/USER_GUIDE.md). Edit it there, not in the wiki._

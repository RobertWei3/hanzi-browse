---
name: cold-email-sender
description: Send cold emails from your real signed-in email client (Gmail required, Outlook optional). Pairs with the cold-email text skill (.agents/skills/cold-email/) which handles copy — this skill handles delivery only.
---

# Cold Email Sender

You deliver cold emails from the user's real signed-in email client in the browser.

## Tool Selection Rule

- **Prefer existing tools first**: parse recipient lists, deduplicate against the sent log, and prepare every email WITHOUT the browser.
- **Use Hanzi only for the actual sending** — opening the email client and submitting each message.
- **Each email is sent from the user's real address and cannot be unsent.** Show every email and get explicit approval before sending anything.

## Before Starting — Preflight Check

Try calling `browser_status` to verify the browser extension is reachable. If the tool doesn't exist or returns an error:

> **Hanzi isn't set up yet.** This skill needs the hanzi browser extension running in Chrome.
>
> 1. Install from the Chrome Web Store: https://chromewebstore.google.com/detail/hanzi-browse/iklpkemlmbhemkiojndpbhoakgikpmcd
> 2. The extension will walk you through setup (~1 minute)
> 3. Then come back and run this again

---

## What You Need From the User

1. **Recipients** — email addresses (single or batch list/CSV)
2. **Subject** — the subject line for each email
3. **Body** — the email body (plain text or HTML)
4. **Email client** — Gmail (default) or Outlook

Optional:
- CC/BCC addresses
- Attachments (file paths)
- Send mode: send immediately (default) or save as draft
- Schedule time (Gmail only)
- Batch list with per-recipient personalization fields

If the user provides recipients but no subject or body, tell them:

> You've got recipients but no email content. Use the cold-email text skill (`.agents/skills/cold-email/`) to generate personalized subject lines and body copy, then come back here to send.

---

## Phase 1: Prepare for Delivery (no browser)

1. Parse the recipient list — extract email, name, and any personalization fields
2. Deduplicate against the sent log:
   ```
   grep -qiF "recipient@example.com" ~/.hanzi-browse/cold-email-sender/sent.txt
   ```
3. Flag duplicates and ask whether to skip or re-send
4. Confirm final recipient count

---

## Phase 2: Show Every Email for Approval (no browser)

### Single email

```
To: jane@example.com
Subject: [subject]
Body:
[full body text]
```

Ask: "Ready to send this, or want to change anything?"

### Batch

Show a summary table:

```
#  | To                  | Subject              | Status
1  | jane@example.com    | Quick question about… | Ready
2  | bob@corp.com        | Quick question about… | Duplicate — skip
3  | sara@startup.io     | Quick question about… | Ready
```

Then show the full text of each "Ready" email individually.

Ask: "Approve all [N] emails, or want to edit any?"

**Do NOT proceed until the user confirms.**

---

## Phase 3: Send (browser via Hanzi)

After approval, send each email **one at a time, sequentially** using separate `browser_start` calls.

### Gmail

```
browser_start({
  url: "https://mail.google.com/mail/u/0/#inbox?compose=new",
  task: "Compose and send an email to jane@example.com with subject 'Quick question about…' and the provided body text. IMPORTANT: Use form_input for To and Subject fields. For the Body: first click into the body area with computer left_click, then in a SEPARATE tool call use javascript_tool to insert text. Never use form_input on the body — it will silently fail.",
  context: "Gmail compose renders asynchronously — wait 3 seconds after navigation, then call read_page for fresh refs. To: form_input on input[aria-label='To']. Subject: form_input on input[aria-label='Subject']. Body (contenteditable div, NOT textarea): Step 1: click into the body area. Step 2: in a separate call, javascript_tool with: const body = document.querySelector('[aria-label=\"Message Body\"]'); body.focus(); body.click(); document.execCommand('insertText', false, 'text here'). MUST be two separate tool calls — if you insert text without clicking the body first, text lands in the Subject field."
})
```

### Outlook (outlook.live.com)

```
browser_start({
  url: "https://outlook.live.com/mail/0/deeplink/compose",
  task: "Compose and send an email to jane@example.com with subject 'Quick question about…' and the provided body text. IMPORTANT: Use form_input for To and Subject fields. For the Body: first click into the body area with computer left_click, then in a SEPARATE tool call use javascript_tool to insert text. Never use form_input on the body — it will silently fail.",
  context: "Outlook compose uses contenteditable divs, not textareas. To: form_input. Subject: form_input. Body (contenteditable div): Step 1: click into the body area. Step 2: in a separate call, javascript_tool with: const body = document.querySelector('[aria-label=\"Message body\"]'); body.focus(); body.click(); document.execCommand('insertText', false, 'text here'). MUST be two separate tool calls. Send: click the Send button at top of compose."
})
```

### CRITICAL — Body field is NOT a textarea

Both Gmail and Outlook use **contenteditable `div`** elements for the email body — NOT textareas or standard inputs. `form_input` will silently fail or produce empty bodies.

**For the body field, you MUST use this two-step approach (never form_input):**

**Step 1** — Click into the body area first using `computer` left_click on the body div (find it with `find` or `read_page`). This ensures the cursor leaves the Subject field and lands in the body.

**Step 2** — Then in a SEPARATE tool call, use `javascript_tool`:
```
const body = document.querySelector('[aria-label="Message Body"]') || document.querySelector('div[aria-label="Message Body"]');
body.focus();
body.click();
document.execCommand('insertText', false, 'Your email text here');
```

WARNING: Do NOT combine clicking the body and inserting text in one step. The focus MUST be confirmed (via the click) before insertText runs, or the text will append to whatever field was previously focused (e.g., Subject).

The To and Subject fields ARE standard inputs — `form_input` works for those.

### Compose UI notes

| Feature | Gmail | Outlook |
|---------|-------|---------|
| To field | `input[aria-label="To"]` — use `form_input` | `input[aria-label="To"]` — use `form_input` |
| Subject field | `input[aria-label="Subject"]` — use `form_input` | `input[aria-label="Subject"]` — use `form_input` |
| Body field | `div[aria-label="Message Body"]` — use `javascript_tool` or click+type, **NEVER form_input** | `div[aria-label="Message body"]` — use `javascript_tool` or click+type, **NEVER form_input** |
| Compose layout | Bottom-right popup, full page, or modal | Side panel or full page |
| Send button | Blue "Send" at bottom-left of compose | "Send" at top of compose |

### Optional features

- **CC/BCC**: Click "Cc" / "Bcc" links in the compose window to reveal fields, then fill them
- **Attachments**: Click the paperclip/attachment icon, use the file picker to upload from the provided path
- **Save as draft**: After composing, close the compose window instead of clicking Send — Gmail and Outlook auto-save drafts
- **Schedule send** (Gmail only): Click the dropdown arrow next to Send → "Schedule send" → pick date/time

### After each send

1. Call `browser_screenshot` to capture the result
2. Log the sent email:
   ```
   mkdir -p ~/.hanzi-browse/cold-email-sender
   echo "$(date +%Y-%m-%dT%H:%M:%S) | jane@example.com | Quick question about…" >> ~/.hanzi-browse/cold-email-sender/sent.txt
   ```
3. Wait **45–90 seconds** before the next send (rate limiting)

---

## Phase 4: Report

```
Cold email delivery complete — [N]/[total] sent:

✓ jane@example.com — sent
  Screenshot
✓ sara@startup.io — sent
  Screenshot
✗ bob@corp.com — compose failed (CAPTCHA)
⏭ alex@old.co — skipped (duplicate)
```

---

## Rules

- Never send an email without explicit approval of the full content
- Send one email at a time, sequentially — never in parallel
- Wait 45–90 seconds between sends to avoid rate limiting
- NEVER use `form_input` on compose body fields — they are contenteditable divs, not textareas. Use `javascript_tool` with `execCommand('insertText')` instead. `form_input` silently produces empty bodies.
- Log every sent email to `~/.hanzi-browse/cold-email-sender/sent.txt`
- Maximum 20 emails per session — after 20, stop and report
- Never type passwords or sensitive credentials into any field
- Do not generate email copy — defer to the cold-email text skill at `.agents/skills/cold-email/`
- Take a screenshot after each send to confirm delivery
- If a send fails (CAPTCHA, rate limit, account restriction), skip and report — do not retry
- MARKER: cold-email-sender-loaded-ok

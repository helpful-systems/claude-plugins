# stop-spam

A Claude Code skill that clears junk email and junk postal mail for one household in a single pass.

What it does:

1. Finds marketing email from the last 60 days, sorts senders into unsubscribe, ask and keep lists, and unsubscribes from the ones you approve.
2. Reads your USPS Informed Delivery scans to find postal junk: catalogs, credit offers, donation mailers and mail for former residents.
3. Points out free online opt-outs (OptOutPrescreen.com, DMAchoice.org, a company's own form).
4. Builds one-page opt-out letters with `scripts/make_letters.py`, quotes the mailing cost up front, then either hands you PDFs to print or mails them through LetterStream.

## Setup

- A mail connector (Gmail or Outlook) for your inbox.
- USPS Informed Delivery turned on, for the postal half.
- `pip install reportlab pypdf` to build the letters.

## Ground rules

Nothing is sent, paid or signed without your yes. Account sign-ups, terms boxes, signatures and payment stay yours.

Install: `/plugin install stop-spam --marketplace helpful-systems/claude-plugins`

Ask Claude something like "stop my junk mail" or "clear the spam and catalogs we get" to start.

# stop-spam

A Claude plugin that clears junk email and junk postal mail for one household in one pass.

What it does:

1. Finds marketing email from the last 60 days, sorts senders into unsubscribe, ask, keep and spam lists, and unsubscribes from the ones you approve.
2. Reads your USPS Informed Delivery scans to find postal junk: catalogs, credit offers, donation mailers and mail for former residents.
3. Points out free online opt-outs (OptOutPrescreen.com, DMAchoice.org, a company's own form).
4. Builds one-page opt-out letters with `scripts/make_letters.py`, quotes the mailing cost up front, then either hands you PDFs to print or mails them through LetterStream.

## Setup

- A mail connector (Gmail or Outlook) for your inbox.
- USPS Informed Delivery turned on, for the postal half.
- `python3 -m pip install "reportlab>=4,<6" "pypdf>=4,<7"` to build the letters.

## What it reads, sends and fetches

- Reads your mail through your mail connector: marketing mail from the last 60 days and Informed Delivery digests.
- With your yes: opens or POSTs to senders' unsubscribe links, and sends unsubscribe emails from your account where a sender only offers that.
- Visits letterstream.com, optoutprescreen.com, dmachoice.org and companies' own opt-out pages.
- Runs scripts/make_letters.py on your computer. It makes PDFs and sends nothing.
- If you choose LetterStream: uploads one PDF of the letters (your names, your address and the companies' addresses) to your LetterStream account.

Nothing goes anywhere else. No analytics or tracking.

## Ground rules

Nothing is sent, paid or signed without your yes. Account sign-ups, terms boxes, signatures and payment stay yours.

Install:

```
/plugin marketplace add helpful-systems/claude-plugins
/plugin install stop-spam@helpful-systems
```

Ask Claude something like "stop my junk mail" or "clear the spam and catalogs we get" to start.

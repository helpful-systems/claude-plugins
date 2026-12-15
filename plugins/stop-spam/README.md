# stop-spam

A Claude plugin that clears junk email and junk postal mail for one household in one pass.

What it does:

1. Finds marketing email from the last 60 days, sorts senders into unsubscribe, ask, keep and spam lists, and unsubscribes from the ones you approve.
2. Reads your USPS Informed Delivery scans to find postal junk: catalogs, credit offers, donation mailers and mail for former residents.
3. Points out free online opt-outs (OptOutPrescreen.com, DMAchoice.org, a company's own form).
4. Builds one-page opt-out letters (Claude writes a short program from the exact layout in the skill and checks every page), quotes the mailing cost up front, then either hands you PDFs to print or mails them through LetterStream.

## Setup

- A mail connector (Gmail or Outlook) for your inbox.
- USPS Informed Delivery turned on, for the postal half.
- Code execution on, so Claude can build the letters with reportlab and pypdf (it installs them if needed).

## What it reads, sends and fetches

- Reads your mail through your mail connector: marketing mail from the last 60 days and Informed Delivery digests.
- With your yes: opens or POSTs to senders' unsubscribe links, and sends unsubscribe emails from your account where a sender only offers that.
- Visits letterstream.com, optoutprescreen.com, dmachoice.org and companies' own opt-out pages.
- With your yes: fills in companies' own opt-out forms with your names and address.
- Installs reportlab and pypdf from PyPI if they're missing, then writes and runs a short Python program to make the letter PDFs. The program itself sends nothing.
- If you choose LetterStream: signs in through your password manager if you allow it (otherwise you sign in), and uploads one PDF of the letters (your names, your address and the companies' addresses) to your LetterStream account.
- Keeps a plain list of the senders handled, with the date, in your chat or files, so a later check knows what was done.

Nothing goes anywhere else. No analytics or tracking.

## Ground rules

Nothing is sent or signed without your yes. Account sign-ups, terms boxes and signatures stay yours, and you always pay yourself: Claude stops at the payment page, tells you the total and hands it back to you.

Install:

```
/plugin marketplace add helpful-systems/claude-plugins
/plugin install stop-spam@helpful-systems
```

Ask Claude something like "stop my junk mail" or "clear the spam and catalogs we get" to start.

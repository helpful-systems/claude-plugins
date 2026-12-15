# stop-spam

Clears junk email and junk postal mail for one household in one pass.

What it does:

1. Finds marketing email from the last 60 days, sorts senders into unsubscribe, ask, keep and spam lists, and unsubscribes from the ones you approve.
2. Reads your USPS Informed Delivery scans to find postal junk: catalogs, credit offers, donation mailers and mail for former residents.
3. Points out free online opt-outs (OptOutPrescreen, DMAchoice, or a company's own form).
4. Prepares one-page opt-out letters, checks every page, quotes the mailing cost up front, then either hands you PDFs to print or mails them through LetterStream.

## Before you start

- A mail connector (Gmail or Outlook) for your inbox.
- USPS Informed Delivery turned on, for the postal half.
- File creation turned on so Claude can produce the letter PDFs.

## What it reads and sends

- Reads your mail through your mail connector: marketing mail from the last 60 days and Informed Delivery digests.
- With your yes: opens or submits senders' unsubscribe links, and sends unsubscribe emails from your account where a sender only offers that.
- Visits LetterStream, OptOutPrescreen, DMAchoice and companies' own opt-out pages.
- With your yes: fills in companies' own opt-out forms with your names and address.
- Creates the letter PDFs on its own without sending anything out.
- If you choose LetterStream: signs in with your permission (or lets you sign in yourself), and sends one PDF of the letters (your names, your address and the companies' addresses) to your LetterStream account.
- Keeps a plain list of the senders handled, with the date, in your chat or files, so a later check knows what was done.

Nothing goes anywhere else. No analytics or tracking.

## Ground rules

Nothing is sent or signed without your yes. Account sign-ups, terms boxes and signatures stay yours, and you always pay yourself: Claude stops at the payment page, tells you the total and hands it back to you.

Ask Claude something like "stop my junk mail" or "clear the spam and catalogs we get" to start.

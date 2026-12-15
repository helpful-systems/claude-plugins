# Privacy policy

Last updated: December 15, 2026

This policy covers the plugins in this repository, published by helpful systems. It currently covers one plugin, **stop-spam**.

## The short version

helpful systems runs no server and no service for these plugins. We receive nothing: no messages, names, addresses, files, usage data, analytics or tracking. The plugins are instructions that Claude follows on your behalf, using the tools and accounts you connect.

## stop-spam

stop-spam helps clear junk email and junk postal mail for one household. While it works, Claude handles the following on your behalf.

**What it reads**

- Through your mail connector (Gmail or Outlook): marketing email from the last 60 days, and USPS Informed Delivery digests with their scans of incoming mail.
- What you tell it: the names of the people at your address, the address itself, and who signs the letters.

**Where data goes, and only with your yes**

- **Senders' unsubscribe links**: Claude opens or posts to them. Where a sender only offers email, it sends an unsubscribe email from your account.
- **Companies' own opt-out forms**: Claude fills them in with your names and address.
- **LetterStream** (letterstream.com), only if you choose it: Claude uploads one PDF of the opt-out letters, which holds your names, your address and the companies' addresses, to your own LetterStream account. LetterStream handles it under its own privacy policy.
- **pypi.org**: if Claude's code environment lacks the open-source reportlab or pypdf libraries it uses for the letter PDFs, it may fetch them from there. That sends none of your data.

Claude also visits optoutprescreen.com and dmachoice.org to tell you about their opt-outs. You fill in those sites yourself.

**What it keeps**

- The letter PDFs, in a folder on your computer or in your chat.
- A plain list of the senders it handled, with the date, in your chat or files, so a later check knows what was done.

You can delete either at any time.

**What it never does**

- It never asks for a Social Security number, card number or password.
- It never pays. You always pay on LetterStream's own payment page yourself.
- It never sends your details anywhere other than the places listed above.

## Other parties

Your use of Claude is covered by Anthropic's terms and privacy policy. Your mail connector, LetterStream, and the companies you opt out from each handle data under their own policies.

## Changes and contact

Changes to this policy are made in this file, and its history is public in this repository. Questions go to [GitHub issues](https://github.com/helpful-systems/claude-plugins/issues).

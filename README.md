# Bank Transactions Categoriser

# Narration Categoriser

A small browser tool that reads bank and UPI narrations and suggests a spending category for each one. It shows which signal decided the category and flags when signals disagree.

**Live demo:** https://deepanshi1003.github.io/transaction-categoriser/

**PRD:** https://drive.google.com/file/d/1yYDhdM2fxqoi9lRnmccGqtpw6Vg2WOGg/view?usp=sharing

![Screenshot](Screenshot%202026-12-22%20150250.png)
## The problem

My Paytm statement filed a ₹33 Uber ride under Shopping. Other Uber rides that month were under Travel. The merchant name said Uber, but the UPI handle started with "amzn". My guess is that the handle outweighed the merchant name. I cannot see Paytm's logic, so this is a hypothesis.

When signals disagree, users cannot tell why a payment landed where it did. This tool makes that decision visible.

## How it decides

Signals are ranked from strongest to weakest:

1. Merchant name (a list of about 120 brands)
2. Transaction type (ATM, EMI, NEFT, IMPS)
3. Person-like name (means a transfer)
4. Narration keywords
5. UPI handle

Refund words force "Uncategorised". When signals disagree, the higher one wins and a conflict flag shows. Confidence is High, Medium, or Low.

## How to use it

- Paste narrations, one per line.
- Or upload a CSV or a text based PDF statement.
- Everything runs in your browser. Nothing is uploaded or stored.
- Please do not use a real statement on a shared device.

## Limits

- It is a rules demo. About 120 brands means many real merchants come out as Uncategorised.
- PDFs must have selectable text. Scanned or password protected PDFs do not work.
- PDF row detection is generic. Some bank layouts may merge or split rows, or pull in headers and footers.
- A capitalised two or three word name with no brand match is read as a person, so some brands will be wrong.
- It reads narrations only. It does not read amounts or balances.
- The 26 test cases are made up. They are a demo, not an accuracy figure.

## How I built it

Built with AI tools (Claude). The PRD, rules, and test cases are in this repo and the PRD link above.

[Add 2 or 3 lines in your own words: what the AI got wrong, what you changed, and which rows failed on your own statement.]

## Data

All narrations in the tests are made up. No employer or client data or logic is used.

# New User Account Generator
**[Try the live demo](https://hummel51.github.io/account-generator/)**

A browser-based tool that turns customer account onboarding into a guided,
one-screen workflow: generate a secure password, send a branded welcome email,
and copy the account details for entry into an admin portal.

> This is a portfolio version. It uses a fictional company ("Brightline") and
> placeholder addresses. The original was built for and used by a real support team.

## Problem
Setting up a new customer account meant several manual steps: making up a
password that met complexity rules, writing a welcome email by hand, copying
details between systems, and doing it all again for every person. It was
slow, inconsistent, and easy to make typos.

## What it does
- **Generates secure passwords:** 14 fully random characters that always meet
  complexity rules, with look-alike characters (0/O, 1/l/I) left out so
  customers can type them from an email
- **Live complexity checklist:** if a custom password is typed in, the
  checklist updates as you type
- **Welcome email in one click:** opens a pre-filled email (recipient, Cc,
  subject, credentials) or copies a branded HTML version to paste in
- **Batch mode:** paste a list of email addresses, generate all passwords at
  once, and send each welcome email from its own row
- **Structured export:** copies each account's details as JSON for pasting
  into an admin portal or import form
- **Reusable for any organization:** company name, links, support contact,
  and brand color all live in one `CONFIG` block at the top of the script

## The security redesign
The first version worked, and the team used it daily. But reviewing it later,
I found three real problems:

1. **Predictable passwords.** Passwords were built from the customer's
   initials, a fixed word, and the current year, plus 3 random characters.
   Anyone who knew a customer's name could guess 11 of the 14 characters,
   leaving only about 23,000 possibilities. A computer can try that many in
   seconds.
2. **Stored passwords with an exposed key.** Every password was saved to a
   shared spreadsheet so support could look it up later. The access key for
   that spreadsheet sat inside the HTML file, so anyone with a copy of the
   file could read every customer's password.
3. **Code injection risk.** Names and emails were inserted into the page as
   raw HTML, so text typed into a field could run as code.

**What I changed in version 2:**
- Passwords are now fully random, using the browser's secure random generator
  (with rejection sampling to avoid statistical bias). Nothing is based on
  the customer's name or the date.
- I confirmed with the team that looking up old passwords was no longer
  needed, then **removed password storage completely**, along with the
  spreadsheet connection and the embedded key. The safest data is data you
  don't keep.
- All user-entered values are escaped before going into HTML.
- The welcome email now recommends that customers change their password
  after first login.

The lesson: a tool that works isn't finished until it's also safe. Reviewing
my own work with fresh eyes caught problems that daily use never revealed.

## Results
- Account setup time: about **X minutes → Y minutes** per customer
- Used by **N** people on the support team
- Zero customer passwords stored after the redesign

## How to use it
Download `index.html` and open it in any modern browser (Chrome recommended).
No installation or server needed; everything runs locally in the browser.

To adapt it for your own organization, edit the `CONFIG` block at the top of
the script.

## Built with
HTML, CSS and plain JavaScript, using the Web Crypto API for random
generation and the Clipboard API for rich-text copying. Built with help from
AI as a self-initiated process improvement.

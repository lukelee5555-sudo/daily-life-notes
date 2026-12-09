---
title: "Reading a Link Before You Tap It"
date: 2026-12-09
summary: "The part of a web address that decides where you actually go, and the three messages where a fake link lands most often."
tags: security,phishing,habits
---
A link arrives while you are between two things: a parcel notification, a bank notice, a message from a name you almost recognize. The tap takes half a second, and everything that follows — the login page, the card form, the "confirm your address" screen — is decided by whether that half second was spent reading the address bar.

This is not about being clever. Scam links survive because they are built to be looked at quickly: a real brand name somewhere in the string, a padlock icon, a familiar page layout that loads instantly. You do not need security software to catch most of them — only to know which part of a web address decides where you go.

## The part of the URL that matters

A web address reads right to left in terms of authority. Take this shape:

`https://login.yourbank.example-secure.top/verify`

Your eyes land on "yourbank," which is why it is there. But the part that determines the destination is the piece immediately before the first single slash: `example-secure.top`. Everything to the left of it — `login.yourbank.` — is a subdomain, a label the owner of `example-secure.top` is free to invent. Anyone who registers a cheap domain can put any brand name in front of it.

So the habit is one question: what is the last part before the first slash, and do I recognize that exact string as the company's own domain? Not "does the brand appear." Only: is the string before the slash the domain I already know. If a bank's mail always sends you to `bankname.co.kr`, then `bankname.co.kr.security-check.info` is somebody else's site with a convincing prefix.

## Padlocks prove less than people think

The padlock means the connection to that site is encrypted. It says nothing about who owns the site. Certificates are free and automated now, so a scam page gets the same padlock as a bank. Treat it as "nobody between me and this page," never as "this page is legitimate." A copied login screen takes minutes to make; what you are checking is the address, not the design.

## Where the tricks get subtle

**Lookalike characters.** Some letters and digits render almost identically: lowercase L and capital I, zero and the letter O, a Cyrillic "а" and a Latin "a." An address using one of these in place of a letter in a real domain resolves to a completely different site. Browsers display internationalized domains in a converted form, sometimes starting with `xn--`, which is a useful warning sign on a site claiming to be a familiar brand.

**Shortened and redirected links.** A short link hides its destination until it is followed, which is the entire point. If a message about money, delivery, or an account arrives as a bare short link, do not resolve it to see where it goes. Go to the service directly and check whether the notice exists inside the account.

## The three places this lands most often

**Parcels.** A message claiming a failed attempt, an unpaid customs fee, or an address problem, with a link to reschedule. Real carriers send these, which is exactly why the fake version works. Open the carrier's own app, enter the tracking number from the original order, and see whether anything is actually pending.

**Accounts and cards.** A notice that a payment was blocked, a card was suspended, or a password expires today. Urgency plus a link plus a form asking for a password, card number, or one-time code. No legitimate service needs your password or an SMS code typed into a page it reached you through. If the page asks, close it.

**Refunds.** A message saying you are owed money, with a form asking for account details to send it. Money coming to you does not require authenticating into anything.

## What to do instead of tapping

- Open the service's app or type its address yourself. This costs a few seconds and defeats nearly every link-based scam, because you arrive at the real domain without trusting the message.
- If you must follow a link, read the domain before the first slash and stop if it is not one you already know.
- Never enter a password or a one-time code on a page you reached from a message. Sign in from the app instead.
- Check the sender's actual address, not the display name. Display names are free text; the domain after the @ is what identifies the sender.
- If something feels off after you have already tapped, close the tab, and if you entered credentials, change that password from the service's own app and sign out other sessions.
- Report it. Korea's Internet & Security Agency takes phishing and smishing reports.

## The half second, spent differently

None of this requires vigilance all day. It requires one reflex in one place: when a link arrives unsolicited and asks you to act on money, delivery, or an account, do not tap it first. Open the app you already trust and look for the problem there. Most of the time there is no problem — and when there is, you have handled it without ever seeing the fake page.

The convenience of a link is real. So is the fact that the link is the only part of the message an attacker fully controls.

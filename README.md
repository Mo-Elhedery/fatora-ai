# FatoraAI

Turns a pasted Messenger order into a printed invoice and a ready Excel sheet, with nobody retyping anything.

`PHP` · `MySQL` · `WhatsApp` · `AI parsing`

> This repository documents the system. The source code, the database and the client's data stay private and are not published here.

## The problem

Facebook sellers take orders in Messenger, and the agent copies each order into a WhatsApp group. From there two employees retype 50 to 200 invoices a day into Word, and then type the same numbers again into Excel.

Every invoice existed twice, in two files, typed by hand. The invoice and the sheet drifted apart the first time anyone corrected one of them, and the business paid two salaries for work that was only copying.

## How it works

1. **The order arrives on Messenger.** A customer writes what they want in a normal message. Nothing changes on the seller's side.
2. **The agent pastes it into the site.** The order text goes into the site, and that paste is the whole handover. There is no WhatsApp group in the middle: that group is what this replaces.
3. **The site parses the text into invoice lines.** Items, quantities and prices come out as structured lines, checked against the product list in the database.
4. **The invoice prints and the sheet is written.** One record produces the printed invoice and the Excel row, so the two can never disagree.

## What it does

- Reads a pasted order and turns it into invoice lines
- Prints the invoice without opening Word
- Built for up to 1,000 invoices a day
- Writes the Excel sheet from the same record
- Keeps products, prices and invoice numbers in one place
- Pushes each new invoice to a WhatsApp group, so the team sees orders as they arrive
- Keeps every invoice in MySQL, searchable later
- Works from any device, phone or laptop, with no app to install

## Before and after

| Before | After |
| --- | --- |
| 2 employees retyping invoices all day | 1000 invoices printed in 5 minutes |
| 50-200 a day typed into Word, then again into Excel | No retyping: the order text is the input |
| 36,000 EGP a year in salaries for that copying | 10,000 EGP a year in salaries, the rest saved |
| 2 copies of the same numbers, drifting apart | 1 database, so the invoice and the sheet cannot disagree |

## Stack

- **PHP** for the application and the invoice output
- **MySQL** as the single record behind both the invoice and the sheet
- **WhatsApp** as the input channel the agent already uses
- **AI parsing** to turn a free-text order message into structured invoice lines

## Screenshots

![The paste box and filters](screenshots/app-top.png)

The paste box and the filters at the top of the app.

![Saved invoices](screenshots/saved-invoices.png)

Saved invoices, with print, export, barcode and delete.

![Statistics](screenshots/statistics.png)

Statistics: order counts per day.

<table>
<tr>
<td><img src="screenshots/phone-paste.png" alt="Pasting an order on a phone" width="240"></td>
<td><img src="screenshots/phone-statistics.png" alt="Statistics on a phone" width="240"></td>
</tr>
</table>

The same app on a phone and on a laptop.

Customer names and the ends of phone numbers are masked in these screenshots because they are real customers. The app itself is not publicly reachable: it sits behind a password.

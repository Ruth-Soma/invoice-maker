# Invoice Maker

A free invoice and receipt maker that runs in your browser. It's one HTML file: no install, no account, no server. Answer a few questions in a chat and get a clean A4 invoice you can save as a PDF.

![Invoice Maker: chat on the left, invoice on the right](docs/invoice.png)

**Use it online: https://ruth-soma.github.io/invoice-maker/**

## Quick start

1. Open the [online version](https://ruth-soma.github.io/invoice-maker/), or download [`index.html`](index.html) to use it offline.
2. Open it in Chrome, Edge, Safari or Firefox.
3. Answer the questions: your business, the client, the items, discount, VAT and shipping.
4. Click **Download PDF**, then pick **Save as PDF** in the print window.

The next time you open it, pick your business from the list and choose **Yes, use these**. Your logo, address and bank details fill in by themselves.

## Features

- **Chat or form.** The chat asks one question at a time. The **Edit** tab shows every field at once for quick changes.
- **Remembers your businesses and clients.** Save as many businesses as you run, each with its own logo, details and invoice numbers (e.g. `KB-2026-001`, `KB-2026-002`).
- **Logo choices.** Show the logo and name, the logo only, or the name only.
- **Several bank accounts.** Add as many as you like and choose which ones each invoice shows. They appear under a clear **Pay only to:** heading.
- **Discount, VAT and shipping.** Discounts can be an amount or a percent.
- **Easy amounts.** Type `450,000`, `450k`, `₦450,000` or `1.2m`. One-line items work too: `Logo design, 2, 50,000`.
- **Deposits and part payments.** Record each payment as it comes in. The invoice shows the balance due and a **PART PAID** stamp.
- **Receipts.** Every payment gets its own receipt, numbered `RCT-KB-2026-001`, `RCT-KB-2026-001-2` and so on. A deposit receipt shows the balance still due and where to pay it.
- **Saved invoices.** Search them, filter by Unpaid or Paid, see what's still owed, spot overdue invoices, and mark them paid in one click.
- **Backup.** Export all your data to a JSON file, and import it on another computer.

![A deposit receipt](docs/receipt.png)

## Where your data lives

Everything is saved in your browser's local storage on your computer, including when you use the online version. Nothing is uploaded anywhere.

The online version and a downloaded copy keep separate data. To move your businesses and invoices between them, use **Export backup** in one and **Import backup** in the other.

That means:

- Use the same browser each time, or your saved businesses won't be there.
- Clearing your browser's site data clears your invoices. Use **Edit → Backup → Export backup** now and then.

## Tips

- **Cmd/Ctrl + P** downloads whatever is on screen (invoice or receipt).
- Click the logo spot on the invoice to add or change your logo.
- Defaults lean towards Nigeria (NGN, 7.5% VAT, local banks), but any currency code works: USD, GBP, EUR, GHS, KES and more.

## License

[MIT](LICENSE)

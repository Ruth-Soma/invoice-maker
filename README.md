# Invoice Maker

A free invoice, quotation and receipt maker that runs in your browser, on a computer or a phone. No install, no account, no server. Answer a few questions in a chat, then download a clean A4 PDF or send it on WhatsApp.

![Invoice Maker: chat on the left, invoice on the right](docs/invoice.png)

**Use it online: https://ruth-soma.github.io/invoice-maker/**

## Quick start

1. Open the [online version](https://ruth-soma.github.io/invoice-maker/), or download this repo to use it offline.
2. Choose what you're making: **Invoice**, **Proforma invoice** or **Quotation**.
3. Answer the questions: your business, the client, the items, discount, VAT and shipping.
4. Tap **Download PDF** to save the file, or **WhatsApp** to send it.

The next time you open it, pick your business from the list and choose **Yes, use these**. Your logo, address and bank details fill in by themselves.

## Features

- **Chat or form.** The chat asks one question at a time. The **Edit** tab shows every field at once for quick changes.
- **Works on phones.** On a phone, Chat, Edit and Preview each get the full screen.
- **Real PDF downloads.** One tap saves an A4 PDF named after the document, e.g. `KB-2026-001 Chioma Events.pdf`.
- **Send on WhatsApp.**
  - On a phone, the share sheet opens with the PDF attached, so you just pick WhatsApp.
  - On a computer, the PDF downloads and WhatsApp opens with a ready-made message: amount, due date and where to pay. If you saved the client's WhatsApp number, it opens their chat directly.
- **Quotations and proforma invoices,** each with its own numbering (`QT-KB-2026-001`, `PF-KB-2026-001`).
  - Quotations end with "Accepted by / Signature / Date" lines.
  - **Convert to invoice** turns either one into an invoice in one tap.
- **Remembers your businesses and clients.** Save as many businesses as you run, each with its own logo, details and invoice numbers (`KB-2026-001`, `KB-2026-002`).
- **Logo choices.** Show the logo and name, the logo only, or the name only.
- **Several bank accounts.** Add as many as you like and choose which ones each invoice shows. They appear under a clear **Pay only to:** heading.
- **Discount, VAT and shipping.** Discounts can be an amount or a percent.
- **Easy amounts.** Type `450,000`, `450k`, `₦450,000` or `1.2m`. One-line items work too: `Logo design, 2, 50,000`.
- **Deposits and part payments.** Record each payment as it comes in. The invoice shows the balance due and a **PART PAID** stamp.
- **Receipts.** Every payment gets its own receipt, numbered `RCT-KB-2026-001`, `RCT-KB-2026-001-2` and so on. A deposit receipt shows the balance still due and where to pay it.
- **Saved documents.**
  - Search them and filter by Unpaid, Paid or Quotes.
  - See what's still owed and spot overdue invoices.
  - Mark invoices paid in one click.
- **Backup.** Export all your data to a JSON file, and import it on another computer.

<p>
  <img src="docs/receipt.png" alt="A deposit receipt" width="560">
  <img src="docs/phone.png" alt="Preview on a phone, with WhatsApp and Download PDF buttons" width="260">
</p>

## Where your data lives

Everything is saved in your browser's local storage on your device, including when you use the online version. Nothing is uploaded anywhere.

That means:

- Use the same browser each time, or your saved businesses won't be there.
- Clearing your browser's site data clears your invoices. Use **Edit → Backup → Export backup** now and then.

The online version and a downloaded copy keep separate data. To move your businesses and invoices between them, use **Export backup** in one and **Import backup** in the other.

## Running it offline

Download or clone the repo and open `index.html`. The `vendor` folder holds the two libraries that make PDFs: [html2canvas](https://github.com/niklasvh/html2canvas) and [jsPDF](https://github.com/parallax/jsPDF), both MIT-licensed.

If you copy `index.html` on its own, it loads those libraries from a CDN when you download your first PDF. Without internet, it falls back to your browser's print window.

## Tips

- **Cmd/Ctrl + P** opens the print window, if you'd rather print on paper.
- Click the logo spot on the invoice to add or change your logo.
- Defaults lean towards Nigeria (NGN, 7.5% VAT, local banks, WhatsApp numbers like `0803 123 4567`), but any currency code works: USD, GBP, EUR, GHS, KES and more.

## License

[MIT](LICENSE)

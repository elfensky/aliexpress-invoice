# AliExpress Invoice

[![Install userscript with Violentmonkey](docs/install.svg)](https://raw.githubusercontent.com/elfensky/aliexpress-invoice/main/aliexpress-invoice.user.js)

A userscript for Violentmonkey. It adds a **Generate invoice** button to your AliExpress orders and prints each order as a purchase receipt in PDF form.

AliExpress has a receipt page for every order. That page omits the VAT amount, has no buyer or seller block, and its Download button saves an image. This script reads the same order data and formats it as a document. It shows the buyer with VAT number, the seller, the items, every amount AliExpress reports, and the VAT included in the total.

## What it looks like

| Final result | Settings |
|---|---|
| ![Receipt in AliExpress style with logo, buyer, seller, items, totals and the VAT line](docs/receipt-sample.png) | ![Dialog with company name, VAT number, address and extra lines](docs/settings-dialog.png) |
| **Orders list** | **Order page** |
| ![Generate invoice button and gear in an order card](docs/orders-list.png) | ![Generate invoice button and gear next to the order status buttons](docs/order-detail.png) |

The receipt and the dialog use sample data. The orders list and the order page are from the live site on 2026-11-02, with personal data blacked out.

## Install

1. Install [Violentmonkey](https://violentmonkey.github.io/get-it/), an open-source userscript manager. If Chrome or Edge asks, allow user scripts in the details of the extension.
2. Click the **Install** button at the top of this page. The extension opens its install screen.
3. Open or reload your [AliExpress orders](https://www.aliexpress.com/p/order/index.html).

Updates arrive through the script's `@updateURL`. You do not have to reinstall.

**Moving from Tampermonkey:** disable the script there before you install it in Violentmonkey. Your buyer details stay, because the browser stores them for `aliexpress.com`.

## Use

1. Click **Generate invoice** on an order. The receipt opens in a new tab and the print dialog appears.
2. Choose **Save as PDF**. The file is named `aliexpress-<order id>.pdf`.

If the receipt tab does not open, allow pop-ups for `aliexpress.com`.

### Buyer details

By default the receipt uses the delivery address of the order. If the contact name holds a VAT number, the script moves it to its own line. `ACME BV BE0123456789` becomes the name `ACME BV` and the line `VAT BE0123456789`.

To change the buyer block, click the ⚙ gear next to any Generate invoice button. The dialog shows the values of that order in grey. Each field works on its own:

- Type a value to print it on every receipt in place of the order's value. Use **Extra lines** for an email address, IBAN or purchase order reference.
- Leave a field empty to print each order's own value.
- Tick **Leave off** to keep that line off the receipt, for example the phone number.

The browser stores these settings for aliexpress.com. **Use delivery address** clears them.

## How it works

The order pages load AliExpress' own request client, `lib.mtop`. The script calls the receipt endpoint `mtop.global.finance.taxation.invoice.queryOrderReceiptInfo` through that client, so it never handles tokens or signatures. It renders the response as HTML with print styles and calls `window.print()`. There are no dependencies and no build step.

The receipt shows only what AliExpress reports. It is a purchase receipt generated from order data, not an invoice issued by the seller.

## Development

```sh
node --test   # checks the buyer rules, receipt rendering and the dialog markup
```

To try a change without reinstalling, set `AUTO_PRINT` to `false` and paste the script into the DevTools console on an orders page. The print dialog then stays closed and you can inspect the receipt tab.

## License

MIT

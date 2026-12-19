![Vishant Payments](docs/showcase/banner.jpg)

# Vishant Payments

A self-hosted UPI tip jar for my projects. Visitors choose an amount, pay in their UPI app and come back to see whether the transfer was confirmed.

[☕ Buy me a coffee](https://payments.vishant.me/) — Powered by my own self-hosted UPI payment verification system. · [Try the offline demo](#try-the-offline-demo) · [My portfolio](https://vishant.me/portfolio/)

> The live site accepts real tips. The demo below uses fictional orders and works without a network connection.

![A café window overlooking Mount Fuji beside the ₹50, ₹100, ₹150 and Custom options, with ₹100 selected](docs/showcase/screen.jpg)

## Why does a ₹100 coffee cost ₹100.42?

Imagine two people choose ₹100 at the same time. A receipt for ₹100 comes in. Which person should see a confirmation?

I built the checkout to add **1–99 paise** to the selected amount and show the exact total before payment. In this example, one visitor sees ₹100.17 and the other sees ₹100.42. Those extra paise help distinguish the orders without asking either visitor to copy a transaction reference.

The amount is a clue. Confirmation still depends on a receipt the service can verify.

## Try the offline demo

![An example receipt for ₹100.42 confirms order B while order A remains pending](docs/showcase/matching.png)

[Download the showcase ZIP](https://github.com/vishant-kataria/vishant-payments-showcase/archive/refs/heads/main.zip), extract it and open **demo/index.html** in a browser. Keep the demo folder together so the fonts and artwork load offline. [View the demo source](demo/index.html).

| Try this | What happens |
| --- | --- |
| Select ₹100.42 | Order B turns green. A stays pending. |
| Select ₹100.42 again | The same receipt is recognised and ignored. |
| Select ₹100.00 | Neither total matches. The receipt needs review. |
| Select ₹100.17 | Order A is confirmed. Reset to start over. |

I wrote this small simulation specifically for the showcase. It illustrates the decisions using fixed examples in memory. It has no UPI integration, inbox access or connection to the live service.

## From the coffee page to confirmation

**Choose a tip.** Choose ₹50, ₹100, ₹150 or **Custom**. Select **Email me a receipt** if you want a confirmation, then choose **Continue to UPI**. Each coffee is a one-time tip.

**Review and pay.** Check the recipient and exact total. On a computer, scan the QR with a phone. On a single device, download the QR and open it from the gallery in a compatible UPI app.

**Return to the checkout.** The visitor can check the result without entering a UTR or connecting an email account. An optional email address is used for a one-time receipt after confirmation.

## What runs behind the page

~~~mermaid
flowchart TD
  Visitor[Visitor] -->|Chooses a tip| Checkout[Node.js checkout]
  Checkout -->|Creates pending order| DB[(Neon PostgreSQL)]
  Inbox[Creator's payment receipts] -->|Read only| Worker[Receipt worker]
  Worker -->|Records match or flags for review| DB
  DB -->|Stored status| Checkout
  Checkout -->|Confirmation or pending status| Visitor
~~~

I run the checkout and receipt worker on Microsoft Azure, with Cloudflare Tunnel routing web traffic. The worker reads incoming FamApp receipts from my inbox. Keeping that work separate lets visitors close the tab while verification continues.

| Failure case | Design decision |
| --- | --- |
| A browser refreshes during checkout | The order lives in PostgreSQL. Reopening the checkout retrieves its current status. |
| A receipt arrives twice | Unique transaction references prevent duplicate records. |
| A receipt cannot be confidently assigned | Leave it for review. A browser action alone cannot mark an order paid. |

## If a payment is still pending

If you already sent the money, **do not pay again**. Reopen your checkout link and use the support option on the [live site](https://payments.vishant.me/). Keep checkout links, QR codes, transaction references and personal details out of public issues.

This repository contains the public interface preview, engineering notes and offline example. Production code, configuration and customer records stay private.

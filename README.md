![Vishant Payments](docs/showcase/banner.jpg)

# Vishant Payments

[Browse the coffee menu](https://payments.vishant.me/) · [Portfolio](https://vishant.me/portfolio/) · [Vishant OS](https://github.com/vishant-kataria/vishant-os)

I wanted visitors to be able to support my work by buying me a coffee. Choosing a drink is the easy part. The more interesting problem is deciding when a checkout can safely say that a payment arrived.

![Coffee menu with drink choices and an order summary](docs/showcase/screen.jpg)

The live menu accepts real payments. You can explore the interface here without starting a transaction.

## How a checkout works

1. **Choose a drink.** The menu shows the selection and total before checkout.
2. **Start a payment.** The service records a pending order. The visitor completes the transfer in their UPI app.
3. **Match the receipt.** A separate worker checks incoming receipts against pending payments. The browser can request an update, but it cannot declare an order paid.
4. **Show the result.** The checkout reads the recorded payment status. Receipts that cannot be matched reliably stay available for review.

```mermaid
flowchart LR
  Menu[Coffee menu] --> Checkout[Checkout service]
  Checkout --> DB[(PostgreSQL)]
  Receipt[Incoming receipt] --> Worker[Receipt worker]
  Worker --> DB
  DB --> Status[Order status]
  Status --> Menu
```

## Engineering decisions

| Situation | Design choice |
| --- | --- |
| A visitor refreshes the page | Store payment state on the server so the browser can retrieve it again. |
| The same receipt arrives twice | Use unique transaction references to prevent duplicate records. |
| A receipt has no clear match | Keep it for review instead of assigning it to an uncertain order. |

The checkout and worker run on Azure. Cloudflare routes traffic to the service, and Neon PostgreSQL stores order and receipt state.

## About this repository

This public case study contains the interface preview and a high-level system diagram. The implementation, customer records and operational configuration remain private. Please keep payment references and personal details out of public issues.

<p align="center">
  <img src="./desk-banner.svg" alt="Desk Management Systems" width="560"/>
</p>

<p align="center">
  <b>A family of connected products for printing, retail and the money between them.</b><br/>
  <sub>Production software · Self-service kiosks · Investor-funded stock · Delivery · One shared identity and wallet</sub>
</p>

---

We build the software a modern print and retail business runs on: what staff use on the shop floor,
what customers use on their phones and at the kiosk, and the shared services underneath that connect them.
Every product is ours end to end, from the database to the printer.

## Our products

### 🏭 Desk Management — print production
The operating system for a print and polygraphy shop. Orders, production stages, cash and HR,
on Windows, Android and iOS, with live updates everywhere.
Comes with a pre-press engine that imposes every binding type automatically and prepares
customer PDFs with AI, plus Linux **print agents** that drive the printers on the floor.

### 🖨️ Desk Kiosk — self-service printing
Walk up, upload, pay, print. A customer app for documents and payment by wallet, card,
Apple Pay or Google Pay, a manager dashboard, and Raspberry Pi controllers that run the kiosk printers.

### 📈 Desk Invest — investor-funded stock
Investors fund a shop's supply request, the goods arrive, and each sale is split between investor and shop.
Includes a web portal for shop owners, investors and suppliers, a point-of-sale system and a mobile app.

### 🚚 Desk Delivery — logistics
An event-driven courier service: jobs go into a pool, couriers claim them, and each hand-off is tracked
until the parcel reaches the customer.

### 🔐 Central Hub — the shared layer
One account, one wallet across every product: single sign-on, a double-entry ledger, wallets,
loyalty and rewards, and an admin portal over all of it.

## How it fits together

        Customers                              Staff
  Kiosk app · Customer app · Web        Desk Management · Admin portal
              │                                    │
              └──────────────┬─────────────────────┘
                             ▼
     Desk Management · Desk Kiosk · Desk Invest · Desk Delivery
                             │
                             ▼
       Central Hub — sign-on · ledger · wallets · loyalty
                             │
                             ▼
          Print agents · kiosk controllers · printers

## Principles

- **One customer, one account.** Sign in once and use the same wallet everywhere.
- **Live, not refreshed.** Screens update the moment something changes.
- **Automate the routine, keep people on decisions.** Imposition, print routing and customer messages run on their own; people approve.
- **Own the whole stack.** Our services, our data, and our hardware integrations.

### Tech stack

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

<p align="center"><sub>Made in Azerbaijan 🇦🇿</sub></p>


# GiftAhead 🎁 — Idea Submission

### Making Group Gifting Simple, Wherever Everyone Lives

## 1. The Idea

GiftAhead is a **group-gifting coordinator for families and friends who live in different cities or countries**.

One person (the **organizer**) creates an occasion — a birthday, Christmas, Mother's Day, wedding, or new baby celebration — adds a shared wishlist of real products with prices and links, and shares one invitation link.

Everyone opens that link, sees what is still available, and can either **claim an item** so nobody buys it twice or **join a group gift** by contributing their share through Stripe Checkout.

The shared page displays live funding progress. Once a gift is fully funded, the organizer purchases it and marks it as purchased. Every participant can see the updated status.

### Our Key Differentiator

> **A wishlist where every item can be claimed exactly once, while expensive gifts can be split among multiple people using real card payments.**

Traditional wishlist platforms help people discover what someone wants and avoid duplicate purchases. However, coordinating contributions toward an expensive gift often still requires group chats, payment screenshots, and spreadsheets.

GiftAhead combines two simple actions:

- **Claim:** One participant reserves an individual gift.
- **Split:** Multiple participants contribute toward one shared gift.

The platform tracks both actions in one place, making group gifting transparent and easy to coordinate.

---

## 2. The Problem

Families and friends often struggle to coordinate gifts when they live in different locations.

### The Main Challenges

| Problem | Who experiences it |
|---|---|
| Duplicate purchases | Family members and friends |
| Expensive gifts are difficult to split | Groups of friends and extended families |
| Someone has to pay upfront and collect money later | The gift organizer |
| People don't know what has already been purchased | Everyone participating |
| Coordinating across different locations is difficult | Families living in different cities or countries |
| Last-minute gifting leads to rushed decisions | Gift givers |

### Our Solution

| Problem | GiftAhead Solution |
|---|---|
| Duplicate purchases | One-time gift claiming |
| Expensive gifts | Shared group contributions |
| Collecting money manually | Stripe-powered Checkout |
| Lack of transparency | Live funding progress |
| Coordination difficulties | One shared invitation link |
| Unclaimed gifts | Shared wishlist showing availability |
| Unclear purchase status | Visible gift status updates |
| Forgotten occasions | Scheduled email reminders |

---

## 3. A Real-World User Story

**Meet Dana, 34, from Columbus, Ohio.**

Dana's mother, Ruth, is turning 70 in March and lives in Tucson, Arizona. Dana's brother Marcus lives in Seattle, while her sister Priya lives in Austin.

Ruth has mentioned that the standing mixer she received for her wedding years ago has finally stopped working.

Dana decides to organize a group gift.

She opens GiftAhead, creates an occasion called **"Ruth's 70th Birthday — March 14"**, and adds a KitchenAid Artisan Stand Mixer worth $449.95 to the wishlist. She also adds an apron and a cookbook as smaller gift options.

She shares one invitation link with the family.

- **Marcus** opens the link and contributes $150 toward the mixer using Stripe Checkout. The progress updates to $150 of $449.95.
- **Priya** sees the updated progress and contributes the remaining $299.95. The mixer is now fully funded.
- **Aunt Carol** opens the same link and claims the cookbook, ensuring nobody else purchases it.
- **Dana** receives a notification that the mixer is fully funded. She purchases it from the retailer and marks it as Purchased on GiftAhead.

Everyone can see the updated gift status.

Two weeks before the birthday, participants who haven't acted receive a reminder about the upcoming occasion and the remaining unclaimed gifts.

**The result:** A family spread across different states successfully coordinates a meaningful gift without manually collecting money or worrying about duplicate purchases.

---

## 4. Core MVP Features

The initial version focuses on nine essential features.

| # | Feature | Description |
|---|---|---|
| 1 | Accounts | Email and password authentication with secure sessions. |
| 2 | Occasions | Create and manage occasions with a title, recipient, date, and optional note. |
| 3 | Wishlist Items | Add products with names, prices, product URLs, and optional images. |
| 4 | Invitation Links | Generate unique links that allow participants to access an occasion. |
| 5 | Gift Claiming | Allow one participant to reserve an individual gift. |
| 6 | Group Contributions | Allow multiple participants to contribute toward a shared gift through Stripe Checkout. |
| 7 | Progress Tracking | Display funded amounts and remaining balances for each group gift. |
| 8 | Purchase Completion | Let organizers mark gifts as purchased and share updates. |
| 9 | Email Reminders | Send scheduled reminders before upcoming occasions. |

### Gift Status Lifecycle

Each gift follows a simple status lifecycle:

`Open → Funded → Purchased → Delivered`

The shared occasion page displays the current status so everyone stays informed.

---

## 5. Stripe Integration

Stripe powers GiftAhead's payment experience, connected-account infrastructure, and payment tracking.

We plan to integrate four major Stripe capabilities.

### 5.1 Stripe Checkout

Stripe Checkout provides hosted payment pages for participants contributing toward group gifts.

**Implementation:**

- One Checkout Session per contribution.
- `mode=payment`.
- Dynamic payment methods.
- Support for cards and eligible digital wallets.
- `client_reference_id` and metadata to associate payments with occasions, items, and participants.

Each contribution is tracked independently.

### 5.2 Stripe Connect — Express

Stripe Connect supports organizer onboarding and connected-account payment management.

**Implementation:**

- Create connected accounts using Accounts v2.
- Request the required merchant and card payment configuration.
- Use Stripe-hosted onboarding through Account Links.
- Use the Express Dashboard for organizer payment management.
- Use direct charges for contributions associated with organizers.
- Collect an application fee for GiftAhead's platform revenue.

This integrates payment infrastructure directly into the group-gifting experience.

### 5.3 Stripe Webhooks

Webhooks synchronize successful payments and refunds with GiftAhead's database.

**Events handled:**

| Webhook Event | Purpose |
|---|---|
| `checkout.session.completed` | Process completed Checkout Sessions. |
| `checkout.session.async_payment_succeeded` | Process successful asynchronous payments. |
| `checkout.session.async_payment_failed` | Handle unsuccessful asynchronous payments. |
| `charge.refunded` | Update contribution and funding records after refunds. |
| `refund.failed` | Notify organizers when a refund fails. |

Webhook processing will include signature verification and idempotency to prevent duplicate payment processing.

**The visible result:** When a participant successfully contributes, the shared wishlist automatically updates its funding progress.

### 5.4 Stripe Refunds API

The Refunds API supports full and partial refunds for contributions.

**Implementation:**

- Refund a specific contribution.
- Support partial refunds.
- Return funds to the original payment method.
- Update funding totals after confirmed refund events.
- Notify organizers about unsuccessful refunds.

---

## 6. Payment Experience

GiftAhead's payment flow is designed around individual contributions toward specific gifts.

1. The organizer creates an occasion and adds wishlist items.
2. The organizer completes connected-account onboarding.
3. A participant opens the invitation link.
4. The participant selects a group gift and enters a contribution amount.
5. GiftAhead creates a Stripe Checkout Session.
6. The participant completes payment.
7. Stripe sends the corresponding webhook event.
8. GiftAhead records the successful contribution and recalculates funding progress.
9. Once the target is reached, the item changes to Funded.
10. The organizer purchases the gift and updates its status.

The organizer manages the actual purchase from the retailer.

---

## 7. Revenue Model

GiftAhead will initially explore two pricing options:

| Plan | Price | Description |
|---|---:|---|
| Pay per occasion | $4.99 | One-time payment for creating an occasion. |
| Annual subscription | $29/year | Unlimited occasions throughout the year. |

The pricing model will be refined based on user feedback and operating costs.

---

## 8. Technology Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Backend | Express 5 |
| Frontend | EJS, HTML, CSS |
| Database | SQLite |
| Database Driver | better-sqlite3 |
| Payments | Stripe Node.js SDK |
| Checkout | Stripe Checkout |
| Connected Accounts | Stripe Connect |
| Payment Events | Stripe Webhooks |
| Refunds | Stripe Refunds API |
| Authentication | Express Sessions |
| Session Storage | SQLite |
| Email Notifications | Nodemailer |

The application will use a lightweight server-rendered architecture without requiring a frontend build system.

---

## 9. Proposed Project Architecture

```text
GiftAhead/
├── README.md
├── package.json
├── .env.example
├── .gitignore
├── docs/
│   └── IDEA_SUBMISSION.md
│
└── src/
    ├── server.js
    ├── db.js
    ├── stripe.js
    ├── auth.js
    │
    ├── routes/
    │   ├── auth.js
    │   ├── occasions.js
    │   ├── items.js
    │   ├── contributions.js
    │   ├── webhooks.js
    │   └── connect.js
    │
    ├── services/
    │   ├── funding.js
    │   ├── refunds.js
    │   └── reminders.js
    │
    └── views/
        ├── layout.ejs
        ├── home.ejs
        ├── occasion.ejs
        ├── item-new.ejs
        ├── login.ejs
        └── signup.ejs
```

### Architecture Highlights

- `server.js` initializes Express, middleware, routes, and the application server.
- `db.js` manages the SQLite database and schema.
- `stripe.js` initializes the Stripe SDK client.
- `auth.js` handles authentication and session helpers.
- `routes/` contains the application's HTTP endpoints.
- `services/funding.js` manages contribution totals and gift status transitions.
- `services/refunds.js` handles refund operations.
- `services/reminders.js` manages scheduled email notifications.
- `views/` contains the EJS templates.

---

## 10. Development Roadmap

The development process is divided into six stages.

### Phase 1 — Application Foundation

- Initialize the Node.js project.
- Configure Express and EJS.
- Set up SQLite and database schema.
- Implement session management.
- Build signup and login functionality.

### Phase 2 — Occasions and Wishlists

- Create and manage occasions.
- Add and edit wishlist items.
- Generate unique invitation links.
- Implement gift claiming.
- Prevent duplicate claims using database constraints.

### Phase 3 — Stripe Checkout

- Configure Stripe SDK.
- Create Checkout Sessions for contributions.
- Associate payments with occasions, items, and participants.
- Implement success and cancellation pages.
- Test payments using Stripe test mode.

### Phase 4 — Webhooks and Funding Progress

- Implement signature-verified webhook endpoints.
- Process successful and failed payment events.
- Record contributions idempotently.
- Recalculate funding totals.
- Update shared wishlist progress automatically.

### Phase 5 — Stripe Connect

- Implement connected-account creation.
- Add hosted organizer onboarding.
- Configure direct charges.
- Integrate application fees.
- Provide access to the Express Dashboard.

### Phase 6 — Refunds and Notifications

- Implement full and partial refunds.
- Process refund webhook events.
- Update funding progress after refunds.
- Implement T-14 and T-3 email reminders.
- Test the complete user journey.

---

## 11. Expected Outcome

The MVP will demonstrate a complete group-gifting journey:

- An organizer creates an occasion.
- Participants join through one invitation link.
- Individual gifts can be claimed.
- Multiple participants contribute toward a shared gift.
- Stripe processes payments.
- Webhooks automatically update funding progress.
- Organizers manage purchases and gift statuses.
- Participants receive updates and reminders.

---

## 12. Our Vision

We believe meaningful gifts should not be limited by distance or individual budgets.

GiftAhead aims to make it easier for families and friends to come together, contribute toward something meaningful, and celebrate important moments regardless of where they live.

**Because the best gifts aren't always bought by one person. Sometimes, they're made possible by everyone.**

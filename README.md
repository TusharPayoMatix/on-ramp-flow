# On-Ramp Payment Integration Flow

This document explains **how the payment process works** in a simple and easy way.

There are **2 integration options**:

1. Hosted API (Redirect Flow)
2. React Widget (Embedded Flow)

---

# 1️⃣ Hosted API Flow (Redirect Based)

### Simple Explanation

In this method:

* Your system asks the payment provider to create a payment session.
* The provider gives you a **Checkout URL**.
* The user is redirected to the provider’s secure payment page.
* After payment, the user is redirected back to your website with the final status.

---

## Step-by-Step Flow

### Step 1 — User Starts Payment

User enters amount and wallet address on your website.

### Step 2 — Your Server Creates Payment Session

Your backend sends this data to the provider:

```json
{
  "externalCustomerId": "player_12345",
  "sourceAmount": "100",
  "sourceCurrency": "USD",
  "destinationCurrency": "ETH",
  "network": "ethereum",
  "destinationAddress": "0x742d35Cc6634C0532925a3b844Bc9e7595f1bD21",
  "redirectUrl": "https://google.com",
  "type": "onramp"
}
```

### Step 3 — Provider Returns Checkout URL

Provider creates a secure payment session and returns:

```
checkoutUrl = https://provider.com/checkout/xyz123
```

### Step 4 — Redirect User

Your frontend redirects user to the Checkout URL.

### Step 5 — User Completes Payment

User enters card/payment details on provider’s secure page.

### Step 6 — Redirect Back

After payment (Success / Failed / Pending), provider redirects user to:

```
https://pay.agency
```

You then show payment status to the user.

---

## Hosted Flow Diagram

```
User
  |
  | 1. Enter payment details
  v
Your Website (Frontend)
  |
  | 2. Send payment request
  v
Your Backend Server
  |
  | 3. Create session
  v
Payment Provider
  |
  | 4. Return checkout URL
  v
Your Website
  |
  | 5. Redirect user
  v
Payment Provider Checkout Page
  |
  | 6. User completes payment
  v
Payment Provider
  |
  | 7. Redirect to your redirectUrl
  v
Your Website (Show Status)
```

---

## Who Handles What?

| Responsibility     | Who Handles It |
| ------------------ | -------------- |
| UI Design          | Provider       |
| Payment Security   | Provider       |
| Payment Processing | Provider       |
| Session Creation   | Your Backend   |
| Redirect Handling  | Your Website   |

---

# 2️⃣ React Widget Flow (Embedded Payment)

### Simple Explanation

In this method:

* You install the provider’s React payment widget.
* You pass the same payment details.
* The widget handles everything inside your website.
* No full page redirect is required.

---

## Step-by-Step Flow

### Step 1 — User Starts Payment

User clicks “Buy Crypto”.

### Step 2 — React Widget Opens

Your app loads the provider’s payment widget with:

```json
{
  "externalCustomerId": "player_12345",
  "sourceAmount": "100",
  "sourceCurrency": "USD",
  "destinationCurrency": "ETH",
  "network": "ethereum",
  "destinationAddress": "0x742d35Cc6634C0532925a3b844Bc9e7595f1bD21",
  "redirectUrl": "https://google.com",
  "type": "onramp"
}
```

### Step 3 — User Completes Payment

Payment happens inside the widget (popup or embedded view).

### Step 4 — Status Returned

Widget returns payment result (Success / Failed / Pending).

You display the final status.

---

## React Widget Flow Diagram

```
User
  |
  | 1. Click Buy
  v
Your Website (React App)
  |
  | 2. Load Payment Widget
  v
Provider React Widget
  |
  | 3. Process Payment
  v
Payment Provider
  |
  | 4. Return Status
  v
Your Website (Show Status)
```

---

## Who Handles What?

| Responsibility     | Who Handles It  |
| ------------------ | --------------- |
| UI Design          | Provider Widget |
| Payment Security   | Provider        |
| Payment Processing | Provider        |
| Integration        | Your Frontend   |
| Status Handling    | Your Website    |

---

# Comparison (Non-Technical View)

| Feature                     | Hosted API | React Widget |
| --------------------------- | ---------- | ------------ |
| User Redirected to New Page | Yes        | No           |
| Payment Inside Website      | No         | Yes          |
| Integration Complexity      | Medium     | Easy         |
| Customization               | Low        | Medium       |
| Quickest to Launch          | Hosted     | React        |

---

# Final Summary

**Hosted API**

* Redirect based
* Provider controls full payment page
* Very secure and simple

**React Widget**

* Embedded inside your website
* Better user experience
* Less backend handling

Both options:

* Provider handles payment security
* Provider processes the transaction
* You receive final payment status (Success / Failed / Pending)

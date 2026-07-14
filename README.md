# SpendScope

A single-file purchase dashboard that syncs your Gmail order confirmations and shows:

- **Spending by category** and month-by-month totals
- **Return windows** — estimated return deadlines per store, with warnings when one is about to close
- **Subscriptions** — recurring charges detected automatically, with estimated monthly/yearly cost

Everything runs in your browser. Purchases, settings, and your Google Client ID live in `localStorage` — nothing is uploaded anywhere.

## Running it

The app must be served from `http://localhost:5725` (that exact port is registered as the OAuth origin):

- **Mac:** double-click `start.command`, or
- **Terminal:** `python3 -m http.server 5725` from this folder, then open <http://localhost:5725>

## Connecting Gmail

One-time setup (~10 min), also documented inside the app under **Settings**:

1. Create a project at [console.cloud.google.com](https://console.cloud.google.com)
2. Enable the **Gmail API**
3. Configure the OAuth consent screen (External) and add **every Gmail address you want to sync** as a test user
4. Create an **OAuth client ID** (Web application) with `http://localhost:5725` as an authorized JavaScript origin
5. Paste the Client ID into the app's Settings tab and hit **Save & sync**

Multiple accounts are supported — each sync opens Google's account chooser, and you can connect as many addresses as you like.

The app requests read-only Gmail access (`gmail.readonly`) and only reads emails matching purchase/receipt searches.

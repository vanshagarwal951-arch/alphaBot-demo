# alphaBot – Gym Management & Automation Dashboard

A lightweight, responsive gym management SaaS interface designed to replace manual paper registers with automated membership tracking, WhatsApp renewal reminders, and nightly owner reports.

🔗 **[Live Interactive Demo](https://vanshagarwal951-arch.github.io/alphaBot-demo/)**

---

## ✨ Key Features

- **Real-Time Owner Dashboard:** Monitor total members, active plans, memberships expiring within 7 days, expired accounts, and pending dues (`₹`) at a glance.
- **Member Management:** Search members by name or phone number, filter by status (`Active`, `Ending soon`, `Expired`), add new members, renew plans, and update dues inline.
- **Interactive "Edit Mode" (Live Demo Customization):** Toggle Edit Mode in the top bar to click and customize the gym name, tagline, plan pricing, photos, and WhatsApp reminder templates directly in the browser.
- **Automated n8n & WhatsApp Workflows:**
  1. **New Member Sync:** Automatically logs member details and selected plans to Google Sheets.
  2. **3-Day Expiry Reminders:** Sends automated WhatsApp alerts 3 days before a membership expires.
  3. **Payment Clearance:** Updates status to `Active` and clears pending dues upon payment.
  4. **9 PM Daily Owner Report:** Delivers a nightly summary of active members, expirations, and pending collections directly to the owner's WhatsApp.
- **Adaptive Dark & Light Mode:** Automatically adjusts to system theme preferences for comfortable day or night viewing.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3 (Custom Properties, Grid/Flexbox), Vanilla JavaScript
- **Demo Storage:** Browser `localStorage` with one-click demo data reset
- **Automation Architecture:** Built for integration with **n8n**, **Google Sheets**, and **WhatsApp Business API**

---

## 🚀 Quick Start (Local)

This demo runs as a single self-contained file with zero build tools or external dependencies required:

```bash
git clone https://github.com/vanshagarwal951-arch/alphaBot-demo.git
cd alphaBot-demo
```

Open `index.html` in any web browser to explore the dashboard and test **Edit Mode**.

---

## 🗺️ Roadmap (Production Multi-Tenant SaaS)

- [ ] Multi-tenant user authentication & data isolation per gym (`gym_id`)
- [ ] Cloud database persistence (Supabase / PostgreSQL)
- [ ] Live n8n webhook triggers for automated WhatsApp messaging
- [ ] Dynamic monthly revenue analytics & exportable payment receipts

---

## 👤 Author

**Vansh Agarwal**  
GitHub: [@vanshagarwal951-arch](https://github.com/vanshagarwal951-arch)

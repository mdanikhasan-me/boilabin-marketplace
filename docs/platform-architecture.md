# Platform Architecture & Vision

## How Boilabin Is Built

Boilabin is engineered as a modern full-stack web platform using **Next.js**, **React**, **TypeScript**, **Tailwind CSS**, **Prisma**, and **PostgreSQL**, organized into clean domain layers:

- **Storefront Layer:** Responsive, accessibility-focused buyer interface optimized for mobile phones and desktop displays
- **Catalog & Search Layer:** Structured category hierarchies, product variants, stock states, and synonym-aware search
- **Commerce & Fulfillment Layer:** Server-authoritative cart validation, pricing, coupons, checkout, invoices, and return workflows
- **Operations Workspace:** Role-protected merchant and admin tools for catalog, inventory, promotions, customer support, and reporting

## Two-Stage Rollout Strategy

To let visitors experience the Boilabin interface early while backend infrastructure and hosting are finalized, Boilabin is rolling out in two stages:

### Stage 1 — Live Storefront UI Preview (Current: `boilabin.com`)
- Hosts the interactive Boilabin storefront UI (`Home`, `Categories`, `Department Pages`, `Product Pages`, `Search & Filters`, `Cart`, `Wishlist`, `Compare`, and `Help / Policy` pages) as a fast static web experience
- Runs without exposing backend infrastructure, databases, or private source code
- Allows early visitors, testers, and partners to explore the complete browsing experience on desktop and mobile

### Stage 2 — Full-Stack Production Launch (Upcoming)
- Transitions `boilabin.com` to dedicated full-stack application hosting with a managed PostgreSQL database
- Activates live customer authentication, saved addresses, coupon validation, checkout & payment processing, transactional emails, live order tracking, verified product reviews, and the full admin workspace
- Requires zero redesign — the production launch uses the exact same storefront experience seamlessly wired to the live backend

# Ad accounts setup (Meta + Google)

How the agency gets set up to run Meta and Google ads for local clients, where **the client owns their ad accounts and pays their own ad spend**. The agency only gets partner/manager access.

Menu names on both platforms change often. If a label below doesn't match, search the platform's Help Center for the same step.

---

## Before you start (no business name yet)

You can do all of this before the LLC exists. Use names you can rename later.

| Item | What to do now | Later, once the LLC exists |
|---|---|---|
| Agency email | Make a dedicated Gmail (e.g. `youragencyads@gmail.com`). Use it for Google Ads. | Move to a domain email; add it as an admin. |
| Personal Facebook profile | Each of you uses your real personal profile (Meta requires it). Turn on 2FA. | No change. |
| Business name | Use a working name, e.g. "Joseph & [Friend] Media". | Rename the Business Portfolio and Google manager account. |
| Business verification (Meta) | Skip for now. Not needed to manage client accounts. | Verify with LLC docs/EIN if Meta asks (needed for higher limits and some features). |
| Google advertiser verification | Not needed on the manager account. Clients verify their own ad accounts when Google asks. | Agency verification only matters if you ever pay ad spend yourselves. |
| Payment method | None needed. Clients add their own card. | None. |

---

## Part 1: Meta (Facebook + Instagram)

### 1. Create the agency Business Portfolio (joseph)
1. Go to business.facebook.com and log in with your personal Facebook.
2. Create a business portfolio. Name: your working name. Business email: the agency Gmail.
3. Turn on two-factor authentication for the portfolio (Settings > Security Center). Required for partner access to work smoothly.
4. Add your friend: Settings > Users > People > Add, with **Full control**. Two admins means you never get locked out.

### 2. Create an agency Facebook Page (optional, recommended)
A Page in the agency name lets you run your own ads later (to find clients) and looks legit in partner requests. Create it from the portfolio, connect an agency Instagram if you have one.

### 3. Get access to a client's assets
You need three things from each client: **Facebook Page**, **Instagram account**, **Ad account**. Plus the **Pixel/dataset** if they have a website.

**Easiest path: client adds you as a partner**
1. Send the client your Business Portfolio ID (Settings > Business info).
2. Client goes to their business.facebook.com > Settings > Partners > Add > "Give a partner access to your assets", enters your ID.
3. Client selects their Page, Instagram, ad account and pixel, and gives **Full control / manage** on each.
4. You accept, then in your portfolio assign yourself (and your friend) to those assets. **This last step is the one people forget.**

**If the client has no Business Portfolio** (common with small local businesses): sit with them on a call (or at onboarding) and create one together under *their* login. They own it, you're the partner. Do not create client ad accounts inside your own portfolio; if you part ways it gets messy.

**Alternative:** from your portfolio, Settings > Partners > Add > "Request access to a partner's assets" and enter the client's portfolio ID or ad account ID. The client approves.

### 4. Billing
Client adds their own card in their ad account (Billing & payments). You never pay ad spend. Matches the service agreement.

### 5. Real estate: Housing Special Ad Category (important)
Any ad for home sales, rentals, listings, mortgages, or a realtor's services must be run under the **Housing** special ad category (set at campaign level). If you don't, Meta may auto-flag and reject or restrict it anyway.

Under Housing you **cannot**:
- Target by age (fixed 18-65+), gender, or ZIP code.
- Use a radius smaller than 15 miles around a point.
- Use detailed targeting based on demographics; exclusions are not allowed.
- Use regular lookalike audiences.

What still works: broad local targeting (city + 15mi), strong video creative (your edge), lead forms, retargeting website visitors and video viewers, and Advantage+ audiences. Plan real estate campaigns around creative, not targeting. Tell real estate clients up front so expectations are right.

Contractors, coffee shops, etc. are **not** special category: normal targeting applies.

---

## Part 2: Google Ads

### 1. Create a Manager account (MCC) (joseph)
1. Sign in with the agency Gmail (not your personal one) at ads.google.com/home/tools/manager-accounts.
2. Create a manager account. Name: working name. Use: "Manage other people's accounts". Time zone and currency: your local ones (can't be changed later).
3. No billing or ad spend needed for the manager account itself.
4. Add your friend: Admin > Access and security > invite with Admin or Standard access.

### 2. Link a client's Google Ads account
**Client already has an account**
1. In your manager account: Accounts > + > Link existing account, enter the client's 10-digit customer ID (top right of their Google Ads).
2. Client accepts in their Google Ads (Admin > Access and security > Managers) or via the email.

**Client has no account**
Best practice: create it from your manager account (Accounts > + > Create new account), then immediately invite the client's own Google email as **Admin** so they own it, and have them add their own card under Billing. You stay linked as the manager.

### 3. Advertiser verification
Google eventually asks every advertiser to verify identity. The client verifies (it's their business and their payments). You'll see status for all linked accounts in your manager account. Ads pause if verification isn't done by the deadline, so check this at onboarding.

### 4. Real estate on Google
Google's housing policy (US/Canada) blocks targeting housing ads by age, gender, parental status, marital status, or ZIP code, and limits Customer Match/similar audiences. Search ads on keywords like "homes for sale in [town]" still work well, since the intent comes from the search.

---

## Part 3: Other access to collect at onboarding
- **Google Business Profile**: client adds the agency Gmail as a Manager (business.google.com > Business Profile settings > People and access).
- **Google Analytics / Tag Manager**: client adds the agency Gmail with Editor access.
- **Website**: login or a contact who can install the Meta pixel and Google tag.

Add these to `sales-kit/onboarding-checklist.md`.

---

## Setup order (about 1 hour total)
1. Agency Gmail + 2FA on both personal Facebooks (10 min)
2. Meta Business Portfolio + add friend + 2FA (15 min)
3. Agency Facebook Page (10 min, optional)
4. Google Ads manager account + add friend (15 min)
5. Pilot client: request partner access on Meta, link Google account (15 min, on a call with them)

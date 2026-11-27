# Deal Room Referral: concept prototype

**Live prototype:** https://vihara-deal-room-prototype.vercel.app

Part D of my Vihara PM take-home assignment (Akshaya Nakhate). This is a concept only. It is not a live Vihara product and is not affiliated with or endorsed by Vihara. Nothing typed into the prototype is sent or stored.

## The idea in one line

Investors rarely decide alone, so add a **"Get a second opinion"** button under the bid card. It lets a buyer share Vihara's deal report with one trusted person, and each referral starts the next one.

## The loop

1. **Marcus finds a deal** on a bank-owned listing page *(exists today)*
2. **He asks for a second opinion** with one button under the bid card *(proposed)*
3. **Dana gets the deal report** by email, or by a text from Marcus's own phone *(proposed)*
4. **Dana joins.** Both get a 48-hour first look at new listings *(proposed)*
5. **Dana registers to bid**, then shares her own next deal *(exists today)*

Dana becomes the next Marcus, and the loop restarts.

## What to look at (about 5 minutes)

| Section | What it shows |
|---|---|
| **1. The loop** | The referral loop in one picture |
| **2. Clickable prototype** | Four screens: the share pop-up on the listing page, the referral email, the pre-filled SMS (160 characters max) and the landing page where Dana joins |
| **3. Loop math** | The k-factor model and the targets for the experiment |
| **4. Growth system diagram** | Where this loop sits in the wider growth plan from Part B |
| **5. Where I used AI** | What AI did and what I decided |

**Tip:** the **Highlight** buttons at the top mark what **exists today** on vihara.ai, what is **proposed** (what I would build) and what is **simulated** for the demo.

## Loop math (planning assumptions, not Vihara data)

35% of registered buyers share × 2 invites each × 35% sign up × 40% register to bid = **k ≈ 0.098**

- A k under 1 doesn't grow on its own, but it lowers the cost of every paid buyer: about 10 free registrations for every 100 paid ones.
- **30-day success line (experiment E3):** k of 0.08 or more, and invitees bid at a rate close to other leads.
- **Stop line:** if the share rate is under 5% after 200 users, redesign the trigger.
- **Cost:** about 0.5 dev days (one button, one page, two templates) and $150 from the $3,000 monthly budget.

## Design choices and guardrails

- **People, not partners:** the only recipient types are investment partner, spouse or trusted advisor. The product never suggests lenders, agents or title companies.
- **The reward is information, not money:** no fees, prices or discounts in any message. The reason to click is the deal report and the shared first look.
- **Compliance:** the email is sent once because Marcus asked, with his name and his own note, plus a CAN-SPAM footer. The SMS goes from Marcus's own phone, so Vihara never texts someone who hasn't opted in.
- **Builds on what exists:** the button upgrades today's plain Share button, and the rest reuses the current listing page, deal report and sign-up.

## Where I used AI

Claude (Anthropic) helped draft and tighten the email, SMS and landing-page copy, and built this HTML prototype from my spec. I chose the loop, audience, perk and guardrails, wrote the spec, checked the SMS length and checked every line against the brief.

## Sources and technical notes

- Listing facts come from Vihara's public page for 1983 Law St, New Orleans (26 Nov 2026). The house images are original drawings, not listing photos. Marcus and Dana are fictional.
- One static `index.html` file with no build step and no dependencies. To run it locally, open the file in a browser.
- Search engines are asked not to index the page (meta tag, `robots.txt` and a Vercel header).

# Changelog

Live SOP pages stay current. This file is the dated history of what changed.

Do not stack "Updated Aug 14" footnotes on the CS page. Put the date here and rewrite the SOP body in place.

## 2026-12-06

- Dec 6, 2026 — Unsupported regions: the public refund policy (ellisonandfitz.com/policies/refund-policy) now has an International Returns section. The Return Portal issues labels for the US, Canada, the EU, the UK and Australia. Customers anywhere else should not ship items back on their own. They email info@ellisonandfitz.com with their order number within 30 days of delivery, and the team confirms the best option. Commslayer AI does not send unsupported countries to the portal. It adds a private note (country, order number, request) and hands the ticket to the team. It never promises store credit, a refund or keeping the item, and it never states money amounts. Redo portal block (live Dec 6, 2026): the Redo returns flow now checks the customer's returning-from country before the 30-day window. The US, Canada, the UK, Australia and all 27 EU countries continue as normal. Any other recognized country is stopped with the message: "For international returns, please email info@ellisonandfitz.com with your order number and we'll help you directly." The check uses the returning-from address, which the customer can edit. It is not the country the order originally shipped to. A missing or unrecognized country passes through. US territories can match the US. If an international return gets through anyway, handle it under these same rules.

## 2026-12-04

- Dec 4, 2026 — Product sourcing (Amir): linked every tracker mention to the SKU Fulfillment Tracker sheet (SKU Tracker tab, restricted access).
- Dec 4, 2026 — Product sourcing (Amir): added a real example (out-of-stock Croc Tassel Loafer: hold, checklist, tell Abby, decision, tracker). Removed the trial rules and the supervisor line.
- Dec 4, 2026 — Added Product sourcing (Amir) page (`sops/product-sourcing-amir.html`), linked from the CS page. Amir coordinates with Cherry and the backup agents, keeps the SKU tracker, can remove unsourceable colors or sizes, and uses the escalation checklist before asking Kevin or Leandro to draft, switch supplier or change price. Backup agent names, contacts and prices stay in the private doc and sheet.

## 2026-12-03

- Dec 3, 2026 — Added Redo returns waiting on merchant approval: Abby owns the queue, 30-day window, check list, approve/partial/deny rules, and escalate over $200.

## 2026-11-24

- Updated the Order tracker section of the ops playbook from Abby's Nov 24, 2026 master tracker. The section is marked "Updated Nov 24, 2026 (from Abby's master tracker)." Nov 21 order rows are replaced with for-refund, shipping/processing, awaiting-decision, refund-confirmation, and already-refunded rows. Remaining action items and a To verify box (discrepancies vs earlier WhatsApp notes, not decisions) sit at the top of the section. The CS page and the other ops sections are unchanged.

## 2026-11-21

- Added an "Order tracker (backup suppliers)" section to the ops playbook, as of Nov 21, 2026 2:50 PM CT, so it is clear who is fulfilling what at order level through Hart and Lay. It includes a Needs Kevin callout, status-badged order rows, and Kevin's Nov 14 can't-source rule (swap or refund, don't wait). Cherry remains the default; Cherry's chat has no per-order backlog beyond the Faye Brushed Pullover batch waiting on the factory. Open items and the per-product coverage table were updated to match. The CS page is unchanged.
- Restyled the ops playbook as a visual HTML page (`ops/index.html`) using the same design system as the CS SOP (`index.html`). Supplier coverage now has a color-coded supplier legend, a routing-rule callout, a product-by-supplier table with badges, and open items as status cards. Every ops section is nav-linked. Content is unchanged. The CS page is unchanged. `ops/index.md` was replaced so `/ops/` still resolves.
- Added a "Supplier coverage (as of 2026-11-21)" section to the ops playbook (`ops/index.md`). Cherry/Beehiveship is the default fulfillment partner. Fluid Pant stays Cherry/Beehive only, never Hart or Lay. For other live listings, Abby may ask Hart (Wiio) or Lay (WhatsApp) when Cherry cannot source the item or cannot match the live listing.
- Replaced the stale ops line "Dropsure / Lay: Do not use. Do not ping." Lay and Hart are backups for non-Fluid products only. Slack `#07-lay-dropsure` is dead; Lay work is WhatsApp.
- The CS page (`index.html`) is unchanged. VAs still do not ping Lay or Hart on Fluid Pant exchanges. The per-product coverage table and routing rule live in `ops/`.
- Exact match to the listing is required. A "similar" item ships only with Kevin's explicit OK. Check Meta ads before drafting a product.

## 2026-10-25

- Added "Size Exchanges: Say Exchange, Not Return" to the CS page. Always call it an exchange, never a return. Order already shipped means wait for arrival, then use the Redo portal. Offer exchange or store credit before refund.
- Steps and labels were checked on the live Redo portal on Oct 25, not copied from a help bot. There is no "Select different style" or "Exchange for same item" option and no item or reason picker. The customer clicks "Start a return", types a free-text reason, and picks a size from Redo's size buttons.
- Label cost: our mistake means we cover it. A customer's own size swap without Checkout+ pays the return shipping fee shown on the review screen.
- Added a size exchange customer macro that signs off as info@.

## 2026-09-01

- Repo is two layers, not a third dump: live SOP pages are current how; this changelog is dated history.
- Added `ops/` backend playbook (Adam's lane). Keep it out of the VA customer-support pages.
- Fulfillment app is **Beehiveship** (Cherry/Beehive). Do not tell VAs to ping Lay or Dropsure.
- Fluid Pant is Cherry/Beehive only. Wiio/Hart is phased out. Duplicate-fulfillment guidance is Redo vs Cherry/Beehive, not old Wiio double-pull as the live bug.
- `x-redo` with dummy USPS tracking (`TX…`) is the Redo protection line, not a second pant.
- Exchange/replacement: ping Cherry only after Redo confirms out of stock in `#06-fitz-redo-external`.
- Customer-facing CS email is **info@ellisonandfitz.com**. `hello@` is marketing and the Trustpilot Business owner. `support@` is not the live CS inbox. Sign-off stays Ellison & Fitz Support / Tina M.
- Trustpilot on the VA SOP stays light: no AFS, no review gating, no discount-for-review, no asking a reviewer to change or delete a review for credit. Mike drafts public replies. Nothing auto-posts. Invites are not live until Kevin or Leandro turns week 1 on.
- Ops how (see `ops/`): dropship, no warehouse; Tapstitch is POD blanks, not a Fluid Pant backup; if Redo accepts/ships and Beehiveship is still pending/paid, cancel Cherry in `#08-cherry-beehive` and do not re-ping; two Shopify Flow workflows are live (Hold Beehive when Redo has the item; Catch Redo accept) and tag `redo-accepted` + Slack `#04-ops-alerts`; do not wait for two trackings.
- Illustration: Ellison10713Fitz — Redo shipped Mixed L to PR while Cherry was still pending paid.
- Open Loops: Shane owns the Drive sheet. Weekday 5-item stuck ping. No Notion or ClickUp as team workspace.
- WhatsApp: Adam reads for intake. Nobody sends unless Kevin explicitly says to send that message.
- Shopify writes for agents need Kevin's explicit OK. Abby still processes CS money per the Commslayer split.

## 2026-08-30

- Commslayer split locked:
  - **Mike** — live chat and first-pass tickets (WISMO, tracking, policy, SOP answers). Never touches money.
  - **Abby** (Abigail Go; customer-facing name Tina) — refunds, store credit, Redo, chargebacks, damaged/missing, manager escalations. In Commslayer, not Gmail.
  - High-risk cancels stay with Kevin or Leandro.
  - Do not mark Instagram threads as read without a reply.

## 2026-08-15

- Do not tell customers Cherry/Beehive consolidation resolved hemming or sizing. Joel Marazzo case: inconsistent sizing and unfinished hems. Wait for Cherry to confirm a new proven supplier in writing.
- Duplicate-detection checker is live: Flow #2 is a trigger only; verdict uses SKU overlap and `x-redo` exclusion. Old "Flag possible duplicate shipments" workflow is off.
- Creator affiliate and UGC performance SOP added under `sops/` (separate from CS).

## 2026-08-14

- No flat $15 return processing fee. Return shipping is Checkout+ (Redo) or paid by the customer. Do not quote a dollar processing fee.
- Photo rules: Type A preference/fit — photos not required, send the customer to Redo. Type B damaged/defective — photos required within 48 hours of delivery.
- Split fulfillments are not duplicates when items do not overlap and quantity matches (example: Ellison10404Fitz).

## 2026-08-12

- Exchange/replacement standing rule: process Redo first; only ping fulfillment after Redo confirms it cannot cover the item in `#06-fitz-redo-external`.
- `x-redo` fulfillment records are a false positive for "two shipments," not a second pant.
- Fulfillment verification before promising a reship, refund, or replacement on a missing-item or short-shipment claim. Confirm with Cherry what was packed. Clinton Green / Ellison9946Fitz.

## 2026-08-10

- Fluid Pant fulfillment consolidated to Cherry/Beehive. Wiio/Hart phased out.

## 2026-08-06

- International return shipping for unsupported Redo regions: store credit first, then partial refund, full refund only with Kevin or Leandro approval. Do not ask the customer to ship back when return postage is at or above product value.

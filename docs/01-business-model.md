# 1. Business model: a cleaning marketplace in South Florida

Research date: 2026-12-04. Prices come from public web pages; many are cleaning companies' own marketing pages, so treat them as list prices, not verified market averages.

## 1.1 Who the app serves

| Segment | What they need | What they pay for |
|---|---|---|
| **Homeowners** (Miami-Dade, Broward, Palm Beach) | Recurring standard cleans, one-off deep cleans, move-in/move-out | Price per visit, trust (background checks, reviews), easy rebooking |
| **Airbnb / short-term rental hosts** | Turnovers between guests, timed to checkout and check-in, linen changes, restocking, photo proof, damage reports | Reliability above all; same-day changes; a backup cleaner if one cancels |
| **Property managers** (many units, condos, HOAs, small offices) | Scheduling across many properties, consolidated invoices, move-out cleans between tenants, some commercial cleaning | Volume pricing, one monthly invoice, reports |
| **Cleaning professionals** (independent cleaners and small crews) | Steady jobs close to home, fast and guaranteed payment, fewer no-shows | A commission or subscription, if the app brings them work |

Local factors to design for:
- **Seasonality.** Snowbird season (roughly November–April) raises demand for vacation homes and rentals. Hurricane season (June 1–November 30) brings storm prep and post-storm cleanup requests, and cancellations.
- **Language.** South Florida has a large Spanish-speaking population, and many cleaners speak Spanish or Haitian Creole first. Plan the UI in English and Spanish from day one; consider Haitian Creole for the cleaner side.
- **Humidity.** Mold and mildew show up in local pricing pages as a reason for deep cleans (see the Florida price guide below).

## 1.2 Services and typical South Florida prices (2026)

| Service | Typical price seen | Sources |
|---|---|---|
| Standard clean, Miami (2–3 bedrooms) | $158–$278 average range; many companies quote $165–$200 | [Thumbtack Miami](https://www.thumbtack.com/p/house-cleaning-prices-miami), [The Prime Cleaner](https://www.theprimecleaner.com/blog/how-much-does-house-cleaning-cost-in-miami-in-2026), [Sparkle Squad](https://www.thesparklesquadco.com/house-cleaning-cost-miami) (from $179) |
| Deep clean | About 1.5–2× a standard clean; $229–$650 in Miami depending on size and condition | Same sources; [Florida price guide](https://hellocleaners.us/learn/house-cleaning-services-prices-in-florida) (3-bedroom deep clean $280–$420) |
| Move-in / move-out | From about $190–$350; up to $1,000+ for large homes | [Hello Cleaners](https://hellocleaners.us/learn/house-cleaning-services-prices-in-florida), [TidyWise Fort Lauderdale](https://www.tidywisecleaning.com/blog/broward-cost-guide) ($350–$1,113) |
| Airbnb turnover, Miami | $100–$175 for a 2-bedroom; $100–$250 across typical listings | [Clean My Mess Miami](https://cleanmymess.miami/blog/airbnb-cleaning-miami-cost/) |
| Airbnb turnover, Broward | $150 (studio) to $260 (4+ bedrooms); deep clean $200–$480 | [SparkBNB](https://sparkbnb.com/blog/how-much-airbnb-cleaning-broward-county) |
| Post-construction | From about $500 | [TidyWise](https://www.tidywisecleaning.com/blog/broward-cost-guide) |

Add-ons to support as line items: inside fridge, inside oven, interior windows, laundry and linens, balcony or lanai, pet hair, same-day surcharge, supplies provided by the cleaner.

## 1.3 How existing marketplaces make money

| Company | Model | Source |
|---|---|---|
| **Turno** (short-term rental cleaning) | Free for hosts who use its marketplace cleaners; payments through Turno carry an 8% card fee or 5% bank fee (minimum $1.50), and marketplace cleaners also pay about 5%. Hosts who bring their own cleaners pay $10 per listing per month ($96 per year). | [Turno pricing](https://turno.com/pricing/), [Turno host fees](https://help.turno.com/en/articles/2142069-what-are-the-fees-for-using-turno-as-a-host), [independent review](https://plugnplayva.com/turno-review/) |
| **Homeaglow** (homes) | Membership: $59/month; first clean free; members pay a lower hourly rate (from about $18/hour). | [Homeaglow pricing](https://www.homeaglow.com/pricing) |
| **Thumbtack** | Lead marketplace: professionals pay for leads; it publishes local price ranges to attract customers. | [Thumbtack Miami](https://www.thumbtack.com/p/house-cleaning-prices-miami) |

## 1.4 Recommended model for CleanConnect

Start simple and change it once real data comes in:

1. **Booking fee paid by the customer**: 5–8% of the job, minimum about $5. It is visible at checkout, and the customer sees it as the price of the guarantee (vetted cleaner, backup if a cleaner cancels, refund policy).
2. **Commission from the cleaner**: 10–15% of the job, taken automatically through Stripe Connect (see 1.5). Lower it for top-rated cleaners to keep them on the platform.
3. **Memberships (later)**:
   - *Home Plus* for homeowners, e.g. $9–$19/month: no booking fee, priority booking, a discount on recurring cleans.
   - *Host Pro* for Airbnb hosts and property managers, e.g. $10–$15 per property per month: calendar sync (iCal from Airbnb/Vrbo), automatic turnover scheduling, backup cleaner guarantee, photo checklists, one monthly invoice.
   - *Pro* for cleaners (optional): a lower commission or featured placement.
4. **Do not** charge cleaners for leads at launch. Pay-per-lead pushes good cleaners away when supply is the hard side of the market.

### Example: one $180 standard clean (assumptions, not quotes)

| Line | Amount |
|---|---|
| Job price set by cleaner | $180.00 |
| Customer booking fee (5%) | $9.00 → customer pays **$189.00** |
| Card processing (assumed 2.9% + 30¢ on $189; check [Stripe pricing](https://stripe.com/pricing)) | −$5.78 |
| Cleaner commission (12% of $180) | $21.60 → cleaner receives **$158.40** |
| Connect payout fee (0.25% + 25¢ on $158.40) | −$0.65 |
| **Platform keeps** (before $2/month per active cleaner account, refunds, chargebacks) | **≈ $24.17** (≈ 12.8% of what the customer pays) |

Connect fees from [Stripe Connect pricing](https://stripe.com/connect/pricing) and [Stripe support](https://support.stripe.com/questions/monetizing-payments-with-stripe-connect): when the platform handles pricing, $2 per monthly active account and 0.25% + 25¢ per payout.

## 1.5 Payments: Stripe Connect

- Use **destination charges**: the customer pays the platform, Stripe moves the money to the cleaner's connected account, and `application_fee_amount` returns the platform's share. With Checkout: `payment_intent_data[application_fee_amount]` and `payment_intent_data[transfer_data][destination]`. The platform pays the Stripe fee out of its application fee. ([Destination charges](https://docs.stripe.com/connect/destination-charges), [Collect application fees](https://docs.stripe.com/connect/marketplace/tasks/app-fees))
- Stripe recommends destination charges for connected accounts that use the **Express Dashboard** or have no Stripe dashboard, which fits independent cleaners. ([Connect subscriptions](https://docs.stripe.com/connect/subscriptions))
- Memberships are ordinary Stripe Billing subscriptions on the platform account.
- **Authorize at booking, capture after the job**, or charge a deposit, so no-shows and cancellations can be handled. Write the cancellation policy before launch (e.g. free until 24 hours before; 50% after; hosts get a backup cleaner or a refund).
- All Stripe secret keys and the webhook signing secret live only in Netlify Functions environment variables. The browser gets the publishable key only.

## 1.6 Florida rules to check with a professional

These affect pricing and checkout. They are not legal or tax advice; confirm with a Florida CPA or attorney before launch.

- **Sales tax on nonresidential cleaning.** Florida taxes nonresidential cleaning services (NAICS 561720) under s. 212.05(1)(i); residential cleaning is not on that list. Office and commercial jobs from property managers are likely taxable. Whether a short-term rental turnover counts as residential or nonresidential is an open question for a tax advisor. ([Fla. Stat. 212.05](https://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0200-0299/0212/Sections/0212.05.html), [Chapter 212](https://www.flsenate.gov/Laws/Statutes/2025/Chapter212/All)) The data model should store a `tax_category` per job so this can be applied later.
- **Business licensing.** Florida has no state license for residential cleaning, but counties and cities issue local business tax receipts. Short-term rental hosts may need state and local vacation rental licenses; the app can ask hosts for theirs but should not promise compliance.
- **Worker classification.** If cleaners are independent contractors, they set their own prices and schedules and the platform does not supervise their work. Requiring uniforms, set hours or fixed pay rates pushes toward employment. Get advice before writing cleaner terms.
- **Insurance and trust.** Liability insurance for the platform, proof of insurance for crews, background checks with the cleaner's consent (FCRA rules apply), and a damage claims process.

## 1.7 Launch plan

1. Start in one or two areas (for example Fort Lauderdale beach rentals and Brickell/Downtown Miami condos), where Airbnb density keeps cleaners busy.
2. Recruit 20–40 cleaners by hand before opening to customers: the supply side is the hard part.
3. Lead with Airbnb hosts: recurring, predictable and willing to pay for reliability.
4. Measure: fill rate (bookings that find a cleaner), cancellations by cleaners, repeat booking rate, time to payout, reviews.

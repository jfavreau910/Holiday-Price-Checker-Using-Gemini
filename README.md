[readme.md](https://github.com/user-attachments/files/35891383/readme.md)
# Holiday-Price-Checker-Using-Gemini
Created a Holiday Price Checker & Monitoring Guide Using Gemini's Hydrogen Model

This document summarizes the US retail pricing, discount context, 6-month price benchmarks, and daily price-drop monitoring setup for a **new, hardcover** copy of *Protocols: An Operating Manual for the Human Body* by Andrew D. Huberman, Ph.D. (published by S&S/Simon Element on September 15, 2026; ISBN-13: `9781668032145`, ISBN-10: `1668032147`).

All checks were conducted on **December 4, 2026** using web search and public page inspection only—without signing in, entering a ZIP code, adding items to a cart, or using personal account data.

## Current Storefront Pricing (December 4, 2026)

The lowest confirmed single-copy price today is **$21.00**, tied between Target and Walmart (before any applicable shipping or tax).

| Store | Seller | Price (New Hardcover) | Shipping Cost | Product Page |
| :--- | :--- | :--- | :--- | :--- |
| **Target** | Target | $21.00 | Not confirmed on product page | [Target product page](https://www.target.com/p/untitled-eg-by-to-be-confirmed-simon-element-hardcover/-/A-92388409) |
| **Walmart** | Walmart.com | $21.00 | Not confirmed on product page | [Walmart product page](https://www.walmart.com/ip/Protocols-An-Operating-Manual-for-the-Human-Body-Hardcover-9781668032145/6287264693) |
| **Barnes & Noble** | Barnes & Noble | $30.00 | Free standard shipping on orders over $60 (exact rate under $60 not shown on page) | [Barnes & Noble product page](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145) |
| **Amazon** | not confirmed | not confirmed | not confirmed | [Amazon product page](https://www.amazon.com/dp/1668032147) |

**Why Amazon is marked "not confirmed":** Amazon's product page could not be viewed directly through web search or page inspection, so its current price, seller, and shipping cost are not confirmed rather than guessed.

## List Price vs. Discount Analysis

* **Official Publisher List Price ($35.00):** Confirmed on the publisher's official listing at [Simon & Schuster](https://www.simonandschuster.com/books/Protocols/Andrew-D-Huberman/9781668032145) (`LIST PRICE $35.00`). The same $35.00 list price is reflected at [Barnes & Noble](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145) (crossed-out `$35.00`), [DiscountMags](https://www.discountmags.com/products/protocols-hardcover) (`List price: $35.00`), [Strand Books](https://www.strandbooks.com/protocols-an-operating-manual-for-the-human-body-9781668032145.html) (`$35.00`), and [Kinokuniya USA](https://usa.kinokuniya.com/products/9781668032145) (`35.00 USD`).
* **How Much of a Discount Is $21.00?**
  * **Against list price:** $21.00 is **40% off** the $35.00 publisher list price ($14.00 savings).
  * **Against recent retail pricing:** Both [Target](https://www.target.com/p/untitled-eg-by-to-be-confirmed-simon-element-hardcover/-/A-92388409) (`was $28.23`, save $7.23 / 26%) and [Walmart](https://www.walmart.com/ip/Protocols-An-Operating-Manual-for-the-Human-Body-Hardcover-9781668032145/6287264693) (`was $29.12`, save $8.12 / 28%) show typical everyday prices well below $35.00, making $21.00 a **26%–28% reduction** from their recent baseline prices.

## 6-Month Price Benchmarks (June–December 2026)

* **Lowest Single-Copy Retail Evidence ($17.50):** Google Search's indexed snapshot of the [Barnes & Noble](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145) product page shows `Hardcover. $17.50.` (50% off list) alongside fall 2026 release tags and a November 12, 2026 verified buyer review, before the live page returned to $30.00.
* **Bulk-Order Pricing ($17.15–$17.50 per copy):** For multi-copy institutional or group orders (minimum 25 copies), [BookPal](https://bookpal.com/protocols-9781668032145/) lists $20.65/copy at 25–99 copies down to **$17.15/copy** at 1,000+ copies, and [BulkBooks](https://bulkbooks.com/products/protocols-9781668032145) lists **$17.50/copy** at 1,000+ copies.
* **Used vs. New Distinction:** Some lower listings reflect used copies rather than new ones—for example, [Half Price Books](https://www.hpb.com/protocols-an-operating-manual-for-the-human-body/P-51433334-NEW.html) lists a **Used** hardcover at $17.49 while a **New** hardcover is $25.05.

## Automated Daily Price-Drop Monitoring

A scheduled daily check is active through **December 10, 2026** with the following rules:

* **Stores Monitored:** [Amazon](https://www.amazon.com/dp/1668032147), [Barnes & Noble](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145), [Walmart](https://www.walmart.com/ip/Protocols-An-Operating-Manual-for-the-Human-Body-Hardcover-9781668032145/6287264693), and [Target](https://www.target.com/p/untitled-eg-by-to-be-confirmed-simon-element-hardcover/-/A-92388409).
* **Cadence:** Once daily during the daytime until December 10, 2026.
* **Alert Condition:** Notify only if a **new hardcover** copy sold **directly by the store itself** drops **below $20.00**.
* **Restrictions:** Read-only web search; no browser or local computer automation, no sign-in, no cart additions, no ZIP code entry, and no purchases.

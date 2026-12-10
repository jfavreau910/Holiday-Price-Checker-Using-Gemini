# Holiday-Price-Checker-Using-Gemini
I created a Holiday Price Checker & Monitoring Guide Using Gemini's Hydrogen Model

This document summarizes the US retail pricing, discount context, 6-month price benchmarks, and daily price-drop monitoring setup for a **new, hardcover** copy of *Protocols: An Operating Manual for the Human Body* by Andrew D. Huberman, Ph.D. (published by S&S/Simon Element on September 15, 2026; ISBN-13: `9781668032145`, ISBN-10: `1668032147`).

All checks were conducted on **December 4, 2026** using web search and public page inspection only—without signing in, entering a ZIP code, adding items to a cart, or using personal account data.

## The Initial Prompt I Used: 
"Find the lowest price today on a new, hardcover copy of "Protocols: An Operating Manual for the Human Body" by Andrew D. Huberman Ph.D, shipped within the US. Check the product pages at Amazon, Barnes and Noble, Walmart, and Target. List the stores alphabetically in the table. Use web search only, not this computer or my browser. Only look: don't sign in, add anything to a cart, enter a ZIP code, or purchase anything. Don't use my email, files, location, or past chats. Give me one table with the store, who the seller is, the price, the shipping cost, and a link to the page. If you can't see a price on the store's own page, write "not confirmed" instead of guessing."

## Current Storefront Pricing (December 4, 2026)

The lowest confirmed single-copy price today is **$21.00**, tied between Target and Walmart (before any applicable shipping or tax).

| Store | Seller | Price (New Hardcover) | Shipping Cost | Product Page |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon** | not confirmed | not confirmed | not confirmed | [Amazon product page](https://www.amazon.com/dp/1668032147) |
| **Barnes & Noble** | Barnes & Noble | $30.00 | Free standard shipping on orders over $60 (exact rate under $60 not shown on page) | [Barnes & Noble product page](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145) |
| **Target** | Target | $21.00 | Not confirmed on product page | [Target product page](https://www.target.com/p/untitled-eg-by-to-be-confirmed-simon-element-hardcover/-/A-92388409) |
| **Walmart** | Walmart.com | $21.00 | Not confirmed on product page | [Walmart product page](https://www.walmart.com/ip/Protocols-An-Operating-Manual-for-the-Human-Body-Hardcover-9781668032145/6287264693) |


**Why Amazon is marked "not confirmed":** Amazon's product page could not be viewed directly through web search or page inspection, so its current price, seller, and shipping cost are not confirmed rather than guessed. I had asked in the prompt "If you can't see a price on the store's own page, write "not confirmed" instead of guessing."

## List Price vs. Discount Analysis

* **Official Publisher List Price ($35.00):** Confirmed on the publisher's official listing at [Simon & Schuster](https://www.simonandschuster.com/books/Protocols/Andrew-D-Huberman/9781668032145) (`LIST PRICE $35.00`). The same $35.00 list price is reflected at [Barnes & Noble](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145) (crossed-out `$35.00`), 
* **How Much of a Discount Is a Price of $21.00?**
  * **Against list price:** $21.00 is **40% off** the $35.00 publisher list price ($14.00 savings).
  * **Against recent retail pricing:** Both [Target](https://www.target.com/p/untitled-eg-by-to-be-confirmed-simon-element-hardcover/-/A-92388409) (`was $28.23`, save $7.23 / 26%) and [Walmart](https://www.walmart.com/ip/Protocols-An-Operating-Manual-for-the-Human-Body-Hardcover-9781668032145/6287264693) (`was $29.12`, save $8.12 / 28%) show typical everyday prices well below $35.00, making $21.00 a **26%–28% reduction** from their recent baseline prices.

## 6-Month Price Benchmarks (June–December 2026)

* **Lowest Single-Copy Retail Evidence ($17.50):** Google Search's indexed snapshot of the [Barnes & Noble](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145) product page shows `Hardcover. $17.50.` (50% off list) alongside fall 2026 release tags and a November 12, 2026 verified buyer review, before the live page returned to $30.00.
  
* **Used vs. New Distinction:** Some lower listings reflect used copies rather than new ones—for example, [Half Price Books](https://www.hpb.com/protocols-an-operating-manual-for-the-human-body/P-51433334-NEW.html) lists a **Used** hardcover at $17.49 while a **New** hardcover is $25.05.

## Automated Daily Price-Drop Monitoring

A scheduled daily check is active through **December 10, 2026** with the following rules:

* **Stores Monitored:** [Amazon](https://www.amazon.com/dp/1668032147), [Barnes & Noble](https://www.barnesandnoble.com/w/protocols-andrew-d-huberman-phd/1145846225?ean=9781668032145), [Target](https://www.target.com/p/untitled-eg-by-to-be-confirmed-simon-element-hardcover/-/A-92388409), and [Walmart](https://www.walmart.com/ip/Protocols-An-Operating-Manual-for-the-Human-Body-Hardcover-9781668032145/6287264693)
* **Cadence:** Once daily during the daytime until December 10, 2026.
* **Alert Condition:** Notify me via email only if a **new hardcover** copy sold **directly by the store itself** drops **below $20.00**.
* **Restrictions:** Read-only web search; no browser or local computer automation, no sign-in, no cart additions, no ZIP code entry, and no purchases.

* I was able to confidently make my purchase effective December 10, 2026.

=== B2B & Wholesale Kits for WooCommerce – WooToolkit ===
Contributors: magnigenie, sagarseth9, kshirod-patel, dipakbbsr
Tags: wholesale, b2b, request a quote, catalog mode, wholesale prices
Requires at least: 6.0
Requires PHP: 7.4
Tested up to: 7.2
Stable tag: 2.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Wholesale prices, catalog mode, request a quote, wishlist, checkout fields, variation swatches and PDF invoices. Block checkout and HPOS ready.

== Description ==

WooToolkit turns a WooCommerce store into a B2B store. Switch on only the kits you need: each one works on its own, and together they cover the usual wholesale setup.

**Built for today's WooCommerce.** Every kit works with the Cart & Checkout blocks, the Store API and High-Performance Order Storage (HPOS), and is tested on every WooCommerce release against the current and previous WordPress and WooCommerce versions on PHP 7.4 to 8.4.

= Wholesale prices =

* A **Wholesale customer** role. Assign it to any user.
* A wholesale price on each product and on each variation, a wholesale discount (%) per product category, or a store-wide wholesale discount.
* Optionally show the retail price crossed out next to the wholesale price.
* Wholesale customers see and pay their prices everywhere: shop pages, product blocks, the Store API, the cart and the checkout. Guests and retail customers keep seeing retail prices.
* Orders from wholesale customers are marked "Wholesale order" in the order screen.

= Catalog mode =

* Hide prices, stop purchases, or both.
* For everyone, for guests only, for logged-in customers only, or for everyone except wholesale customers ("log in to see prices").
* On all products, on chosen categories (subcategories included) or on products you tick one by one.
* Replace the price with your own text and the Add to cart button with a product link, a custom link or **Add to quote**.
* Purchases are refused by WooCommerce itself, so direct add-to-cart links and the Store API cannot get around it. Hidden prices are also kept out of the Store API and Google's product data.

= Request a quote =

* An **Add to quote** button on product pages, next to Add to cart or instead of it in Catalog mode. Variable products work too.
* A quote page (Quote block or `[wootoolkit_quote]` shortcode) where shoppers review their list and send the request with their name, email, company and message.
* **Each quote is a WooCommerce order** with the status "Quote requested". Edit products, prices and shipping in the normal order screen, then choose **Send quote to customer**. The customer gets an email and pays through WooCommerce's own pay-for-order page with any payment method you offer.
* Emails for the store ("New quote request") and the customer ("Your quote"), editable under WooCommerce > Settings > Emails.
* Quotes stay out of WooCommerce Analytics until they are paid.

= Wishlist =

* A heart **Add to wishlist** button on product pages and in the shop, category pages and product blocks, in block and classic themes.
* Works for guests (their list is kept on the server and merged into their account when they log in) and for logged-in customers.
* A wishlist page (Wishlist block or `[wootoolkit_wishlist]` shortcode) with image, price, stock, add to cart and remove, plus a **My Account > Wishlist** page.
* A read-only share link for each wishlist (can be turned off), and a header counter (Wishlist counter block or `[wootoolkit_wishlist_count]`).
* Cache friendly: pages are printed without anyone's wishlist in them; the hearts and counter are filled in after the page loads.

= Checkout fields =

* Rename, reorder, hide or require the built-in address fields, and change their placeholders. Edits apply to the billing and shipping address in every country, in the Checkout block and the classic checkout.
* Add your own fields: text, text area, dropdown, checkbox, email, phone or number, in the contact, address or order section.
* Extra fields use WooCommerce's own Additional Checkout Fields in the Checkout block, and the same field id and order meta in the classic checkout, so one value shows on the order screen (editable), in order emails and on the customer's order pages.
* Limits of the Checkout block, shown on the settings screen too: it has no text area (one line instead), no email/phone/number inputs (text inputs, checked when the order is placed) and no placeholders for built-in fields, and the email and order notes fields can only be changed in the classic checkout.

= Variation swatches =

* Colour, image and label (button) swatches instead of dropdowns for product options, on the product page in block and classic themes.
* Set the swatch type per attribute, and a colour or image per attribute term. Custom product attributes can use label buttons.
* Combinations that don't exist are greyed out, and out-of-stock options are crossed out, faded or hidden.
* Keyboard and screen reader friendly. Without JavaScript the normal dropdown stays.

= PDF invoices & packing slips =

* A PDF invoice attached to the order emails you choose (Completed order by default), with sequential invoice numbers and an optional prefix.
* Invoice and packing slip downloads on the order screen and in the orders list, and a **Download invoice** link for the customer on their order pages.
* Your logo, store address and footer text. No external service: PDFs are made on your server.
* The built-in fonts cover Western European languages. WooToolkit Pro adds Greek, Cyrillic and other scripts, credit notes, proforma invoices and more templates.

= Classic kits =

Sites that used WooToolkit 1.x keep their kits as **Classic kits**: Accordions, Continue Shopping, Custom Product Tabs, Empty Cart, Mailchimp, Product Sorting Options, Products Per Page, Sequential Order Numbers and WooCommerce Customizer. They get bug fixes but no new features, and they only work with the classic cart and checkout.

= Need a kit we don't have? =

Open a topic in the [support forum](https://wordpress.org/support/plugin/wootoolkit/) and tell us what your store needs.

== Installation ==

1. Install and activate WooCommerce.
2. Install WooToolkit from Plugins > Add New, or upload the plugin folder to `/wp-content/plugins/`, and activate it.
3. Open WooToolkit > Kits in the admin menu and switch on the kits you need. Each kit has its own settings page, linked from its card.

== Frequently Asked Questions ==

= Does it work with the Cart & Checkout blocks and HPOS? =

Yes. Wholesale prices, Catalog mode, Request a quote and Checkout fields support both. WooToolkit tells WooCommerce which features it supports based on the kits you have switched on. The Classic kits support only the classic cart and checkout, and Sequential Order Numbers does not support HPOS.

= How do I make someone a wholesale customer? =

Switch on the Wholesale prices kit, then edit the user and change their role to "Wholesale customer".

= How does a customer pay for a quote? =

When you choose "Send quote to customer" on the order, WooCommerce's pay-for-order link is emailed to them. They pay with any payment method your store offers, and the order then moves to Processing (or On hold) like any other order. Guests confirm their email address before paying.

= Can shoppers request a quote for products they cannot buy? =

Yes. That is what Catalog mode with the "Add to quote" button is for.

= Does Catalog mode stop people from buying through add-to-cart links? =

Yes. Catalog products are unpurchasable in WooCommerce itself, so `?add-to-cart=` links, the Store API and carts saved earlier are all refused.

= I used WooToolkit 1.x. What happens when I update? =

Every kit you had switched on stays on as a Classic kit, with its settings. The 1.x Catalog kit is replaced by the new Catalog mode kit and your settings are carried over. It is switched on only if catalog mode was on in 1.x. Kits are now managed in the WooToolkit menu (WooToolkit > Kits), and each Classic kit's settings are linked from its card and from WooToolkit > Settings > Classic kits.

= Does WooToolkit store personal data? =

Quote requests are stored as WooCommerce orders, with the name, email, phone, company and message the shopper enters. They are covered by WooCommerce's personal data export and erasure tools. Wishlists are stored with the customer's account; a guest's wishlist is linked to a random cookie, not to their name or email, and is deleted after 30 days without changes (a setting). Wishlists are included in the personal data export and erasure tools, and deleted with the user. WooToolkit does not send data to external services, except the Classic Mailchimp kit, which sends the emails of customers who opt in at checkout to your Mailchimp list. Nothing is deleted when you delete the plugin unless you switch on WooToolkit > Settings > Privacy and data > "Delete all WooToolkit data".

== Screenshots ==

1. The Kits page: switch on the kits your store needs (WooToolkit > Kits).
2. Wholesale prices: a wholesale customer sees the wholesale price with the retail price crossed out.
3. Wholesale prices: wholesale price on the product, per category and store-wide.
4. Catalog mode settings on its own page: who, which products, prices, purchases and the replacement button.
5. Catalog mode on a product page, with "Add to quote" instead of Add to cart.
6. The quote page: the shopper's quote list and request form.
7. A quote in the order screen, with "Send quote to customer".
8. The customer's quote email with the link to pay.
9. The WooToolkit dashboard: kits that are on, compatibility and anything that needs your attention.

== Changelog ==

= 2.0.0 =
* New: WooToolkit has its own admin menu: a Dashboard, a Kits page with instant on/off switches, a settings page for every kit, Settings (who can manage, import/export, reset, data on uninstall) and Help. It replaces the old Installed Kits screen.
* New: Kit framework and registry. WooToolkit declares HPOS and Cart & Checkout block compatibility based on the kits you actually have switched on.
* New: Wholesale prices kit. A Wholesale customer role with per-product, per-variation, per-category or store-wide wholesale prices, in classic templates, the blocks, the Store API, the cart and checkout.
* New: Catalog mode kit, replacing the 1.x Catalog kit. Hide prices and stop purchases for everyone, guests, or everyone except wholesale customers, on all products, chosen categories or chosen products. Purchases are refused by WooCommerce itself, so add-to-cart links and the Store API are blocked too. 1.x Catalog settings are carried over.
* New: Request a quote kit. Shoppers add products to a quote list and send a request; each quote is a WooCommerce order with the status "Quote requested". Edit the prices, choose "Send quote to customer", and the customer pays through WooCommerce's pay-for-order page. Includes a Quote block and [wootoolkit_quote] shortcode, two emails, and an "Add to quote" button for Catalog mode.
* New: Checkout fields kit. Edit label, placeholder, required, hidden and order of the built-in checkout fields, and add text, text area, dropdown, checkbox, email, phone and number fields to the contact, address or order section of the Checkout block and the classic checkout.
* New: Wishlist kit. A heart on product pages and loops for guests and customers, a wishlist page and block, a My Account page, share links, a header counter and REST endpoints (wootoolkit/v1/wishlist). Guest lists are merged on login and cleaned up after 30 days.
* New: Variation swatches kit. Colour, image and label swatches for product options on the product page, with greyed-out unavailable combinations and out-of-stock styles.
* New: PDF invoices & packing slips kit. PDF invoices attached to order emails, sequential invoice numbers, packing slips, and downloads for you and your customers.
* Changed: The 1.x kits become "Classic kits" (bug fixes only). Their settings screen is linked from their cards and from WooToolkit > Settings > Classic kits.
* Changed: Fresh installs start with no kits switched on. Upgrades from 1.x keep every kit that was on.
* Changed: WooCommerce is now a required plugin. Without it WooToolkit shows a notice instead of deactivating itself.

= 1.0.3 =
* Security: Kit activation and bulk actions now require a nonce and the manage_options capability.
* Security: Fixed a reflected XSS on the Settings screen through the tab parameter.
* Security: Custom Product Tabs now sanitises the tab title, filters tab content for users without the unfiltered_html capability, and escapes output.
* Security: The Empty Cart link now requires a nonce, so other sites cannot empty a shopper's cart.
* Security: Products Per Page only accepts the values configured in its settings.
* Fix: Mailchimp no longer stores customer emails in the database. It never re-subscribes contacts who unsubscribed, and an invalid API key can no longer break checkout.
* Fix: Removed create_function() and utf8_encode(), which fail on modern PHP.
* Fix: Listing kits outside wp-admin (for example from WP-CLI or cron) no longer causes a fatal error on PHP 8.
* Security: Continue Shopping now escapes its link and only returns shoppers to pages on your own site.
* Fix: Catalog Mode escapes its custom button and no longer uses the deprecated product ID property.
* Fix: Redirects in wp-admin (including "Settings saved" after saving kit settings) no longer fail. Two kit files printed a stray space before any output.
* Fix: Settings scripts now load only on WooToolkit screens.
* Fix: Removed PHP 8.2 dynamic-property deprecation notices and PHP warnings from unconfigured kits.
* New: Declared HPOS and Cart & Checkout block compatibility to WooCommerce.
* Requires WordPress 6.0+ and PHP 7.4+.

= 1.0.2 =
* Fixed: Minor bug issue
* Code cleanup

= 1.0.1 =
* Fixed: Required plugin active validation issue
* Code optimized

= 1.0 =
* Initial release

== Upgrade Notice ==

= 2.0.0 =
Major update with seven new kits. Every 1.x kit you use keeps working as a Classic kit, and your Catalog settings carry over. WooCommerce is now required. Please update a staging site first.

= 1.0.3 =
Security release. Please update.

=== Recurrente for WooCommerce ===
Contributors: recurrente
Tags: payments, payment gateway, recurrente, guatemala, subscriptions
Requires at least: 6.0
Tested up to: 7.0
Requires PHP: 7.4
Stable tag: 0.1.5
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Accept cards, bank transfers, installments and subscriptions in Guatemala through Recurrente's hosted checkout.

== Description ==

Accept payments in your WooCommerce store with [Recurrente](https://recurrente.com),
the payments platform for Guatemala. The buyer pays on Recurrente's secure hosted
checkout (cards, bank transfers, installments and subscriptions) and WooCommerce
reconciles the order automatically via webhooks.

Features:

* Secure hosted checkout — PCI compliance is handled by Recurrente.
* Itemized checkout: every product and the shipping cost appear as line items.
* Configurable checkout: choose active payment methods, installment options and dynamic (per-method) pricing.
* Customer details are prefilled on the checkout.
* Subscriptions (requires the WooCommerce Subscriptions extension).
* Compatible with High-Performance Order Storage (HPOS).
* Works with both the block-based checkout (WooCommerce 8.3+ default) and the classic shortcode checkout.
* Separate TEST and LIVE keys, webhook endpoints and signing secrets.
* Recover pending paid orders via authenticated API checks on return, in order actions, and in bounded scheduled jobs.
* End-to-end sandbox payments with simulated webhooks.

== External services ==

This plugin connects to the Recurrente API (https://app.recurrente.com/api) to
create payment sessions. When an order is placed it sends the buyer's billing
details (name, email, phone and address) and the order line items (products,
quantities and amounts) to Recurrente, which are required to prefill and charge
the hosted checkout. Payment notifications (webhooks) are delivered by
Recurrente through Svix (https://www.svix.com/). Pending orders can also trigger
authenticated read-only checkout and intent lookups on buyer return, from the
admin order actions, or through Action Scheduler (WP-Cron fallback). These checks
verify the original payment and never initiate another charge. Simulated TEST
payments without a retrievable intent still require their signed webhook.

The plugin also reports connection, disconnection, version and health to
https://app.recurrente.com/api/plugin_events. These reports include the store
name and domain, plugin version and error category; WordPress, WooCommerce and
PHP versions are included in the User-Agent. They do not include order amounts
or buyer data, and failures do not block checkout.

* Terms of service: https://recurrente.com/terminos
* Privacy policy: https://recurrente.com/privacidad

== Installation ==

1. Upload the plugin to `/wp-content/plugins/recurrente-for-woocommerce` or install it
   from the WordPress dashboard.
2. Activate it under "Plugins".
3. Go to WooCommerce → Settings → Payments → Recurrente and configure your TEST and LIVE secret keys.
   Saving the settings automatically registers a separate webhook endpoint for each configured
   environment — no manual webhook setup is needed.

== Screenshots ==

1. Recurrente as a payment method on the WooCommerce checkout (block-based checkout).
2. Plugin settings under WooCommerce → Settings → Payments → Recurrente.

== Frequently Asked Questions ==

= In which countries does it work? =

Recurrente operates in Guatemala. Supported currencies are GTQ and USD.

= Do I need an SSL certificate? =

Yes. WooCommerce and Recurrente require HTTPS to process payments in production.

= How do I test before going live? =

Enable Test mode under WooCommerce → Settings → Payments → Recurrente and add your TEST secret key.
Use card 4242 4242 4242 4242 for a successful test payment. Recurrente sends simulated webhooks to the
TEST endpoint, so your WordPress site must have a public URL to verify the complete order flow.

== Changelog ==

= 0.1.5 =
* Add: every API request asks for the version the plugin was written for, so upgrading your account's API version does not change what the plugin receives.

= 0.1.4 =
* Add: recurrente_checkout_item_tax_category filter to classify checkout items as service or good.
* Fix: recover paid orders whose webhook was not applied, on buyer return, from order actions and in scheduled checks.
* Fix: bind paid webhooks to the checkout attempt and environment that created them.
* Fix: honor negative fees and reconcile the checkout total with the WooCommerce order total.

= 0.1.3 =
* Fix: synchronize subscription pause and reactivation with current lifecycle webhooks.
* Fix: reconcile reminder checkout renewal payments using verified subscription metadata.
* Fix: retry failed local refund creation and resolve signed refunds through their original intent checkout.

= 0.1.2 =
* Fix: accept current intent.* payment webhooks alongside legacy payment_intent.* events.
* Fix: deduplicate subscription renewal orders by payment attempt, including concurrent deliveries.
* Fix: apply confirmed partial refunds for their exact amount, once per refund ID.
* Add: report plugin connection, version and health to Recurrente without blocking checkout.

= 0.1.1 =
* Fix: the checkout's back link returns to the order pay page instead of cancelling the order.

= 0.1.0 =
* Initial release: hosted checkout, itemized checkout, webhooks and subscriptions.

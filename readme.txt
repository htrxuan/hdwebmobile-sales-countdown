=== HDWebmobile Sales Countdown ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: countdown, sale timer, scarcity, stock countdown, countdown timer
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add sale countdown timers and honest low-stock labels to products. The "only N left" figure is always read live from your real stock levels.

== Description ==

HDWebmobile Sales Countdown adds three small pieces of urgency to your store:

* **A per-product sale countdown** on products whose sale has a scheduled end date -- "Sale ends in 02:14:09", ticking down.
* **A store-wide countdown bar** -- set an end time and a line of text; the bar shows the countdown and hides itself when the time passes.
* **A low-stock label** -- "Only 3 left in stock" on products with managed stock at or below a threshold you choose.

= Key Features =
* Per-product sale countdown, driven by WooCommerce's own "Sale price dates"
* Optional store-wide countdown bar with your own end time and text
* Live low-stock label with a configurable threshold and label template ({n} = real stock)
* Works on the classic product template and block-based product templates
* No custom database table, no AJAX, no front-end input

= Technical & Security Highlights =
* **Safe labels.** Timer text is set only on the settings page, cleaned on save and escaped on display.
* **Real stock only.** The "only N left" number is always the product's real WooCommerce stock. If stock is not managed, no number is shown.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-sales-countdown/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-sales-countdown/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-sales-countdown` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Sales Countdown** to set your labels, threshold, and (optionally) a store-wide countdown.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
It works on the classic product template and on block-based product templates.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Per-product sale countdown =
Set a "Sale price" and a "Sale price dates" end date on a product (Product data > General). While the sale is active, the countdown shows automatically.

= 2. Store-wide bar =
On the Sales Countdown tab, set "Ends at" to a date and time and enter the bar text. Clear "Ends at" to remove the bar.

= 3. Low-stock label =
Enable "Low-stock label", set a threshold (e.g. 8), and a label using `{n}` where the live stock count should appear.

== Screenshots ==

1. A sale countdown and low-stock label on a product page.
2. The store-wide countdown bar.
3. The Sales Countdown settings tab under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: per-product sale countdown, store-wide countdown bar, and a live-stock low-stock label -- all labels admin-only and escaped, the stock number always read from real stock.

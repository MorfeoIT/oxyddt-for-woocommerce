=== OxyDDT – Italian Delivery Notes (DDT) for WooCommerce ===
Contributors: oxysoft
Tags: woocommerce, ddt, delivery note, italy, shipping
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 0.2.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Issue Italian delivery notes (DDT) from WooCommerce orders: partial fulfilment, protected numbering and documents that cannot change.

== Description ==

WooCommerce can print a packing slip. An Italian shop needs a documento di
trasporto: a numbered document, issued in sequence, that says what left the
warehouse, when, in whose care, and against which order.

OxyDDT is built around the part that generic delivery-note plugins leave out —
sending part of an order today and the rest next week, and knowing at a glance
what is still owed.

* Create a delivery note from an order, choosing how much of each line goes out
* More than one note per order, with the remaining quantities worked out for you
* Numbering that cannot produce the same number twice, however many people are
  issuing at once
* An issued document does not change, even if the order or the customer's
  address does afterwards
* A PDF you can print, download or email
* A register of everything issued, searchable and filterable
* Built for WooCommerce's high-performance order storage (HPOS)

= What this plugin does not claim =

OxyDDT is designed around the Italian rules for delivery notes, including the
framework of D.P.R. 472/1996. It is a tool for producing documents, not tax
advice, and no claim is made here that using it makes a shop compliant with
anything. Have your accountant look at the fields before you start issuing.

= What is not in it =

Electronic invoicing, FatturaPA XML, sending to the SdI, bookkeeping, courier
integrations, label printing and digital preservation are all out of scope.

== Installation ==

1. Install and activate WooCommerce 8.2 or later.
2. Install and activate OxyDDT.
3. Go to WooCommerce → DDT → Settings and fill in the sender.

== Frequently Asked Questions ==

= Does it work with the new order storage (HPOS)? =

Yes. The plugin never reads WooCommerce's order tables directly; it goes through
WooCommerce's own API, which is what makes it work either way.

= Can I issue several delivery notes for one order? =

That is what it is for. Each note records what it took, and the order shows what
is still to go out.

= Does deleting the plugin delete my documents? =

No, unless you turn that on in the settings first. Delivery notes are accounting
records and the default is to leave them alone.

== External services ==

This plugin is not in the WordPress.org directory, so it asks the site it is distributed from, oxywp.com, whether a newer version exists.

* What is requested: one small file, https://oxywp.com/downloads/oxyddt-for-woocommerce.json, when WordPress checks for updates (about twice a day) and when you open the Updates screen. When you choose to update, the new package is downloaded from the same site and compared with its published checksum before it is installed.
* What is sent: the plugin's name and version, in the User-Agent of the request. Nothing about your site: no address, no email, no usage data. As with any request, the server sees the IP address it comes from.
* How to switch it off: add `define( 'OXYWP_DISABLE_UPDATE_CHECKS', true );` to wp-config.php. The plugin then asks nothing at all, and new versions are installed by hand.

oxywp.com is run by Oxysoft. Privacy policy: https://oxywp.com/privacy.html

== Changelog ==

= 0.2.2 =
* Updates arrive on their own. This plugin is not in the WordPress.org directory, so until now a site was never told that a new version existed: from this one on WordPress shows it on the Plugins screen like any other update, and the package is checked against its published checksum before it is installed. "External services" below says exactly what is asked and how to switch it off.
* The HTML parser bundled with the PDF engine is updated to masterminds/html5 2.15.1, which closes the security advisories published against the version shipped until now.
* The Italian translation is loaded on WordPress 6.5 and 6.6 as well: there the plugin stayed in English, because those versions do not look inside a plugin for its language files.
* Tested with WordPress 7.2 and WooCommerce 11.4.

= 0.2.1 =
* Translations are asked for when WordPress is ready to give them. Asking earlier left a notice in the log on every admin page.
* The register sorts on an index, so it stays quick on a shop with tens of thousands of delivery notes.

= 0.2.0 =
* Prices on the delivery note, when a shop wants them: off by default, because a delivery note is not an invoice and most of them are handed to a courier.
* Your own reasons for transport, added to the nine built in. Removing one never changes a delivery note already issued under it.
* The carriers you use often, offered beside the field rather than instead of it: the courier used once this year is still typed straight in.
* Copies on the email: Cc and Bcc, separated however they were pasted. The log records the copies and counts the blind ones without naming them.
* Delivery notes attached to the WooCommerce emails a shop names, and to no others. Only issued ones, and nothing at all until somebody asks.
* A delivery note that covers more than one order is shown and no longer saved from the single-order screen, which would have kept one order's goods and dropped the rest.

= 0.1.0 =
* Delivery notes issued from WooCommerce orders through WooCommerce's own API: the plugin never reads its order tables, so it works whichever way a shop stores them.
* Partial fulfilment: several delivery notes per order, with what is ordered, what has gone out, what is held by another draft and what is still available worked out per line.
* A cancelled document ships nothing and gives its quantities back to the order; a draft holds goods without sending them; a draft being edited does not count against itself.
* Numbering handed out by the database, in one statement under a row lock, with a unique index behind it and a retry if a number is ever refused.
* A number belongs to the year printed on the document: one dated the 31st of December and issued on the 2nd of January counts against the old year.
* Your own number format, leading zeros, yearly reset, and a starting number for a shop arriving from another system.
* An issued document refuses every change: correcting one means cancelling it, with a reason, and issuing another. Both stay in the register.
* The sender, the recipient and the place of delivery are copied onto the document as it is issued, so editing the order afterwards does not rewrite a delivery note already printed.
* A4 PDF with the shop's logo, rendered once when the document is issued and archived with its SHA-256, so the shop's copy and the customer's are the same file.
* Downloads and printing go through an endpoint that checks a capability and a nonce; nothing links to the file directly.
* Manual email with the PDF attached, addressed to the customer as the document froze them. Nothing is ever sent automatically.
* A register of everything issued, filtered by year and month, number range, reason, carrier and state, and searched by number, customer or order.
* Seven separate capabilities, granted per role and re-granted when the list changes.
* An append-only log: who issued what, who cancelled what and why, who moved the counter.
* Italian translation included.
* Compatible with WooCommerce high performance order storage: the whole test suite runs twice, once with orders in the posts table and once with HPOS.
* Nothing is removed when the plugin is switched off, and nothing on uninstall unless the shop turns that on first.
* No telemetry: the plugin sends nothing about the shop to any server of ours.
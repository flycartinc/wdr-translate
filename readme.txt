=== Discount rules : Translation compatibility ===
Contributors: flycart
Tags: discount rules, translation, wpml, loco translate, multilingual
Requires at least: 7.1
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 3.0.0
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Translate the texts you type in Discount Rules — rule titles, labels, messages, badges — with WPML String Translation or Loco Translate.

== Description ==

An add-on for Discount Rules for WooCommerce. Discount Rules' own strings (buttons, notices, admin screens) translate like any
plugin's, with a language pack or a `.po` file. The texts you type yourself — a rule title, a discount label, the "You saved"
text, a sale badge — live in your database, so a translation plugin never finds them. This add-on hands them over:

* **WPML String Translation** — the texts register by themselves whenever you save a rule, duplicate a rule or save the
  settings, under the domain **woo-discount-rules**. A text no rule or setting uses any more is taken out again, with its
  translations. The add-on's page has an **Update Dynamic Strings for WPML** button for everything at once (after an import or
  a migration, or when you turn WPML on later). The shop shows each page's language; emails go out in the order's language.
* **Loco Translate** — the texts join Loco's template for Discount Rules: *Loco Translate → Plugins → Discount Rules for
  WooCommerce → Edit template* → **Sync**, then Sync your language file and translate them there. The shop shows the site
  language.

Texts it hands over:

* **Rules:** title, description, discount label (product and cart rules), bulk and bundle range labels, discount bar text,
  subtotal and quantity promotion messages, coupon-condition code.
* **Settings:** the "You saved" text, the discount table's column names, the free shipping title, the combined discount label,
  the applied-rule message, both sale badges.
* **Add-ons screen:** the add-ons' names and descriptions.

The add-on translates nothing itself: you translate in WPML or Loco, and Discount Rules shows the translation wherever the text
appears — product page, cart, checkout (classic and block), order page and emails.

Requirements: WooCommerce 11.3 or later and Discount Rules 3.0 or later (Free or Pro) running in v3 mode. The discount bar, the
free shipping title and the coupon condition are Discount Rules Pro features.

== Installation ==

1. Install and activate WooCommerce and Discount Rules (3.0 or later).
2. Install and activate WPML with String Translation, or Loco Translate.
3. Upload the add-on in **Plugins → Add New → Upload Plugin** and activate it.
4. Open **Discount Rules → Add-ons → Translation**.
5. WPML: save your rules and settings, or press **Update Dynamic Strings for WPML** once; then translate them in
   **WPML → String Translation**, domain **woo-discount-rules**.
   Loco Translate: **Edit template → Sync → Save**, then your language file → **Sync**, and translate.

== Frequently Asked Questions ==

= I changed a text and its translation is gone. =

Discount Rules looks a translation up by the exact text. A changed text is a new string: translate it again. With WPML the old
string is removed unless another rule or setting still uses it.

= A text I added does not show in Loco Translate. =

Loco only reads Discount Rules' template. After you add or change a text, open *Edit template* → **Sync** → **Save**, then Sync
your language file. A plugin update replaces the template, so Sync again after one.

= Two fields have the same text. =

They are one string with one translation.

= What about placeholders such as {{title}} or {{total_discount}}? =

Keep them in the translation exactly as they are; a placeholder left out does not show its value.

= Does it work with Discount Rules v2? =

No. It needs Discount Rules 3.0 running in v3 mode; in v2 mode it does nothing and says so on the admin screens.

== Changelog ==

= 3.0.0 =
* Runs only when Discount Rules v3 runs (past its minimum requirements, never in v2 mode).
* Requires WordPress 7.1, PHP 8.1, WooCommerce 11.3 and Discount Rules 3.0.
* Improved dependency checks with admin notices (PHP, WordPress, WooCommerce, Discount Rules v3).
* Plugin no longer removes other plugins' admin notices.
* Hardened and de-duplicated dynamic string extraction.
* Reworked settings screen with toast notifications.
* Activation/deactivation/uninstall handled by a dedicated lifecycle class.

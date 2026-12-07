=== Editorial Trust – Author Profile System ===
Contributors: marketingagencypro
Tags: author box, reviewed by, fact check, e-e-a-t, schema
Requires at least: 6.0
Tested up to: 6.8
Requires PHP: 7.4
Stable tag: 2.9.0
License: GPLv2 or later

Author, Edited by, Reviewed by and Fact checked bylines, author box, expert profiles, sources and author schema.

== Description ==

Settings: Editorial Trust in the WordPress admin menu. Full history: Editorial Trust → What's new.

== Changelog ==

= 2.9.0 – 2026-12-07 =
* Automatic "Last updated" (Settings → General): set to today whenever a published article is updated, with a "Keep the current date this time" tick box in the article.
* "What changed" note in the article: saved to the Update history and, if switched on, shown after the Last updated date.
* Author bar label can say "Written by" (Settings → Display).
* Theme date line: adds "Last updated: [date]" after the published date in Elementor, Breakdance, Beaver Themer and most themes. New [etp_dates] shortcode.
* Click tracking on the "Ask" button: clicks per article on the Dashboard, GA4 event ask_expert_click and a dataLayer event for Google Tag Manager.
* Needs attention: Dashboard list of articles with no reviewer, no sources or not updated for a while, and experts missing a photo or bio. Can be emailed weekly or monthly.

= 2.8.0 – 2026-12-05 =
* New setting "Updated label" (Settings → Display): change the word before the updated date, e.g. "Last updated".
* New setting "Published date": also show the published date in the byline, e.g. "Published 26 Oct 2026 · Last updated 5 Dec 2026".

= 2.7.0 – 2026-11-16 =
* Automatic updates from GitHub: new versions show as "Update available" on the Plugins screen (and Network Admin on multisite), with one-click Update now and optional auto-updates.

= 2.6.0 – 2026-11-16 =
* Page builders (Breakdance, Bricks, Elementor, Beaver Themer, Divi, Oxygen): the automatic bar, sources box, author box and "Ask" box are moved into the post content area, so they no longer show above the hero or full width.
* New optional setting "Post content area" (Settings → Display) for builders that are not detected.

= 2.5.1 – 2026-11-16 =
* Drop-in safe for sites that use the Editorial Trust code snippet: the new "About the authors" box is now off until it is switched on (Settings → Display), so the plugin looks exactly like the snippet after the switch.

= 2.5.0 – 2026-11-13 =
* New What's new page with the full version history.
* "Changelog" link next to the plugin on the Plugins page.
* After an update, a notice says which version is installed, with a link to what changed.
* readme.txt and CHANGELOG.md included in the plugin folder.

= 2.4.0 – 2026-11-13 =
* Tools: export all experts to a .json file and import them on another site (details, links and profile photos; team pages matched by page address).

= 2.3.0 – 2026-11-13 =
* Custom profile URL: new "Open this link in a new tab" option (ticked automatically for links to another website).
* Existing team page list shows published pages only, under their parent page (e.g. Meet the Team → Luke Kane).
* Example names changed to John / John Doe.

= 2.2.1 – 2026-11-12 =
* Article cards on profile and team pages say "Published" unless a real "Last updated" date is set.

= 2.2.0 – 2026-11-12 =
* New Editorial Trust admin menu: Dashboard, All experts, Add expert, Settings, Skin & design, Tools, Help.
* Dashboard with coverage figures, setup checklist, latest articles without an author and an expert table.
* Skin & design page with Brand CSS code editor and live preview (desktop, tablet, mobile).
* Tools: CSV import of author / editor / reviewer / fact checked (with preview), CSV export, bulk assign, settings and skin export / import.
* Posts list: Editorial trust filter (no author, no reviewer, not fact checked, complete) and Bulk Edit fields.

= 2.1.1 – 2026-11-11 =
* Fix: "How we checked" panel could be cut off when page scripts load late (caching plugins).

= 2.1.0 – 2026-11-11 =
* "Edited by" role, "About the authors" box, "Published" label until a real update date is set.
* Brand CSS setting, bold lead-ins and heading options for the fact check list.

= 2.0.0 – 2026-11-11 =
* First plugin release, built from the Editorial Trust code snippet (runs alongside it safely; the snippet pauses itself).

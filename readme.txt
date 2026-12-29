=== FX Shortcodes ===
Contributors: butterflymedia
Donate link: https://buymeacoffee.com/wolffe
Tags: classicpress, shortcodes, blocks, layout, columns
Requires at least: 2.5
Requires PHP: 8.0
Requires CP: 2.5
Tested up to: 2.7.3
Stable tag: 1.0.7
License: GNU General Public License v3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Block-style page layouts for ClassicPress, delivered as shortcodes. Replaces Gutenberg layout blocks with one nestable `[element]` tag.

== Description ==

ClassicPress dropped the Gutenberg block editor in favour of the Classic editor — but that leaves a gap: the layout primitives that came with blocks (cover, columns, media + text, buttons, accordions, decorative lines, and so on) disappear with it. Themes still know how to style `alignfull` / `alignwide`, but there's no easy way to author those layouts in a Classic post.

FX Shortcodes fills that gap. Every layout block you'd reach for in Gutenberg is available as a shortcode, with the same visual result and the same alignment classes — but authored as plain `[element]` tags inside the Classic editor.

Find more tools at [ClassicPress Plugins](https://getbutterfly.com/classicpress-plugins/).

No JavaScript, no block editor, no React. Just one shortcode and a stylesheet.

= How it works =

Everything goes through a single shortcode: `[element]`. The `type` attribute picks the layout. Self-closing void blocks use a trailing slash (`[element type="spacer" height="3rem" /]`).

Because the plugin parses `[element]` itself (innermost-first, before WordPress' shortcode regex runs), same-name nesting works — you can drop an `[element type="group"]` inside another `[element type="group"]` without WordPress closing on the first `[/element]`.

= Available types =

* `cover` — full-bleed hero with background image (`<img>`), overlay
* `group` (alias `section`) — generic container with optional flex / grid layout
* `columns` + `column` — equal or asymmetric column rows
* `details` (alias `accordion`) — native `<details>` element
* `media-text` (alias `mediatext`) — image on one side, text on the other; supports "crop image to fill"
* `button` — `<a>` or `<button>` with fill / outline / text variants and OKLCH hover
* `card` — image + title + body, optionally a whole-card link
* `sticky` (alias `note`) — post-it style panel (rotation, aspect ratio, shadow)
* `spacer` — invisible vertical or horizontal gap (void)
* `separator` (alias `hr`) — thematic break with style variants (void)
* `line` (alias `colored-line`) — decorative striped / dotted / shaded line (void)

Additionally, two standalone tags are registered outside `[element]` (see **Settings → FX Shortcodes**): `[sticky]` (legacy import parity) and `[fx_google_map]` for a responsive Google Maps iframe from Google's embed URL.

All types share a common attribute set: `width` (`full` / `wide` / CSS length), `align`, `vertical-align`, `background-color`, `padding`, `margin`, `gap`, `border-radius`, `shadow`, and more — plus a few type-specific ones.

The full reference, with code samples for every shortcode, lives in the admin under **Settings → FX Shortcodes**.

== Installation ==

1. Upload the `fx-shortcodes` folder to `/wp-content/plugins/`.
2. Activate the plugin from the Plugins screen.
3. Open **Settings → FX Shortcodes** for the full reference and code samples.

== Frequently Asked Questions ==

= Does this require Gutenberg? =

No. The plugin runs in the Classic editor and outputs plain HTML on the front end. No block editor, no JavaScript.

= Will the shortcodes nest? =

Yes. The plugin uses its own innermost-first parser, so an `[element]` inside an `[element]` is supported — including same-type nesting (group inside group, columns inside columns).

= What about WordPress? =

It works on WordPress too — the codebase has no ClassicPress-only dependencies — but the target audience is ClassicPress users who use the Classic editor and want layout primitives without blocks.

== Changelog ==

= 1.0.7 =
* Security: visitors can no longer use `[element]` in comments
* Security: `[fx_google_map]` only accepts Google's own domains
* Fixed: several classes in `class="one two"` are kept as separate classes

= 1.0.6 =
* Confirm compatibility with ClassicPress 2.7.3.

= 1.0.5 =
* Update documentation and CSS coding-standard formatting.

= 1.0.4 =
* Confirm compatibility with ClassicPress 2.7.2.
* Add links to ClassicPress Plugins and the donation page.

= 1.0.3 =
* Cover `background` renders as an `<img>` (LCP-friendly) instead of CSS `background-image`.
* Remove cover `parallax` attribute (no longer supported).
* Remove bundled `docs/` demo fragment; use **Settings → FX Shortcodes** for reference.

= 1.0.2 =
* Add `[fx_google_map]` Google Map embed shortcode.

= 1.0.1 =
* Require PHP 8.0+ (was 8.5).
* Plugins screen Help link opens documentation under Settings → FX Shortcodes.
* Documentation screen styling refresh (table of contents, header actions, tables).
* Document `sticky` / `note` in the reference UI.
* **docs/SHORTCODE-DEMOS.txt** — copy-paste HTML fragment for ClassicPress pages with live previews and entity-encoded textarea snippets.

= 1.0.0 =
* Initial release.

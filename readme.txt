=== Accepta ===
Contributors: wpdino
Requires at least: 5.0
Tested up to: 6.9
Stable tag: 1.1.7
Version: 1.1.7
Requires PHP: 7.4
License: GNU General Public License v2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A beautiful and flexible WordPress theme that works perfectly with Elementor page builder for creating stunning websites.

== Description ==

Accepta is a modern, clean, and highly customizable WordPress theme designed to work seamlessly with the Elementor page builder. Built by WPDINO, this theme provides a solid foundation for creating professional websites with ease.

**Key Features:**
* **Elementor Compatible** - Fully optimized for Elementor page builder
* **Customizer Options** - Extensive customization options through WordPress Customizer
* **Responsive Design** - Mobile-first approach ensuring your site looks great on all devices
* **Typography Control** - Advanced typography controls with Google Fonts integration
* **Layout Options** - Flexible layout options including sidebar positions and container width
* **Sticky Header** - Optional sticky header functionality
* **Footer Customization** - Customizable footer with widget areas and social media integration
* **Modern Design** - Clean, minimalist design with attention to detail
* **Performance Optimized** - Lightweight and fast-loading theme

Perfect for business websites, portfolios, blogs, and any type of website that requires flexibility and professional appearance.

== Installation ==

1. Upload the theme files to `/wp-content/themes/accepta` directory, or install the theme through the WordPress themes screen directly.
2. Activate the theme through the 'Themes' screen in WordPress.
3. Navigate to Appearance > Customize to configure the theme settings.
4. Install and activate Elementor page builder for the best experience (optional but recommended).

== Frequently Asked Questions ==

= Is Accepta compatible with Elementor? =
Yes! Accepta is fully compatible with Elementor page builder and is optimized to work seamlessly with it.

= Can I customize the theme colors? =
Yes, you can customize colors through the WordPress Customizer under the Colors section.

= Does Accepta support custom logos? =
Yes, Accepta supports custom logos through the WordPress Customizer under Site Identity.

= Can I change the layout of the site? =
Yes, you can customize the container width, sidebar position, and content spacing through the Layout section in the Customizer.

= Does Accepta support sticky header? =
Yes, Accepta includes an optional sticky header feature that can be enabled or disabled through the Customizer under Header section.

= Is Accepta translation ready? =
Yes, Accepta is translation ready and includes .pot file for translations.

= What widgets are included? =
Accepta includes standard WordPress widgets and is compatible with all WordPress widgets and plugins.

== Changelog ==

= 1.1.7 - 2026-12-10 =
* Added Customizer options for related product count and columns on single product pages (defaults unchanged).
* Added single post display options for date, author, and categories/tags (defaults match previous behavior).
* Improved blog archive controls with separate options for categories or tags and the comments link on archives.

= 1.1.6 - 2026-11-18 =
* Fixed a PHP parse error in the post content template that could break blog and archive views.

= 1.1.5 - 2026-11-18 =
* Added optional selective loading for theme WooCommerce CSS (WooCommerce > General; off by default).
* Added blog archive display options for date, author, categories, featured images, and grid image aspect ratio (defaults match previous behavior).
* Added optional BreadcrumbList structured data when theme breadcrumbs are enabled (off by default).
* Improved minicart offcanvas accessibility (dialog semantics, focus trap, and focus return).

= 1.1.4 - 2026-10-16 =
* Added Blog archive layout options in the Customizer.
* Added optional site-wide breadcrumbs (Layout section), including shop and product pages when enabled.
* Added an optional back to top button in the Layout section.
* Added a WooCommerce sale badge style option (Sale! text or percentage off).
* Added optional related posts on single blog posts (Blog > Single Post).
* Fixed hero text jumping when the sticky header shrinks on scroll.

= 1.1.3 - 2026-09-11 =
* Added a sticky Add to cart bar on single product pages that appears after the main buy button scrolls out of view.
* Added a Customizer option under WooCommerce > Single Product to enable or disable the sticky Add to cart bar.
* Sticky Add to cart now adds the product with AJAX and opens the cart panel when the item is added.

= 1.1.2 - 2026-08-07 =
* Fixed top-level menu links not working on touch devices by removing a conflicting leftover navigation script.

= 1.1.1 - 2026-08-05 =
* Added a WooCommerce Shop style option (Default and Shopline) for the catalog and single product pages.
* Added header cart icon choices (cart, bag, basket, tote) in the Customizer.
* Improved Shopline product cards with tighter image-to-meta spacing and a clearer price and Add to cart layout.

= 1.1.0 - 2026-06-29 =
* Added Scrolled Header Logo option in the Customizer for a separate logo when the sticky header is scrolled.
* Added DinoFolio portfolio integration with archive, single, taxonomy templates, hero layout, and dedicated styles.
* Added sample footer widgets as block widgets on theme activation (About Accepta, About WPDINO, Quick Links, Search).
* Added footer widget preview in the Customizer before theme activation so all four footer columns display sample content.
* Added block editor stylesheet so blockquotes match the frontend card-style design inside Gutenberg.
* Added Customizer Help Guide link on the Accepta dashboard welcome page.
* Updated default social icons to X (fab fa-x-twitter) and refreshed Font Awesome brands webfont assets.
* Footer widget heading underlines and accents now follow the Global Primary Color from the Customizer.
* Fixed entry content button links so .wp-block-button__link and .wp-element-button keep white text on primary backgrounds.
* Fixed blockquote styling mismatch between the block editor and the live site.
* Fixed container side padding so horizontal spacing appears below the combined container width breakpoint.
* Improved Media & Text block content alignment by removing default left padding.
* Fixed mobile header social links display.

= 1.0.8 - 2026-06-18 =
* Added theme.json with a brand color palette, Outfit typography, spacing scale, layout widths, and block editor styles for buttons, links, headings, quotes, and separators.
* Added 55 block patterns for heroes, CTAs, pricing, services, testimonials, contact, blog layouts, and full page templates (Home, About, Services, Pricing, Contact).
* Registered Accepta and Accepta Pages pattern categories and disabled core block patterns to keep the pattern library focused.
* Fixed block pattern markup so buttons and column layouts use valid Gutenberg block structure (resolves "Attempt Block Recovery" errors).
* Global Primary Color from the Customizer now drives buttons, navigation, forms, footer accents, blog links, pagination, and focus states via CSS custom properties.
* Extended Customizer live preview for primary, link, link hover, and visited link colors.
* Replaced hardcoded green accents across theme styles with Customizer-aware CSS variables.
* Updated button hover states to use a brightness filter instead of fixed darken colors.

= 1.0.7 - 2026-05-23 =
* Fixed custom logo display on overlay headers by removing the invert filter that broke colored and light logos.
* Added spacing between the custom logo and site title in the header.
* Added a "Hide Tagline" option in the Header Customizer section (off by default).

= 1.0.6 - 2026-05-20 =
* Fixed hero content alignment so horizontal alignment options in the Customizer now correctly align both content position and text.
* Improved hero alignment output by mapping flex alignment values to logical text alignment values for better LTR/RTL behavior.
* Updated Customizer live preview to apply hero text alignment changes instantly without refresh.
* Removed hard-coded centered hero text CSS that was overriding Customizer alignment settings.

= 1.0.5 - 2026-04-30 =
* Improved search pages so they look cleaner and easier to read, especially when no results are found.
* Improved keyboard navigation by making focus highlights more visible across buttons, links, and form fields.
* Improved loading speed by using smaller optimized CSS and JavaScript files on live websites.
* Fixed mobile header icon order so the cart button appears after the search icon.
* Fixed a mobile issue where the cart button could stay visible when the search overlay is open.
* Reduced extra code output in page source for better performance in production.
* Updated language template file to include all current translatable text.
* Updated compatibility information to use one clear PHP requirement across theme files.

= 1.0.4 - 2026-04-07 =
* Fixed social icon rendering conflicts when Elementor is active by improving Font Awesome enqueue strategy.
* Added "Outfit" to Google Fonts list and normalized font list ordering.
* Updated translation template (.pot) and added translators comments for placeholder strings.
* Increased admin plugin API cache duration to two weeks.

= 1.0.0 - 2025-12-05 =
* Initial release
* Full Elementor compatibility
* Advanced Customizer options
* Typography controls with Google Fonts
* Layout customization options
* Sticky header functionality
* Footer customization options
* Responsive design
* Translation ready

== Credits ==

**Theme Author:** WPDINO
**Author URI:** https://wpdino.com
**Theme URI:** https://wpdino.com/themes/accepta

**Default hero image** (assets/images/accepta-hero-bg.jpg): Free to use. Sourced from PxHere (CC0 Public Domain). Original: https://pxhere.com/en/photo/306

**Font Awesome Free** (assets/fonts/fontawesome):
- Version: 6.4.0
- Project: https://fontawesome.com
- License overview:
  - Icons: CC BY 4.0 (Creative Commons Attribution 4.0 International)
  - Fonts: SIL OFL 1.1 (SIL Open Font License 1.1)
  - CSS/Code: MIT License
- Full license: https://fontawesome.com/license/free
- Local license file: assets/fonts/fontawesome/LICENSE.txt

This theme, like WordPress, is licensed under the GPL.
Use it to make something cool, have fun, and share what you've learned.

== Copyright ==

This theme, like WordPress, is distributed under the terms of the GNU General Public License version 2 or later.

== Support ==

For support, feature requests, and bug reports, please visit:
https://wpdino.com

== Upgrade Notice ==

= 1.1.7 =
Accepta 1.1.7 adds WooCommerce related product controls and single post display options. Archive comments can be toggled separately from categories. All new settings use the same defaults as before.

= 1.1.6 =
Accepta 1.1.6 fixes a template parse error that could break blog and archive views. No settings changes.

= 1.1.5 =
Accepta Lite 1.1.5 adds blog archive meta controls, optional WooCommerce CSS loading, breadcrumb structured data, and minicart accessibility improvements. New options are off or use the same defaults as before so existing sites stay unchanged until you change them.

= 1.1.4 =
Accepta Lite 1.1.4 adds blog archive layouts, optional breadcrumbs, back to top, related posts, and a WooCommerce sale badge percentage option. New options are off or match previous defaults so existing sites stay unchanged until you enable them.

= 1.1.3 =
Accepta Lite 1.1.3 adds a sticky Add to cart bar on single products, with a Customizer toggle and AJAX add that opens the cart panel.

= 1.1.2 =
Accepta Lite 1.1.2 fixes top-level menu links on touch devices.

= 1.1.1 =
Accepta Lite 1.1.1 adds WooCommerce Shop styles (Default and Shopline) and header cart icon choices.

= 1.1.0 =
Accepta Lite 1.1.0 adds DinoFolio portfolio support, scrolled header logo, improved footer widgets, block editor quote styling, and Customizer/dashboard enhancements.

= 1.0.0 =
Initial release of Accepta theme. Enjoy building beautiful websites!

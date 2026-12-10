<div align="center">
  <h1>🗺️ XML Nest Creator</h1>
  <p><strong>A simple, highly customizable and conflict-free XML Sitemap Generator for WordPress.</strong></p>
  
  [![Version](https://img.shields.io/badge/version-1.3.2-blue.svg)](https://wordpress.org/plugins/xml-nest-creator/)
  [![WordPress](https://img.shields.io/badge/WordPress-5.5+-green.svg)](https://wordpress.org)
  [![Tested up to](https://img.shields.io/badge/tested_up_to-7.2-green.svg)](https://wordpress.org)
  [![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4.svg)](https://www.php.net)
  [![License](https://img.shields.io/badge/license-GPLv2-brightgreen.svg)](https://github.com/gunjanjaswal/xml-nest-creator)
  [![Author](https://img.shields.io/badge/author-Gunjan_Jaswal-orange.svg)](https://gunjanjaswal.me)
  [![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)
</div>

<hr>

## ✨ Why XML Nest Creator?

Looking for a **simple XML generator**? XML Nest Creator is the absolute easiest way to generate a `sitemap.xml` file for your WordPress website. Many SEO plugins come with too many complicated or confusing settings. This simple sitemap generator is designed to do exactly one thing perfectly: it creates a clean XML sitemap so that search engines can easily find and index your content.

## 🚀 Key Features

* **🎯 Simple to Use:** Use our easy checkboxes to decide exactly which **Post Types** (Posts, Pages, products) and **Taxonomies** (Categories, Tags) you want in your sitemap.
* **🛡️ No Conflicts:** It safely turns off the default WordPress sitemap (`wp-sitemap.xml`) so you don't have duplicates.
* **🔌 Works with SEO Plugins:** Automatically disables the sitemap feature of **Yoast SEO** and **Rank Math**, while letting you keep all their other helpful SEO features and meta tags. 
* **⚡ Always Up to Date:** Instantly builds your XML sitemap when a search engine asks for it. No messy cron jobs or files required.
* **🗂️ Sitemap Index & Pagination:** Big sites get a `sitemap.xml` index plus per-type sub-sitemaps, automatically split into 2,000-URL chunks.
* **👀 Human-Readable View:** Open the sitemap in a browser and get a clean, branded table (XSL stylesheet) instead of raw XML.
* **📣 robots.txt & IndexNow:** Auto-adds the `Sitemap:` line to `robots.txt` and pings search engines via the modern **IndexNow** protocol whenever you publish.
* **🎚️ Per-Post Control:** Exclude any post, or set its priority and change frequency, from a sidebar meta box.
* **🖼️ Image Sitemap:** Optionally emit each post's featured image as an `<image:image>` entry. Turn on **Content Images** as well to include images found in the post content (up to 100 per post).
* **🙈 Hidden Content Stays Hidden:** Posts set to noindex in Yoast SEO or Rank Math, and password-protected posts, are left out of the sitemap and never sent to IndexNow. On by default.
* **🏠 Homepage Included:** When your front page shows your latest posts, the homepage URL is listed once in the sitemap.
* **🕹️ Clean Settings Page:** Enjoy a fast, simple settings page built right into WordPress without any bloated dashboards!

## 📥 Installation

1. Install it from **Plugins > Add New** (search for XML Nest Creator, or see the [plugin page on WordPress.org](https://wordpress.org/plugins/xml-nest-creator/)), or clone it into your WordPress installation:
   ```bash
   cd wp-content/plugins/
   git clone https://github.com/gunjanjaswal/Xml-Nest-Creator.git xml-nest-creator
   ```
2. Activate the plugin through the **Plugins** menu in WordPress. 
   *(Note: Activating automatically flushes your rewrite rules so `sitemap.xml` works instantly!)*
3. Navigate to **Settings > XML Nest Creator** in your dashboard.
4. Select the post types and taxonomies you want to include.
5. Hit save and visit `yoursite.com/sitemap.xml`!

## 📸 Usage & Configuration

Once activated, simply head over to the settings menu. The plugin automatically fetches all "Public" custom post types and taxonomies installed on your site. If you add WooCommerce or a Custom Post Type later, it will automatically populate as a checkbox!

Under **Sitemap Options** you can set the default priority and change frequency, and switch on or off the image sitemap, content images, hidden content filtering, the `robots.txt` line and IndexNow pings.

## 📋 Requirements

* WordPress 5.5 or higher (tested up to 7.2)
* PHP 7.4 or higher

## 🙋‍♂️ Support & Maintainer

Maintained and developed by **Gunjan Jaswal**.
* 🌍 Website: [gunjanjaswal.me](https://gunjanjaswal.me)
* 📧 Email: [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)
* ☕ Ko-fi: [ko-fi.com/gunjanjaswal](https://ko-fi.com/gunjanjaswal)
* 🐙 GitHub: [@gunjanjaswal](https://github.com/gunjanjaswal)
* 🔌 WordPress.org: [xml-nest-creator](https://wordpress.org/plugins/xml-nest-creator/)

## 📝 Changelog

### 1.3.2
- Moved the "Tested up to" value out of the main plugin file. It now lives only in readme.txt, as WordPress.org requires. No feature changes.

### 1.3.1
- Security: the noindex check no longer turns Rank Math robots meta back into PHP objects, closing a way for post authors to inject objects through a custom field.
- Fix: images inside password-protected posts are no longer listed in the image sitemap.

### 1.3.0
- New: a "Hidden Content" option, on by default. Posts marked noindex in Yoast SEO or Rank Math and password-protected posts are left out of the sitemap and are no longer sent to IndexNow, so search engines are not pointed at pages they are told not to index.
- Fix: when Settings > Reading shows "Your latest posts" on the front page, the homepage URL was missing from the sitemap. It is now listed once, in the page sitemap (or the first post type sitemap if pages are not included).

### 1.2.1
- Tested and confirmed compatible with WordPress 7.1.4.

### 1.2.0
- New: a "Content Images" option for the image sitemap. With it on, images found in the post content are emitted as `<image:image>` entries too, not just the featured image, so more of your images can be discovered. Capped at 100 per post to keep things lean, and it requires the Image Sitemap option.

### 1.1.0
- Added sitemap index (`sitemap.xml`) with paginated per-post-type sub-sitemaps (`sitemap-{type}-{n}.xml`) and per-taxonomy sub-sitemaps (`sitemap-tax-{taxonomy}.xml`), chunked at 2,000 URLs.
- Added XSL stylesheets so the sitemap and index render as a styled, human-readable table in the browser.
- Added `robots.txt` `Sitemap:` directive (toggle) and IndexNow pings on publish/update (toggle), replacing the deprecated Google/Bing sitemap ping.
- Added a per-post "XML Sitemap" meta box to exclude content or override priority and change frequency.
- Added optional image sitemap support: each post's featured image is emitted as an `<image:image>` entry.
- Added default Priority and Change Frequency settings.
- Added `X-Robots-Tag: noindex, follow` header to sitemap responses.

### 1.0.3
- Updated "Tested up to" to WordPress 7.0.
- Bumped minimum PHP requirement to 7.4 (WordPress 7.0 dropped support for PHP 7.2 and 7.3).
- Added `Settings` and `Support on Ko-fi` links to plugin action links (next to Deactivate).
- Added `Contact Developer` link to plugin row meta on the Plugins screen.
- Added `Requires at least`, `Tested up to`, and `Requires PHP` headers to the main plugin file.

### 1.0.2
- Renamed prefix from `xnc` to `xmlnc` (5 chars) to meet WordPress.org uniqueness requirement. Affects class names (`XMLNC_Compat`, `XMLNC_Core`, `XMLNC_Settings`), constants (`XMLNC_PLUGIN_DIR`, `XMLNC_PLUGIN_URL`, `XMLNC_VERSION`), option key (`xmlnc_options`), settings group (`xmlnc_settings_group`), transient, query var, and include file names.

### 1.0.1
- Added License header to main plugin file for WordPress.org compliance.
- Added sanitization callback for register_setting() to properly sanitize options.
- Updated "Tested up to" to WordPress 6.9.

### 1.0.0
- Initial release. Features dynamic `sitemap.xml` rewrite rule generation.
- Added native WP Settings API UI for post type and taxonomy selection.
- Added conflict overrides for Yoast SEO, Rank Math, and native WP Core sitemaps.

## 📄 License

This project is licensed under the GPL-2.0 License - see the LICENSE file for details.

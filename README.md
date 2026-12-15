# The Splash Shop V2.0 — WooCommerce Theme

WordPress theme for **The Splash Shop**, a Malaysian online store for pool supplies. Built on the [_tw](https://underscoretw.com/) starter (Underscores + Tailwind CSS v4). Theme slug and code prefix: `shopchop`.

## Requirements

- WordPress 6.8+
- PHP 8.0+
- WooCommerce
- [The Splash Shop Settings](https://github.com/AquariusSPoolsDev/SplashShop-WC-Theme-Settings) plugin: provides the Elementor widgets this theme styles
- Elementor (free) and YITH WooCommerce Wishlist, used by the plugin and the theme's wishlist templates

## What the theme adds

- Product cards with discount %, variation pill swatches, and custom stock statuses (Pre-order, Coming soon)
- AJAX product search, mini cart, and recently viewed products
- Checkout with Malaysian address fields and order numbers in the form `TSS-YYMMDD-NNNNN`
- My Account dashboard with an order tracker, Buy again, and customer **pool profiles**
- WhatsApp chat button on product pages and WhatsApp/email links on the thank-you page
- Styled login page with generic error messages
- Customised WooCommerce and wishlist templates in `theme/woocommerce/`

PHP hooks live in `theme/inc/`, one file per feature.

## Development

```bash
npm install
npm run dev      # build CSS + JS once
npm run watch    # rebuild on change
npm run lint     # ESLint + Prettier
```

- CSS source: `tailwind.css` and `tailwind/`, compiled to `theme/style.css` and `theme/style-editor.css`
- JS source: `javascript/`, compiled to `theme/js/`

Edit the source files, not the compiled ones.

## Deployment

1. Run `npm run bundle`. This makes `shopchop.zip`, whose top folder is `shopchop/`.
2. On the site, go to **Appearance → Themes → Add New → Upload Theme** and choose **Replace current with uploaded**. The installed theme folder must also be named `shopchop`, otherwise WordPress adds a second copy.
3. Clear Elementor's cache: **Elementor → Tools → Regenerate CSS & Data**.

`npm run bundle` also writes a date-based `SHOPCHOP_VERSION` into the zip's `functions.php`, so browsers fetch the new CSS and JS.

## Versioning

Before launch the theme is numbered `2.0.0-beta-N`. Git tags `v2.0.0-beta-1` to `v2.0.0-beta-18` mark the earlier 1.0.0–1.6.1 releases. The launch release will be `2.0.0`.

The version is set in `tailwind/custom/file-header.css` and copied into the compiled CSS on build.

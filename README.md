# Gaucín Properties — Website

A modern, sleek static website for Gaucín Properties, inspired by the
[Lovable reference](https://gaucinproperties.lovable.app/) and using the original gekko logo
from [gaucinproperties.com](https://gaucinproperties.com/en/).

Built as **plain HTML / CSS / JS — no build step** so it runs anywhere and migrates cleanly
into WordPress.

## Structure

```
gp/
├── index.html            # Homepage (hero, stats, properties, lifestyle, services, about, contact)
├── properties.html       # Property listing page with filter bar
├── property-single.html  # Single-property detail template
├── assets/
│   ├── css/style.css     # All styles (CSS variables = easy theming)
│   ├── js/main.js        # Sticky header, mobile nav, scroll reveal, form
│   └── img/logo.png      # The original gekko logo (cyan, transparent)
└── README.md
```

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8000
# then visit http://localhost:8000
```

## Design

- **Palette** — Andalusian-night navy (`--navy-900`) with the logo's cyan (`--cyan-500: #29abe2`).
- **Type** — *Cormorant Garamond* (headings) + *Inter* (body), via Google Fonts.
- All colours/spacing live in `:root` CSS variables in `style.css` for one-line rebrands.
- Property/hero photos are Unsplash placeholders — swap the `background-image` URLs (or `assets/img`) for the real listings.

---

## Migrating to WordPress

The site is intentionally structured to map 1:1 onto a classic WordPress theme.

### 1. As a custom theme (recommended)

| Static file | WordPress file | Notes |
|---|---|---|
| `<header>` block | `header.php` | Identical markup; wrap nav in `wp_nav_menu()`. |
| `<footer>` block | `footer.php` | Add `wp_footer()` before `</body>`. |
| `index.html` body | `front-page.php` | Each `<section>` becomes a template part or ACF block. |
| `properties.html` | `archive-property.php` | Loop over a **`property`** custom post type. |
| `property-single.html` | `single-property.php` | Pull title/price/beds from ACF fields. |
| `assets/` | `theme/assets/` | Enqueue via `wp_enqueue_style/script` in `functions.php`. |

Minimal `functions.php` enqueue:

```php
add_action('wp_enqueue_scripts', function () {
  wp_enqueue_style('gp-style', get_template_directory_uri() . '/assets/css/style.css', [], '1.0');
  wp_enqueue_script('gp-main', get_template_directory_uri() . '/assets/js/main.js', [], '1.0', true);
});
```

Suggested **`property`** custom post type fields (e.g. via Advanced Custom Fields):
`price`, `location`, `bedrooms`, `bathrooms`, `built_m2`, `reference`, `gallery`, `features`.

### 2. Quick route (no theme code)

- Install **Elementor** (or use the block editor) and rebuild each section by pasting copy + images.
- Use a real-estate plugin such as **Estatik**, **WP Residence**, or **RealHomes** for listings,
  search and maps instead of the static `properties.html`.

### 3. Contact form

`index.html` has a working front-end form (demo only). On WordPress, replace it with
**Contact Form 7**, **WPForms**, or **Fluent Forms** and point it at the
`don@gaucinproperties.com` / `dianne@gaucinproperties.com` inboxes.

---

## To-do before going live

- [ ] Replace Unsplash placeholder photos with real property images.
- [ ] Confirm phone/email/office details (currently from gaucinproperties.com).
- [ ] Add real Privacy / Cookies pages and a cookie consent banner.
- [ ] Wire the contact form to a mail service.
- [ ] Add Google Maps embed + Google Analytics if desired.

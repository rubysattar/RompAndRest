# Romp & Rest website

Static site built with [Jekyll](https://jekyllrb.com), which GitHub Pages runs automatically on every push. There's nothing to install to publish changes.

## Where to edit things

| To change… | Edit |
| --- | --- |
| Email, location, phone, social links, contact form | `_config.yml` |
| Menu items | `_data/navigation.yml` |
| Footer "Useful Links" | `_data/footer_links.yml` |
| Services (home page, Services page, footer) | `_data/services.yml` |
| Portfolio photos (home page and Portfolio page) | `_data/portfolio.yml` |
| Shared header / footer / `<head>` markup | `_includes/` |
| A single page's content | that page's `.html` file (everything below the `---` block) |

Each page starts with a short `---` block (front matter) giving its title; the shared layout in `_layouts/default.html` wraps it with the header and footer.

## Turning on the contact form

GitHub Pages can't run PHP, so the form uses a hosted service. Create a free form at https://formspree.io, copy its endpoint URL (looks like `https://formspree.io/f/abcdwxyz`) into `contact_form_endpoint` in `_config.yml`, and push. Until then the contact page shows an "Email us" button.

## Previewing locally (optional)

Requires Ruby 3+ (e.g. `brew install ruby`), then:

```
gem install jekyll
jekyll serve
```

and open http://localhost:4000.

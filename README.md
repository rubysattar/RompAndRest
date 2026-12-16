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
| Blog posts | `_posts/` (or use Pages CMS, below) |
| A single page's content | that page's `.html` file (everything below the `---` block) |

Each page starts with a short `---` block (front matter) giving its title; the shared layout in `_layouts/default.html` wraps it with the header and footer.

## Writing blog posts with Pages CMS

1. Go to https://app.pagescms.org and sign in with GitHub.
2. Allow it access to this repository, then open it and pick the branch the live site builds from.
3. Under **Blog posts**, click **Add an entry**, write the post, add a cover image, and switch on **Published** when it's ready. Saving commits the post, and GitHub Pages rebuilds the site in a minute or two.

For a cover image, browse to the **unsplash** folder to use a saved photo, or open the **blog** folder and upload a new one (resize to about 1600px wide first). New royalty-free photos you want to keep for later can be uploaded under **Media → Unsplash photos**.

Posts with **Published** off are drafts: they're saved but don't appear on the site. Services and Portfolio can be edited in Pages CMS too. Its settings live in `.pages.yml`.

## Turning on the contact form

GitHub Pages can't run PHP, so the form uses a hosted service. Create a free form at https://formspree.io, copy its endpoint URL (looks like `https://formspree.io/f/abcdwxyz`) into `contact_form_endpoint` in `_config.yml`, and push. Until then the contact page shows an "Email us" button.

## Previewing locally (optional)

Requires Ruby 3+ (e.g. `brew install ruby`), then:

```
gem install jekyll
jekyll serve
```

and open http://localhost:4000.

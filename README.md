# Local Business Schema Templates

Ready-to-edit JSON-LD for local business websites.

| File | Use it on |
|---|---|
| templates/local-business.json | Home or contact page |
| templates/service.json | Each service page |
| templates/article.json | Blog posts |
| templates/breadcrumb.json | Inner pages |

## How to use
1. Copy a template and replace every example value.
2. Delete any line you don't have real data for.
3. Use a more exact type if one fits, such as Dentist or Plumber.
4. Paste it into the page like this:

```html
<script type="application/ld+json">
  PASTE YOUR JSON HERE
</script>
```

5. Test it with https://validator.schema.org and https://search.google.com/test/rich-results

## Good to know
- Schema must match what visitors can see on the page.
- It does not guarantee rich results or higher rankings.
- Service schema helps describe the page but has no Google rich result.
- FAQ rich results stopped showing on May 7, 2026, so there is no FAQ template here.
- SEO plugins may already add schema. Check first to avoid duplicates.

## Author

Made by [Md. Nazmul Alam](https://mdnazmulalam.net), Semantic SEO Specialist.

Last checked: December 2026

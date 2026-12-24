# Grades.com reviews for Hugo

Show your Google reviews and reviews from other sites on a Hugo site with a [Grades.com](https://www.grades.com)
review widget. Import the module, put one shortcode in a page, and new reviews appear on their own, with no
rebuild.

The shortcode writes one empty element and, once per page, the Grades.com script; the script fills the element. It
works with any theme.

## Layouts

Choose the design in Grades.com; the shortcode shows whichever one you pick:

- Rating badge
- Review button
- Carousel
- Grid
- List with replies
- Spotlight quote
- Floating badge

See them all at [grades.com/widgets](https://www.grades.com/widgets).

## Requirements

- Hugo 0.123 or later
- A Grades.com plan with Review Widgets (Starter and up; new accounts get a 14-day free trial)

## Install

As a Hugo module (needs Go; run `hugo mod init <your site>` once if your site is not a module yet). Add to
`hugo.toml`:

```toml
[[module.imports]]
  path = "github.com/smart-sites/hugo-grades-reviews"
```

Then run `hugo mod get github.com/smart-sites/hugo-grades-reviews`.

Without Go: copy `layouts/shortcodes/grades-reviews.html` and `layouts/partials/grades-reviews/` into your site's
`layouts` folder, or add the repository as a theme component (`git submodule add
https://github.com/smart-sites/hugo-grades-reviews themes/hugo-grades-reviews`, then
`theme = ["your-theme", "hugo-grades-reviews"]`).

## Get your widget code

1. In Grades.com, open [my.grades.com > Review Widgets](https://my.grades.com/review-widgets).
2. Choose a design, adjust it and save it.
3. Copy the widget id from the embed code (`data-widget-id="..."`).

## Use it

In any content file:

```md
## What our customers say

{{< grades-reviews YOUR_WIDGET_ID >}}
```

If your embed code has a publishable key (`data-key="gk_pub_..."`) instead of a widget id, give the layout and the
key. Any other setting in the embed code can be given too, without the `data-` prefix:

```md
{{< grades-reviews type="carousel" key="gk_pub_..." theme="dark" >}}
{{< grades-reviews type="grid" key="gk_pub_..." show-rating-word="true" >}}
```

| Argument | What it does |
| --- | --- |
| first word, or `widget=` | The saved widget id from Grades.com. Shows the widget with all its saved settings. |
| `key=` | A publishable website key, for a widget described by `type` and settings. |
| `type=` | The layout, such as `carousel`, `grid`, `list`, `badge` or `pill`. Defaults to `saved` with a widget id and `carousel` with a key. |
| anything else | Becomes a `data-` setting of the widget, such as `theme="dark"`. |

A shortcode with neither a widget id nor a key stops the build with a clear error instead of leaving an empty
space.

### In a template

```go-html-template
{{ partial "grades-reviews/widget.html" (dict "widget" "YOUR_WIDGET_ID") }}
{{ partial "grades-reviews/loader.html" . }}
```

Use this for a floating badge in `baseof.html`, so it shows on every page.

## Options

```toml
[params.gradesReviews]
  # The widget a bare {{< grades-reviews >}} shows.
  widget = "YOUR_WIDGET_ID"
  # Set to false when your theme already loads https://app.grades.com/embed/widget.js.
  loader = true
```

## Privacy and security

The module needs no API key. A widget id or a publishable key only reads public reviews. Only `data-` attributes
are written, and their values are escaped. The visitor's browser loads the widget from app.grades.com; if your site
uses a Content-Security-Policy, allow `script-src https://app.grades.com` and `frame-src https://app.grades.com`.

## Tests

CI builds `exampleSite/` with Hugo 0.123 and the latest Hugo and checks the pages: the exact markup, one script per
page, none on a page without a widget, the build error, and the options.

## Support

- Widgets: [grades.com/widgets](https://www.grades.com/widgets)
- Help: support@grades.com
- Bugs: [GitHub issues](https://github.com/smart-sites/hugo-grades-reviews/issues)

## License

MIT; see `LICENSE`. The widget loaded from app.grades.com is part of the Grades.com service and is covered by the
[Grades.com Terms](https://www.grades.com/terms), not by this license.

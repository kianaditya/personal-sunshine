# personal-sunshine

A minimal Hugo theme for a personal site: paginated home feed, single posts with
Prism syntax highlighting, an about page, and a footer with social icons.

## Requirements

- **Hugo extended `>= 0.146.0`**
- **Dart Sass** — `layouts/partials/head.html` compiles `assets/scss/style.scss`
  with `css.Sass (dict "transpiler" "dartsass")`, so the build fails without the
  Dart Sass implementation available to Hugo.

## Install as a Hugo module

```bash
hugo mod init github.com/you/your-site
hugo mod get github.com/kianaditya/personal-sunshine
```

`hugo.toml`:

```toml
baseURL = "https://example.com/"
title = "Your Name"

[module]
  [module.hugoVersion]
    extended = true
    min = "0.146.0"
  [[module.imports]]
    path = "github.com/kianaditya/personal-sunshine"
```

Or, without modules, clone the theme into `themes/personal-sunshine` and set
`theme = "personal-sunshine"`.

## Site parameters read by the layouts

| Param                                                                                              | Used by             | Meaning                                                                                                                             |
| -------------------------------------------------------------------------------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                             | `header.html`       | Site name shown in the navbar.                                                                                                      |
| `heading`                                                                                          | `index.html`        | Visually hidden home page heading (defaults to `site.Title`).                                                                       |
| `homeSections`                                                                                     | `index.html`        | Sections listed on the home page (default `["blog", "note"]`). Hugo fills `mainSections` on its own, so the theme does not read it. |
| `iconOrder`                                                                                        | `social-icons.html` | Order/names of social icons (default `Twitter, GitHub, Email, Mastodon, Facebook, GitLab, Instagram, LinkedIn, YouTube`).           |
| `twitter`, `github`, `email`, `linkedin`, `mastodon`, `facebook`, `gitlab`, `instagram`, `youtube` | `social-icons.html` | Profile URLs. A param is rendered only when set; the icon is loaded from `static/svg/<name>.svg`.                                   |
| `footerContent`                                                                                    | `footer.html`       | Raw HTML paragraph rendered above the social icons.                                                                                 |
| `hideFooter`                                                                                       | `footer.html`       | Hide the whole footer.                                                                                                              |
| `hideCopyright`                                                                                    | `footer.html`       | Hide the copyright line.                                                                                                            |
| `since`                                                                                            | `footer.html`       | Start year of the copyright range.                                                                                                  |
| `author`                                                                                           | `footer.html`       | Copyright name.                                                                                                                     |
| `commit`                                                                                           | `footer.html`       | Repository URL, used with `.GitInfo` to link the commit hash.                                                                       |

Page parameters used by `layouts/about/list.html`: `title` (or `heading`),
`subheading`, and `handle` (rendered as `@handle`).

## Menus

The navbar is built from the `main` menu:

```toml
[[menus.main]]
  name = "About"
  pageRef = "/about"
  weight = 10
```

## Styling

Edit `assets/scss/style.scss` in your own site to override the theme styles; the
theme's stylesheet is compiled, minified, and fingerprinted on every build.

## Home timeline

On screens 1100px wide and up, the home page shows a sticky year and month index to the right of the list. Each year opens to show its months with post counts, and each month links to its first post. It needs no setting and is hidden on narrower screens.

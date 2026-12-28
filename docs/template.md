# The template

Perdu renders its pages with a built-in template.
In this release, the template can't be replaced and its look can't be changed.

The page's styles sit in three cascade layers of perdu's, declared before any other stylesheet: `perdu-held`, the few rules the page's features rest on, such as the one hiding a tile from a viewer, the default *action* icon and the spacing of a plate's letters; then `perdu-defaults`, what each part needs to read as itself where no stylesheet styles it; then `perdu-theme`, the built-in stylesheet.
So a stylesheet a page gains — a browser extension's, for instance — overrides the defaults and the theme with any of its rules, whatever their specificity, in a layer of its own or in none, while the rules of `perdu-held` hold against it, `!important` or not: only a viewer's own `!important` rules override those.

This chapter describes the template's features, and how they behave for a viewer.

## Sections

The template groups tiles into sections, following each entity's [`category`](labels.md#category) label.
The uncategorized section (`~default` placement) comes first, then the sections your categories name, then the administration section (`~admin` placement).
What you place at `~user` is shown in the [user menu](#the-user-menu).

Only the administration section has a heading; categories are currently not translatable, so their sections have no heading.

Within a section, services come first, then the actions standing on their own ([Actions](#actions)), each in the page's collation order.

**A section with no tile visible to the viewer is hidden.**
When no tile is visible at all, because nothing was discovered or everything is hidden from this viewer, the page shows a fallback message which assistive technology reads as "No services to show".

A stack with no `category` at all shows one section (the `~default` placement) holding everything: as you add categories to your services and actions, the still-uncategorized tiles stay in the `~default` placement.

## Tiles

### Links

A tile links to its entity's `url`, which opens in the same tab.

A service without a usable [`url`](labels.md#url) is drawn dimmed, so that viewers can tell it apart from the tiles they can follow.
Only a service's tile can link nowhere: an action without a usable `url` is not shown ([Actions](#actions)).

### The second line

Under its name, a tile shows its description, or its URL when it has no description.
A tile with no description and no URL to show has no second line.

URLs are shown with only their host and path, decoded for reading: a host in Punycode is shown in Unicode, and a percent-encoded path is shown decoded.
For root-relative URLs, perdu prepends the host from which the viewer reached perdu.

### Long text

Descriptions longer than 5 lines and URLs that don't fit their line are ellipsized.

Their full content is shown in a tooltip on hover, and expanded while their tile has keyboard focus.
On a tile without a link, the description is also expanded when clicked or tapped, and reached with Tab: a screen reader then introduces it as a description and reads it whole, the cut being only visual.
On a touch screen, tapping a linked tile follows its link, so its description can't be shown in full.

Service and action names are never ellipsized.

### Actions

A service's actions are listed in its tile, in the order of their keys ([Labels](labels.md#actions)).

An action placed in a section its service isn't in gets a tile of its own, with its service's name as its second line, after the *provided-by* icon ([Icons](#icons)); screen readers introduce that name with "Provided by:".

An action without a usable [`url`](labels.md#url) isn't shown — neither nested, nor on a tile of its own, nor in the user menu.
Perdu logs a `WARN` for a `url` it can't use, but nothing is logged for an action whose `url` is missing or empty.

### Icons

Services with a missing icon get a plate holding the service's initials, in a colour and a shape kept for as long as the labels identifying the service stay the same ([Icons](icons.md#how-the-page-draws-icons)).
An action without an icon shows the default *action* icon, a bolt.
An action's own tile shows the *provided-by* icon, the bolt's outline, before its service's name, so that the line doesn't read as an action of its own.

Monochrome icons are tinted in the page's text colour.

See [Icons](icons.md#how-the-page-draws-icons) for a detailed description of perdu's icon handling.

## The language switcher

With two locales or more, a language switcher is shown to let the viewer navigate between the page's languages; with one, there is no switcher.

* **Two to five locales are listed inline**, by their names in their own languages, such as "Deutsch", "English" and "Français", or by their tags where the names don't fit a width set by the theme.
  A tag shows its locale's name in a tooltip, on keyboard focus and on hover where the pointer can hover: not on a touch screen, where tapping a tag switches language at once.
  The order is `--locales`', so you choose it.
* **Six or more generate a dropdown**: a button showing the current language, which opens a list of every locale by name.
  The order is the code-point order of their tags, the same on every page ([Locales](locales.md#the-language-switcher)).

Perdu infers the language's name from its tag; a tag perdu can't map to a name is listed by its tag.

See [Locales](locales.md#the-language-switcher) for the exact sort order, and for how a viewer's choice of language is remembered.

## The user menu

The user menu is meant to be used for user-specific actions, such as account and session management, and appears next to the language switcher when entities are placed at [`~user`](labels.md#category).

```
perdu.name=Account
perdu.category=~user
perdu.actions.profile.name=Profile
perdu.actions.profile.url=https://auth.example.com/me/profile
perdu.actions.security.name=Change password
perdu.actions.security.url=https://auth.example.com/me/password
perdu.actions.signout.name=Sign out
perdu.actions.signout.url=https://auth.example.com/logout
```

The user menu only generates links for actions; services define groups for their nested actions, with their `name` as the group's header and their `audience` controlling their visibility (their `icon`, `url` and `description` labels are ignored).

Groups are ordered by their service's name (the groups' order can therefore change between languages), followed by an unnamed group with all actions whose parent service does not also have the `~user` placement.
The actions within each group are ordered by their action key ([Labels](labels.md#actions)).

The menu's button shows the viewer's picture, or the *user* icon without one, and is only visible when at least one action placed at `~user` is visible to the viewer ([Per-viewer features](#per-viewer-features)).

> [!TIP]
> You can define multiple services on the same container to create dedicated user menu entries configured separately from the page's services list, or to define several user menu groups for the same container.

## Template inputs

Besides labels, the template reads two kinds of values you configure, which reach the page via different mechanisms.

### Template parameters

A template parameter, set with [`--template-param`](flags.md#--template-param), is passed to the template as perdu builds pages: its value is the same on every page and for every viewer.

The built-in template reads one, **`title`**, the dashboard's title.
Set and not empty, it is used as the heading (instead of "Services" and its translations) and in the `<title>` (instead of "Perdu").
Note that it can't be localized, and the heading and `<title>` can't be set independently.

Perdu logs at `INFO`, on every build, the parameters you set that no page read ([Reading the logs](logs.md#labels-and-the-page)).

### Per-viewer features

The template uses the values your rules compute for each viewer on each page request, which the page's scripts read ([Per-viewer data](rules.md)), for the following features.

**The greeting**: the page greets the viewer by name, e.g. "Welcome, Ada!", from the value named `name` ([Per-viewer data](rules.md#the-greeting)).
Without that value, there is no greeting.

**The avatar**: the user menu's button shows the viewer's picture from the value named `avatar` ([Per-viewer data](rules.md#the-avatar)).
Without that value, or when the picture fails to load, it shows the *user* icon.

**Filtering**: with `--audience-expr`, the page hides each tile whose `audience` names none of the viewer's groups, before showing the page ([Per-viewer data](rules.md#the-viewers-groups)).
An action listed in a hidden tile is hidden with it, and a section left with no visible tile is hidden too.
The user menu is filtered alike: a group left with no visible entry is hidden, and so is the button when no entry is left.

> [!IMPORTANT]
> Every page still holds every tile: filtering is presentational, not access control.

## Colour schemes

The template has a light and a dark colour scheme, and **follows the viewer's system or browser setting** (`prefers-color-scheme`): there is no switch on the page itself.

To see the dark scheme, set your system's appearance to dark, or your browser's appearance for websites, where it has such a setting.
The developer tools of Firefox and Chromium-based browsers can also emulate `prefers-color-scheme: dark` for one tab.

## Other system preferences

The template also follows these settings:

* **Forced colours**, as set by a Windows contrast theme or a browser overriding page colours: the page takes the system's colours, links its link colour, and the *link-off* icon, a chain link with a slash through it, marks a tile that links nowhere.
* **More contrast** (`prefers-contrast: more`): dimmed text, lines and the accent colour take the full text colour, and so do the initials' plates; a tile that links nowhere keeps its icon whole, a plate taking a dashed border, and the *link-off* icon marks it.
* **Reduced motion**: nothing on the page moves, and hover and focus take effect at once.
* **Text size**: every size follows the browser's default text size.

The template uses the system's own fonts, so that every language's script shows in a face made for it.

## Accessibility

The template targets WCAG 2.2, level AA, which includes:

* text contrast;
* a visible focus ring on every link, in reading order;
* link targets large enough to hit;
* no sideways scrolling at 200% zoom or on a 320-pixel-wide screen;
* landmarks for the header, the switcher, the main area, the administration section and the footer;
* each part's language marked where it differs from the page's.

Two gaps are accepted:

* **Text without a locale is read in each page's language**, not in the default locale's; explicitly tag text that isn't a name with the default locale ([Locales](locales.md#tag-text-that-isnt-a-name)).
* **Sections have no name**, the administration section aside, since categories are currently not translatable.
  Each section's list tells assistive technology which tiles belong together.

## Graceful degradation

Perdu targets up-to-date browsers that support modern CSS and JavaScript features.
The built-in template degrades gracefully when features it uses are not yet supported by a browser; the page may lose cosmetic features, but should not look wrong.

The page stays usable without JavaScript, and under a `Content-Security-Policy` that refuses part of what it needs: links and the language switcher keep working, and the features depending on what's missing are lost.

### Without JavaScript

Without JavaScript:

* every viewer sees every tile, since nothing hides them;
* there is no greeting, and the user menu's button shows the *user* icon;
* the inline switcher lists the locales by their tags, with no tooltips, and the dropdown's button is only as wide as the current language's name, so the button's width may change from one language's page to the next;
* every icon shows in its own colours;
* a root-relative URL shows its path alone;
* a tile without a link shows its description whole;
* cut text has no tooltip.

### Under a Content Security Policy

A `Content-Security-Policy` your proxy adds removes the parts of the page that depend on what it refuses ([Deploying perdu](deploy.md#content-security-policy)):

* **Refusing inline scripts** gives the page [without JavaScript](#without-javascript).
* **Refusing inline styles** makes filtering fail open and changes how parts of the page are drawn: every viewer sees every tile, the empty page's fallback message shows on a page that has tiles, the default *action* icon, the *provided-by* icon, the *link-off* icon and the *user* icon are missing, and every icon shows in its own colours.
  Also, a failed icon shows what the browser draws for a broken image, the dropdowns open in their default position, a plate's letters follow a viewer's text-spacing override, and in Firefox, under forced colours, links show in the text colour.
* **Refusing `data:` images** removes the default *action* icon, the *provided-by* icon and the *user* icon.

## The missing-locale error page

The missing-locale error page is shown when a page for a valid locale is requested, but it [hasn't been generated](locales.md#a-locale-with-no-page) — no corresponding chrome nor tagged labels, or filtered by `--locales` — and perdu doesn't have an appropriate fallback page.

It keeps the layout and styling of the normal page — the header with the greeting and language switcher, the footer — and shows in place of the sections a line stating the issue and a link to `/`, which leads the viewer to their page following the standard language resolution process.
It has no user menu.

Unless the viewer uses the language switcher, the language cookie is not updated and the viewer can land on the normal page again on the next visit if the page has been generated meanwhile.

> [!NOTE]
> **Rules are not run for error responses**, including the missing-locale error page: the greeting uses the viewer's `name` from a previously served page, if any.

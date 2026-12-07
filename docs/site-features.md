# Site behavior

[Documentation](../README.md#documentation) / Site behavior

What readers can do and how the static site behaves. For configuration locations, see [Configuration](configuration.md).

On this page: [Navigation](#navigation-and-themes) · [Lists](#sorting-and-topics) · [Reading](#reading-navigation) · [Statistics](#views-and-likes) · [Sharing](#sharing-and-reader-messages) · [Feeds](#rss-and-substack) · [Caching](#navigation-and-caching)

## Navigation and themes

Internal links stay in the current tab. External links, including CV links, open separately. The language switcher connects documents with the same `lang_ref`; an unavailable translation is disabled.

The theme follows the device preference initially. The header toggle stores a light/dark preference in the current browser. A small startup script applies it before the page paints; theme controls still work when persistent storage is unavailable.

At widths from 360 to 860 CSS pixels, Blog stays in the header. Publications, Links, language, and theme controls move into a compact menu, with a divider before the controls. Below 360 pixels, Blog also moves into the menu. Escape, clicking outside, or tabbing out closes the menu.

The footer rainbow switch is temporarily hidden. To show it again, remove `hidden` from the `span` around `.rainbow-toggle` in `_layouts/default.html`. Previously saved rainbow accents still apply in light and dark mode.

## Sorting and topics

Readers can sort blog posts by the following fields.

| Option | Ordering |
| --- | --- |
| Newest | Creation `date`, descending; default |
| Recently updated | `last_modified_at`, descending, with `date` as fallback |
| Most viewed | View count, descending |
| Most liked | Like count, descending |
| Title: A–Z | Locale-aware title order |

Popularity ties use newer creation dates; equal dates fall back to the stable ID. Unavailable counts sort after available counts and display a dash. Live count updates can reorder results, but reordering waits while a reader is using a control inside the list.

Blog topics come from post `tags`. The topic menu is alphabetized, searchable, scrollable, and supports multiple selections. A result matches **any** selected topic. Search only narrows the menu; it does not clear selections.

Selections use repeated `?topic=...` parameters and `?sort=...`, so filtered views can be shared and browser Back restores them. Legacy `?tag=...` links still work.

Each post in the list has its own thumbnail and controls for views, likes and sharing. Sorting and filtering require JavaScript.

## Reading navigation

On a blog post, the desktop table of contents follows the current `##` section and reveals its `###` subsections. On a narrow screen, contents start collapsed. Section links reveal folded content.

Rendered formulas can be clicked or focused and activated with Enter/Space to copy their original Markdown: `$...$` for inline math and `$$...$$` for display math. TeX commands and line breaks are preserved. A pointer cursor and tooltip indicate the action; formulas keep their normal appearance. Keyboard focus has the standard outline. Clipboard success uses a brief toast; blocked clipboard access opens selectable source text.

Readers can download posts in PDF and Markdown formats. See [exports](content-workflow.md#downloadable-editions) for their contents and limits.

Imported posts list external sources in order of first mention. Each source has one entry with a ↩ for each place it appears. Selecting an arrow opens the section containing that mention. Authors can give a source its full title in Obsidian or write a footnote with additional citation details. See [Add numbered references](author-guide.md#add-numbered-references).

Wide tables scroll horizontally within the article. Readers can swipe, use the scrollbar, or focus the table region with Tab and scroll with the arrow keys.

## Views and likes

Each blog post stores its counts at `posts/<lang_ref>` in Firebase. Translations share counts. A view is recorded when a reader opens a post.

Views and likes are deduplicated using browser storage. There are no visitor accounts and no unlike action. Clearing storage resets local deduplication, so these are interaction counts, not verified unique-person analytics. The store synchronizes repeated controls, preserves views when liking, and allows failed writes to be retried. A statistics failure does not block reading or navigation.

Local preview uses namespaced browser data rather than the live database. The production hostname boundary and Firebase configuration are documented in [Configuration](configuration.md#scope-and-existing-integrations).

## Sharing and reader messages

The Share menu offers Copy link, X, Telegram, Copy for Discord, and Email. It uses the canonical public URL even in local preview. Discord sharing copies a link for the reader to paste into a conversation. The menu does not invoke the operating system's native share sheet; no platform SDK is loaded for it. If clipboard access fails, a selectable link is shown.

The floating author button opens a message form. It accepts letters, combining accents, numbers, punctuation, spaces, tabs, and line breaks, up to 2,000 characters as counted by the form. Symbols such as emoji are rejected. The prepared draft includes a reader-message heading and the current page's title and canonical URL.

| Destination | Action |
| --- | --- |
| Telegram | Open a draft addressed to the configured handle |
| Email | Open a mail-client draft with a subject |
| X / Discord | Copy the draft and open the configured profile/app; the reader pastes it |

The site does not send the message. Platform login, messaging permissions, and mail-client availability still apply. A failed copy exposes selectable text; a visible destination link is available when opening an app fails. Drafts are not stored on a site server.

The up button appears below the author button only after scrolling upward while more than 500px down the page.

## RSS and Substack

The footer's RSS link points to a full-content **Atom feed**, a format accepted by feed readers:

| Route | Contents |
| --- | --- |
| `/feed.xml` | English blog posts |
| `/ru/feed.xml` | Russian blog posts |

Feeds rebuild with Eleventy. They exclude redirect pages and notes. Subscribers can read updates in a feed reader; the site does not send newsletter emails.

Substack synchronization is not implemented. A manual workflow is to publish here, copy the rendered article into Substack, add an original-publication link, and review formatting and delivery settings there. The two sites keep separate engagement statistics.

## Navigation and caching

This is a static multi-page site. Following an internal link requests another HTML document. Browsers can reuse cached assets, and Back/Forward may restore a whole page. Cache headers are controlled by the host; local preview behavior differs from production. There is no service worker or client-side page router.

Related: [Configuration](configuration.md) · [Troubleshooting](troubleshooting.md)

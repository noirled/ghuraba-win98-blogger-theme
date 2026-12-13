# GHURABA Y2K Win98 Blogger Theme

A dark, retro desktop-inspired theme for the **GHURABA: Foreigner in the Familiar** Blogger site. The visual design combines a Windows 98-style interface with Y2K and CRT details: crimson title bars, beveled panels, a ticker, desktop shortcuts, a taskbar, and Blogger post/sidebar areas.

> **Repository status:** This repository currently contains this guide. The Blogger XML template itself has not yet been added. Before installation, add the final, unescaped Blogger theme as `ghuraba-win98-template.xml` at the repository root. The XML source supplied separately was formatted as escaped Markdown, so it should be checked as real XML before restoring it to a live blog.

## Contents

- [Design and features](#design-and-features)
- [Repository contents](#repository-contents)
- [Install or restore the theme](#install-or-restore-the-theme)
- [Blogger Layout widgets](#blogger-layout-widgets)
- [Customization](#customization)
- [Theme structure](#theme-structure)
- [Accessibility and mobile notes](#accessibility-and-mobile-notes)
- [Troubleshooting](#troubleshooting)
- [Credits and license](#credits-and-license)

## Design and features

The supplied design uses a near-black desktop, dark gray window surfaces, crimson accents, monospaced/pixel-inspired typography, and inset/outset borders to evoke a retro computer interface. Its Blogger-facing layout is intended to provide:

- Desktop shortcuts and navigation links.
- A main blog feed and sidebar widgets, arranged in a two-column layout on wide screens and a single column on smaller screens.
- Window-style title bars, panels, and post cards.
- A ticker strip and fixed taskbar/system-tray styling.
- Blogger sections and widgets that can be configured from the Blogger Layout screen.

The provided documentation describes interactive behaviors such as draggable windows, Start Menu actions, and a live clock. Confirm that each behavior is implemented and working in the final XML before relying on it; visual controls alone do not add functionality.

## Repository contents

| File | Purpose |
| --- | --- |
| `README.md` | Setup, customization, and troubleshooting guide. |
| `ghuraba-win98-template.xml` | Intended location for the installable Blogger theme XML; not yet present. |

Keep a copy of the exact XML that you install. Blogger theme XML is an XML document with Blogger-specific tags, not an ordinary HTML page; code embedded in it must follow XML escaping and well-formedness rules.

## Install or restore the theme

### 1. Back up the current theme

1. Sign in to Blogger and open the blog's **Theme** page.
2. Open the menu beside **Customize** and choose **Backup** (the wording may vary slightly in Blogger's current interface).
3. Download and keep the backup XML somewhere outside this repository so you can restore it if necessary.

### 2. Check the theme file

Use the final, unescaped `ghuraba-win98-template.xml` from this repository. Before uploading, check that it is a complete XML document, uses Blogger's required namespaces and theme tags, has unique section/widget IDs, and contains no accidental Markdown formatting or HTML-escaped markup such as `&lt;html&gt;` in place of actual XML tags.

Do not install a documentation `.md` file as a theme. If Blogger reports an XML parse error, keep the backup and correct the XML before trying again.

### 3. Restore the theme

1. On Blogger's **Theme** page, open the menu beside **Customize** and select **Restore**.
2. Upload `ghuraba-win98-template.xml` and wait for Blogger to finish.
3. Preview the blog and check both the home page and an individual post before treating the restore as complete.

Alternatively, use **Edit HTML** to paste the complete XML, then save. Do this only after backing up the current theme.

### 4. Set the mobile display option

If the intention is to show the full desktop-inspired interface on phones, open the Blogger **Theme** menu, find **Mobile settings**, and choose **Desktop**. Then test the result on an actual narrow viewport. The theme's responsive CSS can rearrange content, but it cannot override every Blogger setting or guarantee usability on all devices.

## Blogger Layout widgets

Blogger sections and widgets make parts of the page configurable under **Layout**. Keep each section ID and widget ID unique. A section should use Blogger's supported attributes and contain the widgets intended for that region. For example, a main section can host the Blog widget, while a sidebar section can host profile, page list, archive, and label widgets.

A minimal structural example (adapt IDs and attributes to the final Blogger theme):

```xml
<b:section id='main-col' class='main-col' showaddelement='yes'>
  <b:widget id='Blog1' type='Blog' title='Blog Posts' locked='true' visible='true'/>
</b:section>
```

Blogger widget versions and required includables can vary. Preserve Blogger's required Blog widget structure when editing the actual theme; do not replace a working widget with this abbreviated illustration. After changes, open **Layout** and confirm that the widgets appear in the intended sections.

## Customization

### Links and desktop shortcuts

Update the shortcut and navigation links in the XML to point to the correct pages, labels, and external destinations. Use the blog's actual page URLs rather than leaving sample paths. For links opened in a new tab, use `rel='noopener noreferrer'` with `target='_blank'`.

### Start Menu entries

Add entries inside the theme's Start Menu list. A basic link can look like:

```xml
<a class='start-menu-item' href='/p/about.html'>
  <span>About Me</span>
</a>
```

For nested menu items, follow the existing markup and CSS conventions in the final XML. A submenu also needs working keyboard and pointer behavior; CSS appearance alone is not sufficient. Make sure menu links remain usable without a mouse.

### Taskbar and controls

Taskbar buttons, window controls, the Start button, and system tray should be connected to JavaScript behavior if they are intended to be interactive. Update accessible names (for example `aria-label`) when changing icon-only controls. Avoid adding inline event handlers unless they match the conventions and security requirements of the final theme.

### Colors and typography

The submitted theme uses CSS custom properties such as `--bg-desktop`, `--bg-win`, `--accent-crimson`, `--text-primary`, and `--bevel-light`. Change the related values together to keep readable contrast and consistent borders. After editing a token, check text, links, focus indicators, buttons, and the CRT overlay in both normal and hover/focus states.

### Layout and content

The wide layout is intended to use a sidebar and a main feed; the narrow layout stacks them. Adjust the grid breakpoint and column width together if changing the layout. Blogger post titles, author/date metadata, labels, comments, and widget output are dynamic; test actual populated content, not only an empty preview.

## Theme structure

The submitted template is organized around these areas:

- **`<b:skin>`**: theme CSS, design tokens, window/bevel styles, responsive rules, and Blogger customizer variables.
- **Desktop shell**: shortcuts and the main window-like page frame.
- **Main content section**: Blogger Blog widget and post loop.
- **Sidebar section**: profile, pages, archive, and labels.
- **Taskbar and tray**: fixed bottom interface elements.
- **Scripts, if present**: behavior for menus, controls, clock, and other interactive elements.

When editing Blogger XML, escape reserved characters in text and attributes. For example, an ampersand in a URL query string must be represented as `&amp;` in XML. Do not copy Markdown emphasis markers or code-fence delimiters into the XML file. Validate the finished XML after editing.

## Accessibility and mobile notes

- Use meaningful link text and accessible names for controls; do not rely on icons or color alone.
- Preserve visible keyboard focus and test the Start Menu and navigation with a keyboard.
- Provide a skip link to the main feed and ensure its target exists.
- Respect `prefers-reduced-motion`; animated ticker/CRT effects should not prevent reading.
- Keep text contrast readable against the dark panels and ensure content does not overflow at narrow widths or browser zoom.
- The CRT overlay should not intercept pointer input or obscure content.
- Verify the fixed taskbar does not cover the last content or comment controls.

## Troubleshooting

| Problem | Checks |
| --- | --- |
| Blogger rejects the theme | Make sure you uploaded the raw XML, not Markdown or HTML-escaped text. Check XML well-formedness, quotes, closing tags, namespaces, and escaped ampersands. |
| Widgets are missing from **Layout** | Check section/widget IDs for uniqueness and verify each widget is inside the intended `<b:section>`. Confirm that required Blogger widget markup is intact. |
| A control looks clickable but does nothing | Check that the corresponding JavaScript is present, loaded, and bound to the control. A button's CSS does not implement its behavior. Review the browser console for errors. |
| The feed or sidebar is empty | Check that the correct Blogger widget is in the section, the widget is visible, and the layout has been saved. Test on a page with posts and labels. |
| Content is cut off on mobile | Test a narrow viewport, check the responsive breakpoint and fixed taskbar spacing, and verify Blogger mobile settings. |
| Theme colors are hard to read | Review the relevant CSS variables and check contrast for body text, links, buttons, focus rings, and metadata. |

## Credits and license

- **Project:** GHURABA: Foreigner in the Familiar.
- **Design inspiration:** Classic Windows 98 interfaces and Y2K/CRT-era web aesthetics.
- **License:** The supplied documentation identifies the project as MIT-licensed. Add the actual `LICENSE` file to this repository before treating that license as formally included.

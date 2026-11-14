A **theme** gives the presentation its background, fonts, paragraph and list styles, text colors and chart palette. You can choose another theme at any time, change just the fonts, or make a reusable theme of your own.

## 1. Choose a theme

Open the presentation you want to change. The theme applies to the whole presentation.

![The Document inspector, with the theme gallery and Customize button marked](images/theme-1-document.png)

1. Open the **Document** tab of the inspector.
2. Under **Theme**, click a card. Cadenza's themes come first, followed by the classic reveal.js themes.
3. Click **Customize…** to open the Theme Builder with the current theme as a starting point.

Text using the theme's fonts and colors changes with it. A font, color or slide background you set explicitly keeps that choice. If a change seems to have no effect, check those overrides in the **Format** inspector and **Document > Typography**.

## 2. Make your own theme

The Theme Builder previews changes before you apply them to your slides. In Cadenza 0.3.5, settings are grouped into **Theme**, **Typography**, **Paragraphs**, **Lists** and **Colors**. The Paragraphs and Lists sections bring their sample slides to the top of the preview.

![The Lists section of the Theme Builder, with controls for level two and a preview of all nine levels](images/theme-4-lists.jpg)

1. Under **Theme**, give the theme a **Name** and, optionally, an **Author**. Choose a **Dark** or **Light** base, a background color and, if wanted, a gradient.
2. Under **Typography**, choose fonts and weights for **Headings** and **Body text**. Adjust heading line spacing, tracking (letter spacing) and uppercase. The base size affects ordinary reveal.js content; Cadenza text boxes keep the size chosen by their layout or Format settings.
3. Under **Paragraphs**, choose alignment, line spacing, space before and after, left/right indents and first-line indent. A negative first-line indent creates a hanging indent.
4. Under **Lists**, choose a level from 1 to 9 and set its bullet, numbering style, indent, item spacing, marker color and marker size. **Classic**, **Outline** and **Minimal** presets change marker styles at every level while keeping spacing and colors.
5. Under **Colors**, choose the heading, text, accent and link colors. **Chart & Shape Palette** sets the default series and shape colors.
6. Check the **Live preview**, including paragraphs, nested lists, smaller text and chart labels.
7. **Save to My Themes** saves the theme for reuse. **Apply to Presentation** saves it and applies it to the open presentation.

Distances in `em` scale with text size: `0.5em` is half the font size. Each list indent is relative to its parent level. Empty item spacing means automatic spacing (half the paragraph spacing); `0` removes the gap. An empty marker color follows the text color.

Existing text boxes keep explicit alignment, line spacing and paragraph spacing. Enable **Use theme paragraph settings in existing text boxes** to reset those three overrides across the presentation when applying the theme. Fonts, sizes, content and inline formatting remain. Applying and resetting form one Undo step. To reset just one selected text box, use **Use theme paragraph settings** in the Format inspector. Explicit inline HTML formatting remains an override.

Saved themes appear under **My themes**. Right-click one to edit, duplicate, export or delete it from that list. A presentation stores its own copy of the custom theme, so another computer does not need to install it first. Editing a saved theme does not silently change other presentations; apply it to each deck that should use the changes.

## 3. Choose fonts

Font pickers are available in the Theme Builder, in **Document > Typography** for the whole presentation, and in the **Text** settings for an individual text box.

![The font picker, with the search and Playfair Display marked](images/theme-3-fonts.png)

1. Open a font picker and type a family name, such as `Playfair`. Use the category buttons to narrow the Google Fonts list.
2. Click the family to download it into the presentation. Wait for the download to finish before going offline.

The catalog is available offline, but downloading a new Google font needs an internet connection. Embedded fonts appear under **Document > Typography > Embedded fonts** and travel with saved presentations and web exports.

**On this computer** lists system fonts. Selecting one does not embed its files: another computer needs that font installed to reproduce it. Use an embedded Google font when the presentation must keep its typography elsewhere.

## Share a theme

In the Theme Builder, choose **Export > Theme File (.cadenza-theme)…**. This file includes the theme's embedded fonts. Someone else can use **Document > Theme > Import…** to add it to My themes and apply it.

**Export > reveal.js CSS…** produces a stylesheet for a reveal.js presentation, including paragraph and list settings. Those settings also travel with Cadenza presentations and their web exports. Use `.cadenza-theme` when you want to exchange an editable Cadenza theme. Older themes receive compatible defaults when imported; older Cadenza versions do not render the new customization options.

For styling specific to one presentation, **Document > Custom CSS** applies CSS after the theme. Scope rules to `.reveal`, as in the example shown in that field. [[How to customize a presentation with CSS]] provides copyable rules and before-and-after examples.

Continue with [[How to arrange objects with guides]] or [[How to export and share a presentation]].

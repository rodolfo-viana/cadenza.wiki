A **theme** gives the presentation its background, fonts, text colors and chart palette. You can choose another theme at any time, change just the fonts, or make a reusable theme of your own.

## 1. Choose a theme

Open the presentation you want to change. The theme applies to the whole presentation.

![The Document inspector, with the theme gallery and Customize button marked](images/theme-1-document.png)

1. Open the **Document** tab of the inspector.
2. Under **Theme**, click a card. Cadenza's themes come first, followed by the classic reveal.js themes.
3. Click **Customize…** to open the Theme Builder with the current theme as a starting point.

Text using the theme's fonts and colors changes with it. A font, color or slide background you set explicitly keeps that choice. If a change seems to have no effect, check those overrides in the **Format** inspector and **Document > Typography**.

## 2. Make your own theme

The Theme Builder previews changes before you apply them to your slides.

![The Theme Builder, with background, typography, colors, preview and save buttons marked](images/theme-2-builder.png)

1. Give the theme a **Name** and, optionally, an **Author**. Choose a **Dark** or **Light** base, a background color and, if wanted, a gradient.
2. Under **Typography**, choose fonts for **Headings** and **Body text**. Adjust the heading weight, tracking (letter spacing), uppercase setting and base text size.
3. Under **Colors**, choose the heading, text, accent and link colors. **Chart & Shape Palette**, further down, sets the default series and shape colors.
4. Check the **Live preview**, including its smaller text and chart labels.
5. **Save to My Themes** saves the theme for reuse. **Apply to Presentation** saves it and applies it to the open presentation.

Saved themes appear under **My themes**. Right-click one to edit, duplicate, export or delete it from that list. A presentation stores its own copy of the custom theme, so another computer does not need to install it first.

## 3. Choose fonts

Font pickers are available in the Theme Builder, in **Document > Typography** for the whole presentation, and in the **Text** settings for an individual text box.

![The font picker, with the search and Playfair Display marked](images/theme-3-fonts.png)

1. Open a font picker and type a family name, such as `Playfair`. Use the category buttons to narrow the Google Fonts list.
2. Click the family to download it into the presentation. Wait for the download to finish before going offline.

The catalog is available offline, but downloading a new Google font needs an internet connection. Embedded fonts appear under **Document > Typography > Embedded fonts** and travel with saved presentations and web exports.

**On this computer** lists system fonts. Selecting one does not embed its files: another computer needs that font installed to reproduce it. Use an embedded Google font when the presentation must keep its typography elsewhere.

## Share a theme

In the Theme Builder, choose **Export > Theme File (.cadenza-theme)…**. This file includes the theme's embedded fonts. Someone else can use **Document > Theme > Import…** to add it to My themes and apply it.

**Export > reveal.js CSS…** produces a stylesheet for a reveal.js presentation. Use `.cadenza-theme` when you want to exchange an editable Cadenza theme.

For styling specific to one presentation, **Document > Custom CSS** applies CSS after the theme. Scope rules to `.reveal`, as in the example shown in that field. [[How to customize a presentation with CSS]] provides copyable rules and before-and-after examples.

Continue with [[How to arrange objects with guides]] or [[How to export and share a presentation]].

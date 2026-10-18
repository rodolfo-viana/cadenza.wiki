**Document > Custom CSS** adds styling to one presentation after its theme. Use it for a small visual adjustment that the normal formatting controls do not provide.

## Add a rule

Save your presentation first. Open the **Document** inspector, scroll down, and expand **Custom CSS**.

![The Document inspector with Custom CSS expanded and a rule for title tracking](images/css-1-editor.png)

Paste this example to tighten the letter spacing of text using the **Title** style:

```css
.reveal .cz-role-title {
  letter-spacing: -0.04em;
}
```

The selector targets Cadenza's title text inside the presentation. It does not apply to an ordinary body-text box simply because that box sits at the top of a slide.

## Try a visible accent

This version adds a line below titles as well as changing their spacing. Download [title-accent.css](files/title-accent.css) or paste the complete rule:

```css
.reveal .cz-role-title {
  letter-spacing: -0.04em;
  border-bottom: 4px solid #0f766e;
  padding-bottom: 12px;
}
```

![A title slide before adding the CSS rule](images/css-2-before.png)

![The same slide after the title spacing and accent rule is applied](images/css-3-after.png)

The line follows the width of the title's text container. Added borders and padding can need more room: resize the title box if the result is clipped or overlaps the next object.

## Add another small rule

Put new rules below the existing one. For example, this makes links within slide text use a thicker underline:

```css
.reveal .cz-text a {
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 0.15em;
}
```

Keep selectors scoped to **`.reveal`**. Prefer the inspector for fonts, colors and object sizes; explicit object formatting can override an ordinary CSS rule. Cadenza's `cz-` class names are implementation details and may change in a future version.

## Check and undo changes

Change one rule at a time and check the editor, the show (**Shift+F5**) and your intended export. CSS travels with the `.cadenza` presentation and web exports; print styling can produce differences, so inspect PDFs separately.

If a rule has no effect, check the selector, braces and semicolons, and make sure the object has the expected text style. If the result is wrong, remove the rule from Custom CSS or use **Ctrl+Z**. Clearing the field restores the presentation's normal theme and object formatting.

To create a reusable theme instead, follow [[How to choose fonts and make a theme]].

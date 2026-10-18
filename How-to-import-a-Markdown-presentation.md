Cadenza imports a Markdown outline as editable slides. It understands reveal.js-style slide separators and speaker notes, and chooses layouts from the content of each slide.

## 1. Prepare an outline

Save your text as a UTF-8 `.md` file. To try the importer, use [coffee-talk.md](files/coffee-talk.md), which makes four slides: a title, a list with speaker notes, a code example and a brewing ratio.

The basic structure is:

```markdown
# From bean to cup

A short talk about coffee

---

## Three stages

- Pick
- Roast
- Brew

Note: Ask the audience which stage they know best.

--

## More about roasting

This is a vertical sub-slide of Three stages.
```

Use `---` on a line of its own for a new top-level slide (`***` also works). Use `--` for a vertical sub-slide. Put `Note:` or `Notes:` at the start of a line: everything after it, up to the next slide separator, becomes speaker notes. Separators and note markers inside code blocks stay as code.

## 2. Import it

Create a presentation with the theme and slide size you want, or open one you want to extend.

![The main menu with Import Markdown marked](images/import-1-menu.png)

1. Choose **Menu > Import Markdown…** and select the file.
2. If the presentation already has content, choose **Add Slides** to append the imported slides, or **Replace All** to replace its slides. A new presentation's untouched first slide is replaced automatically.
3. Review the slides, adjust their layouts and save the result as a `.cadenza` file.

The presentation's theme and size are kept. The import is undoable with **Ctrl+Z**. Editing the Markdown file afterwards does not update the imported slides: there is no live link to it.

![The imported coffee talk, with its four slides marked as 1 and its speaker notes marked as 2](images/import-2-slides.png)

## What becomes editable

The first heading on each slide becomes its title. Paragraphs and lists become text, and later headings stay in the body text.

| Markdown content | Result |
| --- | --- |
| First code block | A code object, with the fence's language used for highlighting |
| A first code block labeled `mermaid` | An editable diagram |
| Additional code blocks | Code kept in the body text |
| `![Description](photo.png)` | An image object, with the description as alternative text |
| `$x^2$` or `$$x^2$$` in text | Inline or display math |
| `Note:` or `Notes:` | Speaker notes |

Use one main code block per slide if you want to style and highlight it as a code object. See [[How to present code]], [[How to add a diagram]] and [[How to write equations]].

## Images and formatting

Local image paths are resolved relative to the Markdown file. For `![Beans](images/beans.png)`, keep an `images` folder beside the `.md` file. Successfully imported local images are stored inside the presentation; unreadable local images are omitted, so check every slide after import.

HTTP and HTTPS image URLs remain remote references. To make the presentation usable offline, replace those images with local files or download them through the Media Library.

The importer builds slides from content; it does not reproduce a complete reveal.js website, its plugins, custom theme or arbitrary HTML. Review text wrapping, image placement and notes, then continue with [[How to organize slides]].

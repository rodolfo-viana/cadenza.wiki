Make the main message available as readable text, describe meaningful visuals, and give viewers time to follow the presentation. These steps improve access, but they do not by themselves establish that an exported presentation meets an accessibility standard.

## Describe meaningful images

Select an image, open **Format**, and find **Image > Description**. Write the information the picture contributes to this slide, rather than its filename.

![An image selected in Cadenza with its Description field marked](images/accessibility-1-description.png)

For example, a chart screenshot could use: `Cold brew rises from 95 cups in January to 480 in June; latte falls from 610 to 520.` A complex figure also needs a nearby explanation or an accessible table of its data. W3C's [images tutorial](https://www.w3.org/WAI/tutorials/images/) explains how descriptions depend on the image's purpose.

Cadenza writes an image's Description as alternative text in web exports. Review descriptions supplied by the Media Library to make sure they fit your use of the picture. Charts, diagrams and backgrounds do not have the same image Description field; add their main point as ordinary text and provide the underlying data when useful.

## Make text readable

Use real text boxes for words instead of screenshots of text. Choose a theme with clear text/background contrast, then check any colors you override yourself.

As a practical target, aim for at least **4.5:1** contrast for text against its background. WCAG permits **3:1** for qualifying large text, but slide scaling changes the apparent size; do not judge readability solely by the editor's font-size number. See W3C's [contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

Play the slides at the intended display size. Enlarge labels and reduce the amount of text if they are hard to read. A solid or quiet background is usually easier to read than a detailed moving image; see [[How to customize slide backgrounds]].

## Make chart series distinguishable

Use names, shapes and a written takeaway alongside color. W3C's [guidance on color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) explains why color alone should not carry information.

![The coffee-sales chart with a circle, square and triangle distinguishing its three named series](images/chart-format-1-series.png)

1. Select a line, dot or scatter chart and open **Format**.
2. Choose a different **Point shape** for each series and keep **Legend** enabled.
3. Add a text box with the finding you want viewers to notice. Say the finding aloud when presenting.

For example: `Cold brew sales rise each month in this illustrative dataset.` See [[How to customize chart axes and labels]] for the controls.

## Reduce motion and leave time to read

For a version with less motion, choose **Document > Transitions > Slides > None** and **Backgrounds > None**. Check each slide's **Animate > Transition > Effect** for an explicit override; choose **Presentation default** or **None**. Turn off **Magic Move** on slides that use it, and remove motion paths or unnecessary builds from objects. A deck-level transition choice does not remove those object animations.

Keep **Document > Playback > Auto-advance** at `0` and check for nonzero slide overrides if viewers need to control the pace. Avoid flashing content. For videos, supply captions or a transcript through your media or accompanying material; Cadenza does not generate them.

## Check the delivered version

Test the HTML or PDF you will actually share. Try keyboard navigation, text selection and, when relevant, a screen reader. Image descriptions in HTML do not guarantee that a printed PDF will have equivalent tagging or reading order.

Provide a text outline, transcript or data table alongside the slides when the visual presentation alone would leave information out. [[How to export and share a presentation]] explains the differences between delivery formats.

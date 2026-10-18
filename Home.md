Welcome to the Cadenza wiki. Cadenza is a desktop presentation app for Linux and Windows, built on reveal.js. These guides walk through making slides, adding data and media, animating a talk, and sharing it.

The screenshots and menu names use the English interface. Change the interface language in **Menu > Settings… > Language**; this does not translate your slides. Keyboard shortcuts use **Ctrl** on both supported platforms.

## Start here

Install Cadenza from the project's [Releases page](https://github.com/rodolfo-viana/cadenza/releases), then follow [[How to make your first presentation]]. It covers the editor, themes, slide layouts and saving a `.cadenza` file.

![The editor, with the slide list, toolbar, canvas, inspector and Play button marked](images/first-2-editor.png)

If you already have an outline, [[How to import a Markdown presentation]] turns it into editable slides.

## Design and edit

A theme sets the presentation's fonts and colors. Layouts give each slide a starting arrangement; you can then move, resize and style its objects.

- [[How to choose fonts and make a theme]]
- [[How to organize slides]]: reorder, duplicate, skip and make vertical sub-slides
- [[How to arrange objects with guides]]: alignment, spacing, layers and snapping
- [[How to add a table]]
- [[How to present code]]: syntax highlighting and highlighting lines as you speak

## Add data and media

Charts, maps, equations and diagrams stay editable in Cadenza. Downloaded images and local video files travel with the presentation; online videos and live web pages need a connection when shown.

- [[How to make a chart from a CSV file]]
- [[How to make a map]]
- [[How to add images and videos]]
- [[How to add a diagram]]
- [[How to write equations]]

## Animate

Builds reveal parts of one slide as you speak. Magic Move animates changes between consecutive slides, and motion paths move an object within a slide.

- [[How to build a slide step by step]]
- [[How to animate a chart]]
- [[How to use Magic Move]]
- [[How to move an object along a path]]

## Present and share

Use the presenter display for your notes and teleprompter. Export a web presentation for playback without Cadenza, or a PDF for reading and printing.

- [[How to present with the presenter display]]
- [[How to export and share a presentation]]
- [[Keyboard shortcuts]]
- [[Troubleshooting]]

## Try the examples

The guides use a coffee-themed talk. The CSV files contain **illustrative values**, not research data, production statistics or measured confidence intervals. Save a linked file to your computer before opening it in Cadenza.

| File | Use it for |
| --- | --- |
| [coffee-sales.csv](files/coffee-sales.csv) | Six months of sales, with one series for each drink |
| [coffee-tasting.csv](files/coffee-tasting.csv) | Scores with lower and upper error-bar ends |
| [coffee-countries.csv](files/coffee-countries.csv) | A world map with one value per country |
| [coffee-talk.md](files/coffee-talk.md) | Four slides to import from Markdown |

## Help improve Cadenza

If something does not work, start with [[Troubleshooting]]. For bug reports, translations or code contributions, see the project's [contributing guide](https://github.com/rodolfo-viana/cadenza/blob/main/CONTRIBUTING.md). Include the Cadenza version from **Menu > About Cadenza** when reporting a problem.

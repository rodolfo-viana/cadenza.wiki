These answers cover installation, file compatibility, offline use and sharing. For a feature that is not behaving as expected, use [[Troubleshooting]].

## Which systems can run Cadenza?

Current releases support Linux and Windows. macOS packages from older releases are no longer maintained. Start with [[How to install and update Cadenza]] to choose a package.

## Can I open a PowerPoint, Keynote or PDF file?

The editor opens `.cadenza` presentations and imports reveal.js-style Markdown. It does not import `.pptx`, `.key` or PDF files as editable slides. Exported HTML also cannot be opened back into the editor as a presentation.

If you have a text outline, save or adapt it as Markdown and use [[How to import a Markdown presentation]]. Images can be inserted as image objects, but pictures of slides do not recover their editable text, charts or animations.

## Can I paste data from a spreadsheet?

Yes. Copy cells, open **Chart > From Data…**, and paste them into the data field. You can also open CSV or TSV files. Cadenza does not need the spreadsheet application to remain open and does not maintain a live link to it. To update a chart later, use **Edit as CSV…** and paste or open the new data.

See [[How to make a chart from a CSV file]] and [[Chart gallery and data recipes]].

## Does Cadenza need an account or an internet connection?

No account is needed to create, edit, save or present local content. A connection is needed for online content or a new download:

| Feature | Works offline? |
| --- | --- |
| Editing, saved charts, maps, equations and rendered diagrams | Yes. |
| Images and video files already stored in the presentation | Yes. |
| Embedded Google fonts already downloaded | Yes. |
| Searching for photos/GIFs, or downloading them or new Google fonts | No. |
| YouTube, Vimeo, live web pages and remote image URLs | No. |
| Checking for and downloading updates | No. |

The Google Fonts catalog can be searched offline, but choosing a family that has not been downloaded still needs a connection. Installed packages normally check for updates when they start; disable that check under **Settings > Updates** if wanted. Test the saved presentation with the network disconnected before relying on offline playback.

## What is stored inside a `.cadenza` file?

It carries the slide data, notes, skipped slides, local media and embedded fonts used by the presentation. Custom themes and presentation CSS travel with it too. Online embeds and remote URLs remain references to their servers, and selecting a system font does not embed that font's files.

Media-library API keys are stored outside the presentation, in the system credential store. Sharing a presentation does not share those keys. See [[How to choose fonts and make a theme]] and [[How to add images and videos]].

## Do recipients need Cadenza?

They need Cadenza to edit a `.cadenza` file. An exported HTML presentation plays in a browser; a PDF opens in a PDF reader and has static pages. For a website-folder export, send the whole folder or a ZIP of it, including its libraries and assets.

See [[How to export and share a presentation]] for choosing a format.

## Can recipients see my notes or skipped slides?

An editable `.cadenza` file contains both. Exported HTML includes speaker notes, even when the audience view does not display them. Skipped slides are omitted from the show, web exports and printouts.

If notes must not be shared, save a separate copy, clear its notes and export that copy. Skipping a slide does not remove it from an editable file you send.

## Can I use the presenter display with one screen?

Yes. Enable **Use Presenter Display** in the menu beside Play, then press **X** during the show to switch between it and the audience window. In a video call, share the audience window rather than the entire desktop. See [[How to present with the presenter display]].

## Does saving happen automatically?

Use **Ctrl+S** to save your file. Crash-recovery checkpoints are a separate safeguard: the latest checkpoint may not contain the last edits. If Cadenza closes unexpectedly, look for a recovery entry on the welcome screen, inspect it and save the recovered presentation.

## Can I reuse a presentation's design?

Use **Save As…** to make an editable copy of a presentation. For a reusable palette and typography, save a custom theme and export a `.cadenza-theme` file. Import it through **Document > Theme > Import…** on another computer.

## Why are some settings missing?

The inspector changes with the selection: select an object to format that object, or click empty canvas space for slide settings. Chart controls also depend on the chart type. Automatic-update controls are available in supported installed packages, rather than builds run directly from source.

Check the version in **Menu > About Cadenza** and consult [[Keyboard shortcuts]] or [[Troubleshooting]] for the next step.

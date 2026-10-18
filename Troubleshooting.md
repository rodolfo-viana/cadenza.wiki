Start by checking which window or part of the editor has focus, then use the matching section below. If the problem continues, the last section explains what to include in a bug report.

## I cannot see the inspector or speaker notes

Press **Ctrl+Alt+I** to show the inspector and **Ctrl+Alt+N** to show speaker notes. The toolbar's zoom menu, usually labeled **Fit**, also has a **Speaker Notes** switch. **Ctrl+0** fits the slide back into the editing area.

If a shortcut types into a text box instead of acting on objects or slides, finish editing and click the canvas or slide list first. **Ctrl+K** lets you find commands by name.

## The presenter display or teleprompter is missing

Open the menu next to **Play** and enable **Use Presenter Display**. Enable **Teleprompter** there to show it from the start. With one screen, press **X** during the show to switch to the presenter display.

Teleprompter controls such as **T** and **S**, and timer controls such as **Shift+P**, work when the **presenter display** has keyboard focus. Click that window before using them. If the teleprompter has nothing to scroll, add speaker notes to the current slide. See [[How to present with the presenter display]].

## A font looks different on another computer

Fonts chosen from **On this computer** depend on what is installed there. Choose a font from **Google Fonts**, wait for it to download, and save or export again. Check **Document > Typography > Embedded fonts** to see what the presentation carries with it.

The font catalog can be searched offline, but a new font needs a connection to download. See [[How to choose fonts and make a theme]].

## A photo search or online video does not work

Check the connection first. Openverse and Wikimedia Commons do not require your own key; Pexels, Pixabay and GIPHY do. Review their setup in **Menu > Settings… > Integrations**.

Try opening a video's page in your browser. A provider can restrict playback or embedding, and a local HTML export can behave differently from a hosted one. A supported video file inserted from your computer works without the online provider. See [[How to add images and videos]].

## Saving or exporting reports missing media

Cadenza refuses to save or export when media referenced by the presentation is missing. Read the error for the affected media, then replace the image or video, choose a new slide background, or remove the affected object. Retry the save or export afterwards.

If a copy of the original `.cadenza` file still opens correctly, use that copy to recover the material. Do not delete the original while working on a repair. If the error instead says Cadenza is missing its own bundled files, reinstall the app and retry.

## A CSV produces the wrong chart or no chart

Check **First row names the columns**, the assigned column roles, and **Swap rows and columns**. A column of category names should be **Labels**; measured values should be **Values**. Use **Ignore** for columns you do not want to plot.

For decimal commas, separate cells with semicolons or tabs, for example `Light;7,8;7,1;8,4`. Comma-separated data uses a decimal point. Make sure error-bar columns are assigned to **Lower end**, **Upper end** or an error-amount role, rather than being treated as extra series.

For a map, check the selected map and the unmatched-name message under the data grid. Use **Add All Regions** to see the expected region names. The examples in [[How to make a chart from a CSV file]] and [[How to make a map]] provide small inputs to compare against.

## An imported image is missing

Local image paths in Markdown are relative to the `.md` file. Keep the image folders beside it when moving the outline to another computer, then import again. Remote image URLs still require the server to be available. See [[How to import a Markdown presentation]].

## Cadenza closed unexpectedly

Reopen Cadenza and check the welcome screen for a recovery entry. Recover it, inspect the slides and save the result. Recovery restores the latest available checkpoint, which may not contain the final edits before the crash; regular **Ctrl+S** saves still matter.

## Report a problem

Use [Report a bug](https://github.com/rodolfo-viana/cadenza/issues/new?template=bug_report.yml) and include enough detail for someone else to reproduce it:

- Your Cadenza version from **Menu > About Cadenza**, operating system and installation format.
- The steps you took, what you expected and what happened, including the exact error message.
- A small `.cadenza` file that demonstrates the problem, if possible, plus a screenshot for a visual issue. Zip the `.cadenza` file first so GitHub accepts the attachment.

Before attaching a presentation, check its notes, skipped slides and media for material you do not want to share. For contribution details, see [CONTRIBUTING.md](https://github.com/rodolfo-viana/cadenza/blob/main/CONTRIBUTING.md).

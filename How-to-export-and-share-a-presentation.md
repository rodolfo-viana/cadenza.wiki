Save a `.cadenza` file when someone needs to edit your presentation. Export a web presentation when they need to play it without Cadenza, or a PDF when they need to read or print it.

## Choose a format

The main menu (☰) has **Save**, **Save As…** and an **Export** submenu. The formats serve different purposes:

![The main menu, with Export marked as 1 and its three format choices marked as 2](images/export-1-menu.png)

| Format | What you send | What the recipient needs |
| --- | --- | --- |
| `.cadenza` | One editable file with slides, local media and embedded fonts | Cadenza |
| Single HTML | One `.html` file with the presentation's bundled libraries and local assets | A web browser |
| Website folder | The whole folder, including `index.html`, `lib/` and any `assets/` folder | A web browser or static web hosting |
| PDF | A static document, one page per slide | A PDF reader |

Keep the `.cadenza` original for later editing. HTML and PDF are delivery formats; Cadenza's **Open…** command does not turn them back into an editable presentation.

## Export a single HTML file

This is convenient for sending a presentation as one file, including its builds and transitions.

1. Choose **Menu > Export > Export as Single HTML File…**.
2. Choose a name and location ending in `.html`.
3. Use **Show in Folder** in the completion message, then open the file in a browser and play through it.

Large videos make the file large too. YouTube, Vimeo, live web pages and remote images referenced by imported Markdown still need a connection; exporting does not download them. Downloaded photos, local media and embedded fonts work offline.

## Export a website folder

Use a folder when you want to host the presentation on a web server, or keep its assets as separate files.

1. Choose **Menu > Export > Export as Website (folder)…**.
2. Choose the parent location and name the new folder.
3. Open its `index.html` to check the result. To publish it, upload the **whole folder's contents** to your static web host, preserving the directory structure.

Sending only `index.html` leaves out its libraries and media. Zip the whole folder if you need to transfer it as one attachment. Online video providers may impose restrictions on local files, so check hosted playback too if the presentation includes them.

## Export a PDF or print

PDFs keep the slides' layout, but cannot play animations or videos.

1. Choose **Menu > Export > Export as PDF / Print…**, or press **Ctrl+P**.
2. On **Windows**, click **Save PDF…** in the print window to save a PDF with one slide per page. **Print…** opens the paper-printing dialog.
3. On **Linux**, choose **Print to File** (PDF) or **Save as PDF** in the system print dialog. Use **Print / Save PDF…** in the print window to reopen that dialog.
4. Open the saved PDF and check its pages before sending it.

Builds are combined on each slide, rather than printed as a page for each click. Cadenza tries to capture a still frame for videos and a preview for supported online videos; check these pages because a preview may be unavailable. Live camera objects are omitted from both PDFs and web exports.

## Review what you are sharing

Speaker notes are included in `.cadenza` files **and exported HTML**, even though they are not drawn on the audience's slides. If you need to remove private notes, save a separate copy, clear its speaker notes and export that copy.

Skipped slides remain in an editable `.cadenza` file, but are omitted from the show, web exports and printouts. See [[How to organize slides]].

Before sending a web export, try it with the recipient's expected connection and browser. If Cadenza reports missing media while saving or exporting, follow [[Troubleshooting]] to replace or remove the affected objects.

Auto-advance moves through a presentation without a click for every slide. Combine it with looping for a display at a reception desk, exhibition or event.

## Set up the sequence

Start with a few short slides whose text can be read in the time available. Download [automatic-presentation.cadenza](files/automatic-presentation.cadenza) for a three-slide example using local content.

1. Put the slides in the order you want. Skip any that should stay out of the show.
2. For a simple sequence, keep them at the top level. Vertical sub-slides are explained in [[How to organize slides]].
3. Open **Document > Playback**.

![The Document inspector with Loop presentation, Auto-advance and Navigation marked](images/automatic-1-playback.png)

Set **Auto-advance** to `6` seconds and enable **Loop presentation**. Choose **Linear (all slides in a row)** for sequential navigation, and leave **Scroll view (web page style)** off for this example. The presentation-wide value `0` turns automatic advancing off.

## Give one slide more time

A detailed slide may need longer than the rest of the presentation.

![The Animate inspector with a slide's Auto-advance set to 10 seconds](images/automatic-2-slide-timing.png)

1. Select that slide and click empty canvas space.
2. Open **Animate** and set its **Auto-advance** to `10` seconds.
3. Leave other slides at `0` to use the presentation-wide interval.

Here **0 means inherit**, so it does not pause a slide when the whole presentation has a nonzero interval. The supplied example uses 6 seconds, 10 seconds, then 6 seconds before looping.

## Account for builds and media

Auto-advance also advances builds. A slide with three separate reveals needs several advances before the following slide appears. Remove unnecessary builds for a simple display, or rehearse every reveal at the chosen interval.

Set video objects to **Play automatically** if visitors should not need to start them. Check whether each video finishes, repeats or is cut off by the timing. Online videos and web pages still need a connection; use local media for a display that must work offline.

## Rehearse the loop

Press **F5**, then let the show run through at least two full loops without input. Check the reading time, video playback, the transition back to the first slide and whether any slide is skipped unexpectedly.

Manual navigation can pause reveal.js's automatic advancing. If a rehearsal stops after you click or use navigation keys, end it with **Esc** and start again with **F5**. For unattended use, also set the computer's display and sleep preferences so the screen stays on.

Disable **Use Presenter Display** in the menu beside **Play** if this display does not need a notes window. If you export the presentation to HTML, rehearse the exported file in the browser that will run it; browser autoplay rules can affect media. See [[How to export and share a presentation]].

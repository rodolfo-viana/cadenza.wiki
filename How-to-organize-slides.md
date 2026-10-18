The slide list on the left controls the order of a presentation. You can move several slides together, keep optional slides out of the show, and group detail slides into vertical stacks.

## Select and reorder

Click a thumbnail to edit that slide. Selection in the slide list is separate from selecting objects on the canvas.

![The slide list and right-click menu: the selected slide is marked as 1, Skip Slide as 2 and the option to return a sub-slide to the top level as 3](images/slides-1-menu.png)

1. **Shift+click** selects a range; **Ctrl+click** adds or removes individual slides from the selection.
2. Drag the selected thumbnail or group to a new position. The insertion marker shows where it will land.
3. Right-click for **Duplicate Slide**, **Delete Slide** and **New Slide with Layout**. **Ctrl+Shift+D** duplicates the selected slides.

With the slide list focused, **Enter** adds a slide, **↑/↓** selects the previous or next slide, and **Home/End** selects the first or last. Use **Ctrl+Z** to undo a move or deletion.

## Keep a slide out of the show

Right-click a slide and choose **Skip Slide**. Its thumbnail gets a skipped indicator, but the slide stays editable in the presentation. Choose **Don’t Skip Slide** to include it again.

Skipped slides are omitted from presentation playback, web exports and printouts. They are still saved inside the `.cadenza` file, so skipping is useful for rehearsal or alternate versions of a talk, not for removing material from a file you share.

## Make vertical sub-slides

A vertical stack puts supporting slides below a top-level slide. For example, put a short summary at the top and its detailed charts underneath.

![An indented sub-slide in the slide list, marked as 1, and its Vertical sub-slide setting in the inspector, marked as 2](images/slides-2-stack.png)

1. Place a detail slide immediately after the slide it belongs to.
2. Right-click it and choose **Make Vertical Sub-slide**, or press **Tab** with the slide list focused.
3. Repeat for more detail slides in that stack. Choose **Make Top-level Slide**, or press **Shift+Tab**, to bring a slide back to the main level.

With **Document > Playback > Navigation** set to **Default (←→ and ↑↓)**, the audience window uses **←/→** between horizontal positions and **↑/↓** within a stack. **Space** advances through the sequence, including builds and sub-slides. Choose **Linear (all slides in a row)** for sequential navigation. The presenter display's **Next** and **Previous** buttons always move through the sequence.

## Advance automatically

Use **Document > Playback > Auto-advance** to set the presentation's interval in seconds. `0` turns the presentation-wide timer off. Turn on **Loop presentation** to start over after the last slide.

To set a different interval for one slide, select it, click an empty part of the canvas and open **Animate > Auto-advance**. Here, `0` means **use the presentation setting**; it does not disable an interval set for the whole presentation.

Auto-advance also steps through builds. Rehearse the actual timing with **F5**, especially on slides with video or several builds. See [[How to build a slide step by step]] and [[How to present with the presenter display]].

For a complete example with a downloadable deck, follow [[How to make a presentation play automatically]].

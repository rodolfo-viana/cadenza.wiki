A **build** makes an object appear (or change, or leave) with a click during the show, so the audience sees each point when you get to it.

![A slide building one object per click: Pick, an arrow, Roast, an arrow, Brew](images/builds-2-show.gif)

## Give objects a build

![The Animate inspector with a selected shape, its Build in effect, its step and the Build Order marked](images/builds-1-panel.png)

1. Select an object on the slide. To give several objects the same build, Shift+click them all.
2. In the **Animate** tab of the inspector, choose a **Build in** effect: **Appear (fade)**, **Fade up**, a **Wipe**, **Zoom in**…
3. Each new build gets the next **Step**: the first click shows step 1, the next click step 2, and so on. Objects with the same step appear together, so set two objects to the same number to bring them in at once.
4. The **Build Order** list shows the slide's builds in the order they play. Click one to select its object, and use the arrows to move it earlier or later.

In this example, the boxes **Fade up** and the arrows **Wipe from left**, alternating, in five steps.

## Other kinds of builds

- **Emphasis** effects act on an object that is already visible: **Grow**, **Shrink**, **Dim**, **Strike through** and three highlight colors. Use one to point at something you're talking about.
- **Appear, then disappear** and **Appear, then dim** bring an object in at its step and take it away (or dim it) at the next one.
- A **Build out** effect fades out or dims an object later, at its **Out step**.
- A chart can build one series or slice at a time: see [[How to animate a chart]].
- An object can also travel across the slide: see [[How to move an object along a path]].

## Transitions between slides

With nothing selected, the **Animate** tab shows the slide's **Transition**: how the slide arrives (**Dissolve**, **Push**, **Cube**, **Zoom**…) and how fast. **Auto-advance** moves to the next slide by itself after a number of seconds. The default transition for every slide is in **Document > Transitions**.

**Magic Move** is a special transition that moves objects from one slide to their new places on the next: see [[How to use Magic Move]].

## During the show

Click, or press →, Space or Page Down, to play the next build; ← or Page Up goes back one step. Builds play the same way in exported web pages.

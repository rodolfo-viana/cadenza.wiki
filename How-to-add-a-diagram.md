Cadenza draws diagrams from text written in [Mermaid](https://mermaid.js.org): flowcharts, sequence diagrams, class and state diagrams, entity relationships, Gantt charts, pie charts, mind maps, timelines, Git graphs, user journeys and quadrant charts. You describe the boxes and arrows; Cadenza lays them out.

## Steps

Click **Diagram** in the toolbar. A sample flowchart appears on the slide; with it selected, the **Format** inspector shows its source.

![A flowchart on the slide and its Mermaid source in the inspector, with Template, the source and the style settings marked](images/diagram-1-source.png)

1. **Template** replaces the source with an example of another kind of diagram: a good way to start a sequence diagram or a mind map without learning its syntax first.
2. Write the diagram here. The slide updates as you type; if the source has a mistake, the error shows under the box, and the last good drawing stays on the slide. This one reads:

   ```text
   flowchart LR
     A[Beans] --> B{How fine?}
     B -- Fine --> C[Espresso]
     B -- Medium --> D[Filter]
     B -- Coarse --> E[Cold brew]
   ```

   `LR` lays it out from left to right (`TD` from top to bottom), `[…]` makes a box, `{…}` a diamond, and `-- text -->` a labeled arrow. **Learn more** opens Mermaid's documentation.
3. **Style** sets the colors (**Classic**, **Neutral**, **Forest**, **Neo**, **Redux**), **Look** the drawing (**Classic**, **Sketch** or **Neo**), and **Colors** whether it follows the presentation's theme (**Auto**) or stays **Light** or **Dark**.

The same diagram with the **Forest** style and the **Sketch** look:

![The flowchart drawn in the hand-drawn Sketch look](images/diagram-2-sketch.png)

## Tips

- **Fit Box to Diagram** (under the style settings) makes the box match the drawing's proportions after you change its source.
- Diagrams are drawn in the editor and kept in the presentation as pictures, so shows and exported web pages don't need Mermaid and work offline.
- Like any object, a diagram can build in during the show: see [[How to build a slide step by step]].

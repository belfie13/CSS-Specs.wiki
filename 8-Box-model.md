# 8 Box model

**Contents**

* [8.1 Box dimensions][]
* [8.2 Example of margins, padding, and borders][]
* [8.3 Margin properties: 'margin-top', 'margin-right', 'margin-bottom', 'margin-left', and 'margin'][]
    * [8.3.1 Collapsing margins][]
* [8.4 Padding properties: 'padding-top', 'padding-right', 'padding-bottom', 'padding-left', and 'padding'][]
* [8.5 Border properties][]
    * [8.5.1 Border width: 'border-top-width', 'border-right-width', 'border-bottom-width', 'border-left-width', and 'border-width'][]
    * [8.5.2 Border color: 'border-top-color', 'border-right-color', 'border-bottom-color', 'border-left-color', and 'border-color'][]
    * [8.5.3 Border style: 'border-top-style', 'border-right-style', 'border-bottom-style', 'border-left-style', and 'border-style'][]
    * [8.5.4 Border shorthand properties: 'border-top', 'border-right', 'border-bottom', 'border-left', and 'border'][]
* [8.6 The box model for inline elements in bidirectional context][]

The CSS box model describes the rectangular boxes that are generated for elements in the [document tree][] and laid out according to the [visual formatting model][].

## 8.1 Box dimensions

Each box has a content area (e.g., text, an image, etc.) and optional surrounding padding, border, and margin areas; the size of each area is specified by properties defined below. The following diagram shows how these areas relate and the terminology used to refer to pieces of margin, border, and padding:

![Image illustrating the relationship between content, padding, borders, and margins.](https://www.w3.org/TR/2011/REC-CSS2-20110607/images/boxdim.png)   [\[D\]][]

The margin, border, and padding can be broken down into top, right, bottom, and left segments (e.g., in the diagram, "LM" for left margin, "RP" for right padding, "TB" for top border, etc.).

The perimeter of each of the four areas (content, padding, border, and margin) is called an "edge", so each box has four edges:

**content edge** or **inner edge**

The content edge surrounds the rectangle given by the [width][] and [height][] of the box, which often depend on the element's [rendered content][]. The four content edges define the box's content box.

**padding edge**

The padding edge surrounds the box padding. If the padding has 0 width, the padding edge is the same as the content edge. The four padding edges define the box's padding box.

**border edge**

The border edge surrounds the box's border. If the border has 0 width, the border edge is the same as the padding edge. The four border edges define the box's border box.

**margin edge** or **outer edge**

The margin edge surrounds the box margin. If the margin has 0 width, the margin edge is the same as the border edge. The four margin edges define the box's margin box.

Each edge may be broken down into a top, right, bottom, and left edge.

The dimensions of the content area of a box — the content width and content height — depend on several factors: whether the element generating the box has the ['width'][] or ['height'][] property set, whether the box contains text or other boxes, whether the box is a table, etc. Box widths and heights are discussed in the chapter on [visual formatting model details][].

The background style of the content, padding, and border areas of a box is specified by the ['background'][] property of the generating element. Margin backgrounds are always transparent.

[document tree]: https://www.w3.org/TR/2011/REC-CSS2-20110607/conform.html#doctree
[visual formatting model]: https://www.w3.org/TR/2011/REC-CSS2-20110607/visuren.html
[\[D\]]: https://www.w3.org/TR/2011/REC-CSS2-20110607/images/longdesc/boxdim-desc.html "Long description of illustration of box areas"
[width]: https://www.w3.org/TR/2011/REC-CSS2-20110607/visudet.html#Computing_widths_and_margins
[height]: https://www.w3.org/TR/2011/REC-CSS2-20110607/visudet.html#Computing_heights_and_margins
[rendered content]: https://www.w3.org/TR/2011/REC-CSS2-20110607/conform.html#rendered-content
['width']: https://www.w3.org/TR/2011/REC-CSS2-20110607/visudet.html#propdef-width
['height']: https://www.w3.org/TR/2011/REC-CSS2-20110607/visudet.html#propdef-height
[visual formatting model details]: https://www.w3.org/TR/2011/REC-CSS2-20110607/visudet.html
['background']: https://www.w3.org/TR/2011/REC-CSS2-20110607/colors.html#propdef-background

[8.1 Box dimensions]: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#box-dimensions
[8.2 Example of margins, padding, and borders]: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#mpb-examples
[8.3 Margin properties: 'margin-top', 'margin-right', 'margin-bottom', 'margin-left', and 'margin']: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#margin-properties
[8.3.1 Collapsing margins]: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#collapsing-margins
[8.4 Padding properties: 'padding-top', 'padding-right', 'padding-bottom', 'padding-left', and 'padding']: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#padding-properties
[8.5 Border properties]: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#border-properties
[8.5.1 Border width: 'border-top-width', 'border-right-width', 'border-bottom-width', 'border-left-width', and 'border-width']: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#border-width-properties
[8.5.2 Border color: 'border-top-color', 'border-right-color', 'border-bottom-color', 'border-left-color', and 'border-color']: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#border-color-properties
[8.5.3 Border style: 'border-top-style', 'border-right-style', 'border-bottom-style', 'border-left-style', and 'border-style']: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#border-style-properties
[8.5.4 Border shorthand properties: 'border-top', 'border-right', 'border-bottom', 'border-left', and 'border']: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#border-shorthand-properties
[8.6 The box model for inline elements in bidirectional context]: https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html#bidi-box-model
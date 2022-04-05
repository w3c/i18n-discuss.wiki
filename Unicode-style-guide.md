This constitutes a set of initial proposals for how to mark up The Unicode Standard in HTML.  The content of the wiki is a work in progress.  It will eventually be published as an HTML document, but we're using a wiki to get started.

The aim is to create HTML markup that is as simple and semantic as possible.  All presentational information will be assigned by the style sheet as far as possible.

This style guide will initially focus on providing target markup for data extracted into HTML from FrameMaker.  There will be a companion wiki page that provides a script for converting the extracted markup to a form that conforms with the style guide.  This guide won't initially address boilerplate text such as headers and footers, and the finalisation of figures and tables will be a separate project. The style guide will also be complemented by a style sheet and some small Javascript function (for things like generating a TOC).

## Inline markup





## Structural markup


### Figures

Figures are wrapped in `<figure>` tags and each tag has an id which begins with "fig_".  Ids should use underscores or camel case after the initial part – this is to make it easy to pick up an id when you want to copy it to a place that points back to the figure.

Figures usually have a caption, contained in `<figcaption>` tags. The caption appears before the body of the figure (although the dispayed location can be changed by the CSS).  No id is necessary. No figure numbering appears in the caption – numbering will be applied (and updated) automatically by the CSS.

Example:
```<figure id="fig_my_figure">
<figcaption>Caption_goes_here</figcaption>
Body_of_the_figure_here
</figure>
```

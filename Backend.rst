The design principles discussed the user facing HoloViews API in some
detail, however exploring some of the core principles behind the
internal design and organization of HoloViews will reveal just how
powerful and extensible this approach is. In particular it will serve
to make it clear how HoloViews differs from a normal plotting package.

The previous section listed the complete separation between data and
plotting as one of the core design principles. However, following the
Element, Container and Space examples one would be excused in thinking
that they are in fact intimately linked. This is an important point,
to the user the distinction between data and representation should be
immaterial, the separation exists solely as a separation of
concerns. The data should always be accessible in it's raw form, while
the precise plotting options are secondary.

Figure: Diagram of the link between Element, OptionTree and plotting
classes.

The actual link between the data structure and the rendered
representation consists of a single integer id and optionally the
assigned group and label specification. These attributes may then be
associated with specific plotting, styling and normalization options,
which are stored on a completely separate data structure. This has
numerous benefits:

* The data itself is kept separate from backend and version specific
  display and rendering options.

* Plotting options can be customized entirely separately.

* Style and plotting templates can be predefined for individual plots.

In particular the first point is important, while HoloViews uses
matplotlib as its primary backend, it is technically backend
agnostic. Due to the separation of concerns a HoloViews datastructure
may in future be rendered with any plotting backend the community
decides to implement.

Additional points to make:

* Magics, tab-completion, ease of discovery
* Rendering backends: png, svg, pdf, d3, nbagg, video

..
   Place holder for Design Principles introduction.

The element primitives are simple wrappers that hold the supplied data
with a rich, meaningful representation. An individual element is
therefore a datastructure holding the semantic contents corresponding
to a simple plot of the sort you may see in a publication. Although
the elements cover simple figures such as individual graphs, raster
images or histogram, they are not sufficient to represent more complex
figures.

A typical figure does not presents data using a single representation
but also allows comparison between data or may illustrate
commonalities or differences between different parts of the data in
different formats. In other words, a typical figure is a single object
composed of many representations. There are two universal ways of
composing visual elements together: concatenating representations
side-by-side into a single figure or overlying different multiple
sources of data onto the same pair of axes.

In HoloViews, there is an isomorphism between the visual language used
to compose a figure and the compositional datastructures that you can
build from the element primitives. When a figure composes two
different representations together, this is a reflection not only of
visual aesthetics but semantic intent: two entirely unrelated datasets
cannot be meaningfully placed in the same figure, regardless of the
other details of visualization. In other words, the semantic utility
of the composed datastructure is exactly as semantically meaningful as
the corresponding visual representation.

The composition operation of concatenating two element primitives
together is implemented by the ``+`` operator and the act of
overlaying two elements together is implemented by the ``*``
operator. There is no limit to how many elements may be related to
each other with these operators, and no limit to the depth or
complexity of these relationships and these compositions are
unconstrained by the element type.

The object built by the application of these two operators is a highly
flexible tree datastructure: intermediate node correspond either to
the ``+`` or ``*`` relationships and the leaf nodes are the element
primitives. These trees are fully indexable to allow access any
particular subtree or any leaf element. As the elements may be of
heterogeneous types, indexing is achieved by a semantic ``group`` and
``label`` string defined on all element primitives. Using the default
``group`` and ``label`` indexing, you always have a means to index
your data out of the tree using either dictionary-style or
attribute-style access. This two-level indexing system is
automatically supported by HoloViews, but the user is free implement
any indexing scheme they choose. In practice, we find the automatic
two level indexing system practical for even the most complex figures.

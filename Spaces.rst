..
   Place holder for Design Spaces introduction.

..
   The visual representation of data faces two main bottlenecks, (1) our
   perceptual limitations and (2) the limits forced on us by the flat 2D
   media we use to display it.

A single plot can represent at most a few dimensions before it becomes
visually overwhelming and cluttered. Since real world datasets often
have far greater dimensionality, however, we face a tradeoff between
representing the full dimensionality of our data, and keeping the
visual representation intelligible and therefore effective. In
practice we are limited to two or at most three spatial axes, in
addition to the color, angle and size of the visual elements. To
effectively explore higher dimensional spaces we can therefore have to
find other solutions.

One way of dealing with this problem is to lay out multiple plots
spatially, some plotting packages [Was14]_, [Wkh09]_ have shown how
this can be done easily with various grid based layouts. Another
solution, made possible by the interactivity of web-based
technologies, is to introduce interactivity, allowing the user to
reveal further dimensionality by interacting with the plots. Various
solutions exist to bring interactivity to scientific visualization
including IPython notebook widgets, Bokeh and the R language's shiny
[shiny]_ web application framework. While these tools can provide
extremely polished interactive graphics, getting them set up always
requires additional effort and custom code, placing a barrier to their
primary use case, the interactive exploration of data.

In HoloViews we solve this problem through a number of declarative and
composable data structures, which can embed visual elements in any
arbitrarily dimensioned space. These datastructures make it easy to
lay your data out in time and space and simplify transformations
between one another allowing the user to go through an iterative
process to determine how the data can be best presented. These
dimensioned spaces include:

* HoloMaps - The core data structure in HoloViews allowing visual
  Elements to be embedded in an n-dimensional space, which can be
  rendered as an animation (i.e. video) or as interactive widget.

* GridSpaces - A 1-2D data structure laying plots out in a grid, where
  each grid axis maps onto a data dimension.

* NdLayouts/NdOverlays - Dimensioned equivalents to the Layout and
  Overlay data structures introduced in the collections section.

Since these datastructures are all composable even very highly
dimensioned data can be explored trivially without having to worry
about writing custom code to draw subplots or generate interactive
widgets. This allows the user to focus on exploring their data and
gaining insights rather than writing custom code to lay out their
plots in one particular format.

In addition to the ease with which complex figures, widgets and
animations can be generated with this approach and the declarative
readable style it encourages, also has another huge benefit. It is
always clear where the data to generate a figure was drawn from and
the data always remains accessible. In fact just like all the basic
Element types, Spaces can be tabularized into a HoloViews table or
pandas dataframes and then be built back up into a different visual
representation in just a few lines of code.

To get a real sense of how composing data and generating complex
figures works within this framework we will explore some artificial
data in Figure 2. Here we will simply vary the phase, frequency and
amplitude of a sine and cosine wave and discover how we can quickly
and embed this data in a dimensioned space. The first thing we have to
do is to declare the dimensions of the space we want to explore on a
HoloMap. Once the dimensions are declared the HoloMap and the other
spaces work very much like a regular Python dictionary and can be
constructed in the same way, either by supplying a dictionary directly
with a key tuple matching the number of dimensions or via
``__setitem__`` - we will opt for the latter in this example.

To populate the space we can now iterate over all the dimension
values, here we do so with nested ``for`` loops for clarity. Once we
have populated the space we can set about visualizing it. However,
visualizing a bunch of individual curves is not very useful, we want
to see how the curves vary across this space, preferably in one
condensed plot. A ``GridSpace`` provides such a condensed
representation, however even in a ``GridSpace`` we can fit more
information on each axis by overlaying it. Using the space conversion
methods we can do so trivially, first we decide to overlay the
different phases and then we can assign the amplitude and frequency to
a ``GridSpace``. Finally we simply let the HoloViews display system
handle the plotting and rendering.

.. figure:: spaces_example.png
   :scale: 30%
   :align: center
   :figclass: w

   Example of a HoloViews Spaces object being visualized in two
   different ways. **A** A GridSpace of NdOverlays providing a
   condensed representation of the simple HoloMap of Curve Elements in
   **B**.

If we decide that this isn't a very good representation of our data,
it is trivial to rearrange the dimensions in a different way without
any need to worry about writing new plotting code. Even very
high-dimensional spaces can be trivially condensed into a single plot,
animation or widget in this way without having to worry about the plotting
details.

.. [Was14] Michael Waskom et al.. *seaborn: v0.5.0*,
		   Zenodo. 10.5281/zenodo.12710, November 2014.

.. [Wkh09] Hadley Wickham, *ggplot2: elegant graphics for data analysis*,
		   Springer New York, 2009.

.. [shiny] RStudio, Inc, *shiny: Easy web applications in R.*,
		   http://shiny.rstudio.com, 2014.

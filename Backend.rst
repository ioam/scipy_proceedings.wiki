In this section we show how HoloViews achieves a total separation of
concerns, keeping the composable datastructures we have introduced
completely separate from customization options and the plotting
code. Using a single integer id attribute, along with optional group
and label strings, we can make simple wrappers around the raw data
appear as rich, stateful and customizable objects. In the process we
will discover how useful and extensible this level of separation is,
allowing the user to quickly and easily customize almost aspect of
their plots, switch out plotting backend and render to different
formats without changing anything about the actual data wrapper.

.. figure:: simple_display_system.pdf

	Diagram of the HoloViews display and customization system,
	highlighting the complete separation between the actual displayed
	content, the customization options and the plotting and rendering
	system.

As stated above the actual link between the data structure and the
rendered representation consists of a single integer id and optionally
the assigned group and label specification. This is much like the
separation of content and styling in some markup languages like
HTML and CSS, where classes and ids may be used to customize specific
content. The declarative data structures define precisely what will be
plotted and define a rough organization into different arrangements,
e.g. grids, layouts and overlays, which may then be customized via the
options system to tweak details about the display, such as axis
settings, colors and normalization options. Finally, the plotting and
rendering happens completely in the background, such that the user
never has to worry about it.

The separation between the data and the plotting code, allows the user
to define precisely **what** they want to plot, without having to
worry about **how** to do so. In fact, the plotting code for each
Element and container type may be switched out completely, which let's
the user work with different plotting backends without even having to
worry about the different plotting APIs.

The separation between the data and the options system let's the user
get an initial impression of what their data looks like before
worrying about customizing it. Another major benefit of separating
data and customization options in this way is that all the options can
be gathered in one place. There's no longer any need to dig deep into
the documentation of a particular plotting package for a particular
option as all the options are easily accessible via a tab-completable
IPython magic. All the options are therefore easily discoverable
enabling a workflow where the visualization details of a plot can be
iteratively refined without continuously consulting some external
documentation.

This design also maps very well on the type of workflows that are
common in science, constantly switching between phases of exploration
and periods of writing up. Plots can be created without any effort,
customized through an interactive and iterative process and the final
set of plotting options can then be distilled into a small and
self-contained set of options, which are distinct from the actual data
that is being displayed.

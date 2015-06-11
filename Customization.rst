In this section we show how HoloViews achieves a total separation of
concerns, keeping the composable datastructures we have introduced
completely separate from customization options and the plotting
code. This is much like the separation of content and styling in some
markup languages like HTML and CSS, where classes and ids may be used
to customize specific content. Using a single integer id attribute,
along with optional group and label strings, we can make simple
wrappers around the raw data appear as rich, stateful and customizable
objects. In the process we will discover how useful and extensible
this level of separation is, allowing the user to quickly and easily
customize almost aspect of their plots, switch out plotting backend
and render to different formats without changing anything about the
actual data wrapper.

.. figure:: display_system.pdf
   :scale: 25%
   :align: center
   :figclass: w

   Diagram of the HoloViews display and customization system,
   highlighting the complete separation between the actual displayed
   content, the customization options and the plotting and rendering
   system. :label:`schematic`

As stated above the actual link between the data structure and the
rendered representation consists of the object type and three optional
attributes, an id, as well as group and label strings. The declarative
data structures define precisely what will be plotted, specifying the
arrangements of the plots, e.g. grids, layouts and overlays, which may
then be customized via the options system to tweak details about the
display, such as axis settings, colors and normalization
options. Finally, the plotting and rendering happens completely in the
background, such that the user never has to worry about it.

The display options are all held on a global declarative object, which
allows customizing display options. The global ``Store`` object holds
any number of tree-like datastructures, which can be customized per
type, group and label either globally or per object via the id
attribute. This provides a highly flexible styling system, allowing
the user to specify display options that apply to all objects of a
particular type or only specific subsets of them. Additionally this
system also allows for inheritance, e.g. setting the global ``Image``
colormap style option will apply the specified colormap to all
``Image`` Elements unless it has been overridden in a subgroup.

A major benefit of separating data and customization options in this
way is that all the options can be gathered in one place. There's no
longer any need to dig deep into the documentation of a particular
plotting package for a particular option as all the options are easily
accessible via a tab-completable IPython magic and are documented via
the ``help`` function. This ease of discovery once again enables a
workflow where the visualization details of a plot can be easily and
quickly iteratively refined, until the user has arrived at a succint
style specification for their polished visualization. It also means
that options are easily extendable, new options may be added at any
time and will immediately become available for tab-completion.

The diagram and example in Figure :ref:`schematic` provides an overall
summary of how the different components interact. The user defines the
actual content of their visualization separately from the display
options. The rendering system then looks up the appropriate plot type
for an object in a global registry, which is then passed the displayed
content and the display options. Once the plotting backend has
generated the plot, the resulting figure is converted to an embeddable
HTML string and displayed within the notebook. At no point does the
user have to worry about the intermediate rendering step. We can see
this directly if we look at the example, which is simply a customized
version of Figure 1. Using the ``%%opts`` magic we have customized
various display attributes about the plot including aspects,
linewidths, the ``cmap`` and the ``sublabel_format``. By printing the
string representation of the content and the options separately we can
see immediately how the two correspond, for each entry in the
``OptionsTree`` there is a corresponding object in the content, which
the specified options will apply to. Finally, in the output section we
can see how these options have altered the rendered output of our
example from Figure :ref:`layout`, which remains almost entirely
unchanged except for a modified ``id`` value.

The separation between the data and the plotting code, allows the user
to define precisely **what** they want to plot, without having to
worry about **how** to do so. In fact, the plotting code for each
Element and container type may be switched out completely, which let's
the user work with different plotting backends without even having to
worry about the different plotting APIs.

The separation between the data and the options system let's the user
get an initial impression of what their data looks like before
worrying about customizing it.  All the options are therefore easily discoverable
without continuously consulting some external
documentation.

This design also maps very well on the type of workflows that are
common in science, constantly switching between phases of exploration
and periods of writing up. Plots can be created without any effort,
customized through an interactive and iterative process and the final
set of plotting options can then be distilled into a small and
self-contained set of options, which are distinct from the actual data
that is being displayed.

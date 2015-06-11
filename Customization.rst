In this section we show how HoloViews achieves a total separation of
concerns, keeping the composable datastructures we have introduced
completely separate from customization options and the plotting
code. This is much like the separation of content and presentation in
markup languages such as HTML and CSS.

With minimal a single, automatically managed integer attribute , we
can make the datastructures behave as if they were rich, stateful and
customizable objects. We will show how this separation is useful and
extensible so that the user can quickly and easily customize almost
every aspect of their plot. For instance, it is easy to change the
fontsize of text, change the subfigure label format, change the output
format (e.g switch from PNG to SVG) and even alter the plotting
backend without changing anything about the object that is being
rendered.

.. figure:: display_system.pdf
   :scale: 25%
   :align: center
   :figclass: w

   Diagram of the HoloViews display and customization system,
   highlighting the complete separation between the actual displayed
   content, the customization options and the plotting and rendering
   system. :label:`schematic`

The connection between the data structure and the rendered
representation is made according to the object type, the
aforementioned id integer and optionally specified group and label
strings. The declarative data structures define what will be plotted,
specifying the arrangements of the plots, e.g. grids, layouts and
overlays, which can then be customized via the options system to tweak
aesthetic details such as tick marks, colors and normalization
options. Finally, the plotting and rendering process occurs
automatically in the background so that the user never needs to worry
about it.

The default display options are held on a global tree structure
similar in structure to the composite trees described in the previous
section where the nodes now hold custom display options in the form of
arbitrary collections of keywords. In fact, these option trees also
use labels and groups the same way as composite trees except they
additionally support type-specific customization. For instance, you
may specify a colormap options on the ``Image`` node of the tree that
will then be applied to all Images. If this chosen colormap is not
always suitable, you can ensure that all ``Image`` elements belonging
to a group (e.g ``group='Fractal'``) make use of a different colormap
by overriding it on the ``Image.Fractal`` node of the tree.

This global default tree is held on the ``Store`` object which can
also hold display settings per object instance via the integer id
attribute. This provides a highly flexible styling system, allowing
the user to specify display options that apply to all objects of a
particular type or only specific subsets of them. For instance, it is
easy to select a particular colormap that only applies to a specific
object.

A major benefit of separating data and customization options in this
way is that all the options can be gathered in one place. There's no
longer any need to dig deep into the documentation of a particular
plotting package for a particular option as all the options are easily
accessible via a tab-completable IPython magic and are documented via
the ``help`` function. This ease of discovery once again enables a
workflow where the visualization details of a plot can be easily and
quickly iteratively refined after they have determined that some data
is of interest.

It also means that options are easily extendable, new options may be
added at any time and will immediately become available for
tab-completion. In fact, the plotting code for each Element and
container type may be switched out completely and the options system
will automatically reflect the changes in the available customization
options. This let's the user work with a variety of plotting backends
at the same time without even having to worry about the different
plotting APIs.

Figure :ref:`schematic` provides an overall summary of how the
different components interact. The user defines the actual content of
their visualization separately from the display options and the
datastructures described in the previous section are always the first
thing the user interacts with. Once the object is created, the
rendering system looks up the appropriate plot type for the object in
a global registry, which then processes the object in order to display
it with the applicable display options. Once the plotting backend has
generated the plot instance it is converted to an appropriate format
for embedding into HTML for displayed in the notebook. 

At no point does the user have to worry about the intermediate
rendering step. We can see this directly if we look at the example in
Figure :ref:`schematic`, which is a customized version of Figure
:ref:`layout`. Using the ``%%opts`` magic we have specified various
display attributes about the plot including aspects, linewidths, the
``cmap`` and the ``sublabel_format``. By printing the string
representation of the content and the options separately we can see
immediately how there are two distinct object and also how they
correspond, with each entry in the ``OptionsTree`` matching an
applicable object type. Finally, in the output section of Figure
:ref:`schematic` we can see how these options have resulted in the
desired output. The datastructure will be nearly identical to the one
generated in Figure :ref:`layout` except for a modified ``id`` value.

This design also maps very well on the type of workflows that are
common in science, constantly switching between phases of exploration
and periods of writing up. Plots can be created without any effort,
the data that is worth keeping can then be customized through an
interactive and iterative process and the final set of plotting
options can then be expressed as a single, separate datastructure from
the actual displayed data.

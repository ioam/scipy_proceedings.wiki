In this section we show how HoloViews achieves a total separation of
concerns, keeping the composable datastructures we have introduced
completely separate from customization options. Using a single integer
id attribute, along with optional group and label strings, we can make
simple wrappers around the raw data appear as rich, stateful and
customizable objects. In the process we will discover how useful and
extensible this level of separation is, allowing the user to quickly
and easily customize almost aspect of their plots, switch out plotting
backend and render to different formats without changing anything
about the actual data wrapper.

.. figure:: display_system.pdf
   :scale: 80%
   :align: center
   :figclass: w

As stated above the actual link between the data structure and the
rendered representation consists of a single integer id and optionally
the assigned group and label specification. Starting with the simplest
example of plotting a single Curve Element we will provide a step by
step breakdown of how the different components of the system interact:

1. When defining any HoloViews data structure an optional group and
   label may be assigned, which may be used to apply specific options
   to any object that shares those attributes. In our example this is
   a simple **Curve** object with group **X** and label **Y**.

2. Options may be defined on the Store.options, a tree like structure
   allowing customization of options by type, group and label. Each
   object may also be customized individually by automatically
   assigning it an integer id.

3. When executing a notebook cell containing a HoloViews object a
   display hook captures the object, looks up the appropriate plotting
   class and renderer in the ``Store.registry``.

4. The registered plot renderer is given the Curve Element that is to
   be plotted, which will then instantiate the plotting class with the
   appropriate **plot options**.

5. The instantiated plotting class can then execute the appropriate
   plotting function (in this case simply ``plt.plot``) and supply it
   with the defined **style options**. Additionally the plotting code
   may internally look up any other option groups that have been
   defined, e.g. normalization options.

6. Finally the renderer will render the plotting output, in this case
   a matplotlib figure object, to the selected figure or animation
   format, which is then wrapped in HTML and returned to the notebook
   for inline display.

This system has several major benefits over the regular plotting
workflow. The primary benefit is of course that the user does not have
to worry about calling any plotting code themselves. Secondly all the
possible customization options are available in one place and may be
customized for particular objects. Finally, each of these steps is
completely extensible, the user may override the mapping between
HoloViews objects and their plotting and rendering classes, add new
options or even new option groups.

One major benefit of having all the customization options available in
one place is the ease of discovery and interactivity this brings with
it. If the default plotting options are not satisfactory to the user
they can customize the plots iteratively by exploring the plot and
style options through a comprehensive help system and tab-completable
interface with immediate feedback, instead of digging through endless
documentation. This customizability also extends to the selection of
the rendering backend allowing the user to quickly switch between png,
svg, pdf, interactive d3, interactive widgets and various video
formats.

This design also maps very well on the type of workflows that are
common in science, constantly switching between phases of exploration
and periods of writing up. Plots can be created without any effort,
customized through an interactive and iterative process and the final
set of plotting options can then be distilled into a small and
self-contained set of options, which are distinct from the actual data
that is being displayed.

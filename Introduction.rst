
..
      * jb: First introduce from general idea of science, talking about exploration building up to a deliverable.

      * Ever since the first LISP REPL (read-eval-print-loop) in the 1960s the value of immediate, interactive feedback has been understood. In the decades since, there has been a general tendency for programming languages to support *more* dynamic (i.e runtime) features. Python is one such example of a dynamic, modern language that is very readable and is growing in popularity among researchers. Python also has an live interpreter that offers the standard features of a REPL.

      * Researchers in prefer interactivity over the edit-compile-run cycle when exploring their data. By nature, research involves exploring hypotheses and different ideas not all of which will work or be worth keeping. Rapid interactivity and feedback allows researchers to quickly explore ideas by trying out different approaches, keeping the ones that work and discarding the ones that don't.

      * REPLs have downside too: capturing a history of interactive commands has typically been very fragile and error-prone and often needs lots of post-editing, causing problems for reproducibility. In addition, REPLs have typically been text-based making them easy to work with simple literals (short strings, integers, floats) but nothing more complicated.

      * Together with IPython Notebook, HoloViews extends the idea of interactive exploration in a REPL to the common data-structures used to do research and publish papers. The notebook format improves the idea of a REPL by making it easy to build a sequence of commands while also supporting rich-display not traditionally supported by REPLs. Until now, complex visualizations have not integrated well with the REPL mode of exploration.

      * In addition to making regular research work more productive and more succinct, HoloViews adopts a declarative style whenever possible and separates concerns: data and semantic information is never mixed with options relating to the display of data. By being far more expressive and concise than traditional approaches, HoloViews makes it far easier to build truly reproducible scientific documents in IPython Notebook.


..


.. class:: abstract

   ..
      OLD ABSTRACT (full)

      Scientific visualization typically requires large amounts of custom
      coding that obscures the underlying principles of the work and makes
      it more difficult to reproduce the results.  Here we describe how the
      new HoloViews Python package, combined with the IPython Notebook,
      provides a rich interface for flexible and nearly code-free
      visualization of your results while storing a full record of the
      process for later reproduction.

      Visualization is one of the most serious bottlenecks in science and
      engineering research.  Highly specialized plotting code often
      outweighs the code implementing the underlying agorithms and data
      structures.  Over time, this inflexible, non-reusable visualization
      code accumulates, making it much more difficult to try new analyses
      and to document the procedure by which results have been turned
      into publication figures.  The result is that very few research
      projects are currently reproducible, even under a very loose
      definition of the term.

      The new HoloViews Python package is designed to make reproducible
      research happen almost as a byproduct of having a much more
      efficient workflow, with flexible visualization of your data at
      every stage of a project from initial exploration to final
      publication.  HoloViews provides a set of general-purpose data
      structures that allow you to pair your data with a small but
      crucial amount of metadata that indicates roughly how you want to
      view it the data (e.g. as images, 3D surfaces, curves, etc.).  It
      also provides powerful containers that allow you to organize this
      data for analysis, embedding it whatever multidimensional
      continuous or discrete space best characterizes it.  For each of
      these data structures, there is corresponding (but completely
      separate) highly customizable visualization code that provides
      publication-quality plotting of the data, in any combination
      (alone, sampled, sliced, concatenated as subfigures in a
      complicated final figure, animated over time, etc.).  You can then
      easily and interactively explore your data, letting it display
      itself without providing further instructions except when you wish
      to change plotting options.

      Combined with the optional IPython Notebook interface, HoloViews
      lets you do nearly code-free exploration, analysis, and
      visualization of your data and results, which leads directly to an
      exportable recipe for reproducible research.  Try it!

   Scientific visualization typically requires large amounts of custom
   coding that obscures the underlying principles of the work and
   makes it more difficult to reproduce the results.  Here we describe
   how the new HoloViews Python package, combined with the IPython
   Notebook, provides a rich, interactive interface for flexible and
   nearly code-free visualization of your results while storing a full
   record of the process for later reproduction.

   HoloViews provides a set of general-purpose data structures
   designed for interactive use that allows you to pair your data with
   a small but crucial amount of semantic metadata that also provide
   hints as to how you want to represent it visually. Together with a
   system that completely separates presentation concerns, complex
   visualizations can be built interactively in a declarative fashion.

   It also provides powerful containers that allow you to organize
   this data for analysis, embedding it whatever multidimensional
   continuous or discrete space best characterizes it. The resulting
   workflow allows nearly code-free exploration, analysis, and
   visualization of your data and results, which leads directly to an
   exportable recipe for reproducible research.


.. class:: keywords

   reproducible, interactive, visualization, notebook

Introduction
------------

The process of scientific investigation is both varied and
continuously evolving. Regardless of the domain, research involves
stretches of uncertain exploration punctuated by periods where crucial
findings are distilled and disseminated. On the one hand, there is the
exploratory phase, characterized by an ongoing research log whereas
the latter stage is typically signified by the final, peer-reviewed
publication.

Although the core principles of the research process are unchanging,
the work of the investigator has been revolutionised by the modern
computer. It is now common to interact with vast data sets, rapidly
exploring different visualisations and analyses. Although the power of
rapid prototyping is often invaluable during the exploration phase,
the pace with which ideas may be trialled makes reproducibility more
difficult as crucial steps may be lost along the way.

As a result, there is a natural tension between the interactive mode
of exploration where unproductive ideas are often tested and discarded
and the need to preserve important findings in a reproducible manner
for publication. In this paper, we present an approach which increases
the level of interactivity and ability to rapidly prototype ideas
while simultaneously increasing reproducibility.

..
   As data sets grow and rapid, live, interactive exploration becomes
   increasingly commonplace, the issue of making results reproducible by
   others continues to grow. 

The interactive interpreter
~~~~~~~~~~~~~~~~~~~~~~~~~~~

To understand this approach, we need to briefly consider the history
of how we interact with computational data. The idea of an interactive
programming session originates with the earliest LISP interpreters in
the 1960s. Since then, high-level programming languages have only
become even more dynamic in nature. In recent years, the Python
language has been adopted by researchers due to its concise, readable
syntax. Python is well suited to dynamic interaction and offers an
interactive, textual interpreter.

A typical interpreter such as the Python prompt is a text-only
environment where commands are entered by the user then immediately
parsed, executed and returned back to the user using a suitable
representation.  This approach offers immediate feedback and works
well for data that is naturally expressed in a concise textual
form. Unfortunately, this approach begins to fail when the data cannot
be usefully visualised as text. In such instances, a plotting package
together with a rich graphical display would be used to present the
results outside the environment of the interpreter.

..
   Citation for Mathematica?

This disjointed approach is a reflection of history; the text-only
environments, where interactive interpreters were first employed,
appeared long before any rich graphical interfaces and GUI
environments. To this day, text-only interpreters are standard due to
the relative simplicity of working with text. Other approaches, such
as the Mathematica Notebook overcome some of the limitations of a
text-only format but have remained constrained by limited
interoperability and a lack of standardised open formats.


.. figure:: introductory_layout_example.png
   :scale: 25%
   :align: center
   :figclass: w

   Example of a composite HoloViews datastructure and its display
   representation taken from an IPython Notebook session. The array
   ``data`` is a 400x400 numpy array corresponding to a rendering of
   part of the Mandelbrot Set. **A.** The ``Raster`` element display
   the ``data`` overlaid by with a horizontal line corresponding to
   the ``HLine`` element via the ``*`` operator. The histogram shown
   is a ``Histogram`` element, displaying the distribution of values
   in the array. **B.** A ``Curve`` element showing the values across
   the middle of the ``Raster`` image as indicated by the blue
   horizontal line. The curve is concatenated to the ``Overlay`` in
   **A** via the ``+`` operation. :label:`layout`



Fixing the disconnect between data and representation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

While text-based interpreters have failed to overcome the inherent
limitations of working with rich data, the web browser has emerged as
a ubiquitous, means of interactively working with rich media
documents. In addition to being universally available, web browsers
have the benefit of being supported by open standards that remain
supported almost indefinitely. Although early versions of the HTML
standard only supported passive page viewing, the widespread adoption
of HTML5 (and websockets) has made it possible for anyone to engage
with complex, dynamic documents in a bi-directional, interactive
manner.

..
   (mention websockets?)


The emergence of the web browser as a platform has been exploited by
the Python community and the scientific community at large with the
development of tools such as the IPython Notebook [1]_ and SAGE
MathCloud [2]_. These projects, offer interactive computation sessions
in a notebook format instead of a traditional text prompt. Although
similar to the traditional text-only interpreters, these notebooks
allow embedded graphics or other media (such as video) while
maintaining a permanent record of useful commands in a rich document
that supports interleaved code and exposition.

Despite the greatly improved capabilities of these tools for
computational interaction, the spirit of the interactive interpreter
has not been restored: there is an ongoing disconnect between data and
its representation. This artificial distinction is a lingering
consequence of a text-only world and has resulted in a strict split
between how we conceptualise 'simple' and 'complex' data. This split
can be easily identified by the import of an external plotting package
(such as matplotlib [3]) in order to generate a more useful
representation of the data.

Here we introduce HoloViews, a library of simple classes designed to
re-establish the link between data with its representation. Although
HoloViews is not a plotting package, it is designed to offer a useful
datastructures with rich, customizable visual representations in the
IPython Notebook environment. The result is research that is more
interactive, more concise, more declarative and more reproducible. An
example that we will be discussed shortly is presented in Figure
:ref:`layout` which builds a complex visualization as a self-contained
example in a single line of code.


..
   Emphasise the importance of reproducibility more? I had this:

   Although this has increased the speed of exploration, this has come
   at the cost of reproducibility, a cornerstone of the scientific
   method. In some fields, the lack of reproducibility is a major
   problem, making it clear that there is still much scope for
   improving the ways in which we use computers to do research.


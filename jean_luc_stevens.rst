:author: Jean-Luc R. Stevens
:email: jlstevens@ed.ac.uk
:institution: Institute for Adaptive and Neural Computation, University of Edinburgh

:author: Philipp Rudiger
:email: p.rudiger@ed.ac.uk
:institution: Institute for Adaptive and Neural Computation, University of Edinburgh

:author: James A. Bednar
:email: jbednar@inf.ed.ac.uk
:institution: Institute for Adaptive and Neural Computation, University of Edinburgh



..
   Provisional title


--------------------------------------------------
Effective and reproducible research with HoloViews
--------------------------------------------------

..
   GENERAL NOTES
   =============

   * The importance of coupling your representation with data.

   * Some of [my earlier thoughts on this](https://github.com/ioam/ioam.github.com/wiki/HoloViews:-Philosophy)

   * You are (almost) always looking at an impoverished (lossy) representation, even for something as simple as floats.

   * The heart of a REPL/interpreter is immediate feedback where representations of processed data are automatically presented to the user. 

   * The classic workflow is typically based on one chain involving 'the data' (raw data -> analysis) with lossy branches that result in lossy visualization output. HoloViews *always* keeps data in every visualization.

   * Data is given meaning and value by virtue of the visualizations it generates (e.g figures in a paper).

   * Should have an analysis of why reproducibility tends to fail:

     + Traditionally a massive overhead.
     + Often considered after the work is done.
     + Reproducibility is not seen as useful in regular work.

   * Without holoviews, you would need to separate concerns data processing/visualization concerns *completely*. E.g any function use to generate visualization would not be allowed to modify the data at all (never any side-effects on the input).

   * Figure objects (e.g matplotlib) are impoverished and not seen as a substitute for the raw data. Not so in HoloViews.

   * Part of the reason in the traditional disconnect between data/representation is the difference between data that is easily represented as text (ints, floats, short strings) and data that need graphical display (e.g to raster/SVG etc). The IPython Notebook display system removes this restriction.



.. include:: ./papers/jean-luc_stevens/Introduction.rst

.. include:: ./papers/jean-luc_stevens/Design_Principles.rst


Data Structures
---------------

In this section we discuss the data structures that hold the data and
the essential semantic content of interest. First we introduce the
Element primitives and then the basic ways they can be combined in
collection section. Finally we will discuss working with elements
embedded in high-dimensional spaces.

Elements
~~~~~~~~

.. include:: ./papers/jean-luc_stevens/Elements.rst


Collections
~~~~~~~~~~~

.. include:: ./papers/jean-luc_stevens/Collections.rst


Spaces
~~~~~~

.. include:: ./papers/jean-luc_stevens/Spaces.rst


Customizing the representation
------------------------------

.. include:: ./papers/jean-luc_stevens/Customization.rst


Discussion
----------

.. include:: ./papers/jean-luc_stevens/Discussion.rst


Reproducibility
~~~~~~~~~~~~~~~


.. include:: ./papers/jean-luc_stevens/References.rst

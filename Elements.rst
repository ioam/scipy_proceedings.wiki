
..
   Call these the Element primitives?

The atomic classes that wrap raw data are the ``Element``
primitives. These classes are named by the natural representation they
convey to the supplied data, ``Image``, ``Curve`` and ``Scatter``
being some simple examples. These elements are easily constructed as
they only require the raw data (such as a numpy array) to display.

In Figure :ref:`layout`, we have some examples of the Element
primitives. On the left, in subfigure **A**, we see the ``Raster``
primitive containing a two-dimensional numpy array. This ``Raster``
was simply declared as ``Raster(data)`` and the corresponding,
automatically generated visual representation of this object shows
that the array is a part of the MandleBrot set. Our object merely
holds the supplied numpy array which may be easily accessed via the
``.data`` attribute. In part **B** of Figure :ref:`layout` we have an
example of a ``Curve`` containing a cross section of the
two-dimensional array.

..
   For instance, executing ``c=Curve(range(10))`` will build a simple
   ``Curve`` object and assigned it to the variable ``c``. If in the
   IPython notebook, we look at the value of the object ``c``, we will
   see that the object ``c`` has a rich representation given by a linear
   plot of our supplied *y*-values over the implicit *x*-axis.

Although the names of the ``Elements`` suggest that these objects are
about visualization, they are primarily concerned with content and not
display. The visually meaningful class names offer a convenient way to
intuitively understand the dimensionality of the data in terms of an
appropriate visual representation. For instance, in Figure
:ref:`layout` **A**, the name ``Raster`` conveys the notion that the
contained data is in the form of a two-dimensional numpy array.

The particular ``Raster`` shown in Figure :ref:`layout` **A** is
declared as simply as possible, allowing the two dimensions to default
to *x* along the x-axis and *y* along the y-axis. This is fine for
describing the visual space but if you wanted to make it clear that
the Mandelbrot is actually computed over the complex plane, you can
associate this semantic information with the array using the
declaration ``hv.Raster(data, kdims=['Re','Im'])``. Similarly, for the
cross-section, we could supply ``kdims=['Re']`` and
``vdims=['Intensity']`` to the ``Curve`` constructor.

Although our dimension labels are used to update the visual
representation by setting the axis labels appropriately, this
information is semantic content about the dimensionality of the
data. This information exists regardless of the exact visual
representation used: for instance, you can pass the curve with the
improved dimension labels directly to the constructor of the
``Scatter`` or ``Histogram`` element and the dimension labels will be
preserved. This type of operation merely changes the default
representation associated with the data and nothing else.

In our improved declarations of ``Raster`` and ``Curve``, we declare
two type of dimension: the key dimensions (``kdims``) and the value
dimensions (``vdims``). The key dimension correspond to the
independent dimension that you can index or slice the element by
whereas the value dimensions corresponds to dependent dimension. For
instance, you can slice the Mandelbrot element to get a new ``Raster``
element containing a portion of the original numpy array by applying
the slice ranges ``[100:200, 0:100]``. This slices the first key
dimension (the real 'Re' axis) from index 100 to 200 and the second
key dimension (the imaginary 'Im' axis) from index 0
to 100. Similarly, you apply the slice ``[100:200]`` to the
cross-section to get a new ``Curve`` containing the profile from index
100 to 200 along the real axis.

..
  Add something about providing an extensible library of Elements as
  primitives to compose complex plots.

To summarize, there are many available element classes as there are
many common visual representations for data. Within the set of all
elements, there are subsets forming equivalence classes according to
the allowed number of key and value dimensions. Within these groups,
you can easily cast your data between equivalent representations
provided that the number and type of dimensions remain unchanged. You
can then index and slice your elements along their respective key
dimensions to get new elements containing the appropriately sliced
data.

..
   From a Curve object, only conversion to Scatter works!!  Should be
   able to also do Histogram(curve) or Bars(curve) as the number of
   key/value dimensions match.

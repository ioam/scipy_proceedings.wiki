
..
   Call these the Element primitives?

The atomic classes that wrap raw data are the ``Element``
classes. These classes are named by the representation they associate
with the supplied data, ``Image``, ``Curve`` and ``Scatter`` being
some basic examples. These elements are easily constructed as they
only require some specification of the raw data (such as a numpy
array). For instance, executing ``c=Curve(range(10))`` will build a
simple ``Curve`` object and assigned it to the variable ``c``. If in
the IPython notebook, we look at the value of the object ``c``, we
will see that the object ``c`` has a rich representation given by a
linear plot of our supplied *y*-values over the implicit *x*-axis.

Although the names of these objects suggest that these objects are
concerned with the mechanics of visualization, this is not the
case. Instead, the class identity is merely a hint to the display
system of the presence of data of certain dimensionality. The elements
all hold the supplied data on the ``.data`` attribute and act as
simple wrappers that are aware of the data's dimensionality and
corresponding semantics. For instance, we can associate richer
semantic metadata to our input values with the declaration
``d=Curve(range(10), kdims=['weight'], vdims=['height'])``.


..
   Good place to put a figure here?

to be clear, this new object does not keep track of display attributes
(such as the color of the line shown) but it does keep track of the
semantics of the associated dimensionality, namely that the *x*-axis
spans a dimension called 'weight' while the *y*-axis spans a dimension
called 'height'. As we only keep track of semantic information, it is
trivial to switch to an alternative representation of the exact same
data, by casting our curve object ``d`` to a corresponding scatter
object by executing ``Scatter(d)``. The data is preserved through this
operation as is the information about the dimensionality, allowing the
scatter representation to retain the appropriate axis labels. This
operation has merely changed is the default representation for
displaying this specific data and nothing else.

In our declaration of ``Curve`` ``d``, we declare two type of
dimension: the key dimensions (``kdims``) and the value dimensions
(``vdims``). Here, the key dimension of ``'weight'`` correspond to the
independent dimension (*x*-axis) and the value dimension
(``'height'``) corresponds to the dependent dimension (*y-axis*). In
general, key dimensions are those you may use to index the data in the
value dimensions.

..
  Add something about providing an extensible library of Elements as
  primitives to compose complex plots.

To summarise, there are many available element primitives as there are
many common visual representations for data. Within the set of all
elements, there are subsets forming equivalence classes according to
the allowed number of key and value dimensions. Within these groups,
you can easily cast your data between equivalent representations so
long as the number and type of dimensions remain unchanged. This is
made possible because elements themselves are not concerned with the
details of display attributes even though they act as objects whose
display can be easily customised. We return to this point later.

..
   From a Curve object, only conversion to Scatter works!!  Should be
   able to also do Histogram(curve) or Bars(curve) as the number of
   key/value dimensions match.

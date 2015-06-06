
..
      * jb: First introduce from general idea of science, talking about exploration building up to a deliverable.

      * Ever since the first LISP REPL (read-eval-print-loop) in the 1960s the value of immediate, interactive feedback has been understood. In the decades since, there has been a general tendency for programming languages to support *more* dynamic (i.e runtime) features. Python is one such example of a dynamic, modern language that is very readable and is growing in popularity among researchers. Python also has an live interpreter that offers the standard features of a REPL.

      * Researchers in prefer interactivity over the edit-compile-run cycle when exploring their data. By nature, research involves exploring hypotheses and different ideas not all of which will work or be worth keeping. Rapid interactivity and feedback allows researchers to quickly explore ideas by trying out different approaches, keeping the ones that work and discarding the ones that don't.

      * REPLs have downside too: capturing a history of interactive commands has typically been very fragile and error-prone and often needs lots of post-editing, causing problems for reproducibility. In addition, REPLs have typically been text-based making them easy to work with simple literals (short strings, integers, floats) but nothing more complicated.

      * Together with IPython Notebook, HoloViews extends the idea of interactive exploration in a REPL to the common data-structures used to do research and publish papers. The notebook format improves the idea of a REPL by making it easy to build a sequence of commands while also supporting rich-display not traditionally supported by REPLs. Until now, complex visualizations have not integrated well with the REPL mode of exploration.

      * In addition to making regular research work more productive and more succinct, HoloViews adopts a declarative style whenever possible and separates concerns: data and semantic information is never mixed with options relating to the display of data. By being far more expressive and concise than traditional approaches, HoloViews makes it far easier to build truly reproducible scientific documents in IPython Notebook.


..


.. class:: abstract

   This is the abstract.

.. class:: keywords

   reproducible, interactive, visualization, notebook

Introduction
------------

The process of scientific investigation is both varied and
continuously evolving. Regardless of the domain, research involves
stretches of uncertain exploration punctuated by periods where the
crucial findings are distilled and disseminated. On one hand, there is
the exploratory phase, symbolised by the research journal whereas the
latter stage is typically signified by a completed, peer-reviewed
publication.

Although the core principles of the research process remain constant,
the work of the investigator has been revolutionised by the modern
computer. It is now common to interact with vast data sets, rapidly
exploring different visualisations and analyses. Although the power of
rapid prototyping is often invaluable during the exploration phase,
the pace with which ideas may be tested has often come at the cost of
achieving reproducibility as crucial steps may be accidentally lost
along the way.

As a result, there is a natural tension between the interactive mode
of exploration where it is desirable to test many different ideas
before discarding them and the opposing desire to preserve key
findings for posterity in a reproducible manner. In this paper, we
present an approach which increases the level of interactivity and
ability to rapidly prototype ideas while *also* increasing
reproducibility.

..
   As data sets grow and rapid, live, interactive exploration becomes
   increasingly commonplace, the issue of making results reproducible by
   others continues to grow. 

The interactive interpreter
~~~~~~~~~~~~~~~~~~~~~~~~~~~

To understand this approach, we need to briefly consider the history
of how we interact with computational data. The idea of an interactive
programming session originates with the earliest LISP interpreters in
the 1960s. Since then, programming languages have only become even
more dynamic and interactive in nature. In recent years, the Python
programming language has been adopted by researchers due to its
concise, readable syntax. Python is highly dynamic and also features
an interactive, textual interpreter.

A typical interpreter such as the standard Python prompt is a
text-only environment where commands are entered by the user and then
transparently parsed, executed and the output is represented back to
the user, offering immediate feedback. This works well for data that
can be easily worked in textual form but suffers when the data cannot
be usefully visualised as text. In such instances, a plotting package
and a rich graphical display would then be used to present the results
outside the environment of the interpreter.

This disjointed approach is a reflection of history; the text-only
environments where interactive interpreters were first used long
preceded rich graphical interfaces and GUI environments. To this day,
text-only interpreters are standard due to the relative simplicity of
working with text whereas richer environments (such as the IPython Qt
console) have generally failed to gain traction.


The disconnect between data and its representation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..
   (mention websockets?)

As text-based interpreters failed to properly support workflow with
data that could not be usefully represented as text, the web browser
emerged as a ubiquitous and standardized means of interactively
working with rich media documents. Although early versions of the HTML
standard only supported passive viewing of pages, the introduction of
HTML5 has made it common to engage in bi-directional interaction with
complex, dynamic documents.

The emergence of the web browser as a platform has been exploited by
the scientific community with the development of tools such as the
IPython Notebook [1] and SAGE MathCloud [2] which are both available
to the Python community. These projects, offer interactive computation
sessions in a notebook format instead of a traditional text
prompt. Although similar to the traditional text-only interpreters,
these notebooks allow embedding of graphics and other media while
keeping a permanent record of useful commands in a rich interactive
document mixing code and exposition.

Despite the vastly improved capabilities of these new tools for
offering a rich computational environment, the spirit of the
interactive interpreter has not been restored: there is an ongoing
disconnect between data and its representation. This artificial
distinction is a lingering consequence of a text-only world and has
resulted in a stark strict split between how we conceptualise 'simple'
and 'complex' data types. This split can be clearly identified by the
import of a plotting package such as matplotlib.

Here we introduce HoloViews, a library of simple classes designed to
reunite the broken link between data with its representation. Although
HoloViews is not a plotting package, it offers visual representations
of your data within the IPython Notebook environment. The result is
research that is more interactive, more concise, more declarative and
more reproducible.



..
   Emphasise the importance of reproducibility more? I had this:

   Although this has increased the speed of exploration, this has come
   at the cost of reproducibility, a cornerstone of the scientific
   method. In some fields, the lack of reproducibility is a major
   problem, making it clear that there is still much scope for
   improving the ways in which we use computers to do research.


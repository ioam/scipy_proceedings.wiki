
..
      * jb: First introduce from general idea of science, talking about exploration building up to a deliverable.

      * Ever since the first LISP REPL (read-eval-print-loop) in the 1960s the value of immediate, interactive feedback has been understood. In the decades since, there has been a general tendency for programming languages to support *more* dynamic (i.e runtime) features. Python is one such example of a dynamic, modern language that is very readable and is growing in popularity among researchers. Python also has an live interpreter that offers the standard features of a REPL.

      * Researchers in prefer interactivity over the edit-compile-run cycle when exploring their data. By nature, research involves exploring hypotheses and different ideas not all of which will work or be worth keeping. Rapid interactivity and feedback allows researchers to quickly explore ideas by trying out different approaches, keeping the ones that work and discarding the ones that don't.

      * REPLs have downside too: capturing a history of interactive commands has typically been very fragile and error-prone and often needs lots of post-editing, causing problems for reproducibility. In addition, REPLs have typically been text-based making them easy to work with simple literals (short strings, integers, floats) but nothing more complicated.

      * Together with IPython Notebook, HoloViews extends the idea of interactive exploration in a REPL to the common data-structures used to do research and publish papers. The notebook format improves the idea of a REPL by making it easy to build a sequence of commands while also supporting rich-display not traditionally supported by REPLs. Until now, complex visualizations have not integrated well with the REPL mode of exploration.

      * In addition to making regular research work more productive and more succinct, HoloViews adopts a declarative style whenever possible and separates concerns: data and semantic information is never mixed with options relating to the display of data. By being far more expressive and concise than traditional approaches, HoloViews makes it far easier to build truly reproducible scientific documents in IPython Notebook.


..


.. class:: abstract

   The process of scientific investigation is both varied and
   continuously evolving. Regardless of the domain, research involves
   stretches of uncertain exploration punctuated by the distillation
   of crucial findings and the dissemination of results. The
   initial exploration phase is traditionally symbolised by the
   notebook or research journal whereas the latter is the final
   deliverable in the form of a peer-reviewed publication.

   Although the principles of research are unchanged, the work of the
   investigator has been revolutionised by the modern computer. It is
   now possible to interact with vast data sets, rapidly exploring
   different visualisations and analyses.

   Although this has increased the speed of exploration, this has come
   at the cost of reproducibility, a cornerstone of the scientific
   method. In some fields, the lack of reproducibility is a major
   problem, making it clear that there is still scope for improving in
   how we use computers for research.

   In this paper we show how ...


.. class:: keywords

   reproducible, interactive, visualization, notebook


Introduction
------------

This is the intro

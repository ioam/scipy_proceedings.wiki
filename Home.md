
Here is the workflow that I've configured for myself (one that
combines the wiki with the ability use emacs and build a PDF which is
useful e.g to check the number of pages):

1. Pull repo and switch to the 2015 branch.

2. Clone this wiki in the ``papers/jean-luc_stevens`` folder:

  ``
  git clone https://github.com/ioam/scipy_proceedings.wiki.git
  ``

3. Make a symbolic link ``jean_luc_stevens.rst`` from the
scipy_proceedings.wiki in ``papers/jean-luc_stevens``.

4. Run this at the top-level of the scipy_proceeding repository
(assuming you folllowed the official instructions and satisfied all
the dependencies):

  ``
  ./make_paper.sh papers/jean-luc_stevens/
  ``

5. View the output in the ``scipy_proceedings/output`` directory.



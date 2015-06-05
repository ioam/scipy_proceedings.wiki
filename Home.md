
Here is the workflow that I've configured for myself (one that
combines the wiki with the ability use emacs and build a PDF which is
useful e.g to check the number of pages):

1. Pull the main repo and switch to the 2015 branch.

2. Clone this wiki in the ``papers/jean-luc_stevens`` folder:

  ``
  git clone https://github.com/ioam/scipy_proceedings.wiki.git
  ``

3. Make a symbolic link ``jean_luc_stevens.rest`` from the
scipy_proceedings.wiki to ``papers/jean-luc_stevens/jean_luc_stevens.rst``.

4. Edit the file ``jean_luc_stevens.rest`` in emacs and work as a
normal git repository (fetching more often in case someone else
working on the wiki!)

5. Run this at the top-level of the scipy_proceeding repository
(assuming you folllowed the official instructions and satisfied all
the dependencies):

  ``
  ./make_paper.sh papers/jean-luc_stevens/
  ``

6. View the output in the ``scipy_proceedings/output`` directory.


**NOTE:** This approach should work with other files, not just
  ``jean_luc_stevens.rest``. We don't want to all making edits at once
  so I suggest we break it down into the agree sections and point the
  symbolic link to whatever bit we are working on!
.. index:: single: VS Code
.. index:: single: language server
.. index:: pair: HED; validation
.. index:: pair: HED; autocomplete
.. index:: single: semantic search

HED VS Code extension
=====================

**HED Annotation Tools** is a VS Code extension for writing HED annotations.
It checks the HED in your BIDS sidecars and event files as you type,
and helps you find the right tag.

* **Catch mistakes as you type**: invalid tags are underlined, with the reason and a fix
* **Find the right tag**: type a tag or a plain word (``home``) and pick from the suggestions (``Building``)
* **Fix with one click**: replace an unknown word with the tag HED suggests
* **Read about any tag**: hover to see its description and where it sits in HED
* **Jump to definitions**: from ``Def/Name`` to its ``Definition/Name``

Get started in three steps
--------------------------

1. :doc:`Install <installation>` **HED Annotation Tools** in VS Code.
2. Open the folder of a BIDS dataset.
3. Open an events sidecar (``*_events.json``) and start typing in a ``HED`` value.

The :doc:`quickstart` walks through it with an example.
The source is at `hed-standard/hed-lsp <https://github.com/hed-standard/hed-lsp>`_.

.. toctree::
   :maxdepth: 1
   :caption: Documentation:

   Installation <installation>
   Quickstart <quickstart>
   Using the extension <user_guide>
   Choosing an engine <engines_and_semantic_search>
   Troubleshooting and FAQ <troubleshooting>
   Command line and HTTP engine <tools>
   Developer documentation <https://github.com/hed-standard/hed-lsp/tree/main/docs>

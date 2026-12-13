HED resources
===========================


.. sidebar:: **Links**
   
   * `HED homepage <https://www.hedtags.org/>`_ 

   * `HED schema browser <https://www.hedtags.org/hed-schema-browser>`_

   * `HED online tools <https://hedtools.org/hed/>`_

   * `HED browser tools <https://www.hedtags.org/hed-web>`_

   * `HED organization <https://github.com/hed-standard/>`_  

   * `HED specification <https://www.hedtags.org/hed-specification>`_ 

   * `HED task catalog <https://www.hedtags.org/hed-task>`_

What is HED?
************

**HED (Hierarchical Event Descriptors)** is a framework for describing experiment events using a standardized,
machine-readable vocabulary. HED annotations enable researchers to create **analysis-ready datasets** that are
easily searchable and shareable across studies.

HED is used across neuroimaging (EEG, MEG, fMRI), physiological (ECG, EMG, GSR), and behavioral experiments
to create permanent, human- and machine-readable records of what happened during data collection.

HED is integrated into data standards like `BIDS <https://bids.neuroimaging.io/>`_ 
(Brain Imaging Data Structure) and `NWB <https://www.nwb.org/>`_ (Neurodata Without Borders),
making it easy to share analysis-ready datasets.

Where to begin?
***************

**New to HED?** Start with the `Introduction to HED <./IntroductionToHed.html>`_ for core concepts (5 min read).

**Ready to get started?** Use the `How can you use HED? <./HowCanYouUseHed.html>`_ guide to find role-specific
workflows and detailed guidance for your use case (experimenters, annotators, analysts, developers, or schema builders).

**To understand HED annotations** read `Making HED meaningful <./HedAnnotationSemantics.html>`_ the essential 
guide to HED annotation strategy and meaning.

**Need tools?** Browse the `HED online tools <https://hedtools.org/hed/>`_ for installation-free validation, annotation, and analysis.
You can also explore the `Python HEDTools <https://www.hedtags.org/hed-python>`_, the `MATLAB HEDTools <https://www.hedtags.org/hed-matlab>`_, and the `JavaScript HEDTools <https://www.hedtags.org/hed-javascript>`_ for programmatic access on various platforms.


.. toctree::
   :maxdepth: 5
   :hidden:
   :caption: Overview:

   IntroductionToHed.md
   HowCanYouUseHed.md
   Making HED meaningful <./HedAnnotationSemantics.md>
   HedSchemas.md
   WhatsNew.md   


.. toctree::
   :maxdepth: 5
   :hidden:
   :caption: Tutorials and guides:

   BidsAnnotationQuickstart.md
   HedAnnotationQuickstart.md
   NWBAnnotationQuickstart.md
   HedValidationGuide.md
   HedSearchGuide.md
   HedSummaryGuide.md
   Design matrices <HedConditionsAndDesignMatrices>


.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: Tool documentation:

   HED online tools <hed-server/index>
   HED browser tools <www.hedtags.org/hed-web/index>
   Python HEDTools <hed-python/index>
   JavaScript HEDTools <hed-javascript/index>
   MATLAB HEDTools <hed-matlab/index>
   NWB HED extension <ndx-hed/index>
   HED schema development <hed-schemas/index>
   Table-remodeler <table-remodeler/index>
   HED MCP server <hed-mcp/index>
   HED visualization tools <hed-vis/index>
   CTagger <CTagger/index>
   HED VS Code extension <hed-lsp/index>


.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: Other resources:

   HED specification <hed-specification/index>
   HED task catalog <hed-task/index>
   DocumentationSummary.md
   UnderstandingHedVersions.md
   HedHistory.md
   HedGovernance.md


.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: Data resources:

   HED JSON tests <hed-tests/index>
   HedTestDatasets.md

Index
***********

:ref:`genindex`

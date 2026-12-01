.. include:: common.inc

Known Issues
============

This section of the documentation provides a list of currently known issues in the currently released files.

See also the `SkyWater PDK GitHub issue list <https://github.com/google/skywater-pdk/issues>`_ to see the latest reported issues.


.. include:: status.rst
    :start-after: current_status_text


Documentation
-------------

A number of sections in the documentation still contain pending TODO items from the initial open source release.

The current cell datasheets only include basic information about each cell.

PDK Contents Issues
-------------------

Tooling Compatibility
~~~~~~~~~~~~~~~~~~~~~

Cadence Virtuoso Support
************************

This open source release does not include all files required for optimal Cadence Virtuoso usage (historically tracked in `Issue #1 <https://github.com/google/skywater-pdk/issues/1>`_).

Missing files include:

* OpenAccess versions of the cells
* Cadence PCells, including

  - Parameterized primitives including FETs, Capacitors, Resistors, Inductors, etc
  - Seal Ring

* Cadence SKILL scripts that support Virtuoso functions such as netlisting

Proprietary versions of these files may be available from SkyWater directly under NDA.

Mentor Calibre Support
**********************

This open source release does not include all files required to perform design verification with Mentor Calibre (historically tracked in `Issue #2 <https://github.com/google/skywater-pdk/issues/2>`_).

This includes:

* Physical checking of design rules
* Logic vs schematic checks
* Latchup and soft design rules
* Fill structure generator

Proprietary versions of these files may be available from SkyWater directly under NDA.

Specific Libraries
------------------

:lib:`sky130_fd_pr_base`
~~~~~~~~~~~~~~~~~~~~~~~~

See `Cadence Virtuoso Support`_ section.

:lib:`sky130_fd_pr_rf`
~~~~~~~~~~~~~~~~~~~~~~

The :lib:`sky130_fd_pr_rf` library is provided for references purposes only, all new designs should be based on the :lib:`sky130_fd_pr_rf2` library.

See `Cadence Virtuoso Support`_ section.

:lib:`sky130_fd_pr_rf2`
~~~~~~~~~~~~~~~~~~~~~~~

See `Cadence Virtuoso Support`_ section.


:lib:`sky130_osu_sc` - SKY130 Oklahoma State University provided standard cell library
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SKY130 Oklahoma State University provided standard cells library is currently empty in this repository (only a placeholder is provided; historically tracked in `Issue #10 <https://github.com/google/skywater-pdk/issues/10>`_).

:lib:`sky130_fd_sp_flash` - SKY130 Flash Build Space
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The flash build space is currently empty in this repository (only a placeholder is provided; historically tracked in `Issue #4 <https://github.com/google/skywater-pdk/issues/4>`_).


:lib:`sky130_fd_sp_sram` - SKY130 SRAM Build Space
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SRAM build space is currently empty in this repository (only a placeholder is provided; historically tracked in `Issue #3 <https://github.com/google/skywater-pdk/issues/3>`_).

:lib:`sky130_fd_io` - SKY130 Foundry Provided IO Cells
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

See the ``libraries/sky130_fd_io`` submodule (historically tracked in `Issue #5 <https://github.com/google/skywater-pdk/issues/5>`_).

:lib:`sky130_ef_io` - SKY130 Efabless Provided IO Cells
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Efabless-provided IO cell library is not included directly in this repository (historically tracked in `Issue #9 <https://github.com/google/skywater-pdk/issues/9>`_).

Design Rule Checking
--------------------

Using Mentor Calibre
~~~~~~~~~~~~~~~~~~~~

See `Mentor Calibre Support`_ section.

Using Magic
~~~~~~~~~~~

Magic DRC rules for specialized exceptions in the :lib:`sky130_fd_sp_sram` SKY130 SRAM Build Space are not included in this repository.


Scripts and PDK Tooling
-----------------------

A number of generation scripts (for Liberty, SPICE, schematic images, and other derived files) were not fully integrated into this repository (historically tracked in the `issue list <https://github.com/google/skywater-pdk/issues?q=is%3Aopen+is%3Aissue+label%3Atype-todo+label%3Ascripts-python>`_).


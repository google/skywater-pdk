SkyWater SKY130 Open Source PDK
===============================

.. image:: https://img.shields.io/badge/License-Apache_2.0-blue.svg
   :alt: License - Apache 2.0
   :target: LICENSE

This repository contains the open source `Process Design Kit (PDK) <https://en.wikipedia.org/wiki/Process_design_kit>`_ documentation, design rules, and helper scripts for the **SkyWater Technology SKY130** 130nm process node. It was originally released in 2020 through a collaboration between Google and SkyWater Technology Foundry to enable open source integrated circuit design and manufacturing.

Current Status — Transitioning to CHIPS Alliance
================================================

This repository (along with its associated SKY130 library repositories) is in the process of being transferred to the Linux Foundation `CHIPS Alliance <https://www.chipsalliance.org/>`_.

Issues and pull requests are not being actively triaged while the transfer and PDK workgroup formation are underway. This repository is provided on an **"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND**, and neither Google nor SkyWater Technology provides official support for it.

Active Community Ecosystem
--------------------------

While governance transitions to CHIPS Alliance, users looking for actively maintained SKY130 installations, toolflow integrations, and updated documentation for open source EDA flows may want to explore community-maintained resources, including:

* FOSSi Foundation SKY130 repositories and installers: `fossi-foundation/skywater-pdk <https://github.com/fossi-foundation/skywater-pdk>`_, `open-pdks <https://github.com/fossi-foundation/open-pdks>`_, and `ciel <https://github.com/fossi-foundation/ciel>`_.
* Community-hosted Read the Docs build: `skywater-pdk.rtfd.io <https://skywater-pdk.rtfd.io>`_ *(currently built from the community-maintained fossi-foundation/skywater-pdk fork rather than this repository)*.

Organizations and contributors interested in helping steward open source PDKs are encouraged to connect with **CHIPS Alliance** at `chipsalliance.org <https://www.chipsalliance.org/>`_.

SKY130 Process Node
===================

SKY130 is a mature 180nm–130nm hybrid CMOS technology originally developed by Cypress Semiconductor and made available as a foundry offering by SkyWater Technology.

The SKY130 process node technology stack includes:

* Support for internal 1.8V with 5.0V I/Os (operable at 2.5V)
* 1 level of local interconnect
* 5 levels of metal
* Inductor capability
* High sheet-rho poly resistors
* Optional MiM capacitors
* SONOS shrunken cell
* Support for 10V regulated supply
* High-voltage extended-drain NMOS and PMOS devices

PDK Contents
============

This repository and its library submodules contain:

* Process design rules and documentation (``docs/``).
* Helper scripts and the ``skywater-pdk`` Python module (``scripts/``).
* Primitive cell libraries and models for analog design (in ``libraries/`` submodules).
* Multiple standard digital cell libraries and I/O libraries covering different density, speed, power, and voltage trade-offs (in ``libraries/`` submodules).

See `Known Issues <docs/known_issues.rst>`_ and `Versioning Information <docs/versioning.rst>`_ for details on library maturity and known gaps from the initial open source release.

Downloading Libraries and Regenerating Timing Files
---------------------------------------------------

The cell libraries themselves live in separate Git submodule repositories listed in ``.gitmodules``. To fetch the ``latest`` version of the library submodules and regenerate the Liberty timing files locally:

.. code:: bash

   # Expect a large download (~7GB).
   SUBMODULE_VERSION=latest make submodules -j3 || make submodules -j1

   # Regenerate Liberty timing files
   make timing

Contributing & Governance
=========================

Please see `CONTRIBUTING.md <CONTRIBUTING.md>`_, `CODE_OF_CONDUCT.md <CODE_OF_CONDUCT.md>`_, and `SECURITY.md <SECURITY.md>`_ for contribution guidelines, code of conduct, and security reporting policies under the CHIPS Alliance transition.

Commercial Foundry Inquiries
============================

For commercial manufacturing inquiries, NDA-protected process extensions, or foundry services related to SKY130, contact SkyWater Technology directly via `skywatertechnology.com/contact <https://www.skywatertechnology.com/contact/>`_.

License & Trademarks
====================

The SkyWater SKY130 Open Source PDK is released under the `Apache 2.0 license <LICENSE>`_.

The standard file copyright header is:

::

   Copyright 2020 SkyWater PDK Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.

Trademarks
----------

"SkyWater" and "SKY130" are trademarks of SkyWater Technology, Inc. All other company, product, and university names mentioned in this repository are trademarks or registered trademarks of their respective owners. As stated in Section 6 of the Apache License 2.0, this license does not grant permission to use the trade names, trademarks, service marks, or product names of any contributor or third party. This project is transitioning to governance under the Linux Foundation CHIPS Alliance and is not endorsed by or officially supported by SkyWater Technology or Google.

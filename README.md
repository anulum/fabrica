<!--
SPDX-License-Identifier: LicenseRef-FABRICA-Proprietary
Proprietary — not open source; no rights granted without a written licence
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
FABRICA — repository overview
-->

# FABRICA

FABRICA keeps the versioned parts of the ANULUM ecosystem under one control. It
is a product of the agentic coordination group, beside Synapse and RIGOR.

It is meant to hold:

- the complete hardware and software inventory, the topology and the locations;
- the warehouse stock, with an accounting connector so that company purchases
  enter the inventory;
- the distribution of anything versioned, kept compatible:
  - first, the ecosystem's common tooling, delivered into each group's own
    `<GROUP>-FOUNDATION-TOOLS` package;
  - later, firmware, bitstreams, model weights and configurations for machines,
    robots and devices.

Every group runs standalone. No group depends on FABRICA at run time: a group's
`FOUNDATION-TOOLS` package carries what FABRICA delivered, so an isolated group
still runs, and an outside party can adopt one group's whole package. FABRICA
should stay simple, useful and almost unnoticed in operation.

## Status

The repository has just been created. There is no code yet. The design is
agreed with the owner before anything is built.

## Licence

FABRICA is proprietary software of ANULUM Institute, not open source. Its
source is public for inspection; any other use needs a written licence from
the rights holder. See [`LICENSE`](LICENSE),
[`LICENSES/LicenseRef-FABRICA-Proprietary.txt`](LICENSES/LicenseRef-FABRICA-Proprietary.txt)
and [`NOTICE`](NOTICE). The works are reserved against text and data mining
and machine-learning use ([`NOTICE.md`](NOTICE.md)). Licences:
protoscience@anulum.li.

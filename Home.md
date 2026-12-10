# HERMES — Heritage Metadata Entry System

<p align="left">
  <img src="images/bcdh-logo.png" alt="Bonn Center for Digital Humanities (BCDH)" height="58" />
</p>

Welcome to the **HERMES** project wiki!

**HERMES** (*Heritage Metadata Entry System*) is a bilingual (**German / English**) desktop and web application developed at the **[Bonn Center for Digital Humanities (BCDH)](https://www.bcdh.uni-bonn.de/), University of Bonn**, funded by the **Deutsche Forschungsgemeinschaft (DFG, German Research Foundation)** within the **[NFDI4Objects](https://www.nfdi4objects.net/)** consortium (*National Research Data Infrastructure for the Material Remains of Human History*).

It enables museums, archaeologists, and 3D digitization teams to create, validate, link, and archive standards-compliant **CARARE 2.0.6** (CIDOC-CRM / Europeana 3D) metadata, **Digital Authenticity Profiles (DAP)**, **RFC 8493 Multi-Package BagIt (`.tar.gz`)** archival packages with non-destructive OBJ/PLY/GLB provenance pointers, scholarly **PDF reports**, and optional toggleable **Repository Plugins** (**Dataverse / BonnData / HeiDATA / DaRUS / GRO.data** and **Zenodo / Sandbox**).

---

## Architecture at a Glance

```mermaid
flowchart LR
  UI["Vue 3 + Tailwind v4 + DaisyUI v5"] --> Modules["4 CARARE Modules<br/>Collection · Heritage Asset · Digital Resource · Activity"]
  UI --> Rel["Step 5: Relations & Assignment UI<br/>Hierarchy · Master/Derivative · Activity"]
  UI --> Pools["Central Pools & Global Rights<br/>Persons · Orgs · Software · Equipment"]
  UI --> Vocab["Authority & Vocabulary APIs<br/>HECTOR · GND · ORCID · PeriodO · Pleiades · GeoNames · EPSG"]
  Modules --> Export["Export & Validation Engine"]
  Rel --> Export
  Export --> XML["CARARE 2.0.6 XML<br/>Combined & Split ZIP"]
  Export --> BagIt["RFC 8493 Multi-Package BagIt (.tar.gz)<br/>Rust SHA-256/512 + OBJ/PLY/GLB Provenance"]
  Export --> PDF["Scholarly PDF / Markdown Report"]
  Export --> Plugins["Optional Repository Plugins<br/>Dataverse/BonnData · Zenodo · Standalone"]
```

---

## Wiki Navigation

| Guide | What You Will Find |
| :--- | :--- |
| **[Getting Started](Getting-Started.md)** | Portable Windows `.exe` launch, dev installation, global header defaults, and the 6-step workflow |
| **[CARARE 2.0.6 Data Model](CARARE-Data-Model.md)** | The 4-pillar model, XSD conformance (`carare-v2.0.6.xsd`), mandatory fields, and bibliographic references |
| **[Relations & Hierarchy](Relations-and-Hierarchy.md)** | Step 5 Two-List Relations UI, object hierarchies, Master/Derivative links, per-model Activity assignment, and Auto-Match |
| **[3D Metadata & DAP](3D-Metadata-and-DAP.md)** | Photogrammetry/SfM, SLS, TLS, 3D Inspector, Web-GLB derivatives, IPTC AI transparency, and the 5-dimension DAP |
| **[Authority Files & Pools](Authority-Files-and-Pools.md)** | HECTOR SKOSMOS, GND, ORCID, PeriodO, Pleiades, GeoNames, EPSG, local pools, and JSON backup/restore |
| **[Exports & BonnData](Exports-and-BonnData.md)** | Live XML split-screen, combined/split CARARE XML, RFC 8493 Multi-Package BagIt (`.tar.gz`), PDF reports, Dataverse/BonnData & Zenodo plugins, and `hermes.config.json` |
| **[Building from Source](Building-from-Source.md)** | Step-by-step self-build guides for **Linux** (`.deb`/`.rpm`/`.AppImage`), **macOS** (`.app`/`.dmg`/Universal), **Windows** (`.exe`/`.msi`), and Web mode |
| **[Architecture & Developer Guide](Architecture-and-Developer-Guide.md)** | Codebase layout, Tauri 2 / Rust backend, testing with Vitest, XSD validation, and release builds |
| **[Changelog](Changelog.md)** | Consolidated release history from `v0.1.5` to `v1.38.0` |

---

## Current Release (`v1.38.0`)

- **Portable Windows binary:** `HERMES_Windows_Release_Package/HERMES_v1.38.0.exe`
- **Institutional drop-in config template:** `HERMES_Windows_Release_Package/hermes.config.example.json`
- **Built-in bilingual manual:** `public/manual.html` (also standalone at `HERMES_Windows_Release_Package/HERMES_Manual.html`)
- **Sample dataset:** `samples/giza_pyramid_carare_2.0.6.xml` (1 Collection, 10 Heritage Assets in a 4-level hierarchy, 20 Digital Resources, 1 Activity)
- **Target schema:** CARARE 2.0.6 (`http://www.carare.eu/carareSchema`)

---

## Funding & Institutional Support

Developed at the **[Bonn Center for Digital Humanities (BCDH)](https://www.bcdh.uni-bonn.de/)**, University of Bonn.
Funded by the **Deutsche Forschungsgemeinschaft (DFG, German Research Foundation)** as part of the **[NFDI4Objects](https://www.nfdi4objects.net/)** consortium (*National Research Data Infrastructure for the Material Remains of Human History*).

# Exports, RFC 8493 Multi-Package BagIt & Repository Plugins (Dataverse / BonnData & Zenodo)

HERMES strictly separates its **repository-agnostic core** (CARARE 2.0.6 XML, 5-dimension DAP, PDF reports, and local RFC 8493 Multi-Package BagIt `.tar.gz` archives) from **optional, toggleable Repository Plugins** for **Dataverse** (*BonnData, HeiDATA, DaRUS, GRO.data, Custom URL*) and **Zenodo** (*Production & Sandbox*).

---

## 1. Live XML Split-Screen Preview (`LiveXmlPreview.vue`)

- Toggleable side-by-side split-screen panel with resizable width (persisted in `hermes_xml_panel_width`).
- Automatically highlights the active entity currently being edited in Modules 1–4.
- Uses a debounced refresh (`600 ms`) that runs **only while the preview is open**, keeping typing fast even with 30–100+ records.

---

## 2. Export Formats

| Output | Description | Implementation |
| :--- | :--- | :--- |
| **Combined CARARE 2.0.6 XML** | Single `<carareWrap>` XML file containing Collection, all Heritage Assets, all Digital Resources, and all Activities (0 XSD errors) | `src/App.vue` (`buildXml`) |
| **Split Single-Record XML ZIP** | ZIP archive with one standalone `CARARE_<ID>.xml` file per record | `src/App.vue` (JSZip) |
| **RFC 8493 Multi-Package BagIt (`.tar.gz`)** | Self-contained multi-package BagIt archive: central Package `1 of N` (CARARE XML, README, `fetch.txt`, SHA-256 & SHA-512 manifests) + independent data Bags `2..N` with non-destructive OBJ/PLY/GLB provenance pointers & standalone offline mode | `src-tauri/src/bagit.rs`, `src/utils/bagitMultiPackage.js`, `src/components/BagItMultiPackageModal.vue` |
| **Lightweight BagIt (`.zip`)** | Legacy single-file metadata BagIt ZIP | `src/App.vue` + Rust `generate_bag_hashes` |
| **Scholarly PDF & Markdown Report** | Print-ready project report covering Collection, Heritage Assets, 3D Master & Derivatives, Activities, and full 5-dimension DAP | `src/utils/markdownReportGenerator.js` (jsPDF) |
| **Dataverse / BonnData Plugin** | Optional plugin (`Settings → APIs & Plugins`) for BonnData, HeiDATA, DaRUS, GRO.data, or Custom Dataverse URL: draft creation, multi-GB streaming upload, `≤ 18 GB` chunk splitting, MD5/File-DOI verification, `<hasPart>` CARARE sync, HTML `Description`, DFG `dfgfo2024` Subject Refinement, and Geospatial `CoordinateReferenceSystem` (`EPSG`) | `src/utils/bonndataExporter.js`, `src/utils/repositoryPlugins.js`, `src/components/BagItMultiPackageModal.vue`, `src/components/BonnDataExportModal.vue` |
| **Zenodo Plugin (InvenioRDM)** | Optional plugin for `zenodo.org` and `sandbox.zenodo.org`: draft deposition with pre-reserved DOI, HTML description, ORCID creators & `ProjectLeader`/`HostingInstitution` contributors, multi-GB Bucket streaming (`PUT`, up to 50 GB), MD5 verification, `fetch.txt` & `README.txt` | `src/utils/zenodoExporter.js`, `src-tauri/src/bagit.rs` (`upload_file_to_zenodo_stream`) |
| **JSON Templates (Single / Module / All)** | Export and import reusable field or record templates across team members (`hermes-templates-v1`) | `src/App.vue` + CRUD template modals |

---

## 3. RFC 8493 Multi-Package BagIt Architecture (`v1.38.0`)

Designed for long-term preservation independent of any single repository or digital signature infrastructure:

1. **Central Documentation Package (`1 of N`, e.g., `05_Documentation/CARARE_<Object>_BagIt.tar.gz`):**
   - `data/<date>_CARARE_<Object>_v1.xml` (XSD-validated CARARE 2.0.6 + 5-dimension DAP)
   - `data/README.txt`
   - `fetch.txt` (direct repository download URLs, byte sizes, and folder paths for Packages `2..N`)
   - `manifest-sha256.txt` & `manifest-sha512.txt` (covering XML, README, and every external `.tar.gz` archive)
   - `bag-info.txt` (`Bag-Group-Identifier`, `Object-Inventory-Number`, `Group-Member`, `Derived-From`, `Licence`, `Attribution`)
2. **Independent Data Packages (`2..N`, each `.tar.gz`):**
   - Each package is a valid standalone RFC 8493 BagIt archive with its own `manifest-sha256.txt`, `manifest-sha512.txt`, and `bag-info.txt`.
   - **Non-destructive traveling provenance:** While streaming into `.tar.gz`, HERMES injects object/dataset/derivation metadata directly into **OBJ** (`#` header comments + optional single-mesh `o` normalization), **GLB** (`asset.extras` preserving 4-byte alignment & binary chunk), and **PLY** (`comment` lines preserving binary payload) — source files on disk are never modified.
3. **Standalone Offline Mode (No Repository Required):**
   - When no repository plugin is enabled (the default), HERMES omits `fetch.txt` and embeds data packages `2..N` directly under `data/` inside Package `1 of N`.
4. **Automatic `≤ 18 GB` Splitting for Dataverse's 20 GB API Limit:**
   - Dataverse/BonnData enforces a 20 GB single-file API limit. HERMES detects oversized folders during scanning and offers 1-click splitting into `≤ 18 GB` RFC 8493 chunks placed in a dedicated subfolder (e.g. `03_Photogrammetry_Images/`), linking all verified part File-DOIs under a single CARARE `<digitalResource>` via repeatable `<hasPart>` elements.

---

## 4. Modular Repository Plugins & Institutional `hermes.config.json`

All repository integrations are **disabled by default** so external users see a clean, repository-agnostic HERMES workspace:

- **Interactive Toggle:** Open **Settings → APIs & Plugins (`🔑`)** to enable/disable **Dataverse / BonnData** (select `BonnData`, `HeiDATA`, `DaRUS`, `GRO.data`, or `Custom URL`) and/or **Zenodo** (`zenodo.org` or `sandbox.zenodo.org`).
- **Pre-Upload Controls:** Choose **Metadata Language** (`en` default / `de-DE`) before draft creation, confirm **Authors vs. Contributors** via checkboxes (pure `Contact` / `Project Leader` roles automatically map to Contributors), pick a **DFG Subject Refinement (`dfgfo2024`)**, and confirm the overall **CC License**.
- **Drop-In Institutional Config (`hermes.config.json`):** Place a `hermes.config.json` file next to `HERMES.exe` (template: `HERMES_Windows_Release_Package/hermes.config.example.json`) to pre-enable your institution's repository without rebuilding HERMES:

```json
{
  "enabledPlugins": ["dataverse", "zenodo"],
  "dataversePreset": "bonndata",
  "dataverseCustomUrl": "",
  "zenodoEnvironment": "zenodo",
  "force": false
}
```

---

## 5. Importing Existing CARARE XML & BagIt Archives

Click **Load CARARE File** (or drag & drop onto HERMES) to import:
- A standalone CARARE 2.0.6 `.xml` file,
- A BagIt `.zip` archive, or
- A multi-package BagIt `.tar.gz` archive (via Rust `read_bagit_targz_xml`).

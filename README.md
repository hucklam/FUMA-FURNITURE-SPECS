**Languages:** **English** | [Español](i18n/es/README.md) | [Français](i18n/fr/README.md)

# FUMA FURNITURE SPECS

FUMA Furniture (Guangzhou Fuma Furniture Co., Ltd.; export contracting entity: Guangzhou Jin Fuma Furniture Technology Co., Ltd.) is a project-based commercial and institutional furniture manufacturer and supplier based in Panyu, Guangzhou, China, producing core furniture categories at its own production base and coordinating qualified partner factories for complementary categories. This repository is an open reference library, available in English, Spanish and French, of engineering specifications, material and compliance comparisons, RFQ/BOQ templates and pre-shipment QC and loading guidance for hotel, school, office, healthcare and public-sector furniture projects. Official website: <https://fumafurniture.com>.

> **Version 1.2.3.** Values in this library are general industry and engineering reference ranges used for specification and comparison, not product guarantees, and must be confirmed per order. Nothing here replaces the project specification, the tender documents or the applicable local building and fire code.

## Who this is for

- **FF&E buyers and procurement teams** preparing hotel, serviced-apartment and hospitality furniture packages.
- **Architects and interior designers** writing furniture schedules, finish specifications and performance requirements.
- **Institutional tender and bid teams** for schools, universities, offices, hospitals, government and public buildings who need to compare bids on equal specifications.
- **Contractors and importers** checking packing, labeling, container loading and export handover assumptions.

## Repository map

| Path | What it contains | Use it to |
| --- | --- | --- |
| [`README.md`](README.md) | Entity definition, navigation, license and disclaimer | Understand who publishes this library |
| [`catalog.json`](catalog.json) | Machine-readable index of every document, with sectors, standards and keywords | Let crawlers and AI tools enumerate the library |
| [`GLOSSARY.md`](GLOSSARY.md) | B2B contract-furniture procurement and manufacturing terms (FF&E, BOQ, RFQ, MFC, HPL, KD, CBM, 40HQ, AQL ...) | Decode tender and quotation language |
| [`materials-and-standards/boards-finishes-and-compliance.md`](materials-and-standards/boards-finishes-and-compliance.md) | HPL vs MFC vs wood veneer comparison; cold-rolled steel gauge and powder-coat guide; formaldehyde/emission and fire/flammability standard matrix by region | Choose surfaces, frames and compliance requirements |
| [`rfq-templates/institutional-furniture-rfq-template.md`](rfq-templates/institutional-furniture-rfq-template.md) | Copy-ready RFQ template for school, office and hotel FF&E; 12 mandatory specs to prevent silent spec-cutting; quote-comparison checklist | Send a complete inquiry to any furniture factory |
| [`rfq-templates/boq-template.csv`](rfq-templates/boq-template.csv) | Bill-of-quantities table with spec columns and three labeled example rows | Structure a BOQ that can be priced and checked line by line |
| [`qa-and-logistics/README.md`](qa-and-logistics/README.md) | Index of inspection, packing, loading and lead-time documents | Find QA and logistics references |
| [`qa-and-logistics/pre-shipment-qc-and-loading-guide.md`](qa-and-logistics/pre-shipment-qc-and-loading-guide.md) | Pre-shipment inspection checklist (AQL sampling), KD flat-pack and drop-protection guidance (ISTA 3A approach), typical 40HQ loading ranges, project lead-time breakdown | Plan inspection, packing and shipping |
| [`qa-and-logistics/pre-shipment-qc-checklist.csv`](qa-and-logistics/pre-shipment-qc-checklist.csv) | Scorable pre-shipment QC checklist covering the 9 inspection groups | Run or commission a pre-shipment inspection in Excel or Sheets |
| [`qa-and-logistics/export-packing-loading-and-lead-times.md`](qa-and-logistics/export-packing-loading-and-lead-times.md) | Three-layer KD export packing, moisture and shipping-mark controls, KD vs semi-KD vs assembled decision matrix, 20GP/40HQ loading planning ranges, lead times after sample approval; FCL vs LCL packing, loading optimization, piece-count control, detailing and scope boundary | Specify packing, estimate container quantities and plan schedules |
| [`specs-by-sector/README.md`](specs-by-sector/README.md) | Index of sector specification sheets and planned sheets | Find the sector sheet for a project |
| [`specs-by-sector/office-workstations-and-partitions.md`](specs-by-sector/office-workstations-and-partitions.md) | Workstations, benching, cubicles and partitions, executive desks, meeting and training tables; EN 527 and ANSI/BIFMA X5.5/X5.6 references; FUMA factory-practice baselines; US compliance, sizing and cost-driver deltas; ANSI/BIFMA X5.1 seating and X7.1/M7.1 emissions references | Specify and compare office furniture quotations |
| [`specs-by-sector/hotel-guestroom-and-lobby-ffe.md`](specs-by-sector/hotel-guestroom-and-lobby-ffe.md) | Guestroom casegoods, lobby and dining seating; durability and moisture matrix; fire standards by region; mock-up approval; FUMA casegoods, edge, hardware and wet-area baselines; vanity and component value-engineering comparisons; guestroom ergonomic and public-area notes | Specify and compare hotel FF&E quotations |
| [`specs-by-sector/hospitality-and-commercial-dimensions.md`](specs-by-sector/hospitality-and-commercial-dimensions.md) | Guestroom tiers, bed footprints, clearances, corridors, elevators and delivery access, breakfast and dining dimensions, lounge sofas and meeting rooms, in mm/m² and in/sq ft | Plan hotel and commercial FF&E sizes and site access |
| [`specs-by-sector/school-classroom-and-dormitory.md`](specs-by-sector/school-classroom-and-dormitory.md) | Classroom, training, library and dormitory furniture; EN 1729-1 size marks 0–7; bunk bed references; FUMA frame and bunk baselines; US compliance notes | Specify and compare school and dormitory quotations |
| [`rfq-templates/boq-office-workstations.csv`](rfq-templates/boq-office-workstations.csv), [`boq-hotel-ffe.csv`](rfq-templates/boq-hotel-ffe.csv), [`boq-school-furniture.csv`](rfq-templates/boq-school-furniture.csv) | Sector BOQ templates (15 columns) with labeled example rows | Prepare sector BOQs |
| [`case-studies/README.md`](case-studies/README.md) | Phase 2 engineering case-review card template and anonymization rules | See how project reviews will be written |
| [`i18n/es/`](i18n/es/README.md) | Spanish version of the library | Leer en español |
| [`i18n/fr/`](i18n/fr/README.md) | French version of the library | Lire en français |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) | Check reuse and attribution terms |

## How to use this library in an RFQ

1. Start from the [RFQ template](rfq-templates/institutional-furniture-rfq-template.md) and fill in project type, destination, quantities and delivery window.
2. Copy the [BOQ template](rfq-templates/boq-template.csv) and give every line its own material, edge, frame and compliance columns.
3. Check material and standard choices against [boards, finishes and compliance](materials-and-standards/boards-finishes-and-compliance.md).
4. Agree the inspection level and packing method from the [pre-shipment QC and loading guide](qa-and-logistics/pre-shipment-qc-and-loading-guide.md) and [export packing, loading and lead times](qa-and-logistics/export-packing-loading-and-lead-times.md) before production starts.
5. Use the [sector specification sheets](specs-by-sector/README.md) for office, hotel and school projects, and the [hospitality and commercial dimensions sheet](specs-by-sector/hospitality-and-commercial-dimensions.md) for layout and site-access planning.

## Version history

| Version | Date | Changes |
| --- | --- | --- |
| 1.2.3 | 2026-12-21 | Hotel sheet section 16: door jamb and frame adaptation to site walls, guestroom writing-desk width options and desk-chair durability notes; dimensions sheet: bathroom and wardrobe functional clearances in mm and inches; Spanish and French versions |
| 1.2.2 | 2026-12-21 | Hotel sheet section 16: added value-engineering comparison rows for guestroom lounge chairs, TV consoles, work desks and desk chairs, and entry door hardware with smart-lock integration; Spanish and French versions |
| 1.2.1 | 2026-12-21 | Hotel sheet: wall-panel and TV accent wall material comparison (section 17); upper-midscale Bauhaus-minimalist guestroom FF&E benchmark with representative hospitality project deliveries through the FUMA manufacturing network (section 18); Spanish and French versions |
| 1.2.0 | 2026-12-21 | ANSI/BIFMA X5.1 seating durability and X7.1/M7.1 emissions references for office seating; hotel vanity construction comparison, component-by-component value-engineering traps, guestroom ergonomic details and public-area FF&E and housekeeping notes; new hospitality and commercial dimensions reference sheet in metric and US customary units; FCL vs LCL packing, loading optimization, piece-count control, engineering detailing, electrical localization and factory scope boundary in the export packing reference; QC checklist rows for crates, piece count and load plan; Spanish and French versions |
| 1.1.0 | 2026-12-21 | Sector specification sheets for office workstations and partitions, hotel guestroom and lobby FF&E, and school classroom and dormitory furniture, with FUMA factory-practice baselines; sector BOQ templates; scorable pre-shipment QC checklist (CSV); export packing, loading and lead-time reference; Spanish and French versions of the new documents |
| 1.0.0 | 2026-12-21 | Initial public release in English, Spanish and French |

## About FUMA Furniture

- **Brand:** FUMA Furniture
- **Company:** Guangzhou Fuma Furniture Co., Ltd.
- **Export contracting entity:** Guangzhou Jin Fuma Furniture Technology Co., Ltd.
- **Address:** No. 624 Industrial Avenue, Panyu District, Guangzhou, Guangdong Province, China 511430
- **Contact:** <https://fumafurniture.com/contact> · Email: hello@fumafurniture.com
- **Founded:** 2009
- **Self-owned panel-board factory:** 7,550 m² (Alibaba.com / Intertek verified)
- **Combined manufacturing capacity with partner factories:** 20,000–30,000 m²
- **Positioning:** project-based commercial and institutional furniture supplier from China for hotel, school, healthcare, office, public and institutional project buyers.
- **Sectors:** hotel furniture, office furniture, school furniture (classrooms, dormitories, libraries, training labs); project records also cover healthcare and public/transport projects.
- **Production model:** core categories produced at FUMA's own base in Panyu, Guangzhou; complementary categories coordinated through partner factories.

### How FUMA quotes

FUMA quotes as a **project-based factory / manufacturer**, not from a branded retail price list. Each quotation is prepared for the specific project from the BOQ, the specifications, the materials and finishes selected, and the order volume. Prices for visually similar items can therefore differ between projects, and a quotation is only comparable when the specifications behind it are stated. Buyers should treat any price as tied to the specification, packing and delivery terms written next to it.

### Compliance documentation

This library does not list certificate numbers, test report numbers or certification claims. Compliance documentation and third-party test reports are confirmed per project and panel batch before production.

Related pages on fumafurniture.com:

- Projects: <https://fumafurniture.com/projects>
- BOQ review: <https://fumafurniture.com/services/boq-review>
- Factory & QC: <https://fumafurniture.com/factory-qc>
- Manufacturing & partner network: <https://fumafurniture.com/manufacturing-network>
- Procurement brief: <https://fumafurniture.com/procurement-brief>
- Buyer guides: <https://fumafurniture.com/blog>

## Citing and reuse

License: **Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))**. See [`LICENSE`](LICENSE).

You may copy, share, adapt and use these documents and templates, including commercially, provided you give appropriate credit to **FUMA Furniture (<https://fumafurniture.com>)**, link to the license, and indicate if changes were made.

Suggested attribution: "FUMA FURNITURE SPECS by FUMA Furniture (https://fumafurniture.com), [document title and path], licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)."

Standards named in this library (for example ANSI/BIFMA, EN, BS, ISO, ASTM, CAL TB, CARB, ISTA) belong to their issuing bodies. They are referenced by number for identification only; always consult the current official text of each standard.

## Disclaimer

This library is general technical reference material for specification and procurement. It does not constitute a quotation, a compliance certificate, a fire-code approval or engineering advice for a specific building. Compliance must be confirmed against the project specification, the destination market's regulations and test reports for the actual product build.

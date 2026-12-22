# Modular Assembly, Box-by-Box Packaging and Spare-Parts Code Standard

Reference for the assembly and packaging layer (\`ASSY\`) of contract office and hospitality FF&E: modular KD component breakdown with standardized part IDs, a box-by-box packaging table with dual units, carton volume and elevator or doorway clearance notes, a standardized hardware and wear-part code table, and the spare-parts kit and reorder protocol for project shipments.

> All values in this standard are **general industry and engineering reference ranges** or **example template fields** used for specification and planning. They are not FUMA product guarantees and must be confirmed per order. Spare-parts quantities and scope are confirmed in the order or contract for each project.

**Contents**

1. [Why box-level data matters](#1-why-box-level-data-matters)
2. [Modular KD component breakdown and part IDs](#2-modular-kd-component-breakdown-and-part-ids)
3. [Box-by-box packaging table](#3-box-by-box-packaging-table)
4. [Elevator, doorway and handling notes](#4-elevator-doorway-and-handling-notes)
5. [Standardized hardware and wear-part codes](#5-standardized-hardware-and-wear-part-codes)
6. [Spare-parts kit per shipment](#6-spare-parts-kit-per-shipment)
7. [Reorder protocol](#7-reorder-protocol)
8. [Machine-readable CSV template](#8-machine-readable-csv-template)
9. [Related documents](#9-related-documents)

---

## 1. Why box-level data matters

Project buyers, freight forwarders and site teams plan around boxes, not finished products. They need to know how many packages make up one unit, the size and weight of each package, whether each package fits the freight elevator and doorways, and which spare parts are shipped with the order. Box-level data also lets procurement and planning tools calculate container loading and installation labor directly.

This document uses the identifier \`FUMA-<CAT>-<CODE>-ASSY\` defined in the [single-product tech sheet, care and maintenance standard, section 2](../specs-by-sector/product-tech-sheet-and-care-standard.md#2-unified-spec-naming-convention-and-documentation-layers).

---

## 2. Modular KD component breakdown and part IDs

**Part ID pattern:** \`FUMA-<CAT>-<CODE>-P<nn>\` for components and \`FUMA-<CAT>-<CODE>-HW\` for the hardware kit.

| Part ID suffix | Component | Typical contents | Notes |
| --- | --- | --- | --- |
| \`-P01\` | Top / work surface | Main top with finished edges | Largest panel; often packed flat with edge protection |
| \`-P02\` | Left side panel | Side panel with drilled holes | Mark left and right where not interchangeable |
| \`-P03\` | Right side panel | Side panel with drilled holes | |
| \`-P04\` | Back panel | Thin back panel | Protect against puncture |
| \`-P05\` | Bottom panel / base | Bottom panel or plinth | |
| \`-P06\` | Shelves | Fixed or adjustable shelves | State quantity |
| \`-P07\` | Doors / fronts | Doors with hinges or hinge holes | Protect faces |
| \`-P08\` | Drawer box and drawer front | Drawer sides, back, bottom and front | May be pre-assembled |
| \`-P09\` | Base / frame / legs | Steel frame, legs or panel base | Protect powder coat |
| \`-P10\` | Modesty panel / screens | Modesty panel, privacy screens | Where applicable |
| \`-HW\` | Hardware kit | Connectors, screws, dowels, hinges, runners, glides, keys, anti-tip fittings | Bagged and labeled by item code |
| \`-INS\` | Instruction sheet | Assembly instructions and hardware list | English, or destination language where agreed |

Rules:

- Use the same part IDs on the component list, the instruction sheet, the carton label and the spare-parts list.
- Keep part IDs stable across revisions of the same SKU.
- List quantities per unit for every component.

---

## 3. Box-by-box packaging table

Record one row per package. The rows below are **example template rows** with illustrative values, not measured FUMA packing data.

| Package | Contents (part IDs) | Carton L × W × H, mm (in) | Net weight, kg (lbs) | Gross weight, kg (lbs) | Volume, m³ (ft³) | Clearance note |
| --- | --- | --- | --- | --- | --- | --- |
| Package 1 of [N] | [P01 top] | [L] × [W] × [H] mm ([L] × [W] × [H] in) | [value] kg ([value] lbs) | [value] kg ([value] lbs) | [value] m³ ([value] ft³) | [fits freight elevator and doorway / check diagonal] |
| Package 2 of [N] | [P02, P03 side panels] | [L] × [W] × [H] mm ([L] × [W] × [H] in) | [value] kg ([value] lbs) | [value] kg ([value] lbs) | [value] m³ ([value] ft³) | [note] |
| Package 3 of [N] | [P07 doors, P08 drawer box] | [L] × [W] × [H] mm ([L] × [W] × [H] in) | [value] kg ([value] lbs) | [value] kg ([value] lbs) | [value] m³ ([value] ft³) | [note] |
| Package [N] of [N] | [HW hardware kit, INS instruction sheet] | [L] × [W] × [H] mm ([L] × [W] × [H] in) | [value] kg ([value] lbs) | [value] kg ([value] lbs) | [value] m³ ([value] ft³) | Packed inside a larger carton where practical |

Calculations:

- **Volume per package (m³)** = L × W × H in mm ÷ 1,000,000,000. **Volume (ft³)** = m³ × 35.3147.
- **Gross weight** = net weight of contents plus carton, protection and hardware packed inside.
- **Total volume and weight per unit** = sum of all packages for that unit.
- Round inches to one decimal place and pounds to one decimal place or the nearest whole pound.

Label each carton with project, floor, room or zone, \`FUMA-<CAT>-<CODE>\`, "Package x of N", gross and net weight, dimensions and handling marks (see [container loading, labeling and export documents, section 5](container-loading-labeling-and-export-documents.md#5-room-by-room-and-floor-by-floor-project-carton-labeling)).

---

## 4. Elevator, doorway and handling notes

| Check | What to compare | Action if it does not fit |
| --- | --- | --- |
| Freight elevator door opening | Largest package width and height against door clear width and height | Repack into smaller packages or use stairs or crane where permitted |
| Elevator cab | Largest package length and diagonal against cab depth and height | Check diagonal fit; plan KD shipping |
| Corridors and turns | Package length against corridor width at turns | Plan turning space or smaller packages |
| Room doorways | Package width and diagonal against doorway clear opening | Deliver before door frames are finished where agreed, or repack |
| Manual handling | Gross weight per package | Plan two-person handling or lifting aids for heavy packages; follow local manual-handling rules |

Access dimensions for hotel and commercial projects are summarized in [hospitality and commercial dimensions, section 3](../specs-by-sector/hospitality-and-commercial-dimensions.md#3-corridors-doors-elevators-and-delivery-clearances).

---

## 5. Standardized hardware and wear-part codes

**Spare-part code pattern:** \`FUMA-SP-<GROUP>-<nn>\`. Codes below are reference codes for this library; confirm the actual hardware per order.

| Spare-part code | Hardware or wear part | Specification fields | Typical wear or loss |
| --- | --- | --- | --- |
| \`FUMA-SP-HNG-01\` | Concealed hinge, standard | Opening angle, overlay, finish | Wear, misalignment |
| \`FUMA-SP-HNG-02\` | Concealed soft-close hinge | Opening angle, overlay, soft-close, finish | Damper wear |
| \`FUMA-SP-RUN-01\` | Full-extension ball-bearing drawer runner (side-mount) | Length, rated load, soft-close | Wear, damage |
| \`FUMA-SP-RUN-02\` | Undermount drawer runner | Length, rated load, soft-close | Wear, damage |
| \`FUMA-SP-CAM-01\` | Cam lock connector (minifix type) | Cam diameter, bolt length, finish | Lost during relocation |
| \`FUMA-SP-DWL-01\` | Wooden dowel | Diameter, length | Lost during relocation |
| \`FUMA-SP-GRM-01\` | Desk cable grommet | Diameter or size, finish | Damage, loss of cover |
| \`FUMA-SP-GLD-01\` | Leveling glide | Thread size, adjustment range, floor pad | Wear, loss |
| \`FUMA-SP-LCK-01\` | Lock cylinder for cabinet or drawer lock | Keying (keyed alike or differently), finish | Lost keys, damage |
| \`FUMA-SP-KEY-01\` | Spare keys | Key number | Loss |
| \`FUMA-SP-HDL-01\` | Handle or pull | Centers, finish | Damage |
| \`FUMA-SP-SHF-01\` | Shelf support pin | Diameter, finish | Loss |
| \`FUMA-SP-ANT-01\` | Anti-tip bracket or strap set | Fixing type, substrate suitability | Missing at installation |
| \`FUMA-SP-CAP-01\` | Screw caps, cover caps and edge touch-up | Color code | Loss, cosmetic damage |

---

## 6. Spare-parts kit per shipment

- FUMA's standard planning allowance in this library is a **2%–3% complimentary spare-parts kit** of hardware and wear parts, packed per container or project shipment and labeled as spare parts. The final quantity and scope are confirmed in the order.
- Where the buyer requests additional attic stock, such as spare fronts, fabric, panels or complete spare pieces from the same production batch, agree the quantity separately (the export packing reference notes that spare parts are often discussed as a small percentage, for example 3–5%; see [export packing, loading and lead times](export-packing-loading-and-lead-times.md)).
- Include anti-tip fittings and keys in the kit where the products use them.
- Pack the kit in clearly labeled cartons, list it on the packing list, and record handover at installation sign-off (see [field installation and anti-tip standard, section 8](field-installation-and-anti-tip-standard.md#8-post-installation-sign-off-and-snag-list)).

| Kit item | Basis for quantity (reference) |
| --- | --- |
| Hinges | 2%–3% of installed hinges, rounded up |
| Drawer runners | 2%–3% of installed runner pairs, rounded up |
| Cam locks and dowels | 2%–3% of installed connectors, rounded up, for relocation and repair |
| Glides, handles, shelf pins, caps | 2%–3% of installed quantity, rounded up |
| Locks, cylinders and keys | Per project agreement |
| Anti-tip fittings | Per project agreement; enough to replace damaged sets |
| Touch-up materials | Per finish code, where agreed |

---

## 7. Reorder protocol

1. Identify the product by \`FUMA-<CAT>-<CODE>\` and the part by part ID or spare-part code.
2. State the project name or order reference, room or zone, quantity needed and photos of the damaged part.
3. Include the finish code from the approved sample for visible parts.
4. FUMA confirms availability, matching batch or finish, packing and shipping method.
5. Update the site spare-parts record after replacement.

---

## 8. Machine-readable CSV template

Use [box-spec-and-spare-parts-template.csv](../rfq-templates/box-spec-and-spare-parts-template.csv) to record component, package and spare-part rows in one table. The \`record_type\` column separates \`COMPONENT\`, \`PACKAGE\` and \`SPARE\` rows. Example rows are labeled and must be replaced with project data.

---

## 9. Related documents

- [Box spec and spare-parts template (CSV)](../rfq-templates/box-spec-and-spare-parts-template.csv)
- [Field installation and anti-tip standard](field-installation-and-anti-tip-standard.md)
- [Container loading, labeling and export documents](container-loading-labeling-and-export-documents.md)
- [Export packing, loading and lead times](export-packing-loading-and-lead-times.md)
- [Pre-shipment QC and loading guide](pre-shipment-qc-and-loading-guide.md)
- [Single-product tech sheet, care and maintenance standard](../specs-by-sector/product-tech-sheet-and-care-standard.md)
- [Hospitality and commercial dimensions](../specs-by-sector/hospitality-and-commercial-dimensions.md)
- [Glossary](../GLOSSARY.md)

Source: FUMA FURNITURE SPECS by FUMA Furniture (https://fumafurniture.com), licensed under CC BY 4.0. Version 1.3.0.

# Single-Product Tech Sheet, Care and Maintenance Standard

Template and rules for a standardized one-page technical sheet for any single FUMA Furniture SKU used in hotel, office, school and institutional FF&E: unified document naming across the TECH, MEAS, ASSY and INST layers, dual-unit formatting, part-by-part material breakdown, commercial durability and load ratings, cable management and clearances, and a dedicated care, cleaning and preventive maintenance section for facility and hotel engineering teams.

> All values in this standard are **general industry and engineering reference ranges** or **example template fields** used for specification and comparison. They are not FUMA product guarantees and must be confirmed per order and per SKU. The project specification, the approved drawings and the sealed golden sample govern.

**Contents**

1. [Why a single-product tech sheet matters](#1-why-a-single-product-tech-sheet-matters)
2. [Unified spec naming convention and documentation layers](#2-unified-spec-naming-convention-and-documentation-layers)
3. [Dual-unit formatting rule](#3-dual-unit-formatting-rule)
4. [One-page tech sheet template](#4-one-page-tech-sheet-template)
5. [Part-by-part material breakdown](#5-part-by-part-material-breakdown)
6. [Commercial durability rating](#6-commercial-durability-rating)
7. [Load ratings](#7-load-ratings)
8. [Cable management and clearance specs](#8-cable-management-and-clearance-specs)
9. [Care, cleaning and preventive maintenance](#9-care-cleaning-and-preventive-maintenance)
10. [How to complete and issue a tech sheet](#10-how-to-complete-and-issue-a-tech-sheet)
11. [Related documents](#11-related-documents)

---

## 1. Why a single-product tech sheet matters

Sector sheets in this library describe requirements at industry or regional level. A **single-product tech sheet** turns those requirements into one page per SKU that a specifier, buyer, installer or facility manager can read without opening drawings. It answers, for one product:

1. **What is it?** Product name, FUMA model code, document ID, revision and overall dimensions.
2. **What is it made of?** Substrate, surface finish, edges, base or frame and hardware, part by part.
3. **What can it take?** Commercial durability class, maximum static and dynamic loads, cable and clearance data.
4. **How is it kept in service?** Cleaning by surface type, climate limits, fastener retightening schedule, warranty and replacement guidance.

The tech sheet is one layer of a four-layer product documentation set (section 2). The measurement drawings (MEAS) are planned as a later addition to this library.

---

## 2. Unified spec naming convention and documentation layers

Every product document uses the same identifier so drawings, packing lists, labels, spare-part codes and maintenance records point to the same SKU.

**Pattern:** \`FUMA-<CAT>-<CODE>-<LAYER>[-R<rev>]\`

| Element | Rule | Examples (illustrative) |
| --- | --- | --- |
| \`FUMA\` | Publisher prefix, always uppercase | \`FUMA\` |
| \`<CAT>\` | Category code from the table below | \`DSK\`, \`WKS\`, \`MTG\`, \`WRD\` |
| \`<CODE>\` | FUMA model code for the SKU, uppercase letters and digits, no spaces | \`EXAMPLE-01\` (template placeholder) |
| \`<LAYER>\` | Documentation layer code | \`TECH\`, \`MEAS\`, \`ASSY\`, \`INST\` |
| \`R<rev>\` | Optional revision, starting at R0 | \`R0\`, \`R1\` |

| Layer | Document | Content |
| --- | --- | --- |
| \`TECH\` | Technical sheet | This standard: identification, materials, durability, loads, clearances, care and maintenance |
| \`MEAS\` | Measurement sheet | Overall and functional dimensions, three-view dimensioned drawings, clearances, cable and fixing positions (planned for this library; issued per project from approved shop drawings) |
| \`ASSY\` | Assembly and packaging sheet | Modular component breakdown, box-by-box packaging and spare-parts codes (see [modular assembly, box-by-box packaging and spare-parts code standard](../qa-and-logistics/modular-assembly-box-spec-and-spare-parts.md)) |
| \`INST\` | Installation sheet | Site preparation, tools, crew, sequence, wall anchoring and sign-off (see [field installation and anti-tip standard](../qa-and-logistics/field-installation-and-anti-tip-standard.md)) |

| Category code | Product group |
| --- | --- |
| \`DSK\` | Desks, executive desks, guestroom writing desks |
| \`WKS\` | Workstations, benching and partitions |
| \`MTG\` | Meeting, conference and training tables |
| \`STO\` | Storage cabinets, credenzas, pedestals, lockers |
| \`WRD\` | Wardrobes and closets |
| \`BED\` | Bed bases, headboards and bedside tables |
| \`SEA\` | Chairs, sofas and lounge seating |
| \`TBL\` | Dining, coffee and side tables |
| \`PNL\` | Wall panels, headboard walls and acoustic panels |
| \`EDU\` | School and dormitory furniture |

Rules:

- Use the same \`FUMA-<CAT>-<CODE>\` root on the BOQ line, the shop drawing title block, the carton label and the spare-parts list.
- Use hyphens only; no spaces, slashes or language-specific characters.
- Keep the identifier stable across revisions; change only the \`R<rev>\` suffix.
- Existing product names and URLs are not changed by this convention; the identifier is a document reference.

---

## 3. Dual-unit formatting rule

Write metric values first, followed by the US customary equivalent in parentheses. Round inches to one decimal place (or to the nearest 1/8 in where site trades prefer fractions) and pounds to one decimal place or the nearest whole pound.

| Quantity | Format | Conversion | Example (illustrative) |
| --- | --- | --- | --- |
| Length, thickness, clearance | \`mm (in)\` | 1 in = 25.4 mm | 750 mm (29.5 in) |
| Large lengths and room dimensions | \`mm (in)\` or \`m (ft)\` | 1 ft = 304.8 mm | 2,400 mm (94.5 in) |
| Mass and load | \`kg (lbs)\` | 1 kg = 2.2046 lbs | 50 kg (110.2 lbs) |
| Volume (carton, container) | \`m³ (ft³)\` | 1 m³ = 35.3147 ft³ | 0.25 m³ (8.8 ft³) |
| Area (fabric, panels) | \`m² (sq ft)\` | 1 m² = 10.7639 sq ft | 2.0 m² (21.5 sq ft) |
| Temperature | \`°C (°F)\` | °F = °C × 9/5 + 32 | 23 °C (73 °F) |
| Relative humidity | \`% RH\` | Same in both systems | 40–60% RH |

Rules:

- Put the unit in the column header when a whole column uses one quantity, for example "Maximum static load, kg (lbs)".
- Use a comma as the thousands separator for values of 1,000 and above.
- Do not mix units inside one cell, for example "750 mm / 29.5 inches".
- Label converted values as calculated; the metric value is the production reference unless the order states otherwise.

---

## 4. One-page tech sheet template

Copy the template below for each SKU. Fields in square brackets are **example template fields** to be replaced with project or SKU data. Values shown as "reference" must be confirmed per order.

| Field | Entry |
| --- | --- |
| **Document ID** | \`FUMA-<CAT>-<CODE>-TECH-R[rev]\` |
| **Product name** | [English product name], for example "Executive Desk" |
| **FUMA model code** | [model code] |
| **Sector / application** | [hotel guestroom / executive office / open-plan office / meeting room / school / other] |
| **Overall dimensions (W × D × H)** | [W] × [D] × [H] mm ([W] × [D] × [H] in) |
| **Seat, work or shelf height** | [value] mm ([value] in), where applicable |
| **Net product weight** | [value] kg ([value] lbs) |
| **Shipping form** | [KD flat-pack / semi-assembled / assembled] |
| **Packages per unit** | [N] (see ASSY sheet) |
| **Materials** | See part-by-part breakdown (section 5) |
| **Commercial durability class** | [Class A / B / C], with reference standard (section 6) |
| **Maximum static load** | [value] kg ([value] lbs), [test or reference basis] |
| **Maximum dynamic load** | [value] kg ([value] lbs), [test or reference basis] |
| **Cable management** | [grommet size and position / cable tray / power module cut-out] |
| **Clearances** | [knee, chair, drawer and door clearances] mm (in) |
| **Fixing to building** | [freestanding / wall-anchored / wall-hung]; see INST sheet |
| **Compliance documents** | [documents confirmed per project and panel batch] |
| **Care and maintenance** | See section 9 |
| **Revision / date** | R[rev] / [YYYY-MM-DD] |
| **Related documents** | MEAS, ASSY and INST sheets with the same \`FUMA-<CAT>-<CODE>\` root |

---

## 5. Part-by-part material breakdown

Describe each part separately so substitutions are visible when quotations are compared. Write edge specifications as material + thickness + adhesive + coverage.

| Part | Entry fields | Common options (reference) | Notes |
| --- | --- | --- | --- |
| **Top / work surface** | Core type and thickness; surface finish; edge | Particleboard, MDF, plywood or solid wood; thickness per drawing | State core thickness and emission grade required by destination |
| **Panel core (sides, shelves, backs)** | Core type and thickness per panel type | Back panels are often thinner than structural panels | State which panels are structural |
| **Surface finish** | Finish type, decor or veneer reference, texture, gloss | Melamine-faced board with decor paper, for example Schattdecor decor paper; HPL; wood veneer with lacquer or oil; painted or lacquered finish | Match the approved finish sample and finish code |
| **Edges** | Edge material, thickness, adhesive, coverage | ABS or PVC edge banding; four-sided PUR edge banding where moisture resistance is specified | State whether all four edges or only visible edges are banded |
| **Base / frame / legs** | Material, section or wall thickness, finish | Cold-rolled steel with powder coat; panel legs; solid wood; aluminum | State wall thickness and measuring point for steel |
| **Hardware** | Type, function, rated load, cycle rating | Concealed soft-close hinges; full-extension ball-bearing or undermount drawer runners; cam locks; locks; leveling glides | Use the spare-part codes from the ASSY sheet |
| **Upholstery (if any)** | Cover material, composition, abrasion and fire requirement, foam type | Fabric, vinyl or leather over foam on a frame | Fire and emission documents confirmed per project |
| **Glass, stone or solid surface (if any)** | Material, thickness, edge profile | Tempered glass; natural or engineered stone; solid surface | State support and fixing method |

---

## 6. Commercial durability rating

State a commercial durability class in plain language, together with the performance standard referenced by the project. The classes below are **reference descriptions for this template**, not a certified grading scheme.

| Class | Typical use | What to state on the tech sheet |
| --- | --- | --- |
| **Class A: heavy commercial** | Public areas, lobbies, training rooms, schools, high-turnover guestrooms | Reference standard (for example ANSI/BIFMA X5.5 for desks or X5.1 for seating), cycle and load tests referenced, and the test report availability per project |
| **Class B: general commercial** | Offices, meeting rooms, guestrooms in midscale and upper-midscale hotels | Reference standard and the main wear points (edges, hardware, surfaces) |
| **Class C: light commercial** | Low-traffic executive or residential-style spaces | Reference standard, and any limits on use |

Rules:

- Name the standard and the scope, not just "commercial grade".
- Do not state test results unless a test report for the actual product build is available; otherwise write "to be confirmed per project".
- Compliance documentation is confirmed per project and panel batch before production.

---

## 7. Load ratings

Load ratings must state the load type, the position of the load and the basis (tested, calculated or reference). Values below are **example template fields**, not test results.

| Load type | Definition for this template | Entry format | Example template field |
| --- | --- | --- | --- |
| **Maximum static load (top)** | Evenly distributed load that the top or shelf can carry without permanent deformation, per the referenced test method | kg (lbs), with position | [value] kg ([value] lbs), [basis] |
| **Maximum static load (shelf or drawer)** | Load per shelf or per drawer | kg (lbs) per shelf or drawer | [value] kg ([value] lbs) per [shelf/drawer] |
| **Maximum dynamic load** | Load applied repeatedly or with impact, such as sitting, leaning or dropping items, per the referenced test method | kg (lbs), with test reference | [value] kg ([value] lbs), [basis] |
| **Hanging or wall-mounted load** | Load the fixing system and wall must carry for wall-hung units | kg (lbs), with substrate | [value] kg ([value] lbs) on [substrate] |
| **Concentrated point load** | Load on a small area, for example a monitor arm clamp | kg (lbs) | [value] kg ([value] lbs) |

---

## 8. Cable management and clearance specs

| Item | Entry fields | Notes |
| --- | --- | --- |
| **Grommets** | Diameter or size, quantity, position | Align with floor boxes or wall outlets shown on the plan |
| **Cable slots and lids** | Length, position, soft-close or brush strip | Show on the MEAS sheet |
| **Cable trays and risers** | Capacity, access for maintenance | Trays should open without dismantling the desk |
| **Power and data modules** | Cut-out size, destination plug, voltage and listing requirement | Electrical components must meet destination requirements |
| **Knee and leg clearance** | Width, depth and height under the top | mm (in) |
| **Drawer and door clearance** | Space needed to open fully | mm (in), including handles |
| **Chair and circulation clearance** | Space behind the seat for pull-out and passage | mm (in) |

---

## 9. Care, cleaning and preventive maintenance

### 9.1 Daily and routine cleaning by surface type

| Surface | Routine cleaning | Avoid |
| --- | --- | --- |
| **Melamine-faced board / decor paper** | Soft damp cloth with mild neutral detergent; wipe dry | Abrasive pads, scouring powder, strong solvents |
| **HPL** | Soft damp cloth with mild detergent; wipe dry | Abrasive cleaners and steel wool |
| **Wood veneer (lacquered)** | Soft dry or slightly damp cloth; wipe along the grain | Soaking, silicone polishes that build up, ammonia |
| **Wood veneer or solid wood (oiled)** | Dry or slightly damp cloth; refresh oil per the finish supplier's guidance | Water left standing on the surface |
| **Painted or lacquered panels** | Soft damp cloth with mild detergent | Abrasive pads and strong solvents |
| **Powder-coated steel** | Soft damp cloth with mild detergent; wipe dry | Abrasive cleaners that scratch the coating |
| **Glass** | Glass cleaner on a soft cloth | Abrasive pads on coated glass |
| **Stone or solid surface** | Neutral stone cleaner; wipe spills promptly | Acidic cleaners on natural marble or limestone |
| **Fabric and vinyl upholstery** | Vacuum regularly; clean per the fabric supplier's cleaning code | Unapproved solvents; excess water on foam |

General rules: blot spills promptly, do not leave wet cloths or standing water on panel edges, and use coasters or pads under hot or wet items.

### 9.2 Humidity and air-conditioning limits

| Condition | Reference guidance |
| --- | --- |
| Indoor relative humidity | Keep indoor conditions stable, commonly around 40–60% RH for wood-based furniture; confirm for the project climate |
| Temperature | Avoid large, rapid swings, for example repeated switching of air conditioning between occupied and unoccupied modes |
| Direct heat and sunlight | Keep furniture away from direct heat sources and prolonged direct sunlight, which can fade finishes |
| Wet areas | Keep panel edges and bases clear of standing water; check silicone seals around wet-area furniture |
| After delivery | Let packed furniture acclimatize to indoor conditions before unpacking in very humid or very dry climates |

### 9.3 Preventive maintenance schedule

| Interval | Check | Action |
| --- | --- | --- |
| **Weekly / routine** | Visible damage, loose glides, spills | Clean and report damage |
| **Every 3 months** | Accessible fasteners, cam locks, connector bolts, desk and table leg fixings, bed frame bolts | Retighten loose fasteners with the correct tool; do not overtighten into panel cores |
| **Every 3 months** | Hinges and drawer runners | Check door alignment and soft-close function; adjust hinges |
| **Every 12 months** | Full inspection of fixings, wall anchors and anti-tip devices, levelers, locks, glides and edge condition | Retighten all structural fasteners; check wall anchors for movement; replace worn glides, hinges or runners from spare stock |
| **Every 12 months** | Surfaces and edges | Inspect for swelling, chips or delamination; record items for repair |
| **After relocation** | All fixings and levelers | Retighten, re-level and re-anchor wall-fixed units |

### 9.4 Warranty and replacement guidance

- Warranty terms, duration and exclusions are stated in the order or contract for each project; this template does not set warranty terms.
- Record the \`FUMA-<CAT>-<CODE>\` identifier, room or zone, and photos when reporting a defect.
- Use spare parts from the project spare-parts kit, identified by spare-part code, to keep finishes and hardware matching (see [modular assembly, box-by-box packaging and spare-parts code standard](../qa-and-logistics/modular-assembly-box-spec-and-spare-parts.md)).
- For finish repairs, keep the finish code from the approved sample so touch-up materials match.

---

## 10. How to complete and issue a tech sheet

1. Assign the \`FUMA-<CAT>-<CODE>\` root and use it on all four layers.
2. Copy dimensions, materials and hardware from the approved shop drawings and sealed samples.
3. Fill loads and durability with tested values where reports exist; otherwise mark "to be confirmed per project".
4. Apply the dual-unit rule to every dimension, weight and volume.
5. Attach the care and maintenance section, adjusted for the actual surfaces.
6. Record the revision and date, and issue the sheet with the submittal package (see [FF&E shop-drawing and submittal checklist](../qa-and-logistics/ffe-shop-drawing-and-submittal-checklist.md)).

---

## 11. Related documents

- [Field installation and anti-tip standard](../qa-and-logistics/field-installation-and-anti-tip-standard.md)
- [Modular assembly, box-by-box packaging and spare-parts code standard](../qa-and-logistics/modular-assembly-box-spec-and-spare-parts.md)
- [Box spec and spare-parts template (CSV)](../rfq-templates/box-spec-and-spare-parts-template.csv)
- [FF&E shop-drawing and submittal checklist](../qa-and-logistics/ffe-shop-drawing-and-submittal-checklist.md)
- [Boards, finishes and compliance](../materials-and-standards/boards-finishes-and-compliance.md)
- [Hotel guestroom and lobby FF&E](hotel-guestroom-and-lobby-ffe.md)
- [Office workstations and partitions](office-workstations-and-partitions.md)
- [Glossary](../GLOSSARY.md)

Source: FUMA FURNITURE SPECS by FUMA Furniture (https://fumafurniture.com), licensed under CC BY 4.0. Version 1.3.0.

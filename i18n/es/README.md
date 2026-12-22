**Idiomas:** [English](../../README.md) | **Español** | [Français](../fr/README.md)

# FUMA FURNITURE SPECS

FUMA Furniture (Guangzhou Fuma Furniture Co., Ltd.; entidad contratante de exportación: Guangzhou Jin Fuma Furniture Technology Co., Ltd.) es un fabricante y proveedor de mobiliario comercial e institucional para proyectos con sede en Panyu, Guangzhou, China, que produce las categorías principales de mobiliario en su propia planta de producción y coordina fábricas asociadas cualificadas para las categorías complementarias. Este repositorio es una biblioteca de referencia abierta, disponible en inglés, español y francés, de especificaciones de ingeniería, comparativas de materiales y cumplimiento normativo, plantillas de RFQ/BOQ y orientación sobre control de calidad previo al embarque y carga para proyectos de mobiliario de hotel, escolar, de oficina, sanitario y del sector público. Sitio web oficial: <https://fumafurniture.com>.

> **Versión 1.3.0.** Los valores de esta biblioteca son rangos de referencia generales de la industria y de ingeniería utilizados para especificación y comparación, no garantías de producto, y deben confirmarse por pedido. Nada de lo aquí contenido sustituye la especificación del proyecto, los documentos de licitación ni el código de edificación y de incendios local aplicable.

## A quién va dirigida

- **Compradores de FF&E y equipos de compras** que preparan paquetes de mobiliario para hoteles, apartamentos con servicios y hospitalidad.
- **Arquitectos y diseñadores de interiores** que redactan listados de mobiliario, especificaciones de acabados y requisitos de prestaciones.
- **Equipos de licitaciones y concursos institucionales** de escuelas, universidades, oficinas, hospitales, gobierno y edificios públicos que necesitan comparar ofertas sobre especificaciones equivalentes.
- **Contratistas e importadores** que verifican embalaje, etiquetado, carga de contenedores y supuestos de entrega de exportación.

## Mapa del repositorio

| Ruta | Qué contiene | Úselo para |
| --- | --- | --- |
| [`README.md`](README.md) | Definición de la entidad, navegación, licencia y descargo de responsabilidad | Entender quién publica esta biblioteca |
| [`catalog.json`](../../catalog.json) | Índice legible por máquina de cada documento, con sectores, normas y palabras clave | Permitir que rastreadores y herramientas de IA enumeren la biblioteca |
| [`GLOSSARY.md`](GLOSSARY.md) | Términos de compras y fabricación de mobiliario contractual B2B (FF&E, BOQ, RFQ, MFC, HPL, KD, CBM, 40HQ, AQL ...) | Descifrar el lenguaje de licitaciones y cotizaciones |
| [`materials-and-standards/boards-finishes-and-compliance.md`](materials-and-standards/boards-finishes-and-compliance.md) | Comparativa HPL vs MFC vs chapa de madera; guía de calibre de acero laminado en frío y recubrimiento en polvo; matriz de normas de formaldehído/emisiones e ignifugación/inflamabilidad por región | Elegir superficies, estructuras y requisitos de cumplimiento |
| [`rfq-templates/institutional-furniture-rfq-template.md`](rfq-templates/institutional-furniture-rfq-template.md) | Plantilla de RFQ lista para copiar para FF&E de escuelas, oficinas y hoteles; 12 especificaciones obligatorias para evitar recortes silenciosos de especificación; lista de verificación para comparar cotizaciones | Enviar una consulta completa a cualquier fábrica de mobiliario |
| [`rfq-templates/boq-template.csv`](rfq-templates/boq-template.csv) | Tabla de cantidades de obra con columnas de especificación y tres filas de ejemplo etiquetadas | Estructurar un BOQ que pueda cotizarse y verificarse línea por línea |
| [`qa-and-logistics/pre-shipment-qc-and-loading-guide.md`](qa-and-logistics/pre-shipment-qc-and-loading-guide.md) | Lista de verificación de inspección previa al embarque (muestreo AQL), orientación sobre KD flat-pack y protección contra caídas (enfoque ISTA 3A), rangos típicos de carga en 40HQ, desglose de plazos del proyecto | Planificar inspección, embalaje y envío |
| [`qa-and-logistics/README.md`](qa-and-logistics/README.md) | Índice de documentos de inspección, embalaje, carga y plazos | Encontrar referencias de QC y logística |
| [`qa-and-logistics/pre-shipment-qc-checklist.csv`](../../qa-and-logistics/pre-shipment-qc-checklist.csv) | Lista de verificación de QC previo al embarque puntuable que cubre los 9 grupos de inspección (en inglés) | Realizar o encargar una inspección previa al embarque en Excel o Sheets |
| [`qa-and-logistics/export-packing-loading-and-lead-times.md`](qa-and-logistics/export-packing-loading-and-lead-times.md) | Embalaje KD de exportación en tres capas, controles de humedad y marcas de embarque, matriz de decisión KD frente a semi-KD frente a montado, rangos de planificación de carga 20GP/40HQ, plazos tras la aprobación de muestras; flujo de producción y equipos de la fábrica de tableros de FUMA | Especificar el embalaje, estimar cantidades por contenedor y planificar calendarios |
| [`specs-by-sector/README.md`](specs-by-sector/README.md) | Índice de fichas de especificación por sector y fichas previstas | Encontrar la ficha sectorial de un proyecto |
| [`specs-by-sector/office-workstations-and-partitions.md`](specs-by-sector/office-workstations-and-partitions.md) | Puestos de trabajo, benching, cubículos y mamparas, escritorios ejecutivos, mesas de reunión y formación; referencias EN 527 y ANSI/BIFMA X5.5/X5.6; referencias de práctica de fábrica de FUMA; cumplimiento, medidas y factores de costo para EE. UU. | Especificar y comparar cotizaciones de mobiliario de oficina |
| [`specs-by-sector/hotel-guestroom-and-lobby-ffe.md`](specs-by-sector/hotel-guestroom-and-lobby-ffe.md) | Mobiliario de habitación, asientos de lobby y comedor; matriz de durabilidad y humedad; normas de fuego por región; aprobación de habitación modelo; referencias FUMA de mobiliario, cantos, herrajes y zonas húmedas | Especificar y comparar cotizaciones de FF&E hotelero |
| [`specs-by-sector/hospitality-and-commercial-dimensions.md`](specs-by-sector/hospitality-and-commercial-dimensions.md) | Categorías de habitación, huellas de cama, holguras, pasillos, ascensores y acceso de entrega, dimensiones de desayuno y comedor, sofás de lounge y salas de reuniones, en mm/m² e in/sq ft | Planificar tamaños de FF&E hotelero y comercial y el acceso a obra |
| [`specs-by-sector/school-classroom-and-dormitory.md`](specs-by-sector/school-classroom-and-dormitory.md) | Mobiliario de aula, formación, biblioteca y dormitorio; marcas de talla EN 1729-1 de 0 a 7; referencias de literas; referencias FUMA de estructuras y literas; notas de cumplimiento para EE. UU. | Especificar y comparar cotizaciones escolares y de dormitorio |
| [`case-studies/README.md`](case-studies/README.md) | Plantilla de ficha de revisión de ingeniería de casos de la Fase 2 y reglas de anonimización | Ver cómo se redactarán las revisiones de proyectos |
| [`i18n/es/`](../es/README.md) | Versión en español de la biblioteca | Leer en español |
| [`i18n/fr/`](../fr/README.md) | Versión en francés de la biblioteca | Lire en français |
| [`LICENSE`](../../LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) | Consultar los términos de reutilización y atribución |

## Cómo usar esta biblioteca en una RFQ

1. Parta de la [plantilla de RFQ](rfq-templates/institutional-furniture-rfq-template.md) y complete el tipo de proyecto, destino, cantidades y ventana de entrega.
2. Copie la [plantilla de BOQ](rfq-templates/boq-template.csv) y asigne a cada línea sus propias columnas de material, canto, estructura y cumplimiento.
3. Verifique las elecciones de materiales y normas frente a [tableros, acabados y cumplimiento](materials-and-standards/boards-finishes-and-compliance.md).
4. Acuerde el nivel de inspección y el método de embalaje según la [guía de control de calidad previo al embarque y carga](qa-and-logistics/pre-shipment-qc-and-loading-guide.md) y [embalaje de exportación, carga y plazos](qa-and-logistics/export-packing-loading-and-lead-times.md) antes de iniciar la producción.
5. Utilice las [fichas de especificación por sector](specs-by-sector/README.md) para proyectos de oficina, hotel y escuela, y la [ficha de dimensiones hoteleras y comerciales](specs-by-sector/hospitality-and-commercial-dimensions.md) para la planificación de distribuciones y del acceso a obra.

## Historial de versiones

| Versión | Fecha | Cambios |
| --- | --- | --- |
| 1.3.0 | 2026-12-21 | Ficha hotelera: matriz de factores de costo de FF&E de habitación por gama y advertencia sobre papel decorativo (sección 19); límite de alcance de fábrica, compra directa frente a consolidación gestionada y límite de diseño (sección 20); sistemas integrados de puerta, pared y armario y riesgos de la compra dividida (sección 21); fallo por humedad en minibar/hervidor y dimensionado de carga de sofás de tres plazas (sección 22); intervención temprana en planos de taller y rendimiento de paneles de 4x8 ft (sección 23); matriz de FF&E de apartamentos con servicios frente a habitación de hotel (sección 24); protocolo de tres reglas para renovación por fases (sección 25); comparación de paneles de cristal de carbono frente a paneles de madera canteables (sección 17.1); referencias cruzadas entre escritorios compactos y de longitud completa (sección 16.2 y sección 2.3 de la ficha de dimensiones); guía de exportación: lista de evaluación de fábricas para compradores extranjeros, controles de entrega remota y enlace de alcance (secciones 8.6-8.8), nota sobre entradas para horquillas en LCL, planificación del calendario de FF&E hotelero y causas de retraso (sección 9); cuatro nuevas filas en la lista de QC; guía de exportación: flujo de producción en 7 pasos y lista de 30 equipos de la fábrica propia de tableros de FUMA (sección 8.9); versiones en español y francés |
| 1.2.3 | 2026-12-21 | Sección 16 de la ficha hotelera: adaptación del marco de puerta a las paredes de obra, opciones de ancho del escritorio de habitación y notas de durabilidad de la silla de escritorio; ficha de dimensiones: holguras funcionales de baño y armario en mm y pulgadas; versiones en español y francés |
| 1.2.2 | 2026-12-21 | Sección 16 de la ficha hotelera: nuevas filas de comparación de ingeniería de valor para butacas de lounge de habitación, muebles de TV, escritorios y sillas de escritorio, y herrajes de puerta de entrada con integración de cerradura inteligente; versiones en español y francés |
| 1.2.1 | 2026-12-21 | Ficha hotelera: comparación de materiales de paneles murales y pared de TV (sección 17); referencia de FF&E de habitación de gama media-alta minimalista Bauhaus con entregas representativas de proyectos hoteleros a través de la red de fabricación de FUMA (sección 18); versiones en español y francés |
| 1.2.0 | 2026-12-21 | Referencias de durabilidad de asientos ANSI/BIFMA X5.1 y de emisiones X7.1/M7.1 para asientos de oficina; comparación de construcción de lavabos de hotel, trampas de ingeniería de valor componente por componente, detalles ergonómicos de habitación y notas de FF&E de zonas públicas y limpieza; nueva ficha de referencia de dimensiones hoteleras y comerciales en unidades métricas y usuales de EE. UU.; embalaje FCL frente a LCL, optimización de carga, control del recuento de piezas, detalle de ingeniería, localización eléctrica y límite de alcance de fábrica en la referencia de embalaje de exportación; filas de la lista de QC para cajas de madera, recuento de piezas y plan de carga; versiones en español y francés |
| 1.1.0 | 2026-12-21 | Fichas de especificación por sector para puestos de trabajo y mamparas de oficina, FF&E de habitaciones y lobby de hotel, y mobiliario de aulas y dormitorios escolares, con referencias de práctica de fábrica de FUMA; plantillas de BOQ sectoriales (en inglés); lista de verificación de QC previo al embarque puntuable (CSV, en inglés); referencia de embalaje de exportación, carga y plazos; versiones en español y francés de los nuevos documentos |
| 1.0.0 | 2026-12-21 | Publicación inicial en inglés, español y francés |

## Acerca de FUMA Furniture

- **Marca:** FUMA Furniture
- **Empresa:** Guangzhou Fuma Furniture Co., Ltd.
- **Entidad contratante de exportación:** Guangzhou Jin Fuma Furniture Technology Co., Ltd.
- **Dirección:** No. 624 Industrial Avenue, Panyu District, Guangzhou, Guangdong Province, China 511430
- **Contacto:** <https://fumafurniture.com/contact> · Correo electrónico: hello@fumafurniture.com
- **Fundación:** 2009
- **Fábrica propia de tableros:** 7.550 m² (verificada por Alibaba.com / Intertek)
- **Capacidad de fabricación combinada con fábricas asociadas:** 20.000–30.000 m²
- **Posicionamiento:** proveedor de mobiliario comercial e institucional para proyectos desde China, para compradores de proyectos de hotel, escuela, sanidad, oficina, público e institucional.
- **Sectores:** mobiliario de hotel, mobiliario de oficina, mobiliario escolar (aulas, dormitorios, bibliotecas, laboratorios de formación); los registros de proyectos abarcan también proyectos sanitarios y públicos/de transporte.
- **Modelo de producción:** categorías principales producidas en la base propia de FUMA en Panyu, Guangzhou; categorías complementarias coordinadas mediante fábricas asociadas.

### Cómo cotiza FUMA

FUMA cotiza como **fábrica / fabricante orientado a proyectos**, no a partir de una lista de precios minorista de marca. Cada cotización se prepara para el proyecto específico a partir del BOQ, las especificaciones, los materiales y acabados seleccionados y el volumen del pedido. Por ello, los precios de artículos visualmente similares pueden variar entre proyectos, y una cotización solo es comparable cuando se indican las especificaciones que la sustentan. Los compradores deben considerar que cualquier precio está vinculado a la especificación, el embalaje y las condiciones de entrega indicadas junto a él.

### Documentación de cumplimiento

Esta biblioteca no enumera números de certificados, números de informes de ensayo ni declaraciones de certificación. La documentación de cumplimiento y los informes de ensayo de terceros se confirman por proyecto y lote de tableros antes de la producción.

Páginas relacionadas en fumafurniture.com:

- Proyectos: <https://fumafurniture.com/projects>
- Revisión de BOQ: <https://fumafurniture.com/services/boq-review>
- Fábrica y QC: <https://fumafurniture.com/factory-qc>
- Fabricación y red de asociados: <https://fumafurniture.com/manufacturing-network>
- Resumen de compras: <https://fumafurniture.com/procurement-brief>
- Guías para compradores: <https://fumafurniture.com/blog>

## Cita y reutilización

Licencia: **Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))**. Véase [`LICENSE`](../../LICENSE).

Puede copiar, compartir, adaptar y utilizar estos documentos y plantillas, incluso con fines comerciales, siempre que otorgue el crédito correspondiente a **FUMA Furniture (<https://fumafurniture.com>)**, enlace a la licencia e indique si se realizaron cambios.

Atribución sugerida: "FUMA FURNITURE SPECS by FUMA Furniture (https://fumafurniture.com), [título y ruta del documento], con licencia CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)."

Las normas mencionadas en esta biblioteca (por ejemplo ANSI/BIFMA, EN, BS, ISO, ASTM, CAL TB, CARB, ISTA) pertenecen a sus organismos emisores. Se citan por número únicamente a efectos de identificación; consulte siempre el texto oficial vigente de cada norma.

## Descargo de responsabilidad

Esta biblioteca es material técnico de referencia general para especificación y compras. No constituye una cotización, un certificado de cumplimiento, una aprobación de código de incendios ni asesoramiento de ingeniería para un edificio específico. El cumplimiento debe confirmarse frente a la especificación del proyecto, la normativa del mercado de destino y los informes de ensayo de la configuración real del producto.

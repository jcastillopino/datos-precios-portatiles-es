# Precios de portátiles en España — Datos abiertos de Planeta Portátil

Conjunto de datos abiertos y agregados procedentes de los estudios publicados por [Planeta Portátil](https://planetaportatil.com/estudios) sobre el mercado de portátiles en España.

- **Versión de los datos:** `2026-12-01`
- **Autor:** Jorge Castillo ([Planeta Portátil](https://planetaportatil.com/sobre-nosotros))
- **Licencia:** [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es)
- **Fuente canónica:** https://planetaportatil.com/estudios
- **Estándar de metadatos:** Frictionless Data Package (`datapackage.json`) y Citation File Format (`CITATION.cff`)

## Archivos incluidos

| Archivo | Estudio | Cobertura | Filas |
| --- | --- | --- | ---: |
| `descuentos-black-friday-2026.csv` | [Black Friday 2026: cuánto bajan de verdad los portátiles](https://planetaportatil.com/estudios/descuentos-black-friday-2026) | 2026-11-03 a 2026-11-30 | 16 |
| `precio-portatiles-ram.csv` | [¿Están subiendo los portátiles por la RAM?](https://planetaportatil.com/estudios/precio-portatiles-ram) | 2026-04-01 a 2026-11-30 | 72 |

Además se incluyen:

- `datapackage.json`: esquema completo de columnas, tipos y metadatos en formato Frictionless Data Package.
- `CITATION.cff`: metadatos de cita académica en formato Citation File Format v1.2.0.
- `LICENSE`: condiciones de reutilización bajo licencia CC BY 4.0.

## Descripción de cada estudio y metodología

### `descuentos-black-friday-2026.csv` — Black Friday 2026: cuánto bajan de verdad los portátiles

Cifras agregadas por edición y tramo de precio que comparan el descuento anunciado con la rebaja real frente al precio habitual en portátiles en España, sin identificar tiendas.

- Página del estudio: https://planetaportatil.com/estudios/descuentos-black-friday-2026
- Ediciones incluidas: 4 · Cobertura temporal: 2026-11-03 a 2026-11-30

**Resumen metodológico:**

- Cada oferta representa un portátil en una tienda concreta, registrada a diario a partir de los precios públicos de catálogo.
- El descuento anunciado mide la diferencia entre el precio tachado mostrado por la tienda y el precio del día.
- La rebaja real compara el precio del día con el precio habitual de la misma oferta antes de las rebajas.
- Las cifras son estrictamente agregadas por edición y tramo de precio, sin identificar ni nombrar ninguna tienda.

### `precio-portatiles-ram.csv` — ¿Están subiendo los portátiles por la RAM?

Serie mensual agregada por edición, segmento (resto de marcas y Mac) y configuración de memoria RAM y almacenamiento, con mediana disponible e índice encadenado del mismo portátil.

- Página del estudio: https://planetaportatil.com/estudios/precio-portatiles-ram
- Ediciones incluidas: 1 · Cobertura temporal: 2026-04-01 a 2026-11-30

**Resumen metodológico:**

- Sigo mes a mes el precio de cada portátil con una de las configuraciones más habituales de memoria y almacenamiento, siempre con el precio más bajo que había cada día entre las tiendas.
- Compruebo el mismo portátil consigo mismo, no la media de lo que hay a la venta cada mes, porque esa media sube o baja simplemente por los modelos que entran y salen del catálogo.
- Encadeno los cambios de un mes al siguiente solo entre portátiles que tenían precio en los dos meses, y aparte miro los que ya estaban a la venta al principio y siguen hoy.
- Los Mac van aparte, porque Apple fija sus precios de otra manera.
- La semana del Black Friday no entra en los meses: se mide aparte frente al resto de su mes, para que las ofertas puntuales no se confundan con una bajada de precios.
- Solo publico las configuraciones y los meses con portátiles suficientes. Es el precio que pide la tienda, no el del componente suelto.

### Alcance y límites comunes

- Todos los ficheros contienen exclusivamente cifras agregadas, sin identificar ni nombrar ninguna tienda concreta.
- Los precios reflejan lo que piden las tiendas por portátiles completos en España a partir del seguimiento diario de catálogos públicos.
- Puedes consultar la explicación metodológica general en https://planetaportatil.com/metodologia.

## Cómo citar este conjunto de datos

Puedes reutilizar, analizar y redistribuir estos datos libremente (incluso con fines comerciales) bajo licencia **CC BY 4.0**, citando la fuente con un enlace a `https://planetaportatil.com/estudios`.

**Cita sugerida:**

> Castillo, Jorge (2026). *Precios de portátiles en España — Datos abiertos de Planeta Portátil* (versión 2026-12-01) [Conjunto de datos]. Planeta Portátil. https://planetaportatil.com/estudios

**BibTeX:**

```bibtex
@dataset{castillo_2026_planeta_portatil_precios,
  author    = {Castillo, Jorge},
  title     = {Precios de portátiles en España — Datos abiertos de Planeta Portátil},
  year      = {2026},
  version   = {2026-12-01},
  publisher = {Planeta Portátil},
  url       = {https://planetaportatil.com/estudios},
  license   = {CC-BY-4.0}
}
```

También puedes usar directamente el archivo [`CITATION.cff`](./CITATION.cff).

## Transparencia y financiación

Planeta Portátil es un proyecto personal de Jorge Castillo que se financia mediante comisiones de afiliación ([cómo funciona](https://planetaportatil.com/legal/afiliacion)). Los estudios solo siguen tiendas con acuerdo de afiliación y publican únicamente datos agregados, sin nombrar tiendas y sin enlaces de afiliado en este paquete de datos.

---

## English summary

Open aggregated datasets from [Planeta Portátil](https://planetaportatil.com/estudios) tracking laptop prices and real vs. advertised discounts in Spain. Released under **CC BY 4.0** for researchers, journalists, students, and data analysts (ready for GitHub, Kaggle, and Zenodo).

### Included datasets

- **`descuentos-black-friday-2026.csv`** ([Black Friday 2026: real vs. advertised laptop discounts in Spain](https://planetaportatil.com/estudios/descuentos-black-friday-2026)): Aggregated figures by campaign edition and price band comparing advertised discounts against real price drops relative to pre-campaign usual prices in Spain, with no retailer names. (2026-11-03 to 2026-11-30, 16 rows).
- **`precio-portatiles-ram.csv`** ([Are laptop prices rising due to RAM costs in Spain?](https://planetaportatil.com/estudios/precio-portatiles-ram)): Monthly aggregated series by edition, segment (general brands and Mac), and RAM/SSD configuration, including available median prices and a same-laptop chained price index. (2026-04-01 to 2026-11-30, 72 rows).

### Methodology and scope

- Daily catalogue prices are aggregated qualitatively without naming individual retailers and without disclosing private calculation parameters.
- The RAM price series tracks identical laptops month over month to separate genuine price movements from catalogue turnover, keeping Apple Mac models separate and excluding Black Friday week from monthly figures.
- The Black Friday series compares advertised strike-through discounts against real price drops relative to pre-campaign usual prices across editions and price bands.
- Full Spanish methodology and live studies: https://planetaportatil.com/estudios and https://planetaportatil.com/metodologia.

### Citation and funding disclosure

- **License:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Please cite Jorge Castillo / Planeta Portátil with a link to https://planetaportatil.com/estudios (see `CITATION.cff`).
- **Funding transparency:** Planeta Portátil is an independent personal project funded through affiliate commissions (https://planetaportatil.com/legal/afiliacion). Data covers tracked partner retailers in aggregate only, with no retailer names and no affiliate links in this dataset.

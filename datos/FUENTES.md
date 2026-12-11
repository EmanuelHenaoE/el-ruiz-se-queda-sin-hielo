# Fuentes de datos

Todos los archivos de esta carpeta vienen de fuentes oficiales o de reanálisis científicos de uso estándar. No hay datos inventados ni modificados a mano: el cuaderno `proyecto.ipynb` los lee tal como se descargaron. Si un archivo falta, el cuaderno intenta descargarlo de nuevo desde la URL oficial indicada abajo.

Fecha de descarga: 27 de noviembre de 2026 (salvo que se indique otra).

## Glaciares

| Archivo | Contenido | Fuente | URL | Observaciones |
|---|---|---|---|---|
| `D_area_cambio_cobertura_glacial.xlsx` | Área glaciar (km²) de los 6 nevados de Colombia, mediados del siglo XIX – 2024 | **IDEAM**, *Colombia. Área y Cambio de Cobertura Glaciar. Mediados del Siglo XIX – 2024* (actualizado 3-jul-2025). Operación estadística certificada por el DANE. | https://ideam.gov.co/nuestra-entidad/ecosistemas-e-informacion-ambiental/glaciares/nevado-del-ruiz | El dato del siglo XIX lo tomamos como 1850 y no entra en los modelos. |

Notas del IDEAM sobre este archivo: los datos hasta 1997 provienen de estudios del IGAC y del convenio IDEAM–Universidad Nacional; desde 2001 se obtienen de imágenes satelitales (Landsat, ASTER, SPOT, RapidEye, PlanetScope, Sentinel). El área incluye todos los fragmentos de glaciar, incluido el hielo muerto. El dato de "mediados del siglo XIX" se estimó a partir de morrenas; en el análisis lo ubicamos en 1850 (aproximado).

## Clima local (Nevado del Ruiz, 4,892° N, 75,324° O)

| Archivo | Contenido | Fuente | URL | Observaciones |
|---|---|---|---|---|
| `descargaDhimePrecipitación.csv` | Precipitación media mensual, horaria, estación automática **Las Brisas** (código 0026155150, 4.133 m, Villamaría, Caldas) | **IDEAM**, *Datos Hidrometeorológicos Crudos – Red de Estaciones IDEAM: Temperatura*, en datos.gov.co | (http://dhime.ideam.gov.co/atencionciudadano/) | Datos preliminares. Faltan 68 de 534 meses y casi no hay datos desde abril de 2023. |
| `descargaDhimeTemperatura.csv` | Temperatura media mensual, horaria, estación automática **Las Brisas** (código 0026155150, 4.133 m, Villamaría, Caldas) | **IDEAM**, *Datos Hidrometeorológicos Crudos – Red de Estaciones IDEAM: Temperatura*, en datos.gov.co | (http://dhime.ideam.gov.co/atencionciudadano/) | Datos preliminares. Faltan 57 de 533 meses, entre ellos todo 2010. |



## Clima global

| Archivo | Contenido | Fuente | URL | Observaciones |
|---|---|---|---|---|
| `noaa_cpc_oni.txt` | Índice Oceánico El Niño (ONI), trimestral móvil, 1950–2026 | **NOAA Climate Prediction Center** | [cpc.ncep.noaa.gov](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt) | Los valores coinciden con la tabla de la NOAA (versión 6): https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/oni/v6/ |

## Referencias usadas en la interpretación (no son archivos de datos)

- IDEAM — informes del estado de los glaciares colombianos (pérdida de área, extinción del glaciar Conejeras en 2024, efecto de la ceniza y de El Niño en el balance de masa).
- Servicio Geológico Colombiano — boletines de actividad del Volcán Nevado del Ruiz (ciclo eruptivo desde mayo de 2012; alerta naranja del 31-mar al 27-jun de 2023).

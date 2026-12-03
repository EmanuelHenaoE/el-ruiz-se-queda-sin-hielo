# Fuentes de datos

Todos los archivos de esta carpeta vienen de fuentes oficiales o de reanálisis científicos de uso estándar. No hay datos inventados ni modificados a mano: el cuaderno `proyecto.ipynb` los lee tal como se descargaron. Si un archivo falta, el cuaderno intenta descargarlo de nuevo desde la URL oficial indicada abajo.

Fecha de descarga: 27 de noviembre de 2026 (salvo que se indique otra).

## Glaciares

| Archivo | Contenido | Fuente |
|---|---|---|
| `ideam_area_cambio_cobertura_glaciar.xlsx` | Área glaciar (km²) de los 6 nevados de Colombia, mediados del siglo XIX – 2024 | **IDEAM**, *Colombia. Área y Cambio de Cobertura Glaciar. Mediados del Siglo XIX – 2024* (actualizado 3-jul-2025). Operación estadística certificada por el DANE. |

Notas del IDEAM sobre este archivo: los datos hasta 1997 provienen de estudios del IGAC y del convenio IDEAM–Universidad Nacional; desde 2001 se obtienen de imágenes satelitales (Landsat, ASTER, SPOT, RapidEye, PlanetScope, Sentinel). El área incluye todos los fragmentos de glaciar, incluido el hielo muerto. El dato de "mediados del siglo XIX" se estimó a partir de morrenas; en el análisis lo ubicamos en 1850 (aproximado).

## Clima local (Nevado del Ruiz, 4,892° N, 75,324° O)

| Archivo | Contenido | Fuente | URL |
|---|---|---|---|
| `era5_ruiz_diario_4900m.csv` | Temperatura media/máx/mín, precipitación, radiación solar, humedad relativa y nubosidad diarias, 1950–2025, ajustadas a 4.900 m | **ERA5** (ECMWF / Copernicus Climate Change Service), servido por la API histórica de Open-Meteo | [archive-api.open-meteo.com](https://archive-api.open-meteo.com/v1/archive?latitude=4.892&longitude=-75.324&elevation=4900&start_date=1950-01-01&end_date=2025-10-31&daily=temperature_2m_mean,temperature_2m_max,temperature_2m_min,precipitation_sum,shortwave_radiation_sum,relative_humidity_2m_mean,cloud_cover_mean&models=era5&timezone=America%2FBogota&format=csv) |
| `era5land_ruiz_diario_4900m.csv` | Temperatura y precipitación diarias, 1950–2025 (ERA5-Land, celda de ~9 km). Solo como comparación; su precipitación viene vacía en este punto | **ERA5-Land** (ECMWF / Copernicus) vía Open-Meteo | misma API con `models=era5_land` |
| `nasa_power_ruiz_mensual.csv` | Temperatura, precipitación corregida, radiación, humedad y nubosidad mensual, 1981–2024 | **NASA POWER** (reanálisis MERRA-2 y satélite CERES), NASA Langley | [power.larc.nasa.gov](https://power.larc.nasa.gov/api/temporal/monthly/point?parameters=T2M,PRECTOTCORR,ALLSKY_SFC_SW_DWN,RH2M,CLOUD_AMT&community=AG&longitude=-75.324&latitude=4.892&start=1981&end=2024&format=CSV) |
| `ideam_lasbrisas_temp_horaria.csv` | Temperatura del aire a 2 m, horaria, estación automática **Las Brisas** (código 0026155150, 4.133 m, Villamaría, Caldas) | **IDEAM**, *Datos Hidrometeorológicos Crudos – Red de Estaciones IDEAM: Temperatura*, en datos.gov.co | [datos.gov.co/resource/sbwg-7ju4](https://www.datos.gov.co/resource/sbwg-7ju4.csv?codigoestacion=0026155150) |

Advertencias:
- ERA5 tiene celdas de ~28 km. El valor absoluto de precipitación en una cumbre no es exacto; por eso analizamos anomalías y tendencias. Antes de 1979 (sin satélites) ERA5 es menos confiable en esta zona.
- La estación Las Brisas solo tiene en datos.gov.co el registro automático reciente, con vacíos. La serie convencional desde 1981 está en el portal DHIME del IDEAM (descarga manual).

## Clima global

| Archivo | Contenido | Fuente | URL |
|---|---|---|---|
| `noaa_temp_global_anomalia.csv` | Anomalía anual de temperatura global tierra + océano respecto a 1901–2000, 1850–2025 | **NOAA NCEI**, *Climate at a Glance* (NOAAGlobalTemp) | [ncei.noaa.gov](https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/global/time-series/globe/land_ocean/12/12/1850-2025/data.csv) |
| `noaa_co2_mlo_anual.csv` | CO₂ atmosférico medio anual (ppm), Mauna Loa, 1959–2025 | **NOAA Global Monitoring Laboratory** (datos 1958–1974 de C. D. Keeling, Scripps) | [gml.noaa.gov](https://gml.noaa.gov/webdata/ccgg/trends/co2/co2_annmean_mlo.csv) |
| `noaa_cpc_oni.txt` | Índice Oceánico El Niño (ONI), trimestral móvil, 1950–2026 | **NOAA Climate Prediction Center** | [cpc.ncep.noaa.gov](https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt) |

## Referencias usadas en la interpretación (no son archivos de datos)

- IDEAM — informes del estado de los glaciares colombianos (pérdida de área, extinción del glaciar Conejeras en 2024, efecto de la ceniza y de El Niño en el balance de masa).
- Servicio Geológico Colombiano — boletines de actividad del Volcán Nevado del Ruiz (ciclo eruptivo desde mayo de 2012; alerta naranja del 31-mar al 27-jun de 2023).
- IPCC AR6, Grupo de Trabajo I, Resumen para responsables de políticas (2021) — escenarios de calentamiento futuro (SSP).

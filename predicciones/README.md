# Predicciones: ¿cuándo podría desaparecer el glaciar del Ruiz?

Este resumen recoge la Parte 3 de [`proyecto.ipynb`](../proyecto.ipynb). Todas las cifras salen de ese cuaderno y se pueden reproducir ejecutándolo.

**Punto de partida:** 7,17 km² en 2024 (IDEAM). Usamos **1 km²** como umbral de "glaciar prácticamente extinto".

## Camino A — Extrapolación estadística del área (2010–2024)

No usa datos de clima: supone que la tendencia reciente continúa.

| Modelo | Supuesto | Área en 2050 | Año < 1 km² |
|---|---|---|---|
| Lineal | Pierde siempre los mismos km² por año (≈ 0,23 km²/año) | 1,32 km² | **2052** |
| Exponencial | Pierde siempre el mismo porcentaje (≈ 2,6 %/año) | 3,71 km² | ≈ 2100 |
| Cuadrática | La pérdida sigue acelerándose | 0 km² | **2043** |

## Camino B — Escenarios climáticos del IPCC

La cadena es: calentamiento global (escenario IPCC AR6) → × 2,0 (amplificación medida en el Ruiz, 1979–2024) → temperatura local → área (−6,7 km² por cada °C de temperatura media de los 10 años previos). Con 2.000 simulaciones Monte Carlo se propaga el error estadístico de la amplificación y de la sensibilidad del área.

| Escenario IPCC | Calentamiento global 2081–2100 | Año < 1 km² (mediana) | Rango 5–95 % |
|---|---|---|---|
| SSP1-2.6 (emisiones bajas) | 1,8 °C | 2046 | 2037 – 2090 |
| SSP2-4.5 (intermedio) | 2,7 °C | 2040 | 2036 – 2048 |
| SSP5-8.5 (emisiones muy altas) | 4,4 °C | 2036 | 2034 – 2041 |

### Isoterma de 0 °C frente a la cumbre (5.321 m)

| Escenario | Isoterma en 2050 | Isoterma en 2100 | ¿Supera la cumbre? |
|---|---|---|---|
| SSP1-2.6 | 5.074 m | 5.106 m | No antes de 2100 |
| SSP2-4.5 | 5.164 m | 5.382 m | ≈ 2079 |
| SSP5-8.5 | 5.284 m | 5.904 m | ≈ 2053 |

Cuando la isoterma supera la cumbre, el volcán ya no tiene zona de acumulación y no puede mantener hielo permanente.

## Conclusión

- Los dos caminos coinciden en el orden de magnitud: el glaciar bajaría de 1 km² **entre ≈ 2040 y 2055**.
- El camino B es probablemente un **límite temprano**, porque supone que el área sigue respondiendo a la temperatura al mismo ritmo aunque el hielo ya esté solo en la cima. El modelo exponencial es un **límite tardío**.
- Hasta 2050 los escenarios se parecen. Lo que emitamos decide el largo plazo: con SSP1-2.6 podría sobrevivir un pequeño remanente en la cima; con SSP5-8.5 desaparece toda condición glaciar hacia mediados de siglo.
- Hay un El Niño fuerte en curso en 2026 (ONI +2,5, NOAA), así que el próximo dato del IDEAM probablemente mostrará una pérdida alta.

## Limitaciones

- Pocos datos: 11 mediciones de área desde 1975 y solo 9 desde 2010.
- Relaciones lineales simples; no hay física del hielo, topografía ni efecto de la ceniza volcánica.
- Los escenarios del IPCC son promedios globales; aplicamos una amplificación local constante.
- Una erupción grande podría cambiar el panorama de golpe, en cualquier dirección.

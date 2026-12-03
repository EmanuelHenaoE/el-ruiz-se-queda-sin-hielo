# Bitácora de decisiones

Registro de las decisiones metodológicas del proyecto: qué decidimos, por qué y qué alternativas descartamos.

## Datos

**1. Fuente del área glaciar: IDEAM.**
Es la operación estadística oficial (certificada por el DANE) y cubre los 6 nevados desde mediados del siglo XIX. El dato de "mediados del siglo XIX" lo ubicamos en 1850 para poder graficarlo, sabiendo que es aproximado. Entre ese dato y 1959 no hay mediciones; lo mostramos punteado.

**2. Clima local con reanálisis ERA5, y no solo con estaciones.**
- *Problema:* en datos.gov.co el IDEAM solo publica el registro automático reciente de la estación Las Brisas (meses dispersos entre 2019 y 2026). Las series largas convencionales están en el portal DHIME, que no permite descarga automática.
- *Decisión:* usar ERA5 (ECMWF/Copernicus), el reanálisis estándar en climatología, con datos diarios desde 1950 y ajustado a 4.900 m.
- *Validación:* comparamos ERA5 con Las Brisas (17 meses con al menos 20 días de datos). La diferencia media (4,9 °C) equivale a un gradiente de 6,3 °C/km, muy cerca del valor típico de 6,5 °C/km, y las series se correlacionan (r = 0,74).
- *Pendiente sugerido:* descargar manualmente de DHIME la serie de Las Brisas desde 1981 para una validación más larga.

**3. Segunda fuente independiente: NASA POWER.**
Para no depender de un solo reanálisis. Coincide con ERA5 en el calentamiento, la baja de humedad y la baja de nubosidad.

**4. ERA5-Land descartado como fuente principal.**
Da temperaturas ≈ 2,4 °C más altas que lo que implica la estación (ERA5 cuadra con el gradiente) y su precipitación viene vacía en este punto. Lo dejamos en `datos/` solo como referencia.

**5. Las tendencias de ERA5 se calculan desde 1979.**
Antes de la era satelital ERA5 tiene saltos poco realistas en esta zona (por ejemplo, 1957–1958). Las gráficas muestran el periodo previo sombreado.

**6. La precipitación se analiza como anomalía y tendencia, no en valor absoluto.**
Las celdas de los reanálisis (28–60 km) no representan bien la lluvia en una cumbre. Además, ERA5 y NASA POWER discrepan: NASA POWER muestra un salto brusco hacia el año 2000 que parece un cambio en los datos de entrada del modelo. Por eso concluimos que la precipitación es "no concluyente".

**7. Los datos se guardan en el repositorio y además tienen URL oficial.**
El cuaderno busca primero en `datos/` local, luego en GitHub y por último en la fuente oficial. Así es reproducible aunque una fuente cambie, y siempre se sabe de dónde salió cada número. No se usan claves de API.

## Análisis

**8. Tasa relativa (% por año) además de km² por año.**
Un glaciar pequeño no puede perder muchos km² aunque esté desapareciendo. La tasa relativa muestra que la pérdida se acelera.

**9. Relación área–temperatura con 10 años de retraso.**
Los glaciares responden al clima con retraso. Usamos la temperatura media de los 10 años previos a cada medición (r = −0,87, desde 1975).

**10. El Niño se analiza sobre la temperatura sin tendencia.**
Así separamos la variabilidad año a año (El Niño) de la tendencia de largo plazo (calentamiento). Clasificamos los años por el ONI medio anual (±0,5).

**11. No usamos los intervalos de área para medir el efecto de El Niño.**
Probamos correlacionar la tasa de pérdida de cada intervalo con el ONI medio, pero con tan pocos intervalos y fechas de imagen variables el resultado no era robusto. Preferimos apoyarnos en la temperatura y en los balances de masa que reporta el IDEAM.

**12. Efecto volcánico estimado contra el ritmo previo a 1985.**
Prolongamos la tendencia 1959–1985 y medimos cuánto se desvió el área en 1990 (≈ 4 km² menos). No lo atribuimos todo a la erupción: el IDEAM estima ≈ 10 % fundido directamente.

## Proyecciones

**13. Dos caminos independientes en vez de uno.**
Uno estadístico (tendencia del área) y uno climático (escenarios IPCC). Si coinciden, la conclusión es más sólida; si no, el rango muestra la incertidumbre real.

**14. Umbral de 1 km² para "prácticamente extinto".**
Varios modelos nunca llegan exactamente a cero. Santa Isabel, con 0,16 km², ya perdió su glaciar de monitoreo.

**15. Escenarios IPCC AR6: SSP1-2.6, SSP2-4.5 y SSP5-8.5.**
Cubren el rango de emisiones bajas, intermedias y muy altas. Usamos los valores centrales de la tabla SPM.1 (2021–2040, 2041–2060, 2081–2100) interpolados año a año.

**16. Monte Carlo para la incertidumbre.**
2.000 simulaciones variando la amplificación local (2,0 ± 0,14) y la sensibilidad del área (−6,7 ± 1,2 km²/°C) según su error estadístico.

**17. El camino B se interpreta como límite temprano.**
Supone una respuesta lineal del área a la temperatura incluso cuando el hielo queda solo en la cima, donde la pérdida en km² tiende a frenarse.

## Presentación

**18. Nunca dos escalas en un mismo eje.**
Variables con unidades distintas van en paneles separados.

**19. Colores fijos por nevado.**
Cada nevado conserva su color en todas las gráficas (el Ruiz siempre en azul).

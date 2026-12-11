# Bitácora de decisiones

Fenómeno: El Ruiz se queda sin hielo. Equipo: Juan Pablo Montoya Rivera, Emanuel Henao Echeverry y Juan Sebastián Yépez.


## 1. La pregunta del proyecto

Alternativas: la pregunta de partida del enunciado (a qué ritmo pierde área el glaciar y cuándo desaparecería), o preguntas que se respondieran con un extremo o con el cruce de un umbral.
Decisión: la pregunta descriptiva "¿Cómo ha evolucionado el área glaciar del Nevado del Ruiz entre 1959 y 2024 y qué comportamientos se observan al compararla con los registros de temperatura y precipitación?".
Razón: con los datos que hay (14 áreas con año exacto y un clima con muchos huecos) podemos describir cómo cambió el área y comparar comportamientos, pero no decir con seguridad cuándo desaparecería.

## 2. Fuente de los datos del área

Alternativas: copiar a mano las tablas del PDF del informe 2024 del IDEAM; usar la serie anual de MapBiomas; usar áreas calculadas con imágenes Landsat de un artículo.
Decisión: el Excel del IDEAM, hoja del Nevado del Ruiz.
Razón: es la fuente oficial, trae años exactos y es una sola fuente, así que no mezclamos datos calculados con métodos distintos.

## 3. El dato de "mediados del siglo XIX"

Alternativas: dejarlo fuera de la base porque no tiene año exacto, o ponerle un año aproximado.
Decisión: usar 1850 y marcarlo como aproximado en la columna `anio_aproximado`.
Razón: es un dato histórico importante y el mismo IDEAM usa 1850 como referencia en su Excel. Como se estimó por las huellas del hielo en el terreno y no con satélite, no lo usamos en los modelos y lo dejamos para comparar.

## 4. Años que entran en los modelos

Alternativas: ajustar los modelos con todos los datos desde 1850, o solo con 1959 a 2024.
Decisión: ajustar solo con 1959 a 2024 (14 datos) y usar t = año − 1959.
Razón: es el periodo de la pregunta y el dato de 1850 es aproximado y está a 109 años del siguiente. Además, así el dato de 1850 sirve para revisar el modelo. Propuesta con ayuda de la IA al revisar el cuaderno.

## 5. Datos de clima: DHIME en lugar de ERA5

Alternativas: la temperatura y la lluvia estimadas de ERA5 (vía Open-Meteo), NASA POWER, CO₂ y temperatura global de la NOAA, o la estación Las Brisas por datos.gov.co.
Decisión: usar la temperatura y la lluvia mensuales de la estación Las Brisas bajadas de DHIME y no usar ERA5.
Razón: DHIME trae mediciones de una estación del IDEAM en el Nevado del Ruiz, mientras que ERA5 es una estimación de un modelo ajustada a una altura. Se toma la estación Las Brisas ya que es la estación mas cercana al glacial y además con mayor cantidad de datos.

## 6. Conservar el índice ONI

Alternativas: no usar ningún dato de El Niño.
Decisión: conservar `noaa_cpc_oni.txt`.
Razón: el equipo lo consideró muy importante para el proyecto. Con la estación vimos que en años de El Niño la lluvia tiende a ser menor.

## 7. Cómo sacar un valor por año del clima

Alternativas: rellenar los meses que faltan, exigir los 12 meses, o exigir al menos 10; para la lluvia, sumar el año o sacar el promedio mensual.
Decisión: no rellenar nada, usar solo años con al menos 10 meses, y usar el promedio mensual (mm por mes) para la lluvia.
Razón: rellenar sería inventar datos, exigir 12 meses dejaba muy pocos años, y la suma de la lluvia queda más baja de lo real cuando faltan meses. El 10 es una decisión nuestra y no tiene una razón técnica. Propuesta con ayuda de la IA.

## 8. No ajustar un modelo entre el área y el clima

Alternativas: ajustar una recta o una función del área contra la temperatura y la lluvia, o solo comparar las gráficas y las tasas por periodos.
Decisión: solo comparar por periodos y en gráficas separadas, sin modelo entre ellas.
Razón: solo 9 años con área tienen clima, la estación está unos 630 m por debajo del hielo, los datos son preliminares y tanto el área como la temperatura cambian con el tiempo, así que cualquier relación sería poco confiable. El equipo pidió no forzar relaciones entre las variables.

## 9. Familia de funciones para el área

Alternativas: lineal, exponencial, y otras del curso (polinómica, logarítmica, logística).
Decisión: probar la lineal y la exponencial y elegir la lineal. Descartada: la exponencial.
Razón: el error promedio fue de 0,64 km² contra 1,00 km². Además la recta, ajustada con datos de 1959 a 2024, da 47,8 km² para 1850 (el dato es 47,5) y la exponencial da unos 138 km². Las dos tienen dos parámetros, así que el error no favorece a la lineal por tener más. Pasa que la recta llega a 0 hacia 2055 y no tiene sentido después, por eso solo la usamos entre 1959 y 2024. Elegida con los resultados del cuaderno.

## 10. Punto de interés para la derivada

Alternativas: 2024 (el último dato) u otro año.
Decisión: a = 2020.
Razón: tiene mediciones a los dos lados (2019 y 2021), así que se puede comparar con las tasas por diferencias sin salirse de los datos. Propuesta con ayuda de la IA.

## 11. Cómo responder la pregunta con cálculo

Alternativas: buscar un extremo, un punto de inflexión o el cruce de un umbral.
Decisión: responder con la derivada del modelo, las tasas de cambio por tramos y la comparación con el clima.
Razón: la pregunta es descriptiva, y un extremo, un punto de inflexión o un umbral habría que inventarlo porque la recta no los tiene.

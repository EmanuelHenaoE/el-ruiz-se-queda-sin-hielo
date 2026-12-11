# ❄️ El Ruiz se queda sin hielo

Proyecto final de Cálculo Diferencial 2026-II, Universidad Nacional de Colombia, sede Manizales.

Equipo: Juan Pablo Montoya Rivera, Emanuel Henao Echeverry y Juan Sebastián Yépez.
Profesor: Carlos Manuel Orrego Franco. Monitor: Juan Miguel Galeano.

Análisis del deshielo del glaciar del **Volcán Nevado del Ruiz** (Caldas / Tolima, Colombia) con datos oficiales: qué está pasando, por qué y qué podemos esperar.

El análisis completo, con todas las gráficas y su explicación, está en el cuaderno [`proyecto.ipynb`](proyecto.ipynb).

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EmanuelHenaoE/el-ruiz-se-queda-sin-hielo/blob/main/proyecto.ipynb)

## Pregunta

¿Cómo ha evolucionado el área glaciar del Nevado del Ruiz entre 1959 y 2024 y qué comportamientos se observan al compararla con los registros de temperatura y precipitación?

## De qué trata

Estudiamos cómo cambió con los años el área del hielo del Nevado del Ruiz y qué tan rápido la perdió. Le ajustamos dos familias de funciones (lineal y exponencial), elegimos una, calculamos su derivada y comparamos las tasas de cambio con las que salen directamente de los datos. Después miramos la temperatura y la lluvia de una estación del IDEAM en el Ruiz y el índice de El Niño, solo para comparar comportamientos. No ajustamos ningún modelo entre el área y el clima y no afirmamos que uno cause al otro.

## Estructura del repositorio

```
├── proyecto.ipynb            # Cuaderno principal (Colab): datos, causas, proyecciones y soluciones
├── datos/                    # Datos usados, tal como se descargaron de las fuentes oficiales
│   └── FUENTES.md            # Origen, URL y advertencias de cada archivo
├── predicciones/
│   └── README.md             # Resumen de las proyecciones y su método
├── bitacora_decisiones.md    # Decisiones metodológicas y por qué se tomaron
└── bitacoras_ia/             # Registro del uso de IA de cada integrante
```

## Datos

Todos los datos son oficiales o vienen de reanálisis científicos estándar. El detalle está en [`datos/FUENTES.md`](datos/FUENTES.md).

- **IDEAM:** área y cambio de cobertura glaciar, mediados del siglo XIX – 2024; temperatura media mensual de la estación Las Brisas (4.133 m), precipitación media mensual de la estación Las Brisas (4.133 m).
- **NOAA:** índice El Niño ONI (CPC).

## Resultados principales

- El área pasó de 21,0 km² en 1959 a 7,17 km² en 2024: perdió unos 13,8 km², cerca de dos tercios.
- La recta que mejor sigue los datos pierde unos 0,23 km² por año (error promedio de 0,64 km²). La exponencial tuvo un error de 1,00 km².
- La pérdida no fue pareja: unos 0,09 km²/año hasta 1985, 0,58 entre 1985 y 1997, 0,11 entre 1997 y 2010 y 0,23 desde 2010.
- En la estación Las Brisas la temperatura media sube poco (unos 0,012 °C por año) y la lluvia no muestra tendencia. En años de El Niño la lluvia tiende a ser menor.
- No se ve una relación clara entre el ritmo de pérdida de área y la temperatura o la lluvia de la estación.

## Limitaciones

- El dato de 1850 es aproximado y viene de otro tipo de medición.
- Los datos de DHIME son preliminares y tienen huecos grandes. Solo 9 años con área medida tienen temperatura y 9 tienen lluvia.
- La estación no está sobre el glaciar.
- El modelo lineal da áreas negativas desde 2055, así que solo lo usamos entre 1959 y 2024.

## Uso de IA

Usamos IA como apoyo para buscar y revisar las fuentes, escribir partes del código y organizar el cuaderno. Las partes más avanzadas del código llevan el comentario `# Con ayuda:`. El detalle de cada integrante está en `bitacoras_ia/`.

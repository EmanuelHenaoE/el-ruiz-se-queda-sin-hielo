# ❄️ El Ruiz se queda sin hielo

Análisis del deshielo del glaciar del **Volcán Nevado del Ruiz** (Caldas / Tolima, Colombia) con datos oficiales: qué está pasando, por qué y qué podemos esperar.

El análisis completo, con todas las gráficas y su explicación, está en el cuaderno [`proyecto.ipynb`](proyecto.ipynb).

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EmanuelHenaoE/el-ruiz-se-queda-sin-hielo/blob/main/proyecto.ipynb)

## Resultados principales

| Pregunta | Respuesta corta |
|---|---|
| **¿Qué está pasando?** | El glaciar pasó de ≈ 47,5 km² (mediados del siglo XIX) a **7,17 km² en 2024**: perdió el **85 %**. Desde 2010 pierde entre 2 % y 4 % de su área por año, cada vez más rápido. |
| **¿Por qué?** | Principalmente por el **aumento de la temperatura**: +0,4 °C por década a 4.900 m desde 1979, y la isoterma de 0 °C subió ≈ 160 m. El Ruiz se calienta ≈ **2 veces más rápido que el promedio global**. Menos nubes y humedad lo agravan, **El Niño** da empujones periódicos y la **erupción de 1985** causó una pérdida brusca, pero el volcán no explica la tendencia. |
| **¿Qué pasará?** | Dos métodos independientes coinciden: el glaciar bajaría de 1 km² **entre ≈ 2040 y 2055**. Las emisiones futuras deciden si a finales de siglo queda algún hielo en la cima. |
| **¿Qué hacer?** | Mitigar emisiones (la causa), evitar quemas y regular el turismo en el PNN Los Nevados (factores locales) y adaptarse, con el **páramo** como pieza central para el agua de la región. |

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

- **IDEAM:** área y cambio de cobertura glaciar, mediados del siglo XIX – 2024; temperatura horaria de la estación Las Brisas (4.133 m).
- **ERA5** (ECMWF / Copernicus): clima diario en el Ruiz, 1950–2025.
- **NASA POWER** (MERRA-2 / CERES): clima mensual, 1981–2024.
- **NOAA:** temperatura global (NCEI), CO₂ de Mauna Loa (GML), índice El Niño ONI (CPC).
- **Servicio Geológico Colombiano** e **IPCC AR6**: contexto volcánico y escenarios de calentamiento.

## Cómo ejecutarlo

1. Abre el cuaderno con el botón **Abrir en Colab** de arriba.
2. *Entorno de ejecución → Ejecutar todas*.

No hace falta subir nada: el cuaderno descarga cada archivo desde la carpeta `datos/` de este repositorio y, si no lo encuentra, desde su fuente oficial. No se usan claves de API.

Librerías: `numpy`, `pandas`, `matplotlib`, `scipy`, `openpyxl` (todas vienen instaladas en Colab).

## Limitaciones

- Las series largas de estaciones del IDEAM no son de descarga automática, por eso el clima local viene de reanálisis (validados contra la estación Las Brisas, que solo tiene 17 meses públicos con datos suficientes).
- Las proyecciones son modelos estadísticos sencillos: dan rangos, no fechas exactas. No simulan la física del hielo ni el efecto de la ceniza.

## Equipo

Emanuel Henao · Juan Pablo Montoya · Juan Sebastián Yepez — Universidad Nacional de Colombia.

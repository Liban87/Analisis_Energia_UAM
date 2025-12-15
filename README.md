# Analisis_Datos — Cuadernos de análisis (Proyecto Gestión Energética UAM)

Este directorio contiene dos cuadernos Jupyter principales para el análisis de consumos eléctricos y la preparación de datos de ocupación/reservas de espacios.

## 1) Analisis_Consumos_UAM.ipynb (FUNCIONA)
Objetivo: integrar y estandarizar los reportes horarios (2018–2025) del medidor principal, construir una serie temporal horaria con zona horaria `America/Bogota`, y realizar un análisis exploratorio (EDA) con métricas útiles (energía activa, reactiva, potencia aparente, factor de potencia, estacionalidad y anomalías).

Qué hace:
- Descubre y lee archivos Excel (principalmente `.xlsm/.xlsx`) en `Consumos_ActivaReactiva_2018-2025/`.
- Detecta columnas clave de fecha/hora y de energía (activa consumo/generación, reactiva inductiva/capacitiva) aun con variaciones de nombres.
- Unifica todo en una sola serie horaria con zona `America/Bogota` y rellena el índice horario completo (huecos quedan como NaN).
- Calcula columnas derivadas: `activa_net_kwh`, `reactiva_net_kvarh`, `p_kw`, `q_kvar`, `s_kva`, `pf`.
- EDA: estadísticas, agregaciones por hora/día/mes, descomposición estacional (si `statsmodels` está disponible), heatmap por hora×día, y detección simple de anomalías (Z-score robusto + regla de potencia negativa).
- Salidas: guarda `consumos_uam_2018_2025.csv` (y opcionalmente `.parquet`) en este mismo directorio.
- Compara (sección posterior del cuaderno) la suma mensual por contador vs. el total UAM cuando se provee `Consumo por contador (x5).xlsx`.

Entradas esperadas:
- Carpeta con reportes: `Consumos_ActivaReactiva_2018-2025/`.
- Opcional: `Consumos_ActivaReactiva_2018-2025/Consumo por contador (x5).xlsx` para la comparación por contadores.

Salidas:
- `consumos_uam_2018_2025.csv` (si hay `pyarrow` o `fastparquet`, también `.parquet`).
- Gráficos y resúmenes impresos en el propio cuaderno.

## 2) Analisis_Ocupacion_UAM.ipynb (EN PROGRESO)
Objetivo: preparar/estandarizar la información de franjas de uso y reservas de aulas/espacios para análisis de ocupación. Extrae código de edificio y aula, los mapea a nombres legibles y genera CSV por edificio, además de producir un CSV mínimo de reservas aceptadas.

Qué intenta hacer:
- Carga:
  - `datos_franjas_aulas_uamz.xlsx` (franjas, p.ej. columnas `ID_LUGAR`, `DESC_AULA`).
  - `ReporteReservaUAMZ.xlsx` (reservas, p.ej. columna `ESPACIO_RESERVADO` y una columna de estado de reserva).
- Estandarización de espacios: extrae prefijo de edificio y aula (p.ej. "16-206", "F-205"), mapea edificios a nombres (editable en el cuaderno) y escribe:
  - `salidas/espacios_estandar_franjas/espacios_franjas_estandar.csv` y archivos por edificio.
  - `salidas/espacios_estandar_reservas/espacios_reservas_estandar.csv` y archivos por edificio.
- CSV mínimo de reservas aceptadas: crea `salidas/reservas_aceptadas_min.csv` con columnas solo `ESPACIO_RESERVADO`, `FECHA_RESERVADA`, `HORA_RESERVADA`, filtrando por estado “aceptado”.

Estado actual y notas:
- El cuaderno aún no está completamente validado con todos los formatos de entrada; puede requerir ajustar:
  - El nombre exacto de la columna de estado en `ReporteReservaUAMZ.xlsx` (p.ej. `ESTADO`, `ESTADO_RESERVA`, etc.).
  - El valor que identifica "aceptado" (p.ej. "ACEPTADA", "APROBADA", "CONFIRMADA").
  - El mapeo de edificios (`BUILDING_NAME_MAP`).
- Solo el cuaderno de consumos está confirmado como funcional de extremo a extremo.

## Dependencias de Python
Se provee `requirements.txt` (en esta carpeta) con un conjunto mínimo para ejecutar los cuadernos. Paquetes más relevantes:

Requeridos:
- pandas, numpy
- matplotlib, seaborn
- openpyxl (lectura de `.xlsx/.xlsm`)
- plotly (gráficos interactivos usados en el cuaderno de ocupación)
- ipykernel (ejecución en VS Code/Jupyter)
- tzdata (base de zonas horarias; asegura `America/Bogota`)

Opcionales pero recomendados:
- statsmodels y scipy (descomposición estacional STL y utilidades)
- pyarrow (o fastparquet) para exportar `.parquet`

Instalación rápida (desde esta carpeta, usando el archivo de requisitos):

```bash
# crear y activar entorno (ejemplos)
python -m venv ../mutisvenv
source ../mutisvenv/bin/activate

# instalar dependencias
pip install -r requirements.txt
```

Sugerencias:
- Abrir los cuadernos en VS Code con el kernel de `mutisvenv` seleccionado.
- Verificar rutas a archivos de entrada en cada cuaderno antes de ejecutar.

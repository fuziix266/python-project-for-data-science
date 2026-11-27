# Proyecto Python para la ciencia de datos — Cuadro de mando Tesla y GameStop

Cuaderno final del curso **Proyecto Python para la ciencia de datos** (IBM / Coursera), con el
análisis de ingresos y precio de acciones de **Tesla (TSLA)** y **GameStop (GME)**.

**Autor:** Jonathan Luis Zepeda Zavala

## Contenido

| Archivo | Qué es |
|---|---|
| `Revenue Data and Building a Dashboard-v1.ipynb` | Cuaderno Jupyter final, **completado y ejecutado** (17 celdas de código con salidas reales). |
| `capturas/` | Capturas de pantalla del código y de los resultados (Preguntas 1 a 6 del rubric). |

## Qué hace el cuaderno

1. **Extracción de precio bursátil con `yfinance`** (`Ticker` + `history(period="max")`) para TSLA
   y GME, con `reset_index(inplace=True)` y `head()`.
2. **Extracción de ingresos por web scraping** con `requests` + `BeautifulSoup` sobre
   `revenue.htm` y `stock.html`, recorriendo `soup.find_all("tbody")[1]`, limpiando la columna
   `Revenue` (coma, signo `$`, nulos y vacíos) y mostrando el `tail(5)`.
3. **Cuadro de mando** con la función `make_graph(stock_data, revenue_data, stock)`: precio de
   la acción (eje superior) e ingresos (eje inferior) en una sola figura, acotada a junio de 2021.

## Resultados obtenidos

- **TSLA**: historia completa de precios desde 2010-06-29; ingresos trimestrales hasta 2022-09-30
  (p. ej. 2022-09-30 → `21 454` millones de USD).
- **GME**: historia completa de precios desde 2002-02-13; ingresos trimestrales hasta 2020-04-30
  (p. ej. 2020-04-30 → `1 021` millones de USD).
- Las dos gráficas se generaron con `matplotlib` y quedaron embebidas en el cuaderno.

## Cómo reproducirlo

```bash
pip install yfinance bs4 pandas matplotlib nbformat nbclient ipykernel
MPLBACKEND=module://matplotlib_inline.backend_inline jupyter nbconvert --to notebook --execute \
  --inplace "Revenue Data and Building a Dashboard-v1.ipynb"
```

## Datos

- Precios: Yahoo Finance, vía `yfinance`.
- Ingresos: páginas de revenue de Tesla y GameStop servidas por IBM Skills Network
  (`IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/`).
